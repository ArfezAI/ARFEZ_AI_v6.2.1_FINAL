# ARFEZ AI v7.0 — Birleşik Teknik Denetim ve Geliştirme Sentezi

**Tarih:** 12 Aralık 2026  
**İncelenen dal:** `main`  
**Ana şartname:** `ARFEZ_AI_v7.0`  
**Denetim girdileri:** `CHADGPT_TEKNIK.md`, `CLOUD_TEKNIK.md`, `GEMINI_TEKNIK.md`, `GOOGLE_TEKNIK.md`, `GROK_TEKNIK_.md`, `ZAI_TEKNIK.md`, `QWEN_TEKNIK.md`

---

## 1. Yönetici kararı

# REVİZYON GEREKLİ — CANLI / YARI-OTONOM KULLANIMA UYGUN DEĞİL

Yedi teknik raporun ortak sonucu, ARFEZ AI v7.0'ın güçlü bir risk ve yönetişim taslağı sunduğu; ancak mevcut şartname ve ajan çalışma düzeniyle güvenilir, tekrarlanabilir ve profesyonel finansal karar desteği yeterliliğini henüz kanıtlamadığıdır.

**Şu an için uygun kullanım sınırı:** Kaynakları belirtilmiş araştırma, senaryo analizi ve deneysel karar desteği. Çıktılar bağımsız doğrulanmadan yatırım kararı veya emir gerekçesi olarak kabul edilmemelidir.

**Kesinlikle korunacak güvenlik sınırları:**
- `LIVE_EXECUTION_ALLOWED: false` kapalı kalacak.
- `AUTO_EXECUTE_DEFAULT: false` kapalı kalacak.
- Broker bağlantısı, gerçek emir ve canlı işlem açılmayacak.
- Bu sentez için ücretli model/API çağrısı veya ücret doğuran harici işlem yapılmayacak.
- `null == OWNER_APPROVAL_PENDING -> LOCKED` ilkesi korunacak. Sahip onayı olmayan eşikler tahmin edilerek etkinleştirilmeyecek.

Bu denetim çalışan bir yazılım ürününü değil, şartnameyi ve yapay zekâ ajanlarının yürüttüğü analiz/karar sürecini değerlendirir. Python, veritabanı, backend, broker/API bağlantısı ve otomatik test altyapısının henüz bulunmaması bugünkü denetimde eksiklik puanı değildir. Bunlar gelecekteki yazılım fazı gereksinimleridir.

> **Kanıt notu:** Yedi rapor aynı ana şartnameyi inceleyen AI denetim çıktılarıdır; yedi bağımsız deney veya yedi ayrı doğrulanmış kanıt olarak yorumlanmamalıdır. Raporlar arası tekrar, tek başına doğrulama sayılmaz. Aşağıdaki bulgular ana şartname metni ve gömülü prototip örnekleriyle karşılaştırılarak birleştirilmiştir. Dış piyasa verisi ve gerçekleşmiş performans doğrulaması yapılmış sayılmaz.

## 2. Ortak güçlü yönler — korunacak çekirdek

| Alan | Ortak değerlendirme | Karar |
|---|---|---|
| PIT disiplini | `asof_date` / `available_at` ayrımı ve `available_at <= decision_time` ilkesi doğru bir temel | Koru |
| Güvenlik kilitleri | Canlı işlem ve faz geçişi varsayılanlarının kapalı olması | Koru |
| Kill Switch | Beş durumlu yapı, histerezis fikri ve takvim günüyle otomatik sıfırlamama | Koru; durum geçişlerini ayrıca doğrula |
| Stop monotonluğu | Long stopun aşağı çekilmemesi; risk azaltımının pozisyon küçültmeyle yapılması | Koru |
| AL/SAT ayrımı | Yön skoru ile açık pozisyon çıkış riskinin ayrı motorlar olması | Koru |
| Eksik veri dürüstlüğü | `WAIT`, `UNKNOWN`, `NOT_AVAILABLE`, `RUNTIME_UNVERIFIED`, `OWNER_DECISION_REQUIRED` gibi statüler | Koru |
| Audit yaklaşımı | Kararların izlenebilir ve sonradan denetlenebilir olmasının hedeflenmesi | Koru; prototip ile normatif sözleşmeyi eşitle |
| Otomatik işlem sınırı | Emir tiplerinin öneri/simülasyon sınırında tutulması | Koru |

Güvenlik ve yönetişim felsefesini yıkıp baştan tasarlamak gerekmiyor. Öncelik, mevcut çekirdeğin içindeki çelişkileri ve doğrulama boşluklarını kapatmak.

## 3. Birleşik bulgular — öncelik sırasıyla

### P0 — Kullanım öncesi kapatılması gereken kritik konular

#### P0-01 — ARFEZ yön skorunun %43'lük kısmı için kanonik hesaplama tanımı eksik

**Şartname referansı:** Bölüm 77 Adım 5, Bölüm 78.1–78.4, Bölüm 83.

`W-2026-11-B` ağırlıklarının toplamı 1.00'dır. Ancak Bölüm 78.2–78.4 içinde teknik, temel ve değerleme bileşenleri açıklanırken makro, cross-asset, sektör ve sentiment alt bileşenlerinin aynı açıklıkta girdiden skora dönüşüm kuralları tanımlı değildir. Denetim raporlarının ortak tespitine göre bu, toplam skorun yaklaşık **%43'ünü** etkiler.

**Risk:** Aynı veriyle farklı ajanlar farklı skorlar üretebilir. Ajanların sayısal hesap yapması yasakken bu boşlukların serbest yorumla doldurulması, skorun tekrarlanabilirliğini ortadan kaldırır.

**Gerekli işlem:**
1. Her alt faktör için girdi, kaynak, PIT zamanı, gözlem penceresi ve dönüşüm formülü tanımla.
2. Eksik veri durumunda hangi ağırlığın nasıl ele alınacağını açıkça yaz.
3. Ajanların görevi sayısal puan uydurmak değil, kanıtı ve sınırlı kategorik etiketi sunmak olmalı.
4. Aynı sabit girdi setiyle iki ayrı değerlendirmede aynı skorun üretildiği kâğıt üstü senaryolar hazırla.

**Kabul ölçütü:** Bütün aktif faktörler için tek anlamlı formül/rubrik, veri yokluğu kuralı ve örnek hesap bulunmadan skor motoru yeterli sayılmaz.

#### P0-02 — Slippage maliyetinde birim çelişkisi

**Şartname referansı:** Bölüm 79.1 ve 79.2.

Bölüm 79.1'de slippage `0.0005 × Entry` biçiminde, yani fiyatın 5 baz puanı olarak tanımlanıyor. Bölüm 79.2'de ise `0.0005` sabit USD/pay gibi açıklanıyor. Bunlar aynı maliyet tanımı değildir.

Örnek: 200 USD fiyatlı bir hissede 5 baz puan 0.10 USD/pay eder; sabit 0.0005 USD/pay ile arasında 200 kat fark vardır.

**Gerekli işlem:** Tek birim standardı seçilmeli. Oransal yaklaşım korunacaksa `SLIPPAGE_RATE = 0.0005` ve `slippage_usd_per_share = SLIPPAGE_RATE × reference_price` biçiminde her bölümde aynı tanım kullanılmalı. Spread, komisyon ve round-trip maliyetin tek/çift uygulanma noktaları ayrıca örnekle gösterilmeli.

**Kabul ölçütü:** 10, 100 ve 200 USD örnek fiyatlarında maliyetin doğrusal ölçeklendiği ve `Q_planned` / `Q_gap` içinde çift düşülmediği doğrulanmalı.

#### P0-03 — Skor sınıfı ile AL yönü arasında açık karar kapısı eksik

**Şartname referansı:** Bölüm 76.3 ve 78.5.

`class_probability` için mevcut WAIT kontrolü en yüksek sınıf olasılığına bakıyor: `max(P_BULLISH, P_BEARISH, P_NEUTRAL) < 65 -> WAIT`. Bu, en yüksek olasılığın hangi sınıfa ait olduğunu tek başına AL yönü için doğrulamıyor. Örneğin en yüksek sınıf BEARISH iken olasılık eşiğinin geçilmesi, ayrıca yön-uyumlu AL kapısı yoksa yanlış yorumlanabilir.

**Gerekli işlem:** Genel kalibrasyon yeterliliği ile BUY_CANDIDATE yön şartı ayrılmalı. BUY_CANDIDATE için seçilen sınıfın BULLISH olması ve gerekli yön/getiri eşiklerinin sağlanması açıkça şart koşulmalı. BEARISH veya NEUTRAL yüksek olasılığı, sırf sınıf güveni yüksek diye AL onayı sayılmamalı.

**Kabul ölçütü:** BULLISH/BEARISH/NEUTRAL olasılık kombinasyonlarını kapsayan karar tablosunda hiçbir bearish-dominant senaryo BUY_CANDIDATE üretmemeli.

#### P0-04 — Tek doğruluk kaynağı (SSOT) ile taslak/onay katmanları arasında çözülmemiş ayrışma

**Şartname referansı:** Bölüm 74, 76, EK-F, EK-G, EK-J, EK-M, EK-O.

Ana metin ve EK-F'nin aktif kuralları ile REV-E/AK taslak önerileri aynı dokümanda bulunuyor. `null == LOCKED` ilkesi doğru; ancak aktif kural, taslak öneri, eski sürüm ve prototip davranışının sınırları her yerde tek anlamlı değil. ODR kararları ve bazı eşikler açık durumda.

**Gerekli işlem:**
1. Her parametreye tek statü ver: `ACTIVE`, `OWNER_DECISION_REQUIRED`, `SUPERSEDED`, `RUNTIME_UNVERIFIED`.
2. ODR kararlarını yalnızca yetkili proje sahibi/Risk Komitesi onayıyla kapat.
3. Onaylanan kuralı tek aktif ana metne ve EK-F'ye işle; eski metni tarihsel arşive taşı veya açıkça pasif işaretle.
4. Aynı parametrenin farklı değerlerinin kaldığı çapraz referans tablosu oluştur.

**Önemli:** Raporlarda önerilen 0.35, 6.0σ, 0.005, 20 gözlem, 0.65 LCB95 gibi sayılar otomatik onaylanmış değildir. Bunlar teklif niteliğindedir.

#### P0-05 — Gömülü prototipte eksik veriyi sahte varsayılanlarla doldurma ve aksiyon önceliği riski

**Şartname referansı:** EK-G.3, EK-G.4a ve EK-G.4c.

Gömülü örneklerde eksik veri için `target_price × 1.15`, `median_spread = 0.015`, `ADV = 50,000,000`, `beta_rs = 0.01`, `VIX = 18` gibi varsayılanlar; ayrıca `confidence_score = 100 - 0.5 × exit_risk` benzeri henüz kanonikleşmemiş sabit/formüller işaretlenmiştir. SAT aksiyon sıralamasında da kritik EXIT/sert TRIM tetikleyicilerinin diğer koşullarla hangi öncelikte ele alınacağı netleştirilmelidir.

**Risk:** Eksik veri gerçekmiş gibi tamamlanabilir; güçlü çıkış riski yanlış güven puanı üretebilir; prototip ileride doğrudan uygulanırsa aksiyon önceliği beklenmedik sonuç verebilir.

**Gerekli işlem:**
- Onaylanmamış fallback sayıları kaldır; gerekli veri yoksa `DATA_MISSING` / `WAIT` üret.
- Aksiyon öncelik tablosunu tekleştir: hard stop, zorunlu EXIT, cooldown istisnası, TRIM ve WATCH sırası açıkça yazılmalı.
- `confidence_score` formülü ya kaldırılmalı ya da yönü/kalibrasyonu kanıtlanmış ayrı bir tanıma bağlanmalı.
- Bu kod bloklarının `SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED` statüsü korunmalı; çalışan yazılım kanıtı gibi sunulmamalı.

#### P0-06 — Finansal analiz ve değerleme metodolojisi sektörler için yeterince ayrıştırılmamış

**Şartname referansı:** Bölüm 78.3 ve 78.4.

Standart `FCFF`, `EV/EBITDA`, `Net Debt/EBITDA`, brüt marj ve klasik DCF her sektör için uygun değildir. Banka, sigorta ve GYO/REIT şirketlerinde sektör özel yöntemleri gerekir. EV→Equity köprüsünde yalnızca toplam borç ve nakit kullanılması; imtiyazlı hisse, azınlık payı, kira yükümlülüğü, emeklilik açığı ve seyreltilmiş hisse sayısı gibi kalemleri dışarıda bırakabilir.

**Gerekli işlem:**
- Banka/finans: P/TBV, ROTCE/ROE, CET1 ve kredi kalitesi gibi uygun metrikler.
- Sigorta: Combined Ratio, rezerv yeterliliği, P/BV ve ROE.
- GYO: FFO/AFFO, P/FFO ve borç/EBITDAre gibi uygun metrikler.
- DCF için WACC bileşenleri, terminal büyüme sınırı, terminal değer payı, Bear/Base/Bull senaryoları ve duyarlılık tablosu tanımlanmalı.
- EV→Equity köprüsünde kıdemli haklar ve seyrelme tutarlı biçimde ele alınmalı.
- Negatif EPS/FCF ve yüksek büyüme istisnasında nakit pisti, borç ve seyreltme kontrolleri bulunmalı.

**Kabul ölçütü:** En az bir banka, bir sigorta, bir GYO ve bir standart sanayi/yazılım şirketi için ayrı yöntem seçimi ve örnek hesap.

#### P0-07 — Ajan mimarisi, görev tanımları ve bağımsız doğrulama aynı sürüme bağlı değil

**Şartname referansı:** Üst bölüm, Bölüm 76.6, 76.12, 87.2, EK-K ve ajan prompt dosyaları.

Ana çalışma modeli tek yetkili sentez ajanı Google/Gemini olarak tanımlanırken, bazı bölümlerde Kimi/Gemini/DeepSeek/Claude görev ve bütçe dağılımı korunuyor. Önceki çoklu ajan düzeniyle güncel tek ajan düzeni aynı anda aktifmiş gibi okunabiliyor. Tek ajanlı modelde üretici ile bağımsız doğrulayıcı ayrımı da güvence altına alınmamış.

**Gerekli işlem:**
1. Güncel modelin tek ajan mı, çoklu ajan mı, yoksa hibrit mi olduğunu tek kararla belirle.
2. Kritik analizlerde üretici ile doğrulayıcı farklı olmalı.
3. İlk analiz ve red-team/denetim mümkün olduğunca kör yürütülmeli; denetçi ilk ajanın yön kararını görmeden kanıt üretmeli.
4. Ajan bütçesi varsa bütçe daralırken eleştirel denetim ve nicel doğrulama en son kesilecek görevler olmalı.
5. Prompt ve rol belgeleri ana şartname sürümüyle eşleştirilmeli.
6. Ajanların birbirini onaylaması bağımsız doğrulama sayılmamalı.

**Önerilen işletim modeli:** Birincil araştırma/sentez ajanı + bağımsız red-team/hesap doğrulayıcı + nihai hakem. Bu roller tek bir modelin kendi çıktısını kendi onaylamasıyla karşılanmış sayılmaz.

#### P0-08 — Stop ve gap-stres kurallarının aşama ve referans fiyat tanımı netleştirilmeli

**Şartname referansı:** Bölüm 74 İlke 8, 79.1, 79.2 ve 79A.1.

Bölüm 79.1 asimetrik modda ilk stop seçimi için `min(Stop_ATR, Stop_struct)`, klasik modda `max()` tanımlarken; açık pozisyon stopunun ratchet/güncelleme aşamasında `max(Stop_AL, CE, PF, Stop_struct)` ve monotonluk ilkesi geçerlidir. Bunlar farklı aşamalar için tasarlanmış olabilir; bu nedenle doğrudan tek bir çelişki diye kapatılmamalı. Ancak **ilk stop seçimi**, **aktif stop güncellemesi** ve **long stopun aşağı çekilmesini önleyen ratchet** ayrı ayrı tanımlanmalı.

Gap stresinde `Exit_stress = min(Stop_active, Entry × (1 - |Gap_99|))` formülünün hangi fiyat bazlı gap dağılımını temsil ettiği ve stop fiyatının ötesindeki gap-through dolumun nasıl modellendiği açık değildir.

**Gerekli işlem:**
- Stop aşamalarını durum diyagramı ve sayısal long-pozisyon örnekleriyle ayır.
- Gap'in önceki kapanış, giriş fiyatı veya stop fiyatından hangisine göre ölçüldüğünü belirle.
- Stop seviyesinin altında açılışta varsayılan gerçekleşme fiyatını ve likidite/olay günlerini açıkça modelle.
- Bu bölüm netleşmeden stop/gap formülünü sessizce değiştirme.

#### P0-09 — Şema alanları ve audit prototipi ile kanonik sözleşme arasında uyumsuzluk

**Şartname referansı:** Bölüm 77A, 80A, EK-F, EK-G, EK-J.

Raporlarda aynı nesneler için farklı alan sayıları tespit edilmiştir: `PositionState` için 24/33/36; `SatDecision` için 23/29/31; `SatAuditEvent` için prototipte 5 alan ile kanonik 34 alan. Bu alan sayıları tek başına bütün uyumsuzluğu kanıtlamaz; ancak hangi şemanın otorite olduğu belirsizliğini gösterir.

**Gerekli işlem:** Kanonik şema sözleşmesi tek yerde tanımlanmalı; ana metin, EK-F, EK-G ve EK-J aynı alan adları/tipleri/zorunluluklarıyla hizalanmalı. Prototipin eksik alan üretmesi PASS gibi değerlendirilmemeli.

#### P0-10 — İstatistiksel kabul kriterleri ve gap-risk doğrulaması yeniden hesaplanmalı

**Şartname referansı:** Bölüm 76.1 ve 81.5.

Denetimlerden biri 12 aylık OOS döneminde Sharpe, t-istatistiği ve güven aralığı eşiklerinin birlikte sağlanmasının istatistiksel açıdan tutarsız veya aşırı zor olabileceğini belirtmiştir. Bu iddia örneklem bağımsızlığı, otokorelasyon, etkin gözlem sayısı ve kullanılan test tanımına bağlıdır; bu nedenle doğrudan hüküm değil, zorunlu yeniden hesaplama maddesidir.

**Gerekli işlem:**
- Sharpe/t-stat/CI koşullarını aynı örneklem varsayımları altında birlikte türet.
- Etkin örneklem büyüklüğünü, örtüşen tahmin ufuklarını ve tarih bazlı kümelenmeyi dikkate al.
- Backtest içinde Kill Switch ve işlem maliyetlerinin nasıl simüle edildiğini açıkça belirt.
- Rastgele/sıfır alfa senaryolarında yanlış kabul oranını kağıt üstü Monte Carlo tasarımıyla değerlendir.

### P1 — Yüksek öncelikli iyileştirmeler

1. **Rejim tanımı:** Bölüm 77 Adım 4'ün tarihsel/SUPERSEDED bölümlere atıf yapması yerine RISK_ON, NEUTRAL, TRANSITION, RISK_OFF, HIGH_VOLATILITY ve CRISIS_STRESS için aktif girdiler, eşikler, teyit ve minimum kalış kuralları tek yerde tanımlanmalı.
2. **Data Sanity Guard:** ODR-07/08 kapsamındaki onaysız eşikler kilitli kalmalı. Split/özel temettü ön filtresi, MAD ve günlük sıçrama kontrolü tek aktif normda birleştirilmeli. Eksik veri ile bozuk/çelişkili veri ayrılmalı.
3. **Kaynak mutabakatı:** Kaynak önceliği yalnızca isim sıralaması olmamalı; veri türüne göre birincil kaynak, zaman damgası, fark toleransı ve çözülemeyen çelişkide WAIT kuralı tanımlanmalı.
4. **Kurumsal aksiyonlar:** Split/temettü sonrası yalnızca geçmiş fiyat serisi değil, açık pozisyonun stop, hedef, maliyet ve yüksek-su işareti de tutarlı ölçeklenmeli. Ticker değişimi, birleşme, spin-off, rights issue ve iflas olayları için ajan kontrol listesi eklenmeli.
5. **Finansal kalite:** Accruals, nakit dönüşümü, DSO/DIO/DPO, non-GAAP/GAAP mutabakatı, restatement ve SBC sonrası seyrelme kontrolü eklenmeli. Önerilen eşikler kanıtlanmadan sabitlenmemeli.
6. **Borç ve likidite:** Borç vade duvarı, faiz karşılama, değişken faiz, kur riski, nakit pisti ve refinansman stresleri analiz şablonuna alınmalı.
7. **Tahmin kalibrasyonu:** P10–P90 gerçek coverage, pinball loss, etkin örneklem ve rejim bazlı minimum örnek sayısı izlenmeli. Sadece 200 tahmin sayısı yeterlilik kanıtı değildir.
8. **Beklenen değer:** P50 tek başına karar kapısı olmamalı. P10/P50/P90 dağılımı, işlem maliyeti ve olasılık ağırlıklı net EV birlikte gösterilmeli. Önerilen ağırlıklar kalibre edilmeden normatif yapılmamalı.
9. **Skor bantları:** Sürekli 0–100 skor için 25–26 gibi tamsayı aralıkları yerine boşluksuz, çakışmasız aralıklar tanımlanmalı. Açık pozisyon ve yüksek skor durumunun HOLD etiketi açık olmalı.
10. **Portföy risk yoğunlaşması:** Korelasyon yanında ortak tema/faktör maruziyeti ve kriz dönemindeki korelasyon kayması gösterilmeli.
11. **Yavaş erime riski:** Günlük eşikler tek tek aşılmadan birkaç gün içinde biriken kaybın nasıl ele alınacağı incelenmeli. Yeni Kill Switch eşikleri öneri olarak kalmalı; tarihsel/kağıt üstü doğrulama olmadan aktifleşmemeli.
12. **Performans atfı:** Net/brüt getiri, slippage, spread, işlem maliyeti, sektör ve faktör katkıları ayrıştırılmalı.
13. **Önceki analiz farkı:** Aynı sembolün yeni analizinde skor, varsayım, kaynak ve karar değişiklikleri gerekçesiyle raporlanmalı.
14. **Hata sonrası değerlendirme:** WAIT/QUARANTINE/EXIT kararları için sonradan FP/FN/TP değerlendirme şablonu hazırlanmalı; gerçekleşmiş sonuçlar olmadan performans iddiası yapılmamalı.

## 4. Raporlar arasındaki farklılıklar ve yanlış kabul edilmemesi gereken öneriler

Aşağıdaki konularda denetim raporları aynı ağırlıkta veya aynı yönde konuşmuyor. Bunlar otomatik olarak aktif kurala dönüştürülmemelidir.

| Konu | Sentez kararı |
|---|---|
| Stop `min()` / `max()` | İlk stop seçimi ile açık pozisyon ratchet'i farklı aşamalar olabilir. Aşamaları netleştir; tek cümleyle “formül hatası” deme. |
| Gap stres formülü | Referans fiyat ve gap tanımı eksik/yoruma açık. Sayısal senaryoyla yeniden türet; hemen değiştirme. |
| `S_Valuation` kapalı | SAT motorundaki `S_Valuation` alt motoru ile AL yön skorundaki `S_val` aynı alan değildir. Faz-1 feature flag'inin AL değerleme skorunu da kapattığı varsayılmamalı. |
| ODR eşikleri | Önerilen sayılar taslaktır; sahip/Risk Komitesi kararı olmadan etkinleştirme. |
| Options ağırlığını artırma | %2'den %5'e çıkarma gibi öneriler performans kanıtı olmadan kabul edilmemeli. |
| DCF TV/EV, accruals, cash runway eşikleri | Raporlarda önerilen eşikler hipotezdir; sektör ve tarihsel örneklemle kalibre edilmeden kanonik sayı yapılmamalı. |
| Ajan sayısı | Yedi ajanı her analizde zorunlu çalıştırmak şart değil. Ancak kritik kararlarda bağımsız üretici-doğrulayıcı ayrımı zorunlu olmalı. |
| Yazılım test altyapısı | Bugünkü denetimde puan dışıdır. EK-O senaryoları şimdilik ajanların uygulayacağı analitik sınavlara çevrilebilir. |

## 5. Uygulama yol haritası

### Faz 0 — Güvenlik ve kapsam kilidi
- Canlı işlem ve otomatik emir kilitlerini kapalı tut.
- Bütün bulguları `CONFIRMED_IN_SPEC`, `NEEDS_RECALCULATION`, `PROPOSAL_ONLY`, `RUNTIME_UNVERIFIED` olarak etiketle.
- Onay bekleyen hiçbir null parametreyi doldurma.
- Ana şartnameyi değiştirmeden önce çelişki envanterini çıkar.

### Faz 1 — Kanonik şartnameyi düzelt
- P0-01 ile P0-10'u bölüm referansları ve kabul ölçütleriyle ele al.
- Aktif kural/taslak/tarihsel/prototip ayrımını tekleştir.
- Formüller için birim, örnek girdi, ara adım ve beklenen sonuç ekle.
- AL ve SAT skorlarının adlandırmasını netleştir.

### Faz 2 — Finansal ve risk analitiği
- Sektör adaptörleri, DCF/WACC, EV→Equity, finansal kalite ve borç/refinansman şablonları.
- Rejim ve veri-kaynak mutabakat kuralları.
- Gap/stop ve istatistiksel kabul kriterlerinin yeniden türetilmesi.

### Faz 3 — Ajan denetim protokolü
- Üretici, bağımsız doğrulayıcı ve nihai hakem rolleri.
- Kör red-team kontrolü ve iddia-kaynak-zaman damgası kanıt defteri.
- Sayısal sonuçlarda formül, birim, ara adım ve bağımsız ikinci kontrol.
- Çözülemeyen uyuşmazlıkta `CALCULATION_MISMATCH` / `SOURCE_CONFLICT` / `WAIT`.

### Faz 4 — 40 senaryoluk analitik sınav
EK-O'daki 40 senaryo, bugünkü çalışma düzenine uygun olarak ajanların cevaplaması gereken sabit test vakalarına dönüştürülmeli. Her testte:
- Girdi ve kaynaklar,
- PIT zamanı,
- beklenen doğru davranış,
- yasak davranış,
- geçme/kalma ölçütü,
- hata durumunda karar kilidi
önceden yazılmalı.

Örnek sınav başlıkları: yanlış fiyat, split glitch, geçmişe sızan finansal veri, negatif EPS/FCF, yanlış sınıf olasılığı, stop gevşetme, kaynak çatışması, sahte URL/kanıt, eksik ADV, negatif EV, terminal büyüme WACC'ı aşması, kriz rejiminde korelasyon artışı ve çelişkili AL/SAT sinyali.

## 6. Go / No-Go kontrol listesi

Aşağıdakilerin tamamı kanıtlanmadan sistemin profesyonel karar desteği olarak onaylanmaması önerilir:

- [ ] Aktif ARFEZ skorunun bütün faktörleri deterministik veya önceden tanımlı rubrikle hesaplanıyor.
- [ ] Slippage, spread, komisyon ve round-trip maliyet tanımları tek birim standardında.
- [ ] BUY_CANDIDATE için BULLISH sınıf yönü ayrıca zorunlu.
- [ ] SSOT, ODR ve null kilitleri tek anlamlı; taslak eşikler aktif kurallardan ayrılmış.
- [ ] Gömülü prototiplerde sahte veri fallback'i yok; aksiyon önceliği ve cooldown kuralları açık.
- [ ] Finansal sektörler için uygun değerleme metotları ve tam EV→Equity köprüsü mevcut.
- [ ] İlk stop, aktif stop ratchet'i ve gap-through gerçekleşme modeli ayrı tanımlı.
- [ ] PositionState / SatDecision / SatAuditEvent kanonik şemaları tek.
- [ ] Tek/çoklu ajan rolü, bağımsız doğrulayıcı ve red-team protokolü tek sürümde.
- [ ] OOS/Sharpe/t-stat/CI kabul kapıları istatistiksel olarak birlikte tutarlı.
- [ ] Rejim, kaynak mutabakatı ve Data Sanity Guard aktif metinde tek anlamlı.
- [ ] 40 analitik senaryo beklenen cevaplarla tamamlanmış ve ajanlarca geçmiş.
- [ ] Canlı işlem kilitleri kapalı kalırken bütün yukarıdaki kontrollerin dokümantasyon ve analitik kanıtı kayıt altına alınmış.

## 7. Sonuç

ARFEZ AI'ın temel mimarisini çöpe atmak gerekmiyor. PIT disiplini, güvenlik kilitleri, AL/SAT ayrımı, stop monotonluğu, Kill Switch yaklaşımı ve dürüst statü etiketleri korunmalı.

Ancak mevcut durumda **“dokümanda yazıyor” ile “tek anlamlı, doğru ve bağımsız biçimde doğrulanmış” aynı şey değil.** En kritik iş, yeni özellik eklemekten önce mevcut kuralların hesaplanabilir, birim açısından tutarlı, birbirleriyle uyumlu ve ajanlar tarafından denetlenebilir hâle getirilmesidir.

**Nihai karar: REVİZYON GEREKLİ.**  
Bu rapor yeni eşikleri onaylamaz, canlı işlem izni vermez ve yazılımın çalıştığını iddia etmez.

---
