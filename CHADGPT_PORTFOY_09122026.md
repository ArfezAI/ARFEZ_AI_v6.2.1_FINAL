Haklısın. Önceki rapor promptuna tam uymadı: **9 Aralık 18:05 verilerini esas almak yerine eski fiyatları kullandım; 42 takip adayının tamamını istenen derinlikte incelemedim; günlük ve haftalık sinyalleri de kanıtlarıyla ayrı ayrı tamamlamadım.** Bu nedenle önceki rapordaki AL/AZALT kararlarını nihai karar olarak kabul etme.

Şimdi yüklediğin asıl görev metnini ve sonundaki güncellenmiş portföy/takip listesini esas alıyorum. Çalışmayı proje geliştirmeden uzak tutacağım; ARFEZ kanonik sinyaliyle bağımsız analist kararını ayrı göstereceğim. Her adayı atlamadan ele alacak, verisi olmayan yerde sinyal uydurmayacağım.

# **ARFEZ AI v7.0 — Portföy ve 42 Hisselik Takip Listesi Nihai Analizi**

Portföy risk limitleri aşılıyor

Yeni AL: Şimdilik yok

Koşullu AL adayı: AEE

**Analiz referansı:** 9 Aralık 2026, 18:05 Türkiye saati\
**İncelenenler:** 5 mevcut pozisyon (4 ABD hissesi + ASELSAN) ve 42 takip adayı.

Önemli zaman ayrımı: 18:05 Türkiye saati, ABD'de 10:05 ET'ye karşılık geliyor. Bu nedenle senin verdiğin fiyatlar seans içi referanslar; günlük teknik göstergeler için son tamamlanmış 8 Aralık mumu, haftalık göstergeler için de mevcut en son tamamlanmış haftalık veri esas alındı. Henüz tamamlanmamış günlük mumu kapanmış gibi değerlendirmedim.

## **1. Nihai karar özeti**

| Hisse | Günlük               | Haftalık  | Benim kararım            |
| ----- | -------------------- | --------- | ------------------------ |
| GOOGL | Güçlü SAT            | Güçlü SAT | **AZALT**                |
| DDOG  | Güçlü AL             | SAT       | **TUT / AZALT**          |
| META  | Güçlü AL             | NÖTR      | **TUT / AZALT**          |
| SKHY  | NÖTR                 | Güçlü SAT | **AZALT / manuel takip** |
| ASELS | AL yönlü, aşırı alım | NÖTR      | **TUT / manuel takip**   |

**Yeni alım tarafında:** 42 aday arasında bugün tüm ARFEZ AL kapılarını geçtiğini doğrulayabildiğim bir hisse yok. AEE, diğer adaylardan daha iyi bir koşullu fırsat; ancak mevcut fiyatında henüz alım tetiklenmiş değil.

**Önemli:** Bu kararlar gerçek ARFEZ motorunun çalıştırdığı sinyaller değil; şartname kuralları ve bağımsız piyasa verileri üzerinden yapılan değerlendirmedir. Teknik kapatma raporunda gerçek `arfez/` Python modüllerinin bulunmadığı ve 40 testin çalıştırılmadığı belirtiliyor. Dolayısıyla motorun üretmediği `DIR`, `RET`, `CLS`, `Q_final` veya kalibre edilmiş olasılıkları üretmiş gibi göstermiyorum.

İncelediğim dosyalar:

- [ARFEZ AI v7.0 ana şartname](https://github.com/arfezai57-design/ARFEZ_AI_v6.2.1_FINAL/blob/main/ARFEZ_AI_v7.0.md?utm_source=chatgpt.com)
- [Son teknik eksikler kapatma raporu](https://github.com/arfezai57-design/ARFEZ_AI_v6.2.1_FINAL/blob/main/ARFEZ_AI_v7.0_SON_TEKNIK_EKSIKLER_KAPATMA_RAPORU.md?utm_source=chatgpt.com)

## **2. Portföyün gerçek dağılımı**

Toplam bakiye: **₺93.768,80**

9 Aralık için yayımlanan TCMB gösterge niteliğindeki 8 Aralık USD satış kuru olan 51,0468 TL üzerinden hesaplandığında toplam portföy yaklaşık **$1.836,92** ediyor.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.resmigazete.gov.tr\&sz=32)

resmigazete.gov.tr



| Varlık                          | Güncel değer | Toplam portföy ağırlığı |
| ------------------------------- | ------------ | ----------------------- |
| GOOGL                           | $286,93      | %15,62                  |
| DDOG                            | $263,19      | %14,33                  |
| META                            | $205,30      | %11,18                  |
| SKHY                            | $204,12      | %11,11                  |
| USD nakit                       | $623,72      | %33,95                  |
| Uzlaştırılmamış diğer varlıklar | \~$253,66    | %13,81                  |

DDOG

Diğer / uzlaştırılmamış

GOOGL

META

SKHY

USD nakit

Son satırın tamamının ASELSAN olduğunu varsaymıyorum. ASELSAN'ın lot miktarı ve güncel pozisyon değeri verilmediği için bu kısım manuel uzlaştırma gerektiriyor.

### **Sektör yoğunlaşması**

| Sektör                 | Pozisyonlar  | Toplam portföy ağırlığı | ARFEZ sınırı |
| ---------------------- | ------------ | ----------------------- | ------------ |
| Communication Services | GOOGL + META | %26,80                  | %25          |
| Information Technology | DDOG + SKHY  | %25,44                  | %25          |

İki sektör de %25 sınırını aşıyor.

Buradaki kritik nokta şu: Portföyde dört ayrı şirket olması gerçek çeşitlendirme anlamına gelmiyor. Şirketlerin gelir kaynakları farklı olsa bile piyasa stresinde aynı teknoloji ve AI risk faktörlerinden etkilenebiliyorlar.

### **Pozisyon sınırları**

ARFEZ şartnamesindeki standart pozisyon sınırı %7, Core pozisyon sınırı %10. Portföyde hangi pozisyonun resmen Core olarak sınıflandırıldığı verilmediği için varsayılan %7 sınırını ayrıca hesapladım.

Hesaplama toplam $1.836,92 portföy değerine göre yapılmıştır.

| Pozisyon   | Mevcut değer | %7 sınırına indirmek için azaltım | %10 Core sınırına indirmek için azaltım |
| ---------- | ------------ | --------------------------------- | --------------------------------------- |
| GOOGL      | $286,93      | $158,35                           | $103,24                                 |
| DDOG       | $263,19      | $134,61                           | $79,50                                  |
| META       | $205,30      | $76,72                            | $21,61                                  |
| SKHY       | $204,12      | $75,54                            | $20,43                                  |
| **Toplam** |              | **$445,22**                       | **$224,78**                             |

Bu tablo doğrudan piyasa emri anlamına gelmiyor. Risk limitine göre hedeflenen azaltım miktarını gösteriyor. Pozisyonların Core statüsü kesinleştirilmeden %10 sınırını otomatik olarak uygulamak doğru olmaz.

## **3. Mevcut pozisyonların ayrıntılı analizi**

### **3.1. GOOGL — Alphabet**

AZALT

[Alphabet - GOOGL - Stock Price & News | The Motley Fool](https://images.openai.com/static-rsc-4/-RqSIf5KBp0CXsR66eDKyEmUwyz_mG2QddA_U3M_uAWSQ9uwS0WmyB2uyK8ZrhaChgO7kWuAiXanKDSmfz-n6T0Q_J9YSJ1dlsXqOOE2a8Az0PkX3xdT_OlS_iINCIMxabS9Mtn7pDmM5FtjmryoEk7T250TlZYuOyq-kW5gJt0?purpose=inline)

**GOOGL**

# **$284,55**

8 Aralık son kapanış

**Teknik görünüm**

- Günlük sinyal: Güçlü SAT.
- Haftalık sinyal: Güçlü SAT.
- RSI(14): 39,45.
- MACD: -0,999.
- ADX: 14,38; trend gücü zayıf.
- 5, 10, 20, 50 ve 200 günlük ortalamaların çoğu fiyatın üzerinde.
- 8 Aralık kapanışı $284,55.&#x20;

  [image](https://www.google.com/s2/favicons?domain=https://www.investing.com\&sz=32)

  Investing.com



**Temel görünüm**

Alphabet'in 2026 üçüncü çeyrek sonuçları güçlü:

- Gelir %25 artarak $127,6 milyara çıktı.
- Google Cloud geliri %103 artarak $30,7 milyar oldu.
- Faaliyet geliri %30 arttı.
- Faaliyet marjı %31,8 oldu.
- EPS $2,12 olarak açıklandı.&#x20;

  [image](https://www.google.com/s2/favicons?domain=https://www.sec.gov\&sz=32)

  sec.gov



**Kararım: AZALT, tamamen SAT değil.**

Şirketin temel görünümü kuvvetli fakat günlük ve haftalık teknik görünüm aynı anda zayıf. Ayrıca portföydeki ağırlığı %15,62. Bu ağırlık, şirketin kalitesinden bağımsız olarak risk limitini aşıyor.

İzlenecek seviyeler:

- Günlük düşük: $283,87
- Günlük yüksek: $290,39
- 52 haftalık düşük: $262,73

Bunlar takip seviyeleridir; ARFEZ'in resmî stop seviyesi değildir. Pozisyonun HWM, 22 günlük yüksek/düşük ve önceki stop bilgisi olmadan Chandelier Exit veya Profit Floor hesaplaması yapmıyorum.

### **3.2. DDOG — Datadog**

TUT / AZALT

[Marvis Logo PNG,  Vector (AI, EPS, CDR, PDF, SVG) - iconLogoVector](https://images.openai.com/static-rsc-4/XjzSI5NXOJki5FMi3M1uptxuOthNQ5gAjHoHE732s_o-UTPhWbODRGpRMVYuz47L6i6rMTQncc3a6v6BQRevvABmO5RaRlsDTg8t-68D4V43DLy0DtDr3earvvxRbBDB8KuhYlkkBV6tBiNLqb6DSWQqgpvTh2HZioyUsWBTkiM?purpose=inline)

**DDOG**

# **$188,88**

8 Aralık son kapanış

**Teknik görünüm**

- Günlük sinyal: Güçlü AL.
- Haftalık sinyal: SAT.
- RSI: 55,39.
- MACD: +1,876.
- ADX: 24,19.
- Günlük ortalamalar: MA20 $184,47; MA50 $182,71; MA200 $187,67.
- 8 Aralık günlük yükselişi: %8,15.&#x20;

  [image](https://www.google.com/s2/favicons?domain=https://www.investing.com\&sz=32)

  Investing.com



**Temel görünüm**

- Q3 geliri yıllık %35 büyüyerek $1,20 milyara ulaştı.
- Faaliyet nakit akışı $290 milyon.
- Serbest nakit akışı $251 milyon.
- Nakit ve menkul kıymetler $5,2 milyar.
- $100 bin üzeri ARR üreten müşteri sayısı yaklaşık 4.860'a çıktı.&#x20;

  [image](https://www.google.com/s2/favicons?domain=https://investors.datadoghq.com\&sz=32)

  Datadog



**Kararım: TUT, fakat ağırlığı azalt.**

DDOG'un günlük teknik görünümü olumlu; ancak haftalık SAT sinyali bu yükselişin henüz orta vadeli trend dönüşümü olmadığını gösteriyor. %8,15'lik günlük hareketten sonra yeni alım kovalamak doğru değil.

$184,47 ve $182,71 seviyelerinin altına günlük kapanışlar momentumun zayıfladığını gösterebilir. $175 günlük düşük seviyesi de son yükselişin daha önemli teknik sınırıdır. Bunlar uyarı seviyeleridir, otomatik stop değildir.

DDOG'u tamamen satıp başka hisseye geçmek yerine önce pozisyon ağırlığını düşürmek daha tutarlı.

### **3.3. META — Meta Platforms**

TUT / AZALT

[Meta Platforms Logo PNG Vector, Icon Free Download](https://images.openai.com/static-rsc-4/JuoXIqviqV0CPR1Rz2k2Zt5MRGrxF3FAlEtHIR95GxaIQ7i21BpIe3fKOgIio3lsWKr3AnId7lNcMPia0IGFlREpNaoscm89JENsDqS9eCMVhGZ56Fvk-F38rUF1i4vwx5vNxj0xfQq5Z_wBjDW64Rne2AHSKCWKh7AvhhgwbbQ?purpose=inline)

**META**

# **$660,62**

8 Aralık son kapanış

**Teknik görünüm**

- Günlük: Güçlü AL.
- Haftalık: NÖTR.
- RSI: 63,08.
- MACD: +7,656.
- ADX: 36,49.
- MA50: $642,33.
- MA200: $623,67.&#x20;

  [image](https://www.google.com/s2/favicons?domain=https://www.investing.com\&sz=32)

  Investing.com



**Temel görünüm**

Meta'nın geliri %26 artarak $64,60 milyara ulaştı. Ancak faaliyet geliri %37 düştü. Bunun önemli nedeni, üçüncü çeyreğe yansıtılan $9,89 milyarlık hukuki uzlaşma gideri.

Bu gider hariç tutulduğunda faaliyet gelirinin $22,88 milyar olacağı hesaplanıyor. Buna karşılık şirketin 2026 sermaye harcaması beklentisi $135–145 milyar aralığında. Serbest nakit akışı üçüncü çeyrekte -$2,12 milyar.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://investor.atmeta.com\&sz=32)

Meta Reports Third Quarter 2026 Results+2



**Kararım: TUT.**

META, mevcut dört ABD pozisyonu arasında günlük teknik görünümü en olumlu olanlardan. Fakat haftalık NÖTR sinyali nedeniyle tam bir AL teyidi yok.

- Pivot destek bölgesi: $653,49–$659,97
- İlk direnç: $666,45
- İkinci direnç: $669,29
- Üçüncü direnç: $672,93.&#x20;

  [image](https://www.google.com/s2/favicons?domain=https://in.investing.com\&sz=32)

  Investing.com IN



Maliyet bilgisinin hisse başına mı toplam maliyet mi olduğu doğrulanmadığından $659,80 maliyetiyle karşılaştırma yapmıyorum.

**Pozisyon büyüklüğü nedeniyle azaltım gerekiyor; şirketin temel görünümü bozulduğu için değil.**

### **3.4. SKHY — SK hynix ADR**

AZALT / MANUEL TAKİP

[Free download SK Hynix logo | 로고, 사실](https://images.openai.com/static-rsc-4/oaWG1vKZaOBtsL4fNbp_WJ2ZQtGn6pq98FueSiMHglr9XFwA_aZFMGvanv0NAk1F63b4Qd_O7ItkzuhAacBGR8GVhCubtVJI_4EhnKXd--iXR5reflhVN3HCoTEv6cF87sWPkCB_zi6gXMuY2TOqAOZSShRumB9-NvMAYChnM0M?purpose=inline)

**SKHY**

# **$127,75**

8 Aralık son kapanış

**Enstrüman doğrulaması**

SKHY, SK hynix'in Nasdaq'ta işlem gören ADR'sidir. Bir ADR, şirketin bir adet adi hissesinin onda birini temsil ediyor. Yani 10 SKHY ADR = 1 yerel adi hisse. ADR işlemleri 10 Temmuz 2026'da başladı.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.sec.gov\&sz=32)

sec.gov+1



Bu ayrıntı önemli: SKHY'yi yerel Kore hissesiyle 1:1 karşılaştırmak yanlış olur.

**ARFEZ evren kontrolü**

SKHY Nasdaq'ta işlem görüyor, fakat ADR'nin işlem geçmişi 252 işlem günü koşulunu henüz karşılamıyor. Dolayısıyla ARFEZ'in bu veri geçmişi filtresine göre geçerli bir kanonik sinyal üretmesi mümkün değil. Bu, mevcut pozisyonu otomatik SAT anlamına gelmez; modelin güvenilir şekilde puanlayamadığı anlamına gelir.

**Teknik görünüm**

- Günlük: NÖTR.
- Haftalık: Güçlü SAT.
- RSI: 46,74.
- MACD: -1,034.
- MA50: $131,05.
- MA200: $131,86.
- Fiyat her iki ortalamanın altında.&#x20;

  [image](https://www.google.com/s2/favicons?domain=https://www.investing.com\&sz=32)

  Investing.com



**Temel görünüm**

SK hynix'in üçüncü çeyrek sonuçları son derece güçlü:

- Gelir: 104,6 trilyon KRW.
- Faaliyet kârı: 83,3 trilyon KRW.
- Faaliyet marjı: %80.
- Net kâr: 39,8 trilyon KRW.
- 2027–2028 üretim kapasitesinin %50'den fazlası için uzun vadeli anlaşmalar sağlandı.&#x20;

  [image](https://www.google.com/s2/favicons?domain=https://news.skhynix.com\&sz=32)

  SK hynix Newsroom



**Kararım: AZALT, yeni alım yapma.**

Temel görünüm çok güçlü; ancak haftalık teknik SAT, ADR'nin kısa işlem geçmişi ve portföyün teknoloji yoğunlaşması nedeniyle pozisyon büyüklüğünü düşürmek daha doğru.

### **3.5. ASELSAN**

MANUEL TAKİP

Verilen bilgiler:

- Toplam zarar: -₺1.716,23
- Zarar oranı: -%11,71
- Lot miktarı: bilinmiyor
- Güncel pozisyon değeri: bilinmiyor

ARFEZ'in Faz-1 ABD evreni dışında olduğu için ASELSAN'a kanonik ARFEZ AL/SAT sinyali vermiyorum.

**Bağımsız teknik görünüm:** 9 Aralık verilerinde günlük güçlü AL sinyali görülüyor; RSI yaklaşık 69,9, Stochastic yaklaşık 96 ve MACD pozitif. Bu, kısa vadeli momentumun kuvvetli fakat aşırı alıma yaklaşmış olduğunu gösteriyor. Haftalık sinyal NÖTR. Diğer teknik kaynaklarda uzun vadeli 200 günlük ortalamanın hâlâ fiyatın üzerinde olduğu görülüyor.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://tr.investing.com\&sz=32)

tr.investing.com+2



**Kararım: TUT / manuel risk takibi.**

Yalnızca -%11,71 zarar var diye SAT demiyorum. Fakat pozisyonun miktarı ve maliyet bilgisi olmadan stop, kâr koruma veya hedef fiyat hesaplamak da mümkün değil. ASELSAN'a yeni ekleme önermiyorum.

## **4. Yeni alım için en güçlü adaylar**

42 adayın tamamını karşılaştırdım. Şu beş şirket, sektör çeşitlendirmesi ve teknik/fundamental durumları nedeniyle daha ayrıntılı incelemeyi hak ediyor.

### **4.1. AEE — Ameren**

KOŞULLU AL ADAYI

[Ameren Lineman Jobs](https://images.openai.com/static-rsc-4/O7cdBPPz6safz-vXItKLAjwrs1rVWmmjVJoPG9JG1DoOp0jnq_kRY3ALtqdoWyksMUP1VvIvl7iwtCNbNHjyEol3HHaz7HtOtdcVNVwp3oraO7pAXloV9D8_U02ILSY80WNb3e--dwUHKINu4HfWVDDo25ggMjRJ1V-8BTvCSr0?purpose=inline)

**AEE**

# **$111,31**

Senin 9 Aralık 18:05 fiyatın

**Neden güçlü aday?**

- Elektrik ve enerji altyapısı şirketi; mevcut teknoloji yoğunlaşmasını azaltabilir.
- Q3 2026 EPS $2,42, geçen yıl $2,35.
- 2027 EPS beklentisi $5,70–5,90.
- 2027–2031 EPS büyüme beklentisi yıllık %8–10.
- 2026–2031 altyapı yatırım planı $38,1 milyar.
- Beta yaklaşık 0,41.
- 20 günlük ortalama hacim yaklaşık 1,93 milyon hisse; dolar bazında günlük ortalama işlem hacmi $200 milyonun üzerinde.&#x20;

  [image](https://www.google.com/s2/favicons?domain=https://www.sec.gov\&sz=32)

  sec.gov+3



**Teknik görünüm**

AEE'nin uzun vadeli yükseliş yapısı var, fakat son birkaç günlük momentum zayıflamış durumda. 8 Aralık kapanışı $111,82; son işlem gününde $111,35 düşük görülmüş. Teknik göstergeler arasında MACD ve momentum zayıflığı da mevcut. Haftalık görünümde yükselen kanalın yanında negatif RSI uyumsuzluğu uyarısı bulunuyor.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://stockanalysis.com\&sz=32)

stockanalysis.com+2



Önemli seviyeler:

| Seviye              | Fiyat   |
| ------------------- | ------- |
| Yakın destek        | $111,41 |
| İkinci destek       | $109,88 |
| 50 günlük ortalama  | $109,02 |
| 200 günlük ortalama | $109,39 |
| Daha aşağı destek   | $107,95 |
| İlk direnç          | $113,34 |
| İkinci direnç       | $115,32 |
| Üçüncü direnç       | $116,40 |

**Benim koşullu işlem senaryom:**

**AEE koşullu giriş**

Henüz tetiklenmedi

Giriş bölgesi

# **$109,90–110,10**

Teknik geçersizlik / stop

# **$107,95**

İlk hedef

# **$113,34**

İkinci hedef

# **$115,32**

**Yaklaşık risk/getiri — $110 giriş varsayımıyla**

- İlk hedefe: 1,63R
- İkinci hedefe: 2,60R
- Stop mesafesi: $2,05

Bu, yayımlanmış destek/direnç seviyelerinden oluşturduğum bağımsız teknik senaryodur; ARFEZ motorunun hesapladığı stop değildir.

**Giriş şartı:** Fiyatın $109,90–110,10 bölgesine geri çekilip alıcı tepkisi göstermesi gerekiyor. Günlük kapanışta $109,88 altına geçilirse senaryo iptal. Fiyat doğrudan $112,35 üzerine giderse peşinden koşma; yeni bir geri çekilme bekle.

**Pozisyon büyüklüğü:** Toplam portföyün %7 sınırı yaklaşık $128,58. $110 giriş varsayımıyla bu, yaklaşık 1,17 hisse eder. Stop mesafesine göre risk yaklaşık $2,40 olur. Bu pozisyon büyüklüğü sınırı, tek işlem risk bütçesinden daha kısıtlayıcıdır.

**Nihai karar:** AEE, yeni alım listesinde ilk tercihim. Ancak bugün $111,31 seviyesinde doğrudan AL vermiyorum. Ayrıca mevcut portföydeki pozisyon limitleri düzeltilmeden yeni pozisyon açılmasını da doğru bulmuyorum.

### **4.2. LNT — Alliant Energy**

BEKLE / İKİNCİ SIRADA

- Q3 EPS $1,52; geçen yıl $1,09.
- 2027 EPS beklentisi $3,63–3,73.
- Veri merkezlerinden 3,4 GW sözleşmeli talep.
- 2027–2030 sermaye harcaması planı $15,9 milyara çıkarıldı.&#x20;

  [image](https://www.google.com/s2/favicons?domain=https://www.alliantenergy.com\&sz=32)

  alliantenergy.com+1



Teknikte haftalık yükseliş yönü olumlu; ancak günlük kaynaklar arasında önemli fark var. Bir kaynak günlük güçlü SAT, başka bir kaynak günlük göstergelerde hafif AL yönü gösteriyor. Ayrıca haftalık grafikte negatif RSI uyumsuzluğu uyarısı var.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://markets.ohlcx.com\&sz=32)

OHLCX Markets+1



**Kararım:** LNT, ETR'den daha iyi bir takip adayı. Fakat günlük teyit ve kaynaklar arası veri tutarlılığı sağlanmadan AL yok.

### **4.3. XEL — Xcel Energy**

BEKLE

- Q3 ongoing EPS $1,52; geçen yıl $1,24.
- 2027 EPS rehberliği $4,48–4,62.
- Uzun vadeli EPS büyüme hedefi %6–8+.
- Beş yıllık yatırım planı $70 milyar.
- 2027–2031 için planlanan $8 milyar özkaynak finansmanının yaklaşık %40'ı şimdiden sözleşmeye bağlanmış.&#x20;

  [image](https://www.google.com/s2/favicons?domain=https://investors.xcelenergy.com\&sz=32)

  Quarterly Results+1



Teknikte haftalık görünüm güçlü olsa da günlük kaynaklar birbirinden ayrılıyor. Bir kaynak günlük güçlü SAT, diğeri günlük trendi yukarı fakat zayıflayan momentum olarak gösteriyor. Senin $79,20 referans fiyatın da $79,28 civarındaki yakın desteğin altında.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.investing.com\&sz=32)

NASDAQ: XEL Live - Investing.com+2



**Kararım:** İyi bir çeşitlendirme adayı; şu an AL değil.

### **4.4. SYNA — Synaptics**

BEKLE

- Q1 FY2027 geliri $294 milyon; yıllık artış yalnızca %0,5.
- GAAP hisse başına zarar $0,45.
- Non-GAAP EPS $1,26.
- Enterprise ve Automotive gelirleri yıllık %17,5 büyüdü; Core IoT ve Mobile tarafında düşüş var.&#x20;

  [image](https://www.google.com/s2/favicons?domain=https://investor.synaptics.com\&sz=32)

  Synaptics Incorporated+1



Teknik görünüm kısa vadede zayıf: günlük göstergeler bearish, fiyat 20 ve 50 günlük ortalamaların altında. Uzun vadeli trend ise yukarı yönlü. Destek $114,59–115,63, direnç $116,27–118,50.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://tradmap.com\&sz=32)

tradmap+1



Ayrıca mevcut DDOG ve SKHY pozisyonlarıyla birlikte Information Technology ağırlığın zaten %25,44. Bu nedenle SYNA yeni bir teknoloji pozisyonu olarak şu an uygun değil.

### **4.5. VRNS — Varonis**

BEKLE

Günlük teknik görünüm güçlü:

- 26 göstergenin 16'sı yükseliş yönünde.
- RSI 59,98.
- MACD +0,31.
- Fiyat 50 ve 200 günlük ortalamaların üzerinde.

Ancak haftalık MACD negatif, haftalık Stochastic aşırı alım bölgesinde.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://tradmap.com\&sz=32)

tradmap+1



Temel tarafta gelir %17,3, SaaS geliri %47 büyüdü; fakat GAAP faaliyet zararı $35,9 milyondan $47,7 milyona çıktı.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.sec.gov\&sz=32)

sec.gov+1



**Kararım:** Teknik olarak takip edilmeye değer, fakat haftalık momentum ve kârlılık görünümü nedeniyle bugün AL değil. Ayrıca teknoloji sektör ağırlığına yeni katkı yapacak.

## **5. 42 takip adayının tamamı**

Aşağıdaki fiyatlar senin 9 Aralık 18:05 listendeki fiyatlardır. Günlük/haftalık sinyalin güvenilir biçimde bulunamadığı hisselerde özellikle `VERİ YETERSİZ` yazdım. Bu, o hissede sinyal olmadığı anlamına değil, doğrulanmış sinyal üretmek için yeterli veri olmadığı anlamına gelir.

**Evren kuralı:** Nasdaq veya S&P 500 üyeliği, minimum $5 fiyat, 252 işlem günü ve 20 günlük ortalama dolar hacmi en az $20 milyon. S&P 500 üyeliği ayrıca kontrol edilmelidir.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://signaledge.tech\&sz=32)

signaledge.tech



| #  | Sembol | Fiyat ($) | Evren / teknik görünüm                                                             | Karar         |
| -- | ------ | --------- | ---------------------------------------------------------------------------------- | ------------- |
| 1  | MU     | 718,44    | Nasdaq; günlük ve haftalık Güçlü SAT. Fiyat kaynağı uyuşmazlığı da var.            | BEKLE         |
| 2  | CRM    | 181,29    | S&P 500; günlük SAT, RSI 33,5, MACD negatif.                                       | BEKLE         |
| 3  | COF    | 179,24    | S&P 500; günlük Güçlü SAT, 50/200 günlük ortalamaların altında.                    | BEKLE         |
| 4  | ETR    | 106,33    | S&P 500; günlük Güçlü SAT, RSI 34,7.                                               | BEKLE         |
| 5  | SUNB   | 85,67     | NYSE; Nasdaq/S&P 500 koşulunu karşılamıyor.                                        | EVREN DIŞI    |
| 6  | CCJ    | 66,32     | NYSE; S&P 500 üyeliği yok.                                                         | EVREN DIŞI    |
| 7  | CRWV   | 46,72     | Nasdaq; teknik veri kaynağında fiyat/ortalama eşleşmesi bozuk.                     | VERİ KONTROLÜ |
| 8  | ITT    | 230,68    | NYSE; S&P 500 üyeliği teyit edilmedi.                                              | EVREN DIŞI    |
| 9  | LNT    | 72,27     | Nasdaq/S&P 500; günlük karışık, haftalık olumlu fakat uyumsuzluk uyarısı var.      | BEKLE         |
| 10 | CG     | 39,24     | Nasdaq; günlük/haftalık doğrulanmış gösterge yok.                                  | VERİ YETERSİZ |
| 11 | BWA    | 49,15     | NYSE; S&P 500 üyeliği yok, günlük Güçlü SAT.                                       | EVREN DIŞI    |
| 12 | TTMI   | 63,24     | Nasdaq; günlük ve haftalık SAT, RSI 35,7.                                          | BEKLE         |
| 13 | BGC    | 11,54     | Nasdaq; günlük/haftalık veri doğrulanmadı.                                         | VERİ YETERSİZ |
| 14 | ALH    | 26,30     | NYSE; Nasdaq/S&P 500 koşulunu karşılamıyor.                                        | EVREN DIŞI    |
| 15 | GLXY   | 10,16     | Nasdaq; teknik veri doğrulanmadı, kripto bağlantılı yüksek oynaklık.               | BEKLE         |
| 16 | NATL   | 49,02     | NYSE; S&P 500 üyeliği yok.                                                         | EVREN DIŞI    |
| 17 | CENX   | 30,79     | Nasdaq; günlük Güçlü SAT, RSI 34,4, MACD negatif.                                  | BEKLE         |
| 18 | ACCV   | 10,14     | Nasdaq; 30 Eylül 2026 IPO, 252 işlem günü koşulu sağlanmıyor.                      | EVREN DIŞI    |
| 19 | SONO   | 20,02     | Nasdaq; günlük/haftalık teknik sinyal doğrulanmadı.                                | VERİ YETERSİZ |
| 20 | RUN    | 7,08      | Nasdaq; teknik veri doğrulanmadı, güneş enerjisi ve finansman riski yüksek.        | BEKLE         |
| 21 | YARW   | 16,80     | Nasdaq; 2026 halka arzı, 252 işlem günü koşulu sağlanmıyor.                        | EVREN DIŞI    |
| 22 | INTC   | 56,05     | Nasdaq; günlük Güçlü SAT, RSI 33,8, MACD negatif.                                  | BEKLE         |
| 23 | GLD    | 346,07    | ETF; ana hisse evreni dışında.                                                     | EVREN DIŞI    |
| 24 | XEL    | 79,20     | S&P 500/Nasdaq; günlük zayıf, haftalık güçlü fakat kaynaklar arasında ayrışma var. | BEKLE         |
| 25 | MCHP   | 60,46     | Nasdaq; günlük ve haftalık güçlü bearish.                                          | BEKLE         |
| 26 | AEE    | 111,31    | S&P 500; günlük momentum zayıflıyor, haftalık trendde uyumsuzluk uyarısı.          | KOŞULLU AL    |
| 27 | CLS    | 196,34    | NYSE; S&P 500 üyeliği teyit edilmedi.                                              | EVREN DIŞI    |
| 28 | EMXC   | 86,19     | ETF; ana hisse evreni dışında.                                                     | EVREN DIŞI    |
| 29 | TPG    | 47,79     | Nasdaq; günlük/haftalık veri doğrulanmadı.                                         | VERİ YETERSİZ |
| 30 | CRBG   | 34,96     | NYSE; S&P 500 üyeliği yok.                                                         | EVREN DIŞI    |
| 31 | OGE    | 51,08     | NYSE; S&P 500 üyeliği yok.                                                         | EVREN DIŞI    |
| 32 | AA     | 36,15     | NYSE; S&P 500 üyeliği yok.                                                         | EVREN DIŞI    |
| 33 | VRNS   | 49,78     | Nasdaq; günlük güçlü bullish, haftalık trend yukarı fakat momentum karışık.        | BEKLE         |
| 34 | DPC    | 33,02     | NYSE; S&P 500 üyeliği yok.                                                         | EVREN DIŞI    |
| 35 | SYNA   | 115,65    | Nasdaq; günlük bearish/nötr, uzun vadeli trend yukarı.                             | BEKLE         |
| 36 | ABCL   | 11,41     | Nasdaq; günlük/haftalık veri doğrulanmadı.                                         | VERİ YETERSİZ |
| 37 | OGN    | 13,94     | NYSE; S&P 500 üyeliği yok.                                                         | EVREN DIŞI    |
| 38 | ACHR   | 3,18      | NYSE ve $5 minimum fiyatın altında.                                                | EVREN DIŞI    |
| 39 | PAYO   | 7,20      | Nasdaq; günlük/haftalık veri doğrulanmadı.                                         | VERİ YETERSİZ |
| 40 | BXMT   | 10,53     | NYSE; S&P 500 üyeliği yok.                                                         | EVREN DIŞI    |
| 41 | TE     | 1,18      | NYSE; $5 minimum fiyatın altında.                                                  | EVREN DIŞI    |
| 42 | BCBP   | 8,87      | Nasdaq; 20 günlük dolar hacmi doğrulanmadı.                                        | VERİ YETERSİZ |

### **Teknik sinyal bulgularının önemli kaynakları**

- MU günlük ve haftalık Güçlü SAT; MCHP günlük ve haftalık güçlü bearish; INTC günlük Güçlü SAT.&#x20;

  [image](https://www.google.com/s2/favicons?domain=https://www.investing.com\&sz=32)

  Investing.com+2

- CRM günlük SAT; COF ve ETR günlük Güçlü SAT.&#x20;

  [image](https://www.google.com/s2/favicons?domain=https://markets.ohlcx.com\&sz=32)

  OHLCX Markets+2

- BWA ve CENX günlük Güçlü SAT; TTMI günlük/haftalık SAT.&#x20;

  [image](https://www.google.com/s2/favicons?domain=https://www.investing.com\&sz=32)

  Investing.com+3

- VRNS günlük güçlü bullish, haftalıkta yükselen trendle birlikte negatif MACD uyarısı var. SYNA'nın uzun vadeli yönü yukarı olsa da kısa vadeli teknik görünümü bearish.&#x20;

  [image](https://www.google.com/s2/favicons?domain=https://tradmap.com\&sz=32)

  tradmap+3



### **Evren filtresinde özellikle dikkat edilmesi gerekenler**

- SUNB'nin NYSE'de işlem gördüğü şirketin kendi yatırımcı ilişkileri sayfasında belirtiliyor; ALH'nin SEC kaydında da NYSE listesi açıkça yer alıyor. Bunlar Nasdaq veya S&P 500 koşulunu karşılamıyor.&#x20;

  [image](https://www.google.com/s2/favicons?domain=https://ir.sunbeltrentals.com\&sz=32)

  ir.sunbeltrentals.com+1

- ACCV 30 Eylül 2026'da Nasdaq'ta işlem görmeye başladı; YARW için 10 Eylül 2026 tarihli halka arz kaydı var. 252 işlem günü şartı henüz sağlanmıyor.&#x20;

  [image](https://www.google.com/s2/favicons?domain=https://www.nasdaq.com\&sz=32)

  Nasdaq+1

- SKHY de Nasdaq'ta olsa bile 10 Temmuz 2026'daki ADR başlangıcı nedeniyle 252 günlük veri şartını henüz karşılamıyor.&#x20;

  [image](https://www.google.com/s2/favicons?domain=https://www.sec.gov\&sz=32)

  sec.gov+1

- GLD ve EMXC ETF olduklarından ana hisse evreninde yer almamalı.

- ACHR ve TE, verdiğin fiyatlarla $5 minimum fiyat filtresinin altında.

**Önemli fiyat veri uyuşmazlığı:** MU için verdiğin $718,44 fiyatı ile erişilebilen 8 Aralık kapanış verisi $665,15 arasında yaklaşık %8 fark var. 9 Aralık teknik sayfası da farklı bir fiyat seviyesi gösteriyor. Bu fark çözülmeden MU için giriş/stop/target hesaplamam. CRWV teknik veri kaynağında ise ortalamalar $8,5 civarında görünürken senin referans fiyatın $46,72; bu nedenle o kaynağı CRWV sinyali olarak kullanmadım.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.investing.com\&sz=32)

Investing.com+2



## **6. Özel karşılaştırmalar**

### **ETR mi LNT mi?**

**LNT daha iyi aday.**

- LNT'nin Q3 EPS büyümesi ve 2027 rehberliği olumlu.
- Veri merkezi talebi önemli bir büyüme kaynağı.
- Haftalık teknik görünümü daha iyi.
- ETR'nin günlük teknik görünümü Güçlü SAT.

Ancak LNT'de günlük sinyal tutarsızlığı ve RSI uyumsuzluğu bulunduğundan bugün AL yok.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://investors.alliantenergy.com\&sz=32)

investors.alliantenergy.com+2



### **AEE mi XEL mi?**

**AEE'yi ilk sıraya koyuyorum.**

AEE'nin 2027–2031 EPS büyüme hedefi %8–10; XEL'in uzun vadeli hedefi %6–8+. XEL'in sermaye yatırımı ve finansman ihtiyacı daha büyük. AEE'nin beta değeri de düşük. Ancak AEE'nin günlük momentumunun zayıflaması nedeniyle sadece belirlediğim geri çekilme senaryosunda değerlendirilmeli.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.amereninvestors.com\&sz=32)

Ameren Announces Third Quarter 2026 Results+2



### **CCJ mi MU mu?**

- CCJ, ARFEZ'in Nasdaq/S&P500 evren filtresine girmiyor.
- MU evrene giriyor ancak günlük ve haftalık teknik görünümü Güçlü SAT.
- MU ayrıca fiyat veri uyuşmazlığı taşıyor.

**İkisine de bugün AL yok.**

### **COF mu CRM mi?**

- COF finans sektörüyle çeşitlendirme sağlar, fakat günlük teknik görünümü Güçlü SAT.
- CRM de günlük zayıf ve mevcut teknoloji yoğunlaşmasını artırır.

İkisi arasında sektör çeşitlendirmesi açısından COF daha anlamlı bir araştırma adayı; ancak teknik dönüş gerçekleşmeden alım yapmam.

### **Mevcut DDOG pozisyonunu tutmak mı, daha güçlü fırsata geçmek mi?**

DDOG'un temel görünümü güçlü ve günlük sinyali AL. Ancak haftalık SAT ve pozisyon ağırlığı yüksek.

AEE daha iyi bir sektör çeşitlendirme fırsatı. Buna rağmen DDOG'u tamamen kapatıp hemen AEE almak doğru değil. Önce DDOG ağırlığını düşürmek, AEE için de koşullu girişin gerçekleşmesini beklemek daha tutarlı.

## **7. Makro ve piyasa koşulları**

9 Aralık'ta piyasanın ana gündemi Fed kararı. Piyasa 25 baz puanlık faiz artışını bekliyor; asıl belirsizlik 2027 faiz patikasına ilişkin açıklamalar. 10 yıllık ABD tahvil faizi yaklaşık %4,98 seviyesinde. 10 Aralık'ta ABD enflasyon verisi de açıklanacak.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://apnews.com\&sz=32)

apnews.com+1



Bu ortamın portföyüne etkisi:

- Yüksek değerlemeli teknoloji ve yarı iletken hisseleri faiz beklentilerine hassas.
- MU ve SKHY'nin haftalık zayıflığı nedeniyle yeni yarı iletken alımı riskli.
- DDOG ve META günlük olarak toparlansa da Fed sonrası yön teyidi gerekli.
- AEE, LNT ve XEL gibi düzenlenmiş enerji şirketleri portföyü çeşitlendirebilir; ancak faiz ve finansman maliyeti riskleri var.

**Bu nedenle Fed açıklaması öncesinde yeni alım emri vermiyorum.** AEE senaryosunu takip listesinde tutuyorum.

## **8. Stop, kâr koruma ve risk uygulaması**

Mevcut pozisyonların tamamı için ARFEZ'in resmî stop ve Profit Floor seviyesini hesaplamak üzere gerekli bilgiler eksik:

- 22 günlük yüksek/düşük serisi,
- Pozisyon açıldıktan sonraki HWM,
- Önceki aktif stop,
- Lot miktarı ve pozisyon sınıfı,
- Son onaylı yapısal higher-low.

Bu nedenle GOOGL, DDOG, META, SKHY ve ASELSAN için resmî stop emri uydurmuyorum. Yukarıdaki teknik seviyeler yalnızca alarm ve karar değiştirme seviyeleridir.

AEE için verdiğim stop ve hedefler ise açıkça tanımlanmış, bağımsız bir koşullu işlem senaryosudur.

## **9. Nihai uygulama sırası**

Benim uygulayacağım sıra şu olurdu:

1. **Yeni teknoloji/yarı iletken alımı yapma.** Mevcut teknoloji ağırlığı ve haftalık sinyaller bunu desteklemiyor.
2. **GOOGL ağırlığını azalt.** Günlük ve haftalık Güçlü SAT ile pozisyon ağırlığı birlikte değerlendirildiğinde ilk azaltılacak pozisyon.
3. **DDOG'u tamamen kapatma.** Günlük toparlanma ve güçlü temel görünüm nedeniyle tut; ancak ağırlığını düşür.
4. **META'yı tut.** Günlük güçlü görünüm devam ediyor; pozisyon sınırına göre azaltım yap.
5. **SKHY'yi artırma.** Haftalık SAT ve 252 günlük veri koşulunun henüz sağlanmaması nedeniyle pozisyonu küçült.
6. **ASELSAN'ı manuel takip et.** Sadece zarar oranına bakarak satış yapma; pozisyon bilgileri tamamlanmadan stop üretme.
7. **AEE'yi ilk yeni alım adayı olarak izle.** $109,90–110,10 geri çekilme ve tepki koşulu gerçekleşmeden AL verme.
8. **LNT ve XEL'i ikinci sırada tut.** Günlük/haftalık uyum oluşmadan alım yapma.
9. **VRNS ve SYNA'yı teknoloji yoğunlaşması nedeniyle beklet.**
10. **ACCV, YARW, GLD, EMXC, ACHR ve TE'yi ana evren dışında bırak.**

**Nihai karar tablosu**

Bugün doğrudan yeni AL

**0 hisse**

Koşullu AL adayı

**AEE**

Öncelikli azaltım

**GOOGL, DDOG, SKHY**

Tut / ağırlık kontrolü

**META, ASELS**

Yeni alım için nakit

**$623,72 korunmalı**

**Sonuç:** Şu an en doğru fırsat yeni bir teknoloji hissesi almak değil; mevcut portföydeki yoğunlaşmayı azaltmak. Yeni alım için AEE öne çıkıyor, ancak giriş koşulu henüz oluşmadı. Gerçek ARFEZ motoru ve testleri çalışmadığından bu rapor bir motor çalıştırma sonucu değildir; canlı emir de gönderilmedi.

I'm not a financial advisor.
