# ARFEZ AI v6.2.1-REV-C — DEĞİŞİKLİK LİSTESİ (TESLİMAT 2)

**Tarih:** 2026-12-07  
**Kaynak:** `ARFEZ_AI_FINAL_v6.2.1_FINAL.md` (v6.2.1-REV-B, 8.770 satır)  
**Hedef:** `ARFEZ_AI_MASTER_SPEC_v6.2.1_REV-C.md` (v6.2.1-REV-C, 8.950 satır)  
**Toplam Değişiklik:** 30 madde (RC-01 → RC-30)

---

## 1. DEĞİŞİKLİK TABLOSU

Her değişiklik için: eski bölüm/hüküm, yeni bölüm/hüküm, gerekçe, etkilenen çapraz referanslar ve sistem kararlarına olası etkisi sunulmuştur.

### RC-01: 76.11.6 0.64 → 0.62 Aritmetik Düzeltme

| Alan | Detay |
|---|---|
| **Eski Bölüm** | 76.11.6 SAT Skorlama Ağırlıkları (L3914–3921) |
| **Eski Hüküm** | `0.28/0.64`, `0.24/0.64`, `toplam = 0.64` (4 yerde) |
| **Yeni Bölüm** | 76.11.6 (aynı bölüm, REV-C ile düzeltilmiş) |
| **Yeni Hüküm** | `0.28/0.62`, `0.24/0.62`, `toplam = 0.62`; açıklama notu eklendi |
| **Gerekçe** | Aritmetik hata: 0.28 + 0.24 + 0.10 = 0.62 (0.64 değil). EK-F changelog "0.62 paydasına düzeltilmiş" diyordu ama 76.11.6 metni hâlâ 0.64 kullanıyordu. |
| **Etkilenen Çapraz Ref.** | Bölüm 78A.5 (`normalize_weights`), EK-F changelog, A6 görev belgesi (kapsam dışı) |
| **Sistem Kararlarına Etki** | Faz 1 ağırlık normalizasyonu matematiksel olarak doğru çalışır (`0.451613 + 0.387097 + 0.161290 = 1.00`). Önceki metin yanlış payda göstermesine rağmen sonuç değerleri doğru olduğundan runtime etkisi yoktu; yalnızca dokümantasyon tutarlılığı düzeltilmiştir. |

### RC-02: 76.11.2 Hard Stop R_max Kalıntısı Kaldırma

| Alan | Detay |
|---|---|
| **Eski Bölüm** | 76.11.2 Hard Stop (Long) L3852 |
| **Eski Hüküm** | `C_t < P_entry × 1.02` (`R_max ≥ %20` iken maliyet koruma) → EXIT |
| **Yeni Bölüm** | 76.11.2 Hard Stop (Long) — REV-C |
| **Yeni Hüküm** | (`R_gain ≥ R_GAIN_BREAKEVEN_TRIGGER (1.0)` AND `C_t < P_entry × 1.02`) → EXIT |
| **Gerekçe** | R_max yüzde eşiği Bölüm 76.11.3'te "YÜRÜRLÜKTEN KALDIRILDI — REV-B Yama 1.2" olarak üstü çizilmişti; ancak 76.11.2 hâlâ aktif kural olarak referans veriyordu. R_gain R-multiple tek kanonik model. |
| **Etkilenen Çapraz Ref.** | 76.11.3 (R_max kaldırma), EK-F `profit_floor` (`R_GAIN_BREAKEVEN_TRIGGER: 1.0`), 77A Adım 4, 85.1 |
| **Sistem Kararlarına Etki** | Maliyet koruma kuralı artık R_gain (R-multiple) bazlı çalışır. `R_gain = (HWM - P_entry) / R_unit` ≥ 1.0 iken breakeven + %2 koruma uygulanır. Davranış değişikliği: R_max yüzde bazlı iken R_gain R-multiple bazlı; bu, REV-B'nin zaten tanımladığı ama 76.11.2'de uygulamadığı geçişi tamamlar. |

### RC-03: 76.11.3 PROFIT_FLOOR_ALPHA_MAX=0.95 Kalıntısı

| Alan | Detay |
|---|---|
| **Eski Bölüm** | 76.11.3 Profit Floor Eşikleri L3867 |
| **Eski Hüküm** | `PROFIT_FLOOR_ALPHA_MAX = 0.95` (Rejim α'sı CRISIS_STRESS) |
| **Yeni Bölüm** | 76.11.3 — REV-C |
| **Yeni Hüküm** | `~~PROFIT_FLOOR_ALPHA_MAX~~ (YÜRÜRLÜKTEN KALDIRILDI — REV-C; eski v6.2 kalıntısı)` — üstü çizili |
| **Gerekçe** | 0.95 değeri eski v6.2 kalıntısıdır. Bölüm 76.11.1'deki CRISIS_STRESS α = 0.50 ile çelişir. Kanonik α değerleri 76.11.1 rejim tablosundadır (RISK_ON: 0.65, ..., CRISIS_STRESS: 0.50). |
| **Etkilenen Çapraz Ref.** | 76.11.1 (kanonik α değerleri), EK-F `regime_params` |
| **Sistem Kararlarına Etki** | α artık `regime_params` bloğundan okunur; sabit 0.95 değeri kullanılmaz. Profit Floor hesabı `P_floor = P_entry + α × (HWM - P_entry)` formülünde rejime göre α kullanılır. |

### RC-04: 76.11.7.1 effective_rr_min Eski Formül Düzeltme

| Alan | Detay |
|---|---|
| **Eski Bölüm** | 76.11.7.1 `effective_rr_min` parametresi L3955 |
| **Eski Hüküm** | `Effective_RR_Net = (Target_effective - Entry + TP_offset) / (Entry - Stop_active)` ≥ 1.5 |
| **Yeni Bölüm** | 76.11.7.1 — REV-C kanonik formül |
| **Yeni Hüküm** | `Effective_RR_Net = (Target_blended - Entry - c_round_trip_usd) / ((Entry - Stop_active_long) + c_round_trip_usd)` ≥ 1.5 (Bölüm 79.2 L4621 ile senkron) |
| **Gerekçe** | Eski formül TP_offset'i geri ekleyerek çift düzeltme yapıyordu (`Target_effective = Target_raw - TP_offset` zaten TP_offset düşülmüştür). Ayrıca Target_blended (f_front ağırlıklandırması) ve c_round_trip_usd (round-trip maliyet) bileşenlerini atlıyordu. |
| **Etkilenen Çapraz Ref.** | Bölüm 79.2 (kanonik formül), EK-G.3 (`compute_effective_rr_net`), A5 görev belgesi (kapsam dışı) |
| **Sistem Kararlarına Etki** | AL sinyallerinin risk/getiri değerlendirmesi artık maliyet ve önü kısmi realizasyon dahil doğru hesaplanır. Önceki formül maliyetleri ve Target_blended'i atladığı için Effective_RR_Net değerleri yanıltıcıydı. |

### RC-05: 77 Adım 5 %73 Aritmetik Hatayı Düzeltme

| Alan | Detay |
|---|---|
| **Eski Bölüm** | 77 Adım 5 %80 Kuralı L4046 |
| **Eski Hüküm** | "Teknik + Temel + Makro + Değerleme + Sektör + Haber = %93 ... Eğer Teknik de eksikse toplam = %73 < %80 → WAIT" |
| **Yeni Bölüm** | 77 Adım 5 %80 Kuralı — REV-C |
| **Yeni Hüküm** | W-2026-11-B ağırlıklarıyla: zorunlu faktörler + opsiyonel Analist+Options eksik → %95 ≥ %80 → devam. Teknik (%25) de eksikse → %70 < %80 → WAIT. Ayrıca zorunlu faktör eksikliğinde öncelikli tetikleyici %80 kuralı değil, zorunlu faktör kuralıdır. |
| **Gerekçe** | Aritmetik hata: W-2026-11-B ağırlıklarıyla 0.25+0.21+0.21+0.11+0.09+0.08 = 0.95 (%93 değil). Teknik eksikse 0.95-0.25 = 0.70 (%73 değil). Ayrıca örnek yanıltıcı: Teknik zorunlu faktördür, eksikliği %80 kuralından önce zorunlu faktör WAIT'ini tetikler. |
| **Etkilenen Çapraz Ref.** | Bölüm 78.1 (W-2026-11-B ağırlıkları) |
| **Sistem Kararlarına Etki** | Dokümantasyon doğruluğu. Runtime etkisi yok (kuralların kendisi değişmedi, yalnızca örnek açıklama düzeltildi). |

### RC-06: 77A Adım 4 Hard Stop R_max Kalıntısı

| Alan | Detay |
|---|---|
| **Eski Bölüm** | 77A Adım 4 L4100 |
| **Eski Hüküm** | (`R_max ≥ %20` AND `C_t < P_entry × 1.02`) → EXIT |
| **Yeni Bölüm** | 77A Adım 4 — REV-C |
| **Yeni Hüküm** | (`R_gain ≥ R_GAIN_BREAKEVEN_TRIGGER (1.0)` AND `C_t < P_entry × 1.02`) → EXIT |
| **Gerekçe** | R_max kalıntısı. RC-02 ile aynı gerekçe. |
| **Etkilenen Çapraz Ref.** | 76.11.2 (Hard Stop tanımı), 76.11.3 (R_max kaldırma) |
| **Sistem Kararlarına Etki** | Hard Stop kuralı R_gain bazlı çalışır. |

### RC-07: 77A Adım 7 Profit Floor R_max Kalıntıları

| Alan | Detay |
|---|---|
| **Eski Bölüm** | 77A Adım 7 L4117–4118 |
| **Eski Hüküm** | Profit Floor: `R_max ≥ %40`; Maliyet Koruma: `R_max ≥ %20` |
| **Yeni Bölüm** | 77A Adım 7 — REV-C |
| **Yeni Hüküm** | Profit Floor: `R_gain ≥ R_GAIN_FLOOR_TRIGGER (2.0)`; Maliyet Koruma: `R_gain ≥ R_GAIN_BREAKEVEN_TRIGGER (1.0)` |
| **Gerekçe** | R_max kalıntıları. RC-02 ile aynı gerekçe. |
| **Etkilenen Çapraz Ref.** | 79A.2 (Profit Floor), EK-F `profit_floor` (`R_GAIN_FLOOR_TRIGGER: 2.0`) |
| **Sistem Kararlarına Etki** | Profit Floor ve Maliyet Koruma R_gain bazlı çalışır. |

### RC-08: 77A Adım 9 Intraday Collar İlk İhlal → WAIT

| Alan | Detay |
|---|---|
| **Eski Bölüm** | 77A Adım 9 L4140 |
| **Eski Hüküm** | `Intraday_Collar_Breach = true` VEYA `intraday_breach_count ≥ 2` ise EXIT üretilir |
| **Yeni Bölüm** | 77A Adım 9 — REV-C |
| **Yeni Hüküm** | İlk ihlal (`Intraday_Collar_Breach = true`) → WAIT + 24 saat cooldown; `intraday_breach_count ≥ 2` → EXIT |
| **Gerekçe** | Bölüm 80.5 (L5263–5265) "ilk ihlal → WAIT, ≥2 ihlal → EXIT" tanımlar. 77A Adım 9 önceki sürümde ilk ihlalde EXIT üretiyordu; bu 80.5 ile çelişiyordu. 80.5 daha ayrıntılı ve kanonik kaynaktır. |
| **Etkilenen Çapraz Ref.** | 80.5 (Intraday Collar hook), 76.11.7.2 (`intraday_collar`), EK-G.3 (`check_intraday_collar`) |
| **Sistem Kararlarına Etki** | İlk intraday collar ihlali artık EXIT yerine WAIT üretir. Bu, tek seferlik volatilite spike'larında pozisyonun korunmasını sağlar; yalnızca tekrarlanan ihlaller (5 iş gününde ≥2) EXIT üretir. Güvenlik açısından daha konservatif bir davranış değişikliği değildir; 80.5'in zaten tanımladığı davranışı 77A'ya senkronize eder. |

### RC-09: 77A JSON α=0.80 → α=0.60 ve R_max Kaldırma

| Alan | Detay |
|---|---|
| **Eski Bölüm** | 77A JSON örneği L4182–4185 |
| **Eski Hüküm** | rationale: "profit floor tightened to alpha=0.80", "R_max=46.4%" |
| **Yeni Bölüm** | 77A JSON örneği — REV-C |
| **Yeni Hüküm** | rationale: "profit floor alpha=0.60 per Bölüm 76.11.1", "R_gain=2.1R, above R_GAIN_FLOOR_TRIGGER=2.0" |
| **Gerekçe** | JSON verisi `"sat_profit_floor_alpha": 0.60` (doğru) iken rationale metni α=0.80 (yanlış) yazıyordu. TRANSITION rejimi için kanonik α=0.60 (76.11.1). R_max=46.4% kaldırılmış parametre kalıntısı. |
| **Etkilenen Çapraz Ref.** | 76.11.1 (TRANSITION α=0.60) |
| **Sistem Kararlarına Etki** | JSON örneği artık kanonik α değeriyle tutarlı. Örnek olduğu için runtime etkisi yok. |

### RC-10: 77A JSON TRIM_25 Cooldown 5 → 1 İş Günü

| Alan | Detay |
|---|---|
| **Eski Bölüm** | 77A JSON `cooldown_state` L4192 |
| **Eski Hüküm** | `"cooldown_until": "2026-12-09"` (last_action_date 2026-12-02'den 5 iş günü sonra) |
| **Yeni Bölüm** | 77A JSON — REV-C |
| **Yeni Hüküm** | `"cooldown_until": "2026-12-03"` (1 iş günü sonra) |
| **Gerekçe** | TRIM_25_COOLDOWN_DAYS = 1 (76.11.4, 80A.3, EK-F). JSON örneği 5 iş günü kullanıyordu; bu kanonik değerle çelişiyordu. |
| **Etkilenen Çapraz Ref.** | 76.11.4, 80A.3, EK-F `cooldown_days.TRIM_25` |
| **Sistem Kararlarına Etki** | JSON örneği artık kanonik cooldown değeriyle tutarlı. Örnek olduğu için runtime etkisi yok. |

### RC-11: 79.2 Mükerrer Eski Effective_RR_Net Formülü Kaldırma

| Alan | Detay |
|---|---|
| **Eski Bölüm** | 79.2 L4760–4767 |
| **Eski Hüküm** | `Effective_RR_Net = (Target_effective - Entry + TP_offset) / (Entry - Stop_active)` (ikinci, eski formül) |
| **Yeni Bölüm** | 79.2 — REV-C |
| **Yeni Hüküm** | Eski formül kaldırıldı; kanonik L4621 formülüne (`Target_blended` + `c_round_trip_usd`) yönlendirme |
| **Gerekçe** | Aynı bölümde iki farklı formül mevcuttu. L4621 (BULGU-004) kanonik; L4763 eski. RC-04 ile aynı gerekçe. |
| **Etkilenen Çapraz Ref.** | 76.11.7.1 (RC-04 ile düzeltilmiş), EK-G.3, A5 görev belgesi (kapsam dışı) |
| **Sistem Kararlarına Etki** | Tek kanonik formül. Effective_RR_Net hesabı artık tüm bölümlerde aynı formülle yapılır. |

### RC-12: 80.4 Rejim Override Tablosu M=1.5 → EK-F Değerleri

| Alan | Detay |
|---|---|
| **Eski Bölüm** | 80.4 SAT Motoru Hook tablosu L5248–5249 |
| **Eski Hüküm** | RESTRICTED: `M=1.5, α=0.90, TRIM ≥ 50`; TRIGGERED: `M=1.5, α=0.95, TRIM ≥ 50` |
| **Yeni Bölüm** | 80.4 — REV-C |
| **Yeni Hüküm** | RESTRICTED: `M=3.5, α=0.55, trim_score=60`; TRIGGERED: `M=4.0, α=0.50, trim_score=55` |
| **Gerekçe** | Eski değerler v6.2 kalıntısıdır. Bölüm 76.11.1 ve EK-F `regime_params` RISK_OFF (M=3.5, α=0.55) ve CRISIS_STRESS (M=4.0, α=0.50) tanımlar. 80.4 tablosu bu kanonik değerlerle çelişiyordu. |
| **Etkilenen Çapraz Ref.** | 76.11.1 (kanonik rejim tablosu), EK-F `regime_params` + `kill_switch_regime_override`, EK-G.3 |
| **Sistem Kararlarına Etki** | Kill Switch RESTRICTED/TRIGGERED durumlarında SAT motoru artık doğru M ve α değerleri kullanır. Önceki değerlerle (M=1.5) krizde çok sıkı stop uygulanırdı (flash-crash whipsaw riski); yeni değerlerle (M=3.5/4.0) stopa nefes aldırılır. Bu, v6.2.1'in temel felsefesinin (krizde gevşek stop) 80.4 tablosuna da uygulanmasını sağlar. |

### RC-13: 80A.2 TRIM_25 Cooldown 5 → 1 İş Günü

| Alan | Detay |
|---|---|
| **Eski Bölüm** | 80A.2 Lifecycle tablosu L5338 |
| **Eski Hüküm** | `TRIM_25 → cooldown_until = now + 5 iş günü` |
| **Yeni Bölüm** | 80A.2 — REV-C |
| **Yeni Hüküm** | `TRIM_25 → cooldown_until = now + 1 iş günü (NYSE)` |
| **Gerekçe** | 76.11.4, 80A.3 ve EK-F `TRIM_25: 1` NYSE iş günü tanımlar. 80A.2 lifecycle tablosu 5 iş günü kullanıyordu; bu kanonik değerle çelişiyordu. RC-10 ile aynı gerekçe. |
| **Etkilenen Çapraz Ref.** | 76.11.4, 80A.3, EK-F `cooldown_days.TRIM_25` |
| **Sistem Kararlarına Etki** | TRIM_25 sonrası cooldown artık 1 iş günü (5 değil). Bu, SAT motorunun küçük realizasyonlardan sonra hızla yeniden değerlendirme yapmasını sağlar; whipsaw önleme için yeterlidir (aynı seviyede tekrar TRIM_25 üretilmez). |

### RC-14: 80A.6 API Kontratı Tutarsızlığı Düzeltme

| Alan | Detay |
|---|---|
| **Eski Bölüm** | 80A.6 API Kontratı L5421, L5432, L5455 |
| **Eski Hüküm** | `status: str = "OPEN"` (OPEN|CLOSED); `_init_schema` "15 kolon"; `cooldown_until = now + timedelta(days=cooldown_days)` |
| **Yeni Bölüm** | 80A.6 — REV-C |
| **Yeni Hüküm** | `status: str = "HOLD"` (HOLD|WATCH|ACTIVE_TRIMMED_25|...|CLOSED); `_init_schema` tam alan seti açıklaması (80A.1 ve EK-F portfolio_state_store ile senkron); `cooldown_until = add_business_days(now, cooldown_days)` |
| **Gerekçe** | 80A.6 API kontratı 80A.1 şeması (STATUS_ENUM) ve EK-G.2 koduyla uyumsuzdu. Status enum'u 80A.1'de 7 değerli (HOLD, WATCH, ACTIVE_TRIMMED_25/50/75, PENDING_EXIT, CLOSED); "OPEN|CLOSED" basit prototip gösterimiydi. Cooldown NYSE iş günü bazlı olmalıdır (takvim günü değil). |
| **Etkilenen Çapraz Ref.** | 80A.1 (kanonik şema), EK-G.2 (`PositionState` dataclass), EK-F `portfolio_state_store` |
| **Sistem Kararlarına Etki** | API kontratı artık kanonik şema ile uyumlu. Prototip kod (EK-G.2) zaten doğru değerleri kullanıyordu; spec metni düzeltilerek tutarlılık sağlandı. |

### RC-15: 85.1 Profit Floor R_max Kalıntısı

| Alan | Detay |
|---|---|
| **Eski Bölüm** | 85.1 P0 SAT Kabul Kriterleri L5920 |
| **Eski Hüküm** | Profit Floor ihlali (`R_max ≥ %40` AND `C_t ≤ P_floor`) → EXIT |
| **Yeni Bölüm** | 85.1 — REV-C |
| **Yeni Hüküm** | Profit Floor ihlali (`R_gain ≥ R_GAIN_FLOOR_TRIGGER (2.0)` AND `C_t ≤ P_floor`) → EXIT |
| **Gerekçe** | R_max kalıntısı. RC-02 ile aynı gerekçe. |
| **Etkilenen Çapraz Ref.** | 79A.2 (Profit Floor), 76.11.3 (R_max kaldırma), EK-F `profit_floor` |
| **Sistem Kararlarına Etki** | Kabul kriteri R_gain bazlı çalışır. |

### RC-16: 85.1 PaperTradingGate Kalite Formülü Notu

| Alan | Detay |
|---|---|
| **Eski Bölüm** | 85.1 Paper Trading Gate Kabul Kriterileri L5942 |
| **Eski Hüküm** | `avg_quality ≥ 0.70`. Kalite = `clip(1 − Exit_Risk_Score/200, 0, 1)` (açıklama yok) |
| **Yeni Bölüm** | 85.1 — REV-C |
| **Yeni Hüküm** | Aynı formül + geçici not: formül meşru TRIM/EXIT sinyalleri (Score ≥ 65) için quality < 0.70 üretir (Score=65 → quality=0.675). Formülün yeniden kalibre edilmesi Risk Komitesi kararına bağlıdır (karar bekleyen konu). `max_signals=100` üst sınırı için rolling window önerisi (karar bekleyen). |
| **Gerekçe** | V8-18: `1 − Exit_Risk_Score/200` formülü yüksek riskli (ama meşru) SAT sinyallerini kalite kapısında cezalandırma riski taşır. Formül değiştirme tasarım kararı gerektirir; spec'e not eklenmiştir. |
| **Etkilenen Çapraz Ref.** | EK-G.4c (`record_signal`), 85.1 (PaperTradingGate kabul kriterleri) |
| **Sistem Kararlarına Etki** | Formül değiştirilmedi (korundu); yalnızca risk notu eklendi. avg_quality ≥ 0.70 koşulu tüm kayıtlı sinyallerin ortalaması üzerinden hesaplanır (tek yüksek-risk sinyali ortalamayı eşik altına düşürmez). |

### RC-17: 86.2 tc_util ve net_ret_adv Entegrasyonu

| Alan | Detay |
|---|---|
| **Eski Bölüm** | 86.2 Geçiş Maliyeti ve Hurdle Rate Kararı L6073, L6083 |
| **Eski Hüküm** | `TC_{i→j} = c_sell,i + c_buy,j + spread_est + slippage_est`; karar: `U_j - U_i > TC_{i→j} + Δ_hurdle` |
| **Yeni Bölüm** | 86.2 — REV-C |
| **Yeni Hüküm** | `tc_util = (sell_cost_pct / sig_i) + (buy_cost_pct / sig_j)`; `net_ret_adv = (E[R_target,j] - E[R_rem,i]) - (sell_cost_pct + buy_cost_pct)`; karar: `(U_j - U_i > tc_util + Δ_hurdle) AND (net_ret_adv > Δ_hurdle) AND rejim ∉ {RISK_OFF, CRISIS_STRESS}` |
| **Gerekçe** | Bölüm 86 girişi (L6044, REV-B BULGU-015) tc_util ve net_ret_adv tanımlamıştı ama 86.2 karar kuralına işlenmemişti. İki farklı geçiş maliyeti tanımı aynı bölümde mevcuttu. EK-G.4a prototip kodu zaten tc_util uyguluyor. |
| **Etkilenen Çapraz Ref.** | 86.1 (`U_i`, `U_j` — Q_i ekli), EK-G.4a (`RotationEngine.optimize`), 76.11.5 (hurdle rate) |
| **Sistem Kararlarına Etki** | Rotasyon karar artık volatilite-normalize maliyet (tc_util) ve net getiri avantajı (net_ret_adv) çift kontrolü ile çalışır. Önceki basit TC toplamı yüksek volatilite varlıklarda maliyeti aşırı cezalandırıyordu; tc_util volatilite ölçeğine normalize eder. Çift kontrol churning (sık rotasyon) önler. |

### RC-18: 86.4 ROTATION_FAZ_STATUS IMPLEMENTED → SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED

| Alan | Detay |
|---|---|
| **Eski Bölüm** | 86.4 Statü ve Geçiş L6125–6126 |
| **Eski Hüküm** | `ROTATION_FAZ_1_STATUS = IMPLEMENTED`, `ROTATION_FAZ_2_STATUS = IMPLEMENTED` |
| **Yeni Bölüm** | 86.4 — REV-C |
| **Yeni Hüküm** | `ROTATION_FAZ_1_STATUS = SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED`, `ROTATION_FAZ_2_STATUS = SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED` |
| **Gerekçe** | Gerçek GitHub deposunda 0 `.py` dosyası mevcuttur. EK-G.4a prototip kodu vardır ama gerçek repo, CI testi veya runtime doğrulaması yoktur. `IMPLEMENTED` etiketi yanıltıcıdır. |
| **Etkilenen Çapraz Ref.** | EK-E.3.1 (statü tanımları), EK-E.3.2 (modül statüleri), Bölüm 85.5 (statü yaşam döngüsü) |
| **Sistem Kararlarına Etki** | Rotasyon modülünün statüsü doğru yansıtılır. Canlı işlem hazırlığı için gerçek kod ve test kanıtı gerektiği açıkça belirtilir. |

### RC-19: EK-E.3.1 Yeni Statü Tanımı

| Alan | Detay |
|---|---|
| **Eski Bölüm** | EK-E.3.1 Statü tanımları |
| **Eski Hüküm** | 5 statü: SPECIFIED_NOT_IMPLEMENTED, IMPLEMENTED, IMPLEMENTED_TESTED, VERIFIED, DEPRECATED |
| **Yeni Bölüm** | EK-E.3.1 — REV-C |
| **Yeni Hüküm** | 6 statü: yukarıdakiler + `SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED` (KISIM VI'da tanımlı + EK-G'de gömülü prototip kod var; gerçek repo .py yok) |
| **Gerekçe** | EK-G modülleri için doğru statü eksikti. `IMPLEMENTED` yanıltıcı, `SPECIFIED_NOT_IMPLEMENTED` eksik (prototip kod var). |
| **Etkilenen Çapraz Ref.** | EK-E.3.2, Bölüm 85.5 |
| **Sistem Kararlarına Etki** | Modül statüleri artık doğru sınıflandırılır. |

### RC-20: EK-E.3.2 Yanlış IMPLEMENTED Etiketleri

| Alan | Detay |
|---|---|
| **Eski Bölüm** | EK-E.3.2 Modül bazlı uygulama durumu L6374–6377 |
| **Eski Hüküm** | `rotation_engine.py = IMPLEMENTED`, `gates.py = IMPLEMENTED`, `pipeline.py = IMPLEMENTED`, `tests/test_sat_v621.py = IMPLEMENTED` |
| **Yeni Bölüm** | EK-E.3.2 — REV-C |
| **Yeni Hüküm** | Tümü `SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED` |
| **Gerekçe** | RC-18 ile aynı. Gerçek repo .py yok; EK-G prototip kodu var. |
| **Etkilenen Çapraz Ref.** | EK-E.3.1 (RC-19), Bölüm 85.5 |
| **Sistem Kararlarına Etki** | Modül statüleri doğru yansıtılır. |

### RC-21: EK-F exit_risk_score Eşikleri Lower-Bound Convention

| Alan | Detay |
|---|---|
| **Eski Bölüm** | EK-F `exit_risk_score` bloğu L6688–6691 |
| **Eski Hüküm** | `TRIM_25_THRESHOLD: 75`, `TRIM_50_THRESHOLD: 85`, `TRIM_75_THRESHOLD: 92`, `EXIT_THRESHOLD: 92` |
| **Yeni Bölüm** | EK-F — REV-C |
| **Yeni Hüküm** | `HOLD_THRESHOLD: 50`, `WATCH_THRESHOLD: 50`, `TRIM_25_THRESHOLD: 65`, `TRIM_50_THRESHOLD: 75`, `TRIM_75_THRESHOLD: 85`, `EXIT_THRESHOLD: 92` + açıklama yorumları |
| **Gerekçe** | TRIM_75_THRESHOLD = EXIT_THRESHOLD = 92 çelişkisi. EK-G.3 kodu hardcoded `exit_risk >= 85.0 → TRIM_75` kullanır (lower bound). Eşikler lower-bound convention'ına (aksiyonun tetiklendiği minimum Score) düzeltilmiştir. 76.11.2 tablosu ile senkron: TRIM_25 [65,75), TRIM_50 [75,85), TRIM_75 [85,92), EXIT [92,100]. |
| **Etkilenen Çapraz Ref.** | Bölüm 76.11.2 (kanonik aralıklar), EK-G.3 (hardcoded değerler) |
| **Sistem Kararlarına Etki** | Eşik değerleri artık kod ve spec arasında tutarlı. Önceki TRIM_75_THRESHOLD=92 kodda kullanılmıyordu (kod hardcoded 85 kullanıyordu); spec artık kodla uyumlu. |

### RC-22: EK-F crowding_contribution_multiplier Ekleme

| Alan | Detay |
|---|---|
| **Eski Bölüm** | EK-F `scoring_weights` bloğu |
| **Eski Hüküm** | Sadece 5 alt motor ağırlıkları (crowding multiplier yok) |
| **Yeni Bölüm** | EK-F `scoring_weights` — REV-C |
| **Yeni Hüküm** | `crowding_contribution_multiplier: 10.0` + floor + description eklendi |
| **Gerekçe** | V8-15/V8-29: EK-G.3 L7576 hard-coded `crowding_score * 10.0` magic number. Bu katsayı EK-F'te tanımlı değildi. Spec'e taşınmıştır. |
| **Etkilenen Çapraz Ref.** | Bölüm 78A.4 (S_Volume/Inst), 78A.8 (CEZP), EK-G.3 |
| **Sistem Kararlarına Etki** | crowding_score katkısı artık EK-F'ten okunabilir. Kod senkronizasyonu (hardcoded → config okuma) sonraki görevde yapılacaktır. |

### RC-23: EK-F liquidity_confidence EOD Davranışı Netleştirme

| Alan | Detay |
|---|---|
| **Eski Bölüm** | EK-F `asymmetric_tpsl.liquidity_confidence_default` |
| **Eski Hüküm** | `liquidity_confidence_default: "INFERRED"` (yalnızca) |
| **Yeni Bölüm** | EK-F — REV-C |
| **Yeni Hüküm** | `liquidity_confidence_default: "INFERRED"` + `liquidity_confidence_eod_no_intraday: "UNKNOWN"` + `liquidity_confidence_with_l2l3: "L2L3"` (pasif) |
| **Gerekçe** | V8-21: EOD modunda gün içü veri yoksa `INFERRED` yerine `UNKNOWN` olmalı (Bölüm 79B.4 ve 80A.1 ile senkron). Spec netleştirilmiştir. |
| **Etkilenen Çapraz Ref.** | 76.11.7.1, 79B.4, 80A.1 |
| **Sistem Kararlarına Etki** | EOD modunda liquidity_confidence_level artık `UNKNOWN` olarak tanımlanır. Kod düzeltmesi kapsam dışı. |

### RC-24: LIVE_EXECUTION_ALLOWED Kilit Çelişki Giderme

| Alan | Detay |
|---|---|
| **Eski Bölüm** | 76.11.0 L3761–3764 |
| **Eski Hüküm** | "STATİK KİLİT — Paper Gate + Komite onayı olmadan açılamaz" + "yalnızca PaperTradingGate.can_unlock_live() tüm koşulları sağladığında ve risk komitesi manuel onayıyla açılabilir" |
| **Yeni Bölüm** | 76.11.0 — REV-C Kanonik Kilit Kuralı |
| **Yeni Hüküm** | Kilit statik konfigürasyon sabitidir. `PaperTradingGate.can_unlock_live()` yalnızca öneri üretir; kilidi doğrudan açmaz. Kilit açılması için: (1) Gate önerisi, (2) RBAC imzalı komite onayı, (3) resmi config değişikliği gerekir. |
| **Gerekçe** | V8-03: "statik kilit" ile "Gate açabilir" ifadeleri çelişiyordu. Gate'in öneri mi yoksa açma yetkisi mi olduğu belirsizdi. |
| **Etkilenen Çapraz Ref.** | 76.12 (İlke 2), 85.1 (PaperTradingGate), EK-G.4b |
| **Sistem Kararlarına Etki** | LIVE_EXECUTION_ALLOWED açma süreci netleşir. Güvenlik artırılır: hiçbir runtime gate tek başına kilidi açamaz. |

### RC-25: Bölüm 77 Adım 13 PYRAMID_CANDIDATE Notu

| Alan | Detay |
|---|---|
| **Eski Bölüm** | 77 Adım 13 Karar Etiket Matrisi |
| **Eski Hüküm** | PYRAMID_CANDIDATE tanımsız (kodda var, spec'te yok) |
| **Yeni Bölüm** | 77 Adım 13 — REV-C |
| **Yeni Hüküm** | PYRAMID_CANDIDATE tanımsız olarak işaretlendi; piramit kurma (pyramiding) Faz 2'de ertelenmiş özellik. Prototip koddaki kullanım BUY_CANDIDATE olarak ele alınmalıdır. |
| **Gerekçe** | V8-29: EK-G.4c prototip kodu PYRAMID_CANDIDATE döndürüyor ama spec'te tanımsız. Pyramiding özelliği tanımlı değil (Faz 2 DEFER listesinde). |
| **Etkilenen Çapraz Ref.** | 76.11.0 (DEFER listesi), EK-G.4c |
| **Sistem Kararlarına Etki** | PYRAMID_CANDIDATE etiketi aktif karar etiketi olarak kullanılmaz. Kod senkronizasyonu sonraki görevde. |

### RC-26: 84.4 KRİTİK 2 REV-C Tam Uygulama Notu

| Alan | Detay |
|---|---|
| **Eski Bölüm** | 84.4 Çözülen Çelişkiler madde 12 |
| **Eski Hüküm** | TP_offset/Target_effective tutarsızlığı çözümü (kısmi) |
| **Yeni Bölüm** | 84.4 madde 12 — REV-C |
| **Yeni Hüküm** + REV-C tam uygulama notu: 79.2 mükerrer formül kaldırıldı, tüm referanslarda kanonik formül kullanılıyor |
| **Gerekçe** | RC-04 ve RC-11 ile tam uygulandığını belgeleme. |
| **Etkilenen Çapraz Ref.** | 79.2, 76.11.7.1 |
| **Sistem Kararlarına Etki** | Dokümantasyon tutarlılığı. |

### RC-27–RC-30: Sürüm Kimliği ve Başlık Güncellemeleri

| # | Alan | Eski | Yeni |
|---|---|---|---|
| RC-27 | KISIM VI başlık | `v6.2.1 NİHAİ TEKNİK ŞARTNAME` | `v6.2.1-REV-C NİHAİ TEKNİK ŞARTNAME` + REV-C notu |
| RC-28 | EK-F başlık | `thresholds.yaml v6.2.1-REV-B` | `thresholds.yaml v6.2.1-REV-C` + değişiklik notu |
| RC-29 | EK-G başlık | `TAM PYTHON UYGULAMA MODÜLLERİ` | `TAM PYTHON PROTOTİP MODÜLLERİ` + statü netleştirme |
| RC-30 | EK-H başlık + içerik | `v6.2.1-REV-B DOKÜMAN GÜNCELLEME HARİTASI` | `v6.2.1-REV-C DOKÜMAN GÜNCELLEME HARİTASI` + REV-C değişiklik tablosu (30 madde) |

---

## 2. KORUNAN KURALLAR (DEĞİŞTİRİLMEMİŞ)

Aşağıdaki kritik kurallar REV-C'de aynen korunmuştur:

- AL Motoru (Bölüm 77, 14 adım) — dokunulmadı
- Kill Switch durum makinesi (Bölüm 80, 5 durum) — dokunulmadı
- Kanonik ağırlık seti W-2026-11-B (Bölüm 78.1) — dokunulmadı
- SAT ağırlık seti SAT-W-2026-12-A (0.28/0.24/0.22/0.16/0.10) — dokunulmadı
- 6 piyasa rejimi M/α değerleri (Bölüm 76.11.1, EK-F regime_params) — dokunulmadı
- PHASE_1_CORE_ONLY: true, LIVE_EXECUTION_ALLOWED: false — dokunulmadı
- Cooldown değerleri (TRIM_25=1, TRIM_50=5, TRIM_75=5, EXIT=10 iş günü) — dokunulmadı (yalnızca çelişkili referanslar düzeltilmiştir)
- Profit Floor R-bazlı kademeli eşikler (R_GAIN_BREAKEVEN_TRIGGER=1.0, R_GAIN_FLOOR_TRIGGER=2.0) — dokunulmadı
- Chandelier Exit formülü ve ATR periyotları — dokunulmadı
- 3 Fazlı Geçiş Kapıları (Faz 1/2/3) — dokunulmadı
- PaperTradingGate 6 koşul — dokunulmadı
- Walk-forward ablation (81A) — dokunulmadı

---

## 3. REV-B'DEN REV-C'YE ÖZET FARK

| Kategori | Sayı |
|---|---|
| Düzeltilen çelişki | 12 (Bölüm 7'nin 12 maddesinin tamamı) |
| Düzeltilen V8 bulgusu (spec kısmı) | 17 |
| Kısmen düzeltilen V8 bulgusu | 4 (V8-15, V8-18, V8-21, V8-29) |
| Korunan doğru kural | Tüm AL Motoru, Kill Switch, ağırlıklar, rejim parametreleri, güvenlik kilitleri |
| Eklenen yeni parametre | 1 (`crowding_contribution_multiplier`) |
| Eklenen yeni statü | 1 (`SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED`) |
| Eklenen yeni açıklama/not | ~15 (REV-C notları, karar bekleyen işaretler, çapraz referanslar) |
| Kaldırılan formül/hüküm | 1 (79.2 mükerrer eski Effective_RR_Net formülü) |
| Üstü çizilen (yürürlükten kaldırılan) | 1 (`PROFIT_FLOOR_ALPHA_MAX = 0.95`) |
| Dosya boyutu değişikliği | 8.770 → 8.950 satır (+180 satır; REV-C notları ve EK-H REV-C tablosu) |

---
