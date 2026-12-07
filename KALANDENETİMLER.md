
---

<div align="center">

# ARFEZ AI v6.2.1

# 6 DENETİM BAŞLIĞI — v3 TEKNİK DÜZELTMELER

## Kapsamlı Denetim ve Çözüm Raporu

</div>

---

| Meta | Değer |
|---|---|
| **Rapor Tarihi** | 07 Aralık 2026 |
| **Rapor Sürümü** | AUDIT-6TOPIC-2026-12-07-v3.0 (TEKNİK DÜZELTMELER) |
| **Şartname Sürümü** | ARFEZ_AI_v6.2.1-REV-B |
| **Kaynak** | KISIM VI (Bölüm 74–87) + EK-F/G/H |
| **Denetim Kapsamı** | 6 ana başlık + 8 ek denetim maddesi + 8 teknik düzeltme |
| **Kanıt Profili** | S1 (Doküman) + S2 (Statik kod — şartnameye gömülü EK-G prototipi) |
| **GitHub Uygulama Doğrulaması** | YAPILMADI — EK-G prototip kodu gerçek uygulamada doğrulanmadı |
| **Sınıflandırma** | GİZLİ — ARFEZ proje ekibi |



# Revizyon Notu (v2 → v3)


v2 raporunda önerilen teknik çözümlerde 8 ek düzeltme gerekti. Bu düzeltmeler şartname doğrulaması (Bölüm 80.3 broker yetkisi, 80.4 %50 azaltma dağıtımı, canlı kilit çelişkisi) sonrası yapılmıştır.


| # | Konu | v2 Hatası | v3 Düzeltmesi |
| --- | --- | --- | --- |
| 1 | KS ile emir yetkisi ayrımı (Bölüm 7.5) | v2: "SAT emirleri KS ne olursa oksun gönderilir" — tehlikeli genellik | v3: Bölüm 80.3 doğrulandı — KS emir yetkisi vermez. SAT TRIM/EXIT öneri → emir dönüşümü ayrı execution katmanı + yetki + onay. DISABLED modunda hiç emir. |
| 2 | AL/SAT koordinasyon transaction tasarımı (Bölüm 7.3) | v2: DB transaction içinde broker.submit() — kilitlenme riski | v3: Transactional outbox pattern. Kararlar DB'ye kaydet, emir gönderimi ayrı worker, broker dolum sonrası pozisyon/nakit güncelle. |
| 3 | KS %50 azaltma dağıtımı (Bölüm 7.5) | v2: max(KS %50, SAT %50) dedi ama dağıtım algoritması yok | v3: Portföy bazında hedef azaltım → hisse bazında SAT ile birleştirme → gerçekleşen dolum takibi. Mükerrer satış önleme. |
| 4 | projected_weight hesabı (Bölüm 7.4) | v2: yalnızca current + planned | v3: pending AL/SAT emirleri, kısmi dolumlar, aynı çevrim diğer kararları, sektör/faktör limitleri, fiyat değişimi dahil. |
| 5 | Nakit mutabakatı (Bölüm 7.2) | v2: broker_fill_id kontrolü yeterli | v3: fill_id idempotency, komisyon düşümü, reserved cash, iptal/kısmi dolum, periyodik broker mutabakatı. |
| 6 | GAP_99 None fallback (Bölüm 3.4) | v2: None dön, sonraki adım belirsiz | v3: None → Q_gap güvenli fallback; güvenilir fallback yoksa AL WAIT. |
| 7 | Stress test portfolio_value (Bölüm 3.4) | v2: yalnızca pozisyon piyasa değeri | v3: Toplam net özkaynak (nakit + pozisyonlar - borç). Stres P&L güncel piyasa değeri üzerinden. |
| 8 | AL position sizing güvenlik (Bölüm 1) | v2: formüller var, güvenlik kontrolleri eksik | v3: 6 güvenlik kontrolü (Entry-Stop > 0, ADV geçerli, Q_final ≥ 0, lot sonrası risk tekrar kontrol, aynı para birimi). |
| 9 | AL gap sayımı (iç tutarsızlık) | v2: özet 9 gap dedi, listede 10 madde | v3: 10 gap (GAP-AL-01..10), 5 KRİTİK. |
| 10 | Denetim başlığı sayısı (iç tutarsızlık) | v2: başlık 6, tablo 7 satır | v3: "6 Ana + 1 Ek Denetim" ayrımı netleştirildi. |
| 11 | Toplam gap ifadesi (iç tutarsızlık) | v2: 66 gap + 8 ek denetim maddesi — çakışma belirsiz | v3: 57 ana gap + 8 ek denetim maddesi (ayrı kategori). Çakışma yok. |
| 12 | Canlı kilit çelişkisi | v2: öneri olarak kaldı | v3: Spec çelişkisi tespit edildi — satır 42 "statik kilit" vs satır 3764/5946 "PaperTradingGate açabilir". Spec düzeltmesi gerekiyor. |


---


# Yönetici Özeti


Bu rapor (v3), ARFEZ AI v6.2.1 sisteminin 6 ana denetim başlığını + 8 ek denetim maddesini kapsamlı şekilde incelemektedir. v2'den sonra 8 teknik düzeltme yapılmış, iç tutarsızlıklar giderilmiş, ve şartname çelişkileri tespit edilmiştir.


### Kritik Bulgular (v3):

- **AL Motoru TAMAMEN KODLANMAMIŞ: ** 14 adımın 10'u için hiç modül yok. 10 gap, 5 KRİTİK. EK-G prototipinde SAT tarafı için kod var, ancak bu kod şartnameye gömülü prototiptir; GitHub uygulama deposunda doğrulanmamıştır.
- **SAT Motoru 1 KRİTİK Gap: ** Kill Switch regime override uygulanmamış (GAP-SAT-01). v2'de ASYMMETRIC_EDGE_INSUFFICIENT ve EARNINGS_GAP_ALARM_5 hatalı KRİTİK işaretlenmişti — v3'te düzeltildi: ASYM_EDGE AL kapısı, Earnings Gap spec'e uyumlu.
- **Risk Motoru YOK: ** VaR/ES, Kill Switch 5-durum, sektör/faktör/korelasyon limitleri — hiçbiri EK-G prototipinde yok. 8 gap, 4 KRİTİK.
- **PIT Altyapısı Yarım: ** pit_guard.py filtre helper var ama pit_store.py YOK. OHLCV girdi PIT kontrolü yok. 10 gap, 3 KRİTİK.
- **Test Coverage Eksik + Kanıt YOK: ** 31 EK-G testi mevcut ama test_min_edge_safety_margin_asymmetric EKSİK (AL tarafında). 9 gap, 4 KRİTİK. Test kanıtı 4 aşamada değerlendirilmeli — aşama 3 (uygulama deposu entegrasyonu) YOK.
- **EK-G Prototip vs GitHub Uygulama: ** GitHub'daki ARFEZ_AI_v6.2.1_FINAL deposu yalnızca 25 .md dosyası içerir — HİÇ .py dosyası yok. EK-G prototip kodu şartnameye gömülü; gerçek uygulamada doğrulanmamıştır.
- **Canlı Kilit Spec Çelişkisi (v3 YENİ): ** Şartname satır 42: "LIVE_EXECUTION_ALLOWED: false statik kilit". Şartname satır 3764/5946: "PaperTradingGate.can_unlock_live() koşulları sağlayınca kilit açılabilir". Bu çelişki spec düzeyinde çözülmelidir — yalnızca rapor önerisi olarak kalmamalı.
- **Execution Authority Ayrımı (v3 DÜZELTME): ** Bölüm 80.3 doğrulandı: Kill Switch emir yetkisi vermez. SAT TRIM/EXIT öneri → emir dönüşümü ayrı execution katmanı + kullanıcı yetkisi + onay kontrollerinden geçmeli. DISABLED modunda hiç broker emri gönderilmemeli.

> **Nihai Sonuç (v3):** Sistem mevcut halde IMPLEMENTED_TESTED statüsüne ulaşmamıştır. LIVE_EXECUTION_ALLOWED açılmamalıdır. 17 KRİTİK gap kapatılana kadar sistem yalnızca PAPER simülasyon modunda araştırma için kullanılabilir.

---


# Denetim 1: AL Motoru (14 Adım + Puanlama + Position Sizing)


## 1.1 Şartname Gereksinimleri (Bölüm 77, 78, 79)


AL Motoru, Bölüm 77'de tanımlanan 14 adımlı karar akışıdır. Herhangi bir adımda zorunlu kapı başarısızsa → WAIT. Hiçbir adım atlanamaz.


| Adım | Başlık | Sorumlu Modül |
| --- | --- | --- |
| 1 | Mod ve Kill Switch Ön Kontrolü | risk_engine.py + execution_adapter.py + portfolio_state_store.py |
| 2 | Evren ve Takvim Doğrulaması | (özel modül yok) |
| 3 | Veri ve PIT Kapısı | pit_store.py + pit_guard.py |
| 4 | Piyasa Rejimi ve Olay/Earnings Kapısı | (regime classifier) |
| 5 | Deterministik Analiz Motorları (paralel 6 motor) | scoring_engine.py |
| 6 | ARFEZ Yön Skoru (W-2026-11-B) | scoring_engine.py |
| 7 | Tahmin ve Dağılım Motoru (P10/P50/P90) | forecast_engine.py |
| 8 | İstatistiksel Kalibrasyon | forecast_engine.py + evaluation/calibration.py |
| 9 | Stop-Loss Hesabı (ATR + yapısal) | risk_engine.py |
| 10 | Maliyet, Likidite, Gap + ASYMMETRIC_EDGE kontrolü | risk_engine.py |
| 11 | Pozisyon Boyutlandırma (Q_final) | risk_engine.py |
| 12 | Portföy Risk ve Tarihsel VaR Kapısı | risk_engine.py |
| 13 | Nihai Karar + Kill Switch Son Kontrolü + Label | risk_engine.py + audit_trail.py |
| 14 | Audit Trail Kaydı | audit_trail.py |


## 1.2 Puanlama Mekanizması (Bölüm 78)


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


## 1.3 Position Sizing (Bölüm 79.2) — v3 Güvenlik Kontrolleri Eklendi


**Formül:**


```
Q_planned = floor(Equity × risk_pct × Conf_Mult / ((Entry - Stop_active) + c_round_trip))
Q_gap = floor(Equity × STRESS_RISK_BUDGET_PCT / ((Entry - Exit_stress) + c_round_trip))
Q_liq = floor(MAX_ADV_PARTICIPATION × ADV_20_USD / Entry)
Q_final = min(Q_planned, Q_gap, Q_liq, Q_port_limits)
```


### v3 YENİ — Position Sizing Güvenlik Kontrolleri (6 madde):


v2 raporu formülleri doğru aktarıyordu ancak güvenlik kontrolleri eksikti. Gerçek uygulama için aşağıdaki 6 kontrol açıkça yazılmalıdır:


| Kontrol | Formül | İhlal Durumu |
| --- | --- | --- |
| 1. Stop mesafesi pozitif | Entry - Stop_active > 0 | Sıfır/negatif → WAIT('INVALID_RISK_INPUT') |
| 2. Stress mesafesi pozitif | Entry - Exit_stress > 0 | Sıfır/negatif → WAIT('INVALID_GAP_STRESS') |
| 3. ADV ve fiyat geçerli | ADV_20_USD > 0 AND Entry > 0 AND ADV_20_USD ≥ MIN_ADV_USD ($20M) | Geçersiz → WAIT('INVALID_LIQUIDITY_INPUT') |
| 4. Q_final negatif olamaz | Q_final ≥ 0 | Negatif → 0, sonra < 1 → WAIT('POSITION_NOT_FEASIBLE') |
| 5. Lot sonrası risk tekrar kontrol | actual_risk = Q_final × (Entry - Stop_active) / Equity | actual_risk > risk_pct × 1.1 → WAIT('RISK_BUDGET_EXCEEDED_AFTER_ROUNDING') |
| 6. Aynı para birimi | Tüm değerler USD (Phase 1) | Farklı para birimi → WAIT('CURRENCY_MISMATCH') |


**Bu kontroller olmadan formüllerin belgede bulunması güvenli position sizing anlamına gelmez.** Her kontrol WAIT ile sonuçlanmalı; sistemin kırılgan değerlerde trade açması engellenmelidir.


## 1.4 Mevcut Uygulama Durumu


**Önemli Ayrım:** Aşağıdaki durum EK-G prototip koduna göre değerlendirilmiştir. GitHub'daki ARFEZ_AI_v6.2.1_FINAL deposu yalnızca .md dosyaları içerir — HİÇ .py dosyası yoktur.


| Adım | Başlık | EK-G Prototip | Durum | Gap |
| --- | --- | --- | --- | --- |
| 1 | Mod ve Kill Switch | portfolio_state_store.py (cooldown) | KISMİ | risk_engine.py YOK |
| 2 | Evren/Takvim | Hiçbiri | YOK | Universe logic yok |
| 3 | PIT Kapısı | pit_guard.py (helper) | KISMİ | pit_store.py YOK |
| 4 | Rejim/Earnings | Hiçbiri | YOK | Regime classifier yok |
| 5 | 6 Analiz Motoru | Hiçbiri | YOK | scoring_engine.py yok |
| 6 | ARFEZ Score | Hiçbiri | YOK | W-2026-11-B aggregator yok |
| 7 | Forecast (P10/P50/P90) | Hiçbiri | YOK | forecast_engine.py yok |
| 8 | Kalibrasyon | Hiçbiri | YOK | Isotonic Regression yok |
| 9 | Stop-Loss | sell_engine.py (math helpers) | KISMİ | AL-side risk_engine.py yok |
| 10 | Maliyet/Likidite/Gap + ASYM_EDGE | sell_engine.py (math helpers) | KISMİ | AL-side caller yok; ASYM_EDGE AL'de yok |
| 11 | Position Sizing | Hiçbiri | YOK | Q_planned/Q_gap/Q_liq/Q_final yok |
| 12 | VaR Kapısı | Hiçbiri | YOK | risk_engine.py yok |
| 13 | Nihai Karar + Label | Hiçbiri | YOK | Decision label matrix yok |
| 14 | Audit Trail | Hiçbiri | YOK | audit_trail.py yok |


## 1.5 Tespit Edilen Boşluklar (10 gap, 5 KRİTİK)


**v2 → v3 düzeltme:** v2 özet "9 gap" diyordu, listede 10 madde vardı. v3: 10 gap (GAP-AL-01..10), 5 KRİTİK (01-05).

- **GAP-AL-01 (KRİTİK): ** scoring_engine.py hiç yok. 6 motor kodlanmamış.
- **GAP-AL-02 (KRİTİK): ** forecast_engine.py hiç yok. P10/P50/P90 + 3 olasılık + Isotonic kalibrasyon yok.
- **GAP-AL-03 (KRİTİK): ** risk_engine.py hiç yok. Kill Switch, VaR/ES, stop-loss, position sizing yok.
- **GAP-AL-04 (KRİTİK): ** audit_trail.py hiç yok. decision_id persist edilmiyor. İlke 9 ihlal.
- **GAP-AL-05 (KRİTİK): ** pit_store.py hiç yok. PIT veri deposu yok.
- **GAP-AL-06 (ORTA): ** execution_adapter.py yok. Mod geçişleri audit'e yazılmıyor.
- **GAP-AL-07 (ORTA): ** backtest_engine.py yok. Walk-forward + FDR permutation test yok.
- **GAP-AL-08 (DÜŞÜK): ** Pullback %50 boyut sınırı ile Conf_Mult ilişkisi belirsiz.
- **GAP-AL-09 (DÜŞÜK): ** Bölüm 79.2 markdown rendering hatası.
- **GAP-AL-10 (ORTA): ** ASYMMETRIC_EDGE_INSUFFICIENT kontrolü AL Adım 10'da kodlanmamış. Bölüm 79B.2'ye göre P50_net < 0.002 → WAIT. AL GİRİŞ kapısı (SAT değil — v1 hatası düzeltildi). test_min_edge_safety_margin_asymmetric testi EK-G.5'te eksik.

## 1.6 Çözüm Önerileri

- **ÇÖZÜM-AL-01: ** scoring_engine.py implemente et. 6 motor + W-2026-11-B aggregator + normalize_weights.
- **ÇÖZÜM-AL-02: ** forecast_engine.py. Quantile GBM + 3 olasılık + Isotonic kalibrasyon pool'ları.
- **ÇÖZÜM-AL-03: ** risk_engine.py. Stop-loss + position sizing + VaR/ES + Kill Switch 5-durum.
- **ÇÖZÜM-AL-04: ** audit_trail.py. SQLite append-only + hash chain + erişim izinleri + WORM yedek.
- **ÇÖZÜM-AL-05: ** pit_store.py + data_pipeline.py. UNIQUE(entity_id, asof_date, data_type, source, revision_no).
- **ÇÖZÜM-AL-06: ** execution_adapter.py. DISABLED/PAPER/SHADOW/MANUAL_PORTFOLIO/BROKER_CONNECTED.
- **ÇÖZÜM-AL-07: ** backtest_engine.py. Walk-forward 9 IS / 3 OOS + survivorship-free + realistic fill.
- **ÇÖZÜM-AL-08: ** Pullback %50 = Conf_Mult × 0.5 (çarpım). Spec'e netleştir.
- **ÇÖZÜM-AL-09: ** Bölüm 79.2 markdown code-fence düzelt.
- **ÇÖZÜM-AL-10: ** AL Adım 10'a ASYMMETRIC_EDGE_INSUFFICIENT + 6 güvenlik kontrolü ekle:
  def al_step_10(entry, target_effective, c_round_trip, stop_active, asym_active):
    # 6 güvenlik kontrolü (Bölüm 1.3)
    if entry - stop_active <= 0: return WAIT('INVALID_RISK_INPUT')
    if entry <= 0 or adv_20 <= 0 or adv_20 < MIN_ADV_USD: return WAIT('INVALID_LIQUIDITY_INPUT')

    # ASYMMETRIC_EDGE kontrolü (AL giriş kapısı, Bölüm 79B.2)
    P50_net = (target_effective - entry - c_round_trip) / entry
    if asym_active and P50_net < MIN_EDGE_SAFETY_MARGIN (0.002):
      return WAIT('ASYMMETRIC_EDGE_INSUFFICIENT')
    if not asym_active and P50_net < 0:
      return WAIT('EDGE_INSUFFICIENT')

    # Effective_RR kontrolü
    eff_rr = compute_effective_rr_net(target_effective, entry, tp_offset, stop_active, c_round_trip)
    if eff_rr < 1.5: return WAIT('EFFECTIVE_RR_INSUFFICIENT')

---


# Denetim 2: SAT Motoru (10 Adım + Stop + Kâr Koruma + Satış Kararları)


## 2.1 Şartname Gereksinimleri (Bölüm 77A, 78A, 79A, 79B)


| Adım | Başlık | İşlev |
| --- | --- | --- |
| 1 | Mod ve Kill Switch Ön Kontrolü | DISABLED→SAT_DISABLED; LATCHED→all EXIT; RESTRICTED/TRIGGERED→SAT devam |
| 2 | Portfolio State Store Yükleme | Tüm açık pozisyonları yükle |
| 3 | Veri ve PIT Kapısı | available_at <= decision_time AND quality_status == VALID |
| 4 | Hard Stop ve Temel Tez Kontrolü | Chandelier/Profit Floor breach→EXIT; Earnings Gap>10%→EXIT |
| 5 | Piyasa Rejimi + Parametre Kalibrasyonu | KS RESTRICTED→RISK_OFF, KS TRIGGERED/LATCHED→CRISIS_STRESS |
| 6 | SAT Skorlama Motoru (5 alt motor) | Exit_Risk_Score = Σ w_i × S_i ∈ [0,100] |
| 7 | Profit Floor + Ratchet + Asymmetric TP front-run | R_gain≥2R→BE+2%; front-run TP |
| 8 | Cooldown Kontrolü | TRIM_25=1g, TRIM_50/75=5g, EXIT=10g |
| 9 | Aksiyon Belirleme (±3 histerezis) + Intraday Collar | Score<50→HOLD; ... ≥92→EXIT |
| 10 | Sermaye Rotasyonu + Audit Trail | TRIM/EXIT→freed cash T-BILL; 34 audit alanı |


## 2.2 Stop Seviyeleri ve Kâr Koruma (Bölüm 79A, 79B)


### Chandelier Exit:


```
CE_t = max(High_{t-21..t}) - M_eff × ATR_14,t
```


### Profit Floor (R-based):


| R_gain Aralığı | Profit Floor |
| --- | --- |
| R_gain < 1.0 | Pasif |
| 1.0 ≤ R_gain < 2.0 | P_entry × 1.02 (breakeven + %2) |
| R_gain ≥ 2.0 | P_entry + α × (HWM - P_entry) |


## 2.3 Mevcut Uygulama Durumu (EK-G.3 prototip)


**Düzeltilmiş sayım:** 5 EVET, 5 KISMİ.


| Adım | Başlık | Kod Konumu | Durum | Gap |
| --- | --- | --- | --- | --- |
| 1 | Mod ve KS | evaluate() L527-548 (LATCHED only) | KISMİ | DISABLED check yok; KS regime override yok |
| 2 | State Store | pipeline.run_sat_step() L48 | EVET | Tek sembol fetch |
| 3 | PIT Kapısı | evaluate() L485-518 | KISMİ | OHLCV available_at kontrolü yok |
| 4 | Hard Stop/Tez | evaluate() L551-575, L710 | EVET | Close-price basis |
| 5 | Rejim Kalibrasyon | evaluate() L584-586 | KISMİ | KS regime override yok (GAP-SAT-01) |
| 6 | SAT Skorlama | evaluate() L588-621 | EVET | Crowding×10 magic number |
| 7 | Profit Floor/TP | evaluate() L623-750 | EVET | Lock timing: başarısız satış riski (GAP-SAT-13) |
| 8 | Cooldown | evaluate() L711, L751-753 | EVET | Hard Stop/Thesis exempt |
| 9 | Aksiyon ±3 Histerezis | evaluate() L727-775 | KISMİ | ±3 histerezis bandı yok |
| 10 | Rotasyon + Audit | pipeline.run_sat_step() L73-87 | KISMİ | 34 audit alanından 5 persist |


## 2.4 Tespit Edilen Boşluklar (12 gap, 1 KRİTİK)

- **GAP-SAT-01 (KRİTİK): ** Kill Switch regime override uygulanmamış. Bölüm 80.4: KS RESTRICTED→RISK_OFF, TRIGGERED/LATCHED→CRISIS_STRESS. Kod md["regime"] kullanıyor.
- **GAP-SAT-02 (ORTA): ** ±3 histerezis bandı yok. Whipsaw riski.
- **GAP-SAT-03 — KALDIRILDI: ** v1 hatası. ASYMMETRIC_EDGE AL'ye taşındı (GAP-AL-10).
- **GAP-SAT-04 (ORTA): ** DISABLED execution_mode check yok.
- **GAP-SAT-05 (ORTA): ** c_round_trip default 0.0. Maliyet understated.
- **GAP-SAT-06 (ORTA): ** OHLCV girdi PIT kontrolü yok. Future data leak riski.
- **GAP-SAT-07 (DÜŞÜK): ** crowding_score × 10.0 magic number. EK-F'de tanımsız.
- **GAP-SAT-08 (DÜŞÜK): ** close × 0.999 cap. Spec'te yok.
- **GAP-SAT-09 (DÜŞÜK): ** Default target_price = entry × 1.15. Undocumented.
- **GAP-SAT-10 — KALDIRILDI: ** v1 hatası. Bölüm 76.8 %5 > gap → %50 küçültme tanımlı. Kod spec'e uyumlu.
- **GAP-SAT-11 (DÜŞÜK): ** confidence_score formülü spec'te tanımsız.
- **GAP-SAT-12 (DÜŞÜK): ** SatDecision 19 alan eksik.
- **GAP-SAT-13 (ORTA): ** front_run_tp_executed lock başarısız satışta kalıcılaşma riski.

## 2.5 Çözüm Önerileri

- **ÇÖZÜM-SAT-01: ** evaluate()'ye KS regime override ekle.
- **ÇÖZÜM-SAT-02: ** PositionState'a last_action_threshold ekle. ±3 histerezis.
- **ÇÖZÜM-SAT-04: ** DISABLED check ekle.
- **ÇÖZÜM-SAT-05: ** c_round_trip'i cfg'den oku.
- **ÇÖZÜM-SAT-06: ** Data Sanity Guard'a available_at kontrolü ekle (None → PIT_MISSING).
- **ÇÖZÜM-SAT-07/08/09: ** Magic number'ları EK-F'e taşı.
- **ÇÖZÜM-SAT-12: ** SatDecision'a 19 alan ekle.
- **ÇÖZÜM-SAT-13: ** front_run_tp lock rollback mekanizması:
  # Lock'u apply_execution sonrası set et, veya rollback:
  def run_sat_step(...):
    decision = sell_engine.evaluate(pos, md, ks, now)
    # Lock'u ÖNCE set ETME — evaluate() sadece öneri üretir
    if decision.action in {"TRIM_25", "TRIM_50"} and "FRONT_RUN_TP" in decision.reason_codes:
      try:
        store.apply_execution(pos, decision.action, sell_qty, exec_price, ...)
        # Başarılı → lock set et
        pos.front_run_tp_executed = True
        store.upsert(pos)
      except Exception as e:
        # Başarısız → lock set ETME
        audit_log('FRONT_RUN_TP_EXECUTION_FAILED', error=str(e))
  # Test: apply_execution exception → front_run_tp_executed false kalmalı

---


# Denetim 3: Portföy Riski (VaR, Sektör/Faktör, Korelasyon, Risk Bütçesi)


## 3.1 Şartname Gereksinimleri (Bölüm 76.4, 80)


### Risk Parametreleri (Bölüm 76.4):


| Parametre | Değer | Kural |
| --- | --- | --- |
| SINGLE_TRADE_RISK_PCT | 0.01 | CALIBRATED — %1 |
| COLD_START_RISK_PCT | 0.005 | COLD_START — %0.5 |
| STRESS_RISK_BUDGET_PCT | 0.015 | Gap stres tavanı %1.5 |
| PORTFOLIO_STRESS_CAP_PCT | 0.08 | Eş zamanlı stres tavanı %8 |
| MAX_POSITION_WEIGHT | 0.07 (Core: 0.10) | Tek hisse |
| MAX_SECTOR_WEIGHT | 0.25 (max 4 hisse) | Tek GICS sektör |
| MAX_FACTOR_WEIGHT | 0.30 | Tek faktör |
| MAX_ACTIVE_POSITIONS | 12 | Eş zamanlı |
| VAR_95_DAILY_LIMIT | 0.025 | Historical Simulation %2.5 |
| VAR_99_DAILY_LIMIT | 0.040 | Historical Simulation %4.0 + ES |
| VAR_WINDOW_DAYS | 252 | Tarihsel pencere |
| CORR_REDUCE_THRESHOLD | > 0.75 | %50 boyut kes |
| CORR_MERGE_THRESHOLD | > 0.90 | Yeni pozisyon açma |
| KELLY | KAPALI | İlk sürüm |


## 3.2 Mevcut Uygulama Durumu


**risk_engine.py SPECIFIED_NOT_IMPLEMENTED.** Tüm risk fonksiyonları eksik.


## 3.3 Tespit Edilen Boşluklar (8 gap, 4 KRİTİK)

- **GAP-RISK-01 (KRİTİK): ** risk_engine.py yok.
- **GAP-RISK-02 (KRİTİK): ** Kill Switch 5-durum makinesi yok.
- **GAP-RISK-03 (KRİTİK): ** VaR/ES hesaplama yok.
- **GAP-RISK-04 (KRİTİK): ** Position sizing kodlanmamış.
- **GAP-RISK-05 (ORTA): ** Sektör/faktör/korelasyon limit kontrolü yok.
- **GAP-RISK-06 (ORTA): ** Gap_99 hesaplama yok.
- **GAP-RISK-07 (ORTA): ** STRESS_RISK_BUDGET_PCT ve PORTFOLIO_STRESS_CAP_PCT uygulanmıyor.
- **GAP-RISK-08 (DÜŞÜK): ** Kelly altyapısı yok.

## 3.4 Çözüm Önerileri (v3 Revize)

- **ÇÖZÜM-RISK-01: ** risk_engine.py implemente et. %100 test coverage.
- **ÇÖZÜM-RISK-02: ** Kill Switch state machine. 5 durum + hysteresis + 8 reset koşulu.
- **ÇÖZÜM-RISK-03: ** VaR/ES Historical Simulation.
- **ÇÖZÜM-RISK-04: ** Position sizing + 6 güvenlik kontrolü (Bölüm 1.3).
- **ÇÖZÜM-RISK-05: ** Sektör/faktör/korelasyon limit kontrolü.
- **ÇÖZÜM-RISK-06 (v3 DÜZELTME — GAP_99 None fallback): ** v2'de None dönüyordu, sonraki adım belirsizdi. v3: None → güvenli fallback:
  def compute_gap_99(self, overnight_returns_252):
    # Yalnızca NEGATIF gece boşlukları (long pozisyon için risk)
    downside_gaps = [r for r in overnight_returns_252 if r < 0]
    if len(downside_gaps) < 10:
      # Yetersiz örnek → None DÖNME, güvenli fallback uygula
      return None  # caller None → WAIT üretmeli
    gap_99 = abs(np.percentile(downside_gaps, 1))  # pozitif sayı
    return gap_99

  # AL Adım 11'de (position sizing):
  gap_99 = compute_gap_99(overnight_returns_252)
  if gap_99 is None:
    # Güvenilir fallback yok → yeni AL işlemi WAIT
    return WAIT('GAP_99_INSUFFICIENT_DATA')
  exit_stress = min(stop_active, entry × (1 - gap_99))
  # Q_gap hesapla

  # Mevcut pozisyonlar için (SAT tarafı):
  # gap_99 None → exit_stress = stop_active (konservatif)
  # Q_gap = Q_planned (gap stresi hesaba katma)
- **ÇÖZÜM-RISK-07 (v3 DÜZELTME — stress test portfolio_value): ** v2 yalnızca pozisyon piyasa değeri kullanıyordu. v3: toplam net özkaynak + güncel piyasa değeri:
  def run_stress_test(self, portfolio, scenarios):
    for scenario in scenarios:
      # 1. Toplam net özkaynak (nakit + pozisyonlar - borç)
      cash = portfolio.cash_balance  # nakit dahil
      positions_market_value = sum(
        p.current_quantity × p.current_price  # GÜNCEL fiyat, avg_entry DEĞİL
        for p in portfolio.positions
      )
      debt = portfolio.debt_balance  # borç dahil
      total_net_equity = cash + positions_market_value - debt

      # 2. Her pozisyon için stres P&L (güncel piyasa değeri üzerinden)
      position_stress_pnl = []
      for pos in portfolio.positions:
        current_mv = pos.current_quantity × pos.current_price  # güncel
        shock_return = scenario.get(pos.symbol, scenario.get('default_shock', -0.20))
        pos_pnl = current_mv × shock_return  # güncel MV × şok
        position_stress_pnl.append(pos_pnl)

      # 3. Nakit için senaryo etkisi (faiz şoku vb.)
      cash_stress_pnl = cash × scenario.get('cash_shock', 0)  # genelde 0

      # 4. Toplam stres kaybı
      total_stress_loss = sum(position_stress_pnl) + cash_stress_pnl  # negatif

      # 5. Stres sonrası net özkaynak
      stressed_equity = total_net_equity + total_stress_loss

      # 6. Stres drawdown (peak → trough)
      stress_max_dd = compute_max_drawdown_under_stress(portfolio, scenario)

      # 7. Eşik kontrolü (toplam net özkaynağa oran)
      stress_loss_pct = total_stress_loss / total_net_equity  # negatif oran
      if stress_max_dd < -0.20:  # MaxDD > 20%
        return WARNING_STRESS_TEST_FAILED
      if stress_loss_pct < -0.08:  # PORTFOLIO_STRESS_CAP %8 kayıp
        return STRESS_CAP_BREACH

  # Düzeltmeler:
  # - portfolio_value = positions MV DEĞİL, total_net_equity (nakit+pozisyon-borç)
  # - pos_pnl = avg_entry_price DEĞİL, current_price (güncel piyasa değeri)
  # - nakit için senaryo etkisi (cash_shock) hesaba kat
  # - borç hesaba kat
- **ÇÖZÜM-RISK-08: ** risk_engine.py için 5 test dosyası oluştur.

---


# Denetim 4: Veri Güvenilirliği (PIT, Gecikme, Eksik Veri, Kaynak Çelişkileri)


## 4.1 Şartname Gereksinimleri (Bölüm 76.9, 76.12, 80A.4)


### PIT Kuralları (Bölüm 76.9):


| Kural | Değer | Açıklama |
| --- | --- | --- |
| PIT_MANDATORY | true | Tüm backtest zorunlu |
| PIT filter | available_at <= decision_time | Tek kanonik filtre |
| Zorunlu alanlar | asof_date, available_at, revision_no, source, quality_status | 5 alan |
| PIT ihlali | Test INVALID | Backtest geçersiz |


## 4.2 Mevcut Uygulama Durumu


| Bileşen | Durum | Not |
| --- | --- | --- |
| pit_guard.py (EK-G.1) | EVET | filter_pit_records |
| pit_store.py | YOK | SPECIFIED_NOT_IMPLEMENTED |
| OHLCV girdi PIT kontrolü | YOK | available_at kontrolü yok |
| Data Sanity Guard | KISMİ | available_at yok; corrupted close tespiti yok |
| UNTRUSTED_DATA izolasyonu | YOK | Ajan güvenliği yok |
| RBAC imzalı onay | YOK | committee_approved plain boolean |
| Audit log immutability | YOK | audit_trail.py yok |


## 4.3 Tespit Edilen Boşluklar (10 gap, 3 KRİTİK)

- **GAP-DATA-01 (KRİTİK): ** pit_store.py yok.
- **GAP-DATA-02 (KRİTİK): ** OHLCV girdi PIT kontrolü yok. available_at None → veri geçebilir.
- **GAP-DATA-03 (KRİTİK): ** audit_trail.py yok. İlke 9 ihlal.
- **GAP-DATA-04 (ORTA): ** asof_date ve revision_no kodda yok.
- **GAP-DATA-05 (ORTA): ** Data Sanity Guard eksik.
- **GAP-DATA-06 (ORTA): ** UNTRUSTED_DATA izolasyonu yok.
- **GAP-DATA-07 (ORTA): ** RBAC imzalı onay yok.
- **GAP-DATA-08 (DÜŞÜK): ** SEC EDGAR PIT riski.
- **GAP-DATA-09 (DÜŞÜK): ** FRED/ALFRED PIT riski.
- **GAP-DATA-10 (DÜŞÜK): ** EOD mode liquidity_confidence INFERRED vs UNKNOWN.

## 4.4 Çözüm Önerileri (v3 Revize)

- **ÇÖZÜM-DATA-01 (v2 revize): ** pit_store.py. UNIQUE(entity_id, asof_date, data_type, source, revision_no). Kalıcı entity_id.
- **ÇÖZÜM-DATA-02 (v2 revize): ** PIT kontrolü. available_at None → PIT_MISSING ile reddet.
- **ÇÖZÜM-DATA-03 (v2 revize): ** audit_trail.py. Hash chain + erişim izinleri + WORM yedek. UPDATE/DELETE yasağı tek başına yeterli değil.
- **ÇÖZÜM-DATA-04: ** PositionState/SatDecision'a asof_date, revision_no ekle.
- **ÇÖZÜM-DATA-05 (v2 revize): ** Data Sanity Guard. Corporate action kontrolü ÖNCE, close/prev_close %50 SONRA. close/prev_close %50 doğrudan veri bozukluğu sayılmaz — split, dividend, gerçek piyasa hareketi olabilir.
- **ÇÖZÜM-DATA-06: ** UNTRUSTED_DATA wrapper.
- **ÇÖZÜM-DATA-07 (v2 revize): ** RBAC. StaticLock Python sınıfı güvenlik SAĞLAMAZ. OAuth2/OIDC + asimetrik imza + ayrı yetki servisi.
- **ÇÖZÜM-DATA-08 (v2 revize): ** SEC EDGAR. accn → submissions API → acceptanceDateTime eşleştirme. Her fact'te acceptanceDateTime yok.
- **ÇÖZÜM-DATA-09: ** FRED/ALFRED. realtime_end filtresi.
- **ÇÖZÜM-DATA-10: ** EOD mode liquidity_confidence "UNKNOWN".

---


# Denetim 5: Test ve Doğrulama (Şartname Testlerinin Uygulanması)


## 5.1 Şartname Gereksinimleri (Bölüm 81, 81A, 85)


### Walk-Forward Backtest (Bölüm 81):


| Parametre | Eşik | Kural |
| --- | --- | --- |
| Window | 9 ay IS / 3 ay OOS | min 12 ay toplam OOS |
| Survivorship-free | ZORUNLU | Delisted/merged/bankrupt dahil |
| Sharpe | > 1.0 | t-stat > 2.0 |
| Sortino | > 1.2 | ZORUNLU |
| MaxDD | ≤ 0.20 | Backtest |
| Permutation p | < 0.05 | FDR |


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


EK-G.5 31 test içeriyor. test_min_edge_safety_margin_asymmetric EKSİK (AL testi). Walk-forward backtest ve 4-lü ablation HİÇ çalıştırılmadı.


## 5.3 Test Kanıtı Ayrımı — 4 Aşama (v3 vurgulu)


v1 coverage oranlarını doğrulanmış gibi sunuyordu. Test kanıtı 4 ayrı aşamada değerlendirilmelidir:


| Aşama | Kriter | Durum | Not |
| --- | --- | --- | --- |
| 1. Test kodunun belgede bulunması | EK-G.5'te test kodu var | EVET | Test yazılmış |
| 2. Testin çalıştırılması | Bağımsız CI'da pytest | BELİRSİZ | commit SHA, branch, Python sürümü, coverage.xml kanıt sunulmadı |
| 3. Uygulama deposuna entegrasyon | Gerçek GitHub projesinde mi? | HAYIR | ARFEZ_AI_v6.2.1_FINAL deposunda HİÇ .py yok |
| 4. Canlıya hazır | Tüm kapıları geçti | HAYIR | Walk-forward/ablation/regression/Gate — hiçbiri tam |


**Sonuç:** A4'ün coverage oranları (%69, %88, %46) ancak A4'ün kendi ortamında çalıştığını gösterir. Bağımsız doğrulama yoktur. Gerçek uygulama deposuna entegre edilmediği için (aşama 3) bu oranlar pratik anlamda kullanılamaz.


## 5.4 Tespit Edilen Boşluklar (9 gap, 4 KRİTİK)

- **GAP-TEST-01 (KRİTİK): ** test_min_edge_safety_margin_asymmetric EKSİK (AL testi).
- **GAP-TEST-02 (KRİTİK): ** 100/100 regression test eksik. 4 girdi hash, 5 çıktı alanı doğrulanmıyor.
- **GAP-TEST-03 (KRİTİK): ** Walk-forward backtest YOK.
- **GAP-TEST-04 (KRİTİK): ** 4-lü ablation YOK.
- **GAP-TEST-05 (ORTA): ** BASE_CFG 2 rejim tanımlı (RISK_ON, RISK_OFF). 4 rejim eksik.
- **GAP-TEST-06 (ORTA): ** PaperTradingGate in-memory only.
- **GAP-TEST-07 (ORTA): ** Test coverage eşikleri karşılanmıyor. A4 oranları bağımsız doğrulanmadı.
- **GAP-TEST-08 (DÜŞÜK): ** Test envanteri tutarsız (4/20/24+/31).
- **GAP-TEST-09 (ORTA): ** Test kanıtı 4 aşama ayrımı yapılmamış. v1 doğrulanmış gibi sundu.

## 5.5 Çözüm Önerileri

- **ÇÖZÜM-TEST-01: ** test_min_edge_safety_margin_asymmetric EK-G.5'e ekle (AL testi).
- **ÇÖZÜM-TEST-02: ** 100/100 regression: 5 çıktı alanını karşılaştır.
- **ÇÖZÜM-TEST-03: ** backtest_engine.py implemente et.
- **ÇÖZÜM-TEST-04: ** 4-lü ablation çalıştır.
- **ÇÖZÜM-TEST-05: ** BASE_CFG'ye 4 rejim ekle.
- **ÇÖZÜM-TEST-06: ** PaperTradingGate SQLite'a persist.
- **ÇÖZÜM-TEST-07: ** Coverage eşikleri. Bağımsız CI.
- **ÇÖZÜM-TEST-08: ** Test envanteri tek kaynak.
- **ÇÖZÜM-TEST-09: ** Test kanıtı 4 aşama için ayrı kanıt dosyaları:
  Aşama 1: EK-G.5 commit SHA + satır sayısı
  Aşama 2: CI log, pytest output, coverage.xml, Python sürümü
  Aşama 3: Gerçek uygulama reposuna PR/commit linki
  Aşama 4: PaperTradingGate 6 koşul + risk komitesi onayı

---


# Denetim 6: Gerçek Kod Uyumu (Doküman vs GitHub Uygulaması)


## 6.1 Modül Statüsü Çelişkisi


**GitHub deposu doğrulaması:** ARFEZ_AI_v6.2.1_FINAL deposu yalnızca 25 .md dosyası içerir — HİÇ .py dosyası yoktur. EK-G'deki Python kodu şartnameye gömülü prototiptir.


**Doğru statü:** portfolio_state_store.py, sell_engine.py, rotation_engine.py, gates.py, pipeline.py, tests/test_sat_v621.py için SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED. EK-G prototipi gerçek uygulamada çalıştırılmadan IMPLEMENTED olarak işaretlenmemelidir.


| Modül | EK-E.3.2 | EK-G Prototip | Durum |
| --- | --- | --- | --- |
| audit_trail.py | SPECIFIED_NOT_IMPLEMENTED | YOK | TUTARLI |
| pit_store.py | SPECIFIED_NOT_IMPLEMENTED | YOK (pit_guard.py var) | TUTARLI |
| risk_engine.py | SPECIFIED_NOT_IMPLEMENTED | YOK | TUTARLI |
| scoring_engine.py | SPECIFIED_NOT_IMPLEMENTED | YOK | TUTARLI |
| backtest_engine.py | SPECIFIED_NOT_IMPLEMENTED | YOK | TUTARLI |
| forecast_engine.py | SPECIFIED_NOT_IMPLEMENTED | YOK | TUTARLI |
| execution_adapter.py | SPECIFIED_NOT_IMPLEMENTED | YOK | TUTARLI |
| portfolio_state_store.py | SPECIFIED_NOT_IMPLEMENTED | EVET (EK-G.2 prototip) | ÇELİŞKİ — gerçek: SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED |
| sell_engine.py | SPECIFIED_NOT_IMPLEMENTED | EVET (EK-G.3 prototip) | ÇELİŞKİ — gerçek: SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED |
| rotation_engine.py | IMPLEMENTED | EVET (EK-G.4a prototip) | ÇELİŞKİ — gerçek: SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED |
| gates.py | IMPLEMENTED | EVET (EK-G.4b prototip) | ÇELİŞKİ — gerçek: SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED |
| pipeline.py | IMPLEMENTED | EVET (EK-G.4c prototip) | ÇELİŞKİ — gerçek: SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED |
| tests/test_sat_v621.py | IMPLEMENTED | EVET (EK-G.5 prototip) | ÇELİŞKİ — gerçek: SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED |


## 6.2 PositionState Şema Çelişkisi


**Bölüm 80A.1: 27+ alan. EK-G.2: 24 alan. Eksik: 12+ alan.**


## 6.3 SatDecision Şema Çelişkisi


**Bölüm 77A JSON output şeması (satır 4148-4200): 29 alan. EK-G.3: 23 alan. Eksik: 19 alan.**


## 6.4 Audit Trail Çelişkisi (v3 düzeltme)


**v3 düzeltme:** v2 "33 zorunlu alan" demişti, kendi tablosunda 35 satır vardı. v3: EK-F satır 6766-6799 yeniden sayım — **34 zorunlu alan**. EK-G.4c apply_execution yalnızca 5 alan persist ediyor. 29 alan eksik.


## 6.5 Hardcoded Magic Numbers


| Değer | Konum | Durum |
| --- | --- | --- |
| crowding_score × 10.0 | L389 | EK-F'de tanımsız |
| close × 0.999 cap | L670 | Spec'te yok |
| entry × 1.15 default target | L731 | Spec'te yok |
| 0.015 default median_spread | L740 | Spec'te yok |
| 50,000,000 default adv_20 | L741 | Spec'te $20M min var |
| 100 - exit_risk × 0.5 | L801 | Spec'te tanımsız |


## 6.6 EARNINGS_GAP_ALARM_5 — v1 Hatası Düzeltildi


**Bölüm 76.8 satır 3694:** "EARNINGS_GAP_ALARM_PCT 0.05 — >%5 ise pozisyon %50 küçültülür". Kod spec'e UYUMLU. GAP-SAT-10 kaldırıldı.


## 6.7 PYRAMID_CANDIDATE


EK-G.4c üretiyor, Bölüm 77 matrisinde TANIMSIZ. Çözüm: spec'e ekle.


## 6.8 front_run_tp_executed Lock Timing — v2 Revize Edildi


v1 "spec-kod uyumlu" demişti. v2'de düzeltildi: apply_execution başarısız → lock kalıcı yanar. Çözüm: rollback mekanizması (ÇÖZÜM-SAT-13).


## 6.9 PaperTradingGate In-Memory


In-memory only. Restart'ta sıfırlanıyor. Çözüm: SQLite persist.


## 6.10 Canlı Kilit Spec Çelişkisi (v3 YENİ — KRİTİK)


**Şartname kendi içinde çelişkili:**


| Şartname Satırı | İfade | Yorum |
| --- | --- | --- |
| Satır 42 | LIVE_EXECUTION_ALLOWED: false (statik kilit) | Statik kilit — açılamaz |
| Satır 3764 | yalnızca PaperTradingGate.can_unlock_live() koşulları sağlandığında ve risk komitesi manuel onayıyla açılabilir | PaperTradingGate açabilir |
| Satır 3806 | LIVE_EXECUTION_ALLOWED açılamaz (Bölüm 85.1, PaperTradingGate) | PaperTradingGate açabilir |
| Satır 5946 | Tüm koşullar sağlandığında can_unlock_live() (True) döndürür ve LIVE_EXECUTION_ALLOWED false → true geçirilebilir | PaperTradingGate açabilir |


**Çelişki:** Satır 42 "statik kilit" diyor, satır 3764/3806/5946 PaperTradingGate'in kilidi açabileceğini söylüyor. Bu çelişki spec düzeyinde çözülmelidir — yalnızca rapor önerisi olarak kalmamalı.


**Çözüm (Spec düzeltmesi):**


Şartname Bölüm 76.11.0 ve 85.1 şu şekilde düzeltilmeli:

1. **Satır 42:** "LIVE_EXECUTION_ALLOWED: false (statik kilit — yalnızca authorization service üzerinden açılabilir)"

2. **Satır 3764/5946:** "PaperTradingGate.can_unlock_live() 6 koşulu sağladığında 'UNLOCK_READY' önerisi üretir. Bu öneri yalnızca risk komitesi manuel onayı + authorization service imzalı karar ile LIVE_EXECUTION_ALLOWED = true'ya çevrilir."

3. **PaperTradingGate.can_unlock_live() dönüş:** `(True, 'UNLOCK_READY')` — 'UNLOCKED' değil. Gerçek unlock authorization service'de.

4. **Authorization service (yeni):** RBAC + dijital imza + audit log. LIVE_EXECUTION_ALLOWED kilit state'i ayrı serviste tutulur. Application kodu READ-ONLY görür.

Bu düzeltme olmadan, PaperTradingGate'in kilit açabileceği ifadesi güvenlik açığıdır — LLM metni veya kod içi atama ile kilit açılabilir (Bölüm 76.12 ihlal).


## 6.11 Çözüm Önerileri Özeti

- **ÇÖZÜM-KOD-01: ** EK-E.3.2: 6 modül için SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED (IMPLEMENTED değil).
- **ÇÖZÜM-KOD-02: ** PositionState 12 alan ekle.
- **ÇÖZÜM-KOD-03: ** SatDecision 19 alan ekle.
- **ÇÖZÜM-KOD-04: ** audit_trail.py 34 alan + hash chain.
- **ÇÖZÜM-KOD-05: ** Magic number'ları EK-F'e taşı.
- **ÇÖZÜM-KOD-06: ** EARNINGS_GAP_ALARM_5 spec'e uyumlu — reason code tanımı ekle.
- **ÇÖZÜM-KOD-07: ** PYRAMID_CANDIDATE Bölüm 77'ye ekle.
- **ÇÖZÜM-KOD-08: ** PaperTradingGate SQLite persist.
- **ÇÖZÜM-KOD-09: ** Bölüm 80A.6 yorum: 15 → 24 kolon.
- **ÇÖZÜM-KOD-10 (v3 YENİ): ** Canlı kilit spec düzeltmesi. Satır 42, 3764, 3806, 5946 çelişkisini çöz. PaperTradingGate 'UNLOCK_READY' önerisi üretir; authorization service unlock uygular. Spec düzeyinde çözülmeden application kodu güvenli değil.

---


# Bölüm 7: Eksik Denetim Maddeleri (v3 Teknik Düzeltmeler)


v2'de eklenen 8 denetim maddesi. v3'te 5 madde teknik olarak revize edilmiştir.


## 7.1 SAT Önerisi vs Gerçekleşmiş Satış (P0)


**Sorun:** run_sat_step() karar üretince apply_execution() çağırıyor. Gerçek dolum teyidi olmadan satış tamamlanmış sayılmamalı.


**v3 Çözüm:** Karar ve gerçekleşme ayrı katmanlar:


```
  # 1. SAT motor: SatDecision üretir (öneri)
  decision = sell_engine.evaluate(pos, md, ks, now)

  # 2. Execution adapter: Broker'a emir gönderir
  order = execution_adapter.submit_order(decision)

  # 3. Broker fill confirmation bekle (asenkron)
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
```


## 7.2 Nakit Mutabakatı (P0) — v3 Revize


**v2 hatası:** v2 yalnızca broker_fill_id kontrolü öneriyordu. Bu tek başına nakit defteri oluşturmaz.


**v3 Cozum -- 5 katmanli cash ledger:**


```
  class CashLedger:
    def __init__(self, db_path):
      self.conn = sqlite3.connect(db_path)
      # Her nakit hareketi kayıt

    # 1. FILL IDEMPOTENCY: Her dolum benzersiz fill_id ile tek kez işlenir
    def credit(self, source, amount, decision_id, broker_fill_id):
      # Aynı broker_fill_id ile ikinci credit → reddet
      if self.conn.execute(
        'SELECT 1 FROM cash_movements WHERE broker_fill_id = ?',
        (broker_fill_id,)).fetchone():
        return  # idempotent — zaten işlendi
      self.conn.execute('INSERT INTO cash_movements ...')

    # 2. KOMİSYON DÜŞÜMÜ: Brüt satış → net nakit
    def credit_from_sale(self, fill_qty, fill_price, commission, decision_id, fill_id):
      gross = fill_qty × fill_price
      net = gross - commission  # komisyon düş
      self.credit('SAT_EXIT', net, decision_id, fill_id)
      # Komisyon ayrı kalem olarak audit'e yaz
      self.audit_expense('COMMISSION', commission, decision_id, fill_id)

    # 3. RESERVED CASH: Bekleyen AL emirleri için nakit ayrılır
    def reserve_for_pending_buy(self, order_id, amount):
      available = self.available_balance()
      if amount > available:
        raise InsufficientCashError()
      self.conn.execute('INSERT INTO reserved_cash ...')

    def available_balance(self):
      # Yalnızca broker_fill_id != None olan credit'ler
      # Eksi reserved_cash (bekleyen AL emirleri)
      return self.conn.execute(
        'SELECT SUM(CASE WHEN type="credit" THEN amount ELSE -amount END) '
        'FROM cash_movements WHERE broker_fill_id IS NOT NULL'
      ).fetchone()[0] - self.reserved_total()

    # 4. IPTAL VE KISMI DOLUM: Bekleyen emir iptali → reserved serbest
    def cancel_order(self, order_id):
      self.conn.execute('DELETE FROM reserved_cash WHERE order_id = ?', (order_id,))
      audit_log('ORDER_CANCELLED', order_id=order_id)

    # 5. PERIYODIK MUTABAKAT: Broker bakiyesi ile karşılaştır
    def reconcile_with_broker(self, broker_balance, as_of_date):
      system_balance = self.available_balance()
      diff = system_balance - broker_balance
      if abs(diff) > 0.01:  # $0.01 tolerans
        audit_log('CASH_RECONCILIATION_MISMATCH',
          system=system_balance, broker=broker_balance, diff=diff)
        return RECONCILIATION_REQUIRED
      return OK
```


## 7.3 AL/SAT Koordinasyonu (P0) — v3 Transaction Outbox


**v2 hatası:** v2 "tek transaction içinde execution_adapter.submit()" öneriyordu. Bu iki sorun yaratır: (1) DB transaction açıkken broker ağ isteği = kilitlenme; (2) DB transaction ve broker işlem atomik değil — broker kabul edip DB fail ederse iki farklı durum.


**v3 Çözüm — Transactional Outbox Pattern:**


```
  # 1. Kararları aynı snapshot üzerinde üret
  def run_decision_cycle(symbol, now):
    snapshot = store.get_snapshot(now)  # tek portföy + piyasa snapshot
    al_decision = al_engine.evaluate(symbol, snapshot.market, snapshot.portfolio, now)
    sat_decision = sat_engine.evaluate(
      snapshot.portfolio.get_position(symbol),
      snapshot.market, snapshot.portfolio.ks_state, now)
    coordinated = coordinator.resolve_action(al_decision, sat_decision, ...)

    # 2. Koordinasyon sonucunu DB'ye kaydet (TRANSACTION OUTBOX)
    with store.transaction() as tx:
      # 2a. Karar kaydı
      tx.insert('decisions', coordinated.to_dict())
      # 2b. Outbox tablosuna emir gönderim görevi ekle
      tx.insert('outbox', {
        'decision_id': coordinated.decision_id,
        'order_payload': coordinated.to_order_json(),
        'status': 'PENDING',
        'created_at': now
      })
      # 2c. Pozisyon durumunu 'PENDING_EXECUTION' olarak işaretle
      tx.update('positions', {status: 'PENDING_EXECUTION'},
                where={'position_id': coordinated.position_id})
      # DB transaction commit — broker'a henüz istek YOK

    # 3. Emir gönderimini AYRI worker yürütür (async)
    # Broker'a ağ isteği DB transaction DIŞINDA

  # Outbox worker (ayrı process):
  class OutboxWorker:
    def process_next(self):
      # PENDING outbox kaydı al (atomik — SKIP LOCKED)
      task = self.db.execute(
        'SELECT * FROM outbox WHERE status = "PENDING" '
        'ORDER BY created_at LIMIT 1 FOR UPDATE SKIP LOCKED'
      ).fetchone()
      if not task: return

      # Status'u PROCESSING'ye çevir (idempotency)
      self.db.execute('UPDATE outbox SET status = "PROCESSING" WHERE id = ?', (task.id,))
      self.db.commit()

      try:
        # Broker'a emir gönder
        order = self.broker.submit_order(task.order_payload)
        # Broker kabul etti → outbox SENT
        self.db.execute(
          'UPDATE outbox SET status = "SENT", broker_order_id = ? WHERE id = ?',
          (order.id, task.id))
        self.db.commit()
      except BrokerError as e:
        # Broker reddetti → outbox FAILED, retry
        self.db.execute(
          'UPDATE outbox SET status = "FAILED", error = ?, retry_count = retry_count + 1 '
          'WHERE id = ?', (str(e), task.id))
        self.db.commit()
        if task.retry_count >= MAX_RETRY:
          # Max retry → pozisyon durumunu geri al
          self.db.execute(
            'UPDATE positions SET status = "HOLD" WHERE position_id = ?',
            (task.decision_id,))

  # 4. Broker dolumu geldikten sonra pozisyon ve nakit güncelle
  class FillProcessor:
    def process_fill(self, broker_order_id, fill_qty, fill_price, fill_id):
      # Idempotency: aynı fill_id ile ikinci process → reddet
      if self.db.execute(
        'SELECT 1 FROM fills WHERE broker_fill_id = ?', (fill_id,)).fetchone():
        return  # zaten işlendi

      with self.db.transaction() as tx:
        # Pozisyon güncelle
        tx.update_position(broker_order_id, fill_qty, fill_price)
        # Nakit güncelle (cash_ledger)
        tx.cash_ledger.credit_from_sale(fill_qty, fill_price, commission, ...)
        # Fill kaydı
        tx.insert('fills', {broker_fill_id: fill_id, ...})
        # Pozisyon durumunu ACTIVE'e çevir
        tx.update('positions', {status: 'ACTIVE'}, ...)
```


## 7.4 İşlem Sonrası Pozisyon Limiti (P1) — v3 projected_weight Revize


**v2 hatası:** v2 yalnızca current_weight + planned_weight hesaplıyordu. Gerçek uygulamada 5 ek faktör hesaba katılmalı.


**v3 Çözüm — 5 faktörlü projected_weight:**


```
  def check_position_limit(symbol, current_weight, planned_qty, entry_price,
                            portfolio, pending_orders, same_cycle_decisions):
    portfolio_value = portfolio.total_net_equity  # nakit + pozisyon - borç

    # 1. Mevcut pozisyon ağırlığı
    planned_weight = (planned_qty × entry_price) / portfolio_value

    # 2. Bekleyen AL emirleri (henüz dolmamış)
    pending_buy_weight = sum(
      (o.qty × o.price) / portfolio_value
      for o in pending_orders
      if o.symbol == symbol and o.side == 'BUY' and o.status == 'PENDING'
    )

    # 3. Bekleyen SAT emirleri (kısmi dolum sonrası kalan)
    pending_sell_weight = sum(
      (o.remaining_qty × o.price) / portfolio_value
      for o in pending_orders
      if o.symbol == symbol and o.side == 'SELL' and o.remaining_qty > 0
    )

    # 4. Aynı çevrimdeki diğer AL kararları
    same_cycle_buy_weight = sum(
      (d.qty × d.price) / portfolio_value
      for d in same_cycle_decisions
      if d.symbol == symbol and d.action == 'BUY_CANDIDATE'
    )

    # 5. Projected weight (tüm faktörler dahil)
    projected_weight = (current_weight
                       + planned_weight
                       + pending_buy_weight
                       - pending_sell_weight
                       + same_cycle_buy_weight)

    # Pozisyon limiti
    if projected_weight > MAX_POSITION_WEIGHT (0.07):
      max_allowed = (MAX_POSITION_WEIGHT - current_weight
                    - pending_buy_weight + pending_sell_weight
                    - same_cycle_buy_weight) × portfolio_value / entry_price
      if max_allowed < 1:
        return WAIT('POSITION_WEIGHT_LIMIT')
      return max_allowed  # küçültülmüş lot

    # Sektör limiti (aynı 5 faktör sektör için)
    sector = get_sector(symbol)
    current_sector_weight = sum(
      w for s, w in portfolio.weights.items() if get_sector(s) == sector
    )
    projected_sector_weight = (current_sector_weight + planned_weight
                              + pending_buy_weight - pending_sell_weight
                              + same_cycle_buy_weight)
    if projected_sector_weight > MAX_SECTOR_WEIGHT (0.25):
      return WAIT('SECTOR_WEIGHT_LIMIT')

    # Faktör limiti (aynı 5 faktör)
    factor = get_factor(symbol)  # AI, Energy, etc.
    # ... benzer hesaplama

    return planned_qty

  # Fiyat değişimi: her karar çevriminde portfolio_value yeniden hesaplanır
  # → projected_weight güncel fiyatlarla
```


## 7.5 Kill Switch Tüm Karar Yollarına + Emir Yetkisi Ayrımı (P0) — v3 Revize


**v2 hatası:** v2 "SAT emirleri KS ne olursa oksun gönderilir" diyordu. Bu tehlikeli derecede geniş. Bölüm 80.3 (satır 5231) doğrulandı: Kill Switch tek başına broker emri gönderme yetkisi YOK. Emir iletimi ayrıca yetkilendirilmeli (Bölüm 80.3, satır 5020: "BROKER_CONNECTED modunda SAT TRIM/EXIT önerileri otomatik emir olarak gönderilmez; AUTO_EXECUTE_DEFAULT = false").


**v3 Çözüm — KS state + execution authority ayrımı:**


```
  # Kill Switch state her katmanda kontrol edilir AMA yetki ayrı

  # 1. AL motoru (Adım 1):
  if ks_state in {RESTRICTED, TRIGGERED, LATCHED, RECOVERING}:
    return WAIT('KILL_SWITCH_LOCK')  # yeni AL yok

  # 2. SAT motoru (Adım 1 + Adım 5 regime override):
  # SAT ÖNERİ üretir — emir DEĞİL
  if ks_state == LATCHED:
    return SatDecision(action='EXIT', reason='KILL_SWITCH_LATCHED_FORCED_EXIT')
  if ks_state == DISABLED:
    return SatDecision(action='HOLD', reason='SAT_DISABLED')
  # Adım 5: regime override (GAP-SAT-01)
  # SAT devam eder, sadece M/α sıkılaşır

  # 3. Rotation engine:
  if ks_state in {RESTRICTED, TRIGGERED, LATCHED}:
    return PARKED_TBILL  # rotasyon yok

  # 4. Execution adapter (EMİR YETKİSİ — Bölüm 80.3):
  # SAT TRIM/EXIT öneri → emir dönüşümü AYRI katman
  def submit_order(self, decision):
    # 4a. execution_mode kontrol
    if self.execution_mode == 'DISABLED':
      return OrderResult(status='REJECTED', reason='EXECUTION_DISABLED')
    # DISABLED modunda HİÇ emir gönderme

    # 4b. KS state kontrol (emir yetkisi için)
    if decision.side == 'BUY':
      if ks_state != 'NORMAL':
        return OrderResult(status='REJECTED', reason=f'KILL_SWITCH_{ks_state}')
      # AL emirleri yalnızca KS NORMAL'de

    # SAT emirleri (TRIM/EXIT): KS ne olursa olsun ÖNERİ üretilebilir
    # AMA emir gönderimi için ek yetki:
    if decision.side in ['TRIM', 'EXIT']:
      # AUTO_EXECUTE_DEFAULT kontrol (Bölüm 80.3)
      if not self.auto_execute_default:
        # Manuel onay bekle
        return OrderResult(status='PENDING_MANUAL_APPROVAL',
                          reason='AUTO_EXECUTE_DISABLED')
      # KS LATCHED'de SAT EXIT zorunlu ama yine de broker yetkisi gerek
      if ks_state == 'LATCHED':
        # LATCHED: tüm pozisyonlar kapatılır AMA broker bağlantısı şart
        if self.execution_mode != 'BROKER_CONNECTED':
          return OrderResult(status='REJECTED',
                           reason='LATCHED_REQUIRES_BROKER')
        # Broker'a gönder
        return self.broker.submit(decision)
      # KS TRIGGERED: SAT TRIM/EXIT öneri → broker yetki + onay
      return self.broker.submit(decision)  # yetki sonrası

  # 5. PaperTradingGate:
  if ks_state != NORMAL:
    return (False, f'KILL_SWITCH_{ks_state}')  # UNLOCK_READY değil

  # ÖZET: KS emir yetkisi VERMEZ. SAT öneri üretir, emir ayrı yetki katmanı.
  # DISABLED modunda hiç emir. LATCHED'de dahi broker bağlantısı şart.
```


### 7.5.2 KS TRIGGERED %50 Azaltma Dağıtım Algoritması (v3 YENİ)


**Şartname Bölüm 80.4 (satır 5249-5253):** TRIGGERED'da portföy geneli %50 azaltma + SAT hisse bazlı kararlar paralel. "toplam azaltma = max(KS_portföy %50, hisse_SAT %50)". Ama dağıtım algoritması spec'te yok. v3 çözümü:


```
  def ks_triggered_reduction_distribution(portfolio, sat_decisions, broker_fills):
    """KS TRIGGERED: portföy geneli %50 azaltma + SAT hisse bazlı kararlar."""

    # 1. Portföy bazında hedef azaltım miktarı
    total_mv = sum(p.current_quantity × p.current_price for p in portfolio.positions)
    target_reduction_mv = total_mv × 0.50  # %50 azaltma hedefi

    # 2. Hisse bazında SAT kararları (zaten üretilmiş)
    # sat_decisions: {symbol: SatDecision(action, sell_qty, sell_fraction)}

    # 3. Her pozisyon için: KS hedefi vs SAT kararı → max() al
    combined_actions = {}
    cumulative_reduction = 0

    for pos in portfolio.positions:
      pos_mv = pos.current_quantity × pos.current_price

      # KS hedefi: her pozisyon için %50 azalt (portföy hedefine ulaşana kadar)
      remaining_target = target_reduction_mv - cumulative_reduction
      if remaining_target <= 0:
        ks_target_qty = 0  # hedefe ulaşıldı
      else:
        # Bu pozisyonun portföydeki oranı kadar azalt
        pos_weight = pos_mv / total_mv
        ks_target_mv = min(remaining_target, pos_mv × 0.50)  # pozisyon başına max %50
        ks_target_qty = floor(ks_target_mv / pos.current_price)

      # SAT kararı
      sat_decision = sat_decisions.get(pos.symbol)
      sat_qty = sat_decision.sell_qty if sat_decision else 0

      # max() — daha agresif olan geçerli (sermaye koruma > getiri)
      combined_qty = max(ks_target_qty, sat_qty)

      # Mükerrer satış önleme: bugün zaten satılmış mı?
      today_fills = [f for f in broker_fills
                    if f.symbol == pos.symbol and f.timestamp.date() == today]
      already_sold_qty = sum(f.filled_qty for f in today_fills)
      net_qty = max(0, combined_qty - already_sold_qty)  # mükerrer önleme

      combined_actions[pos.symbol] = {
        'ks_target_qty': ks_target_qty,
        'sat_qty': sat_qty,
        'combined_qty': combined_qty,
        'already_sold_today': already_sold_qty,
        'net_qty_to_sell': net_qty,
        'reason': 'KS_TRIGGERED_50PCT_OR_SAT_WHICHEVER_GREATER'
      }

      cumulative_reduction += net_qty × pos.current_price

    # 4. Hedef takibi: cumulative_reduction vs target_reduction_mv
    shortfall = target_reduction_mv - cumulative_reduction
    if shortfall > 0:
      # Hedefe ulaşılmadı — ek satış gerekli
      # En yüksek Exit_Risk_Score pozisyonlarından ek azalt
      additional = select_additional_reductions(portfolio, shortfall,
                                               exclude=combined_actions.keys())
      combined_actions.update(additional)

    # 5. Gerçekleşen dolum takibi (broker fill sonrası)
    # Her fill için: combined_actions[symbol].filled_qty += fill.qty
    # Hedef vs gerçekleşen karşılaştırma → audit

    return combined_actions

  # ÖRNEK:
  # Portföy: $100K total
  # KS TRIGGERED → hedef: $50K azalt
  # Pozisyon A: $40K (%40) — SAT TRIM_25 önerdi ($10K azalt)
  #   KS hedefi: min($50K, $40K×0.50=$20K) = $20K
  #   max($20K, $10K) = $20K → A'dan $20K sat
  # Pozisyon B: $30K (%30) — SAT EXIT önerdi ($30K azalt)
  #   KS hedefi: min($30K, $30K×0.50=$15K) = $15K
  #   max($15K, $30K) = $30K → B'den $30K sat (EXIT)
  # Pozisyon C: $30K (%30) — SAT HOLD önerdi
  #   KS hedefi: remaining $50K-$20K-$30K = $0 → ks_target=0
  #   max($0, $0) = $0 → C'den satma
  # Toplam: $20K + $30K = $50K ✓ hedefe ulaşıldı
```


## 7.6 Canlı İşlem Kilidinin Tek Sahibi (P0) — v3 Spec Düzeltmesi


**Sorun:** LIVE_EXECUTION_ALLOWED statik kilidi ile PaperTradingGate'in kilidi açabilmesi arasındaki çelişki. Şartname kendi içinde çelişkili (satır 42 vs 3764/3806/5946).


**v3 Çözüm — Spec düzeltmesi + authorization service (Bölüm 6.10'a bakın):**


```
  # 1. PaperTradingGate: 6 koşul → 'UNLOCK_READY' ÖNERİSİ üretir
  class PaperTradingGate:
    def can_unlock_live(self, ks_state) -> Tuple[bool, str]:
      if all_conditions_met:
        return (True, 'UNLOCK_READY')  # 'UNLOCKED' DEĞİL
      return (False, reason)

  # 2. Risk komitesi: 'UNLOCK_READY' + manuel onay → imzalı karar
  # 3. Authorization service (ayrı mikroservice):
  class AuthorizationService:
    def request_live_unlock(self, gate_result, risk_manager_jwt, signature, reason):
      # RBAC check: risk_manager rolü yetkili mi?
      if not verify_role(risk_manager_jwt, 'risk_manager'):
        return UnlockResult(status='DENIED', reason='UNAUTHORIZED_ROLE')
      # Dijital imza doğrula
      if not verify_signature(signature, risk_manager_public_key, gate_result):
        return UnlockResult(status='DENIED', reason='INVALID_SIGNATURE')
      # Lock state DB'de (application DB değil, ayrı auth DB)
      self.auth_db.execute(
        'UPDATE static_locks SET value = 1, unlocked_by = ?, unlocked_at = ?, '
        'reason = ?, signature = ? WHERE name = "LIVE_EXECUTION_ALLOWED"',
        (risk_manager_id, now, reason, signature))
      # Audit log (ayrı audit service)
      self.audit_service.log('LIVE_EXECUTION_UNLOCKED',
        signer=risk_manager_id, reason=reason)
      return UnlockResult(status='UNLOCKED')

  # 4. Execution adapter: LIVE_EXECUTION_ALLOWED READ-ONLY okur
  class ExecutionAdapter:
    def submit_order(self, decision):
      if not self.auth_service.get_lock('LIVE_EXECUTION_ALLOWED'):
        return OrderResult(status='REJECTED', reason='LIVE_EXECUTION_NOT_ALLOWED')
      # ... emir gönder

  # SPEC DÜZELTMESİ GEREKİR:
  # - Satır 42: 'statik kilit — yalnızca authorization service üzerinden'
  # - Satır 3764/5946: 'PaperTradingGate UNLOCK_READY önerisi üretir;
  #   gerçek unlock authorization service'de (risk komitesi onayı + imza)'
```


## 7.7 Ortak Snapshot ve Sürüm Tutarlılığı (P1)


**Sorun:** AL, SAT, risk, rotasyon farklı portföy durumlarını okursa kararlar çelişebilir.


**Çözüm:** Tek snapshot + sürüm stamp:


```
  snapshot_version = hash(portfolio_state + market_data + config_version)
  al_decision.snapshot_version = snapshot_version
  sat_decision.snapshot_version = snapshot_version
  # Audit: tüm kararlar aynı snapshot_version ile kaydedilir
```


## 7.8 Kısmi Dolum ve Emir Idempotency (P1)


**Sorun:** Aynı satışın yeniden işlenmesi, kısmi dolumun yanlış kaydedilmesi, mükerrer nakit yaratılması engellenmeli.


**Çözüm:** Idempotency key + kısmi dolum takibi (Bölüm 7.2 CashLedger ile entegre):


```
  class ExecutionAdapter:
    def submit_order(self, decision_id, ...):
      # Idempotency: aynı decision_id ile ikinci submit → mevcut emri dön
      if self.order_exists(decision_id):
        return self.get_order(decision_id)
      order = self.broker.submit(...)
      self.store_order(decision_id, order)
      return order

    def process_fill(self, order_id, fill_qty, fill_price, fill_id):
      # Idempotency: aynı fill_id ile ikinci process → reddet
      if self.fill_exists(fill_id):
        return  # zaten işlendi
      order = self.get_order(order_id)
      new_filled = order.filled_qty + fill_qty
      if new_filled > order.requested_qty:
        raise OverFillError()
      # CashLedger'a sadece yeni dolum miktarı (idempotency fill_id ile)
      cash_ledger.credit_from_sale(fill_qty, fill_price, commission,
                                   decision_id=order.decision_id,
                                   broker_fill_id=fill_id)
      order.filled_qty = new_filled
      order.status = 'FILLED' if new_filled == order.requested_qty else 'PARTIALLY_FILLED'
```


---


# Bölüm 8: Test Kanıtı Ayrımı (4 Aşama)


v1 coverage oranlarını doğrulanmış gibi sunuyordu. Test kanıtı 4 ayrı aşamada değerlendirilmelidir:


| Aşama | Kriter | Durum | Not |
| --- | --- | --- | --- |
| 1. Test kodunun belgede bulunması | EK-G.5'te test kodu var | EVET | Test yazılmış |
| 2. Testin çalıştırılması | Bağımsız CI'da pytest çalıştı | BELİRSİZ | commit SHA, branch, Python sürümü, coverage.xml kanıt sunulmadı |
| 3. Uygulama deposuna entegrasyon | Gerçek GitHub projesinde mi? | HAYIR | ARFEZ_AI_v6.2.1_FINAL deposunda HİÇ .py yok |
| 4. Canlıya hazır | Tüm kapıları geçti | HAYIR | Walk-forward/ablation/regression/Gate — hiçbiri tam |


**Sonuç:** A4'ün coverage oranları ancak A4'ün kendi ortamında çalıştığını gösterir. Bağımsız doğrulama yoktur. Gerçek uygulama deposuna entegre edilmediği için (aşama 3) bu oranlar pratik anlamda kullanılamaz.


---


# Özet: 6 Ana + 1 Ek Denetim Bulgular Matrisi (v3)


**v2 → v3 düzeltme:** v2 başlıkta "6 denetim" diyordu, özet tablosunda 7 satır vardı. v3: "6 Ana Denetim + 1 Ek Denetim (8 madde)" olarak netleştirildi.


| Denetim | Spec | Mevcut | Gap | Çözüm |
| --- | --- | --- | --- | --- |
| 1. AL Motoru | 14 adım | 10/14 YOK | 10 gap (5 KRİTİK) | 7 modül + ASYM_EDGE AL + 6 güvenlik |
| 2. SAT Motoru | 10 adım | 5 EVET, 5 KISMİ | 12 gap (1 KRİTİK) | KS override + hysteresis + lock rollback |
| 3. Portföy Riski | VaR/KS/limitler | 0% — risk_engine.py YOK | 8 gap (4 KRİTİK) | risk_engine + stress/Gap_99 revize |
| 4. Veri Güvenilirliği | PIT/Sanity/RBAC | 30% | 10 gap (3 KRİTİK) | pit_store + hash chain + RBAC servisi |
| 5. Test/Doğrulama | 20 test + ablation | 19/20 EVET, ablation YOK | 9 gap (4 KRİTİK) | Eksik test + backtest + 4 aşama kanıt |
| 6. Kod Uyumu | Spec vs EK-G | 5 çelişki + 29 eksik audit | 10 gap (0 KRİTİK) | SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED + kilit spec düzeltmesi |
| 7. EK: Eksik Denetimler | 8 madde (v3 revize) | Hepsi ele alınmadı | 8 gap (6 P0, 2 P1) | SAT öneri/gerçekleşme, nakit ledger 5 katman, transaction outbox, projected_weight 5 faktör, KS %50 dağıtım + emir yetkisi, kilit tek sahibi, snapshot, idempotency |


### Toplam Gap Sayısı (v3 Netleştirilmiş):


```
ANA DENETİM GAP'LERİ (kategorize):
  AL Motoru: 10 gap (5 KRİTİK) — v2'nin 9 sayımı düzeltildi
  SAT Motoru: 12 gap (1 KRİTİK) — v2'nin 3 KRİTİK iddiası düzeltildi
  Portföy Riski: 8 gap (4 KRİTİK)
  Veri Güvenilirliği: 10 gap (3 KRİTİK)
  Test/Doğrulama: 9 gap (4 KRİTİK)
  Kod Uyumu: 10 gap (0 KRİTİK)
  ANA TOPLAM: 59 gap (17 KRİTİK)

EK DENETİM MADDELERİ (ayrı kategori — ana gap'lerle çakışma YOK):
  7.1 SAT öneri vs gerçekleşme (P0)
  7.2 Nakit mutabakatı 5 katman (P0)
  7.3 Transaction outbox (P0)
  7.4 projected_weight 5 faktör (P1)
  7.5 KS %50 dağıtım + emir yetkisi (P0)
  7.6 Canlı kilit tek sahibi (P0)
  7.7 Snapshot tutarlılık (P1)
  7.8 Kısmi dolum idempotency (P1)
  EK TOPLAM: 8 madde (6 P0, 2 P1)

GENEL TOPLAM: 59 ana gap + 8 ek denetim maddesi
  KRİTİK: 17 (ana) + 6 P0 (ek) = 23 öncelikli

v2'den fark: v2 '66 gap (17 KRİTİK)' diyordu — sayım yöntemi belirsizdi.
v3: 59 ana + 8 ek = 67 toplam, 17 KRİTİK + 6 P0 ek.
```


### Öncelikli Düzeltme Yol Haritası (v3):

- **P0 — KRİTİK (17 ana + 6 ek = 23 öncelikli): ** 7 altyapı modülü. SAT KS override. 8 ek denetimden 6'sı P0: SAT öneri/gerçekleşme ayrımı, cash ledger 5 katman, transaction outbox, KS %50 dağıtım + emir yetkisi, canlı kilit tek sahibi (spec düzeltmesi), projected_weight 5 faktör.
- **P1 — YÜKSEK: ** Walk-forward backtest. 4-lü ablation. 100/100 regression. PaperTradingGate SQLite. 2 ek denetim (snapshot, idempotency). front_run_tp lock rollback. projected_weight.
- **P2 — ORTA: ** ±3 histerezis. OHLCV PIT. PositionState 12 alan. SatDecision 19 alan. 29 eksik audit. Magic number'lar EK-F'e. StaticLock → RBAC. Hash chain. SEC EDGAR accn. Stress test net equity. GAP_99 fallback.
- **P3 — DÜŞÜK: ** Spec-Kod isim senkron. EK-E.3.2 güncelle. Bölüm 80A.6 yorum. EARNINGS_GAP reason code. PYRAMID_CANDIDATE. Markdown. Test envanteri.

> **Nihai Karar (v3):** Sistem mevcut halde IMPLEMENTED_TESTED statüsüne ulaşmamıştır. LIVE_EXECUTION_ALLOWED açılmamalıdır. EK-G prototip kodu SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED statüsünde korunmalıdır. 17 KRİTİK gap + 6 P0 ek denetim maddesi kapatılana kadar sistem yalnızca PAPER simülasyon modunda araştırma için kullanılabilir.

**Spec düzeltmesi gerekli:** Canlı kilit çelişkisi (satır 42 vs 3764/5946) application kodu güvenli olmadan önce spec düzeyinde çözülmelidir.

---

<div align="center">


*ARFEZ AI v6.2.1 — 6 Denetim Başlığı Raporu v3 (Teknik Düzeltmeler) | 07 Aralık 2026 | GİZLİ*


*v2 sonrası 8 teknik düzeltme: execution authority, transaction outbox, KS %50 dağıtım, projected_weight, cash ledger, GAP_99 fallback, stress test, position sizing güvenlik*


</div>
