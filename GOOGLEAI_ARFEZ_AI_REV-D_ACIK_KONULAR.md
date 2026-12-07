# ARFEZ AI v6.2.1-REV-D — AÇIK KONULAR VE KARAR BEKLEYENLER (TESLİMAT 3)

**Tarih:** 2026-12-07  
**Kapsam:** Doğrulanamayan, proje sahibi / Risk Komitesi tasarım kararı gerektiren veya bu saf dokümantasyon görevi kapsamı dışında kalan **10 açık konu (`AK-01` .. `AK-10`)**.  
**Temel İlke:** Belirsiz bir konuda kendi başına kesin değer uydurulmamıştır; `ARFEZ_AI_MASTER_SPEC_v6.2.1_REV-D.md` içinde ilgili her noktaya `OWNER_DECISION_REQUIRED` etiketi eklenmiştir.

---

### `AK-01` — `LIVE_EXECUTION_ALLOWED` Faz-3 Kilit Açma Mimarisi ve Risk Komitesi PKI/Quorum/TTL/Nonce (`V8-03`, `V8-06`)
- **Mevcut Durum:** `LIVE_EXECUTION_ALLOWED = false` statik kilittir. `REV-D` ile `76.11.0`'a 3 koşullu açılış kuralı (`PaperTradingGate` + imzalı Risk Komitesi onayı + resmi `thresholds.yaml` commit'i) eklendi ve `PaperTradingGate.can_unlock_live()` salt-okunur `(True, "LIVE_EXECUTION_UNLOCK_READY")` döndürecek şekilde izole edildi (`EK-G.4b`). Ancak v7 referans koddaki `verify_ks_override_auth` yalnızca `len(signature) >= 16` kontrolü yapmaktadır.
- **Kaynak Bölümler:** `Kapak`, `76.11.0`, `76.12`, `77 Adım 3`, `85.1`, `EK-E.2.5.3`, `EK-F`, `EK-G.4b`, `KALANDENETİMLER.md v7`.
- **Alternatif Çözümler:**
  - *Seçenek A (Statik YAML + GitOps Release Gate):* `LIVE_EXECUTION_ALLOWED` yalnızca sürüm kontrollü deploy + imzalı komite tutanağıyla değiştirilir. (Artı: basit, sıfır runtime açığı; Risk: deploy gerektirir.)
  - *Seçenek B (Ayrı İmzalı `AuthorizationService` + DB Tablosu):* Ed25519/HMAC-SHA256 çoklu imza (örn. 2/3 quorum), `expires_at` TTL ve tek kullanımlık `nonce` deposu üzerinden runtime izin. (Artı: denetlenebilir ve süreli kilit açma; Risk: ek PKI/key rotation karmaşıklığı.)
- **Teknik Öneri:** Üretim için **Seçenek A + B birleşimi** (statik config `true` yapılmadan açılmayan + `OverrideAuthorization` için Ed25519/HMAC + TTL + nonce zorunlu) önerilir.
- **Karar Mercii:** Proje Sahibi + Risk Komitesi + Güvenlik Sorumlusu.
- **Karar Verilene Kadar Geçerli Güvenli Varsayılan:** `LIVE_EXECUTION_ALLOWED: false` ve `AUTO_EXECUTE_DEFAULT: false` mutlak statik kilitli kalır; hiçbir runtime çağrı canlı emir açamaz.

---

### `AK-02` — `PaperTradingGate` Kalite Formülü (`1 - Exit_Risk_Score/200`) ve `max_signals = 100` Politikası (`V8-18`)
- **Mevcut Durum:** `EK-G.4c` `quality = 1.0 - (exit_risk_score / 200.0)` formülü meşru `TRIM`/`EXIT` sinyallerinde (`score >= 65`) `<= 0.675 < 0.70` üreterek `avg_quality >= 0.70` kapısını cezalandırmaktadır. `EK-G.4b` ise bellek içidir ve `max_signals = 100` sonrası sinyali reddetmektedir.
- **Kaynak Bölümler:** `85.1` (`PaperTradingGate`), `EK-F`, `EK-G.4b`, `EK-G.4c`.
- **Alternatif Çözümler:**
  - *Seçenek A (Gerçekleşmiş Sonuç Tabanlı Kalite):* `Exit_Risk_Score` yerine `PCR`, `Effective_RR_Net` uyumu, whipsaw-free oranı ve PIT veri tamlığı bileşenlerinden oluşan kalite skoru (`0–1`) tanımlamak + `rolling 100` kalıcı SQLite/PG penceresi. (Artı: yüksek riskli doğru çıkışları ödüllendirir; Risk: gerçekleşme ufku gerektirir.)
  - *Seçenek B (Mevcut Formülü Kalibre Etmek / `avg_quality` Eşiğini Revize Etmek):* Örn. `clip(1 - (score - 50)/150, 0, 1)` veya `avg_quality` eşiğini ayarlamak + `100` sinyal sonrası kapıyı dondurmak. (Artı: hızlı uygulama; Risk: gerçek sinyal başarısını ölçmez.)
- **Teknik Öneri:** Faz-3 öncesinde **Seçenek A** (gerçekleşmiş PCR + whipsaw-free + veri tamlığı) + kalıcı SQLite/PostgreSQL sinyal deposu + `rolling 100` politika netleştirmesi önerilir.
- **Karar Mercii:** Risk Komitesi + Proje Sahibi.
- **Karar Verilene Kadar Geçerli Güvenli Varsayılan:** Mevcut formül (`1 - Exit_Risk_Score/200`) belgede korunur, `OWNER_DECISION_REQUIRED` uyarısı saklıdır ve `LIVE_EXECUTION_ALLOWED: false` kapalı kalır.

---

### `AK-03` — `crowding_score * 10.0` Katsayısı ve `V8-15` Test Sapması (`20.31 != 19.52`) (`V8-15`)
- **Mevcut Durum:** `EK-G.3` `compute_volume_inst_score` asimetrik mod kapalıyken dahi `crowding_score * 10.0` eklediği için `EK-G.5` `test_asymmetric_tpsl_disabled_preserves_v621_outputs` testi `20.31 != 19.52` hatasıyla başarısız olmaktadır. Z.AI `RC-22` `crowding_contribution_multiplier: 10.0` değerini onaysız olarak `EK-F`'e eklemiş, REV-D bunu **RED** ederek açık bırakmıştır.
- **Kaynak Bölümler:** `76.11.0`, `78A.4`, `78A.8`, `EK-F` `scoring_weights:`, `EK-G.3`, `EK-G.5`.
- **Alternatif Çözümler:**
  - *Seçenek A (v6.2.1 Geriye Dönük Uyumluluk):* `asym_active == False` (veya `PHASE_1_CORE_ONLY == True`) iken `crowding_score` katkısını `0` tutmak (`None` geçmek), aktifken `EK-F`'teki kalibreli katsayıyı kullanmak. (Artı: `Bölüm 76.11.0` kilidiyle %100 uyumlu, 31/31 test geçer.)
  - *Seçenek B (`crowding_contribution_multiplier: 10.0` Resmîleştirme):* Katsayıyı `EK-F`'e resmî yazıp `_v621_reference_exit_risk` referansını güncellemek. (Risk: `ENABLE_ASYMMETRIC_TPSL=false` iken v6.2.1 skoru değişir.)
- **Teknik Öneri:** `Bölüm 76.11.0` üçlü kilidi gereği **Seçenek A** (asimetrik mod kapalıyken `crowding_score` katkısı uygulanmaması; aktifken kalibreli `EK-F` katsayısı) önerilir.
- **Karar Mercii:** Proje Sahibi + Sistem Mimarı.
- **Karar Verilene Kadar Geçerli Güvenli Varsayılan:** Asimetrik mod kapalıyken (`PHASE_1_CORE_ONLY = true`, `ENABLE_ASYMMETRIC_TPSL = false`) v6.2.1 çıktıları korunmalı (`crowding_score` katkısı kapalı); `EK-F`'te `10.0` kanonikleştirilmemiştir.

---

### `AK-04` — `TRIM_25` Cooldown Süresinin Nihai Ürün Onayı (`1` vs `5` İş Günü) (`V8-28`)
- **Mevcut Durum:** `EK-F`, `76.11.4`, `80A.3` ve `EK-G.5` `1` NYSE iş günü kullanırken, eski `80A.2`, `77A` JSON örneği ve `A6` belgesi `5` iş günü içeriyordu. `REV-C`/`REV-D` tüm ana şartnameyi kanonik `EK-F` değeri olan `1` iş gününe hizalamıştır; ancak `ARFEZ_v8_0_DENETIM_ENVANTERI` §16.5 bunun proje sahibi ürün kararını beklediğini kaydetmiştir.
- **Kaynak Bölümler:** `76.11.4`, `77A` JSON, `80A.2`, `80A.3`, `85.1`, `EK-F` `cooldown_days.TRIM_25`, `A6` görev belgesi.
- **Alternatif Çözümler:**
  - *Seçenek A (`1` NYSE İş Günü):* Küçük kısmi realizasyon sonrası motor hızla yeniden değerlendirme yapabilir. (Risk: ardışık günlerde `TRIM_25` → `TRIM_50` yerine yakın seviyede tekrar sinyali riski yalnız `Exit_Risk_Score` eşikleriyle sınırlanır.)
  - *Seçenek B (`5` NYSE İş Günü):* Whipsaw ve aşırı al-satı azaltır. (Risk: hızla bozulan trendde bir sonraki trim'i 1 hafta geciktirebilir — `EXIT (score >= 92)` her iki durumda da muaf kalır.)
- **Teknik Öneri:** Kanonik `EK-F` ile uyumlu **Seçenek A (`1` NYSE iş günü)** korunmalıdır; `5` seçilirse `EK-F`, `76.11.4`, `77A` JSON, `80A.2`, `EK-G.5` ve `A6` birlikte güncellenmelidir.
- **Karar Mercii:** Proje Sahibi.
- **Karar Verilene Kadar Geçerli Güvenli Varsayılan:** `TRIM_25 = 1` NYSE iş günü (`EK-F` kanonik değeri).

---

### `AK-05` — Şema Birleştirmesi (`33/24`, `29/23`, `34/5`), `±3` Histerezis, `PYRAMID_CANDIDATE`, `EK-G.3` Sabitleri ve `Effective_RR_Net` Semantiği (`V8-04`, `V8-10`, `V8-20`, `V8-23`, `V8-29`)
- **Mevcut Durum:** (1) `80A.1` (33 alan) vs `EK-G.2` (24 kolon), `77A` (29 alan) vs `EK-G.3` (23 alan) ve `EK-F` `audit_trail_sat` (34 alan) vs `EK-G.4c` (5 alan) tam eşitlenmemiştir. (2) `±3` puan histerezis için `PositionState.last_exit_risk_score` / `active_score_band` alanı yoktur. (3) `EK-G.4c` L8280 `PYRAMID_CANDIDATE` döndürürken `77 Adım 13` matrisinde tanımsızdır. (4) `EK-G.3`/`G.4c`'de `0.999`, `1.15`, `0.015`, `50_000_000`, `100.0 - exit_risk * 0.5` sabitleri `EK-F`'te değildir. (5) `EK-G.3` açık pozisyonda `compute_effective_rr_net(entry=pos.entry_price, ...)` çağırmaktadır.
- **Kaynak Bölümler:** `76.11.0/2`, `77 Adım 13`, `77A Adım 9/10`, `79.2`, `80A.1`, `EK-F`, `EK-G.2`, `EK-G.3`, `EK-G.4c`.
- **Alternatif Çözümler:**
  - *Seçenek A (Tam Kanonik Tekilleştirme):* Tek `schemas/` sözleşmesi (`33+` alan, `last_exit_risk_score` dahil), `ENABLE_PYRAMIDING: false` Faz-2 bayrağı, tüm sabitlerin `EK-F`'e taşınması ve açık pozisyonda `Effective_RR_Net`'in telemetri + kalan R/R olarak ayrılması. (Avantaj: spec–şema–kod %100 birebir örtüşür; Risk: ilk kurulum ve migration maliyeti.)
  - *Seçenek B (Çekirdek Sadeleştirme):* 24 alanlı çekirdek şemayı koruyup `PYRAMID_CANDIDATE`'i kaldırmak. (Avantaj: daha hafif DB/migration; Risk: ileri aşama Faz-2 metrikleri kaybolur.)
- **Teknik Öneri:** Tek `schemas/` sözleşmesi + `last_exit_risk_score` eklenmesi, `PYRAMID_CANDIDATE`'in `ENABLE_PYRAMIDING=false` çözülene dek `BUY_CANDIDATE` sayılması ve tüm sabitlerin `EK-F`'e taşınması önerilir.
- **Karar Mercii:** Sistem Mimarı + Proje Sahibi.
- **Karar Verilene Kadar Geçerli Güvenli Varsayılan:** `PHASE_1_CORE_ONLY = true` iken histerezis/asimetrik `Effective_RR_Net`/pyramiding aktif değildir; `PYRAMID_CANDIDATE` `BUY_CANDIDATE` olarak ele alınır.

---

### `AK-06` — Araştırma Evreni (`41/42/45/46`), `$5` Altı Semboller, Birincil SEC Verileri ve Portföy Mutabakatı (`V8-25`, `V8-26`, `V8-32`)
- **Mevcut Durum:** `76.7.1` kuralı NWR (`19`) ile Ana Evreni (`40–60`) ve `UNVERIFIED` veriyi ayırmıştır; ancak gerçek `41 vs 42 vs 45 vs 46` sembol farkları, `ACHR` ($3.38) / `TE` ($1.36) / `NATL`, `GOOGL` 8-K / `DDOG` Q3 / `SKHY` SEC F-1/20-F ADS/EPS ve kullanıcının 4 hisseli (`GOOGL`, `DDOG`, `SKHY`, `META`) portföyü doğrulanamamıştır (canlı SEC/EDGAR/broker ekstresi yok).
- **Kaynak Bölümler:** `76.4`, `76.7`, `76.7.1`, `79.3`, `A1` Kimi raporu, `CHAD §9`.
- **Alternatif Çözümler:**
  - *Seçenek A (`MIN_PRICE_USD >= $5.0` Sıkı Uygulama + SEC Mutabakatı):* `$5` altı (`ACHR`, `TE`) ve doğrulanmamış ticker'ları (`NATL`) ana evrenden kesin dışlayıp SEC 8-K/20-F ile doğrulama yapmak. (Avantaj: şartname `76.7`/`76.7.1` ile %100 uyum, penny-stock likidite riski sıfır; Risk: NWR/izleme listesindeki fırsatların elenmesi.)
  - *Seçenek B (Özel İstisna Listesi / Ayrı Sandbox Havuzu):* `$5` altı seçili ticker'ları NWR altında ayrı deneysel havuzda tutmak. (Avantaj: araştırma kapsama alanı korunur; Risk: ana evren filtre disiplinini gevşetir.)
- **Teknik Öneri:** `76.7` ve `76.7.1` kanonik kuralı gereği `$5` altı ve doğrulanmamış ticker'lar `WAIT("UNIVERSE_OUT_OF_SCOPE")` / `WAIT("DATA_QUALITY")` ile elenmeli; SEC 8-K/20-F ve broker ekstresiyle sembol-bazlı mutabakat yapılmalıdır.
- **Karar Mercii:** Proje Sahibi + Veri/Araştırma Ekibi.
- **Karar Verilene Kadar Geçerli Güvenli Varsayılan:** `UNVERIFIED` hiçbir finansal veri karar girdisi olmaz; `MANUAL_PORTFOLIO` modunda otomatik emir gönderilmez.

---

### `AK-07` — `Data Sanity Guard` Günlük Fiyat Sıçrama / Kurumsal Aksiyon Glitch Eşiği (`V8-14`)
- **Mevcut Durum:** `Bölüm 80A.4` "eksik bar, bölünme/temettü düzeltme hatası veya 24 saatten eski veri" tespitinde `HOLD + SAT_DATA_WARNING` zorunlu kılar; `EK-G.3`'e `available_at > now` ve `bool` koruması eklendi, ancak günlük fiyat sıçrama (`|r_1d|` veya `Nσ`) için sayısal eşik `EK-F`'te yoktur.
- **Kaynak Bölümler:** `80A.4`, `EK-F` `data_sanity_guard:`, `EK-G.3`.
- **Alternatif Çözümler:**
  - *Seçenek A:* `MAX_1D_ABS_RETURN_CHECK_PCT` (örn. `0.35`) veya `MAX_1D_SIGMA_JUMP` (örn. `6.0σ`) + zorunlu split/dividend takvimi çapraz kontrolü (gerçek kazanç/bilanço günleri hariç tutulur).
  - *Seçenek B:* Sadece veri sağlayıcı `corporate_action_unadjusted` bayrağına güvenmek (sağlayıcı hatasında yetersiz kalabilir).
- **Teknik Öneri:** **Seçenek A** (bölünme takvimi + `> 6σ` veya `> %35` uyarısı ile yalnızca yanlış düzeltme şüphesinde `HOLD + SAT_DATA_WARNING`; gerçek earnings gap `76.8` ayrı değerlendirilir).
- **Karar Mercii:** Sistem Mimarı + Veri Mühendisi + Risk Komitesi.
- **Karar Verilene Kadar Geçerli Güvenli Varsayılan:** Eksik/NaN/Inf/`<= 0`/`quality_status != VALID`/`available_at > now` hallerinde zorla satış engellenir (`HOLD + SAT_DATA_WARNING`).

---

### `AK-08` — Gerçek Python Kod Deposu (`0 .py` → 13 Modül) ve `v7` Güvenlik/Atomiklik Yamaları (`V8-01`, `V8-02`, `V8-05..07`, `V8-10..12`)
- **Mevcut Durum:** Depoda gerçek `.py` kaynak dosyası yoktur (`0 .py`). 7 çekirdek modül (`pit_store`, `risk_engine`, `audit_trail`, `scoring_engine`, `backtest_engine`, `forecast_engine`, `execution_adapter`) `SPECIFIED_NOT_IMPLEMENTED`, 7 `EK-G` modülü `SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED` statüsündedir. Ayrıca `KALANDENETİMLER.md v7` referans kodunda `CashLedger.resolve_shortfall()` yokluğu (deadlock), `FillProcessor` girdi/`SELL` koruması eksiği ve `EK-G.4c` atomik olmayan transaction (`evaluate` + `upsert` + `apply_execution`) düzeltilmemiştir.
- **Kaynak Bölümler:** `Bölüm 82`, `85.5`, `EK-E.3.2`, `EK-G`, `KALANDENETİMLER.md v7`.
- **Alternatif Çözümler:**
  - *Seçenek A (Temiz Paket Kurulumu + v7 Güvenlik Sertleştirmesi):* `EK-G` prototiplerini `arfez/` paketine alıp `v7` açıklarını (`CashLedger.resolve_shortfall`, PKI `OverrideAuthorization`, `FillProcessor`, atomik `DBAdapter.transaction()`, append-only `audit_trail`) kapatmak. (Avantaj: üretime güvenli temel; Risk: tam mühendislik eforu gerektirir.)
  - *Seçenek B (Sadece Prototip Arşivi):* Mevcut `EK-G` kodlarını yalnızca referans bırakmak. (Avantaj: ek iş yok; Risk: sistem çalıştırılamaz ve `SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED` statüsünde kalır.)
- **Teknik Öneri:** **Seçenek A** (Faz-2/3 öncesi zorunlu mühendislik paketi).
- **Karar Mercii:** Proje Sahibi + Mühendislik Ekibi.
- **Karar Verilene Kadar Geçerli Güvenli Varsayılan:** Sistem statüsü `SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED / CANLI İŞLEME HAZIR DEĞİL` kalır; tüm bayraklar Faz-1 kilitli tutulur.

---

### `AK-09` — Eksik Testler, Gerçek CI `pytest`, PostgreSQL `OutboxWorker` ve `81A` Walk-Forward Ablation (`V8-09`, `V8-16`, `V8-17`)
- **Mevcut Durum:** Konteyner ortamında gerçek `pytest`, `numpy`, PostgreSQL sunucusu ve PIT OHLCV verisi yoktur. `test_min_edge_safety_margin_asymmetric` yazılmamıştır, regresyon testi yalnız 4 alana bakar, `OutboxWorker` yalnız `FakePgConn` ile görülmüştür ve `81A` 4'lü walk-forward ablation (A/B/C/D) hiç koşulmamıştır.
- **Kaynak Bölümler:** `Bölüm 81`, `81A`, `82`, `85.1`, `EK-G.5`.
- **Alternatif Çözümler:**
  - *Seçenek A (Tam CI + PostgreSQL + Walk-Forward Doğrulama Kapısı):* Gerçek CI `pytest`/coverage, eksik `test_min_edge_safety_margin_asymmetric`, Docker/PG `SKIP LOCKED` testi ve `81A` ablation koşulmadan Faz-2/3 açılmaması. (Avantaj: `V8-09/16/17` risklerini tamamen kapatır; Risk: altyapı ve tarihsel PIT veri hazırlığı gerektirir.)
  - *Seçenek B (Yalnız Birim Test ile Kısmi İlerleme):* Yalnızca Python unit testlerini çalıştırmak. (Avantaj: hızlı; Risk: eşzamanlı DB deadlock ve overfit `PBO` yakalanamaz.)
- **Teknik Öneri:** `Bölüm 81A` ve `85.1` gereği kesinlikle **Seçenek A**.
- **Karar Mercii:** Mühendislik + Kantitatif Araştırma + Risk Komitesi.
- **Karar Verilene Kadar Geçerli Güvenli Varsayılan:** `ENABLE_ASYMMETRIC_TPSL: false`, `ENABLE_CAPITAL_ROTATION: false`, `PHASE_1_CORE_ONLY: true` açılamaz.

---

### `AK-10` — `A0–A7` Görev Belgeleri, Ajan Promptları ve `A1 JSON`/`A4` Script Arşiv Senkronizasyonu (`V8-24`, `V8-31`)
- **Mevcut Durum:** Görev kuralı uyarınca depo dışı/harici `A0–A7` görev belgeleri, `*_PROMPT.md` dosyaları ve eksik araştırma çıktıları (`A1 JSON`, `A4` ham scriptler) bu doküman birleştirmesinde değiştirilmemiştir. `A0`/`A7`'de yanlış `IMPLEMENTED` etiketleri, `A5`'te eski `Effective_RR_Net` formülü, `A6`'da `0.64` ve `TRIM_25 = 5` kalıntıları ile `A4/A7` Red Team / `A5–A7` Modül Grubu rol karışıklığı devam etmektedir.
- **Kaynak Bölümler:** `ARFEZ_v8_0_DENETIM_ENVANTERI.md` §8–§10, `EK-H.3`.
- **Alternatif Çözümler:**
  - *Seçenek A (Tam Görev Paketi Senkronizasyonu):* `ARFEZ_AI_MASTER_SPEC_v6.2.1_REV-D.md` baz alınarak `A0–A7`, `*_PROMPT.md` ve `A1`/`A4` artefaktlarının güncellenmesi. (Avantaj: ajanlar arası çelişki sıfırlanır; Risk: doküman bakım maliyeti.)
  - *Seçenek B (Tek Kanonik Kaynak İlkesi):* `A0–A7` güncellenene kadar yalnızca `REV-D` şartnamesinin bağlayıcı sayılması. (Avantaj: anında geçerli; Risk: eski `A5`/`A6` notları kafa karıştırabilir.)
- **Teknik Öneri:** Geçişte **Seçenek B**, hemen ardından **Seçenek A** uygulanmalıdır.
- **Karar Mercii:** Proje Sahibi.
- **Karar Verilene Kadar Geçerli Güvenli Varsayılan:** Tek doğruluk kaynağı yalnızca `ARFEZ_AI_MASTER_SPEC_v6.2.1_REV-D.md` (`KISIM VI + EK-F`) olarak kabul edilir.
