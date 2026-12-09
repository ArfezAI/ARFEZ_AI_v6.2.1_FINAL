# ARFEZ AI v7.0 — DERİN PORTFÖY ANALİZİ, AL/SAT KARARLARI VE SERMAYE DEĞERLENDİRMESİ

**Rapor Tarihi / Veri Kesimi:** 09.12.2026 (TR 18:05 referans portföy ve izleme listesi fiyatları; ABD kapanış/piyasa bağlamı 07–08.12.2026)  
**Birincil Bağlayıcı Kaynak:** `ARFEZ_AI_v7.0.md` (KISIM VI — Bölüm 74–87, `EK-F`, `EK-J`..`EK-O`)  
**İkincil Teknik Doğrulama Kaynağı:** `ARFEZ_AI_v7.0_SON_TEKNIK_EKSIKLER_KAPATMA_RAPORU.md`  
**Analiz Yaklaşımı:** Katı İki Katmanlı Karar Ayrımı (**ARFEZ Kanonik Kararı** vs. **Bağımsız Analist Değerlendirmesi**)

---

## 0. YÖNETİŞİM, AKTİF KİLİTLER VE MAKRO REJİM ÇERÇEVESİ

### 0.1. Aktif Güvenlik Kilitleri ve Çalışma Durumu (`Bölüm 74`, `76.11.0`, `EK-F`, Teknik Rapor Bölüm 7)

`ARFEZ_AI_v7.0.md` ve `ARFEZ_AI_v7.0_SON_TEKNIK_EKSIKLER_KAPATMA_RAPORU.md` uyarınca sistem **Faz-1 Çekirdek Kâr Koruma** modundadır ve canlı otomatik icra kapalıdır:

| Kilit / Bayrak | Kanonik Değer | Portföy ve Karar Etkisi |
|---|---|---|
| `LIVE_EXECUTION_ALLOWED` | `false` | Sistem broker emri göndermez; tüm kararlar `MANUAL_PORTFOLIO` / öneri düzeyindedir. |
| `AUTO_EXECUTE_DEFAULT` | `false` | Otomatik alım/satım kapalıdır; kullanıcı onayı zorunludur. |
| `PHASE_1_CORE_ONLY` | `true` | Yalnızca Faz-1 çekirdek katman (`PortfolioStateStore`, Chandelier Exit, Profit Floor, kademeli TRIM, Cooldown) aktiftir. |
| `ENABLE_PYRAMIDING` | `false` | Açık kârdaki veya mevcut pozisyona ekleme yapılamaz (`AL == BUY_CANDIDATE` → `HOLD / PYRAMIDING_DISABLED_PHASE_1`, `Bölüm 77 Adım 13`). |
| `ENABLE_ASYMMETRIC_TPSL` | `false` | Dinamik fitil/spread tamponu (`Stop_struct`), `TP_offset`, `FRONT_RUN_TP_TRIM` ve `Intraday Collar` kapalıdır; klasik `Stop_active = max(Stop_AL, CE_SAT, PF_SAT)` geçerlidir (`76.11.0`, `79.1`). |
| `ENABLE_CAPITAL_ROTATION` | `false` | `U_i / U_j` + `tc_util` + `net_ret_adv` otomatik rotasyon motoru pasiftir; serbest nakit kanonik olarak `CASH_DEFAULT = T-BILL_4W` kabul edilir (`76.11.5`, `86`). |
| `ENABLE_S_VOLUME_INST` | `false` | 20G Dağıtım Günü / Climax Top alt motoru kapalıdır; ağırlığı teknik motorlara dağıtılır. |
| `ENABLE_S_VALUATION` | `false` | PIT 5Y MAD Z-Skor değerleme alt motoru kapalıdır; ağırlığı teknik motorlara dağıtılır. |
| **Yazılım / Runtime Gerçeği** | `RUNTIME_UNVERIFIED` | Gerçek `arfez/` Python paketi, `0` çalıştırılmış pytest, canlı ML `P10/P50/P90` forecast ve broker/XBRL akışı bu ortamda yoktur. Bu nedenle **ARFEZ Kanonik Katmanı**, aktif kural/filtre ve eldeki piyasa verisiyle hesaplanabilen `Exit_Risk_Score` / evren kapıları üzerinden çalışır; eksik ML tahminleri için sahte sayı üretilmez. |

### 0.2. Aktif Piyasa Rejimi (`Bölüm 38.3`, `76.11.1`, `76.11.6`)

07–08.12.2026 doğrulanan makro göstergeler:
- **S&P 500:** 07.12.2026 kapanışı `7,222.54` (`-%1.02`), 08.12.2026 kapanışı `7,257.08` (`+%0.48`) — endeks hem **50-SMA** hem **200-SMA** altındadır.
- **VIX:** 07.12 `23.26` (`+%7.34`), 08.12 `21.73` (`-%6.6`).
- **ABD 10 Yıllık Tahvil Faizi:** `~%4.99 – %5.01` (Fed toplantısı öncesi `%5.0` psikolojik eşiğinde yüksek baskı).
- **USD/TRY:** `~51.01 – 51.04 TL`.

**Kanonik Rejim Sınıflandırması:** Endeks orta/uzun vadeli ortalamaların altında ve VIX `20–25` bandında seyrederken tahvil faizi `%5.0` eşiğinde baskı oluşturduğundan aktif rejim **`TRANSITION` (Dağıtım / Geçiş Rejimi)** olarak sınıflandırılır (`VIX > 25` kalıcılaşır ve endeks düşüşü derinleşirse `RISK_OFF`'a geçer).
- **Aktif `TRANSITION` Parametreleri (`76.11.1`):** `M = 3.0` (Chandelier ATR çarpanı), `α = 0.60` (Profit Floor oranı), `trim_25 = 1.5R`, `trim_50 = 3.0R`, `trim_75 = 4.5R`, `exit = 6.0R`, `trim_score = 65`.
- **Faz-1 Normalize SAT Ağırlıkları (`SAT-W-2026-12-A`, `76.11.6`):**
  $$\text{Exit\_Risk\_Score} = 0.451613 \cdot S_{\text{Trend}} + 0.387097 \cdot S_{\text{Momentum}} + 0.161290 \cdot S_{\text{Regime}}$$
  (`S_Volume/Inst = 0`, `S_Valuation = 0`).

---

## A. YÖNETİCİ ÖZETİ

- **Portföyde En Güçlü Pozisyon:** **META (Meta Platforms)** — Mevcut 4 ABD hissesi içinde fiyat yapısı hem **50-SMA (`~$642`)** hem **200-SMA (`~$623–$639`)** üzerinde kalan tek pozisyon; `Q3 2026` gelir büyümesi `%26` (`$64.60B`), 2-for-1 hisse bölünmesi ve ajan tabanlı reklam ivmesi güçlü.
- **En Riskli Pozisyon:** **SKHY (SK hynix NASDAQ ADS)** — 10.07.2026'da listelendiği için doğrudan Nasdaq fiyat geçmişi `252` işlem gününün altındadır (`< MIN_HISTORY_DAYS`), yarı iletken beta duyarlılığı yüksektir ve **17.12.2026 seans sonrası açıklanacak MU (Micron) bilançosu** (`±%14.4` opsiyon ima edilen hareket) öncesinde doğrudan hafıza sektörü gap riskine açıktır. Ayrıca portföyün ABD hisse sepeti `%100` AI/Bulut/Yarı İletken temasında kilitlidir.
- **Azaltılması Gereken Pozisyon:** **SKHY (%50 AZALT)** — Tüm bellek/yarı iletken riskini `MU` bilançosu öncesi azaltmak ve portföydeki `%100` teknoloji/AI yoğunlaşmasını hafifletmek için mevcut `$204.12` pozisyonun yarısının (`~$102`) azaltılması önerilir.
- **Tamamen Satılması Gereken Pozisyon:** **YOK** — Mevcut pozisyonların hiçbirinde şu an `Hard Stop`, `Temel Tez Çöküşü (ROIC düşüşü + marj daralması + yüksek hacimli 50-SMA kırılımı)` veya `Exit_Risk_Score ≥ 92` tetiklenmemiştir. (`GOOGL` izleme/sıkı stop altındadır; `ASELS` BIST kapsam dışı ve lot/maliyet eksikliği nedeniyle `VERİ YETERSİZ` + Analist `TUT`).
- **En Güçlü Yeni AL Adayı (`BUGÜN AL`):** **YOK** — `TRANSITION` rejiminde (`S&P 500 < 50/200-SMA`, `US10Y ~%5.0`) hem ARFEZ'in ML `P50/P10` katmanı runtime'da doğrulanmamış olduğundan hem de Core Evren'deki en sağlam adaylar `09.12.2026 TR 18:05` fiyatlarıyla kısa vadeli direnç/50-SMA altında kaldığından veya bilanço/dönüştürülebilir tahvil sindirme sürecinde bulunduğundan bugün agresif piyasa emriyle giriş avantajlı değildir.
- **Yakın AL Adayı (`KOŞULLU AL` #1):** **LNT (Alliant Energy — NASDAQ / S&P 500)** — Regüle elektrik/altyapı savunması + `3.4 GW` veri merkezi yük büyümesi, `Q3 2026` EPS `$1.52` (`+%16` sürpriz), `$15.9B` yatırım planı ve düşük volatilite; `09.12` fiyatı `$72.27` ile `$72.70` üzeri tutunma veya `$71.00–$72.00` desteğinde teyit sonrası `#1` adaydır.
- **En İyi Risk/Getiri Fırsatı:** **LNT** (savunmacı portföy diversifikasyonu + veri merkezi elektrik talebi açısından `#1`), ardından **ETR** (`50-SMA ~$105.05` üzerinde güçlenme koşuluyla) ve **TTMI** (AI veri merkezi + savunma PCB talebi, `Q3` `$1.2B` satış rekoru, `50-SMA ~$63.69` geri kazanımında `2.4x+` R/R).
- **Nakit İçin Karar (`$623.72` USD + `₺14.26` TL):** **Ağırlıklı Nakit Koruma (`T-BILL_4W` / likit USD park) + Yalnızca Tetikleyici Gelirse Tek Parça Kademeli Alım (`$105–$145`)** — Nakdin tamamı kesinlikle tek seferde harcanmamalı; `$480–$520` (`+%102` olası SKHY azaltımıyla `~$580–$620`) Fed ve `MU` bilançosu sonrasına tampon olarak saklanmalıdır.

---

## B. MEVCUT PORTFÖY KARAR TABLOSU

> **Toplam Portföy (`09.12.2026 TR 18:05`):** `₺93.768,80` (`+₺1.164,33 / +%1,26`) | **USD Nakit:** `$623,72` | **TL Nakit:** `₺14,26` | **ABD Hisseleri Toplam:** `$959,55` (`+$24,37 / +%2,61`) | **USD/TRY (`08.12`):** `~51,04 TL` (`$959.55 + $623.72 = $1,583.27 ≈ ₺80,810`; kalan `~₺12,958` `ASELS` + `₺14.26` TL nakit uyumu — `ASELS` net lot ve ortalama maliyet ekranda eksik olduğu için kesin adet türetilmez).

| Öncelik | Sembol | Günlük | Haftalık | ARFEZ Kanonik Kararı | Bağımsız Analist Kararı | Stop / Hedef | Gerekçe |
|---|---|---|---|---|---|---|---|
| **1 (En Acil)** | **SKHY** | AL (Tepki) | BEKLE / ZAYIF | **WATCH / YENİ ALIM YASAĞI** (`<252g` tarihçe, `ENABLE_PYRAMIDING=false`) | **AZALT (%50) + KALANA SIKI STOP** | Stop: `$121.98` \| Kâr Koruma: `$130.08` \| H1: `$136.50`, H2: `$145.00` | `Jul 10, 2026` Nasdaq ADS (`<252g`); `17.12 MU` bilançosu (`±%14.4` risk) öncesi `%100` AI/semi yoğunlaşmasını düşürmek için kârda (`$204.12` / ort. `$127.52`? birim vs toplam teyidi aşağıda) iken yarı azaltım rasyonel. |
| **2** | **GOOGL** | BEKLE / ZAYIF | BEKLE / DÜŞÜŞ | **WATCH** (`Exit_Risk_Score ~58`, stop %20 sıkılaştırma; `ENABLE_PYRAMIDING=false`) | **TUT (SIKI STOP İLE)** | Stop: `$279.50` \| Kâr Koruma: `$288.50` \| H1: `$312.00`, H2: `$335.00` | Q3 Cloud `+%100` (`$30.7B`) güçlü ama Q3 CapEx `$51.35B` nedeniyle FCF `-$9.06B` ve SpaceX kaynaklı `$8.22B` zarar hisseyi `~$408` zirvesinden `$286.93` bandına çekti; `$279.50` altı kalıcılık trend bozulmasını derinleştirir. |
| **3** | **DDOG** | TUT (Aşırı Alım Yakını) | BEKLE / YATAY | **HOLD / WATCH** (`PYRAMIDING_DISABLED_PHASE_1`, `ATR` geniş) | **TUT (YENİ EKLEME YOK)** | Stop: `$178.50` \| Kâr Koruma: `$193.11` (`P_entry×1.02`) \| H1: `$198.00`, H2: `$212.00` | 09.12'de `+$20.40 (+%8.41)` sıçrama ile `$263.19` değere ulaştı (fiyat `~$186–$193` bandı, `~1.40` pay); Q3 gelir `+%35` iyi ancak rehberlik yatay ve sıçrama sonrası R/R daraldı. |
| **4** | **META** | TUT | TUT / OLUMLU | **HOLD** (`PYRAMIDING_DISABLED_PHASE_1`, `Stop` aktif) | **TUT (EN GÜÇLÜ ÇEKİRDEK)** | Stop: `$620.00` \| Kâr Koruma: `$628.00` \| H1: `$677.00`, H2: `$710.00` | `$659.80` **hisse başı birim maliyettir** (`$205.30 / $659.80 ≈ 0.311` kesirli pay); `50-SMA (~$642)` ve `200-SMA (~$623)` üstünde kalan tek ABD pozisyonu. |
| **5** | **ASELS** | VERİ YETERSİZ | VERİ YETERSİZ | **ARFEZ KAPSAM DIŞI** (`Bölüm 76.10 BIST Faz-2 Pasif`) + **VERİ YETERSİZ** | **TUT (Maliyet/Lot Eksikliği Kayıtlı)** | Eksik veri nedeniyle pozisyon bazlı stop hesaplanamaz; hisse desteği `₺318–₺320`, direnç `₺343–₺350` | 9A26 ciro `₺151.5B (+%28 reel)`, net kâr `₺26.47B (+%75)`, backlog `$30.7B` çok güçlü; fiyat `₺330–335` konsolidasyonunda. Zarar (`-₺1.716,23 / -%11,71`) tek başına satış gerekçesi değildir. |

---

### B.1. Mevcut Pozisyonların 12 Zorunlu Soruya Göre Derin Analizi (`Bölüm 9` Şartı)

#### 1) GOOGL — Alphabet Inc. (NASDAQ, S&P 500 | CIK: `0001652044`)
- **Portföy Verisi (`09.12.2026`):** Güncel değer `$286.93` (~1 tam pay), Ortalama Maliyet `$284.32`, Günlük Değişim `-$3.46 (-%1.19)`. Açık K/Z: `+$2.61 (+%0.92)`.
1. **Günlük Sinyal:** **BEKLE / NÖTR-ZAYIF** (Fiyat `$286.93`, 20-EMA civarında tutunmaya çalışsa da kısa vadeli momentum negatif/yatay).
2. **Haftalık Sinyal:** **BEKLE / DÜŞÜŞ TRENDİ DÜZELTMESİ** (2026 zirvesi `>$408` sonrası alçalan tepeler; fiyat 50-SMA `~$311–313` ve 200-SMA `~$335` altında).
3. **Teknik Trend:** Ana düşüş/sindirme trendi; günlük RSI `~40–52` nötr-zayıf bantta, MACD sıfır çizgisi altında toparlanma teyidi vermedi.
4. **Temel Görünüm:** Çift yönlü. `Q3 2026` geliri `$127.58B (+%24.7 YoY)` ve Google Cloud `+$100%+` sıçrayışla `$30.7B`'ye ulaştı; ancak GAAP EPS `$2.12` (`~$2.99` beklenti altı; `$8.22B` SpaceX/yatırım değer düşüşü) ve `$51.35B` çeyreklik CapEx nedeniyle **FCF `-$9.06B` negatife döndü**.
5. **Son Haberlerin Etkisi:** Q3 sonrası dev CapEx faturası ve yatırım zararı piyasanın "AI yatırımı kısa vadede serbest nakit akışını yiyor" endişesini fiyatladı; antitröst/regülasyon başlıkları iskonto yaratmaya devam ediyor.
6. **Makro ve Sektör Etkisi:** `%5.0` ABD 10Y faizi uzun vadeli nakit akışı iskontosunu artırırken negatif FCF dönemindeki mega-cap'leri baskılıyor.
7. **Karar:** **ARFEZ Kanonik:** `WATCH` (`Exit_Risk_Score ~58`, `50 ≤ Score < 65` bandı → `M` çarpanı `%20` daraltılır) + `PYRAMIDING_DISABLED_PHASE_1`. **Bağımsız Analist:** **TUT (Sıkı Stop Altında)**.
8. **Yeni Alım:** **HAYIR (`BEKLE`)** — Hem `ENABLE_PYRAMIDING=false` hem fiyat `50/200-SMA` altında; ortalama düşürme yapılmaz.
9. **Zarar Stopu:** **`$279.50`** (Son dip ve ~1.5× kısa vadeli ATR altı; `ARFEZ klasik max(Stop_ATR, Stop_struct)` yaklaşımıyla uyumlu sıkı koruma).
10. **Kâr Koruma Seviyesi:** Şu an açık kâr yalnızca `+%0.92` (`< 1.0R`), bu nedenle `Profit Floor` (`1.0R → P_entry × 1.02 = $290.01`) henüz tetiklenmemiştir; `$295` üzeri tutunmada `$290.01` breakeven+2% kilidi aktifleşir.
11. **İlk ve İkinci Hedef:** H1: **`$312.00`** (`50-SMA` bölgesi, `+%8.7`), H2: **`$335.00`** (`200-SMA` bölgesi, `+%16.8`).
12. **Kararı Değiştirecek Koşullar:** `$279.50` altında günlük kapanış (`EXIT` / tam çıkış); yukarıda ise `$313` (`50-SMA`) hacimli kırılımıyla `WATCH` statüsünden `HOLD`'a dönüş.

#### 2) DDOG — Datadog, Inc. (NASDAQ, S&P 500 | CIK: `0001561550`)
- **Portföy Verisi (`09.12.2026`):** Güncel değer `$263.19`, Ortalama Maliyet `$189.32` (hisse başı maliyet; `09.12` `+$20.40 / +%8.41` günlük artış → pozisyon büyüklüğü `~$263.19` üzerinden yaklaşık `~1.39–1.42` kesirli pay, hisse fiyatı `~$186–$190` bandında), toplam portföy K/Z hisse başı fiyat seviyesine göre başa baş/hafif artı-eksi bandındadır *(eksik kesin lot ve toplam maliyet dökümü broker ekstresi olmadan tekil doğrulamaya açıktır)*.
1. **Günlük Sinyal:** **TUT (Aşırı Alım Yakını — Yeni Giriş İçin Pahalı)** (`+%8.41` tek günlük sıçrama sonrası RSI `~61–72` üst banda yaklaştı).
2. **Haftalık Sinyal:** **BEKLE / YATAY TOPARLANMA** (`200-SMA ~$189.92` direnci civarında test).
3. **Teknik Trend:** Kısa vadeli güçlü tepki (`> 50-SMA ~$179.89`), orta vadede `~$190–$195` (`200-SMA` ve önceki direnç) bölgesinde karar aşamasında.
4. **Temel Görünüm:** `Q3 2026` geliri `$1.20B (+%35 YoY)` ve Non-GAAP EPS `$0.81` (`~$0.55` beklenti üstü), `850+` AI müşterisi ile operasyonel kalite çok güçlü; ancak yönetimin Q4 için yataya yakın ardışık büyüme rehberliği değerlemeyi hassas tutuyor.
5. **Son Haberlerin Etkisi:** Q3 sonrası ilk baskı sindirildikten sonra `09.12`'de güçlü yazılım tepkisi geldi (`+%8.41`); sürdürülebilirlik için `200-SMA` üstü kapanışlar gerekiyor.
6. **Makro ve Sektör Etkisi:** Yüksek çarpanlı SaaS/observability hissesi olarak `US10Y %5.0` altında faiz oynaklığına duyarlı; yazılım bütçeleri yapay zekâ izleme harcamalarından destek alıyor.
7. **Karar:** **ARFEZ Kanonik:** `HOLD` (`PYRAMIDING_DISABLED_PHASE_1`). **Bağımsız Analist:** **TUT (Kâr/Maliyet Yakınında Sıkı Takip)**.
8. **Yeni Alım:** **HAYIR (`BEKLE`)** — `+%8.41`'lik yeşil mumun üstüne alım yapılmaz (`Chasing` yasağı); `ENABLE_PYRAMIDING=false`.
9. **Zarar Stopu:** **`$178.50`** (`50-SMA ~$179.89` altı teyitli kırılım).
10. **Kâr Koruma Seviyesi:** Giriş `$189.32` kabulüyle `BREAKEVEN + %2` katmanı = **`$193.11`** (`1.0R` kâr sonrası aktifleşir; bugün tam sınırda).
11. **İlk ve İkinci Hedef:** H1: **`$198.00`** (`200-SMA` üstü ilk direnç), H2: **`$212.00`**.
12. **Kararı Değiştirecek Koşullar:** Günlük `$178.50` altı kapanış → `EXIT`; `$195+` bölgede hacimli dağılım mumu (`Z_price > 2.5`) → `TRIM_25` (kısmi realizasyon).

#### 3) META — Meta Platforms, Inc. (NASDAQ, S&P 500 | CIK: `0001326801`)
- **Birim Maliyet Doğrulaması (`Bölüm 9` Zorunlu Kontrolü):** Kullanıcının pozisyon değeri **`$205.30`**, "Ortalama Maliyet" alanı **`$659.80`**'dir. `META` hissesinin güncel piyasa fiyatı **`$640–$665`** bandında olduğundan **`$659.80` kesinlikle toplam maliyet değil, hisse başı birim maliyettir** (`$205.30 / $659.80 ≈ 0.311` adet kesirli hisse; açık K/Z neredeyse başa baş `~-%0.6` civarı). Doğrudan `$205.30` ile `$659.80` kıyaslanıp "yüzde 69 zararda" hatası YAPILMAMALIDIR.
1. **Günlük Sinyal:** **TUT / OLUMLU** (`+$2.86 / +%1.41` yükseliş; RSI `~63.1` alıcı bölgesinde).
2. **Haftalık Sinyal:** **TUT / YÜKSELİŞ TRENDİ** (`50-SMA ~$642` ve `200-SMA ~$623–$639` üzerinde güçlü duruş).
3. **Teknik Trend:** Portföydeki tek net yükselen/sağlam ana trend yapısı; kısa vadeli direnç `$671–$677` bandında.
4. **Temel Görünüm:** `Q3 2026` gelir `$64.60B (+%26 YoY)`, düzeltilmiş EPS `$7.40` (GAAP `$3.83`, `$9.89B` tek seferlik eyalet başsavcılıkları uzlaşma cezası nedeniyle düştü). Reklam gösterim ve fiyatlaması + Muse ajan AI entegrasyonu çok güçlü; ancak `2026` tam yıl `$135B–$145B` CapEx rehberliği nakit akışı üzerinde baskı kuruyor.
5. **Son Haberlerin Etkisi:** 2-for-1 hisse bölünmesi ve oy hakkı olmayan Class C hisse planı + yasal uzlaşma belirsizliğinin temizlenmesi hisseye destek verdi.
6. **Makro ve Sektör Etkisi:** Dijital reklam döngüsü dayanıklı; dev AI CapEx harcaması faiz `%5` ortamında yakından izleniyor ancak reklam nakit üretimi bunu büyük ölçüde finanse ediyor.
7. **Karar:** **ARFEZ Kanonik:** `HOLD` (`PYRAMIDING_DISABLED_PHASE_1`). **Bağımsız Analist:** **TUT (Ana Çekirdek Pozisyon)**.
8. **Yeni Alım:** **HAYIR (`BEKLE`)** — `ENABLE_PYRAMIDING=false` ve `$671–$677` direncine yakın.
9. **Zarar Stopu:** **`$620.00`** (`200-SMA` altı yapısal bozulma eşiği).
10. **Kâr Koruma Seviyesi:** Birim maliyet `$659.80` olduğundan `P_entry × 1.02 = $673.00` (1.0R kâr sonrası aktifleşecek `Breakeven + %2` kilidi; `50-SMA ~$642` altında sıkı uyarı).
11. **İlk ve İkinci Hedef:** H1: **`$677.00`** (yakın tepe direnci), H2: **`$710.00`**.
12. **Kararı Değiştirecek Koşullar:** `$620.00` altı kapanış (`EXIT`); `$677` direncinde yüksek hacimli reddedilme veya CapEx rehberliğinde yeni keskin artış + marj daralması (`TRIM_25` değerlendirmesi).

#### 4) SKHY — SK hynix Inc. (NASDAQ Global Select ADS | CIK: `0002120882`)
- **Enstrüman / Sembol Doğrulaması (`Bölüm 9` Zorunlu Kontrolü):** `SKHY`, Güney Koreli bellek/HBM devi **SK hynix Inc.**'in **10 Temmuz 2026** tarihinde Nasdaq Global Select Market'te işlem görmeye başlayan **ADR/ADS** enstrümanıdır (`SEC CIK 0002120882`, güncel fiyat `~$130–$132`). Portföyde güncel değer `$204.12`, Ortalama Maliyet `$127.52` (birim ADS maliyeti; `~1.55–1.60` ADS pay, açık K/Z `~+%2–3` civarı), günlük değişim `+$4.56 (+%2.29)`.
1. **Günlük Sinyal:** **AL (Kısa Vadeli Tepki)** ancak direnç/bilanço riski altında kırılgan.
2. **Haftalık Sinyal:** **BEKLE / YATAY-ZAYIF** (Kısa işlem geçmişi `< 252` gün; fiyat orta vadeli ortalamalar civarında dalgalı).
3. **Teknik Trend:** Yüksek betalı yatay/dalgalı yapı; son 2 ayda keskin savrulmalar mevcut.
4. **Temel Görünüm:** Olağanüstü dönem içi finansal patlama — `Q3 2026` geliri `104.62 trilyon KRW (+%328 YoY)`, faaliyet kârı `83.33 trilyon KRW` (**%80 faaliyet marjı!**), trailing P/E `~7.3x` civarı ucuz görünüyor; ancak bellek döngüsünün zirve marj fiyatlaması riski var. `~100T KRW` hissedar iade programı açıklandı.
5. **Son Haberlerin Etkisi:** HBM3E ve HBM4 sevkiyatları çok güçlü; ancak **17 Aralık 2026** tarihinde rakip **Micron (MU)** bilanço açıklayacak (opsiyon piyasası `±%14.4` hareket fiyatlıyor) ve bu durum `SKHY` için doğrudan semptomatik gap riski yaratıyor.
6. **Makro ve Sektör Etkisi:** ABD–Çin ihracat kısıtlamaları, tarife belirsizliği, `%5` tahvil faizi ve yarı iletken döngüsel kâr realizasyonu riskleri yüksek.
7. **Karar:** **ARFEZ Kanonik:** `WATCH / YENİ ALIM KAPALI` (`<252` gün Nasdaq tarihçesi nedeniyle Core Evren kapısından geçemez; açık pozisyon `SAT` motorunda izlenir). **Bağımsız Analist:** **AZALT (%50 — `~$102` satış, kalan `%50` `MU` bilançosu öncesi sıkı stopla tutulur)**.
8. **Yeni Alım:** **KESİNLİKLE HAYIR** (`<252g` kuralı + portföyün `%100` teknoloji/AI yoğunlaşması + `MU` bilançosu yaklaşımı).
9. **Zarar Stopu:** **`$121.98`** (Güncel `~$128–$130` maliyet/fiyat altı yakın yapısal destek ve ~1.5× ATR sınırı; `MU` bilançosu öncesi gap riskine karşı gevşetilmemeli).
10. **Kâr Koruma Seviyesi:** Kısmi satıştan kalan `%50` için `$130.08` (`$127.52 × 1.02` Breakeven+%2 katmanı; fiyat `1.0R` kâr üstünde tutunduğunda).
11. **İlk ve İkinci Hedef:** H1: **`$136.50`**, H2: **`$145.00`**.
12. **Kararı Değiştirecek Koşullar:** `17.12 MU` bilançosunun güçlü HBM rehberliğiyle pozitif tepki vermesi ve `SKHY`'nin `$136.50` üstünde hacimli kırılım yapması halinde kalan `%50` korunur; `$121.98` kırılırsa tam `EXIT`.

#### 5) ASELS — ASELSAN Elektronik Sanayi ve Ticaret A.Ş. (BIST: `ASELS.IS`)
- **Eksik Veri Bildirimi (`Bölüm 9`):** Veri setinde yalnızca toplam zarar `-₺1.716,23 (-%11,71)` görünmektedir (bu veriden ima edilen maliyet kabaca `~₺14,656`, güncel değer `~₺12,940`, yaklaşık `~38–39` lot düzeyinde olsa da **gerçek lot, kesin güncel değer ve ortalama maliyet ekranda verilmediği için hiçbir varsayım kesin pozisyon adedi olarak kabul edilmez**).
1. **Günlük Sinyal:** **BEKLE / NÖTR** (Aralık ilk haftasında `₺330–₺335` dar bandında konsolidasyon).
2. **Haftalık Sinyal:** **BEKLE / YATAY DÜZELTME** (Kasım zirvelerinden sonra orta vadeli ortalamalar çevresinde denge arayışı).
3. **Teknik Trend:** Kısa-orta vadeli yatay/düzeltme eğilimi; RSI nötr bantta (`~45–57`).
4. **Temel Görünüm:** Çok güçlü — `9A 2026` ciro reel **`+%28` artışla `₺151.5 milyar`**, esas faaliyet kârı `₺39.3 milyar`, net kâr **`+%75` artışla `₺26.47 milyar`**. Bakiye siparişler (backlog) tarihte ilk kez `$30 milyar` sınırını aşarak **`$30.7 milyar`** rekoruna ulaştı (`Book-to-Bill ≈ 4.4x` yüksek görünürlük).
5. **Son Haberlerin Etkisi:** İhracat sözleşmeleri ve kapasite yatırımları hızla artıyor; şirket kaynaklı olumsuz temel haber yok, fiyatlama daha çok BIST genel likiditesi ve enflasyon muhasebesi/faiz ortamına bağlı.
6. **Makro ve Sektör Etkisi:** TL `~51.04` düzeyinde seyrederken `ASELS`'in döviz bazlı `$30.7B` sipariş defteri doğal kur koruması sağlıyor; ancak Türkiye yüksek faiz ortamı BIST çarpanlarını baskılıyor.
7. **Karar:** **ARFEZ Kanonik:** `ARFEZ KAPSAM DIŞI` (`Bölüm 76.10` BIST Faz-2 pasif) + `VERİ YETERSİZ` (lot/maliyet eksik). **Bağımsız Analist:** **TUT** (Zarar etmesi tek başına satış nedeni değildir; temel tez sağlam).
8. **Yeni Alım:** **HAYIR (`BEKLE`)** — Hem ARFEZ Faz-1 dışında hem de `₺343+` orta vadeli direnç kırılımı görülmeden ek sermaye bağlanmamalı.
9. **Zarar Stopu:** *Pozisyon bazlı stop hesaplanamaz (kesin maliyet ve lot eksik).* Hisse fiyat yapısı bazında teknik koruma bölgesi **`₺318.00 – ₺320.00`** altıdır.
10. **Kâr Koruma Seviyesi:** *Hesaplanamaz (ortalama maliyet eksik + pozisyon `-%11.71` zararda).*
11. **İlk ve İkinci Hedef:** H1: **`₺350.00`**, H2: **`₺375.00`**.
12. **Kararı Değiştirecek Koşullar:** Lot/maliyet verisi sağlandığında kesin risk hesabının güncellenmesi; teknikte `₺318` altı hacimli kırılımda bağımsız risk azaltımı; yukarıda `₺345+` hacimli kırılımda güçlenme.

---

## C. YENİ ALIM ADAYLARI SIRALAMASI (`Bölüm 14.C`)

> **ARFEZ Kanonik Kural Notu:** `PHASE_1_CORE_ONLY = true` ve `RUNTIME_UNVERIFIED` nedeniyle ARFEZ bugün otomatik `BUGÜN AL` üretmez (Core Evren kapıları çalışır ancak `ML_P50/P10` kalibrasyonu yoktur). Aşağıdaki sıralama, **ARFEZ Core Evren kapılarını (`NASDAQ` veya `S&P 500`, `≥ $5`, `≥ $20M ADV`, `≥ 252g`) geçen** ve Bağımsız Analist değerlendirmesine göre en yüksek risk-ayarlı giriş kalitesi sunan adaylardır. *(Not: `ITT` temel olarak çok güçlü olsa da **NYSE / S&P MidCap 400** olduğu için S&P 500 kapısı nedeniyle ARFEZ Core Evren dışındadır ve Bölüm F/D notunda ayrıca açıklanmıştır.)*

| Sıra | Sembol | Karar | Güncel Fiyat (09.12 TR 18:05) | Giriş Aralığı ($) | Stop ($) | Hedef (H1 / H2 $) | Risk/Getiri | Güven |
|---:|---|---|---:|---:|---:|---:|---|---|
| **1** | **LNT** *(NASDAQ, S&P 500)* | **KOŞULLU AL** | `72.27` | `71.00 – 72.75` *(dönüş teyidi ile)* | `69.50` | `76.50 / 80.50` | `~1.8x – 2.9x` | **Yüksek** |
| **2** | **ETR** *(NYSE, S&P 500)* | **KOŞULLU AL** | `106.33` | `105.10 – 107.20` *(50-SMA üstü tutunma)* | `102.50` | `112.50 / 117.00` | `~1.7x – 2.8x` | **Orta-Yüksek** |
| **3** | **AEE** *(NYSE, S&P 500)* | **KOŞULLU AL** | `111.31` | `111.50 – 113.40` *(kırılım/tutunma)* | `107.80` | `118.00 / 124.00` | `~1.8x – 3.1x` | **Orta-Yüksek** |
| **4** | **TTMI** *(NASDAQ)* | **KOŞULLU AL** | `63.24` | `61.50 – 64.20` *(50-SMA `~63.69` geri kazanımı)* | `58.90` | `69.50 / 74.50` | `~1.6x – 2.6x` | **Orta** |
| **5** | **XEL** *(NASDAQ, S&P 500)* | **KOŞULLU AL** | `79.20` | `79.80 – 81.00` *(tahvil arzı sindirme sonrası)* | `76.50` | `85.00 / 89.00` | `~1.6x – 2.7x` | **Orta** |

*(Portföy Çeşitlendirme Kuralı: `#1, #2, #3, #5` aynı "Regüle Elektrik / Utility" sektöründedir; bunlardan **en fazla 1 tanesi** — tercihen `#1 LNT` — seçilmelidir. `#4 TTMI` teknoloji/savunma PCB olduğu için `SKHY` azaltımı yapılmadan alınırsa AI/donanım yoğunlaşmasını artırır.)*

---

## D. İLK 5 ADAYIN DERİN ANALİZİ (`Bölüm 14.D` — 10 Zorunlu Alt Başlık)

### Aday #1: LNT — Alliant Energy Corporation (NASDAQ, S&P 500)
1. **Şirketin Yatırım Hikâyesi:** Midwest bölgesinde regüle elektrik ve doğal gaz dağıtımı yapan, yapay zekâ veri merkezlerinin yarattığı dev elektrik bağlantı talebinden doğrudan faydalanan öngörülebilir gelirli altyapı şirketi.
2. **Teknik Görünüm:** `09.12` fiyatı `$72.27` (`07.12` kapanışı `$73.27`'den hafif geri çekilme). Fiyat `50-SMA` çevresinde yatay-savunmacı konsolidasyon içinde; `14g RSI ~45–55` nötr bölgede. Aşırı uzamış değil, taban oluşumu temiz.
3. **Temel Görünüm:** `Q3 2026` GAAP EPS **`$1.52`** (geçen yıl `$1.09`, beklentiyi `~%16` aştı). `2026` ongoing EPS rehberliği `$3.41–$3.46` üst banda daraltıldı; `2027` ilk rehberliği `$3.63–$3.73`. 4 yıllık CapEx tahmini `%19` artırılarak **`$15.9 milyar`**a çıkarıldı.
4. **Haber ve Katalizörler:** Sözleşmeli veri merkezi yükünün **`3.4 GW`** üzerine çıkması (`Q3` bildirimi) çok yıllık rate-base büyümesini güvence altına aldı; düzenli temettü profili destekleyici.
5. **Sektör ve Makro Görünüm:** `%5.0` ABD 10Y tahvil faizi utility sektörüne kısa vadeli baskı yapsa da `TRANSITION` rejiminde portföyün `%100` teknoloji riskini dengeleyecek en kaliteli savunmacı kalkan.
6. **Giriş Fırsatı:** `$72.27` fiyatta hemen atlamak yerine **`$72.70` üzeri günlük tutunma** veya **`$71.00–$71.80` destek testi sonrası dönüş mumu** beklenmeli (Giriş aralığı: `$71.00–$72.75`, İdeal: `$71.50` veya `$72.80` teyit).
7. **Zarar Stopu ve Hedefler:** Zarar Stopu: **`$69.50`** (yapısal taban altı; klasik ARFEZ `1.5–2.0×ATR` uyumlu). Hedef 1: **`$76.50`** (`+%5.9`), Hedef 2: **`$80.50`** (`+%11.4`).
8. **Risk/Getiri:** `$72.00` giriş / `$69.50` stop (`$2.50` risk) ile H1'de **`1.8x`**, H2'de **`3.4x`** net R/R.
9. **Rakiplerine Göre Avantajı:** `XEL` gibi yeni `$2.2B` dönüştürülebilir tahvil sulanma baskısı yaşamıyor; `ETR` ve `AEE`'ye kıyasla hisse birim fiyatı (`$72.27`) `$623.72` nakitli küçük portföyde daha dengeli ağırlık (`~%4.6` tek pay veya `~%9.1` 2 pay) kurulmasına izin veriyor.
10. **AL Kararının Geçersiz Olacağı Durum:** `$69.50` altında hacimli kırılım veya ABD 10Y tahvil faizinin `%5.25+` üzerine sert sıçrayıp tüm utility'leri satması.

### Aday #2: ETR — Entergy Corporation (NYSE, S&P 500)
1. **Şirketin Yatırım Hikâyesi:** ABD Körfez Kıyısı'nda (Louisiana, Texas, Arkansas) ağır sanayi, LNG ve hiper-ölçekli veri merkezi elektrik altyapısının ana sağlayıcısı.
2. **Teknik Görünüm:** `09.12` fiyatı `$106.33` (`07.12` `$107.33`'ten hafif geri çekilme). `50-SMA ~$105.05`'in hemen üzerinde, `RSI ~49` nötr dengede. Haftalık trend orta vadede yapıcı.
3. **Temel Görünüm:** `Q3 2026` düzeltilmiş EPS **`$1.98` (`+%29.4 YoY`)**, gelir **`$4.37 milyar` (`+%14.5 YoY`)** ile beklentileri aştı; tam yıl 2026 rehberliği tabanı `$4.35–$4.45`'e yükseltildi. Temettü `%6` artışla `$0.68`/çeyrek yapıldı.
4. **Haber ve Katalizörler:** Arkansas'ta Google ile genişletilen enerji anlaşması ve Louisiana/Texas şebeke dayanıklılık projelerinin onaylanması.
5. **Sektör ve Makro Görünüm:** Endüstriyel yük artışı ve veri merkezi talebi sayesinde faiz baskısına karşı sektör içi en güçlü organik gelir ivmelerinden birine sahip.
6. **Giriş Fırsatı:** `$105.05` (`50-SMA`) desteğinin kırılmadığını görerek `$105.10–$107.20` bandında, tercihen `$107.50` üzeri dönüşle giriş.
7. **Zarar Stopu ve Hedefler:** Stop: **`$102.50`**, H1: **`$112.50`**, H2: **`$117.00`**.
8. **Risk/Getiri:** Risk `$3.83` vs. H1 `$6.17` (`1.61x`), H2 `$10.67` (`2.79x`).
9. **Rakiplerine Göre Avantajı:** `Q3`'te `%14.5` gelir büyümesiyle `AEE` (`+%6.8`) ve `XEL` (`+%6.6`)'in açık ara önünde operasyonel büyüme hızına sahip.
10. **AL Kararının Geçersiz Olacağı Durum:** `$102.50` altı günlük kapanış (50-SMA kaybının derinleşmesi) veya Körfez bölgesi büyük müşteri projelerinde iptal.

### Aday #3: AEE — Ameren Corporation (NYSE, S&P 500)
1. **Şirketin Yatırım Hikâyesi:** Ortabatı'da (Missouri/Illinois) 5 yıllık **`$38.1 milyar`** yatırım programıyla `%8–%10` uzun vadeli EPS büyümesi hedefleyen istikrarlı bileşik büyüme utility'si.
2. **Teknik Görünüm:** `09.12` fiyatı `$111.31` (`07.12` `$113.31`'den `%1.8` çekilme). `50-SMA` çevresinde tutunma çabasında, RSI `~50–56` bandında nötr-hafif pozitif.
3. **Temel Görünüm:** `Q3 2026` EPS **`$2.42`** (üst üste 6. kez beklenti üstü), gelir `$2.88B (+%6.8 YoY)`. `2026` EPS rehberliği `$5.35–$5.55`'e yükseltildi, `2027` `$5.70–$5.90` olarak açıklandı.
4. **Haber ve Katalizörler:** `2027–2031` için `%8–%10` EPS CAGR hedefinin açıklanması ve `$38.1B` şebeke/veri merkezi CapEx planı.
5. **Sektör ve Makro Görünüm:** Regüle tarife artışları enflasyonu yansıtsa da dev CapEx finansmanı yüksek tahvil faizlerine duyarlı.
6. **Giriş Fırsatı:** `$111.31`'deki geri çekilmenin durulup **`$113.40` üzeri hacimli geri kazanım** vermesi (`KOŞULLU AL`).
7. **Zarar Stopu ve Hedefler:** Stop: **`$107.80`**, H1: **`$118.00`**, H2: **`$124.00`**.
8. **Risk/Getiri:** `$112.50` giriş / `$107.80` stop (`$4.70` risk) ile H1 `1.17x` (dar), H2 `2.45x` — daha iyi R/R için geri çekilme onayı şart.
9. **Rakiplerine Göre Avantajı:** Üst üste 6 çeyrek beklenti aşımı ve net `%8–%10` uzun vadeli rehberlik görünürlüğü.
10. **AL Kararının Geçersiz Olacağı Durum:** `$107.80` desteğinin kırılması veya Illinois/Missouri regülatörlerinden olumsuz tarife kararı gelmesi.

### Aday #4: TTMI — TTM Technologies, Inc. (NASDAQ)
1. **Şirketin Yatırım Hikâyesi:** Yapay zekâ veri merkezleri (yüksek katmanlı PCB) ile havacılık/savunma elektroniğinin kilit tedarikçisi.
2. **Teknik Görünüm:** `09.12` fiyatı `$63.24` (`07.12` `$60.24`'ten `+%5` yükseliş; Aralık başında `~$65.43` görülmüş). `50-SMA ~$63.69` çizgisinin hemen altında/tam üzerinde; RSI `~45–64` toparlanma bölgesinde.
3. **Temel Görünüm:** `Q3 2026` rekor net satış **`$1.2 milyar`**, Non-GAAP EPS **`$1.46`** (`$1.25` konsensüsü net aştı). Güçlü veri merkezi ve savunma sipariş birikimi mevcut.
4. **Haber ve Katalizörler:** Rekor Q3 kârlılığı ve savunma modernizasyonu + AI sunucu kartı talebi ivmesi.
5. **Sektör ve Makro Görünüm:** Güçlü temel ivmeye karşın portföyde halihazırda `SKHY/DDOG/GOOGL/META` bulunduğundan, **yalnızca `SKHY` azaltımıyla açılan donanım bütçesi varsa** portföy dengesini bozmaz.
6. **Giriş Fırsatı:** `50-SMA ($63.69)` üzerinde **`$64.20` günlük kapanış teyidi** veya `$61.00–$62.00` desteğine sağlıklı geri çekilme (`KOŞULLU AL`).
7. **Zarar Stopu ve Hedefler:** Stop: **`$58.90`**, H1: **`$69.50`**, H2: **`$74.50`**.
8. **Risk/Getiri:** `$63.50` giriş / `$58.90` stop (`$4.60` risk) vs. H1 `$6.00` (`1.30x`), H2 `$11.00` (`2.39x`).
9. **Rakiplerine Göre Avantajı:** `MU` (`17.12` bilanço gap riski) ve `CRWV` (`50-SMA` altı düşüş trendi) gibi yarı iletken/bulut rakiplerine göre hem bilanço belirsizliğini geride bırakmış hem savunma çeşitlendirmesi taşıyor.
10. **AL Kararının Geçersiz Olacağı Durum:** `$58.90` kırılımı veya `17.12 MU` bilançosunun tüm AI donanım zincirinde sert satış başlatması.

### Aday #5: XEL — Xcel Energy Inc. (NASDAQ, S&P 500)
1. **Şirketin Yatırım Hikâyesi:** `$70 milyar` 5 yıllık iletim, rüzgâr/güneş ve veri merkezi bağlantı yatırım planına sahip dev S&P 500 elektrik şirketi.
2. **Teknik Görünüm:** `09.12` fiyatı `$79.20` (`07.12` `$80.20`'den gerilemiş). `50-SMA` ve `200-SMA` bandında baskılı; RSI `~45–53` (tahvil ihracı sonrası zayıflama).
3. **Temel Görünüm:** `Q3 2026` ongoing EPS **`$1.52`** (`$1.24`'ten artış, `+$0.15` sürpriz), gelir `$4.17B (+%6.6 YoY)`. `2027` EPS rehberliği `$4.48–$4.62`, uzun vadeli `%6–%8+` büyüme.
4. **Haber ve Katalizörler:** Yakın dönemde **`$2.2 milyar` (%2.625 kuponlu, 2027 vadeli) dönüştürülebilir kıdemli tahvil (convertible senior notes)** arzını büyütmesi hisse üzerinde kısa vadeli sulanma/arbitraj satışı baskısı yarattı.
5. **Sektör ve Makro Görünüm:** Minnesota ve Colorado'daki dev veri merkezi bağlantı talebi uzun vadeli katalizör; ancak finansman maliyeti `%5` tahvil ortamında marjları test ediyor.
6. **Giriş Fırsatı:** Convertible arzının sindirildiğini görmek için **`$80.90` üzeri hacimli geri dönüş** şart (`KOŞULLU AL`).
7. **Zarar Stopu ve Hedefler:** Stop: **`$76.50`**, H1: **`$85.00`**, H2: **`$89.00`**.
8. **Risk/Getiri:** `$80.50` giriş / `$76.50` stop (`$4.00` risk) vs. H2 `$8.50` (`2.13x`).
9. **Rakiplerine Göre Avantajı:** `$70B` gibi devasa şebeke büyüklüğüne rağmen yeni finansman baskısı yüzünden şu an `LNT` ve `ETR`'nin gerisinde kalmaktadır.
10. **AL Kararının Geçersiz Olacağı Durum:** `$76.50` desteği kırılırsa düşüş trendi teyitlenir.

> **Özel Analist Notu — ITT Inc. (`$230.68`, NYSE / S&P MidCap 400):** `ITT`, `Q3 2026`'da `%44.2` gelir artışı (`$1.44B`), `$2.26` düzeltilmiş EPS ve `%58` sipariş sıçraması (SPX FLOW katkısı + `%7.6` organik büyüme) ile temel açıdan çok güçlüdür; ancak **S&P 500 üyesi olmayıp S&P MidCap 400 / NYSE hissesi** olduğu için `ARFEZ 76.7.1` evren kapısı tarafından `UNIVERSE_OUT_OF_SCOPE` olarak elenir. Bağımsız analist gözüyle ise mevcut `$230.68` fiyatı `50-SMA (~$204–205)`'nin oldukça üzerinde ve `RSI ~64–67` yükselmiş durumdadır; yalnızca `$218–$222` bölgesine geri çekilirse izlenebilir.

---

## E. BEKLEMEYE ALINACAK HİSSELER VE 6 SORU ANALİZİ (`Bölüm 2` & `14.E`)

> Aşağıdaki tüm hisseler **ARFEZ Core Evreni'nde** (`NASDAQ` veya `S&P 500`, `≥ $5`, `≥ $20M ADV`, `≥ 252g`) yer almakla birlikte şu an **`BEKLE`** kararındadır. Her biri için Zorunlu 6 Soru yanıtlanmıştır:

| Sembol (Fiyat `09.12`) | 1. Şu An Neden AL Değil? | 2. AL İçin Tam Ne Değişmeli? | 3. Beklenen Fiyat / Teknik Koşul | 4. Koşul Olursa Tahmini R/R | 5. Fırsat Ne Zaman Geçersiz Olur? | 6. Ne Zaman Yeniden Değerlendirilmeli? |
|---|---|---|---|---|---|---|
| **MU** (`$718.44`) | `17.12.2026` bilançosu `5` işlem günü blackout içinde (`76.8`), `50-SMA` altında, RSI `39–47`; opsiyonlar `±%14.4` gap fiyatlıyor; portföyde zaten `SKHY` var. | `17.12` bilançosu sonrası `EARNINGS_POST_COOLDOWN` geçmesi ve `50-SMA` üzeri yön teyidi. | `18.12+` sonrası `$745+` hacimli tutunma (`50-SMA` geri alımı). | Bilanço belirsizliği kalkınca `~2.0x–2.5x` R/R oluşur. | Bilanço sonrası `50-SMA` altında boşluklu satış veya HBM rehberliği düşüşü. | **18.12.2026 seans açılışı sonrası (30 dk sonra)**. |
| **CRM** (`$181.29`) | `02.12.2026` bilançosunda Q4 rehberliği ve cRPO yavaşlaması sonrası `-%5–11` düştü; `50-SMA ($191.11)` altında, RSI `38.6` zayıf. | Satış baskısının durması ve `50-SMA ($191)` bölgesinin geri kazanılması. | `$185` taban onayı + `$191.50` üzeri hacimli kapanış. | `$192` giriş / `$182` stop ile `~1.8x`. | `$170` altı yeni dip oluşumu. | **2 haftalık kapanışlarda / Ocak 2027**. |
| **COF** (`$179.24`) | `50-SMA ($182.23)` altında, RSI `31.7` zayıf düşüş momentumunda (düşen bıçak tutulmaz). | Kısa vadeli düşüş momentumunun kırılması ve `50-SMA` geri kazanımı. | `$183.00` üstü günlük kapanış + RSI `> 45`. | `$183` üstü teyitte `~1.9x`. | `$168` altı kırılım / kredi kalitesi bozulması. | **1 hafta sonra veya `28.01.2027` bilanço öncesi**. |
| **INTC** (`$56.05`) | `50-SMA` altında, RSI `40–41` zayıf; yarı iletken grubunda göreli zayıflık sürüyor. | Orta vadeli düşüş trendinin kırılması (`50-SMA` üstü kalıcılık). | `$60.50+` hacimli kapanış. | Trend dönüşünde `~1.7x`. | `$52.00` altı yeni dip. | **Ocak 2027 bilanço dönemi**. |
| **MCHP** (`$60.46`) | Fiyat `50-SMA ($58.73–$59.37)` çevresinde dalgalı; portföy `%100` yarı iletken/AI yüklü ve `17.12 MU` katalizörü sektör oynaklığı yaratacak. | `$62.50` direncinin hacimli aşılması ve portföyde yarı iletken payının azaltılmış olması. | `$62.50+` kırılım ve tutunma. | `~1.8x`. | `$56.50` altı 50-SMA kaybı. | **`17.12 MU` bilançosu sonrası**. |
| **CRWV** (`$46.72`) | `50-SMA ($49.3–$61.5)` altında net düşüş trendinde; RSI `36–44` zayıf, portföyde zaten yüksek AI betası var. | Düşen trend kırılımı ve `$51` üzeri 50-SMA geri kazanımı. | `$51.50+` yüksek hacimli kırılım. | `~2.0x` yüksek beta. | `$42.00` altı dip kırılımı. | **2 hafta sonra**. |
| **VRNS** (`$49.78`) | **KRİTİK HABER:** Proofpoint (Thoma Bravo) tarafından **`$49.75` nakit fiyatla satın alma anlaşması** var! Hisse tavan fiyata kilitli; yukarı potansiyel `$0`. | Anlaşmanın bozulması veya daha yüksek rakip teklif gelmesi (düşük olasılık). | Anlaşma fiyatı üstü yeni teklif haberi. | Mevcut fiyatta R/R `~0.0x` (anlaşma bozulursa aşağı risk sert). | Anlaşma kapanışına kadar yatırım fırsatı yok. | **Satın alma haber akışı değişirse**. |
| **SONO** (`$20.02`) | `RSI ~74.6` **aşırı alım** bölgesinde; `50-SMA ($17.95)`'den fazla uzaklaşmış, takip almak R/R'yi bozar. | Aşırı alımın soğuması ve `50-SMA / 20-EMA` bandına geri çekilme. | `$18.00–$18.60` bandında destek teyidi. | Geri çekilmede `~2.1x`. | `$17.40` altı hacimli kırılım. | **Geri çekilme oluştuğunda (`5–10` iş günü)**. |
| **SYNA** (`$115.65`) | `50-SMA ($116.1–$116.7)` altında, RSI `33–39` zayıf satıcı bölgesinde. | `50-SMA` üstü tutunma ve MACD/RSI pozitif dönüş. | `$117.50+` günlük kapanış. | `~1.8x`. | `$108.00` altı kırılım. | **1 hafta sonra**. |
| **CG** (`$39.24`) | `50-SMA (~$40–$46)` altında, RSI zayıf-karışık; özel sermaye sektöründe faiz `%5` baskısı var. | `50-SMA` geri alımı ve faiz baskısının hafiflemesi. | `$41.50+` hacimli tutunma. | `~1.8x`. | `$36.50` altı kırılım. | **Fed faiz kararı sonrası**. |
| **TPG** (`$47.79`) | `50-SMA (~$46–$47.9)` sınırında kararsız; RSI `40–60` karışık, net yükseliş teyidi yok. | `$49.50` direncinin hacimli kırılımı. | `$49.50+` kapanış. | `~1.7x`. | `$44.50` altı kırılım. | **Fed kararı sonrası**. |
| **BGC** (`$11.54`) | `50-SMA ($11.51)` tam sınırında yatay sıkışma, belirgin katalizör yok. | `$12.00` üstü hacimli kırılım. | `$12.00+` kapanış. | `~1.8x`. | `$10.80` altı kırılım. | **2 hafta sonra**. |
| **CENX** (`$30.79`) | `50-SMA ($33.79)` altında, RSI `43–49` zayıf; emtia/alüminyum döngüsü baskılı. | `50-SMA ($33.8)` geri kazanımı. | `$34.00+` kapanış. | `~1.9x`. | `$28.00` altı kırılım. | **1–2 hafta sonra**. |
| **RUN** (`$7.08`) | `50-SMA ($7.04–$7.75)` altında/sınırında, `US10Y %5.0` konut güneşi borçlanma maliyetini eziyor. | Tahvil faizlerinin `%4.5` altına gerilemesi + `$8.00` üstü trend değişimi. | `$8.00+` ve faiz düşüşü. | `~1.6x` (yüksek risk). | `$6.20` altı kırılım. | **Fed sonrası faiz düşerse**. |
| **GLXY** (`$10.16`) | `50-SMA ($11.81)` altında, RSI `34–36` zayıf; kripto/yüksek beta volatilitesi `TRANSITION` rejiminde riskli. | Kripto momentumunun dönüşü ve `$11.90` üstü tutunma. | `$12.00+` günlük kapanış. | Yüksek beta `~2.2x` ama düşük güven. | `$9.00` altı kırılım. | **2 hafta sonra**. |
| **ABCL** (`$11.41`) | Fiyat `$11.41–$12.47` volatil; erken aşama biyoteknoloji/antikor platformu nakit yakımı ve ikili klinik risk taşıyor. | `$12.80+` direnç kırılımı veya klinik/ortaklık katalizörü. | `$12.80+` hacimli tutunma. | İkili risk nedeniyle `~1.5x` (düşük güven). | `$10.00` altı `50-SMA` kaybı. | **Klinik/ortaklık haberi gelirse**. |
| **PAYO** (`$7.20`) | `50-SMA ($7.20)` sınırında, **20G USD ADV `~$18M–$21.6M` ile `$20M` kapı sınırında**, son yükseliş RSI `~56–73` ile gerilmiş. | `$20M+` ADV kalıcılığı ve `$7.35` üzeri soğumuş konsolidasyon kırılımı. | `$7.00–$7.35` sıkışma sonrası `$7.40+`. | `~1.7x`. | `$6.70` altı ve hacim daralması (`<$20M ADV`). | **1–2 hafta sonra**. |

---

## F. TAKİP LİSTESİNDEN ÇIKARILABİLECEK HİSSELER (`TAKİP DIŞI` — `Bölüm 14.F`)

> `ARFEZ_AI_v7.0.md Bölüm 76.7` ve `76.7.1` uyarınca Core Evren yalnızca **`NASDAQ` veya `S&P 500` bileşeni**, **`MIN_PRICE ≥ $5.00`**, **`MIN_ADV_USD ≥ $20M`** ve **`MIN_HISTORY_DAYS ≥ 252`** şartlarını sağlayan hisseleri kabul eder. Aşağıdaki **21 sembol** bu kanonik kapılardan biri veya birkaçı nedeniyle **ARFEZ Evreni Dışında / `TAKİP DIŞI`** olarak ayrılmıştır:

| Sembol (`09.12` Fiyat) | Şirket / Enstrüman | Borsa / Endeks | Eleme Nedeni | ARFEZ Evren Durumu | Yeniden Değerlendirme Gerekir mi? |
|---|---|---|---|---|---|
| **TE** (`$1.18`) | T1 Energy Inc. | NYSE | `Price < $5.00` + Non-S&P 500 NYSE + fiyat uyuşmazlığı | `UNIVERSE_OUT_OF_SCOPE` (`Bölüm 76.7.1`) | Hayır (`<$5` kesin sınır, `AK-06`). |
| **ACHR** (`$3.18`) | Archer Aviation Inc. | NYSE | `Price < $5.00` + Non-S&P 500 NYSE | `UNIVERSE_OUT_OF_SCOPE` (`Bölüm 76.7.1`) | Hayır (`$5` üstüne çıkmadıkça). |
| **GLD** (`$346.07` ref) | SPDR Gold Shares | NYSE Arca **ETF** | Bireysel hisse değil, emtia **ETF** (`76.7.1`) | `UNIVERSE_OUT_OF_SCOPE` | Makro altın koruması istenirse ayrı varlık sınıfı olarak bakılır. |
| **EMXC** (`$86.19`) | iShares MSCI EM ex China | Nasdaq **ETF** | Bireysel hisse değil, gelişen piyasalar **ETF** (`76.7.1`) | `UNIVERSE_OUT_OF_SCOPE` | Hayır (bireysel hisse motoruna girmez). |
| **ACCV** (`$10.14`) | Accelevation Holdings Corp. | Nasdaq | IPO: **30.09.2026** (`< 252` işlem günü) | `UNIVERSE_OUT_OF_SCOPE` | Evet, **Eylül 2027** sonrası (`252g` dolunca). |
| **DPC** (`$33.02`) | DPC Holdings PLC (Doncasters) | NYSE | IPO: **25.06.2026** (`< 252` gün) + Non-S&P 500 NYSE | `UNIVERSE_OUT_OF_SCOPE` | S&P 500'e girmediği sürece hayır. |
| **SUNB** (`$85.67`) | Sunbelt Rentals Holdings | NYSE / LSE | NYSE listeleme **02.03.2026** (`< 252` gün) + Non-S&P 500 | `UNIVERSE_OUT_OF_SCOPE` | S&P 500'e girerse evet. |
| **YARW** (`$16.80`) | Yarrow Bioscience, Inc. | Nasdaq | Ters birleşme listeleme **28.07.2026** (`< 252` gün) + düşük ADV riski | `UNIVERSE_OUT_OF_SCOPE` | Evet, **Temmuz 2027** sonrası (`252g` + ADV). |
| **BCBP** (`$8.87`) | BCB Bancorp, Inc. | Nasdaq | Mikro-cap (`~$275M`), `100k–215k` hacim → **`ADV ~$0.9M–$1.9M << $20M`** | `UNIVERSE_OUT_OF_SCOPE` | Hayır (`MIN_ADV_USD` altında). |
| **ITT** (`$230.68`) | ITT Inc. | NYSE (S&P MidCap 400) | **S&P 500 değil** (Core Evren kapısı dışı) | `UNIVERSE_OUT_OF_SCOPE` | Sadece Bağımsız Analist listesinde `$220` çekilmesinde izlenebilir. |
| **BWA** (`$49.15`) | BorgWarner Inc. | NYSE (S&P MidCap 400) | **24.03.2025'te S&P 500'den çıkarıldı** | `UNIVERSE_OUT_OF_SCOPE` | S&P 500'e dönmedikçe hayır. |
| **OGN** (`$13.94`) | Organon & Co. | NYSE (S&P SmallCap 600) | **18.10.2023'te S&P 500'den çıkarıldı** | `UNIVERSE_OUT_OF_SCOPE` | Hayır. |
| **ALH** (`$26.30`) | Alliance Laundry Holdings | NYSE | Non-S&P 500 NYSE (IPO `09.10.2025`) | `UNIVERSE_OUT_OF_SCOPE` | Hayır. |
| **CLS** (`$196.34`) | Celestica Inc. | NYSE / TSX | Non-S&P 500 NYSE (Kanada merkezli) | `UNIVERSE_OUT_OF_SCOPE` | S&P 500 kapısı nedeniyle ARFEZ dışı (Analist: AI donanımı uzamış). |
| **CCJ** (`$66.32`) | Cameco Corporation | NYSE / TSX | Non-S&P 500 NYSE (Kanada uranyum) | `UNIVERSE_OUT_OF_SCOPE` | ARFEZ Core Evren dışı (Analist: `$66` tematik uranyum izlemesi). |
| **AA** (`$36.15`) | Alcoa Corporation | NYSE (Russell 1000) | Non-S&P 500 NYSE | `UNIVERSE_OUT_OF_SCOPE` | Hayır. |
| **BXMT** (`$10.53`) | Blackstone Mortgage Trust | NYSE (REIT) | Non-S&P 500 NYSE ticari gayrimenkul REIT | `UNIVERSE_OUT_OF_SCOPE` | Hayır. |
| **CRBG** (`$34.96`) | Corebridge Financial | NYSE (S&P MidCap 400) | Non-S&P 500 NYSE | `UNIVERSE_OUT_OF_SCOPE` | Hayır. |
| **OGE** (`$51.08`) | OGE Energy Corp. | NYSE (Mid-cap) | Non-S&P 500 NYSE | `UNIVERSE_OUT_OF_SCOPE` | Hayır (`LNT/ETR/AEE` zaten S&P 500'de). |
| **NATL** (`$49.02`) | NCR Atleos Corporation | NYSE | Non-S&P 500 NYSE (ayrıca `EK-O / AK-06` ticker mutabakat notlu) | `UNIVERSE_OUT_OF_SCOPE` | Hayır. |
| **VRNS** (`$49.78`) | Varonis Systems *(Ek Analist Elemesi)* | Nasdaq | Proofpoint **`$49.75` nakit satın alma** fiyatı tavanı (upside `%0`) | ARFEZ Nasdaq uygun ama **Analist: TAKİP DIŞI** | Anlaşma bozulmadıkça hayır. |

*(Not: Böylece `5` İlk Aday + `16` BEKLE + `21` TAKİP DIŞI = **42 / 42** izleme listesi sembolü eksiksiz kapsanmıştır; `VRNS` hem E tablosunda hem F notunda çift katmanlı gösterilmiştir.)*

---

## F-EK: 47 HİSSELİK GÜNLÜK VE HAFTALIK SİNYAL MATRİSİ (`Bölüm 7` Şartı)

### Mevcut Portföy (5 Pozisyon)
| Sembol | Günlük Sinyal | Haftalık Sinyal | Temel Görünüm | Genel Karar |
|---|---|---|---|---|
| **GOOGL** | BEKLE | BEKLE | Karışık (`Cloud +100%`, `FCF -$9.06B`) | **TUT (Sıkı Stop `$279.50`)** |
| **DDOG** | TUT | BEKLE | Olumlu (`Gelir +%35`, yatay rehberlik) | **TUT (Ekleme Yok)** |
| **META** | TUT | TUT / AL | Olumlu (`Gelir +%26`, yüksek CapEx) | **TUT (Çekirdek)** |
| **SKHY** | AL (Tepki) | BEKLE | Çok Güçlü ama Döngüsel (`%80` marj) | **AZALT (%50) / YENİ ALIM YOK** |
| **ASELS** | BEKLE | BEKLE | Çok Güçlü (`$30.7B` backlog) | **ARFEZ DIŞI / VERİ YETERSİZ / Analist: TUT** |

### Takip Listesi (42 Sembol — Alfabetik / Grup Kontrolü Tam)
| Sembol | Günlük Sinyal | Haftalık Sinyal | Temel Görünüm | Genel Karar |
|---|---|---|---|---|
| **AA** | BEKLE | BEKLE | Döngüsel/Zayıf | **TAKİP DIŞI (Non-S&P500 NYSE)** |
| **ABCL** | AL (Erken) | BEKLE | Spekülatif Biyoteknoloji | **BEKLE** |
| **ACCV** | VERİ YETERSİZ | VERİ YETERSİZ | Yeni Halka Arz (`30.09.2026`) | **TAKİP DIŞI (`<252g`)** |
| **ACHR** | SAT / ZAYIF | SAT | Negatif Nakit Akışı | **TAKİP DIŞI (`<$5`)** |
| **AEE** | BEKLE | TUT / OLUMLU | Olumlu (`8–10%` CAGR) | **KOŞULLU AL (`>$113.40`)** |
| **ALH** | BEKLE | BEKLE | Sınırlı Veri / İkincil Arz | **TAKİP DIŞI (Non-S&P500 NYSE)** |
| **BCBP** | BEKLE | BEKLE | Mikro-Cap Banka | **TAKİP DIŞI (`ADV <$20M`)** |
| **BGC** | BEKLE | BEKLE | Nötr-Olumlu | **BEKLE** |
| **BWA** | BEKLE | BEKLE | Olumlu (`Q3 beat`) | **TAKİP DIŞI (Non-S&P500 NYSE)** |
| **BXMT** | SAT / ZAYIF | SAT | Ticari REIT Baskısı | **TAKİP DIŞI (Non-S&P500 NYSE)** |
| **CCJ** | TUT / BEKLE | TUT | Olumlu (Uranyum) | **TAKİP DIŞI (Non-S&P500 NYSE)** |
| **CENX** | BEKLE | BEKLE | Döngüsel | **BEKLE** |
| **CG** | BEKLE | BEKLE | Faize Duyarlı | **BEKLE** |
| **CLS** | AL (Uzatılmış) | AL | Güçlü AI Donanım | **TAKİP DIŞI (Non-S&P500 NYSE)** |
| **COF** | SAT / ZAYIF | BEKLE | Nötr-Olumlu | **BEKLE** |
| **CRBG** | BEKLE | BEKLE | Nötr | **TAKİP DIŞI (Non-S&P500 NYSE)** |
| **CRM** | SAT / ZAYIF | SAT | Karma (`cRPO` yavaşlama) | **BEKLE** |
| **CRWV** | SAT | SAT | Yüksek Borç/CapEx | **BEKLE** |
| **DPC** | VERİ YETERSİZ | VERİ YETERSİZ | Yeni Halka Arz (`25.06.2026`) | **TAKİP DIŞI (`<252g` + Non-S&P500)** |
| **EMXC** | BEKLE | BEKLE | Fon (EM ex-China) | **TAKİP DIŞI (ETF)** |
| **ETR** | TUT / BEKLE | TUT / AL | Çok Olumlu (`Q3 +%29.4 EPS`) | **KOŞULLU AL (`>$107.20`)** |
| **GLD** | TUT | AL | Makro Emtia Koruması | **TAKİP DIŞI (ETF)** |
| **GLXY** | SAT / ZAYIF | BEKLE | Kripto Beta | **BEKLE** |
| **INTC** | BEKLE | BEKLE | Dönüşüm / Zayıf Marj | **BEKLE** |
| **ITT** | AL (RSI Yüksek) | AL | Çok Güçlü (`+%44.2` ciro) | **TAKİP DIŞI (S&P MidCap 400)** *(Analist: `$220` çekilmesinde)* |
| **LNT** | BEKLE / TABAN | TUT / OLUMLU | Çok Olumlu (`3.4 GW` DC) | **KOŞULLU AL (`$71–72.75` teyit)** |
| **MCHP** | BEKLE | BEKLE | Toparlanan Yarı İletken | **BEKLE** |
| **MU** | BEKLE | BEKLE | Güçlü ama `17.12` Bilanço | **BEKLE (`Blackout`)** |
| **NATL** | BEKLE | BEKLE | Nötr | **TAKİP DIŞI (Non-S&P500 NYSE)** |
| **OGE** | BEKLE | BEKLE | Nötr Utility | **TAKİP DIŞI (Non-S&P500 NYSE)** |
| **OGN** | BEKLE | SAT / ZAYIF | Borç / Düşük Büyüme | **TAKİP DIŞI (Non-S&P500 NYSE)** |
| **PAYO** | BEKLE (Uzatılmış) | BEKLE | Nötr-Olumlu | **BEKLE (`ADV` sınırda)** |
| **RUN** | BEKLE | SAT | Faiz Baskılı Güneş | **BEKLE** |
| **SONO** | BEKLE (Aşırı Alım `74.6`) | BEKLE | Karışık | **BEKLE (`$18.3` çekilme)** |
| **SUNB** | VERİ YETERSİZ | VERİ YETERSİZ | Yeni NYSE Listeleme (`02.03.2026`) | **TAKİP DIŞI (`<252g` + Non-S&P500)** |
| **SYNA** | BEKLE | BEKLE | Nötr | **BEKLE** |
| **TE** | SAT / ZAYIF | SAT | Zayıf / Uyuşmazlık | **TAKİP DIŞI (`<$5`)** |
| **TPG** | BEKLE | BEKLE | Faize Duyarlı | **BEKLE** |
| **TTMI** | BEKLE / DİRENÇ | TUT / AL | Çok Olumlu (`$1.2B` rekor) | **KOŞULLU AL (`>$64.20`)** |
| **VRNS** | KİLİTLİ | KİLİTLİ | Proofpoint `$49.75` Alımı | **TAKİP DIŞI / BEKLE (Tavan Fiyatta)** |
| **XEL** | BEKLE / ZAYIF | BEKLE | Olumlu (`$70B` plan / tahvil sulanması) | **KOŞULLU AL (`>$80.90`)** |
| **YARW** | VERİ YETERSİZ | VERİ YETERSİZ | Ters Birleşme (`28.07.2026`) | **TAKİP DIŞI (`<252g`)** |

---

## G. SERMAYE DAĞILIMI, KARŞILAŞTIRMA VE FIRSAT KONTROLÜ (`Bölüm 11`, `12`, `14.G`)

### G.1. Sermaye Dağılımı ve Yoğunlaşma Analizi

- **USD Portföy Toplamı (`09.12.2026`):** `$959.55` (Hisseler) + `$623.72` (Nakit) = **`$1,583.27`** (`~₺80,810` @ `51.04`).
- **Mevcut USD Pozisyon Ağırlıkları (Toplam USD Varlığı İçinde):**
  - `GOOGL`: `$286.93` → **`%18.12`**
  - `DDOG`: `$263.19` → **`%16.62`**
  - `META`: `$205.30` → **`%12.97`**
  - `SKHY`: `$204.12` → **`%12.89`**
  - **ABD Hisse Toplam:** `$959.55` → **`%60.60`**
  - **USD Nakit:** `$623.72` → **`%39.40`**
- **BIST (`ASELS` + TL Nakit):** Toplam bakiye `₺93,768.80` ile USD toplamı (`~₺80,810`) arasındaki fark olan `~₺12,959` civarı ASELSAN + `₺14.26` TL nakde işaret etse de **kesin `ASELS` lotu ve ortalama maliyeti verilmediği için BIST ağırlığı kesin oran olarak sabitlenemez (`VERİ YETERSİZ`)**.
- **Kritik Yoğunlaşma Tespiti:** ABD hisse sepetinin **`%100`ü (`$959.55` / tüm USD sermayenin `%60.6`sı) Teknoloji / AI / Bulut / Yarı İletken** temasında toplanmıştır (`MAX_SECTOR_WEIGHT = %25` ve `MAX_FACTOR_WEIGHT = %30` ilkesinin belirgin üzerindedir; `GOOGL` ve `META` ayrıca `MAX_SINGLE_WEIGHT = %10` sınırını kesirli portföy ölçeğinde aşmaktadır).

### G.2. Bölüm 11 — 12 Sermaye Verimliliği Sorusuna Somut Cevaplar (`Sermaye Rotasyonu Motoru PASİF — Manuel Analist Değerlendirmesi`)

1. **En Zayıf Risk/Getiri Profiline Sahip Mevcut Hisse:** **SKHY** (`17.12 MU` bilançosu `±%14.4` semptomatik gap riski + `<252g` Nasdaq tarihi + `GOOGL/DDOG/META` ile aynı AI betası) ve ardından **GOOGL** (`50/200-SMA` altı + `-$9.06B` Q3 FCF).
2. **Sermayeyi Verimsiz Kullanan Pozisyon:** **GOOGL (`%18.12`)** şu an portföydeki en yüksek tekil USD ağırlığına sahip olmasına rağmen `50/200-SMA` altında yatay-zayıf sermaye bağlamaktadır (ancak stop kırılmadığı için satış değil, ekleme yasağı ve sıkı stop uygulanır).
3. **Yeni Alım Adaylarından Daha Zayıf Olan Mevcut Hisse:** `SKHY`'nin yarısı (`$102`), makro oynaklık ve bilanço riski bakımından `#1 LNT` (regüle utility + `3.4 GW` veri merkezi talebi) adayı karşısında daha düşük risk-ayarlı kaliteye sahiptir. *(Not: Önce `SKHY`'nin kendi azaltım gerekçesi — `17.12 MU` riski ve `%100` AI yoğunlaşması — mevcuttur; sırf `LNT` iyi diye tam çıkış yapılmaz.)*
4. **Korunması En Mantıklı Pozisyon:** **META** (`50/200-SMA` üzerinde duran tek ABD pozisyonu + güçlü operasyonel nakit) ve temel görünümü sağlam olan **DDOG** (sıkı stop ile) / **ASELS** (`$30.7B` rekor backlog).
5. **Azaltma veya Tam Çıkış Gerekçesi Olan Pozisyon:** **SKHY (%50 AZALT)**; Tam Çıkış (`SAT`): **YOK**.
6. **Portföyü En İyi Hale Getirecek Yeni Alım Adayı:** **LNT** (veya teyit gelirse **ETR**) — portföyün `%100` teknoloji/AI bağımlılığını kırıp "Veri Merkezi Elektrik Altyapısı" temasıyla düşük betalı koruma ekler.
7. **Sektör/Tema Yoğunlaşması:** **EVET, ÇOK YÜKSEK** — ABD hisselerinin `%100`ü AI/Cloud/Semi.
8. **Temalara Göre Risk Dağılımı:** ABD hisselerinde AI/Bulut/Reklam (`GOOGL+META+DDOG` = `%78.7`), Bellek/Yarı İletken (`SKHY` = `%21.3`), Enerji/Utility/Savunma ABD (`%0` — yalnızca BIST'te `ASELS` savunma).
9. **Nakit Tutmak mı, Yeni Alım Yapmak mı?** `TRANSITION` rejiminde (`US10Y ~%5.0`, `S&P 500 < 50/200-SMA`) **`%39.4` USD nakdin büyük kısmını korumak** daha mantıklıdır; yeni alım yalnızca teyitli tek bir defansif utility (`LNT`/`ETR`) ile sınırlı tutulmalıdır.
10. **`$623.72` Nakit İçin En İyi Kullanım:**
    - **`~$480–$515` (`%77–%82`):** `T-BILL_4W` / USD likit tampon (Fed + `17.12 MU` bilançosu + `TRANSITION` rejimi koruması).
    - **`~$105–$145` (`%18–%23`):** Yalnızca tetikleyici koşul gerçekleşirse **`#1 LNT` (2 pay `~$144.50`)** veya **`#2 ETR` (1 pay `~$106.33`)** için ilk kademe giriş.
11. **Kademeli Alım mı, Tam Sermaye mi?** Kesinlikle **kademeli alım** (`TRANSITION` rejiminde her pozisyona tek atışta girmek yerine onay + geri çekilmede kademeleme).
12. **Toplam Riskin Ana Kaynağı:** **Aynı AI/Veri Merkezi/Yarı İletken faktörüne bağlı 4 ABD hissesinin yüksek korelasyonu** + `SKHY`'nin yaklaşan `MU` bilançosu öncesi yüksek betası.

### G.3. Bölüm 12 — Fırsat Kaçırma ve Kararsızlık Kontrolü

- **Henüz AL Vermese de Güçlü Yükseliş Hazırlığındaki Adaylar:** `LNT`, `ETR`, `AEE` (Q3 beklentilerini aşan, dev veri merkezi/şebeke CapEx destekli S&P 500 utility'leri `50-SMA` tabanında güç biriktiriyor) ve `TTMI` (`$1.2B` rekor satış sonrası `50-SMA` sınırında).
- **Erken Giriş Fırsatı Oluşanlar:** `LNT` (`$71.00–$71.80` destek testi gelirse) ve `ABCL` (spekülatif biyoteknoloji erken tabanı, düşük güven).
- **Teknik Olarak Pahalılaşmış / Geri Çekilme Beklenmesi Gerekenler:** **`SONO`** (`RSI ~74.6` aşırı alım), **`ITT`** (`RSI ~64–67`, `50-SMA`'dan çok uzak + ARFEZ Non-S&P500) ve **`CLS`** (`$196.34`, sert ralli sonrası uzamış + Non-S&P500).
- **Temeli Teknikten Güçlü Olanlar:** **`ASELS`** (`$30.7B` backlog, `+%75` kâr vs. `₺330–335` yatay fiyat), **`GOOGL`** (`Cloud +%100` vs. `50/200-SMA` altı), **`MU`** (`HBM` patlaması vs. bilanço öncesi baskı), **`CRM`** (`$4.14` EPS beat vs. cRPO rehberliği satışı), **`XEL`** (`$70B` plan vs. convertible tahvil satışı).
- **Tekniği Temelden Güçlü Olanlar:** **`VRNS`** (teknikte "Strong Buy" görünse de temelde `$49.75` satın alma tavanına kilitli — **tuzak sinyal!**), **`SONO`** (RSI `74.6` momentumu temelin önünde).
- **Üçlü Fırsat Ayrımı:**
  1. **Bugün AL:** **YOK** (hem ARFEZ `ML_RUNTIME_UNVERIFIED` hem de `09.12` fiyatlarında net `BUGÜN AL` teyidi yok).
  2. **Yakın AL Adayı (`KOŞULLU AL`):** **`LNT` (`#1`), `ETR` (`#2`), `AEE` (`#3`), `TTMI` (`#4`), `XEL` (`#5`)**.
  3. **Erken Fırsat (Teyitsiz / Yüksek İzleme):** **`MU`** (`18.12` bilanço sonrası yön teyidiyle), **`CRM`** (`$191.50` 50-SMA geri alımında), **`ABCL`** (yüksek riskli biyoteknoloji).

---

## H. NİHAİ KARAR LİSTESİ (`Bölüm 14.H`)

**TUT:**
- **META:** Portföyde `50/200-SMA` üstünde kalan tek ABD çekirdeği; Stop `$620.00`, H1 `$677.00`. (`PYRAMIDING_DISABLED_PHASE_1`)
- **DDOG:** `Q3` `+%35` gelir büyümesi sağlam; `09.12` `+%8.41` sıçrama üstüne ekleme yapılmaz, Stop `$178.50`.
- **GOOGL:** `50/200-SMA` altında zayıf (`WATCH`), ancak `Cloud +%100` sürerken Stop `$279.50` kırılmadan panik satış yapılmaz.
- **ASELS:** `ARFEZ KAPSAM DIŞI` + `VERİ YETERSİZ` (lot/maliyet eksik), ancak Analist olarak `$30.7B` backlog nedeniyle yalnızca zarar yazıyor diye satılmaz; teknik destek `₺318–₺320` üstü `TUT`.

**AZALT:**
- **SKHY:** `17.12 MU` bilançosu öncesi yüksek beta/gap riskini ve ABD portföyündeki `%100` AI/yarı iletken yoğunlaşmasını düşürmek için mevcut `$204.12` pozisyonun **`%50`si (`~$102`)** güncel `~$130–$132` bölgesinde azaltılır; kalan `%50` için Stop **`$121.98`**, kâr koruma `$130.08`.

**SAT:**
- **YOK** *(Mevcut pozisyonların hiçbirinde Hard Stop veya Temel Tez Çöküşü tetiklenmemiştir).*

**BUGÜN AL:**
- **YOK**

**KOŞULLU AL:**
- **LNT (`#1`):** `$72.70+` günlük tutunma veya `$71.00–$71.80` destek dönüşü (Stop `$69.50`, H1 `$76.50`).
- **ETR (`#2`):** `$105.05` (`50-SMA`) kırılmadan `$107.20+` güçlenme teyidi (Stop `$102.50`, H1 `$112.50`).
- **AEE (`#3`):** `$113.40+` hacimli geri kazanım (Stop `$107.80`, H1 `$118.00`).
- **TTMI (`#4`):** `50-SMA ($63.69)` üstü `$64.20+` kapanış *veya* `$61.50` çekilme (yalnızca `SKHY` azaltıldıktan sonra; Stop `$58.90`).
- **XEL (`#5`):** Convertible tahvil arzı sonrası `$80.90+` hacimli kırılım (Stop `$76.50`, H1 `$85.00`).

**BEKLE:**
- **MU** (`17.12` bilanço blackout), **CRM, COF, INTC, CRWV, SYNA, CG, TPG, BGC, CENX, RUN, GLXY** (50-SMA / direnç altı zayıflık), **MCHP** (bilanço ve portföy yarı iletken sınırı), **SONO** (`RSI 74.6` aşırı alım), **ABCL** (spekülatif klinik risk), **PAYO** (`$20M` ADV sınırda + gerilmiş momentum).

**TAKİP DIŞI:**
- **TE, ACHR** (`<$5`), **GLD, EMXC** (ETF), **ACCV, DPC, SUNB, YARW** (`<252g` tarihçe), **BCBP** (`<$20M ADV`), **ITT, BWA, OGN, ALH, CLS, CCJ, AA, BXMT, CRBG, OGE, NATL** (Non-S&P 500 NYSE — `ITT` bağımsız analist izleme notuyla hariç tutulabilir), **VRNS** (`$49.75` nakit satın alma tavanına kilitli, upside `%0`).

**NAKİT:**
- **`$623.72` USD Nakit + (`SKHY` azaltımından gelecek `~$102`):** En az **`~$580–$620`** kısmı `T-BILL_4W` / USD likit tampon olarak korunur (`ENABLE_CAPITAL_ROTATION = false`); yalnızca yukarıdaki `KOŞULLU AL` tetikleyicisi çalışırsa **tek bir utility (`LNT` veya `ETR`) için `$106–$145`** ilk kademe harcanır. `₺14.26` TL nakit önemsiz bakiye olarak tutulur.

---

## I. EN ÖNEMLİ 3 KARAR (`Bölüm 14.I`)

1. **SKHY Pozisyonunu `%50` Azalt (`~$102` Satış, Kalanına `$121.98` Hard Stop Koy):**
   - **Ne yapılmalı:** Mevcut `$204.12` `SKHY` pozisyonunun yarısı kâr/maliyet üstü `~$130–$132` bölgesinde azaltılmalı, kalan yarısına `$121.98` sıkı zarar stopu konmalıdır.
   - **Neden:** `SKHY` `Jul 10, 2026` listelemeli (`<252g`) yüksek betalı bellek hissesidir; **17 Aralık 2026 `MU` bilançosu** öncesi `±%14.4` sektör gap riskine açıktır ve portföydeki `%100` AI/yarı iletken yoğunlaşmasını büyütmektedir.
   - **Destekleyen Veri:** `ARFEZ 76.7.1` (`252g` tarihçe şartı), `MU` opsiyon ima edilen hareketi `±%14.4`, `SKHY` `Q3` `%80` zirve marj fiyatlaması.
   - **Kararın Değişme Koşulu:** `MU` bilançosu sonrası bellek sektöründe teyitli yukarı kırılım gerçekleşir ve `SKHY` `$136.50` üstünde hacimle kapanırsa kalan `%50` korunur; `$121.98` kırılırsa kalan pozisyon tamamen kapatılır.

2. **Mevcut `META`, `DDOG`, `GOOGL` ve `ASELS` Pozisyonlarını Ekleme Yapmadan Sıkı Stopla Koru (`HOLD / WATCH`):**
   - **Ne yapılmalı:** Hiçbirinde ortalama düşürme veya kârda ekleme yapılmaz (`ENABLE_PYRAMIDING: false`). `GOOGL` (`$279.50`), `DDOG` (`$178.50`), `META` (`$620.00`) net stoplarla korunur; `ASELS` (`₺318` hisse desteği altı dışında) yalnızca lot/maliyet verisi netleştirilene dek tutulur.
   - **Neden:** `META` ana trendini korurken `GOOGL` `50/200-SMA` altında `WATCH` konumundadır; `DDOG` ise `09.12`'deki `+%8.41` sıçrama sonrası üst dirençlere dayanmıştır. Zarar yazıyor diye `ASELS` (`$30.7B` backlog) satmak rasyonel değildir.
   - **Destekleyen Veri:** `META` `50/200-SMA` üstü (`~$642/$623`), `GOOGL` `FCF -$9.06B`, `DDOG` `Q3 +%35` gelir, `ASELS` `9A26 +%75` net kâr.
   - **Kararın Değişme Koşulu:** İlgili zarar stop seviyelerinin altında günlük kapanışlar geldiğinde tam `EXIT` uygulanır.

3. **Nakdin `%80`+ Kısmını Koru; Yeni Alımda Yalnızca Tek Bir Savunmacı Utility (`#1 LNT` veya `#2 ETR`) Tetikleyicisini Bekle:**
   - **Ne yapılmalı:** `$623.72` nakit ile agresif teknoloji/yarı iletken kovalamak yerine nakdin `~$580–$620`'lık kısmı (SKHY nakdi dahil) korunur; yalnızca **`LNT`** (`$72.70+` veya `$71.00–$71.80` dönüş teyidi, Stop `$69.50`) ya da **`ETR`** (`$107.20+`, Stop `$102.50`) koşulu oluşursa `$106–$145` tutarında tek bir defansif giriş yapılır.
   - **Neden:** Aktif piyasa rejimi `TRANSITION` (`S&P 500 < 50/200-SMA`, `US10Y ~%5.0`) iken ABD hisse sepetinin `%100` teknoloji yoğunlaşmasını kırmanın en güvenli yolu, veri merkezi elektrik büyümesinden beslenen regüle bir S&P 500 utility eklemektir.
   - **Destekleyen Veri:** `LNT` `Q3` EPS `$1.52` (`+%16` beat, `3.4 GW` veri merkezi yükü, `$15.9B` CapEx); `ETR` `Q3` EPS `$1.98` (`+%29.4 YoY`).
   - **Kararın Değişme Koşulu:** `S&P 500` kalıcı `50/200-SMA` üstüne dönüp `US10Y` `%4.6` altına gevşerse nakit oranı kademeli azaltılır; aksine VIX `>25` ile `RISK_OFF` tetiklenirse yeni alım da durdurulup `%100` `T-BILL_4W` korumasına geçilir.

---

## EK: KANIT, KAYNAKLAR VE VERİ NOTLARI (`Bölüm 13`)

- **ARFEZ Şartname Kaynakları:** `ARFEZ_AI_v7.0.md` (`Bölüm 38.3, 74, 76.7, 76.7.1, 76.8, 76.9, 76.10, 76.11.0–76.11.6, 77, 77A, 78A, 79.1–79.2, 79A, 80, 80A, 86, EK-F`) ve `ARFEZ_AI_v7.0_SON_TEKNIK_EKSIKLER_KAPATMA_RAPORU.md` (`Bölüm 6–9`).
- **Makro Veriler (07–08.12.2026):** StreetStats / Kalkine / Nasdaq / Investing.com (`S&P 500 7,222.54 → 7,257.08`, `VIX 23.26 → 21.73`, `US10Y ~%4.99–5.01`, `USD/TRY ~51.01–51.04`).
- **Şirket Finansalları ve Teknik Veriler:** SEC EDGAR CIK kayıtları (`GOOGL 0001652044`, `DDOG 0001561550`, `META 0001326801`, `SKHY 0002120882`), şirket yatırımcı ilişkileri (`AtMeta`, `Alliant Energy`, `Entergy`, `Ameren`, `Xcel Energy`, `TTM Technologies`, `SK hynix`, `ASELSAN KAP 9A26`), S&P Global endeks değişiklik duyuruları (`OGN 18.10.2023`, `BWA 24.03.2025`, `ITT S&P MidCap 400`), IPO tarihleri (`CRWV 28.03.2025`, `GLXY 16.05.2025`, `ALH 09.10.2025`, `SUNB 02.03.2026`, `DPC 25.06.2026`, `SKHY 10.07.2026`, `YARW 28.07.2026`, `ACCV 30.09.2026`), kurumsal anlaşmalar (`VRNS` Proofpoint `$49.75` nakit satın alma; `XEL` `$2.2B` `%2.625` convertible senior notes) ve Aralık 2026 teknik taramaları (`Investing.com`, `Trendlyne`, `StockAnalysis`, `Finviz`, `TradingView`).
- **Açık Eksik Veriler (`VERİ YETERSİZ / RUNTIME_UNVERIFIED`):** `ASELS` kesin lot ve ortalama maliyet; `GOOGL/DDOG/META/SKHY` tam 4 haneli kesirli adet/komisyon ekstresi; 60G PIT gerçekleşmiş getiri/korelasyon matrisi; canlı `ML P10/P50/P90` tahminleri ve canlı L1 NBBO spread akışı.
