ARFEZ AI v7.0 — Global Market Early Warning & Systemic Risk Araştırması
Araştırmayı, eklediğin 431 satırlık görev belgesindeki 14 başlıklı çıktı formatına göre hazırlıyorum. Ana şartnameyi değiştirmeyecek, kod yazmayacak ve yeni önerileri mevcut kuralların yerine geçirmeyeceğim.

İlk önemli tespit: ARFEZ v7.0'da makro analiz, piyasa rejimi, VIX temelli kriz tetikleyicileri, tarihsel VaR, Expected Shortfall, stres testi, sektör/faktör yoğunlaşma limitleri, korelasyon değerlendirmesi ve beş durumlu Kill Switch zaten tanımlanmış. Dolayısıyla çözüm, bunları yeniden icat etmek değil; dağınık risk sinyallerini ortak bir erken uyarı katmanında birleştirmek ve portföy kararlarına kontrollü biçimde bağlamak olmalı.

Bir diğer kritik ayrım: Şartnamede tanımlanmış olmak, gerçek veri akışının veya çalışan yazılımın mevcut olduğunu kanıtlamıyor. Bu nedenle aşağıda şartnamede tanımlı, prototip/kod düzeyinde doğrulanmamış ve önerilen yeni mimari statülerini birbirinden ayrı tutacağım.
1. Yönetici özeti
Nihai teknik önerim: ARFEZ'e mevcut motorları değiştirmeden, bunların önünde çalışan beş alanlı bir GLOBAL SYSTEMIC RISK OVERLAY eklenmeli.

Bu katman yalnızca piyasanın düşüp düşmediğini ölçmemeli. Üç farklı soruya ayrı cevap vermeli:
1. Kırılganlık: Finansal sistemde borç, kaldıraç, likidite ve fonlama kaynaklı ne kadar birikmiş risk var?
2. Stres: Bu kırılganlıklar şu anda kredi, fonlama, tahvil ve piyasa fiyatlarına yansımaya başladı mı?
3. Portföy etkisi: Bu gelişmeler ARFEZ'in tuttuğu pozisyonları hangi ortak faktörler üzerinden etkileyebilir?
Bunları tek bir skor altında körlemesine toplamak yerine, önce bağımsız risk alanlarında ölçmek, sonra birbirini doğrulayan sinyallerle birleştirmek gerekir.
Önerilen karar zinciri
GLOBAL MARKET RADAR

Makro, faiz, enflasyon, dolar, jeopolitik ve ekonomik kırılganlık


CREDIT & FUNDING STRESS

Spread, CDS, banka, repo, fonlama, likidite


MARKET STRUCTURE

Breadth, VIX, endeks, sektör, korelasyon




SYSTEMIC RISK ENGINE

Şiddet + süreklilik + bağımsız doğrulama + veri güvenilirliği


PORTFOLIO RISK OVERLAY

Ortak faktörler + stres korelasyonu + senaryo kaybı


ARFEZ DECISION LAYER

NORMAL → EARLY_WARNING → RISK_ESCALATION → SYSTEMIC_CRISIS


Bu tasarımın temel avantajı, VIX henüz yükselmeden kredi veya fonlama bozulmasını algılayabilmesi; endeksler hâlâ güçlü görünürken piyasa genişliğindeki zayıflamayı yakalayabilmesi ve tek tek pozisyonlar olumlu görünse bile portföyün ortak riskini ölçebilmesidir.

OFR'nin günlük Financial Stress Index'i zaten kredi, hisse değerlemesi, fonlama, güvenli varlıklar ve volatiliteyi birlikte ele alan 33 değişkenli bir örnek sunuyor. Chicago Fed NFCI ise 105 finansal değişkeni haftalık olarak birleştiriyor. Bu iki endeks, sıfırdan çok sayıda gösterge üretmek yerine mevcut kurumsal bileşik ölçümleri başlangıç katmanı olarak kullanmanın mantıklı olduğunu gösteriyor. 

Office of Financial Research+2

Önemli sınırlama: Bu araştırma bir mimari öneridir; ARFEZ'e entegre edilmiş, tarihsel verilerde test edilmiş veya krizleri önceden yakaladığı kanıtlanmış bir motor değildir.
2. Mevcut ARFEZ mimarisinin eksiklikleri
Ana dokümanın kanonik bölümü KISIM VI, Bölüm 74–87 ve EK-F'tir. İncelemeyi bu öncelik kuralına göre yaptım. Tarihsel kısımlardaki benzer ifadeleri tek başına aktif özellik kabul etmedim.
Alan	Şartnamede mevcut olan	Tespit
Makro ve cross-asset	Makro skor, Cross-Asset faktörü, DXY ve US10Y gibi girdiler	Hisse analizine bağlı; bağımsız küresel risk radarı değil
Kriz rejimi	CRISIS_STRESS, HIGH_VOLATILITY, RISK_OFF vb. rejimler	Var; fakat sistemik risk alanlarını kapsayan ayrı bir motor değil
Kredi stresi	Credit spread ve makro değişkenlerden söz ediliyor	HY/CCC/IG, CDS ve fonlama sinyallerinin ortak karar akışı yeterince tanımlanmamış
Market breadth	% > 50-SMA, % > 200-SMA, NH-NL	S_Regime girdisi olarak var; bağımsız ve çoklu endeksli izleme katmanı değil
Finansal sistem	VaR, ES, stres senaryoları	Portföy kaybı ölçümü var; finansal sistem kırılganlığı ölçümü ayrı değil
Portföy faktörleri	Sektör %25, faktör %30, stres kaybı %8 sınırı	Limitler var; makro faktör duyarlılığı ve kriz korelasyonu için bütünleşik overlay eksik
Kill Switch	Beş durumlu makine	Gerçekleşmiş kayıp ve drawdown odaklı; öncü risk uyarısı motoru değil
Veri kalitesi	asof_date, available_at, source, quality_status	PIT temeli var; farklı piyasa seansları için ortak snapshot ve tazelik politikası eksik
Test	Backtest ve walk-forward kapıları	Yeni sistemik erken uyarı motoru için kriz bazlı lead-time ve yanlış alarm testi tanımlı değil

2.1. Mevcut özelliklerle karıştırılmaması gerekenler
- Bölüm 76.4'te STRESS_RISK_BUDGET_PCT = 0.015, PORTFOLIO_STRESS_CAP_PCT = 0.08, tarihsel VaR ve 252 günlük pencere tanımlı.
- Bölüm 76.5 ve 80'de Kill Switch'in günlük zarar ve drawdown eşikleri tanımlı.
- Bölüm 78A.6'da S_Regime zaten VIX, S&P 500'ün 50 günlük ortalamaya göre konumu, piyasa genişliği, NH-NL, DXY ve US10Y değişim hızını kullanıyor.
- Bölüm 77, işlem öncesinde portföy VaR, sektör, faktör ve korelasyon kontrolü yapıyor.
- Bölüm 76.9'da PIT alanları ve veri kalite durumları tanımlı.
Bunlar önemli altyapılar. Ancak mevcut S_Regime, SAT/Exit Risk Score'un bir alt motorudur; küresel finansal sistemdeki stresin portföy genelindeki etkisini yöneten bağımsız bir karar motoru değildir.
2.2. Uygulama statüsü: doküman ile çalışan sistem aynı şey değil
Şartnamenin kendi statü kayıtları, prototip kodun gerçek depo modülleri ve CI testleriyle doğrulanmadığını açıkça belirtiyor. Özellikle Bölüm 82.2 ve EK-E.3.2'de AL, Risk, Audit, Forecast, Backtest ve Execution modülleri SPECIFIED_NOT_IMPLEMENTED; bazı SAT/rotasyon parçaları ise SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED olarak gösteriliyor. EK-L de ortam/depo yokluğu nedeniyle çalıştırılamayan kontrolleri ayrıca listeliyor.

Bu nedenle yeni motor için “mevcut sistem bunu zaten çalıştırıyor” denilemez. Şartnamede tanımlı olan ile gerçek veri ve yazılım akışında doğrulanan özellik ayrı tutulmalı.

Kaynak: ARFEZ AI v7.0 — KISIM VI, Bölüm 74–87, EK-E, EK-F, EK-L ve EK-M.
3. Her eksiklik için önerilen çözüm
3.1. Global Market Early Warning
ZORUNLU
Sorun: Makro ve cross-asset veriler mevcut olsa da bunların küresel kırılganlık, finansal stres ve piyasa yapısı olarak ayrıştırılıp ortak bir risk durumuna çevrilmesi tanımlanmamış.

Öneri: Üç katmanlı ölçüm:
- Vulnerability: Borçluluk, borç servis yükü, kaldıraç, değerleme aşırılığı, finansman bağımlılığı.
- Stress: Kredi spreadleri, CDS, fonlama ve likidite bozulması.
- Transmission: Stresin tahvil, hisse, sektör ve portföy korelasyonlarına yayılması.
Makro haber veya jeopolitik olaylar tek başına kriz sinyali olmamalı; ilgili piyasa ve finansal göstergelerde doğrulama aramalı.

BIS araştırmaları, kredi/GDP açığının uzun vadeli erken uyarıda; borç servis oranının ise daha kısa vadeli uyarıda güçlü adaylar olduğunu bildiriyor. Ancak bunlar günlük işlem sinyali değildir; yavaş değişen kırılganlık göstergeleridir. 

bis.org+2

3.2. Credit Risk ve Financial Stress
ZORUNLU
Kredi stresi, VIX'ten bağımsız bir risk alanı olarak izlenmeli.
Gösterge	Ne anlatır?	Önerilen rol
US High Yield OAS	Düşük kredi kalitesindeki şirketlerin finansman risk primi	Kredi stresi ana sinyali
CCC & Lower OAS	En kırılgan şirket borçlarında stres	Erken bozulma hassasiyeti
BBB OAS	Yatırım yapılabilir sınıra yakın şirket borçları	Stresin daha geniş kredi piyasasına yayılması
CDS indeksleri	Temerrüt riskine ilişkin piyasa fiyatlaması	Kredi spreadlerini doğrulama
OFR FSI	Küresel finansal piyasa stresi	Bileşik teyit
NFCI / ANFCI	Finansal koşulların sıkılığı	Orta vadeli teyit
Repo ve SOFR göstergeleri	Teminatlı fonlama maliyeti ve fonlama koşulları	Fonlama stresi
Banka hisse/CDS göstergeleri	Banka sektörü kırılganlığı	Bankacılık stresi

Karar mantığı: Sadece spread seviyesi değil, aynı anda üç özellik izlenmeli:
1. Tarihsel seviyesine göre anormallik.
2. Son 5 ve 20 işlem günündeki değişim hızı.
3. Bozulmanın kaç gün devam ettiği.
Örneğin HY spreadi yükseliyor ama CCC spreadi, banka göstergeleri ve fonlama verileri aynı yönde bozulmuyorsa sistem bunu tek başına sistemik kriz saymamalı.

OFR FSI günlük yayınlanıyor ancak yaklaşık iki iş günü gecikmeli. NFCI haftalık yayınlanıyor; çarşamba 08:30 ET'de önceki cuma gününe kadar olan dönemi kapsıyor ve geçmiş değerleri revize edilebiliyor. Dolayısıyla bunlar aynı günün anlık verisi gibi ele alınamaz. 

Office of Financial Research+2

3.3. Market Structure Risk
ZORUNLU
Şartnamede breadth girdileri zaten bulunduğundan yeni gösterge eklemekten çok, bunları ayrı bir piyasa genişliği modülünde standardize etmek gerekir.

Önerilen ana ölçüler:
- S&P 500 ve Nasdaq 100 bileşenlerinin 50 ve 200 günlük ortalamalarının üzerinde olma oranı.
- Advance/Decline oranı ve kümülatif Advance/Decline Line.
- 20 ve 52 haftalık yeni zirve/yeni dip oranı.
- Eşit ağırlıklı endeks ile piyasa değeri ağırlıklı endeks arasındaki performans farkı.
- Sektörlerin 50/200 günlük ortalamalarının üzerinde olma oranı.
- Büyük teknoloji hisseleri dışındaki piyasa katılımı.
- VIX spot seviyesi yanında kısa/uzun vadeli volatilite eğrisi.
Önemli: Endeksin yükselmesi, piyasanın geneline yayılan sağlıklı bir yükseliş olduğu anlamına gelmez. Az sayıda büyük şirket endeksi yukarı taşırken hisselerin çoğu zayıflayabilir. Bu nedenle endeks seviyesi ile breadth birbirinden bağımsız sinyaller olarak izlenmeli.

Cboe'nin VIX term structure verisi, yalnızca spot volatilite seviyesinden daha fazla bilgi sunar; vade yapısı yaklaşık 15 saniyede bir güncellenir. Bununla birlikte Cboe, verinin doğruluğuna ilişkin garanti vermediğini açıkça belirtiyor. 

Cboe+1

3.4. Systemic Risk Engine
ZORUNLU
Beş bağımsız risk alanı öneriyorum:
1. MACRO_VULNERABILITY
2. CREDIT_FUNDING_STRESS
3. MARKET_STRUCTURE
4. VOLATILITY_LIQUIDITY
5. CROSS_ASSET_TRANSMISSION
Her alan 0–100 aralığında puan üretmeli. Tekil göstergeler doğrudan nihai skora eklenmemeli; önce aynı ekonomik olayı ölçen göstergeler kendi alanlarında birleştirilmeli. Böylece HY spread, CCC spread ve kredi CDS'sinin aynı kredi stresini üç bağımsız teyit gibi sayması önlenir.
3.5. Portfolio Risk Overlay
ZORUNLU
Portföydeki her pozisyonun yalnızca sektör etiketi değil, ekonomik faktör duyarlılığı da ölçülmeli.

Örnek ortak faktörler:
- Geniş piyasa beta riski.
- Uzun vadeli faiz / duration riski.
- Kredi koşulları ve finansman riski.
- Dolar likiditesi.
- AI altyapısı ve veri merkezi yatırımları.
- Yarı iletken arz zinciri.
- Enerji ve emtia maliyeti.
Böylece farklı sektörlerdeki şirketlerin aynı ekonomik şoka maruz kalması görünür olur.
3.6. Early Warning ve Kill Switch ayrımı
ZORUNLU
Bu iki motorun görevleri kesin biçimde ayrılmalı:
- Early Warning: Gelecekteki riskin olasılığını değerlendirir.
- Portfolio Risk Overlay: Riskin portföye olası etkisini ölçer.
- Kill Switch: Şartnamede tanımlanmış gerçekleşmiş zarar, drawdown ve operasyonel tetikleyicilerle güvenlik kilidini uygular.
Early Warning, Kill Switch'in günlük zarar veya drawdown eşiklerini değiştirmemeli. Sistemik uyarı tek başına LATCHED üretmemeli.
3.7. Veri zamanlaması ve güvenilirliği
ZORUNLU
Mevcut asof_date, available_at, source ve quality_status alanları korunmalı. Bunlara ortak analiz snapshot'ı ve piyasa seansı bilgisi eklenmeli.
3.8. Tarihsel test ve yanlış alarm
ZORUNLU
Yalnızca “kriz öncesinde skor yükseldi mi?” sorusu yeterli değil. Uyarı zamanı, yanlış alarm süresi, kaçırılan krizler, portföy kaybındaki azalma ve yeniden giriş gecikmesi birlikte ölçülmeli.

BIS'in erken uyarı değerlendirmesi de yalnızca istatistiksel tahmin başarısını değil, uyarının politika kararında kullanılabilirliğini, zamanlamasını ve kararlılığını esas alıyor. 

bis.org

4. Önerilen Global Market Early Warning mimarisi
4.1. Beş risk alanı
Risk alanı	Ağırlık önerisi	Ana girdiler
MACRO_VULNERABILITY	%15	Kredi/GDP, borç servis oranı, faiz, dolar, ekonomik daralma
CREDIT_BANKING_STRESS	%25	HY, CCC, IG spread, CDS, banka stres göstergeleri
FUNDING_LIQUIDITY	%20	OFR FSI funding bileşeni, repo, SOFR, Treasury likiditesi
MARKET_STRUCTURE	%20	Breadth, NH-NL, A/D, endeks trendi, sektör yayılımı
VOLATILITY_CROSS_ASSET	%20	VIX eğrisi, tahvil volatilitesi, dolar, emtia ve korelasyon

Bu ağırlıklar bilimsel olarak kanıtlanmış sabitler değildir. İlk araştırma tasarımını başlatmak için önerilen başlangıç değerleridir; tarihsel test ve ablation sonucunda kalibre edilmeleri gerekir.
4.2. Veri normalizasyonu
Farklı birimlerdeki veriler doğrudan toplanmamalı. Örneğin VIX puanı, kredi spreadi yüzde puanı ve repo faizi aynı ölçeğe sahip değildir.

Önerdiğim yöntem:
1. Her seriyi kendi geçmiş dağılımına göre değerlendir.
2. Seviye kadar değişim hızını da ölç.
3. Aykırı değerlere dayanıklı medyan ve MAD kullan.
4. Sonucu 0–100 risk skoruna dönüştür.
5. Aynı ekonomik olayı ölçen serileri tek risk alanında birleştir.
Örnek:
\[
Z_{robust} =
\frac{x_t-\operatorname{Median}(x_{t-n:t})}
{1.4826 \times MAD(x_{t-n:t})}
\]

Burada n için başlangıçta 5 yıllık geçmiş pencere düşünülebilir. Ancak bu pencere, tüm göstergeler için otomatik olarak uygun kabul edilmemeli. Günlük piyasa serileriyle çeyreklik makro seriler aynı pencere ve aynı güncelleme mantığıyla ele alınmamalı.

Önerilen alan skoru:
\[
S_d = 0.50P_{level}+0.30P_{change}+0.20P_{persistence}
\]

- P_level: Tarihsel seviyenin risk yüzdeliği.
- P_change: 5/20 günlük değişim hızının risk yüzdeliği.
- P_persistence: Bozulmanın devamlılığı.
Yüzdelik dönüşüm, normal dağılım varsayımı gerektirmeyen ampirik tarihsel sıralamayla yapılmalı. Bir seride geçmiş veri yetersizse model normal dağılım varsayarak yapay bir skor üretmemeli.
4.3. Nihai sistemik risk skoru
\[
S_{systemic} =
0.15S_{macro}
+0.25S_{credit}
+0.20S_{funding}
+0.20S_{structure}
+0.20S_{volatility}
\]

Bu skor tek başına karar vermeye yetmez. Alan sayısı, bağımsız teyit, veri kalitesi ve süreklilik de kontrol edilmelidir.

Neden? Kredi spreadleri ile CDS aynı kredi olayından etkilenebilir. İkisini iki bağımsız risk alanı gibi saymak sistemin risk algısını yapay olarak yükseltir. Bu nedenle çoklu doğrulama, gösterge sayısı üzerinden değil, bağımsız ekonomik risk alanları üzerinden yapılmalıdır.
4.4. Veri güvenilirliği ve skor kapsamı
Her alan için veri kapsama oranı hesaplanmalı:
\[
Coverage_d =
\frac{\text{Geçerli zorunlu veri sayısı}}
{\text{Toplam zorunlu veri sayısı}}
\]

Önerilen davranış:
- Kritik veri yoksa ilgili alan NOT_AVAILABLE olmalı.
- Eksik değer sıfır risk olarak kabul edilmemeli.
- Kritik veri güncel değilse alan DEGRADED olmalı.
- Yeterli alan bulunmadan NORMAL sonucu üretilmemeli.
- Veri kapsamı düşükse sistem DATA_DEGRADED uyarısı vermeli.
Bu yaklaşım, veri gelmediği için riskin düşük göründüğü hatayı önler.
5. Systemic Risk Engine karar mantığı
5.1. Önerilen risk durumları
Aşağıdaki eşikler başlangıç mühendislik önerisidir; tarihsel backtest ve proje sahibi onayı olmadan kanonik eşik olarak kullanılmamalıdır.
Durum	Önerilen koşul	Sistem davranışı
NORMAL	Skor 45 altında, yaygın bozulma yok	Normal karar akışı
EARLY_WARNING	Skor 55 ve üzerinde veya en az iki bağımsız alanda 65 üzeri bozulma	Risk uyarısı, yeni risk artışını dikkatle değerlendir
RISK_ESCALATION	Skor 70 ve üzerinde, en az üç bağımsız alanda bozulma ve kredi/fonlama teyidi	Yeni pozisyon riskini azaltma değerlendirmesi
SYSTEMIC_CRISIS	Skor 85 ve üzerinde, en az üç alanda ağır bozulma; kredi/fonlama veya piyasa işleyişinde doğrulanmış stres	Portföy çapında acil risk incelemesi ve kullanıcıya aksiyon önerisi

Hızlı eskalasyon istisnası: İki bağımsız alanda çok ağır bozulma ve resmi piyasa işleyişi/fonlama aksaklığı teyidi varsa, iki günlük süreklilik koşulu beklenmeden SYSTEMIC_CRISIS değerlendirmesi yapılabilir. Tek başına VIX yükselişi bu istisnayı çalıştırmamalı.
5.2. Süreklilik ve geri dönüş
Yanlış alarmı önlemek için durumlar anlık skorla sürekli değiştirilmemeli.
- Yükseliş yönünde en az iki ardışık geçerli gözlem aranmalı; ağır stres istisnası ayrıca tanımlanmalı.
- Düşüş yönünde daha düşük bir geri dönüş eşiği kullanılmalı.
- EARLY_WARNING seviyesinden NORMAL seviyesine dönmek için skorun 45'in altına inmesi ve bozulmanın en az 3–5 işlem günü boyunca teyit edilmesi önerilir.
- RISK_ESCALATION ve SYSTEMIC_CRISIS seviyelerinde normalleşme için kredi, fonlama ve piyasa genişliği alanlarında da iyileşme aranmalı.
Bu yapı histerezis sağlar: bir günlük iyileşme yüzünden risk durumu hemen normale dönmez.
5.3. Tek göstergeden kriz ilan edilmemesi
Örnek kararlar:
- VIX yükseldi, kredi spreadleri sabit, breadth sağlıklı: EARLY_WARNING veya yalnız volatilite uyarısı.
- VIX düşük, CCC ve HY spreadleri hızla genişliyor, banka stresi yükseliyor: kredi/fonlama teyidiyle EARLY_WARNING veya RISK_ESCALATION.
- Endeks güçlü ama hisselerin büyük bölümü 50 ve 200 günlük ortalamaların altına düşüyor: piyasa yapısı uyarısı.
- Kredi spreadleri, fonlama stresi, Treasury likiditesi ve breadth aynı anda bozuluyor: SYSTEMIC_CRISIS değerlendirmesi.
5.4. Veri bozulması ile piyasa krizinin ayrılması
Veri kaynağının çalışmaması, fiyatın aniden sıçraması veya veri sağlayıcının gecikmesi sistemik kriz olarak sınıflandırılmamalı.

Bunlar ayrı bir DATA_DEGRADED durumuna yönlendirilmeli. Ancak kritik risk verileri yoksa yeni risk artırıcı kararların güvenilirliği düşürülmeli. Bu, ARFEZ'in mevcut WAIT(DATA_QUALITY) yaklaşımıyla uyumludur.
6. Portfolio Risk Overlay tasarımı
6.1. Tek tek hisseler değil, ortak faktörler
Her pozisyon için faktör maruziyeti hesaplanmalı:
\[
E_f = \sum_{i=1}^{N} w_i \times \beta_{i,f}
\]

- \(w_i\): Pozisyonun portföy ağırlığı.
- \(\beta_{i,f}\): Hissenin ilgili faktöre duyarlılığı.
- \(E_f\): Portföyün toplam faktör maruziyeti.
Örnek: İki şirket farklı sektörlerde listelenebilir; ancak ikisi de yüksek sermaye harcaması yapan AI veri merkezi ekosistemine, yüksek faiz ortamına ve yarı iletken tedarik zincirine duyarlı olabilir. Sadece sektör sınıflandırması bu ortak riski yeterince göstermez.
6.2. Korelasyon ve stres korelasyonu
Mevcut ARFEZ'de korelasyon kontrolü zaten var. Yeni öneri, bu kontrolü kriz senaryolarıyla genişletmek:
- Normal dönem korelasyonu.
- Son 60 işlem günü korelasyonu.
- Son 126 işlem günü korelasyonu.
- Tarihsel stres dönemlerindeki korelasyon.
- Ortak faktör kaynaklı korelasyon.
Korelasyon matrisi, sınırlı örneklemde aşırı oynaklaşabileceği için shrinkage gibi sağlamlaştırma yöntemleriyle değerlendirilmelidir. Sadece 20–30 günlük kısa bir pencereye dayanarak portföy risk kararı verilmemeli.
6.3. Portföy stres senaryoları
Senaryo	Ana şok	İzlenecek portföy etkisi
GFC tipi kredi krizi	HY/CCC spread artışı, fonlama daralması	Kredi duyarlı pozisyonlar ve ortak korelasyon
COVID tipi likidite şoku	Hızlı satış, dolar ve nakit talebi, piyasa derinliği kaybı	Gap riski, likidite ve aynı anda satış baskısı
2022 tipi faiz şoku	Faiz ve tahvil volatilitesi artışı	Duration ve yüksek değerlemeli büyüme hisseleri
2023 tipi banka stresi	Banka fonlaması ve mevduat çıkışı	Banka, teknoloji finansmanı ve kredi kanalı

ARFEZ'in mevcut PORTFOLIO_STRESS_CAP_PCT = 0.08 ve STRESS_RISK_BUDGET_PCT = 0.015 limitleri bu yeni katman tarafından keyfî biçimde değiştirilmemeli. Yeni katman önce ilave stres kaybı tahmini ve limit ihlali uyarısı üretmeli. Limitlerin değiştirilmesi ayrı bir karar olmalı.
6.4. Portföy kararına etkisi
Sistem durumu	Yeni pozisyon	Mevcut pozisyonlar
NORMAL	Mevcut AL kuralları	Mevcut SAT ve stop kuralları
EARLY_WARNING	Risk artırıcı kararlar için ek inceleme	Ortak faktör ve korelasyon uyarısı
RISK_ESCALATION	Yeni pozisyon boyutunu azaltma değerlendirmesi	TRIM/REDUCE_REVIEW değerlendirmesi
SYSTEMIC_CRISIS	Yeni risk açılmasını durdurma yönünde kullanıcıya öneri	Portföy çapında risk azaltma ve likidite planı

Burada önerilen yeni risk azaltma çarpanları veya pozisyon azaltma yüzdeleri henüz belirlenmemeli. Önce mevcut ARFEZ risk matematiğiyle aynı veri üzerinde test edilip sermaye koruma katkısı ölçülmeli. Böylece yeni overlay, doğrulanmamış sabitlerle mevcut risk bütçesini bozmaz.
7. Early Warning – Kill Switch görev ayrımı
Bu ayrım kritik.
Özellik	Early Warning	Kill Switch
Ana amaç	Öncü risk tespiti	Gerçekleşmiş zarar/operasyonel riskten korunma
Veri	Kredi, fonlama, makro, breadth, likidite	Günlük zarar, drawdown, broker/operasyonel hata
Çıktı	Sistemik risk durumu	NORMAL/RESTRICTED/TRIGGERED/LATCHED/RECOVERING
Pozisyon etkisi	Risk azaltma değerlendirmesi	Mevcut kanonik güvenlik aksiyonları
Tek başına tüm pozisyonları kapatır mı?	Hayır	Şartnamedeki LATCHED davranışı geçerli
Reset	Risk skorunun normalleşmesi	Bölüm 80 reset protokolü

Mevcut Kill Switch eşiklerine dokunulmamalı.

Şartnamede yer alan günlük zarar eşikleri L1 -%2, L2 -%4, L3 -%6; drawdown eşikleri ise L1 -%8, L2 -%12, L3 -%15 olarak korunmalı. Yeni erken uyarı motoru bu eşikleri değiştiren bir mekanizma olmamalı.

Özellikle SYSTEMIC_CRISIS durumunun otomatik olarak LATCHED oluşturması yanlış olur. Çünkü bir piyasa çöküşü ihtimali ile gerçekleşmiş portföy kaybı aynı şey değildir. Early Warning yeni bir karar girdisi sağlar; Kill Switch kendi kanonik şartlarıyla bağımsız çalışır.
8. Veri kaynakları ve maliyet analizi
Aşağıdaki kaynaklar, mimariyi başlatmak için en uygun adaylardır. Ücretsiz erişim, ticari kullanım hakkı ve veri lisansı aynı şey değildir.
Veri grubu	Kaynak	Sıklık / gecikme	Maliyet ve sınırlama
Finansal sistem stresi	OFR Financial Stress Index	Günlük; yaklaşık 2 iş günü gecikmeli	Kamuya açık; indirilebilir
Finansal koşullar	Chicago Fed NFCI/ANFCI	Haftalık; çarşamba 08:30 ET, önceki cuma verisi	Kamuya açık; geçmiş değerler revize edilebilir
HY spread	ICE BofA / FRED	Günlük kapanış	FRED'de erişim var; ICE veri hakları ve tarihsel erişim sınırlamaları var
CCC spread	ICE BofA / FRED	Günlük kapanış	FRED'de erişim var; 2026 Nisan itibarıyla FRED serisinde 3 yıllık geçmiş sınırlaması belirtiliyor
BBB spread	ICE BofA / FRED	Günlük kapanış	Aynı lisans ve geçmiş veri sınırlamaları
VIX	Cboe	Günlük tarihsel kapanış; term structure gün içi	Temel tarihsel değerler kamuya açık; özel opsiyon/futures geçmişi ücretli olabilir
Repo / SOFR	New York Fed	SOFR günlük; bazı repo istatistikleri aylık	Resmî kaynak; işlem detaylarının tümü anlık değildir
DSR / Credit-to-GDP	BIS	Çeyreklik ve uzun dönemli	Kamuya açık; kısa vadeli alarm değil, kırılganlık göstergesi
Banka CDS / kredi endeksleri	ICE / S&P Global Market Intelligence ve benzeri	Sağlayıcıya göre değişir	Genellikle lisanslı/ücretli
Breadth	Endeks bileşenlerinin fiyat verilerinden hesaplama	Günlük veya gün içi	Veri sağlayıcısına göre değişir; tarihsel bileşen listesi gerekir

8.1. Önemli veri lisansı uyarısı
FRED üzerinden veri çekilebilmesi, her serinin ticari kullanım hakkının ücretsiz olduğu anlamına gelmez. FRED API kullanım şartları, üçüncü taraflara ait serilerin kendi telif ve lisans koşullarına tabi olduğunu belirtiyor. ICE BofA spread serilerinde bu ayrım özellikle önemlidir. Ayrıca HY/CCC serilerinde 2026 Nisan itibarıyla FRED tarafında üç yıllık geçmiş sınırlaması belirtilmiştir. Uzun tarihsel kriz testi için doğrudan lisanslı ICE verisi veya kullanım hakkı açıkça doğrulanmış alternatif gerekecektir. 

fred.stlouisfed.org+3

8.2. En düşük maliyetli başlangıç seti
İlk sürüm için pahalı CDS ve emir defteri verilerine bağımlı olmak gerekmiyor.

Önerilen başlangıç:
1. OFR FSI.
2. Chicago Fed NFCI/ANFCI.
3. FRED üzerinden erişilebilen HY, CCC ve BBB spread serileri; kullanım lisansı doğrulanarak.
4. Cboe günlük VIX tarihçesi.
5. New York Fed SOFR.
6. BIS DSR ve kredi/GDP göstergeleri.
7. ARFEZ'in kullandığı hisse fiyat verilerinden breadth ve sektör yayılımı hesaplama.
Bu set, araştırma ve ilk shadow-mode testleri için yeterli bir başlangıç sağlayabilir. Ancak gerçek zamanlı fonlama/likidite bozulmasını veya banka bazında mevduat kaçışını eksiksiz ölçtüğü iddia edilemez.

OFR FSI'nin günlük ve küresel kapsama sahip olması, Chicago Fed NFCI'nin 105 ölçümü birleştirmesi, başlangıç veri maliyetini azaltan önemli avantajlardır. 

Office of Financial Research+1

8.3. Pahalı veya ertelenmesi gereken kaynaklar
- Banka ve şirket CDS verileri: yüksek maliyet ve lisans yükü nedeniyle ilk fazda ertelenebilir.
- L2/L3 emir defteri: mevcut ARFEZ şartnamesi de bu verinin bulunmadığını açıkça belirtiyor. Bu nedenle gerçek kuyruk tükenmesi veya derinlik analizi iddia edilmemeli.
- Gerçek zamanlı global repo işlem verisi: kamuya açık günlük/aylık serilerle aynı şey değildir.
- Çok sayıda ülkeye ait anlık banka mevduat akışları: çoğu durumda kamuya açık ve zamanında erişilebilir değildir.
New York Fed'in SOFR tanımı, bu oranın teminatlı gecelik borçlanma maliyetini ölçtüğünü gösteriyor. Ancak tek başına SOFR seviyesinden piyasanın fonlama stresini kesin olarak çıkarmak doğru değildir; oran, repo talebi, işlem hacmi, teminat koşulları ve diğer piyasa göstergeleriyle birlikte değerlendirilmelidir. 

newyorkfed.org+1

9. Tarihsel kriz testleri ve doğrulama yöntemi
Burada iki şeyi ayırmak gerekiyor:
- Kriz sırasında hangi göstergelerin bozulduğu tarihsel kaynaklarla gösterilebilir.
- Bu göstergelerin ARFEZ tarafından hangi tarihte uyarı üreteceği ancak nokta-zamanlı veriyle backtest edilerek kanıtlanabilir.
Aşağıdaki değerlendirme bir tarihsel kanıt özeti ve test tasarımıdır; ARFEZ'in bu krizleri önceden yakaladığına ilişkin bir backtest sonucu değildir.
9.1. 2008 Küresel Finansal Krizi
Yüksek önem — tarihsel test zorunlu
Görülebilecek sinyaller:
- Kredi spreadlerinin genişlemesi.
- Banka ve yatırım bankası fonlama riskleri.
- Kısa vadeli fonlama piyasalarına erişimin bozulması.
- CDS ve karşı taraf kredi riskinin yükselmesi.
- Para piyasası fonlarında geri çekilme.
- Hisse piyasasında yaygın riskten kaçış.
Federal Reserve'in 2008 yıllık raporu, Bear Stearns'in kısa vadeli finansman piyasalarına erişimini kaybetmesinin likidite krizine dönüştüğünü ve finansal istikrarı tehdit ettiğini kaydediyor. Bernanke'nin 2009 değerlendirmesi ise Lehman sonrasında para piyasası fonlarından ciddi çıkışlar, kısa vadeli fonlama bozulması ve kredi spreadlerinde sıçrama olduğunu anlatıyor. 

federalreserve.gov+2

ARFEZ açısından sonuç: Sadece VIX veya S&P 500 düşüşünü beklemek yetersiz kalırdı. Kredi ve fonlama alanlarının bağımsız izlenmesi çok daha erken risk değerlendirmesi sağlayabilirdi. Ancak sistemin uyarı tarihini ve ne kadar erken uyaracağını söylemek için tarihsel seriler gerekir.
9.2. 2020 COVID-19 piyasa çöküşü
Yüksek önem — ani şok senaryosu
Görülebilecek sinyaller:
- Riskli varlıklarda sert satış.
- Kredi spreadlerinde genişleme.
- VIX ve diğer volatilite ölçülerinde sıçrama.
- Dolar ve nakit talebinin yükselmesi.
- Treasury piyasasında alış-satış spreadlerinin açılması ve derinliğin düşmesi.
- Para piyasası ve kısa vadeli fonlama piyasalarında baskı.
Federal Reserve'in Haziran 2020 raporu, COVID şokunun ardından kredi spreadlerinin GFC sonrasındaki en yüksek seviyelere çıktığını, hisse volatilitesinin sert yükseldiğini ve bazı piyasalarda fiyat keşfi ile işlem koşullarının bozulduğunu belirtiyor. Treasury piyasasında ise yatırımcıların nakde geçmek için güvenli varlıkları bile sattığı görüldü. 

federalreserve.gov+2

ARFEZ açısından sonuç: COVID, erken uyarı motorunun tek başına çözebileceği bir problem değildir. Şokun dışsal ve hızlı olması nedeniyle motor, çöküş başlamadan önce yeterli sinyal bulamayabilir. Bu nedenle:
- Önceden biriken finansal kırılganlıkları ölçmeli.
- Şok başladıktan sonra piyasa işleyişi ve fonlama bozulmasını hızla yakalamalı.
- Ani şoklarda çok uzun doğrulama süresi beklememeli.
Bu kriz, sistemin yanlış alarm üretmeden hızlı eskalasyon yapabilme kapasitesini test etmelidir.
9.3. 2022 faiz artışları ve tahvil piyasası stresi
Önemli — sistemik olmayan ağır piyasa stresi testi
Federal Reserve'in 2022 raporları, tahvil piyasası derinliğinin düştüğünü, bid-ask spreadlerinin genişlediğini ve faiz belirsizliğiyle birlikte hisse ve tahvil piyasası likiditesinin zayıfladığını belirtiyor. Ancak bazı dönemlerde piyasa işleyişi bozulma seviyesine ulaşmamıştı. 

Monetary Policy: Monetary Policy Report (Branch)+3

ARFEZ açısından sonuç: 2022 örneği, RISK_ESCALATION ile SYSTEMIC_CRISIS arasındaki ayrımı test etmek için özellikle değerli.

Faiz şoku, değerleme ve duration hassasiyeti yüksek portföylerde ciddi kayıplar yaratabilir. Fakat her faiz kaynaklı piyasa düşüşü finansal sistem krizi değildir.
9.4. 2023 ABD bölgesel bankacılık stresi
Önemli — banka bazlı risk testi
Federal Reserve'in SVB incelemesi, bankanın yoğunlaşmış müşteri tabanı, yüksek sigortasız mevduat oranı ve faiz artışları nedeniyle yatırım portföyünde biriken zararlar gibi kırılganlıkları öne çıkarıyor. Mayıs 2023 Financial Stability Report ise bazı bankalarda ciddi fonlama baskısı yaşanırken bankacılık sisteminin genelinde aynı seviyede stres bulunmadığını belirtiyor. 

April 2023+3

ARFEZ açısından sonuç: Küresel bileşik stres endeksleri tek bir bankanın hızla mevduat kaybetmesini önceden yakalamayabilir. Bu nedenle banka riskini iki düzeyde izlemek gerekir:
- Sistem düzeyi: banka endeksi, banka CDS, kredi koşulları, OFR/Chicago Fed ölçümleri.
- Kurum düzeyi: mevduat yoğunlaşması, sigortasız mevduat, menkul kıymet vade riski, toptan fonlamaya bağımlılık.
Kurum düzeyindeki bilanço verileri çoğunlukla gecikmeli olduğundan gerçek zamanlı mevduat kaçışı tespiti garanti edilemez.
9.5. Tarihsel test matrisi
Kriz	Ana test alanı	Beklenen davranış
2008	Kredi ve fonlama	Kredi stresi ve finansal kurum riskiyle erken eskalasyon
2020	Ani likidite şoku	Çok hızlı stres tespiti ve piyasa işleyişi uyarısı
2022	Faiz ve tahvil likiditesi	Risk escalation; otomatik sistemik kriz ilanından kaçınma
2023	Banka yoğunlaşması	Banka bazlı kırılganlık uyarısı ve yayılma kontrolü

9.6. Zorunlu backtest ölçümleri
1. Average Warning Lead Time: Krizden önceki ortalama uyarı süresi.
2. Missed Crisis Rate: Hiç uyarı üretilemeyen kriz oranı.
3. False Positive Rate: Kriz olmayan dönemde üretilen yanlış uyarı oranı.
4. False Alarm Duration: Yanlış uyarının kaç gün sürdüğü.
5. Portfolio MaxDD Reduction: Overlay kullanıldığında maksimum drawdown değişimi.
6. Net Return Impact: İşlem maliyetleri ve kaçırılan yükselişler dahil getiri farkı.
7. Re-entry Delay: Risk normale döndükten sonra yeniden pozisyon alma gecikmesi.
8. Risk Budget Utilization: Uyarı dönemlerinde kullanılan stres risk bütçesi.
Test yöntemi: Walk-forward ve leave-one-crisis-out yaklaşımı kullanılmalı. Örneğin 2008 ve 2020 dönemlerinde kalibre edilen eşikler 2022 ve 2023 üzerinde test edilmeli; ardından dönemler değiştirilerek sonuçların tutarlılığı ölçülmeli.

Ayrıca veri revizyonları ve yayın gecikmeleri hesaba katılmalı. Bir veri 2008'de bugünkü haliyle sonradan revize edilmişse, o gün gerçekten erişilebilir olan değer kullanılmalı. Aksi halde backtest geleceği görme yanılgısına düşer.
10. Yanlış alarm ve gecikmeli uyarı riskleri
Risk	Neden	Çözüm
VIX kaynaklı panik alarmı	Tek göstergeye aşırı ağırlık	Bağımsız kredi/fonlama teyidi
Spread kaynaklı yanlış alarm	Geçici fiyatlama bozulması	Seviye + değişim + süreklilik
Breadth bozulması	Sağlıklı düzeltme dönemleri de breadth'i zayıflatır	Kredi ve likidite alanıyla doğrulama
Veri gecikmesi	Haftalık/aylık göstergeler günlük veri gibi kullanılır	Veri tazeliği ve seans etiketleri
Çok fazla gösterge	Aynı ekonomik olayın çift sayılması	Faktör gruplama ve korelasyon kontrolü
Geç uyarı	Aşırı doğrulama beklenmesi	İki ağır bağımsız alanda hızlı eskalasyon
Gereksiz satış	Uyarı skorunun doğrudan EXIT üretmesi	Risk uyarısı ile pozisyon çıkışını ayırma

10.1. En önemli tasarım kuralı
Sistemik risk skoru, tek başına satış emri veya otomatik EXIT üretmemeli.

Risk skoru:
- Portföy riskini yeniden değerlendirmeli.
- Yeni pozisyon riskini artırmayı kısıtlama önerisi sunmalı.
- Ortak faktör yoğunlaşmasını göstermeli.
- Mevcut pozisyonlar için SAT motoruna ek risk bağlamı sağlamalı.
- Kullanıcıya hangi verilerin kararın arkasında olduğunu açıklamalı.
Bu sayede normal piyasa düzeltmelerinde gereksiz satış olasılığı azaltılır.
11. ARFEZ v7.0 ile entegrasyon planı
Mevcut bileşen	Korunacak işlev	Yeni sistemin katkısı
S_Regime	Mevcut rejim ve hisse çıkış skoru	Sistemik risk durumunu ek bağlam olarak sunma
Exit Risk Score	Hisse bazlı SAT skoru	Makro ve sistemik risk teyidi
Macro Analysis	Makro faktör analizi	Kırılganlık ve finansal stres ölçümleri
Portfolio Risk Management	VaR, ES, sektör/faktör sınırları	Stres korelasyonu ve faktör bazlı portföy etkisi
Kill Switch	Mevcut beş durumlu makine	Yalnızca bilgi/uyarı; kanonik eşiklere müdahale yok
Position Management	Pozisyon takibi, HWM, stop, cooldown	Ortak risk faktörü ve portföy etkisi
Risk Budget	Mevcut risk matematiği	Yeni pozisyon riskinin azaltılmasını değerlendiren ek girdi
Günlük karar akışı	AL/SAT/WAIT	Nihai karara sistemik risk durumunu ekleme

11.1. Öncelik sırası
1. Kill Switch ve veri kalite kapıları.
2. Systemic Risk Engine.
3. Portfolio Risk Overlay.
4. Hisse bazlı AL/SAT motorları.
5. Kullanıcıya gösterilecek aksiyon önerisi.
Burada güvenlik açısından önemli olan, yeni overlay'in mevcut koruyucu kuralları gevşetememesidir.
11.2. Önerilen çıktı alanları
Her sistemik risk değerlendirmesinde aşağıdaki alanların bulunması önerilir:
Alan	İşlev
systemic_risk_state	NORMAL / EARLY_WARNING / RISK_ESCALATION / SYSTEMIC_CRISIS
systemic_risk_score	0–100 genel risk
domain_scores	Beş alanın ayrı skorları
confirmed_domains	Birbirini doğrulayan bağımsız alanlar
risk_persistence	Bozulmanın süresi
data_coverage	Veri kapsama oranı
data_quality_status	VALID / DEGRADED / MISSING vb.
analysis_timestamp	Analiz zamanı, UTC
market_data_cutoff	Kullanılan piyasa verisinin kesim zamanı
session_state	PRE_MARKET / REGULAR / AFTER_HOURS / CLOSED
portfolio_impact_score	Portföy üzerindeki tahmini sistemik etki
recommended_action	HOLD / REVIEW / REDUCE_REVIEW / ACTION_REQUIRED
evidence_refs	Kararı destekleyen veri ve kaynaklar

Bu alanlar öneridir; mevcut şemalara doğrudan eklenmiş veya kodlanmış değillerdir.
12. Öncelik sırasına göre çözüm listesi
Sıra	Öneri	Sınıf	Gerekçe
1	Systemic Risk Engine	ZORUNLU	Farklı risk alanlarını birleştiren ana karar katmanı
2	Credit & Funding Stress Monitor	ZORUNLU	VIX öncesi kredi/fonlama bozulmasını izleme
3	Market Structure Radar	ZORUNLU	Endeks içi zayıflığı ölçme
4	Portfolio Risk Overlay	ZORUNLU	Ortak faktör ve stres korelasyonunu ölçme
5	Veri zamanlama ve kalite standardı	ZORUNLU	Yanlış ve gecikmeli veriyle karar üretilmesini önleme
6	Kriz bazlı walk-forward test	ZORUNLU	Yanlış alarm ve kaçırılan krizleri ölçme
7	OFR FSI ve NFCI entegrasyonu	ÖNEMLİ	Hazır bileşik finansal stres verileri
8	BIS DSR / Credit-to-GDP	ÖNEMLİ	Orta/uzun vadeli kırılganlık ölçümü
9	Banka bazlı CDS ve özel kredi verileri	ÖNEMLİ	Banka ve kredi riskinde hassasiyet
10	L2/L3 order book ve gerçek zamanlı repo derinliği	OPSİYONEL	İlk fazda yüksek maliyet ve entegrasyon yükü
11	LLM tabanlı tek başına kriz tahmini	GEREKSİZ	Deterministik risk ölçümlerinin yerine geçmemeli
12	VIX'e dayalı otomatik tüm pozisyonları kapatma	GEREKSİZ	Tek sinyalle panik satışına neden olabilir

13. Açıkta kalan sorunlar ve veri ihtiyaçları
Bu mimarinin gerçek sisteme dönüşebilmesi için aşağıdaki konular çözülmelidir:
13.1. Veri geçmişi
- 2008'e kadar uzanan HY/CCC/IG spread tarihçesi.
- CDS endeksleri için tarihsel ve lisanslı veri.
- Nokta-zamanlı S&P 500 ve Nasdaq bileşen listeleri.
- 2008, 2020, 2022 ve 2023 dönemleri için piyasa derinliği ve likidite verileri.
- Banka bazında mevduat ve fonlama verilerinin yayın tarihleri.
13.2. Portföy faktörleri
- Her pozisyon için 252 günlük faktör beta tahmini.
- AI/yarı iletken/veri merkezi gibi tematik faktörlerin açık tanımı.
- Stres dönemlerinde korelasyon matrisinin güvenilirliği.
- Portföyün normal ve kriz koşullarındaki tahmini kayıp dağılımı.
13.3. Eşiklerin kalibrasyonu
- Skor alanlarının ağırlıkları.
- Risk durumlarının yükselme ve düşme eşikleri.
- Kaç günlük süreklilik aranacağı.
- Hangi veri eksikliğinin DATA_DEGRADED oluşturacağı.
- Risk azaltma önerisinin pozisyon boyutuna nasıl aktarılacağı.
Bu kararlar proje sahibinin onayı ve tarihsel test sonucu olmadan kanonik parametreye dönüştürülmemeli.
13.4. Veri tazeliği ve seans standardı
Mevcut available_at PIT kuralı korunmalı; fakat tüm verilerin aynı anda oluştuğu varsayılmamalı.

Önerilen zaman standardı:
- analysis_timestamp: Analizin üretildiği UTC zamanı.
- market_data_cutoff: Hangi piyasa kapanışına veya veri kesimine kadar olan verinin kullanıldığı.
- session_state: Piyasanın hangi seansında olunduğu.
- data_source: Veri sağlayıcısı.
- data_freshness: Kaynağın kendi yayın sıklığına göre veri yaşı.
- stale_data_flag: Veri beklenen güncelleme zamanını aştı mı?
- data_quality_status: Veri geçerli mi, gecikmiş mi, eksik mi, çelişkili mi?
Önemli ayrıntı: Günlük hisse kapanışı, haftalık NFCI ve iki iş günü gecikmeli OFR FSI aynı veri kesim saatine sahipmiş gibi birleştirilmemeli. Her veri kendi gerçek yayın ve erişim zamanı üzerinden değerlendirilmelidir.
13.5. Yeniden giriş mekanizması
Risk azaldığında doğrudan bütün pozisyonları yeniden açmak yerine üç aşamalı yeniden giriş öneriyorum:
1. REENTRY_OBSERVATION: Kredi/fonlama ve piyasa genişliği iyileşiyor mu?
2. REENTRY_PARTIAL: ARFEZ'in mevcut AL kapıları geçiliyor mu, portföy stres riski düşmüş mü?
3. REENTRY_NORMAL: Sistemik risk durumu normalleşmiş, yeni pozisyonlar mevcut risk kurallarından geçmiş mi?
Bu mekanizma Kill Switch'in LATCHED → RECOVERING → NORMAL protokolünün yerine geçmez. Kill Switch reseti kendi kurallarıyla yapılır; yeni sistem sadece piyasaya yeniden girişin risk değerlendirmesini sağlar.
14. Nihai teknik öneri
ARFEZ AI v7.0 için en doğru çözüm, yeni bir hisse analiz motoru değil; mevcut makro, piyasa rejimi, portföy risk ve Kill Switch katmanlarının üzerinde çalışan bağımsız bir Global Systemic Risk Overlay tasarlamaktır.

Bunun beş temel bileşeni olmalı:
1. GLOBAL MARKET RADAR
2. CREDIT & FUNDING STRESS MONITOR
3. MARKET STRUCTURE RADAR
4. SYSTEMIC RISK ENGINE
5. PORTFOLIO RISK OVERLAY
Bu mimarinin nihai kararları mevcut ARFEZ Decision Layer'a aktarılmalı; mevcut AL, SAT, stop-loss, take-profit, risk bütçesi ve Kill Switch kuralları korunmalıdır.
Uygulama önceliği
1. Faz 1 — Düşük maliyetli veri katmanı
   
   OFR FSI, NFCI, HY/CCC/BBB spreadleri, VIX, SOFR, breadth.
2. Faz 2 — Systemic Risk Engine
   
   Alan skorları, bağımsız teyit, süreklilik, veri güvenilirliği ve durum geçişleri.
3. Faz 3 — Portfolio Risk Overlay
   
   Faktör maruziyeti, stres korelasyonu, kriz senaryoları ve portföy kayıp tahmini.
4. Faz 4 — Tarihsel doğrulama
   
   2008, 2020, 2022, 2023 walk-forward ve yanlış alarm testleri.
5. Faz 5 — Shadow mode
   
   Mevcut AL/SAT kararlarını değiştirmeden paralel çalıştırma; gerçek zamanlı uyarıların ve portföy etkisinin ölçülmesi.

Son karar
- Mevcut ARFEZ mimarisi çöpe atılmamalı. Makro, rejim, VaR, ES, portföy sınırları ve Kill Switch zaten önemli bir temel oluşturuyor.
- Eksik olan, sistemik riskin bağımsız ve bütünleşik değerlendirilmesi.
- En yüksek öncelik kredi/fonlama stresi ve piyasa genişliğinin ayrı risk alanları olarak sisteme bağlanması.
- En kritik güvenlik kuralı, erken uyarının doğrudan otomatik satışa dönüşmemesi.
- En önemli doğrulama şartı, tarihsel krizlerde yanlış alarm ve portföy koruma etkisinin ölçülmesi.
Bu araştırma sonucunda önerdiğim mimari, ARFEZ'in sermaye koruma kabiliyetini geliştirmek için güçlü bir adaydır; fakat tarihsel backtest ve canlı shadow-mode doğrulaması tamamlanmadan başarılı veya güvenilir olduğu iddia edilmemelidir.

Kaynak notu: Bu çalışmada başta Federal Reserve, New York Fed, Chicago Fed, OFR, BIS, Cboe ve FRED/ALFRED kaynakları kullanıldı. Önemli referanslar:
- OFR Financial Stress Index — günlük finansal stres ölçümü.
- Chicago Fed NFCI — finansal koşullar.
- BIS Debt Service Ratios — borç servis kırılganlığı.
- BIS Early Warning Indicators — erken uyarı yöntemlerinin değerlendirilmesi.
- Federal Reserve Financial Stability Reports — finansal sistem kırılganlıkları.
- Cboe VIX Term Structure — volatilite vade yapısı.
Bu aşamanın teslim statüsü: Bağımsız araştırma ve mimari tasarım. Ana şartnameye ekleme, kod geliştirme, parametreleri kanonikleştirme veya GitHub üzerinde değişiklik yapılmadı.
