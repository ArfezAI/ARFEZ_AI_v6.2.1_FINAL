GITHUB_2 GÖREV RAPORU — ARFEZ AI v7.0 EKSİK KAPATMA VE VERİ DOĞRULAMA (A0 TESLİMATI)
1. Görev
PROMPT_GITHUB_2 Bölüm 4 uyarınca ARFEZ AI v7.0 makro ve piyasa genişliği veri altyapısındaki eksiklerin tespiti, ücretsiz ve ticari kullanıma uygun kaynakların canlı erişim/veri/lisans/PIT testleri ve mevcut mimariye zarar vermeden uygulanabilecek entegrasyon çerçevesinin A0'a raporlanması:
HY OAS (BAMLH0A0HYM2) — FRED / ALFRED (252 işlem günü gözlem, revizyon/vintage, lisans).
S&P 500 ve Nasdaq 100 Piyasa Genişliği — % > SMA(50), % > SMA(200), sp500_below_sma50, tarihsel bileşen değişimi ve survivorship bias.
New Highs − New Lows (NH-NL) — NYSE ve NASDAQ günlük yeni zirve/dip sayıları, nh_nl_negative.
Point-in-Time (PIT) Veri Bütünlüğü ve Kalite Şeması — asof_date, available_at, source, revision_no, quality_status, macro_quality_status, field_quality.
2. Tespit
Mevcut Sistemde Bulunanlar
ARFEZ_AI/pyproject.toml (arfez-ai v7.0.0, Python >=3.11): Bağımlılıklarda sqlalchemy, alembic, pydantic, pyyaml beyan edilmiştir; ancak çalışma ortamı python3 (3.11.2) içinde bu paketlerin hiçbiri yüklü değildir (HTTP istemcisi requests/httpx ve pandas/numpy da mevcut değildir).
ARFEZ_AI/arfez/core/config.py & constants.py & thresholds.yaml: Stdlib YAML okuyucusu sayesinde ARFEZ_AI/tests/test_arfez_suite.py (11/11) geçmektedir. IMMUTABLE_SECURITY_LOCKS (8 kilit), W_2026_11_B_WEIGHTS ve SAT_W_2026_12_A_WEIGHTS aktiftir.
ARFEZ_AI/arfez/data/pit_guard.py (SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED / IMPLEMENTED çekirdek): Yalnız PitRecord(asof_date, available_at, revision_no, source, quality_status, payload), filter_pit_records ve assert_no_future_leakage fonksiyonlarını içerir.
ARFEZ_AI/arfez/data/data_sanity_guard.py: Yalnız bellek-içi hisse fiyat serisi için AK-07 MAD_60 / split-glitch kontrolü yapar.
ARFEZ_AI/arfez/portfolio/ledgers.py: Yalnız SQLite positions tablosunu (init_sqlite_positions_db) oluşturur.
ARFEZ_AI/arfez/engines/buy_engine.py & sell_engine.py: S_macro, S_cross_asset, market_regime, S_regime gibi girdileri dışarıdan hazır alır.
Mevcut Sistemde Bulunmayanlar ve Etkilenen Hesaplamalar
Harici API İstemcisi ve Veri Çekim Katmanı (SPECIFIED_NOT_IMPLEMENTED): Tüm dış makro ve piyasa genişliği veri akışları yoktur.
HY OAS (BAMLH0A0HYM2) Akışı ve s_hy Hesabı (SPECIFIED_NOT_IMPLEMENTED): ARFEZ_AI_v7.0_11122026.md Bölüm 78.6 içindeki S_macro_regime (ağırlık 0.13, s_hy ağırlık payı 0.35) ve Bölüm 76.10A CRISIS_STRESS / RISK_OFF kredi spreadi tetikleyicisi otomatik beslenememektedir; zorunlu faktör eksikliğinde AL motoru WAIT("DATA_QUALITY") üretir.
S&P 500 & Nasdaq 100 SMA %50 / %200 Genişliği ve Tarihsel Bileşen Deposu (SPECIFIED_NOT_IMPLEMENTED): Bölüm 78.6 S_cross_asset (breadth_pct, ağırlık 0.08 içinde 0.50 pay), Bölüm 76.10A (RISK_ON / TRANSITION) ve Bölüm 78A.6 S_Regime (sp500_below_sma50 → +5 puan) beslenememektedir.
NYSE & NASDAQ NH-NL Akışı (SPECIFIED_NOT_IMPLEMENTED): Bölüm 76.10A (RISK_OFF / RISK_ON), Bölüm 78.6 (S_cross_asset alternatif genişlik girdisi) ve Bölüm 78A.6 S_Regime (nh_nl_negative → +5 puan) beslenememektedir.
Makro Kalite Hiyerarşisi (GLOBAL > MACRO > FIELD) ve Şema Senkronu (SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED): ARFEZ_AI_v7.0_11122026.md Bölüm 76.9 ve EK-G.3'te (_resolve_quality_status, _verified_bool_flag, compute_regime_score) tanımlı macro_quality_status, field_quality ve UNKNOWN durumu, ARFEZ_AI/arfez/data/pit_guard.py, enums.py (6 değer — UNKNOWN yok) ve thresholds.yaml (REQUIRED_FIELDS 5 alan) içine henüz geçirilmemiştir.
Kalıcı Makro / Genişlik / PIT Veritabanı Tabloları (SPECIFIED_NOT_IMPLEMENTED): alembic.ini veya migration dosyaları yoktur; macro, breadth, nh_nl ve index_constituents tabloları mevcut değildir.
3. Toplanan Veri (Canlı Sorgu Çıktıları — 2026-12-16)
Aşağıdaki ham veriler 2026-12-16 tarihinde gerçek HTTP istekleriyle çekilmiş ve Python ile ölçülmüştür:
HY OAS (FRED public CSV — BAMLH0A0HYM2):
Tarih kapsamı: 2023-12-18 → 2026-12-15 (793 toplam satır; 785 geçerli gözlem, 8 eksik/tatil . satırı, 0 yinelenen tarih).
Son geçerli değer (2026-12-15): 3.91.
Son 252 geçerli işlem günü istatistiği (Bölüm 78.6 formülü ile): medyan = 2.8300, Q1 = 2.7200, Q3 = 3.1550, IQR = 0.4350 (max(IQR, 0.50) = 0.50 tabanı uygulanır) → s_hy = -1.000000.
HY OAS Vintage (ALFRED public CSV — BAMLH0A0HYM2):
vintage_date=2024-12-16: 266 satır (2023-12-18 → 2024-12-16, son değer 2.69).
vintage_date=2025-12-16: 530 satır (2023-12-18 → 2025-12-16, son değer 2.98).
2024-12-16 vs 2026-12-16 ortak tarih revizyon farkı: 0 değişiklik.
vintage_date=2023-12-15: HTTP 404 (kayan 3 yıllık pencere öncesi tarihsel vintage erişiminin kapalı olduğu canlı testle doğrulandı).
Tamamlayıcı Makro Referans Verileri (Bölüm 78.6 / 78A.6 kontrolü için):
FRED DGS10: 16.946 satır (1962-01-02 → 2026-12-15, son=4.84).
FRED DGS2: 13.186 satır (1976-06-01 → 2026-12-15, son=4.67; 10Y-2Y = +17 bps).
US Treasury Yield Curve (2026): 241 satır (01/02/2026 → 12/16/2026, 12/16/2026: 10 Yr=4.90, 2 Yr=4.71, +19 bps).
CBOE VIX_History.csv: 9.339 satır (01/02/1990 → 12/15/2026, 12/15/2026 kapanış=25.40).
Endeks Bileşen ve Hisse Evreni Verileri (Grup B & C araştırması):
SEC EDGAR company_tickers.json: 791.587 bayt güncel CIK–Ticker eşleme tablosu elde edildi.
Wikipedia List_of_S&P_500_companies: 86.710 bayt wikitext içinde yalnızca 1 adet güncel constituents tablosu vardır; literatürde sıkça atıf yapılan "Selected changes" (tarihsel ekleme/çıkarma) tablosu sayfada artık MEVCUT DEĞİLDİR (has_Selected_changes=False).
Wikipedia Nasdaq-100: 13.358 bayt wikitext (4 tablo, tarihçe/bileşen özeti).
Nasdaq API SPY Historical: 262 kayıt (12/15/2026 close=688.57) döndü ancak ticari/resmî olmayan uç nokta olduğu için üretim kaynağı olarak onaylanmadı.
S&P 500 / Nasdaq 100 % > SMA(50) / % > SMA(200) ve NYSE / NASDAQ NH-NL: Hiçbir ücretsiz ve ticari kullanıma açık API üzerinden gerçek veri elde EDİLEMEDİ (EXTERNAL_DATA_REQUIRED).
4. Kaynak ve Kanıt
Veri Grubu	Kaynak & Bağlantı / Uç Nokta	Test Tarihi & Sonuç	Durum Etiketi
A. HY OAS (CSV)	St. Louis Fed FRED CSV — https://fred.stlouisfed.org/graph/fredgraph.csv?id=BAMLH0A0HYM2	2026-12-16: HTTP 200, 12.686 bayt, 793 satır (2023-12-18..2026-12-15)	PARTIALLY_APPROVED (3 yıl pencere & ICE ticari/ML kısıtları nedeniyle)
A. HY OAS (ALFRED Vintage CSV)	St. Louis Fed ALFRED CSV — https://alfred.stlouisfed.org/graph/alfredgraph.csv?id=BAMLH0A0HYM2&vintage_date=...	2026-12-16: 2024-12-16 & 2025-12-16 HTTP 200; 2023-12-15 HTTP 404	PARTIALLY_APPROVED (3 yıl altı vintage kesik)
A. HY OAS (Resmî JSON API)	FRED API — https://api.stlouisfed.org/fred/series/observations?series_id=BAMLH0A0HYM2	2026-12-16: HTTP 400 (api_key ortam değişkeni FRED_API_KEY tanımlı değil)	RUNTIME_UNVERIFIED / EXTERNAL_DATA_REQUIRED
Tamamlayıcı (10Y-2Y & VIX)	US Treasury daily-treasury-rates.csv (2026) / FRED DGS10, DGS2 / CBOE VIX_History.csv	2026-12-16: Üçü de HTTP 200 (241, 16.946, 13.186, 9.339 satır)	PARTIALLY_APPROVED (Treasury kamu malı; CBOE ticari redist lisansı doğrulama bekler)
B. Endeks Kimlik / CIK	SEC EDGAR — https://www.sec.gov/files/company_tickers.json	2026-12-16: HTTP 200, 791.587 bayt	APPROVED (yalnız aktif CIK-Ticker haritası için; endeks üyeliği sağlamaz)
B. Tarihsel Bileşen (Wikipedia)	MediaWiki API — List_of_S%26P_500_companies & Nasdaq-100	2026-12-16: HTTP 200, ancak S&P 500 Selected changes tablosu yok (table_count=1)	REJECTED (tarihsel değişim & survivorship-free gereksinimini karşılamıyor)
B. EOD Fiyat (Stooq / Nasdaq)	stooq.com/q/d/l/?s=spy.us&i=d / api.nasdaq.com/api/...	2026-12-16: Stooq Anti-bot JS HTML (796 bayt); Nasdaq JSON (HTTP 200) ama ticari lisans dışı	REJECTED (Stooq bozuk; Nasdaq ticari uygunluksuz)
B. SMA %50/%200 Genişlik	Ücretsiz ticari + survivorship-free API bulunamadı	Canlı API sağlanamadı	EXTERNAL_DATA_REQUIRED / OWNER_DECISION_REQUIRED
C. NH-NL (NYSE & NASDAQ)	api.nasdaq.com/api/market-info/52-week-high-low vb.	2026-12-16: HTTP 404; ücretsiz ticari NYSE/NASDAQ NH-NL API'si bulunamadı	EXTERNAL_DATA_REQUIRED / OWNER_DECISION_REQUIRED
D. PIT & Kalite Kapısı	ARFEZ_AI/arfez/data/pit_guard.py + ARFEZ_AI_v7.0_11122026.md (76.9, EK-G.3)	test_arfez_suite.py: 11/11 PASS; ancak macro_quality_status / field_quality kodda yok	SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED
5. Teknik Durum
Mevcut ARFEZ_AI/ çekirdek motorları (buy_engine.py, sell_engine.py, formulas.py, kill_switch.py, ledgers.py) bozulmadan, yalnızca eklemeli bir adaptör katmanıyla entegrasyon teknik olarak mümkündür (TECHNICAL_PROPOSAL).
Gereken teknik bileşenler (mevcut dosyalara ve DB şemasına dokunmadan önce A0 / Proje Sahibi onayı gerektirir):
arfez/data/providers/ altında izole kaynak adaptörleri (fred_alfred.py, treasury_curve.py, cboe_vix.py).
arfez/data/quality_gate.py: ARFEZ_AI_v7.0_11122026.md EK-G.3'teki _resolve_quality_status (GLOBAL > MACRO > FIELD), isfinite ve Boolean korumalarının arfez/ paketine taşınması (SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED → IMPLEMENTED yolu).
arfez/data/macro_breadth_service.py: Bölüm 78.6 s_hy, S_macro_regime, S_cross_asset ve Bölüm 78A.6 bayraklarını PitRecord üzerinden üretip BuyEvaluationInput / SatEvaluationInput beslemesi.
Kalıcı saklama (macro_observations, market_breadth_daily, nh_nl_daily, index_constituents_pit, data_ingestion_audit tabloları) — veritabanı şema değişikliği olduğu için A0/Proje Sahibi ön onayı bekler (TECHNICAL_PROPOSAL).
6. Veri Kalitesi
Tarihsel Derinlik:
BAMLH0A0HYM2: Yalnız 3 yıl (2023-12-18 → 2026-12-15, 785 geçerli iş günü). Güncel 252 günlük s_hy hesabı için yeterlidir, ancak >3 yıllık tarihsel backtest için yetersizdir.
DGS10/DGS2 ve CBOE VIX: Onlarca yıllık derinliğe sahiptir (1962/1976/1990).
S&P 500 / Nasdaq 100 SMA %50/%200 ve NH-NL: Ücretsiz ticari kaynakta tarihsel derinlik 0 doğrulanmış kayıt.
Eksik ve Yinelenen Kayıtlar:
BAMLH0A0HYM2 içinde 8 adet . (tatil/eksik gün) satırı tespit edilmiştir, yinelenen tarih yoktur (0). Tatil günleri 0.0 sayılmadan atlanmalıdır.
PIT (available_at & Revizyon):
fredgraph.csv / alfredgraph.csv yalnız observation_date (asof_date) verir; gerçek yayın saati (available_at UTC) sütunu sağlamaz. FRED API (series/observations + realtime_start) ise FRED_API_KEY olmadığı için doğrulanamamıştır (RUNTIME_UNVERIFIED).
BAMLH0A0HYM2 için 2024-12-16 ve 2026-12-16 ALFRED vintage'ları arasında değer farkı görülmemiştir (0 revizyon).
Kritik PIT Kuralı: Yayın saati (available_at) doğrudan API/sağlayıcı tarafından kanıtlanmadıkça tarihsel seriler PROVIDER_TIMESTAMP yerine DERIVED_PUBLICATION_RULE veya PIT_UNVERIFIED kabul edilir ve geriye dönük kesin PIT uyumu onaylanmaz (UNVERIFIABLE / PARTIALLY_APPROVED).
Lisans ve Ticari Kullanım:
BAMLH0A0HYM2 ICE Data Indices, LLC mülkiyetindedir: FRED Kullanım Koşulları (ToU) uyarınca zorunlu ICE atıfı/sorumluluk reddi gerekir; toplu arşivleme/yeniden dağıtım ve FRED verilerinin AI/ML/LLM eğitiminde kullanılması yasaktır.
US Treasury ve SEC EDGAR verileri ABD federal kamu malıdır (ticari kullanım serbest).
CBOE VIX_History.csv, Wikipedia, Nasdaq.com ve ücretsiz EOD katmanları (Alpha Vantage/FMP free) ticari kullanım/yeniden dağıtım açısından kısıtlı veya belirsizdir (LICENSE_UNVERIFIED / NON_COMMERCIAL_ONLY).
7. Yapılan İşlemler
Çalışma alanı ve depo doğrulaması yapıldı (ARFEZ_AI/, ARFEZ_AI_v7.0_11122026.md, pyproject.toml, thresholds.yaml, pit_guard.py, data_sanity_guard.py, buy_engine.py, sell_engine.py, formulas.py, ledgers.py, config.py).
PYTHONPATH=ARFEZ_AI python3 ARFEZ_AI/tests/test_arfez_suite.py çalıştırıldı ve mevcut 11/11 testin 0.006s içinde OK verdiği doğrulandı.
Ortam paket ve gizli anahtar taraması yapıldı (FRED_API_KEY ve diğer harici API anahtarlarının NOT_SET olduğu, pyproject.toml bağımlılıklarının kurulu olmadığı tespit edildi).
FRED, ALFRED, US Treasury, CBOE, SEC EDGAR, Wikipedia (MediaWiki API), Stooq ve Nasdaq API uç noktalarına gerçek canlı HTTP sorguları çalıştırıldı; dönen satır sayıları, eksik (.) değerler, revizyon farkları ve BAMLH0A0HYM2 252 günlük medyan/IQR/s_hy sonucu ölçüldü.
Mevcut kodlarda, ana şartnamede ve veritabanı şemasında hiçbir değişiklik yapılmadı.
8. Yapılmayan İşlemler
FRED/ALFRED Resmî JSON API (api.stlouisfed.org/fred/*) Testi (RUNTIME_UNVERIFIED): Ortamda FRED_API_KEY bulunmadığı için HTTP 400 alındı; realtime_start/vintagedates JSON yanıtı çalıştırılamadı.
S&P 500 & Nasdaq 100 SMA %50/%200 Canlı Çekimi (EXTERNAL_DATA_REQUIRED): Ticari kullanıma uygun ücretsiz API + survivorship-free tarihsel bileşen + delisted fiyat kaynağı bulunamadığı için çekim yapılmadı.
NYSE & NASDAQ NH-NL Canlı API Çekimi (EXTERNAL_DATA_REQUIRED): Ticari kullanıma uygun ücretsiz resmi/güvenilir API bulunamadığı için (api.nasdaq.com 52-hafta uç noktası HTTP 404, diğerleri ticari lisans dışı) çekim yapılmadı.
Kod, Enum, YAML ve DB Şema Değişikliği (TECHNICAL_PROPOSAL / DEFERRED): Çalışma kuralları gereği A0 / Proje Sahibi açık onayı olmadan mevcut modüllere, thresholds.yaml'a veya SQLite/PostgreSQL DDL'e müdahale edilmedi.
9. Riskler ve Sınırlamalar
ICE BofA 3 Yıllık Kesinti & FRED AI/ML Yasağı: BAMLH0A0HYM2 yalnızca 3 yıllık pencere sunar (2023-12-18 öncesi HTTP 404) ve FRED ToU, FRED verilerinin AI/ML model eğitiminde/ince ayarında kullanımını yasaklar.
Ticari + Ücretsiz Piyasa Genişliği & NH-NL Boşluğu: Ücretsiz ve yasal ticari lisanslı kaynaklarla hem S&P 500/Nasdaq 100 survivorship-free SMA %50/%200 hem de NYSE/NASDAQ NH-NL üretmek şu an doğrulanabilir şekilde mümkün görünmemektedir; ücretli kurumsal veri sağlayıcısı (ör. Norgate Data, Polygon.io, EODHD veya Barchart ticari planı) kararı gerekecektir (OWNER_DECISION_REQUIRED).
Şema Uyuşmazlığı (SPEC_CONFLICT / OWNER_DECISION_REQUIRED): ARFEZ_AI_v7.0_11122026.md Bölüm 76.9 UNKNOWN, macro_quality_status ve field_quality alanlarını zorunlu tutarken, ARFEZ_AI/arfez/core/enums.py ve ARFEZ_AI/config/thresholds.yaml bu alanları henüz içermemektedir.
Look-Ahead Riski: CSV uç noktaları available_at saatini vermediği için T gününe ait makro/genişlik verisinin gerçekte T kapanış sonrası mı yoksa T+1 iş günü mü erişilebilir olduğu kanıtlanmadan backtestte kullanılması PIT ihlaline yol açar.
Depo Adı Farkı: Çalışma alanında ARFEZ_AI_v6.2.1_FINAL yerine ARFEZ_AI (v7.0.0) bulunmaktadır.
10. A0'a Teslimat
Teslimat / Bulgu	Hedef Ajan / Aşama	Kullanım Koşulu ve Gerekli A0 / Sahip Kararı
Canlı HY OAS (2026-12-15 = 3.91, 252g med=2.83, IQR=0.435, s_hy=-1.00) + VIX (25.40) + 10Y-2Y (+17..+19 bps)	A5 (GEMINI — Makro) & A2 (GOOGLE AI_2 — Nicel)	Kısa vadeli araştırma referansı olarak kullanılabilir; üretim/ticari otomasyon için FRED_API_KEY sağlanması, ICE atfı eklenmesi ve FRED ToU ML-yasağının hukuken onaylanması gerekir (PARTIALLY_APPROVED).
Grup B (S&P 500 / NDX 100 SMA %50/%200 + tarihsel bileşen) ve Grup C (NH-NL) Boşluk Kanıtı	A0 (GOOGLE AI_3 — Koordinasyon) & A5 / A4	Ücretsiz ticari kaynak bulunamadığı ve Wikipedia'da Selected changes tablosunun artık yer almadığı kanıtlanmıştır. A0 / Proje Sahibinden karar beklenir (OWNER_DECISION_REQUIRED): ticari veri bütçesi açılması veya Bölüm 78.6/78A.6 için izinli alternatif kaynak tanımlanması.
PIT & GLOBAL > MACRO > FIELD Entegrasyon Paketi Önerisi	A0 (GOOGLE AI_3 — Denetim)	QualityStatus.UNKNOWN + macro_quality_status + field_quality alanlarının ARFEZ_AI içine alınması ve izole arfez/data/providers/ + DB tablolarının uygulanması için A0 / Proje Sahibi ön onayı talep edilmektedir (TECHNICAL_PROPOSAL / OWNER_DECISION_REQUIRED).
SEC EDGAR company_tickers.json (791.587 bayt)	A1 (GOOGLE AI — Veri/Şirket)	Aktif CIK–Ticker doğrulaması için hemen kullanılabilir (APPROVED).
