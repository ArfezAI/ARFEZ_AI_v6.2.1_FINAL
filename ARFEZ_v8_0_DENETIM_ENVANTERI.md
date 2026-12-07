# ARFEZ AI v6.2.1 — KAPSAMLI BAĞIMSIZ DENETİM, EKSİK KAYNAKLARIN TAMAMLANMASI VE v8.0 DÜZELTME ENVANTERİ

**Denetim Sürümü:** `ARFEZ-AUDIT-v8.0-PREP`  
**Denetim Tarihi:** 7 Aralık 2026  
**İncelenen Canlı Depo:** `https://github.com/ArfezAI/ARFEZ_AI_v6.2.1_FINAL` (`main` dalı, commit `5648d3682614b73a47712120fd3bc42feadae18c`, `2026-12-07T11:39:28Z`)  
**Kanonik Şartname:** `ARFEZ_AI_FINAL_v6.2.1_FINAL.md` (`ARFEZ_AI_v6.2.1-REV-B`, 8.770 satır)  
**Mevcut Denetim Dosyası:** `KALANDENETİMLER.md` (v7, 1.710 satır)  
**Kanıt Profili:** S1 (Doküman) + S2 (Statik kod — EK-G gömülü prototipler ve `KALANDENETİMLER.md` v7 referans blokları) + S3-Kısmi (yalnızca EK-G prototipi stdlib-shim çalıştırma doğrulaması; gerçek depo/CI `pytest` YOK) + S4-Sınırlı (ajan raporları arası çapraz teyit)  

> **Değişmez Güvenlik Kilitleri (KORUNDU):**  
> `PHASE_1_CORE_ONLY = True` | `ENABLE_ASYMMETRIC_TPSL = False` | `ENABLE_CAPITAL_ROTATION = False` | `ENABLE_S_VOLUME_INST = False` | `ENABLE_S_VALUATION = False` | `LIVE_EXECUTION_ALLOWED = False`  
> Bu denetim sırasında ana şartname, görev belgeleri, ajan raporları, GitHub deposu ve çalışma dizini (`/app/applet`) üzerinde **hiçbir değişiklik yapılmamıştır**.

---

## 1. YÖNETİCİ ÖZETİ VE SİSTEM HAZIRLIK KARARI

1. **Gerçek Python Uygulama Kodu Yoktur (`0 .py`):** Canlı GitHub deposunda 27 dosya bulunur (19 `.md` + 8 uzantısız görev belgesi). Tek bir çalıştırılabilir `.py` modülü, veritabanı şeması, CI/CD pipeline'ı veya test klasörü yoktur. Kod yalnızca iki belgenin içinde metin bloğu olarak yaşamaktadır: (a) `ARFEZ_AI_FINAL_v6.2.1_FINAL.md` **EK-G** gömülü SAT prototipi ve (b) `KALANDENETİMLER.md` **v7** bağımsız denetim referans blokları. İkisi birbirine entegre değildir.
2. **Önceki 12+27 Bulgunun Büyük Çoğunluğu Hâlâ Açıktır:** v7 düzeltmeleri yalnızca `KALANDENETİMLER.md` içindeki referans snippet'lerde üretilmiştir; ana şartname (`EK-G`, `EK-F`, `KISIM VI`) veya gerçek Python kod tabanına işlenmediği için 12+27 bulgunun büyük bölümü üretim/depo düzeyinde **OPEN** durumundadır.
3. **v7 Referans Kodlarında Yeni Kritik Hatalar Tespit Edilmiştir (Bölüm 12):**
   - **P0 — `al_step_10_11` / `compute_effective_rr_net` Çift `TP_offset` Düşümü (`KALANDENETİMLER.md` L114, L196, L203):** `target_effective` zaten `Target_raw - TP_offset` olmasına rağmen v7'deki `compute_effective_rr_net` formülü `(target_effective - tp_offset) - entry - c_round_trip` yazarak `tp_offset`'i **iki kez** düşmekte ve REV-B'nin `Target_blended` (`f_front`) yapısını atlamaktadır.
   - **P0 — `OverrideAuthorization` Kriptografik İmza & Replay Eksikliği (`L1335–1348`):** `verify_ks_override_auth` yalnızca `len(signature) >= 16` kontrolü yapmaktadır; HMAC/Ed25519 doğrulaması, PKI/anahtar deposu, TTL/son geçerlilik ve nonce/tekrar saldırı (replay) koruması yoktur.
   - **P0 — `CashLedger` Shortfall Kalıcı Kilit Riski (`L943–950`, `L911`):** `cash_shortfalls(resolved=0)` ve `system_flags` (`ks_restricted='1'`, `reconciliation_required='1'`) kalıcı yazılmakta ancak kontrollü mutabakat/çözüm (`resolve_shortfall`) mekanizması bulunmadığından sistem süresiz kilitlenme (deadlock) riski taşır.
   - **P0/P1 — `FillProcessor` Girdi & `SELL` Miktar Koruması Eksik (`L1570–1665`):** `fill_qty <= 0`, `NaN/inf`, negatif fiyat/komisyon reddi yok; `SELL` kolunda `pos is None` ve `new_q < 0` kontrolü yok; `positions` DDL kolonları `EK-G.2` ile uyumsuz; `outbox` güncellemesi `internal_order_id` yerine `decision_id` kullanıyor.
4. **Şartname İç Çelişkileri Devam Etmektedir (Bölüm 7):** `76.11.6`'daki `0.64` kalıntıları (gerçek toplam `0.62`), `EK-F`'de `TRIM_75_THRESHOLD = EXIT_THRESHOLD = 92` (doğrusu `85` / `92`), `79.2` içinde iki farklı `Effective_RR_Net` formülü (L4621 vs L4763; `A5` eski L4763'ü kopyalamış), `80.4`'te eski `M=1.5, α=0.90/0.95` değerleri, `76.11.3`'te kaldırılan `R_max`/`0.95` kalıntılarının `77A`/`79A.2`/`85.1`'de sürmesi, `80A.2` (`TRIM_25=5 iş günü`) vs `80A.3/EK-F` (`TRIM_25=1 iş günü`), `77 Adım 5`'te `%73` aritmetik hatası ve `Bölüm 86`'da `tc_util`/`net_ret_adv` formülünün `86.2`'ye tam işlenmemesi.
5. **Kimi (`A1`) Sayım ve Evren Çelişkisi Doğrulandı (Bölüm 9):** `KIMI_CALISMASI_2026-12-07.md` dört farklı dağılım bildirmektedir (`29/13/3`, `27/11/7`, `26/11/6 = 43` [45 iddiası yanlış], `26/11/8`). Programatik küme farkı kontrolünde `ACHR`'nin §6 alt başlığı olmadığı, `RUN`'ın §6.21'de olup §15/§17'den düştüğü, `ACCV` ve `BWA`'nın §15 HIGH'da olup §17'den düştüğü tespit edilmiştir.

**NİHAİ KARAR:** Sistem **`SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED` / `CANLI İŞLEME HAZIR DEĞİL`** statüsündedir. Tüm Faz 1 güvenlik kilitleri (`LIVE_EXECUTION_ALLOWED = False`, `PHASE_1_CORE_ONLY = True`) aynen korunmalıdır.

---

## 2. KAYNAK VE EVREN AYRIMI

Canlı GitHub deposundaki (`ArfezAI/ARFEZ_AI_v6.2.1_FINAL@5648d368`) 27 dosyanın sınıflandırılmış envanteri:

| Katman | Depo Dosyaları | Rol ve Durum |
|---|---|---|
| **Ana Şartname** | `ARFEZ_AI_FINAL_v6.2.1_FINAL.md` (8.770 satır) | Kanonik teknik şartname (`KISIM VI` 74–87, `EK-F`, `EK-G` prototip Python, `EK-H`). `KISIM I–V` ve `EK-E` tarihsel/yardımcı iz. |
| **Ana Denetim Dosyası** | `KALANDENETİMLER.md` (1.710 satır, v7) | 6 ana denetim + 8 ek denetim maddesinin referans çözüm taslağı. Gerçek depo dışı referans kod blokları içerir. |
| **Orkestratör Sentezi (`A0`)** | `CHAD_CALISMASI_07122026.md` (559 satır) | ChatGPT (`A0`) nihai sentez ve Risk Komitesi değerlendirmesi. |
| **Uzman Ajan Raporları (`A1–A4`)** | `KIMI_CALISMASI_2026-12-07.md` (462), `GEMINI_CALISMASI_2026-12-07.md` (190), `GOOGLEAI_CALISMASI_2026-12-07.md` (413), `CLOUDE_CALISMASI_2026-12-07.md` (116) | `A1` Kimi (şirket araştırması), `A2` Gemini (yalnızca 2. tur raporu — 1. tur yok), `A3` GoogleAI (yalnızca tamamlayıcı S3/S4 raporu — ana DeepSeek S1/S2 raporu yok), `A4` Claude (mimari + geçici EK-G kopyasında 30/31 test). |
| **Yardımcı Denetçi Raporları** | `GROK_CALISMASI_2026-12-07.md` (123), `QWEN_CALISMASI_2026-12-07.md` (91), `ZAI_CALISMASI_2026-12-07.md` (521) | Grok (`A2` bağımsız makro denetimi), Qwen (`A5/A6` SL/TP mikro yapı), Z.ai (`A5/A6/A7` State Store & rotasyon, 23 bulgu). |
| **Görev Belgeleri (`A0–A7`)** | `ARFEZ_A0_GOREV_BELGESI` .. `ARFEZ_A7_GOREV_BELGESI` (8 uzantısız dosya) + `ARFEZ_AJAN_BELGELERI_KONTROL_RAPORU.md` (492) | Ana şartnameden türetilmiş rol ayrıştırma belgeleri ve tutarlılık kontrol raporu. |
| **Prompt Dosyaları (8 adet)** | `ChatGPT_PROMPT.md`, `KIMI_PROMPT.md`, `GEMINI_PROMPT.md`, `DEEPSEEK_PROMPT.md`, `CLOUDE_PROMPT.md`, `GROK_PROMPT.md`, `QWEN_PROMPT.md`, `ZAI_PROMPT.md` | Ortak kurallar + ajan ek protokolleri. |
| **Gerçek Python Kod / Test** | **YOK (0 `.py` dosyası)** | Depoda `arfez/`, `tests/`, `config/thresholds.yaml`, `pyproject.toml`, SQL şema veya CI logu yok. |

**Üçlü Kod Gerçekliği Ayrımı:**
1. **`EK-G` Gömülü Prototip (`ARFEZ_AI_FINAL_v6.2.1_FINAL.md` L6859–8734):** `pit_guard.py`, `portfolio_state_store.py`, `sell_engine.py`, `rotation_engine.py`, `gates.py`, `pipeline.py`, `tests/test_sat_v621.py` kodlarını içerir; ancak ayrı dosya değildir, `SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED` statüsündedir ve v7 güvenlik düzeltmelerini barındırmaz.
2. **`KALANDENETİMLER.md` v7 Referans Blokları:** `DBAdapter`, `CashLedger`, `OutboxWorker`, `ReconciliationWorker`, `FillProcessor`, `al_step_10_11`, `ks_triggered_reduction_distribution`, `OverrideAuthorization` referans kodlarını içerir; ancak `EK-G`'ye veya bir uygulama deposuna entegre edilmemiştir.
3. **Gerçek Python Uygulama Deposu:** Mevcut değildir (`MISSING`).

---

## 3. CHAD'İN EKSİK TESLİMAT TAKİP TABLOSU

`CHAD_CALISMASI_07122026.md` (Bölüm 1–2) temel alınarak 6 kalemin canlı depo (`@5648d368`) karşısındaki kesin durumu:

| # | İstenen Teslimat Kalemi | Canlı Repo Durumu | Detaylı Kanıt ve Değerlendirme |
|---|---|---|---|
| **1** | **A1 JSON (`ARFEZ_A1_GUNCEL_ARASTIRMA_2026-12-07.json`)** | **`MISSING`** | `KIMI_CALISMASI_2026-12-07.md` §21 "JSON üretildi ve ayrı dosyada teslim edildi" dese de depoda `.json` dosyası yok; yalnızca Markdown içi §20 özet şeması mevcut. |
| **2** | **A4 Ham Test Dosyaları / Sonda Betikleri** | **`MISSING`** | `CLOUDE_CALISMASI_2026-12-07.md` L116 "Sonda betiklerini dosya olarak sunabilirim" notuyla bitiyor; ancak depoda ham `test_*.py`, red-team probe betikleri veya `coverage.xml` yok. |
| **3** | **A3 Ana S1/S2 Raporu (`DEEPSEEK` ana raporu)** | **`MISSING`** *(yalnızca `GOOGLEAI` tamamlayıcı rapor var)* | `GOOGLEAI_CALISMASI_2026-12-07.md` açıkça "Önceki A3 S1/S2 denetim raporunun devamıdır" diyor (`CHAD` Tablo 1 "Erişilemedi", Tablo 2 "Tamamlayıcı rapor var"). Depoda `DEEPSEEK_PROMPT.md` var ama ana `DEEPSEEK` raporu yok. |
| **4** | **A2 Gemini İlk Tur Raporu ve Canlı Makro Tablosu** | **`PARTIAL`** | Depoda `GEMINI_CALISMASI_2026-12-07.md` (2. tur) mevcut; ancak 1. tur raporu yok ve 2. turda internet erişimi olmadığı için 13 sektör getirisi, fon akışları, VIX/DXY/tahvil/TÜFE kalemleri `UNVERIFIED` bırakılmış (`GROK` S4 kontrolüyle bir kısmı desteklenmiş). |
| **5** | **Gerçek Python Modülleri ve Veritabanı (`arfez/`, `tests/`, `thresholds.yaml`, DB DDL)** | **`MISSING`** | Depoda 0 `.py`, 0 `.yaml`, 0 `.sql` dosyası var. Yalnızca `ARFEZ_AI_FINAL_v6.2.1_FINAL.md` (`EK-G` SAT prototipi) ve `KALANDENETİMLER.md` (v7 referans snippet) içinde metin blokları var. |
| **6** | **Kullanıcı Güncel Watchlist (42 sembol) vs A1 (45) / NWR (19) Evren Mutabakatı** | **`PARTIAL`** *(mutabakat yapılmamış)* | `CHAD` §10 kullanıcı fiyat listesini 42 sembol (40 hisse + 2 ETF) olarak tespit etmiş (`ACHR` $3,38 ve `TE` $1,36 `< $5` uyarısı dahil); ancak 41/42/45/46 farkı sembol bazlı `diff` ile kapatılmamış ve `asof_date`/`available_at`/ADV doğrulaması `UNVERIFIABLE`. |

*(Not: Mevcut olup tam alınan 7 rapor: `CHAD`, `KIMI`, `GEMINI (2.tur)`, `GOOGLEAI (A3 ek)`, `CLOUDE (A4)`, `GROK`, `QWEN`, `ZAI` — `RECEIVED` veya kapsamına göre `PARTIAL`.)*

---

## 4. ANA ŞARTNAME VS GERÇEK REPO UYGULAMA FARKI

Şartnamedeki 13 hedef modül + altyapı bileşenlerinin (`Bölüm 82`, `EK-E.3.2`, `EK-G`, `KALANDENETİMLER.md` v7) gerçek GitHub deposundaki karşılığı:

| Modül / Bileşen | Hedef Bölüm | Gerçek GitHub Repo (`.py`) | Ana Şartname (`EK-G`) Durumu | `KALANDENETİMLER.md` v7 Durumu | Birleşik Teknik Statü |
|---|---|---|---|---|---|
| `pit_store.py` | 76.9, 82 | Yok | Yok (`SPECIFIED_NOT_IMPLEMENTED`) | Yok | **`SPECIFIED_NOT_IMPLEMENTED`** |
| `data_pipeline.py` | 76.9, 82 | Yok | Yok (`SPECIFIED_NOT_IMPLEMENTED`) | Yok | **`SPECIFIED_NOT_IMPLEMENTED`** |
| `risk_engine.py` | 76.4–5, 79, 80, 82 | Yok | Yok (`SPECIFIED_NOT_IMPLEMENTED`) | Yalnızca KS %50 & stres referans fonksiyonları | **`SPECIFIED_NOT_IMPLEMENTED`** |
| `audit_trail.py` | 74 İlke 9, 82, EK-F | Yok | Yok (`SPECIFIED_NOT_IMPLEMENTED`) | Yok (yalnızca `cash_entries`/`cash_shortfalls` taslağı) | **`SPECIFIED_NOT_IMPLEMENTED`** |
| `scoring_engine.py` (AL) | 77, 78, 82 | Yok | Yok (`SPECIFIED_NOT_IMPLEMENTED`) | Yalnızca `al_step_10_11` referans snippet (`tp_offset` hatalı) | **`SPECIFIED_NOT_IMPLEMENTED`** |
| `backtest_engine.py` | 81, 81A, 82 | Yok | Yok (`SPECIFIED_NOT_IMPLEMENTED`) | Yok | **`SPECIFIED_NOT_IMPLEMENTED`** |
| `forecast_engine.py` | 78.5, 82 | Yok | Yok (`SPECIFIED_NOT_IMPLEMENTED`) | Yok | **`SPECIFIED_NOT_IMPLEMENTED`** |
| `execution_adapter.py` | 74 İlke 3, 75, 80.3, 82 | Yok | Yok (`SPECIFIED_NOT_IMPLEMENTED`) | `OutboxWorker` / `ReconciliationWorker` / `FillProcessor` referans blokları | **`SPECIFIED_NOT_IMPLEMENTED`** *(v7 referans taslağı mevcut, repo dışı)* |
| `pit_guard.py` | 76.9, 82, EK-G.1 | Yok | Gömülü prototip (43 satır) | Entegre edilmemiş | **`SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED`** |
| `portfolio_state_store.py` | 80A, 82, EK-G.2 | Yok | Gömülü prototip (255 satır; `EK-E.3.2` hâlâ `NOT_IMPLEMENTED` yazıyor!) | `CashLedger` + `DBAdapter` ayrı v7 taslağında | **`SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED`** |
| `sell_engine.py` | 77A, 78A, 79A/B, EK-G.3 | Yok | Gömülü prototip (824 satır; `EK-E.3.2` hâlâ `NOT_IMPLEMENTED` yazıyor!) | KS override kuralı ayrı v7 taslağında | **`SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED`** |
| `rotation_engine.py` | 86, 82, EK-G.4a | Yok | Gömülü prototip (96 satır; `EK-E.3.2` ve A7 yanlışlıkla `IMPLEMENTED` diyor) | Entegre edilmemiş | **`SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED`** |
| `gates.py` (`PaperTradingGate`) | 85.1, 82, EK-G.4b | Yok | Gömülü prototip (39 satır, bellek içi) | Yetki ayırma önerisi v7'de | **`SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED`** |
| `pipeline.py` (`run_sat_step`) | 77A, 82, EK-G.4c | Yok | Gömülü prototip (91 satır, atomik değil) | `run_decision_cycle` ayrı v7 taslağında | **`SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED`** |
| `tests/test_sat_v621.py` | 81A.2, 85.1, EK-G.5 | Yok | Gömülü 31 test (1 fail, 1 spec testi eksik) | 6 v7 bloğu için 10/10 unittest (ayrı) | **`SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED`** |
| `CashLedger` / `Outbox` / `FillProcessor` / `DBAdapter` | — *(şartnamede ayrı modül yok)* | Yok | Şartname `EK-G`'de **YOK** | Yalnızca `KALANDENETİMLER.md` v7 içinde | **`DOCUMENTED_IN_AUDIT_DRAFT_ONLY`** |

---

## 5. ÖNCEDEN KABUL EDİLMİŞ 12 MADDENİN YENİDEN DOĞRULAMASI

Önceki denetimlerde kabul edilen 12 ana kümenin güncel depo (`EK-G` + `KALANDENETİMLER.md` v7 + `ARFEZ_AI_FINAL_v6.2.1_FINAL.md`) karşısındaki bağımsız doğrulaması:

| # | Önceden Kabul Edilen Madde | Yeni Durum | Güncel Kanıt ve Gerekçe |
|---|---|---|---|
| **1** | **Sermaye ve State Store eksikliği (`Z-01/02/05/09/20`)** | **`PARTIALLY_FIXED`** *(yalnızca v7 referans taslağında; `EK-G`'de `OPEN`)* | `EK-G.2/4c`'de (`L7017–7180`, `L8238`) hâlâ nakit/bloke sermaye/bekleyen emir yok ve `freed_cash = sell_qty * md["close"]`. `KALANDENETİMLER.md` v7 (`L842–1031`, `L1522–1665`) `CashLedger` + `cash_shortfalls` + `FillProcessor` çözümünü üretmiş; ancak gerçek depoda yok ve `CashLedger` recovery (çözme) akışı eksik (Bölüm 12.3). |
| **2** | **İşlem bütünlüğü ve audit (`A4-03/08/09`, `Z-03/04/06/08`)** | **`OPEN`** *(EK-G)* / **`PARTIALLY_FIXED`** *(v7)* | `EK-G.3` L7937 `pos.front_run_tp_executed = True` hâlâ `evaluate()` içinde yanıyor (`qty=1` `TRIM_QTY_ZERO_HOLD` olsa bile). `run_sat_step` (`L8222–8235`) ayrı commit'ler yapıyor. `audit_trail.py` yok; `INSERT OR REPLACE` (`EK-G.2` L7050) sürüyor. `PaperTradingGate` hâlâ bellek içi (`EK-G.4b`). v7 yalnızca `Outbox` + `FillProcessor` atomik transaction örneği sunuyor. |
| **3** | **Kill Switch ve WATCH (`A4-05`, `Z-07/13`)** | **`OPEN`** *(EK-G)* / **`PARTIALLY_FIXED`** *(v7)* | `EK-G.3` (`L7764–7800`) hâlâ `kill_switch_regime_override` (`RESTRICTED->RISK_OFF`, `TRIGGERED->CRISIS_STRESS`) uygulamıyor ve `WATCH` durumunda (`L7960–7961`) ne `M*0.80` ne `pos.status="WATCH"` yazıyor. `80.4` tablosu (`L5248–5249`) hâlâ eski `M=1.5, α=0.90/0.95` değerlerini taşıyor. v7 (`L1335–1497`) KS %50 dağıtımını çözdü ama `OverrideAuthorization` imzası gerçek kriptografik doğrulama içermiyor. |
| **4** | **Veri güvenliği ve idempotency (`A4-04/06/07`, `Z-10/15/16`)** | **`OPEN`** | `EK-G.3` `check_intraday_collar` (`L7395–7422`) aynı barı timestamp ile tekrar sayıyor (`bar_id` idempotency yok). Data Sanity Guard (`L7672–7695`) `VALID` + %50 fiyat düşüşünü engellemiyor; `md["available_at"]` kontrol edilmiyor. `EOD` + `wick/spread=None` hâlâ `data_mode=="EOD"` iken `intraday_data_available=True` varsayımıyla `INFERRED` kalabiliyor (L7814–7821). |
| **5** | **Skor, formül ve test sorunları (`A3-02/03`, `Z-11/14/17`)** | **`OPEN`** *(1/31 test hâlâ başarısız)* | `crowding_score * 10.0` (`EK-G.3` L7576) EK-F ve 78A.4'te hâlâ tanımsız. Şartname + `test_sat_v621.py` çalıştırıldığında `20.31 != 19.52` ile başarısız (`30/31`). `test_regression_v621_decision_id_stable` (`L8723`) yalnızca 4 girdi hash'i kontrol ediyor. `A5` `Effective_RR_Net` ve `79.2` L4763 mükerrer formülü düzeltilmemiş. Test sayısı `4/20/24+/31` çelişiyor. |
| **6** | **Eksik 7 yazılım modülü (`Z-18/19/23`)** | **`OPEN`** | `pit_store.py`, `risk_engine.py`, `audit_trail.py`, `scoring_engine.py`, `backtest_engine.py`, `forecast_engine.py`, `execution_adapter.py` için gerçek repo kodu hâlâ yok. |
| **7** | **A4 31 testinin gerçek depo testi olmaması** | **`FIXED`** *(raporlama/tespit olarak doğrulandı)* / **`OPEN`** *(gerçek CI testi yok)* | `CHAD` ve `KALANDENETİMLER.md` v7 (`Bölüm 8` L1665+) bu 31 testin yalnızca `EK-G` geçici kopyası olduğunu açıkça ayırmıştır; gerçek repoda hâlâ 0 `.py` ve 0 CI testi olduğundan entegrasyon kapısı açıktır. |
| **8** | **A1 GOOGL/SKHY ve sayım sorunları (`A4-14a..d`)** | **`OPEN`** | `KIMI_CALISMASI_2026-12-07.md` güncellenmemiştir: 4 farklı sayım (`29/13/3`, `27/11/7`, `26/11/6=43`, `26/11/8`), `ACHR`/`RUN`/`ACCV`/`BWA` tutarsızlığı, GOOGL birincil SEC 8-K ve SKHY SEC F-1/20-F EPS çözülmesi eksiktir. |
| **9** | **A2 makro eksikleri (`A4-15` + GROK + GICS 11)** | **`PARTIALLY_FIXED`** | GICS 11 + 2 alt sektör düzeltmesi kabul edilmiş ve `GROK` S4 kontrolleri FED/CPI MoM/2Y-10Y/takvim verilerini desteklemiştir. Ancak sektör 1W/1M/YTD vs SPY sıralaması, fon akışı, kredi spreadleri ve `GEMINI` 2. tur sayısal teyitleri hâlâ `UNVERIFIED`'dır. |
| **10** | **A4-10 (`KeyError` / çağıran kod yok hipotezi)** | **`PARTIALLY_FIXED`** *(kısmen doğrulandı, `OPEN`)* | `EK-G.3` `SellEngine.evaluate` L7697 (`regime = md["regime"]`) ve L7772 (`self.sat["regime_params"][regime]`) koruması olmayan doğrudan sözlük erişimi kullanır; `BASE_CFG` (`L8304–8312`) yalnızca `RISK_ON` ve `RISK_OFF` içerdiğinden `TRANSITION`/`CRISIS_STRESS` vb. rejimlerde `KeyError` üretmesi statik olarak kesindir (`A4` S3'te de doğrulanmıştır; `CHAD` `Doğrulanmadı` notu eksik incelemeye dayanmaktadır). |
| **11** | **Portföy yoğunluğu ve risk mutabakatı (`A4-17`)** | **`OPEN`** | `CHAD` §9 koşullu olarak pozisyon (>%10) ve sektör (>%25) aşımını ve -%1,86 günlük kaybın -%2 L1 eşiğine yakınlığını göstermiştir; ancak gerçek portföy defteri, hisse adedi, maliyet bazı ve 60G faktör/korelasyon matrisi mutabakatı yapılmamıştır. |
| **12** | **Qwen Stop/TP backtest kanıtı eksikliği** | **`OPEN`** | Dinamik tampon, front-run TP ve `Q_gap` tasarım olarak tutarlıdır; ancak L2/L3 verisi, `A/B/C/D` walk-forward ablation (Bölüm 81A) ve `TP Fill Rate ≥ %85` kanıtı hiç üretilmemiştir. |

---

## 6. DAHA ÖNCE ADLANDIRILMIŞ 27 TEKNİK BULGUNUN YENİDEN DOĞRULAMASI

### Grup A (1–14) — Mimari, Veri Güvenliği ve SAT/Pipeline Bulguları

| # | Bulgu | Durum | Güncel Kanıt ve Analiz |
|---|---|---|---|
| **1** | `Z-01 / Z-02 / Z-05`: State Store sermaye defteri değil; `freed_cash = sell_qty × close` | **`PARTIALLY_FIXED`** *(v7 taslak)* / **`OPEN`** *(EK-G & Repo)* | `EK-G.2` (`L6984–7009`) ve `EK-G.4c` (`L8238`) değişmemiştir. `KALANDENETİMLER.md` v7 `CashLedger` + `FillProcessor` ile çözmüş ama repoya/EK-G'ye işlenmemiş ve shortfall recovery eksik. |
| **2** | `Z-03 / A4-03`: `front_run_tp_executed` kilidinin satış gerçekleşmeden yanması | **`OPEN`** | `EK-G.3` L7937'de `evaluate()` içinde `pos.front_run_tp_executed = True` yazılıyor; `L7966–7971` `TRIM_QTY_ZERO_HOLD` olsa dahi ve `apply_execution()` beklenmeden kilit kalıcı yanıyor. |
| **3** | `Z-04 / A4-09`: `evaluate`, `upsert`, `apply_execution` ayrı commit; atomik olmaması | **`OPEN`** *(EK-G)* / **`PARTIALLY_FIXED`** *(v7)* | `EK-G.4c` (`L8221–8235`) hâlâ ayrı adımlar ve `HOLD`da bile `upsert` yapıyor. v7 (`Outbox` + `FillProcessor`) tek DB transaction örneği eklemiş ancak repo dışında. |
| **4** | `Z-06 / A4-08`: Append-only `audit_trail.py` yok; `INSERT OR REPLACE`; `LIVE_EXECUTION_ALLOWED` okunmuyor | **`OPEN`** | `audit_trail.py` yok; `EK-G.2` L7050 `INSERT OR REPLACE INTO positions`; `LIVE_EXECUTION_ALLOWED` kodda yalnızca `TEST`/`BASE_CFG` sabiti (L8301), hiçbir `SellEngine`/`Pipeline` kapısı tarafından okunmuyor. |
| **5** | `Z-07 / A4-05`: Kill Switch `RESTRICTED`/`TRIGGERED` rejim override eksikliği | **`OPEN`** | `EK-G.3` `SellEngine.evaluate` (`L7772`) hâlâ `md["regime"]`'i kullanıyor, `self.sat["kill_switch_regime_override"]` bloğunu hiç okumuyor. `80.4` tablosu (L5248–5249) `M=1.5` kalıntısıyla çelişiyor. |
| **6** | `Z-08`: `PaperTradingGate` bellek içi kalıcılık sorunu (restart'ta sıfırlanıyor) | **`OPEN`** | `EK-G.4b` (`L8129–8166`) yalnızca dataclass bellek içi `set`/`list` kullanıyor; SQLite/DB tablosu yok. |
| **7** | `Z-09`: Gerçekleşmemiş nakdin serbest sayılması / emir dolum ayrımı yokluğu | **`PARTIALLY_FIXED`** *(v7 taslak)* / **`OPEN`** *(EK-G & Repo)* | `EK-G.4c` L8224 `SellDecision` üretildiği anda `apply_execution` + `freed_cash` çalıştırıyor. v7 `7.1–7.3` öneri vs gerçekleşme ve `Outbox` ayrımını kurmuş; gerçek repo yok. |
| **8** | `Z-10 / A4-04`: Aynı bar tekrar işlendiğinde `intraday_breach_count` artışı | **`OPEN`** | `EK-G.3` `check_intraday_collar` (`L7410–7412`) her çağrıda `kept.append(now.isoformat())` yapıyor; bar kimliği (`bar_date`/`bar_id`) bazlı deduplication yok. |
| **9** | `Z-11`: `A5` `Effective_RR_Net` formülünün `79.2` ile çelişmesi (ve `79.2` içi mükerrerlik) | **`OPEN`** | `ARFEZ_A5_GOREV_BELGESI` (L405, L536) ve `ARFEZ_AI_FINAL_v6.2.1_FINAL.md` L4763 aynı eski formülü (`(Target_effective - Entry + TP_offset)/(Entry - Stop_active)`) taşıyor; `79.2` L4621 (`Target_blended`, `c_round_trip_usd`) ile çelişiyor. Üstelik v7 referans `compute_effective_rr_net` (L114) `tp_offset`'i iki kez düşerek yeni bir hata eklemiş! |
| **10** | `Z-12 / A4-11`: `PYRAMID_CANDIDATE` etiketinin Bölüm 77 matrisinde tanımsız olması | **`OPEN`** | `EK-G.4c` `L8197` yalnızca burada `PYRAMID_CANDIDATE` döndürüyor; `Bölüm 77 Adım 13` etiket matrisinde (`L4066–4077`) bu etiket yok (`BUY_CANDIDATE (PULLBACK)` var). |
| **11** | `Z-13 / A4-05`: `WATCH` durumunda `%20` stop sıkılaştırma (`M×0.80`) ve `pos.status` kalıcılığı olmaması | **`OPEN`** | `EK-G.3` L7960–7961 `action="WATCH"` üretip stop'u güncellemiyor; `pos.status` (`EK-G.2` L6996) `"HOLD"` kalıyor. |
| **12** | `Z-14 / A3-02 / A4-01`: `crowding_score × 10.0` katsayısı EK-F'te tanımsız + `20.31 vs 19.52` test fail | **`OPEN`** | `EK-G.3` L7576 hâlâ hard-coded `* 10.0`; `EK-G.5` L8459 (`test_asymmetric_tpsl_disabled_preserves_v621_outputs`) stdlib-shim ile çalıştırıldığında `AssertionError` (`20.31 != 19.52`) veriyor. |
| **13** | `Z-15 / A4-07`: Data Sanity Guard zayıflığı (`VALID` + bozuk fiyat → MKT EXIT; `md['available_at']` yok) | **`OPEN`** | `EK-G.3` `L7672–7695` yalnızca `quality_status`, `None`, `isfinite`, `>0` kontrol ediyor; fiyat sıçrama/anomali filtresi ve `md["available_at"] <= now` kontrolü yok. |
| **14** | `Z-16 / A4-06`: EOD modunda `liquidity_confidence_level`in `"UNKNOWN"` yerine `"INFERRED"` kalması | **`OPEN`** | `EK-G.3` L7814–7821: `data_mode == "EOD"` iken `intraday_data_available` config'te varsayılan `True` kalırsa `wick_pct=None, spread_pct=None` olsa bile `liq_conf = "INFERRED"` atanıyor (Bölüm 79B.4 tablosuna aykırı). |

### Grup B (15–27) — Altyapı, Şartname Hijyeni, Test ve Ajan Raporu Bulguları

| # | Bulgu | Durum | Güncel Kanıt ve Analiz |
|---|---|---|---|
| **15** | `Z-17 / A4-12`: Test sayısı tutarsızlığı (`4/20/24+/31`), eksik `test_min_edge_safety_margin_asymmetric`, `BASE_CFG` eksik rejimler | **`OPEN`** | `85.1`/`EK-E.3.2` = 4, `81A.2` = 20, `EK-G` başlığı = `24+`, `EK-G.5` fiili = `31` (ancak `test_min_edge_safety_margin_asymmetric` yok; `BASE_CFG` yalnızca `RISK_ON`/`RISK_OFF` içeriyor). |
| **16** | `Z-18 / Z-19 / Z-23`: 7 eksik yazılım modülü | **`OPEN`** | `pit_store`, `risk_engine`, `audit_trail`, `scoring_engine`, `backtest_engine`, `forecast_engine`, `execution_adapter` gerçek depoda ve `EK-G`'de yok. |
| **17** | `Z-20`: `realized_pnl` maliyet düşülmemiş brüt scalar (`exec_price - entry_price`) | **`OPEN`** *(EK-G)* / **`PARTIALLY_FIXED`** *(v7)* | `EK-G.2` L7150 `(exec_price - pos.entry_price) * actual_sell` (komisyon/slippage yok). v7 `FillProcessor` (`L1636`) komisyonu düşmüş (`- comm`) ama repoda/EK-G'de yok. |
| **18** | `Z-21 / A4-13`: Şartname hijyeni (`0.64`, `TRIM_75_THRESHOLD=92=EXIT_THRESHOLD`, `R_max`, `80.4` vs `EK-F`, `80A.6` yorum `15 vs 24` kolon) | **`OPEN`** | Tüm kalıntılar `ARFEZ_AI_FINAL_v6.2.1_FINAL.md` içinde aynen duruyor (detay Bölüm 7). |
| **19** | `A3-01`: `PaperTradingGate` kalite metriği `1 - score/200` → geçerli TRIM/EXIT sinyallerinin (`score > 60`) kapıyı kilitlemesi | **`OPEN`** | `EK-G.4c` L8236 `quality = 1.0 - (exit_risk_score / 200.0)` formülü `Exit_Risk_Score >= 65` üreten her meşru TRIM/EXIT sinyali için `< 0.70` (ör. 0.675..0.54) üretir; ortalama 0.70 altındaysa canlı kilidi matematiksel olarak bloklar (`record_signal` sınırı `max_signals=100` de belirsiz: `101`'de kalıcı False). |
| **20** | `A3-03`: `test_regression_v621_decision_id_stable` yalnızca 4 girdi hash'leyip çıktıları doğrulamaması | **`OPEN`** | `EK-G.3` L7700 ve `EK-G.5` L8387–8390, L8723–8731 hâlâ sadece `position_id|close|atr14|regime` hash'liyor; `action`, `Q_final`, `stop_price`, `reason_codes`, `confidence` kontrol etmiyor. |
| **21** | `A4-14a..d`: A1 (Kimi) sayım (`29/13/3`, `27/11/7`, `26/11/6=43`, `26/11/8`), kesim saati (`7 Ara 14:00` vs `6 Ara`), GOOGL SEC 8-K, SKHY ADS oranı | **`OPEN`** | `KIMI_CALISMASI_2026-12-07.md` güncellenmemiş; §15/§17/§21 sayım ve `ACHR`/`RUN`/`ACCV`/`BWA` uyuşmazlığı devam ediyor (Bölüm 9). |
| **22** | Ajanlar arası (`CLOUDE` vs `GROK` vs `GEMINI` vs `GOOGLEAI`) çelişki ve boşluklar | **`OPEN`** | `CLOUDE` S3 çalıştırdım diyor, `GOOGLEAI` (A3) ortam yok diyor; `GEMINI` 2. tur çoğu makroyu `UNVERIFIED` bırakmış, `GROK` FED/CPI MoM/2Y-10Y'yi S4 ile teyit etmiş; `GEMINI` `TRANSITION` çıkarımı kural-bazlı `S_regime` yerine kullanılmamalı (`A4-15`). |
| **23** | `80A.1` vs `EK-G.2` `PositionState` ve `77A` vs `EK-G.3` `SatDecision` ve `EK-F` 34 Audit alanı uyumsuzluğu | **`OPEN`** | `PositionState`: 32 Spec alanına karşı `EK-G.2`'de 24 alan (12 eksik + 6 isim farkı + 4 kod-ekstra). `SatDecision`: 29 Spec üst düzey alana karşı `EK-G.3`'te 23 alan (17 üst düzey eksik + 9 isim farkı + 11 kod-ekstra). `EK-F` 34 zorunlu audit alanından `EK-G.4c` yalnızca 5 alan kaydediyor (29 eksik). |
| **24** | Sabit kodlanmış magic number'lar (`×10`, `0.999`, `×1.15`, `0.015`, `50M`, `100 - score×0.5`) | **`OPEN`** | Tamamı `EK-G.3` içinde (L7576, L7838, L7921, L7927–7928, L8002) hâlâ duruyor; `EK-F`'te yok. |
| **25** | `LIVE_EXECUTION_ALLOWED` şartname içi sahip çelişkisi (`L42` statik kilit vs `L3764/3806/5946` gate açabilir) | **`OPEN`** *(AÇIK P0 ŞARTNAME SORUNU)* | `ARFEZ_AI_FINAL_v6.2.1_FINAL.md` L42/3761 ile L3764/3806/5946 arası çelişki v7'de yalnızca öneri olarak yazılmış, ana şartnamede çözülmemiştir. |
| **26** | `v7` PostgreSQL/SQLite `DBAdapter` + `Outbox` + `FillProcessor` kimlik eşleşmesi + `CashLedger` shortfall | **`PARTIALLY_FIXED`** *(v7 taslağında)* / **`OPEN`** *(EK-G & Repo)* | `KALANDENETİMLER.md` v7 (`L809–1245`, `L1522–1665`) SQL tek tırnak, `DBAdapter`, 3-kimlikli `FillProcessor` çözümünü getirmiştir; ancak (a) gerçek PG sunucu testi yok (`FakePgConn`), (b) EK-G ve repoya entegre değil, (c) Bölüm 12'deki yeni hatalar (shortfall recovery, input/SELL guard, `decision_id` outbox update) mevcut. |
| **27** | `A0–A7` görev belgeleri ile ana şartname arası senkronizasyon eksikleri | **`OPEN`** | `A0` (`L336–337`) ve `A7` (`L20–25`, `L166–167`) prototip modülleri `IMPLEMENTED` gösteriyor; `A5` eski `Effective_RR_Net` formülünü kopyalamış; `A6` `0.64` ve `TRIM_25=5 iş günü` kalıntılarını taşımış; `CLOUDE_PROMPT` vs mesaj `A4/A7` kimlik çelişkisi var (Bölüm 8). |

---

## 7. ANA ŞARTNAME İÇ TUTARLILIK, FORMÜL VE HİJYEN DENETİMİ

`ARFEZ_AI_FINAL_v6.2.1_FINAL.md` (`KISIM VI` L3390–8770) satır satır denetlendiğinde **12 somut çelişki ve kalıntı** doğrulanmıştır:

1. **Bölüm `80.4` vs `EK-F` (`L5248–5249` vs `L6636–6658`):** `80.4` tablosu `RESTRICTED` (`RISK_OFF`) için `M=1.5, α=0.90, TRIM ≥ 50`, `TRIGGERED` (`CRISIS_STRESS`) için `M=1.5, α=0.95, TRIM ≥ 50` yazmaktadır. `EK-F` ve `76.11.1` ise `RISK_OFF: M=3.5, α=0.55, trim_score=60` ve `CRISIS_STRESS: M=4.0, α=0.50, trim_score=55` tanımlar (**tam tersi yönlü eski v6.2 kalıntısı**).
2. **Bölüm `79.2` Mükerrer `Effective_RR_Net` (`L4621` vs `L4763`):** Aynı bölümün başında (L4621, BULGU-004) `Effective_RR_Net = (Target_blended - Entry - c_round_trip_usd) / ((Entry - Stop_active_long) + c_round_trip_usd)` verilirken, 142 satır aşağıda (L4763) eski sadeleştirilmiş `(Target_effective - Entry + TP_offset) / (Entry - Stop_active)` formülü silinmeden bırakılmıştır. `ARFEZ_A5_GOREV_BELGESI` (L405, L536) hatalı L4763 formülünü almıştır.
3. **EK-F `TRIM_75_THRESHOLD = EXIT_THRESHOLD = 92` (`L6690–6691` vs `L3846–3849`):** `EK-F` içinde hem `TRIM_75_THRESHOLD: 92` hem `EXIT_THRESHOLD: 92` yazılmıştır. `76.11.2` tablosu ve `EK-G.3` L7950–7952 `85 <= Score < 92 -> TRIM_75`, `Score >= 92 -> EXIT` kullanır (`TRIM_75_THRESHOLD` `85` olmalıdır).
4. **`0.64` Kalıntısı (`L3914–3921`, `ARFEZ_A6` L244–245):** `76.11.6` tablosunda `0.28 + 0.24 + 0.10 = 0.62` olmasına rağmen payda 4 yerde `0.64` yazılmıştır (`0.28/0.64` yazılıp yanına `0.451613 = 0.28/0.62` sonucu konmuş).
5. **Bölüm `86` REV-B `tc_util` / `net_ret_adv` Entegrasyon Eksikliği (`L6044` vs `L6073, L6083`):** Girişte `REV-B Düzeltmesi (BULGU-015)` `tc_util` ve `net_ret_adv` tanımlamakta ve `U_i` (L6052) `* Q_i` eklemekte; ancak `86.2` (`L6073`, `L6083`) hâlâ eski `TC_{i->j}` ve `U_j - U_i > TC_{i->j} + Δ_hurdle` formülünü göstermektedir (`EK-G.4a` L8093–8099 ise `tc_util` ve `net_ret_adv` uygular).
6. **Canlı Kilit Çelişkisi (`L42, L3761` vs `L3764, L3806, L5937–5946`):** L42/3761 `LIVE_EXECUTION_ALLOWED = false` statik kilit derken, L3764/3806/5946 `PaperTradingGate.can_unlock_live()`'ın kilidi `false -> true` açabileceğini söyler.
7. **`TRIM_25` Cooldown Çelişkisi (`L3876, L5363, L6711` vs `L5338, L4192`):** `76.11.4`, `80A.3`, `EK-F`, `EK-G.5` `TRIM_25 = 1` NYSE iş günü derken; `80A.2` (L5338) ve `A6` (L618) `TRIM_25 -> now + 5 iş günü` yazmakta; `77A` JSON örneği (L4191–4193) `2026-12-02` → `2026-12-09` (5 iş günü) vermektedir.
8. **`R_max` ve `0.95` Kalıntıları (`L3852, L4100, L4117–4118, L4956, L5920` vs `L3863–3864`):** `76.11.3` `R_MAX_BREAKEVEN_THRESHOLD (0.20)` ve `R_MAX_FLOOR_THRESHOLD (0.40)`'ı "YÜRÜRLÜKTEN KALDIRILDI — REV-B Yama 1.2; R_gain tek kanonik model" diyerek çizmiş; ancak `76.11.2`, `77A Adım 4 ve 7`, `79A.2` ve `85.1` hâlâ `R_max ≥ %20 / %40` kurallarını aktif gibi yazmaktadır. Ayrıca `76.11.3` L3867 `PROFIT_FLOOR_ALPHA_MAX = 0.95` kalıntısı `EK-F`'teki `CRISIS_STRESS α = 0.50` ile çelişmektedir.
9. **`Bölüm 77 Adım 5` `%73` Ağırlık Kalıntısı (`L4046`):** "Eğer Teknik de eksikse toplam = %73 < %80 → WAIT" örneği verilmiş; ancak `78.1` (`W-2026-11-B`) içinde Teknik ağırlığı `0.15 + 0.10 = 0.25` (%25) olduğundan kalan %75'tir (%73 değil) ve 2 satır yukarıda Teknik zaten "Zorunlu faktör" sayılmıştır.
10. **`77A Adım 9` Intraday Collar Tetikleme Çelişkisi (`L4140` vs `L5259–5265`):** `77A Adım 9` "`Intraday_Collar_Breach = true` VEYA `intraday_breach_count >= 2` ise `EXIT` üretilir" diyerek ilk ihlalde EXIT vermekte; `80.5` ve `EK-G.3` ise 1. ihlalde `WAIT`, `>= 2` ihlalde `EXIT` üretmektedir.
11. **`77A` JSON Örneğinde `TRANSITION α=0.80` (`L4166` vs `L4182–4185`):** Aynı JSON içinde L4166 `sat_profit_floor_alpha: 0.60` derken, L4182–4185 metni `alpha=0.80` ("protects 80% of realized gain") ve `R_max=46.4%` kalıntısını taşımaktadır.
12. **`80A.6` Docstring vs `EK-G.2` Tutarsızlığı (`L5421, L5432, L5455`):** `80A.6` "15 kolon" diyor (`EK-G.2` 24 kolon), `status="OPEN"` diyor (`EK-G.2` `"HOLD"`/`"ACTIVE_TRIMMED_*"`), `timedelta(days=cooldown_days)` diyor (`EK-G.2` `add_business_days` kullanıyor). `EK-E.3.2` (`L6372–6373`) ise `portfolio_state_store.py` ve `sell_engine.py`'yi hâlâ `SPECIFIED_NOT_IMPLEMENTED` bırakmıştır.

**Öncelik Sırası ve Tek Kanonik Kaynak Denetimi:** Şartname `KISIM VI`'yı (`L91`, `L3390`) tek doğruluk kaynağı, `EK-F` `thresholds.yaml`'ı (`L3493`, `L6430`) tek parametre kaynağı ve `REV-B`'yi en güncel yama ilan etmiştir. Ancak aynı dosya içinde `KISIM I–V` ile çelişen maddeler dışında **KISIM VI'nın kendi içinde** (yukarıdaki 12 madde) tekilleştirme tamamlanmamıştır; özellikle `80.4`, `79.2`, `80A.2`, `77A` ve `EK-F` senkronize edilmeden otomatik kod üretimi hatalı eşik seçer.

---

## 8. A0–A7 GÖREV BELGELERİ VE PROMPT SENKRONİZASYON DENETİMİ

`ARFEZ_A0_GOREV_BELGESI`–`ARFEZ_A7_GOREV_BELGESI`, `ARFEZ_AJAN_BELGELERI_KONTROL_RAPORU.md` ve 8 `*_PROMPT.md` dosyası incelenmiştir:

1. **LLM Ajanları (`A0–A4`) vs Yazılım Modül Grupları (`A5–A7`) Sınır İhlali Riski:**
   - Ana şartname `Bölüm 50` yalnızca 4 uzman LLM ajanı (`KIMI`, `GEMINI`, `DEEPSEEK`, `CLAUDE`) tanımlar; `A0`–`A7` etiketleri ana şartnamede yoktur.
   - `ChatGPT_PROMPT.md` (L130) ve `CLOUDE_PROMPT.md` (L122) açıkça "`A5`, `A6`, `A7` yapay zekâ ajanları değil yazılım modülleridir" kuralını koymuştur.
   - Buna karşılık `ARFEZ_AJAN_BELGELERI_KONTROL_RAPORU.md` (Bölüm 0, 4.1) tüm `A0–A7` merkezlerini belgeleme kolaylığı adına "ajan" olarak adlandırmış, bu da sorumluluk karışıklığı doğurmuştur.
2. **Ajan Görev Belgelerindeki Sahte `IMPLEMENTED` ve Eski Kalıntılar:**
   - **`ARFEZ_A0_GOREV_BELGESI` (`L336–337`) ve `ARFEZ_A7_GOREV_BELGESI` (`L20–25, L166–167`):** `rotation_engine.py`, `gates.py`, `pipeline.py`, `tests/test_sat_v621.py`, `ROTATION_FAZ_1_STATUS` ve `ROTATION_FAZ_2_STATUS` kalemlerini **`IMPLEMENTED`** olarak işaretlemektedir (`EK-E.3.2` ve `86.4`'ten kopyalanmış). Gerçek depoda `.py` olmadığı ve `EK-G` yalnızca doğrulanmamış gömülü prototip olduğu için bu etiket yanıltıcıdır; tümü `SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED` olmalıdır. (`A0` L577 JSON örneğindeki `"audit_trail.py": "IMPLEMENTED_TESTED"` yalnızca örnek şema olsa da okuyucuyu yanıltma riski taşır.)
   - **`ARFEZ_A5_GOREV_BELGESI` (`L405, L536`):** Yanlış `79.2` L4763 formülünü (`Effective_RR_Net = (Target_effective - Entry + TP_offset)/(Entry - Stop_active)`) kopyalamış; `Target_blended` ve `c_round_trip` içeren L4621 formülünü almamıştır.
   - **`ARFEZ_A6_GOREV_BELGESI` (`L244–245, L618`):** `0.64` kalıntısını (2 yerde) ve `TRIM_25 -> now + 5 iş günü` kalıntısını ana şartnameden birebir devralmıştır.
3. **`A1–A4` Prompt ve Görev Belirsizlikleri:**
   - **`CLOUDE` (`A4` vs `A7 Red Team`):** `CLOUDE_CALISMASI` L7'de Claude "Yüklenen txt A4 olarak numaralandırıyor; mesajdaki metin ise A7 Kırmızı Takım diyor" uyarısını vermiştir.
   - **Risk Komitesi Tanımsızlığı (`Kontrol Raporu` §4.2):** Risk Komitesi'nin üye/yetki/PKI yapısı hem ana şartnamede hem `A0` belgesinde tanımsızdır (yalnızca `committee_approved: bool`).
   - **Eksik Teslimat Zinciri:** `DEEPSEEK_PROMPT.md` ana S1/S2 raporunu tetiklemiş görünüyor ama repo'da yalnızca `GOOGLEAI_CALISMASI` (S3/S4 ek rapor) var; `GEMINI_PROMPT.md` 2 raporun birleştirilmesini istemiş ama repo'da yalnız 2. tur çıktısı var (`1. tur` eksik).

---

## 9. ARAŞTIRMA EVRENİ VE VERİ TUTARSIZLIKLARI

`KIMI_CALISMASI_2026-12-07.md`, `GEMINI_CALISMASI_2026-12-07.md`, `GROK_CALISMASI_2026-12-07.md` ve `CHAD_CALISMASI_07122026.md` üzerinde yapılan programatik küme analizi sonuçları:

1. **Kimi (`A1`) 4 Farklı Dağılım ve Kayıp/Çakışan Sembol Hatası (Kesin Matematiksel Kanıt):**
   - **Başlık Tablosu:** `COMPLETE_VERIFIED = 29`, `PARTIAL = 13`, `UNVERIFIED = 3` (Toplam = `45`).
   - **§15 (`Şirket Bazında Güven Seviyeleri`):** `HIGH = 27`, `MEDIUM = 11`, `LOW = 7` (Toplam = `45`). Ancak `RUN` hissesi §6.21'de `COMPLETE_VERIFIED` olarak yazıldığı halde **§15'ten tamamen düşürülmüş**, yerine §6'da hiç inceleme başlığı olmayan `ACHR` ve `BWA` konmuştur (`§5/6/7` başlık sayısı = `44`, §15 kümesi = `45`: `§15 - §5/6/7 = {ACHR, BWA}`, `§5/6/7 - §15 = {RUN}`).
   - **§17 (`Araştırma Kapsamı Matrisi`):** `COMPLETE_VERIFIED = 26`, `PARTIAL = 11`, `UNVERIFIED = 6` -> Gerçek toplam **`26 + 11 + 6 = 43`**, **`45` DEĞİL!** Tablo altbilgisi `"43 + 2 ETF = 45"` yazarak `GLD*` ve `EMXC*`'yi `UNVERIFIED (6)` listesinin **içinde** saydıktan sonra ikinci kez `+2 ETF` eklemiş; bu arada §15 `HIGH` listesindeki `ACCV` ve `BWA` §17'den tamamen kaybolmuştur (`§15 - §17 = {ACCV, BWA}`).
   - **§21 (`Son Kalite Kontrol`):** `"§15'teki ara toplam hatası bu maddede düzeltildi: doğru dağılım 26/11/8"` diyerek 4. farklı sayıyı (`26+11+8 = 45`) üretmiş, ancak ne §15 ne §17 ne başlık tablosunu güncellemiştir.
2. **Watchlist Evren Sayısı Farkı (`41` vs `42` vs `45` vs `46`):**
   - Kimi (`A1`): `4` portföy (`GOOGL, DDOG, META, SKHY`) + `41` watchlist = `45` tekil (`43` hisse + `2` ETF).
   - Chad (`CHAD` §10): Kullanıcının konuşmada verdiği güncel fiyat listesi `42` watchlist sembolü (`40` hisse + `2` ETF: `GLD`, `EMXC`) içeriyor → portföy `4` ile birleşince **`46` menkul kıymet** (`ACHR` $3,38 ve `TE` $1,36 `< $5` min fiyat eşiği altında). İki liste sembol-bazlı mutabıklaştırılmamıştır; ayrıca `TE` ve `NATL` sembol kimliği belirsiz, `DPC`/`ALH`/`YARW`/`BCBP` verisi zayıftır.
3. **New World Radar (`19` Şirket) vs `A1` Evreni:**
   - `GEMINI` ve `GROK`'un incelediği `19` AI/altyapı zinciri şirketi (`NVIDIA, TSMC, Broadcom, ASML, Vertiv, Eaton, Schneider, Trane, Cummins, GE Vernova, Quanta, Siemens Energy, ABB, Hitachi Energy, Hubbell, Freeport, Southern Copper, Ivanhoe, Lundin`) `A1`'in `45` sembollük evreniyle neredeyse hiç örtüşmemektedir. Yalnızca tema/makro konumlandırma girdisidir; finansal kalite/AL sinyali yerine geçmez.
4. **Makro Veri ve Zaman Damgası Tutarsızlıkları:**
   - `KIMI` veri kesimini `7 Aralık 2026 ~14:00 UTC+3` yazarken `CLOUDE` (`A4`) sistem tarihini `6 Aralık 2026` olarak bildirmiş; `GEMINI` canlı erişimsiz 2. tur raporunda tabloları `UNVERIFIED` bırakmıştır. `GROK` bağımsız S4 ile FED (%3,75–4,00), Ekim CPI MoM (+%0,4/+%0,3; YoY Ekim 2025 veri boşluğu nedeniyle hesaplanamaz) ve 2Y/10Y eğrisini teyit etmiş, ancak sektör 1W/1M/YTD vs SPY ve fon akışı verileri doğrulanamamıştır.

---

## 10. PORTFÖY RİSK DURUMU VS KALICI SİSTEM PARAMETRELERİ AYRIMI

Anlık portföy gözlemleri (`CHAD` §9), kalıcı sistem kurallarından (`EK-F` / `Bölüm 76.4–76.5`) kesin biçimde ayrılmalıdır:

| Kategori | Kalıcı Sistem Parametresi (`ARFEZ_AI` Şartnamesi) | Anlık Kullanıcı Portföy Gözlemi (`CHAD` §9, Koşullu Hesap) | Kural & Aksiyon |
|---|---|---|---|
| **Günlük Zarar / Kill Switch** | `DAILY_LOSS_L1 = -2.0%`, `L2 = -4.0%`, `L3 = -6.0%` (`EK-F`) | `₺92.818,41` bakiye, `₺1.755,17` günlük zarar (`-%1,86`), L1 eşiğine ~`₺136` mesafe (`TL nakit ₺14,26`, `USD nakit $623,72`) | **Eşik yakınlığı uyarısıdır;** Kill Switch'in sistemden tetiklendiği anlamına gelmez. Gerçek portföy kapsamı/gün başı equity doğrulanmalı. |
| **Tek Pozisyon Ağırlığı** | `MAX_POSITION_WEIGHT = 0.07` (`Core = 0.10`) | Dolar tutarlarının piyasa değeri olduğu varsayımıyla ($1.563,58 toplam): `GOOGL %18,19`, `DDOG %16,39`, `SKHY %13,23`, `META %12,30` (hepsi `> %10`) | **Kalıcı parametre değiştirilmez.** Anlık yoğunluk aşımı şüphesi broker defteri/maliyet/adet mutabakatıyla doğrulanmadan otomatik emir üretilmez. |
| **Sektör Ağırlığı** | `MAX_SECTOR_WEIGHT = 0.25` (GICS 11 ana sektör) | `Communication Services (GOOGL+META) ≈ %30,49`, `Information Technology (DDOG+SKHY) ≈ %29,62` | İki GICS sektörü koşullu hesapta `%25` tavanının üzerinde. |
| **Faktör Konsantrasyonu** | `MAX_FACTOR_WEIGHT = 0.30` | 4 hisse de AI/Bulut/Yarı iletken temasına yakın (`A4-17`) | 60G getiri korelasyonu ve gerçek faktör yükleri hesaplanmadan ihlal kesinleştirilemez. |
| **TL / USD Kur Etkisi** | Sistem yalnızca **USD** bazlı ve ABD borsa evreni (`76.7`, `79.2`) | Portföy özetinde `₺` değerleri de geçiyor (`A4-15`) | FX dönüşüm ve kapsam ayrımı (TL vs USD hesap) netleştirilmelidir. |

---

## 11. TEST, COVERAGE VE DOĞRULAMA ENVANTERİ

Depodaki tüm test iddiaları ve `EK-G.5` üzerindeki bağımsız çalıştırma bulguları **4 aşamalı test kanıtı modeline** göre ayrılmıştır:

1. **Test Sayısı Çelişkisi (`4` / `20` / `24+` / `31`):**
   - `Bölüm 85.1` (`L5948`) ve `EK-E.3.2` (`L6377`): **4** birim testi listeler.
   - `Bölüm 81A.2` (`L5558–5584`): **20** REV-A birim testi şart koşar — ancak bunlardan **`test_min_edge_safety_margin_asymmetric`** (`P50_net < 0.002 → WAIT`) **`EK-G.5`'te HİÇ YOKTUR** (19/20 mevcut).
   - `EK-G` başlığı (`L6870`): **"24+ test"** der.
   - `EK-G.5` gerçek kodu (`L8392–8731`): **31** `def test_` içerir (6 v6.2.1 çekirdek + 19 REV-A + 6 REV-B düzeltme testi).
2. **`BASE_CFG` Fixture Eksikliği (`L8304–8312`):** `BASE_CFG["sat"]["regime_params"]` yalnızca `RISK_ON` ve `RISK_OFF` içerir; `NEUTRAL`, `TRANSITION`, `HIGH_VOLATILITY`, `CRISIS_STRESS` eksiktir (`SellEngine.evaluate` bu rejimlerde `KeyError` fırlatır).
3. **Bağımsız Çalıştırma Sonucu (Sandık/Ortam Gerçeği):**
   - Bu denetim ortamında `pytest` ve `numpy` paketleri kurulu olmadığından, gerçek CI `pytest` yürütmesi **`UNVERIFIABLE`** olarak işaretlenmiştir.
   - `ARFEZ_AI_FINAL_v6.2.1_FINAL.md`'den `/tmp/ekg_check/` altına geçici olarak çıkarılan 7 EK-G modülü üzerinde yalnızca salt-okunur stdlib `numpy`/`pytest` shim'i ile 31 test çalıştırıldığında **`30/31 passed, 1 failed`** sonucu birebir doğrulanmıştır:
     - **Başarısız test:** `test_asymmetric_tpsl_disabled_preserves_v621_outputs` (`AssertionError` — motor `crowding_score=0.30 × 10 = 3.0` ekleyip `20.31`, referans fonksiyon ise `0.0` ile `19.52` üretmektedir).
   - `A4` Claude'un ölçtüğü kapsama oranları (`sell_engine %69 < %90`, `portfolio_state_store %88 < %100`, `pit_guard %46 < %90`, toplam `%74`) **ham test dosyaları ve `coverage.xml` repoda bulunmadığı** için `UNVERIFIABLE` (ikincil bildirim) statüsündedir.
4. **4 Aşamalı Test Kanıtı Özeti:**
   - **Aşama 1 (Dokümanda Test Kodu):** `EK-G.5` içinde 31 statik test var (1 zorunlu test eksik) + `v7` içinde 6 referans blok için 10 unittest tanımı var.
   - **Aşama 2 (Çalıştırma Kanıtı):** Gerçek CI çalıştırma kanıtı YOK. Geçici kopyada `EK-G.5` **30/31** (1 fail); `v7` snippet testleri önceki turda **10/10** (gerçek PostgreSQL değil `FakePgConn`). Walk-forward backtest, 4'lü ablation (`A/B/C/D`) ve 100 örneklemli çıktı regresyonu **HİÇ ÇALIŞTIRILMAMIŞTIR**.
   - **Aşama 3 (Gerçek Repo Entegrasyonu):** **HAYIR** (repoda 0 `.py` dosyası).
   - **Aşama 4 (Canlıya Hazırlık):** **HAYIR** (`PaperTradingGate` geçici bellek içi + kalite formülü hatalı + canlı kilit spec çelişkisi açık).

---

## 12. v7 REFERANS KODLARININ GÜVENLİK VE TAMLIK İNCELEMESİ

`KALANDENETİMLER.md` (`v7`, `@5648d368`) içindeki referans Python kod blokları satır satır denetlendiğinde **6 kritik/yüksek teknik boşluk** tespit edilmiştir:

1. **KS Override İmza Doğrulaması (`OverrideAuthorization`, `L1335–1348`):**
   - *Bulgu:* `verify_ks_override_auth` yalnızca `role == 'RISK_COMMITTEE'`, `auth.ks_event_id == ks_event_id`, `bool(approved_by.strip())` ve `len(signature.strip()) >= 16` kontrolü yapar.
   - *Güvenlik Açığı:* Kriptografik imza doğrulaması (HMAC-SHA256 / Ed25519), PKI/anahtar deposu, zaman aşımı (`expires_at`) ve tekrar saldırısı önleme (`nonce` / tek kullanımlık jti) **yoktur**. Herhangi bir kod parçası `"A" * 16` dizesiyle yetkisiz %50 üstü KS satış kilidini sınırsız kez açabilir.
2. **`FillProcessor` Girdi ve `SELL` Miktar Koruması (`L1522–1665`):**
   - *Bulgu:* `process_fill()` `fill_qty > 0`, `math.isfinite(fill_price) and fill_price > 0`, `commission >= 0` ve `bool` tip reddi **yapmamaktadır** (negatif `fill_qty` ile `SELL` `current_quantity`'yi şişirebilir). `side == 'SELL'` kolunda (L1630–1640) `pos is None` kontrolü ve `if new_q < 0:` koruması yoktur (`pos is None` ise `TypeError` ile çöker; `cur_q < fill_qty` ise negatif pozisyon miktarı yazar). Ayrıca `L1664` `UPDATE outbox ... WHERE decision_id = ?` yerine `internal_order_id` kullanmalıdır ve `L1615` `INSERT INTO positions` DDL'i `EK-G.2` zorunlu kolonlarıyla (`entry_time`, `initial_stop`) uyumsuzdur.
3. **`CashLedger` Shortfall Kalıcı Kilit Riski (`L842–1005`):**
   - *Bulgu:* `process_buy_fill` (`L943–950`) nakit açığında `cash_shortfalls(resolved=0)` kaydedip `system_flags` içine `ks_restricted='1'` ve `reconciliation_required='1'` yazar; `reserve_for_pending_buy` (`L911`) `ks_restricted == '1'` iken tüm yeni alımları reddeder.
   - *Eksik:* `CashLedger` sınıfında açığı kapatan, broker nakit mutabakatını doğrulayan, RBAC onaylı `resolve_shortfall()` ve bayrak sıfırlama (`ks_restricted='0'`, `reconciliation_required='0'`) akışı **yoktur**. Bir kez tetiklenen shortfall manuel SQL müdahalesi olmadan kalıcı kilit (deadlock) üretir.
4. **AL Sizing `ASYMMETRIC_EDGE` & `Effective_RR_Net` Çift Düşme Hatası (`L114, L196, L203`):**
   - *Bulgu (DOĞRULANDI — YENİ P0 HATA):* `al_step_10_11` (`L196`) `p50_net = (target_effective - entry - c_round_trip) / entry` hesabında `target_effective = Target_raw - TP_offset` kabulünü doğru kullanır. Ancak 7 satır aşağıda (`L203`) çağrılan v7 `compute_effective_rr_net` (`L114`) **`reward_net = (target_effective - tp_offset) - entry - c_round_trip`** yazmaktadır!
   - *Etki:* `tp_offset` hedef fiyattan **iki kez düşülmektedir** (`Target_raw - 2 * TP_offset`); ayrıca REV-B `79.2` L4621'deki `Target_blended = f_front * target_effective + (1 - f_front) * Target_raw` ağırlıklandırması yok sayılmaktadır. Bu hata geçerli AL sinyallerini yanlış `EFFECTIVE_RR_INSUFFICIENT` ile reddeder.
5. **`OutboxWorker` Idempotency ve `DEAD_LETTER` Yan Etkisi (`L1032–1235`):**
   - *Güçlü Yan:* `idempotency_key = f'arfez-{decision_id}'`, retry/stale öncesi `get_order_by_client_id`, `_safe_transition` ikincil kurtarma, `UNKNOWN_NEEDS_RECONCILIATION` ara durumu.
   - *Kalan Risk:* `DEAD_LETTER` geçişinde (`L1217`) `UPDATE positions SET status = 'HOLD'` yazılmakta; pozisyon daha önce `ACTIVE_TRIMMED_25/50/75` idiyse eski trim durumunu kaybetmektedir (`prev_status` saklanmalı veya yalnızca `PENDING_EXECUTION` bayrağı temizlenmelidir).
6. **`DBAdapter` PostgreSQL / SQLite Uyumu (`L809–840`):**
   - *Güçlü Yan:* Tüm SQL stringleri tek tırnaklı (`'PENDING'`), `BEGIN IMMEDIATE` (SQLite) ve `conn.transaction()` (psycopg) ayrımı yapılmış.
   - *Kalan Risk:* `sql.replace('?', '%s')` metin içi `?` işaretlerine karşı kırılgan (parametreli AST/placeholder gerektirir); ve daha önemlisi **gerçek PostgreSQL sunucusunda (`psycopg`/`pg`) hiç çalıştırılmamıştır**, yalnızca `FakePgConn` mock ile test edilmiştir.

---

## 13. TEKİLLEŞTİRİLMİŞ NİHAİ BULGU ENVANTERİ

Tüm kaynaklardan (`CHAD`, `KALANDENETİMLER.md` v7, `A3`, `A4`, `Qwen`, `Z.ai`, `A0–A7`, bağımsız denetim) tekilleştirilmiş, çakışmasız **32 maddelik tekil envanter**:

| ID | Başlık | Kaynak | Referans | Kanıt | Öncelik | Durum | Etkilenen modül | Çözüm | Test | Bağımlılık |
|---|---|---|---|---|---|---|---|---|---|---|
| **V8-01** | Gerçek Python kod tabanı & DB şeması yok (`0 .py`) | Bağımsız, `CHAD` | GitHub `@5648d368`, `Bölüm 82`, `EK-E.3.2` | S1+S2 | **P0** | **`OPEN`** | Tüm 13 modül + `tests/` | `arfez/core/`, `config/`, `schemas/`, `tests/` gerçek `.py` olarak oluştur | CI `pytest` + import smoke | — |
| **V8-02** | 7 çekirdek modül (`pit_store`, `risk`, `audit`, `scoring`, `backtest`, `forecast`, `execution`) yok | `Z-18/19/23`, `CHAD`, `v7` | `EK-E.3.2` L6365–6371, `Bölüm 82` | S1 | **P0** | **`OPEN`** | AL, Risk, PIT, Audit, Backtest | Modülleri KISIM VI + v7 güvenlik düzeltmeleriyle implemente et | Modül birim + entegrasyon | V8-01 |
| **V8-03** | `LIVE_EXECUTION_ALLOWED` şartname kilit çelişkisi | `v7` 6.10, `A4-08` | `Spec` L42, 3761 vs 3764, 3806, 5946 | S1+S2 | **P0** | **`OPEN`** | `gates.py`, `execution_adapter.py`, Spec | Gate yalnız `UNLOCK_READY` önersin; canlı kilit yalnız imzalı AuthService + `LIVE_EXECUTION_ALLOWED` runtime kontrolüyle | Yetkisiz canlı emir ret testi | V8-02 |
| **V8-04** | v7 `compute_effective_rr_net` `tp_offset` çift düşüm hatası + `A5`/`79.2` eski formül | Bağımsız, `Z-11` | `v7` L114, L203; `Spec` L4621 vs 4763; `A5` L405 | S1+S2 | **P0** | **`OPEN`** | `scoring_engine.py`, `sell_engine.py`, Spec `79.2`, `A5` | Tek kanonik `Target_blended` + `c_round_trip` formülü kullan; `v7` `(target_effective - tp_offset)` çift düşümünü kaldır | Ölçek & maliyet & `f_front` regresyon | V8-01 |
| **V8-05** | `CashLedger` shortfall recovery/deadlock eksikliği + `EK-G` sermaye defteri yokluğu | Bağımsız, `Z-01/02/05`, `v7` 7.2 | `v7` L842–1005; `EK-G.2/4c` L8238 | S2 | **P0** | **`PARTIALLY_FIXED`** | `portfolio_state_store.py`, `CashLedger`, `pipeline.py` | v7 `CashLedger` + `cash_shortfalls` + RBAC'li `resolve_shortfall()` ve flag temizleme ekle; `freed_cash` gerçek doluma bağla | Shortfall→kilit→mutabakat→çözme testi | V8-01 |
| **V8-06** | `OverrideAuthorization` kriptografik imza, PKI, TTL ve nonce/replay yokluğu | Bağımsız, `v7` 7.5.2 | `v7` L1335–1348 | S2 | **P0** | **`OPEN`** | `risk_engine.py`, `audit_trail.py` | HMAC/Ed25519 imza doğrulama + `expires_at` + tek kullanımlık `nonce` store zorunlu kıl | Sahte imza, süresi dolmuş ve replay ret testi | V8-02 |
| **V8-07** | `FillProcessor` girdi doğrulama, `SELL` negatif miktar/`None` koruması ve `outbox` `order_id` eşleşmesi | Bağımsız, `v7` 7.8 | `v7` L1522–1665, `EK-G.2` | S2 | **P0** | **`PARTIALLY_FIXED`** | `execution_adapter.py`, `portfolio_state_store.py` | `fill_qty>0`, `isfinite/pos` fiyat, `new_q<0` ret, `pos is None` guard, `WHERE internal_order_id = ?`, DDL birleştirme | Negatif qty, over-sell, NaN, çoklu emir testi | V8-05 |
| **V8-08** | Kill Switch `RESTRICTED`/`TRIGGERED` rejim override `EK-G.3`'te yok + `80.4` tablo çelişkisi | `A4-05`, `Z-07`, `v7` | `EK-G.3` L7772, `Spec` L5248–49 vs L6636–58 | S1+S2+S3 | **P0** | **`OPEN`** | `sell_engine.py`, Spec `80.4` | `evaluate()` içinde `kill_switch_regime_override` uygula; `80.4` tablosunu `EK-F` (`M=3.5/4.0, α=0.55/0.50`) ile düzelt | 5 KS durumu × rejim override testi | V8-01 |
| **V8-09** | `OutboxWorker` + `DBAdapter` gerçek PostgreSQL doğrulaması eksikliği ve `DEAD_LETTER` statü ezmesi | Bağımsız, `v7` 7.3 | `v7` L809–840, L1032–1235 | S2 | **P0** | **`PARTIALLY_FIXED`** | `execution_adapter.py`, `db_adapter.py` | Gerçek PostgreSQL (Docker/CI) üzerinde `SKIP LOCKED` testi yap; `prev_status` koru; literal `?` güvenli SQL | PG entegrasyon + concurrent claim + DLQ testi | V8-01 |
| **V8-10** | `audit_trail.py` ve 29 eksik audit alanı; `INSERT OR REPLACE` + değiştirilebilir log | `A4-08`, `Z-06`, `v7` 6.4 | `EK-F` L6766–99, `EK-G.2` L7050 | S1+S2 | **P0** | **`OPEN`** | `audit_trail.py`, `portfolio_state_store.py` | Append-only + hash-zincirli `audit_trail` tablosu + 34 zorunlu `EK-F` alanı; `SatDecision` kalıcılaştır | Append-only & hash doğrulama testi | V8-02 |
| **V8-11** | `front_run_tp_executed` kilidinin satış gerçekleşmeden (`evaluate()`'te) yanması | `A4-03`, `Z-03` | `EK-G.3` L7937, L7966–71 | S2+S3 | **P1** | **`OPEN`** | `sell_engine.py`, `pipeline.py` | Kilidi `evaluate()` yerine yalnızca gerçek dolum (`FillProcessor` / `apply_execution`) sonrası yaz | `qty=1/3` ve iptal/kısmi dolum kilit testi | V8-07 |
| **V8-12** | `evaluate`/`upsert`/`apply_execution` atomik olmama & `pipeline.py` hata yönetimi yokluğu | `A4-09/10`, `Z-04` | `EK-G.4c` L8221–8235 | S2+S3 | **P1** | **`OPEN`** | `pipeline.py`, `portfolio_state_store.py` | Karar + outbox + state güncellemesini tek `DBAdapter.transaction()` içinde tut; `HOLD`da gereksiz upsert yapma | Kesinti/rollback & eksik alan testi | V8-09 |
| **V8-13** | `intraday_breach_count` bar bazlı idempotency olmaması | `A4-04`, `Z-10` | `EK-G.3` L7395–7422 | S2+S3 | **P1** | **`OPEN`** | `sell_engine.py`, `PositionState` | Timestamp yerine `bar_id`/`trading_date` bazlı tekilleştirme uygula | Aynı barda 2× `evaluate` retry testi | V8-01 |
| **V8-14** | Data Sanity Guard fiyat sıçrama & `md['available_at']` PIT kontrolü eksikliği | `A4-07`, `Z-15` | `EK-G.3` L7672–7695 | S2+S3 | **P1** | **`OPEN`** | `sell_engine.py`, `pit_guard.py` | `md["available_at"] <= now` ve günlük `>Xσ`/bölünme sıçrama kontrolü ekle (`HOLD + SAT_DATA_WARNING`) | `VALID` + %50 drop & gelecek `available_at` testi | V8-01 |
| **V8-15** | `test_asymmetric_tpsl_disabled_preserves_v621_outputs` fail (`20.31 != 19.52`) + `crowding×10` magic number | `A3-02`, `A4-01`, `Z-14`, `Qwen` | `EK-G.3` L7576, `EK-G.5` L8375, L8459 | S2+S3 | **P1** | **`OPEN`** | `sell_engine.py`, `EK-F`, `tests/` | `crowding_contribution_multiplier` değerini `EK-F`'e ekle veya `78A.8`'e göre referansı/motoru eşitle | `test_asymmetric_tpsl_disabled_preserves_v621_outputs` PASS | V8-01 |
| **V8-16** | `test_min_edge_safety_margin_asymmetric` eksikliği + 100 örneklemli çıktı regresyon boşluğu | `A3-03`, `Z-17`, `v7` | `Spec` L5575, L5590; `EK-G.5` L8723 | S1+S2 | **P1** | **`OPEN`** | `tests/test_sat_v621.py`, `scoring_engine.py` | Eksik testi yaz; `decision_hash` ve regresyon testinde `action, Q_final, stop, reasons, conf` doğrula | 100/100 çıktı alanı regresyon testi | V8-02 |
| **V8-17** | Walk-Forward Backtest & 4'lü Ablation (`A/B/C/D`) hiç çalıştırılmadı | `CHAD`, `A3`, `v7` | `Bölüm 81`, `81A`, `EK-G` | S1 | **P1** | **`OPEN`** | `backtest_engine.py` | 9IS/3OOS + gap cezalı dolum + PBO/DSR ablation paketini çalıştır | Ablation kabul matrisi (81A.4) | V8-02 |
| **V8-18** | `PaperTradingGate` bellek içi kalıcılık + kalite metriği (`1-score/200`) + `max_signals=100` belirsizliği | `A3-01`, `A4-02`, `Z-08` | `EK-G.4b` L8129–66, `EK-G.4c` L8236 | S2+S3 | **P1** | **`OPEN`** | `gates.py`, `pipeline.py`, `Spec` 85.1 | Gate'i SQLite'ta kalıcı yap; `1-score/200` ve 100 üst sınır kuralını spec'te netleştir | Restart + yüksek skorlu TRIM + 101 sinyal testi | V8-03 |
| **V8-19** | `WATCH` stop daraltma (`M×0.80`) ve `pos.status='WATCH'` kalıcılaşmaması | `A4-05`, `Z-13` | `EK-G.3` L7960–61, `EK-G.2` L6996 | S2+S3 | **P2** | **`OPEN`** | `sell_engine.py`, `portfolio_state_store.py` | `WATCH` durumunda `eff_m * 0.80` (monoton `max()`) ve `pos.status = "WATCH"` uygula | WATCH stop sıkılaşma & status kalıcılık testi | V8-01 |
| **V8-20** | `±3` histerezis bandının `EK-G.3`'te uygulanmaması | `Z` / `A3` / `v7` | `Spec` L3841, L4139; `EK-G.3` L7949–62 | S1+S2 | **P2** | **`OPEN`** | `sell_engine.py` | Önceki aksiyon eşiği + `HYSTERESIS_BAND (3)` kontrolünü `evaluate()`'e ekle | Score 70→68→62 geçiş histerezis testi | V8-01 |
| **V8-21** | `EOD` modunda `liquidity_confidence_level = "INFERRED"` hatası | `A4-06`, `Z-16`, `Qwen` | `Spec` L5109 vs `EK-G.3` L7814–21 | S1+S2+S3 | **P2** | **`OPEN`** | `sell_engine.py` | `data_mode == "EOD"` ve `wick_pct is None and spread_pct is None` ise her zaman `"UNKNOWN"` ata | `EOD` + `wick=None, spread=None` testi | V8-01 |
| **V8-22** | `BASE_CFG` yalnızca 2 rejim tanımlıyor; 4 rejimde `KeyError` riski | `A4-10/12`, `Z-17` | `EK-G.5` L8304–12, `EK-G.3` L7772 | S2+S3 | **P2** | **`OPEN`** | `tests/`, `sell_engine.py` | `BASE_CFG`'ye 6 rejimi ekle; eksik rejimde güvenli hata/fallback ekle | 6 rejim parametrize test | V8-01 |
| **V8-23** | `PositionState` (`12/6/4`) & `SatDecision` (`17/9/11`) şema uyumsuzluğu | `v7` 6.2–6.3, `Z-01` | `Spec` 80A.1, 77A vs `EK-G.2/3` | S1+S2 | **P2** | **`OPEN`** | `schemas/`, `portfolio_state_store.py`, `sell_engine.py` | Tek kanonik alan adları ve tam alan setiyle Spec ↔ Kod eşleştir | Şema sözleşme doğrulama testi | V8-01 |
| **V8-24** | Eksik teslimatlar: `A1 JSON`, `A4` ham scriptler, `A3` ana rapor, `A2` 1. tur & canlı makro | `CHAD`, Bağımsız | Depo envanteri, `CHAD` §1–2 | S1 | **P2** | **`OPEN`** | Araştırma & QA arşivi | Eksik dosya/raporları repoya teslim et veya kapsam dışı işaretle | Dosya varlık kontrolü | — |
| **V8-25** | `A1` Kimi sayım (`29/13/3` vs `27/11/7` vs `43` vs `26/11/8`), `ACHR`/`RUN`/`ACCV`/`BWA` ve `42` vs `45` mutabakatsızlığı | `A4-14a`, `CHAD`, Bağımsız | `KIMI_CALISMASI` başlık, §6, §15, §17, §21 | S1 | **P2** | **`OPEN`** | `A1` Kimi raporu, Evren listesi | 46 tekil evren üzerinden tüm sayım ve güven sınıflarını yeniden eşleştir | Evren küme `diff == ∅` kontrolü | V8-24 |
| **V8-26** | `GOOGL` SEC 8-K, `SKHY` SEC F-1/20-F (ADS/EPS), `TE`/`NATL` kimlik & `DDOG` Q3 doğrulaması | `A4-14c/d`, `CHAD` | `KIMI` §5, `CLOUDE` §3.2 | S4 | **P2** | **`OPEN`** | `A1` Kimi veri katmanı | Birincil SEC dosyalarından EPS/ADS ve Q3 tutarlarını çekerek netleştir | PIT tarihli SEC referans kaydı | — |
| **V8-27** | Şartname hijyeni (`0.64`, `TRIM_75_THRESHOLD=92`, `R_max`/`0.95` kalıntıları, `%73`, `77A` α=0.80 & collar, `86.2` `tc_util`) | `A4-13`, `Z-21`, Bağımsız | `Spec` L3914, 4046, 4100, 4140, 4182, 6073, 6690 | S1 | **P2** | **`OPEN`** | `ARFEZ_AI_FINAL_v6.2.1_FINAL.md`, `A6` | Ana şartname REV-C/v8.0 düzeltme paketiyle 12 maddeyi tekilleştir | Şartname lint & tekil parametre kontrolü | — |
| **V8-28** | `TRIM_25` cooldown çelişkisi (`1` vs `5` iş günü) + `80A.6` yorum (`15 vs 24` kolon, `OPEN` vs `HOLD`, iş günü) | Bağımsız, `v7` | `Spec` L3876, 5363, 6711 vs L4192, 5338, 5432–55 | S1 | **P3** | **`OPEN`** | `Spec` 80A.2/80A.6, `77A` JSON, `A6` | `80A.2` ve `77A` JSON'u `1` iş gününe çek; `80A.6` imzasını `EK-G.2` ile güncelle | Cooldown gün sayısı testi | V8-27 |
| **V8-29** | `PYRAMID_CANDIDATE` etiketi Bölüm 77 matrisinde tanımsız + `EK-G.3` magic number'lar (`0.999`, `1.15`, `0.015`, `50M`, `100-score*0.5`) | `Z-12`, `A4-11`, `v7` 6.5–6.7 | `EK-G.4c` L8197, `EK-G.3` L7838, 7921–28, 8002 | S1+S2 | **P3** | **`OPEN`** | `pipeline.py`, `sell_engine.py`, `EK-F`, `Spec` 77 | `PYRAMID_CANDIDATE`'i ya Bölüm 77'ye ekle ya `BUY_CANDIDATE(PULLBACK)` üret; magic number'ları `EK-F`'e taşı | Etiket & `thresholds.yaml` kapsam testi | V8-27 |
| **V8-30** | `EK-E.3.2`, `A0` ve `A7` görev belgelerindeki yanlış `IMPLEMENTED` ve `portfolio_state_store`/`sell_engine` uyumsuzluğu | Bağımsız | `EK-E.3.2` L6372–77, `A0` L336–37, `A7` L20–25 | S1 | **P3** | **`OPEN`** | `EK-E.3.2`, `A0`, `A7`, `Kontrol Raporu` | Gerçek repo `.py` ve test kanıtı gelene kadar tüm EK-G modüllerini `SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED` yap | Belge statü denetimi | V8-27 |
| **V8-31** | `CLOUDE` (`A4` vs `A7` Red Team) ve `A0–A7` "ajan vs modül" terminoloji belirsizliği | `A4-16`, `Kontrol Raporu` | `CLOUDE` L7, `Kontrol Raporu` §4.1–4.2 | S1 | **P3** | **`OPEN`** | `A0–A7` görev belgeleri, `CLOUDE_PROMPT` | `A5–A7`'yi kesin olarak `MODÜL GRUBU` etiketle; `A4` Red Team rolünü netleştir; Risk Komitesi yetki matrisi ekle | Doküman şema kontrolü | — |
| **V8-32** | Mevcut portföy yoğunluğu (`> %10` hisse, `> %25` sektör, `-%1,86` L1 yakınlığı) gerçek hesap mutabakatı | `CHAD` §9, `A4-17` | `CHAD` L380–425 | S1 | **P1** *(operasyonel)* | **`OPEN`** | Portföy defteri / `MANUAL_PORTFOLIO` | Gerçek hisse adedi, maliyet bazı, TL/USD kapsamı ve 60G korelasyon matrisini mutabık hale getir | Broker ekstresi mutabakatı | — |

---

## 14. KARAR VE AKSİYON MATRİSİ

| Karar | İlgili Kalemler (Envanter ID & Kapsam) | Gerekçe |
|---|---|---|
| **`KEEP`** | Tüm 6 Faz 1 güvenlik kilidi (`PHASE_1_CORE_ONLY=True`, `LIVE_EXECUTION_ALLOWED=False`, vb.); `GROK` GICS 11 + 2 alt sektör düzeltmesi; `v7` 4 aşamalı test kanıtı ayrımı; `EK-G.1` `pit_guard` temel zaman filtresi | Güvenlik sınırı ve doğrulanmış yapısal ilkeler eksiksiz korunmalıdır. |
| **`FIX`** | **V8-03** (Canlı kilit spec çelişkisi), **V8-04** (`v7` `tp_offset` çift düşümü & `A5`/`79.2` `Effective_RR_Net`), **V8-05** (`CashLedger` deadlock + `freed_cash`), **V8-06** (`OverrideAuthorization` PKI/HMAC/nonce/TTL), **V8-07** (`FillProcessor` girdi/SELL guard + `order_id`), **V8-08** (KS rejim override + `80.4`), **V8-11..15** (`front_run_tp`, atomik tx, collar bar idempotency, Data Sanity Guard, `crowding×10` test fail), **V8-18..23**, **V8-25**, **V8-27..30** | Doğrudan üretim riski veya şartname/kod çelişkisi oluşturan hatalardır. |
| **`COMPLETE`** | **V8-01** (Gerçek Python proje ağacı & `thresholds.yaml`), **V8-02** (7 eksik modül: `pit_store`, `risk_engine`, `audit_trail`, `scoring_engine`, `backtest_engine`, `forecast_engine`, `execution_adapter`), **V8-16** (`test_min_edge_safety_margin_asymmetric` + 100 çıktı regresyonu), **V8-17** (Walk-Forward + 4'lü ablation), **V8-24** (`A1 JSON`, `A4` ham test scriptleri), **V8-26** (SEC birincil 8-K & F-1/20-F doğrulaması), **V8-32** (Portföy mutabakatı) | Sistem şu an doküman ve prototip düzeyinde olduğundan eksik parçalar tamamlanmadan `IMPLEMENTED_TESTED` statüsüne geçilemez. |
| **`ADD`** | `CashLedger.resolve_shortfall()` RBAC'li açma akışı (**V8-05**); `OverrideAuthorization` `nonce`/`expires_at`/HMAC (**V8-06**); `md["available_at"]` + fiyat sıçrama guard (**V8-14**); `Risk Komitesi Yetki Matrisi` ve `A5–A7` modül grubu etiketi (**V8-31**) | Güvenlik ve operasyonel kilitlenmeyi (deadlock) önleyen zorunlu eklemeler. |
| **`REMOVE`** | `Spec 79.2` L4763 eski `Effective_RR_Net` formülü (**V8-04**); `76.11.6` `0.64` hatalı payda (**V8-27**); `76.11.2 / 77A / 79A.2 / 85.1` içindeki kaldırılmış `R_max %20/%40` ve `0.95` kalıntıları (**V8-27**); `EK-G.2` `INSERT OR REPLACE` (**V8-10**) | Birden fazla aktif tanım bırakarak İlke 2'yi ihlal eden kalıntılar temizlenmelidir. |
| **`DEFER`** | Faz 2 modülleri (`ENABLE_S_VOLUME_INST`, `ENABLE_S_VALUATION`, `ENABLE_CAPITAL_ROTATION`), `ENABLE_ASYMMETRIC_TPSL`, `Short` pozisyon desteği, `Kelly` boyutlandırma, `BIST` cross-market (`76.10`) | Tüm Faz 1 ve P0 kapıları + 4'lü ablation (`81A`) + Paper Trading Gate (`85.1`) kapanana kadar ertelenmelidir. |
| **`VERIFY`** | **V8-09** (Gerçek PostgreSQL sunucusunda `OutboxWorker` `FOR UPDATE SKIP LOCKED` testi); **V8-17** (Gerçek OHLCV + survivorship-free evren ile Backtest/Ablation); **V8-18** (`PaperTradingGate` kalibrasyon ve 75 sinyal simülasyonu); **V8-26** (`GOOGL` Q3, `DDOG` Q3, `SKHY` ADS/EPS birincil SEC teyidi); **V8-32** (Kullanıcı gerçek portföy ekstresi & korelasyon hesabı) | Mock veya ikincil rapor düzeyinde kalmış noktaların gerçek ortam/birincil kaynakla doğrulanması. |

---

## 15. v8.0 YOL HARİTASI VE FAZ GEÇİŞ ÖN KOŞULLARI

1. **Faz 0 — Şartname & Referans Hijyeni (Kodlamadan Önce Zorunlu):**
   - `V8-03`, `V8-04`, `V8-08` (`80.4`), `V8-27`, `V8-28`, `V8-29`, `V8-30`, `V8-31` maddelerini tek tutarlı şartname revizyonunda (`v6.2.1-REV-C`) kapatın.
   - `KALANDENETİMLER.md` v7 içindeki `compute_effective_rr_net` çift `tp_offset` düşümünü, `OverrideAuthorization` imza/nonce açığını, `CashLedger` shortfall recovery eksiğini ve `FillProcessor` `SELL`/input guard açıklarını düzeltin.
2. **Faz 1 — Çekirdek Gerçek Depo İnşası (P0/P1 Kod Kapısı):**
   - GitHub deposunda gerçek `arfez/`, `config/thresholds.yaml`, `schemas/`, `tests/` ağacını oluşturun.
   - 7 eksik modülü (`pit_store`, `risk_engine`, `audit_trail`, `scoring_engine`, `backtest_engine`, `forecast_engine`, `execution_adapter`) ve güncellenmiş `EK-G` modüllerini tek bir atomik mimaride (`DBAdapter` + `OutboxWorker` + `CashLedger` + `FillProcessor` + `PortfolioStateStore`) birleştirin.
   - **Çıkış Kapısı:** Tüm `31 + 1` (`test_min_edge_safety_margin_asymmetric`) + v7 güvenlik testleri gerçek CI `pytest` altında `%100 PASS`, `Bölüm 82` coverage hedefleri tutturulmuş ve gerçek PostgreSQL üzerinde doğrulanmış olmalıdır (`PHASE_1_CORE_ONLY = True`, `LIVE_EXECUTION_ALLOWED = False` korunarak).
3. **Faz 2 — Araştırma Mutabakatı & Walk-Forward / Ablation Kapısı:**
   - `A1` evreni (`41` vs `42` vs `45` vs `46`) ve SEC birincil verilerini mutabık hale getirin; portföy yoğunluğu (`V8-32`) ve `A1 JSON` / `A4` script arşivini tamamlayın.
   - `81A` 4'lü walk-forward ablation (`A/B/C/D`), `100/100` tam çıktı regresyonu ve `MaxDD <= %20`, `PF >= 1.25`, `PPR >= 0.60`, `PBO < 0.50`, `DSR >= 0` koşullarını gerçek PIT veriyle kanıtlayın.
4. **Faz 3 — Paper Trading Gate & Canlı Kilit Değerlendirmesi (En Erken 6 Ay / 75 Sinyal Sonrası):**
   - Kalıcı SQLite/PostgreSQL `PaperTradingGate` üzerinde `50–100` benzersiz sinyal (`hedef ≥ 75`), revize edilmiş kalite metriği, `audit_ok = True`, `Kill Switch == NORMAL` ve PKI-imzalı Risk Komitesi yetkisi olmadan `LIVE_EXECUTION_ALLOWED` asla `True` yapılamaz.

---

## 16. DENETİM SINIRLARI, DOĞRULANAMAYAN ALANLAR VE AÇIK SORULAR

### Denetim Sınırları
- Şartname, görev belgeleri, ajan raporları, GitHub deposu ve `/app/applet` proje dizini üzerinde hiçbir yazma/değiştirme işlemi yapılmamıştır.
- Gerçek zamanlı borsa/SEC/FRED terminali ve kullanıcı broker ekstresi bu oturumda bulunmadığından yeni canlı finansal veri çekilmemiştir.
- Konteynerde `pytest` ve `numpy` paketleri kurulu olmadığından, `EK-G` test kontrolü `/tmp` altında geçici stdlib shim ile yapılmıştır; gerçek CI `pytest` ve gerçek PostgreSQL sunucu testleri **yürütülememiştir**.

### Doğrulanamayan Alanlar (`UNVERIFIABLE`)
1. Gerçek Python uygulama kodunun çalışma zamanı davranışı ve `Bölüm 82` kod kapsamı oranları (gerçek `.py` dosyaları ve `A4` ham test/coverage çıktıları yok).
2. `v7` `DBAdapter` ve `OutboxWorker`'ın gerçek PostgreSQL sunucusunda (`FOR UPDATE SKIP LOCKED`, eşzamanlı worker yarış durumu) davranışı (`FakePgConn` ile kısıtlı).
3. `A1` kapsamındaki `GOOGL` (birincil SEC 8-K), `DDOG` (Q3), `SKHY` (SEC F-1/20-F ADS oranı & EPS), `DPC`/`ALH`/`YARW`/`BCBP` finansalları ve `A2` 13 sektör getiri/akış sıralaması.
4. `A/B/C/D` walk-forward ablation, `TP Fill Rate ≥ %85` ve mevcut 4 hisseli portföyün gerçek adet/maliyet/60G korelasyon metrikleri.

### v8.0 Öncesi Proje Sahibinden Yanıt Bekleyen Açık Sorular
1. **Canlı Kilit Mimarisi:** `LIVE_EXECUTION_ALLOWED` statik konfigürasyon kilidi olarak mı kalacak (`L42`), yoksa ayrı bir `AuthorizationService`'in okuyacağı runtime izin tablosuyla mı ayrılacak (`L5946`)?
2. **`PaperTradingGate` Kalite Formülü & Üst Sınır:** Meşru yüksek riskli SAT sinyallerini (`Exit_Risk_Score > 60`) cezalandıran `1 - Exit_Risk_Score/200` formülü yerine hangi kalite metriği benimsenecek ve `> 100` sinyal durumunda pencere (`rolling 100` mü, sert hata mı) nasıl çalışacak?
3. **Resmî Hisse Evreni (`41` vs `42` vs `45` vs `46`):** Güncel izleme listesindeki 42 sembol mü yoksa `A1`'deki 41/45 sembol mü tek kanonik evrendir; `$5` altı (`ACHR`, `TE`) ve belirsiz kimlikler (`NATL`, `TE`) evrenden çıkarılacak mı?
4. **Risk Komitesi & PKI Yetki Yapısı:** `OverrideAuthorization` ve `committee_approved` için gerçek kriptografik imza doğrulama anahtarı (HMAC/Ed25519), TTL ve `CashLedger.resolve_shortfall()` açma prosedürü kime/hangi role bağlanacak?
5. **`crowding_score × 10` ve `TRIM_25` Cooldown Kararı:** `crowding_score × 10` katsayısı `EK-F`'e eklenip `78A.4`'e mi yazılacak yoksa kaldırılacak mı? `TRIM_25` cooldown süresi tüm belgelerde kesin olarak `1` iş günü mü (`76.11.4`/`EK-F`) yoksa `5` iş günü mü (`80A.2`) sabitlenecek?
