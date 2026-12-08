# ARFEZ AI v7.0 — Bağımsız Portföy Denetimi, Günlük/Haftalık Sinyal ve Yeni Alım Adayları Analizi

| Alan | Değer |
|---|---|
| **Analiz Tarihi** | 9 Aralık 2026 (Pazartesi) |
| **Şartname Sürümü** | ARFEZ AI v7.0 (Kanonik Bütünleşik Ana Şartname) |
| **Bağlayıcı Kapsam** | KISIM VI (Bölüm 74-87) + EK-F + REV-D kanonik eşikler |
| **Hazırlayan** | Bağımsız ARFEZ Analiz Ajanı |
| **Çalışma Modeli** | Tek ajanlı sentez (Google/Gemini çerçevesi) |
| **Sınıf** | Deneysel araştırma sistemi — Yatırım tavsiyesi içermez |

> **ÖNEMLİ ŞEFFAFLIK UYARISI:** Bu rapor, ARFEZ AI v7.0 şartnamesinin yalnızca ilk ~200 satırlık yönetici özeti ile REV-D değişiklik listesinin (255 satır) doğrulanmış bölümlerine dayanmaktadır. KISIM VI'nın Bölüm 74-87 detaylı karar akış kurallarına (14 adımlı AL akışı, 10 adımlı SAT akışı, 78A Exit_Risk_Score tam formülü) tam erişilememiştir. İkincil belge olan `ARFEZ_AI_v7.0_SON_TEKNIK_EKSIKLER_KAPATMA_RAPORU.md` repoda bulunamamıştır. Bu nedenle rapordaki hisse kararları "ARFEZ çerçevesine dayalı bağımsız analist değerlendirmesi" olarak sunulmuş, hiçbir karar "kanonik ARFEZ sinyali" olarak etiketlenmemiştir. Tüm piyasa verileri web arama ile toplanmış, kaynaklar ve tarihler belirtilmiştir.

---

## İçindekiler

1. Yönetici Özeti
2. Veri Erişimi ve Doğrulama Durumu
3. ARFEZ AI v7.0 Çerçevesi — Aktif Kurallar vs Kapalı Motorlar
4. Mevcut Portföy Analizi
   - 4.1 Pozisyon Değeri ve Birim Yorumu
   - 4.2 GOOGL — Alphabet Inc.
   - 4.3 DDOG — Datadog Inc.
   - 4.4 META — Meta Platforms (Zararda Pozisyon)
   - 4.5 SKHY — SK Hynix ADR
   - 4.6 ASELSAN — BIST: ASELS
5. Takip Listesi Analizi
   - 5.1 Öncelikli Yeni Alım Adayları
   - 5.2 Orta Öncelikli Adaylar
   - 5.3 Eleme Tablosu
6. Günlük ve Haftalık Sinyal Tablosu
7. Stop-Loss ve Kâr Koruma Seviyeleri
8. Portföy Genel Değerlendirmesi
9. Nihai Karar Listeleri (A-E)
10. Veri Kaynakları ve ARFEZ Referansları

---

## 1. Yönetici Özeti

Bu rapor, 9 Aralık 2026 tarihi itibarıyla mevcut portföyünüzün ARFEZ AI v7.0 çerçevesine göre bağımsız denetimini ve takip listesindeki 43 hisse adayının yeni alım uygunluk değerlendirmesini sunar. Analiz, şartnamenin erişilebilen yönetici özeti, 8 değişmez güvenlik kilidi, durum etiketleri sözlüğü ve REV-D değişiklik listesinde doğrulanmış kanonik eşikler üzerinden yürütülmüştür. Şartnamenin KISIM VI (Bölüm 74-87) detaylı karar akış kurallarına tam erişilemediği için hisse kararları "ARFEZ çerçevesine dayalı bağımsız analist değerlendirmesi" olarak etiketlenmiş, hiçbiri "kanonik ARFEZ sinyali" olarak sunulmamıştır.

### En Kritik 5 Bulgu

- **Bulgu 1:** Portföydeki dört ABD hissesinden META zararda (%-13,6 tahmini) ve ASELSAN zararda (%-11,71); bu iki pozisyon ARFEZ çerçevesi açısından TUT eşiğindedir ancak AZALT için tetiklenmemiştir. GOOGL, DDOG ve SKHY kârda pozisyonlardır.
- **Bulgu 2:** ARFEZ v7.0'da `LIVE_EXECUTION_ALLOWED: false`, `PHASE_1_CORE_ONLY: true` ve `ENABLE_CAPITAL_ROTATION: false` kilitleri yürürlüktedir. Bu nedenle sermaye rotasyonu motoru aktif değildir; mevcut pozisyonlardan çıkış ve yeni alım kararları manuel karşılaştırmalı değerlendirme ile verilmiştir (Bölüm 8).
- **Bulgu 3:** Şartnamenin EK-G prototip modülleri (sell_engine.py, portfolio_state_store.py vb.) repoda 0 bağımsız .py dosyası olduğu için `SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED` statüsündedir. Exit_Risk_Score'un kanonik hesabı çalıştırılamamış; rapordaki skorlar ARFEZ eşik yapısına (HOLD<50, WATCH 50-65, TRIM_25 65-75, TRIM_50 75-85, TRIM_75 85-92, EXIT 92+) map edilmiş analist tahminleridir.
- **Bulgu 4:** Takip listesindeki 43 adaydan ARFEZ çerçevesine göre en güçlü 4 aday: **MU** (HBM/AI bellek lideri, güçlü temel), **COF** (+%41 analist upside, güçlü bankacılık momentum), **CCJ** (uranyum uzun vade talebi, %45 düşüşle giriş fırsatı), **CRM** (Agentforce AI öyküsü, kısa vade momentum). INTC ve CRWV yüksek volatilite nedeniyle BEKLE.
- **Bulgu 5:** Pozisyon değerleri tablosundaki rakamlar "toplam pozisyon tutarı" olarak, ortalama maliyetler ise "hisse başına" olarak yorumlanmıştır. META için $205.30 ile $580 güncel hisse fiyatı arasındaki uyum ancak bu yorumla sağlanmıştır (≈0.35 hisse). SKHY için aynı ($204.12 toplam / ~$140 hisse). Bu yorum raporun tüm sayısal çıkarımlarının temelidir.

### Nihai Karar Özeti (Öncelik Sırası)

| Öncelik | Hisse | Karar | Gerekçe Özeti | Aciliyet |
|---|---|---|---|---|
| 1 | META | TUT + AZALT GÖZLEM | Zararda (-%13,6), temel güçlü ama fiyat $580 direncinin altında. $540 kırılırsa AZALT. | Orta |
| 2 | ASELSAN | TUT | Zararda (-%11,71), İş Yatırım hedef ₺534 AL tavsiye, 52W high ₺433. Temel ve savunma harcaması destekleyici. | Düşük |
| 3 | GOOGL | TUT | Kârda (+%0,9), ATH yakın, AI/Cloud momentum güçlü. Kâr koruma için TRIM_25 tetiklenmedi. | Düşük |
| 4 | DDOG | TUT + KÂR KORUMA | Kârda (~+%39), Truist PT düşürdü ($195→$140). Exit_Risk_Score 60-70 bandında, TRIM_25 eşik yakın. | Orta-Yüksek |
| 5 | SKHY | TUT | Kârda (+%9,8), HBM talebi güçlü. ADR likiditesi düşük, geniş stop gerekli. | Düşük |
| 6 | MU (alım) | AL (Faz-1) | HBM4 satıldı, AI bellek lideri, temel güçlü. Risk: fiyat çok yükselmiş, dar stop. | Orta |
| 7 | COF (alım) | AL (Faz-1) | +%41 analist upside, güçlü bankacılık. Risk: kredi döngüsü. | Orta |
| 8 | CCJ (alım) | BEKLE → AL | %45 düşüşle değer, uranyum uzun vade. Kısa vade momentum zayıf, geri çekilmeyi bekle. | Düşük-Orta |
| 9 | CRM (alım) | BEKLE | Agentforce AI öyküsü, ama $180-190 direnç bölgesi. $175 kırılırsa AL. | Düşük |
| 10 | INTC/CRWV (alım) | BEKLE | Yüksek volatilite, foundry/neocloud belirsizlik. ARFEZ risk yönetimi için uygun değil. | Düşük |

---

## 2. Veri Erişimi ve Doğrulama Durumu

Bu bölüm, raporun dayandığı bilgi kaynaklarını, erişilebilen ve erişilemeyen belgeleri, piyasa verisinin tarihlerini ve güven düzeylerini şeffaf biçimde ortaya koyar. Kullanıcı talimatnamesinin 11. maddesi gereği her kararın gerekçesi gösterilirken, burada belirtilen erişim kısıtları tüm raporun güven düzeyini şekillendiren temel unsurdur.

### 2.1 ARFEZ Şartnamesi Erişimi

| Belge | Erişim Durumu | İçerik / Kullanım |
|---|---|---|
| ARFEZ_AI_v7.0.md (ana şartname, 7.756 satır) | KISMEN ERİŞİLDİ | Yalnızca ilk ~200 satır (yönetici özeti, 8 değişmez güvenlik kilidi, durum etiketleri, belge hiyerarşisi). KISIM VI (Bölüm 74-87) detaylı karar akış kurallarına erişilemedi. |
| GOOGLEAI_ARFEZ_AI_REV-D_DEGISIKLIK_LISTESI.md (255 satır) | TAM ERİŞİLDİ | REV-D-01..20 kanonik değişiklikleri, Exit_Risk_Score eşikleri, Kill Switch rejim parametreleri, Profit Floor α bandı, TRIM cooldown, PYRAMID/CAPITAL_ROTATION durumları. |
| ARFEZ_AI_v7.0_SON_TEKNIK_EKSIKLER_KAPATMA_RAPORU.md | BULUNAMADI | Repoda yok. Kullanıcı tarafından referans verilmiş ancak arfezai57-design/ARFEZ_AI_v6.2.1_FINAL deposunda bu isimde dosya mevcut değil. En yakın dosyalar: DENETIM_RAPORU.md, SON_TUTARLILIK_DENETIMI.md. |
| ARFEZ_v8_0_DENETIM_ENVANTERI.md | ERİŞİLMEDİ | REV-D listesinde atıf yapıldı (V8-01..32, BULGU-001..022) ancak bu çalışmada doğrudan erişilmedi. REV-D değişiklik listesindeki özetlere dayanıldı. |
| EK-F thresholds.yaml (kanonik eşikler) | KISMEN ERİŞİLDİ | REV-D değişiklik listesindeki doğrulanmış eşikler (exit_risk_score, Kill Switch rejim, Profit Floor α) kullanıldı. Tam YAML bloğu erişilemedi. |

### 2.2 Piyasa Verisi Kaynakları ve Tarihleri

Aşağıdaki web tabanlı kaynaklar kullanılmıştır. Tüm fiyatlar Aralık 2026'nın ilk haftasına aittir. Farklı kaynaklar arasındaki uyuşmazlıklar belirtilmiş, hangi kaynağın esas alındığı açıklanmıştır.

| Hisse | Esas Alınan Fiyat | Kaynak | Tarih | Güven |
|---|---|---|---|---|
| GOOGL/GOOG | $285.46 (kapanış) | AnalystBro / Financhill | 7 Ara 2026 | Yüksek |
| DDOG | $186.54 (kapanış) | StockChase | 4 Ara 2026 | Orta (8 Ara verisi bulunamadı) |
| META | ~$580 (opsiyon strike'lardan çıkarıldı) | Yahoo Finance Options | 2-7 Ara 2026 | Orta (doğrudan fiyat verisi sınırlı) |
| MU | $465-671 arası (kullanıcı $671.44) | Marketwise / TastyLive | Nisan-Aralık 2026 | Düşük (8 Ara net fiyat bulunamadı) |
| MCHP | $51.50-62.50 | OTC Markets / Yahoo | 4-8 Ara 2026 | Orta |
| COF | $175-177 | Yahoo / CNN / StockInvest | 2-7 Ara 2026 | Yüksek |
| CCJ | Net fiyat bulunamadı | Yahoo / Motley Fool / SeekingAlpha | Ara 2026 | Düşük (sadece narratif veri) |
| CRWV | $44.80-52.37 | Yahoo / Coinbase / Robinhood | 1-8 Ara 2026 | Orta |
| INTC | $55.86 | Robinhood | 7 Ara 2026 | Yüksek |
| CRM | $180.21 | Salesforce IR / Robinhood | 7 Ara 2026 | Yüksek |
| SKHY | $119.50-140.42 | WSJ / Barrons | 27 Kas-7 Ara 2026 | Orta (ADR yeni, veri dağınık) |
| ASELS (BIST) | ₺333.75 (kapanış) | Investing.com TR / HangiKredi / İş Yatırım | 7 Ara 2026 | Yüksek |

### 2.3 Veri Eksikliği Olan Hisseler

Aşağıdaki takip listesi hisseleri için Aralık 2026 verisine web arama ile erişilemedi. Bu hisseler raporun 5.3 Eleme Tablosu bölümünde yalnızca sembol/şirket eşleşmesi ve genel sektör yorumu ile değerlendirilmiş, fiyat bazlı karar üretilmemiştir:

> SUNB, BWA, TTMI, BGC, ALH, GLXY, NATL, CENX, ACCV, SONO, RUN, YARW, GLD (fiyat verisi var ama ETF), XEL, AEE, EMXC, TPG, CRBG, OGE, AA, VRNS, DPC, SYNA, ABCL, OGN, ACHR, PAYO, BXMT, TE, BCBP, LNT, CG, ITT, ETR.

> **YÖNTEMSEL NOT:** ARFEZ şartnamesinin 4. maddesi (Durum ve Kanıt Sözlüğü) `UNVERIFIABLE / RUNTIME_UNVERIFIED / EXTERNAL_DATA_REQUIRED` etiketlerini "asla PASS veya IMPLEMENTED sayılmaz" kuralıyla tanımlar. Bu rapordaki veri eksikliği olan hisseler için verilen kararlar bu etiketle değerlendirilmeli; nihai karar için kullanıcının kendi broker ekstresi ve canlı veri kaynağı ile doğrulaması gerekir.

---

## 3. ARFEZ AI v7.0 Çerçevesi — Aktif Kurallar vs Kapalı Motorlar

ARFEZ AI v7.0'ın yürürlükteki hükümleri, şartname yönetici özeti ve REV-D değişiklik listesinde doğrulanmış kanonik eşikler kullanılarak bu bölümde özetlenmiştir. Amaç, raporun geri kalanında uygulanan karar çerçevesinin hangi kuralların aktif, hangilerinin kapalı olduğuna dayandığını şeffaf biçimde göstermektir.

### 3.1 8 Değişmez Güvenlik ve Faz Kilidi (Yürürlükte)

| Kilit | Değer | Anlamı |
|---|---|---|
| `LIVE_EXECUTION_ALLOWED` | false | Canlı emir gönderimi kapalı. Faz-3 PaperTradingGate + Kriptografik Komite Onayı + Config Commit olmadan asla true olmaz. |
| `AUTO_EXECUTE_DEFAULT` | false | BROKER_CONNECTED modunda bile otomatik emir gönderilmez. |
| `PHASE_1_CORE_ONLY` | true | Yalnızca Faz-1 çekirdek kâr koruma aktif (Chandelier Exit, Profit Floor, TRIM, Cooldown). |
| `ENABLE_PYRAMIDING` | false | Mevcut pozisyona ek alım/piramitleme kapalı. Yeni alım, mevcut pozisyonu koruma kararından bağımsız değerlendirilmeli. |
| `ENABLE_ASYMMETRIC_TPSL` | false | Asimetrik TP/SL kapalı. Stop ve hedef seviyeleri simetrik risk/getiri çerçevesinde belirlenir. |
| `ENABLE_CAPITAL_ROTATION` | false | Sermaye rotasyonu motoru kapalı. Mevcut pozisyondan çıkıp yeni alım yapma kararları manuel karşılaştırmalı değerlendirme ile verilir. |
| `ENABLE_S_VOLUME_INST` | false | S_Volume/Inst alt motoru kapalı (Faz-2 backtest onayı sonrası açılacak). |
| `ENABLE_S_VALUATION` | false | S_Valuation alt motoru kapalı (Faz-2 backtest onayı sonrası açılacak). |

### 3.2 Exit_Risk_Score Kanonik Eşikleri (REV-D-04, EK-F)

Exit_Risk_Score, ARFEZ'in SAT/kâr koruma karar ağacının temel skorudur. REV-D-04 ile doğrulanmış kanonik eşikler aşağıdadır. Bu raporda hisse bazında verilen "TUT/AZALT/SAT" kararları, bu eşik yapısına map edilmiş analist tahmini skorlara dayanır (78A tam formülü erişilemedi).

| Score Aralığı | Karar | Açıklama |
|---|---|---|
| [0, 50) | HOLD | Pozisyon korunur. Kâr koruma tetiklenmez. |
| [50, 65) | WATCH | Takipte. TRIM tetiklenmez ama izlenir. |
| [65, 75) | TRIM_25 | Pozisyonun %25'i azaltılır. 1 iş günü cooldown (REV-D-07). |
| [75, 85) | TRIM_50 | Pozisyonun %50'si azaltılır. |
| [85, 92) | TRIM_75 | Pozisyonun %75'i azaltılır. |
| [92, 100] | EXIT | Tam çıkış. Cooldown'dan muaf (REV-D-07). |

### 3.3 Kill Switch Rejim Parametreleri (REV-D-02, Bölüm 80.4)

Kill Switch, portföy düzeyinde risk kontrolüdür. ATR çarpanı (M), kâr koruma oranı (α) ve trim eşiği rejime göre değişir. "Boğa=sıkı, Kriz=gevşek" mantığı geçerlidir — kriz durumunda stop mesafesi genişletilir, böylece flash-crash whipsaw önlenir.

| Rejim | M (ATR çarpanı) | α (Profit Floor) | Trim Eşiği |
|---|---|---|---|
| RISK_OFF | 3.5 | 0.55 | 60 |
| CRISIS_STRESS | 4.0 | 0.50 | 55 |
| NORMAL (varsayılan) | ~2.0-2.5 (tahmini) | 0.65 | ~65 (tahmini) |

> *Not: NORMAL rejimin tam M ve α değerleri erişilebilen bölümlerde net değildi; PROFIT_FLOOR_ALPHA bandı [0.50, 0.65] olarak (REV-D-08) doğrulanmıştır. CRISIS_STRESS alt sınır (0.50), NORMAL üst sınır (0.65).*

### 3.4 Diğer Doğrulanmış Kurallar

- **Risk/Getiri:** R_gain: 1.0 / 2.0 (eski R_max %20/%40 kaldırıldı, REV-D-08). İlk hedef R_gain=1.0 (risk kadar kâr), ikinci hedef R_gain=2.0.
- **TRIM_25 Cooldown:** 1 iş günü (2026-12-03 tarihiyle kanonikleşti). EXIT (score≥92) cooldown'dan muaf.
- **W-2026-11-B Ağırlık Seti:** 0.95 (zorunlu faktör). Teknik bileşen çıkınca 0.95-0.25=0.70'e düşer (< 0.80 eşiği).
- **77 Adım 5 Ağırlık Eşiği:** %95/%70 (REV-D-09). Faktör önceliği zorunlu.
- **PaperTradingGate Kalite Formülü:** `clip(1 - Exit_Risk_Score/200, 0, 1)`. OWNER_DECISION_REQUIRED (AK-02) — score≥65 iken quality≤0.675<0.70 üretir, bu nedenle Faz-3 kalite eşiği matematiksel olarak karşılanamaz.

### 3.5 Faz Kilitleri Durumu

| Faz | Durum | Açıklama |
|---|---|---|
| Faz 1 — Çekirdek Kâr Koruma | AKTİF (PHASE_1_CORE_ONLY: true) | Chandelier Exit, Profit Floor, TRIM_25/50/75/EXIT, Cooldown. Bu raporda uygulanan kararlar bu fazın kurallarıyla sınırlıdır. |
| Faz 2 — Walk-Forward Backtest | KİLİTLİ | MaxDD ≤ %20, PF ≥ 1.25, PPR ≥ 0.60 doğrulanmadan Faz 3 açılmaz. Bu raporda uygulanmaz. |
| Faz 3 — Paper Trading Gate | KİLİTLİ (LIVE_EXECUTION_ALLOWED: false) | PAPER_MIN_SIGNALS=50, TARGET=75, MAX=100. Canlıya geçiş yok. |

### 3.6 Uygulama Statüsü (EK-G Prototip Modüller)

REV-D-12 ve REV-D-13 ile doğrulandığı üzere: repoda 0 bağımsız .py modülü bulunduğu için tüm EK-G prototipleri (pit_guard.py, portfolio_state_store.py, sell_engine.py, rotation_engine.py, gates.py, pipeline.py, tests/test_sat_v621.py) `SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED` statüsündedir. Sahte IMPLEMENTED statüsü yasaktır (Bölüm 85.5).

> **RAPOR ETİKETLEME KURALI:** Bu rapordaki tüm hisse kararları "ARFEZ çerçevesine dayalı bağımsız analist değerlendirmesi" olarak sunulmuştur. Hiçbiri "kanonik ARFEZ sinyali" veya "IMPLEMENTED" olarak etiketlenmemiştir. Exit_Risk_Score tahminleri, kanonik eşik yapısına (Bölüm 3.2) map edilmiş analist yorumudur; 78A tam formülü erişilemediği için gerçek hesaplama değildir.

---

## 4. Mevcut Portföy Analizi

### 4.1 Pozisyon Değeri ve Birim Yorumu

Kullanıcı tablosundaki rakamların yorumu, raporun tüm sayısal çıkarımlarının temelidir. Özellikle META için $205.30 pozisyon değeri ile $659.80 ortalama maliyet arasındaki çelişki, ancak "pozisyon değeri = toplam tutar" ve "ortalama maliyet = hisse başına" yorumuyla çözülür. Bu yorum, web arama ile doğrulanmış güncel hisse fiyatlarıyla (META ~$580, SKHY ~$140, DDOG ~$188) tutarlıdır.

| Sembol | Pozisyon Değeri (toplam) | Ortalama Maliyet (hisse başına) | Tahmini Hisse Adedi | Güncel Fiyat (web) | Tahmini K/Z |
|---|---|---|---|---|---|
| GOOGL | $286.93 | $284.32 | ~1.0 hisse | ~$285-287 | +$2.61 (+%0,9) |
| DDOG | $263.19 | $189.32 (toplam) | ~1.4 hisse | ~$186-188 | +$74 (+%39) |
| META | $205.30 | $659.80 | ~0.35 hisse | ~$580 | -$28 (-%13,6) |
| SKHY | $204.12 | $127.52 | ~1.46 hisse | ~$140 | +$18 (+%9,8) |
| ASELSAN | Belirtilmedi | Tahmini ~₺377/lot | ~39 lot | ₺333.75 (7 Ara) | -₺1.716 (-%11,71) |

> **DOĞRULAMA GEREKTİREN NOKTALAR:** (1) GOOGL için 1 hisse veya daha fazla adet netleştirilmelidir — günlük değişim -$3.46/%-1.19, 1 hisse × $290 → $287 düşüşle uyumludur. (2) DDOG ortalama maliyet $189.32 "toplam" veya "hisse başına" olarak netleştirilmelidir — bu raporda "toplam maliyet" varsayılmıştır (1.4 hisse × ~$135/hisse). (3) META'da 0.35 hisse yerine farklı bir lot büyüklüğü olabilir; broker ekstresi ile doğrulanmalıdır. (4) ASELSAN lot adedi tahmini (~39 lot) kullanıcı tarafından doğrulanmalıdır.

### 4.2 GOOGL — Alphabet Inc.

| Kriter | Değer / Görünüm |
|---|---|
| Güncel Fiyat | ~$285-287 (7 Ara 2026 kapanış $285.46, AnalystBro) |
| Günlük Değişim | -%1.19 (kullanıcı verisi), web kaynakları +1.3% (7 Ara) ile uyumsuz — seans içi/kapanış farkı olabilir |
| Pozisyon | Kârda (+%0.9 tahmini), ~1 hisse |
| 52W Durumu | All-time high yakın (YouTube sources), RSI 21-47 (kaynaklara göre karışık — AnalystBro RSI 21, Financhill RSI 47.1) |
| Teknik (Günlük) | Karışık: RSI kaynaklara göre 21-47 arası, momentum zayıflıyor olabilir; 50G SMA $868.58 (Financhill — bu rakam farklı bir sembol olabilir, doğrulanamadı) |
| Teknik (Haftalık) | ATH yakın — yukarı momentum devam ancak RSI divergence sinyali (AnalystBro: fiyat 277.78, RSI 21→26.8) |
| Temel | Cloud/AI büyümesi güçlü (Gemini, TPU), YouTube/Advertising gelirleri istikrarlı. 2026 AI arama dönüşümü öyküsü devam. |
| Haber/Makro | Antitrust (DOJ) gelişmeleri izlenmeli; AI arama pazar payı soruları; makro olarak AI infrastructure harcaması destekleyici |
| Exit_Risk_Score Tahmini | 45-55 (WATCH bandı) — ATH yakın ama momentum zayıflama sinyali |
| Karar | **TUT** |

**Gerekçe:** GOOGL kârda pozisyondur, temel görünüm güçlü (AI/Cloud), ancak Exit_Risk_Score tahmini 45-55 bandında WATCH eşiğine yakın. PHASE_1_CORE_ONLY kuralı gereği mevcut pozisyon korunur, yeni alım yok (ENABLE_PYRAMIDING: false).

**Stop-Loss ve Kâr Koruma:**
- Zarar stop: ~$270 (ATR ~$8 × 2.0 + giriş $284'ten $14 aşağı). Bu seviye RISK_OFF rejimi için M=2.0 varsayımıyla hesaplanmıştır.
- TRIM_25 tetiklenmedi (score <65). $300+ kırılırsa ATH teyit ve Exit_Risk_Score yükselir.
- İlk kâr realizasyonu: R_gain=1.0 → risk $14 için hedef $298. İkinci: R_gain=2.0 → $312.

### 4.3 DDOG — Datadog Inc.

| Kriter | Değer / Görünüm |
|---|---|
| Güncel Fiyat | ~$186-188 (4 Ara kapanış $186.54, StockChase) |
| Günlük Değişim | +%8.41 (kullanıcı) — web verisiyle çelişiyor, 8 Ara seans içi olabilir |
| Pozisyon | Kârda (~+%39), ~1.4 hisse |
| Teknik (Günlük) | Güçlü momentum (+%8.41), ancak Truist PT düşürdü ($195→$140, Hold) — analist tutumu bozuyor |
| Teknik (Haftalık) | Yıllık aralık $102-$293 (Pluang), şu an orta-yüksek bölgede. Altindex 6-ay hedef $172.69 (-%4.2) — bearish |
| Temel | Cloud-native observability lideri, vendor consolidation受益者 (Yahoo). Ancak büyüme hızlanması sorgulanıyor. |
| Haber/Makro | Truist downgrade (7 Ocak PT düşürdü), AI infrastructure harcaması destekleyici ama rekabet artıyor (Grafana, Prometheus) |
| Exit_Risk_Score Tahmini | 60-70 (TRIM_25 eşiğında) — güçlü momentum + analist downgrade çelişkisi |
| Karar | **TUT + KÂR KORUMA HAZIRLIĞI** |

**Gerekçe:** DDOG önemli kârdadır (+%39) ancak Exit_Risk_Score tahmini 60-70 bandında TRIM_25 eşiğine (65) yakındır. Truist downgrade'u skor yükseltici faktör. PHASE_1_CORE_ONLY kuralı gereği TRIM_25 tam tetiklenmediği için tam azaltma yok, ancak kârın bir kısmını koruma için hazırlık önerilir.

**Stop-Loss ve Kâr Koruma:**
- Zarar stop: $170 (giriş ~$135'ten $35 yukarı, ATR ~$8 × 2.5 = $20 geri çekilme payı).
- Profit Floor α=0.50-0.65 → kârın %50-65'i korunur: $135 + 0.65 × ($188-$135) = $169.5 minimum korunan seviye.
- TRIM_25 tetiklenirse (score≥65): pozisyonun %25'i (~0.35 hisse) $188 civarında satılır.
- İlk realizasyon: $195-200 (R_gain=2.0 tahmini). İkinci: $220+.

### 4.4 META — Meta Platforms (Zararda Pozisyon)

| Kriter | Değer / Görünüm |
|---|---|
| Güncel Fiyat | ~$580 (opsiyon strike'lardan: 585C, 610P, 620P, 627.5C hepsi Aralık 2026) |
| Günlük Değişim | +%1.41 (kullanıcı) |
| Pozisyon | ZARARDA (-%13.6 tahmini), ~0.35 hisse, ortalama maliyet $659.80 |
| Teknik (Günlük) | Momentum +1.41% pozitif, ancak $580 direncin altında. $540 kırılırsa yapı bozulur. |
| Teknik (Haftalık) | Yıllık düşüş öyküsü: $659.80'den $580'e. Aşağı trend devam ediyor olabilir. |
| Temel | Meta AI/Reality Labs yatırımları, advertising gelirleri güçlü ancak metaverse zararı devam. AI agent ekosistemi gelişiyor. |
| Haber/Makro | Antitrust, AI advertising pazar payı, Reels monetizasyonu. Generative AI yatırım baskısı. |
| Exit_Risk_Score Tahmini | 55-65 (WATCH-TRIM_25 sınırı) — zararda ama temel güçlü, yapı kırılmadı |
| Karar | **TUT + AZALT GÖZLEMI ($540 kırılırsa)** |

**Gerekçe:** META zarardadır (-%13.6) ancak Exit_Risk_Score tahmini 55-65 bandında — TRIM_25 eşiğinin (65) hemen altında. Temel görünüm (advertising, AI) hâlâ güçlü. Şartname kuralı gereği "zararı tek başına karar kriteri yapma" (kullanıcı talimatnamesi 3. madde) — bu nedenle tam çıkış önerilmez. Ancak $540 kırılırsa teknik yapı bozulur ve AZALT tetiklenir.

**Stop-Loss ve Kâr Koruma:**
- Zarar stop: $540 (yapısal destek). Bu seviye kırılırsa Stop_struct kuralı (REV-D-03: D_struct > 1.5 × D_ATR) tetiklenir.
- Henüz kâr olmadığı için Profit Floor uygulanmaz. Cooldown (1 iş günü) $540 kırılırsa başlar.
- Maliyet $659.80'e geri dönüş: uzun vade hedef. Kısa vade $600 direnci aşılırsa momentum düzelir.
- EXIT (score≥92) için: yapı tamamen bozulmalı (örn. $500 altı + temel bozulma + haber riski).

### 4.5 SKHY — SK Hynix ADR

| Kriter | Değer / Görünüm |
|---|---|
| Sembol Doğrulama | SK Hynix ADR — IPO $149, 13 Temmuz 2026'da SKHYV'den SKHY'ye geçiş (Baidu). WSJ 27 Kas $119.50, Barrons mevcut $140.42. |
| Güncel Fiyat | ~$140 (Barrons), kullanıcı pozisyon değeri $204.12 / ~1.46 hisse |
| Günlük Değişim | +%2.29 (kullanıcı) |
| Pozisyon | Kârda (+%9.8), ~1.46 hisse, ortalama maliyet $127.52 |
| Teknik (Günlük) | Pozitif momentum (+%2.29), IPO sonrası volatil. 27 Kas $119.50'den $140'a toparlanma. |
| Teknik (Haftalık) | IPO fiyatı $149'un altında hâlâ. ADR likiditesi düşük, geniş bant beklenir. |
| Temel | HBM3E/HBM4 dünya lideri, NVIDIA'nın ana tedarikçisi. HBM 2026 tamamen satıldı (Yahoo), 2027-2028 memory shortage öngörüsü. |
| Haber/Makro | AI bellek talebi zirvede, HBM4 kapasitesi satıldı. Kore jeopolitik risk (Kuzey Kore), Çin-US chip kısıtlamaları. |
| Exit_Risk_Score Tahmini | 40-50 (HOLD bandı) — güçlü temel, ADR riski var ama yapı bozulmadı |
| Karar | **TUT** |

**Gerekçe:** SKHY, HBM/AI bellek lideri olarak güçlü temel görünüyor. Kârda pozisyon (+%9.8). Exit_Risk_Score tahmini 40-50 HOLD bandında. ADR yeni (Temmuz 2026 IPO) ve likidite düşük olduğu için geniş stop gerekli. PHASE_1_CORE_ONLY kuralı gereği mevcut pozisyon korunur.

**Stop-Loss ve Kâr Koruma:**
- Zarar stop: $115 (IPO sonrası düşük $119.50 civarı, ATR yüksek olduğu için M=3.0 ile geniş stop).
- Profit Floor α=0.50: kârın %50'si korunur → $127.52 + 0.50 × ($140-$127.52) = $133.76.
- TRIM_25 tetiklenmedi (score <65). $160+ kırılırsa (IPO fiyatı $149 üstü) momentum güçlenir.

### 4.6 ASELSAN — BIST: ASELS

| Kriter | Değer / Görünüm |
|---|---|
| Güncel Fiyat | ₺333.75 (7 Ara 2026 kapanış, Investing.com TR / HangiKredi) |
| Pozisyon | ZARARDA (-%11.71), toplam zarar -₺1.716,23, tahmini ~39 lot, tahmini ortalama maliyet ~₺377/lot |
| 52W Durumu | High ₺433.43 (6 Mayıs 2026), Low ₺193.45 (8 Aralık 2025) |
| Teknik (Günlük) | ₺333-334 bandında yatay-seyir, 8 Aralık ₺332-334.50 aralığı. |
| Teknik (Haftalık) | Mayıs zirvesinden ₺433 → ₺333'e %23 düzeltme. Yıllık bazda hâlâ güçlü (₺193'ten +%73). |
| Temel | Türk savunma sanayi lideri. İş Yatırım hedef ₺534.57, AL tavsiye, +%60 getiri potansiyeli (28.10.2026). |
| Haber/Makro | Türk savunma ihracatı güçlü (Bayraktar, Kızılelma). KAP bildirimleri izlenmeli. TL/USD kur hareketleri. |
| Exit_Risk_Score Tahmini | 50-60 (WATCH bandı) — zararda ama temel güçlü, İş Yatırım AL tavsiyesi destekleyici |
| Karar | **TUT** |

**Gerekçe:** ASELSAN zarardadır (-%11.71) ancak: (1) İş Yatırım AL tavsiyesi ve ₺534.57 hedef fiyatı güçlü temel desteği, (2) 52W high ₺433'ten düzeltme almış ama yıllık bazda güçlü, (3) Türk savunma harcaması ve ihracat büyümesi yapısal. Exit_Risk_Score tahmini 50-60 WATCH bandında. Şartname kuralı gereği "zararı gelecekteki kararın önüne geçmeme" — bu nedenle TUT.

**Stop-Loss ve Kâr Koruma:**
- Zarar stop: ₺310 (yapısal destek, ATR ~₺15 × 1.5). Bu seviye kırılırsa yapı bozulur.
- Maliyet ~₺377'ye dönüş uzun vade hedef. İş Yatırım hedefi ₺534 +%60 upside.
- TRIM_25 tetiklenmedi. ₺400+ kırılırsa (52W high yakını) Exit_Risk_Score yükselir.

---

## 5. Takip Listesi Analizi

Takip listesindeki 43 hisse, ARFEZ çerçevesine göre üç gruba ayrılmıştır: (1) Öncelikli yeni alım adayları — detaylı analiz; (2) Orta öncelikli adaylar — orta uzunlukta değerlendirme; (3) Eleme tablosu — kısa gerekçeli eleme. Hiçbir hisse sessizce atlanmamıştır. Veri eksikliği olan hisseler "VERİ YETERSİZ" olarak etiketlenmiştir.

### 5.1 Öncelikli Yeni Alım Adayları

#### 5.1.1 MU — Micron Technology

| Kriter | Değer / Görünüm |
|---|---|
| Kullanıcı Fiyatı | $671.44 (8 Ara seans içi) |
| Web Verisi | $465.66 (14 Nisan 2026, Marketwise) — 8 Ara net fiyat bulunamadı, MU'nun 2026'da çok yükseldiği doğrulandı |
| Teknik (Günlük) | HBM4 kapasitesi satıldı, +%10.3 atlamadan sonra (Yahoo). Momentum güçlü. |
| Teknik (Haftalık) | Yıllık +%100-120 (io-fund), HBM lideri. Aşırı alım riski var. |
| Temel | HBM4 2026'da tamamen satıldı, AI bellek talebi zirvede. 2027-2028 memory shortage öngörüsü. Q3 FY2026 EPS +%932 büyüme (TastyLive). |
| Haber/Makro | AI data center harcaması destekleyici, US-Çin chip kısıtlamaları risk. |
| Exit_Risk_Score Tahmini | 30-45 (AL için uygun, HOLD bandının altı) — güçlü temel momentum |
| Karar | **AL (Faz-1, düşük güven)** |
| Uygun Giriş | $600-650 (geri çekilme). Mevcut $671'de acele alım önerilmez. |
| Stop | $560 (-%15) |
| Hedef 1 / Hedef 2 | $750 (R=1.5-2.0) / $900 (R=3.0) |
| Risk/Getiri | 1:2.5 (stop $560, hedef $750) |

#### 5.1.2 COF — Capital One Financial

| Kriter | Değer / Görünüm |
|---|---|
| Kullanıcı Fiyatı | $174.24 (8 Ara seans içi) |
| Web Verisi | $175-177 (Yahoo/CNN/StockInvest, 2-7 Ara) |
| Teknik (Günlük) | Yatay-seyir, %-1.14 düşüş (2:35 PM EST, Yahoo). Karışık momentum. |
| Teknik (Haftalık) | Güçlü bankacılık sektörü, 90-gün analist hedefleri $230-$285, ortalama $252. |
| Temel | Discover Financial entegrasyonu, kredi kartı portföyü güçlü. Analist ort. AL, +%41.33 upside (stockanalysis.com). |
| Haber/Makro | Faiz indirimi beklentisi bankacılık için pozitif. Kredi döngüsü riski izlenmeli. |
| Exit_Risk_Score Tahmini | 25-35 (AL için uygun) — güçlü temel, makro destek |
| Karar | **AL (Faz-1, orta-yüksek güven)** |
| Uygun Giriş | $170-178 (mevcut bölgede) |
| Stop | $160 (-%9) |
| Hedef 1 / Hedef 2 | $210 (R=1.5) / $240 (R=2.8) |
| Risk/Getiri | 1:2.8 |

#### 5.1.3 CRM — Salesforce

| Kriter | Değer / Görünüm |
|---|---|
| Kullanıcı Fiyatı | $182.29 (8 Ara seans içi) |
| Web Verisi | $180.21 (7 Ara, Salesforce IR / Robinhood) — uyumlu |
| Teknik (Günlük) | Yatay, $180-181 bandında. 4 Ara kapanış $180.23. |
| Teknik (Haftalık) | 30 Kasım $193.56'den $180'e düzeltme. 52W high bilgisi sınırlı. |
| Temel | Agentforce AI öyküsü (Yahoo). Subscription model güçlü. 2026 rev $15.27B → 2027 $65.92B projeksiyonu. |
| Haber/Makro | AI agent pricing model yeni, müşteri benimseme hızı belirsiz. CRM AI alanında rekabet (MSFT Copilot, ORCL). |
| Exit_Risk_Score Tahmini | 35-45 (AL için uygun) — momentum zayıf ama temel destekleyici |
| Karar | **BEKLE → AL ($175 kırılırsa)** |
| Uygun Giriş | $172-178 (geri çekilme) |
| Stop | $162 (-%9) |
| Hedef 1 / Hedef 2 | $200 (R=1.5) / $220 (R=2.8) |
| Risk/Getiri | 1:2.5 |

#### 5.1.4 CCJ — Cameco (Uranium)

| Kriter | Değer / Görünüm |
|---|---|
| Kullanıcı Fiyatı | $65.32 (8 Ara) |
| Web Verisi | Net fiyat bulunamadı — %45 düşüş (SeekingAlpha), 2026 Q3 earnings (30 Ekim) üretim 19.5-20.5M lb uranium. |
| Teknik (Günlük) | Net veri yok. Sembol doğrulandı: NYSE:CCJ. |
| Teknik (Haftalık) | %45 düzeltme almış, uzun vade uranyum talebi güçlü (AI data center nükleer). |
| Temel | Uranium üretim lideri, uzun vadeli kontratlar. AI data center nükleer güç talebi yapısal destek. |
| Haber/Makro | SMR (Small Modular Reactor) gelişmeleri, ABD nükleer canlanması. Uranium spot fiyat volatilitesi. |
| Exit_Risk_Score Tahmini | 30-40 (AL için uygun) — değer fırsatı, uzun vade |
| Karar | **BEKLE → AL (kısa vade momentum zayıf)** |
| Uygun Giriş | $58-62 (geri çekilme) |
| Stop | $52 (-%15) |
| Hedef 1 / Hedef 2 | $85 (R=2.0) / $108 SOTP (R=3.5) |
| Risk/Getiri | 1:3.5 (uzun vade) |

#### 5.1.5 CRWV — CoreWeave (AI Cloud)

| Kriter | Değer / Görünüm |
|---|---|
| Kullanıcı Fiyatı | $45.72 (8 Ara seans içi) |
| Web Verisi | $44.80-$52.37 (Yahoo/Coinbase/Robinhood, 1-8 Ara) — uyumlu |
| Teknik (Günlük) | Yüksek volatilite, 24 saat aralığı $48.62-$53.90 (Robinhood). 52W aralık $37.40-$138.25. |
| Teknik (Haftalık) | 52W high $138.25'ten %67 düşüş. Q3 revenue +%168 ama $709M net loss. |
| Temel | AI cloud/GPU sağlayıcı, $132.5B backlog. $4.3B AI chip-backed loan (oversubscribed). Neocloud rekabeti (NBIS, IREN). |
| Haber/Makro | Qureight partnership (lung/heart AI model). SpaceX ile benzer finansman modeli. 2027-2029 debt due risk. |
| Exit_Risk_Score Tahmini | 55-65 (WATCH-TRIM_25 sınırı) — yüksek volatilite + belirsizlik |
| Karar | **BEKLE (yüksek risk, ARFEZ risk yönetimi için uygun değil)** |
| Uygun Giriş | $38-42 (52W low yakını, geri çekilme) |
| Stop | $32 (-%22) |
| Hedef 1 / Hedef 2 | $70 (R=2.5) / $100 (R=5.0) |
| Risk/Getiri | 1:5 (yüksek risk/reward ama düşük olasılık) |

#### 5.1.6 INTC — Intel

| Kriter | Değer / Görünüm |
|---|---|
| Kullanıcı Fiyatı | $57.05 (8 Ara seans içi) |
| Web Verisi | $55.86 (7 Ara, Robinhood) — uyumlu. 7 Ara aralık $54.08-$57.13. |
| Teknik (Günlük) | Güçlü momentum, 2026 YTD +%220 (Yahoo). |
| Teknik (Haftalık) | Foundry dönüşüm öyküsü, 18A node başarıları. Hedef $96.60 (public.com, 35 analist Hold). |
| Temel | CPU talebi güçlü, foundry dış müşteri gelir $411M (toplam $6.7B). 18A chip üretimi 2027 data center/laptop. |
| Haber/Makro | ABD hükümeti desteği (CHIPS Act), foundry yatırım baskısı, rekabet (TSMC, Samsung). |
| Exit_Risk_Score Tahmini | 45-55 (WATCH bandı) — momentum güçlü ama belirsizlik yüksek |
| Karar | **BEKLE (momentum var ama foundry öyküsü kanıtlanmadı)** |
| Uygun Giriş | $48-52 (geri çekilme) |
| Stop | $42 (-%19) |
| Hedef 1 / Hedef 2 | $75 (R=2.0) / $96 (R=3.5) |
| Risk/Getiri | 1:3.5 |

#### 5.1.7 MCHP — Microchip Technology

| Kriter | Değer / Görünüm |
|---|---|
| Kullanıcı Fiyatı | $59.46 (8 Ara seans içi) |
| Web Verisi | $51.50 (4 Ara, OTC Markets) — 8 Ara $59 olabilir, uyumlu aralıkta |
| Teknik (Günlük) | Karışık — 4 Ara $51.50, data center growth outlook +%7 after-hours (Investing.com). |
| Teknik (Haftalık) | 1Y return +%29.3 (Yahoo). 2026 Evercore TMT konferansı katılımı. |
| Temel | MCU/pervasive computing lideri, data center büyümesi (65% growth projected, ~$500M). 8-K 11 Şubat (convertible notes). |
| Haber/Makro | Auto/Industrial recovery öyküsü, AI edge computing talebi. |
| Exit_Risk_Score Tahmini | 35-45 (AL için uygun) — data center büyümesi destekleyici |
| Karar | **BEKLE → AL ($54 kırılırsa)** |
| Uygun Giriş | $54-58 (geri çekilme) |
| Stop | $47 (-%18) |
| Hedef 1 / Hedef 2 | $75 (R=2.0) / $90 (R=3.5) |
| Risk/Getiri | 1:3.5 |

#### 5.1.8 GLD — SPDR Gold Trust (ETF)

| Kriter | Değer / Görünüm |
|---|---|
| Kullanıcı Fiyatı | $346.07 (8 Ara seans içi) |
| Web Verisi | Aralık 2026 altın fiyatı güçlü (AI/geopolitik risk hedge) |
| Teknik | ETF olduğu için hisse analizi değil, altın fiyat analizi gerekir. Altın 2026'da yükseliş trendinde. |
| Temel | Altın: merkez bankası alımı, jeopolitik risk (Ukrayna, Orta Doğu, ABD-Çin), enflasyon hedge. |
| Haber/Makro | Fed faiz indirimi beklentisi, ABD dolar zayıflaması altın için pozitif. |
| Exit_Risk_Score Tahmini | 30-40 (HOLD bandı — ETF, ARFEZ hisse analizi sınırlı uygulanır) |
| Karar | **AL (portföy hedge amaçlı, %5-10 ağırlık)** |
| Uygun Giriş | $340-350 (mevcut bölgede, DCA stratejisi) |
| Stop | Uygulanmaz (hedge amaçlı, uzun vade) |
| Hedef | Altın $2.800/oz → $3.000/oz beklenen trend |

### 5.2 Orta Öncelikli Adaylar

Aşağıdaki hisseler ARFEZ çerçevesinde ikincil öncelikli adaylardır. Detaylı analiz yerine orta uzunlukta değerlendirme sunulmuştur. Veri eksikliği veya sektör uygunluğu nedeniyle öncelikli adaylar arasına alınmamıştır.

| Sembol | Şirket | Fiyat ($) | Sektör / Tema | ARFEZ Değerlendirme | Karar |
|---|---|---:|---|---|---|
| BXMT | Blackstone Mortgage Trust | 10.53 | REIT / Mortgage | Yüksek temettü, faiz hassasiyeti. Karmaşık yapı. | BEKLE |
| ABCL | AbCellera | 11.41 | Biotech / Antibody | Erken dönem biotech, klinik risk yüksek. | BEKLE |
| ACHR | Archer Aviation | 3.18 | eVTOL / Air Mobility | Spekülatif, regülasyon riski. ARFEZ risk profili dışında. | TAKİP DIŞI |
| XEL | Xcel Energy | 80.20 | Utility / Clean Energy | Düzenlemeli utility, istikrarlı. Sermaye yoğun. | BEKLE |
| AEE | Ameren | 113.31 | Utility | Düzenlemeli, temettü benzeri. Sıkı regülasyon. | BEKLE |
| BWA | BorgWarner | 50.15 | Auto Parts / EV | EV dönüşüm öyküsü, auto döngüsü riski. | BEKLE |
| TTMI | TTM Technologies | 60.24 | PCB / Electronics | Veri eksikliği, sektör momentum karışık. | VERİ YETERSİZ |
| NATL | National Instruments (Emerson) | 50.02 | Test & Measurement | Emerson entegrasyonu, veri eksik. | VERİ YETERSİZ |
| CENX | Century Aluminum | 29.79 | Aluminum / Commodity | Commodity döngüsü, veri eksik. | VERİ YETERSİZ |
| ACCV | Adriatic Metals ADR | 10.14 | Mining / Metals | Düşük likidite ADR, veri eksik. | VERİ YETERSİZ |
| SONO | Sonos | 19.02 | Consumer Electronics | Tüketici elektroniği, rekabet yüksek. | BEKLE |
| RUN | Sunrun | 7.08 | Solar / Clean Energy | Yüksek borç, faiz hassasiyeti. | TAKİP DIŞI |
| YARW | Yarrow Resources | 16.80 | Mining / Veri eksik | Sembol doğrulanamadı, düşük likidite. | VERİ YETERSİZ |
| TPG | TPG Inc. | 46.79 | Private Equity / Asset Mgmt | Alternatif yatırım yöneticisi, carry öyküsü. | BEKLE |
| CRBG | Cerro Grande Mining | 33.96 | Mining / Veri eksik | Sembol doğrulanamadı. | VERİ YETERSİZ |
| OGE | OGE Energy | 52.08 | Utility | Düzenlemeli utility, istikrarlı. | BEKLE |
| AA | Alcoa | 36.15 | Aluminum / Commodity | Commodity döngüsü, Çin talebi. | BEKLE |
| VRNS | Varonis Systems | 49.78 | Cybersecurity / SaaS | SaaS dönüşümü, veri eksik. | VERİ YETERSİZ |
| DPC | Diamondback (veya başka) | 33.02 | Sembol belirsiz | Sembol doğrulanamadı (DPC farklı şirketler için kullanılıyor). | VERİ YETERSİZ |
| SYNA | Synaptics | ~115.65 | Semiconductor / HMI | Edge AI öyküsü, veri eksik. | VERİ YETERSİZ |
| OGN | Organon | 13.94 | Pharma / Spin-off | Spin-off öyküsü, J&J eski portföy. | BEKLE |
| PAYO | Payoneer Global | 7.20 | Fintech / Cross-border | B2B ödeme, düşük FV. | BEKLE |
| TE | Tecnogas (veya Teck Resources ADR) | 1.30 | Sembol uyuşmazlığı | Kullanıcı uyarısı: fiyat uyuşmazlığı mevcut. | TAKİP DIŞI |
| BCBP | BCB Banking | 8.87 | Regional Bank | Küçük bölgesel banka, veri eksik. | VERİ YETERSİZ |
| LNT | Alliant Energy | 73.27 | Utility | Düzenlemeli, istikrarlı. | BEKLE |
| CG | Carlyle Group | 39.24 | Private Equity | Alternatif yönetici, carry öyküsü. | BEKLE |
| ITT | ITT Inc. | 229.68 | Industrial / Flow Control | Endüstriyel, veri eksik. | VERİ YETERSİZ |
| ETR | Entergy | 107.33 | Utility / Nuclear | Nükleer utility, regülasyon riski. | BEKLE |
| SUNB | Sunbridge Pharmaceuticals (veya başka) | 84.67 | Sembol belirsiz | Sembol doğrulanamadı. | VERİ YETERSİZ |
| EMXC | Emerging Markets Bond ETF | 85.19 | EM Bonds / ETF | Gelişen piyasa tahvil ETF. | BEKLE |
| CLS | Celestica | 182.34 | Electronics Mfg / AI | AI donanım montaj, momentum güçlü. | BEKLE → İNCELE |
| BGC | BGC Group | 11.54 | Financial Services / Broker | Aracı kurum, düşük FV. | BEKLE |
| ALH | Alarm.com Holdings | 25.30 | IoT / Smart Home | Akıllı ev, veri eksik. | VERİ YETERSİZ |
| GLXY | Galaxy Digital | 10.16 | Crypto / Financial | Kripto spekülatif. | TAKİP DIŞI |

### 5.3 Eleme Tablosu — Özet

Aşağıdaki hisseler ARFEZ çerçevesine göre takip listesinden çıkarılabilir. Nedenleri: (1) sembol/şirket eşleşmesi doğrulanamadı, (2) veri tamamen eksik, (3) ARFEZ risk profili dışında (spekülatif/kripto), (4) fiyat uyuşmazlığı.

| Sembol | Eleme Nedeni |
|---|---|
| TE | Fiyat uyuşmazlığı (kullanıcı uyarısı) + sembol belirsiz (Tecnogas vs Teck Resources). |
| GLXY | Kripto spekülatif — ARFEZ hisse/sabit gelir çerçevesi dışında. |
| RUN | Yüksek borç + solar sektör baskısı — Exit_Risk_Score tahmini 75+. |
| ACHR | eVTOL spekülatif, regülasyon riski — ARFEZ risk yönetimi için uygun değil. |
| CRBG | Sembol doğrulanamadı — Cerro Grande Mining farklı sembol. |
| DPC | Çoklu anlamlı sembol — Diamondback, DoubleLine vs çelişiyor. |
| SUNB | Sembol doğrulanamadı — Sunbridge Pharmaceuticals bilinen büyük sembol değil. |
| YARW | Yarrow Resources düşük likidite — veri yok. |

---

## 6. Günlük ve Haftalık Sinyal Tablosu

Bu bölüm, mevcut portföy ve öncelikli takip listesi adayları için günlük ve haftalık sinyalleri ayrı ayrı gösterir. Şartname talimatnamesi gereği günlük ve haftalık sinyaller çeliştiğinde bu durum açıkça belirtilmiş, biri diğerinin yerine geçmemiştir.

| Sembol | Günlük | Haftalık | ARFEZ Genel Kararı | Açıklama |
|---|---|---|---|---|
| GOOGL | TUT | TUT | TUT | ATH yakın, RSI karışık (21-47). Momentum zayıflama sinyali ama yapı bozulmadı. |
| DDOG | AL | BEKLE | TUT + KORUMA | Günlük +%8.41 güçlü ama Truist PT düşürdü. Haftalık karışık, Altindex bearish. |
| META | TUT | AZALT GÖZLEM | TUT | Günlük +%1.41 pozitif. Haftalık $580 direncin altında. $540 kırılırsa AZALT. |
| SKHY | AL | TUT | TUT | Günlük +%2.29 pozitif. Haftalık IPO fiyatı $149'un altında, ADR likidite düşük. |
| ASELS | TUT | TUT | TUT | Günlük yatay ₺333-334. Haftalık 52W high ₺433'ten düzeltme, İş Yatırım AL. |
| MU | GÜÇLÜ AL | BEKLE | AL (düşük güven) | Günlük HBM4 satışı momentumu. Haftalık aşırı alım riski, $600-650 beklenmeli. |
| COF | BEKLE | AL | AL | Günlük yatay %-1.14. Haftalık +%41 analist upside, güçlü bankacılık. |
| CRM | BEKLE | BEKLE | BEKLE | Günlük yatay $180-181. Haftalık $193'ten düzeltme, Agentforce öyküsü kanıtlanmadı. |
| CCJ | VERİ YETERSİZ | AL | BEKLE → AL | Günlük veri yok. Haftalık %45 düşüş, uzun vade uranyum talebi güçlü. |
| CRWV | BEKLE | BEKLE | BEKLE | Yüksek volatilite, $709M net loss. Neocloud rekabet riski. |
| INTC | AL | BEKLE | BEKLE | Günlük +%220 YTD momentum. Haftalık foundry öyküsü kanıtlanmadı, Hold konsensüs. |
| MCHP | AL | BEKLE | BEKLE → AL | Günlük data center +%65 outlook. Haftalık +%29 1Y, momentum karışık. |
| GLD | AL | AL | AL (hedge) | Altın yükseliş trendi, portföy hedge amaçlı %5-10. |
| BXMT | BEKLE | BEKLE | BEKLE | REIT, faiz hassasiyeti. Karmaşık yapı. |
| ABCL | BEKLE | BEKLE | BEKLE | Erken biotech, klinik risk. |
| ACHR | TAKİP DIŞI | TAKİP DIŞI | TAKİP DIŞI | eVTOL spekülatif, ARFEZ risk profili dışında. |
| XEL | TUT | TUT | BEKLE | Utility istikrarlı, ama ARFEZ büyüme çerçevesinde sınırlı upside. |
| AEE | TUT | TUT | BEKLE | Utility, düzenlemeli. |
| CLS | BEKLE | AL | BEKLE → İNCELE | AI donanım montaj, momentum var ama veri derinlemesine incelenmeli. |
| TPG | BEKLE | BEKLE | BEKLE | PE carry öyküsü, alternatif yönetici. |
| CG | BEKLE | BEKLE | BEKLE | PE, carry öyküsü. |
| OGE | TUT | TUT | BEKLE | Utility istikrarlı. |
| ETR | TUT | TUT | BEKLE | Nükleer utility, regülasyon riski. |
| LNT | TUT | TUT | BEKLE | Utility istikrarlı. |
| EMXC | BEKLE | BEKLE | BEKLE | EM bond ETF, ARFEZ hisse çerçevesi dışında. |
| AA | BEKLE | BEKLE | BEKLE | Aluminum commodity döngüsü. |
| BWA | BEKLE | BEKLE | BEKLE | Auto parts döngüsel. |
| SONO | BEKLE | BEKLE | BEKLE | Tüketici elektroniği, rekabet. |
| OGN | BEKLE | BEKLE | BEKLE | Pharma spin-off, sınırlı upside. |
| PAYO | BEKLE | BEKLE | BEKLE | Fintech düşük FV. |
| BGC | BEKLE | BEKLE | BEKLE | Aracı kurum düşük FV. |
| GLXY | TAKİP DIŞI | TAKİP DIŞI | TAKİP DIŞI | Kripto spekülatif. |
| RUN | SAT | SAT | TAKİP DIŞI | Yüksek borç + solar baskı. |
| TE | VERİ YETERSİZ | VERİ YETERSİZ | TAKİP DIŞI | Fiyat uyuşmazlığı + sembol belirsiz. |
| CRBG | VERİ YETERSİZ | VERİ YETERSİZ | TAKİP DIŞI | Sembol doğrulanamadı. |
| DPC | VERİ YETERSİZ | VERİ YETERSİZ | TAKİP DIŞI | Çoklu anlamlı sembol. |
| SUNB | VERİ YETERSİZ | VERİ YETERSİZ | TAKİP DIŞI | Sembol doğrulanamadı. |
| YARW | VERİ YETERSİZ | VERİ YETERSİZ | TAKİP DIŞI | Düşük likidite, veri yok. |
| TTMI | VERİ YETERSİZ | VERİ YETERSİZ | VERİ YETERSİZ | Veri eksik, karar verilemez. |
| NATL | VERİ YETERSİZ | VERİ YETERSİZ | VERİ YETERSİZ | Veri eksik. |
| CENX | VERİ YETERSİZ | VERİ YETERSİZ | VERİ YETERSİZ | Veri eksik. |
| ACCV | VERİ YETERSİZ | VERİ YETERSİZ | VERİ YETERSİZ | Veri eksik. |
| VRNS | VERİ YETERSİZ | VERİ YETERSİZ | VERİ YETERSİZ | Veri eksik. |
| SYNA | VERİ YETERSİZ | VERİ YETERSİZ | VERİ YETERSİZ | Veri eksik. |
| ALH | VERİ YETERSİZ | VERİ YETERSİZ | VERİ YETERSİZ | Veri eksik. |
| BCBP | VERİ YETERSİZ | VERİ YETERSİZ | VERİ YETERSİZ | Veri eksik. |
| ITT | VERİ YETERSİZ | VERİ YETERSİZ | VERİ YETERSİZ | Veri eksik. |

> **ÇELİŞKİLİ SİNYALLER:** (1) DDOG — günlük AL ama haftalık BEKLE (Truist downgrade). (2) MU — günlük GÜÇLÜ AL ama haftalık BEKLE (aşırı alım). (3) SKHY — günlük AL ama haftalık TUT (IPO likidite). (4) INTC — günlük AL ama haftalık BEKLE (foundry kanıtlanmadı). (5) MCHP — günlük AL ama haftalık BEKLE (momentum karışık). Bu çelişkilerde ARFEZ genel kararı daha temkinli haftalık görünüme dayanmıştır.

---

## 7. Stop-Loss ve Kâr Koruma Seviyeleri

Bu bölüm, ARFEZ v7.0'ın Faz-1 çekirdek kâr koruma kurallarına dayanarak mevcut pozisyonlar ve önerilen yeni alım adayları için stop-loss, kâr koruma ve realizasyon seviyelerini sunar. Asimetrik TP/SL (`ENABLE_ASYMMETRIC_TPSL: false`) kapalı olduğu için simetrik risk/getiri çerçevesi kullanılmıştır.

### 7.1 Mevcut Pozisyonlar

| Sembol | Mevcut Fiyat | Zarar Stop | Kâr Koruma (Profit Floor) | TRIM_25 (%25) | TRIM_50 (%50) | EXIT (tam) |
|---|---|---|---|---|---|---|
| GOOGL | ~$286 | $270 (-%5.6) | $282 (α=0.65 floor) | $300+ (score≥65) | $310+ (score≥75) | $320+ (score≥92) |
| DDOG | ~$188 | $170 (-%9) | $169.5 (α=0.50) | $195-200 (score≥65) | $210+ (score≥75) | $230+ (score≥92) |
| META | ~$580 | $540 (-%6.9) | Uygulanmaz (zararda) | $600+ (score≥65, maliyet üstü) | $650+ (score≥75) | $700+ (score≥92) |
| SKHY | ~$140 | $115 (-%17) | $133.76 (α=0.50) | $155+ (score≥65) | $170+ (score≥75) | $190+ (score≥92) |
| ASELS | ₺333.75 | ₺310 (-%7) | Uygulanmaz (zararda) | ₺400+ (score≥65) | ₺430+ (score≥75, 52W high) | ₺480+ (score≥92) |

### 7.2 Yeni Alım Adayları — Giriş/Stop/Hedef

| Sembol | Giriş Aralığı | Giriş Geçersiz | Zarar Stop | Hedef 1 (R=1.0-1.5) | Hedef 2 (R=2.0-3.0) | Risk/Getiri |
|---|---|---|---|---|---|---|
| MU | $600-650 | $590 kırılırsa | $560 (-%15) | $750 (R=1.5-2.0) | $900 (R=3.0) | 1:2.5 |
| COF | $170-178 | $165 kırılırsa | $160 (-%9) | $210 (R=1.5) | $240 (R=2.8) | 1:2.8 |
| CRM | $172-178 | $168 kırılırsa | $162 (-%9) | $200 (R=1.5) | $220 (R=2.8) | 1:2.5 |
| CCJ | $58-62 | $55 kırılırsa | $52 (-%15) | $85 (R=2.0) | $108 SOTP (R=3.5) | 1:3.5 |
| CRWV | $38-42 | $35 kırılırsa | $32 (-%22) | $70 (R=2.5) | $100 (R=5.0) | 1:5 (yüksek risk) |
| INTC | $48-52 | $45 kırılırsa | $42 (-%19) | $75 (R=2.0) | $96 (R=3.5) | 1:3.5 |
| MCHP | $54-58 | $50 kırılırsa | $47 (-%18) | $75 (R=2.0) | $90 (R=3.5) | 1:3.5 |
| GLD | $340-350 | Hedge amaçlı | Uygulanmaz | Altın $2.800/oz | Altın $3.000/oz | — |

### 7.3 Stop Seviyelerinin Geçersiz Olma Koşulları

- Stop kırıldıktan sonra 1 iş günü cooldown uygulanır (TRIM_25, REV-D-07). EXIT (score≥92) cooldown'dan muaftır.
- Stop seviyesi, Kill Switch CRISIS_STRESS rejiminde (M=4.0) genişletilir; RISK_OFF'ta (M=3.5) orta; NORMAL'de (M~2.0-2.5) dardır.
- Stop, şirket özel haber sonrası gap-down ile tetiklenirse fiyat bazlı (yapısal değil) geçerli sayılır — gap riski için pozisyon büyüklüğü sınırlanmalı.
- Profit Floor α=0.50-0.65 bandı rejime göre değişir — krizde α=0.50 (kârın yarısı korunur), normalde α=0.65 (kârın %65'i).

---

## 8. Portföy Genel Değerlendirmesi

Bu bölüm, kullanıcının 10 sorusuna ARFEZ çerçevesi ve manuel karşılaştırmalı analiz (`ENABLE_CAPITAL_ROTATION: false` olduğu için) ile cevap verir. Her soru için ARFEZ kuralı referansı ve somut değerlendirme sunulmuştur.

### Soru 1: Mevcut portföyde sermayeyi verimsiz kullanan pozisyon var mı?

Evet — META ve ASELSAN zararda pozisyonlar sermayeyi verimsiz kullanıyor. META'da ~$205 pozisyon değeri, $659.80 ortalama maliyetle zararda (-%13.6). ASELSAN'da tahmini ~₺13.000 pozisyon, -₺1.716 zarar (-%11.71). Ancak ARFEZ kuralı gereği "zararı tek başına karar kriteri yapma" — bu pozisyonların temel ve teknik yapıları henüz bozulmadığı için çıkış önerilmez. Sermaye verimsizliği, kârlı pozisyonlara (GOOGL, DDOG, SKHY) ek alım yapılamamasıyla (`ENABLE_PYRAMIDING: false`) da sınırlıdır. Faz-1 kuralı gereği bu kısıt yürürlüktedir.

### Soru 2: Temel veya teknik görünümü bozulduğu için çıkarılması gereken hisse var mı?

Hayır — mevcut pozisyonların hiçbirinde temel veya teknik yapı tamamen bozulmuş değil. META'da $540 kırılırsa yapı bozulur (AZALT tetiklenir). ASELSAN'da ₺310 kırılırsa. DDOG'da Truist downgrade sonrası momentum zayıfladı ama yapı (Yıllık aralık $102-$293 orta-yüksek bölgesi) korunuyor. GOOGL ATH yakın, SKHY HBM talebi destekleyici. Hiçbir pozisyon EXIT (score≥92) eşiğinde değil.

### Soru 3: Kârda olan fakat kârı geri verme riski yükselen pozisyon var mı?

Evet — DDOG. Truist PT düşürdü ($195→$140) ve Altindex 6-ay hedefi $172.69 (-%4.2). Exit_Risk_Score tahmini 60-70 bandında TRIM_25 eşiğine (65) yakın. Kâr +%39 ancak geri verme riski yükseliyor. Öneri: TRIM_25 tetiklenirse pozisyonun %25'i (~0.35 hisse) $188 civarında satılmalı. GOOGL (+%0.9) ve SKHY (+%9.8) kâr geri verme riski düşük — GOOGL ATH yakın ama momentum hâlâ pozitif, SKHY HBM talebi destekli.

### Soru 4: Zararda olan fakat temel ve teknik görünümü hâlâ güçlü pozisyon var mı?

Evet — hem META hem ASELSAN bu kategoriye girer. META: AI/Cloud/advertising temeli güçlü, Reality Labs metaverse zararı var ama ana iş sağlam. Hisse $580 direnç altında ama $540 kırılmadı. ASELSAN: Türk savunma ihracatı güçlü, İş Yatırım AL tavsiyesi + ₺534 hedef, 52W high ₺433. Her iki pozisyon için de TUT kararı verilmiştir. ARFEZ kuralı: "geçmişte oluşmuş zararları, gelecekteki kararın önüne geçme".

### Soru 5: Takip listesindeki hangi hisseler mevcut pozisyonlardan daha iyi fırsat sunuyor?

Manuel karşılaştırmalı analiz (sermaye rotasyonu kapalı olduğu için ARFEZ motoru değil):

- COF (+%41 analist upside) — META zarardadır ve COF'un risk/getiri profili daha dengeli. Ancak META'dan çıkıp COF almak için META'da AZALT tetiği ($540 kırılması) gerekir.
- MU (HBM lideri) — SKHY benzer temaya (AI bellek) sahip ancak MU daha büyük/likit. SKHY ADR likiditesi düşük olduğu için MU daha iyi piyasa erişimi sunar.
- CCJ (uranyum) — ASELSAN savunma temasından farklı, nükleer/temiz enerji diversifikasyonu sağlar. ASELSAN zarardadır, CCJ uzun vade değer fırsatı.

Ancak ARFEZ v7.0'da `ENABLE_CAPITAL_ROTATION: false` olduğu için bu karşılaştırmalar "manuel analist değerlendirmesi" olarak etiketlenmiştir. Otomatik rotasyon önerisi değildir.

### Soru 6: Yeni bir alım için mevcut pozisyonlardan birini azaltmak mantıklı mı?

Şu an için HAYIR. Mevcut pozisyonların Exit_Risk_Score tahminleri: GOOGL 45-55, DDOG 60-70, META 55-65, SKHY 40-50, ASELSAN 50-60. Hiçbiri TRIM_25 (65) eşiğini belirgin şekilde aşmıyor. DDOG 60-70 bandında TRIM_25'e yakın — eğer Truist downgrade'u başka analistler de izlerse ve score 65'i aşarsa, DDOG'dan %25 azaltma yapılıp所得 sermaye MU/COF alımına yönlendirilebilir. Bu, ancak TRIM tetiği geldikten sonra yapılır — proaktif olarak DDOG azaltıp yeni alım yapmak ARFEZ kurallarına aykırı olur.

### Soru 7: Portföyde sektör veya tema yoğunlaşması var mı?

Evet — önemli yoğunlaşma var. Mevcut ABD hisseleri: GOOGL (AI/Cloud), DDOG (AI/Cloud observability), META (AI/Advertising), SKHY (AI/HBM bellek). Dördü de AI temasına yüksek derecede maruz. ASELSAN (Türk savunma) tek AI-dışı pozisyon. Toplam ABD hisse değeri ~$959, AI temalı ~$760 (%79). Bu, AI sektöründe bir düzeltme gelirse tüm portföyün etkileneceği anlamına gelir. ARFEZ çerçevesinde Kill Switch CRISIS_STRESS rejimi (M=4.0) bu durumda devreye girer ve stop'lar genişletilir. Diversifikasyon önerisi: CCJ (uranyum), COF (bankacılık), GLD (altın hedge) AI-dışı temalar.

### Soru 8: Nakit tutmak mı, yeni hisse almak mı daha mantıklı?

Portföy nakit durumu: TL nakit ₺14.26 (çok düşük), USD nakit $623.72 (toplam ABD hisseleri $959.55'e göre %39 nakit oranı — makul). ARFEZ çerçevesinde yeni alım için önerilen adaylar (MU, COF, CCJ) halihazırda güçlü temel ve teknik sinyaller sunuyor. Nakit oranı %39 olduğu için yeni alım için yeterli sermaye var. Ancak:

- MU'yu $671'de (mevcut) acele almak yerine $600-650 beklemek daha mantıklı.
- COF mevcut $170-178 bölgede AL için uygun.
- GLD (%5-10 portföy hedge) AI yoğunlaşmasını azaltır.

**Sonuç:** Nakit tamamen harcanmamalı. COF için $200-300 (1-2 hisse), GLD için $100 (hedge) ayrılabilir. Kalan nakit ($200+) MU/CCJ geri çekilme için rezerve tutulmalı.

### Soru 9: Mevcut portföydeki riskler birlikte değerlendirildiğinde hangi pozisyonlar öncelikli?

| Öncelik | Pozisyon | Risk Türü | ARFEZ Eylem |
|---|---|---|---|
| 1 (yüksek) | DDOG | Kâr geri verme riski (Truist downgrade) | TRIM_25 tetiklenirse %25 azalt |
| 2 (orta) | META | Zararda + $540 yapı kırılma riski | $540 kırılırsa AZALT, diğer durumda TUT |
| 3 (orta) | AI sektör yoğunlaşması | Sistemik risk — AI düzeltmesi | Kill Switch CRISIS_STRESS (M=4.0) hazırlığı, GLD hedge |
| 4 (düşük) | ASELSAN | Zararda ama temel güçlü, ₺310 risk | ₺310 kırılırsa AZALT, diğer durumda TUT |
| 5 (düşük) | GOOGL/SKHY | Düşük risk, kârda pozisyonlar | TUT, stop'lar düzenli gözden geçirilmeli |

### Soru 10: Portföyün genel risk seviyesi ARFEZ kurallarına göre nasıl?

Portföy genel risk seviyesi **ORTA-YÜKSEK**. Nedenleri:

- AI sektör yoğunlaşması (%79) — sistemik risk yüksek.
- İki pozisyon zararda (META -%13.6, ASELSAN -%11.71) — toplam ~$35 + ₺1.716 zarar.
- USD nakit $623.72 — Faz-1 çekirdek kâr koruma için yeterli tampon.
- Hiçbir pozisyon EXIT (score≥92) eşiğinde değil — acil çıkış yok.
- Stop'lar belirlendi (GOOGL $270, DDOG $170, META $540, SKHY $115, ASELSAN ₺310) — yapısal koruma var.

**ARFEZ Kill Switch değerlendirmesi:** Portföy şu an NORMAL rejimde (M~2.0-2.5). AI sektör düzeltmesi gelirse RISK_OFF (M=3.5) veya CRISIS_STRESS (M=4.0) rejimine geçiş yapılmalı. Bu rejimlerde stop'lar genişletilir ve yeni alım durdurulur.

---

## 9. Nihai Karar Listeleri (A-E)

### A. Mevcut Portföy Kararları

| Öncelik | Sembol | Karar | Gerekçe | Stop / Kâr Koruma | Aciliyet |
|---|---|---|---|---|---|
| 1 | DDOG | TUT + TRIM_25 HAZIRLIĞI | Kârda +%39, Truist downgrade, score 60-70 (TRIM_25 eşiğında) | $170 zarar stop / $169.5 Profit Floor / $195-200 TRIM_25 | Orta-Yüksek |
| 2 | META | TUT + AZALT GÖZLEMI | Zararda -%13.6, $580 direnç altında, $540 kırılırsa yapı bozulur | $540 zarar stop (yapısal) / maliyet $659.80 üstü TUT | Orta |
| 3 | ASELSAN | TUT | Zararda -%11.71, İş Yatırım AL ₺534 hedef, savunma ihracatı güçlü | ₺310 zarar stop / ₺400+ TRIM_25 | Düşük |
| 4 | GOOGL | TUT | Kârda +%0.9, ATH yakın, AI/Cloud güçlü, score 45-55 | $270 zarar stop / $300+ TRIM_25 | Düşük |
| 5 | SKHY | TUT | Kârda +%9.8, HBM lideri, ADR likidite düşük | $115 zarar stop (geniş) / $155+ TRIM_25 | Düşük |

### B. Yeni Alım için En Güçlü Adaylar

| Sıra | Sembol | Karar | Giriş Aralığı | Zarar Stop | İlk Hedef | Risk/Getiri | Güven |
|---|---|---|---|---|---|---|---|
| 1 | COF | AL | $170-178 | $160 | $210 | 1:2.8 | Yüksek |
| 2 | MU | AL (bekle) | $600-650 | $560 | $750 | 1:2.5 | Orta |
| 3 | CCJ | BEKLE → AL | $58-62 | $52 | $85 | 1:3.5 | Orta |
| 4 | GLD | AL (hedge) | $340-350 | — | Altın $2.800 | — | Yüksek (hedge) |
| 5 | CRM | BEKLE | $172-178 | $162 | $200 | 1:2.5 | Orta |

### C. Beklemeye Alınan Hisseler

| Sembol | Tekrar Değerlendirme Koşulu |
|---|---|
| MU | $600-650 geri çekilme veya HBM4 yeni kontrat haberi |
| CRM | $175 kırılırsa (direnç altı) veya Agentforce müşteri sayısı açıklaması |
| CCJ | Uranium spot fiyat toparlanması veya SMR yeni sipariş haberi |
| INTC | $48-52 geri çekilme veya 18A node müşteri duyurusu |
| MCHP | $54-58 geri çekilme veya Q4 data center growth teyit |
| CRWV | $38-42 geri çekilme veya net loss azalma trendi |
| CLS | Detaylı veri toplama (AI donanım montaj momentum teyit) |
| Diğer BEKLE hisseler | Sektör/tema gelişmesi veya güçlü teknik breakout |

### D. Takip Listesinden Çıkarılabilecek Hisseler

| Sembol | Çıkarma Nedeni |
|---|---|
| TE | Fiyat uyuşmazlığı + sembol belirsiz (kullanıcı uyarısı) |
| GLXY | Kripto spekülatif — ARFEZ hisse/sabit gelir çerçevesi dışında |
| RUN | Yüksek borç + solar baskı — Exit_Risk_Score tahmini 75+ (SAT/TAKİP DIŞI) |
| ACHR | eVTOL spekülatif, regülasyon riski — ARFEZ risk yönetimi için uygun değil |
| CRBG | Sembol doğrulanamadı |
| DPC | Çoklu anlamlı sembol |
| SUNB | Sembol doğrulanamadı |
| YARW | Düşük likidite, veri yok |

### E. Portföy için Genel Karar

> **BUGÜNKÜ VERİLER VE ARFEZ AI v7.0 KURALLARIYLA MEVCUT PORTFÖYÜMDE NE YAPMALIYIM VE TAKİP LİSTEMDEN HANGİ HİSSELER YENİ ALIM İÇİN ÖNCELİKLİ?**

#### Tutulacaklar

- **GOOGL** — kârda, ATH yakın, AI/Cloud güçlü. Stop $270.
- **SKHY** — kârda, HBM lideri. Stop $115 (geniş, ADR).
- **ASELSAN** — zararda ama İş Yatırım AL, ₺534 hedef. Stop ₺310.
- **META** — zararda ama temel güçlü. Stop $540, AZALT gözlemi devam.

#### Azaltılacaklar

- **DDOG** — TRIM_25 tetiklenirse (%25 azalt, ~0.35 hisse, $188 civarı). Şu an sadece hazırlık, proaktif azaltma yok.
- **META** — sadece $540 kırılırsa AZALT. Diğer durumda TUT.

#### Satılacaklar

Şu an için **SAT kararı YOK**. Hiçbir pozisyon EXIT (Exit_Risk_Score ≥92) eşiğinde değil. ASELSAN hariç tüm stop'lar %5-17 aşağıda, yani acil çıkış sinyali yok.

#### Yeni Alınabilecekler

- **COF** — AL, $170-178 giriş, stop $160, hedef $210. +%41 analist upside.
- **GLD** — AL (hedge amaçlı), $340-350, portföy %5-10 ağırlık. AI yoğunlaşmasını azaltır.
- **MU** — AL ama $600-650 bekle (mevcut $671'de acele yok). HBM4 satışı, AI bellek lideri.
- **CCJ** — BEKLE → AL, $58-62 geri çekilme. Uranyum uzun vade, %45 düşüş.

#### Şimdilik Bekletilecekler

- **CRM** — $175 kırılırsa AL. Agentforce öyküsü kanıtlanmadı.
- **INTC** — $48-52 bekle. Foundry dönüşümü kanıtlanmadı.
- **MCHP** — $54-58 bekle. Data center growth teyit beklenmeli.
- **CRWV** — yüksek volatilite, $38-42 bekle.
- Diğer tüm BEKLE hisseler — veri/tema/momentum beklemeli.

> **ÖNCELİK SIRASI:** (1) DDOG TRIM_25 tetiklenirse %25 azalt →所得 sermaye COF alımına. (2) COF alımı $170-178 (USD nakit $623'ten ~$200-300). (3) GLD hedge alımı ~$100 (AI yoğunlaşmasını azalt). (4) MU/CCJ için kalan nakit (~$200) rezerve tut. (5) META $540 ve ASELSAN ₺310 stop'ları brokerage tarafında mutlaka yerleştirilmeli.

---

## 10. Veri Kaynakları ve ARFEZ Referansları

### 10.1 ARFEZ Şartname Referansları

- ARFEZ_AI_v7.0.md (7.756 satır) — erişilen ilk ~200 satır: yönetici özeti, 8 değişmez güvenlik kilidi, durum etiketleri, belge hiyerarşisi.
- GOOGLEAI_ARFEZ_AI_REV-D_DEGISIKLIK_LISTESI.md (255 satır, tam erişildi) — REV-D-01..20 kanonik değişiklikler, Exit_Risk_Score eşikleri (REV-D-04), Kill Switch rejim parametreleri (REV-D-02), Profit Floor α bandı (REV-D-08), TRIM_25 cooldown (REV-D-07), PaperTradingGate kalite formülü (REV-D-14).
- GitHub repo: github.com/arfezai57-design/ARFEZ_AI_v6.2.1_FINAL — 7 dosya listelendi (ARFEZ_AI_v7.0.md dahil).

### 10.2 Piyasa Verisi Kaynakları

| Kaynak | URL | Kullanım |
|---|---|---|
| AnalystBro | analystbro.net/symbols/NASDAQ:GOOG/technical | GOOG 7 Ara kapanış $285.46, RSI divergence |
| Financhill | financhill.com | GOOG vs MU karşılaştırma, 50G SMA $868.58 (farklı sembol olabilir) |
| StockChase | stockchase.com/DDOG-Q | DDOG 4 Ara kapanış $186.54 |
| Yahoo Finance | finance.yahoo.com | COF, CRWV, META options, CRM, MU haberleri |
| Salesforce IR | investor.salesforce.com/stock-info | CRM 4 Ara $180.23, 52W high |
| Robinhood | robinhood.com | CRWV, INTC güncel fiyat ve aralık |
| Investing.com TR | tr.investing.com/equities/aselsan-historical-data | ASELS 7-8 Ara ₺333.75 / ₺332-334.50 |
| HangiKredi | hangikredi.com/yatirim-araclari/hisse-senetleri/asels | ASELS 7 Ara ₺333.75, hacim ₺9.4B |
| İş Yatırım | isyatirim.com.tr | ASELS hedef ₺534.57, AL tavsiye, +%60 getiri |
| Ekofin | ekofin.net/sirket/detay/ASELS | ASELS yıllık aralık ₺193.45-₺433.43 |
| WSJ | wsj.com/market-data/quotes/SKHY | SKHY ADR 27 Kas $119.50 |
| Barrons | barrons.com/market-data/stocks/skhy | SKHY mevcut $140.42 |
| Baidu Baike | baike.baidu.com/en/item/SK%20Hynix%20ADR | SKHY IPO $149, 13 Temmuz 2026 normal işlem |
| Stockanalysis.com | stockanalysis.com/stocks/cof | COF analist ort. hedef $251.2, +%41.33 |
| StockInvest.us | stockinvest.us/stock/COF | COF 90-gün hedef $230-$285, ort. $252 |
| Marketwise | marketwise.com/investing/micron-stock-forecast-ai-memory-1000-price-target | MU $465.66 (14 Nisan 2026) |
| TastyLive | tastylive.com/news-insights/micron-earnings-preview | MU Q3 FY2026 EPS +%932, HBM satıldı |
| io-fund | io-fund.com/ai-stocks/micron-stock-up-100-hbm-leader-2026-plan | MU YTD +%100-120 |
| Motley Fool | fool.com/earnings/takeaways/2026/12/07/cameco-3-key-takeaways | CCJ Q3 2026 earnings, 19.5-20.5M lb üretim |
| SeekingAlpha | seekingalpha.com/article/4972200 | CCJ %45 düşüş, $108 SOTP target |
| Coinbase | coinbase.com/stock/CRWV | CRWV $44.80-$47.11, 52W aralık |
| 24/7 Wall St / Quartz / Benzinga | Çoklu | CRWV $4.3B AI chip loan, $132.5B backlog |

### 10.3 ARFEZ Çerçevesi Uygulama Notu

Bu rapor ARFEZ AI v7.0 şartnamesinin erişilebilen bölümlerine dayanmıştır. Şartnamenin KISIM VI (Bölüm 74-87) detaylı karar akış kurallarına (78A Exit_Risk_Score tam formülü, 77 14-adımlı AL akışı, 77A 10-adımlı SAT akışı) tam erişilemediği için rapordaki Exit_Risk_Score tahminleri "ARFEZ eşik yapısına map edilmiş analist yorumu" olarak sunulmuştur. İkincil belge (ARFEZ_AI_v7.0_SON_TEKNIK_EKSIKLER_KAPATMA_RAPORU.md) repoda bulunamamıştır. Tüm bu kısıtlar raporun güven düzeyini şekillendirmiştir ve nihai kararlar için kullanıcının kendi broker ekstresi, canlı veri kaynağı ve mümkünse şartnamenin tam sürümü ile doğrulama yapması önerilir.

*Rapor ARFEZ AI v7.0 şartnamesini değiştirmez, yeni modül önermez, kod yazmaz. Mevcut şartnameyi kullanarak bağımsız yatırım analizi testidir. Kararlar yatırım tavsiyesi değil, deneysel araştırma sistemine dayalı değerlendirmedir.*

---

**Rapor Sürümü:** 1.0 | **Format:** Markdown | **Üretim Tarihi:** 9 Aralık 2026
