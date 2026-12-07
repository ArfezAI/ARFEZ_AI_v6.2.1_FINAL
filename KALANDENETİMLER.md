
---

<div align="center">

# ARFEZ AI v6.2.1

# 6 DENETİM BAŞLIĞI

## Kapsamlı Denetim ve Çözüm Raporu

</div>

---

| Meta | Değer |
|---|---|
| **Rapor Tarihi** | 07 Aralık 2026 |
| **Rapor Sürümü** | AUDIT-6TOPIC-2026-12-07-v1.0 |
| **Şartname Sürümü** | ARFEZ_AI_v6.2.1-REV-B |
| **Kaynak** | KISIM VI (Bölüm 74–87) + EK-F/G/H |
| **Denetim Kapsamı** | 6 başlık (AL Motor, SAT Motor, Risk, Veri, Test, Kod Uyumu) |
| **Kanıt Profili** | S1 (Doküman) + S2 (Statik kod) |
| **Sınıflandırma** | GİZLİ — ARFEZ proje ekibi |



# Yönetici Özeti


Bu rapor, ARFEZ AI v6.2.1 sisteminin 6 kritik denetim başlığını kapsamlı şekilde incelemektedir. Her başlık için: (1) şartname gereksinimleri, (2) mevcut uygulama durumu, (3) tespit edilen boşluklar/hatalar, (4) somut çözüm önerileri sunulmuştur.


### Kritik Bulgular:

- **AL Motoru TAMAMEN KODLANMAMIŞ: ** 14 adımın 10'u hiç kod içermiyor. scoring_engine.py, forecast_engine.py, risk_engine.py, audit_trail.py, backtest_engine.py, execution_adapter.py, pit_store.py — hepsi SPECIFIED_NOT_IMPLEMENTED. Sistem yalnızca SAT (satış) tarafında çalışıyor.
- **SAT Motoru 3 Kritik Gap: ** (1) Kill Switch regime override uygulanmamış — RESTRICTED/TRIGGERED durumunda M/α sıkılaştırılmıyor; (2) ±3 hysteresis bandı eksik; (3) ASYMMETRIC_EDGE_INSUFFICIENT WAIT kodlanmamış.
- **Risk Motoru YOK: ** VaR/ES, Kill Switch 5-durum makinesi, sektör/faktör/korelasyon limitleri — hiçbiri kodlanmamış. risk_engine.py SPECIFIED_NOT_IMPLEMENTED.
- **PIT Altyapısı Yarım: ** pit_guard.py filtre helper var ama pit_store.py (asıl veri deposu) YOK. OHLCV girdilerinde available_at kontrolü yok; yalnızca wick/spread lookback serilerinde PIT uygulanıyor.
- **Test Coverage Eksik: ** 31 test mevcut ama test_min_edge_safety_margin_asymmetric EKSİK. BASE_CFG yalnızca RISK_ON/RISK_OFF tanımlı — 4 rejim test edilmemiş. 100/100 regression test yapılmamış. Walk-forward backtest ve 4-lü ablation hiç çalıştırılmamış.
- **Doküman-Kod Çelişkileri: ** EK-E.3.2 "SPECIFIED_NOT_IMPLEMENTED" diyor ama EK-G tam kaynak kod sunuyor. PositionState 15 alan diyor ama 24 alan var. SatDecision 18 şartname alanını kaçırıyor. Audit trail 33 zorunlu alanın yalnızca 5'i persist ediliyor.

> **Nihai Sonuç:** Sistem mevcut halde IMPLEMENTED_TESTED statüsüne ulaşmamıştır. LIVE_EXECUTION_ALLOWED açılmamalıdır. Önce 7 altyapı modülü implemente edilmeli, 3 SAT kritik gap düzeltilmeli, sonra walk-forward + ablation + regression testleri çalıştırılmalıdır.

---


# Denetim 1: AL Motoru (14 Adım + Puanlama + Position Sizing)


## 1.1 Şartname Gereksinimleri (Bölüm 77, 78, 79)


AL Motoru, Bölüm 77'de tanımlanan 14 adımlı karar akışıdır. Her analiz isteğinde kesin sıra izlenir; herhangi bir adımda zorunlu kapı başarısızsa → WAIT. Hiçbir adım atlanamaz. Adımlar:


| Adım | Başlık | Sorumlu Modül |
| --- | --- | --- |
| 1 | Mod ve Kill Switch Ön Kontrolü | risk_engine.py + execution_adapter.py + portfolio_state_store.py |
| 2 | Evren ve Takvim Doğrulaması | (özel modül yok; risk_engine veya universe submodule) |
| 3 | Veri ve PIT Kapısı | pit_store.py + pit_guard.py |
| 4 | Piyasa Rejimi ve Olay/Earnings Kapısı | (regime classifier — risk_engine veya scoring) |
| 5 | Deterministik Analiz Motorları (paralel 6 motor) | scoring_engine.py |
| 6 | ARFEZ Yön Skoru (W-2026-11-B ağırlıkları) | scoring_engine.py |
| 7 | Tahmin ve Dağılım Motoru (P10/P50/P90 + 3 olasılık) | forecast_engine.py |
| 8 | İstatistiksel Kalibrasyon (Isotonic Regression) | forecast_engine.py + evaluation/calibration.py |
| 9 | Stop-Loss Hesabı (ATR + yapısal) | risk_engine.py (math helpers sell_engine.py'de) |
| 10 | Maliyet, Likidite, Gap Stres Kontrolü | risk_engine.py |
| 11 | Pozisyon Boyutlandırma (Q_final) | risk_engine.py |
| 12 | Portföy Risk ve Tarihsel VaR Kapısı | risk_engine.py |
| 13 | Nihai Karar + Kill Switch Son Kontrolü + Label | risk_engine.py + audit_trail.py |
| 14 | Audit Trail Kaydı | audit_trail.py |


## 1.2 Puanlama Mekanizması (Bölüm 78)


### ARFEZ Direction Score (Bölüm 78.1):


```
SignedScore = Σ w_i × S_i ∈ [-1, +1]
ARFEZ_Score = 50 + 50 × SignedScore ∈ [0, 100]
```


| Faktör | Ağırlık (W-2026-11-B) |
| --- | --- |
| Teknik Trend ve Yapı | 0.15 |
| Teknik Momentum ve Volatilite | 0.10 |
| Makro Rejim ve Ekonomik Koşullar | 0.13 |
| Temel Büyüme ve Operasyonel Performans | 0.13 |
| Değerleme ve Adil Değer (DCF) | 0.11 |
| Sektör ve Rekabet Konumu | 0.09 |
| Cross-Asset ve Piyasa Genişliği | 0.08 |
| Finansal Sağlık ve Bilanço Riski | 0.08 |
| Haber ve Katalizör Etkisi | 0.08 |
| Analist Revizyonları | 0.03 |
| Options / Positioning | 0.02 |
| **TOPLAM** | **1.00** |


### Sınıflandırma:


| ARFEZ Score | Etiket |
| --- | --- |
| ≤ 25 | STRONG_BEARISH |
| 26–44 | WEAK_BEARISH |
| 45–55 | NEUTRAL |
| 56–74 | WEAK_BULLISH |
| ≥ 75 | STRONG_BULLISH |


## 1.3 Position Sizing (Bölüm 79.2)


**Formül:**


```
Q_planned = floor(Equity × risk_pct × Conf_Mult / ((Entry - Stop_active) + c_round_trip))
Q_gap = floor(Equity × STRESS_RISK_BUDGET_PCT / ((Entry - Exit_stress) + c_round_trip))
Q_liq = floor(MAX_ADV_PARTICIPATION × ADV_20_USD / Entry)
Q_final = min(Q_planned, Q_gap, Q_liq, Q_port_limits)
```


**Parametreler:**


| Parametre | Değer | Kaynak |
| --- | --- | --- |
| SINGLE_TRADE_RISK_PCT | 0.01 (CALIBRATED) | Bölüm 76.4 |
| COLD_START_RISK_PCT | 0.005 (COLD_START) | Bölüm 75.2 |
| STRESS_RISK_BUDGET_PCT | 0.015 | Bölüm 76.4 |
| MAX_ADV_PARTICIPATION | 0.05 (5%) | Bölüm 76.7 |
| MIN_ADV_USD | $20,000,000 | Bölüm 76.7 |
| c_round_trip | 2 × (Spread/2 + 0.0005 + komisyon) | Bölüm 79.2 |
| Exit_stress | min(Stop_active, Entry × (1 - \|Gap_99\|)) | Bölüm 79.2 |
| Gap_99 | Son 252 iş gününün en kötü %1 gece boşluğu | Bölüm 79.2 |
| Conf_Mult | return_event_probability ≥80→1.0, 65-79→0.75, 60-64→0.5, 55-59→0.5, <55→0 | Bölüm 78.5 |


## 1.4 Mevcut Uygulama Durumu


**AL Motoru'nun 14 adımının tamamı için sorumlu modüllerin durumu:**


| Adım | Başlık | Mevcut Kod | Durum | Gap |
| --- | --- | --- | --- | --- |
| 1 | Mod ve Kill Switch | portfolio_state_store.py (cooldown var) | KISMİ | risk_engine.py YOK |
| 2 | Evren/Takvim | Hiçbiri | YOK | Universe logic kodlanmamış |
| 3 | PIT Kapısı | pit_guard.py (helper) | KISMİ | pit_store.py YOK; OHLCV girdi PIT kontrolü yok |
| 4 | Rejim/Earnings | Hiçbiri | YOK | Regime classifier yok |
| 5 | 6 Analiz Motoru | Hiçbiri | YOK | scoring_engine.py SPECIFIED_NOT_IMPLEMENTED |
| 6 | ARFEZ Score | Hiçbiri | YOK | W-2026-11-B aggregator yok |
| 7 | Forecast (P10/P50/P90) | Hiçbiri | YOK | forecast_engine.py SPECIFIED_NOT_IMPLEMENTED |
| 8 | Kalibrasyon | Hiçbiri | YOK | Isotonic Regression yok |
| 9 | Stop-Loss | sell_engine.py (math helpers) | KISMİ | AL-side risk_engine.py yok |
| 10 | Maliyet/Likidite/Gap | sell_engine.py (math helpers) | KISMİ | AL-side caller yok |
| 11 | Position Sizing | Hiçbiri | YOK | Q_planned/Q_gap/Q_liq/Q_final kodlanmamış |
| 12 | VaR Kapısı | Hiçbiri | YOK | risk_engine.py yok |
| 13 | Nihai Karar + Label | Hiçbiri | YOK | Decision label matrix yok |
| 14 | Audit Trail | Hiçbiri | YOK | audit_trail.py SPECIFIED_NOT_IMPLEMENTED |


> **Sonuç:** 14 adımın 10'u hiç kod içermiyor. Yalnızca 4 adım KISMİ (cooldown, PIT helper, stop/TP math helpers). AL Motoru uçtan uca çalışmıyor.

## 1.5 Tespit Edilen Boşluklar

- **GAP-AL-01 (KRİTİK): ** scoring_engine.py hiç yok. 6 motor (S_tech, S_fund, S_val, S_macro, S_sector, S_sent) kodlanmamış. W-2026-11-B ağırlık aggregator yok. Adımlar 5, 6, 13 çalışamaz.
- **GAP-AL-02 (KRİTİK): ** forecast_engine.py hiç yok. P10/P50/P90 quantile GBM, 3 olasılık (direction/return_event/class), Isotonic kalibrasyon — hiçbiri kodlanmamış. Adımlar 7, 8, 11 (Conf_Mult) çalışamaz.
- **GAP-AL-03 (KRİTİK): ** risk_engine.py hiç yok. Kill Switch 5-durum, VaR/ES, stop-loss, position sizing, gap stress, portföy limitleri — hiçbiri kodlanmamış. Adımlar 1, 9, 10, 11, 12, 13 çalışamaz.
- **GAP-AL-04 (KRİTİK): ** audit_trail.py hiç yok. decision_id, input_snapshot_hash, config_version, weights_version, model_version persist edilmiyor. Bölüm 74 İlke 9 (immutable audit) ihlal.
- **GAP-AL-05 (KRİTİK): ** pit_store.py hiç yok. SQLite/MSSQL PIT veri deposu, asof_date/available_at/revision_no stamp, corporate action corrector — kodlanmamış. pit_guard.py yalnızca filtre helper.
- **GAP-AL-06 (ORTA): ** execution_adapter.py yok. Paper/MANUAL_PORTFOLIO/BROKER_CONNECTED mod geçişleri audit'e yazılmıyor. "Emir gönderilmeden broker yok" kuralı uygulanamıyor.
- **GAP-AL-07 (ORTA): ** backtest_engine.py yok. Walk-forward (9 IS / 3 OOS), gap-penalized fill, FDR permutation test — kodlanmamış. Sharpe/Sortino/MaxDD hesaplanamıyor.
- **GAP-AL-08 (DÜŞÜK): ** Pullback etiketinin %50 boyut sınırı ile Conf_Mult çarpanı arasındaki ilişki spec'te net değil. Çakışıyor mu, override mı ediyor? Belirsiz.
- **GAP-AL-09 (DÜŞÜK): ** Bölüm 79.2'de markdown rendering hatası — code-fence sınırları düzgün değil. Mantık hatası değil ama doküman kalitesi kusuru.

## 1.6 Çözüm Önerileri

- **ÇÖZÜM-AL-01: ** scoring_engine.py implemente et. 6 motor için ayrı fonksiyon: compute_s_tech, compute_s_fund, compute_s_val, compute_s_macro, compute_s_sector, compute_s_sent. W-2026-11-B ağırlık tablosunu config/weights.yaml'dan oku. %80 kuralını uygula. Mandatory/optional faktör ayırımı yap. normalize_weights fonksiyonu (sell_engine.py'deki gibi) optional faktörler için ağırlık yeniden dağıtımı yapsın.
- **ÇÖZÜM-AL-02: ** forecast_engine.py implemente et. Quantile Gradient Boosting (scikit-learn veya LightGBM). P10/P50/P90 üret; P10 ≤ P50 ≤ P90 validasyonu ekle. 3 ayrı olasılık hesapla. Isotonic Regression kalibrasyon pool'ları (horizon, market_regime) key ile. COLD_START modunda raw olasılıkları kaydet, WAIT üretme.
- **ÇÖZÜM-AL-03: ** risk_engine.py implemente et. Bölüm 79.1 stop-loss formülü (asymmetric ON/OFF modları). Bölüm 79.2 position sizing (Q_planned, Q_gap, Q_liq, Q_final). Bölüm 76.4 VaR/ES (Historical Simulation). Bölüm 80 Kill Switch 5-durum makinesi. double-penalty ban uygula.
- **ÇÖZÜM-AL-04: ** audit_trail.py implemente et. SQLite append-only tablo. Her decision_id için: timestamp_utc, input_snapshot_hash, config_version, weights_version, model_version, execution_mode, calibration_mode, kill_switch_state, reason_codes[], final_action. INSERT OR REPLACE yerine INSERT kullan. Bölüm 87.3 structured audit fields (reasons_top3, bear_case, conflicting_factors, user_override, invalidation_conditions) ekle.
- **ÇÖZÜM-AL-05: ** pit_store.py + data_pipeline.py implemente et. SQLite/MSSQL PIT veri deposu. Zorunlu alanlar: asof_date, available_at, revision_no, source, quality_status. Corporate action (split, dividend) corrector. Zero leakage test: available_at > decision_time count = 0.
- **ÇÖZÜM-AL-06: ** execution_adapter.py implemente et. DISABLED/PAPER/SHADOW/MANUAL_PORTFOLIO/BROKER_CONNECTED mod geçişleri. Her geçiş audit'e yaz. AUTO_EXECUTE_DEFAULT=false. Broker olmadan emir gönderme.
- **ÇÖZÜM-AL-07: ** backtest_engine.py implemente et. Walk-forward 9 IS / 3 OOS sliding window. Survivorship-free universe (delisted/merged/bankrupt dahil). Realistic fill (min(Open, Stop) - Slippage). Commission + slippage zorunlu. FDR permutation test. Sharpe/Sortino/MaxDD hesapla.
- **ÇÖZÜM-AL-08: ** Pullback %50 boyut sınırını netleştir. Spec'te Conf_Mult ile çarpım mı yoksa override mı olduğu belirsiz. Öneri: Pullback modunda Conf_Mult × 0.5 uygula (çarpım).
- **ÇÖZÜM-AL-09: ** Bölüm 79.2 markdown code-fence sınırlarını düzelt. Documentation cleanup.

---


# Denetim 2: SAT Motoru (10 Adım + Stop + Kâr Koruma + Satış Kararları)


## 2.1 Şartname Gereksinimleri (Bölüm 77A, 78A, 79A, 79B)


SAT Motoru, Bölüm 77A'da tanımlanan 10 adımlı satış karar akışıdır. AL Motoru'ndan bağımsız çalışır (taraflar ayrı prensibi). Her açık pozisyon için 6 aksiyondan birini üretir: HOLD, WATCH, TRIM_25, TRIM_50, TRIM_75, EXIT.


| Adım | Başlık | İşlev |
| --- | --- | --- |
| 1 | Mod ve Kill Switch Ön Kontrolü | DISABLED→SAT_DISABLED; LATCHED→all EXIT; RESTRICTED/TRIGGERED→SAT devam, rejim sıkılaşır |
| 2 | Portfolio State Store Yükleme | Tüm açık pozisyonları yükle (entry_date, avg_entry_price, current_quantity, HWM, current_stop_level vb.) |
| 3 | Veri ve PIT Kapısı (pozisyon başına) | available_at <= decision_time AND quality_status == VALID; eksik→HOLD (Data Sanity Guard, zorunlu satış yok) |
| 4 | Hard Stop ve Temel Tez Kontrolü (öncelik) | Chandelier Exit breach, Profit Floor breach, R_max≥20% AND C<P_entry×1.02→EXIT; ROIC düşüşü+marj+teknik+hacim→EXIT; Earnings Gap>10%→EXIT |
| 5 | Piyasa Rejimi + Parametre Kalibrasyonu | 6 rejim; KS RESTRICTED→RISK_OFF satırı, KS TRIGGERED/LATCHED→CRISIS_STRESS satırı |
| 6 | SAT Skorlama Motoru (5 alt motor) | Exit_Risk_Score = 0.28·S_Trend + 0.24·S_Momentum + 0.22·S_Volume + 0.16·S_Valuation + 0.10·S_Regime ∈ [0,100] |
| 7 | Profit Floor + Ratchet + Asymmetric TP front-run | R_gain≥2R→breakeven+2%; R_max≥40% AND C≤P_floor→EXIT; front-run TP: TRIM_25/TRIM_50 (likiditeye göre) |
| 8 | Cooldown Kontrolü | TRIM_25=1g, TRIM_50/75=5g, EXIT=10g; Hard Stop/Thesis/Earnings exempt |
| 9 | Aksiyon Belirleme (±3 histerezis) + Intraday Collar | Score<50→HOLD; 50-64→WATCH; 65-74→TRIM_25; 75-84→TRIM_50; 85-91→TRIM_75; ≥92→EXIT; breach_count≥2→EXIT |
| 10 | Sermaye Rotasyonu + Audit Trail | TRIM/EXIT→freed cash T-BILL park; 33 audit alanı yaz |


## 2.2 Stop Seviyeleri ve Kâr Koruma (Bölüm 79A, 79B)


### Chandelier Exit (Bölüm 79A.1):


```
CE_t = max(High_{t-21..t}) - M_eff × ATR_14,t
```


M değerleri: RISK_ON=2.5, NEUTRAL=3.0, TRANSITION=3.0, RISK_OFF=3.5, HIGH_VOLATILITY=3.5, CRISIS_STRESS=4.0


### Profit Floor (R-based, Bölüm 79A.2):


| R_gain Aralığı | Profit Floor |
| --- | --- |
| R_gain < 1.0 | Pasif (yalnızca Chandelier + AL stop) |
| 1.0 ≤ R_gain < 2.0 | P_entry × 1.02 (breakeven + %2 komisyon tamponu) |
| R_gain ≥ 2.0 | P_entry + α × (HWM - P_entry) (tam Profit Floor) |


α değerleri: RISK_ON=0.65, NEUTRAL=0.60, TRANSITION=0.60, RISK_OFF=0.55, HIGH_VOLATILITY=0.55, CRISIS_STRESS=0.50


### Stop Monotonicity (Bölüm 79A.1):


```
Stop_active_t = max(Stop_AL_t, CE_SAT_t, PF_SAT_t, Stop_struct_t) — asla gevşemez
```


### Front-Run TP (Bölüm 79B.1):


```
if front_run_tp_executed == false AND High_t > Target_effective:
  Normal likidite → TRIM_25 (25%)
  Düşük likidite (Spread > 2×Median OR ADV < $20M) → TRIM_50 (50%)
  front_run_tp_executed = true (pozisyon başına bir kere)
```


## 2.3 Mevcut Uygulama Durumu (EK-G.3 sell_engine.py)


**SAT Motoru'nun EK-G.3 sell_engine.py implementasyonu 10 adımı şu şekilde karşılar:**


| Adım | Başlık | Kod Konumu | Durum | Gap |
| --- | --- | --- | --- | --- |
| 1 | Mod ve KS | evaluate() L527-548 (yalnızca LATCHED) | KISMİ | DISABLED check yok; KS regime override yok |
| 2 | State Store | pipeline.run_sat_step() L48 (get_open_by_symbol) | EVET | Tek sembol fetch; döngü caller'da |
| 3 | PIT Kapısı | evaluate() L485-518 (Data Sanity Guard) | KISMİ | quality_status OK; OHLCV available_at kontrolü yok |
| 4 | Hard Stop/Tez | evaluate() L551-575, L710 | EVET | Close-price basis; Thesis basitleştirilmiş |
| 5 | Rejim Kalibrasyon | evaluate() L584-586 | KISMİ | KS regime override UYGULANMIYOR |
| 6 | SAT Skorlama | evaluate() L588-621; 5 fonksiyon | EVET | Crowding×10 magic number var |
| 7 | Profit Floor/TP | evaluate() L623-750 | EVET | Lock timing doğru (apply_execution öncesi) |
| 8 | Cooldown | evaluate() L711, L751-753 | EVET | Hard Stop/Thesis exempt; Score≥92 bypass |
| 9 | Aksiyon ±3 Histerezis | evaluate() L727-775 | KISMİ | ±3 histerezis bandı YOK |
| 10 | Rotasyon + Audit | pipeline.run_sat_step() L73-87 | KISMİ | Rotasyon var; 33 audit alanından 5 persist ediliyor |


## 2.4 Tespit Edilen Boşluklar ve Hatalar

- **GAP-SAT-01 (KRİTİK): ** Kill Switch regime override uygulanmamış. Bölüm 80.4 hook'üne göre: KS RESTRICTED → RISK_OFF satırı (M=3.5, α=0.55), KS TRIGGERED/LATCHED → CRISIS_STRESS satırı (M=4.0, α=0.50). Kod (L584-586) yalnızca md["regime"] kullanıyor, kill_switch_state'i yok sayıyor. Sonuç: KS RESTRICTED altında RISK_ON pozisyonu M=2.5 (gevşek) kullanıyor — spec M=3.5 (sıkı) gerektirir.
- **GAP-SAT-02 (ORTA): ** ±3 histerezis bandı uygulanmamış. Bölüm 77A Adım 9, downgrade için score'un prev_threshold - 3 altına düşmesini gerektirir. Kod saf threshold karşılaştırma yapıyor. Whipsaw riski artıyor.
- **GAP-SAT-03 (ORTA): ** ASYMMETRIC_EDGE_INSUFFICIENT WAIT kodlanmamış. Bölüm 79B.2: P50_net < 0.002 → WAIT("ASYMMETRIC_EDGE_INSUFFICIENT"). evaluate() bu kontrolü yapmıyor. test_min_edge_safety_margin_asymmetric EK-G.5'te YOK.
- **GAP-SAT-04 (ORTA): ** DISABLED execution_mode check yok. Bölüm 77A Adım 1: DISABLED → SAT_DISABLED. Kod yalnızca LATCHED kontrol ediyor. DISABLED modda SAT çalışmaya devam eder.
- **GAP-SAT-05 (ORTA): ** c_round_trip default 0.0. evaluate() L732 compute_effective_rr_net çağrısında c_round_trip parametresi verilmiyor, default 0.0 kullanılıyor. Bölüm 79.2 round-trip maliyeti düşülmesini gerektirir. Maliyet understated.
- **GAP-SAT-06 (ORTA): ** OHLCV girdi PIT kontrolü yok. Data Sanity Guard quality_status + finite/positive kontrolü yapıyor ama md["close"], md["high"], md["atr14"] için available_at <= decision_time kontrolü yok. Yalnızca wick/spread lookback PIT filtreleniyor. Future data leak riski.
- **GAP-SAT-07 (DÜŞÜK): ** crowding_score × 10.0 magic number. compute_volume_inst_score L389'da hardcoded 10.0 çarpanı. EK-F thresholds.yaml'da tanımlı değil. Spec Bölüm 78A.8 magnitude belirtmiyor.
- **GAP-SAT-08 (DÜŞÜK): ** close × 0.999 cap. evaluate() L670 stop_struct_val'i close×0.999 ile sınırlandırıyor. Spec'te yok. Undocumented.
- **GAP-SAT-09 (DÜŞÜK): ** Default target_price = entry × 1.15. evaluate() L731'de md["target_price"] yoksa entry×1.15 kullanılıyor. Undocumented fallback.
- **GAP-SAT-10 (DÜŞÜK): ** EARNINGS_GAP_ALARM_5 TRIM_50. evaluate() L724'te Earnings Gap ≤ -5% için TRIM_50 eklenmiş. Spec Bölüm 76.8 yalnızca -10% EXIT'i tanımlıyor. -5% TRIM_50 spec'te yok.
- **GAP-SAT-11 (DÜŞÜK): ** confidence_score formülü. evaluate() L801: clip(100 - exit_risk×0.5, 0, 100). Spec'te tanımlı değil.
- **GAP-SAT-12 (DÜŞÜK): ** SatDecision dataclass 18 alan kaçırıyor. Spec Bölüm 77A JSON output şemasındaki position_status, avg_entry_cost, current_quantity, initial_quantity, unrealized_pnl_pct, drawdown_from_peak_pct, r_max, sat_atr_multiplier_M, sat_profit_floor_alpha, profit_floor_price, chandelier_exit_long, current_stop_level, decision_rationale[], confidence_level, invalidation_conditions, next_evaluation_trigger, cooldown_state{}, capital_rotation_candidate{} — kodda yok.

## 2.5 Çözüm Önerileri

- **ÇÖZÜM-SAT-01: ** evaluate() L527 ile L584 arasına KS regime override ekle:
  if kill_switch_state in {"RESTRICTED", "RECOVERING"}: regime = "RISK_OFF"
  elif kill_switch_state in {"TRIGGERED", "LATCHED"}: regime = "CRISIS_STRESS"
  else: regime = md["regime"]
  reg_cfg = self.sat["regime_params"][regime]
Test ekle: KS RESTRICTED + RISK_ON → M=3.5 kullanıldığını doğrula.
- **ÇÖZÜM-SAT-02: ** PositionState'a last_action_threshold alanı ekle (Optional[float]). evaluate()'da downgrade durumunda score < prev_threshold - 3 kontrolü yap. Test ekle: Score 70→68 (TRIM_25 threshold 65) → HOLD (68 > 65-3=62); Score 70→61 → TRIM_25.
- **ÇÖZÜM-SAT-03: ** evaluate()'da compute_effective_rr_net sonrası P50_net hesapla:
  P50_net = (target_eff - entry - c_round_trip) / entry
  if P50_net < MIN_EDGE_SAFETY_MARGIN (0.002) AND asym_active:
    return WAIT("ASYMMETRIC_EDGE_INSUFFICIENT")
test_min_edge_safety_margin_asymmetric testini EK-G.5'e ekle.
- **ÇÖZÜM-SAT-04: ** evaluate() başına DISABLED check ekle:
  if execution_mode == "DISABLED":
    return SatDecision(action="HOLD", reason_codes=["SAT_DISABLED"])
- **ÇÖZÜM-SAT-05: ** evaluate() L732'de c_round_trip'i cfg'den oku:
  spread_usd = spread_avg_pct × entry
  c_norm = spread_usd/2 + 0.0005×entry + commission_per_share
  c_round_trip = 2 × c_norm
  eff_rr = compute_effective_rr_net(target_eff, entry, tp_offset, new_stop,     f_front=1.0, c_round_trip=c_round_trip)
- **ÇÖZÜM-SAT-06: ** evaluate() Data Sanity Guard'a available_at kontrolü ekle:
  if md.get("available_at") and md["available_at"] > now:
    return SatDecision(action="HOLD", reason_codes=["PIT_VIOLATION", "DATA_SANITY_GUARD_ACTIVATED"])
- **ÇÖZÜM-SAT-07: ** crowding_score × 10.0'ı EK-F thresholds.yaml'a taşı:
  sat:
    volume_inst:
      CROWDING_CONTRIB_WEIGHT: 10.0
  Kodda: cfg["sat"]["volume_inst"]["CROWDING_CONTRIB_WEIGHT"] kullan.
- **ÇÖZÜM-SAT-08: ** close × 0.999 cap'i EK-F'e taşı: STOP_STRUCT_MAX_CLOSE_RATIO: 0.999. Kodda: max(stop_struct, close × (1 - STOP_STRUCT_MAX_CLOSE_RATIO)).
- **ÇÖZÜM-SAT-09: ** Default target_price fallback'i EK-F'e taşı: DEFAULT_TARGET_MULT: 1.15. Kodda: target_price = md.get("target_price", entry × cfg["asym_cfg"]["DEFAULT_TARGET_MULT"]).
- **ÇÖZÜM-SAT-10: ** EARNINGS_GAP_ALARM_5 TRIM_50'yi spec Bölüm 76.8'e ekle VEYA koddan kaldır. Öneri: Spec'e ekle (ara kademeli çıkış mantıklı).
- **ÇÖZÜM-SAT-11: ** confidence_score formülünü spec Bölüm 78A'ya ekle: confidence_score = clip(100 - exit_risk_score × 0.5, 0, 100).
- **ÇÖZÜM-SAT-12: ** SatDecision dataclass'a 18 eksik alanı ekle. evaluate() bunları doldur. Bölüm 77A JSON output şemasına tam uyum sağla.

---


# Denetim 3: Portföy Riski (VaR, Sektör/Faktör, Korelasyon, Risk Bütçesi)


## 3.1 Şartname Gereksinimleri (Bölüm 76.4, 80)


### Risk Parametreleri (Bölüm 76.4):


| Parametre | Değer | Kural |
| --- | --- | --- |
| SINGLE_TRADE_RISK_PCT | 0.01 | CALIBRATED mod — tek işlem max planlı zarar %1 |
| COLD_START_RISK_PCT | 0.005 | COLD_START mod — %0.5 |
| STRESS_RISK_BUDGET_PCT | 0.015 | Gap stres tavanı — tek işlem %1.5 |
| PORTFOLIO_STRESS_CAP_PCT | 0.08 | Tüm pozisyonlar eş zamanlı stres tavanı %8 |
| MAX_POSITION_WEIGHT | 0.07 (Core: 0.10) | Tek hisse max ağırlık |
| MAX_SECTOR_WEIGHT | 0.25 (max 4 hisse) | Tek GICS sektör max ağırlık |
| MAX_FACTOR_WEIGHT | 0.30 | Tek tematik/faktör tavanı |
| MAX_ACTIVE_POSITIONS | 12 | Eş zamanlı açık pozisyon üst sınırı |
| VAR_95_DAILY_LIMIT | 0.025 | Historical Simulation %2.5 (parametrik YASAK) |
| VAR_99_DAILY_LIMIT | 0.040 | Historical Simulation %4.0 + ES zorunlu |
| VAR_WINDOW_DAYS | 252 | Tarihsel pencere |
| CORR_REDUCE_THRESHOLD | > 0.75 | 60-gün korelasyon > 0.75 → boyut %50 kes |
| CORR_MERGE_THRESHOLD | > 0.90 | Yeni bağımsız pozisyon açılmaz |
| KELLY | KAPALI | İlk sürüm — sabit risk bütçesi |
| SLIPPAGE_MAX_MULT | 3.0 | Mutlak üst sınır |
| MIN_EDGE_SAFETY_MARGIN | 0.002 | P50 net getiri ≥ %0.2 |


### VaR Tetik Kuralı (Bölüm 76.4):


```
VaR_breach = (historical_VaR_95 > 0.025) OR (historical_VaR_99 > 0.040)
VaR_alpha = alpha percentile of 252-day empirical loss distribution
ES_alpha = mean(Loss | Loss >= VaR_alpha)
```


### Kill Switch Eşikleri (Bölüm 76.5, 80):


| Eşik | Değer |
| --- | --- |
| DAILY_LOSS_L1 (NORMAL→RESTRICTED) | -0.02 (-%2) |
| DAILY_LOSS_L2 (RESTRICTED→TRIGGERED) | -0.04 (-%4) |
| DAILY_LOSS_L3 (TRIGGERED→LATCHED) | -0.06 (-%6) |
| MAX_DRAWDOWN_L1 | -0.08 (-%8) |
| MAX_DRAWDOWN_L2 | -0.12 (-%12) |
| MAX_DRAWDOWN_L3 | -0.15 (-%15) |
| HYSTERESIS_BUFFER | 0.005 (RESTRICTED→NORMAL için Loss > -%1.5) |
| COOLDOWN_HOURS | 24 (LATCHED minimum) |
| KS_CHECK_INTERVAL_MIN | 30 (her 30 dk bir kontrol) |
| RECOVERING_MIN_DAYS | 5 iş günü |


## 3.2 Mevcut Uygulama Durumu

> **risk_engine.py SPECIFIED_NOT_IMPLEMENTED.** Aşağıdaki risk fonksiyonlarının HİÇBİRİ kodlanmamış:

| Fonksiyon | Durum | Beklenen |
| --- | --- | --- |
| VaR/ES Hesaplama | YOK | Historical Simulation 252-gün pencere |
| Kill Switch 5-durum | YOK | NORMAL/RESTRICTED/TRIGGERED/LATCHED/RECOVERING geçişleri |
| Sektör ağırlık kontrolü | YOK | MAX_SECTOR_WEIGHT 0.25 |
| Faktör ağırlık kontrolü | YOK | MAX_FACTOR_WEIGHT 0.30 |
| Korelasyon kontrolü | YOK | CORR_REDUCE > 0.75 → %50 kes; CORR_MERGE > 0.90 |
| Pozisyon ağırlık kontrolü | YOK | MAX_POSITION_WEIGHT 0.07 |
| Aktif pozisyon sayısı | YOK | MAX_ACTIVE_POSITIONS 12 |
| Gap_99 hesaplama | YOK | 252-gün en kötü %1 gece boşluğu |
| Q_planned hesaplama | YOK | Equity × risk_pct × Conf_Mult / ((Entry-Stop) + c_round_trip) |
| Q_gap hesaplama | YOK | Equity × 0.015 / ((Entry-Exit_stress) + c_round_trip) |
| Q_liq hesaplama | YOK | 0.05 × ADV_20_USD / Entry |
| Q_final = min(...) | YOK | Portföy limitleri ile birlikte |
| Stress test | YOK | 2008/2020/2022 benzeri şok senaryoları |
| PORTFOLIO_STRESS_CAP_PCT | YOK | %8 eş zamanlı stres tavanı |


> **Sonuç:** Risk motoru tamamen yok. AL Motoru Adım 1 (Kill Switch), 9 (stop), 10 (maliyet/gap), 11 (position sizing), 12 (VaR), 13 (nihai karar) çalışamaz. SAT Motoru'nda yalnızca LATCHED→EXIT hardcoded; diğer KS durumları kodda yok.

## 3.3 Tespit Edilen Boşluklar

- **GAP-RISK-01 (KRİTİK): ** risk_engine.py hiç yok. VaR/ES, Kill Switch, position sizing, gap stress, portföy limitleri — hiçbiri kodlanmamış. Sistem risk yönetimi olmadan çalışıyor.
- **GAP-RISK-02 (KRİTİK): ** Kill Switch 5-durum makinesi kodda yok. Sadece sell_engine.py L527'de LATCHED→EXIT hardcoded. NORMAL/RESTRICTED/TRIGGERED/RECOVERING geçişleri, hysteresis buffer, cooldown, 8 reset koşulu — hiçbiri yok.
- **GAP-RISK-03 (KRİTİK): ** VaR/ES hesaplama yok. Historical Simulation 252-gün pencere, VaR_95/VaR_99 percentile, ES (Expected Shortfall) — kodlanmamış. Parametrik VaR YASAK ama zaten hiç VaR yok.
- **GAP-RISK-04 (KRİTİK): ** Position sizing kodu yok. Q_planned, Q_gap, Q_liq, Q_final formülleri kodlanmamış. COLD_START/CALIBRATED risk_pct seçimi yok.
- **GAP-RISK-05 (ORTA): ** Sektör/faktör/korelasyon limit kontrolü yok. MAX_SECTOR_WEIGHT 0.25, MAX_FACTOR_WEIGHT 0.30, CORR_REDUCE > 0.75 — hiçbiri uygulanmıyor.
- **GAP-RISK-06 (ORTA): ** Gap_99 hesaplama yok. 252-gün gece boşluğu percentil hesaplanamıyor. Exit_stress = min(Stop_active, Entry × (1 - |Gap_99|)) çalışamaz.
- **GAP-RISK-07 (ORTA): ** STRESS_RISK_BUDGET_PCT ve PORTFOLIO_STRESS_CAP_PCT uygulanmıyor. Gap stres tavanı %1.5, eş zamanlı stres %8 — kontrol yok.
- **GAP-RISK-08 (DÜŞÜK): ** Kelly kapalı (spec ile uyumlu) ama 200+ OOS trade geçişi için altyapı da yok. backtest_engine.py olmadan Kelly açılamaz.

## 3.4 Çözüm Önerileri

- **ÇÖZÜM-RISK-01: ** risk_engine.py implemente et. Bölüm 82 modül #3, %100 test coverage gerektirir. İçinde: Kill Switch 5-durum, VaR/ES (Historical Simulation), position sizing, gap stress, portföy limitleri (sektör/faktör/korelasyon/pozisyon).
- **ÇÖZÜM-RISK-02: ** Kill Switch state machine için StateMachine sınıfı oluştur:
  class KillSwitch:
    states = {NORMAL, RESTRICTED, TRIGGERED, LATCHED, RECOVERING}
    def check_transition(self, daily_loss, max_dd, var_95, var_99):
      # Bölüm 80.1 transition table uygula
      # Hysteresis buffer 0.005
      # Priority: LATCHED > TRIGGERED > RESTRICTED
      # 8 reset koşulu (LATCHED→RECOVERING)
      # 5 iş günü + 2 check cycle (RECOVERING→NORMAL)
- **ÇÖZÜM-RISK-03: ** VaR/ES için:
  def compute_var_es(self, returns_window_252, alpha=0.95):
    losses = -returns_window_252
    var_alpha = np.percentile(losses, alpha × 100)
    es_alpha = np.mean(losses[losses >= var_alpha])
    return var_alpha, es_alpha
  def var_breach(self, var_95, var_99):
    return var_95 > 0.025 OR var_99 > 0.040
- **ÇÖZÜM-RISK-04: ** Position sizing için:
  def compute_q_final(self, equity, entry, stop_active, exit_stress, adv_20,     risk_pct, conf_mult, max_adv_participation, c_round_trip):
    q_planned = floor(equity × risk_pct × conf_mult / ((entry - stop_active) + c_round_trip))
    q_gap = floor(equity × 0.015 / ((entry - exit_stress) + c_round_trip))
    q_liq = floor(max_adv_participation × adv_20 / entry)
    q_port = self.compute_port_limit(symbol)  # sektör/faktör/korelasyon
    return min(q_planned, q_gap, q_liq, q_port)
- **ÇÖZÜM-RISK-05: ** Sektör/faktör/korelasyon limit kontrolü için:
  def check_sector_weight(self, symbol, sector, current_weights):
    sector_total = sum(w for s, w in current_weights.items() if get_sector(s) == sector)
    return sector_total + new_weight <= 0.25
  def check_correlation(self, symbol, portfolio_positions, corr_threshold=0.75):
    corr = compute_60day_corr(symbol, portfolio_positions)
    if corr > 0.90: return "MERGE"
    elif corr > 0.75: return "REDUCE_50"
    else: return "OK"
- **ÇÖZÜM-RISK-06: ** Gap_99 hesaplama:
  def compute_gap_99(self, overnight_gaps_252):
    # overnight_gaps: son 252 iş günü gece boşlukları (open_t / close_{t-1} - 1)
    return np.percentile(np.abs(overnight_gaps_252), 99)
- **ÇÖZÜM-RISK-07: ** Stress test için:
  def run_stress_test(self, portfolio, scenarios):
    # scenarios: 2008 (financial crisis), 2020 (COVID), 2022 (rate shock)
    for scenario in scenarios:
      stressed_pnl = apply_shock(portfolio, scenario)
      if stressed_pnl < -0.20:  # MaxDD > 20%
        return WARNING_STRESS_TEST_FAILED
      if sum(stressed_pnl) > 0.08:  # PORTFOLIO_STRESS_CAP
        return STRESS_CAP_BREACH
- **ÇÖZÜM-RISK-08: ** risk_engine.py için %100 test coverage (Bölüm 82 gereksinimi). tests/risk_engine/test_kill_switch_transitions.py, test_position_sizing.py, test_var_es.py, test_sector_limits.py, test_correlation.py oluştur.

---


# Denetim 4: Veri Güvenilirliği (PIT, Gecikme, Eksik Veri, Kaynak Çelişkileri)


## 4.1 Şartname Gereksinimleri (Bölüm 76.9, 76.12, 80A.4)


### PIT (Point-in-Time) Kuralları (Bölüm 76.9):


| Kural | Değer | Açıklama |
| --- | --- | --- |
| PIT_MANDATORY | true | Tüm backtest sorguları için zorunlu |
| PIT filter | available_at <= decision_time | Tek kanonik filtre alanı |
| Zorunlu alan 1 | asof_date | Verinin temsil ettiği tarih (örn. bilanço dönemi sonu) |
| Zorunlu alan 2 | available_at | Sistemin veriye eriştiği ilk zaman (yayın tarihi) |
| Zorunlu alan 3 | revision_no | Revizyon takibi |
| Zorunlu alan 4 | source | Kaynak |
| Zorunlu alan 5 | quality_status | VALID/DELAYED/STALE/MISSING/CONFLICT/INVALID |
| PIT ihlali | Test INVALID | Backtest geçersiz sayılır |
| Revize veri | Geçmişe taşınamaz | Revize finansal/makro veri geçmiş decision_time'a taşınamaz |


### quality_status Enum (6 durum):


```
VALID | DELAYED | STALE | MISSING | CONFLICT | INVALID
```


### Data Sanity Guard (Bölüm 80A.4):


Eksik bar, corporate action hatası, 24+ saat eski temel veri → pozisyon HOLD'a çekilir. Zorunlu satış YAPILMAZ. Hard Stop bile devre dışı. Audit: DATA_SANITY_GUARD_ACTIVATED. Gerekçe: Kötü veride zorunlu satış = olmayan fiyattan emir = Bölüm 74 İlke 3 + İlke 9 ihlali.


### Ajan Güvenliği (Bölüm 76.12):

- Harici veri kaynakları (haber, SEC/PDF, transkript, web, API, kullanıcı serbest metin) SADECE UNTRUSTED_DATA
- Hiçbir dış ifade KISIM VI kurallarını değiştiremez
- committee_approved, LIVE_EXECUTION_ALLOWED, BROKER_CONNECTED LLM metniyle açılamaz (RBAC/imzalı onay)
- Ajan çıktıları zorunlu JSON şemasına uymak zorunda (evidence[] boş → WAIT)
- API anahtarları/tokenlar audit log'a yazılamaz
- Şüpheli komut enjeksiyonu → SECURITY_PROMPT_INJECTION_ATTEMPT audit event

## 4.2 Mevcut Uygulama Durumu


PIT altyapısı yarı implemente edilmiş. pit_guard.py (EK-G.1) filtre helper var, ama pit_store.py (asıl veri deposu) YOK.


| Bileşen | Durum | Not |
| --- | --- | --- |
| pit_guard.py (EK-G.1) | EVET | filter_pit_records + extract_pit_series fonksiyonları |
| pit_store.py | YOK | SQLite/MSSQL PIT veri deposu — SPECIFIED_NOT_IMPLEMENTED |
| data_pipeline.py | YOK | Corporate action corrector — SPECIFIED_NOT_IMPLEMENTED |
| OHLCV girdi PIT kontrolü | YOK | md["close"], md["high"], md["atr14"] için available_at kontrolü yok |
| Wick/Spread PIT filtre | EVET | compute_wick_penetration_60d, compute_spread_avg içinde |
| quality_status kontrolü | EVET | Data Sanity Guard'da (L485-518) |
| asof_date alanı | YOK | Kodda kullanılmıyor |
| revision_no alanı | YOK | Kodda kullanılmıyor |
| Data Sanity Guard | KISMİ | quality_status + finite/positive kontrolü; available_at yok |
| UNTRUSTED_DATA izolasyonu | YOK | Ajan güvenliği kodlanmamış |
| RBAC imzalı onay | YOK | committee_approved plain boolean |
| Audit log immutability | YOK | audit_trail.py SPECIFIED_NOT_IMPLEMENTED |


## 4.3 Tespit Edilen Boşluklar

- **GAP-DATA-01 (KRİTİK): ** pit_store.py yok. SQLite/MSSQL PIT veri deposu, asof_date/available_at/revision_no stamp, corporate action corrector — hiçbiri kodlanmamış. pit_guard.py yalnızca filtre helper; filtrelenecek veri deposu yok.
- **GAP-DATA-02 (KRİTİK): ** OHLCV girdi PIT kontrolü yok. evaluate() md["close"], md["high"], md["atr14"] için available_at <= decision_time kontrolü yapmıyor. Yalnızca wick/spread lookback serilerinde PIT uygulanıyor. Future data leak riski.
- **GAP-DATA-03 (KRİTİK): ** audit_trail.py yok. Bölüm 74 İlke 9 (immutable audit) ihlal. decision_id, input_snapshot_hash, config_version persist edilmiyor. SatDecision veritabanına yazılmıyor. exit_reasons_log mutable JSON. INSERT OR REPLACE kullanılıyor (append-only değil).
- **GAP-DATA-04 (ORTA): ** asof_date ve revision_no alanları kodda kullanılmıyor. Bölüm 76.9 zorunlu alanlar ama EK-G kodunda yer almıyor. Revize veri takibi yapılamıyor.
- **GAP-DATA-05 (ORTA): ** Data Sanity Guard eksik. quality_status + finite/positive kontrolü var ama: (a) available_at kontrolü yok; (b) corrupted close (100→50) tespiti yok — VALID ama bozuk veri HARD_STOP_BREACHED → MKT EXIT üretebiliyor.
- **GAP-DATA-06 (ORTA): ** UNTRUSTED_DATA izolasyonu yok. Bölüm 76.12 ajan güvenliği kodlanmamış. Harici veri kaynakları UNTRUSTED_DATA olarak işaretlenmiyor. API anahtarları audit log'a yazılabilir.
- **GAP-DATA-07 (ORTA): ** RBAC imzalı onay yok. committee_approved, LIVE_EXECUTION_ALLOWED, BROKER_CONNECTED plain boolean olarak atanabiliyor. LLM metniyle açılabilir. Bölüm 76.12 ihlal.
- **GAP-DATA-08 (DÜŞÜK): ** SEC EDGAR PIT riski. A3 (DeepSeek) tespit etti: companyfacts API daha sonraki başvurulardan revize karşılaştırmalı rakamlar döndürüyor. acceptanceDateTime filtresi + accn deduplication gerekli. Kodda bu filtre yok.
- **GAP-DATA-09 (DÜŞÜK): ** FRED/ALFRED PIT riski. A3 tespit etti: FRED bugünün revize değerlerini döndürüyor. ALFRED (realtime_start/realtime_end veya vintage_dates) gerekli. Kodda ALFRED kullanılmıyor.
- **GAP-DATA-10 (DÜŞÜK): ** EOD mode graceful degradation kısmi. Bölüm 79B.4'e göre EOD + intraday yok → liquidity_confidence "UNKNOWN". Kod default "INFERRED" bırakıyor. CV-03 (A4-06, Qwen, Z-16) tarafından teyit edildi.

## 4.4 Çözüm Önerileri

- **ÇÖZÜM-DATA-01: ** pit_store.py implemente et. SQLite şeması:
  CREATE TABLE pit_data (
    id INTEGER PRIMARY KEY,
    symbol TEXT, asof_date DATE, available_at DATETIME,
    revision_no INT, source TEXT, quality_status TEXT,
    data_type TEXT,  -- ohlcv, fundamental, macro
    payload JSON,
    UNIQUE(symbol, asof_date, data_type, revision_no)
  )
  CREATE INDEX idx_pit ON pit_data(symbol, data_type, available_at)
- **ÇÖZÜM-DATA-02: ** evaluate() Data Sanity Guard'a available_at kontrolü ekle:
  if md.get("available_at") and md["available_at"] > now:
    return SatDecision(action="HOLD",
      reason_codes=["PIT_VIOLATION", "DATA_SANITY_GUARD_ACTIVATED"])
  # Ayrıca close/high/atr14 için available_at kontrolü
- **ÇÖZÜM-DATA-03: ** audit_trail.py implemente et. SQLite append-only:
  CREATE TABLE audit_trail (
    decision_id TEXT PRIMARY KEY,
    timestamp_utc DATETIME,
    input_snapshot_hash TEXT,
    config_version TEXT, weights_version TEXT, model_version TEXT,
    execution_mode TEXT, calibration_mode TEXT, kill_switch_state TEXT,
    reason_codes JSON, final_action TEXT,
    -- Bölüm 87.3 structured audit:
    reasons_top3 JSON, bear_case TEXT, conflicting_factors TEXT,
    user_override TEXT, invalidation_conditions TEXT
  )
  -- INSERT only, no UPDATE/DELETE
- **ÇÖZÜM-DATA-04: ** PositionState ve SatDecision'a asof_date, revision_no alanları ekle. pit_store'tan veri çekerken revision_no'yu takip et. Revize veri geldiğinde eski decision_time'a taşıma.
- **ÇÖZÜM-DATA-05: ** Data Sanity Guard'ı güçlendir:
  # Mevcut: quality_status, finite, positive
  # Ekle:
  if md["available_at"] > now: return HOLD  # PIT
  if md["close"] / md["prev_close"] > 2.0 or < 0.5:  # corrupted
    return HOLD  # 50%+ gap = data error
  if md["volume"] == 0: return HOLD  # zero volume
  if md["fundamental_age_hours"] > 24: return HOLD  # stale fundamental
- **ÇÖZÜM-DATA-06: ** UNTRUSTED_DATA wrapper oluştur:
  class UntrustedData:
    def __init__(self, source_type, content, source_url):
      self.source_type = source_type  # news, sec_pdf, transcript, web, api, user_text
      self.content = content
      self.source_url = source_url
      self.trusted = False  # default
    def validate_schema(self): ...
    def sanitize(self): ...  # SQL injection, prompt injection kontrol
- **ÇÖZÜM-DATA-07: ** RBAC imzalı onay mekanizması:
  class StaticLock:
    def __init__(self, name, value=False):
      self.name = name
      self._value = value
    def unlock(self, user_id, signature, reason):
      # RBAC check: user_id yetkili mi?
      # Digital signature verify
      # Audit log: user_id, timestamp, reason, signature
      self._value = True
    @property
    def value(self): return self._value
  LIVE_EXECUTION_ALLOWED = StaticLock("LIVE_EXECUTION_ALLOWED")
  committee_approved = StaticLock("committee_approved")
- **ÇÖZÜM-DATA-08: ** SEC EDGAR PIT filtresi:
  def fetch_sec_facts(symbol, decision_time):
    url = f"https://data.sec.gov/api/xbrl/companyfacts/CIK{cik}.json"
    data = requests.get(url, headers={"User-Agent": ...}).json()
    # PIT filter: yalnızca acceptanceDateTime <= decision_time
    facts = [f for f in data["facts"] if f["acceptanceDateTime"] <= decision_time]
    # accn deduplication: aynı accn'den en eski version
    seen_accn = set()
    pit_facts = []
    for f in sorted(facts, key=lambda x: x["acceptanceDateTime"]):
      if f["accn"] not in seen_accn:
        pit_facts.append(f)
        seen_accn.add(f["accn"])
- **ÇÖZÜM-DATA-09: ** FRED/ALFRED PIT filtresi:
  def fetch_fred_pit(series_id, decision_time):
    # ALFRED API kullan (FRED değil)
    url = f"https://api.stlouisfed.org/fred/series/observations"
    params = {
      "series_id": series_id,
      "realtime_start": "1900-01-01",
      "realtime_end": decision_time.strftime("%Y-%m-%d"),
      "api_key": FRED_API_KEY
    }
    # vintage_dates ile de yapılabilir
- **ÇÖZÜM-DATA-10: ** EOD mode liquidity_confidence düzelt:
  # compute_stop_buffer içinde:
  if data_mode == "EOD" and not intraday_data_available:
    liquidity_confidence = "UNKNOWN"  # "INFERRED" değil
    # Bölüm 79B.4 uyumu

---


# Denetim 5: Test ve Doğrulama (Şartname Testlerinin Uygulanması)


## 5.1 Şartname Gereksinimleri (Bölüm 81, 81A, 85)


### Walk-Forward Backtest (Bölüm 81):


| Parametre | Eşik | Kural |
| --- | --- | --- |
| Window | 9 ay IS / 3 ay OOS | Sliding windows, min 12 ay toplam OOS |
| One-shot split | YASAK | Tek train/test split kabul edilmez |
| Survivorship-free | ZORUNLU | Delisted/merged/bankrupt dahil, son fiyattan |
| Realistic fill | ZORUNLU | min(Open, Stop) - Slippage; commission + slippage |
| Sharpe | > 1.0 | t-stat > 2.0, 95% CI lower > 0.5 |
| Sortino | > 1.2 | ZORUNLU |
| MaxDD | ≤ 0.20 | Backtest (canlı -0.15) |
| Permutation p | < 0.05 | FDR Benjamini-Hochberg |
| Benchmark | SPY + Equal-Weight + Sector ETF | Hem net getiri hem Sortino geç |


### 4-lü Ablation (Bölüm 81A):


| Metrik | Eşik | Tür |
| --- | --- | --- |
| A→D Net Return/Trade | > 0 | ZORUNLU |
| PBO (D) | < 0.50 | ZORUNLU |
| DSR (D) | ≥ 0 | ZORUNLU |
| MaxDD iyileşmesi | ≥ %10 | ZORUNLU |
| TP Fill Rate (B, D) | ≥ %85 | ZORUNLU |
| Effective_RR (D) | ≥ 1.5 | ZORUNLU |
| Rejim kırılımları | Her rejimde A'yı geç | ZORUNLU (3 rejim altında) |
| Near-Miss Reversal | ≥ %15 iyileşme | TERCİH |
| Post-Stop Reversal | ≥ %10 iyileşme | TERCİH |
| Missed Upside | ≤ %5 | TERCİH |


### Regresyon Testi (Bölüm 81A.3):


100 rastgele decision_id örneği. ENABLE_ASYMMETRIC_TPSL=false modunda çalıştır. final_action, Q_final, stop_price, reason_codes, confidence_level alanları birebir eşleşmeli. Kabul: 100/100. Tek fark → başarısız. ENABLE_ASYMMETRIC_TPSL=true'ya geçiş izni verilmez.


### PaperTradingGate (Bölüm 85.1) — 6 Koşul:


| Koşul | Detay |
| --- | --- |
| 1. Kill Switch NORMAL | kill_switch_state == "NORMAL" |
| 2. Backtest passed | PF ≥ 1.25, PCR ≥ 0.60, MaxDD ≤ 0.20 (RISK_OFF + HIGH_VOLATILITY) |
| 3. Sinyal sayısı | 50 ≤ unique_signal_ids ≤ 100 AND ≥ 75 |
| 4. Ortalama kalite | avg_quality ≥ 0.70 (quality = clip(1 - Exit_Risk/200, 0, 1)) |
| 5. Audit bütünlüğü | audit_ok = True (append-only, PIT ihlali yok) |
| 6. Komite onayı | committee_approved = True (MANUEL) |


### Bölüm 81A.2'de Listelenen 20 Zorunlu Birim Testi:


| # | Test Adı | Kapsam |
| --- | --- | --- |
| 1 | test_asymmetric_tpsl_disabled_preserves_v621_outputs | Geriye dönük uyum |
| 2 | test_cold_start_disables_asymmetric | Cold Start lock |
| 3 | test_phase1_core_only_disables_asymmetric | Phase 1 lock |
| 4 | test_eod_fallback_disables_wick_spread | Graceful degradation |
| 5 | test_front_run_tp_executed_lock_once | TP front-run lock |
| 6 | test_lot_shrinks_with_widening_stop_buffer | Double-penalty ban |
| 7 | test_single_trade_risk_pct_preserved | Double-penalty ban |
| 8 | test_no_double_penalty_crowding_risk | Double-penalty ban |
| 9 | test_pit_no_lookahead_wick_penetration | PIT leakage |
| 10 | test_pit_no_lookahead_spread_avg | PIT leakage |
| 11 | test_stop_monotonicity_with_struct | Monotonicity |
| 12 | test_stop_structural_break_wait | Structural integrity |
| 13 | test_min_edge_safety_margin_asymmetric | Post-cost edge |
| 14 | test_effective_rr_insufficient | R/R gate |
| 15 | test_intraday_collar_breach_triggers_exit_after_2 | Intraday breaker |
| 16 | test_intraday_collar_disabled_in_eod | Graceful degradation |
| 17 | test_sl_exit_uses_mkt_not_twap_vwap | Execution restriction |
| 18 | test_low_liquidity_triggers_trim_50 | TP front-run liquidity |
| 19 | test_crowding_score_alone_no_exit | Banned item |
| 20 | test_regression_v621_decision_id_stable | Regression |


## 5.2 Mevcut Uygulama Durumu (EK-G.5)


EK-G.5 tests/test_sat_v621.py 31 test içeriyor (spec'in 20 zorunlu testinden 11 fazla). Ancak kritik eksikler var:


| # | Test | Durum | Not |
| --- | --- | --- | --- |
| 1. test_asymmetric_tpsl_disabled_preserves_v621_outputs | EVET | — |
| 2. test_cold_start_disables_asymmetric | EVET | — |
| 3. test_phase1_core_only_disables_asymmetric | EVET | — |
| 4. test_eod_fallback_disables_wick_spread | EVET | — |
| 5. test_front_run_tp_executed_lock_once | EVET | — |
| 6. test_lot_shrinks_with_widening_stop_buffer | EVET | — |
| 7. test_single_trade_risk_pct_preserved | EVET | — |
| 8. test_no_double_penalty_crowding_risk | EVET | — |
| 9. test_pit_no_lookahead_wick_penetration | EVET | — |
| 10. test_pit_no_lookahead_spread_avg | EVET | — |
| 11. test_stop_monotonicity_with_struct | EVET | — |
| 12. test_stop_structural_break_wait | EVET | — |
| 13. test_min_edge_safety_margin_asymmetric | YOK | KRİTİK EKSİK — spec'te var, kodda yok |
| 14. test_effective_rr_insufficient | EVET | — |
| 15. test_intraday_collar_breach_triggers_exit_after_2 | EVET | — |
| 16. test_intraday_collar_disabled_in_eod | EVET | — |
| 17. test_sl_exit_uses_mkt_not_twap_vwap | EVET | — |
| 18. test_low_liquidity_triggers_trim_50 | EVET | — |
| 19. test_crowding_score_alone_no_exit | EVET | — |
| 20. test_regression_v621_decision_id_stable | EVET | Ancak 4 girdi hash'liyor, 5 çıktı alanı doğrulanmıyor |


### Walk-Forward Backtest Durumu:

> **backtest_engine.py SPECIFIED_NOT_IMPLEMENTED.** Walk-forward backtest HİÇ çalıştırılmadı. Sharpe/Sortino/MaxDD/permutation p hesaplanmadı. 9 IS / 3 OOS sliding window uygulanmadı. Survivorship-free universe kurulmadı. Realistic fill simulation yok.

### 4-lü Ablation Durumu:

> 4-lü ablation (A/B/C/D konfigürasyon) HİÇ çalıştırılmadı. PBO (Lopez de Prado CSCV) hesaplanmadı. DSR (Deflated Sharpe Ratio) hesaplanmadı. Net Return/Trade, TP Fill Rate, Near-Miss Reversal, Post-Stop Reversal metrikleri yok. ENABLE_ASYMMETRIC_TPSL=true'ya geçiş izni VERİLEMEZ.

### 100/100 Regression Test Durumu:

> 100 rastgele decision_id örneği ile regression test YAPILMADI. Mevcut test_regression_v621_decision_id_stable yalnızca 4 girdi hash'liyor (position_id, close, atr14, regime). Bölüm 81A.3'ün gerektirdiği 5 çıktı alanı (final_action, Q_final, stop_price, reason_codes, confidence_level) doğrulanmıyor. False positive riski: test geçse bile çıktı alanları değişebilir.

### PaperTradingGate Durumu:

> gates.py (EK-G.4b) PaperTradingGate implemente edilmiş. 6 koşul kontrol ediliyor. ANCAK in-memory only — process restart'ında sinyal sayacı 0'a düşüyor. 75 sinyal biriktirilse bile restart'ta kayboluyor. can_unlock_live her zaman "0/75" dönüyor. Kalıcı SQLite persistans yok.

## 5.3 Tespit Edilen Boşluklar

- **GAP-TEST-01 (KRİTİK): ** test_min_edge_safety_margin_asymmetric EKSİK. Spec Bölüm 81A.2'de listeli ama EK-G.5'te yok. ASYMMETRIC_EDGE_INSUFFICIENT WAIT kodda yok (GAP-SAT-03 ile bağlantılı).
- **GAP-TEST-02 (KRİTİK): ** 100/100 regression test eksik. Mevcut test yalnızca 4 girdi hash'liyor. 5 çıktı alanı (final_action, Q_final, stop_price, reason_codes, confidence_level) doğrulanmıyor. Bölüm 81A.3 ihlal. ENABLE_ASYMMETRIC_TPSL açılamaz.
- **GAP-TEST-03 (KRİTİK): ** Walk-forward backtest YOK. backtest_engine.py SPECIFIED_NOT_IMPLEMENTED. Sharpe > 1.0, Sortino > 1.2, MaxDD ≤ 0.20, permutation p < 0.05 — hiçbiri hesaplanmadı. PaperTradingGate koşul #2 (backtest_passed) sağlanamıyor.
- **GAP-TEST-04 (KRİTİK): ** 4-lü ablation YOK. A/B/C/D konfigürasyon çalıştırılmadı. PBO < 0.50, DSR ≥ 0, Net Return > 0, MaxDD ≥ %10 iyileşme — hiçbiri hesaplanmadı. ENABLE_ASYMMETRIC_TPSL açılamaz.
- **GAP-TEST-05 (ORTA): ** BASE_CFG yalnızca 2 rejim tanımlı. EK-G.5 BASE_CFG["sat"]["regime_params"] yalnızca RISK_ON ve RISK_OFF içeriyor. NEUTRAL, TRANSITION, HIGH_VOLATILITY, CRISIS_STRESS yok. 4 rejim test edilemiyor.
- **GAP-TEST-06 (ORTA): ** PaperTradingGate in-memory only. SQLite persistans yok. Process restart'ında sinyal sayacı sıfırlanıyor. can_unlock_live hiçbir zaman True dönemez (restart sonrası).
- **GAP-TEST-07 (ORTA): ** Test coverage eşikleri karşılanmıyor. Bölüm 82 gereksinimleri: risk_engine.py %100, audit_trail.py ≥%90, pit_store.py ≥%90, portfolio_state_store.py %100, sell_engine.py ≥%90. A4 (Claude) ölçümü: sell_engine %69, portfolio_state_store %88, pit_guard %46. Hiçbiri eşik karşılamıyor.
- **GAP-TEST-08 (DÜŞÜK): ** Test envanteri tutarsız. Bölüm 85.1 4 test diyor, Bölüm 81A.2 20 test diyor, EK-G header "24+" diyor, A4 sayımı 31. Tek kanonik kaynak yok.

## 5.4 Çözüm Önerileri

- **ÇÖZÜM-TEST-01: ** test_min_edge_safety_margin_asymmetric testini EK-G.5'e ekle:
  def test_min_edge_safety_margin_asymmetric():
    # P50_net < 0.002 → WAIT("ASYMMETRIC_EDGE_INSUFFICIENT")
    cfg = BASE_CFG.copy()
    cfg["feature_flags"]["ENABLE_ASYMMETRIC_TPSL"] = True
    cfg["calibration_mode"] = "CALIBRATED"
    md = _make_market_data(target_price=100.1)  # düşük target
    d = engine.evaluate(pos, md, "NORMAL", now)
    assert d.action == "WAIT"
    assert "ASYMMETRIC_EDGE_INSUFFICIENT" in d.reason_codes
Ayrıca evaluate()'da bu WAIT dalını implemente et (GAP-SAT-03).
- **ÇÖZÜM-TEST-02: ** 100/100 regression test düzelt:
  def test_regression_v621_decision_id_stable():
    samples = load_100_random_decision_ids_from_master_doc()
    for sample in samples:
      # 5 çıktı alanını karşılaştır (sadece hash değil)
      d = engine.evaluate(sample.pos, sample.md, sample.ks, sample.now)
      assert d.action == sample.expected_action
      assert d.sell_quantity == sample.expected_q_final
      assert d.new_stop == sample.expected_stop_price
      assert d.reason_codes == sample.expected_reason_codes
      assert d.confidence_score == sample.expected_confidence
    # 100/100 pass zorunlu
- **ÇÖZÜM-TEST-03: ** backtest_engine.py implemente et. Walk-forward 9 IS / 3 OOS sliding window. Survivorship-free universe (delisted/merged/bankrupt dahil). Realistic fill (min(Open, Stop) - Slippage). Commission + slippage. FDR permutation test. Sharpe/Sortino/MaxDD hesapla. SPY + Equal-Weight + Sector ETF benchmark karşılaştırması.
- **ÇÖZÜM-TEST-04: ** 4-lü ablation çalıştır. A (Base), B (TP front-run only), C (Dynamic SL only), D (Full Asymmetric). Her konfigürasyon için: Net Return/Trade, TP Fill Rate, Near-Miss Reversal, Post-Stop Reversal, Missed Upside, MaxDD, Sharpe, Sortino, Effective_RR, PBO, DSR hesapla. 15 metrik. Kabul matrisi: 7 ZORUNLU + 3 TERCİH.
- **ÇÖZÜM-TEST-05: ** BASE_CFG'ye 4 eksik rejim ekle:
  regime_params:
    NEUTRAL: {atr_mult_M: 3.0, alpha: 0.60, trim_25: 1.5, ...}
    TRANSITION: {atr_mult_M: 3.0, alpha: 0.60, ...}
    HIGH_VOLATILITY: {atr_mult_M: 3.5, alpha: 0.55, ...}
    CRISIS_STRESS: {atr_mult_M: 4.0, alpha: 0.50, ...}
Her rejim için ayrı test yaz.
- **ÇÖZÜM-TEST-06: ** PaperTradingGate'i SQLite'a persist et:
  class PaperTradingGate:
    def __init__(self, db_path="paper_gate.db"):
      self.conn = sqlite3.connect(db_path)
      self.conn.execute("""
        CREATE TABLE IF NOT EXISTS paper_signals (
          signal_id TEXT PRIMARY KEY,
          quality REAL,
          timestamp DATETIME
        )
      """)
    def record_signal(self, signal_id, quality):
      self.conn.execute("INSERT OR IGNORE INTO paper_signals VALUES (?,?,?)",
        (signal_id, quality, datetime.now()))
    def can_unlock_live(self, ks_state):
      cur = self.conn.execute("SELECT COUNT(*), AVG(quality) FROM paper_signals")
      count, avg_q = cur.fetchone()
- **ÇÖZÜM-TEST-07: ** Test coverage eşiklerini karşıla: sell_engine.py %69 → %90, portfolio_state_store.py %88 → %100, pit_guard.py %46 → %90. risk_engine.py %100 (yeni). audit_trail.py %90 (yeni). pit_store.py %90 (yeni). Her modül için ek testler yaz.
- **ÇÖZÜM-TEST-08: ** Test envanterini tek kanonik kaynakta topla. Bölüm 85.1'deki "4 test" ifadesini "20+ test (Bölüm 81A.2'ye bakın)" olarak güncelle. EK-G header'daki "24+" ifadesini gerçek sayı ile değiştir (31).

---


# Denetim 6: Gerçek Kod Uyumu (Doküman vs GitHub Uygulaması)


## 6.1 Modül Statüsü Çelişkisi


**EK-E.3.2 ile Bölüm 82 + EK-G arasında çelişki var:**


| Modül | EK-E.3.2 Statü | EK-G Kod | Durum |
| --- | --- | --- | --- |
| audit_trail.py | SPECIFIED_NOT_IMPLEMENTED | YOK (EK-G'de değil) | TUTARLI |
| pit_store.py | SPECIFIED_NOT_IMPLEMENTED | YOK (yalnızca pit_guard.py var) | TUTARLI |
| risk_engine.py | SPECIFIED_NOT_IMPLEMENTED | YOK | TUTARLI |
| scoring_engine.py | SPECIFIED_NOT_IMPLEMENTED | YOK | TUTARLI |
| backtest_engine.py | SPECIFIED_NOT_IMPLEMENTED | YOK | TUTARLI |
| forecast_engine.py | SPECIFIED_NOT_IMPLEMENTED | YOK | TUTARLI |
| execution_adapter.py | SPECIFIED_NOT_IMPLEMENTED | YOK | TUTARLI |
| portfolio_state_store.py | SPECIFIED_NOT_IMPLEMENTED | EVET (EK-G.2) | ÇELİŞKİ |
| sell_engine.py | SPECIFIED_NOT_IMPLEMENTED | EVET (EK-G.3) | ÇELİŞKİ |
| rotation_engine.py | IMPLEMENTED | EVET (EK-G.4a) | TUTARLI |
| gates.py | IMPLEMENTED | EVET (EK-G.4b) | TUTARLI |
| pipeline.py | IMPLEMENTED | EVET (EK-G.4c) | TUTARLI |
| tests/test_sat_v621.py | IMPLEMENTED | EVET (EK-G.5) | TUTARLI |


**Çelişki:** EK-E.3.2 portfolio_state_store.py ve sell_engine.py'yi SPECIFIED_NOT_IMPLEMENTED diyor, ama Bölüm 82 v6.2.1 notu (satır 5678) ve EK-G header (satır 6859-6872) tam kaynak kod sunulduğunu açıkça belirtiyor. EK-E.3.2 v6.2 baseline için güncel değil; v6.2.1 REV-B kod drop'u ile supersede oldu. Gerçek statü: SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED.


## 6.2 PositionState Şema Çelişkisi


**Bölüm 80A.1 şema vs EK-G.2 PositionState dataclass:**


| Spec Alanı | Kod Alanı | Durum |
| --- | --- | --- |
| Spec: 27+ alan (8 REV-A †) | EK-G.2: 24 alan | Eksik: 12+ alan |
| avg_entry_price | entry_price | İsim farkı |
| entry_date | entry_time | İsim farkı |
| highest_price_since_entry | highest_high_since_entry | İsim farkı |
| current_stop_level | current_stop | İsim farkı |
| initial_stop_level | initial_stop | İsim farkı |
| current_status | status | İsim farkı |
| last_action_date | YOK | Eksik |
| cooldown_type | YOK | Eksik |
| entry_decision_id | YOK | Eksik |
| config_version_at_entry | YOK | Eksik |
| weights_version_at_entry | YOK | Eksik |
| sat_weight_set_id | YOK | Eksik |
| r_max_current | YOK | Eksik |
| r_t_current | YOK | Eksik |
| unrealized_pnl_usd | YOK (realized_pnl var) | Eksik |
| cost_basis_usd | YOK | Eksik |
| last_audit_decision_id | YOK | Eksik |
| lowest_price_since_entry | YOK | Eksik (Phase 2 short için) |
| YOK | intraday_breach_timestamps | Spec'te yok (ekstra) |


**Bölüm 80A.6 yorum "15 kolon" diyor ama kod 24 kolon. Yorum stale.**


## 6.3 SatDecision Şema Çelişkisi


Bölüm 77A JSON output şeması (satır 4148-4201) 23+ alan tanımlıyor. EK-G.3 SatDecision dataclass 23 alan içeriyor ama 18 spec alanı KAÇIRIYOR:

- position_status
- avg_entry_cost
- current_quantity
- initial_quantity
- unrealized_pnl_pct
- drawdown_from_peak_pct
- r_max
- sat_atr_multiplier_M
- sat_profit_floor_alpha
- profit_floor_price
- chandelier_exit_long
- current_stop_level
- remaining_upside_potential_pct
- decision_rationale[]
- confidence_level
- invalidation_conditions
- next_evaluation_trigger
- cooldown_state{}
- capital_rotation_candidate{}

## 6.4 Audit Trail Çelişkisi


Bölüm 77A Adım 10 ve EK-F sat.audit_trail_sat.REQUIRED_FIELDS 33 zorunlu alan tanımlıyor. EK-G.4c pipeline.py apply_execution yalnızca 5 alan persist ediyor:


| Audit Alanı | Persist Ediliyor mu? | Not |
| --- | --- | --- |
| timestamp | EVET | Zorunlu |
| action | EVET | Zorunlu |
| sell_qty | EVET | Zorunlu |
| exec_price | EVET | Zorunlu |
| reasons | EVET | Zorunlu |
| decision_id | YOK | Zorunlu — eksik |
| input_snapshot_hash | YOK | Zorunlu — eksik |
| config_version | YOK | Zorunlu — eksik |
| weight_set_id | YOK | Zorunlu — eksik |
| model_version | YOK | Zorunlu — eksik |
| execution_mode | YOK | Zorunlu — eksik |
| calibration_mode | YOK | Zorunlu — eksik |
| kill_switch_state | YOK | Zorunlu — eksik |
| market_regime | YOK | Zorunlu — eksik |
| exit_risk_score | YOK | Zorunlu — eksik |
| confidence_score | YOK | Zorunlu — eksik |
| sat_subscores | YOK | Zorunlu — eksik |
| profit_floor_state | YOK | Zorunlu — eksik |
| chandelier_exit_state | YOK | Zorunlu — eksik |
| cooldown_state | YOK | Zorunlu — eksik |
| final_action | YOK | Zorunlu — eksik |
| sell_percentage | YOK | Zorunlu — eksik |
| invalidation_conditions | YOK | Zorunlu — eksik |
| next_evaluation_trigger | YOK | Zorunlu — eksik |
| capital_rotation_candidate | YOK | Zorunlu — eksik |
| asymmetric_tpsl_active | YOK | Zorunlu — eksik |
| front_run_tp_executed | YOK | Zorunlu — eksik |
| liquidity_confidence_level | YOK | Zorunlu — eksik |
| stop_buffer_applied | YOK | Zorunlu — eksik |
| tp_front_run_offset | YOK | Zorunlu — eksik |
| effective_rr_net | YOK | Zorunlu — eksik |
| recommended_order_type | YOK | Zorunlu — eksik |
| intraday_breach_count | YOK | Zorunlu — eksik |
| risk_pct_applied | YOK | Zorunlu — eksik |
| single_trade_risk_pct_preserved | YOK | Zorunlu — eksik |


> **Sonuç:** 33 zorunlu alanın yalnızca 5'i persist ediliyor. 28 alan eksik. Bölüm 74 İlke 9 (immutable audit trail) ihlal. Geçmiş kararlar retroaktif değiştirilebilir.

## 6.5 Hardcoded Magic Numbers


**EK-G.3 sell_engine.py'de thresholds.yaml'da tanımlı olmayan hardcoded değerler:**


| Değer | Konum | Fonksiyon | Durum |
| --- | --- | --- | --- |
| crowding_score × 10.0 | L389 | compute_volume_inst_score | EK-F sat.volume_inst'te tanımsız |
| close × 0.999 cap | L670 | stop_struct_val cap | Spec'te yok |
| entry × 1.15 default target | L731 | target_price fallback | Spec'te yok |
| 0.015 default median_spread | L740 | median_spread_20d fallback | Spec'te yok |
| 50,000,000 default adv_20 | L741 | adv_20 fallback | Spec'te $20M min var |
| 100 - exit_risk × 0.5 | L801 | confidence_score formülü | Spec'te tanımsız |
| clip(1 - exit_risk/200, 0, 1) | pipeline L70 | gate quality formülü | Bölüm 85.1'de tanımlı ama kod doğru mu? |


## 6.6 EARNINGS_GAP_ALARM_5 Spec Dışı Kod


EK-G.3 evaluate() L724'te Earnings Gap ≤ -5% için TRIM_50 eklenmiş (reason: EARNINGS_GAP_ALARM_5). Ancak Bölüm 76.8 yalnızca -10% EXIT'i tanımlıyor. -5% TRIM_50 spec'te yok. Kod spec'i aşıyor.


**Çözüm:** 


Ya (a) spec Bölüm 76.8'e -5% TRIM_50 dalını ekle (ara kademeli çıkış mantıklı), ya da (b) koddan kaldır. Öneri: (a) — spec'e ekle.


## 6.7 PYRAMID_CANDIDATE Spec Dışı Etiket


EK-G.4c pipeline.py PortfolioCoordinator.resolve_action PYRAMID_CANDIDATE etiketi üretiyor (SAT HOLD + AL BUY_CANDIDATE + below max_weight). Ancak bu etiket Bölüm 77 karar matrisinde TANIMSIZ. Kod spec'i aşıyor. A4-11 ve Z-12 tarafından teyit edildi.


**Çözüm:** 


Ya (a) Bölüm 77 matrisine PYRAMID_CANDIDATE ekle, ya da (b) koddan kaldır. Öneri: (a) — pyramid mantığı mantıklı (mevcut pozisyona ekleme), spec'e ekle.


## 6.8 front_run_tp_executed Lock Timing


EK-G.3 evaluate() L750 front_run_tp_executed=True'i apply_execution'dan ÖNCE set ediyor. Bu DOĞRU — spec Bölüm 79B.1 ile uyumlu. Lock pozisyon kapanana kadar kalıcı; yeni pozisyon default False başlıyor. test_front_run_tp_executed_lock_once doğruluyor.


**Sonuç: Bu konuda spec-kod uyumlu.**


## 6.9 PaperTradingGate In-Memory Sorunu


EK-G.4b gates.py PaperTradingGate purely in-memory (Python set + list). SQLite/JSON/DB persistans yok. Process restart'ında tüm birikmiş sinyaller kayboluyor. can_unlock_live her zaman "0/75" dönüyor (restart sonrası). Spec Bölüm 85.1 explicitly "persisted" demiyor ama operasyonel implications ağır. A4-09 ve Z-08 tarafından teyit edildi.


**Çözüm:** 


PaperTradingGate'i SQLite'a persist et. paper_gate.db tablosu: signal_id (PK), quality, timestamp. restart'ta yükle. committee_approved, backtest_passed, audit_ok flag'leri de persist et.


## 6.10 Çözüm Önerileri Özeti

- **ÇÖZÜM-KOD-01: ** EK-E.3.2'yi güncelle. portfolio_state_store.py ve sell_engine.py IMPLEMENTED (EK-G'de tam kaynak var) olarak işaretle. Gerçek statü: SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED.
- **ÇÖZÜM-KOD-02: ** PositionState dataclass'a 12 eksik spec alanını ekle: last_action_date, cooldown_type, entry_decision_id, config_version_at_entry, weights_version_at_entry, sat_weight_set_id, r_max_current, r_t_current, unrealized_pnl_usd, cost_basis_usd, last_audit_decision_id, lowest_price_since_entry. İsimleri spec ile senkronize et (avg_entry_price, entry_date, vb.).
- **ÇÖZÜM-KOD-03: ** SatDecision dataclass'a 18 eksik spec alanını ekle. evaluate() bunları doldur. Bölüm 77A JSON output şemasına tam uyum.
- **ÇÖZÜM-KOD-04: ** audit_trail.py implemente et. 33 zorunlu alanın tamamını persist et. SQLite append-only tablo. INSERT OR REPLACE → INSERT. exit_reasons_log immutable yap. SatDecision'ı da ayrı tabloya yaz.
- **ÇÖZÜM-KOD-05: ** Hardcoded magic number'ları EK-F thresholds.yaml'a taşı: CROWDING_CONTRIB_WEIGHT: 10.0, STOP_STRUCT_MAX_CLOSE_RATIO: 0.999, DEFAULT_TARGET_MULT: 1.15, DEFAULT_MEDIAN_SPREAD: 0.015, DEFAULT_ADV_20: 50000000, CONFIDENCE_SCORE_FORMULA: "100 - exit_risk × 0.5".
- **ÇÖZÜM-KOD-06: ** EARNINGS_GAP_ALARM_5 TRIM_50'yi spec Bölüm 76.8'e ekle: EARNINGS_GAP_ALARM_PCT: 0.05 → TRIM_50; EARNINGS_GAP_REDUCE_PCT: 0.10 → EXIT. Spec'te zaten EARNINGS_GAP_ALARM_PCT: 0.05 var ama aksiyonu tanımlı değil.
- **ÇÖZÜM-KOD-07: ** PYRAMID_CANDIDATE'i Bölüm 77 karar matrisine ekle: SAT HOLD + AL BUY_CANDIDATE + current_weight < max_weight → PYRAMID_CANDIDATE (mevcut pozisyona ekleme, max_weight limiti içinde).
- **ÇÖZÜM-KOD-08: ** PaperTradingGate'i SQLite'a persist et (ÇÖZÜM-TEST-06'ya bakın).
- **ÇÖZÜM-KOD-09: ** Bölüm 80A.6 yorumunu güncelle: "15 kolon" → "24 kolon" (gerçek şema).
- **ÇÖZÜM-KOD-10: ** Spec-Kod uyum tablosu oluştur. Her Bölüm için: spec gereksinim, kod konumu, uyum durumu (EVET/KISMİ/YOK), gap referansı. Düzenli güncelle.

---


# Özet: 6 Denetim Başlığı Bulgular Matrisi


| Denetim | Spec Gereksinim | Mevcut Durum | Gap Sayısı | Çözüm |
| --- | --- | --- | --- | --- |
| 1. AL Motoru | 14 adım | 10/14 YOK | 5 KRİTİK modül eksik | scoring/forecast/risk/audit/pit_store implemente et |
| 2. SAT Motoru | 10 adım | 7/10 EVET, 3 KISMİ | 12 gap (3 KRİTİK) | KS override + hysteresis + ASYM_EDGE + DISABLED düzelt |
| 3. Portföy Riski | VaR/KS/limitler | 0% — risk_engine.py YOK | 8 gap (4 KRİTİK) | risk_engine.py implemente et (%100 coverage) |
| 4. Veri Güvenilirliği | PIT/Sanity/RBAC | 30% — pit_guard var, pit_store YOK | 10 gap (3 KRİTİK) | pit_store + audit_trail + RBAC + PIT kontrolü |
| 5. Test/Doğrulama | 20 test + ablation + regression | 19/20 test EVET, ablation YOK | 8 gap (4 KRİTİK) | Eksik test ekle + backtest + ablation çalıştır |
| 6. Kod Uyumu | Spec vs EK-G | 5 çelişki + 28 eksik audit alan | 10 gap | Şema senkronize et + magic number'ları taşı |


### Toplam Gap Sayısı:


```
AL Motoru: 9 gap (5 KRİTİK)
SAT Motoru: 12 gap (3 KRİTİK)
Portföy Riski: 8 gap (4 KRİTİK)
Veri Güvenilirliği: 10 gap (3 KRİTİK)
Test/Doğrulama: 8 gap (4 KRİTİK)
Kod Uyumu: 10 gap

TOPLAM: 57 gap (19 KRİTİK)
```


### Öncelikli Düzeltme Yol Haritası:

- **P0 — KRİTİK (canlı sistem açılmadan önce): ** 19 KRİTİK gap. 7 altyapı modülü implemente et (audit_trail, pit_store, risk_engine, scoring_engine, backtest_engine, forecast_engine, execution_adapter). SAT'ta 3 kritik gap düzelt (KS override, ASYM_EDGE, DISABLED).
- **P1 — YÜKSEK (canlı sistem açılmadan önce): ** Walk-forward backtest çalıştır. 4-lü ablation çalıştır. 100/100 regression test düzelt. PaperTradingGate SQLite'a persist et. Test coverage eşiklerini karşıla.
- **P2 — ORTA (sonraki iterasyon): ** ±3 histerezis bandı. OHLCV PIT kontrolü. PositionState 12 eksik alan. SatDecision 18 eksik alan. 28 eksik audit alanı. Magic number'ları EK-F'e taşı.
- **P3 — DÜŞÜK (doküman cleanup): ** Spec-Kod isim senkronizasyonu. EK-E.3.2 güncelle. Bölüm 80A.6 yorum güncelle. EARNINGS_GAP_ALARM_5 spec'e ekle. PYRAMID_CANDIDATE spec'e ekle. Markdown rendering düzelt.

> **Nihai Karar:** Sistem mevcut halde IMPLEMENTED_TESTED statüsüne ulaşmamıştır. LIVE_EXECUTION_ALLOWED açılmamalıdır. 19 KRİTİK gap kapatılana kadar sistem yalnızca PAPER simülasyon modunda araştırma için kullanılabilir.

---

<div align="center">


*ARFEZ AI v6.2.1 — 6 Denetim Başlığı Raporu | 07 Aralık 2026 | GİZLİ*


</div>
