# ARFEZ AI v7.0 — GLOBAL MARKET EARLY WARNING & SİSTEMİK RİSK ÇÖZÜMÜ: 6 AJAN KONSOLİDE NİHAİ ARAŞTIRMA VE MİMARİ RAPORU

**Belge Kimliği:** `ARFEZ_AI_v7.0_EARLY_WARNING_KONSOLIDE_RAPORU`  
**Tarih:** 11 Aralık 2026  
**Kanonik Referans:** `ARFEZ_AI_v7.0.md` (`ArfezAI/ARFEZ_AI_v6.2.1_FINAL`, dal: `main`, KISIM VI Bölüm 74–87, EK-E/F/G/L/M/N)  
**Konsolidasyon Kapsamı:** GitHub `ArfezAI/ARFEZ_AI_v6.2.1_FINAL` (`main`) deposundaki 6 uzman tasarım/araştırma dosyasının eksiksiz, kayıpsız birleştirilmesi, çelişki çözümü ve A0 mimari sentezidir.  
**Statü Beyanı:** `BAĞIMSIZ MİMARİ ARAŞTIRMA VE KONSOLİDASYON — BACKTEST_NOT_EXECUTED`. Kod yazılmadı, `ARFEZ_AI_v7.0.md` değiştirilmedi, canlı emir yetkisi yoktur (`LIVE_EXECUTION_ALLOWED: false`, `AUTO_EXECUTE_DEFAULT: false`). Tüm sayısal ağırlık ve eşikler kalibrasyon ve proje sahibi onayı (`OWNER_DECISION_REQUIRED`, `null == LOCKED`) bekleyen başlangıç **[HİPOTEZ]** değerleridir.

---

## KAYNAK ENVANTERİ VE EPİSTEMİK ETİKETLER

| # | GitHub Dosya Adı *(Birebir)* | Uzman / Kaynak | Boyut / Satır | Git SHA-1 | Öne Çıkan Mimari Odak |
|---|---|---|---|---|---|
| 1 | `DUZELTEM_CLOUDE_ARFEZ.md` | **Claude** | `39.687 B` / `455` | `bb434101bfd1e1c84e5729138453ac4ab7c8bdb5` | `E1–E11` şartname denetimi, `S_Regime 16.13p` matematik kanıtı, `G` vs `P/M/E` aile kapısı, `PORTFOLIO_STRESS_CAP_PCT = 0.08` Euler `∂L/∂w_i`, anti-stagnation, eksik veri asimetrisi, basit kıyas kuralı ve `leave-one-crisis-out` |
| 2 | `DUZELTME_GOOGLE_ARFEZ.md` | **Google** | `62.528 B` / `393` | `79257b410dedc9052ca9a5eb5e738a9912c7ac0d` | `Bölüm 38.3 #6` vs `61.16` iç çelişki tespiti, FRED 3-yıl ICE OAS sınırı & `ALFRED` vintage zorunluluğu, `T10Y2Y` un-inversion bayrağı, Kritzman `Absorption Ratio (ΔAR)`, `EWMA λ=0.94 + PC1`, `Z_vel >= 3.5` bypass, `STABILIZATION_WATCH → RE_ENTRY_PHASED`, Eylül 2019 Repo vakası |
| 3 | `DUZELTME_GEMINI_ARFEZ.md` | **Gemini** | `42.004 B` / `434` | `75cf9489844f119b6ee7df6b93c3254428231e1f` | `GMR/FSM/MSR` %25/%45/%30 ağırlıkları, `EMA_3`, `M_confirm` (0.85/1.00/1.15), `MCTR_i` kümeleme kırpımı, `BULGU-007` (`S_macro`/`S_cross_asset`) besleme haritası, `<$10.000` küçük portföy & `$1.50` Midas komisyon kuralı, `10.12.2026` somut portföy (`GOOGL/DDOG/META/SKHY/ASELS`) entegrasyonu |
| 4 | `DUZELTME_CHADGPT_ARFEZ.md` | **ChatGPT** | `43.111 B` / `590` | `6cf429de6b1c66c531362f7a15d66fbc3adbc8a2` | `2.1` vs `2.2` (`SPECIFIED_NOT_IMPLEMENTED` / `EK-L` uygulama statüsü), 5 alan (`15/25/20/20/20`), Robust `Z` (`0.50L + 0.30Δ + 0.20P`), BIS `Credit/GDP` & `DSR`, Nisan 2026 FRED 3-yıl OAS sınırı teyidi, 3 aşamalı `REENTRY_OBSERVATION / PARTIAL / NORMAL` |
| 5 | `DUZELTME_QWEN_ARFEZ.md` | **Qwen** | `22.199 B` / `234` | `4e08215870d69f10c2df06b86a78851d335f0bbd` | 4 katmanlı lead-lag zaman ufku (3–6ay / 1–3ay / 1–4hf / teyit), 60g PCA faktör çıkarımı, LLM makro çıkarım yasağı, "Trend + Breadth" bear-trap önlemi *(not: Chandelier daraltma ve veri maliyeti hataları Bölüm 12'de ayıklanmıştır)* |
| 6 | `DUZETLEM_GROK_ARFEZ.md` | **Grok** | `20.387 B` / `267` | `540f5919ded90e6ec60323031bfa54f4156598c7` | Özlü 4 durumlu kavramsal sentez, `Σ(skor×ağırlık)×süreklilik×kalite` çarpımsal yapı, tek-gün/tek-alan yasağı, salt öneri ve audit trail disiplini |

**Epistemik Etiket Sözlüğü:**
- **`[ŞARTNAME]`**: Doğrudan `ARFEZ_AI_v7.0.md` metninde doğrulanmış kanonik hüküm veya satır referansı.
- **`[DOĞRULANMIŞ_BULGU]`**: Birden fazla raporun şartname veya kurumsal veri dokümantasyonu (FRED/NY Fed/OFR/Cboe/BIS) üzerinden doğruladığı yapısal tespit.
- **`[HAFIZA]`**: Uzmanların eğitim hafızasından aktardığı tarihsel kriz/sağlayıcı bilgisi; backtest veya birincil API çekimi öncesi kesin kanıt sayılmaz.
- **`[HİPOTEZ]`**: Kalibre edilmemiş tasarım ağırlığı, eşik veya pencere boyutu; `Bölüm 81A` Walk-Forward ve proje sahibi onayı (`null == LOCKED`) gerektirir.
- **`[ÇELİŞKİ_ÇÖZÜLDÜ]`**: 6 rapor arasındaki açık metodolojik anlaşmazlıkların A0 hakemlik hükmüyle çözümlenmiş sonucu.

---

## 1. YÖNETİCİ ÖZETİ VE ORTAK KONSENSÜS

Altı bağımsız uzman raporunun tamamı tek bir temel teşhiste birleşmektedir: **`ARFEZ_AI_v7.0.md`**, hisse bazlı teknik/temel analiz, Point-in-Time (PIT) veri kuralları, stop monotonluğu ($\text{Stop}_t \ge \text{Stop}_{t-1}$), 252 günlük Tarihsel VaR/ES ve 5 durumlu Kill Switch (`Bölüm 80`: günlük `-%2/-%4/-%6`, drawdown `-%8/-%12/-%15`) açısından güçlü bir **mikro-risk ve reaktif sigorta** mimarisine sahiptir; **ancak büyük piyasa kırılmalarını portföy henüz zarar yazmadan veya VIX `25–40` bandına sıçramadan önce algılayıp proaktif maruziyet küçültmesine çeviren bütünleşik bir Erken Uyarı ve Portföy Risk Overlay katmanından yoksundur.**

Daha kritik olan husus (`Claude` ve `Google` tarafından kanıtlandığı üzere): mevcut mimarideki sistemik risk zinciri **yapısal olarak kırık ve iç çelişkilidir**. `S_Regime` toplam çıkış skorunun yalnızca `%10`'unu (Faz-1 normalize `0.1613`) oluşturduğu için tek başına `TRIM` eşiği (`55`) üretememekte; `Bölüm 78`'deki makro ve cross-asset ağırlıkları (`%21` + sektör `%22 = %43`, `BULGU-007`) formülsüz bırakılmakta; `PORTFOLIO_STRESS_CAP_PCT = 0.08` karar akışında aktif bağlanmamakta ve `Bölüm 38.3 Kriter #6` portföy zararını piyasa rejimi girdisi sayarak `Bölüm 61.16` yasağını ihlal etmektedir.

**Altı raporun birleştirilmesiyle ortaya çıkan ortak mimari karar:**
1. **Yerine Geçmeyen Ön Katman (Upstream Overlay):** Mevcut AL (`Bölüm 77`), SAT (`Bölüm 77A`), Stop-Loss (`Bölüm 79`) ve Kill Switch (`Bölüm 80`) kurallarına **dokunulmaz**. Bunların önüne paralel bir **`Global Market Early Warning + Systemic Risk Engine (SRE) + Portfolio Risk Overlay (PRO)`** katmanı eklenir.
2. **Skor Değil, Çoklu Alan Doğrulama Kapısı (Multi-Domain Gate):** Tek bir gösterge (VIX sıçraması veya breadth bozulması) asla sistemik kriz ilan etmez. Kırılganlık (`Vulnerability` — yavaş zemin) ile Tetikleyici (`Plumbing [Kredi/Fonlama/Banka]`, `Market-Implied [Vol/Çapraz-Varlık]`, `Equity-Internal [Genişlik/Korelasyon]`) birbirinden ayrılır; üst kademe savunma için **en az 2 bağımsız kanıt ailesinin** süreklilikle (veya ekstrem hız şokuyla) bozulması şarttır.
3. **4 Durumlu Asimetrik Durum Makinesi & Kontrollü Geri Dönüş:** `NORMAL → EARLY_WARNING → RISK_ESCALATION → SYSTEMIC_CRISIS` yukarı çıkışta hızlı (akut şok bypass'lı), aşağı inişte yavaş (`STABILIZATION_WATCH → RE_ENTRY_PHASED` merdiveni, kredi/fonlama temizliği şartı ve anti-stagnation zamanlayıcılı) tasarlanır.
4. **Max-Restrict Arbitrajı & Sıkılaştırma Yasağı:** Early Warning yalnızca sıkılaştırabilir (`exposure_cap`, risk bütçesi çarpanı $\lambda_{EW}$, rejim tabanı); Kill Switch'i gevşetemez, tek başına `LATCHED` üretemez ve `LIVE_EXECUTION_ALLOWED: false` kilidini aşamaz.
5. **Düşük Maliyetli Gerçekçi Veri & Zaman Disiplini:** Pahalı kurumsal lisanslar (`CDX`, `ICE MOVE`, `L2/L3`, terminal) Faz-1 için `GEREKSİZ` elenir. Ücretsiz `OFR FSI + NY Fed SOFR/TGCR + Cboe VIX/VIX3M + ALFRED (NFCI vintage) + FRED/ETF kredi-yapı vekilleri` kullanılır; `10.12` vs `11.12` karışık kesim hatası **7–9 alanlı `Temporal Alignment Envelope`** ve `CUTOFF_MISMATCH` kuralıyla çözülür.
6. **Bilimsel Dürüstlük ve Basit Kıyas Şartı (`Claude`):** ABD tarihinde yalnızca `~6–8` büyük kriz epizodu olduğundan aşırı parametreli sistemler overfit riski taşır. Tüm eşikler **[HİPOTEZ]** statüsündedir; `Shadow Mode → Leave-One-Crisis-Out Walk-Forward Backtest` aşamasında sistem, `"S&P < 200DMA + yüksek HY OAS → %50 nakit"` gibi **basit bir kıyas kuralını net maliyet sonrası anlamlı biçimde geçmezse karmaşık versiyon devreye alınmaz**.

---

## 2. MEVCUT ARFEZ v7.0 MİMARİSİNİN EKSİKLİKLERİ VE ŞARTNAME ÇELİŞKİLERİ

Altı uzman raporunun statik şartname taramasından çıkarılan tüm eksiklikler, tekil tespitler kaybolmadan aşağıdaki kanonik tabloda birleştirilmiştir:

| Kod | Tespit Edilen Eksiklik / Çelişki | Dayanak `[ŞARTNAME]` | Raporlayan Uzmanlar | Önem | Teknik Kök Neden |
|---|---|---|---|---|---|
| **E1** | **Rejim Sınıflandırıcı & Bütünleşik Early Warning Yokluğu** | `Bölüm 11`, `77 Adım 4`, `38.3`, `61.16` | Tümü (6/6) | **Kritik** | `Bölüm 11` tarihsel izde liste verir; `77 Adım 4` "rejim belirlenir" der fakat deterministik öncü sınıflandırma algoritması yoktur. |
| **E2** | **Kredi, Fonlama ve Likidite Stresine Körlük** | `Bölüm 38.3`, `70.1` | Tümü (6/6) | **Kritik** | `38.3` sadece belirsiz `"tek günde > %25 kredi spread genişlemesi"` yazar; hangi spread olduğu tanımsızdır, tek günde %25 ancak çöküş günü görülür (gecikmeli). `HY/CCC/IG OAS`, `SOFR-IORB`, `TGCR`, `OFR FSI`, `NFCI`, `KRE/BKX` sisteme bağlı değildir. |
| **E3** | **Sistemik Risk → Pozisyon Azaltma Zincirinin Kırık Olması** | `Bölüm 76.11.1`, `78A.1`, `78A.6` | `Claude`, `Google`, `Gemini` | **Kritik** | `[ŞARTNAME]` doğrulaması: `S_Regime` ham ağırlığı `0.10`, Faz-1 normalize ağırlığı `0.161290`'dır. `CRISIS_STRESS=100` olsa bile `Exit_Risk_Score`'a en fazla `~16.13` puan ekler; `CRISIS_STRESS` `TRIM_25` eşiği `55`'tir. Zarardaki hisselerde `R_gain` de çalışmaz. Dolayısıyla sistemik risk tek başına pozisyon küçültemez. |
| **E4** | **`BULGU-007`: Yön Skoru Ağırlıklarının `%43`'ünün Formülsüz Olması** | `Bölüm 77 Adım 5`, `78.1–78.5` | `Claude`, `Gemini`, `Google`, `ChatGPT` | **Yüksek** | `S_macro (%13)`, `S_cross_asset (%8)` ve `S_sector (%22)` için `Bölüm 78`'de deterministik formül tanımlı değildir. Ayrıca makro skor tüm hisseleri aynı miktarda kaydırdığı için hisse sıralama ayrımı üretmez (`Claude`). |
| **E5** | **`Bölüm 38.3 Kriter #6` ↔ `Bölüm 61.16` İç Çelişkisi** | `Bölüm 38.3`, `61.16` | `Google` *(özel kritik tespit)* | **Kritik** | `Bölüm 61.16` "portföy zararı piyasa rejimi girdisi olamaz" hükmünü koyar; ancak `38.3 Kriter #6` (`Portföy günlük kaybı > VaR 99`) doğrudan `CRISIS_STRESS` rejim tetikleyicisi olarak kalmıştır. |
| **E6** | **Piyasa Yapısı (Breadth & Korelasyon) Zayıflığı** | `Bölüm 78A.6`, `EK-F` | Tümü (6/6) | **Yüksek** | `78A.6` yalnız `SPX < 50-SMA (+5)` ve `NH-NL < 0 (+5)` ekler. `% > 50/200-SMA`, `RSP/SPY` liderlik daralması, `A/D` ıraksaması, `VIX/VIX3M` vade yapısı, `Absorption Ratio (ΔAR)` ve sektör korelasyon patlaması eksiktir. |
| **E7** | **Ortak Faktör Kümelemesi & `PORTFOLIO_STRESS_CAP_PCT = 0.08` Boşluğu** | `Bölüm 61.7`, `63.6`, `76.4`, `77 Adım 12` | `Claude`, `Gemini`, `Google`, `ChatGPT` | **Yüksek** | Mevcut portföy (`GOOGL %15.30, DDOG %14.03, META %10.95, SKHY %10.88`) yatırımdaki sermayenin `%100`'ünü tek **AI CapEx / Uzun Durasyon** faktörüne bağlar (`Gemini`). `63.6`'daki stres korelasyonu KISIM VI'ya taşınmamış, `76.4`'teki `PORTFOLIO_STRESS_CAP_PCT = 0.08` ise `Adım 12` kapısında uygulanmamıştır (`Claude`). |
| **E8** | **Kill Switch'in Yalnız Reaktif (Ex-Post) Olması** | `Bölüm 76.5`, `80` | Tümü (6/6) | **Yüksek** | Kill Switch (`-%2/-%4/-%6` günlük, `-%8/-%12/-%15` DD) kayıp gerçekleştikten sonra çalışır. Önleyici tampon yoktur. |
| **E9** | **Veri Kesim Saati (`10.12` vs `11.12`) & Bayatlık Standardizasyonu Eksikliği** | `Bölüm 36`, `71.1`, `76.9`, `EK-F` | Tümü (6/6) | **Yüksek** | `asof_date` ve `available_at` var; ancak `market_data_cutoff`, `session_state`, `cutoff_policy_id` ve seri-bazlı yayın gecikme SLA'sı (`24 saat` eşiği gün içi / T+1 FRED / haftalık NFCI için kaba) tanımlı değildir. |
| **E10** | **Kriz Bazlı Backtest ve Re-Entry Merdiveni Yokluğu** | `Bölüm 80`, `81`, `81A`, `86` | Tümü (6/6) | **Yüksek** | `81A` tekil hisse TP/SL içindir; erken uyarı `Lead Time`, `FPR`, `Whipsaw` testi ve Risk-Off/Kriz sonrası kademeli dönüş kuralı yoktur (`80` yalnız Kill Switch `RECOVERING` içerir). |
| **E11** | **Doküman Statüsü vs Çalışan Yazılım Ayrımı & Krizde `M=4.0` Etkisi** | `Bölüm 76.11.1`, `82.2`, `EK-E.3.2`, `EK-L` | `ChatGPT`, `Claude` | **Kritik** | `ChatGPT`: AL, Risk, Audit, Forecast, Backtest, Execution modülleri `SPECIFIED_NOT_IMPLEMENTED`, SAT/rotasyon `SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED` statüsündedir. `Claude` Red Team Notu: `CRISIS_STRESS` `M=4.0, α=0.50` yeni Chandelier stopu genişleterek whipsaw'u önler ama pozisyon küçültme gücünü tamamen kırık `TRIM` eşiğine bırakır. |

---

## 3. HER EKSİKLİK İÇİN KANONİK ÇÖZÜM EŞLEMESİ

| # | Eksiklik Alanı | Mevcut ARFEZ Karşılığı | Konsolide Teknik Çözüm | Öncelik |
|---|---|---|---|---|
| **1** | **Global Market Early Warning** | `Bölüm 11`, `77 Adım 4`, `78.1 S_macro` | Üç radar (`Vulnerability/Makro`, `Plumbing/Kredi-Fonlama`, `Market Structure`) çıktısını bağımsız aile doğrulama kapısıyla birleştiren **`Systemic Risk Engine (SRE)`**; `ARFEZ_Score` toplamına değil **kapı + rejim tabanına** bağlanır. | **ZORUNLU** |
| **2** | **Credit & Financial Stress** | `Bölüm 38.3` muğlak `%25` maddesi, `70.1` | **`Financial Stress Monitor (FSM)`**: `HY/CCC/IG OAS`, `CCC-BB` farkı, `SOFR-IORB/EFFR`, `TGCR`, `OFR FSI`, `NFCI (ALFRED)`, `KRE/BKX` göreli gücü ve `TLT/DGS10` tahvil vol vekiliyle hem **seviye** hem **5G/20G hız** izlemesi. | **ZORUNLU** |
| **3** | **Market Structure Risk** | `Bölüm 78A.6` binary `50-SMA` ve `NH-NL` | **`Market Structure Radar (MSR)`**: `VIX/VIX3M` kalıcılığı, `VVIX`, `RSP/SPY`, `% > 50/200-SMA`, `A/D` ıraksaması, 11 GICS sektör korelasyonu, **`Absorption Ratio (AR & ΔAR)`** ve **"Gizli Zayıflık" bayrağı**. | **ZORUNLU** |
| **4** | **Systemic Risk Synthesis** | `EK-F CRISIS_STRESS_TRIGGERS: 2` | Aritmetik toplam tuzağını önleyen **≥ 2 Bağımsız Aile Doğrulaması**, `2-of-3` gün süreklilik, **`Z_vel >= 3.5` / `P_vel >= 95` Akut Şok Bypass** ve eksik veri asimetrisi. | **ZORUNLU** |
| **5** | **Portfolio Risk Overlay** | `Bölüm 76.4` statik limitler & 252G VaR | **`Portfolio Risk Overlay (PRO)`**: Faktör regresyon betaları (`MKT, RATE, CREDIT, USD, AI/SMH, VOL`), `EWMA λ=0.94` stres kovaryansı, `N_eff` & `PC1`, senaryo stres kaybı (`PVS ≤ %8` `PORTFOLIO_STRESS_CAP_PCT`) ve Euler/MCTR kırpım sırası. | **ZORUNLU** |
| **6** | **Early Warning ↔ Kill Switch** | `Bölüm 80` Kill Switch & `38.3 #6` | **Kesin görev ayrımı + `Max-Restrict` arbitrajı**: EWE yalnız proaktif dış veriden beslenir, KS eşiklerine dokunmaz, `38.3 #6` `61.16` uyumu için `38.3`'ten çıkarılır. | **ZORUNLU** |
| **7** | **Veri Zamanlaması & Kalite** | `Bölüm 76.9` PIT alanları | **9 Alanlı `Temporal Alignment Envelope`** + `CUTOFF_MISMATCH` bayrağı + seri-bazlı tazelik SLA'sı + `ALFRED` vintage zorunluluğu + gün içi "yalnız yükseltebilir" geçici kuralı. | **ZORUNLU** |
| **8** | **Tarihsel Test & Re-Entry** | `Bölüm 81A` tekil hisse ablation | Kriz olay listesi dondurmalı **`Walk-Forward + Leave-One-Crisis-Out`** protokolü, **`SPX < 200DMA + HY OAS`** basit kıyas şartı ve **`STABILIZATION_WATCH → RE_ENTRY_PHASED`** merdiveni. | **ZORUNLU / ÖNEMLİ** |

---

## 4. BİRLEŞTİRİLMİŞ HEDEF MİMARİ (`GMEW + SRE + PRO`)

### 4.1. Çift Sayım Önleyici Katman Ayrımı (`[ÇELİŞKİ_ÇÖZÜLDÜ]`)
6 uzman raporunun alan tasarımlarındaki örtüşmeleri gidermek için **`Claude`'un Vulnerability/Trigger ayrımı** ile **`Google/Gemini`'nin 3-Radar yapısı** ve **`ChatGPT`'nin 5-Domain ayrımı** şu kanonik şemada birleştirilmiştir:
- **Kural:** Kredi spreadi (`HY OAS`), `CCC OAS` ve `HYG/IEF` ayrı aileler **değildir** — hepsi aynı ekonomik olayı (**Kredi/Finansal Altyapı — Plumbing**) ölçer ve tek bağımsız aile (`P / FSM`) içinde gruplanır. Aynı şekilde yavaş makro kırılganlık (`GMR / Vulnerability`) tek başına sistemik kriz tetikleyemez; eşik düşürücü/çarpan zemini oluşturur.

```text
================================================================================
[0. VERİ KATMANI & TEMPORAL ALIGNMENT ENVELOPE (Bölüm 76.9 Genişlemesi)]
    FRED / ALFRED (PIT Vintage) · NY Fed (SOFR/TGCR) · OFR (FSI/STFM)
    Cboe (VIX/VIX3M/VVIX CSV) · US Treasury · Likit ETF & Evren OHLCV
    Zorunlu Mühür: analysis_timestamp (UTC) | market_data_cutoff | session_state
                   cutoff_policy_id | data_source | data_freshness | stale_data_flag
================================================================================
         │
         ├──► [1A. GLOBAL MARKET RADAR (GMR — Yavaş Kırılganlık & Makro Aktarım)]
         │      • Getiri eğrisi: T10Y2Y, T10Y3M + UNINVERSION_FLAG (tersleşme sonrası dikleşme)
         │      • Reel faiz & politika şoku: DFII10 (10Y TIPS), DGS2 (20G bps hız), T5YIE
         │      • Likidite & Dolar: DXY/UUP 20G Z, Fed Net Likidite (WALCL - TGA - RRP)
         │      • Dış şok & makro zemin: WTI/Brent 20G şok, Bakır/Altın, BIS DSR / Kredi-GSYH,
         │        SLOOS (DRTSCILM), ISM Yeni Sipariş, Sahm/Claims, GPR/EPU, CB takvimi
         │      ► ROL: Kırılganlık zemini (tek başına kriz tetiklemez; eşik/çarpan üretir)
         │
         ├──► [1B. FINANCIAL STRESS MONITOR (FSM — "Plumbing" Ailesi: Kredi + Fonlama + Banka)]
         │      • Kredi Spreadleri: HY OAS (BAMLH0A0HYM2), CCC OAS (BAMLH0A3HYC), CCC-BB makası,
         │        IG OAS (BAMLC0A0CM), BAA10Y, EBP (aylık teyit), gün içi vekil: HYG/IEF & JNK/LQD
         │      • Fonlama & Likidite: SOFR-IORB, SOFR-EFFR, TGCR vol, SRF/iskonto penceresi,
         │        H.4.1/H.8, RRPONTSYD, OFR FSI, STLFSI4, NFCI/ANFCI (ALFRED)
         │      • Bankacılık & Tahvil Vol: KRE/SPY & KRE/XLF göreli düşüş, BKX, TLT/DGS10 20G vol (MOVE vekili)
         │      ► ROL: EN GÜÇLÜ ÖNCÜ TETİKLEYİCİ (Normalleşmede son temizlenen zorunlu aile)
         │
         └──► [1C. MARKET STRUCTURE RADAR (MSR — Market-Implied [V] + Equity-Internal [S])]
                • [V] Volatilite Yapısı: VIX, VIX/VIX3M backwardation sürekliliği, VVIX, SKEW
                • [S] Genişlik & Liderlik: %>50DMA, %>200DMA, NH-NL, A/D ıraksaması, RSP/SPY,
                  11 GICS Sektör katılımı & 20G ortalama korelasyon, Absorption Ratio (AR & ΔAR),
                  "Gizli Zayıflık" (SPX zirve %3 içi + düşük genişlik), Dow Theory teyidi
                ► ROL: İç zayıflık & panik onayı (Breadth tek başına satış/kriz tetikleyemez!)
                                       │
                                       ▼
================================================================================
[2. SYSTEMIC RISK ENGINE (SRE)]
    • Robust Normalizasyon (Medyan/MAD Z-skoru & Ampirik Yüzdelik; Seviye + 5G/20G Hız)
    • Çapraz-Alan Bağımsız Doğrulama Kapısı (≥ 2 Bağımsız Aile | Akut Şok Bypass Z_vel ≥ 3.5)
    • Asimetrik Histerezis, Süreklilik (2-of-3 gün), Eksik Veri Asimetrisi
    ► ÇIKTI: systemic_state, SRI/SRS (0-100 gösterge), confirming_families, confidence
================================================================================
                                       │
                                       ▼
================================================================================
[3. PORTFOLIO RISK OVERLAY (PRO)]
    • Faktör Regresyon Betaları (MKT, RATE, CREDIT, USD, AI/SMH, VOL) + Stres Betası (SPY ≤ -%1.5)
    • Stresli EWMA Kovaryans (λ=0.94, Σ_stress) · PC1 Varyans Payı · N_eff_stress
    • Senaryo Stres Kaybı (PVS = L_s / Equity ≤ PORTFOLIO_STRESS_CAP_PCT = 0.08)
    • Marjinal Stres Katkısı Sıralaması (Euler ∂L/∂w_i & MCTR_i) + <$10k Komisyon Filtresi
    ► ÇIKTI: exposure_cap, λ_EW / M_ews, OVERLAY_REDUCE_REQUEST, WAIT_CODE
================================================================================
                                       │
                                       ▼
================================================================================
[4. ARFEZ DECISION LAYER (ADL)]  ◄══════ Max-Restrict Arbitrajı ══════► [5. KILL SWITCH (Bölüm 80)]
    NORMAL → EARLY_WARNING → RISK_ESCALATION → SYSTEMIC_CRISIS          NORMAL → RESTRICTED →
    (+ STABILIZATION_WATCH → RE_ENTRY_PHASED)                           TRIGGERED → LATCHED →
    • Bölüm 77 (AL): Kapı, boyut tavanı, nakit (T-BILL_4W)               RECOVERING (-%2/-%4/-%6,
    • Bölüm 77A (SAT): S_Regime tabanı + OVERLAY_REDUCE_REQUEST          -%8/-%12/-%15 DEĞİŞMEZ)
================================================================================
```

### 4.2. Tüm Göstergelerin Zorunluluk ve Rol Sınıflandırması

| Gösterge Grubu | Çekirdek Seri / Vekil | Katman / Aile | Güncelleme | Sınıflandırma & Gerekçe |
|---|---|---|---|---|
| **Kredi Spreadleri** | `HY OAS` (`BAMLH0A0HYM2`), `CCC OAS` (`BAMLH0A3HYC`), `CCC-BB`, `IG OAS` (`BAMLC0A0CM`), `HYG/IEF`, `JNK/LQD` | `FSM` / Plumbing | Günlük EOD (+ ETF gün içi) | **ZORUNLU** — Tarihsel olarak en tutarlı erken uyarı öncüsü (`2007–08`, `2020 hız`). |
| **Fonlama & Stres Endeksleri** | `OFR FSI`, `SOFR-IORB`, `SOFR-EFFR`, `TGCR`, `STLFSI4`, `NFCI/ANFCI` (`ALFRED`), `RRPONTSYD` | `FSM` / Plumbing | Günlük / Haftalık | **ZORUNLU** — Repo ve likidite tıkanmasını (`Eyl 2019`, `Mar 2020`) yakalar; haftalıklar yalnız yavaş onaylayıcıdır. |
| **Bankacılık Stresi** | `KRE/SPY`, `KRE/XLF`, `BKX`, `DGS2` 5G değişim | `FSM` / Plumbing | Günlük | **ZORUNLU** — `2023 SVB` tipi bölgesel banka krizinin ana dedektörü. |
| **Tahvil Volatilitesi** | `TLT` 20G EWMA/Parkinson vol veya `σ_20d(DGS10 Δbps)` (`MOVE` vekili) | `FSM` / Plumbing | Günlük | **ÖNEMLİ** — `MOVE` FRED'de ücretli olduğu için ücretsiz Hazine likiditesi vekili. |
| **Volatilite Yapısı** | `VIX`, `VIX/VIX3M` backwardation sürekliliği, `VVIX` | `MSR` / Market-Implied | Günlük EOD / 15dk | **ZORUNLU** — Opsiyon hedge paniği ve hızlı şok teyidi (`VIX3M` Cboe'da ücretsiz). |
| **Genişlik & Korelasyon** | `RSP/SPY`, `%>50/200DMA`, `NH-NL`, `A/D`, 11 GICS Sektör Korelasyonu, `Absorption Ratio (AR & ΔAR)` | `MSR` / Equity-Internal | Günlük EOD | **ZORUNLU** — "Endeks zirvede, iç yapı zayıf" tespiti (`%>200DMA` kendi hesabında PIT liste yoksa `NYSE A/D`+`NH-NL`+`AR` yeterli MVP'dir). |
| **Makro Kırılganlık** | `T10Y2Y` + `UNINVERSION_FLAG`, `T10Y3M`, `DFII10`, `DXY/UUP`, `T5YIE`, `WTI/Brent`, `Copper/Gold`, `DRTSCILM` (SLOOS), `WALCL-TGA-RRP`, `BIS DSR/Credit-GDP`, `Sahm/Claims`, `GPR/EPU` | `GMR` / Vulnerability | Günlük / Haftalık / Çeyreklik | **ÖNEMLİ** — Zemin ve aktarım hızı; tek başına kriz veya satış üretemez. |
| **Opsiyonel / Genişletme** | `SKEW`, Cboe `Implied Correlation`, `SPX GEX`, `Dow Theory` (Transports/Utilities), `BAA10Y`, `EBP`, `ISM New Orders` | `GMR` / `MSR` | Günlük / Aylık | **OPSİYONEL** — Faz-2/3 zenginleştirme; basit kıyas kuralını geçerse eklenir. |
| **Pahalı / Gürültülü** | `Markit CDX`, Banka `CDS`, `ICE MOVE` lisansı, Çapraz Kur Bazisi, `L2/L3` emir defteri, Terminal, `Hindenburg Omen`, **LLM haber/duygu tahmini** | — | — | **GEREKSİZ / YASAK** — Maliyet/fayda kötü veya overfit/gürültü üretir (`Qwen` + `Google` + `Claude` ortak hükmü: LLM deterministik SRE'nin yerine geçemez). |

---

## 5. SYSTEMIC RISK ENGINE (SRE) KARAR MANTIĞI, NORMALİZASYON VE HİSTEREZİS

### 5.1. 6 Ajanın Normalizasyon, Ağırlık ve Eşik Yaklaşımlarının Karşılaştırması

| Ajan | Normalizasyon Yöntemi | Alan Sayısı & Başlangıç Ağırlıkları `[HİPOTEZ]` | Karar / Tetikleyici Mantığı | A0 Değerlendirmesi |
|---|---|---|---|---|
| **Claude** | `P_level` (genişleyen/≥5 yıl yüzdelik) + `P_vel` (20G Δ yüzdeliği); `s_i = 100×(0.5L+0.5V)`; `D_k < %60` kapsama → `DEGRADED` | **Vulnerability (`G`, dışarıda)** + **3 Aile (`P/M/E`)**; gösterge `SRI`: Kredi `0.25`, Fonlama `0.15`, Banka `0.10`, Vol `0.15`, Yapı `0.25` *(Makro hariç)* | **Ağırlıklı toplam durumu belirlemez!** Aile kapısı: `θ_A=60, θ_S=80, θ_clear=50`, 2/3 seans süreklilik (`P_vel≥95` fast-path) | **En sağlam istatistiksel temel:** dağılım varsayımı yok, çift sayım sıfır, karar skor-bağımlılığından arındırılmış. |
| **Google** | `252G/756G` Medyan/MAD `Z_level` (`[-4,+4]`) + `5G/20G` `Z_vel`; `S_domain = max(S_level, 0.7L+0.3V, 0.85·S_vel_shock)` | **3 Alan**: `D_CreditFunding` `%40`, `D_Structure` `%35`, `D_Macro` `%25` | Hibrit: `S_sys` (`40/58/75`) **VE** `N_stressed >= 2` (2-of-3 gün) **VEYA** Akut Bypass (`Z_vel >= 3.5`) | **Çok güçlü hız/düzey dengesi:** `max(...)` formülü ani şoku ortalama içinde ezmiyor. |
| **Gemini** | `252G` Medyan/MAD `Z`; `S = clip(50 + 20·max(Z_lvl, 0.75·Z_roc), 0, 100)`; `EMA_3` süreklilik filtresi | **3 Radar**: `GMR` `%25`, `FSM` `%45`, `MSR` `%30` (alt ağırlıklar tanımlı) | `SRS_raw × M_confirm` (`0.85` [0-1], `1.00` [2], `1.15` [3] alan $\ge 65$) + Fast-Track (`R_FSM≥85 & VIX/VIX3M>1.05`); eşikler `50/68/82` | **Şeffaf çarpımsal teyit:** `EMA_3` + Fast-Track ayrımı çok net; yalnız `R_FSM=85` tek başına sert olabilir (`VIX/VIX3M` şartı dengeliyor). |
| **ChatGPT** | `5 yıl` Medyan/MAD `Z_robust` + ampirik yüzdelik; `S_d = 0.50 P_level + 0.30 P_change + 0.20 P_persistence` | **5 Alan**: Macro `15%`, Credit/Bank `25%`, Funding/Liq `20%`, Structure `20%`, Vol/Cross `20%` | `S_systemic` (`45/55/70/85`) + `2-3` bağımsız alan + kredi/fonlama teyidi + `Coverage_d` | Credit ve Funding toplam `%45`; iyi ayrım ama ikisinin ayrılması aynı kredi krizinde çift sayım yaratabilir (`Claude` uyarısı). |
| **Grok** | `60–120G` Z-skor / percentile | **3 Radar**: GMR + FSM + MSR | Kavramsal `Σ(skor×ağırlık) × süreklilik × kalite × doğrulama` | Temiz ama eşiksiz kavramsal şablon. |
| **Qwen** | Tekil adım eşikleri (`CCC_Z > 1.5` → `+40p`, `Breadth & VIX_TS` → `+30p`, `YC > 30g` → `+20p`, `DXY > 0` → `+10p`) | **4 Katman**: Kredi `%40`, Yapı `%30`, Makro `%20`, Cross `%10` | Toplamsal eşik puanı (`30/60/80`) + 10 gün histerezis | **Reddedilen zayıflık:** İkili (`0` veya `+40`) sıçrama pürüzsüz değil; `DXY > 0` tek başına +10 veriyor; normal dağılım Z-skoru kuyruk riskini bozuyor. |

### 5.2. Konsolide SRE Karar Kuralları (Sentezlenmiş Çalışma Mantığı)
1. **Normalizasyon (`[ÇELİŞKİ_ÇÖZÜLDÜ]`):** Standart sapma yerine **Medyan/MAD tabanlı sağlam Z-skor + genişleyen/kayan pencere ampirik yüzdelik dönüşümü** kullanılır (normal dağılım varsayımı yasaktır). Her seri hem **Düzey (`Level`)** hem **Hız (`5G/20G Velocity`)** puanı üretir; alan içi birleştirmede ortalama ani şoku boğmasın diye `max(Level, Karma, 0.85·Shock)` veya `max(Z_lvl, 0.75·Z_roc)` yaklaşımı tercih edilir.
2. **Bağımsız Aile Kapısı (Gate-First Kuralı):**
   - `GMR` (Makro/Kırılganlık) **tek başına** `RISK_ESCALATION` veya `SYSTEMIC_CRISIS` üretemez.
   - `MSR` (Breadth/Genişlik) **tek başına** satış veya kriz tetikleyemez (`2023` AI dar rallisi koruması).
   - `SYSTEMIC_CRISIS` için **Plumbing (`FSM` — kredi/fonlama/banka) doğrulaması zorunludur** (mevcut `Bölüm 38.3` fast-path kriterleri — Kriter #6 hariç — acil güvenlik yolu olarak korunur).
3. **Süreklilik ve Hız Bypass'ı:** Normal tırmanış `3 iş gününün 2'si` (`2-of-3`) süreklilik ister; ekstrem akut şoklarda (`Z_vel >= 3.5` / `P_vel >= 95` ve `R_FSM >= 85` veya `VIX/VIX3M > 1.05–1.15`) 0–1 günlük Fast-Track yükseliş izni verilir; ancak 3 iş günü içinde ikinci aile teyit etmezse durum geri iner.
4. **Eksik Veri Asimetrisi (`Claude` & `Google` & `ChatGPT`):**
   - **Yükseltme yönünde:** Eksik veya bayat (`stale_data_flag = true`) veri **nötr** sayılır (`SINGLE_STALE_FEED_NO_CRISIS` — API kesintisi asla sahte kriz ilanı üretemez).
   - **Düşürme / Re-entry yönünde:** Eksik veya bayat veri **engelleyicidir** (`DEGRADED` iken "risk bitti" denip nakitten çıkılmaz).
5. **Histerezis, Basamaklı İniş ve Anti-Stagnation (`Claude` + `Google` + `Gemini` + `ChatGPT`):**
   - Yukarı geçiş seviye atlayabilir (`NORMAL → RISK_ESCALATION` veya Fast-Track `SYSTEMIC_CRISIS`).
   - Aşağı geçiş **tek tek basamak iner**, atlayamaz:
     - `SYSTEMIC_CRISIS → RISK_ESCALATION / STABILIZATION_WATCH`: En az `5–7` iş günü alt bantta kalıcılık **VE** Plumbing/kredi temizliği (`HY OAS` 20G zirvesinden gevşeme veya yeni zirve yapmama) **VE** `VIX/VIX3M < 1.05`.
     - `RISK_ESCALATION → STABILIZATION_WATCH → EARLY_WARNING`: `5` iş günü alt bant + `P` ve `E` ailesi alarmsız + `SPX > 21-EMA` / kredi `5G SMA < 20G SMA`.
     - `EARLY_WARNING → RE_ENTRY_PHASED (%50 [5g] → %75 [5g] → NORMAL %100)` (`Google` / `ChatGPT`): `5–10` iş günü alt bant + `%>50-SMA > %50` + Kill Switch `== NORMAL` şartı.
   - **Anti-Stagnation Kuralı (`Claude`):** `EARLY_WARNING` altında yeni kredi/yapı bozulması yaşanmadan belirlenen `N` seans dolarsa merdiven kilitlenip nakitte hapsolmamak için kademeli ilerler.

---

## 6. PORTFOLIO RISK OVERLAY (PRO) VE KÜÇÜK PORTFÖY KURALLARI

1. **Gizli Ortak Faktör Tespiti:** Sektör sınıflandırması (`MAX_SECTOR = 0.25`) ortak makro duyarlılığı gizler (ör. `10.12.2026` portföyündeki `GOOGL, DDOG, META, SKHY` farklı alt-sektörlerde görünse de tek **AI CapEx / Uzun Durasyon** faktörüne maruzdur).
2. **Faktör Regresyonu & Stres Kovaryansı:**
   - **Çoklu Faktör Modeli (`Claude` + `Gemini` + `ChatGPT`):** 252 iş günü (min 120 gözlem, ridge/shrinkage) regresyonu ile portföy toplam betası `B_P = Σ w_i · β_i` hesaplanır (`MKT`, `ΔY10 / DFII10`, `HYG-IEF / ΔHY_OAS`, `USD`, `SMH-SPY / AI`, `ΔVIX`); ayrıca yalnızca `SPY ≤ -%1.5` günlerinde **Aşağı-Yön Stres Betası** ölçülür. Veri eksikse beta `0` varsayılmaz (`bilinmiyor` işaretlenir — `Bölüm 61.7` uyumu).
   - **Stres Korelasyonu & Çeşitlendirme İllüzyonu (`Google` + `Gemini` + `Claude`):** `252G` Tarihsel VaR korunur; paralel olarak **`λ=0.94` EWMA kovaryans** ve **stres günleri korelasyon matrisi ($\Sigma_{\text{stress}}$)** üzerinden **`N_eff = (Σλ)² / Σλ²`** (veya $1 / (w^T \Sigma_{\text{stress}} w)$) ile **`PC1 Variance Share`** hesaplanır. `N_eff_stress < 2.5` veya `PC1 > %75` ise `FACTOR_CROWDING_HIGH` bayrağı kalkar. *(Not: `Qwen`'in 60G ham PCA + `%40` tek-faktör tavanı, şartnamedeki `MAX_FACTOR_WEIGHT = 0.30` ile çeliştiği ve 4–5 hisseli küçük portföyde gürültülü olduğu için `Claude` & `Google` uyarısıyla düzeltilmiştir.)*
3. **`PORTFOLIO_STRESS_CAP_PCT = 0.08` Aktivasyonu (`Claude`):**
   - Tarihsel tekrar (`2008 H2`, `2020 Şub-Mar`, `2022 H1`, `Mar 2023`, `Nis 2025`) ve sentetik şoklar (`HY +300bp`, `10Y +100bp/ay`, `SMH -%30`) altında portföy senaryo kaybı `L_s = -Σ_f B_{P,f} · ΔF_{s,f} - idio_haircut` ve `PVS = L_s / Equity` hesaplanır.
   - Gerekli maruziyet ölçeği `k = 0.08 / PVS` olur; `Cap_exposure = min(Durum_Üst_Sınırı, k)`. Fazlası `CASH_DEFAULT = T-BILL_4W`'ye yönlendirilir (`SGOV/BIL` vs nakit eşdeğeri `OWNER_DECISION_REQUIRED`).
4. **Hangi Pozisyon Nasıl Azaltılır? (`Gemini` + `Claude`):**
   - Körlemesine eşit (pro-rata) satış yerine **Marjinal Stres Risk Katkısı (`∂L/∂w_i` ve `MCTR_i`)** azalan sırasıyla kırpım önerilir; eşitlikte yüksek değerleme (`Val_Z`), borç kırılganlığı ve yüksek `Exit_Risk_Score` önceliklendirilir.
   - `RISK_ESCALATION` döneminde azaltım `~3 seansa` yayılır (`MAX_ADV_PARTICIPATION` korunur), `SYSTEMIC_CRISIS` veya yüksek hızda `1–2 seansa` sıkışır; çıktı emir değil **`OVERLAY_REDUCE_REQUEST`** önerisidir (`MANUAL_PORTFOLIO`).
5. **Küçük Portföy İşlem Maliyeti Sürtünmesi (`Gemini` Özgün Katkısı):**
   - `$1.875` gibi küçük özsermaye ve sabit `$1.50/işlem` Midas komisyon yapısında, özsermaye **`< $10.000`** iken `EARLY_WARNING` aşamasında gereksiz komisyon erozyonunu önlemek için **yeni agresif alımlar durdurulur (`WAIT`)**, mevcut pozisyonlarda kısmi `TRIM` uygulaması **`RISK_ESCALATION`** aşamasına ötelenir.
6. **Core Muafiyeti & Kapsam Dışı Varlık (`Claude` + `Gemini`):** Core hisselerin sistemik krizde muaf tutulup tutulmayacağı ve BIST hissesi (`ASELS`) gibi kapsam dışı varlıkların overlay'deki gösterimi açık `OWNER_DECISION_REQUIRED` maddesidir.

---

## 7. EARLY WARNING – KILL SWITCH GÖREV AYRIMI VE MAX-RESTRICT ARBİTRAJI

| Özellik | Global Market Early Warning (`SRE + PRO`) | ARFEZ Kill Switch (`Bölüm 80` — Kanonik) |
|---|---|---|
| **Zamanlama & Girdi** | **Proaktif (`Ex-ante`):** Dış piyasa/kredi/fonlama/yapı verileri. **Portföy PnL/DD kesinlikle GİREMEZ.** | **Reaktif (`Ex-post`):** Gerçekleşmiş günlük zarar (`-%2 / -%4 / -%6`), DD (`-%8 / -%12 / -%15`), `DATA_CORRUPT` |
| **Durumlar** | `NORMAL`, `EARLY_WARNING`, `RISK_ESCALATION`, `SYSTEMIC_CRISIS` (+ `STABILIZATION_WATCH`, `RE_ENTRY_PHASED`) | `NORMAL`, `RESTRICTED`, `TRIGGERED`, `LATCHED`, `RECOVERING` |
| **Yetki Sınırı** | Brüt maruziyet tavanı, risk bütçesi çarpanı $\lambda_{EW}$, `S_Regime` tabanı, `OVERLAY_REDUCE_REQUEST` önerisi | Sert işlem kilidi, `LATCHED` acil tam çıkış, `COOLDOWN` ve 8 koşullu `RECOVERING` |
| **Çarpışma Kuralı** | Asla Kill Switch'i gevşetemez, eşiklerini değiştiremez, tek başına `LATCHED` üretemez | **`Max-Restrict` Mutlak Üstünlük:** `KS != NORMAL` iken re-entry merdiveni ilerleyemez |

**Bağlayıcı 6 Arbitraj Kuralı (`Claude` + `Google`):**
1. **`Etkin_Kısıt = en_kısıtlayıcı(EWE, KS)`** — `KS LATCHED` her şeyi ezer.
2. **İki taraflı azaltım çarpılmaz (`80.4` ilkesi):** İkisi de küçültme isterse yalnızca daha agresif olan uygulanır.
3. **Çift Cezalandırma Yasağı (`79B.3`):** EWE portföy risk bütçesini (`SINGLE_TRADE_RISK_PCT × λ_EW`) daralttığında, bireysel hissenin `Chandelier M` stop mesafesi ayrıca daraltılmaz (`M=3.5/4.0, α=0.50` whipsaw koruması korunur — **`Qwen` önerisi reddedilmiştir**).
4. **Sıfır Kendi-Kuyruğunu-Isırma (`61.16` Onarımı):** `Bölüm 38.3 Kriter #6` (`portföy > VaR99` → `CRISIS_STRESS`) ileriki yamada `38.3`'ten çıkarılarak yalnız `Bölüm 76.4/80` içinde tutulmalıdır.
5. **Rejim Tabanı (`max(rejim, systemic_floor)`):** `NORMAL` → taban yok; `EARLY_WARNING` → min `TRANSITION`; `RISK_ESCALATION` → min `RISK_OFF`; `SYSTEMIC_CRISIS` → `CRISIS_STRESS`.
6. **Önleyici Başarı Ölçütü:** EWE'nin önceden risk düşürüp Kill Switch tetiklenmesini önlemesi çelişki değil, hedeflenen başarıdır.

---

## 8. VERİ KAYNAKLARI, MALİYET, LİSANS TUZAKLARI VE ZAMAN STANDARDİZASYONU

### 8.1. Kritik Sağlayıcı & Lisans Gerçekleri (`[ÇELİŞKİ_ÇÖZÜLDÜ]`)
6 rapor arasındaki veri maliyeti/erişim çelişkileri birincil dokümantasyon uyarılarına göre şu şekilde netleştirilmiştir:

| Veri Grubu | Doğrulanmış Sağlayıcı & Maliyet | Kritik Tuzak / Lisans Uyarısı (`Google`, `ChatGPT`, `Claude`) | Çözüm / Ücretsiz Vekil |
|---|---|---|---|
| **HY / CCC / IG OAS** (`BAMLH0A0HYM2`, `BAMLH0A3HYC`, `BAMLC0A0CM`) | FRED API (`Ücretsiz`, T+1) / ICE (`Ücretli`) | **KRİTİK TUZAK:** `Google` ve `ChatGPT` (Nisan 2026 itibarıyla) FRED'deki ICE BofA serilerinin **yalnızca son 3 yıllık kayan pencereyle** sınırlandığını ve ticari hak kısıtı bulunduğunu bildirir (`Gemini` & `Qwen`'in "1996/2000'den beri FRED'de tam" varsayımı güncel değildir). | Canlıda FRED EOD + gün içi `HYG/IEF` & `JNK/LQD`; 2008/2020 backtestinde kalibre edilmiş **`HYG/IEF`, `JNK/LQD` ETF vekili** + `BAA10Y` + `OFR FSI` |
| **Chicago Fed `NFCI` & `ANFCI`** | FRED / **`ALFRED`** (`%100 Ücretsiz`, Haftalık Çarşamba) | **YÜKSEK REVİZYON RİSKİ:** Dinamik faktör modeli tüm geçmişi her hafta geriye dönük revize eder! | Backtestte **`ALFRED` vintage PIT** zorunludur; günlük hız için `OFR FSI` esas alınır |
| **OFR FSI & STFM / `STLFSI4`** | US Treasury OFR / St. Louis Fed (`%100 Ücretsiz`) | `OFR FSI` ~2 iş günü gecikmeli (`2000+` tam tarih); `STLFSI4` haftalık (`1993+`) | Günlük çekirdek teyit + `available_at` mühürlemesi |
| **Repo & Fonlama (`SOFR`, `IORB`, `TGCR`, `EFFR`)** | NY Fed Markets API / FRED (`%100 Ücretsiz`, T+1 08:00 ET) | `SOFR/TGCR` geçmişi **2018-04** sonrasıdır; 2008 testini kapsamaz | 2018 öncesi backtestte `TEDRATE` arşivi / `CPFF` vekili |
| **`VIX`, `VIX3M`, `VVIX`** | Cboe Global Indices CSV (`Ücretsiz EOD`) / Polygon (`~$29–200/ay` intraday) | `Qwen` "$50–100/ay zorunlu" dese de `Google`/`ChatGPT`/`Claude` **Cboe `VIX3M` günlük EOD CSV'sinin `2007-12-04`'ten itibaren ücretsiz** olduğunu doğrular | Günlük Cboe CSV ücretsiz; gün içi geçici takip için `VXX/VIXY` + `VIXM` |
| **`ICE BofA MOVE` (Tahvil Vol)** | ICE Data Indices (`Ücretli`) / Yahoo (`^MOVE`) | **`Google` & `Claude`:** `MOVE` FRED'de yoktur ve resmi dağıtım lisanslıdır (`Gemini` ücretsiz listelemişse de üretim güvenilirliği teyit edilmelidir) | **Ücretsiz Deterministik Vekil:** `TLT` 20G Parkinson/EWMA vol veya `σ_20d(DGS10 Δbps)` |
| **S&P 500 PIT Genişliği (`%>200DMA`)** | `Norgate / Sharadar / CRSP` (`Ücretli` PIT üyelik) | Mevcut üyelerle geçmiş genişlik hesabı **survivorship bias** üretir! | MVP: `NYSE A/D` + `NH-NL` + `RSP/SPY` + ARFEZ 40–60 likit evreni + 11 GICS `AR` |
| **Markit `CDX`, Banka `CDS`, Kur Bazisi, `L2/L3`** | S&P / Bloomberg / Refinitiv (`$15.000+/yıl`) | Bireysel/Faz-1 portföy ölçeği için maliyet-etkin değildir | **Faz-1'de GEREKSİZ** (`HYG/IEF + FRED OAS + KRE` %80–92 işlev ikamesi) |

### 8.2. Zorunlu Temporal Alignment Envelope (`10.12` vs `11.12` Kesim Çözümü)
Tüm raporlarda ortaklaşa istenen zaman standardizasyonu `Bölüm 76.9` üzerine şu **9 alanla** mühürlenir:
1. `analysis_timestamp` (UTC ISO-8601),
2. `market_data_cutoff` (en güncel bar kesim zamanı + borsa takvimi),
3. `session_state` (`PRE_MARKET | REGULAR | POST_CLOSE | EOD_SETTLED | HOLIDAY | EARLY_CLOSE | CROSS_TIMEZONE_MIXED`),
4. `asof_session_date` (temsil edilen NYSE seans günü),
5. `cutoff_policy_id` (farklı kesimli iki rapor asla "dün-bugün değişimi" sayılmaz → **`CUTOFF_MISMATCH`**),
6. `data_source` (birincil + fallback kimliği),
7. `data_freshness_s` (tek 24 saat yerine **seri-bazlı SLA tablosuyla** kıyas: intraday `≤15dk`, FRED EOD `T-1`, haftalık `NFCI/STLFSI4` `T-5` iş günü),
8. `stale_data_flag` (`true/false`),
9. `data_quality_status` (`VALID | DELAYED | PARTIAL_PROXY | STALE_FALLBACK | DEGRADED | CONFLICT | MISSING | INVALID`).

**Politika Kuralı (`Claude` & `Google` & `Qwen`):** EWE ana durum geçişi **yalnız tamamlanmış ABD EOD kapanışıyla** hesaplanır. Gün içi/ön piyasa okumaları `provisional` kabul edilir; **yalnız yükseltebilir (Fast-Track veya `Kill Switch`), asla seviye indiremez veya re-entry başlatamaz**.

---

## 9. TARİHSEL KRİZ SENARYOLARI VE DOĞRULAMA PROTOKOLÜ (`BACKTEST_NOT_EXECUTED`)

> **Epistemik Uyarı:** Aşağıdaki kriz analizlerinin tamamı geçmiş literatür/hafızaya (`[HAFIZA]`) dayalı **beklenen sistem davranışıdır**; gerçek kod üzerinde çalıştırılmış simülasyon sonucu değildir.

| Tarihsel Olay | Kriz Dinamiği & Öncü İşaretler `[HAFIZA]` | Hedeflenen / Beklenen Sistem Davranışı | Bilinen Sınır / Test Amacı |
|---|---|---|---|
| **2007–2008 GFC** | `2007` ortasında `HY/CCC OAS`, `OFR FSI`, `NFCI`, `BKX/XLF` & repo stresi bozuldu; `VIX` Eylül 2008'e kadar düşük (`25–30`) kaldı | `2007 Q3–2008 H1` arası `EW → RE`; Lehman haftası (`Eyl 2008`) `SYSTEMIC_CRISIS` (`%20` tavan / `T-BILL_4W`) | `P` ailesinin liderliğini kanıtlar; `VIX3M` `12/2007` sonrası, `SOFR` öncesi `TEDRATE` gerekir |
| **Eylül 2019 Repo** | `16–17 Eyl 2019` gecelik `SOFR` `2.43% → 5.25%` sıçraması; kredi spreadi ve genişlik sakin | Yalnız `FSM` fonlama sinyali → en fazla kısa `EARLY_WARNING`, **2. alan onayı olmadığı için panik satışı YOK** | Tek-alanlı fonlama sıçramasında yanlış alarm bastırma testi |
| **2020 COVID-19** | Dışsal şok (`19 Şub – 23 Mar` `-%34`); zirve öncesi sinyal yok (`~0`), ancak `24 Şub` sonrası `VIX/VIX3M` + `HY OAS` + `TLT` aynı anda patladı | Zirve tahmini **imkânsız (`başarısız olur`)**; `24–27 Şub` **`Z_vel ≥ 3.5` Fast-Track** ile `RE → SC` girip ikinci ayağı keser; Nisan–Mayıs **`RE_ENTRY_PHASED`** ile Fed Put dönüşünü yakalar | Hız bypass'ı + Kill Switch + V-tipi re-entry gecikmesi testi |
| **2022 Faiz / Enflasyon** | `VIX` neredeyse hiç `> 40` kırmadı; `2Y/10Y`, `DFII10` reel faiz, `TLT` vol, `NH-NL` & `60/40` hisse-tahvil korelasyonu çöktü | `2022` başı `EARLY_WARNING → RISK_ESCALATION` (`%50` tavan + duration/tech PRO kırpımı); **`SYSTEMIC_CRISIS` ilan etmemeli** | Kredi krizi olmayan uzun süreli değerleme ayı piyasası testi |
| **Mart 2023 SVB & AI Rallisi** | `KRE/SPY` & `KRE/XLF` çöktü, `MOVE` >140, `2Y` rekor düştü; sonra `Breadth` dar kaldı ama mega-cap AI %24 ralli yaptı | Mart başında `EW/RE` (banka yasağı + PRO banka ölçümü), **`SC` üretmemeli**; yıl boyu kredi/fonlama sakinleşince **`Breadth` tek başına nakde kilitlememeli** | Yanlış sistemik kriz ve dar-ralli "bear trap" testi |
| **Ara 2018 / Ağu 2024 / Nis 2025** | `Ara 2018` kredi+genişlik sert düzeltme; `2024 Yen Carry` & `2025 Tarife` hızlı V-şekilli vol/korelasyon şoku | Kısa süreli `EW/RE` sonrası hızlı temizlik ve anti-stagnation testleri | Yanlış alarm süresi & V-şekilli whipsaw maliyeti testi |

### Zorunlu Doğrulama ve Kıyas Protokolü (`Bölüm 81A` Uyumlu)
1. **Ön Kayıtlı Olay Listesi:** Testten önce kriz (`S&P ≥ %20` veya `≤20 seansta ≥ %10`) ve düzeltme (`%10–20`) pencereleri dondurulur.
2. **Baseline Karşılaştırmaları (`Claude` + `Google`):**
   - `(A)` `Buy & Hold SPY`,
   - `(B)` `Mevcut ARFEZ v7.0 (Kill Switch + S_Regime)`,
   - **`(C) Zorunlu Basit Kıyas Kuralı (Claude)`**: `"S&P 500 < 200DMA VE HY OAS yüzdeliği yüksek → %50 nakit"`,
   - `(D)` `Önerilen GMEW + SRE + PRO`. **Kural:** `(D)` karmaşık mimarisi, net slippage/komisyon sonrası `(C)` basit kuralını anlamlı geçmezse devreye alınmaz (`Bölüm 74 İlke 10`).
3. **Zorunlu Metrikler:** `Crisis Recall` (hedef `≥%80`), `Lead Time` (≥20 iş günü / ilk %5–8 dilim), `False Positive Rate` (`≤1.5/yıl`), `False Alarm Süresi & Kaçırılan Getiri (≤%2.5/yıl)`, `MaxDD Azalması (≥%30–40 hedef)`, `Whipsaw Maliyeti`, `Re-entry Lag`, `Calmar / Ulcer`, `DSR ≥ 0` ve `PBO < 0.50`.
4. **Sızıntı ve Overfit Önlemi:** `Leave-One-Crisis-Out` (ör. 2008/2020 kalibrasyonunu 2022/2023 üzerinde test), aynı zaman-oranlı rastgele plasebo takvimi, blok bootstrap, **`ALFRED` vintage PIT**, `T+1` gecikme ve `PIT S&P` bileşen disiplini.

---

## 10. YANLIŞ ALARM, GECİKME RİSKLERİ VE BAŞARISIZLIK KOŞULLARI

| Risk / Hata Modu | Senaryo Örneği | Mimari Önlem |
|---|---|---|
| **Tek Faktör / Bear Trap** | `2023` zayıf breadth ama güçlü AI rallisi; tek gün VIX sıçraması | `≥2 Bağımsız Aile Kapısı` (`Breadth` & `GMR` tek başına oy hakkısız) |
| **Gecikmeli Uyarı (Lag)** | `Şubat 2020` gibi dışsal ve hızlı çöküş | `Z_vel ≥ 3.5` / `P_vel ≥ 95` 0–1 gün Fast-Track şok yolu |
| **Whipsaw & Nakitte Kilitlenme** | `2020 Nisan`, `Ağu 2024`, `Nis 2025` Fed Put / V-dönüşler | Asimetrik `STABILIZATION_WATCH → RE_ENTRY_PHASED`, anti-stagnation zamanlayıcısı |
| **API Kesintisi / Bayat Veri** | Sağlayıcı arızası, karışık `10.12`/`11.12` saat kesimi | `SINGLE_STALE_FEED_NO_CRISIS`, `CUTOFF_MISMATCH`, eksik veri yükseltmez ama indirmeyi engeller |
| **ETF-NAV Sapması** | `Mart 2020`'de `HYG` likidite iskontosu | `HYG/IEF` yalnızca hız/ikincil vekil; FRED EOD OAS ile çapraz doğrulama |
| **Küçük Portföy Sürtünmesi** | `$1.875` hesapta `$1.50` Midas sabit komisyonu | `<$10.000` kuralı: `EW`'de satış yok (sadece yeni alım `WAIT`), `TRIM` yalnız `RISK_ESCALATION`'da |
| **Küçük Örneklem & Overfit** | `~6–8` tarihsel kriz üzerinde çok parametre | Az parametre, medyan/MAD, basit kıyas kuralı testi, `null == LOCKED` |
| **LLM Halüsinasyonu** | Haber/duygu puanıyla otomatik kriz ilanı | **Kesin Yasak (`Qwen`/`Google`/`Claude`)**: Sistemik risk yalnızca sayısal PIT verilerle hesaplanır |

**Açık Başarısızlık Sınırı:** Sistem **ani dışsal şokları (`2020` hafta sonu/pandemi, ani savaş/siber gap) olay öncesi tahmin edemez** — o alanda birincil koruma `Bölüm 80 Kill Switch` ve `Gap Stress (Bölüm 79.2)` katmanındadır. Ayrıca 4–5 hisseli yoğunlaşmış portföyde faktör regresyonu ve PCA istatistiksel olarak gürültülüdür (`PVS` ağırlıklı olarak tekil/yoğunlaşma riski taşır).

---

## 11. ARFEZ AI v7.0 İLE ENTEGRASYON PLANI

1. **Dokunulmayan Çekirdek:** `Kill Switch (Bölüm 80)` eşikleri/durum makinesi, `252G Tarihsel VaR/ES (Bölüm 76.4)`, `Chandelier / Profit Floor` stop monotonluğu (`Bölüm 79`), `ARFEZ_Score` ana tablosu ve `LIVE_EXECUTION_ALLOWED: false` / `AUTO_EXECUTE_DEFAULT: false` kilitleri aynen kalır.
2. **Kesin Bağlanma Noktaları (`[ŞARTNAME]` Referanslı):**
   - `Bölüm 76.9` (Veri Altyapısı): 9 alanlı `Temporal Alignment Envelope` + `ALFRED` vintage kuralı eklenir.
   - `Bölüm 38.3 & 61.16`: `38.3 Kriter #6` (`>VaR99`) rejim girdisinden temizlenip yalnız `76.4/80`'de bırakılır; mevcut `38.3` (1–5) fast-path olarak korunur.
   - `Bölüm 77 Adım 4, 11, 12, 13, 14 (AL)`: `systemic_state` rejim tabanını (`max(rejim, systemic_floor)`), `λ_EW` ve `Cap_exposure` (`PVS ≤ 0.08`) boyut/nakit sınırlarını belirler; yeni neden kodları: `WAIT("SYSTEMIC_OVERLAY_LOCK")`, `WAIT("EWS_EARLY_CAP")`, `WAIT("FACTOR_CROWDING_OVERLAY")`, `CUTOFF_MISMATCH`, `SYSTEMIC_DATA_DEGRADED`.
   - `Bölüm 77A Adım 5–6 & 78A.6 (SAT)`: `S_Regime` `systemic_floor` ile beslenir; `S_Regime`'in `16.13` puanlık tavan sınırını aşmak için SAT'tan bağımsız **`OVERLAY_REDUCE_REQUEST`** kanalı eklenir.
   - `Bölüm 78.1 (BULGU-007)`: `S_macro (%13)` ve `S_cross_asset (%8)` alt skorları `GMR/FSM/MSR` çıktılarından deterministik beslenebilir; **ancak** `Claude` uyarısı gereği sistemik kriz frenleme gücü toplamsal hisse skoruna değil **kapı ve maruziyet tavanına** bağlanır.
   - `EK-F (`config/thresholds.yaml`) & EK-N`: Yeni `systemic:` bloğundaki tüm sayısal eşikler **`null / OWNER_DECISION_REQUIRED`** olarak başlar (`null == LOCKED`); 17 kanonik Excel sekmesinden `MACRO_REGIME` ve `RISK_METRICS`'e `SRS/SRI`, `N_eff_stress`, `PC1_share`, `market_data_cutoff` eklenir.
3. **Fazlı Geçiş:** `Faz 0 (SHADOW Mode — karar üretir, etkilemez)` → `Faz 1 (Bölüm 81A / ALFRED Walk-Forward + Basit Kıyas Testi)` → `Faz 2 (PAPER + ODR Onayı)` → `İleride Canlı Aday`.

---

## 12. 6 AJAN KARŞILAŞTIRMA, ÇELİŞKİ ÇÖZÜM MATRİSİ VE ÖNCELİKLİ YOL HARİTASI

### 12.1. Ajanlar Arası Önemli Çelişkiler ve A0 Hakemlik Hükümleri (`[ÇELİŞKİ_ÇÖZÜLDÜ]`)

| Çelişki Konusu | Taraf A İddiası | Taraf B / Karşı Kanıt | A0 Nihai Hükmü |
|---|---|---|---|
| **Krizde Chandelier Stop `M` Çarpanı** | `Qwen`: `EARLY_WARNING`'de `M` çarpanını `%10` sıkılaştır (daralt). | `Claude`, `Google`, `Gemini` (`ARFEZ_AI_v7.0.md 76.11.1` & `79B.3`): Krizde `M=3.5 / 4.0` genişletilir ki whipsaw olmasın; çift cezalandırma yasaktır. | **`Qwen` reddedildi.** Stop mesafesi daraltılmaz; küçültme pozisyon boyutu ($\lambda_{EW}$), `exposure_cap` ve `OVERLAY_REDUCE_REQUEST` ile yapılır. |
| **FRED ICE BofA OAS Tarihçesi & VIX3M/MOVE Maliyeti** | `Gemini`: FRED OAS 1996+ tam seri, `^MOVE` ücretsiz. `Qwen`: `VIX` term structure `$50–$100/ay` ücretli. | `Google` & `ChatGPT` & `Claude`: FRED ICE OAS Nisan 2026 itibarıyla **son 3 yılla** sınırlı; `MOVE` FRED'de yok/lisanslı; **Cboe `VIX3M` günlük CSV `2007-12-04`'ten itibaren ücretsiz!** | **`Google/ChatGPT/Claude` doğrulaması esas.** Backtest için kalibre `HYG/IEF + OFR FSI + TLT/DGS10-vol` vekilleri ve Cboe `VIX3M` CSV zorunlu. |
| **Risk İndeksi Türü: Ağırlıklı Skor vs Kapı** | `Gemini/ChatGPT/Qwen/Grok`: Bileşik `SRS` skoru eşikleri (`50/68/82` veya `45/55/70/85`) durumu belirlesin. | `Claude`: Tek ağırlıklı toplam ortalamada şoku gizleyebilir veya tek alanla tetiklenebilir; durum aile kapısıyla belirlenmeli, `SRI` yalnız gösterge olmalı (`Google` hibrit kapıyı savunur). | **Hibrit Gate-First Model (`Google + Claude`):** Durum geçişi için `≥2 Bağımsız Aile Kapısı` + `Hız Bypass` belirleyicidir; `SRS` yalnız ikincil eşik ve izleme göstergesidir. |
| **Portföy Kırpım Yöntemi & PCA Eşiği** | `Qwen`: 60G PCA ile tek faktör tavanını `%40` yap. `Google`: Pro-rata vs risk sıralaması açık. | `ARFEZ 76.4`: `MAX_FACTOR_WEIGHT = 0.30`; `Claude` & `Gemini`: 4–5 hisseli portföyde 60G PCA gürültülüdür; `PORTFOLIO_STRESS_CAP = 0.08` altında Euler `∂L/∂w_i` / `MCTR_i` kullanılmalı. | **`Claude + Gemini` yaklaşımı esas:** Hedef `PVS ≤ 0.08`, kırpım sırası `∂L/∂w_i` / `MCTR_i` + `Exit_Risk_Score` ile yapılır; `%40` tavan önerisi şartnameyle çeliştiği için reddedildi. |
| **`S_macro` (`%13`) ve `S_cross_asset` (`%8`) Rolü** | `Gemini`: `BULGU-007` için bu alanlar `GMR/FSM/MSR` çıktılarından beslensin. | `Claude`: Tüm hisseler aynı makro skoru aldığı için sıralama ayrımı üretmez; sistemik risk hisse puanına değil kapıya gitmelidir. | **İkisi birlikte uygulanır:** `78.1` formül boşluğu görsel/tutarlılık için `GMR/FSM/MSR`'den beslenebilir, ama sistemik koruma yetkisi **yalnız SRE/PRO kapısına** verilir. |
| **Banka CDS & Emir Defteri İhtiyacı** | `ChatGPT`: Banka CDS'yi `ÖNEMLİ` (#9) listeledi; `Qwen` mimaride CDS sayıp tabloda gereksiz dedi. | `Claude`, `Google`, `Gemini`, `Grok`: Banka CDS `$15k+/yıl`; `KRE/XLF/BKX` + `SOFR-IORB` + `FRED OAS` Faz-1'de %80–92 işlev ikamesi sağlar. | **Faz-1'de `GEREKSİZ`.** Ücretsiz `KRE/XLF + SOFR-IORB` ile başlanır. |

### 12.2. Nihai Öncelikli Çözüm Yol Haritası (`ZORUNLU` / `ÖNEMLİ` / `OPSİYONEL` / `GEREKSİZ`)

| Sıra | Bileşen / Karar | Sınıf | Dayanak |
|---|---|---|---|
| **1** | **9 Alanlı `Temporal Alignment Envelope` + `CUTOFF_MISMATCH` + Eksik Veri Asimetrisi** | **`ZORUNLU (P0)`** | Tümü (`10.12`/`11.12` ve hayalet alarm çözümü) |
| **2** | **`Bölüm 38.3 #6` ↔ `61.16` Çelişki Temizliği + Kill Switch `Max-Restrict` Arbitrajı** | **`ZORUNLU (P0)`** | `Google` + `Claude` |
| **3** | **Çekirdek Ücretsiz/Düşük Maliyetli Boru Hattı (`OFR FSI`, `NY Fed SOFR-IORB/TGCR`, `Cboe VIX/VIX3M`, `FRED+ETF HYG/LQD/KRE/RSP`, `T10Y2Y/DFII10/DXY`)** | **`ZORUNLU (P0)`** | Tümü (FRED 3Y & MOVE vekili düzeltilmiş) |
| **4** | **`Systemic Risk Engine` (`G` vs `P/M/E` `≥2 Bağımsız Aile Kapısı`, Düzey+Hız `Z_vel≥3.5`, 4 Durum + Histerezis)** | **`ZORUNLU (P0)`** | Tümü |
| **5** | **`Portfolio Risk Overlay` (`PORTFOLIO_STRESS_CAP=0.08`, Faktör Betaları, `EWMA λ=0.94`, `N_eff/PC1`, `MCTR/∂L/∂w_i` + `<$10k` Komisyon Kuralı)** | **`ZORUNLU (P1)`** | `Claude` + `Gemini` + `Google` |
| **6** | **Kriz Sonrası Re-Entry Merdiveni (`STABILIZATION_WATCH → RE_ENTRY_PHASED` + Plumbing-İlk + Anti-Stagnation)** | **`ZORUNLU / ÖNEMLİ (P1)`** | `Claude` + `Google` + `ChatGPT` + `Gemini` |
| **7** | **Tarihsel Doğrulama (`ALFRED` PIT + `Leave-One-Crisis-Out` + `SPX < 200DMA & HY OAS` Basit Kıyas Şartı)** | **`ZORUNLU (P1)`** | `Claude` + `Google` + `ChatGPT` |
| **8** | **Yavaş Makro/Kırılganlık Zemini (`BIS DSR/Credit-GDP`, `SLOOS`, `Net Likidite`, `UNINVERSION_FLAG`, `Sahm`, `GPR/EPU`)** | **`ÖNEMLİ (P2)`** | `Google` + `ChatGPT` + `Claude` |
| **9** | **Kritzman `Absorption Ratio (ΔAR)`, `CCC-BB` Ayrışması, `VVIX`, `TLT/DGS10` MOVE Vekili** | **`ÖNEMLİ (P2)`** | `Google` + `Claude` |
| **10** | **PIT S&P 500 Bileşenleriyle Tam `%>200DMA` Genişlik Hesabı** | **`ÖNEMLİ (Maliyetli / P2)`** | `Claude` + `ChatGPT` (MVP'de NYSE A/D+NH-NL ile ertelenebilir) |
| **11** | **`SKEW`, Cboe `Implied Correlation`, `SPX GEX`, Faz-2/3 Otomatik Endeks/Opsiyon Beta Hedge** | **`OPSİYONEL (P3)`** | `Claude` + `Gemini` + `Google` |
| **12** | **`Markit CDX`, Banka `CDS`, `ICE MOVE` Lisansı, Çapraz Kur Bazisi, `L2/L3`, Terminal, LLM Kriz Tahmini, `M` Stop Sıkılaştırması, Mini İkinci Kill Switch** | **`GEREKSİZ / YASAK`** | Tümü (uzlaşı & hakem hükmü) |

---

## 13. AÇIKTA KALAN SORUNLAR, VERİ İHTİYAÇLARI VE `OWNER_DECISION_REQUIRED`

1. **`BACKTEST_NOT_EXECUTED` & Kalibrasyon (`null == LOCKED`):** Tüm eşikler (`60/80/50`, `40/58/75`, `50/68/82`, `%90/%70/%40` vs `%75/%50/%20` tavanlar, süreklilik günleri) kalibre edilmemiştir (`OWNER_DECISION_REQUIRED`).
2. **FRED 3-Yıl ICE OAS Boşluğu (`ODR`):** 2008/2020 backtesti için ücretsiz `HYG/IEF` kalibre sentetik OAS + `BAA10Y` + `OFR FSI` mı kullanılacak, yoksa tek seferlik lisanslı tarihçe mi alınacak?
3. **PIT S&P 500 Bileşen Maliyeti (`ODR`):** Genişlik backtestinde survivorship bias'ı sıfırlamak için ücretli `Norgate/Sharadar` alınacak mı, yoksa MVP olarak `NYSE A/D + NH-NL + RSP/SPY + 11 GICS AR` mı dondurulacak?
4. **Core Pozisyon Muafiyeti & Kapsam Dışı Varlık (`ODR`):** `SYSTEMIC_CRISIS` anında Core hisseler (`Bölüm 76.11.1`'deki earnings muafiyeti gibi) korunacak mı; `ASELS` (BIST) gibi kapsam dışı varlıklar `PRO` nakit/beta hesabına nasıl girecek?
5. **Nakit Park Enstrümanı & Küçük Portföy Eşiği (`ODR`):** `CASH_DEFAULT: T-BILL_4W` operasyonel olarak `SGOV/BIL` ETF ile mi tutulacak; `< $10.000` komisyon koruma eşiği kanonikleştirilecek mi?
6. **Gerçek Portföy Verisi & Basit Kuralı Geçme Şartı:** `AK-06` (`EXTERNAL_DATA_REQUIRED`) uyarınca gerçek portföy ekstresi/betaları gelmeden `PVS` hesaplanamaz; kompleks sistem basit `200DMA + HY OAS` kuralını net maliyet sonrası geçemezse devreye alınmamalıdır.
7. **Kod Modüllerinin İnşası (`ChatGPT` 2.2):** `ARFEZ_AI_v7.0.md`'deki çekirdek modüllerin kendisi hâlâ `SPECIFIED_NOT_IMPLEMENTED` statüsündedir; `EWE` eklentisi gerçek kod tabanı + `Bölüm 81A` test koşumu olmadan canlıya alınamaz.

---

## 14. NİHAİ BİRLEŞİK TEKNİK KARAR

Altı uzman raporunun eksiksiz sentezi sonucunda **A0 Nihai Birleşik Teknik Kararı** şudur:

1. **ARFEZ AI v7.0'ın mevcut çekirdeği (`AL/SAT`, `Stop Monotonluğu`, `252G VaR`, `Kill Switch Bölüm 80`, `LIVE_EXECUTION_ALLOWED: false`) korunur; tek bir güvenlik eşiği bile gevşetilmez.** Ancak `Bölüm 38.3 Kriter #6` (`61.16` ihlali), `S_Regime` `16.13p` etkisizlik sınırı ve `PORTFOLIO_STRESS_CAP_PCT = 0.08` bağlantı kopukluğu kapatılmadan sistemik koruma çalıştırılamaz.
2. **Çözüm:** Üç bağımsız radar (`GMR` Kırılganlık, `FSM` Plumbing [Kredi/Fonlama/Banka], `MSR` Piyasa Yapısı [Vol/Genişlik/AR]) → **Gate-First `Systemic Risk Engine`** (`≥2 bağımsız aile + hız bypass + eksik veri asimetrisi + asimetrik histerezis/re-entry`) → **`Portfolio Risk Overlay`** (`PVS ≤ 0.08`, `EWMA λ=0.94`, `N_eff`, `MCTR/∂L/∂w_i` + `<$10k` komisyon koruması) → **`Max-Restrict` `ARFEZ Decision Layer`** hattı **Shadow Mode** ile kurulmalıdır.
3. **Veri ve Doğrulama Disiplini:** Pahalı kurumsal veri (`CDX/CDS/MOVE/L2`) satın alınmaz; ücretsiz `OFR FSI + NY Fed SOFR/TGCR + Cboe VIX3M + ALFRED (NFCI) + ETF Vekilleri` ile başlanır ve **9 alanlı `Temporal Alignment Envelope`** zorunlu tutulur. Mimari, ancak `ALFRED` PIT verileriyle `Leave-One-Crisis-Out Walk-Forward` testini (`2008, 2018, 2019 Repo, 2020, 2022, 2023, 2024–25`) geçip **"S&P < 200DMA + yüksek HY OAS" basit kıyas kuralını net maliyet sonrası yendikten** ve proje sahibi onayları (`null == LOCKED`) alındıktan sonra `ARFEZ_AI_v7.0.md` devam sürümüne kanonikleştirilmelidir.
