14122026_GEMINI.md
ARFEZ AI v7.0 — A5 NİHAİ SENTEZ, BAĞIMSIZ DENETİM VE KARAR RAPORU


•	Analiz Tarihi (decision_time): 14.12.2026 (2026-12-14)
•	Rol: A5 — Gemini (Bağımsız Denetim, Makro/Sektör/Rejim Analizi ve Nihai Sentez)
•	Bağlayıcı Kaynak: ARFEZ_AI_v7.0.md (KISIM VI Bölüm 74–87, EK-F, EK-J/EK-M yürürlükteki hükümler)
•	Yürütme ve Güvenlik Durumu: LIVE_EXECUTION_ALLOWED=false | AUTO_EXECUTE_DEFAULT=false | PHASE_1_CORE_ONLY=true | CALIBRATION_MODE=COLD_START | RUNTIME_UNVERIFIED
1. Yönetici Özeti
14 Aralık 2026 itibarıyla Proje dosyaları deposundaki bağlayıcı ana şartname (ARFEZ_AI_v7.0.md) ve beş alt ajanın (A0, A1, A2, A3, A4) raporları satır satır incelenmiş, birbirleriyle çapraz denetlenmiş ve bağımsız makro/sektör/risk analizleriyle birleştirilmiştir. Denetimin temel sonucu şudur: ARFEZ AI v7.0 kanonik kuralları gereği bugün yeni bir alım (BUY_CANDIDATE) üretilmesi kesin olarak yasaktır (WAIT).

Bu bağlayıcı sonucun üç temel nedeni vardır:


1.	Sistem ve Motor Kilitleri (COLD_START_LOCK & RUNTIME_UNVERIFIED): Deterministik Python/SQL puanlama, kalibrasyon ve portföy risk motorları (scoring_engine.py, sell_engine.py, 252G Tarihsel VaR/ES, 60G korelasyon matrisi) bu çalışma ortamında çalıştırılamamaktadır (RUNTIME_UNVERIFIED). Ayrıca sistem COLD_START modundadır ve MANUAL_PORTFOLIO kuralları gereği yeni alım akışı kapalıdır. 
2.	Ağır Veri Eksikliği ve Portföy Mutabakat Çelişkisi (CONFLICT & MISSING): Takip listesindeki 40 sembolün büyük çoğunluğunda 252 günlük PIT OHLCV, ADV_20 ve tam XBRL borç/faiz/nakit akışı serileri eksiktir (WAIT("DATA_QUALITY")). Mevcut portföyde ise toplam bakiye beyanı (₺107.844,26 vs görünür ABD portföyü $1.840,46), ₺2.360,85 (-%87,48) kayıp satırı ve kesin pay adetleri/maliyetleri arasında çözülmemiş mutabakat çelişkisi (RECONCILIATION_REQUIRED) bulunmaktadır. 
3.	Portföy Konsantrasyon İhlalleri: Mevcut 4 pozisyonun tamamı (GOOGL %14,82, DDOG %12,54, META %11,66, SKHY %11,25) kanonik %7 genel (MAX_POSITION_WEIGHT) ve %10 Core tekil ağırlık sınırlarını aşmakta; Communication Services sektörü (GOOGL + META = %26,48) ise %25 sektör tavanını ihlal etmektedir. 
Bugün Uygulanabilir Kanonik Karar: Yeni alımlar için 40/40 sembolde WAIT (veya evren dışı kalanlarda REJECT / UNIVERSE_OUT_OF_SCOPE); mevcut 4 pozisyonda ise ENABLE_PYRAMIDING=false nedeniyle ek alım kapalı olup, broker ekstresi mutabakatı tamamlanana ve deterministik stop/ATR motoru çalıştırılana kadar zorunlu mutabakat ve risk izleme eşliğinde HOLD (koşullu azaltım değerlendirmesi A5 notuyla) uygulanır. 


2. Okunan Dosyalar ve Erişim Doğrulaması
Proje dosyaları deposundaki ve Notebook bağlamındaki tüm zorunlu dosyaların içerikleri doğrudan açılıp denetlenmiştir:

Dosya Adı (Hedef / Gerçek)	Ajan / Rol	Erişim ve İçerik Doğrulama Durumu	Kritik Kapsam ve Erişim Notu
ARFEZ_AI_v7.0.md	Bağlayıcı Ana Şartname	ERİŞİLDİ & DOĞRULANDI (Notebook KISIM VI Böl. 74–87, EK-F, EK-J/M, AK-04..10) 
	Tek bağlayıcı normatif kaynak. Bölüm 74 İlke 4, 76.4, 76.7, 76.10A, 78.6, 80, 87.3 ve sekiz güvenlik kilidi doğrulandı. 

14122026_CHADGPT.md	A0 — ChatGPT (Koordinasyon)	ERİŞİLDİ & DOĞRULANDI (Bölüm 7.1, 7.3 ve ajan görev yönergeleri) 
	Kapsam (4 açık pozisyon + 40 takip sembolü) ve üç katmanlı kilit tablosu mevcut; ancak Aşama 6 çapraz denetimi tamamlanmamıştır (A5 tarafından üstlenildi). 

14122026_GOOGLE.md	A1 — Google AI (Veri & Şirket)	ERİŞİLDİ & DOĞRULANDI (SEC EDGAR XBRL/Submissions, Nasdaq API, 44 sembol envanteri) 
	Birincil SEC CIK eşlemeleri, 11.12.2026 Nasdaq kapanışları, Q3/Q4 2026 bilanço metrikleri ve haber olayları kapsamlı biçimde işlenmiş. 

14122026_GOOGLE_2.md	A2 — Google AI_2 (Nicel & Değerleme)	ERİŞİLDİ & DOĞRULANDI (44 sembol evren kotasyon & XBRL denetim tablosu) 
	Rapor yazıldığı anda A1 dosyasını göremediğini (A1_NOT_PROVIDED) dürüstçe beyan etmiş; ham XBRL olmadan DCF/skor uydurmamıştır. 

14122026_QWEN.md	A3 — Qwen (Teknik Analiz)	ERİŞİLDİ & DOĞRULANDI (Bölüm 1 Oturum/Denetim ve Bölüm 6 1D/5D/20D/3M tablosu) 
	OHLCV ve Python runtime yokluğunda ATR/RSI/MACD/Stop değerlerini uydurmayıp NOT_COMPUTED / NOT_AVAILABLE bırakmıştır. 

Markdown 14122026_ZAI.md	A4 — Z.ai (Portföy & Risk)	ERİŞİLDİ & DOĞRULANDI (Bölüm 9.4 Eksikler, Bölüm 10 Devir Notları ve §76.12 JSON Zarfı) 
	Dosya deposunda Markdown 14122026_ZAI.md adıyla kayıtlıdır. Ağırlık ihlallerini, COLD_START_LOCK kuralını ve bakiye tutarsızlığını eksiksiz raporlamıştır. 

Tarihsel Dosya Erişim Ayrımı: A1, A2, A3 ve A4 raporları üretildikleri anda üst ajan dosyalarına erişemediklerini (MISSING_A0_FILE, A1_NOT_PROVIDED vb.) açıkça belirtmiştir. Bu durum söz konusu raporların yazıldıkları andaki izolasyon koşulunu yansıtır ve tarihsel bir hata değildir. Bugün depo üzerindeki altı dosyanın tamamı mevcut olduğundan, eksik kalan Aşama 6 çapraz denetimi bu raporda A5 tarafından eksiksiz icra edilmiştir. 

3. Ajan Bazlı Performans ve Güvenilirlik Denetimi
Her ajan, ARFEZ_AI_v7.0.md içindeki kendi görev tanımı ve Bölüm 74 İlke 4 ("Hesaplanmamış veya motoru çalıştırılmamış hiçbir sayısal çıktıyı varmış gibi sunma") uyarınca denetlenmiştir: 

Ajan & Dosya	Görev Kapsamı Uyumu	Tespit Edilen Güçlü Yönler	Tespit Edilen Eksikler / Hatalar	Denetim Statüsü
A0 — ChatGPT (14122026_CHADGPT.md)	Kapsam ve kilitler doğru; Aşama 6 eksik.	4 açık pozisyon + 40 takip sembolünü ve WAIT("DATA_QUALITY") kapısını doğru tanımlamış. 
	Aşama 6 çapraz denetimi tamamlanmamış (PARTIAL_REVIEW). Ajanlar arası doğrulama matrisi sadece kural olarak yazılmış, fiilen uygulanmamış. 
	PARTIALLY_VERIFIED
A1 — Google AI (14122026_GOOGLE.md)	En kapsamlı birincil kaynak çalışması.	SEC EDGAR CIK/10-Q/10-K/6-K kayıtlarını, Nasdaq 11.12.2026 kapanışlarını, Citibank 1:10 SKHY ADS yapısını, MU 17.12 bilanço blackout'unu ve ₺107.844,26 vs $1.840,46 kur çelişkisini kanıtlı biçimde ortaya koymuş. 
	Bazı XBRL etiketlerinde eski dönem (Q1/Q2 STALE) kalıntıları mevcut; ancak bunları gizlemeyip STALE / MISSING olarak şeffafça etiketlemiş. 
	VERIFIED
A2 — Google AI_2 (14122026_GOOGLE_2.md)	Nicel dürüstlük tam; motor/veri yokluğunda durmuş.	Bölüm 74 İlke 4'e tam sadakatle DCF, ARFEZ_Score, S_fund_growth, S_fund_health hesaplamalarının yapılamadığını (MISSING / NOT_INDEPENDENTLY_VERIFIED) açıkça yazmış. 
	Rapor yazılırken A1 dosyasına erişemediği için (A1_NOT_PROVIDED) A1'in topladığı Q3 IR ve SEC metriklerini nicel tablosuna aktaramamış. 
	NOT_COMPUTABLE
A3 — Qwen (14122026_QWEN.md)	Teknik dürüstlük tam; OHLCV/runtime yokluğunda durmuş.	OHLCV serisi ve Python runtime olmadan ATR, RSI, MACD, Chandelier Exit veya hedef fiyat uydurmamış; 1D/5D/20D için NOT_COMPUTED, 3M için NOT_APPLICABLE_NON_CANONICAL kullanmış. 
	Üst ajan dosyalarına erişememiş (MISSING) ve DELAYED_15M varsayımıyla yalnızca şema disiplini sunabilmiş. 
	NOT_COMPUTABLE
A4 — Z.ai (Markdown 14122026_ZAI.md)	Portföy/risk kuralları ve JSON zarfı yüksek disiplinli.	%7 ve %10 pozisyon limiti ihlallerini, Communication Services (%26,48 > %25) sektör aşımını, COLD_START_LOCK kilidini, SC-001 / SC-002 şartname çelişkilerini ve 252G VaR/ES ile 60G korelasyonun hesaplanamadığını eksiksiz raporlamış. 
	Rapor yazılırken A0/A1/A2/A3 dosyalarını görememiş (MISSING_A0..A3_FILE). Ayrıca eldeki 40 sembollük takip listesinde GLD ve OGN'nin kullanıcı 14.12.2026 listesinden çıkarıldığını A0/A1 ile karşılaştıramamış. 
	PARTIALLY_VERIFIED
Önemli Not: Notebook içindeki geçmiş tarihli taslak çıktılarda (ör. 04.12.2026 ve 10.12.2026 tarihli eski oturum notlarında) manuel tahminlerle yazılmış ATR, DCF veya AL etiketleri görülmektedir. ARFEZ_AI_v7.0.md Bölüm 74 İlke 4 gereği bu eski/manuel tahminler kanonik motor çıktısı olarak kesinlikle kabul edilmemiştir. 

4. Ajanlar Arası Çelişki ve Mutabakat Tablosu
Beş raporun çapraz denetimi sonucunda tespit edilen tüm kritik uyuşmazlıklar aşağıda kanıtlarıyla ayrıştırılmıştır:


Çelişki 1: Takip Listesi Sembol Sayısı ve İçeriği (40 vs 42/44 Sembol)
•	İlgili Dosyalar: 14122026_CHADGPT.md (§7.1), Markdown 14122026_ZAI.md (§10.3 JSON), 14122026_GOOGLE.md (§3 Tablosu), 14122026_GOOGLE_2.md. 
•	Çelişen İfadeler: A0 ve A4 güncel takip listesini 40 sembol olarak işlemiş; A1 ve A2 ise 4 açık pozisyon dahil 44 sembol (40 takip + 4 portföy) üzerinden tarama yapmıştır. Geçmiş 04.12.2026 oturum notlarında yer alan GLD ve OGN, 14.12.2026 güncel 40'lı listede yer almamaktadır. 
•	Kanıt ve Kanonik Değerlendirme: Kullanıcı promptu ve A0/A4'ün kullandığı 40 sembol (MU ... BCBP) + 4 mevcut pozisyon = 44 benzersiz sembol matematiksel olarak tamamen tutarlıdır (44 − 4 = 40). AK-06 uyarısı gereği eski listelerdeki GLD ve OGN güncel kapsama dahil edilmez. 
•	Nihai Senteze Etkisi: Kapsam 4 açık pozisyon + 40 yeni aday olmak üzere toplam 44 sembol olarak sabitlenmiştir.
Çelişki 2: Fiyat ve Piyasa Tarihi Farklılıkları (10.12.2026 vs 11.12.2026 vs 14.12.2026)
•	İlgili Dosyalar: Markdown 14122026_ZAI.md (§10.3), 14122026_GOOGLE.md (§3), 14122026_QWEN.md (§1). 
•	Çelişen İfadeler: A4 ve A3, kullanıcının 10.12.2026 18:05 TRT ekran görüntüsündeki/girdisindeki fiyatları (GOOGL $270,22, DDOG $166,05, META $689,63, SKHY $129,40) asof_date: 2026-12-14 etiketiyle kullanmış; A1 ise 11.12.2026 Cuma Nasdaq resmi kapanışlarını (asof_date: 2026-12-11 21:00 UTC) doğrulamıştır. 
•	Kanıt ve Kanonik Değerlendirme: 14 Aralık 2026 Pazartesi TSİ 01:07 itibarıyla ABD borsaları henüz açılmamıştır (en son resmi ABD seans kapanışı 11 Aralık 2026 Cuma günüdür). A4 ve A3'ün 10.12.2026 tarihli kullanıcı fiyatlarını 14.12.2026 tarihli gibi etiketlemesi zaman damgası (asof_date) hatasıdır. 
•	Nihai Senteze Etkisi: Fiyat ve kapanış referansı olarak A1'in Nasdaq resmi 2026-12-11 kapanış verileri esas alınmış, kullanıcı ekranı fiyatları DELAYED / RECONCILIATION_REQUIRED olarak ayrılmıştır. 
Çelişki 3: Toplam Portföy Büyüklüğü, Kur ve - %87,48 Kayıp Satırı
•	İlgili Dosyalar: Markdown 14122026_ZAI.md (§9.4, §10.3), 14122026_GOOGLE.md (Portföy Mutabakat Uyarısı). 
•	Çelişen İfadeler: Kullanıcı ekranında toplam portföy ₺107.844,26, ABD hisseleri toplamı $925,25, USD nakit $915,21 (görünür ABD toplamı $1.840,46) ve ayrıca ₺2.360,85 (-%87,48) kayıp satırı görünmektedir. A4 USD/TRY = 40 senaryosunda ~$855,65 açık hesaplamış; A1 ise güncel USD/TRY ≈ 51,18 kuruyla $1.840,46'nın ~₺94.194 ettiğini, aradaki ~₺13.650 farkın ve -%87,48 satırının kesin ekstre olmadan çözülemeyeceğini tespit etmiştir. 
•	Kanıt ve Kanonik Değerlendirme: A1'in kur mutabakatı (~51,18) güncel piyasa verisiyle uyumludur. Aradaki fark büyük olasılıkla ABD portföyü dışındaki BIST/fon varlıklarından veya aracı kurum ekranı kur/komisyon farkından kaynaklanmaktadır; ancak ARFEZ v7.0 Bölüm 73.2 ve 79.3 gereği tahmin yürütülmez. 
•	Nihai Senteze Etkisi: Kesin pay adetleri (approx_shares yalnızca türetilmiş tahmindir) ve toplam equity mutabakatı RECONCILIATION_REQUIRED statüsündedir. 
Çelişki 4: SKHY Sembolünün Evren Uygunluğu
•	İlgili Dosyalar: Markdown 14122026_ZAI.md (§9.4, §10.3), 14122026_GOOGLE.md (§3, §4). 
•	Çelişen İfadeler: A4, SKHY sembolünü UNKNOWN / UNIVERSE_SCOPE_UNKNOWN olarak işaretlemiştir. A1 ise Citibank DR Services ve SEC Form 6-K (0001193125-26-492655) üzerinden SKHY'nin SK Hynix Inc. 1:10 ADS (CUSIP 78392B206) olduğunu kanıtlamış, ancak AK-06 ve Bölüm 76.7 uyarınca ADR/ADS statüsü ve <252 gün işlem geçmişi nedeniyle doğrudan Core Universe'e alınamayacağını bildirmiştir. 
•	Kanıt ve Kanonik Değerlendirme: A1'in birincil SEC/Citibank kanıtı A4'ün bilgisizliğini giderir. SKHY kimliği doğrulanmış olmakla birlikte, ADR/FPI ve <252 gün geçmiş kısıtı nedeniyle yeni alım için Core Universe dışındadır (UNIVERSE_OUT_OF_SCOPE / PENDING_UNIVERSE_VALIDATION). 
•	Nihai Senteze Etkisi: Mevcut portföydeki SKHY pozisyonu korunur/izlenir, ancak yeni alım (PYRAMIDING veya yeni aday) için uygun değildir.
5. Makroekonomik Analiz (A5 Bağımsız Araştırma)
A5 uzmanlık görevi kapsamında 14 Aralık 2026 (ABD piyasalarının en son kapanışı 11 Aralık 2026 Cuma) itibarıyla küresel makroekonomik göstergeler birincil kaynak mantığı ve PIT disipliniyle değerlendirilmiştir:

Gösterge	Güncel / Son Kapanış Değeri	Tarih (asof_date)	Kaynak & Veri Kalitesi	Ekonomik Aktarım Mekanizması
Fed Politika Faizi & Beklentileri	9 Aralık 2026 FOMC kararı sonrası temkinli/şahin duruş (2027 indirim patikası sınırlı)
	2026-12-11	Federal Reserve FOMC / Piyasa Fiyatlaması (PARTIALLY_VERIFIED)
	Yüksek risksiz getiri, uzun vadeli nakit akışına sahip büyüme hisselerinin (WACC) iskonto oranını yukarıda tutmaktadır.

ABD 10Y Hazine Getirisi (US10Y)	~%4,99 – %5,01 psikolojik eşik bandı
	2026-12-10 / 11	FRED (DGS10) / Treasury (VERIFIED)
	%5 eşiğindeki tahvil getirisi, yüksek F/K çarpanlı SaaS/bulut şirketlerinde (DDOG) çarpan daralması baskısı yaratmaktadır.

Volatilite Endeksi (VIX)	20,50 – 20,64 (20 Kasım 35,89 zirvesinden gerilemiş, 20 üzerinde)
	2026-12-10 / 11	CBOE / FRED (VIXCLS) (VERIFIED)
	Opsiyon piyasasında aşağı yönlü koruma talebi canlıdır; ancak kanonik HIGH_VOLATILITY (25) ve CRISIS_STRESS (40) eşiklerinin altındadır. 

DXY (Dolar Endeksi)	Güçlü / yüksek plato seyri	2026-12-11	ICE / FRED (EXTERNAL_DATA_REQUIRED — kesin tick eksik)	Güçlü USD, çok uluslu ABD teknoloji devlerinin (GOOGL, META) yurt dışı gelir çevriminde kur baskısı yaratır.
ABD Enflasyon & İstihdam	Enflasyon yapışkanlığı ve yaklaşan TÜFE/ÜFE veri takvimi baskısı
	2026-12-11	BLS / BEA (PARTIALLY_VERIFIED)
	Sıcak enflasyon verisi riski, tahvil getirilerinde yeni yukarı sıçrama (> %5,15) olasılığını canlı tutmaktadır.

S&P 500 & Nasdaq Eğilimi	Yıl sonu dalgalı konsolidasyon; mega-cap ve yarı iletkenlerde seçici ayrışma	2026-12-11	Nasdaq / S&P (PARTIALLY_VERIFIED)	Endeks düzeyinde sistemik çöküş yoktur; ancak bilançosu zayıf veya ağır CapEx açıklayan şirketler sert gap ile cezalandırılmaktadır (CRM -%10,36, GLXY -%10,93). 

Piyasa Genişliği & Likidite	Dar liderlik (AI altyapı/bellek vs zayıf yazılım/küçük ölçekli)	2026-12-11	NYSE / Nasdaq (PARTIALLY_VERIFIED)	Yüksek faiz ortamı küçük ölçekli ve kârsız şirketlerin (ABCL, RUN, ACHR) finansman maliyetini artırmaktadır.
Enerji & Emtia (Bakır / Uranyum / Alüminyum)	AI veri merkezi elektrik yükü yapısal olarak güçlü; uranyum (CCJ) ve alüminyum (CENX +52% YoY ciro) arz-talep destekli 
	2026-12-11	LME / Şirket Bilançoları (VERIFIED şirket bazında) 
	Elektrik şebekesi ve baz yük enerji yatırımları hızlanırken, bellek/bileşen enflasyonu son kullanıcı donanım üreticilerinin (SONO) marjını sıkıştırmaktadır. 

Makro Değerlendirme Özeti: Makro ortam "kriz" değil ancak yüksek iskonto oranı (%5 US10Y) ve 20 üzeri VIX nedeniyle seçici ve savunmacı bir görünüm sergilemektedir. Makro veriler tek başına alım sinyali değildir; ARFEZ v7.0 motor kilitleri açık olsaydı dahi agresif büyüme hisseleri yerine nakit akışı güçlü ve faiz korumalı varlıkları desteklerdi.


6. Piyasa Rejimi Analizi (ARFEZ v7.0 Bölüm 76.10A)
ARFEZ_AI_v7.0.md kanonik rejim hiyerarşisi (CRISIS_STRESS > TRANSITION > RISK_OFF/HIGH_VOLATILITY > NEUTRAL > RISK_ON) ve eşiklerine göre mevcut durum beş boyutta ayrıştırılmıştır: 


1.	Makro Rejim: Sıkı Finansal Koşullar / Geçiş (TRANSITION eğilimli). US10Y ~%5,00 seviyesinde ve FOMC sonrası 2027 faiz indirim beklentileri törpülenmiş durumdadır.
2.	Volatilite Rejimi: NEUTRAL / Yükselmiş Dikkat (VIX ≈ 20,5–20,6). Kanonik şartnamede HIGH_VOLATILITY_VIX = 25 ve CRISIS_VIX = 40 olarak tanımlanmıştır. VIX 20 üzerinde olmakla birlikte henüz kanonik 25 eşiğinin altındadır. (Not: Önceki raporlarda VIX > 20 nedeniyle gayriresmî olarak HIGH_VOLATILITY etiketi kullanılmışsa da, v7.0 YAML tablosundaki kesin eşik 25'tir). 
3.	Piyasa Yönü: Yatay / Seçici Ayrışma. Mega-cap platformlar (META) ve AI bellek/altyapı şirketleri tutunurken, zayıf rehberlik veren yazılımlar (CRM) ve borçlu/küçük ölçekliler satış baskısı altındadır. 
4.	Risk İştahı: Temkinli (RISK_OFF sınırında NEUTRAL / TRANSITION). Yatırımcılar yüksek F/K çarpanlı (DDOG) ve aşırı CapEx harcaması yapan (GOOGL, META) şirketlerde serbest nakit akışı (FCF) sorgulaması yapmaktadır. 
5.	Sektör Rotasyonu: Yüksek çarpanlı SaaS/uygulama yazılımından → düzenlenmiş elektrik altyapısına (ETR, AEE, XEL, LNT), endüstriyel otomasyon/bağlantıya (ITT) ve nakit üreten finansallara (COF, TPG) doğru savunmacı rotasyon gözlenmektedir. 
•	Kanonik Rejim Sonucu: CRISIS_STRESS tetikleyicileri (VIX > 40, S&P futures < -%3, kredi spread şoku vb. en az 2 kriter) gerçekleşmemiştir. Ancak HY OAS, 10Y-2Y spread ve breadth_pct serileri deterministik Python motoruna bağlanmadığı için (S_macro_regime ve S_cross_asset = NOT_COMPUTABLE), kanonik rejim sınıfı TRANSITION (Düşük Güven / RUNTIME_UNVERIFIED) olarak belirlenir.
7. Sektör Analizi ve Nedensellik Zinciri
ARFEZ v7.0 Bölüm 8.5 ve Bölüm 9 uyarınca sektörler "popülerlik" yerine Neden → Ekonomik Etki → Sektör → Şirket → Kâr → Nakit Akışı → Beklenti → Sermaye Akışı → Fiyat zinciri üzerinden incelenmiştir:


1.	Yapay Zekâ ve Yarı İletkenler (SKHY, MU, INTC, MCHP, SYNA):
o	Zincir: Büyük dil modeli eğitimi/çıkarımı → HBM bellek ve yüksek hızlı ara bağlantı talebi → MU ve SKHY gelir/kâr artışı → Ancak SKHY ADR likidite/tarih kısıtı (<252g) ve MU'nun 17.12.2026 bilançosu öncesi EARNINGS_BLACKOUT_DAYS = 5 yasağı kısa vadeli girişi kilitler. INTC ise +%17,1 hisse seyrelmesi ve negatif/zayıf kârlılık nedeniyle temel olarak zayıftır. 
o	Kritik Ayrım: AI sektörü büyümektedir; ancak sektördeki her şirket cazip değildir (INTC seyrelme riski, MU blackout/gap riski, SKHY evren kısıtı).
2.	Veri Merkezleri ve Donanım Altyapısı (CLS, CRWV, TTMI, GLXY):
o	Zincir: Hiper-ölçekleyici CapEx artışı (GOOGL 9A $131,95B, META FY26 $135–145B) → Sunucu montajı (CLS) ve yüksek yoğunluklu PCB (TTMI) siparişleri. Buna karşılık CRWV yüksek borç ve +%12,3 + yeni Aralık hisse seyrelmesi riski taşırken, GLXY kripto oynaklığı ve -%10,93 gap ile yüksek risk barındırmaktadır.
3.	Elektrik Üretimi, Şebeke Altyapısı ve Nükleer (ETR, XEL, AEE, LNT, OGE, CCJ):
o	Zincir: AI veri merkezlerinin 7/24 baz yük elektrik talebi → Regüle elektrik dağıtım şirketlerinin onaylı yatırım tabanı (RAB) ve CapEx planlarının büyümesi (XEL $70B plan, LNT $15,9B plan, AEE 2026 EPS rehberlik artışı, ETR %6 temettü artışı) → Öngörülebilir kâr ve temettü akışı. Mevcut portföydeki %100 teknoloji yoğunluğunu dengelemek için en avantajlı sektör grubudur. 
4.	Yazılım ve Bulut (GOOGL, META, DDOG, CRM, VRNS, PAYO):
o	Zincir: %5 US10Y faiz + kurumsal BT bütçelerinde AI odaklı kayma → Klasik lisanslı yazılımlarda büyüme yavaşlaması (CRM -%10,36 gap), yüksek SBC nedeniyle serbest nakit akışı erimesi (DDOG ve VRNS SBC/OCF %70–101) ve devlerde devasa AI CapEx nedeniyle FCF daralması (GOOGL, META).
5.	Endüstriyel Metaller ve Üretim (CENX, AA, ITT, BWA, ALH, SUNB):
o	Zincir: Enerji dönüşümü ve sanayi elektrifikasyonu → Alüminyum marj genişlemesi (CENX Q3 gelir +%52 YoY, $713M nakit; ancak 11-06 S-3ASR raf kaydı arz riski taşır) ve niş endüstriyel kârlılık (ITT, ALH).
6.	Finansallar ve GYO (COF, TPG, CG, CRBG, BGC, BXMT, BCBP):
o	Zincir: Yüksek faiz ortamı tüketici finansmanında net faiz marjını (COF NIM %8,41, CET1 %13,8) ve özel kredi/alternatif varlık ücretlerini (TPG +%43 FRE) desteklerken, ticari gayrimenkul (BXMT) ve küçük ölçekli bölgesel bankalar (BCBP — düşük likidite) üzerinde kredi kalitesi baskısı oluşturmaktadır.
8. Mevcut Portföyün Nihai Değerlendirmesi
A1'in 11.12.2026 Nasdaq kapanışları ve A4'ün ağırlık denetimi birleştirildiğinde mevcut portföyün tablosu şöyledir: 


•	Görünür ABD Portföy Büyüklüğü: $1.840,46 ($925,25 hisse MTM + $915,21 USD nakit = %49,73 nakit tamponu). (Genel toplam ₺107.844,26 ve -%87,48 satırı için RECONCILIATION_REQUIRED geçerlidir). 
•	Kritik Yapısal Bulgular:
1.	Tekil Pozisyon Sınırı İhlali (Bölüm 76.4): Dört hissenin tamamı (%11,25 – %14,82) hem genel %7 hem de Core %10 ağırlık tavanının üzerindedir. 
2.	Sektör ve Faktör Yoğunlaşması: Communication Services (GOOGL + META = %26,48) kanonik %25 sektör tavanını aşmaktadır. Ekonomik faktör bazında ise hisse portföyünün %100'ü AI/Teknoloji CapEx ve uzun vadeli faiz hassasiyetine maruzdur. 
3.	Bilanço ve Hukuk Riskleri (A1 Bulguları): GOOGL 9A CapEx'i ($131,95B) işletme nakit akışını aşmış olup DOJ antitröst yaptırım riski taşımaktadır. META FY26 $135–145B CapEx planı, $80,9B uzun vadeli borç ve $18,59B eyalet davaları yükümlülüğü açıklamıştır. DDOG ciro büyümesi (+%35,2 YoY) güçlü olsa da SBC/OCF oranı çok yüksektir. SKHY HBM talebiyle güçlü kâr üretse de ABD tarafında 1:10 ADS statüsünde ve <252 gün geçmişe sahiptir. 
9. Takip Listesi Evren ve Aday Değerlendirmesi (40 Yeni Sembol)
ARFEZ_AI_v7.0.md Bölüm 76.7 kanonik evren kapıları (NASDAQ / S&P 500, Fiyat >= $5,00, ADV_20 >= $20M, Geçmiş >= 252 işlem günü, ETF/ADR/FPI/OTC hariç, EARNINGS_BLACKOUT_DAYS = 5) uygulandığında 40 sembol dört gruba ayrılır: 


1.	Evren Dışı Kalanlar (UNIVERSE_OUT_OF_SCOPE / REJECT — 7 Sembol):
o	EMXC: ETF (iShares MSCI Emerging Markets ex China ETF) — Bölüm 76.7 gereği ETF'ler kapsam dışıdır. 
o	ACHR: Fiyat < $5,00 (~$3,22–$3,55) — MIN_PRICE_USD = $5.00 kesin eleme kuralı. 
o	CRWV, DPC, ACCV, YARW: 2025/2026 yeni kote/halka arz veya birleşme sonrası MIN_HISTORY_DAYS >= 252 işlem günü koşulunu sağlayamamaktadır. 
o	TE: Sembol kimliği / likidite ve PIT veri uyuşmazlığı (CONFLICT / ADR-kısıtlı yapı) nedeniyle evren dışı. 
2.	Likidite / Hacim Eşiği Riski Taşıyanlar (PENDING_UNIVERSE_VALIDATION / WAIT("DATA_QUALITY") — 3 Sembol):
o	BCBP: Küçük ölçekli bölgesel banka; günlük dolar hacmi (~$1,7M) kanonik MIN_ADV_USD = $20M eşiğinin çok altındadır (REJECT adayı, kesin 20G ADV serisiyle teyit edilmeli).
o	ABCL, SUNB: Düşük/belirsiz ADV_20 likidite serisi nedeniyle 20 günlük ortalama dolar hacmi doğrulanmadan işleme alınamaz.
3.	Olay / Bilanço Kara Liste Kilidi (WAIT("EVENT_OR_REGIME_LOCK") — 1 Sembol):
o	MU: Temel ve evren koşulları güçlü olmakla birlikte 17 Aralık 2026 bilanço açıklaması nedeniyle EARNINGS_BLACKOUT_DAYS = 5 iş günü yasağı kapsamındadır; ayrıca yakın dönemde -%6,18 fiyat gap'i oluşmuştur. 
4.	Evren Uygunluğu Ön Doğrulanmış Olup Veri/Motor Kilidi Bekleyenler (ELIGIBLE_CORE / PENDING_UNIVERSE_VALIDATION → WAIT — 29 Sembol):
o	Savunmacı Altyapı / Elektrik (Portföy Çeşitlendirmesi İçin En Uygun Grup): ETR, XEL, AEE, LNT, OGE. 
o	Sanayi, Malzeme & Teknoloji Donanım: ITT, CLS, TTMI, BWA, ALH, CENX, AA, CCJ. 
o	Yarı İletken & Yazılım: INTC, MCHP, SYNA, CRM, VRNS, SONO. 
o	Finansal & FinTech: COF, TPG, CG, CRBG, BGC, GLXY, NATL, PAYO, BXMT, RUN (Not: GLXY XBRL/kripto oynaklığı ve RUN $15,27B proje borcu nedeniyle yüksek risklidir). 
o	Bu 29 sembolün tamamında 252G OHLCV serisi, XBRL borç/faiz alanları ve deterministik ARFEZ_Score eksik olduğu için kanonik karar WAIT("DATA_QUALITY") & WAIT("COLD_START_LOCK") şeklindedir. 
10. AL Kararları
•	Bugün Üretilen BUY / BUY_CANDIDATE Sayısı: 0 (SIFIR).
•	Kanonik Gerekçe:
1.	CALIBRATION_MODE = COLD_START ve MANUAL_PORTFOLIO kuralları gereği tüm yeni alım adayları WAIT("COLD_START_LOCK") altındadır (Bölüm 75.2). 
2.	Deterministik Python puanlama ve olasılık motoru çalıştırılamadığından (RUNTIME_UNVERIFIED) zorunlu ARFEZ_Score >= 55 ve kalibre Confidence (DIR >= 60, RET >= 55, CLS >= 65) kapıları açılamamaktadır (Bölüm 74 İlke 4 & Bölüm 77 Adım 6–7). 
3.	Açık pozisyonlara ek alım (GOOGL, DDOG, META, SKHY) ise ENABLE_PYRAMIDING = false kilidi ve mevcut %7 ağırlık limitlerinin halihazırda aşılmış olması nedeniyle kesin olarak yasaktır (HOLD("PYRAMIDING_DISABLED_PHASE_1")). 
4.	Koşullu Gelecek Notu (Emir Değildir): Sistem ileride CALIBRATED moda geçer, Python motoru çalıştırılır ve 252G PIT verileri tamamlanırsa; mevcut portföyün %100 teknoloji konsantrasyonunu kırmak adına ilk incelenecek adaylar ETR, AEE, XEL ve ITT olacaktır. 
11. SAT / HOLD / TRIM / EXIT Kararları
ARFEZ_AI_v7.0.md Bölüm 79–80 ve MANUAL_PORTFOLIO kuralları gereği hiçbir pozisyon otomatik kapatılamaz; tüm açık pozisyonlar için kanonik durum HOLD (Zorunlu Mutabakat ve Manuel İzleme) olarak belirlenmiştir: 

Sembol	Kanonik Karar	Şartname Kodu / Gerekçe	Teknik ve Risk Notu
GOOGL	HOLD	PYRAMIDING_DISABLED_PHASE_1 / RUNTIME_UNVERIFIED 
	Ağırlık %14,82 (> %7 ve > %10 ihlali). 9A CapEx ($131,95B) > OCF ve DOJ antitröst riski mevcut. Deterministik ATR/Chandelier hesaplanamadığı için otomatik TRIM/EXIT üretilmez; kullanıcı broker ekstresinden maliyet/stop mutabakatı yapmalıdır. 

DDOG	HOLD	PYRAMIDING_DISABLED_PHASE_1 / RUNTIME_UNVERIFIED 
	Ağırlık %12,54 (> %7 ihlali). Yüksek ciro büyümesine (+%35,2) karşın yüksek SBC ve %5 US10Y faiz hassasiyeti mevcut. Deterministik Exit_Risk_Score hesaplanamadığından HOLD korunur. 

META	HOLD	RECONCILIATION_REQUIRED / PYRAMIDING_DISABLED_PHASE_1 
	Ağırlık %11,66 (> %7 ihlali). Kesirli pay (~0,31 pay) ve maliyet mutabakatı tamamlanmadan mekanik satış kararı üretilemez. 

SKHY	HOLD	UNIVERSE_SCOPE_UNKNOWN / RUNTIME_UNVERIFIED 
	Ağırlık %11,25 (> %7 ihlali). A1 tarafından 1:10 ADS olarak doğrulandı; ancak giriş maliyeti, HWM ve ATR(14) PIT serisi doğrulanmadığı için kanonik Profit Floor (R_gain >= 2.0R) motor çıktısı NOT_COMPUTABLE durumundadır. 

(Not: Bölüm 87.3 disiplin ilkesi uyarınca, kullanıcı broker mutabakatını ve deterministik stop/ATR hesabını tamamladığında ilk öncelikli portföy risk azaltım adayları Communication Services sektör aşımını (%26,48 > %25) gidermek adına GOOGL/META ve yüksek faiz/değerleme hassasiyeti nedeniyle DDOG'dur.) 


12. Giriş, Stop-Loss ve Kâr-Al Durumu
A3 (14122026_QWEN.md) denetimiyle tam mutabakat halinde, bugün hiçbir sembol için sayısal giriş, stop-loss veya kâr-al fiyatı üretilmemiştir (NOT_COMPUTABLE): 


•	Teknik Giriş Seviyesi: Yeni alımlar COLD_START_LOCK ve DATA_QUALITY nedeniyle kapalı olduğundan NOT_APPLICABLE. 
•	ATR Tabanlı Initial Stop (2 × ATR_14): 44 sembolün hiçbirinde PIT doğrulanmış 14 günlük ATR(14) serisi ve kesin avg_entry_price mutabakatı bulunmadığından NOT_COMPUTABLE. 
•	Yapısal Stop (Higher-Low) & Chandelier Exit (22G HWM - M × ATR_14): ENABLE_CHANDELIER_EXIT=true olmakla birlikte 22 günlük HWM (High-Water Mark) ve ATR_14 serileri eksik olduğundan NOT_COMPUTABLE. Stop monotonluğu (Stop_t >= Stop_{t-1}) ancak geçmiş current_stop_level kaydı sağlandığında uygulanabilir. 
•	Profit Floor (R_gain >= 1.0R başabaş, >= 2.0R kâr tabanı): ENABLE_PROFIT_FLOOR=true olmakla birlikte başlangıç risk birimi ($R = \text{Entry} - \text{Initial\_Stop}$) hesaplanamadığından NOT_COMPUTABLE. 
•	Kâr-Al Seviyeleri (TP1 / TP2): Faz-1 kilidi ENABLE_ASYMMETRIC_TPSL=false aktif olduğundan asimetrik TP/SL kuralları kapalıdır. 
•	Uyarı: Eski 04.12.2026 / 10.12.2026 oturum notlarında geçen manuel stop rakamları (GOOGL $261,69, DDOG $175,38, SKHY $119,22 vb.) güncel 14.12.2026 PIT verisi ve Python motoru ile doğrulanmadığı için geçerli emir seviyesi olarak kullanılmamalıdır. 
13. Portföy Risk ve Kill Switch Değerlendirmesi
A4 (Markdown 14122026_ZAI.md) raporunun bağımsız denetimi sonucunda portföy risk durumu aşağıdaki gibidir: 

Risk Metriği	Kanonik Limit (ARFEZ v7.0)	Mevcut Durum / Hesaplama Sonucu	Denetim Statüsü
Görünür ABD Equity & Nakit	Mutabakatlı bakiye zorunlu	$1.840,46 ($925,25 hisse + $915,21 nakit = %49,73 nakit) vs beyan ₺107.844,26 
	RECONCILIATION_REQUIRED
Tek Pozisyon Ağırlığı	Genel %7,0 / Core %10,0 
	GOOGL %14,82, DDOG %12,54, META %11,66, SKHY %11,25 — 4/4 İhlal 
	BREACH_DETECTED
Sektör Konsantrasyonu	Maks. %25,0 
	Communication Services (GOOGL + META) = %26,48 — İhlal 
	BREACH_DETECTED
Ekonomik Faktör Yoğunlaşması	Maks. %30,0 
	Yatırılan hisse sermayesinin %100'ü (toplam equity'nin %50,27'si) AI/Teknoloji faktöründe 
	BREACH_DETECTED
60 Günlük Korelasyon Matrisi	Python runtime hesaplaması	Ham 60G getiri serisi ve Python motoru yok 
	NOT_COMPUTABLE
252G Tarihsel VaR (%95/%99) & ES	Tarihsel simülasyon (Parametrik yasak)	252G portföy getiri serisi ve Python motoru yok 
	NOT_COMPUTABLE
Pozisyon Boyutlandırma (Q_final)	$\min(Q_{\text{planned}}, Q_{\text{gap}}, Q_{\text{liq}})$	Geçersiz/eksik stop ve ADV girdisi nedeniyle sıfır pozisyon üretilir (Bölüm 73.2) 
	NOT_COMPUTABLE
Kill Switch Durumu (Bölüm 80)	5-Durumlu Makine (NORMAL..LATCHED)	Günlük görünür P&L -$17,73 (-%0,96 — eşik altı), ancak geçmiş running_peak ve -%87,48 satırı belirsiz 
	NOT_INDEPENDENTLY_VERIFIED
14. 1D / 5D / 20D Görünüm (Kanonik Ufuklar)
ARFEZ_AI_v7.0.md Bölüm 74 İlke 4 ve Bölüm 78.5 uyarınca, kalibre ML/istatistiksel tahmin motoru çalışmadığından (RUNTIME_UNVERIFIED) hiçbir sembol için nokta fiyat hedefi, yüzde getiri tahmini veya P10 / P50 / P90 bandı üretilmemiştir (NOT_AVAILABLE). Yalnızca yapısal rejimsel görünüm sunulmaktadır: 


•	1D (14 Aralık 2026 Pazartesi Seansı): Hafta sonu sonrası ABD piyasa açılışında makro tahvil faizleri (US10Y ~%5,00) ve MU gibi bilanço haftasına giren yarı iletkenlerdeki pozisyonlanma belirleyici olacaktır. Tüm sistem WAIT modundadır.
•	5D (14–18 Aralık 2026 Haftası): 17 Aralık 2026 MU bilançosu yarı iletken/HBM kompleksi (MU, SKHY, CLS) için ana volatilite katalizörüdür. Makro tarafta enflasyon verileri tahvil getirilerinde yön tayin edecektir.
•	20D (Aralık Sonu – Ocak Başı Penceresi): Yıl sonu portföy dengelemeleri (rebalancing) ve yeni yıl bütçe/CapEx beklentileri öne çıkacaktır. GOOGL ve META'nın yüksek AI CapEx harcamalarına karşın nakit akışı disiplini, ETR/AEE/XEL gibi regüle elektrik şirketlerine kıyasla göreceli performansı belirleyecektir.
15. 3M Kanonik Dışı Senaryolar (NON_CANONICAL_HORIZON)
ARFEZ_AI_v7.0.md Bölüm 78.5 gereği 3 aylık ufuk kanonik sinyal/olasılık üretimi dışındadır; yalnızca bağlamsal senaryo çerçevesi olarak sunulur: 


•	Ana / Temel Bağlam (Yapışkan Faiz & Seçici AI Altyapı Büyümesi): US10Y %4,75–%5,15 bandında dengelenirken yapay zekâ yatırımları yazılımdan fiziksel altyapıya (elektrik şebekesi ETR, XEL, AEE; sunucu donanımı CLS; nükleer yakıt CCJ) kaymaya devam eder. Mevcut portföydeki %49,73 USD nakit tamponu volatiliteye karşı koruma sağlar. 
•	Olumlu Bağlam (Dezenflasyon & Faiz Gevşemesi): ABD enflasyonunun soğuması ve US10Y'nin %4,60 altına gerilemesi durumunda uzun vadeli nakit akışlı teknoloji hisseleri (GOOGL, META, DDOG) yeniden değerleme (re-rating) desteği bulur.
•	Olumsuz Bağlam (Enflasyon Sıçraması & Kredi/Likidite Sıkılaşması): US10Y'nin %5,25 üzerine çıkması ve VIX'in >25–30 bölgesine sıçraması halinde yüksek çarpanlı (DDOG) ve yüksek CapEx/borçlu teknoloji pozisyonlarında sert geri çekilme yaşanır. 
16. Veri Eksikleri ve Hesaplanamayan Alanlar
Aşağıdaki alanlar kanonik şartname gereği kesinlikle tahminle doldurulmamış ve ilgili durum kodlarıyla işaretlenmiştir:


•	RUNTIME_UNVERIFIED (Çalıştırılamayan Motorlar): scoring_engine.py, sell_engine.py, Forecast Engine (P10/P50/P90, kalibre DIR/RET/CLS olasılıkları), 252G Tarihsel VaR/ES, 60G Korelasyon Matrisi ve Q_planned / Q_gap / Q_liq / Q_final boyutlandırma motoru. 
•	NOT_COMPUTABLE (Eksik Seri Nedeniyle Hesaplanamayan Metrikler): Tüm 44 sembol için ARFEZ_Score, S_fund_growth, S_fund_health, S_macro_regime, S_cross_asset, Exit_Risk_Score, ATR(14), Chandelier Exit, Profit Floor, R_gain, ADV_20 kesin dolar hacmi ve HY_OAS kredi spread skoru. 
•	MISSING / STALE (Birincil Veri Eksikleri):
o	Kullanıcı portföyü için kesin pay adetleri, işlem tarihleri, komisyon kayıtları, geçmiş running_peak (HWM) ve ₺107.844,26 vs $1.840,46 mutabakat ekstresi. 
o	Bazı şirketlerde (ETR, LNT, AEE, CENX, RUN) XBRL API'den çekilen eski çeyrek (Q1/Q2 STALE) borç, faiz gideri veya CapEx etiketleri. 
o	GLXY ve SKHY için tam ABD GAAP XBRL finansal tabloları. 
17. Şartname Çelişkileri ve Açık Konular
ARFEZ_AI_v7.0.md içindeki çözülmemiş şartname çelişkileri ve onay bekleyen maddeler hiçbir şekilde kendiliğinden çözülmemiş, olduğu gibi koruma altına alınmıştır: 
1.	SC-001 (ACTIVE_SPEC_CONFLICT — Spread_avg Proxy Çelişkisi): Bölüm 79.2 (0.10 × Range) ile Bölüm 79B.1/EK-F (Range) arasında L1 NBBO yokluğunda OHLCV spread proxy formülünde 10 katlık fark bulunmaktadır. L1 NBBO verisi gelene kadar uygulanmamıştır. 
2.	SC-002 (ACTIVE_SPEC_CONFLICT — Haftalık -%10 Kayıp Eşiği): Bölüm 76.5'teki haftalık -%10 yapısal alarmı, Bölüm 80 kanonik Kill Switch durum geçiş tablosunda açık geçiş tetikleyicisi olarak yer almamaktadır. Otomatik geçiş kuralı gibi uygulanmamıştır. 
3.	OWNER_DECISION_REQUIRED Maddeleri (Aktif Kural Gibi Uygulanmadı):
o	AK-04: 5 günlük repeat-cap taslağı (pasif). 
o	AK-05: Piramitleme kalıcı norm taslağı (ENABLE_PYRAMIDING=false güvenli kilidi geçerli). 
o	AK-06: Watchlist farkları, $5 altı eleme, SKHY 1:10 ADS ve kullanıcı ekstresi canlı mutabakat zorunluluğu. 
o	AK-07: close_unadjusted + close_split_adjusted çift alan ve MAD_60 eşikleri taslağı. 
18. Nihai Karar Tablosu (44 Sembol Tam Kapsam)
Sembol	Mevcut / Yeni	Evren Statüsü	Ajanların Ortak Görüşü	Gemini Kararı	Gerekçe	Veri Kalitesi
GOOGL	Mevcut	ELIGIBLE_CORE	Güçlü ciro (+%24,7), ağır AI CapEx ($131,95B > OCF), ağırlık %14,82 (>%7 limit)	HOLD	ENABLE_PYRAMIDING=false, RUNTIME_UNVERIFIED (ATR/stop motoru kapalı); ağırlık ihlali & DOJ riski nedeniyle yakın izleme	PARTIALLY_VERIFIED (SEC/Nasdaq VALID; portföy lot/stop MISSING)
DDOG	Mevcut	ELIGIBLE_CORE	Güçlü büyüme (+%35,2), yüksek SBC/OCF, ağırlık %12,54 (>%7 limit)	HOLD	ENABLE_PYRAMIDING=false, RUNTIME_UNVERIFIED; yüksek faiz/çarpan hassasiyeti nedeniyle öncelikli risk izleme adayı	PARTIALLY_VERIFIED (SEC/Nasdaq VALID; portföy lot/stop MISSING)
META	Mevcut	ELIGIBLE_CORE	Güçlü temel kârlılık, yüksek FY26 CapEx ($135–145B) & hukuki risk, ağırlık %11,66	HOLD	RECONCILIATION_REQUIRED (kesirli pay/maliyet mutabakatı eksik) + PYRAMIDING_DISABLED_PHASE_1	CONFLICT (Nasdaq VALID; kullanıcı maliyet/pay mutabakatı eksik)
SKHY	Mevcut	PENDING_UNIVERSE_VALIDATION	Güçlü HBM kârlılığı; Citibank 1:10 ADS ve <252g geçmiş nedeniyle Core Universe dışı	HOLD	Mevcut pozisyon korunur; ek alım yasak; Profit Floor için giriş/HWM/ATR motoru NOT_COMPUTABLE	PARTIALLY_VERIFIED (SEC 6-K/ADS VALID; <252g & lot eksik)
MU	Yeni	ELIGIBLE_CORE	Güçlü AI/HBM temelleri; 17.12.2026 bilançosu ve -%6,18 gap nedeniyle kilitli	WAIT	EARNINGS_BLACKOUT_DAYS = 5 (17.12 bilanço kilidi) + COLD_START_LOCK + RUNTIME_UNVERIFIED	PARTIALLY_VERIFIED (SEC/Nasdaq VALID; 252G OHLCV MISSING)
CRM	Yeni	ELIGIBLE_CORE	Zayıf rehberlik sonrası -%10,36 sert gap ve momentum bozulması	WAIT	COLD_START_LOCK + DATA_QUALITY + yakın dönem sert negatif fiyat gap'i	PARTIALLY_VERIFIED (SEC/Nasdaq VALID; 252G OHLCV MISSING)
COF	Yeni	ELIGIBLE_CORE	Güçlü NIM (%8,41), CET1 (%13,8) ve $2,6B geri alım; deterministik skor eksik	WAIT	COLD_START_LOCK + DATA_QUALITY (252G OHLCV & ARFEZ_Score yok)	PARTIALLY_VERIFIED (SEC/Nasdaq VALID; 252G OHLCV MISSING)
ETR	Yeni	ELIGIBLE_CORE	Regüle elektrik altyapısı, %6 temettü artışı, AI veri merkezi yük katalizörü	WAIT	Temel/sektörel açıdan en güçlü çeşitlendirme adayı; ancak COLD_START_LOCK & XBRL Q3/OHLCV eksiği nedeniyle WAIT	PARTIALLY_VERIFIED (Nasdaq/IR VALID; XBRL Q3 STALE, OHLCV MISSING)
SUNB	Yeni	PENDING_UNIVERSE_VALIDATION	Sunbelt Rentals; kotasyon ve ADV_20 >= $20M likidite doğrulaması eksik	WAIT	WAIT("DATA_QUALITY") & PENDING_UNIVERSE_VALIDATION + COLD_START_LOCK	MISSING (PIT finansal ve 252G OHLCV/ADV MISSING)
CCJ	Yeni	ELIGIBLE_CORE	Nükleer/uranyum veri merkezi enerji teması güçlü; kısa vadeli çarpan ve OHLCV eksik	WAIT	COLD_START_LOCK + DATA_QUALITY (252G OHLCV, ATR ve XBRL seri eksik)	PARTIALLY_VERIFIED (Nasdaq VALID; XBRL/OHLCV MISSING)
CRWV	Yeni	UNIVERSE_OUT_OF_SCOPE	Yeni kote/halka arz (<252 işlem günü) + +%12,3 hisse seyrelmesi	REJECT	Bölüm 76.7 MIN_HISTORY_DAYS >= 252 kuralını sağlamıyor (UNIVERSE_OUT_OF_SCOPE)	PARTIALLY_VERIFIED (Halka arz tarihi <252g kanıtlı)
ITT	Yeni	ELIGIBLE_CORE	Endüstriyel üretim/bağlantı; S&P/NYSE uygun ancak nicel/teknik motor yok	WAIT	COLD_START_LOCK + DATA_QUALITY (252G OHLCV ve ARFEZ_Score eksik)	PARTIALLY_VERIFIED (SEC/Nasdaq VALID; 252G OHLCV MISSING)
LNT	Yeni	ELIGIBLE_CORE	Regüle elektrik ($15,9B CapEx planı, Q3 EPS +%36); S-3ASR raf kaydı mevcut	WAIT	COLD_START_LOCK + DATA_QUALITY (XBRL Q3 ayrıştırması STALE, OHLCV MISSING)	PARTIALLY_VERIFIED (IR/Nasdaq VALID; XBRL Q3 STALE)
CG	Yeni	ELIGIBLE_CORE	Carlyle Group; özel sermaye/alternatif varlık, tam OHLCV/skor eksik	WAIT	COLD_START_LOCK + DATA_QUALITY (252G OHLCV ve deterministik skor yok)	PARTIALLY_VERIFIED (SEC/Nasdaq VALID; 252G OHLCV MISSING)
BWA	Yeni	ELIGIBLE_CORE	BorgWarner otomotiv parçaları; tam OHLCV/ADV ve nicel skor eksik	WAIT	COLD_START_LOCK + DATA_QUALITY (252G OHLCV ve ARFEZ_Score yok)	PARTIALLY_VERIFIED (SEC/Nasdaq VALID; 252G OHLCV MISSING)
TTMI	Yeni	ELIGIBLE_CORE	AI/savunma PCB talebi güçlü; yakın dönemde -%5,74/-%5,24 sert gap ve yüksek oynaklık	WAIT	COLD_START_LOCK + DATA_QUALITY + yakın dönem yüksek gap volatilitesi	PARTIALLY_VERIFIED (SEC/Nasdaq VALID; 252G OHLCV MISSING)
BGC	Yeni	ELIGIBLE_CORE	BGC Group finansal aracılık; tam OHLCV/ADV20 ve skor serisi eksik	WAIT	COLD_START_LOCK + DATA_QUALITY (252G OHLCV ve ARFEZ_Score yok)	PARTIALLY_VERIFIED (SEC/Nasdaq VALID; 252G OHLCV MISSING)
ALH	Yeni	PENDING_UNIVERSE_VALIDATION	Alliance Laundry; görece yeni kote/küçük ölçekli, 252G geçmiş ve ADV20 teyidi gerekli	WAIT	PENDING_UNIVERSE_VALIDATION (252G geçmiş & ADV20 kontrolü) + COLD_START_LOCK	PARTIALLY_VERIFIED (Nasdaq VALID; 252G/ADV MISSING)
GLXY	Yeni	ELIGIBLE_CORE	Kripto oynaklığı, yüksek beta, -%10,93 gap ve XBRL finansal eksikleri	WAIT	COLD_START_LOCK + DATA_QUALITY (XBRL MISSING, yüksek volatilite/gap)	PARTIALLY_VERIFIED (Nasdaq/10-Q özet VALID; XBRL MISSING)
NATL	Yeni	ELIGIBLE_CORE	NCR Atleos; kimlik doğrulandı ancak 252G OHLCV ve borç/skor serisi eksik	WAIT	COLD_START_LOCK + DATA_QUALITY (252G OHLCV ve deterministik skor yok)	PARTIALLY_VERIFIED (SEC/Nasdaq VALID; 252G OHLCV MISSING)
CENX	Yeni	ELIGIBLE_CORE	Q3 gelir +%52 YoY, $713M nakit; ancak 11-06 S-3ASR raf kaydı ve LME döngüselliği var	WAIT	COLD_START_LOCK + DATA_QUALITY (XBRL borç/faiz STALE, OHLCV MISSING)	PARTIALLY_VERIFIED (SEC 10-Q VALID; Debt/Int STALE)
ACCV	Yeni	UNIVERSE_OUT_OF_SCOPE	30 Eylül 2026 kote (<252 işlem günü) + fiyat mutabakat çelişkisi (>%0,20)	REJECT	Bölüm 76.7 MIN_HISTORY_DAYS >= 252 ihlali ve veri çelişkisi (CONFLICT)	CONFLICT (<252g kote tarihi kanıtlı)
SONO	Yeni	ELIGIBLE_CORE	Tüketici elektroniği; 10-K'da bellek maliyet enflasyonu marj baskısı uyarısı	WAIT	COLD_START_LOCK + DATA_QUALITY (252G OHLCV ve ARFEZ_Score yok)	PARTIALLY_VERIFIED (SEC 10-K VALID; 252G OHLCV MISSING)
RUN	Yeni	ELIGIBLE_CORE	Güneş enerjisi; $15,27B yüksek proje borcu ve XBRL CapEx/borç etiket karmaşası	WAIT	COLD_START_LOCK + DATA_QUALITY (XBRL IntExp MISSING, yüksek borç/faiz hassasiyeti)	PARTIALLY_VERIFIED (SEC 10-Q VALID; IntExp MISSING)
YARW	Yeni	UNIVERSE_OUT_OF_SCOPE	Kasım 2026 IEX yeni kote (<252 işlem günü) + fiyat çelişkisi (>%0,20)	REJECT	Bölüm 76.7 MIN_HISTORY_DAYS >= 252 ihlali (UNIVERSE_OUT_OF_SCOPE)	CONFLICT (<252g kote tarihi kanıtlı)
INTC	Yeni	ELIGIBLE_CORE	Yarı iletken dönüşüm; +%17,1 hisse seyrelmesi ve -%5,11 fiyat gap'i	WAIT	COLD_START_LOCK + DATA_QUALITY (252G OHLCV ve deterministik skor yok)	PARTIALLY_VERIFIED (SEC/Nasdaq VALID; 252G OHLCV MISSING)
XEL	Yeni	ELIGIBLE_CORE	Regüle elektrik ($70B CapEx planı, Q3 EPS $1,52); savunmacı sektör uyumu yüksek	WAIT	COLD_START_LOCK + DATA_QUALITY (252G OHLCV ve ARFEZ_Score eksik)	PARTIALLY_VERIFIED (SEC 10-Q/Nasdaq VALID; OHLCV MISSING)
MCHP	Yeni	ELIGIBLE_CORE	Yarı iletken/mikrodenetleyici; yüksek volatilite ve 252G OHLCV/skor eksiği	WAIT	COLD_START_LOCK + DATA_QUALITY (252G OHLCV ve deterministik skor yok)	PARTIALLY_VERIFIED (SEC/Nasdaq VALID; 252G OHLCV MISSING)
AEE	Yeni	ELIGIBLE_CORE	Regüle elektrik (FY26 EPS rehberliği $5,35–5,55'e yükseltildi); savunmacı aday	WAIT	COLD_START_LOCK + DATA_QUALITY (XBRL Q3 ayrıştırması STALE, OHLCV MISSING)	PARTIALLY_VERIFIED (IR/Nasdaq VALID; XBRL Q3 STALE)
CLS	Yeni	ELIGIBLE_CORE	AI sunucu/donanım üretimi güçlü; ancak mevcut portföy AI/tech faktörüyle yüksek korelasyonlu	WAIT	COLD_START_LOCK + DATA_QUALITY + portföy faktör yoğunlaşma riski	PARTIALLY_VERIFIED (SEC/Nasdaq VALID; 252G OHLCV MISSING)
EMXC	Yeni	UNIVERSE_OUT_OF_SCOPE	iShares MSCI Emerging Markets ex China ETF	REJECT	Bölüm 76.7 gereği ETF varlık sınıfı Core Universe dışındadır (UNIVERSE_OUT_OF_SCOPE)	VERIFIED (ETF statüsü kesin)
TPG	Yeni	ELIGIBLE_CORE	Alternatif varlık yönetimi (+%43 FRE, $86B kuru barut); 252G OHLCV/skor eksik	WAIT	COLD_START_LOCK + DATA_QUALITY (252G OHLCV ve ARFEZ_Score yok)	PARTIALLY_VERIFIED (SEC 10-Q/Nasdaq VALID; OHLCV MISSING)
CRBG	Yeni	ELIGIBLE_CORE	Corebridge Financial; hayat sigortası/emeklilik, 252G OHLCV ve skor eksik	WAIT	COLD_START_LOCK + DATA_QUALITY (252G OHLCV ve deterministik skor yok)	PARTIALLY_VERIFIED (SEC/Nasdaq VALID; 252G OHLCV MISSING)
OGE	Yeni	ELIGIBLE_CORE	OGE Energy regüle elektrik; savunmacı profil, 252G OHLCV ve skor eksik	WAIT	COLD_START_LOCK + DATA_QUALITY (252G OHLCV ve ARFEZ_Score yok)	PARTIALLY_VERIFIED (SEC/Nasdaq VALID; 252G OHLCV MISSING)
AA	Yeni	ELIGIBLE_CORE	Alcoa alüminyum; emtia döngüselliği yüksek, 252G OHLCV ve skor eksik	WAIT	COLD_START_LOCK + DATA_QUALITY (252G OHLCV ve deterministik skor yok)	PARTIALLY_VERIFIED (SEC/Nasdaq VALID; 252G OHLCV MISSING)
VRNS	Yeni	ELIGIBLE_CORE	Varonis siber güvenlik; yüksek SBC/OCF oranı, 252G OHLCV ve skor eksik	WAIT	COLD_START_LOCK + DATA_QUALITY (252G OHLCV ve ARFEZ_Score yok)	PARTIALLY_VERIFIED (SEC/Nasdaq VALID; 252G OHLCV MISSING)
DPC	Yeni	UNIVERSE_OUT_OF_SCOPE	Haziran 2026 kote (<252 işlem günü) + Q3 sonrası sert gap	REJECT	Bölüm 76.7 MIN_HISTORY_DAYS >= 252 ihlali (UNIVERSE_OUT_OF_SCOPE)	PARTIALLY_VERIFIED (<252g kote tarihi kanıtlı)
SYNA	Yeni	ELIGIBLE_CORE	Synaptics yarı iletken; negatif TTM GAAP F/K, 252G OHLCV ve skor eksik	WAIT	COLD_START_LOCK + DATA_QUALITY (252G OHLCV ve deterministik skor yok)	PARTIALLY_VERIFIED (SEC/Nasdaq VALID; 252G OHLCV MISSING)
ABCL	Yeni	PENDING_UNIVERSE_VALIDATION	AbCellera biyoteknoloji; düşük likidite (ADV_20 < $20M eşik riski) ve negatif kârlılık	WAIT	WAIT("DATA_QUALITY") & PENDING_UNIVERSE_VALIDATION (ADV_20 serisi eksik) + COLD_START_LOCK	PARTIALLY_VERIFIED (Nasdaq VALID; 20G ADV MISSING)
ACHR	Yeni	UNIVERSE_OUT_OF_SCOPE	Archer Aviation; hisse fiyatı < $5,00 (~$3,22–$3,55)	REJECT	Bölüm 76.7 MIN_PRICE_USD = $5.00 kesin alt sınır ihlali (UNIVERSE_OUT_OF_SCOPE)	VERIFIED (<$5,00 fiyat kanıtlı)
PAYO	Yeni	ELIGIBLE_CORE	Payoneer fintech (OCC banka ön onayı); 252G OHLCV ve deterministik skor eksik	WAIT	COLD_START_LOCK + DATA_QUALITY (252G OHLCV ve ARFEZ_Score yok)	PARTIALLY_VERIFIED (SEC/Nasdaq VALID; 252G OHLCV MISSING)
BXMT	Yeni	ELIGIBLE_CORE	Blackstone Mortgage Trust (ticari GYO); faiz/kredi riski yüksek, OHLCV/skor eksik	WAIT	COLD_START_LOCK + DATA_QUALITY (252G OHLCV ve deterministik skor yok)	PARTIALLY_VERIFIED (SEC/Nasdaq VALID; 252G OHLCV MISSING)
TE	Yeni	UNIVERSE_OUT_OF_SCOPE	Sembol kimliği / ADR-likidite kısıtı ve fiyat veri uyuşmazlığı (CONFLICT)	REJECT	Bölüm 76.7 PIT veri tutarlılığı ve ABD Core Universe koşulunu sağlamıyor	CONFLICT (Veri uyuşmazlığı kanıtlı)
BCBP	Yeni	PENDING_UNIVERSE_VALIDATION	BCB Bancorp; düşük günlük dolar hacmi (~$1,7M < $20M ADV eşiği) ve zarar	WAIT	WAIT("DATA_QUALITY") (MIN_ADV_USD = $20M ihlal adayı; kesin 20G ADV serisiyle kapatılmalı)	PARTIALLY_VERIFIED (Nasdaq VALID; 20G ADV MISSING)
19. Kaynakça ve PIT Kanıtları
1.	Bağlayıcı Şartname: ARFEZ_AI_v7.0.md — KISIM VI (Bölüm 73.2, 74 İlke 4, 75.2, 76.4, 76.5, 76.7, 76.8, 76.10A, 78.5, 78.6, 79–80, 87.3), EK-F, EK-J/EK-M ve AK-04..AK-10 hükümleri (Proje dosyaları deposu main dalı). 
2.	Ajan Raporları (Depo main Dalı):
o	14122026_CHADGPT.md (A0 Koordinasyon Raporu — PARTIAL_REVIEW) 
o	14122026_GOOGLE.md (A1 Birincil Şirket & SEC/Nasdaq Veri Raporu — asof_date: 2026-12-11 / decision_time: 2026-12-13T21:44:00Z) 
o	14122026_GOOGLE_2.md (A2 Nicel Analiz & Değerleme Denetim Raporu — asof_date: 2026-12-13) 
o	14122026_QWEN.md (A3 Teknik Analiz Raporu — asof_date: 2026-12-14, DELAYED_15M) 
o	Markdown 14122026_ZAI.md (A4 Portföy & Risk Analizi Raporu — asof_date: 2026-12-14, RUNTIME_UNVERIFIED) 
3.	Birincil Finansal ve Piyasa Kaynakları (A1 PIT Envanterinden Doğrulandı):
o	SEC EDGAR Submissions & XBRL CompanyFacts: [https://data.sec.gov/submissions/CIK](https://data.sec.gov/submissions/CIK){cik}.json ve [https://data.sec.gov/api/xbrl/companyfacts/CIK](https://data.sec.gov/api/xbrl/companyfacts/CIK){cik}.json (GOOGL CIK 0001652044, DDOG CIK 0001561550, META CIK 0001326801, SKHY CIK 0002120882 Form 6-K 0001193125-26-492655 ve ilgili ihraççılar, available_at <= 2026-12-13). 
o	Citibank Depositary Receipt Services (SKHY 1:10 ADS, CUSIP 78392B206): [https://depositaryreceipts.citi.com](https://depositaryreceipts.citi.com) (asof_date: 2026-12-11). 
o	Nasdaq Official Quote API (11.12.2026 Kapanışları): [https://api.nasdaq.com/api/quote/](https://api.nasdaq.com/api/quote/){SYM}/info?assetclass=stocks (asof_date: 2026-12-11, available_at: 2026-12-11T21:00:00Z). 
o	CBOE VIX & St. Louis Fed FRED (VIXCLS / DGS10): [https://fred.stlouisfed.org/series/VIXCLS](https://fred.stlouisfed.org/series/VIXCLS) ve [https://fred.stlouisfed.org/series/DGS10](https://fred.stlouisfed.org/series/DGS10) (asof_date: 2026-12-10 / 2026-12-11).
20. Denetim ve Güvenlik Beyanı
JSON
{
  "report_file": "14122026_GEMINI.md",
  "agent_id": "A5_GEMINI",
  "spec_version": "ARFEZ_AI_v7.0",
  "analysis_date": "2026-12-14",
  "decision_time_utc": "2026-12-13T22:07:00Z",
  "market_data_cutoff": "2026-12-11T21:00:00Z",
  "audit_status": {
    "ARFEZ_AI_v7.0.md": "VERIFIED",
    "14122026_CHADGPT.md": "PARTIALLY_VERIFIED",
    "14122026_GOOGLE.md": "VERIFIED",
    "14122026_GOOGLE_2.md": "NOT_COMPUTABLE",
    "14122026_QWEN.md": "NOT_COMPUTABLE",
    "Markdown 14122026_ZAI.md": "PARTIALLY_VERIFIED"
  },
  "security_locks": {
    "LIVE_EXECUTION_ALLOWED": false,
    "AUTO_EXECUTE_DEFAULT": false,
    "PHASE_1_CORE_ONLY": true,
    "ENABLE_PYRAMIDING": false,
    "ENABLE_ASYMMETRIC_TPSL": false,
    "ENABLE_CAPITAL_ROTATION": false,
    "ENABLE_S_VOLUME_INST": false,
    "ENABLE_S_VALUATION": false,
    "KELLY_ENABLED": false,
    "CALIBRATION_MODE": "COLD_START"
  },
  "runtime_status": "RUNTIME_UNVERIFIED",
  "github_write_claimed": false,
  "live_order_sent": false,
  "spec_conflicts_preserved": ["SC-001", "SC-002"],
  "owner_decision_items_preserved": ["AK-04", "AK-05", "AK-06", "AK-07"]
}
•	Beyan: Bu rapor yalnızca ARFEZ_AI_v7.0.md hükümleri doğrultusunda karar desteği amacıyla hazırlanmıştır. Proje dosyaları deposundaki hiçbir dosya değiştirilmemiş, depoya otomatik yazma iddiasında bulunulmamış, hiçbir canlı borsa emri iletilmemiş ve deterministik motor çalıştırılmadan hiçbir sayısal skor, stop veya fiyat hedefi uydurulmamıştır. 

