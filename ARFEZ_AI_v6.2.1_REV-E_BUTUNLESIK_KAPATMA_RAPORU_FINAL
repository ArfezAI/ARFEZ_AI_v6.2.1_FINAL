# ARFEZ AI v6.2.1 — REV-E ÖNCESİ BÜTÜNLEŞİK KAPATMA VE TEKNİK TASLAK RAPORU (KONSOLİDE NİHAİ `.md`)

**Tarih:** 2026-12-07  
**Kanonik Referans Kaynaklar:** `AK-01–AK-07 Nihai Ortak Karar & 7-Ajan Çapraz Denetim Raporu.md`, `GOOGLEAI_ARFEZ_AI_MASTER_SPEC_v6.2.1_REV-D.md`, `GOOGLEAI_ARFEZ_AI_REV-D_ACIK_KONULAR.md`, `GOOGLEAI_ARFEZ_AI_REV-D_SON_TUTARLILIK_DENETIMI.md`, `GOOGLEAI_ARFEZ_AI_REV-D_DENETIM_RAPORU.md`, `GOOGLEAI_ARFEZ_AI_REV-D_DEGISIKLIK_LISTESI.md`  
**Konsolidasyon Kapsamı:** Bu belge, `REV-E` öncesi `5` açık konudaki `v2`–`v5` teknik denetim kapatmalarının **hiçbirini kaybetmeden** tüm matematiksel doğrulamaları, sayısal örnekleri, öncelik/senaryo matrislerini, hazır şartname metinlerini, tam `EK-F` YAML bloklarını, `OWNER_APPROVAL_REQUIRED` maddelerini, kümülatif doğrulama testlerini ve `AK-01–AK-07` temel ortak karar bağlamını tek bir çelişkisiz `.md` dosyasında birleştirir.  
**Belge Statüsü:** `REV-E BÜTÜNLEŞİK TEKNİK TASLAK` *(Onaylanmış nihai şartname değildir; `OWNER_APPROVAL_REQUIRED` maddeleri ile kapsam dışı `AK-03`, `AK-06`, `AK-08`, `AK-09`, `AK-10` açık kalmaya devam eder. Hiçbir kod veya GitHub dosyası değiştirilmemiştir.)*

**Tam Güvenlik ve Faz Kilitleri (`EK-F` — Eksiksiz ve Değişmez Korunur):**
- `LIVE_EXECUTION_ALLOWED: false`
- `AUTO_EXECUTE_DEFAULT: false`
- `PHASE_1_CORE_ONLY: true`
- `ENABLE_PYRAMIDING: false`
- `ENABLE_ASYMMETRIC_TPSL: false`
- `ENABLE_CAPITAL_ROTATION: false`
- `ENABLE_S_VOLUME_INST: false`
- `ENABLE_S_VALUATION: false`
- **Ayrıca Etkin Çekirdek Bayrakları:** `ENABLE_PORTFOLIO_STATE_STORE: true`, `ENABLE_CHANDELIER_EXIT: true`, `ENABLE_PROFIT_FLOOR: true`, `ENABLE_TRIM_COOLDOWN: true`.

*(Kural: Bir alt YAML kesitinde bir bayrağın tekrar edilmemesi hiçbir zaman o kilidin açılabileceği anlamına gelmez; yukarıdaki 8 güvenlik/faz kilidinin tamamı kapalı tutulur.)*

**Karar Kaynağı ve Statü Etiketleme Disiplini:**
- **`[MEVCUT ORTAK KARAR]`**: `AK-01–AK-07` 7-Ajan Çapraz Denetim Raporu'nda uzlaşılmış, yeniden tartışmaya açılmayan bağlayıcı tasarım kararı.
- **`[YENİ TEKNİK ÖNERİ — REV-E KAPATMA]`**: `REV-E` hazırlığı ve ardışık teknik denetimler (`v2`–`v5`) sırasında tespit edilen boşluk/çelişkileri kapatmak üzere geliştirilen kesin teknik kural veya düzeltme.
- **`[PROJE SAHİBİ ONAYI GEREKLİ]`** (`OWNER_APPROVAL_REQUIRED`): Proje Sahibi / Risk Komitesi imzalı onayı olmadan kesinleşmiş sayılmayan, çalışma zamanında `null` ise **`LOCKED (OWNER_APPROVAL_PENDING)`** kalan madde.

---

## BÖLÜM 1 — YÖNETİCİ ÖZETİ VE TEKLEŞTİRİLMİŞ NİHAİ KAPATMA TABLOSU

### 1.1. Beş Açık Konu İçin Kümülatif Kapatma Özeti (`v2` → `v5` Tüm Düzeltmeler Dâhil)

| # | Konu (AK) | Kapatılan Tüm Çelişki ve Boşluklar (`v2`–`v5`) | Nihai Bütünleşik Çözüm | Karar Kaynağı | Onay / Kilit Statüsü |
|---|---|---|---|---|---|
| **1** | **AK-07** Data Sanity Guard (`MAD_60`, Birim, CA Bazı & İki Alan) | • `\|z\| >= 6.0 * MAD_60` boyut hatası<br>• Merkezleme (`median(R_60)`) eksikliği & birim netliği<br>• `R_60` vs `r_1d` CA baz uyumu (`total_return_adjusted` karmaşası)<br>• Ham vs split-düzeltilmiş seri ayrımı & yanlış split alarmı riski<br>• `LATCHED` vs tek-hisse glitch sıra tersliği | • Tek kanonik getiri bazı **`SPLIT_ADJUSTED_CLOSE`** (temettü karışmaz).<br>• İki ayrı veri alanı: **`close_unadjusted`** (ham) ve **`close_split_adjusted`** (yalnız split uyarlanmış, zorunlu).<br>• Split kontrolü `close_split_adjusted[t]/close_split_adjusted[t-1]` oranının `1/S_t` hatasını (`±%5`) yakalar; vendor zaten düzeltmişse yanlış alarm üretmez.<br>• **Merkezlenmiş kanonik formül:** `z_mad60 = (r_1d - median(R_60)) / max(1.4826 * MAD_60, 0.005)`; kesin eşik `abs(z_mad60) >= 6.0` $\iff$ `abs(r_1d - median(R_60)) >= 6.0 * robust_sigma_60d`.<br>• Tüm oranlar ondalık (`0.35`, `0.005`), `20` tamsayı gün.<br>• `LATCHED` niyeti tek-hisse karantinasıyla yutulmaz; `2` NYSE günü çözülemezse `RECONCILIATION_REQUIRED`. | `[MEVCUT ORTAK KARAR]` + `[YENİ TEKNİK ÖNERİ — REV-E KAPATMA]` | Eşikler `[PROJE SAHİBİ ONAYI GEREKLİ]`; `LIVE_EXECUTION_ALLOWED: false` |
| **2** | **AK-04** Satış Yüzdeleri, Limitler, Kısmi Dolumlar & Öncelik | • `TRIM_25/50/75` baz belirsizliği (`initial` vs `q_curr`)<br>• `5g / %50` limitinin `TRIM_50/75` ile çelişmesi & `Z_price > 3.0` erimesi<br>• `trim_level == 0` vs ikincil `TRIM_25` çelişkisi<br>• `Kill Switch LATCHED` vs `AK-01` `REVOKED` çelişkisi<br>• `sum_trim25_qty_5d`, `Q_window_start` & `R_gain` bypass sayıları<br>• Kısmi dolumların (`30+20+50`) 3 olay sayılması riski | • Tüm trim oranları **`q_curr = pos.current_quantity`** üzerindendir (`Clearing Rule` `<1 -> EXIT`, `0 -> HOLD`).<br>• İki ayrı durum: **`pos.trim_level ∈ {0,1,2,3}`** (monoton ömür boyu kademe) ve **`trim_25_event_count_5d` + `sum_trim25_qty_5d`** (`[W_start, d]` 5g `TRIM_25`-özel izleme).<br>• `5g / max 2 / <= %50` limiti **yalnız `TRIM_25`'i** sınırlar (`Z_price > 3.0` bile 5g tavanını aşamaz).<br>• `TRIM_50` (`trim_level < 2`, `ERS>=78` / `R_gain>=regime.trim_50`) ve `TRIM_75` (`trim_level < 3`, `ERS>=88` / `R_gain>=regime.trim_75`) **`5g/%50` limitten muaftır** (acil riskte `%50+` satışa bilinçli izin verilir).<br>• **`fill_ledger` bazlı sayım:** `COUNT(DISTINCT order_intent_id)` (`net_filled_qty > 0`), `30+20+50` = **1 olay / 100 adet**, `UNIQUE(fill_id)` idempotency, iptal/bust recompute; unrealized `INTENT` miktar/sayaç değiştirmez.<br>• **`EXIT_INTENT` vs `EXIT_EXECUTION`:** `EXIT_INTENT` asla engellenmez; `LATCHED` / `LIVE=false` iken `BLOCKED_EXECUTION_MANUAL_REQUIRED`. | `[MEVCUT ORTAK KARAR]` + `[YENİ TEKNİK ÖNERİ — REV-E KAPATMA]` | `1` seans, `5g/2/%50` `TRIM_25` limiti ve `%50+` risk izni `[PROJE SAHİBİ ONAYI GEREKLİ]` |
| **3** | **AK-02** Kalite Ölçümü, $T_0$ `ATR`, `COHORT_CLOSED_100` & `null` Kapılar | • `EF` eksikken `0.80` vs `1.00` reweight yanlılığı<br>• `c_budget_eff` bp birim karmaşası<br>• `ATR <= 0` void vs taban çelişkisi<br>• Split vs nakit temettü karışması<br>• `T+5/T+10` ufuk & gelecek ATR (look-ahead bias) riski<br>• `voided_ratio` payda/pencere & `0/8` erken geçme riski<br>• `null` eşiklerle erken geçiş & iki farklı `EF` hata oranı formülü | • **İki ayrık metrik ve iki `AND` kapısı:** **`SIGNAL_QUALITY_GATE`** (`Q_signal = 0.375*SAT_PCR + 0.3125*WF + 0.1875*DI + 0.125*RA`, homojen) ve **`EXECUTION_FIDELITY_GATE`** (`EF_i`, yalnız gerçek/`SHADOW`/L1-L2 fill; saf `PAPER` modda `EF_i=null -> EXECUTION_FIDELITY_UNVERIFIED`).<br>• **Sıfır Look-Ahead:** Yalnız $T_0$ anında bilinen **`ATR_{14, T_0}`** kullanılır; `[T_0, T+k]` split varsa yalnız hisse birimi ölçeklenir (`ATR_{14,T_0}/S`), gelecek ATR asla alınmaz.<br>• `ATR_{14,T_0} <= 0/None -> VOIDED_DATA_ERROR`; yalnızca `ATR > 0` ise `0.002 * P_exec_unit` tabanı.<br>• Split böler; nakit temettü `P_hold_value,T+k` tutma değerine eklenir.<br>• `c_budget_eff` tek `USD/pay` formülü (`SLIPPAGE_BP = 0.0005`).<br>• İki ayrık pencere: `SIGNAL_QUALITY_WINDOW` (son `100` `FINALIZED`) ve **`COHORT_CLOSED_100`** (`FINALIZED+VOIDED_DATA_ERROR`, `PAPER_MIN_CLOSED_FOR_VOID_CHECK` altında `INSUFFICIENT_CLOSED_SAMPLE`).<br>• **Onaysız `null` kuralı:** `null == OWNER_APPROVAL_PENDING -> LOCKED` (önerilen sayıları fallback kullanmak ve `n < null` yasak).<br>• Tekilleştirilmiş **`ef_data_error_ratio = n_ef_data_error / (n_ef_valid + n_ef_data_error)`**. | `[MEVCUT ORTAK KARAR]` + `[YENİ TEKNİK ÖNERİ — REV-E KAPATMA]` | Tüm ağırlık/ufuk ve `null` eşikler `[PROJE SAHİBİ ONAYI GEREKLİ]`; gerçek başarı **kanıtlanmamıştır** |
| **4** | **AK-05** Şema, Histerezis Çevrimi, NYSE Takvimi & `null` Kilidi | • `1` EOD barın "ardışık doğrulama" sayılması yanılgısı<br>• `1` vs `2` EOD risk/whipsaw kıyaslaması<br>• Sabit `16:00 ET` vs erken kapanış/tatil<br>• YAML `1` yazımıyla onaysız önerinin onaylanmış görünmesi & `null` çalışma davranışı | • Dürüst kıyaslama: `1` EOD bar yalnız **genlik histerezisidir (`T_low - 3.0`)**, zamansal doğrulama sağlamaz; `2` EOD bar ardışık doğrulama sağlar ama `WATCH 0.80*M` sıkı stopunu `1` gün uzatır.<br>• Üçlü statü: **Teknik Öneri:** `1` bar; **Onaylı Karar:** Yok (`null`); **Çalışma Davranışı:** `null == OWNER_APPROVAL_PENDING ->` cast/fallback yasak, yeni `1/2` sayaç kapalı, mevcut `REV-D` davranışı korunur (`REV_D_LEGACY_PENDING_OWNER_DECISION`); `validate_config` yalnız `{None, 1, 2}` kabul eder.<br>• Onay sonrası **`nyse_calendar.is_official_close`** (`16:00 ET` + `13:00 ET` erken kapanış, tatiller hariç, günde 1 kez).<br>• Tüm `AK-05` temel kararları (`3` katmanlı `schemas/` `36/31/34`, `ENABLE_PYRAMIDING: false -> HOLD`, sahte fallback temizliği, `Entry vs Forward RR`) tam korunur. | `[MEVCUT ORTAK KARAR]` + `[YENİ TEKNİK ÖNERİ — REV-E KAPATMA]` | **`[PROJE SAHİBİ ONAYI GEREKLİ]`** (`1` vs `2` EOD bar); `ENABLE_PYRAMIDING: false` korunur |
| **5** | **AK-01** Yetki Sahipliği, HSM, `1/3` İptal, Güven Kökü & Rol Devri | • `Approval_TTL = 24s` vurgusu<br>• HSM/KMS Ed25519 desteği doğrulaması<br>• `1/3` iptalin DoS/sabotaj riski & yeniden yetkilendirme<br>• `LIVE_EXECUTION_ALLOWED == true` ifadesinin temizlenmesi<br>• `KEY_LOST` OOB kimlik + `Custodian_Master_Roster` güven kökü<br>• Kayıp anahtar vs geçici yokluk vs vefat/ayrılma (`ROLE_TRANSFER`) vs `OWNER` kaybı ayrımı | • `APPROVAL_CONSUME_TTL_HOURS: 24`, `Session_TTL: 5 NYSE seansı`, `Override: 4s`, `Shortfall: 1s`, `Rotasyon: 180g`.<br>• Seçilecek HSM/KMS için **`HSM_ED25519_CAPABILITY_VERIFIED`** (RFC 8032) zorunlu test.<br>• `1/3` `REVOKE_SESSION`: Ed25519+JCS+nonce+`reason_code`+audit zorunlu, koruyucu SAT açık kalır, `7g >= 2` temelsiz iptalde `FALSE_REVOKE_DISPUTE` → `2/3` `KEY_SUSPENSION_OR_ROTATION`; açılış yalnız taze `2/3`.<br>• **`Custodian_Master_Roster` (`Genesis_Roster_v1` `3/3` çevrimdışı kök imza + halefiyet kökü)** ile mühürlenir.<br>• **4+2 Senaryo Matrisi:** `KEY_ROTATION` (`<=180g`), `KEY_LOST_CUSTODIAN_PRESENT` (`PoP` + `2` bağımsız OOB + `2/2`), `CUSTODIAN_TEMP_UNAVAILABLE` (`fail-closed`, zorla devir yok), `ROLE_TRANSFER_OR_SUCCESSION` (eski `PoP` aranmaz; `2/2` + `ROLE_OWNER`/yasal devir + yeni `PoP`+OOB), `OWNER_UNAVAILABLE_OR_DEPARTED` (`EMERGENCY_OWNER_SUCCESSION_LOCK` → yalnız halefiyet kökü + `2/2`), `KEY_COMPROMISED` (`Kill Switch LATCHED` + tüm nonce iptali).<br>• **`LIVE_EXECUTION_ALLOWED: false` mutlak korunur.** | `[MEVCUT ORTAK KARAR]` + `[YENİ TEKNİK ÖNERİ — REV-E KAPATMA]` | Rol atamaları, solo-operatör, halefiyet kökü, HSM+Ed25519 testi, TTL, `1/3` veto ve OOB prosedürü `[PROJE SAHİBİ ONAYI GEREKLİ]`; **`LIVE_EXECUTION_ALLOWED: false` değişmez** |

---

## BÖLÜM 2 — BEŞ KONU İÇİN DETAYLI TEKNİK ÇÖZÜM, MATEMATİKSEL KANITLAR, SAYISAL ÖRNEKLER, ŞARTNAME METİNLERİ VE `EK-F` YAML BLOKLARI

---

### KONU 1 — `AK-07`: Data Sanity Guard (`close_unadjusted` vs `close_split_adjusted`, Merkezlenmiş `MAD_60`, Birimler ve `Kill Switch` Ayrımı)

#### 1.1. Bağlayıcı Temel Çerçeve (`[MEVCUT ORTAK KARAR]`)
1. **4 Aşamalı Data Sanity Guard Mimarisi (`Bölüm 80A.4` & `EK-G.3`):**
   - **Aşama 1 (Yapısal ve PIT Geçerliliği):** `quality_status == "VALID"`, `available_at <= decision_time`, `now - available_at <= 24h`, sonlu ve `> 0` OHLCV, `high >= max(open, close) >= min(open, close) >= low`, `missing_bars == 0`. İhlalde tek hisse doğrudan `HOLD + SAT_DATA_WARNING`.
   - **Aşama 2 (Kurumsal Aksiyon & Bilanço Ön Kontrolü):** `corporate_actions` ve `earnings_calendar` (`Bölüm 76.8`, `available_at <= decision_time`) kontrol edilir. Gerçek onaylı bilanço şoku Data Sanity karantinasına düşmez; doğrudan `Bölüm 76.8` Earnings Gap protokolünü (Core değilse `<= -%5 → TRIM_50`, `<= -%10 → EXIT`) çalıştırır.
   - **Aşama 3 (İstatistiksel Sıçrama Karantinası — `OR` Kapısı):** `%35` mutlak getiri eşiği **VEYA (`OR`)** `6σ` robust MAD ölçeği. (`AND` kesinlikle reddedilmiştir; aksi hâlde sakin hissede `%20` split glitch kaçardı). Tetiklenirse tek hisse barı karantinaya alınır (`HOLD + SAT_DATA_WARNING + DATA_SANITY_GUARD_ACTIVATED`), `Hard Stop` baskılanır, bar `R_60`'a eklenmez.
   - **Aşama 4 (Çift Kaynak Teyidi & Eskalasyon):** İkinci bağımsız sağlayıcı `<= 0.02` (`%2`) toleransla teyit ederse `CONFIRMED_REAL` ile normal akışa döner; çelişirse karantina sürer. Kesintisiz `2` NYSE iş günü (`MAX_QUARANTINE_BIZ_DAYS = 2`) çözülemezse `RECONCILIATION_REQUIRED` eskalasyonu üretilir.
2. **Katman Ayrımı (`EK-G.3 L7744` vs `L7781` Sıra Düzeltmesi):** `Kill Switch == LATCHED` portföy düzeyindeki ekstre/MTM serisinden beslenir ve tek hissenin şüpheli OHLCV barından bağımsızdır. `LATCHED` aktifse portföy çıkış niyeti (`EXIT_INTENT`) tek hisse karantinasıyla asla yutulmaz; karantinalı sembol için `PENDING_EXIT / MANUAL_EXEC_REVIEW` (kör MKT yerine teyitli/insan incelemeli çıkış) üretilir.

#### 1.2. Denetim Kapatma Düzeltmeleri (`[YENİ TEKNİK ÖNERİ — REV-E KAPATMA]`)

##### A. İki Ayrı Fiyat Alanı (`close_unadjusted` vs `close_split_adjusted`) ve Tek Baz (`SPLIT_ADJUSTED_CLOSE`)
- `total_return_adjusted` ihtimali tamamen kaldırılır. Tüm veri akışında iki ayrı fiyat alanı tanımlanır ve asla tek değişkende karıştırılmaz:
  1. **`close_unadjusted` (`float | None`):** Veri sağlayıcısının kurumsal aksiyon düzeltmesi uygulamadan ilettiği ham borsa kapanış fiyatı (opsiyonel ek teyit alanı).
  2. **`close_split_adjusted` (`float` — Zorunlu Kanonik Seri):** Yalnızca onaylı hisse bölünmelerine (`split`/`reverse split`) göre geçmişe doğru uyarlanmış, **nakit temettü düşülmemiş** kapanış fiyatı (`RETURN_SERIES_CA_BASIS: "SPLIT_ADJUSTED_CLOSE"`).
- **Hangi Alan Hangi Kontrolü Yapar?**
  - **Split Glitch Kontrolü (`corporate_actions`, `ex_date == t`, onaylı split oranı $S_t \ne 1.0$, örn. `4:1` split için $S_t = 4.0$):**
    - *Durum A (Sağlayıcı Split'i Doğru Düzeltmiş):* `close_split_adjusted[t]` ve `close_split_adjusted[t-1]` aynı bölünmüş birimdedir (`close_split_adjusted[t] / close_split_adjusted[t-1]` normal piyasa hareketi gösterir, örn. `$25.00 -> $25.20`; varsa `close_unadjusted` `$100.00 -> $25.20` ile `1 / S_t` sıçramasını gösterir). **Yanlış alarm ÜRETİLMEZ**; normal getiri hesabına geçilir.
    - *Durum B (Sağlayıcı Düzeltme Hatası — Glitch):* `abs((close_split_adjusted[t] / close_split_adjusted[t-1]) - (1.0 / S_t)) <= 0.05 * (1.0 / S_t)` koşulu sağlanırsa sağlayıcı ham fiyatı düzeltilmiş alana sızdırmıştır → bar `MAD_60` testine girmeden **`UNADJUSTED_SPLIT_GLITCH`** (`HOLD + SAT_DATA_WARNING`) olarak karantinaya alınır.
    - *Durum C (Nakit Temettü `ex_date == t`):* `close_split_adjusted` serisi nakit temettüye göre düzeltilmez. Yalnız büyük özel nakit temettü (`div_cash_t / close_split_adjusted[t-1] >= 0.05`) varsa takvim ön filtresi bunu `SPECIAL_CASH_DIVIDEND_EX_DATE` olarak işaretleyip glitch sayılmasını önler.
  - **Günlük Getiri & `MAD_60` Anomali Serisi (`r_1d` ve `R_60`):**
    - Hem değerlendirilen gün getirisi `r_1d` hem de pencere `R_60 = {r_{t-60}, ..., r_{t-1}}` içindeki tüm $r_i$ elemanları **YALNIZCA `close_split_adjusted`** serisinden hesaplanır:
      $$r_i = \frac{\text{close\_split\_adjusted}_i}{\text{close\_split\_adjusted}_{i-1}} - 1$$
    - `close_unadjusted` alanı `r_1d` ve `MAD_60` hesabına **kesinlikle girmez**.

##### B. `MAD_60` Merkezleme, Kanonik Formül, Matematiksel Eşitlik ve Birim Tutarlılığı
- **Merkezleme (`median(R_60)`) Zorunluluğu:** `MAD_60`, konum kestiricisi `median(R_60)` etrafındaki mutlak sapmaların medyanıdır. Ölçek `median(R_60)` etrafında ölçülüp z-skor payında yalnızca `r_1d` alınırsa güçlü trendlerde asimetrik kayma oluşur. Bu nedenle getiri mutlaka `median(R_60)` merkezinden saptırılır.
- **Tek Kanonik Formül:**
  - Pencere $R_{60} = \{r_{t-60}, \dots, r_{t-1}\}$: Değerlendirme günü $t$'den kesinlikle önce gelen, `quality_status == "VALID"`, `available_at <= decision_time`, `quarantined == false` ve `close_split_adjusted` üzerinden hesaplanmış son $N \le 60$ NYSE işlem günü getirisi.
  - **Konum Kestiricisi:** $\mu_{\text{med}, 60} = \operatorname{median}(R_{60})$
  - **Ölçek Kestiricisi:**
    $$\text{MAD}_{60} = \operatorname{median}\big(|r_i - \mu_{\text{med}, 60}|\big), \quad r_i \in R_{60}$$
    $$\text{robust\_sigma}_{60d} = \max\big(1.4826 \times \text{MAD}_{60},\; \text{ROBUST\_SIGMA\_FLOOR}\big), \quad \text{ROBUST\_SIGMA\_FLOOR} = 0.005$$
  - **Merkezlenmiş Standart Skor:**
    $$z_{\text{mad}, 60} = \frac{r_{1d} - \mu_{\text{med}, 60}}{\text{robust\_sigma}_{60d}}$$
- **Matematiksel Eşitlik Doğrulaması:** $\text{robust\_sigma}_{60d} \ge 0.005 > 0$ daima pozitif olduğundan:
  $$|z_{\text{mad}, 60}| \ge 6.0 \iff \frac{|r_{1d} - \mu_{\text{med}, 60}|}{\text{robust\_sigma}_{60d}} \ge 6.0 \iff |r_{1d} - \mu_{\text{med}, 60}| \ge 6.0 \times \text{robust\_sigma}_{60d}$$
  *(Eski rapordaki `|z| >= 6.0 * MAD_60` boyutsal hatası tüm dokümanlardan kalıcı olarak silinmiştir.)*

- **Birim Tutarlılığı Tablosu:**

| Değişken / Sabit | Sembol / Anahtar | Birim | Rolü |
|---|---|---|---|
| Günlük getiri | `r_1d`, `r_i` | Ondalık getiri oranı (`decimal return`, örn. `0.35 = %35`) | Basit split-düzeltmeli günlük getiri |
| Kayan medyan | `mu_med_60 = median(R_60)` | Ondalık getiri oranı | Konum kestiricisi |
| Medyan mutlak sapma | `MAD_60` | Ondalık getiri oranı | Ham dağılım ölçeği |
| Sağlam sigma | `robust_sigma_60d` | Ondalık getiri oranı | Normal tutarlı ölçek (`max(1.4826*MAD_60, 0.005)`) |
| Mutlak sıçrama tavanı | `DAILY_JUMP_PCT_THRESHOLD = 0.35` | Ondalık getiri oranı (`%35`) | Merkezsiz mutlak getiri büyüklüğü (`abs(r_1d) >= 0.35`) |
| Sigma tabanı | `ROBUST_SIGMA_FLOOR = 0.005` | Ondalık getiri oranı (`%0.5`) | Sıfıra/aşırı küçük MAD'e bölme kalkanı |
| Sigma eşiği | `DAILY_JUMP_SIGMA_THRESHOLD = 6.0` | Boyutsuz $\sigma$ çarpanı | Merkezlenmiş `abs(z_mad60) >= 6.0` eşiği |
| Asgari gözlem | `ROBUST_SIGMA_MIN_OBS = 20` | Tamsayı NYSE işlem günü (`int`) | `len(R_60) < 20` ise sigma kontrolü pasif (`INSUFFICIENT_HISTORY`), yalnız `0.35` ve yapısal kapılar çalışır |

#### 1.3. Sayısal Doğrulama ve 7 Zorunlu Senaryo (`AK-07`)
- **Merkezlenmiş `MAD_60` Sayısal Kanıtı:** $N = 60$ geçerli gün; `median(R_60) = +0.0020` (`+%0.20`), `MAD_60 = 0.0080` (`%0.80`). `robust_sigma_60d = max(1.4826 * 0.0080, 0.005) = 0.011861`. Gün $t$ getirisi `r_1d = -0.0700` (`-%7.00`):
  - Mutlak eşik: `|-0.0700| = 0.0700 < 0.35` (tek başına yakalamaz).
  - Merkezlenmiş sapma: `|-0.0700 - 0.0020| = 0.072000`.
  - Sağ taraf: `6.0 * 0.011861 = 0.071165`.
  - Z-skoru: `|z_mad60| = 0.072000 / 0.011861 = 6.0704 >= 6.0` $\iff$ `0.072000 >= 0.071165` → **Tam eşdeğerlik; anomali yakalanır (`HOLD + SAT_DATA_WARNING`).**
- **7 Zorunlu Senaryo Özeti:**
  1. *Sağlayıcı düzeltmeli `4:1` split:* `close_split_adjusted` normal aralıkta (`close_unadjusted` 1/4 düşmüş olsa bile) → **yanlış alarm yok, normal devam**.
  2. *Düzeltilmemiş `4:1` split glitch (`close_split_adjusted` içinde `0.25` oran):* `±%5` içinde eşleşir → **`UNADJUSTED_SPLIT_GLITCH` (`HOLD + SAT_DATA_WARNING`, `Hard Stop` baskılı)**.
  3. *Gerçek bilanço şoku (`earnings_calendar` `available_at <= decision_time`):* Karantinaya düşmez → doğrudan **`Bölüm 76.8` Earnings Gap** (`-5%` `TRIM_50`, `-10%` `EXIT`).
  4. *Düşük volatiliteli sakin hisse (`robust_sigma_60d = 0.010`, `-%12` glitch):* `|z_mad60| ≈ 12.0 >= 6.0` → **yakalanır** (`OR` kapısı kurtarır).
  5. *Yüksek volatiliteli biyoteknoloji (`robust_sigma_60d = 0.080`, `+%38` glitch):* `|z| = 4.75 < 6.0` ama `|r_1d| = 0.38 >= 0.35` → **yakalanır** (`0.35` tavanı kurtarır).
  6. *Bayat/Gelecek/NaN/Eksik bar (`STALE > 24h`, `available_at > decision_time`, `<= 0`):* Step-1 reddi → **`HOLD + SAT_DATA_WARNING`**.
  7. *`Kill Switch == LATCHED` + tek hisse bozuk barı:* Portföy çıkışı bastırılmaz (`EXIT_INTENT`), bozuk sembol **`PENDING_EXIT / MANUAL_EXEC_REVIEW`** ile insan/ikincil kaynak teyidine alınır.

#### 1.4. Şartnameye Doğrudan Aktarılacak Hazır Metin (`Bölüm 80A.4`) ve `EK-F` YAML
> **Bölüm 80A.4 — İki Alanlı Fiyat Sözleşmesi, Split Ön Kontrolü ve Merkezlenmiş `MAD_60` Data Sanity Guard (REV-E Taslak):**
> Veri beslemesi iki ayrı alanı açıkça taşır: `close_unadjusted` (sağlayıcının ham kapanışı, opsiyonel teyit) ve `close_split_adjusted` (yalnız onaylı bölünmelere göre uyarlanmış, nakit temettü düşülmemiş kapanış; zorunlu kanonik seri, `RETURN_SERIES_CA_BASIS: "SPLIT_ADJUSTED_CLOSE"`).
> 1. **Yapısal & PIT Kontrolü:** `quality_status == "VALID"`, `available_at <= decision_time`, `now - available_at <= 24h`, sonlu pozitif OHLCV (`high >= max(open, close) >= min(open, close) >= low`) ve `missing_bars == 0` sağlanmazsa bar karantinaya alınır (`HOLD + SAT_DATA_WARNING`).
> 2. **Kurumsal Aksiyon ve Bilanço Ön Kontrolü:** `t` günü `corporate_actions` takviminde onaylı split (`S_t != 1.0`) varsa `abs((close_split_adjusted[t] / close_split_adjusted[t-1]) - (1.0 / S_t)) <= 0.05 * (1.0 / S_t)` sağlandığında `UNADJUSTED_SPLIT_GLITCH` (`HOLD + SAT_DATA_WARNING`) tetiklenir; `close_split_adjusted` oranı normalse yanlış alarm üretilmez. Onaylı bilanço (`76.8`) şokları ve büyük özel nakit temettü `ex_date` (`>= %5`) olayları glitch karantinasıyla bastırılmaz.
> 3. **Merkezlenmiş Anomali Karantinası (`OR` Kapısı):** `r_1d` ve $t$ öncesi `<= 60` adet `VALID`, `available_at <= decision_time`, `quarantined == false` günden oluşan $R_{60} = \{r_{t-60}, \dots, r_{t-1}\}$ yalnızca `close_split_adjusted` üzerinden (`r_i = close_split_adjusted[i] / close_split_adjusted[i-1] - 1`) hesaplanır. $\mu_{\text{med}, 60} = \operatorname{median}(R_{60})$, $\text{MAD}_{60} = \operatorname{median}(|r_i - \mu_{\text{med}, 60}|)$, $\text{robust\_sigma}_{60d} = \max(1.4826 \times \text{MAD}_{60},\; 0.005)$ (ondalık getiri oranı) olmak üzere: `abs(r_1d) >= 0.35` **VEYA** (`len(R_60) >= 20` **VE** `abs((r_1d - mu_med_60) / robust_sigma_60d) >= 6.0`) ise tek hisse karantinaya alınır (`HOLD + SAT_DATA_WARNING + DATA_SANITY_GUARD_ACTIVATED`), `Hard Stop` baskılanır ve bar `R_60`'a eklenmez.
> 4. **Çift Kaynak, Eskalasyon ve `Kill Switch`:** İkinci bağımsız kaynak `<= 0.02` toleransla teyit ederse `CONFIRMED_REAL`; `2` NYSE iş günü çözülemezse `RECONCILIATION_REQUIRED` alarmı üretilir. Portföy düzeyi `Kill Switch == LATCHED` çıkış niyeti (`EXIT_INTENT`) tek hisse karantinasıyla bastırılmaz (`PENDING_EXIT / MANUAL_EXEC_REVIEW`).

```yaml
# EK-F -> sat.data_sanity_guard (REV-E Taslak — OWNER_APPROVAL_REQUIRED)
sat:
  data_sanity_guard:
    STALE_DATA_THRESHOLD_HOURS: 24
    MISSING_BAR_TOLERANCE: 0
    CORPORATE_ACTION_GLITCH_DETECTED: "HOLD"
    RETURN_SERIES_CA_BASIS: "SPLIT_ADJUSTED_CLOSE"  # Yalnız close_split_adjusted; temettü karışmaz
    SPLIT_GLITCH_TOL_PCT: 0.05                      # 1/S_t eşleşme bandı (±%5)
    SPECIAL_DIVIDEND_PREFILTER_PCT: 0.05            # Büyük özel nakit temettü ön filtresi
    DAILY_JUMP_PCT_THRESHOLD: 0.35                  # Ondalık getiri oranı (%35)
    DAILY_JUMP_SIGMA_THRESHOLD: 6.0                 # Boyutsuz merkezlenmiş |z_mad60| eşiği
    ROBUST_SIGMA_LOOKBACK_DAYS: 60                  # NYSE işlem günü
    ROBUST_SIGMA_MIN_OBS: 20                        # Tamsayı asgari gözlem günü
    ROBUST_SIGMA_MAD_SCALE: 1.4826                  # Normal tutarlılık sabiti
    ROBUST_SIGMA_FLOOR: 0.005                       # Ondalık getiri oranı (%0.5 alt taban)
    SECONDARY_SOURCE_CONFIRM_TOL_PCT: 0.02          # İkinci kaynak teyit toleransı (%2)
    MAX_QUARANTINE_BIZ_DAYS: 2                      # Eskalasyon öncesi azami NYSE iş günü
```

---

### KONU 2 — `AK-04`: Satış Yüzdeleri, Limitler, Kısmi Dolumlar (`fill_ledger`) ve Tek Öncelik Tablosu

#### 2.1. Bağlayıcı Temel Çerçeve (`[MEVCUT ORTAK KARAR]`)
1. **`TRIM_25` Cooldown Süresi:** `1` NYSE işlem seansı (`nyse_calendar` tabanlı; `TRIM_50: 5`, `TRIM_75: 5`, `EXIT: 10`).
2. **`EK-G.3` Bug Onarımları:** `L7977` saat sapmalı `now < cooldown_until` yerine NYSE seans takvimi kullanılır; `L8017` `in_cooldown and exit_risk < 92 -> HOLD` hatası kaldırılarak `+3` marjlı kademe yükseltme (`escalation`) açılır; `L8021–8034` `DIST_DAYS_HIGH`/`CLIMAX_TOP` > `EXIT (>= 92)` öncelik tersliği giderilir (`EXIT` daima tüm `TRIM` dallarından önce gelir).
3. **`1` Günlük Cooldown Sömürüsü Koruması:** Ardışık `TRIM_25`lerle pozisyonun `%68.4` (`1 - 0.75^4`) erimesini önlemek için `5` NYSE iş günü kümülatif kalkan konur.

#### 2.2. Denetim Kapatma Düzeltmeleri (`[YENİ TEKNİK ÖNERİ — REV-E KAPATMA]`)

##### A. Satış Yüzdelerinin Bazı ve Clearing Rule
- `Bölüm 76.11.2 (L3886–3888)` ve `EK-G.3 (L8055–8066)` uyarınca **`TRIM_25` (`0.25`), `TRIM_50` (`0.50`) ve `TRIM_75` (`0.75`) oranlarının TAMAMI karar anındaki kalan açık pozisyon adedi `q_curr = pos.current_quantity` üzerine uygulanır**:
  $$\text{sell\_qty} = \lfloor q_{\text{curr}} \times \text{fraction} \rfloor$$
- **Clearing Rule:** `(q_curr - sell_qty) < 1` ise **`EXIT`** (`%100` kapanış); `sell_qty == 0` ise **`HOLD` (`TRIM_QTY_ZERO_HOLD`)**.

##### B. `pos.trim_level` vs `trim_25_event_count_5d` ve `sum_trim25_qty_5d` Ayrımı
- **`pos.trim_level ∈ {0, 1, 2, 3}`:** Pozisyon ömrü boyunca **ulaşılan en yüksek satış kademesidir** (`0`: yok, `1`: `TRIM_25`, `2`: `TRIM_50`, `3`: `TRIM_75`).
  - `R_gain` tetikleyicileri (`76.11.1`) kesinlikle yalnız `trim_level` kademe ilerlemesiyle açılır: `TRIM_25` yalnız `trim_level == 0`, `TRIM_50` yalnız `trim_level < 2`, `TRIM_75` yalnız `trim_level < 3`.
  - Ayrıca risk/olay dalları da monotonluk kapısına bağlıdır: `TRIM_50` yalnız `pos.trim_level < 2`, `TRIM_75` yalnız `pos.trim_level < 3` iken çalışır (`trim_level == 3` sonrası bir daha `TRIM_25/50/75` üretilmez; yalnız **`EXIT`** veya sert kesiciler çalışır!).
- **`trim_25_event_count_5d` ve `sum_trim25_qty_5d` (Kayan `5` Günlük Pencere `[W_start_date, d]`):**
  - Değerlendirme günü `eval_nyse_date = d` için kapalı pencere `[W_start_date, d]`, burada `W_start_date = max(entry_nyse_date, subtract_nyse_biz_days(d, 4))` (tam `5` NYSE iş günü: `{d-4, d-3, d-2, d-1, d}`).
  - **`Q_window_start`:** `W_start_date` seansı açılmadan hemen önceki mevcut `pos.current_quantity` (`Q_window_start = q_curr + sum_all_executed_sells_in_[W_start_date, d]`; `W_start_date == entry_nyse_date` ise `pos.initial_quantity`).
  - **`sum_trim25_qty_5d` Kapsamı:** Eski belirsiz `sum_trim_qty_5d` adı kaldırılır. **`sum_trim25_qty_5d` YALNIZCA pencere içinde gerçekleşmiş `TRIM_25` net satış adetlerini toplar** (`TRIM_50/75` buraya girmez; çünkü `TRIM_50/75` sonrası `trim_level >= 2` olacağından zaten bir daha `TRIM_25` üretilemez).
  - **`TRIM_25` Tekrar Koşulu:** Skor/parabolik `TRIM_25` (`ERS >= regime.trim_score` OR `Z_price > 2.5` OR `CLIMAX_TOP` OR `Front-Run TP TRIM_25`) yalnızca **`pos.trim_level <= 1` VE `trim_25_event_count_5d < 2` VE `(sum_trim25_qty_5d + planned_sell_qty) / Q_window_start <= 0.50`** sağlanıyorsa çalışır.
  - **`Z_price > 3.0` Sınırsız Tekrar Kalkanı:** `Z_price > 3.0` `1` seanslık `TRIM_25` cooldown'unu en fazla 1 kez baypas edebilir; **ancak `trim_25_event_count_5d >= 2` veya `> 0.50` tavanını ASLA aşamaz!**

##### C. Kısmi Dolumlar, Benzersiz Emir Sayımı ve `fill_ledger` İdempotency
- Her `TRIM_25` kararı tekil bir `order_intent_id` üretir.
- `trim_25_event_count_5d` ve `sum_trim25_qty_5d` **fill kaydı başına veya `INTENT` üretildiğinde artırılamaz**; doğrudan `fill_ledger` üzerinden hesaplanır:
  $$\text{trim\_25\_event\_count\_5d} = \big|\{\text{order\_intent\_id} \in [W_{\text{start}}, d] : \text{action} = \text{"TRIM\_25"} \;\land\; \text{net\_filled\_qty}(\text{order\_intent\_id}) > 0\}\big|$$
  $$\text{sum\_trim25\_qty\_5d} = \sum_{\text{order\_intent\_id} \in [W_{\text{start}}, d],\; \text{TRIM\_25}} \max\big(0,\; \text{net\_filled\_qty}(\text{order\_intent\_id})\big)$$
- **İdempotency ve Yaşam Döngüsü Kuralları:**
  1. *Parçalı Dolum (`100` adet `ord-001` → `30 + 20 + 50`):* `fill-1 (+30)` sonrası `event=1, qty=30`; `fill-2 (+20)` sonrası **`event=1` kalır**, `qty=50`; `fill-3 (+50)` sonrası **`event=1` kalır**, `qty=100`.
  2. *Yinelenen Fill (`duplicate fill_id`):* `fill_ledger` üzerinde `UNIQUE(fill_id)` kısıtıyla reddedilir (`NO-OP`).
  3. *İptal Edilen Emir:* Dolumsuz iptal (`net_filled_qty == 0`) → `0` olay / `0` adet. Kısmi dolum sonrası iptal (`30` doldu, `70` iptal) → `1` olay, `30` adet.
  4. *Düzeltilmiş / İptal Edilmiş Fill (`CORRECTED` / `BUSTED`):* `fill_ledger` `net_filled_qty`'yi atomik günceller; `COUNT(DISTINCT order_intent_id)` yeniden toplanır, `net_filled_qty` `0`'a inerse olay sayısı otomatik geri düşer.
  5. *Gerçekleşmeyen Niyet (`LIVE_EXECUTION_ALLOWED: false` / `MANUAL_PORTFOLIO`):* `apply_execution` / `FillProcessor` dolumu oluşmadan hiçbir `TRIM_*_INTENT` veya `EXIT_INTENT`, `pos.current_quantity`, `pos.trim_level`, `trim_25_event_count_5d` veya `sum_trim25_qty_5d` değerlerini değiştirmez. Aynı NYSE gününde açık bekleyen aynı `TRIM_25_INTENT` varsa ikinci çağrıda idempotent aynı niyet döndürülür.

##### D. Risk Yükseltme (`TRIM_50`/`TRIM_75`), Sayısal `R_gain` Bypass Eşikleri ve `EXIT_INTENT` vs `EXIT_EXECUTION`
- **Bilinçli `%50+` Risk İzni (`OWNER_APPROVAL_REQUIRED`):** `5` günlük `%50` kümülatif sınır **yalnızca `TRIM_25`'i** sınırlar. Risk yükselmesine bağlı **`TRIM_50` (`pos.trim_level < 2`) ve `TRIM_75` (`pos.trim_level < 3`) bu sınırdan muaftır**; dolayısıyla acil riskte `5` iş günü içinde toplam pozisyonun `%50`'sinden fazlasının (ör. `%75`, `%85`+) satılmasına bilinçli olarak izin verilir.
- **Açık Sayısal Cooldown Yükseltme (`Bypass`) Eşikleri (`Bölüm 76.11.1` / `EK-F`):**
  - **`TRIM_50` Bypass (`pos.trim_level < 2`):** `ERS >= 78.0` (`75 + 3`) **VEYA** `R_gain >= regime_params[regime].trim_50` (`RISK_ON/NEUTRAL/TRANSITION: 3.0 R`, `RISK_OFF/HIGH_VOLATILITY: 2.5 R`, `CRISIS_STRESS: 2.0 R`) **VEYA** `Earnings Gap <= -0.05 (Core hariç)` **VEYA** `DIST_DAYS_HIGH`. Tetiklendiğinde `5` iş günlük `TRIM_50` cooldown başlar.
  - **`TRIM_75` Bypass (`pos.trim_level < 3`):** `ERS >= 88.0` (`85 + 3`) **VEYA** `R_gain >= regime_params[regime].trim_75` (`RISK_ON/NEUTRAL/TRANSITION: 4.5 R`, `RISK_OFF/HIGH_VOLATILITY: 4.0 R`, `CRISIS_STRESS: 3.5 R`). Tetiklendiğinde `5` iş günlük `TRIM_75` cooldown başlar.
- **`EXIT_INTENT` vs `EXIT_EXECUTION`:** `EXIT_INTENT` hiçbir cooldown, `5g` trim limiti veya tek-hisse Data Sanity karantinası tarafından **ASLA engellenmez**. Ancak `Kill Switch == LATCHED` (oturum `AK-01` uyarınca `REVOKED`) veya `LIVE_EXECUTION_ALLOWED: false` iken otomatik canlı emir iletilmez (`execution_status = "BLOCKED_EXECUTION_MANUAL_REQUIRED"`).

#### 2.3. Tekleştirilmiş 12 Seviyeli Öncelik, Cooldown ve Limit Tablosu (`AK-04`)

| Öncelik | Koşul / Tetikleyici | Karar Katmanı (`Intent` & `q_curr` Bazı) | Yürütme Katmanı (`Execution`) | Cooldown & `5g` Limit Durumu | Durum Güncellemesi (Fill Sonrası) |
|---|---|---|---|---|---|
| **1** | `Kill Switch == LATCHED` | **`EXIT_INTENT`** (`%100` `q_curr`) | **`BLOCKED_EXECUTION_MANUAL_REQUIRED`** (`LIVE=false`, oturum `REVOKED`) | **Muaf** (asla engellenmez) | Operatör / acil çıkış kuyruğu |
| **2** | `Hard Stop` (`C_t <= Stop_active`) | **`EXIT_INTENT`** (`%100` `q_curr`) | `MANUAL_PORTFOLIO` (`LIVE=false`) | **Muaf** | `CLOSED` (`10g` AL cooldown) |
| **3** | `Temel Tez Çöküşü` (`79A.3`) | **`EXIT_INTENT`** (`%100` `q_curr`) | `MANUAL_PORTFOLIO` (`LIVE=false`) | **Muaf** | `CLOSED` (`10g` AL cooldown) |
| **4** | `Earnings Gap <= -%10` (`Core` hariç) | **`EXIT_INTENT`** (`%100` `q_curr`) | `MANUAL_PORTFOLIO` (`LIVE=false`) | **Muaf** | `CLOSED` (`10g` AL cooldown) |
| **5** | `Intraday Collar >= 2` (`5g`, EOD dışı) | **`EXIT_INTENT`** (`%100` `q_curr`) | `MANUAL_PORTFOLIO` (`LIVE=false`) | **Muaf** | `CLOSED` (`10g` AL cooldown) |
| **6** | `DIST_DAYS_CRITICAL` OR `ERS >= 92` OR `R_gain >= regime.exit` | **`EXIT_INTENT`** (`%100` `q_curr`) | `MANUAL_PORTFOLIO` (`LIVE=false`) | **Muaf** (`EK-G.3` `TRIM`'lerden üstün) | `CLOSED` (`10g` AL cooldown) |
| **7** | `TRIM_75`: `(ERS >= 85 OR R_gain >= regime.trim_75)` VE `pos.trim_level < 3` | **`TRIM_75`** (`%75` `q_curr`) | `MANUAL_PORTFOLIO` (`LIVE=false`) | Cooldown'da ise **`ERS >= 88.0`** OR **`R_gain >= regime.trim_75`** (`4.5/4.0/3.5 R`) ile bypass; **`5g/%50` limitten muaf** (`%50+` izinli) | `trim_level = 3`, `5g` `TRIM_75` cooldown |
| **8** | `TRIM_50`: `(Gap <= -%5 [Core hariç] OR DIST_DAYS_HIGH OR ERS >= 75 OR R_gain >= regime.trim_50)` VE `pos.trim_level < 2` | **`TRIM_50`** (`%50` `q_curr`) | `MANUAL_PORTFOLIO` (`LIVE=false`) | Cooldown'da ise `Gap <= -0.05`, `DIST_DAYS_HIGH`, **`ERS >= 78.0`** OR **`R_gain >= regime.trim_50`** (`3.0/2.5/2.0 R`) ile bypass; **`5g/%50` limitten muaf** | `trim_level = 2`, `5g` `TRIM_50` cooldown |
| **9** | `Front-Run TP` (`asym_active == true`, tek seferlik, `79B.1`) | **`TRIM_25`** / **`TRIM_50`** | `MANUAL_PORTFOLIO` (`LIVE=false`) | Cooldown'da **engellenir**; `TRIM_25` dalında `5g` limite tabi | `front_run_tp_executed = true` |
| **10** | `TRIM_25`: `(ERS >= regime.trim_score OR Z_price > 2.5 OR CLIMAX_TOP OR [trim_level == 0 & R_gain >= regime.trim_25])` VE `pos.trim_level <= 1` | **`TRIM_25`** (`%25` `q_curr`) | `MANUAL_PORTFOLIO` (`LIVE=false`) | Cooldown (`1` seans) engeller *(tek istisna: `Z_price > 3.0`)*; **`count_5d >= 2` OR `sum_trim25_qty_5d` oran `> 0.50` ise ENGELLENİR (`Z_price > 3.0` dahil!)** | `trim_level = max(trim_level, 1)`, `fill_ledger` (`1` emir), `1` seans cooldown |
| **11** | `50 <= ERS < regime.trim_score` | **`WATCH`** (`%0`, `Eff_M = 0.80*M`) | — | — | Stop daraltılır |
| **12** | Diğer tüm durumlar | **`HOLD`** (`%0`) | — | — | Stop monoton güncellenir |

#### 2.4. Sayısal ve Sınır Durum Senaryo Testleri (`Q_start = 100` adet)
1. **Senaryo 1 (5 gün üst üste `ERS = 68`, `R_gain < trim_25`):**
   - Gün 1 (`trim_level = 0`, `count_5d = 0`): `TRIM_25` → `25` satılır (`q_curr = 75`, `trim_level = 1`, `count_5d = 1`, `cum = %25`, `1` seans cooldown).
   - Gün 2: Cooldown aktif → **`HOLD`**.
   - Gün 3 (`trim_level = 1`, `count_5d = 1`): `R_gain` dalı kapalı (`trim_level == 1 != 0`), fakat `ERS = 68 >= 65` VE `trim_level <= 1` VE `count_5d (1) < 2` VE `(25+18)/100 = %43 <= %50` → **`TRIM_25`** (`18` satılır, `q_curr = 57`, `count_5d = 2`).
   - Gün 4: Cooldown aktif → **`HOLD`**.
   - Gün 5: Cooldown biter ama `count_5d == 2` dolduğu için **`HOLD (TRIM_25_CUMULATIVE_LIMIT_HOLD)`**.
2. **Senaryo 2 (5 gün üst üste parabolik `Z_price = 3.4`):**
   - Gün 1: `TRIM_25` (`-25`, `q_curr = 75`, `count_5d = 1`, `%25`).
   - Gün 2: `Z_price = 3.4 > 3.0` `1` seanslık cooldown'u aşar → `TRIM_25` (`-18`, `q_curr = 57`, `count_5d = 2`, `%43`).
   - Gün 3–5: `count_5d == 2` dolduğu için **`Z_price > 3.0` dahi `5g` tavanını aşamaz** → **`HOLD`** (yalnız `ERS >= 75/78` ile `TRIM_50`'ye yükselirse satar). Sınırsız erime imkânsızdır.
3. **Senaryo 3 (`TRIM_25 + TRIM_25` sonrası Gün 4 `ERS = 88` ve Gün 5 `ERS = 89` vs `93`):**
   - Gün 4: `ERS = 88 >= 85+3`, `trim_level (1) < 3` → `5g` limiti baypas edilir, **`TRIM_75`** (`floor(57 * 0.75) = 42` satılır, `q_curr = 15`, `trim_level = 3`, `5g` toplam `%85 > %50` bilinçli risk izni).
   - Gün 5 (`ERS = 89`): `trim_level == 3` olduğu için bir daha `TRIM_75/50/25` üretilmez → **`HOLD`**.
   - Gün 5 (`ERS = 93 >= 92`): **`EXIT_INTENT`** (`15` adet tam kapanış).
4. **Senaryo 4 (Küçük Lot Clearing Testi — `q_curr = 3`, `TRIM_75`):**
   - `sell_qty = floor(3 * 0.75) = 2`; `3 - 2 = 1 >= 1` (`q_curr = 1` kalır). Sonraki `TRIM_25`: `floor(1 * 0.25) = 0` → `HOLD (TRIM_QTY_ZERO_HOLD)`; yalnız `EXIT` `1` adedi kapatır.
5. **Senaryo 5 (Parçalı Dolum `ord-001` — `100` adetlik tek `TRIM_25` emri `30 + 20 + 50` + Bust):**
   - `fill-1 (+30)` → `event=1, sum=30`; `fill-2 (+20)` → **`event=1` kalır**, `sum=50`; `fill-3 (+50)` → **`event=1` kalır**, `sum=100`; yinelenen `fill-3` → `NO-OP`; tüm dolumlar `BUST` edilirse `net_filled_qty(ord-001) = 0` → `event=0, sum=0`.
6. **Senaryo 6 (`Kill Switch == LATCHED`):**
   - Her açık pozisyon için `EXIT_INTENT` üretilir (`q_curr` azalmaz), `execution_status = "BLOCKED_EXECUTION_MANUAL_REQUIRED"` yazılır.

#### 2.5. Şartnameye Doğrudan Aktarılacak Hazır Metin (`Bölüm 76.11.4` & `80A.3`) ve `EK-F` YAML
> **Bölüm 76.11.4 / 80A.3 — Miktar Bazı, `fill_ledger` Bazlı `5g` `TRIM_25` Kalkanı, Risk Yükseltme ve `EXIT_INTENT` Ayrımı (REV-E Taslak):**
> 1. **Miktar Bazı ve `trim_level` Monotonluğu:** `TRIM_25`, `TRIM_50` ve `TRIM_75` oranlarının tamamı başlangıç adedine değil karar anındaki kalan açık pozisyon adedine (`q_curr = pos.current_quantity`) uygulanır (`sell_qty = floor(q_curr * fraction)`; `q_curr - sell_qty < 1 -> EXIT`, `sell_qty == 0 -> HOLD`). `pos.trim_level ∈ {0,1,2,3}` ömür boyu ulaşılan en yüksek kademedir: `R_gain` `TRIM_25` yalnız `trim_level == 0`; `TRIM_50` yalnız `trim_level < 2`; `TRIM_75` yalnız `trim_level < 3` iken tetiklenir (`trim_level == 3` sonrası bir daha `TRIM` üretilmez).
> 2. **Pencere, Benzersiz Emir Sayımı ve `TRIM_25` Sınırı:** Değerlendirme günü `d` için kayan pencere `[W_start_date, d]` (`W_start_date = max(entry_nyse_date, subtract_nyse_biz_days(d, 4))`) ve `Q_window_start = q_curr + sum_all_executed_sells_in_[W_start_date, d]` olarak tanımlanır. `trim_25_event_count_5d` ve `sum_trim25_qty_5d` artımlı sayaçla değil doğrudan `fill_ledger` üzerinden hesaplanır: `trim_25_event_count_5d = COUNT(DISTINCT order_intent_id)` (`action == "TRIM_25"` VE `net_filled_qty > 0`), `sum_trim25_qty_5d = SUM(net_filled_qty)` (yalnız `TRIM_25`). Tek `TRIM_25` emrinin parçalı dolumları daima `1` olay sayılır; `UNIQUE(fill_id)` ile tekrarsızdır; dolumsuz iptaller ve gerçekleşmemiş `INTENT`'ler (`LIVE_EXECUTION_ALLOWED: false`) sayacı/miktarı değiştirmez; `BUST/CORRECTED` fill'lerde atomik yeniden toplam yapılır. `pos.trim_level <= 1` şartıyla bile `trim_25_event_count_5d >= 2` veya `(sum_trim25_qty_5d + planned_sell_qty) / Q_window_start > 0.50` ise her türlü yeni `TRIM_25` (`Z_price > 3.0` dahil) engellenir (`HOLD`).
> 3. **Risk Yükseltme Eşikleri & `EXIT_INTENT` Dokunulmazlığı:** Risk yükselmesiyle tetiklenen `TRIM_50` (`trim_level < 2`), `TRIM_75` (`trim_level < 3`) ve `EXIT_INTENT` `5`g `TRIM_25` sınırından muaftır (acil riskte toplam `%50` üstü satışa bilinçli izin verilir — `OWNER_APPROVAL_REQUIRED`). Aktif cooldown içinde `TRIM_50` yalnızca `trim_level < 2` VE (`ERS >= 78.0` OR `R_gain >= regime.trim_50` [`3.0/2.5/2.0 R`] OR `Gap <= -0.05` OR `DIST_DAYS_HIGH`) ile; `TRIM_75` yalnızca `trim_level < 3` VE (`ERS >= 88.0` OR `R_gain >= regime.trim_75` [`4.5/4.0/3.5 R`]) ile baypas eder ve `5` iş günlük cooldown başlatır. `EXIT_INTENT` hiçbir cooldown veya trim limitiyle engellenmez; `Kill Switch == LATCHED` veya `LIVE_EXECUTION_ALLOWED == false` iken `EXIT_EXECUTION` otomatik gönderilmez (`BLOCKED_EXECUTION_MANUAL_REQUIRED`).

```yaml
# EK-F -> sat.trim_limits & cooldown_days (REV-E Taslak — OWNER_APPROVAL_REQUIRED)
sat:
  cooldown_days:
    TRIM_25: 1                              # OWNER_APPROVAL_REQUIRED (1 vs 5 NYSE seansı)
    TRIM_50: 5
    TRIM_75: 5
    EXIT: 10
  trim_limits:
    CUMULATIVE_LOOKBACK_BIZ_DAYS: 5
    MAX_TRIM_25_EVENTS_5D: 2                # OWNER_APPROVAL_REQUIRED
    MAX_CUM_TRIM_25_PCT_5D: 0.50            # OWNER_APPROVAL_REQUIRED
    TRACK_FIELD_NAME: "sum_trim25_qty_5d"
    COUNT_MODE: "DISTINCT_ORDER_INTENT_WITH_NET_FILL"
    COUNT_ONLY_EXECUTED_FILLS: true
    LIMIT_APPLIES_ONLY_TO: ["TRIM_25"]
    ESCALATION_BYPASS_ALLOWED: true         # Risk escalations TRIM_50/75 allowed >50% 5d (OWNER_APPROVAL_REQUIRED)
    HYSTERESIS_ESCALATION_MARGIN_POINTS: 3.0
```

---

### KONU 3 — `AK-02`: İki Aşamalı `PaperTradingGate`, $T_0$ `ATR` Kilidi, `COHORT_CLOSED_100` ve `null -> LOCKED` Kuralları

#### 3.1. Bağlayıcı Temel Çerçeve (`[MEVCUT ORTAK KARAR]`)
1. **`EK-G.4c L8321` İptali:** `1 - Exit_Risk_Score / 200.0` formülü (`ERS >= 65` her satışı `<= 0.675 < 0.70` yaparak kapıyı kilitleyen döngüsel hata) tamamen iptal edilir.
2. **`EK-G.4b L8248` Lock-Out Bug Onarımı:** Bellek içi `n <= 100` (`n=101` kapı kilitleme) hatası kaldırılır; kalıcı SQLite/PostgreSQL `PaperSignalStore` (append-only) üzerinde rolling son `100` `FINALIZED` penceresine geçilir.
3. **`BACKTEST_MIN_PPR` vs `SAT_PCR` İsim Ayrımı:** Backtest metriği **`BACKTEST_MIN_PPR`** (`Profit Protection Ratio`; `BACKTEST_MIN_PCR` deprecated alias), sinyal kalite bileşeni ise **`SAT_PCR`** (`Signal Realized Profit Capture Ratio`) olarak ayrıştırılır.
4. **İstatistiksel & Çeşitlilik Disiplini:** `n >= 75`, `LCB95 >= 0.65` (tek taraflı `%95` block-bootstrap / t alt güven sınırı), `distinct(position_id) >= 20`, `distinct(symbol) >= 10`, advers rejim (`RISK_OFF + HIGH_VOLATILITY + CRISIS_STRESS`) `>= 15` sinyal ve yalnızca aksiyon sinyallerinin (`TRIM_25/50/75/EXIT`) değerlendirilmesi korunur (`HOLD`/`WATCH` girmez).

#### 3.2. Denetim Kapatma Düzeltmeleri (`[YENİ TEKNİK ÖNERİ — REV-E KAPATMA]`)

##### A. İki Ayrık Metrik ve İki Ayrık `AND` Kapısı (`EF` Eksikliği Çözümü)
`EF` gözlenmeyen saf `PAPER` sinyallerini (`0.80` reweight) `EF` gözlenen `SHADOW`/dolumlu sinyallerle (`1.00`) tek ortalamaya katmak farklı varyanslı dağılımları karıştırır ve seçim yanlılığı yaratır. Bu nedenle iki bağımsız metrik ve iki bağımsız `AND` kapısı kurulur:

1. **Kapı A — `SIGNAL_QUALITY_GATE` (`Q_signal` — 4 Bileşen, Toplam = `1.00`, Homojen):**
   $$Q_{\text{signal}, i} = 0.375 \cdot \text{SAT\_PCR}_i + 0.3125 \cdot \text{WF}_i + 0.1875 \cdot \text{DI}_i + 0.125 \cdot \text{RA}_i \in [0, 1]$$
   - Tüm `FINALIZED` sinyallerde homojen hesaplanır; `EF` bu metriğe **hiç girmez**.
   - Eşikler: Son `<= 100` `FINALIZED` (`SIGNAL_QUALITY_WINDOW`) üzerinde `n_finalized >= 75`, `mean(Q_signal) >= 0.70`, `LCB95(Q_signal) >= 0.65`, `mean(DI) >= 0.95` (ağır PIT ihlalinde hard-fail), `mean(RA) >= 0.98`, `mean(WF) >= 0.70`, çeşitlilik (`>=20` pozisyon, `>=10` sembol) ve advers rejim `>=15`.
2. **Kapı B — `EXECUTION_FIDELITY_GATE` (`EF` — Ayrı Metrik ve Ayrı Örneklem):**
   $$EF_i = \operatorname{clip}\!\left(1 - \frac{\max\!\big(0,\; |\text{slippage}_{\text{gerçek}, i}| - c_{\text{budget\_eff}, i}\big)}{c_{\text{budget\_eff}, i}},\; 0,\; 1\right)$$
   - **Uygunluk Kümesi (`ef_eligible == true`):** Yalnızca `FINALIZED` olan **VE** `execution_mode ∈ {"SHADOW", "BROKER_CONNECTED"}` (veya L1/L2 order-book simülatörüyle üretilmiş dolum) altındaki aksiyon sinyalleri (son `<= 100` sinyal). Saf `PAPER` dolumsuz sinyaller bu kümeye girmez (`EF_i = null`, `ef_status = "UNOBSERVED_NO_FILL"`).
   - Saf `PAPER` modda Kapı A `PASS` olsa bile Kapı B **`EXECUTION_FIDELITY_UNVERIFIED`** döner; canlı yetki verilmez!

##### B. Look-Ahead Bias Sıfır ($T_0$-Only `ATR`), `ATR` 2-Aşama Kuralı ve Split vs Temettü Ayrımı
1. **$T_0$ `ATR` Kilidi (Look-Ahead Yasağı):** `SAT_PCR_i` ($T+10$) ve `WF_i` ($T+5$) paydalarında **KESİNLİKLE gelecekteki (`T+5` veya `T+10`) ATR HESAPLANMAZ VE KULLANILMAZ**. Yalnız $T_0$ karar anında `available_at <= T_0` ile bilinen $\text{ATR}_{14, T_0}$ dondurulur.
2. **Split Ölçekleme & Nakit Temettü Ekleme:**
   - $(T_0, T+k]$ ($k \in \{5, 10\}$) aralığındaki hisse bölünme faktörleri çarpımı $S_{T_0 \to T+k} = \prod_{d \in (T_0, T+k]} S_d$ olmak üzere yalnız birim eşitliği için $T_0$ değerleri $T+k$ hisse birimine ölçeklenir:
     $$P_{\text{exec}}^{\text{unit\_at\_}T+k} = \frac{P_{\text{exec}}}{S_{T_0 \to T+k}}, \qquad \text{ATR}_{14, T_0}^{\text{unit\_at\_}T+k} = \frac{\text{ATR}_{14, T_0}}{S_{T_0 \to T+k}}$$
   - Nakit temettüler (`ex_date` $(T_0, T+k]$ içinde) tutma karşı-olgusal değerine eklenir:
     $$P_{\text{hold\_value}, T+k} = P_{\text{close}, T+k} + \sum_{d \in (T_0, T+k]} \frac{\text{div\_cash}_d}{\prod_{m \in (d, T+k]} S_m}$$
3. **`ATR` Sıfır/Eksik vs Stabilite Tabanı (2 Aşama):**
   - *Aşama 1:* `ATR_{14, T_0}` `None`, `NaN`, `Inf` veya `<= 0.0` ise **taban ikamesi YAPILMAZ** → doğrudan **`VOIDED_DATA_ERROR`** (`ATR_INVALID_OR_ZERO`).
   - *Aşama 2:* Yalnız `ATR_{14, T_0} > 0` için mikro volatilite payda patlamasını sınırlamak amacıyla:
     $$\text{atr\_eff}_{T_0 \mid T+k} = \max\!\left(\text{ATR}_{14, T_0}^{\text{unit\_at\_}T+k},\;\; 0.002 \times P_{\text{exec}}^{\text{unit\_at\_}T+k}\right)$$
4. **Bileşik `SAT_PCR_i` ve `WF_i` Formülleri:**
   $$\text{SAT\_PCR}_i = \operatorname{clip}\!\left(0.5 + 0.5 \cdot \frac{P_{\text{exec}}^{\text{unit\_at\_}T+10} - P_{\text{hold\_value}, T+10}}{2.0 \cdot \text{atr\_eff}_{T_0 \mid T+10}},\; 0,\; 1\right)$$
   $$\text{WF}_i = \begin{cases} 0.0, & \text{eğer } P_{\text{hold\_value}, T+5} > P_{\text{exec}}^{\text{unit\_at\_}T+5} + 1.0 \cdot \text{atr\_eff}_{T_0 \mid T+5} \;\land\; \text{Exit\_Risk}_{T+5} < 50 \\ 1.0, & \text{aksi hâlde} \end{cases}$$

##### C. Tek Kanonik `c_budget_eff` (`USD/pay`) Formülü
- `SLIPPAGE_BP = 0.0005` ($5\text{ bp} = 5 \times 10^{-4}$, `EK-F L6538`, boyutsuz oran).
- `P_ref > 0` (`USD/pay`), `Spread_usd >= 0` (`Ask - Bid`, `USD/pay`), `commission_usd >= 0` (`USD/pay`):
  $$c_{\text{budget\_raw}} = \frac{\text{Spread}_{\text{usd}}}{2} + (\text{SLIPPAGE\_BP} \times P_{\text{ref}}) + \text{commission}_{\text{usd}} \quad [\text{USD/pay}]$$
  $$c_{\text{budget\_eff}} = \max\!\big(c_{\text{budget\_raw}},\; \text{SLIPPAGE\_BP} \times P_{\text{ref}},\; 0.0001\big) \quad [\text{USD/pay}]$$
  *(Birim doğrulaması: pay `|P_fill - P_ref|` ve payda `c_budget_eff` ikisi de `[USD/pay]` → oran boyutsuz.)*

##### D. Sayısal Doğrulama Örnekleri (`AK-02`)
1. **Hem `2:1` Split Hem `$2.00` Nakit Temettü + `Q_signal` + `EF`:**
   - $T_0$: `P_exec = $200.00`, `ATR_{14, T_0} = $4.00`. `[T_0, T+10]` içinde `2:1` split ($S = 2.0$), ardından `$2.00` nakit temettü `ex_date`; $T+10$ kapanışı `P_close,T+10 = $96.00`.
   - Split birim ölçekleme: `P_exec_unit = 200 / 2.0 = $100.00`, `ATR_unit = 4.00 / 2.0 = $2.00`, `atr_eff_{T_0|T+10} = max(2.00, 0.002 * 100.00) = $2.00`.
   - Temettü ekleme: `P_hold_value,T+10 = 96.00 + 2.00 = $98.00`.
   - `SAT_PCR_i = clip(0.5 + 0.5 * (100.00 - 98.00) / (2 * 2.00), 0, 1) = 0.7500`.
   - `WF_i = 1.0`, `DI_i = 1.0`, `RA_i = 1.0` → **`Q_signal,i = 0.375(0.75) + 0.3125(1.0) + 0.1875(1.0) + 0.125(1.0) = 0.90625`**.
   - Ayrı `EF` hesabı (`P_ref = $100`, `Spread = $0.04`, `comm = $0.005`, `P_fill = $99.91`): `c_budget_eff = 0.02 + 0.05 + 0.005 = $0.0750/pay`, `|slippage| = $0.0900`, **`EF_i = 1 - (0.0900 - 0.0750)/0.0750 = 0.8000`**.
2. **`ATR = 0` vs Mikro Pozitif `ATR`:**
   - `ATR_{14, T_0} = 0.0` → Aşama 1 reddi: `VOIDED_DATA_ERROR`.
   - `P_exec = $100`, `ATR_{14, T_0} = $0.05 > 0`, `P_hold_t10 = $99.60` → `atr_eff = max(0.05, 0.20) = $0.20` → `SAT_PCR = clip(0.5 + 0.5 * 0.40 / 0.40, 0, 1) = 1.00`.

##### E. `T+5` / `T+10` Yaşam Döngüsü, `COHORT_CLOSED_100`, Onaysız `null` Kilidi & Tekilleştirilmiş `EF` Hata Oranı
1. **Ufuk Durumları:**
   - `PENDING`: $T_0 \le t < T+10$ (`T+5` barı gelince `WF_i` ara sonucu yazılır ama sinyal `PENDING` kalır, ortalamalara girmez).
   - `FINALIZED`: Hem `T+5` hem `T+10` NYSE barı `VALID` + `available_at <= eval_now` + karantinasız VE `ATR_{14,T_0} > 0`.
   - `VOIDED_DATA_ERROR`: `ATR_{14,T_0} <= 0/None`, `[T_0, T+10]` çözülmemiş glitch, veya `T+5` barının `T+8` / `T+10` barının `T+15` NYSE iş gününe kadar gelmemesi (`TIMEOUT`).
   - `CANCELLED_DUPLICATE`: Aynı `signal_id` tekrarı; sayıma hiç girmez.
2. **İki Ayrık Pencere & `COHORT_CLOSED_100` Min. Örneklem:**
   - **Pencere A (`SIGNAL_QUALITY_WINDOW`):** Son `<= 100` `FINALIZED` benzersiz sinyal (`>= 75`).
   - **Pencere B (`COHORT_CLOSED_100`):** Son `<= 100` **kapanmış** karar (`status ∈ {FINALIZED, VOIDED_DATA_ERROR}`, `PENDING` ve `CANCELLED_DUPLICATE` hariç; `N_closed_cohort = N_finalized_in_cohort + N_voided_in_cohort`).
   - `voided_ratio = N_voided_in_cohort / N_closed_cohort` (`<= 0.05`). Ancak `N_closed_cohort < PAPER_MIN_CLOSED_FOR_VOID_CHECK` (aday öneri `75`) iken `0/8 = 0` bile olsa **geçmez** (`INSUFFICIENT_CLOSED_SAMPLE`). İki pencere ayrı raporlanır.
3. **Onaysız `null` Eşiklerin Kesin Çalışma Davranışı (`LOCKED`):**
   - `EK-F` altında `null` bırakılan tüm eşikler (`PAPER_MIN_CLOSED_FOR_VOID_CHECK`, `PAPER_MIN_EF_OBSERVED_SIGNALS`, `PAPER_MIN_AVG_EF`, `PAPER_MIN_LCB95_EF`) **`OWNER_APPROVAL_PENDING`** statüsündedir:
     ```python
     if cfg.PAPER_MIN_CLOSED_FOR_VOID_CHECK is None:
         return GateResult(passed=False, status="LOCKED", reason="OWNER_APPROVAL_PENDING:PAPER_MIN_CLOSED_FOR_VOID_CHECK")
     if any(x is None for x in (cfg.PAPER_MIN_EF_OBSERVED_SIGNALS, cfg.PAPER_MIN_AVG_EF, cfg.PAPER_MIN_LCB95_EF)):
         return GateResult(passed=False, status="LOCKED", reason="OWNER_APPROVAL_PENDING:EXECUTION_FIDELITY_THRESHOLDS")
     ```
   - **Mutlak Yasak:** Yazılım `null` yerine dokümandaki aday sayıları (`75`, `30`, `0.70`, `0.60`) fallback kullanamaz ve `n < null` karşılaştırması yapamaz!
4. **Tekilleştirilmiş `ef_data_error_ratio` Standardı:**
   - `ef_eligible == true` (`<= 100` kayıt) kümesinde `fill_price`, `P_ref`, `Spread_usd` veya `commission_usd` eksik/bozuksa sahte varsayılan konmaz (`EF_DATA_MISSING_ERROR` olarak `n_ef_data_error`'a sayılır).
   - $N_{\text{ef\_total}} = n_{\text{ef\_valid}} + n_{\text{ef\_data\_error}}$, $\text{ef\_data\_error\_ratio} = n_{\text{ef\_data\_error}} / N_{\text{ef\_total}}$ ($N_{\text{ef\_total}} > 0$ ise).
   - Eşikler onaylıyken (`not None`): `N_ef_total == 0` → `EXECUTION_FIDELITY_UNVERIFIED`; `0 < N_ef_total < PAPER_MIN_EF_OBSERVED_SIGNALS` → `EXECUTION_FIDELITY_INSUFFICIENT_SAMPLE` (oran yalnızca telemetridir, geçer sayılmaz); `N_ef_total >= PAPER_MIN_EF_OBSERVED_SIGNALS` → `ef_data_error_ratio > 0.05` ise `EF_DATA_INTEGRITY_FAILED`, aksi hâlde `n_ef_valid`, `mean(EF)` ve `LCB95(EF)` eşikleri kontrol edilir.

#### 3.3. Şartnameye Doğrudan Aktarılacak Hazır Metin (`Bölüm 85.1`) ve `EK-F` YAML
> **Bölüm 85.1 — İki Aşamalı `PaperTradingGate`, $T_0$ `ATR` Kilidi, `COHORT_CLOSED_100` ve `null -> LOCKED` Sözleşmesi (REV-E Taslak):**
> `PaperSignalStore` yalnız `TRIM_25/50/75` ve `EXIT` aksiyon sinyallerini append-only saklar (`BACKTEST_MIN_PPR` vs `SAT_PCR` ayrıdır). Ölçüm iki ayrık kapıya bölünür (`AND`):
> 1. **Sinyal Kalitesi (`SIGNAL_QUALITY_GATE`):** `Q_signal,i = 0.375*SAT_PCR_i + 0.3125*WF_i + 0.1875*DI_i + 0.125*RA_i`. Paydalarda yalnız $T_0$'da bilinen `ATR_{14,T_0}` kullanılır (gelecek ATR yasak; `<=0/None` → `VOIDED_DATA_ERROR`, `>0` → `max(ATR_unit, 0.002*P_exec_unit)`). Split oranı $T_0$ fiyat/ATR'sini böler; nakit temettüler `P_hold_value,T+k`'ya eklenir. `T+5` geldikten sonra dahi `T+10` gelene dek sinyal `PENDING` kalır; `T+8` (`T+5` için) / `T+15` (`T+10` için) aşılırsa `VOIDED_DATA_ERROR` olur. `SIGNAL_QUALITY_WINDOW` (son `<= 100` `FINALIZED`) içinde `N_finalized >= 75`, `mean(Q_signal) >= 0.70`, `LCB95 >= 0.65`, `mean(DI) >= 0.95`, `mean(RA) >= 0.98`, `mean(WF) >= 0.70`, `distinct(position_id) >= 20`, `distinct(symbol) >= 10` ve advers rejim `>= 15` şarttır.
> 2. **Kapanmış Kohort (`COHORT_CLOSED_100`):** Son `<= 100` kapanmış karar (`FINALIZED + VOIDED_DATA_ERROR`, `PENDING` ve `CANCELLED_DUPLICATE` hariç) ayrı penceredir; `N_closed_cohort >= PAPER_MIN_CLOSED_FOR_VOID_CHECK` (`null -> LOCKED`) ve `voided_ratio = N_voided / N_closed_cohort <= 0.05` aranır.
> 3. **Yürütme Sadakati (`EXECUTION_FIDELITY_GATE`):** Yalnız `ef_eligible == true` (`FINALIZED` + `SHADOW`/`BROKER_CONNECTED`/L1-L2 dolumlu, `<= 100`) kayıtlar üzerinde `c_budget_eff = max(Spread_usd/2 + 0.0005*P_ref + comm_usd, 0.0005*P_ref, 0.0001)` [`USD/pay`] ile ölçülür. Eksik dolum verisine sahte varsayılan konmaz (`EF_DATA_MISSING_ERROR`); `ef_data_error_ratio = n_ef_data_error / (n_ef_valid + n_ef_data_error)` tek formüldür. `EK-F` eşikleri `null` iken yazılım önerilen sayıları kullanamaz ve ilgili kapı doğrudan **`LOCKED (OWNER_APPROVAL_PENDING)`** döner; saf `PAPER` modunda `n_ef == 0` → `EXECUTION_FIDELITY_UNVERIFIED`.

```yaml
# EK-F -> rollout_gates.paper_gate_quality (REV-E Taslak — Onaysız Eşikler null/LOCKED)
rollout_gates:
  BACKTEST_MIN_PPR: 0.60                    # Eski BACKTEST_MIN_PCR yerine kanonik ad
  paper_gate_quality:
    NULL_THRESHOLD_POLICY: "LOCKED_OWNER_APPROVAL_PENDING_NO_DEFAULT"
    SIGNAL_QUALITY_WINDOW_SIZE: 100
    CLOSED_COHORT_WINDOW_SIZE: 100
    MIN_FINALIZED_SIGNALS: 75
    PAPER_MIN_CLOSED_FOR_VOID_CHECK: null   # OWNER_APPROVAL_REQUIRED (Aday: 75; null iken kapı LOCKED)
    MAX_VOID_DATA_RATIO: 0.05
    MIN_AVG_Q_SIGNAL: 0.70                  # OWNER_APPROVAL_REQUIRED
    MIN_LCB95_Q_SIGNAL: 0.65                # OWNER_APPROVAL_REQUIRED
    MIN_MEAN_DI: 0.95
    MIN_MEAN_RA: 0.98
    MIN_MEAN_WF: 0.70
    MIN_DISTINCT_POSITIONS: 20
    MIN_DISTINCT_SYMBOLS: 10
    MIN_ADVERSE_REGIME_SIGNALS: 15
    SLIPPAGE_BP: 0.0005                     # 5 bp = 0.0005 (USD/pay bütçe bileşeni)
    PAPER_MIN_EF_OBSERVED_SIGNALS: null     # OWNER_APPROVAL_REQUIRED (Aday: 30; >0 zorunlu; null iken LOCKED)
    PAPER_MIN_AVG_EF: null                  # OWNER_APPROVAL_REQUIRED (Aday: 0.70; null iken LOCKED)
    PAPER_MIN_LCB95_EF: null                # OWNER_APPROVAL_REQUIRED (Aday: 0.60; null iken LOCKED)
    MAX_EF_DATA_ERROR_RATIO: 0.05
```

---

### KONU 4 — `AK-05`: 3 Katmanlı Şema, Histerezis Çevrimi, NYSE Takvimi, `null` Davranışı ve Sahte Fallback Temizliği

#### 4.1. Bağlayıcı Temel Çerçeve (`[MEVCUT ORTAK KARAR]`)
1. **3 Katmanlı Kanonik `schemas/` Sözleşmesi (`AK-05-S1`):**
   - `PositionState` (`36` kalıcı alan): `80A.1` `33` alan + `last_exit_risk_score` (`REAL`) + `active_score_band` (`TEXT`) + `last_trim_trigger_score` (`REAL | NULL`) *(türetilmiş `r_t_current`, `unrealized_pnl_usd` DB kolon tekrarı yerine view/API katmanında hesaplanır)*.
   - `SatDecision` (`31` alan): `77A` JSON `29` alan + `last_exit_risk_score` + `active_score_band`.
   - `SatAuditEvent` (`34` zorunlu alan): `EK-F L6818–6852` + `prev_event_hash` + `event_hash` append-only hash zinciri.
2. **Doğru Schmitt Histerezis Yönü ve Sayısal Dizi:**
   - Bant alt sınırları `T_low`: `WATCH: 50`, `TRIM_25: 65`, `TRIM_50: 75`, `TRIM_75: 85`, `EXIT: 92`. Yukarı geçiş anlıktır; aşağı geçiş **`Exit_Risk_Score < T_low(active_score_band) - 3.0`** ile yapılır (`T_low + 3` kesinlikle yanlıştır).
   - *Sayısal Dizi (`TRIM_25`, `T_low = 65`, çıkış eşiği `62.0`):* `Bar 1: 70 -> TRIM_25`; `Bar 2: 64 >= 62 -> TRIM_25 korunur`; `Bar 3: 62.5 >= 62 -> TRIM_25 korunur`; `Bar 4: 61.5 < 62 -> WATCH` bandına düşer. Sert kesiciler (`Hard Stop`, `LATCHED`, `Thesis Collapse`, `Earnings Gap`, `Collar >= 2`) histerezisten tamamen muaftır.
3. **`PYRAMID_CANDIDATE -> HOLD`:** `ENABLE_PYRAMIDING: false` eklenir; açık pozisyonda `BUY_CANDIDATE`/`PYRAMID_CANDIDATE` döndürmek yasaktır, sonuç **`HOLD`**dur.
4. **Sahte Sabit & Fallback Temizliği:** `1.15` (`target_price` fallback), `0.015` (`median_spread_20d` fallback), `50_000_000` (`adv_20` fallback) ve `100 - exit_risk * 0.5` sahte güven skoru kaldırılır (`OOS < 200` iken `confidence_score = null`, `INSUFFICIENT_SAT_CALIBRATION_DATA`; eksik hedef/likiditede `FR_SKIPPED_TARGET_MISSING` / `LIQUIDITY_DATA_MISSING`). `0.999` → `EK-F: STOP_STRUCT_CLOSE_CAP_MULT: 0.999`.
5. **`Entry_RR_Net` vs `Forward_RR_Net`:** `Entry_RR_Net` yalnız yeni AL girişi içindir; `Forward_RR_Net` açık pozisyon/rotasyon değerlendirmesidir. `effective_rr_min = 1.5` eşiği açık pozisyondaki risk azaltıcı `TRIM`/`EXIT`/`Hard Stop` kararlarını **asla** engellemez.

#### 4.2. Denetim Kapatma Düzeltmeleri (`[YENİ TEKNİK ÖNERİ — REV-E KAPATMA]`)

##### A. Dürüst `1` vs `2` `1D_NYSE_EOD` Bar Karşılaştırması
- `HYSTERESIS_DEESCALATE_CONFIRM_CYCLES = 1` değeri **gerçek bir "ardışık doğrulama" (zamansal onay) SAĞLAMAZ**; yalnızca **`3.0` puanlık genlik histerezisidir (`T_low - 3.0`)**. Gerçek zamansal ardışık doğrulama ancak `>= 2` EOD bar ile elde edilir.

| Özellik | `1` EOD Bar *(Teknik Öneri)* | `2` Ardışık EOD Bar *(Owner Opsiyonu)* |
|---|---|---|
| **Koruma Mekanizması** | Yalnız genlik Schmitt (`T_low - 3.0`); zamansal doğrulama yok | Genlik (`T_low - 3.0`) **+** `2` günlük ardışık zamansal doğrulama |
| **Tek Günlük Gürültü (Whipsaw) Riski** | Tek günlük geri çekilmede bant `1` gün erken düşebilir *(ancak tekrar trim `TRIM_25` cooldown + `5g` limitiyle korunur)* | Tek günlük sahte düşüşü filtreler; bant değişimi whipsaw'unu azaltır |
| **Stop-Out / Aşırı Sıkma Riski** | **Düşük:** Risk normalleştiğinde `WATCH` modundaki `0.80 * M` daraltılmış stopu hemen gevşer | **Daha Yüksek:** Risk düştüğü halde pozisyon `1` ekstra NYSE günü daha `0.80 * M` sıkı stopta kalır; normal volatilitede stop-out ihtimali artar |

##### B. Üçlü Onay Statüsü & YAML `null` Çalışma Davranışı
- **Teknik Öneri:** `HYSTERESIS_DEESCALATE_CONFIRM_CYCLES = 1` (`1D_NYSE_EOD`).
- **Onaylanmış Ürün Kararı:** **Henüz yok (`null` — `OWNER_APPROVAL_REQUIRED`).**
- **Çalışma Zamanı `null` Davranışı (`4` Zorunlu Kural):**
  1. **`null == OWNER_APPROVAL_PENDING`:** Yazılım `null` değerini kesinlikle `0`, `1` veya `2`'ye dönüştürmez (`int(val or 1)` yasak).
  2. **Yeni Çevrim Mantığı Pasif:** `1` veya `2` `1D_NYSE_EOD` sayacı devreye alınmaz.
  3. **Mevcut `REV-D` Koruması:** `SellEngine.evaluate` mevcut `REV-D` davranışını (`77A Adım 9 L4174`, `EK-G.3`) korur ve karar kaydına `hysteresis_mode = "REV_D_LEGACY_PENDING_OWNER_DECISION"` yazar.
  4. **Katı Doğrulama:** `validate_config()` yalnızca `{None, 1, 2}` kabul eder; geçersiz değerde açılışta `ConfigValidationError` fırlatır.

##### C. NYSE Tatil ve Erken Kapanış Takvimi Bağı
- Sabit `16:00 ET` varsayımı kaldırılır. Değerlendirme (onay sonrası aktifleştiğinde) yalnızca **`nyse_calendar.is_official_close(bar_ts_utc)`** doğrulamasıyla (normal günlerde `16:00 ET`, resmî erken kapanışlarda `13:00 ET`, tatillerde çalışmaz) ve `trading_date > pos.last_hysteresis_eval_date` tekilliğiyle günde en fazla `1` kez işlenir. Gün içi tikler sayacı artırmaz.

#### 4.3. Şartnameye Doğrudan Aktarılacak Hazır Metin (`Bölüm 76.11.2`, `77A Adım 9`, `80A.1`) ve `EK-F` YAML
> **Bölüm 76.11.2 / 77A Adım 9 — Histerezis `null` Kilidi, NYSE Takvim Bağı ve Çevrim Seçenekleri (REV-E Taslak):**
> 1. **Kapsam & Şema:** `PositionState (36)`, `SatDecision (31)` ve `SatAuditEvent (34)` tek `schemas/` sözleşmesinde korunur; `ENABLE_PYRAMIDING: false` iken açık pozisyona `BUY/PYRAMID` üretilmez (`HOLD`); sahte `1.15`/`0.015`/`50M` fallback'leri ve `OOS < 200` iken `confidence_score` kaldırılır (`null`).
> 2. **NYSE Takvim Bağı & Yön:** Aşağı yönlü Schmitt eşiği `Exit_Risk_Score < T_low(active_score_band) - 3.0` olup yukarı geçiş anlıktır ve sert kesiciler histerezisten muaftır. Sayaç/bant değerlendirmesi sabit saate değil `nyse_calendar.is_official_close` (`16:00 ET` veya `13:00 ET` erken kapanış; tatiller hariç) ve `trading_date > pos.last_hysteresis_eval_date` tekilliğine bağlıdır.
> 3. **Çevrim Onayı & `null` Kuralı:** Teknik öneri `1` `1D_NYSE_EOD` barıdır (yalnız genlik histerezisi `T_low - 3.0`, ardışık doğrulama yok); alternatif `2` ardışık `1D_NYSE_EOD` barıdır (`OWNER_APPROVAL_REQUIRED`). `HYSTERESIS_DEESCALATE_CONFIRM_CYCLES is None` iken durum `OWNER_APPROVAL_PENDING` kabul edilir; sistem `null`'ı `1`'e çevirmez ve mevcut `REV-D` davranışını (`hysteresis_mode = "REV_D_LEGACY_PENDING_OWNER_DECISION"`) korur.

```yaml
# EK-F -> sat.exit_risk_score & stop_rules (REV-E Taslak)
sat:
  stop_rules:
    STOP_STRUCT_CLOSE_CAP_MULT: 0.999       # OWNER_APPROVAL_REQUIRED (EK-G.3 L7924 sabitinden)
  exit_risk_score:
    HOLD_MAX_EXCLUSIVE: 50
    WATCH_THRESHOLD: 50
    TRIM_25_THRESHOLD: 65
    TRIM_50_THRESHOLD: 75
    TRIM_75_THRESHOLD: 85
    EXIT_THRESHOLD: 92
    HYSTERESIS_BAND_POINTS: 3.0
    HYSTERESIS_TIMEFRAME: "1D_NYSE_EOD"
    HYSTERESIS_CALENDAR: "NYSE_OFFICIAL_SESSION_CLOSE"
    HYSTERESIS_INTRADAY_UPDATES_COUNTER: false
    HYSTERESIS_DEESCALATE_CONFIRM_CYCLES: null   # OWNER_APPROVAL_REQUIRED (Öneri: 1; alt: 2; null iken REV-D legacy)
```

---

### KONU 5 — `AK-01`: Yetki Mimarisi, HSM Doğrulaması, `1/3` Anti-Sabotaj, `Custodian_Master_Roster` Güven Kökü ve Yaşam Döngüsü

#### 5.1. Bağlayıcı Temel Çerçeve (`[MEVCUT ORTAK KARAR]`)
1. **Mimari:** `Statik YAML Kilidi (GitOps) AND Runtime AuthorizationService` (ikisi birden).
2. **Kriptografi:** `Ed25519` (`RFC 8032`) + `RFC 8785` (`JCS` kanonik JSON serileştirme). Komite onaylarında simetrik `HMAC` **yasaktır** (inkâr edilemezlik sağlamaz). `len(sig) >= 16` vb. sahte kontroller tamamen yasaktır.
3. **6 Zorunlu `AND` Önkoşulu (`fail-closed`):** (1) Statik `LIVE_EXECUTION_ALLOWED == true` (yalnız imzalı Git PR ile; **şu an `false` kilitli**), (2) `PaperTradingGate` geçerli (`PASS` + `gate_report_sha256`), (3) `2/3` farklı `key_id` ile Ed25519+JCS imza, (4) `config_hash` birebir eşleşmesi, (5) `issued_at <= now_utc <= expires_at` + tekil `UUIDv4 nonce` (`used_nonces` UNIQUE), (6) `KillSwitch == "NORMAL"` VE `CashLedger.shortfall == false`. Saat kayması (`NTP drift`), DB hatası, uyuşmazlıkta istisnasız **`DENY (LIVE = false)`**.
4. **TTL & Rotasyon Standartları:** `APPROVAL_CONSUME_TTL_HOURS = 24` (`Approval_TTL`, `issued_at_utc`'den itibaren kesin `24` saat), `EXECUTION_SESSION_MAX_NYSE_SESSIONS = 5` (`Session_TTL`), `OVERRIDE_TTL_HOURS = 4`, `SHORTFALL_RESOLVE_TTL_HOURS = 1`, `KEY_ROTATION_MAX_DAYS = 180` (`NIST SP 800-57`). `Kill Switch != NORMAL` olduğunda aktif oturum anında `REVOKED` olur.

#### 5.2. Denetim Kapatma Düzeltmeleri (`[YENİ TEKNİK ÖNERİ — REV-E KAPATMA]`)

##### A. HSM/KMS Ed25519 Desteği Doğrulaması ve Güvenlik Kilidi Korunumu
- Pek çok kurumsal HSM/KMS profili varsayılan olarak yalnız RSA/ECDSA destekler, **RFC 8032 Ed25519** desteklemeyebilir. Bu nedenle `TIER_1_HSM_OR_KMS` veya `TIER_2_HARDWARE_TOKEN` üretime alınmadan önce seçilen donanım/KMS modülünün **yerel Ed25519 imza üretimi** yeteneğinin teknik olarak test edilip belgelenmesi (`HSM_ED25519_CAPABILITY_VERIFIED: true`) şarttır (`false` iken canlı yetki kapalı kalır).
- Bu şartname ve `REV-E` hazırlık dokümanı boyunca **`LIVE_EXECUTION_ALLOWED: false` ve tüm 8 kilit mutlak olarak korunur**; yeniden yetkilendirme kurallarında `LIVE_EXECUTION_ALLOWED == true` ifadesi kullanılmaz.

##### B. `1/3` Acil İptal Anti-Sabotaj / Anti-Flapping Kalkanı
- **Risk:** Tek rol (`1/3`) canlı oturumu kapatabildiğinden hatalı/kötü niyetli DoS riski taşır.
- **Kalkan:**
  1. `REVOKE_SESSION` komutu da `Ed25519 + RFC 8785 JCS` imzalı, `UUIDv4 nonce`'lu, zorunlu `revoke_reason_code ∈ ENUM` + `justification_sha256` alanlı olmak ve append-only `audit_trail`'e yazılmak zorundadır (anonim iptal yok).
  2. `1/3` iptal yalnızca canlı yeni emir/otomatik yürütmeyi durdurur (`LIVE = false`); SAT koruyucu risk izlemesi ve `MANUAL_PORTFOLIO` öneri üretimi kesilmez.
  3. Aynı `key_id` **`7` NYSE iş günü içinde `>= 2` kez** iptal tetikler ve diğer `2/3` rol bunu imzalı **`FALSE_REVOKE_DISPUTE`** tutanağıyla temelsiz bulursa, **`2/3` `KEY_SUSPENSION_OR_ROTATION`** prosedürüyle o anahtar askıya alınır / değiştirilir.
  4. **Yeniden Yetkilendirme:** `1/3` iptal sonrası tek imza ile oturum açılmaz; iptal sebebinin kapandığına dair taze `gate_report_sha256`, güncel `config_hash`, yeni `UUIDv4 nonce`, **`Approval_TTL = 24 saat`** ve **`2/3` Ed25519 komite mutabakatı** şarttır.

##### C. `Custodian_Master_Roster` Sahipliği, Güven Kökü (`Genesis_Roster_v1`) ve 2 Kanallı OOB + `PoP`
1. **Kimlik Kaynağı (`Custodian_Master_Roster`):** Git deposu dışındaki korumalı/imzalı sicildir (`{custodian_id, assigned_role, oob_channel_1_video_ref, oob_channel_2_verified_contact, legal_identity_hash, status == "ACTIVE"}`). Sicilde eşleşmeyen `custodian_ref` reddedilir. Gerçek kişi/kurum adları şartnamede uydurulmaz.
2. **Güven Kökü (`Trust Root — Genesis_Roster_v1`):** Kuruluş töreninde **`3/3` kurucu rol sahibinin (Proje Sahibi + Baş Risk Sorumlusu + Sistem Mimarı) ortak çevrimdışı kök imzası** ve varsa yasal/kurumsal halefiyet (`Designated_Succession_Authority` / `Designated_Succession_Root_Pubkey`) ile mühürlenir (`roster_root_sha256`). Sonraki her sicil değişikliği bu kök zincirine dayanmak zorundadır.
3. **Solo-Operatör Gerçekliği Uyarısı (`OWNER_APPROVAL_REQUIRED`):** Tek kişi tarafından işletilen yapıda `3` ayrı gerçek sorumlu (`DISTINCT_CUSTODIAN_ENFORCED: true`) atanmadan `2/2` veya `2/3` gerçek çoklu onay güvencesi oluşmaz; bu durum Proje Sahibi kararı gerektirir.
4. **2 Bağımsız Out-of-Band (OOB) Kanalı & `Proof of Possession (PoP)`:**
   - **Kanal 1 (Senkron Canlı):** Kalan `2` aktif rol sahibiyle canlı görüntülü/yüz yüze görüşmede görsel kimlik teyidi + yeni `pubkey_sha256` sesli/görsel karşılaştırması.
   - **Kanal 2 (Kayıtlı İkincil Kanal):** `Custodian_Master_Roster`'da önceden kayıtlı kurumsal e-posta/donanım 2FA/telefon üzerinden onay kodu teyidi.
   - **`PoP` (Mevcut Kişi Eski Anahtara Erişemiyorsa):** Yeni anahtar onaylı donanımda üretilir; yeni özel anahtarla tek kullanımlık meydan okuma (`{challenge_nonce, role, custodian_ref, new_pubkey_hex, issued_at_utc}`) imzalanır. Kalan `2/2` rol hem `PoP` imzasını hem `2` OOB kanalını doğrulamadan `key_registry`'ye yazamaz.

##### D. 6 Senaryolu Tam Anahtar & Sorumlu Yaşam Döngüsü Matrisi (`AK-01`)

| # | Senaryo | Kriter / Durum | Oturum & Kill Switch Etkisi | CRL / Sicil & `PoP` / OOB Şartları | Yenileme / Devir Yetkisi & Deadlock Kilidi |
|---|---|---|---|---|---|
| **1** | **`KEY_ROTATION`** | Planlı bakım (`<= 180 gün`, NIST SP 800-57) | Oturumu zorunlu kesmez (bakım penceresinde yenilenir); `KS = NORMAL` | Eski anahtar `DEACTIVATED` (`VERIFY_ONLY` audit arşivinde); sicil aynı | Eski/yeni pubkey + **`2/3` quorum** Ed25519 onayı |
| **2** | **`KEY_LOST_CUSTODIAN_PRESENT`** | Cihaz/anahtar kayıp; sahibi sağ ve erişilebilir (sızıntı kanıtı yok) | Aktif oturum derhal `REVOKED`; `Kill Switch = RESTRICTED` | Kayıp `key_id` kalıcı **`REVOKED_LOST`** CRL'ye eklenir; aynı kişi yeni **`PoP`** + **`2` OOB kanal** doğrular; sicil değişmez | Kalan **`2/2` aktif rolün** ortak Ed25519 imzası (`< 2` aktif anahtar varsa `EMERGENCY_KEY_CEREMONY_REQUIRED`) |
| **3** | **`CUSTODIAN_TEMP_UNAVAILABLE`** | Hastalık/izin vb. geçici ulaşılamama | Anahtar kayıp/kompromize değildir; mevcut kuralla `2/3` çalışabilir | CRL'ye alınmaz; **zorla yeni kişi atanmaz** | `2/3` quorum sağlanamıyorsa sistem **`fail-closed`** kalır (`LIVE = false`) |
| **4** | **`ROLE_TRANSFER_OR_SUCCESSION`** | Vefat, kalıcı iş göremezlik veya görevden ayrılma (eski kişiden `PoP` alınamıyor) | Aktif oturum derhal `REVOKED`; `KS = RESTRICTED` | **Eski kişiden `PoP` aranmaz!** Eski `key_id` ve `custodian_id` derhal **`REVOKED_DEPARTED`**; yeni kişi kendi **`PoP` + `2` OOB**'sini tamamlar | `Custodian_Master_Roster`: **kalan `2/2` imza + `ROLE_OWNER` / resmî yasal-kurumsal devir belgesi** ile güncellenir; ardından kalan `2/2` ile yeni `key_id` açılır |
| **5** | **`OWNER_UNAVAILABLE_OR_DEPARTED`** | Proje Sahibi (`ROLE_OWNER`) kalıcı olarak kayıp/vefat/ayrılmış | Aktif oturum `REVOKED`; sistem **`EMERGENCY_OWNER_SUCCESSION_LOCK`** kilidine geçer | Kalan `2/2` (`RISK_OFFICER + SYS_ARCH`) **tek başına yeni `ROLE_OWNER` atayamaz ve sicili değiştiremez!** | Yalnız `Genesis_Roster_v1` belgesindeki **`Designated_Succession_Authority`** halefiyet kökü + kalan `2/2` **`EMERGENCY_KEY_CEREMONY`** ile açılabilir; yoksa kalıcı `MANUAL_READONLY / EXIT_ONLY` |
| **6** | **`KEY_COMPROMISED`** | Sızıntı şüphesi / anahtar ele geçirilmesi (**Kritik Acil**) | Aktif oturum derhal `REVOKED`; **`Kill Switch = LATCHED`** | `key_id` kalıcı **`COMPROMISED`** CRL'ye yazılır; o anahtarın **tüm aktif/tüketilmemiş nonce ve onayları geçersiz** sayılır; adli audit incelemesi | Kalan **`2/2`** + bağımsız güvenlik incelemesi (`>= 2` anahtar kayıp/kompromizede `EMERGENCY_KEY_CEREMONY_REQUIRED`) |

#### 5.3. Şartnameye Doğrudan Aktarılacak Hazır Metin (`Bölüm 76.11.0`, `76.12`) ve Tam `EK-F` YAML
> **Bölüm 76.11.0 / 76.12 — Yetki Mimarisi, Sicil Güven Kökü, `1/3` İptal Kalkanı ve Rol Devri (REV-E Taslak):**
> 1. **Değişmez Güvenlik ve Faz Kilitleri:** `LIVE_EXECUTION_ALLOWED: false`, `AUTO_EXECUTE_DEFAULT: false`, `PHASE_1_CORE_ONLY: true`, `ENABLE_PYRAMIDING: false`, `ENABLE_ASYMMETRIC_TPSL: false`, `ENABLE_CAPITAL_ROTATION: false`, `ENABLE_S_VOLUME_INST: false`, `ENABLE_S_VALUATION: false` kilitlerinin tümü bu sürüm boyunca kapalı korunur.
> 2. **Hibrit `AND` & PKI:** `Statik YAML AND Runtime AuthorizationService`; `Ed25519 (RFC 8032)` + `RFC 8785 JCS` (komite onayında `HMAC` yasak); `6` `AND` kapısı (`fail-closed`); `APPROVAL_CONSUME_TTL_HOURS = 24`, `EXECUTION_SESSION_MAX_NYSE_SESSIONS = 5`, `OVERRIDE_TTL_HOURS = 4`, `SHORTFALL_RESOLVE_TTL_HOURS = 1`, `KEY_ROTATION_MAX_DAYS = 180`. Seçilecek `KEY_STORAGE_TIER` (`HSM/KMS` veya donanım token) ortamının yerel RFC 8032 Ed25519 imza desteği teknik olarak test edilip doğrulanmadan (`HSM_ED25519_CAPABILITY_VERIFIED: true`) kullanılamaz.
> 3. **Sicil Güven Kökü & `1/3` İptal:** Git dışındaki `Custodian_Master_Roster`, kuruluşta `3/3` çevrimdışı kök imza (`Genesis_Roster_v1`) ve varsa `Designated_Succession_Authority` halefiyet kökü ile mühürlenir (`DISTINCT_CUSTODIAN_ENFORCED: true`). `1/3` `REVOKE_SESSION` Ed25519+JCS+nonce+`reason_code`+audit zorunludur; SAT koruyucu izlemesi sürer; `7` NYSE gününde `>= 2` temelsiz iptalde `2/3` `FALSE_REVOKE_DISPUTE` ile `KEY_SUSPENSION_OR_ROTATION` başlatılır; açılış yalnız taze `2/3` + `24s` `Approval_TTL` ile olur.
> 4. **Anahtar & Rol Yaşam Döngüsü:** `KEY_LOST_CUSTODIAN_PRESENT` (`REVOKED_LOST` CRL + yeni `PoP` + `2` OOB + `2/2`); `CUSTODIAN_TEMP_UNAVAILABLE` (`fail-closed`, zorla devir yok); `ROLE_TRANSFER_OR_SUCCESSION` (eski `PoP` aranmaz, `REVOKED_DEPARTED` + `2/2` + `ROLE_OWNER`/resmî devir belgesi + yeni `PoP`+`2` OOB+`2/2`); `OWNER_UNAVAILABLE_OR_DEPARTED` (`EMERGENCY_OWNER_SUCCESSION_LOCK`, yalnız `Designated_Succession_Authority` + `2/2`); `KEY_COMPROMISED` (`Kill Switch LATCHED`, tüm eski nonce/onaylar geçersiz, adli inceleme). `< 2` sağlam anahtarda `EMERGENCY_KEY_CEREMONY_REQUIRED` kilitlenir.

```yaml
# EK-F -> feature_flags & security_governance (REV-E Taslak — Tam 8 Kilit Korunumu)
feature_flags:
  PHASE_1_CORE_ONLY: true
  ENABLE_PORTFOLIO_STATE_STORE: true
  ENABLE_CHANDELIER_EXIT: true
  ENABLE_PROFIT_FLOOR: true
  ENABLE_TRIM_COOLDOWN: true
  ENABLE_S_VOLUME_INST: false
  ENABLE_S_VALUATION: false
  ENABLE_CAPITAL_ROTATION: false
  ENABLE_ASYMMETRIC_TPSL: false
  ENABLE_PYRAMIDING: false
  LIVE_EXECUTION_ALLOWED: false

execution_modes:
  AUTO_EXECUTE_DEFAULT: false

security_governance:
  LIVE_EXECUTION_ALLOWED_STATIC_LOCK: false       # Değiştirilemez güvenli varsayılan
  PKI_ALGORITHM: "Ed25519"                        # RFC 8032
  CANONICALIZATION: "RFC8785_JCS"
  HMAC_FOR_COMMITTEE_APPROVAL_ALLOWED: false
  COMMITTEE_QUORUM: "2/3"
  EMERGENCY_REVOKE_QUORUM: "1/3"                  # OWNER_APPROVAL_REQUIRED
  FALSE_REVOKE_DISPUTE_THRESHOLD_7D: 2
  SIGNER_ROLES: ["ROLE_OWNER", "ROLE_RISK_OFFICER", "ROLE_SYS_ARCH"]
  DISTINCT_CUSTODIAN_ENFORCED: true               # Solo-operatör varsa OWNER_APPROVAL_REQUIRED
  ROSTER_TRUST_ROOT_POLICY: "GENESIS_3OF3_PLUS_DESIGNATED_SUCCESSION"
  KEY_STORAGE_TIER: null                          # OWNER_APPROVAL_REQUIRED (HSM/KMS veya Token)
  HSM_ED25519_CAPABILITY_VERIFIED: false          # Ed25519 testi geçmeden true olamaz
  APPROVAL_CONSUME_TTL_HOURS: 24                  # Kesin 24 saat Approval_TTL
  EXECUTION_SESSION_MAX_NYSE_SESSIONS: 5          # Session_TTL
  OVERRIDE_TTL_HOURS: 4
  SHORTFALL_RESOLVE_TTL_HOURS: 1
  KEY_ROTATION_MAX_DAYS: 180                      # NIST SP 800-57
  AUTO_REVOKE_ON_KILL_SWITCH_NON_NORMAL: true
  AUTO_REVOKE_ON_CONFIG_HASH_MISMATCH: true
  FAIL_CLOSED_ON_CLOCK_OR_DB_ERROR: true
```

---

## BÖLÜM 3 — `AK-01–AK-07` KAPSAM BÜTÜNLÜĞÜ (`AK-03`, `AK-06` VE `REV-D` 7 SENTEZ BULGUSU)

Önceki ara taslaklarda yalnızca 5 konuya odaklanıldığı için dışarıda kalan `AK-01–AK-07` bütünlük çerçevesi aşağıda eksiksiz korunmuştur:

1. **`AK-03` (`crowding_score * 10.0` & `V8-15` — Kapsam Dışı / Faz-2 Kalibrasyonu):**
   - `[MEVCUT ORTAK KARAR]` uyarınca `crowding_score` katkısı yalnızca **üçlü `AND` kapısı** (`PHASE_1_CORE_ONLY == false` VE `ENABLE_S_VOLUME_INST == true` VE `asym_active == true`) sağlandığında çalışır; Faz-1'de v6.2.1 referansı **`19.52`** birebir korunur (`+0.7857` hatası `EK-G.3` `SellEngine.evaluate` & `compute_volume_inst_score` içinde kapatılır).
   - `EK-F`: `sat.volume_inst.CROWDING_CONTRIBUTION_MULTIPLIER: null` (`CANDIDATE / OWNER_CALIBRATION_PENDING`, aralık `[0.0, 10.0]`; `10.0` yalnızca `Bölüm 81A` 4'lü walk-forward ablation sonrasında açılabilir).
2. **`AK-06` (Hisse Evreni `41/42/45/46`, SEC Verileri & 4 Hisseli Portföy — Dış Veri Bekler):**
   - `$5.00` alt sınırı istisnasız korunur (`$3` istisnası yok). `Core Approved`, `NWR Watchlist` ve `Manual Holdings` 3 katmanlı evren ayrımı ile deterministik `universe_snapshot_id` zorunludur.
   - Birincil SEC EDGAR CIK eşleşmeleri (`GOOGL: 0001652044`, `DDOG: 0001561550`, `META: 0001326801`, `SKHY: 0002120882` / `333-296987` / Citibank 1:10 ADS / Form `20-F`/`6-K`) prosedürel olarak tanımlanmıştır; ancak canlı XBRL finansalları, `20D ADV`, kullanıcının 4 hisseli gerçek portföy ekstresi/60G korelasyon matrisi ve `A1` ham `41/42/45/46` mutabakatı **`EXTERNAL_DATA_REQUIRED`** statüsündedir.
3. **7-Ajan Denetiminden Gelen 7 `SYNTHESIS_NEW_PROPOSAL` Bulgusu (Tamamı Kapatma Haritasına İşlendi):**
   - `AK-04-S3`: `EK-G.3 L8021–8034` öncelik tersliği (`EXIT > TRIM_75 > TRIM_50 > TRIM_25`).
   - `AK-07-S1/S2`: `Data Sanity Guard` > `Kill Switch LATCHED` bastırması ve `2` iş günü `RECONCILIATION_REQUIRED` eskalasyonu.
   - `AK-02-S1`: `EK-G.4b L8248` `101.` sinyal lock-out bug'ı + `PCR/PPR` ayrımı + `PENDING` hariç tutma + çeşitlilik/rejim tabanı.
   - `AK-04-S1/S2`: Seans bazlı cooldown + `+3` marjlı yükseltme muafiyeti + `5g` `TRIM_25` kalkanı (`fill_ledger`).
   - `AK-01-S1`: İki aşamalı `Approval_TTL (24s)` / `Session_TTL (5 seans)` + `KS != NORMAL` otomatik iptal.
   - `AK-05-S1/S2`: 3 katmanlı `schemas/` (`36/31/34`) + `confidence_score = null (OOS < 200)` + `1.15/0.015/50M` temizliği + `HYSTERESIS_DEESCALATE_CONFIRM_CYCLES: null`.
   - `AK-06/GOOGLE` düzeltmesi: `COMMITTEE_QUUM` tipografik hatasının `COMMITTEE_QUORUM` olarak temizlenmesi.

---

## BÖLÜM 4 — TAM PROJE SAHİBİ ONAYI GEREKEN MADDELER KAYDI (`OWNER_APPROVAL_REQUIRED`)

Aşağıdaki maddelerden hiçbiri Proje Sahibi / Risk Komitesi imzalı onayı olmadan kesinleşmiş kabul edilmez (`null` eşikler çalışma zamanında kapıyı **`LOCKED`** tutar):

1. **`AK-07`:** `DAILY_JUMP_PCT_THRESHOLD (0.35)`, `DAILY_JUMP_SIGMA_THRESHOLD (6.0)`, `ROBUST_SIGMA_FLOOR (0.005)`, `ROBUST_SIGMA_MIN_OBS (20)`, `SPLIT_GLITCH_TOL_PCT (0.05)`, `SECONDARY_SOURCE_CONFIRM_TOL_PCT (0.02)`, `MAX_QUARANTINE_BIZ_DAYS (2)` ve 2 gün karantina sonrası `RECONCILIATION_REQUIRED` prosedürü.
2. **`AK-04`:** `TRIM_25 = 1` NYSE işlem seansı nihai ürün seçimi (`1` vs `5`), `5g / max 2 olay / <= %50` `TRIM_25` kalkanı, `pos.trim_level` monotonluk kilidi ve risk yükselmesi kaynaklı `TRIM_50`/`TRIM_75` ile **`5` iş gününde toplam pozisyonun `%50`'sinden fazlasının satılmasına bilinçli izin verilmesi**.
3. **`AK-02`:** `Q_signal` bileşen ağırlıkları (`0.375/0.3125/0.1875/0.125`), `10g/5g` ufukları, `MIN_AVG_Q_SIGNAL (0.70)`, `MIN_LCB95_Q_SIGNAL (0.65)`, `PAPER_MIN_CLOSED_FOR_VOID_CHECK` (`null` → aday `75`), `MAX_VOID_DATA_RATIO (0.05)` ve `EXECUTION_FIDELITY_GATE` eşikleri (`PAPER_MIN_EF_OBSERVED_SIGNALS` aday `30` `> 0`, `PAPER_MIN_AVG_EF` aday `0.70`, `PAPER_MIN_LCB95_EF` aday `0.60`, `MAX_EF_DATA_ERROR_RATIO = 0.05`).
4. **`AK-05`:** `HYSTERESIS_DEESCALATE_CONFIRM_CYCLES` (`null` → `1` genlik-only `T_low - 3.0` önerisi vs `2` ardışık `1D_NYSE_EOD` bar) ve `STOP_STRUCT_CLOSE_CAP_MULT (0.999)`.
5. **`AK-01`:** `Custodian_Master_Roster` atamaları (`3` gerçek imzacı veya solo-operatör düzenlemesi), `Genesis_Roster_v1` ve varsa `Designated_Succession_Authority` halefiyet kökü, `KEY_STORAGE_TIER` seçimi + `HSM_ED25519_CAPABILITY_VERIFIED` testi, TTL süreleri (`24s` / `5 seans` / `4s` / `1s`), `180g` rotasyon, `1/3` veto (`7g >= 2` dispute kuralı) ve 2 kanallı OOB + `PoP` kurtarma prosedürü.
6. *(Kapsam Dışı Bağlı Onaylar)* **`AK-03`:** `CROWDING_CONTRIBUTION_MULTIPLIER: null` sonrası Faz-2 kalibrasyon bütçesi; **`AK-06`:** Gerçek portföy mutabakatı ve `A1` evren listesi onayı.

---

## BÖLÜM 5 — KÜMÜLATİF DOĞRULAMA VE SINIR DURUM TEST PAKETİ (`v2`–`v5` TÜM TESTLER)

`AK-08` / `AK-09` kodlama ve CI `pytest` aşamasında aşağıdaki testlerin tamamının eksiksiz yazılıp geçmesi zorunludur:

1. **`AK-07` (`Data Sanity Guard`):**
   - `test_ak07_close_unadjusted_and_close_split_adjusted_strict_separation`
   - `test_ak07_r60_and_r1d_use_split_adjusted_close_only_no_dividend_mix`
   - `test_ak07_vendor_adjusted_split_does_not_false_trigger_glitch`
   - `test_ak07_unadjusted_split_caught_before_mad60`
   - `test_ak07_mad60_centered_equivalence` (`|z_mad60| >= 6.0` $\equiv$ `|r_1d - median(R_60)| >= 6.0 * robust_sigma_60d`)
   - `test_ak07_units_min_obs_20_and_floor_0_005` (`N < 20` iken yalnız `0.35` çalışır)
   - `test_ak07_quarantined_bar_excluded_from_r60_and_2d_reconciliation_escalation`
   - `test_ak07_ks_latched_not_swallowed_by_single_stock_quarantine`
2. **`AK-04` (`Trim Limitleri`, `fill_ledger` & Öncelik):**
   - `test_ak04_all_trim_percentages_applied_to_q_curr_with_clearing_rule`
   - `test_ak04_trim_level_vs_trim25_event_count_5d_and_r_gain_gating`
   - `test_ak04_second_trim25_by_ers_allowed_while_r_gain_blocked`
   - `test_ak04_5d_limit_blocks_trim25_and_zprice_3_third_event`
   - `test_ak04_sum_trim25_qty_5d_ignores_trim50_75_and_unfilled_intents`
   - `test_ak04_partial_fills_30_20_50_count_as_one_event_via_fill_ledger`
   - `test_ak04_duplicate_cancelled_and_busted_fill_idempotency`
   - `test_ak04_trim50_trim75_escalation_allowed_above_50pct_5d_and_monotonic_trim_level`
   - `test_ak04_cooldown_r_gain_uses_exact_regime_thresholds`
   - `test_ak04_exit_never_blocked_and_ks_latched_intent_vs_blocked_execution`
3. **`AK-02` (`PaperTradingGate`):**
   - `test_ak02_sat_pcr_and_wf_use_only_t0_atr_zero_lookahead`
   - `test_ak02_t0_atr_unit_scaled_on_split_while_dividend_added_to_hold`
   - `test_ak02_atr_zero_voids_while_positive_micro_atr_uses_floor`
   - `test_ak02_two_separate_gates_block_paper_without_ef`
   - `test_ak02_c_budget_eff_bp_units_usd_per_share`
   - `test_ak02_pending_at_t5_finalized_at_t10_voided_at_t8_t15`
   - `test_ak02_cohort_closed_100_excludes_pending_and_blocks_below_min_sample`
   - `test_ak02_null_thresholds_force_locked_without_using_suggested_numbers`
   - `test_ak02_ef_data_error_ratio_uniform_across_below_and_above_min_sample`
4. **`AK-05` (`Histerezis`, Şema & Takvim):**
   - `test_ak05_null_confirm_cycles_preserves_rev_d_without_casting_to_1`
   - `test_ak05_config_validation_allows_only_none_1_2`
   - `test_ak05_hysteresis_1_vs_2_eod_nyse_calendar_early_close_1300_and_holidays`
   - `test_ak05_intraday_ticks_never_update_hysteresis_counter`
   - `test_ak05_pyramiding_disabled_returns_hold_and_no_fake_fallbacks`
5. **`AK-01` (`Güvenlik Yönetişimi` & `Custodian_Master_Roster`):**
   - `test_ak01_approval_ttl_24h_session_5d_override_4h_shortfall_1h`
   - `test_ak01_hsm_ed25519_capability_verified_required`
   - `test_ak01_1of3_revoke_signed_audit_anti_flapping_and_2of3_reauth`
   - `test_ak01_key_lost_custodian_present_requires_pop_plus_2_oob_and_2of2`
   - `test_ak01_custodian_temp_unavailable_fail_closed_no_forced_transfer`
   - `test_ak01_role_transfer_without_old_pop_and_owner_succession_lock`
   - `test_ak01_key_compromised_latches_and_invalidates_active_nonces`
   - `test_ak01_all_8_feature_flags_and_live_execution_always_false`

---

## BÖLÜM 6 — `REV-D → REV-E` AKTARIM HARİTASI VE DÜRÜST HAZIRLIK HÜKMÜ

### 6.1. `REV-D → REV-E` Normatif Aktarım Haritası

| Hedef REV-D Bölümü / Eki | İlgili AK | Aktarılacak Kesin Güncelleme |
|---|---|---|
| `Bölüm 76.7` & `76.7.1` | `AK-06` | 3 katmanlı evren ayrımı, `$5` istisnasız koruma, `universe_snapshot_id`, SEC `F-1/20-F/6-K` + ADS prosedürü *(canlı veri bekler)* |
| `Bölüm 76.11.0` & `76.12` | `AK-01`, `AK-03` | `Ed25519+JCS` (`HMAC` yasağı), `6` `AND`, `24s` `Approval_TTL`, `HSM_ED25519_CAPABILITY_VERIFIED`, `1/3` anti-sabotaj, `Genesis_Roster_v1`, `4+2` anahtar/devir matrisi, `AK-03` üçlü kapı, 8 kilit |
| `Bölüm 76.11.2`, `77 Adım 13`, `77A Adım 9`, `78A.7`, `79.2`, `80A.1/6` | `AK-05` | `PositionState (36)` / `SatDecision (31)` / `SatAuditEvent (34)`, `T_low - 3.0`, `1` vs `2` dürüst kıyaslama, `null -> REV-D legacy`, `nyse_calendar`, `ENABLE_PYRAMIDING: false -> HOLD`, sahte fallback/confidence temizliği, `Entry vs Forward RR` |
| `Bölüm 76.11.4`, `80A.2`, `80A.3` | `AK-04` | `q_curr` bazı, `pos.trim_level` vs `trim_25_event_count_5d`, `sum_trim25_qty_5d`, `[W_start, d]` penceresi, `fill_ledger` `DISTINCT order_intent_id` + idempotency, `R_gain` bypass sayıları, `%50+` bilinçli risk izni, `EXIT_INTENT` vs `EXIT_EXECUTION`, 12 seviyeli tablo |
| `Bölüm 80A.4` | `AK-07` | `close_unadjusted` vs `close_split_adjusted`, `SPLIT_ADJUSTED_CLOSE`, split glitch ±%5, merkezlenmiş `z_mad60` ve birim tablosu, `2g` `RECONCILIATION_REQUIRED`, `Kill Switch LATCHED` katman ayrımı |
| `Bölüm 85.1` & `78A.7` | `AK-02` | `SIGNAL_QUALITY_GATE` vs `EXECUTION_FIDELITY_GATE`, $T_0$ `ATR` kilidi, `ATR<=0` vs `0.002*P`, split/temettü ayrımı, `c_budget_eff` (`USD/pay`), `COHORT_CLOSED_100`, `null -> LOCKED`, tekilleştirilmiş `ef_data_error_ratio`, `BACKTEST_MIN_PPR` vs `SAT_PCR` |
| `EK-F` (`thresholds.yaml`) & `EK-G.2/3/4b/c` | `AK-01..07` | Yukarıdaki tam `EK-F` YAML blokları + `EK-G` prototip sıralama/kapsam düzeltmeleri |

### 6.2. Dürüst Nihai Hazırlık ve Kapsam Değerlendirmesi

| Katman / Kapı | Güncel Statü | Dürüst Teknik Açıklama |
|---|---|---|
| **Bütünleşik `REV-E` Teknik Taslağı (`AK-01, AK-02, AK-04, AK-05, AK-07`)** | **Tamamlandı & Birleştirildi** | `v2`–`v5` turlarında çözülen tüm teknik tutarsızlıklar ve `AK-01–AK-07` temel ortak kararları eksiksiz, çelişkisiz tek `.md` dosyasında toplanmıştır. |
| **Onaylanmış Kanonik `REV-E` Şartnamesi** | **Henüz Onaylanamaz** | Bölüm 4'teki tüm `OWNER_APPROVAL_REQUIRED` kararları ile kapsam dışı **`AK-03`** (`81A` crowding) ve **`AK-06`** (canlı SEC XBRL + 4 hisseli portföy mutabakatı) açık beklemektedir. |
| **Çalışan ve Test Edilmiş Yazılım Sistemi (`AK-08`, `AK-09`, `AK-10`)** | **Kanıtlanmamıştır** | Depoda hâlen `0 .py` gerçek üretim kodu vardır; CI `pytest`, PostgreSQL `SKIP LOCKED`, tarihsel PIT walk-forward ablation, `SHADOW` `EF` gözlemleri ve `A0–A7` senkronizasyonu yapılmamıştır. |
| **Canlı İşlem Yetkisi (`LIVE_EXECUTION_ALLOWED`)** | **`false` (Kesin Kapalı)** | Hiçbir uygulama kodu veya GitHub dosyası değiştirilmemiştir; `8` güvenlik ve faz kilidinin tamamı kapalıdır. |
