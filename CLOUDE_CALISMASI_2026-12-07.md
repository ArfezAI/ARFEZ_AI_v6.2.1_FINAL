Görev dosyasını okuyorum: A1 raporunu inceledim, şimdi A2 ve A3 bölümlerine geçiyorum ve A4 denetimine hazırlanıyorum.

# A4 (CLAUDE) Denetim Raporu: Mimari, Entegrasyon ve Kırmızı Takım

**Tarih:** 6 Aralık 2026. **Kapsam:** txt görevindeki A4 EK protokolü; A1, A2 ve A3 raporlarının denetimi ve EK-G kod paketinin incelenmesi.

**Varsayım:** İki farklı görev metni aldım. Yüklenen txt A4 olarak numaralandırıyor; mesajdaki metin ise "A7 Kırmızı Takım" diyor. Txt'yi esas aldım. Kırmızı takım sondaları mimari denetimin parçası olarak yer alıyor. İsimlendirme çelişkisi için A4-16'ya bakın.

**Yöntem ve sınırlar:**
- Proje dosyası, şartname veya kod değiştirilmedi.
- EK-G.1–G.5 kod blokları `ARFEZ_AI_v6_2_1_FINAL.md` içinden geçici bir kopyaya çıkarıldı ve orada çalıştırıldı. Bu bir S3 kanıtıdır, ancak gerçek depo değil, şartnamedeki prototip koddur.
- AL motoru, risk motoru, audit, backtest ve execution modülleri verilmedi. Bunlar için "erişim yok, doğrulanamadı" demek zorundayım.
- Web aramasıyla yalnızca A1'in GOOGL ve SKHY devirlerini doğruladım. Birincil SEC dosyalarına ulaşılamadı, dolayısıyla bu bulgular S4-ikincil düzeyindedir.

## 1. Yönetici özeti

- **Test sonucu:** 31 testten 30'u geçti, 1'i başarısız (S3). Başarısız test A3-02'yi doğruluyor.
- **Statü:** Bölüm 85.5 uyarınca modül `IMPLEMENTED_TESTED` olamaz. Ölçülen toplam kapsam %74.
- **Yetki ve audit boşluğu:** `LIVE_EXECUTION_ALLOWED` hiçbir kod yolunda tüketilmiyor. Gate'in onay alanları düz boolean. `audit_trail.py` yok.
- **Kırmızı takım:** Tekrar çağrı, bozuk fiyat ve süreç yeniden başlatma altında üç yeniden üretilebilir hata buldum.
- **A1 – GOOGL:** Çelişki S4 ile çözüldü. Düşüş doğru; "olumlu Q3" anlatısı EPS ve nakit akışı açısından yanlış.
- **A2:** Kullanılabilir sayısal girdi üretmedi.

## 2. S3 sonuçları

**pytest:** `1 failed, 30 passed`.
- Başarısız test: `test_asymmetric_tpsl_disabled_preserves_v621_outputs`, motor 20.31, referans 19.52.
- Neden: referans fonksiyon `crowding_score × 10` katkısını içermiyor. Bu katsayı şartnamede ve EK-F'de tanımsız.

**Kapsam (yalnızca EK-G.5 testleriyle):**

| Modül | Ölçülen | Bölüm 82 eşiği |
|---|---|---|
| `sell_engine.py` | %69 | ≥ %90 |
| `portfolio_state_store.py` | %88 | %100 |
| `pit_guard.py` | %46 | ≥ %90 |
| `pipeline.py` | %76 | — |
| `gates.py` | %83 | — |
| `rotation_engine.py` | %98 | ≥ %80 |

## 3. Bulgular

### 3.1 Kod ve entegrasyon

| ID | Önem | Kanıt | Bulgu | Etki ve öneri |
|---|---|---|---|---|
| A4-01 | Yüksek | S3 | A3-02 doğrulandı. Referans test ile motor aynı girdiyi hesaplamıyor. | Kapı testi kırmızı. Crowding katsayısını EK-F'ye taşıyın veya referansı düzeltin. |
| A4-02 | Yüksek | S3 | Gate'e 101 sinyal kaydedilince `can_unlock_live` kalıcı olarak `False` dönüyor ("101/75" mesajı yanıltıcı). `record_signal` üst sınır koymuyor. A3'ün düzeltilmiş ortalama yorumuna katılıyorum. Kalite metriği (1 − skor/200) hâlâ bir tasarım sorunu. | 50–100 aralığı bir kayıt sınırı mı, ihlal mi, şartnamede açık değil. Netleştirin. |
| A4-03 | Orta-Yüksek | S3 | `evaluate()` içinde `front_run_tp_executed = True` atanıyor. Lot 0'a düşüp `TRIM_QTY_ZERO_HOLD` olsa bile (qty 1 ve 3 ile denendi) kilit yanıyor. | İcra edilmemiş bir TP-önü hakkı kalıcı olarak kayboluyor. Kilidi yalnızca `apply_execution` sonrası yazın. |
| A4-04 | Yüksek | S3 + S1 | Aynı barın iki kez değerlendirilmesinde (retry) `intraday_breach_count` 1'den 2'ye çıkıp `EXIT` üretiyor. İhlal zaman damgasıyla sayılıyor, bar kimliğiyle değil. Ayrıca "günlük" eşik girişe göre ölçülüyor (Bölüm 76.11.7.2 formülü böyle). | Yinelenen çağrı zorunlu çıkışa yol açabilir. Bar bazlı idempotency anahtarı ve gün başı referansı gerekir. |
| A4-05 | Yüksek | S3 | A3'ün üç iddiası doğrulandı. Kill Switch `RESTRICTED`/`TRIGGERED` altında M hep 2.5 kalıyor, override uygulanmıyor. `HYSTERESIS_BAND` okunmuyor. WATCH durumunda M daralmıyor ve WATCH `HOLD` olarak kalıcılaşıyor (DB'de status `HOLD`). | Bölüm 80.4 ve 77A Adım 9'daki davranışlar kodda yok. |
| A4-06 | Orta | S3 | EOD modunda wick ve spread `None` iken `liquidity_confidence_level = "INFERRED"` kalıyor; şartname "UNKNOWN" diyor (Bölüm 79B.4). A3 doğrulandı. | Audit alanı gerçeği yansıtmıyor. |
| A4-07 | Yüksek | S3 | Data Sanity Guard yalnızca `quality_status` ve pozitiflik kontrol ediyor. `quality_status="VALID"` ama yanlış bir close (100'den 50'ye) doğrudan `HARD_STOP_BREACHED`, yani `MKT` EXIT üretiyor. `md["available_at"]` hiç kontrol edilmiyor (gelecek tarihli veri `HOLD` döndü, ancak PIT guard devreye girdiği için değil). | Bozuk bir tick gereksiz çıkışa yol açabilir. Atlama/jump kontrolü ve `md` düzeyinde PIT doğrulaması ekleyin. |
| A4-08 | Yüksek | S2 | `LIVE_EXECUTION_ALLOWED` kodda yalnızca gate'in dönüş metninde geçiyor, hiçbir yer bayrağı okumuyor. `committee_approved` ve `audit_ok` düz atanabilir boolean. RBAC veya imza yok (Bölüm 76.12'ye aykırı). EK-G'de `audit_trail.py` yok. `INSERT OR REPLACE` ve değiştirilebilir `exit_reasons_log` İlke 9'daki append-only şartıyla bağdaşmıyor. `SatDecision` kalıcılaşmıyor. | Statik kilit yalnızca metin. AL/audit/execution modülleri verilmediği için tam tablo doğrulanamadı. |
| A4-09 | Orta | S2 + S3 | `evaluate()` yan etkili (HWM, stop, kilitler `pos` üzerinde değişiyor). `run_sat_step` HOLD'da bile upsert yapıyor. `evaluate`, `upsert` ve `apply_execution` ayrı commit'ler. `PaperTradingGate` yalnızca bellekte; yeniden başlatmada sinyal sayacı sıfırlanır. | Kesinti anında state ile satış kaydı ayrışabilir. Tek transaction ve gate kalıcılığı gerekir. |
| A4-10 | Orta | S3 + hipotez | Eksik `md` alanı veya tanımsız rejim `KeyError` ile çöküyor; `run_sat_step`'te try/except yok. Çağıran kod verilmediği için bu bir risk hipotezi. | Hata sessizce "başarılı" raporlanabilir. |
| A4-11 | Orta | S2 + S3 | `PortfolioCoordinator` `PYRAMID_CANDIDATE` üretiyor (AL `BUY_CANDIDATE` + SAT `HOLD`). Bu etiket şartnamede tek bir yerde, yalnızca EK-G.4c kodunda geçiyor; Bölüm 77 etiket matrisinde yok. | Şartnamede tanımsız davranış. |
| A4-12 | Orta | S3 + S1 | 81A.2'deki `test_min_edge_safety_margin_asymmetric` EK-G.5'te yok. Test sayısı farklı yerlerde 4 (85.1), 20 (81A.2), "24+" (EK-G başlığı) ve fiilen 31. Fixture yalnızca `RISK_ON` ve `RISK_OFF` içeriyor; güncel rejim `TRANSITION` için çalıştırma `KeyError` verdi. | Test envanteri güvenilir değil. |
| A4-13 | Düşük-Orta | S1 | Şartname hijyeni: `0.64` kalıntısı (4 yerde), EK-F'de `TRIM_75_THRESHOLD` ve `EXIT_THRESHOLD` ikisi de 92, A3'ün P2 listesindeki diğer kalıntılar. | Bölüm 83 İlke 2 ve 4 ("tek aktif değer") ihlali riski. |

### 3.2 A1 raporu denetimi

| ID | Önem | Kanıt | Bulgu |
|---|---|---|---|
| A4-14a | Orta | S1 | Başlıkta 29/13/3, §15'te 27/11/7, §17'de 26/11/6 (toplam 43, "45" iddiası hatalı), §21'de 26/11/8 olmak üzere dört farklı güven/durum dağılımı var. §21 "§15 düzeltildi" diyor ama §15 değişmemiş. |
| A4-14b | Orta | S1 | A1 veri kesim zamanını 7 Aralık ~14:00 UTC+3 olarak yazıyor; sistem tarihi 6 Aralık 2026. Etiket hatası ya da saat uyuşmazlığı; PIT açısından kesime güvenilemez. |
| A4-14c | Yüksek | S4-ikincil | **GOOGL çelişkisi çözüldü.** Hisse 29 Ekim 2026'da %12.6 düşüp 283.82 dolardan kapandı (AP/Fortune; rekor düşüş). Q3: gelir 127.6 mlr $ (+%25), net gelir 26.17 mlr $ (−%25), seyreltilmiş EPS 2.12 $ (−%26, beklenti ~2.9–3.0 $, **miss**), capex 51.36 mlr $, serbest nakit akışı −9.07 mlr $. Cloud 30.71 mlr $ (+%103) ve backlog 560.8 mlr $ A1'in devraldığı değerlerle uyumlu. A1'in "olumlu Q3" anlatısı EPS ve nakit akışını kaçırmış. Birincil SEC 8-K doğrulanmadı. |
| A4-14d | Orta | S4-ikincil | **SKHY ADS oranı:** 1 ADS = 0,1 adi hisse (Nasdaq, Seviye 3 ADR). Temmuz'da ADR yerel hisseye göre yaklaşık %30–39 primli işlem görüyordu (güncel değil). A1'in "EPS çelişkisi" bu oranla yeniden hesaplanabilir. ARFEZ için ADR ile KRX fiyatını ayıran veri alanı gerekir (hipotez). |

### 3.3 A2 raporu denetimi

| ID | Önem | Kanıt | Bulgu |
|---|---|---|---|
| A4-15 | Orta-Yüksek | S1 | Kendi beyanına göre canlı erişimi yok; tüm makro tablo UNVERIFIED. Kullanılabilir S_macro girdisi üretmedi. `TRANSITION` rejimi INFERENCE olarak verilmiş; rejim şartnamede kural bazlı belirleniyor (Bölüm 38.3/76.10), A2'nin çıkarımı girdi olamaz. Etiket sistemi (VERIFIED/INFERENCE/…) görev şablonundaki S1–S4 ile uyuşmuyor. Portföy notlarında ₺ değerleri var (Faz 1 dışı). 19 radar şirketinin çoğu A1'in 45 sembollük evreninde yok. |

### 3.4 Diğer

- **A4-16 (Düşük, S1):** A4 EK §5.3 A7'yi "yazılım modülü" olarak tanımlıyor; mesajdaki metin A7'yi ajan olarak kullanıyor. Görev sahipliği belirsiz.
- **A4-17 (Hipotez):** Portföydeki 4 hisse (GOOGL, DDOG, META, SKHY) aynı AI faktörüne yakın. `MAX_FACTOR_WEIGHT 0.30` ve `MAX_POSITION_WEIGHT 0.07` ile uyum, ağırlık verisi olmadan doğrulanamaz.

## 4. Çelişkiler ve belirsizlikler

- A3 "S3 çalıştırılamadı" demişti. Ben kodu çalıştırabildim; A3-02 artık S3 düzeyinde.
- A1'in GOOGL anlatısı ile S4 verileri çelişiyor. Çözüm yukarıda (A4-14c).
- 50–100 sinyal şartı için gate'in davranışı (A4-02) şartnameyle tek anlamlı biçimde eşleştirilemiyor.

## 5. Önerilen test senaryoları

| Senaryo | Beklenen sonuç |
|---|---|
| Aynı bar için `run_sat_step` iki kez | İkinci çağrı hiçbir state'i değiştirmez |
| `qty=1` veya `qty=3` ile TP-önü | Kilit yalnızca satış gerçekleşirse yanar |
| Gerçek değerin yarısı kadar close, `VALID` etiketli | EXIT yerine `HOLD` ve uyarı |
| Süreç yeniden başlatma | Gate sayacı ve pozisyon state'i korunur |
| `TRANSITION`, `HIGH_VOLATILITY`, `CRISIS_STRESS` rejimleri | Çökme yok, rejim parametreleri uygulanır |
| Kill Switch `RESTRICTED` ile `evaluate` | M değeri 3.5 (`RISK_OFF` satırı) |

## 6. Canlıya geçiş öncesi kontrol listesi

Yalnızca kontrol listesi olarak aktarıyorum; karar A0'ındır.
- Başarısız test kapatılmalı.
- Bölüm 82 kapsam eşikleri sağlanmalı.
- Statik kilitler gerçek kodda okunmalı.
- Append-only audit ve RBAC'li onay olmalı.
- Idempotency ve tek transaction olmalı.
- Gerçek veri hattında PIT doğrulaması yapılmalı.

## 7. Devir notu

- **A3:** S3 çalıştırması artık mümkün; A4-01 ve A4-05 sonuçlarıyla karşılaştırın.
- **A1:** A4-14a, b, c, d; birincil SEC 8-K ve SKHY EPS yeniden hesabı bekliyor.
- **A2:** A4-15; canlı veri olmadan rejim girdisi kullanılamaz.
- **Şartname sahibi:** A4-13 ve A4-12.
- **A0:** A4-07, A4-08 ve A4-04 en yüksek riskli üçlüdür.

Sonda betiklerini dosya olarak sunabilirim.
