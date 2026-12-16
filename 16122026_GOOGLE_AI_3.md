16122026_GOOGLE_AI_3.md — A0 (GOOGLE AI_3) AŞAMA 1 RAPORU: ORTAK VERİ KESİTİ, GÖREV DAĞITIMI VE ŞARTNAME KİLİTLERİ
Aşama Seçimi (§6 Öncelik Protokolü): Aşama 1 (DDMMYYYY_GOOGLE_AI_3.md)
Gerekçe: GitHub deposu (arfezai2/ARFEZ_AI_v6.2.1_FINAL, commit 0dc099d4d9a2e67e5d58ce08f0265a210d880d16) salt okunur incelenmiş; depoda ve sohbette mevcut analysis_id / session_id ile eşleşen hiçbir A1–A4 veya A5 uzman raporu (16122026_GOOGLE.md, 16122026_GOOGLE_2.md, 16122026_GOOGLE_AI_4.md, 16122026_GOOGLE_AI_5.md, 16122026_GEMINI.md) bulunmadığı doğrulanmıştır (MISSING_A1_A2_A3_A4_REPORTS). §6 uyarınca birden fazla aşama tek yanıtta birleştirilmez ve A0 uzman analizi kendisi üretmez; önce Aşama 1 ile ortak veri kesiti sabitlenip A1–A4 görev paketleri dağıtılır.
7. Oturum Üst Bilgisi ve Bağlayıcı Kaynak Durumu
Analiz Kimliği (analysis_id): ARFEZ-20261216-0755Z-01
Oturum Kimliği (session_id): SES-20261216-16122026-V70
Rapor Oluşturma Tarihi (report_date_trt): 2026-12-16 (DDMMYYYY: 16122026, Europe/Istanbul)
Karar Zamanı (decision_time_utc): 2026-12-16T07:55:19Z
Veri Geçerlilik Kesiti (asof_date): 2026-12-14 (Tamamlanmış son ABD EOD kapanış barı 2026-12-14; 2026-12-15 ABD EOD barı Yahoo Finance akışında close: None döndüğü için 2026-12-14 PIT kapanış barı esas alınmıştır. Kullanıcının ilettiği 2026-12-16 10:44 TRT fiyat/portföy görüntüsü canlı/pre-market referansı olarak ayrı etiketlenmiştir, EOD barla karıştırılmaz.)
Bağlayıcı Şartname Kaynağı ve Erişim Durumu: ARFEZ_AI_v7.0 (SHA: c35f106f2deb05b1498ce7d619b1e1e5d04ad4de) — ERİŞİLDİ_GITHUB_SALT_OKUNUR (Öncelik 2).
İş Akışı Statüsü: Kullanıcı tanımlı A0–A5 (8 aşamalı) operasyonel koordinasyon düzeni (v7.0 Google/Gemini sentez mimarisinin yerine geçmez; nihai karar yetkisi A5 Gemini'dedir).
7.1. Kapsam, Oturum Tutarlılığı, Sürüm Eşleşmesi ve Evren / PIT Kontrolü
A. Portföy Girdi Durumu (MANUAL_PORTFOLIO — portfolio_input_status: PROVIDED_PARTIAL)
Kullanıcı tarafından sağlanan 16.12.2026 tarihli portföy özeti:
Toplam Portföy (kullanıcı beyanı): $2.113,40 (+$13,56 / %0,65 günlük)
Nakit: $1.176,75 USD + ₺0,43 TL
Açık ABD Hisseleri ($668,37):
GOOGL: $266,29 pozisyon değeri (fiyat $263,87) — adet/maliyet beyan edilmedi (MISSING)
META: $206,29 pozisyon değeri (fiyat $663,00) — adet/maliyet beyan edilmedi (MISSING)
SKHY: $195,78 pozisyon değeri (fiyat $122,31) — Bölüm 76.7.1 gereği SEC CIK 0002120882 / 1:10 ADS & USD kotasyon mutabakatı zorunlu
Açık BIST Pozisyonu (₺13.757,25):
ASELS: ₺13.757,25 (₺352,75 fiyat, -₺897,23 / -%6,12) → Bölüm 74 İlke 2 & 76.7 gereği BIST/TRY Faz-1 çekirdek evren KAPSAM DIŞIDIR (yalnızca raporlama/mutabakat notunda izlenir, otomatik AL/SAT motoruna sokulmaz).
Eksik İç Durum-Depo Alanları (80A.1 33 alan / A3 13 alan / A4 11 alan): entry_date, avg_entry_price, current_quantity, initial_quantity, highest_price_since_entry, current_stop_level, cooldown_until alanları kullanıcı tarafından verilmediği için MISSING / UNKNOWN olarak kilitlenmiştir; A0 tarafından tahmin edilmez ve INFERRED sayılamaz.
B. 40 Sembollük İzleme Listesi Evren & PIT Ön-Kontrolü (Bölüm 76.7 & 76.7.1)
Çekirdek Evren Adayları — S&P 500 (9 hisse): MU, CRM, COF, ETR, LNT, INTC, XEL, MCHP, AEE (Fiyat ≥$5, ADV20 ≥ $20M, ≥252 gün, 5Y/20Q SEC XBRL tam).
Çekirdek Evren Adayları — NASDAQ (≥$5, ≥$20M ADV, ≥252g) (13 hisse): CG, TTMI, BGC, CENX, SONO, RUN, VRNS, SYNA, PAYO (5Y/20Q tam) + CRWV (431g, 1 10-K), GLXY (397g, 1 10-K), TPG (~4Y finansal), ABCL (Kanada menşeli NasdaqGS — domestik/ADR politika teyidi A1/A4'te incelenir).
Evren Dışı (UNIVERSE_INELIGIBLE — 18 sembol, listeden silinmeden işaretlenir):
<$5 Fiyat İhlali: ACHR ($2,97), TE ($1,02, eski FREYR Battery).
ETF Kapsam Dışı: EMXC.
<252 İş Günü Tarihçe İhlali: ACCV (49g + ADV20 $14,10M), SUNB (200g + NYSE S&P 500 dışı), DPC (120g + NYSE S&P 500 dışı / yabancı PLC).
ADV20 < $20M Likidite İhlali: YARW ($3,88M, eski VYNE Therapeutics), BCBP ($3,27M).
NYSE Olup S&P 500 Dışı Kalanlar (10 hisse): CCJ (40-F Kanada), ITT, BWA, ALH, NATL, CLS (Kanada), CRBG, OGE, AA, BXMT (REIT).
PIT Kuralı (Bölüm 76.9 & 77 Adım 3): Tüm verilerde available_at <= 2026-12-16T07:55:19Z ve quality_status == VALID zorunludur.
7.2. Kaynak Envanteri, Eksik Veri ve 7'li Kalite Durum Tablosu
Kaynak Adı	Ajan / Veri Seti Kapsamı	asof_date	available_at (UTC)	Erişim Durumu	Kalite Durumu (7 Etiket)	URL / SHA
ARFEZ_AI_v7.0	Kanonik Ana Şartname (A0–A5)	2026-12-11	2026-12-16T07:37:33Z	Erişildi (Salt Okunur)	VALID	SHA: c35f106f2deb05b1498ce7d619b1e1e5d04ad4de
PROMPT_GOOGLEAI_1.md	A1 Görev Promptu	2026-12-11	2026-12-16T07:37:33Z	Erişildi (Salt Okunur)	VALID	SHA: 19e21cf338a5fbd2cd2d52d2911937289a6262fd
PROMPT_GOOGLEAI_2.md	A2 Görev Promptu	2026-12-11	2026-12-16T07:37:33Z	Erişildi (Salt Okunur)	VALID	SHA: bd58f8a78446706a8d319c3baf53f849a42add59
PROMPT_GOOGLE_AI_4.md	A3 Görev Promptu	2026-12-11	2026-12-16T07:37:33Z	Erişildi (Salt Okunur)	VALID	SHA: 25afb54da38f9a7385507203428bba0d1871b313
PROMPT_GOOGLEAI_5.md	A4 Görev Promptu	2026-12-11	2026-12-16T07:37:33Z	Erişildi (Salt Okunur)	VALID	SHA: acc6c6b1edfe04935d9ad37dbd940ca9f8423b40
PROMPT_GOOGLE_AI_3.md	A0 Görev Promptu	2026-12-11	2026-12-16T07:37:33Z	Erişildi (Salt Okunur)	VALID	SHA: 955c0c20ba571a06f69d3fab344eb55bfd71d85f
PORMPT_GEMINI.md	A5 Görev Promptu	2026-12-11	2026-12-16T07:37:33Z	Erişildi (Salt Okunur)	VALID	SHA: dd3bec6b81dd562b4ca8bfffe5b0101de0810953
SEC EDGAR (company_tickers_exchange.json & submissions/companyfacts)	A1 / A2 Kimlik & XBRL	2026-12-16	2026-12-16T07:50:00Z	Erişildi (Canlı API)	VALID	https://www.sec.gov/files/company_tickers_exchange.json
Yahoo Finance Chart API (EOD 2026-12-14)	A3 OHLCV / ADV20 / Splits	2026-12-14	2026-12-14T21:00:00Z	Erişildi (2026-12-15 barı None)	VALID (12-14 için) / MISSING (12-15 barı)	https://query1.finance.yahoo.com/v8/finance/chart/
US Treasury & CBOE VIX	A5 / Makro	2026-12-15	2026-12-16T07:51:00Z	Erişildi (Canlı CSV)	VALID	https://cdn.cboe.com/api/global/us_indices/daily_prices/VIX_History.csv
Kullanıcı Portföy & 16.12.2026 10:44 TRT Fiyat Tablosu	A4 Portföy / A1–A3 İzleme Listesi	2026-12-16	2026-12-16T07:44:00Z	Sağlandı (Sohbet)	CONFLICT / PARTIAL (fiyatlar pre-market; lot/maliyet MISSING)	NOT_PROVIDED
A1–A4 & A5 Raporları (16122026_*.md)	Aşama 2–5 & 7 Çıktıları	NOT_PROVIDED	NOT_PROVIDED	Eksik	MISSING	NOT_PROVIDED
7'li Kalite ve SPEC_CONFLICT Notu: Bölüm 76.9 (<= 0 → INVALID) vs 78.3/78.4/78A.5.1 (negatif EPS/FCF korunur) çelişkisi SPEC_CONFLICT olarak korunur.
AL / SAT Veri Kapısı Sonucu: 16.12.2026 itibarıyla zorunlu portföy lot/maliyet alanları MISSING ve çalışma zamanı PYTHON_SQL_VERIFIED çıktıları yokken AL tarafında yeni alımlar WAIT("DATA_QUALITY") / WAIT("COLD_START_LOCK"); SAT tarafında MISSING alanlar 0.0 ile doldurulmaz, HOLD (DATA_QUALITY) korunur.
7.3. Üç Katmanlı Kilit ve Statik vs Runtime Doğrulama Tablosu (§2.1 Referanslı)
Parametre / Kilit	Grup	Şartname Değeri (ARFEZ_AI_v7.0)	Statik Kod/Config İncelemesi	Test & Runtime Durumu
LIVE_EXECUTION_ALLOWED	8 Kilit (§2.1-A)	false (Yönetici Özeti, 76.11.0, EK-F)	SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED (0 .py uygulama dosyası)	RUNTIME_UNVERIFIED
AUTO_EXECUTE_DEFAULT	8 Kilit (§2.1-A)	false (Yönetici Özeti, 76.10, 79.3, EK-F)	SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED	RUNTIME_UNVERIFIED
PHASE_1_CORE_ONLY	8 Kilit (§2.1-A)	true (76.11.0, EK-F)	SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED	RUNTIME_UNVERIFIED
ENABLE_PYRAMIDING	8 Kilit (§2.1-A)	false (76.11.0, 77 Adım 13, EK-F)	SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED	RUNTIME_UNVERIFIED
ENABLE_ASYMMETRIC_TPSL	8 Kilit (§2.1-A)	false (76.11.0, EK-F)	SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED	RUNTIME_UNVERIFIED
ENABLE_CAPITAL_ROTATION	8 Kilit (§2.1-A)	false (76.11.0, 86, EK-F)	SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED	RUNTIME_UNVERIFIED
ENABLE_S_VOLUME_INST	8 Kilit (§2.1-A)	false (76.11.0, 78A.4, EK-F)	SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED	RUNTIME_UNVERIFIED
ENABLE_S_VALUATION	8 Kilit (§2.1-A)	false (76.11.0, 78A.3, EK-F)	SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED	RUNTIME_UNVERIFIED
ENABLE_PORTFOLIO_STATE_STORE	4 Faz-1 Bayrağı (§2.1-B)	true (76.11.0, EK-F)	SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED	RUNTIME_UNVERIFIED
ENABLE_CHANDELIER_EXIT	4 Faz-1 Bayrağı (§2.1-B)	true (76.11.0, EK-F)	SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED	RUNTIME_UNVERIFIED
ENABLE_PROFIT_FLOOR	4 Faz-1 Bayrağı (§2.1-B)	true (76.11.0, EK-F)	SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED	RUNTIME_UNVERIFIED
ENABLE_TRIM_COOLDOWN	4 Faz-1 Bayrağı (§2.1-B)	true (76.11.0, EK-F)	SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED	RUNTIME_UNVERIFIED
KELLY_ENABLED	Ayrı Risk Parametresi (§2.1-C)	false (8 kilide dahil değil — 76.4, EK-F risk:)	SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED	RUNTIME_UNVERIFIED
(Açık kararlar ODR-01..ODR-12 ve AK-01..AK-10 için OWNER_DECISION_REQUIRED ve null == LOCKED statüsü korunmuştur.)
7.4. Aşama 1 Özel Çıktısı — Ortak Görev Manifestosu ve 4 Ayrı Görev Mesajı
A. Ortak 15 Alanlı Görev Manifestosu (+ report_date_trt)
JSON
{
  "workflow_mode": "OPERATIONAL_MULTI_AGENT_A0_TO_A5",
  "analysis_id": "ARFEZ-20261216-0755Z-01",
  "session_id": "SES-20261216-16122026-V70",
  "decision_time_utc": "2026-12-16T07:55:19Z",
  "asof_date": "2026-12-14",
  "report_date_trt": "2026-12-16",
  "execution_mode": "MANUAL_PORTFOLIO",
  "data_mode": "EOD",
  "calibration_mode": "COLD_START",
  "symbols": {
    "open_positions_us": ["GOOGL", "META", "SKHY"],
    "open_positions_out_of_scope": ["ASELS"],
    "watchlist_eligible_core": [
      "MU", "CRM", "COF", "ETR", "LNT", "INTC", "XEL", "MCHP", "AEE",
      "CG", "TTMI", "BGC", "CENX", "SONO", "RUN", "VRNS", "SYNA", "PAYO",
      "CRWV", "GLXY", "TPG", "ABCL"
    ],
    "watchlist_universe_ineligible": [
      "SUNB", "CCJ", "ITT", "BWA", "ALH", "NATL", "ACCV", "YARW", "CLS",
      "EMXC", "CRBG", "OGE", "AA", "DPC", "ACHR", "BXMT", "TE", "BCBP"
    ]
  },
  "portfolio_input_status": "PROVIDED_PARTIAL",
  "canonical_spec_version": "ARFEZ_AI_v7.0",
  "canonical_spec_sha": "c35f106f2deb05b1498ce7d619b1e1e5d04ad4de",
  "agent_prompt_versions": {
    "A0": "PROMPT_GOOGLE_AI_3.md@955c0c20ba571a06f69d3fab344eb55bfd71d85f",
    "A1": "PROMPT_GOOGLEAI_1.md@19e21cf338a5fbd2cd2d52d2911937289a6262fd",
    "A2": "PROMPT_GOOGLEAI_2.md@bd58f8a78446706a8d319c3baf53f849a42add59",
    "A3": "PROMPT_GOOGLE_AI_4.md@25afb54da38f9a7385507203428bba0d1871b313",
    "A4": "PROMPT_GOOGLEAI_5.md@acc6c6b1edfe04935d9ad37dbd940ca9f8423b40",
    "A5": "PORMPT_GEMINI.md@dd3bec6b81dd562b4ca8bfffe5b0101de0810953"
  },
  "expected_reports": [
    "16122026_GOOGLE.md",
    "16122026_GOOGLE_2.md",
    "16122026_GOOGLE_AI_4.md",
    "16122026_GOOGLE_AI_5.md",
    "16122026_GOOGLE_AI_3_v2.md",
    "16122026_GEMINI.md",
    "16122026_GOOGLE_AI_3_v3.md"
  ],
  "handoff_status": "STAGE_1_DISPATCHED_AWAITING_A1"
}
B. A1, A2, A3, A4 İçin Doğrudan Gönderilebilir 4 Ayrı Görev Mesajı
Mesaj 1 → A1 (GOOGLE AI) (PROMPT_GOOGLEAI_1.md)
JSON
{
  "analysis_id": "ARFEZ-20261216-0755Z-01",
  "session_id": "SES-20261216-16122026-V70",
  "decision_time_utc": "2026-12-16T07:55:19Z",
  "asof_date": "2026-12-14",
  "report_date_trt": "2026-12-16",
  "agent_id": "A1_GOOGLE_AI",
  "runtime_provider": "Google",
  "runtime_model": "ASSIGNED_AT_RUNTIME",
  "input_files": ["16122026_GOOGLE_AI_3.md", "ARFEZ_AI_v7.0"],
  "received_files": ["16122026_GOOGLE_AI_3.md", "ARFEZ_AI_v7.0"],
  "missing_files": [],
  "expected_output_file": "16122026_GOOGLE.md",
  "sources": ["SEC EDGAR (submissions/companyfacts)", "Şirket IR", "Resmî Borsa Duyuruları"],
  "task_scope": [
    "Açık ABD pozisyonları (GOOGL, META, SKHY) + 22 uygun evren adayı için SEC EDGAR PIT temel finansal kalemler, 8-K olayları, split/temettü ve Bölüm 76.8 bilanço takvimi (BMO/AMC)",
    "SKHY (CIK 0002120882 / 1:10 ADS) ve ABCL (Kanada) kimlik/kotasyon teyidi; ASELS (BIST) kapsam dışı notu",
    "Haber ve olayların operasyon -> gelir -> kârlılık -> nakit akışı etkisi + 1D/5D/20D nitel katalizör yönü (3M: yalnız NON_CANONICAL_HORIZON)"
  ],
  "forbidden_scope": [
    "Fiyat hedefi, DCF/adil değer, ARFEZ_Score/Exit_Risk_Score puanı, teknik analiz/stop-loss, portföy ağırlığı/VaR üretimi ve AL/SAT/HOLD/TRIM/EXIT kararı"
  ],
  "required_outputs": [
    "PIT uyumlu (available_at <= decision_time_utc) SEC/IR olay ve finansal ham veri paketi",
    "GICS sektör/alt-sektör eşlemesi ve split/temettü/earnings takvimi"
  ],
  "handoff_status": "READY_FOR_A1_EXECUTION",
  "missing_data_policy": "Eksik SEC/IR/bilanço verisini MISSING işaretle; 0 veya varsayım üretme."
}
Yapacağı: Açık ABD pozisyonları (GOOGL, META, SKHY) ve çekirdek evrendeki 22 aday hisse için SEC EDGAR (10-K/10-Q/8-K/Form 4), IR açıklamaları, split/temettü ve bilanço takvimini (76.8) PIT kurallarıyla toplamak; 18 uygunsuz sembolü (SUNB..BCBP) evren dışı olarak ayrı raporlamak.
Yapmayacağı: DCF/adil değer, sayısal ARFEZ_Score/Exit_Risk_Score, teknik indikatör/stop, portföy VaR veya AL/SAT/HOLD/WAIT kararı üretmeyecek; 3M fiyat hedefi vermeyecek.
Teslim & Sonraki Ajan Kullanımı: Çıktı 16122026_GOOGLE.md olarak teslim edilir. A2 ham finansal/olay verisini alır; A3 split/temettü ve bilanço takvimini (76.8) alır; A4 GICS ve faktör/olay etiketlerini kullanır.
Mesaj 2 → A2 (GOOGLE AI_2) (PROMPT_GOOGLEAI_2.md)
JSON
{
  "analysis_id": "ARFEZ-20261216-0755Z-01",
  "session_id": "SES-20261216-16122026-V70",
  "decision_time_utc": "2026-12-16T07:55:19Z",
  "asof_date": "2026-12-14",
  "report_date_trt": "2026-12-16",
  "agent_id": "A2_GOOGLE_AI_2",
  "runtime_provider": "Google",
  "runtime_model": "ASSIGNED_AT_RUNTIME",
  "input_files": ["16122026_GOOGLE_AI_3.md", "16122026_GOOGLE.md", "ARFEZ_AI_v7.0"],
  "received_files": ["16122026_GOOGLE_AI_3.md", "ARFEZ_AI_v7.0"],
  "missing_files": ["16122026_GOOGLE.md"],
  "expected_output_file": "16122026_GOOGLE_2.md",
  "sources": ["16122026_GOOGLE.md", "SEC EDGAR XBRL (birincil teyit)"],
  "task_scope": [
    "A1 ham veri ve olay envanterini birincil SEC kaynaklarından çapalamasız kontrol etmek (SOURCE_CONSISTENCY_REVIEW / PRIMARY_SOURCE_VERIFIED)",
    "W-2026-11-B temel skorları, sektör adaptörlü DCF & EV->Equity içsel değer, birim maliyet (c_norm, c_round_trip) ve EDGE (P50_net)",
    "1D/5D/20D kanonik nicel katkı (çalışan Python/SQL motoru yoksa null + NOT_COMPUTED; 3M yalnız NON_CANONICAL_HORIZON, içsel değer != 3M fiyat hedefi)"
  ],
  "forbidden_scope": [
    "Teknik indikatör/stop-loss (RSI, ATR, Stop_struct vb. A3 alanı), portföy VaR/Kill Switch (A4), makro/nihai karar (A5); elle uydurulmuş sayısal skor"
  ],
  "required_outputs": [
    "A1 tutarlılık denetimi, DCF/EV->Equity köprüsü (Target_raw & 79A.3 temel bacak referansı), maliyet/EDGE tablosu ve 5'li çalışma-zamanı kanıtı"
  ],
  "handoff_status": "WAITING_FOR_A1_16122026_GOOGLE_MD",
  "missing_data_policy": "A1 raporu gelmeden veya Python/SQL motoru çalışmadan sayısal tahmin üretme; eksik alanları null + NOT_COMPUTED bırak."
}
Yapacağı: 16122026_GOOGLE.md geldikten sonra A1 verilerini birincil SEC kaynaklarından doğrulamak; W-2026-11-B temel faktörlerini, DCF/EV→Equity (Target_raw + 79A.3), işlem maliyetini ve EDGE (P50_net) çıktısını (motor yoksa null + NOT_COMPUTED) üretmek.
Yapmayacağı: Teknik analiz/stop (A3), portföy VaR/Q_final (A4) ve nihai karar (A5) üretmeyecek; DCF sonucunu otomatik 3M piyasa fiyat hedefi sunmayacak.
Teslim & Sonraki Ajan Kullanımı: Çıktı 16122026_GOOGLE_2.md olarak teslim edilir. A3 yalnızca Target_raw + 79A.3 referansını, A4 ise maliyet/EDGE/78.5 verisini alır.
Mesaj 3 → A3 (GOOGLE AI_4) (PROMPT_GOOGLE_AI_4.md)
JSON
{
  "analysis_id": "ARFEZ-20261216-0755Z-01",
  "session_id": "SES-20261216-16122026-V70",
  "decision_time_utc": "2026-12-16T07:55:19Z",
  "asof_date": "2026-12-14",
  "report_date_trt": "2026-12-16",
  "agent_id": "A3_GOOGLE_AI_4",
  "runtime_provider": "Google",
  "runtime_model": "ASSIGNED_AT_RUNTIME",
  "input_files": ["16122026_GOOGLE_AI_3.md", "16122026_GOOGLE.md", "16122026_GOOGLE_2.md", "ARFEZ_AI_v7.0"],
  "received_files": ["16122026_GOOGLE_AI_3.md", "ARFEZ_AI_v7.0"],
  "missing_files": ["16122026_GOOGLE.md", "16122026_GOOGLE_2.md"],
  "expected_output_file": "16122026_GOOGLE_AI_4.md",
  "sources": ["Birincil OHLCV (asof_date=2026-12-14)", "16122026_GOOGLE.md (split/76.8)", "16122026_GOOGLE_2.md (Target_raw & 79A.3)"],
  "task_scope": [
    "Birincil OHLCV'den S_tech, S_Trend, S_Momentum, Stop_ATR/Stop_struct, Chandelier Exit, Profit Floor (13 alanlı SAT teknik girdi alt kümesi — eksik pozisyon alanları MISSING/UNKNOWN)",
    "20D ADV, spread proxy (L1 NBBO yokluğunda INFERRED + SPEC_CONFLICT notuyla), likidite ve Bölüm 76.8 earnings blackout kontrolü",
    "1D/5D/20D teknik destek/direnç/stop seviyeleri (3M: yalnız NON_CANONICAL_HORIZON yapısal görünüm)"
  ],
  "forbidden_scope": [
    "A2'nin DCF/EV->Equity veya teknik doğrulamasını yapmak, portföy VaR/ES/Q_final hesaplamak (A4), nihai AL/SAT kararı vermek (A5)"
  ],
  "required_outputs": [
    "Teknik/stop ve likidite/spread tablosu (hesaplama motoru çalışmadıysa null + NOT_COMPUTED)",
    "Açık pozisyonlarda eksik maliyet/adet nedeniyle aktif stop hesaplanamayan alanların MISSING beyanı"
  ],
  "handoff_status": "WAITING_FOR_A1_AND_A2",
  "missing_data_policy": "Açık pozisyonlarda entry_price/HWM/qty eksikse varsayılan değer uydurma; MISSING koru ve SAT kararını HOLD (DATA_QUALITY) sınırında bildir."
}
Yapacağı: Birincil 2026-12-14 EOD OHLCV üzerinden teknik trend/momentum, stop seviyeleri (Stop_ATR, Stop_struct, Chandelier, Profit Floor), 20D ADV ve likidite/spread proxy analizini yapmak; A1 split/takvim ve A2 Target_raw/79A.3 referansını almak.
Yapmayacağı: DCF/değerleme veya portföy VaR/Q_final hesaplamayacak, A2'nin değerlemesini doğrulamayacak, nihai karar vermeyecek.
Teslim & Sonraki Ajan Kullanımı: Çıktı 16122026_GOOGLE_AI_4.md olarak teslim edilir. A4 bu rapordaki stop (Stop_active_long) ve likidite/spread çıktısını risk motoruna girdi alır.
Mesaj 4 → A4 (GOOGLE AI_5) (PROMPT_GOOGLEAI_5.md)
JSON
{
  "analysis_id": "ARFEZ-20261216-0755Z-01",
  "session_id": "SES-20261216-16122026-V70",
  "decision_time_utc": "2026-12-16T07:55:19Z",
  "asof_date": "2026-12-14",
  "report_date_trt": "2026-12-16",
  "agent_id": "A4_GOOGLE_AI_5",
  "runtime_provider": "Google",
  "runtime_model": "ASSIGNED_AT_RUNTIME",
  "input_files": ["16122026_GOOGLE_AI_3.md", "16122026_GOOGLE.md", "16122026_GOOGLE_2.md", "16122026_GOOGLE_AI_4.md", "ARFEZ_AI_v7.0"],
  "received_files": ["16122026_GOOGLE_AI_3.md", "ARFEZ_AI_v7.0"],
  "missing_files": ["16122026_GOOGLE.md", "16122026_GOOGLE_2.md", "16122026_GOOGLE_AI_4.md"],
  "expected_output_file": "16122026_GOOGLE_AI_5.md",
  "sources": ["16122026_GOOGLE.md", "16122026_GOOGLE_2.md", "16122026_GOOGLE_AI_4.md", "Kullanıcı Portföy Özeti (16.12.2026)"],
  "task_scope": [
    "MANUAL_PORTFOLIO mutabakatı ($2.113,40 toplam, $1.176,75 USD nakit, GOOGL/META/SKHY $668,37; ASELS kapsam dışı notu; eksik lot/maliyet nedeniyle PARTIAL raporu)",
    "Portföy ağırlıkları, GICS konsantrasyon (<=%30), 60G korelasyon, 252G Tarihsel VaR/ES, stres testi, 11 alanlı özet State Store denetimi, 5-durumlu Kill Switch ve Q_final",
    "COLD_START ve Phase-1 8 kilit (ENABLE_CAPITAL_ROTATION=false, ENABLE_PYRAMIDING=false, KELLY_ENABLED=false) kontrolü"
  ],
  "forbidden_scope": [
    "Yeni teknik stop icat etmek (A3), DCF/değerleme üretmek (A2), bağımsız hisse fiyat hedefi veya nihai AL/SAT kararı vermek (A5)"
  ],
  "required_outputs": [
    "Portföy risk/Kill Switch/Q_final raporu (motor çalıştırılmadıysa ve lot/maliyet eksikse null + NOT_COMPUTED; PARTIAL statüsüyle)"
  ],
  "handoff_status": "WAITING_FOR_A1_A2_A3",
  "missing_data_policy": "GOOGL/META/SKHY için adet/maliyet/giriş tarihi MISSING olduğundan eksik State Store alanlarını uydurma; raporu PARTIAL teslim et ve BLOCKED_BY_RECONCILIATION / eksik veri sınırını açıkça yaz."
}
Yapacağı: A1–A3 çıktıları ile kullanıcının 16.12.2026 portföy özetini mutabakata almak; ağırlıklar, konsantrasyon, 60G korelasyon, 252G Tarihsel VaR/ES, 11 alanlı özet State Store, Kill Switch ve Q_final denetimini yürütmek (lot/maliyet eksikliği nedeniyle PARTIAL).
Yapmayacağı: A3 yerine teknik stop formülü icat etmeyecek, A2 yerine değerleme yapmayacak, hisse fiyat hedefi veya nihai yatırım kararı vermeyecek.
Teslim & Sonraki Ajan Kullanımı: Çıktı 16122026_GOOGLE_AI_5.md olarak teslim edilir; ardından A0 Aşama 6 (16122026_GOOGLE_AI_3_v2.md) çapraz denetimi başlatılır.
C. Beklenen Teslim Takibi ve Bağımlılık Sırası
A0 [Aşama 1: 16122026_GOOGLE_AI_3.md — TAMAMLANDI] → A1 [16122026_GOOGLE.md] → A2 [16122026_GOOGLE_2.md] → A3 [16122026_GOOGLE_AI_4.md] → A4 [16122026_GOOGLE_AI_5.md] → A0 [Aşama 6: 16122026_GOOGLE_AI_3_v2.md] → A5 [16122026_GEMINI.md] → A0 [Aşama 8: 16122026_GOOGLE_AI_3_v3.md].
7.5. Açık Bulgular, Riskler ve Sonraki Adım Yönlendirmesi
Aşama 6 ve Aşama 8 Neden Henüz Çalıştırılamaz: 16122026_GOOGLE.md, 16122026_GOOGLE_2.md, 16122026_GOOGLE_AI_4.md, 16122026_GOOGLE_AI_5.md ve 16122026_GEMINI.md henüz üretilmemiştir (MISSING). A0 bu raporları dolduramaz.
Sağlayıcı Bağımsızlığı (ODR-12): Tüm ajanlar (A0–A5) aynı Google sağlayıcı ailesi içinde görev dağıldığından üretilecek doğrulamalar model_independence_status: NOT_INDEPENDENTLY_VERIFIED statüsünde kalacaktır.
Portföy Eksikliği (PROVIDED_PARTIAL): GOOGL, META, SKHY için adet, ortalama maliyet ve giriş tarihi verilmezse A1–A3 izleme listesi analizleri durmaz, ancak A4 raporu PARTIAL olur ve Aşama 6 sonucu en fazla READY_WITH_LIMITATIONS olabilir.
Sonraki Adım: Kullanıcı Mesaj 1'i A1 (GOOGLE AI)'a göndererek 16122026_GOOGLE.md raporunu ürettirmelidir; sırayla A2 → A3 → A4 tamamlandığında raporları A0 Aşama 6 (16122026_GOOGLE_AI_3_v2.md) denetimine sunabilirsiniz.
GOOGLE 297,00 DOLARDAN 1,00918 LOT ALDIK 16 KASIMDA
META 198,00 DOLARDAN 0,31115 LOT ALDIK 16 KASIMDA
SKHY 198,00 DOLARDAN 1,60072 LOT ALDIK 16 KASIMDA
Gemini 4 Hydrogen
Ran for 33s

Worked for 32s
16122026_GOOGLE_AI_3.md — Aşama 1 Portföy Mutabakat Güncellemesi (Rev. 1)
(Not: 16122026_GOOGLE_AI_3_v2.md dosya adı §5.2 gereği yalnızca Aşama 6'ya ait olduğu için bu kayıt Aşama 1 manifestosunun revizyon eki olarak düzenlenmiştir. A0 uzman analizi üretmez; yalnızca veri tutarlılığı ve birim kontrolü yapar.)
1. Adet ve Güncel Değer Mutabakatı (VALID)
İlk oturumdaki 16.12.2026 portföy tutarları ile yeni iletilen lotlar birebir tutarlıdır:
GOOGL (Nasdaq, CIK 0001652044): 1,00918 lot × $263,87 = $266,29 (entry_date = 2026-11-16, current_quantity = 1,00918)
META (Nasdaq, CIK 0001326801): 0,31115 lot × $663,00 = $206,29 (entry_date = 2026-11-16, current_quantity = 0,31115)
SKHY (Nasdaq, CIK 0002120882 — SK hynix Inc.): 1,60072 lot × $122,31 = $195,78 (entry_date = 2026-11-16, current_quantity = 1,60072)
2. Kritik Birim / Maliyet Çelişkisi Tespiti (CONFLICT — PORTFOLIO_COST_UNIT_AMBIGUITY)
İfadede "297,00 / 198,00 / 198,00 DOLARDAN" (birim fiyat gibi) yazılmış olsa da 2026-11-16 tarihli birincil NasdaqGS OHLCV verisiyle karşılaştırıldığında açık bir birim çelişkisi vardır:
Sembol	2026-11-16 Gerçek Piyasa Aralığı (O / H / L / C)	İletilen Tutar	Birim Fiyat Yorumu (lot × tutar)	Toplam Alım Tutarı Yorumu (tutar / lot)	Durum
GOOGL	$293,81 / $294,14 / $282,96 / $283,72	$297,00	$297,00/hisse → $299,73 (gün içi yüksek $294,14 üstü)	$294,30/hisse ($297,00 toplam)	CONFLICT
META	$640,00 / $640,70 / $620,14 / $626,41	$198,00	$198,00/hisse → $61,61 (piyasa dışı, imkânsız)	$636,35/hisse ($198,00 toplam — gün içi aralıkta)	CONFLICT
SKHY	$124,65 / $125,95 / $120,54 / $122,18	$198,00	$198,00/hisse → $316,94 (piyasa dışı)	$123,69/hisse ($198,00 toplam — gün içi aralıkta)	CONFLICT
Kural (§3 & Bölüm 74): A0, A3 ve A4 bu çelişkiyi kendi başına sessizce düzeltemez (avg_entry_price = $198,00 alınırsa META ve SKHY'de R_gain / Profit Floor tamamen yanlış hesaplanır). Kullanıcı teyidine kadar avg_entry_price alanı CONFLICT olarak işaretlenmiştir.
Diğer State Store Alanları: highest_price_since_entry (HWM), current_stop_level ve cooldown_until kullanıcı tarafından verilmediği için MISSING / UNKNOWN kalır (A3 2026-11-16..2026-12-14 birincil OHLCV'den HWM çıkarımı yapabilir, ancak Profit Floor için birim maliyet teyidi şarttır).
3. Güncellenmiş Manifesto Özeti ve A3 / A4 Mesaj Eki
JSON
{
  "analysis_id": "ARFEZ-20261216-0755Z-01",
  "session_id": "SES-20261216-16122026-V70",
  "portfolio_input_status": "PROVIDED_CONFLICT_COST_UNIT",
  "us_positions_reconciled": [
    {
      "symbol": "GOOGL",
      "cik": "0001652044",
      "exchange": "NasdaqGS",
      "entry_date": "2026-11-16",
      "current_quantity": 1.00918,
      "reported_amount_usd": 297.00,
      "cost_basis_status": "CONFLICT_NEEDS_USER_CONFIRMATION",
      "implied_unit_price_if_notional": 294.2983,
      "hwm_status": "MISSING_IN_INPUT",
      "stop_status": "MISSING_IN_INPUT",
      "cooldown_until": "UNKNOWN"
    },
    {
      "symbol": "META",
      "cik": "0001326801",
      "exchange": "NasdaqGS",
      "entry_date": "2026-11-16",
      "current_quantity": 0.31115,
      "reported_amount_usd": 198.00,
      "cost_basis_status": "CONFLICT_NEEDS_USER_CONFIRMATION",
      "implied_unit_price_if_notional": 636.3490,
      "hwm_status": "MISSING_IN_INPUT",
      "stop_status": "MISSING_IN_INPUT",
      "cooldown_until": "UNKNOWN"
    },
    {
      "symbol": "SKHY",
      "cik": "0002120882",
      "exchange": "NasdaqGS",
      "entry_date": "2026-11-16",
      "current_quantity": 1.60072,
      "reported_amount_usd": 198.00,
      "cost_basis_status": "CONFLICT_NEEDS_USER_CONFIRMATION",
      "implied_unit_price_if_notional": 123.6943,
      "hwm_status": "MISSING_IN_INPUT",
      "stop_status": "MISSING_IN_INPUT",
      "cooldown_until": "UNKNOWN"
    }
  ],
  "out_of_scope_positions": ["ASELS (BIST/TRY — Bölüm 74.2 & 76.7 kapsam dışı)"],
  "blocking_for_A1_A2_A3_buy_research": false,
  "blocking_for_A4_full_sat_reconciliation": true
}
Sonraki Adım (Tek Cümlelik Kullanıcı Teyidi)
A3 (Profit Floor) ve A4 (tam portföy/SAT mutabakatı) hesaplarının kilitlenmemesi için yalnızca şunu doğrulamanız yeterlidir: $297,00 (GOOGL), $198,00 (META) ve $198,00 (SKHY) rakamları hisse başı birim fiyat değil, ödenen toplam dolar alım tutarı mıdır? (Ayrıca varsa kısmi satış yapılıp yapılmadığını belirtin; A1–A3 izleme listesi araştırması bu teyidi beklemeden başlatılabilir.)
Make changes, add new features, ask for anything


