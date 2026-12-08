1. YÖNETİCİ ÖZETİ, MAKRO REJİM VE ARFEZ v7.0 FAZ-1 SİSTEM SINIRLARI
1.1. Güncel Makro Görünüm ve ARFEZ Rejim Sınıflandırması
S&P 500: 7 Aralık kapanışı 7.222,54 (-%1,02), 8 Aralık gün içi toparlanma denemesi ~7.244–7.259. Endeks hem 50-SMA (~7.328) hem de 200-SMA (~7.370–7.434) altında işlem görüyor; günlük RSI ~44,7 (nötr-zayıf).
Nasdaq Composite: 7 Aralık kapanışı 23.826,04 (-%1,5); AI altyapı harcamalarının (CapEx) geri dönüşüne dair artan sorgulama ve yılın son FOMC toplantısı öncesi baskı mevcut.
VIX / DXY / ABD 10Y: VIX 7 Aralık'ta 21,67–23,26 bandına yükseldi (< 25 HIGH_VOLATILITY_VIX eşiğinin altında, ancak gergin). ABD 10 yıllık tahvil faizi ~%4,98–4,99 ile psikolojik %5,0 sınırında; DXY ~104,43–104,68 ile güçlü/sıkı seyrini koruyor.
ARFEZ v7.0 Makro Rejim Tespiti (Bölüm 38.3, 76.11.1, 78A.6): S&P 500'ün hem 50-SMA hem 200-SMA altında olması ve VIX'in 21–23 bandına tırmanması nedeniyle aktif rejim TRANSITION (Dağıtım / Yüksek Temkin — RISK_OFF sınırında) olarak sınıflandırılır.
Aktif Rejim Parametreleri (76.11.1): M = 3.0 (Chandelier ATR çarpanı), α = 0.60 (Profit Floor kâr koruma oranı), trim_score = 65 (Exit_Risk_Score TRIM_25 eşiği), trim_25 (R) = 1.5.
Aktif S_Regime Puanı (78A.6): TRANSITION baz puanı 70 + S&P 500 < 50-SMA (+5) + negatif piyasa genişliği/baskı (+5) = 80 / 100 (VIX < 25 olduğundan +10 VIX modifikatörü henüz tetiklenmemiştir).
1.2. Bağlayıcı Güvenlik Kilitleri ve Çalışma Zamanı Şeffaflığı
Aktif 8 Güvenlik Kilidi (Bölüm 76.11.0): PHASE_1_CORE_ONLY = true, LIVE_EXECUTION_ALLOWED = false, AUTO_EXECUTE_DEFAULT = false, ENABLE_PYRAMIDING = false, ENABLE_ASYMMETRIC_TPSL = false, ENABLE_CAPITAL_ROTATION = false, ENABLE_S_VOLUME_INST = false, ENABLE_S_VALUATION = false.
Aktif Faz-1 SAT Motoru (SAT-W-2026-12-A — Normalize Edilmiş Ağırlıklar): S_Volume/Inst (0.22) ve S_Valuation (0.16) kapalı olduğundan Exit_Risk_Score yalnızca 3 aktif bileşen üzerinden (0.62 paydasına bölünerek) hesaplanır:
S_Trend = %45,16 (0.28 / 0.62), S_Momentum = %38,71 (0.24 / 0.62), S_Regime = %16,13 (0.10 / 0.62).
Çalışma Zamanı ve Veri Gerçeği (SON_TEKNIK_EKSIKLER_KAPATMA_RAPORU.md): Depoda henüz çalıştırılabilir Python kod modülü (0 .py dosyası), canlı GBDT ML tahmin motoru (P10/P50/P90, kalibre DIR/RET/CLS) ve L1 NBBO/XBRL akışı bulunmadığından (RUNTIME_UNVERIFIED / EXTERNAL_DATA_REQUIRED), hiçbir hisse için sahte ML olasılığı veya uydurma indikatör üretilmemiştir. Tüm kararlar doğrulanmış piyasa verisi + kanonik ARFEZ Faz-1 deterministik kuralları üzerinden verilmiş, eksik teknik/temel girdiler açıkça VERİ YETERSİZ olarak işaretlenmiştir.
1.3. Portföy Geneli Kritik Yapısal Bulgular
Aşırı Sektör/Faktör Yoğunlaşması (Bölüm 76.4 İhlali): ABD hisse portföyünüzün ($959,55) %100'ü (GOOGL, DDOG, META, SKHY) Yapay Zekâ / Teknoloji / Bulut / Yarı İletken faktöründedir ($1.583,27 toplam USD hesabının %60,6'sı). ARFEZ MAX_SECTOR_WEIGHT = %25 ve MAX_FACTOR_WEIGHT = %30 sınırlarının 2,4 katından fazla yoğunlaşma mevcuttur.
Parçalı Hisse (Fractional Share) ve Hesap Ölçeği Kısıtı (Bölüm 79.2): Hesabınızda parçalı hisse (DDOG ~1,38, META ~0,31, SKHY ~1,64) tutulmaktadır. Oysa ARFEZ v7.0 Bölüm 79.2 tam hisse yuvarlaması kullanır ve Q_final < 1 olduğunda POSITION_NOT_FEASIBLE döner; $1.583 portföyde %7 ($110,83)–%10 ($158,33) tavanı nedeniyle $160 üzeri hisseler (META, MU, GOOGL, ITT, CLS) ARFEZ tam hisse kuralına göre boyutlanamaz. Bu raporda hem katı ARFEZ tam-hisse kuralı hem de mevcut parçalı hesap gerçeğiniz ayrı belirtilmiştir.
Sermaye Rotasyonu (Bölüm 86): ENABLE_CAPITAL_ROTATION = false olduğundan azaltılan/satılan pozisyonlardan açığa çıkan nakit sistem kuralı gereği T-BILL_4W (CASH_DEFAULT) havuzuna park edilir; adaylarla çapraz kıyaslama yalnızca manuel analist değerlendirmesi niteliğindedir.
2. A. MEVCUT PORTFÖY KARARLARI
Portföy Özeti: USD Hisse Toplamı $959,55 (%60,6) + USD Nakit $623,72 (%39,4) = $1.583,27 | TRY Nakit ₺14,26 + ASELS (adet/maliyet bilgisi paylaşılmamış). (USD/TRY ≈ 51,05).
Hisse	Konum / Birim Notu	Günlük Sinyal	Haftalık Sinyal	Faz-1 Exit_Risk_Score (Tahmini)	Klasik Aktif Stop / Profit Floor	ARFEZ v7.0 & Nihai Karar
GOOGL	$286,93 / Ort. $284,32 (~1,00 pay, ~+%0,9)	ZAYIF / İZLE	NÖTR / BEKLE	~58 (ELEVATED / WATCH)	Stop: $279,50 (yapısal destek altı) / PF: Pasif (R_gain < 1)	TUT (SIKI STOP İLE İZLE — Yeni ekleme YASAK)
DDOG	$263,19 / Ort. $189,32 (~1,38 pay, ~+%1,0)	AL / GÜÇLÜ (yeni alım yok)	TOPARLANMA / TUT	~27 (LOW_RISK)	Stop: $180,00 (Stop_ATR, k=2) / PF: Pasif (R_gain < 1)	TUT (Tek ekleme yasağı: PYRAMIDING=false)
META	$205,30 / Ort. $659,80 (!Hisse başı maliyet! ~0,31 pay, ~-%1)	AL / GÜÇLÜ (yeni alım yok)	GÜÇLÜ / TUT	~20 (LOW_RISK)	Stop: $620,00 (SMA50/200 $625 altı) / PF: Pasif (R_gain < 1)	TUT (Portföydeki en sağlam teknik yapı)
SKHY	$204,12 / Ort. $127,52 (~1,64 ADS, ~-%2,2)	ZAYIF / SAT BASKISI	ZAYIF / KONSOLİDASYON	~56 (ELEVATED / WATCH) (+ <252g kapsam riski)	Stop: $121,98 (Stop_ATR) / Sert Kesici: $118,20	AZALT (%50) veya $121,98 SIKI STOP İLE ÇIK
ASELS	Adet ve maliyet EKSİK (~₺332–335,75)	NÖTR-ZAYIF	NÖTR / KONSOLİDASYON	FAZ-2 PASİF (Bölüm 76.10) + VERİ YETERSİZ	Hesaplanamıyor (maliyet/adet eksik)	ARFEZ KAPSAM DIŞI | Analist: TUT (₺320 destek; yeni alım BEKLE)
1) Alphabet Inc. (GOOGL — NASDAQ, SEC CIK 0001652044)
Pozisyon Durumu: Toplam değer $286,93, ortalama maliyet $284,32 (~1,00 tam hisse, yaklaşık %+0,5–0,9 başa baş seviyesinde).
Günlük Grafik ve Sinyal (ZAYIF / İZLE): Fiyat ~$285,68–287,75 bandında 20-EMA ($285,43) üzerinde tutunmaya çalışsa da 50-SMA (~$311–313) ve 200-SMA (~$335–336) altında orta vadeli düşüş dizilimindedir. RSI(14) 38–49 (zayıf-nötr), ADX 14–23 (trend gücü düşük), ATR(14) ~$2,25–2,48.
Haftalık Grafik ve Sinyal (NÖTR / BEKLE): $285–290 bandında taban arayışı; haftalık RSI ~52,4, MACD yatay/hafif negatif; $295 ve $311 bölgeleri güçlü direnç.
Güçleniyor mu / Zayıflıyor mu? Kısa vadede $280–285 destek bölgesinde tutunma çabası var ancak orta vadeli trend hâlâ zayıf (50/200-SMA altı).
Temel & Haber/Makro Yorumu: Google Cloud (+%103 YoY) ve Gemini 4 güçlü olsa da, Q3 hafif gelir ıskalaması, $195B–$205B dev AI CapEx harcamalarının serbest nakit akışını (FCF) daraltması ve hisse geri alımlarının duraklatılması fiyatı baskılıyor. P/E ~14,7–15x ile ucuz, yani Temel Tez Çöküşü (79A.3) yok; ancak piyasa CapEx geri dönüşünü bekliyor.
ARFEZ v7.0 Kararı (TUT — SIKI İZLEME / WATCH):
S_Trend ≈ 75 (50/200-SMA altı) × 0.4516 + S_Momentum ≈ 30 × 0.3871 + S_Regime 80 × 0.1613 ≈ 58,4 (ELEVATED / WATCH). 65 (TRIM_25) eşiğinin altında kaldığı ve fiyat tam $279,83–285 talep bölgesinde oturduğu için panik satışı yapılmaz.
Stop & Çıkış Planı: Klasik Stop_struct ($279,83 destek altı -$0,005*Entry ≈ $278,40–$279,50) kırılırsa EXIT. Ekleme ENABLE_PYRAMIDING = false nedeniyle YASAK. (Teknoloji ağırlığını düşürmek isterseniz parçalı AZALT yerine öncelikle destek korunup korunmadığı izlenmeli; 1 tam hisse olduğu için tam çıkış eşiği $279,50'dir.)
2) Datadog, Inc. (DDOG — NASDAQ, SEC CIK 0001561550)
Pozisyon Durumu: Değer $263,19, ortalama maliyet $189,32 (~1,38 hisse, başa baş / +%1).
Günlük Grafik ve Sinyal (GÜÇLÜ TOPARLANMA — Açık pozisyon için TUT): Kasım dibinden ($149,84) sert tepkiyle $191–193 bandına yükseldi. RSI(14) ~61,0, MACD pozitif, ADX ~26,5 (aktif trend), ATR(14) ~$4,66 (~%2,4 -> k = 2.0). 20-EMA üzerinde ve 200-SMA (~$190–204) eşiğinde güçleniyor.
Haftalık Grafik ve Sinyal (TOPARLANMA / AL EŞİĞİNDE): Haftalık 20-EMA geri kazanılıyor, haftalık MACD aşağıdan yukarı kıvrılarak erken boğa kesişimi sinyali veriyor.
Güçleniyor mu / Zayıflıyor mu? Net biçimde güçleniyor (yüksek beta ~2,26 ile güçlü ivme).
Temel & Haber/Makro Yorumu: Q3'te beklenti üstü sonuç (EPS $0,81 vs $0,64, gelir $1,20B / +%35 YoY), ~%80 brüt kâr marjı, pozitif FCF ve AI/LLM gözlemlenebilirlik talebi sağlam.
ARFEZ v7.0 Kararı (TUT / HOLD):
S_Trend ≈ 25, S_Momentum ≈ 10, S_Regime 80 -> Exit_Risk_Score ≈ 28 (LOW_RISK -> HOLD).
Stop & Profit Floor: Stop_ATR = 189,32 - 2,0 × 4,66 = $180,00 ($175 ana destek üstü, uyumlu). R_gain < 1.0 olduğundan Profit Floor henüz pasif. Açık pozisyona ekleme ENABLE_PYRAMIDING = false nedeniyle YASAK.
3) Meta Platforms, Inc. (META — NASDAQ, SEC CIK 0001326801)
! KRİTİK BİRİM VE MALİYET UYARISI: Tablonuzda Değer $205,30 görünürken Ortalama Maliyet $659,80 yazmaktadır. META'nın güncel piyasa fiyatı ~$650,60–658,65 bandındadır. Dolayısıyla $659,80 toplam pozisyon maliyetiniz değil, hisse başı birim maliyetinizdir! Hesabınızda yaklaşık 0,311–0,315 parçalı hisse bulunmaktadır (~0,315 × $659,80 ≈ $207,8 maliyet -> gerçekte yaklaşık -%1,2 ile başa baş arası, %68,9 zarar KESİNLİKLE değildir).
Günlük Grafik ve Sinyal (GÜÇLÜ / TUT): Fiyat (~$651–659) > 20-EMA > 50-SMA ($625,76) > 200-SMA ($626,61) — portföydeki tek tam boğa dizilimine sahip hisse! RSI ~60,8, MACD pozitif, ATR(14) kaynaklara göre ~$8,65 ile geniş seanslarda ~$20,06 (~%3,1) bandında.
Haftalık Grafik ve Sinyal (GÜÇLÜ / TUT): Yükselen haftalık 20-EMA üzerinde ve MACD pozitif; ana yükseliş trendi sağlam (yalnız CapEx artışları kaynaklı tarihsel uyumsuzluk riski izlenmeli).
Güçleniyor mu / Zayıflıyor mu? Yapısal olarak sağlam/güçlü, 4 ABD hissesi içinde göreceli lider.
Temel & Haber/Makro Yorumu: Q3 gelir +%26 YoY ($64,6B), 3,6 milyar+ günlük aktif kullanıcı, Muse Charm donanım lansmanı, trailing P/E ~21x makul. CoreWeave veri merkezi finansmanında $4,3B çip kontratı desteği yüksek CapEx taahhüdünü gösteriyor ancak kârlılık güçlü.
ARFEZ v7.0 Kararı (TUT / HOLD):
S_Trend ≈ 5, S_Momentum ≈ 15, S_Regime 80 -> Exit_Risk_Score ≈ 21 (LOW_RISK -> HOLD).
Stop & Profit Floor: SMA50/200 kümesi olan $624–626 hemen altı (Stop_struct ≈ $620,00; Stop_ATR geniş volatilite bazında ~$619,70 -> klasik aktif stop $620,00). Ekleme hem PYRAMIDING=false, hem %100 Tech yoğunluğu, hem de Q_final < 1 nedeniyle YASAK.
4) SK hynix Inc. ADS (SKHY — NASDAQ, SEC CIK 0002120882)
Pozisyon & Kimlik Notu: Değer $204,12, ortalama maliyet $127,52, 7 Aralık kapanışı $124,67 (-%5,78) -> yaklaşık 1,64 parçalı ADS (1 ADS = 0,1 KRX:000660, yaklaşık -%2,2 zarar). Not: 8 Aralık Seul seansında ana hisse (000660.KS) +%2,92 tepki verdi.
! ARFEZ v7.0 KAPSAM UYARISI: SKHY Nasdaq'a 10 Temmuz 2026'da listelendi (~105 işlem günü). Doğrudan Nasdaq ADS fiyat serisi MIN_HISTORY_DAYS >= 252 eşiğinin altındadır (76.7); yalnızca ana Kore verisiyle köprülenirse kalibre edilebilir.
Günlük Grafik ve Sinyal (ZAYIF / SAT BASKISI): Fiyat ($124,67) 50-SMA (~$126,97) ve 200-SMA (~$133,42) altında. RSI(14) ~48,8–49,9, ADX ~23,6, ATR(14) ~$2,77 (~%2,2 -> k = 2.0).
Haftalık Grafik ve Sinyal (ZAYIF / DÜŞEN KANAL): $199,87 zirvesinden gelen geri çekilme sonrasında alt destek bandını test ediyor; haftalık momentum henüz pozitife dönmedi.
Güçleniyor mu / Zayıflıyor mu? Kısa vadede zayıflıyor (7 Aralık'ta -%5,78 yüksek hacimli 13,56M satış); Kore seansında tepki çabası mevcut.
Temel & Haber/Makro Yorumu: HBM pazarında %56 pay, >%80 brüt marj, ~%74 faaliyet marjı ve ~4,8x F/K ile temel olarak çok güçlü görünse de, Aralık 2026'da bellek tedarik sürelerinin kısaldığına dair kanal kontrolleri, analist hedef indirimleri (Bernstein vb.) ve 17 Aralık Micron (MU) bilançosu öncesi döngüsel zirve korkusu baskı yaratıyor.
ARFEZ v7.0 ve Portföy Kararı (AZALT %50 veya SIKI STOP $121,98):
Faz-1 Exit_Risk_Score: S_Trend ≈ 70 (50-SMA altı, düşen kanal) × 0.4516 + S_Momentum ≈ 28 × 0.3871 + S_Regime 80 × 0.1613 ≈ 55,3 (ELEVATED / WATCH).
Neden AZALT Öneriliyor? Skor 55 bandında WATCH olsa da, (1) doğrudan ADS tarihçesi < 252 gün, (2) 7 Aralık'ta yüksek hacimli -5,78% kırılım geldi, (3) 17 Aralık MU bilançosu ikili gap riski taşıyor, (4) portföyün %100 Tech/AI riskini azaltmak için ilk nakde dönülebilecek aday budur.
Somut Eylem: Ya pozisyonun ~%50'sini (~0,82 ADS ≈ $102) azaltarak T-BILL_4W / savunmacı sektöre kaynak açın ve kalanını $121,98 (Stop_ATR = 127,52 - 2×2,77) stopuyla tutun; ya da $121,98 ($118,20 yapısal dip) kırıldığı anda %100 EXIT uygulayın.
5) ASELSAN (ASELS — BIST)
ARFEZ v7.0 Durumu: KAPSAM DIŞI (Bölüm 74 İlke 2 & Bölüm 76.10: BIST/TRY Faz-2 Pasif) + VERİ YETERSİZ (Adet, maliyet ve portföy ağırlığı bilginiz verilmediği için pozisyon riski, stop veya K/Z hesaplanamaz).
Ayrı Analist Değerlendirmesi (ARFEZ Motoru Dışında):
Fiyat & Teknik: 8 Aralık 2026 fiyatı ~₺332,00–335,75 (USD/TRY 51,05 ile ~$6,50–6,58). 50-SMA (~₺341,4–342,2) ve 200-SMA (~₺364,1–364,3) altında; 52 haftalık zirveden (₺449,41) ~%25 aşağıda, RSI 40–45 (nötr-zayıf) ve haftalık MACD sıkışmış yatay konsolidasyonda.
Temel: 9A26 cirosu ₺151,49 milyar, FAVÖK ₺40,56 milyar, net kâr ₺26,47 milyar, $20B–$23B bakiye sipariş (backlog) çok güçlü; P/E ~31,3x.
Analist Görüşü: Temel bozulma yok, ancak teknik olarak 50/200-SMA altında konsolide oluyor. Elinizde mevcutsa ₺320–325 bölgesi korunduğu sürece TUT, yeni ekleme için ₺342+ (50-SMA üstü kapanış) gelene kadar BEKLE.
3. GÜNLÜK VE HAFTALIK GRAFİK SİNYAL KARŞILAŞTIRMASI (UFUK ÇELİŞKİSİ)
Sembol	Günlük Sinyal	Haftalık Sinyal	Uyum Durumu	ARFEZ Yorumu
META	GÜÇLÜ (>EMA20>SMA50>SMA200)	GÜÇLÜ (>Haftalık EMA20)	Tam Uyum	Açık pozisyon + PYRAMIDING=false -> TUT
DDOG	GÜÇLÜ TOPARLANMA (RSI 61, MACD+)	TOPARLANMA (EMA20 geri alım)	Uyumlu	Güçlü momentum -> TUT (ekleme yok)
GOOGL	ZAYIF (<SMA50/200, EMA20 testi)	NÖTR-ZAYIF (<295 direnç)	Uyumlu Zayıf	Destek üstünde sıkı stop TUT (İZLE)
SKHY	ZAYIF (-%5,78, <SMA50/200)	DÜŞEN KANAL (<155 direnç)	Uyumlu Zayıf	AZALT (%50) veya $121,98 stop EXIT
ASELS	NÖTR-ZAYIF (<SMA50/200)	YATAY KONSOLİDASYON	Uyumlu Nötr	Faz-1 kapsam dışı -> BEKLE / TUT
ETR	AL ADAYI (>EMA20>SMA200>SMA50)	AL / GÜÇLÜ (MACD+, düşük vol)	Tam Uyum	En güçlü yeni alım adayı (Utilities)
LNT	AL ADAYI (>SMA50>SMA200)	AL / YENİ KESİŞİM (EMA20/MACD+)	Tam Uyum	2. en güçlü aday (küçük pozisyona uygun)
AEE	AL ADAYI (>=SMA50>SMA200, MACD+)	GÜÇLÜ / TUTARLI	Tam Uyum	Güçlü Utilities adayı (ETR/LNT ile aynı sektör!)
ITT	GÜÇLÜ AMA AŞIRI ALIM (RSI ~73)	GÜÇLÜ YÜKSELİŞ TRENDİ	Yüksek Momentum	$220–224 EMA20'ye düzeltmede PULLBACK ADAYI
XEL	NÖTR-AL (~SMA50>SMA200, MACD+)	GÜÇLÜ BOĞA (+6,6% satış)	Olumlu	$81 bandı kırılım/onayında alternatif Utility
CG	NÖTR-AL (~SMA50>SMA200, RSI 61)	DALGALI KARIŞIK (analist baskısı)	Zayıf Uyum	TRANSITION rejiminde BEKLE
VRNS	AŞIRI ALIM (RSI 71,6, >SMA50/200)	GÜÇLÜ TOPARLANMA	Aşırı Uzamış	Tech yoğunluğu + RSI>70 nedeniyle BEKLE
SONO	AŞIRI ALIM (RSI 74,6, +%20/ay)	TOPARLANMA	Parabolik Risk	Z_price uzama riski -> BEKLE
MU / CRM / COF / CRWV / INTC / TTMI	SAT / GÜÇLÜ DÜŞÜŞ (<<SMA50/200)	DÜŞÜŞ TRENDİ	Tam Uyum Zayıf	Pullback değil yapısal kırılım -> BEKLE
4. B. YENİ ALIM İÇİN EN GÜÇLÜ ADAYLAR (ARFEZ v7.0 EVRENİ İÇİNDEN)
Kritik Sistem Notu: ARFEZ v7.0'ın canlı GBDT ML tahmin motoru (P10/P50/P90, DIR/RET/CLS olasılıkları) çalışma zamanında yürütülmediği için (RUNTIME_UNVERIFIED), sistem resmi bir otomatik BUY_CANDIDATE emri üretmez (LIVE_EXECUTION_ALLOWED: false). Ancak tüm 76.7 evren kurallarını (NASDAQ + S&P 500, ≥$5, ≥$20M ADV, ≥252g), teknik/temel kriterleri (Bölüm 78) ve portföy çeşitlendirme ihtiyacını (%100 Tech yoğunluğunu kırma) aynı anda geçen en güçlü 4 somut aday aşağıdadır:
Sıra	Hisse & Sektör	Güncel Fiyat & 20G ADV	Teknik Durum (S_tech Bileşenleri)	Klasik Giriş / Stop (Bölüm 79.1)	Hedefler (TP1 / TP2) & Tahmini R/R	ARFEZ Portföy Uyumu ($623,72 Nakit İçin)
1	ETR (Entergy — NYSE, S&P 500, Utilities)	~$110,00 (~$375M ADV ✅)	Fiyat > EMA20 ($109,7) > SMA200 ($108,9) > SMA50 ($106,9); RSI 55,9, MACD +0,43, ATR14 ~$0,72 (%0,65)	Giriş: $109,00–110,50
Stop (Stop_struct/ATR uyumlu): $106,50 (50-SMA altı)	TP1: $115,50
TP2: $120,00
R/R: ~1 : 2,0–2,8	#1 Öneri: P/E ~17–19x, veri merkezi elektrik talebi, Tech ile sıfır korelasyon. 1 tam hisse ($110) = %6,95 ağırlık -> ARFEZ %7 ve Q_final >= 1 kurallarına birebir uyar!
2	LNT (Alliant Energy — NASDAQ, S&P 500, Utilities)	~$73,60 (~$202M ADV ✅)	Fiyat > SMA50 ($72,64) > SMA200 ($70,89); haftalık EMA20 bullish kesişim + MACD yukarı; RSI 53,8; IV30 %17,7	Giriş: $72,50–74,00
Stop: $69,80 (200-SMA $70,89 altı)	TP1: $78,80 (52w zirve)
TP2: $82,00
R/R: ~1 : 1,8–2,3	#2 Öneri: P/E ~20,5x, %5,4 gelir büyümesi, %3,0 temettü. 1–2 tam hisse ($73,6–$147,2) ile bütçeye en esnek uyan savunmacı aday.
3	AEE (Ameren Corp. — NYSE, S&P 500, Utilities)	~$113,31 (~$193M ADV ✅)	Fiyat >= SMA50 ($113,29) > SMA200 ($109,93); RSI 53–57, MACD pozitif; düşük beta	Giriş: $111,50–113,50
Stop: $108,50 (200-SMA $109,9 altı)	TP1: $120,00
TP2: $124,00
R/R: ~1 : 1,8–2,5	P/E ~19,5–20x, $38B+ altyapı planı, %8–10 EPS büyüme hedefi. Önemli: ETR, LNT, AEE aynı sektörde; MAX_SECTOR_WEIGHT %25 ve CORR > 0.75 nedeniyle sadece 1 tanesi seçilmelidir!
4	ITT (ITT Inc. — NYSE, S&P 500, Industrials)	~$231,10 (~$196M ADV ✅)	Fiyat > EMA20 ($223,7) > SMA50 ($204,2) > SMA200 ($201,0); MACD +3,79, ATR14 ~$2,06; ama RSI ~73 (aşırı alım!)	Geri Çekilme Bekle: $220,00–224,50 (EMA20 bölgesi)
Stop: $214,00	TP1: $245,00
TP2: $258,00
R/R: ~1 : 2,3–3,0	Q3 gelir +%44 YoY, güçlü sipariş defteri; Tech dışı en iyi endüstriyel büyüme. Kısıt: Mevcut ~$231 fiyatta 1 tam hisse portföyün %14,6'sı olur (%7–10 limitini aşar). Yalnızca geri çekilmede veya parçalı lot desteğiyle alınmalı.
(Not: XEL $80,91 fiyatıyla ETR/LNT/AEE'ye ikincil alternatif Utility adayıdır; 50-SMA ($80,88) üstünde kalıcılık teyit edildiğinde değerlendirilebilir. VRNS SaaS ARR +%42 ile güçlü bir siber güvenlik büyümesine sahip olsa da RSI ~71,6 aşırı alımı ve portföydeki %100 Tech yoğunluğunu daha da artırması nedeniyle şimdilik aktif alım listesine alınmamıştır.)
5. C. BEKLEMEYE ALINACAK HİSSELER (BEKLE — 19 ADAY)
Bu hisseler ARFEZ NASDAQ + S&P 500 evren şartlarını (≥$5, ≥$20M ADV, ≥252g) sağlasa da zayıf trend (50/200-SMA altı), bilanço blackout penceresi, aşırı uzama (RSI > 70) veya sektörel yığılma nedeniyle BEKLE durumundadır:
Hisse	Fiyat & Değişim Konumu	Günlük / Haftalık Sinyal	Neden BEKLE? (Tetik Koşulu)
MU	~$678–750 (<< SMA50 $847 / SMA200 $787)	SAT / Düşüş (RSI 43,9)	Analist not indirimleri, portföyde SKHY ile yüksek korelasyon (CORR>0.75) ve 17 Aralık bilançosu (5 günlük blackout penceresine giriyor).
CRM	~$180,21 (<< SMA50 $219 / SMA200 $198)	SAT / Aşırı Satım (RSI 29,6)	Zayıf RPO rehberliği sonrası sert düşüş; dip dönüş teyidi yok.
COF	~$177,09 (<< SMA50 $195 / SMA200 $198)	SAT / Aşırı Satım (RSI 22–30)	MACD derin negatif; finansallarda satış baskısı durulmadan alım yok.
CRWV	~$47,94 (<< SMA50 $61,5 / SMA200 $85,9)	DÜŞÜŞ (RSI 45,4)	Ağır borç/faiz yükü, OpenAI gelir endişeleri ve portföydeki META ile risk çakışması.
INTC	~$55,64 (< SMA50 $58,7 / SMA200 $62,8)	ZAYIF (RSI 40–43)	Son seansta ~%12 sert satış ve yüksek CapEx/uygulama riski.
MCHP	~$60,56 (> SMA50 $58,7 ama << SMA200 $67,2)	KARIŞIK (RSI 64,6)	Uzun vadeli 200-SMA altında; marj baskısı uyarısı sürüyor.
TTMI	~$65,43 (<< SMA50 $89,4 / SMA200 $124,9)	DÜŞÜŞ (RSI 43,3)	Son seansta -%7+ kırılım; AI donanım satış baskısı altında.
CENX	~$30,74 (< SMA50 $33,6 / SMA200 $47,8)	DÜŞÜŞ (RSI 41–50)	Ana ortalamaların belirgin altında.
RUN	~$7,10 (< SMA50 $7,75 / SMA200 $11,06)	DÜŞÜŞ (RSI 43,4)	Solar sektörü faiz (%5 10Y) hassasiyeti ve zayıf trend.
SYNA	~$115,25 (< SMA50 $116,5)	ZAYIF (RSI 38–43)	50-SMA altında zayıf momentum.
GLXY	~$9,91 (< SMA50 $11,81)	DÜŞÜŞ (RSI 34–40)	50-SMA altında kripto-beta baskısı (~$20M ADV sınırında).
SONO	~$18,49–19,00 (> SMA50 $17,95 > SMA200 $17,42)	AŞIRI ALIM (RSI 74,6)	1 ayda +%20 ralli sonrası Z_price uzama riski; 2027 bellek maliyeti baskısı -> geri çekilme bekle.
VRNS	~$49,78 (> SMA50 $49,5 > SMA200 $49,1)	AŞIRI ALIM (RSI 71,6)	SaaS ARR güçlü ama aşırı alım + portföyde %100 Tech yoğunlaşmasını artırır.
CG	~$39,2–40,9 (~SMA50 $40,0 / SMA200 $39,8)	KARIŞIK (RSI 61,1)	Güçlü Q3 gelirine rağmen UBS/BofA hedef indirim baskısı; 41,5+ hacimli kırılım bekle.
TPG	~$48,65 (> SMA50 $47,9 > SMA200 $46,1)	NÖTR-ZAYIF (RSI 40–46)	Fiyat ortalamalar üstünde olsa da momentum henüz 50 üstüne dönmedi.
BGC	~$11,17–11,60 (~SMA50 $11,51 / SMA200 $11,32)	NÖTR-OLUMLU (RSI 59,4)	50-SMA üzerinde net kapanış teyidi ve daha güçlü hacim beklenmeli.
BWA	~$51,48 (~SMA50 $51,0 / SMA200 $51,1)	YATAY (RSI 46,4)	Trend gücü zayıf, yatay bantta katalizör beklenmeli.
ABCL	~$11,41 (< SMA50 $11,6–12,2)	NÖTR-OLUMLU (RSI 57–65)	Zarar eden erken evre biyoteknoloji (S_fund negatif EPS kuralı riski) + 50-SMA altı.
PAYO	~$7,21 (~SMA50 $7,20 / SMA200 $7,17)	YATAY (RSI 55,9)	Sınırda likidite (~$22–25M ADV) ve yönsüz fiyat sıkışması.
XEL	~$80,91 (~SMA50 $80,88 > SMA200 $78,84)	NÖTR-OLUMLU (MACD+)	ETR/LNT/AEE gerisinde ikincil Utility adayı; 50-SMA üstü net ayrışma bekle.
(Not: Yukarıdaki tablo 19 + 1 (XEL) olmak üzere, 4 ana aday dışındaki tüm 20 geçerli evren hissesini kapsar; ETR, LNT, AEE, ITT ile birlikte toplam 24 geçerli Core evren hissesi eksiksiz değerlendirilmiştir.)
6. D. TAKİP LİSTESİNDEN ÇIKARILABİLECEK / ARFEZ KAPSAM DIŞI HİSSELER (18 SEMBOL)
ARFEZ AI v7.0 Bölüm 76.7 ve 76.7.1 kuralları gereği ana araştırma evreni dışında kalan (TAKİP DIŞI / KAPSAM DIŞI) 18 sembol:
Sembol	Şirket / Araç & Fiyat	Borsa / Durum	ARFEZ Eleme Kuralı	Kısa Teknik / Analist Notu
TE	T1 Energy (~$1,30–1,36)	NYSE (Non-S&P500)	MIN_PRICE_USD < $5.00 + NYSE S&P500 dışı	52w zirve $12,49'dan çöküş + SEC/muhasebe incelemesi riski -> Çıkarın.
ACHR	Archer Aviation (~$3,33)	NYSE (Non-S&P500)	MIN_PRICE_USD < $5.00 + NYSE S&P500 dışı	< SMA50 $4,13, RSI 42,5 -> Çıkarın.
GLD	SPDR Gold Shares (~$346,38)	NYSE Arca ETF	ETF_OUT_OF_CORE_UNIVERSE (76.7.1)	Hisse evreninden çıkarın (< SMA50 $362,9, RSI 48,2; yalnız makro altın göstergesi olarak izlenebilir).
EMXC	iShares EM ex China (~$84,80)	Nasdaq ETF	ETF_OUT_OF_CORE_UNIVERSE (76.7.1)	Hisse evreninden çıkarın (< SMA50 $92,85).
ACCV	Accelevation Holdings (~$10,14–11,29)	NASDAQ	MIN_HISTORY_DAYS < 252 (IPO 30 Eyl 2026)	~49 işlem günü var; tarihsel veri yetersiz.
DPC	DPC Holdings PLC (~$33,02)	NYSE (Non-S&P500)	NON_SP500_NYSE & < 252g (IPO 25 Haz 2026)	Hem S&P 500 dışı hem yeni halka arz.
SUNB	Sunbelt Rentals (~$82,15)	NYSE / LSE	NON_SP500_NYSE & < 252g (List. 2 Mar 2026)	S&P 500 dışı + < 252g (RSI 44,8).
YARW	Yarrow Bioscience (~$16,80)	NASDAQ	MIN_ADV_USD < $20M (~$2,2M ADV!)	Çok sığ mikro-cap biyoteknoloji -> Çıkarın.
BCBP	BCB Bancorp (~$9,15)	NASDAQ	MIN_ADV_USD < $20M (~$0,7M ADV!)	Çok sığ yerel banka (RSI 73) -> Çıkarın.
CLS	Celestica Inc. (~$205,10)	NYSE / TSX	NON_SP500_NYSE (76.7)	Ayrıca sert düşüş trendinde (< SMA50 $263 / SMA200 $307, RSI 36–46).
CCJ	Cameco Corp. (~$66,05)	NYSE / TSX	NON_SP500_NYSE (76.7)	Nükleer temel hikâye güçlü ancak evren dışı + teknik düzeltmede (< SMA50 $76 / SMA200 $98).
AA	Alcoa Corp. (~$36,15)	NYSE (Non-S&P500)	NON_SP500_NYSE (76.7)	< SMA200 $38,5–53,7, evren dışı.
BXMT	Blackstone Mortgage (~$10,53)	NYSE REIT	NON_SP500_NYSE (76.7)	< SMA50 $10,57 / SMA200 $10,79, RSI 41,6, zayıf ticari GYO.
ALH	Alliance Laundry (~$25,30–26,22)	NYSE (Non-S&P500)	NON_SP500_NYSE (76.7)	Evren dışı (ikincil halka arz baskısı altında).
CRBG	Corebridge Financial (~$34,74)	NYSE (MidCap 400)	NON_SP500_NYSE (76.7)	Evren dışı (yatay ~SMA50 $34,7).
OGE	OGE Energy (~$52,08)	NYSE (MidCap 400)	NON_SP500_NYSE (76.7)	Evren dışı (ATR/LNT/AEE S&P 500 Utility ikamesi var).
OGN	Organon & Co. (~$13,94)	NYSE (SmallCap 600)	NON_SP500_NYSE (76.7)	Evren dışı (RSI 62,8 kısa vadeli tepki).
NATL	NCR Atleos (~$49,86–50,02)	NYSE (Non-S&P500)	NON_SP500_NYSE (76.7)	Teknik olarak 52w zirvesinde güçlü ancak ARFEZ NASDAQ + S&P 500 evreni dışı.
7. E. PORTFÖY İÇİN GENEL KARAR (EYLEM PLANI)
Tutulacaklar (TUT):
META (~0,31 pay, hisse başı maliyet $659,80) — Portföydeki en sağlam teknik trend; $620,00 stopuyla TUT, ekleme yapma.
DDOG (~1,38 pay, maliyet $189,32) — Güçlü toparlanma ve temel ivme; $180,00 stopuyla TUT, ekleme yapma.
GOOGL (~1,00 pay, maliyet $284,32) — Destek üstünde; $279,50 katı yapısal stopuyla TUT (SIKI İZLE), aşağı kırılırsa çıkış yap.
ASELS (BIST Faz-2 kapsam dışı; adet/maliyet eksik) — Elde varsa ₺320–325 desteğinde TUT; yeni alım yapma.
Azaltılacaklar (AZALT):
SKHY (~1,64 ADS, maliyet $127,52) — < 252g ADS tarihçesi, -%5,78 yüksek hacimli 50-SMA kırılımı, 17 Aralık MU bilançosu riski ve %100 Tech yoğunluğu nedeniyle pozisyonun ~%50'sini (~0,82 ADS ≈ $102) azalt; kalan yarısını $121,98 ($118,20 yapısal dip) stopuyla koru.
Satılacaklar (SAT / EXIT Tetikleyicileri):
Şu an doğrudan zorunlu EXIT koşulunu kıran açık pozisyon yok; ancak SKHY < $121,98 (veya $118,20), GOOGL < $279,50, DDOG < $180,00, META < $620,00 günlük kapanışı gerçekleştiği anda ilgili pozisyon %100 SAT uygulanmalıdır.
ENABLE_CAPITAL_ROTATION = false gereği SKHY azaltımından/olası çıkışlardan gelen nakit otomatik olarak nakit rezerve (T-BILL_4W eşleniği) park edilir.
Yeni Alınabilecekler ($623,72 Mevcut USD Nakit Dağılımı):
En Öncelikli Kural: TRANSITION makro rejiminde ve portföyünüz zaten %100 Teknoloji iken yeni alımla Teknoloji eklemeyin!
Somut Tercih (Teknoloji Dışı Çeşitlendirme): Mevcut $623,72 USD nakdin tümünü birden değil, maksimum 1 adet savunmacı Utility hissesine ~%7–9 portföy ağırlığıyla (~$110–$147) tahsis etmek hem MAX_POSITION_WEIGHT (%7–10) hem Q_final >= 1 hem de sektör çeşitlendirmesiyle tam uyumludur:
Seçenek 1 (En Temiz Tam-Hisse Uyumu): 1 adet ETR (~$110,00 — %6,95 ağırlık, Stop $106,50), VEYA
Seçenek 2 (Esnek Ölçek): 1–2 adet LNT (~$73,60–$147,20 — %4,65–%9,30 ağırlık, Stop $69,80).
Kalan ~$475–$515 USD nakdi FOMC ve S&P 500'ün 50/200-SMA (7.328 / 7.370) dirençlerini aşıp aşamayacağını görmek üzere tampon (T-BILL_4W nakit) olarak tutun. (İleride ITT ~$220–224 bandına çekilirse parçalı/ikinci çeşitlendirme adayı olarak değerlendirilebilir.)
Şimdilik Bekletilecekler (BEKLE & TAKİP DIŞI):
Evren İçi BEKLE (20 hisse): Başta MU (17 Ara bilanço blackout + düşüş trendi), CRM, COF, CRWV, INTC, MCHP, TTMI, CENX, RUN, SYNA, GLXY (trend kırılımı düzelene kadar) ve SONO, VRNS, CG, TPG, BGC, BWA, ABCL, PAYO, XEL (aşırı alım soğuyana veya net kırılım gelene kadar).
Listeden Çıkarılacak 18 Sembol (TAKİP DIŞI): TE, ACHR, YARW, BCBP, GLD, EMXC, ACCV, DPC, SUNB ve S&P 500 dışı NYSE hisseleri (CLS, CCJ, AA, BXMT, ALH, CRBG, OGE, OGN, NATL).
