# ARFEZ AI v6.2.1-REV-D — AK-01–AK-07 TASARIM KARARLARI VE ŞARTNAME TAMAMLAMA RAPORU

**Belge Kimliği:** `ARFEZ_AI_REV-D_AK01_AK07_TASARIM_KARARLARI.md`

**Baz Şartname:** `ARFEZ_AI_MASTER_SPEC_v6.2.1_REV-D.md`

**Tarih:** 2026-12-07

**Niteliği:** Uygulama Öncesi Mimari Tasarım Kararları ve Şartname Tamamlama Taslağı (Kodlama veya canlı sistem değişikliği içermez)

## 1. YÖNETİCİ ÖZETİ VE GENEL KARAR

Bu rapor, **ARFEZ AI v6.2.1-REV-D** ana şartnamesinde açık bırakılan **AK-01–AK-07** tasarım konularını mevcut şartname kilitleri, denetim bulguları ve sistem mimarisi bütünlüğü çerçevesinde değerlendirmektedir. Görev kapsamında yazılım geliştirilmemiş, REV-D ana metni yeniden yazılmamış ve değişmez güvenlik kilitleri (`LIVE_EXECUTION_ALLOWED: false`, `AUTO_EXECUTE_DEFAULT: false`, `PHASE_1_CORE_ONLY: true`, `ENABLE_ASYMMETRIC_TPSL: false`, `ENABLE_CAPITAL_ROTATION: false`, `ENABLE_S_VOLUME_INST: false`, `ENABLE_S_VALUATION: false`) açık hale getirilmemiştir.

Genel yaklaşım; **güvenlik ve geriye dönük uyumlulukta tavizsiz katmanlama**, **Faz-1 çekirdek kararlılığının korunması** ve **dış veri/çalışma zamanı bağımlılıklarının açıkça ayrıştırılması** üzerinedir. Sağlanan kaynaklarda bulunmayan detaylar varsayım veya gerçek veri gibi sunulmamış; onay ve doğrulama gerektiren noktalar açıkça işaretlenmiştir.

## 2. AK-01 NİHAİ DEĞERLENDİRME VE ÖNERİ — CANLI İŞLEM YETKİLENDİRME MİMARİSİ

**Karar Statüsü:** `OWNER_APPROVAL_REQUIRED` *(Teknik mimari `RECOMMENDED` düzeyinde tanımlanmış olup nihai PKI/quorum ve geçiş yetkisi Proje Sahibi + Risk Komitesi + Güvenlik Sorumlusu onayına tabidir.)*

1. **REV-D'deki Mevcut Durum:** `LIVE_EXECUTION_ALLOWED = false` statik güvenlik kilidi korunmaktadır. Bölüm 76.11.0 ve 85.1 kapsamında canlı geçiş için üç koşul öngörülmüştür: `PaperTradingGate.can_unlock_live()` salt-okunur uygunluk (`(True, "LIVE_EXECUTION_UNLOCK_READY")`), Risk Komitesi kriptografik imzalı onayı ve `config/thresholds.yaml` (EK-F) sürüm kontrollü değişikliği. Buna karşın v7 referans kodundaki `verify_ks_override_auth` yalnızca `len(signature) >= 16` gibi yetersiz bir kontrol içermektedir.

2. **Sorunun Önemi:** İmzalı yetkinin zayıf doğrulanması veya tekrar oynatılması (replay), kilit açma akışında yetkisiz ya da bayat onayla canlı emir tetikleme riski doğurur.

3. **Seçenek Karşılaştırması:**

   * **Seçenek A (Statik YAML + GitOps Release Gate):** `LIVE_EXECUTION_ALLOWED` yalnızca sürüm kontrollü deploy ve imzalı komite tutanağıyla değiştirilir. Avantajı düşük yüzey alanı ve sıfır runtime kilit açma açığıdır; dezavantajı her geçişte deploy süreci gerektirmesidir.

   * **Seçenek B (Ayrı İmzalı AuthorizationService + DB Tablosu):** Ed25519 veya HMAC-SHA256 imzalı kayıt, çoklu imza eşiği (2/3 quorum), `expires_at` TTL ve tek kullanımlık `nonce` deposu üzerinden çalışma zamanı yetki doğrulaması yapılır. Avantajı denetlenebilirlik ve süreli/tek kullanımlık yetkilendirmedir; dezavantajı anahtar yönetimi (`key rotation`) ve ek bileşen karmaşıklığıdır.

4. **Risk Değerlendirmesi:** Statik kilit olmadan yalnızca runtime servise güvenmek güvenlik riski yaratır; yalnızca statik YAML ise süreli/denetlenebilir komite onayı izini zayıflatır. Ed25519 asimetrik doğrulama, reddedilebilirlik ve anahtar ayrımı açısından HMAC paylaşımlı sırrına kıyasla daha güçlü kurumsal denetim sağlar; HMAC-SHA256 ise iç servis sınırlarında anahtar rotasyonu disipliniyle kullanılabilir.

5. **Nihai Öneri:** **Seçenek A + Seçenek B hibrit savunma derinliği (`defense-in-depth`)** önerilir:

   * `LIVE_EXECUTION_ALLOWED: false` ve `AUTO_EXECUTE_DEFAULT: false` statik kilitleri değişmeden açılmaz.

   * Canlı yetkilendirme kaydı için **2/3 quorum**, **TTL (`expires_at`)**, **tek kullanımlık `nonce`** ve **anahtar rotasyonu (`key_id` / rotation)** içeren Ed25519 kriptografik imza doğrulaması zorunlu tutulur.

   * Canlı işlem açılmadan önceki onay zinciri: *(1) `PaperTradingGate.can_unlock_live()` salt-okunur uygunluk → (2) Risk Komitesi 2/3 kriptografik imzalı, süreli ve tek kullanımlık `nonce` içeren onay kaydı → (3) `config/thresholds.yaml` sürüm kontrollü değişikliği ve CI/denetim onayı*.

6. **REV-D Uyumluluğu:** Bölüm 76.11.0, 76.12, 85.1 ve EK-G.4b'deki statik kilit + 3 koşullu açılış mimarisiyle birebir uyumludur.

7. **Gerekli REV-D Değişiklikleri:** Bölüm 76.11.0, 76.12, 85.1 ve EK-G.4b/EK-F referanslarında zayıf imza kontrolü yerine 2/3 quorum, TTL, tek kullanımlık `nonce` ve anahtar rotasyonu kurallarının netleştirilmesi.

8. **Çalışma Zamanı / Gerçek Ortam Testi:** `nonce` replay engeli, süresi dolmuş TTL reddi, quorum eksikliği reddi, anahtar rotasyonu ve `LIVE_EXECUTION_ALLOWED=false` iken emir açılmadığı çalışma zamanı testlerinde doğrulanmalıdır.

## 3. AK-02 NİHAİ DEĞERLENDİRME VE ÖNERİ — PAPERTRADINGGATE KALİTE FORMÜLÜ

**Karar Statüsü:** `OWNER_APPROVAL_REQUIRED` *(Metodoloji `RECOMMENDED` düzeyinde önerilmiştir; eşik/ağırlık kalibrasyonu ve kalıcı depo politikası Risk Komitesi ve Proje Sahibi onayına tabidir.)*

1. **REV-D'deki Mevcut Durum:** EK-G.4c'de `quality = 1.0 - (exit_risk_score / 200.0)` formülü kullanılmakta; bu da `exit_risk_score >= 65` olan meşru TRIM/EXIT sinyallerinde `quality <= 0.675 < 0.70` üreterek `avg_quality >= 0.70` eşiğinin altında kalmasına yol açmaktadır. EK-G.4b ise bellek içi (`set`/`list`) çalışmakta ve `max_signals = 100` sonrasında yeni sinyali reddetmektedir.

2. **Sorunun Önemi:** Exit riski yükselen haklı çıkış sinyallerinin kalite puanını düşürmesi, kapının sağlıklı sinyalleri cezalandırmasına; bellek içi tutma ise süreç yeniden başlatıldığında veya 100 sinyal aşıldığında veri kaybına ya da kapının tıkanmasına neden olur.

3. **Seçenek Karşılaştırması:**

   * **Seçenek A (Gerçekleşmiş Sonuç + Kalite Bileşenli Skor + Kalıcı Rolling 100 Pencere):** `Exit_Risk_Score` yerine gerçekleşmiş sonuç (PCR, `Effective_RR_Net` uyumu), whipsaw-free oranı ve PIT veri tamlığı bileşenlerinin `[0, 1]` aralığında birleştirilmesi ve SQLite/PostgreSQL kalıcı deposunda son 100 benzersiz sinyalin (`rolling 100`) izlenmesi. Avantajı doğru çıkış kararlarını ödüllendirmesi ve kalıcılık sağlaması; dezavantajı gerçekleşmiş sonuç ufku ve kalıcı depolama şeması gerektirmesidir.

   * **Seçenek B (Mevcut Formülün Kırpılması / Eşik Ayarı + 100'de Durdurma):** `clip(1 - (score - 50)/150, 0, 1)` gibi türevlerle veya `0.70` eşiğini düşürerek mevcut yaklaşımı sürdürmek ve 100 sinyalde kapıyı kilitlemek. Avantajı hızlı uygulanabilmesi; dezavantajı gerçekleşmiş kazanç/kayıp ve whipsaw kalitesini doğrudan ölçmemesidir.

4. **Risk Değerlendirmesi:** Gerçekleşmiş sonuç bileşenleri (PCR, whipsaw-free, PIT tamlığı) henüz olgunlaşmamış sinyallerde eksik/gecikmeli veri riski taşır; ağırlıkların keyfi belirlenmesi ise kapıyı fazla gevşetebilir veya sıkılaştırabilir.

5. **Nihai Öneri:** **Seçenek A** önerilir:

   * **Önerilen Kalite Yapısı:**

     $$
     \text{Signal\_Quality}_t = w_1 \cdot Q_{\text{PCR}, t} + w_2 \cdot Q_{\text{RR}, t} + w_3 \cdot Q_{\text{WhipsawFree}, t} + w_4 \cdot Q_{\text{PIT}, t}, \quad \sum_{k=1}^{4} w_k = 1, \quad \text{Signal\_Quality}_t \in [0, 1]
     $$

   * **Bileşen Tanımları:**

     * $Q_{\text{PCR}, t}$: Karar sonrası tanımlı değerlendirme ufkunda gerçekleşen kâr koruma / sonuç uyumu (`[0, 1]`).

     * $Q_{\text{RR}, t}$: Gerçekleşen risk/getiri sonucunun beklenen `Effective_RR_Net` profiliyle tutarlılığı (`[0, 1]`).

     * $Q_{\text{WhipsawFree}, t}$: Sinyal sonrası kısa pencerede gereksiz geri dönüş / erken stop-out yaşanmama göstergesi (`[0, 1]`).

     * $Q_{\text{PIT}, t}$: Karar anındaki girdilerin `available_at <= decision_time` ve tam veri kalitesi (`VALID`) şartını karşılama oranı (`[0, 1]`).

     * Kesin $w_1 \dots w_4$ ağırlıkları ve `avg_quality >= 0.70` eşiğinin kalibrasyonu Risk Komitesi onayına tabidir.

   * **Pencere ve Örneklem Politikası:** SQLite/PostgreSQL kalıcı deposunda **rolling son 100 benzersiz sinyal** tutulmalı; kapı değerlendirmesi için asgari olgunlaşmış örneklem `min_signals = 50`, hedef `target_signals = 75` korunmalıdır.

   * **Eksik Veri / Yetersiz Örneklem Davranışı:** Olgunlaşmış sinyal sayısı `n < 50` ise veya gerçekleşme ufku henüz dolmamışsa kapı `False` kalmalı ve karar `INSUFFICIENT_DATA` olarak raporlanmalıdır.

6. **REV-D Uyumluluğu:** Bölüm 85.1'deki `avg_quality >= 0.70`, `50..100` sinyal aralığı, `target_signals = 75` ve PIT tamlığı gereksinimleriyle uyumludur.

7. **Gerekli REV-D Değişiklikleri:** Bölüm 85.1, EK-G.4b ve EK-G.4c'de kalite bileşen tanımlarının, kalıcı SQLite/PostgreSQL rolling 100 pencere kuralının ve eksik veri davranışının güncellenmesi.

8. **Çalışma Zamanı / Gerçek Ortam Testi:** Kalıcı SQLite/PostgreSQL kaydında restart sonrası pencere korunumu, rolling 100 kayması, `n < 50` blokajı ve yüksek `Exit_Risk_Score`'lu geçerli çıkışların cezalandırılmadığı senaryolar test edilmelidir.

## 4. AK-03 NİHAİ DEĞERLENDİRME VE ÖNERİ — CROWDING KATSAYISI VE GERİYE DÖNÜK UYUMLULUK

**Karar Statüsü:** `RECOMMENDED`

1. **REV-D'deki Mevcut Durum:** Bölüm 78A.8, `Crowding_Score`'un tek başına EXIT üretemeyeceğini ve `Exit_Risk_Score`'u yükselterek `EXIT_THRESHOLD (92)` aşımına katkı verebileceğini belirtir; ancak EK-G.3 prototipinde asimetrik mod kapalıyken dahi `clip(crowding_score, 0, 1) * 10.0` eklendiği için `test_asymmetric_tpsl_disabled_preserves_v621_outputs` testinde `20.31 != 19.52` sapması oluşmaktadır. REV-D, onaylanmamış `crowding_contribution_multiplier: 10.0` değerini reddetmiş ve güvenli varsayılan olarak asimetrik mod kapalıyken `crowding_score` katkısının uygulanmamasını işaretlemiştir.

2. **Sorunun Önemi:** `PHASE_1_CORE_ONLY = true` veya `ENABLE_ASYMMETRIC_TPSL = false` iken skorun değişmesi, Bölüm 76.11.0 üçlü güvenlik kilidini ve v6.2.1 referans çıktı determinizmini bozar.

3. **Seçenek Karşılaştırması:**

   * **Seçenek A (Asimetrik Mod / Faz-2 Kapalıyken Sıfır Katkı):** `PHASE_1_CORE_ONLY = true` veya `ENABLE_ASYMMETRIC_TPSL = false` iken `crowding_score` katkısı uygulanmaz (`0.0`), v6.2.1 çıktıları birebir korunur; yalnızca tüm güvenlik ve kalibrasyon koşulları sağlandığında ve EK-F'te onaylı katsayı tanımlandığında aktifleşir. Avantajı tam geriye dönük uyumluluk ve kilit bütünlüğüdür.

   * **Seçenek B (`crowding_score * 10.0` Sabitini Doğrudan Etkinleştirme):** Katsayıyı doğrudan aktif kılıp referans test beklenen değerini `20.31`'e çekmek. Dezavantajı onaysız katsayının Faz-1/kapalı-bayrak skorlarını değiştirmesi ve Bölüm 76.11.0 kuralıyla çelişmesidir.

4. **Risk Değerlendirmesi:** Katsayının kapalı modda aktif kalması referans regresyon testlerinin kırılmasına ve çift/erken çıkış baskısına yol açar.

5. **Nihai Öneri:** **Seçenek A** önerilir:

   * **Faz-1 Davranışı (`PHASE_1_CORE_ONLY = true` veya `ENABLE_ASYMMETRIC_TPSL = false`):** `crowding_score` katkısı `0.0` olarak devre dışıdır; v6.2.1 skor çıktıları birebir korunur.

   * **Faz-2 Davranışı (`PHASE_1_CORE_ONLY = false` + `ENABLE_ASYMMETRIC_TPSL = true` + `CALIBRATED`):** Yalnızca walk-forward ablation (Bölüm 81A) ile kalibre edilip EK-F'e eklenen onaylı katsayı üzerinden katkı uygulanır; `10.0` sabit değeri kanonik kabul edilmez.

   * **Test Sapmasının Nedeni ve Doğrulama Hedefi:** `20.31 != 19.52` sapması, EK-G.3 prototipinde asimetrik mod kapalıyken `crowding_score` katkısının sıfırlanmamasından kaynaklanmaktadır. Regresyon testi, asimetrik mod kapalıyken tam olarak `19.52` (v6.2.1 referans çıktısı) üretildiğini doğrulamalıdır.

6. **REV-D Uyumluluğu:** Bölüm 76.11.0, Kural 14 ve Bölüm 78A.8'deki güvenli varsayılan ile tam uyumludur.

7. **Gerekli REV-D Değişiklikleri:** Bölüm 78A.8, EK-F, EK-G.3 ve EK-G.5'te asimetrik/Faz-1 kapalıyken `crowding_score` katkısının sıfır/devre dışı olduğu ve `10.0` katsayısının kanonik olmadığı kuralının kesinleştirilmesi.

8. **Çalışma Zamanı / Gerçek Ortam Testi:** `test_asymmetric_tpsl_disabled_preserves_v621_outputs` doğrulamasının `19.52` referans değeriyle eşleşmesi ve bayrak açık/kapalı geçişlerinde determinizm test edilmelidir.

## 5. AK-04 NİHAİ DEĞERLENDİRME VE ÖNERİ — TRIM_25 COOLDOWN SÜRESİ

**Karar Statüsü:** `RECOMMENDED` *(Kanonik şartname değerinin korunması teknik olarak önerilmektedir; nihai ürün tercihi Proje Sahibi onayına açıktır.)*

1. **REV-D'deki Mevcut Durum:** REV-D'de Bölüm 80A.3 tablosu, EK-F, 76.11.4, 80A.3 ve EK-G.5 `TRIM_25` cooldown süresini **1 NYSE iş günü** (24 saat / 1 iş günü) olarak belirlemiş; Hard Stop ve parabolik uzama (`Z_price > 3.0`) istisna tutulmuştur. Eski 80A.2 / 77A taslaklarındaki 5 günlük değerler kanonik 1 iş gününe hizalanmış, ancak denetim envanterinde nihai ürün onayı açık notu bırakılmıştır.

2. **Sorunun Önemi:** Hızlı bozulan trendlerde veya parabolik ivmelenmelerde aşırı uzun cooldown kısmi risk azaltımını geciktirirken; aşırı kısa cooldown gürültülü piyasada tekrarlanan kısmi trimlere yol açabilir.

3. **Seçenek Karşılaştırması:**

   * **Seçenek A (1 NYSE İş Günü — Kanonik REV-D Değeri):** Kısmi `TRIM_25` sonrası yeni `TRIM_25` için 1 NYSE iş günü bekleme; Hard Stop, Temel Tez Çöküşü (`Exit_Risk_Score >= EXIT_THRESHOLD (92)`) ve `Z_price > 3.0` istisnaları korunur. Avantajı hızlı bozulan momentumda kademeli risk azaltımına esneklik tanımasıdır.

   * **Seçenek B (5 NYSE İş Günü):** `TRIM_25` sonrası 5 iş günü bekleme. Avantajı daha sıkı gürültü filtresi sağlaması; dezavantajı çok adımlı kademeli azaltım stratejisinde veya hızla kötüleşen hisse hareketinde tepkiyi yavaşlatmasıdır.

4. **Risk Değerlendirmesi:** Hard Stop ve Temel Tez Çöküşü kesicileri cooldown'a takılmadığı için felaket kayıp riski sınırlanır; ancak rejim gözetmeksizin tek sabit süre kullanmak düşük/yüksek volatilite rejimlerinde farklı whipsaw davranışları üretebilir.

5. **Nihai Öneri:** **Seçenek A (1 NYSE iş günü)** önerilir:

   * `TRIM_25` sonrası aynı pozisyonda yeni bir `TRIM_25` kararı için **1 NYSE iş günü** bekleme uygulanmalıdır.

   * **Korunan İstisnalar:** Hard Stop (Bölüm 79.1 / 79A.1), Temel Tez Çöküşü (`Exit_Risk_Score >= EXIT_THRESHOLD (92)`) ve parabolik uzama (`Z_price > 3.0`) hiçbir koşulda cooldown tarafından engellenmez.

   * **Rejim Farklılaşması:** Mevcut REV-D rejim çarpanları (`80.4` / `EK-F`) halihazırda trim eşiklerini (`trim=60/55`) rejim bazında sıkılaştırdığı için Faz-1'de ek bir cooldown çarpanına gerek yoktur; olası rejim bazlı cooldown genişletmesi Faz-2 walk-forward testlerine bırakılmalıdır.

6. **REV-D Uyumluluğu:** Bölüm 80A.3, 77 Adım 13 cooldown kuralları ve EK-F ile tutarlıdır.

7. **Gerekli REV-D Değişiklikleri:** Bölüm 80A.3 ve ilgili adım/ek referanslarında `TRIM_25` cooldown süresinin **1 NYSE iş günü** olduğunun ve eski 5 günlük taslak notlarının kesin olarak kapatıldığının teyidi.

8. **Çalışma Zamanı / Gerçek Ortam Testi:** `TRIM_25` tetiklendikten sonra 1 NYSE iş günü içinde ikinci `TRIM_25`'in engellendiği, ancak Hard Stop, `Exit_Risk_Score >= 92` veya `Z_price > 3.0` koşulunda engelin aşıldığı senaryolar test edilmelidir.

## 6. AK-05 NİHAİ DEĞERLENDİRME VE ÖNERİ — ŞEMA BİRLEŞTİRME, HİSTEREZİS VE PYRAMID_CANDIDATE

**Karar Statüsü:** `RECOMMENDED`

1. **REV-D'deki Mevcut Durum:** Şartnamede alan sayıları ve prototip sabitleri arasında uyumsuzluklar bulunmaktadır: `80A.1` (33 alan) ile `EK-G.2` (24 kolon), `77A` (29 alan) ile `EK-G.3` (23 alan) ve `EK-F audit_trail_sat` (34 alan) ile `EK-G.4c` (5 alan) tam eşitlenmemiştir. Ayrıca ±3 puan histerezis için `PositionState.last_exit_risk_score` / `active_score_band` bulunmamakta; `EK-G.4c` `PYRAMID_CANDIDATE` döndürürken 77 Adım 13 matrisinde bu etiket tanımlı değildir; `0.999`, `1.15`, `0.015`, `50_000_000`, `100.0 - exit_risk * 0.5` gibi sabitler EK-F'te yer almamakta; `EK-G.3` açık pozisyonda `compute_effective_rr_net(entry=pos.entry_price, ...)` çağırmaktadır.

2. **Sorunun Önemi:** Şartname, ekler ve prototipler arasındaki alan ve etiket uyuşmazlıkları, uygulama aşamasında tip/alan hatalarına, tanımsız karar etiketlerine ve dağıtık sabitlere yol açar.

3. **Seçenek Karşılaştırması:**

   * **Seçenek A (Tek Kanonik Şema + EK-F Sabit Konsolidasyonu + Faz-2 Bayrağı):** Tek bir kanonik şema sözleşmesinde (`33+` alan dahil `last_exit_risk_score` / `active_score_band`) alanlar birleştirilir; sabitler EK-F parametre sözleşmesine taşınır; `PYRAMID_CANDIDATE`, `ENABLE_PYRAMIDING: false` olduğu sürece `BUY_CANDIDATE` kapsamında ele alınır; açık pozisyonda `Effective_RR_Net` giriş anı referansı ile kalan/güncel risk-getiri telemetrisi olarak ayrıştırılır. Avantajı tam şema ve denetim bütünlüğüdür.

   * **Seçenek B (Çekirdek Sadeleştirme):** 24 alanlı daraltılmış çekirdek şemaya inilmesi ve `PYRAMID_CANDIDATE`'in kaldırılması. Dezavantajı Faz-2 denetim ve telemetri zenginliğini azaltmasıdır.

4. **Risk Değerlendirmesi:** Alanların birleştirilmeden kodlanması şema göçü (`migration`) ve denetim eksikliği riski yaratır; `PHASE_1_CORE_ONLY = true` iken Faz-2 piramitleme ve asimetrik R/R özellikleri kapalı kalmalıdır.

5. **Nihai Öneri:** **Seçenek A** önerilir:

   * **Tek Kanonik Şema:** `PositionState` (`33` kanonik alan + `last_exit_risk_score` + `active_score_band` = `35` alan), `SATDecision` (`29` alan) ve `audit_trail_sat` (`34` alan) tekil veri sözleşmesinde birleştirilmeli; EK-G modülleri bu kanonik şemaların alt kümesini değil tam sözleşmesini kullanmalıdır.

   * **±3 Puan Histerezis Kuralı:** Bir aksiyon bandına (`WATCH`, `TRIM_25`, `TRIM_50`, `TRIM_75`, `EXIT`) girildikten sonra, bir alt banda geri dönüş için skorun alt eşikten en az `3.0` puan aşağı düşmesi gerekir; bu durum `last_exit_risk_score` ve `active_score_band` alanlarıyla kalıcı izlenir.

   * **`PYRAMID_CANDIDATE` Kararı:** `ENABLE_PYRAMIDING: false` güvenli varsayılan olarak EK-F'e eklenmeli; bayrak kapalı olduğu sürece ve Faz-1 boyunca `PYRAMID_CANDIDATE` üretilmemeli, mevcut pozisyona ekleme koşulları standart `BUY_CANDIDATE` / pozisyon limitleri içinde ele alınmalıdır.

   * **Sabitlerin EK-F'e Taşınması ve `Effective_RR_Net` Semantiği:** EK-G.3 ve EK-G.4c içindeki gömülü sabitler (`0.999`, `1.15`, `0.015`, `50_000_000`, `100.0 - exit_risk * 0.5`) EK-F parametre sözleşmesine taşınmalıdır. Açık pozisyonda `Effective_RR_Net` iki ayrı semantikle tutulmalıdır: `entry_effective_rr_net` (giriş anı sabit referansı) ve `remaining_effective_rr_net` (mevcut fiyat ve aktif stop üzerinden kalan R/R telemetrisi).

6. **REV-D Uyumluluğu:** Bölüm 76.11.0, 77 Adım 13, 85.1 ve Kural 14 ile uyumludur.

7. **Gerekli REV-D Değişiklikleri:** 77 Adım 13, 77A, 79.2, 80A.1, EK-F, EK-G.2, EK-G.3 ve EK-G.4c'deki şema alanlarının eşitlenmesi, `last_exit_risk_score` / `active_score_band` alanlarının eklenmesi, sabitlerin EK-F'e taşınması ve `PYRAMID_CANDIDATE` / `Effective_RR_Net` semantiğinin netleştirilmesi.

8. **Çalışma Zamanı / Gerçek Ortam Testi:** Kanonik şema doğrulaması, ±3 puan bant geçişlerinde histerezis davranışı, `ENABLE_PYRAMIDING=false` iken `PYRAMID_CANDIDATE` üretilmemesi ve açık pozisyon R/R hesaplamaları test edilmelidir.

## 7. AK-06 NİHAİ DEĞERLENDİRME VE ÖNERİ — HİSSE EVRENİ, SEC VERİLERİ VE PORTFÖY MUTABAKATI

**Karar Statüsü:** `EXTERNAL_DATA_REQUIRED` *(Kabul/red ve mutabakat kuralları tasarlanabilir; ancak 41/42/45/46 sembol farkları, \$5 altı semboller, SEC/EDGAR kayıtları ve kullanıcının GOOGL, DDOG, SKHY, META portföy mutabakatı canlı/birincil dış veri olmadan kesinleştirilemez.)*

1. **REV-D'deki Mevcut Durum:** Bölüm 76.7.1, NWR (19) ile Ana Evreni (40–60) ve doğrulanmamış (`UNVERIFIED`) veriyi ayırmıştır. Ancak 41/42/45/46 sembol listesi farkları, `$5` altı semboller (örneğin `ACHR` \$3.38, `TE` \$1.36 ve `NATL` durumu), `GOOGL`, `DDOG`, `SKHY` ve `META` için birincil SEC/EDGAR (8-K, 20-F, F-1, ADS/EPS) kayıtları ile kullanıcının 4 hisseli portföy ekstresi/kaydı doğrulanamamıştır.

2. **Sorunun Önemi:** Kaynağı doğrulanmamış sembol veya mutabakatsız pozisyon verisi, evren kirliliğine ve hatalı risk/pozisyon değerlendirmesine yol açar.

3. **Seçenek Karşılaştırması:**

   * **Seçenek A (Katı Birincil Kaynak + `UNVERIFIED` İzolasyonu):** Yalnızca birincil SEC/EDGAR ve resmi fiyat/kurumsal aksiyon kaynağıyla doğrulanan semboller Ana Evrene alınır; çelişkili veya doğrulanamayan kayıtlar `UNVERIFIED` işaretlenip işlem/evren dışında tutulur. Avantajı yüksek veri güvenilirliğidir; dezavantajı eksik veri durumunda evrenin geçici daralmasıdır.

   * **Seçenek B (Esnek Ön Kabul + Sonradan Doğrulama):** Doğrulama tamamlanmadan sembollerin evrene dahil edilmesi. Dezavantajı şartname Kural 7 ve 76.7.1 ayrımıyla çelişmesi ve hatalı veri yayılımıdır.

4. **Risk Değerlendirmesi:** Canlı SEC/EDGAR belgelerine veya broker mutabakat ekstresine erişim olmadan sembol/ADS/EPS ya da portföy uyumu onaylanmış gibi sunulamaz.

5. **Nihai Öneri:** **Seçenek A** önerilir:

   * **Evren Kabul/Ret Politikası ve Minimum Fiyat Filtresi:** Ana Evren (`40–60` ABD hissesi) yalnızca NASDAQ/NYSE birincil kotasyonu, likidite şartı ve **minimum `$5.00` kapanış fiyatı** filtresini geçen hisselerden oluşur; `$5.00` altı semboller (`ACHR`, `TE` vb.) Ana Evren dışında tutulur, ancak talep edilirse yalnızca izleme listesinde (`WATCHLIST_ONLY`, karar/emir dışı) izlenebilir. NWR (`19` tematik şirket) ayrı bir tematik radar katmanıdır ve Ana Evren sayımına karıştırılmaz.

   * **SEC Doğrulama Prosedürü ve `UNVERIFIED` Davranışı:** Her sembol için CIK, resmi borsa ticker'ı, ADS oranı (yabancı ihraççı varsa 20-F/F-1) ve son periyodik raporlar (10-K/10-Q/8-K/20-F) birincil SEC/EDGAR kaydından eşleştirilmelidir. Sembol, CIK veya ADS/EPS uyuşmazlığı durumunda kayıt otomatik olarak `UNVERIFIED` durumuna alınır ve karar motoruna sokulmaz.

   * **Portföy Mutabakat Kuralları:** Broker portföyü ile manuel portföy verisi sembol, adet, ortalama maliyet ve para birimi bazında birebir mutabık olmadan birleştirilmez; uyuşmazlık halinde `RECONCILIATION_MISMATCH` uyarısı üretilir. `MANUAL_PORTFOLIO` modunda kullanıcı aksiyonu olmadan otomatik pozisyon kapatılmaz.

   * **Gerçek Veri Gerektiren / Şu An Doğrulanamayan Maddeler:**

     1. `41` vs `42` vs `45` vs `46` sembol listelerinin nihai farkları ve çıkarılan/eklenen ticker kayıtları.

     2. `$5` altı sembollerin (`ACHR`, `TE`, `NATL` vb.) güncel resmi borsa fiyatları ve kurumsal aksiyon (ters split vb.) kayıtları.

     3. `GOOGL` (8-K), `DDOG` (son çeyreklik 10-Q/8-K), `SKHY` (resmi ABD kotasyonu/ADS oranı/F-1/20-F/EPS durumu) ve `META` (son SEC dosyaları) birincil EDGAR kayıtları.

     4. Kullanıcının `GOOGL`, `DDOG`, `SKHY`, `META` içeren broker ekstresi ve manuel portföy maliyet/adet kayıtları.

6. **REV-D Uyumluluğu:** Bölüm 76.7.1 ve Bölüm 85.1 (`MANUAL_PORTFOLIO` kuralı) ile birebir uyumludur.

7. **Gerekli REV-D Değişiklikleri:** Bölüm 76.7.1 ve ilgili evren/mutabakat bölümlerinde `UNVERIFIED` izolasyon adımlarının, minimum `$5.00` fiyat filtresinin, ADS/kurumsal aksiyon doğrulama alanlarının ve broker–manuel mutabakat kurallarının netleştirilmesi.

8. **Çalışma Zamanı / Gerçek Ortam Testi:** Gerçek SEC/EDGAR dosyaları ve broker/manuel portföy kayıtları sağlandığında sembol/ADS eşleşmesi, `$5` altı filtre davranışı ve mutabakat uyuşmazlığı uyarıları test edilmelidir.

## 8. AK-07 NİHAİ DEĞERLENDİRME VE ÖNERİ — DATA SANITY GUARD VE GÜNLÜK FİYAT SIÇRAMASI

**Karar Statüsü:** `RUNTIME_VALIDATION_REQUIRED` *(Çift katmanlı eşik ve kurumsal aksiyon/earnings istisnası tasarımı `RECOMMENDED` olup gerçek piyasa verisiyle kalibrasyon ve çalışma zamanı doğrulaması gerektirir.)*

1. **REV-D'deki Mevcut Durum:** Kural 12 kapsamında SAT motorunun hatalı veriyle zorla satış üretmemesi için **Data Sanity Guard** zorunludur; ayrıca Bölüm 80A.3'te `Earnings Gap` kurumsal/haber tetikleyicileri arasında yer almaktadır. Şartnamede günlük yüzde sıçrama (ör. `%35`) ile volatiliteye göre sigma eşiği (ör. `6σ`), kurumsal aksiyon (split, temettü vb.) ve earnings gap ayrımının nihai parametre sözleşmesi açık bırakılmıştır.

2. **Sorunun Önemi:** Split, temettü veya sağlayıcı fiyat sıçramasının gerçek fiyat düşüşü/sıçraması sanılması, hatalı `EXIT`/`TRIM` sinyallerine veya bozuk skorlara yol açar.

3. **Seçenek Karşılaştırması:**

   * **Seçenek A (Sabit Yüzde Eşiği — ör. `%35`):** Basit ve sezgiseldir; ancak düşük volatiliteli hisselerde aşırı geç, yüksek volatiliteli hisselerde ise gereksiz tetiklenebilir.

   * **Seçenek B (Volatiliteye Duyarlı Sigma Eşiği — ör. `6σ`):** Hisse oynaklığına göre ölçeklenir; ancak kısa pencerelerde veya düşük oynaklık dönemlerinde çok küçük hareketlerde duyarlılaşabilir.

   * **Seçenek C (Hibrit Katmanlı Kontrol — Yüzde + Sigma + Kurumsal Aksiyon / Earnings Doğrulaması):** Aşırı sıçrama ve sigma anomali sinyallerini split/temettü/kurumsal aksiyon ve doğrulanmış earnings gap kayıtlarıyla birlikte değerlendirir.

4. **Risk Değerlendirmesi:** Kurumsal aksiyon verisi doğrulanmadan fiyat atlaması görülmesi veri sağlayıcı hatası ile gerçek gap arasında karışıklık yaratır.

5. **Nihai Öneri:** **Seçenek C (hibrit kontrol)** önerilir:

   * **Önerilen Eşik Kombinasyonu:** Günlük getiri $|r_t| > 0.35$ (`%35`) **VEYA** $|r_t| > 6 \cdot \sigma_{20\text{G}}$ (`6σ`) koşullarından biri tetiklendiğinde fiyat hareketi **anomali adayı** olarak işaretlenir.

   * **Kurumsal Aksiyon Doğrulama Yöntemi:** Anomali adayı oluştuğunda sistem zorunlu olarak kurumsal aksiyon takvimini (`split`, `reverse_split`, `special_dividend`, `ticker_change`) kontrol eder. Doğrulanmış bir kurumsal aksiyon varsa fiyat serisi düzeltme faktörü uygulanana dek SAT değerlendirmesi duraklatılır.

   * **Earnings Gap İstisnası:** Kurumsal aksiyon yoksa ve resmi/doğrulanmış kazanç açıklaması (`earnings_release` zaman damgası $t$ ile uyumlu) + en az iki bağımsız fiyat/haber kaynağı mutabakatı varsa hareket **gerçek `Earnings Gap`** kabul edilir ve Bölüm 80A.3 / 76.8 kuralları işletilir.

   * **Eksik, Bozuk veya Şüpheli Veride Davranış:** Kurumsal aksiyon veya ikincil fiyat doğrulaması eksik/çelişkiliyse ya da sağlayıcı verisi bozuksa SAT motoru zorla satış üretmez; güvenli varsayılan olarak **`HOLD + SAT_DATA_WARNING`** üretir ve durumu audit log'a yazar.

6. **REV-D Uyumluluğu:** Kural 12 ve Bölüm 80A.3'teki `Earnings Gap` istisnası ile uyumludur.

7. **Gerekli REV-D Değişiklikleri:** Data Sanity Guard parametrelerinin (`DAILY_RETURN_SANITY_PCT: 0.35`, `DAILY_SIGMA_SANITY_MULT: 6.0`, `SANITY_VOL_WINDOW: 20`), split/temettü/kurumsal aksiyon doğrulama kuralının, earnings gap istisnasının ve `HOLD + SAT_DATA_WARNING` koşullarının ilgili bölüm ve EK-F parametre sözleşmesine yazılması.

8. **Çalışma Zamanı / Gerçek Ortam Testi:** Split, temettü, earnings gap ve bozuk/eksik fiyat feed senaryolarında `HOLD + SAT_DATA_WARNING` üretildiği ve hatalı satış çıkmadığı çalışma zamanı testleriyle doğrulanmalıdır.

## 9. YEDİ KONUNUN BİRBİRLERİYLE ETKİLEŞİM VE BAĞIMLILIKLARI

* **AK-01 ↔ AK-02:** `PaperTradingGate.can_unlock_live()` (AK-02) üç koşullu canlı geçiş zincirinin (AK-01) ilk kapısıdır; kalite formülü ve kalıcı pencere doğru çalışmadan canlı geçiş uygunluğu güvenilir biçimde değerlendirilemez.

* **AK-03 ↔ AK-05:** `crowding_score` ve skor bileşenlerinin Faz-1 / asimetrik mod kilitleriyle ilişkisi (AK-03), şema alanları, histerezis durumu ve EK-F sabit konsolidasyonu (AK-05) ile doğrudan bağlantılıdır.

* **AK-04 ↔ AK-05 ↔ AK-07:** `TRIM_25` cooldown süresi ve istisnaları (AK-04), `PositionState` / audit şemaları (AK-05) ve `Earnings Gap` / Data Sanity Guard (`HOLD + SAT_DATA_WARNING`, AK-07) ile birlikte çalışır.

* **AK-06 ↔ AK-07:** Doğrulanmamış (`UNVERIFIED`) sembol ve kurumsal aksiyon/fiyat verilerinin ayrıştırılması (AK-06), Data Sanity Guard'ın hatalı veriyle satış üretmesini engelleme (AK-07) hedefiyle bütünleşir.

## 10. REV-D'DE DEĞİŞTİRİLMESİ GEREKEN BÖLÜM VE PARAMETRELERİN TOPLU LİSTESİ

| Hedef Bölüm / Ek | Yapılacak Şartname Güncellemesi | İlgili Konu |
| :--- | :--- | :--- |
| **Bölüm 76.7.1 & Evren/Mutabakat Bölümleri** | `UNVERIFIED` izolasyonu, minimum `$5.00` fiyat filtresi, ADS/EPS/kurumsal aksiyon doğrulaması ve broker–manuel portföy mutabakat kuralları | AK-06 |
| **Bölüm 76.11.0, 76.12 & 85.1** | Canlı geçiş onay zinciri (2/3 quorum, TTL, `nonce`, key rotation) + `PaperTradingGate` bileşenli kalite formülü, rolling 100 kalıcı pencere ve `INSUFFICIENT_DATA` davranışı | AK-01, AK-02 |
| **Bölüm 77 Adım 13, 77A, 78A.8, 79.2, 80A.1, 80A.3** | `crowding_score` Faz-1/asimetrik kapalı kuralı (`0.0`), `TRIM_25` (1 NYSE iş günü) ve istisnaları, ±3 histerezis durum alanları, `PYRAMID_CANDIDATE` / `Effective_RR_Net` semantiği ve Data Sanity Guard / `Earnings Gap` / `HOLD + SAT_DATA_WARNING` kuralları | AK-03, AK-04, AK-05, AK-07 |
| **EK-F (`config/thresholds.yaml`)** | EK-G sabitlerinin EK-F'e taşınması, `ENABLE_PYRAMIDING: false`, Data Sanity Guard eşikleri (`0.35`, `6.0`, `20`), `crowding_score` kapalı varsayılanı ve `TRIM_25 = 1` iş günü teyidi | AK-03, AK-04, AK-05, AK-07 |
| **EK-G.2, EK-G.3, EK-G.4b, EK-G.4c, EK-G.5** | Kanonik şema alan eşitliği (`35/29/34`), `crowding_score` regresyon testinin `19.52` referans değerini doğrulaması ve kalıcı rolling 100 pencere tanımı | AK-02, AK-03, AK-05 |

## 11. GERÇEK UYGULAMA / TEST GEREKTİREN MADDELER

1. **Kriptografik Yetkilendirme ve Kilit Testleri (AK-01):** `nonce` tekrarı, süresi geçmiş TTL, eksik quorum, anahtar rotasyonu ve `LIVE_EXECUTION_ALLOWED=false` kilit testi.

2. **Kalıcı Depo ve Kalite Kapısı Testleri (AK-02):** SQLite/PostgreSQL üzerinde rolling 100 pencere, uygulama yeniden başlatma dayanıklılığı, yetersiz örneklem (`n < 50`) ve çıkış riski yüksek sinyallerin değerlendirilmesi.

3. **Geriye Dönük Uyumluluk ve Şema Doğrulaması (AK-03, AK-05):** Asimetrik mod kapalıyken v6.2.1 (`19.52`) çıktısının korunması, `ENABLE_PYRAMIDING=false` davranışı, ±3 histerezis geçişleri ve şema alan/tip tutarlılığı.

4. **Cooldown ve Data Sanity Guard Çalışma Zamanı Testleri (AK-04, AK-07):** 1 iş günü `TRIM_25` cooldown ve istisnaları ile split/temettü/earnings gap/bozuk veri senaryolarında `HOLD + SAT_DATA_WARNING` davranışı.

5. **Dış Veri Doğrulama ve Mutabakat (AK-06):** Gerçek SEC/EDGAR dosyaları, piyasa fiyatları ve kullanıcının `GOOGL`, `DDOG`, `SKHY`, `META` portföy kayıtları sağlandığında yapılacak doğrulama ve mutabakat.

## 12. NİHAİ KARAR TABLOSU

| Konu | Özet Tasarım Kararı | Karar Statüsü |
| :--- | :--- | :--- |
| **AK-01** | Statik kilit + 2/3 quorum, TTL, `nonce` ve key rotation içeren imzalı yetkilendirme hibriti; `LIVE_EXECUTION_ALLOWED: false` korunur. | `OWNER_APPROVAL_REQUIRED` |
| **AK-02** | Gerçekleşmiş PCR/R/R uyumu, whipsaw-free ve PIT tamlığı bileşenli kalite skoru + kalıcı SQLite/PG rolling 100 pencere; eksik veride kapı kapalı. | `OWNER_APPROVAL_REQUIRED` |
| **AK-03** | Asimetrik/Faz-1 kapalıyken `crowding_score` katkısı `0.0`; `19.52` v6.2.1 referans çıktısı korunur, `10.0` kanonikleştirilmez. | `RECOMMENDED` |
| **AK-04** | `TRIM_25` cooldown süresi **1 NYSE iş günü**; Hard Stop, Temel Tez Çöküşü ve `Z_price > 3.0` istisnaları korunur. | `RECOMMENDED` |
| **AK-05** | Tek kanonik şema (`35/29/34` alan + `last_exit_risk_score`), sabitlerin EK-F'e taşınması, `PYRAMID_CANDIDATE` Faz-2 bayrağına bağlanana dek `BUY_CANDIDATE`. | `RECOMMENDED` |
| **AK-06** | Birincil SEC/EDGAR ve mutabakat zorunlu; doğrulanamayan kayıtlar `UNVERIFIED`; 41/42/45/46, `$5` altı, SEC kayıtları ve 4 hisseli portföy dış veri bekler. | `EXTERNAL_DATA_REQUIRED` |
| **AK-07** | Yüzde (`%35`) + sigma (`6σ`) hibrit kontrolü, kurumsal aksiyon/earnings gap ayrımı ve bozuk/eksik veride `HOLD + SAT_DATA_WARNING`. | `RUNTIME_VALIDATION_REQUIRED` |
