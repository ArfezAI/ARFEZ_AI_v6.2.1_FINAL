ARFEZ AI v7.0 portföy analizi, 9 Aralık 2026
Önce şunu söylemem gerekiyor: Bu raporu 4 pozisyon, ASELSAN ve 41 adayın tamamı için günlük/haftalık OHLCV ve gösterge verisiyle tam derinlikte hazırlayamadım. Arama araçları bugünün (8–9 Aralık) güvenilir bar verisini ve RSI/MACD/ATR değerlerini vermedi. Elde yalnızca eski veya tarihi karışık sayfa parçaları vardı. Bu yüzden indikatör uydurulmadı. Aşağıda doğrulanabilenler, kural gereği kesin olanlar ve kararı engelleyen eksikler ayrı gösterilmiştir.
1. ARFEZ v7.0'ın bugün ne üretebildiği
• Kanonik AL çıktısı büyük olasılıkla WAIT (COLD_START_LOCK). Bölüm 75.2'ye göre MANUAL_PORTFOLIO modunda ve COLD_START'ta sistem yeni pozisyon önerisi vermez. Havuzda 200 OOS tahmin ve 6 ay paper trading henüz yok. Confidence kalibre edilmemiştir.
• Sistemin kendisi doğrulanmamış. Kod ve test yok (SPECIFIED_NOT_IMPLEMENTED, 0 çalıştırılmış test). Aşağıdaki her "ARFEZ'e göre" ifadesi, şartnamenin elle uygulanmasıdır.
• Kilitler: Faz-1'de yalnızca Chandelier, Profit Floor, TRIM ve Cooldown aktiftir. Asimetrik TP/SL, rotasyon, S_Volume ve S_Valuation kapalıdır. Bunlardan sinyal üretilmemiştir.
• ASELSAN: BIST Faz-1'de kapsam dışıdır (Bölüm 74 İlke 2). ARFEZ ASELSAN için kanonik karar üretemez.
• Pozisyon boyutu: Bölüm 79.2'ye göre Q_final < 1 ise WAIT(POSITION_NOT_FEASIBLE), yani kesirli hisse kapalıdır. Hesapta kesirli hisse var (META ≈ 0,33 adet). Spec ile hesap davranışı çelişiyor.
• Risk bütçesi: USD sepeti yaklaşık $1.583 ise (hisse $959,55 + nakit $623,72), %1 tek işlem riski yaklaşık $15,8 eder. Bu bütçeyle MU gibi $600+ hisselerde ATR stopuyla pozisyon çoğunlukla 1 adedin altında kalır.
2. Mevcut portföy
Doğrulanan veriler
• META: Maliyet $659,80 hisse başına, toplam değil. Değer $205,30 ve son kapanış ~$625,70 (4 Aralık) ise pozisyon ≈ 0,33 adet. Zarar ≈ %5 (≈ $11). Günlük +%1,41 değişim de tutarlı. Fiyat 3 seans üst üste düşmüştü ve 50 günlük ortalamanın altında. Kaynak, toparlanma için $647,97 üstü kapanışı işaret ediyor. Aralık dibi $625,00. Temettü ex-date 14 Aralık ($0,525), bilanço 27 Ocak 2027, yani earnings blackout dışında.
• SKHY: Sembol doğru. SK hynix ADR'si, Nasdaq'ta, 1 ADR = 1/10 hisse. 10 Temmuz 2026'da $149'dan halka arz edildi. Ortalama maliyet ($127,52), arz fiyatının altında ve 6 Ağustos itibarıyla 52 haftalık dibe ($124,80) yakın. Yapısal risk, Seul'e göre primin hızla erimesi. Debut sonrası prim %50'yi aşmıştı.
Doğrulanamayan veriler
• DDOG: Bulunan fiyatlar $157 ile $270 arasında dağılıyor ve tarihleri karışık. Bugünkü +%8,41 günlük hareket doğrulanamadı.
• GOOGL: Bugünkü fiyat doğrulanamadı.
• Hiçbir pozisyonda giriş tarihi, başlangıç stopu ve HWM yok. Bu yüzden R_gain, Profit Floor ve Exit_Risk_Score hesaplanamıyor.
Sembol
Günlük
Haftalık
Karar
Gerekçe
Güven
META
BEKLE (50 gün ort. altı)
VERİ YETERSİZ
TUT, ekleme yok
SAT koşulu görünmüyor. Zarar küçük, fiyat dipte tutunuyor.
Orta
SKHY
VERİ YETERSİZ
VERİ YETERSİZ
TUT (geçici)
Gün içi +%2,3. Prim riski izlenmeli.
Düşük
DDOG
VERİ YETERSİZ
VERİ YETERSİZ
TUT, bugün kovalama yok
Tek günde +%8 sonrası ekleme anlamsız. Kâr koruma hesabı için giriş tarihi ve HWM gerekli.
Düşük
GOOGL
VERİ YETERSİZ
VERİ YETERSİZ
TUT (geçici)
Maliyetin ~%1 üstünde, giriş yeni görünüyor.
Düşük
ASELSAN
Kapsam dışı
Kapsam dışı
ARFEZ kararı yok
Lot ve maliyet de yok.
Yok
Sayısal stop verilmedi. ATR(14) ve başlangıç stopu doğrulanmadan verilen stop seviyesi uydurma olur. Formül (Bölüm 79.1): Stop = Entry − k·ATR, burada k, ATR%'ye göre 1,5/2,0/2,5'tir. Kâr koruma (Bölüm 79A.2): R_gain ≥ 1 ise P_entry×1,02, R_gain ≥ 2 ise rejim α'sı ile tam Profit Floor. Giriş ve ATR verilirse hesaplanabilir.
Portföy riski: Dört hissenin hepsi AI-capex faktörüne bağlı: GOOGL, META, DDOG ve SKHY. Bölüm 76.4'ün faktör tavanı %30'dur ve burada ABD hisse sepeti fiilen %100 tek faktör. Bu, tek tek sinyallerden daha önemli bir bulgu. USD nakit (~$624) sepetin yaklaşık %39'udur. Rotasyon kapalı olduğu için nakit beklemesi kural uyumludur.
3. Takip listesi
41 adayın günlük/haftalık verisi toplanamadı. Hiçbirine AL verilmiyor. Kuralla kesin elenenler:
Sembol
Karar
Kural
ACHR ($3,18)
TAKİP DIŞI
MIN_PRICE_USD $5 altı (EK-F universe:)
TE ($1,30)
TAKİP DIŞI
$5 altı ve fiyat uyuşmazlığı
GLD, EMXC
TAKİP DIŞI
ETF, hisse motoru evreni dışı (76.7.1)
Kalan 37 sembol için karar: VERİ YETERSİZ / BEKLE. Bunlar için de şu kapılar doğrulanmadı:
• NASDAQ/S&P 500 üyeliği
• 20G ADV ≥ $20M
• Yaklaşık 252 günlük geçmiş
Özellikle SUNB, NATL, ACCV, YARW, DPC, ALH, GLXY ve BCBP gibi küçük/belirsiz isimlerde evren kapısını geçmeme ihtimali yüksek.
Yeni alım için asıl engel verinin yanı sıra kuraldır. COLD_START kilidi altında yeni alım zaten kanonik çıktı değil. Boyut kısıtı da var: MU $671, CLS $182, CRM $182 ve COF $174 gibi fiyatlarda 1 adetlik pozisyon kuralı bile zorlanıyor.
4. Sonuç
• Tutulacaklar: META, SKHY, DDOG, GOOGL. Hepsi geçici, sadece META orta güvenle.
• Azaltılacaklar: Bugünkü verilerle kanıtlı hiçbiri yok.
• Satılacaklar: Yok.
• Yeni alınabilecekler: Yok. Nedeni COLD_START kilidi, evren kapıları ve eksik veri.
• Bekletilecekler: 37 aday.
• Takip dışı: ACHR, TE, GLD, EMXC.
Kararları kesinleştirmek için gerekenler:
• Her pozisyonun giriş tarihi ve adedi
• DDOG ve GOOGL'un bugünkü fiyatı
• Öncelik verilen 5–6 aday sembol
Bu adaylar için doğrudan veri çekilip ATR tabanlı stop ve hedefler hesaplanabilir.
