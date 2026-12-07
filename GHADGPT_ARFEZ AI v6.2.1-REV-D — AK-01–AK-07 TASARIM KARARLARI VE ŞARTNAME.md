# ARFEZ AI v6.2.1-REV-D --- AK-01--AK-07 Tasarım Karar Raporu

**Tarih:** 7 Aralık 2026\
**Kapsam:** REV-D açık konularının tasarım/karar değerlendirmesi\
**Çalışma türü:** Araştırma ve tasarım kararı; kodlama veya GitHub
değişikliği değildir.

> **Önemli:** Bu rapor bir tasarım önerisidir. Mevcut uygulamanın
> çalıştığını, testlerin geçtiğini veya canlı broker/SEC verileriyle
> mutabakat yapıldığını göstermez. İncelenen denetim envanterinde Python
> modülleri ve CI testlerinin henüz mevcut olmadığı; EK-G örneklerinin
> prototip kod olarak doğrulanmadığı belirtilmiştir.

## 1. Yönetici özeti

  -------------------------------------------------------------------------------------------
  Konu                                Önerilen durum                  Karar özeti
  ----------------------------------- ------------------------------- -----------------------
  AK-01 --- Live execution            `OWNER_APPROVAL_REQUIRED`       Statik kilit + imzalı,
  authorization                                                       çoklu onaylı çalışma
                                                                      zamanı yetkilendirmesi

  AK-02 --- PaperTradingGate          `RUNTIME_VALIDATION_REQUIRED`   Exit risk skorundan
                                                                      türetilmeyen, sonuç
                                                                      temelli kalite ölçümü

  AK-03 --- Crowding                  `RECOMMENDED`                   Bağımsız özellik
                                                                      bayrağı; Phase 1'de
                                                                      katkı sıfır

  AK-04 --- TRIM_25 cooldown          `OWNER_APPROVAL_REQUIRED`       1 NYSE iş günü; daha
                                                                      ciddi risk azaltımını
                                                                      asla engellemez

  AK-05 ---                           `OWNER_APPROVAL_REQUIRED`       Üç kanonik sürümlü
  Şema/histerezis/PYRAMID_CANDIDATE                                   şema; ±3 histerezis;
                                                                      piramitleme kapalı

  AK-06 --- Universe/SEC/portföy      `EXTERNAL_DATA_REQUIRED`        Kimlik, ADS oranı, PIT
  mutabakatı                                                          ve broker verisi
                                                                      doğrulanmadan karar
                                                                      verilmez

  AK-07 --- Data Sanity Guard         `RUNTIME_VALIDATION_REQUIRED`   Anomali karantinaya
                                                                      alınır; şüpheli fiyat
                                                                      otomatik satış üretmez
  -------------------------------------------------------------------------------------------

### Korunacak güvenlik kilitleri

Aşağıdaki değerler bu değerlendirme boyunca değiştirilemez ve kapalı
kalmalıdır:

``` yaml
LIVE_EXECUTION_ALLOWED: false
AUTO_EXECUTE_DEFAULT: false
PHASE_1_CORE_ONLY: true
ENABLE_ASYMMETRIC_TPSL: false
ENABLE_CAPITAL_ROTATION: false
ENABLE_S_VOLUME_INST: false
ENABLE_S_VALUATION: false
```

Hiçbir öneri canlı işlem yürütmesini, otomatik yürütmeyi, sermaye
rotasyonunu, asimetrik TP/SL'yi, S-Volume/Institutional veya S-Valuation
özelliklerini etkinleştirmez.

## 2. AK-01 --- Live execution authorization

**Önerilen durum:** `OWNER_APPROVAL_REQUIRED`

### Karar

Statik yapılandırma kilidi ile ayrı bir çalışma zamanı yetkilendirme
servisi birlikte kullanılmalıdır:

1.  `LIVE_EXECUTION_ALLOWED=false` statik bir hard-deny kuralıdır.
2.  Çalışma zamanı yetkilendirmesi bu statik kilidi geçersiz kılamaz.
3.  Yetkilendirme servisi, Risk Committee onayını imzalı kanıt üzerinden
    doğrular.
4.  Dağıtık doğrulayıcılar için Ed25519 tercih edilir. Merkezi ve
    güvenilir tek bir servis mimarisinde HMAC-SHA256 alternatif
    olabilir; ancak HMAC ortak sır kullandığı için tek başına inkâr
    edilemezlik sağlamaz.
5.  En az 3 bağımsız komite anahtarından 2'sinin onayı aranır (2-of-3
    quorum).
6.  İmza; ortamı, hesabı, sembolü, kapsamı, limitleri, config hash'i,
    release ID'yi, geçerlilik süresini ve nonce'u bağlamalıdır.
7.  TTL, tek kullanımlık nonce, replay koruması, key ID, anahtar
    rotasyonu ve iptal mekanizması bulunmalıdır.
8.  Canlı yürütme için ayrıca sahip onayı ve statik dağıtım
    yapılandırmasının kontrollü biçimde değiştirilmesi gerekir. Otomatik
    aktivasyon yapılmaz.

### Kriptografik dayanak

-   Ed25519, doğrulayıcıların yalnızca açık anahtarla imza doğrulamasına
    olanak verir; RFC 8032 referans alınmalıdır.
-   HMAC, paylaşılan gizli anahtarla mesaj doğrulaması sağlar; RFC
    2104'e göre ortak sır güvenli tutulmalı ve uygun biçimde
    yenilenmelidir. HMAC tek başına non-repudiation sağlamaz.
-   Anahtar türetme gerekiyorsa HKDF için RFC 5869 dikkate alınabilir.

### Değişiklik yapılacak REV-D alanları

-   `76.11.0`
-   `76.12`
-   `85.1`
-   `EK-F`
-   `EK-G.4b`

## 3. AK-02 --- PaperTradingGate

**Önerilen durum:** `RUNTIME_VALIDATION_REQUIRED`

### Mevcut formüle ilişkin değerlendirme

`quality = 1 - Exit_Risk_Score / 200` yaklaşımı kavramsal olarak uygun
değildir. `Exit_Risk_Score` gerçekleşmiş işlem kalitesini ölçmez. Riskin
doğru tanınması nedeniyle verilen geçerli TRIM/EXIT kararı bu formülle
haksız biçimde cezalandırılabilir.

### Önerilen kalite bileşimi

Bütün bileşenler `[0,1]` aralığında normalize edilmelidir:

``` text
Q = 0.30*PCR + 0.25*WFR + 0.20*PIT + 0.15*EXE + 0.10*RCO
```

-   **PCR --- Profit Capture Ratio:** Olgunlaşmış ve kapanmış
    pozisyonlarda kâr yakalama oranı.
-   **WFR --- Whipsaw-Free Rate:** Önceden sabitlenmiş ölçüm ufkunda
    yanlış trim/tersine dönüş oranını dikkate alan whipsaw'sız karar
    oranı. Örnek sabit ufuk: 5 NYSE işlem seansı; ATR tabanlı dönüş
    tanımı önceden belirlenmelidir.
-   **PIT --- Point-in-Time integrity:** Verinin karar anında mevcut,
    geçerli ve zaman bakımından doğru olma niteliği. Önemli PIT
    ihlalleri küçük bir puan kesintisi değil, hard-gate başarısızlığı
    olmalıdır.
-   **EXE --- Execution quality:** Gerçekleşen kayma/maliyetlerin
    önceden tanımlanmış maliyet bütçesine göre kalitesi.
-   **RCO --- Realized Counterfactual Outcome:** Karar sonucunun sabit
    ufukta "hold" karşı-olgusuna göre, başlangıç risk bütçesine
    normalize edilmiş sonucu.

### Örneklem ve kabul eşiği

-   Ön değerlendirme için en az **50 olgunlaşmış, benzersiz SAT
    sinyali**.
-   Hedef değerlendirme örneklemi **75** sinyal.
-   Değerlendirme penceresi en fazla **100** sinyal olabilir; bu, tüm
    olayların saklanmasına yönelik kalıcı bir kayıt sınırı değildir.
-   Bütün olaylar kalıcı olarak saklanmalıdır; 100 yalnızca kayan
    değerlendirme penceresidir.
-   Önerilen eşik: `avg_quality >= 0.70`.
-   Ortalama kaliteye ek olarak block-bootstrap ile %95 güven
    aralığı/lower-bound değerlendirmesi yapılmalıdır. 100 örnek tek
    başına istatistiksel anlamlılık garantisi değildir.
-   Eksik, henüz olgunlaşmamış veya sonuç verisi bulunmayan sinyal
    kalite örneklemine dahil edilmemelidir.
-   Örneklem yetersizse Gate kapalı kalmalıdır.

### Değişiklik yapılacak REV-D alanları

-   `85.1`
-   `EK-G.4b`
-   `EK-G.4c`
-   `EK-F rollout_gates`
-   `audit_trail_sat`

Backtest sonuçlarında çoklu deneme ve aşırı uyum riski ayrıca dikkate
alınmalıdır. Deflated Sharpe Ratio ve Probability of Backtest
Overfitting çalışmaları bu risklerin değerlendirilmesi için ilgili
kaynaklardır.

## 4. AK-03 --- Crowding

**Önerilen durum:** `RECOMMENDED`

### Karar

-   `78A.8`, Crowding_Score'un S_Volume/Inst girdisi olmasına izin
    verir; tek başına EXIT üretmesine izin vermez.
-   `EK-G.3` prototipinde aşağıdaki örnek formül görülmektedir:

``` text
S_Volume,new = S_Volume,base + 10*clip(Crowding_Score, 0, 1)
```

-   Ancak katsayı EK-F'de kanonik parametre olarak tanımlı değildir.
-   Belgelenen regresyon testi uyuşmazlığı: beklenen `19.52`,
    gerçekleşen `20.31`, fark `0.79`. Test fixture'ı çalıştırılmadan
    farkın kesin kaynağı ilan edilmemelidir; yeni ek terim olası
    açıklamadır.

### Önerilen kontrol

Yeni ve bağımsız bir özellik bayrağı tanımlanmalıdır:

``` yaml
ENABLE_CROWDING_SCORE: false
```

Bu bayrak `ENABLE_ASYMMETRIC_TPSL` ile eşleştirilmemelidir.

-   Phase 1'de `PHASE_1_CORE_ONLY=true` ve `ENABLE_S_VOLUME_INST=false`
    olduğundan Crowding katkısı sıfır olmalıdır.
-   Gelecekte Phase 2'de ancak `ENABLE_S_VOLUME_INST=true` ve Crowding
    ayrıca onaylanıp kalibre edilirse etkinleştirilebilir.
-   Katsayı ve sınırlar EK-F parametre sözleşmesinde tanımlanmalıdır.
-   Crowding hiçbir koşulda tek başına EXIT kararı üretmemelidir.
-   Özellik kapalıyken eski çıktılar değişmemeli; bunun için ayrı
    regresyon testi bulunmalıdır.

### Değişiklik yapılacak REV-D alanları

-   `76.11.0`
-   `78A.8`
-   `EK-F`
-   `EK-G.3`
-   `EK-G.5`

## 5. AK-04 --- TRIM_25 cooldown

**Önerilen durum:** `OWNER_APPROVAL_REQUIRED`

### Karar

REV-D'deki kanonik değer `TRIM_25_COOLDOWN_DAYS=1` olarak korunmalıdır.
Daha eski taslaklardaki 5 günlük değer esas alınmamalıdır.

Öneri: cooldown **1 NYSE iş günü** olmalıdır; takvim günü olarak
yorumlanmamalıdır.

Cooldown yalnızca aynı `TRIM_25` aksiyonunun tekrarını sınırlamalıdır.
Aşağıdakileri hiçbir zaman engellememelidir:

-   `TRIM_50` veya `TRIM_75` seviyesine yükseltme,
-   EXIT eşiği,
-   hard-stop,
-   Kill Switch `LATCHED`,
-   tezin/pozisyon gerekçesinin çökmesi.

İlk sürümde rejime özel cooldown önerilmez. Önce rejim bazında whipsaw
kanıtı toplanmalıdır. İş günü hesabında resmi NYSE takvimi
kullanılmalıdır.

### Değişiklik yapılacak REV-D alanları

-   `76.11.4`
-   `77A` Step 8
-   `80A.2`
-   `80A.3`
-   `EK-F`
-   `EK-G.2`
-   `EK-G.5`
-   `85.1`

## 6. AK-05 --- Şema, histerezis ve PYRAMID_CANDIDATE

**Önerilen durum:** `OWNER_APPROVAL_REQUIRED`

### Şema alan sayıları

İncelenen bölümlerde bildirilen alan sayıları:

  Nesne/bölüm                   Alan sayısı
  --------------------------- -------------
  `80A.1` PositionState                  33
  `EK-G.2` SQLite positions              24
  `77A` SAT JSON/API output              29
  `EK-G.3` SatDecision                   23
  `EK-F` audit_trail_sat                 34
  `EK-G.4c` audit prototype               5

Bunlar farklı semantik nesnelerdir; alan sayılarının aynı olması
beklenmemelidir.

### Üç kanonik sürümlü şema

1.  **`PositionState`** --- `80A.1` içindeki 33 alanlık kanonik temel
    alınmalıdır. Kalıcı histerezis alanları olarak
    `last_exit_risk_score` ve `active_score_band` eklenmeli; gerekirse
    band zaman damgası/son sinyal bilgisi de tutulmalıdır.
2.  **`SatDecision`** --- `77A` içindeki 29 alanlık dış sözleşme kanonik
    olmalıdır. `EK-G.3` içindeki 23 alan bu sözleşmeye eşlenmelidir.
3.  **`SatAuditEvent`** --- `EK-F` içindeki 34 alanlık audit sözleşmesi
    kanonik olmalıdır. `EK-G.4c` içindeki 5 alan bunun yerine geçemez.

### Histerezis

-   Eşik bandına giriş, tanımlı eşikte gerçekleşir.
-   Banttan çıkış, skor giriş eşiğinin en az 3 puan altına düştüğünde
    gerçekleşir (±3 histerezis).
-   Yukarı yönlü risk/aksiyon yükseltmesi anında yapılmalıdır.
-   EXIT ve hard-stop hiçbir zaman histerezis nedeniyle
    geciktirilmemelidir.

### PYRAMID_CANDIDATE

`PYRAMID_CANDIDATE` ayrı bir bilgilendirici etiket olarak korunmalıdır:

``` yaml
ENABLE_PYRAMIDING: false
```

Coordinator aksiyonu `HOLD`/işlem yok olmalıdır. `BUY_CANDIDATE` olarak
eşlenmemelidir; bu eşleme yanlışlıkla yeni pozisyon açılmasına veya
pozisyon büyütülmesine yol açabilir. Bu öneri, REV-D'deki "çözülene
kadar BUY_CANDIDATE gibi ele al" şeklindeki belirsiz notun yerine geçer.

### Effective RR

Açık pozisyonlarda tek bir değişken yerine aşağıdakiler
ayrıştırılmalıdır:

-   `entry_effective_rr_net` --- giriş anındaki, değişmez değer.
-   `remaining_effective_rr_net` --- mevcut kalan pozisyon için güncel
    değer.
-   İlgili hesaplama zaman damgası.

### Prototip sabitleri

Aşağıdaki gibi prototiplerde görülen sabitler EK-F parametre
sözleşmesine taşınmalı; birim, aralık, bayrak ve anlamları açıkça
tanımlanmalıdır:

-   `0.999`
-   `1.15`
-   `0.015`
-   `50_000_000`
-   `100.0 - exit_risk*0.5`

### Değişiklik yapılacak REV-D alanları

-   `77` Step 13
-   `77A`
-   `80A.1`
-   `80A.2`
-   `79.2`
-   `EK-F`
-   `EK-G.2`
-   `EK-G.3`
-   `EK-G.4c`

## 7. AK-06 --- Universe, SEC ve portföy mutabakatı

**Önerilen durum:** `EXTERNAL_DATA_REQUIRED`

### Universe filtreleri

Mevcut filtreler korunmalıdır:

-   40--60 hisse,
-   minimum fiyat `$5`,
-   minimum ADV `$20m`,
-   252 günlük geçmiş,
-   point-in-time (PIT) geçerliliği.

NWR/watchlist ayrı tutulmalıdır. Fiyatı `$5` altına düşen sembol ana
universe'e veya otomatik BUY uygunluğuna dahil edilmemelidir; ancak
mevcut bir pozisyon yalnızca fiyat `$5` altına düştü diye zorunlu satışa
tabi tutulmamalıdır.

41/42/45/46 sembol farkı, tarihli ve sürümlenmiş sembol snapshot'ları
olmadan çözülemez.

### SEC doğrulama prosedürü

Her sembol için aşağıdakiler doğrulanmalıdır:

1.  Ticker, şirket, CIK, borsa, menkul kıymet sınıfı.
2.  İlgili SEC filing'leri ve raporlama takvimi.
3.  `available_at`, `period`, `filing_date`, `form`, `unit` alanları.
4.  XBRL değerleri ve birimleri.
5.  ADS/ADR oranı.
6.  Gerekliyse para birimi dönüşümü ve dönüşüm tarihi.

Bilinmeyen alanlar `UNVERIFIED` olarak kalmalıdır; doğrulanmamış veriden
işlem kararı üretilmemelidir.

### Kamuya açık kaynaklarla doğrulanabilen kimlik bilgileri

  -----------------------------------------------------------------------
  Ticker            Şirket/menkul     SEC CIK           Not
                    kıymet                              
  ----------------- ----------------- ----------------- -----------------
  GOOGL             Alphabet Class A  `0001652044`      ABD yerli ihraççı

  DDOG              Datadog Class A   `0001561550`      ABD yerli ihraççı

  META              Meta Platforms    `0001326801`      ABD yerli ihraççı
                    Class A                             

  SKHY              SK hynix Nasdaq   `0002120882`      ADS; Citi
                    ADS                                 kaydında 1:10
                                                        ordinary share:DR
                                                        oranı
  -----------------------------------------------------------------------

SKHYV geçici sembolünün Temmuz 2026'da SKHY'ye dönüştürüldüğüne ilişkin
Nasdaq duyurusu bulunmaktadır. SK hynix yabancı özel ihraççı niteliğinde
olduğundan, 10-Q/8-K takvimi ABD yerli ihraççılarıyla otomatik olarak
aynı kabul edilmemelidir; 20-F/6-K bağlamı incelenmelidir.

### Doğrulanamayan veriler

Gerçek finansal değerler, EPS/ADS başına EPS, 60 günlük korelasyon,
broker pozisyonları, miktarlar, maliyet bazları ve nakit bakiyesi mevcut
kaynaklarla mutabık hale getirilemez. Bunlar için tarihli, yetkili ve
mümkünse broker kaynaklı veri gerekir.

SEC'in Submissions ve XBRL CompanyFacts API'leri kullanılabilir. SEC
ticker eşleme dosyalarının eksiksiz veya hatasız olduğu
varsayılmamalıdır; CIK ve ihraççı kayıtları ayrıca doğrulanmalıdır.

### Değişiklik yapılacak REV-D alanları

-   `76.7`
-   `76.7.1`
-   `76.9`
-   `76.12`
-   `EK-F universe`
-   `EK-F ADS schema`
-   `80A`

## 8. AK-07 --- Data Sanity Guard

**Önerilen durum:** `RUNTIME_VALIDATION_REQUIRED`

### Önerilen anomali tetikleyicisi

``` text
abs(r_1d) > 0.35 OR abs(r_1d) > 6*sigma_1d
```

-   `sigma_1d`, 60--120 geçerli seanslık sağlam (robust) bir örneklemden
    tahmin edilmelidir.
-   Bu eşikler inceleme/karantina tetikleyicisidir; otomatik satış
    sinyali değildir.

### Doğrulama adımları

-   Split ve reverse split,
-   temettü ve diğer kurumsal aksiyonlar,
-   ham ve düzeltilmiş OHLC karşılaştırması,
-   ihraççı/borsa/depositary kaynakları,
-   bağımsız veri sağlayıcısı karşılaştırması.

Doğrulanmış bilanço/earnings kaynaklı fiyat boşlukları, otomatik olarak
veri hatası sayılmamalıdır. Bunlar mevcut `76.8` kurallarıyla ele
alınmalıdır:

``` yaml
EARNINGS_GAP_ALARM_PCT: 0.05
EARNINGS_GAP_REDUCE_PCT: 0.10
```

### Veri geçersizliği davranışı

Veri eksik, biçimsiz, stale, gelecekte `available_at` taşıyor, şüpheli
veya kaynaklar arasında çelişkiliyse:

-   `HOLD` üret,
-   `SAT_DATA_WARNING` üret,
-   şüpheli fiyat üzerinden satış yapma,
-   alarm ve manuel inceleme gerektir.

### Değişiklik yapılacak REV-D alanları

-   `80A.4`
-   `76.8`
-   `76.9`
-   `EK-F data_sanity_guard`
-   `EK-G.3`
-   `EK-G.5`

## 9. Konular arası bağımlılıklar

Önerilen karar sırası:

1.  **AK-06:** Enstrüman kimliği, universe ve PIT verisi doğrulanır.
2.  **AK-07:** Fiyat/veri anormallikleri karantinaya alınır.
3.  **AK-03 / AK-04 / AK-05:** Crowding, cooldown ve şema/karar
    davranışları tanımlanır.
4.  **AK-02:** Yalnızca geçerli ve olgunlaşmış sonuçlar PaperTrading
    kalite örneklemine alınır.
5.  **AK-01:** Bunlardan bağımsız son yetkilendirme kilidi olarak kalır.

Geçersiz veya PIT koşulunu karşılamayan veri PaperTrading kalite
örneklemine girmemelidir. AK-01, diğer konuların tamamlanmasıyla
otomatik açılmaz.

## 10. REV-D değişiklik listesi

  -----------------------------------------------------------------------
  Konu                                Etkilenecek bölümler
  ----------------------------------- -----------------------------------
  AK-01                               `76.11.0`, `76.12`, `85.1`, `EK-F`,
                                      `EK-G.4b`

  AK-02                               `85.1`, `EK-G.4b`, `EK-G.4c`,
                                      `EK-F rollout_gates`,
                                      `audit_trail_sat`

  AK-03                               `76.11.0`, `78A.8`, `EK-F`,
                                      `EK-G.3`, `EK-G.5`

  AK-04                               `76.11.4`, `77A` Step 8, `80A.2`,
                                      `80A.3`, `EK-F`, `EK-G.2`,
                                      `EK-G.5`, `85.1`

  AK-05                               `77` Step 13, `77A`, `80A.1`,
                                      `80A.2`, `79.2`, `EK-F`, `EK-G.2`,
                                      `EK-G.3`, `EK-G.4c`

  AK-06                               `76.7`, `76.7.1`, `76.9`, `76.12`,
                                      `EK-F universe`, `EK-F ADS schema`,
                                      `80A`

  AK-07                               `80A.4`, `76.8`, `76.9`,
                                      `EK-F data_sanity_guard`, `EK-G.3`,
                                      `EK-G.5`
  -----------------------------------------------------------------------

## 11. Runtime ve veri doğrulama gereksinimleri

Aşağıdaki kontroller tasarım gereksinimidir; mevcut uygulamada
çalıştırıldığı veya geçtiği iddia edilmemektedir.

  ---------------------------------------------------------------------------
  Alan                    Gerekli doğrulama       Başarısızlık davranışı
  ----------------------- ----------------------- ---------------------------
  Live authorization      İmza, quorum, TTL,      Yetkilendirme reddi; statik
                          nonce, replay, key      kilit kapalı
                          rotation/revocation     

  PaperTradingGate        Olgunlaşmış örneklem,   Gate kapalı
                          PIT, block-bootstrap,   
                          kalite eşiği            

  Crowding                Bayrak kapalıyken eski  Özellik devre dışı
                          çıktılar aynı; tek      
                          başına EXIT yok         

  Cooldown                NYSE takvimi;           Cooldown yalnızca aynı
                          escalation bypass       TRIM_25 tekrarını sınırlar
                          testleri                

  Şemalar                 Sürümleme, alan eşleme, Karar üretimi
                          migration ve audit      engellenir/karantinaya
                          bütünlüğü               alınır

  Universe/SEC            CIK, ticker, ADS oranı, `UNVERIFIED`; işlem kararı
                          filing zamanı, birim ve yok
                          PIT                     

  Data sanity             Kurumsal aksiyon, OHLC, `HOLD + SAT_DATA_WARNING`
                          kaynaklar arası         
                          tutarlılık              
  ---------------------------------------------------------------------------

**Uygulama durumu notu:** Denetim envanterinde gerçek Python modülleri
ve CI testlerinin mevcut olmadığı; EK-G örneklerinin prototip kod olarak
doğrulanmadığı belirtilmiştir. Bu nedenle runtime testleri "geçti"
olarak raporlanamaz.

## 12. Nihai karar tablosu

  ----------------------------------------------------------------------------------------
  ID                      Nihai öneri                      Durum
  ----------------------- -------------------------------- -------------------------------
  AK-01                   Statik hard-deny + imzalı 2-of-3 `OWNER_APPROVAL_REQUIRED`
                          komite yetkilendirmesi; owner    
                          onayı                            

  AK-02                   Sonuç temelli Q formülü; minimum `RUNTIME_VALIDATION_REQUIRED`
                          örneklem ve güven aralığı        
                          kontrolü                         

  AK-03                   Bağımsız                         `RECOMMENDED`
                          `ENABLE_CROWDING_SCORE=false`;   
                          Phase 1 katkısı sıfır            

  AK-04                   1 NYSE iş günü cooldown; daha    `OWNER_APPROVAL_REQUIRED`
                          ciddi aksiyonları engellemez     

  AK-05                   Üç kanonik şema; ±3 histerezis;  `OWNER_APPROVAL_REQUIRED`
                          piramitleme kapalı ve HOLD       

  AK-06                   SEC/ADS/universe/broker verisi   `EXTERNAL_DATA_REQUIRED`
                          doğrulanmadan mutabakat iddiası  
                          yok                              

  AK-07                   Anomali karantinası; şüpheli     `RUNTIME_VALIDATION_REQUIRED`
                          fiyatla otomatik satış yok       
  ----------------------------------------------------------------------------------------

### Son güvenlik hükmü

Bu rapordaki hiçbir öneri canlı işlem yürütmesini açmaz. Aşağıdaki yedi
kilit aynen korunmalıdır:

-   `LIVE_EXECUTION_ALLOWED: false`
-   `AUTO_EXECUTE_DEFAULT: false`
-   `PHASE_1_CORE_ONLY: true`
-   `ENABLE_ASYMMETRIC_TPSL: false`
-   `ENABLE_CAPITAL_ROTATION: false`
-   `ENABLE_S_VOLUME_INST: false`
-   `ENABLE_S_VALUATION: false`

Bu belge tasarım değerlendirmesidir; kod değişikliği, GitHub commit'i,
canlı broker mutabakatı veya başarılı runtime/CI testi değildir.

## Kaynaklar

### Standartlar ve teknik kaynaklar

-   RFC 8032 --- Edwards-Curve Digital Signature Algorithm (EdDSA):
    https://www.rfc-editor.org/info/rfc8032/
-   RFC 2104 --- HMAC: Keyed-Hashing for Message Authentication:
    https://www.rfc-editor.org/info/rfc2104/
-   RFC 5869 --- HMAC-based Extract-and-Expand Key Derivation Function
    (HKDF): https://www.rfc-editor.org/info/rfc5869/

### SEC ve menkul kıymet kimliği

-   SEC EDGAR APIs:
    https://www.sec.gov/search-filings/edgar-application-programming-interfaces
-   SEC Developer Resources / FAQ:
    https://www.sec.gov/about/developer-resources
-   SEC Investor Bulletin --- American Depositary Receipts:
    https://www.investor.gov/introduction-investing/general-resources/news-alerts/alerts-bulletins/investor-bulletins-88

### Piyasa takvimi ve backtest metodolojisi

-   NYSE Hours & Calendars: https://www.nyse.com/markets/hours-calendars
-   Bailey & López de Prado --- The Deflated Sharpe Ratio (2014).
-   Bailey et al. --- The Probability of Backtest Overfitting.

------------------------------------------------------------------------

**Belge notu:** Bu rapor, REV-D açık konuları için karar önerilerini bir
araya getirir. Kanonik spesifikasyonun yerine geçmez; onaylanan kararlar
ancak kontrollü bir REV-D revizyonuyla normatif hale getirilmelidir.
