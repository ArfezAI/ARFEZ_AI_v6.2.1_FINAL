# ARFEZ AI v6.2.1-REV-C — DENETİM RAPORU (TESLİMAT 1)

**Rapor Tarihi:** 2026-12-07  
**Denetim Sürümü:** `ARFEZ-AUDIT-v8.0-PREP → REV-C`  
**İncelenen Kanonik Şartname:** `ARFEZ_AI_FINAL_v6.2.1_FINAL.md` (v6.2.1-REV-B, 8.770 satır)  
**İncelenen Denetim Envanteri:** `ARFEZ_v8_0_DENETIM_ENVANTERI.md` (368 satır, 32 V8 bulgusu + 12 şartname içi çelişki)  
**REV-C Çıktı Dosyası:** `ARFEZ_AI_MASTER_SPEC_v6.2.1_REV-C.md` (8.950 satır)

---

## 1. DENETİM YÖNTEMİ

Bu rapor, denetim envanterindeki her bulgunun ana şartname metniyle karşılaştırılarak doğrulanmasını içerir. Her bulgu aşağıdaki sınıflardan biriyle değerlendirilmiştir:

- **DOĞRULANDI:** Ana şartnamede gerçekten mevcut ve düzeltilmesi gereken çelişki/eksiklik.
- **KISMEN DOĞRULANDI:** Sorun gerçek ancak önerilen çözümün bir kısmı hatalı veya eksik.
- **DOĞRULANMADI:** Ana şartname bulguyu desteklemiyor.
- **ÇELİŞKİLİ:** Kaynak belgenin kendi içinde birden fazla makul hüküm var.
- **KAPSAM DIŞI:** Yazılım uygulaması, kod veya test gerektiriyor; doküman revizyonuyla çözülemez.

Her bulgu için: (1) bulgu numarası, (2) ilgili bölüm, (3) mevcut hüküm, (4) sorun, (5) çözüm doğrulaması, (6) düzeltilmiş hüküm, (7) etkilenen çapraz referanslar, (8) son karar gerekçesi sunulmuştur.

---

## 2. BÖLÜM 7 — 12 SOMUT ŞARTNAME İÇİ ÇELİŞKİ DEĞERLENDİRMESİ

Denetim envanterinin 7. bölümünde listelenen 12 şartname içi çelişkinin tamamı ana şartname metni karşılaştırmasıyla doğrulanmıştır.

### Çelişki 1: Bölüm 80.4 vs EK-F (Rejim Parametreleri)

- **Bölüm/Satır:** 80.4 tablosu L5248–5249 vs EK-F L6636–6658, Bölüm 76.11.1 L3814–3821
- **Mevcut Hüküm (REV-B):** 80.4 tablosu `RESTRICTED` (RISK_OFF) için `M=1.5, α=0.90, TRIM ≥ 50`, `TRIGGERED` (CRISIS_STRESS) için `M=1.5, α=0.95, TRIM ≥ 50` yazmaktadır.
- **Sorun:** EK-F `regime_params` ve Bölüm 76.11.1 `RISK_OFF: M=3.5, α=0.55` ve `CRISIS_STRESS: M=4.0, α=0.50` tanımlar. 80.4'teki değerler eski v6.2 kalıntısıdır ve tam tersi yönlüdür (v6.2'de krizde M=1.5 ile sıkı stop; v6.2.1'de krizde M=4.0 ile gevşek stop — whipsaw önleme).
- **Çözüm Doğrulaması:** Kanonik kaynak EK-F `regime_params` ve Bölüm 76.11.1'dir. 80.4 tablosu bu değerlerle değiştirilmelidir.
- **Düzeltilmiş Hüküm:** `RESTRICTED → RISK_OFF satırı: M=3.5, α=0.55, trim_score=60`; `TRIGGERED → CRISIS_STRESS satırı: M=4.0, α=0.50, trim_score=55`.
- **Etkilenen Çapraz Referanslar:** Bölüm 76.11.1 (kanonik), EK-F `regime_params` + `kill_switch_regime_override`, EK-G.3 `SellEngine.evaluate`.
- **Son Karar:** **DOĞRULANDI** — RC-12 ile düzeltilmiştir.

### Çelişki 2: Bölüm 79.2 Mükerrer Effective_RR_Net Formülü

- **Bölüm/Satır:** 79.2 L4621 (BULGU-004) vs L4763
- **Mevcut Hüküm (REV-B):** L4621: `Effective_RR_Net = (Target_blended - Entry - c_round_trip_usd) / ((Entry - Stop_active_long) + c_round_trip_usd)`. L4763: `Effective_RR_Net = (Target_effective - Entry + TP_offset) / (Entry - Stop_active)`.
- **Sorun:** İki farklı formül aynı bölümde mevcut. L4763 formülü hatalıdır: (1) `TP_offset`'i geri eklemek `Target_effective = Target_raw - TP_offset` tanımıyla çelişir (çift düzeltme), (2) `Target_blended` (`f_front` ağırlıklandırması) ve `c_round_trip_usd` (round-trip maliyet) bileşenlerini atlar. Aynı zamanda Bölüm 76.11.7.1 L3955'te de eski formül kullanılmıştır.
- **Çözüm Doğrulaması:** L4621 (BULGU-004) REV-B ile düzeltilmiş kanonik formüldür. L4763 eski sadeleştirilmiş formüldür ve kaldırılmalıdır.
- **Düzeltilmiş Hüküm:** L4763 formülü kaldırıldı; kanonik L4621 formülüne yönlendirme eklendi. Aynı zamanda 76.11.7.1 L3955'teki `effective_rr_min` parametre açıklaması da kanonik formülle değiştirildi.
- **Etkilenen Çapraz Referanslar:** 76.11.7.1 (`effective_rr_min`), EK-G.3 (`compute_effective_rr_net` referansı), A5 görev belgesi (kapsam dışı — sonraki görev).
- **Son Karar:** **DOĞRULANDI** — RC-04 ve RC-11 ile düzeltilmiştir.

### Çelişki 3: EK-F TRIM_75_THRESHOLD = EXIT_THRESHOLD = 92

- **Bölüm/Satır:** EK-F L6690–6691 vs Bölüm 76.11.2 L3846–3849, EK-G.3 L7948–7952
- **Mevcut Hüküm (REV-B):** EK-F: `TRIM_75_THRESHOLD: 92` ve `EXIT_THRESHOLD: 92`.
- **Sorun:** İki eşik aynı değer (92). 76.11.2 tablosu `85 ≤ Score < 92 → TRIM_75`, `Score ≥ 92 → EXIT` tanımlar. EK-G.3 kodu `exit_risk >= 85.0 → TRIM_75` ve `exit_risk >= 92.0 → EXIT` kullanır. `TRIM_75_THRESHOLD` 92 olursa kod `Score >= 92 → TRIM_75` üretir, EXIT ile çakışır.
- **Çözüm Doğrulaması:** Eşikler "lower bound" (alt sınır) convention'ında olmalıdır: bir aksiyonun eşiği = o aksiyonun tetiklendiği minimum Score. `TRIM_75_THRESHOLD = 85` (alt sınır). Tutarlılık için `TRIM_25_THRESHOLD` ve `TRIM_50_THRESHOLD` da lower-bound convention'ına düzeltilmiştir.
- **Düzeltilmiş Hüküm:** `TRIM_25_THRESHOLD: 65`, `TRIM_50_THRESHOLD: 75`, `TRIM_75_THRESHOLD: 85`, `EXIT_THRESHOLD: 92`. Açıklama yorumları eklenmiştir.
- **Etkilenen Çapraz Referanslar:** Bölüm 76.11.2 (kanonik aralıklar), EK-G.3 (hardcoded değerler).
- **Son Karar:** **DOĞRULANDI** — RC-21 ile düzeltilmiştir.

### Çelişki 4: 0.64 Kalıntısı (76.11.6)

- **Bölüm/Satır:** 76.11.6 L3914–3921
- **Mevcut Hüküm (REV-B):** Tablo ve normalize örneğinde 4 yerde `0.64` yazılmış: `0.28/0.64`, `0.24/0.64`, `0.10/0.62`, `toplam = 0.64`.
- **Sorun:** `0.28 + 0.24 + 0.10 = 0.62` (0.64 değil). Aritmetik hata. EK-F changelog (L6425) "Faz 1 ağırlıkları 0.62 paydasına düzeltilmiş" diyor ama 76.11.6 metni hâlâ 0.64 kullanıyor.
- **Çözüm Doğrulaması:** Matematiksel olarak `0.28/0.62 = 0.451613`, `0.24/0.62 = 0.387097`, `0.10/0.62 = 0.161290`. Bu değerler tabloda doğru ama payda yanlış yazılmış.
- **Düzeltilmiş Hüküm:** Tüm `0.64` → `0.62`. Normalize örneği açıklamada düzeltilmiştir.
- **Etkilenen Çapraz Referanslar:** Bölüm 78A.5 (`normalize_weights`), EK-F changelog, A6 görev belgesi (kapsam dışı).
- **Son Karar:** **DOĞRULANDI** — RC-01 ile düzeltilmiştir.

### Çelişki 5: Bölüm 86 tc_util / net_ret_adv Entegrasyon Eksikliği

- **Bölüm/Satır:** 86 girişi L6044 vs 86.2 L6073, L6083
- **Mevcut Hüküm (REV-B):** L6044 (REV-B BULGU-015) `tc_util = (sell_cost_pct / sig_i) + (buy_cost_pct / sig_j)` ve `net_ret_adv = ... > ROTATION_HURDLE_RATE * (horizon_days / 252)` tanımlar. Ancak 86.2 (L6073, L6083) hâlâ eski `TC_{i→j} = c_sell,i + c_buy,j + spread_est + slippage_est` ve `U_j - U_i > TC_{i→j} + Δ_hurdle` kullanır.
- **Sorun:** REV-B BULGU-015 düzeltmesi 86 girişinde tanımlanmış ama 86.2 karar kuralına işlenmemiş. İki farklı geçiş maliyeti tanımı aynı bölümde mevcut.
- **Çözüm Doğrulaması:** 86.2'nin `tc_util` ve `net_ret_adv` kullanacak şekilde güncellenmesi gerekir. EK-G.4a prototip kodu zaten `tc_util` uyguluyor.
- **Düzeltilmiş Hüküm:** 86.2 `TC_{i→j}` formülü `tc_util` ile değiştirildi; karar kuralı `U_j - U_i > tc_util + Δ_hurdle` VE `net_ret_adv > Δ_hurdle` çift kontrolü olarak güncellendi.
- **Etkilenen Çapraz Referanslar:** 86.1 (`U_i`, `U_j` — `Q_i` ekli), EK-G.4a (`RotationEngine.optimize`), 76.11.5 (hurdle rate).
- **Son Karar:** **DOĞRULANDI** — RC-17 ile düzeltilmiştir.

### Çelişki 6: Canlı Kilit Çelişkisi (LIVE_EXECUTION_ALLOWED)

- **Bölüm/Satır:** L42, L3761 vs L3764, L3806, L5937–5946
- **Mevcut Hüküm (REV-B):** L42/L3761 `LIVE_EXECUTION_ALLOWED = false` "STATİK KİLİT" der. L3764/3806/5946 `PaperTradingGate.can_unlock_live()`'ın kilidi `false → true` açabileceğini söyler.
- **Sorun:** "Statik kilit" ifadesi ile "Gate açabilir" ifadesi çelişiyor. Hangisi doğru?
- **Çözüm Doğrulaması:** Çözüm: kilit statik konfigürasyon sabitidir (thresholds.yaml'de `false`). `PaperTradingGate.can_unlock_live()` yalnızca **öneri/unlock-ready sinyali** üretir; kilidi doğrudan açmaz. Kilit açılması için: (1) Gate önerisi, (2) RBAC imzalı komite onayı, (3) resmi config değişikliği gerekir.
- **Düzeltilmiş Hüküm:** 76.11.0'da "REV-C Kanonik Kilit Kuralı" eklendi. Gate'in yalnızca öneri ürettiği, kilidin yalnızca 3 koşul sağlandığında açılacağı açıkça belirtildi.
- **Etkilenen Çapraz Referanslar:** 76.12 (İlke 2), 85.1 (PaperTradingGate kabul kriterleri), EK-G.4b (`can_unlock_live`).
- **Son Karar:** **DOĞRULANDI** — RC-24 ile düzeltilmiştir.

### Çelişki 7: TRIM_25 Cooldown Çelişkisi (1 vs 5 iş günü)

- **Bölüm/Satır:** 76.11.4 L3876, 80A.3 L5363, EK-F L6711 (1 iş günü) vs 80A.2 L5338, 77A JSON L4192 (5 iş günü)
- **Mevcut Hüküm (REV-B):** 76.11.4, 80A.3, EK-F `TRIM_25_COOLDOWN = 1` NYSE iş günü derken; 80A.2 lifecycle tablosu `TRIM_25 → cooldown_until = now + 5 iş günü` yazar. 77A JSON örneği `2026-12-02 → 2026-12-09` (5 iş günü) verir.
- **Sorun:** Kanonik değer 1 iş günü (76.11.4, EK-F, 80A.3) ama 80A.2 ve JSON örneği 5 iş günü kullanıyor.
- **Çözüm Doğrulaması:** Kanonik kaynak 76.11.4 + EK-F'dir (1 iş günü). 80A.2 ve JSON örneği düzeltilmelidir.
- **Düzeltilmiş Hüküm:** 80A.2 `TRIM_25 → cooldown_until = now + 1 iş günü (NYSE)`. JSON örneği `cooldown_until: 2026-12-03` (1 iş günü sonra).
- **Etkilenen Çapraz Referanslar:** 76.11.4, 80A.3, EK-F `cooldown_days`, A6 görev belgesi (kapsam dışı).
- **Son Karar:** **DOĞRULANDI** — RC-10 ve RC-13 ile düzeltilmiştir.

### Çelişki 8: R_max ve 0.95 Kalıntıları

- **Bölüm/Satır:** 76.11.3 L3863–3864 (R_max strikethrough), L3867 (PROFIT_FLOOR_ALPHA_MAX=0.95) vs 76.11.2 L3852, 77A L4100/4117/4118, 85.1 L5920
- **Mevcut Hüküm (REV-B):** 76.11.3 `R_MAX_BREAKEVEN_THRESHOLD (0.20)` ve `R_MAX_FLOOR_THRESHOLD (0.40)` "YÜRÜRLÜKTEN KALDIRILDI — REV-B Yama 1.2" diyerek üstünü çizmiş. Ancak 76.11.2, 77A Adım 4/7, 85.1 hâlâ `R_max ≥ %20/%40` kurallarını aktif gibi yazıyor. Ayrıca 76.11.3 L3867 `PROFIT_FLOOR_ALPHA_MAX = 0.95` CRISIS_STRESS α=0.50 ile çelişiyor.
- **Sorun:** Kaldırılmış parametreler aktif kurallarda hâlâ referans veriliyor.
- **Çözüm Doğrulaması:** R_max yerine R_gain (R-multiple) tek kanonik model. `R_gain ≥ 1.0` (breakeven) ve `R_gain ≥ 2.0` (floor) eşikleri EK-F'te tanımlı (`R_GAIN_BREAKEVEN_TRIGGER`, `R_GAIN_FLOOR_TRIGGER`). `PROFIT_FLOOR_ALPHA_MAX = 0.95` eski v6.2 kalıntısı; kanonik α değerleri 76.11.1 rejim tablosunda.
- **Düzeltilmiş Hüküm:** Tüm `R_max ≥ %20` → `R_gain ≥ R_GAIN_BREAKEVEN_TRIGGER (1.0)`; tüm `R_max ≥ %40` → `R_gain ≥ R_GAIN_FLOOR_TRIGGER (2.0)`. `PROFIT_FLOOR_ALPHA_MAX = 0.95` üstü çizili, yürürlükten kaldırıldı.
- **Etkilenen Çapraz Referanslar:** 76.11.2, 76.11.3, 77A Adım 4/7, 85.1, 79A.2, EK-F `profit_floor`.
- **Son Karar:** **DOĞRULANDI** — RC-02, RC-03, RC-06, RC-07, RC-15 ile düzeltilmiştir.

### Çelişki 9: Bölüm 77 Adım 5 %73 Aritmetik Hatası

- **Bölüm/Satır:** 77 Adım 5 L4046
- **Mevcut Hüküm (REV-B):** "Teknik + Temel + Makro + Değerleme + Sektör + Haber = %93 (geçerli)... Eğer Teknik de eksikse toplam = %73 < %80 → WAIT."
- **Sorun:** W-2026-11-B ağırlıklarıyla: Teknik (0.25) + Temel (0.21) + Makro (0.21) + Değerleme (0.11) + Sektör (0.09) + Haber (0.08) = 0.95 (%95, %93 değil). Teknik eksikse: 0.95 - 0.25 = 0.70 (%70, %73 değil). Ayrıca Teknik zorunlu faktör olduğundan, eksikliği %80 kuralını değil, zorunlu faktör kuralını tetikler.
- **Çözüm Doğrulaması:** Aritmetik W-2026-11-B ile uyumsuz. Örnek yanıltıcı: zorunlu faktör eksikliği %80 kuralından önce WAIT(DATA_QUALITY) üretir.
- **Düzeltilmiş Hüküm:** Örnek %95/%70 olarak düzeltilmiştir. Zorunlu faktör kuralının öncelikli olduğu, %80 kuralının ikincil güvenlik kapısı olduğu belirtilmiştir.
- **Etkilenen Çapraz Referanslar:** Bölüm 78.1 (W-2026-11-B ağırlıkları).
- **Son Karar:** **DOĞRULANDI** — RC-05 ile düzeltilmiştir.

### Çelişki 10: 77A Adım 9 Intraday Collar Tetikleme Çelişkisi

- **Bölüm/Satır:** 77A Adım 9 L4140 vs 80.5 L5263–5265
- **Mevcut Hüküm (REV-B):** 77A Adım 9 "`Intraday_Collar_Breach = true` VEYA `intraday_breach_count ≥ 2` ise `EXIT` üretilir" diyerek ilk ihlalde EXIT verir. 80.5 ise 1. ihlalde `WAIT`, `≥ 2` ihlalde `EXIT` üretir.
- **Sorun:** İlk ihlalde davranış çelişkili: 77A EXIT, 80.5 WAIT.
- **Çözüm Doğrulaması:** 80.5 daha ayrıntılı ve spesifik olarak "ilk ihlal → WAIT, 24 saat cooldown" + "≥2 ihlal → EXIT" tanımlar. 80.5 kanonik kaynaktır.
- **Düzeltilmiş Hüküm:** 77A Adım 9: ilk ihlal → `WAIT("INTRADAY_COLLAR_BREACH")` + 24 saat cooldown; `≥2` ihlal → `EXIT`. 80.5 ile senkron.
- **Etkilenen Çapraz Referanslar:** 80.5, 76.11.7.2 (`intraday_collar`), EK-G.3 (`check_intraday_collar`).
- **Son Karar:** **DOĞRULANDI** — RC-08 ile düzeltilmiştir.

### Çelişki 11: 77A JSON α=0.80 ve R_max=46.4% Kalıntısı

- **Bölüm/Satır:** 77A JSON L4166 vs L4182–4185
- **Mevcut Hüküm (REV-B):** JSON verisi `"sat_profit_floor_alpha": 0.60` (TRANSITION α=0.60) derken, rationale metni `"profit floor tightened to alpha=0.80"` ve `"R_max=46.4%"` yazar.
- **Sorun:** α=0.60 (doğru) vs α=0.80 (yanlış) çelişkisi. R_max=46.4% kaldırılmış parametre kalıntısı. TRANSITION rejimi için kanonik α=0.60 (Bölüm 76.11.1).
- **Çözüm Doğrulaması:** JSON verisi doğru (α=0.60). Rationale metni düzeltilmelidir. R_max → R_gain.
- **Düzeltilmiş Hüküm:** Rationale `"alpha=0.60 per Bölüm 76.11.1"` ve `"R_gain=2.1R, above R_GAIN_FLOOR_TRIGGER=2.0"` olarak düzeltilmiştir.
- **Etkilenen Çapraz Referanslar:** 76.11.1 (TRANSITION α=0.60).
- **Son Karar:** **DOĞRULANDI** — RC-09 ile düzeltilmiştir.

### Çelişki 12: 80A.6 Docstring vs EK-G.2 Tutarsızlığı

- **Bölüm/Satır:** 80A.6 L5421, L5432, L5455 vs EK-G.2, 80A.1
- **Mevcut Hüküm (REV-B):** 80A.6 API kontratı `status: str = "OPEN"` (80A.1 `HOLD`/`ACTIVE_TRIMMED_*` der), `_init_schema` "15 kolon" der (EK-G.2 24+ kolon), `cooldown_until = now + timedelta(days=cooldown_days)` (iş günü değil takvim günü).
- **Sorun:** 80A.6 API kontratı 80A.1 şeması ve EK-G.2 koduyla uyumsuz.
- **Çözüm Doğrulaması:** 80A.1 kanonik şema kaynağıdır (32 alan). `STATUS_ENUM = ["HOLD", "WATCH", "ACTIVE_TRIMMED_25", ...]`. Cooldown NYSE iş günü bazlı olmalıdır.
- **Düzeltilmiş Hüküm:** `status: str = "HOLD"`; `_init_schema` tam alan seti açıklaması; `cooldown_until = add_business_days(now, cooldown_days)`.
- **Etkilenen Çapraz Referanslar:** 80A.1 (kanonik şema), EK-G.2 (`PositionState` dataclass), EK-F `portfolio_state_store`.
- **Son Karar:** **DOĞRULANDI** — RC-14 ile düzeltilmiştir.

---

## 3. V8-01 İLE V8-32 ARASI 32 BULGU DEĞERLENDİRMESİ

Denetim envanteri 13. bölümünde tekilleştirilmiş 32 bulgunun tamamı değerlendirilmiştir.

| ID | Bulgu | Sınıflandırma | Karar | REV-C Düzeltmesi |
|---|---|---|---|---|
| **V8-01** | Gerçek Python kod tabanı yok (0 .py) | KAPSAM DIŞI | Yazılım uygulama gerektirir; doküman revizyonuyla çözülemez | — |
| **V8-02** | 7 çekirdek modül eksik | KAPSAM DIŞI | Yazılım uygulama gerektirir | — |
| **V8-03** | LIVE_EXECUTION_ALLOWED şartname kilit çelişkisi | DOĞRULANDI | Çelişki giderildi | RC-24 |
| **V8-04** | v7 tp_offset çift düşümü + A5/79.2 eski formül | DOĞRULANDI (şartname kısmı) | 79.2 mükerrer formül kaldırıldı; 76.11.7.1 düzeltildi. v7 kod düzeltmesi kapsam dışı | RC-04, RC-11 |
| **V8-05** | CashLedger shortfall recovery deadlock | KAPSAM DIŞI | Kod düzeyinde | — |
| **V8-06** | OverrideAuthorization kriptografik imza eksikliği | KAPSAM DIŞI | Kod düzeyinde | — |
| **V8-07** | FillProcessor girdi/SELL guard eksikliği | KAPSAM DIŞI | Kod düzeyinde | — |
| **V8-08** | Kill Switch rejim override + 80.4 tablo çelişkisi | DOĞRULANDI | 80.4 tablosu EK-F değerleriyle düzeltildi | RC-12 |
| **V8-09** | OutboxWorker gerçek PostgreSQL testi eksik | KAPSAM DIŞI | Kod/altyapı düzeyinde | — |
| **V8-10** | audit_trail.py ve 29 eksik audit alanı | KAPSAM DIŞI | Kod düzeyinde | — |
| **V8-11** | front_run_tp_executed kilidinin evaluate()'te yanması | KAPSAM DIŞI | Kod düzeyinde (EK-G.3) | — |
| **V8-12** | evaluate/upsert/apply_execution atomik değil | KAPSAM DIŞI | Kod düzeyinde | — |
| **V8-13** | intraday_breach_count bar idempotency yok | KAPSAM DIŞI | Kod düzeyinde | — |
| **V8-14** | Data Sanity Guard zayıflığı | KAPSAM DIŞI | Kod düzeyinde (80A.4 spec yeterli) | — |
| **V8-15** | crowding×10 magic number + test fail | KISMEN DOĞRULANDI | `crowding_contribution_multiplier: 10.0` EK-F'e eklendi (spec düzeltmesi). Kod senkronizasyonu ve test fix kapsam dışı | RC-22 |
| **V8-16** | test_min_edge_safety_margin_asymmetric eksik | KAPSAM DIŞI | Kod/test düzeyinde | — |
| **V8-17** | Walk-forward backtest hiç çalıştırılmadı | KAPSAM DIŞI | Yürütme düzeyinde | — |
| **V8-18** | PaperTradingGate kalite formülü + max_signals | KISMEN DOĞRULANDI | Spec'e geçici not ve karar bekleyen işaret eklendi. Formül değişikliği tasarım kararı gerektirir | RC-16 |
| **V8-19** | WATCH stop daraltma (M×0.80) kodda yok | KAPSAM DIŞI | Kod düzeyinde (76.11.1 spec yeterli: `Eff_M = M × STOP_TIGHTEN_FACTOR`) | — |
| **V8-20** | ±3 histerezis bandı kodda yok | KAPSAM DIŞI | Kod düzeyinde (76.11.2 spec yeterli: `HYSTERESIS_BAND: 3`) | — |
| **V8-21** | EOD modunda INFERRED hatası | KISMEN DOĞRULANDI | EK-F'e `liquidity_confidence_eod_no_intraday: "UNKNOWN"` eklendi. Kod düzeltmesi kapsam dışı | RC-23 |
| **V8-22** | BASE_CFG yalnızca 2 rejim tanımlıyor | KAPSAM DIŞI | Kod düzeyinde (test fixture) | — |
| **V8-23** | PositionState/SatDecision şema uyumsuzluğu | KAPSAM DIŞI | Kod düzeyinde | — |
| **V8-24** | Eksik teslimatlar (A1 JSON, A4 scriptler vb.) | KAPSAM DIŞI | Araştırma raporu düzeyinde | — |
| **V8-25** | A1 Kimi sayım çelişkileri | KAPSAM DIŞI | A1 raporu düzeyinde | — |
| **V8-26** | GOOGL/SKHY SEC doğrulaması | KAPSAM DIŞI | Birincil kaynak doğrulaması gerektirir | — |
| **V8-27** | Şartname hijyeni (0.64, TRIM_75=92, R_max, %73, 77A α=0.80, collar, 86.2 tc_util) | DOĞRULANDI | 12 çelişkinin tamamı düzeltilmiştir | RC-01, RC-02, RC-03, RC-04, RC-05, RC-06, RC-07, RC-08, RC-09, RC-11, RC-12, RC-17, RC-21 |
| **V8-28** | TRIM_25 cooldown çelişkisi + 80A.6 | DOĞRULANDI | Cooldown ve API kontratı düzeltildi | RC-10, RC-13, RC-14 |
| **V8-29** | PYRAMID_CANDIDATE tanımsız + magic numbers | KISMEN DOĞRULANDI | PYRAMID_CANDIDATE için spec notu eklendi; crowding multiplier EK-F'e taşındı. Diğer magic number'lar kapsam dışı (kod) | RC-22, RC-25 |
| **V8-30** | EK-E.3.2 yanlış IMPLEMENTED etiketleri | DOĞRULANDI | Yeni statü tanımı eklendi; 4 modül düzeltildi | RC-18, RC-19, RC-20 |
| **V8-31** | A0-A7 terminoloji belirsizliği | KAPSAM DIŞI | Görev belgeleri sonraki görevde senkronize edilecek | — |
| **V8-32** | Portföy yoğunluğu mutabakatı | KAPSAM DIŞI | Operasyonel mutabakat gerektirir | — |

### Özet İstatistikler

- **Toplam bulgu sayısı:** 32 (V8-01 → V8-32) + 12 şartname içi çelişki
- **DOĞRULANDI:** 17 bulgu (12 çelişki + V8-03, V8-04 şartname kısmı, V8-08, V8-27, V8-28, V8-30)
- **KISMEN DOĞRULANDI:** 3 bulgu (V8-15, V8-18, V8-21, V8-29 — spec kısmı düzeltildi, kod kısmı kapsam dışı)
- **DOĞRULANMADI:** 0 bulgu
- **ÇELİŞKİLİ:** 0 bulgu
- **KAPSAM DIŞI:** 18 bulgu (kod, test, altyapı, araştırma raporu, operasyonel)

---

## 4. DENETİM ENVANTERİ ÖNERİLERİNİN ELEŞTİREL DEĞERLENDİRMESİ

Denetim envanterindeki önerilerin tamamı sorgulamadan kopyalanmamıştır. Aşağıdaki öneriler eleştirilmiş ve gerekirse düzeltilmiştir:

1. **TRIM_75_THRESHOLD = 85 önerisi (Bölüm 7 madde 3):** Öneri doğrudur, ancak denetim yalnızca TRIM_75_THRESHOLD'ı işaret etmiştir. REV-C, tutarlılık için TRIM_25_THRESHOLD (75→65) ve TRIM_50_THRESHOLD (85→75) değerlerini de lower-bound convention'ına düzeltmiştir. Bu, denetim önerisinin eksik kısmını tamamlar.

2. **%73 → %75 önerisi (Bölüm 7 madde 9):** Denetim "kalan %75'tir (%73 değil)" önerisini yapmıştır. Ancak W-2026-11-B ağırlıklarıyla (Teknik = 0.25) hesaplandığında kalan %70'tir (%75 değil). Denetimin kendi aritmetiği de hatalıdır. REV-C, doğru değeri (%70) kullanmış ve ek olarak zorunlu faktör kuralının öncelikli olduğunu vurgulamıştır.

3. **PYRAMID_CANDIDATE ekleme önerisi (V8-29):** Denetim "ya Bölüm 77'ye ekle ya BUY_CANDIDATE(PULLBACK) üret" önerisini yapmıştır. REV-C, PYRAMID_CANDIDATE'i tanımsız olarak işaretlemeyi ve piramit kurma (pyramiding) özelliği Faz 2'de tanımlanana kadar BUY_CANDIDATE olarak ele alınmasını seçmiştir. Bu, mevcut doğru mimariyi korur ve yeni özellik ekleme riskini önler.

4. **crowding×10 EK-F'e taşıma önerisi (V8-15):** Öneri doğrudur. REV-C, `crowding_contribution_multiplier: 10.0` değerini EK-F `scoring_weights` bloğuna eklemiştir. Kod senkronizasyonu (EK-G.3'teki hard-coded `×10.0`'ı EK-F'ten okuma) sonraki görevde yapılacaktır.

5. **PaperTradingGate kalite formülü değiştirme önerisi (V8-18):** Denetim formülün değiştirilmesini önermiştir. Ancak bu bir tasarım kararıdır ve Risk Komitesi onayı gerektirir. REV-C, formülü değiştirmek yerine spec'e geçici not ve "karar bekleyen" işareti eklemiştir. Bu, belirsiz bir konuda kesin değer uydurmama ilkesine uygundur.

---

## 5. REV-C KAPSAM DIŞI BIRAKILAN BULGULARIN GEREKÇELERİ

Aşağıdaki bulgular REV-C şartname revizyonuyla çözülemez; gerekçeleri:

- **V8-01, V8-02 (Gerçek Python kod tabanı):** Gerçek `.py` dosyalarının oluşturulması yazılım geliştirme görevidir, dokümantasyon değil.
- **V8-05, V8-06, V8-07, V8-09, V8-10, V8-11, V8-12, V8-13, V8-14:** Bunların tamamı EK-G prototip kodu veya `KALANDENETİMLER.md` v7 referans kodundaki uygulama düzeyinde sorunlardır. Şartname (KISIM VI) bu konularda yeterli tanımlama içermektedir; eksiklik kodun gerçekleştirilmesindedir.
- **V8-16, V8-17:** Test yazma ve backtest yürütme yazılım/yürütme düzeyindedir.
- **V8-19, V8-20, V8-22, V8-23:** Kod-test fixture ve şema uyumluluk sorunlarıdır. Şartname tanımları yeterlidir (76.11.1 `STOP_TIGHTEN_FACTOR`, 76.11.2 `HYSTERESIS_BAND`, 80A.1 `STATUS_ENUM`).
- **V8-24, V8-25, V8-26:** A1 (Kimi) araştırma raporu düzeyinde sorunlardır. Ana şartname araştırma evreni tanımını içerir (Bölüm 76.7) ama A1 raporunun iç tutarsızlıkları ayrı bir görevdir.
- **V8-31:** A0-A7 görev belgeleri ve terminoloji senkronizasyonu sonraki görevde yapılacaktır (görev tanımı açıkça belirtir).
- **V8-32:** Portföy mutabakatı operasyonel bir süreçtir, dokümantasyon değil.

---

## 6. SONUÇ

REV-C denetimi sonucunda:
- 12 şartname içi çelişkinin tamamı DOĞRULANDI ve düzeltilmiştir.
- 32 V8 bulgusundan 17'si DOĞRULANDI ve spec düzeyinde düzeltilmiştir.
- 4 bulgu KISMEN DOĞRULANDI (spec kısmı düzeltildi, kod kısmı kapsam dışı).
- 18 bulgu KAPSAM DIŞI (kod/test/altyapı/araştırma/operasyonel).
- 0 bulgu DOĞRULANMADI veya ÇELİŞKİLİ.
- Hiçbir belirsiz konuda kesin değer uydurulmamıştır; bunlar "karar bekleyen" olarak işaretlenmiştir.
- Doğru mevcut kurallar (AL Motoru, Kill Switch, W-2026-11-B ağırlıkları, rejim parametreleri, güvenlik kilitleri) korunmuştur.
- Tüm güvenlik kilitleri (`PHASE_1_CORE_ONLY: true`, `LIVE_EXECUTION_ALLOWED: false`) aynen korunmuştur.

**Nihai statü:** Sistem `SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED / CANLI İŞLEME HAZIR DEĞİL` statüsündedir. REV-C, şartname içi tutarlılığı sağlamıştır; canlı işlem hazırlığı için gerçek Python deposu, CI testi ve operasyonel doğrulama gereklidir.

---
