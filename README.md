TAVLA - telefona kurulabilen web uygulaması
=============================================

Hesap gerekmez. Yapay zekâya karşı ve aynı cihazda iki kişi internetsiz de oynanır.
Çevrim içi oyunda iki telefon oda koduyla doğrudan birbirine bağlanır (PeerJS'in
ücretsiz bağlantı sunucusu kullanılır; kayıt ya da anahtar gerekmez).

YAYINLAMA (ücretsiz, bir kez)
----------------------------
Bu klasördeki dosyaların hepsini birlikte, HTTPS sunan ücretsiz bir barındırmaya koyun.
Örnek - GitHub Pages:
  1. github.com'da ücretsiz hesap açın, "tavla" adında herkese açık bir depo oluşturun.
  2. "Add file > Upload files" ile bu klasördeki TÜM dosyaları yükleyin (index.html en üstte olmalı).
  3. Settings > Pages > Branch: main / (root) > Save.
  4. Birkaç dakika sonra adresiniz hazır olur: https://KULLANICIADINIZ.github.io/tavla/
Netlify ya da Cloudflare Pages da aynı şekilde çalışır (klasörü yüklemeniz yeterli).

TELEFONA KURMA
--------------
iPhone : Safari'de adresi açın > Paylaş > Ana Ekrana Ekle.
Android: Chrome'da adresi açın > menü > Uygulamayı yükle (ya da sayfadaki "Uygulamayı yükle" düğmesi).

GÜNCELLEME
----------
index.html'i değiştirdiğinizde sw.js içindeki VERSION değerini artırın (ör. tavla-v2),
böylece kurulu uygulamalar yeni sürümü alır.

NOTLAR
------
- Oda ve oyun durumu iki telefonda da saklanır; oda, kuran kişi silene kadar kalır.
  İkiniz de uygulamayı açtığınızda otomatik yeniden bağlanırsınız.
- Kurucu odayı rakip çevrim dışıyken silerse, rakibin listesinde oda kalır; o da "Kaldır" ile silebilir.
- Uygulamanın verileri telefondaki tarayıcı verilerinde tutulur; tarayıcı verilerini silmek odaları da siler.

LİSANSLAR
---------
Ses kayıtları: @3d-dice/dice-box-threejs (MIT, Copyright (c) 2022 3D Dice),
@fastmotion/sfx (CC0). Bağlantı kütüphanesi: PeerJS (MIT, Copyright (c) 2015 Michelle Bu and Eric Zhang).
