# ARFEZ AI v7.0 — BAĞIMSIZ PORTFÖY DENETİMİ VE SİNYAL ANALİZ RAPORU

**Tarih:** 9 Aralık 2026  
**Analiz Modeli:** ARFEZ AI v7.0 (Faz-1 Çekirdek Kâr Koruma Modu Aktif)  
**Hazırlayan:** Bağımsız Portföy Analiz Ajanı (CFA/Investment Banking Standartları)  

---

## 1. YÖNETİCİ ÖZETİ VE PİYASA REJİMİ TESPİTİ

ARFEZ AI v7.0 Bölüm 38.3 ve 76.10 kuralları çerçevesinde mevcut makro ve cross-asset verileri (VIX ~21-28 bandı, faiz indirimi beklentilerindeki dalgalanmalar ve sektör rotasyonları) değerlendirildiğinde, piyasa rejimi **NEUTRAL** ile **HIGH_VOLATILITY** (Yatay/Kararsız) arasında geçiş yapmaktadır. 

**Faz-1 Kısıtlamaları Hatırlatması:**  
Analiz, `PHASE_1_CORE_ONLY: true` kuralına sıkı sıkıya bağlıdır. Bu nedenle `S_Volume/Inst`, `S_Valuation` ve `Capital Rotation` motorları kapalıdır. Kararlar yalnızca Trend (S_trend), Momentum (S_momentum) ve Rejim (S_regime) bileşenleri ile Bölüm 79A'daki Chandelier Exit ve Profit Floor kuralları üzerinden verilmiştir. `LIVE_EXECUTION_ALLOWED: false` olduğundan tüm çıktılar analitik simülasyon niteliğindedir.

---

## 2. MEVCUT PORTFÖY ANALİZİ

*Not: ASELSAN için ARFEZ AI v7.0 Bölüm 74 İlke 2 gereği "BIST/TRY Faz-1 kapsam dışıdır" kuralı uygulanır. Otomatik sinyal üretilmez, manuel izleme notu düşülmüştür.*

| Sembol | Günlük Görünüm | Haftalık Görünüm | Teknik Yapı | Temel/Haber Desteği | ARFEZ Kararı | Gerekçe (Bölüm Referansı) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **GOOGL** | Zayıf (RSI ~39-47, MACD negatif) | Nötr/Zayıf | 50-GHO ($310) altında, kısa vadeli düzeltme | AI yatırımları sürdürülebilir, değerleme makul | **TUT** (İzle) | Bölüm 79A.1: Stop henüz kırılmadı. Trend zayıflasa da ana yapı bozulmadı. |
| **DDOG** | Toparlanma (RSI ~47-61) | Zayıf | 50-GHO ($226) altında, yüksek volatilite | Bulut veri talebi güçlü, ancak değerleme primli | **AZALT** (Kâr Koruma) | Bölüm 79A.2: R_gain yüksekse Profit Floor tetiklenebilir. Volatilite (ATR) geniş. |
| **META** | **VERİ TUTARSIZLIĞI** | **VERİ TUTARSIZLIĞI** | Belirsiz | Reklam gelirleri güçlü, AI entegrasyonu devam ediyor | **BEKLE** (Veri Doğrulama) | Bölüm 76.9: Ortalama maliyet ($659,80) ile pozisyon değeri ($205,30) arasında mantıksal uyumsuzluk var. Hisse başı maliyet ise mevcut piyasa (~$500-$600) üzerinde görünüyor. |
| **SKHY** | Güçlü (RSI > 60) | Güçlü | Hareketli ortalamaların üzerinde, AI bellek talebi | SK Hynix HBM pazarında lider, çarpanlar makul (P/E ~6) | **TUT** | Bölüm 79A.1: Chandelier Exit ile kâr korunarak trend takip edilmeli. |
| **ASELSAN** | N/A | N/A | N/A | N/A | **TAKİP DIŞI** (Sistem) | Bölüm 74 İlke 2: BIST/TRY Faz-1 kapsam dışıdır. Manuel yönetim gerektirir. |

**META İçin Özel Uyarı:** Kullanıcı verisindeki "$659,80 ortalama maliyet" ile "$205,30 pozisyon değeri" çelişkilidir. Eğer bu hisse başı maliyet ise, hisse şu an bu seviyenin altındadır ve derin bir zarardadır. Eğer toplam maliyetse, pozisyon büyüklüğü (lot) bilinmediğinden R_gain ve Profit Floor hesaplanamaz. **Öneri:** Pozisyon detayları doğrulanana kadar yeni alım veya satış kararı ertelenmelidir (WAIT - DATA_QUALITY).

---

## 3. YENİ ALIM İÇİN TAKİP LİSTESİ DEĞERLENDİRMESİ

ARFEZ v7.0 Bölüm 76.7 kuralları uygulanmıştır: 
1. Fiyat < $5.00 olanlar elenir (ACHR, TE).
2. ETF'ler (GLD, EMXC) bireysel hisse skorlama evreni dışındadır (makro korunma aracı olarak değerlendirilebilir).
3. `S_Valuation` kapalı olduğu için temel analiz sadece "kırmızı bayrak" (red flag) kontrolü olarak kullanılmıştır.

### Güçlü Adaylar (AL / BEKLE)
| Sembol | Fiyat (Ref.) | Günlük | Haftalık | ARFEZ Kararı | Gerekçe ve Hedefler |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **CCJ** | ~$65.32 | AL | AL | **AL** | Nükleer enerji trendi güçlü. Fiyat 50-GHO üzerinde. RSI nötr-bölgede. Düşük hacimli düzeltme alım fırsatı. |
| **ITT** | ~$229.68 | TUT | AL | **BEKLE** | Yapısal olarak güçlü ancak kısa vadede dirençte. Kırılım (breakout) teyidi beklenmeli. |
| **MU** | ~$671-733 | Zayıf | Nötr | **BEKLE** | Uzun vadeli AI hikayesi sağlam ancak teknik olarak 50-GHO ($847) altında derin düzeltme yaşıyor. RSI aşırı satımdan dönüyor. Destek teyidi beklenmeli. |
| **INTC** | ~$55-57 | Zayıf | Zayıf | **BEKLE** | RSI aşırı satım bölgesinden çıkıyor ancak MACD hala negatif. "Düşen bıçak" yakalanmaz; 200-GHO üzerinde kapanış beklenmeli. |
| **CRM** | ~$180-182 | Zayıf | Zayıf | **TAKİP DIŞI** | 50-GHO ($220) ve 200-GHO'nun altında, tüm indikatörler satım veriyor. Temel olarak pahalı, teknik olarak zayıf. |

### Hızlı Eleme Tablosu (TAKİP DIŞI / DÜŞÜK ÖNCELİK)
- **ACHR ($3.18), TE ($1.30):** Bölüm 76.7 `MIN_PRICE_USD: 5.0` kuralı gereği elenir.
- **GLD, EMXC:** ETF olduğu için bireysel ARFEZ AL motoru evrenine alınmaz.
- **RUN ($7.08), PAYO ($7.20):** $5 sınırının üzerinde olsa da, yüksek borçluluk ve zayıf nakit akışı (Faz-1'de S_Valuation kapalı olsa da, genel risk profili) nedeniyle düşük öncelik.
- **BWA, SONO, ABCL, OGN, BCBP:** Hacim ve trend zayıflığı nedeniyle şu an için "BEKLE" veya "TAKİP DIŞI".

---

## 4. STOP-LOSS VE KÂR KORUMA YAKLAŞIMI (FAZ-1 KURALLARI)

ARFEZ v7.0 Bölüm 79A kuralları gereği, asimetrik TP/SL (`ENABLE_ASYMMETRIC_TPSL: false`) kullanılmaz. Bunun yerine **Chandelier Exit** ve **Profit Floor** (R-bazlı) uygulanır.

### Mevcut Pozisyonlar İçin Seviyeler
*(Not: ATR(14) değerleri güncel piyasa volatilitesine göre yaklaşık olarak hesaplanmıştır.)*

| Sembol | Mevcut Fiyat (Ref.) | Zarar Stop (Chandelier / Yapısal) | Kâr Koruma (Profit Floor) | İlk Kâr Realizasyonu |
| :--- | :--- | :--- | :--- | :--- |
| **GOOGL** | ~$287 | $265.00 (Son swing low - 1.5 ATR) | $284.00 (Giriş maliyetine yakın, R_gain < 1.0) | $310.00 (50-GHO direnci) |
| **DDOG** | ~$186 | $168.00 (Yüksek ATR nedeniyle geniş) | $189.00 (Kullanıcı maliyeti, R_gain ≈ 1.0 → Breakeven + %2) | $210.00 |
| **SKHY** | ~$127-$158 | $115.00 (Trend desteği) | $127.50 (Kullanıcı maliyeti, R_gain > 1.0 → Kârın %65'i korunur, α=0.65) | $170.00 |

**Kural Hatırlatması (Bölüm 79A.1):** Stop seviyeleri asla gevşetilmez (`Stop_t >= Stop_{t-1}`). Fiyat düştüğünde stop aşağı çekilmez; yalnızca fiyat yükseldikçe Chandelier Exit veya Profit Floor yukarı taşınır.

### Yeni Alım Adayları İçin Seviyeler (Örnek: CCJ)
- **Önerilen Giriş Aralığı:** $63.00 – $66.00
- **Geçersizlik Koşulu:** Günlük kapanışın $60.00 altında olması.
- **Zarar Stop:** $58.50 (Giriş - 2.0 ATR)
- **İlk Hedef:** $75.00 (Risk/Getiri > 1.5)
- **İkinci Hedef:** $85.00

---

## 5. PORTFÖYDEN ÇIKARMA VE YENİ ALIM KARŞILAŞTIRMASI

1. **Verimsiz Sermaye:** META'daki veri tutarsızlığı nedeniyle sermaye verimliliği ölçülemez. DDOG yüksek volatilite ile yatay seyrediyor, sermaye maliyeti yüksek.
2. **Çıkarılması Gerekenler:** CRM ve INTC gibi teknik olarak tüm hareketli ortalamaların altında ve momentumu negatif hisseler, mevcut güçlü portföy (SKHY) ile kıyaslandığında fırsat maliyeti yaratmaktadır.
3. **Kârı Geri Verme Riski:** DDOG'da R_gain 1.0 civarındaysa, Bölüm 79A.2 gereği Breakeven + %2 katmanı aktif edilmeli, aksi halde kâr erimesi riski vardır.
4. **Sermaye Rotasyonu:** `ENABLE_CAPITAL_ROTATION: false` olduğu için sistem otomatik rotasyon yapmaz. Ancak **manuel analist değerlendirmesi** olarak: DDOG'dan kısmi kâr realizasyonu (TRIM_25) yapılıp, bu sermayenin CCJ gibi daha güçlü trenddeki bir adaya kaydırılması, Risk/Getiri profili açısından daha üstündür.
5. **Sektör Yoğunlaşması:** Portföyde GOOGL, META, DDOG ve SKHY ile "Teknoloji/Yarı İletken" ağırlığı yüksektir. Bölüm 76.4 `MAX_SECTOR_WEIGHT: 0.25` kuralı hatırlatılır. Yeni alımlarda Teknoloji dışı (örn. Endüstriyel/CCJ) sektörler tercih edilmelidir.
6. **Nakit Tutma:** Mevcut nakit ($623 USD) düşük seviyededir. Yeni alım için DDOG veya GOOGL'den kısmi kâr realizasyonu (TRIM) yapılması önerilir.

---

## 6. SONUÇ VE SOMUT KARAR LİSTESİ

Aşağıdaki kararlar, ARFEZ AI v7.0'ın Faz-1 kanonik kuralları (Bölüm 77, 77A, 79A, 80) ve güncel piyasa verileri ışığında öncelik sırasına göre düzenlenmiştir.

### A. Mevcut Portföy Kararları
| Öncelik | Sembol | Karar | Gerekçe | Stop / Kâr Koruma | Aciliyet |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | **META** | **BEKLE** | Veri tutarsızlığı (Maliyet vs. Değer). Bölüm 76.9 gereği karar için net veri şart. | Mevcut yapısal stop korunmalı. | Yüksek (Veri temizliği) |
| **2** | **DDOG** | **AZALT (TRIM_25)** | Yüksek volatilite, 50-GHO altı. Kâr koruma (Profit Floor) tetiklenmeye yakın. | Stop: $168.00 / Kâr Koruma: $189.00 | Orta |
| **3** | **SKHY** | **TUT** | Güçlü trend, makul çarpanlar. Chandelier Exit ile kâr korunarak taşınır. | Stop: $115.00 (Dinamik olarak yukarı çekilir) | Düşük |
| **4** | **GOOGL** | **TUT** | Kısa vadeli zayıflık var ancak ana trend ve temel destek intact. | Stop: $265.00 | Düşük |
| **5** | **ASELSAN**| **MANUEL İZLE** | ARFEZ v7.0 Faz-1 kapsamı dışı (Bölüm 74 İlke 2). | Kullanıcının kendi stratejisine bağlı. | N/A |

### B. Yeni Alım İçin En Güçlü Adaylar
| Sıra | Sembol | Karar | Giriş Aralığı | Zarar Stop | İlk Hedef | Risk/Getiri | Güven |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | **CCJ** | **AL** | $63.00 - $66.00 | $58.50 | $75.00 | > 1.5 | Orta-Yüksek |
| **2** | **MU** | **BEKLE** | $650.00 altı destek teyidi | $620.00 | $750.00 | > 1.5 | Orta |
| **3** | **ITT** | **BEKLE** | $225.00 - $230.00 (Kırılım) | $215.00 | $250.00 | > 1.5 | Orta |

### C. Beklemeye Alınacak Hisseler
- **MU, INTC:** Günlük grafikte toparlanma emareleri olsa da, haftalık grafikte 50-GHO altında kalıcı olmaları "BEKLE" (WAIT) gerektirir. Fiyat, 20-GHO üzerinde art arda 2 kapanış yaparsa "AL" sinyaline dönebilir.

### D. Takip Listesinden Çıkarılabilecek Hisseler
- **CRM:** Hem teknik (tüm ortalamaların altında, RSI zayıf) hem de temel (yüksek çarpanlar) olarak zayıf.
- **ACHR, TE:** Bölüm 76.7 `MIN_PRICE_USD: 5.0` kuralını ihlal eder.
- **GLD, EMXC:** Bireysel hisse analiz motoru kapsamı dışındadır (ETF).

### E. Portföy İçin Genel Karar

**Bugünkü veriler ve ARFEZ AI v7.0 kurallarıyla mevcut portföyümde ne yapmalıyım ve takip listemden hangi hisseler yeni alım için öncelikli?**

1. **Tutulacaklar:** **SKHY** (Trend güçlü, kâr koruma aktif), **GOOGL** (Düzeltme aşamasında, ana destek korunuyor).
2. **Azaltılacaklar:** **DDOG**. Volatilite yüksek ve hareketli ortalamaların altında. Bölüm 79A.4 gereği mevcut pozisyonun %25'inin realize edilmesi (TRIM_25), hem riski azaltacak hem de yeni alım için nakit yaratacaktır.
3. **Satılacaklar:** Şu an için zorunlu "EXIT" sinyali (Hard Stop kırılımı veya Temel Tez Çöküşü) mevcut pozisyonlarda tetiklenmemiştir. META'daki veri tutarsızlığı çözülene kadar işlem yapılmamalıdır.
4. **Yeni Alınabilecekler:** **CCJ**. Teknoloji ağırlıklı mevcut portföyü dengeleyecek, güçlü trende sahip ve ARFEZ Faz-1 trend/momentum filtrelerini geçen en iyi adaydır.
5. **Şimdilik Bekletilecekler:** **MU, INTC, CRM**. Teknik teyit (haftalık kapanışın 50-GHO üzerine atması) veya RSI'ın aşırı satımdan net bir şekilde dönmesi beklenmelidir.

---
**Yasal ve Sistem Uyarısı:** Bu rapor, ARFEZ AI v7.0 deneysel araştırma sisteminin kanonik kuralları (Bölüm 74-87) kullanılarak üretilmiş bir simülasyon ve analiz çıktısıdır. `LIVE_EXECUTION_ALLOWED: false` olduğundan hiçbir emir otomatik iletilmez. Nihai kararlar ve risk yönetimi kullanıcı sorumluluğundadır. Yatırım tavsiyesi değildir.
