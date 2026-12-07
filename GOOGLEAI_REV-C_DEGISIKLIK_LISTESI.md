# TESLİMAT 2 — ARFEZ AI v6.2.1-REV-C DEĞİŞİKLİK LİSTESİ

**Baz Belge:** `ARFEZ_AI_FINAL_v6.2.1_FINAL.md` (`v6.2.1-REV-B`, 8.771 satır)  
**Revize Belge:** `ARFEZ_AI_MASTER_SPEC_v6.2.1_REV-C.md` (`v6.2.1-REV-C`, 8.878 satır)  
**Korunan Alanlar:** `KISIM I–V` (tarihsel iz), `EK-A..EK-D`, `Bölüm 77` AL Motoru ana kuralları (yalnızca Adım 5 aritmetik/yazım tutarlılığı ve güvenlik/evren çapraz referansı düzeltildi), `Bölüm 80` Kill Switch 5 durumlu makinesi, tüm Faz 1 güvenlik kilitleri (`PHASE_1_CORE_ONLY: true`, `LIVE_EXECUTION_ALLOWED: false`, `ENABLE_ASYMMETRIC_TPSL: false`, `ENABLE_CAPITAL_ROTATION: false`, `ENABLE_S_VOLUME_INST: false`, `ENABLE_S_VALUATION: false`).

---

## DEĞİŞİKLİK KAYITLARI (`REV-C-01` .. `REV-C-13`)

### REV-C-01 — Sürüm Kimlikleri, Kapsam Bantları ve Markdown Çit Hijyeni
- **Eski bölüm ve hüküm:** `Kapak`, `0.3` Changelog, `KISIM VI` girişi, `EK-E.1`, `EK-E.5`, `EK-F`, `EK-G` ve `KISIM I–V` kapsam bantlarında `DOCUMENT_VERSION = 6.2` / `6.2.1-REV-B-REV-B`, `Bölüm 74–85` / `74–86`, `# KISIM 3` (EK-G başlığı), çift ```` ```yaml ```` çiti (`EK-F`), `L4854` tek satırda kapanmamış `--- ```` çiti ve `EK-E.5`'te `"Bölüm N.2"` ifadeleri bulunmaktaydı.
- **Yeni bölüm ve hüküm:** Aktif sürüm kimliği `v6.2.1-REV-C` (`DOCUMENT_VERSION = 6.2.1-REV-C`, `config/thresholds.yaml v6.2.1-REV-C`) olarak tekilleştirildi; aktif kapsam bantları `Bölüm 74–87` olarak güncellendi; çift/kırık Markdown çitleri düzeltildi (80 çit, 0 dengesizlik); `EK-E.5` `"Bölüm N.2"` → `"Bölüm 87.4"` yapıldı (`EK-H.2` eklendi).
- **Değişiklik gerekçesi:** Tarihsel sürümlerin aktif sürümle karışmasını ve Markdown kod bloklarının render kaymasını önlemek.
- **Etkilenen çapraz referanslar:** `Kapak`, `0.3`, `KISIM I–V` uyarı bantları, `KISIM VI` başlığı, `79.2`, `EK-E.1`, `EK-E.5`, `EK-F`, `EK-G`, `EK-H.2`.
- **Sistem kararlarına olası etkisi:** Al/Sat matematiğini değiştirmez; dokümantasyon referanslarını ve parser/lint okunabilirliğini kesinleştirir.

### REV-C-02 — `Bölüm 80.4` Rejim Parametrelerinin `EK-F` ve `76.11.1` ile Tekilleştirilmesi
- **Eski bölüm ve hüküm:** `Bölüm 80.4` Kill Switch Geçiş Tablosu `RESTRICTED` (`RISK_OFF`) için `M=1.5, α=0.90, TRIM ≥ 50`; `TRIGGERED` (`CRISIS_STRESS`) için `M=1.5, α=0.95, TRIM ≥ 50` yazmaktaydı.
- **Yeni bölüm ve hüküm:** `RISK_OFF` (`RESTRICTED`): `M=3.5, α=0.55, trim_score ≥ 60`; `CRISIS_STRESS` (`TRIGGERED`/`LATCHED`): `M=4.0, α=0.50, trim_score ≥ 55` (`EK-F` ve `76.11.1` ile birebir).
- **Değişiklik gerekçesi:** Kriz rejiminde `M=1.5` stopu aşırı sıkılaştırıp flash-crash whipsaw üretiyordu; `EK-F` ve `79A.1` felsefesinin tam tersi olan eski v6.2 kalıntısıydı.
- **Etkilenen çapraz referanslar:** `76.11.1`, `79A.1`, `80.4`, `EK-F`, `EK-G.3`, `EK-G.5`.
- **Sistem kararlarına olası etkisi:** `RESTRICTED`/`TRIGGERED` durumunda stop mesafesi flash-wick whipsaw'a karşı geniş kalır (`M=3.5 / 4.0`), buna karşılık erken kâr realizasyonu `trim_score` düşürülerek (`60 / 55`) yapılır.

### REV-C-03 — Kanonik `Effective_RR_Net` ve `79.1` Yapısal Stop Mesafe Kontrolü
- **Eski bölüm ve hüküm:** `79.2` (eski L4763) ve `76.11.7.1` (eski L3955) eski `(Target_effective - Entry + TP_offset) / (Entry - Stop_active)` formülünü koruyordu; `82.3` yalnızca `(Target_effective - Entry)/(Entry - Stop_active)` yazıyordu. `79.1` klasik Long modunda `min()`/prose `max()` çelişkisi ve Short modunda hatalı `Stop_struct_short < 1.5 * Stop_ATR_short` mutlak fiyat kontrolü vardı; `76.11.7.1`/`81A.2`/`85.1`'de de `Stop_struct > 1.5 * Stop_ATR` kalıntıları bulunuyordu.
- **Yeni bölüm ve hüküm:** Tüm referanslar `Bölüm 79.1/79.2` kanonik formülüne (`Target_blended = f_front * Target_effective + (1 - f_front) * Target_raw`; `Effective_RR_Net = (Target_blended - Entry - c_round_trip_usd) / ((Entry - Stop_active_long) + c_round_trip_usd)`) bağlandı. `79.1` klasik Long `max(Stop_ATR_long, Stop_struct_long_v621)` yapıldı. Hem Long hem Short yapısal kırılım kontrolü mesafe bazlı `D_struct > STOP_STRUCT_BREAK_MULT * D_ATR` (`1.5 * D_ATR`) olarak eşitlendi.
- **Değişiklik gerekçesi:** `+ TP_offset` eklemesi `TP_offset` düşümünü iptal ediyor, maliyetleri atlıyordu; Short mutlak fiyat çarpımı (`1.5 * Stop_ATR_short`) ise neredeyse tüm geçerli short stopları hatalı biçimde reddediyordu.
- **Etkilenen çapraz referanslar:** `76.11.7.1`, `79.1`, `79.2`, `81A.2`, `82.3`, `85.1`, `EK-H.2`.
- **Sistem kararlarına olası etkisi:** Asimetrik mod açıldığında `EFFECTIVE_RR_INSUFFICIENT` ve `STOP_STRUCTURAL_BREAK` kararları maliyet-tutarlı ve ölçek-değişmez çalışır (`PHASE_1_CORE_ONLY: true` iken mevcut v6.2.1 kararları korunur).

### REV-C-04 — `EK-F` `exit_risk_score` Eşik Çakışmasının Giderilmesi
- **Eski bölüm ve hüküm:** `EK-F` `sat.exit_risk_score` bloğunda `HOLD_THRESHOLD: 50`, `WATCH_THRESHOLD: 65`, `TRIM_25_THRESHOLD: 75`, `TRIM_50_THRESHOLD: 85`, `TRIM_75_THRESHOLD: 92`, `EXIT_THRESHOLD: 92` yazılıydı (`TRIM_75_THRESHOLD == EXIT_THRESHOLD == 92` çarpışması ve `76.11.2`/`78A.7`/`EK-G.3` ile üst/alt sınır kayması).
- **Yeni bölüm ve hüküm:** Tüm anahtarlar `Bölüm 76.11.2`, `78A.7` ve `EK-G.3` (`>=`) semantiği ile tekdüze alt tetik sınırı olarak düzeltildi: `HOLD_MAX_EXCLUSIVE: 50`, `WATCH_THRESHOLD: 50`, `TRIM_25_THRESHOLD: 65`, `TRIM_50_THRESHOLD: 75`, `TRIM_75_THRESHOLD: 85`, `EXIT_THRESHOLD: 92`.
- **Değişiklik gerekçesi:** `92 == 92` çakışması `TRIM_75` bandını tamamen ortadan kaldırıyordu (`[85, 92)` bandı kayboluyordu).
- **Etkilenen çapraz referanslar:** `76.11.2`, `78A.7`, `EK-F`, `EK-G.3`.
- **Sistem kararlarına olası etkisi:** `Exit_Risk_Score` aralıkları (`[0,50) HOLD`, `[50,65) WATCH`, `[65,75) TRIM_25`, `[75,85) TRIM_50`, `[85,92) TRIM_75`, `[92,100] EXIT`) `76.11.2`, `78A.7`, `EK-F` ve `EK-G.3`'te birebir özdeş hale gelir.

### REV-C-05 — `Bölüm 76.11.6` Payda Aritmetiğinin (`0.64` → `0.62`) Düzeltilmesi
- **Eski bölüm ve hüküm:** `76.11.6` içinde ağırlık toplamı `0.28 + 0.24 + 0.10 = 0.62` olmasına rağmen 3 yerde payda `0.64` yazılmıştı (ancak sonuçlar `0.451613`, `0.387097`, `0.161290` zaten `0.62` paydasıyla hesaplanmıştı).
- **Yeni bölüm ve hüküm:** 3 yerde de payda `0.62` olarak düzeltildi (`0.28/0.62 + 0.24/0.62 + 0.10/0.62 = 1.000000`).
- **Değişiklik gerekçesi:** Açık yazım hatası ile hesaplanan oranlar arasındaki aritmetik çelişkiyi gidermek.
- **Etkilenen çapraz referanslar:** `76.11.6`, `78A.7` (`normalize_weights`), `EK-H.2`.
- **Sistem kararlarına olası etkisi:** Sayısal oranlar (`0.451613`, `0.387097`, `0.161290`) değişmez; kodlayıcıların yanlış `0.64` bölmesini engeller.

### REV-C-06 — `LIVE_EXECUTION_ALLOWED = false` Statik Kilidi ve `PaperTradingGate` Ayrımı
- **Eski bölüm ve hüküm:** `76.11.0`, `85.1` ve `EK-E.2.5.3` `PaperTradingGate.can_unlock_live()` fonksiyonunun `LIVE_EXECUTION_ALLOWED`'ı `false -> true` açabileceğini ima ediyordu; `Kapak` ve `EK-F` ise statik kilit diyordu.
- **Yeni bölüm ve hüküm:** `LIVE_EXECUTION_ALLOWED: false` her yerde statik güvenlik kilidi olarak korundu. `PaperTradingGate.can_unlock_live()` (`76.11.0`, `85.1`, `EK-E.2.5.3`, `EK-G.4b`) yalnızca salt-okunur uygunluk sinyali (`LIVE_EXECUTION_UNLOCK_READY`) döndürür; konfigürasyon kilidini değiştiremez. Faz-3 kalıcı yetki mimarisi (`AK-01`) açık karar bırakıldı.
- **Değişiklik gerekçesi:** Kalite/sinyal kapısı sınıfının tek başına canlı emir kilidini devreden çıkarmasını engellemek.
- **Etkilenen çapraz referanslar:** `Kapak`, `76.11.0`, `85.1`, `EK-E.2.5.3`, `EK-F`, `EK-G.4b`, `EK-H.2`.
- **Sistem kararlarına olası etkisi:** Güvenlik varsayılanı asla zayıflamaz; canlı emir açılışı her durumda insan/komite ve mimari onaya bağlı kalır.

### REV-C-07 — `TRIM_25` Cooldown (`1` İş Günü) ve `80A.3` Cooldown Şartının Hizalanması
- **Eski bölüm ve hüküm:** `80A.2` ve `85.1` `TRIM_25` için `5 iş günü`, `77A` JSON örneği `2026-12-09` (5 iş günü) veriyordu (`EK-F` ve `76.11.4` ise `1` iş günü). `80A.3` psödokodunda cooldown bypass/çalışma koşulu `Exit_Risk_Score` eşiğini açık yazmıyordu.
- **Yeni bölüm ve hüküm:** `80A.2`, `85.1` ve `77A` JSON (`2026-12-03`) `EK-F` ile uyumlu `1 NYSE iş günü` yapıldı. `80A.3` `cooldown_until > decision_time AND Exit_Risk_Score < EXIT_THRESHOLD (92)` olarak `EK-G.3` (`action != "EXIT"`) ile eşitlendi. Nihai `1 vs 5` iş günü ürün onayı `AK-04`'e yazıldı.
- **Değişiklik gerekçesi:** Tek kanonik parametre kaynağı (`EK-F`) ilkesini korumak ve `EXIT (score >= 92)` durumunun cooldown'a takılmamasını garantilemek.
- **Etkilenen çapraz referanslar:** `76.11.4`, `77A` JSON, `80A.2`, `80A.3`, `85.1`, `EK-F`, `EK-G.3`.
- **Sistem kararlarına olası etkisi:** `TRIM_25` sonrası yeniden `TRIM_25` bekleme süresi tek tip `1` NYSE iş günü olur; `score >= 92` `EXIT` sinyali cooldown tarafından bastırılmaz.

### REV-C-08 — Kaldırılmış `R_max %20/%40` ve `0.95` Alpha Kalıntılarının Temizlenmesi
- **Eski bölüm ve hüküm:** `76.11.3` REV-B ile kaldırıldığını yazdığı halde `76.11.2`, `77A Adım 4 ve 7`, `79A.2` ve `85.1` hâlâ `R_max >= %20/%40` kurallarını aktif gibi yazıyor ve `76.11.3` `PROFIT_FLOOR_ALPHA_MAX = 0.95` bırakıyordu (`EK-F` aralığı `0.50–0.65`).
- **Yeni bölüm ve hüküm:** Tüm aktif kurallardan `R_max %20/%40` kaldırılarak `R_gain` (`1.0 / 2.0`) kuralı tekilleştirildi (`r_max_current` yalnızca `80A.1` / `77A` JSON telemetrisi olarak bırakıldı). `PROFIT_FLOOR_ALPHA_MIN = 0.50` (`CRISIS_STRESS`), `PROFIT_FLOOR_ALPHA_MAX = 0.65` (`RISK_ON`) olarak `EK-F` ile düzeltildi.
- **Değişiklik gerekçesi:** Eski sürüm hükümlerinin (`REV-B Yama 1.2` ile iptal edilenlerin) aktif kodlama rehberi gibi görünmesini engellemek.
- **Etkilenen çapraz referanslar:** `76.11.2`, `76.11.3`, `77A Adım 4/7`, `79A.2`, `85.1`, `EK-F`, `EK-G.3`.
- **Sistem kararlarına olası etkisi:** Profit Floor tetiklemesi ve koruma oranları tüm belgelerde `R_gain` ve `[0.50, 0.65]` bandıyla tutarlı kalır.

### REV-C-09 — `Bölüm 77 Adım 5` (`%73` → `%70`) ve `78A.5.3` (`GrowthLoss`) Yazım Hataları
- **Eski bölüm ve hüküm:** `77 Adım 5` "opsiyonel %5 yoksa %93; Teknik de eksikse %73 < %80" diyordu (`W-2026-11-B`'de opsiyonel %5, Teknik %25'tir → kalan `%95` ve `%70`). `78A.5.3` ise "`Val_Z > 2.0` VE `GrowthLoss değilse 0.0` → 35.0" ters anlamlı yazım hatası içeriyordu.
- **Yeni bölüm ve hüküm:** `77 Adım 5` `%95` / `%70 < %80`; `78A.5.3` "`GrowthLoss ise (35.0, aksi halde 0.0)`" olarak düzeltildi.
- **Değişiklik gerekçesi:** İki bölümdeki açık aritmetik ve mantıksal yazım hatasını gidermek.
- **Etkilenen çapraz referanslar:** `77 Adım 5`, `78.1`, `78A.5.3`, `EK-H.2`.
- **Sistem kararlarına olası etkisi:** `W-2026-11-B` eksik veri kapısı (%80) ve `S_Valuation` puanlama kuralı mantıksal olarak tutarlı hale gelir.

### REV-C-10 — `77A Adım 9` Intraday Collar Kuralı ve `77A` JSON Sayısal Örneği
- **Eski bölüm ve hüküm:** `77A Adım 9` tek collar ihlalinde (`Intraday_Collar_Breach = true`) `EXIT` yazıyordu; JSON örneği `alpha = 0.60` seçtiği halde açıklama `alpha = 0.80`, `profit_floor_price = 89.80`, `current_stop_level = 89.80` (`CE = 91.20`'den düşük!), `cooldown_until = "2026-12-09"` içeriyordu.
- **Yeni bölüm ve hüküm:** `77A Adım 9`: 1. collar ihlali = `WAIT` (+ 24 saat cooldown), `>= 2` ihlal (5 iş günü) = `EXIT` (`80.5`, `76.11.7.2`, `EK-G.3` ile özdeş). JSON örneği: `alpha = 0.60`, `profit_floor_price = 87.42` (`68.40 + 0.60 * (100.10 - 68.40)`), `chandelier_exit_long = 91.20`, `current_stop_level = 91.20` (`max(87.42, 91.20)`), `r_gain = 3.9625`, `cooldown_until = "2026-12-03"`.
- **Değişiklik gerekçesi:** İlk gün içi felaket ihlalinde doğrudan tasfiye çelişkisini kaldırmak ve örnek JSON çıktısındaki 4 sayısal hatayı düzeltmek.
- **Etkilenen çapraz referanslar:** `76.11.7.2`, `77A Adım 9`, `77A JSON`, `80.5`, `EK-G.3`.
- **Sistem kararlarına olası etkisi:** 1. collar ihlalinde whipsaw önleyici `WAIT` verilir; JSON örneği `79A` stop monotonluk formülünü birebir doğrular.

### REV-C-11 — `Bölüm 76.11.5`, `86.2`, `86.3` `tc_util` ve `net_ret_adv` Entegrasyonu
- **Eski bölüm ve hüküm:** `Bölüm 86` girişinde REV-B ile `tc_util` ve `net_ret_adv` tanımlandığı halde `76.11.5`, `86.2` ve `86.3` akış şeması eski `U_j - U_i > TC_{i->j} + Δ_hurdle` kuralını gösteriyordu.
- **Yeni bölüm ve hüküm:** `76.11.5`, `86.2` ve `86.3` akışı çift kapıya (`U_j - U_i > tc_util + Δ_hurdle` **VE** `net_ret_adv > hurdle_ret`) güncellendi (`EK-G.4a` prototipi ile birebir uyumlu).
- **Değişiklik gerekçesi:** İki birim-uyumsuz (`TC` ham yüzdelik ile fayda skoru farkı) eski formül kalıntısını REV-B çözümüyle birleştirmek.
- **Etkilenen çapraz referanslar:** `76.11.5`, `86.2`, `86.3`, `EK-G.4a`.
- **Sistem kararlarına olası etkisi:** Faz-2'de rotasyon açıldığında geçiş maliyeti hem fayda ölçeğinde (`tc_util`) hem getiri bazında (`net_ret_adv`) tutarlı kontrol edilir.

### REV-C-12 — Araştırma Evreni (`76.7.1`), `80A.1`/`80A.6` Şeması ve Gerçekçi Sistem Statüleri
- **Eski bölüm ve hüküm:** `76.7`'de izleme listesi ile `New World Radar (NWR)` ayrımı ve `UNVERIFIED` şirket verisi yasağı açık alt başlıkta yoktu; `80A.6` "15 kolon, `OPEN | CLOSED`, `timedelta(days=...)`" yazıyordu; `EK-E.3.2` ve `86.4` `EK-G` prototiplerini `IMPLEMENTED` / `NOT_IMPLEMENTED` karışık etiketliyor, `85.1` ise "4 test" diyordu.
- **Yeni bölüm ve hüküm:** `Bölüm 76.7.1` (Ana Araştırma Evreni, İzleme Listesi ve NWR Ayrımı + Doğrulanmamış Veri Yasağı) eklendi. `80A.6` `EK-G.2`'ye göre 24 alan / `HOLD|WATCH|...` / `add_business_days` olarak güncellendi; `80A.1`'e `intraday_breach_timestamps` + şema eşleme notu eklendi. `85.5` ve `EK-E.3.1`'e `SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED` statüsü eklenip `EK-E.3.2`, `86.4` ve `EK-G` tüm gömülü modülleri bu statüye çekildi (7 eksik modül `SPECIFIED_NOT_IMPLEMENTED` kaldı); test sayısı notu `31 statik prototip testi (1 eksik)` olarak düzeltildi.
- **Değişiklik gerekçesi:** Kod ve test kanıtı olmayan bileşenlerin uygulanmış sayılmasını önlemek ve veri evreni kurallarını netleştirmek.
- **Etkilenen çapraz referanslar:** `Kapak`, `76.7.1`, `80A.1`, `80A.6`, `81A.2`, `85.1`, `85.5`, `86.4`, `EK-E.3.1`, `EK-E.3.2`, `EK-G`, `EK-H.2`.
- **Sistem kararlarına olası etkisi:** `NWR` temaları AL sinyali üretemez, `UNVERIFIED` veri karar girdisi olamaz ve sistem hazırlık statüsü yanlış raporlanmaz.

### REV-C-13 — `EK-G.3` / `EK-G.5` Prototip Tutarsızlık Yamaları
- **Eski bölüm ve hüküm:** `EK-G.3`'te collar aynı barı çift sayıyordu, `available_at > now` / `bool` kontrolü yoktu, `kill_switch_regime_override` okunmuyordu, EOD + `wick=None, spread=None` iken `"INFERRED"` atanabiliyordu, `WATCH` `eff_m * 0.80` ve `pos.status = "WATCH"` yazmıyordu, `front_run_tp_executed` lot clearing öncesinde yanıyordu; `EK-G.5` `BASE_CFG` yalnız 2 rejim içeriyordu.
- **Yeni bölüm ve hüküm:**
  1. `check_intraday_collar`: `bar_id` / takvim günü bazlı deduplication (`seen_keys`) eklendi (`V8-13`).
  2. `Data Sanity Guard`: `md["available_at"] > now` ve `isinstance(..., bool)` reddi eklendi (`V8-14`).
  3. `SellEngine.evaluate`: `kill_switch_regime_override` aktif edildi (`V8-08`).
  4. `EOD`: `data_mode == "EOD"` ve `wick_pct is None and spread_pct is None` ise `"UNKNOWN"` zorlandı (`V8-21`).
  5. `WATCH`: `eff_m * 0.80` ile monoton `max()` stop daraltması ve `if pos.status == "HOLD": pos.status = "WATCH"` eklendi (`V8-19`).
  6. `front_run_tp_executed`: Lot clearing sonrası yalnız `sell_qty > 0` ise işaretlenir (`V8-11`; üretim dolum notuyla).
  7. `BASE_CFG`: `EK-F`'teki tüm 6 rejim + `kill_switch_regime_override` eklendi (`V8-22`).
- **Değişiklik gerekçesi:** Gömülü prototipte şartnameyle açıkça çelişen davranışları mevcut test paketini bozmadan düzeltmek (politika kararı bekleyen `crowding×10`, `±3` histerezis şeması ve `1 - score/200` ise açık bırakıldı).
- **Etkilenen çapraz referanslar:** `EK-G.3`, `EK-G.4b`, `EK-G.5`, `EK-H.2`.
- **Sistem kararlarına olası etkisi:** `EK-G.5` mevcut test skoru korunurken (`30/31` — tek fail bilinen açık konu `V8-15`), düzeltilen 7 prototip davranışı doğrudan test edilip doğrulandı.
