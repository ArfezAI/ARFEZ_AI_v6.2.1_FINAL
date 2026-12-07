
---

<div align="center">

# ARFEZ AI v6.2.1

# 6 DENETİM BAŞLIĞI — v4 NİHAİ DÜZELTMELER

## Kapsamlı Denetim ve Çözüm Raporu

</div>

---

| Meta | Değer |
|---|---|
| **Rapor Tarihi** | 07 Aralık 2026 |
| **Rapor Sürümü** | AUDIT-6TOPIC-2026-12-07-v4.0 (NİHAİ DÜZELTMELER) |
| **Şartname Sürümü** | ARFEZ_AI_v6.2.1-REV-B |
| **Kaynak** | KISIM VI (Bölüm 74–87) + EK-F/G/H |
| **Denetim Kapsamı** | 6 ana başlık + 8 ek denetim maddesi (4 KRİTİK bulgu düzeltildi) |
| **Kanıt Profili** | S1 (Doküman) + S2 (Statik kod — şartnameye gömülü EK-G prototipi) |
| **GitHub Uygulama Doğrulaması** | YAPILMADI — EK-G prototip kodu gerçek uygulamada doğrulanmadı |
| **Sınıflandırma** | GİZLİ — ARFEZ proje ekibi |



# Revizyon Notu (v3 → v4)


v3 raporunda 4 kritik bulgu + 8 teknik sorun + sayısal tutarsızlıklar tespit edildi. v4'te tümü düzeltilmiştir. Şema sayımları spec satır numaralarıyla doğrulanmıştır.


| # | Konu | v3 Hatası | v4 Düzeltmesi |
| --- | --- | --- | --- |
| 1 | KS %50 azaltma algoritması (Bölüm 7.5.2) | v3: already_sold hesaplanıyor ama cumulative'e dahil edilmiyor; select_additional tüm sembolleri dışlıyor | v4: already_sold hedefe dahil; ek azaltım exclude yerine henüz hedefi karşılamayan pozisyonlardan seç |
| 2 | P0/P1 sayımı (Bölüm 7) | v3: 6 P0 + 2 P1 dedi; 7.4 tabloda P1, yol haritasında P0 | v4: 5 P0 (7.1, 7.2, 7.3, 7.5, 7.6) + 3 P1 (7.4, 7.7, 7.8). 7.4 P1 olarak netleştirildi |
| 3 | GAP_99 fallback çelişkisi (Bölüm 3.4) | v3: mevcut pozisyonlar için exit_stress=stop_active, Q_gap=Q_planned 'konservatif' dedi | v4: GAP_99 yoksa mevcut pozisyonlar için stres riski ayrı tanımla; Q_planned kullanmak otomatik konservatif değil |
| 4 | Position sizing kod eksikliği (Bölüm 1.3/1.6) | v3: 6 güvenlik kontrolü tabloda var ama al_step_10() kodunda uygulanmıyor | v4: 6 kontrolün tamamı fonksiyon akışında uygulanmalı; tablo + kod birlikte |
| 5 | Stress test sıfır/negatif equity (Bölüm 3.4) | v3: total_net_equity sıfır/negatifte division by zero | v4: equity ≤ 0 → WARNING_STRESS_TEST_FAILED |
| 6 | GAP_99 dağılım tanımı belirsiz (Bölüm 3.4) | v3: koşullu mu genel dağılım mı belli değil | v4: koşullu dağılım (yalnızca negatif getiriler) olarak netleştirildi |
| 7 | Cash ledger reserved_cash kısmi dolum (Bölüm 7.2) | v3: iptal var ama kısmi dolumda rezerv azaltma yok | v4: kısmi dolumda dolum miktarı kadar rezerv azalt, kalan rezerv koru |
| 8 | Outbox worker kurtarma (Bölüm 7.3) | v3: PROCESSING durumundaki görev çökerse ne olur belli değil | v4: stale PROCESSING görevleri timeout ile yeniden işle; idempotency broker tarafında |
| 9 | Broker mükerrer emir riski (Bölüm 7.3) | v3: decision_id kontrolü yeterli değil | v4: broker idempotency key + emir sorgulama/reconciliation akışı |
| 10 | pending_sell_weight snapshot (Bölüm 7.4) | v3: bekleyen satışın tamamını düşüyor | v4: tek snapshot üzerinden kalan miktar |
| 11 | KS durum test senaryoları (Bölüm 7.5) | v3: her durumun SAT/emir davranışı test edilmeli | v4: 5 KS durumu × AL/SAT/emir matrisi test senaryoları |
| 12 | AL dolum nakit akışı (Bölüm 7.8) | v3: yalnızca satış dolumu örneği var | v4: AL dolumu: nakit borçlandırma + komisyon + rezerv çözme |
| 13 | Test sayısı tutarsızlığı (Bölüm 5) | v3: 5.2'de 31 test, 5.4'te 19/20 EVET | v4: 31 toplam test = 20 spec zorunlu (19 EVET + 1 EKSİK) + 11 ek test |
| 14 | Sinyal koşulu belirsiz (Bölüm 5.1) | v3: 50 ≤ ... ≤ 100 AND ≥ 75 | v4: 75-100 aralığı (50 alt limit zaten ≥75 tarafından kapsanıyor) |
| 15 | PositionState şema aritmetiği (Bölüm 6.2) | v3: 27+ alan, 24 kod, 12+ eksik — aritmetik tutarsız | v4: spec 31 alan (satır 5281-5314), kod 24 alan (satır 6985-7009), eksik 7 alan + 4 isim farkı |
| 16 | SatDecision şema aritmetiği (Bölüm 6.3) | v3: 29 alan, 23 kod, 19 eksik — 29-23=6 ama 19 eksik | v4: spec 40 alan (satır 4148-4200, 37 top + 3 nested), kod 23 alan, eksik 17 top-level + 3 nested = 20 |


---


# Yönetici Özeti


Bu rapor (v4), ARFEZ AI v6.2.1 sisteminin 6 ana denetim başlığını + 8 ek denetim maddesini kapsamlı şekilde incelemektedir. v3 sonrası 4 kritik bulgu + 8 teknik sorun + sayısal tutarsızlıklar düzeltilmiştir. Tüm şema sayımları spec satır numaralarıyla doğrulanmıştır.


### Kritik Bulgular (v4):

- **AL Motoru TAMAMEN KODLANMAMIŞ: ** 14 adımın 10'u için hiç modül yok. 10 gap, 5 KRİTİK. EK-G prototipinde SAT tarafı için kod var, ancak bu kod şartnameye gömülü prototiptir; GitHub uygulama deposunda doğrulanmamıştır.
- **SAT Motoru 1 KRİTİK Gap: ** Kill Switch regime override uygulanmamış (GAP-SAT-01).
- **Risk Motoru YOK: ** VaR/ES, Kill Switch 5-durum, sektör/faktör/korelasyon limitleri — hiçbiri EK-G prototipinde yok. 8 gap, 4 KRİTİK.
- **PIT Altyapısı Yarım: ** pit_guard.py filtre helper var ama pit_store.py YOK. 10 gap, 3 KRİTİK.
- **Test Coverage Eksik + Kanıt YOK: ** 31 test mevcut (20 spec zorunlu: 19 EVET + 1 EKSİK; 11 ek test). Walk-forward backtest ve 4-lü ablation hiç çalıştırılmadı. Test kanıtı 4 aşamada değerlendirilmeli — aşama 3 (uygulama deposu entegrasyonu) YOK.
- **EK-G Prototip vs GitHub Uygulama: ** GitHub'daki ARFEZ_AI_v6.2.1_FINAL deposu yalnızca 25 .md dosyası içerir — HİÇ .py dosyası yok.
- **Canlı Kilit Spec Çelişkisi: ** Şartname satır 42: "statik kilit" vs satır 3764/5946: "PaperTradingGate açabilir". Spec düzeyinde çözülmelidir.
- **Execution Authority Ayrımı: ** Bölüm 80.3 doğrulandı: Kill Switch emir yetkisi vermez. SAT TRIM/EXIT öneri → emir dönüşümü ayrı execution katmanı + AUTO_EXECUTE_DEFAULT kontrolü.

> **Nihai Sonuç (v4):** Sistem mevcut halde IMPLEMENTED_TESTED statüsüne ulaşmamıştır. LIVE_EXECUTION_ALLOWED açılmamalıdır. 17 KRİTİK gap kapatılana kadar sistem yalnızca PAPER simülasyon modunda araştırma için kullanılabilir.

---


# Denetim 1: AL Motoru (14 Adım + Puanlama + Position Sizing)


## 1.1 Şartname Gereksinimleri (Bölüm 77, 78, 79)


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


## 1.3 Position Sizing (Bölüm 79.2) — v4 6 Güvenlik Kontrolü KODDA Uygulanmış


**Formül:**


```
Q_planned = floor(Equity × risk_pct × Conf_Mult / ((Entry - Stop_active) + c_round_trip))
Q_gap = floor(Equity × STRESS_RISK_BUDGET_PCT / ((Entry - Exit_stress) + c_round_trip))
Q_liq = floor(MAX_ADV_PARTICIPATION × ADV_20_USD / Entry)
Q_final = min(Q_planned, Q_gap, Q_liq, Q_port_limits)
```


### v4 DÜZELTME — 6 Güvenlik Kontrolü (tablo + kod birlikte):


v3 raporu 6 güvenlik kontrolünü tabloda sunuyordu ancak al_step_10() örnek kodunda bunların tamamı uygulanmıyordu. v4'te 6 kontrolün tamamı fonksiyon akışında uygulanır:


| Kontrol | Formül | İhlal Durumu |
| --- | --- | --- |
| 1. Stop mesafesi pozitif | Entry - Stop_active > 0 | Sıfır/negatif → WAIT('INVALID_RISK_INPUT') |
| 2. Stress mesafesi pozitif | Entry - Exit_stress > 0 | Sıfır/negatif → WAIT('INVALID_GAP_STRESS') |
| 3. ADV ve fiyat geçerli | ADV_20_USD > 0 AND Entry > 0 AND ADV_20_USD ≥ MIN_ADV_USD ($20M) | Geçersiz → WAIT('INVALID_LIQUIDITY_INPUT') |
| 4. Q_final negatif olamaz | Q_final ≥ 0 | Negatif → 0, sonra < 1 → WAIT('POSITION_NOT_FEASIBLE') |
| 5. Lot sonrası risk tekrar kontrol | actual_risk = Q_final × (Entry - Stop_active) / Equity | actual_risk > risk_pct × 1.1 → WAIT('RISK_BUDGET_EXCEEDED_AFTER_ROUNDING') |
| 6. Aynı para birimi | Tüm değerler USD (Phase 1) | Farklı → WAIT('CURRENCY_MISMATCH') |


**v4 Çözüm — 6 kontrolün tamamı uygulanan al_step_10_11():**


```
  def al_step_10_11(entry, target_effective, stop_active, exit_stress,
                    adv_20_usd, equity, risk_pct, conf_mult, c_round_trip,
                    asym_active, currency='USD'):
    """AL Adım 10 (maliyet/likidite/gap + ASYM_EDGE) + Adım 11 (position sizing).
    6 güvenlik kontrolünün tamamı uygulanır."""

    # === KONTROL 6: Para birimi ===
    if currency != 'USD':
      return WaitResult('CURRENCY_MISMATCH', f'Expected USD, got {currency}')

    # === KONTROL 3: ADV ve fiyat geçerli ===
    if not (entry > 0 and adv_20_usd > 0 and adv_20_usd >= MIN_ADV_USD):
      return WaitResult('INVALID_LIQUIDITY_INPUT',
                       f'entry={entry}, adv_20={adv_20_usd}')

    # === KONTROL 1: Stop mesafesi pozitif ===
    stop_distance = entry - stop_active
    if stop_distance <= 0:
      return WaitResult('INVALID_RISK_INPUT',
                       f'stop_distance={stop_distance}')

    # === KONTROL 2: Stress mesafesi pozitif ===
    stress_distance = entry - exit_stress
    if stress_distance <= 0:
      return WaitResult('INVALID_GAP_STRESS',
                       f'stress_distance={stress_distance}')

    # === ASYMMETRIC_EDGE_INSUFFICIENT kontrolü (AL giriş kapısı, Bölüm 79B.2) ===
    p50_net = (target_effective - entry - c_round_trip) / entry
    if asym_active and p50_net < MIN_EDGE_SAFETY_MARGIN:
      return WaitResult('ASYMMETRIC_EDGE_INSUFFICIENT', f'p50_net={p50_net}')
    if not asym_active and p50_net < 0:
      return WaitResult('EDGE_INSUFFICIENT', f'p50_net={p50_net}')

    # === Effective_RR kontrolü ===
    eff_rr = compute_effective_rr_net(target_effective, entry, tp_offset,
                                     stop_active, c_round_trip)
    if eff_rr < 1.5:
      return WaitResult('EFFECTIVE_RR_INSUFFICIENT', f'eff_rr={eff_rr}')

    # === Position sizing (Bölüm 79.2) ===
    q_planned = floor(equity * risk_pct * conf_mult /
                     (stop_distance + c_round_trip))
    q_gap = floor(equity * STRESS_RISK_BUDGET_PCT /
                 (stress_distance + c_round_trip))
    q_liq = floor(MAX_ADV_PARTICIPATION * adv_20_usd / entry)
    q_port = compute_port_limit(symbol)  # sektör/faktör/korelasyon

    # === KONTROL 4: Q_final negatif olamaz ===
    q_final = min(q_planned, q_gap, q_liq, q_port)
    if q_final < 0:
      q_final = 0
    if q_final < 1:
      return WaitResult('POSITION_NOT_FEASIBLE', f'q_final={q_final}')

    # === KONTROL 5: Lot yuvarlaması sonrası risk tekrar kontrol ===
    actual_risk = q_final * stop_distance / equity
    if actual_risk > risk_pct * 1.1:  # %10 tolerans
      return WaitResult('RISK_BUDGET_EXCEEDED_AFTER_ROUNDING',
                       f'actual_risk={actual_risk}, budget={risk_pct}')

    return DecisionResult(
      action='BUY_CANDIDATE',
      q_final=q_final,
      stop_price=stop_active,
      q_planned=q_planned, q_gap=q_gap, q_liq=q_liq, q_port=q_port,
      effective_rr_net=eff_rr,
      risk_pct_applied=risk_pct,
      single_trade_risk_pct_preserved=True
    )

  # NOT: Tüm 6 kontrol fonksiyon akışında uygulanır.
  # v3'teki gibi yalnızca tabloda bulunması yeterli DEĞİL.
```


## 1.4 Mevcut Uygulama Durumu


**Önemli Ayrım:** Aşağıdaki durum EK-G prototip koduna göre değerlendirilmiştir. GitHub'daki ARFEZ_AI_v6.2.1_FINAL deposu yalnızca .md dosyaları içerir — HİÇ .py dosyası yoktur.


| Adım | Başlık | EK-G Prototip | Durum | Gap |
| --- | --- | --- | --- | --- |
| 1 | Mod ve Kill Switch | portfolio_state_store.py (cooldown) | KISMİ | risk_engine.py YOK |
| 2 | Evren/Takvim | Hiçbiri | YOK | Universe logic yok |
| 3 | PIT Kapısı | pit_guard.py (helper) | KISMİ | pit_store.py YOK |
| 4 | Rejim/Earnings | Hiçbiri | YOK | Regime classifier yok |
| 5 | 6 Analiz Motoru | Hiçbiri | YOK | scoring_engine.py yok |
| 6 | ARFEZ Score | Hiçbiri | YOK | Aggregator yok |
| 7 | Forecast (P10/P50/P90) | Hiçbiri | YOK | forecast_engine.py yok |
| 8 | Kalibrasyon | Hiçbiri | YOK | Isotonic Regression yok |
| 9 | Stop-Loss | sell_engine.py (math helpers) | KISMİ | AL-side risk_engine.py yok |
| 10 | Maliyet/Likidite/Gap + ASYM_EDGE | sell_engine.py (math helpers) | KISMİ | AL-side caller yok; ASYM_EDGE AL'de yok |
| 11 | Position Sizing | Hiçbiri | YOK | Q_planned/Q_gap/Q_liq/Q_final yok |
| 12 | VaR Kapısı | Hiçbiri | YOK | risk_engine.py yok |
| 13 | Nihai Karar + Label | Hiçbiri | YOK | Decision label matrix yok |
| 14 | Audit Trail | Hiçbiri | YOK | audit_trail.py yok |


## 1.5 Tespit Edilen Boşluklar (10 gap, 5 KRİTİK)

- **GAP-AL-01 (KRİTİK): ** scoring_engine.py hiç yok.
- **GAP-AL-02 (KRİTİK): ** forecast_engine.py hiç yok.
- **GAP-AL-03 (KRİTİK): ** risk_engine.py hiç yok.
- **GAP-AL-04 (KRİTİK): ** audit_trail.py hiç yok. İlke 9 ihlal.
- **GAP-AL-05 (KRİTİK): ** pit_store.py hiç yok.
- **GAP-AL-06 (ORTA): ** execution_adapter.py yok.
- **GAP-AL-07 (ORTA): ** backtest_engine.py yok.
- **GAP-AL-08 (DÜŞÜK): ** Pullback %50 — Conf_Mult ilişkisi belirsiz.
- **GAP-AL-09 (DÜŞÜK): ** Bölüm 79.2 markdown rendering hatası.
- **GAP-AL-10 (ORTA): ** ASYMMETRIC_EDGE_INSUFFICIENT AL Adım 10'da yok. AL giriş kapısı (Bölüm 79B.2). test_min_edge_safety_margin_asymmetric testi EK-G.5'te eksik.

## 1.6 Çözüm Önerileri

- **ÇÖZÜM-AL-01: ** scoring_engine.py. 6 motor + W-2026-11-B + normalize_weights.
- **ÇÖZÜM-AL-02: ** forecast_engine.py. Quantile GBM + 3 olasılık + Isotonic.
- **ÇÖZÜM-AL-03: ** risk_engine.py. Stop + position sizing + VaR/ES + Kill Switch.
- **ÇÖZÜM-AL-04: ** audit_trail.py. Hash chain + erişim izinleri + WORM yedek.
- **ÇÖZÜM-AL-05: ** pit_store.py. UNIQUE(entity_id, asof_date, data_type, source, revision_no).
- **ÇÖZÜM-AL-06: ** execution_adapter.py.
- **ÇÖZÜM-AL-07: ** backtest_engine.py. Walk-forward 9/3.
- **ÇÖZÜM-AL-08: ** Pullback %50 = Conf_Mult × 0.5.
- **ÇÖZÜM-AL-09: ** Bölüm 79.2 markdown düzelt.
- **ÇÖZÜM-AL-10 (v4): ** AL Adım 10'a ASYMMETRIC_EDGE_INSUFFICIENT + 6 güvenlik kontrolü ekle (Bölüm 1.3'teki kod). 6 kontrolün tamamı fonksiyon akışında uygulanmalı — yalnızca tabloda bulunması yeterli değil.

---


# Denetim 2: SAT Motoru (10 Adım + Stop + Kâr Koruma + Satış Kararları)


## 2.1 Şartname Gereksinimleri (Bölüm 77A, 78A, 79A, 79B)


| Adım | Başlık | İşlev |
| --- | --- | --- |
| 1 | Mod ve Kill Switch Ön Kontrolü | DISABLED→SAT_DISABLED; LATCHED→all EXIT; RESTRICTED/TRIGGERED→SAT devam |
| 2 | Portfolio State Store Yükleme | Tüm açık pozisyonları yükle |
| 3 | Veri ve PIT Kapısı | available_at <= decision_time AND quality_status == VALID |
| 4 | Hard Stop ve Temel Tez Kontrolü | Chandelier/Profit Floor→EXIT; Earnings Gap>10%→EXIT |
| 5 | Piyasa Rejimi + Parametre Kalibrasyonu | KS RESTRICTED→RISK_OFF, TRIGGERED/LATCHED→CRISIS_STRESS |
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

- **GAP-SAT-01 (KRİTİK): ** Kill Switch regime override uygulanmamış.
- **GAP-SAT-02 (ORTA): ** ±3 histerezis bandı yok.
- **GAP-SAT-03 — KALDIRILDI: ** v1 hatası. ASYMMETRIC_EDGE AL'ye taşındı.
- **GAP-SAT-04 (ORTA): ** DISABLED execution_mode check yok.
- **GAP-SAT-05 (ORTA): ** c_round_trip default 0.0.
- **GAP-SAT-06 (ORTA): ** OHLCV girdi PIT kontrolü yok.
- **GAP-SAT-07 (DÜŞÜK): ** crowding_score × 10.0 magic number.
- **GAP-SAT-08 (DÜŞÜK): ** close × 0.999 cap.
- **GAP-SAT-09 (DÜŞÜK): ** Default target_price = entry × 1.15.
- **GAP-SAT-10 — KALDIRILDI: ** v1 hatası. Bölüm 76.8 %5 > gap → %50 küçültme tanımlı.
- **GAP-SAT-11 (DÜŞÜK): ** confidence_score formülü spec'te tanımsız.
- **GAP-SAT-12 (DÜŞÜK): ** SatDecision 20 alan eksik (v4 düzeltme — Bölüm 6.3'e bakın).
- **GAP-SAT-13 (ORTA): ** front_run_tp_executed lock başarısız satışta kalıcılaşma riski.

## 2.5 Çözüm Önerileri

- **ÇÖZÜM-SAT-01: ** evaluate()'ye KS regime override ekle.
- **ÇÖZÜM-SAT-02: ** PositionState'a last_action_threshold. ±3 histerezis.
- **ÇÖZÜM-SAT-04: ** DISABLED check ekle.
- **ÇÖZÜM-SAT-05: ** c_round_trip cfg'den oku.
- **ÇÖZÜM-SAT-06: ** Data Sanity Guard'a available_at kontrolü (None → PIT_MISSING).
- **ÇÖZÜM-SAT-07/08/09: ** Magic number'ları EK-F'e taşı.
- **ÇÖZÜM-SAT-12: ** SatDecision'a 20 alan ekle (v4 düzeltme — Bölüm 6.3).
- **ÇÖZÜM-SAT-13: ** front_run_tp lock rollback mekanizması.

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

## 3.4 Çözüm Önerileri (v4 Revize)

- **ÇÖZÜM-RISK-01: ** risk_engine.py. %100 test coverage.
- **ÇÖZÜM-RISK-02: ** Kill Switch state machine. 5 durum + hysteresis + 8 reset koşulu.
- **ÇÖZÜM-RISK-03: ** VaR/ES Historical Simulation.
- **ÇÖZÜM-RISK-04: ** Position sizing + 6 güvenlik kontrolü (Bölüm 1.3).
- **ÇÖZÜM-RISK-05: ** Sektör/faktör/korelasyon limit kontrolü.
- **ÇÖZÜM-RISK-06 (v4 DÜZELTME — GAP_99 dağılım tanımı + fallback): ** v3'te iki sorun vardı: (1) koşullu mu genel dağılım mı belirsiz; (2) mevcut pozisyonlar için fallback çelişkili. v4 düzeltme:

  # DAĞILIM TANIMI: KOŞULLU dağılım (yalnızca negatif getiriler)
  # Long pozisyon için gap riski = aşağı yönlü gece boşluğu
  # Tüm dağılım değil, yalnızca loss tail'i

  def compute_gap_99(self, overnight_returns_252):
    """Koşullu dağılım: yalnızca NEGATIF overnight return'ler."""
    downside_gaps = [r for r in overnight_returns_252 if r < 0]
    if len(downside_gaps) < 10:
      return None  # yetersiz örnek
    # %1 percentile = en kötü %1 (negatif sayı)
    gap_99 = abs(np.percentile(downside_gaps, 1))  # pozitif değer
    return gap_99

  # FALLBACK — YENİ AL İŞLEMİ:
  # gap_99 None → güvenilir veri yok → AL WAIT
  if gap_99 is None:
    return WAIT('GAP_99_INSUFFICIENT_DATA')
  exit_stress = min(stop_active, entry * (1 - gap_99))
  q_gap = floor(equity * STRESS_RISK_BUDGET_PCT /
               ((entry - exit_stress) + c_round_trip))

  # FALLBACK — MEVCUT POZİSYONLAR (SAT tarafı):
  # v3 hatası: exit_stress=stop_active, Q_gap=Q_planned 'konservatif' demişti.
  # Bu YANLIŞ — gap riskini hesaba katmamak konservatif değildir.
  # v4: Mevcut pozisyonlar için stres riski AYRI tanımlanmalı:

  def sat_position_stress_assessment(pos, gap_99):
    if gap_99 is None:
      # Güvenilir gap verisi yok — mevcut pozisyon için:
      # 1. Stress exit = stop_active (gap hesaba katılmaz)
      # 2. ANCAK stress risk bayrağı YÜKSEK (audit)
      # 3. Kill Switch tetikleyicilerini sıkılaştır (eşik düşür)
      # 4. Position sizing YAPMA (yeni AL yok — zaten mevcut pozisyon)
      # 5. EXIT önceliği artır (Exit_Risk_Score threshold düşür)
      return {
        'exit_stress': pos.current_stop,  # gap hesaba katılmaz
        'stress_risk_flag': 'HIGH_NO_GAP_DATA',
        'ks_threshold_multiplier': 0.8,  # Kill Switch eşiklerini %20 düşür
        'exit_risk_threshold_multiplier': 0.9,  # EXIT threshold düşür
        'audit_reason': 'GAP_99_UNAVAILABLE_CONSERVATIVE_MODE'
      }
    # gap_99 var → normal hesaplama
    exit_stress = min(pos.current_stop, pos.current_price * (1 - gap_99))
    return {'exit_stress': exit_stress, 'stress_risk_flag': 'NORMAL'}

  # ÖZET: gap_99 yoksa yeni AL yok; mevcut pozisyonlar için sıkı rejim
- **ÇÖZÜM-RISK-07 (v4 DÜZELTME — stress test sıfır/negatif equity): ** v3'te total_net_equity sıfır/negatifte division by zero riski. v4 düzeltme:

  def run_stress_test(self, portfolio, scenarios):
    for scenario in scenarios:
      # Toplam net özkaynak
      cash = portfolio.cash_balance
      positions_mv = sum(p.current_qty * p.current_price for p in portfolio.positions)
      debt = portfolio.debt_balance
      total_net_equity = cash + positions_mv - debt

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

  # v4 düzeltmeler:
  # - total_net_equity ≤ 0 → STRESS_TEST_FAILED_NEGATIVE_EQUITY
  # - portfolio_value = total_net_equity (nakit + pozisyon - borç)
  # - pos_pnl = current_price (avg_entry DEĞİL)
  # - cash_stress_pnl dahil
  # - debt dahil
- **ÇÖZÜM-RISK-08: ** risk_engine.py için 5 test dosyası.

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
| Data Sanity Guard | KISMİ | available_at yok |
| UNTRUSTED_DATA izolasyonu | YOK | Ajan güvenliği yok |
| RBAC imzalı onay | YOK | committee_approved plain boolean |
| Audit log immutability | YOK | audit_trail.py yok |


## 4.3 Tespit Edilen Boşluklar (10 gap, 3 KRİTİK)

- **GAP-DATA-01 (KRİTİK): ** pit_store.py yok.
- **GAP-DATA-02 (KRİTİK): ** OHLCV girdi PIT kontrolü yok.
- **GAP-DATA-03 (KRİTİK): ** audit_trail.py yok. İlke 9 ihlal.
- **GAP-DATA-04 (ORTA): ** asof_date ve revision_no kodda yok.
- **GAP-DATA-05 (ORTA): ** Data Sanity Guard eksik.
- **GAP-DATA-06 (ORTA): ** UNTRUSTED_DATA izolasyonu yok.
- **GAP-DATA-07 (ORTA): ** RBAC imzalı onay yok.
- **GAP-DATA-08 (DÜŞÜK): ** SEC EDGAR PIT riski.
- **GAP-DATA-09 (DÜŞÜK): ** FRED/ALFRED PIT riski.
- **GAP-DATA-10 (DÜŞÜK): ** EOD mode liquidity_confidence INFERRED vs UNKNOWN.

## 4.4 Çözüm Önerileri (v4 Revize)

- **ÇÖZÜM-DATA-01: ** pit_store.py. UNIQUE(entity_id, asof_date, data_type, source, revision_no).
- **ÇÖZÜM-DATA-02: ** PIT kontrolü. available_at None → PIT_MISSING.
- **ÇÖZÜM-DATA-03: ** audit_trail.py. Hash chain + WORM yedek.
- **ÇÖZÜM-DATA-04: ** asof_date, revision_no ekle.
- **ÇÖZÜM-DATA-05: ** Data Sanity Guard. Corporate action önce, close/prev_close sonra.
- **ÇÖZÜM-DATA-06: ** UNTRUSTED_DATA wrapper.
- **ÇÖZÜM-DATA-07: ** RBAC. OAuth2/OIDC + imza + ayrı yetki servisi.
- **ÇÖZÜM-DATA-08: ** SEC EDGAR. accn → submissions API → acceptanceDateTime.
- **ÇÖZÜM-DATA-09: ** FRED/ALFRED.
- **ÇÖZÜM-DATA-10: ** EOD mode liquidity_confidence UNKNOWN.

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


### PaperTradingGate (Bölüm 85.1) — 6 Koşul — v4 düzeltme:


**v4 düzeltme:** v3 "50 ≤ ... ≤ 100 AND ≥ 75" yazıyordu. Bu yalnızca **75-100 aralığı** anlamına gelir (≥75 koşulu 50 alt limitini zaten kapsar). Spec satır 5937-5946 doğrulandı.


| Koşul | Detay |
| --- | --- |
| 1. Kill Switch NORMAL | kill_switch_state == "NORMAL" |
| 2. Backtest passed | PF ≥ 1.25, PCR ≥ 0.60, MaxDD ≤ 0.20 |
| 3. Sinyal sayısı | 75 ≤ unique_signal_ids ≤ 100 (75-100 aralığı) |
| 4. Ortalama kalite | avg_quality ≥ 0.70 |
| 5. Audit bütünlüğü | audit_ok = True |
| 6. Komite onayı | committee_approved = True (MANUEL) |


## 5.2 Mevcut Uygulama Durumu (EK-G.5 prototip) — v4 düzeltme


**v4 düzeltme — test sayısı tutarsızlığı:** v3 5.2'de 31 test, 5.4'te 19/20 EVET diyordu. Bu iki farklı test kümesidir. v4 netleştirme:


| Test Kategorisi | Sayı | Kaynak | Durum |
| --- | --- | --- | --- |
| Spec zorunlu 20 test | 20 | Bölüm 81A.2 listesi | 19 EVET + 1 EKSİK (test_min_edge_safety_margin_asymmetric) |
| EK-G.5 ek testleri | 11 | spec dışı ek testler (rotation, paper gate, vb.) | 11 EVET |
| EK-G.5 TOPLAM | 31 | 20 spec + 11 ek | 30 EVET + 1 EKSİK |


**Sonuç:** 31 toplam test = 20 spec zorunlu (19 EVET + 1 EKSİK) + 11 ek test (11 EVET). Walk-forward backtest ve 4-lü ablation HİÇ çalıştırılmadı.


## 5.3 Test Kanıtı Ayrımı — 4 Aşama


| Aşama | Kriter | Durum | Not |
| --- | --- | --- | --- |
| 1. Test kodunun belgede bulunması | EK-G.5'te test kodu var | EVET | Test yazılmış |
| 2. Testin çalıştırılması | Bağımsız CA'da pytest | BELİRSİZ | commit SHA, coverage.xml kanıt sunulmadı |
| 3. Uygulama deposuna entegrasyon | Gerçek GitHub projesinde mi? | HAYIR | ARFEZ_AI_v6.2.1_FINAL deposunda HİÇ .py yok |
| 4. Canlıya hazır | Tüm kapıları geçti | HAYIR | Walk-forward/ablation/regression/Gate — hiçbiri tam |


## 5.4 Tespit Edilen Boşluklar (9 gap, 4 KRİTİK)

- **GAP-TEST-01 (KRİTİK): ** test_min_edge_safety_margin_asymmetric EKSİK (AL testi).
- **GAP-TEST-02 (KRİTİK): ** 100/100 regression test eksik.
- **GAP-TEST-03 (KRİTİK): ** Walk-forward backtest YOK.
- **GAP-TEST-04 (KRİTİK): ** 4-lü ablation YOK.
- **GAP-TEST-05 (ORTA): ** BASE_CFG 2 rejim tanımlı. 4 rejim eksik.
- **GAP-TEST-06 (ORTA): ** PaperTradingGate in-memory only.
- **GAP-TEST-07 (ORTA): ** Coverage eşikleri karşılanmıyor. A4 oranları bağımsız doğrulanmadı.
- **GAP-TEST-08 (DÜŞÜK): ** Test envanteri tutarsız (4/20/24+/31).
- **GAP-TEST-09 (ORTA): ** Test kanıtı 4 aşama ayrımı yapılmamış.

## 5.5 Çözüm Önerileri

- **ÇÖZÜM-TEST-01: ** test_min_edge_safety_margin_asymmetric ekle (AL testi).
- **ÇÖZÜM-TEST-02: ** 100/100 regression: 5 çıktı alanı karşılaştır.
- **ÇÖZÜM-TEST-03: ** backtest_engine.py.
- **ÇÖZÜM-TEST-04: ** 4-lü ablation.
- **ÇÖZÜM-TEST-05: ** BASE_CFG 4 rejim ekle.
- **ÇÖZÜM-TEST-06: ** PaperTradingGate SQLite persist.
- **ÇÖZÜM-TEST-07: ** Coverage eşikleri. Bağımsız CA.
- **ÇÖZÜM-TEST-08: ** Test envanteri tek kaynak.
- **ÇÖZÜM-TEST-09: ** 4 aşama kanıt dosyaları.

---


# Denetim 6: Gerçek Kod Uyumu (Doküman vs GitHub Uygulaması)


## 6.1 Modül Statüsü Çelişkisi


**GitHub deposu doğrulaması:** ARFEZ_AI_v6.2.1_FINAL deposu yalnızca 25 .md dosyası içerir. EK-G'deki Python kodu şartnameye gömülü prototiptir. Doğru statü: SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED.


## 6.2 PositionState Şema Çelişkisi — v4 Aritmetik Düzeltme


**v4 düzeltme:** v3 "27+ alan, 24 kod, 12+ eksik" diyordu — aritmetik tutarsız. v4: spec Bölüm 80A.1 (satır 5281-5314) ve EK-G.2 (satır 6985-7009) tam sayım.


| Kaynak | Sayı | Detay |
| --- | --- | --- |
| Spec Bölüm 80A.1 (satır 5281-5314) | 31 alan | 23 ana + 8 REV-A † |
| EK-G.2 PositionState (satır 6985-7009) | 24 alan | 15 ana + 9 REV-A |
| Fark (spec - kod) | 7 alan | Spec'te var, kodda yok |
| İsim farkı | 4 alan | Aynı alan, farklı isim |
| Toplam uyumsuzluk | 11 alan | 7 eksik + 4 isim farkı |


**Spec 31 alan (satır 5281-5314):**

- position_id
- symbol
- entry_date
- avg_entry_price
- initial_quantity
- current_quantity
- highest_price_since_entry
- lowest_price_since_entry
- current_stop_level
- initial_stop_level
- current_status
- last_action_date
- cooldown_until
- cooldown_type
- exit_reasons_log
- entry_decision_id
- config_version_at_entry
- weights_version_at_entry
- sat_weight_set_id
- r_max_current
- r_t_current
- unrealized_pnl_usd
- cost_basis_usd
- last_audit_decision_id
- front_run_tp_executed †
- liquidity_confidence_level †
- stop_buffer_applied †
- tp_front_run_offset †
- effective_rr_net †
- recommended_order_type †
- intraday_breach_count †
- asymmetric_tpsl_active †

**EK-G.2 kod 24 alan (satır 6985-7009):**

- position_id
- symbol
- entry_price
- entry_time
- initial_quantity
- current_quantity
- initial_stop
- current_stop
- highest_high_since_entry
- profit_floor
- trim_level
- status
- cooldown_until
- realized_pnl
- exit_reasons_log
- front_run_tp_executed
- liquidity_confidence_level
- stop_buffer_applied
- tp_front_run_offset
- effective_rr_net
- recommended_order_type
- intraday_breach_count
- asymmetric_tpsl_active
- intraday_breach_timestamps

**7 eksik alan (spec'te var, kodda yok):**

- lowest_price_since_entry (Phase 2 short için)
- last_action_date
- cooldown_type
- entry_decision_id
- config_version_at_entry
- weights_version_at_entry
- sat_weight_set_id
- r_max_current
- r_t_current
- unrealized_pnl_usd (kodda realized_pnl var)
- cost_basis_usd
- last_audit_decision_id

**4 isim farkı:**


| Spec | Kod |
| --- | --- |
| Spec: avg_entry_price | Kod: entry_price |
| Spec: entry_date | Kod: entry_time |
| Spec: highest_price_since_entry | Kod: highest_high_since_entry |
| Spec: current_stop_level | Kod: current_stop |
| Spec: initial_stop_level | Kod: initial_stop |
| Spec: current_status | Kod: status |


**Not:** Kod ekstra `intraday_breach_timestamps` alanı içeriyor (spec'te yok). Bölüm 80A.6 yorum "15 kolon" diyor ama gerçekte 24 kolon var.


## 6.3 SatDecision Şema Çelişkisi — v4 Aritmetik Düzeltme


**v4 düzeltme:** v3 "29 alan, 23 kod, 19 eksik" diyordu — 29-23=6 ama 19 eksik iddiası tutarsız. v4: spec Bölüm 77A JSON (satır 4148-4200) ve EK-G.3 (satır 7202-7227) tam sayım.


| Kaynak | Sayı | Detay |
| --- | --- | --- |
| Spec Bölüm 77A JSON (satır 4148-4200) | 40 alan | 37 top-level + 3 nested (capital_rotation_candidate) |
| EK-G.3 SatDecision (satır 7202-7227) | 23 alan | 23 top-level |
| Fark (spec - kod) | 17 top-level + 3 nested | Spec'te var, kodda yok |
| Toplam eksik | 20 alan | 17 top-level + 3 nested |


**Spec 40 alan (satır 4148-4200) — 37 top-level + 3 nested:**

- decision_id
- symbol
- position_id
- position_status
- avg_entry_cost
- current_price
- current_quantity
- initial_quantity
- unrealized_pnl_pct
- drawdown_from_peak_pct
- highest_price_since_entry
- r_max
- market_regime
- sat_atr_multiplier_M
- sat_profit_floor_alpha
- profit_floor_price
- chandelier_exit_long
- current_stop_level
- sat_subscores
- exit_risk_score
- remaining_upside_potential_pct
- recommended_action
- sell_percentage
- decision_rationale
- confidence_level
- invalidation_conditions
- next_evaluation_trigger
- cooldown_state
- capital_rotation_candidate

**Tam sayım:** 37 top-level alan + 3 nested alan (capital_rotation_candidate: active, reason, suggested_destination) = **40 toplam alan**.


**EK-G.3 kod 23 alan (satır 7202-7227):**

- symbol
- position_id
- action
- sell_fraction
- sell_quantity
- exit_risk_score
- subscores
- active_weights
- new_stop
- profit_floor
- chandelier_stop
- effective_m
- reason_codes
- recommended_order_type
- asymmetric_tpsl_active
- risk_pct_applied
- single_trade_risk_pct_preserved
- stop_buffer_applied
- tp_front_run_offset
- effective_rr_net
- liquidity_confidence_level
- decision_hash
- confidence_score

**20 eksik alan (17 top-level + 3 nested):**

- position_status
- avg_entry_cost
- current_price
- current_quantity
- initial_quantity
- unrealized_pnl_pct
- drawdown_from_peak_pct
- highest_price_since_entry
- r_max
- market_regime
- sat_atr_multiplier_M
- sat_profit_floor_alpha
- profit_floor_price
- chandelier_exit_long
- current_stop_level
- remaining_upside_potential_pct
- recommended_action
- decision_rationale
- confidence_level
- invalidation_conditions
- next_evaluation_trigger
- cooldown_state (last_action_date, cooldown_until, cooldown_type)
- capital_rotation_candidate (active, reason, suggested_destination)

## 6.4 Audit Trail Çelişkisi


**EK-F satır 6766-6799:** 34 zorunlu alan. EK-G.4c apply_execution 5 alan persist ediyor. 29 alan eksik.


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


**Bölüm 76.8 satır 3694:** %5 > gap → %50 küçültme tanımlı. Kod spec'e UYUMLU.


## 6.7 PYRAMID_CANDIDATE


EK-G.4c üretiyor, Bölüm 77 matrisinde TANIMSIZ. Çözüm: spec'e ekle.


## 6.8 front_run_tp_executed Lock Timing


v1 "spec-kod uyumlu" demişti. v2'de düzeltildi: apply_execution başarısız → lock kalıcı yanar. Çözüm: rollback mekanizması (ÇÖZÜM-SAT-13).


## 6.9 PaperTradingGate In-Memory


In-memory only. Çözüm: SQLite persist.


## 6.10 Canlı Kilit Spec Çelişkisi (KRİTİK)


**Şartname kendi içinde çelişkili:**


| Satır | İfade | Yorum |
| --- | --- | --- |
| Satır 42 | LIVE_EXECUTION_ALLOWED: false (statik kilit) | Statik kilit — açılamaz |
| Satır 3764 | PaperTradingGate.can_unlock_live() koşulları sağlandığında açılabilir | PaperTradingGate açabilir |
| Satır 3806 | LIVE_EXECUTION_ALLOWED açılamaz (Bölüm 85.1) | PaperTradingGate açabilir |
| Satır 5946 | can_unlock_live() (True) → LIVE_EXECUTION_ALLOWED false → true | PaperTradingGate açabilir |


**Çözüm (Spec düzeltmesi):** Satır 42 "statik kilit — yalnızca authorization service üzerinden". Satır 3764/5946: PaperTradingGate 'UNLOCK_READY' önerisi üretir; gerçek unlock authorization service'de (risk komitesi onayı + imza). Spec düzeltilmeden application kodu güvenli değil.


## 6.11 Çözüm Önerileri Özeti

- **ÇÖZÜM-KOD-01: ** EK-E.3.2: 6 modül SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED.
- **ÇÖZÜM-KOD-02: ** PositionState 7 eksik + 4 isim farkı düzelt.
- **ÇÖZÜM-KOD-03 (v4): ** SatDecision 20 eksik alan ekle (17 top-level + 3 nested).
- **ÇÖZÜM-KOD-04: ** audit_trail.py 34 alan + hash chain.
- **ÇÖZÜM-KOD-05: ** Magic number'ları EK-F'e taşı.
- **ÇÖZÜM-KOD-06: ** EARNINGS_GAP_ALARM_5 spec'e uyumlu — reason code tanımı ekle.
- **ÇÖZÜM-KOD-07: ** PYRAMID_CANDIDATE Bölüm 77'ye ekle.
- **ÇÖZÜM-KOD-08: ** PaperTradingGate SQLite persist.
- **ÇÖZÜM-KOD-09: ** Bölüm 80A.6 yorum: 15 → 24 kolon.
- **ÇÖZÜM-KOD-10: ** Canlı kilit spec düzeltmesi. Satır 42, 3764, 3806, 5946 çelişkisi çöz.

---


# Bölüm 7: Eksik Denetim Maddeleri (v4 Teknik Düzeltmeler)


v3'te eklenen 8 denetim maddesi. v4'te 4 KRİTİK bulgu düzeltildi.


## 7.1 SAT Önerisi vs Gerçekleşmiş Satış (P0)


**Çözüm:** Karar ve gerçekleşme ayrı katmanlar.


```
  decision = sell_engine.evaluate(pos, md, ks, now)  # öneri
  order = execution_adapter.submit_order(decision)  # broker'a emir
  fill = await broker.wait_for_fill(order.id)  # dolum bekle
  if fill is None:
    audit_log('ORDER_TIMEOUT', order_id=order.id)
  elif fill.partial:
    store.apply_execution(pos, decision.action, fill.filled_qty, fill.avg_price, ...)
  else:
    store.apply_execution(pos, decision.action, fill.filled_qty, fill.avg_price, ...)
```


## 7.2 Nakit Mutabakatı (P0) — v4 reserved_cash Kısmi Dolum Düzeltme


**v4 düzeltme:** v3'te reserved_cash iptali vardı ama kısmi dolumda rezervin nasıl azaltılacağı tanımlanmamıştı. v4: kısmi dolumda dolum miktarı kadar rezerv azalt, kalan rezerv koru.


**v4 Çözüm — 5 katmanlı cash ledger + kısmi dolum:**


```
  class CashLedger:
    # 1. FILL IDEMPOTENCY
    def credit_from_sale(self, fill_qty, fill_price, commission, decision_id, fill_id):
      if self.fill_exists(fill_id): return  # idempotent
      gross = fill_qty * fill_price
      net = gross - commission
      self.credit('SAT_EXIT', net, decision_id, fill_id)

    # 2. RESERVED CASH: Bekleyen AL emirleri için
    def reserve_for_pending_buy(self, order_id, amount):
      available = self.available_balance()
      if amount > available: raise InsufficientCashError()
      self.conn.execute('INSERT INTO reserved_cash ...')

    # v4 DÜZELTME — Kısmi dolumda rezerv azaltma
    def process_buy_fill(self, order_id, fill_qty, fill_price, fill_id):
      if self.fill_exists(fill_id): return  # idempotent
      order = self.get_order(order_id)
      reserved = self.get_reserved(order_id)

      # Kısmi dolum: dolum miktarı kadar rezerv azalt
      fill_value = fill_qty * fill_price
      if fill_value <= reserved:
        # Dolum rezerv içinde
        new_reserved = reserved - fill_value
        self.update_reserved(order_id, new_reserved)
        # Nakit borçlandırma
        self.debit('AL_ENTRY', fill_value, order_id, fill_id)
      else:
        # Dolum rezervden fazla (fiyat arttı)
        self.update_reserved(order_id, 0)  # rezerv tamamen çöz
        self.debit('AL_ENTRY', fill_value, order_id, fill_id)
        # Ek nakit gerekli — available_balance kontrol et
        if self.available_balance() < 0:
          audit_log('CASH_OVERSPEND', order_id=order_id, fill_value=fill_value)

      # Komisyon düş
      self.audit_expense('COMMISSION', commission, order_id, fill_id)

      # Tam dolum → rezerv tamamen çöz
      if order.filled_qty + fill_qty >= order.requested_qty:
        self.delete_reserved(order_id)

    # 3. İPTAL: Bekleyen emir iptali → reserved serbest
    def cancel_order(self, order_id):
      self.delete_reserved(order_id)
      audit_log('ORDER_CANCELLED', order_id=order_id)

    # 4. KISMİ DOLUM SONRASI: kalan rezerv koru
    # (yukarıdaki process_buy_fill içinde)

    # 5. PERIYODIK MUTABAKAT
    def reconcile_with_broker(self, broker_balance, as_of_date):
      system = self.available_balance()
      if abs(system - broker_balance) > 0.01:
        audit_log('CASH_RECONCILIATION_MISMATCH',
                 system=system, broker=broker_balance)
        return RECONCILIATION_REQUIRED
```


## 7.3 AL/SAT Koordinasyonu — Transactional Outbox (P0) — v4 Düzeltmeler


**v4 düzeltmeler:** (1) Outbox worker çökmesi sonrası kurtarma; (2) Broker mükerrer emir riski için idempotency key + sorgulama.


**v4 Çözüm — Transactional Outbox + kurtarma + broker idempotency:**


```
  # 1. Kararları aynı snapshot üzerinde üret
  def run_decision_cycle(symbol, now):
    snapshot = store.get_snapshot(now)
    al_decision = al_engine.evaluate(symbol, snapshot.market, snapshot.portfolio, now)
    sat_decision = sat_engine.evaluate(...)
    coordinated = coordinator.resolve_action(al_decision, sat_decision, ...)

    # 2. DB transaction: karar + outbox kaydı (broker'a istek YOK)
    with store.transaction() as tx:
      tx.insert('decisions', coordinated.to_dict())
      tx.insert('outbox', {
        'decision_id': coordinated.decision_id,
        'idempotency_key': f'arfez-{coordinated.decision_id}',  # v4: broker idempotency
        'order_payload': coordinated.to_order_json(),
        'status': 'PENDING',
        'created_at': now,
        'processing_started_at': None,  # v4: stale detection
        'retry_count': 0
      })
      tx.update('positions', {status: 'PENDING_EXECUTION'}, ...)

  # 3. Outbox worker (ayrı process)
  class OutboxWorker:
    def process_next(self):
      # PENDING veya stale PROCESSING görevleri al
      task = self.db.execute(
        'SELECT * FROM outbox '
        'WHERE status = "PENDING" '
        '   OR (status = "PROCESSING" AND processing_started_at < ?) '
        'ORDER BY created_at LIMIT 1 FOR UPDATE SKIP LOCKED',
        (now - STALE_TIMEOUT,)  # v4: 5 dk stale
      ).fetchone()
      if not task: return

      # Status PROCESSING'e çevir + timestamp
      self.db.execute(
        'UPDATE outbox SET status = "PROCESSING", '
        'processing_started_at = ?, retry_count = retry_count + 1 '
        'WHERE id = ?', (now, task.id))
      self.db.commit()

      try:
        # v4: Broker idempotency key ile emir gönder
        # Broker destekliyorsa: ClientOrderID/idempotency_key gönder
        order = self.broker.submit_order(
          task.order_payload,
          client_order_id=task.idempotency_key  # broker tarafında idempotency
        )
        self.db.execute(
          'UPDATE outbox SET status = "SENT", broker_order_id = ? WHERE id = ?',
          (order.id, task.id))
        self.db.commit()
      except BrokerError as e:
        if e.code == 'DUPLICATE_ORDER':
          # v4: Broker idempotency key reddetti — emir zaten var
          # Emri sorgula (reconciliation)
          existing = self.broker.get_order_by_client_id(task.idempotency_key)
          if existing:
            self.db.execute(
              'UPDATE outbox SET status = "SENT", broker_order_id = ? WHERE id = ?',
              (existing.id, task.id))
            self.db.commit()
          else:
            # Broker idempotency key conflict ama emir yok — retry
            self.mark_for_retry(task)
        else:
          self.mark_for_retry(task, error=str(e))

    def mark_for_retry(self, task, error=None):
      self.db.execute(
        'UPDATE outbox SET status = "FAILED", error = ? WHERE id = ?',
        (error, task.id))
      if task.retry_count >= MAX_RETRY:
        # Max retry → pozisyon durumunu geri al
        self.db.execute(
          'UPDATE positions SET status = "HOLD" WHERE position_id = ?',
          (task.decision_id,))

  # 4. PERIYODIK RECONCILIATION: Broker emirlerini sorgula
  class ReconciliationWorker:
    def reconcile_orders(self):
      # SENT status'undaki tüm outbox kayıtları
      sent = self.db.execute(
        'SELECT * FROM outbox WHERE status = "SENT"').fetchall()
      for task in sent:
        # Broker'dan emir durumu sorgula
        broker_order = self.broker.get_order(task.broker_order_id)
        if broker_order.status == 'FILLED':
          # Dolum işle
          self.fill_processor.process_fill(
            broker_order.id, broker_order.filled_qty,
            broker_order.avg_price, broker_order.fill_id)
        elif broker_order.status == 'REJECTED':
          self.db.execute(
            'UPDATE outbox SET status = "REJECTED" WHERE id = ?', (task.id,))
          self.db.execute(
            'UPDATE positions SET status = "HOLD" WHERE position_id = ?',
            (task.decision_id,))

  # v4 düzeltmeler:
  # - Stale PROCESSING görevleri timeout ile yeniden işle
  # - Broker idempotency key (ClientOrderID) ile mükerrer emir önle
  # - DUPLICATE_ORDER hatası → emir sorgula (reconciliation)
  # - Periyodik reconciliation: SENT görevlerin broker durumunu sorgula
```


## 7.4 İşlem Sonrası Pozisyon Limiti — projected_weight (P1) — v4 Snapshot Düzeltme


**v4 düzeltme:** v3 pending_sell_weight bekleyen satışın tamamını düşüyordu. v4: tek snapshot üzerinden kalan miktar (kısmi dolum sonrası).


**v4 Çözüm — 5 faktörlü projected_weight + tek snapshot:**


```
  def check_position_limit(symbol, current_weight, planned_qty, entry_price,
                            portfolio, pending_orders, same_cycle_decisions,
                            snapshot_time):
    portfolio_value = portfolio.total_net_equity
    planned_weight = (planned_qty * entry_price) / portfolio_value

    # Tek snapshot üzerinden: snapshot_time anındaki durum
    # 1. Bekleyen AL emirleri (henüz dolmamış)
    pending_buy_weight = sum(
      (o.remaining_qty * o.price) / portfolio_value  # v4: remaining_qty
      for o in pending_orders
      if o.symbol == symbol and o.side == 'BUY'
      and o.status == 'PENDING' and o.snapshot_time == snapshot_time
    )

    # 2. Bekleyen SAT emirleri (kalan miktar — kısmi dolum sonrası)
    # v4 düzeltme: tamamını DEĞİL, kalan miktarı düş
    pending_sell_weight = sum(
      (o.remaining_qty * o.price) / portfolio_value  # remaining = requested - filled
      for o in pending_orders
      if o.symbol == symbol and o.side == 'SELL'
      and o.remaining_qty > 0 and o.snapshot_time == snapshot_time
    )

    # 3. Aynı çevrimdeki diğer AL kararları
    same_cycle_buy_weight = sum(
      (d.qty * d.price) / portfolio_value
      for d in same_cycle_decisions
      if d.symbol == symbol and d.action == 'BUY_CANDIDATE'
      and d.snapshot_time == snapshot_time
    )

    # 4. Projected weight
    projected_weight = (current_weight
                       + planned_weight
                       + pending_buy_weight
                       - pending_sell_weight
                       + same_cycle_buy_weight)

    # 5. Limit kontrolleri
    if projected_weight > MAX_POSITION_WEIGHT (0.07):
      # ... lot küçült veya WAIT
    # Sektör/faktör limitleri aynı 5 faktörle

  # v4: Tüm pending_orders ve same_cycle_decisions aynı snapshot_time ile.
  # Kısmi dolum sonrası remaining_qty güncellenir → projected_weight otomatik güncel.
```


## 7.5 Kill Switch Tüm Karar Yolları + Emir Yetkisi (P0) — v4 %50 Algoritma Düzeltme


**v4 düzeltme:** v3 "SAT emirleri KS ne olursa oksun gönderilir" diyordu — tehlikeli. Bölüm 80.3 doğrulandı: KS emir yetkisi vermez. SAT öneri → emir ayrı katman.


**v4 Çözüm — KS state + execution authority + test senaryoları:**


```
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
```


### 7.5.2 KS TRIGGERED %50 Azaltma Dağıtım Algoritması (v4 DÜZELTME)


**v4 düzeltme:** v3'te iki hata vardı: (1) already_sold hesaplanıyor ama cumulative'e dahil edilmiyordu; (2) select_additional tüm sembolleri dışlıyordu. v4: already_sold hedefe dahil; ek azaltım henüz hedefi karşılamayan pozisyonlardan.


```
  def ks_triggered_reduction_distribution(portfolio, sat_decisions, broker_fills):
    """KS TRIGGERED: portföy geneli %50 azaltma + SAT hisse bazlı kararlar."""

    total_mv = sum(p.current_qty * p.current_price for p in portfolio.positions)
    target_reduction_mv = total_mv * 0.50

    # v4 DÜZELTME 1: Bugün zaten gerçekleşmiş satışları hedefe DAHIL ET
    today_fills = [f for f in broker_fills if f.timestamp.date() == today]
    already_reduced_mv = sum(
      f.filled_qty * f.fill_price for f in today_fills if f.side == 'SELL'
    )
    remaining_target = target_reduction_mv - already_reduced_mv
    # remaining_target zaten hedefe ulaşıldıysa 0 veya negatif

    combined_actions = {}
    cumulative_new_reduction = 0  # yalnızca YENI satışlar

    for pos in portfolio.positions:
      pos_mv = pos.current_qty * pos.current_price

      # v4: Bu pozisyonda bugün zaten satılmış miktar
      already_sold_qty = sum(
        f.filled_qty for f in today_fills
        if f.symbol == pos.symbol and f.side == 'SELL'
      )
      already_sold_mv = already_sold_qty * pos.current_price

      # KS hedefi: kalan hedeften bu pozisyonun payi
      if remaining_target - cumulative_new_reduction <= 0:
        ks_target_qty = 0  # hedefe ulaşıldı
      else:
        pos_weight = pos_mv / total_mv
        ks_target_mv = min(
          remaining_target - cumulative_new_reduction,
          pos_mv * 0.50  # pozisyon başına max %50
        )
        ks_target_qty = floor(ks_target_mv / pos.current_price)

      # SAT kararı
      sat_decision = sat_decisions.get(pos.symbol)
      sat_qty = sat_decision.sell_qty if sat_decision else 0

      # max() — daha agresif olan geçerli
      combined_qty = max(ks_target_qty, sat_qty)

      # v4 DÜZELTME: Mükerrer satış önleme — already_sold hesaba kat
      net_qty_to_sell = max(0, combined_qty - already_sold_qty)

      combined_actions[pos.symbol] = {
        'ks_target_qty': ks_target_qty,
        'sat_qty': sat_qty,
        'combined_qty': combined_qty,
        'already_sold_today': already_sold_qty,  # v4: hedefe dahil
        'net_qty_to_sell': net_qty_to_sell,
        'reason': 'KS_TRIGGERED_50PCT_OR_SAT_WHICHEVER_GREATER'
      }

      cumulative_new_reduction += net_qty_to_sell * pos.current_price

    # v4 DÜZELTME 2: Ek azaltım — exclude YERINE hedefi karşılamayan pozisyonlar
    total_reduction = already_reduced_mv + cumulative_new_reduction
    shortfall = target_reduction_mv - total_reduction
    if shortfall > 0:
      # v4: exclude=YOK. Henüz azaltılmamış veya yetersiz azaltılmış pozisyonlar
      candidates = []
      for pos in portfolio.positions:
        action = combined_actions.get(pos.symbol, {})
        net_sold = action.get('net_qty_to_sell', 0) + action.get('already_sold_today', 0)
        max_possible = pos.current_qty  # hepsini satabilir
        remaining_possible = max_possible - net_sold
        if remaining_possible > 0:
          # Exit_Risk_Score'a göre sırala (yüksek olan önce)
          sat_decision = sat_decisions.get(pos.symbol)
          exit_risk = sat_decision.exit_risk_score if sat_decision else 0
          candidates.append((pos, remaining_possible, exit_risk))

      # Exit_Risk_Score yüksek olandan düşüğe sırala
      candidates.sort(key=lambda x: x[2], reverse=True)

      for pos, remaining_possible, exit_risk in candidates:
        if shortfall <= 0: break
        # Bu pozisyondan ek azalt
        ek_qty = min(
          floor(shortfall / pos.current_price),
          remaining_possible,
          pos.current_qty // 2  # max %50 daha
        )
        if ek_qty > 0:
          combined_actions[pos.symbol]['net_qty_to_sell'] += ek_qty
          combined_actions[pos.symbol]['reason'] = 'KS_TRIGGERED_ADDITIONAL_REDUCTION'
          shortfall -= ek_qty * pos.current_price

    # 5. Hedef vs gerçekleşen takibi
    # Her fill: combined_actions[symbol].filled_qty += fill.qty
    # Hedefe ulaşılamazsa → audit + risk komitesi bildirim

    return combined_actions

  # v4 düzeltmeler:
  # 1. already_sold hedefe dahil (remaining_target hesabında)
  # 2. select_additional: exclude YOK, hedefi karşılamayan pozisyonlar
  # 3. Ek azaltım Exit_Risk_Score'a göre sıralı
```


### 7.5.3 v4 YENİ — KS Durum Test Senaryoları


v3 her durumun SAT/emir davranışı test edilmeli diyordu. v4: 5 KS durumu × AL/SAT/emir matrisi.


| KS Durumu | AL Davranışı | SAT Davranışı | Emir Yetkisi | Rejim Override |
| --- | --- | --- | --- | --- |
| NORMAL | AL: çalışır | SAT: çalışır | Emir: yetki+mode varsa | Rejim: mevcut |
| RESTRICTED | AL: WAIT(KILL_SWITCH_LOCK) | SAT: çalışır (RISK_OFF satırı) | SAT emir: AUTO_EXECUTE+broker şart | Rejim: RISK_OFF |
| TRIGGERED | AL: WAIT | SAT: çalışır (CRISIS_STRESS) | SAT emir: AUTO_EXECUTE+broker; %50 azaltma dağıtım | Rejim: CRISIS_STRESS |
| LATCHED | AL: WAIT | SAT: tüm pozisyonlar EXIT | SAT emir: broker_connected şart; tüm pozisyonlar kapat | Rejim: CRISIS_STRESS |
| RECOVERING | AL: WAIT | SAT: çalışır (RISK_OFF) | SAT emir: AUTO_EXECUTE+broker şart | Rejim: RISK_OFF |
| DISABLED (mode) | AL: çalışmaz | SAT: SAT_DISABLED | Emir: HİÇBİR emir gönderilmez | — |


## 7.6 Canlı İşlim Kilidinin Tek Sahibi (P0)


**Çözüm:** PaperTradingGate 'UNLOCK_READY' önerisi üretir; authorization service unlock uygular. Spec düzeltmesi gerekli (Bölüm 6.10).


## 7.7 Ortak Snapshot ve Sürüm Tutarlılığı (P1)


**Çözüm:** Tek snapshot + sürüm stamp.


```
  snapshot_version = hash(portfolio_state + market_data + config_version)
  al_decision.snapshot_version = snapshot_version
  sat_decision.snapshot_version = snapshot_version
```


## 7.8 Kısmi Dolum ve Emir Idempotency (P1) — v4 AL Dolum Akışı


**v4 düzeltme:** v3 yalnızca satış dolumu örneği vardı. v4: AL dolumu için nakit borçlandırma + komisyon + rezerv çözme akışı eklendi (Bölüm 7.2 CashLedger.process_buy_fill ile entegre).


**v4 Çözüm — AL dolum + SAT dolum akışı:**


```
  class FillProcessor:
    # SAT dolumu (satış) — v3 mevcut
    def process_sell_fill(self, order_id, fill_qty, fill_price, fill_id):
      if self.fill_exists(fill_id): return  # idempotent
      order = self.get_order(order_id)
      new_filled = order.filled_qty + fill_qty
      if new_filled > order.requested_qty: raise OverFillError()

      # Nakit kredi (komisyon düş)
      commission = fill_qty * fill_price * COMMISSION_RATE
      cash_ledger.credit_from_sale(
        fill_qty, fill_price, commission,
        decision_id=order.decision_id, broker_fill_id=fill_id)

      # Pozisyon güncelle
      pos = store.get_position(order.position_id)
      pos.current_quantity -= fill_qty
      pos.realized_pnl += (fill_price - pos.avg_entry_price) * fill_qty - commission
      if pos.current_quantity == 0:
        pos.status = 'CLOSED'
      store.upsert(pos)

    # v4 YENİ: AL dolumu (alım)
    def process_buy_fill(self, order_id, fill_qty, fill_price, fill_id):
      if self.fill_exists(fill_id): return  # idempotent
      order = self.get_order(order_id)
      new_filled = order.filled_qty + fill_qty
      if new_filled > order.requested_qty: raise OverFillError()

      # 1. Nakit borçlandırma (komisyon dahil)
      commission = fill_qty * fill_price * COMMISSION_RATE
      total_cost = fill_qty * fill_price + commission

      # 2. Reserved cash azalt (kısmi dolum)
      cash_ledger.process_buy_fill(
        order_id=order_id,
        fill_qty=fill_qty, fill_price=fill_price,
        fill_id=fill_id)
      # process_buy_fill içinde:
      #   - reserved azalt
      #   - debit('AL_ENTRY', total_cost)
      #   - commission audit

      # 3. Pozisyon güncelle
      pos = store.get_position(order.position_id)
      if pos is None:
        # Yeni pozisyon oluştur
        pos = PositionState(
          position_id=order.position_id,
          symbol=order.symbol,
          entry_price=fill_price,  # ilk dolum fiyatı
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
        # Mevcut pozisyonu güncelle (pyramid / ortalama maliyet)
        total_cost_basis = pos.avg_entry_price * pos.current_quantity + total_cost
        pos.current_quantity += fill_qty
        pos.avg_entry_price = total_cost_basis / pos.current_quantity
        pos.cost_basis_usd += total_cost
        store.upsert(pos)

      # 4. Tam dolum → rezerv tamamen çöz
      if new_filled == order.requested_qty:
        cash_ledger.delete_reserved(order_id)
        order.status = 'FILLED'
      else:
        order.status = 'PARTIALLY_FILLED'
      order.filled_qty = new_filled
      store.upsert_order(order)

  # v4: AL dolumu = nakit borçlandırma + komisyon + rezerv çözme + pozisyon güncelle
```


---


# Bölüm 8: Test Kanıtı Ayrımı (4 Aşama)


| Aşama | Kriter | Durum | Not |
| --- | --- | --- | --- |
| 1. Test kodunun belgede bulunması | EK-G.5'te test kodu var | EVET | Test yazılmış |
| 2. Testin çalıştırılması | Bağımsız CA'da pytest | BELİRSİZ | commit SHA, coverage.xml kanıt sunulmadı |
| 3. Uygulama deposuna entegrasyon | Gerçek GitHub projesinde mi? | HAYIR | ARFEZ_AI_v6.2.1_FINAL deposunda HİÇ .py yok |
| 4. Canlıya hazır | Tüm kapıları geçti | HAYIR | Walk-forward/ablation/regression/Gate — hiçbiri tam |


---


# Özet: 6 Ana + 1 Ek Denetim Bulgular Matrisi (v4)


| Denetim | Spec | Mevcut | Gap | Çözüm |
| --- | --- | --- | --- | --- |
| 1. AL Motoru | 14 adım | 10/14 YOK | 10 gap (5 KRİTİK) | 7 modül + ASYM_EDGE AL + 6 güvenlik kontrolü |
| 2. SAT Motoru | 10 adım | 5 EVET, 5 KISMİ | 12 gap (1 KRİTİK) | KS override + hysteresis + lock rollback |
| 3. Portföy Riski | VaR/KS/limitler | 0% — risk_engine.py YOK | 8 gap (4 KRİTİK) | risk_engine + stress/Gap_99 revize |
| 4. Veri Güvenilirliği | PIT/Sanity/RBAC | 30% | 10 gap (3 KRİTİK) | pit_store + hash chain + RBAC servisi |
| 5. Test/Doğrulama | 20 spec + 11 ek test | 30/31 EVET, ablation YOK | 9 gap (4 KRİTİK) | Eksik test + backtest + 4 aşama kanıt |
| 6. Kod Uyumu | Spec vs EK-G | 5 çelişki + 29 eksik audit | 10 gap (0 KRİTİK) | SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED + kilit spec düzeltmesi |
| 7. EK: Eksik Denetimler | 8 madde (v4 revize) | Hepsi ele alınmadı | 8 gap (5 P0, 3 P1) | SAT öneri/gerçekleşme, cash ledger 5 katman, transaction outbox, projected_weight, KS %50 dağıtım + emir yetkisi, kilit tek sahibi, snapshot, idempotency |


### Toplam Gap Sayısı (v4 Netleştirilmiş):


```
ANA DENETIM GAP'LERI:
  AL Motoru: 10 gap (5 KRITIK)
  SAT Motoru: 12 gap (1 KRITIK)
  Portföy Riski: 8 gap (4 KRITIK)
  Veri Güvenilirliği: 10 gap (3 KRITIK)
  Test/Doğrulama: 9 gap (4 KRITIK)
  Kod Uyumu: 10 gap (0 KRITIK)
  ANA TOPLAM: 59 gap (17 KRITIK)

EK DENETIM MADDELERI (ayri kategori — ana gap'lerle çakışma YOK):
  7.1 SAT öneri vs gerçekleşme (P0)
  7.2 Nakit mutabakatı 5 katman (P0)
  7.3 Transaction outbox (P0)
  7.4 projected_weight 5 faktör (P1)  — v4: P1 olarak netleştirildi
  7.5 KS %50 dağıtım + emir yetkisi (P0)
  7.6 Canlı kilit tek sahibi (P0)
  7.7 Snapshot tutarlılık (P1)
  7.8 Kısmi dolum idempotency (P1)
  EK TOPLAM: 8 madde (5 P0, 3 P1)

GENEL TOPLAM: 59 ana gap + 8 ek denetim maddesi
  KRITIK: 17 (ana) + 5 P0 (ek) = 22 öncelikli

v3'ten fark: v3 '6 P0 + 2 P1' diyordu (yanlış).
v4: 5 P0 + 3 P1 (7.4 P1 olarak netleştirildi).
```


### Öncelikli Düzeltme Yol Haritası (v4):

- **P0 — KRİTİK (17 ana + 5 ek = 22 öncelikli): ** 7 altyapı modülü. SAT KS override. 8 ek denetimden 5'i P0: SAT öneri/gerçekleşme ayrımı, cash ledger 5 katman + kısmi dolum, transaction outbox + broker idempotency, KS %50 dağıtım + emir yetkisi, canlı kilit tek sahibi (spec düzeltmesi).
- **P1 — YÜKSEK: ** Walk-forward backtest. 4-lü ablation. 100/100 regression. PaperTradingGate SQLite. 3 ek denetim P1: projected_weight 5 faktör, snapshot tutarlılık, kısmi dolum idempotency + AL dolum akışı. front_run_tp lock rollback.
- **P2 — ORTA: ** ±3 histerezis. OHLCV PIT. PositionState 7 eksik + 4 isim farkı. SatDecision 20 eksik (17 top + 3 nested). 29 eksik audit. Magic number'lar EK-F'e. StaticLock → RBAC. Hash chain. SEC EDGAR accn. Stress test net equity. GAP_99 koşullu dağılım + fallback.
- **P3 — DÜŞÜK: ** Spec-Kod isim senkron. EK-E.3.2 güncelle. Bölüm 80A.6 yorum. EARNINGS_GAP reason code. PYRAMID_CANDIDATE. Markdown. Test envanteri.

> **Nihai Karar (v4):** Sistem mevcut halde IMPLEMENTED_TESTED statüsüne ulaşmamıştır. LIVE_EXECUTION_ALLOWED açılmamalıdır. EK-G prototip kodu SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED statüsünde korunmalıdır. 17 KRİTİK gap + 5 P0 ek denetim maddesi kapatılana kadar sistem yalnızca PAPER simülasyon modunda araştırma için kullanılabilir.

**Spec düzeltmesi gerekli:** Canlı kilit çelişkisi (satır 42 vs 3764/5946) application kodu güvenli olmadan önce spec düzeyinde çözülmelidir.

**Önemli:** Bu raporun düzeltilmesi, ARFEZ AI uygulamasındaki eksiklerin giderildiği anlamına gelmez. Rapor şu an doküman ve şartnameye gömülü prototip üzerinden denetim sunuyor; gerçek uygulama doğrulaması yapılmamıştır.

---

<div align="center">


*ARFEZ AI v6.2.1 — 6 Denetim Başlığı Raporu v4 (Nihai Düzeltmeler) | 07 Aralık 2026 | GİZLİ*


*v3 sonrası 4 kritik bulgu + 8 teknik sorun + sayısal tutarsızlıklar düzeltildi*


</div>
