# ARFEZ AI v7.0 — A1 GOOGLE AI VERİ VE ŞİRKET ARAŞTIRMA RAPORU

> **Teslimat Notu:** Bu rapor GitHub deposuna yazılmamış, doğrulanmış birincil ve ikincil kaynak verileriyle sohbet içinde `14122026_GOOGLE.md` tam içeriği olarak teslim edilmiştir. Yerel çalışma alanındaki geçici analiz dosyaları temizlenmiştir.

---

## 1. Analiz Kimliği ve Veri Kesim Zamanı

- **Hedef Dosya:** `14122026_GOOGLE.md`
- **Oturum / Analiz Kimliği (`session_id` / `analysis_id`):** `NOT_PROVIDED` *(A0 girdisi `14122026_GOOGLE_AI_3.md` içerisinde ayrı `session_id` veya `analysis_id` verilmemiştir)*
- **Ortak Karar Zamanı (`decision_time`):** `2026-12-14 21:14 UTC` (`2026-12-14 16:14 ET` | `2026-12-15 00:14 TRT`)
- **Veri Kesit Tarihi (`asof_date`):** `2026-12-14` *(ABD borsaları düzenli seans kapanışı sonrası)*
- **Dayanak A0 Paketi:** `14122026_GOOGLE_AI_3.md` *(Kullanıcı talimatı uyarınca `PROMPT_GOOGLEAI_1.md` içindeki eski `DDMMYYYY_CHADGPT.md` dosya referansı yerine güncel A0 çıktısı esas alınmıştır; ancak `ARFEZ_AI_v7.0.md` bağlayıcı şartnamesi korunmuştur)*
- **Kanonik Bağlayıcı Şartname:** `ARFEZ_AI_v7.0.md` (`KISIM VI [Bölüm 74–87]` + `EK-F` + onaylı `EK-J`/`EK-M` hükümleri; `OWNER_DECISION_REQUIRED` maddeleri `null == LOCKED` kuralıyla pasif korunmuştur)
- **8 Değişmez Güvenlik/Faz Kilidi & Statü (`ARFEZ_AI_v7.0.md` Yönetici Özeti, `Bölüm 76.11.0`, `EK-F`):**
  `LIVE_EXECUTION_ALLOWED=false`, `AUTO_EXECUTE_DEFAULT=false`, `PHASE_1_CORE_ONLY=true`, `ENABLE_PYRAMIDING=false`, `ENABLE_ASYMMETRIC_TPSL=false`, `ENABLE_CAPITAL_ROTATION=false`, `ENABLE_S_VOLUME_INST=false`, `ENABLE_S_VALUATION=false` *(değiştirilemez / açılması önerilemez; canlı emir yetkisi yok; `A2 Google AI_2` tarafından yürütülecek ayrı ajan denetimi ve bağımsız kaynaklarla doğrulama sürecine tabidir — aynı `Google/Gemini` sağlayıcısı içindeki rol ayrımı bağımsız sağlayıcı doğrulaması değildir; farklı model/sağlayıcı zorunluluğu `OWNER_DECISION_REQUIRED (ODR-12)` kapsamında olup verilmiş veya onaylanmış sayılmaz)*.
- **Operasyonel İş Akışı Notu:** `A0–A5` iş akışı kullanıcı tarafından ayrıca başlatılan harici/operasyonel protokoldür; `ARFEZ_AI_v7.0.md`'nin varsayılan tek ajanlı (`Google/Gemini`) kanonik mimarisini değiştirmez. A1 yalnızca veri/şirket araştırması yapar; fiyat hedefi, `DCF`/`EV→Equity`, teknik `RSI`/`ATR`, `VaR`/`Q_final`, `ARFEZ_Score`/`Exit_Risk_Score` veya `AL/SAT/HOLD/WATCH/TRIM/EXIT` kararı üretmez.

---

## 2. İncelenen Şirketler ve Semboller

Toplam **`44` ABD hissesi/enstrümanı** (`4` açık portföy pozisyonu + `40` izleme listesi adayı) `Bölüm 76.7`, `76.7.1`, `76.8` ve `EK-F` kurallarına göre bağımsız olarak denetlenmiştir (`S&P 500` kontrolü: Wikipedia `List of S&P 500 companies` + `datasets/s-and-p-500-companies` = `503` bileşen; Borsa/CIK kontrolü: `SEC EDGAR` + `Nasdaq API`; Fiyat/Hacim/Geçmiş bar kontrolü: `Yahoo Finance v8/chart` `2y` günlük seri `<= 2026-12-14`, sınır değer `>= 252` bar).

### 2.1. Açık Portföy Pozisyonları (`4` Sembol)

| Sembol | Şirket Tam Adı | CIK | Borsa (SEC / Nasdaq) | `S&P 500` | `GICS` Sektör / `78.3` Adaptörü | `P_14` (`USD`) | `ADV_20` (`$M`) | Geçmiş Bar | `Bölüm 76.7` / `76.8` Statüsü |
|---|---|---|---|---|---|---|---|---|---|
| **GOOGL** | Alphabet Inc. | `0001652044` | NASDAQ / `NASDAQ-GS` | Evet | Communication Services → **1. Standart** *(Medya/Bulut)* | `$266.59` | `$10,543.3M` | `500` | **`CORE_PASS`** *(Portföy — `Core/Non-Core` teyidi `RECONCILIATION_REQUIRED`)* |
| **DDOG** | Datadog, Inc. | `0001561550` | NASDAQ / `NASDAQ-GS` | Evet | Information Technology → **1. Standart / Yazılım** | `$176.00` | `$1,032.3M` | `500` | **`CORE_PASS`** *(Portföy — 14 Ara `%+6.44` yükseliş; gap `%+0.00`)* |
| **META** | Meta Platforms, Inc. | `0001326801` | NASDAQ / `NASDAQ-GS` | Evet | Communication Services → **1. Standart** *(Dijital Reklam/AI)* | `$659.14` | `$9,619.1M` | `500` | **`CORE_PASS`** *(Portföy — 14 Ara Form `144` `PIT_VIOLATION` hariç)* |
| **SKHY** | SK hynix Inc. *(ADS)* | `0002120882` | NASDAQ / `NASDAQ-GS` | Hayır | Semikonduktörler → **1. Standart / 5. Döngüsel Yarı İletken** | `$124.14` | `$2,549.8M` | **`110`** | **`UNIVERSE_OUT_OF_SCOPE`** (`HIST=110 < 252` bar; `10.07.2026` ABD IPO; FPI `20-F/6-K`; açık pozisyon olarak tam araştırıldı) |

#### **`SKHY` (`ADR/ADS` Özel Enstrüman Bağımsız Doğrulaması — `PROMPT_GOOGLEAI_1.md §2`):**
1. **İşlem Gördüğü Borsa ve Durum:** `NASDAQ-GS` üzerinde aktif işlem görüyor (`SEC exchange_sec = Nasdaq`).
2. **`S&P 500` Üyeliği:** **Hayır** (Yabancı Özel İhraççı / `FPI`, `Form 20-F/6-K` tabisi).
3. **İhraççı Kimliği:** `SK hynix Inc.`, Güney Kore Cumhuriyeti kanunlarına tabi (`2091, Gyeongchung-daero, Icheon-si, Gyeonggi-do 17336, Korea`; `CIK 0002120882`, `Commission File No: 001-43391`).
4. **`ADS` Oranı ve Dayanak Pay:** `424B4` izahnamesi (`2026-07-10`) ve `F-6` (`2026-07-01`) uyarınca **1 ADS = 0,1 adet adi hisse (`1:10` oranı; `177.900.000 ADS = 17.790.000 adi hisse`, halka arz fiyatı `$149.00/ADS`)**.
5. **Para Birimi Ayrımı:** ABD'de işlem gören `ADS` **`USD`** cinsindendir; dayanak pay **`KRX KOSPI: 000660`** olup nominal değeri **`₩5.000`** ve finansal raporlaması **`KRW` (Güney Kore Wonu, K-IFRS)** bazındadır. Yetersiz tarih (`110 < 252` bar) nedeniyle yeni alım açısından **`UNIVERSE_OUT_OF_SCOPE`** statüsündedir.

---

### 2.2. İzleme Listesi Adayları (`40` Sembol — `22 CORE_PASS` + `18 UNIVERSE_OUT_OF_SCOPE`)

| # | Sembol | Şirket Tam Adı | CIK | Borsa | `S&P 500` | `78.3` Sektör Adaptörü | `P_14` (`$`) | `ADV_20` (`$M`) | Bar | `Bölüm 76.7` / `76.8` Durumu |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | **MU** | Micron Technology Inc. | `0000723125` | `NASDAQ-GS` | Evet | 1/5. Yarı İletken | `739.65` | `26,796.4` | `500` | **`CORE_PASS` — `EARNINGS_BLACKOUT_DAYS=5` AKTİF (`2026-12-17 AMC`)** |
| 2 | **CRM** | Salesforce, Inc. | `0001108524` | `NYSE` | Evet | 1. Standart / Yazılım | `164.50` | `1,745.1` | `500` | **`CORE_PASS`** |
| 3 | **COF** | Capital One Financial Corp | `0000927628` | `NYSE` | Evet | **2. Bankalar (`Banks`)** | `168.14` | `854.9` | `500` | **`CORE_PASS`** |
| 4 | **ETR** | Entergy Corp | `0000065984` | `NYSE` | Evet | **5. Altyapı (`Utilities`)** | `100.44` | `414.9` | `500` | **`CORE_PASS`** |
| 5 | **SUNB** | Sunbelt Rentals Holdings, Inc. | `0002083785` | `NYSE` | Hayır | 1/5. Ekipman Kiralama | `76.43` | `279.8` | `200` | **`UNIVERSE_OUT_OF_SCOPE`** (`NYSE`, S&P500 dışı, `HIST=200<252`; `12/08` bilanço) |
| 6 | **CCJ** | Cameco Corp | `0001009001` | `NYSE` | Hayır | 5. Emtia / Uranyum (FPI) | `63.57` | `222.5` | `500` | **`UNIVERSE_OUT_OF_SCOPE`** (`NYSE`, S&P500 dışı) |
| 7 | **CRWV** | CoreWeave, Inc. | `0001769628` | `NASDAQ-GS` | Hayır | 1. Standart / AI Bulut | `39.55` | `2,688.7` | `431` | **`CORE_PASS`** *(Negatif net kâr & yüksek CapEx/borç)* |
| 8 | **ITT** | ITT Inc. | `0000216228` | `NYSE` | Hayır | 1. Standart / Sanayi | `218.62` | `243.8` | `500` | **`UNIVERSE_OUT_OF_SCOPE`** (`NYSE`, S&P500 dışı) |
| 9 | **LNT** | Alliant Energy Corp | `0000352541` | `NASDAQ-GS` | Evet | **5. Altyapı (`Utilities`)** | `69.82` | `182.9` | `500` | **`CORE_PASS`** |
| 10 | **CG** | Carlyle Group Inc. | `0001527166` | `NASDAQ-GS` | Hayır | 1. Standart *(Varlık Yön.)* | `35.67` | `158.2` | `500` | **`CORE_PASS`** |
| 11 | **BWA** | BorgWarner Inc. | `0000908255` | `NYSE` | Hayır | 1/5. Otomotiv Parça | `47.45` | `129.6` | `500` | **`UNIVERSE_OUT_OF_SCOPE`** (`NYSE`, S&P500 dışı) |
| 12 | **TTMI** | TTM Technologies Inc. | `0001116942` | `NASDAQ-GS` | Hayır | 1. Standart / Donanım PCB | `59.95` | `221.6` | `500` | **`CORE_PASS`** |
| 13 | **BGC** | BGC Group, Inc. | `0001094831` | `NASDAQ-GS` | Hayır | 1. Standart *(Brokeraj)* | `10.89` | `33.2` | `500` | **`CORE_PASS`** *(`10-K/A` `2026-04-28` mevcut — `DOĞRULAMA_GEREKLİ`)* |
| 14 | **ALH** | Alliance Laundry Holdings Inc. | `0001317685` | `NYSE` | Hayır | 1. Standart / Sanayi | `26.61` | `57.9` | `297` | **`UNIVERSE_OUT_OF_SCOPE`** (`NYSE`, S&P500 dışı) |
| 15 | **GLXY** | Galaxy Digital Inc. | `0001859392` | `NASDAQ-GS` | Hayır | 1. Standart *(Kripto/Veri Mrk.)* | `8.92` | `110.8` | `397` | **`CORE_PASS`** *(14 Ara kapanış farkı `+%0.225` → `CONFLICT`)* |
| 16 | **NATL** | NCR Atleos Corp | `0001974138` | `NYSE` | Hayır | 1. Standart / ATM-FinTech | `49.64` | `41.5` | `500` | **`UNIVERSE_OUT_OF_SCOPE`** (`NYSE`, S&P500 dışı) |
| 17 | **CENX** | Century Aluminum Co | `0000949157` | `NASDAQ-GS` | Hayır | **5. Emtia / Döngüsel** | `26.89` | `47.1` | `500` | **`CORE_PASS`** |
| 18 | **ACCV** | Accelevation Holdings Corp. | `0002141406` | `NASDAQ-GS` | Hayır | 1. Standart / Elektrik Ekip. | `11.45` | `14.1` | `49` | **`UNIVERSE_OUT_OF_SCOPE`** (`ADV<$20M`, `HIST=49<252`; `8-K/A` düzeltme) |
| 19 | **SONO** | Sonos Inc. | `0001314727` | `NASDAQ-GS` | Hayır | 1. Standart / Tüketici El. | `18.37` | `29.1` | `500` | **`CORE_PASS`** |
| 20 | **RUN** | Sunrun Inc. | `0001469367` | `NASDAQ-GS` | Hayır | 1/5. Konut Solar | `7.09` | `63.0` | `500` | **`CORE_PASS`** |
| 21 | **YARW** | Yarrow Bioscience, Inc. | `0001566044` | `NASDAQ-CM` | Hayır | 1. Standart / Biyoteknoloji | `15.01` | `3.9` | `500` | **`UNIVERSE_OUT_OF_SCOPE`** (`ADV=$3.9M<$20M`; 14 Ara kapanış farkı `+%1.043` `CONFLICT`) |
| 22 | **INTC** | Intel Corp | `0000050863` | `NASDAQ-GS` | Evet | 1/5. Yarı İletken | `51.86` | `6,117.1` | `500` | **`CORE_PASS`** *(14 Ara `%-5.11` düşüş; 9A net zarar)* |
| 23 | **XEL** | Xcel Energy Inc. | `0000072903` | `NASDAQ-GS` | Evet | **5. Altyapı (`Utilities`)** | `76.98` | `732.6` | `500` | **`CORE_PASS`** |
| 24 | **MCHP** | Microchip Technology Inc. | `0000827054` | `NASDAQ-GS` | Evet | 1/5. Yarı İletken | `56.66` | `928.9` | `500` | **`CORE_PASS`** *(14 Ara `%-4.77`)* |
| 25 | **AEE** | Ameren Corp | `0001002910` | `NYSE` | Evet | **5. Altyapı (`Utilities`)** | `105.78` | `252.1` | `500` | **`CORE_PASS`** |
| 26 | **CLS** | Celestica Inc. | `0001030894` | `NYSE` | Hayır | 1. Standart / Elektronik Ürt. | `201.17` | `634.1` | `500` | **`UNIVERSE_OUT_OF_SCOPE`** (`NYSE`, S&P500 dışı) |
| 27 | **EMXC** | iShares MSCI EM ex China ETF | `N/A (ETF)` | `NASDAQ-GM` | Hayır | `NOT_APPLICABLE` (ETF) | `82.23` | `320.0` | `500` | **`UNIVERSE_OUT_OF_SCOPE`** (`ETF` — `Bölüm 76.7.1`) |
| 28 | **TPG** | TPG Inc. | `0001880661` | `NASDAQ-GS` | Hayır | 1. Standart *(Alt. Varlık Yön.)* | `43.16` | `118.5` | `500` | **`CORE_PASS`** |
| 29 | **CRBG** | Corebridge Financial, Inc. | `0001889539` | `NYSE` | Hayır | **3. Sigorta (`Life Insurance`)** | `30.15` | `153.8` | `500` | **`UNIVERSE_OUT_OF_SCOPE`** (`NYSE`, S&P500 dışı; `10-K/A`) |
| 30 | **OGE** | OGE Energy Corp. | `0001021635` | `NYSE` | Hayır | **5. Altyapı (`Utilities`)** | `49.83` | `96.9` | `500` | **`UNIVERSE_OUT_OF_SCOPE`** (`NYSE`, S&P500 dışı) |
| 31 | **AA** | Alcoa Corp | `0001675149` | `NYSE` | Hayır | **5. Emtia / Alüminyum** | `34.59` | `159.2` | `500` | **`UNIVERSE_OUT_OF_SCOPE`** (`NYSE`, S&P500 dışı) |
| 32 | **VRNS** | Varonis Systems Inc. | `0001361113` | `NASDAQ-GS` | Hayır | 1. Standart / Yazılım | `49.70` | `236.1` | `500` | **`CORE_PASS`** *(9A net zarar, pozitif OCF)* |
| 33 | **DPC** | DPC Holdings PLC | `0002107018` | `NYSE` | Hayır | 1/5. Metal Döküm | `34.72` | `50.4` | `120` | **`UNIVERSE_OUT_OF_SCOPE`** (`NYSE`, S&P500 dışı, `HIST=120<252`) |
| 34 | **SYNA** | Synaptics Inc. | `0000817720` | `NASDAQ-GS` | Hayır | 1/5. Yarı İletken | `116.00` | `190.8` | `500` | **`CORE_PASS`** *(Q1 FY27 net zarar & negatif OCF)* |
| 35 | **ABCL** | AbCellera Biologics Inc. | `0001703057` | `NASDAQ-GS` | Hayır | 1. Standart / Biyoteknoloji | `10.82` | `27.9` | `500` | **`CORE_PASS`** *(Negatif net kâr, pozitif 9A OCF)* |
| 36 | **ACHR** | Archer Aviation Inc. | `0001824502` | `NYSE` | Hayır | 1. Standart / Havacılık | `2.97` | `84.5` | `500` | **`UNIVERSE_OUT_OF_SCOPE`** (`NYSE`, S&P500 dışı, `P=$2.97<$5`) |
| 37 | **PAYO** | Payoneer Global Inc. | `0001845815` | `NASDAQ-GM` | Hayır | 1. Standart / FinTech | `7.19` | `22.1` | `500` | **`CORE_PASS`** |
| 38 | **BXMT** | Blackstone Mortgage Trust | `0001061630` | `NYSE` | Hayır | **4. GYO / REIT (`Mortgage`)** | `10.29` | `34.4` | `500` | **`UNIVERSE_OUT_OF_SCOPE`** (`NYSE`, S&P500 dışı) |
| 39 | **TE** | T1 Energy Inc. | `0001992243` | `NYSE` | Hayır | 1/5. Solar/Yarı İletken | `1.02` | `28.2` | `500` | **`UNIVERSE_OUT_OF_SCOPE`** (`NYSE`, S&P500 dışı, `P=$1.02<$5`, `10-K/A`, diff `+%0.493` `CONFLICT`) |
| 40 | **BCBP** | BCB Bancorp Inc. | `0001228454` | `NASDAQ-GM` | Hayır | **2. Bankalar (`Savings`)** | `8.00` | `3.3` | `500` | **`UNIVERSE_OUT_OF_SCOPE`** (`ADV=$3.3M<$20M`; 9A net zarar) |

*(Kısaltma Notu: `Bölüm 76.7` uyarınca `NYSE` hisseleri yalnızca `S&P 500` üyesiyseler [`CRM, COF, ETR, AEE`] Phase-1 çekirdek evrene girer. Portföy dışındaki 18 `UNIVERSE_OUT_OF_SCOPE` sembol için yalnızca temel evren/bildirim/kalite denetimi yapılmıştır; açık portföyde yer alan `SKHY` ise `HIST<252` olmasına rağmen tam incelemeye alınmıştır.)*

---

## 3. Kaynak Envanteri

> **Koşullu Kalite Alanı Kuralı (`Bölüm 76.9`):** `quality_status` her kayıt için zorunludur. `macro_quality_status` yalnızca `is_macro=True` makro/rejim verilerinde zorunludur; aşağıdaki tablodaki tüm kayıtlar şirket/enstrüman/piyasa verisi (`is_macro=False`) olduğundan `macro_quality_status = NOT_REQUIRED (is_macro=False)` durumundadır. `field_quality`, `EK-O.1.4` 6-etiketli `QualityEnum` sözlüğüdür.

| Kaynak Adı | Tür | İlgili Sembol & Kapsam | `asof_date` | `available_at` (`UTC`) | `quality_status` / `macro_quality_status` / `field_quality` | Doğrudan URL / Belge Kimliği |
|---|---|---|---|---|---|---|
| **SEC EDGAR `company_tickers_exchange.json`** | Birincil | 43 ABD ihraççısı CIK & borsa eşlemesi | `2026-12-14` | `<= 2026-12-14T21:14:00Z` | `quality_status=VALID` \| `macro=N/A (is_macro=False)` \| `field_quality={"cik":"VALID","exchange":"VALID"}` | `https://www.sec.gov/files/company_tickers_exchange.json` |
| **SEC EDGAR `submissions/CIK*.json`** | Birincil | 43 ihraççının `10-K/10-Q/8-K/6-K/Form 4/S-3/S-4` bildirimleri | `2026-12-14` | Dosya bazlı (`acceptanceDateTime <= 21:14Z`; `META 144` hariç) | `quality_status=VALID` *(META 144 `PIT_VIOLATION` ayrıldı)* \| `macro=N/A` \| `field_quality={"form":"VALID","acceptanceDateTime":"VALID"}` | `https://data.sec.gov/submissions/CIK{10-hane}.json` |
| **SEC EDGAR `api/xbrl/companyfacts`** | Birincil | ABD GAAP `10-K/10-Q` XBRL finansal verileri | `2026-10-31` *(çoğu `2026-09-30`)* | Dosya `filed` tarihi `<= 2026-12-14T21:14Z` | `quality_status=VALID` *(FPI `SKHY`/`CCJ` XBRL yok→`MISSING`; negatif `EPS/FCF`→`SPEC_CONFLICT`)* \| `macro=N/A` \| `field_quality={"gaap_tags":"VALID","debt_maturity_24m":"MISSING"}` | `https://data.sec.gov/api/xbrl/companyfacts/CIK{10-hane}.json` |
| **SK hynix `Form 6-K` & `424B4` / `F-6`** | Birincil | `SKHY` Q3 K-IFRS sonuçlar, Value-up, `1:10` ADS oranı | `2026-09-30` / `2026-12-10` | `2026-07-09T23:48Z` – `2026-12-10T12:41Z` | `quality_status=VALID` \| `macro=N/A` \| `field_quality={"krw_results":"VALID","usd_translation_q3":"MISSING"}` | `0001193125-26-461909` (`d166755d6k.htm`), `0001193125-26-299963` (`424B4`), `0001193125-26-492655` |
| **Wikipedia & GitHub `S&P 500` Listesi** | İkincil *(Teyitli)* | `503` S&P 500 bileşeni & GICS alt sektör | `2026-12-14` | `<= 2026-12-14T21:14Z` | `quality_status=VALID` \| `macro=N/A` \| `field_quality={"constituents":"VALID","gics":"VALID"}` | `https://en.wikipedia.org/wiki/List_of_S%26P_500_companies` |
| **Nasdaq `quote/*/info` & `historical`** | Birincil/İkincil Borsa Akışı | 44 sembol `12/11` resmi EOD & `12/14 16:00 ET` kapanış | `2026-12-11` / `2026-12-14` | `2026-12-14T21:00Z`–`21:31Z` *(ET 16:00 kapanış verisi)* | `quality_status=VALID` *(`GLXY, YARW, TE` `CONFLICT`; `12/14` `historical` henüz yok→`DELAYED`)* \| `macro=N/A` \| `field_quality={"close_1211":"VALID","close_1214_reg":"VALID","hist_1214":"DELAYED"}` | `https://api.nasdaq.com/api/quote/{SYM}/info?assetclass=stocks` |
| **Yahoo Finance `v8/chart` (2y günlük)** | İkincil | 44 sembol 500 bar OHLCV, `ADV_20`, split/temettü | `2026-12-14` | `2026-12-14T21:00Z` | `quality_status=VALID` *(`12/11` Nasdaq ile `%0.00` uyum)* \| `macro=N/A` \| `field_quality={"ohlcv":"VALID","adv20":"VALID"}` | `https://query1.finance.yahoo.com/v8/finance/chart/{SYM}` |
| **Nasdaq `calendar/earnings` & `financials` / `eps`** | İkincil | Bilanço takvimi (`Dec 7–23`), normalize yıllık mali tablolar, konsensüs EPS | `2026-12-14` | `<= 2026-12-14T21:14Z` | `quality_status=VALID` *(`up_revs/down_revs` sayıları yok→`MISSING`)* \| `macro=N/A` \| `field_quality={"earnings_cal":"VALID","rev_counts_30d":"MISSING"}` | `https://api.nasdaq.com/api/calendar/earnings?date=2026-12-17` |
| **Nasdaq News / Web Araması (`DDOG`)** | İkincil | `DDOG` 14 Ara `%+6.44` & Russell Top 200 geçişi | `2026-12-14` | `2026-12-12` / `2026-12-14` | `quality_status=VALID` \| `macro=N/A` \| `field_quality={"russell_reconstitution":"VALID"}` | Nasdaq `news-headlines?symbol=DDOG` & web doğrulama |

---

## 4. Şirket Haberleri ve Kurumsal Gelişmeler (Olay Envanteri)

**20 İş Günü Penceresi:** `2026-11-16` – `2026-12-14` (`decision_time = 2026-12-14T21:14:00Z`). `age_days = (decision_time - first_published_at/available_at)` gün cinsinden hesaplanmıştır (`7` günlük yarı ömür `w = exp(-ln(2)*age_days/7.0)` için A2'ye aktarılır). Tekrar eden basın bültenleri tekilleştirilmiştir. **Sayısal `S_news` skoru atanmamıştır.**

| Sembol | Tekilleştirilmiş Olay Özeti | `event_occurred_at` | `first_published_at` / `available_at` (`UTC`) | `last_updated_at` | `20 İş Günü`? | `age_days` | Önemlilik Filtresi (4 Ölçüt) | `78.8` `S_news` Kategorik Önerisi |
|---|---|---|---|---|---|---|---|---|
| **CRWV** | **$4.347B `DDTL 4.5` Kredi Sözleşmesi** (Morgan Stanley / MUFG, GPU/CapEx finansmanı, vade `2032-12-11`) | `2026-12-11` | `2026-12-14T21:04:34Z` | `2026-12-14T21:04:34Z` | **EVET** | **`0.01`** | SEC 8-K teyitli; sermaye yapısı/CapEx'e yüksek maddi etki; yapısal borçlanma | **`MODERATE_POSITIVE`** *(likidite/müşteri kontratı icrası)* ile **kaldıraç riski uyarısı** |
| **DDOG** | **Russell Top 200 / Top 200 Growth Endeks Geçişi & 14 Ara `%+6.44` Yükseliş** (`gap +0.00%`) | `2026-12-12` / `14` | `2026-12-12` *(saat net değil)* | `2026-12-14` | **EVET** | **`~2.0`** *(yaklaşık; saat yok)* | İkincil medya/endeks teyitli; pasif akım desteği; ana iş tezini değiştirmez | **`MODERATE_POSITIVE`** |
| **SKHY** | **Hazine Payı Devri (`31.019` adi hisse opsiyon kullanımı, `₩89.449/pay`)** (`6-K`) | `2026-12-10` | `2026-12-10T12:41:18Z` | `2026-12-10T12:41:18Z` | **EVET** | **`4.36`** | SEC `6-K` teyitli; toplam sermayeye oranla çok küçük (`~₩2.77B`) | **`NEUTRAL_OR_NO_MATERIAL_EVENT`** (`NO_MATERIAL_IMPACT`) |
| **AA** | **Tahvil Geri Alım İhalesi (`Tender Offers`) Başlatılması** (`8-K Item 8.01`) | `2026-12-10` | `2026-12-10T13:46:24Z` | `2026-12-10T13:46:24Z` | **EVET** | **`4.31`** | SEC `8-K` teyitli; borç profili optimizasyonu | **`MODERATE_POSITIVE`** |
| **ACHR** | **Wisk Aero / SkyGrid / Insitu Satın Alımı Kapanışı (`12/01`), Yapılandırma Maliyeti (`12/04`) & Pay Satış İzahnamesi (`12/11`)** + 14 Ara `%-6.60` | `2026-12-01`–`11` | `2026-12-11T21:30:42Z` *(son ek)* | `2026-12-11T21:30:42Z` | **EVET** | **`2.99`** | SEC `8-K` teyitli; varant/pay seyrelmesi ve nakit yakım riski | **`MODERATE_NEGATIVE`** *(seyrelme & nakit çıkışı baskısı)* |
| **SUNB** | **Q2 FY27 Bilanço Açıklaması (`EPS $1.37 vs $1.16 bek.`) + `10-Q` (`12/08`) + Yönetici Bildirimi (`Item 5.02`, `12/10`)** | `2026-12-08`–`10` | `2026-12-08T12:03:20Z` | `2026-12-10T11:00:24Z` | **EVET** | **`6.38`** *(bilanço)* | SEC `8-K/10-Q` & Nasdaq teyitli; beklenti üstü kâr | **`MODERATE_POSITIVE`** |
| **META** | **CTO Andrew Bosworth Rule `16a-1(f)` Yönetici Tanımı Güncellemesi (`8-K Item 5.02`)** | `2026-12-08` | `2026-12-08T21:38:52Z` | `2026-12-08T21:38:52Z` | **EVET** | **`6.00`** | SEC `8-K` teyitli; görev değişikliği yok (teknik yönetici statüsü) | **`NEUTRAL_OR_NO_MATERIAL_EVENT`** (`NO_MATERIAL_IMPACT`) |
| **SKHY** | **Chongqing Paketleme Tesisi Hisse Satışı Söylentisi Yalanlaması (`6-K`)** | `2026-12-08` | `2026-12-08T11:10:58Z` | `2026-12-08T11:10:58Z` | **EVET** | **`6.42`** | SEC `6-K` teyitli; aktif satış planı bulunmadığı beyanı | **`NEUTRAL_OR_NO_MATERIAL_EVENT`** |
| **ALH** | **Ana Ortak (`BDT Badger Holdings`) İkincil Pay Satışı Yüklenim Sözleşmesi & `S-3ASR`** | `2026-12-07` | `2026-12-09T21:45:10Z` | `2026-12-09T21:45:10Z` | **EVET** | **`4.98`** | SEC `8-K` & `S-3ASR` teyitli; ikincil arz arz baskısı | **`MODERATE_NEGATIVE`** *(kısa vadeli arz fazlası)* |
| **COF / TPG** | **Goldman Sachs 2026 Finans Konferansı Sunumları (`8-K Item 7.01`)** | `2026-12-08` | `2026-12-07T21:05:26Z` (`COF`) / `12-09T02:23Z` (`TPG`) | — | **EVET** | **`6.99` / `5.79`** | SEC `8-K` teyitli; yeni rehberlik veya yapısal değişiklik tespit edilmedi | **`NEUTRAL_OR_NO_MATERIAL_EVENT`** (`NO_MATERIAL_IMPACT`) |
| **CRM** | **Q3 FY27 Bilanço Sonuçları (`8-K 2.02`, `10-Q`) & `S-3ASR` Raf Kaydı (`12/02–03`)** | `2026-12-02`–`03` | `2026-12-02T21:06:37Z` | `2026-12-02T23:34:10Z` | **EVET** | **`12.01`** | SEC `8-K/10-Q/S-3ASR` teyitli; rutin bilanço ve raf yenilemesi | **`NEUTRAL_OR_NO_MATERIAL_EVENT`** |
| **SKHY** | **Ohio DRAM Tesisi & Solidigm `₩60T` NAND Tesisi Söylenti Yalanlamaları (`6-K`)** | `2026-11-27`–`12-01` | `2026-12-01T11:03:49Z` (`Ohio`) | `2026-12-01T11:03:49Z` | **EVET** | **`13.42`** | SEC `6-K` teyitli; kesinleşmiş yatırım kararı yok | **`NEUTRAL_OR_NO_MATERIAL_EVENT`** |
| **SKHY** | **2026 Kurumsal Değer Artırma (`Value-up`) Planı: ~`₩100T` Paydaş İadesi & `₩99T` Net Nakit (`6-K`)** | `2026-11-25` | `2026-11-25T12:56:07Z` | `2026-11-25T12:56:07Z` | **EVET** | **`19.35`** | SEC `6-K` teyitli; `>= ₩30T` nakit temettü + `>= ₩60T` hisse geri alım/itfa | **`STRONG_POSITIVE_CATALYST`** |
| **GOOGL** | **C$6 Milyar CAD Tahvil İhracı Kapanışı (`%4.10–%6.00`, vade `2029–2066`, `8-K Item 8.01`)** & `ex-div $0.22` (`12/07`) | `2026-11-24` / `12-07` | `2026-11-24T21:49:44Z` | `2026-11-24T21:49:44Z` | **EVET** | **`19.98`** | SEC `8-K` teyitli; AI CapEx finansman likiditesi ve kur çeşitlendirmesi | **`NEUTRAL_OR_NO_MATERIAL_EVENT`** *(rutin yatırım dereceli borçlanma)* |
| **ACCV** | **`8-K/A` Q3 2026 Bilanço Bülteninde İki Hata Düzeltmesi (`Item 2.02`)** & CCO Ataması (`11/19`) | `2026-11-16`–`19` | `2026-11-16T13:04:21Z` | `2026-11-19T21:06:54Z` | **EVET** | **`28.34`** *(takvim günü)* | SEC `8-K/A` teyitli (`20 iş günü` sınırında); raporlama kontrol hassasiyeti | **`MODERATE_NEGATIVE`** *(muhasebe/açıklama hatası düzeltmesi)* |
| **TE** | **`ATM` Hisse Satış Anlaşması (`Roth Capital`, `11/16`) & CFO'nun Başkanlığa Atanması (`11/18`)** | `2026-11-16`–`18` | `2026-11-16T11:58:04Z` | `2026-11-18T21:35:44Z` | **EVET** | **`28.39`** | SEC `8-K` teyitli; `$1.02` hissede seyreltici ATM programı | **`MODERATE_NEGATIVE`** |
| **MU** | **Yaklaşan Bilanço Takvimi (`2026-12-17 AMC`, konsensüs `$38.01`)** | `2026-12-17` *(gelecek)* | `<= 2026-12-14T21:14Z` | `2026-12-14` | **EVET** *(takvim)* | **`N/A`** *(olay gerçekleşmedi)* | Nasdaq bilanço takvimi teyitli; `Bölüm 76.8` 5-gün alım yasağı aktif | **`NEUTRAL_OR_NO_MATERIAL_EVENT`** *(takvim kilidi)* |

*(Not: `Form 4` içeriden alım/satım bildirimleri XBRL sayılmamış olup Bölüm 5'te listelenmiştir; 20 iş günü içinde maddi haber vermeyen rutin `Form 4`/`Item 5.07` genel kurul oylamaları `NO_MATERIAL_IMPACT` olarak filtrelenmiştir.)*

---

## 5. Resmî Bildirimler (SEC / IR ve Varsa Kapsam Dışı Notlu KAP)

*(BIST/KAP kapsamındaki bir sembol A0 paketinde bulunmadığından `KAP` bildirimi yoktur. `Form 4` yalnızca içeriden işlem bildirimi olarak ayrılmıştır; `S-3`/`S-4` belgeleri gerçek amaçlarına göre ayrıştırılmıştır.)*

| Sembol | Son Yıllık Bildirim | Son Çeyreklik Bildirim | Son `20 İş Günü` İçindeki Kritik `8-K / 6-K / 8-K/A / S-3 / S-4 / Form 4` Bildirimleri | `available_at` (`UTC`) | Amaç & Özet İçerik |
|---|---|---|---|---|---|
| **GOOGL** | `10-K` (`2026-02-05`, FY25) | `10-Q` (`2026-10-29`, Q3 `26) | `8-K` (`11/24` `Item 8.01`), `424B5` (`11/19`), **`11` adet `Form 4`** | `2026-11-24T21:49:44Z` (`8-K`) | `S-3ASR` (`2026-06-01`) rafından C$6B tahvil ihracı; içeriden rutin satışlar (`Form 4`, XBRL değil) |
| **DDOG** | `10-K` (`2026-02-18`, FY25) | `10-Q` (`2026-11-04`, Q3 `26) | **`11` adet `Form 4`** (`11/16–12/10`) | `2026-12-10T21:44:29Z` | İçeriden yönetici hisse satışları (`Form 4` — XBRL değil) |
| **META** | `10-K` (`2026-01-29`, FY25) | `10-Q` (`2026-10-22`, Q3 `26) | `8-K` (`12/08` `5.02`), `8-K` (`11/23` `8.01`), **`18` adet `Form 4`**, **`Form 144` (`12/14` `PIT_VIOLATION`!)** | `2026-12-08T21:38:52Z` (`8-K`) / `21:24:43Z` (`144`) | `8-K` CTO Rule `16a-1` tanımı; `S-3ASR` (`10/26`) borç rafı; `12/14 21:24:43Z` Form `144` **PIT dışlandı** |
| **SKHY** | `F-1/424B4` (`2026-07-10` IPO; ilk `20-F` henüz yok) | `6-K` (`2026-11-16`, Q3 `26) | `7` adet `6-K`: `12/10` (opsiyon pay devri), `12/08` & `12/01` & `11/27` (medya yalanlama), `11/25` (`Value-up`), `11/20` (`SPC2` CB), `11/16` (Q3 rapor) | `2026-11-16T11:27Z` – `2026-12-10T12:41Z` | FPI `6-K` bildirimleri; Q3 `26 gelir `₩104.6T`, `₩99T` net nakit, ~`₩100T` paydaş iade planı |
| **MU** | `10-K` (`2026-10-09`, FY26 `09/03`) | `10-Q` (`2026-06-25`) | Yok (`0` bildirim; **`2026-12-17 AMC` Q1 FY27 bilançosu bekliyor**) | `2026-10-09` (`10-K`) | 20 iş gününde yeni SEC bildirimi yok |
| **CRM** | `10-K` (`2026-03-02`, FY26 `01/31`) | `10-Q` (`2026-12-03`, Q3 `27) | `8-K` (`12/02`), `10-Q` (`12/03`), **`S-3ASR` (`12/03`)**, `12` adet `Form 4` | `2026-12-02T21:06Z` – `23:34Z` | Q3 sonuçları + otomatik karma menkul kıymet raf kaydı (`S-3ASR` — doğrudan sermaye artırımı değil, raf) |
| **CRWV** | `10-K` (`2026-03-02`, FY25) | `10-Q` (`2026-11-12`, Q3 `26) | **`8-K` (`2026-12-14`)**, `8-K` (`12/09`), **`S-3ASR` (`12/07`)**, `9` adet `Form 4` | **`2026-12-14T21:04:34Z`** | `21:14Z` kesiminden 10 dk önce `$4.347B` `DDTL 4.5` tesisi `8-K`si; `12/07` `S-3ASR` raf kaydı |
| **COF / ETR / LNT / AEE** | `10-K` (`2026-02`) | `10-Q` (`2026-10/11`) | `COF 8-K` (`12/07` & `11/16`), `ETR 16x F4`, `AEE 2x F4` (`S-3ASR` `08/04`), `LNT` (`S-3ASR` `11/06`) | `<= 2026-12-08T21:20Z` | `COF` aylık kredi temerrüt metrikleri & konferans; utility şirketlerinde rutin bildirimler |
| **ITT / ALH / AA / ACHR / TE** | `10-K` (`2026-02/03`; `TE 10-K/A` `04/30`) | `10-Q` (`2026-10/11`) | `ITT 8-K` (`12/04` `1.01/2.03`), `ALH 8-K/S-3ASR` (`12/07–09`), `AA 8-K` (`12/10` & `S-4` `09/01` M&A/değişim), `ACHR 8-K` (`12/02,04,11`), `TE 8-K/424B5` (`11/16,18`) | `<= 2026-12-11T21:30Z` | `AA S-4` (`09/01`) birleşme/değişim amaçlıdır (otomatik nakit bedelli artırım değildir); `ACHR` & `TE` sermaye seyrelmesi |
| **BGC / CRBG / TE** | **`10-K/A` (`2026-04-22 / 28 / 30`)** | `10-Q` (`2026-11`) | `BGC 8-K` (`11/18`), `CRBG 2x F4`, `TE 8-K` (`11/16, 11/18`) | `2026-04-22`–`30` (`10-K/A`) | **Restatement vs Part III Yönetişim Düzeltmesi teyidi eksik → `DOĞRULAMA_GEREKLİ`** |
| **ACCV / OGE / SUNB** | `SUNB/OGE 10-K`; `ACCV None` | `10-Q` (`11/13`–`12/08`) | `ACCV 8-K/A` (`11/16` Q3 hata düz.), `OGE 8-K/A` (`12/07` `5.02`), `SUNB 8-K/10-Q` (`12/08,10`) | `2026-11-16`–`12-10` | `ACCV 8-K/A` bilanço bülteni hata düzeltmesi (`Item 2.02`); `OGE 8-K/A` yönetici ek bilgi (`Item 5.02`) |

---

## 6. Finansal Rapor ve Sektör-Uyumlu Temel Veri Tablosu

### 6.1. Kanonik Kaynak Mutabakatı (`Bölüm 76.9` — Yeni Eşik Uydurulmamıştır)

1. **Fiyat / OHLCV Mutabakatı (`Yahoo Finance` vs `Nasdaq`, Tolerans `<= %0,20`):**
   - **Resmî EOD (`2026-12-11`):** `Nasdaq historical` resmi EOD tablosu ile `Yahoo` `2026-12-11` kapanışı **`44/44` sembolde `%0,000` farkla (`$0.00` sapma) birebir eşleşmiştir (`VALID`)**. *(EOD yayın + 4 saat penceresi; A1 operasyonel yorumlaması: aynı kapanış barı üzerinden yayın-sonrası teyit.)*
   - **`2026-12-14` Kapanış Karşılaştırması (`Yahoo` vs `Nasdaq 16:00 ET regular close proxy`):** `44` sembolün `41`'inde fark **`<= %0,20`** sınırındadır (`GOOGL -$0.01 / -%0,004`, `DDOG $0.00 / %0,000`, `META +$0.07 / +%0,011`, `SKHY +$0.04 / +%0,032`, `MU +$0.68 / +%0,092`, `CRM +$0.06 / +%0,036`). **`Nasdaq historical` `12/14` satırı `21:30 UTC` itibarıyla henüz yayımlanmamıştır (`DELAYED`).**
   - **Tolerans Aşımı / `CONFLICT` Kayıtları (`> %0,20`):**
     - **`GLXY`:** Yahoo `$8.92` vs Nasdaq `16:00 ET` `$8.90` → mutlak `+$0.02`, **`+%0,225`** (`CONFLICT` — A2'ye `WAIT("DATA_QUALITY")` kontrolü iletilir).
     - **`YARW`:** Yahoo `$15.01` vs Nasdaq `16:00 ET` `$14.855` → mutlak `+$0.155`, **`+%1,043`** (`CONFLICT`, düşük likidite `ADV $3.88M`, `UNIVERSE_OUT_OF_SCOPE`).
     - **`TE`:** Yahoo `$1.02` vs Nasdaq `16:00 ET` `$1.015` → mutlak `+$0.005`, **`+%0,493`** (`CONFLICT`, `$5` altı `UNIVERSE_OUT_OF_SCOPE`).
2. **Kurumsal Aksiyon Mutabakatı (`0` Sapma, `T+0` Öncesi):**
   - `GOOGL`: `$0.22` temettü (`ex_date 2026-12-07`), Yahoo split/div serisiyle teyitli.
   - `YARW`: `2026-07-27` `1:50` ters bölünme Yahoo kurumsal aksiyon serisinde tespit edildi (`SEC` teyidi eksik → `DOĞRULAMA_GEREKLİ`).
   - `SKHY`: `1:10` ADS oranı (`424B4` birincil teyitli); Q3 temettü kayıt tarihi `2026-11-30` (`6-K`, tutar yönetim kurulu kararı bekleniyor/`NOT_AVAILABLE`).
3. **Bilanço / XBRL vs İkincil Sağlayıcı (`Nasdaq Financials`) Mutabakatı (Tolerans `<= %0,50`):**

| Sembol & Dönem | Kalem (`$ Milyon`) | `SEC EDGAR XBRL` (`available_at`) | `Nasdaq Financials` | Mutlak & `%` Fark | Birim / GAAP / Hisse Kontrolü & Sonuç |
|---|---|---|---|---|---|
| **GOOGL** (`FY25 10-K`) | Gelir / Net Kâr / Nakit+ST Yat. | `$402,836` / `$132,170` / `$126,843` (`2026-02-05`) | `$402,836` / `$132,170` / `$126,843` | `$0` (**`%0,000`**) | XBRL USD vs Nasdaq `$k` → **`VALID`** |
| **DDOG** (`FY25 10-K`) | Gelir / Net Kâr / Nakit | `$3,427.16` / `$107.74` / `$401.31` (`2026-02-18`) | `$3,427.16` / `$107.74` / `$401.31` | `$0` (**`%0,000`**) | Birebir GAAP uyum → **`VALID`** |
| **META** (`FY25 10-K`) | Gelir / Net Kâr / Nakit+ST Yat. | `$200,966` / `$60,458` / `$81,592` (`2026-01-29`) | `$200,966` / `$60,458` / `$81,592` | `$0` (**`%0,000`**) | Birebir GAAP uyum → **`VALID`** |
| **MU** (`FY26 10-K`, `09/03`) | Gelir / Brüt Kâr / Net Kâr | `$133,188` / `$107,504` / `$84,969` (`2026-10-09`) | `$133,188` / `$107,504` / `$84,969` | `$0` (**`%0,000`**) | Birebir GAAP uyum → **`VALID`** |
| **CRM** (`FY26 10-K`, `01/31`) | Gelir / Net Kâr / Nakit | `$41,525` / `$7,457` / `$7,327` (`2026-03-02`) | `$41,525` / `$7,457` / `$7,327` | `$0` (**`%0,000`**) | Birebir GAAP uyum → **`VALID`** |
| **CRWV** (`FY25 10-K`) | Gelir / Net Kâr / **Nakit** | `$5,131` / `-$1,167` / **`$3,127`** (`2026-03-02`) | `$5,131` / `-$1,167` / **`$3,946`** | Gelir/NI `%0,000`; **Nakit `+$819M` (`+%26,19%`)** | **Nakit kaleminde `CONFLICT`** *(Nasdaq kısıtlı nakdi eklemiş olabilir; ikincil nakit reddedilir, XBRL `$3,127M` esastır)* |
| **SKHY** (`9A 26 6-K`) | Gelir / Faaliyet Kârı (`KRW`) | `₩236,510,516M` / `₩181,486,709M` (`2026-11-16`) | `None` *(FPI tablo yok)* | `N/A` | Birincil `6-K` (`K-IFRS`) esastır; ikincil tablo `MISSING` |

---

### 6.2. Açık Portföy ve Öne Çıkan `CORE_PASS` Şirketlerin Çekirdek Finansal Verileri (`Bölüm 78.3`, `78.4`)

*(Tüm XBRL verileri `GAAP` ve `USD Milyon` cinsindendir [`SKHY` hariç: `K-IFRS KRW Milyar`]; `SBC` kalemi `Bölüm 78.4` gereği A2'nin FCF/EBIT hesaplarında geri eklememesi için ayrı sütunda verilmiştir. `Cash Runway` formülü `(Cash & ST Inv) / max(|Annual_FCF_Burn|, 1e-6)` matematiksel olarak **yıl** verir; ay dönüşümü (`× 12`) şartnamede tanımlanmadığından **`SPEC_CONFLICT / DOĞRULAMA_GEREKLİ`** notuyla ham yıllık girdi verilir.)*

| Sembol (Adaptör) | Dönem (`fiscal_period_end`, `filed`) | Gelir | Faaliyet Kârı (`EBIT`) | Net Kâr | `OCF` | `CapEx` | `FCF` (`OCF-CapEx`) | **`SBC` (Ayrı)** | Nakit + ST Yatırım | Toplam Borç (`LT+ST`) + Kira | Seyreltilmiş Pay (`M`) & EPS | Finansal Kalite / Borç-Refinansman Notu (`NEEDS_CALIBRATION` eşik uyarısı) |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| **GOOGL** (1. Standart) | `9A 2026` (`2026-09-30`, `10/29`) | `$357,269` | `$121,042` | `$201,239` | `$127,149` | `$131,953` | **`-$4,804`** | `$23,338` | `$265,098` *(`$56,334+$208,764`)* | `$126,118` + `$20,508` kira | `12,324` \| `$16.33` | **9A FCF negatif** (AI CapEx `+$68B` YoY); `OCF/NI = 0.63` (net kâr yatırım kazancı içeriyor); C$6B tahvil ihracı sonrası likidite güçlü; 24ay vade/revolver tam tablosu XBRL özetinde `MISSING`. |
| **DDOG** (1. Yazılım) | `9A 2026` (`2026-09-30`, `11/04`) | `$3,325.0` | `$87.5` | `$215.4` | `$940.4` | `$32.1` | `$908.3` | `$654.3` | `$881.2` *(Nakit; ST Inv Q3 XBRL `MISSING`)* | Borç XBRL `N/A`; `$320.6` kira | `371.4` \| `EPS XBRL N/A` | `OCF/NI = 4.37` (yüksek `SBC` `$654.3M` = gelirin `%19.7`'si); Brüt Kâr `$2,638.5M` (`%79.4` marj); `GAAP` vs `Non-GAAP` farkı yüksek. |
| **META** (1. Standart) | `9A 2026` (`2026-09-30`, `10/22`) | `$181,712` | `$54,635` | `$52,481` | `$96,873` | `$83,055` | `$13,818` | `$21,053` | `$82,449` *(`$11,222+$71,227`)* | `$83,669` + `$31,173` kira | `2,568` \| `EPS XBRL N/A` | Yoğun CapEx (`$83.1B`) FCF'yi daraltmış (`FCF/NI = 0.26`), Net Nakit sınırda (`~$82.4B` vs `$83.7B` finansal borç). |
| **SKHY** (1/5. Yarı İletken, `KRW Milyar`) | `9A 2026` (`2026-09-30`, `11/16 6-K`) | `₩236,511` | `₩181,487` | `₩174,044` | `₩145,634` | `NOT_AVAILABLE` *(Taahhüt `₩42,706B`)* | `NOT_AVAILABLE` | `NOT_AVAILABLE` | `₩114,460` *(Nakit `38.3T` + ST `76.1T`)* | `₩15,800` borç + `>₩465B` kira | Adi Hisse `EPS ₩243,776` (`9A`) | `6-K 11/25`: Net nakit `₩99T`. `1:10` ADS; `USD` çevrim kuru `Q3` raporda `MISSING`; **`20-F` henüz yok**. |
| **MU** (1/5. Yarı İletken) | `FY26 10-K` (`2026-09-03`, `10/09`) | `$133,188` | `$99,340` | `$84,969` | `$89,675` | `$30,712` | `$58,963` | `$1,333` | `$38,364` *(+ST Inv `$5.1B` Nasdaq)* | `$3,283` + `~$0.65B` kira | `1,143` \| `EPS N/A` | Net nakit `+$35B+`; `Restatement: Yok`; **`12/17 AMC` bilanço blackout aktif**. |
| **CRM** (1. Yazılım) | `9A FY27` (`2026-10-31`, `12/03`) | `$34,108` | `$7,335` | `$7,667` | `$9,604` | `$484` | `$9,120` | `$2,753` | `$6,624` | `$39,295` + `$2,408` kira | `838` \| `EPS N/A` | Brüt marj `%77.1` (`$26,308M`); yüksek finansal borç (`$39.3B`) ama güçlü `OCF/NI = 1.25`. |
| **CRWV** (1. AI Bulut) | `9A 2026` (`2026-09-30`, `11/12`) | `$8,314` | `$14` | **`-$2,075`** | `$5,638` | `$23,558` | **`-$17,920`** | `$478` | `$4,184` *(`$4,122+$62`)* | `~$24,859` *(Q1)+*`$18,697` kira+`$4.35B` yeni DDTL | `546` \| `EPS -$3.98` *(Q1-Q3)* | **Negatif Net Kâr & FCF (`SPEC_CONFLICT` kapsam notu); Faiz gideri `$1,754M` vs EBIT `$14M` (`EBIT/Faiz = 0.008x` — `HIGH_REFINANCING_RISK` uyarısı!)** |
| **INTC** (1/5. Yarı İletken) | `9A 2026` (`2026-09-26`, `10/30`) | `$46,218` | `$1,182` | **`-$11,441`** | `$13,184` | `$10,216` | `$2,968` | `$1,894` | `$21,846` | XBRL özet `MISSING` | `N/A` | **9A GAAP Net Zarar (`-$11.44B`)**, OCF pozitif; `OCF/NI` negatif payda nedeniyle anlamsız. |
| **MCHP** (1/5. Yarı İletken) | `6A FY27` (`2026-09-30`, `11/05`) | `$3,106.2` | `$801.3` | `$631.2` | `$930.7` | `$37.0` | `$893.7` | `$147.0` | `$457.0` | XBRL özet `MISSING` | `N/A` | Yüksek nakit dönüşüm (`OCF/NI = 1.47`, `FCF/NI = 1.42`). |
| **CENX** (5. Emtia) | `9A 2026` (`2026-09-30`, `11/05`) | `$2,362.5` | `$877.8` | `$889.4` | `$630.9` | `$172.2` | `$458.7` | `$10.8` | `$713.0` | XBRL özet `MISSING` | `N/A` | Emtia döngüsel adaptör (`Mid-Cycle EBITDA/FCF` gerekir — tek-yıl zirve çarpanı `NOT_APPLICABLE_FOR_SECTOR`). |
| **VRNS** (1. Yazılım) | `9A 2026` (`2026-09-30`, `11/04`) | XBRL `MISSING` | **`-$132.8`** | **`-$125.3`** | `$108.3` | `$10.9` | `$97.4` | `$109.5` | `$271.0` | XBRL özet `MISSING` | `N/A` | **GAAP zarar ama pozitif FCF** (SBC `$109.5M`); `Revenue` XBRL etiketi 2026'da `MISSING`. |
| **SYNA** (1/5. Yarı İletken) | `Q1 FY27` (`2026-09-26`, `11/05`) | `$294.0` | **`-$12.7`** | **`-$17.7`** | **`-$15.5`** | `$3.1` | **`-$18.6`** | `$37.0` | `$367.7` | XBRL özet `MISSING` | `N/A` | **Negatif Net Kâr & Negatif FCF (`Cash Runway` gerekir)**; yüksek `SBC` (`$37M` tek çeyrek). |
| **ABCL** (1. Biyoteknoloji) | `9A 2026` (`2026-09-30`, `11/09`) | `$23.0` | **`-$173.6`** | **`-$139.4`** | `$19.3` | `$7.6` | `$11.7` | `$36.0` | `$163.8` | XBRL özet `MISSING` | `N/A` | Erken aşama biyoteknoloji; yüksek `GAAP` faaliyet zararı; küçük pozitif 9A `OCF`. |

### 6.3. Zorunlu `5` GICS Sektör Adaptörü Metrik Durumu (`Bölüm 78.3` — Yanlış Metrik Yasağı!)

| Adaptör Grubu | Evrendeki Örnek Semboller | Toplanan Sektör-Özgü Ham Veriler | `NOT_APPLICABLE_FOR_SECTOR` İşaretlenen Metrikler | Eksik / `MISSING` Kalemler |
|---|---|---|---|---|
| **1. Standart Sanayi / Yazılım** | `GOOGL, DDOG, META, CRM, CRWV, TTMI, BGC, CG, GLXY, SONO, RUN, VRNS, SYNA, ABCL, PAYO` | `Revenue, EBIT, NetIncome, OCF, CapEx, SBC, Cash, Debt, Shares` (yukarıdaki tablo) | Yazılımda `DIO` (stoksuz) → `NOT_APPLICABLE_FOR_SECTOR` | `WACC`, tam `24ay` borç vade duvarı, `revolver` limiti, `ROIC_{t-4}` bazıları |
| **2. Bankalar (`GICS Banks`)** | **`COF`** (`CORE_PASS`: 9A 26 `NI $8,733M`, `Cash $49,331M`, `8-K` Ekim 26 kredi metrikleri), **`BCBP`** (`OUT_OF_SCOPE`: 9A 26 `NI -$142.3M`) | `Net Income`, Nakit, `8-K` aylık kredi zararı/gecikme raporu varlığı | **`FCFF`, `EV/EBITDA`, `Net Debt/EBITDA`, `Brüt Marj`, `DIO/DPO` → `NOT_APPLICABLE_FOR_SECTOR`** | **`ROTCE`, `CET1`, `NPL`, `LLR/Loans`, `NCO`, `NIM`, `TBVPS` (XBRL tablosunda ayrıştırılamadı → `MISSING` / tam `10-Q` dipnotu gerekir)** |
| **3. Sigorta (`GICS Insurance`)** | **`CRBG`** (`OUT_OF_SCOPE`: `NYSE`, S&P500 dışı; 9A 26 `Rev $14,042M`, `NI $1,389M`, `OCF $552M`, `Cash $457M`, `10-K/A`) | `Revenue`, `NI`, `OCF`, `Interest Exp $396M` | **`FCFF`, `EV/EBITDA`, `Net Debt/EBITDA`, `Brüt Marj`, `DSO/DIO/DPO` → `NOT_APPLICABLE_FOR_SECTOR`** | **`Combined Ratio`, `RBC`, `BVPS`, `Rezerv gelişimi`, yatırım portföyü kalitesi → `MISSING`** |
| **4. GYO / REIT (`GICS Real Estate`)** | **`BXMT`** (`OUT_OF_SCOPE`: `NYSE`, S&P500 dışı; 9A 26 `GAAP NI -$414.5M`, `OCF $216.5M`, `Cash $511.5M`) | `GAAP NI`, `OCF`, `Cash` | **`Ham EPS`, `F/K`, `FCFF` → `NOT_APPLICABLE_FOR_SECTOR`** | **`FFO`, `AFFO`, `AFFO/pay`, `Net Debt/EBITDAre`, `Fixed Charge Coverage`, `NAV` → `MISSING`** |
| **5. Emtia / Döngüsel / Altyapı** | **`MU, SKHY, INTC, MCHP, CENX, ETR, LNT, XEL, AEE`** (`CORE_PASS`); `CCJ, AA, OGE` (`OUT_OF_SCOPE`) | `ETR/LNT/XEL/AEE` XBRL `CapEx` & `EBIT`; `CENX` 9A `$877.8M EBIT` | **Zirve tek-yıl çarpanı (`Peak Single-Year Multiple`) → `NOT_APPLICABLE_FOR_SECTOR`** | **Orta-döngü `Mid-Cycle EBITDA/FCF` ve Utility `RAB` (Düzenlenmiş Varlık Tabanı) → `MISSING`** |

*(Not: `DSO`, `DIO`, `DPO` trendleri, `Sloan Accruals`, `24` aylık borç vade duvarı, değişken faiz payı, döviz uyumsuzluğu ve `revolver` tamponu kalemleri `companyfacts` özetinde doğrudan tam seri olarak yer almadığından tüm evrende `DOĞRULAMA_GEREKLİ / MISSING [Tam 10-Q/10-K Dipnotu Gerekir]` statüsündedir. `ETR`, `XEL`, `VRNS`, `RUN`, `BWA` için bazı XBRL etiketleri güncel 2026 dönemlerinde farklı taksonomi etiketine geçtiğinden [ör. `XEL` 2019 `Revenue` eski etiketi] `MISSING` olarak işaretlenmiştir; sıfır veya bayat değer kullanılmaz.)*

---

## 7. PIT (`available_at <= decision_time`) ve Veri Güncelliği Denetimi

1. **`PIT_VIOLATION` Tespitleri ve Dışlanan Kayıtlar (`Bölüm 76.9`):**
   - **`META — SEC Form 144` (`Accession: 0001921094-26-001325`, URL: `https://www.sec.gov/Archives/edgar/data/1326801/000192109426001325/xsl144X01/primary_doc.xml`):**
     - `filingDate`: `2026-12-14` | **`acceptanceDateTime`: `2026-12-14T21:24:43.000Z`** > `decision_time = 2026-12-14T21:14:00Z` (**+10 dk 43 sn kesim sonrası**).
     - **Aksiyon:** Kaynağın kendi doğruluk durumu (`quality_status`) bozulmadan **`PIT_VIOLATION`** etiketiyle **bu analizden dışlanmıştır**.
   - **`CRWV — SEC Form 8-K` (`Accession: 0001769628-26-000496`):** `acceptanceDateTime = 2026-12-14T21:04:34.000Z` ≤ `21:14:00Z` olduğu için **PIT UYGUNDUR** ve dahil edilmiştir.
   - **`SYNA — SEC Form 4` (`2026-12-14T21:11:36.000Z`):** `<= 21:14:00Z` → **PIT UYGUNDUR**.
2. **Hiyerarşi (`GLOBAL > MACRO > FIELD`) ve Zorunlu Alanlar Denetimi (`Bölüm 76.9`):**
   - `quality_status` tüm kaynaklarda atanmıştır; `is_macro=True` makro seri bu raporda toplanmadığından `macro_quality_status` eksikliği şirket verilerinde hata sayılmamıştır; makro analiz A5/ekonomik modülde zorunludur.
   - `field_quality` sözlüğünde eksik olan alanlar (`debt_maturity_24m`, `revolver`, banka `CET1/ROTCE`, `CRWV` nakit farkı vb.) **`MISSING` / `CONFLICT`** olarak işaretlenmiş; hiçbir eksik sayısal değer `0` veya eksik Boolean `False`/`VALID` kabul edilmemiştir.
   - `Nasdaq historical` `2026-12-14` satırının henüz oluşmaması **`DELAYED`** olarak kaydedilmiştir.
3. **`quality_status` vs `QualityEnum` Şema Ayrımı (`SPEC_CONFLICT / DOĞRULAMA_GEREKLİ`):**
   - `ARFEZ_AI_v7.0.md` `Bölüm 76.9`, global `quality_status` ve `macro_quality_status` için **`7` etiket** (`VALID, DELAYED, STALE, MISSING, CONFLICT, INVALID, UNKNOWN`) tanımlar.
   - `EK-O.1.4` ortak veri zarfındaki `QualityEnum` (ve dolayısıyla `field_quality`) **`UNKNOWN` bulunmayan `6` etiket** içerir. Bu iki şema sessizce birleştirilmemiştir; `UNKNOWN` yalnızca `Bölüm 76.9` global/makro düzeyinde korunur, `EK-O.1.4` `field_quality` alanına atanmaz.
4. **Negatif `EPS / FCF` Kapsam Çelişkisi (`Bölüm 76.9` vs `78.3` — `SPEC_CONFLICT / DOĞRULAMA_GEREKLİ`):**
   - `CRWV`, `INTC`, `GOOGL (9A FCF)`, `SYNA`, `ABCL`, `CG`, `ACHR`, `TE`, `DPC`, `BCBP`, `BXMT`, `VRNS` kalemlerinde negatif değerler (`<= 0`) mevcuttur. `Bölüm 76.9` `<= 0` ifadesini genel `INVALID` kapsamına alırken `Bölüm 78.3` negatif `EPS/FCF` için özel analiz yolları (`F/K N/A`, `Cash Runway`, `EV/Sales` / `P/AFFO`) tanımlamaktadır. Bu kalemler otomatik `VALID` veya otomatik `INVALID` ilan edilerek çelişki gizlenmemiştir; veri bozukluğu (`NaN/Inf`) taşımadıkları teyit edilip **`SPEC_CONFLICT / DOĞRULAMA_GEREKLİ`** olarak raporlanmıştır.
5. **Güvenlik / Prompt-Injection Denetimi (`Bölüm 76.12`):**
   - İncelenen tüm SEC metinleri, Nasdaq JSON yanıtları ve haber sayfaları `UNTRUSTED_DATA` olarak işlenmiştir. **Hiçbir `SECURITY_PROMPT_INJECTION_ATTEMPT` tespit edilmemiştir.** API anahtarı veya gizli kimlik bilgisi rapora yazılmamıştır.

---

## 8. Önemli Gelişmelerin Finansal Etki Zinciri

### 1. `CRWV` — `$4.347B` `DDTL 4.5` Kredi Tesisi (`8-K`, `2026-12-14`)
- **Olay → Operasyon:** **[DOĞRULANMIŞ VERİ]** Bağlı ortaklık `CoreWeave Financing DDTL IV-V, LLC`, `2026-12-11` tarihli sözleşmeyle `2027-09-30`'a kadar çekilebilir, `2032-12-11` vadeli `$4.347B` gecikmeli vadeli kredi (`DDTL 4.5`) sağlamıştır (amaç: müşteri sözleşmesini icra etmek için GPU sunucu ve altyapı CapEx'i).
- **Gelir → Kârlılık → Nakit Akışı → Rehberlik:** **[NİTEL ETKİ ANALİZİ]** Kapasite teslimatını destekleyerek gelecekteki sözleşme gelirinin realize edilmesine olanak sağlar; ancak `9A 2026`'da zaten `-$17,920M` `FCF` ve `$1,754M` faiz gideri (`EBIT $14M`) bulunan şirkette ilave `$4.347B` borç yükü faiz giderini ve borç servis baskısını artırır. Ek faiz maliyeti/gelir katkısı sözleşmede `SOFR + marj` detayının tam metni incelenmeden hesaplanamaz → **`FİNANSAL ETKİ SAYISALLAŞTIRILAMADI (VERİ YETERSİZ)`**.

### 2. `SKHY` — `~₩100T` FY26 Paydaş İade Planı & `Q3` Sonuçlar (`6-K`, `11/16` & `11/25`)
- **Olay → Operasyon:** **[DOĞRULANMIŞ VERİ]** `9A 2026` geliri `₩236.51T` (`+%267.7 YoY`), faaliyet kârı `₩181.49T` (`+%547.3 YoY`), `30.09.2026` net nakit `₩99T`. Yönetim FY26'da `~₩100T` paydaş iadesi (`>= ₩30T` nakit temettü + `>= ₩60T` hazine payı alımı/itfası) hedeflemektedir.
- **Gelir → Kârlılık → Nakit Akışı → Rehberlik:** **[NİTEL ETKİ ANALİZİ]** Yüksek nakit birikimi itfalarla hisse başına metrikleri destekler; ancak `₩42.71T` muhasebeleşmemiş CapEx taahhüdü (`6-K`) sermaye yoğunluğunu yüksek tutmaktadır. Q4 temettü net tutarı henüz ilan edilmediğinden → **`FİNANSAL ETKİ SAYISALLAŞTIRILAMADI (VERİ YETERSİZ)`**.

### 3. `GOOGL` — `C$6B` Tahvil İhracı & Yüksek AI CapEx (`10-Q` `10/29` + `8-K` `11/24`)
- **Olay → Operasyon:** **[DOĞRULANMIŞ VERİ]** `9A 2026` `CapEx $131,953M` seviyesine çıkarak `OCF $127,149M`'yi aşmış (`9A FCF = -$4,804M`); `11/24`'te `C$6B` uzun vadeli tahvil ihraç edilmiştir (`9A` sonu finansal borç `$126,118M` vs 2025 sonu `$49,085M`).
- **Gelir → Kârlılık → Nakit Akışı → Rehberlik:** **[NİTEL ETKİ ANALİZİ]** Veri merkezi yatırımları bulut/AI kapasitesini büyütürken, amortisman baskısı ve net borçlanma artışıyla serbest nakit akışı kısa vadede negatife dönmüştür; 2027 CapEx rehberliği verilene kadar gelecek dönem FCF etkisi → **`FİNANSAL ETKİ SAYISALLAŞTIRILAMADI (VERİ YETERSİZ)`**.

### 4. `DDOG` — Russell Top 200 Geçişi & 14 Ara `%+6.44` Hareketi
- **Olay → Operasyon → Nakit Akışı:** **[NİTEL ETKİ ANALİZİ]** Endeks geçişi şirketin operasyonel gelirini, marjını veya `9A $908.3M FCF` üretimini doğrudan değiştirmez; yalnızca ikincil piyasada kurumsal/pasif fon akışını etkiler. Kalıcı temel etki sıfırdır → **`FİNANSAL ETKİ SAYISALLAŞTIRILAMADI (VERİ YETERSİZ)`**.

### 5. `ACHR` — Wisk/SkyGrid Satın Alımı (`12/01`) & Pay Satış İzahnamesi (`12/11`)
- **Olay → Operasyon → Nakit Akışı:** **[DOĞRULANMIŞ VERİ]** Satın alımlar sonrası `12/04`'te çıkış/yeniden yapılandırma maliyetleri (`Item 2.05`) ve `12/11`'de yeniden satış payları (`Item 3.02/8.01`) bildirilmiştir; `9A` `FCF -$571.5M`, nakit `$785.1M`.
- **Gelir → Kârlılık → Nakit Akışı:** **[NİTEL ETKİ ANALİZİ]** Ön-ticari aşamada entegrasyon maliyeti nakit pistini kısaltıp hisse seyrelme riskini artırır.

---

## 9. Olumlu Katalizörler

1. **`SKHY` (Açık Portföy):** `9A 2026` faaliyet kârı `%+547.3 YoY` (`₩181.49T`), `₩99T` net nakit pozisyonu ve `~₩100T` FY26 temettü + itfa programı (`6-K 11/16 & 11/25`).
2. **`MU` (İzleme — `CORE_PASS`):** `FY26` geliri `$133.19B` (bir önceki yıla göre `3.56x`), `FCF $58.96B`, `$35B+` net nakit (`10-K 10/09`); `12/17 AMC` bilançoda `Q1 FY27` konsensüs `$38.01` (`Nasdaq EPS`).
3. **`DDOG` (Açık Portföy):** `%79.4` brüt marj, `9A` `$908.3M FCF` (`%27.3` FCF marjı) ve `12/12` Russell Top 200 endeks geçişi.
4. **`SUNB` (`OUT_OF_SCOPE`):** `12/08` Q2 FY27 bilançoda `$1.37` ile `$1.16` konsensüsü aşan EPS performansı (`Nasdaq earnings`, `10-Q`).
5. **`AA` (`OUT_OF_SCOPE`):** `12/10` tahvil geri alım ihalesi ile bilanço yönetimi (`8-K`).

---

## 10. Olumsuz Katalizörler ve Temel Riskler (`Bölüm 79A.3` Erken Uyarıları Dahil)

1. **`CRWV` (`CORE_PASS` — Kritik Kaldıraç/Nakit Yakımı):** `9A 2026` net zarar `-$2,075M`, `FCF -$17,920M`, `EBIT $14M` karşısında `$1,754M` faiz gideri; `12/14` `$4.347B` ilave kredi + `12/07` `S-3ASR` rafı → `Bölüm 79A.3` & `HIGH_REFINANCING_RISK` erken uyarısı.
2. **`GOOGL` & `META` (Açık Portföy — AI CapEx FCF Sıkışması):** `GOOGL` `9A` `CapEx $131.95B` (`FCF -$4.80B`, borç `$49.1B → $126.1B`); `META` `9A` `CapEx $83.06B` (borç `$83.67B` ile nakdi aşmış durumda, `12/14` `%-4.10` düşüş).
3. **`INTC` (`CORE_PASS`):** `9A 2026` GAAP net zarar `-$11,441M` ve `12/14`'te `%-5.11` günlük düşüş (`Bölüm 79A.3` kârlılık bozulması takibi gerektirir).
4. **`SYNA`, `VRNS`, `ABCL`, `CG` (`CORE_PASS`):** `SYNA` (`-$18.6M` Q1 FCF, `$37M` tek çeyrek SBC), `VRNS` (`-$125.3M` 9A GAAP zarar, `$109.5M` SBC), `ABCL` (`-$139.4M` 9A GAAP zarar), `CG` (`-$881.8M` 9A `OCF`).
5. **`ACCV` (`OUT_OF_SCOPE`):** `11/16` `8-K/A` ile Q3 2026 bilanço bülteninde iki hata düzeltmesi + düşük likidite (`ADV $14.1M`).
6. **`ACHR` & `TE` (`OUT_OF_SCOPE`, `$5` altı):** `ACHR` `12/14` `%-6.60`, `9A` `FCF -$571.5M`, pay seyrelmesi (`8-K 12/11`); `TE` (`$1.02`) `9A` `OCF -$175.8M`, `ATM` hisse satışı (`11/16`) + `10-K/A`.
7. **`BGC`, `CRBG`, `TE` (`10-K/A`):** `2026-04` tarihli `10-K/A` belgelerinin kapsamı (mali düzeltme vs Part III) tam doğrulanmadı (`DOĞRULAMA_GEREKLİ`).

---

## 11. Dört Zaman Ufkunda Şirket / Fundamental Etki Görünümü *(Fiyat/Getiri Dağılımı Tahmini İçermez)*

> **Kanonik Ufuk Ayrımı (`PROMPT_GOOGLEAI_1.md §5`):** `1D`, `5D` ve `20D` ufukları `ARFEZ_AI_v7.0.md` Forecast Engine (`Bölüm 78.5`, `EK-F`) istatistiksel ufuklarıyla hizalı **şirket/fundamental görünüm** sunar. **`3M`**, Forecast Engine'in istatistiksel getiri tahmin ufuklarından biri **değildir** (`v7.0 Bölüm 77 Adım 13` uzun vadeli yön referanslarıyla uyumlu olarak yalnızca şirket/fundamental gelişmeler için **kullanıcı operasyonel raporlama ufku** olarak sunulur). **Hiçbir ufukta fiyat hedefi, destek/direnç veya `P10/P50/P90` üretilmemiştir.**

- **`1D` (Günlük — `2026-12-15` Seansı, Forecast Engine Ufkuyla Hizalı):**
  - *Beklenen Gelişmeler / Veriler:* Planlanmış büyük bilanço yoktur; `CRWV`'nin `21:04Z` tarihli `$4.347B` `DDTL` `8-K` haberi ve `DDOG` (`+6.44%`), `INTC` (`-5.11%`), `META` (`-4.10%`), `ACHR` (`-6.60%`) hareketlerinin seans içi sindirimi beklenir.
  - *Gelir / Kârlılık / Nakit Etkisi:* Kısa vadeli temel nakit etkisi yalnızca `CRWV` borçlanma maliyeti beklentisidir (`VERİ YETERSİZ` — SOFR spread detayı tam okunmadı).
  - *Katalizörler & Kanıt Düzeyi:* Olumlu: `CRWV` CapEx finansman teyidi (`ORTA`). Olumsuz: `INTC/META` satış baskısı ve `GLXY/YARW/TE` fiyat mutabakat belirsizliği (`ORTA`).
  - *Dayanak & Geçerlilik:* `2026-12-14` SEC & borsa verileri; geçerlilik: `1` iş günü; belirsizlik: `Nasdaq 12/14` resmi EOD tablosunun henüz kesinleşmemesi.

- **`5D` (Haftalık — `2026-12-15`..`2026-12-21`, Forecast Engine Ufkuyla Hizalı):**
  - *Beklenen Gelişmeler / Veriler:* **`MU` Q1 FY27 bilançosu (`2026-12-17 AMC`, konsensüs `$38.01`)** — bellek/HBM sektöründe (`MU` & açık pozisyon **`SKHY`**) doğrudan temel ve rehberlik etkisi yaratacak ana olaydır.
  - *Gelir / Kârlılık / Nakit Etkisi:* `MU` sonuçları ve HBM CapEx/fiyatlama rehberliği `SKHY` ve yarı iletken sepeti (`INTC, MCHP, SYNA`) üzerinde yüksek bilgi değeri taşır (`NİTEL ETKİ ANALİZİ`).
  - *Katalizörler & Kanıt Düzeyi:* `MU` bilanço sürprizi ve FY27 CapEx rehberliği (**Kanıt: `YÜKSEK` [Nasdaq resmi bilanço takvimi]**; yön etkisi: **`BELİRSİZ — YETERLİ KANIT YOK`**).
  - *Dayanak & Geçerlilik:* `Nasdaq calendar/earnings`; geçerlilik: `5` iş günü (`MU` açıklamasının ilk 30 dk sonrası kapanır); belirsizlik: diğer şirketlerde `12/21` sonrası resmi takvim eksikliği.

- **`20D` (Aylık — `2026-12-15`..`2027-01-13`, Forecast Engine Ufkuyla Hizalı):**
  - *Beklenen Gelişmeler / Veriler:* Yıl sonu kurumsal likidite, `SKHY` Q4 `~₩100T` iade planı kapsamındaki yıl sonu hisse geri alım/temettü uygulamaları (`6-K`), `COF` Kasım/Aralık aylık kredi temerrüt `8-K` metrikleri, `MU` sonrası yarı iletken revizyonları.
  - *Gelir / Kârlılık / Nakit Etkisi:* Yıl sonu CapEx kapanışları (`GOOGL, META, CRWV`) ve işletme sermayesi döngüsü.
  - *Katalizörler & Kanıt Düzeyi:* `SKHY` paydaş iadesi (`YÜKSEK` — `6-K` teyitli), `COF` aylık tüketici kredi kalitesi (`ORTA`), `ACHR/TE` olası `ATM`/sermaye ihraçları (`ORTA`).
  - *Dayanak & Geçerlilik:* `6-K`, `8-K` ve aylık regülasyon takvimi; geçerlilik: `20` iş günü; belirsizlik: yıl sonu tatil hacim düşüşü ve Q4 bilanço tarihlerinin henüz kesinleşmemiş olması.

- **`3M` (Üç Aylık — `2026-12-15`..`2027-03-14`, Forecast Engine Dışı Kullanıcı Operasyonel Raporlama Ufku):**
  - *Beklenen Gelişmeler / Veriler:* Tüm `12/31` mali yıl sonlu şirketlerin (`GOOGL, DDOG, META, SKHY [ilk 20-F veya yıllık 6-K], CRWV, COF, ETR, LNT, XEL, AEE, INTC, CENX, RUN, TPG, VRNS, PAYO` vb.) **Q4 / FY26 yıllık `10-K` / `20-F` bilanço sezonu** (`Ocak sonu – Mart başı 2027`) ve 2027 tam yıl `CapEx` / gelir rehberlikleri. `CRM` FY27 yıl sonu (`01/31`) sonuçları (`Mart 2027`).
  - *Gelir / Kârlılık / Nakit Etkisi:* `GOOGL` ve `META`'da 2027 AI CapEx bütçelerinin `FCF` marjını ne ölçüde baskılayacağı netleşecektir; `CRWV`'de `$4.347B` DDTL çekimleriyle faiz gideri/gelir rampası dengesi izlenecektir; `SKHY`'de Q4 sonuçları ve `20-F` tam ABD dipnotları görülecektir.
  - *Katalizörler & Kanıt Düzeyi:* Olumlu: `SKHY` paydaş iadesi (`YÜKSEK`), `DDOG`/`CRM` yazılım nakit üretimi (`ORTA`). Olumsuz: `CRWV`/`ACHR`/`TE` finansman-seyrelme ve yüksek AI CapEx (`YÜKSEK`).
  - *Dayanak & Geçerlilik:* Tarihsel mali yıl sonları (`FY=1231`, `CRM FY=0131`) ve `9A 2026` `10-Q/6-K` trendleri; geçerlilik: FY26 bilanço sezonuna kadar; belirsizlik: **Q4 bilanço tarihleri ve 2027 yönetici rehberlikleri henüz açıklanmadığından `VERİ YETERSİZ`**.

---

## 12. Veri Eksikleri, Çelişkiler ve Güvenilirlik Sorunları

1. **`RECONCILIATION_REQUIRED` (Broker / `MANUAL_PORTFOLIO` Eksikliği):** `GOOGL, DDOG, META, SKHY` açık pozisyonlarının kesin lot adetleri, maliyet tabanları, A0 öncesinde görülen muğlak `₺2.360,85 / -%87,48` satırı ve **`Core` / `Non-Core` (`Bölüm 76.8`)** sınıflandırması güncel aracı kurum ekstresiyle doğrulanmamıştır (`NOT_PROVIDED`).
2. **`CONFLICT` — Fiyat Mutabakatı (`> %0,20`, `Bölüm 76.9`):** `2026-12-14` seans kapanışında `GLXY` (`+%0,225`), `YARW` (`+%1,043`) ve `TE` (`+%0,493`) Yahoo vs Nasdaq arasında toleransı aşmıştır; ayrıca `Nasdaq historical` `12/14` satırı henüz oluşmamıştır (`DELAYED`).
3. **`CONFLICT` — Bilanço Nakit Mutabakatı (`> %0,50`, `Bölüm 76.9`):** `CRWV` `FY25` nakit kaleminde XBRL `$3,127M` vs Nasdaq `$3,946M` (`+%26,19` fark); ikincil veri reddedilip XBRL esası alınmıştır.
4. **`SPEC_CONFLICT / DOĞRULAMA_GEREKLİ` Şartname Çelişkileri:**
   - `quality_status` (7 etiket, `Bölüm 76.9`) vs `QualityEnum` (6 etiket, `EK-O.1.4`, `UNKNOWN` hariç).
   - Negatif `EPS/FCF` (`Bölüm 76.9 <= 0 INVALID` vs `Bölüm 78.3` özel analiz kuralları).
   - `Cash Runway` birim belirsizliği (`Cash / Annual_FCF_Burn` yıl sonucu verir; `× 12` ay dönüşümü `Bölüm 78.3`'te tanımlanmamıştır).
5. **`MISSING` Alanlar:** `24` aylık borç vade duvarı, `revolver` limiti, değişken faiz payı, `DSO/DIO/DPO` trendleri, `ROIC_{t-4}`, banka `CET1/ROTCE/NPL` (`COF, BCBP`), sigorta `Combined Ratio/RBC` (`CRBG`), GYO `FFO/AFFO/NAV` (`BXMT`), utility `RAB`, `30` günlük `up_revs/down_revs/total_revs` sayıları ve `SKHY` Q3 bilanço `USD` çevrimi.
6. **`DOĞRULAMA_GEREKLİ` (`10-K/A`):** `BGC`, `CRBG` ve `TE`'nin Nisan 2026 `10-K/A` dosyalarının mali `restatement` mı yoksa Part III yönetişim eki mi olduğu henüz teyit edilmemiştir.

---

## 13. A2 — Google AI_2 (Nicel Analiz) İçin Veri ve Kanıt Aktarım Paketi

> **Önemli Aktarım Notu:** A2 aşağıdaki ham `GAAP` XBRL girdilerini `W-2026-11-B`, `78.3`, `78.4` (`EV→Equity`, sektör adaptörü), `78.8` ve `79A.3` hesaplamalarında kullanacaktır. **`SBC` kalemi `Bölüm 78.4` gereği geri eklenmemelidir.** A1 ile aynı `Google/Gemini` ailesi paylaşımı `ODR-12` uyarınca bağımsız sağlayıcı doğrulaması oluşturmaz.

| Sembol | `Bölüm 76.7` Statüsü | `78.3` Adaptörü | Ham `GAAP` Girdiler (`$M`; `SKHY`: `₩B`) | **`SBC` (`$M`)** | `78.8` `S_news` Kategorisi & `age_days` (`20bd`) | `S_analyst` (`30g` Rev.) | A2 Tetikleyici Bayraklar (`76.9` / `78.3` / `79A.3`) |
|---|---|---|---|---|---|---|---|
| **GOOGL** | `CORE_PASS` | 1. Standart | `9A26`: Rev `357,269`, EBIT `121,042`, NI `201,239`, OCF `127,149`, CapEx `131,953`, Cash+ST `265,098`, Debt `126,118`+Lease `20,508`, Sh `12,324M` | `23,338` | `NEUTRAL_OR_NO_MATERIAL_EVENT` (`age_days=19.98`) | `MISSING` | `9A FCF < 0` (`-$4.80B` — `SPEC_CONFLICT` kapsam notu) |
| **DDOG** | `CORE_PASS` | 1. Yazılım | `9A26`: Rev `3,325.0`, GP `2,638.5`, EBIT `87.5`, NI `215.4`, OCF `940.4`, CapEx `32.1`, Cash `881.2`, Lease `320.6`, Sh `371.4M` | `654.3` | `MODERATE_POSITIVE` (`age_days=~2.0`) | `MISSING` | `ST Inv` Q3 XBRL `MISSING`; yüksek `SBC/Rev %19.7` |
| **META** | `CORE_PASS` | 1. Standart | `9A26`: Rev `181,712`, EBIT `54,635`, NI `52,481`, OCF `96,873`, CapEx `83,055`, Cash+ST `82,449`, Debt `83,669`+Lease `31,173`, Sh `2,568M` | `21,053` | `NEUTRAL_OR_NO_MATERIAL_EVENT` (`age_days=6.00`) | `MISSING` | `12/14` Form 144 **`PIT_VIOLATION`** (dışlandı) |
| **SKHY** | `OUT_OF_SCOPE` (`HIST=110`) | 1/5. Yarı İl. | `9A26 K-IFRS (₩B)`: Rev `236,511`, EBIT `181,487`, NI `174,044`, OCF `145,634`, Cash+ST `114,460`, Debt `15,800`; **`1:10 ADS`** | `MISSING` | `STRONG_POSITIVE_CATALYST` (`age_days=19.35`) | `MISSING` | `UNIVERSE_OUT_OF_SCOPE`; `USD` çevrimi & `CapEx` `MISSING` |
| **MU** | `CORE_PASS` | 1/5. Yarı İl. | `FY26`: Rev `133,188`, GP `107,504`, EBIT `99,340`, NI `84,969`, OCF `89,675`, CapEx `30,712`, Cash `38,364`, Debt `3,283`, Sh `1,143M` | `1,333` | `NEUTRAL_OR_NO_MATERIAL_EVENT` | `MISSING` | **`EARNINGS_BLACKOUT_DAYS=5` (`12/17 AMC`)** |
| **CRM** | `CORE_PASS` | 1. Yazılım | `9A FY27`: Rev `34,108`, GP `26,308`, EBIT `7,335`, NI `7,667`, OCF `9,604`, CapEx `484`, Cash `6,624`, Debt `39,295`+Lease `2,408`, Sh `838M` | `2,753` | `NEUTRAL_OR_NO_MATERIAL_EVENT` (`age_days=12.01`) | `MISSING` | Tam XBRL/Nasdaq FY uyumu (`VALID`) |
| **CRWV** | `CORE_PASS` | 1. AI Bulut | `9A26`: Rev `8,314`, EBIT `14`, NI `-2,075`, OCF `5,638`, CapEx `23,558`, IntExp `1,754`, Cash+ST `4,184`, Sh `546M` | `478` | `MODERATE_POSITIVE` (`age_days=0.01`) | `MISSING` | **Nakit `CONFLICT`**; `NI/FCF<0` `SPEC_CONFLICT`; **`HIGH_REFINANCING_RISK`** |
| **COF** | `CORE_PASS` | **2. Banka** | `9A26`: NI `8,733`, Cash `49,331` (`CET1/ROTCE/NIM/NPL MISSING`) | `521` | `NEUTRAL_OR_NO_MATERIAL_EVENT` (`age_days=6.99`) | `MISSING` | `FCFF/EV-EBITDA/Brüt Marj = NOT_APPLICABLE_FOR_SECTOR` |
| **GLXY** | `CORE_PASS` | 1. Standart | `9A26`: EBIT `-18.5`, NI `21.1`, OCF `712.5`, CapEx `1,223.2`, Cash `1,324.8` | `50.8` | `NO_EVENT` | `MISSING` | **`12/14` Fiyat `+%0.225` `CONFLICT` → `WAIT("DATA_QUALITY")`** |
| **INTC / MCHP / CENX / VRNS / SYNA / ABCL** | `CORE_PASS` | 1 / 5 | Bölüm 6.2 XBRL verileri (kapsamlı tablo); `VRNS Rev` & `XEL/ETR Rev` güncel XBRL etiket eksiği | Ayrıştırıldı | `NO_MATERIAL_EVENT` (rutin `F4`) | `MISSING` | `INTC/SYNA/ABCL/VRNS` negatif `NI/FCF` `SPEC_CONFLICT`; `XEL/ETR` eksik XBRL alanları `MISSING` |

---

## 14. A0 Koordinatörüne (ve A2/A3/A4/A5'e) İletilecek Kritik Uyarılar (`Bölüm 76.8` Dahil)

*(A1 uygulayıcı değil raporlayıcıdır; pozisyon küçültme/kapatma/emir üretme kararlarını almaz, yalnızca tarih/gap ve kanonik kuralı bildirir.)*

1. **`Bölüm 76.8` Bilanço Takvimi ve Gap Protokolü Bildirimleri:**
   - **`MU` (İzleme — `CORE_PASS`):** Bilanço tarihi **`2026-12-17` Seans Sonrası (`AMC`)**. Karar tarihi `2026-12-14` ile bilanço arasında **`3` iş günü** bulunduğundan **`EARNINGS_BLACKOUT_DAYS = 5` (yeni alım yasağı)** aktiftir. Açıklama sonrası ilk piyasa açılışında (`2026-12-18 09:30–10:00 ET`) **`EARNINGS_POST_COOLDOWN_MIN = 30` yasağı** geçerlidir *(seans dışı `30` dakika olarak yorumlanmaz)*.
   - **`SUNB` (`UNIVERSE_OUT_OF_SCOPE`):** `2026-12-08` tarihinde bilanço açıklamıştır (`EPS $1.37 vs $1.16`); `12/08` açılış gap'i `+%4.91` (`< %5`), ancak `12/10`'da `%-8.08` kapanış düşüşü yaşanmıştır.
   - **Son 5 İş Günündeki Büyük Gap ve Fiyat Hareketleri (`2026-12-07..14` — A3/A4 Dikkatine):**
     - `Bölüm 76.8` Gap Kuralları Referansı: `>%5` gap (`EARNINGS_GAP_ALARM_PCT=0.05` → pozisyonun `%50` küçültülmesi / yeniden hesaplanması), `>%10` gap (`EARNINGS_GAP_REDUCE_PCT=0.10` → pozisyon kapatılması). **Core İstisnası:** `Core` (uzun vadeli) pozisyonlar `Bölüm 76.8` gap protokolünde istisnadır *(Core/Non-Core teyidi bekleniyor)*.
     - Tespit edilen `>= %5` tekil gap/hareketler (bilanço dışı veya genel piyasa kaynaklı): **`MU`** (`12/07` `%-6.18` gap; `12/09` `+%11.11` 1D), **`YARW`** (`12/09` `+%7.98` gap), **`TTMI`** (`12/07` `%-5.24` gap), **`CLS`** (`12/07` `%-5.90` gap), **`ACCV`** (`12/07` `%-10.19` 1D), **`DDOG`** (`12/14` `+%6.44` 1D, gap `0.00%`), **`INTC`** (`12/14` `%-5.11` 1D), **`ACHR`** (`12/14` `%-6.60` 1D).
2. **Açık Portföy Mutabakat ve Core/Non-Core Eksikliği (`RECONCILIATION_REQUIRED`):** `GOOGL, DDOG, META, SKHY` için kesin lot/maliyet tabanı ve `Core/Non-Core` bayrakları henüz teyit edilmemiştir.
3. **`SKHY` (`OUT_OF_SCOPE` — Açık Pozisyon):** `110 < 252` bar nedeniyle yeni alım için `UNIVERSE_OUT_OF_SCOPE`tadır; **`1 ADS = 0,1` adi hisse (`1:10`)** ve **`KRW`** raporlama para birimi A2/A4 değerleme ve risk modellerinde kesin dikkate alınmalıdır.
4. **`UNIVERSE_OUT_OF_SCOPE` (`18` İzleme Adayı):** `EMXC` (ETF), `ACHR` (`$2.97 < $5`), `TE` (`$1.02 < $5`), `ACCV` (`ADV $14.1M`, `49` bar), `YARW` (`ADV $3.9M`), `BCBP` (`ADV $3.3M`), `SUNB/DPC` (`NYSE` & `<252` bar) ve diğer 10 `S&P 500` dışı `NYSE` hissesi Faz-1 çekirdek alım adaylığından çıkarılmalıdır (`WAIT("UNIVERSE_OUT_OF_SCOPE")`).
5. **`DATA_QUALITY` / `PIT_VIOLATION` / `SPEC_CONFLICT`:** `META Form 144` (`21:24:43Z`) `PIT_VIOLATION` olarak dışlanmıştır; `GLXY, YARW, TE` (`12/14` kapanış farkı `> %0.20`) ve `CRWV` nakit farkı (`%26.19`) için **`WAIT("DATA_QUALITY")`** uyarısı iletilir.

---

## 15. A1'in Kendi Görevinde Tamamlayamadığı Hususlar

1. **Aracı Kurum Ekstresi ve `Core/Non-Core` Teyidi:** Güncel hesap özeti sağlanmadığından açık portföy lot/maliyet mutabakatı tamamlanamamıştır (`NOT_PROVIDED`).
2. **Sektör Adaptörü Derin Dipnot Metrikleri (`COF, BCBP, CRBG, BXMT, ETR/LNT/XEL/AEE`):** SEC `companyfacts` XBRL özetinde `CET1`, `ROTCE`, `NPL`, `NIM`, `Combined Ratio`, `RBC`, `FFO/AFFO/NAV`, utility `RAB`, `24` aylık borç vade duvarı, `revolver` limiti ve `DSO/DIO/DPO` trendleri tam ayrıştırılamamıştır (`MISSING — Tam 10-Q/10-K dipnot okuması gerekir`).
3. **`SKHY` `USD` Çevrimi ve Tam Nakit Akışı:** `9A 2026` `6-K` yalnızca `KRW` cinsinden `OCF` ve muhasebeleşmemiş `CapEx` taahhüdünü vermektedir; `9A` gerçekleşmiş `CapEx` ve `30.09.2026` resmi `KRW/USD` kapanış kuru çevrimi doğrulanamamıştır (`NOT_AVAILABLE`).
4. **`BGC, CRBG, TE` `10-K/A` Nedenleri & `YARW` `1:50` Split SEC Teyidi:** Bu dosyaların tam açıklayıcı notları okunamadığından `restatement` riski `DOĞRULAMA_GEREKLİ` bırakılmıştır.
5. **Analist Revizyon Sayıları (`78.8` `up_revs/down_revs/total_revs`) & `12/14` Resmi `Nasdaq Historical` Satırı:** Sağlayıcı API çıktılarında bulunmadığından / henüz yayımlanmadığından `MISSING` / `DELAYED` işaretlenmiştir.
6. **Bağımsız Doğrulama Devri (`NOT_INDEPENDENTLY_VERIFIED`):** A1'in çıkardığı tüm nitel yorumlar, `S_news` kategorik önerileri ve ikincil veri (`Nasdaq/Yahoo`) ile teyit edilemeyen XBRL kalemleri (`NOT_INDEPENDENTLY_VERIFIED`) `A2 Google AI_2` tarafından ayrı ajan denetimine tabidir (`ODR-12` notu saklıdır).

---

## 16. Kaynakça ve Doğrulama Kayıtları

- **SEC EDGAR Şirket & Borsa Eşlemesi:** `https://www.sec.gov/files/company_tickers_exchange.json` (`available_at <= 2026-12-14T21:14:00Z`)
- **SEC EDGAR Bildirimleri (`submissions` & `companyfacts`):** `https://data.sec.gov/submissions/CIK{cik}.json` ve `https://data.sec.gov/api/xbrl/companyfacts/CIK{cik}.json`
- **Öne Çıkan Birincil Belgeler (URL & `available_at UTC`):**
  - `GOOGL` `10-Q` (`2026-10-29`): `CIK 0001652044` | `8-K` (`2026-11-24T21:49:44Z`)
  - `DDOG` `10-Q` (`2026-11-04`): `CIK 0001561550`
  - `META` `10-Q` (`2026-10-22`), `8-K` (`2026-12-08T21:38:52Z`) | **`PIT_VIOLATION` `Form 144`:** `https://www.sec.gov/Archives/edgar/data/1326801/000192109426001325/xsl144X01/primary_doc.xml` (`2026-12-14T21:24:43.000Z`)
  - `SKHY` `6-K` Q3 (`2026-11-16T11:27:05Z`): `https://www.sec.gov/Archives/edgar/data/2120882/000119312526461909/d166755d6k.htm`
  - `SKHY` `6-K` Value-up (`2026-11-25T12:56:07Z`): `https://www.sec.gov/Archives/edgar/data/2120882/000119312526476869/d135553d6k.htm`
  - `SKHY` `6-K` Opsiyon Pay Devri (`2026-12-10T12:41:18Z`): `https://www.sec.gov/Archives/edgar/data/2120882/000119312526492655/d102931d6k.htm`
  - `SKHY` `424B4` (`2026-07-09T23:48:05Z`): `https://www.sec.gov/Archives/edgar/data/2120882/000119312526299963/d32785d424b4.htm`
  - `CRWV` `8-K` (`2026-12-14T21:04:34Z`): `https://www.sec.gov/Archives/edgar/data/1769628/000176962826000496/crwv-20261211.htm`
  - `MU` `10-K` (`2026-10-09`): `CIK 0000723125`
  - `AA` `8-K` (`2026-12-10T13:46:24Z`): `https://www.sec.gov/Archives/edgar/data/1675149/000119312526492710/d138605d8k.htm`
  - `ACHR` `8-K` (`2026-12-11T21:30:42Z`): `https://www.sec.gov/Archives/edgar/data/1824502/000110465926136573/tm2631338d3_8k.htm`
  - `ACCV` `8-K/A` (`2026-11-16T13:04:21Z`): `https://www.sec.gov/Archives/edgar/data/2141406/000162828026074006/accv-20261112.htm`
  - `TE` `8-K` (`2026-11-16T11:58:04Z`): `https://www.sec.gov/Archives/edgar/data/1992243/000121390026120101/ea0312116-8k_t1energy.htm`
  - `BGC/CRBG/TE` `10-K/A`: `0001213900-26-048621` (`04/28`), `0001889539-26-000097` (`04/22`), `0001213900-26-049667` (`04/30`)
- **Piyasa, Takvim ve Endeks Kaynakları:**
  - `Nasdaq API` (`quote/*/info`, `historical`, `financials`, `eps`, `calendar/earnings?date=2026-12-08..2026-12-17`) (`<= 2026-12-14T21:31Z`)
  - `Yahoo Finance Chart API` (`v8/finance/chart/*?range=2y&interval=1d`) (`asof_date = 2026-12-14`)
  - `S&P 500` Bileşen Listesi: `https://en.wikipedia.org/wiki/List_of_S%26P_500_companies` (`503` sembol)
