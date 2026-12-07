
---

<div align="center">

# ARFEZ AI v6.2.1

# 6 DENETİM BAŞLIĞI — v2 DÜZELTİLMİŞ

## Kapsamlı Denetim ve Çözüm Raporu

</div>

---

| Meta | Değer |
|---|---|
| **Rapor Tarihi** | 07 Aralık 2026 |
| **Rapor Sürümü** | AUDIT-6TOPIC-2026-12-07-v2.0 (DÜZELTİLMİŞ) |
| **Şartname Sürümü** | ARFEZ_AI_v6.2.1-REV-B |
| **Kaynak** | KISIM VI (Bölüm 74–87) + EK-F/G/H |
| **Denetim Kapsamı** | 6 başlık + revizyon düzeltmeleri + 8 ek denetim maddesi |
| **Kanıt Profili** | S1 (Doküman) + S2 (Statik kod — şartnameye gömülü EK-G prototipi) |
| **GitHub Uygulama Doğrulaması** | YAPILMADI — EK-G prototip kodu gerçek uygulamada doğrulanmadı |
| **Sınıflandırma** | GİZLİ — ARFEZ proje ekibi |



# Revizyon Notu (v1 → v2)


Bu rapor, önceki sürümün (v1) çapraz denetimi sonrası düzeltilmiştir. Aşağıdaki hatalar tespit edilmiş ve v2'de giderilmiştir:


| # | Konu | v1 Hatası | v2 Düzeltmesi |
| --- | --- | --- | --- |
| 1 | EARNINGS_GAP_ALARM_5 | v1: "şartname dışı" dedi | v2: Bölüm 76.8'de %5 > gap → %50 küçültme tanımlı; kod spec'e UYUMLU. GAP-SAT-10 kaldırıldı. |
| 2 | ASYMMETRIC_EDGE_INSUFFICIENT | v1: SAT açığı olarak işaretledi | v2: Bölüm 79B.2'de AL GİRİŞ kapısı olarak tanımlı. SAT'tan AL'ye taşındı (GAP-AL-10). |
| 3 | EK-G = GitHub uygulaması | v1: "sistem SAT tarafında çalışıyor" dedi | v2: EK-G şartnameye gömülü prototip; GitHub deposunda .py dosyası YOK. Statü: SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED. |
| 4 | SAT durum tablosu sayımı | v1: 7/10 EVET, 3 KISMİ | v2: 5 EVET, 5 KISMİ (yeniden sayım). |
| 5 | Audit REQUIRED_FIELDS sayısı | v1: 33 alan | v2: 34 alan (EK-F satır 6766-6799 yeniden sayım). |
| 6 | SatDecision eksik alan sayısı | v1: 18 alan | v2: 19 alan (Bölüm 77A JSON şeması satır 4148-4200). |
| 7 | KRİTİK gap sayısı | v1: 19 KRİTİK | v2: 17 KRİTİK (gerçek sayım: AL 5 + SAT 1 + RISK 4 + DATA 3 + TEST 4 + KOD 0). |
| 8 | Çözüm kodları | v1: Stress test, SEC PIT, StaticLock, Gap_99 hatalı | v2: Tüm çözüm kodları revize edildi (bkz. Ek A). |
| 9 | Eksik denetimler | v1: 8 kritik denetim maddesi eksik | v2: 8 yeni denetim maddesi eklendi (Bölüm 7). |
| 10 | Test kanıtı ayrımı | v1: coverage oranları doğrulanmış gibi sunuldu | v2: 4 aşamalı test kanıtı ayrımı eklendi (Bölüm 8). |


---


# Yönetici Özeti


Bu rapor, ARFEZ AI v6.2.1 sisteminin 6 kritik denetim başlığını kapsamlı şekilde incelemektedir. v1 raporundaki hatalar düzeltilmiş, çözüm önerileri teknik olarak revize edilmiş, ve 8 yeni denetim maddesi eklenmiştir.


### Kritik Bulgular (Düzeltilmiş):

- **AL Motoru TAMAMEN KODLANMAMIŞ: ** 14 adımın 10'u için hiç modül yok. scoring_engine.py, forecast_engine.py, risk_engine.py, audit_trail.py, backtest_engine.py, execution_adapter.py, pit_store.py — hepsi SPECIFIED_NOT_IMPLEMENTED. EK-G prototipinde SAT tarafı için kod var, ancak bu kod şartnameye gömülü prototiptir; GitHub uygulama deposunda doğrulanmamıştır.
- **SAT Motoru 1 KRİTİK Gap (v1'deki 3 değil): ** v1'de 3 KRİTİK gap iddia edilmişti; ancak ASYMMETRIC_EDGE_INSUFFICIENT aslında AL giriş kapısı (Bölüm 79B.2) ve EARNINGS_GAP_ALARM_5 spec'te tanımlı (Bölüm 76.8). Gerçek tek KRİTİK gap: Kill Switch regime override uygulanmamış (GAP-SAT-01).
- **Risk Motoru YOK: ** VaR/ES, Kill Switch 5-durum makinesi, sektör/faktör/korelasyon limitleri — hiçbiri EK-G prototipinde yok. risk_engine.py SPECIFIED_NOT_IMPLEMENTED. Bu AL ve SAT motorlarının both adımlarını etkiler.
- **PIT Altyapısı Yarım: ** pit_guard.py filtre helper var ama pit_store.py (asıl veri deposu) YOK. OHLCV girdilerinde available_at kontrolü yok; yalnızca wick/spread lookback serilerinde PIT uygulanıyor.
- **Test Coverage Eksik + Kanıt YOK: ** 31 EK-G testi mevcut ama test_min_edge_safety_margin_asymmetric EKSİK (AL tarafında olmalı). Walk-forward backtest ve 4-lü ablation hiç çalıştırılmadı. v1'de aktarılan A4 coverage oranları (%69, %88, %46) bağımsız doğrulanmış değildir — commit SHA, branch, Python sürümü, coverage çıktısı kanıt olarak sunulmamıştır.
- **EK-G Prototip vs GitHub Uygulama Ayrımı: ** GitHub'daki ARFEZ_AI_v6.2.1_FINAL deposu yalnızca .md dokümanları içerir — HİÇ .py dosyası yok. EK-G'deki Python kodu şartnameye gömülü prototiptir, gerçek uygulama deposunda doğrulanmamıştır. Bu nedenle 'sistem SAT tarafında çalışıyor' ifadesi KANITLANMAMIŞTİR; doğrusu: 'SAT prototip kodu şartname ekinde mevcut, gerçek uygulamada doğrulanmadı'.

> **Nihai Sonuç (Düzeltilmiş):** Sistem mevcut halde IMPLEMENTED_TESTED statüsüne ulaşmamıştır. LIVE_EXECUTION_ALLOWED açılmamalıdır. EK-G prototip kodu gerçek uygulama deposuna entegre edilmeli, 7 altyapı modülü implemente edilmeli, SAT'ta 1 KRİTİK gap (KS override) düzeltilmeli, sonra walk-forward + ablation + regression testleri bağımsız CI ortamında çalıştırılmalıdır.

---


# Denetim 1: AL Motoru (14 Adım + Puanlama + Position Sizing)


## 1.1 Şartname Gereksinimleri (Bölüm 77, 78, 79)


AL Motoru, Bölüm 77'de tanımlanan 14 adımlı karar akışıdır. Her analiz isteğinde kesin sıra izlenir; herhangi bir adımda zorunlu kapı başarısızsa → WAIT. Hiçbir adım atlanamaz.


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
| 10 | Maliyet, Likidite, Gap Stres + ASYMMETRIC_EDGE kontrolü | risk_engine.py |
| 11 | Pozisyon Boyutlandırma (Q_final) | risk_engine.py |
| 12 | Portföy Risk ve Tarihsel VaR Kapısı | risk_engine.py |
| 13 | Nihai Karar + Kill Switch Son Kontrolü + Label | risk_engine.py + audit_trail.py |
| 14 | Audit Trail Kaydı | audit_trail.py |


### Önemli Düzeltme — Adım 10 ve ASYMMETRIC_EDGE_INSUFFICIENT:


v1 raporu ASYMMETRIC_EDGE_INSUFFICIENT kontrolünü SAT Motoru'nda arıyordu. Bu YANLIŞTIR. Bölüm 79B.2 açıkça şunu söyler: "Giriş kapısında, maliyetler düşüldükten sonra beklenen medyan getiri (P50_net) güvenlik marjını aşmıyorsa işlemi açmamak." Yani bu bir AL GİRİŞ kapısıdır, SAT çıkış kapısı değil. Bölüm 77 Adım 10'da da v6.2.1-REV-A güncellemesi olarak tanımlıdır. Bu nedenle GAP-SAT-03 (v1) kaldırılmış, GAP-AL-10 olarak AL Motoru bölümüne taşınmıştır.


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


## 1.3 Position Sizing (Bölüm 79.2)


**Formül:**


```
Q_planned = floor(Equity × risk_pct × Conf_Mult / ((Entry - Stop_active) + c_round_trip))
Q_gap = floor(Equity × STRESS_RISK_BUDGET_PCT / ((Entry - Exit_stress) + c_round_trip))
Q_liq = floor(MAX_ADV_PARTICIPATION × ADV_20_USD / Entry)
Q_final = min(Q_planned, Q_gap, Q_liq, Q_port_limits)
```


| Parametre | Değer | Kaynak |
| --- | --- | --- |
| SINGLE_TRADE_RISK_PCT | 0.01 (CALIBRATED) | Bölüm 76.4 |
| COLD_START_RISK_PCT | 0.005 (COLD_START) | Bölüm 75.2 |
| STRESS_RISK_BUDGET_PCT | 0.015 | Bölüm 76.4 |
| MAX_ADV_PARTICIPATION | 0.05 (5%) | Bölüm 76.7 |
| MIN_ADV_USD | $20,000,000 | Bölüm 76.7 |
| c_round_trip | 2 × (Spread/2 + 0.0005 + komisyon) | Bölüm 79.2 |
| Exit_stress | min(Stop_active, Entry × (1 - \|Gap_99\|)) | Bölüm 79.2 |
| Gap_99 | Son 252 iş gününün en kötü %1 AŞAĞI yönlü gece boşluğu | Bölüm 79.2 |
| Conf_Mult | return_event_probability ≥80→1.0, 65-79→0.75, 60-64→0.5, 55-59→0.5, <55→0 | Bölüm 78.5 |


### Düzeltme — Gap_99 Tanımı:


v1 çözümünde np.percentile(np.abs(overnight_gaps_252), 99) önerilmişti. Bu HATALIDIR — abs() hem yukarı hem aşağı boşlukları aynı ölçüye katar. Oysa pozisyonun aşağı yönlü gap riskini hesaplıyoruz. Düzeltme: yalnızca NEGATIF overnight return'lerin kuyruğu kullanılmalı (bkz. ÇÖZÜM-RISK-06 revize).


## 1.4 Mevcut Uygulama Durumu


**Önemli Ayrım:** Aşağıdaki durum EK-G prototip koduna göre değerlendirilmiştir. GitHub'daki ARFEZ_AI_v6.2.1_FINAL deposu yalnızca .md dosyaları içerir — HİÇ .py dosyası yoktur. EK-G'deki Python kodu şartnameye gömülü prototiptir; gerçek uygulama deposunda doğrulanmamıştır.


| Adım | Başlık | EK-G Prototip | Durum | Gap |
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
| 10 | Maliyet/Likidite/Gap + ASYM_EDGE | sell_engine.py (math helpers) | KISMİ | AL-side caller yok; ASYM_EDGE kontrolü AL'de yok |
| 11 | Position Sizing | Hiçbiri | YOK | Q_planned/Q_gap/Q_liq/Q_final kodlanmamış |
| 12 | VaR Kapısı | Hiçbiri | YOK | risk_engine.py yok |
| 13 | Nihai Karar + Label | Hiçbiri | YOK | Decision label matrix yok |
| 14 | Audit Trail | Hiçbiri | YOK | audit_trail.py SPECIFIED_NOT_IMPLEMENTED |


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
- **GAP-AL-10 (ORTA) — v1'den taşıma: ** ASYMMETRIC_EDGE_INSUFFICIENT kontrolü AL Adım 10'da kodlanmamış. Bölüm 79B.2'ye göre P50_net < 0.002 → WAIT("ASYMMETRIC_EDGE_INSUFFICIENT"). Bu bir AL GİRİŞ kapısıdır (SAT değil — v1 hatası düzeltilmiştir). test_min_edge_safety_margin_asymmetric testi de EK-G.5'te eksik.

## 1.6 Çözüm Önerileri

- **ÇÖZÜM-AL-01: ** scoring_engine.py implemente et. 6 motor için ayrı fonksiyon. W-2026-11-B ağırlık tablosunu config/weights.yaml'dan oku. %80 kuralını uygula. normalize_weights ile optional faktör ağırlık yeniden dağıtımı.
- **ÇÖZÜM-AL-02: ** forecast_engine.py implemente et. Quantile Gradient Boosting. P10/P50/P90 + 3 olasılık. Isotonic Regression kalibrasyon pool'ları (horizon, market_regime).
- **ÇÖZÜM-AL-03: ** risk_engine.py implemente et. Stop-loss, position sizing, VaR/ES, Kill Switch 5-durum. Bölüm 82 modül #3, %100 test coverage gerektirir.
- **ÇÖZÜM-AL-04: ** audit_trail.py implemente et. SQLite append-only + hash chain + erişim izinleri + dış yedekler + bütünlük doğrulaması (sadece UPDATE/DELETE yasağı yeterli değil — bkz. ÇÖZÜM-DATA-03 revize).
- **ÇÖZÜM-AL-05: ** pit_store.py + data_pipeline.py implemente et. UNIQUE anahtar source içermeli: UNIQUE(entity_id, asof_date, data_type, source, revision_no). Sembbol değişimleri için kalıcı entity_id kullan (ticker geçicidir).
- **ÇÖZÜM-AL-06: ** execution_adapter.py implemente et. DISABLED/PAPER/SHADOW/MANUAL_PORTFOLIO/BROKER_CONNECTED mod geçişleri. Her geçiş audit'e yaz.
- **ÇÖZÜM-AL-07: ** backtest_engine.py implemente et. Walk-forward 9 IS / 3 OOS sliding window. Survivorship-free universe. Realistic fill. FDR permutation test.
- **ÇÖZÜM-AL-08: ** Pullback %50 boyut sınırını netleştir. Öneri: Pullback modunda Conf_Mult × 0.5 uygula (çarpım).
- **ÇÖZÜM-AL-09: ** Bölüm 79.2 markdown code-fence sınırlarını düzelt.
- **ÇÖZÜM-AL-10: ** AL Adım 10'a ASYMMETRIC_EDGE_INSUFFICIENT kontrolü ekle:
  P50_net = (Target_effective - Entry - c_round_trip) / Entry
  if asym_active and P50_net < MIN_EDGE_SAFETY_MARGIN (0.002):
    return WAIT("ASYMMETRIC_EDGE_INSUFFICIENT")
  # Asymmetric kapalıyken: P50 < 0 → WAIT("EDGE_INSUFFICIENT") (mevcut kural)
test_min_edge_safety_margin_asymmetric testini EK-G.5'e ekle (AL testi olarak).

---


# Denetim 2: SAT Motoru (10 Adım + Stop + Kâr Koruma + Satış Kararları)


## 2.1 Şartname Gereksinimleri (Bölüm 77A, 78A, 79A, 79B)


SAT Motoru, Bölüm 77A'da tanımlanan 10 adımlı satış karar akışıdır. AL Motoru'ndan bağımsız çalışır (taraflar ayrı prensibi). Her açık pozisyon için 6 aksiyondan birini üretir: HOLD, WATCH, TRIM_25, TRIM_50, TRIM_75, EXIT.


| Adım | Başlık | İşlev |
| --- | --- | --- |
| 1 | Mod ve Kill Switch Ön Kontrolü | DISABLED→SAT_DISABLED; LATCHED→all EXIT; RESTRICTED/TRIGGERED→SAT devam, rejim sıkılaşır |
| 2 | Portfolio State Store Yükleme | Tüm açık pozisyonları yükle |
| 3 | Veri ve PIT Kapısı (pozisyon başına) | available_at <= decision_time AND quality_status == VALID; eksik→HOLD |
| 4 | Hard Stop ve Temel Tez Kontrolü | Chandelier/Profit Floor breach→EXIT; R_max≥20%→EXIT; ROIC düşüşü→EXIT; Earnings Gap>10%→EXIT |
| 5 | Piyasa Rejimi + Parametre Kalibrasyonu | 6 rejim; KS RESTRICTED→RISK_OFF, KS TRIGGERED/LATCHED→CRISIS_STRESS |
| 6 | SAT Skorlama Motoru (5 alt motor) | Exit_Risk_Score = Σ w_i × S_i ∈ [0,100] |
| 7 | Profit Floor + Ratchet + Asymmetric TP front-run | R_gain≥2R→BE+2%; front-run TP: TRIM_25/TRIM_50 |
| 8 | Cooldown Kontrolü | TRIM_25=1g, TRIM_50/75=5g, EXIT=10g; Hard Stop/Thesis exempt |
| 9 | Aksiyon Belirleme (±3 histerezis) + Intraday Collar | Score<50→HOLD; 50-64→WATCH; 65-74→TRIM_25; ... |
| 10 | Sermaye Rotasyonu + Audit Trail | TRIM/EXIT→freed cash T-BILL park; 34 audit alanı yaz |


### Önemli Düzeltme — Adım 4 ve Earnings Gap:


v1 raporu, EK-G.3 kodundaki EARNINGS_GAP_ALARM_5 → TRIM_50 davranışını "şartname dışı" olarak işaretlemişti. Bu YANLIŞTIR. Bölüm 76.8 (satır 3694) açıkça tanımlar: "EARNINGS_GAP_ALARM_PCT 0.05 — >%5 ise pozisyon %50 küçültülür (yeniden hesap)". Yani %5 > gap → TRIM_50 spec'e UYUMLUDUR. GAP-SAT-10 (v1) kaldırılmıştır. Kodun tek spec-dışı kısmı, gap ≤ -5% için EARNINGS_GAP_ALARM_5 reason code'unun kullanımı; spec'te aksiyon tanımlı ama reason code net değil (bu minör bir doküman hijyeni meselesidir).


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


### Front-Run TP (Bölüm 79B.1):


```
if front_run_tp_executed == false AND High_t > Target_effective:
  Normal likidite → TRIM_25 (25%)
  Düşük likidite (Spread > 2×Median OR ADV < $20M) → TRIM_50 (50%)
  front_run_tp_executed = true (pozisyon başına bir kere)
```


### Önemli İnceleme — front_run_tp_executed Lock Timing (v1'in 6.8'i düzeltilmiş):


v1 raporu, front_run_tp_executed lock'unun apply_execution'dan ÖNCE set edilmesini "DOĞRU" olarak değerlendirmişti. Bu değerlendirme YÜZEYSEELDİR. EK-G.4c pipeline.py akışı:

1. evaluate() → front_run_tp_executed = True set edilir (L750)
2. store.upsert(pos) → lock persist edilir
3. apply_execution(...) → satış uygulanır

Sorun: Eğer adım 3 (apply_execution) başarısız olursa (örn. exception, broker timeout, kısmi dolum, Q=1'de sell_qty=0), lock KALICI OLARAK YANMIŞ olur. Pozisyon kapanana kadar TP önü hakkı kaybolur. Bu bir GERÇEK risktir ve test edilmelidir. v1'in "spec-kod uyumlu" sonucu revize edilmiştir (bkz. GAP-SAT-13).


## 2.3 Mevcut Uygulama Durumu (EK-G.3 sell_engine.py prototip)


**Düzeltme — Sayım (v1 hatası):** v1 raporu "7/10 EVET, 3 KISMİ" demişti. Tablo satırları yeniden sayıldığında: 5 EVET, 5 KISMİ. Düzeltme aşağıda.


| Adım | Başlık | Kod Konumu | Durum | Gap |
| --- | --- | --- | --- | --- |
| 1 | Mod ve KS | evaluate() L527-548 (yalnızca LATCHED) | KISMİ | DISABLED check yok; KS regime override yok |
| 2 | State Store | pipeline.run_sat_step() L48 | EVET | Tek sembol fetch; döngü caller'da |
| 3 | PIT Kapısı | evaluate() L485-518 | KISMİ | quality_status OK; OHLCV available_at kontrolü yok |
| 4 | Hard Stop/Tez | evaluate() L551-575, L710 | EVET | Close-price basis; Thesis basitleştirilmiş |
| 5 | Rejim Kalibrasyon | evaluate() L584-586 | KISMİ | KS regime override UYGULANMIYOR (GAP-SAT-01) |
| 6 | SAT Skorlama | evaluate() L588-621; 5 fonksiyon | EVET | Crowding×10 magic number (EK-F'de tanımsız) |
| 7 | Profit Floor/TP | evaluate() L623-750 | EVET | Lock timing: başarısız satışta kalıcılaşma riski (GAP-SAT-13) |
| 8 | Cooldown | evaluate() L711, L751-753 | EVET | Hard Stop/Thesis exempt; Score≥92 bypass |
| 9 | Aksiyon ±3 Histerezis | evaluate() L727-775 | KISMİ | ±3 histerezis bandı YOK (GAP-SAT-02) |
| 10 | Rotasyon + Audit | pipeline.run_sat_step() L73-87 | KISMİ | 34 audit alanından 5 persist ediliyor |


**Düzeltilmiş sayım:** 5 EVET (adım 2, 4, 6, 7, 8), 5 KISMİ (adım 1, 3, 5, 9, 10). v1'in "7/10 EVET" iddiası yanlıştı.


## 2.4 Tespit Edilen Boşluklar ve Hatalar (Düzeltilmiş)

- **GAP-SAT-01 (KRİTİK): ** Kill Switch regime override uygulanmamış. Bölüm 80.4 hook'üne göre: KS RESTRICTED → RISK_OFF satırı (M=3.5, α=0.55), KS TRIGGERED/LATCHED → CRISIS_STRESS satırı (M=4.0, α=0.50). Kod (L584-586) yalnızca md["regime"] kullanıyor, kill_switch_state'i yok sayıyor. Sonuç: KS RESTRICTED altında RISK_ON pozisyonu M=2.5 (gevşek) kullanıyor — spec M=3.5 (sıkı) gerektirir.
- **GAP-SAT-02 (ORTA): ** ±3 histerezis bandı uygulanmamış. Bölüm 77A Adım 9, downgrade için score'un prev_threshold - 3 altına düşmesini gerektirir. Kod saf threshold karşılaştırma yapıyor. Whipsaw riski artıyor.
- **GAP-SAT-03 — KALDIRILDI (v1 hatası): ** v1, ASYMMETRIC_EDGE_INSUFFICIENT'i SAT gap'i olarak listelemişti. Bu YANLIŞ — Bölüm 79B.2 onu AL giriş kapısı olarak tanımlar. GAP-AL-10'a taşındı.
- **GAP-SAT-04 (ORTA): ** DISABLED execution_mode check yok. Bölüm 77A Adım 1: DISABLED → SAT_DISABLED. Kod yalnızca LATCHED kontrol ediyor. DISABLED modda SAT çalışmaya devam eder.
- **GAP-SAT-05 (ORTA): ** c_round_trip default 0.0. evaluate() L732 compute_effective_rr_net çağrısında c_round_trip parametresi verilmiyor, default 0.0 kullanılıyor. Bölüm 79.2 round-trip maliyeti düşülmesini gerektirir. Maliyet understated.
- **GAP-SAT-06 (ORTA): ** OHLCV girdi PIT kontrolü yok. Data Sanity Guard quality_status + finite/positive kontrolü yapıyor ama md["close"], md["high"], md["atr14"] için available_at <= decision_time kontrolü yok. Yalnızca wick/spread lookback PIT filtreleniyor. Future data leak riski.
- **GAP-SAT-07 (DÜŞÜK): ** crowding_score × 10.0 magic number. compute_volume_inst_score L389'da hardcoded 10.0 çarpanı. EK-F thresholds.yaml'da tanımlı değil. Spec Bölüm 78A.8 magnitude belirtmiyor.
- **GAP-SAT-08 (DÜŞÜK): ** close × 0.999 cap. evaluate() L670 stop_struct_val'i close×0.999 ile sınırlandırıyor. Spec'te yok. Undocumented.
- **GAP-SAT-09 (DÜŞÜK): ** Default target_price = entry × 1.15. evaluate() L731'de md["target_price"] yoksa entry×1.15 kullanılıyor. Undocumented fallback.
- **GAP-SAT-10 — KALDIRILDI (v1 hatası): ** v1, EARNINGS_GAP_ALARM_5 TRIM_50'yi "şartname dışı" olarak listelemişti. Bu YANLIŞ — Bölüm 76.8 (satır 3694) %5 > gap → %50 küçültme tanımlar. Kod spec'e UYUMLU.
- **GAP-SAT-11 (DÜŞÜK): ** confidence_score formülü. evaluate() L801: clip(100 - exit_risk×0.5, 0, 100). Spec'te tanımlı değil.
- **GAP-SAT-12 (DÜŞÜK): ** SatDecision dataclass 19 alan kaçırıyor (v1'de 18 denenildi — düzeltildi). Bölüm 77A JSON output şemasındaki (satır 4148-4200) 19 alan kodda yok: position_status, avg_entry_cost, current_quantity, initial_quantity, unrealized_pnl_pct, drawdown_from_peak_pct, r_max, sat_atr_multiplier_M, sat_profit_floor_alpha, profit_floor_price, chandelier_exit_long, current_stop_level, remaining_upside_potential_pct, decision_rationale[], confidence_level, invalidation_conditions, next_evaluation_trigger, cooldown_state{}, capital_rotation_candidate{}.
- **GAP-SAT-13 (ORTA) — v2 YENİ: ** front_run_tp_executed lock başarısız satışta kalıcılaşma riski. v1 bu konuyu "spec-kod uyumlu" olarak geçiştirmişti. Gerçekte: evaluate() lock'u set ediyor, upsert persist ediyor, ama apply_execution başarısız olursa (exception, kısmi dolum, Q=1→sell_qty=0) lock kalıcı olarak yanar. Karar anındaki tetiklenme ile gerçekleşmiş TP ayrılmalı. Test: apply_execution exception → front_run_tp_executed false kalmalı (rollback).

## 2.5 Çözüm Önerileri

- **ÇÖZÜM-SAT-01: ** evaluate()'ye KS regime override ekle:
  if kill_switch_state in {"RESTRICTED", "RECOVERING"}: regime = "RISK_OFF"
  elif kill_switch_state in {"TRIGGERED", "LATCHED"}: regime = "CRISIS_STRESS"
  else: regime = md["regime"]
  reg_cfg = self.sat["regime_params"][regime]
Test: KS RESTRICTED + RISK_ON → M=3.5 kullanıldığını doğrula.
- **ÇÖZÜM-SAT-02: ** PositionState'a last_action_threshold alanı ekle. evaluate()'da downgrade durumunda score < prev_threshold - 3 kontrolü yap.
- **ÇÖZÜM-SAT-03 — KALDIRILDI: ** v1'in ASYMMETRIC_EDGE_INSUFFICIENT çözümü SAT'tan AL'ye taşındı (ÇÖZÜM-AL-10).
- **ÇÖZÜM-SAT-04: ** evaluate() başına DISABLED check ekle:
  if execution_mode == "DISABLED":
    return SatDecision(action="HOLD", reason_codes=["SAT_DISABLED"])
- **ÇÖZÜM-SAT-05: ** evaluate() L732'de c_round_trip'i cfg'den oku ve compute_effective_rr_net'e geçir.
- **ÇÖZÜM-SAT-06: ** evaluate() Data Sanity Guard'a available_at kontrolü ekle — ama dikkat: available_at None ise veri geçebilir. PIT zorunluysa eksik timestamp de reddedilmeli:
  available_at = md.get("available_at")
  if available_at is None or available_at > now:
    return SatDecision(action="HOLD",
      reason_codes=["PIT_VIOLATION" if available_at else "PIT_MISSING",
                    "DATA_SANITY_GUARD_ACTIVATED"])
- **ÇÖZÜM-SAT-07: ** crowding_score × 10.0'ı EK-F thresholds.yaml'a taşı: CROWDING_CONTRIB_WEIGHT: 10.0.
- **ÇÖZÜM-SAT-08: ** close × 0.999 cap'i EK-F'e taşı: STOP_STRUCT_MAX_CLOSE_RATIO: 0.999.
- **ÇÖZÜM-SAT-09: ** Default target_price fallback'i EK-F'e taşı: DEFAULT_TARGET_MULT: 1.15.
- **ÇÖZÜM-SAT-10 — KALDIRILDI: ** v1'in EARNINGS_GAP_ALARM_5 çözümü gereksiz — kod spec'e uyumlu.
- **ÇÖZÜM-SAT-11: ** confidence_score formülünü spec Bölüm 78A'ya ekle.
- **ÇÖZÜM-SAT-12: ** SatDecision dataclass'a 19 eksik alanı ekle. evaluate() bunları doldur.
- **ÇÖZÜM-SAT-13 (v2 YENİ): ** front_run_tp lock için transaction rollback mekanizması:
  # Mevcut (hatalı):
  # evaluate() → set lock → upsert → apply_execution
  # Sorun: apply_execution başarısız → lock kalıcı yanar

  # Düzeltme: Lock'u apply_execution sonrası set et, veya rollback mekanizması ekle:
  def run_sat_step(...):
    decision = sell_engine.evaluate(pos, md, ks, now)
    # Lock'u ÖNCE set etme — evaluate() sadece öneri üretir
    # Satış gerçekleştikten sonra set et:
    if decision.action in {"TRIM_25", "TRIM_50"} and "FRONT_RUN_TP" in decision.reason_codes:
      try:
        store.apply_execution(pos, decision.action, sell_qty, exec_price, ...)
        # Başarılı → lock set et
        pos.front_run_tp_executed = True
        store.upsert(pos)
      except Exception as e:
        # Başarısız → lock set ETME
        audit_log("FRONT_RUN_TP_EXECUTION_FAILED", error=str(e))
  # Test: apply_execution exception → front_run_tp_executed false kalmalı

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


## 3.2 Mevcut Uygulama Durumu


**risk_engine.py SPECIFIED_NOT_IMPLEMENTED.** EK-G prototipinde hiç risk fonksiyonu yok. GitHub uygulama deposunda da doğrulanmamıştır.


| Fonksiyon | Durum | Beklenen |
| --- | --- | --- |
| VaR/ES Hesaplama | YOK | Historical Simulation 252-gün pencere |
| Kill Switch 5-durum | YOK | NORMAL/RESTRICTED/TRIGGERED/LATCHED/RECOVERING geçişleri |
| Sektör ağırlık kontrolü | YOK | MAX_SECTOR_WEIGHT 0.25 |
| Faktör ağırlık kontrolü | YOK | MAX_FACTOR_WEIGHT 0.30 |
| Korelasyon kontrolü | YOK | CORR_REDUCE > 0.75 → %50 kes; CORR_MERGE > 0.90 |
| Pozisyon ağırlık kontrolü | YOK | MAX_POSITION_WEIGHT 0.07 |
| Aktif pozisyon sayısı | YOK | MAX_ACTIVE_POSITIONS 12 |
| Gap_99 hesaplama | YOK | 252-gün en kötü %1 AŞAĞI yönlü gece boşluğu |
| Q_planned/Q_gap/Q_liq/Q_final | YOK | Position sizing formülleri |
| Stress test | YOK | 2008/2020/2022 benzeri şok senaryoları |
| PORTFOLIO_STRESS_CAP_PCT | YOK | %8 eş zamanlı stres tavanı |


## 3.3 Tespit Edilen Boşluklar

- **GAP-RISK-01 (KRİTİK): ** risk_engine.py hiç yok. Tüm risk fonksiyonları eksik.
- **GAP-RISK-02 (KRİTİK): ** Kill Switch 5-durum makinesi kodda yok. Sadece LATCHED→EXIT hardcoded.
- **GAP-RISK-03 (KRİTİK): ** VaR/ES hesaplama yok.
- **GAP-RISK-04 (KRİTİK): ** Position sizing (Q_planned/Q_gap/Q_liq/Q_final) kodlanmamış.
- **GAP-RISK-05 (ORTA): ** Sektör/faktör/korelasyon limit kontrolü yok.
- **GAP-RISK-06 (ORTA): ** Gap_99 hesaplama yok.
- **GAP-RISK-07 (ORTA): ** STRESS_RISK_BUDGET_PCT ve PORTFOLIO_STRESS_CAP_PCT uygulanmıyor.
- **GAP-RISK-08 (DÜŞÜK): ** Kelly kapalı (spec uyumlu) ama altyapı da yok.

## 3.4 Çözüm Önerileri (Revize Edilmiş)


**Önemli:** v1 çözüm kodlarında teknik hatalar tespit edildi. Aşağıdaki çözümler revize edilmiştir.

- **ÇÖZÜM-RISK-01: ** risk_engine.py implemente et. Bölüm 82 modül #3, %100 test coverage gerektirir.
- **ÇÖZÜM-RISK-02: ** Kill Switch state machine:
  class KillSwitch:
    states = {NORMAL, RESTRICTED, TRIGGERED, LATCHED, RECOVERING}
    def check_transition(self, daily_loss, max_dd, var_95, var_99):
      # Bölüm 80.1 transition table
      # Hysteresis buffer 0.005
      # Priority: LATCHED > TRIGGERED > RESTRICTED
      # 8 reset koşulu (LATCHED→RECOVERING)
      # 5 iş günü + 2 check cycle (RECOVERING→NORMAL)
- **ÇÖZÜM-RISK-03: ** VaR/ES (Historical Simulation):
  def compute_var_es(self, returns_window_252, alpha=0.95):
    losses = -returns_window_252  # loss = -return
    var_alpha = np.percentile(losses, alpha × 100)
    es_alpha = np.mean(losses[losses >= var_alpha])
    return var_alpha, es_alpha
- **ÇÖZÜM-RISK-04: ** Position sizing (v1 ile aynı, düzeltme yok):
  def compute_q_final(self, equity, entry, stop_active, exit_stress, adv_20, ...):
    q_planned = floor(equity × risk_pct × conf_mult / ((entry - stop_active) + c_round_trip))
    q_gap = floor(equity × 0.015 / ((entry - exit_stress) + c_round_trip))
    q_liq = floor(max_adv_participation × adv_20 / entry)
    q_port = self.compute_port_limit(symbol)
    return min(q_planned, q_gap, q_liq, q_port)
- **ÇÖZÜM-RISK-05: ** Sektör/faktör/korelasyon limit kontrolü (v1 ile aynı).
- **ÇÖZÜM-RISK-06 (REVIZE — v1 hatası düzeltildi): ** Gap_99 — v1 abs() kullanıyordu, bu HATALI. Düzeltme: yalnızca AŞAĞI yönlü gap'ler:
  def compute_gap_99(self, overnight_returns_252):
    # overnight_return = open_t / close_{t-1} - 1
    # Yalnızca NEGATIF gece boşlukları (long pozisyon için risk)
    downside_gaps = [r for r in overnight_returns_252 if r < 0]
    if len(downside_gaps) < 10:  # yeterli örnek yok
      return None  # veya conservative fallback
    # %1 percentile = en kötü %1
    gap_99 = abs(np.percentile(downside_gaps, 1))  # pozitif sayı
    return gap_99
  # Exit_stress = min(Stop_active, Entry × (1 - gap_99))
  # Short pozisyon için upside_gaps kullanılır (Phase 2)
- **ÇÖZÜM-RISK-07 (REVIZE — v1 hatası düzeltildi): ** Stress test — v1'de stressed_pnl hem tek sayı hem dizi olarak kullanılıyordu, işaret tutarsız. Düzeltme:
  def run_stress_test(self, portfolio, scenarios):
    # scenarios: 2008, 2020, 2022 şokları
    for scenario in scenarios:
      # 1. Her pozisyon için stres P&L hesapla (pozisyon bazlı)
      position_stress_pnl = []
      for pos in portfolio.positions:
        shock_return = scenario.get(pos.symbol, scenario.get('default_shock', -0.20))
        pos_pnl = pos.current_quantity × pos.avg_entry_price × shock_return
        position_stress_pnl.append(pos_pnl)

      # 2. Portföy seviyesinde ağırlıklı toplam kayıp
      total_stress_loss = sum(position_stress_pnl)  # negatif sayı
      portfolio_value = sum(p.current_quantity × p.current_price for p in portfolio.positions)
      stress_loss_pct = total_stress_loss / portfolio_value  # negatif oran

      # 3. Stres drawdown (peak'ten trough'a)
      stress_max_dd = compute_max_drawdown_under_stress(portfolio, scenario)

      # 4. Eşik kontrolü (işaretler doğru)
      if stress_max_dd < -0.20:  # MaxDD > 20%
        return WARNING_STRESS_TEST_FAILED
      if stress_loss_pct < -0.08:  # PORTFOLIO_STRESS_CAP %8 kayıp
        return STRESS_CAP_BREACH
  # Not: stres P&L negatif olarak tutulur; eşikler negatif olarak karşılaştırılır
- **ÇÖZÜM-RISK-08: ** risk_engine.py için %100 test coverage. tests/risk_engine/ altında 5 test dosyası oluştur.

---


# Denetim 4: Veri Güvenilirliği (PIT, Gecikme, Eksik Veri, Kaynak Çelişkileri)


## 4.1 Şartname Gereksinimleri (Bölüm 76.9, 76.12, 80A.4)


### PIT (Point-in-Time) Kuralları (Bölüm 76.9):


| Kural | Değer | Açıklama |
| --- | --- | --- |
| PIT_MANDATORY | true | Tüm backtest sorguları için zorunlu |
| PIT filter | available_at <= decision_time | Tek kanonik filtre alanı |
| Zorunlu alan 1 | asof_date | Verinin temsil ettiği tarih |
| Zorunlu alan 2 | available_at | Sistemin veriye eriştiği ilk zaman |
| Zorunlu alan 3 | revision_no | Revizyon takibi |
| Zorunlu alan 4 | source | Kaynak |
| Zorunlu alan 5 | quality_status | VALID/DELAYED/STALE/MISSING/CONFLICT/INVALID |
| PIT ihlali | Test INVALID | Backtest geçersiz sayılır |


## 4.2 Mevcut Uygulama Durumu


| Bileşen | Durum | Not |
| --- | --- | --- |
| pit_guard.py (EK-G.1) | EVET | filter_pit_records + extract_pit_series |
| pit_store.py | YOK | SQLite/MSSQL PIT veri deposu — SPECIFIED_NOT_IMPLEMENTED |
| data_pipeline.py | YOK | Corporate action corrector — SPECIFIED_NOT_IMPLEMENTED |
| OHLCV girdi PIT kontrolü | YOK | md girdileri için available_at kontrolü yok |
| Wick/Spread PIT filtre | EVET | compute_wick_penetration_60d, compute_spread_avg içinde |
| quality_status kontrolü | EVET | Data Sanity Guard'da |
| asof_date alanı | YOK | Kodda kullanılmıyor |
| revision_no alanı | YOK | Kodda kullanılmıyor |
| Data Sanity Guard | KISMİ | available_at yok; corrupted close tespiti yok |
| UNTRUSTED_DATA izolasyonu | YOK | Ajan güvenliği kodlanmamış |
| RBAC imzalı onay | YOK | committee_approved plain boolean |
| Audit log immutability | YOK | audit_trail.py SPECIFIED_NOT_IMPLEMENTED |


## 4.3 Tespit Edilen Boşluklar

- **GAP-DATA-01 (KRİTİK): ** pit_store.py yok.
- **GAP-DATA-02 (KRİTİK): ** OHLCV girdi PIT kontrolü yok. available_at None ise veri geçebilir.
- **GAP-DATA-03 (KRİTİK): ** audit_trail.py yok. Bölüm 74 İlke 9 ihlal.
- **GAP-DATA-04 (ORTA): ** asof_date ve revision_no alanları kodda kullanılmıyor.
- **GAP-DATA-05 (ORTA): ** Data Sanity Guard eksik. corrupted close tespiti yok.
- **GAP-DATA-06 (ORTA): ** UNTRUSTED_DATA izolasyonu yok.
- **GAP-DATA-07 (ORTA): ** RBAC imzalı onay yok.
- **GAP-DATA-08 (DÜŞÜK): ** SEC EDGAR PIT riski — companyfacts revize veri döndürür.
- **GAP-DATA-09 (DÜŞÜK): ** FRED/ALFRED PIT riski.
- **GAP-DATA-10 (DÜŞÜK): ** EOD mode liquidity_confidence INFERRED vs UNKNOWN.

## 4.4 Çözüm Önerileri (Revize Edilmiş)

- **ÇÖZÜM-DATA-01 (REVIZE): ** pit_store.py implemente et. UNIQUE anahtar source içermeli ve entity_id kullanmalı:
  CREATE TABLE pit_data (
    id INTEGER PRIMARY KEY,
    entity_id TEXT,  -- kalıcı kimlik (ticker değişimlerine dayanıklı)
    symbol TEXT,     -- geçici ticker (display)
    asof_date DATE,
    available_at DATETIME,
    revision_no INT,
    source TEXT,     -- kaynak aynı satırda
    quality_status TEXT,
    data_type TEXT,
    payload JSON,
    UNIQUE(entity_id, asof_date, data_type, source, revision_no)
  )
  -- Not: Aynı tarih ve veri türü için farklı kaynakların kayıtları çakışmaz
  -- entity_id: ticker değişimi (örn. FB→META) durumunda kalıcı kimlik
- **ÇÖZÜM-DATA-02 (REVIZE — v1 hatası düzeltildi): ** PIT kontrolü — v1'de available_at None ise veri geçebilirdi. Düzeltme:
  # PIT zorunluysa eksik timestamp de reddedilmeli
  available_at = md.get("available_at")
  if available_at is None:
    # PIT alanı yok → güvenilir veri kabul etme
    return SatDecision(action="HOLD",
      reason_codes=["PIT_MISSING", "DATA_SANITY_GUARD_ACTIVATED"])
  if available_at > now:
    # Gelecekteki timestamp → PIT ihlali
    return SatDecision(action="HOLD",
      reason_codes=["PIT_VIOLATION", "DATA_SANITY_GUARD_ACTIVATED"])
  # Her girdi alanı (close, high, atr14) için ayrı available_at doğrula
- **ÇÖZÜM-DATA-03 (REVIZE — v1 hatası düzeltildi): ** audit_trail.py — v1 yalnızca "UPDATE/DELETE kullanma" demişti. Bu yeterli DEĞİL. Veritabanına erişimi olan biri kayıtları değiştirebilir. Düzeltme:
  # Append-only kayıt politikası için 4 katman:
  1. SQLite INSERT-only (UPDATE/DELETE yetkisi yok)
  2. Hash chain: her kayıt önceki kayıt hash'ini içerir
     record.hash = SHA256(record.data || prev_record.hash)
  3. Erişim izinleri: uygulama kullanıcısı INSERT yetkili, DBA ayrı
  4. Dış yedekler: WORM (Write-Once-Read-Many) depolama
  5. Bütünlük doğrulaması: periyodik hash chain re-walk

  CREATE TABLE audit_trail (
    decision_id TEXT PRIMARY KEY,
    prev_hash TEXT,  -- hash chain
    record_hash TEXT,  -- SHA256(this_record || prev_hash)
    timestamp_utc DATETIME,
    -- ... diğer 34 alan ...
  )
  -- DBA bile UPDATE yapamaz; sadece yeni INSERT
- **ÇÖZÜM-DATA-04: ** PositionState ve SatDecision'a asof_date, revision_no alanları ekle.
- **ÇÖZÜM-DATA-05 (REVIZE): ** Data Sanity Guard — close/prev_close %50 sınırı doğrudan veri bozukluğu sayılmaz. Önce corporate action ve kaynak doğrulaması:
  def data_sanity_check(md, prev_md):
    # 1. available_at kontrolü (PIT)
    if md.get("available_at") is None or md["available_at"] > now:
      return HOLD  # PIT_MISSING veya PIT_VIOLATION

    # 2. Corporate action kontrolü
    if md.get("split_factor") and md["split_factor"] != 1.0:
      # Split var → fiyat düşüşü normal
      return OK
    if md.get("dividend_amount") and md["dividend_amount"] > 0:
      # Temettü → fiyat düşüşü normal
      return OK

    # 3. Kaynak doğrulaması
    if md.get("source_conflict"):  # çoklu kaynak çelişkisi
      return HOLD  # CONFLICT

    # 4. Ancak ancak o zaman fiyat bozukluğu kontrolü
    if prev_md and md["close"] > 0:
      change_ratio = md["close"] / prev_md["close"]
      if change_ratio > 2.0 or change_ratio < 0.5:
        # Gerçek piyasa hareketi mı? Hacim kontrol et
        if md["volume"] > prev_md["volume"] × 3:
          return OK  # yüksek hacim = gerçek hareket
        return HOLD  # DATA_ANOMALY

    # 5. Stale fundamental
    if md.get("fundamental_age_hours", 0) > 24:
      return HOLD  # STALE_FUNDAMENTAL
- **ÇÖZÜM-DATA-06: ** UNTRUSTED_DATA wrapper oluştur. Harici veri kaynakları UNTRUSTED_DATA olarak işaretlenmeli.
- **ÇÖZÜM-DATA-07 (REVIZE — v1 hatası düzeltildi): ** RBAC imzalı onay — v1'in StaticLock sınıfı tek başına güvenlik SAĞLAMAZ. _value doğrudan değiştirilebilir, nesne yeniden atanabilir. Düzeltme:
  # StaticLock bir Python sınıfı olarak güvenlik sağlamaz.
  # Gerçek RBAC ve dijital imza uygulama DIŞI kimlik doğrulama katmanında olmalı.

  # Doğru mimari:
  1. Yetkilendirme: OAuth2/OIDC veya kurumsal SSO (Keycloak, Auth0)
     - RBAC rolleri: trader, risk_manager, admin
     - LIVE_EXECUTION_ALLOWED açma yetkisi: yalnızca risk_manager+

  2. Onay imzası: Asymmetric crypto (RSA/Ed25519)
     - risk_manager private key ile imzalar
     - Sistem public key ile doğrular
     - İmza audit'e yazılır

  3. Yetki servisi (ayrı mikroservice):
     - Lock state DB'de tutulur (application DB değil)
     - Lock değişikliği API üzerinden: POST /locks/LIVE_EXECUTION_ALLOWED/unlock
     - API imza + RBAC token doğrular
     - Application kodu lock'u READ-ONLY görür

  4. Denetim: Her lock değişikliği audit servisine yazılır

  # Python kodunda:
  class AuthorizationClient:
    def unlock_static_lock(self, lock_name, jwt_token, signature, reason):
      # JWT token'dan user_id ve role çıkar
      # RBAC check: role yetkili mi?
      # İmza doğrula (public key)
      # Yetki servisine API çağrısı
      # Audit log
      pass

  # Application kodu:
  auth = AuthorizationClient(auth_service_url)
  # LIVE_EXECUTION_ALLOWED'ı doğrudan değiştiremez; auth üzerinden
- **ÇÖZÜM-DATA-08 (REVIZE — v1 hatası düzeltildi): ** SEC EDGAR PIT filtresi — v1 her fact kaydında acceptanceDateTime olduğunu varsayıyordu. Bu güvenilir DEĞİL. CompanyFacts yapısı farklı. Düzeltme:
  def fetch_sec_facts_pit(symbol, decision_time, cik):
    # 1. CompanyFacts API'sinden tüm fact'leri al
    url = f"https://data.sec.gov/api/xbrl/companyfacts/CIK{cik}.json"
    data = requests.get(url, headers={"User-Agent": ...}).json()

    # 2. Her fact için accn (accession number) çıkar
    #    CompanyFacts yapısı: data['facts']['us-gaap']['Revenues']['units']['USD']
    #    Her birimde: {'start': ..., 'end': ..., 'val': ..., 'accn': ..., 'fy': ..., 'fp': ..., 'form': ..., 'filed': ...}
    #    NOT: 'acceptanceDateTime' her fact'te YOK; 'filed' ve 'accn' var

    # 3. Accession metadata'sını ayrı API'den al
    #    GET /submissions/CIK{cik}.json → filings[]
    #    Her filing: {'accessionNumber': ..., 'acceptanceDateTime': ..., 'filingDate': ...}
    submissions = requests.get(f"https://data.sec.gov/submissions/CIK{cik}.json").json()
    accn_to_acceptance = {
      f['accessionNumber'].replace('-', ''): f['acceptanceDateTime']
      for f in submissions['filings']['recent']
    }

    # 4. PIT filtresi: acceptanceDateTime <= decision_time
    pit_facts = []
    for unit in data['facts']['us-gaap']['Revenues']['units']['USD']:
      accn = unit['accn']  # accession number (no dashes)
      acceptance_dt = accn_to_acceptance.get(accn)
      if acceptance_dt is None:
        continue  # accession metadata bulunamadı
      if datetime.fromisoformat(acceptance_dt.replace('Z', '+00:00')) <= decision_time:
        pit_facts.append(unit)

    # 5. Accn deduplication: aynı accn'den en eski version
    #    (Aynı filing içinde birden fazla fact olabilir)
    return pit_facts
- **ÇÖZÜM-DATA-09: ** FRED/ALFRED PIT filtresi (v1 ile aynı, düzeltme yok):
  def fetch_fred_pit(series_id, decision_time):
    url = "https://api.stlouisfed.org/fred/series/observations"
    params = {
      "series_id": series_id,
      "realtime_start": "1900-01-01",
      "realtime_end": decision_time.strftime("%Y-%m-%d"),
      "api_key": FRED_API_KEY
    }
- **ÇÖZÜM-DATA-10: ** EOD mode liquidity_confidence "UNKNOWN" yap (Bölüm 79B.4 uyumu).

---


# Denetim 5: Test ve Doğrulama (Şartname Testlerinin Uygulanması)


## 5.1 Şartname Gereksinimleri (Bölüm 81, 81A, 85)


### Walk-Forward Backtest (Bölüm 81):


| Parametre | Eşik | Kural |
| --- | --- | --- |
| Window | 9 ay IS / 3 ay OOS | Sliding windows, min 12 ay toplam OOS |
| Survivorship-free | ZORUNLU | Delisted/merged/bankrupt dahil |
| Realistic fill | ZORUNLU | min(Open, Stop) - Slippage |
| Sharpe | > 1.0 | t-stat > 2.0, 95% CI lower > 0.5 |
| Sortino | > 1.2 | ZORUNLU |
| MaxDD | ≤ 0.20 | Backtest |
| Permutation p | < 0.05 | FDR |


### 4-lü Ablation (Bölüm 81A):


| Metrik | Eşik | Tür |
| --- | --- | --- |
| A→D Net Return/Trade | > 0 | ZORUNLU |
| PBO (D) | < 0.50 | ZORUNLU |
| DSR (D) | ≥ 0 | ZORUNLU |
| MaxDD iyileşmesi | ≥ %10 | ZORUNLU |
| TP Fill Rate (B, D) | ≥ %85 | ZORUNLU |
| Effective_RR (D) | ≥ 1.5 | ZORUNLU |


### PaperTradingGate (Bölüm 85.1) — 6 Koşul:


| Koşul | Detay |
| --- | --- |
| 1. Kill Switch NORMAL | kill_switch_state == "NORMAL" |
| 2. Backtest passed | PF ≥ 1.25, PCR ≥ 0.60, MaxDD ≤ 0.20 |
| 3. Sinyal sayısı | 50 ≤ unique_signal_ids ≤ 100 AND ≥ 75 |
| 4. Ortalama kalite | avg_quality ≥ 0.70 |
| 5. Audit bütünlüğü | audit_ok = True |
| 6. Komite onayı | committee_approved = True (MANUEL) |


## 5.2 Mevcut Uygulama Durumu (EK-G.5 prototip)


EK-G.5 tests/test_sat_v621.py 31 test içeriyor. spec'in 20 zorunlu testinden 11 fazla. Ancak kritik eksikler var:


| # Aralığı | Test | Durum | Not |
| --- | --- | --- | --- |
| 1-12 | test_asymmetric_tpsl_disabled... - test_stop_structural_break_wait | EVET | — |
| 13 | test_min_edge_safety_margin_asymmetric | YOK | KRİTİK — AL giriş kapısı testi, EK-G.5'te yok |
| 14-20 | test_effective_rr_insufficient - test_regression_v621_decision_id_stable | EVET | 20: 4 girdi hash, 5 çıktı alanı doğrulanmıyor |


### Walk-Forward Backtest Durumu:


**backtest_engine.py SPECIFIED_NOT_IMPLEMENTED.** Walk-forward HİÇ çalıştırılmadı.


### 4-lü Ablation Durumu:


**HİÇ çalıştırılmadı.** PBO/DSR/metrikler yok. ENABLE_ASYMMETRIC_TPSL açılamaz.


### 100/100 Regression Test Durumu:


Mevcut test_regression_v621_decision_id_stable yalnızca 4 girdi hash'liyor. Bölüm 81A.3'ün gerektirdiği 5 çıktı alanı (final_action, Q_final, stop_price, reason_codes, confidence_level) doğrulanmıyor.


### PaperTradingGate Durumu:


**In-memory only.** Process restart'ında sinyal sayacı 0'a düşüyor.


## 5.3 Test Kanıtı Ayrımı (v2 YENİ — 4 Aşama)


v1 raporu, A4'ün bildirdiği coverage oranlarını (%69, %88, %46) doğrulanmış gibi sunuyordu. Bu YANLIŞ bir yaklaşımdır. Test kanıtı 4 ayrı aşamada değerlendirilmelidir:


| Aşama | Kriter | Durum | Not |
| --- | --- | --- | --- |
| 1. Test kodunun belgede bulunması | EK-G.5'te test kodu var | EVET | Test yazılmış |
| 2. Testin gerçekten çalıştırılması | Bağımsız CI ortamında pytest çalıştırıldı mı? | BELİRSİZ | commit SHA, branch, Python sürümü, coverage çıktısı kanıt olarak sunulmadı |
| 3. Uygulama deposuna entegre edilmesi | Modül gerçek GitHub projesinde mi? | HAYIR | ARFEZ_AI_v6.2.1_FINAL deposunda HİÇ .py dosyası yok |
| 4. Canlıya hazır olması | Test + backtest + güvenlik + yetkilendirme kapıları birlikte geçildi mi? | HAYIR | Walk-forward, ablation, regression, PaperTradingGate — hiçbiri tam geçmedi |


**Sonuç:** A4'ün coverage oranları (%69, %88, %46) ancak A4'ün kendi ortamında çalıştırıldığını gösterir. Bağımsız doğrulama yoktur. Kanıt olarak: commit SHA, branch adı, Python sürümü, pytest çıktısı, coverage.xml dosyası sunulmalıdır. Ayrıca gerçek uygulama deposuna entegre edilmediği için (aşama 3), bu oranlar pratik anlamda kullanılamaz.


## 5.4 Tespit Edilen Boşluklar

- **GAP-TEST-01 (KRİTİK): ** test_min_edge_safety_margin_asymmetric EKSİK. AL giriş kapısı testi. EK-G.5'te yok (v1 SAT testi sanıyordu — düzeltildi).
- **GAP-TEST-02 (KRİTİK): ** 100/100 regression test eksik. 4 girdi hash, 5 çıktı alanı doğrulanmıyor.
- **GAP-TEST-03 (KRİTİK): ** Walk-forward backtest YOK. backtest_engine.py SPECIFIED_NOT_IMPLEMENTED.
- **GAP-TEST-04 (KRİTİK): ** 4-lü ablation YOK. PBO/DSR/metrikler hesaplanmadı.
- **GAP-TEST-05 (ORTA): ** BASE_CFG yalnızca 2 rejim tanımlı (RISK_ON, RISK_OFF). 4 rejim test edilemiyor.
- **GAP-TEST-06 (ORTA): ** PaperTradingGate in-memory only. SQLite persistans yok.
- **GAP-TEST-07 (ORTA): ** Test coverage eşikleri karşılanmıyor. A4 oranları bağımsız doğrulanmadı.
- **GAP-TEST-08 (DÜŞÜK): ** Test envanteri tutarsız (4/20/24+/31).
- **GAP-TEST-09 (ORTA) — v2 YENİ: ** Test kanıtı 4 aşama ayrımı yapılmamış. v1, A4 coverage oranlarını doğrulanmış gibi sundu. Gerçekte: test kodu var (aşama 1 EVET), çalıştırma kanıtı belirsiz (aşama 2), uygulama deposu entegrasyonu YOK (aşama 3), canlıya hazırlik YOK (aşama 4).

## 5.5 Çözüm Önerileri

- **ÇÖZÜM-TEST-01: ** test_min_edge_safety_margin_asymmetric testini EK-G.5'e ekle (AL testi olarak). Ayrıca AL Adım 10'a ASYMMETRIC_EDGE_INSUFFICIENT kontrolü ekle (ÇÖZÜM-AL-10).
- **ÇÖZÜM-TEST-02: ** 100/100 regression test düzelt: 5 çıktı alanını karşılaştır (sadece hash değil).
- **ÇÖZÜM-TEST-03: ** backtest_engine.py implemente et. Walk-forward 9 IS / 3 OOS.
- **ÇÖZÜM-TEST-04: ** 4-lü ablation çalıştır. 15 metrik hesapla.
- **ÇÖZÜM-TEST-05: ** BASE_CFG'ye 4 eksik rejim ekle (NEUTRAL, TRANSITION, HIGH_VOLATILITY, CRISIS_STRESS).
- **ÇÖZÜM-TEST-06: ** PaperTradingGate'i SQLite'a persist et.
- **ÇÖZÜM-TEST-07: ** Test coverage eşiklerini karşıla. Bağımsız CI ortamında çalıştır.
- **ÇÖZÜM-TEST-08: ** Test envanterini tek kanonik kaynakta topla.
- **ÇÖZÜM-TEST-09 (v2 YENİ): ** Test kanıtı 4 aşama için ayrı kanıt dosyaları üret:
  Aşama 1 (kod var): EK-G.5 commit SHA + satır sayısı
  Aşama 2 (çalıştırma): CI log, pytest output, coverage.xml, Python sürümü
  Aşama 3 (entegrasyon): Gerçek uygulama reposuna PR/commit linki
  Aşama 4 (canlıya hazır): PaperTradingGate 6 koşul + risk komitesi onayı
  Her aşama ayrı kanıt olmadan sonraki aşamaya geçilemez

---


# Denetim 6: Gerçek Kod Uyumu (Doküman vs GitHub Uygulaması)


## 6.1 Modül Statüsü Çelişkisi (Düzeltilmiş)


**v1 hatası:** v1 raporu, portfolio_state_store.py ve sell_engine.py için "EK-E.3.2'yi güncelle, IMPLEMENTED olarak işaretle" önerisi yapıyordu. Bu ÖNERİ YANLIŞTIR. Aşağıdaki düzeltme uygulanmıştır.


**GitHub deposu doğrulaması:** ARFEZ_AI_v6.2.1_FINAL deposu (GitHub API ile kontrol edildi) yalnızca 25 .md dosyası içerir — HİÇ .py dosyası yoktur. EK-G'deki Python kodu şartnameye gömülü prototiptir; gerçek uygulama deposunda doğrulanmamıştır.


**Doğru statü:** portfolio_state_store.py ve sell_engine.py için SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED statüsü KORUNMALIDIR. EK-G'deki prototip kodu gerçek uygulama deposunda bağımsız CI ortamında çalıştırılmadan IMPLEMENTED olarak işaretlenmemelidir.


| Modül | EK-E.3.2 Statü | EK-G Prototip | Durum |
| --- | --- | --- | --- |
| audit_trail.py | SPECIFIED_NOT_IMPLEMENTED | YOK (EK-G'de değil) | TUTARLI |
| pit_store.py | SPECIFIED_NOT_IMPLEMENTED | YOK (yalnızca pit_guard.py) | TUTARLI |
| risk_engine.py | SPECIFIED_NOT_IMPLEMENTED | YOK | TUTARLI |
| scoring_engine.py | SPECIFIED_NOT_IMPLEMENTED | YOK | TUTARLI |
| backtest_engine.py | SPECIFIED_NOT_IMPLEMENTED | YOK | TUTARLI |
| forecast_engine.py | SPECIFIED_NOT_IMPLEMENTED | YOK | TUTARLI |
| execution_adapter.py | SPECIFIED_NOT_IMPLEMENTED | YOK | TUTARLI |
| portfolio_state_store.py | SPECIFIED_NOT_IMPLEMENTED | EVET (EK-G.2 prototip) | ÇELİŞKİ — gerçek statü: SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED |
| sell_engine.py | SPECIFIED_NOT_IMPLEMENTED | EVET (EK-G.3 prototip) | ÇELİŞKİ — gerçek statü: SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED |
| rotation_engine.py | IMPLEMENTED | EVET (EK-G.4a prototip) | ÇELİŞKİ — gerçek statü: SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED |
| gates.py | IMPLEMENTED | EVET (EK-G.4b prototip) | ÇELİŞKİ — gerçek statü: SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED |
| pipeline.py | IMPLEMENTED | EVET (EK-G.4c prototip) | ÇELİŞKİ — gerçek statü: SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED |
| tests/test_sat_v621.py | IMPLEMENTED | EVET (EK-G.5 prototip) | ÇELİŞKİ — gerçek statü: SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED |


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
| lowest_price_since_entry | YOK | Eksik (Phase 2 short) |
| YOK | intraday_breach_timestamps | Spec'te yok (ekstra) |


## 6.3 SatDecision Şema Çelişkisi (Düzeltilmiş)


**v1 hatası:** v1 raporu "18 alan eksik" demişti, ancak 6.3'teki listede remaining_upside_potential_pct de eklenince 19 alan listelenmiş. Sayım tutarsız. Düzeltme: 19 alan eksik (Bölüm 77A JSON şeması satır 4148-4200 yeniden sayım).


Bölüm 77A JSON output şeması (satır 4148-4200) 29 alan tanımlıyor. EK-G.3 SatDecision dataclass 23 alan içeriyor. Spec'te olup kodda olmayan 19 alan:


**21 alan listeleniyor (v1'in 18/19 tutarsızlığı düzeltilmiştir):**

- position_status
- avg_entry_cost
- current_quantity
- initial_quantity
- unrealized_pnl_pct
- drawdown_from_peak_pct
- highest_price_since_entry
- r_max
- sat_atr_multiplier_M
- sat_profit_floor_alpha
- profit_floor_price
- chandelier_exit_long
- current_stop_level
- remaining_upside_potential_pct
- recommended_action
- decision_rationale[]
- confidence_level
- invalidation_conditions
- next_evaluation_trigger
- cooldown_state{}
- capital_rotation_candidate{}

## 6.4 Audit Trail Çelişkisi (Düzeltilmiş)


**v1 hatası:** v1 raporu "33 zorunlu alan" demişti, ancak kendi tablosunda 35 satır vardı. Düzeltme: EK-F satır 6766-6799 yeniden sayım — **34 zorunlu alan** (decision_id'den single_trade_risk_pct_preserved'e kadar). v1'in tablosunda 35 satır olmasının nedeni: tablo başlığı satırı + 34 veri satırı + alt toplam satırı.


**EK-G.4c pipeline.py apply_execution yalnızca 5 alan persist ediyor:**


| Kategori | Sayı | Alanlar |
| --- | --- | --- |
| Persist edilen | 5 alan | timestamp, action, sell_qty, exec_price, reasons |
| Eksik | 29 alan | decision_id, input_snapshot_hash, config_version, ... (34 toplam - 5) |
| Toplam zorunlu | 34 alan | EK-F satır 6766-6799 |


**Sonuç:** 34 zorunlu alanın yalnızca 5'i persist ediliyor. 29 alan eksik. Bölüm 74 İlke 9 (immutable audit trail) ihlal.


## 6.5 Hardcoded Magic Numbers


| Değer | Konum | Fonksiyon | Durum |
| --- | --- | --- | --- |
| crowding_score × 10.0 | L389 | compute_volume_inst_score | EK-F'de tanımsız |
| close × 0.999 cap | L670 | stop_struct_val cap | Spec'te yok |
| entry × 1.15 default target | L731 | target_price fallback | Spec'te yok |
| 0.015 default median_spread | L740 | median_spread_20d fallback | Spec'te yok |
| 50,000,000 default adv_20 | L741 | adv_20 fallback | Spec'te $20M min var |
| 100 - exit_risk × 0.5 | L801 | confidence_score formülü | Spec'te tanımsız |


## 6.6 EARNINGS_GAP_ALARM_5 — v1 Hatası Düzeltildi


**v1 hatası:** v1 raporu, EK-G.3 L724'teki Earnings Gap ≤ -5% → TRIM_50 davranışını "şartname dışı" olarak işaretlemişti. Bu YANLIŞTIR.


**Şartname doğrulaması (Bölüm 76.8, satır 3694):** "EARNINGS_GAP_ALARM_PCT 0.05 — >%5 ise pozisyon %50 küçültülür (yeniden hesap)". Yani %5 > gap → TRIM_50 spec'e UYUMLUDUR. Kodun tek minör sorunu, reason code'unun (EARNINGS_GAP_ALARM_5) spec'te net tanımlanmaması — ama aksiyon (TRIM_50) tanımlı.


**Çözüm:** Spec'e reason code tanımı ekle (EARNINGS_GAP_ALARM_5 → TRIM_50). Koddan hiçbir şey kaldırma — spec'e uyumlu.


## 6.7 PYRAMID_CANDIDATE Spec Dışı Etiket


EK-G.4c pipeline.py PortfolioCoordinator.resolve_action PYRAMID_CANDIDATE etiketi üretiyor (SAT HOLD + AL BUY_CANDIDATE + below max_weight). Bölüm 77 karar matrisinde TANIMSIZ. A4-11 ve Z-12 tarafından teyit edildi.


**Çözüm:** Bölüm 77 matrisine PYRAMID_CANDIDATE ekle (mevcut pozisyona ekleme mantığı).


## 6.8 front_run_tp_executed Lock Timing — v1 Değerlendirmesi Revize Edildi


**v1 hatası:** v1 raporu bu konuyu "spec-kod uyumlu" olarak değerlendirmişti. Bu değerlendirme YÜZEYSEELDİR ve revize edilmiştir.


**Gerçek durum:** EK-G.4c akışı:
1. evaluate() → front_run_tp_executed = True set edilir (L750)
2. store.upsert(pos) → lock persist edilir
3. apply_execution(...) → satış uygulanır

**Risk:** Adım 3 (apply_execution) başarısız olursa (exception, broker timeout, kısmi dolum, Q=1'de sell_qty=0), lock KALICI OLARAK YANMIŞ olur. Pozisyon kapanana kadar TP önü hakkı kaybolur.

**Çözüm:** Karar anındaki tetiklenme ile gerçekleşmiş TP ayrılmalı. Lock'u apply_execution sonrası set et, veya rollback mekanizması ekle (bkz. ÇÖZÜM-SAT-13).


## 6.9 PaperTradingGate In-Memory Sorunu


EK-G.4b gates.py PaperTradingGate purely in-memory. SQLite persistans yok. Process restart'ında sinyal sayacı sıfırlanıyor. A4-09 ve Z-08 tarafından teyit edildi.


**Çözüm:** PaperTradingGate'i SQLite'a persist et.


## 6.10 Çözüm Önerileri Özeti (Düzeltilmiş)

- **ÇÖZÜM-KOD-01 (REVIZE — v1 hatası düzeltildi): ** EK-E.3.2'yi güncelle — ama IMPLEMENTED olarak DEĞİL. portfolio_state_store.py, sell_engine.py, rotation_engine.py, gates.py, pipeline.py, tests/test_sat_v621.py için gerçek statü: SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED. EK-G'deki prototip kodu gerçek uygulama deposunda bağımsız CI ortamında çalıştırılmadan IMPLEMENTED olarak işaretlenmemelidir.
- **ÇÖZÜM-KOD-02: ** PositionState dataclass'a 12 eksik spec alanını ekle. İsimleri senkronize et.
- **ÇÖZÜM-KOD-03: ** SatDecision dataclass'a 19 eksik spec alanını ekle (v1'in 18 sayımı düzeltildi).
- **ÇÖZÜM-KOD-04: ** audit_trail.py implemente et. 34 zorunlu alan (v1'in 33 sayımı düzeltildi). Hash chain + erişim izinleri + dış yedekler (bkz. ÇÖZÜM-DATA-03).
- **ÇÖZÜM-KOD-05: ** Hardcoded magic number'ları EK-F'e taşı.
- **ÇÖZÜM-KOD-06 (REVIZE): ** EARNINGS_GAP_ALARM_5 TRIM_50 spec'e UYUMLU — spec'e reason code tanımı ekle, koddan kaldırma.
- **ÇÖZÜM-KOD-07: ** PYRAMID_CANDIDATE'i Bölüm 77 matrisine ekle.
- **ÇÖZÜM-KOD-08: ** PaperTradingGate'i SQLite'a persist et.
- **ÇÖZÜM-KOD-09: ** Bölüm 80A.6 yorumunu güncelle: "15 kolon" → "24 kolon".
- **ÇÖZÜM-KOD-10: ** Spec-Kod uyum tablosu oluştur. Düzenli güncelle.

---


# Bölüm 7: Eksik Denetim Maddeleri (v2 YENİ)


v1 raporunda eksik kalan 8 kritik denetim maddesi. Bunlar önceki AL/SAT ve portföy denetimlerinde de karşımıza çıkan, bu raporda yeterince ele alınmayan konulardır.


## 7.1 SAT Önerisi ile Gerçekleşmiş Satışın Ayrılması (P0)


**Sorun:** run_sat_step() karar üretince apply_execution() çağırıp pozisyonu ve nakdi değiştirebiliyor. Gerçek dolum teyidi olmadan satış tamamlanmış sayılmamalı.


**Mevcut durum:** EK-G.4c pipeline.py run_sat_step, evaluate() → upsert → apply_execution zincirini tek adımda yapıyor. apply_execution exec_price=md["close"] kullanıyor — bu gerçek dolum fiyatı DEĞİL, kapanış fiyatı. Gerçek broker dolumu (fill confirmation) yok.


**Çözüm:** Karar (decision) ve gerçekleşme (execution) ayrı katmanlar olmalı:
  1. SAT motor: SatDecision üretir (öneri)
  2. Execution adapter: Broker'a emir gönderir
  3. Broker fill confirmation bekler
  4. Fill geldikten sonra: store.apply_execution(real_fill_price)
  5. Kısmi dolum: partial_fill_quantity kaydet

  # Mevcut (hatalı):
  decision = sell_engine.evaluate(pos, md, ks, now)
  store.apply_execution(pos, decision.action, sell_qty, exec_price=md['close'], ...)
  # close fiyatı = gerçek dolum DEĞİL

  # Doğru:
  decision = sell_engine.evaluate(pos, md, ks, now)
  # Execution adapter'a gönder
  order = execution_adapter.submit_order(decision)
  # Broker fill bekle (asenkron)
  fill = await broker.wait_for_fill(order.id)
  if fill is None:
    # Timeout → emir iptal, pozisyon değişmedi
    audit_log('ORDER_TIMEOUT', order_id=order.id)
  elif fill.partial:
    # Kısmi dolum
    store.apply_execution(pos, decision.action, fill.filled_qty, fill.avg_price, ...)
  else:
    # Tam dolum
    store.apply_execution(pos, decision.action, fill.filled_qty, fill.avg_price, ...)


## 7.2 Rotasyon Nakdinin Doğrulanması (P0)


**Sorun:** SAT'tan hesaplanan freed_cash, gerçek nakit bakiyesi veya broker dolumu ile doğrulanmıyor. Aynı nakdin tekrar tahsis edilmesi önlenmeli.


**Mevcut durum:** EK-G.4c pipeline.py L73: freed_cash = sell_qty × close. Bu hipotetik nakit. Gerçek broker dolumu beklenmiyor. rotation_engine.optimize() bu hipotetik nakdi alıp yeni pozisyon öneriyor.


**Çözüm:** Nakit mutabakat altyapısı (Z-01/Z-02 ile bağlantılı):
  class CashLedger:
    def __init__(self, db_path):
      self.conn = sqlite3.connect(db_path)
      # Her nakit hareketi kayıt

    def credit(self, source, amount, decision_id, broker_fill_id=None):
      # SAT satış → nakit girer
      # broker_fill_id: gerçek dolum teyidi (None = pending)
      self.conn.execute('INSERT INTO cash_movements ...')

    def debit(self, destination, amount, decision_id, broker_fill_id=None):
      # AL alım → nakit çıkar
      # Önce available_balance kontrol et
      if amount > self.available_balance():
        raise InsufficientCashError()

    def available_balance(self):
      # Yalnızca broker_fill_id != None olan hareketler
      return self.conn.execute(
        'SELECT SUM(CASE WHEN type="credit" THEN amount ELSE -amount END) '
        'FROM cash_movements WHERE broker_fill_id IS NOT NULL'
      ).fetchone()[0]

  # rotation_engine.optimize() çağrılmadan önce:
  available = cash_ledger.available_balance()
  if available < freed_cash:
    # Hipotetik nakit > gerçek nakit → bekle
    audit_log('CASH_RECONCILIATION_PENDING')
    return PARKED_TBILL  # rotasyon yapma


## 7.3 AL/SAT Eşzamanlı Karar Koordinasyonu (P0)


**Sorun:** Aynı sembolde SAT ve AL farklı kararlar üretebilir. Aynı portföy snapshot'ı ve tek karar çevrimi kullanılmalı.


**Mevcut durum:** EK-G.4c PortfolioCoordinator.resolve_action AL ve SAT kararlarını birleştiriyor, ama farklı zamanlarda farklı portföy durumları okunabilir. PYRAMID_CANDIDATE etiketi bu koordinasyonun sonucu.


**Çözüm:** Tek karar çevrimi (single decision cycle):
  def run_decision_cycle(symbol, now):
    # 1. Tek portföy snapshot'ı al
    portfolio_snapshot = store.get_snapshot(now)
    # 2. Tek piyasa veri snapshot'ı al
    market_snapshot = data_store.get_snapshot(symbol, now)
    # 3. AL ve SAT paralel çalıştır (aynı snapshot ile)
    al_decision = al_engine.evaluate(symbol, market_snapshot, portfolio_snapshot, now)
    sat_decision = sat_engine.evaluate(portfolio_snapshot.get_position(symbol),
                                       market_snapshot, portfolio_snapshot.ks_state, now)
    # 4. Koordinasyon (tek geçiş)
    coordinated = coordinator.resolve_action(al_decision, sat_decision, ...)
    # 5. Tek transaction ile uygula
    with store.transaction():
      if coordinated.needs_execution:
        execution_adapter.submit(coordinated)
      store.update_position(coordinated)
      audit_log(coordinated)
    # 6. Snapshot version stamp (sonraki çevrim farklı snapshot okur)


## 7.4 İşlem Sonrası Pozisyon Limiti — projected_weight (P0)


**Sorun:** current_weight < max_weight kontrolü yeterli değil. AL emrinden sonra oluşacak projected_weight kontrol edilmeli.


**Mevcut durum:** EK-G.4c PortfolioCoordinator.resolve_action current_weight < max_weight kontrolü yapıyor (default 0.07). Ama bu MEVCUT ağırlık — AL emri sonrasıProjected ağırlık değil.


**Çözüm:** projected_weight kontrolü:
  def check_position_limit(symbol, current_weight, planned_qty, entry_price, portfolio_value):
    planned_weight = (planned_qty × entry_price) / portfolio_value
    projected_weight = current_weight + planned_weight
    if projected_weight > MAX_POSITION_WEIGHT (0.07):
      # Limit aşımı → lot küçült veya WAIT
      max_allowed_qty = (MAX_POSITION_WEIGHT - current_weight) × portfolio_value / entry_price
      if max_allowed_qty < 1:
        return WAIT('POSITION_WEIGHT_LIMIT')
      return max_allowed_qty  # küçültülmüş lot
    return planned_qty

  # Aynı kontrol sektör/faktör için de:
  projected_sector_weight = current_sector_weight + planned_weight
  if projected_sector_weight > MAX_SECTOR_WEIGHT (0.25):
    return WAIT('SECTOR_WEIGHT_LIMIT')


## 7.5 Kill Switch'in Bütün Karar Yollarına Uygulanması (P0)


**Sorun:** Yalnızca SAT içindeki LATCHED kontrolü yeterli değil. AL, SAT, rotasyon ve emir katmanı aynı güvenlik politikasını uygulamalı.


**Mevcut durum:** EK-G.3 evaluate() L527 yalnızca LATCHED → EXIT kontrol ediyor. AL motoru, rotation_engine, execution_adapter Kill Switch state'i kontrol ETMİYOR.


**Çözüm:** Kill Switch state'i tüm katmanlarda kontrol edilmeli:
  # 1. AL motoru (Adım 1):
  if ks_state in {RESTRICTED, TRIGGERED, LATCHED, RECOVERING}:
    return WAIT('KILL_SWITCH_LOCK')

  # 2. SAT motoru (Adım 1 + Adım 5 regime override):
  if ks_state == LATCHED: return EXIT  # mevcut
  if ks_state == DISABLED: return SAT_DISABLED  # eksik
  # Adım 5: regime override (GAP-SAT-01)

  # 3. Rotation engine:
  if ks_state in {RESTRICTED, TRIGGERED, LATCHED}:
    return PARKED_TBILL  # rotasyon yapma

  # 4. Execution adapter:
  if ks_state == LATCHED and order_type == 'BUY':
    reject_order('KILL_SWITCH_LATCHED')
  if ks_state == TRIGGERED and order_type == 'BUY':
    reject_order('KILL_SWITCH_TRIGGERED')
  # SAT emirleri (TRIM/EXIT) KS ne olursa olsun gönderilir (taraflar ayrı)

  # 5. PaperTradingGate:
  if ks_state != NORMAL:
    return (False, f'KILL_SWITCH_{ks_state}')  # mevcut


## 7.6 Canlı İşlem Kilidinin Tek Sahibi (P0)


**Sorun:** LIVE_EXECUTION_ALLOWED: false statik kilidi ile PaperTradingGate'in kilidi açabilmesi arasındaki çelişki giderilmeli.


**Mevcut durum:** EK-G.4b gates.py can_unlock_live() 6 koşul kontrol ediyor. Koşullar sağlanırsa (True, "LIVE_EXECUTION_UNLOCKED") dönüyor. AMA LIVE_EXECUTION_ALLOWED feature_flag ayrı — kim bunu false → true çeviriyor? A4-08: "LIVE_EXECUTION_ALLOWED only appears in gate return text, never read."


**Çözüm:** Tek sahiplik hiyerarşisi:
  # 1. PaperTradingGate: 6 koşul kontrol eder, 'UNLOCK_READY' önerisi üretir
  # 2. Risk komitesi: 'UNLOCK_READY' + manuel onay → imzalı karar
  # 3. Authorization service: imzalı kararı doğrular, LIVE_EXECUTION_ALLOWED = true set eder
  # 4. Execution adapter: LIVE_EXECUTION_ALLOWED okur, true ise emir gönderir

  # Çelişki: PaperTradingGate 'UNLOCK_READY' diyor ama LIVE_EXECUTION_ALLOWED hala false
  # Çözüm: PaperTradingGate yalnızca ÖNERİ üretir; gerçek kilit authorization service'de

  class PaperTradingGate:
    def can_unlock_live(self, ks_state) -> Tuple[bool, str]:
      # 6 koşul kontrol
      if all_conditions_met:
        return (True, 'UNLOCK_READY')  # 'UNLOCKED' değil
      return (False, reason)

  # Authorization service:
  def request_live_unlock(self, gate_result, risk_manager_signature):
    if gate_result[0] and verify_signature(risk_manager_signature):
      self.set_lock('LIVE_EXECUTION_ALLOWED', True)
      audit_log('LIVE_EXECUTION_UNLOCKED', signer=risk_manager_id)

  # Execution adapter:
  if not auth_service.get_lock('LIVE_EXECUTION_ALLOWED'):
    reject_order('LIVE_EXECUTION_NOT_ALLOWED')


## 7.7 Ortak Snapshot ve Sürüm Tutarlılığı (P1)


**Sorun:** AL, SAT, risk ve rotasyon farklı portföy durumlarını okursa kararlar birbirleriyle çelişebilir.


**Çözüm:** Her karar çevrimi için tek snapshot + sürüm stamp:
  # Snapshot version stamp
  snapshot_version = hash(portfolio_state + market_data + config_version)

  # Tüm motorlar aynı snapshot_version ile çalışır
  al_decision.snapshot_version = snapshot_version
  sat_decision.snapshot_version = snapshot_version
  risk_check.snapshot_version = snapshot_version

  # Audit: tüm kararlar aynı snapshot_version ile kaydedilir
  # Çelişki tespiti: aynı çevrimde farklı snapshot_version → hata


## 7.8 Kısmi Dolum ve Emir Idempotency (P1)


**Sorun:** Aynı satışın yeniden işlenmesi, kısmi dolumun yanlış kaydedilmesi ve mükerrer nakit yaratılması engellenmeli.


**Çözüm:** Idempotency key + kısmi dolum takibi:
  # Her emir için idempotency key (decision_id)
  class ExecutionAdapter:
    def submit_order(self, decision_id, ...):
      # Aynı decision_id ile ikinci submit → reddet
      if self.order_exists(decision_id):
        return self.get_order(decision_id)  # mevcut emri dön
      # Yeni emir
      order = self.broker.submit(...)
      self.store_order(decision_id, order)
      return order

    def process_fill(self, order_id, fill_qty, fill_price):
      # Kısmi dolum takibi
      order = self.get_order(order_id)
      new_filled = order.filled_qty + fill_qty
      if new_filled > order.requested_qty:
        # Over-fill → hata
        raise OverFillError()
      # Cash ledger'a sadece yeni dolum miktarı kadar nakit girer
      cash_ledger.credit(source='SAT_EXIT', amount=fill_qty × fill_price,
                        decision_id=order.decision_id,
                        broker_fill_id=fill_id)  # idempotency
      order.filled_qty = new_filled
      if new_filled == order.requested_qty:
        order.status = 'FILLED'
      else:
        order.status = 'PARTIALLY_FILLED'


---


# Bölüm 8: Test Kanıtı Ayrımı (Özet)


v1 raporu, A4'ün bildirdiği coverage oranlarını (%69, %88, %46) doğrulanmış gibi sunuyordu. Test kanıtı 4 ayrı aşamada değerlendirilmelidir (bkz. Bölüm 5.3 detaylı tablo):


| Aşama | Kriter | Durum | Not |
| --- | --- | --- | --- |
| 1. Test kodunun belgede bulunması | EK-G.5'te test kodu var | EVET | Test yazılmış |
| 2. Testin çalıştırılması | Bağımsız CI'da pytest çalıştı | BELİRSİZ | Kanıt: commit SHA, branch, Python sürümü, coverage.xml |
| 3. Uygulama deposuna entegrasyon | Gerçek GitHub projesinde mi? | HAYIR | ARFEZ_AI_v6.2.1_FINAL deposunda HİÇ .py yok |
| 4. Canlıya hazır | Tüm kapıları geçti | HAYIR | Walk-forward/ablation/regression/Gate — hiçbiri tam |


**Sonuç:** A4'ün coverage oranları ancak A4'ün kendi ortamında çalıştırıldığını gösterir. Bağımsız doğrulama yoktur. Kanıt olarak: commit SHA, branch adı, Python sürümü, pytest çıktısı, coverage.xml dosyası sunulmalıdır. Gerçek uygulama deposuna entegre edilmediği için (aşama 3), bu oranlar pratik anlamda kullanılamaz.


---


# Özet: 6 Denetim Başlığı Bulgular Matrisi (Düzeltilmiş)


| Denetim | Spec Gereksinim | Mevcut Durum | Gap Sayısı | Çözüm |
| --- | --- | --- | --- | --- |
| 1. AL Motoru | 14 adım | 10/14 YOK | 9 gap (5 KRİTİK) | 7 altyapı modülü + ASYM_EDGE AL'a |
| 2. SAT Motoru | 10 adım | 5 EVET, 5 KISMİ | 12 gap (1 KRİTİK) | KS override + hysteresis + DISABLED + lock rollback |
| 3. Portföy Riski | VaR/KS/limitler | 0% — risk_engine.py YOK | 8 gap (4 KRİTİK) | risk_engine.py + düzeltilmiş stress/Gap_99 |
| 4. Veri Güvenilirliği | PIT/Sanity/RBAC | 30% | 10 gap (3 KRİTİK) | pit_store + audit hash chain + RBAC servisi |
| 5. Test/Doğrulama | 20 test + ablation | 19/20 EVET, ablation YOK | 9 gap (4 KRİTİK) | Eksik test + backtest + ablation + 4 aşama kanıt |
| 6. Kod Uyumu | Spec vs EK-G | 5 çelişki + 29 eksik audit | 10 gap (0 KRİTİK) | Statü SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED |
| 7. Eksik Denetimler | 8 yeni madde | Hepsi ele alınmadı | 8 gap (6 P0, 2 P1) | SAT öneri/gerçekleşme, nakit mutabakat, koordinasyon, projected_weight, KS tüm yollar, kilit sahipliği, snapshot, idempotency |


### Toplam Gap Sayısı (Düzeltilmiş):


```
AL Motoru: 9 gap (5 KRİTİK)
SAT Motoru: 12 gap (1 KRİTİK) — v1'in 3 KRİTİK iddiası düzeltildi
Portföy Riski: 8 gap (4 KRİTİK)
Veri Güvenilirliği: 10 gap (3 KRİTİK)
Test/Doğrulama: 9 gap (4 KRİTİK) — 1 yeni eklendi (GAP-TEST-09)
Kod Uyumu: 10 gap (0 KRİTİK)
Eksik Denetimler: 8 gap (6 P0, 2 P1) — v2 YENİ

TOPLAM: 66 gap (17 KRİTİK + 8 ek denetim)
        (v1: 57 gap, 19 KRİTİK — düzeltildi)
```


**Düzeltme notu:** v1 raporu 19 KRİTİK gap iddia ediyordu. Gerçek sayım: AL 5 (GAP-AL-01/02/03/04/05) + SAT 1 (GAP-SAT-01) + RISK 4 (GAP-RISK-01/02/03/04) + DATA 3 (GAP-DATA-01/02/03) + TEST 4 (GAP-TEST-01/02/03/04) + KOD 0 = **17 KRİTİK**. v1'in SAT bölümünde 3 KRİTİK etiketlenmişti (GAP-SAT-01, GAP-SAT-03, GAP-SAT-10), ancak GAP-SAT-03 (ASYM_EDGE) AL'ye taşındı ve GAP-SAT-10 (Earnings Gap) kaldırıldı.


### Öncelikli Düzeltme Yol Haritası (Düzeltilmiş):

- **P0 — KRİTİK (17 gap): ** 7 altyapı modülü implemente et. SAT'ta 1 KRİTİK gap (KS override). 8 ek denetim maddesinin 6'sı P0 (SAT öneri/gerçekleşme ayrımı, nakit mutabakat, AL/SAT koordinasyon, projected_weight, KS tüm yollar, kilit sahipliği).
- **P1 — YÜKSEK: ** Walk-forward backtest. 4-lü ablation. 100/100 regression (5 çıktı alanı). PaperTradingGate SQLite persist. 2 ek denetim (snapshot tutarlılık, idempotency). front_run_tp lock rollback (GAP-SAT-13).
- **P2 — ORTA: ** ±3 histerezis. OHLCV PIT kontrolü. PositionState 12 alan. SatDecision 19 alan. 29 eksik audit alanı. Magic number'ları EK-F'e taşı. StaticLock → gerçek RBAC servisi. Hash chain audit. SEC EDGAR accn metadata.
- **P3 — DÜŞÜK: ** Spec-Kod isim senkronizasyonu. EK-E.3.2 güncelle (SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED). Bölüm 80A.6 yorum. EARNINGS_GAP reason code tanımı. PYRAMID_CANDIDATE spec'e ekle. Markdown rendering. Test envanteri tek kaynak.

> **Nihai Karar (Düzeltilmiş):** Sistem mevcut halde IMPLEMENTED_TESTED statüsüne ulaşmamıştır. LIVE_EXECUTION_ALLOWED açılmamalıdır. EK-G prototip kodu SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED statüsünde korunmalıdır — gerçek uygulama deposunda doğrulanmamıştır. 17 KRİTİK gap + 8 ek denetim maddesi (6 P0) kapatılana kadar sistem yalnızca PAPER simülasyon modunda araştırma için kullanılabilir.

---

<div align="center">


*ARFEZ AI v6.2.1 — 6 Denetim Başlığı Raporu v2 (Düzeltilmiş) | 07 Aralık 2026 | GİZLİ*


*v1 hataları düzeltilmiş, 8 ek denetim maddesi eklenmiş, çözüm kodları revize edilmiş*


</div>
