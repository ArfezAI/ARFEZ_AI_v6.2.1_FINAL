İlettiğin görev metnini okudum. İstenen çalışma, ARFEZ AI v7.0 şartnamesine göre mevcut portföyün ve 42 takip adayının bağımsız analizini yapmak; günlük/haftalık sinyalleri ayırmak ve sonunda somut tutma, azaltma, satma ve yeni alım kararları sunmak.

Önemli bir sınır: Portföy ekranındaki bazı bilgiler eksik ve verilen fiyatlar 6–8 Aralık tarihli. Bunları 9 Aralık 2026 güncel fiyatı gibi kullanmayacağım. Ayrıca şartnamede kapalı veya doğrulanmamış motorları çalışmış gibi göstermeyeceğim.

**Şartname doğrulamasında kritik bulgu:** Teknik kapatma raporu, depoda gerçek `arfez/` Python modüllerinin bulunmadığını ve 40 testin hiçbirinin çalıştırılmadığını açıkça belirtiyor. Dolayısıyla v7.0'ın kuralları ve prototipleri üzerinden karar mantığını uygulayabilirim; fakat sonuçları çalışan, test edilmiş ARFEZ motorunun ürettiği sinyaller olarak sunamam. Rapor ayrıca sermaye rotasyonunu, asimetrik TP/SL'yi ve bazı ek skor motorlarını kapalı tutuyor. Bunları aktifmiş gibi kullanmayacağım.

# **ARFEZ AI v7.0 — Portföy ve Yeni Alım Adayları Analiz Raporu**

Portföy riski: Yüksek yoğunlaşma

Yeni AL: Doğrulanmış aday yok

Otomatik işlem: Kapalı

**Analiz tarihi:** 9 Aralık 2026\
**Kapsam:** 4 ABD hisse pozisyonu, ASELSAN ve 42 takip adayı.

## **1. Yönetici kararı**

Önce doğrudan sonucu vereyim:

- **GOOGL:** Tut, yeni alım yapma; portföy ağırlığı nedeniyle azalt.
- **DDOG:** Tut, yeni alım yapma; portföy ağırlığı nedeniyle azalt.
- **META:** Tut; teknik görünüm diğer pozisyonlardan daha olumlu. Ancak ağırlık sınırı nedeniyle azalt.
- **SKHY:** Tut, ekleme yapma; yarı iletken yoğunlaşmasını azaltmak için pozisyonu küçült.
- **ASELS:** ARFEZ v7.0 Faz-1 kapsamı dışında. Mevcut zarar tek başına SAT gerekçesi değil; manuel değerlendirme gerekli.
- **Yeni alım:** Şu an ARFEZ'in zorunlu AL kapılarının tamamını geçtiğini kanıtlayabildiğim bir hisse yok.
- **Nakit:** Yeni alım için acele etme. Mevcut 623,72 USD nakdi korumak daha doğru.

**Önemli ayrım:** Bunlar tamamlanmış araştırma sonucunda verdiğim bağımsız analist kararlarıdır. Çalışan ARFEZ motorunun ürettiği ve test edilmiş resmî sinyaller değildir.

## **2. ARFEZ v7.0 kurallarının doğrulanması**

Ana şartnamedeki karar mekanizmasını özellikle Bölüm 76–80A, 86 ve EK-F üzerinden değerlendirdim.

| Kural                        | v7.0 değeri               | Analizdeki karşılığı              |
| ---------------------------- | ------------------------- | --------------------------------- |
| Standart işlem riski         | %1                        | Pozisyon boyutu için üst sınır    |
| Cold Start işlem riski       | %0,5                      | Kalibrasyon yoksa daha düşük risk |
| Stres risk bütçesi           | %1,5                      | Gap stres kontrolü                |
| Maksimum pozisyon            | %7                        | Core pozisyonda %10               |
| Maksimum sektör              | %25                       | Sektör yoğunlaşması sınırı        |
| Maksimum faktör              | %30                       | Tematik yoğunlaşma sınırı         |
| Maksimum açık pozisyon       | 12                        | Portföy kapasitesi                |
| Minimum 20 günlük ADV        | 20 milyon USD             | Yeni AL için likidite kapısı      |
| Minimum fiyat                | 5 USD                     | Ana evren fiyat filtresi          |
| Minimum geçmiş               | 252 işlem günü            | Veri geçmişi filtresi             |
| AL güven kapısı              | DIR ≥60, RET ≥55, CLS ≥65 | Altında WAIT                      |
| Yeni alımda minimum net edge | %0,2                      | Altında WAIT                      |

### **Uygulama ve test durumu**

Teknik kapatma raporunda önemli bir sınır var: gerçek `arfez/` Python çalışma modülleri ve doğrulanmış canlı motor uygulaması bulunmuyor; belirtilen 40 testin çalıştırıldığına ilişkin kanıt da yok. Dokümandaki bazı kodlar prototip niteliğinde.

Bu nedenle:

- `ARFEZ_Score` ve `BUY_CANDIDATE` sonuçlarını gerçek motor çıktısı olarak üretemem.
- Kalibre edilmiş 1D/5D/20D olasılıkları uyduramam.
- `Exit_Risk_Score` için kapalı alt motorları aktif sayamam.
- `ENABLE_ASYMMETRIC_TPSL: false` olduğu için asimetrik TP/SL kullanamam.
- `ENABLE_CAPITAL_ROTATION: false` olduğu için sermaye rotasyonu motorunu çalışmış gibi gösteremem.
- `LIVE_EXECUTION_ALLOWED: false` ve `AUTO_EXECUTE_DEFAULT: false` nedeniyle hiçbir emir gönderildiğini iddia edemem.

Dolayısıyla bu raporda **şartnameye göre karar mantığı** ile **bağımsız teknik/fundamental değerlendirmeyi** ayrı tutuyorum.

## **3. Piyasa koşulları**

9 Aralık analizinde esas aldığım son tam ABD işlem günü 8 Aralık.

Reuters'ın 8 Aralık tarihli haberine göre:

- S&P 500 günü %0,47 yükselişle tamamladı.
- Nasdaq %0,85 yükseldi.
- Teknoloji hisseleri toparlandı.
- Yarı iletken endeksi genel teknoloji yükselişinin gerisinde kaldı.
- Piyasa, 9 Aralık Fed kararını ve 10 Aralık enflasyon verisini bekliyordu.
- Reuters'ın aktardığı piyasa beklentisi 25 baz puanlık faiz artırımı yönündeydi. Bu, kesinleşmiş karar değil, o tarihteki beklentiydi. 【turn246646view3】

**Yorumum:** Teknoloji hisselerindeki toparlanmayı yeni ve teyit edilmiş bir yükseliş trendi olarak değerlendirmiyorum. Özellikle yarı iletken hisselerinde sert hareketler ve yüksek volatilite devam ediyor. Fed ve enflasyon verisi öncesinde yeni pozisyon açmak için teyit beklemek daha mantıklı.

## **4. Mevcut portföy analizi**

### **4.1. Portföy dağılımı**

Bilinen ABD varlıkları:

| Kalem                          | Değer         |
| ------------------------------ | ------------- |
| GOOGL                          | $286,93       |
| DDOG                           | $263,19       |
| META                           | $205,30       |
| SKHY                           | $204,12       |
| **ABD hisseleri toplamı**      | **$959,54**   |
| USD nakit                      | $623,72       |
| **Bilinen USD varlık toplamı** | **$1.583,26** |

DDOG

GOOGL

META

SKHY

USD nakit

Bilinen USD portföyü içindeki ağırlıklar:

| Pozisyon  | Hisse portföyündeki payı | Nakit dahil USD varlıklardaki payı |
| --------- | ------------------------ | ---------------------------------- |
| GOOGL     | %29,9                    | %18,1                              |
| DDOG      | %27,4                    | %16,6                              |
| META      | %21,4                    | %13,0                              |
| SKHY      | %21,3                    | %12,9                              |
| USD nakit | —                        | %39,4                              |

**En önemli bulgu:** Dört pozisyonun her biri, bilinen USD varlık toplamı içinde %10 ağırlığın üzerinde. ARFEZ'deki standart %7 ve Core %10 pozisyon sınırları açısından bu tablo sorunlu.

Üstelik:

- GOOGL + META, bilinen USD portföyünün yaklaşık **%31,1'ini** oluşturuyor. İkisi de Communication Services sektöründe.
- DDOG + SKHY, yaklaşık **%29,5** oluşturuyor. İkisi de Information Technology sektöründe.

Her iki grup da %25 sektör sınırını aşıyor.

ASELSAN'ın güncel pozisyon değeri bu hesapta bulunmuyor. Bu nedenle hesap, yalnızca bilinen ABD varlıkları üzerinden yapılmıştır; tam portföy ağırlıkları ASELSAN'ın değeri eklendiğinde yeniden hesaplanmalıdır.

### **4.2. GOOGL — Alphabet**

TUT / AĞIRLIK NEDENİYLE AZALT

Güven: Orta

[Alphabet - GOOGL - Stock Price & News | The Motley Fool](https://images.openai.com/static-rsc-4/-RqSIf5KBp0CXsR66eDKyEmUwyz_mG2QddA_U3M_uAWSQ9uwS0WmyB2uyK8ZrhaChgO7kWuAiXanKDSmfz-n6T0Q_J9YSJ1dlsXqOOE2a8Az0PkX3xdT_OlS_iINCIMxabS9Mtn7pDmM5FtjmryoEk7T250TlZYuOyq-kW5gJt0?purpose=inline)

**Alphabet Inc. — GOOGL**

# **$285,18**

8 Aralık 2026, 15:44 ET — gecikmeli fiyat

**Günlük teknik görünüm**

- RSI(14): 47,06 — nötr.
- MACD histogramı: +2,87; MACD hâlâ sıfırın altında, ancak sinyal çizgisinin üzerinde.
- ADX: 15,89 — zayıf trend.
- Fiyat Ichimoku bulutunun altında.
- 50 günlük SMA: $310,23.
- 200 günlük SMA: $335,70.
- Teknik ortalama değerlendirmesi: 24 ortalamanın 19'u SAT tarafında.

Teknik göstergelerin genel sinyal özeti hafif AL tarafında olsa da uzun vadeli hareketli ortalama dizilimi belirgin biçimde zayıf. Bu iki veri aynı şeyi söylemiyor; genel AL özetini tek başına yeterli görmüyorum. 【turn576074view0】

**Destek ve direnç**

| Seviye            | Fiyat   |
| ----------------- | ------- |
| İlk destek        | $281,01 |
| İkinci destek     | $276,64 |
| Daha aşağı destek | $265,56 |
| İlk direnç        | $292,09 |
| İkinci direnç     | $298,80 |

**Temel analiz**

Alphabet'in 2026 üçüncü çeyrek sonuçları güçlü:

- Gelir yıllık %25 artarak $127,6 milyara ulaştı.
- Google Cloud geliri %103 büyüyerek $30,7 milyara çıktı.
- Faaliyet geliri %30 arttı.
- Faaliyet marjı %31,8 oldu.
- EPS $2,12 olarak açıklandı. 【turn147138search5】

**Kararım:** Şirketin temel görünümünü olumlu buluyorum; fakat teknik trend zayıf. Mevcut pozisyonu tamamen kapatmak için yeterli kanıt yok. Yeni alım da önermiyorum.

Portföy ağırlığı %18,1 olduğu için Core pozisyon sınırını bile aşıyor. Bilinen USD portföyünde %10 sınırına çekmek için yaklaşık **$128,60** pozisyon azaltımı gerekir.

**Stop:** Gerçek pozisyon stopunu hesaplamak için giriş tarihi, pozisyon HWM değeri, önceki stop ve yapısal higher-low verisi eksik. Yukarıdaki destek seviyelerini resmî stop olarak kullanmıyorum.

### **4.3. DDOG — Datadog**

TUT / AĞIRLIK NEDENİYLE AZALT

Güven: Orta

[Marvis Logo PNG,  Vector (AI, EPS, CDR, PDF, SVG) - iconLogoVector](https://images.openai.com/static-rsc-4/XjzSI5NXOJki5FMi3M1uptxuOthNQ5gAjHoHE732s_o-UTPhWbODRGpRMVYuz47L6i6rMTQncc3a6v6BQRevvABmO5RaRlsDTg8t-68D4V43DLy0DtDr3earvvxRbBDB8KuhYlkkBV6tBiNLqb6DSWQqgpvTh2HZioyUsWBTkiM?purpose=inline)

**Datadog Inc. — DDOG**

# **$191,51**

8 Aralık 2026, 11:20 ET — seans içi

**Günlük teknik görünüm**

- RSI(14): 50,40 — nötr.
- MACD histogramı: +5,30.
- ADX: 25,93 — belirgin trend gücü.
- +DI, -DI'nin hafif üzerinde.
- 12 barlık fiyat değişimi: +%15,05.
- Stochastic ve Stoch RSI aşırı alım bölgesinde.
- Fiyat Ichimoku bulutunun altında.

Teknik genel değerlendirme +0,22 ve hafif AL yönünde. Ancak bu güçlü bir trend dönüşü teyidi değil; aşırı alım ve bulut altı görünümü nedeniyle yeni alım için beklerim. 【turn616650view0】

**Temel analiz**

Datadog'un 2026 üçüncü çeyrek sonuçları:

- Gelir yıllık %35 büyüyerek $1,20 milyara ulaştı.
- Faaliyet nakit akışı $290 milyon.
- Serbest nakit akışı $251 milyon.
- GAAP faaliyet marjı %6; non-GAAP faaliyet marjı %28.
- Nakit ve menkul kıymetler $5,2 milyar. 【turn147138search1】

Büyüme güçlü; nakit üretimi de olumlu. Ancak yüksek büyüme hisselerinde değerleme ve beklenti riski önemini koruyor.

**Kararım:** TUT. Yeni alım yapma. Günlük sert yükselişi kovalamak doğru değil. Portföy ağırlığı %16,6 olduğu için %10 Core sınırına çekmek üzere yaklaşık **$104,86** azaltım gerekir.

**Stop:** Mevcut pozisyon için sayısal stop hesaplamak üzere gerekli 22 günlük tepe, ATR ve giriş sonrası HWM verileri eksik.

### **4.4. META — Meta Platforms**

TUT / AĞIRLIK NEDENİYLE AZALT

Güven: Orta

[Meta Platforms Logo PNG Vector, Icon Free Download](https://images.openai.com/static-rsc-4/JuoXIqviqV0CPR1Rz2k2Zt5MRGrxF3FAlEtHIR95GxaIQ7i21BpIe3fKOgIio3lsWKr3AnId7lNcMPia0IGFlREpNaoscm89JENsDqS9eCMVhGZ56Fvk-F38rUF1i4vwx5vNxj0xfQq5Z_wBjDW64Rne2AHSKCWKh7AvhhgwbbQ?purpose=inline)

**Meta Platforms Inc. — META**

# **$661,71**

8 Aralık 2026, 15:31 ET — seans içi

**Günlük teknik görünüm**

- RSI(14): 57,63.
- MACD histogramı: +7,26.
- ADX: 18,99 — trend gücü zayıf.
- Teknik genel sinyal: +0,33, hafif AL.
- Stochastic ve CCI aşırı alım bölgesinde.
- Fiyat Ichimoku bulutunun içinde.

Günlük görünüm mevcut dört pozisyon arasında en olumlu teknik tabloya sahip. Ancak bu, haftalık AL teyidi anlamına gelmiyor. 【turn616650view1】

**Temel analiz**

Meta'nın 2026 üçüncü çeyrek sonuçları:

- Gelir yıllık %26 arttı.
- Faaliyet geliri %37 düştü.
- Faaliyet marjı %40'tan %20'ye indi.
- Şirket, 9,89 milyar dolarlık hukuki uzlaşma gideri kaydetti.
- İşletme faaliyetlerinden nakit akışı $32,79 milyar.
- Serbest nakit akışı -$2,12 milyar.
- Sermaye harcamaları $34,91 milyar. 【turn147138search0】

Hukuki giderin etkisi çıkarıldığında faaliyet gelirinin $22,88 milyara yükseldiği belirtiliyor. Yani operasyonel performansın tamamı raporlanan düşüşten ibaret değil. Bununla birlikte yüksek yatırım harcaması ve negatif serbest nakit akışı önemli risk.

**Maliyet konusu**

Verdiğin $659,80 ortalama maliyetin hisse başına mı, toplam maliyet mi olduğunu hesap ekstresi olmadan doğrulayamıyorum. Eğer hisse başına maliyetse, $661,71 fiyat üzerinden yaklaşık %0,29 artıdasın.

**Kararım:** TUT. Tamamen çıkış için yeterli veri yok. Yeni alım yapma. Pozisyon ağırlığı %13 olduğu için %10 Core sınırına çekmek üzere yaklaşık **$46,97** azaltım gerekir.

### **4.5. SKHY — SK Hynix ADR**

TUT / YENİ ALIM YOK

Güven: Orta

[Free download SK Hynix logo | 로고, 사실](https://images.openai.com/static-rsc-4/oaWG1vKZaOBtsL4fNbp_WJ2ZQtGn6pq98FueSiMHglr9XFwA_aZFMGvanv0NAk1F63b4Qd_O7ItkzuhAacBGR8GVhCubtVJI_4EhnKXd--iXR5reflhVN3HCoTEv6cF87sWPkCB_zi6gXMuY2TOqAOZSShRumB9-NvMAYChnM0M?purpose=inline)

**SK hynix Inc. — SKHY**

# **$127,06**

8 Aralık 2026 tarihli bir piyasa kaynağı; kaynaklar arasında küçük fiyat farkı var

**Sembol doğrulaması**

SKHY gerçekten SK Hynix'in Nasdaq'ta işlem gören ADR'sidir. Bir ADR, 10 adet yerel adi hisseyi temsil eder. Bu nedenle sembol eşleşmesinde hata yok. 【turn803846search3】【turn803846search24】

**Fiyat ve teknik görünüm**

- 7 Aralık kapanışı: $124,67.
- 8 Aralık kaynaklarında fiyat: yaklaşık $126,65–$127,06.
- 14 günlük RSI: yaklaşık 49,91.
- 20 günlük ortalama: $126,28.
- 50 günlük ortalama: $146,55.
- Bir haftalık değişim: -%2,19.

Günlük teknik değerlendirme nötr. Haftalık görünüm zayıf; fiyat 50 günlük ortalamanın altında. 【turn803846search2】【turn803846search6】

Verdiğin $127,52 maliyet hisse başına ise 8 Aralık fiyatına göre pozisyon yaklaşık yatay, hafif zararda.

**Temel analiz**

SK Hynix'in 2026 üçüncü çeyrek sonuçları çok güçlü:

- Gelir: 104,6 trilyon KRW.
- Yıllık gelir artışı: %328.
- Faaliyet kârı: 83,3 trilyon KRW.
- Yıllık faaliyet kârı artışı: %632.
- Faaliyet marjı: %80.
- Nakit: 114,5 trilyon KRW.
- Borçlanma: 15,8 trilyon KRW. 【turn147138search2】【turn147138search3】

Temel görünüm güçlü; fakat bellek yarı iletkenleri döngüsel bir sektör. Ayrıca portföyünde zaten AI ve yarı iletken teması ağır basıyor.

**Kararım:** TUT, yeni alım yapma. Portföy ağırlığı %12,9 olduğu için %10 Core sınırına çekmek üzere yaklaşık **$45,79** azaltım gerekir.

### **4.6. ASELSAN**

VERİ YETERSİZ / FAZ-1 DIŞI

Verdiğin tek pozisyon bilgisi:

- Toplam zarar: -₺1.716,23
- Zarar oranı: -%11,71

ARFEZ v7.0 Faz-1 ABD hisse evreniyle sınırlı. BIST Faz-2'de pasif. Bu nedenle ASELS için ARFEZ'in resmî AL/SAT motoru üzerinden karar üretmek doğru olmaz.

**Kararım:** Sırf zarar %11,71 oldu diye SAT demiyorum. Ancak pozisyon miktarı, ortalama maliyet, güncel fiyat ve günlük/haftalık grafik olmadan TUT/SAT kararını kesinleştirmek de mümkün değil.

## **5. Yeni alım adayları**

### **5.1. En dikkat çekici adaylar**

Bu beş hisseyi yeni alım için öncelikli araştırma listesine alırdım. Bunun nedeni mevcut portföyündeki AI/yarı iletken yoğunlaşmasını azaltabilecek sektörlerde bulunmaları.

[Making Your Data AI-Ready](https://images.openai.com/static-rsc-4/2gwXjH3DzOgbUM3qRPqmcdBrBQCqvd-ffkWa0Zwg2hDltErh0lE4fAezC7xfGSGXeFYSCEYAe2XNmSV88NZuINdyBgXztpm9mRsG_pRz925nott9-0mvONBtRBvaRMzaXP59JQQTP4NHM15gq6fkYEewUTaNEZ5UvSO_3m7LTWQ?purpose=inline)

**Capital One Financial — COF**

Öncelikli araştırma

Finansal sektör; mevcut teknoloji ağırlığını dengeleyebilir. Ancak güncel teknik göstergeler, 20D ADV ve tam finansal skor doğrulanmadan AL yok.

[The importance of strengthening the Gulf Coast’s power grid](https://images.openai.com/static-rsc-4/dYgVTYVQ-W2gImvEnMFkAw54a9_vPcUv3EdwNDOtczBkrDxTE-rAeGA4kMDjJwMDwEMw-s8MNuQXP_Rdll1mbFc3hSQMgUrVphHpmVRUPyuBhMMBHBnShjYbv-fVvn-rIbaoAY4sNEySev8xt6xH5KxytYzGoDqm4Hyt_6YZYWs?purpose=inline)

**Entergy — ETR**

Öncelikli araştırma

Elektrik ve altyapı teması. Teknoloji ağırlıklı portföye karşı daha farklı bir sektör riski sunabilir. Teknik teyit yok.

[Alliant Energy Lineman Jobs](https://images.openai.com/static-rsc-4/AOl0RyUncWY2fL2YF-koCWtD6U4YSoQvpnWuqs1Edz11M1jmnKUDIiSH823WVA48ctb3v5i6NrHlaMVwez9EGSdFWVf28MCjm1Ajg1ExyhMv8wwt7_7fWKdnJX9UomarWhZI6x5j6MA453fmIQxfKE8XQUyMO0GMQmh88iajCzc?purpose=inline)

**Alliant Energy — LNT**

Öncelikli araştırma

Elektrik hizmetleri. Portföy çeşitlendirmesi açısından incelenmeye değer; henüz AL sinyali yok.

[Free High-Quality Xcel Energy Logo Png for Creative Design](https://images.openai.com/static-rsc-4/gaB94UTfD9CvV3EP9Rxlkx0sLCT7hZYKtN_pp6k0cTFh0L0-8Em-tY6PGeaxQO0-0j1YP34MNruxS4JjzyrTztjgSDmw-rIM7BCoJYRocaA-vGzEgDFqEn5lKmhY80RSMzmZ5PVrDJW_bNhmIoQaisBluF4Oxaquz_ZT-Xv2arw?purpose=inline)

**Xcel Energy — XEL**

Öncelikli araştırma

Elektrik ve kamu hizmetleri. Teknoloji ve yarı iletken pozisyonlarına göre daha farklı risk profili sağlayabilir.

[Ameren Lineman Jobs](https://images.openai.com/static-rsc-4/O7cdBPPz6safz-vXItKLAjwrs1rVWmmjVJoPG9JG1DoOp0jnq_kRY3ALtqdoWyksMUP1VvIvl7iwtCNbNHjyEol3HHaz7HtOtdcVNVwp3oraO7pAXloV9D8_U02ILSY80WNb3e--dwUHKINu4HfWVDDo25ggMjRJ1V-8BTvCSr0?purpose=inline)

**Ameren — AEE**

Öncelikli araştırma

Elektrik ve doğal gaz altyapısı. Sektör çeşitlendirmesi için takip edilmeli.

Bunlar **AL önerisi değil**, önce tam veriyle doğrulanması gereken araştırma öncelikleridir.

### **5.2. MU — Micron**

[File:Micron Logo.png - Wikimedia Commons](https://images.openai.com/static-rsc-4/3Z6iFOK2aMPQkXIDL4Q-P49dGNb3dRyXGI_MpeIwOuSdEeQhWmrm2dwhKA3JUSdee0oX-nk7xDxXYl8dubVUm4nd2HpwVJbeOKX0oMt4MqdHRDJ98tC87cPBsUV6z1dfSySYxP-qz1H668Xf8pD1zRl0vvIjd3I99UsY-ZVCmxo?purpose=inline)

**Micron Technology — MU**

# **$660,68**

8 Aralık 2026, 11:47 ET — seans içi

**Temel görünüm çok güçlü:**

- 2026 mali yıl 4. çeyrek geliri $54,23 milyar.
- Net kâr $37,70 milyar.
- Seyreltilmiş EPS $32,87.
- İşletme nakit akışı $43,97 milyar. 【turn147138search8】

Ancak teknik görünüm aynı derecede olumlu değil:

- Günlük teknik genel sinyal: SAT.
- RSI: 43,90.
- ADX: 27,45.
- -DI, +DI'nin üzerinde.
- MACD histogramı pozitif olsa da MACD sıfırın altında.
- 12 barlık fiyat değişimi: -%3,85. 【turn616650view3】

**Kararım: BEKLE.** Temel büyüme çok güçlü olsa da teknik satış baskısı ve mevcut SKHY pozisyonun nedeniyle yeni bir yarı iletken pozisyonu açmayı doğru bulmuyorum.

### **5.3. Diğer önemli adaylar**

| Hisse | Karar          | Neden                                                                |
| ----- | -------------- | -------------------------------------------------------------------- |
| CRWV  | BEKLE          | AI altyapısı, mevcut tematik yoğunlaşmayı artırır                    |
| INTC  | BEKLE          | Yarı iletken yoğunlaşması; teknik teyit eksik                        |
| MCHP  | BEKLE          | Yarı iletken yoğunlaşması                                            |
| CCJ   | Evren kontrolü | NYSE işlem görüyor; Nasdaq/S&P 500 uygunluğu doğrulanmadan AL olamaz |
| CRM   | BEKLE          | Güncel teknik ve tam ARFEZ faktörleri eksik                          |
| TTMI  | BEKLE          | Elektronik üretim, güncel veri ve likidite kapısı eksik              |
| VRNS  | BEKLE          | Yazılım/güvenlik; teknik ve temel puan eksik                         |
| SYNA  | BEKLE          | Yarı iletken/teknoloji teması                                        |
| GLXY  | BEKLE          | Kripto bağlantılı yüksek volatilite riski                            |

## **6. Takip listesindeki 42 hissenin tamamı**

Aşağıdaki tabloda verdiğin referans fiyatları korudum. Bunlar güncel fiyat olarak kabul edilmemiştir. Her hisse için günlük/haftalık teknik seri, finansal veri, haber ve 20 günlük ortalama hacim doğrulanmadan AL kararı üretmiyorum.

**Karar açıklamaları:**

- **BEKLE:** Aday araştırmada kalabilir, fakat AL kapıları tamamlanmadı.
- **EVREN KONTROLÜ:** Nasdaq veya S&P 500 evrenine uygunluk doğrulanmadan işlem adayı olamaz.
- **DIŞLA:** v7.0'ın açık evren şartlarından birini karşılamıyor.
- **VERİ YETERSİZ:** Özellikle fiyat geçmişi veya sembol kimliği eksik.

| Sembol | Verdiğin fiyat | v7.0 ön değerlendirmesi                                                |
| ------ | -------------- | ---------------------------------------------------------------------- |
| MU     | $671,44        | BEKLE — günlük teknik SAT, sektör yoğunlaşması                         |
| CRM    | $182,29        | BEKLE — tam teknik/fundamental skor eksik                              |
| COF    | $174,24        | BEKLE — öncelikli çeşitlendirme adayı                                  |
| ETR    | $107,33        | BEKLE — öncelikli çeşitlendirme adayı                                  |
| SUNB   | $84,67         | EVREN KONTROLÜ — NYSE, S&P 500 uygunluğu teyit edilmeli                |
| CCJ    | $65,32         | EVREN KONTROLÜ — NYSE, Nasdaq/S&P 500 uygunluğu teyit edilmeli         |
| CRWV   | $45,72         | BEKLE — AI tematik yoğunlaşması                                        |
| ITT    | $229,68        | EVREN KONTROLÜ — NYSE uygunluğu teyit edilmeli                         |
| LNT    | $73,27         | BEKLE — öncelikli çeşitlendirme adayı                                  |
| CG     | $39,24         | BEKLE — finansal veriler ve teknik teyit eksik                         |
| BWA    | $50,15         | EVREN KONTROLÜ — NYSE uygunluğu teyit edilmeli                         |
| TTMI   | $60,24         | BEKLE — teknik ve likidite verisi eksik                                |
| BGC    | $11,54         | BEKLE — finansal ve teknik veri eksik                                  |
| ALH    | $25,30         | EVREN KONTROLÜ — NYSE; S&P 500 üyeliği doğrulanmadı                    |
| GLXY   | $10,16         | BEKLE — yüksek volatilite ve finansal risk                             |
| NATL   | $50,02         | EVREN KONTROLÜ — NYSE; S&P 500 üyeliği doğrulanmadı                    |
| CENX   | $29,79         | BEKLE — emtia döngüsü ve likidite kontrolü                             |
| ACCV   | $10,14         | **DIŞLA** — 30 Eylül 2026 IPO, 252 işlem günü şartı sağlanmıyor        |
| SONO   | $19,02         | BEKLE — tam teknik/fundamental veri eksik                              |
| RUN    | $7,08          | BEKLE — yüksek riskli güneş enerjisi teması                            |
| YARW   | $16,80         | **DIŞLA** — 2026'da Nasdaq'ta işlem görmeye başladı; 252 gün şartı yok |
| INTC   | $57,05         | BEKLE — yarı iletken yoğunlaşması                                      |
| GLD    | $346,07        | **DIŞLA** — ETF; ana hisse evreni değil                                |
| XEL    | $80,20         | BEKLE — öncelikli çeşitlendirme adayı                                  |
| MCHP   | $59,46         | BEKLE — yarı iletken yoğunlaşması                                      |
| AEE    | $113,31        | BEKLE — öncelikli çeşitlendirme adayı                                  |
| CLS    | $182,34        | EVREN KONTROLÜ — NYSE uygunluğu teyit edilmeli                         |
| EMXC   | $85,19         | **DIŞLA** — ETF; ana hisse evreni değil                                |
| TPG    | $46,79         | BEKLE — finansal/alternatif varlık yönü                                |
| CRBG   | $33,96         | EVREN KONTROLÜ — NYSE uygunluğu teyit edilmeli                         |
| OGE    | $52,08         | EVREN KONTROLÜ — NYSE uygunluğu teyit edilmeli                         |
| AA     | $36,15         | EVREN KONTROLÜ — NYSE uygunluğu teyit edilmeli                         |
| VRNS   | $49,78         | BEKLE — teknik/fundamental veri eksik                                  |
| DPC    | $33,02         | **DIŞLA** — DPC Holdings PLC, NYSE; ana evren şartı karşılanmıyor      |
| SYNA   | \~$115,65      | BEKLE — teknoloji/yarı iletken yoğunlaşması                            |
| ABCL   | $11,41         | BEKLE — biyoteknoloji; finansal ve klinik risk                         |
| OGN    | $13,94         | EVREN KONTROLÜ — NYSE uygunluğu teyit edilmeli                         |
| ACHR   | $3,18          | **DIŞLA** — minimum fiyat $5 şartının altında                          |
| PAYO   | $7,20          | BEKLE — finansal teknoloji, tam veri eksik                             |
| BXMT   | $10,53         | EVREN KONTROLÜ — NYSE uygunluğu teyit edilmeli                         |
| TE     | $1,30          | **DIŞLA** — sembol eşleşmesi belirsiz; ayrıca $5 altında               |
| BCBP   | $8,87          | BEKLE — banka, temel ve teknik veriler eksik                           |

**Önemli sembol doğrulamaları:**

- `SUNB`, Sunbelt Rentals Holdings'in NYSE sembolüdür. 8 Aralık bilanço tarihi olduğundan verdiğin fiyatı bilanço sonrası güncel fiyat olarak kabul etmiyorum. 【turn777897search4】【turn777897search9】
- `ALH`, Alliance Laundry Holdings'in NYSE sembolüdür. 【turn777897search0】
- `NATL`, NCR Atleos'un NYSE sembolüdür. 【turn710935search3】
- `DPC`, DPC Holdings PLC'nin NYSE sembolüdür. 【turn710935search1】
- `ACCV`, Accelevation Holdings'in Nasdaq sembolüdür; şirketin 30 Eylül 2026 tarihli IPO'su nedeniyle 252 işlem günü koşulunu karşılamıyor. 【turn777897search1】【turn777897search15】
- `YARW`, Yarrow Bioscience'in Nasdaq sembolüdür; 2026'da başlayan işlem geçmişi 252 gün şartı için yetersiz. 【turn452295search7】【turn710935search13】
- `TE` için dikkat: TE Connectivity'nin borsa sembolü **TEL**. Bu nedenle TE'yi TE Connectivity olarak analiz etmek yanlış olur. 【turn710935search2】

NYSE'de işlem gören her şirket otomatik olarak ARFEZ evrenine girmiyor. v7.0, Nasdaq veya S&P 500 evrenini esas alıyor. Tablodaki EVREN KONTROLÜ işaretli şirketler için S&P 500 üyeliği kesinleşmeden AL adayı oluşturulmamalı.

## **7. Günlük ve haftalık sinyallerin özeti**

Bu bölümde bağımsız teknik değerlendirmeyi ARFEZ'in resmî sinyalinden ayırıyorum.

| Sembol        | Günlük teknik görünüm                                           | Haftalık görünüm                              | Mevcut pozisyon kararı |
| ------------- | --------------------------------------------------------------- | --------------------------------------------- | ---------------------- |
| GOOGL         | Karışık; hareketli ortalamalar güçlü SAT, momentum toparlanıyor | 5D tahmini eksik; 3 aylık getiri -%14,96      | TUT / AZALT            |
| DDOG          | Hafif AL; güçlü günlük toparlanma, aşırı alım riski             | 5D tahmini eksik                              | TUT / AZALT            |
| META          | Hafif AL; momentum pozitif, aşırı alım riski                    | 5D tahmini eksik                              | TUT / AZALT            |
| SKHY          | Nötr                                                            | 1 haftalık performans -%2,19                  | TUT / AZALT            |
| MU            | SAT                                                             | 5D tahmini eksik                              | BEKLE                  |
| Diğer 41 aday | Gerekli OHLCV ve göstergeler tamamlanmadı                       | Gerekli 5D OHLCV/olasılık verisi tamamlanmadı | BEKLE veya EVREN DIŞI  |

**Haftalık sinyal neden eksik?** ARFEZ'in haftalık karar mekanizması yalnızca son haftanın fiyat değişimine bakmıyor; 5D tahmini, olasılıklar, kalibrasyon ve veri kalitesi kapılarını da gerektiriyor. Bunlar olmadan haftalık AL/SAT üretmek doğru değil.

## **8. Stop-loss ve kâr koruma**

Mevcut pozisyonlarda gerçek stop seviyesini sayısal olarak vermek için aşağıdaki veriler gerekiyor:

- Pozisyonun açılış tarihi ve miktarı.
- Giriş fiyatı ve girişteki ilk stop.
- Pozisyon açıldıktan sonraki en yüksek fiyat (HWM).
- Son 22 işlem gününün yüksek/düşük değerleri.
- ATR(14), son onaylı higher-low ve önceki aktif stop.

Bu veriler olmadan Chandelier Exit ve Profit Floor hesapları yapılamaz. Özellikle stopun monotonluk kuralını ihlal ederek aşağı çekilmesi yasak.

Yeni alım adaylarında da giriş, ATR, yapısal destek, round-trip maliyet ve risk/getiri oranı olmadan sayısal stop/hedef vermek sahte kesinlik olur.

**Bu nedenle bu raporda hiçbir hisse için uydurma stop veya hedef fiyat üretmedim.**

## **9. Portföyden çıkarma ve yeni alım karşılaştırması**

Mevcut dört pozisyonun tamamı yüksek ağırlıkta. Bu nedenle yeni bir AI/yarı iletken hissesi almak yerine mevcut portföyün yoğunlaşmasını azaltmak öncelikli.

### **Pozisyon azaltım hesabı**

Bilinen USD varlık toplamı $1.583,26 üzerinden:

| Sembol     | Mevcut değer | %10 Core sınırı | Sınırı aşan değer |
| ---------- | ------------ | --------------- | ----------------- |
| GOOGL      | $286,93      | $158,33         | $128,60           |
| DDOG       | $263,19      | $158,33         | $104,86           |
| META       | $205,30      | $158,33         | $46,97            |
| SKHY       | $204,12      | $158,33         | $45,79            |
| **Toplam** |              |                 | **$326,22**       |

Bu hesap, ASELSAN hariç bilinen USD alt portföyü için yapılmıştır. Her pozisyonun %10 Core sınırına indirilmesi halinde toplam yaklaşık $326,22 azaltım gerekir. Standart %7 sınırı uygulanırsa azaltım ihtiyacı daha da büyür.

Bu, zorunlu tek seferlik satış emri değil; portföy risk sınırına göre hesaplanan azaltım miktarıdır.

### **Yeni alım için neden bekliyorum?**

1. Mevcut pozisyonlar zaten yüksek ağırlıkta.
2. Yarı iletken ve AI teması portföyün ana risk kaynağı.
3. Fed ve enflasyon verisi öncesinde piyasa oynaklığı artabilir.
4. Takip listesindeki hisselerin çoğunda tam 20D ADV, günlük/haftalık teknik seri ve temel veriler doğrulanmadı.
5. Kalibre edilmiş ARFEZ tahminleri ve çalışan motor kanıtı yok.

## **10. Nihai karar listesi**

### **A. Tutulacaklar**

- **GOOGL:** Temel görünüm güçlü; teknik zayıf. Tam çıkış değil, ağırlık azaltımı.
- **DDOG:** Büyüme ve nakit üretimi güçlü; günlük toparlanma var. Yeni alım yok, ağırlık azaltımı.
- **META:** Günlük teknik görünüm olumlu; hukuki gider ve sermaye harcaması riski var. Tut, ağırlığı azalt.
- **SKHY:** Temel görünüm güçlü; haftalık fiyat performansı zayıf. Tut, yeni alım yok.

### **B. Azaltılacaklar**

- GOOGL — öncelikli ağırlık azaltımı.
- DDOG — öncelikli ağırlık azaltımı.
- META — Core pozisyon sınırına çek.
- SKHY — yarı iletken yoğunlaşmasını düşür.

### **C. Tamamen satılacaklar**

**Mevcut dört ABD pozisyonundan hiçbirinde, elimdeki verilerle kesin tam çıkış sinyali doğrulayamadım.**

ASELSAN için de yalnızca zarar oranına bakarak SAT kararı vermiyorum.

### **D. Yeni alımda öncelikliler**

1. COF
2. ETR
3. XEL
4. LNT
5. AEE

Bunlar henüz AL değil; tam ARFEZ veri ve teknik kapılarından geçirilecek araştırma adayları.

### **E. Şimdilik bekletilecekler**

MU, CRWV, INTC, MCHP, CCJ, CRM, TTMI, BGC, CG, GLXY, CENX, SONO, RUN, TPG, VRNS, SYNA, ABCL, PAYO ve BCBP.

### **F. Takip listesinden çıkarılacaklar**

- GLD ve EMXC: ETF oldukları için ana hisse evreni dışında.
- ACHR: $5 minimum fiyat koşulunu karşılamıyor.
- TE: sembol doğrulaması yok ve verilen fiyat $5 altında.
- ACCV ve YARW: 252 işlem günü geçmişi koşulunu karşılamıyor.
- DPC: NYSE ve ana evren koşulu dışında.

Diğer NYSE sembollerini de S&P 500 üyeliği teyit edilmeden ana evrene almam.

## **11. Son kararım**

**Bugünkü veriler ve ARFEZ AI v7.0 kurallarıyla portföyde yeni alımdan önce risk azaltımı yapmanı öneriyorum.**

Öncelik sıram:

1. GOOGL ve DDOG pozisyonlarını ağırlık sınırına doğru küçült.
2. META ve SKHY pozisyonlarını da Core %10 sınırına çek.
3. Yeni AI/yarı iletken alımı yapma.
4. USD nakdi koru.
5. COF, ETR, XEL, LNT ve AEE'yi tam günlük/haftalık veri ve finansal analizle yeniden değerlendir.
6. ASELSAN'ı ABD evreninden bağımsız, manuel risk değerlendirmesinde tut.

I'm not a financial advisor. Bu kararlar, mevcut verilerle yapılmış bağımsız analiz ve ARFEZ şartname kurallarının uygulanmasına dayalıdır; kişisel finansal durumunun tamamını veya broker kayıtlarını doğrulamaz.

**Sonuç:** Şu an en güçlü fırsat yeni bir hisse almak değil, mevcut portföydeki aşırı pozisyon ve sektör yoğunlaşmasını azaltmak. Yeni AL için henüz yeterli teyit yok.
