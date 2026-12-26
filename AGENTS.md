# AGENTS.md — Takvim projesi

Yerel-öncelikli, tek kullanıcılı, çevrimdışı masaüstü takvim. Kapsam ve gerekçeler
[README.md](README.md), sürüm geçmişi [CHANGELOG.md](CHANGELOG.md), görünüm [DESIGN.md](DESIGN.md).

## 1. Ortam

Windows 11, PowerShell 5.1 (`&&` çalışmaz, `;` kullan). Sistem Python'unu değil hep
`.venv\Scripts\python.exe` kullan: sistemdekinde `python-dateutil` yok, exe hatasız derlenir ama açılmaz.

```powershell
# testler
.\.venv\Scripts\python.exe -m pytest
# tek dosya
.\.venv\Scripts\python.exe -m pytest tests/test_store.py
# kurulum (.venv yoksa önce: python -m venv .venv)
.\.venv\Scripts\python.exe -m pip install -e ".[dev,build]"
# exe derle, sonra dene
.\.venv\Scripts\python.exe -m PyInstaller takvim.spec --noconfirm --clean
.\.venv\Scripts\python.exe scripts\exe_duman.py --exe dist\Takvim.exe
```

- **Gerçek veri `%LOCALAPPDATA%/Takvim/takvim.db`.** Testte ve denemede kullanma: `:memory:` ya da `--demo`.
- Uygulama kendi penceresinde açılır (pywebview + WebView2). Tarayıcıda açmak için `--tarayici`,
  arayüzsüz için `--no-browser`.
- Kullanıcı yayımlanan sürümü `%LOCALAPPDATA%/Programs/Takvim/Takvim.exe`'den açıyor. Kod değişince o exe eski
  kalır; derlemeden "kullanıcıda çalışıyor" deme. Yerel derleme `dist/Takvim.exe`'ye çıkar.
- Sürüm çıkarma adımları: `docs/kurallar/surum.md`.
- Bağımlılık eklemeden önce sor. Var olanların gerekçesi: `docs/kurallar/bagimliliklar.md`
  (`tzdata` Windows'ta zorunlu, kaldırma).

## 2. Mimari kuralı

```
core/       saf mantık: DB, dosya, ekran bilmez
store/      kalıcılık (SQLite)
ics/        içe/dışa aktarma
senkron/    telefonla senkron (dosya ve Wi-Fi)
guncelleme/ otomatik güncelleme
remind/     hatırlatıcı arka plan süreci
ui/         arayüz (masaüstü penceresi + yerel http.server)
```

**`core/` diğer paketlerin hiçbirini import etmez.** Tersi serbest.

## 3. Bozulmaması gereken davranışlar

110 numaralı kural, konu dosyalarında. Her biri gerçek bir hatayı önlüyor. **Bir alana dokunmadan
önce o alanın dosyasını oku.** Kuralın testi kırmızıya dönerse testi değil kodu düzelt. Numaralar
kodda ve testlerde geçiyor: yeniden numaralama, yeni kural sona eklenir.

| Dokunduğun yer | Oku |
|---|---|
| `core/`, `store/`, `ics/`, hızlı ekleme, arama, yedek | `docs/kurallar/veri-ve-tekrar.md` |
| `ui/server.py`, `ui/static/`, klavye, tema, tatiller | `docs/kurallar/arayuz-ve-sunucu.md` |
| `ui/pencere.py`, tepsi, `takvim.spec`, exe, açılış | `docs/kurallar/pencere-ve-paketleme.md` |
| Görevler, `remind/` | `docs/kurallar/gorev-ve-hatirlatici.md` |
| `senkron/` | `docs/kurallar/senkron.md`, `docs/senkron.md`, `docs/senkron-wifi.md` |
| `guncelleme/` | `docs/kurallar/guncelleme.md`, `docs/guncelleme.md` |

Her işte geçerli olanlar:

- Tekrarlar etkinliğin kendi saat diliminde genişletilir, UTC'de değil (1). Bir gün 24 saat olmayabilir (13).
- Zamanlar DB'de sabit genişlikte UTC metnidir, mikrosaniyesiz (8).
- Uygulanmış migration değiştirilmez, yenisi eklenir; `schema.sql` de güncellenir (11, 12).
- Örnek değiştirirken API'ye `series_slot_utc` gider, `start_utc` değil (21).
- Ana sunucu tek thread'lidir (16). Yazan isteklerde kaynak, bütün isteklerde `Host` denetlenir (40, 77).
- Otomatik başlatmayı kendin kurma (24). Kullanıcı seçmeden ağ isteği atılmaz (102).
- Yeni görünen metni `ui/static/i18n.js`'te iki dile de yaz. Sunucu yanıtındaki `error` alanını değiştirme.

## 4. Kasıtlı kararlar, hata sanıp düzeltme

- 31 Ocak + `FREQ=MONTHLY` Şubat'ı atlar (RFC 5545). "Ayın son günü" için `BYMONTHDAY=-1`.
- Aralıklar yarı açıktır, `[start, end)`: bitişi pencere başına denk gelen etkinlik içeride sayılmaz.
- `all_day` doğrulaması UTC süresine değil yerel gece yarısına bakar.
- Occurrence için DB'de önbellek tablosu yok. Bellekteki kural kümesi önbelleği ayrı (66).
- `core/` içindeki `rdate`/`exdate` tuple'dır, list değil.
- Hızlı ekleme İngilizce arayüzde de Türkçe cümle bekler.
- Bilinen sınır: `DTSTART`'tan önceki `RDATE` aday sorgusunda bulunamaz. Gerçek veride çıkarsa
  `events`'e `series_start_utc` ekleyen bir migration yaz, sessizce geçme.

## 5. Kod ve test

- Yorumlar, docstring'ler, test adları ve tanımlayıcılar Türkçe; dokunduğun dosyanın adlandırmasına uy.
- Public fonksiyonda tip ipucu ve kısa docstring. Yorum neden yapıldığını anlatır.
- Modeller frozen dataclass, doğrulama `__post_init__` içinde. `core/` fonksiyonları saf.
- Her davranışa ayrı test. Kritik yolda satırı kasten bozup testin düştüğünü gör; dosyayı `finally`
  ile geri yükleyen bir betik kullan.

## 6. Çalışma tarzı

- Yeni özellikten önce sor. Kapsam dışı listesi README §1'de.
- Testlerin tamamı geçmeden "bitti" deme, `pytest` çıktısını göster. Yapamadığını söyle.
- Başlamadan `git status` temiz mi bak, bitince anlamlı bir commit bırak.
- Büyük dosyayı heredoc ile yazma (~8 KB'da kesiliyor), dosya yazma aracını kullan. Ters eğik çizgi
  yazdıysan sonucu `repr` ile doğrula.
- Biten işi buraya değil CHANGELOG'a yaz.
