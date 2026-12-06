# Türkbox · PlayStation & Xbox

**Konsol altyazıları için Türkçe katman: telefonun okur, TV'de Türkçesi belirir.**

Türkbox, PlayStation ve Xbox oyunlarını Türkçe altyazıyla oynamak için geliştirilmiş bir yardımcı
uygulamadır. Oyunun ekranındaki altyazıyı telefon okur, çevirir ve TV'ye gönderir; sen oyunun dilini,
konsolun ayarlarını veya oyun dosyalarını değiştirmeden oynamaya devam edersin. Altyazı yoksa
çevrilecek bir şey de yoktur — ama varsa, artık anlamadan geçmen gerekmez.

- **Web sayfası:** [posmakinesi.github.io/Turkbox-for-PS-XBOX](https://turkboxceviri.github.io/turkbox/)
- **itch.io sayfası:** (https://yarrockgames.itch.io/turkbox)
- **İndirme:** [Releases](https://github.com/posmakinesi/Turkbox-for-PS-XBOX/releases) — Android APK

## Neden Türkbox?

Konsol oyunlarının büyük kısmı Türkçe altyazı sunmuyor. Çözüm genelde ya oyunu İngilizce oynamak
ya da telefonu eline alıp her replikte çeviri uygulamasına bakmak oluyor. Türkbox bu döngüyü
kaldırır: TV'de oyun oynarken altyazı okunur, çevrilir ve oyun görüntüsünün üstünde Türkçe olarak
belirir. Kumanda elinde kalır, telefon cebinde.

## Öne çıkanlar

- **Seçili kutucuk çevirisi:** Ekranda yalnızca altyazının göründüğü alanı seçersin; uygulama o
  bandı OCR ile okur ve anlık Türkçe çeviri sunar. Siyah ekran, film şeridi veya oyun dosyası
  gerekmez.
- **Android TV ve Google TV alıcısı:** Türkbox TV, telefonla aynı Wi-Fi'daki Android TV veya
  Google TV cihazında çalışır; altyazıyı HDMI görüntüsünün üzerine katman olarak çizer. Samsung
  Tizen için imzalı paket, LG webOS için tarayıcıda açılan yerel sayfa var.
- **Telefon kamerasıyla okuma:** PS Remote Play ekran yakalamayı engelliyorsa telefonun arka
  kamerası TV'yi okur. Kareler kaydedilmez, cihazdan çıkmaz.
- **Çevrimdışı çeviri:** Varsayılan çeviri modeli cihazda çalışır; internet olmadan da altyazı
  çevrilebilir. İstersen DeepL anahtarını ekleyip daha akıcı çeviri alırsın.
- **Türkçe dublaj:** ElevenLabs sesleriyle dublaj hazırlayabilir ya da anahtar girmeden telefonun
  ücretsiz Türkçe sesini kullanabilirsin.
- **Konuşmacı eşleştirme:** Aynı karakterin repliklerini ses benzerliğinden yaklaşık olarak gruplar;
  son sözü her zaman sen söylersin.
- **Oyun sözlüğü ve tekrar hafızası:** Karakter, silah ve mekân adlarını sabitlersin; aynı satır
  tekrar geldiğinde önceki çeviri anında kullanılır.
- **Başlangıç modu:** Hiçbir API anahtarı girmeden temel akışı deneyebilirsin. İleri düzey ses ve
  çeviri için kendi anahtarlarını (BYOK) tanımlarsın.

## Üç adımda çalışır

1. **Telefonu TV'ye bağla.** TV'de alıcıyı aç (Android TV / Google TV'de Türkbox TV uygulaması,
   Samsung Tizen'de imzalı alıcı paketi, LG webOS'ta tarayıcıda açılan yerel sayfa). Telefon ve TV
   aynı Wi-Fi ağında olmalı; kod yazmadan eşleşir.
2. **Yakalamayı başlat.** Uygulamada çevrilecek altyazı alanını seç ve okumayı başlat.
3. **Oynamaya devam et.** Altyazı okundukça Türkçesi TV'de belirir; telefonu kilitlemek için
   bildirimden alanı kilitleyebilirsin.

## Kurulum

1. [Releases](https://github.com/posmakinesi/Turkbox-for-PS-XBOX/releases) sayfasından son sürüm
   APK'yı indir ve kur (Android 8 ve üzeri, yaklaşık 150 MB).
2. Android bilinmeyen kaynak izni isterse yalnızca Türkbox için aç.
3. Uygulamayı aç, **ekran yakalama** ve **bildirim** izinlerini ver.
4. Alıcıyı TV'de açık bırak; oyun görüntüsünün üzerinde altyazı katmanı görünür.
5. İstersen ayarlardan DeepL / ElevenLabs anahtarlarını ekle.

Uygulama açılışta GitHub'daki son sürümü denetler: yeni sürüm varsa güncelleme ekranı çıkar, APK'yı
uygulama indirir ve kurulumu Android'in kendi ekranında onaylarsın.

## Gizlilik

- OCR ve varsayılan çeviri cihazda kalır; ekran görüntüleri kaydedilmez ve bir sunucuya yüklenmez.
- Yalnızca kendi anahtarını girersen altyazı metni DeepL'e, dublaj metni ElevenLabs'e gönderilir.
- Hesap, tanılama veya reklam verisi toplanmaz; kullanıcı verileri üçüncü taraflara satılmaz.
- Temel sürüm ücretsizdir; geliştirme sürecinde isteğe bağlı reklam entegrasyonu kullanılabilir.

## Sık sorulanlar

**Altyazısız oyunlarda çalışır mı?**
Hayır. Türkbox yalnızca ekranda görünen yazıyı okur; altyazı kapalıysa veya ekranda yazı yoksa
çevrilecek bir şey de yoktur.

**İnternet gerekiyor mu?**
Çevrimdışı model indirildikten sonra çeviri cihazda yapılır. DeepL/ElevenLabs isteğe bağlıdır ve
internet ister; güncelleme denetimi de bağlantı gerektirir.

**Remote Play ekran yakalamayı engelliyor.**
Kamerayla altyazı okuma modunu kullan: telefonun arka kamerası TV'yi okur, ekran yakalama
kullanılmaz. Odak, parlama ve kadraj doğruluğu etkiler.

**TV'de görüntü gelmiyor.**
Telefon ve TV aynı Wi-Fi'da olmalı; misafir ağı cihazları birbirinden ayırabilir. Android TV /
Google TV'de Türkbox TV uygulaması, Tizen'de imzalı alıcı paketi, webOS'ta yerel sayfa gerekir.
Android TV "Katman izni" vermezse altyazı yalnız Türkbox TV penceresinde görünür.

**Hangi sürümü indirmeliyim?**
Releases sekmesindeki en son APK'yı; uygulama kendisi de yeni sürümü denetler.

## Bağlantılar

- **Web sayfası:** [posmakinesi.github.io/Turkbox-for-PS-XBOX](https://posmakinesi.github.io/Turkbox-for-PS-XBOX/)
- **İndirme:** [Releases](https://github.com/posmakinesi/Turkbox-for-PS-XBOX/releases)
- **Windows (masaüstü) sürümü:** [Turkbox-for-Windows](https://github.com/posmakinesi/Turkbox-for-Windows)

Türkbox bağımsız bir yardımcı uygulamadır; Microsoft, Sony, Samsung veya LG ile resmî bir bağı
yoktur. Oyunların kendi altyazıları okunur, konsol veya oyun dosyaları değiştirilmez.
