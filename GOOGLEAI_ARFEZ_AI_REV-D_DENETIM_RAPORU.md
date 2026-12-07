# ARFEZ AI v6.2.1-REV-D — NİHAİ BİRLEŞTİRME VE BAĞIMSIZ DENETİM RAPORU (TESLİMAT 1)

**Tarih:** 2026-12-07  
**Kapsam:** `ARFEZ_AI_FINAL_v6.2.1_FINAL.md` (8.770 satır), `GOOGLEAI` REV-C paketi (5 dosya), `Z.AI` REV-C paketi (5 dosya) ve `ARFEZ_v8_0_DENETIM_ENVANTERI.md` (368 satır)  
**Hedef Çıktı:** `ARFEZ_AI_MASTER_SPEC_v6.2.1_REV-D.md` (8,924 satır, 637,689 bayt, UTF-8)  
**Denetim İlkesi:** İki yapay zekânın aynı karara varmış olması tek başına doğruluk kanıtı kabul edilmemiştir; her hüküm orijinal şartnameye, kendi iç matematiğine, `EK-F` parametrelerine ve `EK-G` AST/stdlib-shim analizine göre bağımsız olarak doğrulanmıştır. Gerçek ortamda çalıştırılamayan testler/veriler açıkça ayrıştırılmıştır.

---

## 1. YÖNETİCİ ÖZETİ VE KAYNAK ÇALIŞMALARIN GENEL DEĞERLENDİRMESİ

| Kaynak / Sürüm | Satır Sayısı | Güçlü Yönleri | Tespit Edilen Eksikler / Hatalar |
|---|---|---|---|
| **Orijinal Şartname (`v6.2.1-REV-B`)** | 8.770 | Eksiksiz KISIM I–VI + EK-A..H mimarisi; doğru `W-2026-11-B` ve `SAT-W-2026-12-A` ağırlıkları; tüm güvenlik kilitleri | 12+ iç çelişki (`80.4` `M=1.5`, `EK-F` `TRIM_75=92`, `0.64`, `79.2` mükerrer formül, `R_max`/`0.95` kalıntıları, `%73`, `GrowthLoss`, `79.1` short, `77A` JSON, `EK-E.3.2`, 81 dengesiz çit, 19 `text` artığı) |
| **Google REV-C (`REV-C-01..13`)** | 8.877 | En kapsamlı ve hatasız teknik düzeltmeler: `79.1` short mesafe kontrolü, `78A.5.3` `GrowthLoss`, `77A` JSON (`87.42`/`91.20`/`3.9625`), `80` dengeli Markdown çiti, `EK-E.3.2` tüm modüller, 7 `EK-G` prototip yaması, `V8-15` için onaysız değer yazmama | `76.11.5`/`86` girişi ve `85.1` `ROTATION_CASH_DEFAULT` / `TC_{i→j}` kalıntılarını kaçırdı; `EK-E.1` tab-ayrımlı bozuk tablo + 17 Notion `text` artığı ve `EK-E.2.5.3` "TAMAMLANDI" metni kaldı; **`GOOGLEAI_REV-C_SON_TUTARLILIK_DENETIMI.md` §1 satır 5 gerçek dışı ağırlık sayıları (`0.28+0.24+0.15+0.13+0.10+0.05+0.05`) üretti** (ana spec bozulmamış olsa da rapor hatalıydı) |
| **Z.AI REV-C (`RC-01..30`)** | 8.950 | `76.11.0` 3 koşullu `LIVE_EXECUTION_ALLOWED` kuralı (`RC-24`), `77 Adım 13` `PYRAMID_CANDIDATE` notu (`RC-25`), `EK-F` `liquidity_confidence_eod_no_intraday` (`RC-23`) eklentileri yararlı | `81` tek/bozuk çit (çift ` ```yaml ` ve satır içi `--- \`\`\`` düzelmedi); `79.1` short, `78A.5.3`, `77A` JSON `89.80`, `81A.2`, `76.11.5`, `86.3` ve `EK-G` yamalarını kaçırdı; `EK-F`'e onaysız `crowding_contribution_multiplier: 10.0` yazdı (`RC-22`); **`ZAIYAPTI_REV-C_DENETIM_RAPORU` aritmetik hatası yaptı** (`17/3/18` yazıp toplam 38 dedi; tablosu gerçekte `6+12/4/22`) |
| **REV-D (Nihai Birleşim)** | **8,924** | Google'ın tüm doğrulanmış düzeltmeleri korundu + Z.AI'nin doğrulanmış `RC-23/24/25` katkıları entegre edildi + her iki REV-C'de kalan 5 artık giderildi + tüm karar bekleyenler `OWNER_DECISION_REQUIRED` işaretlendi | Gerçek Python deposu (`0 .py`), canlı SEC/broker verisi ve CI `pytest`/PostgreSQL/walk-forward koşumu ortam dışında kalmaya devam eder (`AK-08..AK-10`) |

---

## 2. MADDE 1 — GOOGLE `REV-C-01..13` VE Z.AI `RC-01..30` KARŞILAŞTIRMALI DOĞRULAMASI

### 2.1. İki Çalışma Arasındaki Kritik Farkların Özeti
1. **Kod Çitleri (Markdown Fences):** Orijinal ve Z.AI `81` (tek/bozuk) çit içerirken (`L4816`/`L4860` kırık çit + çift YAML çiti), Google ve REV-D **`80` dengeli (çift sayı) çit** içerir.
2. **`79.1` Short Yapısal Kırılım (`EK-01`) & `78A.5.3` `GrowthLoss` (`EK-03`):** Google her ikisini tespit edip düzeltti; Z.AI tamamen kaçırdı.
3. **`77A` JSON Sayısal Tutarsızlıkları (`EK-04`):** Z.AI yalnız `alpha=0.60` ve `2026-12-03` tarihini düzeltti; `profit_floor_price: 89.80` ve `current_stop_level: 89.80 < 91.20` hatalarını bıraktı. Google ve REV-D `PF = 68.40 + 0.60 × (100.10 - 68.40) = 87.42` ve `current_stop_level = max(87.42, 91.20) = 91.20`, `r_gain = 3.9625` olarak düzeltti.
4. **`EK-F` `crowding_contribution_multiplier: 10.0` (`RC-22` / `V8-15`):** Z.AI bunu sahip onayı olmadan `EK-F` içine kesin parametre olarak ekledi (`RC-22`). Google eklemedi ve `AK-03` bıraktı. REV-D, Z.AI `RC-22`'yi **RED** ederek `OWNER_DECISION_REQUIRED (AK-03)` olarak işaretledi.
5. **`EK-F` `liquidity_confidence_eod_no_intraday` (`RC-23`):** Z.AI bunu `EK-F` içine ekledi (`"UNKNOWN"` / `"L2L3"`), `79B.4` ve `80A.1` ile uyumlu olduğu için doğrudur; Google eklememişti. REV-D bunu **KABUL** edip `EK-G.3`'e bağladı.
6. **`76.11.0` `LIVE_EXECUTION_ALLOWED` (`RC-24`) ve `77 Adım 13` `PYRAMID_CANDIDATE` (`RC-25`):** Z.AI bu iki kural notunu doğrudan ilgili bölümlere açıkça yazdı; REV-D bunları Google'ın salt-okunur `LIVE_EXECUTION_UNLOCK_READY` (`REV-C-06`) ve `OWNER_DECISION_REQUIRED` çerçevesiyle birleştirdi.
7. **`EK-G.3` / `EK-G.5` Prototip Yamaları (`REV-C-13`):** Z.AI tüm prototip düzeltmelerini kapsam dışı bıraktı; Google ise şartnameyle açık çelişen 7 prototip hatasını düzeltti (collar dedup, `available_at > now` + `bool` PIT guard, `kill_switch_regime_override`, EOD `UNKNOWN`, `WATCH` `eff_m * 0.80` + `pos.status`, `front_run_tp_executed` lot clearing sonrası işaretleme, 6 rejimli `BASE_CFG`). Doğrulama sonucu 7 yama da REV-D'de korundu.

### 2.2. Tekilleştirilmiş Değişiklik ve Kaynak Öneri Karşılaştırma Tablosu

> **Sınıflandırma Özeti:**
> - **Tekilleştirilmiş REV-D Kalemleri (20 konu):** `12 KABUL`, `5 KISMEN KABUL`, `1 RED`, `2 KARAR GEREKLİ` (Toplam: `20`).
> - **Tüm Kaynak Önerileri (49 madde = 13 Google + 30 Z.AI + 6 REV-D Ek):** `36 KABUL`, `11 KISMEN KABUL`, `1 RED`, `1 KARAR GEREKLİ` (Toplam: `49`).

*(Her bir kalemin kaynak bazlı 9 sütunlu teknik doğrulama ve gerekçe dökümü `ARFEZ_AI_REV-D_DEGISIKLIK_LISTESI.md` içinde satır satır verilmiştir; aşağıdaki tablo eşleme ve nihai kararı özetler.)*

| REV-D ID | Konu | Google Önerisi | Z.AI Önerisi | Orijinal Şartname (`REV-B`) | Teknik Doğrulama Özeti | Nihai Karar | Güncellenen Bölümler |
|---|---|---|---|---|---|---|---|
| `REV-D-01` | Sürüm kimliği, çitler, kapsam, `EK-E.5` `N.2` | `REV-C-01` (`80` dengeli çit, `74–87`, `87.4`) | `RC-27..30` (`81` bozuk çit kaldı, `EK-F` header `REV-B` kaldı) | `v6.2.1-REV-B`, `81` bozuk çit, `N.2` | Google'ın çit tamiri ve `87.4` eşlemesi doğrulandı; REV-D'de kapak `EK-F/G/H` artıkları da temizlendi | **KABUL** | Kapak, `0.3`, `KISIM VI`, `EK-E.5`, `EK-F/G/H` |
| `REV-D-02` | `80.4` Kill Switch rejim parametreleri | `REV-C-02` (`M=3.5/4.0`, `α=0.55/0.50`, `trim=60/55`) | `RC-12` (aynı sayısal değerler) | `RESTRICTED/TRIGGERED`: `M=1.5, α=0.90/0.95, trim≥50` | `76.11.1` ve `EK-F` kanonik felsefesi (krizde geniş stop, erken `trim`) ile birebir doğrulandı | **KABUL** | `80.4`, `EK-G.3`, `EK-G.5` |
| `REV-D-03` | `Effective_RR_Net` & `79.1` yapısal stop | `REV-C-03` (`Target_blended`, klasik `max()`, Long/Short `D_struct`) | `RC-04, 11, 26` (yalnız `76.11.7.1`/`79.2` düzeltildi; short/klasik `max` atlandı) | `79.2` L4763 eski `+TP_offset`, `82.3` eksik maliyet, `79.1` `min` & short mutlak çarpım | `Target_effective = Target_raw - TP_offset` üstüne `+TP_offset` iptali hataydı; Short `Stop_struct_short < 1.5*Stop_ATR_short` işlemi kilitliyordu | **KABUL** | `76.11.7.1`, `79.1`, `79.2`, `81A.2`, `82.3`, `85.1` |
| `REV-D-04` | `EK-F` `exit_risk_score` alt tetik eşikleri | `REV-C-04` (`HOLD_MAX_EXCLUSIVE: 50`, `50/65/75/85/92`) | `RC-21` (`HOLD_THRESHOLD: 50`, `50/65/75/85/92`) | `TRIM_75_THRESHOLD: 92 == EXIT_THRESHOLD: 92` | `92==92` `[85, 92)` bandını yok ediyordu; Google'ın `HOLD_MAX_EXCLUSIVE: 50` anahtarı üst/alt sınır karışıklığını önler | **KABUL** | `EK-F` `exit_risk_score:` |
| `REV-D-05` | `76.11.6` Faz-1 ağırlık paydası | `REV-C-05` (`0.64 → 0.62`) | `RC-01` (`0.64 → 0.62`) | 3 yerde `0.28/0.64`, `0.24/0.64`, `0.10` (`=0.62`) | `0.28+0.24+0.10 = 0.62` (`0.451613+0.387097+0.161290=1.000000`); aritmetik doğrulandı | **KABUL** | `76.11.6` |
| `REV-D-06` | `LIVE_EXECUTION_ALLOWED` & `PaperTradingGate` | `REV-C-06` (`LIVE_EXECUTION_UNLOCK_READY` salt-okunur) | `RC-24` (3 koşullu açık kilit kuralı; `can_unlock_live()` stringi değişmedi) | `PaperTradingGate` kilidi açabilirmiş gibi çelişkili ifade | İkisi birbirini tamamlar: Google salt-okunur döndürür, Z.AI 3 koşul yazar; Faz-3 mimarisi/PKI açık (`AK-01`) | **KISMEN KABUL** | Kapak, `76.11.0`, `85.1`, `EK-E.2.5.3`, `EK-G.4b` |
| `REV-D-07` | `TRIM_25` cooldown & `80A.3` şartı | `REV-C-07` (`1` iş günü + `Exit_Risk_Score < 92`) | `RC-10, 13` (`1` iş günü; `80A.3` şartı aynı bırakıldı) | `80A.2` & `77A` JSON `5` iş günü (`2026-12-09`) vs `EK-F`/`76.11.4` `1` | Kanonik `EK-F` `1` iş günüdür ve `EXIT (score >= 92)` cooldown'a takılmaz; ancak `1 vs 5` iş günü ürün onayı `AK-04`'tedir | **KISMEN KABUL** | `76.11.4`, `77A` JSON, `80A.2`, `80A.3`, `85.1` |
| `REV-D-08` | Kaldırılmış `R_max %20/%40` & `0.95` kalıntıları | `REV-C-08` (`R_gain`, `ALPHA_MIN=0.50, MAX=0.65`) | `RC-02, 03, 06, 07, 15` (`0.95` çizildi ama `0.65` yazılmadı) | `76.11.2`, `77A`, `79A.2`, `85.1` `R_max`; `76.11.3` `0.95` | `R_gain` (`1.0/2.0`) ve `[0.50, 0.65]` bandı `EK-F` ile doğrulandı | **KABUL** | `76.11.2`, `76.11.3`, `77A`, `79A.2`, `85.1` |
| `REV-D-09` | `77 Adım 5` `%95/%70` & `78A.5.3` `GrowthLoss` | `REV-C-09` (her iki hata da düzeltildi) | `RC-05` (`%95/%70` düzeltildi; `GrowthLoss` kaçırıldı) | `%93/%73`; "`GrowthLoss değilse 0.0` → 35.0" | `1 - 0.05 = 0.95`, `0.95 - 0.25 = 0.70 < 0.80`; `GrowthLoss ise 35.0` pseudocode ile doğrulandı | **KABUL** | `77 Adım 5`, `78A.5.3` |
| `REV-D-10` | `77A Adım 9` Intraday Collar & JSON 4 hata | `REV-C-10` (1.=`WAIT`, `alpha=0.60, PF=87.42, stop=91.20, r_gain=3.9625`) | `RC-08, 09` (1.=`WAIT`, `alpha=0.60`; `89.80` hataları kaldı) | 1. ihlalde `EXIT`; `alpha=0.80`, `PF=89.80`, `stop=89.80` | `80.5` ile uyumlu `WAIT` ve `68.40 + 0.60*(100.10-68.40) = 87.42`, `max(87.42, 91.20)=91.20` doğrulandı | **KABUL** | `77A Adım 9`, `77A` JSON |
| `REV-D-11` | `76.11.5`, `86` girişi, `86.2`, `86.3` `tc_util + net_ret_adv` | `REV-C-11` (`76.11.5` kural, `86.2`, `86.3`; giriş cümlesi kaldı) | `RC-17` (yalnız `86.2`; `76.11.5` ve `86.3` atlandı) | Eski `U_j - U_i > TC_{i->j} + Δ_hurdle` | Birim uyumu ve çift kapı (`tc_util` + `net_ret_adv`) `EK-G.4a` ile doğrulandı; REV-D girişleri de temizledi | **KABUL** | `76.11.5`, `86` giriş, `86.2`, `86.3` |
| `REV-D-12` | `76.7.1` Evren/NWR, `80A.1`/`80A.6`, `SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED` | `REV-C-12` (tüm 7 `EK-G` modülü + `76.7.1` + `80A.1/6`) | `RC-14, 18, 19, 20` (`76.7.1` yok; 2 modül `NOT_IMPLEMENTED` kaldı) | Watchlist/NWR karışık; `80A.6` 15 kolon/`OPEN`; sahte `IMPLEMENTED` | Repoda `.py` olmadığından ara statü zorunludur; `41/42/45/46` ve `33 vs 24` şema birleşimi açık (`AK-05/06`) | **KISMEN KABUL** | `76.7.1`, `80A.1`, `80A.6`, `85.5`, `86.4`, `EK-E.3` |
| `REV-D-13` | `EK-G.3` / `EK-G.5` 7 prototip yaması | `REV-C-13` (7 yama işlendi, `30/31` korundu) | Önerilmedi (kapsam dışı bırakıldı) | Collar çift sayımı, PIT guard yok, KS override yok, EOD `INFERRED`, `WATCH`, `front_run`, 2 rejim | Şartnameyle açık çelişkileri kapatan 7 yama AST + stdlib-shim ile doğrulandı | **KABUL** | `EK-G.3`, `EK-G.5` |
| `REV-D-14` | `85.1` `PaperTradingGate` `1 - score/200` notu | `AK-02` olarak açıldı + `85.1`'e eklendi | `RC-16` (geçici not + rolling öneri) | Açıklamasız `1 - Exit_Risk_Score/200` | Score `>= 65` iken `quality <= 0.675 < 0.70` matematiksel olarak doğrulanmıştır; çözüm kararı Risk Komitesi'nindir (`AK-02`) | **KISMEN KABUL** | `85.1`, `EK-G.4c` |
| `REV-D-15` | `EK-F`'e onaysız `crowding_contribution_multiplier: 10.0` yazılması | Önerilmedi (`AK-03` açık bırakıldı) | `RC-22` (YAML'a kesin `10.0` yazıldı) | `EK-F`'te yok; `EK-G.3` hard-coded `10.0` (`20.31 != 19.52`) | Proje sahibi onayı olmadan tartışmalı magic number'ın kanonik `EK-F`'e sabitlenmesi Kural 4'e aykırıdır; karar `AK-03`'tedir | **RED** *(YAML sabitlemesi reddedildi)* | `EK-F`, `78A.8`, `EK-G.3` (yorumla açık işaretli) |
| `REV-D-16` | `EK-F` `liquidity_confidence_eod_no_intraday` & `L2L3` | Önerilmedi (`EK-G.3`'e `"UNKNOWN"` hardcode edildi) | `RC-23` (`EK-F`'e eklendi) | Sadece `liquidity_confidence_default: "INFERRED"` | `79B.4` ve `80A.1` ile birebir uyumlu; REV-D'de kabul edilip `EK-G.3`'e bağlandı | **KABUL** | `EK-F` `asymmetric_tpsl:`, `EK-G.3` |
| `REV-D-17` | `PYRAMID_CANDIDATE` tanımsızlık notu | `AK-05` olarak açıldı | `RC-25` (`77 Adım 13`'e not eklendi) | `EK-G.4c` döndürüyor, `77` matrisinde yok | Piramit kurma Faz-2 `DEFER` kapsamında; nihai flag/kaldırma kararı bekleniyor (`AK-05`) | **KISMEN KABUL** | `77 Adım 13`, `EK-G.4c` |
| `REV-D-18` | REV-D kaçırılan hijyen düzeltmeleri (`85.1`, `EK-E`, Notion `text`) | Kaçırıldı | Kaçırıldı | `ROTATION_CASH_DEFAULT`, `EK-E.1` bozuk tablo, `E.2.5.3` "TAMAMLANDI", 16 `text`, kapak `EK-F/G/H` `v6.2.1` | Tüm bozuk biçimler, hayalet anahtarlar ve çelişkili statü metinleri temizlendi | **KABUL** | Kapak, `85.1`, `EK-E.1/2.5.3/3.1`, KISIM VI |
| `REV-D-19` | Şartnamedeki açık kararların işaretlenmesi (`AK-01..AK-07`) | `AK-01..07` olarak raporlandı | `AÇIK-01..07` olarak raporlandı | Çoğu yerde açık işareti yok | Belirsiz konularda uydurma yapılmayıp doğrudan şartnamede `OWNER_DECISION_REQUIRED` etiketi basıldı | **KARAR GEREKLİ** | `76.7.1`, `76.11.0/4`, `77`, `77A`, `78A.8`, `80A.1/4`, `85.1`, `EK-F/G` |
| `REV-D-20` | Repo/kod/test/v7/ablation/A0–A7 dış kapıları (`AK-08..AK-10`) | `AK-08` altında raporlandı | `KOD-01..19` altında raporlandı | Repo `0 .py`, v7 açıkları, CI/PG/ablation yok | Sadece dokümantasyon görevi kapsamında çözülemez; sonraki uygulama fazı kapıları | **KARAR GEREKLİ** | `AK-08`, `AK-09`, `AK-10` (uygulama fazı) |

---

## 3. MADDE 2 — KRİTİK PARAMETRE, FORMÜL VE MİMARİ KONULARIN NİHAİ DOĞRULAMASI

1. **`Effective_RR_Net` Tekilleştirilmesi:** Kanonik formül `Bölüm 79.1/79.2`'dedir: `Target_blended = f_front * Target_effective + (1 - f_front) * Target_raw`, `Effective_RR_Net = (Target_blended - Entry - c_round_trip_usd) / ((Entry - Stop_active_long) + c_round_trip_usd)`. `76.11.7.1`, `79.2` eski L4763 ve `82.3` tekilleştirilmiştir. *(Not: Harici `A5` ve `v7` kodundaki çift `tp_offset` düşümü `AK-08/AK-10` kapsamındadır.)*
2. **`0.64` vs `0.62` Payda Uyuşmazlığı:** `SAT-W-2026-12-A` = `0.28 + 0.24 + 0.22 + 0.16 + 0.10 = 1.00`. Faz-1 çekirdek toplamı `0.28 + 0.24 + 0.10 = 0.62`. Normalize oranlar: `0.28/0.62 = 0.451613`, `0.24/0.62 = 0.387097`, `0.10/0.62 = 0.161290` (toplam `1.000000`). `76.11.6`'daki tüm `0.64` kalıntıları `0.62`'ye çekilmiştir.
3. **`M` ve `α` Rejim Parametreleri:** `80.4` içindeki v6.2 kalıntısı `M=1.5, α=0.90/0.95` kaldırılıp `76.11.1` ve `EK-F` kanonik tablosuna (`RISK_OFF: M=3.5, α=0.55, trim_score=60`; `CRISIS_STRESS: M=4.0, α=0.50, trim_score=55`) eşitlenmiştir; `76.11.3`'teki `0.95` kalıntısı da `0.50–0.65` olarak düzeltilmiştir.
4. **`TRIM_25`, `TRIM_50`, `TRIM_75`, `EXIT` Eşikleri:** `EK-F` `TRIM_75_THRESHOLD: 92 == EXIT_THRESHOLD: 92` çakışması giderilmiştir. Kanonik alt tetik sınırları (`EK-F`, `76.11.2`, `78A.7`, `EK-G.3`): `HOLD_MAX_EXCLUSIVE: 50` (`< 50`), `WATCH: 50` (`[50, 65)`), `TRIM_25: 65` (`[65, 75)`), `TRIM_50: 75` (`[75, 85)`), `TRIM_75: 85` (`[85, 92)`), `EXIT: 92` (`[92, 100]`).
5. **`TRIM_25` Cooldown (`1` vs `5` İş Günü):** Tüm aktif doküman ve örnekler (`76.11.4`, `77A` JSON `2026-12-03`, `80A.2`, `80A.3`, `85.1`, `EK-F`) **`1` NYSE iş günü** olarak tekilleştirilmiş, `80A.3` `Exit_Risk_Score < 92` olarak hizalanmış ve nihai `1 vs 5` ürün onayı `AK-04` (`OWNER_DECISION_REQUIRED`) olarak bırakılmıştır.
6. **`R_max` ve `R_gain` Tutarlılığı:** Kaldırılan `R_max %20/%40` kuralları `76.11.2`, `77A Adım 4/7`, `77A` JSON, `79A.2` ve `85.1`'den temizlenip `R_gain >= 1.0` / `>= 2.0` standardı korunmuştur (`r_max_current` yalnız şema telemetrisidir).
7. **`Bölüm 77` Teknik Ağırlıklar (`%95` / `%70`):** `W-2026-11-B` (11 faktör = `1.00`): Teknik `0.25` + Makro `0.21` + Temel `0.21` + Değerleme `0.11` + Sektör `0.09` + Haber `0.08` = **`0.95` (`%95`)**; Teknik eksikse `0.95 - 0.25` = **`%70 < %80`** (`ARFEZ_v8_0_DENETIM_ENVANTERI` §7 madde 9'daki `%75` önerisi hatalı olup **RED** edilmiştir). Ayrıca `77 Adım 5`'te zorunlu faktör kuralı önceliklidir.
8. **`77A` Intraday Collar İlk İhlal:** `77A Adım 9` ile `80.5`, `76.11.7.2` ve `EK-G.3` eşitlendi: 1. ihlal = **`WAIT` + 24 saat cooldown**, `>= 2` ihlal (5 iş günü) = **`EXIT`**.
9. **`LIVE_EXECUTION_ALLOWED` vs `PaperTradingGate`:** `LIVE_EXECUTION_ALLOWED = false` statik konfigürasyon kilididir; `PaperTradingGate.can_unlock_live()` salt-okunur `(True, "LIVE_EXECUTION_UNLOCK_READY")` önerisi döndürür; açılış için Gate + imzalı Risk Komitesi onayı + config commit gerekir (`76.11.0`, `85.1`, `AK-01`).
10. **`86.2` `tc_util` ve `net_ret_adv`:** `76.11.5`, `86` girişi, `86.2`, `86.3` akış diyagramı ve `85.1` tamamen `tc_util` + `net_ret_adv` çift kapısına bağlanmıştır (`ROTATION_CASH_DEFAULT` → `CASH_DEFAULT`).
11. **`EK-G` Çelişkileri & `V8-15`:** Google `REV-C-13`'ün 7 prototip yaması doğrulanmıştır; `crowding_score * 10.0` (`V8-15`: `20.31 != 19.52`), magic number'lar ve `1 - score/200` `OWNER_DECISION_REQUIRED` (`AK-02`, `AK-03`, `AK-05`) olarak korunmuştur.
12. **`80A.1`/`80A.6` Şeması:** `80A.6` 24 kolon / `HOLD` / `add_business_days` olarak `EK-G.2` ile eşitlenmiş, `80A.1` ↔ `EK-G.2` (33 vs 24 alan), `77A` ↔ `EK-G.3` (29 vs 23 alan) ve `audit_trail_sat` (34 vs 5 alan) farkı `AK-05`'e bağlanmıştır.
13. **`EK-E.3.2` / `86.4` Statü Etiketleri:** Yanıltıcı `IMPLEMENTED` etiketleri ve `EK-E.2.5.3` sahte "TAMAMLANDI" metni `SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED` yapılmıştır; 7 eksik çekirdek modül `SPECIFIED_NOT_IMPLEMENTED` kalmıştır.
14. **Araştırma Evreni & NWR (`76.7.1`):** `NASDAQ + S&P 500`, `MIN_PRICE_USD >= $5.0`, `MIN_ADV_USD >= $20M`, `MIN_HISTORY_DAYS >= 252` ve PIT kuralları ana evreni tanımlar; NWR yardımcı araştırma katmanıdır; `UNVERIFIED` veri yasaktır (`AK-06`).
15. **KISIM I–V Tarihsel İz Koruması:** `Bölüm 0.3` güncellemesi ve uyarı bantlarındaki `74–85 → 74–87` kapsam hizalaması dışında KISIM I–V ve EK-A..D değiştirilmeden korunmuştur.

---

## 4. `V8-01`–`V8-32` BULGULARININ KARŞILAŞTIRMALI NİHAİ TABLOSU & RAPOR HATALARI

### 4.1. İki REV-C Denetim Raporunda Tespit Edilen Raporlama Hataları
1. **Z.AI `DENETIM_RAPORU` Aritmetik Tutarsızlığı:** Z.AI §3 tablosunda gerçekte `6` adet `DOĞRULANDI` (V8 bulgusu) + `12` adet Bölüm 7 çelişkisi (`18`), `4` adet `KISMEN DOĞRULANDI` (`V8-15, 18, 21, 29`) ve `22` adet `KAPSAM DIŞI` yazmasına rağmen; özet istatistikte `17 DOĞRULANDI / 3 KISMEN / 18 KAPSAM DIŞI` (`17+3+18=38`) yazarak hem alt satırlarıyla hem 32/44 toplamıyla çelişmiştir.
2. **Google `SON_TUTARLILIK_DENETIMI` §1 Satır 5 Halüsinasyonu:** Google kendi ana şartnamesinde gerçek `W-2026-11-B` (11 faktör) ve `SAT-W-2026-12-A` (`0.28/0.24/0.22/0.16/0.10`) tablolarını eksiksiz koruduğu halde, özet denetim raporunun satır 5'inde yanlışlıkla `W-2026-11-B = 0.28+0.24+0.15+0.13+0.10+0.05+0.05` ve `SAT-W-2026-12-A = 0.25+0.22+0.18+0.15+0.12+0.08` yazmıştır. REV-D ana şartnameyi baz alarak doğru sayıları doğrulamıştır.

### 4.2. Tüm `V8-01`–`V8-32` Bulgularının Nihai Statüleri

| V8 ID | Kısa Konu | Google REV-C | Z.AI REV-C | REV-D Nihai Durum |
|---|---|---|---|---|
| `V8-01` | Gerçek Python proje ağacı (`0 .py`) | `KAPSAM DIŞI` | `KAPSAM DIŞI` | **`KAPSAM DIŞI` (`AK-08`)** |
| `V8-02` | 7 eksik çekirdek modül | `KAPSAM DIŞI` | `KAPSAM DIŞI` | **`KAPSAM DIŞI` (`AK-08`)** |
| `V8-03` | `LIVE_EXECUTION_ALLOWED` çelişkisi | `ÇELİŞKİLİ` (`AK-01`) | `DOĞRULANDI` (`RC-24`) | **`KISMEN DOĞRULANDI` (`RC-24` 3 koşul eklendi; Faz-3 mimari `AK-01`)** |
| `V8-04` | `Effective_RR_Net` mükerrer formülü & v7 çift `tp_offset` | `DOĞRULANDI` | `DOĞRULANDI` (kısmi: `79.1` short atlandı) | **`DOĞRULANDI` (Spec tam tekil; `A5`/`v7`/`EK-G.3` çağrı semantiği `AK-05/08/10`)** |
| `V8-05` | `CashLedger` shortfall recovery / deadlock (`v7`) | `KAPSAM DIŞI` | `KAPSAM DIŞI` | **`KAPSAM DIŞI` (`AK-08`)** |
| `V8-06` | `OverrideAuthorization` PKI/HMAC/TTL/nonce (`v7`) | `KAPSAM DIŞI` | `KAPSAM DIŞI` | **`KAPSAM DIŞI` (`AK-01`, `AK-08`)** |
| `V8-07` | `FillProcessor` girdi/`SELL`/outbox korumaları (`v7`) | `KAPSAM DIŞI` | `KAPSAM DIŞI` | **`KAPSAM DIŞI` (`AK-08`)** |
| `V8-08` | `80.4` `M=1.5` & `EK-G.3` KS rejim override | `DOĞRULANDI` (`80.4` + `EK-G.3`) | `DOĞRULANDI` (yalnız `80.4`) | **`DOĞRULANDI` (Spec + `EK-G.3` tam eşitlendi)** |
| `V8-09` | `OutboxWorker` gerçek PostgreSQL `SKIP LOCKED` testi | `KAPSAM DIŞI` | `KAPSAM DIŞI` | **`KAPSAM DIŞI` (`AK-09`)** |
| `V8-10` | `audit_trail.py` & `EK-G.2` mutable `INSERT OR REPLACE` | `KAPSAM DIŞI` | `KAPSAM DIŞI` | **`KAPSAM DIŞI` (`AK-05`, `AK-08`)** |
| `V8-11` | `front_run_tp_executed` lot clearing öncesinde yanması | `DOĞRULANDI` (prototipte yamalandı) | `KAPSAM DIŞI` | **`KISMEN DOĞRULANDI` (`EK-G.3` yamalandı; üretim dolum `FillProcessor` `AK-08`)** |
| `V8-12` | `evaluate`/`upsert`/`apply_execution` atomik transaction | `KAPSAM DIŞI` | `KAPSAM DIŞI` | **`KAPSAM DIŞI` (`AK-08`)** |
| `V8-13` | `check_intraday_collar` bar idempotency | `DOĞRULANDI` | `KAPSAM DIŞI` | **`DOĞRULANDI` (`EK-G.3` `seen_keys` yaması + test doğrulandı)** |
| `V8-14` | `Data Sanity Guard` `available_at`/glitch eşiği | `KISMEN DOĞRULANDI` | `KAPSAM DIŞI` | **`KISMEN DOĞRULANDI` (`available_at > now` + `bool` eklendi; glitch eşiği `AK-07`)** |
| `V8-15` | `crowding×10` & `test_asymmetric_tpsl_disabled` fail (`20.31!=19.52`) | `KISMEN DOĞRULANDI` (`AK-03`) | `KISMEN DOĞRULANDI` (onaysız `10.0` eklendi) | **`KISMEN DOĞRULANDI` (Onaysız YAML geri alındı; `AK-03` `OWNER_DECISION_REQUIRED`)** |
| `V8-16` | `test_min_edge_safety_margin_asymmetric` & 100 çıktı regresyonu | `KAPSAM DIŞI` | `KAPSAM DIŞI` | **`KAPSAM DIŞI` (`AK-09`)** |
| `V8-17` | `81A` 4'lü walk-forward ablation çalıştırılmadı | `KAPSAM DIŞI` | `KAPSAM DIŞI` | **`KAPSAM DIŞI` (`AK-09`)** |
| `V8-18` | `PaperTradingGate` `1 - score/200` & `max_signals=100` | `KISMEN DOĞRULANDI` (`AK-02`) | `KISMEN DOĞRULANDI` (`RC-16`) | **`KISMEN DOĞRULANDI` (`AK-02` `OWNER_DECISION_REQUIRED`)** |
| `V8-19` | `WATCH` stop daraltma (`M × 0.80`) & `pos.status` | `DOĞRULANDI` | `KAPSAM DIŞI` | **`DOĞRULANDI` (`EK-G.3` yaması + test doğrulandı)** |
| `V8-20` | `±3` puan histerezis bandı kodda/şemada yok | `KISMEN DOĞRULANDI` (`AK-05`) | `KAPSAM DIŞI` | **`KISMEN DOĞRULANDI` (`AK-05` `last_exit_risk_score` gereksinimi işaretli)** |
| `V8-21` | EOD modunda `INFERRED` yerine `UNKNOWN` | `DOĞRULANDI` (`EK-G.3` yamalandı) | `KISMEN DOĞRULANDI` (`EK-F` eklendi) | **`DOĞRULANDI` (`EK-F` anahtarı + `EK-G.3` bağlaması tamamlandı)** |
| `V8-22` | `BASE_CFG` yalnız 2 rejim (`KeyError` riski) | `DOĞRULANDI` | `KAPSAM DIŞI` | **`DOĞRULANDI` (`EK-G.5` 6 rejim tamamlandı)** |
| `V8-23` | `PositionState` (33 vs 24) & `SatDecision` (29 vs 23) şema farkı | `KISMEN DOĞRULANDI` | `KAPSAM DIŞI` | **`KISMEN DOĞRULANDI` (`80A.1` `intraday_breach_timestamps` eklendi; birleşme `AK-05`)** |
| `V8-24` | Eksik teslimatlar (`A1 JSON`, `A4` ham scriptler) | `KAPSAM DIŞI` | `KAPSAM DIŞI` | **`KAPSAM DIŞI` (`AK-10`)** |
| `V8-25` | `A1` sayım çelişkileri (`41/42/45/46`) & `NWR` | `KISMEN DOĞRULANDI` (`76.7.1`) | `KAPSAM DIŞI` | **`KISMEN DOĞRULANDI` (`76.7.1` kuralı eklendi; nihai mutabakat `AK-06`)** |
| `V8-26` | `GOOGL`/`SKHY`/`DDOG` birincil SEC doğrulaması | `KAPSAM DIŞI` | `KAPSAM DIŞI` | **`KAPSAM DIŞI` (`AK-06`, canlı SEC verisi yok)** |
| `V8-27` | Şartname hijyeni (`0.64`, `92`, `R_max`, `%73`, `77A`, `tc_util`) | `DOĞRULANDI` | `DOĞRULANDI` | **`DOĞRULANDI` (REV-D'de kalan `76.11.5`/`85.1`/`EK-E.1` artıkları da temizlendi)** |
| `V8-28` | `TRIM_25` cooldown (`1 vs 5`) & `80A.6` API kontratı | `KISMEN DOĞRULANDI` | `DOĞRULANDI` | **`KISMEN DOĞRULANDI` (Spec `1` gün olarak tekilleşti; ürün onayı `AK-04`)** |
| `V8-29` | `PYRAMID_CANDIDATE` & `EK-G.3` magic number'lar | `KISMEN DOĞRULANDI` | `KISMEN DOĞRULANDI` | **`KISMEN DOĞRULANDI` (Spec/prototip notları eklendi; nihai karar `AK-05`)** |
| `V8-30` | `EK-E.3.2` / `86.4` sahte `IMPLEMENTED` statüleri | `DOĞRULANDI` | `DOĞRULANDI` | **`DOĞRULANDI` (`EK-E.2.5.3` sahte "TAMAMLANDI" metni de düzeltildi)** |
| `V8-31` | `A0–A7` görev belgeleri & rol terminolojisi | `KAPSAM DIŞI` | `KAPSAM DIŞI` | **`KAPSAM DIŞI` (`AK-10`)** |
| `V8-32` | Gerçek portföy yoğunluğu & 60G korelasyon mutabakatı | `KAPSAM DIŞI` | `KAPSAM DIŞI` | **`KAPSAM DIŞI` (`AK-06`)** |

**`V8-01..32` Özeti (REV-D):** `DOĞRULANDI: 10`, `KISMEN DOĞRULANDI: 11`, `KAPSAM DIŞI: 11` (`10 + 11 + 11 = 32`). *(Ek olarak REV-C/REV-D kapsamında saptanan `EK-01..EK-06` ve `REV-D-EX01..EX05` şartname hatalarının tamamı `DOĞRULANDI` ve kapatıldı.)*
