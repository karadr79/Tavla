# Tavla

## ▶ [Oyna: karadr79.github.io/Tavla](https://karadr79.github.io/Tavla/)

Sedef kakmalı ceviz tahtada tam kurallı tavla. Ücretsizdir; uygulamaya girişte kullanıcı adı ve ortak bir şifre sorulur (şifreyi uygulamayı paylaşan kişiden alın).

- **Yapay zekâya karşı** (kolay, orta, zor). İnternetsiz de oynanır.
- **Aynı cihazda** iki kişi.
- **Çevrim içi:** Oda kurun (isterseniz bir ad verin), 5 harfli kodu arkadaşınıza gönderin; o da kodu girip katılsın. Oyun içinde sohbet edebilirsiniz.
- Evde kırıp kaçmak yok: kendi evinizde rakip pulunu kıran pul o el içinde oradan oynanamaz.
- Kimlerin çevrim içi olduğunu görebilir, onlara özel mesaj atıp tek dokunuşla oyuna davet edebilirsiniz (mesaj sesi Ayarlar'dan kapatılabilir). Gönderdiğiniz mesajı düzeltebilir, herkesten geri alabilir ya da yalnız kendinizden silebilir, karşı tarafı "Dürt" ile titretebilirsiniz. "Genel sohbet" odasında çevrim içi herkes birlikte yazışabilir. Ana ekrandaki Radyo bölümünden Türkçe ve yabancı Pop, Rap, Rock ve genel kanallar (Radio Browser dizini) dinlenebilir; kaybedene her seferinde farklı bir şakayla takılan ekran da açılıp kapatılabilir. Sohbet ve özel mesajlar 2 saat sonra iki telefondan da silinir.
- Oyuncu adınız rakibinize görünür; galibiyet, mars ve rakip bazında istatistikleriniz telefonunuzda tutulur.
- Hamle süresi: zar atmak için 5, oynamak için 12 saniye (Ayarlar'dan kapatılabilir).
- Pulları sürükleyerek ya da dokunarak oynayın. Mars, maç skoru, pes etme (yenilgi ya da mars kabulü), açık, koyu ve otomatik tema seçenekleri var.

## Telefona kurma

- **iPhone:** Safari'de [oyunu açın](https://karadr79.github.io/Tavla/) → Paylaş → **Ana Ekrana Ekle**
- **Android:** Chrome'da [oyunu açın](https://karadr79.github.io/Tavla/) → menü → **Uygulamayı yükle**

Kurulunca ana ekranda simgesiyle ayrı bir uygulama gibi açılır.

## Güncelleme notu (geliştirici için)

`index.html` değiştiğinde `sw.js` içindeki `VERSION` değerini artırın (ör. `tavla-v47`); kurulu uygulamalar yeni sürümü böyle alır.

## Gizlilik

Uygulama oyuncunun seçtiği adı, çevrim içi durumunu ve günlük giriş/oyun sayısını herkese açık aracı sunucular üzerinden paylaşır; e-posta, telefon numarası ya da konum toplamaz. Çevrim içi durum, uygulama kapanınca silinir. Özel mesajlar şifrelenmeden aracı sunuculardan geçer; hassas bilgi paylaşmayın.

## Lisanslar

- Ses kayıtları: [@3d-dice/dice-box-threejs](https://github.com/3d-dice/dice-box-threejs) (MIT, © 2022 3D Dice), @fastmotion/sfx (CC0)
- Bağlantı: [MQTT.js](https://github.com/mqttjs/MQTT.js) (MIT); mesajlar herkese açık EMQX, HiveMQ, Eclipse sunucuları ve ntfy.sh üzerinden iletilir
