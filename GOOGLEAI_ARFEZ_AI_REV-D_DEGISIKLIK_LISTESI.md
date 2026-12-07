# ARFEZ AI v6.2.1-REV-D — NİHAİ DEĞİŞİKLİK LİSTESİ (TESLİMAT 2)

**Tarih:** 2026-12-07  
**Baz Dosya:** `ARFEZ_AI_FINAL_v6.2.1_FINAL.md` (`v6.2.1-REV-B`, 8.770 satır, 606.075 bayt)  
**Birleştirilen Çalışmalar:** `GOOGLEAI` REV-C (`REV-C-01..13`, 8.877 satır) + `Z.AI` REV-C (`RC-01..30`, 8.950 satır) + `REV-D` ek denetim (`REV-D-EX01..EX06`)  
**Nihai Çıktı:** `ARFEZ_AI_MASTER_SPEC_v6.2.1_REV-D.md` (`v6.2.1-REV-D`, **8,924 satır**, **601,651 karakter**, **637,689 bayt**, UTF-8)

---

## 1. SINIFLANDIRMA ÖZETİ

İki REV-C çalışmasında aynı konuyu farklı kimliklerle ele alan değişiklikler eşleştirilip tekilleştirilmiştir (`REV-D-01..REV-D-20`, toplam **20 benzersiz konu**); bunun yanında denetlenebilirlik için tüm **49 kaynak önerisi** (`13 Google + 30 Z.AI + 6 REV-D Ek`) ayrı ayrı sınıflandırılmıştır:

| Görünüm | `KABUL` | `KISMEN KABUL` | `RED` | `KARAR GEREKLİ` | Toplam |
|---|---|---|---|---|---|
| **Tekilleştirilmiş Kanonik REV-D Değişiklikleri (`REV-D-01..20`)** | **12** | **5** | **1** | **2** | **20** |
| **Kaynak Öneri Dökümü (`Google 13 + Z.AI 30 + REV-D Ek 6`)** | **36** | **11** | **1** | **1** | **49** |

- **Google `REV-C-01..13` (13 madde):** `10 KABUL` (`01, 02, 03, 04, 05, 08, 09, 10, 11, 13`), `3 KISMEN KABUL` (`06, 07, 12`), `0 RED`, `0 KARAR GEREKLİ`.
- **Z.AI `RC-01..30` (30 madde):** `21 KABUL` (`01, 02, 04, 05, 06, 07, 08, 10, 11, 12, 14, 15, 17, 18, 19, 23, 26, 27, 28, 29, 30`), `8 KISMEN KABUL` (`03, 09, 13, 16, 20, 21, 24, 25`), `1 RED` (`RC-22`), `0 KARAR GEREKLİ`.
- **REV-D Ek Tespitleri (`REV-D-EX01..EX06`, 6 madde):** `5 KABUL` (`EX01..EX05`), `1 KARAR GEREKLİ` (`EX06`), `0 RED`, `0 KISMEN KABUL`.

> *(Ayrıca `ARFEZ_v8_0_DENETIM_ENVANTERI.md` §7 madde 9'daki "`%73 → %75`" önerisi `W-2026-11-B` aritmetiğiyle `0.95 - 0.25 = %70` olduğundan her iki REV-C ve REV-D tarafından reddedilmiştir.)*

---

## 2. TEKİLLEŞTİRİLMİŞ KANONİK DEĞİŞİKLİKLER (`REV-D-01`–`REV-D-20`) — 9 KRİTERLİ DOĞRULAMA

### `REV-D-01` (`Google REV-C-01` + `Z.AI RC-27, 28, 29, 30`) — Sürüm Kimliği, Çit Dengesi, Kapsam (`74–87`), `EK-E.5` `N.2`
- **Google Önerisi:** Sürümü `v6.2.1-REV-C` yaptı, `-REV-B-REV-B` çift ekini sildi, kırık satır içi `--- \`\`\`` (`L4816`) ve çift ```` ```yaml ```` (`81 → 80` çit) hatalarını onardı, `74–87` kapsamını hizaladı, `EK-E.5` `N.2 → 87.4` eşledi.
- **Z.AI Önerisi:** KISIM VI, EK-F, EK-G ve EK-H başlıklarını güncelledi; `EK-G` başlığını "Prototip Modülleri" yaptı.
- **Orijinal Şartname Hükmü (`REV-B`):** `v6.2.1-REV-B`, `-REV-B-REV-B`, `Bölüm 74–85/86`, `EK-E.5` `Bölüm N.2`, `81` tek/bozuk kod çiti.
- **Farklılık Noktaları:** Z.AI yalnızca başlık metinlerini değiştirdi; `81` bozuk çit, `EK-F` içi `REV-B` yorumu ve `EK-E.5` `N.2` kalıntısı kaldı.
- **Teknik ve Mantıksal Doğrulama:** `ARFEZ_AI_FINAL_v6.2.1_FINAL.md` gerçekten `Bölüm 74–87` içerir; `Bölüm 87.4` mevcut olup `N.2` yoktur; `80` çit çift sayıda dengelidir.
- **Nihai Karar:** **KABUL** (`v6.2.1-REV-D` olarak birleştirildi).
- **Kararın Gerekçesi:** Çift çit hatası Markdown ayrıştırıcılarını bozuyordu; Google'ın tam tamiri üzerine Z.AI'nin `EK-G` "Gömülü Python Prototip Modülleri" adlandırması korundu.
- **Güncellenen Bölüm ve Ekler:** Kapak, `0.3`, `KISIM I–V` uyarı bantları (`74–87`), `KISIM VI`, `79.2`, `EK-E.1`, `EK-E.5`, `EK-F`, `EK-G`, `EK-H`.

### `REV-D-02` (`Google REV-C-02` + `Z.AI RC-12`) — `80.4` Kill Switch Rejim Parametrelerinin Tekilleştirilmesi
- **Google Önerisi:** `80.4` tablosunda `RESTRICTED/TRIGGERED` satırlarını `RISK_OFF (M=3.5, α=0.55, trim=60)` ve `CRISIS_STRESS (M=4.0, α=0.50, trim=55)` yaptı; ayrıca `EK-G.3` içinde `kill_switch_regime_override` okumasını bağladı.
- **Z.AI Önerisi:** `80.4` tablosuna aynı sayısal değerleri uyguladı.
- **Orijinal Şartname Hükmü (`REV-B`):** `80.4` tablosu v6.2'den kalan `M=1.5, α=0.90/0.95, trim ≥ 50` yazıyordu.
- **Farklılık Noktaları:** Z.AI `EK-G.3` prototipinin `kill_switch_regime_override` hatasını görmedi; Google onu da yamadı.
- **Teknik ve Mantıksal Doğrulama:** `76.11.1` ve `EK-F` kanonik tablosu (`Boğa=sıkı, Kriz=gevşek`) ile %100 uyumludur.
- **Nihai Karar:** **KABUL**.
- **Kararın Gerekçesi:** `M=1.5` flash-crash whipsaw üretiyordu; spec ve prototip kod tam eşitlendi.
- **Güncellenen Bölüm ve Ekler:** `80.4`, `EK-G.3`, `EK-G.5`.

### `REV-D-03` (`Google REV-C-03` + `Z.AI RC-04, 11, 26`) — Kanonik `Effective_RR_Net` & `79.1` Long/Short Yapısal Stop
- **Google Önerisi:** `76.11.7.1`, `79.2`, `81A.2`, `82.3`, `85.1`'i `Target_blended + c_round_trip_usd` kanonik formülüne tekilleştirdi; `79.1` klasik modda `max()` seçti ve Short `Stop_struct_short` kontrolünü mutlak fiyattan mesafe (`D_struct_short > 1.5·D_ATR_short`) bazlı düzeltti.
- **Z.AI Önerisi:** Yalnızca `76.11.7.1`, `79.2` L4763 ve `84.4` madde 12'yi düzeltti.
- **Orijinal Şartname Hükmü (`REV-B`):** `79.2` L4763 `+TP_offset` geri ekliyordu; `82.3` maliyeti unutuyordu; `79.1` `min` vs `max` ve Short `Stop_struct_short < 1.5*Stop_ATR_short` mutlak fiyat hatası taşıyordu.
- **Farklılık Noktaları:** Z.AI `79.1` Short hatasını, klasik mod `max()`'ı ve `82.3`/`81A.2` kalıntılarını atladı.
- **Teknik ve Mantıksal Doğrulama:** `Target_effective = Target_raw - TP_offset` üzerine `+TP_offset` geri eklemek front-run düzeltmesini iptal ediyordu; Short pozisyonda stop fiyatlarının `Entry` üzerinde olması nedeniyle mutlak fiyat çarpımı her zaman yanlış sonuç veriyordu.
- **Nihai Karar:** **KABUL** (Google'ın tam kapsamlı çözümü + `84.4` notu).
- **Kararın Gerekçesi:** Hem matematiksel birim hem yön simetrisi tekilleştirildi.
- **Güncellenen Bölüm ve Ekler:** `76.11.7.1`, `79.1`, `79.2`, `81A.2`, `82.3`, `84.4`, `85.1`, `EK-H`.

### `REV-D-04` (`Google REV-C-04` + `Z.AI RC-21`) — `EK-F` `exit_risk_score` Eşik Çakışması
- **Google Önerisi:** `HOLD_MAX_EXCLUSIVE: 50`, `WATCH_THRESHOLD: 50`, `TRIM_25: 65`, `TRIM_50: 75`, `TRIM_75: 85`, `EXIT: 92`.
- **Z.AI Önerisi:** Aynı sayılarla `HOLD_THRESHOLD: 50` adını önerdi.
- **Orijinal Şartname Hükmü (`REV-B`):** `TRIM_75_THRESHOLD: 92 == EXIT_THRESHOLD: 92` (`[85, 92)` bandı kayboluyordu).
- **Farklılık Noktaları:** Anahtar adı (`HOLD_MAX_EXCLUSIVE` vs `HOLD_THRESHOLD`).
- **Teknik ve Mantıksal Doğrulama:** `78A.7` ve `EK-G.3` ile `Score < 50 -> HOLD`, `[50,65) -> WATCH`, `[65,75) -> TRIM_25`, `[75,85) -> TRIM_50`, `[85,92) -> TRIM_75`, `[92,100] -> EXIT` şeklindedir.
- **Nihai Karar:** **KABUL** (`HOLD_MAX_EXCLUSIVE: 50` tercih edildi).
- **Kararın Gerekçesi:** `HOLD` bir üst eşik (`< 50`) olduğu için `HOLD_MAX_EXCLUSIVE` ismi alt-tetik sınırlarıyla (`>= 50/65/75/85/92`) karışıklığı engeller.
- **Güncellenen Bölüm ve Ekler:** `EK-F` `sat.exit_risk_score:`.

### `REV-D-05` (`Google REV-C-05` + `Z.AI RC-01`) — `76.11.6` Payda Aritmetiği (`0.64 → 0.62`)
- **Google Önerisi:** 3 yerdeki `0.64` paydasını `0.62` (`0.28 + 0.24 + 0.10`) yaptı.
- **Z.AI Önerisi:** Aynı 3 yerde `0.64 → 0.62` yaptı.
- **Orijinal Şartname Hükmü (`REV-B`):** `0.28/0.64`, `0.24/0.64`, `0.10` yazıyordu.
- **Farklılık Noktaları:** Yok; iki çalışma aynı doğru sonuca vardı.
- **Teknik ve Mantıksal Doğrulama:** `0.28 + 0.24 + 0.10 = 0.62`; normalize değerler `0.451613 + 0.387097 + 0.161290 = 1.000000`.
- **Nihai Karar:** **KABUL**.
- **Kararın Gerekçesi:** Kesin aritmetik hata giderildi.
- **Güncellenen Bölüm ve Ekler:** `76.11.6`.

### `REV-D-06` (`Google REV-C-06` + `Z.AI RC-24`) — `LIVE_EXECUTION_ALLOWED` Kilidi ve `PaperTradingGate` Ayrımı
- **Google Önerisi:** `PaperTradingGate.can_unlock_live()` dönüşünü salt-okunur `"LIVE_EXECUTION_UNLOCK_READY"` yaptı; Faz-3 mimari/PKI konusunu açık bıraktı (`AK-01`).
- **Z.AI Önerisi:** `76.11.0`'a 3 koşullu açık kilit kuralını (`Gate` + imzalı Risk Komitesi onayı + config commit) yazdı.
- **Orijinal Şartname Hükmü (`REV-B`):** `LIVE_EXECUTION_ALLOWED = false` statik kilidi ile `PaperTradingGate`'in kilidi açabileceği izlenimi çelişiyordu.
- **Farklılık Noktaları:** Google runtime çağrıyı salt-okunur hale getirdi, Z.AI `76.11.0`'a yönetişim kuralını yazdı.
- **Teknik ve Mantıksal Doğrulama:** İki öneri çelişmez, birbirini tamamlar; ancak Faz-3'ün statik GitOps mu yoksa PKI/TTL/nonce imzalı servis mi olacağı sahip kararı gerektirir (`AK-01`).
- **Nihai Karar:** **KISMEN KABUL** (`OWNER_DECISION_REQUIRED / AK-01`).
- **Kararın Gerekçesi:** Mevcut güvenlik kilidi güçlendirildi; nihai Faz-3 kilit açma mimarisi uydurulmadan açık bırakıldı.
- **Güncellenen Bölüm ve Ekler:** Kapak, `76.11.0`, `85.1`, `EK-E.2.5.3`, `EK-G.4b`.

### `REV-D-07` (`Google REV-C-07` + `Z.AI RC-10, 13`) — `TRIM_25` Cooldown (`1` İş Günü) ve `80A.3` Şartı
- **Google Önerisi:** `80A.2` ve `77A` JSON'u kanonik `EK-F` (`1` iş günü, `2026-12-03`) ile eşledi; `80A.3`'ü `Exit_Risk_Score < EXIT_THRESHOLD (92)` olarak netleştirdi; `1 vs 5` ürün onayını `AK-04` açtı.
- **Z.AI Önerisi:** `1` iş günü (`2026-12-03`) yaptı fakat `80A.3` `Score < 92` şartını güncellemedi.
- **Orijinal Şartname Hükmü (`REV-B`):** `80A.2` & `77A` JSON `5` iş günü (`2026-12-09`) vs `EK-F`/`76.11.4` `1` iş günü; `80A.3` `Score < 92` şartını anmıyordu.
- **Farklılık Noktaları:** `80A.3` muafiyet şartı ve ürün onayının açık konu olarak işaretlenmesi.
- **Teknik ve Mantıksal Doğrulama:** `EK-F` ve `EK-G.5` `1` iş günüdür ve `EXIT (score >= 92)` cooldown'dan muaftır; ancak `ARFEZ_v8_0` §16.5 `1 vs 5` için nihai ürün kararı istemektedir.
- **Nihai Karar:** **KISMEN KABUL** (`OWNER_DECISION_REQUIRED / AK-04`).
- **Kararın Gerekçesi:** Doküman iç tutarlılığı `1` iş günü olarak sağlandı; stratejik onay proje sahibine bırakıldı.
- **Güncellenen Bölüm ve Ekler:** `76.11.4`, `77A` JSON, `80A.2`, `80A.3`, `85.1`.

### `REV-D-08` (`Google REV-C-08` + `Z.AI RC-02, 03, 06, 07, 15`) — Kaldırılmış `R_max %20/%40` & `0.95` Kalıntıları
- **Google Önerisi:** `76.11.2`, `77A Adım 4/7`, `79A.2`, `85.1`'deki eski `R_max %20/%40` kalıntılarını `R_gain (1.0/2.0)` yaptı; `76.11.3` `0.95` kalıntısını `[0.50, 0.65]` (`PROFIT_FLOOR_ALPHA_MIN/MAX`) ile eşledi.
- **Z.AI Önerisi:** `R_max` kalıntılarının çoğunu değiştirdi (`79A.2` hariç) ve `0.95`'in üstünü çizdi fakat `0.65` yazmadı.
- **Orijinal Şartname Hükmü (`REV-B`):** Kaldırıldığı duyurulmuş `R_max %20/%40` ve `0.95` kuralları aktif görünüyordu.
- **Farklılık Noktaları:** Google `79A.2` ve `0.50–0.65` bandını da eksiksiz güncelledi.
- **Teknik ve Mantıksal Doğrulama:** `EK-F` (`1.0`, `2.0` ve `CRISIS_STRESS: 0.50` .. `NORMAL: 0.65`) ile %100 uyumludur.
- **Nihai Karar:** **KABUL**.
- **Kararın Gerekçesi:** Eski ve yeni hükümlerin çakışması tamamen temizlendi.
- **Güncellenen Bölüm ve Ekler:** `76.11.2`, `76.11.3`, `77A Adım 4/7`, `79A.2`, `85.1`.

### `REV-D-09` (`Google REV-C-09` + `Z.AI RC-05`) — `77 Adım 5` `%95/%70` ve `78A.5.3` `GrowthLoss`
- **Google Önerisi:** `77 Adım 5`'te `%93/%73 → %95/%70` + zorunlu faktör önceliği + `78A.5.3` "`GrowthLoss değilse` → `GrowthLoss ise 35.0, aksi halde 0.0`" düzeltmesini yaptı.
- **Z.AI Önerisi:** Yalnız `77 Adım 5`'i düzeltti; `78A.5.3` yazım hatasını kaçırdı.
- **Orijinal Şartname Hükmü (`REV-B`):** `%93 / %73`; "`GrowthLoss değilse 0.0` → 35.0".
- **Farklılık Noktaları:** Google `78A.5.3` mantık tersliğini de bulup düzeltti.
- **Teknik ve Mantıksal Doğrulama:** `W-2026-11-B` zorunlu toplamı `0.95`, Teknik çıkınca `0.95 - 0.25 = 0.70 < 0.80`; `78A.5.3` pseudocode'unda `if growth_loss: score += 35.0` yazmaktadır.
- **Nihai Karar:** **KABUL**.
- **Kararın Gerekçesi:** İki net aritmetik/mantık hatası kanıtlarıyla doğrulandı.
- **Güncellenen Bölüm ve Ekler:** `77 Adım 5`, `78A.5.3`.

### `REV-D-10` (`Google REV-C-10` + `Z.AI RC-08, 09`) — `77A Adım 9` Intraday Collar & `77A` JSON 4 Hata
- **Google Önerisi:** 1. ihlal=`WAIT + 24s cooldown`; JSON `alpha=0.60`, `PF=87.42`, `current_stop_level=91.20` (`max(87.42, 91.20)`), `r_gain=3.9625`, `2026-12-03`.
- **Z.AI Önerisi:** 1. ihlal=`WAIT` ve `alpha=0.60`, `2026-12-03` yaptı fakat `PF=89.80` ve `stop=89.80` hatalarını bıraktı.
- **Orijinal Şartname Hükmü (`REV-B`):** 1. ihlalde `EXIT`; JSON'da `alpha=0.80`, `PF=89.80`, `stop=89.80`.
- **Farklılık Noktaları:** Google JSON örneğindeki gizli 4 sayısal hatanın tamamını yakaladı.
- **Teknik ve Mantıksal Doğrulama:** `68.40 + 0.60 × (100.10 - 68.40) = 87.42`; monotonluk gereği `max(87.42, 91.20) = 91.20`; `r_gain = (100.10 - 68.40) / 8.0 = 3.9625`; `80.5` gereği 1. ihlal=`WAIT`.
- **Nihai Karar:** **KABUL**.
- **Kararın Gerekçesi:** Sayısal hesaplar elle doğrulandı.
- **Güncellenen Bölüm ve Ekler:** `77A Adım 9`, `77A` JSON.

### `REV-D-11` (`Google REV-C-11` + `Z.AI RC-17` + `REV-D-EX01`) — `76.11.5`, `86` Girişi, `86.2`, `86.3` `tc_util + net_ret_adv`
- **Google Önerisi:** `76.11.5` tablosu, `86.2` ve `86.3` akış diyagramını `tc_util + net_ret_adv` ile güncelledi.
- **Z.AI Önerisi:** Yalnızca `86.2` formül notunu güncelledi; `76.11.5` ve `86.3`'ü atladı.
- **Orijinal Şartname Hükmü (`REV-B`):** `76.11.5`, `86` girişi ve `86.3` eski `TC_{i→j}` formülünü gösteriyordu.
- **Farklılık Noktaları:** Google daha kapsamlıydı; REV-D ise `76.11.5` ve `86` giriş cümlelerindeki son `TC_{i→j}` kalıntılarını da temizledi.
- **Teknik ve Mantıksal Doğrulama:** `EK-G.4a` ile çift kapı (`ΔU > tc_util + 0.20` ve `net_ret_adv > hurdle_ret`) tam uyumludur.
- **Nihai Karar:** **KABUL**.
- **Kararın Gerekçesi:** Birim uyumu tüm dokümanda tekilleştirildi.
- **Güncellenen Bölüm ve Ekler:** `76.11.5`, `86` giriş, `86.2`, `86.3`.

### `REV-D-12` (`Google REV-C-12` + `Z.AI RC-14, 18, 19, 20`) — `76.7.1`, `80A.1/6`, `SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED`
- **Google Önerisi:** `76.7.1` Evren/NWR ayrımı alt başlığını ekledi; `80A.1` `intraday_breach_timestamps` ekledi; `80A.6`'yı 24 alan/`HOLD`/`add_business_days` yaptı; `EK-E.3.2` tüm 7 `EK-G` modülünü `SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED` yaptı.
- **Z.AI Önerisi:** `80A.6`, `86.4` ve `EK-E.3.1`'i güncelledi ancak `76.7.1`'i eklemedi ve `EK-E.3.2`'de 2 modülü (`portfolio_state_store.py`, `sell_engine.py`) atladı.
- **Orijinal Şartname Hükmü (`REV-B`):** `76.7.1` yoktu; `80A.6` 15 kolon/`OPEN`; `EK-E.3.2` ve `86.4` sahte `IMPLEMENTED` içeriyordu.
- **Farklılık Noktaları:** Kapsam tamlığı (`76.7.1` ve 2 modül Google'da tam).
- **Teknik ve Mantıksal Doğrulama:** Repoda `0 .py` olduğu için sahte `IMPLEMENTED` statüsü yasaktır; `33 vs 24` şema birleşimi ve `41/42/45/46` evren sayımı ise açık karara (`AK-05/AK-06`) bağlıdır.
- **Nihai Karar:** **KISMEN KABUL** (`AK-05`, `AK-06` açık işaretlendi).
- **Kararın Gerekçesi:** Gerçekçi statü ve kontrat düzeltildi, mutabakat/şema birleşimi açık kaldı.
- **Güncellenen Bölüm ve Ekler:** `76.7.1`, `80A.1`, `80A.6`, `85.1`, `85.5`, `86.4`, `EK-E.3.1`, `EK-E.3.2`.

### `REV-D-13` (`Google REV-C-13`) — `EK-G.3` / `EK-G.5` 7 Prototip Tutarlılık Yaması
- **Google Önerisi:** 7 prototip hatasını yamadı (collar bar idempotency, `available_at > now` + `bool` PIT guard, `kill_switch_regime_override`, EOD `UNKNOWN`, `WATCH` `eff_m * 0.80` + `pos.status`, `front_run_tp_executed` lot clearing sonrası işaretleme, 6 rejimli `BASE_CFG`).
- **Z.AI Önerisi:** Prototip kodlarını kapsam dışı bırakıp yamalamadı.
- **Orijinal Şartname Hükmü (`REV-B`):** Prototip ile şartname arasında 7 açık davranış çelişkisi vardı.
- **Farklılık Noktaları:** Google şartnameye açıkça aykırı olan hataları giderdi; Z.AI bıraktı.
- **Teknik ve Mantıksal Doğrulama:** Python 3.11.2 `ast.parse` (7/7 blok hatasız) ve stdlib-shim testi (`30/31` geçti, 0 regresyon) ile doğrulandı.
- **Nihai Karar:** **KABUL**.
- **Kararın Gerekçesi:** Kural 10 gereği şartname düzeltmeleri gömülü prototiple uyumlu hale getirilmek zorundadır.
- **Güncellenen Bölüm ve Ekler:** `EK-G.3`, `EK-G.5`.

### `REV-D-14` (`Z.AI RC-16` + `Google AK-02`) — `85.1` `PaperTradingGate` Kalite Formülü & `max_signals=100`
- **Google Önerisi:** Formülü kendiliğinden değiştirmeyip `AK-02` açık konusu olarak açtı.
- **Z.AI Önerisi:** `85.1`'e geçici kalite formülü risk notu ve `rolling` önerisi ekledi.
- **Orijinal Şartname Hükmü (`REV-B`):** `clip(1 - Exit_Risk_Score/200, 0, 1)` ve `max_signals=100`.
- **Farklılık Noktaları:** İkisi de kalıcı karar vermedi; REV-D hem `85.1` hem `EK-G.4c`'ye `OWNER_DECISION_REQUIRED (AK-02)` etiketi koydu.
- **Teknik ve Mantıksal Doğrulama:** `score >= 65` iken `quality <= 0.675 < 0.70` üretmesi matematiksel olarak kesindir.
- **Nihai Karar:** **KISMEN KABUL** (`OWNER_DECISION_REQUIRED / AK-02`).
- **Kararın Gerekçesi:** Doğru teşhis eklendi; formül ve `rolling` politikası Risk Komitesi onayına bırakıldı.
- **Güncellenen Bölüm ve Ekler:** `85.1`, `EK-G.4c`.

### `REV-D-15` (`Z.AI RC-22`) — `EK-F`'e Onaysız `crowding_contribution_multiplier: 10.0` Eklenmesi
- **Google Önerisi:** `EK-F`'e yazmayıp `AK-03` olarak açık bıraktı.
- **Z.AI Önerisi:** `crowding_contribution_multiplier: 10.0` parametresini sahip onayı olmadan `EK-F`'e kesin değer olarak ekledi.
- **Orijinal Şartname Hükmü (`REV-B`):** `EK-F`'te yoktu; `EK-G.3` içinde hard-coded `10.0` vardı (`20.31 != 19.52` hatası).
- **Farklılık Noktaları:** Z.AI sabitledi, Google açık bıraktı.
- **Teknik ve Mantıksal Doğrulama:** Asimetrik mod kapalıyken v6.2.1 referans skorunu bozan bu katsayı (`V8-15`) sahibin kararı olmadan kanonikleştirilemez.
- **Nihai Karar:** **RED** *(YAML sabitlemesi reddedildi; `OWNER_DECISION_REQUIRED / AK-03` işaretlendi)*.
- **Kararın Gerekçesi:** Kural 4 & Madde 4 uyarınca karar verilmemiş parametre kesinleştirilemez.
- **Güncellenen Bölüm ve Ekler:** `78A.8`, `EK-F` (yorum), `EK-G.3` (yorum).

### `REV-D-16` (`Z.AI RC-23` + `REV-D-EX05`) — `EK-F` `liquidity_confidence_eod_no_intraday` & `EK-G.3` Bağlaması
- **Google Önerisi:** `EK-F`'e eklemedi; `EK-G.3`'e `"UNKNOWN"` hardcode etti.
- **Z.AI Önerisi:** `EK-F` `asymmetric_tpsl:` altına `liquidity_confidence_eod_no_intraday: "UNKNOWN"` ve `"L2L3"` ekledi.
- **Orijinal Şartname Hükmü (`REV-B`):** Sadece `liquidity_confidence_default: "INFERRED"` vardı.
- **Farklılık Noktaları:** Z.AI bu eksik `EK-F` anahtarını yakaladı; REV-D ise `EK-G.3`'ü bu anahtarı okuyacak şekilde bağladı (`REV-D-EX05`).
- **Teknik ve Mantıksal Doğrulama:** `79B.4` ve `80A.1` kanonik kuralıyla ("L2/L3 yoksa ve yalnızca EOD ise `UNKNOWN`") birebir uyumludur.
- **Nihai Karar:** **KABUL**.
- **Kararın Gerekçesi:** Kanonik metinle tam uyumlu `EK-F` + `EK-G` eşlemesi sağlandı.
- **Güncellenen Bölüm ve Ekler:** `EK-F` `asymmetric_tpsl:`, `EK-G.3`.

### `REV-D-17` (`Z.AI RC-25`) — `77 Adım 13` & `EK-G.4c` `PYRAMID_CANDIDATE` Notu
- **Google Önerisi:** `AK-05` içinde izledi.
- **Z.AI Önerisi:** `77 Adım 13`'e Faz-2 erteleme ve `BUY_CANDIDATE` ele alma notu ekledi.
- **Orijinal Şartname Hükmü (`REV-B`):** `EK-G.4c` `PYRAMID_CANDIDATE` döndürüyor, `77 Adım 13` matrisinde yoktu.
- **Farklılık Noktaları:** REV-D notu ekleyip `OWNER_DECISION_REQUIRED (AK-05)` ile eşledi.
- **Teknik ve Mantıksal Doğrulama:** `ENABLE_PYRAMIDING` flag'i `EK-F`'te bulunmadığından nihai karar gerektirir.
- **Nihai Karar:** **KISMEN KABUL** (`OWNER_DECISION_REQUIRED / AK-05`).
- **Kararın Gerekçesi:** Okuyucu belirsizliği notla önlendi; kesin tasarım kararı açık tutuldu.
- **Güncellenen Bölüm ve Ekler:** `77 Adım 13`, `EK-G.4c`.

### `REV-D-18` (`REV-D-EX02, EX03, EX04`) — İki REV-C'nin Kaçırdığı Hayalet Anahtar, Tablo ve Statü Temizliği
- **Google & Z.AI Önerisi:** Her ikisi de bu 5 noktayı atladı.
- **Orijinal Şartname Hükmü (`REV-B`):** `85.1` `ROTATION_CASH_DEFAULT` (yok) + `TC_{i→j}`; `EK-E.1` tab-ayrımlı bozuk tablo; `EK-E.2.5.3` "P0+ ve P1 TAMAMLANDI"; `EK-E.3.1` "kaldırılmıştır" çelişkisi; KISIM VI/`EK-E`'de 16 `text` artığı; kapak `EK-F/G/H v6.2.1`.
- **Farklılık Noktaları:** REV-D'nin bağımsız tam taramasıyla yakalandı.
- **Teknik ve Mantıksal Doğrulama:** `EK-F`'te anahtar adı `CASH_DEFAULT` olup kod blokları dışındaki `text` satırları Notion export artığıdır.
- **Nihai Karar:** **KABUL**.
- **Kararın Gerekçesi:** Çapraz referans ve Markdown bütünlüğü eksiksiz sağlandı.
- **Güncellenen Bölüm ve Ekler:** Kapak, `85.1`, `EK-E.1`, `EK-E.2.5.3`, `EK-E.3.1`, KISIM VI.

### `REV-D-19` (`REV-D-EX06a`) — Ana Şartnamede `OWNER_DECISION_REQUIRED` İşaretlemeleri (`AK-01..AK-07`)
- **Google & Z.AI Önerisi:** Açık konuları yalnızca rapor dosyalarında listelediler; ana şartnamede çoğu yerde etiket yoktu.
- **Orijinal Şartname Hükmü (`REV-B`):** Açık karar işareti yoktu.
- **Farklılık Noktaları:** REV-D doğrudan ana şartnamede `29` noktada `OWNER_DECISION_REQUIRED` etiketi yerleştirdi.
- **Teknik ve Mantıksal Doğrulama:** Madde 3 ("Çözülemeyen kararlar açıkça `OWNER_DECISION_REQUIRED` olarak işaretlenecek") ve Madde 4 gereğidir.
- **Nihai Karar:** **KARAR GEREKLİ**.
- **Kararın Gerekçesi:** Şartname kendi başına okunduğunda da belirsiz alanlar gizlenmemiş oldu.
- **Güncellenen Bölüm ve Ekler:** `76.7.1`, `76.11.0/4`, `77`, `77A`, `78A.8`, `80A.1/4`, `85.1`, `EK-F`, `EK-G`, `EK-H.3`.

### `REV-D-20` (`REV-D-EX06b`) — Şartname Dışı Uygulama, Test, Altyapı ve Harici Mutabakat Kapıları (`AK-08..AK-10`)
- **Google & Z.AI Önerisi:** Google `AK-08`, Z.AI `KOD-01..19` olarak raporladı.
- **Orijinal Şartname Hükmü (`REV-B`):** Repo `0 .py`, `v7` güvenlik/atomiklik yamaları eksik, CI/PG/ablation yok.
- **Farklılık Noktaları:** Tekilleştirilerek `AK-08`, `AK-09`, `AK-10` altında gruplandı.
- **Teknik ve Mantıksal Doğrulama:** Kural 11 & 12 gereği yazılım kodu yazılamaz ve çalıştırılmayan testler geçmiş sayılamaz.
- **Nihai Karar:** **KARAR GEREKLİ**.
- **Kararın Gerekçesi:** Sonraki mühendislik/doğrulama fazının ön şartıdır.
- **Güncellenen Bölüm ve Ekler:** `ARFEZ_AI_REV-D_ACIK_KONULAR.md` (`AK-08`, `AK-09`, `AK-10`).

---

## 3. KAYNAK ÖNERİLERİN BİREBİR EŞLEME DİZİNİ (`REV-C-01..13` & `RC-01..30` & `REV-D-EX01..06`)

| Kaynak Kimlik | Konu Özeti | REV-D Eşlemesi | Nihai Karar | Gerekçe Özeti |
|---|---|---|---|---|
| Google `REV-C-01` | Sürüm kimliği, 80 çit, `N.2→87.4`, `74–87` | `REV-D-01` | **KABUL** | `80` dengeli çit, `N.2→87.4`, `74–87` kapsamı doğrulandı |
| Google `REV-C-02` | `80.4` `M=3.5/4.0, α=0.55/0.50` | `REV-D-02` | **KABUL** | `76.11.1` ve `EK-F` ile birebir doğrulandı |
| Google `REV-C-03` | `Effective_RR_Net`, klasik `max()`, Long/Short `D_struct` | `REV-D-03` | **KABUL** | Tüm `Effective_RR_Net` ve `79.1` yapısal stop kuralları doğrulandı |
| Google `REV-C-04` | `EK-F` `HOLD_MAX_EXCLUSIVE: 50`, `50/65/75/85/92` | `REV-D-04` | **KABUL** | `92==92` çakışması ve sınır adlandırması doğrulandı |
| Google `REV-C-05` | `76.11.6` payda `0.64 → 0.62` | `REV-D-05` | **KABUL** | `0.28+0.24+0.10=0.62` aritmetiği doğrulandı |
| Google `REV-C-06` | `LIVE_EXECUTION_UNLOCK_READY` salt-okunur | `REV-D-06` | **KISMEN KABUL** | Salt-okunur Gate doğru; Z.AI 3 koşul eklendi + `AK-01` açık |
| Google `REV-C-07` | `TRIM_25=1` iş günü + `80A.3` `Score < 92` | `REV-D-07` | **KISMEN KABUL** | İç tutarlılık doğru; `1 vs 5` ürün onayı `AK-04` açık |
| Google `REV-C-08` | `R_max %20/%40` & `0.95` kalıntı temizliği | `REV-D-08` | **KABUL** | `R_gain` (`1.0/2.0`) ve `[0.50, 0.65]` doğrulandı |
| Google `REV-C-09` | `77 Adım 5` `%95/%70` & `78A.5.3` `GrowthLoss` | `REV-D-09` | **KABUL** | `%95/%70` ve `GrowthLoss ise 35.0` doğrulandı |
| Google `REV-C-10` | `77A` Collar `WAIT/EXIT` + JSON 4 hata | `REV-D-10` | **KABUL** | `80.5` ile `WAIT` ve `PF=87.42/stop=91.20/3.9625` doğrulandı |
| Google `REV-C-11` | `76.11.5`, `86.2`, `86.3` `tc_util + net_ret_adv` | `REV-D-11` | **KABUL** | Çift kapılı rotasyon ve `EK-G.4a` uyumu doğrulandı |
| Google `REV-C-12` | `76.7.1`, `80A.1/6`, `SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED` | `REV-D-12` | **KISMEN KABUL** | Statü ve `76.7.1`/`80A.6` doğru; evren/şema birleşimi açık (`AK-05/06`) |
| Google `REV-C-13` | `EK-G.3`/`G.5` 7 prototip tutarlılık yaması | `REV-D-13` | **KABUL** | 7 prototip yaması AST ve stdlib-shim ile doğrulandı |
| Z.AI `RC-01` | `76.11.6` `0.64 → 0.62` | `REV-D-05` | **KABUL** | `0.62` payda aritmetiği doğru |
| Z.AI `RC-02` | `76.11.2` Hard Stop `R_max` → `R_gain` | `REV-D-08` | **KABUL** | `R_GAIN_BREAKEVEN_TRIGGER (1.0)` ile doğru |
| Z.AI `RC-03` | `76.11.3` `PROFIT_FLOOR_ALPHA_MAX=0.95` üstü çizme | `REV-D-08` | **KISMEN KABUL** | `0.95` çizildi ama `0.50–0.65` yazılmadı (Google korundu) |
| Z.AI `RC-04` | `76.11.7.1` `Effective_RR_Net` düzeltmesi | `REV-D-03` | **KABUL** | Kanonik `Target_blended` formülü doğru |
| Z.AI `RC-05` | `77 Adım 5` `%95/%70` aritmetik düzeltmesi | `REV-D-09` | **KABUL** | `%95/%70` ve zorunlu faktör önceliği doğru |
| Z.AI `RC-06` | `77A Adım 4` Hard Stop `R_max` → `R_gain` | `REV-D-08` | **KABUL** | `R_GAIN_BREAKEVEN_TRIGGER (1.0)` ile doğru |
| Z.AI `RC-07` | `77A Adım 7` Profit Floor `R_max` → `R_gain` | `REV-D-08` | **KABUL** | `R_GAIN_FLOOR_TRIGGER (2.0)` ile doğru |
| Z.AI `RC-08` | `77A Adım 9` Intraday Collar 1. ihlal `WAIT` | `REV-D-10` | **KABUL** | `80.5` ile uyumlu `WAIT` + 24s cooldown |
| Z.AI `RC-09` | `77A` JSON `alpha=0.60` ve `R_gain` notu | `REV-D-10` | **KISMEN KABUL** | `alpha=0.60` doğru ama JSON `89.80` hatası atlandı |
| Z.AI `RC-10` | `77A` JSON `cooldown_until: 2026-12-03` | `REV-D-07` | **KABUL** | `1` iş günü tarihi doğru |
| Z.AI `RC-11` | `79.2` L4763 mükerrer `Effective_RR_Net` kaldırma | `REV-D-03` | **KABUL** | Mükerrer eski formül kaldırıldı |
| Z.AI `RC-12` | `80.4` `M=3.5/4.0, α=0.55/0.50, trim=60/55` | `REV-D-02` | **KABUL** | `76.11.1`/`EK-F` değerleriyle doğru |
| Z.AI `RC-13` | `80A.2` `TRIM_25` cooldown `1` iş günü | `REV-D-07` | **KISMEN KABUL** | `1` iş günü doğru; nihai ürün onayı `AK-04` açık |
| Z.AI `RC-14` | `80A.6` `HOLD`, tam kolon seti, `add_business_days` | `REV-D-12` | **KABUL** | `EK-G.2` ile uyumlu |
| Z.AI `RC-15` | `85.1` Profit Floor `R_max` → `R_gain` | `REV-D-08` | **KABUL** | `R_GAIN_FLOOR_TRIGGER (2.0)` ile doğru |
| Z.AI `RC-16` | `85.1` `PaperTradingGate` `1 - score/200` geçici notu | `REV-D-14` | **KISMEN KABUL** | Geçici not doğru; kesin karar `AK-02` açık |
| Z.AI `RC-17` | `86.2` `tc_util + net_ret_adv` entegrasyonu | `REV-D-11` | **KABUL** | `86.2` doğru (`76.11.5`/`86.3` REV-C'de eksikti, Google+REV-D tamamladı) |
| Z.AI `RC-18` | `86.4` `ROTATION_FAZ_STATUS = SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED` | `REV-D-12` | **KABUL** | Doğru gerçekçi statü |
| Z.AI `RC-19` | `EK-E.3.1` 6. statü tanımı eklenmesi | `REV-D-12` | **KABUL** | `SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED` eklendi |
| Z.AI `RC-20` | `EK-E.3.2` 4 modül statü düzeltmesi | `REV-D-12` | **KISMEN KABUL** | `portfolio_state_store.py` & `sell_engine.py` atlanmıştı (Google tamamladı) |
| Z.AI `RC-21` | `EK-F` `exit_risk_score` alt tetik eşikleri | `REV-D-04` | **KISMEN KABUL** | Sayılar doğru ama `HOLD_THRESHOLD: 50` ismi belirsiz (`HOLD_MAX_EXCLUSIVE` tercih edildi) |
| Z.AI `RC-22` | `EK-F`'e `crowding_contribution_multiplier: 10.0` yazılması | `REV-D-15` | **RED** | Onaysız `10.0` YAML sabitlemesi reddedildi → `AK-03` |
| Z.AI `RC-23` | `EK-F` `liquidity_confidence_eod_no_intraday: "UNKNOWN"` + `"L2L3"` | `REV-D-16` | **KABUL** | `79B.4`/`80A.1` ile uyumlu; `EK-G.3`'e bağlandı |
| Z.AI `RC-24` | `76.11.0` `LIVE_EXECUTION_ALLOWED` 3 koşullu kilit kuralı | `REV-D-06` | **KISMEN KABUL** | 3 koşullu kilit kuralı doğru; Faz-3 mimarisi `AK-01` açık |
| Z.AI `RC-25` | `77 Adım 13` `PYRAMID_CANDIDATE` erteleme notu | `REV-D-17` | **KISMEN KABUL** | Tanımsızlık notu doğru; nihai karar `AK-05` açık |
| Z.AI `RC-26` | `84.4` madde 12 tam uygulama notu | `REV-D-03` | **KABUL** | `79.2` tekilleştirmesiyle doğrulandı |
| Z.AI `RC-27` | KISIM VI başlığı sürüm güncellemesi | `REV-D-01` | **KABUL** | `v6.2.1-REV-D`'ye yükseltildi |
| Z.AI `RC-28` | `EK-F` başlığı sürüm güncellemesi | `REV-D-01` | **KABUL** | `v6.2.1-REV-D` (çit/header hataları temiz) |
| Z.AI `RC-29` | `EK-G` başlığı "PROTOTİP MODÜLLERİ" düzeltmesi | `REV-D-01` | **KABUL** | `Gömülü Python Prototip Modülleri` olarak uygulandı |
| Z.AI `RC-30` | `EK-H` başlık ve değişiklik haritası | `REV-D-01` | **KABUL** | `EK-H.3` ile tamamlandı |
| `REV-D-EX01` | `76.11.5` & `86` girişi `TC_{i→j}` temizliği | `REV-D-11` | **KABUL** | `tc_util + net_ret_adv` ile hizalandı |
| `REV-D-EX02` | `85.1` `ROTATION_CASH_DEFAULT` → `CASH_DEFAULT` + `tc_util` | `REV-D-18` | **KABUL** | Var olmayan anahtar düzeltildi |
| `REV-D-EX03` | `EK-E.1` tablo + kapak `EK-F/G/H` + 16 `text` artığı temizliği | `REV-D-18` | **KABUL** | Tüm biçim ve sürüm artıkları temizlendi |
| `REV-D-EX04` | `EK-E.2.5.3` sahte `TAMAMLANDI` & `E.3.1` çelişkisi | `REV-D-18` | **KABUL** | `SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED` yapıldı |
| `REV-D-EX05` | `EK-G.3` `liquidity_confidence_eod_no_intraday` okuması | `REV-D-16` | **KABUL** | `EK-F` `RC-23` anahtarı koda bağlandı |
| `REV-D-EX06` | `AK-01..AK-10` `OWNER_DECISION_REQUIRED` işaretlemeleri | `REV-D-19, 20` | **KARAR GEREKLİ** | Karar bekleyen tüm noktalar açıkça etiketlendi |

## 4. SATIR VE BOYUT DEĞİŞİMİ AÇIKLAMASI

- **Orijinal (`v6.2.1-REV-B`):** `8.770` satır (`606.075` bayt)
- **Google `REV-C`:** `8.877` satır (`+107` satır — `76.7.1`, `EK-H.2`, `BASE_CFG` 6 rejim, `EK-G` yamaları)
- **Z.AI `REV-C`:** `8.950` satır (`+180` satır — `EK-H` 30 satırlık tablo, not blokları)
- **REV-D (`ARFEZ_AI_MASTER_SPEC_v6.2.1_REV-D.md`):** **`8,924` satır** (`601,651` karakter, `637,689` bayt; Google `REV-C` üzerine `+47` net satır: `0.3` `REV-D` satırı, `76.11.0` 3 koşullu kilit kuralı, `77 Adım 13` `PYRAMID_CANDIDATE` notu, `EK-F` EOD likidite anahtarları, `20` kalemlik `EK-H.3` tablosu ve `OWNER_DECISION_REQUIRED` işaretleri eklendi; `16` adet bozuk `text` satırı silindi). KISIM I–V (`Bölüm 1..73`) ve EK-A..D içerik olarak eksiksiz korunmuştur.
