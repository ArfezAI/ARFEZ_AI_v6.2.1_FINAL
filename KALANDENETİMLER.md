ARFEZ AI v6.2.1
6 DENETİM BAŞLIĞI — v5 NİHAİ DÜZELTMELER
Kapsamlı Denetim ve Çözüm Raporu
</div>
Meta	Değer
Rapor Tarihi	07 Aralık 2026
Rapor Sürümü	AUDIT-6TOPIC-2026-12-07-v5.0 (NİHAİ DÜZELTMELER)
Şartname Sürümü	ARFEZ_AI_v6.2.1-REV-B
Kaynak	KISIM VI (Bölüm 74–87) + EK-F/G/H
Denetim Kapsamı	6 ana başlık + 8 ek denetim maddesi (v4 bulguları, şema sayımları ve örnek kod hataları düzeltildi)
Kanıt Profili	S1 (Doküman) + S2 (Statik kod — şartnameye gömülü EK-G prototipi)
GitHub Uygulama Doğrulaması	YAPILMADI — EK-G prototip kodu gerçek uygulamada doğrulanmadı
Sınıflandırma	GİZLİ — ARFEZ proje ekibi
Revizyon Notu (v4 → v5)
v4 denetimi sonrasında tespit edilen algoritma, çalıştırılabilir kod, şema sayımı, SAT gap sayımı ve repo dosya envanteri hataları v5'te tamamen giderilmiştir. Şema alan sayımları ARFEZ_AI_FINAL_v6.2.1_FINAL.md satır numaraları üzerinden birebir doğrulanmıştır.
#	Konu	v4 Hatası	v5 Düzeltmesi
1	KS %50 azaltma algoritması (Bölüm 7.5.2)	v4: güncel pos.current_qty ile today_fills karıştırılıyor; KS dışı satışlar hedefe sayılıyor; ek_qtyde pos.current_qty // 2 kullanılıyor; pos_weight ve already_sold_mv ölü değişken	v5: KS tetiklendiği anda sabit başlangıç snapshot'ı (ks_snapshot), yalnızca ks_event_id ile ilişkili benzersiz fill_id kayıtları ve başlangıç miktarına göre tutarlı tavan sınırı
2	Transactional Outbox durum makinesi (Bölüm 7.3)	v4: mark_for_retry() FAILED yapıyor ama process_next() yalnızca PENDING / stale PROCESSING alıyor; commit() eksik; position_id yerine task.decision_id kullanılıyor	v5: Açık durumlar (PENDING, PROCESSING, RETRY_PENDING, SENT, PARTIALLY_FILLED, FILLED, REDDEDİ, UNKNOWN_NEEDS_RECONCILIATION, DEAD_LETTER), yeniden gönderim öncesi broker sorgusu, explicit task.position_id ve commit()
3	projected_weight hesabı (Bölüm 7.4)	v4: gerçekleşmemiş pending_sell_weight düşülerek kapasite erken açılıyor; mevcut aday same_cycle_buy_weight içinde çift sayılabiliyor	v5: Gerçekleşmemiş satışlar risk azaltımı olarak düşülmez; decision_id filtresiyle çift sayım engellenir
4	Pozisyon Boyutlandırma & CashLedger kod hataları (1.3, 7.2, 7.8)	v4: al_step_10_11 içinde tp_offset, symbol tanımsız; özsermaye <=0 yok; actual_risk c_round_trip içermiyor; CashLedger.process_buy_fill içinde commission tanımsız	v5: Eksik parametreler, equity <= 0 koruması, tüm parasal girdiler için para birimi tutarlılığı, c_round_trip dahil risk kontrolü ve commission entegrasyonu tamamlandı
5	Şema, SAT gap ve depo sayımları (2.4, 6.1, 6.2, 6.3)	v4: PositionState (31/7/4 yazıp 32/12/6 listeleme), SatDecision (40 alan iddiası vs 29 üst seviye), SAT gap (12 deyip 11 aktif), repo ("25 .md")	v5: PositionState (32 Spec = 14 aynı + 6 isim farkı + 12 eksik; 24 Kod = 14 + 6 + 4 ekstra), SatDecision (29 üst seviye / 40 yaprak; 17 top-level eksik + 9 isim farkı + 11 kod-ekstra), SAT 11 aktif gap (58 ana toplam), repo 27 dosya (19 .md + 8 uzantısız, 0 .py)
Yönetici Özeti
v5 Düzeltme Notu: v4'teki kod/algoritma açıkları (al_step_10_11, CashLedger, OutboxWorker, projected_weight, KS %50), şema alan sayımları (PositionState, SatDecision), SAT aktif gap toplamı ve depo dosya envanteri doğrudan ARFEZ_AI_FINAL_v6.2.1_FINAL.md ve depo ağacı üzerinden doğrulanarak düzeltilmiştir.
Kritik Bulgular (v5):
AL Motoru TAMAMEN KODLANMAMIŞ: 14 adımın 10'u için hiç modül yok. 10 aralık, 5 KRİTİK. EK-G prototipinde SAT tarafı için kod var, ancak bu kod şartnameye gömülü prototiptir; GitHub uygulama deposunda doğrulanmamıştır.
SAT Motoru 1 KRİTİK Aralığı: Kill Switch rejimi geçersiz kılma uygulanmamış (GAP-SAT-01; toplam 11 aktif gap, 2 v1 hatası kaldırıldı).
Risk Motoru YOK: VaR/ES, Kill Switch 5-durum, sektör/faktör/korelasyon limitleri — hiçbiri EK-G prototipinde yok. 8 aralık, 4 KRİTİK.
PIT Altyapısı Yarım: pit_guard.py filtre helper var ama pit_store.py YOK. 10 gap, 3 KRİTİK.
Test Kapsamı Eksik + Kanıt YOK: 31 test mevcut (20 spec zorunlu: 19 EVET + 1 EKSİK; 11 ek test). Walk-forward backtest ve 4-lü ablation hiç çalıştırılmadı. Test kanıtı 4 aşamada değerlendirilmeli — aşama 3 (uygulama deposu entegrasyonu) YOK.
EK-G Prototip vs GitHub Uygulama: GitHub'daki ARFEZ_AI_v6.2.1_FINAL deposu (main dalı) toplam 27 dosya içerir (19 .md dosyası + 8 uzantısız görev belgesi) — HİÇ .py dosyası yok.
Canlı Kilit Spec Çelişkisi: Şartname satır 42: "statik kilit" vs satır 3764/5946: "PaperTradingGate açabilir". Spec düzeyinde çözülmelidir.
Execution Authority Ayrımı: Bölüm 80.3 doğrulandı: Kill Switch emir yetkisi vermez. SAT TRIM/EXIT öneri → emir dönüşümü ayrı execution katmanı + AUTO_EXECUTE_DEFAULT kontrolü.
Nihai Sonuç (v5): Sistem mevcut halde IMPLEMENTED_TESTED statüsüne ulaşmamıştır. LIVE_EXECUTION_ALLOWED açılmamalıdır. 17 KRİTİK ana gap + 5 P0 ek madde kapatılana kadar sistem yalnızca PAPER simülasyon modunda araştırma için kullanılabilir.
Denetim 1: AL Motoru (14 Adım + Puanlama + Position Sizing)
1.1 Şartname Gereksinimleri (Bölüm 77, 78, 79)
Adım	Başlık	Sorumlu Modül
1	Mod ve Kill Switch Ön Kontrolü	risk_engine.py + execution_adapter.py + portfolio_state_store.py
2	Evren ve Takvim Doğrulaması	(özel modül yok)
3	Veri ve PIT Kapısı	pit_store.py + pit_guard.py
4	Piyasa Rejimi ve Olay/Earnings Kapısı	(regime classifier)
5	Deterministik Analiz Motorları (paralel 6 motor)	scoring_engine.py
6	ARFEZ Yön Skoru (W-2026-11-B)	scoring_engine.py
7	Tahmin ve Dağılım Motoru (P10/P50/P90)	forecast_engine.py
8	İstatistiksel Kalibrasyon	forecast_engine.py + değerlendirme/calibration.py
9	Stop-Loss Hesabı (ATR + yapısal)	risk_engine.py
10	Maliyet, Likidite, Gap + ASYMMETRIC_EDGE kontrolü	risk_engine.py
11	Pozisyon Boyutlandırma (Q_final)	risk_engine.py
12	Portföy Risk ve Tarihsel VaR Kapısı	risk_engine.py
13	Nihai Karar + Kill Switch Son Kontrolü + Label	risk_engine.py + audit_trail.py
14	Denetim İzi Kaydı	audit_trail.py
1.2 Puanlama Mekanizması (Bölüm 78)
Kod
SignedScore = Σ w_i × S_i ∈ [-1, +1]
ARFEZ_Score = 50 + 50 × SignedScore ∈ [0, 100]
Faktör	Ağırlık (W-2026-11-B)
Teknik Trend ve Yapı	0.15
Teknik Momentum ve Volatilite	0.10
Makro Rejim ve Ekonomik Koşullar	0.13
Temel Büyüme ve Operasyonel Performans	0.13
Değerleme ve Adil Değer (DCF)	0.11
Sektör ve Rekabet Konumu	0.09
Cross-Asset ve Piyasa Genişliği	0.08
Finansal Sağlık ve Bilanço Riski	0.08
Haber ve Katalizör Etkisi	0.08
Analist Revizyonları	0.03
Seçenekler / Konumlandırma	0.02
TOPLAM	1.00
1.3 Pozisyon Boyutlandırma (Bölüm 79.2) — v5 6 Güvenlik Kontrolü Tam ve Çalıştırılabilir Kod
Formül:
Kod
Q_planned = floor(Equity × risk_pct × Conf_Mult / ((Entry - Stop_active) + c_round_trip))
Q_gap = floor(Equity × STRESS_RISK_BUDGET_PCT / ((Entry - Exit_stress) + c_round_trip))
Q_liq = floor(MAX_ADV_PARTICIPATION × ADV_20_USD / Entry)
Q_final = min(Q_planned, Q_gap, Q_liq, Q_port_limits)
v5 DÜZELTME — 6 Güvenlik Kontrolü + Eksik Değişken/Maliyet Düzeltmeleri:
v4'teki al_step_10_11() örneğin de tp_offset ve symbol parametreleri tanımsızdı, equity <= 0 koruması yoktu, para birimi kontrolü yalnızca tek bir argümana bakıyordu ve actual_risk hesabında c_round_trip eksikti. v5'te tüm eksikler giderilmiştir:
Kontrol	Formül	İhlal Durumu
1. Mesafesi pozitif durdur	Giriş - Stop_active > 0 (ve Öz sermaye > 0, c_round_trip >= 0)	Sıfır/negatif → BEKLE('INVALID_RISK_INPUT')
2. Stress mesafesi pozitif	Giriş - Exit_stress > 0	Sıfır/negatif → WAIT('INVALID_GAP_STRESS')
3. ADV ve fiyat geçerli	ADV_20_USD > 0 VE Giriş > 0 VE ADV_20_USD ≥ MIN_ADV_USD (20M$)	Geçersiz → WAIT('INVALID_LIQUIDITY_INPUT')
4. Q_final negatif olamaz	Q_final ≥ 0, sonra Q_final >= 1	Negatif → 0, < 1 → BEKLE('POSITION_NOT_FEASIBLE')
5. Lot sonrası risk tekrar kontrol	actual_risk = Q_final × ((Entry - Stop_active) + c_round_trip) / Equity	actual_risk > risk_pct × 1.1 → WAIT('RISK_BUDGET_EXCEEDED_AFTER_ROUNDING')
6. Aynı para birimi	price_currency == equity_currency == cost_currency == adv_currency == 'USD'	Farklı → WAIT('CURRENCY_MISMATCH')
v5 Çözüm — Çalıştırılabilir al_step_10_11():
Python
from math import floor

def al_step_10_11(
    symbol: str,
    entry: float,
    target_effective: float,
    tp_offset: float,
    stop_active: float,
    exit_stress: float,
    adv_20_usd: float,
    equity: float,
    risk_pct: float,
    conf_mult: float,
    c_round_trip: float,
    asym_active: bool,
    q_port_limit: int,
    price_currency: str = 'USD',
    equity_currency: str = 'USD',
    cost_currency: str = 'USD',
    adv_currency: str = 'USD',
):
    """AL Adım 10 (maliyet/likidite/gap + ASYM_EDGE) + Adım 11 (position sizing)."""

    # === KONTROL 6: Tüm parasal girdiler için para birimi tutarlılığı ===
    currencies = {price_currency, equity_currency, cost_currency, adv_currency}
    if currencies != {'USD'}:
        return WaitResult('CURRENCY_MISMATCH', f'Expected all USD, got {currencies}')

    # === ÖN KOŞUL: Özkaynak ve maliyet geçerliliği ===
    if equity <= 0 or risk_pct <= 0 or conf_mult <= 0 or c_round_trip < 0:
        return WaitResult(
            'INVALID_EQUITY_OR_RISK_PARAM',
            f'equity={equity}, risk_pct={risk_pct}, conf_mult={conf_mult}, c_round_trip={c_round_trip}'
        )

    # === KONTROL 3: ADV ve fiyat geçerli ===
    if not (entry > 0 and adv_20_usd > 0 and adv_20_usd >= MIN_ADV_USD):
        return WaitResult('INVALID_LIQUIDITY_INPUT', f'symbol={symbol}, entry={entry}, adv_20={adv_20_usd}')

    # === KONTROL 1: Stop mesafesi pozitif ===
    stop_distance = entry - stop_active
    if stop_distance <= 0:
        return WaitResult('INVALID_RISK_INPUT', f'symbol={symbol}, stop_distance={stop_distance}')

    # === KONTROL 2: Stress mesafesi pozitif ===
    stress_distance = entry - exit_stress
    if stress_distance <= 0:
        return WaitResult('INVALID_GAP_STRESS', f'symbol={symbol}, stress_distance={stress_distance}')

    # === ASYMMETRIC_EDGE_INSUFFICIENT kontrolü (AL giriş kapısı, Bölüm 79B.2) ===
    p50_net = (target_effective - entry - c_round_trip) / entry
    if asym_active and p50_net < MIN_EDGE_SAFETY_MARGIN:
        return WaitResult('ASYMMETRIC_EDGE_INSUFFICIENT', f'symbol={symbol}, p50_net={p50_net}')
    if not asym_active and p50_net < 0:
        return WaitResult('EDGE_INSUFFICIENT', f'symbol={symbol}, p50_net={p50_net}')

    # === Effective_RR kontrolü ===
    eff_rr = compute_effective_rr_net(
        target_effective=target_effective,
        entry=entry,
        tp_offset=tp_offset,
        stop_active=stop_active,
        c_round_trip=c_round_trip,
    )
    if eff_rr < 1.5:
        return WaitResult('EFFECTIVE_RR_INSUFFICIENT', f'symbol={symbol}, eff_rr={eff_rr}')

    # === Position sizing (Bölüm 79.2) ===
    q_planned = floor(equity * risk_pct * conf_mult / (stop_distance + c_round_trip))
    q_gap = floor(equity * STRESS_RISK_BUDGET_PCT / (stress_distance + c_round_trip))
    q_liq = floor(MAX_ADV_PARTICIPATION * adv_20_usd / entry)
    q_port = max(0, int(q_port_limit))  # Bölüm 7.4 projected_weight limiti üzerinden hesaplanan kalan kapasite

    # === KONTROL 4: Q_final negatif olamaz ===
    q_final = min(q_planned, q_gap, q_liq, q_port)
    if q_final < 0:
        q_final = 0
    if q_final < 1:
        return WaitResult('POSITION_NOT_FEASIBLE', f'symbol={symbol}, q_final={q_final}')

    # === KONTROL 5: Lot yuvarlaması sonrası toplam maliyet dahil gerçek risk tekrar kontrol ===
    actual_risk = q_final * (stop_distance + c_round_trip) / equity
    if actual_risk > risk_pct * 1.1:  # %10 tolerans
        return WaitResult(
            'RISK_BUDGET_EXCEEDED_AFTER_ROUNDING',
            f'symbol={symbol}, actual_risk={actual_risk}, budget={risk_pct}'
        )

    return DecisionResult(
        symbol=symbol,
        action='BUY_CANDIDATE',
        q_final=q_final,
        stop_price=stop_active,
        q_planned=q_planned,
        q_gap=q_gap,
        q_liq=q_liq,
        q_port=q_port,
        effective_rr_net=eff_rr,
        risk_pct_applied=risk_pct,
        single_trade_risk_pct_preserved=True,
    )
1.4 Mevcut Uygulama Durumu
Önemli Ayrım: Aşağıdaki durum EK-G prototip koduna göre değerlendirilmiştir. GitHub'daki ARFEZ_AI_v6.2.1_FINAL deposunda 27 dosya bulunur (19 .md + 8 uzantısız görev belgesi) — HİÇ .py dosyası yoktur.
Adım	Başlık	EK-G Prototip	durum	Boşluk
1	Mod ve Kill Switch	portfolio_state_store.py (bekleme süresi)	KISMİ	risk_engine.py YOK
2	Evren/Takvim	Hiçbiri	YOK	Evren mantığı yok
3	PIT Kapısı	pit_guard.py (yardımcı)	KISMİ	pit_store.py YOK
4	Rejim/Kazançlar	Hiçbiri	YOK	Rejim sınıflandırıcı yok
5	6 Analiz Motoru	Hiçbiri	YOK	scoring_engine.py yok
6	ARFEZ Skoru	Hiçbiri	YOK	Toplayıcı yok
7	Forecast (P10/P50/P90)	Hiçbiri	YOK	forecast_engine.py yok
8	Kalibrasyon	Hiçbiri	YOK	Isotonic Regression yok
9	Stop-Loss	sell_engine.py (math helpers)	KISMİ	AL-side risk_engine.py yok
10	Maliyet/Likidite/Gap + ASYM_EDGE	sell_engine.py (math helpers)	KISMİ	AL-side caller yok; ASYM_EDGE AL'de yok
11	Position Sizing	Hiçbiri	YOK	Q_planned/Q_gap/Q_liq/Q_final yok
12	VaR Kapısı	Hiçbiri	YOK	risk_engine.py yok
13	Nihai Karar + Label	Hiçbiri	YOK	Decision label matrix yok
14	Audit Trail	Hiçbiri	YOK	audit_trail.py yok
1.5 Tespit Edilen Boşluklar (10 gap, 5 KRİTİK)
**GAP-AL-01 (KRİTİK): ** scoring_engine.py hiç yok.
**GAP-AL-02 (KRİTİK): ** forecast_engine.py hiç yok.
**GAP-AL-03 (KRİTİK): ** risk_engine.py hiç yok.
**GAP-AL-04 (KRİTİK): ** audit_trail.py hiç yok. İlke 9 ihlal.
**GAP-AL-05 (KRİTİK): ** pit_store.py hiç yok.
**GAP-AL-06 (ORTA): ** execution_adapter.py yok.
**GAP-AL-07 (ORTA): ** backtest_engine.py yok.
**GAP-AL-08 (DÜŞÜK): ** Pullback %50 — Conf_Mult ilişkisi belirsiz.
**GAP-AL-09 (DÜŞÜK): ** Bölüm 79.2 markdown rendering hatası.
**GAP-AL-10 (ORTA): ** ASYMMETRIC_EDGE_INSUFFICIENT AL Adım 10'da yok. AL giriş kapısı (Bölüm 79B.2). test_min_edge_safety_margin_asymmetric testi EK-G.5'te eksik.
1.6 Çözüm Önerileri
**ÇÖZÜM-AL-01: ** scoring_engine.py. 6 motor + W-2026-11-B + normalize_weights.
**ÇÖZÜM-AL-02: ** forecast_engine.py. Quantile GBM + 3 olasılık + İzotonik.
**ÇÖZÜM-AL-03: ** risk_engine.py. Stop + konum boyutlandırma + VaR/ES + Kill Switch.
**ÇÖZÜM-AL-04: ** audit_trail.py. Hash chain + erişim izinleri + WORM yedek.
**ÇÖZÜM-AL-05: ** pit_store.py. UNIQUE(entity_id, asof_date, data_type, kaynak, revision_no).
**ÇÖZÜM-AL-06: ** execution_adapter.py.
**ÇÖZÜM-AL-07: ** backtest_engine.py. Yürüyerek ilerleme 9/3.
**ÇÖZÜM-AL-08: ** Geri çekme %50 = Conf_Mult × 0.5.
**ÇÖZÜM-AL-09: ** Bölüm 79.2 markdown düzelt.
**ÇÖZÜM-AL-10 (v5): ** AL Adım 10'a ASYMMETRIC_EDGE_INSUFFICIENT + 6 güvenlik kontrolü + equity <= 0/para birimi/c_round_trip doğrulaması ekle (Bölüm 1.3'teki çalıştırılabilir kod).
Denetim 2: SAT Motoru (10 Adım + Stop + Kâr Koruma + Satış Kararları)
2.1 Şartname Gereksinimleri (Bölüm 77A, 78A, 79A, 79B)
Adım	Başlık	İşlev
1	Mod ve Kill Switch Ön Kontrolü	ENGELLI→SAT_DISABLED; KILITLENDI→HEPSI ÇIKIŞ; KISITLI/TETIKLENMIŞ→SAT devam et
2	Portfolio State Store Yükleme	Tüm açık pozisyonları yükle
3	Veri ve PIT Kapısı	available_at <= decision_time VE quality_status == GEÇERLI
4	Hard Stop ve Temel Tez Kontrolü	Avize/Kar Katı→ÇIKIŞ; Kazanç Açığı>%10→ÇIKIŞ
5	Piyasa Rejimi + Parametre Kalibrasyonu	KS KISITLI→RISK_OFF, TETIKLENDI/TUTUŞTU→CRISIS_STRESS
6	SAT Skorlama Motoru (5 alternatif motor)	Exit_Risk_Score = Σ w_i × S_i ∈ [0,100]
7	Profit Floor + Mandet + Asimetrik TP ön sırada	R_gain≥2R→BE+%2; ön çalışan TP
8	Soğuma Kontrolü	TRIM_25=1g, TRIM_50/75=5g, EXIT=10g
9	Aksiyon Belirleme (±3 histerezis) + Gün İçi Yaka	Skor<50→TUT; ... ≥92→ÇIKIŞ
10	Sermaye Rotasyonu + Denetim İzi	TRIM/EXIT→FREED NAKIT T-BILL; 34 audit alanı
2.2 Stop Seviyeleri ve Kâr Koruma (Bölüm 79A, 79B)
Avize Çıkışı:
Kod
CE_t = max(High_{t-21..t}) - M_eff × ATR_14,t
Kâr Tabanı (R tabanlı):
R_gain Aralığı	Kâr Tabanı
R_gain < 1.0	Pasif
1.0 ≤ R_gain < 2.0	P_entry × 1.02 (başa baş + %2)
R_gain ≥ 2.0	P_entry + α × (HWM - P_entry)
2.3 Mevcut Uygulama Durumu (EK-G.3 prototip)
Düzeltilmiş sayım: 5 EVET, 5 KISMİ.
Adım	Başlık	Kod Konumu	Durum	Gap
1	Mod ve KS	evaluate() L527-548 (LATCHED only)	KISMİ	DISABLED check yok; KS regime override yok
2	State Store	pipeline.run_sat_step() L48	EVET	Tek sembol fetch
3	PIT Kapısı	evaluate() L485-518	KISMİ	OHLCV available_at kontrolü yok
4	Hard Stop/Tez	evaluate() L551-575, L710	EVET	Close-price basis
5	Rejim Kalibrasyon	evaluate() L584-586	KISMİ	KS regime override yok (GAP-SAT-01)
6	SAT Skorlama	evaluate() L588-621	EVET	Crowding×10 magic number
7	Profit Floor/TP	evaluate() L623-750	EVET	Lock timing: başarısız satış riski (GAP-SAT-13)
8	Cooldown	evaluate() L711, L751-753	EVET	Hard Stop/Thesis exempt
9	Aksiyon ±3 Histerezis	evaluate() L727-775	KISMİ	±3 histerezis bandı yok
10	Rotasyon + Audit	pipeline.run_sat_step() L73-87	KISMİ	34 audit alanından 5 persist
2.4 Tespit Edilen Boşluklar (11 aktif gap, 1 KRİTİK; 2 v1 hatası kaldırıldı)
**GAP-SAT-01 (KRİTİK): ** Kill Switch regime override uygulanmamış.
**GAP-SAT-02 (ORTA): ** ±3 histerezis bandı yok.
**GAP-SAT-03 — KALDIRILDI: ** v1 hatası. ASYMMETRIC_EDGE AL'ye taşındı.
**GAP-SAT-04 (ORTA): ** DISABLED execution_mode check yok.
**GAP-SAT-05 (ORTA): ** c_round_trip default 0.0.
**GAP-SAT-06 (ORTA): ** OHLCV girdi PIT kontrolü yok.
**GAP-SAT-07 (DÜŞÜK): ** crowding_score × 10.0 magic number.
**GAP-SAT-08 (DÜŞÜK): ** close × 0.999 cap.
**GAP-SAT-09 (DÜŞÜK): ** Default target_price = entry × 1.15.
**GAP-SAT-10 — KALDIRILDI: ** v1 hatası. Bölüm 76.8 %5 > gap → %50 küçültme tanımlı.
**GAP-SAT-11 (DÜŞÜK): ** confidence_score formülü spec'te tanımsız.
**GAP-SAT-12 (DÜŞÜK): ** SatDecision şema uyumsuzluğu: Spec 29 top-level alandan 17'si (+6 nested alt alan) eksik, 9 alan farklı isimde (v5 düzeltme — Bölüm 6.3'e bakın).
**GAP-SAT-13 (ORTA): ** front_run_tp_executed lock başarısız satışta kalıcılaşma riski.
2.5 Çözüm Önerileri
**ÇÖZÜM-SAT-01: ** evaluate()'ye KS regime override ekle.
**ÇÖZÜM-SAT-02: ** PositionState'a last_action_threshold. ±3 histerezis.
**ÇÖZÜM-SAT-04: ** DISABLED check ekle.
**ÇÖZÜM-SAT-05: ** c_round_trip cfg'den oku.
**ÇÖZÜM-SAT-06: ** Data Sanity Guard'a available_at kontrolü (None → PIT_MISSING).
**ÇÖZÜM-SAT-07/08/09: ** Magic number'ları EK-F'e taşı.
**ÇÖZÜM-SAT-12 (v5): ** SatDecision'a eksik 17 top-level alanı (+ cooldown_state ve capital_rotation_candidate alt alanlarını) ekle ve 9 isim farkını senkronize et (Bölüm 6.3).
**ÇÖZÜM-SAT-13: ** front_run_tp lock rollback mekanizması.
Denetim 3: Portföy Riski (VaR, Sektör/Faktör, Korelasyon, Risk Bütçesi)
3.1 Şartname Gereksinimleri (Bölüm 76.4, 80)
Risk Parametreleri (Bölüm 76.4):
Parametre	Değer	Kural
SINGLE_TRADE_RISK_PCT	0.01	CALIBRATED — %1
COLD_START_RISK_PCT	0.005	COLD_START — %0.5
STRESS_RISK_BUDGET_PCT	0.015	Gap stres tavanı %1.5
PORTFOLIO_STRESS_CAP_PCT	0.08	Eş zamanlı stres tavanı %8
MAX_POSITION_WEIGHT	0.07 (Core: 0.10)	Tek hisse
MAX_SECTOR_WEIGHT	0.25 (max 4 hisse)	Tek GICS sektör
MAX_FACTOR_WEIGHT	0.30	Tek faktör
MAX_ACTIVE_POSITIONS	12	Eş zamanlı
VAR_95_DAILY_LIMIT	0.025	Historical Simulation %2.5
VAR_99_DAILY_LIMIT	0.040	Historical Simulation %4.0 + ES
VAR_WINDOW_DAYS	252	Tarihsel pencere
CORR_REDUCE_THRESHOLD	> 0.75	%50 boyut kes
CORR_MERGE_THRESHOLD	> 0.90	Yeni pozisyon açma
KELLY	KAPALI	İlk sürüm
3.2 Mevcut Uygulama Durumu
risk_engine.py SPECIFIED_NOT_IMPLEMENTED. Tüm risk fonksiyonları eksik.
3.3 Tespit Edilen Boşluklar (8 gap, 4 KRİTİK)
**GAP-RISK-01 (KRİTİK): ** risk_engine.py yok.
**GAP-RISK-02 (KRİTİK): ** Kill Switch 5-durum makinesi yok.
**GAP-RISK-03 (KRİTİK): ** VaR/ES hesaplama yok.
**GAP-RISK-04 (KRİTİK): ** Position sizing kodlanmamış.
**GAP-RISK-05 (ORTA): ** Sektör/faktör/korelasyon limit kontrolü yok.
**GAP-RISK-06 (ORTA): ** Gap_99 hesaplama yok.
**GAP-RISK-07 (ORTA): ** STRESS_RISK_BUDGET_PCT ve PORTFOLIO_STRESS_CAP_PCT uygulanmıyor.
**GAP-RISK-08 (DÜŞÜK): ** Kelly altyapısı yok.
3.4 Çözüm Önerileri (v4 Revize)
**ÇÖZÜM-RISK-01: ** risk_engine.py. %100 test coverage.
**ÇÖZÜM-RISK-02: ** Kill Switch state machine. 5 durum + hysteresis + 8 reset koşulu.
**ÇÖZÜM-RISK-03: ** VaR/ES Historical Simulation.
**ÇÖZÜM-RISK-04: ** Position sizing + 6 güvenlik kontrolü (Bölüm 1.3).
**ÇÖZÜM-RISK-05: ** Sektör/faktör/korelasyon limit kontrolü.
**ÇÖZÜM-RISK-06 (v4 DÜZELTME — GAP_99 dağılım tanımı + fallback): ** v3'te iki sorun vardı: (1) koşullu mu genel dağılım mı belirsiz; (2) mevcut pozisyonlar için fallback çelişkili. v4 düzeltme:
DAĞILIM TANIMI: KOŞULLU dağılım (yalnızca negatif getiriler)
Long pozisyon için gap riski = aşağı yönlü gece boşluğu
Tüm dağılım değil, yalnızca loss tail'i
def compute_gap_99(self, overnight_returns_252):
"""Koşullu dağılım: yalnızca NEGATIF overnight return'ler."""
downside_gaps = [r for r in overnight_returns_252 if r < 0]
if len(downside_gaps) < 10:
return None # yetersiz örnek
%1 percentile = en kötü %1 (negatif sayı)
gap_99 = abs(np.percentile(downside_gaps, 1)) # pozitif değer
return gap_99
FALLBACK — YENİ AL İŞLEMİ:
gap_99 None → güvenilir veri yok → AL WAIT
if gap_99 is None:
return WAIT('GAP_99_INSUFFICIENT_DATA')
exit_stress = min(stop_active, entry * (1 - gap_99))
q_gap = floor(equity * STRESS_RISK_BUDGET_PCT /
((entry - exit_stress) + c_round_trip))
FALLBACK — MEVCUT POZİSYONLAR (SAT tarafı):
v3 hatası: exit_stress=stop_active, Q_gap=Q_planned 'konservatif' demişti.
Bu YANLIŞ — gap riskini hesaba katmamak konservatif değildir.
v4: Mevcut pozisyonlar için stres riski AYRI tanımlanmalı:
def sat_position_stress_assessment(pos, gap_99):
if gap_99 is None:
# Güvenilir gap verisi yok — mevcut pozisyon için:
# 1. Stres çıkışı = stop_active (gap hesaba katılmaz)
# 2. ANCAK stress risk bayrağı YÜKSEK (denetim)
# 3. Kill Switch tetikleyicilerini sıkılaştır (eşik düşür)
# 4. Pozisyon boyutu YAPMA (yeni AL yok — zaten mevcut pozisyon)
# 5. EXIT önceliği artır (Exit_Risk_Score threshold düşür)
return {
'exit_stress': pos.current_stop, # gap hesaba
katılmaz'stress_risk_flag': 'HIGH_NO_GAP_DATA',
'ks_threshold_multiplier': 0.8, # Kill Switch eşiklerini %20
düşür'exit_risk_threshold_multiplier': 0.9, # EXIT threshold düşür'audit_reason
': 'GAP_99_UNAVAILABLE_ CONSERVATIVE_MODE'
}
gap_99 var → normal hesaplama
exit_stress = min(pos.current_stop, pos.current_price * (1 - gap_99))
return {'exit_stress': exit_stress, 'stress_risk_flag': 'NORMAL'}
ÖZET: gap_99 yoksa yeni AL yok; mevcut pozisyonlar için sıkı rejim
**ÇÖZÜM-RISK-07 (v4 DÜZELTME — stres testi sıfır/negatif özsermaye): ** v3'te sıfır riskle sıfır/negatifte total_net_equity bölünme. v4 düzeltme:
def run_stress_test(kendi, portföy, senaryolar
): senaryolar için:
# Toplam net özkaynak
nakit = portfolio.cash_balance
positions_mv = summa(p.current_qty * p.current_price portföyde p pozisyonlar)
borç = portfolio.debt_balance
total_net_equity = nakit + positions_mv - borç
Kod
# v4 DÜZELTME: equity sıfır/negatif kontrolü
if total_net_equity <= 0:
  # Negatif equity → zaten iflas durumu
  audit_log('STRESS_TEST_NEGATIVE_EQUITY',
           equity=total_net_equity, scenario=scenario.name)
  return STRESS_TEST_FAILED_NEGATIVE_EQUITY

# Pozisyon bazlı stres P&L (güncel piyasa değeri üzerinden)
position_stress_pnl = []
for pos in portfolio.positions:
  current_mv = pos.current_qty * pos.current_price  # güncel, avg_entry DEĞİL
  shock = scenario.get(pos.symbol, scenario.get('default_shock', -0.20))
  pos_pnl = current_mv * shock
  position_stress_pnl.append(pos_pnl)

# Nakit için senaryo etkisi
cash_stress_pnl = cash * scenario.get('cash_shock', 0)

# Toplam stres kaybı
total_stress_loss = sum(position_stress_pnl) + cash_stress_pnl

# Stres sonrası net özkaynak
stressed_equity = total_net_equity + total_stress_loss

# Stres drawdown
stress_max_dd = compute_max_drawdown_under_stress(portfolio, scenario)

# Eşik kontrolü (negatif oranlar)
stress_loss_pct = total_stress_loss / total_net_equity  # negatif
if stress_max_dd < -0.20:
  return WARNING_STRESS_TEST_FAILED
if stress_loss_pct < -0.08:
  return STRESS_CAP_BREACH
v4 düzeltmeler:
- total_net_equity ≤ 0 → STRESS_TEST_FAILED_NEGATIVE_EQUITY
- portfolio_value = total_net_equity (nakit + pozisyon - borç)
- pos_pnl = current_price (avg_entry DEĞİL)
- cash_stress_pnl dahil
- borç dahil
**ÇÖZÜM-RISK-08: ** risk_engine.py için 5 test dosyası.
Denetim 4: Veri Güvenilirliği (PIT, Gecikme, Eksik Veri, Kaynak Çelişkileri)
4.1 Şartname Gereksinimleri (Bölüm 76.9, 76.12, 80A.4)
PIT Kuralları (Bölüm 76.9):
Kural	Değer	Açıklama
PIT_MANDATORY	doğru	Tüm backtest zorunlu
PIT filtresi	available_at <= decision_time	Tek kanonik filtre
Zorunlu alanlar	asof_date, available_at, revision_no, source, quality_status	5 alan
PIT ihlali	Test INVALID	Backtest geçersiz
4.2 Mevcut Uygulama Durumu
Bileşen	Durum	Not
pit_guard.py (EK-G.1)	EVET	filter_pit_records
pit_store.py	YOK	SPECIFIED_NOT_IMPLEMENTED
OHLCV girdi PIT kontrolü	YOK	available_at kontrolü yok
Data Sanity Guard	KISMİ	available_at yok
UNTRUSTED_DATA izolasyonu	YOK	Ajan güvenliği yok
RBAC imzalı onay	YOK	committee_approved plain boolean
Audit log immutability	YOK	audit_trail.py yok
4.3 Tespit Edilen Boşluklar (10 gap, 3 KRİTİK)
**GAP-DATA-01 (KRİTİK): ** pit_store.py yok.
**GAP-DATA-02 (KRİTİK): ** OHLCV girdi PIT kontrolü yok.
**GAP-DATA-03 (KRİTİK): ** audit_trail.py yok. İlke 9 ihlal.
**GAP-DATA-04 (ORTA): ** asof_date ve revision_no kodda yok.
**GAP-DATA-05 (ORTA): ** Data Sanity Guard eksik.
**GAP-DATA-06 (ORTA): ** UNTRUSTED_DATA izolasyonu yok.
**GAP-DATA-07 (ORTA): ** RBAC imzalı onay yok.
**GAP-DATA-08 (DÜŞÜK): ** SEC EDGAR PIT riski.
**GAP-DATA-09 (DÜŞÜK): ** fred/alfred pit riski.
**GAP-DATA-10 (DÜŞÜK): ** EOD MODU liquidity_confidence ÇIKARILDI VS BİLMEYEN.
4.4 Çözüm Önerileri (v4 Revize)
**ÇÖZÜM-DATA-01: ** pit_store.py. UNIQUE(entity_id, asof_date, data_type, kaynak, revision_no).
**ÇÖZÜM-DATA-02: ** PIT kontrolü. available_at Hiçbir → PIT_MISSING yok.
**ÇÖZÜM-DATA-03: ** audit_trail.py. Hash zinciri + WORM yedek.
**ÇÖZÜM-DATA-04: ** asof_date, revision_no ekle.
**ÇÖZÜM-DATA-05: ** Veri Sanity Guard. Kurumsal eylem önce, kapat/prev_close sonra.
**ÇÖZÜM-DATA-06: ** UNTRUSTED_DATA ambalajı.
**ÇÖZÜM-DATA-07: ** RBAC. OAuth2/OIDC + imza + ayrı yetki servisi.
**ÇÖZÜM-DATA-08: ** SEC EDGAR. accn → gönderimler API'si acceptanceDateTime →.
**ÇÖZÜM-DATA-09: ** FRED/ALFRED.
**ÇÖZÜM-DATA-10: ** EOD modu liquidity_confidence BİLDİRİLMEZ.
Denetim 5: Test ve Doğrulama (Şartname Testlerinin Uygulanması)
5.1 Şartname Gereksinimleri (Bölüm 81, 81A, 85)
Walk-Forward Backtest (Bölüm 81):
Parametre	Eşik	Kural
Pencere	9 ay IS / 3 ay OOS	min 12 ay toplam OOS
Hayatta kalma olmadan	ZORUNLU	Listeden çıkarıldı/birleşti/iflas edildi dahil
Sharpe	> 1.0	t-stat > 2.0
Sortino	> 1.2	ZORUNLU
MaxDD	≤ 0,20	Geriye dönük test
Permütasyon p	< 0,05	FDR
PaperTradingGate (Bölüm 85.1) — 6 Koşul — v4 düzeltme:
v4 düzeltme: v3 "50 ≤ ... ≤ 100 VE ≥ 75" yazıyordu. Bu yalnızca anlamına gelir (≥75 koşulu 50 alt limitini zaten kapsar). Spec satır 5937-5946 doğrulandı.75-100 aralığı
Koşul	Detay
1. Kill Switch NORMAL	kill_switch_state == "NORMAL"
2. Geriye dönük test geçti	PF ≥ 1.25, PCR ≥ 0.60, MaxDD ≤ 0.20
3. Sinyal sayısı	75 ≤ unique_signal_ids ≤ 100 (75-100 aralığı)
4. Ortalama kalite	avg_quality ≥ 0,70
5. Denetim bütünlüğü	audit_ok = Doğru
6. Komite onayı	committee_approved = Doğru (MANUEL)
5.2 Mevcut Uygulama Durumu (EK-G.5 prototip) — v4 düzeltme
v4 düzeltme — test sayısı tutarsızlığı: v3 5.2'de 31 test, 5.4'te 19/20 EVET diyordu. Bu iki farklı test kümesidir. v4 netleştirme:
Test Kategorisi	Sayı	Kaynak	durum
Spec zorunlu 20 testi	20	Bölüm 81A.2 listesi	19 EVET + 1 EKSİK (test_min_edge_safety_margin_asymmetric)
EK-G.5 ek testleri	11	Spec dışı EK testler (rotasyon, kağıt kapısı, vb.)	11 EVET
EK-G.5 TOPLAM	31	20 Teknik + 11 EK	30 EVET + 1 EKSİK
Sonuç: 31 toplam test = 20 spec zorunlu (19 EVET + 1 EKSİK) + 11 ek test (11 EVET). Walk-forward backtest ve 4-lü ablation HİÇ çalıştırılmadı.
5.3 Test Kanıtı Ayrımı — 4 Aşama
Aşama	Kriter	durum	Yok
1. Test kodunun belgede bulunması	EK-G.5'te test kodu var	EVET	Test yazılmış
2. Testin çalıştırılması	Bağımsız CA'da pytest	BELİRSİZ	commit SHA, coverage.xml kanıt sunulmadı
3. Uygulama deposuna entegrasyon	Gerçek GitHub projesinde mi?	HAYIR	ARFEZ_AI_v6.2.1_FINAL deposunda 27 dosya var (19 .md + 8 uzantısız), HİÇ .py yok
4. Canlıya hazır	Tüm kapıları geçti	HAYIR	Walk-forward/ablation/regression/Gate — hiçbiri tam
5.4 Tespit Edilen Boşluklar (9 gap, 4 KRİTİK)
**GAP-TEST-01 (KRİTİK): ** test_min_edge_safety_margin_asymmetric EKSİK (AL testi).
**GAP-TEST-02 (KRİTİK): ** 100/100 regression test eksik.
**GAP-TEST-03 (KRİTİK): ** Walk-forward backtest YOK.
**GAP-TEST-04 (KRİTİK): ** 4-lü ablation YOK.
**GAP-TEST-05 (ORTA): ** BASE_CFG 2 rejim tanımlı. 4 rejim eksik.
**GAP-TEST-06 (ORTA): ** PaperTradingGate in-memory only.
**GAP-TEST-07 (ORTA): ** Coverage eşikleri karşılanmıyor. A4 oranları bağımsız doğrulanmadı.
**GAP-TEST-08 (DÜŞÜK): ** Test envanteri tutarsız (4/20/24+/31).
**GAP-TEST-09 (ORTA): ** Test kanıtı 4 aşama ayrımı yapılmamış.
5.5 Çözüm Önerileri
**ÇÖZÜM-TEST-01: ** test_min_edge_safety_margin_asymmetric ekle (AL testi).
**ÇÖZÜM-TEST-02: ** 100/100 regression: 5 çıktı alanı karşılaştır.
**ÇÖZÜM-TEST-03: ** backtest_engine.py.
**ÇÖZÜM-TEST-04: ** 4-lü ablation.
**ÇÖZÜM-TEST-05: ** BASE_CFG 4 rejim ekle.
**ÇÖZÜM-TEST-06: ** PaperTradingGate SQLite persist.
**ÇÖZÜM-TEST-07: ** Coverage eşikleri. Bağımsız CA.
**ÇÖZÜM-TEST-08: ** Test envanteri tek kaynak.
**ÇÖZÜM-TEST-09: ** 4 aşama kanıt dosyaları.
Denetim 6: Gerçek Kod Uyumu (Doküman vs GitHub Uygulaması)
6.1 Modül Statüsü Çelişkisi
GitHub deposu doğrulaması (v5): ARFEZ_AI_v6.2.1_FINAL deposu (main dalı) toplam 27 dosya içerir: ve 19 .md dosyası8 uzantısız görev belgesi (ARFEZ_A0_GOREV_BELGESI–ARFEZ_A7_GOREV_BELGESI); 0 adet .py dosyası vardır. EK-G'deki Python kodu şartnameye gömülü prototiptir. Doğru statü: SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED.
6.2 PositionState Şema Çelişkisi — v5 Doğrulanmış Tam Sayım
v5 düzeltme: v4 tabloda "31 alan, 7 eksik, 4 isim farkı" diyordu ancak hemen altındaki listelerde 32 spec alanı, 12 eksik alan ve 6 isim farkı bulunuyordu. ARFEZ_AI_FINAL_v6.2.1_FINAL.md Bölüm 80A.1 (satır 5283-5314) ve EK-G.2 (satır 6984-7009) üzerinden birebir doğrulanan kesin aritmetik şöyledir:
Kaynak / Küme	Sayı	Detay
Spec Bölüm 80A.1 (satır 5283-5314)	32 alan	24 ana + 8 REV-A (†)
EK-G.2 PositionState (satır 6984-7009)	24 alan	15 ana + 9 REV-A/intraday
Birebir aynı isimle eşleşen	14 alan	Hem Spec'te hem EK-G.2'de aynı adla mevcut
İsim farkı (aynı kavram)	6 alan	Her iki tarafta da var, alan adları farklı
Spec'te var, kodda eksik	12 alan	14 + 6 + 12 = 32 Spec alanı tam sağlar
Kodda ekstra (Spec 80A.1'de yok)	4 alan	14 + 6 + 4 = 24 EK-G.2 alanı tam sağlar
Toplam şema uyumsuzluğu	22 kalem	12 eksik + 6 isim farkı + 4 kod-ekstra
Spec 32 alan (satır 5283-5314 — 24 ana + 8 REV-A †):
position_id
symbol
entry_date
avg_entry_price
initial_quantity
current_quantity
highest_price_since_entry
lowest_price_since_entry
current_stop_level
initial_stop_level
current_status
last_action_date
cooldown_until
cooldown_type
exit_reasons_log
entry_decision_id
config_version_at_entry
weights_version_at_entry
sat_weight_set_id
r_max_current
r_t_current
unrealized_pnl_usd
cost_basis_usd
last_audit_decision_id
front_run_tp_executed †
liquidity_confidence_level †
stop_buffer_applied †
tp_front_run_offset †
effective_rr_net †
recommended_order_type †
intraday_breach_count †
asymmetric_tpsl_active †
EK-G.2 kod 24 alan (satır 6984-7009 — 15 ana + 9 REV-A/intraday):
position_id
symbol
entry_price
entry_time
initial_quantity
current_quantity
initial_stop
current_stop
highest_high_since_entry
profit_floor
trim_level
status
cooldown_until
realized_pnl
exit_reasons_log
front_run_tp_executed
liquidity_confidence_level
stop_buffer_applied
tp_front_run_offset
effective_rr_net
recommended_order_type
intraday_breach_count
asymmetric_tpsl_active
intraday_breach_timestamps
12 eksik alan (Spec 80A.1'de var, EK-G.2'de yok):
lowest_price_since_entry (Phase 2 short için)
last_action_date
cooldown_type
entry_decision_id
config_version_at_entry
weights_version_at_entry
sat_weight_set_id
r_max_current
r_t_current
unrealized_pnl_usd (kodda yalnızca realized_pnl var)
cost_basis_usd
last_audit_decision_id
6 isim farkı (aynı kavram, farklı alan adı):
Spec (Bölüm 80A.1)	Kod (EK-G.2)
avg_entry_price	entry_price
entry_date	entry_time
highest_price_since_entry	highest_high_since_entry
current_stop_level	current_stop
initial_stop_level	initial_stop
current_status	status
4 kod-ekstra alan (EK-G.2'de var, Spec 80A.1'de tanımlı değil): profit_floor, trim_level, realized_pnl, intraday_breach_timestamps. Ayrıca Bölüm 80A.6 yorumu "15 kolon" diyor ama gerçekte 24 kolon var.
6.3 SatDecision Şema Çelişkisi — v5 Doğrulanmış Tam Sayım
v5 düzeltme: v4 "37 top-level + 3 nested = 40 alan" diyordu ancak altındaki Spec listesi 29 top-level alan içeriyordu; ayrıca eksik listesi 23 satırdan oluşuyordu. ARFEZ_AI_FINAL_v6.2.1_FINAL.md Bölüm 77A JSON (satır 4151-4200) ve EK-G.3 SatDecision (satır 7202-7227) üzerinden doğrulanmış kesin sayım şöyledir:
Kaynak / Küme	Sayı	Detay
Spec Bölüm 77A JSON (satır 4151-4200)	29 top-level	+11 nested alt anahtar (sat_subscores: 5, cooldown_state: 3, capital_rotation_candidate: 3) = 40 toplam JSON anahtarı
EK-G.3 SatDecision (satır 7202-7227)	23 top-level	Python @dataclass alanları (subscores Dict)
Birebir aynı isimle eşleşen (top-level)	3 alan	symbol, position_id, exit_risk_score
İsim farkı (aynı kavram, top-level)	9 alan	Her iki tarafta da var, alan adları farklı
Spec'te var, kodda eksik (top-level)	17 alan	(+6 nested alt alan: cooldown_state 3, capital_rotation_candidate 3) — 3 + 9 + 17 = 29 Spec top-level
Yalnızca EK-G.3'te bulunan (kod-ekstra)	11 alan	REV-A yürütme/risk alanları + active_weights, sell_quantity, decision_hash — 3 + 9 + 11 = 23 EK-G.3
Spec 29 top-level alan (satır 4151-4200):
decision_id
symbol
position_id
position_status
avg_entry_cost
current_price
current_quantity
initial_quantity
unrealized_pnl_pct
drawdown_from_peak_pct
highest_price_since_entry
r_max
market_regime
sat_atr_multiplier_M
sat_profit_floor_alpha
profit_floor_price
chandelier_exit_long
current_stop_level
sat_subscores (5 iç içe: S_trend, S_momentum, S_volume_inst, S_valuation, S_regime)
exit_risk_score
remaining_upside_potential_pct
recommended_action
sell_percentage
decision_rationale
confidence_level
invalidation_conditions
next_evaluation_trigger
cooldown_state (3 iç içe: last_action_date, cooldown_until, cooldown_type)
capital_rotation_candidate (3 iç içe: aktif, mantık, suggested_destination)
EK-G.3 kod 23 üst düzey alan (satır 7202-7227):
sembol
position_id
eylem
sell_fraction
sell_quantity
exit_risk_score
alt puanlar
active_weights
new_stop
profit_floor
chandelier_stop
effective_m
reason_codes
recommended_order_type
asymmetric_tpsl_active
risk_pct_applied
single_trade_risk_pct_preserved
stop_buffer_applied
tp_front_run_offset
effective_rr_net
liquidity_confidence_level
decision_hash
confidence_score
9 isim farkı (aynı kavram, top-level):
Spec (Bölüm 77A JSON)	Kod (EK-G.3 SatDecision)
recommended_action	eylem
sell_percentage	sell_fraction
sat_subscores	alt puanlar
current_stop_level	new_stop
profit_floor_price	profit_floor
chandelier_exit_long	chandelier_stop
sat_atr_multiplier_M	effective_m
decision_rationale	reason_codes
confidence_level	confidence_score
17 eksik üst seviye alan (Spec 77A'da var, EK-G.3'te yok; +6 iç içe alt alan):
decision_id (EK-G.3'te yalnızca decision_hash var, UUID decision_id yok)
position_status
avg_entry_cost
current_price
current_quantity
initial_quantity
unrealized_pnl_pct
drawdown_from_peak_pct
highest_price_since_entry
r_max
market_regime
sat_profit_floor_alpha
remaining_upside_potential_pct
invalidation_conditions
next_evaluation_trigger
cooldown_state (3 nested: last_action_date, cooldown_until, cooldown_type)
capital_rotation_candidate (3 nested: active, reason, suggested_destination)
11 yalnızca EK-G.3'te bulunan alan (Spec 77A JSON şemasına eklenmeli): sell_quantity, active_weights, recommended_order_type, asymmetric_tpsl_active, risk_pct_applied, single_trade_risk_pct_preserved, stop_buffer_applied, tp_front_run_offset, effective_rr_net, liquidity_confidence_level, decision_hash.
6.4 Audit Trail Çelişkisi
EK-F satır 6766-6799: 34 zorunlu alan. EK-G.4c apply_execution 5 alan persist ediyor. 29 alan eksik.
6.5 Hardcoded Magic Numbers
Değer	Konum	Durum
crowding_score × 10.0	L389	EK-F'de tanımsız
close × 0.999 cap	L670	Spec'te yok
entry × 1.15 default target	L731	Spec'te yok
0.015 default median_spread	L740	Spec'te yok
50,000,000 default adv_20	L741	Spec'te $20M min var
100 - exit_risk × 0.5	L801	Spec'te tanımsız
6.6 EARNINGS_GAP_ALARM_5 — v1 Hatası Düzeltildi
Bölüm 76.8 satır 3694: %5 > gap → %50 küçültme tanımlı. Kod spec'e UYUMLU.
6.7 PYRAMID_CANDIDATE
EK-G.4c üretiyor, Bölüm 77 matrisinde TANIMSIZ. Çözüm: spec'e ekle.
6.8 front_run_tp_executed Lock Timing
v1 "spec-kod uyumlu" demişti. v2'de düzeltildi: apply_execution başarısız → lock kalıcı yanar. Çözüm: rollback mekanizması (ÇÖZÜM-SAT-13).
6.9 PaperTradingGate In-Memory
In-memory only. Çözüm: SQLite persist.
6.10 Canlı Kilit Spec Çelişkisi (KRİTİK)
Şartname kendi içinde çelişkili:
Satır	İfade	Yorum
Satır 42	LIVE_EXECUTION_ALLOWED: false (statik kilit)	Statik kilit — açılamaz
Satır 3764	PaperTradingGate.can_unlock_live() koşulları sağlandığında açılabilir	PaperTradingGate açabilir
Satır 3806	LIVE_EXECUTION_ALLOWED açılamaz (Bölüm 85.1)	PaperTradingGate açabilir
Satır 5946	can_unlock_live() (Doğru) → LIVE_EXECUTION_ALLOWED yanlış → doğru	PaperTradingGate açabilir
Çözüm (Spec düzeltmesi): Satır 42 "statik kilit — yalnızca yetkilendirme hizmeti üzerinden". Satır 3764/5946: PaperTradingGate 'UNLOCK_READY' önerisi üretir; gerçek unlock yetkilendirme servisi'de (risk komitesi onayı + imza). Spec düzeltilmeden application kodu güvenli değil.
6.11 Çözüm Önerileri Özeti
**ÇÖZÜM-KOD-01: ** EK-E.3.2: 6 modül SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED.
**ÇÖZÜM-KOD-02 (v5): ** PositionState 12 eksik + 6 isim farkı + 4 kod-ekstra alanı senkronize et (Bölüm 6.2).
**ÇÖZÜM-KOD-03 (v5): ** SatDecision eksik 17 top-level (+6 nested) alanı ekle, 9 isim farkını ve 11 EK-G.3-ekstra alanını Spec 77A ile senkronize et (Bölüm 6.3).
**ÇÖZÜM-KOD-04: ** audit_trail.py 34 alan + hash zinciri.
**ÇÖZÜM-KOD-05: ** Magic number'ları EK-F'e taşı.
**ÇÖZÜM-KOD-06: ** EARNINGS_GAP_ALARM_5 spec'e uyumlu — reason code tanımı ekle.
**ÇÖZÜM-KOD-07: ** PYRAMID_CANDIDATE Bölüm 77'ye ekle.
**ÇÖZÜM-KOD-08: ** PaperTradingGate SQLite kalıcıdır.
**ÇÖZÜM-KOD-09: ** Bölüm 80A.6 yorum: 15 → 24 kolon.
**ÇÖZÜM-KOD-10: ** Canlı kilit spec düzeltmesi. Satır 42, 3764, 3806, 5946 çelişkisi çöz.
Bölüm 7: Eksik Denetim Maddeleri (v5 Teknik Düzeltmeler)
v3'te eklenen 8 denetim maddesi. v5'te CashLedger, OutboxWorker, projected_weight, KS %50 ve FillProcessor örnek kodlarındaki mantık ve çalışma hataları giderildi.
7.1 SAT Önerisi vs Gerçekleşmiş Satış (P0)
Çözüm: Karar ve gerçekleşme ayrı katmanlar.
Kod
decision = sell_engine.evaluate(pos, md, ks, now)  # öneri
  order = execution_adapter.submit_order(decision)  # broker'a emir
  fill = await broker.wait_for_fill(order.id)  # dolum bekle
  if fill is None:
    audit_log('ORDER_TIMEOUT', order_id=order.id)
  elif fill.partial:
    store.apply_execution(pos, decision.action, fill.filled_qty, fill.avg_price, ...)
  else:
    store.apply_execution(pos, decision.action, fill.filled_qty, fill.avg_price, ...)
7.2 Nakit Mutabakatı (P0) — v5 reserved_cash Kısmi Dolum ve Atomik İşlem Düzeltmesi
v5 düzeltme: v4 kodunda commission parametresi tanımsızdı (NameError), nakit aşımı yalnızca loglanıyordu ve rezerv çözümü tek DB transaction içinde atomik değildi. v5'te commission zorunlu parametre olarak eklendi, tam maliyet (fill_value + commission) tek transaction'da işlendi ve nakit açığında güvenli durdurma/mutabakat tetikleyicisi eklendi.
v5 Çözüm — Atomik ve idempotent 5 katmanlı CashLedger:
Python
class CashLedger:
    # 1. FILL IDEMPOTENCY (SAT dolumu)
    def credit_from_sale(self, fill_qty: int, fill_price: float, commission: float,
                         decision_id: str, fill_id: str):
        with self.conn:
            if self.fill_exists(fill_id):
                return  # idempotent
            gross = fill_qty * fill_price
            net = gross - commission
            self.credit('SAT_EXIT', net, decision_id, fill_id)
            self.audit_expense('COMMISSION', commission, decision_id, fill_id)

    # 2. RESERVED CASH: Bekleyen AL emirleri için (tahmini komisyon + fiyat tamponu dahil)
    def reserve_for_pending_buy(self, order_id: str, amount: float):
        if amount <= 0:
            raise ValueError(f'Invalid reserve amount: {amount}')
        with self.conn:
            available = self.available_balance()
            if amount > available:
                raise InsufficientCashError(f'need={amount}, available={available}')
            self.conn.execute(
                'INSERT INTO reserved_cash(order_id, amount) VALUES (?, ?)',
                (order_id, amount),
            )

    # v5 DÜZELTME — Kısmi dolumda komisyon dahil atomik borçlandırma ve rezerv azaltma
    def process_buy_fill(self, order_id: str, fill_qty: int, fill_price: float,
                         commission: float, fill_id: str):
        with self.conn:
            if self.fill_exists(fill_id):
                return  # idempotent
            order = self.get_order(order_id)
            reserved = self.get_reserved(order_id)

            fill_value = fill_qty * fill_price
            total_cost = fill_value + commission
            # Rezerv çözülmeden önce gerçek açık nakit + mevcut sipariş rezervi toplamını kontrol et
            usable_cash = self.available_balance() + reserved
            if total_cost > usable_cash:
                audit_log(
                    'CASH_OVERSPEND_BLOCKED',
                    order_id=order_id,
                    total_cost=total_cost,
                    usable_cash=usable_cash,
                )
                # Broker dolumu gerçekleştiyse bakiye negatife düşmeden risk kilitlenir ve mutabakat açılır
                self.flag_reconciliation_and_restrict_ks(order_id, total_cost, usable_cash)

            new_reserved = max(0.0, reserved - total_cost)
            self.update_reserved(order_id, new_reserved)
            self.debit('AL_ENTRY', total_cost, order_id, fill_id)
            self.audit_expense('COMMISSION', commission, order_id, fill_id)

            # Tam dolumda fiyat/komisyon tamponundan artan rezervi serbest bırak
            if order.filled_qty + fill_qty >= order.requested_qty:
                self.delete_reserved(order_id)

    # 3. İPTAL: Bekleyen emir iptali → kalan reserved serbest
    def cancel_order(self, order_id: str):
        with self.conn:
            self.delete_reserved(order_id)
            audit_log('ORDER_CANCELLED', order_id=order_id)

    # 4. PERIYODIK MUTABAKAT
    def reconcile_with_broker(self, broker_balance: float, as_of_date: str):
        system = self.total_settled_cash()
        if abs(system - broker_balance) > 0.01:
            audit_log(
                'CASH_RECONCILIATION_MISMATCH',
                as_of_date=as_of_date,
                system=system,
                broker=broker_balance,
            )
            return RECONCILIATION_REQUIRED
        return RECONCILIATION_OK
7.3 AL/SAT Koordinasyonu — Transactional Outbox (P0) — v5 Durum Makinesi Düzeltmesi
v5 düzeltmeler: v4'te mark_for_retry() kayıtları FAILED yapıyordu ama process_next() FAILED kayıtları seçmiyordu (ve commit() eksikti); ayrıca positions tablosuna task.decision_id ile sorgu atılıyordu. v5'te tam durum makinesi, gönderim öncesi broker mutabakatı, RETRY_PENDING / UNKNOWN_NEEDS_RECONCILIATION / DEAD_LETTER durumları ve explicit task.position_id kullanılmıştır.
v5 Çözüm — Eksiksiz Outbox Durum Makinesi + Broker Mutabakatı:
Python
# Outbox durumları:
# PENDING | PROCESSING | RETRY_PENDING | SENT | PARTIALLY_FILLED |
# FILLED | REJECTED | UNKNOWN_NEEDS_RECONCILIATION | DEAD_LETTER

def run_decision_cycle(symbol: str, now: datetime):
    snapshot = store.get_snapshot(now)
    al_decision = al_engine.evaluate(symbol, snapshot.market, snapshot.portfolio, now)
    sat_decision = sat_engine.evaluate(symbol, snapshot.market, snapshot.portfolio, now)
    coordinated = coordinator.resolve_action(al_decision, sat_decision, snapshot)

    with store.transaction() as tx:
        tx.insert('decisions', coordinated.to_dict())
        tx.insert('outbox', {
            'decision_id': coordinated.decision_id,
            'position_id': coordinated.position_id,  # v5: decision_id ile karıştırılmaz
            'idempotency_key': f'arfez-{coordinated.decision_id}',
            'order_payload': coordinated.to_order_json(),
            'status': 'PENDING',
            'created_at': now,
            'next_retry_at': now,
            'processing_started_at': None,
            'retry_count': 0,
        })
        if coordinated.position_id is not None:
            tx.update('positions', {'status': 'PENDING_EXECUTION'},
                      where={'position_id': coordinated.position_id})


class OutboxWorker:
    def process_next(self, now: datetime):
        with self.db.transaction() as tx:
            task = tx.execute(
                'SELECT * FROM outbox '
                'WHERE status = "PENDING" '
                '   OR (status = "RETRY_PENDING" AND next_retry_at <= ?) '
                '   OR (status = "PROCESSING" AND processing_started_at < ?) '
                'ORDER BY created_at LIMIT 1 FOR UPDATE SKIP LOCKED',
                (now, now - STALE_TIMEOUT),
            ).fetchone()
            if not task:
                return

            was_stale_or_retry = (task.status in ('PROCESSING', 'RETRY_PENDING'))
            tx.execute(
                'UPDATE outbox SET status = "PROCESSING", '
                'processing_started_at = ?, retry_count = retry_count + 1 '
                'WHERE id = ?',
                (now, task.id),
            )

        # Çökme sonrası yeniden denemede yeni emir göndermeden önce broker'da ara
        if was_stale_or_retry:
            existing = self.broker.get_order_by_client_id(task.idempotency_key)
            if existing is not None:
                self._sync_existing_order(task, existing)
                return

        try:
            order = self.broker.submit_order(
                task.order_payload,
                client_order_id=task.idempotency_key,
            )
            with self.db.transaction() as tx:
                tx.execute(
                    'UPDATE outbox SET status = "SENT", broker_order_id = ? WHERE id = ?',
                    (order.id, task.id),
                )
        except BrokerError as e:
            if e.code == 'DUPLICATE_ORDER':
                existing = self.broker.get_order_by_client_id(task.idempotency_key)
                if existing is not None:
                    self._sync_existing_order(task, existing)
                else:
                    self.mark_unknown(task, now, error='DUPLICATE_WITHOUT_ORDER_RECORD')
            elif e.is_ambiguous_network_timeout:
                # Broker yanıtı kayboldu — mutabakat tamamlanmadan ASLA tekrar gönderme
                self.mark_unknown(task, now, error=str(e))
            else:
                self.mark_for_retry(task, now, error=str(e))

    def _sync_existing_order(self, task, existing_order):
        new_status = 'SENT' if existing_order.status in ('NEW', 'ACCEPTED') else existing_order.status
        with self.db.transaction() as tx:
            tx.execute(
                'UPDATE outbox SET status = ?, broker_order_id = ? WHERE id = ?',
                (new_status, existing_order.id, task.id),
            )

    def mark_unknown(self, task, now: datetime, error: str):
        with self.db.transaction() as tx:
            tx.execute(
                'UPDATE outbox SET status = "UNKNOWN_NEEDS_RECONCILIATION", '
                'last_error = ?, updated_at = ? WHERE id = ?',
                (error, now, task.id),
            )

    def mark_for_retry(self, task, now: datetime, error: str):
        with self.db.transaction() as tx:
            if task.retry_count + 1 >= MAX_RETRY:
                tx.execute(
                    'UPDATE outbox SET status = "DEAD_LETTER", last_error = ? WHERE id = ?',
                    (error, task.id),
                )
                if task.position_id is not None:
                    tx.execute(
                        'UPDATE positions SET status = "HOLD" WHERE position_id = ?',
                        (task.position_id,),
                    )
            else:
                backoff = timedelta(seconds=min(300, 2 ** task.retry_count))
                tx.execute(
                    'UPDATE outbox SET status = "RETRY_PENDING", '
                    'next_retry_at = ?, last_error = ? WHERE id = ?',
                    (now + backoff, error, task.id),
                )


class ReconciliationWorker:
    def reconcile_orders(self):
        pending_tasks = self.db.execute(
            'SELECT * FROM outbox WHERE status IN ("SENT", "PARTIALLY_FILLED", "UNKNOWN_NEEDS_RECONCILIATION")'
        ).fetchall()
        for task in pending_tasks:
            broker_order = (
                self.broker.get_order(task.broker_order_id)
                if task.broker_order_id
                else self.broker.get_order_by_client_id(task.idempotency_key)
            )
            if broker_order is None:
                continue

            for fill in broker_order.fills:
                self.fill_processor.process_fill(
                    order_id=broker_order.id,
                    fill_qty=fill.qty,
                    fill_price=fill.price,
                    fill_id=fill.fill_id,
                )

            if broker_order.status in ('FILLED', 'PARTIALLY_FILLED'):
                with self.db.transaction() as tx:
                    tx.execute(
                        'UPDATE outbox SET status = ?, broker_order_id = ? WHERE id = ?',
                        (broker_order.status, broker_order.id, task.id),
                    )
            elif broker_order.status in ('REJECTED', 'CANCELED'):
                with self.db.transaction() as tx:
                    tx.execute(
                        'UPDATE outbox SET status = ? WHERE id = ?',
                        (broker_order.status, task.id),
                    )
                    if task.position_id is not None:
                        tx.execute(
                            'UPDATE positions SET status = "HOLD" WHERE position_id = ?',
                            (task.position_id,),
                        )
7.4 İşlem Sonrası Pozisyon Limiti — projected_weight (P1) — v5 Konservatif Limit Düzeltmesi
v5 düzeltme: v4'te gerçekleşmemiş satış emirleri (pending_sell_weight) portföy ağırlığından düşülüyordu; bu durum satış emri gerçekleşmez veya iptal edilirse yeni AL kararlarına gereğinden fazla risk kapasitesi açar. Ayrıca mevcut kararın same_cycle_decisions içinde çift sayılma riski vardı. v5'te gerçekleşmemiş satışlar risk azaltımı sayılmaz ve decision_id ile çift sayım engellenir.
v5 Çözüm — Konservatif projected_weight + decision_id tekilleştirme:
Python
def check_position_limit(
    symbol: str,
    current_decision_id: str,
    current_weight: float,
    planned_qty: int,
    entry_price: float,
    portfolio,
    pending_orders,
    same_cycle_decisions,
    snapshot_version: str,
):
    portfolio_value = portfolio.total_net_equity
    if portfolio_value <= 0:
        return WaitResult('INVALID_EQUITY', f'portfolio_value={portfolio_value}')

    planned_weight = (planned_qty * entry_price) / portfolio_value

    # 1. Bekleyen AL emirleri (henüz dolmamış kalan miktar; PARTIALLY_FILLED dahil)
    pending_buy_weight = sum(
        (o.remaining_qty * o.price) / portfolio_value
        for o in pending_orders
        if o.symbol == symbol
        and o.side == 'BUY'
        and o.status in ('PENDING', 'PARTIALLY_FILLED')
        and o.remaining_qty > 0
        and o.snapshot_version == snapshot_version
    )

    # 2. Gerçekleşmemiş SAT emirleri (pending_sell) risk azaltımı olarak DÜŞÜLMEZ.
    # Yalnızca broker dolumu (fill) tamamlanıp current_weight azaldığında kapasite açılır.

    # 3. Aynı çevrimdeki diğer AL kararları (current_decision_id hariç tutularak çift sayım önlenir)
    same_cycle_buy_weight = sum(
        (d.qty * d.price) / portfolio_value
        for d in same_cycle_decisions
        if d.symbol == symbol
        and d.decision_id != current_decision_id
        and d.action == 'BUY_CANDIDATE'
        and d.snapshot_version == snapshot_version
    )

    # 4. Konservatif Projected Weight
    projected_weight = current_weight + planned_weight + pending_buy_weight + same_cycle_buy_weight

    # 5. Limit kontrolü
    if projected_weight > MAX_POSITION_WEIGHT:
        return LimitCheckResult(
            allowed=False,
            reason='MAX_POSITION_WEIGHT_EXCEEDED',
            projected_weight=projected_weight,
        )
    # Sektör / faktör limitleri de aynı konservatif formülle hesaplanır
    return LimitCheckResult(allowed=True, projected_weight=projected_weight)
7.5 Kill Switch Tüm Karar Yolları + Emir Yetkisi (P0) — v4 %50 Algoritma Düzeltme
v4 düzeltme: v3 "SAT emirleri KS ne olursa oksun gönderilir" diyordu — tehlikeli. Bölüm 80.3 doğrulandı: KS emir yetkisi vermez. SAT öneri → emir ayrı katman.
v4 Çözüm — KS state + execution authority + test senaryoları:
Code
# 1. AL motoru (Adım 1):
  if ks_state in {RESTRICTED, TRIGGERED, LATCHED, RECOVERING}:
    return WAIT('KILL_SWITCH_LOCK')  # yeni AL yok

  # 2. SAT motoru: ÖNERİ üretir (emir DEĞİL)
  if ks_state == LATCHED:
    return SatDecision(action='EXIT', reason='KILL_SWITCH_LATCHED_FORCED_EXIT')
  if ks_state == DISABLED:
    return SatDecision(action='HOLD', reason='SAT_DISABLED')
  # Adım 5: regime override (GAP-SAT-01)

  # 3. Rotation engine:
  if ks_state in {RESTRICTED, TRIGGERED, LATCHED}:
    return PARKED_TBILL

  # 4. Execution adapter (EMİR YETKİSİ — Bölüm 80.3):
  def submit_order(self, decision):
    if self.execution_mode == 'DISABLED':
      return OrderResult(status='REJECTED', reason='EXECUTION_DISABLED')

    if decision.side == 'BUY':
      if ks_state != 'NORMAL':
        return OrderResult(status='REJECTED', reason=f'KILL_SWITCH_{ks_state}')

    if decision.side in ['TRIM', 'EXIT']:
      # AUTO_EXECUTE_DEFAULT kontrol
      if not self.auto_execute_default:
        return OrderResult(status='PENDING_MANUAL_APPROVAL')
      if ks_state == 'LATCHED':
        if self.execution_mode != 'BROKER_CONNECTED':
          return OrderResult(status='REJECTED', reason='LATCHED_REQUIRES_BROKER')
      return self.broker.submit(decision)

  # 5. PaperTradingGate:
  if ks_state != NORMAL:
    return (False, f'KILL_SWITCH_{ks_state}')  # UNLOCK_READY değil

  # v4: KS emir yetkisi VERMEZ. SAT öneri üretir, emir ayrı yetki katmanı.
  # DISABLED modunda hiç emir. LATCHED'de broker bağlantısı şart.
7.5.2 KS TRIGGERED %50 Azaltma Dağıtım Algoritması (v5 Snapshot Düzeltmesi)
v5 düzeltme: v4 kodunda (1) total_mv güncel pos.current_qty üzerinden hesaplanıp today_fills tekrar düşülüyordu (çift düşüm), (2) KS olayı dışı günlük satışlar da %50 hedefine sayılıyor, (3) remaining_possible post-fill pos.current_qty ile already_sold_today'i karıştırıyor, (4) ek_qty'de pos.current_qty // 2 kullanılıyor ve pos_weight/already_sold_mv ölü değişken kalıyordu. v5'te Kill Switch TRIGGERED anında alınan değişmez başlangıç snapshot'ı (ks_snapshot) ve yalnızca bu ks_event_id ile ilişkili benzersiz fill_id kayıtları esas alınır.
Python
from math import floor

def ks_triggered_reduction_distribution(ks_snapshot, current_positions, sat_decisions, ks_fills):
    """KS TRIGGERED: değişmez KS başlangıç snapshot'ına göre portföy %50 azaltma + SAT kararları."""

    # 1. Değişmez başlangıç snapshot'ı (KS TRIGGERED olduğu anda dondurulur)
    snapshot_total_mv = sum(
        item.initial_qty * item.snapshot_price
        for item in ks_snapshot.positions.values()
        if item.initial_qty > 0 and item.snapshot_price > 0
    )
    if snapshot_total_mv <= 0:
        return {}

    target_reduction_mv = snapshot_total_mv * 0.50

    # 2. Yalnızca bu ks_event_id'ye ait benzersiz dolum kayıtlarını topla
    seen_fill_ids = set()
    ks_sold_by_symbol = {}
    already_reduced_mv = 0.0
    for f in ks_fills:
        if f.ks_event_id != ks_snapshot.ks_event_id or f.side != 'SELL':
            continue
        if f.fill_id in seen_fill_ids:
            continue
        seen_fill_ids.add(f.fill_id)
        ks_sold_by_symbol[f.symbol] = ks_sold_by_symbol.get(f.symbol, 0) + f.filled_qty
        already_reduced_mv += f.filled_qty * f.fill_price

    remaining_target_mv = max(0.0, target_reduction_mv - already_reduced_mv)
    combined_actions = {}
    cumulative_new_reduction_mv = 0.0

    # 3. İlk geçiş: her pozisyon için başlangıç miktarına göre %50 KS payı vs SAT kararı
    for symbol, snap_item in ks_snapshot.positions.items():
        pos = current_positions.get(symbol)
        current_qty = pos.current_qty if pos else 0
        price = pos.current_price if (pos and pos.current_price > 0) else snap_item.snapshot_price
        if current_qty <= 0 or price <= 0:
            continue

        already_ks_sold_qty = ks_sold_by_symbol.get(symbol, 0)
        # İlk geçişte pozisyon başına toplam KS azaltım tavanı: başlangıç miktarının %50'si
        ks_cap_total_qty = floor(snap_item.initial_qty * 0.50)
        ks_remaining_cap_qty = max(0, ks_cap_total_qty - already_ks_sold_qty)

        rem_global_mv = max(0.0, remaining_target_mv - cumulative_new_reduction_mv)
        if rem_global_mv <= 0 or ks_remaining_cap_qty <= 0:
            ks_new_qty = 0
        else:
            ks_new_qty = min(ks_remaining_cap_qty, current_qty, floor(rem_global_mv / price))

        # SAT motoru güncel kalan miktar üzerinden daha agresif bir satış önerebilir
        sat_decision = sat_decisions.get(symbol)
        sat_new_qty = min(current_qty, sat_decision.sell_qty) if sat_decision else 0

        net_qty_to_sell = min(current_qty, max(ks_new_qty, sat_new_qty))
        combined_actions[symbol] = {
            'initial_qty_at_ks': snap_item.initial_qty,
            'already_ks_sold_qty': already_ks_sold_qty,
            'ks_new_qty': ks_new_qty,
            'sat_new_qty': sat_new_qty,
            'net_qty_to_sell': net_qty_to_sell,
            'price': price,
            'reason': 'KS_TRIGGERED_50PCT_OR_SAT_WHICHEVER_GREATER',
        }
        cumulative_new_reduction_mv += net_qty_to_sell * price

    # 4. İkinci geçiş: portföy %50 hedefine ulaşılamadıysa Exit_Risk_Score sırasıyla ek azaltım
    shortfall_mv = max(0.0, remaining_target_mv - cumulative_new_reduction_mv)
    if shortfall_mv > 0:
        candidates = []
        for symbol, action in combined_actions.items():
            pos = current_positions.get(symbol)
            current_qty = pos.current_qty if pos else 0
            remaining_sellable = current_qty - action['net_qty_to_sell']
            if remaining_sellable > 0:
                sat_decision = sat_decisions.get(symbol)
                exit_risk = sat_decision.exit_risk_score if sat_decision else 0.0
                candidates.append((symbol, remaining_sellable, action['price'], exit_risk))

        candidates.sort(key=lambda x: x[3], reverse=True)
        for symbol, remaining_sellable, price, _ in candidates:
            if shortfall_mv <= 0:
                break
            ek_qty = min(remaining_sellable, floor(shortfall_mv / price))
            if ek_qty > 0:
                combined_actions[symbol]['net_qty_to_sell'] += ek_qty
                combined_actions[symbol]['reason'] = 'KS_TRIGGERED_ADDITIONAL_REDUCTION'
                shortfall_mv -= ek_qty * price

    return combined_actions
7.5.3 v4 YENİ — KS Durum Test Senaryoları
v3 her durumun SAT/emir davranışı test edilmeli diyordu. v4: 5 KS durumu × AL/SAT/emir matrisi.
KS Durumu	AL Davranışı	SAT Davranışı	Emir Yetkisi	Rejim Geçersiz Kılma
NORMAL	AL: çalışır	SAT: çalışır	Emir: yetki+mode varsa	Rejim: mevcut
KISITLI	AL: BEKLE(KILL_SWITCH_LOCK)	SAT: çalışır (RISK_OFF satırı)	SAT emiri: AUTO_EXECUTE+broker şart	Rejim: RISK_OFF
TETIKLENDI	AL: BEKLE	SAT: çalışır (CRISIS_STRESS)	SAT emiri: AUTO_EXECUTE+broker; %50 azaltma dağıtım	Rejim: CRISIS_STRESS
KILITLENDI	AL: BEKLE	SAT: tüm pozisyonlar EXIT	SAT emiri: broker_connected şart; tüm pozisyonlar kapat	Rejim: CRISIS_STRESS
IYILEŞME	AL: BEKLE	SAT: çalışır (RISK_OFF)	SAT emiri: AUTO_EXECUTE+broker şart	Rejim: RISK_OFF
DEVRE DIŞI (mod)	AL: çalışmaz	SAT: SAT_DISABLED	Emir: HİÇBİR emir gönderilmez	—
7.6 Canlı İşlem Kilidinin Tek Sahibi (P0)
Çözüm: PaperTradingGate 'UNLOCK_READY' önerisi üretir; Yetkilendirme servisi Uygular kilidini aç. Spec düzeltmesi gerekli (Bölüm 6.10).
7.7 Ortak Snapshot ve Sürüm Tutarlılığı (P1)
Çözüm: Tek snapshot + sürüm stamp.
Kod
snapshot_version = hash(portfolio_state + market_data + config_version)
  al_decision.snapshot_version = snapshot_version
  sat_decision.snapshot_version = snapshot_version
7.8 Kısmi Dolum ve Emir Idempotency (P1) — v5 AL Dolum Akışı
v5 düzeltme: v4 yalnızca satış dolumu örneğini genişletip AL dolumunu eklemişti ancak CashLedger.process_buy_fill çağrısında commission geçirmiyor ve credit_from_sale parametre adı (fill_id vs broker_fill_id) ile uyuşmuyordu. v5: tam atomik AL + SAT dolum akışı.
v5 Çözüm — AL dolum + SAT dolum akışı:
Python
class FillProcessor:
    # SAT dolumu (satış)
    def process_sell_fill(self, order_id, fill_qty, fill_price, fill_id):
      if self.fill_exists(fill_id): return  # idempotent
      order = self.get_order(order_id)
      new_filled = order.filled_qty + fill_qty
      if new_filled > order.requested_qty: raise OverFillError()

      # Nakit kredi (komisyon düş — Bölüm 7.2 ile uyumlu)
      commission = fill_qty * fill_price * COMMISSION_RATE
      cash_ledger.credit_from_sale(
        fill_qty=fill_qty,
        fill_price=fill_price,
        commission=commission,
        decision_id=order.decision_id,
        fill_id=fill_id)

      # Pozisyon güncelle
      pos = store.get_position(order.position_id)
      pos.current_quantity -= fill_qty
      pos.realized_pnl += (fill_price - pos.entry_price) * fill_qty - commission
      if pos.current_quantity == 0:
        pos.status = 'CLOSED'
      store.upsert(pos)

      order.status = 'FILLED' if new_filled == order.requested_qty else 'PARTIALLY_FILLED'
      order.filled_qty = new_filled
      store.upsert_order(order)

    # v5: AL dolumu (alım)
    def process_buy_fill(self, order_id, fill_qty, fill_price, fill_id):
      if self.fill_exists(fill_id): return  # idempotent
      order = self.get_order(order_id)
      new_filled = order.filled_qty + fill_qty
      if new_filled > order.requested_qty: raise OverFillError()

      # 1. Nakit borçlandırma (komisyon dahil)
      commission = fill_qty * fill_price * COMMISSION_RATE

      # 2. Reserved cash azalt + komisyon dahil borçlandır (Bölüm 7.2 ile uyumlu)
      cash_ledger.process_buy_fill(
        order_id=order_id,
        fill_qty=fill_qty,
        fill_price=fill_price,
        commission=commission,
        fill_id=fill_id)

      # 3. Pozisyon güncelle
      pos = store.get_position(order.position_id)
      if pos is None:
        pos = PositionState(
          position_id=order.position_id,
          symbol=order.symbol,
          entry_price=fill_price,  # ilk dolum fiyatı (komisyon hariç maliyet kuralıyla uyumlu)
          entry_time=now,
          initial_quantity=fill_qty,
          current_quantity=fill_qty,
          initial_stop=order.stop_price,
          current_stop=order.stop_price,
          highest_high_since_entry=fill_price,
          status='HOLD'
        )
        store.create_position(pos)
      else:
        # Mevcut pozisyonu güncelle (ortalama fiyat komisyonsuz, toplam cost_basis komisyon dahil)
        gross_basis = pos.entry_price * pos.current_quantity + (fill_qty * fill_price)
        pos.current_quantity += fill_qty
        pos.entry_price = gross_basis / pos.current_quantity
        store.upsert(pos)

      # 4. Sipariş durumunu güncelle (tam dolumda kalan rezerv CashLedger.process_buy_fill içinde çözülür)
      order.status = 'FILLED' if new_filled == order.requested_qty else 'PARTIALLY_FILLED'
      order.filled_qty = new_filled
      store.upsert_order(order)

  # v5: AL dolumu = commission parametresi geçirilen CashLedger + tutarlı cost basis + order status
Bölüm 8: Test Kanıtı Ayrımı (4 Aşama)
Aşama	Kriter	durum	Yok
1. Test kodunun belgede bulunması	EK-G.5'te test kodu var	EVET	Test yazılmış
2. Testin çalıştırılması	Bağımsız CA'da pytest	BELİRSİZ	commit SHA, coverage.xml kanıt sunulmadı
3. Uygulama deposuna entegrasyon	Gerçek GitHub projesinde mi?	HAYIR	ARFEZ_AI_v6.2.1_FINAL deposunda 27 dosya var (19 .md + 8 uzantısız), HİÇ .py yok
4. Canlıya hazır	Tüm kapıları geçti	HAYIR	Walk-forward/ablation/regression/Gate — hiçbiri tam
Özet: 6 Ana + 1 Ek Denetim Bulgular Matrisi (v5)
Denetim	Teknik Özellikler	Mevcut	Boşluk	Çözüm
1. AL Motoru	14 adım	14/10 YOK	10 boşluk (5 KRİTİK)	7 modül + ASYM_EDGE AL + 6 güvenlik kontrolü (çalıştırılabilir)
2. SAT Motoru	10 adım	5 EVET, 5 KISMİ	11 aktif gap (1 KRİTİK; 2 v1 kaldırıldı)	KS geçersiz kılma + histerezis + kilit geri alma
3. Portföy Risk	VaR/KS/limitler	%0 — risk_engine.py YOK	8 boşluk (4 KRİTİK)	risk_engine + stres/Gap_99 yeniden kazandırma
4. Veri Güvenilirliği	PIT/Akıl/RBAC	30%	10 boşluk (3 KRİTİK)	pit_store + hash zinciri + RBAC servisi
5. Test/Doğrulama	20 Teknik + 11 EK Test	30/31 EVET, ablasyon YOK	9 boşluk (4 KRİTİK)	Eksik test + backtest + 4 aşama kanıt
6. Kod Uyumu	Teknik Özellikler ve EK-G	12/6/4 PozisyonDurum + 17/9/11 SatDecision + 29 eksik denetim	10 bulgu (0 ek KRİTİK; canlı kilit 7.6 P0'da)	SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED + kilit spec düzeltmesi
7. EK: Eksik Denetimler	8 madde (v5 revize)	Hepsi ele alınmadı	8 boşluk (5 P0, 3 P1)	SAT öneri/gerçekleşme, atomik cash ledger, tam outbox durum makinesi, konservatif projected_weight, KS snapshot dağıtım + emir yetkisi, kilit tek sahibi, snapshot, idempotency
Toplam Gap Sayısı (v5 Doğrulanmış):
Kod
ANA DENETIM GAP'LERI:
  AL Motoru: 10 gap (5 KRITIK)
  SAT Motoru: 11 aktif gap (1 KRITIK; GAP-SAT-03 ve GAP-SAT-10 v1'den kaldırıldı)
  Portföy Riski: 8 gap (4 KRITIK)
  Veri Güvenilirliği: 10 gap (3 KRITIK)
  Test/Doğrulama: 9 gap (4 KRITIK)
  Kod Uyumu: 10 bulgu (0 ek KRITIK; canlı kilit çelişkisi 7.6 P0 kapsamında)
  ANA TOPLAM: 58 aktif gap (17 KRITIK)

EK DENETIM MADDELERI (ayri kategori — ana gap'lerle çakışma YOK):
  7.1 SAT öneri vs gerçekleşme (P0)
  7.2 Nakit mutabakatı 5 katman + atomik commission (P0)
  7.3 Transaction outbox + tam durum makinesi (P0)
  7.4 projected_weight konservatif limit (P1)
  7.5 KS %50 snapshot dağıtım + emir yetkisi (P0)
  7.6 Canlı kilit tek sahibi (P0)
  7.7 Snapshot tutarlılık (P1)
  7.8 Kısmi dolum idempotency + AL dolum akışı (P1)
  EK TOPLAM: 8 madde (5 P0, 3 P1)

GENEL TOPLAM: 58 ana aktif gap + 8 ek denetim maddesi
  KRITIK: 17 (ana) + 5 P0 (ek) = 22 öncelikli
Öncelikli Düzeltme Yol Haritası (v5):
P0 — KRİTİK (17 ana + 5 ek = 22 öncelikli): 7 altyapı modülü. SAT KS geçersiz kılma. 8 ek denetimden 5'i P0: SAT öneri/gerçekleşme ayrımı, atomik cash ledger 5 katman + kısmi dolum, tam outbox durum makinesi + broker mutabakatı, sabit snapshot'lı KS %50 dağıtım + emir yetkisi, canlı kilit tek sahibi (spec düzeltmesi).
P1 — YÜKSEKLIK: Yürüyerek geri test. 4-lü ablasyon. 100/100 regresyon. PaperTradingGate SQLite. 3 ek denetim P1: konservatif projected_weight, snapshot tutarlılık, kısmi dolum idempotency + AL dolum akışı. front_run_tp kilidi geri al.
P2 — ORTA: ±3 histerezi. OHLCV ÇUKURU. PositionState (12 eksik + 6 isim farkı + 4 kod-ekstra). SatDecision (17 top-level [+6 nested] eksik + 9 isim farkı + 11 kod-ekstra). 29 Eksik Audit. Sihirli sayılar EK-F'e. StaticLock → RBAC. Hash zinciri. SEC EDGAR hesabı. Net özsermayeyi stres testi yapın. GAP_99 koşullu dağılım + yedek.
P3 — DÜŞÜK: Spec-Kod isim senkron. EK-E.3.2 güncelle. Bölüm 80A.6 yorum. EARNINGS_GAP sebep kodu. PYRAMID_CANDIDATE. Markdown. Envanteri testi.
Nihai Karar (v5): Sistem mevcut halde IMPLEMENTED_TESTED statüsüne ulaşmamıştır. LIVE_EXECUTION_ALLOWED açılmamalıdır. EK-G prototip kodu SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED statüsünde korunmalıdır. 17 KRİTİK gap + 5 P0 ek denetim maddesi kapatılana kadar sistem yalnızca PAPER simülasyon modunda araştırma için kullanılabilir.
Spec düzeltmesi gerekli: Canlı kilit çelişkisi (satır 42 vs 3764/5946) application kodu güvenli olmadan önce spec düzeyinde çözülmelidir.
Önemli: Bu raporun düzeltilmesi, ARFEZ AI uygulamasındaki eksiklerin giderildiği anlamına gelmez. Rapor şu an doküman ve şartnameye gömülü prototip üzerinden denetim sunuyor; gerçek uygulama doğrulaması yapılmamıştır.
<div align="merkez">
ARFEZ AI v6.2.1 — 6 Denetim Başlığı Raporu v5 (Nihai Düzeltmeler) | 07 Aralık 2026 | GİZLİ
v4 sonrası algoritma, çalıştırılabilir kod, şema sayımı ve repo envanter tutarsızlıkları düzeltildi
