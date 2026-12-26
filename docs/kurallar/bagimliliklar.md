# Bağımlılıklar

`python-dateutil` (RRULE), `pytest`, ve `tzdata`.

`tzdata` Windows'ta **zorunlu**: işletim sisteminin IANA veritabanı yok, stdlib
`zoneinfo` onsuz `ZoneInfoNotFoundError` veriyor. Kaldırma.

`icalendar` Faz 2 ile eklendi (`.ics` ayrıştırma).

`pywebview` masaüstü penceresi için eklendi (kullanıcı onayıyla). Yanında
`pythonnet`, `clr_loader`, `cffi`, `bottle`, `proxy_tools` geliyor. Windows'un
KENDİ WebView2 bileşenini kullanıyor: uygulamaya tarayıcı motoru gömülmüyor,
bu yüzden `.exe` 15 MB'tan ~20 MB'a çıkıyor, 150 MB'a değil.

`cryptography` Wi-Fi eşleştirme için eklendi (Arda onayıyla, v1.9.0). Gerekçe:
stdlib'de kendi imzalı sertifika ÜRETİMİ yok ve kendi X.509/ECDSA kodumuzu yazmak yanlış
olurdu. Yalnızca `senkron/wifi.py::sertifika_uret` içinde ve fonksiyonun İÇİNDEN import
edilir: açılış ve geri kalan modüller onsuz da yüklenir. Başka yerde kullanma (TLS, parola
saklama vb. için yeni bir ihtiyaç doğarsa önce sor).

QR kodu için `ui/static/qrcode.js` = **qrcode-generator 1.4.4** (Kazuhiko Arase, MIT; npm
paketinden DEĞİŞTİRİLMEDEN, sha256 `18ae399f81182bc9de916e9c77b195df20cc58d6f2d55a62b085a299f1bf1780`,
lisans başlığı dosyanın başında). Bağımlılık değil, tek dosya, satır içi betik yok. Elle QR
kodlayıcı YAZMA; kütüphaneyi güncellersen QR'ı bir çözücüyle yeniden doğrula (sınama yöntemi:
kural 101). Yalnız ASCII bayt kipinde kullanılıyor (bağlantı öyle); Unicode metin için kullanma.

Yeni bağımlılık eklemeden önce gerekçelendir ve önce sor.
