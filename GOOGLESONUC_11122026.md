# ARFEZ AI v7.0 — A0 google BAĞIMSIZ NİHAİ PORTFÖY ANALİZİ, 7 AJAN RAPORU DENETİMİ VE YATIRIM KARAR DESTEĞİ

**Tarih / Değerlendirme Zamanı:** 10 Aralık 2026, ~18:35 TRT (ABD seans içi / BIST kapanış sonrası) `[OBSERVED]`  
**Rol ve Yetki Sınırı:** A0 Bağımsız Denetçi, Sentez ve Portföy Karar Destek Analisti (Bağımsız İkinci Görüş — kanonik nihai sentez ajanı Google/Gemini’dir; nihai emir ve karar yetkisi tamamen kullanıcıdadır) `[CANONICAL]`  
**Kanonik Referans:** `ArfezAI/ARFEZ_AI_v6.2.1_FINAL` (`main`) → `ARFEZ_AI_v7.0.md` (`777.814 B`, `9.772 satır`, Git SHA `ff7470039814e3138ee321e70dea2e951c582939`) `[PRIMARY_SOURCE]`  
**Sistem Durumu:** `SPECIFIED_NOT_IMPLEMENTED` — çalışma alanında `0` adet `.py` kaynak dosyası mevcuttur; `LIVE_EXECUTION_ALLOWED: false`, `AUTO_EXECUTE_DEFAULT: false`, `PHASE_1_CORE_ONLY: true`. Hiçbir çıktı otomatik emir veya resmi deterministik ARFEZ motoru sinyali değildir `[CANONICAL]`.

---

## BÖLÜM 1 — YÖNETİCİ ÖZETİ

1. **Portföyün Gerçek Finansal Fotoğrafı (`META` Krizi Yanılgısının Düzeltilmesi):** Z.ai risk raporu (`ZAIIS_11122026.md`) Midas ekranındaki toplam piyasa değerinden (`$205,30`) birim ortalama maliyeti (`$659,80`) çıkararak `META` için **`-%68,88 (-$454,50)`** sahte felaket zararı hesaplamış ve tüm ABD portföyünü **`-%23,90 (-$301,42)`** zararda göstermiştir `[AGENT_REPORTED]`. Bağımsız piyasa fiyatı doğrulaması, Midas maliyet sütununun **birim hisse maliyeti**, tutar sütununun ise **parça hisse (fractional share) toplam değeri** olduğunu kanıtlamaktadır (`META ~0,31 adet × ~$665 ≈ $205`, `DDOG ~1,40 adet × ~$188 ≈ $263`, `SKHY ~1,53 adet × ~$133,79 ≈ $204`, `GOOGL ~1,02–1,03 adet × ~$280–284 ≈ $287`) `[PRIMARY_SOURCE][CALCULATED]`. Dolayısıyla ABD hisse portföyü gerçekte **hafif artıda veya başa başa yakın** durumdadır (`Kill Switch L3` tetiklenmesi iddiası geçersizdir); buna karşın **Midas `₺93.768,80` toplam TRY özeti aritmetik olarak tutarsızdır** (yalnızca USD varlıklar `$1.875,27 × 51,10 = ₺95.826,30` ederken `~37 lot ASELSAN ≈ ₺12.800–12.940` eklendiğinde konsolide toplam **`~₺108.780 / ~$2.129`** seviyesindedir) `[PRIMARY_SOURCE][CALCULATED]`.
2. **Mevcut Portföydeki En Büyük Gerçek Riskler:** Kâr/zarar paniği değil **aşırı yoğunlaşma ve kurumsal/altyapı riskleri** birincildir `[INFERENCE]`. Yalnızca ABD bazında (`$1.875,26`) hisse ağırlıklarının **tamamı `%51,17`** oranında tek bir tema olan **Tech/Cloud/AI-Memory** sepetinde toplanmıştır (`EK-F` sektör sınırı `%25`, AI faktör sınırı `%30` — çift `BREACH`); 4 ABD hissesinin her biri (`%10,88 – %15,30`; konsolide bazda `%9,59 – %13,48` ve `ASELSAN ~%11,9`) `MAX_POSITION_WEIGHT = %7` sınırının üzerindedir `[CANONICAL][CALCULATED]`. Ek olarak **`SKHY` ADR’si** (`10.07.2026` kotasyonu — `~107` işlem günü `< 252` gün kanonik geçmiş şartı) ve **`DDOG`** (negatif/sınıra yakın GAAP net kâr profili ve yüksek değerleme çarpanı) portföyün en kırılgan iki bacağıdır `[PRIMARY_SOURCE][CANONICAL]`.
3. **Piyasa Rejimi ve Yeni Alım Koşulları:** Fed’in `%4,00–4,25` bandına `25 bps` şahin faiz artırımı sonrası ABD 10 yıllık tahvil faizi **`%4,94–4,99`**, `VIX` **`~20,64–21,40`** bandındadır `[PRIMARY_SOURCE]`. Bugün 08:30 ET’de (16:30 TRT) açıklanan **Kasım 2026 ABD TÜFE (CPI)** verisi manşette **`-%0,1 MoM / +%3,7 YoY`**, çekirdekte **`+%0,2 MoM / +%2,9 YoY`** gelerek enerji düşüşüyle manşet şokunu yumuşatsa da hizmet/barınma (`+%0,4 MoM`) enflasyonu nedeniyle faiz baskısı sürmektedir `[PRIMARY_SOURCE]`. Rejim **`TRANSITION / HIGH_VOLATILITY`** olarak değerlendirilir; yeni risk almak için yüksek seçicilik ve sıkı likidite/maliyet marjı şarttır `[INFERENCE]`.
4. **Resmi ARFEZ v7.0 Durumu vs Bağımsız Analist Tavsiyesi:**
   - **Resmi Deterministik Motor:** Çalışan `.py` kodu, OHLCV/ATR(14)/ADV20 ve PIT veri hattı bulunmadığından tüm `41` takip listesi hissesi için resmi kanonik çıktı **`WAIT("DETERMINISTIC_ENGINE_OFFLINE")`** ve **`ENABLE_CAPITAL_ROTATION: false`** altında nakdin **`T-BILL_4W`** parkıdır `[CANONICAL]`.
   - **Mevcut Portföy Özeti:** **`GOOGL` → `HOLD`**, **`META` → `HOLD`**, **`ASELSAN` → `HOLD_WITH_CAUTION`** (veya BIST dışı ABD evreninden ayrı izleme), **`DDOG` → `TRIM_CANDIDATE`** (veya sıkı `HOLD_WITH_CAUTION` + %7–10 hedefe kademeli azaltım adayı), **`SKHY` → `TRIM_CANDIDATE`** (tarihsel 252-gün şartı ihlali + döngüsel HBM/ADR gap riski; lot mutabakatı sonrası azaltım adayı) `[INFERENCE]`.
   - **Takip Listesi Özeti:** 41 hisseden `MU` (`17.12` bilanço karartması + tek hisse `~$739–768` lot uyumsuzluğu) ve yüksek borçlu/yetersiz geçmişli hisseler (`CRWV`, `YARW`, `ACCV`, `SUNB`, `DPC`, `ABCL`, `ACHR`, `RUN`, `OGN`, `EMXC` ETF) elenmiştir `[PRIMARY_SOURCE][CALCULATED]`. **Bugün agresif piyasa emriyle zorunlu alım gerekmemektedir;** ancak defansif enerji dönüşümü ve bilanço kalitesi açısından yalnızca **`ETR`** ve **`XEL`** (ikincil **`LNT`** / **`AEE`** ve sanayi-savunma kalitesinde **`ITT`**) **koşullu kademeli/limit alım adayı (`CONDITIONAL_BUY_CANDIDATE`)** düzeyine ulaşabilmektedir `[INFERENCE]`.

---

## BÖLÜM 2 — KAYNAK VE AJAN RAPORLARI DENETİMİ

> **Not:** Görev talimatının 2. bölümünde 6 dosya adı ve 2.1 şablonunda `10122026` tablo başlıkları yer alsa da GitHub `ArfezAI/ARFEZ_AI_v6.2.1_FINAL` (`main`) deposunda **tüm 7 adet `*11122026*` ajan raporu (`CLOUDEIS_11122026.md` dahil)** doğrulanıp satır satır denetlenmiştir `[PRIMARY_SOURCE]`.

| Kaynak / Ajan | Dosya / Repo Yolu | Boyut / Satır / Git SHA | Uzmanlık Rolü | Veri Tarih Aralığı / Cutoff | Erişim & Bütünlük Notu | Güvenilirlik |
|---|---|---|---|---|---|---|
| **Kanonik Şartname** | `ARFEZ_AI_v7.0.md` | `777.814 B` / `9.772` / `ff747003...` | Ana Sistem Şartnamesi | `v7.0` (`main`) | Tam doğrulandı; 0 `.py` prototip dışı gerçek kod yok (`SPECIFIED_NOT_IMPLEMENTED`). | **Yüksek** `[CANONICAL]` |
| **Grok** (Makro & Rejim) | `GROKIS_11122026.MD` | `7.758 B` / `158` / `cee2641a...` | Makro & Piyasa Rejimi | 10.12.2026 **CPI öncesi** | **"CPI bugün açıklanacak" yazarak 16:30 TRT sonrası veriyi kaçırdı**; dosyada 90+ boş satır format artığı var. | **Orta-Düşük** `[AGENT_REPORTED]` |
| **Gemini** (Teknik) | `GEMINIIS_11122026.md` | `36.126 B` / `376` / `fed592e4...` | Teknik & Fiyat Hareketi | 09–10.12.2026 | **ARFEZ_AI_v7.0.md’ye doğrudan erişemedi (`REV-A` özeti kullandı)**; `META` parça-hisseyi çözdü ancak `NYSE` dışı-S&P500 (`CLS, CCJ, ALH`) önerdi. | **Orta** `[AGENT_REPORTED]` |
| **Zhipu / A4** (Nicel) | `ZHIPUIS_11122026.md` | `100.193 B` / `888` / `19326293...` | Nicel Analiz & Değerleme | 10.12.2026 (Q3 2026 10-Q/K) | `v7.0` SHA doğruladı; 46 sembolü, TRY/FX çelişkisini (`43,10 vs 49,995`) ve `17.12` MU karartmasını eksiksiz yakaladı. | **Yüksek** `[AGENT_REPORTED]` |
| **Qwen** (Kalite/Teknik) | `QWENIS_11122026.md` | `16.578 B` / `236` / `b59c3922...` | Bilanço Kalitesi & Teknik | 10.12.2026 (sınırlı) | Yalnızca **10 sembolü** analiz etti, `36` hisseyi incelemedi; Midas `$205,30` tutarını `META` hisse fiyatı sandı (`INVALID`). | **Düşük-Orta** `[AGENT_REPORTED]` |
| **Kimi** (Evren/Haber) | `KIMIIS_11122026.md` | `62.090 B` / `302` / `e635e12d...` | Şirket, Evren & Red-Flag | 10.12.2026 (46 sembol) | `v7.0` SHA doğruladı; 46 sembolün halka arz tarihleri, S&P500/NYSE ayrımları ve kırmızı bayraklarını en kapsamlı çıkaran rapor. | **Yüksek** `[AGENT_REPORTED]` |
| **Z.ai** (Risk Yönetimi) | `ZAIIS_11122026.md` | `83.153 B` / `1.153` / `4198b797...` | Portföy Risk Denetimi | 10.12.2026 | `ARFEZ_AI_v7.0.md` yerine **v6.2.1 A7 belgesini** baz aldı; `META`yı `-%68,88` sanarak sahte `Kill Switch L3` alarmı üretti. | **Orta-Düşük** `[AGENT_REPORTED]` |
| **Claude** (Sistem Uyumu) | `CLOUDEIS_11122026.md` | `17.177 B` / `161` / `99d227bc...` | Mimari & Kural Uyumu | `v7.0` statik denetim | `P1-001..P1-012` arası 12 şartname/prototip kusurunu, Midas `$3` komisyon darbesini (`%2,29`) ve `BUY` kilidini kusursuz kanıtladı. | **Yüksek** `[AGENT_REPORTED]` |

---

## BÖLÜM 3 — ÇELİŞKİ VE DOĞRULAMA TABLOSU

| # | Çelişki Konusu | Ajan Pozisyonları | Bağımsız Doğrulama / Hesaplama | A0 Kararı |
|---|---|---|---|---|
| 1 | **`META` `-%68,88` Kriz Zararı vs Parça Hisse** | **Z.ai:** `-%68,88 (-$454,50)` kayıp, `Kill Switch L3`. **Qwen:** `TECHNICAL_DATA_INVALID`. **Gemini / Zhipu / Claude:** Parça hisse (`~0,31 adet`). | 10.12.2026 canlı fiyatı: `META` 09.12 kapanışı `$651,17`, 10.12 seansı `%3+` yükselişle **`~$665–670`** `[PRIMARY_SOURCE]`. `$205,30 / $665 ≈ 0,3087 adet` ve Midas maliyeti `$659,80` birim maliyettir → gerçek durum **yaklaşık `+%0,8` hafif kâr** `[CALCULATED]`. | **Z.ai’nin `-%68,88` / `Kill Switch` tezi ÇÜRÜTÜLDÜ.** |
| 2 | **`ASELSAN` ve `₺93.768,80` TRY Özeti Tutarsızlığı** | **Gemini:** `ASELSAN`’ı `₺93.768,80` içinde sayıp payını `%13,8` aldı. **Zhipu & Z.ai:** Aritmetik imkânsızlık tespit etti. | `$1.875,27` (ABD nakit + hisse) × 10.12 kuru `₺51,10` = **`₺95.826,30`** (tek başına `₺93.768,80`’den büyük) `[PRIMARY_SOURCE][CALCULATED]`. `ASELSAN` 10.12 fiyatı `₺345–348,25` (`~37 lot ≈ ₺12.800–12.940`) eklenince gerçek konsolide portföy **`~₺108.780 ($2.129)`** olur `[CALCULATED]`. | **Gemini’nin TRY tabanı HATALI; `ASSET_RECONCILIATION_CONFLICT` geçerli.** |
| 3 | **Kasım 2026 ABD TÜFE (CPI) Zamanlaması** | **Grok:** *"CPI bugün açıklanacak"* (eski kesim). **Zhipu / Z.ai / Gemini:** CPI açıklandı (`-0,1% MoM`). | BLS 10.12.2026, 08:30 ET (16:30 TRT) bülteni: Manşet **`-%0,1 MoM / +%3,7 YoY`** (benzin `-8,6%`), Çekirdek **`+%0,2 MoM / +%2,9 YoY`**, Barınma `+%0,4 MoM` `[PRIMARY_SOURCE]`. | **Grok raporu bayat (`STALE_MACRO_CUTOFF`); BLS verisi esas alındı.** |
| 4 | **`CRWV` Geçmiş Süresi (`252` gün) vs Temel Red** | **Gemini:** `CRWV` `< 252 işlem günü` nedeniyle elendi dedi. **Kimi:** `28.03.2025` IPO (~`430` işlem günü) dedi. | Bağımsız doğrulama: CoreWeave (`CRWV`) halka arzı **28 Mart 2025 (Nasdaq)** `[PRIMARY_SOURCE]`. 10.12.2026 itibarıyla ~20,5 ay (`> 425` işlem günü ≥ `252`). Ancak devasa borç (`~$46,9B` taahhüt/borç ve ağır faiz gideri) ve zarar nedeniyle temel `RED_FLAG` taşır `[PRIMARY_SOURCE]`. | **Gemini’nin `<252g` gerekçesi YANLIŞ; `CRWV` temel/bilanço riskinden elenir.** |
| 5 | **`CLS`, `CCJ`, `ALH` İçin `76.7.1` Evren Uygunluğu** | **Gemini:** `CLS` (#3), `CCJ` (#4), `ALH` (#5) için doğrudan `BUY_CANDIDATE` verdi. **Kimi:** NYSE + S&P500 dışı olduklarını raporladı. | `Bölüm 76.7.1` kanonik evreni **`NASDAQ + S&P 500` bileşenleri** ile sınırlıdır `[CANONICAL]`. `CLS`, `CCJ`, `ALH` (IPO `09.10.2025`, NYSE) **NYSE’de işlem görmekte ve S&P 500 bileşeni değildir** `[PRIMARY_SOURCE]`. | **Kanonik `ARFEZ v7.0` kapsamında `UNIVERSE_OUT_OF_SCOPE` sayılırlar.** |
| 6 | **`GOOGL` ve `SKHY` Gün İçi Yön Çelişkisi** | **Gemini:** `GOOGL` (`-$3,46`), `SKHY` (`-%2,74`) zayıf dedi. **Qwen:** `GOOGL` `BULLISH`. **Midas:** `SKHY` `+$4,56 (+%2,29)`. | 10.12.2026 canlı verisi: `GOOGL` önceki gün `$282,54` kapanış sonrası seans içi `$277,70–$284,16` dalgalandı; `SKHY` `$127,81–$133,99` aralığında **`~$133,79` seviyesine toparlandı** `[PRIMARY_SOURCE]`. | **Gemini’nin `SKHY -%2,74` okuduğu anlık veri Midas `+%2,29` anlık yükselişiyle güncelliğini yitirmiştir.** |
| 7 | **`MU` Alım Adaylığı vs Karartma ve Lot Sınırı** | **Gemini:** Seçici büyüme. **Grok/Qwen:** Bearish / HBM pay kaybı. **Zhipu/Kimi/Claude:** `17.12` bilanço karartması + fiyat > %7 sınırı. | `MU` 10.12 fiyatı **`~$739,08`** (önceki `$768`), bilanço tarihi `17.12.2026` (**5 iş günü — `<14g` veya karartma penceresi**) `[PRIMARY_SOURCE]`. Tam hisse alımında tek pay `$739 > $131,27` (%7 tavan); Midas parçalı alımda bile bilanço öncesi giriş kural dışıdır `[CALCULATED]`. | **`MU` bugün `WAIT / BLACKOUT_AND_SIZE_BLOCKED`.** |
| 8 | **Resmi `BUY` Çıktısı Olup Olmadığı** | **Gemini:** 5 adet alım adayı (`ETR, XEL, CLS, CCJ, ALH`) önerdi. **Claude / Z.ai:** Kanonik motor yok, alım kilidi aktif. | `0` `.py` dosyası, `ENABLE_CAPITAL_ROTATION: false`, `PHASE_1_CORE_ONLY: true`, Midas `$3` round-trip komisyon (`%2,29` drag > `%0,2` marj) `[CANONICAL][CALCULATED]`. | **Resmi motor `WAIT`; pozitif öneriler yalnızca A0 manuel/koşullu değerlendirmedir.** |

---

## BÖLÜM 4 — PİYASA VE MAKRO REJİMİ

| Gösterge | Güncel Veri (10.12.2026, ~18:30 TRT) | Yorum & Kanonik Etki |
|---|---|---|
| **Fed Politika Faizi** | `%4,00 – %4,25` (`+25 bps` şahin artırım, 2027 artırım sinyali) `[PRIMARY_SOURCE]` | Iskonto oranlarını yukarıda tutarak uzun durasyonlu, zarar eden ve yüksek çarpanlı yazılım/AI hisselerinde değerleme sıkışması yaratıyor `[INFERENCE]`. |
| **ABD 10Y Tahvil Faizi (`US10Y`)** | `%4,94 – %4,99` `[PRIMARY_SOURCE]` | `~%5` eşiğine dayanmış risksiz getiri; `%5` altı kaldıraçsız nakdin (`T-BILL_4W`) fırsat değerini ciddi biçimde artırıyor `[CALCULATED]`. |
| **ABD Kasım 2026 TÜFE (`CPI`)** | Manşet **`-%0,1 MoM / +%3,7 YoY`**; Çekirdek **`+%0,2 MoM / +%2,9 YoY`** (Barınma `+%0,4`, Enerji `-%4,6`) `[PRIMARY_SOURCE]` | Manşet gerilemesi benzin düşüşünden (`-%8,6`) kaynaklıdır; çekirdek ve barınma yapışkanlığı sürdüğünden Fed güvercinleşmesi erken değildir `[INFERENCE]`. |
| **Volatilite (`VIX`) & Endeks** | `VIX ~20,64 – 21,40`; S&P 500 `~7.258` yatay/temkinli `[PRIMARY_SOURCE]` | `VIX > 20` bandı normal düşük-volatilite (`TREND`) rejiminden çıkıldığını gösterir `[OBSERVED]`. |
| **USD/TRY & Türkiye Riski** | `USD/TRY ~₺51,10` `[PRIMARY_SOURCE]` | Döviz bazlı varlıkları TL karşısında korur ancak kur hareketi TRY konsolidasyonunda volatilite yaratır `[INFERENCE]`. |
| **A0 Makro Rejim Hükmü** | **`TRANSITION / HIGH_VOLATILITY`** (Risk Bütçesi: Defansif/Seçici) `[INFERENCE]` | Kademeli, düşük beta ve bilanço nakit akışı güçlü sektörler (ör. regüle elektrik şirketleri) öne çıkar; agresif yüksek-beta teknoloji kovalaması cezalandırılır `[INFERENCE]`. |

---

## BÖLÜM 5 — MEVCUT PORTFÖY KARARLARI

**Temel Metrik ve Ağırlık Tablosu (`[OBSERVED][CALCULATED]`):**  
*(Not: ABD baz toplamı `$1.875,26`; konsolide yaklaşık taban `$1.875,26 + ₺12.940/51,10 + ₺14,26/51,10 ≈ $2.128,77 / ₺108.780` olarak hesaplanmıştır. Midas’taki lot adetleri mevcut `0` lot bilgisi nedeniyle canlı birim fiyattan türetilmiş yaklaşımdır.)*

| Varlık | Midas Değer | Birim Maliyet vs Canlı Fiyat | Yaklaşık Adet `[CALCULATED]` | ABD Portföy Payı | Konsolide Pay (`~₺108,8k`) | `7%` Sınır Durumu | A0 Kararı |
|---|---|---|---|---|---|---|---|
| **`GOOGL`** | `$286,93` | Maliyet `$286,90` / Canlı `~$278,9–284,2` | `~1,02–1,03` | `%15,30` | `~%13,48` | **BREACH** (`>%7`) | **`HOLD`** |
| **`DDOG`** | `$263,19` | Maliyet `$182,61` / Canlı `~$186,3–188,9` | `~1,40–1,41` | `%14,03` | `~%12,36` | **BREACH** (`>%7`) | **`TRIM_CANDIDATE`** |
| **`META`** | `$205,30` | Maliyet `$659,80` / Canlı `~$665–671` | `~0,31` | `%10,95` | `~%9,64` | **BREACH** (`>%7`) | **`HOLD`** |
| **`SKHY`** | `$204,12` | Maliyet `$127,18` / Canlı `~$130,1–133,8` | `~1,53–1,57` | `%10,88` | `~%9,59` | **BREACH** (`>%7`) | **`TRIM_CANDIDATE`** |
| **`ASELSAN`** | `~₺12.800–12.940` | Canlı `₺345–348,25` (`~37 lot`, maliyet `MISSING`) | `~37 lot` `[AGENT_REPORTED]` | Hariç | `~%11,90` | **BREACH** + Scope Dışı | **`HOLD_WITH_CAUTION`** |
| **USD Nakit** | `$915,72` | `$1,00` | N/A | `%48,83` | `~%43,02` | Hedef Park: `T-BILL_4W` | **`HOLD` (Kalkan)** |
| **TL Nakit** | `₺14,26` (`$0,28`) | N/A | N/A | Hariç | `%0,01` | Önemsiz artık | **`WAIT`** |

### Pozisyon Bazlı Ayrıntılı Değerlendirme

1. **`GOOGL` (Alphabet Inc.) — `HOLD`** `[CANONICAL][PRIMARY_SOURCE][CALCULATED]`
   - *Resmi ARFEZ Statüsü:* `INSUFFICIENT_DATA` (ATR(14), ADV20, `S_Trend/S_Mom` yok; ağırlık `%15,30 > %7` `BREACH`).
   - *Kalite & Tez:* Portföydeki en sağlam temel bilanço (yüksek net nakit, ~%30+ faaliyet marjı, Search + YouTube + Google Cloud nakit motoru) `[PRIMARY_SOURCE]`. Maliyet (`$286,90`) ve canlı fiyat (`~$279–284`) arasında neredeyse başa baş (`~-%1` ile `-%2,4` arası) seviyededir `[CALCULATED]`.
   - *Risk & Aksiyon:* Ana risk portföy içi %15,30 ağırlık ve AI/reklam harcama döngüsüdür `[INFERENCE]`. Panik satış gerektiren bilanço bozulması yoktur; çekirdek uzun vadeli pozisyon olarak **tutulur (`HOLD`)**, yalnızca ABD-Tech yoğunlaşması azaltılmak istenirse `%7–10` bandına ileride kademeli dengelenebilir `[INFERENCE]`.

2. **`META` (Meta Platforms) — `HOLD`** `[PRIMARY_SOURCE][CALCULATED]`
   - *Resmi ARFEZ Statüsü:* `INSUFFICIENT_DATA` (`%10,95 > %7` `BREACH`).
   - *Düzeltme & Gerçek Durum:* **Z.ai’nin `-%68,88` zarar alarmı yanlıştır.** `~0,31` parça hisse ile maliyet (`$659,80`) ve güncel fiyat (`~$665+`) neredeyse başa baş/hafif kârdadır `[PRIMARY_SOURCE][CALCULATED]`.
   - *Kalite & Aksiyon:* Dev nakit üretimi ve AI destekli reklam verimliliği sürerken tek ana risk Reality Labs + yüksek AI CapEx yüküdür `[PRIMARY_SOURCE]`. Satış gerekçesi yoktur (**`HOLD`**), ancak yeni ekleme de yapılmaz (`%7` sınırı zaten aşılmış) `[INFERENCE]`.

3. **`DDOG` (Datadog) — `TRIM_CANDIDATE`** `[PRIMARY_SOURCE][CALCULATED][INFERENCE]`
   - *Resmi ARFEZ Statüsü:* `INSUFFICIENT_DATA` (`%14,03 > %7` `BREACH`).
   - *Neden Azaltım Adayı?* Son dönemde `%8+` tepki rallicikleriyle maliyeti `$182,61` üzerinde hafif/orta kârda (`~$186–189`) olmasına karşın **%4,95+ tahvil faizi rejiminde** GAAP kârlılığı sınırlı/pahalı çarpanlı (`Forward/Trailing P/E` ve SBC baskısı yüksek) bulut gözlemlenebilirlik hissesidir `[PRIMARY_SOURCE]`. Zhipu ve Claude bulgularına göre `VIX > 20` ve yüksek faiz ortamında portföydeki en yüksek değerleme hassasiyetine sahiptir `[AGENT_REPORTED][INFERENCE]`.
   - *Aksiyon:* Acil panik çıkışı değil, kârdayken yoğunlaşmayı (`%14 → ~%7` civarına) ve AI/Bulut betasından kâr realizasyonunu amaçlayan **`TRIM_CANDIDATE`** (veya pozisyonu yarı yarıya hafifletme adayı; ancak Midas `$1,50` satış komisyonu `$130` altı küçük parçalarda yüksek yüzde maliyet doğurduğundan tek hamlede yarı küçültme `~$130` satışı veya bütün tutma tercihi Midas lot teyidine göre yapılmalıdır) `[CALCULATED][INFERENCE]`.

4. **`SKHY` (SK hynix ADR) — `TRIM_CANDIDATE`** `[CANONICAL][PRIMARY_SOURCE][INFERENCE]`
   - *Resmi ARFEZ Statüsü:* **`MIN_HISTORY_DAYS` İhlali** (`10.07.2026` Nasdaq ADS listelemesi ≈ `107` işlem günü `< 252` gün kanonik şartı `[CANONICAL][PRIMARY_SOURCE]`). Ayrıca düşük ADR likiditesi ve yüksek gap/döngüsel bellek (HBM) riski taşır `[AGENT_REPORTED]`.
   - *Aksiyon:* Maliyet `$127,18` karşısında canlı fiyat `~$133,79` ile **`~+%5` civarı kârdadır** `[PRIMARY_SOURCE][CALCULATED]`. Bu kâr yastığı varken hem `252` gün evren dışı/düşük likidite kusurunu azaltmak hem de `17.12` Micron bilançosu öncesi HBM bellek yoğunlaşmasını hafifletmek için **birincil azaltım adayıdır (`TRIM_CANDIDATE`)**; kalıcı çıkış yerine kademeli kâr koruması ve sıkı izleme uygulanmalıdır `[INFERENCE]`.

5. **`ASELSAN` (`ASELS.IS`) — `HOLD_WITH_CAUTION`** `[PRIMARY_SOURCE][CALCULATED][MISSING_DATA]`
   - *Resmi ARFEZ Statüsü:* `UNIVERSE_OUT_OF_SCOPE` (BIST hissesi; ARFEZ v7.0 yalnızca `NASDAQ / S&P 500` ABD evreni için kalibre edilmiştir `[CANONICAL]`).
   - *Durum & Eksik Veri:* 10.12.2026 günü `₺343,25–352,50` aralığında işlem görüp `~₺345–348,25` bölgesinde seyretmektedir `[PRIMARY_SOURCE]`. Maliyet fiyatı ve Midas ekranındaki kesin lot sayısı teyit edilmemiştir (`MISSING_DATA`) `[OBSERVED]`.
   - *Aksiyon:* Savunma elektroniği sipariş birikimi ve TRY bazında hedge işlevi güçlüdür; ancak ARFEZ otomatik risk/stop kurallarına tabi olmadığından ve enflasyon muhasebesi / TL reel faiz riski taşıdığından **`HOLD_WITH_CAUTION`** ile ayrı BIST kotasında izlenmelidir `[INFERENCE]`.

6. **USD Nakit (`$915,72`) & TL Nakit (`₺14,26`)** `[CANONICAL][OBSERVED]`
   - **USD Nakit (`%48,83` ABD payı):** Mevcut yüksek volatilite ve `~%5` tahvil faizi ortamında portföyün **en değerli koruma kalkanıdır**. `PHASE_1_CORE_ONLY = true` ve `ENABLE_CAPITAL_ROTATION = false` gereği kanonik olarak kısa vadeli risksiz getiriye (**`T-BILL_4W`**) park edilmelidir `[CANONICAL]`.
   - **TL Nakit (`₺14,26`):** İşlem yapılabilir ölçek dışındadır (`WAIT`) `[CALCULATED]`.

---

## BÖLÜM 6 — TAKİP LİSTESİ EVREN FİLTRESİ (41 SEMBOL TAM DENETİMİ)

Kanonik `Bölüm 76.7.1` ve `EK-F` kuralları: `MIN_PRICE_USD >= $5,00`, `MIN_ADV_USD >= $20M`, `MIN_HISTORY_DAYS >= 252 işlem günü`, **`NASDAQ` / `S&P 500` bileşenleri**, ETF hariç, aktif M&A / yüksek kırmızı bayrak hariç `[CANONICAL]`. *(Not: Tüm semboller için resmi canlı 20 günlük `ADV_20` serisi yerel depoda bulunmadığından likidite teyidi ajan raporları ve ikincil piyasa verilerine dayalıdır `[MISSING_DATA]`.)*

| Kategori / Durum | Semboller (`41` Adet Tam Kapsam) | Temel Eleme / Sınır Gerekçesi |
|---|---|---|
| **A. Evren & Temel Kalite Kriterine En Yakın S&P 500 / Nasdaq Adayları (9)** | `ETR`, `XEL`, `LNT`, `AEE`, `CRM`, `COF`, `INTC`, `MCHP`, `TTMI` | `ETR`, `XEL`, `LNT`, `AEE`, `CRM`, `COF`, `INTC`, `MCHP` **S&P 500** bileşenidir (`>= 252g`, `>$5`) `[PRIMARY_SOURCE]`. `TTMI` **Nasdaq** bileşenidir (`~$64–66`) ve savunma/veri merkezi PCB büyümesine sahiptir; ancak `ADV20` resmi kontrolü şarttır `[AGENT_REPORTED]`. |
| **B. S&P 500 Bilanço / Zamanlama Blokajlı (1)** | `MU` (`~$739,08`) | S&P 500 & Nasdaq bileşeni olmasına karşın **`17.12.2026` bilanço karartması (5 iş günü)** + tam payda `$739 > $131,27 (%7)` `SIZE_BLOCKED` engeli vardır `[PRIMARY_SOURCE][CALCULATED]`. |
| **C. Evren Dışı (`UNIVERSE_OUT_OF_SCOPE`) — NYSE Non-S&P 500 / Borsa & ETF (15)** | **NYSE non-S&P500:** `CLS` (`~$191–203`), `CCJ` (`~$64–65`), `ITT`, `ALH` (IPO `09.10.2025`, `~295g`), `OGE`, `AA`, `TPG`, `CRBG`, `BWA`, `NATL`, `BGC`, `TE`, `BXMT`, `CG`*(Nasdaq ama alt-varlık yönetimi/kredi riski — S&P500 dışı)* <br>**ETF:** `EMXC` | `CLS`, `CCJ`, `ITT`, `ALH`, `OGE`, `AA`, `TPG`, `CRBG`, `BWA`, `NATL`, `BGC`, `TE`, `BXMT` NYSE’de işlem görür ve **S&P 500 bileşeni değildir** (Kimi doğrulaması + 10.12 S&P kontrolü) `[PRIMARY_SOURCE][AGENT_REPORTED]`. `EMXC` ETF olduğu için tekil hisse motoru kapsamı dışındadır `[CANONICAL]`. *(Not: `CLS`, `CCJ`, `ITT` temel açıdan güçlü olsa da kanonik `76.7.1` filtresi dışındadır!)* |
| **D. `< 252` İşlem Günü İhlali (4)** | `SUNB` (NYSE `02.03.2026` geçiş — `~195g`), `DPC` (NYSE `25.06.2026` IPO — `~117g`), `YARW` (Nasdaq `28.07.2026` ters birleşme — `~94g`), `ACCV` (Nasdaq `30.09.2026` IPO — `~50g`) | Tamamı `MIN_HISTORY_DAYS >= 252` kanonik şartını ihlal eder (`SUNB` ve `DPC` ayrıca NYSE non-S&P500) `[PRIMARY_SOURCE]`. |
| **E. Temel / Red-Flag / Likidite Riskli veya Yetersiz Veri (12)** | `CRWV` (Nasdaq `28.03.2025` IPO `>425g` ama `~$46,9B` borç/ağır faiz zarar `RED_FLAG`), `GLXY` (`16.05.2025` Nasdaq kripto/beta + yüksek dalga), `VRNS` (`<` veya marj/kâr zayıflığı + siber yeniden yapılanma), `SYNA`, `CENX`, `SONO`, `RUN` (yüksek borç/negatif FCF solar), `ABCL` (biyoteknoloji klinik zarar/düşük fiyat riski), `OGN` (yüksek borçlu pharma spin-off / zayıf trend), `ACHR` (pre-revenue eVTOL yüksek nakit yakımı), `PAYO` (küçük/orta ölçek fintech), `BCBP` (küçük ölçek bölgesel banka — yüksek likidite/ADV riski) | Çoğunluğu ya kalıcı zarar / borç stresi (`CRWV, RUN, ACHR, ABCL, OGN`) ya da `MIN_ADV_USD >= $20M` / kurumsal derinlik şüphesi (`BCBP, SONO, CENX, SYNA, PAYO`) taşımaktadır; bu nedenle **`WAIT` / `INSUFFICIENT_DATA` / `RED_FLAG`** ile elenir `[PRIMARY_SOURCE][AGENT_REPORTED]`. |

---

## BÖLÜM 7 — YENİ ALIM ADAYLARI

### 7.1. Kanonik ARFEZ v7.0 Resmi Sinyali
**Sonuç: HİÇBİR SEMBOL İÇİN AKTİF RESMİ `BUY` SİNYALİ YOKTUR (`WAIT("DETERMINISTIC_ENGINE_OFFLINE")`).** `[CANONICAL]`  
Gerekçeler:
1. Çalışan `.py` hesaplama motoru ve PIT veri seti (`ATR(14)`, `ADV20`, `OOS` kalibre `P50` hedefi) yoktur `[OBSERVED]`.
2. `ENABLE_CAPITAL_ROTATION: false` ve `PHASE_1_CORE_ONLY: true` kilitleri aktiftir `[CANONICAL]`.
3. Mevcut `$1.875,26` ABD sermayesinde `%7` maksimum pozisyon sınırı **`$131,27`** tutarındadır. Midas `$1,50` alış + `$1,50` satış = **`$3,00` sabit komisyon**, `$131,27` tutarlı bir işlemde **`%2,29` sabit sürtünme** yaratır (`MIN_EDGE_SAFETY_MARGIN = %0,20` sınırının **11 katından fazla**) `[CALCULATED]`.

### 7.2. Bağımsız A0 Öncelikli Aday Sıralaması (Manuel & Koşullu Değerlendirme)
*(Yalnızca mevcut portföyün %51 Tech/AI yoğunlaşmasını dengeleyecek düşük korelasyonlu, kaliteli S&P 500 / Nasdaq şirketleri filtrelenmiştir. Bugünkü `%4,95+` tahvil faizi ve `$3` komisyon sürtünmesi nedeniyle agresif piyasa alımı değil **koşullu / komisyon-verimli tutar (ör. kademeli veya tekil ≥$250–300 lot bütçesi kullanıcı onayıyla) veya `WATCHLIST`** yaklaşımı uygulanır.)*

| Sıra | Sembol | Durum Sınıflandırması | Canlı Fiyat (10.12) | A0 Gerekçesi, Avantaj & Risk | Geçersizleşme / Giriş Şartı |
|---|---|---|---|---|---|
| **1** | **`ETR`** (Entergy Corp.) | **`CONDITIONAL_BUY_CANDIDATE`** | `~$106,00 – $106,31` `[PRIMARY_SOURCE]` | **S&P 500 regüle elektrik devi.** Veri merkezi güç talebi (Gulf South endüstriyel yük artışı) ile büyüyen tek defansif-yapısal hisse; portföydeki Tech/AI yoğunlaşmasıyla düşük korelasyonlu `[PRIMARY_SOURCE][INFERENCE]`. **Risk:** Yüksek sermaye harcaması ve `%5` tahvil faizine duyarlılık. | **Şart:** `$103–$106` destek bölgesinde tutunma; `US10Y` `%5,10` üzerine kırmamalı. **İptal:** `$99` altı kapanış. |
| **2** | **`XEL`** (Xcel Energy) | **`CONDITIONAL_BUY_CANDIDATE`** | `~$79,29 – $80,11` `[PRIMARY_SOURCE]` | **S&P 500 regüle elektrik & yenilenebilir altyapı.** `ETR`’ye benzer veri merkezi yük teması, daha düşük fiyatlı birim lot (`~$80`) `[PRIMARY_SOURCE]`. **Risk:** Orman yangını/hukuki sorumluluk yükümlülüğü ve regülasyon tarifesi gecikmeleri `[AGENT_REPORTED]`. | **Şart:** `$77–$80` bandında kalıcılık + sektör içi tekil seçim (`ETR` veya `XEL` — ikisi birden alınmamalı, sektör `%25` sınırı). **İptal:** `$74` altı kırılım. |
| **3** | **`ITT`** *(Evren Dışı)* / **`LNT`** *(S&P 500)* | **`WATCHLIST`** (`ITT`: `UNIVERSE_OUT_OF_SCOPE`) | `LNT ~$72,5–73,6` `[PRIMARY_SOURCE]` | `LNT` ve `AEE` (`~$111`), `ETR/XEL` yedekleri olarak izlenir. `ITT` güçlü sanayi/savunma marjına sahip olsa da **NYSE non-S&P 500** olduğu için kanonik evren dışındadır `[PRIMARY_SOURCE]`. | Yalnızca `ETR/XEL` giriş vermezse ikincil aday. |
| **4** | **`TTMI`** (TTM Tech.) | **`WATCHLIST`** | `~$63,79 – $65,56` `[PRIMARY_SOURCE]` | Nasdaq’ta işlem görür, savunma & yüksek katmanlı AI PCB talebinden yararlanır `[PRIMARY_SOURCE]`. Ancak portföydeki yarı iletken/donanım (`SKHY`) faktörünü azaltmaz ve `ADV20 >= $20M` teyidi gerekir `[MISSING_DATA]`. | `SKHY` azaltımı gerçekleşip `ADV20` doğrulandıktan sonra `$60–$63` geri çekilmesinde değerlendirilir. |
| **5** | **`CRM` / `COF`** | **`WATCHLIST`** | `CRM ~$174,77` / `COF ~$174–176` `[PRIMARY_SOURCE]` | `CRM` yazılım değerlemesi makulleşse de mevcut `DDOG` yazılım/bulut temasını artırır `[INFERENCE]`. `COF` (Discover birleşmesi sonrası kredi döngüsü) yüksek faizde kredi karşılığı (delinquency) riski taşır `[INFERENCE]`. | Makro faiz/tüketici kredi bozulmasının durulması beklenir (`WAIT` / `WATCHLIST`). |
| **6** | **`CLS` / `CCJ` / `ALH`** | **`UNIVERSE_OUT_OF_SCOPE`** | `CLS ~$191–203`, `CCJ ~$64–65` `[PRIMARY_SOURCE]` | **Gemini’nin #3/#4/#5 önerisi kanonik `76.7.1` ile reddedildi** (üçü de NYSE non-S&P 500; ayrıca `CLS` `~%190+` AI donanım betası portföy Tech riskini patlatır) `[CANONICAL][PRIMARY_SOURCE]`. | Ayrı manuel BIST/NYSE-Dışı sepet açılmadıkça ARFEZ evreninde yasak. |
| **7** | **`MU`** | **`WAIT`** (`BLACKOUT`) | `~$739,08` `[PRIMARY_SOURCE]` | `17.12.2026` bilanço karartması (5 iş günü) + tam hisse boyut kısıtı. | Bilanço sonrası (`18.12+`) gap ve `SKHY` temizliği sonrası yeniden puanlanır. |

---

## BÖLÜM 8 — NAKİT VE PORTFÖY DAĞILIMI

1. **Nakit Ne Zaman ve Nasıl Kullanılmalıdır?** Bugün `VIX > 20`, `US10Y ~%4,96` ve `ENABLE_CAPITAL_ROTATION: false` iken **`$915,72` nakdin tamamı harcanmamalıdır** `[CANONICAL][PRIMARY_SOURCE]`. Nakit yalnızca kademeli ve defansif çeşitlendirme için (maksimum ilk aşamada **`$130–260`** bandı, kalan **`~$655–785` rezerv**) kullanılmalıdır `[INFERENCE]`.
2. **Ne Kadarı Korunmalıdır?** Kanonik `PHASE_1_CORE_ONLY = true` uyarınca boşta kalan serbest nakit **`T-BILL_4W`** (`~%4–5` risksiz getiri) benzeri kısa vadeli nakit enstrümanında korunmalıdır (`%35–45` nakit tamponu yüksek volatilite rejiminde idealdir) `[CANONICAL][INFERENCE]`.
3. **Kademeli Alım Mantıklı mı?** Evet, ancak **Midas `$1,50 + $1,50 = $3,00` sabit komisyon tuzağına** dikkat edilmelidir! `[CALCULATED]` Eğer yalnızca `$65`’lık mikro dilimler alınırsa round-trip komisyon **`%4,62`** maliyet doğurur ki bu kâr beklentisini yutar `[CALCULATED]`. Bu nedenle `$131,27` (%7 kanonik tavan) altı çok küçük parçalar yerine, **`OWNER_DECISION_REQUIRED`** kapsamında ya tek kademeli `~$131` (maliyet `%2,29` drag — hâlâ yüksek!) ya da portföy konsolide tabanı (`~$2.129`) veya yeni nakit eklemesi ile **`~$200–250`** verimli tek dilim düşünülmelidir `[CALCULATED][OWNER_DECISION_REQUIRED]`.
4. **Hisse Sayısı Artırılmalı mı?** Mevcut 4 ABD Tech hissesi yanına **1 veya en fazla 2 adet** düşük korelasyonlu defansif hisse (`ETR` veya `XEL` gibi tek bir Utility) eklemek çeşitlendirmeyi artırır; `5–6` üzeri hisse sayısı Midas komisyonu ve `$1.875` sermaye ölçeğinde **aşırı parçalanma (`over-fragmentation`)** yaratır `[CALCULATED][INFERENCE]`.
5. **Mevcut Pozisyonlara Ekleme Yapılmalı mı?** **HAYIR.** Dört ABD hissesi de (`%10,88–%15,30`) halihazırda `MAX_POSITION_WEIGHT (%7)` sınırını aşmış durumdadır; hiçbirine ekleme yapılamaz `[CANONICAL][CALCULATED]`.
6. **Önce Mevcut Portföy mü Düzenlenmeli, Yeni Alım mı Yapılmalı?** **Önce mevcut portföy temizlenmeli / dengelenmelidir** (`SKHY` ve `DDOG` kademeli azaltımı). Aynı anda hem `DDOG`/`SKHY` tutup hem yeni teknoloji/sanayi (`TTMI, CLS`) almak portföy beta ve faktör yoğunlaşmasını (`%51,17 → >%60`) kötüleştirir `[INFERENCE]`.

---

## BÖLÜM 9 — RİSK VE STOP DEĞERLENDİRMESİ

> **Kritik Uyarı:** Yerel çalışma alanında OHLCV serisi, `ATR(14)`, `son_higher_low`, `Wick_Penetration_60d` ve `Spread_avg` bulunmadığından **hiçbir hisse için resmi `ARFEZ v7.0 Bölüm 79` Stop_active_long, Chandelier Exit veya Profit Floor hesaplanamaz** `[CANONICAL][MISSING_DATA]`. `ENABLE_ASYMMETRIC_TPSL: false` iken klasik `max(Stop_ATR_long, Stop_struct_long)` kuralı geçerlidir `[CANONICAL]`. Aşağıdaki seviyeler resmi motor çıktısı değil, **analitik referans/geçersizleşme bölgeleridir** `[ASSUMPTION]`:

| Pozisyon | Resmi Motor Stop (`Bölüm 79`) | Analitik Referans / Destek ve Geçersizleşme Bölgesi `[PRIMARY_SOURCE][INFERENCE]` | Ana Stres Riski |
|---|---|---|---|
| **`GOOGL`** (`~$279–284`) | `MISSING_DATA` (ATR14 yok) | Yakın destek `$274–$277` (10.12 gün içi dip `$277,70`); yapısal bozulma eşiği **`$265`** altı haftalık kapanış. | AI Arama/Rekabet & Antitröst başlık riski |
| **`META`** (`~$665`) | `MISSING_DATA` (ATR14 yok) | Önceki kapanış `$651`; ana yapısal destek/geçersizleşme **`$615–$625`** altı. | AI CapEx geri dönüş gecikmesi |
| **`DDOG`** (`~$186–189`) | `MISSING_DATA` (ATR14 yok) | 08.12 ralli öncesi taban `~$172–$175`; **`$168`** altı kırılımda momentum bozulur. | Yüksek değerleme + `US10Y ~%5` sıkıştırması |
| **`SKHY`** (`~$133,8`) | `MISSING_DATA` (`<252g` kapsam dışı) | 10.12 gün içi dip `$127,81` / maliyet `$127,18`; **maliyet (`$127`) altında kâr korunmalı / azaltım tetiklenmeli**. | HBM bellek döngüsü + `17.12` MU bilançosu gap riski |
| **`ASELSAN`** (`~₺346–348`) | `UNIVERSE_OUT_OF_SCOPE` | 10.12 gün içi dip `₺343,25`; **`₺325–₺330`** altı trend zayıflaması (`MISSING_DATA` lot/maliyet). | BIST genel satış & TL reel faiz baskısı |

**Stres Testi Özeti (A0 Değerlendirmesi):** Tüm 4 ABD hissesi pozitif korelasyonlu **Tech/AI-Cloud** kümesindedir `[INFERENCE]`. Nasdaq-100’de `%10`’luk bir düzeltme, portföy beta çarpanı (`~1,2–1,4`) nedeniyle USD hisse bacağında `~-%12` ila `-%14` (`~$115–135`), ABD toplam portföyünde ise nakit tamponu sayesinde `~-%6` civarı geri çekilme yaratır `[CALCULATED][ASSUMPTION]`. Mevcut `Kill Switch` metrikleri (portföy zirvesi, günlük kayıp, `VaR_95`, `VaR_99`) veri eksikliğinden doğrulanamamıştır `[MISSING_DATA]`.

---

## BÖLÜM 10 — ARFEZ v7.0 UYGUNLUK DENETİMİ

Claude (`CLOUDEIS_11122026.md`) ve kanonik `ARFEZ_AI_v7.0.md` denetiminden doğrulanan sistem durumu `[CANONICAL][AGENT_REPORTED]`:

1. **Aktif Güvenlik ve Çekirdek Kilitleri (`EK-F`):**
   - `PHASE_1_CORE_ONLY: true`, `LIVE_EXECUTION_ALLOWED: false`, `AUTO_EXECUTE_DEFAULT: false`, `ENABLE_PYRAMIDING: false`, `ENABLE_ASYMMETRIC_TPSL: false`, `ENABLE_CAPITAL_ROTATION: false`, `ENABLE_S_VOLUME_INST: false`, `ENABLE_S_VALUATION: false` `[CANONICAL]`.
   - Bu kilitlerin hiçbiri kaldırılmadan **canlı/otomatik al-sat veya rotasyon çalıştırılamaz**.
2. **Mevcut Kanonik İhlaller / Blokajlar:**
   - **Sektör ve Faktör Yoğunlaşması:** Tech/AI ağırlığı ABD portföyünde **`%51,17`**, konsolide tabanda **`%45,07`** (Kanonik sınırlar: Sektör `%25`, AI faktörü `%30` — **`BREACH`**) `[CANONICAL][CALCULATED]`.
   - **Tekil Pozisyon Tavanı:** Mevcut 5 hissenin tümü `MAX_POSITION_WEIGHT (%7)` sınırını aşmaktadır (`%9,59 – %15,30`) `[CALCULATED]`.
   - **Evren ve Geçmiş İhlalleri:** `SKHY` (`~107g < 252g`), `ASELSAN` (BIST dışı kapsam), takip listesindeki `CLS/CCJ/ITT/ALH/...` (NYSE non-S&P 500) ve `SUNB/DPC/YARW/ACCV` (`<252g`) `[CANONICAL][PRIMARY_SOURCE]`.
3. **Teknik Şartname / Prototip P1 Blokajları (`CLOUDEIS_11122026.md` Doğrulaması):**
   - `P1-001` (Collar kümülatif `(MTM-Entry)/Entry` tuzağı), `P1-003` (Chandelier çapasının `PULLBACK` alımlarını 1. günde kesmesi), `P1-005` (`Kill Switch` ertesi sabah sıfırlanması), `P1-006` (`100x` slippage birim çelişkisi), `P1-008` (`execution_mode=DISABLED` iken state mutasyonu), `P1-010` (`LIVE_EXECUTION_ALLOWED` okunmayan düz bool’lar) dahil `12` P1 açık konu ve **`ODR-01..ODR-10` Owner Decisions (`EK-M`)** kapatılmadan yazılım üretime geçirilemez `[CANONICAL][OWNER_DECISION_REQUIRED]`.

---

## BÖLÜM 11 — NİHAİ A0 PORTFÖY KARARI (ÖNCELİK SIRALI AKSİYON PLANI)

| Öncelik | Konu / Sembol | A0 Nihai Kararı | Gerekçe & Kanıt Düzeyi | Bozulma / İptal Koşulu |
|---|---|---|---|---|
| **1** | **Broker & Hesap Mutabakatı (`Midas` + `ASELSAN`)** | **`RECONCILE_FIRST`** (`[MISSING_DATA]`) | Gerçek lot adetleri (`GOOGL, DDOG, META, SKHY, ASELSAN`), `ASELSAN` maliyeti ve `₺93.768,80` vs `~₺108.780` FX farkı kesinleştirilmeden otomatik kural çalıştırılamaz `[CALCULATED]`. | Midas CSV/ekstre mutabakatı tamamlandığında kapanır. |
| **2** | **`SKHY`** (`~$133,8`, `~+%5` kâr) | **`TRIM_CANDIDATE`** (Kademeli azaltım / sıkı takip) | `<252g` evren kuralı ihlali, ADR likidite riski ve `17.12` Micron bilançosu öncesi HBM bellek/Tech yoğunlaşmasını düşürme `[CANONICAL][PRIMARY_SOURCE]`. | Kârdayken `%50–100` azaltım; `$127` maliyet altı günlük kapanışta bekletmeden çıkış. |
| **3** | **`DDOG`** (`~$186–189`, `~+%2–3` kâr) | **`TRIM_CANDIDATE`** (Kademeli azaltım) | `%14,03` ağırlık (`>%7` x2), yüksek değerleme hassasiyeti (`US10Y ~%5`, `VIX > 20`) ve yazılım sektör yoğunlaşması `[PRIMARY_SOURCE][INFERENCE]`. | Yarı pozisyona (`~%7`) indirme; `$168` altı kalıcı kırılımda tam çıkış değerlendirmesi. |
| **4** | **`GOOGL` & `META`** | **`HOLD`** | Güçlü nakit akışı ve bilançolar; zarar paniği yoktur (`GOOGL` başa başa yakın, `META` parça hisse hafif artıda). Temel çekirdek tutulur `[PRIMARY_SOURCE][CALCULATED]`. | `GOOGL < $265` veya `META < $615` kalıcı trend kırılımı. |
| **5** | **`ASELSAN`** | **`HOLD_WITH_CAUTION`** | Güçlü savunma bilançosu, fakat ARFEZ ABD evreni dışı (`UNIVERSE_OUT_OF_SCOPE`) ve maliyet verisi eksik `[CANONICAL][MISSING_DATA]`. | `₺325` altı kırılım veya bilanço bozulması. |
| **6** | **`$915,72` USD Nakit** | **`HOLD` / `T-BILL_4W` Parkı + Seçici Savunma Rezervi** | `%48,83` nakit kalkanı yüksek volatilitede (`VIX > 20`) ve `%5` faizde korunmalıdır; kanonik modda `T-BILL_4W` zorunludur `[CANONICAL]`. | `VIX < 16` ve S&P 500 net yükseliş teyidi gelene kadar toplu nakit harcanmaz. |
| **7** | **Yeni Alım Adayı (`ETR` veya `XEL`)** | **`CONDITIONAL_BUY_CANDIDATE`** (Diğerleri `WATCHLIST` / `WAIT`) | Yalnızca **1 adet** S&P 500 regüle elektrik hissesi (`ETR ~$106` veya `XEL ~$80`), yalnızca `SKHY/DDOG` Tech ağırlığı düşürüldükten **sonra** ve Midas `$3` komisyon eşiği (`>= $200` verimli dilim veya `%2,29` drag kabulü `OWNER_DECISION_REQUIRED`) onaylanırsa değerlendirilir `[PRIMARY_SOURCE][CALCULATED]`. | `US10Y > %5,10` aşımı veya `ETR < $99` / `XEL < $74`. |
| **8** | **Geri Kalan 38+ Takip Sembolü** | **`WAIT` / `UNIVERSE_OUT_OF_SCOPE`** | `MU` (`17.12` bilanço + `$739` lot engeli), `CLS/CCJ/ALH/ITT` (NYSE non-S&P 500), `SUNB/DPC/YARW/ACCV` (`<252g`), `CRWV/RUN/ACHR/ABCL` (`RED_FLAG`) için yeni işlem açılmaz `[CANONICAL][PRIMARY_SOURCE]`. | Evren/bilanço kısıtı kalktığında yeniden değerlendirme. |

---

## BÖLÜM 12 — EKSİK VERİLER VE SONRAKİ KONTROL NOKTALARI

| Eksik Veri / Konu | Neden Önemli? | Hangi Kararı Etkiler? | Nasıl / Ne Zaman Tamamlanır? |
|---|---|---|---|
| **Kesin Hisse Lot Adetleri (`GOOGL, DDOG, META, SKHY, ASELSAN`) ve `ASELSAN` Maliyeti** | Midas özet ekranı yalnızca toplam değer ve birim ortalama maliyet gösteriyor; `ASELSAN` maliyet/adet eksik. | `TRIM` lot hesaplaması, gerçek K/Z ve `₺93.768,80` TRY tutarsızlığının çözümü. | Kullanıcının Midas pozisyon detay ekranından/CSV ekstresinden **hemen**. |
| **OHLCV, `ATR(14)`, `ADV_20`, Spread ve `son_higher_low` Serileri** | Kanonik `Bölüm 76.7`, `77` ve `79` stop, likidite (`%5 ADV`) ve hedef (`P50`) formülleri bunlar olmadan çalışmaz. | Tüm `WAIT("DETERMINISTIC_ENGINE_OFFLINE")` çıktılarının resmi sinyale dönüşmesi. | Canlı piyasa veri sağlayıcısı (Polygon/Yahoo PIT) bağlandığında. |
| **60 Günlük Korelasyon Matrisi & `VaR_95/99` (252g) & Portföy Zirve Değeri** | `Kill Switch`, `CORR_REDUCE/MERGE` ve `SINGLE_TRADE_RISK_PCT` denetimi yapılamıyor. | Resmi risk bütçesi onayı ve portföy düzeyi durdurma kontrolleri. | Tarihsel portföy defteri (`Portfolio State Store`) kurulduğunda. |
| **Midas `$1,50` Komisyon Politikası & `ODR-01..ODR-10` Onayları** | `%7` tavan (`$131,27`) ile `$3,00` komisyon (`%2,29`) matematiksel olarak `MIN_EDGE (%0,20)` ile çelişiyor; `12` P1 spec kusuru açık. | Küçük hesapta minimum işlem tutarı (`$200–250` istisnası veya tam pozisyon limiti) ve v7.0 kodlaması. | Kullanıcı (Proje Sahibi) tarafından karar verilerek `EK-M` kapatıldığında. |
| **`17.12.2026` Micron (`MU`) Bilançosu & Sonrası** | HBM bellek döngüsü ve AI donanım duyarlılığı (`SKHY`, `MU`, `GOOGL`, `CLS`) üzerinde doğrudan belirleyici. | `SKHY` kalan pozisyon tutma/çıkış kararı ve `MU` yeniden değerlendirmesi. | **17 Aralık 2026** ABD kapanış sonrası. |
