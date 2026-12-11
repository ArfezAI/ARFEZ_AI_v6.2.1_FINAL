**YÖNETİCİ ÖZETİ**

ARFEZ AI v7.0’da makro analiz, 6’lı piyasa rejimi (CRISIS_STRESS…RISK_ON), S_Regime bileşeni, Exit_Risk_Score, portföy risk limitleri ve 5 durumlu Kill Switch (NORMAL → RESTRICTED → TRIGGERED → LATCHED → RECOVERING) mevcuttur. Kill Switch eşikleri gerçekleşmiş günlük kayıp/drawdown’a dayanır (L1: günlük ≤ −%2 veya DD ≤ −%8; L2: ≤ −%4 / ≤ −%12; L3: ≤ −%6 / ≤ −%15). Crisis/Stress rejimi ise çoğunlukla aynı gün içi veya gerçekleşmiş hareketlere (VIX, SPX futures, tek günlük kredi spread genişlemesi vb.) bağlıdır.

Eksik olan, **gerçekleşmiş fiyat kaybı oluşmadan önce** makro + kredi/finansal stres + piyasa yapısı (breadth, volatilite yapısı, sektör yayılımı) sinyallerini birden fazla bağımsız alandan birleştiren, süreklilik ve karşılıklı doğrulama gerektiren bir **Global Market Early Warning Engine** ve bunun portföy düzeyinde ortak faktör riskini değerlendiren **Portfolio Risk Overlay** katmanıdır. Mevcut bileşenler bazı riskleri yakalayabilir; ancak bunların tek bir erken uyarı → kademeli risk azaltma → Kill Switch koordinasyonuna nasıl bağlandığı açık ve bütünleşik değildir.

Önerilen çözüm mevcut AL motoru, SAT/Exit_Risk_Score, Kill Switch ve rejim mantığını **değiştirmez**; üzerine paralel, salt okunur/etkileyici bir katman ekler. Birincil amaç sermaye korumasıdır; gereksiz satışları önlemek için çoklu alan doğrulaması, süreklilik filtresi ve histerezis zorunludur. Yeniden giriş kuralları da tanımlanır. Tarihsel kriz örnekleri (2008, 2020, 2022, 2023) ile yöntem mantığı desteklenir; sistematik backtest henüz yapılmamıştır ve açıkça belirtilir.

**Sınıflandırma özeti (en kritikler):**
- ZORUNLU: Systemic Risk Engine (çoklu alan birleştirme + süreklilik), Portfolio Risk Overlay (ortak faktör), Early Warning ↔ Kill Switch görev ayrımı, veri zaman damgası standardizasyonu.
- ÖNEMLİ: Credit/Financial Stress Monitor (HY/CCC/CDS/fonlama), Market Structure Radar (breadth kompoziti), yeniden giriş kuralları, tarihsel doğrulama çerçevesi.
- OPSİYONEL: Yüksek frekanslı alternatif veriler, pahalı özel CDS panelleri (ucuz proksilerle başlanabilir).
- GEREKSİZ: Mevcut Kill Switch eşiklerinin rastgele değiştirilmesi, tek göstergeye dayalı kriz ilanı, mevcut Exit_Risk_Score’un yeniden yazılması.

---

**MEVCUT ARFEZ MİMARİSİNİN EKSİKLİKLERİ**

1. **Global Market Early Warning eksikliği**  
   Makro ve rejim var; ancak makro + kredi + yapısal bozulmayı öncü olarak birleştirip “henüz endeks düşmeden” portföy risk kararını besleyen açık motor yoktur. Crisis_Stress çoğunlukla gerçekleşmiş hareketlere dayanır.

2. **Credit Risk ve Financial Stress eksikliği**  
   Tek günlük kredi spread genişlemesi Crisis kriterlerinde geçer; sürekli HY OAS, CCC, IG, bank CDS, TED/proksi fonlama stresi, repo ve tahvil likidite bozulmasının sistemik risk skoruna nasıl gireceği ve portföy kararına nasıl bağlanacağı tanımlı değildir.

3. **Market Structure Risk eksikliği**  
   Breadth, A/D, NH-NL, % hisse 50/200 DMA üstü, sektör yayılımı ve korelasyon artışı sistematik kompozit olarak izlenmez. Endeks hâlâ güçlü görünürken iç bozulma yakalanamaz.

4. **Systemic Risk Engine eksikliği**  
   Farklı alanlardan gelen sinyallerin yoğunluk, süreklilik, karşılıklı doğrulama ve veri kalitesi ile birleştirildiği karar katmanı yoktur. Tek gösterge veya tek alan riski kriz ilan edebilir veya kaçırabilir.

5. **Portfolio Risk Overlay eksikliği**  
   Hisse bazlı Exit_Risk_Score ve temel portföy limitleri vardır; ancak ortak makro/faktör duyarlılığı (AI/tech/semicon cluster, faiz-likidite-kredi ortak beta), stres korelasyon artışı ve “tek tek HOLD görünse bile portföy sistemik risk taşıyor mu?” sorusu açıkça çözülmemiştir.

6. **Early Warning – Kill Switch ayrımının yetersizliği**  
   Kill Switch gerçekleşmiş kayba tepki verir. Erken uyarı ile gerçekleşmiş kayıp koruması birbirinden net ayrılmamış; erken uyarı “kayıp oluşmadan risk azalt” işlevini üstlenmez.

7. **Veri zamanlaması ve güvenilirliği**  
   Farklı seans ve kesim saatleri (önceki kapanış vs açılış sonrası) raporlarda karışabilir. analysis_timestamp, market_data_cutoff, session_state, data_freshness, stale_data_flag, data_quality_status standartlaştırılmamıştır.

8. **Tarihsel test ve yanlış alarm**  
   Erken uyarı mantığının 2008/2020/2022/2023 tipi dönemlerde lead time, false positive oranı ve risk azaltma sonrası kayıp azalması ölçülmemiştir.

---

**HER EKSİKLİK İÇİN ÖNERİLEN ÇÖZÜM**

**1. Global Market Early Warning**  
- Mevcut karşılık: Makro + rejim + Cross-Asset.  
- Neden yetersiz: Gerçekleşmiş hareket ağırlıklı; çoklu alan öncü birleştirme yok.  
- Öneri: GLOBAL MARKET RADAR + FINANCIAL STRESS MONITOR + MARKET STRUCTURE RADAR çıktılarını Systemic Risk Engine’e besle.  
- Veriler: Merkez bankası iletişim/faiz yolu beklentisi, enflasyon sürprizleri, DXY, global PMI/ISM proksi, jeopolitik olay skoru (haber + resmi açıklama), tahvil getiri eğrisi hareketleri.  
- Normalize: Z-score (60–120 iş günü penceresi) veya percentile rank; rejim koşullu eşikler.  
- Yükseltme: ≥2 bağımsız alanda “yüksek” + süreklilik (≥2–3 ardışık gözlem veya hız artışı).  
- Düşürme: Alanların çoğunda normalleşme + histerezis.  
- Yanlış alarm: Tek alan veya tek günlük spike yetersiz; veri kalitesi bayrağı zorunlu.  
- Entegrasyon: Rejim motoruna ve Decision Layer’a girdi; mevcut S_Regime’i besler, yerine geçmez.

**2. Credit Risk & Financial Stress**  
- Mevcut: Crisis kriterlerinde tek günlük kredi spread genişlemesi.  
- Öneri: Ayrı FINANCIAL STRESS MONITOR.  
- Göstergeler (öncelik sırası):  
  - HY OAS (ICE BofA / FRED proksi)  
  - CCC veya düşük kalite spread  
  - IG OAS  
  - Banka/finans sektörü CDS veya bank ETF göreli performansı + finans sektörü kredi proksi  
  - Fonlama stresi proksi (TED benzeri, SOFR–IORB, ticari kâğıt–Tbill)  
  - Repo ve tahvil likidite stresi (bid-ask, hacim, move index benzeri)  
- Normalize: Seviye + 20–60 günlük değişim + percentile.  
- Yükseltme: HY/CCC genişlemesi + fonlama stresi veya bank stresi birlikte.  
- Kaynak: FRED (ücretsiz, gecikmeli), ICE/BofA endeksleri (ücretli veya sınırlı), Bloomberg/Refinitiv (pahalı). Alternatif: ETF bazlı proksi (HYG/LQD spread, XLF göreli).  
- Entegrasyon: Systemic Risk Engine’e yüksek ağırlık; portföy ortak kredi/faiz duyarlılığına girdi.

**3. Market Structure Risk**  
- Mevcut: Sınırlı cross-asset/breadth bahsi.  
- Öneri: MARKET STRUCTURE RADAR kompoziti.  
- Göstergeler: VIX seviyesi + term structure (contango/backwardation), SPX/NDX 50/200 DMA konumu, Market Breadth (A/D line, % hisse 50/200 DMA üstü), NH-NL, sektör yayılımı (eşit ağırlıklı vs piyasa ağırlıklı fark), 60–90 günlük korelasyon matrisi ortalaması artışı, liderlik daralması (en güçlü 10–20 hisse katkısı).  
- Amaç: Endeks henüz kırılmadan iç bozulmayı yakalamak.  
- Yükseltme: Breadth bozulması + yükselen korelasyon + VIX yapısı bozulması birlikte.  
- Kaynak: Ücretsiz/endeks verisi sağlayıcılar, Yahoo/Polygon vb. (kalite kontrolü şart), profesyonel breadth verisi (ücretli).

**4. Systemic Risk Engine**  
- Tek alan/tek gün yasağı.  
- Skor = ağırlıklı alan skorları × süreklilik çarpanı × veri kalitesi çarpanı × karşılıklı doğrulama bonusu.  
- Alanlar bağımsız olmalı (kredi ≠ breadth ≠ makro).  
- Çıktı: NORMAL / EARLY_WARNING / RISK_ESCALATION / SYSTEMIC_CRISIS.

**5. Portfolio Risk Overlay**  
- Ortak faktör yükleri (faiz, kredi, likidite, büyüme/AI-tech cluster).  
- Stres korelasyon artışı senaryosu.  
- “Hisse bazlı sinyaller olumlu olsa bile portföy sistemik risk taşıyor mu?” sorusu.  
- Çıktı: risk azaltma önerisi (kademeli TRIM yüzdesi veya nakit artırma) + gerekçe.

**6. Early Warning – Kill Switch ayrımı**  
- Early Warning: öncü, kademeli, tersine çevrilebilir risk azaltma.  
- Kill Switch: gerçekleşmiş kayıp/koruma, daha sert, mevcut eşikler korunur.  
- Early Warning, Kill Switch’i tetiklemez; yalnızca Decision Layer ve risk bütçesini etkiler. Kill Switch her zaman önceliklidir.

**7. Veri zamanlaması**  
- Her veri noktası için zorunlu meta: analysis_timestamp (UTC), market_data_cutoff, session_state (pre/open/close/after), data_source, data_freshness (dakika), stale_data_flag, data_quality_status.  
- Karşılaştırma yalnızca aynı session_state ve cutoff içinde yapılır.

**8. Tarihsel test**  
- Event study + rolling window false positive ölçümü. Gerekli veri setleri ve prosedür aşağıda tanımlanır. Backtest yapılmadıysa “kanıtlanmış” iddiası yasaktır.

---

**ÖNERİLEN GLOBAL MARKET EARLY WARNING MİMARİSİ**

```
GLOBAL MARKET RADAR          →  makro, CB, faiz/tahvil, enflasyon, DXY, jeopolitik, global büyüme
FINANCIAL STRESS MONITOR     →  HY/CCC/IG spreads, CDS/bank stresi, fonlama, likidite, repo/tahvil
MARKET STRUCTURE RADAR       →  VIX yapısı, breadth, A/D, NH-NL, DMA konumu, sektör yayılımı, korelasyon
                ↓
        SYSTEMIC RISK ENGINE
   (çoklu alan + süreklilik + güvenilirlik + karşılıklı doğrulama)
                ↓
        PORTFOLIO RISK OVERLAY
   (ortak faktör, stres korelasyonu, konsantrasyon, etki tahmini)
                ↓
        ARFEZ DECISION LAYER
   NORMAL | EARLY_WARNING | RISK_ESCALATION | SYSTEMIC_CRISIS
                ↓
   (mevcut) S_Regime / Exit_Risk_Score / Risk Budget / Position Mgmt / Kill Switch
```

Katmanlar mevcut motorları **besler**, yerlerine geçmez. Tüm çıktılar audit trail’e yazılır.

---

**SYSTEMIC RISK ENGINE KARAR MANTIĞI**

Her alan için 0–100 skor (normalize edilmiş seviye + değişim hızı + percentile).  
Sistemik Risk Skoru (SRS) ≈ Σ (alan_skoru × alan_ağırlığı) × süreklilik_çarpanı × kalite_çarpanı.

Örnek karar kuralları (eşikler kalibrasyona açıktır, kesin bilimsel gerçek değildir):

- **NORMAL**: SRS < eşik_A ve hiçbir alanda “kritik” yok.  
- **EARLY_WARNING**: SRS ≥ eşik_A ve ≥2 bağımsız alanda “yüksek” + en az 2 ardışık gözlem veya hız eşiği. Yeni alım risk bütçesi kısılır, mevcut pozisyonlarda agresiflik azalır.  
- **RISK_ESCALATION**: SRS ≥ eşik_B veya 3 alan yüksek + süreklilik. Kademeli portföy risk azaltma (ör. %15–30 nakit artırma / TRIM önerisi), yeni alım ciddi kısıt.  
- **SYSTEMIC_CRISIS**: SRS ≥ eşik_C veya Crisis_Stress rejimi + kredi/breadth birlikte bozulma. Maksimum temkin; mevcut Kill Switch kuralları zaten devreye girebilir. Early Warning tek başına LATCHED üretmez.

Geçişlerde histerezis zorunlu. Tek gösterge veya tek günlük spike ile seviye atlanmaz. Veri kalitesi düşükse skor cezalandırılır veya “yetersiz veri” bayrağıyla karar ertelenir.

Yeniden giriş / seviye düşürme: Alanların çoğunda normalleşme + SRS’nin belirli süre eşik altında kalması + (opsiyonel) breadth iyileşmesi.

---

**PORTFOLIO RISK OVERLAY TASARIMI**

- Faktör yükleri: faiz (duration benzeri), kredi, likidite, büyüme/AI-tech-semicon ortak beta, dolar.  
- Mevcut pozisyonların faktör maruziyeti + stres senaryosu (korelasyonların 2008/2020 tipi seviyelere çıkması).  
- Konsantrasyon: tek hisse, sektör, faktör.  
- Çıktı: “Portföy Sistemik Risk Skoru” ve önerilen risk azaltma yüzdesi + hangi ortak faktörün baskın olduğu.  
- Hisse bazlı Exit_Risk_Score olumlu olsa bile overlay yüksekse Decision Layer kademeli azaltma önerir.  
- Mevcut Risk Budget ve Position Management ile uyumlu; onları geçersiz kılmaz.

---

**EARLY WARNING – KILL SWITCH GÖREV AYRIMI**

| Boyut | Early Warning Engine | Kill Switch (mevcut) |
|-------|----------------------|----------------------|
| Tetik | Öncü çoklu alan sinyalleri | Gerçekleşmiş günlük kayıp / DD / VaR |
| Amaç | Kayıp oluşmadan risk azaltma | Gerçekleşmiş zararı sınırlama |
| Aksiyon | Kademeli, tersine çevrilebilir, öneri ağırlıklı | Sert (RESTRICTED / %50 azalt / tam kilit) |
| Öncelik | Kill Switch her zaman üstün | — |
| Eşik değiştirme | Hayır | Mevcut L1/L2/L3 korunur |
| Yeniden giriş | Tanımlı normalleşme kuralları | RECOVERING → NORMAL kuralları |

Early Warning, Kill Switch durumunu doğrudan değiştirmez; yalnızca risk bütçesi, yeni alım kapısı ve kademeli TRIM önerilerini etkiler.

---

**VERİ KAYNAKLARI VE MALİYET ANALİZİ**

| Veri Grubu | Örnek Sağlayıcı | Ücretsiz/Ücretli | Sıklık | Tarihsel | Gecikme | Entegrasyon Zorluğu | Not |
|------------|-----------------|------------------|--------|----------|---------|---------------------|-----|
| HY/IG OAS | FRED (BofA), ICE | FRED ücretsiz (gecikmeli); ICE ücretli | Günlük | Var | 1 gün+ | Orta | Ücretsiz ile başla |
| CCC / düşük kalite | ICE, Bloomberg | Ücretli | Günlük | Var | Değişken | Yüksek | Proksi ile başlanabilir |
| CDS (bank/soverign) | Markit, Bloomberg | Pahalı | Günlük/intraday | Sınırlı | Değişken | Yüksek | ETF proksi (XLF) alternatif |
| VIX + term structure | CBOE, ücretsiz kaynaklar | Ücretsiz/ düşük | Günlük/intraday | Var | Düşük | Düşük | ZORUNLU |
| Breadth, A/D, NH-NL | Barchart, StockCharts, profesyonel | Karışık | Günlük | Var | Düşük-orta | Orta | ÖNEMLİ |
| Fonlama proksi (SOFR vb.) | FRED, NY Fed | Ücretsiz | Günlük | Var | Düşük | Düşük | ÖNEMLİ |
| Makro (PMI, enflasyon sürpriz) | FRED, resmi kurumlar | Çoğu ücretsiz | Aylık/haftalık | Var | Resmi takvim | Düşük | Mevcut makro ile birleştir |
| Korelasyon / faktör | Fiyat verisinden hesap | Veri sağlayıcıya bağlı | Günlük | Var | — | Orta | İç hesap |

Pahalı veri (tam CDS paneli, yüksek frekanslı özel breadth) OPSİYONEL; önce FRED + endeks/ETF proksi + hesaplanabilir breadth ile başlanmalıdır. Veri kalitesi ve PIT (point-in-time) zorunludur.

---

**TARİHSEL KRİZ TESTLERİ VE DOĞRULAMA YÖNTEMİ**

Backtest henüz yapılmamıştır; aşağıdaki mantık tarihsel gözlemlere ve literatüre dayanır, “kanıtlanmış performans” iddiası taşımaz.

- **2008**: Kredi spreadleri ve bank stresi hisse çöküşünden aylar önce bozulmaya başladı. Breadth ve likidite de erken bozuldu. Sistem EARLY_WARNING / RISK_ESCALATION üretebilirdi; lead time potansiyeli yüksek. Yanlış alarm riski 2007’deki erken sinyallerde mevcuttu.
- **2020 COVID**: Çöküş çok hızlıydı. Kredi ve likidite stresi ile VIX neredeyse eşzamanlı patladı. Erken uyarı penceresi kısaydı; yine de kredi/likidite + breadth birlikte bozulması SYSTEMIC_CRISIS’e yakın sinyal verebilirdi. Hızlı normalleşme sonrası yeniden giriş kuralları kritik.
- **2022 faiz artışı / tahvil baskısı**: Kredi spreadleri ve faiz duyarlılığı öne çıktı; hisse “düzeltme” görünümünde kaldı uzun süre. Portfolio Overlay (ortak faiz/kredi beta) değerli olurdu. Yanlış alarm riski orta.
- **2023 bölgesel bank stresi**: Bank CDS / finans stresi ve fonlama proksi erken sinyal verdi; geniş hisse piyasası daha sınırlı etkilendi. Tek alan (bank) ile kriz ilan etmeme kuralı burada işe yarardı.

**Doğrulama prosedürü (önerilen)**:
1. Event window: kriz başlangıcından −12 ay ile +3 ay.
2. Metrikler: ilk EARLY_WARNING zamanı, RISK_ESCALATION zamanı, false positive oranı (normal dönemlerde), lead time, risk azaltma sonrası maksimum drawdown farkı (simüle).
3. Veri seti: FRED kredi/fonlama, VIX, günlük endeks + breadth proksi, portföy faktör yükleri.
4. Walk-forward veya out-of-sample krizler.
5. Başarı kriteri: Büyük krizlerde anlamlı lead time + kabul edilebilir false positive + risk azaltmanın drawdown’u düşürmesi.

---

**YANLIŞ ALARM VE GECİKMELİ UYARI RİSKLERİ**

- Yanlış alarm kaynakları: Tek günlük spike, tek alan bozulması, veri gecikmesi/revizyonu, normal volatilite artışı, jeopolitik haber gürültüsü.  
- Önlem: ≥2 bağımsız alan + süreklilik + kalite filtresi + histerezis.  
- Gecikme riski: Aşırı doğrulama isteği. Önlem: Hız (değişim) bileşeni + kritik alan kombinasyonlarında daha düşük süreklilik eşiği.  
- Dengeli tasarım: Erken uyarı eşiği daha hassas, SYSTEMIC_CRISIS eşiği daha sıkı.

---

**ARFEZ v7.0 İLE ENTEGRASYON PLANI**

- **Korunacak**: AL motoru (77), SAT/Exit_Risk_Score (78A), Kill Switch (80) eşikleri ve durum makinesi, mevcut rejim tanımları, Risk Budget, Position Management.  
- **Veri alacak / etkilenecek**: S_Regime (Early Warning skoru girdi), Decision Layer / Portfolio Coordinator, risk bütçesi ayarları, yeni alım kapısı.  
- **Yalnızca bilgilendirilecek**: Hisse bazlı skorlar, stop/take-profit mantığı.  
- Early Warning çıktısı mevcut Kill Switch’i override etmez. Çelişki durumunda Kill Switch ve hard risk kuralları üstündür.  
- Veri zaman damgası standardı tüm raporlara uygulanır.  
- Uygulama sırası: (1) veri meta standardı + Credit/Financial Stress + Structure Radar, (2) Systemic Risk Engine, (3) Portfolio Overlay, (4) Decision Layer durumları, (5) tarihsel doğrulama.

---

**ÖNCELİK SIRASINA GÖRE ÇÖZÜM LİSTESİ**

1. **ZORUNLU** – Systemic Risk Engine (çoklu alan + süreklilik + kalite).  
2. **ZORUNLU** – Early Warning ↔ Kill Switch net görev ayrımı ve Decision Layer durumları (NORMAL / EARLY_WARNING / RISK_ESCALATION / SYSTEMIC_CRISIS).  
3. **ZORUNLU** – Veri zaman damgası ve kalite meta alanları.  
4. **ÖNEMLİ** – Financial Stress Monitor (HY/CCC + fonlama proksi ile başla).  
5. **ÖNEMLİ** – Market Structure Radar (breadth + VIX yapısı + korelasyon).  
6. **ÖNEMLİ** – Portfolio Risk Overlay (ortak faktör + stres korelasyonu).  
7. **ÖNEMLİ** – Yeniden giriş / seviye düşürme kuralları.  
8. **ÖNEMLİ** – Tarihsel event-study ve false-positive ölçüm çerçevesi.  
9. **OPSİYONEL** – Tam CDS paneli, yüksek frekanslı özel veriler.  
10. **GEREKSİZ** – Mevcut Kill Switch sayısal eşiklerinin değiştirilmesi, tek gösterge kriz ilanı, mevcut Exit_Risk_Score’un yeniden yazılması.

---

**AÇIKTA KALAN SORUNLAR VE VERİ İHTİYAÇLARI**

- Kesin sayısal eşikler (SRS eşik_A/B/C, süreklilik gün sayısı) kalibrasyon ve backtest gerektirir; şu an taslak.  
- Ücretsiz vs ücretli kredi verisi trade-off’u: FRED ile başlanabilir ama kalite/gecikme sınırı vardır.  
- Breadth verisinin güvenilir, PIT uyumlu kaynağı netleştirilmeli.  
- Portföy faktör yüklerinin nasıl tahmin edileceği (basit beta vs daha gelişmiş) karar gerektirir.  
- 2020 tipi çok hızlı çöküşlerde lead time’ın pratikte ne kadar olacağı belirsiz.  
- Yeniden giriş kurallarının whipsaw yaratma riski.  
- Gerçek portföy (ör. tech/AI ağırlıklı) üzerinde Overlay’in somut etkisi henüz ölçülmedi.

---

**NİHAİ TEKNİK ÖNERİ**

ARFEZ AI v7.0’a mevcut mimariyi bozmadan paralel bir **Global Market Early Warning + Systemic Risk Engine + Portfolio Risk Overlay** katmanı eklenmelidir. Bu katman:

- Makro, kredi/finansal stres ve piyasa yapısı sinyallerini bağımsız alanlar olarak izler,
- Tek gösterge veya gerçekleşmiş kayıp beklemeden, çoklu doğrulama ve süreklilik ile risk seviyesi üretir,
- Portföyün ortak faktör riskini değerlendirir,
- Early Warning ile Kill Switch’i net ayırır,
- Risk azaldığında kontrollü yeniden girişi tanımlar,
- Tüm kararları audit edilebilir ve veri kalitesine duyarlı tutar.

Birincil başarı ölçütü büyük sistemik dönemlerde sermaye korumasıdır; ikincil ölçüt kabul edilebilir yanlış alarm oranıdır. Uygulama düşük maliyetli proksilerle başlanmalı, tarihsel event-study ile doğrulanmalı ve ancak sonra ana şartnameye (ayrı, onaylı bir ek olarak) taşınmalıdır. Bu aşamada ana şartnameye doğrudan metin eklenmemiştir; yukarıdaki araştırma ve tasarım bağımsız çözüm önerisidir.
