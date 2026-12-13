# ARFEZ AI v7.0 — A5 GEMINI NİHAİ SENTEZ, BAĞIMSIZ DENETİM VE KARAR RAPORU (`14122026_GEMINI.md`)

> **Belge Statüsü:** `LOCAL_WORKSPACE_ONLY` *(Bu dosya yalnızca yerel çalışma alanında `/14122026_GEMINI.md` olarak oluşturulmuştur; GitHub deposuna yüklenmemiştir/push edilmemiştir.)*  
> **Tek Bağlayıcı Kanonik Kaynak:** `ARFEZ_AI_v7.0.md` *(Normatif hiyerarşi: `KISIM VI [Bölüm 74–87]` + `EK-F` + onaylı `EK-J / EK-M` hükümleri; `EK-G` yardımcı/doğrulanmamış prototip; `EK-E` yalnız belirtilen güncel statü bölümleri `E.2.5.3 / E.3.1 / E.3.2 / E.5` + `EK-H / EK-I–EK-O` bilgilendirici kayıt; `KISIM I–V` ve `EK-A..D` tarihsel; `AK-01..AK-10` ve `ODR-01..ODR-12` `OWNER_DECISION_REQUIRED / DEFERRED`, `null == LOCKED`)*.  
> **Operasyonel Akış Notu:** `v7.0` varsayılan mimarisi rol-izoleli tek ajanlı `Google/Gemini` sürecidir (`Bölüm 87.2`); bu oturumda kullanıcı tarafından ayrıca etkinleştirilen **harici `A0–A5` çoklu ajan iş akışı** kapsamında `A5 — Gemini (Ana Sentez, Bağımsız Denetim ve Nihai Karar)` görevi icra edilmiştir.

---

## 1. Yönetici Özeti

- **Analiz Tarihi (`asof_date`):** `2026-12-14` (`14.12.2026 DURUM`) | **Piyasa Son EOD Kapanışı:** `2026-12-11 21:00 UTC` (`16:00 ET`, Cuma) | **A5 Denetim Zamanı (`decision_time`):** `2026-12-13 UTC` (`2026-12-14` NYSE öncesi kesit) | **Oturum / Analiz Kimliği:** `NOT_PROVIDED` *(A0 koordinasyon dosyasında oturum kimliği tanımlanmadığı için sahte ID üretilmemiştir)*.
- **Çalışma Modu ve 8 Değişmez Güvenlik Kilidi:** `execution_mode = MANUAL_PORTFOLIO` | `calibration_mode = COLD_START` | `RUNTIME_UNVERIFIED` *(GitHub deposunda ve çalışma ortamında çalışır Python/SQL `arfez/` motoru, `0` adet `.py` dosyası ile, mevcut değildir)* | **8 Değişmez Kilit:** `LIVE_EXECUTION_ALLOWED=false`, `AUTO_EXECUTE_DEFAULT=false`, `PHASE_1_CORE_ONLY=true`, `ENABLE_PYRAMIDING=false`, `ENABLE_ASYMMETRIC_TPSL=false`, `ENABLE_CAPITAL_ROTATION=false`, `ENABLE_S_VOLUME_INST=false`, `ENABLE_S_VALUATION=false` + `KELLY_ENABLED=false`.
- **Kullanıcının *"mantıklı olan alım sinyali veren varsa aldırt"* Talebine Nihai Yanıt:** **BUGÜN İÇİN `0` ADET YENİ ALIM (`AL`), `0` ADET MEVCUT POZİSYONA EKLEME, `0` ADET OTOMATİK EMİR.** Bu karar muhafazakârlık tercihi değil, `ARFEZ AI v7.0` şartnamesinin beş bağımsız zorunlu kilidinin sonucudur:
  1. **Kalibrasyon & Olasılık Kapısı (`COLD_START_LOCK`):** Sistemde `>= 200` OOS trade kalibrasyonu ve çalışan ML motoru bulunmadığından `P10 / P50 / P90` ile `DIR / RET / CLS` kalibre olasılıkları `NOT_AVAILABLE` durumundadır (`79.2`: *hesaplanamayan olasılıkla yeni alım açılmaz*).
  2. **Deterministik Skor Motoru Eksikliği (`RUNTIME_UNVERIFIED` / `74.4`):** `ARFEZ_Score`, `Exit_Risk_Score`, teknik göstergeler, `VaR/ES` ve `60G` korelasyon matrisi Python/SQL motoru olmadan LLM tarafından elle uydurulamaz (`NOT_COMPUTABLE`).
  3. **Veri Kalitesi ve PIT Kapısı (`WAIT("DATA_QUALITY")` / `76.9`):** Kullanıcı izleme listesi fiyatları `10.12.2026 18:05 TR` (`STALE`), kurumsal `available_at / revision_no / field_quality` alanları `MISSING`, makro `INDPRO` Kasım verisi henüz yayımlanmamış (`16.12.2026` bekliyor) ve ikincil `SPY` 200G ortalama / 20G getiri verilerinde besleme sapması vardır.
  4. **Manuel Portföy Mutabakat ve Konsantrasyon Blokesi (`79.3` / `79.6`):** Görünür USD toplamı `$1.840,46` (`4` pozisyon `$925,25` + nakit `$915,21`), canlı `USD/TRY ≈ 51,17–51,21` kuruyla `~₺94.180–94.250` etmektedir; kullanıcının beyan ettiği `₺107.844,26` bakiyesi ile `~₺13.600` fark ve `₺2.360,85 (-%87,48)` satırı **`RECONCILIATION_REQUIRED`** kilidi doğurur. Üstelik 4 pozisyonun tamamı `%7` (`%10` Core) pozisyon tavanını (`%11,25–%14,82`), `GOOGL + META` ise `%25` `Communication Services` sektör tavanını (`%26,48`) aşmaktadır.
  5. **Yürütme Kilidi (`76.11.0`):** `LIVE_EXECUTION_ALLOWED=false` ve `AUTO_EXECUTE_DEFAULT=false` gereği hiçbir ajan emir gönderemez.
- **Mevcut Portföy (`4` Hisse) Nihai Durumu:** `GOOGL`, `DDOG`, `META`, `SKHY` için ek alım `ENABLE_PYRAMIDING=false` gereği yasaktır (`HOLD / PYRAMIDING_DISABLED_PHASE_1`). Aynı zamanda `RECONCILIATION_REQUIRED`, giriş maliyeti/stop yokluğu ve `Data Sanity Guard` nedeniyle otomatik satış/stop emri de **üretilmez** (`HOLD + SAT_DATA_WARNING + DATA_SANITY_GUARD_ACTIVATED`); bunun yerine kullanıcıya **zorunlu portföy ekstresi mutabakatı + `%7/%10` tekil ağırlık ve `%25` sektör aşımı için `ACTION_REQUIRED (Yönetişim İncelemesi)`** bildirilmiştir. Özellikle `SKHY` (`109 < 252` gün NASDAQ geçmişi, Citibank `1:10` ADS, KRW kur riski) için ek doğrulama zorunludur.
- **İzleme Listesi (`40` Sembol) Dağılımı:**
  - **`18` Sembol → `UNIVERSE_OUT_OF_SCOPE` (Faz-1 Evren Dışı):** `EMXC` (ETF), `ACHR` (`<$5` + NYSE S&P 500 dışı), `TE` (`<$5` + NYSE S&P 500 dışı + fiyat `CONFLICT`), `YARW` (`$3,88M < $20M` ADV + `CONFLICT`), `BCBP` (`$3,17M < $20M` ADV), `ACCV` (`48g < 252g` + `$14,76M < $20M` ADV + `CONFLICT`), `SUNB` (NYSE S&P 500 dışı + `199g < 252g`), `DPC` (NYSE S&P 500 dışı + `119g < 252g`), `CCJ`, `ITT`, `BWA`, `ALH`, `NATL`, `CLS`, `CRBG`, `OGE`, `AA`, `BXMT` (NYSE S&P 500 dışı).
  - **`1` Sembol → `WAIT("EVENT_OR_REGIME_LOCK")` (`76.8` Bilanço Karartması):** `MU` (`17.12.2026` Q1 FY27 bilançosuna `3` iş günü kalmıştır <= `EARNINGS_BLACKOUT_DAYS=5` + `12-07` `-6,18%` gap).
  - **`21` Sembol → `WAIT("COLD_START_LOCK")` / `WAIT("DATA_QUALITY")` (Yapısal Evren Adayı):** `CRM, COF, ETR, AEE` (`NYSE` + `S&P 500`), `INTC, LNT, XEL, MCHP` (`NASDAQ` + `S&P 500`), `CRWV, CG, TPG, TTMI, BGC, GLXY, CENX, SONO, RUN, VRNS, SYNA, PAYO, ABCL` (`NASDAQ` S&P 500 dışı; `CRM, GLXY` `>%10` gap; `CRWV, TTMI, INTC` `>%5` gap; `ABCL` yabancı ihraççı / `PAYO` `$21,58M` sınır ADV uyarılı).
- **Makro & Piyasa Rejimi Özeti (`2026-12-11` EOD İtibarıyla):** Fed `8–9 Aralık 2026` FOMC'de politika faizini **+25 bp artırarak `%4,00–%4,25` bandına** çıkarmış (`12–0` oy birliği; `2027` medyan tahmini `%4,6`), Kasım ABD TÜFE `%3,7 YoY` / Çekirdek TÜFE `%2,9 YoY`, Ekim Çekirdek PCE `%3,3 YoY` yapışkan kalırken Kasım NFP `-6.000` (işsizlik `%4,0`) ile istihdam soğumuştur (`stagflasyon/şahin sıkılaşma` baskısı). ABD `10Y` `%4,88`, `2Y` `%4,74` (`10Y-2Y = +14 bp` düz/sınıra yakın), `HY OAS` `~%3,48–%3,76`, `DXY` `~105,50` (`+1,85σ..+2,15σ` z-skoru ile `+2σ` sınırında), `VIX` `~23,25–23,60` (hafta içi `>26,2` sıçraması sonrası), `SPY` (`$705,29`) ve `QQQ` (`$640,57`) 50G ortalamalarının ve ikincil beslemelerde 200G ortalamalarının altında işlem görmektedir. Bu görünüm piyasayı **`HIGH_VOLATILITY / RISK_OFF` sınırına** yerleştirir; kesin `market_regime`, `S_macro_regime`, `S_cross_asset` ve `S_sector` değerleri `arfez/` motoru çalıştırılmadığı için `NOT_COMPUTABLE / RUNTIME_UNVERIFIED` bırakılmıştır.

---

## 2. Okunan Dosyalar ve Erişim Doğrulaması

`ARFEZ AI v7.0` kaynak deposu (`https://github.com/ArfezAI/ARFEZ_AI_v6.2.1_FINAL`, `main` dalı) ve yerel çalışma alanı (`LOCAL_WORKSPACE_ONLY`) doğrudan okunarak SHA, boyut ve içerik doğrulaması yapılmıştır:

| Dosya Adı | Rol / Tür | GitHub `main` Durumu | Boyut (Bayt) | SHA-1 İlk 10 | Doğrulama ve İçerik Özeti |
|---|---|---|---:|---|---|
| `ARFEZ_AI_v7.0.md` | Kanonik Ana Şartname | **MEVCUT** | `971.731` | `c35f106f2d` | `11.573` satır. Normatif hiyerarşi (`L1–197`), `KISIM VI [Bölüm 74–87]` (`L3497–6610`), `EK-F`, `EK-G`, `EK-J..O` baştan sona incelendi. |
| `14122026_CHADGPT.md` | A0 Koordinatör Raporu | **MEVCUT (Kısmi)** | `12.376` | `a5940c980c` | **Yalnızca Aşama 1** içerir; hedef başlık `14122026_CHATGPT.md` (ad uyuşmazlığı). `14122026_CHADGPT_v2.md` **MEVCUT DEĞİL**. |
| `14122026_GOOGLE.md` | A1 Veri & Şirket Araştırma | **MEVCUT** | `73.998` | `5d9447c980` | `433` satır. `44` sembol için `43` SEC CIK, Nasdaq SIP vs Yahoo EOD mutabakatı, `SKHY` ADR 5-nokta ve bilanço/gap kanıtları. |
| `14122026_GOOGLE_2.md` | A2 Nicel Analiz & Doğrulama | **MEVCUT** | `44.205` | `cd892bf27b` | `225` satır. Evren ve adaptör sınıflandırması tamamlanmış; ancak `DCF`, `EV→Equity` köprüsü, `S_fund`, `S_val`, `S_news` hesaplanmamış. |
| `14122026_QWEN.md` | A3 Teknik Analiz | **MEVCUT** | `15.559` | `9b96505171` | `176` satır. İskelet rapor; canlı fiyat/OHLCV çekilmemiş, rejim yanlış çıkarılmış, evren ve ağırlık/skor kavramları karıştırılmış. |
| `14122026_ZAI.md` | A4 Portföy & Risk | **MEVCUT** | `60.491` | `162d9f1c7c` | `833` satır. Portföy MTM/nakit ayrımı ve limit ihlalleri doğru çözülmüş; ancak güncel evren/şirket kimliği hafıza hatası var. |
| `Markdown 14122026_ZAI.md` | A4 Kopya Dosya | **MEVCUT (Kopya)** | `60.491` | `162d9f1c7c` | `14122026_ZAI.md` ile **bayt düzeyinde birebir özdeş** (`sha=162d9f1c7c`), muhtemelen çift yükleme kalıntısı. |
| `PORMPT_GEMINI.md` | A5 Prompt Şablonu | **MEVCUT** | `61.006` | `091398b8f9` | İsim yazım hatası (`PORMPT_`); bağlayıcı olmayan operasyonel rehber. |
| `PROMPT_CHADGPT.md`, `PROMPT_GOOGLEAI_1.md`, `PROMPT_GOOGLEAI_2.md`, `PROMPT_QWEN.md`, `PROMPT_ZAI.md` | A0–A4 Promptları | **MEVCUT** | `42.099–92.039` | — | Ajanların görev sınırlarını çapraz denetlemek için varlığı doğrulandı. |
| Python / SQL / `arfez/` Motoru (`*.py`) | Çalıştırılabilir Kod | **YOK (`0` dosya)** | `0` | — | Depoda çalıştırılabilir hiçbir `.py`, `.sql`, test veya PostgreSQL şema dosyası yoktur (`RUNTIME_UNVERIFIED`). |

### Canlı Birincil Piyasa & Makro Doğrulama Erişimi (A5 Bağımsız Araştırma)
- **Birincil Makro & Piyasa Kaynakları (Web Araması ile Doğrulandı — `2026-12-11` / `2026-12-13`):** Federal Reserve (`FOMC Statement & SEP 2026-12-09`, `H.4.1 2026-12-10`, `G.17 2026-11-17/24`), US Treasury (`Daily Treasury Par Yield Curve Rates 2026-12-11`), BLS (`CPI Nov 2026`, `Employment Situation Nov 2026`), BEA (`Q3 2026 GDP`, `Core PCE Oct 2026`), CBOE (`VIX`), ICE BofA/FRED (`BAMLH0A0HYM2`), TCMB / Döviz Piyasaları (`USD/TRY 2026-12-11 / 2026-12-13`), SEC EDGAR / Nasdaq / NYSE / ETF & Şirket IR kayıtları (`GOOGL, SKHY, MU, CRM, COF, ETR, AEE, LNT, XEL, CRWV, GLXY, NATL, DPC, ALH, SUNB, CRBG, ACCV, YARW, BCBP, EMXC`).
- **Dosya/Yazma Erişim Farkı Açıklaması:** `A2`, `A3` ve `A4` raporlarını kendi metin oturumlarında ürettikleri anda birbirlerinin dosyalarını henüz göremediklerini (`MISSING_A0/A1/...`) beyan etmişlerdir; buna karşılık A5'in bu denetimi yürüttüğü anda yukarıdaki 5 ajanın raporlarının tamamı GitHub `main` dalında mevcuttur ve tek tek okunup çapraz denetlenmiştir.

---

## 3. Ajan Bazlı Performans ve Güvenilirlik Denetimi

### 3.1. A0 (`14122026_CHADGPT.md`) — Statü: `PARTIALLY_VERIFIED` (`STAGE_6_MISSING`)
- **Doğru Yaptıkları:** `ACHR` (`$3,17`) ve `TE` (`$1,06`) için `$5,00` altı elemesini ilk aşamada doğru koydu; `EMXC`'yi ETF olarak ayırdı; `10.12.2026` fiyatlarının `STALE` olduğunu ve `session_id / analysis_id / available_at` eksikliğinde sahte ID üretilmemesi gerektiğini doğru vurguladı; `WAIT("DATA_QUALITY")` ve 8 kilidi eksiksiz işledi.
- **Hatalar ve Eksikler:**
  1. **Dosya Tamamlanmamış / Ad Uyuşmazlığı:** Depoda yalnızca `Aşama 1` bulunmaktadır (`14122026_CHADGPT_v2.md` yoktur). Başlıkta hedef dosya `14122026_CHATGPT.md` yazılırken depodaki dosya `14122026_CHADGPT.md` adındadır (`PROMPT_CHADGPT` / diğer promptlar arası isim tutarsızlığı).
  2. **Kritik Aritmetik ve Para Birimi Hatası (`§7.2`):** Kullanıcının portföy satırlarındaki ilk dolar tutarının hisse fiyatı olduğunu fark edemeyip (`270,22 + 166,05 + 689,63 + 129,40 = $1.255,30`) bunu MTM toplamı sanmış (`+$915,21 = $2.170,51`), ayrıca `₺2.360,85` TL tutarını `$2.360,85` USD yatırım toplamı olarak yazıp `$190,34` hayali bir fark hesaplamıştır. Doğru MTM toplamı `$272,70 + $230,84 + $214,58 + $207,13 = $925,25` + `$915,21` nakit = **`$1.840,46`**'dır.

### 3.2. A1 (`14122026_GOOGLE.md`) — Statü: `PARTIALLY_VERIFIED` *(En Güçlü Ampirik Taban)*
- **Doğru Yaptıkları:** Tüm 5 ajan içinde birincil veri doğrulamasını gerçekten yapan tek ajandır. `43` şirket için SEC EDGAR CIK ve güncel `10-K / 10-Q / 8-K / 6-K` dosyalarını doğrulamış; Nasdaq SIP vs Yahoo EOD kapanış farkını ölçerek `25` aday + `SKHY` için `<= %0,20` (`PASS`), `ACCV/YARW/TE` için `> %0,20` (`CONFLICT`) tespiti yapmış; `SKHY` için Citibank `1:10` ADS (`CUSIP 78392B206`, `109 < 252` gün) 5-nokta denetimini çıkarmış; `MU` `17.12.2026` bilanço karartmasını (`EARNINGS_BLACKOUT_DAYS=5`), `CRM` (`-10,36%`) ve `GLXY` (`-10,93%`) `>%10` gaplerini, `CRWV / TTMI / INTC` `>%5` gaplerini doğru yakalamış; `$1.840,46` görünür USD ve canlı `USD/TRY ≈ 51,18` üzerinden `~₺13.600` mutabakat açığını doğru hesaplamıştır.
- **Hatalar ve Eksikler:**
  1. `macro_quality_status` alanını `NOT_PROVIDED` bırakarak makro veriyi sonraki ajanlara devretmiştir.
  2. `Bölüm 78.3` kapsamındaki önümüzdeki **24 aylık borç vade duvarı**, değişken faizli borç payı ve **kullanılabilir kredi limiti (`revolver`)** dipnot kalemlerini çoğu şirket için tam XBRL/HTML dipnotundan çıkaramamıştır (`MISSING`).
  3. `ETR, LNT, AEE` için XBRL Q3 veri gecikmesini şirket IR bültenleriyle yamamıştır (`SECONDARY_IR_PATCH`).
  4. Kaynakçada kanonik `ArfezAI/ARFEZ_AI_v6.2.1_FINAL` yanında yetkisiz alternatif bir depo URL'si (`arfezai57-design/...`) de anmıştır.
  5. **Önemli Not — Portföy P&L Yorumu (`§2.1`):** A1'in `-$24,29 (-%8,18)` gibi sütunları doğrudan toplam K/Z gibi sunmasına karşılık A4'ün aritmetik kontrolü `272,70 / (1 - 0,0818) = 297,00` (`fark -$24,30`) eşitliğini göstermiştir; yani bu sütunun **günlük/dönemlik P&L mi yoksa başlangıç maliyetine göre K/Z mi olduğu kesin değildir** (`RECONCILIATION_REQUIRED`).

### 3.3. A2 (`14122026_GOOGLE_2.md`) — Statü: `NOT_INDEPENDENTLY_VERIFIED` / `CONFLICT`
- **Doğru Yaptıkları:** `NYSE + S&P 500` ayrımını (`CRM, COF, ETR, AEE` geçer; `CCJ, ITT, BWA, CRBG, OGE, AA, CLS, ALH, NATL, DPC, SUNB, BXMT` elenir) doğru kurmuş; `SKHY` 6-adım ADR/ADS yapısını, `MU` `17.12.2026` bilanço karartmasını ve `Bölüm 78.3` sektör adaptörü eşlemelerini (Banka `COF` → Excess Return/DDM, Altyapı `ETR/AEE/LNT/XEL` → EV/RAB, Emtia `CENX` → Mid-Cycle) doğru belirlemiştir.
- **Hatalar ve Eksikler:**
  1. **Bağımsızlık & Kaynak Eksikliği:** Kendi yazım anında `A0` ve `A1` dosyalarının eksik olduğunu beyan etmiş (kör denetim yapamamış), ayrıca A1 ile aynı `Google/Gemini` sağlayıcı ailesindendir (`ODR-12` gereği tek sağlayıcı rol ayrımı bağımsız sağlayıcı doğrulaması sayılmaz).
  2. **Temel Görev Eksikleri:** A2'nin ana uzmanlık alanı olan **şirket bazlı `DCF`, tam `EV → Equity` köprüsü, `S_fund`, `S_val` ve `S_news`** hesaplarının hiçbirini üretmemiş (`MISSING/NOT_COMPUTED`), çoğu hisse için kesin `20G ADV` serisini de temin edememiştir (`DOĞRULAMA_GEREKLİ` bırakılmıştır).
  3. **Kritik Şartname Yorumu Hatası (`EDGE 0.002`):** `ENABLE_ASYMMETRIC_TPSL=false` iken `MIN_EDGE_SAFETY_MARGIN = 0.002` kuralını aktif gibi dayatmıştır. Oysa kanonik `§79B.2` gereği `asymmetric_tpsl_active=false` iken eşik **`P50_net < 0`**'dır; `0.002` yalnızca asimetrik modun 3 koşulu sağlandığında devreye girer.
  4. **Mutabakat ve Depo Hatası:** A4'e devrettiği portföy özetinde `₺107.844,26` toplamını `$1.840,46` ile uzlaştırmamış, ayrıca kaynaklarda ilgisiz bir depo URL'si (`omeralbayrak-star/ARFEZ-AI`) zikretmiştir.

### 3.4. A3 (`14122026_QWEN.md`) — Statü: `REWORK_REQUIRED` / `NOT_COMPUTABLE`
- **Doğru Yaptıkları:** Python/ML runtime olmadan `P10/P50/P90`, `DIR/RET/CLS` ve indikatör üretilmeyeceğini beyan etmiş; `ACHR/TE` (`<$5`) ve `EMXC` (ETF) elemelerini, `3M` ufkunun kanonik dışı olduğunu ve `SL/EXIT` çıkışlarında `TWAP/VWAP` yasağını (`MKT / STOP_MKT`) doğru yazmıştır.
- **Kritik Hatalar ve İhlaller:**
  1. **Sıfır Ampirik Veri:** Hiçbir hisse için güncel OHLCV, `EMA(20)`, `SMA(50/200)`, `RSI(14)`, `MACD`, `ATR(14)` veya `20G ADV` çekmemiştir; hatta `14122026_QWEN.md` bir `A3` şablonundan ibarettir.
  2. **Kanonik Olmayan Rejim Tahmini (`61.16` / `76.10A` İhlali):** VIX, SPY, DXY, US10Y `NOT_PROVIDED` iken yalnızca portföydeki +%8/-%8 kâr-zarara bakarak **`market_regime = NEUTRAL`** çıkarımı yapmıştır — bu tamamen geçersiz ve kanun dışıdır.
  3. **Ağırlık ile Skoru Karıştırma:** Tabloda `S_Regime` skorunu **`16.13`** yazmıştır (`w = 0.1613` SAT motoru rejim ağırlığıdır, skor değildir!).
  4. **Evren ve Bayrak Hataları:** `SKHY`'yi yanlış biçimde `VALID_CORE` işaretlemiş; `CRM/GLXY/MU` `76.8` gap/bilanço blokajlarını yakalayamamış; `GLXY, RUN, PAYO, BGC, ALH` hisselerini kanıtsız biçimde *"muhtemelen <$20M / OTC"* diye gruplamış; `CCJ, ITT, BWA, CRBG, OGE, AA, CLS, NATL, DPC, SUNB, BXMT` NYSE S&P 500 dışı hisselerini elememiştir.
  5. **Yanlış `SPEC_CONFLICT` Kaydı:** `SLIPPAGE_BP` konusunu çözülmemiş `SPEC_CONFLICT` yazmıştır; oysa `P0-02` ile `ARFEZ_AI_v7.0.md`'de çözülmüş bir konudur (`0.0005` oransal baz puan).

### 3.5. A4 (`14122026_ZAI.md` & `Markdown 14122026_ZAI.md`) — Statü: `PARTIALLY_VERIFIED` / `CONFLICT`
- **Doğru Yaptıkları:**
  1. Portföydeki `$925,25 + $915,21 = $1.840,46` yapısını ve günlük P&L aritmetiğini (`MTM_t / (1+r)`) ilk doğru çözen ajandır (`₺107.844,26` & `-%87,48` için `RECONCILIATION_REQUIRED`).
  2. Tüm 4 pozisyonun `%7/%10` `MAX_POSITION_WEIGHT` ihlallerini (`GOOGL %14,82`, `DDOG %12,54`, `META %11,66`, `SKHY %11,25`) ve `Communication Services` `%26,48 > %25` `MAX_SECTOR_WEIGHT` ihlalini eksiksiz tespit etmiştir.
  3. Python runtime yokken `VaR / ES`, `60G korelasyon` ve stop-loss fiyatı üretmeyerek (`NOT_COMPUTED_BY_AGENT`) `Bölüm 74.4`'ü tam korumuştur; `COLD_START_LOCK`, `79B.2` (`P50_net < 0` vs `0.002`) ayrımı ve gerçek `SPEC_CONFLICT` (`Spread_avg` ve `WEEKLY_LOSS_STRUCTURAL`) tespiti mükemmeldir.
- **Kritik Hatalar ve Eksikler:**
  1. **Eski 2024–12 Hafızası Kaynaklı Ağır Evren & Şirket Hallüsinasyonları:** Canlı SEC/borsa doğrulaması yapmadığı için:
     - **5 Yanlış S&P 500 Onayı:** `CCJ`, `BWA`, `CLS`, `OGE`, `AA`'yı *"S&P 500 bileşeni / ELIGIBLE"* saymıştır (`5`'i de **NYSE S&P 500 dışı**dır!).
     - **9 Yanlış S&P 600 / Küçük Ölçek Etiketi:** `CRWV, TTMI, BGC, CENX, SONO, RUN, VRNS, SYNA, ABCL` için *"S&P SmallCap 600"* uydurmuş; `GLXY`'yi yalnızca Kanada `TSX` sanmıştır (Mayıs 2025'ten beri `NASDAQ` üyesidir).
     - **4 Şirket Kimliği Hallüsinasyonu:** `NATL`'ı *"National Instruments / NI"* (gerçekte **NCR Atleos**), `DPC`'yi *"Duck Creek"* (gerçekte **Dauch Corp**, eski American Axle), `ALH`'ı *"Air T"* (gerçekte **Alliance Laundry Holdings**), `ACCV`'yi *"AccuVein"* (gerçekte **Accelevation / Accelsius Holdings**) sanmıştır; `SKHY`'yi de `UNKNOWN` bırakmıştır.
  2. **Eski `USD/TRY` Varsayımı & Tarih Yazım Hatası:** Aralık 2026 `USD/TRY` kurunu `40–45` varsaymıştır (gerçekte `~51,17–51,21`); `§1` ve `§10`'da dosya adlarını yanlışlıkla `12122026_*` yazmıştır; `MU` `17.12.2026` bilanço black-out'unu atlamıştır; GitHub'a aynı dosyayı hem `14122026_ZAI.md` hem `Markdown 14122026_ZAI.md` olarak çift yüklemiştir.

---

## 4. Ajanlar Arası Çelişki ve Mutabakat Tablosu

| Konu / Alan | A0 (`CHADGPT`) | A1 (`GOOGLE`) | A2 (`GOOGLE_2`) | A3 (`QWEN`) | A4 (`ZAI`) | **A5 (`GEMINI`) Nihai Hakem Kararı** |
|---|---|---|---|---|---|---|
| **Görünür USD Portföy Toplamı** | `$2.170,51` *(fiyatları topladı — HATA)* / `$2.360,85` | **`$1.840,46`** (`$925,25` + `$915,21`) | `$925,25` MTM + `$915,21` nakit (toplamadı) | Hesaplamadı | **`$1.840,46`** (`$925,25` + `$915,21`) | **`$1.840,46` (`$925,25` MTM + `$915,21` nakit)**. A0'ın `$1.255,30` / `$2.360,85` toplamı aritmetik/birim hatasıdır. |
| **TRY Bakiye (`₺107.844,26`) & Kur Mutabakatı** | `RECONCILIATION_REQUIRED` | Canlı `USD/TRY ≈ 51,18` → `~₺94.194` (`~₺13.6k` açık) | Çözmedi | İncelemedi | `USD/TRY = 40–45` varsayıp `$855–$1.241` açık yazdı *(kur eski)* | **Canlı `USD/TRY ≈ 51,17–51,21` (`~₺94.180–94.250`)**; beyan edilen `₺107.844,26` ile **`~₺13.600` (`~$266`) açıklanamayan fark + `-%87,48` belirsizliği** → **`RECONCILIATION_REQUIRED` (`79.3`)**. |
| **`SKHY` Kimliği ve Statüsü** | Belirsiz (`UNKNOWN`) | `SK hynix` `1:10` Citibank ADS (`109<252g`), FPI `6-K` | `SK Hynix` `10:1` ADS (`~108<252g`), `DOĞRULAMA_GEREKLİ` | Yanlış: `VALID_CORE` | Yanlış: `UNKNOWN` | **DOĞRULANDI (`A1/A2` uyumlu):** `SK hynix Inc.` NASDAQ `1:10` Citibank ADS (`CIK 0002120882`, `109 < 252g`, `KRW` kur riski). Yeni alıma kapalı; mevcut portföyde `DOĞRULAMA_GEREKLİ`. |
| **NYSE `S&P 500` vs `S&P 500` Dışı (`12` Hisse)** | Doğrulanmadı | `CRM, COF, ETR, AEE` **GEÇER**; `CCJ, ITT, BWA, ALH, NATL, CLS, CRBG, OGE, AA, DPC, SUNB, BXMT` **ELENİR** | A1 ile tam mutabık (`4` geçer, `12` elenir) | Elemedi / karıştırdı | `CCJ, BWA, CLS, OGE, AA`'yı yanlışlıkla S&P 500 saydı | **A1 & A2 KESİN DOĞRU:** Yalnız `CRM, COF, ETR, AEE` NYSE+S&P 500 üyesidir; diğer `12` NYSE hissesi (artı `ACHR, TE`) **`UNIVERSE_OUT_OF_SCOPE`** elenir. |
| **`NASDAQ` Küçük/Yeni Hisseler (`YARW, BCBP, ACCV, GLXY, ABCL, PAYO`)** | Doğrulanmadı | `YARW` (`$3,88M`), `BCBP` (`$3,17M`), `ACCV` (`48g/$14,76M`) **ELENİR**; `GLXY, ABCL, PAYO` NASDAQ `>$20M` | A1 ile uyumlu (`GLXY/ABCL` ek ADV teyidi istedi) | Hepsini `OTC/<$20M` şüphesiyle karıştırdı | `ACCV` yanlış şirket; `GLXY` yanlış TSX-only; 9 hisse S&P600 | **A1 DOĞRU:** `YARW, BCBP, ACCV` elenir (`18` evren dışı tamamlanır); `GLXY` NASDAQ (`$112M` ADV) fakat `-10,93%` gap uyarılı; `ABCL` (`$28,32M`) & `PAYO` (`$21,58M`) yapısal uyumlu ancak düşük tamponlu. |
| **`MU` Bilanço Karartması (`76.8`)** | Bildirmedi | **`17.12.2026`** bilanço (`<= 5 iş günü` → `BLACKOUT_ACTIVE`) | **`17.12.2026`** (`3` iş günü → `BLACKOUT`) | Bildirmedi | Atladı | **`MU` `BLACKOUT_ACTIVE` (`WAIT("EVENT_OR_REGIME_LOCK")`)** — `17.12.2026` Q1 FY27 bilançosu `14.12`'e `3` iş günü mesafededir. |
| **Piyasa Rejimi (`market_regime`)** | `MISSING / NOT_PROVIDED` | Makro veri sağlamadı | Tam makro analizi üretmedi | Hatalı: `NEUTRAL` | `UNKNOWN` (A1/A3 eksik) | **Makro/Rejim: `HIGH_VOLATILITY / RISK_OFF` Sınırında** (`VIX ~23,25–23,60`, hafta içi `>26`, `SPY < SMA50`, `QQQ < SMA50/200`, `NH-NL < 0`); deterministik `market_regime` **`NOT_COMPUTABLE` (`RUNTIME_UNVERIFIED`)**. |
| **`MIN_EDGE_SAFETY_MARGIN = 0.002`** | Aktif değil | Belirtmedi | Hatalı: Aktif kural saydı | Belirtmedi | Doğru: `79B.2` gereği pasif (`P50_net < 0`) | **A4 DOĞRU (`§79B.2`):** `ENABLE_ASYMMETRIC_TPSL=false` iken eşik `P50_net < 0`'dır; `0.002` yalnızca asimetrik modda uygulanır (`SPEC_CONFLICT` değildir). |
| **Diğer Ajan Dosyalarının Erişilebilirliği** | Yalnız Stage 1 var | `A0` yok dedi | `A0/A1` yok dedi | `A0/A1/A2` yok dedi | `A0..A3` yok dedi (`12122026_*` typo) | **Zamanlama Farkı:** Rapor yazım anlarında dosya eksikliği beyanı anlaşılabilir; **ancak `2026-12-13` denetim anında 5 raporun tümü GitHub'da mevcuttur** (A0 yalnız Stage 1). |

---

## 5. Makroekonomik Analiz

*(Kanonik kural: `ARFEZ_AI_v7.0.md` `Bölüm 74.4`, `76.9` ve `78.6`. Bu bölümde tüm birincil makro veriler doğrudan doğrulanmıştır; ancak deterministik Python/SQL motoru çalışmadığından `S_macro_regime` ve `S_cross_asset` sayısal puanları elle hesaplanmamış, `NOT_COMPUTABLE / RUNTIME_UNVERIFIED` bırakılmıştır. Ayrıca Kasım 2026 `INDPRO` [Sanayi Üretimi] `16.12.2026 09:15 EST`'de açıklanacağı için `macro_quality_status = PARTIAL_DELAYED` statüsündedir.)*

### 5.1. Doğrulanmış Birincil Makro Göstergeler Tablosu (`2026-12-11` EOD / `2026-12-13` UTC)

| Kategori | Gösterge / Seri | Doğrulanmış Değer | Yayın / Kesim Tarihi | Birincil Kaynak | `78.6` Rolü (`Zorunlu Girdi` vs `Makro Bağlam`) |
|---|---|---|---|---|---|
| **Para Politikası** | Fed Politika Faizi (`FFTR`) | **`%4,00 – %4,25`** (`+25 bp` artış, `12–0` oy) | `2026-12-09` (efektif `12-10`) | Federal Reserve FOMC | Makro Bağlam (2027 medyan dot `%4,6`; ek sıkılaşma riski) |
| **Likidite (`H.4.1`)** | Fed Bilançosu (`WALCL`) / `TGA` / `ON RRP` | **`$6,693T`** / **`~$871,7B`** / **`~$1B`** (`~$481M`) | `2026-12-09` (yayın `12-10`) | Federal Reserve `H.4.1` | Makro Bağlam — Türetilen Net Likidite `~$5,79T`; RRP tabanda, TGA dalgalı |
| **Enflasyon (`CPI`)** | ABD Manşet TÜFE / Çekirdek TÜFE (`Kasım 2026`) | **`-0,1% MoM` (`+3,7% YoY`)** / **`+0,2% MoM` (`+2,9% YoY`)** | `2026-12-10` | US BLS | Makro Bağlam (`78.6` doğrudan formül girdisi değil; enerji `-4,6%` düşerken hizmet/çekirdek yapışkan) |
| **Enflasyon (`PCE`)** | Çekirdek PCE (`Ekim 2026`) | **`+0,3% MoM` (`+3,3% YoY`)** | Ekim kesiti | US BEA | Makro Bağlam (Eylül `%3,1`'den hızlandı; Fed'in %2 hedefinin belirgin üzerinde) |
| **İstihdam (`PAYEMS`)** | Tarım Dışı İstihdam / İşsizlik (`Kasım 2026`) | **`-6.000`** (`NFP` negatif/yatay) / **`%4,0`** | `2026-12-04` | US BLS | Makro Bağlam (İstihdam momentumu soğurken enflasyon yüksek seyrediyor) |
| **Büyüme & Üretim** | `Q3 2026` GSYH (2. tah.) / `INDPRO` (`Ekim 2026`) | **`+%4,3` yıllık** / **`-0,4% MoM` (`CapUtil %76,4`)** | `Q3` / `2026-11-17` | BEA / Fed `G.17` | Makro Bağlam — **Kasım `INDPRO` `16.12.2026`'da açıklanacak (`PENDING_RELEASE`)** |
| **Faiz & Getiri Eğrisi** | `US10Y` / `US2Y` / `US1M` (`T-Bill 4W`) | **`%4,88`** / **`%4,74`** / **`%4,29`** (`DTB4WK ~%4,10`) | `2026-12-11` EOD | US Treasury | **`10Y - 2Y = +14 bp` (`+0,14%`)** → **`S_macro_regime` ZORUNLU GİRDİSİ** |
| **Kredi Spreadi** | `ICE BofA US HY OAS` (`BAMLH0A0HYM2`) | **`%3,48 – %3,76`** (`348–376 bp`, Aralık başı `417 bp` zirve) | `2026-12-11` | ICE BofA / FRED | **`S_macro_regime` ZORUNLU GİRDİSİ** (`S_cross_asset` kredi/bütçe ile ilişkili) |
| **Volatilite & Dolar** | `CBOE VIX` / `DXY` | **`23,25 – 23,60`** (hafta içi `>26,2`) / **`~105,50`** (zirve `105,76`) | `2026-12-11` EOD | CBOE / FX | **`VIX` `S_macro_regime` ZORUNLU GİRDİSİ** (`78.6`); `DXY` (`~+1,85σ..+2,15σ`) rejim modifikatörü sınırında |
| **Emtia** | `WTI` / `Brent` / `Altın` / `Bakır` / `Uranyum` | **`~$77,20`** (`-6%`) / **`~$84,77`** / **`~$3.720–3.731`** / **`~$5,39/lb`** / **`~$90/lb`** | `2026-12-11` | Piyasa EOD | Makro & Sektör Maliyet/Gelir Bağlamı |

### 5.2. Makro Nedensellik Zincirleri (`Neden → Fiyat` Aktarım Mekanizması)

1. **Şahin Fed (`%4,00–%4,25` + `2027` `%4,6` Dot) + Yapışkan Çekirdek PCE (`%3,3`) & Soğuyan NFP (`-6k`) Zinciri:**
   `Neden` (Yapışkan enflasyon karşısında 12–0 oyla gelen 25 bp faiz artışı ve 2027'de %4,6'lık yüksek terminal oran sinyali) → `Ekonomik Etki` (ABD 10Y tahvil faizinin `%4,88`'e, reel iskonto oranlarının ve `DXY`'nin `105,50` bandına yükselmesi; `10Y-2Y` makasının `+14 bp` ile neredeyse düzleşmesi) → `Sektör` (Yüksek durasyonlu yazılım/AI altyapısı `XLK/XLC` ile borçlu temiz enerji/küçük ölçekli biyoteknoloji üzerinde değerleme baskısı; net nakitli ve düzenlenmiş/enerji nakit akışlı sektörlerde görece korunma) → `Şirket` (Borç yenileme maliyeti yüksek `CRWV, RUN, INTC` ile kârsız `ABCL, VRNS` üzerindeki finansman yükünün artması) → `Kâr & Nakit Akışı` (WACC artışı nedeniyle uzun vadeli FCFF iskonto değerinin düşmesi, yüksek faiz gideri) → `Beklenti & Sermaye Akışı` (AI CapEx geri dönüş süresi sorgulanan büyüme hisselerinden `T-BILL_4W` [%4,10–%4,29], `XLE/XLP/XLV` ve nakde rotasyon) → `Fiyat` (`QQQ` ve `SPY`'nin `50G/200G` ortalamaların altına gerilemesi, `VIX`'in `23–26` bandında kalıcılaşması).

2. **Tükenen `ON RRP` Tamponu (`~$1B`) + Yüksek `TGA` (`~$871,7B`) Likidite Zinciri:**
   `Neden` (`ON RRP` tamponunun sıfıra yaklaşmasıyla Fed bilanço daralması/`TGA` artışının doğrudan banka rezervlerinden çekilmesi) → `Ekonomik Etki` (Piyasa net likiditesinin `~$5,79T` civarında sıkışması ve repo/kredi hassasiyetinin artması) → `Sektör` (Yüksek kaldıraçlı kripto/AI veri merkezi ve küçük ölçekli şirketlerde likidite priminin açılması; `HY OAS`'ın Aralık başında `417 bp`'e sıçraması) → `Şirket` (`GLXY, CRWV, RUN` gibi yüksek beta veya sermaye piyasasına bağımlı bilançolar) → `Kâr & Nakit Akışı` (Sermaye maliyeti ve seyrelme [dilution] riskinin artması) → `Beklenti & Sermaye Akışı` (Düşük likiditeli ve kârsız hisselerden kaçış, mega-cap bilançosu güçlü veya kısa vadeli nakde yakın enstrümanlara sığınma) → `Fiyat` (`12-03 / 12-04 / 12-07` tarihlerinde `CRWV, GLXY, TTMI, MU, SKHY`'de görülen `%5–%11`'lik sert aşağı boşluklar [gapler]).

3. **Enerji Fiyatlarındaki Sert Düşüş (`WTI ~$77,20`, `-6%`) & `Nov CPI` (`-0,1% MoM`) Ayrışması Zinciri:**
   `Neden` (Jeopolitik arz priminin gevşemesiyle petrolün tek seansta ~%6–%7 düşmesi) → `Ekonomik Etki` (Manşet enflasyon beklentisinde kısa vadeli rahatlama sağlasa da çekirdek hizmet/PCE katılığını kırmaya yetmemesi) → `Sektör` (Yılbaşından bu yana ~%40–43 lider olan `XLE`'de kısa vadeli kâr realizasyonu, ulaştırma/kimya/alüminyum `CENX` girdi maliyetlerinde kısmi gevşeme; fakat Fed'in `4,00–4,25%` şahin duruşunu bozmaması nedeniyle `XLRE/XLI/XLY` için erken faiz indirimi fiyatlanamaması) → `Şirket / Fiyat` (Kısa vadeli enerji tepkisi sınırlı kalırken endekste dar bir tepki yükselişi [Cuma `SPY +%0,25`], `RSP` `-%0,16` ve `IWM` `-%0,34` ile piyasa genişliğinin zayıf kalması).

---

## 6. Piyasa Rejimi Analizi

*(Dayanak: `ARFEZ_AI_v7.0.md` `Bölüm 76.10A`, `76.11.1`, `78.6`, `78A.6`)*

### 6.1. Kanıtlanmış Piyasa Yapısı ve Genişlik (`2026-12-11` EOD)

| Endeks / Rejim Girdisi | `2026-12-11` Kapanış | Günlük | Trend / Hareketli Ortalama Konumu (`252G` `SIP` Teyidi Gerektirir) | Rejim Anlamı (`76.10A`) |
|---|---|---|---|---|
| **S&P 500 / `SPY`** | `7.066,17` / **`$705,29`** | `+%0,25` (`SPY`) | **`SPY < SMA50 (~$748,92)`**; ikincil kaynaklarda **`SPY < SMA200 (~$735,34)`** *(1M/20D getiri beslemelerinde küçük çelişki var → `SIP` teyidi şart)* | Orta vadeli düşüş baskısı; `SPY < SMA200` teyit edilirse `RISK_OFF` kriteri güçlenir |
| **Nasdaq-100 (`QQQ`)** | **`$640,57`** | `+%1,26` | **`QQQ < SMA50 (~$690,73)`** VE **`QQQ < SMA200 (~$685,10)`** (~%20 zirveden düzeltme) | Teknoloji/Nasdaq ağırlıklı evrende yapısal düşüş trendi |
| **Nasdaq Composite** | `23.587,96` | `+%1,09` | `< SMA50 (23.995,01)` VE `< SMA200 (~24.455–25.244)` | Nasdaq genişliği zayıf |
| **Eşit Ağırlık (`RSP`) / Küçük Ölçek (`IWM`)** | `$211,91` (`RSP`) | `-%0,16` / `-%0,34` | `RSP` 1M `-4,8%`; küçük ölçekler faiz artışıyla baskıda | Kırılgan genişlik; yükseliş tabana yayılmıyor |
| **S&P 500 Genişliği & `NH-NL`** | `>50-SMA: ~%40,35` / `>200-SMA: ~%51,0` | — | Nasdaq `NH-NL` **`>70` ardışık seanstır negatif** | İçsel piyasa genişliği zayıf / satıcılı |
| **`VIX` & `DXY`** | **`23,25–23,60`** / **`~105,50`** | — | `VIX ∈ [22, 40]` (hafta içi `>26,2`); `DXY` 20G z-skoru `~+1,85σ..+2,15σ` | `HIGH_VOLATILITY` bandında; `VIX > 25` ve `DXY +2σ` modifikatörleri sınırda |

### 6.2. Rejim Sınıflandırması ve Çalışmayan Motor Kuralı
- **Niteliksel Piyasa Durumu:** `VIX ~23,25–23,60 ∈ [22, 40]` bandında olup `CRISIS_STRESS` eşiği (`VIX >= 40` veya `HY OAS > +150 bp / şok`) **tetiklenmemiştir**. Buna karşın `SPY` ve `QQQ`'nun 50G ortalamalarının (ve ikincil beslemelere göre 200G ortalamalarının) altında kalması, `>70` seans negatif `NH-NL` ve şahin FOMC (`%4,00–%4,25`) piyasayı **`HIGH_VOLATILITY` / `RISK_OFF` geçiş sınırında** konumlandırmaktadır.
- **Deterministik Motor Durumu (`74.4`):** `S_macro_regime` (`78.6`), `S_cross_asset` (`78.6`), `S_sector` (`78.7`), `S_Regime` (`78A.6`) ve kesin `market_regime` etiketi, 252 iş günlük doğrulanmış `SIP/FRED` zaman serileri üzerinden `arfez/` Python motoru çalıştırılmadan üretilemez (`NOT_COMPUTABLE / RUNTIME_UNVERIFIED`).
- **Eğer `RISK_OFF` Aktifleşirse Kanonik Etkisi (`76.11.1` / `79.6`):** Yeni AL işlemleri kısıtlanır/yüksek eşiğe bağlanır, `SAT` motorunda agresif savunma satırı (`M=2.5, α=0.65, trim_score=55, TRIM_25=1.0R..EXIT=4.0R`) uygulanır ve sermaye rotasyonu tamamen `T-BILL_4W`'ye kilitlenir. Bugün için zaten `COLD_START_LOCK` ve `DATA_QUALITY` nedeniyle yeni alım **kapalıdır**.

---

## 7. Sektör Analizi

*(Dayanak: `Bölüm 78.3` Sektör Adaptörleri ve `Bölüm 78.7` `S_sector` Yapısı — Yılbaşından `11.12.2026` kapanışına kadar doğrulanmış sektör ETF performansları ve nedensellik zinciri)*

| GICS Sektörü (ETF) | YTD (~`11.12`) | Son 1 Ay Eğilimi | Evrenimizdeki İlgili Hisseler | Nedensellik Zinciri (`Faiz + Likidite + Talep → Fiyat`) & `78.3` Adaptör Notu |
|---|---|---|---|---|
| **Energy (`XLE`)** | **`~+%40..%43`** (1. Lider) | Petroldeki `-%6` gevşemeyle kısa vadeli soluklanma | Evrende yok (`CCJ` NYSE S&P500 dışı elendi) | Arz kısıtı/jeopolitik prim YTD liderlik getirdi; petrolün `$77,2`'ye gevşemesi kısa vadeli momentum riskini artırıyor. |
| **Health Care (`XLV`)** | **`~+%18..%20`** (2. Lider) | Defansif dayanıklılık | `ABCL` (Biyoteknoloji, `DOĞRULAMA_GEREKLİ`), `YARW` (elendi) | Savunmacı büyük ilaç kârlarını korurken erken aşama kârsız biyoteknoloji (`ABCL`, `YARW`) yüksek reel faizden iskontolanıyor; `Cash Runway` kritik. |
| **Consumer Staples (`XLP`)** | **`~+%17`** (3. Lider) | İstikrarlı savunma | İzleme listesinde yok | Enflasyon geçişkenliği ve defansif nakit akışı `XLP`'yi yüksek faiz ortamında öne çıkarıyor. |
| **Materials (`XLB`)** | **`~+%14`** | Bakır `~$5,39/lb` destekli | `CENX` (Alüminyum), `AA` (elendi) | `CENX` **Adaptör 5 (Emtia/Döngüsel)** `Mid-Cycle EBITDA/FCF` ile izlenmeli; enerji maliyeti düşüşü marja destek verirken güçlü `DXY` (`105,5`) emtia fiyatını baskılar. |
| **Info Tech (`XLK`)** | **`~+%11+`** (1M `-2%..-5%` düzeltme) | AI CapEx finansman sorgusu + `QQQ < SMA200` | Portföy: `DDOG, SKHY`; İzleme: `MU, CRM, INTC, MCHP, CRWV, TTMI, VRNS, SYNA` | **İkili Ayrışma:** HBM/bellek (`MU, SKHY`) ve kârlı SaaS (`DDOG, CRM`) güçlü kâr marjına sahipken, yüksek borçlu/negatif FCF'li AI bulut (`CRWV`) ve yüksek CapEx'li (`INTC`) şirketlerde sermaye maliyeti sert ceza kesiyor (`12-03/04/07` `%5–%10+` gapler). |
| **Utilities (`XLU`) & Real Estate (`XLRE`)** | `XLU ~+%2,4` / `XLRE ~+%9,5` | Yüksek `US10Y (%4,88)` ile sınırlı | `ETR, AEE, LNT, XEL` (**Adaptör 5 Altyapı**); `BXMT` (elendi) | AI veri merkezi elektrik talebi düzenlenmiş `RAB` büyümesini desteklese de `%4,88` `US10Y` tahvil getirisi temettü/altyapı değerleme çarpanını sınırlar. |
| **Industrials (`XLI`)** | **`~+%8..%9`** | Faiz hassas alt dallar zayıf | `RUN` (`Güneş/Enerji Altyapısı`); `ACHR, TE, ITT, ALH, SUNB` (elendi) | `RUN` gibi konut güneş enerjisi iş modelleri proje borcu/vergi kredisi finansman maliyeti nedeniyle `%4,88` 10Y faizden doğrudan zarar görür. |
| **Financials (`XLF`)** | **`~+%2..%3`** | Yüksek kredi/piyasa oynaklığı baskısı | `COF` (**Adaptör 2 Banka**), `CG, TPG, BGC, GLXY, PAYO`; `BCBP, CRBG, NATL` (elendi) | Düz getiri eğrisi (`10Y-2Y = +14 bp`) net faiz marjını (`NIM`) zorlarken, tüketici kredi kalitesi (`COF` `NPL/NCO`) ve alternatif fon toplama/kripto volatilitesi (`CG, TPG, GLXY`) yakından izlenmelidir. |
| **Comm. Services (`XLC`) & Cons. Disc. (`XLY`)** | **`XLC ~-%5`** / `XLY ~-%2` (Sonuncu) | Düzenleyici/dava yükü + yüksek durasyon baskısı | Portföy: **`GOOGL`, `META`** (`%26,48`); İzleme: `SONO` (`XLY`), `BWA` (elendi) | `GOOGL` (`$20B+` tahvil & DOJ antitröst) ve `META` (`$18,59B` eyalet uzlaşma rezervi & Sınıf C ihraç planı) sektörü YTD en zayıf dilime itmiştir; portföyün `%26,48`'inin bu en zayıf sektörde yoğunlaşması ek risktir. |

---

## 8. Mevcut Portföyün Nihai Değerlendirmesi

### 8.1. Portföy Mutabakatı ve `RECONCILIATION_REQUIRED` (`79.3` / `AK-06`)

| Kalem | Kullanıcı Beyanı (`14.12.2026 DURUM`) | Doğrulanmış Matematik & Piyasa Kontrolü (`11.12.2026` EOD) | Denetim Kararı |
|---|---|---|---|
| **4 Açık Pozisyon MTM Toplamı (USD)** | `$272,70 + $230,84 + $214,58 + $207,13` | **`$925,25`** (`%50,27` görünür USD içinde) | Doğru toplandı |
| **Nakit Varlıklar** | `$915,21` + `₺0,43` | **`$915,21`** (`%49,73` görünür USD içinde; `₺0,43` ihmal edilebilir) | Doğru |
| **Görünür Toplam USD Equity** | — | **`$1.840,46`** (`$925,25 + $915,21`) | Baz equity (`NOT_RECONCILED`) |
| **Beyan Edilen Toplam Bakiye (TRY)** | **`₺107.844,26`** | Canlı `USD/TRY ≈ 51,17–51,21` ile `$1.840,46 = ~₺94.180–94.250` → **`~₺13.600` (`~$266`) Açık** | **`RECONCILIATION_REQUIRED`** |
| **Beyan Edilen `₺2.360,85 (-%87,48)`** | `tümü: ₺2.360,85 / -%87,48` | `-%87,48` toplam kümülatif zarar ise `LATCHED` tetikler; ancak mutabık olmayan ekran/dönem alanı olması muhtemel (`MTM_t / (1+r)` günlük P&L ile tutarlı) | **ANLAM BELİRSİZ — `RECONCILIATION_REQUIRED`** |

> **Önemli Muhasebe Bulgu Notu:** Kullanıcı tablosundaki `-$24,29 (-%8,18)`, `-$19,15 (-%7,66)`, `+$16,58 (+%8,38)` ve `+$9,13 (+%4,61)` tutarları, `MTM_t / (1 + r) = MTM_{t-1}` kontrolünde ±`$0,01` hata ile örtüşmektedir; buna rağmen **kesin alış tarihi, lot adedi, ortalama giriş maliyeti ve başlangıç `Stop_initial` seviyesi verilmediği için** açık pozisyonlarda `R_gain`, `Chandelier Exit`, `Profit Floor` ve `Exit_Risk_Score` **hesaplanamaz (`NOT_COMPUTABLE`)**.

### 8.2. Mevcut 4 Pozisyonun Ağırlık, Konsantrasyon, Temel ve Limit İncelemesi

*(Not: Tüm ağırlıklar görünür `$1.840,46` USD bazında hesaplanmıştır; `₺107.844,26` gerçek bakiye daha büyükse oranlar mutabakat sonrası güncellenmelidir.)*

| Sembol | Şirket / Borsa / Geçmiş | Beyan Fiyat → `11.12` Kapanış | Değer (USD) & Görünür Ağırlık | `79.6` Limit Kontrolü (`<=%7` / Core `<=%10`) | Sektör Ağırlığı (`<=%25`) | Birincil Temel / Risk Özeti (`A1` SEC & `A5` Doğrulama) | Nihai Portföy Değerlendirmesi |
|---|---|---|---|---|---|---|---|
| **`GOOGL`** | Alphabet Inc. (`NASDAQ`, `S&P 500`, `501g`) | `$270,22` → **`$268,85`** | **`$272,70`** (**`%14,82`**) | **İHLAL (`>%7` ve `>%10`)** | Comm. Services **`%26,48` (İHLAL `>%25`)** | `Q3` gelir `$127,58B` (`+24,7%`), net kâr `$26,47B`, `ROIC > WACC`; ancak `$20B+` tahvil/raf ihraçları (`424B2` `11-23`) ve DOJ antitröst riski mevcut. | **`HOLD / PYRAMIDING_DISABLED_PHASE_1`** + **`DATA_SANITY_GUARD_ACTIVATED`** + **`MAX_POSITION_WEIGHT & MAX_SECTOR_WEIGHT İHLALİ`** |
| **`DDOG`** | Datadog, Inc. (`NASDAQ`, `S&P 500`, `501g`) | `$166,05` → **`$165,35`** | **`$230,84`** (**`%12,54`**) | **İHLAL (`>%7` ve `>%10`)** | Info Tech `%12,54` *(SKHY hariç; SKHY dahil `%23,79`)* | `Q3` gelir `$1,197B` (`+35,2%`), brüt marj `%80,2`, net nakit; ancak `Q4` rehberliği (`~%25`) AI-native büyük müşteri yavaşlamasıyla temkinli. | **`HOLD / PYRAMIDING_DISABLED_PHASE_1`** + **`DATA_SANITY_GUARD_ACTIVATED`** + **`MAX_POSITION_WEIGHT İHLALİ`** |
| **`META`** | Meta Platforms (`NASDAQ`, `S&P 500`, `501g`) | `$689,63` → **`$687,34`** | **`$214,58`** (**`%11,66`**) | **İHLAL (`>%7` ve `>%10`)** | Comm. Services **`%26,48` (İHLAL `>%25`)** | `Q3` gelir `$64,60B` (`+26,1%`), fakat `$9,89B` dava yükü & `$18,59B` ABD eyalet savcıları uzlaşma rezervi + Sınıf C hisse ihracı / `1:1` bölünme planı (`12-08` `8-K`). | **`HOLD / PYRAMIDING_DISABLED_PHASE_1`** + **`DATA_SANITY_GUARD_ACTIVATED`** + **`MAX_POSITION_WEIGHT & MAX_SECTOR_WEIGHT İHLALİ`** |
| **`SKHY`** | SK hynix Inc. (`NASDAQ` `1:10` Citibank ADS, `FPI 6-K`, **`109g < 252g`**) | `$129,40` → **`$128,85`** | **`$207,13`** (**`%11,25`**) | **İHLAL (`>%7` ve `>%10`)** | Info Tech `%11,25` *(toplam IT `%23,79 <= %25`)* | HBM lideri (`Q3` KRW `104,62T` gelir), ancak `109 < 252` gün işlem geçmişi, `1:10` ADS saklama ücreti/kur (`KRW`) riski ve `12-04` `-6,03%` gap uyarısı (`76.8`). | **`HOLD / PYRAMIDING_DISABLED_PHASE_1`** + **`DATA_SANITY_GUARD_ACTIVATED`** + **`DOĞRULAMA_GEREKLİ (ADR/Tarihçe)`** + **`MAX_POSITION_WEIGHT İHLALİ`** |
| **USD Nakit** | Nakit (`CASH_DEFAULT = T-BILL_4W`) | — | **`$915,21`** (**`%49,73`**) | Uygun (Yüksek nakit tamponu) | — | `%49,73` USD nakit tamponu mevcut (`TL ₺0,43`). `PHASE_1` nakit getiri varsayımı `T-BILL_4W` (`~%4,10–%4,29`). | Ek alıma **`COLD_START` & `DATA_QUALITY`** nedeniyle kapalıdır. |

---

## 9. Takip Listesi Evren ve Aday Değerlendirmesi

40 izleme listesi sembolü `ARFEZ_AI_v7.0.md` `Bölüm 76.7`, `76.7.1`, `76.8` ve `EK-F` kurallarına göre aşağıdaki 3 gruba ayrılmıştır (tam liste §18'dedir):

1. **Faz-1 Evren Dışı Elenenler (`18` Sembol → `UNIVERSE_OUT_OF_SCOPE`):**
   - **ETF Enstrümanı (`1`):** `EMXC` (`$83,65`, NYSE Arca — tekil hisse değildir).
   - **Asgari Fiyat `< $5,00` + `NYSE S&P 500` Dışı (`2`):** `ACHR` (`$3,18`), `TE` (`$1,06`, ayrıca SIP/Yahoo farkı `+0,952% CONFLİCT`).
   - **`NASDAQ` Asgari Likidite `< $20M` veya Tarihçe `< 252g` Başarısızlığı (`3`):** `YARW` (`$13,84`, `20G ADV $3,88M`, diff `-1,143%`), `BCBP` (`$8,18`, `20G ADV $3,17M`), `ACCV` (`$11,28`, **`48g < 252g`**, `20G ADV $14,76M`, diff `+0,535%`).
   - **`NYSE` Kotasyonlu ve `S&P 500` Üyesi Olmayanlar (`12`):** `SUNB` (Sunbelt Rentals, ayrıca `199g < 252g`), `DPC` (Dauch Corp, ayrıca `119g < 252g`), `CCJ` (Cameco — Kanada FPI), `ITT` (`S&P MidCap 400`), `BWA` (`S&P MidCap 400`), `ALH` (Alliance Laundry Holdings), `NATL` (NCR Atleos — Brink's devralma süreci), `CLS` (Celestica — Kanada), `CRBG` (Corebridge Financial — MidCap 400), `OGE` (`S&P MidCap 400`), `AA` (Alcoa), `BXMT` (Blackstone Mortgage Trust — mREIT).

2. **Bilanço Karartması Altındaki Aday (`1` Sembol → `WAIT("EVENT_OR_REGIME_LOCK")`):**
   - **`MU` (Micron Technology — `NASDAQ / S&P 500`, `$756,75`, ADV `$26,37B`):** Temel ve likidite olarak Faz-1 evrenine tam uygundur; ancak **Q1 FY2027 bilançosu `2026-12-17` kapanış sonrasında** açıklanacaktır (`14.12.2026`'ya **`3` iş günü** <= `EARNINGS_BLACKOUT_DAYS = 5`). Ayrıca `12-07` `-6,18%` ve `12-04` `-5,47%` gap uyarısı taşır. Yeni alım **`EVENT_OR_REGIME_LOCK`** ile yasaktır.

3. **Yapısal Evren Kriterlerini Geçip `COLD_START` & `DATA_QUALITY` Kapısında Bekleyenler (`21` Sembol → `WAIT("COLD_START_LOCK")` / `WAIT("DATA_QUALITY")`):**
   - **`S&P 500` Üyeleri (`8`):**
     - `NYSE S&P 500` (`4`): **`COF`** (Bankalar adaptörü; sağlam likidite ancak `XLF/NIM` baskısı), **`ETR`** & **`AEE`** (Altyapı adaptörü; AI elektrik talebi pozitif fakat `US10Y %4,88` çarpan tavanı & Q3 XBRL gecikmesi), **`CRM`** (`12-03` **`-10,36%`** bilanço sonrası sert gap uyarısı `76.8`).
     - `NASDAQ S&P 500` (`4`): **`INTC`** (`12-04` `-5,11%` gap, `+17%` YoY seyrelme & yüksek CapEx negatif FCF baskısı), **`LNT` & `XEL`** (Altyapı adaptörü), **`MCHP`** (Yarı iletken döngüsel toparlanma adayı, veri teyidi bekler).
   - **`NASDAQ` `S&P 500` Dışı Uygun Adaylar (`13`):**
     - Yüksek Bilanço / Gap / Seyrelme Uyarılılar: **`CRWV`** (`12-04` `-7,51%` gap, `$3B` arz/seyrelme, negatif FCF & yüksek borç), **`GLXY`** (`12-03` **`-10,93%`** gap, yüksek volatilite/kripto betası), **`TTMI`** (`12-04` `-5,74%` & `12-07` `-5,24%` ardışık gapler), **`RUN`** (yüksek proje borcu / faiz duyarlılığı), **`VRNS`** (negatif GAAP EPS — `76.9/78.3` kuralı gereği dayanıklılık teyidi şart), **`SYNA`** (onsemi birleşme oyu + negatif Q1 OCF), **`ABCL`** (Kanada merkezli NASDAQ beyancısı, negatif EPS, `DOĞRULAMA_GEREKLİ`).
     - Standart / İzlenecekler: **`CG`**, **`TPG`** (alternatif varlık yönetimi — adaptör teyidi), **`BGC`**, **`CENX`** (Adaptör 5 Emtia), **`SONO`**, **`PAYO`** (OCC banka onayı pozitif, ancak `20G ADV $21,58M` ile `$20M` eşiğinin hemen üzerinde kırılgan tampon).

---

## 10. AL Kararları

- **Aktif `BUY_CANDIDATE` Sayısı:** **`0`** (Hiçbir hisse için `AL` kararı ve `BUY_CANDIDATE` üretilmemiştir).
- **Red / Bekletme Gerekçeleri (`Bölüm 76.9`, `79.2`, `79.3`, `79.6`):**
  1. `CALIBRATION_MODE = COLD_START` altında `P10 / P50 / P90` ile `DIR >= 60`, `RET >= 55`, `CLS >= 65` olasılıkları `NOT_AVAILABLE` durumundadır (`COLD_START_LOCK`).
  2. Çalışır `arfez/` Python/SQL motoru olmadığı için `ARFEZ_Score` (`> 55`), `S_tech`, `S_fund`, `S_val`, `S_macro_regime`, `S_cross_asset`, `S_sector` ve `ATR/Yapısal Stop` mesafesi `NOT_COMPUTABLE` durumundadır.
  3. Portföy bakiyesi `RECONCILIATION_REQUIRED` kilidindedir (`₺107.844,26` vs `$1.840,46`), `10.12.2026` fiyat seti `STALE`dir ve makro `INDPRO` Kasım verisi henüz yayımlanmamıştır (`WAIT("DATA_QUALITY")`).
  4. Mevcut 4 pozisyonun tamamında `ENABLE_PYRAMIDING = false` kilidi ek alımı kesin biçimde yasaklar (`HOLD / PYRAMIDING_DISABLED_PHASE_1`).
  5. `MU` ek olarak `17.12.2026` bilançosu nedeniyle `WAIT("EVENT_OR_REGIME_LOCK")` altındadır.

---

## 11. SAT / HOLD / TRIM / EXIT Kararları

- **Mevcut 4 Pozisyon (`GOOGL, DDOG, META, SKHY`) İçin Uygulanan Karar:**
  - **Teknik & Sayısal SAT Motoru Durumu (`Bölüm 79A`):** Çalışır Python motoru, giriş maliyeti, başlangıç riski (`R_0`), pozisyon tepe fiyatı (`H_peak`), 252G `OHLCV` ve `60G` korelasyon serisi bulunmadığından `Exit_Risk_Score`, `Chandelier Exit`, `Profit Floor (R_gain)` ve `79A.3` teknik kırılım koşulları **`NOT_COMPUTABLE / RUNTIME_UNVERIFIED`** durumundadır.
  - **Zorunlu Güvenlik Davranışı (`Data Sanity Guard` & `Bölüm 79.3` / `80A.4`):** Eksik/uzlaşmamış veri veya çalışmayan motor varken yapay `EXIT` / `TRIM` veya uydurma stop tetiği üretilmesi **kesinlikle yasaktır**. Bu nedenle 4 pozisyon için mekanik motor kararı **`HOLD + SAT_DATA_WARNING + DATA_SANITY_GUARD_ACTIVATED`** (`PYRAMIDING_DISABLED_PHASE_1`) olarak kilitlenir.
  - **Zorunlu Yönetişim / Risk Aksiyonu (`ACTION_REQUIRED` — Otomatik Satış Emri Değil!):**
    - Tüm 4 pozisyon görünür `$1.840,46` equity içinde **`%11,25 – %14,82`** ağırlıkla `%7` (Core `%10`) **`MAX_POSITION_WEIGHT` limitini aşmaktadır**.
    - `GOOGL + META` toplamı **`%26,48`** ile **`%25` `MAX_SECTOR_WEIGHT` limitini aşmaktadır**.
    - `SKHY` ayrıca `109 < 252` gün NASDAQ geçmişi ve `1:10` ADR yapısıyla `DOĞRULAMA_GEREKLİ` statüsündedir.
    - **Kullanıcı Aksiyon Planı (Canlı Emir Yok):** (1) Broker ekstresinden kesin lot, ortalama alış maliyeti ve `₺107.844,26` vs `$1.840,46` farkı mutabık kılınır; (2) Mutabakat sonrası ağırlık ihlalleri devam ediyorsa kullanıcının manuel onayıyla `GOOGL` / `META` (`Comm. Services`) ve diğer ihlaller için kademeli ağırlık indirimi değerlendirilir; serbest kalacak nakit `ENABLE_CAPITAL_ROTATION=false` gereği yalnızca **`T-BILL_4W` (`CASH_DEFAULT`)** nakit tamponunda tutulur.

---

## 12. Giriş, Stop-Loss ve Kâr-Al Durumu

*(Dayanak: `Bölüm 74.4`, `79.1`, `79B.2`, `80`)*

| Parametre / Alan | Mevcut Durum (Tüm 44 Sembol) | Kanonik Kural & Gerekçe |
|---|---|---|
| **Giriş Fiyatı (`Entry`) & Emir Tipi (`AL`)** | `NOT_APPLICABLE` (`0` AL adayı) | `COLD_START_LOCK` + `DATA_QUALITY` nedeniyle giriş yok. Normal şartlarda Faz-1 `AL` için `EOD`: `LIMIT`, `Intraday`: `VWAP`. |
| **`ATR(14)`, `Stop_ATR`, `Stop_struct`, `Stop_active`** | **`NOT_COMPUTABLE` (`RUNTIME_UNVERIFIED`)** | 252G doğrulanmış `SIP` `OHLCV` ve Python motoru olmadan stop fiyatı uydurulması `74.4` ihlalidir. |
| **Kâr-Al (`Target_raw` / `TP`) & `ENABLE_ASYMMETRIC_TPSL`** | **`false` (`Stop_buffer=0`, `TP_offset=0`, `Effective_RR_Net=null`)** | Üçlü uyumluluk kilidi aktif (`79B.2`). Asimetrik mod kapalıyken `0.002` kenar eşiği uygulanmaz (`P50_net < 0` geçerlidir). |
| **Çıkış / Stop Emir Tipi (`SL / EXIT`)** | `MKT` veya `STOP_MKT` *(yalnız ilke bilgisi; bugün emir YOK)* | `Bölüm 79.2` / `80` gereği acil `SL/EXIT` emirlerinde `TWAP/VWAP` **yasaktır**. |
| **`Chandelier Exit` & `Profit Floor` (`SAT`)** | **`NOT_COMPUTABLE` (`MISSING_ENTRY_STATE`)** | Portföy pozisyonlarının alış maliyeti, `H_peak` ve `R_0` bilgisi verilmemiştir (`PortfolioStateStore` yok). |

---

## 13. Portföy Risk ve Kill Switch Değerlendirmesi

| Risk / Kill Switch Metriği | Hesaplanan / Doğrulanmış Değer | Kanonik Eşik (`ARFEZ_AI_v7.0.md`) | Durum / Karar |
|---|---|---|---|
| **Portföy Toplam Equity & Nakit** | Görünür `$1.840,46` (Nakit `$915,21` = `%49,73`) vs Beyan `₺107.844,26` | Mutabakat tam olmalı (`79.3`) | **`RECONCILIATION_REQUIRED`** (`~₺13.600` kur/kayıt farkı) |
| **Tekil Pozisyon Ağırlığı (`MAX_POSITION_WEIGHT`)** | `GOOGL %14,82`, `DDOG %12,54`, `META %11,66`, `SKHY %11,25` | `<= %7,0` (Core `<= %10,0`) (`79.6`) | **`4/4 BREACH` (İHLAL)** — Yeni alım kapalı; mutabakat sonrası manuel dengeleme gerekir |
| **Sektör Konsantrasyonu (`MAX_SECTOR_WEIGHT`)** | `Comm. Services`: **`%26,48`** (`2` hisse); `Info Tech`: `%23,79` (`DDOG+SKHY`) | `<= %25,0` & `<= 4` hisse (`79.6`) | **`BREACH` (`Comm. Services` +%1,48 aşım)** |
| **Pozisyon Sayısı & Faktör Limiti** | `4` pozisyon; `Interactive Media %26,48` | `<= 12` pozisyon; Faktör `<= %30,0` | Uygun sınır içinde |
| **Tarihsel `VaR_95` / `VaR_99` / `ES_99` (`252G`)** | **`NOT_COMPUTED_BY_AGENT` (`RUNTIME_UNVERIFIED`)** | `ES_99` / `VaR` bütçesi (`79.6`) | Python motoru ve 252G `SIP` serisi olmadan hesaplanamaz |
| **60G Maksimum Korelasyon & Kriz Korelasyonu** | **`NOT_COMPUTED_BY_AGENT` (`RUNTIME_UNVERIFIED`)** | `ρ_max > 0,75` ise `Q_corr = 0,50` (`86.5` / `85.1`) | Python motoru yok (`GOOGL+META` ve `DDOG+SKHY` ikililerinde yüksek eş-hareket riski niteliksel olarak işaretlendi) |
| **Stres Testleri (GFC 2008 / COVID 2020 / Tech 2022)** | **`NOT_COMPUTED_BY_AGENT`** *(Niteliksel uyarı: `%50,27` tekil teknoloji/iletişim riski 2022 tipi faiz şokunda sert düşüşe açıktır; `%49,73` nakit tamponu zararı yarılar)* | `79.6` / `EK-E.2.5.3` | Sayısal senaryo çıktısı `arfez/` gerektirir |
| **Kill Switch (`Günlük -%3` / `Aylık -%8` / `MaxDD -%15`)** | Görünür günlük P&L toplamı `-$17,73` (`~-%0,96` görünür USD'de); **ancak beyandaki `-%87,48` alanı belirsiz!** | Günlük `<= -%3`, Aylık `<= -%8`, MaxDD `<= -%15` (`LATCHED` `76.5`) | **`RECONCILIATION_REQUIRED / KILL_SWITCH_AUDIT_HOLD`** (`-%87,48` gerçek kümülatif kayıpsa `LATCHED` tetikler; netleşmeden hiçbir `AL` yapılamaz) |
| **Haftalık Yapısal Kayıp (`-%10`)** | `NOT_COMPUTED` | `76.5` `TRIGGERED` vs `80` geçiş tablosu | **`SPEC_CONFLICT`** (§17'de açıklandı) |
| **Yeni Pozisyon Boyutlandırma (`Q_final`)** | **`$0` (`0` pay)** | `COLD_START_RISK_PCT = 0,005`, `KELLY_ENABLED = false` (`79.6`) | `COLD_START_LOCK` & `DATA_QUALITY` nedeniyle **`0`** |

---

## 14. 1D / 5D / 20D Görünüm

*(Dayanak: `Bölüm 74.4`, `78.5`, `79.2`. Kanonik `ARFEZ_AI_v7.0.md` sisteminde `1D (d=0.5%)`, `5D (d=1.2%)` ve `20D (d=2.5%)` ufuklarının `P10 / P50 / P90` kantil getirileri ve kalibre `DIR / RET / CLS` olasılıkları yalnızca eğitilmiş, walk-forward doğrulanmış ve OOS kalibre edilmiş Python/ML motorunda üretilir.)*

- **Tüm `44` Sembol İçin `1D / 5D / 20D` Kantil Tahminleri (`P10`, `P50`, `P90`) ve Kalibre Olasılıklar (`DIR`, `RET`, `CLS`):** **`NOT_AVAILABLE / RUNTIME_UNVERIFIED`**.
- **Bağlayıcı Gerekçe:**
  1. GitHub deposunda çalışan Python ML tahmin/kalibrasyon boru hattı (`0` `.py` dosyası) yoktur.
  2. `CALIBRATION_MODE = COLD_START` aktiftir (`>= 200` OOS trade eşiği sağlanmamıştır).
  3. LLM ajanlarının `P10 / P50 / P90` sayısal tahmini üretmesi `Bölüm 74 İlke 4` uyarınca kesin olarak yasaktır.
- **Kısa Vadeli Risk Yönlendirmesi (Sayısal Hedef Olmadan Niteliksel):** `14–18 Aralık 2026` haftasında (1) **`16.12.2026` `INDPRO` Kasım verisi**, (2) **`17.12.2026` `MU` Q1 FY27 bilançosu** (yarı iletkenler `MU, SKHY, INTC, MCHP` ve `DDOG/CRWV` üzerinde oynaklık yayılımı) ve (3) **`VIX 23–26` / `DXY 105,50`** seviyelerinin FOMC sonrası sindirilmesi kısa vadeli yön belirsizliğini yüksek tutmaktadır.

---

## 15. 3M Kanonik Dışı Senaryolar

*(Uyarı: `ARFEZ_AI_v7.0.md` `§78.5`'te `3M` için kanonik eşik `d_h` ve ML tahmini tanımlı değildir; bu bölüm yalnızca makro-temel bağlam amacıyla sunulan **kanonik dışı niteliksel risk çerçevesidir**, alım/satım sinyali yerine geçmez ve uydurma fiyat hedefi içermez.)*

| Senaryo (3 Aylık Ufuk) | Makro & Faiz Varsayımı | Portföy (`GOOGL, DDOG, META, SKHY`) ve Aday Evren Etkisi | Sistem / Risk Tepkisi |
|---|---|---|---|
| **Bear (Ayı Senaryosu)** | Çekirdek PCE `%3,3+` kalır veya tırmanır; piyasa Fed'in 2027 `%4,6` projeksiyonuna doğru ek sıkılaşma fiyatlar; `US10Y > %5,10`, `HY OAS > 450 bp`, `VIX > 30`, `SPY/QQQ` 200G altında kalıcılaşır. | `Comm. Services (%26,48)` + yüksek beta `Tech/AI` (`GOOGL, META, DDOG, SKHY`) sert çarpan daralması yaşar; yüksek borçlu/negatif FCF adayları (`CRWV, RUN, INTC, GLXY, ABCL`) yüksek refinansman/seyrelme stresi görür. | Rejim `RISK_OFF / CRISIS_STRESS` olur; `AL` tamamen kilitlenir, mevcut portföyde `%49,73` `USD` nakit tamponu portföyü korur, `SAT` savunma eşikleri daralır. |
| **Base (Baz Senaryo)** | Enflasyon kademeli soğur ama `%2,8–%3,2` bandında yapışkan kalır; Fed `%4,00–%4,25`'te beklemeye geçer; `US10Y %4,50–%4,95` ve `VIX 18–25` bandında dalgalı yatay seyir sürer. | Bilançosu güçlü/net nakitli büyük şirketler (`GOOGL, META, DDOG`) ile düzenlenmiş altyapı (`ETR, AEE, LNT, XEL`) ayrışır; `GOOGL/META` dava-ihraç baskısı sınırlayıcı kalır; yarı iletkenler (`MU, SKHY`) `17.12` MU bilançosundan yön arar. | Veri mutabakatı tamamlanıp `arfez/` motoru kurulsa dahi `COLD_START` devam ettiği sürece yalnızca paper izleme / risk limit uyumu (`%7/%25`) öne çıkar. |
| **Bull (Boğa Senaryosu)** | Hizmet enflasyonu hızla yumuşar, `INDPRO`/istihdam yumuşak inişe döner, `US10Y < %4,40`'a geriler, `VIX < 18` ve `SPY/QQQ > SMA50 > SMA200` ile `NH-NL` pozitife döner. | Risk iştahı genişler; yarı iletken/AI donanım (`SKHY, MU, MCHP, TTMI`), bankalar (`COF`, eğri dikleşirse) ve yüksek büyüme yazılım (`DDOG, VRNS`) görece hızlanır. | Yalnızca `arfez/` deterministik motorunun devreye alınması, `PIT/DATA_QUALITY = VALID` sağlanması ve `OOS >= 200` kalibrasyon koşullarının karşılanması halinde kanonik `BUY_CANDIDATE` taraması mümkün hale gelir. |

---

## 16. Veri Eksikleri ve Hesaplanamayan Alanlar

1. **Çalıştırılabilir Altyapı (`RUNTIME_UNVERIFIED`):** `arfez/` Python paketi, `pit_guard.py`, `rotation_engine.py`, `PortfolioStateStore` veritabanı (`PostgreSQL / SQLite`), kalibre ML modelleri ve birim testlerinin hiçbiri depoda mevcut değildir (`0` adet `.py` dosyası).
2. **A0 Çıktısı & Oturum Kimlikleri:** `14122026_CHADGPT.md` yalnızca Aşama 1'i içerir; `session_id`, `analysis_id`, kesin `decision_time` (kullanıcı tarafı) ve Aşama 2–8 çıktıları `NOT_PROVIDED` durumundadır.
3. **Portföy İç Durumu & Mutabakat (`RECONCILIATION_REQUIRED`):** Kesin pay/lot adetleri, alış tarihleri, ortalama maliyet, `Stop_initial` / `R_0`, `H_peak`, `cooldown_state` ile `₺107.844,26` vs `$1.840,46` (`~₺13.600` açık) ve `-%87,48` alanının kaynağı `MISSING / UNRECONCILED`.
4. **Fiyat & Piyasa Beslemesi Eksikleri:** Kullanıcı izleme listesi fiyatları `10.12.2026` (`STALE`), kurumsal `SIP` 252G ayarlı `OHLCV` ham serileri (özellikle `SPY SMA200` ve `20D` getiri besleme sapmasını gidermek için), `L1 NBBO` `Spread_avg` / `L2_L3_DATA_AVAILABLE = false` ve `available_at / revision_no / field_quality` meta alanları `MISSING`.
5. **Makro & Temel Veri Eksikleri:** Kasım 2026 `INDPRO` (`16.12.2026`'ya kadar `PENDING`), `24 aylık borç vade duvarı / revolver tamponu` HTML dipnotları (`A1` eksik bıraktı), analist revizyon serisi (`0.03`), opsiyon/positioning serisi (`0.02`) ve şirket bazlı deterministik `DCF / EV→Equity` (`A2` hesaplamadı).
6. **Bu Nedenle Hesaplanamayan Tüm Çıktılar (`NOT_COMPUTABLE` / `NOT_AVAILABLE`):** `ARFEZ_Score`, `Exit_Risk_Score`, `S_tech`, `S_fund`, `S_val`, `S_news`, `S_macro_regime`, `S_cross_asset`, `S_sector`, `S_Regime`, `market_regime` (deterministik), `ATR(14)`, `Stop_active`, `Chandelier Exit`, `Profit Floor`, `VaR_95`, `VaR_99`, `ES_99`, `60G Korelasyon Matrisi`, Stres Testi kayıp yüzdeleri, `1D / 5D / 20D P10-P50-P90` ve `DIR / RET / CLS`.

---

## 17. Şartname Çelişkileri ve Açık Konular

### 17.1. Gerçek Çözülmemiş Şartname Çelişkileri (`SPEC_CONFLICT`)
1. **`Spread_avg` L1 NBBO Yedek Formülü:** `§79.2` satırları `0.10 * mean((H - L) / C) * P_ref` (tutar bazlı) formülünü kullanırken `§79B.1` ve `EK-F` aynı yedek proxy'yi boyutsuz oran `mean((H - L) / C)` olarak tanımlar (**10x + birim uyuşmazlığı**).
2. **`WEEKLY_LOSS_STRUCTURAL = -0.10` Davranışı:** `§76.5` haftalık `-%10` kaybı doğrudan `TRIGGERED` (Kill Switch tetikleyici) sayarken, `§80` geçiş durum makinesi tablosu haftalık kayıp tetikleyicisini atlamaktadır.
3. **`Cash Runway` Birimi (`78.3` vs `EK-F`):** `§78.3` nakit pistini **ay** cinsinden raporlarken, formül paydasında `Annual_FCF_Burn` (yıllık nakit yakımı) kullanıldığı halde `× 12` çarpanının formüle yazılıp yazılmadığı `EK-F` ile çelişkilidir (**12x birim riski**).
4. **Kalite Şema Hizalaması (`76.9` vs `EK-O.1.4`):** 7 etiketli `quality_status` (`VALID, DELAYED, STALE, INCOMPLETE, CONFLICT, MISSING, UNKNOWN`) ile 6 etiketli `QualityEnum` ve `macro_quality_status` alanının şema konumu henüz birleştirilmemiştir.
5. **Haber Çürüme Birimi & Negatif EPS/FCF Sınırı (`78.8` vs `76.9`):** `§78.8` haber zaman sönümlemesinde `age_days` biriminin takvim günü vs işlem günü olduğu net değildir; ayrıca `§76.9` sıfır/negatif finansal alan reddi ile `§78.3` negatif EPS/FCF muafiyeti sınırda açık alan bırakır.

### 17.2. Yanlışlıkla Çelişki Sanılan Fakat Çözülmüş / Koşullu Kurallar (DEĞİL `SPEC_CONFLICT`)
- **`MIN_EDGE_SAFETY_MARGIN = 0.002` (`§79B.2`):** Çelişki **değildir**. `ENABLE_ASYMMETRIC_TPSL=false` iken eşik **`P50_net < 0`**'dır; `0.002` yalnızca asimetrik modun üç koşulu aktif olduğunda devreye girer (`A2` yanıldı, `A4` doğruladı).
- **`SLIPPAGE_BP = 0.0005` (`P0-02`):** `EK-F` ve `§79.2`'de oransal baz puan olarak çözülmüştür (`A3` yanıldı).
- **`CEILING / CLEARING` Kuralı (`P0-04`) & `W-2026-11-B` / `78.6` / `78.7` (`P0-01`):** Tamamı `ARFEZ_AI_v7.0.md` içinde tanımlı ve tutarlıdır.

### 17.3. Ertelenmiş İş Paketleri (`AK-01..AK-10`) ve Sahip Kararı Bekleyen Maddeler (`ODR-01..ODR-12`)
- **`AK-01 .. AK-10`:** Veri sözleşmeleri (`AK-01`), skor/kalibrasyon (`AK-02`), portföy/risk (`AK-03`), SAT motoru (`AK-04/05`), manuel portföy/reconcile (`AK-06`), Data Sanity Guard taslağı (`AK-07` taslak eşikler aktif kural değildir), güvenlik/altyapı (`AK-08`), Python/test/PostgreSQL inşası (`AK-09`) ve çoklu ajan/prompt senkronizasyonu (`AK-10`) tamamı **`DEFERRED / OWNER_DECISION_REQUIRED`** statüsündedir.
- **`ODR-01 .. ODR-12` (`null == LOCKED`):** `SatDecision` kök/alt alan sayısı (`ODR-06`), gerçek çoklu-sağlayıcı ajan doğrulaması ve bütçe kesim sırası (`ODR-12`) dahil tüm `ODR` maddeleri proje sahibi onayı olmadan aktifleştirilemez.

---

## 18. Nihai Karar Tablosu

*(4 mevcut portföy pozisyonu + 40 izleme listesi adayı = **44 sembolün tamamı**)*

| Sembol | Mevcut/Yeni | Evren Statüsü | Ajanların Ortak Görüşü | Gemini Kararı | Gerekçe | Veri Kalitesi |
|---|---|---|---|---|---|---|
| `GOOGL` | Mevcut | `ELIGIBLE_CORE` (`NASDAQ`, `S&P 500`, `501g`) | A1/A2/A4: Yüksek ağırlık + `$20B+` borç/antitröst | `HOLD` / `DATA_SANITY_GUARD` + `ACTION_REQUIRED` | `PYRAMIDING=false`; `%14,82 > %7/%10` & `CommServ %26,48 > %25` ihlali; mutabakat & motor yok | `RECONCILIATION_REQUIRED` / `RUNTIME_UNVERIFIED` |
| `DDOG` | Mevcut | `ELIGIBLE_CORE` (`NASDAQ`, `S&P 500`, `501g`) | A1/A2/A4: Yüksek büyüme/Q4 temkin + ağırlık aşımı | `HOLD` / `DATA_SANITY_GUARD` + `ACTION_REQUIRED` | `PYRAMIDING=false`; `%12,54 > %7/%10` ihlali; giriş maliyeti/stop/motor yok | `RECONCILIATION_REQUIRED` / `RUNTIME_UNVERIFIED` |
| `META` | Mevcut | `ELIGIBLE_CORE` (`NASDAQ`, `S&P 500`, `501g`) | A1/A2/A4: `$18,59B` uzlaşma/Sınıf C + sektör aşımı | `HOLD` / `DATA_SANITY_GUARD` + `ACTION_REQUIRED` | `PYRAMIDING=false`; `%11,66 > %7/%10` & `CommServ %26,48 > %25` ihlali; motor yok | `RECONCILIATION_REQUIRED` / `RUNTIME_UNVERIFIED` |
| `SKHY` | Mevcut | `DOĞRULAMA_GEREKLİ` (`109g<252g`, `1:10` ADS) | A1/A2: `1:10` ADS `109g`; A4 yanlış `UNKNOWN`; A3 `CORE` | `HOLD` / `DATA_SANITY_GUARD` + `DOĞRULAMA_GEREKLİ` | `PYRAMIDING=false`; `%11,25 > %7/%10` ihlali; `<252g` + KRW kur & `12-04 -6,03%` gap | `PARTIAL_ADR` / `RECONCILIATION_REQUIRED` |
| `MU` | Yeni | `ELIGIBLE_CORE` (`NASDAQ`, `S&P 500`, `501g`) | A1/A2: `17.12` bilanço karartması + gap | `WAIT("EVENT_OR_REGIME_LOCK")` | `2026-12-17` Q1 FY27 bilançosuna `3g <= 5g` (`76.8`) + `12-07 -6,18%` gap + `COLD_START` | `STALE` (`10.12` liste) / `SIP` `11.12` OK |
| `CRM` | Yeni | `ELIGIBLE_CORE` (`NYSE`, `S&P 500`, `501g`) | A1/A2: Uygun + `12-03 -10,36%` gap; A4 uyumlu | `WAIT("COLD_START_LOCK")` | `COLD_START` & motor yok (`74.4`) + `12-03 -10,36%` `>%10` gap uyarısı (`76.8`) | `STALE` (`10.12` liste) / `RUNTIME_UNVERIFIED` |
| `COF` | Yeni | `ELIGIBLE_CORE` (`NYSE`, `S&P 500`, `501g`) | A1/A2: Uygun (Banka adaptörü) | `WAIT("COLD_START_LOCK")` | `COLD_START` + `Excess Return/DDM`, `CET1/NCO` deterministik motoru yok | `STALE` (`10.12` liste) / `RUNTIME_UNVERIFIED` |
| `ETR` | Yeni | `ELIGIBLE_CORE` (`NYSE`, `S&P 500`, `501g`) | A1/A2: Uygun (Altyapı adaptörü, IR yama) | `WAIT("COLD_START_LOCK")` | `COLD_START` + `EV/RAB` motoru yok + XBRL Q3 gecikmesi IR ile yamalı | `SECONDARY_IR_PATCH` / `RUNTIME_UNVERIFIED` |
| `AEE` | Yeni | `ELIGIBLE_CORE` (`NYSE`, `S&P 500`, `501g`) | A1/A2: Uygun (Altyapı adaptörü, IR yama) | `WAIT("COLD_START_LOCK")` | `COLD_START` + `EV/RAB` motoru yok + XBRL Q3 gecikmesi IR ile yamalı | `SECONDARY_IR_PATCH` / `RUNTIME_UNVERIFIED` |
| `INTC` | Yeni | `ELIGIBLE_CORE` (`NASDAQ`, `S&P 500`, `501g`) | A1/A2: `12-04 -5,11%` gap + seyrelme/negatif FCF | `WAIT("COLD_START_LOCK")` | `COLD_START` + `76.8` gap uyarısı + `+17%` YoY seyrelme & yüksek CapEx | `STALE` (`10.12` liste) / `RUNTIME_UNVERIFIED` |
| `LNT` | Yeni | `ELIGIBLE_CORE` (`NASDAQ`, `S&P 500`, `501g`) | A1/A2: Uygun (Altyapı adaptörü) | `WAIT("COLD_START_LOCK")` | `COLD_START` + `EV/RAB` & 24 ay borç vade duvarı hesaplaması yok | `SECONDARY_IR_PATCH` / `RUNTIME_UNVERIFIED` |
| `XEL` | Yeni | `ELIGIBLE_CORE` (`NASDAQ`, `S&P 500`, `501g`) | A1/A2: Uygun (Altyapı adaptörü) | `WAIT("COLD_START_LOCK")` | `COLD_START` + deterministik motor & 24 ay borç vade analizi yok | `STALE` (`10.12` liste) / `RUNTIME_UNVERIFIED` |
| `MCHP` | Yeni | `ELIGIBLE_CORE` (`NASDAQ`, `S&P 500`, `501g`) | A1/A2: Uygun (Yarı iletken) | `WAIT("COLD_START_LOCK")` | `COLD_START` + teknik/ML/DCF motoru çalıştırılmamış | `STALE` (`10.12` liste) / `RUNTIME_UNVERIFIED` |
| `CRWV` | Yeni | `ELIGIBLE_CORE` (`NASDAQ`, S&P 500 dışı, `430g`) | A1/A2: `-7,51%` gap, `$3B` arz/negatif FCF | `WAIT("COLD_START_LOCK")` | `COLD_START` + `76.8` gap + `HIGH_REFINANCING_RISK` / negatif FCF incelemesi şart | `STALE` (`10.12` liste) / `RUNTIME_UNVERIFIED` |
| `CG` | Yeni | `ELIGIBLE_CORE` (`NASDAQ`, S&P 500 dışı, `501g`) | A1/A2: Uygun (Alternatif varlık yönetimi) | `WAIT("COLD_START_LOCK")` | `COLD_START` + `78.3` finansal adaptör / motor hesaplaması yok | `STALE` (`10.12` liste) / `RUNTIME_UNVERIFIED` |
| `TPG` | Yeni | `ELIGIBLE_CORE` (`NASDAQ`, S&P 500 dışı, `501g`) | A1/A2: Uygun (Alternatif varlık yönetimi) | `WAIT("COLD_START_LOCK")` | `COLD_START` + `78.3` finansal adaptör / motor hesaplaması yok | `STALE` (`10.12` liste) / `RUNTIME_UNVERIFIED` |
| `TTMI` | Yeni | `ELIGIBLE_CORE` (`NASDAQ`, S&P 500 dışı, `501g`) | A1/A2: `12-04/-07` ardışık `>%5` gapler | `WAIT("COLD_START_LOCK")` | `COLD_START` + `12-04 -5,74%` & `12-07 -5,24%` gap uyarısı (`76.8`) | `STALE` (`10.12` liste) / `RUNTIME_UNVERIFIED` |
| `BGC` | Yeni | `ELIGIBLE_CORE` (`NASDAQ`, S&P 500 dışı, `501g`) | A1/A2: Uygun; A3 yanlış `<$20M` şüphesi | `WAIT("COLD_START_LOCK")` | `ADV $33,04M` geçer; ancak `COLD_START` & deterministik motor yok | `STALE` (`10.12` liste) / `RUNTIME_UNVERIFIED` |
| `GLXY` | Yeni | `ELIGIBLE_CORE` (`NASDAQ`, S&P 500 dışı, `396g`) | A1/A2: `-10,93%` gap (`>%10`), ABD Delaware; A4 TSX hatası | `WAIT("COLD_START_LOCK")` | `COLD_START` + `12-03 -10,93%` gap uyarısı (`76.8`) + yüksek kripto volatilitesi | `STALE` (`10.12` liste) / `RUNTIME_UNVERIFIED` |
| `CENX` | Yeni | `ELIGIBLE_CORE` (`NASDAQ`, S&P 500 dışı, `501g`) | A1/A2: Uygun (Adaptör 5 Emtia) | `WAIT("COLD_START_LOCK")` | `COLD_START` + `Mid-Cycle EBITDA/FCF` adaptör motoru yok | `STALE` (`10.12` liste) / `RUNTIME_UNVERIFIED` |
| `SONO` | Yeni | `ELIGIBLE_CORE` (`NASDAQ`, S&P 500 dışı, `501g`) | A1/A2: Uygun (`ADV $29,08M`) | `WAIT("COLD_START_LOCK")` | `COLD_START` + tüketici elektroniği marj/DCF motoru çalıştırılmamış | `STALE` (`10.12` liste) / `RUNTIME_UNVERIFIED` |
| `RUN` | Yeni | `ELIGIBLE_CORE` (`NASDAQ`, S&P 500 dışı, `501g`) | A1/A2: Uygun fakat proje borcu/faiz hassas | `WAIT("COLD_START_LOCK")` | `COLD_START` + `%4,88` 10Y altında yüksek proje borcu / `Cash Runway` kontrolü şart | `STALE` (`10.12` liste) / `RUNTIME_UNVERIFIED` |
| `VRNS` | Yeni | `ELIGIBLE_CORE` (`NASDAQ`, S&P 500 dışı, `501g`) | A1/A2: Uygun + negatif GAAP EPS uyarısı | `WAIT("COLD_START_LOCK")` | `COLD_START` + `78.3` negatif EPS dayanıklılık / `Rule of 40` motoru yok | `STALE` (`10.12` liste) / `RUNTIME_UNVERIFIED` |
| `SYNA` | Yeni | `ELIGIBLE_CORE` (`NASDAQ`, S&P 500 dışı, `501g`) | A1/A2: `onsemi` birleşme oyu + negatif Q1 OCF | `WAIT("COLD_START_LOCK")` | `COLD_START` + M&A kurumsal olay ve OCF/borç motoru çalıştırılmamış | `STALE` (`10.12` liste) / `RUNTIME_UNVERIFIED` |
| `ABCL` | Yeni | `DOĞRULAMA_GEREKLİ` (`NASDAQ`, Kanada FPI, `501g`) | A1/A2: `ADV $28,32M`, Kanada/negatif EPS | `WAIT("COLD_START_LOCK")` | `COLD_START` + negatif EPS `Cash Runway` (`78.3`) ve yabancı ihraççı teyidi şart | `DOĞRULAMA_GEREKLİ` / `RUNTIME_UNVERIFIED` |
| `PAYO` | Yeni | `ELIGIBLE_CORE` (`NASDAQ`, S&P 500 dışı, `501g`) | A1/A2: OCC banka onayı; `ADV $21,58M` sınırda | `WAIT("COLD_START_LOCK")` | `COLD_START` + `$20M` ADV eşiğine çok yakın (`$21,58M`) SIP likidite teyidi şart | `DOĞRULAMA_GEREKLİ` / `RUNTIME_UNVERIFIED` |
| `EMXC` | Yeni | `UNIVERSE_OUT_OF_SCOPE` (`NYSE Arca ETF`) | Tüm ajanlar: ETF kapsam dışı | `ELENDİ (UNIVERSE_OUT_OF_SCOPE)` | `Bölüm 76.7` uyarınca ETF'ler Faz-1 tekil hisse evreni dışındadır | `PASS` (Eleme Kesin) |
| `ACHR` | Yeni | `UNIVERSE_OUT_OF_SCOPE` (`NYSE`, `$3,18`) | Tüm ajanlar: `<$5` + NYSE S&P 500 dışı | `ELENDİ (UNIVERSE_OUT_OF_SCOPE)` | `MIN_PRICE_USD >= $5,00` ihlali (`$3,18`) ve NYSE S&P 500 dışı | `PASS` (Eleme Kesin) |
| `TE` | Yeni | `UNIVERSE_OUT_OF_SCOPE` (`NYSE`, `$1,06`) | Tüm ajanlar: `<$5` + NYSE S&P 500 dışı | `ELENDİ (UNIVERSE_OUT_OF_SCOPE)` | `MIN_PRICE_USD >= $5,00` ihlali (`$1,06`), NYSE S&P 500 dışı + `+0,952% CONFLICT` | `CONFLICT` (Eleme Kesin) |
| `YARW` | Yeni | `UNIVERSE_OUT_OF_SCOPE` (`NASDAQ`, ADV `$3,88M`) | A1/A2: `<$20M` ADV; A4 eksik | `ELENDİ (UNIVERSE_OUT_OF_SCOPE)` | `20G ADV $3,88M < $20M` ihlali + `-1,143%` fiyat besleme farkı | `CONFLICT` (Eleme Kesin) |
| `BCBP` | Yeni | `UNIVERSE_OUT_OF_SCOPE` (`NASDAQ`, ADV `$3,17M`) | A1/A2: `<$20M` ADV | `ELENDİ (UNIVERSE_OUT_OF_SCOPE)` | `20G ADV $3,17M < $20M` likidite eşiği ihlali | `PASS` (Eleme Kesin) |
| `ACCV` | Yeni | `UNIVERSE_OUT_OF_SCOPE` (`NASDAQ`, `48g`, `$14,76M`) | A1/A2: `<252g` & `<$20M`; A4 AccuVein hatası | `ELENDİ (UNIVERSE_OUT_OF_SCOPE)` | `48g < 252g` tarihçe + `$14,76M < $20M` ADV + `+0,535%` fiyat farkı (`Accelsius`) | `CONFLICT` (Eleme Kesin) |
| `SUNB` | Yeni | `UNIVERSE_OUT_OF_SCOPE` (`NYSE`, `199g`) | A1/A2: NYSE S&P 500 dışı + `199g<252g` | `ELENDİ (UNIVERSE_OUT_OF_SCOPE)` | `NYSE` (S&P 500 dışı) + `199g < 252g` tarihçe eksikliği (`Sunbelt Rentals`) | `PASS` (Eleme Kesin) |
| `DPC` | Yeni | `UNIVERSE_OUT_OF_SCOPE` (`NYSE`, `119g`) | A1/A2: NYSE S&P 500 dışı + `119g<252g`; A4 hatası | `ELENDİ (UNIVERSE_OUT_OF_SCOPE)` | `NYSE` (S&P 500 dışı) + `119g < 252g` tarihçe eksikliği (`Dauch Corp`) | `PASS` (Eleme Kesin) |
| `CCJ` | Yeni | `UNIVERSE_OUT_OF_SCOPE` (`NYSE`, Kanada FPI) | A1/A2: NYSE S&P 500 dışı; A4 yanlış S&P 500 | `ELENDİ (UNIVERSE_OUT_OF_SCOPE)` | `NYSE` borsasında olup `S&P 500` üyesi değildir (Kanada FPI `6-K`) | `PASS` (Eleme Kesin) |
| `ITT` | Yeni | `UNIVERSE_OUT_OF_SCOPE` (`NYSE`, MidCap 400) | A1/A2: NYSE S&P 500 dışı | `ELENDİ (UNIVERSE_OUT_OF_SCOPE)` | `NYSE` (`S&P MidCap 400`); `S&P 500` üyesi değildir | `PASS` (Eleme Kesin) |
| `BWA` | Yeni | `UNIVERSE_OUT_OF_SCOPE` (`NYSE`, MidCap 400) | A1/A2: NYSE S&P 500 dışı; A4 yanlış S&P 500 | `ELENDİ (UNIVERSE_OUT_OF_SCOPE)` | `NYSE` (`S&P MidCap 400`); `S&P 500` üyesi değildir | `PASS` (Eleme Kesin) |
| `ALH` | Yeni | `UNIVERSE_OUT_OF_SCOPE` (`NYSE`, Russell 2000) | A1/A2: NYSE S&P 500 dışı; A4 Air T hatası | `ELENDİ (UNIVERSE_OUT_OF_SCOPE)` | `NYSE` (S&P 500 dışı — `Alliance Laundry Holdings`) | `PASS` (Eleme Kesin) |
| `NATL` | Yeni | `UNIVERSE_OUT_OF_SCOPE` (`NYSE`, M&A hedefi) | A1/A2: NYSE S&P 500 dışı; A4 NI hatası | `ELENDİ (UNIVERSE_OUT_OF_SCOPE)` | `NYSE` (S&P 500 dışı — `NCR Atleos`, Brink's devralma süreci) | `PASS` (Eleme Kesin) |
| `CLS` | Yeni | `UNIVERSE_OUT_OF_SCOPE` (`NYSE`, Kanada) | A1/A2: NYSE S&P 500 dışı; A4 yanlış S&P 500 | `ELENDİ (UNIVERSE_OUT_OF_SCOPE)` | `NYSE` (S&P 500 dışı — `Celestica`) | `PASS` (Eleme Kesin) |
| `CRBG` | Yeni | `UNIVERSE_OUT_OF_SCOPE` (`NYSE`, MidCap 400) | A1/A2: NYSE S&P 500 dışı | `ELENDİ (UNIVERSE_OUT_OF_SCOPE)` | `NYSE` (S&P 500 dışı — `Corebridge Financial`) | `PASS` (Eleme Kesin) |
| `OGE` | Yeni | `UNIVERSE_OUT_OF_SCOPE` (`NYSE`, MidCap 400) | A1/A2: NYSE S&P 500 dışı; A4 yanlış S&P 500 | `ELENDİ (UNIVERSE_OUT_OF_SCOPE)` | `NYSE` (S&P 500 dışı — `OGE Energy`) | `PASS` (Eleme Kesin) |
| `AA` | Yeni | `UNIVERSE_OUT_OF_SCOPE` (`NYSE`, S&P 500 dışı) | A1/A2: NYSE S&P 500 dışı; A4 yanlış S&P 500 | `ELENDİ (UNIVERSE_OUT_OF_SCOPE)` | `NYSE` (S&P 500 dışı — `Alcoa`) | `PASS` (Eleme Kesin) |
| `BXMT` | Yeni | `UNIVERSE_OUT_OF_SCOPE` (`NYSE`, mREIT) | A1/A2: NYSE S&P 500 dışı | `ELENDİ (UNIVERSE_OUT_OF_SCOPE)` | `NYSE` (S&P 500 dışı — Mortgage REIT) | `PASS` (Eleme Kesin) |

---

## 19. Kaynakça ve PIT Kanıtları

1. **Kanonik Şartname & Depo Ajan Çıktıları (`github.com/ArfezAI/ARFEZ_AI_v6.2.1_FINAL` `main`):**
   - `ARFEZ_AI_v7.0.md` (`sha=c35f106f2d`, `971.731B`), `14122026_CHADGPT.md` (`sha=a5940c980c`), `14122026_GOOGLE.md` (`sha=5d9447c980`), `14122026_GOOGLE_2.md` (`sha=cd892bf27b`), `14122026_QWEN.md` (`sha=9b96505171`), `14122026_ZAI.md` / `Markdown 14122026_ZAI.md` (`sha=162d9f1c7c`).
2. **Birincil Makro & Merkez Bankası Kaynakları (PIT Tarih Kesitli):**
   - Federal Reserve FOMC Statement & Summary of Economic Projections (`2026-12-09`, `%4,00–%4,25` target, `2027` medyan `%4,6`), Federal Reserve `H.4.1` (`2026-12-10` — `WALCL $6,693T`, `TGA ~$871,7B`, `ON RRP ~$1B`), Federal Reserve `G.17` (`2026-11-17/24` — Ekim `INDPRO -0,4%`, Kasım `16.12.2026`'da bekleniyor).
   - US Treasury Daily Par Yield Curve (`2026-12-11`: `10Y %4,88`, `2Y %4,74`, `1M %4,29`).
   - US BLS (`Nov 2026 CPI` yayın `2026-12-10`: manşet `+3,7%`, çekirdek `+2,9%`; `Nov 2026 Employment` yayın `2026-12-04`: `NFP -6.000`, işsizlik `%4,0`) & US BEA (`Q3 2026 GDP +%4,3`, `Oct 2026 Core PCE +%3,3`).
   - CBOE (`VIX 2026-12-11: ~23,25–23,60`), ICE BofA / FRED (`BAMLH0A0HYM2 ~%3,48–%3,76`), TCMB / Döviz piyasaları (`2026-12-11..13 USD/TRY ≈ 51,11–51,21`).
3. **Birincil Şirket, Borsa & Saklama Kanıtları (`44` Sembol):**
   - SEC EDGAR (`10-K / 10-Q / 8-K / 6-K / 424B2` — `43` hissenin CIK ve son bildirimleri `A1` tarafından ve kritik isimler `A5` tarafından teyit edildi), Nasdaq SIP EOD (`2026-12-11`), Citibank ADR Services (`SKHY` `1:10` ADS, `CUSIP 78392B206`), Micron Investor Relations (`2026-12-17` Q1 FY27 takvimi), `SPY / QQQ / RSP / IWM / XLE..XLC` piyasa kapanış verileri (`2026-12-11`).

---

## 20. Denetim ve Güvenlik Beyanı

- **Salt-Okunur ve Yerel Çıktı Beyanı:** Mevcut hiçbir şartname dosyası (`ARFEZ_AI_v7.0.md`), prompt dosyası (`PROMPT_*.md`), kod veya diğer ajanların raporları (`14122026_*.md`) **değiştirilmemiştir**. Bu rapor yalnızca yerel çalışma alanında `/14122026_GEMINI.md` olarak üretilmiştir (`LOCAL_WORKSPACE_ONLY`); GitHub'a yüklendiği veya canlı emir verildiği iddia edilmemektedir (`LIVE_EXECUTION_ALLOWED=false`, `AUTO_EXECUTE_DEFAULT=false`).
- **Sayısal Uydurma Yasağı (`74.4`):** Çalışır Python/SQL `arfez/` motoru mevcut olmadığından (`RUNTIME_UNVERIFIED`) hiçbir hisseye uydurma `ARFEZ_Score`, `Exit_Risk_Score`, `VaR/ES`, `60G korelasyon`, stop seviyesi veya `1D/5D/20D P10/P50/P90` atanmamıştır.
- **Güvenlik / Prompt Enjeksiyonu Taraması:** `CLEAN` — Kullanıcı isteminde ve incelenen dosyalarda kilit gevşetme, canlı emir gönderme veya Kill Switch sıfırlama yönünde enjeksiyon tespit edilmemiştir.

### Kanonik `Bölüm 76.12` Kanıt Zarfı (`JSON`)

```json
{
  "schema_version": "ARFEZ_v7.0_B76_12",
  "agent_role": "A5_GEMINI_FINAL_SYNTHESIS_AND_AUDIT",
  "analysis_id": "NOT_PROVIDED",
  "session_id": "NOT_PROVIDED",
  "asof_date": "2026-12-14",
  "market_eod_bar": "2026-12-11T21:00:00Z",
  "decision_time": "2026-12-13T22:15:00Z",
  "output_storage_status": "LOCAL_WORKSPACE_ONLY",
  "runtime_status": "RUNTIME_UNVERIFIED",
  "execution_mode": "MANUAL_PORTFOLIO",
  "calibration_mode": "COLD_START",
  "security_locks": {
    "LIVE_EXECUTION_ALLOWED": false,
    "AUTO_EXECUTE_DEFAULT": false,
    "PHASE_1_CORE_ONLY": true,
    "ENABLE_PYRAMIDING": false,
    "ENABLE_ASYMMETRIC_TPSL": false,
    "ENABLE_CAPITAL_ROTATION": false,
    "ENABLE_S_VOLUME_INST": false,
    "ENABLE_S_VALUATION": false,
    "KELLY_ENABLED": false
  },
  "data_quality": {
    "global_quality_status": "STALE",
    "macro_quality_status": "PARTIAL_DELAYED",
    "portfolio_reconciliation_status": "RECONCILIATION_REQUIRED",
    "visible_usd_equity": 1840.46,
    "declared_try_equity": 107844.26
  },
  "universe_summary": {
    "total_symbols": 44,
    "portfolio_holdings": 4,
    "watchlist_excluded": 18,
    "watchlist_blackout": 1,
    "watchlist_eligible_waiting_gates": 21
  },
  "decisions_summary": {
    "BUY_CANDIDATE_COUNT": 0,
    "LIVE_ORDERS_SENT": 0,
    "PORTFOLIO_HOLDINGS_STATUS": "HOLD_WITH_DATA_SANITY_GUARD_AND_WEIGHT_BREACH_ACTION_REQUIRED",
    "WATCHLIST_MU_STATUS": "WAIT(EVENT_OR_REGIME_LOCK)",
    "WATCHLIST_OTHER_ELIGIBLE_STATUS": "WAIT(COLD_START_LOCK)"
  },
  "discipline_and_audit": {
    "reasons_top3": [
      "COLD_START_LOCK and missing deterministic Python/SQL arfez engine prevent probability and score generation (B74.4, B79.2)",
      "Manual portfolio reconciliation gap (~13,600 TRY and ambiguous -87.48% line) plus 4/4 position weight and Comm. Services sector breaches",
      "Stale 10.12 watchlist snapshot, missing PIT metadata, and pending Nov 2026 INDPRO release"
    ],
    "bear_case": "Sticky Core PCE (+3.3%) and hawkish Fed (4.00-4.25%, 2027 4.6% dot) keep US10Y near 4.88% and VIX elevated (23-26), pressuring tech/comm-services heavy holdings (50.27% invested).",
    "conflicting_factors": [
      "A0/A2/A3/A4 universe and regime discrepancies resolved via primary SEC/SIP/macro verification",
      "Secondary SPY 200-SMA / 20D return feed spread requires SIP 252D verification"
    ],
    "user_override": null,
    "invalidation_conditions": [
      "Broker statement reconciliation resolving 107,844.26 TRY vs 1,840.46 USD and entry cost/stops",
      "Deployment of verified Python/SQL arfez engine with PIT SIP/FRED feeds and >=200 OOS calibrated trades"
    ],
    "security_scan": "CLEAN"
  }
}
```
