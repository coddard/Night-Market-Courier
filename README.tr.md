# Gece Pazarı Kuryesi (Night Market Courier)

[English](README.md)

Mürekkep lekesi noir tarzında çizilmiş, üç perdelik souls-like bir 2D yan kaydırmalı oyun. Üç perdenin hepsi şu an oynanabilir: **I. Liman Sokağı**, **II. Batık İskele** ve **III. Fener Tapınağı**.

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

## III. Perde: Fener Tapınağı (final)
III. Perde, II. Perde'yi bitirince açılır.
- **Mekân:** fırtınanın dövdüğü bir deniz feneri iskelesi. Dalgalar çarpıyor, titreyen fener ışığı arka planı tarıyor, şimşekler mürekkebi bir anlığına ters çeviriyor. Dar iskele direkleri, rüzgârlar ve 2 fener kontrol noktası var.
- **Seçkin düşmanlar:**
  - Gölge Tazısı: arka arkaya iki kez atılır. Yalnızca ikinci atılmayı saptırmak onu sersemletir.
  - Fırtına Ruhu: aynı anda iki mürekkep oku atar, ikisi de saptırılabilir.
  - Boş Bekçi: zırhlı bir fener taşıyıcısı. Kalkanlı önüne vurulan darbeler yalnızca %40 hasar verir. 0,6 sn uyarılı ağır bir tepeden savuruşu var.
- **Son boss: Fener Hayaleti**, üç evreli:
  - 1. evre (%100–70 can): gölge pençeleriyle saldırır (0,6 sn uyarılı, saptırılabilir) ve zeminde ilerleyen karanlık nefes dalgaları gönderir.
  - 2. evre (%70–30 can): tapınağın 3 fenerini söndürür. Arena kararır ve Hayalet %30 daha hızlı hareket eder. Ona vurmak ya da saldırısını saptırmak Işık Damlası düşürür. Bir damlayı sönmüş bir fenere taşırsan fener yeniden yanar ve Hayalet 2,5 sn sersemler.
  - 3. evre (%30–0 can): fener kafesi zırhı parçalara ayrılır. Zeminden gölge eller yükselir (zıplayarak ya da süzülerek kaç) ve saptırabileceğin boşluk okları atar. Onu yenmek bütün fenerleri yeniden yakar.
- **Final:** İngilizce ve Türkçe altyazılı, iki sahnelik kısa bir mürekkep lekesi final sahnesi. Ardından her perdedeki en iyi puanını ve toplamı gösteren "Sefer Tamamlandı" ekranı gelir.
- **Yeni sesler, yine tamamen kodla üretilir:** uzak gök gürültüsü, fırtına rüzgârı, sönen fenerin hışırtısı ve sıcak bir şafak çınlaması.
- **Kayıt:** III. Perde'yi bitirmek `act3_cleared: true`, `nmc_highscore_act3` ve `nmc_campaign_total` bilgilerini kaydeder. Başlatıcı bundan sonra "Sefer Tamamlandı" rozetini, üç perdenin en iyi puanlarını ve toplamlarını gösterir.

## v1.0 iyileştirmeleri
- **İlerlemeyi sıfırla:** başlatıcıdaki bir düğme perde kilitlerini, kayıtları ve rekorları siler. Dil ve ses ayarların korunur.
- **Dokunmatik kontroller:** telefon ve tablette hareket, zıplama/süzülme, saldırı, savunma, çay, dinlenme ve duraklatma için ekran düğmeleri çıkar.
- **Daha hızlı kombo girişi:** 3 vuruşluk kombo artık sıraya alınan iki basışı hatırlar, böylece hızlı üç basış her zaman üçüncü vuruşa ulaşır.
- **Daha güvenilir iniş:** Ren artık yavaş bir karede zeminin içinden düşmez.
- **Türkçe metinler:** Space tuşu "Boşluk" olarak yazılır, bir yazım hatası düzeltildi, sayfa başlıkları çevrildi ve başlatıcı kilit ipuçlarını yalnızca kilitli perdelerde gösterir.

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
- `index.html`: İngilizce ve Türkçe başlatıcı. Her perde, bir önceki perde bitince açılır.
- `act1.html`: I. Perde'nin tamamı, tek bir dosyada.
- `act2.html`: II. Perde'nin tamamı, tek bir dosyada.
- `act3.html`: III. Perde finalinin tamamı, tek bir dosyada.
- `.github/workflows/deploy.yml`: `main` dalına yapılan her gönderimde siteyi GitHub Pages'te yayınlar.

Kendi bilgisayarında çalıştırmak için `index.html`'i aç ya da `python3 -m http.server` ile bir sunucu başlatıp http://localhost:8000 adresine git.

## Emeği Geçenler
- Tasarım ve kod: coddard, Perplexity Computer ile geliştirildi.
- Bütün görseller ve sesler prosedüreldir ve sıfırdan üretilmiştir. Üçüncü taraf dosya kullanılmadığı için `CREDITS.txt` yoktur.
