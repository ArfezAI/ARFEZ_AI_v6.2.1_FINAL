# TESLİMAT 1 — ARFEZ AI v6.2.1-REV-C DENETİM RAPORU

**Kapsam:** `ARFEZ_AI_FINAL_v6.2.1_FINAL.md` (`v6.2.1-REV-B`, 8.771 satır) ana şartnamesinin `ARFEZ_v8_0_DENETIM_ENVANTERI.md` (`ARFEZ-AUDIT-v8.0-PREP`, 7 Aralık 2026) karşısında doğrudan metin, formül, tablo ve gömülü `EK-G` prototip kodu üzerinden doğrulanması.  
**Görev Sınırı:** Bu aşama yalnızca **ana şartnamenin (`ARFEZ_AI_MASTER_SPEC_v6.2.1_REV-C.md`)** düzeltilmesini kapsar. Gerçek GitHub Python deposu, `A0–A7` görev belgeleri, ajan promptları, `KALANDENETİMLER.md` (v7) ve harici SEC/piyasa/portföy verileri üzerinde değişiklik yapılması bu görevin kapsamı dışındadır ve ilgili kalemler dürüst biçimde `KAPSAM DIŞI` veya şartname boyutuna münhasır olarak sınıflandırılmıştır.

---

## 1. YÖNETİCİ ÖZETİ VE SINIFLANDIRMA DAĞILIMI

`ARFEZ_v8_0_DENETIM_ENVANTERI.md` Bölüm 13'teki **32 tekilleştirilmiş bulgu (`V8-01`..`V8-32`)** ve bunların Bölüm 5 (12 küme), Bölüm 6 (27 teknik bulgu), Bölüm 7 (12 şartname hijyeni maddesi), Bölüm 8 (A0–A7), Bölüm 9 (araştırma evreni), Bölüm 10 (portföy riski), Bölüm 11 (test/coverage) ve Bölüm 12 (6 v7 kod boşluğu) alt bileşenleri ile derin okuma sırasında **yeni tespit edilen 6 şartname tutarsızlığı (`EK-01`..`EK-06`)** ana şartnamenin gerçek metni üzerinden incelenmiştir:

- **`DOĞRULANDI` (Şartname REV-C ile doğrudan düzeltilen/işlenen):** `V8-04` *(ana şartname kısmı)*, `V8-08`, `V8-11`, `V8-13`, `V8-14`, `V8-19`, `V8-21`, `V8-27`, `V8-28`, `V8-30` ve ek tespitler `EK-01..EK-06`.
- **`KISMEN DOĞRULANDI` (Sorun gerçek ancak önerinin bir bölümü hatalı/eksik veya şartname + kod aşaması ayrışıyor):** `V8-10`, `V8-12`, `V8-15`, `V8-16`, `V8-18`, `V8-20`, `V8-22`, `V8-23`, `V8-29`.
- **`ÇELİŞKİLİ` (Ana şartname içinde birden fazla makul politika/mimari hüküm bulunduğundan karar bekleyen):** `V8-03`.
- **`KAPSAM DIŞI` (Yazılım deposu, `A0–A7`, v7 taslakları, SEC birincil doğrulama veya gerçek broker/backtest yürütmesi gerektiren):** `V8-01`, `V8-02`, `V8-05`, `V8-06`, `V8-07`, `V8-09`, `V8-17`, `V8-24`, `V8-25`, `V8-26`, `V8-31`, `V8-32` (not: evren ayrımı ilkesi için şartnameye `Bölüm 76.7.1` eklenmiştir).
- **`DOĞRULANMADI`:** Envanterdeki hiçbir `V8-*` maddesi tamamen asılsız değildir; ancak `V8-22` (`A4-10`) bağlamındaki *"`CHAD` Doğrulanmadı notu"*nun aksine `EK-G.3`'te `KeyError` riskinin gerçekten bulunduğu ve `V8-04`/`V8-27` kapsamında `76.11.7.1` alt sınırının v7 taslağında çift `TP_offset` düşümü hatasına düştüğü bizzat doğrulanmıştır.

---

## 2. V8-01 .. V8-32 TEKİLLEŞTİRİLMİŞ BULGULARIN 8 MADDELİK DOĞRULAMASI

### V8-01 — Gerçek Python kod tabanı & DB şeması yok (`0 .py`)
1. **Bulgu no:** `V8-01` (`§1.1`, `§4`)
2. **İlgili bölüm/alt başlık:** `Bölüm 82` (Yazılım Modül Yapısı), `Bölüm 85.5`, `EK-E.3.2`, `EK-G` başlığı
3. **Mevcut hüküm/formül:** Ana şartname 13 hedef modül tanımlamakta, `EK-G` ise yalnızca doküman içi gömülü 7 Python prototipi içermektedir. Gerçek depoda çalıştırılabilir `.py`, `.sql` veya `.yaml` dosyası yoktur; ancak `EK-E.3.2` ve `86.4` bazı modülleri yanıltıcı biçimde `IMPLEMENTED` etiketlemiştir.
4. **Sorunun nedeni:** Şartnamede yer alan gömülü prototiplerin ayrı bir Python paketine ve CI test hattına dönüşmeden `IMPLEMENTED` sayılması dokümantasyon gerçekliğini aşmaktadır.
5. **Önerilen çözüm doğrulaması:** Şartname revizyonu içinde gerçek depo kurulumu yapılamaz (görev sınırı); ancak şartname içindeki sahte `IMPLEMENTED` etiketlerinin statü hiyerarşisiyle düzeltilmesi matematiksel ve mantıksal olarak zorunludur.
6. **Düzeltilmiş hüküm:** Gerçek repo inşası **`KAPSAM DIŞI`** bırakıldı; dokümandaki tüm `EK-G` statüleri `Bölüm 85.5`, `EK-E.3.2`, `86.4` ve `EK-G`'de `SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED` olarak düzeltildi (bkz. `V8-30`).
7. **Etkilenen diğer bölümler:** `Kapak`, `85.5`, `86.4`, `EK-E.3.2`, `EK-G`, `EK-H`
8. **Son karar ve gerekçe:** **`KAPSAM DIŞI`** *(Kod/depo inşası bu görev kapsamında değildir; doküman statü düzeltmesi `V8-30` altında REV-C'ye işlendi.)*

### V8-02 — 7 çekirdek modül (`pit_store`, `risk_engine`, `audit_trail`, `scoring_engine`, `backtest_engine`, `forecast_engine`, `execution_adapter`) yok
1. **Bulgu no:** `V8-02` (`Z-18/19/23`, `§5.6`, `§6.16`)
2. **İlgili bölüm/alt başlık:** `Bölüm 82`, `Bölüm 85.5`, `EK-E.3.2`
3. **Mevcut hüküm/formül:** Bu 7 modül yalnızca teknik gereksinim olarak tanımlanmıştır; gömülü prototip dahi değildir (`EK-G` yalnızca SAT/Rotasyon alt kümesini içerir).
4. **Sorunun nedeni:** Şartname bu modüller için sözleşme verirken gerçek implementasyon depoda bulunmamaktadır.
5. **Önerilen çözüm doğrulaması:** Şartname düzeyinde modüller `SPECIFIED_NOT_IMPLEMENTED` durumunu doğru yansıtmalıdır; kod yazılması kapsam dışıdır.
6. **Düzeltilmiş hüküm:** `EK-E.3.2` ve `Bölüm 85.5`'te 7 modülün `SPECIFIED_NOT_IMPLEMENTED` statüsü açıkça korundu.
7. **Etkilenen diğer bölümler:** `Bölüm 82`, `Bölüm 85.5`, `EK-E.3.2`
8. **Son karar ve gerekçe:** **`KAPSAM DIŞI`** *(Yazılım geliştirme sonraki Faz-1 görevine aittir; şartname statü doğruluğu korundu.)*

### V8-03 — `LIVE_EXECUTION_ALLOWED` şartname içi kilit çelişkisi
1. **Bulgu no:** `V8-03` (`§6.25`, `§7.6`, `v7 6.10`, `A4-08`)
2. **İlgili bölüm/alt başlık:** `Kapak Sürüm Notu`, `Bölüm 76.11.0`, `Bölüm 85.1`, `EK-E.2.5.3`, `EK-F`, `EK-G.4b`
3. **Mevcut hüküm/formül:** `Kapak`, `76.11.0` ve `EK-F` `LIVE_EXECUTION_ALLOWED: false`'u "statik güvenlik kilidi" olarak tanımlarken; `76.11.0` (L3764), `85.1` (L5946) ve `EK-E.2.5.3` `PaperTradingGate.can_unlock_live()` fonksiyonunun kilidi `false -> true` açabileceğini ifade etmekteydi.
4. **Sorunun nedeni:** Konfigürasyon katmanındaki salt-statik güvenlik kilidini bir karar/kalite kapısı metodunun değiştirebilmesi, güvenlik varsayılanlarının yetkisiz veya belirsiz geçişlerle devre dışı kalma riskini doğurur.
5. **Önerilen çözüm doğrulaması:** Güvenlik ilkesi gereği `PaperTradingGate` yalnızca **salt-okunur uygunluk değerlendirmesi** üretmeli (`LIVE_EXECUTION_UNLOCK_READY`), statik `LIVE_EXECUTION_ALLOWED: false` bayrağını kendisi değiştirmemelidir. Ancak Faz-3'te canlı kilidin statik YAML değişikliğiyle mi yoksa ayrı bir kriptografik `AuthorizationService` tablosuyla mı açılacağı proje sahibi kararı gerektiren iki makul mimari seçenektir.
6. **Düzeltilmiş hüküm:** Tüm aktif bölümlerde `LIVE_EXECUTION_ALLOWED: false` statik kilidi korundu; `76.11.0`, `85.1`, `EK-E.2.5.3` ve `EK-G.4b` (`LIVE_EXECUTION_UNLOCK_READY`) salt-okunur uygunluk sinyali verecek şekilde hizalandı; Faz-3 kilit açma mimarisi `Açık Konu (AK-01)` olarak işaretlendi.
7. **Etkilenen diğer bölümler:** `Kapak`, `76.11.0`, `85.1`, `EK-E.2.5.3`, `EK-F`, `EK-G.4b`, `EK-H`
8. **Son karar ve gerekçe:** **`ÇELİŞKİLİ`** *(Güvenlik kilidi REV-C'de kesinleştirilerek korundu ve gate salt-okunur hale getirildi; Faz-3 kalıcı yetki mimarisi seçimi karar bekliyor.)*

### V8-04 — `Effective_RR_Net` mükerrer formülü (`79.2`, `76.11.7.1`, `82.3`, `A5`, v7 çift `TP_offset`)
1. **Bulgu no:** `V8-04` (`§5.5`, `§6.9`, `§7.2`, `§12.4`, `Z-11`)
2. **İlgili bölüm/alt başlık:** `Bölüm 76.11.7.1`, `Bölüm 79.1`, `Bölüm 79.2`, `Bölüm 82.3` *(ayrıca repo dışı `ARFEZ_A5_GOREV_BELGESI` ve `KALANDENETİMLER.md` v7)*
3. **Mevcut hüküm/formül:** `79.2` L4621 (REV-B BULGU-004) `Target_blended = f_front * Target_effective + (1 - f_front) * Target_raw` ve `Effective_RR_Net = (Target_blended - Entry - c_round_trip_usd) / ((Entry - Stop_active_long) + c_round_trip_usd)` tanımlarken; `79.2` L4763 ve `76.11.7.1` L3955 hâlâ eski `(Target_effective - Entry + TP_offset) / (Entry - Stop_active)` formülünü koruyordu (`82.3` ise maliyet terimi olmadan yalnızca `(Target_effective - Entry)/(Entry - Stop_active)` içeriyordu). Ayrıca v7 referans `compute_effective_rr_net` `target_effective - tp_offset` yazarak `tp_offset`'i iki kez düşmektedir.
4. **Sorunun nedeni:** `Target_effective = Target_raw - TP_offset` iken paya tekrar `+ TP_offset` eklemek REV-B ile kaldırılmış bir hatadır (`TP_offset` etkisini iptal eder ve maliyet terimini unutur). Tek kavram için 3 farklı formül Tek Kanonik Kaynak ilkesini bozar.
5. **Önerilen çözüm doğrulaması:** Matematiksel olarak `Target_blended` (`f_front ∈ {0.25, 0.50, 1.0}`) hem kısmi front-run çıkışını hem kalıntı hedefi ağırlıklandırır; paydan `(Entry + c_round_trip_usd)` ve paydadan `((Entry - Stop_active_long) + c_round_trip_usd)` düşülmesi ölçek-değişmez (USD/pay) doğru net risk-getiri oranını verir. Asimetrik mod kapalıyken `TP_offset = 0`, `Target_effective = Target_raw` olur.
6. **Düzeltilmiş hüküm:** `76.11.7.1`, `79.2` (L4793–4805) ve `82.3` içindeki tüm eski sadeleştirmeler kaldırılarak `Bölüm 79.1/79.2` kanonik `Target_blended` + `c_round_trip_usd` formülüne bağlandı (`EK-G.3`'teki açık pozisyon `pos.entry_price`/`new_stop` çağrı semantiği ayrıca `AK-05` altında takip edildi). `A5` ve `KALANDENETİMLER.md` v7 güncellemeleri görev kapsamı dışında raporlandı.
7. **Etkilenen diğer bölümler:** `76.11.7.1`, `79.1`, `79.2`, `82.3`, `EK-H` *(ve sonraki aşamada `A5`, `v7`)*
8. **Son karar ve gerekçe:** **`DOĞRULANDI`** *(Ana şartnamedeki tüm mükerrer formüller REV-C ile tekilleştirildi; `A5` ve `v7` kod blokları sonraki aşama için not edildi.)*

### V8-05 — `CashLedger` shortfall recovery / deadlock & `EK-G` sermaye defteri yokluğu
1. **Bulgu no:** `V8-05` (`§5.1`, `§6.1`, `§6.7`, `§12.3`)
2. **İlgili bölüm/alt başlık:** `Bölüm 80A`, `EK-G.2`, `EK-G.4c`
3. **Mevcut hüküm/formül:** `EK-G.4c` L8238 `freed_cash = decision.sell_quantity * md["close"]` ile gerçekleşmemiş nakdi serbest saymaktadır. v7'de yazılan `CashLedger` sınıfında ise `resolve_shortfall()` açma prosedürü eksiktir.
4. **Sorunun nedeni:** Şartname `74 İlke 3` ve `75.5` öneri ile gerçekleşmiş emir dolumunu ayırır; ancak gerçek broker mutabakatı ve shortfall çözümü gerçek `execution_adapter`/`CashLedger` kodlama aşamasının işidir.
5. **Önerilen çözüm doğrulaması:** Yeni yazılım modülü (`CashLedger`) veya kalıcı SQL DDL tasarımı bu şartname düzeltme görevinin kapsamı dışındadır (`Bölüm 3` sınırı).
6. **Düzeltilmiş hüküm:** `EK-G.4c` mevcut prototip sınırında korunup sahte `IMPLEMENTED` algısını engelleyecek şekilde `SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED` statüsünde tutuldu; `CashLedger.resolve_shortfall()` RBAC akışı `AK-08`'e aktarıldı.
7. **Etkilenen diğer bölümler:** `EK-E.3.2`, `EK-G`, `Bölüm 85.5`
8. **Son karar ve gerekçe:** **`KAPSAM DIŞI`** *(v7/Python uygulama kodu ve veritabanı şema tasarımı sonraki kodlama aşamasındadır.)*

### V8-06 — `OverrideAuthorization` kriptografik imza, PKI, TTL ve nonce/replay yokluğu
1. **Bulgu no:** `V8-06` (`§12.1`)
2. **İlgili bölüm/alt başlık:** `Bölüm 77 Adım 3` güvenlik ilkesi (LLM metniyle kilit açılamaz), `Bölüm 80`, `Bölüm 85.1` *(esas açık `KALANDENETİMLER.md` v7 L1335–1348)*
3. **Mevcut hüküm/formül:** Şartnamede Risk Komitesi onayı yalnızca kavramsal/boolean olarak geçmekte, kriptografik imza/PKI/TTL/nonce detayları yer almamaktadır; v7 taslak kodu da yalnızca `len(signature) >= 16` kontrolü yapmaktadır.
4. **Sorunun nedeni:** Kriptografik doğrulama kütüphanesi ve anahtar yönetimi olmadan her 16 karakterli dize kilidi aşabilmektedir; Risk Komitesi yetki yapısı tanımsızdır.
5. **Önerilen çözüm doğrulaması:** Şartnamede yeni anahtar yönetimi modülü icat edilmemelidir (`Bölüm 6`); karar bekleyen politika sorusu olarak açılmalıdır.
6. **Düzeltilmiş hüküm:** `Bölüm 85.1` ve `77 Adım 3` güvenlik kilitleri korundu; `OverrideAuthorization` PKI/HMAC/TTL/nonce tasarımı `AK-01` ve `AK-08`'e aktarıldı.
7. **Etkilenen diğer bölümler:** `85.1`, `77 Adım 3`, `80`
8. **Son karar ve gerekçe:** **`KAPSAM DIŞI`** *(v7 kod açığı ve PKI mimari kararı bu saf doküman revizyonunun kapsamı dışındadır.)*

### V8-07 — `FillProcessor` girdi doğrulama, `SELL` miktar koruması & `outbox` `internal_order_id` eşleşmesi
1. **Bulgu no:** `V8-07` (`§12.2`)
2. **İlgili bölüm/alt başlık:** `Bölüm 80A`, `Bölüm 82` *(esas kod `KALANDENETİMLER.md` v7 L1522–1665)*
3. **Mevcut hüküm/formül:** Hata doğrudan `KALANDENETİMLER.md` v7 kod bloğunda yer almaktadır (`ARFEZ_AI_FINAL_v6.2.1_FINAL.md` içinde `FillProcessor` sınıfı bulunmaz).
4. **Sorunun nedeni:** v7 kodundaki eksik girdi/negatif `SELL` korumaları gerçek execution adaptörü yazılırken giderilmelidir.
5. **Önerilen çözüm doğrulaması:** Görev sınırı gereği v7 kod blokları bu adımda değiştirilmez.
6. **Düzeltilmiş hüküm:** Şartname dışı v7 kod hatası teyit edildi ve `AK-08` uygulama kapısına aktarıldı.
7. **Etkilenen diğer bölümler:** `EK-E.3.2`, `Bölüm 82`
8. **Son karar ve gerekçe:** **`KAPSAM DIŞI`** *(Harici v7 referans koduna aittir; ana şartname dışı.)*

### V8-08 — Kill Switch `RESTRICTED`/`TRIGGERED` rejim override `EK-G.3`'te yok & `80.4` eski `M=1.5` tablosu
1. **Bulgu no:** `V8-08` (`§5.3`, `§6.5`, `§7.1`, `A4-05`, `Z-07`)
2. **İlgili bölüm/alt başlık:** `Bölüm 80.4`, `Bölüm 76.11.1`, `EK-F`, `EK-G.3` (`SellEngine.evaluate`)
3. **Mevcut hüküm/formül:** `80.4` (L5248–5249) `RESTRICTED` (`RISK_OFF`) ve `TRIGGERED` (`CRISIS_STRESS`) için eski v6.2 parametrelerini (`M=1.5, α=0.90/0.95, TRIM ≥ 50`) taşıyordu. Ayrıca `EK-G.3` (`SellEngine.evaluate` L7772) `self.sat["kill_switch_regime_override"]` tablosunu hiç okumadan doğrudan `md["regime"]` ile parametre seçiyordu.
4. **Sorunun nedeni:** `76.11.1` ve `EK-F` `RISK_OFF (M=3.5, α=0.55, trim_score=60)` ve `CRISIS_STRESS (M=4.0, α=0.50, trim_score=55)` tanımlar. Eski `M=1.5` değerleri tam tersi yönde aşırı sıkı stop üretir; `EK-G.3`'ün KS override'ı atlaması ise `80.4` kuralını işlevsiz bırakır.
5. **Önerilen çözüm doğrulaması:** `RESTRICTED -> RISK_OFF`, `TRIGGERED -> CRISIS_STRESS`, `LATCHED -> CRISIS_STRESS` eşleşmesi hem `80.4` tablosunda hem `EK-F`'te hem `EK-G.3`'te aynı olmalıdır. `EK-G.3`'te override uygulandığında stdlib-shim testi `NORMAL (M=2.5)` yerine `RESTRICTED (M=3.5)` değerini doğru üretmiştir.
6. **Düzeltilmiş hüküm:** `80.4` tablosu `EK-F`/`76.11.1` değerleriyle güncellendi (`RISK_OFF: M=3.5, α=0.55, trim_score ≥ 60`; `CRISIS_STRESS: M=4.0, α=0.50, trim_score ≥ 55`); `EK-G.3` `SellEngine.evaluate()` içine `kill_switch_regime_override` okuma mantığı eklendi.
7. **Etkilenen diğer bölümler:** `80.4`, `76.11.1`, `79A.1`, `EK-F`, `EK-G.3`, `EK-H`
8. **Son karar ve gerekçe:** **`DOĞRULANDI`** *(Şartname ve gömülü prototip arasındaki kritik ters yönlü rejim çelişkisi tamamen giderildi.)*

### V8-09 — `OutboxWorker` + `DBAdapter` gerçek PostgreSQL doğrulaması & `DEAD_LETTER` statü ezmesi
1. **Bulgu no:** `V8-09` (`§6.26`, `§12.5`, `§12.6`)
2. **İlgili bölüm/alt başlık:** `Bölüm 80A`, `Bölüm 82` *(esas kod `KALANDENETİMLER.md` v7)*
3. **Mevcut hüküm/formül:** `OutboxWorker` ve `DBAdapter` yalnızca `KALANDENETİMLER.md` v7 içinde taslak kod olarak yer almaktadır; gerçek PostgreSQL üzerinde çalıştırılmamıştır.
4. **Sorunun nedeni:** Gerçek eşzamanlı DB testleri ve v7 `DEAD_LETTER` `prev_status` koruması yazılım geliştirme ve test aşamasına aittir.
5. **Önerilen çözüm doğrulaması:** Görev sınırı gereği harici veritabanı/v7 kod değişiklikleri bu aşamada yapılmaz.
6. **Düzeltilmiş hüküm:** Şartname dışı kapsam olarak `AK-08` Faz-1 doğrulama kapısına devredildi.
7. **Etkilenen diğer bölümler:** `EK-E.3.2`, `Bölüm 82`
8. **Son karar ve gerekçe:** **`KAPSAM DIŞI`** *(Gerçek PostgreSQL CI altyapısı ve v7 taslak kod güncellemesi kodlama fazının kapsamındadır.)*

### V8-10 — `audit_trail.py`, 29 eksik audit alanı & `INSERT OR REPLACE` değiştirilebilirliği
1. **Bulgu no:** `V8-10` (`§5.2`, `§6.4`, `§6.23`, `A4-08`, `Z-06`)
2. **İlgili bölüm/alt başlık:** `Bölüm 74 İlke 9`, `Bölüm 80A.5`, `Bölüm 82`, `EK-F` (`audit_trail_sat:`), `EK-G.2` (`upsert_position`), `EK-G.4c` (`insert_audit`)
3. **Mevcut hüküm/formül:** `audit_trail.py` modülü depoda yoktur (`SPECIFIED_NOT_IMPLEMENTED`). `EK-G.2` `positions` tablosu güncel durum tablosu (`80A.5` gereği güncellenir) olarak `INSERT OR REPLACE` kullanır; ancak `EK-G.4c` yalnızca 5 alan kaydederken `EK-F` `audit_trail_sat:` altında 34 alan zorunlu tutmaktadır.
4. **Sorunun nedeni:** Gerçek append-only + hash-zincirli `audit_trail.py` yazımı yazılım geliştirme kapsamındadır; ancak `80A.5` ve `EK-G.4c`'de `EK-F`'teki 34 alan ile prototipin 5 alanı arasındaki farkın açıkça beyan edilmemesi doküman yanılgısı yaratmaktadır.
5. **Önerilen çözüm doğrulaması:** Yeni bir `audit_trail.py` modülü bu görevde yazılamaz; fakat mevcut `80A.5` / `EK-G` prototip kısıtının açıkça işaretlenmesi doküman tutarlılığını sağlar.
6. **Düzeltilmiş hüküm:** `audit_trail.py`'nin `SPECIFIED_NOT_IMPLEMENTED` statüsü `EK-E.3.2`'de korundu; `EK-G` prototipinde yalnızca 5 audit alanının loglandığı (`29` alanın gerçek `audit_trail.py` aşamasına kaldığı) `AK-05`/`AK-08` ile kayıt altına alındı.
7. **Etkilenen diğer bölümler:** `80A.5`, `EK-E.3.2`, `EK-F`, `EK-G.2`, `EK-G.4c`
8. **Son karar ve gerekçe:** **`KISMEN DOĞRULANDI`** *(29 alan eksiği ve append-only `audit_trail.py` yokluğu gerçektir; gerçek Python/DDL yazımı ise `KAPSAM DIŞI` olup Faz-1'e devredilmiştir.)*

### V8-11 — `front_run_tp_executed` kilidinin satış gerçekleşmeden (`evaluate()`'te) yanması
1. **Bulgu no:** `V8-11` (`§5.2`, `§6.2`, `A4-03`, `Z-03`)
2. **İlgili bölüm/alt başlık:** `Bölüm 79B.1`, `EK-G.3` (`SellEngine.evaluate`)
3. **Mevcut hüküm/formül:** `EK-G.3` L7937'de `front_run_tp_action` tetiklendiği anda — henüz lot clearing (`sell_qty == 0 -> TRIM_QTY_ZERO_HOLD`) dahi kontrol edilmeden — `pos.front_run_tp_executed = True` yazılmaktaydı.
4. **Sorunun nedeni:** `current_quantity = 1` olan bir pozisyonda `TRIM_25` yuvarlamayla `0` lot (`TRIM_QTY_ZERO_HOLD` → nihai aksiyon `HOLD`) ürettiği halde tek seferlik `front_run_tp_executed` kilidi kalıcı yanmakta ve sonraki geçerli fırsatları engellemektedir.
5. **Önerilen çözüm doğrulaması:** Lot clearing kontrolünden sonra yalnızca `sell_qty > 0` durumunda işaretlenmesi aynı dosya içindeki en düşük regresyonlu prototip düzeltmesidir; gerçek broker emri dolumuyla (`FillProcessor`) tetiklenmesi ise `execution_adapter.py` gerektirir.
6. **Düzeltilmiş hüküm:** `EK-G.3` içinde `pos.front_run_tp_executed = True` ataması lot clearing (`sell_qty == 0 -> TRIM_QTY_ZERO_HOLD`) sonrasına taşındı (`sell_qty > 0` ise işaretlenir) ve üretim aşamasında gerçek emir dolumuna (`FillProcessor`) bağlanması gerektiğini belirten inline not eklendi. Stdlib testinde `qty=1` `TRIM_QTY_ZERO_HOLD` senaryosunda kilidin yanmadığı doğrulandı.
7. **Etkilenen diğer bölümler:** `EK-G.3`, `EK-H`
8. **Son karar ve gerekçe:** **`DOĞRULANDI`** *(Prototip içi erken kilit yanma hatası düzeltildi; gerçek dolum bağlantısı Faz-1 notuna bağlandı.)*

### V8-12 — `evaluate`/`upsert`/`apply_execution` atomik olmaması & `pipeline.py` hata yönetimi
1. **Bulgu no:** `V8-12` (`§5.2`, `§6.3`, `A4-09`, `Z-04`)
2. **İlgili bölüm/alt başlık:** `EK-G.2`, `EK-G.4c` (`run_sat_step`)
3. **Mevcut hüküm/formül:** `EK-G.4c` `store.upsert_position()`, `store.apply_execution()`, `store.insert_audit()` çağrılarını ayrı transaction'larla yapmakta ve `HOLD` durumunda bile `upsert` çağırmaktadır.
4. **Sorunun nedeni:** Ayrı commit'ler ara çökme durumunda tutarsız durum bırakabilir; tam çözümü ise v7 `DBAdapter`/`OutboxWorker` gerektirir.
5. **Önerilen çözüm doğrulaması:** Gerçek atomik DB transaction/outbox entegrasyonu yeni kod mimarisi gerektirdiği için bu spec revizyonunda `SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED` statüsünün açık tutulması yeterlidir.
6. **Düzeltilmiş hüküm:** `EK-G`'de `pipeline.py` `SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED` statüsünde tutuldu ve v7 atomik `OutboxWorker`/`DBAdapter` birleştirmesinin sonraki aşamada yapılacağı `EK-G` girişine eklendi.
7. **Etkilenen diğer bölümler:** `EK-G`, `EK-E.3.2`
8. **Son karar ve gerekçe:** **`KISMEN DOĞRULANDI`** *(Sorun prototipte gerçektir; tam atomik `DBAdapter`/`Outbox` implementasyonu Faz-1 kodlama kapsamındadır.)*

### V8-13 — `intraday_breach_count` bar bazlı idempotency olmaması
1. **Bulgu no:** `V8-13` (`§5.4`, `§6.8`, `A4-04`, `Z-10`)
2. **İlgili bölüm/alt başlık:** `Bölüm 80.5`, `Bölüm 80A.1`, `EK-G.2`, `EK-G.3` (`check_intraday_collar`)
3. **Mevcut hüküm/formül:** `EK-G.3` L7410–7412'de `check_intraday_collar` her çağrıda `now.isoformat()` ekleyerek aynı gün/bar içinde fonksiyon iki kez çağrılsa `count = 2` yapıp yanlışlıkla `EXIT` üretmekteydi.
4. **Sorunun nedeni:** Aynı barda yeniden çalıştırma (retry) durumunda felaket kesicisinin sahte ikinci ihlal sayması tehlikeli erken tasfiyeye yol açar.
5. **Önerilen çözüm doğrulaması:** `bar_id` (yoksa `now.date().isoformat()`) anahtarı çıkarılarak `seen_keys` kümesinde varsa `kept`'e yeni kayıt eklenmemesi matematiksel olarak idempotency sağlar; mevcut `test_intraday_collar_*` testleri farklı günlerdeki ihlalleri test ettiği için tam uyumludur.
6. **Düzeltilmiş hüküm:** `EK-G.3` `check_intraday_collar` fonksiyonuna `bar_id: Optional[str] = None` parametresi ve `bar_id` / takvim günü bazlı tekilleştirme eklendi (`seen_keys`); `80A.1` tablosuna `intraday_breach_timestamps` alanı eklendi. Aynı gün/bar retry doğrulaması geçti.
7. **Etkilenen diğer bölümler:** `80A.1`, `EK-G.3`, `EK-H`
8. **Son karar ve gerekçe:** **`DOĞRULANDI`** *(Gün/bar idempotency açığı sıfır regresyonla kapatıldı.)*

### V8-14 — Data Sanity Guard fiyat sıçrama & `md["available_at"]` PIT kontrolü eksikliği
1. **Bulgu no:** `V8-14` (`§5.4`, `§6.13`, `A4-07`, `Z-15`)
2. **İlgili bölüm/alt başlık:** `Bölüm 74 İlke 9`, `Bölüm 76.9`, `Bölüm 80A.4`, `EK-G.3` (`SellEngine.evaluate`)
3. **Mevcut hüküm/formül:** `EK-G.3` L7672–7695 yalnızca `quality_status`, `None`, `isfinite` ve `> 0` kontrolü yapmaktaydı. `md["available_at"] > now` kontrolü yoktu; ayrıca Python `isinstance(True, (int, float))` `True` olduğundan boolean değerleri sayı gibi kabul edebiliyordu (`bool` reddi yoktu).
4. **Sorunun nedeni:** Geleceğe sızan (`available_at > decision_time`) pazar verisi veya boolean tip sızması PIT ihlaline ve sahte sinyale yol açar. Ancak günlük yüzde fiyat sıçrama / split glitch yüzdesi ana şartnamede sayısal eşik olarak tanımlanmamıştır (`80A.4` yalnızca "eksik bar, bölünme/temettü düzeltme hatası veya 24 saatten eski temel veri" der).
5. **Önerilen çözüm doğrulaması:** `md["available_at"] > now` ve `isinstance(..., bool)` reddi mevcut şartnamenin (`76.9` PIT ilkesi) doğrudan sonucudur ve belirsiz parametre uydurmaz. Buna karşılık sabit bir `%X` fiyat sıçrama eşiği (ör. `%30` vs `%50`) şartnamede tanımlı olmadığından keyfi sayı uydurmak `Bölüm 6` ilkesine aykırı olur.
6. **Düzeltilmiş hüküm:** `EK-G.3` Data Sanity Guard bloğuna `md["available_at"] > now` PIT kontrolü (ISO string ve `datetime` destekli) ile `bool` tip koruması eklendi. Kesin günlük fiyat sıçrama/split glitch yüzde eşiği `Açık Konu (AK-07)` olarak bırakıldı.
7. **Etkilenen diğer bölümler:** `80A.4`, `EK-G.3`, `EK-H`
8. **Son karar ve gerekçe:** **`DOĞRULANDI`** *(PIT ve tip koruması REV-C ile eklendi; tanımsız fiyat sıçrama yüzde eşiği keyfi uydurulmayıp Açık Konu'ya alındı.)*

### V8-15 — `test_asymmetric_tpsl_disabled_preserves_v621_outputs` fail (`20.31 != 19.52`) + `crowding×10` magic number
1. **Bulgu no:** `V8-15` (`§5.5`, `§6.12`, `§11.3`, `A3-02`, `A4-01`, `Z-14`)
2. **İlgili bölüm/alt başlık:** `Bölüm 76.11.0`, `Bölüm 78A.4`, `Bölüm 78A.8`, `EK-F`, `EK-G.3` (`compute_volume_inst_score`), `EK-G.5`
3. **Mevcut hüküm/formül:** `EK-G.3` `compute_volume_inst_score` içinde `crowding_score` varsa `score += np.clip(crowding_score, 0, 1) * 10.0` (asimetrik mod kapalıyken dahi) eklenmekte; buna karşın `EK-G.5` `test_asymmetric_tpsl_disabled_preserves_v621_outputs` testindeki `_v621_reference_exit_risk` bu terimi eklemediği için `20.31 != 19.52` hatası alınmaktadır (çünkü `s_volume_inst` katkısı eklenince ağırlıklar değişip `0.22 * (14+3)*...` sapmaktadır).
4. **Sorunun nedeni:** `78A.8` yalnızca "Crowding_Score `S_Volume/Inst` içinde girdi olarak kullanılabilir" demekte, `10.0` katsayısını veya asimetrik mod kapalıyken bunun kapatılıp kapatılmayacağını belirlememektedir. Envanter bu bulgunun çözümünü (`10.0`'ı `EK-F`'e mi ekleyelim yoksa kapalıyken sıfırlayalım mı) açıkça **Proje Sahibi Açık Sorusu #5** olarak bırakmıştır.
5. **Önerilen çözüm doğrulaması:** İki seçenek de analiz mantığını ve backtest referansını etkilediğinden (`Bölüm 6`: belirsiz konuda keyfi değer uydurma), şartnameyi tek taraflı değiştirip sahte `31/31 PASS` üretmek yanlış olur.
6. **Düzeltilmiş hüküm:** `78A.8` ve `EK-G.5` test başlığına `V8-15` uyumsuzluğunun açık konu olduğu ve `30/31 passed, 1 failed` sonucunun `V8-15` nedeniyle oluştuğu açıkça işlendi; kesin katsayı/flag kararı `AK-03` altında proje sahibine bırakıldı.
7. **Etkilenen diğer bölümler:** `78A.8`, `EK-E.3.2`, `EK-G`, `EK-G.5`
8. **Son karar ve gerekçe:** **`KISMEN DOĞRULANDI`** *(Hata ve `20.31 != 19.52` fail bizzat doğrulandı; ancak kesin politika seçimi proje sahibi onayı gerektirdiği için `EK-G.3`/`G.5` keyfi değiştirilmedi.)*

### V8-16 — `test_min_edge_safety_margin_asymmetric` eksikliği & 100 örneklemli çıktı regresyon boşluğu
1. **Bulgu no:** `V8-16` (`§5.5`, `§6.20`, `§11.1`, `A3-03`, `Z-17`)
2. **İlgili bölüm/alt başlık:** `Bölüm 81A.2` (L5575, L5590), `Bölüm 85.1`, `EK-E.3.2`, `EK-G.5`
3. **Mevcut hüküm/formül:** `81A.2` 20 REV-A testi listeler; ancak `test_min_edge_safety_margin_asymmetric` AL motoru/scoring testi olduğu için `EK-G.5`'te yoktur (31 testin 19'u REV-A + 6 çekirdek + 6 REV-B). Ayrıca `test_regression_v621_decision_id_stable` yalnızca 4 girdi (`position_id|close|atr14|regime`) hash'i doğrulamakta, çıktıları (`action`, `Q_final`, `new_stop`) kontrol etmemektedir. `85.1` ve `EK-E.3.2` ise sanki yalnızca "4 birim testi" varmış gibi yazıyordu.
4. **Sorunun nedeni:** Şartnamedeki test sayıları (`4` / `20` / `24+` / `31`) birbiriyle çelişiyordu ve `scoring_engine.py` olmadığı için `test_min_edge_safety_margin_asymmetric`'in mevcut olduğu izlenimi doğuyordu.
5. **Önerilen çözüm doğrulaması:** Şartnamede test sayılarının gerçek duruma (`31` statik prototip testi + `1` eksik AL kapısı testi = `scoring_engine.py` aşamasında tamamlanacak) göre düzeltilmesi tutarlılığı sağlar; yeni `scoring_engine.py` testi ise kapsam dışıdır.
6. **Düzeltilmiş hüküm:** `85.1`, `EK-E.3.2` ve `EK-G` başlığı "31 statik prototip testi (`test_min_edge_safety_margin_asymmetric` eksik — `scoring_engine.py` ile tamamlanacak)" olarak güncellendi; `81A.2`'deki `test_min_edge_safety_margin_asymmetric` satırına eksik durum notu eklendi.
7. **Etkilenen diğer bölümler:** `81A.2`, `85.1`, `EK-E.3.2`, `EK-G`
8. **Son karar ve gerekçe:** **`KISMEN DOĞRULANDI`** *(Test sayısı çelişkisi ve eksik test kaydı şartnamede düzeltildi; eksik `scoring_engine` ve 100-çıktı regresyon testinin kodlanması `KAPSAM DIŞI` / `AK-08` olarak ayrıldı.)*

### V8-17 — Walk-Forward Backtest & 4'lü Ablation (`A/B/C/D`) hiç çalıştırılmadı
1. **Bulgu no:** `V8-17` (`§5.12`, `§11.4`)
2. **İlgili bölüm/alt başlık:** `Bölüm 81`, `Bölüm 81A.4`, `Bölüm 85.1`
3. **Mevcut hüküm/formül:** `Bölüm 81A.4` 4 varyantlı (A/B/C/D) Walk-Forward (9IS/3OOS) ve `MaxDD <= %20`, `PF >= 1.25`, `PPR >= 0.60`, `PBO < 0.50`, `DSR >= 0` kapıları şart koşar; ancak `backtest_engine.py` ve PIT OHLCV verisi yoktur.
4. **Sorunun nedeni:** Tarihsel yürütme yapılmadan Faz-2 kapısı açılmış gibi görülmemelidir.
5. **Önerilen çözüm doğrulaması:** Şartname bu modülü `SPECIFIED_NOT_IMPLEMENTED` koruduğu sürece Faz-2/Faz-3 kilitleri kapalı kalır; backtest koşumu bu metin revizyonunda yapılamaz.
6. **Düzeltilmiş hüküm:** Tüm faz ve ablation kapıları kilitli korundu; `EK-E.3.2` ve `86.4` sahte `IMPLEMENTED` etiketleri temizlendi.
7. **Etkilenen diğer bölümler:** `81A`, `85.1`, `86.4`, `EK-E.3.2`
8. **Son karar ve gerekçe:** **`KAPSAM DIŞI`** *(Gerçek PIT veriyle yazılım koşumu gerektirmektedir; `AK-08`'e eklendi.)*

### V8-18 — `PaperTradingGate` bellek içi kalıcılık + `1 - score/200` kalite metriği + `max_signals=100`
1. **Bulgu no:** `V8-18` (`§6.6`, `§6.19`, `A3-01`, `A4-02`, `Z-08`)
2. **İlgili bölüm/alt başlık:** `Bölüm 85.1`, `EK-G.4b` (`PaperTradingGate`), `EK-G.4c` (`run_sat_step`)
3. **Mevcut hüküm/formül:** `EK-G.4b` tamamen bellek içi (`set`/`list`) çalışır. `EK-G.4c` L8236 `quality = 1.0 - (decision.exit_risk_score / 200.0)` formülünü kullanır (`score = 65..100` olan meşru TRIM/EXIT sinyallerinde kalite `0.675..0.50` düşerek `avg_quality >= 0.70` eşiğini ihlal eder). Ayrıca `max_signals=100` sonrası `record_signal`'ın kalıcı `False` üretmesi `85.1`'de tanımlı değildir.
4. **Sorunun nedeni:** Yüksek riskli pozisyonu başarıyla `TRIM`/`EXIT` eden motorun cezalandırılması matematiksel bir kusurdur; ancak yerine hangi ölçütün (ör. gerçekleşmiş MFE/MAE sonrası PCR veya sinyal doğruluk skoru) konulacağı şartnamede karara bağlanmamıştır.
5. **Önerilen çözüm doğrulaması:** Bellek içi kısıt ve `1 - score/200` + `max_signals=100` belirsizliği doğrudur; fakat envanterin de belirttiği gibi (*Proje Sahibi Açık Sorusu #2*) yeni bir kalite formülü icat edilmeden önce karar alınmalıdır.
6. **Düzeltilmiş hüküm:** `85.1`'e `PaperTradingGate`'in prototip aşamasında bellek içi olduğu ve `1 - Exit_Risk_Score/200` kalite formülü ile `max_signals=100` pencere politikasının Açık Konu (`AK-02`) olduğu eklendi; `EK-G.4b` `LIVE_EXECUTION_UNLOCK_READY` döndürecek şekilde izole edildi.
7. **Etkilenen diğer bölümler:** `85.1`, `EK-G.4b`, `EK-E.3.2`
8. **Son karar ve gerekçe:** **`KISMEN DOĞRULANDI`** *(Hatalı formül ve kalıcılık boşluğu doğrulandı; kalıcı DB tasarımı kapsam dışı, yeni kalite metriği ise proje sahibi kararına bırakıldı.)*

### V8-19 — `WATCH` stop daraltma (`M×0.80`) ve `pos.status = "WATCH"` kalıcılaşmaması
1. **Bulgu no:** `V8-19` (`§5.3`, `§6.11`, `A4-05`, `Z-13`)
2. **İlgili bölüm/alt başlık:** `Bölüm 76.11.2`, `Bölüm 80A.2`, `EK-G.3` (`SellEngine.evaluate`)
3. **Mevcut hüküm/formül:** `76.11.2` ve `80A.2` `WATCH` durumunda stop çarpanı `M`'nin `%20` daraltılmasını (`M × 0.80`) ve `current_status = WATCH` yazılmasını şart koşar. Buna karşın `EK-G.3` L7960–7961 `action = "WATCH"` üretiyor, ancak ne `eff_m`'yi `0.80` ile çarparak `ce_stop` / `new_stop`'u sıkılaştırıyor ne de `pos.status = "WATCH"` yapıyordu.
4. **Sorunun nedeni:** `WATCH` durumunun koruyucu stop sıkılaştırması kodda tamamen etkisiz kalmaktaydı.
5. **Önerilen çözüm doğrulaması:** `action == "WATCH"` seçildiğinde `eff_m = eff_m * 0.80` ile yeniden Chandelier Exit hesaplanıp `max(prev_stop, pf_stop, ce_watch, struct_stop)` alınması stop monotonluğunu (%100 korur) bozmadan stopu daraltır; yalnızca `pos.status == "HOLD"` iken `"WATCH"` atanması `ACTIVE_TRIMMED_*` durumlarının ezilmesini önler.
6. **Düzeltilmiş hüküm:** `EK-G.3` `SellEngine.evaluate()` içine `WATCH` daraltması (`eff_m * 0.80` + monoton `max`) ve `if pos.status == "HOLD": pos.status = "WATCH"` eklendi. `EK-G.5` ve ek REV-C testinde doğrulandı.
7. **Etkilenen diğer bölümler:** `EK-G.3`, `EK-H`
8. **Son karar ve gerekçe:** **`DOĞRULANDI`** *(Monotonluk korunarak `WATCH` sıkılaştırması ve statü geçişi REV-C ile uygulandı.)*

### V8-20 — `±3` histerezis bandının `EK-G.3`'te uygulanmaması
1. **Bulgu no:** `V8-20` (`Z`/`A3`/`v7`)
2. **İlgili bölüm/alt başlık:** `Bölüm 76.11.2` (L3841), `Bölüm 77A Adım 9` (L4139), `EK-G.2`, `EK-G.3`
3. **Mevcut hüküm/formül:** `76.11.2` ve `77A` eşik çevresinde ±3 puanlık histerezis (whipsaw önleme) kuralı koyar; ancak `PositionState` (`80A.1` ve `EK-G.2`) geçmiş aksiyon eşiğini/histerezis durumunu tutan kalıcı bir alan tanımlamaz ve `EK-G.3` yalnızca statik eşik karşılaştırması yapar.
4. **Sorunun nedeni:** Mevcut `PositionState` tablosunda önceki `Exit_Risk_Score` veya önceki aksiyon bandı saklanmadan `Score 70 -> 68 -> 62` geçişi deterministik olarak kodlanamaz (aksiyon `ACTIVE_TRIMMED_25` olsa dahi `last_exit_risk_score` veya `hysteresis_band_active` alanı şemada yoktur).
5. **Önerilen çözüm doğrulaması:** Rastgele yeni bir DB kolonu uydurmak yerine bunun şema kararına bağlanması `Bölüm 6` ilkesine uygundur.
6. **Düzeltilmiş hüküm:** `76.11.2` ve `77A` metni korundu; `EK-G.3` prototipinde histerezis bandının uygulanabilmesi için gereken kalıcı `PositionState` alan tasarımı `AK-05` Açık Konusu'na eklendi.
7. **Etkilenen diğer bölümler:** `80A.1`, `EK-G.2`, `EK-G.3`
8. **Son karar ve gerekçe:** **`KISMEN DOĞRULANDI`** *(Eksiklik gerçektir; ancak `PositionState` şemasında eksik kalıcı durum alanı bulunduğundan Faz-1 şema sözleşmesi kararı gerektirir.)*

### V8-21 — `EOD` modunda `liquidity_confidence_level = "INFERRED"` hatası
1. **Bulgu no:** `V8-21` (`§5.4`, `§6.14`, `A4-06`, `Z-16`)
2. **İlgili bölüm/alt başlık:** `Bölüm 79B.4` tablosu (L5109 / REV-C L5147), `EK-G.3` (`SellEngine.evaluate`)
3. **Mevcut hüküm/formül:** `79B.4` "`EOD` (gün içi veri yoksa): `Wick_Penetration_60d = None`, `Spread_avg = None` → `liquidity_confidence_level = 'UNKNOWN'`" şart koşar. Ancak `EK-G.3` L7814–7821 `data_mode == "EOD"` iken `cfg["intraday_data_available"]` varsayılan `True` kaldığında `wick_pct=None, spread_pct=None` olsa bile `liq_conf = "INFERRED"` atamaktaydı.
4. **Sorunun nedeni:** `79B.4` tablosunun açık hükmü ile `EK-G.3` kodu çelişmekteydi.
5. **Önerilen çözüm doğrulaması:** `data_mode == "EOD" and wick_pct is None and spread_pct is None` (veya `not intraday_avail`) durumunda `liq_conf = "UNKNOWN"` ve `asym_active = False` atanması `79B.4` ile %100 uyumludur; mevcut `test_eod_fallback_disables_wick_spread` testi de geçmeye devam eder.
6. **Düzeltilmiş hüküm:** `EK-G.3` güncellenerek `EOD` + eksik `wick_pct`/`spread_pct` halinde her zaman `liquidity_confidence_level = "UNKNOWN"` atanması sağlandı; stdlib testinde doğrulandı.
7. **Etkilenen diğer bölümler:** `EK-G.3`, `EK-H`
8. **Son karar ve gerekçe:** **`DOĞRULANDI`** *(Şartname `79B.4` ile gömülü kod tam uyumlu hale getirildi.)*

### V8-22 — `BASE_CFG` yalnızca 2 rejim tanımlıyor; 4 rejimde `KeyError` riski
1. **Bulgu no:** `V8-22` (`§5.10`, `§6.15`, `§11.2`, `A4-10`, `A4-12`, `Z-17`)
2. **İlgili bölüm/alt başlık:** `Bölüm 76.11.1`, `EK-F`, `EK-G.3` (`SellEngine.evaluate`), `EK-G.5` (`BASE_CFG`)
3. **Mevcut hüküm/formül:** `EK-F` 6 rejim (`RISK_ON`, `NEUTRAL`, `TRANSITION`, `HIGH_VOLATILITY`, `RISK_OFF`, `CRISIS_STRESS`) tanımlarken `EK-G.5` `BASE_CFG["sat"]["regime_params"]` yalnızca 2 rejim (`RISK_ON`, `RISK_OFF`) içeriyordu ve `EK-G.3` `self.sat["regime_params"][regime]` ile korumasız erişim yapıyordu (`CHAD` "Doğrulanmadı" demişse de statik olarak `KeyError` kesindir).
4. **Sorunun nedeni:** Eksik fixture nedeniyle 4 rejim hiç test edilememekteydi ve üretim konfigürasyonundan bilinmeyen rejim gelirse motor çökmektedir.
5. **Önerilen çözüm doğrulaması:** `BASE_CFG`'ye `EK-F` ile birebir uyumlu 6 rejimin tamamı + `kill_switch_regime_override` eklenmesi tüm rejimleri test edilebilir kılar; `SellEngine.evaluate` içinde bilinmeyen rejimin sessiz fallback yerine güvenli hata/kontrol üretmesi ise kontrat seçimi gerektirir (ancak `BASE_CFG` + KS override tam 6 rejimi kapsar).
6. **Düzeltilmiş hüküm:** `EK-G.5` `BASE_CFG` sözlüğüne `EK-F`'teki tüm 6 rejim (`NEUTRAL`, `TRANSITION`, `HIGH_VOLATILITY`, `CRISIS_STRESS` dahil) ve `kill_switch_regime_override` eklendi; 6 rejimin tamamında `SellEngine.evaluate` doğrulandı.
7. **Etkilenen diğer bölümler:** `EK-G.5`, `EK-H`
8. **Son karar ve gerekçe:** **`KISMEN DOĞRULANDI`** *(`CHAD`'in "Doğrulanmadı" iddiasının aksine `KeyError` açığı doğrulandı ve `BASE_CFG` 6 rejimle tamamlandı; geçersiz rejim string'inde exception vs fallback seçimi Faz-1 sözleşme kapsamındadır.)*

### V8-23 — `PositionState` (`12/6/4`), `SatDecision` (`17/9/11`) & `EK-F` 34 Audit alanı şema uyumsuzluğu
1. **Bulgu no:** `V8-23` (`§6.23`, `Z-01`, `v7 6.2–6.3`)
2. **İlgili bölüm/alt başlık:** `Bölüm 77A` (JSON/çıktı alanları), `Bölüm 80A.1` (`PositionState`), `Bölüm 80A.6`, `EK-F` (`audit_trail_sat:`), `EK-G.2`, `EK-G.3`
3. **Mevcut hüküm/formül:** `80A.1` domain şeması `32+1=33` alan sayarken `EK-G.2` `24` alan, `77A` çıktı şeması `29` alan sayarken `EK-G.3` `SatDecision` `23` alan, `EK-F` `audit_trail_sat` ise `34` alan listeler. `80A.6` docstring'i ise `15 kolon` / `OPEN | CLOSED` diyerek tamamen uyumsuzdu.
4. **Sorunun nedeni:** Alan isimleri (`current_stop_level` vs `current_stop`, `highest_price_since_entry` vs `highest_high_since_entry` vb.) şartname tabloları ile prototip sınıfları arasında tam hizalı değildir.
5. **Önerilen çözüm doğrulaması:** `80A.6` API kontratını `EK-G.2`'nin gerçek `24` alanına eşitlemek ve `80A.1`'e `intraday_breach_timestamps` ile açık şema eşleme notu düşmek mevcut 31 testi kırmadan tutarlılık sağlar; 33↔24 ve 29↔23 tam isim tekilleştirmesi ise ortak `schemas/` paketi oluşturulurken tüm referansları birlikte değiştirmeyi gerektirir.
6. **Düzeltilmiş hüküm:** `80A.6` tamamen `EK-G.2`'nin `24` alanına, `HOLD|WATCH|...` `STATUS_ENUM`'una ve `add_business_days` imzasına göre güncellendi; `80A.1`'e `intraday_breach_timestamps` ve şema eşleme notu eklendi; `SatDecision` + 34 audit alanının tek kanonik `schemas/` birleştirmesi `AK-05` Açık Konusu'na alındı.
7. **Etkilenen diğer bölümler:** `80A.1`, `80A.6`, `EK-G.2`, `EK-G.3`, `EK-H`
8. **Son karar ve gerekçe:** **`KISMEN DOĞRULANDI`** *(`80A.6`↔`EK-G.2` uyuşmazlığı çözüldü; tam domain-kod şema birleştirmesi Faz-1 `schemas/` kararına bırakıldı.)*

### V8-24 — Eksik teslimatlar: `A1 JSON`, `A4` ham scriptler, `A3` ana rapor, `A2` 1. tur & canlı makro
1. **Bulgu no:** `V8-24` (`§3`)
2. **İlgili bölüm/alt başlık:** — *(Depo dosya arşivi / ajan raporları; ana şartname dışı)*
3. **Mevcut hüküm/formül:** GitHub deposundaki eksik ajan raporlarına ilişkindir.
4. **Sorunun nedeni:** Araştırma/denetim arşivi eksikliği ana şartname metninde düzenlenemez.
5. **Önerilen çözüm doğrulaması:** Görev sınırı (`Bölüm 3`) ajan belgelerini/raporlarını değiştirmeyi yasaklar.
6. **Düzeltilmiş hüküm:** Ana şartname dışı araştırma arşivi eksiği olarak `AK-08`'e not edildi.
7. **Etkilenen diğer bölümler:** Yok (ana şartname dışı)
8. **Son karar ve gerekçe:** **`KAPSAM DIŞI`** *(Repo dosya tamamlama sürecine aittir.)*

### V8-25 — `A1` Kimi sayım (`29/13/3` vs `27/11/7` vs `43` vs `26/11/8`), `ACHR`/`RUN`/`ACCV`/`BWA` ve `41/42/45/46` evren çelişkisi
1. **Bulgu no:** `V8-25` (`§5.8`, `§6.21`, `§9.1–9.2`, `A4-14a`)
2. **İlgili bölüm/alt başlık:** `Bölüm 76.7` (Evren Boyutu = `40–60`, `MIN_PRICE = $5`), yeni eklenen `Bölüm 76.7.1`, `Bölüm 76.9` (`UNVERIFIED` veri kuralı)
3. **Mevcut hüküm/formül:** `KIMI_CALISMASI` içindeki sayım/küme hataları ajan raporundadır; ancak ana şartnamede `UNIVERSE_SIZE (40–60)` ile kullanıcı izleme listesi ve `New World Radar (NWR)` tematik listesi arasındaki sınırlar ve `UNVERIFIED` sembollerin işlem görmemesi tek bir alt başlıkta netleştirilmemişti.
4. **Sorunun nedeni:** İzleme listesi (`41` vs `42`) ile toplam araştırma evreni (`45` vs `46`) ve `NWR` (`19` şirket) karıştırıldığında AL sinyali ve kapsama sayıları bozulmaktadır.
5. **Önerilen çözüm doğrulaması:** Şartnameye `Bölüm 76.7.1` eklenerek portföy + aktif izleme listesinin `40–60` ana evren içinde yer aldığı, `NWR`'nin ayrı tematik/makro girdi olup AL sinyali üretemeyeceği, `$5` altı (`ACHR`, `TE`) ve `UNVERIFIED` kayıtların kesin veri gibi kullanılamayacağı bağlayıcı kurala çevrildi. Kimi raporundaki satır düzeltmesi ise kapsam dışıdır.
6. **Düzeltilmiş hüküm:** `Bölüm 76.7.1` şartnameye eklendi; kesin sembol listesi (`41/42/45/46`) mutabakatı `AK-06`'ya bırakıldı.
7. **Etkilenen diğer bölümler:** `Bölüm 76.7`, `Bölüm 76.7.1`, `EK-H` *(ve sonraki aşamada `A1` Kimi raporu)*
8. **Son karar ve gerekçe:** **`KAPSAM DIŞI`** *(Ajan raporu sayım hatası `A1` kapsamındadır; şartname tarafındaki evren/NWR/UNVERIFIED ayrım ilkesi `76.7.1` ile tamamlandı.)*

### V8-26 — `GOOGL` SEC 8-K, `SKHY` SEC F-1/20-F (ADS/EPS), `TE`/`NATL` kimlik & `DDOG` Q3 doğrulaması
1. **Bulgu no:** `V8-26` (`§9.4`, `A4-14c/d`)
2. **İlgili bölüm/alt başlık:** `Bölüm 76.7.1` (doğrulanmamış şirket bilgisi yasağı), `Bölüm 76.9` (PIT/birincil kaynak ilkesi)
3. **Mevcut hüküm/formül:** Canlı SEC/EDGAR terminali gerektiren şirket finansalları incelemesidir.
4. **Sorunun nedeni:** Ana şartname kodlama/şirket araştırma raporunu barındırmaz; birincil SEC teyidi olmadan finansal verilerin kesin kabul edilmemesi gerekir.
5. **Önerilen çözüm doğrulaması:** Canlı SEC doğrulaması mümkün olmadığı için bu veriler `UNVERIFIABLE` / Açık Konu olarak işaretlenmeli ve `76.7.1`'de doğrulanmamış bilginin kesin kabul edilmeyeceği kuralı yazılmalıdır.
6. **Düzeltilmiş hüküm:** `Bölüm 76.7.1`'de `UNVERIFIED` / birincil kaynaksız şirket verisinin karar girdisi yapılamayacağı şart koşuldu; `GOOGL`/`SKHY`/`DDOG`/`TE`/`NATL` SEC doğrulaması `AK-06`'ya aktarıldı.
7. **Etkilenen diğer bölümler:** `Bölüm 76.7.1`
8. **Son karar ve gerekçe:** **`KAPSAM DIŞI`** *(Canlı SEC/EDGAR erişimi ve `A1` güncellemesi gerektirir.)*

### V8-27 — Şartname hijyeni (`0.64`, `TRIM_75_THRESHOLD=92`, `R_max`/`0.95`, `%73`, `77A` α=0.80 & collar, `86.2` `tc_util`)
1. **Bulgu no:** `V8-27` (`§7` maddeleri `1–12`, `A4-13`, `Z-21`)
2. **İlgili bölüm/alt başlık:** `76.11.2`, `76.11.3`, `76.11.5`, `76.11.6`, `77 Adım 5`, `77A Adım 4/7/9 & JSON`, `79A.2`, `85.1`, `86.2`, `86.3`, `EK-F`
3. **Mevcut hüküm/formül:**
   - `76.11.6`: `0.28 + 0.24 + 0.10 = 0.62` olmasına rağmen 3 yerde payda `0.64` yazılmıştı.
   - `EK-F` L6690–6691: hem `TRIM_75_THRESHOLD: 92` hem `EXIT_THRESHOLD: 92` yazıyordu.
   - `76.11.2`, `77A`, `79A.2`, `85.1`: `76.11.3`'te REV-B ile yürürlükten kaldırıldığı ilan edilen `R_max >= %20/%40` ve `0.95` `CRISIS_STRESS α` kalıntıları hâlâ aktif hüküm gibi yazılıydı.
   - `77 Adım 5`: Opsiyonel `%5` düşülünce `%93` (doğrusu `%95`), Teknik (`%25`) de düşülünce `%73` (doğrusu `%70 < %80`) hatalı aritmetik içeriyordu.
   - `77A Adım 9`: `Intraday_Collar_Breach = true VEYA >= 2 -> EXIT` yazarak ilk ihlalde `EXIT` veriyordu (`80.5`/`EK-G.3`: 1. ihlal=`WAIT`, `>= 2`=`EXIT`).
   - `77A JSON`: `sat_profit_floor_alpha = 0.60` seçerken açıklama `alpha = 0.80`, `profit_floor = 89.80` (`0.80` ile yanlış hesaplanmış ve Chandelier `91.20`'den düşük olmasına rağmen stop `89.80` yazılmış!) taşıyordu (`0.60` ile doğru hesap: `68.40 + 0.60 * (100.10 - 68.40) = 87.42`, `max(87.42, 91.20) = 91.20`, `r_gain = (100.10 - 68.40)/(68.40 - 60.40) = 3.9625`).
   - `76.11.5`, `86.2`, `86.3`: `tc_util` ve `net_ret_adv` dual kapısı eksikti (`U_j - U_i > TC + Δ_hurdle` kalıntısı).
4. **Sorunun nedeni:** Şartnamenin önceki revizyonlarından kalan aritmetik, eşik çarpışması ve yarım yama güncellemeleri doğrudan otomatik kod üretimini ve karar mantığını bozuyordu.
5. **Önerilen çözüm doğrulaması:**
   - `0.28/0.62 = 0.451613`, `0.24/0.62 = 0.387097`, `0.10/0.62 = 0.161290`, toplam = `1.000000`.
   - `EK-F` alt eşik düzeni: `HOLD [0,50)`, `WATCH [50,65)`, `TRIM_25 [65,75)`, `TRIM_50 [75,85)`, `TRIM_75 [85,92)`, `EXIT [92,100]` → `HOLD_MAX_EXCLUSIVE: 50`, `WATCH_THRESHOLD: 50`, `TRIM_25_THRESHOLD: 65`, `TRIM_50_THRESHOLD: 75`, `TRIM_75_THRESHOLD: 85`, `EXIT_THRESHOLD: 92`.
   - `77 Adım 5`: `100% - 5% = 95%`, `95% - 25% = 70% < 80%`.
   - `77A JSON`: `alpha = 0.60` → `profit_floor = 87.42`, `chandelier = 91.20`, `active_stop = max(87.42, 91.20) = 91.20`.
   - `76.11.5`/`86.2`/`86.3`: `U_j - U_i > tc_util + Δ_hurdle` **VE** `net_ret_adv > hurdle_ret` (`EK-G.4a` ile %100 uyumlu).
6. **Düzeltilmiş hüküm:** Yukarıdaki tüm 7 alt kalem `ARFEZ_AI_MASTER_SPEC_v6.2.1_REV-C.md` metnine eksiksiz işlendi; `r_max_current` yalnızca `80A.1` ve `77A` JSON bilgi/telemetri alanı olarak korundu (kural/tetik olarak kaldırıldı).
7. **Etkilenen diğer bölümler:** `76.11.2`, `76.11.3`, `76.11.5`, `76.11.6`, `77`, `77A`, `79A.2`, `80A.1`, `85.1`, `86.2`, `86.3`, `EK-F`, `EK-H`
8. **Son karar ve gerekçe:** **`DOĞRULANDI`** *(Şartname içi tüm doğrulanmış sayısal ve mantıksal hijyen sorunları REV-C ile temizlendi.)*

### V8-28 — `TRIM_25` cooldown çelişkisi (`1` vs `5` iş günü) & `80A.6` docstring (`15 vs 24` kolon, `OPEN` vs `HOLD`, iş günü)
1. **Bulgu no:** `V8-28` (`§7.7`, `§7.12`)
2. **İlgili bölüm/alt başlık:** `76.11.4`, `77A` JSON, `80A.2`, `80A.3`, `80A.6`, `85.1`, `EK-F`, `EK-G.2`
3. **Mevcut hüküm/formül:** `EK-F`, `76.11.4`, `80A.3` tablosu ve `EK-G.5` `TRIM_25_COOLDOWN_DAYS = 1` NYSE iş günü derken; `80A.2` ve `85.1` `5 iş günü`, `77A` JSON örneği `2026-12-09` (5 iş günü) yazıyordu. Ayrıca `80A.3` koşulu `Exit_Risk_Score` üst sınırını eksik bırakıyordu ve `80A.6` `15 kolon`/`OPEN | CLOSED`/`timedelta(days=...)` yazıyordu.
4. **Sorunun nedeni:** Cooldown süresiyle ilgili aynı anda iki farklı sayı bulunması ve `80A.6` kontratının `EK-G.2`'den kopuk olması uygulama tutarlılığını bozar.
5. **Önerilen çözüm doğrulaması:** Tek kanonik parametre kaynağı olan `EK-F` ve `76.11.4` değerine (`1 NYSE iş günü`, `2026-12-02` + 1 iş günü = `2026-12-03`) çekmek mevcut tüm testleri (`EK-G.5`) korur; ancak nihai ürün politikası (`1` vs `5` iş günü) envanter Açık Soru #5 olarak göründüğünden ayrıca onay maddesi bırakılmalıdır. `80A.3` cooldown kalkanının `Exit_Risk_Score < EXIT_THRESHOLD (92)` olarak yazılması `EK-G.3` (`action != "EXIT"`) ve `80A.3` metniyle uyumludur.
6. **Düzeltilmiş hüküm:** `80A.2`, `85.1` ve `77A` JSON `1 NYSE iş günü` (`2026-12-03`) olarak `EK-F` ile tekilleştirildi; `80A.3` `Exit_Risk_Score < EXIT_THRESHOLD (92)` yapıldı; `80A.6` `EK-G.2`'nin `24` kolon/`HOLD`/`add_business_days` imzasına güncellendi; `1 vs 5` nihai ürün onayı `AK-04`'te işaretlendi.
7. **Etkilenen diğer bölümler:** `77A`, `80A.2`, `80A.3`, `80A.6`, `85.1`, `EK-H`
8. **Son karar ve gerekçe:** **`DOĞRULANDI`** *(Şartname `EK-F` kanonik kaynağıyla tekilleştirildi; ürün onayı `AK-04`'te kayıt altına alındı.)*

### V8-29 — `PYRAMID_CANDIDATE` etiketi Bölüm 77'de tanımsız & `EK-G.3` magic number'lar
1. **Bulgu no:** `V8-29` (`§6.10`, `§6.24`, `Z-12`, `A4-11`, `v7 6.5–6.7`)
2. **İlgili bölüm/alt başlık:** `Bölüm 77 Adım 13`, `EK-F`, `EK-G.3` (L7838, L7921–7928, L8002), `EK-G.4c` (L8197)
3. **Mevcut hüküm/formül:** `EK-G.4c` L8197 açık pozisyonda AL skoru yüksekse `PYRAMID_CANDIDATE` döndürmekte, oysa `Bölüm 77 Adım 13` yalnızca `BUY_CANDIDATE`, `BUY_CANDIDATE (PULLBACK)`, `WAIT`, `NO_BUY` tanımlamaktadır. Ayrıca `EK-G.3` `0.999` (`high_t > stop * 0.999` mi yoksa `<=` mi), `1.15` (`target * 1.15`), `0.015` (breakeven+1.5% mi %2 mi), `50M`, `100 - score * 0.5` gibi `EK-F`'te bulunmayan sabitleri gömmüştür.
4. **Sorunun nedeni:** `Bölüm 77`'ye dokunmama ilkesi ve keyfi eşik üretmeme kuralı gereği `PYRAMID_CANDIDATE` etiketi veya magic number taşıma işi mimari karar gerektirmektedir.
5. **Önerilen çözüm doğrulaması:** Envanterin sunduğu iki seçenekten (`PYRAMID_CANDIDATE`'ı `77`'ye eklemek vs `BUY_CANDIDATE (PULLBACK)` döndürmek) hangisinin seçileceği ve sabitlerin konfigürasyona açılması karar gerektirir.
6. **Düzeltilmiş hüküm:** `Bölüm 77`'nin çekirdek etiket matrisi dokunulmadan korundu; `PYRAMID_CANDIDATE` ile `EK-G.3` magic number'larının tekilleştirilmesi `AK-05` Açık Konusu'na alındı.
7. **Etkilenen diğer bölümler:** `Bölüm 77`, `EK-F`, `EK-G.3`, `EK-G.4c`
8. **Son karar ve gerekçe:** **`KISMEN DOĞRULANDI`** *(Uyumsuzluk tam olarak doğrulandı; ancak çekirdek AL matrisini ve `EK-G` test sabitlerini etkileyen politika seçimi proje sahibi kararına bırakıldı.)*

### V8-30 — `EK-E.3.2`, `86.4`, `A0`, `A7` içindeki yanlış `IMPLEMENTED` statüleri
1. **Bulgu no:** `V8-30` (`§8.2`)
2. **İlgili bölüm/alt başlık:** `Bölüm 85.5`, `Bölüm 86.4`, `EK-E.3.1`, `EK-E.3.2`, `EK-G` *(ve repo dışı `A0`, `A7`)*
3. **Mevcut hüküm/formül:** `EK-E.3.2` ve `86.4` `rotation_engine.py`, `gates.py`, `pipeline.py`, `test_sat_v621.py` ve `ROTATION_FAZ_1/2_STATUS` kalemlerini `IMPLEMENTED` olarak işaretlerken; `portfolio_state_store.py` ve `sell_engine.py` `EK-G`'de bulunmasına rağmen `SPECIFIED_NOT_IMPLEMENTED` kalmıştı.
4. **Sorunun nedeni:** Ayrı `.py` ve CI test kanıtı olmayan gömülü prototiplere `IMPLEMENTED` denmesi "Sistem statüleri" kuralına (Bölüm 5.J) doğrudan aykırıdır.
5. **Önerilen çözüm doğrulaması:** `Bölüm 85.5` ve `EK-E.3.1` statü tanımına `SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED` ara statüsü eklenerek tüm `EK-G` modülleri ve `86.4` bu statüye çekildi.
6. **Düzeltilmiş hüküm:** `85.5`, `86.4`, `EK-E.3.1`, `EK-E.3.2` ve `EK-G` girişindeki tüm statüler `SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED` olarak düzeltildi; 7 gerçek eksik modül `SPECIFIED_NOT_IMPLEMENTED` korundu. `A0`/`A7` belgeleri sonraki senkronizasyon adımına bırakıldı.
7. **Etkilenen diğer bölümler:** `Kapak`, `85.5`, `86.4`, `EK-E.3.1`, `EK-E.3.2`, `EK-G`, `EK-H`
8. **Son karar ve gerekçe:** **`DOĞRULANDI`** *(Ana şartnamedeki tüm yanıltıcı `IMPLEMENTED` etiketleri REV-C ile kaldırıldı.)*

### V8-31 — `CLOUDE` (`A4` vs `A7` Red Team) ve `A0–A7` "ajan vs modül" terminoloji belirsizliği
1. **Bulgu no:** `V8-31` (`§8.1`, `§8.3`, `A4-16`)
2. **İlgili bölüm/alt başlık:** — *(Şartname `Bölüm 50` yalnızca 4 LLM ajanı tanımlar; sorun `A0–A7` görev belgeleri, `CLOUDE_PROMPT` ve `Kontrol Raporu`'ndadır)*
3. **Mevcut hüküm/formül:** `A0–A7` etiketleri ve prompt rol ayrımı ana şartname dışındaki dosyalardadır.
4. **Sorunun nedeni:** `Bölüm 3` sınırı `A0–A7` görev belgeleri ve ajan promptlarının bu turda değiştirilmesini açıkça yasaklar.
5. **Önerilen çözüm doğrulaması:** Sonraki turda `A0–A7` senkronizasyonu yapılırken `A5–A7` = Modül Grubu ayrımı ve Risk Komitesi yetki matrisi işlenmelidir.
6. **Düzeltilmiş hüküm:** `AK-01` ve `AK-08` altında sonraki tur senkronizasyon listesine kaydedildi.
7. **Etkilenen diğer bölümler:** Yok (ana şartname dışı)
8. **Son karar ve gerekçe:** **`KAPSAM DIŞI`** *(A0–A7 görev belgeleri ve prompt belgeleri bu revizyonda değiştirilmez.)*

### V8-32 — Mevcut portföy yoğunluğu (`> %10` hisse, `> %25` sektör, `-%1,86` L1 yakınlığı) gerçek hesap mutabakatı
1. **Bulgu no:** `V8-32` (`§5.11`, `§10`, `A4-17`)
2. **İlgili bölüm/alt başlık:** `Bölüm 76.4`, `Bölüm 76.5`, `Bölüm 79.3` (`MANUAL_PORTFOLIO` mutabakat ilkesi)
3. **Mevcut hüküm/formül:** Kullanıcı portföyündeki anlık yoğunlaşma şüphesi (`GOOGL`, `DDOG`, `SKHY`, `META`) ile kalıcı sistem parametreleri (`MAX_POSITION_WEIGHT = 0.07/0.10`, `MAX_SECTOR_WEIGHT = 0.25`, `DAILY_LOSS_L1 = -2.0%`) karıştırılmamalıdır.
4. **Sorunun nedeni:** Kalıcı şartname eşikleri kullanıcı portföyünün anlık durumuna göre değiştirilmez; broker ekstresi olmadan otomatik emir de üretilmez.
5. **Önerilen çözüm doğrulaması:** Şartnamedeki kalıcı risk eşikleri doğru şekilde korundu (`76.4`, `79.3`); gerçek portföy ekstresi mutabakatı operasyonel/harici adımdır.
6. **Düzeltilmiş hüküm:** Şartname parametreleri korundu; portföy mutabakatı `AK-06` altına not edildi.
7. **Etkilenen diğer bölümler:** Yok
8. **Son karar ve gerekçe:** **`KAPSAM DIŞI`** *(Gerçek broker ekstresi ve maliyet/adet verisi gerektirir; şartname eşikleri korundu.)*

---

## 3. REV-C DERİN OKUMASINDA YENİ TESPİT EDİLEN EK ŞARTNAME TUTARSIZLIKLARI (`EK-01`..`EK-06`)

Ana şartnamenin 8.771 satırının baştan sona incelenmesi sırasında envanterde açıkça numaralandırılmamış **6 ek şartname hatası** daha tespit edilip doğrulandı ve REV-C ile düzeltildi:

| Ek ID | Bölüm | Mevcut Hatalı Metin | Sorun ve Doğrulama | REV-C Düzeltmesi | Karar |
|---|---|---|---|---|---|
| **`EK-01`** | `79.1` Short Pozisyon (`L4653–4654`) | `Stop_struct_short < 1.5 * Stop_ATR_short → WAIT` | Mesafe yerine mutlak fiyat seviyesi çarpılıyordu (ör. Entry=$100 iken `1.5*Stop_ATR` ≈ $156 olur ve her stop `< $156` kalıp işlemi bloklardı!) | `D_ATR_short = Stop_ATR_short - Entry`, `D_struct_short = Stop_struct_short - Entry`, `if D_struct_short > STOP_STRUCT_BREAK_MULT * D_ATR_short → WAIT` (Long ile tam simetrik) | **`DOĞRULANDI`** |
| **`EK-02`** | `79.1` Klasik Mod (`L4586`), `76.11.7.1`, `81A.2`, `85.1` | `79.1` klasik modda `min(Stop_ATR, Stop_struct)` yazıp altında `max()` (L4639) anlatılıyordu; `76.11.7.1`/`81A`/`85.1`'de `Stop_struct > 1.5*Stop_ATR` kalıntısı vardı | Klasik mod girişe yakın stop (`max()`) almalı; `BULGU-003` mesafe kontrolü diğer bölümlere tam yansımamıştı | `79.1` klasik mod `max(Stop_ATR_long, Stop_struct_long_v621)`; `76.11.7.1`, `81A.2`, `85.1` `D_struct > 1.5 × D_ATR` mesafe kuralına eşitlendi | **`DOĞRULANDI`** |
| **`EK-03`** | `78A.5.3` (`L4486`) | `"GrowthLoss değilse 0.0"` | Bir önceki satırdaki `if Val_Z > 2.0 and GrowthLoss: return 35.0 else: return 0.0` pseudocode'u ile tam ters anlamlı yazım hatası | `"GrowthLoss ise (35.0, aksi halde 0.0)"` düzeltildi | **`DOĞRULANDI`** |
| **`EK-04`** | `77A` JSON Stop (`L4185`, `L4189`) | `chandelier_exit_long: 91.20` iken `current_stop_level: 89.80` ve `r_gain` eksikti | Monotonluk `max(PF, CE)` gereği `max(87.42, 91.20) = 91.20` olmalıdır; `89.80` kural ihlaliydi | `profit_floor_price: 87.42`, `current_stop_level: 91.20`, `r_gain: 3.9625` olarak tutarlı hale getirildi | **`DOĞRULANDI`** |
| **`EK-05`** | `EK-E.5` (`L6410`), `Kapak`/`KISIM VI` (`74–85/86`), `79.2` (`L4854`), `EK-F` (`L6429`) | `EK-E.5`'te `"Bölüm N.2"`; çift `-REV-B-REV-B`; `74–85/86` kapsam uyuşmazlıkları; `L4854` `--- ```` bozuk çiti; `EK-F` çift ```` ```yaml ```` | Bozuk çit Markdown render'ını kaydırıyordu; `Bölüm N.2` gerçek `Bölüm 87.4`'e işaret etmiyordu | Çitler kapatılıp dengelendi (80 çit, 0 hata), `Bölüm N.2 → 87.4`, kapsam `Bölüm 74–87`, sürüm `v6.2.1-REV-C` yapıldı | **`DOĞRULANDI`** |
| **`EK-06`** | `EK-E.1`, `0.3` Sürüm Kaydı & `EK-H` | Sürüm kimliği `v6.2.1-REV-B` idi; `EK-H` `REV-C` haritasını içermiyordu | Kanonik REV-C revizyonunun izlenebilirliği için gereklidir | `0.3`, `Kapak`, `EK-E.1` güncellendi; `EK-H.2 — v6.2.1-REV-C Düzeltme Haritası` eklendi | **`DOĞRULANDI`** |

---

## 4. ENVANTER BÖLÜMLERİ (`§5`–`§12`) İLE BİREBİR İZLENEBİLİRLİK MATRİSİ

- **§5 Önceden Kabul Edilmiş 12 Madde:** `§5.1→V8-05`, `§5.2→V8-10/11/12`, `§5.3→V8-08/19`, `§5.4→V8-13/14/21`, `§5.5→V8-04/15/16`, `§5.6→V8-02`, `§5.7→V8-01/16/30`, `§5.8→V8-25/26`, `§5.9→V8-24/25`, `§5.10→V8-22`, `§5.11→V8-32`, `§5.12→V8-17`.
- **§6 27 Teknik Bulgu (Grup A 1–14, Grup B 15–27):** Tümü `V8-01..V8-32` içinde eksiksiz kapsanmıştır (`Z-01..Z-23` ve `A3-01..03`, `A4-01..17` birebir eşleşir).
- **§7 Ana Şartname Hijyen Listesi (1–12):** `§7.1→V8-08`, `§7.2→V8-04`, `§7.3→V8-27`, `§7.4→V8-27`, `§7.5→V8-27`, `§7.6→V8-03`, `§7.7→V8-28`, `§7.8→V8-27`, `§7.9→V8-27`, `§7.10→V8-27`, `§7.11→V8-27`, `§7.12→V8-28/30`.
- **§8–§12 (`A0–A7`, Evren, Portföy, Test/Coverage, v7 Blokları):** Tamamı yukarıdaki `V8-01..V8-32` kararlarında incelenmiş olup ana şartname dışı kalan `A0–A7`, `v7` kod yamaları, SEC doğrulaması ve gerçek `pytest`/PostgreSQL testleri `TESLİMAT 4` (`REV-C_ACIK_KONULAR.md`) içinde izlenmiştir.
