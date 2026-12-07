# TESLİMAT 4 — AÇIK KONULAR VE KARAR BEKLEYENLER (`AK-01` .. `AK-08`)

REV-C ilkesi gereği belirsiz noktalarda kendi başına keyfi eşik/parametre uydurulmamış, yazılım veya harici doğrulama gerektiren konular ana şartnameye zorla uygulanmamıştır. Aşağıdaki **8 madde**, sonraki mimari karar, araştırma mutabakatı veya Faz-1 uygulama aşaması için proje sahibi / Risk Komitesi onayını beklemektedir.

---

### `AK-01` — Canlı Kilit Açma Mimarisi (`LIVE_EXECUTION_ALLOWED`) ve Risk Komitesi PKI Yapısı (`V8-03`, `V8-06`)
- **Neden kesinleştirilemedi:** Şartnamede `LIVE_EXECUTION_ALLOWED = false` statik YAML kilidi olarak korunurken (`Kapak`, `EK-F`), Faz-3 sonrası canlıya geçişin (a) yalnızca versiyon kontrollü manuel konfigürasyon/deployment değişikliğiyle mi, yoksa (b) ayrı bir imzalı `AuthorizationService` / RBAC veritabanı tablosuyla mı açılacağı konusunda iki makul mimari seçenek vardır. Ayrıca Risk Komitesi (`committee_approved`) ve `OverrideAuthorization` için üye listesi, quorum sayısı, TTL ve HMAC/Ed25519 anahtar yönetimi tanımlı değildir.
- **Karar verilmesi gereken noktalar:**
  1. Faz-3 canlı emir yetkisi statik config bayrağı olarak mı kalacak, yoksa imzalı `AuthorizationService` katmanına mı taşınacak?
  2. `OverrideAuthorization` ve `committee_approved` için imza algoritması (Ed25519 / HMAC), quorum, `expires_at` TTL süresi ve `nonce` deposu şeması nedir?

### `AK-02` — `PaperTradingGate` Sinyal Kalite Formülü ve `max_signals = 100` Politikası (`V8-18`)
- **Neden kesinleştirilemedi:** `EK-G.4c` L8236'daki `quality = 1.0 - (exit_risk_score / 200.0)` formülü yüksek riskli meşru `TRIM`/`EXIT` sinyallerini (`score >= 65`) `0.675..0.50` ile cezalandırıp `avg_quality >= 0.70` eşiğini matematiksel olarak kilitler; ancak yerine konulacak gerçek kalite ölçütü şartnamede tanımlı değildir. Ayrıca `100` sinyal sonrası yeni sinyallerin sert hata mı döneceği yoksa son `100` kayan pencere mi tutulacağı belirtilmemiştir.
- **Karar verilmesi gereken noktalar:**
  1. Kalite puanı `Exit_Risk_Score` yerine gerçekleşmiş `PCR` (Profit Capture Ratio), `Effective_RR_Net` uyumu, whipsaw-free oranı veya veri tamlığı üzerinden nasıl hesaplanacak?
  2. `max_signals = 100` sınırında pencere kayan mı olacak, yoksa kapı değerlendirmesi o ana dek biriken sinyalleri dondurup onay/ret kararı mı verecek?
  3. Kalıcı SQLite/PostgreSQL tablosunun şeması nasıl tanımlanacak?

### `AK-03` — `crowding_score * 10.0` Katsayısı ve `V8-15` Test Sapması (`20.31 != 19.52`) (`V8-15`)
- **Neden kesinleştirilemedi:** `EK-G.3` (`compute_volume_inst_score`) asimetrik mod kapalıyken dahi `crowding_score * 10.0` eklerken, `78A.8` ve `EK-F` bu katsayıyı tanımlamamaktadır; `EK-G.5` `test_asymmetric_tpsl_disabled_preserves_v621_outputs` bu nedenle `20.31 != 19.52` hatasıyla başarısız olmaktadır.
- **Karar verilmesi gereken noktalar:**
  1. `crowding_score` katkısı `ENABLE_ASYMMETRIC_TPSL = false` veya `PHASE_1_CORE_ONLY = true` iken **sıfırlanmalı mı** (böylece v6.2.1 referansı birebir korunur), yoksa `crowding_contribution_multiplier = 10.0` `EK-F`'e eklenip v6.2.1 referans testi güncellenecek mi?

### `AK-04` — `TRIM_25` Cooldown Süresinin Nihai Ürün Onayı (`1` vs `5` İş Günü) (`V8-28`)
- **Neden kesinleştirilemedi:** REV-C ile ana şartname içi çelişki giderilerek `EK-F` kanonik kaynağına (`1 NYSE iş günü`) tekilleştirme yapılmıştır; ancak `ARFEZ_v8_0_DENETIM_ENVANTERI.md` §16.5 bunu proje sahibine açık ürün sorusu olarak bırakmıştır (`80A.2` ve `A6` daha önce `5 iş günü` yazmaktaydı).
- **Karar verilmesi gereken noktalar:** `TRIM_25` sonrası bekleme süresi kesin olarak `1 NYSE iş günü` olarak mı onaylanacak, yoksa `5 NYSE iş günü` mü tercih edilecek (eğer `5` seçilirse `EK-F` + `76.11.4` + `EK-G.5` testleri güncellenecektir)?

### `AK-05` — Şema Birleştirmesi (`PositionState` / `SatDecision` / `Audit`), `±3` Histerezis, `PYRAMID_CANDIDATE`, `EK-G.3` Magic Number'lar ve `Effective_RR_Net` Çağrı Semantiği (`V8-04`, `V8-10`, `V8-20`, `V8-23`, `V8-29`)
- **Neden kesinleştirilemedi:**
  1. `80A.1` (33 alan) vs `EK-G.2` (24 alan), `77A` (29 alan) vs `EK-G.3` (23 alan) ve `EK-F` `audit_trail_sat` (34 alan) vs `EK-G.4c` (5 alan) tam alan sözleşmesi için ortak `schemas/` veri modeli kararı gerekir.
  2. `±3` histerezis bandının uygulanabilmesi için `PositionState`'e `last_exit_risk_score` veya `active_score_band` kolonu eklenmesi gerekir (mevcut şemada bu alan yoktur).
  3. `EK-G.4c` L8197'nin ürettiği `PYRAMID_CANDIDATE` etiketinin `Bölüm 77 Adım 13` matrisine eklenmesi veya `BUY_CANDIDATE (PULLBACK)` ile değiştirilmesi gerekir.
  4. `EK-G.3` içindeki `0.999` (`high_t > stop * 0.999`), `1.15` (`target * 1.15`), `0.015` (breakeven+%1.5 vs `79A.2` %2!), `50_000_000` (`ADV`), `100 - score * 0.5` sabitleri `EK-F`'e taşınmalıdır.
  5. `EK-G.3`'te `compute_effective_rr_net` açık pozisyon izlemesinde `pos.entry_price` ve `new_stop` ile çağrılmaktadır; bu değerin yalnızca bilgi amaçlı mı loglanacağı yoksa açık pozisyonda güncel fiyat üzerinden mi hesaplanacağı netleştirilmelidir.

### `AK-06` — Araştırma Evreni (`41/42/45/46`), `$5` Altı Semboller, SEC Birincil Verileri ve Gerçek Portföy Mutabakatı (`V8-25`, `V8-26`, `V8-32`)
- **Neden kesinleştirilemedi:** Canlı SEC/EDGAR terminali, güncel piyasa fiyat akışı ve kullanıcının gerçek broker ekstresi bulunmamaktadır.
- **Karar / doğrulama gereken noktalar:**
  1. Kanonik hisse evreni `42` güncel izleme listesi mi, `45` A1 listesi mi (`ACHR` $3,38 ve `TE` $1,36 `< $5` eşiği altında elenecek mi; `NATL`/`TE` ticker kimlikleri kesinleşecek mi)?
  2. `GOOGL` birincil SEC 8-K, `DDOG` Q3, `SKHY` SEC F-1/20-F (ADS oranı & EPS), `DPC`/`ALH`/`YARW`/`BCBP` verilerinin PIT doğrulaması.
  3. 4 hisseli portföyün (`GOOGL`, `DDOG`, `SKHY`, `META`) gerçek hisse adedi, maliyet bazı, TL/USD hesap ayrımı ve 60G korelasyon matrisi mutabakatı.

### `AK-07` — Data Sanity Guard Günlük Fiyat Sıçrama / Bölünme Glitch Eşiği (`V8-14`)
- **Neden kesinleştirilemedi:** `Bölüm 80A.4` "bölünme/temettü düzeltme hatası" tespitinde `HOLD + SAT_DATA_WARNING` ister; ancak yüzde veya `σ` bazlı bir anomali eşiği (ör. `|r_1d| > %35` veya `> 6σ`) ana şartnamede sayısal parametre olarak tanımlanmamıştır.
- **Karar verilmesi gereken noktalar:** Kurumsal aksiyon/glitch filtresi için `EK-F`'e hangi günlük getiri veya `ATR`/`σ` anomali eşiği (ör. bölünme takvimi çapraz kontrolü ile birlikte) eklenecek?

### `AK-08` — Sonraki Faz Görevleri: Gerçek Python Deposu, v7 Güvenlik Yamaları, PostgreSQL CI, Walk-Forward Ablation ve `A0–A7` Senkronizasyonu (`V8-01`, `V8-02`, `V8-05..07`, `V8-09`, `V8-16`, `V8-17`, `V8-24`, `V8-31`)
Bu görev kapsamında **kapsam dışı** bırakılan, sonraki uygulama fazında zorunlu olan iş kalemleri:
1. **`A0–A7` Görev Belgeleri & Promptlar:** `A0`/`A7` sahte `IMPLEMENTED` etiketlerinin kaldırılması, `A5` eski `Effective_RR_Net` formülünün ve `A6` `0.64`/`TRIM_25=5` kalıntılarının REV-C'ye göre senkronize edilmesi, `A5–A7` modül grubu terminolojisinin netleştirilmesi.
2. **Gerçek Python Paket Ağacı (`0 .py` → 13 modül + `thresholds.yaml`):** Eksik 7 modülün (`pit_store`, `risk_engine`, `audit_trail`, `scoring_engine`, `backtest_engine`, `forecast_engine`, `execution_adapter`) ve `EK-G` modüllerinin gerçek repo dosyalarına çıkarılması.
3. **`KALANDENETİMLER.md` v7 Hatalarının Kapatılması:** `compute_effective_rr_net` çift `tp_offset` düşümünün düzeltilmesi, `CashLedger.resolve_shortfall()` RBAC akışının eklenmesi, `FillProcessor` girdi/`SELL` miktar guard'ları ve `internal_order_id` outbox eşleşmesinin düzeltilmesi, `OutboxWorker` `DEAD_LETTER` `prev_status` koruması.
4. **Bağımsız Doğrulama & Test Kapısı:** `test_min_edge_safety_margin_asymmetric` testinin yazılması, `test_regression_v621_decision_id_stable` çıktılarının kontrolü, gerçek PostgreSQL (`psycopg` `SKIP LOCKED`) entegrasyon testi, gerçek CI `pytest` / coverage ölçümü (`Bölüm 82` hedefleri) ve gerçek PIT veriyle `81A` 4'lü walk-forward ablation (`A/B/C/D`).
