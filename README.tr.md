# Gece Pazarı Kuryesi (Night Market Courier)

[English](README.md)

Mürekkep lekesi noir tarzında çizilmiş, üç perdelik souls-like bir 2D yan kaydırmalı oyun. **I. Perde: Liman Sokağı** ve **II. Perde: Batık İskele** şu an oynanabilir.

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

## II. Perde: Batık İskele
II. Perde, I. Perde'yi bitirince açılır.
- **Kırık iskele boşlukları ve gelgit:** karanlık suya düşmek 34 cana mal olur ve Ren'i son güvenli iskele kenarına geri koyar.
- **Liman rüzgârları:** her rüzgârdan önce RÜZGÂR GELİYOR uyarısı, soluk mürekkep çizgileri, yükselen bir uğultu ve köşedeki rüzgâr gülü belirir. Arka rüzgârla geniş boşlukların üstünden süzülebilirsin. Karşı rüzgâra doğru süzülmek dayanıklılığı 2,6 kat hızlı tüketir.
- **Sis ve karanlık bölgesi:** iki fenerin arasında Ren'in çevresini ancak kısa bir mesafeye kadar görebilirsin ve düşmanlar %20 daha hızlı hareket eder.
- **Mermileri geri yollamak:** mürekkep okuna karşı Kusursuz Savunma, oku geri yollar. Ok çarptığı düşmana hasar verir ve onu sersemletir.
- Düşmanlar: Midye Kabuklu Yengeç (zırhlı önü darbeleri boşa çıkarır, bu yüzden kıskaç darbesini saptır ya da arkadan vur), Boğulmuş Denizci (0,55 sn hazırlıklı zıpkın atağı) ve Fırtına Ruhu (boşlukların üstünde süzülür ve saptırabileceğin mürekkep okları atar).
- Boss: **Boğulmuş Çan Bekçisi**. 1. evrede (%100–55 can) 0,6 sn uyarılı çan darbesi ve üstünden zıplayıp süzülerek geçeceğin alçak bir şok dalgası var. 2. evrede çan çatlar. Çanı çalıp halka halka şok dalgaları yayar, ardından arena zeminini gelgit dalgasıyla basar. Çan savuruşunu saptırırsan 1,8 sn sersemler.
- Yeni sesler, yine tamamen kodla üretilir: rüzgâr, kıyıya vuran su ve bronz çan.
- II. Perde'yi bitirmek `act2_cleared: true` bilgisini ve II. Perde rekorunu (`nmc_highscore_act2`) kaydeder. Başlatıcı bundan sonra III. Perde'yi "Yakında" olarak gösterir.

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
- `act2.html`: II. Perde'nin tamamı, tek bir dosyada.
- `.github/workflows/deploy.yml`: `main` dalına yapılan her gönderimde siteyi GitHub Pages'te yayınlar.

Kendi bilgisayarında çalıştırmak için `index.html`'i aç ya da `python3 -m http.server` ile bir sunucu başlatıp http://localhost:8000 adresine git.

## Emeği Geçenler
- Tasarım ve kod: coddard, Perplexity Computer ile geliştirildi.
- Bütün görseller ve sesler prosedüreldir ve sıfırdan üretilmiştir. Üçüncü taraf dosya kullanılmadığı için `CREDITS.txt` yoktur.
