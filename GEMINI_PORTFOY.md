# ARFEZ AI v7.0 — BAĞIMSIZ PORTFÖY DENETİMİ, GÜNLÜK/HAFTALIK SİNYAL VE YENİ ALIM ADAYLARI ANALİZİ

**Analiz Tarihi:** 9 Aralık 2026

**Kanonik Esas:** ARFEZ AI v7.0 (KISIM VI Bölüm 74–87, EK-F, EK-J, EK-O; Faz-1 çekirdek kuralları).

---

## 1. SİSTEM DURUMU, FAZ KİLİTLERİ VE VERİ METODOLOJİSİ

ARFEZ AI v7.0 şartnamesine göre karar üretiminde aşağıdaki **8 değişmez güvenlik ve faz kilidi** bağlayıcıdır ve bu raporda aktifmiş gibi varsayılmamıştır:

* `LIVE_EXECUTION_ALLOWED: false` & `AUTO_EXECUTE_DEFAULT: false` — Canlı veya otomatik emir iletimi kapalıdır; rapor karar değerlendirmesi sunar.


* `PHASE_1_CORE_ONLY: true` — Yalnızca Faz-1 çekirdek kuralları esas alınır; BIST/TRY ekseni v7.0 Faz-1 çekirdek kapsamı dışındadır ve ek doğrulama/veri kısıtı taşır.


* `ENABLE_PYRAMIDING: false` — Mevcut pozisyonlara ek alım / piramitleme kapalıdır.


* `ENABLE_ASYMMETRIC_TPSL: false` — Asimetrik TP/SL kapalıdır; kâr koruma ve çıkış kuralları Bölüm 77A, 78A ve 79A çerçevesinde değerlendirilir.


* `ENABLE_CAPITAL_ROTATION: false` — Otomatik sermaye rotasyonu motoru kapalıdır; serbest nakit kuralları uyarınca değerlendirilir ve karşılaştırmalı portföy tercihi açık analist/karar gerekçesiyle sunulur.


* `ENABLE_S_VOLUME_INST: false` ve `ENABLE_S_VALUATION: false` — İlgili Faz-2 skor motorları kapalıdır; yüksek değerleme tek başına EXIT gerekçesi sayılmaz, ancak `Val_Z > 2.0 AND GrowthLoss` veya Bölüm 79A.3 temel tez çöküşü koşulları risk değerlendirmesinde dikkate alınır.



**Veri Kaynağı ve Tarih Notu:** Piyasa verilerinde Aralık 2026 (4–8 Aralık 2026) tarihli piyasa snapshots ve geçmiş fiyat kayıtları kullanılmıştır. Gün içi seans verileri ile kapanış verileri ayrıştırılmış; canlı/tam OHLCV, kesin RSI/MACD/ATR değerleri veya şirket bazlı tüm çeyreklik tabloların doğrudan çekilemediği kalemlerde **veri eksikliği** açıkça işaretlenmiştir.

---

## 2. MEVCUT PORTFÖY DENETİMİ (11 SORU ÇERÇEVESİNDE)

Portföydeki Amerikan hisseleri toplamı **$959,55**, USD nakit **$623,72**, TL nakit **₺14,26** ve toplam bakiye **₺93.768,80** olarak raporlanmıştır.

### 2.1. GOOGL (Alphabet) — Pozisyon Değeri: $286,93 | Maliyet: $284,32 | Günlük: -$3,46 (-%1,19)

1. **Günlük görünüm:** Aralık başındaki toparlanmanın ardından 8 Aralık civarında -$3,46 (-%1,19) geri çekilme ile yatay-zayıf kısa vadeli konsolidasyon sergiliyor.
2. **Haftalık görünüm:** Orta vadeli bulut ve AI talebi ana trendi desteklese de endeks oynaklığı nedeniyle haftalık ivme temkinli.
3. **Teknik yapı:** Maliyet seviyesinin ($284,32) hemen üzerinde dengeleniyor; kırılım netleşmemiş, yapı **yatay/temkinli**.
4. **Temel görünüm:** Arama, YouTube ve Google Cloud büyümesi temel olarak destekleyici.
5. **Haber/makro:** ABD 10 yıllık tahvil getirileri ve büyük teknoloji çarpan hassasiyeti dalgalanma yaratıyor.


6. **Pozisyonu korumak mantıklı mı?** **Evet** — maliyeti koruyan, temel olarak sağlam çekirdek pozisyon.
7. **Azaltma gerekir mi?** Şu aşamada **hayır**; pozisyon aşırı şişkin değil.
8. **Tam çıkış gerekir mi?** **Hayır**; yapısal tez veya destek kırılımı yok.
9. **Zarar stop:** Maliyetin biraz altı ve kısa vadeli dalga tabanı referansıyla **$274,00** civarı (kapanış bazlı teyitli).
10. **Kâr realizasyonu / kâr stop:** İlk kâr koruma **$286,00** (maliyet üstü başabaş/koruma); ilk hedef **$302,00**, ikinci hedef **$318,00**.
11. **Yeni alım:** `ENABLE_PYRAMIDING: false` ve mevcut ağırlığın dengeli olması nedeniyle **yeni alım yapılmamalı**.

### 2.2. DDOG (Datadog) — Pozisyon Değeri: $263,19 | Maliyet: $189,32 | Günlük: +$20,40 (+%8,41)

1. **Günlük görünüm:** 8 Aralık seansında bulut gözlemlenebilirliği ve güvenlik/yazılım rallisi etkisiyle **+%8,41** güçlü günlük sıçrama gösterdi.
2. **Haftalık görünüm:** Sert tek günlük yükseliş sonrası kısa vadede genişleme/geri çekilme riski artıyor; haftalık trend teyidi için kapanış kalıcılığı izlenmeli.
3. **Teknik yapı:** Kısa vadede momentum güçlendi; ancak tek günde %8+ hareket sonrası **kâr geri verme ve volatilite genişlemesi** riski yükseldi.
4. **Temel görünüm:** Kurumsal bulut ve AI izleme talebi olumlu; çarpan seviyesi yüksek olduğundan büyüme hızına duyarlı.
5. **Haber/makro:** Sektördeki pozitif katalizör (8 Aralık yazılım/güvenlik hareketi) destekleyici; ancak faiz/iskonto oranı baskısına açık.


6. **Pozisyonu korumak mantıklı mı?** **Kısmen / kademeli** — güçlü kârda (%39 civarı pozisyon bazlı kâr) olduğu için kâr koruma kritik.
7. **Azaltma gerekir mi?** **Evet (kademeli / %25–%50 aralığında AZALT değerlendirmesi)** — Bölüm 79A kâr koruma ve aşırı sıçrama sonrası kâr kilitleme mantığıyla uygun.


8. **Tam çıkış gerekir mi?** **Hayır**; trend tamamen bozulmuş değil, kademeli azaltma tam çıkışa tercih edilir.


9. **Zarar stop / Kâr koruma:** Kâr koruma stopu **$228,00**; yapısal trend bozulma stopu **$212,00**.
10. **Kâr realizasyonu / kâr stop:** İlk kâr realizasyonu mevcut sıçrama bölgesinde kısmi azaltma ile; devam halinde **$275,00** ve **$295,00** direnç bölgeleri.
11. **Yeni alım:** `ENABLE_PYRAMIDING: false` ve sert yükseliş sonrası alım riski nedeniyle **yeni alım yapılmamalı**.

### 2.3. META (Meta Platforms) — Pozisyon Değeri: $205,30 | Maliyet: $659,80 | Günlük: +$2,86 (+%1,41)

**Birim ve Maliyet Doğrulama Kritik Notu:** Tabloda Ortalama Maliyet **$659,80** olarak verilmiş; Aralık 2026 piyasa verilerinde META hisse fiyatının **$660 bandında** seyrettiği görülmektedir. Buna karşın "Güncel Pozisyon Değeri" **$205,30** olarak yazılmıştır. Bu durum:

* Ya pozisyon **kesirli hisse / kısmi lot** (~0,31 hisse) olup maliyet **hisse başına ortalama maliyet**tir ($659,80),
* Ya da ekran/veri aktarımında birim/miktar uyuşmazlığı vardır.
Maliyet ($659,80) hisse fiyatı düzeyindedir; ancak pozisyon değeri ($205,30) ile lot sayısı doğrudan teyit edilmeden toplam kâr/zarar tutarı kesinleştirilemez. Geçmiş zarar/maliyet psikolojisi kararın önüne geçirilmemiştir.



1. **Günlük görünüm:** +$2,86 (+%1,41) ile pozitif günlük tepki.
2. **Haftalık görünüm:** Yatay-dalgalı; AI sermaye harcamaları (CapEx) ve reklam geliri dengesi izleniyor.


3. **Teknik yapı:** Kısa vadede tepki alımı var; ana direnç bölgesi test ediliyor.
4. **Temel görünüm:** Güçlü nakit üretimi ve reklam motoru destekleyici; yüksek AI CapEx temposu marj/serbest nakit akışı takibi gerektiriyor.


5. **Haber/makro:** Mega-cap teknoloji ve AI teması etkili; makro büyüme ve faiz ortamı belirleyici.


6. **Pozisyonu korumak mantıklı mı?** **Evet** — temel güç ve pozitif günlük momentum nedeniyle **TUT**.
7. **Azaltma gerekir mi?** **Hayır**.
8. **Tam çıkış gerekir mi?** **Hayır**.
9. **Zarar stop:** Hisse fiyatı bazında **$615,00** altı günlük kapanış (veya lot teyitli portföy risk bütçesine göre).
10. **Kâr realizasyonu / kâr stop:** İlk direnç/hedef **$685,00**, ikinci hedef **$720,00**; kâr koruma **$645,00**.
11. **Yeni alım:** `ENABLE_PYRAMIDING: false` nedeniyle **ek alım yapılmamalı**.

### 2.4. SKHY (SK Hynix) — Pozisyon Değeri: $204,12 | Maliyet: $127,52 | Günlük: +$4,56 (+%2,29)

**Sembol ve Şirket Eşleşme Doğrulaması:** Kullanıcı tarafından "SK Hynix" olarak belirtilmiştir. SK Hynix'in ana borsası **KRX: 000660** olup Aralık 2026'da **₩1.253.000 – ₩1.270.000 KRW** bandında işlem görmektedir; bazı piyasa ekranlarında **SKHY** kodu ile ABD/OTC veya eşlenik gösterim görülebilmektedir. Pozisyondaki $127,52 maliyet ve $204,12 değer USD cinsinden raporlandığından, işlem görülen enstrümanın **KRX: 000660 vs. ABD/ADR/OTC SKHY** eşleşmesi ve kur dönüşümü doğrulanmalıdır.

1. **Günlük görünüm:** +$4,56 (+%2,29) ile olumlu günlük hareket.
2. **Haftalık görünüm:** HBM ve AI bellek talebi yapısal destek sunsa da bellek yarı iletkenleri yüksek döngüsel oynaklık taşır.


3. **Teknik yapı:** Kısa vadeli toparlanma/tepki ivmesi mevcut; yüksek volatilite bandında hareket ediyor.
4. **Temel görünüm:** AI veri merkezi bellek talebi güçlü; ancak bellek döngüsünün zirve/normalleşme hassasiyeti yüksek.


5. **Haber/makro:** Küresel AI donanım/bellek harcamaları ve ticaret/kur dinamikleri belirleyici.


6. **Pozisyonu korumak mantıklı mı?** **Kısmen / dikkatli TUT** — yüksek döngüsel oynaklık nedeniyle kâr koruması önemli.
7. **Azaltma gerekir mi?** Sembol/kur eşleşmesi teyit edildikten sonra sert yükselişlerde **kademeli kâr kilitleme** düşünülebilir; şu aşamada **TUT**.
8. **Tam çıkış gerekir mi?** **Hayır**; yapısal bozulma veya stop ihlali teyit edilmemiş.
9. **Zarar stop / Kâr koruma:** Kâr koruma seviyesi maliyet üstünde korunmalı; volatiliteye göre yaklaşık %10–%12 geri çekilme bandı izlenmeli (enstrüman kuru netleştirilerek).
10. **Kâr realizasyonu / kâr stop:** Kademeli kâr realizasyonu bellek döngüsü ivmesine göre planlanmalı.
11. **Yeni alım:** `ENABLE_PYRAMIDING: false` ve yüksek döngüsel volatilite nedeniyle **yeni alım yapılmamalı**.

### 2.5. ASELSAN (BIST: ASELS) — Toplam Zarar: -₺1.716,23 (-%11,71)

* **Veri Eksikliği Uyarısı:** Güncel pozisyon değeri, lot adedi ve ortalama maliyet bu veri setinde **bulunmamaktadır**; lot veya ortalama maliyet uydurulmamıştır.
* **Güncel Piyasa Verisi (8 Aralık 2026):** Investing.com / Borsa İstanbul verilerine göre ASELS Aralık 2026 ilk haftasında **₺331,75 – ₺337,50** bandında, 8 Aralık 2026'da **₺331,75 – ₺332,00** civarında işlem görmüştür.
* **ARFEZ v7.0 Kapsam ve Karar Notu:** ARFEZ v7.0'da Faz-1'de BIST ve TRY kapsam dışıdır; ayrıca lot/maliyet verisi eksiktir. Piyasa fiyat hareketi ve **-%11,71** gerçekleşmiş zarar dikkate alındığında: geçmiş zarar tek başına çıkış nedeni değildir; ancak pozisyon büyüklüğü ve stop disiplini netleşene kadar **VERİ YETERSİZ / BEKLE (mevcut pozisyon için lot/maliyet teyidi beklenmeli)**.



---

## 3. GÜNLÜK VE HAFTALIK SİNYAL ANALİZİ

ARFEZ v7.0 çoklu zaman ufku tutarlılık ve karar kurallarına göre (günlük ve haftalık birbirinden bağımsız değerlendirilerek) sinyal tablosu aşağıdadır:

| Sembol | Günlük | Haftalık | ARFEZ Genel Kararı | Açıklama |
| --- | --- | --- | --- | --- |
| **GOOGL** | BEKLE | TUT | **TUT** | Günlük -%1,19 geri çekilme var; haftalık/temel yapı koruma için yeterli |
| **DDOG** | AL | BEKLE | **AZALT** | Günlük +%8,41 güçlü sıçrama var; kâr koruma ve tek günlük aşırılık nedeniyle kademeli azaltma uygun |
| **META** | AL | TUT | **TUT** | Günlük +%1,41 toparlanma; pozisyon değeri-maliyet birimi teyidiyle koruma uygun |
| **SKHY** | AL | BEKLE | **TUT** | Günlük +%2,29 tepki; döngüsel volatilite ve sembol/kur teyidi nedeniyle dikkatli koruma |
| **ASELS** | BEKLE | BEKLE | **VERİ YETERSİZ** | Aralık başı ₺331–337 bandında yatay-zayıf; Faz-1 TRY/BIST kapsam kısıtı ve lot/maliyet eksikliği var

 |
| **MU** | BEKLE | BEKLE | **BEKLE** | Güncel OHLCV/hacim ve kırılım teyidi beklenmeli; bellek döngüsü oynak |
| **CRM** | BEKLE | BEKLE | **BEKLE** | Kurumsal yazılım trend teyidi ve giriş bölgesi netleşmeli |
| **COF** | BEKLE | BEKLE | **BEKLE** | Finans/kredi döngüsü ve faiz duyarlılığı izlenmeli |
| **ETR** | BEKLE | TUT | **BEKLE** | Elektrik/şebeke altyapısı savunmacı; tahvil getirisi hassasiyeti nedeniyle geri çekilme girişi aranmalı

 |
| **CCJ** | SAT | SAT | **BEKLE** | 52 haftalık zirvelerden ($135+) belirgin geri çekilme ve düşüş trendi sonrası $65 bandında taban arayışı sürüyor |
| **GLD** | AL | BEKLE | **BEKLE** | 2026 yılı içindeki derin düzeltme sonrası Aralık ilk haftasında $330–$345 bandında tepki; haftalık trend dönüşü teyit edilmeli |
| **CRWV** | SAT | SAT | **TAKİP DIŞI** | 52 haftalık aralık ($37,40–$138,25) içinde yüksek volatilite (IV30 > %100) ve zayıf fiyat yapısı |
| **TE** | SAT | SAT | **TAKİP DIŞI** | 8 Aralık 2026'da $1,19 seviyesine gerileyen (-%17,93 haftalık/dönemsel baskı) mikro/düşük fiyatlı hisse; negatif EPS ve yüksek risk |

---

## 4. YENİ ALIM TAKİP LİSTESİ DEĞERLENDİRMESİ (42 HİSSE)

Mevcut piyasa rejimi (S&P 500 7.220–7.230 bandı, VIX ~22,4–23,3 ile **yükselen volatilite / temkinli geçiş rejimi**) ve ARFEZ v7.0 çekirdek kuralları altında, 42 hisseden **doğrudan yüksek güvenle "AL" verilebilecek aday bulunmamaktadır**; en makul yaklaşım, güçlü temel/altyapı ve savunmacı/emtia adaylarını **BEKLE** (belirli giriş bölgelerinde) izlemek ve yüksek riskli/zayıf yapılı hisseleri **TAKİP DIŞI** bırakmaktır.

### 4.1. Öne Çıkan Adaylar (Detaylı Değerlendirme — BEKLE)

* **GLD (SPDR Gold Shares):** Güncel referans ~$342–$346 (Aralık ilk hafta kapanış/işlem aralığı). Günlük tepki pozitif, haftalık yapı düzeltme sonrası dengelenme aşamasında. Makro/jeopolitik belirsizlikte koruma aracı; giriş bölgesi **$332,00–$338,00**, zarar stop **$321,00**, ilk hedef **$358,00**, ikinci hedef **$375,00** (R/R ~1:1,8–2,0; güven: **Orta**).
* **ETR (Entergy) & AEE (Ameren):** Kullanıcı referansı ETR $107,33; AEE 7 Aralık kapanışı **$113,31**. Elektrik/şebeke altyapısı talebi temel olarak destekleyici; ancak tahvil faizleri hassasiyeti nedeniyle momentum alımı yerine geri çekilmede giriş daha sağlıklı. AEE için giriş aralığı **$109,50–$111,50**, zarar stop **$106,20**, ilk hedef **$117,50** (güven: **Orta**).


* **CCJ (Cameco):** 7 Aralık kapanışı **$65,03** (52 hafta: $56,75–$135,24). Uzun vadeli nükleer/uranyum altyapı teması bulunsa da fiyat trendi negatif; **$57,50–$60,00** destek bandında taban ve dönüş teyidi görülmeden alım erken (**BEKLE**, zarar stop **$54,50**, ilk hedef **$74,00**, güven: **Orta**).

### 4.2. Diğer Takip Listesi Hisseleri (Eleme / Bekleme Özeti)

Aşağıdaki tablo, listedeki tüm sembolleri atlamadan sınıflandırır; gerçek zamanlı tekil gösterge/bilanço seti tam doğrulanamayan sembollerde **veri yeterliliği** açıkça belirtilmiştir:

| Sembol | Referans / Güncel Durum | Karar | Gerekçe ve Koşul |
| --- | --- | --- | --- |
| **MU** | Ref. $671,44 (08.12) | **BEKLE** | Bellek döngüsü oynaklığı; net kırılım ve hacim teyidi beklenmeli |
| **CRM** | Ref. $182,29 (08.12) | **BEKLE** | Yazılım sektöründe trend teyidi ve destek bölgesi oluşumu gerekli |
| **COF** | Ref. $174,24 (08.12) | **BEKLE** | Kredi/finansal koşullar ve faiz patikası netleşmeli |
| **ETR** | Ref. $107,33 (07.12) | **BEKLE** | Şebeke/utility savunmacı; geri çekilmede giriş aranmalı |
| **SUNB** | Ref. $84,67 (08.12) | **BEKLE** | Sembol/likidite ve güncel bilanço/haber teyidi eksik; işlem/veri teyidi beklenmeli |
| **CCJ** | ~$65,03 (07.12 kapanış) | **BEKLE** | Düşüş trendi sürüyor; $57,50–$60,00 taban teyidi gerekli |
| **CRWV** | ~$45,23 (07.12 kapanış) | **TAKİP DIŞI** | Yüksek oynaklık ve zayıf trend yapısı nedeniyle Faz-1 çekirdek aday listesi dışı |
| **ITT** | Ref. $229,68 (07.12) | **BEKLE** | Endüstriyel/bağlantı ekipmanları; geri çekilme ve hacim teyidi beklenmeli |
| **LNT** | Ref. $73,27 (06/07.12) | **BEKLE** | Utility/şebeke; faiz ve teknik destek teyidi aranmalı |
| **CG** | Ref. $39,24 (07.12) | **BEKLE** | Alternatif varlık/finansal döngü; piyasa rejimi sakinleşmeli |
| **BWA** | Ref. $50,15 (07.12) | **BEKLE** | Otomotiv/aktarma döngüsel riski; trend teyidi eksik |
| **TTMI** | Ref. $60,24 (07.12) | **BEKLE** | PCB/altyapı zinciri; volatilite ve kırılım teyidi gerekli |
| **BGC** | Ref. $11,54 (07.12) | **BEKLE** | Likidite ve temel/haber teyidi eksik |
| **ALH** | Ref. $25,30 (08.12) | **BEKLE** | Güncel OHLCV ve likidite verisi doğrulanmalı |
| **GLXY** | Ref. $10,16 (07.12) | **TAKİP DIŞI** | Yüksek beta ve rejim oynaklığı nedeniyle risk/getiri profili zayıf |
| **NATL** | Ref. $50,02 (07.12) | **BEKLE** | Güncel işlem/likidite ve temel veri teyidi beklenmeli |
| **CENX** | Ref. $29,79 (07.12) | **BEKLE** | Alüminyum/emtia fiyat ve marj oynaklığı yüksek; dönüş teyidi aranmalı |
| **ACCV** | Ref. $10,14 (07.12) | **TAKİP DIŞI** | Düşük fiyat/yapısal belirsizlik nedeniyle çekirdek alım için uygun değil |
| **SONO** | Ref. $19,02 (07.12) | **TAKİP DIŞI** | Tüketici elektroniği/rekabet baskısı ve zayıf momentum |
| **RUN** | Ref. $7,08 (08.12) | **TAKİP DIŞI** | Finansman maliyeti ve yüksek oynaklık baskısı altında |
| **YARW** | Ref. $16,80 (07.12) | **BEKLE** | Güncel piyasa/likidite verisi eksik |
| **INTC** | ~$55,64–$57,05 (08.12) | **BEKLE** | Dönüş/yeniden yapılanma hikayesi sürüyor; direnç kırılımı beklenmeli |
| **GLD** | ~$342–$346 (Aralık 2026) | **BEKLE** | $332–$338 geri çekilme bölgesinde alım fırsatı için izlenmeli |
| **XEL** | Ref. $80,20 (07.12) | **BEKLE** | Utility/şebeke; destek bölgesinde teyit aranmalı |
| **MCHP** | Ref. $59,46 (08.12) | **BEKLE** | Analog/mikrodenetleyici toparlanma sinyalleri teyit edilmeli |
| **AEE** | $113,31 (07.12 kapanış) | **BEKLE** | $109,50–$111,50 giriş bandı ve stop disiplini ile izlenmeli |
| **CLS** | Ref. $182,34 (08.12) | **BEKLE** | AI/veri merkezi altyapı tedarikçisi; geri çekilme/kırılım teyidi beklenmeli |
| **EMXC** | Ref. $85,19 (07.12) | **BEKLE** | Gelişen piyasalar (Çin hariç) teknoloji/finans ağırlıklı; USD ve küresel risk iştahı izlenmeli |
| **TPG** | Ref. $46,79 (07.12) | **BEKLE** | Alternatif yatırım; piyasa likiditesi ve trend teyidi gerekli |
| **CRBG** | Ref. $33,96 (07.12) | **BEKLE** | Sigorta/finansal; trend ve hacim teyidi eksik |
| **OGE** | Ref. $52,08 (07.12) | **BEKLE** | Bölgesel utility; değerleme ve destek teyidi aranmalı |
| **AA** | Ref. $36,15 (07.12) | **BEKLE** | Alüminyum döngüsü ve emtia/tarife hassasiyeti yüksek; net dip teyidi gerekli |
| **VRNS** | Ref. $49,78 (07.12) | **BEKLE** | Siber güvenlik; volatilite ve kırılım teyidi beklenmeli |
| **DPC** | Ref. $33,02 (07.12) | **BEKLE** | Güncel likidite/haber ve teknik veri teyidi eksik |
| **SYNA** | Ref. ~$115,65 (08.12) | **BEKLE** | Yarı iletken/bağlantı; trend ve hacim teyidi gerekli |
| **ABCL** | Ref. $11,41 (07.12) | **TAKİP DIŞI** | Yüksek oynaklık ve erken aşama/biyoteknoloji riski |
| **OGN** | Ref. $13,94 (07.12) | **TAKİP DIŞI** | Zayıf momentum ve borç/bilanço hassasiyeti |
| **ACHR** | Ref. $3,18 (07.12) | **TAKİP DIŞI** | Yüksek spekülatif risk ve nakit yakımı/ticari ölçek belirsizliği |
| **PAYO** | Ref. $7,20 (07.12) | **BEKLE** | Ödeme sistemleri; karlılık ve trend teyidi beklenmeli |
| **BXMT** | Ref. $10,53 (08.12) | **TAKİP DIŞI** | Ticari gayrimenkul/kredi hassasiyeti ve yüksek faiz baskısı

 |
| **TE** | $1,19 (08.12) / Ref. $1,30 (07.12) | **TAKİP DIŞI** | Kaynaklar arası fiyat/hareket farkı ve $1,19'a sert geri çekilme; negatif EPS |
| **BCBP** | Ref. $8,87 (07.12) | **BEKLE** | Bölgesel banka/likidite; güncel veri teyidi eksik |

---

## 5. STOP-LOSS, KÂR KORUMA VE ÇIKIŞ YAKLAŞIMI

ARFEZ v7.0 Bölüm 79A ve EK-E risk/işlem maliyeti ilkeleri doğrultusunda:

* Stop seviyeleri yuvarlak sayılara değil, **yapısal destek/direnç, volatilite, kayma (slippage) ve kapanış teyidine** dayanır; asimetrik TP/SL kapalı olduğu için standart kademeli kâr kilitleme ve zarar kesme ayrımı uygulanır.


* **GOOGL:** Zarar stop **$274,00** (kapanış bazlı); kâr koruma **$286,00**; ilk kâr realizasyonu **$302,00**, ikinci hedef **$318,00**; ana trend desteği kırılıp kapanış verirse tam çıkış.
* **DDOG:** Kâr koruma stopu **$228,00**; yapısal stop **$212,00**; mevcut +%8,41 sıçramada kısmi kâr kilitleme, devamında **$275,00** ve **$295,00** kademeli hedefler.
* **META:** Zarar stop **$615,00**; kâr koruma **$645,00**; ilk hedef **$685,00**, ikinci hedef **$720,00**.
* **SKHY:** Kâr koruma maliyet üstünde aktif tutulmalı; enstrüman/kur doğrulaması sonrası sert volatilite kırılımında kademeli çıkış uygulanmalı.

---

## 6. PORTFÖY BÜTÜNÜ DEĞERLENDİRMESİ VE SERMAYE ROTASYONU

1. **Sermaye verimliliği ve yoğunlaşma:** Portföyde teknoloji/büyüme ve AI/yarı iletken temasına belirgin ağırlık vardır. `DDOG` ve `SKHY` güçlü kâr üretirken, tek günlük sert sıçramalar kârı geri verme riskini artırır.
2. **Çıkış ve rotasyon disiplini:** `ENABLE_CAPITAL_ROTATION: false` olduğundan otomatik rotasyon yoktur. Manuel karar değerlendirmesinde: sırf yeni bir aday cazip görünüyor diye kârlı veya yapısal olarak sağlam bir pozisyon satılmaz; **önce pozisyonun kendi çıkış/azaltma gerekçesi** (örneğin `DDOG`'da sıçrama sonrası kâr koruma) değerlendirilir.


3. **Nakit vs. yeni hisse:** Eldeki **$623,72 USD nakit** ve yükselen volatilite rejimi (VIX ~22–23) dikkate alındığında, aceleyle yeni pozisyon açmak yerine **nakdi koruyarak** yalnızca teyitli geri çekilmelerde kademeli ve risk bütçeli alım yapmak daha rasyoneldir. Portföy genel risk seviyesi **Orta–Yüksek** (büyüme/teknoloji ve volatilite duyarlılığı nedeniyle).

---

## 7. SOMUT KARAR LİSTESİ

### A. Mevcut Portföy Kararları

| Öncelik | Sembol | Karar | Gerekçe | Stop / Kâr Koruma | Aciliyet |
| --- | --- | --- | --- | --- | --- |
| 1 | **DDOG** | **AZALT** | +%8,41 günlük sıçrama sonrası kârı koruma ve aşırı sıçrama riskini azaltma | Kâr stop $228,00 / Stop $212,00 | Yüksek |
| 2 | **GOOGL** | **TUT** | Temel görünüm güçlü, maliyet koruma bandında; yeni alım kapalı | Kâr koruma $286,00 / Stop $274,00 | Orta |
| 3 | **META** | **TUT** | Günlük toparlanma ve güçlü temel; pozisyon değeri-maliyet birimi teyit edilmeli | Kâr koruma $645,00 / Stop $615,00 | Orta |
| 4 | **SKHY** | **TUT** | Pozitif günlük tepki ve kârda pozisyon; KRX/ABD sembol-kur ve bellek döngüsü izlenmeli | Kâr koruma maliyet üstü | Orta |
| 5 | **ASELS** | **VERİ YETERSİZ** | Lot/maliyet verisi eksik; v7.0 Faz-1 TRY/BIST kapsam kısıtı; -%11,71 zarar tek başına çıkış nedeni değil | Lot/maliyet teyidi sonrası belirlenecek | Düşük |

### B. Yeni Alım İçin En Güçlü Adaylar

Şu an mevcut piyasa rejimi ve teyit kriterleri altında **doğrudan "AL" sinyali verecek yüksek güvenilirlikli aday bulunmamaktadır**. Aşağıdaki adaylar **yalnızca belirtilen giriş bölgelerinde** değerlendirilmek üzere şartlı izleme/alım planı olarak listelenmiştir:

| Sıra | Sembol | Karar | Giriş Aralığı | Zarar Stop | İlk Hedef | Risk/Getiri | Güven |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | **GLD** | **BEKLE** | $332,00–$338,00 | $321,00 | $358,00 | ~1:1,8 | Orta |
| 2 | **AEE** | **BEKLE** | $109,50–$111,50 | $106,20 | $117,50 | ~1:1,6 | Orta |
| 3 | **CCJ** | **BEKLE** | $57,50–$60,00 (taban teyidiyle) | $54,50 | $74,00 | ~1:3,0 | Orta |

### C. Beklemeye Alınacak Hisseler

* **MU, CRM, COF, ETR, ITT, LNT, CG, BWA, TTMI, XEL, MCHP, CLS, EMXC, TPG, CRBG, OGE, AA, VRNS, SYNA, PAYO, BCBP** ve veri teyidi bekleyen **SUNB, BGC, ALH, NATL, YARW, DPC**: Güncel OHLCV/hacim teyidi, destek/direnç kırılımı ve makro/faiz oynaklığının yatışması durumunda yeniden değerlendirilmelidir.

### D. Takip Listesinden Çıkarılabilecek Hisseler

* **CRWV, GLXY, ACCV, SONO, RUN, ABCL, OGN, ACHR, BXMT, TE**: Yüksek volatilite/spekülatif risk, zayıf trend veya finansman/bilanço baskısı nedeniyle mevcut koşullar altında takipten çıkarılması daha uygundur.

### E. Portföy İçin Genel Karar

**Bugünkü veriler ve ARFEZ AI v7.0 kurallarıyla mevcut portföyümde ne yapmalıyım ve takip listemden hangi hisseler yeni alım için öncelikli?**

* **Tutulacaklar:** `GOOGL`, `META`, `SKHY` (pozisyon değeri/maliyet ve sembol-kur doğrulamasıyla birlikte).
* **Azaltılacaklar:** `DDOG` (sert günlük yükseliş sonrası kâr koruma amaçlı kademeli azaltma).
* **Satılacaklar:** Şu an **tam çıkış (SAT)** gerektiren teyitli bir pozisyon bulunmamaktadır.
* **Yeni alınabilecekler:** Bugün için **doğrudan AL** kararı verilmemiştir; geri çekilme/taban teyidi şartıyla `GLD`, `AEE` ve `CCJ` öncelikli izleme/şartlı alım adaylarıdır.
* **Şimdilik bekletilecekler:** `MU`, `CRM`, `COF`, `ETR`, `ITT`, `LNT`, `CG`, `BWA`, `TTMI`, `XEL`, `MCHP`, `CLS`, `EMXC`, `TPG`, `CRBG`, `OGE`, `AA`, `VRNS`, `SYNA`, `PAYO`, `BCBP` ile veri/lot teyidi bekleyen `ASELS`, `SUNB`, `BGC`, `ALH`, `NATL`, `YARW`, `DPC`.
