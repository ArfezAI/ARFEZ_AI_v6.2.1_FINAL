# ARFEZ AI v6.2.1-REV-C — AÇIK KONULAR VE KARAR BEKLEYENLER (TESLİMAT 4)

**Tarih:** 2026-12-07  
**Durum:** REV-C şartname revizyonu tamamlanmıştır, ancak aşağıdaki konular yeterli kanıt veya tasarım kararı olmadığı için kesinleştirilememiştir.

---

## 1. KARAR BEKLEYEN ŞARTNAME KONULARI

Aşağıdaki konularda REV-C'de geçici notlar veya "karar bekleyen" işaretler eklenmiştir; ancak kesin değer/solución Risk Komitesi veya proje sahibi kararı gerektirmektedir.

### AÇIK-01: PaperTradingGate Kalite Formülü (`1 − Exit_Risk_Score/200`)

- **Bölüm:** 85.1 L5942, EK-G.4c L8237
- **Mevcut Durum:** Kalite = `clip(1 − Exit_Risk_Score/200, 0, 1)`. `avg_quality ≥ 0.70` koşulu.
- **Sorun:** `Exit_Risk_Score ≥ 65` (TRIM_25 bölgesi) için kalite = 1 − 65/200 = 0.675 < 0.70. Meşru TRIM/EXIT sinyalleri kalite kapısında cezalandırılır. Eğer ortalamada yüksek-risk sinyalleri çoğunuktaysa `avg_quality < 0.70` olabilir ve `LIVE_EXECUTION_ALLOWED` açılamaz.
- **Karar Gereken:** 
  1. Formül değiştirilmeli mi? (Öneri: `clip(1 − (Exit_Risk_Score − 50)/150, 0, 1)` — Score=50 → 1.0, Score=100 → 0.667)
  2. Yoksa `avg_quality ≥ 0.70` yalnızca HOLD/WATCH (Score < 65) sinyaller için mi hesaplanmalı?
  3. Yoksa formül korunup `avg_quality` eşiği düşürülmeli mi?
- **Gerekli:** Risk Komitesi tasarım kararı + kalibrasyon verisi.
- **REV-C Geçici Çözüm:** Formül korunmuştur; spec'e geçici not eklenmiştir. `avg_quality` tüm kayıtlı sinyallerin ortalaması üzerinden hesaplanır (tek yüksek-risk sinyali ortalamayı eşik altına düşürmez).

### AÇIK-02: PaperTradingGate `max_signals = 100` Üst Sınırı Davranışı

- **Bölüm:** 85.1, EK-G.4b
- **Mevcut Durum:** `record_signal` metodunda `max_signals=100` sınırı. 101. sinyalde kalıcı `False` döndürdüğü bildirilmiştir (V8-18).
- **Sorun:** 100 sinyalden sonra sistem yeni sinyalleri kaydetmezse, `avg_quality` güncelliğini yitirir. Uzun süreli paper trading'de ilk 100 sinyalin kalitesi sonraki sinyalleri temsil etmeyebilir.
- **Karar Gereken:**
  1. `max_signals = 100` sert hata mı (101. sinyalde False), yoksa rolling window (son 100 sinyal) mü?
  2. Rolling window seçilirse pencere boyutu 100 yerine 75 (PAPER_TARGET_SIGNALS) olmalı mı?
- **Gerekli:** Risk Komitesi kararı + EK-G.4b kod düzeltmesi (kapsam dışı).
- **REV-C Geçici Çözüm:** Rolling window önerisi spec'e not olarak eklenmiştir; kod değişikliği sonraki görevde.

### AÇIK-03: `crowding_contribution_multiplier` Kod Senkronizasyonu

- **Bölüm:** EK-F `scoring_weights` (RC-22 ile eklendi), EK-G.3 L7576
- **Mevcut Durum:** REV-C ile `crowding_contribution_multiplier: 10.0` EK-F'e eklenmiştir. Ancak EK-G.3 prototip kodu hâlâ hard-coded `crowding_score * 10.0` kullanmaktadır.
- **Sorun:** Spec ile kod arasında senkronizasyon eksik. Kod EK-F'ten okumalı.
- **Karar Gereken:** 
  1. Kod EK-F'ten `crowding_contribution_multiplier` okuyacak şekilde güncellenmeli (kapsam dışı — kod değişikliği).
  2. Multiplier değeri 10.0 korunmalı mı, yoksa kalibrasyonla farklı bir değer mi? (Şu an 10.0 kanonik değer.)
- **Gerekli:** Kod değişikliği + test (sonraki görev).
- **REV-C Geçici Çözüm:** Spec'te 10.0 değeri tanımlı; kod senkronizasyonu not edilmiştir.

### AÇIK-04: `PYRAMID_CANDIDATE` Etiketinin Geleceği

- **Bölüm:** 77 Adım 13 (RC-25 ile not eklendi), EK-G.4c L8197
- **Mevcut Durum:** EK-G.4c prototip kodu bazı durumlarda `PYRAMID_CANDIDATE` döndürmektedir. Spec'te tanımsızdır.
- **Sorun:** Pyramiding (piramit kurma) özelliği tanımlı değildir; Faz 2 DEFER listesindedir ama `ENABLE_PYRAMIDING` feature flag tanımlanmamıştır.
- **Karar Gereken:**
  1. Pyramiting özelliği Faz 2'de tanımlanacak mı? (Evet → `ENABLE_PYRAMIDING: false` feature flag eklenmeli + Bölüm 77 Adım 13'e `PYRAMID_CANDIDATE` etiketi eklenmeli.)
  2. Yoksa pyramiding tamamen kaldırılacak mı? (Evet → EK-G.4c prototip koddan `PYRAMID_CANDIDATE` çıkarılmalı.)
- **Gerekli:** Tasarım kararı + spec/kod değişikliği.
- **REV-C Geçici Çözüm:** PYRAMID_CANDIDATE tanımsız olarak işaretlendi; prototip koddaki kullanım `BUY_CANDIDATE` olarak ele alınmalıdır.

### AÇIK-05: EOD Modunda `liquidity_confidence_level` Kod Uygulaması

- **Bölüm:** 76.11.7.1, EK-F (RC-23 ile netleştirildi), EK-G.3
- **Mevcut Durum:** REV-C ile EK-F'te `liquidity_confidence_eod_no_intraday: "UNKNOWN"` tanımlanmıştır. Ancak EK-G.3 prototip kodu hâlä EOD modunda `INFERRED` atayabilir (L7814–7821).
- **Sorun:** Spec ile kod arasında uyumsuzluk. EOD modunda gün içü veri yoksa `UNKNOWN` olmalı (Bölüm 79B.4).
- **Karar Gereken:** Kod düzeltmesi (kapsam dışı).
- **REV-C Geçici Çözüm:** Spec netleştirilmiştir; kod senkronizasyonu sonraki görevde.

### AÇIK-06: Resmî Hisse Evreni (41 vs 42 vs 45 vs 46)

- **Bölüm:** 76.7 (universe), A1 Kimi raporu
- **Mevcut Durum:** Şartname 40–60 hisselik evren tanımlar (76.7). A1 (Kimi) raporu 4 farklı sayım bildirmektedir (29/13/3, 27/11/7, 26/11/6=43, 26/11/8). Kullanıcı watchlist 42 sembol, A1 evren 41/45, NWR 19.
- **Sorun:** Kanonik evren sayısı belirsiz. `$5` altı semboller (`ACHR` $3.38, `TE` $1.36) ve belirsiz kimlikler (`NATL`, `TE`) kapsam dışı mı?
- **Karar Gereken:**
  1. Kanonik evren: kullanıcı watchlist (42) mi, A1 evreni (41/45) mi, yoksa birleştirilmiş (46) mi?
  2. `$5` altı semboller ve belirsiz kimlikler evrenden çıkarılacak mı? (76.7 `MIN_PRICE_USD: 5.0` kuralı)
- **Gerekli:** Proje sahibi kararı + A1 raporu mutabakatı (kapsam dışı).
- **REV-C Geçici Çözüm:** Şartname evren tanımı korunmuştur (40–60 hisse, `MIN_PRICE_USD: 5.0`); A1 raporu mutabakatı sonraki görevde.

### AÇIK-07: Risk Komitesi Yetki Matrisi ve PKI Yapısı

- **Bölüm:** 76.12, 85.1 (committee_approved)
- **Mevcut Durum:** `committee_approved: bool` tanımlı ama komite üye/yetki/PKI yapısı tanımsız.
- **Sorun:** `LIVE_EXECUTION_ALLOWED` açma ve `OverrideAuthorization` için gerçek kriptografik imza (HMAC/Ed25519), TTL ve nonce/replay koruması gerekiyor (V8-06). Şartname yalnızca `committee_approved: bool` diyor; imza/PKI detayı yok.
- **Karar Gereken:**
  1. Risk Komitesi üye yapısı (kaç kişi, hangi roller?)
  2. PKI anahtar deposu mimarisi (HMAC-SHA256 mı Ed25519 mı?)
  3. TTL ve nonce prosedürü
  4. `CashLedger.resolve_shortfall()` açma prosedürü kime/hangi role bağlı?
- **Gerekli:** Tasarım kararı + spec/kod değişikliği.
- **REV-C Geçici Çözüm:** 76.12 İlke 2 korunmuştur (`committee_approved` yalnızca RBAC/imzalı onayla); detaylar sonraki görevde.

---

## 2. KAPSAM DIŞI BIRAKILAN KOD/UYGULAMA BULGULARI

Aşağıdaki bulgular şartname revizyonuyla çözülemez; gerçek Python deposu, CI testi veya operasyonel süreç gerektirir. Bunlar sonraki görevde (kod implementasyonu) ele alınmalıdır.

### KOD-01: Gerçek Python Kod Tabanı (V8-01, V8-02)

- **Durum:** GitHub deposunda 0 `.py` dosyası. EK-G prototip kodu var ama gerçek uygulama yok.
- **Eksik Modüller:** `pit_store.py`, `data_pipeline.py`, `risk_engine.py`, `audit_trail.py`, `scoring_engine.py`, `backtest_engine.py`, `forecast_engine.py`, `execution_adapter.py` (7 çekirdek modül).
- **Gerekli:** Gerçek `arfez/`, `config/`, `schemas/`, `tests/` ağacı + CI pipeline.

### KOD-02: CashLedger Shortfall Recovery (V8-05)

- **Durum:** v7 referans koddaki `CashLedger` shortfall oluştuğunda `ks_restricted='1'` kalıcı yazılıyor; `resolve_shortfall()` akışı yok.
- **Risk:** Shortfall bir kez tetiklenirse sistem deadlock (süresiz kilitlenme).
- **Gerekli:** RBAC onaylı `resolve_shortfall()` + flag temizleme akışı.

### KOD-03: OverrideAuthorization Kriptografik İmza (V8-06)

- **Durum:** v7 koddaki `verify_ks_override_auth` yalnızca `len(signature) >= 16` kontrolü yapıyor.
- **Risk:** `"A" * 16` dizesiyle yetkisiz %50+ KS satış kilidi sınırsız kez açılabilir.
- **Gerekli:** HMAC/Ed25519 imza doğrulama + `expires_at` + tek kullanımlık `nonce`.

### KOD-04: FillProcessor Girdi ve SELL Koruma (V8-07)

- **Durum:** v7 koddaki `process_fill` girdi doğrulama yapmıyor (`fill_qty <= 0`, `NaN/inf`, negatif fiyat). SELL kolunda `pos is None` ve `new_q < 0` kontrolü yok.
- **Risk:** Negatif `fill_qty` ile pozisyon miktarı şişirilebilir.
- **Gerekli:** Input validation + SELL guard + DDL uyumu.

### KOD-05: OutboxWorker PostgreSQL Testi (V8-09)

- **Durum:** v7 kod `FakePgConn` mock ile test edilmiş; gerçek PostgreSQL `FOR UPDATE SKIP LOCKED` testi yok.
- **Gerekli:** Docker/CI üzerinde gerçek PG testi + concurrent worker yarış durumu testi.

### KOD-06: audit_trail.py Append-Only + Hash Zinciri (V8-10)

- **Durum:** `audit_trail.py` yok. EK-G.2 `INSERT OR REPLACE INTO positions` (değiştirilebilir).
- **Gerekli:** Append-only + hash-zincirli `audit_trail` tablosu + 34 zorunlu EK-F alanı.

### KOD-07: front_run_tp_executed Kilidi evaluate()'te Yanıyor (V8-11)

- **Durum:** EK-G.3 L7937 `pos.front_run_tp_executed = True` `evaluate()` içinde yazılıyor; satış gerçekleşmeden kilit yanıyor.
- **Gerekli:** Kilidi yalnızca gerçek dolum (`FillProcessor`/`apply_execution`) sonrası yaz.

### KOD-08: evaluate/upsert/apply_execution Atomik Transaction (V8-12)

- **Durum:** EK-G.4c L8221–8235 ayrı adımlar; atomik değil. HOLD'da bile gereksiz upsert yapıyor.
- **Gerekli:** Karar + outbox + state güncellemesini tek `DBAdapter.transaction()` içinde tut.

### KOD-09: intraday_breach_count Bar Idempotency (V8-13)

- **Durum:** EK-G.3 `check_intraday_collar` her çağrıda `kept.append(now.isoformat())` yapıyor; aynı bar tekrar sayılıyor.
- **Gerekli:** `bar_id`/`trading_date` bazlı deduplication.

### KOD-10: Data Sanity Guard Fiyat Sıçrama + PIT Kontrolü (V8-14)

- **Durum:** EK-G.3 L7672–7695 yalnızca `quality_status`, `None`, `isfinite`, `>0` kontrol ediyor. Fiyat sıçrama/anomali filtresi ve `md["available_at"] <= now` kontrolü yok.
- **Gerekli:** `>Xσ`/bölünme sıçrama kontrolü + `available_at <= now` PIT kontrolü.

### KOD-11: test_min_edge_safety_margin_asymmetric + 100 Örneklemli Regresyon (V8-16)

- **Durum:** `test_min_edge_safety_margin_asymmetric` (81A.2'de tanımlı) EK-G.5'te yok. Regresyon testi yalnızca 4 girdi hash'liyor.
- **Gerekli:** Eksik test yazma + `action, Q_final, stop, reasons, conf` doğrulama.

### KOD-12: Walk-Forward Backtest + 4'lü Ablation (V8-17)

- **Durum:** 81A'de tanımlı 4'lü ablation (A/B/C/D) hiç çalıştırılmadı.
- **Gerekli:** 9IS/3OOS + gap cezalı dolum + PBO/DSR ablation paketi gerçek PIT veriyle.

### KOD-13: WATCH Stop Daraltma (M×0.80) Kodda Yok (V8-19)

- **Durum:** 76.11.1 `Eff_M = M × STOP_TIGHTEN_FACTOR (0.80)` tanımlı ama EK-G.3'te WATCH durumunda uygulanmıyor.
- **Gerekli:** `WATCH` → `eff_m * 0.80` (monoton `max()`) + `pos.status = "WATCH"`.

### KOD-14: ±3 Histerezis Bandı Kodda Yok (V8-20)

- **Durum:** 76.11.2 `HYSTERESIS_BAND: 3` tanımlı ama EK-G.3'te uygulanmıyor.
- **Gerekli:** Önceki aksiyon eşiği + ±3 kontrolü `evaluate()`'e eklenmeli.

### KOD-15: BASE_CFG Eksik Rejimler (V8-22)

- **Durum:** EK-G.5 `BASE_CFG["sat"]["regime_params"]` yalnızca `RISK_ON` ve `RISK_OFF` içeriyor. `NEUTRAL`, `TRANSITION`, `HIGH_VOLATILITY`, `CRISIS_STRESS` eksik.
- **Risk:** Bu rejimlerde `SellEngine.evaluate` `KeyError` fırlatır.
- **Gerekli:** BASE_CFG'ye 6 rejimi ekle.

### KOD-16: PositionState/SatDecision Şema Uyumsuzluğu (V8-23)

- **Durum:** 80A.1 PositionState 32 alana karşı EK-G.2'de 24 alan (12 eksik + 6 isim farkı). 77A SatDecision 29 alana karşı EK-G.3'te 23 alan.
- **Gerekli:** Tek kanonik alan adları ve tam alan setiyle spec ↔ kod eşleştirme.

### KOD-17: A1 Kimi Raporu Sayım Çelişkileri (V8-24, V8-25, V8-26)

- **Durum:** A1 raporu 4 farklı sayım, `ACHR`/`RUN`/`ACCV`/`BWA` tutarsızlığı, GOOGL/SKHY SEC doğrulaması eksik.
- **Gerekli:** A1 raporu güncellemesi + birincil SEC dosyası doğrulaması (kapsam dışı).

### KOD-18: A0–A7 Görev Belgeleri ve Terminoloji (V8-31)

- **Durum:** A0/A7 görev belgeleri prototip modülleri `IMPLEMENTED` gösteriyor; A5 eski `Effective_RR_Net` formülünü kopyalamış; A6 `0.64` ve `TRIM_25=5 iş günü` kalıntılarını taşımış.
- **Gerekli:** A0–A7 görev belgeleri ve ajan promptları REV-C ana şartnamesine göre senkronize edilmeli (sonraki görev — görev tanımı açıkça belirtir).

### KOD-19: Portföy Yoğunluğu Mutabakatı (V8-32)

- **Durum:** CHAD §9 koşullu olarak pozisyon (>%10) ve sektör (>%25) aşımını göstermiş; gerçek portföy defteri ve 60G korelasyon matrisi mutabakatı yok.
- **Gerekli:** Broker ekstresi + gerçek adet/maliyet/60G korelasyon hesabı (operasyonel).

---

## 3. ÖNCELİK SIRASI

Yukarıdaki açık konuların önerilen öncelik sırası:

### P0 (Canlı İşlem Öncesi Zorunlu)
- AÇIK-01 (PaperTradingGate kalite formülü)
- AÇIK-02 (max_signals davranışı)
- KOD-01 (Gerçek Python kod tabanı)
- KOD-02 (CashLedger shortfall recovery)
- KOD-03 (OverrideAuthorization imza)
- KOD-04 (FillProcessor girdi/SELL guard)
- KOD-06 (audit_trail append-only)
- KOD-07 (front_run_tp_executed kilidi)
- KOD-08 (atomik transaction)
- KOD-15 (BASE_CFG eksik rejimler)

### P1 (Backtest Öncesi Zorunlu)
- AÇIK-03 (crowding multiplier kod senkronizasyonu)
- AÇIK-05 (EOD liquidity_confidence kod)
- KOD-09 (intraday_breach_count idempotency)
- KOD-10 (Data Sanity Guard)
- KOD-11 (eksik test)
- KOD-12 (walk-forward ablation)
- KOD-13 (WATCH stop daraltma)
- KOD-14 (histerezis bandı)
- KOD-16 (şema uyumsuzluğu)

### P2 (Operasyonel Mutabakat)
- AÇIK-06 (resmî hisse evreni)
- AÇIK-07 (Risk Komitesi PKI)
- KOD-05 (PostgreSQL testi)
- KOD-17 (A1 raporu)
- KOD-19 (portföy mutabakatı)

### P3 (Sonraki Görev — A0–A7 Senkronizasyonu)
- AÇIK-04 (PYRAMID_CANDIDATE)
- KOD-18 (A0–A7 görev belgeleri)

---

## 4. BELİRSİZ KONULARDA UYDURULMAYAN DEĞERLER

REV-C hazırlanırken aşağıdaki belirsiz konularda kesin değer uydurulmamıştır; bunlar "karar bekleyen" olarak işaretlenmiştir:

1. PaperTradingGate kalite formülünün yeni değeri (AÇIK-01) — formül değiştirilmedi, not eklendi.
2. `max_signals = 100` davranışının kesin çözümü (AÇIK-02) — rolling window önerildi, karar bekliyor.
3. `crowding_contribution_multiplier` değerinin kalibrasyonu (AÇIK-03) — 10.0 korundu (mevcut hard-coded değer).
4. `PYRAMID_CANDIDATE` etiketinin tanımı (AÇIK-04) — tanımsız olarak işaretlendi, BUY_CANDIDATE olarak ele alınması önerildi.
5. Resmî hisse evreni sayısı (AÇIK-06) — 40–60 aralığı korundu, kanonik liste belirlenmedi.
6. Risk Komitesi PKI yapısı (AÇIK-07) — `committee_approved: bool` korundu, detaylar tanımlanmadı.

**İlke:** "Belirsiz bir konuda kendi başına kesin değer uydurma." (Görev tanımı, Bölüm 6)

---
