ARFEZ AI v6.2.1
6 DENETİM BAŞLIĞI — v7 TEKNİK DÜZELTME RAPORU
Kapsamlı Denetim ve Çözüm Raporu
</div>
Meta	Değer
Rapor Tarihi	07 Aralık 2026
Rapor Sürümü	AUDIT-6TOPIC-2026-12-07-v7.0 (TEKNİK DÜZELTME VE DOĞRULAMA TASLAĞI)
Şartname Sürümü	ARFEZ_AI_v6.2.1-REV-B
Kaynak	KISIM VI (Bölüm 74–87) + EK-F/G/H
Denetim Kapsamı	6 ana başlık + 8 ek denetim maddesi (v6 P0/P1 bulguları: DBAdapter/PostgreSQL uyumu, broker/dahili order_id eşleşmesi, kalıcı nakit açığı yükümlülüğü ve KS/SAT ayrımı düzeltildi; gerçek uygulama kodunu değil referans denetim çözümlerini kapsar)
Kanıt Profili	S1 (Doküman) + S2 (Statik kod — şartnameye gömülü EK-G prototipi; bu rapordaki 6 referans blok 10/10 bağımsız unittest ile doğrulandı)
GitHub Uygulama Doğrulaması	YAPILMADI — EK-G prototip kodu gerçek uygulamada doğrulanmadı
Sınıflandırma	GİZLİ — ARFEZ proje ekibi
Revizyon Notu (v6 → v7)
v6 denetiminde tespit edilen 4 P0 ve 5 P1 sorun ile rapor sunum tutarsızlıkları v7'de giderilmiştir. .Önemli kapsam notu: Bu revizyon yalnızca denetim raporundaki teknik çözümleri ve referans kod örneklerini düzeltir; gerçek ARFEZ_AI uygulama kodu ve ana şartnamedeki açık gap'ler (58 ana gap + 8 ek denetim maddesi + Bölüm 7.6 canlı kilit çelişkisi) hâlâ açıktır ve canlı işlem onayı Verilemez
#	Konu	v6 Hatası	v7 Düzeltmesi
1	Outbox PostgreSQL/SQLite uyumu (7.3)	PostgreSQL dalında çift tırnak ("PENDING") ve ? yer tutucu kullanılıyordu; _claim_next_task() ve mark_for_retry() ikincil hata kurtarması eksikti	Tüm SQL metinleri tek tırnak ('PENDING') oldu; DBAdapter PostgreSQL (%s + FOR UPDATE SKIP LOCKED) VE SQLite (? + HEMEN BAŞLA) sözdizimini ayırır; tüm hata yolları kurtarma bloğuna alındı
2	FillProcessor kimlik eşleşmesi (7.3, 7.8)	ReconciliationWorker broker_order.id gönderiyor, FillProcessor ise doğrudan orders.order_id sütununda arıyordu	Tablosu Dahili order_id + broker_order_id + client_order_id ayırır; FillProcessor.process_fill() üç kimlikten deterministik çözümleme yapar
3	Kalıcı nakit açığı ve risk bayrakları (7.2)	cash_shortfalls net özsermaye/nakit hesabına düşülmüyordu; ks_restricted ve reconciliation_required yalnızca bellekteydi	net_cash_position() cash_shortfalls yükümlülüğünü düşer; ks_restricted ve reconciliation_required aynı DB transaction'ında system_flags tablosuna kalıcı yazılır
4	KS %50 vs SAT miktar ayrımı (7.5.2)	max(ks_new_qty, sat_new_qty) sonrasında normal SAT satışları KS ilerlemesine karışabiliyordu; override yetkisi tanımsızdı	ks_planned_qty ve sat_incremental_qty ayrı hesaplanır/izlenir; override yalnızca RISK_COMMITTEE imzalı yetki nesnesiyle açılır
5	DBAdapter transaction, bool tip kontrolü & rapor dili (1.3, 5.2, 7.6, 7.8)	with self.conn: sürücü farkı belirsizdi; q_port_limit bool kabul edebiliyordu; "Nihai Düzeltmeler" başlığı ve "30/31 EVET" ifadesi aşırı iddialıydı	DBAdapter.transaction() eklendi; bool tip reddi eklendi; başlık "Teknik Düzeltme Raporu" yapıldı ve EK-G.5 testlerinin statik tanım olduğu netleştirildi
| 1 | KS %50 azaltma algoritması (Bölüm 7.5.2) | v4: güncel pos.current_qty ile today_fills karıştırılıyor; KS dışı satışlar hedefe sayılıyor; ek_qtyde pos.current_qty // 2 kullanılıyor; pos_weight ve already_sold_mv ölü değişken | v5: KS tetiklendiği anda sabit başlangıç snapshot'ı (ks_snapshot), yalnızca ks_event_id ile ilişkili benzersiz fill_id kayıtları ve başlangıç miktarına göre tutarlı tavan sınırı |
| 2 | Transactional Outbox durum makinesi (Bölüm 7.3) | v4: mark_for_retry() FAILED yapıyor ama process_next() yalnızca PENDING / stale PROCESSING alıyor; commit() eksik; position_id yerine task.decision_id kullanılıyor | v5: Açık durumlar (TENDING, PROCESSING, RETRY_PENDING, SENT, PARTIALLY_FILLED, FILLED, REJECTED, UNKNOWN_NEEDS_RECONCILIATION, DEAD_LETTER), yeniden gönderim öncesi broker sorgusu, explicit task.position_id ve commit() |
| 3 | projected_weight hesabı (Bölüm 7.4) | v4: gerçekleşmemiş pending_sell_weight düşülerek kapasite erken açılıyor; mevcut aday same_cycle_buy_weight içinde çift sayılabiliyor | v5: Gerçekleşmemiş satışlar risk azaltımı olarak düşülmez; decision_id filtresiyle çift sayım engellenir |
| 4 | Pozisyon Boyutlandırma & CashLedger kod hataları (1.3, 7.2, 7.8) | v4: al_step_10_11 içinde tp_offset, symbol tanımsız; özsermaye <= 0 yok; actual_risk c_round_trip içermiyor; CashLedger.process_buy_fill içinde commission tanımsız | v5: Eksik parametreler, equity <= 0 koruması, tüm parasal girdiler için para birimi tutarlılığı, c_round_trip dahil risk kontrolü ve commission entegrasyonu tamamlandı |
| 5 | Şema, SAT gap ve depo sayımları (2.4, 6.1, 6.2, 6.3) | v4: PositionState (31/7/4 yazıp 32/12/6 listeleme), SatDecision (40 alan iddiası vs 29 üst seviye), SAT gap (12 deyip 11 aktif), repo ("25 .md") | v5: PositionState (32 Spec = 14 aynı + 6 isim farkı + 12 eksik; 24 Kod = 14 + 6 + 4 ekstra), SatDecision (29 üst seviye / 40 yaprak; 17 üst düzey eksik + 9 isim farkı + 11 kod-ekstra), SAT 11 aktif gap (58 ana toplam), repo 27 dosya (19 .md + 8 uzantısız, 0 .py) |
Yönetici Özeti
v7 Düzeltme Notu: v6'daki 4 P0 ve 5 P1 teknik sorunu (DBAdapter, broker_order_id eşleşmesi, kalıcı system_flags/cash_shortfalls yükümlülüğü, KS/SAT ayrımı, imzalı override yetkisi) giderilmiş ve referans kodlar bağımsız testlerle doğrulanmıştır. Bu belge bir denetim ve referans düzeltme taslağıdır; gerçek uygulama doğrulaması henüz yapılmamıştır.
Kritik Bulgular (v7):
AL Motoru TAMAMEN KODLANMAMIŞ: 14 adımın 10'u için hiç modül yok. 10 gap, 5 KRİTİK. EK-G prototipinde SAT tarafı için kod var, ancak bu kod şartnameye gömülü prototiptir; GitHub uygulama deposunda doğrulanmamıştır.
SAT Motoru 1 KRİTİK Gap: Kill Switch regime override uygulanmamış (GAP-SAT-01; toplam 11 aktif gap, 2 v1 hatası kaldırıldı).
Risk Motoru YOK: VaR/ES, Kill Switch 5-durum, sektör/faktör/korelasyon limitleri — hiçbiri EK-G prototipinde yok. 8 gap, 4 KRİTİK.
PIT Altyapısı Yarım: pit_guard.py filtre helper var ama pit_store.py YOK. 10 gap, 3 KRİTİK.
Test Coverage Eksik + Çalıştırma Kanıtı BELİRSİZ: EK-G.5 prototipinde 31 var (20 spec zorunlu: 19 kodda tanımlı + 1 eksik; 11 ek test tanımı). Ancak gerçek çalıştırma/coverage kanıtı , uygulama deposuna entegrasyon , walk-forward ve 4-lü ablation hiç çalıştırılmadı.statik test tanımıBELİRSİZYOK
EK-G Prototip vs GitHub Uygulama: GitHub'daki ARFEZ_AI_v6.2.1_FINAL deposu (main dalı) toplam 27 dosya içerir (19 .md dosyası + 8 uzantısız görev belgesi) — HİÇ .py dosyası yok.
Canlı Kilit Spec Çelişkisi (AÇIK KRİTİK SORUN): Şartname satır 42: "statik kilit" vs satır 3764/5946: "PaperTradingGate açabilir". v7 yalnızca çözüm önerisi sunar; çelişki şartname düzeyinde hâlâ .çözülmemiştir
Execution Authority Ayrımı: Bölüm 80.3 doğrulandı: Kill Switch emir yetkisi vermez. SAT TRIM/EXIT öneri → emir dönüşümü ayrı execution katmanı + AUTO_EXECUTE_DEFAULT kontrolü.
Denetim Sonucu (v7): Sistem mevcut halde IMPLEMENTED_TESTED statüsüne ulaşmamıştır ve canlı işlem onayı VERİLEMEZ. LIVE_EXECUTION_ALLOWED açılmamalıdır. 58 ana gap (17 KRİTİK) + 8 ek denetim maddesi (5 P0) + Bölüm 7.6 canlı kilit çelişkisi kapatılana kadar yalnızca PAPER simülasyon/araştırma kapsamındadır.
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
8	İstatistiksel Kalibrasyon	forecast_engine.py + evaluation/calibration.py
9	Stop-Loss Hesabı (ATR + yapısal)	risk_engine.py
10	Maliyet, Likidite, Gap + ASYMMETRIC_EDGE kontrolü	risk_engine.py
11	Pozisyon Boyutlandırma (Q_final)	risk_engine.py
12	Portföy Risk ve Tarihsel VaR Kapısı	risk_engine.py
13	Nihai Karar + Kill Switch Son Kontrolü + Label	risk_engine.py + audit_trail.py
14	Audit Trail Kaydı	audit_trail.py
1.2 Puanlama Mekanizması (Bölüm 78)
Code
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
Options / Positioning	0.02
TOPLAM	1.00
1.3 Position Sizing (Bölüm 79.2) — v7 Sıkı Tip Doğrulamalı Referans Kod
Formül:
Code
Q_planned = floor(Equity × risk_pct × Conf_Mult / ((Entry - Stop_active) + c_round_trip))
Q_gap = floor(Equity × STRESS_RISK_BUDGET_PCT / ((Entry - Exit_stress) + c_round_trip))
Q_liq = floor(MAX_ADV_PARTICIPATION × ADV_20_USD / Entry)
Q_final = min(Q_planned, Q_gap, Q_liq, Q_port_limits)
v7 DÜZELTME — Sıkı Tip Doğrulaması (bool Reddi), Tüm Bağımlılıklar ve conf_mult Risk Bütçesi:
Python'da isinstance(True, int) değeri True döndürdüğü için q_port_limit ve sayısal parametrelerde bool tipleri açıkça reddedilir; tüm sabit ve veri sınıfları örneğe dahil edilmiştir.
Kontrol	Formül	İhlal Durumu
1. Stop mesafesi pozitif	Entry - Stop_active > 0 (isfinite, bool hariç sayısal, Equity > 0, c_round_trip >= 0)	Geçersiz/sıfır/negatif → WAIT('INVALID_RISK_INPUT')
2. Stress mesafesi pozitif	Entry - Exit_stress > 0 (exit_stress >= 0)	Sıfır/negatif → WAIT('INVALID_GAP_STRESS')
3. ADV ve fiyat geçerli	ADV_20_USD > 0 AND Entry > 0 AND ADV_20_USD ≥ MIN_ADV_USD ($20M)	Geçersiz → WAIT('INVALID_LIQUIDITY_INPUT')
4. Q_final negatif olamaz	Q_final ≥ 0, sonra Q_final >= 1 (q_port_limit: int ve not bool)	Geçersiz/< 1 → WAIT('POSITION_NOT_FEASIBLE')
5. Lot sonrası risk tekrar kontrol	actual_risk = Q_final × ((Entry - Stop_active) + c_round_trip) / Equity	actual_risk > (risk_pct × conf_mult) × 1.1 → WAIT('RISK_BUDGET_EXCEEDED_AFTER_ROUNDING')
6. Aynı para birimi	price_currency == equity_currency == cost_currency == adv_currency == 'USD'	Farklı/geçersiz tip → WAIT('CURRENCY_MISMATCH')
v7 Çözüm — Bağımsız çalıştırılabilir al_step_10_11() referans uygulaması:
Python
import math
from dataclasses import dataclass
from math import floor

MIN_ADV_USD = 20_000_000.0
STRESS_RISK_BUDGET_PCT = 0.015
MAX_ADV_PARTICIPATION = 0.02
MIN_EDGE_SAFETY_MARGIN = 0.03

@dataclass
class WaitResult:
    reason: str
    detail: str

@dataclass
class DecisionResult:
    symbol: str
    action: str
    q_final: int
    stop_price: float
    q_planned: int
    q_gap: int
    q_liq: int
    q_port: int
    effective_rr_net: float
    risk_pct_applied: float
    single_trade_risk_pct_preserved: bool

def _is_valid_real(v) -> bool:
    return isinstance(v, (int, float)) and not isinstance(v, bool) and math.isfinite(v)

def compute_effective_rr_net(
    target_effective: float,
    entry: float,
    tp_offset: float,
    stop_active: float,
    c_round_trip: float,
) -> float:
    reward_net = (target_effective - tp_offset) - entry - c_round_trip
    risk_net = (entry - stop_active) + c_round_trip
    if risk_net <= 0:
        return 0.0
    return reward_net / risk_net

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
    if not isinstance(symbol, str) or not symbol.strip():
        return WaitResult('INVALID_SYMBOL', f'symbol={symbol!r}')
    if not isinstance(asym_active, bool):
        return WaitResult('INVALID_PARAM_TYPE', f'asym_active must be bool, got {type(asym_active).__name__}')
    if not isinstance(q_port_limit, int) or isinstance(q_port_limit, bool) or q_port_limit < 0:
        return WaitResult('INVALID_PORT_LIMIT', f'q_port_limit={q_port_limit!r}')

    # === KONTROL 6: Tüm parasal girdiler için tip ve para birimi tutarlılığı ===
    currency_values = (price_currency, equity_currency, cost_currency, adv_currency)
    if not all(isinstance(c, str) for c in currency_values) or set(currency_values) != {'USD'}:
        return WaitResult('CURRENCY_MISMATCH', f'Expected all USD strings, got {currency_values!r}')

    # === ÖN KOŞUL: bool hariç sonlu sayısal değer ve pozitiflik kontrolleri ===
    numeric_inputs = (
        entry, target_effective, tp_offset, stop_active,
        exit_stress, adv_20_usd, equity, risk_pct, conf_mult, c_round_trip
    )
    if not all(_is_valid_real(v) for v in numeric_inputs):
        return WaitResult('INVALID_NUMERIC_INPUT', f'symbol={symbol}')
    if (
        equity <= 0 or risk_pct <= 0 or conf_mult <= 0 or c_round_trip < 0
        or target_effective <= 0 or tp_offset < 0 or stop_active <= 0
        or exit_stress < 0 or tp_offset >= target_effective
    ):
        return WaitResult('INVALID_EQUITY_OR_RISK_PARAM', f'symbol={symbol}, equity={equity}')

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
    effective_risk_budget = risk_pct * conf_mult
    q_planned = floor(equity * effective_risk_budget / (stop_distance + c_round_trip))
    q_gap = floor(equity * STRESS_RISK_BUDGET_PCT / (stress_distance + c_round_trip))
    q_liq = floor(MAX_ADV_PARTICIPATION * adv_20_usd / entry)
    q_port = q_port_limit

    # === KONTROL 4: Q_final negatif olamaz ===
    q_final = max(0, min(q_planned, q_gap, q_liq, q_port))
    if q_final < 1:
        return WaitResult('POSITION_NOT_FEASIBLE', f'symbol={symbol}, q_final={q_final}')

    # === KONTROL 5: Lot yuvarlaması sonrası toplam maliyet ve conf_mult dahil gerçek risk kontrolü ===
    actual_risk = q_final * (stop_distance + c_round_trip) / equity
    if actual_risk > effective_risk_budget * 1.1:
        return WaitResult(
            'RISK_BUDGET_EXCEEDED_AFTER_ROUNDING',
            f'symbol={symbol}, actual_risk={actual_risk}, budget={effective_risk_budget}'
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
        risk_pct_applied=effective_risk_budget,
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
7	Tahmin (P10/P50/P90)	Hiçbiri	YOK	forecast_engine.py yok
8	Kalibrasyon	Hiçbiri	YOK	İzotonik Regresyon yok
9	Stop-Loss	sell_engine.py (matematik yardımcıları)	KISMİ	AL-tarafı risk_engine.py yok
10	Maliyet/Likidite/Gap + ASYM_EDGE	sell_engine.py (matematik yardımcıları)	KISMİ	AL tarafı arayan yok; ASYM_EDGE AL'de yok
11	Pozisyon Boyutlandırması	Hiçbiri	YOK	Q_planned/Q_gap/Q_liq/Q_final yok
12	VaR Kapısı	Hiçbiri	YOK	risk_engine.py yok
13	Nihai Karar + Label	Hiçbiri	YOK	Karar etiketi matrisi yok
14	Denetim İzi	Hiçbiri	YOK	audit_trail.py yok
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
4	Hard Stop ve Temel Tez Kontrolü	Chandelier/Profit Floor→EXIT; Earnings Gap>10%→EXIT
5	Piyasa Rejimi + Parametre Kalibrasyonu	KS RESTRICTED→RISK_OFF, TRIGGERED/LATCHED→CRISIS_STRESS
6	SAT Skorlama Motoru (5 alt motor)	Exit_Risk_Score = Σ w_i × S_i ∈ [0,100]
7	Profit Floor + Ratchet + Asymmetric TP front-run	R_gain≥2R→BE+2%; front-run TP
8	Cooldown Kontrolü	TRIM_25=1g, TRIM_50/75=5g, EXIT=10g
9	Aksiyon Belirleme (±3 histerezis) + Intraday Collar	Score<50→HOLD; ... ≥92→EXIT
10	Sermaye Rotasyonu + Audit Trail	TRIM/EXIT→freed cash T-BILL; 34 audit alanı
2.2 Stop Seviyeleri ve Kâr Koruma (Bölüm 79A, 79B)
Chandelier Exit:
Code
CE_t = max(High_{t-21..t}) - M_eff × ATR_14,t
Profit Floor (R-based):
R_gain Aralığı	Profit Floor
R_gain < 1.0	Pasif
1.0 ≤ R_gain < 2.0	P_entry × 1.02 (breakeven + %2)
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
YEDEK — MEVCUT POZİSYONLAR (SAT tarafı):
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
Zorunlu alanlar	asof_date, available_at, revision_no, kaynak, quality_status	5 Alan
PIT İhlalli	Test GEÇERSİZ	Backtest geçersiz
4.2 Mevcut Uygulama Durumu
Bileşen	durum	Yok
pit_guard.py (EK-G.1)	EVET	filter_pit_records
pit_store.py	YOK	SPECIFIED_NOT_IMPLEMENTED
OHLCV girdi PIT kontrolü	YOK	available_at kontrolü yok
Veri Sanity Guard	KISMİ	available_at yok
UNTRUSTED_DATA izolasyonu	YOK	Ajan güvenliği yok
RBAC imzalı onay	YOK	committee_approved düz boolean
Denetim günlüğü değiştirilmezliği	YOK	audit_trail.py yok
4.3 Tespit Edilen Boşluklar (10 gap, 3 KRİTİK)
**GAP-DATA-01 (KRİTİK): ** pit_store.py yok.
**GAP-DATA-02 (KRİTİK): ** OHLCV girdi PIT kontrolü yok.
**GAP-DATA-03 (KRİTİK): ** audit_trail.py yok. İlke 9 ihlal.
**GAP-DATA-04 (ORTA): ** asof_date ve revision_no kodda yok.
**GAP-DATA-05 (ORTA): ** Data Sanity Guard eksik.
**GAP-DATA-06 (ORTA): ** UNTRUSTED_DATA izolasyonu yok.
**GAP-DATA-07 (ORTA): ** RBAC imzalı onay yok.
**GAP-DATA-08 (DÜŞÜK): ** saniye edgar pit riski.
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
5.2 Mevcut Uygulama Durumu (EK-G.5 prototip) — v7 Statik Tanım vs Çalıştırma Ayrımı
v4 düzeltme — test sayısı tutarsızlığı: v3 5.2'de 31 test, 5.4'te 19/20 EVET diyordu. Bu iki farklı test kümesidir. v7 netleştirme:
Test Kategorisi	Sayı	Kaynak	durum
Spec zorunlu 20 testi	20	Bölüm 81A.2 listesi	19 kod tanımı mevcut + 1 EKSİK (test_min_edge_safety_margin_asymmetric) — çalıştırma kanıtı BELİRSİZ
EK-G.5 ek testleri	11	Spec dışı EK testler (rotasyon, kağıt kapısı, vb.)	11 kod tanımı mevcut — çalıştırma kanıtı BELİRSİZ
EK-G.5 TOPLAM	31	20 Teknik + 11 EK	30 statik tanım mevcut + 1 EKSİK (uygulamada doğrulanmadı)
Sonuç: 31 statik test tanımı (30 kodda mevcut + 1 eksik) mevcuttur; ancak bunlar . Walk-forward backtest ve 4-lü ablation HİÇ çalıştırılmadı.çalıştırılmış/başarılı test kanıtı değildir
5.3 Test Kanıtı Ayrımı — 4 Aşama
Aşama	Kriter	durum	Yok
1. Test kodunun belgede bulunması	EK-G.5'te test kodu var	EVET	Test yazılmış
2. Testin çalıştırılması	Bağımsız CA'da pytest	BELİRSİZ	commit SHA, coverage.xml kanıt sunulmadı
3. Uygulama deposuna entegrasyon	Gerçek GitHub projesinde mi?	HAYIR	ARFEZ_AI_v6.2.1_FINAL deposunda 27 dosya var (19 .md + 8 uzantısız), HİÇ .py yok
4. Canlıya hazır	Tüm kapıları geçti	HAYIR	Walk-forward/ablation/regression/Gate — hiçbiri tam
5.4 Tespit Edilen Boşluklar (9 gap, 4 KRİTİK)
**GAP-TEST-01 (KRİTİK): ** test_min_edge_safety_margin_asymmetric EKSİK (AL testi).
**GAP-TEST-02 (KRİTİK): ** 100/100 regresyon testi eksik.
**GAP-TEST-03 (KRİTİK): ** İleri yürüyerek geri test YOK.
**GAP-TEST-04 (KRİTİK): ** 4-lü ablasyon YOK.
**GAP-TEST-05 (ORTA): ** BASE_CFG 2 rejim tanımlı. 4 rejim eksik.
**GAP-TEST-06 (ORTA): ** Sadece PaperTradingGate hafızada.
**GAP-TEST-07 (ORTA): ** Coverage eşikleri karşılanmıyor. A4 oranları bağımsız doğrulanmadı.
**GAP-TEST-08 (DÜŞÜK): ** Test envanteri tutarsız (20.04.24+/31).
**GAP-TEST-09 (ORTA): ** Test kanıtı 4 aşama ayrımı yapılmamış.
5.5 Çözüm Önerileri
**ÇÖZÜM-TEST-01: ** test_min_edge_safety_margin_asymmetric ekle (AL testi).
**ÇÖZÜM-TEST-02: ** 100/100 regression: 5 çıktı alanı karşılaştır.
**ÇÖZÜM-TEST-03: ** backtest_engine.py.
**ÇÖZÜM-TEST-04: ** 4-lü ablasyon.
**ÇÖZÜM-TEST-05: ** BASE_CFG 4 rejim ekle.
**ÇÖZÜM-TEST-06: ** PaperTradingGate SQLite devam ediyor.
**ÇÖZÜM-TEST-07: ** Kapsama eşikleri. Bağımsız CA.
**ÇÖZÜM-TEST-08: ** Test envanteri tek kaynak.
**ÇÖZÜM-TEST-09: ** 4 aşama kanıt dosyaları.
Denetim 6: Gerçek Kod Uyumu (Doküman vs GitHub Uygulaması)
6.1 Modül Statüsü Çelişkisi
GitHub deposu doğrulaması (v7): ARFEZ_AI_v6.2.1_FINAL deposu (main dalı) toplam 27 dosya içerir: ve 19 .md dosyası8 uzantısız görev belgesi (ARFEZ_A0_GOREV_BELGESI–ARFEZ_A7_GOREV_BELGESI); 0 adet .py dosyası vardır. EK-G'deki Python kodu şartnameye gömülü prototiptir. Doğru statü: SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED.
6.2 PositionState Şema Çelişkisi — v5 Doğrulanmış Tam Sayım
v5 düzeltme: v4 tabloda "31 alan, 7 eksik, 4 isim farkı" diyordu ancak hemen altındaki listelerde 32 spec alanı, 12 eksik alan ve 6 isim farkı bulunuyordu. ARFEZ_AI_FINAL_v6.2.1_FINAL.md Bölüm 80A.1 (satır 5283-5314) ve EK-G.2 (satır 6984-7009) üzerinden birebir doğrulanan kesin aritmetik şöyledir:
Kaynak / Küme	Sayı	Detay
Spec Bölüm 80A.1 (satır 5283-5314)	32 Alan	24 ana + 8 REV-A (†)
EK-G.2 PozisyonDurum (satır 6984-7009)	24 Alan	15 ana + 9 REV-A/gün içi
Birebir aynı isimle eşleşen	14 Alan	Hem Spec'te hem EK-G.2'de aynı adla mevcut
İsim farkı (aynı kavram)	6 Alan	Her iki tarafta da var, alan adları farklı
Spec'te var, kodda eksik	12 Alan	14 + 6 + 12 = 32 Spec alanı tam sağlar
Kodda ekstra (Spec 80A.1'de yok)	4 Alan	14 + 6 + 4 = 24 EK-G.2 alanı tam sağlar
Toplam şema uyumsuzluğu	22 kalem	12 eksik + 6 isim farkı + 4 kod-ekstra
Teknik özellik 32 alan (satır 5283-5314 — 24 ana + 8 REV-A †):
position_id
sembol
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
EK-G.2 kod 24 alan (satır 6984-7009 — 15 ana + 9 REV-A/gün içi):
position_id
sembol
entry_price
entry_time
initial_quantity
current_quantity
initial_stop
current_stop
highest_high_since_entry
profit_floor
trim_level
Durum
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
lowest_price_since_entry (Faz 2 kısa için)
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
Teknik Özellikler (Bölüm 80A.1)	Kod (EK-G.2)
avg_entry_price	entry_price
entry_date	entry_time
highest_price_since_entry	highest_high_since_entry
current_stop_level	current_stop
initial_stop_level	initial_stop
current_status	Durum
4 kod-ekstra alan (EK-G.2'de var, Spec 80A.1'de tanımlı değil): profit_floor, trim_level, realized_pnl, intraday_breach_timestamps. Ayrıca Bölüm 80A.6 yorumu "15 kolon" diyor ama gerçekte 24 kolon var.
6.3 SatDecision Şema Çelişkisi — v5 Doğrulanmış Tam Sayım
v5 düzeltme: v4 "37 top-level + 3 nested = 40 alan" diyordu ancak altındaki Spec listesi 29 top-level alan içeriyordu; ayrıca eksik listesi 23 satırdan oluşuyordu. ARFEZ_AI_FINAL_v6.2.1_FINAL.md Bölüm 77A JSON (satır 4151-4200) ve EK-G.3 SatDecision (satır 7202-7227) üzerinden doğrulanmış kesin sayım şöyledir:
Kaynak / Küme	Sayı	Detay
Spec Bölüm 77A JSON (satır 4151-4200)	29 üst düzey	+11 iç içe alternatif anahtar (sat_subscores: 5, cooldown_state: 3, capital_rotation_candidate: 3) = 40 toplam JSON anahtarı
EK-G.3 SatDecision (satır 7202-7227)	23 üst düzey	Python @dataclass alanları (Dict'in alt puanları)
Birebir aynı isimle eşleşen (top-level)	3 Alan	sembol, position_id, exit_risk_score
İsim farkı (aynı kavram, top-level)	9 Alan	Her iki tarafta da var, alan adları farklı
Spec'te var, kodda eksik (top-level)	17 Alan	(+6 iç içe alternatif alan: cooldown_state 3, capital_rotation_candidate 3) — 3 + 9 + 17 = 29 Spec üst düzey
Yalnızca EK-G.3'te bulunan (kod-ekstra)	11 Alan	REV-A yürütme/risk alanları + active_weights, sell_quantity, decision_hash — 3 + 9 + 11 = 23 EK-G.3
Spec 29 üst düzey alan (satır 4151-4200):
decision_id
sembol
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
capital_rotation_candidate (3 nested: active, reason, suggested_destination)
EK-G.3 kod 23 top-level alan (satır 7202-7227):
symbol
position_id
action
sell_fraction
sell_quantity
exit_risk_score
subscores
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
cooldown_state (3 iç içe: last_action_date, cooldown_until, cooldown_type)
capital_rotation_candidate (3 iç içe: aktif, sebep, suggested_destination)
11 yalnızca EK-G.3'te bulunan alan (Spec 77A JSON şemasına eklenmeli): sell_quantity, active_weights, recommended_order_type, asymmetric_tpsl_active, risk_pct_applied, single_trade_risk_pct_preserved, stop_buffer_applied, tp_front_run_offset, effective_rr_net, liquidity_confidence_level, decision_hash.
6.4 Denetim İzi Çelişkisi
EK-F satır 6766-6799: 34 zorunlu alan. EK-G.4c apply_execution 5 alan persist ediyor. 29 Alan Eksik.
6.5 Sabit Kodlanmış Sihirli Sayılar
Değer	Konum	durum
crowding_score × 10.0	L389	EK-F'de tanımsız
0,999 cap× kapat	L670	Spec'te yok
giriş × 1.15 varsayılan hedef	L731	Spec'te yok
0.015 varsayılan median_spread	L740	Spec'te yok
50.000.000 varsayılan adv_20	L741	Fiyat 20 milyon dakika var
100 - exit_risk × 0,5	L801	Spec'te tanımsız
6.6 EARNINGS_GAP_ALARM_5 — v1 Hatası Düzeltildi
Bölüm 76.8 satır 3694: %5 > gap → %50 küçültme tanımlı. Kod spec'e UYUMLU.
6,7 PYRAMID_CANDIDATE
EK-G.4c üretiyor, Bölüm 77 matrisinde TANIMSIZ. Çözüm: spec'e ekle.
6.8 front_run_tp_executed Kilit Zamanlaması
v1 "spec-kod uyumlu" demişti. v2'de düzeltildi: apply_execution başarısız → lock kalıcı yanar. Çözüm: rollback mekanizması (ÇÖZÜM-SAT-13).
6.9 PaperTradingGate Belleğe Dahil
Sadece hafızada. Çözüm: SQLite kalıcı olur.
6.10 Canlı Kilit Spec Çelişkisi (KRİTİK)
Şartname kendi içinde çelişkili:
Satır	İfade	Yorum
Satır 42	LIVE_EXECUTION_ALLOWED: yanlış (statik kilit)	Statik kilit — açılamaz
Satır 3764	PaperTradingGate.can_unlock_live() koşulları sağlandığında açılabilir	PaperTradingGate açabilir
Satır 3806	LIVE_EXECUTION_ALLOWED açılamaz (Bölüm 85.1)	PaperTradingGate açabilir
Satır 5946	can_unlock_live() (Doğru) → LIVE_EXECUTION_ALLOWED yanlış → doğru	PaperTradingGate açabilir
Durum (v7 — AÇIK KRİTİK ŞARTNAME SORUNU): Bu çelişki v7'de henüz çözülmemiştir; yalnızca önerilen spec düzeltmesi belgelenmiştir: Satır 42 "statik kilit — yalnızca authorization service üzerinden", Satır 3764/5946 ise PaperTradingGate yalnızca 'UNLOCK_READY' önerisi üretir; gerçek unlock authorization service (risk komitesi onayı + imza) tarafından yapılır. Spec düzeltilmeden application kodu güvenli değildir.
6.11 Çözüm Önerileri Özeti
**ÇÖZÜM-KOD-01: ** EK-E.3.2: 6 modül SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED.
**ÇÖZÜM-KOD-02 (v5): ** PositionState 12 eksik + 6 isim farkı + 4 kod-ekstra alanı senkronize et (Bölüm 6.2).
**ÇÖZÜM-KOD-03 (v5): ** SatDecision eksik 17 top-level (+6 nested) alanı ekle, 9 isim farkını ve 11 EK-G.3-ekstra alanını Spec 77A ile senkronize et (Bölüm 6.3).
**ÇÖZÜM-KOD-04: ** audit_trail.py 34 alan + hash chain.
**ÇÖZÜM-KOD-05: ** Magic number'ları EK-F'e taşı.
**ÇÖZÜM-KOD-06: ** EARNINGS_GAP_ALARM_5 spec'e uyumlu — reason code tanımı ekle.
**ÇÖZÜM-KOD-07: ** PYRAMID_CANDIDATE Bölüm 77'ye ekle.
**ÇÖZÜM-KOD-08: ** PaperTradingGate SQLite persist.
**ÇÖZÜM-KOD-09: ** Bölüm 80A.6 yorum: 15 → 24 kolon.
**ÇÖZÜM-KOD-10: ** Canlı kilit spec düzeltmesi. Satır 42, 3764, 3806, 5946 çelişkisi çöz.
Bölüm 7: Eksik Denetim Maddeleri (v7 Referans Kod Düzeltmeleri)
v3'te eklenen 8 denetim maddesi. v7'de DBAdapter (SQLite/PostgreSQL SQL ve transaction soyutlaması), broker_order_id ↔ dahili order_id eşleşmesi, kalıcı cash_shortfalls + system_flags, ve KS vs SAT ayrımı eklenerek referans kodlar bağımsız testlerle doğrulandı.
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
7.2 Nakit Mutabakatı (P0) — v7 Kalıcı Yükümlülük (cash_shortfalls) ve Kalıcı Risk Bayrakları
v7 düzeltme: v6'da cash_shortfalls tablosuna yazılan nakit açığı total_settled_cash() / net özsermaye hesabına dahil edilmiyordu ve ks_restricted ile reconciliation_required yalnızca bellekte tutuluyordu (restartta kayboluyordu). v7'de:
total_shortfall_liability() ve net_cash_position() = total_settled_cash() - total_shortfall_liability() tanımlanarak gerçek yükümlülük net özsermayeye tam yansıtılır.
available_balance() hem rezervi hem ödenmemiş nakit açığını düşerek (max(0.0, settled - reserved - shortfall)) açık kapanana kadar yeni AL rezervasyonunu DB düzeyinde engeller.
ks_restricted ve reconciliation_required aynı DB transaction'ı (tx) içinde system_flags tablosuna kalıcı yazılır.
v7 Çözüm — DBAdapter Uyumlu ve Kalıcı Durumlu CashLedger:
Python
from contextlib import contextmanager

class InsufficientCashError(Exception):
    pass

class DBAdapter:
    """SQLite ve PostgreSQL için tek tırnaklı SQL, placeholder ve explicit transaction soyutlaması."""
    def __init__(self, conn, dialect: str = 'sqlite'):
        assert dialect in ('sqlite', 'postgresql')
        self.conn = conn
        self.dialect = dialect

    def adapt_sql(self, sql: str) -> str:
        # Tüm SQL sabitleri tek tırnak ('...') kullanır; yalnız parameter placeholder uyarlanır
        return sql.replace('?', '%s') if self.dialect == 'postgresql' else sql

    def execute(self, sql: str, params=()):
        cur = self.conn.cursor()
        cur.execute(self.adapt_sql(sql), params)
        return cur

    @contextmanager
    def transaction(self, immediate: bool = False):
        if self.dialect == 'sqlite':
            begin_stmt = 'BEGIN IMMEDIATE' if immediate else 'BEGIN'
            self.conn.execute(begin_stmt)
            try:
                yield self
                self.conn.commit()
            except Exception:
                self.conn.rollback()
                raise
        else:
            # PostgreSQL (psycopg3/psycopg2) explicit transaction bloğu
            with self.conn.transaction() if hasattr(self.conn, 'transaction') else self.conn:
                yield self


class CashLedger:
    def __init__(self, db: DBAdapter):
        self.db = db

    def total_settled_cash(self, tx: DBAdapter = None) -> float:
        c = tx or self.db
        row = c.execute('SELECT COALESCE(SUM(delta), 0.0) FROM cash_entries').fetchone()
        return float(row[0])

    def total_reserved_cash(self, tx: DBAdapter = None) -> float:
        c = tx or self.db
        row = c.execute('SELECT COALESCE(SUM(amount), 0.0) FROM reserved_cash').fetchone()
        return float(row[0])

    def total_shortfall_liability(self, tx: DBAdapter = None) -> float:
        c = tx or self.db
        row = c.execute(
            'SELECT COALESCE(SUM(shortfall_usd), 0.0) FROM cash_shortfalls WHERE resolved = 0'
        ).fetchone()
        return float(row[0])

    def net_cash_position(self, tx: DBAdapter = None) -> float:
        """Net özsermaye hesabında kullanılacak gerçek ekonomik nakit (settled - ödenmemiş açığa bağlı yükümlülük)."""
        return self.total_settled_cash(tx) - self.total_shortfall_liability(tx)

    def available_balance(self, tx: DBAdapter = None) -> float:
        raw = self.total_settled_cash(tx) - self.total_reserved_cash(tx) - self.total_shortfall_liability(tx)
        return max(0.0, raw)

    def is_ks_restricted(self, tx: DBAdapter = None) -> bool:
        c = tx or self.db
        row = c.execute("SELECT flag_value FROM system_flags WHERE flag_key = 'ks_restricted'").fetchone()
        return bool(row and row[0] == '1')

    def is_reconciliation_required(self, tx: DBAdapter = None) -> bool:
        c = tx or self.db
        row = c.execute("SELECT flag_value FROM system_flags WHERE flag_key = 'reconciliation_required'").fetchone()
        return bool(row and row[0] == '1')

    def _set_flag(self, tx: DBAdapter, key: str, value: str):
        tx.execute(
            'INSERT INTO system_flags(flag_key, flag_value) VALUES (?, ?) '
            'ON CONFLICT(flag_key) DO UPDATE SET flag_value = excluded.flag_value',
            (key, value),
        )

    def get_reserved(self, order_id: str, tx: DBAdapter = None) -> float:
        c = tx or self.db
        row = c.execute(
            'SELECT COALESCE(amount, 0.0) FROM reserved_cash WHERE order_id = ?',
            (order_id,),
        ).fetchone()
        return float(row[0]) if row else 0.0

    def credit_from_sale(self, tx: DBAdapter, fill_qty: int, fill_price: float, commission: float,
                         decision_id: str, fill_id: str):
        net = (fill_qty * fill_price) - commission
        tx.execute(
            "INSERT INTO cash_entries(kind, delta, ref_id, fill_id) VALUES ('SAT_EXIT', ?, ?, ?)",
            (net, decision_id, fill_id),
        )

    def reserve_for_pending_buy(self, order_id: str, amount: float, tx: DBAdapter = None):
        if amount <= 0:
            raise ValueError(f'Invalid reserve amount: {amount}')
        c = tx or self.db
        if self.is_ks_restricted(c):
            raise InsufficientCashError('KS_RESTRICTED_DUE_TO_SHORTFALL')
        available = self.available_balance(c)
        if amount > available:
            raise InsufficientCashError(f'need={amount}, available={available}')
        c.execute(
            'INSERT INTO reserved_cash(order_id, amount) VALUES (?, ?)',
            (order_id, amount),
        )

    def process_buy_fill(self, tx: DBAdapter, order_id: str, requested_qty: int, already_filled_qty: int,
                         fill_qty: int, fill_price: float, commission: float, fill_id: str):
        reserved = self.get_reserved(order_id, tx)
        total_cost = (fill_qty * fill_price) + commission
        usable_cash = max(
            0.0,
            (self.total_settled_cash(tx) - self.total_reserved_cash(tx) - self.total_shortfall_liability(tx)) + reserved,
        )

        cash_debit = min(total_cost, usable_cash)
        shortfall = round(total_cost - cash_debit, 6)

        new_reserved = max(0.0, reserved - cash_debit)
        if already_filled_qty + fill_qty >= requested_qty or new_reserved <= 0.0:
            tx.execute('DELETE FROM reserved_cash WHERE order_id = ?', (order_id,))
        else:
            tx.execute(
                'UPDATE reserved_cash SET amount = ? WHERE order_id = ?',
                (new_reserved, order_id),
            )

        if cash_debit > 0:
            tx.execute(
                "INSERT INTO cash_entries(kind, delta, ref_id, fill_id) VALUES ('AL_ENTRY', ?, ?, ?)",
                (-cash_debit, order_id, fill_id),
            )

        if shortfall > 0:
            # Açık tutar ayrı kalıcı yükümlülüğe + kalıcı sistem bayraklarına aynı transaction'da yazılır
            tx.execute(
                'INSERT INTO cash_shortfalls(order_id, fill_id, shortfall_usd, resolved) VALUES (?, ?, ?, 0)',
                (order_id, fill_id, shortfall),
            )
            self._set_flag(tx, 'ks_restricted', '1')
            self._set_flag(tx, 'reconciliation_required', '1')

    def cancel_order(self, order_id: str, tx: DBAdapter = None):
        c = tx or self.db
        c.execute('DELETE FROM reserved_cash WHERE order_id = ?', (order_id,))

    def reconcile_with_broker(self, broker_balance: float):
        net_cash = self.net_cash_position()
        if abs(net_cash - broker_balance) > 0.01 or self.is_reconciliation_required():
            return 'RECONCILIATION_REQUIRED'
        return 'RECONCILIATION_OK'
7.3 AL/SAT Koordinasyonu — Transactional Outbox (P0) — v7 PostgreSQL/SQLite tam uyum ve İkincil Kurtarma
v7 düzeltmeler:
PostgreSQL uyumu: Tüm SQL metin sabitleri tek tırnak ('PENDING', 'PROCESSING', 'RETRY_PENDING', 'SENT', 'HOLD') ile yazıldı; DBAdapter üzerinden PostgreSQL (%s + FOR UPDATE SKIP LOCKED) VE SQLite (? + HEMEN BAŞLA) sözdizimi tam ayrıldı.
İkincil hata kurtarması: _claim_next_task() dahil tüm process_next() akışı dış try/except korumasına alındı; mark_for_retry() / mark_unknown() sırasında DB hatası oluşursa sistem çökmeden kalıcı acil durum logu / fallback tetiklenir.
Emir kimliği eşleşmesi: Outbox kaydı internal_order_id (orders.order_id) ve broker_order_id alanlarını ayrı tutar; ReconciliationWorker FillProcessor.process_fill() çağrısında üç kimliği de (internal_order_id, broker_order_id, client_order_id) aktarır.
v7 Çözüm — DBAdapter Tabanlı Outbox + İkincil Kurtarmalı İşçi:
Python
from datetime import datetime, timedelta

OUTBOX_STATES = {
    'PENDING',
    'PROCESSING',
    'RETRY_PENDING',
    'SENT',
    'PARTIALLY_FILLED',
    'FILLED',
    'REJECTED',
    'CANCELED',
    'UNKNOWN_NEEDS_RECONCILIATION',
    'DEAD_LETTER',
}

def run_decision_cycle(db, al_engine, sat_engine, coordinator, symbol: str, now: datetime):
    snapshot = db.get_snapshot(now)
    al_decision = al_engine.evaluate(symbol, snapshot.market, snapshot.portfolio, now)
    sat_decision = sat_engine.evaluate(symbol, snapshot.market, snapshot.portfolio, now)
    coordinated = coordinator.resolve_action(al_decision, sat_decision, snapshot)

    with db.transaction(immediate=True) as tx:
        tx.execute(
            "INSERT INTO decisions(decision_id, symbol, action) VALUES (?, ?, ?)",
            (coordinated.decision_id, symbol, coordinated.action),
        )
        tx.execute(
            "INSERT INTO orders(order_id, decision_id, position_id, client_order_id, broker_order_id, "
            "symbol, side, requested_qty, filled_qty, stop_price, status) "
            "VALUES (?, ?, ?, ?, NULL, ?, ?, ?, 0, ?, 'CREATED')",
            (
                coordinated.order_id,
                coordinated.decision_id,
                coordinated.position_id,
                f'arfez-{coordinated.decision_id}',
                symbol,
                coordinated.side,
                coordinated.qty,
                coordinated.stop_price,
            ),
        )
        tx.execute(
            "INSERT INTO outbox(decision_id, internal_order_id, position_id, idempotency_key, "
            "order_payload, status, created_at, next_retry_at, processing_started_at, retry_count) "
            "VALUES (?, ?, ?, ?, ?, 'PENDING', ?, ?, NULL, 0)",
            (
                coordinated.decision_id,
                coordinated.order_id,
                coordinated.position_id,
                f'arfez-{coordinated.decision_id}',
                coordinated.to_order_json(),
                now.isoformat(),
                now.isoformat(),
            ),
        )
        if coordinated.position_id is not None:
            tx.execute(
                "UPDATE positions SET status = 'PENDING_EXECUTION' WHERE position_id = ?",
                (coordinated.position_id,),
            )


class OutboxWorker:
    def __init__(self, db, broker, fallback_alert_fn, stale_timeout: timedelta = timedelta(minutes=5), max_retry: int = 5):
        self.db = db
        self.broker = broker
        self.fallback_alert_fn = fallback_alert_fn
        self.stale_timeout = stale_timeout
        self.max_retry = max_retry

    def build_claim_select_sql(self) -> str:
        base = (
            "SELECT id, decision_id, internal_order_id, position_id, idempotency_key, "
            "order_payload, status, retry_count "
            "FROM outbox "
            "WHERE status = 'PENDING' "
            "   OR (status = 'RETRY_PENDING' AND next_retry_at <= ?) "
            "   OR (status = 'PROCESSING' AND processing_started_at < ?) "
            "ORDER BY created_at LIMIT 1"
        )
        if self.db.dialect == 'postgresql':
            return base + ' FOR UPDATE SKIP LOCKED'
        return base

    def _claim_next_task(self, now: datetime):
        stale_cutoff = (now - self.stale_timeout).isoformat()
        now_iso = now.isoformat()
        with self.db.transaction(immediate=True) as tx:
            row = tx.execute(self.build_claim_select_sql(), (now_iso, stale_cutoff)).fetchone()
            if not row:
                return None, False
            task = {
                'id': row[0],
                'decision_id': row[1],
                'internal_order_id': row[2],
                'position_id': row[3],
                'idempotency_key': row[4],
                'order_payload': row[5],
                'status': row[6],
                'retry_count': row[7],
            }
            was_stale_or_retry = task['status'] in ('PROCESSING', 'RETRY_PENDING')
            cur = tx.execute(
                "UPDATE outbox SET status = 'PROCESSING', processing_started_at = ?, "
                "retry_count = retry_count + 1 "
                "WHERE id = ? AND status = ?",
                (now_iso, task['id'], task['status']),
            )
            if cur.rowcount == 0:
                return None, False
            return task, was_stale_or_retry

    def process_next(self, now: datetime):
        try:
            task, was_stale_or_retry = self._claim_next_task(now)
        except Exception as claim_err:
            self.fallback_alert_fn('OUTBOX_CLAIM_DB_ERROR', str(claim_err))
            return
        if not task:
            return

        try:
            if was_stale_or_retry:
                existing = self.broker.get_order_by_client_id(task['idempotency_key'])
                if existing is not None:
                    self._sync_existing_order(task, existing)
                    return

            broker_order = self.broker.submit_order(
                task['order_payload'],
                client_order_id=task['idempotency_key'],
            )
            self._mark_sent(task, broker_order.id)
        except Exception as e:
            err_code = getattr(e, 'code', None)
            if err_code == 'DUPLICATE_ORDER':
                try:
                    existing = self.broker.get_order_by_client_id(task['idempotency_key'])
                except Exception as lookup_err:
                    self._safe_transition(self.mark_unknown, task, now, str(lookup_err))
                    return
                if existing is not None:
                    self._safe_transition(self._sync_existing_order, task, existing)
                else:
                    self._safe_transition(self.mark_unknown, task, now, 'DUPLICATE_WITHOUT_ORDER_RECORD')
            elif getattr(e, 'is_ambiguous_network_timeout', False):
                self._safe_transition(self.mark_unknown, task, now, str(e))
            else:
                self._safe_transition(self.mark_for_retry, task, now, str(e))

    def _safe_transition(self, fn, *args):
        """İkincil hata kurtarması: durum güncelleme DB işlemi başarısız olursa alarm/fallback tetikler."""
        try:
            fn(*args)
        except Exception as db_err:
            self.fallback_alert_fn('OUTBOX_SECONDARY_TRANSITION_FAILURE', f'{fn.__name__}: {db_err}')

    def _mark_sent(self, task, broker_order_id: str):
        with self.db.transaction(immediate=True) as tx:
            tx.execute(
                "UPDATE outbox SET status = 'SENT', broker_order_id = ? WHERE id = ?",
                (broker_order_id, task['id']),
            )
            tx.execute(
                "UPDATE orders SET status = 'SENT', broker_order_id = ? WHERE order_id = ?",
                (broker_order_id, task['internal_order_id']),
            )

    def _sync_existing_order(self, task, existing_order):
        new_status = 'SENT' if existing_order.status in ('NEW', 'ACCEPTED') else existing_order.status
        with self.db.transaction(immediate=True) as tx:
            tx.execute(
                'UPDATE outbox SET status = ?, broker_order_id = ? WHERE id = ?',
                (new_status, existing_order.id, task['id']),
            )
            tx.execute(
                'UPDATE orders SET status = ?, broker_order_id = ? WHERE order_id = ?',
                (new_status, existing_order.id, task['internal_order_id']),
            )

    def mark_unknown(self, task, now: datetime, error: str):
        with self.db.transaction(immediate=True) as tx:
            tx.execute(
                "UPDATE outbox SET status = 'UNKNOWN_NEEDS_RECONCILIATION', "
                "last_error = ?, processing_started_at = ? WHERE id = ?",
                (error, now.isoformat(), task['id']),
            )

    def mark_for_retry(self, task, now: datetime, error: str):
        with self.db.transaction(immediate=True) as tx:
            if task['retry_count'] + 1 >= self.max_retry:
                tx.execute(
                    "UPDATE outbox SET status = 'DEAD_LETTER', last_error = ? WHERE id = ?",
                    (error, task['id']),
                )
                if task['position_id'] is not None:
                    tx.execute(
                        "UPDATE positions SET status = 'HOLD' WHERE position_id = ?",
                        (task['position_id'],),
                    )
            else:
                backoff = timedelta(seconds=min(300, 2 ** task['retry_count']))
                tx.execute(
                    "UPDATE outbox SET status = 'RETRY_PENDING', next_retry_at = ?, last_error = ? WHERE id = ?",
                    ((now + backoff).isoformat(), error, task['id']),
                )


class ReconciliationWorker:
    def __init__(self, db, broker, fill_processor):
        self.db = db
        self.broker = broker
        self.fill_processor = fill_processor

    def reconcile_orders(self, now: datetime):
        pending_tasks = self.db.execute(
            "SELECT id, internal_order_id, position_id, idempotency_key, broker_order_id "
            "FROM outbox WHERE status IN ('SENT', 'PARTIALLY_FILLED', 'UNKNOWN_NEEDS_RECONCILIATION')"
        ).fetchall()
        for task_id, internal_order_id, position_id, idempotency_key, broker_order_id in pending_tasks:
            broker_order = (
                self.broker.get_order(broker_order_id)
                if broker_order_id
                else self.broker.get_order_by_client_id(idempotency_key)
            )
            if broker_order is None:
                continue

            for fill in broker_order.fills:
                self.fill_processor.process_fill(
                    internal_order_id=internal_order_id,
                    broker_order_id=broker_order.id,
                    client_order_id=idempotency_key,
                    fill_qty=fill.qty,
                    fill_price=fill.price,
                    fill_id=fill.fill_id,
                    now=now,
                )

            if broker_order.status in ('REJECTED', 'CANCELED'):
                with self.db.transaction(immediate=True) as tx:
                    tx.execute(
                        'UPDATE outbox SET status = ?, broker_order_id = ? WHERE id = ?',
                        (broker_order.status, broker_order.id, task_id),
                    )
                    tx.execute(
                        'UPDATE orders SET status = ?, broker_order_id = ? WHERE order_id = ?',
                        (broker_order.status, broker_order.id, internal_order_id),
                    )
                    if position_id is not None:
                        tx.execute(
                            "UPDATE positions SET status = 'HOLD' WHERE position_id = ?",
                            (position_id,),
                        )
7.4 İşlem Sonrası Pozisyon Limiti — projected_weight (P1) — v6 Çift Sayım ve Konservatif Limit Düzeltmesi
v6 düzeltme: v5'te gerçekleşmemiş satışların düşülmesi engellenmişti ancak pending_orders ile same_cycle_decisions arasında decision_id üzerinden çapraz tekilleştirme yoktu. v6'da aynı çevrimde emre dönüşmüş bir kararın hem pending_buy_weight hem same_cycle_buy_weight içine girmesi engellenir.
v6 Çözüm — Konservatif projected_weight + Çapraz decision_id Tekilleştirme:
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
    max_position_weight: float = 0.07,
):
    portfolio_value = portfolio.total_net_equity
    if portfolio_value <= 0:
        return {'allowed': False, 'reason': 'INVALID_EQUITY', 'projected_weight': 0.0}

    planned_weight = (planned_qty * entry_price) / portfolio_value

    # 1. Bekleyen AL emirleri (kalan miktar; PENDING ve PARTIALLY_FILLED dahil)
    active_pending_buys = [
        o for o in pending_orders
        if o.symbol == symbol
        and o.side == 'BUY'
        and o.status in ('PENDING', 'PARTIALLY_FILLED')
        and o.remaining_qty > 0
        and o.snapshot_version == snapshot_version
    ]
    pending_buy_weight = sum((o.remaining_qty * o.price) / portfolio_value for o in active_pending_buys)
    pending_decision_ids = {o.decision_id for o in active_pending_buys if o.decision_id is not None}

    # 2. Gerçekleşmemiş SAT emirleri (pending_sell) risk azaltımı olarak DÜŞÜLMEZ.

    # 3. Aynı çevrimdeki henüz emre dönüşmemiş diğer AL kararları (çift sayım yok)
    same_cycle_buy_weight = sum(
        (d.qty * d.price) / portfolio_value
        for d in same_cycle_decisions
        if d.symbol == symbol
        and d.decision_id != current_decision_id
        and d.decision_id not in pending_decision_ids
        and d.action == 'BUY_CANDIDATE'
        and d.snapshot_version == snapshot_version
    )

    # 4. Konservatif Projected Weight
    projected_weight = current_weight + planned_weight + pending_buy_weight + same_cycle_buy_weight

    # 5. Limit kontrolü
    if projected_weight > max_position_weight:
        return {
            'allowed': False,
            'reason': 'MAX_POSITION_WEIGHT_EXCEEDED',
            'projected_weight': projected_weight,
        }
    return {'allowed': True, 'projected_weight': projected_weight}
7.5 Kill Switch Tüm Karar Yolları + Emir Yetkisi (P0) — v4 %50 Algoritma Düzeltme
v4 düzeltme: v3 "SAT emirleri KS ne olursa oksun gönderilir" diyordu — tehlikeli. Bölüm 80.3 doğrulandı: KS emir yetkisi vermez. SAT öneri → emir ayrı katman.
v4 Çözüm — KS state + yürütme yetkisi + test senaryoları:
Kod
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
7.5.2 KS TRIGGERED %50 Azaltma Dağıtım Algoritması (v7 KS/SAT Ayrımı ve Yetkili Override)
v7 düzeltme: v6'da max(ks_new_qty, sat_new_qty) sonrası birleşik emir miktarı üretiliyor ve normal SAT satışları da KS %50 ilerlemesine karışabiliyordu; ayrıca allow_per_pos_override_for_portfolio_target bayrağının yetki kaynağı tanımsızdı. v7'de:
Ayrık planlama ve dolum takibi: Her pozisyonda ks_planned_qty (yalnızca KS %50 payı, pozisyon başına tavanla sınırlı) ile sat_incremental_qty = max(0, sat_new_qty - ks_planned_qty) (SAT motorunun KS tavanı üzerindeki ek talebi) ayrı tutulur. Dolum kayıtları ks_attributed_qty (KS hedefine sayılan kısım, ks_cap_total_qty ile sınırlı) ve sat_only_qty olarak ayrılır; böylece normal SAT satışları KS hedefinin gerçekleşme ölçümünü bozmaz.
Yetkili override kapısı: allow_per_pos_override_for_portfolio_target=True yalnızca geçerli bir OverrideAuthorization(role='RISK_COMMITTEE', ks_event_id=..., signature=...) doğrulandığında etkinleşir; yetkisiz/eksik imzalı override reddedilerek OVERRIDE_AUTHORIZATION_REJECTED loglanır ve pozisyon başına %50 KS sınırı korunur.
Python
from dataclasses import dataclass
from math import floor
from typing import Optional

@dataclass
class OverrideAuthorization:
    role: str
    ks_event_id: str
    approved_by: str
    signature: str

def verify_ks_override_auth(auth: Optional[OverrideAuthorization], ks_event_id: str) -> bool:
    if auth is None:
        return False
    return (
        auth.role == 'RISK_COMMITTEE'
        and auth.ks_event_id == ks_event_id
        and bool(auth.approved_by.strip())
        and len(auth.signature.strip()) >= 16
    )

def ks_triggered_reduction_distribution(
    ks_snapshot,
    current_positions,
    sat_decisions,
    ks_fills,
    allow_per_pos_override_for_portfolio_target: bool = False,
    override_auth: Optional[OverrideAuthorization] = None,
):
    """KS TRIGGERED: KS %50 ilerlemesini SAT satışlarından ayrı izleyen ve yetkili override kapılı dağıtım."""

    snapshot_total_mv = sum(
        item.initial_qty * item.snapshot_price
        for item in ks_snapshot.positions.values()
        if item.initial_qty > 0 and item.snapshot_price > 0
    )
    if snapshot_total_mv <= 0:
        return {
            'actions': {},
            'ks_progress_snapshot_mv': 0.0,
            'sat_additional_snapshot_mv': 0.0,
            'portfolio_target_shortfall_mv': 0.0,
            'audit_flag': 'EMPTY_SNAPSHOT',
        }

    target_reduction_mv = snapshot_total_mv * 0.50

    # 1. Dolumları KS'ye atfedilen ve SAT-ekstra olarak ayrı topla (aynı snapshot_price bazında)
    seen_fill_ids = set()
    ks_attributed_by_symbol = {}
    sat_additional_by_symbol = {}
    ks_progress_snapshot_mv = 0.0
    sat_additional_snapshot_mv = 0.0
    for f in ks_fills:
        if f.ks_event_id != ks_snapshot.ks_event_id or f.side != 'SELL':
            continue
        if f.fill_id in seen_fill_ids:
            continue
        snap_item = ks_snapshot.positions.get(f.symbol)
        if not snap_item:
            continue
        seen_fill_ids.add(f.fill_id)
        # Kural: fill içinde açık ks_attributed_qty yoksa pozisyon başı %50 KS tavanına kadar KS sayılır, fazlası SAT'a yazılır
        ks_cap_total_qty = floor(snap_item.initial_qty * 0.50)
        prev_ks = ks_attributed_by_symbol.get(f.symbol, 0)
        if getattr(f, 'decision_source', None) == 'SAT_ONLY':
            ks_part = 0
        elif getattr(f, 'ks_attributed_qty', None) is not None:
            ks_part = max(0, min(f.filled_qty, f.ks_attributed_qty))
        else:
            ks_part = max(0, min(f.filled_qty, ks_cap_total_qty - prev_ks))
        sat_part = max(0, f.filled_qty - ks_part)
        ks_attributed_by_symbol[f.symbol] = prev_ks + ks_part
        sat_additional_by_symbol[f.symbol] = sat_additional_by_symbol.get(f.symbol, 0) + sat_part
        ks_progress_snapshot_mv += ks_part * snap_item.snapshot_price
        sat_additional_snapshot_mv += sat_part * snap_item.snapshot_price

    remaining_ks_target_mv = max(0.0, target_reduction_mv - ks_progress_snapshot_mv)
    actions = {}
    cumulative_new_ks_mv = 0.0

    # 2. İlk geçiş: KS payı (pozisyon başı %50 tavanlı) ve SAT ek payı ayrı planlanır
    for symbol, snap_item in ks_snapshot.positions.items():
        pos = current_positions.get(symbol)
        current_qty = pos.current_qty if pos else 0
        if current_qty <= 0 or snap_item.snapshot_price <= 0:
            continue

        already_ks_sold = ks_attributed_by_symbol.get(symbol, 0)
        ks_cap_total_qty = floor(snap_item.initial_qty * 0.50)
        ks_remaining_cap_qty = max(0, ks_cap_total_qty - already_ks_sold)

        rem_global_ks_mv = max(0.0, remaining_ks_target_mv - cumulative_new_ks_mv)
        if rem_global_ks_mv <= 0 or ks_remaining_cap_qty <= 0:
            ks_planned_qty = 0
        else:
            ks_planned_qty = min(ks_remaining_cap_qty, current_qty, floor(rem_global_ks_mv / snap_item.snapshot_price))

        sat_decision = sat_decisions.get(symbol)
        sat_requested_qty = min(current_qty, sat_decision.sell_qty) if sat_decision else 0
        sat_incremental_qty = max(0, sat_requested_qty - ks_planned_qty)

        total_qty_to_sell = min(current_qty, ks_planned_qty + sat_incremental_qty)
        actions[symbol] = {
            'initial_qty_at_ks': snap_item.initial_qty,
            'already_ks_sold_qty': already_ks_sold,
            'already_sat_additional_qty': sat_additional_by_symbol.get(symbol, 0),
            'ks_cap_total_qty': ks_cap_total_qty,
            'ks_planned_qty': ks_planned_qty,
            'sat_incremental_qty': sat_incremental_qty,
            'net_qty_to_sell': total_qty_to_sell,
            'snapshot_price': snap_item.snapshot_price,
            'reason': 'KS_50PCT_AND_SEPARATED_SAT',
        }
        cumulative_new_ks_mv += ks_planned_qty * snap_item.snapshot_price

    # 3. İkinci geçiş: yalnızca geçerli RISK_COMMITTEE imzalı yetki varsa pozisyon başı %50 üstüne çıkılır
    shortfall_mv = max(0.0, remaining_ks_target_mv - cumulative_new_ks_mv)
    audit_flag = 'KS_PORTFOLIO_TARGET_MET'

    if shortfall_mv > 0:
        if not allow_per_pos_override_for_portfolio_target:
            audit_flag = 'KS_PORTFOLIO_TARGET_SHORTFALL_CAP_REACHED'
        elif not verify_ks_override_auth(override_auth, ks_snapshot.ks_event_id):
            audit_flag = 'OVERRIDE_AUTHORIZATION_REJECTED'
        else:
            candidates = []
            for symbol, action in actions.items():
                pos = current_positions.get(symbol)
                current_qty = pos.current_qty if pos else 0
                remaining_sellable = current_qty - action['net_qty_to_sell']
                if remaining_sellable > 0:
                    sat_decision = sat_decisions.get(symbol)
                    exit_risk = sat_decision.exit_risk_score if sat_decision else 0.0
                    candidates.append((symbol, remaining_sellable, action['snapshot_price'], exit_risk))

            candidates.sort(key=lambda x: x[3], reverse=True)
            for symbol, remaining_sellable, snap_p, _ in candidates:
                if shortfall_mv <= 0:
                    break
                ek_qty = min(remaining_sellable, floor(shortfall_mv / snap_p))
                if ek_qty > 0:
                    actions[symbol]['ks_planned_qty'] += ek_qty
                    actions[symbol]['net_qty_to_sell'] += ek_qty
                    actions[symbol]['reason'] = 'KS_TRIGGERED_AUTHORIZED_OVERRIDE'
                    shortfall_mv -= ek_qty * snap_p
            audit_flag = (
                'KS_PORTFOLIO_TARGET_MET_WITH_OVERRIDE'
                if shortfall_mv <= 0
                else 'KS_PORTFOLIO_TARGET_SHORTFALL_AFTER_OVERRIDE'
            )

    return {
        'actions': actions,
        'ks_progress_snapshot_mv': ks_progress_snapshot_mv,
        'sat_additional_snapshot_mv': sat_additional_snapshot_mv,
        'portfolio_target_shortfall_mv': shortfall_mv,
        'audit_flag': audit_flag,
    }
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
Çözüm: PaperTradingGate 'UNLOCK_READY' önerisi üretir; yetkilendirme servisi uygular kilidini aç. Bu çözüm önerisidir; Bölüm 6.10'daki canlı kilit spec çelişkisi hâlâ açık kritik şartname sorunudur.Durum (v7):
7.7 Ortak Snapshot ve Sürüm Tutarlılığı (P1)
Çözüm: Tek snapshot + sürüm stamp.
Kod
snapshot_version = hash(portfolio_state + market_data + config_version)
  al_decision.snapshot_version = snapshot_version
  sat_decision.snapshot_version = snapshot_version
7.8 Kısmi Dolum ve Emir Idempotency (P1) — v7 Deterministik Emir Eşleşmesi ve DBAdapter Transaction
v7 düzeltme: v6'da (1) ReconciliationWorker broker_order.id gönderip FillProcessor bunu doğrudan orders.order_id sütununda arıyordu (broker emir kimliği ile dahili emir kimliği farklı olduğunda eşleşme bozuluyordu), (2) with self.conn: sürücüye bağımlıydı. v7'de FillProcessor.process_fill() DBAdapter.transaction(immediate=True) kullanır ve internal_order_id / broker_order_id / client_order_id üzerinden deterministik dahili emir çözümlemesi yapar.
v7 Çözüm — DBAdapter Tek-Transaction + Deterministik Emir Kimliği Eşleşmeli FillProcessor:
Python
from datetime import datetime, timezone
from typing import Optional

class OverFillError(Exception):
    pass

class OrderNotFoundError(Exception):
    pass

class AmbiguousOrderMatchError(Exception):
    pass

class FillProcessor:
    def __init__(self, db: DBAdapter, cash_ledger: CashLedger, commission_rate: float = 0.001):
        self.db = db
        self.cash_ledger = cash_ledger
        self.commission_rate = commission_rate

    def _resolve_order(
        self,
        tx: DBAdapter,
        internal_order_id: Optional[str],
        broker_order_id: Optional[str],
        client_order_id: Optional[str],
    ):
        matches = []
        if internal_order_id is not None:
            matches = tx.execute(
                'SELECT order_id, decision_id, position_id, symbol, side, requested_qty, filled_qty, stop_price, broker_order_id '
                'FROM orders WHERE order_id = ?',
                (internal_order_id,),
            ).fetchall()
        elif broker_order_id is not None:
            matches = tx.execute(
                'SELECT order_id, decision_id, position_id, symbol, side, requested_qty, filled_qty, stop_price, broker_order_id '
                'FROM orders WHERE broker_order_id = ?',
                (broker_order_id,),
            ).fetchall()
        elif client_order_id is not None:
            matches = tx.execute(
                'SELECT order_id, decision_id, position_id, symbol, side, requested_qty, filled_qty, stop_price, broker_order_id '
                'FROM orders WHERE client_order_id = ?',
                (client_order_id,),
            ).fetchall()

        if len(matches) == 0:
            raise OrderNotFoundError(
                f'internal={internal_order_id}, broker={broker_order_id}, client={client_order_id}'
            )
        if len(matches) > 1:
            raise AmbiguousOrderMatchError(f'Multiple orders matched: {len(matches)}')

        row = matches[0]
        # Çapraz doğrulama: hem internal hem broker_order_id verildiyse tutarlı olmalı
        if broker_order_id is not None and row[8] is not None and row[8] != broker_order_id:
            raise AmbiguousOrderMatchError(
                f'order {row[0]} bound to broker_order_id={row[8]}, got {broker_order_id}'
            )
        return row

    def process_fill(
        self,
        fill_qty: int,
        fill_price: float,
        fill_id: str,
        internal_order_id: Optional[str] = None,
        broker_order_id: Optional[str] = None,
        client_order_id: Optional[str] = None,
        commission: Optional[float] = None,
        now: Optional[datetime] = None,
    ):
        now = now or datetime.now(timezone.utc)
        with self.db.transaction(immediate=True) as tx:
            if tx.execute('SELECT 1 FROM fills WHERE fill_id = ?', (fill_id,)).fetchone():
                return  # Transaction içi idempotency

            o_id, dec_id, pos_id, sym, side, req_qty, filled_qty, stop_price, bound_broker_id = (
                self._resolve_order(tx, internal_order_id, broker_order_id, client_order_id)
            )
            new_filled = filled_qty + fill_qty
            if new_filled > req_qty:
                raise OverFillError(f'order={o_id}, new_filled={new_filled} > req={req_qty}')

            comm = (fill_qty * fill_price * self.commission_rate) if commission is None else commission
            tx.execute(
                'INSERT INTO fills(fill_id, order_id, broker_order_id, fill_qty, fill_price, commission) '
                'VALUES (?, ?, ?, ?, ?, ?)',
                (fill_id, o_id, broker_order_id or bound_broker_id, fill_qty, fill_price, comm),
            )

            if side == 'BUY':
                self.cash_ledger.process_buy_fill(
                    tx=tx,
                    order_id=o_id,
                    requested_qty=req_qty,
                    already_filled_qty=filled_qty,
                    fill_qty=fill_qty,
                    fill_price=fill_price,
                    commission=comm,
                    fill_id=fill_id,
                )
                pos = tx.execute(
                    'SELECT current_quantity, entry_price FROM positions WHERE position_id = ?',
                    (pos_id,),
                ).fetchone()
                if pos is None:
                    tx.execute(
                        "INSERT INTO positions(position_id, symbol, entry_price, initial_quantity, current_quantity, realized_pnl, status) "
                        "VALUES (?, ?, ?, ?, ?, 0.0, 'HOLD')",
                        (pos_id, sym, fill_price, fill_qty, fill_qty),
                    )
                else:
                    cur_q, cur_p = pos
                    new_q = cur_q + fill_qty
                    new_p = ((cur_p * cur_q) + (fill_qty * fill_price)) / new_q
                    tx.execute(
                        'UPDATE positions SET current_quantity = ?, entry_price = ? WHERE position_id = ?',
                        (new_q, new_p, pos_id),
                    )
            elif side == 'SELL':
                self.cash_ledger.credit_from_sale(
                    tx=tx,
                    fill_qty=fill_qty,
                    fill_price=fill_price,
                    commission=comm,
                    decision_id=dec_id,
                    fill_id=fill_id,
                )
                pos = tx.execute(
                    'SELECT current_quantity, entry_price, realized_pnl FROM positions WHERE position_id = ?',
                    (pos_id,),
                ).fetchone()
                cur_q, cur_p, rpnl = pos
                new_q = cur_q - fill_qty
                new_rpnl = rpnl + (fill_price - cur_p) * fill_qty - comm
                new_status = 'CLOSED' if new_q == 0 else 'HOLD'
                tx.execute(
                    'UPDATE positions SET current_quantity = ?, realized_pnl = ?, status = ? WHERE position_id = ?',
                    (new_q, new_rpnl, new_status, pos_id),
                )

            new_order_status = 'FILLED' if new_filled == req_qty else 'PARTIALLY_FILLED'
            effective_broker_id = broker_order_id or bound_broker_id
            tx.execute(
                'UPDATE orders SET filled_qty = ?, status = ?, broker_order_id = ? WHERE order_id = ?',
                (new_filled, new_order_status, effective_broker_id, o_id),
            )
            tx.execute(
                'UPDATE outbox SET status = ?, broker_order_id = ? WHERE decision_id = ?',
                (new_order_status, effective_broker_id, dec_id),
            )
Bölüm 8: Test Kanıtı Ayrımı (4 Aşama)
Aşama	Kriter	durum	Yok
1. Test kodunun belgede bulunması	EK-G.5'te test kodu var	EVET	30 statik tanım belgede mevcut (+1 eksik)
2. Testin çalıştırılması	Bağımsız CA'da pytest	BELİRSİZ (EK-G.5) / 10/10 ünite testi (v7 referans kodları)	EK-G.5 için commit SHA / coverage.xml kanıtı sunulmadı; v7 raporundaki 6 referans Python bloğu ise unittest ile 10/10 doğrulandı
3. Uygulama deposuna entegrasyon	Gerçek GitHub projesinde mi?	HAYIR	ARFEZ_AI_v6.2.1_FINAL deposunda 27 dosya var (19 .md + 8 uzantısız), HİÇ .py yok
4. Canlıya hazır	Tüm kapıları geçti	HAYIR	Walk-forward/ablation/regression/Gate + Bölüm 7.6 canlı kilit çelişkisi çözülmedi
Özet: 6 Ana + 1 Ek Denetim Bulgular Matrisi (v7)
Denetim	Teknik Özellikler	Mevcut	Boşluk	Çözüm
1. AL Motoru	14 adım	14/10 YOK	10 boşluk (5 KRİTİK)	7 modül + ASYM_EDGE AL + sıkı tip kontrollü 6 güvenlik kontrolü
2. SAT Motoru	10 adım	5 EVET, 5 KISMİ	11 aktif gap (1 KRİTİK; 2 v1 kaldırıldı)	KS geçersiz kılma + histerezis + kilit geri alma
3. Portföy Risk	VaR/KS/limitler	%0 — risk_engine.py YOK	8 boşluk (4 KRİTİK)	risk_engine + stres/Gap_99 yeniden kazandırma
4. Veri Güvenilirliği	PIT/Akıl/RBAC	30%	10 boşluk (3 KRİTİK)	pit_store + hash zinciri + RBAC servisi
5. Test/Doğrulama	20 Teknik + 11 EK Test	30/31 statik tanım mevcut (çalışma kanıtı BELİRSİZ), ablasyon YOK	9 boşluk (4 KRİTİK)	Eksik test + backtest + 4 aşama kanıt
6. Kod Uyumu	Teknik Özellikler ve EK-G	12/6/4 PozisyonDurum + 17/9/11 SatDecision + 29 eksik denetim	10 bulgu (0 ek KRİTİK; canlı kilit 7.6 P0'da)	SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED + kilit spec düzeltmesi
7. EK: Eksik Denetimler	8 madde (v7 referans)	Gerçek uygulamada henüz yok	8 boşluk (5 P0, 3 P1)	SAT öneri/gerçekleşme, kalıcı açıklı CashLedger, PostgreSQL/SQLite DBAdapter outbox, tekilleştirilmiş projected_weight, KS/SAT ayrımlı + imzalı override'lı %50, kilit tek sahibi (spec açık), snapshot, kimlik eşleşmeli FillProcessor.process_fill()
Toplam Gap Sayısı (v7 Doğrulanmış):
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
  7.2 Nakit mutabakatı 5 katman + kalıcı shortfall/bayrak koruması (P0)
  7.3 Transaction outbox + PostgreSQL/SQLite DBAdapter durum makinesi (P0)
  7.4 projected_weight çapraz tekilleştirmeli konservatif limit (P1)
  7.5 KS %50 tek fiyat bazlı ve KS/SAT ayrımlı dağıtım + yetkili override (P0)
  7.6 Canlı kilit tek sahibi (P0 — AÇIK KRİTİK ŞARTNAME SORUNU)
  7.7 Snapshot tutarlılık (P1)
  7.8 Deterministik emir eşleşmeli FillProcessor.process_fill() idempotency (P1)
  EK TOPLAM: 8 madde (5 P0, 3 P1)

GENEL TOPLAM: 58 ana aktif gap + 8 ek denetim maddesi
  KRITIK: 17 (ana) + 5 P0 (ek) = 22 öncelikli
Öncelikli Düzeltme Yol Haritası (v7):
P0 — KRİTİK (17 ana + 5 ek = 22 öncelikli): 7 altyapı modülü. SAT KS geçersiz kılma. 8 ek denetimden 5'i P0: SAT öneri/gerçekleşme ayrımı, kalıcı açıklı/bayraklı CashLedger + kısmi dolum, PostgreSQL/SQLite DBAdapter outbox durum makinesi + broker mutabakatı, KS/SAT ayrımlı ve imzalı override'lı %50 dağıtım + emir yetkisi, canlı kilit tek sahibi (açık spec düzeltmesi).
P1 — YÜKSEKLIK: Yürüyerek geri test. 4-lü ablasyon. 100/100 regresyon. PaperTradingGate SQLite. 3 ek denetim P1: tekilleştirilmiş konservatif projected_weight, snapshot tutarlılık, kimlik eşleşmeli tek-transaction FillProcessor.process_fill() idempotency. front_run_tp kilidi geri al.
P2 — ORTA: ±3 histerezi. OHLCV ÇUKURU. PositionState (12 eksik + 6 isim farkı + 4 kod-ekstra). SatDecision (17 top-level [+6 nested] eksik + 9 isim farkı + 11 kod-ekstra). 29 Eksik Audit. Sihirli sayılar EK-F'e. StaticLock → RBAC. Hash zinciri. SEC EDGAR hesabı. Net özsermayeyi stres testi yapın. GAP_99 koşullu dağılım + yedek.
P3 — DÜŞÜK: Spec-Kod isim senkron. EK-E.3.2 güncelle. Bölüm 80A.6 yorum. EARNINGS_GAP sebep kodu. PYRAMID_CANDIDATE. Markdown. Envanteri testi.
Denetim Kararı (v7 — Canlı İşlem Onayı VERİLEMEZ): Sistem mevcut halde IMPLEMENTED_TESTED statüsüne ulaşmamıştır. LIVE_EXECUTION_ALLOWED açılmamalıdır. EK-G prototip kodu SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED statüsünde korunmalıdır. 58 ana gap (17 KRİTİK), 8 ek denetim maddesi (5 P0) ve Bölüm 7.6 canlı kilit spec çelişkisi gerçek uygulama deposunda kapatılana kadar sistem yalnızca PAPER simülasyon/araştırma amaçlı kullanılabilir.
Spec düzeltmesi gerekli: Canlı kilit çelişkisi (satır 42 vs 3764/5946) application kodu güvenli olmadan önce spec düzeyinde çözülmelidir.
Önemli: Bu belgedeki referans kodların 10/10 bağımsız birim testinden geçmesi, ARFEZ AI uygulamasındaki eksiklerin giderildiği anlamına gelmez. Rapor doküman ve şartnameye gömülü prototip üzerinden denetim sunmaktadır; gerçek uygulama doğrulaması henüz yapılmamıştır.
<div align="merkez">
ARFEZ AI v6.2.1 — 6 Denetim Başlığı Teknik Düzeltme Raporu v7 (Denetim Taslağı) | 07 Aralık 2026 | GİZLİ
v6 sonrası P0/P1 bulguları: DBAdapter (PostgreSQL/SQLite), broker/dahili order_id eşleşmesi, kalıcı nakit açığı/bayrakları ve KS/SAT ayrımı düzeltildi; gerçek uygulama doğrulaması beklenmektedir
