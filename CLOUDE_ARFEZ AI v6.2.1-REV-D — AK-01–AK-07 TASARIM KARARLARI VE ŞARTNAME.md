ARFEZ AI v6.2.1-REV-D — AK-01–AK-07 Tasarım Kararları Raporu
Hazırlayan: Claude · Tarih: 2026-12-07 · Bağlayıcı kaynak: GOOGLEAI_ARFEZ_AI_MASTER_SPEC_v6.2.1_REV-D.md (depodaki adı; görev metnindeki ARFEZ_AI_MASTER_SPEC_v6.2.1_REV-D.md ile aynı belge). Depoda dosya değiştirilmedi, kod yazılmadı, test çalıştırılmadı. Satır numaraları (L…) bu dosyaya aittir.
1. Yönetici özeti ve genel karar
Kilitler. Yedi kilidin tamamı korunuyor (LIVE_EXECUTION_ALLOWED, AUTO_EXECUTE_DEFAULT, PHASE_1_CORE_ONLY, ENABLE_ASYMMETRIC_TPSL, ENABLE_CAPITAL_ROTATION, ENABLE_S_VOLUME_INST, ENABLE_S_VALUATION). Bu raporun hiçbir önerisi bir bayrağı açmaz. Önerilen yeni bayrak (ENABLE_PYRAMIDING) false gelir; bazı yeni sayısal parametreler bilerek null bırakıldı ve null iken ilgili kapı kapalı kalır (fail-closed).
Yedi karar (tek cümle):
• AK-01 — Statik YAML kilidi ile çalışma zamanı yetkisi birlikte (VE) gerekir; komite onayı Ed25519 imzalı, 2/3 quorum, TTL'li, tek kullanımlık nonce'lu ve config_hash'e bağlı. HMAC komite onayında kullanılmaz.
• AK-02 — 1 − Exit_Risk_Score/200 kaldırılır; sonuç tabanlı (koruma + karar değeri + whipsaw) kalite formülü ve kalıcı depoda “son 100 değerlendirilmiş sinyal” penceresi gelir; eşik Faz-2'de kalibre edilene kadar kapı kapalıdır.
• AK-03 — Crowding katkısı yalnızca asimetrik mod gerçekten aktifken uygulanır; 20.31 ≠ 19.52 sapmasının nedeni analitik olarak bulundu.
• AK-04 — TRIM_25 cooldown = 1 NYSE seansı korunur; ancak cooldown'un tanımı (seans bazlı), yükseltme muafiyeti (+3 marjla) ve aksiyon öncelik sırası düzeltilir.
• AK-05 — Tek schemas/ sözleşmesi (35 kalıcı + 4 türetilmiş alan), ±3 Schmitt histerezisi (2 yeni alan), PYRAMID_CANDIDATE Faz-1/2'de üretilmez, sabitler EK-F'e taşınır, eksik-veri varsayılanları kaldırılır.
• AK-06 — MIN_PRICE_USD ≥ 5 korunur; evren üç katmanlı olur; SEC doğrulaması CIK + form türü + PIT damgalı prosedürle yapılır; gerçek veri gerektiren kalemler ayrı listelendi (SKHY için güncel basın bulgularıyla).
• AK-07 — %35 ve 6σ birlikte (VEYA) yalnızca “şüphe” tespitidir; şüpheli bar karantinaya alınır, kurumsal aksiyon takvimi + ikinci kaynakla doğrulanır ve ya CONFIRMED_REAL olur ya da HOLD + SAT_DATA_WARNING kalır.
Okuma kapsamı ve sınırlar.
• Açık Konular belgesini tam, ana şartnamenin ilgili bölümlerini (76.7, 76.8, 76.11, 76.12, 77, 78A.4–78A.8, 80A, 85.1, EK-F, EK-G.2–G.5) ve envanterin ilgili satırlarını okudum. DEGISIKLIK_LISTESI ve DENETIM_RAPORU tam okunmadı; SON_TUTARLILIK yalnız ilk bölümüyle okundu.
• KALANDENETİMLER.md v7, A1 raporları, broker ve SEC verisi depoda yok.
• Hiçbir test çalıştırılmadı; sayısal türetmeler elle aritmetiktir.
• Dış bilgi yalnız SKHY için web aramasıyla toplandı (AK-06). Standart ve regülasyon atıfları (RFC 8032, RFC 8785, SEC fair-access politikası) genel bilgidir; uygulama öncesi güncel sürümleriyle doğrulanmalıdır.
Şartnamede önceden listelenmemiş ek bulgular (ayrıntı ilgili AK'da):
1.  PCR / PPR / whipsaw / “erken-geç satış maliyeti” adlandırılmış ama hiçbir yerde formülle tanımlı değil; 76.11.0 metni “PPR”, YAML BACKTEST_MIN_PCR diyor (AK-02).
2.  can_unlock_live 100'den fazla sinyalde kapıyı kapatıyor (min ≤ n ≤ max): daha çok kanıt, kapıyı geçilemez yapar (AK-02).
3.  Cooldown yalnız tekrarı değil yükseltmeyi de engelliyor (80A.3, EK-G.3 L8022); günlük döngüde “1 iş günü” zaman damgası karşılaştırmasıyla fiilen sıfır uzunlukta olabilir (AK-04).
4.  EK-G.3 aksiyon zincirinde DIST_DAYS_HIGH ve climax/parabolik TRIM'ler, ERS ≥ 92 EXIT'ten önce değerlendiriliyor (L8026–L8034): öncelik tersliği (AK-04).
5.  Data Sanity Guard, Kill Switch LATCHED kontrolünden önce çalışıyor (L7748 → L7787): bozuk veri LATCHED EXIT'ini bastırır (AK-07).
6.  Eksik girdi için uydurma varsayılanlar: hedef fiyat close×1.15, adv_20 = 50M, median_spread = 0.015 (L8000–8011, L8344); eksik likidite verisini “likit” gibi gösterir (AK-05).
7.  confidence_score = 100 − ERS×0.5 (L8083) kalibre güven değildir; 78A.7'ye göre 200'den az SAT kararında INSUFFICIENT_SAT_CALIBRATION_DATA olmalıdır (AK-05).
2. AK-01 — Canlı işlem yetkilendirme mimarisi
Statü: OWNER_APPROVAL_REQUIRED (mimari önerilir; komite yapısı, TTL değerleri ve anahtar saklama yetkisi sahibine aittir; uygulama doğrulaması ayrıca RUNTIME_VALIDATION_REQUIRED).
REV-D'deki durum. 76.11.0 (L3778–3846): LIVE_EXECUTION_ALLOWED statik kilit; açılış için üç koşul (Gate UNLOCK_READY + imzalı komite kaydı + thresholds.yaml commit'i). 76.12/2: komite onayı yalnız RBAC/imzalı kayıtla geçerli. 85.1: Gate salt-okunur. Açık bırakılan: “statik YAML mı, AuthorizationService mi” ve PKI/quorum/TTL/nonce. Envanter V8-06: v7 referans kodunda verify_ks_override_auth yalnız len(signature) >= 16 kontrol ediyor (bu kod depoda yok; envanter üzerinden biliniyor).
Neden önemli. Bu, gerçek parayı emre bağlayan tek kapı. Uzunluk kontrolü imza doğrulaması değildir; 16 karakterlik herhangi bir metin “onay” sayılır.
Seçenekler.
• A — Statik YAML + GitOps release gate. Artı: tek doğruluk kaynağı, çalışma zamanında saldırı yüzeyi yok, imzalı commit ile denetlenebilir. Eksi: açık/kapalı süresiz; “şu an, bu kapsamda izin var mı” sorusunun karşılığı yok; geri çekmek yeniden deploy ister; replay kavramı yok.
• B — Çalışma zamanı AuthorizationService + DB. Artı: süreli, kapsamlı, iptal edilebilir, tek kullanımlık. Eksi: yeni saldırı yüzeyi (DB, anahtar yönetimi), operasyonel yük; tek başına kullanılırsa “config false ama çalışma zamanı izinli” durumu doğar ve 76.11.0'ın statik-kilit ilkesini anlamsızlaştırır.
Karar: A VE B (iki bağımsız kilit, ikisi birlikte). Statik bayrak “bu yetenek açılabilir mi”, çalışma zamanı belirteci “şimdi, bu kapsamda izinli mi” sorusunu yanıtlar. Biri eksikse LIVE kapalıdır. Servis erişilemezse, saat/imza/hash doğrulanamazsa sonuç kapalıdır (fail-closed).
Nihai mimari.
1.  Gate raporu: can_unlock_live() salt-okunur kalır; ayrıca değişmez bir gate_report (pencere sinyal kimlikleri, bileşen skorları, config_hash) üretilir ve SHA-256 özeti saklanır.
2.  Onay kaydı (LiveUnlockApproval) — imzalanan alanlar: approval_id, purpose (LIVE_UNLOCK), spec_version, config_hash, gate_report_hash, scope (hesap kimliği, evren özeti, günlük azami nominal, azami emir sayısı), not_before, expires_at, nonce (≥ 128 bit), imzacı key_id'leri.
3.  İmza: komite onayı için Ed25519 (RFC 8032); kanonik serileştirme (örn. RFC 8785 JCS) + alan ayrımı öneki (ARFEZ-LIVE-UNLOCK-v1). HMAC-SHA256 komite onayında uygun değil: paylaşılan sır, imzacıların birbirini taklit edebilmesi demektir ve 2/3 quorum'un anlamını siler; HMAC yalnız tek güven alanındaki iç bütünlük için (örn. audit hash zinciri) kalır. Kriptografi elle yazılmaz; denetlenmiş kütüphane (libsodium/PyNaCl veya cryptography) kullanılır.
4.  Quorum: 2/3; üç ayrı kimlik/rol (Proje Sahibi, Risk Komitesi üyesi, Güvenlik Sorumlusu); aynı anahtarın iki imzası sayılmaz; açma talebini başlatan/deploy eden kişi onaylayıcı sayılmaz. Karar yetkisi sahibe aittir: komite fiilen tek kişiyse quorum bağımsız kontrol sağlamaz; bu durumda talep ile etkinleştirme arasında zorunlu bekleme süresi ve ayrı cihazdaki ikinci anahtar telafi kontrolü olarak önerilir.
5.  TTL (iki katman): onay tüketim penceresi (başlangıç önerisi 24 saat) ve canlı oturum süresi (başlangıç önerisi en fazla 5 NYSE seansı; yenileme yeni quorum ister). Bu sayıların REV-D'de dayanağı yoktur; EK-F parametresi olarak Risk Komitesi onaylar.
6.  Nonce: tek kullanımlık; used_nonces tablosunda UNIQUE; tüketim, oturum kaydıyla aynı transaction'da yapılır; tekrar kullanım → ret + SECURITY_REPLAY_ATTEMPT audit kaydı.
7.  Bağlama: onay config_hash'e bağlıdır; thresholds.yaml değişirse onay geçersiz olur.
8.  Doğrulama noktası: execution_adapter'da emir iletiminden hemen önce (gate'te değil); başlangıçta ve her oturumda; saat sapması toleransı kısa (öneri ≤ 60 sn).
9.  Anahtarlar: özel anahtar sunucuda ve ajan bağlamında bulunmaz (76.12/4 ile uyumlu); donanım anahtarı/HSM tercih edilir; anahtar kaydı (key_id, durum ACTIVE/RETIRED/REVOKED, geçerlilik aralığı); düzenli rotasyon (öneri 12 ay) ve şüphede acil rotasyon; iptal edilen anahtarın tüketilmemiş onayları geçersizdir.
10.  Asimetri: açmak quorum ister; kapatmak/iptal etmek tek yetkili (veya Kill Switch) ile mümkündür. LATCHED oturumu anında düşürür. Aynı mekanizma Kill Switch reset onayı için (purpose = KS_RESET) kullanılır; verify_ks_override_auth bununla değişir.
Zorunlu güvenlik kontrolleri (kabul testleri): sahte imza; quorum altı; aynı imzacı iki kez; süresi dolmuş; not_before öncesi; replay; config_hash uyuşmazlığı; iptal edilmiş anahtar; yanlış purpose (KS_RESET onayıyla LIVE_UNLOCK denemesi); yanlış scope; saat sapması; servis kapalıyken fail-closed; LLM/sohbet metniyle açma denemesi → ret.
Canlı işlem öncesi onay zinciri.
1.  AK-08/09 kapanmış olmalı: gerçek kod, CI, güvenlik incelemesi.
2.  Faz-2 kapısı geçilmiş olmalı (81A; PF ≥ 1.25, PCR ≥ 0.60, MaxDD ≤ 0.20, PBO < 0.50).
3.  Paper gate (AK-02'deki yeni formülle) UNLOCK_READY vermiş ve gate_report_hash üretilmiş olmalı.
4.  Sahibin yazılı kararı kayda geçmeli.
5.  Quorum imzalı onay oluşmalı.
6.  İmzalı commit/tag ile LIVE_EXECUTION_ALLOWED: true yapılmalı; CI, onaydaki config_hash ile commit'i eşlemeli.
7.  Deploy ve çalışma zamanı oturum belirteci.
8.  İlk oturumlar sınırlı kapsamda; AUTO_EXECUTE_DEFAULT false kalır, her emir kullanıcı onaylıdır (85.1). AUTO_EXECUTE_DEFAULT'ı açmak ayrı bir karardır ve bu raporda önerilmiyor.
REV-D'de değişecekler. 76.11.0 (üç koşul → bu zincir; çalışma zamanı oturum yetkisi eklenir; AK-01 notu kapanır); 76.12/2 (onay şeması); 85.1/6 ve kapanış paragrafı (“statik mi AuthService mi” → A VE B); 80.2–80.3 (KS reset onayı); EK-F'e yeni live_authorization: bloğu (SIG_ALG, QUORUM_REQUIRED, QUORUM_POOL, APPROVAL_TTL_HOURS, SESSION_TTL_TRADING_DAYS, NONCE_MIN_BITS, CLOCK_SKEW_SECONDS, KEY_ROTATION_MONTHS, FAIL_CLOSED, BIND_CONFIG_HASH; TTL ve rotasyon değerleri sahibin onayına bağlı); EK-G.4b (davranış değişmez; gate_report_hash eklenir); EK-G.5 (negatif testler); 82.2 (yeni authorization_service modülü).
3. AK-02 — PaperTradingGate kalite formülü
Statü: RUNTIME_VALIDATION_REQUIRED (formül ve politika önerilir; eşikler Faz-2 verisiyle kalibre edilmeden sonuçlanamaz).
REV-D'deki durum. EK-G.4c: quality = clip(1 − exit_risk_score/200, 0, 1); 85.1/3–4: 50/75/100 sinyal ve avg_quality ≥ 0.70; EK-G.4b: bellek içi depo, can_unlock_live koşulu min ≤ n ≤ max ve n ≥ target.
Sorunlar.
1.  Formül sonucu değil, karar anındaki risk skorunu ölçer. ERS ≥ 65 olan her meşru TRIM/EXIT sinyali ≤ 0.675 alır; ortalamanın 0.70'e ulaşması için ortalama ERS ≤ 60 gerekir, oysa sinyaller ERS ≥ trim_score (rejime göre 55–70) ile üretilir. Kapı, doğrulamak istediği davranışı cezalandırır. Düşük ERS ile tetiklenen R-gain/climax/parabolik trim'ler ödüllendirilir; ERS'si düşük bir stop-out ise “yüksek kalite” çıkar.
2.  n > 100 olunca can_unlock_live yanlış sonuç verir: daha çok kanıt kapıyı kapatır. 85.1'deki “rolling mü, sert durdurma mı” sorusunun cevabı sert durdurma olamaz; kanıt kesilirse kapı kararı, o ana denk gelen şansa bağlanır.
3.  Depo bellek içi: yeniden başlatma tüm kanıtı siler.
4.  PCR, PPR, whipsaw ve erken/geç satış maliyeti adlandırılmış ama tanımsız; Faz-2 metni “PPR ≥ 0.60”, YAML BACKTEST_MIN_PCR: 0.60 diyor.
Seçenekler. A: sonuç tabanlı kalite + kalıcı depo (Açık Konular önerisi). B: mevcut formülü kalibre etmek (clip(1 − (score − 50)/150, 0, 1)) veya 0.70'i oynatmak. B, ERS'yi “kalite” saymaya devam eder; gerçek sinyal başarısını ölçmez ve eşiği oynatmak ölçüt hatasını gizler. Karar: A.
Önerilen kesin formül.
quality_i = Q_data_i × ( 0.40·Q_prot_i + 0.35·Q_dv_i + 0.25·Q_wsf_i )
Notasyon: sinyal i; P_i paper dolum fiyatı (Bölüm 81.3 dolum modeli); R_i giriş anındaki birim risk (avg_entry − initial_stop); H = 10 NYSE seansı değerlendirme ufku (EXIT_COOLDOWN_DAYS ile hizalı); tüm fiyatlar PIT (available_at ≤ değerlendirme zamanı).
• Q_prot (koruma, ağırlık 0.40): HWM_i − P_entry ≥ 1.0·R_i ise PCR_i = (P_i − P_entry)/(HWM_i − P_entry) ve Q_prot = clip(PCR_i, 0, 1); aksi halde (kâr zirvesi 1R'den küçük; kayıp sınırlama) L_i = max(0, P_entry − P_i)/R_i ve Q_prot = clip(2 − L_i, 0, 1) (≤ 1R kayıp → 1, ≥ 2R → 0). PCR tek isimdir; “PPR” kullanımdan kaldırılır.
• Q_dv (karar değeri = erken/geç satış maliyeti, 0.35): DV_i = (P_i − Close_{t_i+H})/R_i, Q_dv = clip(0.5 + 0.25·DV_i, 0, 1) (satıştan sonra 2R düşüş → 1; 2R yükseliş → 0).
• Q_wsf (whipsaw'sız, 0.25): W_i = 1 eğer sonraki k seansta max(High) ≥ P_i + 1.5·ATR14_{t_i} (k = 5 TRIM, k = 10 EXIT); Q_wsf = 1 − W_i.
• Q_data ∈ {0,1}: karar girdileri PIT ve VALID idi VE sonradan yeniden doğrulama (ikinci kaynak, kurumsal aksiyon düzeltmesi) karar yönünü değiştirmedi. 0 alan sinyal elenmez, 0 olarak sayılır (veri sorununun saklanmasını önler).
Ağırlıklar (0.40/0.35/0.25), 1.5·ATR, k ve 0.25 eğimi REV-D'de dayanaksızdır: geçicidir. Duyarlılık kuralı: ağırlıklar ±0.10 oynatıldığında kapı sonucu değişiyorsa sonuç kırılgan sayılır ve kapı geçmez.
Kapı ölçütleri (85.1/3–4'ün yerine).
• Pencere: kalıcı depodaki tüm sinyaller tutulur; değerlendirme, karar zamanına göre son 100 EVALUATED sinyaldir (seçici eleme yok); ≥ 75 (hedef) gerekir; 50 mutlak alt sınırdır. Ufku dolmamış sinyal PENDING sayılır, sayıya girmez. PAPER_MAX_SAT_SIGNALS kayıt sınırı olmaktan çıkar → PAPER_WINDOW_SIGNALS = 100.
• Kalite: ortalama kalite için tek yönlü %95 alt güven sınırı (sembol-hafta kümeli bootstrap) ≥ PAPER_QUALITY_LB_MIN. Bu eşik, aynı formülle Faz-2 OOS'ta kalibre edilip önceden dondurulana kadar null kalır; null iken kapı QUALITY_THRESHOLD_UNCALIBRATED ile kapalıdır. 0.70 eski formüle aittir, yenisine taşınmaz.
• PCR: PCR uygulanabilir alt kümede (n ≥ 30) medyan PCR ≥ 0.60 (mevcut BACKTEST_MIN_PCR).
• Whipsaw: whipsaw'sız oran ≥ PAPER_MIN_WSF_RATE (Faz-2'de kalibre; null = kapalı).
• Çeşitlilik (öneri, sahibin onayı): tek sembol ≤ %20; ≥ 10 farklı sembol; ≥ 8 hafta aralık.
• Veri bütünlüğü: Q_data = 0 oranı ≤ %5 ve UNEVALUATABLE (delisting/halt) oranı ≤ %5; aşılırsa kapı kapanır, sinyaller elenmez.
0.70 istatistiksel olarak anlamlı mı? Tek başına hayır. Kalite [0,1] aralığında ve standart sapma ~0.25 varsayılırsa (varsayım): n = 75 → SE ≈ 0.029, %95 yarı genişlik ≈ ±0.057; n = 100 → ±0.049. 50–100 sinyal ancak ~0.10'luk farkları ayırır; sinyaller sembol/rejim kümelenmesi gösterdiğinden etkin örneklem daha küçüktür ve 0.70'in dayandığı bir temel çizgi yoktur. Paper gate bu yüzden kalibrasyon kanıtı değil duman testi olarak çerçevelenmeli (Isotonic kalibrasyon için SAT_OOS_DECISION_MIN = 200 zaten ayrı bir OOS havuzu ister). Ayrıca 4 hisseli gerçek portföy (AK-06) 75 sinyali makul sürede üretemez; paper gate, AL motorunun evrenden açtığı simüle çok pozisyonlu bir portföyde koşmalıdır.
Kalıcı depo ve eksik veri davranışı. SQLite (WAL) ile başlanır, çok işlemli kullanımda PostgreSQL'e geçilir. paper_signals tablosu append-only; signal_id UNIQUE; durum PENDING → EVALUATED | UNEVALUATABLE; EVALUATED satırı değişmez (düzeltme = ters kayıt); her gate değerlendirmesi pencere kimlikleri + bileşen skorları + config_hash ile özetlenip gate_report_hash olarak saklanır. Eksik/yetersiz durumda kapı kapalıdır ve gerekçe kodu verir: PAPER_SIGNAL_COUNT_INSUFFICIENT, PAPER_EVAL_PENDING, QUALITY_THRESHOLD_UNCALIBRATED, PAPER_DATA_INTEGRITY_FAILED, PAPER_CONCENTRATION. Eksik bileşen asla doldurulmaz (imputasyon yok).
REV-D'de değişecekler. 85.1/3–4 (yukarıdaki ölçütler); 76.11.0 rollout_gates ve Faz-3 paragrafı (PAPER_MAX_SAT_SIGNALS → PAPER_WINDOW_SIGNALS; yeni parametreler null); PCR/PPR birleştirmesi ve formül tanımları (78A.7 kalibrasyon paragrafı veya 85.1'e yeni alt başlık); EK-F rollout_gates; EK-G.4b (record_signal → create_signal + finalize_signal, pencere mantığı, kalıcı depo); EK-G.4c (kalite satırı kaldırılır); EK-G.5 (test_paper_gate_blocks_until_75_signals_and_approvals sabit 0.85 kalite yerine bileşenlerle; 101. sinyal ve yeniden başlatma testi eklenir); 81A.4 (metrik tanımları).
4. AK-03 — Crowding katsayısı ve geriye dönük uyumluluk
Statü: RECOMMENDED.
REV-D'deki durum. EK-G.3 L7636–7639: score = min(100, score + clip(crowding, 0, 1) × 10.0); çağrı yeri L7858 crowding_score=md.get('crowding_score') koşulsuzdur. 76.11.0: asimetrik modül kilitliyken (ENABLE_ASYMMETRIC_TPSL=false VEYA COLD_START VEYA PHASE_1_CORE_ONLY=true) çıktılar v6.2.1 ile birebir aynı olmalıdır. EK-F 10.0'ı kanonikleştirmemiştir (REV-D-15: RED).
Sapmanın nedeni (analitik türetme, test koşulmadan). Test yapılandırması (BASE_CFG): PHASE_1_CORE_ONLY=False, ENABLE_S_VOLUME_INST=True, S_valuation=None (fon verisi yok) ⇒ ağırlıklar 0.84 payı üzerinden normalize edilir: trend 0.3333, momentum 0.2857, hacim 0.2619, rejim 0.1190. Girdiler S_trend=30, S_momentum=25, S_regime=20; düz hacim/kapanış ⇒ dağıtım günü 0, climax 0 ⇒ S_vol = 0. Referans (v6.2.1): 30×0.3333 + 25×0.2857 + 0 + 20×0.1190 = 19.5238 → 19.52. Motor ise crowding_score varsayılanı 0.30'u S_vol'e 0.30 × 10.0 = 3.0 puan olarak ekler ⇒ 19.5238 + 3.0×0.2619 = 19.5238 + 0.7857 = 20.3095 → 20.31. Fark 10 × 0.30 × (0.22/0.84) = 0.79'dur: sapmanın tek kaynağı, crowding teriminin asimetrik-mod kilidinden bağımsız çalışmasıdır. (REV-D denetimi aynı 30/31 sonucunu stdlib-shim ortamında gözlemlediğini belirtir; bu türetme bağımsızdır.)
Seçenekler. A: asimetrik mod kilitliyken katkı 0, aktifken kalibreli katsayı. B: 10.0'ı EK-F'e yazıp referansı güncellemek; bu, ENABLE_ASYMMETRIC_TPSL=false iken v6.2.1 skorunu değiştirir, 76.11.0 kilidiyle çelişir ve 10.0'ın kalibrasyon/ablation dayanağı yoktur. Karar: A.
Nihai katsayı politikası.
• Faz-1 (PHASE_1_CORE_ONLY=true): S_Volume kapalı; crowding_score okunmaz, katkı yoktur.
• Faz-2a (S_Volume açık, asimetrik mod kilitli — üç koşuldan biri sağlanıyor): S_Volume = 0.55·S_dist + 0.45·S_climax; crowding_score yalnız audit'e gölge değer olarak yazılır, skora eklenmez. Çıktı v6.2.1 ile birebir.
• Faz-2b (asym_active = true, üç koşulun hepsi): S_Volume = clip(0.55·S_dist + 0.45·S_climax + CROWDING_CONTRIBUTION_MAX_POINTS × clip(crowding, 0, 1), 0, 100). Parametre EK-F'te null başlar; asimetrik modun açılması için null olmamalıdır. Değer, 81A ablation'ında aday ızgara {0, 5, 10} üzerinde (PBO kontrolüyle) seçilir; 0 geçerli bir sonuçtur. Etki üst sınırı ΔERS ≤ w_vol_norm × MAX_POINTS; Crowding ≥ 0.80 tek başına EXIT üretemez kuralı korunur.
• Ablation'da crowding'in hem skora hem Stop_buffer'a girmesinin aynı bilgiyi iki yerde saymadığı ayrıca test edilir (78A.8'in çift-ceza yasağı risk_pct içindir; bu ek bir çift-sayım kontrolüdür).
Geriye dönük uyumluluk kuralı. Asimetrik mod kilitliyken compute_volume_inst_score çağrısına crowding_score=None geçilir. Kapı değişkeni motor içinde zaten hesaplanıyor (asym_active, L≈7842). Kural yapısaldır; sayıya bağlı değildir.
Testin doğrulaması gereken davranış.
1.  Kilitliyken crowding ∈ [0,1] taraması boyunca ERS değişmez (özellik testi).
2.  Aktifken ERS crowding'e göre azalmaz ve artışı w_vol_norm × MAX_POINTS'i aşmaz.
3.  Crowding ≥ 0.80 tek başına EXIT üretmez (mevcut test).
4.  Referans, motorla aynı yardımcıları yeniden hesaplamaz: v6.2.1 öncesi çıktılardan dondurulmuş golden-master değerleridir (mevcut _v621_reference_exit_risk, normalize_weights'i motorla paylaştığı için kısmen totolojiktir).
5.  Test girdileri düz hacim yerine sıfırdan farklı S_dist/S_climax içerir.
REV-D'de değişecekler. 78A.8 (OWNER notu kalkar, politika yazılır); 76.11.0 (crowding terimi asimetrik-kilit kapsamındaki modüller listesine eklenir); EK-F (volume_inst.CROWDING_CONTRIBUTION_MAX_POINTS: null, CROWDING_ACTIVE_ONLY_WITH_ASYM: true; scoring_weights altındaki OWNER yorumu kalkar); EK-G.3 (L7858 koşullu geçiş, L7637 yorumu); EK-G.5 (V8-15 testi yukarıdaki gibi yeniden tanımlanır); 81A.3 regresyon (100 çıktı); EK-H.3 REV-D-15 notu “çözüldü”.
