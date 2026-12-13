# ARFEZ AI v7.0 — NİHAİ PORTFÖY VE HİSSE KARAR RAPORU

**Rapor tarihi:** 14.12.2026  
**Son tamamlanmış ABD seansı:** 11.12.2026  
**Kanonik kural kaynağı:** `ARFEZ_AI_v7.0.md`  
**Karar modu:** `MANUAL_PORTFOLIO`  
**Kalibrasyon:** `COLD_START`  
**Piyasa rejimi:** `HIGH_VOLATILITY`  
**Rapor statüsü:** `PARTIALLY_VERIFIED — NO_NEW_BUY — PORTFOLIO_RECONCILIATION_REQUIRED`

---

# 0. KARAR PANELİ — ÖNCE SONUÇ

## 0.1. Bugünkü net karar

| Karar alanı | Nihai karar | Uygulama anlamı |
|---|---|---|
| Yeni pozisyon açılışı | **ALMA / WAIT** | Gerçek para modunda `COLD_START_LOCK` nedeniyle yeni alım sinyali üretilemez. |
| Mevcut GOOGL | **HOLD** | Yeni satış/azaltım sinyali hesaplanamadı; pozisyon mutabakatı gerekli. |
| Mevcut DDOG | **HOLD** | Yeni satış/azaltım sinyali hesaplanamadı; pozisyon mutabakatı gerekli. |
| Mevcut META | **HOLD** | Yeni satış/azaltım sinyali hesaplanamadı; pozisyon mutabakatı gerekli. |
| Mevcut SKHY | **HOLD — EKLEME YOK** | Yeni alım için 252 işlem günü geçmiş şartı sağlanmıyor; ADR primi/gap riski ayrıca izlenmeli. |
| Portföy Kill Switch | **NOT COMPUTABLE** | `NORMAL` olduğu kanıtlanmadı; günlük MTM ve drawdown serisi yok. |
| Canlı emir | **YASAK / KAPALI** | `LIVE_EXECUTION_ALLOWED=false`, `AUTO_EXECUTE_DEFAULT=false`. |

**Bu raporun yatırım kararı:** Bugün yeni hisse alma. Mevcut dört pozisyon için veri ve portföy mutabakatı tamamlanmadan otomatik SAT/TRIM/EXIT üretme. Bu, dört hissenin temel/teknik olarak onaylandığı anlamına gelmez; yalnızca mevcut veriyle zorunlu ve doğrulanmış bir çıkış tetikleyicisi gösterilemediği anlamına gelir.

## 0.2. Neden yeni AL yok?

Bu karar yalnızca “veri eksik” gerekçesine dayanmıyor. İki ayrı zorunlu kapı var:

1. **`MANUAL_PORTFOLIO` + `COLD_START`:** v7.0 Bölüm 75.2, gerçek para ile çalışan `MANUAL_PORTFOLIO` ve `BROKER_CONNECTED` modlarında `WAIT("COLD_START_LOCK")` gerektirir. COLD_START sırasında tahmin kaydedilebilir; PAPER modunda yalnız sanal işlem yapılabilir. Gerçek para için tam karar kilitlidir.
2. **`LIVE_EXECUTION_ALLOWED=false`:** Canlı emir iletimi kapalıdır. Bu kilit sohbet kararıyla açılamaz.

Ek olarak `ARFEZ_Score`, kalibre DIR/RET/CLS olasılıkları, P10/P50/P90, tam teknik gösterge seti ve işlem maliyeti sonrası hedefler doğrulanmış biçimde mevcut değildir. Bu nedenle adaylar arasında “en iyi görüneni” seçip AL demek v7.0 karar akışını ihlal eder.

## 0.3. Hangi hisseler öncelikli takipte?

Aşağıdakiler **AL önerisi değildir**. Yapısal adaylar içinden takip önceliği verilmiş hisselerdir:

| Öncelik | Sembol | Takip nedeni | Şu anki karar |
|---:|---|---|---|
| 1 | **MCHP** | Ajan raporunda olumlu rehberlik/FCF bulgusu; teknik ve kalibre skor eksik | `WAIT(COLD_START_LOCK)` |
| 2 | **ETR** | Elektrik/şebeke altyapısı teması; sektör adaptörü gerekli | `WAIT(COLD_START_LOCK)` |
| 3 | **XEL** | Regüle elektrik altyapısı; borç, yatırım getirisi ve değerleme teyidi gerekli | `WAIT(COLD_START_LOCK)` |
| 4 | **AEE** | Elektrik altyapısı; temel/teknik motor girdileri eksik | `WAIT(COLD_START_LOCK)` |
| 5 | **COF** | Finansal şirket; banka adaptörüyle değerlendirme gerekli | `WAIT(COLD_START_LOCK)` |
| 6 | **MU** | Bellek/AI talebi; 17 Aralık bilanço blackout'u | `WAIT(EVENT_OR_REGIME_LOCK)` |

Bu sıralama ARFEZ_Score sıralaması değildir. Kalibre model skoru bulunmadığından yalnızca araştırma önceliğidir.

## 0.4. Mevcut pozisyonlarda ne yapılmalı?

| Sembol | Son rapor fiyatı (11.12 kapanış) | Karar | Satış/azaltım gerekçesi | Stop / hedef |
|---|---:|---|---|---|
| GOOGL | $268.85 | **HOLD** | Exit_Risk_Score, HWM, R_gain ve güncel stop doğrulanmadı | Hesaplanamadı |
| DDOG | $165.35 | **HOLD** | Exit_Risk_Score, HWM, R_gain ve güncel stop doğrulanmadı | Hesaplanamadı |
| META | $687.34 | **HOLD** | Exit_Risk_Score, HWM, R_gain ve güncel stop doğrulanmadı | Hesaplanamadı |
| SKHY | $128.85 | **HOLD — EKLEME YOK** | 252 günlük geçmiş filtresi yeni alımda başarısız; ADR primi/gap riski | Hesaplanamadı |

**Önemli:** “Hesaplanamadı” demek stop yok veya risk yok demek değildir. İlk giriş fiyatı, ilk stop, adet, HWM, son 22 günlük High serisi, ATR(14), güncel kapanış ve pozisyon state kaydı olmadan sayısal stop üretmek uydurma olur.

---

# 1. KARARLARIN KANONİK DAYANAĞI

## 1.1. COLD_START kuralının doğru yorumu

v7.0 Bölüm 75.2'ye göre:
- `PAPER`: COLD_START döneminde yalnız sanal işlem; risk bütçesi `%0.5`.
- `SHADOW`: tahmin ve sanal kayıt.
- `MANUAL_PORTFOLIO`: gerçek para için `WAIT("COLD_START_LOCK")`.
- `BROKER_CONNECTED`: gerçek para için `WAIT("COLD_START_LOCK")`.
- `CALIBRATED`: gerekli OOS tahmin, reliability, Brier, altı aylık paper trading ve kullanıcı onayı koşulları tamamlanınca tam karar akışı.

Dolayısıyla bu rapordaki “yeni AL yok” kararı, COLD_START'ın her modda işlem yapmayı yasakladığı anlamına gelmez. Kullanılan mod `MANUAL_PORTFOLIO` olduğu için gerçek para kararı kilitlidir.

## 1.2. Mevcut pozisyonların HOLD statüsü ne anlama geliyor?

v7.0 Bölüm 79.3 ve 80A Data Sanity Guard uyarınca MANUAL_PORTFOLIO'da pozisyon miktarı, maliyet, nakit, işlem ve MTM kayıtları uzlaştırılmalıdır. Veri/PIT kapısı başarısızsa sistem eksik veriyi zorla satışa çeviremez; `HOLD(DATA_QUALITY)` / `RECONCILIATION_REQUIRED` üretir.

Bu nedenle:
- HOLD, “hisse kesinlikle yükselir” demek değildir.
- HOLD, “şirket temelleri kusursuz” demek değildir.
- HOLD, mevcut kanıtla zorunlu SAT/TRIM/EXIT tetikleyicisinin doğrulanamadığı ve pozisyon state'inin eksik olduğu anlamına gelir.

## 1.3. Sayısal stop ve kâr-al fiyatları neden raporlanamıyor?

v7.0 Bölüm 79.1 ve 79A.1–79A.2 şu girdileri gerektirir:
- Giriş fiyatı ve başlangıç stopu (`P_entry`, `Stop_init`)
- ATR(14) ve güncel/önceki stop
- Son 22 işlem gününün High serisi (Chandelier)
- HWM (pozisyon açılışından beri en yüksek fiyat)
- Güncel adet ve `Portfolio_State_Store` kayıtları
- `R_unit` ve `R_gain`
- Güncel rejim parametresi (bu kesitte HIGH_VOLATILITY: `M=3.5`, `α=0.55`)
- Kapanış fiyatı ve PIT kalite/zaman damgaları

Kanonik hesaplar:
- `CE = max(High[t-21:t]) − 3.5 × ATR(14)` (HIGH_VOLATILITY)
- `R_unit = max(P_entry − Stop_init, M × ATR(14,entry))`
- `R_gain = (HWM − P_entry) / R_unit`
- `R_gain ≥ 1`: Profit Floor `P_entry × 1.02`
- `R_gain ≥ 2`: Profit Floor `P_entry + 0.55 × (HWM − P_entry)`
- Long pozisyonda aktif stop gevşetilemez; `Stop_t = max(Stop_{t-1}, CE, PF[, Stop_struct])`.

Ancak mevcut rapor paketinde bu girdiler bulunmadığı için GOOGL/DDOG/META/SKHY için **fiyat bazlı stop veya hedef yazılmamıştır**. Asimetrik TP/SL kapalı olduğundan `79B` front-run TP mekanizması da kullanılamaz.

---

# 2. HİSSE BAZLI NİHAİ KARAR LİSTESİ

Aşağıdaki tablo, 40 sembollük kullanıcı watchlist'inin tamamını ve mevcut dört pozisyonu kapsar. `WAIT` bir AL tavsiyesi değildir; yeni işlem açılmasını engelleyen nihai durumdur.

| Sembol | Statü | Nihai karar | Kararın kısa gerekçesi |
|---|---|---|---|
| GOOGL | Mevcut | **HOLD** | Pozisyon state ve SAT girdileri mutabık değil |
| DDOG | Mevcut | **HOLD** | Pozisyon state ve SAT girdileri mutabık değil |
| META | Mevcut | **HOLD** | Pozisyon state ve SAT girdileri mutabık değil |
| SKHY | Mevcut | **HOLD / EKLEME YOK** | Mevcut pozisyon izlenir; yeni alımda 252 gün geçmiş şartı başarısız |
| MU | Yeni aday | **WAIT** | 17.12 bilanço blackout'u |
| CRM | Yeni aday | **WAIT** | Gap/haber sınıflaması çatışması; veri kalitesi |
| COF | Yeni aday | **WAIT** | COLD_START gerçek para kilidi; banka adaptörü tamamlanmalı |
| ETR | Yeni aday | **WAIT** | COLD_START gerçek para kilidi; temel/teknik girdiler eksik |
| CRWV | Yeni aday | **WAIT** | Finansman, borç, seyrelme ve gap riski; haber etkisi karışık |
| LNT | Yeni aday | **WAIT** | COLD_START gerçek para kilidi; altyapı adaptörü |
| CG | Yeni aday | **WAIT** | COLD_START gerçek para kilidi; finansal/varlık yönetimi adaptörü |
| TTMI | Yeni aday | **WAIT** | Birden fazla gap; ADV teyidi |
| BGC | Yeni aday | **WAIT** | ADV alt eşiğe yakın; execution kalitesi teyidi |
| GLXY | Yeni aday | **WAIT** | >%10 gap ve volatilite; ADV teyidi |
| CENX | Yeni aday | **WAIT** | Emtia döngüsü/finansal adaptör ve teknik girdiler eksik |
| SONO | Yeni aday | **WAIT** | Marj baskısı ve ADV teyidi |
| RUN | Yeni aday | **WAIT** | Proje borcu ve faiz duyarlılığı |
| INTC | Yeni aday | **WAIT** | Gap ve seyrelme riski; teknik/kalibre skor yok |
| XEL | Yeni aday | **WAIT** | COLD_START gerçek para kilidi; altyapı adaptörü |
| MCHP | Yeni aday | **WAIT** | Olumlu rehberlik/FCF bulgusu var; COLD_START gerçek para kilidi |
| AEE | Yeni aday | **WAIT** | COLD_START gerçek para kilidi; altyapı adaptörü |
| TPG | Yeni aday | **WAIT** | COLD_START gerçek para kilidi; finansal adaptör |
| VRNS | Yeni aday | **WAIT** | Negatif GAAP EPS özel adaptör ve veri teyidi |
| SYNA | Yeni aday | **WAIT** | Birleşme süreci ve negatif OCF |
| ABCL | Yeni aday | **WAIT** | Şirket kimliği, ADV ve nakit pisti teyidi |
| PAYO | Yeni aday | **WAIT** | ADV alt sınıra çok yakın; bağımsız teyit |
| EMXC | Kapsam dışı | **UNIVERSE_OUT_OF_SCOPE** | ETF; hisse ana evreni kapsamı dışında |
| ACHR | Kapsam dışı | **UNIVERSE_OUT_OF_SCOPE** | Fiyat <$5 ve borsa/endeks filtresi |
| TE | Kapsam dışı | **UNIVERSE_OUT_OF_SCOPE** | Fiyat <$5 ve borsa/endeks filtresi |
| YARW | Kapsam dışı | **UNIVERSE_OUT_OF_SCOPE** | 20G ADV <$20M |
| BCBP | Kapsam dışı | **UNIVERSE_OUT_OF_SCOPE** | 20G ADV <$20M |
| ACCV | Kapsam dışı | **UNIVERSE_OUT_OF_SCOPE** | ADV <$20M ve geçmiş 48 gün |
| SUNB | Kapsam dışı | **UNIVERSE_OUT_OF_SCOPE** | NYSE/S&P500 dışı ve geçmiş 199 gün |
| CCJ | Kapsam dışı | **UNIVERSE_OUT_OF_SCOPE** | NYSE/S&P500 dışı |
| ITT | Kapsam dışı | **UNIVERSE_OUT_OF_SCOPE** | NYSE/S&P500 dışı; S&P MidCap 400 |
| BWA | Kapsam dışı | **UNIVERSE_OUT_OF_SCOPE** | NYSE/S&P500 dışı |
| ALH | Kapsam dışı | **UNIVERSE_OUT_OF_SCOPE** | NYSE/S&P500 dışı |
| NATL | Kapsam dışı | **UNIVERSE_OUT_OF_SCOPE** | NCR Atleos; NYSE/S&P500 dışı |
| CLS | Kapsam dışı | **UNIVERSE_OUT_OF_SCOPE** | NYSE/S&P500 dışı |
| CRBG | Kapsam dışı | **UNIVERSE_OUT_OF_SCOPE** | NYSE/S&P500 dışı; S&P MidCap 400 |
| OGE | Kapsam dışı | **UNIVERSE_OUT_OF_SCOPE** | NYSE/S&P500 dışı; S&P MidCap 400 |
| AA | Kapsam dışı | **UNIVERSE_OUT_OF_SCOPE** | NYSE/S&P500 dışı |
| DPC | Kapsam dışı | **UNIVERSE_OUT_OF_SCOPE** | Dauch Corporation; NYSE ve geçmiş 119 gün |
| BXMT | Kapsam dışı | **UNIVERSE_OUT_OF_SCOPE** | NYSE/S&P500 dışı Mortgage REIT |

---

# 3. UYGULANABİLİR PORTFÖY TALİMATI

1. **Yeni alım emri açma.** COLD_START + MANUAL_PORTFOLIO kapısı bunu engelliyor.
2. **Açık pozisyonlara ekleme yapma.** `ENABLE_PYRAMIDING=false`.
3. **GOOGL/DDOG/META/SKHY için yalnızca mevcut pozisyonu koru ve veriyi uzlaştır.** Bu, koşulsuz uzun vadeli tutma tavsiyesi değil; eksik veriden sahte satış sinyali çıkarmama kuralıdır.
4. **SKHY'ye ekleme yapma.** 252 günlük geçmiş filtresi başarısız; ADR prim riski de var.
5. **MU'yu 17 Aralık bilançosu öncesinde yeni giriş adayı olarak kullanma.** Blackout kuralı geçerli.
6. **MCHP, ETR, XEL, AEE'yi takip sırasının başında tut; fakat bugün AL'a dönüştürme.**
7. **Kill Switch'i NORMAL ilan etme.** Günlük MTM, başlangıç equity ve drawdown doğrulanana kadar `NOT_COMPUTABLE / RECONCILIATION_REQUIRED`.
8. **Stopları aşağı taşıma veya rastgele yüzde stop koyma.** Mevcut stop state'i bulunmadan yeni stop yazılamaz; long stop monotonluk kuralı geçerlidir.
9. **Canlı emir gönderme.** `LIVE_EXECUTION_ALLOWED=false` ve `AUTO_EXECUTE_DEFAULT=false`.

---

# 4. KARARIN DEĞİŞMESİ İÇİN GEREKEN VERİLER

## Mevcut dört pozisyon için zorunlu mutabakat alanları

| Alan | GOOGL | DDOG | META | SKHY |
|---|---|---|---|---|
| Mevcut adet | Gerekli | Gerekli | Gerekli | Gerekli |
| Ortalama giriş maliyeti | Gerekli | Gerekli | Gerekli | Gerekli |
| İlk giriş tarihi | Gerekli | Gerekli | Gerekli | Gerekli |
| İlk stop (`Stop_init`) | Gerekli | Gerekli | Gerekli | Gerekli |
| Güncel aktif stop | Gerekli | Gerekli | Gerekli | Gerekli |
| HWM / pozisyon açılışından beri en yüksek fiyat | Gerekli | Gerekli | Gerekli | Gerekli |
| Son 22 işlem günü OHLCV | Gerekli | Gerekli | Gerekli | Gerekli |
| Güncel ATR(14) | Gerekli | Gerekli | Gerekli | Gerekli |
| Önceki gün ve güncel MTM | Gerekli | Gerekli | Gerekli | Gerekli |

## Portföy geneli için zorunlu alanlar

- Hesap toplam net tasfiye değeri ve para birimi
- USD nakit, TL nakit ve diğer varlıklar
- Açık emirler ve bekleyen işlemler
- Gün başlangıcı equity ve günlük MTM geçmişi
- Gerçekleşmiş/gerçekleşmemiş P&L ayrımı
- Komisyon, kur dönüşümü ve nakit hareketleri
- En az 252 günlük portföy/varlık getiri serisi (tarihsel VaR/ES için)

Bu veriler olmadan kesin pozisyon ağırlığı, sektör konsantrasyonu, korelasyon, VaR/ES, Kill Switch ve pozisyon bazlı satış miktarı hesaplanamaz.

---

# 5. RAPORUN GERİ KALANI

Aşağıdaki bölümlerde beş ajanın çapraz denetimi, makro rejim, sektör incelemesi, 22 yapısal adayın fiyat/ADV/geçmiş tablosu, kapsam dışı 18 sembol, portföy mutabakatı, ajan hataları ve şartname belirsizlikleri korunmuştur. Bu bölümler karar panelindeki hükümleri destekleyen denetim izidir.

---

## 2. Okunan Dosyalar ve Erişim Doğrulaması

GitHub deposu:  
https://github.com/ArfezAI/ARFEZ_AI_v6.2.1_FINAL

| Dosya | Depodaki gerçek dosya adı | İnceleme sonucu |
|---|---|---|
| Ana şartname | `ARFEZ_AI_v7.0.md` | Okundu; bağlayıcı kaynak |
| A0 | `14122026_CHADGPT.md` | Okundu; içerikte hedef dosya `14122026_CHATGPT.md` yazıyor |
| A1 | `14122026_GOOGLE.md` | Okundu |
| A2 | `14122026_GOOGLE_2.md` | Okundu |
| A3 | `14122026_QWEN.md` | Okundu |
| A4 | `Markdown 14122026_ZAI.md` | Okundu; içerikte hedef dosya `14122026_ZAI.md` yazıyor |

Dosya adı uyuşmazlıkları erişimi engellemedi. A1–A4 raporlarında önceki ajan dosyalarının bulunamadığı yazıyor. Bu ifadeler raporların oluşturulduğu andaki erişim durumunu anlatır; mevcut depoda dosyalar artık vardır. Bu nedenle geçmişte yapılmamış kontroller yapılmış sayılmadı; mevcut dosyalar üzerinden yeniden gerçekleştirildi.

### Ajan statüleri

| Ajan | Statü | Değerlendirme |
|---|---|---|
| A0 ChatGPT | `PARTIALLY_VERIFIED` | Kapsam, evren kuralları ve kilitler doğru aktarılmış. `decision_time` yok; portföy mutabakatı ve sonraki ajanların çapraz denetimi tamamlanmamış. |
| A1 Google | `PARTIALLY_VERIFIED` | SEC/IR araştırması, fiyat mutabakatı, evren taraması ve haber envanteri güçlü. XBRL dipnotları, borç vade duvarı, analist revizyonları, makro ve bazı olay yorumları eksik/çelişkili. |
| A2 Google AI_2 | `PARTIALLY_VERIFIED` | Eksik girdiler nedeniyle skor/DCF üretmemesi doğru. Fakat 10 Aralık fiyatlarını kullanması, bazı 20G ADV alanlarının bağımsız teyitsiz kalması ve A1 ile aynı sağlayıcı içinde çalışması sınırlayıcı. |
| A3 Qwen | `REWORK_REQUIRED` | Hesaplanmayan göstergeleri dürüstçe işaretlemiş; ancak SKHY evren kararı, Data Sanity Guard ve R_gain varsayımları hatalı/kanıtsız. Teknik motor çıktısı yok. |
| A4 Z.ai | `REWORK_REQUIRED` | Risk çerçevesi ve eksik VaR/korelasyon beyanı yararlı; evren kimlikleri, günlük P&L yorumu, PIT zamanlaması ve Kill Switch sonucu güvenilir değil. |

---

## 3. Ajanlar Arası Çelişki ve Mutabakat

### 3.1. SKHY evren statüsü

- A1: SK hynix ADS işlem geçmişi yaklaşık 109 gün; 252 gün şartını karşılamıyor.
- A2: ADS'nin yeni listelendiğini ve 252 gün şartının sağlanmadığını belirtiyor.
- A3: `VALID_CORE` yazıyor; aynı tabloda geçmiş gün ve ADV alanlarını `NOT_PROVIDED` bırakıyor.
- A4: SKHY kimlik/ADR verisini yeterince doğrulamamış.

**Hakem kararı:** A3'ün `VALID_CORE` etiketi reddedilir. SKHY mevcut portföyde izlenebilir; ancak yeni alım/ekleme için `MIN_HISTORY_DAYS` koşulu sağlanmamıştır. `UNIVERSE_OUT_OF_SCOPE` / `MIN_HISTORY_FAIL` yeni alım bağlamında uygulanır.

Ek risk: 11 Aralık kapanışında SKHY ADS'nin Kore'deki dayanak hissenin USD karşılığına göre yaklaşık %43,1 primli işlem gördüğünü bildiren bağımsız bir takip kaynağı vardır. Bu resmi ARFEZ girdisi değildir; ancak mevcut pozisyon için ADR fiyatlama/kur riski uyarısıdır.  
Kaynak: https://mao-chaedung.com/skhy-premium-tracker/

### 3.2. A4'ün NASDAQ / S&P 500 evren hataları

Şartname `NASDAQ VEYA S&P 500` koşulunu kullanır. S&P 500 üyesi olmayan bir NASDAQ hissesi, diğer fiyat/ADV/geçmiş kapılarını sağlıyorsa otomatik olarak dışlanamaz.

A4, bazı NASDAQ hisselerini S&P 600 veya S&P 500 dışı oldukları gerekçesiyle dışlamış; ayrıca:
- `GLXY`'yi TSX/Canada olarak ele almış; A1 NASDAQ kotasyonunu doğruluyor.
- `NATL` şirket kimliğini National Instruments gibi yorumlamış; A1 bunu NCR Atleos olarak eşleştiriyor.
- `DPC`'yi Duck Creek olarak yorumlamış; A1 Dauch Corporation olarak eşleştiriyor.
- `CCJ`, `BWA`, `CLS`, `OGE`, `AA` ve diğer NYSE/S&P 500 dışı şirketlerde A4'ün kabulü, A1'in borsa/endeks verisiyle uyuşmuyor.

**Hakem kararı:** A4'ün evren tablosu kullanılmaz. A1'in CIK/borsa eşlemesi esas alınır; sembol kimliği ve birincil borsa kaydı doğrulanmadan başka kaynaklardan gelen şirket adları kabul edilmez.

### 3.3. Fiyat zaman damgası

- A1, 11.12.2026 ABD kapanışını (`21:00 UTC`) kullanıyor.
- A2 ve A3, bazı satırlarda kullanıcının 10.12.2026 fiyatlarını kullanıyor.
- A3 `decision_time=2026-12-14T15:05:00Z` diyor; fiyat kaynağı yine 10 Aralık kullanıcı verisi.
- A4 `decision_time=2026-12-14 15:00 UTC` diyor; portföy verisinin `available_at` alanını 18:00 UTC olarak kaydediyor.

`available_at <= decision_time` şartı A4'ün 18:00 UTC kaydı için sağlanmaz. A0'ın ortak karar zamanı da `NOT_PROVIDED`.

**Hakem kararı:** Ajanların tüm raporları tek bir ortak PIT kesitinde üretilmemiştir. A1'in 11 Aralık kapanış fiyatları son tamamlanmış ABD EOD referansıdır; ancak A4'ün portföy snapshot'ı için PIT ihlali/uyuşmazlığı giderilmeden bu fiyatlar portföy karar motoruna otomatik bağlanamaz.

### 3.4. Günlük P&L ve Kill Switch

A4, dört pozisyonun dolar bazındaki P&L tutarlarını toplayıp günlük zarar gibi ele almış ve yaklaşık -%0,963 günlük kayıp hesaplamıştır. Ancak pozisyon bazındaki `-%8,18`, `-%7,66`, `+%8,38`, `+%4,61` oranları pozisyonun maliyetine göre toplam getiri oranlarıdır; günlük getiri olduklarını kanıtlayan önceki gün portföy değeri veya günlük işlem/MTM defteri yoktur.

A4 raporunda ayrıca:
- Bir bölümde yorumlanan senaryoya göre `NORMAL`,
- Nihai durumda `NOT_PROVIDED` / `RECONCILIATION_REQUIRED`
yazmaktadır.

**Hakem kararı:** `NORMAL` sonucu doğrulanmamıştır. Günlük zarar ve maksimum drawdown serisi olmadan Kill Switch `NORMAL`, `TRIGGERED` veya `LATCHED` olarak sınıflandırılamaz. Operasyonel statü `RECONCILIATION_REQUIRED` olarak tutulmalıdır.

### 3.5. Portföy mutabakatı

Görünür USD snapshot:
- Dört pozisyon piyasa değeri toplamı: `$925.25`
- USD nakit: `$915.21`
- Görünür toplam: `$1,840.46`

11 Aralık USD/TRY yaklaşık 51,15 alındığında görünür toplam yaklaşık ₺94.140 eder. Kullanıcı beyanındaki ₺107.844,26 toplam bakiye ile fark yaklaşık ₺13.705'tir. Bu fark başka varlık/nakit, kur, komisyon veya eksik kayıt olabilir; kaynak veriler bunu açıklamıyor.

Ayrıca `₺2.360,85 / -%87,48` satırının anlamı açık değil. ₺2.360,85'in ₺107.844,26'ya oranı yaklaşık %2,19'dur; dolayısıyla iki alan aynı performans tanımına ait görünmüyor.

**Hakem kararı:** A0 ve A1'in `RECONCILIATION_REQUIRED` sonucu doğrudur. A4'ün görünür USD hesabı, toplam hesap bakiyesi olarak kabul edilemez.

### 3.6. CRM haber kategorisi

A1, CRM için `SEVERE_NEGATIVE_CATALYST` öneriyor; A2 ise Q3 sonuçları ve cRPO artışına dayanarak daha olumlu kategoride değerlendiriyor.

Salesforce'un 2 Aralık resmi açıklamasında:
- Gelir `$11.6B`, yıllık +%13,
- cRPO `$33.6B`, yıllık +%14,
- GAAP EPS `$2.47`, non-GAAP EPS `$4.14`,
- OCF yıllık -%29, FCF yıllık -%33,
- Q4 gelir rehberliği `$12.14B–$12.29B` olarak açıklanmıştır.

Bilanço sonrası sert fiyat boşluğu olayı gerçektir; ancak raporlarda cRPO büyümesinin kendisi negatif değildir. Piyasa tepkisinin nedeni için konsensüs/rehberlik karşılaştırması eksiktir.

**Hakem kararı:** A1'in `SEVERE_NEGATIVE_CATALYST` etiketi kanıtla tam desteklenmiyor; A2'nin pozitif etiketi de nakit akışı zayıflamasını yeterince hesaba katmıyor. Nihai kategorik `S_news` girdisi `CONFLICT / WAIT("DATA_QUALITY")` olarak kalır. Kaynak: https://investor.salesforce.com/news/news-details/2026/Salesforce-Delivers-Record-Third-Quarter-Fiscal-2027-Results/

### 3.7. CRWV finansman olayı

A1 olayı `SEVERE_NEGATIVE_CATALYST` olarak sınıflandırmış. Resmi şirket açıklamasında `$3B` hisse/varant ihracı ve `$4.3B` DDTL tesisi doğrulanıyor; aynı açıklama, müşteri ön ödemeleri ve diğer finansmanlarla 2027'ye kadar mevcut backlog'un finanse edilmesinin amaçlandığını söylüyor.

Bu nedenle olay iki yönlüdür:
- Olumlu: backlog finansmanının ve likidite ihtiyacının karşılanması.
- Olumsuz: hisse seyrelmesi, borç yükü ve faiz/refinansman riski.

**Hakem kararı:** Tek yönlü `SEVERE_NEGATIVE` etiketi yerine, olay etkisi `MIXED`; risk yönü `MODERATE_NEGATIVE` olarak değerlendirilir. Deterministik `S_news` skoru üretilmez. Kaynak: https://investors.coreweave.com/news/news-details/2026/CoreWeave-Advances-Financing-Strategy-to-Fund-Existing-Backlog-Through-2027/

### 3.8. Diğer iç tutarsızlıklar

- A1, META için bir yerde `$18.59B` uzlaşma rezervi, başka bir yerde `$9.89B` dava yükü bildiriyor. Farkın hangi hukuki kalemleri kapsadığı birincil belge üzerinden mutabık değil; finansal yük tek rakama indirgenemez.
- A1 ve A2 bazı negatif EPS/FCF durumlarını `SPEC_CONFLICT` olarak işaretliyor. Ana şartnamede Bölüm 76.9 genel kalite kuralları ile Bölüm 78.3 negatif EPS/FCF özel adaptörü arasında gerçek bir metin belirsizliği var; sessizce çözülmemeli.
- A1'in haber yaşlandırmasında `first_published_at` ve `available_at` ayrımı ile Bölüm 78.8 `age_days` kullanımı tam tekilleştirilmemiştir.

---

## 4. Makroekonomik Analiz — 11 Aralık 2026 Kesiti

### 4.1. Faiz ve enflasyon

- Fed, 9 Aralık 2026'da politika faizini 25 baz puan artırarak `%4,00–4,25` aralığına çıkardı.
- Kasım TÜFE aylık `-%0,1`, yıllık `%3,7`; çekirdek TÜFE aylık `%0,2`, yıllık `%2,9`.
- Fed'in Aralık projeksiyonunda 2026 yıl sonu federal funds medyanı `%4,1`, 2027 medyanı `%4,6`; 2027 çekirdek PCE medyanı `%2,7`.
- ABD 10 yıllık Hazine faizi 11 Aralık'ta `%4,88`; 2 yıllık `%4,74`. Eğri hafif pozitif, yaklaşık 14 baz puan; uzun vade faizi hâlâ yüksek.

Yorum: Başlık enflasyonundaki aylık düşüş olumlu; fakat yıllık enflasyon hâlâ hedefin üzerinde ve Fed'in 2027 medyan politika faizi mevcut orta noktadan yüksek. Bu, özellikle yüksek duration/sermaye ihtiyacı olan teknoloji ve altyapı şirketleri için değerleme baskısı yaratabilir.

### 4.2. İstihdam ve büyüme

- Kasım tarım dışı istihdam `6.000` azaldı; işsizlik oranı `%4,0`.
- Önceki 12 ayın ortalama aylık istihdam artışı `67.000` idi.
- Fed Aralık projeksiyonunda 2026 reel GSYH büyümesi medyanını `%2,9`, 2027'yi `%2,5` olarak belirledi.

Yorum: Büyüme projeksiyonu güçlü; işgücü piyasası ise ivme kaybı sinyali veriyor. Bu, doğrudan resesyon sonucu değildir; ancak faiz yüksek kalırken işgücü zayıflaması risk varlıkları için kırılgan bir bileşimdir.

### 4.3. Dolar, emtia ve piyasa fiyatlaması

- DXY 11 Aralık kapanışı yaklaşık `105,48`; Kasım sonuna göre yaklaşık `%1,04` yukarıda.
- WTI 11 Aralık'ta yaklaşık `$76,95` ve günlük yaklaşık `%6,06` düşüş gösterdi.
- 10 yıllık faiz hafta içinde 5,01%'den 4,88%'e geriledi.
- Bu verilerde günlük DXY değişimi v7.0 `CRISIS_STRESS` eşiği olan `%1,5` seviyesini aşmıyor.

### 4.4. Piyasa endeksleri ve genişlik

11 Aralık kapanışı:
- S&P 500: `7.066,17`, günlük `+%0,28`; hafta `-%3,2`.
- Nasdaq Composite: `23.587,96`, günlük `+%1,09`; hafta `-%2,5`.
- S&P 500, 50 günlük ortalaması `7.509,68` ve 200 günlük ortalaması `7.374,05` altında.
- ABD hisselerinin yaklaşık `%27,9`'u 50 günlük, `%28,7`'si 200 günlük ortalamanın üzerinde.
- VIX `23,25`; 10 Aralık kapanışı `26,23`.

Yorum: Cuma günkü toparlanma, haftalık düşüşü ve zayıf piyasa genişliğini geri almamıştır. Büyük endekslerde tek günlük yükseliş, piyasa içi geniş tabanlı iyileşme olarak yorumlanmamalıdır.

**Kaynaklar:**
- Fed FOMC statement, 9 Dec 2026: https://www.federalreserve.gov/newsevents/pressreleases/monetary20261209a.htm
- Fed SEP, 9 Dec 2026: https://www.federalreserve.gov/monetarypolicy/fomcprojtabl20261209.htm
- BLS CPI, Nov 2026: https://www.bls.gov/news.release/cpi.htm
- BLS Employment Situation, Nov 2026: https://www.bls.gov/news.release/archives/empsit_12042026.htm
- U.S. Treasury daily rates: https://home.treasury.gov/resource-center/data-chart-center/interest-rates/TextView
- Cboe VIX: https://www.cboe.com/data/quotes/vix/metrics/
- Market breadth: https://www.thetrading.tools/stocks-above-moving-average

---

## 5. Piyasa Rejimi — v7.0 Bölüm 76.10A

### Sonuç: `HIGH_VOLATILITY` (PIT piyasa kapanışlarıyla desteklenen)

- VIX 10 Aralık `26,23`, 11 Aralık `23,25`: iki ardışık EOD kapanışta `[22,40]` aralığı.
- `CRISIS_STRESS` için VIX >40, VIX günlük +%30, S&P futures <= -%3 veya diğer iki kriterin birlikte gerçekleştiğine dair kanıt yok.
- `RISK_OFF` için SPY < SMA(200) koşuluna yakın/uyumlu piyasa göstergesi var; fakat VIX son kapanışta 25'in altında. Alternatif 20 günlük yeni dip/yeni tepe veya HY spread genişleme koşulunun tam PIT serisi bu pakette yok. Bu nedenle `RISK_OFF` kesinleştirilmedi.
- `TRANSITION` tanımı SPY'nin SMA(50) ile SMA(200) arasında olmasını gerektirir; mevcut S&P 500 göstergesi her ikisinin de altında.

Rejim satırı:
- `M = 3.5`
- `α = 0.55`
- `TRIM_25 = 1.2R`
- `TRIM_50 = 2.5R`
- `TRIM_75 = 4.0R`
- `EXIT = 5.5R`
- `trim_score = 62`

Bu rejim parametreleri stop veya satış kararı değildir. Mevcut pozisyonların R_gain ve Exit_Risk_Score girdileri hesaplanmadığı için aksiyon üretilemez.

---

## 6. Sektör ve Şirket Bağlamı

### 6.1. Yarı iletken, bellek ve elektronik altyapı

- `MU`: 17 Aralık Q1 FY2027 bilançosu yakın. 5 iş günlük earnings blackout nedeniyle yeni alım kapalı; açıklama sonrası ilk 30 dakika cooldown da uygulanmalı.
- `MCHP`: A1'in aktardığı Q3 gelir büyümesi `%42,2`; 6 aylık FCF yaklaşık `$893,7M`. Olumlu şirket verisi var; ancak teknik giriş/stop ve değerleme yok.
- `INTC`: Gelir büyümesi `%20,9`; A1'in aktardığı seyrelme yaklaşık `%17,1` ve 4 Aralık'ta `>%5` fiyat boşluğu önemli risk.
- `TTMI`: Gelir büyümesi `%59,9`; 4 ve 7 Aralık'ta ardışık `>%5` gap uyarısı var.
- `SKHY`: HBM talep teması olumlu olabilir; fakat 252 gün şartı başarısız, ADR primi yüksek ve 4 Aralık gap'i mevcut.

Sonuç: Yapay zekâ ve bellek altyapısı uzun vadeli talep teması sunuyor; bu, her yarı iletken hissesinin mevcut fiyattan alınabilir olduğu anlamına gelmez. MU bilançosu kısa vadede sektör için önemli olaydır.

### 6.2. AI bulut ve veri merkezleri

- `CRWV`: Q3 gelir büyümesi yüksek; ancak 9 aylık CapEx, OCF'yi ciddi ölçüde aşmaktadır. Aralık finansmanı backlog'u finanse etmeyi amaçlasa da hisse/varant arzı ve borç yükü riskleri sürer.
- `GOOGL`: Q3 gelir büyümesi `%24,7`; A1'in verisine göre 9 aylık CapEx, OCF'yi aşmış ve yaklaşık `-$4,8B` FCF oluşmuştur. AI altyapı yatırımı büyüme fırsatı kadar nakit akışı/borç finansmanı riski de taşır.
- `META`: Gelir büyümesi `%26,1`; 2026 CapEx rehberliği `$135–145B` düzeyinde. Hukuki yükümlülük tutarlarında A1 raporunun kendi içinde fark vardır; tutar teyit edilmeden netleştirilmemelidir.

### 6.3. Yazılım ve siber güvenlik

- `DDOG`: Q3 gelir büyümesi `%35,2`, 9 aylık OCF güçlü; aynı dönemde SBC yaklaşık `$654M`. Büyüme kalitesi ve hisse bazlı ücret gideri birlikte izlenmeli.
- `CRM`: Resmi Q3 açıklaması gelir ve cRPO büyümesi gösteriyor; OCF ve FCF yıllık düşmüş. Bilanço sonrası sert gap, rehberlik/konsensüs farkının ayrıca incelenmesini gerektiriyor.
- `VRNS`: Gelir büyümesi daha düşük, GAAP zarar mevcut; pozitif OCF/FCF bilgisi tek başına değerleme ve finansman riskini çözmez.

### 6.4. Elektrik ve kamu hizmetleri

`ETR`, `LNT`, `XEL`, `AEE` veri merkezi elektrik talebi ve şebeke yatırımlarından fayda görebilir. Ancak sermaye yoğun yatırım, borç finansmanı, düzenlenmiş getiri ve yüksek uzun vadeli faiz maliyeti birlikte değerlendirilmelidir. `EV/RAB` ve orta-döngü nakit akışı adaptörü gereklidir; DCF/EV-EBITDA'yı tüm altyapı şirketlerine aynı şekilde uygulamak doğru değildir.

### 6.5. Finans, emtia, enerji ve diğerleri

- `COF`: Banka adaptörü kullanılmalı; CET1, ROTCE/ROE, NIM, kredi kalitesi ve zarar yazma verileri gerekir.
- `CG`, `TPG`, `BGC`: Varlık yönetimi/aracılık gelirleri, AUM, performans geliri ve piyasa aktivitesine duyarlı.
- `PAYO`: OCC ön koşullu banka onayı potansiyel katalizör; A1'in 20G ADV değeri `$21,58M` ile taban eşiğin yalnızca biraz üzerinde, bağımsız doğrulama gerekir.
- `CENX`: Alüminyum çevrimi ve orta-döngü kârlılığı ile değerlendirilmelidir; zirve tek yıl çarpanı kullanılmamalı.
- `RUN`: Proje borcu ve faiz duyarlılığı yüksek.
- `SONO`: Bellek/bileşen maliyeti marjları baskılayabilir.
- `GLXY`: Kripto ve AI veri merkezi temaları birlikte; yüksek gap/volatilite riski.
- `ABCL`: Klinik geliştirme, nakit pisti ve seyrelme; biyoteknoloji adaptörü ve nakit tüketimi analizi gerekir.
- `SYNA`: onsemi birleşme süreci ve negatif OCF; birleşme/kurumsal aksiyon fiyat serisi ve pozisyon kimliği teyidi gerekir.

---

## 7. Mevcut Portföy Değerlendirmesi

### 7.1. En güncel fiyat referansı

A1'in Nasdaq kapanış mutabakat tablosuna göre 11 Aralık kapanışı:

| Sembol | 11.12.2026 kapanış |
|---|---:|
| GOOGL | `$268,85` |
| DDOG | `$165,35` |
| META | `$687,34` |
| SKHY | `$128,85` |

Kullanıcı portföy snapshot'ındaki fiyatlar (`270,22`, `166,05`, `689,63`, `129,40`) 11 Aralık kapanışından farklıdır. Bunlar kullanıcı snapshot'ında belirtilen ayrı zamanlı değerlerdir; 11 Aralık EOD kapanışı gibi gösterilmemelidir.

### 7.2. Ağırlıkların koşullu hesabı

A4'ün kullandığı görünür değerler:
- GOOGL `$272,70`
- DDOG `$230,84`
- META `$214,58`
- SKHY `$207,13`
- USD nakit `$915,21`
- Görünür toplam `$1.840,46`

Bu payda üzerinden ağırlıklar:
- GOOGL `%14,82`
- DDOG `%12,54`
- META `%11,66`
- SKHY `%11,25`
- Nakit `%49,73`

Ancak ₺107.844,26 toplam bakiye 51,15 USD/TRY ile yaklaşık `$2.108,39` eder. Bu alternatif payda kullanılırsa:
- GOOGL `%12,93`
- DDOG `%10,95`
- META `%10,18`
- SKHY `%9,82`

Dolayısıyla görünür USD varlıklarıyla tüm pozisyonlar `%7` sınırını aşar; `%10` sınırında ise payda seçimine göre SKHY sonucu değişir. GOOGL/DDOG/META her iki bilinen payda senaryosunda da `%10` üzerindedir. Ancak gerçek toplam varlıklar/lotlar mutabık olmadığından kesin ihlal kaydı oluşturulamaz.

Communication Services (GOOGL + META) ağırlığı görünür USD paydasında `%26,48`, TL toplam bakiyeden türetilen paydada `%23,11` olur. Sektör limit ihlali bu nedenle payda mutabakatına bağlıdır.

### 7.3. Pozisyon bazlı değerlendirme

| Sembol | Temel gözlem | Teknik/SAT girdisi | Nihai statü |
|---|---|---|---|
| GOOGL | Gelir büyümesi güçlü; yüksek AI CapEx, 9A negatif FCF ve DOJ riski | ATR, Chandelier, HWM, başlangıç stopu, R_gain yok | `HOLD + RECONCILIATION_REQUIRED` |
| DDOG | Güçlü büyüme/OCF; yüksek SBC | Teknik göstergeler ve Exit_Risk_Score yok | `HOLD + RECONCILIATION_REQUIRED` |
| META | Güçlü gelir büyümesi; yüksek CapEx ve hukuki risk | Teknik göstergeler, HWM, Profit Floor ve R_gain yok | `HOLD + RECONCILIATION_REQUIRED` |
| SKHY | 109 gün civarı ADS geçmişi, ADR primi ve gap riski; yeni alım geçmiş filtresini geçmiyor | Teknik stop ve R_gain yok | `HOLD + RECONCILIATION_REQUIRED`; ekleme yok |

Bu HOLD kararı, v7.0 Bölüm 79A.5'teki `MANUAL_PORTFOLIO` mutabakat kuralı gereğidir. Bu, pozisyonların güvenli/olumlu olduğu anlamına gelmez. Mutabakat tamamlanmadan SAT önerisi üretmek de, Kill Switch'i `NORMAL` saymak da doğru değildir.

### 7.4. Kill Switch

- A4'ün `-%0,963 günlük zarar` hesabı geçerli değil; pozisyon toplam getirileri günlük MTM kaybı değildir.
- Gün başlangıcı net liquidation equity, önceki kapanış MTM, pozisyon adetleri ve nakit hareketleri doğrulanmamış.
- `-%87,48` alanının drawdown mı, getiri mi, başka bir sütun mu olduğu belirsiz.
- Maksimum drawdown referansı ve günlük zarar serisi yok.

**Sonuç:** `Kill Switch = NOT_COMPUTABLE`; operasyonel portföy durumu `RECONCILIATION_REQUIRED`. `NORMAL` veya `LATCHED` kararı üretilmez.

---

## 8. Takip Listesi — Evren Sonuçları

A1'in 11 Aralık kapanışına göre fiyat/ADV/geçmiş verileri aşağıdaki gibidir. `ELIGIBLE_CORE` ifadesi tek tek sembolün yapısal kapıları geçtiğini belirtir; bu sembollerin tamamının birlikte 40–60 hisselik ana araştırma evrenini oluşturduğu anlamına gelmez.

### 8.1. Yapısal adaylar (22)

| Sembol | 11.12 kapanış | 20G ADV ($M) | Geçmiş gün | Ek durum |
|---|---:|---:|---:|---|
| MU | 756,75 | 26.365,74 | 501 | 17.12 bilançosu; `BLACKOUT_ACTIVE` |
| CRM | 164,55 | 1.743,80 | 501 | 03.12 gap >%10; olay yorumu çelişkili |
| COF | 169,67 | 856,09 | 501 | Banka adaptörü |
| ETR | 100,44 | 412,12 | 501 | Altyapı adaptörü |
| CRWV | 40,75 | 2.794,60 | 430 | Gap >%5; borç/seyrelme/FCF riski |
| LNT | 69,66 | 179,43 | 501 | Altyapı adaptörü |
| CG | 37,35 | 158,97 | 501 | Varlık yönetimi |
| TTMI | 61,28 | 232,08 | 501 | Ardışık >%5 gap; ADV ayrıca teyit edilmeli |
| BGC | 11,13 | 33,04 | 501 | Likidite tabana yakın |
| GLXY | 9,15 | 112,27 | 396 | Gap >%10; ADV ayrıca teyit edilmeli |
| CENX | 27,88 | 47,73 | 501 | Emtia/orta-döngü adaptörü |
| SONO | 18,25 | 29,08 | 501 | ADV ayrıca teyit edilmeli; marj baskısı |
| RUN | 7,08 | 62,93 | 501 | Proje borcu/faiz duyarlılığı |
| INTC | 54,65 | 6.197,90 | 501 | >%5 gap; seyrelme |
| XEL | 75,51 | 739,68 | 501 | Altyapı adaptörü |
| MCHP | 59,50 | 926,46 | 501 | Olumlu rehberlik/FCF verisi |
| AEE | 105,22 | 243,36 | 501 | Altyapı adaptörü |
| TPG | 44,57 | 120,37 | 501 | Varlık yönetimi |
| VRNS | 49,57 | 233,59 | 501 | Negatif GAAP EPS; özel finansal analiz |
| SYNA | 116,52 | 189,70 | 501 | onsemi birleşme süreci; negatif OCF |
| ABCL | 10,52 | 28,32 | 501 | Kimlik/ADV ve nakit pisti teyidi |
| PAYO | 7,20 | 21,58 | 501 | ADV tabana çok yakın; bağımsız teyit |

### 8.2. Yeni alım için kapsam dışı 18 sembol

| Sembol | 11.12 fiyat | A1 bulgusu | Statü |
|---|---:|---|---|
| EMXC | 83,65 | ETF | `UNIVERSE_OUT_OF_SCOPE` |
| ACHR | 3,18 | NYSE, fiyat <$5 | `UNIVERSE_OUT_OF_SCOPE` |
| TE | 1,06 | NYSE, fiyat <$5 | `UNIVERSE_OUT_OF_SCOPE` |
| YARW | 13,84 | 20G ADV `$3,88M` | `UNIVERSE_OUT_OF_SCOPE` |
| BCBP | 8,18 | 20G ADV `$3,17M` | `UNIVERSE_OUT_OF_SCOPE` |
| ACCV | 11,28 | ADV `$14,76M`, 48 gün | `UNIVERSE_OUT_OF_SCOPE` |
| SUNB | 78,40 | NYSE/S&P500 dışı, 199 gün | `UNIVERSE_OUT_OF_SCOPE` |
| CCJ | 63,53 | NYSE/S&P500 dışı; Kanada FPI | `UNIVERSE_OUT_OF_SCOPE` |
| ITT | 224,82 | NYSE, S&P MidCap 400; S&P500 dışı | `UNIVERSE_OUT_OF_SCOPE` |
| BWA | 48,97 | NYSE, S&P MidCap 400; S&P500 dışı | `UNIVERSE_OUT_OF_SCOPE` |
| ALH | 26,57 | NYSE/S&P500 dışı | `UNIVERSE_OUT_OF_SCOPE` |
| NATL | 49,48 | NCR Atleos, NYSE/S&P500 dışı | `UNIVERSE_OUT_OF_SCOPE` |
| CLS | 202,33 | NYSE/S&P500 dışı | `UNIVERSE_OUT_OF_SCOPE` |
| CRBG | 30,16 | NYSE, S&P MidCap 400; S&P500 dışı | `UNIVERSE_OUT_OF_SCOPE` |
| OGE | 49,58 | NYSE, S&P MidCap 400; S&P500 dışı | `UNIVERSE_OUT_OF_SCOPE` |
| AA | 35,73 | NYSE/S&P500 dışı | `UNIVERSE_OUT_OF_SCOPE` |
| DPC | 34,26 | Dauch Corporation, NYSE; 119 gün | `UNIVERSE_OUT_OF_SCOPE` |
| BXMT | 10,18 | NYSE, S&P500 dışı Mortgage REIT | `UNIVERSE_OUT_OF_SCOPE` |

### 8.3. Ana araştırma evreni uyarısı

v7.0 Bölüm 76.7.1, `Core Universe (40–60)` ile `Watchlist`'i açıkça ayırır. Bu 40 sembollük kullanıcı listesi watchlist'tir. 18 eleme sonrası 22 yapısal aday kalması, 40–60 sembollük ana araştırma evreninin tamamlandığını göstermez.

Ayrıca ana evren için 8 geçerli GICS sektör eşiği ve sektör başına 3 hisse hedefi vardır. Mevcut 22 watchlist adayı yalnızca 7 sektöre yayılmaktadır; bazı sektörlerde tek şirket vardır. Bu, 40–60 ana evrenin ayrıca kurulup doğrulanması gerektiğini gösterir. Mevcut watchlist tek başına `UNIVERSE_VALID` kanıtı değildir.

---

## 9. AL Kararları

### Nihai sonuç: **Yeni AL yok**

- `execution_mode = MANUAL_PORTFOLIO`
- `calibration_mode = COLD_START`
- `COLD_START_RISK_PCT = 0.005`
- `LIVE_EXECUTION_ALLOWED = false`
- `AUTO_EXECUTE_DEFAULT = false`
- `PHASE_1_CORE_ONLY = true`
- `ENABLE_PYRAMIDING = false`

v7.0 Bölüm 75 ve 77'deki cold-start/manual portfolio kapıları nedeniyle yeni pozisyon açılması uygun değildir. Adayın finansal veya sektörel olarak ilgi çekici olması bu kilidi kaldırmaz.

### Aday kararları

- MU: `WAIT("EVENT_OR_REGIME_LOCK")` — 17 Aralık bilançosu öncesi 5 iş günü blackout; açıklama sonrası 30 dakika cooldown.
- CRM: `WAIT("DATA_QUALITY")` — bilanço/gap etkisi ve haber kategorisi uyuşmazlığı.
- CRWV: `WAIT("DATA_QUALITY")` — finansman, borç, seyrelme ve gap riski.
- TTMI: `WAIT("DATA_QUALITY")` — ardışık >%5 gap ve ADV'nin bağımsız doğrulama ihtiyacı.
- GLXY: `WAIT("DATA_QUALITY")` — >%10 gap, volatilite ve ADV teyidi.
- INTC: `WAIT("DATA_QUALITY")` — gap ve seyrelme riski.
- ABCL, SONO, PAYO: `WAIT("DATA_QUALITY")` — ADV/finansal kalite teyidi.
- Diğer yapısal adaylar: `WAIT("COLD_START_LOCK")` + gerekli PIT/teknik/nicel girdiler için `WAIT("DATA_QUALITY")`.
- Kapsam dışı 18 sembol: `WAIT("UNIVERSE_OUT_OF_SCOPE")` değil; yeni alım evreninden `UNIVERSE_OUT_OF_SCOPE` ile elenir.

Hiçbir sembol için `BUY_CANDIDATE` veya `BUY_CANDIDATE (PULLBACK)` kanonik motor çıktısı üretilmemiştir. `ARFEZ_Score`, DIR, RET, CLS ve P10/P50/P90 mevcut değildir.

---

## 10. SAT / HOLD / TRIM / EXIT Kararları

### Mevcut dört pozisyon

| Sembol | Nihai karar | Gerekçe |
|---|---|---|
| GOOGL | `HOLD` | Manuel portföy mutabakatı eksik; teknik stop, HWM, R_gain ve Exit_Risk_Score yok |
| DDOG | `HOLD` | Aynı; SBC riski izlenmeli, fakat teknik/çıkış tetikleyicisi hesaplanmadı |
| META | `HOLD` | Aynı; yüksek CapEx ve hukuki risk tek başına EXIT tetikleyicisi değildir |
| SKHY | `HOLD` | Mevcut pozisyon izlenir; yeni alım/ekleme geçmiş filtresinden geçmez; ADR primi/gap riski var |

Bu aksiyonlar yalnızca `MANUAL_PORTFOLIO` ve `RECONCILIATION_REQUIRED` nedeniyle SAT önerisinin durduğu güvenli statüdür. `TRIM_25`, `TRIM_50`, `TRIM_75` veya `EXIT` için gerekli kanonik hesaplar yoktur.

---

## 11. Giriş, Stop-Loss ve Kâr-Al Durumu

A3'ün raporunda:
- EMA/SMA, RSI, MACD, ATR: `NOT_COMPUTED`
- Chandelier Exit: `NOT_COMPUTED`
- Stop_ATR ve Stop_struct: `NOT_COMPUTED`
- P10/P50/P90 ve DIR/RET/CLS: `NOT_AVAILABLE`

A3'ün `R_gain < 1.0` ifadeleri başlangıç stopu ve `R_unit` bilinmeden hesaplanamaz. Bunlar doğrulanmış R-multiple değildir.

Faz-1 kilitleri:
- `ENABLE_CHANDELIER_EXIT=true`
- `ENABLE_PROFIT_FLOOR=true`
- `ENABLE_TRIM_COOLDOWN=true`
- `ENABLE_ASYMMETRIC_TPSL=false`
- `PHASE_1_CORE_ONLY=true`

Modüllerin şartnamede aktif olması, hesaplama girdilerinin ve runtime'ın bu oturumda mevcut olduğu anlamına gelmez. Bu nedenle hiçbir giriş, stop-loss veya kâr-al fiyatı üretilmemiştir.

---

## 12. Portföy Risk ve Kill Switch

Aşağıdakiler hesaplanmış değildir:
- 60 günlük korelasyon matrisi
- 252 günlük tarihsel VaR_95 / ES_95 / VaR_99 / ES_99
- Aylık stres testi
- Pozisyon bazlı gap/liquidation stress
- `Q_planned`, `Q_gap`, `Q_liq`, `Q_final`
- Portföyün doğrulanmış günlük kayıp ve maksimum drawdown serisi

Parametrik VaR kullanılmamıştır.

**Kill Switch:** `NOT_COMPUTABLE`; `MANUAL_PORTFOLIO` mutabakatı tamamlanana kadar `RECONCILIATION_REQUIRED`. A4'ün `NORMAL` sonucu kabul edilmez.

---

## 13. 1D / 5D / 20D Görünüm

Bunlar model fiyat tahmini değildir; yalnızca olay ve risk senaryolarıdır.

| Ufuk | Ana olay | Görünüm |
|---|---|---|
| 1D | 11 Aralık sonrası yeni hafta açılışı | Cuma toparlanması var; endeksler 50/200 günlük ortalamaların altında ve genişlik zayıf. `HIGH_VOLATILITY` sürüyor. |
| 5D | MU 17 Aralık Q1 FY2027 bilançosu; Fed/ECB ve makro veri akışı | Yarı iletken ve bellek hisselerinde olay riski yüksek. MU blackout sürer. |
| 20D | Yıl sonu pozisyon ayarlamaları, likidite ve faiz beklentileri | AI altyapı talebi ile yüksek CapEx/finansman maliyeti arasındaki ayrım belirleyici. |

Kalibre `P10/P50/P90`, DIR/RET/CLS olasılıkları yoktur; fiyat/getiri tahmini verilmemiştir.

---

## 14. 3M Kanonik Dışı Senaryo

3M, v7.0 Forecast Engine'in kanonik 1D/5D/20D ufuklarından ayrı operasyonel bağlamdır.

- Olumlu senaryo: AI veri merkezi ve elektrik şebekesi yatırımlarının sürmesi; yarı iletken, bellek, PCB ve regüle altyapı şirketlerinde sipariş/gelir görünümünün güçlenmesi.
- Olumsuz senaryo: Faizlerin yüksek kalması, CapEx finansmanının borç/seyrelme ile yapılması, AI yatırımlarının getirisine ilişkin şüphe, kredi koşullarının sıkılaşması.
- İzlenecek kanıtlar: MU bilanço ve HBM rehberliği; GOOGL/META CapEx ve FCF; CRWV finansman/borç; ETR/LNT/XEL/AEE düzenlenmiş yatırım getirisi ve borç vade duvarı; MCHP/TTMI sipariş ve marjlar.

Bu senaryolar fiyat hedefi veya olasılık tahmini değildir.

---

## 15. Veri Eksikleri ve Hesaplanamayan Alanlar

1. Ortak `decision_time`, `session_id`, `analysis_id`.
2. Broker ekstresi, kesin adet, ortalama maliyet, işlem/komisyon geçmişi.
3. Toplam TL bakiye ile USD varlık/nakit toplamı mutabakatı.
4. `-%87,48` ve `₺2.360,85` alanlarının tanımı.
5. Her alan için `asof_date`, `available_at`, `revision_no`, `source`, `quality_status`.
6. Ana 40–60 hisselik araştırma evreninin tam ve doğrulanmış listesi.
7. Bazı adaylarda 20G ADV'nin bağımsız teyidi.
8. Tam PIT OHLCV serisi ve deterministik teknik motor çıktısı.
9. DCF için borç, lease, NCI, pension, diluted shares, WACC ve terminal senaryo girdileri.
10. Son 30 günlük analist EPS revizyon serisi.
11. L1 NBBO/spread verisi.
12. 60G korelasyon ve 252G tarihsel VaR/ES serisi.
13. Kill Switch için günlük MTM ve drawdown geçmişi.
14. Makro motoru için HY OAS, 252G dağılım, SPY/RSP 20G, DXY 20G z-score ve tam breadth girdileri.

---

## 16. Şartname Çelişkileri ve Açık Konular

Bu rapor aşağıdaki konuları sessizce çözmemiştir:

- `quality_status` yedi durum ile bazı `QualityEnum` tanımlarının altı durum olması.
- Bölüm 76.9'da `<=0` değerlerin INVALID davranışı ile Bölüm 78.3'te negatif EPS/FCF özel finansal adaptörünün ilişkisi.
- Cash Runway formülünün ham birimi yıl iken rapor biriminin ay olarak belirtilmesi; açık `×12` dönüşümü.
- Bölüm 78.8 haber yaşlandırmasında olay tarihi, ilk yayın ve `available_at` arasındaki kesin seçim.
- `Spread_avg` OHLCV proxy katsayısı ve ilgili bölüm/EK-F tanımı arasındaki fark.
- Haftalık kayıp eşiği için Bölüm 76.5 ve Bölüm 80 arasındaki uyum.
- Ana araştırma evreni ile Watchlist sayımının ayrılması ve 40–60 evrenin nasıl doldurulacağı.

`OWNER_DECISION_REQUIRED` maddeleri proje sahibi onayı olmadan aktif kurala dönüştürülmemiştir.

---

## 17. Nihai Karar Tablosu

| Sembol | Mevcut/Yeni | Evren statüsü | Ajanların ortak görüşü | A5 kararı | Veri kalitesi |
|---|---|---|---|---|---|
| GOOGL | Mevcut | `ELIGIBLE_CORE` | Açık pozisyon; teknik SAT hesaplanmadı | `HOLD` | `RECONCILIATION_REQUIRED` |
| DDOG | Mevcut | `ELIGIBLE_CORE` | Açık pozisyon; teknik SAT hesaplanmadı | `HOLD` | `RECONCILIATION_REQUIRED` |
| META | Mevcut | `ELIGIBLE_CORE` | Açık pozisyon; CapEx/hukuki risk | `HOLD` | `RECONCILIATION_REQUIRED` |
| SKHY | Mevcut | Yeni alım için `MIN_HISTORY_FAIL` | A1/A2 252g başarısız; A3 yanlışlıkla VALID_CORE | `HOLD`; ekleme yok | `PARTIALLY_VERIFIED` |
| MU | Yeni | Yapısal aday | 17.12 bilanço blackout | `WAIT("EVENT_OR_REGIME_LOCK")` | `PARTIALLY_VERIFIED` |
| CRM | Yeni | Yapısal aday | Gap ve haber kategorisi uyuşmazlığı | `WAIT("DATA_QUALITY")` | `CONFLICT` |
| COF | Yeni | Yapısal aday | Banka adaptörü | `WAIT("COLD_START_LOCK")` | `PARTIALLY_VERIFIED` |
| ETR | Yeni | Yapısal aday | Altyapı adaptörü | `WAIT("COLD_START_LOCK")` | `PARTIALLY_VERIFIED` |
| CRWV | Yeni | Yapısal aday | Finansman/seyrelme/borç riski | `WAIT("DATA_QUALITY")` | `PARTIALLY_VERIFIED` |
| LNT | Yeni | Yapısal aday | Altyapı adaptörü | `WAIT("COLD_START_LOCK")` | `PARTIALLY_VERIFIED` |
| CG | Yeni | Yapısal aday | Varlık yönetimi | `WAIT("COLD_START_LOCK")` | `PARTIALLY_VERIFIED` |
| TTMI | Yeni | Yapısal aday | İki gap; ADV teyidi | `WAIT("DATA_QUALITY")` | `PARTIALLY_VERIFIED` |
| BGC | Yeni | Yapısal aday | Likidite tabana yakın | `WAIT("COLD_START_LOCK")` | `PARTIALLY_VERIFIED` |
| GLXY | Yeni | Yapısal aday | >%10 gap; ADV teyidi | `WAIT("DATA_QUALITY")` | `PARTIALLY_VERIFIED` |
| CENX | Yeni | Yapısal aday | Emtia adaptörü | `WAIT("COLD_START_LOCK")` | `PARTIALLY_VERIFIED` |
| SONO | Yeni | Yapısal aday | Marj/bellek maliyeti; ADV teyidi | `WAIT("DATA_QUALITY")` | `PARTIALLY_VERIFIED` |
| RUN | Yeni | Yapısal aday | Proje borcu/faiz duyarlılığı | `WAIT("COLD_START_LOCK")` | `PARTIALLY_VERIFIED` |
| INTC | Yeni | Yapısal aday | Gap ve seyrelme | `WAIT("DATA_QUALITY")` | `PARTIALLY_VERIFIED` |
| XEL | Yeni | Yapısal aday | Altyapı adaptörü | `WAIT("COLD_START_LOCK")` | `PARTIALLY_VERIFIED` |
| MCHP | Yeni | Yapısal aday | Rehberlik/FCF olumlu | `WAIT("COLD_START_LOCK")` | `PARTIALLY_VERIFIED` |
| AEE | Yeni | Yapısal aday | Altyapı adaptörü | `WAIT("COLD_START_LOCK")` | `PARTIALLY_VERIFIED` |
| TPG | Yeni | Yapısal aday | Varlık yönetimi | `WAIT("COLD_START_LOCK")` | `PARTIALLY_VERIFIED` |
| VRNS | Yeni | Yapısal aday | Negatif GAAP EPS | `WAIT("DATA_QUALITY")` | `PARTIALLY_VERIFIED` |
| SYNA | Yeni | Yapısal aday | Birleşme/negatif OCF | `WAIT("DATA_QUALITY")` | `PARTIALLY_VERIFIED` |
| ABCL | Yeni | Yapısal aday; kimlik/ADV teyidi | Biyoteknoloji ve nakit pisti | `WAIT("DATA_QUALITY")` | `PARTIALLY_VERIFIED` |
| PAYO | Yeni | Yapısal aday; ADV tabana yakın | OCC katalizörü; ADV teyidi | `WAIT("DATA_QUALITY")` | `PARTIALLY_VERIFIED` |
| EMXC | Yeni | ETF | Core dışı | `UNIVERSE_OUT_OF_SCOPE` | `VALID` |
| ACHR | Yeni | Fiyat <$5, NYSE/S&P500 dışı | Core dışı | `UNIVERSE_OUT_OF_SCOPE` | `VALID` |
| TE | Yeni | Fiyat <$5, NYSE/S&P500 dışı | Core dışı | `UNIVERSE_OUT_OF_SCOPE` | `VALID` |
| YARW | Yeni | ADV <$20M | Core dışı | `UNIVERSE_OUT_OF_SCOPE` | `VALID` |
| BCBP | Yeni | ADV <$20M | Core dışı | `UNIVERSE_OUT_OF_SCOPE` | `VALID` |
| ACCV | Yeni | ADV <$20M, 48 gün | Core dışı | `UNIVERSE_OUT_OF_SCOPE` | `VALID` |
| SUNB | Yeni | NYSE/S&P500 dışı, 199 gün | Core dışı | `UNIVERSE_OUT_OF_SCOPE` | `VALID` |
| CCJ | Yeni | NYSE/S&P500 dışı | A4'ün S&P500 kabulü yanlış | `UNIVERSE_OUT_OF_SCOPE` | `VALID` |
| ITT | Yeni | NYSE/S&P500 dışı | A4'ün S&P600 sınıflaması uygun değil | `UNIVERSE_OUT_OF_SCOPE` | `VALID` |
| BWA | Yeni | NYSE/S&P500 dışı | A4'ün kabulü yanlış | `UNIVERSE_OUT_OF_SCOPE` | `VALID` |
| ALH | Yeni | NYSE/S&P500 dışı | Core dışı | `UNIVERSE_OUT_OF_SCOPE` | `VALID` |
| NATL | Yeni | NCR Atleos, NYSE/S&P500 dışı | A4 şirket kimliği yanlış | `UNIVERSE_OUT_OF_SCOPE` | `VALID` |
| CLS | Yeni | NYSE/S&P500 dışı | A4'ün kabulü yanlış | `UNIVERSE_OUT_OF_SCOPE` | `VALID` |
| CRBG | Yeni | NYSE/S&P500 dışı | Core dışı | `UNIVERSE_OUT_OF_SCOPE` | `VALID` |
| OGE | Yeni | NYSE/S&P500 dışı | A4'ün kabulü yanlış | `UNIVERSE_OUT_OF_SCOPE` | `VALID` |
| AA | Yeni | NYSE/S&P500 dışı | A4'ün kabulü yanlış | `UNIVERSE_OUT_OF_SCOPE` | `VALID` |
| DPC | Yeni | Dauch Corp.; NYSE, 119 gün | A4 şirket kimliği yanlış | `UNIVERSE_OUT_OF_SCOPE` | `VALID` |
| BXMT | Yeni | NYSE/S&P500 dışı Mortgage REIT | Core dışı | `UNIVERSE_OUT_OF_SCOPE` | `VALID` |

---

## 18. Denetim ve Güvenlik Beyanı

- `LIVE_EXECUTION_ALLOWED=false` korunur.
- `AUTO_EXECUTE_DEFAULT=false` korunur.
- `PHASE_1_CORE_ONLY=true` korunur.
- `ENABLE_PYRAMIDING=false` korunur.
- `ENABLE_ASYMMETRIC_TPSL=false` korunur.
- `ENABLE_CAPITAL_ROTATION=false` korunur.
- `ENABLE_S_VOLUME_INST=false` korunur.
- `ENABLE_S_VALUATION=false` korunur.
- `KELLY_ENABLED=false` korunur.
- Canlı emir gönderilmemiştir.
- Kod, ana şartname veya diğer ajan dosyaları değiştirilmemiştir.
- Deterministik Python/SQL motoru çalıştırıldığı iddia edilmemiştir.
- Sayısal skor, stop, hedef, VaR/ES veya pozisyon büyüklüğü uydurulmamıştır.

## Nihai hüküm

**Bugünkü şartnameye uygun karar:**

1. Yeni pozisyon açma: **YOK — `WAIT("COLD_START_LOCK")`**.
2. MU: **earnings blackout** nedeniyle ayrıca bekle.
3. Mevcut GOOGL/DDOG/META/SKHY: **mutabakat tamamlanana kadar `HOLD + RECONCILIATION_REQUIRED`**; bu karar teknik/temel onay değildir.
4. SKHY: mevcut pozisyon izlenebilir; yeni alım/ekleme yok.
5. A4'ün `NORMAL` Kill Switch sonucu reddedilir; gerçek Kill Switch durumu hesaplanamıyor.
6. Ana 40–60 hisselik Core Universe henüz kanıtlanmış değildir; watchlist ile karıştırılmamalıdır.

**A5 çalışma sonucu:** `PARTIALLY_VERIFIED — NO_NEW_BUY — PORTFOLIO_RECONCILIATION_REQUIRED`


---

## 6. SON KARAR — TEK SATIRLIK ÖZET

**YENİ ALIM YOK. GOOGL/DDOG/META/SKHY: HOLD (mutabakat şartıyla); SKHY'ye ekleme yok. MU bilanço blackout'unda. Öncelikli takip: MCHP → ETR → XEL → AEE → COF. Stop/TP seviyeleri veri olmadan üretilmedi. Kill Switch: NOT_COMPUTABLE. Canlı emir: KAPALI.**

Bu karar, ARFEZ AI v7.0'ın mevcut `MANUAL_PORTFOLIO + COLD_START` güvenlik kapıları ve eldeki doğrulanabilir veri setiyle sınırlıdır. Yeni veri geldiğinde aynı kanonik akış yeniden çalıştırılmalıdır.
