# ARFEZ AI v6.2.1-REV-D — AK-01–AK-07 NİHAİ TASARIM KARARLARI RAPORU

**Tarih:** 2026-12-08  
**Hazırlayan:** Kıdemli Sistem Mimarı / Nicel Araştırmacı / Risk Yöneticisi / Teknik Denetçi  
**Birincil Bağlayıcı Kaynak:** `ARFEZ_AI_MASTER_SPEC_v6.2.1_REV-D.md` (v6.2.1-REV-D, 8.924 satır, 637.689 bayt)  
**Destekleyici Kaynaklar:** `ARFEZ_AI_REV-D_ACIK_KONULAR.md`, `ARFEZ_AI_REV-D_DEGISIKLIK_LISTESI.md`, `ARFEZ_AI_REV-D_DENETIM_RAPORU.md`, `ARFEZ_AI_REV-D_SON_TUTARLILIK_DENETIMI.md`, `ARFEZ_v8_0_DENETIM_ENVANTERI.md`  
**Kapsam:** REV-D ana şartnamesinde açık bırakılmış 7 tasarım/ürün kararının (AK-01–AK-07) araştırılması, teknik/finansal/güvenlik açıdan değerlendirilmesi ve gerekçelendirilmiş nihai karar taslaklarının üretilmesi.  
**Görev Karakteri:** Bu rapor yazılım geliştirme/kodlama görevi değildir. Hiçbir Python modülü yazılmamış, GitHub deposu değiştirilmemiş, REV-D ana şartnamesi baştan yazılmamış ve güvenlik kilitleri kaldırılmamıştır. Rapor, uygulama öncesi tasarım olgunlaştırma amaçlıdır.

---

## Değişmez Güvenlik Kilitleri (Bu Rapor Boyunca Korunmuştur)

| Kilit | Değer | Durum |
|---|---|---|
| `LIVE_EXECUTION_ALLOWED` | `false` | Statik kilit — korundu |
| `AUTO_EXECUTE_DEFAULT` | `false` | Statik kilit — korundu |
| `PHASE_1_CORE_ONLY` | `true` | Statik kilit — korundu |
| `ENABLE_ASYMMETRIC_TPSL` | `false` | Statik kilit — korundu |
| `ENABLE_CAPITAL_ROTATION` | `false` | Statik kilit — korundu |
| `ENABLE_S_VOLUME_INST` | `false` | Statik kilit — korundu |
| `ENABLE_S_VALUATION` | `false` | Statik kilit — korundu |

Bu rapordaki hiçbir öneri bu kilitleri otomatik olarak açamaz. Kilitlerin açılması yalnızca Bölüm 76.11.0'da tanımlı üç koşullu kural (PaperTradingGate + imzalı Risk Komitesi onayı + resmi `thresholds.yaml` commit'i) çerçevesinde, proje sahibi ve Risk Komitesi'nin açık kararıyla mümkündür.

---

## İçindekiler

1. [Yönetici Özeti ve Genel Karar](#1-yönetici-özeti-ve-genel-karar)
2. [AK-01 — Canlı İşlem Yetkilendirme Mimarisi](#2-ak-01--canlı-işlem-yetkilendirme-mimarisi)
3. [AK-02 — PaperTradingGate Kalite Formülü](#3-ak-02--papertradinggate-kalite-formülü)
4. [AK-03 — Crowding Katsayısı ve Geriye Dönük Uyumluluk](#4-ak-03--crowding-katsayısı-ve-geriye-dönük-uyumluluk)
5. [AK-04 — TRIM_25 Cooldown Süresi](#5-ak-04--trim_25-cooldown-süresi)
6. [AK-05 — Şema Birleştirme, Histerezis ve PYRAMID_CANDIDATE](#6-ak-05--şema-birleştirme-histerezis-ve-pyramid_candidate)
7. [AK-06 — Hisse Evreni, SEC Verileri ve Portföy Mutabakatı](#7-ak-06--hisse-evreni-sec-verileri-ve-portföy-mutabakatı)
8. [AK-07 — Data Sanity Guard ve Günlük Fiyat Sıçraması](#8-ak-07--data-sanity-guard-ve-günlük-fiyat-sıçraması)
9. [Yedi Konunun Etkileşim ve Bağımlılıkları](#9-yedi-konunun-etkileşim-ve-bağımlılıkları)
10. [REV-D'de Değiştirilmesi Gereken Bölüm ve Parametrelerin Toplu Listesi](#10-rev-dde-değiştirilmesi-gereken-bölüm-ve-parametrelerin-toplu-listesi)
11. [Gerçek Uygulama/Test Gerektiren Maddeler](#11-gerçek-uygulamatest-gerektiren-maddeler)
12. [Nihai Karar Tablosu](#12-nihai-karar-tablosu)

---

## 1. Yönetici Özeti ve Genel Karar

### 1.1. Görevin Amacı ve Yöntem

Bu rapor, ARFEZ AI v6.2.1-REV-D yatırım analiz sisteminin ana şartnamesinde `OWNER_DECISION_REQUIRED` etiketiyle açık bırakılmış yedi kritik tasarım/ürün konusunu (AK-01–AK-07) belirsiz öneriler olmaktan çıkarıp, gerekçeleri ve değişiklik noktaları belli olan **karar taslaklarına** dönüştürmek amacıyla hazırlanmıştır. Her konu için aşağıdaki yöntem izlenmiştir:

1. REV-D'deki mevcut durumun ilgili bölüm ve parametrelerle gösterilmesi,
2. Sorunun teknik, finansal, operasyonel ve güvenlik açıdan önem analizi,
3. En az iki uygulanabilir seçeneğin karşılaştırma matrisiyle değerlendirilmesi,
4. Dış literatür ve standartlardan yararlanılması (Ed25519/HMAC, SEC EDGAR filing tipleri, kurumsal aksiyon doğrulama),
5. Tek bir nihai önerinin açık gerekçelerle seçilmesi,
6. Önerinin mevcut REV-D güvenlik kilitleriyle uyumluluk kontrolü,
7. Etkilenen REV-D bölüm, ek ve parametre değişikliklerinin madde madde listelenmesi,
8. Gerçek ortamda test edilmesi gereken hususların işaretlenmesi.

### 1.2. Genel Değerlendirme

REV-D ana şartnamesi, Google REV-C (`REV-C-01..13`) ve Z.AI REV-C (`RC-01..30`) çalışmalarının bağımsız doğrulamasıyla birleştirilmiş nihai bir dokümantasyon ürünüdür. İç tutarlılık denetimi `PASS` statüsündedir; 8.924 satırlık şartname içinde formül çelişkileri, aynı parametrenin farklı değerleri ve statü hijyeni sorunları giderilmiştir. Ancak sistemin **hazırlık statüsü** hâlâ `SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED / CANLI İŞLEME HAZIR DEĞİL`'dir: gerçek Python deposu (`0 .py`), CI `pytest`, PostgreSQL, walk-forward backtest ve canlı SEC/broker verileri ortam dışındadır.

Bu bağlamda AK-01–AK-07 konuları ikiye ayrılır:

- **Teknik olarak önerilebilen konular (RECOMMENDED):** AK-03 (crowding katsayısı), AK-04 (TRIM_25 cooldown), AK-05 (şema birleştirme) ve AK-07 (data sanity guard eşiği). Bu konularda REV-D iç tutarlılığı, güvenlik kilitleri ve parametre sözleşmesi yeterli bilgi sağlamaktadır; nihai teknik karar verilebilir.
- **Ürün sahibi/veri onayı gerektiren konular:** AK-01 (canlı işlem mimarisi — PKI altyapısı ürün politikası), AK-02 (kalite formülü — gerçekleşme ufku gerektirir) ve AK-06 (SEC/broker verisi — gerçek veri yok). Bu konularda tasarım önerilebilir fakat nihai açılma kararı harici onaya tabidir.

### 1.3. Karar Özeti

| AK | Konu | Nihai Öneri | Statü | Karar Mercii |
|---|---|---|---|---|
| AK-01 | Canlı işlem yetkilendirme | Hibrit (Statik YAML kilit + Ed25519 multi-sig AuthorizationService) | `OWNER_APPROVAL_REQUIRED` | Proje Sahibi + Risk Komitesi + Güvenlik Sorumlusu |
| AK-02 | Kalite formülü | Gerçekleşme tabanlı 4 bileşenli kalite + kalıcı rolling 100 pencere | `RECOMMENDED` + `RUNTIME_VALIDATION_REQUIRED` | Risk Komitesi (eşik) + Mühendislik (uygulama) |
| AK-03 | Crowding katsayısı | Asim. kapalıyken katkı 0; açıkken kalibreli `EK-F` parametresi | `RECOMMENDED` | Proje Sahibi + Sistem Mimarı |
| AK-04 | TRIM_25 cooldown | 1 NYSE iş günü (kanonik `EK-F` ile uyumlu) | `RECOMMENDED` | Proje Sahibi (ürün onayı) |
| AK-05 | Şema + histerezis + PYRAMID | Tek `schemas/` sözleşmesi (35 alan) + `last_exit_risk_score` + `ENABLE_PYRAMIDING: false` | `RECOMMENDED` + `RUNTIME_VALIDATION_REQUIRED` | Sistem Mimarı + Proje Sahibi |
| AK-06 | Evren + SEC verisi | `$5` altı/dogrulanmamış ticker dışla + SEC 8-K/20-F doğrulama prosedürü | `EXTERNAL_DATA_REQUIRED` | Proje Sahibi + Veri Ekibi + SEC/Broker verisi |
| AK-07 | Data sanity guard | `|r_1d| > 0.35` VEYA `> 6σ` + kurumsal aksiyon takvimi çapraz kontrolü | `RECOMMENDED` + `RUNTIME_VALIDATION_REQUIRED` | Sistem Mimarı + Veri Mühendisi + Risk Komitesi |

**Genel Sistem Hazırlık Statüsü (rapor sonrası):** `SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED / CANLI İŞLEME HAZIR DEĞİL` korunur. Bu rapor tasarım kararlarını olgunlaştırır; gerçek Python deposu (`arfez/`), CI testleri, PostgreSQL, walk-forward backtest ve canlı SEC/broker verisi doğrulaması (AK-08–AK-10 kapsamında) tamamlanmadan Faz-2/Faz-3 kapıları açılamaz.

### 1.4. Dış Araştırma Kaynakları

Bu rapor hazırlanırken aşağıdaki dış kaynaklardan yararlanılmıştır:

- **Ed25519 vs HMAC-SHA256:** Binance Academy (API güvenlik tipleri), Encryption Consulting (HMAC vs dijital imza karşılaştırması), Deribit Docs (asimetrik API anahtarları), FinCodeLabs (API imza üretimi HMAC/RSA/Ed25519) — Ed25519'un asimetrik yapısının non-repudiation (inkâr edilemezlik) sağladığı, HMAC'in ise shared-secret modeliyle yalnızca aynı kurum içi hızlı doğrulama için uygun olduğu doğrulanmıştır.
- **SEC EDGAR Filing Tipleri:** SEC Financial Reporting Manual Topic 6 (Foreign Private Issuers), SEC Form 20-F PDF tanımı, LexisNexis FPI karşılaştırma çizelgesi, Finrep 2026 20-F rehberi — Form 20-F'nin yabancı özel emitörler için yıllık rapor zorunluluğu (mali yıl sonundan 4 ay içinde), Form 8-K'nin önemli olaylar (material events) için kullanıldığı doğrulanmıştır.
- **Kurumsal Aksiyon Verisi:** StockAnalysis.com, BusinessQuant, Zacks Data (splits/dividends/corporate actions veri setleri) — ABD borsasında kurumsal aksiyonların makine-okunabilir takvimlerinin mevcut olduğu ve split/dividend düzeltmesi yapılmamış fiyat serilerinin anomali tespitini gerektirdiği doğrulanmıştır.
- **Ticari Performans Metrikleri:** Algorier (trading strategy performance metrics — Sharpe, drawdown, profit factor, win rate) — Profit Protection Ratio (PPR) ve whipsaw-free rate metriklerinin kantif aktivitesinde standart kabul edildiği referans alınmıştır.

---

## 2. AK-01 — Canlı İşlem Yetkilendirme Mimarisi

### 2.1. Mevcut Durum (REV-D)

REV-D Bölüm 76.11.0, `LIVE_EXECUTION_ALLOWED = false` bayrağını **statik konfigürasyon kilidi** olarak tanımlar. Kilidin `true`'ya geçebilmesi için üç koşulun tamamı zorunludur (L3799–3804):

1. `PaperTradingGate.can_unlock_live()` fonksiyonunun 6 kapıdan da geçerek `(True, "LIVE_EXECUTION_UNLOCK_READY")` döndürmüş olması (Bölüm 85.1),
2. Risk Komitesi tarafından **kriptografik imzalı (RBAC/HMAC veya Ed25519) onay kaydının** `audit_trail`'e yazılmış olması (Bölüm 76.12),
3. `config/thresholds.yaml` (`EK-F`) üzerinde resmi konfigürasyon değişikliğinin yapılmış ve sürüm kontrolüne işlenmiş olması.

`PaperTradingGate` (EK-G.4b, L8226–8259) salt-okunur bir uygunluk kapısıdır: 6 koşulu (Kill Switch NORMAL, backtest geçildi, 50–100 sinyal, avg_quality ≥ 0.70, audit OK, komite onayı) kontrol eder ve yalnızca `(True, "LIVE_EXECUTION_UNLOCK_READY")` sinyali üretir; konfigürasyonu veya emir iletimini tek başına değiştiremez.

**Ancak v7 referans koddaki `verify_ks_override_auth` fonksiyonu yalnızca `len(signature) >= 16` kontrolü yapmaktadır** (AK-01 mevcut durum, Açık Konular belgesi). Bu, 16 baytlık rastgele bir dizenin geçerli imza olarak kabul edilmesine yol açar — kriptografik doğrulama yoktur. REV-D bu zayıflığı tespit etmiş ve `OWNER_DECISION_REQUIRED` etiketiyle açık bırakmıştır.

Bölüm 76.12 (L4047–4053) yetki kilidini şöyle tanımlar: "`committee_approved`, `LIVE_EXECUTION_ALLOWED` ve `BROKER_CONNECTED` geçişleri LLM metni veya sohbet talimatıyla aktif edilemez; yalnızca sistem içi RBAC/imzalı onay kaydıyla geçerlidir." Harici veri ve kullanıcı serbest metni `UNTRUSTED_DATA` kabul edilir ve `feature_flags` değerlerini değiştiremez.

### 2.2. Sorunun Önemi

Canlı işlem açma, bir yatırım sisteminde **en yüksek riskli tek noktadır**. Yanlış açılış, gerçek sermaye kaybına yol açar; yetkisiz açılış, sistemin tehlikeye atıldığını gösterir. AK-01'in önemi üç boyuttan gelir:

1. **Güvenlik:** Statik YAML kilidi tek başına yeterli değildir; runtime'da geçici yetki verme (örneğin acil durum STOP override) gerekebilir. Bu durumda imzalı onay olmadan açılan bir kapı, kötü niyetli veya gizli açılışa izin verir. v7 referans koddaki `len(signature) >= 16` kontrolü kriptografik değildir; herhangi bir 16 baytlık dize geçer.

2. **Denetlenebilirlik:** Canlı emir açma kararı kim tarafından, ne zaman, hangi gerekçeyle verildiği sonradan ispatlanabilir olmalıdır. Bu, non-repudiation (inkâr edilemezlik) gerektirir — yalnızca HMAC shared-secret modeliyle sağlanamaz; asimetrik imza (Ed25519) gerekir.

3. **Operasyonel Esneklik:** Tamamen statik YAML kilidi her açılış için deploy gerektirir; bu acil durumlarda yavaştır. Tamamen runtime kilidi ise saldırı yüzeyini büyütür. İkisinin dengelenmesi gerekir.

### 2.3. Seçenek Karşılaştırması

#### Seçenek A — Statik YAML + GitOps Release Gate

`LIVE_EXECUTION_ALLOWED` yalnızca sürüm kontrollü deploy + imzalı komite tutanağıyla değiştirilir. Runtime'da hiçbir geçici yetki yoktur.

| Kriter | Değerlendirme |
|---|---|
| Güvenlik | + Sıfır runtime açığı; saldırı yüzeyi minimal |
| Denetlenebilirlik | + Deploy commit'i + tutanak tam iz bırakır |
| Operasyonel esneklik | − Her açılış/kapama deploy gerektirir; acil durum yavaş |
| Acil STOP override | − Mümkün değil; override ancak yeni deploy ile |
| PKI karmaşıklığı | + Yok; yalnızca GitOps + commit imzası |
| Eşik kalibrasyonu | − Kalite eşiği değişikliği deploy gerektirir |

#### Seçenek B — Ayrı İmzalı AuthorizationService + DB Tablosu

Ed25519/HMAC-SHA256 çoklu imza (örn. 2/3 quorum), `expires_at` TTL ve tek kullanımlık `nonce` deposu üzerinden runtime izin.

| Kriter | Değerlendirme |
|---|---|
| Güvenlik | + Multi-sig quorum + TTL + nonce replay koruması |
| Denetlenebilirlik | + Her yetki imzalı, zaman damgalı, DB'ye yazılı |
| Operasyonel esneklik | + Runtime'da süreli kilit açma (örn. 4 saatlik pencere) |
| Acil STOP override | + İmzalı komite onayıyla runtime override |
| PKI karmaşıklığı | − Anahtar üretimi, dağıtımı, rotasyonu, depolama gerekir |
| Saldırı yüzeyi | − Runtime servis ek bir hedef |

#### Seçenek C (Nihai Öneri) — Hibrit: Statik YAML Ana Kilit + Ed25519 AuthorizationService Override Katmanı

İki katmanlı mimari:

- **Katman 1 (Statik Ana Kilit):** `LIVE_EXECUTION_ALLOWED` `EK-F`'te `false`. Yalnızca 3 koşullu kural (PaperTradingGate + komite onayı + config commit) sağlandığında `true`'ya geçer. Bu, Bölüm 76.11.0'ın mevcut kuralıdır ve korunur.
- **Katman 2 (Runtime Override AuthorizationService):** `LIVE_EXECUTION_ALLOWED = true` iken, belirli high-risk aksiyonlar (acil STOP override, manuel pozisyon kapatma, Kill Switch manual reset) için ek Ed25519 imzalı onay gereklidir. 2/3 quorum (Risk Komitesi 3 üyesinden 2 imza), `expires_at` TTL (varsayılan 4 saat), tek kullanımlık `nonce` (replay koruması).

| Kriter | Değerlendirme |
|---|---|
| Güvenlik | ++ İki katmanlı; statik kilit + runtime imza |
| Denetlenebilirlik | ++ Deploy izi + imzalı onay + nonce + audit_trail |
| Operasyonel esneklik | + Acil override imzalı komite kararıyla 4 saatlik pencerede |
| Acil STOP override | + Quorum + TTL + nonce ile güvenli |
| PKI karmaşıklığı | Orta; Ed25519 anahtar çifti + 3 komite üyesi public key |
| Saldırı yüzeyi | Orta; override servisi yalnızca `LIVE=true` iken aktif |
| REV-D uyumu | ++ 76.11.0 üç koşullu kural + 76.12 imzalı onay tam korunur |

### 2.4. Ed25519 vs HMAC-SHA256 Teknik Analizi

Dış araştırma (Binance Academy, Encryption Consulting, Deribit Docs, FinCodeLabs) şu bulguları sağlamıştır:

| Özellik | Ed25519 | HMAC-SHA256 |
|---|---|---|
| Anahtar modeli | Asimetrik (private/public) | Simetrik (shared secret) |
| Non-repudiation | Evet — yalnızca private key sahibi imzalayabilir | Hayır — her iki taraf da aynı anahtara sahip, imzayı herkes üretebilir |
| Anahtar dağıtımı | Public key açıkça paylaşılabilir | Shared secret güvenli kanalla paylaşılmalı |
| Performans | Hızlı (modern elliptic curve) | Çok hızlı (hash tabanlı) |
| Anahtar boyutu | 32 bayt (private), 32 bayt (public) | 32–64 bayt (shared) |
| Kullanım alanı | Dış taraflar arası, denetlenebilir onay | Kurum içi, aynı entity doğrulama |
| Multi-sig quorum | Doğal destek (N-of-M public key küme) | Mümkün ama shared-secret yönetimi karmaşık |

**Risk Komitesi onayı için Ed25519 önerilir.** Risk Komitesi üç üyesinden en az ikisinin imzası, her üyenin private key'iyle üretilir; sistem her public key'i bağımsız olarak doğrular. Bu, non-repudiation sağlar: hangi üyenin imzaladığı sonradan ispatlanabilir. HMAC'de ise shared secret sızıntısı tüm imzaları geçersiz kılar ve kimin imzaladığı ispatlanamaz.

v7 referans koddaki `len(signature) >= 16` kontrolü **kabul edilemez**. Ed25519 imzaları 64 bayttır; `len(signature) == 64` ve `verify(public_key, message, signature)` ile kriptografik doğrulama zorunludur.

### 2.5. Zorunlu Güvenlik Kontrolleri

Hibrit mimari için aşağıdaki kontroller zorunludur:

1. **Ed25519 imza doğrulama:** `AuthorizationService.verify(action, payload, signatures[])` — en az 2 geçerli imza (quorum 2/3). Her imza `verify(member_public_key, payload_hash, signature)` ile doğrulanır. `len(signature) >= 16` kontrolü kaldırılır.
2. **TTL (Time-to-Live):** Her onay kaydı `expires_at = issued_at + 4h` (varsayılan). Süre dolduktan sonra yeni onay gerekir. `audit_trail`'e `issued_at`, `expires_at`, `revoked_at` yazılır.
3. **Nonce (tek kullanımlık):** Her onay isteği rastgele 32 baytlık `nonce` içerir. `authorization_nonces` tablosuna yazılır; aynı nonce ikinci kez reddedilir (replay koruması).
4. **Quorum 2/3:** Risk Komitesi 3 üyesinin public key'i `EK-F` `authorization:` bloğunda listelenir. En az 2 imza zorunludur. Üyelik değişimi yalnızca config commit + komite onayıyla.
5. **Key Rotation:** Yıllık anahtar rotasyonu zorunludur. Eski anahtarlar `revoked` olarak işaretlenir; yeni public key'ler config commit ile eklenir.
6. **Audit Trail:** Her yetki isteği (başarılı/başarısız) `audit_trail`'e yazılır: `decision_id`, `timestamp`, `action_type`, `payload_hash`, `signer_public_keys[]`, `nonce`, `expires_at`, `result`, `reason_codes`.

### 2.6. Canlı İşlem Açma Onay Zinciri

```
[1] PaperTradingGate.can_unlock_live()
    ├─ Kill Switch == NORMAL
    ├─ backtest_passed (PF ≥ 1.25, PCR ≥ 0.60, MaxDD ≤ 0.20)
    ├─ 50 ≤ unique_signals ≤ 100 VE ≥ 75
    ├─ avg_quality ≥ 0.70
    ├─ audit_ok (34 alanlı append-only)
    └─ committee_approved (Ed25519 imzalı, quorum 2/3, TTL + nonce)
        → (True, "LIVE_EXECUTION_UNLOCK_READY")
        ↓
[2] Risk Komitesi Ed25519 multi-sig onayı
    ├─ 2/3 üye imzası (payload: action="ENABLE_LIVE", config_version, nonce)
    ├─ TTL: 4 saat (varsayılan)
    ├─ nonce: tek kullanımlık
    └─ audit_trail'e yazılır
        ↓
[3] config/thresholds.yaml commit
    ├─ LIVE_EXECUTION_ALLOWED: false → true
    ├─ Sürüm kontrolüne işlenir (GitOps)
    ├─ config_version bump
    └─ Deploy pipeline
        ↓
[4] LIVE_EXECUTION_ALLOWED = true (aktif)
    ├─ Runtime AuthorizationService aktif (override için)
    ├─ Her high-risk aksiyon için ek imzalı onay
    └─ audit_trail tamam
```

Üç koşuldan herhangi biri eksikse `LIVE_EXECUTION_ALLOWED = false` kalır. LLM metni, sohbet talimatı veya `PaperTradingGate` tek başına kilidi açamaz.

### 2.7. Nihai Öneri

**Hibrit Mimari (Seçenek C):** Statik YAML ana kilit (76.11.0 üç koşullu kural korunur) + Ed25519 multi-sig AuthorizationService (2/3 quorum + TTL + nonce). v7 referans koddaki `len(signature) >= 16` kontrolü kaldırılır; Ed25519 kriptografik doğrulama zorunlulur.

### 2.8. REV-D Uyumluluğu

- **76.11.0 üç koşullu kural:** Korunur. Hibrit mimari bu kuralın üzerine ek bir runtime katman ekler; kuralı değiştirmez.
- **76.12 yetki kilidi:** Korunur ve güçlendirilir. "`committee_approved` geçişleri yalnızca sistem içi RBAC/imzalı onay kaydıyla geçerlidir" kuralı Ed25519 multi-sig ile tam sağlanır.
- **85.1 PaperTradingGate:** Korunur. `can_unlock_live()` salt-okunur sinyal üretmeye devam eder; kilidi tek başına açmaz.
- **EK-G.4b:** Korunur. `PaperTradingGate` sınıfına `AuthorizationService` bağımlılığı eklenmez; iki katman ayrı kalır.
- **Güvenlik kilitleri:** `LIVE_EXECUTION_ALLOWED: false` korunur; öneri kilit açma mimarisini tanımlar, kilidi açmaz.

### 2.9. Gerekli REV-D Değişiklikleri

| # | Bölüm | Değişiklik | Gerekçe |
|---|---|---|---|
| 1 | 76.11.0 (L3802) | "kriptografik imzalı (RBAC/HMAC veya Ed25519) onay" → "Ed25519 multi-sig (2/3 quorum) + TTL + nonce" | HMAC shared-secret non-repudiation sağlamaz; Ed25519 asimetrik imza zorunlu |
| 2 | 76.12 (L4050) | "sistem içi RBAC/imzalı onay kaydı" → "Ed25519 multi-sig AuthorizationService + 2/3 quorum + TTL 4h + nonce replay koruması" | Kriptografik doğrulama seviyesini netleştir |
| 3 | EK-F (yeni blok) | `authorization:` bloğu ekle: `quorum_required: 2`, `committee_members: [pubkey1, pubkey2, pubkey3]`, `ttl_hours: 4`, `nonce_store: "postgresql"`, `key_rotation_days: 365` | PKI parametrelerini kanonikleştir |
| 4 | EK-E.2.5.3 | `AuthorizationService` modülü `SPECIFIED_NOT_IMPLEMENTED` → `SPECIFIED_WITH_DESIGN` (bu rapor) | Tasarım tanımlandı; uygulama Faz-3 |
| 5 | EK-G (yeni EK-G.6) | `arfez/core/authorization.py` prototip referansı: `verify(action, payload, signatures)`, `issue_nonce()`, `check_ttl()` | v7 `verify_ks_override_auth` zayıflığının kapatılması için referans |
| 6 | 85.1 (L6006) | "Faz-3'te canlı kilidin statik konfigürasyonla mı yoksa ayrı bir AuthorizationService katmanıyla mı" → "Hibrit: statik kilit + Ed25519 AuthorizationService" | AK-01 kararı netleştirildi |

### 2.10. Gerçek Test Gerektiren Hususlar

- Ed25519 anahtar üretimi, depolama (HSM veya secret manager) ve rotasyon prosedürü gerçek ortamda doğrulanmalıdır.
- 2/3 quorum senaryosu: bir üye anahtarı kaybolduğunda/çalışamadığında sistem davranışı test edilmelidir.
- TTL süresi (4 saat) operasyonel ihtiyaca göre kalibre edilmelidir (çok kısa = sık onay; çok uzun = risk penceresi).
- `nonce_store` PostgreSQL'de tek nokta hatası (single point of failure) olabilir; replication ve backup stratejisi gereklidir.
- Key ceremony prosedürü (anahtar üretim, dağıtım, yedekleme) Güvenlik Sorumlusu tarafından yazılmalıdır.

### 2.11. Karar Statüsü

**`OWNER_APPROVAL_REQUIRED`** — Teknik mimari önerilebilir (hibrit Ed25519 multi-sig), fakat PKI altyapısı kurulumu, anahtar yönetimi ve komite üyeliği ürün politikası ve Güvenlik Sorumlusu kararı gerektirir. `LIVE_EXECUTION_ALLOWED: false` mutlak statik kilitli kalır.

---

## 3. AK-02 — PaperTradingGate Kalite Formülü

### 3.1. Mevcut Durum (REV-D)

Bölüm 85.1 (L6001–6002) PaperTradingGate kabul kriterlerini tanımlar:

- Sinyal sayısı: `PAPER_MIN_SAT_SIGNALS (50) ≤ len(unique_signal_ids) ≤ PAPER_MAX_SAT_SIGNALS (100)` ve `≥ PAPER_TARGET_SAT_SIGNALS (75)`.
- Ortalama kalite: `avg_quality ≥ PAPER_MIN_AVG_QUALITY (0.70)`.

`EK-G.4c` (L8333–8335) sinyal kalitesini şu formülle hesaplar:

```python
quality = max(0.0, min(1.0, 1.0 - (decision.exit_risk_score / 200.0)))
gate.record_signal(sig_id, quality)
```

Yani `quality = 1 - Exit_Risk_Score / 200`. `Exit_Risk_Score ∈ [0, 100]` olduğunda:
- `Score = 0` → `quality = 1.0` (maksimum)
- `Score = 50` → `quality = 0.75`
- `Score = 65` → `quality = 0.675` (TRIM_25 eşiği)
- `Score = 75` → `quality = 0.625` (TRIM_50 eşiği)
- `Score = 92` → `quality = 0.54` (EXIT eşiği)
- `Score = 100` → `quality = 0.50`

**Sorun:** Meşru TRIM/EXIT sinyalleri `Score ≥ 65`'te üretülür (Bölüm 76.11.2). Bu sinyallerin kalitesi `≤ 0.675 < 0.70`'tir — yani doğru çalışan motorun ürettiği yüksek riskli (ama meşru) çıkış sinyalleri, `avg_quality ≥ 0.70` kapısını cezalandırır. Bu, PaperTradingGate'in asla `LIVE_EXECUTION_UNLOCK_READY` üretememesine yol açabilir.

Ayrıca `EK-G.4b` `PaperTradingGate` (L8231–8232) bellek içi veri yapısı kullanır: `unique_signal_ids: set` ve `qualities: List[float]`. `max_signals = 100` sınırına ulaşınca yeni sinyaller reddedilir (`record_signal` L8238–8239: `if signal_id in self.unique_signal_ids: return`). Kalıcı veri deposu yoktur; sistem yeniden başlatılınca tüm sinyal geçmişi kaybolur.

### 3.2. Sorunun Önemi

PaperTradingGate, sistemin canlı işleme geçmeden önce **yeterli ve kaliteli sinyal ürettiğini** doğrulayan son güvenlik kapısıdır. İki sorun var:

1. **Yanlış kalite ölçümü:** Mevcut formül, yüksek `Exit_Risk_Score`'u (yani doğru çıkış kararı) "düşük kalite" olarak işaretler. TRIM_75 (`Score = 88`) → `quality = 0.56`; EXIT (`Score = 95`) → `quality = 0.525`. Bu sinyaller motorun doğru çalıştığını gösterir; formül onları cezalandırır.

2. **Bellek içi sinyal deposu:** `max_signals = 100` sınırı + bellek içi `set`/`list`. Sistem restart olunca sıfırlanır; uzun süreli sinyal takibi mümkün değil. 100 sinyal sonrası kapı donar veya reddeder.

Kalite metriği, bir SAT motoru için şu sorulara cevap vermeli:
- Çıkış sinyali doğru zamanda mı üretildi? (realized outcome)
- Çıkış sonrası fiyat geri tepmedi mi? (whipsaw-free)
- Çıkış kararı veri kalitesine dayanıyordu ve veri sonradan değişmedi mi? (PIT integrity)
- Pozisyon Kâr Koruma Oranı (PPR) amaca uygun mu? (PCR/Effective_RR uyumu)

### 3.3. Seçenek Karşılaştırması

#### Seçenek A — Gerçekleşmiş Sonuç Tabanlı Kalite (Önerilen)

`Exit_Risk_Score` yerine gerçekleşmiş sonuç bileşenlerinden oluşan 0–1 kalite skoru:

```
quality = 0.40 * pcr_component + 0.25 * whipsaw_free_rate + 0.20 * rr_realization + 0.15 * data_completeness
```

Bileşenler:
- **PCR_component (Profit Protection Ratio):** Çıkış sonrası N iş gününde pozisyonun gerçekleşmiş kâr koruması. `PCR = realized_profit / max(unrealized_peak, epsilon)`. `PCR ≥ 0.60` → `pcr_component = 1.0`; `PCR < 0` → `0.0`; arası lineer.
- **Whipsaw_free_rate:** Çıkış sonrası 5 iş gününde fiyat çıkış seviyesinin %X altına inmediyse `1.0`; inerse `0.0` (veya kısmi).
- **RR_realization:** Çıkışın `Effective_RR_Net` hedefine ulaşma oranı. `realized_rr / target_rr` clip [0, 1].
- **Data_completeness:** PIT veri tamlığı (quality_status VALID + available_at ≤ decision_time).

Kalıcı SQLite/PostgreSQL `paper_signals` tablosu: `signal_id`, `decision_id`, `timestamp`, `symbol`, `action`, `exit_risk_score`, `realized_outcome` (sonradan güncellenir), `quality` (sonradan hesaplanır).

Rolling 100 pencere: En son 100 benzersiz sinyal üzerinden `avg_quality` hesaplanır. 100'ü aşan yeni sinyaller eskileri iter (FIFO); kalıcı depodan silinmez, yalnızca pencere dışı kalır.

| Kriter | Değerlendirme |
|---|---|
| Doğru kalite ölçümü | ++ Gerçekleşen sonuç; yüksek riskli doğru çıkışları ödüllendirir |
| Veri deposu | ++ Kalıcı SQLite/PG; restart'ta kayıp yok |
| Rolling pencere | ++ 100 sinyal her zaman güncel |
| İstatistiksel geçerlilik | + N=100, p=0.70 → 95% CI [0.60, 0.79] (marginally significant) |
| Uygulama karmaşıklığı | Orta; gerçekleşme ufku (5–20 iş günü) gerektirir |
| Faz-3 açılış gecikmesi | − Gerçekleşme ufku nedeniyle ~20 iş günü ek bekleme |

#### Seçenek B — Mevcut Formülü Kalibre Et

`1 - Exit_Risk_Score/200` yerine `clip(1 - (score - 50)/150, 0, 1)` veya `avg_quality` eşiğini 0.55'e düşür.

- `clip(1 - (score - 50)/150, 0, 1)`: Score=65 → 0.90; Score=92 → 0.72; Score=100 → 0.67.
- Eşik düşürme: `avg_quality ≥ 0.55` (Score=92 → 0.54).

| Kriter | Değerlendirme |
|---|---|
| Doğru kalite ölçümü | − Hâlâ input-score tabanlı; gerçekleşme ölçmez |
| Veri deposu | − Bellek içi; restart'ta kayıp |
| Rolling pencere | − 100 sinyal sonrası donar |
| İstatistiksel geçerlilik | − Eşik düşürme ile güven azalır |
| Uygulama karmaşıklığı | + Hızlı; tek satır değişiklik |
| Faz-3 açılış gecikmesi | + Ek bekleme yok |

### 3.4. İstatistiksel Anlamlılık Analizi

`avg_quality ≥ 0.70` eşiği ve N=100 pencere için:

- **Binomial yaklaşım:** N=100, p=0.70, SE = sqrt(0.70×0.30/100) = 0.046. 95% CI = [0.61, 0.79]. Yani gerçek başarı oranı %61–%79 aralığında olabilir.
- **Min örneklem:** N=50 (alt sınır) için SE = 0.065, 95% CI = [0.57, 0.83] — çok geniş. N=50 ile karar verilebilir ama güven düşük.
- **Target N=75:** SE = 0.053, 95% CI = [0.59, 0.81] — orta güven.

**Öneri:** `PAPER_MIN_SAT_SIGNALS = 50` (alt sınır, uyarı), `PAPER_TARGET_SAT_SIGNALS = 75` (hedef), `PAPER_MAX_SAT_SIGNALS = 100` (üst sınır, rolling pencere). Eşik `0.70` korunur; alt sınır ve target ile istatistiksel güç sağlanır.

### 3.5. Nihai Kalite Formülü Önerisi

```
quality(signal) = 0.40 * pcr_component(signal, T=20d)
                + 0.25 * whipsaw_free_rate(signal, T=5d)
                + 0.20 * rr_realization(signal)
                + 0.15 * data_completeness(signal)

Bileşen tanımları:
  pcr_component      = clip(realized_pnl_post_exit / max(peak_unrealized_at_exit, eps), 0, 1)
                      # 20 iş günü realized pencere; PCR ≥ 0.60 → 1.0
  whipsaw_free_rate  = 1.0 if price_stayed_below_exit_5d else 0.0
                      # EXIT/TRIM_75 için: 5g içinde exit seviyesinin %2 üstüne çıkmadı
                      # TRIM_25/TRIM_50 için: kalan pozisyon stop olmadı
  rr_realization     = clip(realized_rr / planned_effective_rr_net, 0, 1)
                      # EXIT için: realized_rr / Effective_RR_Net
                      # TRIM için: trimmed_portion_rr / planned
  data_completeness  = 1.0 if all_inputs_VALID_and_PIT else 0.5 if partial else 0.0

Hesap zamanlaması:
  T=0 (sinyal üretimi): quality = provisional (yalnız data_completeness + rr_realization_plan)
  T+5d: whipsaw_free_rate güncellenir
  T+20d: pcr_component ve rr_realization realized güncellenir; quality final

Rolling pencere:
  avg_quality = mean(quality(s) for s in last_100_finalized_signals)
  finalized = T+20d geçmiş sinyaller
  Provisional sinyaller pencereye girer ama finalized olmadan LIVE_UNLOCK için sayılmaz
```

### 3.6. Sinyal Sayısı Politikası

- `PAPER_MIN_SAT_SIGNALS = 50` (alt sınır — altında kapı açık değil)
- `PAPER_TARGET_SAT_SIGNALS = 75` (hedef — altında uyarı, üstünde tamam)
- `PAPER_MAX_SAT_SIGNALS = 100` (rolling pencere üst sınırı — aşan sinyaller FIFO iter)
- Kalıcı SQLite/PostgreSQL `paper_signals` tablosu: tüm sinyaller append-only saklanır; rolling pencere yalnızca `avg_quality` hesabı içindir.
- Sistem restart'ında pencere DB'den yeniden yüklenir; veri kaybı yok.

### 3.7. Eksik Veri ve Yetersiz Örneklem Davranışı

- **N < 50:** `can_unlock_live()` → `(False, "PAPER_SIGNAL_COUNT_INSUFFICIENT:{n}/50")`.
- **50 ≤ N < 75:** `can_unlock_live()` → `(False, "PAPER_SIGNAL_COUNT_BELOW_TARGET:{n}/75")` (uyarı, kapı kapalı).
- **N ≥ 75 ve N ≤ 100:** Normal kontrol; `avg_quality ≥ 0.70` ise `LIVE_EXECUTION_UNLOCK_READY`.
- **N > 100:** Rolling pencere — en eski sinyal pencereden çıkar (DB'den silinmez), yeni sinyal girer.
- **Yetersiz finalized sinyal (T+20d geçmemiş):** Provisional sinyaller sayılır ama `avg_quality` finalized'lar üzerinden hesaplanır; `< 50 finalized` ise kapı kapalı.

### 3.8. Nihai Öneri

**Seçenek A:** Gerçekleşme tabanlı 4 bileşenli kalite formülü + kalıcı SQLite/PostgreSQL sinyal deposu + rolling 100 pencere. `PAPER_MIN_AVG_QUALITY = 0.70` eşiği korunur; `avg_quality` finalized sinyaller üzerinden hesaplanır.

### 3.9. REV-D Uyumluluğu

- **85.1 kabul kriterleri:** Korunur. `avg_quality ≥ 0.70` ve `50 ≤ N ≤ 100` kuralları aynı; yalnızca kalite hesap yöntemi değişir.
- **EK-G.4b PaperTradingGate:** Sınıf korunur; `qualities: List[float]` bellek içi listesi kalıcı DB okumasıyla değiştirilir. `record_signal()` prototip arayüz aynı kalır.
- **EK-G.4c:** `quality = 1 - Exit_Risk_Score/200` satırı (L8334) yeni formülle değiştirilir.
- **76.11.0 üç koşullu kural:** Korunur; komite onayı + config commit + PaperTradingGate zinciri aynı.
- **Güvenlik kilitleri:** `LIVE_EXECUTION_ALLOWED: false` korunur.

### 3.10. Gerekli REV-D Değişiklikleri

| # | Bölüm | Değişiklik | Gerekçe |
|---|---|---|---|
| 1 | 85.1 (L6002) | "geçici `1 − Exit_Risk_Score/200` metriği" → "gerçekleşme tabanlı 4 bileşenli: `0.40*PCR + 0.25*whipsaw_free + 0.20*rr_realization + 0.15*data_completeness`" | Yüksek riskli doğru çıkışları cezalandıran formül düzeltilir |
| 2 | 85.1 (L6001) | "rolling 100 pencere mi yoksa sert durdurma mı" → "rolling 100 pencere (FIFO); kalıcı SQLite/PG `paper_signals` tablosu" | Restart güvenliği + sürekli güncel pencere |
| 3 | EK-F `rollout_gates` | `PAPER_FINALIZED_MIN: 50` ekle (T+20d geçmiş finalized sinyal alt sınırı) | Provisional sinyallerle erken açılışı önle |
| 4 | EK-F `paper_trading:` (yeni blok) | `quality_formula: "realization_based"`, `pcr_lookback_days: 20`, `whipsaw_check_days: 5`, `rr_realization_window: 20`, kalıcı depo parametreleri | Kalite metriği parametrelerini kanonikleştir |
| 5 | EK-G.4b (L8231–8232) | `unique_signal_ids: set` / `qualities: List` → kalıcı `PaperSignalStore` DB sınıfı | Bellek içi bağımlılık kaldırılır |
| 6 | EK-G.4c (L8334) | `quality = 1 - score/200` → `quality = compute_realization_quality(decision, store)` | Formül değişimi |
| 7 | EK-E.2.5.3 | `PaperSignalStore` modülü `SPECIFIED_NOT_IMPLEMENTED` → `SPECIFIED_WITH_DESIGN` | Tasarım tanımlandı |

### 3.11. Gerçek Test Gerektiren Hususlar

- Gerçekleşme ufku (T=20 iş günü) yeterli mi? Daha kısa (T=10) veya uzun (T=40) denenebilir.
- Bileşen ağırlıkları (0.40/0.25/0.20/0.15) walk-forward backtest ile kalibre edilmelidir.
- Whipsaw-free 5 gün penceresi ve %2 marjı sektöre göre ayarlanabilir.
- `avg_quality ≥ 0.70` eşiği gerçekleşmiş veriyle doğrulanmalı; çok sıkı veya çok gevşek olabilir.

### 3.12. Karar Statüsü

**`RECOMMENDED` + `RUNTIME_VALIDATION_REQUIRED`** — Formül ve mimari teknik olarak önerilebilir; gerçekleşme ufku ve bileşen ağırlıkları gerçek veriyle kalibre edilmelidir. Risk Komitesi eşik onayı (0.70) gereklidir.

---

## 4. AK-03 — Crowding Katsayısı ve Geriye Dönük Uyumluluk

### 4.1. Mevcut Durum (REV-D)

Bölüm 78A.8 (L4615–4617) `Crowding_Score` kullanım kuralını tanımlar: Kalabalık bölge skoru `S_Volume/Inst` alt motoru (Bölüm 78A.4) içinde bir girdidir; **tek başına EXIT üretemez**. `Crowding_Score ≥ 0.80` olsa dahi yalnızca `Exit_Risk_Score`'u yükseltir; `EXIT_THRESHOLD (92)` aşılması gerekir.

`EK-G.3` `compute_volume_inst_score` fonksiyonu (L7635–7640) şu satırı içerir:

```python
score = 0.55 * s_dist + 0.45 * s_climax
if crowding_score is not None:
    # OWNER_DECISION_REQUIRED (AK-03 / V8-15): 10.0 katsayısı EK-F'te kanonik değildir
    score = min(100.0, score + float(np.clip(crowding_score, 0.0, 1.0)) * 10.0)
```

Yani `crowding_score ∈ [0, 1]` değerini `× 10.0` ile ölçekleyip `S_Volume/Inst` alt skoruna ekler. Bu ekleme **asimetrik mod kapalıyken dahi** uygulanır.

**Test hatası (V8-15):** `EK-G.5` `test_asymmetric_tpsl_disabled_preserves_v621_outputs` testi, `ENABLE_ASYMMETRIC_TPSL = false` iken v6.2.1 referans çıkışını bekler. `crowding_score = 1.0` durumunda test `20.31 != 19.52` hatasıyla başarısız olur — fark tam `0.79 × 10.0 / 10 = 7.9` değil, `crowding_score`'un alt motorlar üzerindeki dolaylı etkisinden gelen `0.79` puanlık sapmadır (test verisine göre).

Z.AI REV-C `RC-22` bu `10.0` katsayısını onaysız olarak `EK-F` `scoring_weights:` bloğuna `crowding_contribution_multiplier: 10.0` olarak eklemişti. REV-D bu eklemeyi **RED** etti (REV-D-15) ve `OWNER_DECISION_REQUIRED (AK-03)` olarak açık bıraktı.

### 4.2. Sorunun Önemi

Üç çelişki vardır:

1. **76.11.0 geriye dönük uyumluluk kuralı:** `ENABLE_ASYMMETRIC_TPSL = false` VEYA `PHASE_1_CORE_ONLY = true` iken sistemin çıktıları v6.2.1 ile **birebir** aynı olmalıdır (L3806–3822). Ama `EK-G.3` `crowding_score * 10.0` eklemesi asimetrik mod kapalıyken dahi skoru değiştirir. Bu, kuralın ihlalidir.

2. **78A.8 bağımsızlık kuralı:** `Crowding_Score` tek başına EXIT üretemez; yalnızca `Exit_Risk_Score`'u yükseltir. Ama `× 10.0` katsayısı, `crowding_score = 1.0` iken `S_Volume/Inst` alt skoruna +10 puan ekler — bu, `Exit_Risk_Score`'u dolaylı olarak `0.22 × 10 = 2.2` puan yükseltir (tam kapasitede). PHASE_1'de `S_Volume/Inst` kapalı olduğundan etkisi yok, ama Faz-2'de sorun olur.

3. **EK-F kanoniklik ilkesi:** `EK-F` şartnamesi "kodda bu dosyada olmayan hiçbir eşik kullanılamaz" der. `10.0` katsayısı `EK-F`'te yok; `EK-G.3`'te hard-coded. Bu, kanoniklik ilkesinin ihlalidir.

### 4.3. Seçenek Karşılaştırması

#### Seçenek A — v6.2.1 Geriye Dönük Uyumluluk (Önerilen)

Asimetrik mod kapalıyken (`ENABLE_ASYMMETRIC_TPSL = false` VEYA `PHASE_1_CORE_ONLY = true`) `crowding_score` katkısı `0` (yani `None` geç, ekleme yapma). Aktifken `EK-F`'teki kalibreli `crowding_contribution_multiplier` parametresini kullan.

```python
score = 0.55 * s_dist + 0.45 * s_climax
if crowding_score is not None and asym_active:
    multiplier = cfg["sat"]["scoring_weights"].get("crowding_contribution_multiplier", 10.0)
    score = min(100.0, score + float(np.clip(crowding_score, 0.0, 1.0)) * multiplier)
# asym kapalı: crowding katkısı yok (v6.2.1 korunur)
```

| Kriter | Değerlendirme |
|---|---|
| 76.11.0 uyumluluk | ++ Asim. kapalıyken v6.2.1 birebir korunur |
| 78A.8 bağımsızlık | + Aktifken dahi `Exit_Risk_Score` eşiği gerekir |
| EK-F kanoniklik | + Katsayı parametre olarak taşınır |
| Test V8-15 | ++ `20.31 == 19.52` geçer |
| Faz-2 davranış | + Aktifken kalibreli katsayı; ablation ile doğrulanır |

#### Seçenek B — `crowding_contribution_multiplier: 10.0` Resmîleştir

Katsayıyı `EK-F`'e resmi parametre olarak yaz; v6.2.1 referans çıkışını güncelle (skoru `19.52` yerine `20.31` bekle).

| Kriter | Değerlendirme |
|---|---|
| 76.11.0 uyumluluk | − `ENABLE_ASYMMETRIC_TPSL = false` iken v6.2.1 skoru değişir |
| 78A.8 bağımsızlık | − Aktif/kapalı bağımsız; +10 katkı her zaman |
| EK-F kanoniklik | + Katsayı resmi |
| Test V8-15 | − Referans güncellenmeli; v6.2.1 uyum kaybolur |
| Faz-2 davranış | − Kapalıyken dahi etki; kalibrasyon belirsiz |

### 4.4. 20.31 != 19.52 Sapmasının Mantıksal Sebep Analizi

Test verisinde `crowding_score = 1.0` (maksimum) ve asimetrik mod kapalı. Beklenen v6.2.1 skoru `19.52`; üretilen `20.31`. Fark = `0.79`.

Kaynak: `S_Volume/Inst` alt skoru (Faz-1'de kapalı, `None`; normalize_weights tarafından ağırlık `S_trend/S_momentum/S_regime`'e dağıtılır). Ama `compute_volume_inst_score` fonksiyonu yine de çağrılır ve `crowding_score * 10.0` ekler. Bu skor `None` yerine `10.0` döner (sadece crowding katkısı). Sonra `normalize_weights` bu `10.0`'ı işleme koyar — beklenen `None`/`0.0` yerine `10.0` puanlık bir alt skor girer.

Düzeltme: Asim. kapalıyken `compute_volume_inst_score` `crowding_score`'u görmezden gelmeli (parametre `None` olarak geçilmeli veya fonksiyon içinde `if asym_active:` koruması olmalı). Bu, `20.31` yerine `19.52` üretir.

### 4.5. Faz-1 ve Faz-2 Davranışı

**Faz-1 (`PHASE_1_CORE_ONLY = true`):**
- `S_Volume/Inst` feature-flag ile kapalı; `compute_volume_inst_score` çağrılmaz veya `None` döner.
- `crowding_score` hesaplanmaz veya kullanılmaz.
- `Exit_Risk_Score` yalnızca `S_trend + S_momentum + S_regime` (normalize 0.62 → 1.0).
- v6.2.1 çıktıları birebir korunur.

**Faz-2 (`ENABLE_ASYMMETRIC_TPSL = true` + `ENABLE_S_VOLUME_INST = true`):**
- `S_Volume/Inst` aktif; `compute_volume_inst_score` çağrılır.
- `crowding_score` hesaplanır ve `crowding_contribution_multiplier` (kalibreli) ile eklenir.
- Çarpan `EK-F`'te parametre; varsayılan `10.0` (başlangıç), ablation ile kalibre edilir.
- `Exit_Risk_Score`'a katkı: `0.22 × (crowding_score × multiplier)` (tam kapasite).

### 4.6. Geriye Dönük Uyumluluk Kuralı

```
if ENABLE_ASYMMETRIC_TPSL == false OR PHASE_1_CORE_ONLY == true OR calibration_mode == COLD_START:
    crowding_contribution = 0.0  # crowding_score hesaba katılmaz
    S_volume_inst = None         # feature-flag ile kapalı
else:
    crowding_contribution = clip(crowding_score, 0, 1) * crowding_contribution_multiplier
    S_volume_inst = 0.55*s_dist + 0.45*s_climax + crowding_contribution
```

Bu, Bölüm 76.11.0 üçlü koşullu kilitle %100 uyumludur.

### 4.7. Nihai Öneri

**Seçenek A:** Asimetrik mod kapalıyken `crowding_score` katkısı `0` (uygulanmaz); aktifken `EK-F`'teki kalibreli `crowding_contribution_multiplier` parametresi (varsayılan `10.0`, ablation ile doğrulanacak) kullanılır. v6.2.1 geriye dönük uyumluluk %100 korunur.

### 4.8. REV-D Uyumluluğu

- **76.11.0 üçlü koşullu kilit:** ++ Birebir uyumlu. Asim. kapalıyken crowding katkısı 0.
- **78A.8 bağımsızlık:** ++ Korunur. Aktifken dahi `Exit_Risk_Score` eşiği gerekir.
- **EK-F kanoniklik:** + `crowding_contribution_multiplier` parametre olarak taşınır.
- **EK-G.3:** Korunur; `if asym_active:` koruması eklenir.
- **Güvenlik kilitleri:** `ENABLE_ASYMMETRIC_TPSL: false` korunur.

### 4.9. Gerekli REV-D Değişiklikleri

| # | Bölüm | Değişiklik | Gerekçe |
|---|---|---|---|
| 1 | EK-F `scoring_weights` (L6786–6787) | `# OWNER_DECISION_REQUIRED` yorumunu kaldır; `crowding_contribution_multiplier: 10.0` ekle (yorum: "yalnızca `ENABLE_ASYMMETRIC_TPSL=true` iken uygulanır; ablation ile kalibre edilecek") | Katsayı kanonik; kullanım koşulu net |
| 2 | EK-G.3 (L7636–7639) | `if crowding_score is not None:` → `if crowding_score is not None and asym_active:`; `10.0` → `cfg["sat"]["scoring_weights"]["crowding_contribution_multiplier"]` | Hard-coded sabit → parametre; asim. kapalıyken katkı 0 |
| 3 | 78A.8 (L4617) | "geçici olarak `clip(crowding_score, 0, 1) * 10.0`" → "asimetrik mod aktifken `crowding_contribution_multiplier` (EK-F) ile; kapalıyken katkı 0" | AK-03 kararı netleştirildi |
| 4 | 76.11.0 (L3808) | Geriye dönük uyumluluk kuralına "crowding_score katkısı asim. kapalıyken 0" ekle | Üçlü kilit kapsamı netleştirildi |
| 5 | EK-G.5 `test_asymmetric_tpsl_disabled` | Referans `19.52` korunur; test geçer | V8-15 kapatıldı |

### 4.10. Gerçek Test Gerektiren Hususlar

- `crowding_contribution_multiplier = 10.0` başlangıç değeri; walk-forward ablation (Bölüm 81A) ile [5.0, 10.0, 15.0] aralığında kalibre edilmeli.
- Faz-2'de `crowding_score` hesaplama yöntemi (CEZP formülü) doğrulanmalı.
- Test `test_asymmetric_tpsl_disabled_preserves_v621_outputs` `31/31` geçmeli (mevcut `30/31`).

### 4.11. Karar Statüsü

**`RECOMMENDED`** — Teknik olarak önerilen çözüm; 76.11.0 üçlü kilitle %100 uyumlu, V8-15 test sapmasını kapatır. `crowding_contribution_multiplier` değeri Faz-2 ablation ile kalibre edilecek.

---

## 5. AK-04 — TRIM_25 Cooldown Süresi

### 5.1. Mevcut Durum (REV-D)

Bölüm 76.11.4 (L3917) ve EK-F `cooldown_days` (L6764) kanonik değer: `TRIM_25_COOLDOWN_DAYS = 1` NYSE iş günü. Bölüm 80A.2 Lifecycle (L5392) ve 80A.3 Cooldown (L5417) aynı değeri kullanır.

**Çelişen kaynaklar:**
- `EK-F`, `76.11.4`, `80A.3`, `85.1`, `EK-G.5`: `1` NYSE iş günü.
- Eski `80A.2` taslağı, `77A` JSON örneği (`2026-12-09` tarihiyle 5 gün), `A6` görev belgesi: `5` iş günü.

REV-C/REV-D tüm ana şartnameyi kanonik `EK-F` değeri olan `1` iş gününe hizalamıştır. Ancak `ARFEZ_v8_0_DENETIM_ENVANTERI` §16.5 bu değerin proje sahibi ürün kararını beklediğini kaydetmiştir.

Cooldown istisnaları (L3923, L5417, L5422–5424):
- Hard Stop (`C_t ≤ Stop_active_t`): Cooldown'a takılmaz, anında EXIT.
- Temel Tez Çöküşü: Cooldown'a takılmaz.
- Earnings Gap ≥ %10: Cooldown'a takılmaz.
- `intraday_breach_count ≥ 2`: Cooldown'a takılmaz.
- `Exit_Risk_Score ≥ EXIT_THRESHOLD (92)`: Cooldown'a takılmaz (EXIT).

### 5.2. Sorunun Önemi

TRIM_25, pozisyonun %25'inin satıldığı ilk kademeli çıkış adımıdır (`Score ∈ [65, 75)`). Cooldown süresi iki riski dengeler:

1. **Whipsaw riski:** Çok kısa cooldown, ardışık günlerde aynı seviyede tekrar TRIM_25 üretebilir. Ama histerezis bandı (±3 puan, Bölüm 76.11.2) ve `trim_level` sayacı (L3869: aynı seviyede tekrar TRIM üretilmez) bu riski azaltır.

2. **Gecikme riski:** Çok uzun cooldown, hızla bozulan trendde bir sonraki trim adımını (TRIM_50) geciktirir. Ama TRIM_50 zaten 5 iş günü cooldown'a sahiptir ve `Score ≥ 75`'te üretilir — TRIM_25 cooldown'ı TRIM_50'yi engellemez (farklı seviyeler).

### 5.3. Seçenek Karşılaştırması

#### Seçenek A — 1 NYSE İş Günü (Önerilen)

Kanonik `EK-F` ile uyumlu. TRIM_25 sonrası 1 iş günü aynı sembolde yeni TRIM_25 üretilmez.

| Kriter | Değerlendirme |
|---|---|
| Whipsaw önleme | + Histerezis ±3 + trim_level sayacı + Score bandı [65,75) |
| Gecikme riski | ++ Hızlı bozulan trendde ertesi gün TRIM_50 mümkün |
| Kanonik uyum | ++ EK-F, 76.11.4, 80A.3, 85.1 ile %100 |
| EXIT istisnası | ++ Score ≥ 92 her zaman muaf |
| Test uyumu | ++ EK-G.5 `cooldown_days.TRIM_25: 1` |
| Doküman tutarlılık | ++ Tüm aktif dokümanlar 1'i kullanır |

#### Seçenek B — 5 NYSE İş Günü

Eski `80A.2` taslağıyla uyumlu. TRIM_25 sonrası 5 iş günü aynı sembolde yeni TRIM üretilmez.

| Kriter | Değerlendirme |
|---|---|
| Whipsaw önleme | ++ Çok güçlü; 5 gün aynı sembolde yeni trim yok |
| Gecikme riski | − Hızlı bozulan trendde 1 hafta bekleme; TRIM_50 gecikir |
| Kanonik uyum | − EK-F, 76.11.4, 80A.3, 85.1 ile çelişir (hepsi güncellenmeli) |
| EXIT istisnası | + Score ≥ 92 muaf (aynı) |
| Test uyumu | − EK-G.5 güncellenmeli |
| Doküman tutarlılık | − 5 kaynak güncellenmeli: EK-F, 76.11.4, 77A JSON, 80A.2, EK-G.5, A6 |

### 5.4. Teknik ve Risk Gerekçesi

**1 NYSE iş günü önerilir.** Gerekçe:

1. **TRIM_25 zaten en küçük çıkış adımı:** %25 satış; küçük kısmi realizasyon. Cooldown'ın amacı gürültü filtrelemek; 1 gün gürültüyü filtreler, 5 gün fazla.

2. **Whipsaw koruması çoklu katmanla sağlanır:**
   - Histerezis bandı ±3 puan (Bölüm 76.11.2, `HYSTERESIS_BAND: 3`).
   - `trim_level` sayacı: `trim_level == 0` iken TRIM_25 üretilir, sonra `trim_level = 1` olur; aynı seviyede tekrar TRIM_25 üretilmez (L3865–3869).
   - Score bandı [65, 75): Score 65'in altına düşerse WATCH'a iner; 75 üstüne çıkarsa TRIM_50'ye yükselir.
   - EXIT_THRESHOLD (92) her zaman muaf.

3. **Hızlı bozulan trend kritik:** Bir hisse `Score = 68` (TRIM_25) üretirse, ertesi gün `Score = 78`'e çıkarsa (hızlı bozulma) TRIM_50 üretmek gerekir. 5 günlük cooldown TRIM_50'yi de engeller (TRIM_50 cooldown 5 gün). 1 günlük cooldown ertesi gün TRIM_50'ye izin verir.

4. **Faz-1 çekirdek felsefe:** v6.2.1 krizde stop gevşek (M=4.0), trim erken (trim_score=55). Bu, whipsaw'ı stop seviyesinde önler; cooldown'da değil. Cooldown 1 gün yeterli.

5. **Kanonik uyum:** 1 gün tüm aktif dokümanlarda (`EK-F`, `76.11.4`, `80A.3`, `85.1`, `EK-G.5`) mevcut. 5 gün seçilirse 6 kaynak güncellenmeli — değişiklik maliyeti yüksek, teknik kazanç düşük.

### 5.5. EXIT ve Hard Stop İstisnaları

Cooldown ne olursa olsun (1 veya 5 gün), aşağıdaki kesiciler her zaman muaf (L3923, L5422–5424):

- **Hard Stop:** `C_t ≤ Stop_active_t` → anında EXIT.
- **Temel Tez Çöküşü:** `ROIC` düşüşü + marj daralması + teknik kırılım → EXIT.
- **Earnings Gap ≥ %10:** Bölüm 76.8 → EXIT.
- **`intraday_breach_count ≥ 2`:** Intraday Collar tekrar ihlal → EXIT.
- **`Exit_Risk_Score ≥ 92`:** EXIT_THRESHOLD → EXIT.

Bu istisnalar cooldown süresinden bağımsızdır; 1 gün veya 5 gün seçimi bunları etkilemez.

### 5.6. Rejim Bazlı Farklılaşma Değerlendirmesi

Düşünüldü: `CRISIS_STRESS` rejiminde cooldown 0 (hızlı çıkış), `RISK_ON`'da 1 gün (kâr koruma). Ancak:

- **Reddedilir.** Gerekçe:
  - Cooldown zaten Exit_Risk_Score ile rejime duyarlı (`trim_score`: `RISK_ON=70`, `CRISIS_STRESS=55`). Krizde TRIM_25 daha erken tetiklenir; cooldown süresini de değiştirmek çift cezalandırma.
  - Hard Stop krizde her zaman muaf; cooldown'ı beklemez.
  - Karmaşıklık artar; test ve kalibrasyon yükü ekler.

Rejim bazlı cooldown **önerilmez**; sabit 1 NYSE iş günü korunur.

### 5.7. Nihai Öneri

**1 NYSE İş Günü (Seçenek A).** Kanonik `EK-F` ile uyumlu; whipsaw koruması histerezis + trim_level + Score bandı ile sağlanır; hızlı bozulan trendde gecikme riski minimize edilir; EXIT/hard-stop istisnaları korunur.

### 5.8. REV-D Uyumluluğu

- **76.11.4:** Korunur (1 iş günü).
- **EK-F `cooldown_days`:** Korunur (`TRIM_25: 1`).
- **80A.3:** Korunur.
- **85.1:** Korunur.
- **EK-G.5:** Korunur.
- **Güvenlik kilitleri:** Etkilenmez.

### 5.9. Gerekli REV-D Değişiklikleri

| # | Bölüm | Değişiklik | Gerekçe |
|---|---|---|---|
| 1 | 76.11.4 (L3928) | `OWNER_DECISION_REQUIRED (AK-04)` etiketini kaldır; "kanonik değer 1 NYSE iş günü — teknik karar" notu ekle | AK-04 sonuçlandı |
| 2 | EK-F `cooldown_days.TRIM_25` (L6764) | Yorum ekle: "# NYSE iş günü — whipsaw histerezis + trim_level ile korunur" | Karar gerekçesi dokümante |
| 3 | 80A.3 (L5417) | Aynı yorum ekle | Tutarlılık |
| 4 | EK-G.5 | `test_trim25_cooldown_1d` testi zaten mevcut; korunur | Doğrulama |
| 5 | Eski 80A.2 / 77A JSON / A6 | "5 iş günü" kalıntıları tamamen kaldırıldı (REV-D'de zaten temizlendi) | Hijyen |

**Not:** 5 iş günü seçilirse güncellenecek kaynaklar: `EK-F`, `76.11.4`, `77A` JSON, `80A.2`, `80A.3`, `85.1`, `EK-G.5`, `A6` (8 kaynak). 1 iş günü için ek değişiklik yok (kanonik değer zaten bu).

### 5.10. Gerçek Test Gerektiren Hususlar

- Walk-forward backtest'te TRIM_25 cooldown 1 vs 5 gün karşılaştırılmalı (PPR, MaxDD, whipsaw oranı).
- Hızlı bozulan trend senaryolarında (flash crash sonrası) 1 günün yeterli olduğu doğrulanmalı.
- EK-G.5 `test_trim25_cooldown_1d` real veriyle koşulmalı.

### 5.11. Karar Statüsü

**`RECOMMENDED`** — Teknik olarak önerilen çözüm; kanonik `EK-F` ile %100 uyumlu, whipsaw koruması çoklu katmanla sağlanır. Proje sahibi ürün onayı (AK-04'ün `OWNER_APPROVAL_REQUIRED` statüsü) bu raporla `RECOMMENDED`'a yükseltilmiştir; nihai açma kararı proje sahibinin.

---

## 6. AK-05 — Şema Birleştirme, Histerezis ve PYRAMID_CANDIDATE

### 6.1. Mevcut Durum (REV-D)

AK-05 beş alt sorunu içerir:

#### 6.1.1. Şema Farkları

| Şema Kaynak | Alan Sayısı | Hedef |
|---|---|---|
| `80A.1` domain şeması (L5334–5368) | 33 alan | `PositionState` |
| `EK-G.2` SQLite prototip (L5461–5485) | 24 kolon | `PositionState` dataclass |
| `77A` JSON örneği (L4194–...) | 29 alan | `SatDecision` |
| `EK-G.3` `SatDecision` | 23 alan | `SatDecision` dataclass |
| `EK-F` `audit_trail_sat.REQUIRED_FIELDS` (L6820–6854) | 34 alan | Audit kaydı |
| `EK-G.4c` prototip audit | 5 alan | Audit kaydı (kayıt yok) |

#### 6.1.2. ±3 Puan Histerezis

Bölüm 76.11.2 (L3880): "Histerezis bandı ±3 puan ve cooldown (Bölüm 80A) whipsaw önler." EK-F `exit_risk_score.HYSTERESIS_BAND: 3` (L6745).

**Ancak `PositionState` şemasında `last_exit_risk_score` / `active_score_band` alanı yoktur.** Bölüm 77A Adım 9 (L4174) notu: "±3 puan histerezis bandının uygulanması için `PositionState` şemasına `last_exit_risk_score` / `active_score_band` alanının eklenmesi beklenmektedir; alan eklenene kadar `EK-G.3` mevcut eşik karşılaştırmasıyla çalışır."

#### 6.1.3. PYRAMID_CANDIDATE

`EK-G.4c` `PortfolioCoordinator.resolve_action` (L8292–8294) bazı hallerde `PYRAMID_CANDIDATE` döndürür:

```python
if sat_decision.action == "HOLD":
    if al_action == "BUY_CANDIDATE" and current_weight < max_weight:
        return "PYRAMID_CANDIDATE"
    return "HOLD"
```

**Ancak `PYRAMID_CANDIDATE` Bölüm 77 Adım 13 karar etiket matrisinde tanımsızdır** (L4107–4112). Matris: `BUY_CANDIDATE`, `HOLD`, `REDUCE_REVIEW`, `BUY_CANDIDATE (PULLBACK)`, `WAIT`.

Piramit kurma (`pyramiding`) Bölüm 76.11.0 kapsamında Faz-2 ertelenmiş (`DEFER`) listededir. REV-D notu (L4114): "Karar kesinleşene kadar `PYRAMID_CANDIDATE` üretimi `BUY_CANDIDATE (PULLBACK)` / `BUY_CANDIDATE` kapsamında değerlendirilmelidir."

#### 6.1.4. Magic Number'lar

`EK-G.3` / `EK-G.4c` içindeki sabitler `EK-F`'te kanonik değildir:

| Sabit | Konum | Değer | Kullanım |
|---|---|---|---|
| `0.999` | L7936 | Profit floor çarpanı | `PF = pos.entry_price * 0.999` (fallthrough) |
| `1.15` | L7999, L8343 | Hedef çarpanı | `target_price = close * 1.15` (varsayılan) |
| `0.015` | L8009 | Likidite eşiği | `if adv < 0.015: ...` |
| `50_000_000` | L8009 | Min market cap | `if mcap < 50_000_000: ...` |
| `100.0 - exit_risk * 0.5` | L8082 | Skor penalty | `score = 100.0 - exit_risk * 0.5` |

#### 6.1.5. Effective_RR_Net Açık Pozisyonda

Bölüm 79.2 (L4821) notu: "`EK-G.3` tarafından `entry` yerine `pos.entry_price` ve `new_stop` ile çağrılmasının semantik sınırı Açık Konu olarak izlenir."

`compute_effective_rr_net(entry=pos.entry_price, stop=new_stop, target=...)` çağrısı, açık pozisyonun mevcut R/R'sini hesaplar. Ama kanonik `Effective_RR_Net` (L4816) giriş anı kararı içindir: `(Target_blended - Entry - c_round_trip) / ((Entry - Stop_active) + c_round_trip)`.

### 6.2. Sorunun Önemi

Şema çelişkileri, spec–kod–DB arasındaki tutarsızlığın kaynağıdır. Bir alan `80A.1`'de var ama `EK-G.2`'de yoksa, prototip kod o alanı okuyamaz/yazamaz. Histerezis alanı yoksa ±3 puan kuralı uygulanamaz. PYRAMID_CANDIDATE tanımsızsa, koordinatör tanımsız etiket üretir. Magic number'lar EK-F'te değilse, kalibrasyon ve audit izlenemez.

Bu sorunlar Faz-1 gerçek depo inşasında (`arfez/` paketi, `schemas/` modülü) çözülmezse, sistem tutarsız çalışır ve audit güvenilir olmaz.

### 6.3. Seçenek Karşılaştırması

#### Seçenek A — Tam Kanonik Tekilleştirme (Önerilen)

Tek `schemas/` veri sözleşmesi modülü; `PositionState` 35 alan (33 mevcut + `last_exit_risk_score` + `active_score_band`); `SatDecision` 30 alan (29 + `last_exit_risk_score`); audit 34 alan (EK-F'te tanımlı, EK-G.4c'e full uygulanır). `ENABLE_PYRAMIDING: false` Faz-2 bayrağı; `PYRAMID_CANDIDATE` `BUY_CANDIDATE` kapsamında. Tüm magic number'lar EK-F'e taşınır.

| Kriter | Değerlendirme |
|---|---|
| Spec–şema–kod uyumu | ++ %100 birebir |
| Histerezis uygulanabilirlik | ++ `last_exit_risk_score` ile |
| PYRAMID netlik | ++ `ENABLE_PYRAMIDING` bayrağı + matris |
| Magic number kanoniklik | ++ EK-F'te parametre |
| Effective_RR_Net semantik | ++ Telemetri vs karar ayrımı |
| Migration maliyeti | Orta; 33→35 alan, prototip güncelleme |

#### Seçenek B — Çekirdek Sadeleştirme

24 alanlı çekirdek şemayı koru; `PYRAMID_CANDIDATE` kaldır; magic number'lar hard-coded kalsın.

| Kriter | Değerlendirme |
|---|---|
| Spec–şema–kod uyumu | − 33 vs 24 fark kalır |
| Histerezis | − Uygulanamaz |
| PYRAMID netlik | + Kaldırılır |
| Magic number | − Hard-coded |
| Migration maliyeti | + Düşük |

### 6.4. Tek Kanonik Şema Önerisi

#### PositionState (35 alan)

`80A.1` 33 alan + 2 yeni:

| # | Alan | Tip | Kaynak | Not |
|---|---|---|---|---|
| 1–33 | (mevcut 80A.1 alanları) | — | 80A.1 | Korunur |
| 34 | `last_exit_risk_score` | REAL | **YENİ (AK-05)** | ±3 histerezis için |
| 35 | `active_score_band` | TEXT | **YENİ (AK-05)** | `"HOLD"/"WATCH"/"TRIM_25"/...` |

#### SatDecision (30 alan)

`77A` JSON 29 alan + 1 yeni:

| # | Alan | Tip | Kaynak | Not |
|---|---|---|---|---|
| 1–29 | (mevcut 77A JSON alanları) | — | 77A | Korunur |
| 30 | `last_exit_risk_score` | REAL | **YENİ (AK-05)** | Histerezis telemetri |

#### Audit Trail (34 alan)

`EK-F` `audit_trail_sat.REQUIRED_FIELDS` (L6820–6854) zaten 34 alan tanımlar. `EK-G.4c` prototip şu an 5 alan kaydeder; tam 34 alan sözleşmesi Faz-1 depo inşasında uygulanır.

### 6.5. Histerezis Kuralı

```
# EK-G.3 sell_engine.evaluate içinde:
current_score = exit_risk_score
last_score = pos.last_exit_risk_score  # 35 alan eklendi
band = pos.active_score_band           # "TRIM_25" vb.

# Yükseliş (risk artıyor):
if current_score > last_score:
    new_band = map_score_to_band(current_score)  # normal eşik kontrolü
else:
    # Düşüş (risk azalıyor): histerezis uygula
    threshold = band_upper_bound(band) + HYSTERESIS_BAND  # +3
    if current_score < threshold:
        new_band = map_score_to_band(current_score)  # bandan düş
    else:
        new_band = band  # bandan korun (±3 within)

pos.last_exit_risk_score = current_score
pos.active_score_band = new_band
```

Örnek: `TRIM_25` (Score 70), sonraki barda Score 68 → `68 < 65 + 3 = 68` → `TRIM_25` korunur (68 >= 65 eşiğin +3 histerezis alt sınırı). Score 62'ye düşerse → `62 < 68` → `WATCH`'a iner.

### 6.6. PYRAMID_CANDIDATE Kararı

**Karar: `PYRAMID_CANDIDATE` üretilmez; `ENABLE_PYRAMIDING: false` Faz-2 bayrağı tanımlanır.**

`PortfolioCoordinator.resolve_action` (L8292–8294) güncellenir:

```python
if sat_decision.action == "HOLD":
    if al_action == "BUY_CANDIDATE" and current_weight < max_weight:
        # PYRAMID_CANDIDATE yerine: Faz-2 pyramiding kapalı
        if feature_flags.get("ENABLE_PYRAMIDING", False):
            return "PYRAMID_CANDIDATE"
        else:
            return "BUY_CANDIDATE"  # mevcut pozisyona ekleme değil, yeni aday
    return "HOLD"
```

`ENABLE_PYRAMIDING: false` varsayılan. `true` olduğunda matrise `PYRAMID_CANDIDATE` eklenir (Faz-2). `EK-F` `feature_flags` bloğuna eklenir:

```yaml
feature_flags:
  ENABLE_PYRAMIDING: false   # Faz-2: açık pozisyona ekleme (pyramiding)
```

### 6.7. Magic Number'ların EK-F'e Taşınması

| Sabit | EK-F Yeni Parametre | Varsayılan | Bölüm |
|---|---|---|---|
| `0.999` | `sat.profit_floor.fallthrough_factor` | 0.999 | EK-G.3 L7936 |
| `1.15` | `sat.target_price.default_mult` | 1.15 | EK-G.3 L7999, EK-G.4c L8343 |
| `0.015` | `sat.liquidity.min_adv_ratio` | 0.015 | EK-G.3 L8009 |
| `50_000_000` | `sat.universe.min_market_cap_usd` | 50000000 | EK-G.3 L8009 |
| `100.0 - exit_risk * 0.5` | `sat.scoring.exit_risk_penalty_formula: "100.0 - exit_risk * 0.5"` | — | EK-G.3 L8082 |

### 6.8. Effective_RR_Net Açık Pozisyonda Semantiği

**Ayrım:**

- **Giriş anı (AL motoru, Bölüm 79.2):** `Effective_RR_Net` karar girdisidir. `Entry`, `Stop_active`, `Target_blended` giriş anı değerleriyle hesaplanır. `effective_rr_net < 1.5` → `WAIT("EFFECTIVE_RR_INSUFFICIENT")`.
- **Açık pozisyon (SAT motoru, EK-G.3):** `Effective_RR_Net` **telemetridir**, karar girdisi değil. `compute_effective_rr_net(entry=pos.entry_price, stop=new_stop, target=...)` açık pozisyonun kalan R/R'sini ölçer. Audit'e `effective_rr_net` alanına yazılır; WAIT üretmez.

Bu ayrım `79.2` notuyla (L4821) çözülür: "`entry` yerine `pos.entry_price` çağrısı telemetri amaçlıdır; giriş anı kararı Bölüm 79.2 `Entry` ile."

### 6.9. Faz-1 ve Faz-2 Davranışı

**Faz-1 (`PHASE_1_CORE_ONLY = true`):**
- Histerezis: `last_exit_risk_score` yazılır ama ±3 kuralı `EK-G.3`'te uygulanır (alan eklendikten sonra).
- Asimetrik `Effective_RR_Net`: `null` (asim. kapalı).
- Pyramiding: `ENABLE_PYRAMIDING: false` → `PYRAMID_CANDIDATE` üretilmez.
- Magic number'lar: EK-F'te parametre; Faz-1'de `S_Volume/Inst` kapalı olduğundan çoğu kullanılmaz.

**Faz-2 (`ENABLE_ASYMMETRIC_TPSL = true`):**
- Histerezis: Tam aktif.
- `Effective_RR_Net`: Açık pozisyonda telemetri + giriş anı karar girdisi.
- Pyramiding: `ENABLE_PYRAMIDING` bayrağı ile açılabilir (Faz-2 karar).
- Magic number'lar: Kalibre edilebilir parametreler.

### 6.10. Nihai Öneri

**Seçenek A:** Tek `schemas/` sözleşmesi (35+30+34 alan), `last_exit_risk_score` eklenmesi, `ENABLE_PYRAMIDING: false` bayrağı, tüm magic number'ların EK-F'e taşınması, açık pozisyonda `Effective_RR_Net` telemetri/karar ayrımı.

### 6.11. REV-D Uyumluluğu

- **80A.1:** + 2 alan eklenir (35 toplam).
- **77A JSON:** + 1 alan (30 toplam).
- **EK-F `audit_trail_sat`:** Korunur (34 alan).
- **EK-G.2:** 24 → 35 kolona güncellenir.
- **EK-G.3:** 23 → 30 alana güncellenir; histerezis uygulanır; magic number'lar parametre okur.
- **EK-G.4c:** 5 → 34 audit alanına güncellenir (Faz-1 depo).
- **76.11.2:** ±3 histerezis uygulanır hale gelir.
- **77 Adım 13:** `PYRAMID_CANDIDATE` tanımsızlıktan çıkar (`ENABLE_PYRAMIDING` bayrağı ile).
- **Güvenlik kilitleri:** Etkilenmez.

### 6.12. Gerekli REV-D Değişiklikleri

| # | Bölüm | Değişiklik | Gerekçe |
|---|---|---|---|
| 1 | 80A.1 (L5334–5368) | `last_exit_risk_score` (REAL) ve `active_score_band` (TEXT) alanları ekle | ±3 histerezis |
| 2 | 77A JSON (L4194) | `last_exit_risk_score` alanı ekle | Telemetri |
| 3 | EK-G.2 (L5461–5485) | `PositionState` dataclass'a `last_exit_risk_score`, `active_score_band` ekle; SQLite şema 24→35 kolon | Şema birleştirme |
| 4 | EK-G.3 | `SatDecision` 23→30 alan; histerezis `if` bloğu; magic number'lar `cfg` okuma | Şema + histerezis + parametre |
| 5 | EK-G.4c (L8289–8296) | `PYRAMID_CANDIDATE` → `if feature_flags["ENABLE_PYRAMIDING"]:` koruması; `else: BUY_CANDIDATE` | PYRAMID kararı |
| 6 | EK-G.4c audit | 5→34 alan (Faz-1 depo) | Audit bütünlüğü |
| 7 | EK-F `feature_flags` | `ENABLE_PYRAMIDING: false` ekle | Faz-2 bayrağı |
| 8 | EK-F `sat.profit_floor` | `fallthrough_factor: 0.999` | Magic number |
| 9 | EK-F `sat.target_price` | `default_mult: 1.15` | Magic number |
| 10 | EK-F `sat.liquidity` | `min_adv_ratio: 0.015` | Magic number |
| 11 | EK-F `sat.universe` | `min_market_cap_usd: 50000000` | Magic number |
| 12 | EK-F `sat.scoring` | `exit_risk_penalty_formula: "100.0 - exit_risk * 0.5"` | Magic number |
| 13 | 79.2 (L4821) | "semantik sınırı Açık Konu" → "telemetri amaçlı; giriş anı kararı Bölüm 79.2 `Entry` ile" | Effective_RR_Net semantiği |
| 14 | 77 Adım 13 (L4114) | `OWNER_DECISION_REQUIRED` etiketini kaldır; `ENABLE_PYRAMIDING: false` bayrağı tanımlandı | PYRAMID kararı |
| 15 | 77A Adım 9 (L4174) | `OWNER_DECISION_REQUIRED` etiketini kaldır; `last_exit_risk_score` alanı eklendi | Histerezis |

### 6.13. Gerçek Test Gerektiren Hususlar

- Şema migration: mevcut (olmayan) pozisyonlar için `last_exit_risk_score = NULL`, `active_score_band = "HOLD"` başlatma.
- Histerezis ±3 puan gerçek veriyle doğrulanmalı; çok sıkı/gevşek olabilir.
- `ENABLE_PYRAMIDING` Faz-2'de açıldığında matris ve boyut limitleri (%50 kısıtlı?) tanımlanmalı.
- Magic number varsayılan değerleri ablation ile kalibre edilmeli.

### 6.14. Karar Statüsü

**`RECOMMENDED` + `RUNTIME_VALIDATION_REQUIRED`** — Şema, histerezis ve PYRAMID tasarımı önerilebilir; migration ve histerezis kalibrasyonu gerçek depo ile doğrulanmalı. Sistem Mimarı + Proje Sahibi onayı.

---

## 7. AK-06 — Hisse Evreni, SEC Verileri ve Portföy Mutabakatı

### 7.1. Mevcut Durum (REV-D)

Bölüm 76.7.1 (L3713–3718) ana araştırma evrenini tanımlar:

- **Ana Evren (`UNIVERSE_SIZE = 40–60`):** `NASDAQ` + `S&P 500` bileşenleri; `MIN_PRICE_USD ≥ $5.0`, `MIN_ADV_USD ≥ $20M`, `MIN_HISTORY_DAYS ≥ 252`, PIT filtresi.
- **İzleme Listesi (Watchlist):** ETF'ler (`GLD`, `EMXC`), `$5` altı hisseler (`ACHR` $3.38, `TE` $1.36), belirsiz ticker'lar (`NATL`) — ana evren sayımına dahil edilmez.
- **NWR (New World Radar):** 19 şirket seti; yardımcı araştırma katmanı; ana evrene karıştırılmaz.
- **Doğrulanmamış Veri Yasağı:** `COMPLETE_VERIFIED` olmayan finansallar, EPS/ADS oranları `WAIT("DATA_QUALITY")` olarak ele alınır.

Bölüm 79.3 (L4874–4876) Manuel Portföy Modu: Kill Switch kullanıcının onayladığı pozisyonların MTM değişimi üzerinden çalışır; mutabakat eksikliğinde `RECONCILIATION_REQUIRED`.

**Doğrulanamayan kalemler:**
- `41 vs 42 vs 45 vs 46` sembol sayım farkları (watchlist diff).
- `ACHR` ($3.38), `TE` ($1.36), `NATL` ticker politikası.
- `GOOGL` 8-K, `DDOG` Q3 bilanço, `SKHY` SEC F-1/20-F ADS/EPS doğrulaması.
- 4 hisseli kullanıcı portföyü (`GOOGL`, `DDOG`, `SKHY`, `META`) gerçek ekstre/60G korelasyon mutabakatı.

**Kısıt:** Bu oturumda canlı SEC EDGAR erişimi ve broker ekstresi yoktur. Gerçek veri olmadan doğrulanmış gibi davranılmaz.

### 7.2. Sorunun Önemi

Evren filtresi, sistemin hangi hisseleri işleyeceğini belirler. `$5` altı penny-stock'lar yüksek volatilite ve düşük likidite riski taşır; doğrulanmamış ticker'lar veri karışıklığına yol açar. SEC birincil kaynak olmadan EPS/ADS doğrulaması yapılamaz; yanlış finansal veri karar motorunu bozar.

Portföy mutabakatı olmadan Kill Switch yanlış tetiklenebilir (örneğin geç girilen pozisyon günlük zarar sayılırsa) veya pozisyon boyutu yanlış hesaplanabilir.

### 7.3. Seçenek Karşılaştırması

#### Seçenek A — `MIN_PRICE_USD ≥ $5.0` Sıkı Uygulama + SEC Mutabakatı (Önerilen)

`$5` altı (`ACHR`, `TE`) ve doğrulanmamış ticker'lar (`NATL`) ana evrenden dışlanır. SEC 8-K/20-F/10-Q ile sembol bazlı doğrulama.

| Kriter | Değerlendirme |
|---|---|
| 76.7 uyum | ++ %100 |
| Penny-stock riski | ++ Sıfır |
| SEC doğrulama | + Prosedür tanımlı; gerçek veri beklenir |
| NWR fırsatları | − Bazı elenir (ama NWR ayrı katman) |
| Mutabakat | + Broker ekstresiyle |

#### Seçenek B — Özel İstisna Listesi / Sandbox Havuzu

`$5` altı seçili ticker'lar NWR altında ayrı deneysel havuzda.

| Kriter | Değerlendirme |
|---|---|
| 76.7 uyum | − Filtre disiplini gevşer |
| Penny-stock riski | − Var |
| NWR fırsatları | + Korunur |
| Karmaşıklık | + Ek havuz yönetimi |

### 7.4. Nihai Evren Kabul/Ret Politikası

**Seçenek A:** Sıkı `$5` altı ve doğrulanmamış ticker dışlama.

```
Ana Evren Kabul Kriterleri (hepsi zorunlu):
1. Borsa: NASDAQ veya S&P 500 bileşeni
2. MIN_PRICE_USD ≥ $5.0 ( günlük kapanış)
3. MIN_ADV_USD ≥ $20M (20 günlük ortalaması)
4. MIN_HISTORY_DAYS ≥ 252 (1 yıl PIT OHLCV)
5. quality_status == VALID
6. available_at <= decision_time (PIT filtresi)
7. SEC doğrulaması: ticker → CIK eşleşmesi EDGAR'da
8. Tedarikçi doğrulaması: sembol/borsa/isim tutarlılığı

Ret Nedenleri:
- $5 altı → WAIT("UNIVERSE_OUT_OF_SCOPE") (ACHR, TE)
- Doğrulanmamış ticker → WAIT("DATA_QUALITY") (NATL)
- ETF → watchlist, ana evren değil (GLD, EMXC)
- NWR → yardımcı katman; 76.7 kapılarını geçmeden işlem aday değil
- BIST/TRY/OTC/warrant/options → UNIVERSE_EXCLUDED
```

### 7.5. Minimum Fiyat Filtresi Kararı

`MIN_PRICE_USD: 5.0` (EK-F L6590) korunur. Gerekçe:
- Penny-stock likidite riski (spread geniş, slippage yüksek).
- Manipülasyon riski (pump-dump).
- `MAX_ADV_PARTICIPATION = 0.05` ($20M ADV'de $1M katılım) küçük fiyatlı hisselerde lot sayısını çok büyütür.
- Kurumsal veri kalitesi düşük.

`ACHR` ($3.38) ve `TE` ($1.36) ana evrene alınmaz; watchlist/NWR'de izlenir.

### 7.6. SEC Doğrulama Prosedürü

Dış araştırma (SEC Financial Reporting Manual Topic 6, Form 20-F PDF, LexisNexis, Finrep) ile doğrulanan filing tipleri:

| Filing | Amaç | Zorunluluk | Kaynak |
|---|---|---|---|
| **Form 10-K** | ABD domistik issuer yıllık rapor | Yıllık | SEC EDGAR |
| **Form 10-Q** | ABD domistik issuer季度 rapor | Çeyreklik | SEC EDGAR |
| **Form 8-K** | Önemli olay (material event) | Olaya bağlı | SEC EDGAR |
| **Form 20-F** | Yabancı özel emitör (FPI) yıllık rapor | Mali yıl sonundan 4 ay içinde | SEC EDGAR |
| **Form F-1** | FPI IPO kayıt beyanı | Halka arz | SEC EDGAR |
| **Form 6-K** | FPI geçici rapor | Olaya bağlı | SEC EDGAR |

**Doğrulama adımları:**

1. **Ticker → CIK eşleşmesi:** SEC EDGAR `https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK={ticker}&type=10-K` ile ticker'ın CIK (Central Index Key) numarasını doğrula.
2. **Borsa/ihracatçı tipi:** 10-K (domestic) vs 20-F (foreign private issuer) — `SKHY` gibi yabancı emitörler 20-F dosyalamalı.
3. **ADS/EPS doğrulaması:** 20-F Exhibit 4 ADS tanımı + Income Statement EPS. `SKHY` ADS oranı 20-F'ten doğrulanır.
4. **8-K önemli olay:** Broker ekstresindeki tarihlerle 8-K filing tarihleri karşılaştır (bölünme, temettü, yönetim değişikliği).
5. **PIT filtresi:** `available_at = SEC filing tarihi`; `asof_date = bilanço dönemi sonu`.

**SKHY özel:** `SKHY` ticker'ı SEC EDGAR'da F-1/20-F dosyalamış bir yabancı özel emitör olarak doğrulanmalı. ADS oranı (1 ADS = N ordinary share) ve EPS (USD cinsinden) 20-F Income Statement + Exhibit'ten çekilir. **Bu oturumda canlı EDGAR erişimi yok; doğrulama beklenir.**

### 7.7. Sembol Uyumsuzluğu ve UNVERIFIED Davranışı

```
if ticker not in SEC_EDGAR_CIK_MAP:
    → WAIT("UNVERIFIED_TICKER")
    → quality_status = "UNVERIFIED"
    → karar girdisi olarak KULLANILMAZ
if SEC verified but broker ticker farklı (örn. GOOGL vs GOOG):
    → ticker_broker = "GOOGL" (class A), ticker_sec = "GOOGL"
    → mutabakat gerekli
if ADS/EPS SEC'ten alınamadı:
    → WAIT("SEC_DATA_MISSING")
    → S_valuation = None, normalize_weights dağıtır
```

**UNVERIFIED davranışı:** `UNVERIFIED` finansal veri hiçbir zaman karar girdisi olmaz (Bölüm 76.7.1 madde 3). `MANUAL_PORTFOLIO` modunda otomatik emir gönderilmez.

### 7.8. Portföy Mutabakat Kuralları

4 hisseli portföy (`GOOGL`, `DDOG`, `SKHY`, `META`) için:

1. **Broker ekstresi:** Her pozisyon için `entry_date`, `avg_entry_price`, `quantity`, `commission` broker API'sinden/dosyasından alınır.
2. **Sistem kaydı:** `Portfolio_State_Store`'daki `avg_entry_price` ve `cost_basis_usd` ile karşılaştır.
3. **Fark > tolerance:** `RECONCILIATION_REQUIRED` uyarısı; yeni pozisyon açılmaz (Bölüm 79.3).
4. **Tolerance:** Fiyat farkı ≤ %0.5 ve adet farkı ≤ 0 (yuvarlama) kabul edilir.
5. **Kill Switch MTM:** Broker ekstresindeki günlük değer değişimi Kill Switch `DAILY_LOSS_L1/L2/L3` için kullanılır. Nakit çekme, temettü, geç girilen pozisyon günlük zarar sayılmaz (L4876).
6. **60G korelasyon:** Portföy 60 günlük getirilerinin korelasyon matrisi `CORR_REDUCE_THRESHOLD = 0.75` ile kontrol edilir. Yeni adayın portföy maksimum korelasyonu > 0.75 ise `Q_corr,j = 0.50` (ceza).

### 7.9. Gerçek Veri Gerektiren Maddeler

Bu oturumda doğrulanamayan kalemler:

| Kalem | Gereken Veri | Statü |
|---|---|---|
| `41/42/45/46` sayım farkı | Watchlist sembol bazlı diff + PIT/ADV doğrulama | `EXTERNAL_DATA_REQUIRED` |
| `ACHR` ($3.38) | Canlı fiyat + ADV doğrulama | `$5` altı → dışlandı |
| `TE` ($1.36) | Canlı fiyat + ADV doğrulama | `$5` altı → dışlandı |
| `NATL` | SEC EDGAR CIK eşleşmesi | `UNVERIFIED` → doğrulanana kadar dış |
| `GOOGL` 8-K | SEC EDGAR 8-K filing + broker ekstre | `EXTERNAL_DATA_REQUIRED` |
| `DDOG` Q3 | SEC EDGAR 10-Q + broker ekstre | `EXTERNAL_DATA_REQUIRED` |
| `SKHY` F-1/20-F | SEC EDGAR F-1/20-F + ADS/EPS doğrulama | `EXTERNAL_DATA_REQUIRED` |
| `META` | SEC EDGAR 10-K/10-Q + broker ekstre | `EXTERNAL_DATA_REQUIRED` |
| 60G korelasyon | 60 günlük PIT OHLCV + portföy getirileri | `EXTERNAL_DATA_REQUIRED` |

### 7.10. Nihai Öneri

**Seçenek A:** `$5` altı ve doğrulanmamış ticker'lar `WAIT("UNIVERSE_OUT_OF_SCOPE")` / `WAIT("DATA_QUALITY")` ile elenir. SEC 8-K/20-F/10-Q doğrulama prosedürü uygulanır. Portföy mutabakatı broker ekstresiyle yapılır.

### 7.11. REV-D Uyumluluğu

- **76.7.1:** ++ %100 uyumlu (`$5` altı dışlama, NWR ayrımı).
- **76.7:** ++ Korunur (`MIN_PRICE_USD: 5.0`).
- **79.3:** ++ Korunur (mutabakat `RECONCILIATION_REQUIRED`).
- **76.12:** ++ UNVERIFIED veri yasağı.
- **Güvenlik kilitleri:** Etkilenmez.

### 7.12. Gerekli REV-D Değişiklikleri

| # | Bölüm | Değişiklik | Gerekçe |
|---|---|---|---|
| 1 | 76.7.1 (L3718) | `OWNER_DECISION_REQUIRED (AK-06)` etiketini `EXTERNAL_DATA_REQUIRED` ile değiştir; prosedür tanımlandı | AK-06 prosedür netleştirildi |
| 2 | EK-F `universe` (L6580–6592) | `SEC_VERIFICATION_REQUIRED: true`, `SEC_FILING_TYPES: ["10-K", "10-Q", "8-K", "20-F", "F-1", "6-K"]` ekle | SEC doğrulama prosedürü |
| 3 | EK-F `universe` | `RECONCILIATION_TOLERANCE_PCT: 0.005`, `RECONCILIATION_TOLERANCE_QTY: 0` ekle | Mutabakat toleransı |
| 4 | EK-F `data_quality` (L6601–6607) | `QUALITY_STATES` listesine `"UNVERIFIED"` ekle (zaten var ama vurgu) | UNVERIFIED davranışı |
| 5 | 79.3 (L4876) | Mutabakat toleranslarını ve 60G korelasyon prosedürünü detaylandır | Operasyonel netlik |
| 6 | EK-E.2.5.3 | `SECVerifier` modülü `SPECIFIED_NOT_IMPLEMENTED` → `SPECIFIED_WITH_DESIGN` | Prosedür tanımlandı |

### 7.13. Gerçek Test Gerektiren Hususlar

- SEC EDGAR API entegrasyonu (rate limit, CIK eşleşme).
- Broker API ekstre entegrasyonu (GOOGL/DDOG/SKHY/META).
- 60G korelasyon hesabı gerçek PIT OHLCV ile.
- ADS/EPS doğrulama prosedürü SKHY için.

### 7.14. Karar Statüsü

**`EXTERNAL_DATA_REQUIRED`** — Prosedür ve politikalar tanımlandı; gerçek SEC EDGAR ve broker verisi olmadan nihai mutabakat yapılamaz. Proje Sahibi + Veri/Araştırma Ekibi + SEC/Broker verisi onayı gereklidir.

---

## 8. AK-07 — Data Sanity Guard ve Günlük Fiyat Sıçraması

### 8.1. Mevcut Durum (REV-D)

Bölüm 80A.4 (L5430–5438) Data Sanity Guard'ı tanımlar:

- Eksik bar, bölünme/temettü düzeltme hatası (corporate action glitch) veya 24 saatten eski temel veri tespit edilirse:
  - Pozisyon `HOLD`'a alınır; `SAT_DATA_WARNING` üretilir.
  - Hard Stop kesicileri bile devre dışı bırakılır (zorla satış yapılmaz).
  - Audit'e `DATA_SANITY_GUARD_ACTIVATED` yazılır.
  - Veri düzeldiğinde normal akışa dönülür.

EK-F `data_sanity_guard` (L6808–6811):
```yaml
data_sanity_guard:
  STALE_DATA_THRESHOLD_HOURS: 24
  MISSING_BAR_TOLERANCE: 0
  CORPORATE_ACTION_GLITCH_DETECTED: "HOLD"
```

EK-G.3'e `available_at > now` ve `bool` PIT koruması eklenmiş (REV-C yaması). **Ancak günlük fiyat sıçrama (`|r_1d|` veya `Nσ`) için sayısal eşik EK-F'te yoktur.** AK-07 bu eşiği tanımlamayı bekler.

### 8.2. Sorunun Önemi

Veri sağlayıcı hatası (örneğin split düzeltmesi yapılmamış fiyat serisi) günlük %50+ sıçrama gösterebilir. Bu, gerçek bir fiyat hareketi değil veri hatasıdır. Eğer motor bu sıçramayı gerçek sanırsa:
- `Exit_Risk_Score` anında 92'ye sıçrar → EXIT üretir.
- Hard Stop tetiklenir → zorla satış.
- Ama fiyat gerçekte düşmemiş; veri düzeltilince motor yanlış karar vermiş olur.

Bölüm 74 İlke 3 (çıktı = emir değildir) ve İlke 9 (PIT ihlali) ihlali. Hatalı veriyle zorla satış, piyasada bulunmayan fiyattan satış emri göndermektir.

Öte yandan, gerçek earnings gap (örneğin %20 getiri) meşru bir fiyat hareketidir; bu da %35 eşiğini geçebilir. Earnings gap Bölüm 76.8 ile ayrı protokolle ele alınır (`EARNINGS_GAP_ALARM_PCT: 0.05`, `EARNINGS_GAP_REDUCE_PCT: 0.10`).

### 8.3. Seçenek Karşılaştırması

#### Seçenek A — `MAX_1D_ABS_RETURN_PCT` (0.35) VEYA `MAX_1D_SIGMA_JUMP` (6σ) + Kurumsal Aksiyon Çapraz Kontrolü (Önerilen)

İki eşikli OR kontrolü:

```
r_1d = (close_t - close_{t-1}) / close_{t-1}
sigma_1d = rolling_std(r_1d, 252d)

if |r_1d| > 0.35 OR |r_1d| / sigma_1d > 6.0:
    if corporate_action_scheduled(symbol, t):  # split/dividend takvimi
        → HOLD + SAT_DATA_WARNING (corporate action, glitch değil)
    elif earnings_date(symbol, t):  # earnings gap
        → Bölüm 76.8 protokolü (ayrı değerlendir)
    else:
        → HOLD + SAT_DATA_WARNING (data anomaly suspected)
```

| Kriter | Değerlendirme |
|---|---|
| Veri hatası yakalama | ++ %35 veya 6σ sıçrama |
| Gerçek earnings gap koruma | + 76.8 ayrı protokol |
| Split/dividend ayrımı | + Kurumsal aksiyon takvimi |
| Volatiliteye duyarlılık | + 6σ rolling adapte |
| Çift eşik | + Hem mutlak hem göreceli |
| Kurumsal aksiyon verisi gerekir | + External veri (Dış araştırma: StockAnalysis, Zacks) |

#### Seçenek B — Sadece `corporate_action_unadjusted` Bayrağına Güven

Veri sağlayıcının `corporate_action_unadjusted` bayrağına güven; ek eşik yok.

| Kriter | Değerlendirme |
|---|---|
| Veri hatası yakalama | − Sağlayıcı hatasında yetersiz |
| Gerçek earnings gap | − Yakalanmaz |
| Split/dividend | + Bayrak varsa |
| Volatilite | − Duyarsız |
| Dış veri | − Sağlayıcıya bağımlı |

### 8.4. Eşik Gerekçesi

**%35 (mutlak):** ABD borsasında günlük %35+ sıçrama nadirdir (fiyat history'sinde < %1 olay). Gerçek earnings gap bile genelde %20–30 arası. %35+ genellikle split düzeltmesi yapılmamış veya veri glitch.

**6σ (göreceli):** Düşük volatilite hisselerde %10 sıçrama 6σ olabilir (örn. utility hissesi 252g std %1.5 → %10 = 6.7σ). Yüksek volatilitede %35 sıçrama 3σ olabilir (örn. biotech std %10 → %35 = 3.5σ). 6σ hisse bazında adapte olur.

**OR (VEYA):** İki eşikten biri bile aşılırsa kontrol tetiklenir. Çünkü:
- %35 mutlak: düşük volatilite hissesinde 6σ'dan küçük olabilir ama yine de anomali.
- 6σ göreceli: yüksek volatilite hissesinde %35'ten küçük olabilir ama yine de anomali.

### 8.5. Kurumsal Aksiyon Doğrulama Yöntemi

Dış araştırma (StockAnalysis.com, BusinessQuant, Zacks Data) ile ABD borsasında kurumsal aksiyon takvimleri mevcuttur. Prosedür:

1. **Split takvimi:** `corporate_actions` tablosu (veri sağlayıcı veya SEC EDGAR) — ex-date, ratio (örn. 2:1).
2. **Temettü takvimi:** ex-date, amount.
3. **Çapraz kontrol:** Sıçrama tarihinde kurumsal aksiyon var mı?
   - Split var ve fiyat -%50 → split düzeltmesi yapılmamış (glitch).
   - Split var ve fiyat +%0 → düzeltme yapılmış (normal).
   - Temettü var ve fiyat -temettü_oranı → normal temettü düşüşü.
4. **Fiyat serisi kontrolü:** Adjusted close vs raw close farkı split/düzeltme göstergesi.

### 8.6. Earnings Gap İstisnası

Bölüm 76.8 (L3721–3731) earnings gap protokolü:

- `EARNINGS_BLACKOUT_DAYS: 5` (bilanço öncesi yeni alım yasağı)
- `EARNINGS_POST_COOLDOWN_MIN: 30` (dk, bilanço sonrası açılış)
- `EARNINGS_GAP_ALARM_PCT: 0.05` (>%5 → %50 küçült)
- `EARNINGS_GAP_REDUCE_PCT: 0.10` (>%10 → kapat)
- Core istisnası: muaf

**Earnings gap AK-07'den hariçtir.** Sıçrama tarihinde earnings varsa, Bölüm 76.8 protokolü uygulanır (küçült veya kapat). Data Sanity Guard devreye girmez.

### 8.7. HOLD + SAT_DATA_WARNING Koşulları

```
Data Sanity Guard Aktivasyon Koşulları (HERHANGİ BİRİ):

1. Eksik bar: expected_bars - actual_bars > MISSING_BAR_TOLERANCE (0)
2. NaN/Inf: close, high, low, open, volume NaN/Inf içeriyorsa
3. Pozitif fiyat değil: close <= 0 veya high < low veya open/close [low, high] dışında
4. available_at > now: veri gelecekten geliyorsa (PIT ihlali)
5. quality_status != VALID: DELAYED/STALE/MISSING/CONFLICT/INVALID/UNVERIFIED
6. Stale: now - available_at > STALE_DATA_THRESHOLD_HOURS (24)
7. Günlük sıçrama (YENİ - AK-07):
   (|r_1d| > MAX_1D_ABS_RETURN_PCT OR |r_1d|/sigma_1d > MAX_1D_SIGMA_JUMP)
   AND NOT corporate_action_scheduled(symbol, t)
   AND NOT earnings_date(symbol, t)

Aktivasyon sonrası:
- Pozisyon HOLD'a alınır
- SAT_DATA_WARNING üretilir
- Hard Stop devre dışı (zorla satış YASAK)
- Audit_trail'e DATA_SANITY_GUARD_ACTIVATED + reason yazılır
- Veri düzelince normal akışa dönülür
```

### 8.8. Eksik, Bozuk veya Şüpheli Veride Motor Davranışı

| Veri Durumu | Motor Davranışı | Audit |
|---|---|---|
| Eksik bar | HOLD + SAT_DATA_WARNING | `MISSING_BAR` |
| NaN/Inf | HOLD + SAT_DATA_WARNING | `INVALID_PRICE` |
| `close <= 0` | HOLD + SAT_DATA_WARNING | `INVALID_PRICE` |
| `available_at > now` | HOLD + SAT_DATA_WARNING | `PIT_VIOLATION` |
| `quality_status != VALID` | HOLD + SAT_DATA_WARNING | `QUALITY_{state}` |
| Stale (>24h) | HOLD + SAT_DATA_WARNING | `STALE_DATA` |
| `|r_1d| > %35` (kurumsal aksiyon yok) | HOLD + SAT_DATA_WARNING | `PRICE_JUMP_ABS` |
| `|r_1d| > 6σ` (kurumsal aksiyon yok) | HOLD + SAT_DATA_WARNING | `PRICE_JUMP_SIGMA` |
| Split glitch (adjust edilmemiş) | HOLD + SAT_DATA_WARNING | `CORPORATE_ACTION_GLITCH` |
| Earnings gap (76.8) | 76.8 protokolü (küçült/kapat) | `EARNINGS_GAP` |
| Kurumsal aksiyon (normal) | Normal işlem | `CORPORATE_ACTION_NORMAL` |

### 8.9. Nihai Öneri

**Seçenek A:** `MAX_1D_ABS_RETURN_PCT: 0.35` VEYA `MAX_1D_SIGMA_JUMP: 6.0` OR kontrolü + kurumsal aksiyon takvimi çapraz kontrolü + earnings gap 76.8 istisnası. `HOLD + SAT_DATA_WARNING` ve hard stop devre dışı.

### 8.10. REV-D Uyumluluğu

- **80A.4:** ++ Korunur ve güçlendirilir (sayısal eşik eklenir).
- **76.8:** ++ Earnings gap ayrı protokol olarak korunur.
- **76.9 PIT:** ++ `available_at > now` ve `bool` koruması devam.
- **EK-F `data_sanity_guard`:** ++ Yeni parametreler eklenir.
- **Güvenlik kilitleri:** Etkilenmez.

### 8.11. Gerekli REV-D Değişiklikleri

| # | Bölüm | Değişiklik | Gerekçe |
|---|---|---|---|
| 1 | EK-F `data_sanity_guard` (L6808–6811) | `MAX_1D_ABS_RETURN_PCT: 0.35`, `MAX_1D_SIGMA_JUMP: 6.0`, `SIGMA_LOOKBACK_DAYS: 252`, `CORPORATE_ACTION_CHECK_REQUIRED: true` ekle | Sayısal eşikler |
| 2 | 80A.4 (L5432) | `OWNER_DECISION_REQUIRED (AK-07)` etiketini kaldır; eşik tanımlandı | AK-07 sonuçlandı |
| 3 | 80A.4 | Kurumsal aksiyon ve earnings gap istisna prosedürünü detaylandır | Operasyonel netlik |
| 4 | EK-G.3 | Data Sanity Guard kontrol fonksiyonu `check_data_sanity(md, pos)` ekle; %35/6σ OR | Uygulama |
| 5 | EK-F `data_quality` | `corporate_actions_source: "SEC_EDGAR_OR_PROVIDER"` ekle | Veri kaynağı |
| 6 | EK-E.2.5.3 | `CorporateActionVerifier` modülü `SPECIFIED_NOT_IMPLEMENTED` → `SPECIFIED_WITH_DESIGN` | Prosedür tanımlandı |

### 8.12. Gerçek Test Gerektiren Hususlar

- `%35` ve `6σ` eşikleri gerçek PIT veriyle kalibre edilmeli (252g rolling std).
- Kurumsal aksiyon takvimi veri sağlayıcıdan/SEC EDGAR'dan çekilmeli.
- Earnings gap tarihleri (Zacks/Refinitiv) doğrulanmalı.
- Split glitch senaryoları (örn. 2:1 split düzeltmesi yapılmamış) test edilmeli.

### 8.13. Karar Statüsü

**`RECOMMENDED` + `RUNTIME_VALIDATION_REQUIRED`** — Eşik ve prosedür teknik olarak önerilebilir; gerçek veriyle kalibrasyon ve kurumsal aksiyon takvimi entegrasyonu gereklidir. Sistem Mimarı + Veri Mühendisi + Risk Komitesi.

---

## 9. Yedi Konunun Etkileşim ve Bağımlılıkları

### 9.1. Bağımlılık Haritası

```
AK-01 (Canlı Yetkilendirme)
  ├─ bağlı → AK-02 (PaperTradingGate kalitesi LIVE_UNLOCK için gerekli)
  ├─ bağlı → AK-07 (Data Sanity veri güveni olmadan canlı açılmaz)
  └─ bağımsız → AK-03, AK-04, AK-05, AK-06

AK-02 (Kalite Formülü)
  ├─ bağlı → AK-05 (audit_trail 34 alan; kalite için PIT veri tamlığı)
  ├─ bağlı → AK-07 (data_completeness bileşeni Data Sanity'e bağlı)
  └─ bağlı → AK-01 (LIVE_UNLOCK için avg_quality ≥ 0.70)

AK-03 (Crowding)
  ├─ bağımsız (Faz-1'de S_Volume/Inst kapalı)
  ├─ bağlı → AK-05 (magic number'lar EK-F'e; crowding_contribution_multiplier parametre)
  └─ bağımlı → AK-09 (Faz-2 ablation ile kalibre)

AK-04 (TRIM_25 Cooldown)
  ├─ bağlı → AK-05 (histerezis ±3; cooldown + histerezis whipsaw önler)
  ├─ bağımsız (1 NYSE iş günü, kanonik)
  └─ bağımlı → walk-forward test

AK-05 (Şema + Histerezis + PYRAMID)
  ├─ bağlı → AK-02 (audit 34 alan; kalite için)
  ├─ bağlı → AK-03 (magic number'lar)
  ├─ bağlı → AK-04 (histerezis alanı)
  ├─ bağlı → AK-07 (data_sanity audit alanı)
  └→ temel: tüm diğer AK'lar şemaya bağlı

AK-06 (Evren + SEC)
  ├─ bağımsız (evren filtresi)
  ├─ bağlı → AK-07 (kurumsal aksiyon verisi SEC'ten)
  └→ harici veri bağımlılığı

AK-07 (Data Sanity)
  ├─ bağlı → AK-06 (kurumsal aksiyon takvimi SEC/veri sağlayıcı)
  ├→ AK-02 (data_completeness)
  ├→ AK-01 (canlı açılışta veri güveni)
  └→ AK-05 (audit)
```

### 9.2. Kritik Bağımlılıklar

1. **AK-05 → tüm diğerleri:** Şema sözleşmesi, histerezis alanı ve audit 34 alan diğer tüm kararların uygulanabilirlik temelidir. AK-05 çözülmeden AK-02 (kalite ölçümü), AK-04 (histerezis) ve AK-07 (data sanity audit) tam uygulanamaz.

2. **AK-01 → AK-02:** Canlı işlem açılışı PaperTradingGate'in `LIVE_EXECUTION_UNLOCK_READY` sinyaline bağlı; bu sinyal `avg_quality ≥ 0.70`'i gerektirir; bu da AK-02 kalite formülüne bağlıdır.

3. **AK-07 → AK-06:** Data Sanity Guard'ın kurumsal aksiyon çapraz kontrolü, SEC EDGAR ve veri sağlayıcı kurumsal aksiyon verisine bağlıdır; AK-06 bu veri entegrasyonunu tanımlar.

4. **AK-03 → AK-09 (Faz-2):** Crowding katsayısı kalibrasyonu walk-forward ablation gerektirir; bu AK-09 kapsamında (uygulama fazı).

### 9.3. Çözüm Sırası Önerisi

1. **AK-05** (şema) — temel; önce çözülür.
2. **AK-03** (crowding) — AK-05 magic number taşımaya bağlı.
3. **AK-04** (cooldown) — bağımsız, hızlı karar.
4. **AK-07** (data sanity) — AK-05 audit + AK-06 veri.
5. **AK-02** (kalite) — AK-05 audit + AK-07 data_completeness.
6. **AK-06** (evren/SEC) — harici veri; prosedür tanımlı, doğrulama bekler.
7. **AK-01** (canlı yetki) — tüm diğerleri çözülünce; en son kapı.

---

## 10. REV-D'de Değiştirilmesi Gereken Bölüm ve Parametrelerin Toplu Listesi

### 10.1. Bölüm Değişiklikleri

| # | Bölüm | AK | Değişiklik Özeti |
|---|---|---|---|
| 1 | 76.11.0 (L3802) | AK-01 | "HMAC veya Ed25519" → "Ed25519 multi-sig (2/3 quorum) + TTL + nonce" |
| 2 | 76.11.0 (L3808) | AK-03 | Geriye dönük uyumluluk kuralına "asim. kapalıyken crowding katkısı 0" ekle |
| 3 | 76.11.2 (L3880) | AK-05 | ±3 histerezis `last_exit_risk_score` ile uygulanır |
| 4 | 76.11.4 (L3928) | AK-04 | `OWNER_DECISION_REQUIRED` kaldır; 1 NYSE iş günü kanonik |
| 5 | 76.12 (L4050) | AK-01 | "RBAC/imzalı onay" → "Ed25519 multi-sig AuthorizationService" |
| 6 | 77 Adım 13 (L4114) | AK-05 | `PYRAMID_CANDIDATE` `ENABLE_PYRAMIDING: false` ile netleştir |
| 7 | 77A Adım 9 (L4174) | AK-05 | `last_exit_risk_score` alanı eklendi; histerezis uygulanır |
| 8 | 78A.8 (L4617) | AK-03 | "geçici 10.0" → "asim. aktifken EK-F parametresi; kapalıyken 0" |
| 9 | 79.2 (L4821) | AK-05 | Effective_RR_Net açık pozisyonda telemetri; giriş anı karar |
| 10 | 79.3 (L4876) | AK-06 | Mutabakat toleransları ve 60G korelasyon prosedürü |
| 11 | 80A.1 (L5334–5368) | AK-05 | `last_exit_risk_score`, `active_score_band` ekle (35 alan) |
| 12 | 80A.4 (L5432) | AK-07 | `OWNER_DECISION_REQUIRED` kaldır; %35/6σ eşik tanımlandı |
| 13 | 80A.4 | AK-07 | Kurumsal aksiyon + earnings gap istisna prosedürü |
| 14 | 85.1 (L6001) | AK-02 | Rolling 100 pencere + kalıcı SQLite/PG |
| 15 | 85.1 (L6002) | AK-02 | 4 bileşenli gerçekleşme tabanlı kalite formülü |
| 16 | 85.1 (L6006) | AK-01 | Hibrit mimari (statik + Ed25519 AuthorizationService) |
| 17 | 76.7.1 (L3718) | AK-06 | `OWNER_DECISION_REQUIRED` → `EXTERNAL_DATA_REQUIRED` (prosedür tanımlı) |

### 10.2. EK-F Parametre Değişiklikleri

| # | Blok | Parametre | Değer | AK |
|---|---|---|---|---|
| 1 | `feature_flags` | `ENABLE_PYRAMIDING` | `false` | AK-05 |
| 2 | `sat.scoring_weights` | `crowding_contribution_multiplier` | `10.0` (asim. aktifken) | AK-03 |
| 3 | `sat.scoring` | `exit_risk_penalty_formula` | `"100.0 - exit_risk * 0.5"` | AK-05 |
| 4 | `sat.profit_floor` | `fallthrough_factor` | `0.999` | AK-05 |
| 5 | `sat.target_price` | `default_mult` | `1.15` | AK-05 |
| 6 | `sat.liquidity` | `min_adv_ratio` | `0.015` | AK-05 |
| 7 | `sat.universe` | `min_market_cap_usd` | `50000000` | AK-05 |
| 8 | `sat.data_sanity_guard` | `MAX_1D_ABS_RETURN_PCT` | `0.35` | AK-07 |
| 9 | `sat.data_sanity_guard` | `MAX_1D_SIGMA_JUMP` | `6.0` | AK-07 |
| 10 | `sat.data_sanity_guard` | `SIGMA_LOOKBACK_DAYS` | `252` | AK-07 |
| 11 | `sat.data_sanity_guard` | `CORPORATE_ACTION_CHECK_REQUIRED` | `true` | AK-07 |
| 12 | `rollout_gates` | `PAPER_FINALIZED_MIN` | `50` | AK-02 |
| 13 | `paper_trading` (yeni) | `quality_formula` | `"realization_based"` | AK-02 |
| 14 | `paper_trading` | `pcr_lookback_days` | `20` | AK-02 |
| 15 | `paper_trading` | `whipsaw_check_days` | `5` | AK-02 |
| 16 | `paper_trading` | `rr_realization_window` | `20` | AK-02 |
| 17 | `universe` | `SEC_VERIFICATION_REQUIRED` | `true` | AK-06 |
| 18 | `universe` | `SEC_FILING_TYPES` | `["10-K","10-Q","8-K","20-F","F-1","6-K"]` | AK-06 |
| 19 | `universe` | `RECONCILIATION_TOLERANCE_PCT` | `0.005` | AK-06 |
| 20 | `universe` | `RECONCILIATION_TOLERANCE_QTY` | `0` | AK-06 |
| 21 | `authorization` (yeni) | `quorum_required` | `2` | AK-01 |
| 22 | `authorization` | `committee_members` | `[pubkey1, pubkey2, pubkey3]` | AK-01 |
| 23 | `authorization` | `ttl_hours` | `4` | AK-01 |
| 24 | `authorization` | `nonce_store` | `"postgresql"` | AK-01 |
| 25 | `authorization` | `key_rotation_days` | `365` | AK-01 |

### 10.3. EK-G Prototip Değişiklikleri

| # | Modül | Değişiklik | AK |
|---|---|---|---|
| 1 | EK-G.2 `PositionState` | 24→35 kolon; `last_exit_risk_score`, `active_score_band` | AK-05 |
| 2 | EK-G.3 `SatDecision` | 23→30 alan; histerezis `if` bloğu; magic number'lar `cfg` okuma | AK-03/05 |
| 3 | EK-G.3 `compute_volume_inst_score` | `if asym_active:` koruması; `crowding_contribution_multiplier` parametre | AK-03 |
| 4 | EK-G.3 `check_data_sanity()` | %35/6σ OR + kurumsal aksiyon kontrolü | AK-07 |
| 5 | EK-G.4b `PaperTradingGate` | Bellek içi → kalıcı `PaperSignalStore` | AK-02 |
| 6 | EK-G.4c `quality` formülü | `1-score/200` → `compute_realization_quality()` | AK-02 |
| 7 | EK-G.4c `PYRAMID_CANDIDATE` | `if ENABLE_PYRAMIDING:` koruması | AK-05 |
| 8 | EK-G.4c audit | 5→34 alan | AK-05 |
| 9 | EK-G.5 `test_asymmetric_tpsl_disabled` | `19.52` referans korunur; test geçer | AK-03 |
| 10 | EK-G (yeni EK-G.6) | `arfez/core/authorization.py` prototip referansı | AK-01 |

### 10.4. EK-E.2.5.3 Statü Değişiklikleri

| # | Modül | Eski Statü | Yeni Statü | AK |
|---|---|---|---|---|
| 1 | `AuthorizationService` | `SPECIFIED_NOT_IMPLEMENTED` | `SPECIFIED_WITH_DESIGN` | AK-01 |
| 2 | `PaperSignalStore` | `SPECIFIED_NOT_IMPLEMENTED` | `SPECIFIED_WITH_DESIGN` | AK-02 |
| 3 | `SECVerifier` | `SPECIFIED_NOT_IMPLEMENTED` | `SPECIFIED_WITH_DESIGN` | AK-06 |
| 4 | `CorporateActionVerifier` | `SPECIFIED_NOT_IMPLEMENTED` | `SPECIFIED_WITH_DESIGN` | AK-07 |

---

## 11. Gerçek Uygulama/Test Gerektiren Maddeler

Bu rapor tasarım kararlarını olgunlaştırır; aşağıdaki maddeler gerçek uygulama, altyapı veya veri olmadan doğrulanamaz. Bunlar AK-08–AK-10 (uygulama fazı) kapsamındadır.

### 11.1. Altyapı ve Kod (AK-08 kapsamı)

| # | Madde | Gerekçe | AK |
|---|---|---|---|
| 1 | `arfez/core/authorization.py` gerçek modül | Ed25519 multi-sig, TTL, nonce DB | AK-01 |
| 2 | `arfez/core/paper_signal_store.py` kalıcı SQLite/PG | Rolling 100 pencere, finalized tracking | AK-02 |
| 3 | `schemas/position_state.py`, `schemas/sat_decision.py`, `schemas/audit_trail.py` | Tek kanonik şema sözleşmesi | AK-05 |
| 4 | `arfez/core/sec_verifier.py` SEC EDGAR entegrasyonu | Ticker→CIK, filing tipi doğrulama | AK-06 |
| 5 | `arfez/core/corporate_action_verifier.py` | Split/dividend takvimi çapraz kontrol | AK-07 |
| 6 | v7 güvenlik yamaları: `CashLedger.resolve_shortfall`, `FillProcessor`, atomik transaction | v7 açıkları | AK-01/08 |
| 7 | `audit_trail.py` append-only hash-zincirli | 34 alan tam sözleşme | AK-05 |

### 11.2. Test ve CI (AK-09 kapsamı)

| # | Test | Gerekçe | AK |
|---|---|---|---|
| 1 | `test_ed25519_quorum_2of3` | 2/3 imza doğrulama | AK-01 |
| 2 | `test_nonce_replay_protection` | Tek kullanımlık nonce | AK-01 |
| 3 | `test_ttl_expiry` | 4 saat TTL | AK-01 |
| 4 | `test_realization_quality_4comp` | PCR + whipsaw + rr + data_completeness | AK-02 |
| 5 | `test_paper_signal_store_rolling_100` | Kalıcı rolling pencere | AK-02 |
| 6 | `test_crowding_asym_disabled_zero` | Asim. kapalıyken crowding katkısı 0 | AK-03 |
| 7 | `test_trim25_cooldown_1d` | 1 NYSE iş günü | AK-04 |
| 8 | `test_hysteresis_plusminus3` | ±3 puan bandı | AK-05 |
| 9 | `test_pyramiding_disabled_buy_candidate` | `ENABLE_PYRAMIDING: false` | AK-05 |
| 10 | `test_audit_trail_34_fields` | Tam audit sözleşme | AK-05 |
| 11 | `test_sec_cik_lookup` | Ticker→CIK EDGAR | AK-06 |
| 12 | `test_data_sanity_35pct_6sigma` | %35/6σ OR | AK-07 |
| 13 | `test_corporate_action_split_glitch` | Split düzeltme hatası | AK-07 |
| 14 | `test_earnings_gap_76_8_isolation` | Earnings gap 76.8 ayrı | AK-07 |
| 15 | 81A 4'lü walk-forward ablation | Faz-2 açılış | AK-03/09 |
| 16 | PostgreSQL `OutboxWorker` `SKIP LOCKED` | Eşzamanlı DB | AK-01/09 |

### 11.3. Gerçek Veri (AK-06/10 kapsamı)

| # | Veri | Kaynak | AK |
|---|---|---|---|
| 1 | SEC EDGAR CIK map + filing tipler | SEC.gov | AK-06 |
| 2 | GOOGL/DDOG/SKHY/META 8-K/10-K/10-Q/20-F | SEC EDGAR | AK-06 |
| 3 | SKHY ADS/EPS doğrulama (F-1/20-F) | SEC EDGAR | AK-06 |
| 4 | 4 hisseli portföy broker ekstresi | Broker API | AK-06 |
| 5 | 60G korelasyon PIT OHLCV | Veri sağlayıcı | AK-06 |
| 6 | Kurumsal aksiyon takvimi (splits/dividends) | SEC/StockAnalysis/Zacks | AK-07 |
| 7 | Earnings gap tarihleri | Zacks/Refinitiv | AK-07 |
| 8 | 252g rolling volatilite PIT OHLCV | Veri sağlayıcı | AK-07 |

---

## 12. Nihai Karar Tablosu

### 12.1. AK-01–AK-07 Nihai Karar Özeti

| AK | Konu | Nihai Öneri | Statü | Karar Mercii | Etkilenen REV-D Bölümleri |
|---|---|---|---|---|---|
| **AK-01** | Canlı işlem yetkilendirme | Hibrit: Statik YAML kilit + Ed25519 multi-sig (2/3 quorum, TTL 4h, nonce) AuthorizationService; v7 `len(signature)>=16` kaldırılır | **`OWNER_APPROVAL_REQUIRED`** | Proje Sahibi + Risk Komitesi + Güvenlik Sorumlusu | 76.11.0, 76.12, 85.1, EK-F (yeni `authorization`), EK-G.6, EK-E.2.5.3 |
| **AK-02** | Kalite formülü | Gerçekleşme tabanlı 4 bileşenli: `0.40*PCR + 0.25*whipsaw_free + 0.20*rr_realization + 0.15*data_completeness`; kalıcı SQLite/PG rolling 100 pencere; `PAPER_FINALIZED_MIN: 50` | **`RECOMMENDED` + `RUNTIME_VALIDATION_REQUIRED`** | Risk Komitesi (eşik) + Mühendislik (uygulama) | 85.1, EK-F (yeni `paper_trading`), EK-G.4b/4c, EK-E.2.5.3 |
| **AK-03** | Crowding katsayısı | Asim. kapalıyken katkı 0; aktifken `crowding_contribution_multiplier` (varsayılan 10.0, ablation ile kalibre) | **`RECOMMENDED`** | Proje Sahibi + Sistem Mimarı | 76.11.0, 78A.8, EK-F `scoring_weights`, EK-G.3, EK-G.5 |
| **AK-04** | TRIM_25 cooldown | 1 NYSE iş günü (kanonik EK-F ile %100 uyumlu; whipsaw histerezis + trim_level + Score bandı ile) | **`RECOMMENDED`** | Proje Sahibi (ürün onayı) | 76.11.4, 80A.3, 85.1, EK-F `cooldown_days` |
| **AK-05** | Şema + histerezis + PYRAMID | Tek `schemas/` sözleşmesi: PositionState 35 alan (+`last_exit_risk_score`, +`active_score_band`), SatDecision 30 alan, audit 34 alan; `ENABLE_PYRAMIDING: false`; magic number'lar EK-F'e; Effective_RR_Net telemetri/karar ayrımı | **`RECOMMENDED` + `RUNTIME_VALIDATION_REQUIRED`** | Sistem Mimarı + Proje Sahibi | 77 Adım 13, 77A Adım 9, 79.2, 80A.1, EK-F, EK-G.2/3/4c, EK-E.2.5.3 |
| **AK-06** | Evren + SEC verisi | `$5` altı ve doğrulanmamış ticker'lar dışlanır; SEC 8-K/20-F/10-Q doğrulama prosedürü; broker ekstresiyle portföy mutabakatı; 60G korelasyon | **`EXTERNAL_DATA_REQUIRED`** | Proje Sahibi + Veri/Araştırma Ekibi + SEC/Broker verisi | 76.7.1, 79.3, EK-F `universe`/`data_quality`, EK-E.2.5.3 |
| **AK-07** | Data sanity guard | `|r_1d| > 0.35` VEYA `|r_1d|/sigma_1d > 6.0` OR + kurumsal aksiyon takvimi çapraz kontrolü + earnings gap 76.8 istisnası; HOLD + SAT_DATA_WARNING | **`RECOMMENDED` + `RUNTIME_VALIDATION_REQUIRED`** | Sistem Mimarı + Veri Mühendisi + Risk Komitesi | 80A.4, EK-F `data_sanity_guard`, EK-G.3, EK-E.2.5.3 |

### 12.2. Statü Dağılımı

| Statü | Sayı | AK'lar |
|---|---|---|
| `RECOMMENDED` (saf) | 2 | AK-03, AK-04 |
| `RECOMMENDED` + `RUNTIME_VALIDATION_REQUIRED` | 3 | AK-02, AK-05, AK-07 |
| `OWNER_APPROVAL_REQUIRED` | 1 | AK-01 |
| `EXTERNAL_DATA_REQUIRED` | 1 | AK-06 |

### 12.3. Güvenlik Kilitleri Korunumu

| Kilit | Rapor Öncesi | Rapor Sonrası | Değişiklik |
|---|---|---|---|
| `LIVE_EXECUTION_ALLOWED` | `false` | `false` | Korundu |
| `AUTO_EXECUTE_DEFAULT` | `false` | `false` | Korundu |
| `PHASE_1_CORE_ONLY` | `true` | `true` | Korundu |
| `ENABLE_ASYMMETRIC_TPSL` | `false` | `false` | Korundu |
| `ENABLE_CAPITAL_ROTATION` | `false` | `false` | Korundu |
| `ENABLE_S_VOLUME_INST` | `false` | `false` | Korundu |
| `ENABLE_S_VALUATION` | `false` | `false` | Korundu |
| `ENABLE_PYRAMIDING` | (tanımsız) | `false` (yeni, AK-05) | Eklendi (kapalı) |

### 12.4. Sistem Hazırlık Statüsü (Rapor Sonrası)

**`SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED / CANLI İŞLEME HAZIR DEĞİL`** — korunur.

Bu rapor AK-01–AK-07 tasarım kararlarını olgunlaştırmıştır; gerçek Python deposu (`arfez/`), CI `pytest`, PostgreSQL, walk-forward backtest ve canlı SEC/broker verisi doğrulaması (AK-08–AK-10 kapsamında) tamamlanmadan Faz-2/Faz-3 kapıları açılamaz. Güvenlik kilitleri mutlak statik kilitli kalır; hiçbir runtime çağrı, LLM metni veya sohbet talimatı canlı emir açamaz.

### 12.5. Sonraki Adımlar

1. Proje Sahibi ve Risk Komitesi bu raporu inceleyip `OWNER_APPROVAL_REQUIRED` (AK-01) ve `EXTERNAL_DATA_REQUIRED` (AK-06) kararlarını sonuçlandırmalıdır.
2. `RECOMMENDED` statüsündeki kararlar (AK-03, AK-04) doğrudan REV-D'ye işlenebilir.
3. `RUNTIME_VALIDATION_REQUIRED` statüsündeki kararlar (AK-02, AK-05, AK-07) gerçek depo ve test altyapısı kurulduktan sonra (AK-08/09) doğrulanmalıdır.
4. Tüm değişiklikler REV-D ana şartnamesine `v6.2.1-REV-E` veya patch olarak işlenmelidir.
5. AK-08 (gerçek Python deposu + v7 yamaları), AK-09 (CI + PostgreSQL + walk-forward) ve AK-10 (A0–A7 görev belgeleri senkronizasyonu) uygulama fazasında ele alınmalıdır.

---

*Rapor Sonu — ARFEZ AI v6.2.1-REV-D AK-01–AK-07 Nihai Tasarım Kararları, 2026-12-08*
