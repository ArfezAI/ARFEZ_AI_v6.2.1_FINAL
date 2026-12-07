# ARFEZ AI v6.2.1-REV-D — AK-01–AK-07 TASARIM KARARLARI VE ŞARTNAME OLGUNLAŞTIRMA RAPORU

**Bağlayıcı Kaynak:** `ARFEZ_AI_MASTER_SPEC_v6.2.1_REV-D.md` (8.924 satır, UTF-8)  
**Destekleyici Kaynaklar:** `ARFEZ_AI_REV-D_ACIK_KONULAR.md`, `ARFEZ_AI_REV-D_DEGISIKLIK_LISTESI.md`, `ARFEZ_AI_REV-D_DENETIM_RAPORU.md`, `ARFEZ_AI_REV-D_SON_TUTARLILIK_DENETIMI.md`, `ARFEZ_v8_0_DENETIM_ENVANTERI.md`  
**Tarih:** 2026-12-07  
**Değişmez Güvenlik Kilitleri (Korunmuştur):** `LIVE_EXECUTION_ALLOWED: false`, `AUTO_EXECUTE_DEFAULT: false`, `PHASE_1_CORE_ONLY: true`, `ENABLE_ASYMMETRIC_TPSL: false`, `ENABLE_CAPITAL_ROTATION: false`, `ENABLE_S_VOLUME_INST: false`, `ENABLE_S_VALUATION: false`.

---

## 1. YÖNETİCİ ÖZETİ VE GENEL KARAR

REV-D ana şartnamesinde açık bırakılan **AK-01–AK-07** tasarım ve mutabakat başlıklarının tamamı, mevcut güvenlik kilitleri (`PHASE_1_CORE_ONLY = true`, `LIVE_EXECUTION_ALLOWED = false`) korunarak teknik, nicel ve operasyonel açıdan değerlendirilmiş ve her biri için uygulanabilir nihai karar taslağı üretilmiştir:

- **Tasarımsal olarak netleştirilen teknik kararlar (`RECOMMENDED` + sahip/runtime kapıları):**
  - **AK-01:** Statik `config/thresholds.yaml` kilidi (`LIVE_EXECUTION_ALLOWED: false`) **artı** runtime `AuthorizationService` (Ed25519 2/3 quorum, TTL, tekil `nonce` ve anahtar rotasyonu) ile çift katmanlı savunma mimarisi.
  - **AK-02:** Hatalı `1 - Exit_Risk_Score/200` metriğinin yerini alacak **10 iş günü gerçekleşme ufuklu ex-post çok bileşenli kalite formülü** + kalıcı veritabanı arşivi üzerinde **kayar `100` sinyallik (`rolling 100`) pencere**.
  - **AK-03:** Geriye dönük uyumluluk kilidi gereği `PHASE_1_CORE_ONLY=true` veya `ENABLE_ASYMMETRIC_TPSL=false` veya `ENABLE_S_VOLUME_INST=false` iken `crowding_score` katkısının kesinlikle `0.0` tutulması (`20.31 != 19.52` sapmasının kapatılması); `10.0` katsayısının yalnızca Faz-2 + `81A` ablation doğrulaması sonrası aktif edilmesi.
  - **AK-04:** `TRIM_25` cooldown süresinin `1 NYSE iş günü` olarak korunması ve **aynı/alt kademede ardışık gün tekrarını önleyen kademe-kilidi (`SAME_OR_LOWER_TRIM_REPEAT_BLOCKED`)** eklenmesi; `TRIM_50/75`, `EXIT`, Hard Stop ve istisnaların serbest bırakılması.
  - **AK-05:** `80A.1` tabanlı **36 alanlı `PositionState`**, **31 alanlı `SatDecision`** ve **34 alanlı `audit_trail_sat`** tek kanonik sözleşmesi; aşağı yönlü `±3` histerezis kuralı; `ENABLE_PYRAMIDING: false` güvenli bayrağı; `EK-G.3/G.4c` sabitlerinin `EK-F`'e taşınması (sahte `1.15` hedef çarpanının kaldırılması); açık pozisyonda `Effective_RR_Net`'in `close_t` bazlı kalan R/R telemetrisine dönüştürülmesi.
  - **AK-07:** Eksik/NaN/PIT/24s kontrollerine ek olarak **kurumsal aksiyon oran çapraz kontrolü** ve **`(|r_1d| > 0.25) AND (|r_1d| > 6.0 * max(σ_20d, 0.015))`** çift koşullu sıçrama filtresi + ikincil kaynak teyitli gerçek bilanço (`76.8`) istisnası.
- **Dış veri olmadan sonuçlandırılamayan başlık (`EXTERNAL_DATA_REQUIRED`):**
  - **AK-06:** Evren ret/kabul kuralı (`$5` altı `ACHR`/`TE`, ETF `GLD`/`EMXC` ve kimliği belirsiz `NATL`/`TE` ana evrenden dışlanır; NWR `19` yardımcı katmandır) ve SEC EDGAR `CIK/8-K/10-Q/20-F/F-1` prosedürü kesinleştirilmiştir; ancak `41/42/45/46` fiili sembol mutabakatı, `GOOGL`/`DDOG`/`SKHY`/`META` XBRL değerleri, `SKHY` ADS oranı ve 4 hisseli kullanıcı portföyünün gerçek ekstre doğrulaması canlı SEC ve broker verisi olmadan sonuçlandırılamaz.

---

## 2. AK-01 — CANLI İŞLEM YETKİLENDİRME MİMARİSİ

### 2.1. REV-D Mevcut Durumu ve Önemi
- **Mevcut Durum:** `EK-F` (`L6583`) ve `Bölüm 76.11.0` (`L3794`, `L3799–3804`) `LIVE_EXECUTION_ALLOWED: false` statik kilidini koyar ve açılış için 3 şart sayar (`PaperTradingGate` + kriptografik imzalı Risk Komitesi onayı + resmi `thresholds.yaml` commit'i). `85.1` (`L5997–6006`) ve `EK-G.4b` (`L8258`) `can_unlock_live()`'ı salt-okunur `(True, "LIVE_EXECUTION_UNLOCK_READY")` sinyaline kısıtlar. Ancak `ARFEZ_v8_0_DENETIM_ENVANTERI.md` (`V8-06`, `L289`) v7 prototipindeki `OverrideAuthorization` kontrolünün yalnızca `len(signature) >= 16` baktığını ve gerçek PKI/TTL/nonce içermediğini belirlemiştir.
- **Neden Önemli:** Tekil `thresholds.yaml` bayrağı tek başına zaman-sınırlı iptali (`TTL`) desteklemez; tekil runtime DB tablosu ise sürüm kontrollü konfigürasyon kilidini bypass edebilir. Zayıf imza uzunluğu (`>= 16`) sahte ve replay saldırılarına açıktır.

### 2.2. Seçenek Karşılaştırması ve Risk Değerlendirmesi
| Seçenek | Mimari | Avantaj / Güvenlik | Risk / Eksik |
|---|---|---|---|
| **Seçenek A:** Yalnız Statik YAML + GitOps Release Gate | Canlı açılış yalnız `thresholds.yaml` PR + komite tutanağıyla yapılır; runtime imza servisi yok | En küçük runtime saldırı yüzeyi; kod değişmeden canlı emir açılmaz | Süre bitimi (`TTL`) ve anlık acil iptal yok; `OverrideAuthorization` için kriptografik nonce/quorum çözümü sağlamaz |
| **Seçenek B:** Yalnız Runtime `AuthorizationService` DB Tablosu | `thresholds.yaml` kilidini dikkate almadan DB onay kaydıyla canlıyı açar | Dinamik TTL ve quorum desteği | `EK-F` ("tek doğruluk kaynağı") ve `76.11.0` kuralıyla çelişir; DB yetki ihlali tek başına canlı emri açabilir |
| **Seçenek C (ÖNERİLEN):** Çift Katmanlı Savunma (`Statik Config` **VE** `Ed25519 2/3 Quorum + TTL + Nonce AuthorizationService`) | İki bağımsız bariyerin (`AND`) eşzamanlı sağlanması | GitOps yapısal koruması + kriptografik zaman/replay/çoklu-onay koruması birlikte | Anahtar saklama/rotasyon prosedürü gerektirir; Faz-3 öncesi test edilmelidir |

### 2.3. Nihai Önerilen Mimari, Kriptografik Standartlar ve Onay Zinciri
- **İmza Algoritması Seçimi (Ed25519 vs HMAC-SHA256):**
  - **Risk Komitesi İnsan/Kurumsal Onayları (`committee_approved`, `OverrideAuthorization`, `CashLedger.resolve_shortfall`):** **Ed25519** (**IETF RFC 8032**, *Edwards-Curve Digital Signature Algorithm (EdDSA)*, Ocak 2017, https://www.rfc-editor.org/rfc/rfc8032) zorunlu olmalıdır. Gerekçe: (1) Asimetrik açık/özel anahtar ayrımı ile **inkâr edilemezlik (`non-repudiation`)** ve bireysel imzacı atfı (`key_id`) sağlar; (2) RFC 8032 gereği **deterministiktir** (zayıf RNG kaynaklı nonce sızıntısını ortadan kaldırır).
  - **HMAC-SHA256 Kullanım Sınırı:** Yalnızca iç servis-servis bütünlüğü (ör. `audit_trail` dahili bütünlük doğrulaması veya iç webhook) için uygundur; paylaşımlı gizli anahtar her iki tarafta bulunduğu için çok-kişili Risk Komitesi onayı yerine geçmez.
- **Quorum, TTL, Nonce ve Key Rotation Gereksinimi:**
  - **2/3 Quorum:** Risk Komitesi **3 ayrı donanım/kasalı Ed25519 anahtarından** (`key_id_1`, `key_id_2`, `key_id_3`) en az **2 farklı geçerli imza** gereklidir. Tek kişi tek başına kilidi açamaz veya `LATCHED` Kill Switch'i sıfırlayamaz.
  - **TTL (`expires_at`):** Canlı geçiş yetki paketi için üst sınır (öneri: **30 gün** periyodik yenileme; `OverrideAuthorization` için azami **4 saat**, `CashLedger.resolve_shortfall` için **1 saat**). Süre dolunca sistem otomatik `LIVE_EXECUTION_ALLOWED_RUNTIME = false` güvenli konumuna düşer.
  - **Nonce & Replay Koruması:** Her imzalı payload `{action, decision_id, config_hash, issued_at, expires_at, nonce (UUIDv4)}` içerir. `used_nonces` tablosunda tekil indeks (`UNIQUE(nonce)`) ve `issued_at <= now <= expires_at` kontrolü zorunludur; aynı imzalı mesaj ikinci kez işlenemez.
  - **Anahtar Rotasyonu:** **NIST SP 800-57 Part 1 Rev. 5** (*Recommendation for Key Management: Part 1 – General*, Mayıs 2020, https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final) anahtar yaşam döngüsü durumlarına (`Active`, `Deactivated`, `Compromised`) uygun olarak Ed25519 imzalama anahtarları en fazla **180 günde bir** (veya görev değişikliği/şüphede derhal) `key_id` versiyonlamasıyla döndürülür.
- **Canlı İşlem Açılmadan Önce Zorunlu Onay Zinciri (`AND` Kapısı):**
  1. `PaperTradingGate.can_unlock_live("NORMAL")` → `(True, "LIVE_EXECUTION_UNLOCK_READY")` (salt-okunur uygunluk).
  2. `AuthorizationService` üzerinde **2/3 Ed25519 imzalı**, süresi geçmemiş (`now < expires_at`), `nonce`'ı kullanılmamış ve mevcut `thresholds.yaml` `config_hash`'ine bağlı aktif komite onay kaydı.
  3. `config/thresholds.yaml` (`EK-F`) içinde `LIVE_EXECUTION_ALLOWED: true` değerinin PR + Git commit imzasıyla güncellenmiş olması.
  4. Çalışma anında `KillSwitch == NORMAL` ve `CashLedger` mutabakatı (`shortfall == false`).
- **REV-D Değişiklik Noktaları:** `76.11.0` (`L3799–3805`), `76.12`, `85.1` (`L5997–6006`), `EK-F` (`security_governance:` bloğu eklenmesi: `AUTH_ALGORITHM: "Ed25519"`, `COMMITTEE_QUORUM: "2/3"`, `LIVE_AUTH_TTL_DAYS: 30`, `OVERRIDE_TTL_HOURS: 4`, `KEY_ROTATION_DAYS: 180`, `NONCE_REPLAY_GUARD: true`).
- **Statü:** `RECOMMENDED` + `OWNER_APPROVAL_REQUIRED` (quorum üyeleri ve TTL sürelerinin onayı) + `RUNTIME_VALIDATION_REQUIRED` (sahte imza/süresi dolmuş TTL/replay ret testleri).

---

## 3. AK-02 — `PaperTradingGate` KALİTE FORMÜLÜ VE SİNYAL SAYISI POLİTİKASI

### 3.1. Mevcut Durumun Matematiksel Eleştirisi (`1 - Exit_Risk_Score/200`)
- **Mevcut Durum:** `EK-G.4c` (`L8334`) `quality = clip(1.0 - exit_risk_score / 200.0, 0.0, 1.0)` hesaplar; `85.1` (`L6001–6002`) ve `EK-G.4b` (`L8227–8253`) `50 <= n <= 100`, `n >= 75` ve `avg_quality >= 0.70` ister.
- **Neden Yanlıştır:** `EK-F` (`L6741–6744`) uyarınca geçerli tüm `TRIM`/`EXIT` sinyalleri `Exit_Risk_Score >= 65` (kriz rejimlerinde `>= 55`) iken tetiklenir. Bu formül `score = 65` için `0.675`, `score = 75` için `0.625`, `score = 92` için `0.540` üretir. **Yani yüksek riskli ve isabetli her satış sinyali `< 0.70` puan alarak ortalamayı düşürür ve kapıyı matematiksel olarak kilitler.** İkinci kusur: `EK-G.4b` yalnız bellek içi küme tutar (`restart`ta kaybolur) ve `max_signals = 100` sınırında `101.` sinyalde ne yapılacağı belirsizdir.

### 3.2. Seçenekler ve Önerilen Kesin Kalite Formülü
| Seçenek | Tanım | Avantaj | Risk |
|---|---|---|---|
| **Seçenek A:** Ex-ante formül kalibrasyonu (örn. `1 - (score - 50)/150`) | Sinyal anındaki skoru yeniden ölçekler | Anında hesaplanır, gerçekleşme ufku beklemez | Gerçek piyasa sonucunu (çıkışın doğru olup olmadığını) hiç ölçmez; kör iyimserlik üretir |
| **Seçenek B (ÖNERİLEN):** Ex-post Gerçekleşmiş Sonuç + Whipsaw + PIT Bütünlük Skoru | Çıkış sonrası `H = 10` NYSE iş günü fiyat gerçekleşmesi ve veri tamlığı ölçülür | Gerçek `PCR` / kâr koruma başarısını ödüllendirir; doğru yüksek-risk çıkışlarını cezalandırmaz | Her sinyalin `10` iş günü olgunlaşmasını gerektirir (6 aylık paper trading penceresiyle tam uyumludur) |

**Önerilen Kesin Sinyal Kalite Formülü (`Q_signal ∈ [0.0, 1.0]`):**
$$Q_{\text{signal}} = 0.40 \cdot Q_{\text{outcome}} + 0.30 \cdot Q_{\text{whipsaw\_free}} + 0.20 \cdot Q_{\text{pit\_data}} + 0.10 \cdot Q_{\text{rule\_compliance}}$$

1. **`Q_outcome` (Ağırlık `0.40` — Gerçekleşmiş Kâr Koruma / Kayıp Önleme):** Sinyal tarihinden `H = 10` NYSE iş günü sonra (`t + 10`) ölçülür:
   - *Trend/Risk çıkışları (`TRIM_25/50/75`, `EXIT` — Hard Stop hariç):* Karar fiyatından sonraki düşüşten korunma oranı:
     $$r_{\text{avoided}} = \frac{P_{\text{decision}} - P_{t+10}}{\max(ATR_{14,t}, 10^{-6})}, \quad Q_{\text{outcome}} = \text{clip}(0.50 + 0.50 \cdot r_{\text{avoided}}, 0.0, 1.0)$$
     *(Fiyat düşer veya yatay kalırsa `0.50–1.00`; fiyat hızla `> +1 ATR` ralli yaparsa puan `0.0`'a düşer.)*
   - *Kâr realizasyonu (`R_gain` veya `Front-Run TP` kaynaklı `TRIM`):* Sinyal anındaki net realize `R_gain >= 1.0` korunmuş ve `P_{t+10} <= P_{\text{decision}} + 0.5 \cdot ATR_{14,t}` ise `1.0`; aksi halde yukarıdaki formül.
   - *Hard Stop / Kill Switch `EXIT`:* Çıkış gerçekleşme fiyatı `Stop_active_t`'den en fazla `3 * SLIPPAGE_BP` veya normal spread içinde gerçekleştiyse `1.0` (koruyucu stop görevini yapmıştır).
2. **`Q_whipsaw_free` (Ağırlık `0.30` — Whipsaw Olmaması):** Sinyal sonrası `10` NYSE iş günü içinde aynı sembole `RE_ENTRY` açılmadıysa **ve** `P_{t+10}` karar fiyatını `> 1.5 * ATR_14` aşmadıysa `1.0`; yalnız fiyat `> 1.5 * ATR_14` döndüyse `0.25`; erken `RE_ENTRY` olduysa `0.0`.
3. **`Q_pit_data` (Ağırlık `0.20` — PIT Veri Tamlığı):** Karar anında `quality_status == "VALID"`, `available_at <= decision_time`, `SAT_DATA_WARNING` yok ve zorunlu temel/likidite verileri eksiksizse `1.0`; geçerli EOD/eksik temel fallback varsa `0.75`; veri uyarısı varsa `0.0`.
4. **`Q_rule_compliance` (Ağırlık `0.10` — Kural & Audit Bütünlüğü):** `Stop_t >= Stop_{t-1}` (monotonluk), cooldown uyumu, clearing rule ve 34 alanlı `audit_trail_sat` tamlığı sağlandıysa `1.0`, aksi halde `0.0`.

### 3.3. Örneklem Yeterliliği, `max_signals = 100` ve Eksik Veri Politikası
- **İstatistiksel Yeterlilik (`avg_quality >= 0.70`):** `N = 75` binomial standart hata `SE = sqrt(0.70*0.30/75) ≈ 0.053`'tür. `avg_quality >= 0.70` eşiği ancak şu koşullarla istatistiksel olarak anlamlıdır: (1) En az **`N >= 75` olgunlaşmış (`t + 10` iş günü tamamlanmış)** benzersiz sinyal; (2) Sinyallerin en az **3 ayrı takvim ayına** yayılmış olması (tek 1 haftalık piyasa şokunun `75` sinyal üretmesini engellemek için); (3) Örneklem ortalaması alt güven sınırı `avg_quality - 1.645 * SE >= 0.60` (yaklaşık tek-yönlü %95 güven) sağlanması.
- **Sinyal Sayısı Politikası (`max_signals = 100`):** `PaperTradingGate` bellek içi küme yerine **kalıcı SQLite/PostgreSQL `paper_signals` tablosunu** kullanmalıdır. Tüm sinyaller silinmeden arşivlenir; değerlendirmede **`ROLLING_WINDOW = 100`** (en güncel `100` olgunlaşmış benzersiz sinyal) esas alınır (`PAPER_MIN_SAT_SIGNALS = 50`, `PAPER_TARGET_SAT_SIGNALS = 75`, `PAPER_MAX_SAT_SIGNALS = 100`). Böylece `101.` sinyalde kapı bozulmaz, eski hatalar güncel `100` sinyallik pencereyle adil şekilde yenilenir.
- **Eksik Veri / Yetersiz Örneklem Davranışı:** `t + 10` iş günü dolmamış sinyaller **"PENDING_MATURATION"** statüsünde tutulup ortalama hesabına katılmaz (`N_matured < 75` iken `PAPER_SIGNAL_COUNT_INSUFFICIENT`). `SAT_DATA_WARNING` anında üretilen veya `audit` alanı eksik sinyal `Q_signal = 0.0` sayılmaz, hiç üretilmemiş (`HOLD`) kabul edilir (`80A.4`); eğer bir açık sinyalin `t + 10` verisi PIT olarak eksikse o sinyal olgunlaşana kadar beklemede kalır.
- **REV-D Değişiklik Noktaları:** `85.1` (`L6001–6002`), `EK-F` `rollout_gates:` (`PAPER_SIGNAL_WINDOW_MODE: "ROLLING"`, `PAPER_OUTCOME_HORIZON_BIZ_DAYS: 10`, `PAPER_MIN_MONTHS_SPAN: 3`, `PAPER_QUALITY_LOWER_CI_MIN: 0.60`), `EK-G.4b/4c` (tasarım güncellemesi notu).
- **Statü:** `RECOMMENDED` + `OWNER_APPROVAL_REQUIRED` + `RUNTIME_VALIDATION_REQUIRED`.

---

## 4. AK-03 — CROWDING KATSAYISI VE GERİYE DÖNÜK UYUMLULUK (`V8-15`)

### 4.1. Mevcut Durum ve `20.31 != 19.52` Sapmasının Nedeni
- **Mevcut Durum:** `76.11.0` (`L3806–3816`) ve `85.1` (`L6012`) kesin kuralı gereği `ENABLE_ASYMMETRIC_TPSL = false` VEYA `calibration_mode = COLD_START` VEYA `PHASE_1_CORE_ONLY = true` iken çıktılar v6.2.1 ile **birebir** aynı olmalıdır. `78A.8` (`L4617`) `Crowding_Score`'un tek başına `EXIT` üretemeyeceğini söyler; `EK-F` (`L6786`) katsayı koymaz. Ancak `EK-G.3` (`L7637–7640`, `compute_volume_inst_score`) asimetrik mod kapalı olsa bile `clip(crowding_score, 0, 1) * 10.0` ekler.
- **`20.31 != 19.52` Mantıksal Nedeni:** `EK-G.5` `BASE_CFG` içinde `PHASE_1_CORE_ONLY = False`, `ENABLE_S_VOLUME_INST = True`, `ENABLE_S_VALUATION = False` iken `S_volume_inst` normalize ağırlığı `0.22 / (0.28 + 0.24 + 0.22 + 0.10) = 0.22 / 0.84 = 0.261905` olur. Test verisi `crowding_score = 0.30` gönderdiğinde motor `0.30 * 10.0 = 3.0` ekler ve `Exit_Risk_Score`'a `3.0 * 0.261905 = +0.7857 ≈ +0.79` puan katar (`19.52 + 0.79 = 20.31`). Referans v6.2.1 fonksiyonu `crowding_score` kullanmadığından `19.52` üretir ve test başarısız olur (`V8-15`).

### 4.2. Seçenekler ve Nihai Katsayı Politikası
| Seçenek | Politika | Avantaj | Risk |
|---|---|---|---|
| **Seçenek A (ÖNERİLEN):** Asimetrik/Faz-2 bayraklarına mutlak bağlılık (`asym_active == True` ve `S_Volume/Inst == True` iken `EK-F` parametresinden okuma; kapalıyken `0.0`) | Faz-1 ve `ENABLE_ASYMMETRIC_TPSL=false` durumunda `crowding_score` katkısı `0.0` olur | `76.11.0` geriye dönük uyumluluk kilidiyle %100 tutarlı; `19.52 == 19.52` testini geçer | Faz-2 `10.0` değerinin ayrıca `81A` ablation'da kalibre edilmesi gerekir |
| **Seçenek B:** `10.0` katsayısını koşulsuz sabitleyip `_v621_reference_exit_risk` referansını `20.31`'e çekmek | Test geçer gibi görünür | — | **YASAK:** `ENABLE_ASYMMETRIC_TPSL=false` iken v6.2.1 skorlarını bozar; `76.11.0` ve `85.1` P0 kriterini ihlal eder |

- **Faz-1 ve Faz-2 Tanımı:**
  - **Faz-1 (`PHASE_1_CORE_ONLY = true` VEYA `ENABLE_S_VOLUME_INST = false` VEYA `ENABLE_ASYMMETRIC_TPSL = false` VEYA `COLD_START`):** `crowding_score` alt skor katkısı kesinlikle **`0.0`**dır; `evaluate()` `compute_volume_inst_score` çağrısına `crowding_score = None` geçirir.
  - **Faz-2 (Üçlü kapı + `ENABLE_S_VOLUME_INST = true` + `PHASE_1_CORE_ONLY = false`):** `EK-F` `sat.volume_inst.CROWDING_CONTRIBUTION_MULTIPLIER` (önerilen aday başlangıç değeri `10.0`, üst katkı tavanı `+10.0` puan; `78A.8` uyarınca tek başına `EXIT` üretemez) aktif olur ve `81A` A→D ablation testinde doğrulanır.
- **Testin Doğrulaması Gereken Davranış:**
  1. `test_asymmetric_tpsl_disabled_preserves_v621_outputs` (`ENABLE_ASYMMETRIC_TPSL=False`): `crowding_score=0.30` verilse bile `19.52 == 19.52` (`PASS`) vermelidir.
  2. Yeni Faz-2 testi (`ENABLE_ASYMMETRIC_TPSL=True`, `CALIBRATED`, `PHASE_1_CORE_ONLY=False`): `crowding_score=0.30` iken `EK-F` çarpanı oranında artış üretmeli; `crowding_score=1.0` ve diğer alt skorlar düşükken (`< 92`) tek başına `EXIT` üretmemelidir (`78A.8`).
- **REV-D Değişiklik Noktaları:** `76.11.0` (`L3814` listesine `crowding_score katkısı = 0` maddesi eklenmesi), `78A.8` (`L4617`), `EK-F` (`volume_inst.CROWDING_CONTRIBUTION_MULTIPLIER: 10.0` + yorum: "yalnız `ENABLE_ASYMMETRIC_TPSL=true` üçlü koşulunda aktiftir"), `EK-G.3` & `EK-G.5` tasarım düzeltmesi.
- **Statü:** `RECOMMENDED` + `OWNER_APPROVAL_REQUIRED` (aday `10.0` çarpanının Faz-2 parametresi olarak onayı) + `RUNTIME_VALIDATION_REQUIRED` (`pytest` + `81A` ablation).

---

## 5. AK-04 — `TRIM_25` COOLDOWN SÜRESİ (`1` vs `5` NYSE İŞ GÜNÜ)

### 5.1. REV-D Mevcut Durumu ve İki Süre Arasındaki Risk Dengesi
- **Mevcut Durum:** `76.11.4` (`L3917`), `80A.2` (`L5392`), `80A.3` (`L5416`), `85.1` (`L5983`) ve `EK-F` (`L6764`) `TRIM_25_COOLDOWN_DAYS = 1` NYSE iş günüdür (`TRIM_50 = 5`, `TRIM_75 = 5`, `EXIT = 10`). `ARFEZ_v8_0` (`V8-28`, §16.5) ürün sahibi onayı için `1 vs 5` iş günü sorusunu açık bırakmıştır.
- **Teknik / Risk Değerlendirmesi:**
  - **Hızlı bozulan trendlerde gecikme riski (`5` gün seçilirse):** `TRIM_25` pozisyonun yalnızca `%25`'ini kapatır (`%75` risk açık kalır). Ertesi gün skor `67`'den `78`'e (`TRIM_50`) veya `87`'ye (`TRIM_75`) çıkarsa, 5 günlük cooldown nedeniyle `4` iş günü kademeli risk düşürülemez; sistem `score >= 92` (`EXIT`) veya Hard Stop gelene kadar `%75` pozisyonu taşımaya zorlanır.
  - **Whipsaw riski (`1` gün seçilirse — kritik gizli kusur!):** Mevcut `EK-G.3` (`L8041`) üzerinde `pos.trim_level == 0` kilidi **yalnız `r_gain` tetikleyicisine** uygulanmakta, `exit_risk >= trim_score` dalına uygulanmamaktadır. Bu nedenle `1` iş günü cooldown bittiğinde skor hâlâ `[65, 75)` bandındaysa, sistem 2. gün tekrar `TRIM_25` (kalanın `%25`'ini) satma riski taşır.

### 5.2. Tek ve Kesin Cooldown Önerisi
- **Kesin Öneri:** **`TRIM_25_COOLDOWN_DAYS = 1` NYSE iş günü KORUNMALI**, buna karşılık **aynı veya alt kademe tekrar yasağı (`SAME_OR_LOWER_TRIM_REPEAT_BLOCKED: true`)** zorunlu kural olarak eklenmelidir:
  - Pozisyon `ACTIVE_TRIMMED_25` (`trim_level >= 1`) statüsündeyken skor yalnızca `[65, 75)` (`TRIM_25`) bandında kaldığı sürece **bir daha `TRIM_25` üretilmez** (whipsaw = `0`); ancak `1` iş günü sonra skor `TRIM_50 (≥ 75)` veya `TRIM_75 (≥ 85)` seviyesine tırmanırsa üst kademe satışı **hemen** tetiklenebilir.
  - Aynı kural `ACTIVE_TRIMMED_50` (`trim_level >= 2`) için de `5` iş günü cooldown sonrasında geçerlidir (tekrar `TRIM_25/50` değil, yalnızca `TRIM_75` veya `EXIT`).
- **Korunan İstisnalar (`76.11.4`, `80A.3`):** `HARD_STOP_COOLDOWN_EXEMPT = true`; `Hard Stop (C_t <= Stop_t)`, `Kill Switch LATCHED`, `Exit_Risk_Score >= 92 (EXIT)`, Temel Tez Çöküşü, `Bölüm 76.8` Earnings Gap (`> %5`/`%10`) ve Tekrarlanan Intraday Collar (`>= 2` ihlal) hiçbir cooldown'a takılmaz.
- **Rejim Bazlı Farklılaşma:** Gerekli **değildir**; rejim farklılaşması zaten `EK-F` `trim_score` (`RISK_ON: 70`, `CRISIS_STRESS: 55`) üzerinden yeterince sağlanmaktadır.
- **REV-D Güncelleme Noktaları:** `76.11.4` (`L3928` notu), `80A.2`, `80A.3` (aynı/alt kademe tekrar yasağı eklenmesi), `EK-F` (`cooldown.SAME_OR_LOWER_TRIM_REPEAT_BLOCKED: true`), `EK-G.3` (`L8035–8043` tasarım kuralı) ve harici `A6` görev belgesi (`AK-10`).
- **Statü:** `RECOMMENDED` + `OWNER_APPROVAL_REQUIRED` (nihai ürün kararı onayı).

---

## 6. AK-05 — ŞEMA BİRLEŞTİRME, HİSTEREZİS, `PYRAMID_CANDIDATE`, SABİTLER VE `Effective_RR_Net`

### 6.1. Mevcut Şema ve Tasarım Tutarsızlıkları (`V8-04, V8-10, V8-20, V8-23, V8-29`)
1. **`PositionState` (`80A.1` 33 alan vs `EK-G.2` 24 kolon):** `EK-G.2` alan adlarını kısaltmış (`entry_time` vs `entry_date`, `initial_stop` vs `initial_stop_level`, `current_stop` vs `current_stop_level`, `status` vs `current_status`), 10 domain alanını (`avg_entry_cost`/`unrealized_pnl_usd`, `cost_basis_usd`, `lowest_price_since_entry`, `last_action_date`, `cooldown_type`, `entry_decision_id`, `config_version_at_entry`, `weights_version_at_entry`, `sat_weight_set_id`, `r_max_current`, `r_t_current`, `last_audit_decision_id`) düşürmüş, buna karşılık `realized_pnl` eklemiştir.
2. **`SatDecision` (`77A` JSON 29 alan vs `EK-G.3` 23 alan):** `EK-G.3`'te `decision_id`, `timestamp_utc`, `market_regime`, `r_gain`, `invalidation_conditions`, `next_evaluation_trigger`, `cooldown_state`, `capital_rotation_candidate` eksiktir (`sell_fraction` vs `sell_percentage`, `confidence_score` vs `confidence_level` isim farkları).
3. **`audit_trail_sat` (`EK-F` 34 alan vs `EK-G.4c` 5 alan):** `EK-G.4c` tam `audit_trail_sat` kaydı üretmez; yalnızca `exit_reasons_log` içine 5 alan ekler (`V8-10`).
4. **±3 Puan Histerezis:** `76.11.2`, `77A` (`L4174–4181`) ve `EK-F` (`HYSTERESIS_BAND: 3`) kuralı tanımlar ancak `PositionState`'te önceki skor/bant saklanmadığı için uygulanmaz (`V8-20`).
5. **`PYRAMID_CANDIDATE`:** `EK-G.4c` `L8294` döndürürken `77 Adım 13` matrisinde tanımsızdır ve `EK-F` bayrağı yoktur (`V8-29`).
6. **`EK-G.3/G.4c` Sabitleri:** `0.999`, `1.15`, `0.015`, `50_000_000`, `100.0 - exit_risk * 0.5` `EK-F` dışında sabit kodlanmıştır.
7. **Açık Pozisyonda `Effective_RR_Net`:** `EK-G.3` (`L8001`) açık pozisyonda `entry = pos.entry_price` kullanmaktadır; oysa girişten sonra hisse yükseldiğinde gerçek kalan R/R `close_t` ve `new_stop` üzerinden hesaplanmalıdır.

### 6.2. Tek Kanonik Şema, Histerezis ve `PYRAMID_CANDIDATE` Kararları
- **Tek Kanonik Şema Sözleşmesi (`schemas/`):**
  - **`PositionState` (36 Zorunlu/Kanonik Alan):** `80A.1` tablosundaki 33 alan kanonik isimleriyle korunur (`entry_date`, `initial_stop_level`, `current_stop_level`, `current_status` vb.) + `EK-G.2`'den `realized_pnl_usd` + histerezis için **`last_exit_risk_score` (`Optional[float]`, başlangıç `None`)** ve **`active_score_band` (`str`: `"HOLD"|"WATCH"|"TRIM_25"|"TRIM_50"|"TRIM_75"|"EXIT"`, başlangıç `"HOLD"`)** + `80A.1` `avg_entry_cost` (net maliyet bazı, `avg_entry_price` ile açık ayırımla). `EK-G.2` SQLite şeması bu 36 alana eşitlenir.
  - **`SatDecision` (31 Alan):** `EK-G.3` 23 alanına ek olarak `decision_id`, `timestamp_utc`, `market_regime`, `r_gain`, `invalidation_conditions`, `next_evaluation_trigger`, `cooldown_state`, `capital_rotation_candidate` eklenir; adlar `EK-F` ile tekilleştirilir (`sell_percentage`, `confidence_score`).
  - **`audit_trail_sat` (34 Alan — `EK-F` `L6819–6855`):** Değiştirilemez append-only + SHA-256 hash-zincirli tabloya her SAT değerlendirmesinde (`HOLD` dahil) yazılır.
- **Kesin `±3` Puan Histerezis Kuralı (`HYSTERESIS_BAND = 3`):**
  - **Yön Asimetrisi:** Yalnızca **risk düşüşünde (aşağı yönlü bant geçişinde)** uygulanır; risk yükselirken (ör. `64 → 65` `TRIM_25`, `91 → 92` `EXIT`) ve Hard Stop / Parabolik `Z_price` / Climax / Dist / Collar istisnalarında **asla uygulanmaz** (koruma geciktirilmez).
  - **Kural:** Önceki aktif bant `B_prev` (`active_score_band`) ve alt sınırı `T_low(B_prev)` (`WATCH: 50`, `TRIM_25: reg_cfg.trim_score`, `TRIM_50: 75`, `TRIM_75: 85`) iken ham bant düşüşü ancak `exit_risk < T_low(B_prev) - 3` olduğunda gerçekleşir; `T_low - 3 <= exit_risk < T_low` aralığında **önceki bant (`B_prev`) korunur** (not: üst aksiyon önceki banttaki trim statüsüyle çakışırsa `AK-04` tekrar-yasağı uygulanır, `WATCH ↔ HOLD` geçişinde kesintisiz korunur).
- **`PYRAMID_CANDIDATE` Kesin Kararı & Faz-1/Faz-2 Davranışı:**
  - `EK-F` `feature_flags:` altına **`ENABLE_PYRAMIDING: false`** güvenli kilidi eklenir.
  - **Faz-1 (`ENABLE_PYRAMIDING = false` veya `PHASE_1_CORE_ONLY = true`):** `PYRAMID_CANDIDATE` etiketi **üretilmez**; açık pozisyon varken `AL = BUY_CANDIDATE` ve `SAT = HOLD` gelse bile ek alım yapılmaz (`HOLD` korunur; karar nedeni `"PYRAMIDING_DISABLED_PHASE_1"`). Açık pozisyon yoksa normal `BUY_CANDIDATE` / `BUY_CANDIDATE (PULLBACK)` çalışır.
  - **Faz-2 (`ENABLE_PYRAMIDING = true` açılırsa):** `Bölüm 77 Adım 13` matrisine eklenir; yalnızca `current_weight < MAX_POSITION_WEIGHT` (ve portföy/VaR kapıları geçerliyken), `r_t_current >= 0.50` ve `SAT == HOLD` iken izin verilir.
- **Sabitlerin `EK-F`'e Taşınması & Sahte `1.15` Yasağı:**
  - `0.999` → `EK-F` `asymmetric_tpsl.STRUCT_STOP_BELOW_CLOSE_CAP_PCT: 0.999`
  - `1.15` → **KALDIRILMALIDIR.** `target_price` yoksa uydurma `%15` hedef koymak yerine `TP_TARGET_MISSING` nedeni yazılıp `tp_offset = 0.0` ve `effective_rr_net = None` bırakılmalıdır (`fail-safe`).
  - `0.015` ve `50_000_000` → İyimser `$50M` varsayımı **risklidir**; `spread_avg` / `adv_20` / `median_spread_20d` eksikse `EK-F` kuralı gereği muhafazakâr olarak `LOW` likidite (`FRONT_RUN_TP_TRIM_50_LIQ`) ve `liquidity_confidence_level = "UNKNOWN"` atanmalıdır (`FALLBACK_ASSUME_LOW_LIQUIDITY_ON_MISSING: true`).
  - `100.0 - exit_risk * 0.5` → `EK-F` `sat.confidence_fallback_slope: 0.50` olarak parametrelenmeli, Faz-2'de alt-motor veri tamlığıyla ağırlıklandırılmalıdır.
- **Açık Pozisyonda `Effective_RR_Net` Semantiği:** `Bölüm 77 Adım 10` / `79.2` girişte `Entry` kullanmaya devam eder (`>= 1.5` geçiş kapısı). `77A` / `EK-G.3` açık pozisyon izlemesinde ise **güncel fiyat `close_t`** ve `new_stop` üzerinden kalan ileriye dönük R/R (`Remaining_Effective_RR_Net = (Target_blended - close_t - c_exit) / (max(close_t - new_stop, 1e-6) + c_exit)`) hesaplanıp yalnız bilgilendirme/telemetri (`effective_rr_net`) olarak yazılır; Hard Stop/TRIM kurallarını override etmez.
- **REV-D Değişiklik Noktaları:** `76.11.0` (`ENABLE_PYRAMIDING: false`), `76.11.2`, `77 Adım 13` (`L4114`), `77A` (`L4174–4181` & JSON), `79.2`, `80A.1` (`L5334–5370`), `EK-F` (`L6583`, `L6856–6910`), `EK-G.2/3/4c`.
- **Statü:** `RECOMMENDED` + `OWNER_APPROVAL_REQUIRED` (yeni `EK-F` parametreleri ve sahte `1.15` kaldırma onayı).

---

## 7. AK-06 — HİSSE EVRENİ, SEC VERİLERİ VE PORTFÖY MUTABAKATI

### 7.1. REV-D Mevcut Durumu ve Dış Veri Sınırı
- **Mevcut Durum:** `76.7` (`L3695–3712`) ve `76.7.1` (`L3713–3718`) Ana Araştırma Evreni (`NASDAQ + S&P 500`, `40–60` hisse, `MIN_PRICE_USD >= $5.0`, `MIN_ADV_USD >= $20M`, `MIN_HISTORY_DAYS >= 252`), `Watchlist`, `NWR (19)` ve `UNVERIFIED` veri yasağını (`WAIT("DATA_QUALITY")`) tanımlar. `ARFEZ_v8_0` §9 (`V8-25`, `V8-26`, `V8-32`) `A1` Kimi raporundaki dahili sayım hatalarını (`29/13/3`, `27/11/7`, `26/11/6=43`, `26/11/8`; `ACHR`, `RUN`, `ACCV`, `BWA`), `41 vs 42 vs 45 vs 46` farkını, `$5` altı sembolleri (`ACHR` $3.38, `TE` $1.36), `NATL`/`TE` kimlik belirsizliğini, `GOOGL`/`DDOG`/`SKHY` SEC teyit eksiklerini ve 4 hisseli kullanıcı portföyü (`GOOGL`, `DDOG`, `SKHY`, `META`; `₺92.818,41` bakiye, `-%1,86` zarar uyarısı) mutabakat açığını belgeler.
- **Kritik Dürüstlük İlkesi:** Bu ortamda canlı SEC EDGAR/borsa akışı ve kullanıcının gerçek broker ekstresi **bulunmamaktadır**; dolayısıyla hiçbir sembolün güncel fiyatı, `8-K`/`10-Q`/`20-F` rakamı veya broker adedi **doğrulanmış gibi sunulmamaktadır**.

### 7.2. Nihai Evren Politikası, SEC Doğrulama Prosedürü ve Portföy Mutabakatı
- **Evren Kabul/Ret ve `$5` Altı Politikası (Kesinleştirildi):**
  - **Seçenek A (`76.7` / `76.7.1` Sıkı Uygulama — ÖNERİLEN):** Ana araştırma evreni yalnızca 5 kapının tamamını (`NASDAQ veya S&P 500`, `fiyat >= $5.0`, `20D ADV >= $20M`, `tarihçe >= 252 iş günü`, `CIK + Ticker` tekil kimliği) geçen **40–60** USD hissesidir. `$5` altı (**`ACHR` $3.38, `TE` $1.36**), ETF (**`GLD`, `EMXC`**) ve borsa/CIK belirsiz (**`NATL`, `TE`**) semboller ana evrenden **koşulsuz elenir** (`WAIT("UNIVERSE_OUT_OF_SCOPE")`); özel istisna tanımlanmaz.
  - `41 vs 42 vs 45 vs 46` farkı yönetim kuralı: Aday listeler (`A1` ve `CHAD`) ayrı `watchlist` havuzları olarak kabul edilir; yalnızca `CIK + Exchange` normalizasyonu sonrası 5 kapıyı geçen alt küme resmi `UNIVERSE` tablosuna girer (`diff == ∅` kontrolü zorunlu). `NWR (19)` yalnızca makro bağlam katmanıdır.
- **SEC/EDGAR Birincil Kaynak Doğrulama Prosedürü:**
  - Kaynak: **U.S. SEC EDGAR REST APIs** (`data.sec.gov/submissions/CIK{cik}.json` ve `data.sec.gov/api/xbrl/companyfacts/CIK{cik}.json`, özel `User-Agent` başlığı ve `<= 10 req/s` kuralı — https://www.sec.gov/edgar/sec-api-documentation, erişim 2026-12-07).
  - **Yerli ABD İhraççıları (`GOOGL`, `DDOG`, `META`):** `10-K`, `10-Q` ve maddi olaylar için `8-K` birincil XBRL + `acceptanceDateTime` (`available_at`) zorunludur. GAAP EPS/Net Income ile şirket-tanımlı Non-GAAP rakamları ayrı kolonlarda tutulur.
  - **Yabancı Özel İhraççılar / ADS (`SKHY` vb.):** Yabancı ihraççılar ABD'de **American Depositary Shares (ADS)** çıkarırken `Form F-1` (kayıt), yıllık `Form 20-F` ve cari bildirimler için `Form 6-K` dosyalar. Doğrulama sırasında (1) Şirketin gerçekten SEC/NASDAQ/NYSE listeli olup olmadığı (değilse `76.7` ile elenir; `MANUAL_PORTFOLIO` dışındaysa evrene girmez), (2) `Form F-1 / 20-F` içindeki **ADS : Adi Hisse oranı**, (3) Raporlama para birimi (`KRW` → `USD` PIT kuru) teyit edilmeden hiçbir EPS/Fiyat çarpanı üretilemez; teyit edilemeyen kayıt **`UNVERIFIED` → `WAIT("DATA_QUALITY")`** alır.
- **Portföy Mutabakat Kuralları (`79.3` `MANUAL_PORTFOLIO`):**
  - Kullanıcı portföyündeki (`GOOGL`, `DDOG`, `SKHY`, `META`) yoğunluk şüpheleri (`> %7/%10` hisse, `> %25` GICS sektör) ve Kill Switch `L1 (-%2.0)` yakınlığı, ancak gerçek broker ekstresinden **net hisse adedi, USD maliyet bazı, TL/USD nakit ayrımı, gün başı özsermaye ve kurumsal aksiyon/nakit akışı hariç MTM hesabı** mutabık edildikten sonra bağlayıcı olur. Mutabakat sağlanana kadar `RECONCILIATION_REQUIRED` aktif kalır ve yeni alım bloklanır (`79.3`).
- **Gerçek Veri Olmadan Doğrulanamayan Maddeler (Açık Ayrım):** `41/42/45/46` listelerinin canlı OHLCV/ADV kesimi; `GOOGL` 8-K, `DDOG` Q3 10-Q, `SKHY` CIK/F-1/20-F ADS oranı, `META` 10-Q değerleri; `DPC`/`ALH`/`YARW`/`BCBP` birincil kayıtları; `₺92.818,41` bakiye / `-%1,86` günlük değişim gerçek broker ekstresi ve 60G korelasyon matrisi.
- **REV-D Değişiklik Noktaları:** `76.7.1` (`L3715–3718`: `CIK` tekil kimliği, `$5`/ETF kesin dışlama kuralı, `Form F-1/20-F/6-K` yabancı ihraççı ADS prosedürü), `79.3` (ekstre mutabakat alan listesi).
- **Statü:** `RECOMMENDED` (politika ve prosedür net) + `EXTERNAL_DATA_REQUIRED` (canlı SEC EDGAR + piyasa + broker ekstresi şart).

---

## 8. AK-07 — DATA SANITY GUARD VE GÜNLÜK FİYAT SIÇRAMASI (`V8-14`)

### 8.1. REV-D Mevcut Durumu ve `%35` vs `6σ` Analizi
- **Mevcut Durum:** `80A.4` (`L5432–5438`) ve `EK-F` (`L6808–6812`) eksik bar, kurumsal aksiyon düzeltme hatası (`corporate action glitch`) ve 24 saatten eski veride zorunlu `HOLD + SAT_DATA_WARNING` (Hard Stop dahil satış blokajı) öngörür. `EK-G.3` `NaN/Inf/<=0`, `quality_status != VALID` ve `available_at > now` kontrollerini içerir, ancak sayısal sıçrama eşiği tanımlı değildir.
- **Tekil `%35` vs Tekil `6σ` Karşılaştırması:**
  - *Salt `%35`:* Düzeltilmemiş `2:1` (`-%50`) veya `3:1` (`-%66.7`) splitleri yakalar, ancak düşük volatiliteli (`σ ≈ %1`) bir hissede düzeltilmemiş `-%25` (%25 temettü/bölünme) hatasını kaçırır; yüksek betalı bir hissede gerçek `+%38` bilanço rallisini gereksiz bloke edebilir.
  - *Salt `6σ`:* `σ_20d = %0.5` olan sakin bir hissede `%3.1` hareketi bile hatalı veri sanıp sistemi kilitler; son dönemde yüksek volatilite yaşamış bir hissede `6σ` aşırı büyüyerek gerçek veri hatasını kaçırabilir.

### 8.2. Önerilen Nihai Güvenilirlik Kontrolü ve İstisnalar
**Önerilen Hibrit 4 Katmanlı Data Sanity Guard (`80A.4` + `EK-F`):**
1. **Yapısal/Zaman Kontrolleri (Koşulsuz `HOLD + SAT_DATA_WARNING`):** `missing_bar`, `NaN/Inf`, `close <= 0`, `high < low`, `quality_status != "VALID"`, `available_at > decision_time`, veri yaşı `> STALE_DATA_THRESHOLD_HOURS (24)`.
2. **Kurumsal Aksiyon Takvimi Çapraz Kontrolü (Öncelikli):** Veri sağlayıcıda `corporate_action_unadjusted == true` ise **VEYA** `split_event` / büyük özel temettü (`>= %5`) günü `raw_close / adjusted_close` oranı beklenen faktörden **`> %2` (`CORP_ACTION_RATIO_TOLERANCE = 0.02`)** sapıyorsa → **derhal `HOLD + SAT_DATA_WARNING` (`DATA_SANITY_CORP_ACTION_GLITCH`)**.
3. **Çift Koşullu Günlük Sıçrama Eşiği (ÖNERİLEN):**
   $$\text{jump\_anomaly} = \left(|r_{1d}| > \text{MAX\_1D\_ABS\_RETURN\_PCT}\ (0.25)\right) \;\land\; \left(|r_{1d}| > \text{MAX\_1D\_SIGMA\_MULT}\ (6.0) \cdot \max(\sigma_{20d}, \text{MIN\_SIGMA\_FLOOR}\ (0.015))\right)$$
   - `6.0 * 0.015 = %9` tabanı düşük volatilite yanlış alarmlarını keser; `> %25` eşiği `3:2` (`-%33.3`), `2:1` (`-%50`), `3:1` (`-%66.7`) ve ters split (`+%100`) hatalarının tamamını `6σ` ile birleştirerek yakalar.
4. **Gerçek Earnings Gap İstisnası (`Bölüm 76.8` Uyumu):** Sıçrama `jump_anomaly` eşiğini aşsa bile **aşağıdaki 3 şart aynı anda sağlanıyorsa** veri hatası değil gerçek bilanço hareketi kabul edilir ve `Bölüm 76.8` (`EARNINGS_GAP_ALARM_PCT = 0.05`, `REDUCE_PCT = 0.10`) çalışır:
   - (a) Tarih şirketin teyitli bilanço penceresi (`earnings_window == True`, `±1` iş günü) içindedir;
   - (b) Hacim onaylıdır (`volume_t >= 2.0 * ADV_20_shares`);
   - (c) **İkincil bağımsız veri beslemesi** (`secondary_feed_close`) fiyatı `%1` toleransla doğrular.
   - Bilanço penceresi dışındaysa veya ikincil kaynak doğrulamıyorsa motor **`HOLD + SAT_DATA_WARNING`** üretir; sahte fiyattan **asla satış/Hard Stop emri üretmez**.
- **REV-D Değişiklik Noktaları:** `80A.4` (`L5432`), `EK-F` `data_sanity_guard:` altına `MAX_1D_ABS_RETURN_PCT: 0.25`, `MAX_1D_SIGMA_MULT: 6.0`, `MIN_SIGMA_FLOOR: 0.015`, `CORP_ACTION_RATIO_TOLERANCE: 0.02`, `EARNINGS_OVERRIDE_MIN_VOL_MULT: 2.0`, `REQUIRE_SECONDARY_FEED_CONFIRMATION: true` eklenmesi; `EK-G.3` tasarım güncellemesi.
- **Statü:** `RECOMMENDED` + `OWNER_APPROVAL_REQUIRED` (parametre onayı) + `RUNTIME_VALIDATION_REQUIRED` (`VALID` + `%50` yapay drop testi `V8-14`).

---

## 9. YEDİ KONUNUN BİRBİRLERİYLE ETKİLEŞİM VE BAĞIMLILIKLARI

1. **AK-01 ↔ AK-02 (Faz-3 Yetki Zinciri):** `AK-01`'de önerilen Ed25519 2/3 quorum mekanizması, ancak `AK-02`'de düzeltilen ex-post kalite formülü ve kalıcı `rolling 100` `PaperTradingGate` `(True, "LIVE_EXECUTION_UNLOCK_READY")` döndürdükten sonra tetiklenebilir. Kalite formülü düzeltilmeden `AK-01` pratikte hiç açılamaz.
2. **AK-03 ↔ AK-05 (Faz-1 Koruması ve Şema Bütünlüğü):** `AK-03`'te `crowding_score` katkısının `PHASE_1_CORE_ONLY` / `ENABLE_ASYMMETRIC_TPSL=false` iken `0.0` tutulması ile `AK-05`'te `ENABLE_PYRAMIDING=false` getirilmesi aynı **geriye dönük uyumluluk ve Faz-1 izolasyonu (`76.11.0`)** prensibine dayanır. Ayrıca `AK-05`'teki `audit_trail_sat` (34 alan) tamlığı, `AK-01`'in `audit_ok = True` ve `AK-02`'nin `Q_pit_data`/`Q_rule_compliance` bileşenlerinin doğrudan ön şartıdır.
3. **AK-04 ↔ AK-05 (`TRIM_25` Cooldown ve `±3` Histerezis Etkileşimi):** `AK-04`'te `1` iş günü cooldown + `SAME_OR_LOWER_TRIM_REPEAT_BLOCKED` kuralı, `AK-05`'teki `active_score_band` ve `last_exit_risk_score` alanlarıyla birlikte çalışır. Örneğin `TRIM_25` sonrası ertesi gün puan `68`'de kalırsa hem `ACTIVE_TRIMMED_25` statüsü ikinci `TRIM_25`'i engeller, hem puan `63`'e düşerse `±3` histerezis bandı (`65 - 3 = 62`) gereği `active_score_band` henüz `WATCH`'a düşmez (yalnız gerçek yukarı tırmanışta `TRIM_50`'ye geçilir).
4. **AK-06 ↔ AK-07 (Veri Kalitesi ve Evren Koruması):** `AK-06` `UNVERIFIED` veya bölünme/ADS oranı belirsiz sembolleri (`SKHY`, `NATL`, `TE`) giriş kapısında (`WAIT("DATA_QUALITY")` / `WAIT("UNIVERSE_OUT_OF_SCOPE")`) keser; `AK-07` ise evrene girmiş açık pozisyonlarda (`MANUAL_PORTFOLIO` dahil) ani veri sıçraması veya düzeltilmemiş split/temettü geldiğinde hatalı Hard Stop satışını (`HOLD + SAT_DATA_WARNING`) engeller.

---

## 10. REV-D'DE DEĞİŞTİRİLMESİ GEREKEN BÖLÜM VE PARAMETRELERİN TOPLU LİSTESİ

*(Not: Bu aşamada REV-D ana şartnamesi baştan yazılmamıştır; aşağıdaki liste onay sonrası uygulanacak kesin değişiklik haritasıdır.)*

| Hedef Bölüm / Ek | Parametre / Şema / Kural | Mevcut REV-D Durumu | Önerilen REV-D.1 Güncellemesi | Kaynak Konu |
|---|---|---|---|---|
| `76.7.1`, `79.3` | Evren kapısı, `$5`/ETF dışlama, `F-1/20-F/6-K`, mutabakat | Açık karar (`AK-06`) | `$5`/ETF kesin dışlama; `CIK` tekil kimliği; `20-F/F-1` ADS oranı kuralı; ekstre mutabakat alanları | **AK-06** |
| `76.11.0`, `76.12` | `LIVE_EXECUTION_ALLOWED`, Faz-1 listesi, `ENABLE_PYRAMIDING` | Faz-3 PKI açık (`AK-01`); `ENABLE_PYRAMIDING` yok | `Ed25519 2/3 quorum + TTL + nonce + NIST rotasyon` kuralı; `crowding=0` Faz-1 maddesi; `ENABLE_PYRAMIDING: false` | **AK-01, AK-03, AK-05** |
| `76.11.4`, `80A.2`, `80A.3` | `TRIM_25` cooldown ve tekrar kilidi | `1` iş günü (onay açık) | `1` NYSE iş günü onayı + `SAME_OR_LOWER_TRIM_REPEAT_BLOCKED` kuralı | **AK-04** |
| `77 Adım 13` | `PYRAMID_CANDIDATE` | `AK-05` erteleme notu | Faz-1'de kapalı (`ENABLE_PYRAMIDING: false`); Faz-2 aktivasyon şartları | **AK-05** |
| `77A`, `79.2` | `±3` histerezis, açık pozisyon `Effective_RR_Net` | Alanlar eksik; `entry_price` kullanımı | Yalnız aşağı yönlü `±3` histerezis; açık pozisyonda `close_t` bazlı `Remaining_Effective_RR_Net` telemetrisi | **AK-05** |
| `78A.8` | `Crowding_Score` çarpanı | Katsayı tanımsız (`V8-15`) | Faz-1'de `0.0`; Faz-2'de `EK-F` `CROWDING_CONTRIBUTION_MULTIPLIER` (`10.0` aday) | **AK-03** |
| `80A.1` | `PositionState` şeması | 33 vs 24 alan farkı | **36 kanonik alan** (`realized_pnl_usd`, `last_exit_risk_score`, `active_score_band` dahil) | **AK-05** |
| `80A.4` | `Data Sanity Guard` sıçrama filtresi | Sayısal eşik yok | Çift koşullu `> 0.25 AND > 6σ` (taban `σ=0.015`), kurumsal aksiyon oranı (`%2`), ikincil kaynaklı bilanço istisnası | **AK-07** |
| `85.1` | `PaperTradingGate` kalite & pencere | `1 - score/200`; `max_signals=100` belirsiz | 4 bileşenli ex-post `Q_signal` (`H=10` iş günü), `ROLLING 100`, 3 ay yayılım, `CI_low >= 0.60` | **AK-02** |
| `EK-F` (`config/thresholds.yaml`) | Yeni/güncellenen parametre blokları | İlgili alt anahtarlar eksik | `security_governance:`, `rollout_gates:` (`ROLLING`, `H=10`), `volume_inst.CROWDING_CONTRIBUTION_MULTIPLIER`, `cooldown.SAME_OR_LOWER_TRIM_REPEAT_BLOCKED`, `feature_flags.ENABLE_PYRAMIDING: false`, `asymmetric_tpsl.STRUCT_STOP_BELOW_CLOSE_CAP_PCT: 0.999`, `liquidity_execution.FALLBACK_ASSUME_LOW_LIQUIDITY_ON_MISSING: true`, `data_sanity_guard:` eşikleri *(sahte `1.15` eklenmez)* | **AK-01..07** |
| `EK-G.2/3/4b/4c/5` | Prototip senkronizasyon hedefleri | `V8-10, 14, 15, 18, 20, 23, 29` açık | Gerçek kodlama fazında `schemas/` (36/31/34), `Ed25519` Auth, ex-post Gate, `crowding` flag guard, histerezis ve Data Sanity Guard uygulanması | **AK-01..05, AK-07** |

---

## 11. GERÇEK UYGULAMA VE TEST GEREKTİREN MADDELER

1. **AK-01 Güvenlik Testleri (`RUNTIME_VALIDATION_REQUIRED`):** Gerçek Ed25519 2/3 quorum imzalama, sahte/tek imza reddi, `expires_at` süre aşımı reddi, aynı `nonce` replay reddi ve `thresholds.yaml == false` iken emrin engellenmesi testleri (`V8-03`, `V8-06`).
2. **AK-02 Paper Trading Doğrulaması (`RUNTIME_VALIDATION_REQUIRED`):** Kalıcı SQLite/PG `paper_signals` deposu üzerinde `10` iş günü ufuklu `Q_signal` hesabı, `101+` sinyalde `rolling 100` kayma testi ve `>= 75` olgunlaşmış sinyalde `>= 0.70` (`CI_low >= 0.60`) simülasyonu (`V8-18`).
3. **AK-03 & AK-05 Birim ve Ablation Testleri (`RUNTIME_VALIDATION_REQUIRED`):** Gerçek `pytest` altında `test_asymmetric_tpsl_disabled_preserves_v621_outputs` (`19.52 == 19.52` `PASS`), `test_min_edge_safety_margin_asymmetric`, `100/100` regresyon (`V8-16`), `±3` aşağı yönlü histerezis geçiş testi (`V8-20`), `PYRAMID_CANDIDATE` kapalı/açık testi ve `Bölüm 81A` 4'lü walk-forward ablation (`V8-17`) ile `10.0` crowding çarpanının OOS kalibrasyonu.
4. **AK-04 Whipsaw Testi (`RUNTIME_VALIDATION_REQUIRED`):** `TRIM_25` (`1` iş günü cooldown) sonrası `[65, 75)` bandında tekrar `TRIM_25` engelleme ve `75+` (`TRIM_50`) / `92+` (`EXIT`) geçiş testleri.
5. **AK-06 Dış Veri & Mutabakat (`EXTERNAL_DATA_REQUIRED`):** Canlı SEC EDGAR API (`CIK`, `10-K/10-Q/8-K/F-1/20-F/6-K`) sorgusuyla `GOOGL`, `DDOG`, `SKHY` (ADS oranı), `META` ve `41/42/45/46` evren `diff == ∅` temizliği; kullanıcının gerçek broker ekstresiyle 4 hisseli maliyet/ağırlık/60G korelasyon mutabakatı (`V8-25`, `V8-26`, `V8-32`).
6. **AK-07 Anomali & Bilanço Testleri (`RUNTIME_VALIDATION_REQUIRED`):** `quality_status == "VALID"` iken yapay `-%50` bölünme düzeltme hatası (`HOLD + SAT_DATA_WARNING`), gelecek `available_at > now` PIT reddi ve ikincil kaynak onaylı gerçek bilanço günü `Bölüm 76.8` tetikleme testi (`V8-14`).

---

## 12. NİHAİ KARAR TABLOSU

| Konu | Önerilen Nihai Tasarım Kararı | Karar Statüsü | Güvenli Varsayılan (Onaya Kadar) |
|---|---|---|---|
| **AK-01** | Statik `EK-F` YAML kilidi **+** runtime `Ed25519` (RFC 8032) 2/3 quorum, TTL, tekil `nonce` ve NIST SP 800-57 rotasyonlu `AuthorizationService` | `RECOMMENDED` · `OWNER_APPROVAL_REQUIRED` · `RUNTIME_VALIDATION_REQUIRED` | `LIVE_EXECUTION_ALLOWED: false`, `AUTO_EXECUTE_DEFAULT: false` |
| **AK-02** | `1 - Exit_Risk_Score/200` iptali; yerine 4 bileşenli, `H=10` iş günü ex-post `Q_signal` + kalıcı DB üzerinde `ROLLING 100` (`N>=75`, 3 ay yayılım, `CI_low>=0.60`) | `RECOMMENDED` · `OWNER_APPROVAL_REQUIRED` · `RUNTIME_VALIDATION_REQUIRED` | `LIVE_EXECUTION_ALLOWED: false` kilitli kalır |
| **AK-03** | `PHASE_1_CORE_ONLY=true` veya `ENABLE_ASYMMETRIC_TPSL=false` veya `ENABLE_S_VOLUME_INST=false` iken `crowding_score = 0.0` (`19.52` korunur); `10.0` aday çarpanı yalnız Faz-2 + `81A` ablation sonrası | `RECOMMENDED` · `OWNER_APPROVAL_REQUIRED` · `RUNTIME_VALIDATION_REQUIRED` | `PHASE_1_CORE_ONLY: true`, `ENABLE_ASYMMETRIC_TPSL: false`, `crowding = 0.0` |
| **AK-04** | `TRIM_25 = 1 NYSE iş günü` korunur **+** `SAME_OR_LOWER_TRIM_REPEAT_BLOCKED: true` eklenir (`TRIM_50/75`, `EXIT>=92`, Hard Stop serbest) | `RECOMMENDED` · `OWNER_APPROVAL_REQUIRED` | `TRIM_25: 1` NYSE iş günü (`EK-F`) |
| **AK-05** | 36/31/34 kanonik `schemas/` birleşimi; aşağı yönlü `±3` histerezis; `ENABLE_PYRAMIDING: false`; sabitlerin `EK-F`'e taşınması (sahte `1.15` iptal); açık pozisyonda `close_t` bazlı kalan `Effective_RR_Net` telemetrisi | `RECOMMENDED` · `OWNER_APPROVAL_REQUIRED` | `PHASE_1_CORE_ONLY: true`, `ENABLE_PYRAMIDING: false` |
| **AK-06** | `$5` altı (`ACHR`/`TE`), ETF (`GLD`/`EMXC`) ve belirsizler (`NATL`/`TE`) dışlanır; `NWR (19)` yardımcı katmandır; `CIK + 8-K/10-Q/F-1/20-F/6-K` SEC + broker ekstresi olmadan işlem/karar yok (`UNVERIFIED` ret) | `RECOMMENDED` · `EXTERNAL_DATA_REQUIRED` | `UNVERIFIED` veri `WAIT("DATA_QUALITY")`; `RECONCILIATION_REQUIRED` iken alım yok |
| **AK-07** | Yapısal/PIT + kurumsal aksiyon oranı (`%2`) + çift koşullu sıçrama `(|r_1d|>0.25 AND >6σ, taban 0.015)` + ikincil kaynaklı bilanço istisnası; şüphelide `HOLD + SAT_DATA_WARNING` | `RECOMMENDED` · `OWNER_APPROVAL_REQUIRED` · `RUNTIME_VALIDATION_REQUIRED` | Eksik/bozuk/şüpheli veride zorla satış kapalı (`HOLD`) |
