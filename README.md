# Discord Açık Artırma / Görsel Kapmaca Botu

Bu proje, `discord.py`, `SQLite` ve `OpenCV` kullanılarak geliştirilmiş bir Discord botudur. Kayıt olan kullanıcılara belirli aralıklarla bulanıklaştırılmış/pikselleştirilmiş görseller gönderir ve **"Al!"** butonuna basarak görseli kapmalarını sağlar.

## Özellikler

- **Kullanıcı Kaydı (`!start`):** Kullanıcıları veritabanına kaydeder ve sistem hakkında bilgilendirir.
- **Görsel Sansürleme (`hide_img`):** `img/` klasöründeki orijinal görselleri bulanıklaştırıp pikselleştirerek `hidden_img/` klasörüne kaydeder.
- **Zamanlanmış Görev (`@tasks.loop`):** Kayıtlı kullanıcılara periyodik olarak özel mesaj (DM) üzerinden gizlenmiş görsel ve **"Al!"** butonu gönderir.
- **Etkileşim & Kazanan Kaydı:** Butona tıklayan kullanıcıyı `winners` tablosuna kaydeder ve orijinal görseli gönderir.

## Proje Yapısı

```text
├── bot.py          # Discord bot komutları, zamanlanmış görev ve buton etkileşimleri
├── logic.py        # SQLite veritabanı yönetimi ve OpenCV görsel gizleme fonksiyonu
├── config.py       # Bot TOKEN ve DATABASE yolu ayarları (oluşturulmalı)
├── img/            # Orijinal (açık/sansürsüz) ödül görselleri
└── hidden_img/     # Otomatik oluşturulan bulanık/pikselleştirilmiş görseller