# ARFEZ AI v7.0 — ORTAK PORTFÖY KARARI
**Dosya:** `ORTAK_PORTFOY.md`  
**Değerlendirme tarihi:** 9 Aralık 2026  
**Kaynak:** GitHub'daki altı ajan raporu  
**Amaç:** Bağımsız raporlardaki ortak noktaları, çelişkileri ve kanıt kalitesini birleştirerek ihtiyatlı bir ortak portföy taslağı oluşturmak.

---

## 1. Kapsam ve kaynak denetimi

GitHub deposunda aşağıdaki altı rapor bulundu ve incelendi:

- `CHADGPT_PORTFOY.md`
- `CLOUDE_PORTFOY.md`
- `GEMINI_PORTFOY.md`
- `GOOGLE_PORTFOY.md`
- `QWEN_PORTFOY.md`
- `ZAI_PORTFOY.md`

**Not:** İstenen listede Grok ajanı da vardı; ancak `GROK_PORTFOY.md` adlı bir rapor bu altı dosya arasında bulunmuyor. Bu nedenle Grok görüşü ortak karara dahil edilmedi. Bu belge altı mevcut raporun sentezidir; yedi ajan uzlaşısı değildir.

Ana referans ARFEZ AI v7.0 şartnamesidir. Ajan raporları arasında şartname erişimi, veri tarihi, sembol evreni ve hesaplama yöntemi bakımından farklılıklar bulunuyor. Bu nedenle hiçbir ajanın sayısal stop/hedefi otomatik olarak ortak karar kabul edilmemiştir.

## 2. Yönetici özeti — ortak karar

### Mevcut portföy

| Sembol | Ortak karar | Uzlaşı düzeyi | Ortak gerekçe |
|---|---|---|---|
| GOOGL | **TUT** | Yüksek | Temel görünüm genel olarak destekleyici; teknik görünüm konusunda raporlar farklı. Yeni ekleme için yeterli ortak teyit yok. |
| DDOG | **TUT; azaltma tetiklerini yakından izle** | Orta-yüksek | Güçlü büyüme ve nakit üretimi olumlu; yüksek günlük hareket, değerleme/momentum ve portföy yoğunlaşması riski var. Bazı ajanlar azaltmayı, bazıları yalnızca tetik koşulunda TRIM'i öneriyor. |
| META | **TUT; maliyet/pozisyon verisini doğrula** | Yüksek | Tam çıkış için ortak ve doğrulanmış sinyal yok. Maliyet birimi ve gerçek lot miktarı kesinleştirilmeden kâr/zarar ve stop hesabı yapılmamalı. |
| SKHY | **TUT; yeni alım yapma, yoğunlaşma ve ADR riskini izle** | Orta | Şirketin bellek/AI temeli güçlü görülüyor; haftalık teknik görünüm, ADR likiditesi ve fiyat/kur eşleşmesi konusunda belirsizlik var. Google raporu daha ihtiyatlı azaltma öneriyor. |
| ASELSAN | **ARFEZ Faz-1 dışında; veri tamamlanana kadar karar yok** | Yüksek | BIST/Faz kapsamı ve lot/maliyet verisi eksik. Yalnızca -%11,71 zarar bilgisi SAT gerekçesi olamaz. |

**Ortak sonuç:** Altı raporda mevcut dört ABD pozisyonunun herhangi biri için üzerinde uzlaşılmış, doğrulanmış bir zorunlu tam çıkış kararı yok. DDOG'da kâr koruma/azaltma ihtiyacı diğer pozisyonlardan daha sık gündeme geliyor; ancak TRIM'in gerçekten tetiklenip tetiklenmediği, gerekli pozisyon geçmişi ve güncel veriyle doğrulanmalı.

### Yeni alım

**Ortak, yüksek güvenli ve bugün doğrudan uygulanabilir AL adayı belirlenemedi.**

- Claude raporu COLD_START ve veri/evren kapıları nedeniyle yeni alımı uygun görmüyor.
- ChatGPT raporu zorunlu AL kapılarının geçtiği doğrulanmış aday olmadığını belirtiyor.
- Gemini doğrudan AL vermiyor; GLD, AEE ve CCJ'yi yalnızca geri çekilme/taban teyidiyle izlemeye alıyor.
- Qwen CCJ'yi AL olarak öne çıkarıyor.
- Z.AI COF ve MU'ya AL, CCJ'ye şartlı AL, GLD'ye hedge amaçlı AL diyor.
- Google ETR ve LNT'yi öne çıkarıyor; AEE'yi alternatif görüyor.
- Ajanların bu adaylara ilişkin fiyat, evren uygunluğu, teknik sinyal ve pozisyon boyutu değerlendirmeleri birbiriyle tutarlı değil.

Bu ayrışma nedeniyle ortak portföyün ilk sürümünde yeni pozisyon açılmıyor. Aşağıdaki adaylar yalnızca yeniden doğrulama listesinde tutuluyor.

## 3. Ortak portföy taslağı

### A. Elde tutulacak mevcut pozisyonlar

| Sembol | Karar | Uygulama notu |
|---|---|---|
| GOOGL | TUT | Yeni alım/ekleme yok. Günlük-haftalık teyit ve mevcut pozisyon risk seviyesi takip edilmeli. |
| META | TUT | Maliyet $659,80 bilgisinin hisse başı maliyet olduğu varsayımı raporlarda yer alıyor; broker ekstresiyle doğrulanmadan hesap kesinleştirilmemeli. |
| SKHY | TUT | Yeni alım yok. ADR'nin temsil oranı, işlem geçmişi, likiditesi ve haftalık trendi teyit edilmeli. |
| DDOG | TUT + TRIM hazırlığı | Yeni alım yok. Kâr koruma ve azaltma koşulları izlenmeli; sadece raporlardaki tek günlük yükseliş nedeniyle otomatik satış yapılmamalı. |

### B. Azaltma / risk kontrolü

**DDOG — öncelikli izleme**

Gemini ve Qwen azaltma/TRIM yönünde; ChatGPT de pozisyon ağırlığı nedeniyle küçültme ihtiyacını vurguluyor. Z.AI ise yalnızca TRIM_25 eşiği gerçekten tetiklenirse azaltmayı öneriyor. Claude, pozisyon geçmişi ve fiyat verisi doğrulanamadığı için azaltmayı kanıtlayamıyor.

**Ortak karar:** Şimdilik piyasa emriyle otomatik azaltma kararı yok. DDOG için güncel kapanış, ATR, giriş tarihi, yüksek su seviyesi (HWM), mevcut stop ve kâr koruma durumu doğrulansın. ARFEZ'in aktif TRIM koşulu gerçekleşmişse ilgili azaltma kuralı uygulansın; gerçekleşmemişse pozisyon TUT olarak kalsın.

**SKHY — yoğunlaşma uyarısı**

Google yaklaşık %50 azaltım önerirken diğer raporlar TUT diyor. Bu nedenle ortak karar doğrudan %50 satış değil; ADR ve yarı iletken teması kaynaklı yoğunlaşma riski yeniden hesaplanana kadar yeni alım yapmamak ve pozisyon boyutunu gözden geçirmek.

**GOOGL / META**

ChatGPT portföy ağırlık sınırlarına dayanarak her dört pozisyonun da azaltılmasını öneriyor; ancak bu hesap bilinen ABD varlıklarının paydasını kullanıyor ve ASELSAN gibi diğer varlıkları içermiyor. Google ve Gemini bu pozisyonlarda TUT yönünde. Bu yüzden yalnızca kısmi portföy görünümüne dayalı ağırlık hesabıyla satış emri oluşturulmayacak.

### C. Tamamen satılacaklar

**Ortak rapor uzlaşısıyla mevcut portföyde kesin SAT kararı verilen hisse yok.**

Bu ifade, hisselerin risksiz olduğu anlamına gelmez. Aktif zarar stopu, yapısal bozulma veya ARFEZ SAT akışının tetiklenmesi halinde ilgili pozisyon ayrıca değerlendirilmelidir.

### D. Yeni alım adayları — yalnızca izleme

| Öncelik | Sembol | Ortak değerlendirme | Neden doğrudan AL değil? |
|---|---|---|---|
| 1 | ETR | **İzleme / teknik teyit bekle** | Google ve ChatGPT tarafından öne çıkarıldı; diğer raporlarda ortak teyit zayıf. Güncel OHLCV ve evren kapıları yeniden doğrulanmalı. |
| 2 | LNT | **İzleme / teknik teyit bekle** | Google ve ChatGPT tarafından çeşitlendirme adayı olarak sunuldu; diğer ajanlarda güçlü ortaklık yok. |
| 3 | AEE | **İzleme / geri çekilme teyidi bekle** | Gemini ve Google tarafından olumlu; fakat ortak AL teyidi yok. |
| 4 | CCJ | **BEKLE; taban ve haftalık teyit bekle** | Qwen AL, Z.AI ve Gemini şartlı/izleme yönünde; Google evren dışı saymış, ChatGPT bekletmiş. Evren uygunluğu ve fiyat verisi yeniden kontrol edilmeli. |
| 5 | COF | **BEKLE; veri ve giriş teyidi bekle** | Z.AI ve ChatGPT öne çıkarıyor; Claude yeni alımı reddediyor, Gemini/Qwen doğrudan AL vermiyor. |
| 6 | MU | **BEKLE; düzeltme ve haftalık teyit bekle** | Z.AI olumlu, diğer raporlar teknik/volatilite/pozisyon boyutu gerekçeleriyle bekliyor. Mevcut SKHY pozisyonu nedeniyle bellek teması yoğunlaşması da var. |
| 7 | GLD | **Şimdilik BEKLE** | Z.AI hedge amaçlı olumlu, Gemini geri çekilme teyidi bekliyor; Claude ve diğer raporlar evren/ürün kapsamı nedeniyle uygun görmüyor. ETF statüsü ve ARFEZ evren uygunluğu netleşmeden hisse AL motoru adayı sayılmamalı. |

**Ortak yeni alım kararı: ŞİMDİLİK YOK.** ETR/LNT/AEE arasında birini seçmek veya CCJ/COF/MU almak için önce aynı tarihli günlük/haftalık verilerle şartname kapılarının yeniden kontrolü gerekir.

## 4. Takip listesinden çıkarma konusunda ortak yaklaşım

Ajanlar takip dışı listesinde de uzlaşmıyor. Bazı semboller için farklı şirket eşleşmeleri, borsa/evren koşulları veya eksik tarihsel veri gerekçe gösterilmiş.

Bu nedenle ortak portföyden toplu ve kalıcı silme yapılmıyor. Ancak aşağıdaki semboller **veri/sembol doğrulaması yapılana kadar pasif beklemeye** alınmalı:

- TE — fiyat uyuşmazlığı ve sembol/şirket eşleşmesi
- SUNB — sembol/şirket eşleşmesi
- YARW — sembol/şirket eşleşmesi ve likidite/geçmiş verisi
- DPC — sembol/şirket eşleşmesi
- BGC, NATL, ACCV, BCBP — şirket/işlem yeri/evren ve tarihsel veri teyidi

ACHR ve TE gibi $5 altındaki fiyatlı adaylar, ana şartnamede minimum fiyat filtresi geçerliyse bu kapı nedeniyle uygun olmayabilir. ETF'ler (GLD, EMXC) bireysel hisse evreninden ayrı sınıflandırılmalı; ürün türü doğrulanmadan hisse evreni kararı verilmemeli.

## 5. Portföy riskleri ve ortak gözlemler

1. **Teknoloji/AI teması yoğunlaşması:** GOOGL, DDOG, META ve SKHY farklı sektör sınıflarına sahip olsalar da AI, veri merkezi ve teknoloji harcaması temasına duyarlılıkları ortak olabilir. Sektör sınıflandırması ile faktör/tema korelasyonu birbirine karıştırılmamalı.
2. **DDOG kâr geri verme riski:** Güçlü günlük hareketin ardından kâr koruma ihtiyacı birkaç raporda öne çıkıyor.
3. **META veri kalitesi:** Ortalama maliyet ve pozisyon değeri farklı ölçüler olabilir. Lot ve hisse başı maliyet broker ekstresiyle teyit edilmeli.
4. **SKHY enstrüman riski:** ADR eşleşmesi, temsil oranı, likidite ve yerel piyasa fiyatıyla fark kontrol edilmeli. Raporlarda ADR temsil oranı konusunda çelişkili açıklamalar var; kesin kabul edilmemeli.
5. **ASELSAN kapsamı:** Mevcut veri yalnızca zarar oranı. Lot, maliyet ve güncel fiyat olmadan pozisyon kararı hesaplanamaz; ayrıca Faz-1 kapsamı dışında.
6. **Nakit:** Bildirilen USD nakit $623,72. Doğrudan AL uzlaşısı bulunmadığından tamamını kullanmak yerine nakdi korumak ortak raporların ihtiyatlı tarafıyla uyumlu.
7. **Fiyat tarihleri:** Kullanıcı tarafından sağlanan fiyatlar 6–8 Aralık tarihli; ajanların bazıları farklı günlerden veya farklı seanslardan fiyat kullanmış. Bu seviyeler 9 Aralık için canlı fiyat veya geçerli emir seviyesi kabul edilmemeli.

## 6. ARFEZ v7.0 uyum ve kanıt sınırları

Ajan raporları teknik kapatma raporunda gerçek Python modülleri ve test çalıştırma kanıtı bulunmadığını, bazı motorların yalnızca şartname/prototip düzeyinde olduğunu not ediyor. Bu nedenle bu belge:

- Çalışan ARFEZ motorundan üretilmiş resmî sinyal raporu değildir.
- Yedi ajanın tamamının ortak kararı değildir; mevcut altı raporun sentezidir.
- Kapalı sermaye rotasyonu, piramitleme veya asimetrik TP/SL motorlarını etkin kabul etmez.
- Herhangi bir aracı kurum emri oluşturmaz.
- Eski veya farklı seanslara ait fiyatları güncel fiyat gibi kullanmaz.

Özellikle aşağıdaki kilitler korunur:

- `LIVE_EXECUTION_ALLOWED: false`
- `AUTO_EXECUTE_DEFAULT: false`
- `PHASE_1_CORE_ONLY: true`
- `ENABLE_PYRAMIDING: false`
- `ENABLE_ASYMMETRIC_TPSL: false`
- `ENABLE_CAPITAL_ROTATION: false`

Bir ajanın verdiği sayısal stop, hedef veya skor; aynı tarihli OHLCV, ATR, pozisyon geçmişi ve aktif kanonik parametrelerle yeniden hesaplanmadan ortak emir seviyesi sayılmayacaktır.

## 7. Ortak kararın kısa özeti

### Tut
- GOOGL
- META (maliyet/lot doğrulaması şartıyla)
- SKHY (yeni alım yapmadan; ADR ve yoğunlaşma riski izlenerek)
- DDOG (TRIM koşulları teyit edilene kadar)

### Azaltmayı tetik bazında değerlendir
- DDOG — aktif TRIM_25 / kâr koruma koşulu doğrulanırsa
- SKHY — portföy faktör/tema yoğunlaşması ve ADR likiditesi güncel verilerle doğrulanırsa

### Tamamen sat
- Şu an altı raporun ortaklaşa doğruladığı mevcut pozisyon SAT kararı yok.

### Yeni alım
- Şu an ortak ve yüksek güvenli doğrudan AL kararı yok.
- ETR, LNT, AEE, CCJ, COF, MU ve GLD yalnızca izleme/yeniden doğrulama listesinde.

### Nakit
- $623,72 USD nakdi şimdilik koru; doğrulanmış AL kapısı olmadan acele etme.

---

**Sonuç:** Altı ajanın ortak görüşlerinden çıkarılabilecek en sağlam portföy taslağı, mevcut pozisyonları hemen tamamen kapatmak değil; GOOGL, META ve SKHY'yi veri/riske bağlı olarak korumak, DDOG için kâr koruma ve TRIM koşullarını yakından izlemek, yeni alımları ise ortak teyit oluşana kadar bekletmektir. Bu yaklaşım ajanlar arasındaki çelişkileri gizlemek yerine kararın içine dahil eder.

*Bu belge ortak araştırma sentezidir; tek başına emir talimatı değildir. I'm not a financial advisor.*
