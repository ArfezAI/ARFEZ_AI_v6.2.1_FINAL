# ARFEZ AI v6.2.1-REV-D — AK-01…AK-07 TASARIM KARARLARI VE ŞARTNAME OLGUNLAŞTIRMA RAPORU

**Rapor tarihi:** 2026-12-08 · **Baz alınan tek bağlayıcı kaynak:** `ARFEZ_AI_MASTER_SPEC_v6.2.1_REV-D.md` (KISIM VI + EK-F/G/H)
**Statü:** Tasarım kararı — kod, depo, CI veya canlı veri doğrulaması **yapılmamıştır**.
**Kapsam sınırı:** AK-08/AK-09/AK-10 (gerçek depo, CI/pytest/PostgreSQL, walk-forward, A0–A7 senkronizasyonu) bu görevin kapsamı dışındadır; yalnızca bağımlılık olarak işaretlenmiştir.

---

## 1. YÖNETİCİ ÖZETİ VE GENEL KARAR

Yedi açık konunun **altısı tasarım düzeyinde karara bağlanabilir**; yalnızca AK-06 gerçek SEC/broker verisi gerektirdiği için `EXTERNAL_DATA_REQUIRED` kalır. Tüm öneriler mevcut güvenlik kilitlerini **korur**; hiçbir öneri `LIVE_EXECUTION_ALLOWED`, `AUTO_EXECUTE_DEFAULT`, `PHASE_1_CORE_ONLY`, `ENABLE_ASYMMETRIC_TPSL`, `ENABLE_CAPITAL_ROTATION`, `ENABLE_S_VOLUME_INST`, `ENABLE_S_VALUATION` değerlerini değiştirmez veya otomatik açamaz.

**Kritik teşhisler (ölçülebilir/aritmetik):**

| Konu | Kök neden | Kanıt |
|---|---|---|
| AK-02 | Kalite formülü **amaç fonksiyonuyla ters** işaretli; skor tabanlı her TRIM/EXIT kaliteyi düşürüyor | `score ≥ 65 ⇒ quality ≤ 0.675 < 0.70`. Faz-1'de front-run/climax yolları kapalı olduğundan kaydedilen sinyallerin neredeyse tamamı skor tabanlıdır ⇒ `avg_quality ≥ 0.70` **yapısal olarak ulaşılamaz** (kalıcı kilit) |
| AK-03 | Asimetrik mod kapalıyken `crowding × 10.0` uygulanıyor | `Δ = 10.0 × 0.30 × (0.22/0.84) = 0.785714` ⇒ `19.5238 → 20.3095`, yani `19.52 → 20.31`. Sapma **tam olarak** açıklanmıştır |
| AK-05 | `PYRAMID_CANDIDATE`'in geçici `BUY_CANDIDATE` eşlemesi Bölüm 77 Adım 13 ile çelişiyor | Adım 13 `BUY_CANDIDATE` koşulu: "**açık pozisyon yok**". Koordinator ise açık pozisyon varken üretiyor ⇒ Faz-1'de risk artırıcı |
| AK-05 | Sabitler veri uyduruyor | `target_price = close × 1.15`, `adv_20 = 50_000_000`, `median_spread = 0.015` varsayılanları Bölüm 74 İlke 4 / 76.7.1 / 76.12 "veri uydurma yasağı" ile çelişir |
| AK-07 | Guard süresiz körlük üretebilir | `80A.4` Hard Stop'u da devre dışı bırakıyor; sıçrama eşiği ve süre sınırı yok |

**Genel karar:** Aşağıdaki yedi karar, REV-D'nin güvenlik mimarisini gevşetmeden üç yapısal kusuru (AK-02 kalite kilitlenmesi, AK-03 uyumluluk ihlali, AK-05 şema/veri boşlukları) kapatır. Sayısal eşiklerin bir kısmı **kalibrasyon ve ürün onayı** gerektirir; bunlar ayrıca etiketlenmiştir.

**Değişmeyen çekirdek:** AL 14 adım (77), SAT 10 adım (77A), Kill Switch 5 durum (80), stop monotonluğu (79.1/79A.1), çift cezalandırma yasağı (79B.3), PIT zorunluluğu (76.9), taraflar-ayrı ilkesi (80.4/80.5).

---

## 2. AK-01 — CANLI İŞLEM YETKİLENDİRME MİMARİSİ

**Karar statüsü:** `RECOMMENDED` (mimari) + `OWNER_APPROVAL_REQUIRED` (quorum/anahtar yönetişimi) + `RUNTIME_VALIDATION_REQUIRED`

### 2.1 REV-D'deki mevcut durum
- `76.11.0`: `LIVE_EXECUTION_ALLOWED = false` **statik** kilit; açılış için **3 koşul** (Gate uygunluğu + imzalı Risk Komitesi onayı + resmi `thresholds.yaml` commit'i).
- `85.1` / `EK-G.4b`: `can_unlock_live()` salt-okunur `(True, "LIVE_EXECUTION_UNLOCK_READY")`.
- `76.12`: LLM/sohbet metni ve `UNTRUSTED_DATA` hiçbir bayrağı değiştiremez; onay yalnız RBAC/imzalı kayıtla geçerlidir.
- `ACIK_KONULAR AK-01`: v7 referans kodunda `verify_ks_override_auth` yalnız `len(signature) >= 16` kontrolü yapıyor (kriptografik doğrulama yok).

### 2.2 Neden önemli
"İmzalı onay" şartı **doğrulama semantiği tanımlanmadan** yazılmıştır. Uzunluk kontrolü imza doğrulaması değildir; ayrıca onayın **neye bağlandığı** (ortam, hesap, config hash), **ne kadar geçerli olduğu** (TTL) ve **tek kullanımlık olup olmadığı** (nonce) tanımsızdır. Bu, teorik olarak tekrar kullanılabilir/sınırsız yetki ve prompt-injection ile yetki yükseltme riski üretir.

### 2.3 Seçenek karşılaştırması

| Kriter | A — Statik YAML + GitOps | B — Runtime `AuthorizationService` (PKI) | **C — A + B katmanlı (önerilen)** |
|---|---|---|---|
| Runtime açık yüzey | Sıfır | Var (anahtar/servis) | Minimal, yalnız istisna yetkisi |
| Geri alınabilirlik | Deploy gerekir | Anında iptal | Anında iptal + statik kilit |
| Non-repudiation | Git imzası (geliştirici) | Kriptografik komite imzası | İkisi birlikte |
| Replay direnci | Yok | Nonce+TTL | Nonce+TTL |
| Karmaşıklık | Düşük | Yüksek (KMS/rotasyon) | Orta-yüksek |
| Acil durum yönetimi | Yavaş | Hızlı | Hızlı |

### 2.4 Nihai önerilen mimari — **C: "Kalıcı yetki konfigürasyonda, istisna yetkisi imzada"**

1. **Katman 1 (kalıcı canlı yetki):** `LIVE_EXECUTION_ALLOWED` **yalnızca** sürüm kontrollü, korumalı dalda, iki kişi incelemeli ve imzalı commit + deploy ile `true` yapılabilir. Hiçbir runtime çağrısı bu değeri yazamaz (mevcut 76.11.0 korunur).
2. **Katman 2 (süreli istisna yetkisi):** `OverrideAuthorization` yalnızca **dar kapsamlı** işlemler için geçerlidir (ör. Kill Switch override, tek seferlik manuel emir onayı). Bu token **statik bayrağı açamaz**, `PHASE_1_CORE_ONLY` ve `ENABLE_*` bayraklarını değiştiremez.
3. **İmza seçimi:**
   - **Ed25519** → Risk Komitesi onayları ve release onayı. Gerekçe: paylaşılan sır yok, kamu anahtarıyla bağımsız doğrulama, **non-repudiation** (denetim için zorunlu).
   - **HMAC-SHA256** → yalnızca servis-içi mesaj bütünlüğü (aynı güven alanında, sır paylaşımı kabul edilebilir). **İnsan onayı olarak kabul edilmez.**
4. **Quorum: 2/3, farklı anahtar kimliği + farklı rol** (Risk / Uyum-Proje Sahibi / Güvenlik). Aynı kişinin iki anahtarı quorum saymaz.
5. **Onay nesnesi bağlama (binding) — zorunlu alanlar:** `approval_id`, `env` (`LIVE`), `account_id`, `scope`, `thresholds_config_hash`, `code_commit_hash`, `spec_version`, `key_ids[]`, `issued_at`, `expires_at`, `nonce`, `purpose`, `signatures[]`. Doğrulama, bu alanların **çalışma anındaki gerçek değerlerle** eşleşmesini şart koşar.
6. **Kanonik serileştirme** (deterministik JSON) zorunlu; aksi halde aynı payload farklı imza üretir.
7. **TTL:** istisna token **≤ 15 dakika**; release onayı **≤ 24 saat** ve tek deploy'a bağlı. Saat kayması toleransı ±60 sn.
8. **Nonce:** kalıcı, benzersiz kısıtlı tek kullanımlık depo. Tekrar kullanılan nonce → `SECURITY_AUTHORIZATION_REPLAY` + ret.
9. **Anahtar yönetimi:** KMS/HSM içinde; rotasyon **90 gün**; acil iptal listesi; anahtar/materyal **asla** repo, log veya LLM bağlamına girmez (76.12).
10. **Fail-closed:** eksik alan, süre aşımı, iptal edilmiş anahtar, quorum eksiği, hash uyuşmazlığı, `len()`-tipi kontrol → **yetki yok**. `len(signature) >= 16` kontrolü **açıkça yasaklanır**.

### 2.5 Canlı açılış onay zinciri (önerilen 5 koşul + izleme)

| # | Kapı | Kanıt artefaktı |
|---|---|---|
| 1 | Backtest kabulü (76.1: Sharpe>1.0, Sortino>1.2, p<0.05, DD≤%20) | Walk-forward raporu |
| 2 | 81A 4'lü ablation ZORUNLU koşulları (PBO<0.50, DSR≥0, D−A>0) | Ablation raporu (PIT veri) |
| 3 | `PaperTradingGate` = `LIVE_EXECUTION_UNLOCK_READY` (**AK-02 düzeltilmiş kalite ile**) | Kalıcı sinyal deposu + gate raporu |
| 4 | Güvenlik kapısı: imza doğrulayıcı, atomik transaction, append-only audit, CashLedger/FillProcessor sertleştirmesi (AK-08) | Güvenlik test raporu |
| 5 | 2/3 imzalı release onayı (`config_hash`'e bağlı) + korumalı dal commit'i + deploy | İmzalı nesne + commit + CI |
| — | **Otomatik geri kilitleme:** LATCHED, drift alarmı, onay iptali, `config_hash` değişimi | Audit olayı + statik kilit `false` |

`AUTO_EXECUTE_DEFAULT: false` **kalıcı olarak ayrı** tutulur; canlı yetki açılması otomatik emir yetkisi vermez (74 İlke 3).

### 2.6 REV-D değişiklik noktaları
`76.11.0` (3 koşul → 5 koşul + geri kilitleme), `76.12` (imza/TTL/nonce/binding/iptal, `len()` yasağı), `85.1` (onay nesnesi şeması referansı), `74 İlke 3`, **yeni EK-F bloğu `live_authorization:`** (§10), `EK-E.3.2` statü notu.
**REV-D uyumu:** Çelişki yok; mevcut kurallar sıkılaştırılıyor. **Owner kararı:** quorum oranı, roller, TTL süreleri, KMS sağlayıcısı. **Runtime testi:** replay, expired, yanlış ortam/hash, iptal, quorum eksiği, saat kayması.

---

## 3. AK-02 — PAPERTRADINGGATE KALİTE FORMÜLÜ

**Karar statüsü:** `RECOMMENDED` (yapı) + `OWNER_APPROVAL_REQUIRED` (ağırlık/eşik) + `RUNTIME_VALIDATION_REQUIRED`

### 3.1 Mevcut durum ve matematiksel teşhis
`EK-G.4b`: `quality = clip(1 − Exit_Risk_Score/200, 0, 1)`; `EK-G.4c` yalnızca `TRIM_25/50/75/EXIT` sinyallerini kaydeder.

| Aksiyon | Tipik skor | Kalite | 0.70 kapısı |
|---|---|---|---|
| TRIM_25 (skor) | 65–74 | 0.675–0.630 | **Başarısız** |
| TRIM_50 | 75–84 | 0.625–0.580 | **Başarısız** |
| TRIM_75 | 85–91 | 0.575–0.545 | **Başarısız** |
| EXIT (skor/hard stop) | ≥92 | ≤0.540 | **Başarısız** |
| Parabolik `Z_price>2.5` TRIM | düşük olabilir | ≥0.70 olabilir | Geçebilir |

**Sonuç:** Ölçüt, sistemin doğrulamak istediği **doğru koruyucu çıkışı cezalandırır**. Faz-1'de parabolik/front-run yolları büyük ölçüde kapalı olduğundan (`ENABLE_ASYMMETRIC_TPSL=false`, `ENABLE_S_VOLUME_INST=false`) kapı **pratikte hiç açılamaz**. Bu bir "kalibrasyon tercihi" değil, **amaç fonksiyonu hatasıdır**.

### 3.2 Seçenek karşılaştırması

| Kriter | A — Formülü yeniden ölçekle (`clip(1−(score−50)/150)`) | B — Eşiği 0.55'e indir | **C — Gerçekleşmiş sonuç tabanlı kalite (önerilen)** |
|---|---|---|---|
| Geçirilebilirlik | Sağlanır | Sağlanır | Sağlanır |
| Ölçüt geçerliliği | Yok (risk ≠ kalite) | Yok | Var |
| Kanıt değeri (74 İlke 10) | Düşük | Düşük | Yüksek |
| Look-ahead riski | Yok | Yok | **Var → olgunlaşma kuralıyla yönetilir** |
| Maliyet | Çok düşük | Çok düşük | Orta (kalıcı depo + ufuk) |

A ve B kapıyı "geçirilebilir" yapar ama **hiçbir şey ölçmez**; 85.3 ve 74 İlke 10 ruhuna aykırıdır.

### 3.3 Önerilen kesin kalite formülü

Her **olgunlaşmış** sinyal `i` için, tüm bileşenler `[0,1]`:

```
Q_i = 0.30·PCR_i + 0.25·WF_i + 0.20·EF_i + 0.15·DI_i + 0.10·RA_i
      (ağırlık toplamı = 1.000000)
```

| Bileşen | Ağırlık | Deterministik tanım | Ufuk |
|---|---|---|---|
| **PCR** — gerçekleşmiş realizasyon üstünlüğü | 0.30 | `clip(0.5 + 0.5·(P_exec − P_ref_h)/(κ·ATR14_sinyal), 0, 1)`, `κ=2.0`, `P_ref_h` = sinyalden **10 NYSE iş günü** sonraki referans kapanış (karşı-olgusal "tutsaydım") | 10 iş günü |
| **WF** — whipsaw-free | 0.25 | `0` eğer (`Close_{t+5} > P_exec + 1.0·ATR14_sinyal`) **VE** (`Exit_Risk_{t+5} < 50`); aksi halde `1` | 5 iş günü |
| **EF** — yürütme sadakati | 0.20 | `clip(1 − max(0, |slip_gerçek| − bütçe)/bütçe, 0, 1)`; bütçe = 79.2 `c_norm`. PAPER'da muhafazakâr simüle dolum, `PROVISIONAL` etiketli | Dolum anı |
| **DI** — veri bütünlüğü | 0.15 | Zorunlu PIT alanlarının tamlık oranı × (`quality_status=VALID`) × (sinyal penceresinde Data Sanity Guard olayı yok = 1) | Sinyal anı |
| **RA** — kural uyumu | 0.10 | Aksiyon 76.11.2 merdiveni + `R_gain` tetikleri + monotonluk + `single_trade_risk_pct_preserved=true` + 34 alanlı audit tam ise `1`, else `0` | Sinyal anı |

**Kritik tasarım ilkesi:** `Exit_Risk_Score` kalite formülüne **doğrudan girdi değildir**. Böylece AK-03 katsayı kararı ve skor kalibrasyonu kalite ölçütünü kaydırmaz (döngüsel bağımlılık kırılır).

**Terminoloji düzeltmesi:** REV-D'de `PCR` hem "Profit Protection Ratio" (Faz-2 kapısı, `BACKTEST_MIN_PCR`) hem "Profit Capture Ratio" (78A.7) olarak kullanılıyor. Öneri: backtest portföy metriği **`PPR`**, sinyal kalite bileşeni **`SAT_PCR`** olarak EK-F'te ayrıştırılsın.

### 3.4 Örneklem ve pencere politikası (nihai)

| Kural | Öneri |
|---|---|
| Olgunlaşma | PCR için 10, WF için 5 NYSE iş günü dolmayan sinyal `PENDING`; ortalamaya **girmez**, ayrı raporlanır |
| Kalıcılık | Append-only kalıcı sinyal deposu (SQLite/PG); bellek içi `set` kaldırılır |
| Pencere | **Rolling son 100 olgunlaşmış sinyal**; `max_signals=100` **kayıt reddi değil pencere boyutu** olur |
| Unlock alt sınırı | ≥ **75** olgunlaşmış (`PAPER_TARGET_SAT_SIGNALS`) |
| Çeşitlilik | ≥ **20 farklı pozisyon**, ≥ **10 farklı sembol** |
| Rejim kapsamı | RISK_OFF + HIGH_VOLATILITY + CRISIS_STRESS toplamında ≥ **15** olgunlaşmış sinyal; eksikse **yazılı komite muafiyeti** zorunlu |
| İstatistiksel kapı | `mean(Q) ≥ 0.70` **VE** tek taraflı %95 LCB ≥ **0.65** **VE** `mean(DI) ≥ 0.95`, `mean(RA) ≥ 0.98`, `mean(WF) ≥ 0.70` |
| 50–74 sinyal | Yalnızca `PROVISIONAL_REPORT`; unlock yok |
| <50 / eksik veri | `INSUFFICIENT_SAT_CALIBRATION_DATA` → `PENDING_SAMPLE`; `LIVE_EXECUTION_ALLOWED: false` |

**0.70 istatistiksel olarak anlamlı mı?** Tek başına **hayır** — politika eşiğidir, veriden türetilmemiştir. Anlamlılık LCB ile eklenir: `n=75`, `sd(Q)≈0.15` varsayımıyla `SE≈0.0173`, tek taraflı %95 LCB ≈ `mean − 0.029`. Yani 0.70 nokta tahmini ~0.67 gerçek ortalamayla uyumludur; `LCB ≥ 0.65` şartı bu boşluğu kapatır. *(Bu bir örnek büyüklük hesabıdır; gerçek sd however runtime'da ölçülmelidir.)*

### 3.5 REV-D değişiklik noktaları
`85.1` (6 kapı → kalite tanımı, olgunlaşma, pencere, LCB, çeşitlilik, rejim kapsamı), `78A.7` (PCR/PPR ayrımı), `EK-G.4b/4c` statü notları, **yeni EK-F bloğu `paper_gate_quality:`**.
**Owner kararı:** ağırlıklar, 0.70/0.65 eşikleri, `κ=2.0`, 10/5 iş günü ufukları. **Runtime:** olgunlaşma sınır günleri (NYSE tatil takvimi), rolling kayma, PENDING dışlama, LCB yeniden üretilebilirliği.

---

## 4. AK-03 — CROWDING KATSAYISI VE GERİYE DÖNÜK UYUMLULUK

**Karar statüsü:** `RECOMMENDED` (kapılama) + `OWNER_APPROVAL_REQUIRED` (katsayı değeri)

### 4.1 Sapmanın kök nedeni — tam aritmetik kanıt
`EK-G.5` `BASE_CFG`: `PHASE_1_CORE_ONLY=false`, `ENABLE_S_VOLUME_INST=true`, `ENABLE_S_VALUATION=true`, `ENABLE_ASYMMETRIC_TPSL=false`; `_make_market_data` → `fund_data=None`, `crowding_score=0.30`.

1. `S_valuation = None` (`VAL_DATA_MISSING_REWEIGHTED`) ⇒ aktif ağırlık tabanı `0.28+0.24+0.22+0.10 = 0.84`
2. `w_vol = 0.22/0.84 = 0.261905`
3. Referans: `0.333333·30 + 0.285714·25 + 0.119048·20 = 19.5238 → 19.52`
4. Crowding katkısı: `10.0 × 0.30 = 3.0` puan → `3.0 × 0.261905 = 0.785714`
5. `19.5238 + 0.7857 = 20.3095 → 20.31`

**Δ = 0.79 tamamen açıklanmıştır.** Test hatası yoktur; hata, asimetrik mod kapalıyken katsayının uygulanmasındadır ve `76.11.0` geriye dönük uyumluluk kilidini ihlal eder.

### 4.2 Seçenek karşılaştırması

| Kriter | **A — Kapılama (önerilen)** | B — `10.0`'ı EK-F'e yaz + referansı güncelle |
|---|---|---|
| 76.11.0 uyumu | Tam | **İhlal** (asym=false iken v6.2.1 skoru değişir) |
| Kanıt bütünlüğü | Referans korunur | Referans, testi geçirmek için değiştirilir → 74 İlke 10 ihlali |
| Kalibrasyon gerekçesi | Gerekmez | `10.0` için **ampirik kanıt yok** |
| Test sonucu | 31/31 hedefi | Yapay "geçiş" |

### 4.3 Nihai katsayı politikası

| Durum | Crowding katkısı |
|---|---|
| **Faz-1** (`PHASE_1_CORE_ONLY=true`) | **Yok.** `S_volume_inst=None`; crowding hesaba hiç girmez |
| Faz-2, `ENABLE_S_VOLUME_INST=true`, `ENABLE_ASYMMETRIC_TPSL=false` | **Yok** (`None` geçilir); v6.2.1 referansı birebir korunur |
| Üçlü asimetrik koşul tam (`true` + `CALIBRATED` + `PHASE_1_CORE_ONLY=false`) | **Var**; katsayı EK-F'ten okunur, katkı üst sınırlı |

Ek kurallar:
1. Hard-coded katsayı **yasak**; `EK-F sat.asymmetric_tpsl.crowding_contribution_max_points` (semantik: **azami puan katkısı**, çarpan değil).
2. Crowding **tek başına `EXIT` üretemez** (78A.8 aynen korunur).
3. Crowding `Stop_buffer`'ı genişletiyorsa `risk_pct` **kısılmaz** (79B.3).
4. `10.0` değeri **`CANDIDATE`** statüsünde; `81A` ablation kanıtı + owner onayı olmadan `ACTIVE` yapılamaz.

### 4.4 Testin doğrulaması gereken davranış
`test_asymmetric_tpsl_disabled_preserves_v621_outputs` **üç konfigürasyonda** koşulmalı: (i) Faz-1, (ii) Faz-2 + S_vol açık + asym kapalı, (iii) asym açık. (i) ve (ii)'de `exit_risk_score` referansla **tam eşit** (2 hane, tolerans 0.00); ayrıca `asymmetric_tpsl_active=false`, `stop_buffer_applied=0`, `tp_front_run_offset=0`, `effective_rr_net=null`, `recommended_order_type="MKT"`. (iii)'te fark **beklenir** ve regresyon sayılmaz.

### 4.5 REV-D değişiklik noktaları
`78A.8` (kapılama kuralı metni), `76.11.0` (uyumluluk listesine "crowding katkısı = 0"), `EK-F sat.scoring_weights` yorumundaki `OWNER_DECISION_REQUIRED` → `crowding_contribution_max_points` (CANDIDATE), `EK-G.3` notu, `81A.2` test kapsamı.

---

## 5. AK-04 — TRIM_25 COOLDOWN SÜRESİ

**Karar statüsü:** `RECOMMENDED` + `OWNER_APPROVAL_REQUIRED` (ürün tercihi)

### 5.1 Mevcut durum
`EK-F sat.cooldown_days.TRIM_25 = 1`; `76.11.4`, `77A` JSON (`2026-12-03`), `80A.2/3`, `85.1`, `EK-G.5` **1 NYSE iş günü** olarak tekilleşmiş. `5` yalnızca eski `80A.2` taslağı ve `A6`'da tarihsel kalıntı.

### 5.2 Risk analizi — 1 günün gerçek tehlikesi
Faz-1'de geri alım/piramitleme kapalı olduğundan TRIM **geri döndürülemez**. `EK-G.3`'te **skor tabanlı** `TRIM_25` yolu `trim_level` kontrolüne bağlı değildir (yalnızca R-bazlı yol bağlıdır). Skor 65–74 bandında kalan bir pozisyon 1 gün cooldown ile ardışık kesilebilir:

| Ardışık TRIM_25 | Kalan pozisyon |
|---|---|
| 1 | %75.0 |
| 2 | %56.3 |
| 3 | %42.2 |
| 4 | %31.6 |

Yani 1 gün seçimi whipsaw'dan çok **"sessiz tam tasfiye"** riski üretir. Buna karşılık 5 gün, hızlı bozulmada 65–85 bandındaki kademeli korumayı bir hafta felç eder (`EXIT ≥ 92` muaf olsa da).

### 5.3 Karşılaştırma ve karar

| Kriter | A — 1 gün (yalın) | B — 5 gün | **C — 1 gün + yapısal koruma (önerilen)** |
|---|---|---|---|
| Hızlı bozulmada koruma | İyi | Zayıf | İyi |
| Whipsaw | Kötü | İyi | İyi |
| Sessiz tasfiye | **Riskli** | Yok | Yok |
| EK-F tekliği | Korunur | 6 nokta değişir | Korunur |

**Nihai öneri: `TRIM_25_COOLDOWN_DAYS = 1` NYSE iş günü — tüm rejimlerde tek değer**, şu üç korumayla:

1. **Kademe tekliği (histerezis bağlantısı):** Skor tabanlı `TRIM_25` de kademe mantığına bağlanır. Aynı `trim_level`'da tekrar `TRIM_25` yalnızca `Exit_Risk_Score ≥ last_trim_trigger_score + 3` ise mümkündür; aksi halde `WATCH`. *(AK-05 alanları gerektirir.)*
2. **Kümülatif kesim tavanı:** Kayan **5 NYSE iş günü** içinde `TRIM_25` sayısı ≤ **2** ve kümülatif satılan lot ≤ başlangıç pozisyonunun **%50**'si. Aşımda `WATCH` + `TRIM_RATE_LIMIT_HOLD`.
3. **Rejim bazlı farklılaşma YOK.** Rejim etkisi zaten `trim_score` ve `M/α` üzerinden gelir (76.11.1). İkinci bir rejim-boyutlu cooldown, tek-doğruluk-kaynağı ilkesini ve parametre disiplinini zayıflatır, overfit yüzeyini büyütür.

### 5.4 Korunacak istisnalar (aynen)
`HARD_STOP_COOLDOWN_EXEMPT: true` — Hard Stop (`C_t ≤ Stop_active`), Temel Tez Çöküşü (79A.3), Earnings Gap ≥%10 (76.8), `intraday_breach_count ≥ 2` (80.5) ve `Exit_Risk_Score ≥ 92` cooldown'a **ve** kümülatif tavana **tabi değildir**. `TRIM_50/75 = 5`, `EXIT = 10` değişmez.

### 5.5 Güncellenecek REV-D referansları
`76.11.4`, `77A Adım 8/9`, `80A.2`, `80A.3`, `85.1` (P0 SAT kriterleri), `EK-F sat.cooldown_days` + **yeni `sat.trim_rate_limit:`**, `EK-G.3/G.5` notları, `A6` (AK-10 senkronizasyonu).

---

## 6. AK-05 — ŞEMA BİRLEŞTİRME, HİSTEREZİS, PYRAMID_CANDIDATE

**Karar statüsü:** `RECOMMENDED` + `OWNER_APPROVAL_REQUIRED` (PYRAMID eşleme değişikliği)

### 6.1 Fark envanteri

| Sözleşme | Domain | Prototip | Eksik kategoriler |
|---|---|---|---|
| Pozisyon | `80A.1` **33 alan** | `EK-G.2` **24 kolon** | Maliyet (`avg_entry_cost`, `cost_basis_usd`, `unrealized_pnl_usd`), R-telemetri (`r_max_current`, `r_t_current`), lineage (`entry_decision_id`, `last_audit_decision_id`), sürüm (`config_version_at_entry`, `weights_version_at_entry`, `sat_weight_set_id`), `cooldown_type`, `last_action_date`, `lowest_price_since_entry` (Faz-2) |
| SAT kararı | `77A` JSON **29 alan** | `SatDecision` **23 alan** | `decision_id` (yalnız hash var), `timestamp_utc`, `market_regime`, `r_gain`, `current_price`, `current_quantity`, `position_status`, `cooldown_state`, `capital_rotation_candidate`, `invalidation_conditions`, `next_evaluation_trigger`, `decision_rationale`; ad farkları (`sell_fraction`↔`sell_percentage`, `profit_floor`↔`profit_floor_price`, `confidence_score`↔`confidence_level`) |
| Audit | `EK-F audit_trail_sat` **34 zorunlu** | `EK-G.4c` **5 alan** | 29 alan hiç yazılmıyor; append-only + hash zinciri yok |
| Histerezis | `76.11.2` ±3 puan | **Alan yok** | `last_exit_risk_score`, `active_score_band`, `band_entered_at`, `last_trim_trigger_score` |

### 6.2 Tek kanonik şema önerisi — **Seçenek A (tam tekilleştirme), Faz-1 çekirdek + Faz-2 uzantı**

Gerekçe: 24 alanlı sadeleştirme (B), 34 alanlı audit'i ve AK-02'nin DI/RA bileşenlerini besleyemez ⇒ kanıt zinciri kurulamaz.

**İlkeler:** (1) Domain şeması tek doğruluk kaynağı; DB kolonları ve JSON **izdüşümdür**. (2) `schema_version` zorunlu, migration geri-alma planı zorunlu (85.4). (3) Faz-2 alanları nullable + `phase_gate` etiketli; Faz-1'de `NULL/0/false` yazılır, **değer uydurulmaz**. (4) Ad tekilleştirme: `entry_price→avg_entry_price`, `initial_stop→initial_stop_level`, `current_stop→current_stop_level`, `highest_high_since_entry→highest_price_since_entry`, `confidence_score→confidence_level`; eski adlar bir sürüm **alias**, sonra `DEPRECATED`.

**Zorunlu yeni çekirdek alanlar:**

| Alan | Anlam |
|---|---|
| `schema_version` | Şema sürümü |
| `last_exit_risk_score` | Önceki çevrim skoru (histerezis) |
| `active_score_band` | Aktif bant (`HOLD…EXIT`) |
| `band_entered_at` | Banda giriş zamanı |
| `last_trim_trigger_score` | Son TRIM tetik skoru (AK-04) |
| `trim_events_5d` | Kayan 5 iş günü TRIM olayları (AK-04 cap) |
| `cooldown_type`, `last_action_date` | Cooldown tipi/zamanı |
| `entry_decision_id`, `last_audit_decision_id` | AL↔SAT↔audit lineage |
| `config_version_at_entry`, `weights_version_at_entry`, `sat_weight_set_id` | Yeniden üretilebilirlik |
| `avg_entry_cost`, `cost_basis_usd` | Gerçek maliyet tabanı (komisyon dahil) |

### 6.3 Histerezis kuralı (kesin)
- **Eskalasyon:** gecikmesiz — `Score ≥ üst bant eşiği` ⇒ ilgili aksiyon.
- **De-eskalasyon:** `Score ≤ (aktif bandın alt eşiği − 3)` **VE** bu koşul **2 ardışık değerlendirme çevrimi**.
- **Muafiyet:** `Score ≥ 92`, Hard Stop, Temel Çöküş, Earnings Gap ≥%10, Collar ≥2 ⇒ histerezis uygulanmaz.
- **Örnek:** bant [65,75); 70→68 bant korunur; 68→62 (≤62) iki çevrim ⇒ `WATCH`.

### 6.4 PYRAMID_CANDIDATE — kesin karar
**Faz-1: aksiyon uzayından çıkarılır; `HOLD` + `PYRAMIDING_DISABLED_HOLD` olarak eşlenir.** Yeni bayrak **`ENABLE_PYRAMIDING: false`**.

> **Açık çelişki bildirimi:** REV-D `77 Adım 13` notu ve `ACIK_KONULAR AK-05` geçici olarak `BUY_CANDIDATE` eşlemesini öneriyor. Bu, aynı matrisin `BUY_CANDIDATE` ön koşulu olan **"açık pozisyon yok"** ile çelişir ve Faz-1'de mevcut pozisyona risk ekler. Öneri: geçici eşleme **`HOLD`** olarak düzeltilsin. *(Ürün davranışını değiştirdiği için owner onayı.)*

**Faz-2:** ayrı kapı — `ENABLE_PYRAMIDING=true` + `CALIBRATED` + `PHASE_1_CORE_ONLY=false` + kendi ablation/paper kanıtı + `77 Adım 13`'e resmî satır + ağırlık/faktör limitlerinin yeniden kontrolü.

### 6.5 Sabitlerin parametre sözleşmesine taşınması

| Sabit | Karar |
|---|---|
| `10.0` crowding | AK-03: `crowding_contribution_max_points` (CANDIDATE, asym-gated) |
| `0.999` struct tavanı | `sat.asymmetric_tpsl.STOP_STRUCT_CLOSE_CAP_MULT` |
| `0.80` WATCH daraltma | **Ayrı** `sat.exit_risk_score.WATCH_STOP_TIGHTEN_FACTOR` (valuation `STOP_TIGHTEN_FACTOR` ile aynı adı paylaşmasın — iki farklı mekanizma) |
| `1.15` varsayılan hedef | **Kaldırılır.** Hedef yoksa `TARGET_MISSING`, front-run TP çalışmaz, `effective_rr_net=null` |
| `50_000_000` varsayılan ADV | **Kaldırılır.** `ADV_UNKNOWN` ⇒ muhafazakâr **LOW_LIQ** varsayımı |
| `0.015` varsayılan medyan spread | **Kaldırılır.** `SPREAD_UNKNOWN` ⇒ LOW_LIQ |
| `100 − exit_risk·0.5` confidence | **Kaldırılır / `null`.** Kalibre edilmemiş güven yüzdesi 85.2'ye aykırı ve AK-02 ile çelişen ikinci ölçüt |

Gerekçe: iyimser varsayılanlar 74 İlke 4 / 76.7.1 / 76.12 "veri uydurma yasağı" ihlalidir; bilinmeyen girdi **muhafazakâr** ele alınır.

### 6.6 Açık pozisyonda `Effective_RR_Net` semantiği
`EK-G.3` açık pozisyonda `entry=pos.entry_price`, `stop=new_stop` çağırıyor ⇒ **girişten kalan R/R**; ayrıca `c_round_trip` kullanımı giriş maliyeti **batık** olduğundan yanlış maliyet tabanı üretir.

| Metrik | Formül | Kullanım |
|---|---|---|
| `entry_based_rr_net` | `(Target_blended − Entry − c_round_trip)/((Entry − Stop_active) + c_round_trip)` | **Yalnızca telemetri/audit** |
| `forward_rr_net` | `(Target_blended − C_t − c_exit)/((C_t − Stop_active) + c_exit)` | Rotasyon `U_i`, koruma değerlendirmesi |

**Güvenlik kuralı:** `effective_rr_min = 1.5` **yalnızca yeni giriş (AL Adım 10)** kapısıdır. Açık pozisyonda **risk azaltıcı** TRIM/EXIT, R/R kapısına tabi tutulamaz — aksi halde düşük R/R koruyucu satışı engeller ve sermaye koruma/monotonluk ilkesiyle çelişir.

### 6.7 REV-D değişiklik listesi
`80A.1`, `80A.6`, `77A` JSON, `76.11.2` (histerezis), `77 Adım 13` (PYRAMID→HOLD), `78A.7`/`79.2` (iki R/R + maliyet tabanı), `EK-F` (`ENABLE_PYRAMIDING`, `WATCH_STOP_TIGHTEN_FACTOR`, `STOP_STRUCT_CLOSE_CAP_MULT`, audit 34 alan zorunluluğu), `EK-G.2/3/4c` notları, `85.1` (audit tam alan kabulü).

---

## 7. AK-06 — HİSSE EVRENİ, SEC VERİLERİ VE PORTFÖY MUTABAKATI

**Karar statüsü:** Politika `RECOMMENDED` · Veri mutabakatı **`EXTERNAL_DATA_REQUIRED`**

### 7.1 Nihai evren kabul/ret politikası (sıralı, hepsi AND)

| # | Kapı | Ret kodu |
|---|---|---|
| 1 | `instrument_type = EQUITY` (ETF/warrant/opsiyon/OTC hariç) | `INSTRUMENT_OUT_OF_SCOPE` |
| 2 | NASDAQ **veya** S&P 500 bileşeni (PIT üyelik) | `UNIVERSE_OUT_OF_SCOPE` |
| 3 | `MIN_PRICE_USD ≥ 5.0` | `PRICE_BELOW_MIN` |
| 4 | `MIN_ADV_USD ≥ 20.000.000` (20G, USD) | `ADV_BELOW_MIN` |
| 5 | `MIN_HISTORY_DAYS ≥ 252` | `HISTORY_INSUFFICIENT` |
| 6 | ticker + exchange + CIK/entity eşleşmesi | `IDENTITY_UNVERIFIED` |
| 7 | `available_at ≤ decision_time`, `quality_status = VALID` | `DATA_QUALITY` |

**Minimum fiyat kararı: `$5.0` sıkı uygulanır, istisna listesi YOK.** Gerekçe: (i) EK-F tek kanonik değer; (ii) $5 altı nameselerde `Wick_Penetration`/`Spread_avg` proxy güvenilirliği düşer (76.11.7 "INFERRED" sınırı); (iii) fiyat ve ADV filtrelerini birlikte gevşetmek mikro-yapı riskini iki kez gevşetmek olur. **`ACHR` ve `TE` ana evrende değil**, NWR/izleme sandbox'ında kalır. *(Fiyatlar referans dokümanlardan; 2026-12-08 itibarıyla doğrulanmamıştır.)*

### 7.2 41/42/45/46 sayım farklarının yönetimi
**Kural: Ana evren sayısı = `APPROVED` kayıt sayısıdır; watchlist/NWR sayıları asla evren sayısı olarak raporlanamaz.** Tek `asof_date` + `snapshot_id` üzerinde sembol bazlı set-fark tablosu:

| Kategori | Sonuç |
|---|---|
| Çift hisse sınıfı (ör. GOOGL/GOOG) | 2 ticker, **1 issuer** (konsantrasyon issuer bazlı) |
| Kapsam dışı borsa / endeks | Ret #2 |
| Fiyat < $5 | Ret #3 |
| ADV < $20M | Ret #4 |
| Geçmiş < 252 gün | Ret #5 |
| ETF/enstrüman | Ret #1 |
| Kimlik belirsiz (`NATL`, `TE`, `SKHY`) | Ret #6 → `REVIEW_REQUIRED` |
| Yalnız NWR | Ana evrene girmez |

**Kapanış koşulu:** `41 = APPROVED + Σ(ret kategorileri) + NWR_only` aritmetik olarak kapanmalı; kapanmazsa `UNIVERSE_RECONCILIATION_FAILED` ⇒ yeni pozisyon yok.

### 7.3 SEC/EDGAR birincil doğrulama prosedürü

| Doğrulanacak | Birincil belge | Zorunlu alanlar |
|---|---|---|
| Kimlik | EDGAR `company_tickers` / `submissions` | CIK, entity adı, borsa, ticker geçerlilik tarihi |
| Yıllık finansal | 10-K / **20-F veya 40-F** (yabancı issuer) | accession no, filing date, dönem, `available_at` |
| Çeyrek / EPS | 10-Q veya **8-K Item 2.02 + EX-99** | diluted EPS, hisse sayısı, dönem |
| ADS/ADR oranı | 20-F / F-1 / F-6 + **deposit agreement** | ADS:ordinary oranı, değişim tarihi |
| Earnings tarihi | 8-K Item 2.02 / IR takvimi | tarih, saat, seans (BMO/AMC) |
| Kurumsal aksiyon | 8-K / borsa bildirimi | split oranı, ex-date, temettü |

Kurallar: ikincil portal birincil sayılmaz; **ADS oranı ve EPS için iki bağımsız teyit**; `accession_number + filing_date + available_at + source` olmadan `COMPLETE_VERIFIED` yok; `UNVERIFIED/PARTIAL` ⇒ skorlamada kullanılmaz, `WAIT("DATA_QUALITY")`.

### 7.4 GOOGL / DDOG / SKHY / META — bu oturumdaki durum

| Sembol | Yapısal değerlendirme | Doğrulandı mı? |
|---|---|---|
| GOOGL | Alphabet Class A; NASDAQ; S&P 500; GOOG ile aynı issuer | **Hayır** — güncel fiyat/ADV/10-Q/8-K gerekir |
| DDOG | Datadog Class A; NASDAQ; endeks üyeliği PIT doğrulanmalı | **Hayır** |
| **SKHY** | **Bu oturumda doğrulanmış bir issuer/CIK'e çözülemedi.** ADR/ADS veya OTC olabilir; OTC ise Faz-1 kapsam dışı | **Hayır** — `IDENTITY_UNVERIFIED`; hiçbir EPS/ADS oranı varsayılmaz |
| META | Meta Platforms Class A; NASDAQ; S&P 500 | **Hayır** |

**Hiçbirinin finansal verisi, EPS'i, ADS oranı veya fiyatı bu raporda doğrulanmış olarak kullanılmamıştır.**

### 7.5 Portföy mutabakat kuralları

| Kural | Öneri |
|---|---|
| Kaynak önceliği | Broker ekstresi > manuel kayıt; çelişkide `CONFLICT` (sessiz seçim yok) |
| Zorunlu alanlar | sembol, taraf, miktar, fiyat, tarih/saat+tz, para birimi, komisyon/vergi, hesap id |
| Tolerans | miktar **tam eşit**; maliyet ±`$0.01/pay` veya ±%0.5 (küçük olan); nakit ±`$1` |
| Uyumsuzluk | `RECONCILIATION_REQUIRED` ⇒ yeni pozisyon yok; SAT yalnızca öneri, mevcutlar `HOLD` |
| 60G korelasyon | ≥60 örtüşen PIT günlük getiri, CA düzeltilmiş; eksikse **`UNKNOWN`** (sıfır varsayılmaz) |
| Konsantrasyon | Issuer/GICS sektör ≤%25, faktör ≤%30. GOOGL+META aynı GICS sektöründe; DDOG teknoloji; SKHY (doğrulanırsa) yarı-iletken ⇒ **faktör örtüşmesi yüksek olası** |
| Sayısal sonuç | **Hesaplanamadı** — gerçek ağırlık/maliyet/ekstre yok |

### 7.6 Şu an doğrulanamayan maddeler
`EXTERNAL_DATA_REQUIRED`: 41/42/45/46 sembol setleri ve fiyatları; ACHR/TE/NATL/SKHY kimlik+fiyat; GOOGL 8-K, DDOG Q3, SKHY F-1/20-F ADS/EPS; 4 hisseli portföy maliyet/miktar/nakit; 60G korelasyon; S&P 500 PIT üyeliği.
**Gerekli artefaktlar:** EDGAR accession listesi + belge快照, borsa PIT üyelik dosyası, resmi EOD fiyat/hacim serisi (≥252 gün), broker ekstresi + hesap snapshot'ı, kurumsal aksiyon takvimi.

---

## 8. AK-07 — DATA SANITY GUARD VE GÜNLÜK FİYAT SIÇRAMASI

**Karar statüsü:** `RECOMMENDED` + `OWNER_APPROVAL_REQUIRED` (eşikler) + `RUNTIME_VALIDATION_REQUIRED`

### 8.1 Mevcut durum
`80A.4`: eksik bar / CA hatası / >24 saat eski veri ⇒ `HOLD + SAT_DATA_WARNING`, Hard Stop dahil zorla satış yok. `EK-G.3`'te `available_at > now`, `bool`, NaN/Inf, `≤0`, `quality_status` kontrolleri **var**; **günlük sıçrama eşiği EK-F'te yok**.

### 8.2 %35 mi 6σ mı?

| Kriter | Mutlak %35 | 6σ | **Kombinasyon (önerilen)** |
|---|---|---|---|
| Düşük vol hissede imkânsız sıçrama | Yakalar | Yakalar (gürültüye duyarlı) | Yakalar |
| Yüksek vol (`ATR%>8`) normal hareket | **Yanlış alarm** | Tolere eder | Tolere eder |
| Kalın kuyruk | Etkilenmez | Normal varsayımıyla yanlış alarm | **Robust MAD** ile azaltılır |
| Split glitch (1:4 ⇒ −%75) | Yakalar | Yakalar | + oran testi |
| Geçmiş <60 gün | Çalışır | Çalışmaz | Mutlak-only fallback |

**Karar: iki eşik `OR`; kurumsal aksiyon/earnings açıklaması `AND-NOT` ile dışlanır.** σ **robust** (medyan ± `1.4826·MAD`), 60 günlük pencere; normal dağılım varsayımı **yapılmaz**.

### 8.3 Nihai kontrol (sıralı)

**Aşama 0 — Yapısal bütünlük:** NaN/Inf/bool, `close ≤ 0`, `high < low`, `close ∉ [low,high]`, `volume=0` iken fiyat değişimi, eksik bar (`tolerance 0`), `available_at > decision_time`, `quality_status ≠ VALID`, stale >24h.

**Aşama 1 — Kurumsal aksiyon ön kontrolü (her sıçramadan ÖNCE):** `P_t/P_{t−1} ≈ 1/n` veya `n` (`n ∈ 2..20`, tolerans %0.5) ⇒ **öncelikle düzeltilmemiş split şüphesi**; CA takvimi + sağlayıcı `corporate_action_unadjusted` bayrağı + ex-date çapraz kontrolü. Doğrulanmış CA ⇒ seri düzeltilir, **satış üretilmez**, `CA_RECONCILIATION_APPLIED`.

**Aşama 2 — Sıçrama testi (CA yoksa):**
```
suspect_jump = (|r_1d| > 0.35) OR (|r_1d − median_60| > 6.0 · sigma_MAD_60)
```
σ için ≥60 gözlem zorunlu; eksikse **yalnızca mutlak eşik** + ikincil kaynak fiyat teyidi.

**Aşama 3 — Gerçek olay ayrımı:** doğrulanmış earnings/haber olayı (8-K Item 2.02, IR takvimi, 76.8 penceresi) varsa bu **veri hatası değildir** ⇒ `76.8` protokolü (`>%5` alarm, `>%10` kapat, Core muaf). CA yok **VE** olay yok **VE** `suspect_jump` ⇒ veri şüphesi.

**Aşama 4 — Çapraz kaynak:** `|p_primary − p_secondary|/p_primary > 0.003` ⇒ `CONFLICT`.

### 8.4 Motor davranışı

| Durum | Aksiyon |
|---|---|
| Aşama 0/1/2/4 şüphesi | **`HOLD + SAT_DATA_WARNING`**; Hard Stop ve zorunlu satış kesicileri askıda; `DATA_SANITY_GUARD_ACTIVATED` |
| Doğrulanmış earnings gap | 76.8 protokolü (guard değil) |
| Doğrulanmış CA | Düzeltme + normal akış |
| Guard **2 ardışık iş günü** sürerse | `RECONCILIATION_REQUIRED` + `ACTION_REQUIRED` — **süresiz körlük yasak** |
| Guard aktifken portföy Kill Switch | **Çalışır** (doğrulanmış equity/MTM ile) — guard hisse düzeyi, KS portföy düzeyi (80.5) |
| Manuel risk azaltımı | Guard **engellemez** (74 İlke 3) |

**Risk notu:** `80A.4` Hard Stop'u devre dışı bıraktığı için gerçek bir çöküşün "glitch" sanılması koruma körlüğü yaratır. 2 gün sınırı + manuel eskalasyon + doğrulanmış earnings istisnası bunu sınırlar; **tam kapatma runtime testiyle doğrulanmalıdır.**

### 8.5 EK-F `sat.data_sanity_guard:` önerilen parametreler

| Parametre | Değer | Statü |
|---|---|---|
| `MAX_1D_ABS_RETURN_CHECK_PCT` | 0.35 | OWNER_APPROVAL_REQUIRED |
| `MAX_1D_ROBUST_SIGMA_JUMP` | 6.0 | OWNER_APPROVAL_REQUIRED |
| `SIGMA_WINDOW_DAYS` / `MIN_SIGMA_OBS` | 60 / 60 | RECOMMENDED |
| `SIGMA_METHOD` | `MEDIAN_MAD_1.4826` | RECOMMENDED |
| `SPLIT_RATIO_TOLERANCE_PCT` / `SPLIT_RATIO_INT_RANGE` | 0.005 / [2,20] | RECOMMENDED |
| `CROSS_SOURCE_PRICE_TOLERANCE_PCT` | 0.003 | RECOMMENDED |
| `EARNINGS_GAP_EXEMPT` | true | RECOMMENDED |
| `GUARD_ACTION` | `HOLD_SAT_DATA_WARNING` | 80A.4 ile uyumlu |
| `GUARD_MAX_CONSECUTIVE_DAYS` | 2 | OWNER_APPROVAL_REQUIRED |
| `GUARD_ESCALATION` | `RECONCILIATION_REQUIRED` | RECOMMENDED |

Değişecek bölümler: `80A.4`, `76.8`, `76.12`, `EK-F data_sanity_guard`, `EK-G.3` notu, `81A.2`.

---

## 9. KONULAR ARASI ETKİLEŞİM VE BAĞIMLILIKLAR

| Bağımlılık | Yön | Açıklama |
|---|---|---|
| **AK-02 → AK-01** | Kritik yol | Gate matematiksel olarak geçilemezken canlı onay zinciri 3. kapıda tıkalı. AK-02 çözülmeden AK-01 işlevsel değil |
| **AK-03 → AK-02** | İzolasyon | Kalite formülü skordan bağımsız tasarlandı ⇒ crowding katsayısı kaliteyi kaydırmaz |
| **AK-05 → AK-04** | Zorunlu ön koşul | `last_trim_trigger_score`, `trim_events_5d`, `active_score_band` olmadan 1 günlük cooldown korumaları uygulanamaz |
| **AK-05 → AK-02** | Zorunlu ön koşul | DI/RA bileşenleri 34 alanlı audit'ten beslenir; 5 alanlı prototiple kalite hesaplanamaz |
| **AK-05 → AK-01** | Kanıt bağı | İmzalı onay `config_hash` + `decision_id` lineage gerektirir |
| **AK-07 → AK-02** | Örneklem | Guard altındaki çevrimler **sinyal sayılmaz**; `PENDING_SAMPLE` ayrı raporlanır. Örneklem baskısı eşik düşürme gerekçesi **değildir** |
| **AK-06 → AK-03/AK-07** | Girdi kalitesi | ADV/spread/CA takvimi doğrulanmamışsa crowding ve sıçrama testi güvenilmez ⇒ `UNKNOWN`/muhafazakâr yol |
| **AK-06 → AK-01** | Kapsam kilidi | Evren mutabakatı kapanmadan canlı yetki verilmez (`UNIVERSE_INVALID`) |
| **AK-04 ↔ AK-05** | Tutarlılık | TRIM geri döndürülemez + PYRAMID=HOLD ⇒ Faz-1'de pozisyon yalnızca azalabilir; kâr koruma tasarımıyla **bilinçli** tutarlılık |

**Önerilen karar sırası:** AK-05 → AK-03 → AK-04 → AK-07 → AK-02 → AK-01; AK-06 paralel ve sürekli.

---

## 10. REV-D'DE DEĞİŞTİRİLMESİ GEREKEN BÖLÜM VE PARAMETRELER (TOPLU)

| Bölüm / Ek | Değişiklik | Tip | AK |
|---|---|---|---|
| `74 İlke 3` | Kalıcı yetki vs süreli istisna ayrımı | Metin | 01 |
| `76.11.0` | 3→5 koşul (+ablation/backtest kanıtı, +güvenlik kapısı), oto-geri kilitleme, "asym kapalıyken crowding=0" | Kural | 01,03 |
| `76.12` | Ed25519/HMAC ayrımı, kanonik serileştirme, TTL/nonce/iptal/quorum, `len(sig)` yasağı | Kural | 01 |
| **Yeni** `EK-F live_authorization:` | `SIGNATURE_ALG=Ed25519`, `QUORUM=2/3`, `OVERRIDE_TTL_MIN=15`, `RELEASE_TTL_H=24`, `CLOCK_SKEW_SEC=60`, `KEY_ROTATION_DAYS=90`, `NONCE_STORE_REQUIRED=true`, `BIND_FIELDS[]` | Yeni blok | 01 |
| `85.1` | Kalite tanımı, olgunlaşma, rolling-100, LCB, çeşitlilik, rejim kapsamı, onay nesnesi | Kural | 01,02 |
| **Yeni** `EK-F paper_gate_quality:` | `W_PCR .30 / W_WF .25 / W_EF .20 / W_DI .15 / W_RA .10`, `MATURATION_BD=10`, `WF_HORIZON_BD=5`, `PCR_KAPPA_ATR=2.0`, `WINDOW=100`, `MIN_MATURED=75`, `MIN_MEAN=0.70`, `MIN_LCB95=0.65`, `MIN_DI=0.95`, `MIN_RA=0.98`, `MIN_WF=0.70`, `MIN_POSITIONS=20`, `MIN_SYMBOLS=10`, `MIN_ADVERSE_REGIME=15` | Yeni blok | 02 |
| `78A.7` | `PPR` ↔ `SAT_PCR` terminoloji tekilleştirmesi | Metin | 02 |
| `78A.8` | Crowding kapılama; tek başına EXIT yasağı korunur | Kural | 03 |
| `EK-F sat.asymmetric_tpsl` | `crowding_contribution_max_points` (CANDIDATE), `STOP_STRUCT_CLOSE_CAP_MULT=0.999` | Yeni param | 03,05 |
| `76.11.4`, `77A Adım 8/9`, `80A.2/3`, `85.1` | TRIM_25=1 gün + kademe tekliği + 5 gün/%50 cap + istisnalar | Kural | 04 |
| **Yeni** `EK-F sat.trim_rate_limit:` | `MAX_TRIM25_PER_5BD=2`, `MAX_CUM_SELL_PCT_5BD=0.50`, `EXEMPT_SCORE_MIN=85`, `RETRIGGER_HYSTERESIS=3` | Yeni blok | 04,05 |
| `80A.1`, `80A.6`, `77A` JSON | Kanonik şema v1, alias tablosu, `schema_version`, Faz-2 nullable uzantı | Şema | 05 |
| `76.11.2` | ±3 histerezis (2 çevrim + muafiyetler) | Kural | 05 |
| `77 Adım 13` | `PYRAMID_CANDIDATE → HOLD` (mevcut REV-D notu düzeltmesi) | Kural | 05 |
| `EK-F feature_flags` | **`ENABLE_PYRAMIDING: false`** | Yeni param | 05 |
| `EK-F sat.exit_risk_score` | `WATCH_STOP_TIGHTEN_FACTOR=0.80` (ayrı) | Yeni param | 05 |
| `78A.7`, `79.2`, `EK-G.3` | `entry_based_rr_net` / `forward_rr_net`; RR kapısı yalnız AL; açık pozisyonda `c_exit` | Formül | 05 |
| `EK-G.3 / G.4c` | `1.15`, `50_000_000`, `0.015`, `100−score·0.5` **kaldırılır**; fail-closed | Kural | 05 |
| `EK-F audit_trail_sat` | 34 alan zorunluluğu gerçek kabul kriterine bağlanır + hash zinciri | Kural | 05,01 |
| `76.7`, `76.7.1` | 7 kapılı evren, ret kodları, set-fark mutabakatı, issuer-bazlı konsantrasyon | Kural | 06 |
| `76.9`, `76.12` | SEC birincil belge tablosu, ADS/EPS çift teyit, `accession_number` | Metin | 06 |
| `79.3`, `79A.5`, `80A.5` | Mutabakat toleransları, `RECONCILIATION_REQUIRED`, korelasyon `UNKNOWN` | Kural | 06 |
| `80A.4`, `76.8`, `76.12` | 4 aşamalı guard, CA ön kontrol, earnings istisnası, 2 gün eskalasyon | Kural | 07 |
| `EK-F sat.data_sanity_guard:` | §8.5'teki 12 parametre | Yeni param | 07 |
| `81A.2`, `85.1` | §11 test senaryoları | Kabul | Tümü |
| `EK-E.3.2`, `85.5`, `86.4` | Statü güncellemesi — kod kanıtı olmadan `IMPLEMENTED` **yok** | Statü | Tümü |

**Bilinçli olarak değişmeyenler:** tüm güvenlik bayrakları, `TRIM_50/75=5`, `EXIT=10`, `MIN_EDGE_SAFETY_MARGIN=0.002`, `effective_rr_min=1.5` (yalnız AL), `W-2026-11-B`, `SAT-W-2026-12-A`, `M/α` rejim tablosu, Kill Switch 5 durum, KISIM I–V tarihsel iz.

---

## 11. GERÇEK UYGULAMA / TEST GEREKTİREN MADDELER

Bu rapor **hiçbirini koşmamıştır**; tümü `RUNTIME_VALIDATION_REQUIRED`.

| # | Doğrulama | AK | Kabul ölçütü |
|---|---|---|---|
| 1 | İmza: geçersiz/kısa imza, iptal anahtar, yanlış `config_hash`/ortam, TTL aşımı, saat kayması, nonce replay, quorum eksiği | 01 | 10/10 **fail-closed** + audit |
| 2 | Kalite yeniden üretilebilirliği (audit'ten DI/RA) | 02 | Aynı `decision_id` ⇒ aynı `Q_i` (bit düzeyi) |
| 3 | Olgunlaşma/pencere: 5/10 iş günü, NYSE tatil takvimi, rolling kayma, PENDING dışlama | 02 | Sınır günlerinde off-by-one yok |
| 4 | LCB + çeşitlilik kapıları | 02 | n=74 ⇒ unlock yok; n=75 + tüm kapılar ⇒ READY |
| 5 | Crowding regresyonu **üç konfigürasyonda** | 03 | asym=false: Δ=0.00; asym=true: beklenen fark |
| 6 | Δ=0.785714 kök-neden testi (`0.22/0.84`) | 03 | Katsayı kapalıyken fark 0 |
| 7 | Ardışık TRIM_25 (skor 65–74, 5 gün) | 04+05 | Kümülatif ≤%50; 3.+ TRIM ⇒ `WATCH` |
| 8 | Histerezis 70→68→62 (2 çevrim) | 05 | Bant korunur, sonra `WATCH` |
| 9 | Açık pozisyon + AL BUY | 05 | `HOLD + PYRAMIDING_DISABLED_HOLD`; ek alım yok |
| 10 | `target_price`/ADV/spread eksik | 05 | Uydurma yok; `*_UNKNOWN`; muhafazakâr yol |
| 11 | İki R/R metriği; RR kapısının TRIM'i engellemediği | 05 | Koruyucu satış bloke olmaz |
| 12 | Guard: 1:4 split, −%40 glitch, gerçek earnings −%18, `ATR%>9` normal −%30 | 07 | İlk ikisi HOLD+WARNING; üçüncüsü 76.8; dördüncüsü normal |
| 13 | Guard 2 gün eskalasyonu + KS'nin çalışması | 07 | `RECONCILIATION_REQUIRED`; KS aktif |
| 14 | Evren set-fark mutabakatı | 06 | Aritmetik kapanış; aksi halde yeni pozisyon yok |
| 15 | Portföy toleransları ve `CONFLICT` | 06 | Sessiz seçim yok |
| 16 | 34 alan append-only audit + hash zinciri + atomik transaction | 05 + AK-08 | Zincir doğrulaması; kısmi yazma yok |
| 17 | 81A 4'lü ablation (PIT veri + `backtest_engine`) | AK-09 | PBO<0.50, DSR≥0, D−A>0 — **koşulmadı** |

---

## 12. NİHAİ KARAR TABLOSU

| AK | Nihai karar (özet) | Birincil statü | İkincil statü | Kilit etkisi | Ön koşul |
|---|---|---|---|---|---|
| **01** | Katmanlı: kalıcı yetki statik YAML+GitOps; süreli istisna Ed25519 2/3 + TTL/nonce/binding; HMAC yalnız servis-içi; `len(sig)` yasak; 5 koşul + oto-geri kilit | `RECOMMENDED` | `OWNER_APPROVAL_REQUIRED`, `RUNTIME_VALIDATION_REQUIRED` | `LIVE=false` korunur | AK-02, AK-05, AK-08 |
| **02** | Skor tabanlı kalite kaldırılır; `Q = .30 PCR + .25 WF + .20 EF + .15 DI + .10 RA`; rolling-100 olgunlaşmış; ≥75 + LCB95≥0.65 + bileşen tabanları; kalıcı depo | `RECOMMENDED` | `OWNER_APPROVAL_REQUIRED`, `RUNTIME_VALIDATION_REQUIRED` | Değişmez | AK-05 |
| **03** | Crowding yalnız üçlü asimetrik koşulda; Faz-1 ve asym=false'da katkı **0**; katsayı EK-F `CANDIDATE`; Δ=0.79 kanıtlandı | `RECOMMENDED` | `OWNER_APPROVAL_REQUIRED`, `RUNTIME_VALIDATION_REQUIRED` | `ENABLE_ASYMMETRIC_TPSL=false` korunur | — |
| **04** | `TRIM_25 = 1` NYSE iş günü, **tek değer**; + kademe tekliği (+3) + 5 günde ≤2 olay / ≤%50; istisnalar aynen | `RECOMMENDED` | `OWNER_APPROVAL_REQUIRED`, `RUNTIME_VALIDATION_REQUIRED` | Değişmez | AK-05 alanları |
| **05** | Tek kanonik şema v1; ±3 histerezis 2 çevrim; **PYRAMID→HOLD** + `ENABLE_PYRAMIDING=false`; sabitler EK-F'e veya kaldırılır; iki R/R metriği, RR kapısı yalnız AL | `RECOMMENDED` | `OWNER_APPROVAL_REQUIRED`, `RUNTIME_VALIDATION_REQUIRED` | Değişmez | — |
| **06** | 7 kapılı sıkı evren; **$5 altı istisnasız ret**; ana evren = APPROVED; SEC birincil + ADS/EPS çift teyit; `UNVERIFIED → WAIT`; mutabakat toleransları | **`EXTERNAL_DATA_REQUIRED`** | Politika `RECOMMENDED` | Değişmez | EDGAR + broker verisi |
| **07** | 4 aşamalı guard; CA ön kontrol; `%35 OR 6σ_MAD60`; earnings 76.8'e; `HOLD+SAT_DATA_WARNING`, 2 gün sonra eskalasyon; KS çalışır | `RECOMMENDED` | `OWNER_APPROVAL_REQUIRED`, `RUNTIME_VALIDATION_REQUIRED` | Değişmez | CA takvimi, ikinci fiyat kaynağı |

---

### Kapanış — dürüstlük sınırları
- Bu rapor **tasarım kararıdır**; kod, depo, CI/pytest, PostgreSQL, walk-forward veya canlı veri koşumu yapılmamıştır. Sistem statüsü `SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED / CANLI İŞLEME HAZIR DEĞİL` olarak kalır.
- AK-06 kapsamındaki hiçbir sembol, fiyat, EPS, ADS oranı veya portföy değeri **doğrulanmış olarak sunulmamıştır**.
- Sayısal eşikler (`0.35`, `6σ`, `0.70/0.65`, kalite ağırlıkları, TTL, quorum) **ampirik olarak kalibre edilmemiştir**; gerekçeleri yapısal/mantıksaldır, owner + runtime kanıtı gerektirir.
- **Anılan dış referanslar (canlı doğrulanmamış, bilgi tabanı kaynaklı):** RFC 8032 (Ed25519/EdDSA, 2017); FIPS 186-5 (2023); RFC 2104 (HMAC, 1997); RFC 8785 (JSON Canonicalization Scheme, 2020); SEC EDGAR API dokümantasyonu (`data.sec.gov` submissions/companyfacts); NYSE seans/tatil takvimi (nyse.com); Bailey & López de Prado, "The Deflated Sharpe Ratio" (2014); López de Prado ve ark., backtest overfitting / PBO çalışmaları (2015–2018). Kullanım öncesi sürüm/tarih ve erişilebilirlik doğrulanmalıdır.
- Bu belge yatırım tavsiyesi içermez; ARFEZ AI deneysel bir araştırma sistemidir.
