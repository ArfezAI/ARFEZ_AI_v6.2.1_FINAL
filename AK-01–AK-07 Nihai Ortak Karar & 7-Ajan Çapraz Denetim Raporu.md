# ARFEZ AI v6.2.1-REV-D — AK-01–AK-07 NİHAİ ORTAK TASARIM KARARI, ÇAPRAZ DENETİM VE ŞARTNAME OLGUNLAŞTIRMA RAPORU

**Belge Türü:** Bağımsız Baş Denetim ve Nihai Ortak Karar Sentezi  
**Tarih:** 2026-12-07  
**Birincil Bağlayıcı Proje Kaynağı:** `GOOGLEAI_ARFEZ_AI_MASTER_SPEC_v6.2.1_REV-D.md` (`8.924` satır, `637.689` bayt; görev tanımındaki `ARFEZ_AI_MASTER_SPEC_v6.2.1_REV-D.md` kanonik ana şartnamesi)  
**Destekleyici REV-D Kaynakları:** `GOOGLEAI_ARFEZ_AI_REV-D_ACIK_KONULAR.md`, `GOOGLEAI_ARFEZ_AI_REV-D_DEGISIKLIK_LISTESI.md`, `GOOGLEAI_ARFEZ_AI_REV-D_DENETIM_RAPORU.md`, `GOOGLEAI_ARFEZ_AI_REV-D_SON_TUTARLILIK_DENETIMI.md`, `ARFEZ_v8_0_DENETIM_ENVANTERI.md`  
**Denetlenen 7 Ajan Raporu:** `CLOUDE` (`100` satır), `GEMINI` (`301` satır), `GROK` (`408` satır), `GHADGPT` (`646` satır), `GOOGLE` (`265` satır), `QWEN` (`564` satır), `ZAI` (`1.576` satır)  
**Tarafsızlık İlkesi:** Tüm 7 ajan raporu (Google raporu dâhil) eşit denetim standardına tabi tutulmuş; hiçbir ajan yalnızca kapsam uzunluğu, önceki REV-C geçmişi veya çoğunluk oyuna göre imtiyazlı kabul edilmemiştir.

---

## BÖLÜM I — YÖNETİCİ ÖZETİ VE TEMEL KARAR MİMARİSİ

### 1.1. Sistem Hazırlık Statüsü ve Değişmez Sınırlar
Bu çalışma yeni bir yazılım modülü yazma, GitHub deposunu değiştirme veya canlı işlem kilitlerini açma görevi değildir. İncelenen 7 ajan raporu ve `REV-D` ana şartnamesinin çapraz denetimi sonunda ARFEZ AI v6.2.1-REV-D sisteminin güncel hazırlık statüsü **değişmeden** aşağıdaki biçimde teyit edilmiştir:

> **Güncel Sistem Statüsü:** `SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED / CANLI İŞLEME HAZIR DEĞİL`

Bu rapor boyunca **7 değişmez güvenlik kilidi** eksiksiz korunmuş ve ek olarak `AK-05` kapsamında piramitleme için 8. statik güvenlik bayrağı (`ENABLE_PYRAMIDING: false`) tanımlanmıştır:
- `LIVE_EXECUTION_ALLOWED: false`
- `AUTO_EXECUTE_DEFAULT: false`
- `PHASE_1_CORE_ONLY: true`
- `ENABLE_ASYMMETRIC_TPSL: false`
- `ENABLE_CAPITAL_ROTATION: false`
- `ENABLE_S_VOLUME_INST: false`
- `ENABLE_S_VALUATION: false`
- *(Yeni — `AK-05`)* `ENABLE_PYRAMIDING: false`

### 1.2. Yedi Ajanın Genel Kalite Profili (Tarafsız Kıyaslama)
7 raporun yalnızca sonuç önerileri değil, matematiksel formülleri, kod/şema referansları, kenar durumları ve dış veri dürüstlükleri incelenmiştir:
- **En Yüksek Doğrudan Mühendislik ve Sınır Durumu Kalitesi:** `CLOUDE` (`100` satırda kompakt olmasına karşın şartnamedeki gizli öncelik tersliğini, `Data Sanity Guard > Kill Switch LATCHED` çakışmasını, `n <= 100` lock-out hatasını ve `PCR/PPR` isim bölünmesini tek başına veya en net yakalayan rapordur) ve `QWEN` (`Exit_Risk_Score`'dan bağımsız kalite metriği, `LCB95` istatistiksel kapısı, çeşitlilik/rejim kapsamı, 5 günde kümülatif trim tavanı, `60d robust MAD` ölçeği ve `2` iş günü karantina eskalasyonu ile en olgun nicel çerçeveyi kurmuştur).
- **Güçlü Sistem ve Semantik Ayrım Katkısı:** `GHADGPT` (`PositionState` / `SatDecision` / `SatAuditEvent` üç katmanını tek şişirilmiş tabloda eritmek yerine semantik olarak ayrı tutmuş, birincil SEC CIK/F-1/20-F yapılarını doğru çerçevelemiştir) ve `GROK` (özlü, doğru, `AK-03` matematiğini doğru doğrulayan ve `OR` mantığını koruyan yapı).
- **Dengeli Ama Eksik/Dikkatsiz Alanlar:** `GOOGLE` (genel çerçevesi temiz ve `AK-03` aritmetiği tam doğru; ancak `L53`'te `COMMITTEE_QUUM` yazım hatası barındırmakta, `AK-01`'de `Approval TTL` ile `Execution Session TTL` ayrımını kurmayıp `30 gün` gibi uzun canlı pencere bırakmakta, `AK-02` gerçekleşme formülü yerine ağırlıklı ortalama şablonuyla yetinmekte ve `EK-G.3` gizli öncelik tersliğini atlamaktadır) ve `GEMINI` (doğru eksende ama soyut formül ağırlıklarını belirlememiş, `AK-05`'te `PYRAMID_CANDIDATE`'i yanlışlıkla `BUY_CANDIDATE`'e eşlemiş ve `AK-07`'de `AND` eğilimiyle riskli bir kör nokta yaratmıştır).
- **En Uzun Fakat En Kritik Teknik Hataları İçeren Rapor:** `ZAI` (`1.576` satır ile hacimce en büyük metni ve kapsamlı akış diyagramlarını üretmiş olsa da, doğrudan uygulanması hâlinde sistemi bozacak **4 kritik hata** içermektedir: (1) `AK-05` ±3 histerezis kodunda işaret ve sınır hatası (`band_upper_bound + 3` ve `65 + 3 = 68`), (2) `AK-05` `PYRAMID_CANDIDATE` kapalıyken açık pozisyona `BUY_CANDIDATE` döndürme çelişkisi, (3) `AK-05` `EK-G.3` magic number'larını (`0.015` ve `50M`) yanlış parametrelerle etiketleyip gerçek veri yokken iyimser varsayılanları koruması ve `100 - 0.5*ERS`'yi ceza sanması, (4) `AK-03`'te `test_asymmetric_tpsl_disabled` sapmasını `crowding_score=1.0` varsayımıyla yanlış açıklayıp `EK-F`'e onaysız `10.0` katsayısını yazmaya çalışması).

### 1.3. Tek Bakışta AK-01–AK-07 Nihai Ortak Karar Matrisi

| AK | Konu | Nihai Ortak Karar (Tek Cümle) | Karar Statüsü | Kilit Etkisi |
|---|---|---|---|---|
| **AK-01** | Canlı İşlem Yetkilendirme & PKI | Statik YAML kilidi **VE** çalışma zamanı `AuthorizationService` (Ed25519 + RFC 8785 JCS, `2/3` quorum, `24 saat` `Approval_TTL`, `5 NYSE seansı` max `Session_TTL`, UUIDv4 `nonce`, `config_hash` bağı, NIST SP 800-57 `180 gün` anahtar rotasyonu) birlikte zorunlu; HMAC komite imzasında yasak; fail-closed. | `OWNER_APPROVAL_REQUIRED` + `RUNTIME_VALIDATION_REQUIRED` | `LIVE_EXECUTION_ALLOWED: false` korunur |
| **AK-02** | `PaperTradingGate` Kalite & Sinyal Politikası | `1 - Exit_Risk_Score/200` kaldırılır; `Exit_Risk_Score`'dan bağımsız ex-post `5` bileşenli `Q_i = 0.30*SAT_PCR + 0.25*WF + 0.20*EF + 0.15*DI + 0.10*RA`, kalıcı `PaperSignalStore`, **rolling son 100 olgunlaşmış sinyal** penceresi (`n >= 75`, tek taraflı `%95 LCB >= 0.65`, `mean(Q) >= 0.70`, çeşitlilik + advers rejim tabanları); `PCR` vs `PPR` ayrıştırılır. | `RECOMMENDED` + `OWNER_APPROVAL_REQUIRED` + `RUNTIME_VALIDATION_REQUIRED` | `LIVE_EXECUTION_ALLOWED: false` korunur |
| **AK-03** | `crowding_score * 10.0` (`V8-15`) | `crowding_score` yalnızca **üçlü koşul** (`PHASE_1_CORE_ONLY=false` VE `ENABLE_S_VOLUME_INST=true` VE `ENABLE_ASYMMETRIC_TPSL=true`) sağlandığında aktiftir; Faz-1 ve `asym=false`'da katkı kesinlikle `0.0` olur (`19.52` referansı korunur). `10.0` katsayısı `EK-F`'e `null` (`OWNER_CALIBRATION_PENDING`) konur ve Faz-2 `81A` ablation kanıtı olmadan açılmaz. | `RECOMMENDED` (koruma) + `OWNER_APPROVAL_REQUIRED` (Faz-2 katsayı) | `ENABLE_ASYMMETRIC_TPSL: false` & `ENABLE_S_VOLUME_INST: false` korunur |
| **AK-04** | `TRIM_25` Cooldown & Öncelik Sırası | `1 NYSE işlem seansı` (`09:30–16:00 ET`, erken kapanış `13:00 ET` takvimi) tek kanonik değerdir; ancak yalnızca `SAME_OR_LOWER_TRIM_REPEAT_BLOCKED` engellenir, `+3` marjlı kademe yükseltme (`TRIM_50/75`) serbesttir; 5 NYSE gününde max `2` olay / `%50` kümülatif trim sınırı konur ve `EK-G.3` `ERS >= 92` öncelik tersliği düzeltilir. | `RECOMMENDED` + `OWNER_APPROVAL_REQUIRED` (`1` seans nihai ürün onayı) | Değişmez |
| **AK-05** | Tek Şema, `±3` Histerezis, `PYRAMID`, Sabitler, `Effective_RR_Net` | Üç ayrı semantik şema sözleşmesi (`PositionState` `36`, `SatDecision` `31`, `SatAuditEvent` `34` alan) tek `schemas/` modülünde birleştirilir; gerçek `Schmitt` aşağı-yön histerezisi (`T_low - 3` + 2 çevrim opsiyonu) kurulur; `ENABLE_PYRAMIDING: false` iken açık pozisyona **`HOLD`** döner; sahte `1.15`/`0.015`/`50M` fallback'leri kaldırılıp fail-safe yapılır; `entry` vs `forward` R/R ayrılır (kapı yalnız AL girişinde). | `RECOMMENDED` + `OWNER_APPROVAL_REQUIRED` + `RUNTIME_VALIDATION_REQUIRED` | `ENABLE_PYRAMIDING: false` eklenir |
| **AK-06** | Evren, SEC Doğrulama & 4 Hisseli Portföy Mutabakatı | `$5.00` alt sınırı ana evrende mutlak ve istisnasızdır; 3 katmanlı evren (`Core Approved` / `NWR Watchlist` / `Portfolio Tracking`); `SKHY` (`CIK 0002120882`, Nasdaq `SKHY` 1:10 ADS) ile `GOOGL/DDOG/META` SEC kimlikleri dış aramayla teyit edilse de canlı finansal rakamlar ve 4 hisseli portföy ağırlık/maliyet/60G korelasyonu **dış veri yokluğu nedeniyle `UNVERIFIED`** kalır; kör veriyle emir/mutabakat yasaktır. | `EXTERNAL_DATA_REQUIRED` + Politika `RECOMMENDED` | Değişmez |
| **AK-07** | Data Sanity Guard & Günlük Fiyat Sıçraması | 4 aşamalı anomali koruyucu: kurumsal aksiyon/earnings (`76.8`) ön filtresi + **`\|r_1d\| >= 0.35` VEYA (`OR`) `\|z\| >= 6.0 * MAD_60`** karantina tetiği (`AND` reddedildi). Anomali **tek başına satış durdurur (`HOLD + SAT_DATA_WARNING`)**, `2 NYSE iş günü` max karantina eskalasyonu (`RECONCILIATION_REQUIRED`) eklenir ve portföy düzeyi `Kill Switch LATCHED` sıralama çakışması giderilir. | `RECOMMENDED` + `OWNER_APPROVAL_REQUIRED` + `RUNTIME_VALIDATION_REQUIRED` | Değişmez |

---

## BÖLÜM II — 7 AJANIN METODOLOJİK VE TEKNİK DENETİMİ (HATA, TUTARSIZLIK VE EKSİK BULGULAR)

Bu bölümde her ajanın raporu; matematiksel tutarlılık, `REV-D` uyumu, güvenlik etkisi ve gerçekçilik açısından denetlenmiştir.

### 2.1. `ZAI` (`1.576` satır — En Kapsamlı Metin, Ancak En Tehlikeli Uygulama Hataları)
`ZAI` raporu akış diyagramları, tablo düzeni ve kapsam genişliği açısından detaylıdır; ancak doğrudan şartnameye alınsaydı sistemde ciddi güvenlik ve davranış hatalarına yol açacak **5 doğrulanmış teknik hata** barındırmaktadır:
1. **Doğrulanmış Matematik/Mantık Hatası (`AK-05` Histerezis Ters Yönü — `ZAI L812–830`):**
   - `ZAI`, aşağı yönlü histerezisi `threshold = band_upper_bound(band) + HYSTERESIS_BAND # +3` şeklinde yazmış ve hemen altındaki örnekte `65 + 3 = 68` hesaplayarak *"Score 68 → `68 < 65 + 3 = 68` → `TRIM_25` korunur. Score 62'ye düşerse → `62 < 68` → `WATCH`'a iner"* demiştir (`L830`).
   - Bu ifadede iki ayrı hata vardır: (i) `band_upper_bound` yazıp alt sınırı (`65`) yerine koymuştur; (ii) `65 + 3 = 68` yönü **terstir**! Aşağı inerken eşik gevşetilmez, tampon bırakılır: `TRIM_25 [65, 75)` bandından aşağı çıkmak için eşik `T_low - 3 = 65 - 3 = 62` olmalıdır. `ZAI`'nin `if current_score < 68: new_band = map_score_to_band(current_score)` kodu çalıştırıldığında `score = 64` iken `map_score_to_band(64)` doğrudan `WATCH` döndürür; yani histerezis tamponu **hiç çalışmaz** (`64` puanında anında düşer)!
2. **Doğrulanmış Kural Çelişkisi (`AK-05` `PYRAMID_CANDIDATE -> BUY_CANDIDATE` — `ZAI L834–842`, `L1552`):**
   - `ZAI`, `if sat_decision.action == "HOLD": if al_action == "BUY_CANDIDATE":` bloğunun `ENABLE_PYRAMIDING=false` dalında `return "BUY_CANDIDATE"` yazmıştır (`L841`).
   - Oysa bu dal **yalnızca açık bir pozisyon varken** (`pos` mevcut ve `SAT == HOLD` iken) çalışır. `Bölüm 77 Adım 13` gereği `BUY_CANDIDATE` yalnızca **açık pozisyon yokken** üretilebilir; açık pozisyona `BUY_CANDIDATE` döndürmek ya üst akışta çift alım (gizli piramitleme) tetikler ya da şema çelişkisi üretir. Doğru davranış `HOLD`'dur (`Claude`, `GHADGPT`, `Qwen`, `Google` bu konuda haklıdır).
3. **Yanlış Okunmuş `EK-G.3` Magic Number'ları ve Güvensiz Fallback (`ZAI L874–878`):**
   - `ZAI`, `EK-G.3` `L8006`'daki `0.015` (`median_spread_20d` fallback'i) değerini **`sat.liquidity.min_adv_ratio`** olarak, `L8007`'deki `50_000_000` (`adv_20` fallback'i) değerini **`sat.universe.min_market_cap_usd`** olarak ve `L8074`'teki `100.0 - exit_risk * 0.5` confidence skorunu **`exit_risk_penalty_formula`** olarak yanlış isimlendirmiştir.
   - Dahası, eksik veri anında sahte iyimser varsayılanlar (`1.15`, `0.015`, `$50M`) kullanarak likiditeyi suni biçimde "sağlıklı" gösteren bu sabitleri temizlemek yerine `EK-F`'te kanonikleştirerek sahte veri enjeksiyonunu kalıcılaştırmıştır (`Bölüm 74 İlke 9` ve `76.7.1` ile çelişir).
4. **Yanlış `AK-03` Sayısal Açıklaması ve Onaysız YAML Yazımı (`ZAI L441`, `L505–507`, `L540`, `L1410`):**
   - `ZAI`, `test_asymmetric_tpsl_disabled_preserves_v621_outputs` testindeki `20.31 != 19.52` sapmasını anlatırken giriş verisinde `crowding_score = 1.0` varmış gibi yazmış ve `0.79` farkı belirsiz/yanlış ağırlıkla ilişkilendirmiştir. Oysa `EK-G.5 L8470`'te `crowding_score = 0.30` ve `S_volume_inst` tabanı `0.0`'dır; gerçek türetim `(0.30 × 10.0) × (0.22 / 0.84) = 0.785714 ≈ +0.79` şeklindedir.
   - Ayrıca REV-D `DEGISIKLIK_LISTESI` (`RC-22`) tarafından **açıkça RED edilmiş** olan `crowding_contribution_multiplier: 10.0` değerini tekrar `EK-F`'e aktif YAML parametresi olarak koymayı önermiştir (`L540`, `L1410`).
5. **Diğer Küçük Çelişki (`AK-02` `realized_pnl_post_exit` — `ZAI L355`):**
   - `EXIT` sonrasında *"realized_pnl_post_exit"* ifadesi tanımsızdır (çıkış sonrası gerçekleşen ek P&L olmaz; ya çıkış anında kilitlenen kâr/MFE oranı ya da kaçınılan zarar ölçülür) ve `PCR >= 0.60 -> 1.0` kırpması yüksek kaliteli sinyalleri ayırt etmeyi körleştirir.
- **Z.AI'nin Güçlü Katkısı:** `AK-01` için `HMAC` vs `Ed25519` non-repudiation ayrımı, `AK-02` `20 iş günü` olgunlaşma sonrası `finalized` vs `provisional` akışı, `AK-07` `%35 OR 6σ` gerekçesi ve kapsamlı durum geçiş diyagramları değerlidir.

### 2.2. `CLOUDE` (`100` satır — En Keskin Gizli Bug Avcısı)
- **Güçlü Yanları ve Benzersiz Katkıları:**
  1. `EK-G.3 L8021–8034` aksiyon zincirindeki **öncelik tersliğini** (High `dist_days` / `CLIMAX_TOP` / `z_price > 2.5` `TRIM`'lerinin `exit_risk >= 92` `EXIT`'inden önce gelmesi) yakalayan **tek veya en net rapor**dur.
  2. `EK-G.3 L7744–7787` arasında `Data Sanity Guard`'ın `Kill Switch LATCHED` kontrolünden **önce** çalışarak portföy düzeyindeki zorunlu `LATCHED` çıkışını tek bir hissenin bozuk barıyla bloke edebildiğini yakalamıştır.
  3. `EK-G.4b L8248`'deki `min_signals <= n <= max_signals` koşulunun `101.` sinyalde kapıyı kalıcı olarak kilitlediğini tespit etmiştir.
  4. `76.11.0` ("PPR") vs `EK-F` (`BACKTEST_MIN_PCR`) terminoloji çatallaşmasını ortaya çıkarmıştır.
  5. `Approval TTL` (`24 saat`) ile `Execution Session TTL` (`5 NYSE seansı`) ayrımını ilk öneren ajanlardan biridir.
  6. `AK-05`'te eksik veri fallback sabitlerinin (`1.15`, `0.015`, `$50M`) tehlikesini ve `confidence_score = 100 - ERS*0.5` kalibrasyon eksikliğini net göstermiştir.
- **Eksikleri / Sınırları:** `DEGISIKLIK_LISTESI` ve `DENETIM_RAPORU` belgelerini tam okumadığını açıkça beyan etmiştir (`L14`); `AK-02` kalite formülünün kesin sayısal ağırlıklarını `null` bırakarak somut bir başlangıç ağırlık vektörü önermemiştir; `EK-G.3`'teki `5` günde kümülatif trim limiti mekanizmasını `AK-04`'e eklememiştir.

### 2.3. `QWEN` (`564` satır — En Olgun Nicel ve İstatistiksel Mimari)
- **Güçlü Yanları ve Benzersiz Katkıları:**
  1. `AK-02`'de `Exit_Risk_Score`'dan **tamamen bağımsız** `5` bileşenli `Q_i = 0.30*SAT_PCR + 0.25*WF + 0.20*EF + 0.15*DI + 0.10*RA` formülünü, tek taraflı `%95 LCB >= 0.65` istatistiksel kapısını, pozisyon/sembol çeşitlilik alt sınırlarını (`>=20` pozisyon, `>=10` sembol) ve **advers rejim kapsama kuralını** (`RISK_OFF + HIGH_VOLATILITY + CRISIS_STRESS >= 15` olgunlaşmış sinyal) tanımlamıştır.
  2. `AK-04`'te `TRIM_25 = 1 NYSE iş günü` korunurken kademe yükseltme muafiyetini (`TRIM_50`/`TRIM_75` izinli, yalnız aynı/düşük kademe bloklu) ve **5 NYSE gününde en fazla 2 olay ve <= %50 kümülatif trim tavanını** getirerek arka arkaya gün içi erime (cascade trim) riskini çözmüştür.
  3. `AK-05`'te iki ayrı R/R metriğini (`entry_based_rr_net` telemetri vs `forward_rr_net` karar/rotasyon) matematiksel olarak ayırmış ve `effective_rr_min = 1.5` kapısının asla açık pozisyondaki risk-azaltıcı TRIM/EXIT'i engelleyemeyeceğini kanıtlamıştır.
  4. `AK-07`'de `60` günlük **robust MAD (`1.4826 * MAD`)** tabanlı `6σ` eşiği ile sabit `2 NYSE iş günü` max karantina eskalasyonu (`RECONCILIATION_REQUIRED`) önererek sonsuz karantina riskini kapatmıştır.
- **Eksikleri:** `EK-G.3 L8021–8034` öncelik tersliğini (`DIST_DAYS_HIGH`/`CLIMAX` > `ERS >= 92`) `CLOUDE` kadar doğrudan satır bazında vurgulamamıştır. Ayrıca `AK-06` dış SEC/Nasdaq araştırması canlı ağ yerine bilgi tabanı seviyesinde bırakılmıştır.

### 2.4. `GHADGPT` (`646` satır — En Güçlü Şema Ayrımı ve Birincil SEC Çerçevesi)
- **Güçlü Yanları:**
  1. `AK-05`'te `PositionState`, `SatDecision` ve `SatAuditEvent` üçlüsünün tek bir devasa nesneye sıkıştırılmak yerine kendi sorumluluk sınırlarıyla (kalıcı durum vs anlık karar yükü vs append-only 34 alan audit) ayrışması gerektiğini savunmuştur.
  2. `AK-06` için canlı SEC/EDGAR ve Nasdaq verilerini bağımsız doğrulamaya çalışmış ve `SKHY` (`CIK 0002120882`, `SKHYV` -> `SKHY`, Citibank 1:10 ADS, Form F-1/20-F/6-K) ile `GOOGL/DDOG/META` CIK'lerini doğrulamıştır (tarafımızca `search_web` ile birincil teyit edildi).
  3. `AK-02` için block-bootstrap `%95` güven aralığı ve `RCO` (karşı-olgusal "hold" getirisi) perspektifini getirmiştir.
- **Eksikleri / Dikkat Gerektiren Noktalar:** `AK-07`'de tek bar karantinasının uzun sürmesi hâlindeki eskalasyon prosedürünü detaylandırmamış; `AK-04`'te 5 günlük kümülatif trim sınırı koymamış; `EK-G.3` öncelik tersliğini yakalamamıştır.

### 2.5. `GOOGLE` (`265` satır — Tarafsız Denetim Bulguları)
- **Güçlü Yanları:** `AK-03` `0.785714` (`19.52 -> 20.31`) matematiğini doğru türetmiştir; `Effective_RR_Net` maliyet tabanı ve çift cezalandırma yasağını iyi korumuştur; `AK-01` için NIST SP 800-57 `180 gün` anahtar rotasyon standardını net tanımlamıştır.
- **Doğrulanmış Hataları / Zayıf Noktaları (Tarafsız Tespit):**
  1. `L53`'te YAML anahtar adını **`COMMITTEE_QUUM`** şeklinde yanlış yazmıştır (`QUORUM` yerine tipografik hata).
  2. `AK-01`'de `LIVE_AUTH_TTL_DAYS: 30` ile imzalı tekil canlı yetkiye **30 gün** geçerlilik vermiş (`L45`, `L53`), `Approval TTL` (imza tüketim süresi) ile `Session TTL` (seans süresi) ayrımını yapmamıştır.
  3. `AK-02`'de kaliteyi 4 bileşen olarak önermesine rağmen somut deterministik formülü ve `n > 100` rolling pencere kuralındaki `min <= n <= max` bug'ını `EK-G.4b` düzeyinde tam çözememiştir.
  4. `EK-G.3 L8021–8034` öncelik tersliğini ve `L7744` vs `L7787` (`Data Sanity > Kill Switch LATCHED`) sırasını atlamıştır.

### 2.6. `GROK` (`408` satır — Özlü ve Tutarlı, Ancak Detay Derinliği Sınırlı)
- **Güçlü Yanları:** `AK-03` (`19.52` korunumu), `AK-05` (`ENABLE_PYRAMIDING=false -> HOLD`, `Remaining_RR_Net` ayrımı) ve `AK-07` (`|r| >= 35% OR |z| >= 6σ`) kararları doğrudur.
- **Eksikleri:** `AK-01` TTL (`24s`/`72s`) seçeneğinde `72 saat` override penceresi acil durum için gereksiz uzundur; `AK-02`'de `Exit_Risk_Score` dışı çeşitlilik ve advers rejim kapsam tabanları eksiktir; `EK-G.3` öncelik tersliği ve Data Sanity vs LATCHED sırası atlanmıştır.

### 2.7. `GEMINI` (`301` satır — Doğru Ana Yön, Ancak Kritik Detay Açıkları)
- **Güçlü Yanları:** `AK-01`–`AK-07` için her bölümde 8 maddelik temiz değerlendirme şablonu kullanmış; sahte veriye kesin ret tutumu (`UNVERIFIED` reddi) doğrudur.
- **Doğrulanmış Zayıf Noktaları:**
  1. `AK-05`'te `PYRAMID_CANDIDATE` kapalıyken `BUY_CANDIDATE` döndürmeyi önermiştir (`L291`) — `ZAI` ile aynı mantık çelişkisidir!
  2. `AK-02` formülünde `w_1..w_4` ağırlıklarını, ufukları (`5d/10d/20d`) ve bileşen formüllerini tamamen belirsiz bırakmıştır.
  3. `AK-07`'de *"yüzde (%35) + sigma (6σ) hibrit"* ifadesinde `OR` yerine `AND` eğilimi riski bırakarak düşük volatiliteli hisselerde `%15` glitch veya yüksek volatiliteli hisselerde `%40` bozuk verinin kaçma ihtimalini açık bırakmıştır.

---

## BÖLÜM III — KARŞILAŞTIRMALI 7-AJAN POZİSYON TABLOSU (AK-01–AK-07)

| Konu | CLOUDE | GEMINI | GROK | GHADGPT | GOOGLE | QWEN | ZAI |
|---|---|---|---|---|---|---|---|
| **AK-01** Yetki & PKI | Statik **VE** Runtime; Ed25519 + JCS; `2/3`; Approval `24s` + Session `5 gün`; `180g` rotasyon | Statik **VE** Runtime; Ed25519; `2/3`; TTL/nonce/rotation | Statik **VE** Runtime; Ed25519; `2/3`; `24s/72s` TTL; `180g` | Statik hard-deny **VE** Runtime Ed25519; `2/3`; kısa TTL + scope | Statik **VE** Runtime; Ed25519; `2/3` (`COMMITTEE_QUUM` typo); `30g` live / `4s` override | Statik **VE** Runtime; Ed25519; `2/3`; `24s` release / `15dk` override; `180g` | Hibrit Statik **VE** Runtime; Ed25519; `2/3`; `4s` override / `7g` live; `90-180g` |
| **AK-02** Gate Kalite & Sinyal | Ex-post sonuç (`koruma+değer+whipsaw`), `null` eşik, kalıcı rolling `100`, `n>100` bug fix, `PCR/PPR` ayrımı | Ex-post 4 bileşen (ağırlık yok), kalıcı rolling `100` | `0.40 PCR + 0.25 RR + 0.20 WF + 0.15 PIT`, rolling `100` | `0.30 PCR + 0.25 WFR + 0.20 PIT + 0.15 EXE + 0.10 RCO`, bootstrap `%95 CI`, rolling `100` | Ağırlıklı ortalama şablonu (detay zayıf), rolling `100` | `0.30 SAT_PCR + 0.25 WF + 0.20 EF + 0.15 DI + 0.10 RA`, `LCB95 >= 0.65`, çeşitlilik + advers rejim | `0.40 PCR_post_exit + 0.25 WF + 0.20 RR + 0.15 DI`, rolling `100` (`post_exit` kavramsal hata) |
| **AK-03** Crowding (`V8-15`) | Yalnız `asym=true` & Faz-2 iken; `0.7857` kanıtlı; `10.0` `null` | Faz-1/asym=false `0.0`; `10.0` beklemede | Faz-1/asym=false `0.0`; `10.0` beklemede | `ENABLE_CROWDING_SCORE: false`; Faz-1 `0.0` | Üçlü kapıda aktif; `0.7857` kanıtlı; `10.0` onay bekler | Üçlü kapıda aktif; `CANDIDATE` (ablation şartlı) | Asim kapalı `0.0`, ancak **`10.0`'ı `EK-F`'e yazdı (RED)** & `c=1.0` yanlış açıklama |
| **AK-04** `TRIM_25` Cooldown | `1` NYSE seansı; `+3` yükseltme muaf; öncelik tersliği fix | `1` NYSE iş günü; klasik istisnalar | `1` NYSE iş günü; EXIT/HardStop muaf | `1` NYSE iş günü; ciddi aksiyon muaf | `1` NYSE iş günü; klasik istisnalar | `1` NYSE iş günü; kademe yükseltme + 5g `<=2` / `<=%50` tavan | `1` NYSE iş günü (kısmen seans/cooldown detaysız) |
| **AK-05** Şema / Histerezis / PYRAMID | Tek `schemas/` (35+4); Schmitt `T_low-3`; **`HOLD`**; sahte fallback kaldır; `entry vs forward RR` | `35/29/34`; histerezis; **`BUY_CANDIDATE`** (hatalı); sabitler EK-F'e | Tek şema; `±3`; **`HOLD`**; `Remaining_RR_Net` ayrımı | Üç ayrı şema (`33+2 / 29 / 34`); `±3`; **`HOLD`**; `entry vs remaining RR` | `35/29/34`; `±3`; **`HOLD`**; sabitler EK-F'e; RR notu | Tek v1 şema; `±3` + 2 çevrim; **`HOLD`**; `entry vs forward RR` | `35/30/34`; **`T_low+3` ters histerezis (HATA)**; **`BUY_CANDIDATE` (HATA)**; **magic no. yanlış isim (HATA)** |
| **AK-06** Evren / SEC / Portföy | `$5` mutlak; 3 katmanlı evren; SEC prosedür; `SKHY` dış araştırma; veri bekler | `$5` koru; dış veri yoksa `UNVERIFIED` | `$5` koru; dış veri yoksa ret; mutabakat bekler | `$5` koru; `GOOGL/DDOG/META/SKHY` SEC doğrulamalı + portföy `UNVERIFIED` | `$5` koru; 41/42/45/46 prosedür; dış veri bekler | `$5` mutlak; 7 kapılı evren; SEC+ADS prosedür; tüm rakamlar dış veri bekler | `$5` koru (`$3` istisna yok); SEC prosedür; dış veri bekler |
| **AK-07** Data Sanity Guard | `%35 OR 6σ`; karantina -> CA/2.kaynak; `LATCHED` sırası fix | `%35 + 6σ` hibrit (`AND` belirsiz); CA/earnings ayrımı | `%35 OR 6σ`; CA/earnings ayrımı; `HOLD+WARNING` | Anomali karantinası + CA + multi-source; `HOLD` | `%35 OR 6σ`; CA + earnings ayrımı; `HOLD` | `%35 OR 6σ_MAD60`; 4 aşamalı; `2g` eskalasyon; `KS` ayrımı | `%35 OR 6σ`; CA/earnings ayrımı; `HOLD` |

---

## BÖLÜM IV — AK-01–AK-07 NİHAİ ORTAK TASARIM KARARLARI VE ÇELİŞKİ ÇÖZÜMLERİ

---

### AK-01 — Canlı İşlem Yetkilendirme Mimarisi ve PKI / Quorum / TTL / Nonce

#### 1. REV-D Bağlayıcı Mevcut Durumu ve Çelişkiler
- `Bölüm 76.11.0` (`L3769–3774`), `LIVE_EXECUTION_ALLOWED = false` statik kilidini tanımlar ve açılış için üç `AND` koşulu koyar: (1) `PaperTradingGate.can_unlock_live()` → `(True, "LIVE_EXECUTION_UNLOCK_READY")`, (2) Risk Komitesi kriptografik imzalı onay kaydının `audit_trail`'e yazılması (`Bölüm 76.12`), (3) `config/thresholds.yaml` (`EK-F`) değişikliği ve commit'i.
- `Bölüm 85.1` (`L5994–6002`), Gate'in salt-okunur olduğunu vurgular ve Faz-3'te statik YAML bayrağı vs ayrı `AuthorizationService` katmanı kararını proje sahibine bırakır.
- `ARFEZ_v8_0_DENETIM_ENVANTERI.md` `V8-06`: harici `v7` prototipinde `verify_ks_override_auth` fonksiyonunun yalnızca `len(signature) >= 16` kontrolü yaptığı (kriptografik doğrulama olmadığı) raporlanmıştır.

#### 2. 7 Ajan Pozisyonlarının Teknik Eleştirisi
- **Tam Konsensüs Doğrusu:** Yedi ajanın tamamı (1) "Seçenek A (statik YAML) **VE** Seçenek B (çalışma zamanı `AuthorizationService`)" hibrit `AND` kilidini, (2) **Ed25519 (RFC 8032)** asimetrik imzayı ve `2/3` komite quorumunu seçmiştir.
- **Çelişki Noktası 1 (`HMAC` Kullanımı):** `GOOGLE` ve `GROK` yalnızca asimetrik `Ed25519` önerirken, `76.11.0` metninde geçmişten kalan `"RBAC/HMAC veya Ed25519"` ifadesi bulunuyordu. **`CLOUDE`, `QWEN`, `ZAI` haklıdır:** Paylaşımlı gizli anahtar (`HMAC`, RFC 2104) simetrik olduğu için **inkâr edilemezlik (`non-repudiation`) sağlamaz** (doğrulayıcı sunucu da imza üretebilir). Komite onaylarında `HMAC` **yasaklanmalı**, yalnız `Ed25519` (RFC 8032) zorunlu tutulmalıdır (`HMAC` en fazla iç servisler arası kısa ömürlü taşıma doğrulaması ile sınırlıdır).
- **Çelişki Noktası 2 (`TTL` Süreleri):**
  - `GOOGLE` `LIVE_AUTH_TTL_DAYS: 30` önermiş ve üstelik `L53`'te `COMMITTEE_QUUM` yazım hatası yapmıştır. 30 günlük imzalı bir canlı geçiş paketinin TTL süresi içinde geri çekilebilme ve kapsam daraltma esnekliği düşüktür.
  - `GROK` override için `72 saat` önermiştir; acil Kill Switch override için 72 saat tehlikeli derecede uzundur.
  - `QWEN` (`15 dk` override / `24s` release) ve `CLOUDE` (`24 saat` `Approval_TTL` + azami `5 NYSE işlem seansı` `Session_TTL`) yaklaşımları en güvenlisidir.
- **Eksik Kalan Kritik Detay:** İmzalanacak JSON nesnesinde anahtar sırası/boşluk farklılıklarının imza doğrulamasını bozmaması için **RFC 8785 (JSON Canonicalization Scheme - JCS)** zorunluluğu `CLOUDE` ve `QWEN` dışında birçok ajan tarafından unutulmuştur.

#### 3. Matematiksel / Mimari Doğrulama ve `SYNTHESIS_NEW_PROPOSAL`
- **`SYNTHESIS_NEW_PROPOSAL` (`AK-01-S1` — İki Aşamalı TTL & `Kill Switch` Otomatik İptal):** Komitenin imzaladığı yetki nesnesinin tüketilme süresi (`APPROVAL_CONSUME_TTL_HOURS = 24`) ile canlı işlem penceresinin çalışma süresi (`EXECUTION_SESSION_MAX_SESSIONS = 5` NYSE seansı; her oturum kapanışında yenilenebilir) ayrıştırılır. Ayrıca **`Kill Switch` `RESTRICTED` veya `LATCHED` durumuna geçtiği anda aktif canlı yetki oturumu otomatik `REVOKED` edilir**; Kill Switch açıldıktan sonra eski Ed25519 oturumu geçerliliğini koruyamaz.
- **6 Zorunlu `AND` Önkoşulu (`fail-closed`):**
  1. `config/thresholds.yaml` (`EK-F`): `LIVE_EXECUTION_ALLOWED == true` (yalnız imzalı Git PR ile; varsayılan `false`),
  2. `PaperTradingGate.can_unlock_live("NORMAL")` → `(True, "LIVE_EXECUTION_UNLOCK_READY")` + değişmez `gate_report_sha256`,
  3. `AuthorizationService` üzerinde `2/3` farklı `key_id`'li geçerli **Ed25519** imza (`RFC 8032`) — `RFC 8785` JCS kanonikleştirilmiş payload üzerinde doğrulama,
  4. `config_hash` eşleşmesi (imza anındaki `thresholds.yaml` SHA-256 özeti ile runtime config birebir aynı olmalı; config değişirse eski yetki geçersiz olur),
  5. Zaman ve tekrar koruması: `issued_at <= now_utc <= expires_at` + tekil `UUIDv4` `nonce` (`used_nonces` UNIQUE indeksiyle atomik tüketim),
  6. Çalışma zamanı sağlık şartı: `KillSwitch == "NORMAL"` VE `CashLedger.shortfall == false` (`reconciliation_ok == true`).
  - *Fail-closed kuralı:* Saat senkron hatası (`NTP drift`), DB erişimsizliği, eksik imza, süresi dolmuş TTL veya `config_hash` uyuşmazlığında sonuç istisnasız `DENY (LIVE = false)` olur. `len(sig) >= 16` vb. tüm sahte kontroller kesinlikle yasaktır.

#### 4. Tek Nihai Ortak Karar (`AK-01`)
- **Mimari:** `Statik YAML Kilidi (GitOps) AND Runtime AuthorizationService` (ikisi birlikte).
- **PKI & Kriptografi:** `Ed25519` (RFC 8032) + `RFC 8785` (JCS kanonik serileştirme); HMAC komite onayında **yasak**. `3` atanmış anahtar sahibi (`Proje Sahibi`, `Baş Risk Sorumlusu`, `Sistem Mimarı/Denetçi`), eşik **`2/3` farklı rol/anahtar**. Anahtar rotasyonu **NIST SP 800-57 Part 1 Rev. 5** yaşam döngüsüne göre azami **`180 gün`** (`KEY_ROTATION_MAX_DAYS: 180`), şüphe/görev değişikliğinde anlık iptal (`CRL/revoked_key_ids`).
- **Scope & TTL Politikası:**
  - Canlı geçiş onayı: `APPROVAL_CONSUME_TTL_HOURS: 24`, `EXECUTION_SESSION_MAX_NYSE_SESSIONS: 5` (her yetki `scope: "LIVE_UNLOCK"`, `max_daily_notional_usd`, `gate_report_sha256`, `config_hash` taşır).
  - `OverrideAuthorization` (KS `LATCHED` sıfırlama): `OVERRIDE_TTL_HOURS: 4`, tek kullanımlık, reason code ve mutabakat raporu hash'i zorunlu.
  - `CashLedger.resolve_shortfall`: `SHORTFALL_RESOLVE_TTL_HOURS: 1`.
- **Değişecek REV-D Noktaları:** `76.11.0` (`L3769–3774` — "HMAC veya" ifadesi kaldırılıp yalnız Ed25519 + JCS yazılır; 6 koşul eklenir), `76.12`, `85.1` (`L5994–6002`), `EK-F` (`security_governance:` bloğu — `COMMITTEE_QUORUM` yazımıyla).
- **Statü:** `OWNER_APPROVAL_REQUIRED` (quorum üyeleri, HSM/vault saklama prosedürü ve TTL değerleri) + `RUNTIME_VALIDATION_REQUIRED` (sahte imza, replay nonce, süresi dolmuş TTL, `config_hash` değişimi ve KS otomatik iptal testleri). `LIVE_EXECUTION_ALLOWED: false` **korunur**.

---

### AK-02 — `PaperTradingGate` Kalite Formülü, `PCR/PPR` Ayrımı ve Sinyal Sayısı Politikası

#### 1. REV-D Bağlayıcı Mevcut Durumu ve Çelişkiler
- `EK-G.4c L8321`: `quality = max(0.0, min(1.0, 1.0 - (decision.exit_risk_score / 200.0)))`. Bu formülde `exit_risk_score >= 65` üreten her meşru `TRIM_25/50/75/EXIT` sinyali `quality <= 0.675 < 0.70` alır ve `PaperTradingGate` kapısından matematiksel olarak **asla geçemez**.
- `EK-G.4b L8248`: `if not (self.min_signals <= n <= self.max_signals) or n < self.target_signals:` ifadesi bellek içi (`set`/`list`) çalışır ve `n = 101` olduğunda kapıyı **kalıcı olarak kilitler** (`CLOUDE` tespiti).
- `76.11.0` / `78A.7` vs `EK-F`: Backtest kapısı YAML'da `BACKTEST_MIN_PCR` (`Profit Protection Ratio`) adını taşırken sinyal kalite bileşeni de `PCR` (`Profit Capture Ratio`) adıyla çakışmaktadır.

#### 2. 7 Ajan Pozisyonlarının Teknik Eleştirisi
- **Çoğunluk Doğrusu:** Yedi ajanın tamamı `1 - Exit_Risk_Score/200`'ü reddetmiş, **ex-post gerçekleşme tabanlı `[0, 1]` kalite skoru** ve **kalıcı SQLite/PostgreSQL depoda rolling son `100` sinyal penceresi** önermiştir.
- **Ajanlar Arası Kalite Farkı:**
  - `GOOGLE` somut bileşen formülü verememiş, `GEMINI` ağırlıkları `w_1..w_4` açık bırakmıştır.
  - `CLOUDE` kavramsal olarak çok doğru çerçeve çizse de başlangıç ağırlıklarını `null` bırakmıştır.
  - `ZAI` (`0.40 pcr + 0.25 wf + 0.20 rr + 0.15 di`) somut formül vermiş ancak `EXIT` sonrası olmayan `"realized_pnl_post_exit"` terimini ve `PCR >= 0.60 -> 1.0` erken doyumunu kullanmıştır.
  - `GROK` (`0.40 PCR + 0.25 RR + 0.20 WF + 0.15 PIT`) iyi bir ağırlık setidir ancak yürütme kayma sadakati (`EF`) ve çeşitlilik/rejim tabanları eksiktir.
  - `GHADGPT` (`0.30 PCR + 0.25 WFR + 0.20 PIT + 0.15 EXE + 0.10 RCO`) + block-bootstrap `%95 CI` ile çok güçlüdür.
  - **`QWEN` en üstün ve çelişkisiz tasarımı sunmuştur:** `Exit_Risk_Score`'u formülden tamamen izole ederek (`AK-03` ile döngüsel bağımlılığı kırar) `5` deterministik bileşeni (`0.30 SAT_PCR + 0.25 WF + 0.20 EF + 0.15 DI + 0.10 RA`) tanımlamış, `PENDING` olgunlaşma ayrımını (`5g/10g`), **tek taraflı `%95 LCB >= 0.65`**, **çeşitlilik (`>=20` pozisyon, `>=10` sembol)** ve **advers rejim (`>=15` sinyal)** kapılarını eklemiştir.

#### 3. Matematiksel / Mimari Doğrulama ve `SYNTHESIS_NEW_PROPOSAL`
- **`PCR` vs `PPR` Ayrımı (`CLOUDE` + `QWEN` sentezi):** `EK-F` backtest metriği **`BACKTEST_MIN_PPR`** (`Profit Protection Ratio`; geriye dönük uyumluluk için `BACKTEST_MIN_PCR` alias'ı deprecate notuyla izlenir) ve sinyal kalite bileşeni **`SAT_PCR`** (`Signal Realized Profit Capture Ratio`) olarak ayrıştırılır.
- **`n <= 100` Lock-out Hatasının Düzeltilmesi (`EK-G.4b L8248`):** `PAPER_MAX_SAT_SIGNALS = 100` artık sinyal reddi veya kapı kilidi değildir; **`EVAL_WINDOW_SIZE = 100`** (rolling son `100` **olgunlaşmış (`FINALIZED`)** benzersiz SAT sinyali) olarak tanımlanır. Tüm sinyaller kalıcı `paper_signals` tablosuna append-only yazılır.
- **`SYNTHESIS_NEW_PROPOSAL` (`AK-02-S1` — `Provisional` Dışlama ve Çarpık Oylama Engeli):** Henüz `T + 10` NYSE iş günü dolmamış sinyaller `status = "PENDING"` olarak kaydedilir ve `avg_quality` hesabına **kesinlikle girmez**. Aynı pozisyondan art arda üretilen kopya sinyallerin tek bir pozisyonun lehine pencereyi şişirmesini önlemek için `signal_id` benzersizliği yanında **en az `20` farklı `position_id` ve `10` farklı `symbol`** şartı ve `RISK_OFF / HIGH_VOLATILITY / CRISIS_STRESS` rejimlerinden **`>= 15` olgunlaşmış sinyal** (sağlanamazsa yazılı komite muafiyeti olmadan gate kapalı) şartı uygulanır.

#### 4. Tek Nihai Ortak Karar (`AK-02`)
- **Kalite Formülü (Her Olgunlaşmış Sinyal $i$ için, $\sum w = 1.00$):**
  $$Q_i = 0.30 \cdot \text{SAT\_PCR}_i + 0.25 \cdot \text{WF}_i + 0.20 \cdot \text{EF}_i + 0.15 \cdot \text{DI}_i + 0.10 \cdot \text{RA}_i \in [0, 1]$$
  - `SAT_PCR_i` ($T+10$ NYSE iş günü): $\text{clip}\big(0.5 + 0.5 \cdot (P_{\text{exec}} - P_{\text{close}, t+10}) / (2.0 \cdot \text{ATR}_{14, t}),\; 0,\; 1\big)$ (karşı-olgusal "satmayıp tutsaydım" referansına göre ATR-normalize gerçekleşen kâr yakalama üstünlüğü; `Exit_Risk_Score` girdi değildir).
  - `WF_i` ($T+5$ NYSE iş günü): Eğer `Close_{t+5} > P_exec + 1.0 * ATR_{14,t}` **VE** `Exit_Risk_{t+5} < 50` ise `0.0` (whipsaw — erken satış); aksi hâlde `1.0` (not: `HOLD`/`WATCH` gate havuzuna girmez, yalnız `TRIM_25/50/75/EXIT` aksiyon sinyalleri ölçülür).
  - `EF_i` (dolum/simülasyon anı): $\text{clip}\big(1 - \max(0, |\text{slippage}_{\text{gerçek}}| - c_{\text{bütçe}}) / c_{\text{bütçe}},\; 0,\; 1\big)$ (`c_bütçe` `Bölüm 79.2` maliyet modeli; paper modunda `PROVISIONAL` işaretlenir).
  - `DI_i` (sinyal anı): Zorunlu PIT alan tamlığı (`available_at <= decision_time`, `quality_status == "VALID"`, pencere içi Data Sanity ihlalsizliği -> `1.0`, ciddi PIT ihlalinde **hard-fail** -> kapı bloke).
  - `RA_i` (sinyal anı): `76.11.2` merdiven + `R_gain` tetik + stop monotonluğu + `single_trade_risk_pct_preserved == true` + `34` alanlı audit tam ise `1.0`, aksi hâlde `0.0`.
- **Örneklem, Pencere ve İstatistiksel Kapı (`ALL` şartlar `AND`):**
  1. Kalıcı `PaperSignalStore` (SQLite/PostgreSQL append-only); olgunlaşmış (`FINALIZED`) benzersiz sinyal sayısı `n >= 75` (`50 <= n < 75` iken yalnızca `PROVISIONAL_REPORT`, kapı kapalı; `n < 50` iken `INSUFFICIENT_SAT_CALIBRATION_DATA`).
  2. Değerlendirme penceresi: `ROLLING_LAST_100_FINALIZED` (101+ sinyal geldiğinde eskiler arşivde kalır, pencere kayar).
  3. İstatistiksel kalite: `mean(Q) >= 0.70` **VE** tek taraflı `%95` block-bootstrap / t alt güven sınırı `LCB95 >= 0.65` (ör. `n=75, sd≈0.15` için `SE≈0.0173`, alt sınır `≈ mean - 0.029`) **VE** bileşen tabanları (`mean(DI) >= 0.95`, `mean(RA) >= 0.98`, `mean(WF) >= 0.70`).
  4. Çeşitlilik & Rejim Kapsamı: `distinct(position_id) >= 20`, `distinct(symbol) >= 10`, advers rejim (`RISK_OFF + HIGH_VOLATILITY + CRISIS_STRESS`) `>= 15` olgunlaşmış sinyal (eksikse kapı kilitli).
- **Değişecek REV-D Noktaları:** `85.1` (`L5997–6000`), `78A.7` (`PCR/PPR`), `EK-F` (`paper_gate_quality:` bloğu + `BACKTEST_MIN_PPR`), `EK-G.4b` (`PaperTradingGate.can_unlock_live` rolling 100 düzeltmesi), `EK-G.4c` (`L8321` eski formül kaldırılır).
- **Statü:** Metodoloji `RECOMMENDED`; ağırlıklar/ufuklar (`0.30/0.25/0.20/0.15/0.10`, `0.70/0.65`, `10d/5d`) `OWNER_APPROVAL_REQUIRED` + kalıcı depo / rolling / bootstrap testleri `RUNTIME_VALIDATION_REQUIRED`.

---

### AK-03 — `crowding_score * 10.0` Katsayısı ve Geriye Dönük Uyumluluk (`V8-15`)

#### 1. REV-D Bağlayıcı Mevcut Durumu ve Çelişkiler
- `EK-G.3 L7615–7618`: `compute_volume_inst_score` içinde `if crowding_score is not None: score = min(100.0, score + clip(crowding_score, 0.0, 1.0) * 10.0)` kodu yer alır; hâlbuki `EK-F` bu `10.0` katsayısını tanımlamaz (`DEGISIKLIK_LISTESI` `RC-22` Z.AI'nin onaysız YAML eklemesini **RED** etmiştir).
- `EK-G.5` (`test_asymmetric_tpsl_disabled_preserves_v621_outputs`) stdlib-shim üzerinde koşulduğunda `20.31 != 19.52` hatası vermektedir (`SON_TUTARLILIK_DENETIMI` `L27`).

#### 2. 7 Ajan Pozisyonlarının Teknik Eleştirisi
- **`CLOUDE`, `QWEN`, `GOOGLE`, `GROK`, `GEMINI`, `GHADGPT` Tam Uzlaşı:** `crowding_score` Faz-1'de (`PHASE_1_CORE_ONLY = true`) ve asimetrik mod kapalıyken (`ENABLE_ASYMMETRIC_TPSL = false`) **kesinlikle `0.0` katkı** vermelidir. `10.0` katsayısı onaysız ve kalibrasyonsuzdur.
- **`ZAI` Hatası:** `ZAI` (`L540`, `L1410`), `RC-22`'de reddedilen `crowding_contribution_multiplier: 10.0` sabitini tekrar `EK-F`'e yazmış ve `L441`/`L505`'te test girdisindeki `crowding_score`'u `1.0` sanarak `0.79` sapmayı yanlış izah etmiştir.

#### 3. Matematiksel Doğrulama (Tam Kesin Hesap)
`EK-G.5 L8460–8490` test parametreleriyle (`PHASE_1_CORE_ONLY=False`, `ENABLE_S_VOLUME_INST=True`, `ENABLE_S_VALUATION=False`, `ENABLE_ASYMMETRIC_TPSL=False`, `S_trend=30`, `S_momentum=25`, `S_volume_inst_base=0`, `S_regime=20`, `crowding_score=0.30`):
1. Aktif ağırlıklar toplamı: $0.28 + 0.24 + 0.22 + 0.10 = 0.84$ (`S_valuation = None` ağırlığı $0.16$ dağıtılır).
2. `v6.2.1` Referans Çıktısı (`crowding` katkısız):
   $$\frac{0.28(30) + 0.24(25) + 0.22(0) + 0.10(20)}{0.84} = \frac{8.4 + 6.0 + 0 + 2.0}{0.84} = \frac{16.4}{0.84} = 19.523810 \approx 19.52$$
3. Hatalı `EK-G.3` (`0.30 * 10.0 = 3.0` katkılı):
   $$\Delta_{\text{crowding}} = \frac{0.22}{0.84} \times (0.30 \times 10.0) = 0.26190476 \times 3.0 = 0.785714 \approx +0.79$$
   $$\text{Exit\_Risk\_Score}_{\text{bozuk}} = \frac{16.4 + 0.22 \times 3.0}{0.84} = \frac{17.06}{0.84} = 20.309524 \approx 20.31$$
4. **Kök Neden:** `compute_volume_inst_score` çağrısı, `Bölüm 76.11.0` üçlü geriye dönük uyumluluk kilidini (`asym_active`) kontrol etmediği için `ENABLE_ASYMMETRIC_TPSL=false` iken bile `0.79` puan enjekte etmekte ve v6.2.1 geriye dönük uyumluluk sözleşmesini bozmaktadır.

#### 4. Tek Nihai Ortak Karar (`AK-03`)
- **Üçlü Koruma Kapısı:** `crowding_score` katkısı yalnızca aşağıdaki **üç koşulun tamamı** (`AND`) sağlandığında hesaplanır; aksi tüm durumlarda `crowding_contribution = 0.0`:
  1. `PHASE_1_CORE_ONLY == false`, **VE**
  2. `ENABLE_S_VOLUME_INST == true`, **VE**
  3. `asym_active == true` (`ENABLE_ASYMMETRIC_TPSL == true` VE `calibration_mode != "COLD_START"`).
- **Faz-1 ve v6.2.1 Uyumluluğu:** `ENABLE_ASYMMETRIC_TPSL = false` veya `PHASE_1_CORE_ONLY = true` iken v6.2.1 çıktısı **`19.52` birebir korunur** (testte değişiklik değil, `EK-G.3` davranışında düzeltme yapılır).
- **`10.0` Katsayısı Politikası:** `EK-F` altında `sat.volume_inst.CROWDING_CONTRIBUTION_MULTIPLIER: null` (`CANDIDATE / OWNER_CALIBRATION_PENDING`, geçerli aralık `[0.0, 10.0]`) olarak tanımlanır. `null` iken katkı `0.0` (fail-closed). `10.0` (veya kalibre edilmiş değer) ancak `Bölüm 81A` 4'lü walk-forward ablation (A/B/C/D grupları; özellikle B vs C/D karşılaştırması) üzerinde yanlış alarm artırmadığı kanıtlandıktan sonra Risk Komitesi onayıyla doldurulabilir. Ayrıca `S_volume_inst` katkısı tek başına `EXIT (>= 92)` üretemez (`0.22 * 10 = 2.2` max portföy etkisi sınırı korunur).
- **Değişecek REV-D Noktaları:** `76.11.0`, `78A.4`, `EK-F` (`CROWDING_CONTRIBUTION_MULTIPLIER: null`), `EK-G.3` (`SellEngine.evaluate` & `compute_volume_inst_score` içinde `asym_active` + `multiplier is not None` kapısı).
- **Statü:** Faz-1 `0.0` koruma kuralı **`RECOMMENDED`**; Faz-2 katsayı kalibrasyonu **`OWNER_APPROVAL_REQUIRED`** + **`RUNTIME_VALIDATION_REQUIRED`** (`81A` ablation). `ENABLE_ASYMMETRIC_TPSL: false` ve `ENABLE_S_VOLUME_INST: false` **korunur**.

---

### AK-04 — `TRIM_25` Cooldown Süresi (`1` vs `5` İş Günü) ve Öncelik Sırası Düzeltmesi

#### 1. REV-D Bağlayıcı Mevcut Durumu ve Çelişkiler
- REV-D ana şartnamesi (`76.11.4`, `77A` JSON `2026-12-03`, `80A.2`, `80A.3`, `85.1`, `EK-F`) `TRIM_25` cooldown'unu **`1` iş günü** olarak tekilleştirmiştir (`5` iş günü ürün onayı `AK-04`'e bırakılmıştır).
- Ancak çapraz denetimde **`EK-G.3` içinde 3 gizli operasyonel hata** tespit edilmiştir (`CLOUDE` + `QWEN` yakalamaları):
  1. `L7977` `in_cooldown = now < pos.cooldown_until`: Aynı saatte çalışan günlük EOD/close job'ında (`apply_execution` `now + 1 iş günü` eklerse) saat farkı/kayma olursa `24h` kilit kaçabilir veya tersine bir sonraki seansta engel üretebilir (seans bazlı olmaması).
  2. `L8017` `elif in_cooldown and exit_risk < 92.0: return HOLD`: `TRIM_25` sonrası `1` gün içinde risk `TRIM_50 (75)` veya `TRIM_75 (85)` seviyesine sıçrarsa (`75 <= exit_risk < 92`), cooldown **kademe yükseltmeyi (`escalation`) bloke etmektedir!**
  3. **`L8021–8034` Öncelik Tersliği (`CRITICAL`):** `DIST_DAYS_HIGH` (`TRIM_50`, `L8021`) ve `CLIMAX_TOP_DETECTED` / `z_price > 2.5` (`TRIM_25`, `L8023`) kontrolleri **`elif exit_risk >= 92.0` (`EXIT`, `L8027`) satırından ÖNCE** yazılmıştır! Bir hissede hem `exit_risk = 95` hem `z_price = 2.6` varsa sistem `EXIT` yerine **`TRIM_25` üretmektedir!**

#### 2. 7 Ajan Pozisyonlarının Teknik Eleştirisi
- **Tam Konsensüs (`1` NYSE İş Günü):** Yedi ajanın tamamı `TRIM_25` için **`1` NYSE iş günü** (`5` gün değil) konusunda uzlaşmıştır. Gerekçe: `TRIM_25` hafif realizasyondur; `5` gün kilitlemek yüksek volatiliteli yükseliş/dönüşlerde kademeli çıkışı fazla felç eder (`TRIM_50/75` ise daha ağır satış olduğu için `5` günde kalır).
- **`CLOUDE` ve `QWEN` Değer Katkısı:** Sadece "1 gün mü 5 gün mü" demekle kalmayıp yukarıdaki 3 gerçek bug'ı ve kümülatif trim erime riskini yakalayıp çözmüşlerdir (`GOOGLE`, `GEMINI`, `GROK`, `ZAI` bu öncelik tersliğini ve kümülatif sınırı atlamıştır).

#### 3. Matematiksel / Mimari Doğrulama ve `SYNTHESIS_NEW_PROPOSAL`
- **`SYNTHESIS_NEW_PROPOSAL` (`AK-04-S1` — Seans Bazlı Cooldown + Yükseltme Muafiyeti):**
  - `TRIM_25` cooldown süresi **`1 NYSE işlem seansı`** (bir sonraki `NYSE` tam/erken işlem günü piyasa kapanışına veya ertesi işlem günü seans açılışına hizalı `next_nyse_session` + `nyse.com` tatil takvimi) olarak tanımlanır; günlük saat sapmalarından etkilenmez.
  - Cooldown yalnızca **aynı veya daha düşük kademe trim tekrarını** (`SAME_OR_LOWER_TRIM_REPEAT_BLOCKED`, örn. `TRIM_25 -> TRIM_25`) bloke eder.
  - **Kademe Yükseltme Muafiyeti (`Escalation Bypass`):** Cooldown aktifken dahi `Exit_Risk_Score >= T_upper + 3` marjıyla (ör. `TRIM_50` için `>= 78`, `TRIM_75` için `>= 88`) daha ağır kademeye geçiş **bloke edilmez** (`Hard Stop`, `Kill Switch LATCHED`, `Temel Tez Çöküşü`, `Earnings Gap >= %10`, `Intraday Collar >= 2`, `Z_price > 3.0`, `Exit_Risk >= 92` kesicileri zaten mutlak muaf kalır).
- **`SYNTHESIS_NEW_PROPOSAL` (`AK-04-S2` — 5 Günde Kümülatif Trim Sınırı):** `1` günlük kısa cooldown yüzünden peş peşe 5 gün `TRIM_25` yapılıp pozisyonun gizlice `%68`–`%76` erimesini (`1 - 0.75^4 = %68.4`) önlemek için kayan **`5 NYSE iş günü`** içinde en fazla **`2` trim olayı VE kümülatif satış `<= %50` (başlangıç/pencere başı adet üzerinden)** sınırı (`MAX_TRIM_EVENTS_5D = 2`, `MAX_CUM_TRIM_PCT_5D = 0.50`) konur. Sınır aşılırsa yeni hafif `TRIM_25` engellenir; yalnızca `EXIT (>= 92)` veya sert kesiciler çalışır.
- **`SYNTHESIS_NEW_PROPOSAL` (`AK-04-S3` — `EK-G.3` Öncelik Hiyerarşisi Onarımı):**
  `Kill Switch LATCHED` > `Hard Stop` > `Temel Tez Çöküşü` > `Earnings Gap >= %10` > `Intraday Collar >= 2` > `DIST_DAYS_CRITICAL` > **`Exit_Risk >= 92 / R_gain >= exit` (`EXIT`)** > `Exit_Risk >= 85 / R_gain >= trim_75` (`TRIM_75`) > `Earnings Gap >= %5 / DIST_DAYS_HIGH / Exit_Risk >= 75` (`TRIM_50`) > `CLIMAX / z_price > 2.5 / Exit_Risk >= trim_score` (`TRIM_25`) > `WATCH` > `HOLD`.

#### 4. Tek Nihai Ortak Karar (`AK-04`)
- `TRIM_25` cooldown = **`1` NYSE işlem seansı** (`EK-F`: `TRIM_25: 1`, `TRIM_50: 5`, `TRIM_75: 5`, `EXIT: 10`), NYSE tatil/erken kapanış takvimine bağlı.
- `SAME_OR_LOWER_TRIM_REPEAT_BLOCKED` + `+3` marjlı kademe yükseltme muafiyeti + `5 NYSE iş gününde max 2 olay / <= %50` kümülatif trim kalkanı.
- `EK-G.3` karar ağacındaki öncelik tersliği giderilir (`EXIT` her zaman tüm `TRIM` dallarından önce değerlendirilir).
- **Değişecek REV-D Noktaları:** `76.11.4`, `80A.2`, `80A.3`, `EK-F` (`cooldown_days` + `MAX_TRIM_EVENTS_5D: 2` + `MAX_CUM_TRIM_PCT_5D: 0.50`), `EK-G.2` (`add_business_days` NYSE seans takvimi), `EK-G.3` (`L8017–8039` sıralama ve escalation kontrolü).
- **Statü:** Öncelik sırası düzeltmesi ve kalkanlar **`RECOMMENDED`** + **`RUNTIME_VALIDATION_REQUIRED`**; `1` vs `5` iş günü nihai ürün seçimi **`OWNER_APPROVAL_REQUIRED`**.

---

### AK-05 — Tek Şema, `±3` Histerezis, `PYRAMID_CANDIDATE`, Sabitler ve `Effective_RR_Net`

#### 1. REV-D Bağlayıcı Mevcut Durumu ve Çelişkiler
1. **Şema Dağınıklığı (`V8-23`):** `80A.1` domain şemasında `33` alan varken `EK-G.2` `PositionState` / SQLite tablosu `24` kolon tutar (`cost_basis_usd`, `unrealized_pnl_usd`, `r_max_current`, `r_t_current`, `sat_weight_set_id` vb. eksik). `77A` JSON örneği `29` alan, `EK-G.3` `SatDecision` `23` alan içerir. `EK-F` `audit_trail_sat` `34` alan zorunlu kılarken `EK-G.4c` yalnızca `5` alan loglar.
2. **Histerezis Yokluğu (`V8-20`):** `76.11.2` `±3` puan histerezis bandı tanımlar; ancak `PositionState` içinde `last_exit_risk_score` ve `active_score_band` yoktur, `EK-G.3`'te uygulanmamıştır.
3. **`PYRAMID_CANDIDATE` (`V8-29`):** `77 Adım 13`'te tanımsız olduğu hâlde `EK-G.4c L8285` açık pozisyona `PYRAMID_CANDIDATE` döndürür.
4. **Hard-Coded Sabitler & Sahte Fallback'ler (`V8-29`):** `EK-G.3`/`G.4c`'de `target_price = close * 1.15` (`L7996`, `L8330`), `median_spread_20d = 0.015` (`L8006`), `adv_20 = 50_000_000` (`L8007`), `close_t * 0.999` (`L7924`), `confidence_score = 100 - exit_risk * 0.5` (`L8074`).
5. **`Effective_RR_Net` Çağrı Semantiği (`79.2 L4821`):** Açık pozisyonda `EK-G.3 L7997` tarafından `pos.entry_price` ve `new_stop` ile çağrılmasının semantik sınırı açık bırakılmıştır.

#### 2. 7 Ajan Pozisyonlarının Teknik Eleştirisi
- **Şema Sayısı Çelişkisi:** `GOOGLE`, `GEMINI`, `ZAI` körü körüne `80A.1 (33+2) = 35` alanlı tek modelden giderken **`GHADGPT` (`33+histerezis` / `29` / `34`) ve `CLOUDE` (`35 kalıcı + 4 türetilmiş` + ayrı karar/audit sözleşmesi)** haklı olarak üç katmanın görevini ayırmıştır: kalıcı durum (`PositionState`) içine türetilmiş/anlık değerleri şişirmek yerine anlık karar nesnesi (`SatDecision`) ve değişmez log (`SatAuditEvent`) ayrı arayüzler olarak aynı `schemas/` paketinde yaşamalıdır.
- **`ZAI` Histerezis Hatası (RED):** Bölüm II'de kanıtlandığı üzere `ZAI L822` `band_upper_bound + 3` yazıp `65 + 3 = 68` hesaplamış ve histerezisi tamamen ters yöne çevirmiştir. Doğrusu aşağı yönlü **Schmitt Trigger (`T_low - 3`)** olmalıdır (`CLOUDE`, `QWEN`, `GHADGPT`, `GROK`, `GOOGLE`).
- **`ZAI` ve `GEMINI` `PYRAMID_CANDIDATE -> BUY_CANDIDATE` Hatası (RED):** `ZAI L841` ve `GEMINI L291` açık pozisyonda `ENABLE_PYRAMIDING=false` iken `BUY_CANDIDATE` üretmektedir; bu `77 Adım 13` ile çelişir. Doğrusu **`HOLD`**dur (`CLOUDE`, `QWEN`, `GHADGPT`, `GROK`, `GOOGLE`).
- **`ZAI` Magic Number Hatası (RED):** `0.015` ve `50_000_000` eksik veri fallback'lerini `min_adv_ratio` ve `min_market_cap_usd` diye uydurma parametre isimleriyle `EK-F`'e yazmaya kalkmıştır. Gerçekte eksik likidite/hedef verisi iyimser varsayımla doldurulamaz (`Bölüm 74 İlke 9` / `76.7.1`); fail-safe davranmalıdır (`CLOUDE`, `QWEN`, `GHADGPT`).

#### 3. Matematiksel / Mimari Doğrulama ve `SYNTHESIS_NEW_PROPOSAL`
- **A) Kanonik 3 Katmanlı `schemas/` Sözleşmesi (`SYNTHESIS_NEW_PROPOSAL` `AK-05-S1`):**
  1. `PositionState` (`36` kalıcı alan): `80A.1` mevcut `33` alan + **`last_exit_risk_score` (`REAL`)** + **`active_score_band` (`TEXT`)** + **`last_trim_trigger_score` (`REAL`, `NULL`)**. Anlık hesaplanan `r_t_current`, `unrealized_pnl_usd` gibi değerler DB kolon tekrarı yerine API çıktı nesnesinde veya salt-okunur view'da üretilir (`9` eksik `80A.1` alanı da `EK-G.2` v1'de kalıcı/türetilmiş olarak eksiksiz eşlenir).
  2. `SatDecision` (`31` alan): `77A` JSON `29` alan + **`last_exit_risk_score`** + **`active_score_band`** (`EK-G.3` 23 alanlı prototip bu 31 alanlı API kontratına tamamlanır).
  3. `SatAuditEvent` (`34` zorunlu alan): `EK-F` `audit_trail_sat.REQUIRED_FIELDS` (`L6818–6852`) birebir uygulanır ve `prev_event_hash` + `event_hash` ile append-only hash-zinciri kurulur.
- **B) `±3` Puan Schmitt Histerezisi (Doğru Matematik ve Örnek Dizi):**
  - Bant alt sınırları (`T_low`): `HOLD`: `<50`, `WATCH`: `50`, `TRIM_25`: `65`, `TRIM_50`: `75`, `TRIM_75`: `85`, `EXIT`: `92`.
  - **Yukarı geçiş (risk artışı):** Hemen geçilir (histerezis yoktur; riskten kaçış geciktirilmez).
  - **Aşağı geçiş (risk düşüşü):** Aktif bant `B` ise, ancak **`score < T_low(B) - 3.0`** olduğunda (ve `SYNTHESIS_NEW_PROPOSAL` `AK-05-S2`: **opsiyonel `HYSTERESIS_DEESCALATE_CONFIRM_CYCLES: 1` veya `2` ardışık bar** — `1` varsayılan, `2` Owner opsiyonu) bir alt banda inilir!
  - *Sayısal Doğrulama Dizisi (`TRIM_25`, `T_low = 65`, çıkış eşiği `65 - 3 = 62`):*
    - Bar 1: `ERS = 70` → Bant = `TRIM_25` (yukarı/ilk giriş).
    - Bar 2: `ERS = 64` → `64 >= 62` → **`TRIM_25` korunur** (bandın içinde tutulur, whipsaw yok; dikkat: cooldown nedeniyle tekrar satış yapılmaz!).
    - Bar 3: `ERS = 62.5` → `62.5 >= 62` → **`TRIM_25` korunur**.
    - Bar 4: `ERS = 61.5` → `61.5 < 62` → **`WATCH` bandına düşer** (eğer `2` ardışık bar seçilirse Bar 5'te de `< 62` kalınca düşer).
    - *Not:* `Hard Stop`, `KS LATCHED`, `Temel Tez Çöküşü`, `Earnings Gap` ve `Intraday Collar >= 2` kesicileri histerezisten tamamen bağımsızdır.
- **C) `PYRAMID_CANDIDATE` Çözümü:** `EK-F`'e **`ENABLE_PYRAMIDING: false`** (Faz-2/3 statik kilit) eklenir. `PortfolioCoordinator.resolve_action` (`EK-G.4c L8283–8286`): açık pozisyon varken (`sat_decision.action == "HOLD"` ve `al_action == "BUY_CANDIDATE"`) `ENABLE_PYRAMIDING == false` iken kesinlikle **`HOLD`** döner (`PYRAMID_CANDIDATE` ve `BUY_CANDIDATE` **yasaktır**).
- **D) Hard-Coded Sabitler ve Sahte Fallback Temizliği:**
  - `1.15` (`target_price` fallback), `0.015` (`median_spread_20d` fallback) ve `50_000_000` (`adv_20` fallback) **tamamen kaldırılır**.
  - Gerçek değer eksikse uydurma sayı konmaz: (i) `target_price is None` ise Front-Run TP devre dışı bırakılır (`FR_SKIPPED_TARGET_MISSING`), (ii) `adv_20 is None` veya `median_spread_20d is None` ise iyimser `TRIM_25` değil muhafazakâr/fail-safe davranış uygulanır (`LIQUIDITY_DATA_MISSING` → `liquidity_confidence_level = "UNKNOWN"`, Front-Run TP yalnızca gerçek düşük likidite kuralıyla `TRIM_50` veya pasif kalır).
  - `0.999` (`L7924` stop struct tavanı) → `EK-F`: `STOP_STRUCT_CLOSE_CAP_MULT: 0.999`.
  - `100.0 - exit_risk * 0.5` (`L8074` sahte confidence) → Kalibre güven değildir; **`78A.7` gereği `OOS < 200` iken `confidence_score = null` ve `calibration_status = "INSUFFICIENT_SAT_CALIBRATION_DATA"`** döner; eski doğrusal değer istenirse yalnızca geçici `heuristic_score_dispersion_proxy` olarak işaretlenir.
- **E) `Effective_RR_Net` Ayrımı:**
  - `Entry_RR_Net = (Target_blended - Entry - c_round_trip) / ((Entry - Stop_active) + c_round_trip)` → **Yalnız yeni AL girişi kapısı (`effective_rr_min = 1.5`) ve telemetri**.
  - `Forward_RR_Net = (Target_blended - Close_t - c_exit) / ((Close_t - Stop_active) + c_exit)` → **Açık pozisyon değerlendirmesi ve Rotasyon `U_i`**.
  - **Mutlak Güvenlik Kuralı:** `effective_rr_min = 1.5` eşiği **asla** açık pozisyondaki risk azaltıcı `TRIM` / `EXIT` / `Hard Stop` kararlarını bloke etmez!

#### 4. Tek Nihai Ortak Karar (`AK-05`)
- 3 katmanlı tek `schemas/` sözleşmesi (`PositionState: 36`, `SatDecision: 31`, `SatAuditEvent: 34`), doğru Schmitt `T_low - 3` histerezis (`active_score_band` + `last_exit_risk_score`), `ENABLE_PYRAMIDING: false` → `HOLD`, sahte likidite/hedef fallback'lerinin (`1.15`/`0.015`/`50M`) silinmesi, `confidence_score` `OOS < 200` `null` kuralı ve `Entry_RR_Net` vs `Forward_RR_Net` ayrımı tek karar olarak kabul edilir.
- **Değişecek REV-D Noktaları:** `77 Adım 13`, `77A`, `78A.7`, `79.2`, `80A.1`, `80A.6`, `EK-F` (`ENABLE_PYRAMIDING`, `HYSTERESIS_BAND_POINTS: 3.0`, `STOP_STRUCT_CLOSE_CAP_MULT: 0.999`), `EK-G.2`, `EK-G.3`, `EK-G.4c`.
- **Statü:** `RECOMMENDED` + `OWNER_APPROVAL_REQUIRED` (2 çevrim de-escalation opsiyonu) + `RUNTIME_VALIDATION_REQUIRED`.

---

### AK-06 — Hisse Evreni (`41/42/45/46`), SEC Verileri ve 4 Hisseli Portföy Mutabakatı

#### 1. REV-D Bağlayıcı Mevcut Durumu ve Çelişkiler
- `Bölüm 76.7` (`L3689–3709`) `UNIVERSE_SIZE = 40` (genişleme `60`) ve `MIN_ADV_USD = $20M` tanımlar; `76.7.1` (`L3710–3713`) `NASDAQ + S&P 500`, `MIN_PRICE_USD >= $5.0`, `MIN_HISTORY_DAYS >= 252` ana evreni ile NWR katmanını ayırır; `UNVERIFIED` veri yasaktır.
- Açık bırakılanlar: `A1` evren sayım farkları (`41/42/45/46`), `$5` altı penny/mikro-cap (`NATL`, `TE` iddiaları), `GOOGL`/`DDOG`/`SKHY` SEC doğrulaması ve 4 hisseli kullanıcı portföyünün (`GOOGL`, `DDOG`, `SKHY`, `META`) gerçek ekstre/60G korelasyon mutabakatı.

#### 2. 7 Ajan Pozisyonlarının Teknik Eleştirisi & Birincil Dış Doğrulamamız
- **Politika Konsensüsü:** Yedi ajanın tamamı (1) `$5.00` alt sınırının **istisnasız korunmasını** (`$3` istisnası yok), (2) 41/42/45/46 farkının tekil/deterministic 3 katmanlı evren ayrımıyla (`Core Approved` / `NWR Watchlist` / `Portfolio Tracking`) kapanmasını, (3) birincil veri olmadan hiçbir finansal rakamın veya portföy korelasyonunun doğrulanmış sayılmamasını savunmuştur.
- **Bu Oturumda Yapılan Birincil Dış Arama Doğrulamaları (`search_web`, `2026-12-07`):**
  - `GOOGL` (Alphabet Inc.): SEC EDGAR **CIK `0001652044`** doğrulandı.
  - `DDOG` (Datadog, Inc.): SEC EDGAR **CIK `0001561550`** doğrulandı.
  - `META` (Meta Platforms, Inc.): SEC EDGAR **CIK `0001326801`** doğrulandı.
  - **`SKHY` (SK hynix Inc.) — Kritik Dış Doğrulama:** `GHADGPT` ve `CLOUDE`'un işaret ettiği 2026 kaydı SEC/Nasdaq birincil kaynaklarıyla doğrulanmıştır: SK hynix Inc. (**CIK `0002120882`**), Form F-1/A (`File No. 333-296987`, SEC etkinlik tarihi **`2026-07-09`**, halka arz `177.900.000 ADS @ $149.00`, geçici when-issued sembol `SKHYV`, kalıcı sembol `SKHY`, Nasdaq Global Select Market, saklama bankası Citibank N.A., **1 ADS = 1/10 (`0.1`) adi hisse KRX: 000660**; Foreign Private Issuer olarak **Form 20-F ve Form 6-K** tabidir, 10-K/10-Q değildir!).
- **Dürüstlük Sınırı (`UNVERIFIED` Kalanlar):** Yukarıdaki şirket/CIK/ADS kimlik yapısı dış aramayla teyit edilmiş olsa da, bu oturumda canlı `data.sec.gov/api/xbrl/companyfacts` finansalları, son çeyrek EPS/nakit/borç rakamları, gerçek `2026-12-07` kapanış/ADV20 verileri, `NATL`/`TE` ticker kayıtları, `41/42/45/46` listelerinin ham dosyaları (`A1` JSON) ve kullanıcının **4 hisseli (`GOOGL`, `DDOG`, `SKHY`, `META`) gerçek broker ekstresi + 60G korelasyon matrisi** mevcut **değildir**. Bu nedenle hiçbir rakam uydurulmaz; tamamı `EXTERNAL_DATA_REQUIRED` / `UNVERIFIED` statüsündedir.

#### 3. Tek Nihai Ortak Karar (`AK-06`)
- **Evren Katmanlandırması (3 Ayrık Katman, Birbirine Karıştırılmaz):**
  1. `Layer 1 — CORE_UNIVERSE_APPROVED`: `NASDAQ + S&P 500`, `MIN_PRICE_USD >= $5.00` (**istisnasız**), `MIN_ADV_USD >= $20M`, `MIN_HISTORY_DAYS >= 252`, `quality_status == "VALID"`. Çekirdek hedef `40` (genişleme `60`); `41/42/45/46` eski listeler tek `universe_snapshot_id` + `filter_version` ile yeniden sayılarak yalnızca katman farkları raporlanır (örn. ham aday vs NWR vs açık portföy eklemesi).
  2. `Layer 2 — NWR_WATCHLIST`: İkincil araştırma katmanı; ana AL havuzuna ancak Layer-1 kapılarının tamamını geçerse girebilir.
  3. `Layer 3 — MANUAL_PORTFOLIO_HOLDINGS`: Kullanıcının elindeki mevcut pozisyonlar (`MANUAL_PORTFOLIO` kapsamında yalnız SAT/risk izlemesine açıktır; Layer-1 şartını sağlamıyorsa yeni AL'a kapatılır).
- **SEC EDGAR & Yabancı İhraççı (ADS/EPS) Doğrulama Prosedürü:**
  - Resmî uçlar: `https://data.sec.gov/submissions/CIK{10}.json` ve `companyfacts/CIK{10}.json` (zorunlu `User-Agent` başlığı ve `<= 10 req/s`).
  - **US İhraççılar (`GOOGL`, `DDOG`, `META`):** `10-K / 10-Q / 8-K`, `available_at = acceptanceDateTime`, `asof_date = periodEnd`.
  - **Foreign Private Issuer / ADS (`SKHY` `CIK 0002120882`):** `F-1 / 20-F / 6-K` takibi, zorunlu **ADS oranı (`1 ADS = 0.1 common share`)** ve **kur dönüşümü (`KRW -> USD`)** çift doğrulaması (ADS başı EPS ile ana hisse başı EPS asla karıştırılmaz!).
  - Doğrulanamayan her finansal/ihraççı verisi **`UNVERIFIED`** kalır ve karar motorundan elenir (`WAIT`).
- **4 Hisseli Portföy Mutabakat Kuralı (`GOOGL`, `DDOG`, `SKHY`, `META`):** Gerçek broker ekstresi (lot adedi, maliyet, temettü/komisyon) ve PIT 60G günlük getiri serisi yüklenene kadar portföy ağırlığı, korelasyonu, sektör yoğunlaşması ve `RECONCILIATION_REQUIRED` kilidi **açık (`UNVERIFIED`)** tutulur; yarı iletken/yapay zekâ/büyük teknoloji eş-hareket riski mutabakat sonrası `CORR_PENALTY_THRESHOLD (0.75)` kapısından geçirilecektir.
- **Statü:** Evren ve SEC prosedür kuralları **`RECOMMENDED`**; gerçek sembol sayımları, güncel SEC XBRL rakamları ve 4 hisseli portföy mutabakatı **`EXTERNAL_DATA_REQUIRED` (`UNVERIFIED`)**.

---

### AK-07 — `Data Sanity Guard` Günlük Fiyat Sıçrama Eşiği ve Kurumsal Aksiyon / `LATCHED` Etkileşimi

#### 1. REV-D Bağlayıcı Mevcut Durumu ve Çelişkiler
- `80A.4` (`L5411–5417`) ve `EK-G.3` (`L7732–7774`): `quality_status != "VALID"`, `available_at > now`, eksik/NaN/Inf/negatif fiyat kontrolleri vardır; ancak **günlük fiyat sıçrama / anomali filtresi** için sayısal `%` veya `Nσ` eşiği tanımlı değildir (`V8-14`).
- **Kritik Sıralama Çelişkisi (`CLOUDE` Tespiti — `EK-G.3 L7744` vs `L7781`):** Mevcut kodda `Data Sanity Guard` (step 0) **`Kill Switch LATCHED` kontrolünden (step 1) ÖNCE** çalışır ve `HOLD` döndürür! Tek bir hissenin eksik/bozuk barı, portföy geneli MTM zararına bağlı acil `LATCHED` tasfiyesini bastırmamalıdır (tersine, tek hissenin kendi `Hard Stop` kesicisi bozuk barla tetiklenmemelidir!). Ayrıca `80A.4` karantinanın sonsuza dek sürmesi hâlinde (`> 2` gün) ne yapılacağını tanımlamaz.

#### 2. 7 Ajan Pozisyonlarının Teknik Eleştirisi
- **Çoğunluk Doğrusu (`|r_1d| >= 0.35` VEYA `|z| >= 6.0σ`):** `CLOUDE`, `GROK`, `QWEN`, `GOOGLE`, `ZAI` haklı olarak **`OR` (VEYA)** kapısında birleşmiştir. (`GEMINI`'deki `+` hibrit belirsizliği tehlikelidir; `AND` olsaydı günlük std'si `%1.5` olan sakin bir hissede `%20` (`13.3σ`) split hatası `%35`'i geçemediği için kaçardı!).
- **`QWEN` Katkısı (Robust `MAD_60` + `2` Gün Eskalasyon):** Standart sapma yerine son `60` temiz işlem gününün **`1.4826 * MAD` (`robust_sigma_60d`)** ölçeğini kullanmak geçmişteki tek bir sıçramanın volatilite kestirimini şişirip sonraki hataları körleştirmesini önler. Ayrıca `2` iş günü eskalasyonu sonsuz karantinayı önler.

#### 3. Matematiksel / Mimari Doğrulama ve `SYNTHESIS_NEW_PROPOSAL`
- **7 Zorunlu Senaryonun Doğrulanması:**
  1. **Gerçek Split / Temettü (`Corporate Action`):** Ön kontrol `corporate_actions` takviminde `ex_date == bar_date` ve oran `close_t / close_{t-1} ≈ 1 / split_ratio` ise: eğer veri **düzeltilmişse (`adjusted`)** normal devam; **düzeltilmemişse (`UNADJUSTED_SPLIT_GLITCH`)** `HOLD + SAT_DATA_WARNING + DATA_SANITY_GUARD_ACTIVATED` (`Hard Stop` baskılanır).
  2. **Gerçek Bilanço Şoku (`Earnings Gap`):** Takvimde onaylı bilanço (`available_at <= now`) varsa Data Sanity anomalisi olarak baskılanmaz; doğrudan **`Bölüm 76.8` Earnings Gap Protokolü** çalışır (Core değilse `<= -%5 → TRIM_50`, `<= -%10 → EXIT`).
  3. **Bozuk Veri (`Bad Tick / Corrupt OHLCV`):** Takvimde CA/Earnings yoksa ve `|r_1d| >= 0.35 OR |z_mad60| >= 6.0` ise bar **karantinaya alınır (`HOLD + SAT_DATA_WARNING`)**; ikinci bağımsız fiyat sağlayıcısı ile çapraz doğrulanır (`±%2` içinde teyit edilirse `CONFIRMED_REAL` ile normal akışa döner; çelişirse `CONFLICT` karantinası sürer).
  4. **Düşük Volatiliteli Sakin Hisse (`σ = %1.0`, `- %12` hata):** `|z| = 12σ >= 6σ` ile yakalanır (`OR` kapısı hayat kurtarır).
  5. **Yüksek Volatiliteli Biyoteknoloji (`σ = %8.0`, `+%38` glitch):** `|r_1d| = 0.38 >= 0.35` ile yakalanır (mutlak tavan korur).
  6. **Eski/Gelecek Veri (`STALE > 24h`, `available_at > now`, `NaN/<=0`):** Doğrudan Step-0 reddi → `HOLD + SAT_DATA_WARNING`.
  7. **`Kill Switch LATCHED` + Tek Hissede Bozuk Bar (`SYNTHESIS_NEW_PROPOSAL` `AK-07-S1`):**
     - **Ayrık Sorumluluk Kuralı:** `Kill Switch LATCHED` portföy düzeyindeki ekstre/MTM serisinden beslenir, tek hissenin şüpheli OHLCV barından bağımsızdır. `LATCHED` aktifse portföy çıkış emir niyeti bastırılamaz; ancak bozuk/karantinalı sembol için yürütme fiyatı kör `MKT` yerine **ikincil fiyat doğrulaması veya `RECONCILIATION_REQUIRED` insan onayı** bayrağıyla `PENDING_EXIT / MANUAL_EXEC_REVIEW` olarak işaretlenir — böylece ne `LATCHED` yutulur ne de `0.01$`'lık bozuk fiyatla satış üretilir!
     - **`SYNTHESIS_NEW_PROPOSAL` (`AK-07-S2` — Max Karantina Süresi):** Kesintisiz `2 NYSE iş günü` (`MAX_SANITY_QUARANTINE_DAYS: 2`) boyunca ikinci kaynaktan doğrulanamayan/çözülemeyen veri kesintisinde pozisyon durumu `RECONCILIATION_REQUIRED` eskalasyon alarmına yükseltilir; operatör müdahalesi olmadan Hard Stop sonsuza dek kör bırakılmaz.

#### 4. Tek Nihai Ortak Karar (`AK-07`)
- **4 Aşamalı Data Sanity Guard:**
  1. Yapısal & PIT Geçerliliği: `quality_status == "VALID"`, `available_at <= now`, `now - available_at <= 24h`, pozitif/sonlu OHLCV & `high >= max(open, close) >= min(open, close) >= low`, sıfır eksik bar.
  2. Kurumsal Aksiyon & Bilanço Ön Kontrolü (`corporate_actions` + `earnings_calendar`): Split/temettü uyumsuzluğu → `HOLD + DATA_SANITY_GUARD_ACTIVATED`; gerçek bilanço → `Bölüm 76.8`.
  3. İstatistiksel Sıçrama Karantinası (`EK-F`): **`abs(r_1d) >= 0.35 OR abs(r_1d) >= 6.0 * robust_sigma_60d`** (`robust_sigma_60d = max(1.4826 * MAD_60, 0.005)` — taban `%0.5` ile sıfıra/aşırı küçük MAD'e bölme koruması). Tetiklendiğinde tek hisse için `HOLD + SAT_DATA_WARNING` (`Hard Stop` dahil otomatik satış bastırılır) ve ikincil kaynak teyidi başlatılır.
  4. Çift Kaynak Teyidi & Eskalasyon: İkinci sağlayıcı `<= %2` farkla teyit ederse `CONFIRMED_REAL`; `> 2 NYSE iş günü` çözülmezse `RECONCILIATION_REQUIRED`. `Kill Switch LATCHED` portföy düzeyinde korunur (bozuk fiyatla kör MKT değil, teyitli/manuel incelemeli çıkış).
- **Değişecek REV-D Noktaları:** `80A.4`, `EK-F` (`data_sanity_guard`: `DAILY_JUMP_PCT_THRESHOLD: 0.35`, `DAILY_JUMP_SIGMA_THRESHOLD: 6.0`, `ROBUST_SIGMA_LOOKBACK_DAYS: 60`, `ROBUST_SIGMA_FLOOR: 0.005`, `SECONDARY_SOURCE_CONFIRM_TOL_PCT: 0.02`, `MAX_QUARANTINE_BIZ_DAYS: 2`), `EK-G.3` (`L7744–7787` sıra ve `check_data_sanity()` eklenmesi).
- **Statü:** Mimari **`RECOMMENDED`**; `%35` / `6σ` yanlış pozitif oranının tarihsel veri + CA takvimiyle ölçümü **`RUNTIME_VALIDATION_REQUIRED`** + **`OWNER_APPROVAL_REQUIRED`**.

---

## BÖLÜM V — REV-D ŞARTNAMESİNDE TESPİT EDİLEN EK EKSİKLER VE YENİ SENTEZ ÖNERİLERİ (`SYNTHESIS_NEW_PROPOSAL`)

Yedi raporun çapraz denetiminde `ACIK_KONULAR.md` içinde açıkça numaralanmamış ancak doğrudan uygulamada hata yaratacak **7 yeni bulgu (`SYNTHESIS_NEW_PROPOSAL`)** saptanmış ve çözüme bağlanmıştır:

1. **`SYNTHESIS_NEW_PROPOSAL` (`AK-04-S3`) — `EK-G.3 L8021–8034` Öncelik Tersliği:** `DIST_DAYS_HIGH` (`TRIM_50`) ve `CLIMAX_TOP` / `z_price > 2.5` (`TRIM_25`), `exit_risk >= 92.0` (`EXIT`) öncesine yazılmıştır. Mutlak öncelik `EXIT > TRIM_75 > TRIM_50 > TRIM_25 > WATCH > HOLD` olarak düzeltilmelidir.
2. **`SYNTHESIS_NEW_PROPOSAL` (`AK-07-S1/S2`) — `Data Sanity Guard` > `Kill Switch LATCHED` Bastırması & Sonsuz Karantina:** `EK-G.3 L7744` step 0 tek-hisse bozuk verisi, step 1 (`L7781`) portföy `LATCHED` kararını tamamen yutmaktadır; ayrıca `> 2` iş günü eskalasyonu yoktur. Ayrık katman + 2 gün `RECONCILIATION_REQUIRED` zorunludur.
3. **`SYNTHESIS_NEW_PROPOSAL` (`AK-02-S1`) — `EK-G.4b L8248` `101.` Sinyal Kilitlenmesi & `PCR/PPR` İsim Çakışması:** `min <= n <= max` `100` sonrası kapıyı kilitler; `rolling last 100 finalized` yapılmalıdır. Ayrıca `BACKTEST_MIN_PPR` vs `SAT_PCR` ayrıştırılmalı, `PENDING` sinyaller + `>=20` pozisyon/`>=10` sembol/`>=15` advers rejim şartı getirilmelidir.
4. **`SYNTHESIS_NEW_PROPOSAL` (`AK-04-S1/S2`) — Seans Bazlı Cooldown + Yükseltme Muafiyeti + 5g Kümülatif Trim Limiti:** `TRIM_25` cooldown'u yalnızca `SAME_OR_LOWER_TRIM_REPEAT_BLOCKED` engellemeli, `+3` marjlı yükseltmeye izin vermeli ve `5` NYSE gününde max `2` olay / `<= %50` sınırı koymalıdır.
5. **`SYNTHESIS_NEW_PROPOSAL` (`AK-01-S1`) — İki Aşamalı TTL & `Kill Switch` Otomatik Yetki İptali:** `Approval_TTL (24s)` vs `Execution_Session_TTL (5 NYSE seansı)` ayrımı + `Kill Switch != NORMAL` anında aktif canlı oturumun otomatik `REVOKED` olması.
6. **`SYNTHESIS_NEW_PROPOSAL` (`AK-05-S1`) — Semantik 3 Katmanlı `schemas/` + Gerçek Kalibre Edilmemiş `confidence_score` Temizliği:** `PositionState (36)` / `SatDecision (31)` / `SatAuditEvent (34)` tek veri sözleşmesinde ayrılmalı; `OOS < 200` iken `confidence_score = null` (`INSUFFICIENT_SAT_CALIBRATION_DATA`) döndürülüp `100 - ERS*0.5` çıkarılmalıdır.
7. **`SYNTHESIS_NEW_PROPOSAL` (`AK-06` / `GOOGLE` Düzeltmesi) — `GOOGLE` `COMMITTEE_QUUM` Typo & `EK-G` Tarihsel Not:** Google'ın AK-01..07 taslağındaki `COMMITTEE_QUUM` yazımı `COMMITTEE_QUORUM` olarak temizlenir; `EK-G.3`'teki `0.015`, `50M`, `1.15` fallback'leri fail-safe kaldırılır.

---

## BÖLÜM VI — GÜVENLİK KİLİTLERİ VE DEĞİŞMEZLİK DENETİMİ

| Kilit / Bayrak | REV-D Değeri | Ortak Karar Sonrası | Durum & Koşul |
|---|---|---|---|
| `LIVE_EXECUTION_ALLOWED` | `false` | **`false`** | Statik GitOps + `AuthorizationService` (6 kapılı `AND`) olmadan açılamaz |
| `AUTO_EXECUTE_DEFAULT` | `false` | **`false`** | Değişmez güvenlik kilidi korundu |
| `PHASE_1_CORE_ONLY` | `true` | **`true`** | Faz-1 çekirdek katman korundu |
| `ENABLE_ASYMMETRIC_TPSL` | `false` | **`false`** | `81A` ablation + `CALIBRATED` onayı olmadan açılamaz |
| `ENABLE_CAPITAL_ROTATION` | `false` | **`false`** | Faz-2/3 onayı olmadan açılamaz |
| `ENABLE_S_VOLUME_INST` | `false` | **`false`** | Faz-2 backtest onayı olmadan açılamaz |
| `ENABLE_S_VALUATION` | `false` | **`false`** | Faz-2 backtest onayı olmadan açılamaz |
| `ENABLE_PYRAMIDING` *(Yeni — `AK-05`)* | (tanımsız) | **`false`** | Açık pozisyona `BUY_CANDIDATE` / `PYRAMID_CANDIDATE` engellendi (`HOLD`) |
| `UNVERIFIED` / Eksik Veri Davranışı | Yasak | **`HOLD` / `WAIT` / `RET`** | Sahte fallback'ler (`1.15`/`0.015`/`50M`) ve kör mutabakat yasaklandı |

---

## BÖLÜM VII — REV-D → REV-E / PATCH GÜNCELLEME HARİTASI (UYGULANABİLİR DEĞİŞİKLİK LİSTESİ)

> *Not:* Bu harita yalnızca onay sonrası REV-D şartname metnini `REV-E` (veya REV-D Patch-1) sürümüne güncellemek için normatif yol haritasıdır. Bu aşamada `.py` kodu yazılmamış, GitHub deposu değiştirilmemiş ve `KISIM I–V` (`Bölüm 1..73`) ile `EK-A..D` tarihsel denetim izine dokunulmamıştır.

| Hedef REV-D Bölümü / Eki | İlgili AK | Yapılacak Tasarım Güncellemesi (Normatif Spesifikasyon) |
|---|---|---|
| `Bölüm 76.7` & `76.7.1` | `AK-06` | 3 katmanlı evren ayrımı (`Core Approved`, `NWR Watchlist`, `Manual Holdings`), `$5` istisnasız koruma, `universe_snapshot_id`, SEC `F-1/20-F/6-K` + ADS oranı çift doğrulama ve 4 hisseli portföy mutabakat prosedürü. |
| `Bölüm 76.11.0` & `76.12` | `AK-01`, `AK-03` | "HMAC veya Ed25519" ifadesinden komite onayı için `HMAC` kaldırılıp `Ed25519 + RFC 8785 JCS` zorunlu kılınır; `6` `AND` kapısı, `24s` `Approval_TTL` / `5` seans `Session_TTL` ve `KS` otomatik iptali eklenir; `crowding` üçlü kapısı yazılır. |
| `Bölüm 76.11.2`, `77 Adım 13` | `AK-05` | Gerçek Schmitt aşağı-yön histerezis (`T_low - 3`) tanımı ve açık pozisyonda `ENABLE_PYRAMIDING=false -> HOLD` kuralı kesinleştirilir. |
| `Bölüm 76.11.4`, `80A.2`, `80A.3` | `AK-04` | `TRIM_25 = 1 NYSE seansı` + `SAME_OR_LOWER_TRIM_REPEAT_BLOCKED` + `+3` kademe yükseltme muafiyeti + 5 günde max `2` olay / `<= %50` kümülatif trim sınırı. |
| `Bölüm 78A.4`, `78A.7` | `AK-02`, `AK-03`, `AK-05` | `BACKTEST_MIN_PPR` vs `SAT_PCR` ayrımı; `OOS < 200 -> confidence_score = null`; `crowding` Faz-1 = `0`. |
| `Bölüm 79.2` | `AK-05` | `Entry_RR_Net` (yalnız AL girişi kapısı) vs `Forward_RR_Net` (pozisyon/rotasyon) ayrımı. |
| `Bölüm 80A.1`, `80A.6`, `77A` | `AK-05` | `schemas/` v1 kontratı (`PositionState: 36`, `SatDecision: 31`, `SatAuditEvent: 34`), `last_exit_risk_score`, `active_score_band`, `last_trim_trigger_score`. |
| `Bölüm 80A.4` | `AK-07` | 4 aşamalı Data Sanity Guard (`CA/76.8` ön kontrol, `\|r_1d\|>=0.35 OR 6*MAD_60`, çift kaynak teyit, `2` iş günü `RECONCILIATION_REQUIRED` eskalasyonu, `KS LATCHED` ayrımı). |
| `Bölüm 85.1` | `AK-01`, `AK-02` | `PaperTradingGate` ex-post 5 bileşenli `Q_i`, rolling `100` olgunlaşmış sinyal penceresi, `n>=75`, `LCB95>=0.65`, çeşitlilik & advers rejim tabanları + hybrid `AND` yetki. |
| `EK-F` (`thresholds.yaml`) | `AK-01..07` | Yeni YAML blokları: `security_governance` (`COMMITTEE_QUORUM: "2/3"`, `Ed25519`), `paper_gate_quality`, `CROWDING_CONTRIBUTION_MULTIPLIER: null`, `MAX_TRIM_EVENTS_5D: 2`, `MAX_CUM_TRIM_PCT_5D: 0.50`, `ENABLE_PYRAMIDING: false`, `HYSTERESIS_BAND_POINTS: 3.0`, `STOP_STRUCT_CLOSE_CAP_MULT: 0.999`, `data_sanity_guard` eşikleri, `BACKTEST_MIN_PPR`. |
| `EK-G.2`, `EK-G.3`, `EK-G.4b/c` | `AK-02..07` | Prototip kod spesifikasyon notları: `EK-G.3` öncelik düzeltmesi (`EXIT` üstte), `LATCHED` vs tek-hisse Data Sanity ayrımı, `1.15`/`0.015`/`50M` sahte fallback'lerin kaldırılması, `100 - ERS*0.5` çıkarılması, `asym_active` crowding kapısı, `n<=100` lock-out kaldırma. |
| `EK-E.2.5.3` & `EK-H` | Tümü | `REV-E` / Patch değişiklik kaydı (tarihsel `EK-H.1..H.3` korunarak yeni `EK-H.4` eklenir). |

---

## BÖLÜM VIII — DIŞ KAYNAKLAR VE DOĞRULAMA STATÜLERİ

### 8.1. Bu Çalışmada Doğrulanmış Birincil Dış Kaynaklar (Erişim Tarihi: `2026-12-07`)

| Kaynak / Standart | Resmî URL | Doğrulanan Bilgi | Kullanıldığı Yer |
|---|---|---|---|
| **RFC 8032** (`EdDSA` / `Ed25519`) | https://www.rfc-editor.org/info/rfc8032 | Deterministik bükülmüş Edwards eğrisi dijital imza, 32-bayt anahtar / 64-bayt imza, inkâr edilemezlik (`non-repudiation`) | `AK-01` |
| **RFC 8785** (`JCS`) | https://www.rfc-editor.org/rfc/rfc8785 | JSON Canonicalization Scheme — imzalanacak JSON payload için deterministik bayt temsili | `AK-01` |
| **RFC 2104** (`HMAC`) & **RFC 5869** (`HKDF`) | https://www.rfc-editor.org/info/rfc2104 · https://www.rfc-editor.org/info/rfc5869 | Paylaşımlı gizli anahtarlı mesaj doğrulama ve anahtar türetme (komite imzasında inkâr edilemezlik sağlamadığı teyit edildi) | `AK-01` |
| **NIST SP 800-57 Part 1 Rev. 5** | https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final | Anahtar yaşam döngüsü (`Active`, `Deactivated`, `Compromised`) ve kriptografik anahtar rotasyon politikası | `AK-01` |
| **SEC EDGAR Developer API** | https://www.sec.gov/edgar/sec-api-documentation | `data.sec.gov/submissions/CIK{10}.json`, `api/xbrl/companyfacts/CIK{10}.json`, zorunlu `User-Agent` başlığı ve `10 req/s` adil kullanım sınırı | `AK-06` |
| **SEC EDGAR Şirket CIK Kayıtları** | https://www.sec.gov/edgar/searchedgar/companysearch | `GOOGL` (`0001652044`), `DDOG` (`0001561550`), `META` (`0001326801`) resmî CIK eşleşmeleri | `AK-06` |
| **SK hynix Inc. SEC F-1/A & Nasdaq ADS** | SEC File No. `333-296987` (`CIK 0002120882`) · https://www.sec.gov | `SKHY` Nasdaq GS ADS (etkinlik `2026-07-09`, 177.9M ADS @ $149, `SKHYV` when-issued, Citibank N.A. saklama, `1 ADS = 0.1` adi hisse KRX:000660, Form `20-F`/`6-K` FPI) | `AK-06` |
| **NYSE Hours & Calendars** | https://www.nyse.com/markets/hours-calendars | Normal seans `09:30–16:00 ET`, tatil öncesi erken kapanış `13:00 ET` ve resmî borsa tatilleri | `AK-01`, `AK-02`, `AK-04`, `AK-07` |

*(Metodolojik arka plan referansları: Bailey & López de Prado, "The Deflated Sharpe Ratio", 2014; Bailey et al., "The Probability of Backtest Overfitting", 2015–2017.)*

### 8.2. Henüz `EXTERNAL_DATA_REQUIRED` / `UNVERIFIED` Kalan Kalemler
Aşağıdaki öğeler bu oturumda birincil canlı akış, broker ekstresi veya tarihî OHLCV deposu bulunmadığından **kesinlikle doğrulanmamış** kabul edilir:
1. `GOOGL`, `DDOG`, `SKHY`, `META` için anlık/son çeyrek SEC XBRL bilanço/EPS/borç rakamları ve `2026-12-07` kapanış + `20D ADV` değerleri.
2. Kullanıcının 4 hisseli gerçek portföyündeki lot adedi, ortalama maliyet, nakit bakiye, komisyon ve 60 günlük getiri korelasyon matrisi (`AK-06`).
3. `NATL`, `TE` ticker kayıtları ve `41/42/45/46` listelerinin ham `A1` kaynak dosyası farkları (`AK-06` / `AK-10`).
4. `%35 / 6σ_MAD60` anomalisi, `±3` histerezis whipsaw oranı ve `crowding_score * 10.0` katsayısının tarihsel PIT OHLCV verisi üzerindeki ampirik kalibrasyon sonuçları (`AK-02`, `AK-03`, `AK-05`, `AK-07`).

---

## BÖLÜM IX — AK-08, AK-09 VE AK-10 İLE SINIR ÇİZGİSİ (KAPSAM DIŞI UYGULAMA KAPILARI)

Bu rapor tasarım kararlarını sentezler; aşağıdaki **3 uygulama kapısı** kesinlikle kapsam dışıdır ve bu kararlar onaylanıp kod inşa edilmeden aşılamaz:
- **`AK-08` (Gerçek Python Kod Deposu & `v7` Yamaları):** Depoda hâlen `0 .py` dosyası vardır (`EK-G` yalnız spesifikasyon prototipidir). `13` gerçek modülün, `schemas/` veri katmanının, `AuthorizationService` (Ed25519/JCS/nonce), `CashLedger.resolve_shortfall`, `FillProcessor`, atomik DB transaction ve hash-zincirli `audit_trail.py` uygulamasının inşası **`AK-08`** kapsamındadır.
- **`AK-09` (CI `pytest`, PostgreSQL `SKIP LOCKED` & `81A` Walk-Forward Ablation):** Gerçek `pytest`/`numpy` CI koşusu, `test_min_edge_safety_margin_asymmetric` yazımı, `PostgreSQL` `OutboxWorker` eşzamanlılık testi ve `81A` 4'lü walk-forward ablation (`MaxDD <= %20`, `PF >= 1.25`, `PPR >= 0.60`, `PBO < 0.50`, `DSR >= 0`, `TP Fill Rate >= %85`) **`AK-09`** kapsamındadır.
- **`AK-10` (Harici `A0–A7` Belgeleri & `A1/A4/v7` Senkronizasyonu):** Harici `A0–A7` belgelerinin ve kullanıcı portföy/prompt yan dosyalarının güncellenmesi **`AK-10`** kapsamındadır.

---

## BÖLÜM X — KAPANIŞ HÜKMÜ VE ÜÇLÜ AYIRIM YANITI

Son karar sorusu kapsamında `AK-01–AK-07` konusundaki tüm kalemler üç kesin sınıfa ayrılmıştır:

### 1. Tasarım Düzeyinde Kesinleşen (Çözülmüş) Kararlar
- **7+1 Güvenlik Kilidi Koruması:** `LIVE_EXECUTION_ALLOWED=false`, `AUTO_EXECUTE_DEFAULT=false`, `PHASE_1_CORE_ONLY=true`, `ENABLE_ASYMMETRIC_TPSL=false`, `ENABLE_CAPITAL_ROTATION=false`, `ENABLE_S_VOLUME_INST=false`, `ENABLE_S_VALUATION=false` ve yeni `ENABLE_PYRAMIDING=false` tartışmasız kesinleşmiştir.
- **Mimari & Matematiksel Kurallar:** `AK-01` hibrit `Statik AND Runtime` + `Ed25519` + `RFC 8785 JCS` (HMAC yasağı); `AK-02` `1 - ERS/200`'ün iptali, ex-post kaliteye geçiş, `rolling 100` pencere ve `PPR` vs `SAT_PCR` ayrımı; `AK-03` Faz-1 / `asym=false` iken crowding katkısının `0.0` olması (`19.52` korunumu); `AK-04` `EK-G.3` `EXIT > TRIM_75 > TRIM_50 > TRIM_25` öncelik hatasının düzeltilmesi ve kademe yükseltme muafiyeti; `AK-05` 3 katmanlı `schemas/`, doğru Schmitt `T_low - 3` histerezis yönü, açık pozisyonda `PYRAMID` yerine `HOLD`, sahte `1.15`/`0.015`/`50M` fallback'lerinin ve `100 - ERS*0.5` yanılsamasının kaldırılması, `Entry_RR_Net` vs `Forward_RR_Net` ayrımı; `AK-06` `$5.00` istisnasız ana evren tabanı ve 3 katmanlı evren ayrımı; `AK-07` `%35 OR 6*MAD_60` karantina modeli, CA/`76.8` ön filtresi ve `LATCHED` > tek-hisse glitch sıra düzeltmesi.

### 2. Proje Sahibi / Risk Komitesi Onayı Bekleyen Kararlar (`OWNER_APPROVAL_REQUIRED`)
- **AK-01:** `3` imzacı rolünün ve anahtar sahiplerinin atanması, `HSM/Vault` saklama seçimi ve nihai TTL sürelerinin (`Approval: 24s`, `Session: 5 NYSE seansı`, `Override: 4s`, `Shortfall: 1s`, `Rotasyon: 180g`) imzalanması.
- **AK-02:** `Q_i` ağırlıklarının (`0.30/0.25/0.20/0.15/0.10`), `10d/5d` ufuklarının, `avg >= 0.70` & `LCB95 >= 0.65` ve `20 pozisyon / 10 sembol / 15 advers sinyal` tabanlarının Risk Komitesi tarafından onayı.
- **AK-03:** `CROWDING_CONTRIBUTION_MULTIPLIER` için `null` sonrası Faz-2 kalibrasyon bütçesi/sınırının onayı (yalnız `81A` ablation sonrası açılmak üzere).
- **AK-04:** `TRIM_25` cooldown süresinin `1` NYSE seansı olarak nihai ürün onayı ve 5 günde max `2` olay / `<= %50` kümülatif trim tavanının kabulü.
- **AK-05:** Histerezis alt-banda inişte `1` vs `2` ardışık bar (`HYSTERESIS_DEESCALATE_CONFIRM_CYCLES`) seçimi ve `0.999` (`STOP_STRUCT_CLOSE_CAP_MULT`) tavanı onayı.
- **AK-07:** `%35 / 6σ` eşikleri ve `2` iş günü max karantina sonrası `RECONCILIATION_REQUIRED` operasyonel prosedürünün onayı.

### 3. Gerçek Çalışma Zamanı / Dış Veri Olmadan Kapanamayacak Konular (`RUNTIME_VALIDATION_REQUIRED` / `EXTERNAL_DATA_REQUIRED`)
- **Canlı Dış Veri (`EXTERNAL_DATA_REQUIRED` — `AK-06`):** `GOOGL`, `DDOG`, `SKHY`, `META` için canlı SEC EDGAR XBRL finansalları + ADS/KRW kur çevrim kontrolü, kullanıcının 4 hisseli gerçek broker ekstresi (maliyet/adet/komisyon), `60` günlük gerçek getiri korelasyon matrisi, `NATL`/`TE` ticker kayıtları ve `41/42/45/46` listelerinin `A1` ham JSON mutabakatı.
- **Çalışma Zamanı & İstatistiksel Kalibrasyon (`RUNTIME_VALIDATION_REQUIRED` — `AK-01..05`, `AK-07`, `AK-08/09`):** `arfez/` Python modülleri inşa edilip gerçek `pytest`, PostgreSQL ve PIT OHLCV verisi üzerinde çalıştırılmadan; Ed25519/replay/TTL ret testleri, `PaperSignalStore` + `LCB95` rolling pencere davranışı, `81A` walk-forward ablation (ve `crowding` katsayısı deneyi), `±3` histerezis whipsaw ölçümü ile `%35 / 6*MAD_60` yanlış pozitif oranı **kapanamaz ve `PASS` olarak raporlanamaz**.

---

*Son Hüküm: Bu ortak tasarım raporu `REV-D` şartnamesinin `REV-E` / Patch güncellemesi için hazırdır; tüm güvenlik kilitleri kapalıdır ve sistem `SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED / CANLI İŞLEME HAZIR DEĞİL` statüsünü korumaktadır.*
