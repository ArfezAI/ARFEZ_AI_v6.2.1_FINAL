ARFEZ AI v6.2.1 — A3 (DEEPSEEK) TAMAMLAYICI DOĞRULAMA RAPORU (S3/S4 VE AÇIK NOKTALAR)

Bağlam: Önceki A3 S1/S2 denetim raporunun devamıdır. Şartname ve kod
değiştirilmemiş, yeni sürüm/mimari/prompt tasarlanmamış, çalıştırılmayan hiçbir
test çalıştırılmış gibi sunulmamıştır.

1. S3 Test Sonuçları (Çalışma Zamanı Ortamı Durumu ve Kontrol Akışı Doğrulaması)

Ortam Gerçeği (S3 Durumu): Bu oturumda Python yorumlayıcısı, pytest yürütücüsü
veya SQLite/CI çalışma zamanı mevcut değildir. Bu nedenle pytest
tests/test_sat_v621.py fiilen koşturulmamıştır; gerçek çalışma zamanı S3 sonucu
= YÜRÜTÜLEMEDİ (DOĞRULANAMADI). Aşağıdaki sonuçlar, çalışma zamanı iddiası
olmadan kaynak kod (EK-G.1–EK-G.5) üzerinde yapılan satır-satır kontrol akışı ve
cebirsel izleme (S2/S1) doğrulamalarıdır:

1.  A3-01 Kontrol Akışı İzlemesi (EK-G.4c pipeline.py:run_sat_step + EK-G.4b
    gates.py:PaperTradingGate):

      - run_sat_step sırası: sell_engine.evaluate(...) → store.upsert(pos) →
        (TRIM_*/EXIT ve sell_quantity > 0 ise) store.apply_execution(...) →
        quality = max(0.0, min(1.0, 1.0 - (decision.exit_risk_score / 200.0))) →
        gate.record_signal(sig_id, quality).
      - gate.can_unlock_live(kill_switch_state) fonksiyonu run_sat_step ve
        SellEngine.evaluate içinde hiç çağrılmamaktadır.
      - Doğrulanan mekanizma: PaperTradingGate pozisyon çıkışlarını (TRIM/EXIT)
        bloke etmez; yalnızca can_unlock_live() (Faz 3 → Canlı geçiş kapısı)
        üzerinde avg_q < 0.70 kontrolü yapar. Ancak quality formülü
        Exit_Risk_Score > 60.0 olan her TRIM/EXIT kararında < 0.70 ürettiğinden
        (ör. RISK_ON TRIM_25=70 → 0.65, EXIT=92 → 0.54, LATCHED/HardStop=100
        → 0.50), yüksek riskli geçerli SAT sinyalleri Faz 3 kapısını
        matematiksel olarak kilitler.

2.  A3-02 Adım Adım Hesaplama İzi (EK-G.3 SellEngine.evaluate vs EK-G.5
    _v621_reference_exit_risk):

      - test_asymmetric_tpsl_disabled_preserves_v621_outputs (EK-G.5) girdileri:
        PHASE_1_CORE_ONLY=False, ENABLE_S_VOLUME_INST=True,
        ENABLE_S_VALUATION=True, ENABLE_ASYMMETRIC_TPSL=False;
        _make_market_data() varsayılanları: closes=[100.0]*22, highs=[101.0]*22,
        lows=[99.0]*22, volumes=[10000]*22, ema50=98.0, atr14=2.0, s_trend=30.0,
        s_momentum=25.0, s_regime=20.0, crowding_score=0.30, fund_data=None.
      - SellEngine.evaluate → compute_volume_inst_score adımları:
          - dist_days = 0 (rets = 0, v[1:] > v[:-1] yok) → s_dist = 0.0.
          - ext_atr = (100.0 - 98.0) / 2.0 = 1.0 < 2.5 → s_climax = 0.0.
          - score = 0.55*0 + 0.45*0 = 0.0.
          - crowding_score = 0.30 eklentisi: min(100.0, 0.0 + clip(0.30, 0, 1)
            * 10.0) = 3.0 → S_volume_inst = 3.0.
          - S_valuation = None → etkin ağırlık toplamı
            0.28 + 0.24 + 0.22 + 0.10 = 0.84:
            \text{Exit\_Risk\_Score}_{\text{engine}} = \frac{0.28(30) + 0.24(25) + 0.22(3.0) + 0.10(20)}{0.84} = \frac{17.06}{0.84} = 20.3095 \rightarrow \mathbf{20.31}
      - _v621_reference_exit_risk(md, cfg) (EK-G.5) adımları:
          - compute_volume_inst_score çağrılmaz ve md["crowding_score"] okunmaz;
            "S_volume_inst": 0.0 sabitlenir:
            \text{Exit\_Risk\_Score}_{\text{ref}} = \frac{0.28(30) + 0.24(25) + 0.22(0.0) + 0.10(20)}{0.84} = \frac{16.40}{0.84} = 19.5238 \rightarrow \mathbf{19.52}
      - Sonuç: 20.31 != 19.52 uyumsuzluğu cebirsel olarak kesindir (pytest
        ortamı sağlandığında assertion hatası verecektir).

3.  A3-03 Hash Kapsamı İzlemesi (EK-G.3 & EK-G.5 vs Bölüm 81A.3):

      - EK-G.3 (asym_active == False): d_hash = base_hash =
        sha256(f"{pos.position_id}|{close_t}|{atr14}|{regime}")[:16].
      - EK-G.5: _v621_reference_decision_hash da yalnızca position_id, close,
        atr14, regime girdilerini hash'ler.
      - Sonuç: test_regression_v621_decision_id_stable kendi referans
        fonksiyonuyla tutarlı geçer görünse de Bölüm 81A.3'ün şart koştuğu çıktı
        alanlarını (final_action, Q_final, stop_price, reason_codes,
        confidence_level) hiç doğrulamaz (çıktı regresyonu açısından
        etkisizdir).

2. S4 Veri Doğrulama Sonuçları (Haricî Kaynak Yetenekleri ve Eksik Veri Davranışı)

Hisse / OHLCV Gerçeği: Kullanıcı tarafından güncel bir hisse evreni, ticker
listesi veya tarihsel/canlı OHLCV veri akışı sağlanmamıştır; veritabanı da
kurulu değildir. Bu nedenle tekil hisseler üzerinde fiyat, RSI, ATR veya sinyal
değeri hesaplanmamıştır (DOĞRULANAMADI). Ancak kamuya açık resmî API
dokümantasyonları üzerinden ARFEZ'in veri gereksinimlerinin gerçek dünyada temin
edilebilirliği S4 (haricî kaynak doğrulaması) olarak kontrol edilmiştir:

2.1. Kaynak Bazlı Veri Alanı ve PIT Uygulanabilirliği

| Veri Alanı                                                                 | Doğrulanan Kaynak                                                                     | PIT / asof_date / published_at / Revizyon Karşılığı                                                                                                                                           | Gecikme / Kapsam / Kısıt                                                                                                                                                                                                                                                                                                                                                                                       |
| -------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **ABD Şirket Finansalları (S_fund, S_val, ROIC, PE, EV/EBITDA)** | **SEC EDGAR API** (data.sec.gov/api/xbrl/companyfacts, data.sec.gov/submissions)  | end → asof_date (dönem sonu); filed ve acceptanceDateTime → published_at / available_at; accn + form (10-K/A, 10-Q/A, 8-K Item 4.02) → revision_no ve restatement takibi. | Ücretsiz, API anahtarı yok (User-Agent zorunlu, <10 req/sn). **Kritik PIT riski:** companyfacts aynı dönem için sonraki dosyalardaki karşılaştırmalı/düzeltilmiş rakamları da döndürür; acceptanceDateTime <= decision_time filtresi ve accn tekilleştirmesi uygulanmazsa look-ahead oluşur. company_tickers.json yalnızca güncel ticker'ları içerir (eski/delist ticker eşlemesi ayrıca gerekir). |
| **Makro Veriler (VIX, faiz, enflasyon, GDP)**                            | **FRED / ALFRED API** (api.stlouisfed.org/fred/series/observations, vintagedates) | Gözlem tarihi → asof_date; realtime_start / realtime_end ve vintage_dates → available_at (vintage tarihleri); output_type=4 yalnızca ilk açıklamayı verir.                            | Ücretsiz API anahtarı gerekir. **Kritik PIT riski:** Standart FRED varsayılan olarak bugünün revize değerlerini döndürür; backtest'te mutlaka ALFRED (realtime_start = realtime_end = decision_date veya vintage_dates) kullanılmalıdır.                                                                                                                                                               |
| **ABD OHLCV, İndikatörler (ATR, RSI, EMA/SMA, Vol) ve L1 Spread**  | **Alpaca Market Data API** / **Massive** (eski Polygon.io)                            | Bar zaman damgası (t) ve NBBO quote zaman damgası mevcuttur; split/dividend endpoint'leri düzeltme takibi sağlar.                                                                           | **Alpaca Free:** IEX anlık (kısmi borsa hacmi) veya 15 dk gecikmeli SIP (delayed_sip — ARFEZ DELAYED_15M ile uyumlu); tam anlık SIP ücretli (Algo Trader Plus, $99/ay). **Massive:** Free plan gecikmeli / 5 req/dk; ücretli planlarda L1 NBBO quote + 32K+ aktif/delisted ticker mevcuttur.                                                                                                           |
| **L2 / L3 Emir Defteri & Tarihsel S\&P 500 Üyeliği**                       | **Massive** vs **Databento** / **Norgate Data**                                       | Massive hisselerde **L2/L3 order book yayınlamaz** (yalnızca L1 NBBO + trade tape). L2/L3 için Databento gibi ham borsa akışı, survivorship-free endeks bileşimi için Norgate vb. gerekir.        | ARFEZ Bölüm 76.11.7.3'teki L2_L3_DATA_AVAILABLE = false varsayımı **piyasa gerçekliğiyle uyumludur**.                                                                                                                                                                                                                                                                                                        |

2.2. Hesaplanabilirlik ve Eksik Veri Etiketleme Matrisi

  - OHLCV, ATR(14), RSI(14), EMA/SMA, Hacim, Volatilite: Günlük/dakikalık OHLCV
    sağlandığında deterministik olarak hesaplanabilir. Ancak ücretsiz akışlarda
    yalnızca IEX hacmi kullanılırsa konsolide piyasa hacmi (ADV_20, V_rel,
    Dağıtım Günü) eksik ölçülür; SIP akışı gerekir.
  - Spread ve Likidite Girdileri (Spread_avg, Wick_Penetration_60d):
      - Gerçek L1 NBBO quote varsa: spread_l1_pct kullanılabilir; aksi halde
        EK-F / EK-G.3 yalnızca OHLCV üzerinden 0.10 * (High - Low) / Close
        proxy'si ve 60 günlük alt fitil P75 değeri hesaplar.
  - Veri Eksikliği Durumunda Zorunlu Etiketleme:
      - L2/L3 yok, ancak REALTIME / DELAYED_15M OHLCV veya L1 varsa →
        liquidity_confidence_level = "INFERRED" (Bölüm 76.11.7.1, 79B.4).
      - EOD modunda gün içi / L1 spread ve Wick_Penetration_60d yoksa (None) →
        liquidity_confidence_level = "UNKNOWN", Stop_buffer = k_atr * ATR,
        Intraday_Collar_Breach devre dışı (Bölüm 79B.4; not: EK-G.3 şu an
        wick_pct=None, spread_pct=None durumunda data_mode="EOD" iken bunu
        "UNKNOWN"'a çevirmemektedir).
      - quality_status != "VALID" veya close/high/atr14 None/NaN/<= 0 ise →
        DATA_SANITY_GUARD_ACTIVATED + HOLD (EK-G.3).
      - Temel çarpanlar eksik veya sabit seri (MAD = std = 0) ise → S_Valuation
        = None ve VAL_DATA_MISSING_REWEIGHTED /
        VAL_NO_VALID_MULTIPLES_REWEIGHTED (EK-G.3).
      - Survivorship-free tarihsel endeks snapshot'ı yoksa → Backtest
        LIMITED_DATA (Bölüm 81.2).

3. Önceki Bulguların ve Açık Soruların Nihai Doğrulama Durumu

| Konu / Bulgu                                                                                                     | Nihai Statü                                                                | Kanıt Seviyesi ve Gerekçe                                                                                                                                                                                                                                                                                                                                                                                   |
| ---------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **PaperTradingGate güvenlik çıkışlarını bloke edebilir mi?**                                                     | **YANLIŞ POZİTİF** (Çıkışları bloke etmez)                                 | **S2 (EK-G.4c):** run_sat_step önce sell_engine.evaluate ve store.apply_execution yürütür, gate.record_signal en sonda log tutar; can_unlock_live çıkış yolunda çağrılmaz.                                                                                                                                                                                                                      |
| **EXIT/TRIM için kalite eşiği doğru yerde mi uygulanıyor? (A3-01)**                                            | **KISMEN DOĞRULANDI** (Yer doğru, formül hatalı → Faz 3 kilidi bloke olur) | **S1+S2 (EK-G.4b/4c, Bölüm 85.1):** Kontrolün canlı geçiş kapısında (can_unlock_live) yer alması doğrudur; ancak 1 - exit_risk_score/200 >= 0.70 eşitsizliği yalnızca score <= 60 iken sağlandığından Exit_Risk_Score tetikli TRIM/EXIT (62..100) sinyalleri kapıyı bloke eder.                                                                                                           |
| **A3-02: S_volume_inst referans testiyle gerçek hesaplama aynı girdileri mi kullanıyor? (20.31 vs 19.52)** | **DOĞRULANDI**                                                             | **S2 (EK-G.3, EK-G.5):** Gerçek motor crowding_score=0.30 ile S_volume_inst=3.0 (20.31) üretirken _v621_reference_exit_risk 0.0 sabitler (19.52). Ayrıca crowding_score * 10.0 katsayısı KISIM VI/EK-F'de tanımsızdır.                                                                                                                                                                |
| **A3-03: decision_id ile regression test çıktıları birbirine yanlış mı bağlanmış?**                            | **DOĞRULANDI**                                                             | **S1+S2 (Bölüm 81A.3, EK-G.3, EK-G.5):** d_hash (asym_active=False) ve _v621_reference_decision_hash yalnızca 4 girdi alanını hash'ler; action, Q_final, stop_price, reason_codes, confidence_score çıktılarını doğrulamaz.                                                                                                                                                           |
| **REV-A / REV-B çelişkilerinde esas alınacak kural şartnameden belirlenebiliyor mu?**                            | **KISMEN DOĞRULANDI**                                                      | **S1 (KISIM VI, EK-F, EK-H):** REV-B ve EK-F öncelik kuralıyla 76.11.6 (0.62), 79.1/79.2 (D_struct, Target_blended, 0.10 proxy), 76.11.1 (M/α), 79A.2 (R_gain) ve 86 (tc_util) belirlenebilmektedir. Ancak COLD_START Conf_Mult değeri (75.2 vs 79.2), EK-F TRIM_75_THRESHOLD: 92 vs EXIT_THRESHOLD: 92 çiftliği ve EK-G.3 crowding_score * 10 belirsizdir. |
| **kill_switch_regime_override eksikliği (EK-G.3) & 80.4 tablo çelişkisi**                                  | **DOĞRULANDI**                                                             | **S1+S2 (EK-G.3, Bölüm 80.4 vs 76.11.1):** SellEngine.evaluate RESTRICTED/TRIGGERED/RECOVERING durumlarında rejim override uygulamaz; 80.4 metninde eski v6.2 (M=1.5, α=0.90/0.95) değerleri kalmıştır.                                                                                                                                                                                   |
| **Histerezis (±3), WATCH M daraltma (%20), EOD liq_conf fallback, WATCH statü upsert (EK-G.3/4c)** | **DOĞRULANDI**                                                             | **S2 (EK-G.3, EK-G.4c):** HYSTERESIS_BAND okunmuyor; WATCH'ta eff_m daralmıyor; wick_pct=None, spread_pct=None + data_mode="EOD" iken liq_conf "INFERRED" kalabiliyor; WATCH pos.status'a yazılmıyor.                                                                                                                                                                                 |
| **Çalışma zamanı pytest, Walk-Forward, Ablation (A/B/C/D) ve hisse bazlı S4 OHLCV doğrulaması**                | **DOĞRULANAMADI**                                                          | **Ortam/Veri Yok:** Python test çalıştırıcısı, DEEPSEEK_PROMPT.md, AL/Risk/Backtest modülleri, hisse evreni ve OHLCV verisi sağlanmadı.                                                                                                                                                                                                                                                                   |

4. P0 / P1 / P2 Önceliklendirmesi

  - P0 (Güvenlik, Hesaplama Doğruluğu ve Kapı Kilidi):
    1.  SellEngine.evaluate içine kill_switch_regime_override
        (RESTRICTED/TRIGGERED/RECOVERING) entegrasyonu (EK-G.3) ve Bölüm 80.4
        tablo senkronizasyonu.
    2.  EK-G.3 EOD fallback düzeltmesi (wick_pct is None and spread_pct is None
        → liquidity_confidence_level = "UNKNOWN").
    3.  EK-G.3 crowding_score * 10.0 katsayısının thresholds.yaml / 78A.4'te
        kanonikleştirilmesi veya ayrıştırılması ve
        test_asymmetric_tpsl_disabled_preserves_v621_outputs tutarlılığının
        sağlanması.
    4.  EK-G.3 compute_effective_rr_net çağrısında f_front ve c_round_trip
        parametrelerinin Bölüm 79.2 REV-B formülüyle hizalanması; COLD_START
        modunda Conf_Mult tanımının netleştirilmesi.
  - P1 (Doğrulama, Kalibrasyon Kapısı ve Regresyon):
    1.  pipeline.py PaperTradingGate quality formülünün Exit_Risk_Score ile ters
        orantılı kilitlenmesinin giderilmesi (Bölüm 85.1).
    2.  decision_hash / test_regression_v621_decision_id_stable kapsamına
        action, sell_quantity, new_stop, reason_codes, confidence_score
        alanlarının dahil edilmesi (Bölüm 81A.3).
    3.  SellEngine.evaluate içinde HYSTERESIS_BAND (±3), WATCH (%20 M daraltma),
        run_sat_step WATCH statü güncellemesi ve EK-F eşik okuma
        (TRIM_75_THRESHOLD vs EXIT_THRESHOLD ayrımı).
    4.  Gerçek Python ortamında pytest tests/test_sat_v621.py (S3) ve PIT-uyumlu
        SEC EDGAR + ALFRED + SIP/NBBO veri hattı testlerinin çalıştırılması.
  - P2 (Dokümantasyon Hijyeni ve Tamamlayıcı Kapsam):
    1.  Bölüm 76.11.6 (0.64 → 0.62), 77 Adım 5 (%73 → %75/%70), 77A Adım 7
        (R_max kalıntısı), 80A.2 (TRIM_25 5→1 gün), 86.2 (tc_util), 76.11.3
        (0.95 kalıntısı), EK-E.3.2 statü tablosu ve Bölüm 78 eşiklerinin EK-F'ye
        taşınması.

5. Gerçekten Tamamlananlar ve Hâlâ Doğrulanamayanlar

  - Gerçekten Tamamlananlar:
      - EK-G.1–EK-G.5 kontrol akışı ve matematiksel izlemesiyle A3-01 (çıkış
        bloke etmediği ancak Faz 3 kapısını kilitlediği), A3-02 (20.31 vs 19.52
        sapması), A3-03 (girdi-bazlı hash eksikliği) ve REV-A/REV-B öncelik
        sınırları kesin olarak ayrıştırıldı (S1/S2).
      - SEC EDGAR, FRED/ALFRED, Alpaca ve Massive dokümanları üzerinden ARFEZ
        veri sözleşmesinin (asof_date, available_at, revision_no, DELAYED_15M,
        L2_L3_DATA_AVAILABLE=false) gerçek veri kaynaklarındaki karşılıkları ve
        PIT tuzakları doğrulandı (S4 kaynak/altyapı düzeyi).
  - Hâlâ Doğrulanamayanlar (DOĞRULANAMADI):
      - S3 Çalışma Zamanı: pytest tests/test_sat_v621.py yürütmesi, SQLite
        PortfolioStateStore gerçek DB testleri, AL motoru (risk_engine.py,
        scoring_engine.py, backtest_engine.py, forecast_engine.py) kod
        doğrulaması.
      - S3 İstatistiksel Kabul: Walk-Forward (9 IS / 3 OOS), 4'lü ablation
        (A/B/C/D, PBO < 0.50, DSR >= 0), 100 decision_id canlı regresyon testi.
      - S4 Hisse / Piyasa Hesaplamaları: Kullanıcı tarafından tanımlı hisse
        evreni için gerçek OHLCV, ATR, RSI, hacim, spread ve AL/SAT/BEKLE sinyal
        çıktıları.


ARFEZ AI v6.2.1 — A3 NİHAİ DÜZELTME RAPORU (3 NOKTA YENİDEN DEĞERLENDİRMESİ)

Bu rapor, önceki tamamlayıcı raporda belirtilen üç noktanın düzeltilmiş ve
daraltılmış nihai değerlendirmesidir. Yeni mimari, kod değişikliği veya proje
revizyonu içermez.

1. A3-01 Yeniden Değerlendirmesi (PaperTradingGate Ortalama Kalite Hesabı)

1.1. Önceki İfadenin Düzeltilmesi

Önceki rapordaki "Exit_Risk_Score > 60 olan sinyallerin kapıyı bloke ettiği"
yönündeki genelleme düzeltilmiştir: Exit_Risk_Score > 60 olan tek bir sinyal
canlı geçiş kapısını tek başına bloke etmez.

EK-G.4b (gates.py:PaperTradingGate.can_unlock_live) tekil sinyal eşiğini değil,
kaydedilen tüm benzersiz N adet sinyalin (50 <= N <= 100, hedef 75) aritmetik
ortalamasını kontrol eder:

avg_q = float(np.mean(self.qualities)) if self.qualities else 0.0
if avg_q < self.min_avg_quality:   # 0.70
    return False, f"PAPER_AVG_QUALITY_LOW:{avg_q:.2f}"

EK-G.4c (pipeline.py:run_sat_step) içinde her TRIM_25/50/75/EXIT sinyali için
kalite şu şekilde üretilir:

\text{quality}_k = \text{clip}\left(1.0 - \frac{\text{Exit\_Risk\_Score}_k}{200.0},\ 0,\ 1\right)

Dolayısıyla kapının geçilme koşulu tekil sinyallerin <= 60 olması değil, toplam
N sinyalin ortalamasının <= 60.0 olmasıdır:

\frac{1}{N}\sum_{k=1}^{N} \text{quality}_k \ge 0.70 \iff \frac{1}{N}\sum_{k=1}^{N} \text{Exit\_Risk\_Score}_k \le 60.0

1.2. Toplam Sinyaller Üzerindeki Bileşim Etkisi

run_sat_step yalnızca TRIM_25, TRIM_50, TRIM_75 ve EXIT aksiyonlarını
gate.record_signal içine yazar (HOLD ve WATCH yazılmaz). Bu küme iki farklı
mekanizmadan beslenir (EK-G.3 SellEngine.evaluate):

1.  Düşük skor üreten çıkışlar (\text{quality} > 0.70): R_gain (kâr hedefi)
    kaynaklı TRIM_*/EXIT, FRONT_RUN_TP, düşük skorlu HARD_STOP_BREACHED veya
    CLIMAX_TOP / PARABOLIC_Z_PRICE sinyallerinde Exit_Risk_Score düşük olabilir
    (ör. 20–50 → quality = 0.75–0.90).
2.  Yüksek skor üreten çıkışlar (\text{quality} < 0.70):
      - Exit_Risk_Score eşikli tetiklemeler (RISK_ON trim_score=70,
        NEUTRAL/TRANSITION=65, HIGH_VOLATILITY=62, TRIM_50=75, TRIM_75=85,
        EXIT=92 → quality = 0.54–0.69).
      - Acil çıkışlar (KILL_SWITCH_LATCHED, FUNDAMENTAL_THESIS_COLLAPSE,
        EARNINGS_GAP_REDUCE_10_EXIT → kodda exit_risk_score = 100.0 atanır →
        quality = 0.50).

Net Sonuç: Exit_Risk_Score > 60 olan sinyaller kapıyı yalnızca toplam örneklem
içinde baskın hale gelip genel ortalamayı 60.0 üzerine taşıdığında bloke eder.
Örneğin 75 sinyalin 50'si düşük skorlu R_gain TRIM (Exit_Risk_Score = 35,
quality = 0.825), 25'i EXIT (Exit_Risk_Score = 92, quality = 0.54) ise ortalama
kalite 0.73 >= 0.70 olur ve kapı geçer. Tersine, ayı/bozulma döneminde
Exit_Risk_Score ve acil çıkış ağırlığı baskınlaşırsa ortalama 0.70 altına düşer.

1.3. Kod Hatası mı, Tasarım / Kalibrasyon Sorunu mu?

  - Kod Hatası Değil: Bölüm 85.1 (Paper Trading Gate Kabul Kriterleri, madde 4)
    kalite formülünü ve eşiğini şartnamede açıkça şu şekilde tanımlamıştır:
    "Ortalama sinyal kalitesi — avg_quality ≥ PAPER_MIN_AVG_QUALITY (0.70).
    Kalite = clip(1 − Exit_Risk_Score/200, 0, 1) (EK-G.4 record_signal)."
    pipeline.py ve gates.py bu şartname hükmünü birebir uygulamaktadır.
  - Tasarım / Metrik Kalibrasyon Sorunu: Şartnamede tanımlanan metrik, çıkış
    kararının isabetini (ör. kâr yakalama oranı / PCR veya güven skorunu) ölçmek
    yerine çıkış riski skorunun tümleyenini kullanmaktadır. Bu nedenle aynı
    şartname altında sistem, bozulma riski yüksek (Exit_Risk_Score yüksek)
    dönemlerde ürettiği meşru koruma çıkışlarının ağırlığı arttıkça ortalama
    kalite metriğinde düşüş yaşar.

2. A3-03 Yeniden Değerlendirmesi (Bölüm 81A.3 Regresyon Şartı vs decision_id Hash İçeriği)

2.1. İki Kavramın Ayrıştırılması

1.  Bölüm 81A.3 Regresyon Karşılaştırma Şartı:
      - Metin: "100 rastgele decision_id örneklemi alınır... Aynı girdiler
        (input_snapshot_hash) ile REV-A motoru ENABLE_ASYMMETRIC_TPSL=false
        modunda koşturulur. Çıktı decision_id hash'i karşılaştırılır:
        final_action, Q_final, stop_price, reason_codes, confidence_level. Tüm
        alanlar birebir aynı olmalıdır."
      - Bu şartın özü, belirtilen 5 çıktı alanının (SAT bağlamında action,
        sell_quantity, new_stop, reason_codes, confidence_score) v6.2.1
        referansıyla birebir aynı kaldığının doğrulanmasıdır.
2.  decision_id ve decision_hash İçeriği:
      - Bölüm 77 Adım 14, Bölüm 77A Adım 10 ve EK-F
        audit_trail_sat.REQUIRED_FIELDS incelendiğinde, decision_id yalnızca bir
        kayıt kimliğidir (sat-YYYYMMDD-SYMBOL-NNN), decision_hash ise EK-F
        zorunlu alan listesinde yer almaz; yalnızca EK-G.3 SatDecision veri
        sınıfında tanımlı bir prototip alanıdır.
      - Zorunluluk Değerlendirmesi: Çıktı alanlarının özellikle decision_id
        kimliğinin veya decision_hash alanının içine hash'lenmesi şartnamede tek
        yol olarak zorunlu değildir. Regresyon testi Bölüm 81A.3 gereğini
        doğrudan alan-bazlı (assert d.action == ref_action, vb.)
        karşılaştırmayla da sağlayabilir. Bölüm 81A.3'teki "Çıktı decision_id
        hash'i karşılaştırılır: [5 alan]" ifadesi, bu 5 çıktı alanının
        deterministik eşleşmesinin doğrulanmasını amaçlamaktadır.

2.2. EK-G.5 Testindeki Yanlış Pozitif (False Positive) İhtimali

  - EK-G.3 (sell_engine.py), asym_active == False iken yalnızca 4 girdi alanını
    hash'ler: base_hash =
    sha256(f"{pos.position_id}|{close_t}|{atr14}|{regime}")[:16]
  - EK-G.5 (test_regression_v621_decision_id_stable) ise yalnızca assert
    d.decision_hash == _v621_reference_decision_hash(pos, md) kontrolünü yapar;
    _v621_reference_decision_hash da yalnızca aynı 4 girdiyi hash'ler.
  - Yanlış Pozitif Değerlendirmesi: Test SatDecision içindeki action,
    sell_quantity, new_stop, reason_codes ve confidence_score alanlarının
    hiçbirini doğrudan veya hash üzerinden kontrol etmemektedir. Dolayısıyla
    ENABLE_ASYMMETRIC_TPSL=False iken çıkış mantığı, stop hesabı veya gerekçe
    kodları değişse bile test %100 oranında geçmeye devam edecektir (çıktı
    regresyonunu yakalama kapasitesi sıfırdır; yüksek yanlış pozitif riski).
    (Not: Ayrı bir test olan
    test_asymmetric_tpsl_disabled_preserves_v621_outputs tek bir örnek üzerinde
    exit_risk_score, recommended_order_type ve asymmetric_tpsl_active kontrolü
    yapsa da 100 örneklemli regresyon testindeki bu boşluğu kapatmamaktadır.)

3. S4 Veri Kaynakları — Resmî Dokümantasyon Bağlantıları ve Doğrulanabilen / Doğrulanamayan Bilgiler

Aşağıda yalnızca bu denetim oturumunda resmî dokümanlardan doğrudan
doğrulanabilen bilgiler ile doğrulanamayan (bu nedenle kesin gerçek gibi
sunulmaması gereken) noktalar açıkça ayrılmıştır:

3.1. SEC EDGAR

  - Resmî Dokümantasyon ve Endpoint Bağlantıları:
      - https://data.sec.gov/api/xbrl/companyfacts/CIK##########.json
      - https://data.sec.gov/api/xbrl/companyconcept/CIK##########/us-gaap/AccountsPayableCurrent.json
      - https://data.sec.gov/api/xbrl/frames/us-gaap/AccountsPayableCurrent/USD/CY2019Q1I.json
      - Resmî API ve Webmaster SSS sayfaları (EDGAR Application Programming
        Interfaces (APIs) - SEC.gov; Webmaster Frequently Asked Questions -
        SEC.gov).
  - Doğrulanan Güncel Bilgiler:
      - data.sec.gov JSON REST API'leri kimlik doğrulama veya API anahtarı
        gerektirmez.
      - İsteklerde açıklayıcı User-Agent başlığı zorunludur ve maksimum erişim
        hızı saniyede 10 istektir.
      - 10-Q, 10-K, 8-K, 20-F, 40-F, 6-K ve bunların düzeltilmiş/ek varyantları
        kapsanır; dosyalar yayımlandıkça gün içinde gerçek zamanlı güncellenir.
      - companyfacts tüm dosyalardaki standart XBRL (us-gaap, ifrs-full, dei,
        srt) bildirimlerini birleştirir; frames API'si ise istenen takvim
        dönemine en yakın en son dosyalanmış tek veriyi toplar (bu nedenle
        frames tek başına PIT geçmiş anlık görüntüsü yerine geçmez).
  - Bu Oturumda Doğrulanamayanlar:
      - submissions JSON yanıtındaki birebir alan adları (acceptanceDateTime,
        filingDate, reportDate) ve 8-K Item 4.02 özel şema davranışı resmî SEC
        doküman snippet'lerinden doğrudan doğrulanamadı (site:sec.gov araması
        sonuç döndürmedi).
      - company_tickers.json dosyasının tarihsel/delisted ticker kapsayıp
        kapsamadığı bu oturumda resmî SEC belgesinden doğrulanmadı.

3.2. FRED / ALFRED (St. Louis Fed)

  - Resmî Dokümantasyon ve Bağlantılar:
      - https://api.stlouisfed.org/fred/series/observations
      - https://alfred.stlouisfed.org/help/downloaddata#outputformats
      - ALFRED Portalı: https://alfred.stlouisfed.org ve FRED API Real-Time
        Periods dokümantasyonu (fred.stlouisfed.org).
  - Doğrulanan Güncel Bilgiler:
      - Kayıtlı API anahtarı (api_key) gerektirir.
      - realtime_start ve realtime_end parametreleri YYYY-MM-DD biçiminde kapalı
        aralık tanımlar ve neredeyse tüm URL'lerde varsayılan olarak bugünün
        tarihini alır ("FRED modu" — geçmişe ilişkin bugün bilinen/revize
        değerler).
      - ALFRED kullanıcıları realtime_start / realtime_end veya vintage_dates
        parametrelerini kullanarak tarihin geçmiş bir anında bilinen veriyi (PIT
        vintage) çekebilir.
      - ALFRED indirme biçimlerinde gözlem tarihi, veri değeri, gerçek-zamanlı
        başlangıç/bitiş tarihi ve yalnızca ilk açıklama ("Initial Release Only")
        seçenekleri bulunur.
  - Bu Oturumda Doğrulanamayanlar:
      - API üzerindeki sayısal output_type=4 kod karşılığı ve ayrı
        fred/series/vintagedates endpoint imzası bu oturumdaki resmî
        snippet'lerde doğrudan görülmedi.

3.3. Alpaca Market Data API

  - Resmî Dokümantasyon ve Bağlantılar:
      - https://docs.alpaca.markets/docs/about-market-data-api
      - https://docs.alpaca.markets/reference/stockbars (REST Base URL:
        https://data.alpaca.markets)
      - https://docs.alpaca.markets/reference/corporateactions-1
      - WebSocket akışları: wss://stream.data.alpaca.markets/v2/iex,
        wss://stream.data.alpaca.markets/v2/sip,
        wss://stream.data.alpaca.markets/v2/delayed_sip.
  - Doğrulanan Güncel Bilgiler:
      - Ücretsiz abonelikte yalnızca tek borsa olan IEX canlı verisi (v2/iex)
        veya 15 dakika gecikmeli tüm piyasa SIP verisi (v2/delayed_sip) sunulur;
        ücretsiz planda son 15 dakikalık SIP verisine erişim yoktur.
      - Tam canlı SIP verisi (v2/sip) Algo Trader Plus aboneliği gerektirir.
      - Tarihsel API hız sınırı ücretsiz planda 200 istek/dk, ücretli planda
        10.000 istek/dk'dır.
      - Kurumsal aksiyonlar (REVERSE_SPLIT, FORWARD_SPLIT, UNIT_SPLIT,
        CASH_DIVIDEND vb.) ayrı API referansı altında sağlanır.
  - Bu Oturumda Doğrulanamayanlar:
      - Algo Trader Plus güncel aylık ücreti, eşzamanlı WebSocket sembol limiti
        ve tarihsel yıl derinliği resmî Alpaca doküman snippet'lerinden doğrudan
        doğrulanmadı.

3.4. Massive (eski Polygon.io)

  - Resmî Dokümantasyon ve Bağlantılar:
      - https://massive.com/docs/llms.txt ve
        https://massive.com/docs/rest/llms.txt
      - https://massive.com/docs/rest/stocks/market-operations/exchanges
      - Endpoint'ler:
        /v2/aggs/ticker/{stocksTicker}/range/{multiplier}/{timespan}/{from}/{to},
        /v3/reference/tickers/{ticker} (active=false ile delisted ticker'lar,
        cik, composite_figi, delisted_utc, list_date), /v3/snapshot, WebSocket
        wss://delayed.massive.com/stocks.
  - Doğrulanan Güncel Bilgiler:
      - Hisse plan erişim seviyeleri (/v2/aggs dokümanı): Stocks Basic ($0 —
        End-of-day, düşük dakika çağrı limiti), Stocks Starter ($29/ay — 15 dk
        gecikmeli), Stocks Developer ($79/ay — 15 dk gecikmeli), Stocks Advanced
        ($199/ay — Real-time).
      - Hisse teklif endpoint'leri (Quotes, Last Quote) en iyi alış/satış
        (top-of-book) NBBO (L1) fiyatlarını, miktarlarını (Ekim 2025 itibarıyla
        round lot yerine pay adedi cinsinden) ve borsa zaman damgalarını
        döndürür.
      - Ticker referans uç noktası active=false filtresiyle delisted hisseleri
        ve delisted_utc tarihini sorgulamayı destekler.
      - Kripto için sunulan Level 2 WebSocket akışı 11 Ağustos 2025'te
        sonlandırılmıştır.
  - Bu Oturumda Doğrulanamayanlar:
      - Hisse tarafında L2/L3 verisinin hiçbir kurumsal/özel pakette
        bulunmadığına dair kesin negatif hüküm, toplam delisted ticker sayısı ve
        üçüncü taraf sağlayıcıların (Databento, Norgate Data vb.) kapsamı bu
        oturumda resmî dokümanlardan doğrulanmadı; yalnızca doğrulanan hisse
        quote endpoint'lerinin L1 NBBO ile sınırlı olduğu tespit edildi.
      - Kullanıcı tarafından hisse evreni ve OHLCV verisi verilmediği için
        gerçek hisse bazlı ATR, RSI, Spread_avg veya sinyal hesaplaması
        yapılamamıştır (DOĞRULANAMADI).
