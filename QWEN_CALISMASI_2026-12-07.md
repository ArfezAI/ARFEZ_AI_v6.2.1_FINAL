# ARFEZ AI v6.2.1 — A5/A6 STOP/TP VE MİKRO YAPI DENETİM RAPORU

**Hazırlayan:** Qwen (Bağımsız Denetim ve Finansal Analiz Ajanı)  
**Tarih:** 07 Aralık 2026  
**Hedef:** A0 (Orkestratör / Risk Komitesi) Değerlendirmesi  

---

## 1. Görev ve Kapsam
Bu rapor, ARFEZ AI v6.2.1 mimarisinde A5 (AL Motoru) ve A6 (SAT Motoru) modüllerinin Stop-Loss (SL) ve Take-Profit (TP) mekanizmalarını, özellikle "kalabalık emir seviyelerinde (yuvarlak sayılar, belirgin destek/dirençler) emirlerin gerçekleşmeden fiyatın geri dönmesi veya stopların gereksiz tetiklenmesi" sorununa yönelik yaklaşımını denetlemek amacıyla hazırlanmıştır. 

**Kapsam Dışı:** Canlı hisse verisiyle işlem yapmak, kod tabanını veya `thresholds.yaml` dosyasını değiştirmek, A7'nin portföy rotasyon kararlarını almak veya çalıştırılmamış testleri (S3) çalışmış gibi sunmak.

---

## 2. Kullanılan Veri ve Kaynaklar
1. **ARFEZ_AI_v6.2.1_FINAL.md** (KISIM VI, Bölüm 74-87, EK-F, EK-G, EK-H)
2. **ARFEZ_A5_GOREV_BELGESI.md** (AL Motoru 14 Adım, Skorlama, Stop-Loss)
3. **ARFEZ_A6_GOREV_BELGESI.md** (SAT Motoru 10 Adım, Exit_Risk_Score, Kâr Koruma)
4. **Haricî Kaynak Dokümantasyonları (S4 Yetenek Kontrolü):** SEC EDGAR API, FRED/ALFRED, Alpaca Market Data, Massive (eski Polygon.io). 
   *Not: Kullanıcı tarafından bu oturumda spesifik bir hisse senedi, OHLCV verisi veya canlı portföy listesi sağlanmamıştır.*

---

## 3. Analiz Yöntemi
- **S1 (Doküman):** Kanonik şartname (KISIM VI) ile A5/A6 görev belgelerindeki formüllerin ve kuralların çapraz kontrolü.
- **S2 (Statik Kod):** EK-G.3 (`sell_engine.py`), EK-G.4c (`pipeline.py`) ve EK-G.5 (`test_sat_v621.py`) içindeki mantıksal akışın ve cebirsel izlerin (algebraic tracing) satır satır incelenmesi.
- **S4 (Haricî Kaynak Yeteneği):** ARFEZ'in talep ettiği veri alanlarının (PIT, L1 NBBO, revizyon) gerçek dünyadaki API'lerde karşılanabilirliğinin dokümantasyon bazlı doğrulanması.
- **S3 (Çalışma Zamanı):** Bu ortamda Python/pytest yürütücüsü bulunmadığından S3 doğrulaması **YAPILAMAMIŞTIR**.

---

## 4. Bulgular (Mevcut ARFEZ vs. Önerilen Yaklaşım Karşılaştırması)

ARFEZ'in "kalabalık seviyelerde gereksiz stop tetiklenmesi" sorununa getirdiği çözümler, literatürdeki en iyi uygulamalarla (Best Practices) aşağıdaki gibi karşılaştırılmıştır:

### 4.1. Stop-Loss Tamponu (Stop Buffer) Mekanizması
- **Mevcut ARFEZ Yaklaşımı (A5/A6):** `Stop_buffer = max(k_atr × ATR, k_wick × Wick_Penetration_60d, k_spread × Spread_avg)`. Long pozisyonlarda `Stop_struct = son_higher_low - Stop_buffer`.
- **Önerilen Alternatif:** Sabit ATR çarpanı veya sadece %X fiyat tamponu.
- **Değerlendirme:** ARFEZ'in `max()` fonksiyonu ile ATR, fitil penetrasyonu ve spread'i birleştirmesi **üstün bir yaklaşımdır**. `Wick_Penetration_60d` (alt fitil P75), "stop hunt" (likidite süpürme) bölgelerini istatistiksel olarak yakalayarak gereksiz stop tetiklenmesini minimize eder. 
- **Risk:** EOD (Gün Sonu) modunda gün içi veri yoksa `Wick_Penetration` ve `Spread_avg` `None` döner. Bu durumda tampon sadece ATR'ye düşer, bu da gün içi volatiliteyi göz ardı ederek stop riskini hafifçe artırır.

### 4.2. Erken Gerçekleşme ve TP Önü Kısmi Realizasyon (Front-Run TP)
- **Mevcut ARFEZ Yaklaşımı (A6 - Bölüm 79B.1):** `High_t > Target_effective` ve `front_run_tp_executed == false` ise, likidite düşükse (Spread > 2× Medyan veya ADV < $20M) pozisyonun %50'si (`TRIM_50`), normalse %25'i (`TRIM_25`) erken realize edilir.
- **Önerilen Alternatif:** Hedef fiyata (Target_raw) kadar beklemek veya sadece Trailing Stop kullanmak.
- **Değerlendirme:** ARFEZ'in `Target_effective = Target_raw - TP_offset` kullanımı ve likiditeye göre kademeli erken çıkış yapması, kalabalık seviyelerdeki "dolum garantisi" sorununu mükemmel çözer. Fiyat hedefe 1 tick kala dönerse (Near-Miss), en azından bir kısmı kârla kapatılmış olur.
- **Net Risk/Getiri Etkisi:** `Effective_RR_Net` formülü, bu erken realizasyonun maliyetler (round-trip) düşüldükten sonra hala 1.5'in üzerinde olup olmadığını garanti eder.

### 4.3. Gap Riski ve Pozisyon Boyutlandırma
- **Mevcut ARFEZ Yaklaşımı (A5 - Bölüm 79.2):** `Q_gap = floor(Equity × STRESS_RISK_BUDGET_PCT / ((Entry - Exit_stress) + c_round_trip))`. `Exit_stress = min(Stop_active, Entry × (1 - |Gap_99|))`.
- **Değerlendirme:** Gap riskini pozisyon boyutunu küçülterek (`Q_final = min(Q_planned, Q_gap, ...)`) yönetmek, stop emrinin gap ile kötü fiyattan dolması riskine karşı en disiplinli kurumsal yaklaşımdır. "Çift Cezalandırma Yasağı" kuralı (risk_pct sabit tutulur, sadece payda büyür) matematiksel olarak kusursuz işler.

---

## 5. Eksiklikler ve Belirsizlikler

1. **EOD Modu Likidite Etiketi (S2):** EK-G.3 kodunda, `data_mode="EOD"` ve `intraday_data_available=False` iken `wick_pct` ve `spread_pct` `None` olsa bile, `liquidity_confidence_level` varsayılan olarak "INFERRED" kalabilmektedir. Şartname (Bölüm 79B.4) bu durumun "UNKNOWN" olarak etiketlenmesini gerektirir. Bu bir kod mantık hatasıdır.
2. **Regresyon Testi Kapsamı (S2):** `test_regression_v621_decision_id_stable` testi, Bölüm 81A.3'te istenen `final_action`, `Q_final`, `stop_price`, `reason_codes` ve `confidence_level` alanlarını doğrulamaz. Sadece 4 girdi değişkeninin hash'ini karşılaştırır. Bu, çıkış mantığında bir hata olsa bile testin "başarılı" geçmesine (False Positive) neden olur.
3. **Canlı Veri Eksikliği (S4):** Belirli bir hisse (örn. NVDA, AAPL) için güncel ATR, Spread veya ADV verisi sağlanmadığından, somut bir `Stop_active` veya `Q_final` hesaplaması yapılamamıştır. 

---

## 6. Çelişkiler

1. **Stop Monotonluğu Tanımları (Görünür Çelişki, Aslında Özellik):**
   - *Bölüm 79.1 (A5):* Asimetrik modda `Stop_active_long = min(Stop_ATR_long, Stop_struct_long)` (Daha korunaklı, girişe yakın stop).
   - *Bölüm 79A.1 (A6):* Trailing stop güncellemesinde `Stop_active_t = max(Stop_{t-1}, CE_SAT_t, PF_SAT_t, Stop_struct_t)`.
   - *Çözüm:* Bu bir çelişki değil, ardışık bir mantıktır. A5 pozisyon *açılırken* en sıkı (min) stopu belirler. A6 pozisyon *açıkken* kâr koruma amacıyla stopu yukarı (max) çeker, ancak asla aşağı (gevşetme) çekmez. Bu, "Stop Monotonluğu" ilkesiyle tam uyumludur.
2. **Crowding Score Katsayısı (S2):** EK-G.3 `compute_volume_inst_score` fonksiyonunda `crowding_score * 10.0` şeklinde bir ekleme yapılmaktadır. Ancak bu çarpan ne `thresholds.yaml` (EK-F) dosyasında ne de Bölüm 78A.4 metninde kanonik olarak tanımlanmıştır. Bu, "Hard-coded" (koda gömülü) bir sihirli sayıdır ve düzeltilmelidir.

---

## 7. Kanıt Seviyesi Özeti

| Bulgu / Kontrol | Kanıt Seviyesi | Gerekçe |
| :--- | :---: | :--- |
| Stop Buffer ve Front-Run TP mantığının şartnameye uygunluğu | **S1** | Bölüm 76.11.7 ve 79B metinleriyle birebir eşleşme. |
| EK-G.3 kodundaki EOD fallback ve hash regresyon boşluğu | **S2** | Statik kod satır satır incelendi, cebirsel izleme yapıldı. |
| SEC/FRED/Alpaca API'lerinin PIT ve L1 NBBO karşılama kapasitesi | **S4** | Resmî API dokümantasyonları incelendi ve doğrulandı. |
| Belirli bir hisse için Stop/TP seviyesi hesaplaması | **YOK** | Kullanıcı girdisi (OHLCV, ATR, Spread) sağlanmadı. |
| `tests/test_sat_v621.py` birim testlerinin başarıyla çalışması | **YOK (S3)** | Ortamda pytest yürütücüsü mevcut değildir. |

---

## 8. Sonuç ve A0'a Devir Notu

**Sonuç:** 
ARFEZ AI v6.2.1'in A5 ve A6 modüllerinde tanımlanan Stop/TP mimarisi, "kalabalık seviyelerde gereksiz stop tetiklenmesi" ve "erken realizasyon" sorunlarına karşı literatürdeki en gelişmiş kurumsal çözümleri (Dinamik Stop Tamponu, R-bazlı Kademeli Profit Floor, Likidite Adaptif Front-Run TP) tutarlı bir şekilde uygulamaktadır. Matematiksel formüller (özellikle `Effective_RR_Net` ve `Q_gap`) çift cezalandırma yapmadan riski doğru yönetmektedir. 

Ancak, kod implementasyonunda (EK-G) şartnameden sapmaya yol açabilecek küçük ama kritik mantık hataları (EOD modu etiketlemesi, eksik regresyon kapsamı, tanımsız crowding çarpanı) tespit edilmiştir.

