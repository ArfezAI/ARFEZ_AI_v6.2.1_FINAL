ARFEZ AI v7.0 — A - GITHUB: Açık Kaynak Araştırması ve Veri Hazırlık Raporu
Tarih / Kesim Anı: 2026-12-15 (UTC 20:16–20:19)
Rol ve Sınırlar: Salt araştırma ve veri hazırlık envanteridir. Kod geliştirilmemiş, veritabanı/sunucu kurulmamış, ARFEZ_AI_v7.0 şartnamesi, AL/SAT/WAIT kuralları, eşikler ve 8/8 güvenlik kilidi değiştirilmemiştir. Tüm veriler canlı HTTP doğrulamasıyla test edilmiş; erişilemeyen veya eksik alanlar açıkça MISSING / PARTIAL olarak işaretlenmiştir.
1. Araştırılan GitHub Projeleri ve Karşılaştırmaları
Talep edilen 5 depo ile tespit edilen 3 ek yüksek nitelikli depo kaynak kodu, README.md, LICENSE, pyproject.toml/requirements.txt, son commit tarihleri ve veri akışları üzerinden doğrudan incelenmiştir:
Proje (GitHub URL)	Son Güncelleme & Bakım	Lisans & Kısıt	Sağladığı Veriler	Veri Sağlayıcıları	Ücret / API Anahtarı	Tarihsel Kapsam & Veri Türü	40 Sembol Desteği	Doğrudan Veri vs Kod	Bilinen Eksikler & Güvenilirlik Riski
AndrewFSee/TickerLake	2026-11-14 (Aktif)	pyproject.toml: MIT (kök LICENSE dosyası eksik — 404)	Günlük OHLCV, PIT S&P 500 üyelik aralıkları, SEC XBRL, FRED makro, GDELT haber, Finnhub, opsiyon CLI	yfinance[repair], SEC EDGAR, FRED, GDELT, Finnhub	Kod ücretsiz; FRED_API_KEY, FINNHUB_API_KEY (ücretsiz), SEC_USER_AGENT gerekir	2010–günümüz backfill; gerçek veri (+ data/membership/sp500_membership.csv 563 aktif/tarihsel aralık doğrudan mevcut)	40/40 Yahoo/SEC üzerinden çekilebilir; üyelik tablosu yalnızca S&P 500 (9/40)	Çoğunlukla veri çekme kodu (Parquet+DuckDB); yalnızca S&P 500 PIT üyelik CSV'si gömülü	Kök LICENSE dosyası yok; Yahoo ToS/rate-limit ve yfinance tamir bağımlılığı; opsiyon zinciri ağır
shubandaniil-beep/financial-ai-dataset	2026-06-16 (Yarı-aktif)	MIT (veri: Yahoo ToS + US Gov Public Domain)	7.600+ hisse/ETF günlük OHLCV+AdjClose, 3.500+ SEC XBRL, 50 FRED serisi, endeks/FX/kripto	Yahoo Finance, FRED CSV, SEC EDGAR	Tamamen ücretsiz; API anahtarı gerektirmez (stdlib Python)	Tam tarihçe (8–20 GB lokal üretim); gerçek veri	Desteklenen ABD evreninde teorik olarak 40/40; çekim sınırına (N_EQUITY) bağlı	Yalnızca veri toplama scripti (collect.py), hazır barındırılan veri dosyası yok	FRED anahtarsız CSV uç noktası bu ortamda timeout verdi; haber/analist/opsiyon/short interest yok; PIT available_at ayrımı zayıf
melder/market-data	2025-11-16 (Durgun / 1+ yıl)	MIT	Ticker listesi, günlük OHLCV CSV, opsiyonlu ticker listesi, SEC ve CBOE indirici	yfinance, SEC, CBOE (ücretsiz); Polygon, Alpha Vantage (ücretli/anahtarlı)	Karma: yfinance/SEC/CBOE ücretsiz; Polygon & Alpha Vantage API anahtarı gerektirir	Sağlayıcıya bağlı; gerçek veri	Kod düzeyinde ABD hisseleri (40/40)	Yalnızca CLI çekim aracı, hazır veri yok	Bakımı 1 yılı aşkın süredir durgun; py314 hedefli ruff; kurumsal işlem/analist/makro/haber kapsamı yok
DeanFinancials/deanfi-collectors + DeanFinancials/deanfi-data	2026-12-01 (collectors) / 2026-12-15 (data — bugün!)	MIT	Advance/Decline genişlik, S&P 500 analist trendleri (500 hisse), kazanç takvimi/sürprizler, günlük piyasa haber/katalizörleri, IV, S&P 100/500 büyüme, opsiyon/hisse whale, FRED makro	Yahoo Finance, SEC EDGAR, Finnhub, FRED, Alpaca, Alpha Vantage, FMP, BLS/BEA	deanfi-data JSON'ları doğrudan ücretsiz ve anahtarsız; collectors için Finnhub/FRED/Alpaca/AV/FMP/BLS/BEA anahtarları gerekir	Canlı anlık/günlük/tarihsel A/D hattı; gerçek veri	9/40 (S&P 500 kapsamındaki MU, CRM, COF, ETR, LNT, INTC, XEL, MCHP, AEE); S&P 500 dışı 31 sembol eksik	Hem toplayıcı kod hem doğrudan canlı JSON veri deposu	Tekil hisse bazında 5Y OHLCV geçmişi yerine piyasa/S&P500 özetleri; 20Q tam bilanço yok; S&P 500 dışı sembolleri kapsamaz
Matthew-Anyiam/eugene-data-labs	2026-04-06 (Durgunlaşıyor)	MIT	17 extract: SEC IS/BS/CF + 50+ oran, Form 4, 13F, kurumsal işlemler, teknikler, günlük OHLCV, tarayıcı	SEC EDGAR (SEC_USER_AGENT zorunlu), FRED, FMP, Firecrawl	Karma: SEC ücretsiz; FRED_API_KEY, FMP_API_KEY, FIRECRAWL_API_KEY opsiyonel/gerekli (FMP ücretli katmanlı)	Sağlayıcıya bağlı; gerçek veri	39/40 SEC XBRL; fiyat/oranlar FMP/FRED anahtarına bağlı	REST/MCP veri sunucu kodu (FastAPI + SQLite/Postgres), hazır statik veri yok	Opsiyon zinciri, Greeks, canlı short interest yok; tam fiyat/screener yetenekleri FMP_API_KEY olmadan kısıtlı
daniel3303/Equibles (Ek Bulgu)	2026 (Aktif .NET 10)	AGPL-3.0 (güçlü copyleft — ağ sunucusunda kaynak paylaşım yükümlülüğü)	64 MCP aracı: SEC/XBRL, 13F, Form 4, FINRA/SEC short data, FRED, CFTC/CBOE, günlük fiyat; Bulut sürümü: opsiyon Greeks, canlı kotasyon, guidance	SEC, FINRA, FRED, CFTC, CBOE, Equibles Cloud	Self-hosted çekirdek ücretsiz; Equibles Cloud (Greeks/transkript/canlı) ücretli/ticari	Çok yıllı SEC/FINRA/FRED; gerçek veri	Self-hosted çekirdekte ABD hisseleri (39/40 SEC)	Self-hosted sunucu kodu (.NET + Docker)	AGPL-3.0 lisans kısıtı + opsiyon Greeks/guidance için ticari bulut gereksinimi
dgunning/edgartools (Ek Bulgu)	2026-12-15 (Çok aktif, 2.971★)	MIT	10-K/10-Q/20-F/40-F/8-K/6-K, XBRL BS/IS/CF, Form 4 insider, 13F kurumsal sahiplik	Resmî SEC EDGAR	Tamamen ücretsiz; API anahtarı yok (yalnızca User-Agent)	SEC tam arşivi; gerçek resmî veri	39/40 (EMXC ETF hariç hepsi)	Python kütüphanesi (doğrudan SEC API istemcisi)	Fiyat/OHLCV, analist tahmini, opsiyon ve short interest içermez
ranaroussi/yfinance (Ek Bulgu)	2026-12-14 (Çok aktif, 26.170★)	Apache-2.0 (Yahoo ToS tabi)	OHLCV, AdjClose, split/temettü, temel özet, analist/kazanç, opsiyon zinciri (cookie/crumb ile)	Yahoo Finance	Ücretsiz; resmi API anahtarı yok	5Y–Max günlük (intraday sınırlı); gerçek gecikmeli/EOD veri	40/40	Python istemci kütüphanesi	Resmî değil; v7/options çıplak REST'te 401 Unauthorized verir (yfinance crumb akışı gerekir); PIT available_at garantisi yok
2. En İyi Açık Kaynak Veri Araçları (Kategori Bazlı Seçim)
PIT Evren Üyeliği & Yerel Veri Gölü Mimarisi: AndrewFSee/TickerLake (survivorship-bias-free aralık şeması ve hazır sp500_membership.csv referansı).
Resmî SEC XBRL, 8-K/6-K, Form 4 & 13F: dgunning/edgartools (MIT, yüksek doğruluklu XBRL tablo çıkarımı) + doğrudan data.sec.gov JSON uç noktaları.
Günlük Piyasa Genişliği (A/D Line), Kazanç Takvimi & S&P 500 Analist Trendleri (Hazır Veri): DeanFinancials/deanfi-data (MIT, anahtarsız canlı JSON dosyaları).
Ücretsiz Günlük OHLCV + Split/Temettü: ranaroussi/yfinance (Apache-2.0, auto_adjust=False ile hem düzeltilmiş hem düzeltilmemiş OHLCV için) — ancak kurumsal üretimde resmi borsa/Polygon/Databento ile doğrulanmalıdır.
Makro & Yield Curve (Doğrudan Resmî CSV): US Treasury günlük getiri eğrisi CSV'si (home.treasury.gov), CBOE VIX_History.csv (cdn.cboe.com) ve ücretsiz FRED_API_KEY ile mortada/fredapi / OpenBB.
3. Her Aracın Ücretsiz/Ücretli ve API Anahtarı Koşulları
Araç / Kaynak	Maliyet Durumu	API Anahtarı / Kimlik Koşulu	Oran Sınırı / Kısıt
SEC EDGAR (data.sec.gov, edgartools)	%100 Ücretsiz (Public Domain)	Anahtar yok; HTTP User-Agent: App email zorunlu	Saniyede max 10 istek; yalnızca SEC tescilli ihraççılar
US Treasury (home.treasury.gov CSV)	%100 Ücretsiz (Public Domain)	Anahtar yok	Yıllık/günlük CSV; canlı doğrulamada 2026 için 239 satır alındı
CBOE (cdn.cboe.com VIX CSV)	%100 Ücretsiz	Anahtar yok	VIX/endeks geçmişi (9.338 satır doğrulandı); tekil hisse opsiyon zinciri/Greeks ücretsiz CSV'de yok
DeanFi Data (DeanFinancials/deanfi-data)	%100 Ücretsiz (MIT)	Anahtar yok	S&P 500 odaklı (9/40 sembolümüz); ham kaynaklarda Finnhub/Alpaca/FRED anahtarlı toplayıcılar
Yahoo Finance (yfinance / v8 chart)	Ücretsiz (Ticari/yaygın kullanım Yahoo ToS kısıtlı)	Anahtar yok (v7 options crumb/cookie ister; çıplak REST 401)	Resmî SLA yok; intraday max 7–60 gün; available_at revizyon izi yok
FRED (fredapi, OpenBB)	Ücretsiz	Ücretsiz FRED_API_KEY kayıt gerektirir	Anahtarsız fredgraph.csv uç noktası bu ortamda timeout verdi; PIT vintage için ALFRED gerekir
Finnhub (TickerLake / deanfi-collectors)	Ücretsiz katman + Ücretli katman	FINNHUB_API_KEY zorunlu	Ücretsiz katmanda 60 çağrı/dk; kapsamlı EPS tahmin revizyonu & hedef fiyat geçmişi ücretlidir
FMP / Polygon / Alpha Vantage / Alpaca	Ücretli (kısıtlı ücretsiz katman)	Zorunlu API anahtarı	FMP ücretsiz 250/gün (5Y yıllık ABD); Polygon/Alpha Vantage/Alpaca tam tarihsel/intraday/opsiyon Greeks ücretli
4. Kırk Sembolün Kimlik ve Borsa Doğrulaması
Tüm semboller SEC EDGAR company_tickers_exchange.json, Yahoo Finance v8/finance/chart meta verisi, TickerLake sp500_membership.csv ve DeanFi Schwab-Tickers-Combined-Final.csv ile çapraz doğrulanmıştır (2026-12-15):
#	Sembol	Kullanıcı Ref.	Doğrulanan Güncel Kapanış (2026-12-15)	SEC CIK	Resmî Şirket / Fon Adı	Borsa (SEC / Yahoo)	Enstrüman Türü	S&P 500	Kimlik / Uyum Notu
1	MU	753,01	755,38	0000723125	MICRON TECHNOLOGY INC	NasdaqGS	Equity	Evet	Doğrulandı
2	CRM	165,95	160,97	0001108524	Salesforce, Inc.	NYSE	Equity	Evet	Doğrulandı
3	COF	169,00	164,76	0000927628	CAPITAL ONE FINANCIAL CORP	NYSE	Equity	Evet	Doğrulandı (Banka)
4	ETR	100,44	100,46	0000065984	ENTERGY CORP /DE/	NYSE	Equity	Evet	Doğrulandı
5	SUNB	76,67	76,62	0002083785	Sunbelt Rentals Holdings, Inc.	NYSE	Equity	Hayır	Yeni NYSE kotasyonu (2026-03-02); S&P 500 dışı
6	CCJ	63,82	63,88	0001009001	CAMECO CORP	NYSE	Equity (Kanada/40-F)	Hayır	Yabancı ihraççı (40-F); S&P 500 dışı NYSE
7	CRWV	40,22	41,35	0001769628	CoreWeave, Inc.	NasdaqGS	Equity	Hayır	Doğrulandı (2025-03-28 halka arz)
8	ITT	218,68	219,79	0000216228	ITT INC.	NYSE	Equity	Hayır	S&P 500 dışı NYSE
9	LNT	69,97	69,37	0000352541	ALLIANT ENERGY CORP	NasdaqGS	Equity	Evet	Doğrulandı
10	CG	35,24	35,65	0001527166	Carlyle Group Inc.	NasdaqGS	Equity	Hayır	Doğrulandı
11	BWA	47,95	46,54	0000908255	BORGWARNER INC	NYSE	Equity	Hayır	S&P 500 dışı NYSE
12	TTMI	60,44	59,37	0001116942	TTM TECHNOLOGIES INC	NasdaqGS	Equity	Hayır	Doğrulandı
13	BGC	10,13	10,65	0001094831	BGC Group, Inc.	NasdaqGS	Equity	Hayır	Doğrulandı
14	ALH	26,57	26,08	0001317685	Alliance Laundry Holdings Inc.	NYSE	Equity	Hayır	Yeni kotasyon (2025-10-09); S&P 500 dışı NYSE
15	GLXY	8,90	8,88	0001859392	Galaxy Digital Inc.	NasdaqGS	Equity	Hayır	Doğrulandı (2025-05-16 Nasdaq)
16	NATL	49,48	49,50	0001974138	NCR Atleos Corp	NYSE	Equity	Hayır	S&P 500 dışı NYSE (Not: v7.0'da açık mutabakat maddesi)
17	CENX	27,99	25,73	0000949157	CENTURY ALUMINUM CO	NasdaqGS	Equity	Hayır	Doğrulandı
18	ACCV	11,24	11,51	0002141406	Accelevation Holdings Corp.	NasdaqGS	Equity	Hayır	Çok yeni (2026-10-06, yalnızca 50 bar)
19	SONO	18,32	18,27	0001314727	Sonos Inc	NasdaqGS	Equity	Hayır	Doğrulandı
20	RUN	7,12	7,06	0001469367	Sunrun Inc.	NasdaqGS	Equity	Hayır	Doğrulandı
21	YARW	15,87	14,83	0001566044	Yarrow Bioscience, Inc.	NasdaqCM	Equity	Hayır	Düşük likidite; geçmişte 2 bölünme kaydı
22	INTC	52,81	52,00	0000050863	INTEL CORP	NasdaqGS	Equity	Evet	Doğrulandı
23	XEL	77,69	77,27	0000072903	XCEL ENERGY INC	NasdaqGS	Equity	Evet	Doğrulandı
24	MCHP	56,46	57,47	0000827054	MICROCHIP TECHNOLOGY INC	NasdaqGS	Equity	Evet	Doğrulandı
25	AEE	105,31	105,11	0001002910	AMEREN CORP	NYSE	Equity	Evet	Doğrulandı
26	CLS	204,00	203,69	0001030894	CELESTICA INC	NYSE	Equity (Kanada)	Hayır	40-F + yakın dönem 10-K/10-Q; S&P 500 dışı NYSE
27	EMXC	80,46	79,98	Yok (ETF)	iShares MSCI Emerging Markets ex China ETF	NasdaqGM	ETF	Hayır	Hisse değil, ETF
28	TPG	43,59	42,44	0001880661	TPG Inc.	NasdaqGS	Equity	Hayır	Doğrulandı
29	CRBG	30,16	30,50	0001889539	Corebridge Financial, Inc.	NYSE	Equity (Sigorta)	Hayır	S&P 500 dışı NYSE
30	OGE	49,58	49,48	0001021635	OGE ENERGY CORP.	NYSE	Equity	Hayır	S&P 500 dışı NYSE
31	AA	34,15	33,77	0001675149	Alcoa Corp	NYSE	Equity	Hayır	S&P 500 dışı NYSE
32	VRNS	49,58	49,71	0001361113	VARONIS SYSTEMS INC	NasdaqGS	Equity	Hayır	Doğrulandı
33	DPC	34,66	34,42	0002107018	DPC Holdings PLC	NYSE	Equity (UK PLC)	Hayır	Çok yeni (2026-06-25, 121 bar); S&P 500 dışı NYSE
34	SYNA	114,65	116,67	0000817720	SYNAPTICS Inc	NasdaqGS	Equity	Hayır	Doğrulandı
35	ABCL	10,62	10,76	0001703057	AbCellera Biologics Inc.	NasdaqGS	Equity (Kanada)	Hayır	Kanada merkezli, SEC 10-K/10-Q dosyalıyor
36	ACHR	2,98	2,74	0001824502	Archer Aviation Inc.	NYSE	Equity	Hayır	<$5.00 + S&P 500 dışı NYSE
37	PAYO	7,20	7,20	0001845815	Payoneer Global Inc.	NasdaqGM	Equity	Hayır	Doğrulandı
38	BXMT	10,18	10,45	0001061630	BLACKSTONE MORTGAGE TRUST, INC.	NYSE	Equity (REIT)	Hayır	S&P 500 dışı NYSE
39	TE	1,04	1,01	0001992243	T1 Energy Inc.	NYSE	Equity	Hayır	<$5.00 + S&P 500 dışı NYSE
40	BCBP	8,00	8,04	0001228454	BCB BANCORP INC	NasdaqGM	Equity (Banka)	Hayır	Düşük likidite (ADV20 = $3.20M)
5. Her Sembolün OHLCV Geçmişi ve Tarih Aralığı
Yahoo Finance v8/finance/chart (range=5y, interval=1d) üzerinden 2026-12-15 itibarıyla doğrulanmıştır (Open/High/Low/Close, AdjClose, Volume tam; intraday ve bid/ask spread açık kaynakta MISSING):
Sembol	İşlem Günü (5Y Pencere)	Başlangıç – Bitiş	20G Ort. Dolar Hacmi ($M)	Temettü / Split Olayı (5Y)
MU	1255	2021-12-15 – 2026-12-15	27.034,20	20 / 0
CRM	1255	2021-12-15 – 2026-12-15	1.741,89	11 / 0
COF	1255	2021-12-15 – 2026-12-15	843,00	20 / 0
ETR	1255	2021-12-15 – 2026-12-15	393,79	20 / 1
SUNB	201	2026-03-02 – 2026-12-15	279,28	2 / 0
CCJ	1255	2021-12-15 – 2026-12-15	212,54	5 / 0
CRWV	432	2025-03-28 – 2026-12-15	2.644,97	0 / 0
ITT	1255	2021-12-15 – 2026-12-15	237,86	20 / 0
LNT	1255	2021-12-15 – 2026-12-15	176,34	20 / 0
CG	1255	2021-12-15 – 2026-12-15	155,47	20 / 0
BWA	1255	2021-12-15 – 2026-12-15	128,39	20 / 1
TTMI	1255	2021-12-15 – 2026-12-15	208,82	0 / 0
BGC	1255	2021-12-15 – 2026-12-15	32,96	20 / 0
ALH	298	2025-10-09 – 2026-12-15	57,27	0 / 0
GLXY	398	2025-05-16 – 2026-12-15	106,75	0 / 0
NATL	798	2023-10-11 – 2026-12-15	41,20	0 / 0
CENX	1255	2021-12-15 – 2026-12-15	45,64	0 / 0
ACCV	50	2026-10-06 – 2026-12-15	13,41	0 / 0
SONO	1255	2021-12-15 – 2026-12-15	28,01	0 / 0
RUN	1255	2021-12-15 – 2026-12-15	60,60	0 / 0
YARW	1255	2021-12-15 – 2026-12-15	3,74	1 / 2
INTC	1255	2021-12-15 – 2026-12-15	5.980,87	11 / 0
XEL	1255	2021-12-15 – 2026-12-15	709,58	20 / 0
MCHP	1255	2021-12-15 – 2026-12-15	908,75	20 / 0
AEE	1255	2021-12-15 – 2026-12-15	249,79	20 / 0
CLS	1255	2021-12-15 – 2026-12-15	614,09	0 / 0
EMXC	1255	2021-12-15 – 2026-12-15	320,40	10 / 0
TPG	1235	2022-01-13 – 2026-12-15	116,92	19 / 0
CRBG	1066	2022-09-16 – 2026-12-15	156,45	18 / 0
OGE	1255	2021-12-15 – 2026-12-15	93,54	20 / 0
AA	1255	2021-12-15 – 2026-12-15	157,94	20 / 0
VRNS	1255	2021-12-15 – 2026-12-15	234,13	0 / 0
DPC	121	2026-06-25 – 2026-12-15	47,58	0 / 0
SYNA	1255	2021-12-15 – 2026-12-15	187,99	0 / 0
ABCL	1255	2021-12-15 – 2026-12-15	27,15	0 / 0
ACHR	1255	2021-12-15 – 2026-12-15	81,28	0 / 0
PAYO	1255	2021-12-15 – 2026-12-15	22,36	0 / 0
BXMT	1255	2021-12-15 – 2026-12-15	34,33	20 / 0
TE	1255	2021-12-15 – 2026-12-15	25,82	0 / 0
BCBP	1255	2021-12-15 – 2026-12-15	3,20	18 / 0
6. Her Sembolün Finansal Veri Kapsamı (SEC EDGAR Doğrulaması)
data.sec.gov/submissions/ ve data.sec.gov/api/xbrl/companyfacts/ uç noktaları üzerinden doğrudan doğrulanmıştır:
Tam 5Y Yıllık & Çok Çeyreklik XBRL (10-K >= 5, 10-Q >= 13, 262–1050 XBRL etiketi — 26 sembol): MU (10/27, 645), COF (5/18, 1050), ETR (6/18, 656), ITT (16/45, 765), LNT (13/39, 484), CG (15/31, 502), BWA (11/31, 841), TTMI (9/29, 659), BGC (22/47, 707), CENX (22/51, 552), SONO (9/25, 390), RUN (6/20, 479), YARW (10/27, 394), INTC (7/24, 693), XEL (8/26, 560), MCHP (8/23, 686), AEE (11/34, 577), TPG (5/15, 313), CRBG (5/13, 521), OGE (12/39, 544), AA (10/31, 476), VRNS (12/39, 399), SYNA (11/32, 576), ABCL (7/18, 262), ACHR (7/20, 325), PAYO (5/18, 311), BXMT (10/32, 490), BCBP (16/47, 699). (Not: CRM son recent penceresinde 3 10-K / 11 10-Q ve 705 XBRL etiketi göstermektedir; önceki dosyalar SEC arşiv JSON'unda yer alır.)
Kısmi / Kısa Tarihçeli XBRL (Yeni halka arz / bölünme — 5Y ve 20Q eksik):
NATL: 4 10-K, 11 10-Q, 335 XBRL etiketi.
TE: 5 10-K, 10 10-Q, 349 XBRL etiketi.
CRWV: 1 10-K, 4 10-Q, 324 XBRL etiketi.
GLXY: 1 10-K, 6 10-Q, 313 XBRL etiketi.
ALH: 1 10-K, 4 10-Q, 287 XBRL etiketi.
SUNB: 1 10-K, 3 10-Q, 279 XBRL etiketi.
DPC: 0 10-K, 2 10-Q, 116 XBRL etiketi (yetersiz geçmiş).
ACCV: 0 10-K, 1 10-Q, yalnızca 15 XBRL etiketi (temel analiz için kritik eksiklik).
Yabancı Dosyalama (20-F / 40-F) & ETF İstisnaları:
CCJ: 0 10-K/10-Q, 25 adet 40-F, 257 XBRL etiketi (Kanada MJDS).
CLS: 2 10-K / 6 10-Q + 25 adet 20-F/40-F, 469 XBRL etiketi.
EMXC: SEC XBRL şirket kaydı YOK (ETF).
Veri Grubu D & E (Oranlar, Segment/Coğrafi Gelir, Rakipler): XBRL Revenue, NetIncome, Cash, Debt, Shares, OperatingIncome, CFO/CapEx üzerinden temel oranlar (Gross/Operating/Net Margin, ROE, ROIC, D/E, FCF) ve güncel fiyatla P/E, P/S, EV/EBITDA, P/FCF hesaplanabilir (COF, BCBP için banka; CRBG için sigorta; BXMT için REIT adaptörü zorunludur). Ancak gelir segmentleri / coğrafi dağılım / rakip listesi XBRL companyfacts içinde otomatik tablo olarak değil 10-K dipnot metinlerinde yer alır (edgartools ile belge metni ayrıştırılmalıdır) ve hazır Forward P/E tahmini SEC'de MISSING'dir.
7. Her Sembolün Haber ve Kurumsal İşlem Veri Kapsamı
Kurumsal İşlemler (Grup B): Yahoo Finance üzerinden 5 yıllık split/temettü geçmişi 40/40 sembolde doğrulandı (ETR: 1 split, BWA: 1 split, YARW: 2 split). Birleşme/satın alma, spin-off, ticker değişimi (TE vb.) ve önemli sözleşme/yönetim/hukuk olayları SEC EDGAR 8-K / 6-K dosyalarında tam mevcuttur (CCJ 612 6-K, CLS 402 8-K/6-K, BGC 292 8-K, XEL 201 8-K, COF 199 8-K, BCBP 198 8-K; en düşük ACCV: 4, DPC: 3).
Haber Akışı ve Zaman Damgaları (Grup F): SEC 8-K/6-K açıklamaları resmî acceptanceDateTime (available_at) içerir. Genel piyasa/sektör haberleri için DeanFinancials/deanfi-data (daily-news/) ve TickerLake (GDELT) ücretsizdir; ancak 40 hissenin tamamı için arşivlenmiş, PIT damgalı ve temiz şirket bazlı haber + IR duyuru akışı ücretsiz tek bir GitHub kaynağında eksiksiz değildir (PARTIAL / MISSING).
8. Opsiyon, Short Interest ve Analist Verilerinin Bulunabilirliği
Veri Grubu	Ücretsiz Açık Kaynak Durumu	40 Sembol Kapsamı	Kritik Kısıtlar
Analist Hedef/Tahmin/Revizyon (G)	DeanFinancials/deanfi-data (analyst-trends/recommendation_trends.json — Finnhub kaynaklı)	9/40 (yalnızca S&P 500: MU, CRM, COF, ETR, LNT, INTC, XEL, MCHP, AEE); diğer 31/40 MISSING	DeanFi yalnızca tavsiye dağılımı (Strong Buy..Sell) sunar; tarihsel EPS/gelir tahmin revizyon serisi (eps_est_chg_30d_pct) ve tüm hisseler için hedef fiyat revizyonu ücretsiz kaynaklarda MISSING (ücretli Finnhub/FMP/FactSet gerektirir)
Insider (Form 4) & Kurumsal (13F) (H)	SEC EDGAR / edgartools / Equibles	38/40 (CCJ: 0 Form 4 — Kanada 40-F muafiyeti; EMXC: ETF)	Tamamen ücretsiz ve filingDate PIT uyumludur
Short Interest & Days to Cover (H)	Equibles (FINRA/SEC), yfinance özet	Çapraz doğrulama PARTIAL	Tarihsel FINRA iki haftalık short interest zaman serisi ücretsiz JSON/API olarak standart değil; Days to Cover çoğu açık kaynak araçta eksiktir
Opsiyon Zinciri, OI, IV, Greeks, Put/Call (H)	yfinance (cookie/crumb), melder/market-data (CBOE), deanfi-data (implied-volatility, options-whales)	Canlı testte çıplak query1.finance.yahoo.com/v7/finance/options/MU 401 Unauthorized döndü	Tarihsel Opsiyon Zinciri, Open Interest, 25-delta Skew ve Greeks ücretsiz GitHub araçlarında UNAVAILABLE / MISSING (CBOE DataShop, Polygon, OPRA veya Equibles Cloud gibi ücretli kaynak gerekir)
9. Makro ve Cross-Asset Veri Kaynakları
Veri Seti	Doğrulanmış Ücretsiz Kaynak	Bu Oturumdaki Test Durumu	PIT / API Anahtarı Notu
S&P 500, Nasdaq, VIX, DXY, Gold, Oil, Copper	Yahoo Finance (^GSPC, ^IXIC, ^VIX, DX-Y.NYB, GC=F, CL=F, HG=F)	LIVE OK (2026-12-15: ^GSPC=6938.28, ^IXIC=23280.25, ^VIX=24.33, DXY=105.739, GC=F=3741.8, CL=F=76.15, HG=F=5.3385)	Ücretsiz, anahtarsız; kurumsal backtest için resmî endeks/vadeli sağlayıcıyla teyit önerilir
VIX (Resmî Tarihçe)	CBOE (cdn.cboe.com/.../VIX_History.csv)	LIVE OK (9.338 satır, son: 2026-12-14, kapanış 24.61)	Ücretsiz, anahtarsız
Treasury Yields (1M–30Y, ^TNX, ^IRX)	US Treasury CSV (home.treasury.gov) + Yahoo	LIVE OK (2026 için 239 satır günlük par getiri eğrisi)	Ücretsiz, anahtarsız
Market Breadth & Advance/Decline	DeanFinancials/deanfi-data (advance-decline/ad_line_historical.json, daily_breadth.json, ma_percentage_historical.json)	LIVE OK (2026-12-15T20:12:43Z güncellendi)	Ücretsiz, anahtarsız, MIT
Fed Funds, CPI, PCE, PPI, GDP, Unemployment, Nonfarm Payrolls	mortada/fredapi, OpenBB (openbb-fred), TickerLake, deanfi-data (economy-breadth)	Anahtarsız fredgraph.csv TIMEOUT; deanfi-data LIVE OK	Ücretsiz FRED_API_KEY gerektirir; makro revizyon sızıntısını önlemek için ALFRED (vintage) kullanılmalıdır
Major Economic Calendar	DeanFinancials/deanfi-data, OpenBB, Finnhub/BLS/BEA	PARTIAL	Tarihsel sürpriz/beklenti konsensüs değerleri ücretsiz kaynaklarda sınırlıdır
10. Eksik, Çelişkili ve Doğrulanmamış Veriler
asof_date vs available_at (PIT) Boşluğu: Yahoo Finance fiyat ve temel özetleri available_at ve revision_no taşımaz; standart FRED serileri geriye dönük revize edilir (ALFRED gerekir). Bu durum ARFEZ Bölüm 76.9 PIT şartına doğrudan risk oluşturur.
Kullanıcı Referans Fiyatı vs Güncel Kapanış Sapması: Referans değerler 2026-12-15 kapanışlarına çok yakın olmakla birlikte birebir değildir (örn. CRM 165,95 vs 160,97; CENX 27,99 vs 25,73; ACHR 2,98 vs 2,74). Referans değerler güncel fiyat sayılmamıştır.
Aşırı Kısa Geçmiş / XBRL Eksikliği: ACCV (50 gün, 1 10-Q, 15 XBRL etiketi), DPC (121 gün, 0 10-K) ve SUNB (201 gün) hem 252 gün kuralını hem çok yıllı temel/teknik analiz kapısını karşılamaz.
Yabancı Dosyalama Farkları: CCJ (40-F, 0 Form 4) ve CLS (20-F/40-F geçişli) ABD GAAP 10-K/10-Q şemalarından yapısal farklar içerir.
Tamamen Eksik veya Ücretli Veri Alanları: Gün içi (intraday) bid/ask spread, tarihsel opsiyon zinciri/OI/IV/Greeks, tarihsel short interest & Days to Cover, S&P 500 dışı 31 sembol için analist revizyonları ve tüm sembollerde otomatik segment/coğrafi gelir tabloları MISSING / EXTERNAL_DATA_REQUIRED statüsündedir.
S&P 500 Üyelik Tarihi Farkı: TickerLake (2026-11-14) ve DeanFi Schwab CSV her ikisi de aynı 9 sembolü (MU, CRM, COF, ETR, LNT, INTC, XEL, MCHP, AEE) S&P 500 olarak doğrulamıştır (2026-11-14 sonrası endeks değişikliği olasılığı için resmî S&P DJI duyurusuyla dönemsel teyit önerilir).
11. Ana Araştırma Evrenine Uygunluk Kontrolü (ARFEZ v7.0 Bölüm 76.7 & 76.7.1)
Kanonik Kapılar: (1) NASDAQ veya S&P 500 üyeliği + (2) Hisse (ETF hariç) + (3) Fiyat >= $5.00 + (4) 20G ADV >= $20M + (5) Tarihçe >= 252 işlem günü + (6) Geçerli veri kalitesi.
Evrene Uygun (22 Sembol):
S&P 500 (9): MU, CRM, COF, ETR, LNT, INTC, XEL, MCHP, AEE
NASDAQ, S&P 500 Dışı (13): CRWV, CG, TTMI, BGC, GLXY, CENX, SONO, RUN, TPG, VRNS, SYNA, ABCL, PAYO
Evren Dışı / UNIVERSE_INELIGIBLE (18 Sembol — Listeden Silinmeden Gerekçeleriyle Raporlandı):
ETF (1): EMXC (NasdaqGM, ETF)
Fiyat < $5.00 + S&P 500 dışı NYSE (2): ACHR ($2,74), TE ($1,01)
Tarihçe < 252 gün + ADV < $20M (1): ACCV (50 gün, $13,41M, NasdaqGS)
Tarihçe < 252 gün + S&P 500 dışı NYSE (2): SUNB (201 gün), DPC (121 gün)
20G ADV < $20M (2): YARW ($3,74M, NasdaqCM), BCBP ($3,20M, NasdaqGM)
S&P 500 Dışı NYSE (10): CCJ (ayrıca 40-F yabancı), ITT, BWA, ALH, NATL, CLS, CRBG, OGE, AA, BXMT (Bu 10 hisse fiyat/ADV/tarihçe eşiklerini geçse dahi Bölüm 76.7'deki "yalnızca NASDAQ veya S&P 500" şartını sağlamamaktadır.)
12. Diğer Ajanlara Veri Hazırlık Özeti ve Sembol Bazlı Nihai Durum
(Not: Hiçbir sembolde A–H gruplarının tamamı — özellikle intraday spread, opsiyon Greeks, short interest ve analist revizyonları — ücretsiz kaynaklarda eksiksiz bulunmadığı için evrene uygun hiçbir sembol yanlış biçimde READY ilan edilmemiş; hepsi dürüstçe PARTIAL olarak etiketlenmiştir.)
Sembol	Evren Uygunluğu	Mevcut Gruplar (VALID)	Eksik / Kısıtlı Gruplar (MISSING/PARTIAL)	Nihai Sonuç
MU, CRM, COF, ETR, LNT, INTC, XEL, MCHP, AEE (9 S&P 500)	Uygun	A (Günlük OHLCV), B, C (SEC XBRL), D (kısmi), F (SEC 8-K), G (DeanFi tavsiye trendi), H (Form 4/13F)	A (intraday/spread), D (Forward P/E), E (segment oto-tablo), G (EPS revizyon geçmişi), H (opsiyon Greeks/short)	PARTIAL
CRWV, CG, TTMI, BGC, GLXY, CENX, SONO, RUN, TPG, VRNS, SYNA, ABCL, PAYO (13 NASDAQ)	Uygun	A (Günlük OHLCV), B, C (SEC XBRL — CRWV/GLXY kısa tarihçe), D (kısmi), F (SEC 8-K), H (Form 4/13F)	A (intraday/spread), E (segment), G (DeanFi dışı — MISSING), H (opsiyon Greeks/short)	PARTIAL
SUNB, CCJ, ITT, BWA, ALH, NATL, CLS, CRBG, OGE, AA, ACCV, YARW, EMXC, DPC, ACHR, BXMT, TE, BCBP (18 Sembol)	Evren Dışı	Bkz. Bölüm 4–6 & 11 (ham veri var ancak Bölüm 76.7 kapılarından en az birinden geçemez)	Evren kapısı başarısız (ETF, <$5, <$20M ADV, <252g, veya S&P 500 dışı NYSE)	UNIVERSE_INELIGIBLE
Özet Dağılım (40 Sembol): READY: 0 | PARTIAL: 22 | UNAVAILABLE: 0 | IDENTITY_UNVERIFIED: 0 | UNIVERSE_INELIGIBLE: 18.
Sonraki Analiz Ajanlarına Özet Yönerge: 22 PARTIAL hisse için günlük OHLCV (yfinance), resmî SEC XBRL/8-K/Form 4 (edgartools / data.sec.gov) ve makro/genişlik (US Treasury, CBOE VIX, DeanFi, FRED_API_KEY) hemen kullanılabilir; buna karşılık S_options, S_analyst revizyonları, short interest ve segment/coğrafi gelir kırılımları eksik veri kuralı gereği (None / NOT_AVAILABLE / opsiyonel yeniden normalizasyon) işlenmeli, 18 UNIVERSE_INELIGIBLE sembol ise otomatik AL motoruna sokulmamalıdır.
