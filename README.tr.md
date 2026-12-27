# Gece Pazarı Kuryesi (Night Market Courier)

[English](README.md)

Mürekkep lekesi noir tarzında çizilmiş, üç perdelik souls-like bir 2D yan kaydırmalı oyun. **I. Perde: Liman Sokağı** şu an oynanabilir.

**Canlı demo:** https://coddard.github.io/Night-Market-Courier/

Yağmurlu bir liman gece pazarında sarı yağmurluklu kurye Ren'i oynuyorsun. Ren'in kırmızı şemsiyesi hem silah, hem kalkan, hem de süzülme aracı.

## Özellikler
- 3 vuruşluk şemsiye kombosu, savunma ve **Kusursuz Savunma (Saptırma)**: darbeden en fazla 0,18 sn önce Savun'a bas. Hiç hasar almazsın, dayanıklılık harcamazsın ve düşman 1,5 sn sersemler.
- Saldırı, savunma ve süzülme aynı dayanıklılık çubuğunu kullanır. Dayanıklılık biterse 1,2 sn tükenmiş kalırsın.
- İyileşmek için 3 Sıcak Çay. 2 fener kontrol noktası: bir feneri yakmak canını ve çaylarını yeniler, ilerlemeni kaydeder ve düşmanları geri getirir.
- Ölünce Işık Kırıkların düştüğün yerde kalır. Onları geri almak için tek bir şansın var.
- Düşmanlar: Gölge Sıçan (hızlı atılma), Zırhlı Kurbağa (önceden belli olan zıplayıp ezme), Fener Avcısı (fener ışığının dışında pusu kurar).
- Boss: **Pullar Kasabı**. 2 evresi ve 0,6 sn'lik hamle uyarıları var. 2. evrede kırabileceğin 4 zırh parçası takar.
- Bütün görseller ve sesler Canvas ve Web Audio ile kodla üretilir. Hiç görsel ya da ses dosyası yoktur.
- İngilizce ve Türkçe metin (tek bir `i18n` sözlüğü). Dil seçimin, en iyi puanın ve `act1_cleared: true` bilgisi `localStorage`'a kaydedilir.

## Kontroller
| Tuş | Eylem |
|---|---|
| A / D veya ← / → | Hareket |
| Space | Zıpla, basılı tutarak süzül |
| J / Z | Şemsiye kombosu |
| K / X | Savun (darbeden hemen önce bas: Saptır) |
| H / C | Sıcak Çay |
| E | Yanan fenerde dinlen |
| Esc / P | Duraklat |
| M | Sesi kapat |

## Dosyalar
- `index.html`: İngilizce ve Türkçe başlatıcı. II. ve III. Perde, bir önceki perde bitince açılır.
- `act1.html`: I. Perde'nin tamamı, tek bir dosyada.
- `.github/workflows/deploy.yml`: `main` dalına yapılan her gönderimde siteyi GitHub Pages'te yayınlar.

Kendi bilgisayarında çalıştırmak için `index.html`'i aç ya da `python3 -m http.server` ile bir sunucu başlatıp http://localhost:8000 adresine git.

## Emeği Geçenler
- Tasarım ve kod: coddard, Perplexity Computer ile geliştirildi.
- Bütün görseller ve sesler prosedüreldir ve sıfırdan üretilmiştir. Üçüncü taraf dosya kullanılmadığı için `CREDITS.txt` yoktur.
