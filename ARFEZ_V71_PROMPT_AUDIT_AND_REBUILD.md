# ARFEZ AI v7.1 — P0 ONARIM DALI DENETİM VE ENVANTER RAPORU

- **P0 onarım dalı:** `p0-repair-2026-12-21`
- **Başlangıç main commit:** `52a51834fb4bdc218dcd64be94c8887a96237fe0`
- **Bağlayıcı şartname:** `ARFEZ_AI_v7.1.md` (yalnızca EK-N.1 envanteri bu dalda güncellendi).
- **Çalışma modeli:** `MULTI_AGENT_SPECIALIST_MODEL` · `MANUAL_AGENT_DISPATCH` · `auto_orchestration=DISABLED`.
- **Nihai yetki:** `PROJECT_OWNER`.

## 1. P0 Onarım Dalı Dosya Envanteri

Bu dalın hedef envanteri **24 dosyadır**: 2 şartname, 8 aktif prompt ve 14 diğer dosya.

| Kategori | Adet | İçerik |
|---|---:|---|
| Şartnameler | 2 | `ARFEZ_AI_v7.0.md`, `ARFEZ_AI_v7.1.md` |
| Aktif ajan promptları | 8 | A0–A5, A_GITHUB, GITHUB_2 |
| Diğer | 14 | 9 tarihsel rapor + arşiv README + v7.0 arşiv notu + denetim raporu + manifest + P0 final raporu |

Başlangıç `main` ağacında 11 dosya bulunuyordu. P0 onarım dalında 13 yeni dosya eklenerek hedef 24 dosyaya ulaşıldı. `main` henüz değiştirilmemiştir.

## 2. P0-01 — Dokuz Tarihsel Rapor

Dokuz rapor `cba8822e97b2767acd1f1f383c1dd4ac28b3cd57` tarihsel commit ağacından `archive/historical_reports/` altına geri yüklenmiştir. Dokuz dosyanın tamamı GitHub üzerinden yeniden okundu; 9/9 kaynak Git blob SHA değeri birebir eşleşti.

## 3. P0-02 — v7.0 Şartnamesi

`ARFEZ_AI_v7.0.md`, `302a469f59b9aee86e951b4cac0b0ac8eb5e71dd` commit'inden geri yüklenmiştir. Kaynak blob SHA: `c35f106f2deb05b1498ce7d619b1e1e5d04ad4de`; GitHub read-back SHA değeri kaynakla birebir eşleşti. v7.1 tek bağlayıcı şartname olarak kalır. Açıklama `ARFEZ_AI_v7.0_ARCHIVE_NOTE.md` dosyasındadır.

## 4. P0-03 — Denetim Raporu

Eski 19/21 dosya envanter iddiaları güncel envanter gibi kullanılmaz. Başlangıç `main` ağacındaki 11 dosya ile onarım dalındaki 24 dosyalık hedef ağaç birbirinden ayrılmıştır.

## 5. P0-04 — EK-N.1

`ARFEZ_AI_v7.1.md` içinde yalnızca EK-N.1 envanter bölümü onarım dalının 24 dosyalık yapısına göre güncellenmiştir. Yatırım formülleri, eşikler, ODR kayıtları ve güvenlik kilitleri değiştirilmemiştir.

## 6. P0-05 — GITHUB_2 Kod Girdisi

Dokümantasyon deposu kod tabanını içermediğinden Yöntem B uygulanmıştır. `PROMPT_GITHUB_2.md`, `arfez_repo_canonical_P0_05.zip` ekini zorunlu kılar. ZIP mevcut değilse GITHUB_2 `MISSING_INPUT` ile durur; kod incelemesi yapılmış gibi PASS/VERIFIED iddiası üretemez. ZIP içindeki eski şartname kopyaları bağlayıcı değildir; güncel v7.1 şartnamesi GitHub `main` üzerinden okunur.

**Sınır:** 44 dosyalık kod ZIP'i bu oturumda mevcut olmadığından yeniden üretilmemiştir. Kod incelemesi ZIP sağlanana kadar bloke kalır.

## 7. P0-06 — A0 MOD 1 / MOD 2 ve Rapor Adlandırması

- MOD 1 — SPEC_REVIEW: A0 ihtiyaca göre uzman seçer; tüm uzmanlar zorunlu değildir.
- MOD 2 — INVESTMENT_ANALYSIS: `A0 (DISPATCH) → A1 → A2 → A3 → A4 → A5 → A0 (FINAL REVIEW)`.
- `A_GITHUB` ve `GITHUB_2` yalnızca koşullu yan görevlerdir.
- A0 görev planını proje sahibine verir; proje sahibi görevi manuel aktarır. Otomatik orkestrasyon kapalıdır.
- Görev dağıtım raporu: `YYYYMMDD_A0_DISPATCH_REPORT.md`.
- Nihai rapor: `YYYYMMDD_A0_FINAL_REPORT.md`.
- Çoklu oturum eki: `_S{NN}`.
- Sekiz prompt dosyasındaki A0 görev raporu girdileri yeni dağıtım adıyla uyumlu hâle getirilmiştir.

## 8. Prompt Doğrulama Sınırı

Bu onarım statik metin ve görev akışı tutarlılığını düzeltir. Canlı ajan çalıştırması veya bağımsız model doğrulaması değildir. Önceki `17/17` kontrol ifadesi canlı uçtan uca test kanıtı olarak kabul edilmemelidir. Manifestte yeni prompt SHA-256 ve boyut alanları yeniden hesaplanmadığından `null` olarak işaretlenmiştir.

## 9. Güvenlik ve Normatif Değişmezler

```text
LIVE_EXECUTION_ALLOWED=false
AUTO_EXECUTE_DEFAULT=false
PHASE_1_CORE_ONLY=true
ENABLE_PYRAMIDING=false
ENABLE_ASYMMETRIC_TPSL=false
ENABLE_CAPITAL_ROTATION=false
ENABLE_S_VOLUME_INST=false
ENABLE_S_VALUATION=false
```

ODR-01–ODR-18 kapatılmamış ve yatırım formülleri/eşikleri değiştirilmemiştir.

## 10. GitHub Durumu

Bu rapor `p0-repair-2026-12-21` dalı içindir. Değişiklikler GitHub'a yazılmış ve geri okunmuştur. `main` henüz güncellenmemiştir. PR incelemesi ve proje sahibi onayı gereklidir.
