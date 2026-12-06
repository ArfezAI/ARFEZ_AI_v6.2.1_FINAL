# ARFEZ AI v6.2.1 — Bağımsız Denetim Raporu
## A5 / A6 / A7 Modül İlişkisi ve State Store Denetimi

**Hazırlayan:** Z.ai — Bağımsız Denetim ve Finansal Analiz Ajanı
**Hedef:** A0 (Orkestratör / Risk Komitesi) Değerlendirmesi
**Tarih:** 7 Aralık 2026
**Referans Şartname:** ARFEZ_AI_v6.2.1-REV-B (KISIM VI, Bölüm 74–87, EK-F/G/H)
**Kanıt Profili:** S1 (Doküman) + S2 (Statik Kod) — S3/S4 bu oturumda yapılamadı

> **GİZLİ** — Yalnızca ARFEZ proje ekibi ve A0 değerlendirmesi içindir.

---

## 1. Yönetici Özeti

Bu rapor, ARFEZ AI v6.2.1 mimarisinde A5 (AL Motoru), A6 (SAT Motoru) ve A7 (Sermaye Rotasyonu, Kill Switch, Backtest, PaperTradingGate) modüllerinin birlikte çalışmasından doğabilecek portföy, sermaye, pozisyon ve State Store tutarsızlıklarına odaklanan bağımsız denetim raporudur. Denetim, ZAI_PROMPT.md EK 8.1–8.6 protokolü uyarınca yürütülmüştür; A4'ün (Claude) genel mimari denetimi tekrar edilmemiş, yalnızca portföy/state kökenli bulguların mimari kökenli olanları A4'e yönlendirilmiştir.

Denetim **23 bulgu** üretmiştir: **8 yüksek, 10 orta, 5 düşük-orta** önem derecesinde. Kanıt profili ağırlıklı S1 (doküman) ve S2 (statik kod) düzeyindedir. S3 (çalıştırılabilir test) ve S4 (canlı veri) bu oturumda yapılmamıştır; nedenleri Eksiklikler bölümünde açıklanmıştır. Bulgular, A4 raporundaki birkaç iddiayı (front-run kilit timing, retry idempotency, Kill Switch override eksikliği, PaperTradingGate bellek içi kalıcılık) S2 düzeyinde bağımsız olarak doğrulamaktadır.

**En kritik üç bulgu:**

**(i)** Portfolio State Store bir pozisyon deposudur, portföy/sermaye deposu değildir — EK 8.4'te istenen 12 sermaye değerinin sekizi (nakit bakiyesi, bloke sermaye, kullanılabilir sermaye, portföy piyasa değeri, bekleyen emirler, kısmi gerçekleşmeler, sermaye tahsis kayıtları, risk limitleri) State Store şemasında mevcut değildir (Z-01).

**(ii)** `pipeline.py` serbest nakiti karar anındaki hipotetik fiyat ve miktarla (`sell_qty × md["close"]`) hesaplayıp `rotation_engine`'e aktarır; gerçekleşmiş dolum fiyatını veya kısmi dolum durumunu beklemez. Bu, varolmayan sermayenin yeni pozisyona tahsis edilmesine yol açabilir (Z-02).

**(iii)** `front_run_tp_executed` kilidi `evaluate()` içinde, `apply_execution`'dan önce yazılır; clearing rule satışı HOLD'a düşürse veya emir hiç gerçekleşmese bile kilit kalıcı olarak yanar (Z-03).

Canlıya geçiş öncesi en yüksek riskli bulgular **Z-01** (sermaye mutabakat altyapısı yok), **Z-02** (hipotetik freed_cash) ve **Z-07**'dir (Kill Switch RESTRICTED/TRIGGERED rejim override kodda uygulanmıyor). Üçü de A0'ın doğrudan karar alanına girer.

---

## 2. Görev ve Kapsam

Bu denetim, ZAI_PROMPT.md EK bölümünde tanımlanan yardımcı denetçi rolü çerçevesinde yürütülmüştür. Görev, A5–A7 modüllerinin birlikte çalışmasından doğabilecek sermaye, pozisyon ve durum tutarsızlıklarını kanıta dayalı olarak ortaya çıkarmaktır.

**Kapsam İÇİNDE:** A5 AL sinyali → A6 SAT kararı → A7 sermaye rotasyonu zinciri; Portfolio State Store (Bölüm 80A, EK-G.2) şeması ve lifecycle; `pipeline.py` (EK-G.4c) orkestrasyon akışı; `gates.py` (EK-G.4b) PaperTradingGate; `rotation_engine.py` (EK-G.4a); pozisyon/emir durum ayrımı (EK 8.3) ve sermaye mutabakatı (EK 8.4).

**Kapsam DIŞINDA:** A4'ün genel mimari, entegrasyon ve Red Team denetimi; AL motoru, `risk_engine`, `backtest_engine`, `audit_trail`, `pit_store` modüllerinin iç mantığı (SPECIFIED_NOT_IMPLEMENTED); hisse bazlı finansal analiz (A1/A2/A3 rolü); şartname veya kod değişikliği.

**Değiştirilemez kurallar:** Proje dosyaları, kod, veritabanı veya şartname değiştirilmedi. Gerçek portföy verisi veya canlı sistem erişimi yoktur. Yapılmamış hesaplama yapılmış gibi sunulmamıştır. A5'in AL sinyali üretmesi pozisyon açıldığı anlamına gelmemiş, A6'nın SAT kararı emir gerçekleştiği anlamına gelmemiş, A7'nin rotasyon önerisi nakdin serbest kaldığı anlamına gelmemiştir (EK 8.2).

---

## 3. Kullanılan Veri ve Kaynaklar

Denetim aşağıdaki kaynaklar üzerinden yürütülmüştür. Tüm kaynaklar `/home/z/my-project/upload/` dizininde mevcuttur.

| Kaynak | İçerik | Kullanım |
|---|---|---|
| ARFEZ_AI_v6.2.1_FINAL.md | Ana şartname (~8770 satır): KISIM VI, Bölüm 74–87, EK-F thresholds.yaml, EK-G Python kod blokları, EK-H | Kanonik teknik hükümler; EK-G kod bloklarının statik incelenmesi |
| ARFEZ_A5_GOREV_BELGESI.md | AL Motoru 14 adım, skorlama, stop-loss (801 satır) | A5 görev sınırı ve Effective_RR_Net formül çelişkisi (Z-11) |
| ARFEZ_A6_GOREV_BELGESI.md | SAT Motoru 10 adım, Exit_Risk_Score, State Store (982 satır) | A6 görev sınırı; Kill Switch hook ve lifecycle kuralları |
| ARFEZ_A7_GOREV_BELGESI.md | Sermaye rotasyonu, Kill Switch, Backtest, PaperTradingGate (823 satır) | A7 görev sınırı; U_i/U_j ve gate koşulları |
| A4 (Claude) denetim raporu | Kullanıcı mesajında sağlanan önceki denetim raporu | Bağımsız doğrulama referansı; çelişki/uyum belirleme |
| A5/A6 (Qwen) denetim raporu | Kullanıcı mesajında sağlanan önceki denetim raporu | Stop/TP ve crowding ×10 bulgularının çapraz kontrolü |

**Kod erişimi:** `portfolio_state_store.py`, `rotation_engine.py`, `sell_engine.py`, `pipeline.py`, `gates.py`, `pit_guard.py` ve `test_sat_v621.py` ayrı `.py` dosyaları olarak verilmedi; ancak EK-G bölümünde tam kaynak kod olarak gömülüdürler. Bu nedenle statik kod incelemesi (S2) şartnamedeki EK-G kod blokları üzerinden yapılmıştır. Bu kod blokları prototip niteliğindedir (şartname statüsü SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED); gerçek depo kodu değildir.

---

## 4. Analiz Yöntemi

Denetim dört analitik çerçeve üzerine kurulmuştur:

**(1) Pozisyon/emir durum ayrımı (EK 8.3):** Promptta listelenen 14 pozisyon/emir durumunun sistemde gerçekten kullanılıp kullanılmadığı kaynak kod kanıtıyla doğrulanmıştır. Öneri niteliğindeki durumların mevcut uygulama gibi sunulmamasına özen gösterilmiştir.

**(2) Sermaye ve State Store mutabakatı (EK 8.4):** Nakit bakiyesi, açık pozisyon miktarı, ortalama maliyet, gerçekleşmiş işlemler, bekleyen emirler, kısmi gerçekleşmeler, bloke sermaye, kullanılabilir sermaye, portföy piyasa değeri, risk limitleri, sermaye tahsis kayıtları ve karar/işlem geçmişinin her birinin `PositionState` şemasında ve pipeline akışında varlığı, zaman damgasıyla tutarlılığı incelenmiştir.

**(3) Modül arası veri akışı izleme:** A5 BUY_CANDIDATE → A6 SAT evaluate → State Store upsert → apply_execution → freed_cash → A7 `rotation_engine.optimize` → `gate.record_signal` zinciri satır satır cebirsel olarak izlenmiştir. Her geçişte verinin tipi, kaynağı, zaman damgası ve gerçekleşme durumu (hipotetik mi, gerçekleşmiş mi) işaretlenmiştir.

**(4) Çelişki ve sapma tespiti:** A5/A6/A7 görev belgelerindeki formüller ve kurallar ile ana şartname KISIM VI ve EK-G kodu arasında çapraz kontrol yapılmıştır. Kanonik olmayan (EK-F'te tanımsız) parametreler, etiket matrisinde olmayan durumlar ve belge-spec arası formül farkları kayıt altına alınmıştır.

---

## 5. Pozisyon ve Emir Durum Ayrımı Denetimi (EK 8.3)

EK 8.3, denetim sırasında 14 pozisyon/emir durumunun birbirine karıştırılmamasını ister ve bu adların mevcut sistemde gerçekten kullanılıp kullanılmadığının kaynak veya kod kanıtıyla doğrulanmasını öngörür.

| Durum (EK 8.3) | Sistemde Karşılığı | Kanıt |
|---|---|---|
| Aday pozisyon | Yok — AL motoru BUY_CANDIDATE etiketi üretir ama "aday pozisyon" ayrı bir durum değildir; State Store'da karşılığı yok | S1/S2 |
| AL sinyali | Var — A5 BUY_CANDIDATE kararı (Bölüm 77 Adım 13) | S1 |
| Emir oluşturuldu | YOK — execution_adapter.py SPECIFIED_NOT_IMPLEMENTED; emir yaşam döngüsü takip edilmiyor | S1/S2 |
| Emir gönderildi | YOK — broker entegrasyonu yok; pipeline.py emir oluşturmaz | S1/S2 |
| Emir bekliyor | YOK — bekleyen emir (pending order) State Store'da alan değil | S2 |
| Kısmi gerçekleşme | YOK — apply_execution `actual_sell=min(sell_qty,Q)` ile tam dolum varsayar; kısmi dolum durumu yok | S2 |
| Tam gerçekleşme | Dolaylı — apply_execution `current_quantity-=actual_sell`; EXIT→CLOSED | S2 |
| Açık pozisyon | Var — `status != CLOSED` (`get_open_by_symbol`) | S2 |
| Azaltılmış pozisyon | Kısmen — status ACTIVE_TRIMMED_25/50/75; current_quantity güncellenir | S2 |
| SAT sinyali | Var — `SatDecision.recommended_action` (HOLD/WATCH/TRIM_*/EXIT) | S2 |
| Çıkış emri | YOK — emir nesnesi yok; SatDecision öneridir, emre dönüşmez | S1/S2 |
| Kısmi kapanış | YOK — TRIM adımları current_quantity azaltır ama "kısmi kapanış" ayrı durum değil | S2 |
| Tam kapanış | Var — `status=CLOSED` (apply_execution EXIT veya Q<1) | S2 |
| İptal edilen emir | YOK — emir yaşam döngüsü olmadığı için iptal durumu da yok | S1/S2 |

**Sonuç:** 14 durumdan yalnızca 6'sı sistemde gerçek karşılığa sahiptir (AL sinyali, açık pozisyon, azaltılmış pozisyon, SAT sinyali, tam gerçekleşme dolaylı, tam kapanış). 8 durumun (aday pozisyon, emir oluşturuldu, emir gönderildi, emir bekliyor, kısmi gerçekleşme, çıkış emri, kısmi kapanış, iptal edilen emir) sistemde karşılığı yoktur. Bu, sistemin karar ile icrayı birbirine karıştırdığını ve emir yaşam döngüsünün takip edilmediğini gösterir. EK 8.3'ün "A5'in AL sinyali üretmesi pozisyonun otomatik olarak açıldığı anlamına gelmez" uyarısı kod düzeyinde güvence altına alınmamıştır.

---

## 6. Sermaye ve State Store Mutabakatı (EK 8.4)

EK 8.4, aşağıdaki değerlerin zaman damgası ve kaynağıyla birlikte tutarlı olup olmadığının incelenmesini ister.

| Değer (EK 8.4) | State Store'da Var mı? | Kaynak / Notlar |
|---|---|---|
| Nakit bakiyesi | YOK | PositionState'de cash_balance alanı yok; pipeline.py freed_cash geçici değişkendir, kalıcı değil |
| Açık pozisyon miktarı | VAR | `current_quantity` (int) |
| Ortalama maliyet | VAR | `entry_price` / `avg_entry_price` |
| Gerçekleşmiş işlemler | KISMEN | `realized_pnl` (kümülatif scalar); tek tek işlem kayıtları değil, `exit_reasons_log` JSON |
| Bekleyen emirler | YOK | `pending_orders` alanı yok |
| Kısmi gerçekleşmeler | YOK | `partial_fills` alanı yok; apply_execution tam dolum varsayar |
| Bloke sermaye | YOK | `blocked_capital` alanı yok |
| Kullanılabilir sermaye | YOK | `available_capital` alanı yok; `portfolio_equity` hiçbir yerde izlenmiyor |
| Portföy piyasa değeri | YOK | `market_value` alanı yok; `unrealized_pnl_usd` Bölüm 80A.1 tablosunda tanımlı ama EK-G.2 PositionState dataclass'ta yok |
| Risk limitleri | YOK (State Store'da) | `risk_engine.py` SPECIFIED_NOT_IMPLEMENTED; VaR/ES/Kill Switch kodlanmamış |
| Sermaye tahsis kayıtları | YOK | rotation_engine dict döndürür, State Store'a/audit'e yazılmaz |
| Karar ve işlem geçmişi | KISMEN | `exit_reasons_log` (mutable JSON, upsert ile değiştirilebilir); SatDecision kalıcı değil; `audit_trail.py` yok |

**Sonuç:** 12 değerden 4'ü tam veya kısmen mevcuttur; 8'i sistemde hiç yoktur. State Store bir pozisyon deposudur, portföy/sermaye deposu değildir. Bu, EK 8.4'ün "aynı sermayenin iki pozisyona tahsis edilmesi, gerçekleşmemiş satış gelirinin nakit sayılması veya eski pozisyon verisiyle yeni emir oluşturulması" risklerini denetleme imkanını ortadan kaldırır. `rotation_engine.optimize` freed_cash alır ama bu nakdin gerçekten serbest kaldığını doğrulayan bir mutabakat adımı yoktur.

---

## 7. Bulgular

Aşağıda 23 bulgu önem ve kanıt seviyesiyle birlikte sunulmuştur. Her bulguda ilgili modül, kaynak konumu, veri/zaman damgası, olası portföy/sermaye etkisi, kanıt seviyesi, önerilen kontrol ve gerekli test belirtilmiştir.

### 7.1 Bulgu Özeti

| ID | Önem | Kanıt | Modül | Bulgu (Özet) |
|---|---|---|---|---|
| Z-01 | Yüksek | S2 | A7/Store | State Store pozisyon deposu; portföy/sermaye alanları yok |
| Z-02 | Yüksek | S2 | A6→A7 | freed_cash hipotetik fiyat×miktar; gerçekleşmişi beklemez |
| Z-03 | Yüksek | S2 | A6 | front_run_tp kilidi apply_execution'dan önce yanar |
| Z-04 | Yüksek | S2 | A6/Store | evaluate + apply_execution ayrı transaction; atomik değil |
| Z-05 | Yüksek | S2 | Store | Emir yaşam döngüsü (8 durum) takip edilmiyor; kısmi dolum yok |
| Z-06 | Yüksek | S2 | A6/audit | SatDecision kalıcı değil; exit_reasons_log mutable; İlke 9 ihlali |
| Z-07 | Yüksek | S2 | A6 | Kill Switch RESTRICTED/TRIGGERED rejim override kodda yok |
| Z-08 | Yüksek | S2 | A7/gate | PaperTradingGate bellek içi; restart'ta sinyal sayacı sıfırlanır |
| Z-09 | Orta | S2 | A7 | Sermaye tahsis kaydı kalıcı değil; 8.4 denetimi yapılamaz |
| Z-10 | Orta | S2 | A6 | Retry'da intraday_breach_count artar → spurious EXIT |
| Z-11 | Orta | S1 | A5/spec | Effective_RR_Net formülü A5 belge vs spec/kod çelişkili |
| Z-12 | Orta | S2 | pipeline | PYRAMID_CANDIDATE etiketi kanonik matriste tanımsız |
| Z-13 | Orta | S2 | A6 | WATCH stop daraltma ve status kalıcılaşmıyor |
| Z-14 | Orta | S2 | A6 | Crowding×10 katsayısı EK-F ve Bölüm 78A.4'te tanımsız |
| Z-15 | Orta | S2 | A6 | Data Sanity Guard zayıf; VALID+bozuk close → MKT EXIT |
| Z-16 | Orta | S2 | A6 | EOD modu liquidity_confidence 'INFERRED' kalıyor, spec 'UNKNOWN' |
| Z-17 | Orta | S2 | tests | Test envanteri tutarsız (4/20/24+/31); rejim eksik |
| Z-18 | Orta | S1 | A5→A6 | EXIT_COOLDOWN→AL hook var, tüketen kod (AL) yok |
| Z-19 | Orta | S1 | A7 | risk_engine/backtest_engine SPECIFIED_NOT_IMPLEMENTED |
| Z-20 | Orta | S2 | Store | realized_pnl nakit izlemez; maliyet düşülmemiş |
| Z-21 | Düşük-Orta | S1 | spec | Şartname hijyeni: 0.64 kalıntısı, eşik tekrarları |
| Z-22 | Düşük-Orta | S1 | görev | A7 'modül' mü 'ajan' mı belirsiz (A4-16) |
| Z-23 | Düşük-Orta | S1 | infra | audit_trail/pit_store SPECIFIED_NOT_IMPLEMENTED |

### 7.2 Yüksek Önemli Bulgular

#### Z-01 — State Store pozisyon deposudur; portföy/sermaye deposu değildir `[S2]`

| Alan | İçerik |
|---|---|
| İlgili modül | A7 (rotation_engine) + Portfolio State Store (Bölüm 80A, EK-G.2) |
| Kaynak / kod konumu | EK-G.2 PositionState dataclass (24 kolon); EK-G.4a `rotation_engine.optimize(freed_cash, ...)`; Bölüm 80A.1 şema tablosu |
| Veri ve zaman damgası | Şartname v6.2.1-REV-B, EK-G kod blokları; denetim tarihi 2026-12-07 |
| Portföy/sermaye etkisi | EK 8.4'te istenen 12 sermaye değerinin 8'i (nakit bakiyesi, bloke sermaye, kullanılabilir sermaye, portföy piyasa değeri, bekleyen emirler, kısmi gerçekleşmeler, sermaye tahsis kayıtları, risk limitleri) State Store'da mevcut değildir. rotation_engine freed_cash alır ama bu nakdin gerçekten serbest kaldığını, bloke olmadığını veya başka pozisyona tahsis edilmediğini doğrulayan bir mutabakat adımı yoktur. Aynı sermayenin iki pozisyona tahsis edilmesi veya gerçekleşmemiş satış gelirinin nakit sayılması riski güvence altında değildir. |
| Önerilen kontrol | PositionState şemasına portföy düzeyi alanları ekleyin (portfolio_cash, blocked_capital, available_capital, market_value, pending_orders) veya ayrı bir PortfolioLedger tablosu oluşturun. Her tahsis öncesi/sonrası nakit mutabakatı zorunlu adım olsun. |
| Gerekli test | Çift tahsis senaryosu: A sembolünde TRIM_50 → freed_cash X; aynı çevrimde B sembolünde EXIT → freed_cash Y; rotation iki adayı da X+Y toplam nakdi aşan şekilde tahsis etmeye çalışırsa REDDETmeli. |

#### Z-02 — freed_cash hipotetik fiyat ve miktarla hesaplanır; gerçekleşmişi beklemez `[S2]`

| Alan | İçerik |
|---|---|
| İlgili modül | A6 (SAT) → A7 (rotation_engine), pipeline.py |
| Kaynak / kod konumu | EK-G.4c pipeline.py `run_sat_step`: `freed_cash = sell_qty × md["close"]`; ardından `rot_engine.optimize(freed_cash, ...)` çağrılır. `apply_execution` `exec_price=md["close"]` kullanır. |
| Veri ve zaman damgası | Şartname v6.2.1-REV-B, EK-G kod blokları; denetim tarihi 2026-12-07 |
| Portföy/sermaye etkisi | SAT kararı `sell_qty × güncel kapanış`la freed_cash hesaplar ve rotation_engine'e aktarır. Ancak (a) emir hiç gönderilmez (LIVE_EXECUTION_ALLOWED=false), (b) emir gönderilse bile gerçekleşme fiyatı farklı olabilir (slippage), (c) kısmi dolum olabilir. rotation_engine bu hipotetik nakdi hemen yeni pozisyona tahsis etmeye çalışır. Gerçekte serbest kalmamış sermaye tahsis edilirse portföy nakit negatife düşebilir. |
| Önerilen kontrol | freed_cash hesabını apply_execution sonrası, gerçek exec_price ve actual_sell ile yapın. rotation_engine'i yalnızca realized_cash (mutabakatı yapılmış) üzerinden çalıştırın. Broker teyidi yoksa (PAPER/MANUAL) tahsifi "ÖNERİ" olarak işaretleyin, kesin tahsis saymayın. |
| Gerekli test | Kısmi dolum senaryosu: TRIM_50 için sell_qty=50, gerçekleşen 30. freed_cash 50×close yerine 30×fill_price olmalı; rotation 20×close kadar fazla tahsis etmemeli. |

#### Z-03 — front_run_tp_executed kilidi apply_execution'dan önce yanar `[S2]`

| Alan | İçerik |
|---|---|
| İlgili modül | A6 (sell_engine.evaluate) |
| Kaynak / kod konumu | EK-G.3 sell_engine.evaluate Adım 7: Front-Run TP tetiklenince `pos.front_run_tp_executed=True` atanır; EK-G.4c pipeline.py: `store.upsert(pos)` evaluate'dan hemen sonra, apply_execution'dan önce. |
| Veri ve zaman damgası | Şartname v6.2.1-REV-B, EK-G kod blokları; denetim tarihi 2026-12-07 |
| Portföy/sermaye etkisi | evaluate() içinde `front_run_tp_executed=True` atanır ve upsert ile kalıcı yazılır. Ardından clearing rule `sell_qty=floor(Q×0.25)=0` ise (örn. Q_current=1) action HOLD'a düşer; satış gerçekleşmez. Ancak kilit yanmıştır. Pozisyon kapanana kadar TP önü hakkı kalıcı olarak kaybolur. Aynı durum emrin gönderilmemesi veya iptal edilmesi için de geçerlidir. A4-03 bulgusu S2 ile doğrulanmıştır. |
| Önerilen kontrol | `front_run_tp_executed` kilidini yalnızca apply_execution gerçek satış yaptıktan sonra (actual_sell > 0) yazın. evaluate() içinde geçici bir "pending_front_run" işareti kullanın; apply_execution onaylayınca kalıcı kilide dönüştürün. |
| Gerekli test | Q_current=1 ile asimetrik modda Target_effective aşımı senaryosu: front_run TRIM_25 tetiklenir, `floor(1×0.25)=0` → HOLD. Kilit yanmamalı; sonraki çevrimde Q artarsa tetiklenebilmeli. |

#### Z-04 — evaluate + upsert + apply_execution ayrı transaction; atomik değil `[S2]`

| Alan | İçerik |
|---|---|
| İlgili modül | A6 (sell_engine) + Portfolio State Store |
| Kaynak / kod konumu | EK-G.4c pipeline.py: (1) `decision = evaluate(pos,...)` pos'u mutasyona uğrar; (2) `store.upsert(pos)`; (3) `apply_execution(pos,...)` tekrar mutasyon + upsert. Üç ayrı SQLite yazma. |
| Veri ve zaman damgası | Şartname v6.2.1-REV-B, EK-G kod blokları; denetim tarihi 2026-12-07 |
| Portföy/sermaye etkisi | evaluate() pos üzerinde HWM, current_stop, front_run_tp_executed, intraday_breach_count gibi alanları değiştirir; upsert bunları yazar. Sonra apply_execution current_quantity, realized_pnl, status, cooldown_until değiştirir ve tekrar upsert yazar. Ara kesinti (çökme, exception) durumunda pos'un durumu ile satış kaydı ayrışır: stop güncellenmiş ama satış yazılmamış, veya front_run kilidi yanmış ama quantity düşülmemiş. A4-09 ile uyumludur. |
| Önerilen kontrol | evaluate + apply_execution'ı tek SQLite transaction içinde çalıştırın. evaluate yan etkilerini geçici bir dict'te toplayın; apply_execution başarılı olursa tek upsert ile kalıcı yazın. Başarısızlıkta rollback. |
| Gerekli test | Kesinti senaryosu: evaluate başarılı, upsert başarılı, apply_execution öncesi process kill. Yeniden başlatmada `pos.front_run_tp_executed=True` ama current_quantity düşülmemiş; tutarsız state. |

#### Z-05 — Emir yaşam döngüsü (8 durum) takip edilmiyor; kısmi dolum yok `[S2]`

| Alan | İçerik |
|---|---|
| İlgili modül | Portfolio State Store + execution_adapter (yok) |
| Kaynak / kod konumu | EK-G.2 `STATUS_ENUM = {HOLD, WATCH, ACTIVE_TRIMMED_25/50/75, PENDING_EXIT, CLOSED}`; EK-G.2 `apply_execution`: `actual_sell = min(sell_qty, current_quantity)` — tam dolum varsayar. |
| Veri ve zaman damgası | Şartname v6.2.1-REV-B, EK-G kod blokları; denetim tarihi 2026-12-07 |
| Portföy/sermaye etkisi | EK 8.3'teki 14 durumdan 8'inin (emir oluşturuldu, gönderildi, bekliyor, kısmi gerçekleşme, çıkış emri, kısmi kapanış, iptal edilen emir, aday pozisyon) sistemde karşılığı yoktur. apply_execution `actual_sell=min(sell_qty,Q)` ile tam dolumu varsayar; kısmi dolum (örn. 50 lot istendi, 30 doldu) durumunu izlemez. Bu, freed_cash hesabının (Z-02) ve realized_pnl'nin (Z-20) gerçekçi olmamasının kök nedenidir. |
| Önerilen kontrol | State Store'ya order lifecycle alanları ekleyin (order_id, order_status, requested_qty, filled_qty, fill_price, fill_timestamp). apply_execution actual_sell yerine filled_qty kullansın. execution_adapter implement edildiğinde kısmi dolum event'lerini State Store'a yazsın. |
| Gerekli test | Kısmi dolum senaryosu: TRIM_50 sell_qty=50, broker 30 doldurur, 20 iptal. State Store filled_qty=30, order_status=PARTIALLY_FILLED olmalı; freed_cash 30×fill_price. |

#### Z-06 — SatDecision kalıcı değil; exit_reasons_log mutable; İlke 9 ihlali `[S2]`

| Alan | İçerik |
|---|---|
| İlgili modül | A6 (sell_engine) + audit_trail (yok) |
| Kaynak / kod konumu | EK-G.3 SatDecision dataclass; EK-G.4c pipeline.py yalnızca `store.upsert(pos)` ve `apply_execution` çağırır, SatDecision'ı audit'e yazmaz. EK-G.2 `exit_reasons_log` JSON array, upsert INSERT OR REPLACE ile değiştirilebilir. |
| Veri ve zaman damgası | Şartname v6.2.1-REV-B, EK-G kod blokları; denetim tarihi 2026-12-07 |
| Portföy/sermaye etkisi | evaluate() SatDecision döndürür (exit_risk_score, subscores, reason_codes, decision_hash, confidence_score). pipeline.py bu karar nesnesini hiçbir kalıcı depoya yazmaz. `exit_reasons_log` pos üzerinde mutable JSON'dur; upsert INSERT OR REPLACE ile üzerine yazılır. Bölüm 74 İlke 9 (Değişmez Audit Trail) ve Bölüm 76.12 (RBAC'li onay) ihlal edilir. audit_trail.py SPECIFIED_NOT_IMPLEMENTED olduğu için append-only karar kaydı hiç yoktur. Geçmiş kararlar geriye dönük olarak değiştirilebilir. |
| Önerilen kontrol | Her SatDecision'ı ayrı append-only audit_trail tablosuna yazın (decision_id PK, INSERT OR REPLACE yerine INSERT ONLY). exit_reasons_log'u mutable position alanından audit_trail'e taşıyın. audit_trail.py'yi implement edin. |
| Gerekli test | Audit immutability testi: Aynı pozisyon için iki SAT çevrimi. İlk kararın exit_risk_score ve reason_codes ikinci çevrimde değiştirilemez olmalı; audit_trail'den okununca ilk değer dönmeli. |

#### Z-07 — Kill Switch RESTRICTED/TRIGGERED rejim override kodda uygulanmıyor `[S2]`

| Alan | İçerik |
|---|---|
| İlgili modül | A6 (sell_engine) ↔ A7 (Kill Switch) |
| Kaynak / kod konumu | EK-G.3 `sell_engine.evaluate(pos, md, kill_switch_state, now)`: Adım 1 yalnızca LATCHED → EXIT kontrol eder. RESTRICTED/TRIGGERED için RISK_OFF/CRISIS_STRESS rejim satırı seçimi yok. Bölüm 80.4 hook tablosu ve EK-F `sat.kill_switch_regime_override` tanımlı ama kod tüketmiyor. |
| Veri ve zaman damgası | Şartname v6.2.1-REV-B, EK-G kod blokları; denetim tarihi 2026-12-07 |
| Portföy/sermaye etkisi | A6 görev belgesi (Bölüm 80.4) ve ana şartname: Kill Switch RESTRICTED → RISK_OFF satırı (M=3.5, α=0.55, trim_score=60), TRIGGERED/LATCHED → CRISIS_STRESS satırı (M=4.0, α=0.50, trim_score=55). Ancak sell_engine.evaluate kill_switch_state parametresini alır ama yalnızca LATCHED kontrol eder. RESTRICTED/TRIGGERED altında M değeri mevcut rejimin satırından gelir (örn. RISK_ON M=2.5), override uygulanmaz. HYSTERESIS_BAND=0.005 okunmaz. Bu, Kill Switch aktifken stop'ların yeterince gevşetilmemesi ve gereksiz whipsaw EXIT'ler üretmesi riskini doğurur. A4-05 ile uyumludur. |
| Önerilen kontrol | evaluate() içinde kill_switch_state'e göre rejim satırı seçimi yapın: RESTRICTED → RISK_OFF, TRIGGERED/LATCHED → CRISIS_STRESS. M, α, trim_score override tablosundan okuyun. HYSTERESIS_BAND'ı geri dönüş koşuluna uygulayın. |
| Gerekli test | RESTRICTED + market_regime=RISK_ON senaryosu: M değeri 2.5 değil 3.5 olmalı; trim_score 70 değil 60 olmalı. EXIT eşikleri sıkılaşmalı. |

#### Z-08 — PaperTradingGate bellek içi; restart'ta sinyal sayacı sıfırlanır `[S2]`

| Alan | İçerik |
|---|---|
| İlgili modül | A7 (gates.py PaperTradingGate) |
| Kaynak / kod konumu | EK-G.4b PaperTradingGate: `unique_signal_ids: set, qualities: List[float]` — sınıf attribute'ları, bellek içi. Kalıcılık metodu yok. |
| Veri ve zaman damgası | Şartname v6.2.1-REV-B, EK-G kod blokları; denetim tarihi 2026-12-07 |
| Portföy/sermaye etkisi | PaperTradingGate 6 koşuldan biri benzersiz SAT/TRIM sinyali sayısıdır (50–100, hedef 75). gate.record_signal sinyali bellekteki set'e ekler. Süreç yeniden başlatılırsa set boşalır, sinyal sayacı sıfırlanır. LIVE_EXECUTION_ALLOWED'a giden kanıt zinciri kalıcı değildir. `can_unlock_live()` restart sonrası her zaman "PAPER_SIGNAL_COUNT_INSUFFICIENT:0/75" döndürür. Bu, ya canlı geçişin hiç mümkün olmaması ya da kanıt olmadan manuel olarak açılması riskini doğurur. A4-09 ile uyumludur. |
| Önerilen kontrol | PaperTradingGate durumunu SQLite'a kalıcı yapın (unique_signal_ids, qualities, backtest_passed, audit_ok). record_signal her çağrıda upsert. can_unlock_live kalıcı veriyi okusun. |
| Gerekli test | Restart senaryosu: 80 sinyal kaydedildi, süreç kill. Yeniden başlatmada gate.unique_signal_ids 0 değil 80 olmalı; can_unlock_live önceki durumu korumalı. |

### 7.3 Orta Önemli Bulgular

#### Z-09 — Sermaye tahsis kaydı kalıcı değil `[S2]`

| Alan | İçerik |
|---|---|
| İlgili modül | A7 (rotation_engine) |
| Kaynak / kod konumu | EK-G.4a `rotation_engine.optimize` → dict döndürür `{target, reason, u_i, u_j, ...}`; EK-G.4c pipeline.py allocation'ı sonuç dict'ine koyar, State Store'a/audit'e yazmaz. |
| Veri ve zaman damgası | Şartname v6.2.1-REV-B, EK-G kod blokları; denetim tarihi 2026-12-07 |
| Portföy/sermaye etkisi | rotation_engine ROTATE_APPROVED veya PARKED_TBILL kararı döndürür. pipeline.py bunu run_sat_step dönüş değerine koyar ama hiçbir kalıcı depoya yazmaz. EK 8.4 "sermaye tahsis kayıtları" denetimi yapılamaz. Hangi nakdin hangi pozisyona/sembole, ne zaman, hangi U_i/U_j ile tahsis edildiği geriye dönük izlenemez. Churning (aşırı döndürme) tespiti yapılamaz. |
| Önerilen kontrol | Her rotation kararını ayrı bir capital_allocation_log tablosuna yazın (allocation_id, timestamp, freed_cash, target, reason, u_i, u_j, tc, delta_hurdle). Audit trail append-only. |
| Gerekli test | Churning testi: 20 iş gününde aynı pozisyon için 5'ten fazla ROTATE_APPROVED. Hurdle ve tc_util kontrolü. |

#### Z-10 — Retry'da intraday_breach_count artar → spurious EXIT `[S2]`

| Alan | İçerik |
|---|---|
| İlgili modül | A6 (sell_engine, check_intraday_collar) |
| Kaynak / kod konumu | EK-G.3 `check_intraday_collar`: breach_timestamps listesine now ekler, `count ≥ 2` → force_exit. Aynı bar iki kez evaluate çağrılırsa iki breach kaydı. |
| Veri ve zaman damgası | Şartname v6.2.1-REV-B, EK-G kod blokları; denetim tarihi 2026-12-07 |
| Portföy/sermaye etkisi | check_intraday_collar breach'i zaman damgasıyla sayar, bar kimliğiyle (bar_id veya decision_id) değil. Yinelenen evaluate çağrısı (retry, yeniden çalıştırma) aynı bar için breach_count'u 1'den 2'ye çıkarır ve EXIT üretir. Bu, idempotency ihlalidir. A4-04 ile uyumludur. Ayrıca "günlük" eşiğin girişe göre ölçülmesi (Bölüm 76.11.7.2) ayrı bir tasarım sorunudur. |
| Önerilen kontrol | Breach sayacını bar kimliğine (örn. date + symbol) göre idempotent yapın. Aynı bar için evaluate tekrar çağrılırsa breach'i tekrar saymasın. decision_id bazlı idempotency anahtarı kullanın. |
| Gerekli test | Retry senaryosu: Aynı bar için run_sat_step iki kez. İkinci çağrı breach_count'u artırmamalı, state'i değiştirmemeli. |

#### Z-11 — Effective_RR_Net formülü A5 belge vs spec/kod çelişkili `[S1]`

| Alan | İçerik |
|---|---|
| İlgili modül | A5 (görev belgesi) ↔ ana şartname + EK-G.3 kod |
| Kaynak / kod konumu | A5 görev belgesi Bölüm 4.4: `Effective_RR_Net = (Target_effective − Entry + TP_offset)/(Entry − Stop_active)`. Ana şartname Bölüm 79.2 + EK-G.3 `compute_effective_rr_net`: `(target_blended − Entry − c_round_trip)/((Entry − Stop_active) + c_round_trip)`. |
| Veri ve zaman damgası | Şartname v6.2.1-REV-B; denetim tarihi 2026-12-07 |
| Portföy/sermaye etkisi | A5 belgesinin formülünde c_round_trip (komisyon+slippage) yoktur ve +TP_offset paydadaki iptal nedeniyle Target_raw−Entry'e sadeleşir. Kanonik şartname ve EK-G.3 kodu ise c_round_trip'i hem paydaya hem paya dahil eder (target_blended = f_front×target_eff + (1−f_front)×target_raw). İki formül farklı Effective_RR_Net değerleri üretir. A5 belgesini kullanan bir uygulama, maliyetleri göz ardı ederek 1.5 eşiğini yanlış geçebilir. A4-01'in başarısız testiyle bağlantılıdır. |
| Önerilen kontrol | A5 görev belgesi Bölüm 4.4 formülünü kanonik şartname (Bölüm 79.2) ile birebir uyumlu hale getirin. c_round_trip dahil, target_blended kullanın. Görev belgeleri ile ana şartname arası formül senkronizasyonu süreci kurun. |
| Gerekli test | Regresyon testi: Aynı girdilerle A5 belge formülü ve EK-G.3 formülü. Maliyet>0 iken sonuçlar farklı olmalı; kanonik olan c_round_trip içeren. |

#### Z-12 — PYRAMID_CANDIDATE etiketi kanonik matriste tanımsız `[S2]`

| Alan | İçerik |
|---|---|
| İlgili modül | pipeline.py PortfolioCoordinator |
| Kaynak / kod konumu | EK-G.4c `PortfolioCoordinator.resolve_action`: `sat.action==HOLD AND al==BUY_CANDIDATE AND current_weight<max_weight` → PYRAMID_CANDIDATE. Bölüm 77 etiket matrisi: BUY_CANDIDATE/HOLD/REDUCE_REVIEW/BUY_CANDIDATE(PULLBACK)/WAIT. |
| Veri ve zaman damgası | Şartname v6.2.1-REV-B, EK-G kod blokları; denetim tarihi 2026-12-07 |
| Portföy/sermaye etkisi | PortfolioCoordinator, AL sinyali + SAT HOLD + ağırlık limiti altında iken PYRAMID_CANDIDATE üretir. Bu etiket Bölüm 77 karar etiket matrisinde yoktur; yalnızca EK-G.4c kodunda geçer. Kanonik şartname bu durumun nasıl işleneceğini tanımlamaz. Piramit (mevcut pozisyona ekleme) davranışı için AL motoru Adım 13'te BUY_CANDIDATE(PULLBACK) etiketi tanımlıdır (%50 kısıtlı), ancak PYRAMID_CANDIDATE ayrı bir etikettir ve kısıt kuralları belirsizdir. A4-11 ile uyumludur. |
| Önerilen kontrol | PYRAMID_CANDIDATE'i ya Bölüm 77 etiket matrisine kanonik olarak ekleyin (ağırlık limiti, kısıt kuralları ile) ya da resolve_action BUY_CANDIDATE(PULLBACK) üretsin. Şartnamede tanımsız etiket kodda kullanmayın. |
| Gerekli test | Etiket tutarlılık testi: Tüm PipelineCoordinator çıktı etiketleri Bölüm 77 matrisinde olmalı. |

#### Z-13 — WATCH stop daraltma ve status kalıcılaşmıyor `[S2]`

| Alan | İçerik |
|---|---|
| İlgili modül | A6 (sell_engine.evaluate) |
| Kaynak / kod konumu | EK-G.3 evaluate: action=WATCH döndürür. `pos.current_stop` daraltılmaz (M×0.80 uygulanmaz). `pos.status` HOLD kalır (WATCH'a güncellenmez). |
| Veri ve zaman damgası | Şartname v6.2.1-REV-B, EK-G kod blokları; denetim tarihi 2026-12-07 |
| Portföy/sermaye etkisi | A6 görev belgesi (Bölüm 76.11.2) ve ana şartname: WATCH → "stop M çarpanı %20 daraltılarak sıkılaştırılır". Ancak evaluate() action=WATCH döndürür ama pos.current_stop'u M×0.80 ile daraltmaz ve pos.status'ü WATCH'a güncellemez. WATCH kararının pozisyon üzerinde hiçbir kalıcı etkisi yoktur; sonraki çevrimde pozisyon tekrar HOLD olarak değerlendirilir. Bu, WATCH'un bir uyarı etiketi olarak kalmasına ve stop sıkılaştırmanın hiç uygulanmamasına yol açar. A4-05 ile uyumludur. |
| Önerilen kontrol | WATCH kararında `pos.current_stop = max(pos.current_stop, chand_stop×0.80)` uygulayın (monotonluk korunsun). `pos.status='WATCH'` güncelleyin ve upsert ile yazın. WATCH→HOLD geçişinde stop gevsetmeyin (zaten max ile korunur). |
| Gerekli test | WATCH senaryosu: Exit_Risk_Score=55 → WATCH. pos.current_stop bir sonraki çevrimde %20 daraltılmış olmalı; status WATCH olmalı. |

#### Z-14 — Crowding×10 katsayısı EK-F ve Bölüm 78A.4'te tanımsız `[S2]`

| Alan | İçerik |
|---|---|
| İlgili modül | A6 (sell_engine compute_volume_inst_score) |
| Kaynak / kod konumu | EK-G.3 `compute_volume_inst_score`: `score + clip(crowding, 0, 1) × 10`. EK-F thresholds.yaml `sat.volume_inst` bloğu ve Bölüm 78A.4 metni bu ×10 çarpanını tanımlamaz. |
| Veri ve zaman damgası | Şartname v6.2.1-REV-B, EK-G kod blokları; denetim tarihi 2026-12-07 |
| Portföy/sermaye etkisi | compute_volume_inst_score crowding_score'u ×10 ile S_Volume skoruna ekler. Bu çarpan thresholds.yaml'de (EK-F) ve Bölüm 78A.4'te tanımlı değildir; koda gömülü magic number'dır. Bölüm 83 İlke 2 (tek aktif değer) ve İlke 4 ihlali riski. Ayrıca Bölüm 78A.8 "Crowding_Score tek başına EXIT üretemez" kuralı ile çelişki: ×10 katkısı yüksek crowding'de S_Volume'ü ve dolayısıyla Exit_Risk_Score'u anlamlı şekilde yükseltebilir. A4-01 ve Qwen bulgusu ile uyumludur. |
| Önerilen kontrol | ×10 çarpanını thresholds.yaml `sat.volume_inst.crowding_contribution_multiplier` olarak tanımlayın. Bölüm 78A.4'te açıklayın. Veya crowding katkısını kaldırın (Bölüm 78A.8'e uygun). |
| Gerekli test | Crowding sensitivite testi: crowding_score=0.0 vs 0.9, diğer alt skorlar sabit. Exit_Risk_Score farkı ≤10 puan olmalı (tek başına EXIT eşiğini aşmamalı). |

#### Z-15 — Data Sanity Guard zayıf; VALID+bozuk close → MKT EXIT `[S2]`

| Alan | İçerik |
|---|---|
| İlgili modül | A6 (sell_engine.evaluate Data Sanity Guard) |
| Kaynak / kod konumu | EK-G.3 evaluate Adım 1: `quality_status != VALID` veya `close/high/atr None/NaN/≤0` → HOLD. `md['available_at']` PIT kontrolü md düzeyinde yok (yalnızca pit_guard serileri filtreler). |
| Veri ve zaman damgası | Şartname v6.2.1-REV-B, EK-G kod blokları; denetim tarihi 2026-12-07 |
| Portföy/sermaye etkisi | Data Sanity Guard quality_status ve pozitiflik kontrol eder ama (a) VALID etiketli ama bozuk close (örn. 100→50) HARD_STOP_BREACHED → MKT EXIT üretir, (b) `md['available_at'] > decision_time` (gelecek tarihli veri) md düzeyinde kontrol edilmez. pit_guard.py yalnızca wick/spread serilerini filtreler, tüm md'yi değil. Bozuk tick veya gelecek veri gereksiz EXIT'e yol açabilir. A4-07 ile uyumludur. |
| Önerilen kontrol | Data Sanity Guard'a jump/anomaly kontrolü ekleyin (günlük close değişimi > Xσ → HOLD+uyarı). `md['available_at'] ≤ decision_time` kontrolünü evaluate girişinde tüm md için yapın (sadece seriler değil). |
| Gerekli test | Bozuk veri senaryosu: quality_status=VALID, close önceki bardan %50 düşük. EXIT yerine HOLD+SAT_DATA_WARNING. Gelecek tarihli md: available_at > now → HOLD. |

#### Z-16 — EOD modu liquidity_confidence 'INFERRED' kalıyor, spec 'UNKNOWN' `[S2]`

| Alan | İçerik |
|---|---|
| İlgili modül | A6 (sell_engine.evaluate) |
| Kaynak / kod konumu | EK-G.3 evaluate: `data_mode='EOD'` ve `intraday_data_available=False` iken wick/spread None olsa bile `liquidity_confidence_level` varsayılan 'INFERRED'. Bölüm 79B.4 tablo: EOD(gün içi yok) → 'UNKNOWN'. |
| Veri ve zaman damgası | Şartname v6.2.1-REV-B, EK-G kod blokları; denetim tarihi 2026-12-07 |
| Portföy/sermaye etkisi | EOD modunda gün içi veri yoksa wick_pct ve spread_pct None olur. Şartname (Bölüm 79B.4) bu durumda `liquidity_confidence_level='UNKNOWN'` gerektirir. Kodda ise varsayılan 'INFERRED' kalır. Bu, audit alanının gerçeği yansitmamasına ve düşük güvenlikli veriyle yüksek güvenliymiş gibi işlem yapılmasına yol açar. A4-06 ve Qwen bulgusu ile uyumludur. |
| Önerilen kontrol | evaluate() içinde data_mode ve intraday_data_available'a göre liquidity_confidence_level'i dinamik ata: EOD+intraday yok → 'UNKNOWN'; aksi → 'INFERRED'. |
| Gerekli test | EOD_NO_INTRADAY senaryosu: liquidity_confidence_level 'UNKNOWN' olmalı; stop_buffer yalnız ATR bileşeni. |

#### Z-17 — Test envanteri tutarsız; rejim kapsama eksik `[S2]`

| Alan | İçerik |
|---|---|
| İlgili modül | tests/test_sat_v621.py + şartname |
| Kaynak / kod konumu | A7 belge Bölüm 85.1: 4 test; A6 belge Bölüm 81A.2: 20 test; EK-G başlığı: "24+"; fiilen 31 (A4) / ~28 (Explore özeti). BASE_CFG fixture yalnızca RISK_ON ve RISK_OFF içerir. |
| Veri ve zaman damgası | Şartname v6.2.1-REV-B; denetim tarihi 2026-12-07 |
| Portföy/sermaye etkisi | Test sayısı farklı yerlerde farklı verilmiştir (4, 20, 24+, 31). BASE_CFG fixture yalnızca RISK_ON ve RISK_OFF rejimlerini içerir; TRANSITION, HIGH_VOLATILITY, CRISIS_STRESS rejimleri için test çalıştırma KeyError verir. Bölüm 82 test kapsamı eşikleri (sell_engine ≥%90, State Store %100, rotation ≥%80) ölçülemez. A4-12 ile uyumludur. |
| Önerilen kontrol | Test sayısını tek bir kanonik yerde tanımlayın (Bölüm 81A.2 ve 85.1 senkron). BASE_CFG'ye tüm 6 rejimi ekleyin. TRANSITION/HIGH_VOLATILITY/CRISIS_STRESS için parametrize testler yazın. |
| Gerekli test | Rejim parametrize testi: Her test 6 rejimde de koşmalı; CRISIS_STRESS'te M=4.0, trim_score=55 doğrulanmalı. |

#### Z-18 — EXIT_COOLDOWN → AL hook var, tüketen kod (AL) yok `[S1]`

| Alan | İçerik |
|---|---|
| İlgili modül | A5 (AL motoru) ↔ A6 (State Store) |
| Kaynak / kod konumu | EK-G.2 `is_symbol_in_cooldown(symbol, now)`: açık veya son kapanmış pozisyonda cooldown var mı. A5 görev belgesi Adım 1: `now < cooldown_until` → WAIT(SAT_COOLDOWN_LOCK). Ancak scoring_engine.py (AL motoru) SPECIFIED_NOT_IMPLEMENTED. |
| Veri ve zaman damgası | Şartname v6.2.1-REV-B; denetim tarihi 2026-12-07 |
| Portföy/sermaye etkisi | EXIT_COOLDOWN_DAYS=10 kuralı: EXIT sonrası AL motoru aynı sembolde yeni alım üretmemeli. is_symbol_in_cooldown metodu State Store'da var ve pipeline.py kullanıyor. Ancak AL motorunun kendisi (scoring_engine.py) henüz kodlanmamış. Hook var ama çağıran kod yok. EXIT cooldown kuralının gerçekten uygulandığı doğrulanamaz. |
| Önerilen kontrol | AL motoru implement edildiğinde Adım 1'de is_symbol_in_cooldown çağrısı zorunlu olsun. İntegrasyon testi: EXIT → 10 iş günü boyunca aynı sembolde BUY_CANDIDATE üretilmemeli. |
| Gerekli test | Cooldown testi: Symbol X EXIT, cooldown_until=now+10 iş günü. 5. günde AL motoru WAIT(SAT_COOLDOWN_LOCK) üretmeli; 11. günde serbest. |

#### Z-19 — risk_engine/backtest_engine SPECIFIED_NOT_IMPLEMENTED `[S1]`

| Alan | İçerik |
|---|---|
| İlgili modül | A7 (Kill Switch, VaR/ES, Backtest) |
| Kaynak / kod konumu | Bölüm 82 modül 3 (risk_engine.py) ve modül 5 (backtest_engine.py): her ikisi SPECIFIED_NOT_IMPLEMENTED. A7 görev belgesi Bölüm 0 bunu teyit eder. |
| Veri ve zaman damgası | Şartname v6.2.1-REV-B; denetim tarihi 2026-12-07 |
| Portföy/sermaye etkisi | A7'nin sorumluluk alanındaki iki ana modül (Kill Switch durum makinesi ve VaR/ES risk motoru + Walk-Forward backtest engine) henüz kodlanmamıştır. Bu, EK 8.4 "risk limitleri" ve "portföy piyasa değeri" denetiminin yapılamamasının (Z-01) ve Kill Switch override eksikliğinin (Z-07) kök nedenidir. Ayrıca PaperTradingGate'in backtest_passed koşulu doğrulanamaz (backtest engine yok). |
| Önerilen kontrol | risk_engine.py ve backtest_engine.py'yi önceliklendirin. risk_engine: Kill Switch 5 durum + Tarihsel VaR/ES. backtest_engine: Walk-forward 9IS/3OOS + gap cezalı dolum + FDR permutation. |
| Gerekli test | Implementasyon sonrası: Kill Switch 5 durum geçiş testi; VaR_95 > %2.5 → RESTRICTED; Walk-forward 12 ay OOS. |

#### Z-20 — realized_pnl nakit izlemez; maliyet düşülmemiş `[S2]`

| Alan | İçerik |
|---|---|
| İlgili modül | Portfolio State Store (apply_execution) |
| Kaynak / kod konumu | EK-G.2 `apply_execution`: `realized_pnl += (exec_price − entry_price) × actual_sell`. Komisyon/slippage (c_norm) realized_pnl'den düşülmez. `freed_cash = sell_qty × close` (brüt). |
| Veri ve zaman damgası | Şartname v6.2.1-REV-B, EK-G kod blokları; denetim tarihi 2026-12-07 |
| Portföy/sermaye etkisi | apply_execution realized_pnl'i `(exec_price − entry) × actual_sell` olarak günceller ama c_norm (komisyon+slippage) düşmez. Bu, realized_pnl'in gerçek net PnL değil brüt PnL olması demektir. freed_cash = sell_qty × close de brüttür; satış maliyeti düşülmemiştir. Nakit mutabakatı (gerçek nakit = giriş nakdi + realized_cash − maliyetler) yapılamaz. Ayrıca cost_basis_usd alanı PositionState dataclass'ta yok (Bölüm 80A.1 tablosunda var ama EK-G.2 kodda yok). |
| Önerilen kontrol | apply_execution `realized_pnl -= actual_sell × c_norm` ekleyin. `freed_cash = actual_sell × exec_price − actual_sell × c_norm` yapın. cost_basis_usd alanını PositionState'e ekleyin. |
| Gerekli test | Maliyet testi: EXIT 100 lot @ 50, entry 40, c_norm=0.02. realized_pnl = (50−40)×100 − 100×0.02 = 998 (1000 değil). |

### 7.4 Düşük-Orta Önemli Bulgular

#### Z-21 — Şartname hijyeni: kalıntı değerler ve eşik tekrarları `[S1]`

| Alan | İçerik |
|---|---|
| İlgili modül | Ana şartname + EK-F |
| Kaynak / kod konumu | 0.64 kalıntısı 4 yerde; EK-F'te TRIM_75_THRESHOLD ve EXIT_THRESHOLD ikisi de 92; REV-B ile kaldırılan R_MAX_BREAKEVEN_THRESHOLD referansları. |
| Veri ve zaman damgası | Şartname v6.2.1-REV-B; denetim tarihi 2026-12-07 |
| Portföy/sermaye etkisi | Şartnamede tarihsel kalıntılar (0.64), eşik tekrarları (TRIM_75_THRESHOLD=EXIT_THRESHOLD=92) ve superseded referanslar mevcuttur. Bölüm 83 İlke 2 (tek aktif değer) ve İlke 4 ihlali riski. A4-13 ve Qwen P2 listesi ile uyumludur. |
| Önerilen kontrol | Kalıntı değerleri temizleyin. Aynı anlama gelen eşikleri tekilleştirin. Superseded referansları arşivleyin. |
| Gerekli test | Tek aktif değer denetimi: EK-F'te her mantıksal parametre tek bir yerde tanımlı olmalı. |

#### Z-22 — A7 'modül' mü 'ajan' mı belirsiz `[S1]`

| Alan | İçerik |
|---|---|
| İlgili modül | Görev tanımları |
| Kaynak / kod konumu | ZAI_PROMPT.md EK 8.2: "A7: Sermaye rotasyonu... Bunlar yazılım modülleridir; sen yardımcı denetçisin." A4 EK ve mesaj metni A7'yi ajan olarak kullanır. |
| Veri ve zaman damgası | Şartname v6.2.1-REV-B; denetim tarihi 2026-12-07 |
| Portföy/sermaye etkisi | A7 hem yazılım modülü (rotation_engine, gates, pipeline, risk_engine) hem de ajan rolü olarak kullanılmaktadır. Görev sahipliği ve sorumluluk sınırı belirsizdir. A4-16 ile uyumludur. |
| Önerilen kontrol | A7'yi tek bir tanımla sabitleyin: ya "A7 modül kümesi" (yazılım) ya "A7 ajanı" (denetim sorumlusu). Görev belgelerinde tutarlı kullanın. |
| Gerekli test | Terminoloji tutarlılık denetimi: Tüm belgelerde A7 aynı anlama geliyor olmalı. |

#### Z-23 — audit_trail/pit_store SPECIFIED_NOT_IMPLEMENTED `[S1]`

| Alan | İçerik |
|---|---|
| İlgili modül | Altyapı modülleri |
| Kaynak / kod konumu | Bölüm 82 modül 1 (audit_trail.py) ve modül 2 (pit_store.py): her ikisi SPECIFIED_NOT_IMPLEMENTED. |
| Veri ve zaman damgası | Şartname v6.2.1-REV-B; denetim tarihi 2026-12-07 |
| Portföy/sermaye etkisi | Audit trail (Bölüm 74 İlke 9 append-only) ve PIT veri deposu (Bölüm 76.9) altyapı modülleri henüz kodlanmamış. pit_guard.py var (filter_pit_records) ama veri deposu yok; backtest PIT doğrulaması altyapısı eksik. Bu, Z-06'nın (SatDecision kalıcı değil) ve Z-15'in (md düzeyi PIT kontrolü yok) kök nedenidir. |
| Önerilen kontrol | audit_trail.py ve pit_store.py'yi önceliklendirin. audit_trail: append-only JSON/SQL, decision_id PK. pit_store: SQLite/MSSQL, available_at indeksi. |
| Gerekli test | Implementasyon sonrası: PIT ihlali testi (available_at > decision_time → Veri kullanılamaz). |

---

## 8. Eksiklikler ve Belirsizlikler

Bu denetim sırasında aşağıdaki eksiklikler ve belirsizlikler tespit edilmiştir. Bunlar, bulguların kanıt seviyesini S3/S4 yerine S1/S2 ile sınırlamıştır:

- **S3 (çalıştırılabilir test) yapılamadı:** Bu oturumda Python/pytest yürütme ortamında EK-G kod blokları çalıştırılmamıştır. A4 raporu kodu geçici kopyada çalıştırabildiğini belirtmiştir; ben aynı yaklaşımı benimsemedim çünkü kod blokları prototip niteliğinde ve gerçek depodan ayrılmış durumdadır. Çalıştırma, prototip davranışını doğrular, gerçek sistem davranışını değil. Bu nedenle A4'ün S3 bulgularını (A4-01 başarısız test, A4-04 retry, A4-05 Kill Switch) S2 düzeyinde bağımsız olarak doğruladım; A4'ün S3 iddialarını körü körüne kabul etmedim.

- **S4 (canlı veri) yapılamadı:** Gerçek portföy verisi, OHLCV verisi veya çalışan sistem erişimi yoktur. Hisse bazlı Stop/TP/Q_final hesaplaması yapılmamıştır. Gönderilen 4 görev belgesi dışında ek veri sağlanmamıştır.

- **AL motoru (scoring_engine.py) SPECIFIED_NOT_IMPLEMENTED:** A5'in 14 adımlı karar akışı kodlanmamıştır. Bu, A5→A6 veri akışını (BUY_CANDIDATE → State Store create_position) doğrulamayı engellemiştir. Z-18 (EXIT_COOLDOWN hook) bu eksiklikten kaynaklanmaktadır.

- **risk_engine.py ve backtest_engine.py SPECIFIED_NOT_IMPLEMENTED:** Kill Switch durum makinesi ve VaR/ES motoru kodlanmamıştır. Bu, Z-07 (Kill Switch override) ve Z-19'un (risk/backtest eksik) doğrudan nedenidir. Kill Switch davranışı yalnızca belge düzeyinde (Bölüm 80) denetlenebilmiştir.

- **audit_trail.py ve pit_store.py SPECIFIED_NOT_IMPLEMENTED:** Karar audit kaydı ve PIT veri deposu altyapısı yoktur. Bu, Z-06 (SatDecision kalıcı değil) ve Z-23'ün kök nedenidir.

- **Gerçek portföy durumu örneği yok:** Portfolio State Store'da gerçek pozisyon verisi, realized_pnl geçmişi veya cooldown kayıtları sağlanmamıştır. Sermaye mutabakatı (Z-01) hipotetik senaryolarla değerlendirilmiştir.

- **EK-G kod blokları gerçek depo değildir:** Şartname statüsü SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED'tir. EK-G'deki kod, bağımsız CI/pytest ve PIT walk-forward ablation onaylanana kadar prototip olarak değerştirilmelidir. S2 bulguları bu prototip kod üzerinedir; gerçek depoda farklılık olabilir.

---

## 9. Çelişkiler

Denetim sırasında aşağıdaki çelişkiler ve belirsizlikler tespit edilmiştir:

| Çelişki | Taraf 1 | Taraf 2 | Çözüm/Durum |
|---|---|---|---|
| Effective_RR_Net formülü (Z-11) | A5 belge Bölüm 4.4: c_round_trip yok, +TP_offset | Şartname Bölüm 79.2 + EK-G.3: c_round_trip pay ve paydaya dahil | Kanonik: spec/kod. A5 belge güncellenmeli |
| A4 S3 çalıştırma | A4 kodu geçici kopyada çalıştırdığını iddia ediyor | Bu oturumda S3 yapılmadı (prototip kod) | A4 S3 iddiaları S2 ile bağımsız doğrulandı |
| Kill Switch override (Z-07) | A6 belge + şartname Bölüm 80.4: RESTRICTED→RISK_OFF, TRIGGERED→CRISIS_STRESS | EK-G.3 kod: yalnızca LATCHED kontrol, override yok | Kod hatası; spec doğru |
| Test sayısı (Z-17) | A7 belge 85.1: 4 test; A6 belge 81A.2: 20 test | EK-G başlığı: 24+; fiilen 31 (A4) | Tutarsız; tek kanonik yer gerek |
| liquidity_confidence EOD (Z-16) | Şartname Bölüm 79B.4: EOD+intraday yok → UNKNOWN | EK-G.3 kod: varsayılan INFERRED kalır | Kod hatası; spec doğru |
| WATCH stop daraltma (Z-13) | A6 belge Bölüm 76.11.2: M çarpanı %20 daralt | EK-G.3 kod: WATCH action döner, stop/status değişmez | Kod hatası; spec doğru |
| PYRAMID_CANDIDATE (Z-12) | EK-G.4c kod: etiket üretir | Bölüm 77 etiket matrisi: tanımsız | Kod spec'i aşıyor; kanonikleştir veya kaldır |
| A7 kimlik (Z-22) | ZAI EK 8.2: "yazılım modülü" | Mesaj metni ve A4 EK: ajan olarak | Terminoloji belirsiz |

---

## 10. Kanıt Seviyesi Özeti

Her bulgunun kanıt seviyesi aşağıda özetlenmiştir. Kanıt seviyeleri dürüst şekilde sunulmuştur; hiçbir S1/S2 bulgusu S3/S4 gibi gösterilmemiştir.

| Kanıt Seviyesi | Bulgu Sayısı | Bulgular |
|---|---|---|
| S1 (Doküman) | 6 | Z-11, Z-18, Z-19, Z-21, Z-22, Z-23 |
| S2 (Statik Kod) | 17 | Z-01–Z-10, Z-12–Z-17, Z-20 |
| S3 (Çalıştırılabilir) | 0 | Bu oturumda yapılmadı (prototip kod, gerçek depo değil) |
| S4 (Canlı Veri) | 0 | Gerçek portföy/OHLCV verisi sağlanmadı |

**Not:** A4 raporundaki bazı S3 bulguları (A4-01 başarısız test, A4-03 front-run kilit, A4-04 retry, A4-05 Kill Switch override, A4-09 atomiklik, A4-11 PYRAMID_CANDIDATE) bu raporda S2 düzeyinde bağımsız olarak doğrulanmıştır. A4'ün S3 çalıştırması prototip kod üzerinde olduğu için, bu bulguların gerçek depoda geçerliliği ayrı bir doğrulama gerektirir.

---

## 11. Önerilen Test Senaryoları

Aşağıdaki test senaryoları, bulguların doğrulanması ve düzeltmelerin kabulü için önerilmektedir. Gerçek kod üzerinde (IMPLEMENTED_TESTED statüsüne geçişte) çalıştırılmalıdır.

| Senaryo | İlgili Bulgu | Beklenen Sonuç |
|---|---|---|
| Çift tahsis: A TRIM_50 + B EXIT aynı çevrim, toplam freed_cash > nakit | Z-01, Z-02 | rotation_engine toplam nakdi aşan tahsili REDDETmeli; mutabakat hatası audit |
| Kısmi dolum: TRIM_50 sell_qty=50, broker 30 doldur | Z-02, Z-05 | State Store filled_qty=30; freed_cash 30×fill_price; 20×close tahsis edilmemeli |
| front_run + clearing HOLD: Q=1, asimetrik, Target aşımı | Z-03 | front_run_tp_executed yanmamalı; satış gerçekleşmeyince kilit korunsun |
| Kesinti: evaluate sonrası, apply_execution öncesi process kill | Z-04 | Yeniden başlatmada pos tutarlı; front_run kilidi ve quantity uyumlu |
| Aynı bar retry: run_sat_step iki kez | Z-10 | İkinci çağrı breach_count artırmaz, state değiştirmez (idempotent) |
| RESTRICTED + RISK_ON rejim | Z-07 | M=3.5 (RISK_OFF satırı), trim_score=60, α=0.55 |
| PaperTradingGate restart: 80 sinyal → kill → restart | Z-08 | Sinyal sayacı 0 değil 80; can_unlock_live önceki durumu korur |
| EXIT → 5. gün AL motoru (cooldown içinde) | Z-18 | AL motoru WAIT(SAT_COOLDOWN_LOCK); 11. günde serbest |
| WATCH karar sonrası stop | Z-13 | pos.current_stop %20 daraltılmış; status=WATCH; sonraki çevrimde gevşememiş |
| EOD_NO_INTRADAY modu | Z-16 | liquidity_confidence_level='UNKNOWN'; stop_buffer yalnız ATR |
| Bozuk close: VALID etiket, close %50 düşük | Z-15 | HOLD+SAT_DATA_WARNING; EXIT değil; md available_at>PIT kontrol |
| Crowding 0.0 vs 0.9, diğer alt skorlar sabit | Z-14 | Exit_Risk_Score farkı ≤10; tek başına EXIT eşiğini aşmaz |

---

## 12. Sonuç ve Devir Notları

ARFEZ AI v6.2.1'in A5–A7 modül ilişkisi ve State Store denetimi, şartname düzeyinde (S1) ve prototip kod düzeyinde (S2) yapılmıştır. Şartname, AL/SAT taraflar ayrılığı, stop monotonluğu, çift cezalandırma yasağı, PIT zorunluluğu ve asimetrik TP/SL üçlü koşulu açısından kurumsal düzeyde tutarlı bir çerçeve sunmaktadır. Ancak, EK-G prototip kod ile şartname arasında kritik uygulama boşlukları ve State Store'un portföy/sermaye mutabakatını desteklememesi, canlıya geçiş öncesi en yüksek riskli alanları oluşturmaktadır.

Sistem şu anki haliyle IMPLEMENTED_TESTED statüsüne (Bölüm 85.5) uygun değildir: (i) 7 altyapı modülü (audit_trail, pit_store, risk_engine, scoring_engine, backtest_engine, forecast_engine, execution_adapter) SPECIFIED_NOT_IMPLEMENTED; (ii) State Store portföy/sermaye alanları eksik (Z-01); (iii) Kill Switch override ve WATCH stop daraltma kodda uygulanmamış (Z-07, Z-13); (iv) emir yaşam döngüsü takip edilmiyor (Z-05); (v) karar audit'i kalıcı değil (Z-06). Canlıya geçiş (LIVE_EXECUTION_ALLOWED) bu boşluklar kapatılana kadar açılmamalıdır.

### 12.1 A0 (Orkestratör/Risk Komitesi) İçin

En yüksek riskli üçlü: Z-01 (sermaye mutabakat altyapısı yok), Z-02 (hipotetik freed_cash), Z-07 (Kill Switch override yok). Üçü de A0'ın doğrudan karar ve gözetim alanına girer. A0, canlıya geçiş öncesi bu üç bulgunun kapatılmasını zorunlu koşul yapmalıdır. Z-08 (gate bellek içi) ve Z-09 (tahsis kaydı yok) da PaperTradingGate güvenilirliğini doğrudan etkilediği için A0 önceliklendirmelidir.

### 12.2 A5 (AL Motoru) İçin

Z-11: A5 görev belgesi Bölüm 4.4 Effective_RR_Net formülünü kanonik şartname (Bölüm 79.2) ile senkronize edin. Z-18: AL motoru implement edildiğinde Adım 1'de `is_symbol_in_cooldown` çağrısı zorunlu olsun; EXIT_COOLDOWN_DAYS=10 kuralı entegrasyon testi ile doğrulansın. Ayrıca AL motoru BUY_CANDIDATE ürettiğinde State Store'a create_position yazısının (HOLD status, initial_stop, HWM=entry) nasıl gerçekleşeceği henüz kodda yok (pipeline.py yalnızca SAT çevrimini orkestre eder, AL create_position yok).

### 12.3 A6 (SAT Motoru) İçin

Öncelikli: Z-03 (front-run kilit timing — apply_execution sonrası yaz), Z-04 (tek transaction atomiklik), Z-06 (SatDecision append-only audit), Z-07 (Kill Switch rejim override), Z-10 (retry idempotency). İkincil: Z-13 (WATCH stop daraltma ve status), Z-14 (crowding×10 kanonikleştir), Z-15 (Data Sanity Guard jump/PIT kontrolü), Z-16 (EOD UNKNOWN etiketi), Z-20 (realized_pnl maliyet düş). Tüm düzeltmeler EK-G.3 sell_engine.py ve EK-G.2 portfolio_state_store.py üzerinde yapılmalıdır.

### 12.4 A7 (Sermaye Rotasyonu/Backtest/Kill Switch) İçin

Z-01: State Store'a portföy düzeyi alanları ekleyin veya ayrı PortfolioLedger kurun. Z-02: freed_cash'i apply_execution sonrası realized_cash ile hesaplayın. Z-08: PaperTradingGate'i kalıcı yapın (SQLite). Z-09: capital_allocation_log tablosu kurun. Z-19: risk_engine.py (Kill Switch + VaR/ES) ve backtest_engine.py'yi önceliklendirin — A7'nin kendi sorumluluk alanındaki iki ana modül henüz kodlanmamış. Kill Switch 5 durum makinesi (Bölüm 80) ve Walk-Forward (Bölüm 81) kodlanmadan PaperTradingGate'in backtest_passed koşulu doğrulanamaz.

### 12.5 Şartname Sahibi İçin

Z-11 (A5 belge formülü spec ile senkron), Z-12 (PYRAMID_CANDIDATE etiket matrise ekle veya kaldır), Z-14 (crowding×10 EK-F'e taşı), Z-17 (test sayısı tek kanonik yer), Z-21 (kalıntı değerler ve eşik tekrarları temizle), Z-22 (A7 terminoloji sabitle). Bölüm 83 İlke 2 (tek aktif değer) ve İlke 4 ihlalleri giderilmelidir.

### 12.6 A4 (Claude Mimari Denetim) İçin

Bu rapordaki portföy/state bulgularının bir kısmı mimari/entegrasyon kökenlidir ve A4'ün genel mimari denetim alanına yönlendirilir: Z-04 (atomik transaction — mimari sorumluluk), Z-05 (emir yaşam döngüsü — execution_adapter mimarisi), Z-06 (audit_trail mimarisi), Z-08 (gate kalıcılık — mimari karar), Z-19 (risk_engine/backtest_engine mimarisi). A4'ün S3 çalıştırma yaklaşımını benimsemedim; bunun nedeni (prototip kod, gerçek depo değil) Eksiklikler bölümünde açıklanmıştır. A4'ün bulgularıyla uyumlu ve çelişkili noktalar Çelişkiler bölümünde listelenmiştir.

---

*Rapor Sonu — Z.ai Bağımsız Denetim ve Finansal Analiz Ajanı, 7 Aralık 2026. Bu rapor A0 tarafından değerlendirilmek üzere hazırlanmıştır; nihai karar A0'ındır. Şartname, kod veya veritabanı değiştirilmemiştir.*
