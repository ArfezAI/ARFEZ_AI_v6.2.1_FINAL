# ARFEZ AI v7.0 — A0 BAĞIMSIZ NİHAİ PORTFÖY ANALİZİ VE YATIRIM KARAR DESTEK RAPORU

**Görev Kodu:** `A0_GOOGLEAI_FINAL_PORTFOLIO_SYNTHESIS`  
**Analiz Tarihi:** `2026-12-09` (ABD piyasa kapanışı sonrası / `2026-12-10 TRT`)  
**Kanonik Kaynak:** `ARFEZ_AI_v7.0.md` (GitHub `ArfezAI/ARFEZ_AI_v6.2.1_FINAL`, dal `main`, Commit SHA `5c2c43c51ee54b9cfe7360655e020f74da4beeba`, blob `ff7470039814e3138ee321e70dea2e951c582939`) `[CANONICAL]` `[OBSERVED]`  
**Yönetişim Statüsü:** `LIVE_EXECUTION_ALLOWED: false` · `AUTO_EXECUTE_DEFAULT: false` · `PHASE_1_CORE_ONLY: true` · `ENGINE_OUTPUT_NOT_PROVIDED` · `OWNER_APPROVAL_PENDING → LOCKED` `[CANONICAL]`

> **Sınır ve Metodoloji Beyanı:** Bu belge ARFEZ AI v7.0 deterministik yazılım motorunun (`ENGINE_OUTPUT_NOT_PROVIDED`) yerine geçmez ve gerçek aracı kurum emri üretmez `[CANONICAL]`. Mevcut repoda çalışır bir üretim Python kodu (`arfez/`) bulunmadığı ve `EK-G` yalnızca `SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED` statüsünde prototip modüller içerdiği için `[CANONICAL]`, aşağıdaki hükümler A0 bağımsız denetçisinin kanonik kuralları, 7 uzman ajan raporunu ve `2026-12-09` birincil piyasa verilerini çapraz doğrulamasıyla ürettiği **analitik karar desteğidir**.

---

## BÖLÜM 1 — YÖNETİCİ ÖZETİ

### 10 Temel Karar Sorusunun Kısa ve Kesin Yanıtları

| # | Soru | Nihai A0 Yanıtı | Kanıt Statüsü |
|---|---|---|---|
| **1** | **Mevcut portföyde hangi hisseler tutulmalı?** | **`META`** (`HOLD`, `~0.311–0.313` kesirli hisse, `~$205.30`, 200-SMA `$627` üzerinde ve 50-SMA `$659` civarında dengeli) ve **`GOOGL`** (`HOLD_WITH_CAUTION`, `~1.01` hisse, `$286.93`, bilanço/nakit güçlü ancak 50-SMA `$290.31` ve 200-SMA `$336.44` altında). **`ASELSAN`** ARFEZ ABD hisse evreni dışındadır (`UNIVERSE_OUT_OF_SCOPE / OWNER_DECISION_REQUIRED`, `~37–38` hisse, BIST `₺350.00` kapanış; kısa vadeli acil satış tetiği yok ancak ABD motoru kapsamı dışında manuel yönetilmelidir). | `[OBSERVED]` `[PRIMARY_SOURCE]` `[CALCULATED]` |
| **2** | **Hangi hisselerde pozisyon azaltımı değerlendirilmeli?** | **`SKHY`** (`TRIM_CANDIDATE`, `~1.60` hisse / `$204.12` — 50-SMA `$144.13` altında `~$127.75`, ADR/OTC likidite/tarihçe kısıtı, %100 AI bellek yoğunlaşması ve `17 Aralık MU` bilançosu öncesi gap riski nedeniyle **%50 azaltım değerlendirmesi**; kesirli/tek hisse yuvarlama sınırına dikkat edilmelidir). **`DDOG`** (`HOLD_WITH_CAUTION / TRIM_CANDIDATE` eşiğinde — `9 Aralık`'ta tek günde **`+8.41%`** sıçrayarak maliyete `$189.32` yaklaştı; `~57–63x Fwd P/E`, `Q3 $259M` SBC farkı ve zayıf Q4 AI müşteri rehberliği altında `200-SMA ~$189.92–$192.57` direncinde tutunamazsa **%25–50 azaltım** adayıdır). | `[PRIMARY_SOURCE]` `[CALCULATED]` `[INFERENCE]` |
| **3** | **Hangi hisselerde çıkış adayı oluşmuştur?** | Doğrudan acil tam `EXIT_CANDIDATE` **yoktur** (`KILL_SWITCH_STATE != LATCHED`, hiçbir pozisyon kanonik hard-stop veya tezi tamamen çökerten teyitli bir kırılımda değildir). Ancak **`SKHY`** ve **`DDOG`** sırasıyla `17 Aralık MU` bilançosu ve `200-SMA` reddinin teyidi hâlinde `TRIM → EXIT` hattına en yakın iki pozisyondur. | `[INFERENCE]` `[CANONICAL]` |
| **4** | **Takip listesindeki 41 hisseden hangileri gerçekten yeni alım adayıdır?** | `9 Aralık` kapanışı itibarıyla **0 hisse koşulsuz `BUY_CANDIDATE`** konumundadır (yarınki `10 Aralık 08:30 ET ABD TÜFE/CPI` verisi öncesi ikili makro olay riski nedeniyle). Evren filtresinden geçen ve **`CONDITIONAL_BUY_CANDIDATE`** düzeyine yükselen yalnızca **3 defansif/elektrik adayı** vardır: **`LNT`**, **`XEL`** ve **`AEE`**. (Google'ın #1 seçtiği **`ETR`** ise Louisiana `LPSC` mid-December düzenleyici kurul/dava riski nedeniyle `WATCHLIST / CONDITIONAL_BUY_CANDIDATE [DÜZENLEYİCİ RİSKLİ]` seviyesine çekilmiştir.) | `[PRIMARY_SOURCE]` `[CANONICAL]` `[INFERENCE]` |
| **5** | **Yeni alım için uygun piyasa ve hisse koşulları oluşmuş mudur?** | **Kısmen hayır — şu an `WAIT / POST-CPI` bekleme penceresindeyiz.** Fed `9 Aralık 2026`'da `12–0` oyla **+25 bp artışla %4.00–%4.25**'e yükseldi (`TRANSITION` rejimi, VIX `21.22–21.83`, US10Y `~%4.92`, S&P 500 `7,258.07`). `10 Aralık CPI` sürprizi görülmeden yeni uzun pozisyon açmak risk-getiri açısından elverişsizdir. | `[PRIMARY_SOURCE]` `[CANONICAL]` |
| **6** | **Nakit pozisyonu korunmalı mı, kısmen kullanılmalı mı?** | **Şimdilik büyük ölçüde korunmalıdır.** Portföyde **`$915.72` USD nakit** (`USD bacağının %48.8'i`, gerçek toplam portföyün `~%42.9'u`) bulunmaktadır. `TRANSITION` rejiminde toplam hisse sınırı `%65` olsa da `[CANONICAL]`, `COLD_START` risk bütçesi (`%0.5` portföy riski) ve `10 Aralık CPI` katalizörü nedeniyle nakdin **en az %40–45'i korunmalı**, yalnızca CPI sonrası sakinleşmede en fazla **`$100–$220`** dilimle 1 defansif elektrik adayına (`LNT` veya `XEL`) kademeli geçiş değerlendirilmelidir. | `[CALCULATED]` `[CANONICAL]` `[INFERENCE]` |
| **7** | **Mevcut portföyde yoğunlaşma, korelasyon veya yapısal risk var mı?** | **Evet — yüksek.** ABD hisse bacağının **%100'ü teknoloji / yarı iletken / AI temasına** (`GOOGL, DDOG, META, SKHY`) kilitlenmiştir; savunma (`utilities`, `healthcare`, `financials`) ağırlığı **`%0`**'dır. Ayrıca `GOOGL` + `META` + `DDOG` üçlüsü yüksek büyüme/faiz duyarlılığına, `SKHY` (+ takip listesindeki `MU`) ise tek bir AI HBM/bellek döngüsüne bağlıdır. | `[OBSERVED]` `[CALCULATED]` `[INFERENCE]` |
| **8** | **7 uzman ajan arasındaki en kritik çelişkiler nelerdir ve hangileri doğrudur?** | **(1) Birim fiyat vs pozisyon değeri hatası:** `QWENIS`, `ZAIIS` ve `CLOUDEIS`, Midas ekranındaki `Güncel Değer` (`$205.30 META`, `$263.19 DDOG`, `$204.12 SKHY`) tutarlarını **hisse birim fiyatı** sandı (Z.ai hatta var olmayan *"2022 Meta 3:1 split"* uydurdu). `GOOGLEIS` ve `ZHIPUIS` kesirli adetleri doğru çözdü (`[PRIMARY_SOURCE]` ile doğrulandı: `META ~$655.75`, `DDOG ~$188.81`, `SKHY ~$127.75`). **(2) Bakiye uyuşmazlığı:** `$1,875.27 × 51.07 = ₺95,770` + `ASELSAN ~₺13.2K` ≈ **`₺109,003`** iken özet `₺93,768.80` yazıyor (`~₺15.2K` eksik/eski anlık görüntü). **(3) Rejim hatası:** `QWENIS` makroyu araştırmadan `RISK_ON` varsaydı; gerçek rejim FOMC artırımı + `VIX 21.2–21.8` ile **`TRANSITION`**'dır. **(4) `SKHY` 50-SMA hatası:** `GOOGLEIS` SKHY fiyatını `$130–132` civarı verip tekniğini abarttı; gerçekte SKHY `$127.75` ile **50-SMA `$144.13` altındadır**. | `[PRIMARY_SOURCE]` `[CALCULATED]` `[OBSERVED]` |
| **9** | **ARFEZ v7.0 sisteminin mevcut kuralları altında hangi kararlar serbest, hangileri kilitli?** | **Serbest:** Salt-okunur araştırma, evren ön elemesi, insan/A0 manuel risk gözden geçirmesi ve `OWNER_DECISION_REQUIRED` onay hazırlığı. **Kilitli:** Otomatik broker emirleri (`LIVE_EXECUTION_ALLOWED: false`), otomatik rotasyon (`ENABLE_CAPITAL_ROTATION: false`), asimetrik TP/SL (`ENABLE_ASYMMETRIC_TPSL: false`), `S_volume_inst` / `S_valuation` alt motorları (`PHASE_1_CORE_ONLY: true`), piramitleme (`ENABLE_PYRAMIDING: false`) ve 75 paper-trade + backtest + Risk Komitesi onayı olmadan canlı geçiş (`PaperTradingGate`). | `[CANONICAL]` |
| **10** | **Kullanıcının sonraki somut adımı ne olmalıdır?** | **(1)** `10 Aralık 08:30 ET` ABD CPI açıklanana kadar **sıfır yeni alım (`WAIT`)**; **(2)** Midas uygulamasında `₺93,768.80` toplam bakiye farkını (`ASELSAN` hariç/kur gecikmesi) kontrol edip kesin lot adetlerini doğrulamak; **(3)** `DDOG` `$190–$193` (200-SMA) direncinden dönerse ve `SKHY` `17 Aralık MU` bilançosu öncesi zayıf kalırsa kademeli küçültmeyi değerlendirmek; **(4)** CPI sonrası VIX `<22` ve US10Y `<%5.0` dengelenirse `LNT` veya `XEL`'de ilk küçük defansif çeşitlendirme dilimini değerlendirmek. | `[INFERENCE]` `[OWNER_DECISION_REQUIRED]` |

---

## BÖLÜM 2 — KAYNAK VE AJAN RAPORLARI DENETİMİ

### 2.1 GitHub Deposu ve Kanonik Sürüm Doğrulaması
`ArfezAI/ARFEZ_AI_v6.2.1_FINAL` deposu (`main` dalı) `2026-12-09` itibarıyla doğrudan kontrol edilmiş ve **Commit SHA `5c2c43c51ee54b9cfe7360655e020f74da4beeba`** altında 8 zorunlu dosyanın varlığı birebir doğrulanmıştır `[OBSERVED]`:

| Dosya | Rol / Ajan | Git Blob SHA | Boyut / Satır | Kesim Tarihi & Kaynak Tutumu |
|---|---|---|---|---|
| `ARFEZ_AI_v7.0.md` | Kanonik Şartname | `ff7470039814e3138ee321e70dea2e951c582939` | `777,814 B` / `9,772` satır | `2026-12-07` (`v7.0`, REV-D + AK-01..10 konsolide). Yerel kopya ile baytı baytına özdeş `[CANONICAL]`. |
| `GOOGLEIS_10122026.md` | Google/Gemini (Master Sentez) | `cd95edd0c642da94a6619611b81cac6bcd111ab3` | `56,751 B` / `438` satır | `2026-12-09/10` canlı FOMC ve portföy birim uzlaştırması içerir. |
| `KIMIIS_10122026.md` | Kimi (Şirket, Sektör & Evren) | `d6442900bc45f935da15073ea639d37854555104` | `35,078 B` / `277` satır | 41 hissenin tamamını `Bölüm 76.7.1` ile taramıştır (`20` elenen, `21` geçen). |
| `ZHIPUIS_10122026.md` | Zhipu AI / GLM (A4 Kant & Değerleme) | `9316fb58cb6d1b5faf072ad2804f6f8be27cd718` | `79,756 B` / `838` satır | En kapsamlı temel/finansal veri & `SBC` analizi; kesirli adetleri doğru hesapladı. |
| `ZAIIS_10122026.md` | Z.ai (A6 Risk, Korelasyon & Sermaye) | `e22d4802f75e2ef9509f265671fa1c59cf8da11f` | `50,107 B` / `735` satır | Korelasyon mantığı güçlü ancak `META` birim fiyatında ağır halüsinasyon var. |
| `QWENIS_10122026.md` | Qwen (A5 Teknik Analiz) | `5e51db134f1e9762cd62cb2bd2b7413f9d249c4f` | `13,507 B` / `227` satır | Zayıf kapsam: makroyu/FOMC'yi okumamış, `RISK_ON` varsaymış, birim fiyatları karıştırmış. |
| `GROKIS_10122026.md` | Grok (A2 Haber, Makro & Rejim) | `df80b52621fd22ba31183643419d8db2918e0c1c` | `13,528 B` / `137` satır | `9 Aralık` FOMC +25 bp artırımını doğru yakalamış; ancak son kapanış toparlanmasını (`7,258`) ve tekil hisseleri eksik bırakmış. |
| `CLOUDEIS_10122026.md` | Claude (A7 Teknik Denetim & Red Team) | `9e37147098f83ee2342e21e8c0eb1c41accea494` | `14,445 B` / `117` satır | `v7.0` şartname/prototip (`P1/P2`) hatalarını çok isabetli yakalamış; ancak canlı GitHub erişimi olmaması ve `META` fiyat hatası nedeniyle portföy kararları hatalı. |

### 2.2 Ajan Bazlı Detaylı Denetim

1. **Google (`GOOGLEIS_10122026.md`) — A0 Değerlendirmesi: EN GÜÇLÜ BÜTÜNLEŞİK RAPOR (DÜZELTME GEREKTİREN 4 SAPMA İLE)** `[OBSERVED]`
   - **Güçlü yönleri:** Midas ekranındaki `"Güncel Değer" vs "Ortalama Maliyet"` tuzağını çözen ve kesirli adetleri (`~1.00 GOOGL, ~1.39 DDOG, ~0.31 META, ~1.55–1.60 SKHY`) matematiksel olarak doğrulayan en net rapordur. `₺93,768.80` bakiye çelişkisini ve `9 Aralık` FOMC artırımını yakalamıştır.
   - **Hataları / Eksikleri:** (a) GitHub depo sahibi/commit referansında eski bir snapshot (`arfezai57-design` / `15e521f...`) anmış; güncel `main` HEAD **`5c2c43c5...`**'dır. (b) `SKHY` birim fiyatını `$130–132` bandında tahmin edip teknik konumunu olduğundan olumlu göstermiştir; birincil veri `SKHY` ADR'yi **`~$127.75`** ve **50-SMA `$144.13` altında** göstermektedir `[PRIMARY_SOURCE]`. (c) `DDOG`'yi `50-SMA ~$179.9` üstü diye rahat okurken **200-SMA (`$189.92–$192.57`) altındaki** kırılganlığını yeterince fiyatlamamıştır. (d) **`ETR`**'yi doğrudan `#1 ADD_CANDIDATE` yaparken Louisiana `LPSC` mid-December dava/ihtiyati tedbir riskini ve yarınki `10 Aralık CPI` ikili olay riskini atlamıştır `[PRIMARY_SOURCE]`.

2. **Kimi (`KIMIIS_10122026.md`) — A0 Değerlendirmesi: EVREN FİLTRESİNDE EN DİSİPLİNLİ RAPOR** `[OBSERVED]`
   - **Güçlü yönleri:** 41 takip listesi hissesinin tamamını tek tek `Bölüm 76.7.1` süzgecinden geçirip **`20` elenen / `21` geçen** olarak ayırmış; `VRNS ($50.00 > $49.75 Proofpoint satın alımı)` arbitraj tavanını, `CRWV`'nin `$46.87B` borç + `9 Aralık $3.0B/$9.5B` finansman/seyrelme olayını ve `MU`'nun `17 Aralık` bilanço blackout penceresini doğru yakalamıştır.
   - **Eksikleri:** `CRWV` (`28 Mart 2025` IPO → `>252` işlem günü, ancak yüksek kaldıraç/seyrelme nedeniyle zaten riskli) ve `GLXY` (`16 Mayıs 2025` Nasdaq listelemesi → `>252` işlem günü) üzerinde işlem günü eşiği yorumlarını netleştirmemiştir; ayrıca `PAYO` hem düşük ADV (`~$15.8M`) hem `Nuvei ($7.40)` satın alımı nedeniyle elenmiştir `[PRIMARY_SOURCE]`.

3. **Zhipu / GLM (`ZHIPUIS_10122026.md`) — A0 Değerlendirmesi: EN GÜÇLÜ FİNANSAL & SBC DENETÇİSİ** `[OBSERVED]`
   - **Güçlü yönleri:** Midas tablosundaki kesirli hisse gerçeğini bağımsız doğrulamış; `DDOG` Q3 GAAP vs Non-GAAP `$259M` SBC uçurumunu (`78.4 RED_FLAG`), `GOOGL` Q3 `-$9.06B` FCF CapEx yükünü, `META` `+$20B` serbest nakit akışı + `Class C` bölünme/temettü kararını ve `SKHY`'nin `%80` döngüsel kâr marjı zirvesini çok iyi analiz etmiştir.
   - **Eksikleri:** 41 takip listesi hissesinin yalnızca dar bir alt kümesini puanlamış; `ETR`'nin Louisiana düzenleyici duruşma riskini derinleştirmemiştir.

4. **Z.ai (`ZAIIS_10122026.md`) — A0 Değerlendirmesi: KORELASYON ÇERÇEVESİ İYİ, VERİ DOĞRULAMASI KUSURLU** `[OBSERVED]`
   - **Güçlü yönleri:** Portföydeki tek tema yoğunlaşmasını (`%100 AI/Tech ABD`) ve `SKHY`+`MU` korelasyonunu doğru teşhis etmiş; `PHASE_1` sermaye koruma dilini iyi uygulamıştır.
   - **Kritik Hatası (HALÜSİNASYON):** `META` `$205.30` pozisyon değerini hisse birim fiyatı zannedip `-68.88%` zarar varsaymış, üstüne **`"Meta 2022 yılında 3-for-1 split yaptı, split öncesi zirve $384, maliyet ~$128"`** şeklinde tamamen gerçek dışı bir bölünme/fiyat uydurmuştur `[PRIMARY_SOURCE]` ile çürütüldü. Ayrıca `USD/TRY` kurunu aramadan `₺93,768.80` bakiyesini "görünmeyen TL pozitif varlıkla dengeleniyor" diye yanlış yorumlamıştır.

5. **Qwen (`QWENIS_10122026.md`) — A0 Değerlendirmesi: YÜKSEK RİSKLİ HATALAR** `[OBSERVED]`
   - **Kritik Hataları:** `META ($205.30)`, `DDOG ($263.19)`, `SKHY ($204.12)` pozisyon değerlerini hisse fiyatı sanmış; bunun sonucu olarak `META`'ya `-68.9%` çöküş, `SKHY`'ye `+$76.60 (+60%)` kâr, `DDOG`'ye `+$73.87 (+39%)` kâr yazıp tamamen ters alım/satım senaryoları üretmiştir! Üstelik canlı makro araması yapmadan piyasayı **`RISK_ON`** kabul etmiştir. Teknik seviyeleri bu nedenle **karar almada kullanılamaz** (`[UNVERIFIED]`).

6. **Grok (`GROKIS_10122026.md`) — A0 Değerlendirmesi: MAKRO TETİKTE DOĞRU, KAPANIŞ VE HİSSE DERİNLİĞİ EKSİK** `[OBSERVED]`
   - **Güçlü yönleri:** `9 Aralık 2026` FOMC `+25 bp` (`12–0`) kararını, `4.00%–4.25%` politika bandını ve `TRANSITION` rejimini erken saatte doğru yakalamıştır.
   - **Eksikleri:** FOMC sonrası saat `14:00 EST` düşüşünün kapanışta toparlandığını (`S&P 500 7,258.07`, VIX `21.22–21.83`, US10Y `~%4.92`) yakalayamamış, yalnızca birkaç yüksek betalı takip hissesine odaklanıp 41 hisselik tam evreni değerlendirmemiştir.

7. **Claude (`CLOUDEIS_10122026.md`) — A0 Değerlendirmesi: ŞARTNAME / KOD DENETİMİNDE KRİTİK, CANLI PORTFÖYDE KÖR** `[OBSERVED]`
   - **Güçlü yönleri:** `ARFEZ_AI_v7.0.md` ve `EK-G` prototip kodunda gerçek `P1/P2` hatalarını (`P1-001` intraday collar entry vs MTM hatası, `P1-002` KS de-escalation drawdown eksikliği, `P1-004` `PaperTradingGate` yazılabilir booleanlar, `P1-006` `:memory:` SQLite, `P1-007` audit trail 5/34 alan, `P1-008` `0.0005` slippage birim uyuşmazlığı, `P2-001` `Score ≥ 75` açık pozisyon boşluğu, `P2-002` RET `55–59` vs `<60`, `P2-005` crowding sabiti) eksiksiz yakalamıştır `[CANONICAL]`.
   - **Eksikleri:** GitHub ve canlı web fiyatlarına erişemediği için Midas verisindeki `META` `$205.30` tuzağına düşmüş (`-68.88%` varsayımı) ve `arfez/` üretim klasörünün varlığını canlı repoda doğrudan kontrol edememiştir (`git ls-tree` ile üretim `arfez/` klasörünün gerçekten **olmadığı** A0 tarafından doğrulandı).

---

## BÖLÜM 3 — ÇELİŞKİ VE DOĞRULAMA TABLOSU

| Çelişki Alanı | Ajanların İddiaları | A0 Bağımsız Doğrulama Sonucu | Nihai Hüküm & Etiket |
|---|---|---|---|
| **META, DDOG, SKHY Fiyat vs Değer** | `QWENIS, ZAIIS, CLOUDEIS`: `$205.30, $263.19, $204.12` = birim hisse fiyatı (`ZAIIS`: Meta 2022 3:1 split). `GOOGLEIS, ZHIPUIS`: Midas sütunu = toplam pozisyon USD değeri (kesirli adet). | Canlı fiyatlar (`META ~$655.75`, `DDOG ~$188.81`, `SKHY ~$127.75`) ve Midas günlük değişim yüzdeleri (`META 2.86 / 202.44 = +1.41%`, `DDOG 20.40 / 242.79 = +8.40%`, `SKHY 7.11 / 197.01 = +3.61%`) **kesirli adet hipotezini %100 kanıtlar**: `~1.01 GOOGL`, `~1.39 DDOG`, `~0.311 META`, `~1.60 SKHY`. | `GOOGLEIS / ZHIPUIS` **DOĞRU** · `QWENIS / ZAIIS / CLOUDEIS` **HATALI** `[PRIMARY_SOURCE]` `[CALCULATED]` |
| **Portföy Toplam Bakiye (`₺93,768.80`)** | `ZAIIS`: Görünmeyen TL varlıklar açığı kapatır. `GOOGLEIS / ZHIPUIS`: USD bacağı zaten `₺93.7K`'yı aşıyor. | `$959.55 + $915.72 = $1,875.27 × 51.07 USD/TRY = ₺95,770.04`. Üzerine `ASELSAN` (`+₺689.13 / +5.50%` → `~₺13,219` veya açık K/Z `-₺1,716.23 / -11.71%` → `~₺12,940`) + `₺14.26` eklendiğinde gerçek toplam **`~₺108,724 – ₺109,003`**'tür. `₺93,768.80` başlığı **~₺15,000 eksik/senkron dışı** (muhtemelen ASELSAN hariç veya eski kur). | `GOOGLEIS / ZHIPUIS` **DOĞRU** · `ZAIIS` **HATALI** `[CALCULATED]` `[PRIMARY_SOURCE]` |
| **Piyasa Rejimi & 9 Aralık FOMC** | `QWENIS`: `RISK_ON`. `GROKIS`: Fed +25 bp hike, VIX `22.7`, sert satış. `GOOGLEIS`: `TRANSITION`, Fed +25 bp (`4.00–4.25%`). | Fed `9 Aralık 2026`'da `12–0` oyla **+25 bp artış (%4.00–%4.25)** yaptı. S&P 500 seans içi `-1.4%` sonrası toparlanıp **`7,258.07 (+0.01%)`** yatay kapandı; VIX **`21.22–21.83`**'e gevşedi; US10Y **`~%4.92`**'ye geriledi. Rejim **`TRANSITION`**. | `TRANSITION` **DOĞRU** · `QWENIS (RISK_ON)` **HATALI** `[PRIMARY_SOURCE]` `[CANONICAL]` |
| **SKHY Birim Fiyatı & 50-SMA Konumu** | `GOOGLEIS`: `~$130–132`, kısa/orta vadeli güçlü. `QWENIS`: `$204.12` (`+%60` kâr). | `SKHY` ADR `9 Aralık` kapanış bandı **`~$127.75`** (`50-SMA: ~$144.13`, `200-SMA: ~$82.89`). Maliyet `$127.52` ile başabaş (`+%0.18`); fiyat **50-SMA'nın ~%11 altındadır**. | **DÜZELTİLDİ:** `SKHY` 50-SMA altında zayıf `[PRIMARY_SOURCE]` |
| **DDOG Teknik & Temel Görünüm** | `GOOGLEIS`: `50-SMA $179.9` üstünde güçlü sıçrama. `ZHIPUIS`: `RED_FLAG` (`$259M` SBC + soft Q4 guide). | `9 Aralık` **`+8.41%`** sıçrama fiyatı `~$188.81`'e getirdi (`maliyet $189.32` başabaş). `200-SMA ~$189.92 (EMA $192.57)` tam üstte direnç; `50-SMA` kaynağına göre `$179.89–$223.24` arası tartışmalı. Q3 GAAP faaliyet kârı sadece `$75M` (`$259M` SBC), Q4 en büyük AI müşterisi minimuma çekildi. | **ORTA HÜKÜM:** Rahat tut değil, `200-SMA` direncinde **`HOLD_WITH_CAUTION / TRIM_CANDIDATE`** `[PRIMARY_SOURCE]` |
| **41 Takip Listesi Evren Sayımı** | `KIMIIS`: `20` elenen / `21` geçen. `GOOGLEIS`: `21` elenen (`PAYO` dahil). `CRWV/GLXY` `252g` durumu. | Tam liste `41` tekil semboldür. `CRWV` (`28 Mar 2025` IPO → `>252` gün) ve `GLXY` (`16 May 2025` Nasdaq → `>252` gün) tarih eşiğine yaklaşmış/aşmış olsa da `CRWV` `$9.5B` finansman/`$3B` seyrelme + negatif nakit akışı, `GLXY` yüksek kripto beta/sınırda ADV ile elenir; `PAYO` (`~$15.8M` ADV + Nuvei `$7.40` buyout) ise **2 şarttan da** elenir. | **A0 KESİN SAYIM:** `20` yapısal elenen (`UNIVERSE_OUT_OF_SCOPE`), `10` risk/M&A `WAIT`, `7` `WATCHLIST`, `4` `CONDITIONAL_BUY_CANDIDATE`, `0` koşulsuz alım adayı `[PRIMARY_SOURCE]` `[CALCULATED]` |
| **ETR (`Entergy`) #1 Alım Adayı Mı?** | `GOOGLEIS`: `#1 ADD_CANDIDATE` (`$107.33`). `ZHIPUIS`: `WATCHLIST` (yüksek CapEx/negatif FCF). | `ETR` `~$106.31` (50-SMA `~$105.5–106.9`, 200-SMA `~$108.7–108.9`). Ancak Louisiana `LPSC` "Lightning Directive" fast-track kararlarına karşı **Aralık 2026 başında dava + ihtiyati tedbir talebi** açıldı ve kritik oylamalar **Aralık ortasında**! Üstelik yarın `10 Aralık CPI` var. | `#1` konumundan **İNDİRİLDİ:** `LNT / XEL / AEE` daha temiz; `ETR` `CONDITIONAL_BUY_CANDIDATE (DÜZENLEYİCİ RİSKLİ)` `[PRIMARY_SOURCE]` |
| **ARFEZ v7.0 Kod & Spec Durumu** | `CLOUDEIS`: `P1/P2` hataları listelendi; canlı repo doğrulanamadı. Diğer ajanlar: spec detayını pas geçti. | Canlı GitHub'da **`arfez/` üretim kodu yoktur** (yalnızca `.md` dokümanlar). `EK-G` prototipinde `P1-001` (collar entry vs daily MTM), `P1-002` (KS drawdown iyileşmesi), `P1-004` (`PaperTradingGate`), `P1-008` (`0.0005` birim), `P2-001` (`Score ≥ 75`) doğrulanmıştır. | `CLOUDEIS` **TEKNİK BULGULAR DOĞRU** `[CANONICAL]` `[OBSERVED]` |

---

## BÖLÜM 4 — PİYASA VE MAKRO REJİMİ (`2026-12-09`)

1. **Para Politikası ve Faiz Şoku:** Fed `9 Aralık 2026` FOMC toplantısında **12–0 oy birliğiyle +25 bp faiz artırarak** federal fonlama hedef aralığını **`%4.00–%4.25`** seviyesine çıkardı; kalıcı enflasyon vurgusu ve şahin 2027 nokta grafiği kısa vadede değerleme çarpanları üzerindeki baskıyı artırdı `[PRIMARY_SOURCE]`.
2. **Piyasa Kapanış Fiyatlaması:** FOMC duyurusu sonrası S&P 500 seans içinde `-1.4%` geriledikten sonra kapanışa doğru toparlanarak **`7,258.07 (+%0.01)`** seviyesinde yatay kapandı `[PRIMARY_SOURCE]`. VIX seans içi tepeden geri çekilerek **`21.22–21.83`** bandında kapandı; ABD 10 yıllık tahvil faizi (**US10Y**) hafta başındaki `%5.0` sınırından ~8 bp gerileyerek **`~%4.92`** seviyesine indi `[PRIMARY_SOURCE]`. `USD/TRY` kuru **`~51.07`** seviyesindedir `[PRIMARY_SOURCE]`.
3. **ARFEZ v7.0 Rejim Sınıflandırması (`Bölüm 38.3` & `EK-F`):**
   - `VIX (21.22–21.83)` `20–25` yükseltilmiş volatilite bölgesinde, FOMC şoku ve yarınki ikili veri öncesi piyasa genişliği kırılgan olduğu için sistemik rejim **`TRANSITION`** olarak sınıflandırılır `[CANONICAL]` `[INFERENCE]`.
   - **Kanonik `TRANSITION` Parametreleri (`EK-F`):** `atr_mult_M = 3.0`, `alpha = 0.60`, `trim_score = 65.0`, `trim_25/50/75/exit = 1.5R / 3.0R / 4.5R / 6.0R`, rejim maksimum toplam hisse tavanı **`%65`** (nakit minimum **`%35`**) `[CANONICAL]`.
4. **Yaklaşan Yakın Vadeli İkili Katalizör (`10 Aralık 2026, 08:30 ET`):** Kasım 2026 ABD **TÜFE (CPI)** raporu yarın sabah yayımlanacaktır `[PRIMARY_SOURCE]`. Konsensüs: Manşet CPI Aylık `-0.1%..+0.1%`, **Manşet Yıllık `%3.7–%3.8`**, **Çekirdek CPI Aylık `+%0.2` / Yıllık `%2.9`** `[PRIMARY_SOURCE]`. Çekirdek CPI `≥ %3.0` gelirse US10Y tekrar `%5.0+` üzerine taşabilir ve yüksek çarpanlı yazılım/AI hisselerinde (`DDOG, GOOGL`) yeni bir satış dalgası başlatabilir `[INFERENCE]`.

---

## BÖLÜM 5 — MEVCUT PORTFÖY KARARLARI

> **Not:** Tüm ABD pozisyonlarında Midas ekranındaki `"Güncel Değer"` toplam pozisyon değeri, `"Ortalama Maliyet"` ise pay başı maliyettir `[CALCULATED]`. Kanonik motor çıktısı **`ENGINE_OUTPUT_NOT_PROVIDED`** olduğundan tablodaki hükümler **A0 Bağımsız Analist Sınıflandırması**dır.

| Varlık | Mevcut Değer / Maliyet | Çıkarılan Adet & Yaklaşık Piyasa Fiyatı | Teknik Konum (`50 / 200-SMA`) | A0 Kararı | Temel Gerekçe & Tetik/Geçersizlik |
|---|---|---|---|---|---|
| **GOOGL** | `$286.93` / `$284.32` (`-$3.15 / -1.09%`) | **`~1.009` hisse** · Canlı `~$282.71–$286.93` (`~+%0.9` başabaş) | `50-SMA $290.31` ve `200-SMA $336.44` **ALTINDA** `[PRIMARY_SOURCE]` | **`HOLD_WITH_CAUTION`** | Search/Cloud momentumu ve nakit tamponu sağlam; ancak Q3 FCF `-$9.06B` (dev AI CapEx) ve hem `50-SMA` hem `200-SMA` altı teknik görünüm nedeniyle alım yapılmaz. **Stop/Geçersizlik:** `$268–$270` günlük kapanış kırılırsa `TRIM/EXIT` (1 hisse olduğu için Clearing Rule gereği tam çıkış adayı olur). |
| **DDOG** | `$263.19` / `$189.32` (`+$20.40 / +8.41%`) | **`~1.394` hisse** · Canlı `~$188.81` (`-%0.27` başabaş) | `200-SMA ~$189.92` (`EMA $192.57`) **TAM ALTINDA DİRENÇTE** `[PRIMARY_SOURCE]` | **`HOLD_WITH_CAUTION`** *(Tepki satışı / `TRIM_CANDIDATE` eşiği)* | Q3 ciro `+$35% YoY ($1.20B)` güçlü görünse de Q3 GAAP faaliyet kârı sadece `$75M` (`%6.25` marj) vs Non-GAAP `$334M` → **`$259M` SBC farkı (`78.4 RED_FLAG`)** ve en büyük AI müşterisinin Q4 harcamasını minimuma indirmesi tez riskidir `[AGENT_REPORTED]`. Bugünkü `+8.41%` tepkiyle maliyete dönülmüştür. **Tetik:** `10 Aralık CPI` sonrası `$190–$193` (200-SMA) geçilemezse `%25–50` azaltım veya `$176–$178` stop kırılımında tam çıkış. |
| **META** | `$205.30` / `$659.80` (`+$2.86 / +1.41%`) | **`~0.311–0.313` hisse** *(Kesirli)* · Canlı `~$655.75–$660.62` (`~-%0.6 / +%0.1` başabaş) | `50-SMA ~$658.5–659.6` üzerinde/eşiğinde; **`200-SMA ~$627.13` ÜSTÜNDE** `[PRIMARY_SOURCE]` | **`HOLD`** | Mevcut ABD portföyündeki **teknik olarak en sağlıklı** (200-SMA üstü tek ana pozisyon) ve en yüksek FCF (`+$20B+` çeyreklik) marjlı hissedir `[AGENT_REPORTED]` `[PRIMARY_SOURCE]`. Kesirli adet (`0.31` hisse) küçük olduğu için ekleme yapılmadan elde tutulur. **Geçersizlik:** `$625–$627` (200-SMA) altında 2 günlük kapanış. |
| **SKHY** | `$204.12` / `$127.52` (`+$7.11 / +3.61%`) | **`~1.60` hisse** · Canlı ADR `~$127.75` (`+%0.18` başabaş) | **`50-SMA ~$144.13` ALTINDA (`-%11`)**; `200-SMA ~$82.89` üstünde `[PRIMARY_SOURCE]` | **`TRIM_CANDIDATE`** *(Acil değil, `17 Aralık MU` öncesi risk azaltımı değerlendirilmeli)* | Döngüsel zirve marj (`%80` op marj) normalleşme riski, ADR/OTC likidite/tarihçe kısıtları, `50-SMA ($144.13)` altında kalması ve portföydeki %100 AI/tech yoğunlaşması nedeniyle küçültme önceliklidir. **Kritik Kısıt:** Adet `~1.60` olduğu için tam lot (%50 = `0.8` hisse, kesirli işlem destekleniyorsa ~`$102` satış) mümkün değilse `Clearing Rule` gereği ya elde tutulur ya `17 Aralık MU` bilançosu öncesi `$118–$120` stopuyla tamamı çıkış değerlendirilir (`[OWNER_DECISION_REQUIRED]`). |
| **ASELSAN** | K/Z `-₺1,716.23 (-11.71%)`; Günlük `+₺689.13 (+5.50%)` | **`~37–38` hisse** (`₺12,940–₺13,219`, maliyet `~₺14,656`) · Kapanış **`₺350.00`** `[PRIMARY_SOURCE]` | BIST-100 hissesi (ARFEZ ABD motoru dışı) `[CANONICAL]` | **`UNIVERSE_OUT_OF_SCOPE` / `HOLD` (Manuel)** | ARFEZ v7.0 evreni **yalnızca ABD borsaları (`NYSE/NASDAQ`)** üzerinedir (`76.7.1`) `[CANONICAL]`. Bugün `%5.50` tepki vermiş olup otomatik/sistematik karar dışındadır; BIST/savunma pozisyonunun korunup korunmayacağı tamamen kullanıcı kararıdır `[OWNER_DECISION_REQUIRED]`. |
| **USD & TL Nakit** | `$915.72` USD + `₺14.26` TL | USD nakit = USD bacağının **`%48.83`**, gerçek toplam portföyün **`~%42.9`'u** | Tampon / T-Bill eşleniği | **`HOLD` (Korunmalı)** | `TRANSITION` rejimi ve yarınki `10 Aralık CPI` öncesi en güçlü risk kalkanıdır `[CANONICAL]`. |

---

## BÖLÜM 6 — TAKİP LİSTESİ EVREN FİLTRESİ (41 HİSSE TAM TARAMASI)

`ARFEZ_AI_v7.0.md` `Bölüm 76.7.1` kanonik kurallarına (`Fiyat ≥ $5.00`, ETF/ETN/OTC dışı, `≥252` işlem günü, S&P 500 veya `ADV ≥ $20M`, aktif M&A tavanı/iflas/bilanço blackout kontrolü) göre **41 takip listesi hissesinin tamamı** aşağıdaki 4 kesin grupta sınıflandırılmıştır `[CANONICAL]` `[PRIMARY_SOURCE]` `[AGENT_REPORTED]`:

### 6.1 Evren Dışı / Yapısal Olarak Elenenler (`UNIVERSE_OUT_OF_SCOPE` — 20 Hisse)
1. **Fiyat Eşiği Altı (`<$5.00` — 2 hisse):** `ACHR` (`~$3.82`, kâr öncesi eVTOL), `TE` (`~$4.61`, kâr öncesi batarya).
2. **ETF / Kapsam Dışı Ürün (1 hisse):** `EMXC` (iShares MSCI EM ex-China ETF — tekil şirket değil `[CANONICAL]`).
3. **Yetersiz Tarihçe / Yeni Listeleme / Bölünme (`<252` işlem günü — 4 hisse):** `SUNB` (Sunbelt Rentals 2026 spin-off/re-listing), `DPC` (Daikin/yeni kotasyon / düşük veri), `ACCV` (yeni/sığ), `YARW` (yeni/sığ kotasyon).
4. **Düşük Likidite / M&A Tavanı (`ADV < $20M` — 2 hisse):** `BCBP` (`~$3.6M` ADV, micro-cap banka), `PAYO` (`~$15.8M` ADV + **Nuvei tarafından `$7.40` nakit satın alma anlaşması altında — arbitraj tavanlı**) `[PRIMARY_SOURCE]`.
5. **S&P 500 Dışı NYSE / Kapsam Dışı Yapılar (11 hisse — `76.7.1` ABD S&P 500 / likidite çekirdeği dışı):** `ALH`, `CCJ`, `ITT`, `BWA`, `NATL`, `CLS`, `CRBG`, `OGE`, `AA`, `OGN`, `BXMT`. *(Not: `CCJ` uranyum, `CLS` EMS/AI ve `ITT` sanayi şirketleri nitelikli olsa da kanonik S&P 500 odak kuralı uyarınca Faz-1 çekirdek listesi dışında tutulmuştur; kullanıcı isteğiyle ayrı izlenebilir `[AGENT_REPORTED]`.)*

### 6.2 Birincil Risk / M&A / Bilanço / Seyrelme Nedeniyle `WAIT` veya Elenecekler (10 Hisse)
- **M&A Satın Alma Tavanı:** `VRNS` (Proofpoint tarafından **`$49.75` nakit** satın alma anlaşması; hisse `~$50.00` ile tavanın üzerinde, yukarı potansiyel yok → **`WAIT / ELENDİ`**) `[AGENT_REPORTED]` `[PRIMARY_SOURCE]`.
- **Aşırı Borç / Seyrelme / FCF Çöküşü:** `CRWV` (`28 Mart 2025` IPO → `>252` gün eşiğini geçse de **`$46.87B` yükümlülük**, `9 Aralık 2026` tarihli **`$9.5B` finansman paketi içinde `$3.0B` hisse/warrant seyrelmesi + `$4.3B` SOFR+300 borçlanma** ve negatif FCF nedeniyle **`WAIT / RİSKLİ`**) `[PRIMARY_SOURCE]`.
- **Yüksek Kripto Beta / Sınırda Likidite:** `GLXY` (`16 Mayıs 2025` Nasdaq kotasyonu → kripto/AI dönüşümü, sınırda ADV ve yüksek beta nedeniyle `TRANSITION` rejiminde **`WAIT`**) `[PRIMARY_SOURCE]`.
- **Zayıf Temel / Daralma / Negatif FCF / Döngüsel Baskı (`WAIT`):** `RUN` (konut güneş enerjisi + yüksek faiz `%4.92` 10Y baskısı), `SONO` (tüketici elektroniği daralması), `ABCL` (biyoteknoloji nakit yakımı / sınırda likidite), `CENX` (yüksek beta alüminyum döngüselliği), `INTC` (`-$4.3B` serbest nakit akışı açığı ve dökümhane dönüşüm belirsizliği), `SYNA` (yarı iletken zayıf talep / marj baskısı), `BGC` (finans/aracılık yüksek beta, sınırda evren).

### 6.3 S&P 500 / Çekirdek Kriterleri Geçen ancak Teknik veya Katalizör Nedeniyle `WATCHLIST` (7 Hisse)
- **`MU`** (`17 Aralık 2026` **Q1 FY27 bilançosu** nedeniyle alım blackout penceresinde + mevcut `SKHY` ile aşırı bellek korelasyonu → **`WATCHLIST / BLACKOUT`**) `[PRIMARY_SOURCE]`.
- **`TTMI`** (Savunma/AI PCB talebi güçlü ancak `~$68–$72` bandında **50-SMA `$88.25–$89.36` ve 200-SMA `$124.66–$124.91` altında** ağır ara düzeltmede → **`WATCHLIST`**) `[PRIMARY_SOURCE]`.
- **`CRM`**, **`COF`**, **`MCHP`**, **`CG`**, **`TPG`**: Kaliteli bilançoya sahip S&P 500/büyük ölçekli hisseler olmalarına rağmen `9 Aralık` FOMC artırımı sonrası `TRANSITION` rejiminde yüksek beta (`CG/TPG` alternatif varlık yöneticileri faize duyarlı; `COF` tüketici kredisi riski; `MCHP` yarı iletken döngüsü; `CRM` büyüme yavaşlaması ve yarınki `CPI` riski) nedeniyle bugün **`WATCHLIST`** statüsündedirler.

### 6.4 Koşullu Yeni Alım Adayları (`CONDITIONAL_BUY_CANDIDATE` — 4 Hisse)
- **`LNT`** (Alliant Energy), **`XEL`** (Xcel Energy), **`AEE`** (Ameren Corp.) — **Temiz `CONDITIONAL_BUY_CANDIDATE`** (hepsi `10 Aralık CPI` sonrası sakinleşme şartına bağlı).
- **`ETR`** (Entergy Corp.) — **`CONDITIONAL_BUY_CANDIDATE [DÜZENLEYİCİ RİSKLİ]`** (Louisiana `LPSC` Aralık ortası kararı & ihtiyati tedbir davası nedeniyle tek başına #1 yerine 4. sıraya çekilmiştir).

*(Toplam kontrol: `20` Evren Dışı + `10` Risk/M&A `WAIT` + `7` `WATCHLIST` + `4` `CONDITIONAL_BUY_CANDIDATE` = **`41` tekil sembol** `[CALCULATED]`.)*

---

## BÖLÜM 7 — YENİ ALIM ADAYLARI DETAYLI KARŞILAŞTIRMASI

Neden **hiçbir hisse** şu an `BUY_CANDIDATE` değildir? Çünkü `ARFEZ_AI_v7.0.md` yalnızca fiyat/teknik puanına bakmaz; **rejim çarpanını (`TRANSITION`) ve yaklaşan ikili olay riskini** birlikte değerlendirir. Yarın `10 Aralık 08:30 ET`'de açıklanacak ABD CPI verisi tahvil faizlerini (`US10Y %4.92`) doğrudan oynatacağı için **defansif elektrik şirketleri bile CPI öncesi agresif alıma uygun değildir** `[INFERENCE]` `[PRIMARY_SOURCE]`.

| Sıra | Sembol | Son Fiyat (`9 Ara 2026`) | 50-SMA / 200-SMA & RSI(14) | Temel / Sektör Gücü | Kritik Risk / Şart (`CPI` & Katalizör) | A0 Hükmü |
|---|---|---|---|---|---|---|
| **1** | **`LNT`** (Alliant Energy) | **`~$73.27`** `[PRIMARY_SOURCE]` | **50-SMA `~$70.15` ÜSTÜNDE**, **200-SMA `~$71.20` ÜSTÜNDE**, RSI **`51.9–57.7`** | Portföyün `%100 AI/Tech` yoğunlaşmasını dengeleyen sıfır teknoloji korelasyonlu regüle elektrik/gaz şirketi; veri merkezi yük büyümesi + temiz teknik trend. | `US10Y > %5.05` sıçramasında defansif çarpan baskısı; düşük beta nedeniyle hızlı getiri beklemez. | **`CONDITIONAL_BUY_CANDIDATE`** *(CPI sonrası `US10Y < %5.0` ise ilk tercih)* |
| **2** | **`XEL`** (Xcel Energy) | **`~$79.78`** `[PRIMARY_SOURCE]` | **50-SMA `~$77.9` ÜSTÜNDE**, **200-SMA `~$78.7` ÜSTÜNDE**, RSI **`47.8–49.1`** | Düzenlenmiş elektrik/yenilenebilir iletim omurgası; KeyBanc `Overweight ($88 hedef)` `[PRIMARY_SOURCE]`, portföy betasını düşürür. | Orman yangını/altyapı dava tazminatı geçmişi ve faiz duyarlılığı. | **`CONDITIONAL_BUY_CANDIDATE`** *(CPI sonrası `>$78.5` tutunmasıyla)* |
| **3** | **`AEE`** (Ameren Corp.) | **`~$113.31`** `[PRIMARY_SOURCE]` | **50-SMA `~$109.02` ÜSTÜNDE**, **200-SMA `~$109.39` ÜSTÜNDE**, RSI **`~47.7`** | Güçlü şebeke yatırım planı, istikrarlı temettü ve düşük portföy korelasyonu. | Yüksek şebeke CapEx finansman maliyeti (`%4.00–4.25` Fed oranı ortamında). | **`CONDITIONAL_BUY_CANDIDATE`** *(Sadece LNT/XEL yerine alternatif)* |
| **4** | **`ETR`** (Entergy Corp.) | **`~$106.31`** `[PRIMARY_SOURCE]` | 50-SMA `~$105.5–106.9` civarı, **200-SMA `~$108.7–108.9` ALTINDA**, RSI `43.7–55.9` | Meta Richland Parish veri merkezi güç anlaşmaları + KeyBanc `$121` hedefi `[PRIMARY_SOURCE]`. | **KRİTİK UYARI:** Aralık 2026 başında `LPSC` hızlı onay sürecine karşı **dava ve ihtiyati tedbir başvurusu** yapıldı; karar **Aralık ortasında**! Üstelik 200-SMA altında ve negatif FCF'li `[PRIMARY_SOURCE]`. | **`WATCHLIST` / `CONDITIONAL_BUY_CANDIDATE` (Düşük Öncelik — LPSC oylaması sonrasına ertelenmeli)** |
| **—** | **`MU`** (Micron) | Bilanço öncesi `[PRIMARY_SOURCE]` | — | Güçlü AI HBM talebi | **`17 Aralık 2026` bilançosu** (7–8 gün içinde → **Blackout**) VE mevcut **`SKHY` ile aşırı yüksek korelasyon**. | **`WATCHLIST` (Blackout & Korelasyon Reddi)** |
| **—** | **`TTMI`** (TTM Tech.) | **`~$68–$72`** `[PRIMARY_SOURCE]` | 50-SMA **`$88.3–89.4`**, 200-SMA **`$124.7–124.9`** (Çok altında) | Güçlü savunma & AI PCB sipariş defteri | Ağır düşüş trendi (`200-SMA`'nın ~%40+ altı) — dip avcılığı ARFEZ kurallarına aykırı. | **`WATCHLIST` (Trend dönüşü olmadan alım yasak)** |

---

## BÖLÜM 8 — NAKİT VE PORTFÖY DAĞILIMI

1. **Gerçek Portföy Büyüklüğü ve Dağılımı (`9 Aralık 2026`):**
   - **ABD Hisse Bacağı (`$959.55`):** `GOOGL $286.93 (%29.9)`, `DDOG $263.19 (%27.4)`, `META $205.30 (%21.4)`, `SKHY $204.12 (%21.3)` → **%100 Teknoloji / Yarı İletken / AI** `[CALCULATED]`.
   - **ABD Nakit (`$915.72`):** ABD hesabının **`%48.83`**'ü nakit, **`%51.17`**'si hisse `[CALCULATED]`.
   - **BIST + TL Bacağı:** `ASELSAN` `~₺12,940–₺13,219` (`~$253–$259 @ 51.07`) + `₺14.26` nakit `[CALCULATED]`.
   - **Gerçek Toplam Portföy (Tahmini):** **`~$2,129 – $2,134` (`~₺108,724 – ₺109,003`)**. *(Midas başlık toplamı `₺93,768.80` yaklaşık **`₺15,000`** eksik/tutarsızdır; kullanıcı müdahalesi gerekir `[OBSERVED]`.)*
2. **ARFEZ v7.0 Sermaye Sınırlarıyla Karşılaştırma (`TRANSITION` & `COLD_START`):**
   - `TRANSITION` rejiminde maksimum toplam hisse ağırlığı **`%65`**, minimum nakit **`%35`**'tir `[CANONICAL]`. Mevcut durumda toplam hisse ağırlığı `~%57` (`$959.55 + ~$259 = ~$1,219 / ~$2,134`) ile üst sınırın altında, nakit (`~%43`) ise güvenli bölgededir `[CALCULATED]`.
   - **Mikro-Portföy ve Komisyon Gerçekliği:** `$2,134` toplam portföyde `COLD_START` tek işlem risk bütçesi (`%0.5`) yalnızca **`~$10.67`**'dir `[CANONICAL]` `[CALCULATED]`. Örneğin `LNT ($73.27)` için `~$146` (`2` hisse) alınsa bile `$7.33` (`~%10`) stop mesafesinde `~1.4` hisse / `$100–$146` pozisyon boyutu `~%5–7` ağırlığa ulaşır. Midas sabit `$1.50` ABD işlem komisyonu `$100` alımda gidiş-dönüş **~%3.0 maliyet** demektir (`hurdle rate` baskısı)!
3. **Nakit Kullanım Planı (`POST-CPI`):**
   - **Yarın `10 Aralık CPI` öncesi:** `$0` harcanır, **`$915.72` nakit tam korunur**.
   - **CPI sonrası (`Çekirdek ≤ %2.9` ve `VIX < 22`, `US10Y < %5.0` ise):** Nakdin büyük bölümü yine korunarak (`min %38–40 nakit`), yalnızca **1 adet defansif elektrik pozisyonuna** (tercihen **`LNT`** `2` hisse `~$147` veya **`XEL`** `2` hisse `~$160`) geçiş kullanıcı onayına sunulabilir (`[OWNER_DECISION_REQUIRED]`). Tek pozisyon payı bu durumda `~%7` olacağından `Phase-1 %5` tek hisse tavanını hafif zorlar; `1` hisse (`~$73–$80`) ise %3 komisyon yükü yaratır — bu matematiksel sürtünme kullanıcı tarafından bilinçli onaylanmalıdır!

---

## BÖLÜM 9 — RİSK VE STOP DEĞERLENDİRMESİ

1. **Ana Yapısal Riskler:**
   - **Tek Faktör / Tek Tema Tuzağı:** ABD hisse portföyünün %100'ü (`GOOGL, DDOG, META, SKHY`) AI altyapısı, reklam/bulut CapEx döngüsü ve HBM bellek harcamalarına bağlıdır. `US10Y > %5.0` + şahin CPI senaryosunda korelasyon `1.0`'a yakınsar `[INFERENCE]`.
   - **Kayıtlı Olmayan (`COLD_START`) Sistem Gerçeği:** `ARFEZ_AI_v7.0.md` içindeki `ENABLE_ASYMMETRIC_TPSL: false`, `ENABLE_S_VOLUME_INST: false`, `ENABLE_S_VALUATION: false` ve `ENABLE_CAPITAL_ROTATION: false` bayrakları **KAPALI** olduğu için `[CANONICAL]`, canlı hesaplanan `Stop_buffer`, `Front-Run TP` veya `Exit_Risk_Score` üretilmemiştir (`ENGINE_OUTPUT_NOT_PROVIDED`).
   - **Veri & Bakiye Körlüğü (`Data Sanity Guard`):** `₺93,768.80` vs `~₺109,003` tutarsızlığı ve Midas günlük değişim farkı (`$27.22` vs `$24.37`) çözülmeden gerçek portföy özsermayesi (`Equity`) üzerinden otomatik lot veya stop hesabı yapmak **`DATA_SANITY_GUARD`** ihlaline yol açar `[CANONICAL]`.
2. **A0 İzleme / Geçersizlik Bantları (Emir Değildir, Manuel Referanstır):**
   - **`GOOGL` (`~$282.71–$286.93`):** `$268–$270` altı günlük kapanış → temel/trend zayıflığı teyidi (`TRIM/EXIT` değerlendirmesi).
   - **`DDOG` (`~$188.81`):** `$190–$193` (`200-SMA`) direnci aşılamazsa tepkide kademeli azaltım; aşağıda `$175–$177` kırılırsa çıkış alarmı (`$259M` SBC + Q4 AI müşteri riski nedeniyle sıkı izlenmeli).
   - **`META` (`~$655.75–$660.62`):** `$625–$627` (`200-SMA`) altında kalıcı kapanış olmadığı sürece **`HOLD`**.
   - **`SKHY` (`~$127.75`):** `50-SMA $144.13` altında; `17 Aralık MU` bilançosu öncesi `$118–$120` bandı sert bozulma eşiği, daha erken olarak ise yoğunlaşma azaltımı amacıyla kademeli/tam azaltım adayı.
   - **`ASELSAN` (`₺350.00`):** BIST mekaniği ve döviz/savunma dinamikleri nedeniyle ABD motoru dışındadır; kullanıcı kendi maliyet (`-11.71%`) risk bütçesine göre yönetmelidir.

---

## BÖLÜM 10 — ARFEZ v7.0 UYGUNLUK DENETİMİ

1. **Çekirdek Güvenlik Kilitleri (`EK-F` — Tam Uyum Zorunludur):**
   - `LIVE_EXECUTION_ALLOWED: false` · `AUTO_EXECUTE_DEFAULT: false` · `PHASE_1_CORE_ONLY: true` · `ENABLE_PYRAMIDING: false` · `ENABLE_ASYMMETRIC_TPSL: false` · `ENABLE_CAPITAL_ROTATION: false` · `ENABLE_S_VOLUME_INST: false` · `ENABLE_S_VALUATION: false` `[CANONICAL]`.
   - Bu bayraklar değişmedikçe sistem **yalnızca Faz-1 çekirdek (`S_trend + S_momentum + S_regime`, `0.62` paydalı normalize ağırlıklar)** üzerinden çalışabilir; tüm otomatik emirler kilitlidir `[CANONICAL]`.
2. **Uygulama Gerçekliği & Claude (`CLOUDEIS`) Kırmızı Takım Doğrulaması:**
   - GitHub `ArfezAI/ARFEZ_AI_v6.2.1_FINAL` deposunda **`arfez/` üretim Python paketi henüz kurulmamıştır** (`0 .py` dosyası); `EK-G` kodları `SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED` statüsündedir `[CANONICAL]` `[OBSERVED]`.
   - Canlı/paper otomasyona geçmeden önce kapatılması gereken doğrulanmış prototip/şartname kusurları `[CANONICAL]` `[OBSERVED]`:
     1. **`P1-001` (`EK-G.3 L7600–7639`):** `check_intraday_collar` günlük MTM kaybını değil `entry_weighted` üzerinden girişten beri toplam kaybı ölçmektedir (Faz-1'de `ENABLE_ASYMMETRIC_TPSL: false` olduğu için şu an kapalıdır).
     2. **`P1-002` (`Bölüm 80`):** Kill Switch iyileşme (`RECOVERING → NORMAL`) mantığı drawdown toparlanmasını açıkça doğrulamaz.
     3. **`P1-004` (`EK-G.4b`):** `PaperTradingGate` üzerindeki `backtest_passed`, `audit_ok`, `committee_approved` alanları dışarıdan yazılabilir `bool` alanlarıdır ve `sig_id` saat/dakika bazlı olduğu için yeniden çalıştırmalarda 75 sinyal sayacını yapay şişirebilir.
     4. **`P1-008` & `P2-001`:** `0.0005` kayma metni (`USD/pay` vs oransal `0.0005*Entry`) belirsizdir; `Bölüm 77 Adım 13`'te açık pozisyon varken `Score ≥ 75` geldiğinde durum `WAIT`'e düşebilmektedir.
     5. **`AK-01 .. AK-10` Bekleyen Patron Kararları:** `AK-03` (`crowding × 10.0` katsayısının kanonikleştirilmemesi — `20.31 != 19.52` testi), `AK-02` (`1 - Exit_Risk_Score/200` kalite cezası), `AK-04` (`TRIM_25` 1 vs 5 iş günü cooldown), `AK-01` (Faz-3 kilit açma PKI/2FA mimarisi) hâlâ **`OWNER_DECISION_REQUIRED`** statüsündedir `[CANONICAL]`.

---

## BÖLÜM 11 — NİHAİ A0 PORTFÖY KARARI (8 ZORUNLU SORUYA KESİN CEVAPLAR)

1. **Bugün portföyde kalması en doğru hisseler hangileridir?**
   → **`META`** (`HOLD` — tek `200-SMA` üstü pozisyon, en güçlü FCF) ve **`GOOGL`** (`HOLD_WITH_CAUTION` — sağlam çekirdek bilanço ancak `50/200-SMA` altı izlemede). **`ASELSAN`** BIST varlığı olarak ARFEZ ABD evreni dışındadır (`manuel karar`) `[CALCULATED]` `[PRIMARY_SOURCE]`.
2. **Bugün azaltılması gereken veya azaltıma en yakın hisseler hangileridir?**
   → En yakın azaltım adayı **`SKHY`** (`TRIM_CANDIDATE` — `50-SMA $144.13` altında, %100 AI bellek yoğunlaşması, `17 Aralık MU` bilançosu öncesi risk) ve ikinci sırada **`DDOG`** (`200-SMA ~$190` direncine `+8.41%` sıçramışken `$259M` SBC ve zayıf Q4 AI rehberliği nedeniyle tepki satışı adayı). Ancak her ikisinin toplam değeri `~$204–$263` olduğu için kesirli satış yapılamıyorsa `Clearing Rule` mantığıyla tam/kademeli zamanlama dikkatle tartılmalıdır `[CALCULATED]` `[INFERENCE]`.
3. **Bugün çıkış adayı olan hisse var mı?**
   → **Acil zorunlu `EXIT_CANDIDATE` yoktur** (`HARD_STOP` kırılımı veya `KILL_SWITCH LATCHED` yok). Ancak `DDOG` `$175–$177` desteğini kırarsa veya `SKHY` `17 Aralık MU` öncesi `$118–$120` altına inerse doğrudan tam çıkış adayı doğar `[INFERENCE]`.
4. **Takip listesinden gerçek yeni alım adayı çıkan var mı?**
   → **Koşulsuz `BUY_CANDIDATE`: `0` hisse.** **`CONDITIONAL_BUY_CANDIDATE`: `LNT`, `XEL`, `AEE`** (ve yüksek düzenleyici risk notuyla **`ETR`**). Bu adaylar `10 Aralık CPI` verisi görülmeden **açılmaz** `[PRIMARY_SOURCE]` `[CANONICAL]`.
5. **Alım için beklemek mi gerekir, yoksa kademeli giriş uygun mudur?**
   → **Kesinlikle `10 Aralık 08:30 ET` ABD CPI verisi beklenmelidir (`WAIT`).** Veri sonrası `US10Y < %5.0` ve `VIX < 22` teyidi gelirse yalnızca 1 defansif elektrik adayına (`LNT` veya `XEL`) küçük bir ilk dilimle kademeli giriş kullanıcı onayına sunulabilir `[INFERENCE]`.
6. **Nakit ne ölçüde korunmalıdır?**
   → **Bugün `%100`'ü (`$915.72`) korunmalıdır.** CPI sonrası giriş yapılsa dahi portföyde **en az %38–42 nakit tamponu** (`~$800+`) korunmalıdır (`TRANSITION` rejimi min `%35` nakit kuralının da üzerinde güvenli marj) `[CANONICAL]` `[CALCULATED]`.
7. **ARFEZ v7.0 kuralları altında karar üretmek için hangi ek veriler zorunludur?**
   → (a) Midas ekranındaki `₺93,768.80` vs `~₺109,003` bakiye farkının nedeni ve kesin kesirli lot adetleri; (b) `ASELSAN` ortalama alış maliyeti ve kesin hisse adedi; (c) Gerçek Python motorunun (`arfez/` kurulduktan sonra) `252+` günlük OHLCV, `ADV_20`, `L1 spread`, `available_at` (PIT) zaman damgaları ve `ATR(14)` değerleriyle üreteceği resmi `Exit_Risk_Score` & `Al_Score` çıktıları `[CANONICAL]` `[MISSING_DATA]`.
8. **Kullanıcının sonraki somut ve güvenli adımı nedir?**
   → Bugün işlem tuşuna basmadan **`10 Aralık CPI` sonucunu beklemek**, bu arada aracı kurum hesabındaki bakiye/adet mutabakatını doğrulamak; CPI sonrası `DDOG` (`$190–$193` direnç davranışı) ile `SKHY` (`MU` bilançosu öncesi ağırlık azaltımı) kararını netleştirip yalnızca piyasa sakinleşirse tek bir defansif elektrik hissesiyle (`LNT` / `XEL`) portföyün `%100 Tech` bağımlılığını kırmaktır `[INFERENCE]` `[OWNER_DECISION_REQUIRED]`.

---

## BÖLÜM 12 — EKSİK VERİLER VE SONRAKİ KONTROL NOKTALARI

### 12.1 Eksik Veriler Matrisi (`MISSING_DATA`)

| Eksik Veri | Etkilediği Karar | Kritik Seviye |
|---|---|---|
| **Midas `₺93,768.80` vs `~₺109,003` Farkı & Kesin Lot Adetleri** | `Equity`, `R_unit`, `Clearing Rule` (kesirli vs tam lot satış izni) | **KRİTİK (`P0`)** |
| **ARFEZ Deterministik Motor Çıktıları (`ENGINE_OUTPUT_NOT_PROVIDED`)** | Resmi `Al_Score`, `Exit_Risk_Score`, `Chandelier Stop`, `Profit Floor` | **KRİTİK (`P0`)** |
| **ASELSAN Kesin Maliyet & Adet Bilgisi** | Toplam portföy risk bütçesi ve TRY ağırlığı | **ORTA (`P1`)** |
| **`SKHY` ADR vs KRX `000660` Tarihçe & Likidite Verisi (`ADV_20` / `252d`)** | `76.7.1` tam evren uygunluğu ve likidite slipaj hesabı | **YÜKSEK (`P1`)** |
| **`AK-01 .. AK-10` Patron / Risk Komitesi Kararları** | Canlı otomasyon, `crowding` sabiti, cooldown süresi, gate kalite formülü | **YÖNETİŞİM (`OWNER_DECISION_REQUIRED`)** |

### 12.2 Sonraki Zorunlu Kontrol Noktaları (Takvim)

1. **`2026-12-10, 08:30 ET` (`16:30 TRT`) — ABD Kasım 2026 CPI Yayını:** Çekirdek CPI (`beklenti %2.9 YoY / +%0.2 MoM`) sürprizi `TRANSITION → RISK_OFF` veya `TRANSITION → NEUTRAL` geçişini belirleyecek ana tetiktir `[PRIMARY_SOURCE]`.
2. **`2026-12-10` ABD Kapanışı — `DDOG` & `LNT/XEL` Kontrolü:** `DDOG`'nin `$190–$193` (`200-SMA`) bandındaki tepkisi ve `US10Y`'nin `%5.0` altındaki kalıcılığı izlenir.
3. **`2026-12-15` Civarı — `ETR` Louisiana `LPSC` Düzenleyici Oylaması & Dava Sonucu:** `ETR` için `WATCHLIST → CONDITIONAL_BUY` veya `RED` kararını belirler `[PRIMARY_SOURCE]`.
4. **`2026-12-17, 16:30 ET` — Micron (`MU`) Q1 FY27 Bilançosu:** `MU` alım kilidi ve mevcut `SKHY` HBM/bellek pozisyonu üzerindeki çapraz etki kontrol edilir `[PRIMARY_SOURCE]`.

---
*ARFEZ AI v7.0 — `A0_GOOGLEAI_FINAL_PORTFOLIO_SYNTHESIS` Rapor Sonu. Hiçbir dosya/kod/parametre değiştirilmemiştir; tüm işlem kararları kullanıcı onayına (`OWNER_DECISION_REQUIRED`) tabidir.*
