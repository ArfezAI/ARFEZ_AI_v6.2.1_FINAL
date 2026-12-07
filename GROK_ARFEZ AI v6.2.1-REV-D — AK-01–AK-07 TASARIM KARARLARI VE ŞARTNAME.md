# ARFEZ AI v6.2.1-REV-D — AK-01–AK-07 TASARIM KARARLARI RAPORU

**Tarih:** 2026-12-07  
**Rol:** Kıdemli sistem mimarı / nicel araştırmacı / risk yöneticisi / teknik denetçi  
**Bağlayıcı kaynak:** `ARFEZ_AI_MASTER_SPEC_v6.2.1_REV-D.md` (+ destekleyici REV-D paket dosyaları)  
**Kapsam:** Yalnız tasarım kararı; kod, deploy veya şartname yeniden yazımı yok.

---

## 1. Yönetici özeti ve genel karar

REV-D, sistemin iç tutarlılığını büyük ölçüde sağlamış; güvenlik kilitlerini doğru şekilde korumuştur. AK-01–AK-07 ise **ürün politikası, güvenlik mimarisi, skor semantiği ve veri disiplini** konularında henüz kapanmamış tasarım boşluklarıdır. Bunlar kod yazılmadan önce netleştirilmelidir; aksi halde Faz-2/Faz-3’e geçişte regressyon, yanlış kalibrasyon ve yetkisiz canlı riski oluşur.

**Genel mimari ilke (bu rapor boyunca korunan):**
- `LIVE_EXECUTION_ALLOWED: false`
- `AUTO_EXECUTE_DEFAULT: false`
- `PHASE_1_CORE_ONLY: true`
- `ENABLE_ASYMMETRIC_TPSL: false`
- `ENABLE_CAPITAL_ROTATION: false`
- `ENABLE_S_VOLUME_INST: false`
- `ENABLE_S_VALUATION: false`

**Özet kararlar:**

| AK | Konu | Nihai öneri | Statü |
|---|---|---|---|
| AK-01 | Canlı yetkilendirme | Statik YAML (GitOps) + imzalı runtime override (Ed25519, 2/3, TTL, nonce) çift katman | `OWNER_APPROVAL_REQUIRED` |
| AK-02 | Paper kalite formülü | Sinyal-öncesi skor yerine gerçekleşmiş sonuç tabanlı bileşik kalite; kalıcı rolling 100 | `RECOMMENDED` (+ runtime validasyon) |
| AK-03 | Crowding katsayısı | Faz-1’de katkı = 0; yalnızca ilgili bayraklar açıkken ve kalibre katsayıyla | `RECOMMENDED` |
| AK-04 | TRIM_25 cooldown | **1 NYSE iş günü** (EXIT/hard-stop muaf) | `RECOMMENDED` |
| AK-05 | Şema / histerezis / pyramid | Tek kanonik şema; `last_exit_risk_score`; pyramid varsayılan kapalı | `RECOMMENDED` |
| AK-06 | Evren / SEC / portföy | `$5` altı ve UNVERIFIED ana evrenden dışlanır; SEC+broker mutabakatı zorunlu | `EXTERNAL_DATA_REQUIRED` |
| AK-07 | Data sanity | Dual eşik: `max(\|r\|≥35%, \|z\|≥6σ)` + kurumsal aksiyon çapraz kontrolü | `RECOMMENDED` |

---

## 2. AK-01 — Canlı işlem yetkilendirme mimarisi

### 2.1 Mevcut durum (REV-D)
- `LIVE_EXECUTION_ALLOWED = false` statik kilit.
- `76.11.0` üç koşullu açılış: PaperTradingGate + imzalı Risk Komitesi onayı + resmi `thresholds.yaml` commit.
- `PaperTradingGate.can_unlock_live()` yalnızca salt-okunur `LIVE_EXECUTION_UNLOCK_READY` üretir; kilit açmaz.
- v7 referansındaki `verify_ks_override_auth` yalnızca `len(signature) ≥ 16` kontrolü yapıyor → **kriptografik olarak anlamsız**.

### 2.2 Neden kritik
Canlı emir açma, sistemdeki en yüksek riskli kontrol noktasıdır. Yanlış tasarlanmış runtime override, statik kilidi fiilen devre dışı bırakır.

### 2.3 Seçenek karşılaştırması

| Boyut | A — Statik YAML + GitOps | B — Runtime AuthorizationService | **Önerilen: A+B** |
|---|---|---|---|
| Runtime saldırı yüzeyi | Yok (deploy gerekir) | Var (DB/imza servisi) | Düşük (çift kilit) |
| Acil kapatma | Redeploy | TTL / revoke | Her ikisi |
| Denetim izi | Git commit + tutanak | DB + imza log | Her ikisi |
| Operasyonel maliyet | Orta | Yüksek (PKI) | Yüksek ama orantılı |
| Fail-closed | Doğal | Tasarlanmalı | Zorunlu |

### 2.4 Nihai mimari önerisi

**Çift katmanlı yetkilendirme (defense in depth):**

1. **Katman 1 — Statik config (zorunlu önkoşul)**  
   - `LIVE_EXECUTION_ALLOWED` yalnızca GitOps ile `true` yapılabilir.  
   - Commit şartları: PaperTradingGate PASS kanıtı, imzalı komite tutanağı hash’i, `thresholds.yaml` SHA, PR onayı (en az 2 reviewer + güvenlik rolü).

2. **Katman 2 — Runtime OverrideAuthorization (acil / süreli izin)**  
   - Algoritma: **Ed25519** (tercih; deterministik, kısa anahtar, iyi denetim). HMAC-SHA256 yalnızca ortak gizli anahtar zorunlu ortamlar için yedek.  
   - Quorum: **2/3** komite imzası.  
   - TTL: varsayılan **24 saat**, üst sınır **72 saat**.  
   - **Tek kullanımlık nonce** + `expires_at` + `purpose` (`LIVE_UNLOCK` / `KS_OVERRIDE` ayrımı).  
   - Kullanılmış nonce yeniden kabul edilmez (replay engeli).  
   - Key rotation: en az 90 günde bir; eski anahtar revoke listesinde tutulur.

3. **Zorunlu güvenlik kontrolleri**
   - Statik bayrak `false` ise runtime ne dönerse dönsün emir yolu kapalı.
   - `AUTO_EXECUTE_DEFAULT` ayrı ve her zaman `false` kalır; canlı açılsa bile varsayılan insan onayı.
   - Her başarısız doğrulama append-only audit’e yazılır.
   - Clock skew toleransı sınırlı (ör. ±60 sn); aksi halde red.

4. **Canlı açılış zinciri (sıra zorunlu)**
   1. PaperTradingGate tüm metrikleri karşılar → `LIVE_EXECUTION_UNLOCK_READY`
   2. Risk Komitesi imzalı tutanak
   3. `thresholds.yaml` kanonik commit
   4. GitOps ile `LIVE_EXECUTION_ALLOWED: true` deploy
   5. (Opsiyonel acil yol) geçerli OverrideAuthorization kaydı
   6. Operatör manuel enable + izleme paneli

### 2.5 REV-D değişiklik noktaları
- `76.11.0`, `76.12`, `85.1`, `EK-F feature_flags`, `EK-G.4b`: çift katman kuralı ve “salt hazır sinyali ≠ açma” açık yazılsın.
- v7 `verify_ks_override_auth` uzunluk kontrolü **geçersiz** ilan edilsin; gerçek kriptografik doğrulama şartnamesi eklensin.
- `OWNER_DECISION_REQUIRED` etiketi, komite üye listesi / anahtar saklama prosedürü için kalsın.

**Karar statüsü:** `OWNER_APPROVAL_REQUIRED`  
(Teknik mimari net; komite üyeliği, anahtar saklama ve yasal yetki ürün sahibine aittir.)

---

## 3. AK-02 — PaperTradingGate kalite formülü

### 3.1 Mevcut durum
- Prototip: `quality = 1 − Exit_Risk_Score / 200`
- `score ≥ 65` (TRIM/EXIT) → quality ≤ 0.675 → `avg_quality ≥ 0.70` kapısını **sistematik cezalandırır**
- Bellek içi depo; `max_signals = 100` sonrası sinyal reddi
- Eşikler: `PAPER_MIN=50`, `TARGET=75`, `MAX=100`, `MIN_AVG_QUALITY=0.70`

### 3.2 Sorunun önemi
Kapı, “doğru ve yüksek riskli çıkışları” düşük kalite sayıyor. Bu, paper trading’in amacını (çıkış motorunun gerçek kalitesini ölçmek) bozar. Ayrıca bellek içi pencere restart’ta sıfırlanır; istatistiksel güç kaybolur.

### 3.3 Seçenekler
- **A — Gerçekleşmiş sonuç tabanlı kalite:** PCR, R/R uyumu, whipsaw-free, PIT veri tamlığı.
- **B — Mevcut formülü yeniden ölçekle:** hızlı ama başarıyı ölçmez.

### 3.4 Nihai formül önerisi

Paper kalitesi **sinyal anındaki Exit_Risk_Score’a bağlı olmamalıdır.** Skor, eylemi tetikler; kalite, eylemin *sonucunu* ölçer.

Önerilen bileşik skor (her tamamlanmış SAT/TRIM olayı için \(q \in [0,1]\)):

\[
q = 0.40\,q_{PCR} + 0.25\,q_{RR} + 0.20\,q_{WF} + 0.15\,q_{PIT}
\]

| Bileşen | Tanım | Ölçüm |
|---|---|---|
| \(q_{PCR}\) | Profit Capture Ratio | Gerçekleşen kâr / teorik peak kâr; \([0,1]\) kırpılmış |
| \(q_{RR}\) | R/R uyumu | Planlanan vs gerçekleşen net R; sapma cezası |
| \(q_{WF}\) | Whipsaw-free | Aynı sembolde kısa pencerede gereksiz ters sinyal yoksa 1, varsa düşer |
| \(q_{PIT}\) | Veri kalitesi | PIT eksiksizlik, `quality_status=VALID`, corporate-action temizliği |

**Eşik politikası:**
- Değerlendirme penceresi: **kalıcı** rolling **son 100 benzersiz karar kimliği** (SQLite/PG).
- Kapı: `n ≥ 50` ve `avg(q) ≥ 0.70` ve `n_target` yönünde ilerleme.
- `n = 100` sonrası: **yeni sinyal reddedilmez**; pencere kayar (FIFO). Eski “max’ta reddet” davranışı kaldırılır.
- Eksik gerçekleşme ufku: olay “pending” kalır; kapı hesabına girmez.
- Yetersiz örneklem (`n < 50`): kapı **kapalı** (`fail-closed`).

**Not:** `0.70` eşiği istatistiksel olarak “sihirli” değildir; paper fazında konservatif operasyonel hedeftir. İlk 100 olay sonrası dağılım görülmeden sıkılaştırılmamalı / gevşetilmememeli. Bu nedenle eşiğin kendisi `RUNTIME_VALIDATION_REQUIRED` işaretlidir; formül yapısı `RECOMMENDED`’dir.

### 3.5 REV-D değişiklikleri
- `85.1`, `EK-F` (`PAPER_*`), `EK-G.4b/4c`: formül, kalıcı depo, rolling politika, pending davranışı.
- `1 − score/200` “geçici prototip, yürürlükte değil” diye işaretlensin.

**Karar statüsü:** `RECOMMENDED` (formül yapısı) + `RUNTIME_VALIDATION_REQUIRED` (0.70 eşiğinin ilk paper kohortu sonrası teyidi)

---

## 4. AK-03 — Crowding katsayısı ve geriye dönük uyumluluk

### 4.1 Mevcut durum
- `EK-G.3` asimetrik mod kapalıyken bile `crowding_score * 10.0` ekliyor.
- Test: `20.31 != 19.52` (`test_asymmetric_tpsl_disabled_preserves_v621_outputs`).
- Z.AI’nin `EK-F`’e `10.0` yazma önerisi REV-D’de **RED**.

### 4.2 Neden kritik
`76.11.0` açıkça vaat eder: üç güvenlik koşulu sağlanmadan v6.2.1 çıktıları birebir korunur. Hard-coded `*10` bu vaadi bozar ve regresyon testini kırar.

### 4.3 Nihai katsayı politikası

**Seçenek A (önerilen):**

| Faz / bayrak durumu | Crowding katkısı |
|---|---|
| `PHASE_1_CORE_ONLY=true` veya `ENABLE_ASYMMETRIC_TPSL=false` veya `ENABLE_S_VOLUME_INST=false` | **0** (alan `None` / ağırlık normalize dışı) |
| Tüm ilgili bayraklar açık **ve** kalibrasyon durumu `CALIBRATED` | `EK-F`’teki **onaylı** `crowding_contribution_multiplier` |

- `10.0` şu an kanonik değildir; kalibrasyon + walk-forward kanıtı olmadan `EK-F`’e yazılmaz.
- Referans skor fonksiyonu (`_v621_reference_exit_risk`) crowding’siz yolu kullanır.
- Testin doğrulaması gereken davranış: **asimetrik/volume-inst kapalıyken skor v6.2.1 ile bit-düzeyinde (veya tanımlı yuvarlama ile) özdeş**.

### 4.4 REV-D değişiklikleri
- `78A.4` / `78A.8` / `EK-G.3`: feature-flag’e bağlı sıfırlama.
- `EK-F`: çarpan ya hiç yok ya `OWNER_CALIBRATION_PENDING`.
- `EK-G.5`: test açıklaması “crowding kapalı yol” olarak netleştirilsin.

**Karar statüsü:** `RECOMMENDED`

---

## 5. AK-04 — TRIM_25 cooldown süresi

### 5.1 Mevcut durum
- Kanonik `EK-F` / `76.11.4` / `80A.3` / `EK-G.5`: **1 NYSE iş günü**
- Eski metinler / A6: 5 iş günü kalıntısı (REV-D ana metinde temizlenmiş)
- Ürün onayı v8 envanterinde hâlâ “sahip kararı” diye işaretli

### 5.2 Risk analizi

| | 1 iş günü | 5 iş günü |
|---|---|---|
| Hızlı bozulan trend | Erken yeniden değerlendirme | Gecikmeli ek trim riski |
| Whipsaw / aşırı trim | Biraz daha yüksek | Daha düşük |
| Kâr koruma felsefesi | Agresif koruma | Muhafazakâr bekleme |
| EXIT / hard-stop | Zaten muaf olmalı | Zaten muaf olmalı |

TRIM_25 küçük bir kısmi realizasyondur (%25). 5 gün boyunca motoru kilitlemek, trend kırılımında **TRIM_50/75’e geçişi geciktirir** ve kâr koruma amacına aykırıdır. Whipsaw endişesi için doğru araç cooldown’ı şişirmek değil; **±3 histerezis (AK-05)** ve skor bandı istikrarıdır.

### 5.3 Nihai öneri
- **TRIM_25 cooldown = 1 NYSE iş günü** (EK-F ile uyumlu, kesin).
- **TRIM_50 / TRIM_75 = 5 NYSE iş günü** (mevcut ayrım korunsun).
- **İstisnalar (cooldown’ı ezer):**
  - `EXIT` (`score ≥ 92` veya hard exit kuralları)
  - Hard-stop / Chandelier ihlali
  - Kill Switch portföy düzeyi aksiyonları
  - Data sanity `SAT_DATA_WARNING` sonrası yeniden değerlendirme (satış zorlanmaz; skor hesabı serbest)
- Rejim bazlı farklılaştırma **Faz-1’de yok**; Faz-2’de yalnızca backtest kanıtı ile düşünülür.

### 5.4 REV-D
Ana şartname zaten 1 güne hizalı. Yapılacaklar: A6 / eski JSON örneklerinin “tarihsel, yürürlükte değil” notu; `OWNER_DECISION_REQUIRED` kaldırılıp kanonik ilan.

**Karar statüsü:** `RECOMMENDED`

---

## 6. AK-05 — Şema birleştirme, histerezis, PYRAMID_CANDIDATE

### 6.1 Mevcut farklar
- `80A.1` 33 alan vs `EK-G.2` 24 kolon
- `77A` 29 alan vs `EK-G.3` 23 alan
- `EK-F audit_trail_sat` 34 alan vs `EK-G.4c` 5 alan
- ±3 histerezis için `last_exit_risk_score` / `active_score_band` yok
- `PYRAMID_CANDIDATE` kodda var, `77` Adım 13 matrisinde yok
- Magic number’lar (`0.999`, `1.15`, `0.015`, `50_000_000`, …) `EK-F` dışında
- Açık pozisyonda `Effective_RR_Net(entry=pos.entry_price)` semantiği belirsiz

### 6.2 Nihai şema politikası (Seçenek A, sadeleştirilmiş)

**Tek kanonik sözleşme:** spec alanı = DB kolonu = kod alanı. “Çekirdek 24” ayrı gerçeklik olamaz; ya spec küçülür ya şema büyür. Öneri: **spec’teki zorunlu alanlar şemaya taşınır**; telemetri/denetim alanları ayrı `audit_*` tablosunda tutulabilir ama isimler tek sözlükten gelir.

**Zorunlu ek alanlar (Faz-1 bile):**
- `last_exit_risk_score` (nullable float)
- `active_score_band` (`HOLD|WATCH|TRIM_25|TRIM_50|TRIM_75|EXIT`)
- `intraday_breach_timestamps` (REV-D’de kısmen ekli — tamamlanmalı)

**Histerezis kuralı (tasarım hedefi → bağlayıcı kural):**
- Band yükseltme: skor eşiği ≥ ilgili eşik.
- Band düşürme: skor, mevcut band eşiğinin **3 puan altına** inmedikçe düşmez.
- Örnek: TRIM_25 bandındayken skor 68 → TRIM_25 kalır; 62 → WATCH.

**PYRAMID_CANDIDATE:**
- Yeni feature flag: `ENABLE_PYRAMIDING: false` (Faz-1 ve güvenlik varsayılanı).
- Flag `false` iken motor çıktısı **`BUY_CANDIDATE`** sayılır; pyramid etiketi üretilmez / yok sayılır.
- Flag ancak Faz-2+ ve ayrı kabul kriterleriyle açılır.
- `77` Adım 13 matrisine ya eklenir ya koddan çıkarılır; ikisi birden olamaz.

**Effective_RR_Net semantiği:**
- **Giriş adayı (AL):** klasik formül, planlanan entry/stop/target.
- **Açık pozisyon (SAT telemetrisi):** “kalan R/R” olarak ayrı isimlendirilsin (`Remaining_RR_Net`); giriş anı R/R ile karıştırılmasın.
- Çift `TP_offset` düşümü (v7 bulgusu) şartnamede yasaklansın.

**Sabitler:** tüm magic number’lar `EK-F` parametre sözleşmesine taşınır; kod yalnız config okur.

### 6.3 Faz davranışı
- Faz-1: histerezis alanları şemada **var** ama band mantığı minimal uygulanabilir; pyramid kapalı; asimetrik R/R kapalı.
- Faz-2: histerezis zorunlu testli; pyramid hâlâ varsayılan kapalı.

**Karar statüsü:** `RECOMMENDED`

---

## 7. AK-06 — Hisse evreni, SEC, portföy mutabakatı

### 7.1 Mevcut durum
- `76.7` / `76.7.1`: Ana evren, NWR, izleme listesi ayrımı; `MIN_PRICE_USD: 5.0`
- 41/42/45/46 sayım farkları dokümante ama mutabakat yok
- `ACHR`, `TE` ($5 altı), `NATL` (şüpheli), `GOOGL`/`DDOG`/`SKHY`/`META` SEC ve broker doğrulaması **bu ortamda yapılamadı**

### 7.2 Nihai politika

**Evren kabul/ret:**
- Ana işlem evreni: `MIN_PRICE_USD ≥ 5.0` **sıkı**; altındakiler `WAIT("UNIVERSE_OUT_OF_SCOPE")`.
- `UNVERIFIED` finansal girdi **hiçbir skor/karar formülüne girmez**.
- NWR / izleme listesi: araştırma amaçlı tutulabilir; otomatik AL/SAT adayı **olamaz**.
- Özel istisna listesi (Seçenek B) **önerilmez** — ana evren disiplinini deler.

**SEC doğrulama prosedürü (tasarım; veri gelince uygulanır):**
1. Ticker → CIK eşlemesi (SEC EDGAR).
2. Son 8-K / 10-Q / 10-K / 20-F (yabancı ise) hash + tarih.
3. ADS/EPS/share-count alanları birincil kaynaktan; ikincil sağlayıcı yalnızca çapraz kontrol.
4. Uyuşmazlıkta sembol `UNVERIFIED`; motor `WAIT("DATA_QUALITY")`.

**Portföy mutabakatı:**
- Broker ekstresi = kaynak gerçeklik (position qty, avg cost, cash).
- `MANUAL_PORTFOLIO` modunda otomatik emir **yok**.
- Fark eşiği aşıldığında Kill Switch / HOLD; sessiz “düzeltme” yok.

**Bu raporda doğrulanamayanlar (uydurma yok):**
- Güncel fiyatlar, 8-K içerikleri, 60G korelasyon, gerçek 4’lü portföy PnL.
- Bunlar `EXTERNAL_DATA_REQUIRED`.

**Karar statüsü:** `EXTERNAL_DATA_REQUIRED` (politika `RECOMMENDED`; sembol bazlı sonuçlar veri gelmeden kapanmaz)

---

## 8. AK-07 — Data Sanity Guard ve günlük fiyat sıçraması

### 8.1 Mevcut durum
- `80A.4`: eksik bar, split/temettü hatası, eski veri → `HOLD + SAT_DATA_WARNING`
- Sayısal sıçrama eşiği `EK-F`’te yok
- Yalnızca NaN/Inf/`≤0` / `quality_status` / `available_at` kontrolleri

### 8.2 Eşik seçimi

| Yaklaşım | Artı | Eksi |
|---|---|---|
| Sabit `%35` | Basit, açıklanabilir | Düşük vol hisse için gevşek; yüksek vol için sıkı |
| `6σ` (özel σ) | Vol’a uyumlu | σ tahmini kirli veriden bozulabilir |
| **İkisinin OR’u** | Hem mutlak hem göreli koruma | Biraz daha fazla false positive |

### 8.3 Nihai kontrol

**Tetik (şüpheli bar):**
\[
|r_{1d}| \ge 0.35 \quad \text{VEYA} \quad |r_{1d}| \ge 6 \cdot \hat\sigma_{20}
\]
(σ: önceki 20 iş günü, mevcut bar hariç; PIT)

**Sonraki adımlar (zorunlu sıra):**
1. Kurumsal aksiyon takvimi çapraz kontrolü (split, temettü, birleşme).
2. Sağlayıcı `adjusted` vs `unadjusted` tutarlılığı.
3. Earnings / bilanço takvimi: **bilinen earnings gap** ise sıçrama tek başına satış sebebi değildir; `76.8` gap kuralları işler.
4. Hâlâ açıklanamıyorsa: **`HOLD + SAT_DATA_WARNING`** — zorla MKT EXIT **yok**.
5. Audit’e ham fiyat, eşik, aksiyon takvimi sonucu yazılır.

**Eksik/bozuk veride davranış (fail-closed):**
- `quality_status != VALID`, NaN/Inf, `≤0`, `available_at > now`, bar eksik → satış engelli, uyarı.

**Karar statüsü:** `RECOMMENDED`

---

## 9. Yedi konunun etkileşim ve bağımlılıkları

```text
AK-03 (crowding=0 @ Faz-1)
    └─► skor stabilitesi ─► AK-02 paper kalitesi anlamlı örneklem
AK-04 (TRIM_25=1g) + AK-05 (histerezis alanları)
    └─► whipsaw kontrolü (cooldown şişirmeden)
AK-05 şema
    └─► AK-01 audit alanları, AK-02 sinyal deposu, AK-07 uyarı kodları
AK-07 data sanity
    └─► yanlış EXIT’leri engeller ─► AK-02 PCR’yi kirletmez
AK-06 evren/SEC
    └─► paper ve canlı aday havuzunu temizler
AK-02 PaperGate PASS
    └─► AK-01 canlı açılış zincirinin 1. koşulu
AK-01 çift katman
    └─► diğer tüm bayraklardan bağımsız son kapı
```

**Kritik sıra (uygulama öncesi tasarım kilidi):**  
AK-03 + AK-05 + AK-07 (skor ve veri semantiği) → AK-04 (zaten hizalı) → AK-02 (kalite metriği) → AK-06 (veri geldikçe) → AK-01 (en son, komite ile).

---

## 10. REV-D’de değiştirilmesi gereken bölüm / parametreler (toplu)

| Bölüm / ek | Değişiklik |
|---|---|
| `76.11.0`, `76.12`, `85.1` | Çift katmanlı LIVE unlock; `can_unlock_live` ≠ enable |
| `EK-F feature_flags` | `ENABLE_PYRAMIDING: false`; crowding çarpanı yok veya pending |
| `EK-F PAPER_*` | Kalite formülü tanımı; rolling 100; pending; reddetme yok |
| `EK-F cooldown_days` | TRIM_25=1 teyidi (zaten var); istisna listesi çapraz ref |
| `EK-F data_sanity_guard` | `MAX_1D_ABS_RETURN_CHECK_PCT: 0.35`, `MAX_1D_SIGMA_JUMP: 6.0` |
| `78A.4 / 78A.8 / EK-G.3` | Crowding yalnızca bayrak+CALIBRATED iken |
| `77 Adım 13` | PYRAMID ya matrise eklenir ya koddan çıkarılır |
| `77A Adım 9–10`, `80A.1` | `last_exit_risk_score`, `active_score_band`; Remaining_RR_Net |
| `80A.4` | Dual eşik + corporate action + earnings istisnası |
| `76.7 / 76.7.1` | UNVERIFIED ve $5 kuralının operasyonel sonucu net |
| `EK-G.4b/4c`, `EK-G.5` | Formül, test beklentisi, magic number temizliği |
| `EK-E` | Sahte COMPLETED yok; bu AK’ların kapanış kaydı |

---

## 11. Gerçek uygulama / test gerektiren maddeler

| Madde | Neden |
|---|---|
| Paper kalite eşiği 0.70 | İlk 50–100 gerçekleşmiş sinyal dağılımı olmadan kesinleştirilemez |
| Crowding çarpanı değeri | Walk-forward + ablation olmadan `10.0` uydurma olur |
| Ed25519 quorum operasyonu | Anahtar yönetimi, rotate, felaket senaryosu tatbikatı |
| SEC/EDGAR sembol mutabakatı | Canlı filing erişimi şart |
| Broker portföy diff | Gerçek ekstre şart |
| ±3 histerezis | Sentetik + tarihsel bar ile whipsaw oranı ölçülmeli |
| 6σ / %35 false positive oranı | Sağlayıcı verisi + split takvimi ile kalibre |
| 81A ablation, PG Outbox, CI pytest | AK-08/09 kapsamında; bu raporun dışı ama Faz-2 kapısı |

---

## 12. Nihai karar tablosu

| ID | Karar özeti | Statü |
|---|---|---|
| **AK-01** | Statik GitOps kilidi **ve** Ed25519 2/3 + TTL + nonce runtime override; ikisi birden; uzunluk-kontrolü imza geçersiz | `OWNER_APPROVAL_REQUIRED` |
| **AK-02** | \(q = 0.40 q_{PCR}+0.25 q_{RR}+0.20 q_{WF}+0.15 q_{PIT}\); kalıcı rolling 100; `1-score/200` yürürlükten kalkar | `RECOMMENDED` / eşik için `RUNTIME_VALIDATION_REQUIRED` |
| **AK-03** | Faz-1 ve bayraklar kapalıyken crowding katkısı **0**; `10.0` kanonik değil | `RECOMMENDED` |
| **AK-04** | TRIM_25 = **1** NYSE iş günü; EXIT/hard-stop muaf | `RECOMMENDED` |
| **AK-05** | Tek şema; `last_exit_risk_score`; histerezis ±3; `ENABLE_PYRAMIDING=false`; Remaining_RR_Net ayrımı | `RECOMMENDED` |
| **AK-06** | `$5` altı ve UNVERIFIED ana evrende yok; SEC+broker mutabakatı zorunlu; sembol sonuçları veri bekler | `EXTERNAL_DATA_REQUIRED` |
| **AK-07** | `\|r\|≥35%` **veya** `\|z\|≥6σ` + corporate action + earnings istisnası → aksi halde `HOLD+SAT_DATA_WARNING` | `RECOMMENDED` |

---

### Kapanış notu

Bu rapor, REV-D’nin güvenlik kilitlerini açmadan AK-01–AK-07’yi **uygulanabilir karar taslaklarına** dönüştürür.  
Kod yazımı, GitHub değişikliği veya canlı parametre aktivasyonu **yapılmamıştır**.  

Bir sonraki mantıklı adım: ürün sahibi / Risk Komitesi’nin özellikle **AK-01** (yetki modeli) ve **AK-06** (evren onayı) maddelerini imzalaması; ardından AK-03/05/07’nin şartname metnine işlenmesi ve ancak ondan sonra prototip kodun bu kararlara göre hizalanmasıdır.
