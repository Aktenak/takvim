# Telefonla senkron

[AGENTS.md](../../AGENTS.md) §3'ün parçası. Kural numaraları kodda ve testlerde geçiyor: yeniden numaralama. Yeni kural bir sonraki
boş numarayı alır (bütün konu dosyalarında ortak sayaç, son numara: 110). Her kuralın testi var;
test kırmızıya dönerse testi değil kodu düzelt.

**Senkron dosyası (v1.8.0):** Biçim ve birleştirme kuralları `docs/senkron.md`'de (mobil uygulama aynı belgeyi
uyguluyor); aşağıdakiler masaüstü tarafının kararları, hepsinin testi mutasyonla
doğrulandı (`tests/test_senkron*.py`).

**Wi-Fi eşleştirme (v1.9.0):** Protokol ve tehdit modeli `docs/senkron-wifi.md`'de (bağlayıcı; çelişki çıkarsa belgeyi sessizce
düzeltme, sor). Hepsinin testi mutasyonla doğrulandı (`tests/test_senkron_wifi.py`,
`tests/test_ui_wifi.py`).

84. **Biçim tek kaynaktan: `docs/senkron.md`.** Kural/biçim değişince belge,
    `senkron/` ve uyum fixture'ı birlikte güncellenir: fixture
    (`docs/senkron-ornek.takvimsync` + `senkron-ornek-olusumlar.json`) elle
    yazılmaz, `scripts/senkron_ornek_uret.py`'den çıkar; `test_senkron_ornek.py`
    bayatlamayı yakalar. Dosya `version`'ı bilinenden büyükse içe aktarma reddeder.
85. **Mezar taşı ve `updated_at` TETİKLEYİCİDE (006), Repo kodunda değil.** Takvim/
    etkinlik/görev silmenin her yolu (takvimin CASCADE'i dahil) `silinenler`'e yazılır,
    aynı uid yeniden eklenince (geri alma, içe aktarma) kayıt silinir; override ve
    hatırlatıcı değişince etkinliğin `updated_at`'i 'şimdi' olur. Yeni bir silme yolu
    eklersen elle `INSERT INTO silinenler` YAZMA, tetikleyici zaten yakalıyor.
    `restore_last_deleted` `updated_at`'i şimdiye çeker (eski değer kalırsa diğer
    cihazdaki silme kazanır). `schema.sql`'deki tetikleyici metni migration'la AYNI
    olmalı (`test_migrations` tetikleyicileri de karşılaştırır). `calendars.uid`
    sütunu NULL'a açık (ALTER NOT NULL ekleyemez) ama `trg_takvim_ekle_doldur` her
    INSERT'e uid verir; Repo'yu atlayan INSERT (yedek testleri) uid'siz kalmaz.
86. **İçe aktarma TEK transaction'dır ve zaman damgasını DOSYADAKİ değere sabitler**
    (`senkron/ice.py`). Tetikleyiciler 'şimdi' yazdığı için her yazımdan SONRA kaydın
    `updated_at`'i, mezar taşının `deleted_at`'i dosyadakine çekilir; yoksa içe
    aktarılan kayıt 'şimdi' damgalı olup bir sonraki dosyada hep "yerelden yeni"
    görünürdü (idempotency kırılır, silme cihazlar arasında sonsuza yankılanır).
    `ice.py` ham SQL yazar (Repo `updated_at`'i/mezar taşını bilmiyor) ve
    `store.repo`'nun `_event_ekle`/`_event_guncelle`/`_tx` yardımcılarını kullanır:
    `series_end` bütçesi (kural 65) ve `sequence` aynı yerden gelsin.
87. **Dosya önce SAF ayrıştırılır; tek bozuk kayıt TÜM dosyayı reddeder**
    (`SenkronHatasi`: `senkron_bozuk` / `senkron_surum_yeni`, sunucuda kodlu 400).
    Kayıt kayıt atlamak yarım birleşmiş veritabanı demek, ikinci içe aktarma
    farklı sonuç verirdi. Reddedilenler: sabit genişlikli UTC dışı zaman, `#rrggbb`
    olmayan renk (54), tekrarlayan uid, hem `plan_day` hem `event_uid` dolu görev,
    çok yoğun RRULE (65), geçersiz tzid, ÇÖZÜLEMEYEN RRULE (sınırsız bozuk kural series_end'de
    çözülmüyordu; içeri girse `expand()` her görünümde patlardı), yalnız vekil karakter (UTF-8'e
    yazılamaz), 10 yıldan büyük hatırlatıcı (`MAKS_HATIRLATICI`; SQLite/timedelta taşması). Takvim adı
    kırpılır, rdate/exdate tekilleştirilir (mobil model de öyle; yoksa iki cihaz sonsuza dek ayrışır).
    Sayaçta tek istisna: takvimi yerelde olmayan
    etkinlik (yetim) `skipped`, dosya reddedilmez.
88. **Karşılaştırmalar KESİN (`>`), eşitlikte kayıt kalır.** Güncelleme yalnızca
    dosyadaki `updated_at` kesin yeniyse; silme yalnızca `deleted_at` kesin yeniyse;
    canlanma mezar taşı kayıttan kesin yeni DEĞİLSE (yani eşitlikte canlanır).
    docs/senkron.md eşitlikte "kayıt kalır" diyor ama canlanma için parantez içinde
    "`>`" yazıyor; veri kaybetmeme ilkesine göre eşitlikte canlanma seçildi (belge
    değiştirilmedi, mobil de aynısını yapmalı). Zamanlar saniye hassasiyetli: aynı
    saniyedeki düzenleme ve silmede düzenleme kazanır. Dosyada mezar taşı kayıttan
    yeniyse canlı kayıt hiç yazılmaz (ekle-sonra-sil yok).
89. **Hatırlatıcılar FARKLA güncellenir, override'lar sil-yeniden-ekle.** Hatırlatıcıyı
    silip yeniden eklemek `reminder_fired`'i CASCADE ile silerdi: değişmeyen
    hatırlatıcı bu hafta ötmüş örnekler için yeniden öterdi (kural 23).
90. **Silmeler sırası: görev → etkinlik → takvim**, hepsi görev/etkinlik/takvim
    yazımından SONRA. Etkinlikler kendi zamanlarıyla ayrı silinir, takvimin
    CASCADE'iyle gidenler takvimin `deleted_at`'ini taşır. Takvim silme, içindeki
    daha yeni değiştirilmiş etkinlikleri de götürür (belge böyle: karşılaştırma
    yalnızca takvim kaydına bakar). Silinen kaydın mezar taşı yerelde yoksa da
    taşınır (üçüncü cihaza ulaşsın); mezar taşları budanmaz.
91. **Takvim ad eşleşmesi `casefold()` + kırpma**: uid bulunamazsa aynı adlı yerel
    takvim uid'ini dosyadakine çevirerek benimsenir; dosyada kendi uid'iyle yer
    alan yerel takvim benimsenmez. `casefold` Türkçe İ/ı'yı eşlemez ("İş" ≠ "Iş").
92. **Görev bağlantısı savunmalı**: `event_uid` yerelde yoksa, tekrarlı/tüm gün bir
    etkinliği gösteriyorsa (68) ya da blok başka bir göreve bağlıysa (`UNIQUE`)
    görev plansıza döner, dosya reddedilmez.
93. **Arayüz**: Ayarlar'da `tur: "dugmeler"` alanı (`modalForm`); dışa aktarma `.ics`
    ile aynı yoldan (indirme, kural 33), içe aktarma gizli `#senkron-dosya`. Dosya
    seçici `await`'lerden ÖNCE açılır (kullanıcı etkileşimi eskirse tarayıcı
    reddeder). Önizleme (`dry_run`) YOK: yazmadan önce tek onay, sonra sayılı özet.
    Cihaz kimliği veri klasöründeki `cihaz.json`'da (`ayarlar.json`'a konmadı: ayar
    testleri sözlüğün tamamına kilitli). Cihaz saatleri farklıysa "son yazan"
    yanılabilir; belge bu sınırı kabul ediyor.
94. **Güvenilmeyen dosya (v1.8.0 incelemesi, `guvenlik/incelemeler/v1.8.0.md`)**, hepsinin
    testi mutasyonla doğrulandı:
    - **Uzak DTSTART'lı sık seri** (`core/recurrence.py::_ankraj`): dateutil pencereye kuralı
      DTSTART'tan tek tek yürüyerek varıyor; yıl 1'den `FREQ=HOURLY` görünüm başına 37 sn,
      geçen aydan `FREQ=SECONDLY` 46 sn tutuyordu (`_MAKS_ORNEK` yalnız DÖNEN örnekleri
      kırpıyor, pencere ÖNCESİNİ değil). Izgarası sabit birimli (saniye..hafta), COUNT'suz,
      tek kurallı serilerde `expand` ve `_is_instance` kuralı pencerenin 2 adım gerisindeki
      ızgara noktasından başlatır (tek kullanımlık küme, kural 66 önbelleğine girmez). Aylık/yıllık
      ve COUNT'lu kurallar DTSTART'tan yürümeye devam eder (ay/yıl uzunluğu, sayaç). Sonucun
      ankrajsızla birebir aynı olduğunu `tests/test_tekrar_ankraj.py` karşılaştırır.
    - **İmkânsız BYMONTH/BYMONTHDAY** (`series_end` → ValueError, her giriş yolu: `.ics`,
      senkron, UI): günlük ve daha sık frekansta dateutil 9999'a kadar gün gün tarıyordu.
      Yalnız pozitif gün numaraları denetlenir; başka imkânsız kombinasyonlar (BYYEARDAY...) hâlâ
      yavaş olabilir (kabul edilen risk).
    - **RecursionError** (`ice_aktar` ve `_govde`): yüzlerce iç içe `[` yakalanmıyordu. Etkinlik
      başına en çok `MAKS_HATIRLATICI_SAYISI` (1000) hatırlatıcı.
    - **`GET /api/senkron/disa` kaynak denetimi** (`_kaynak_guvenli`): GET'in yan etkisi var
      (`cihaz.json`); `Sec-Fetch-Site: cross-site` reddedilir, adres çubuğu (`none`) geçer.
    - **Açılışta yedek migration'dan ÖNCE** (`ui/__main__.py::depoyu_ac`): kural 55 böyle
      diyordu ama `Repo.open` migration'ı önce çalıştırıyordu. Şemasız (yeni) dosya yedeklenmez.
95. **Sunucu yalnız seçilen özel IPv4'e bağlanır, `0.0.0.0`'a ASLA** ve yalnız kısa ömürlüdür
    (en çok 180 sn, tek oturum). Özel aralık `ozel_ip_mi`'dir (10/8, 172.16/12, 192.168/16,
    169.254/16); `ipaddress.is_private` KULLANMA: loopback ve 100.64/10'u da özel sayar. Testlerde
    loopback için TEK kanal var: `WifiOturumu(test_ipleri=...)` / `_TakvimSunucu.wifi_ayar` (yalnız
    testler ve `scripts/wifi_sunucu_dene.py --test-ip`); komut satırı/ayar dosyası/ortam değişkeni
    üzerinden erişilemez ve belirsiz adres (`0.0.0.0`) orada da reddedilir. Üretim yolunu gevşetme.
96. **Sertifika ve özel anahtar diske yazılmaz, yazılmak ZORUNDA kalan an en kısa tutulur.**
    `ssl` belleğten yükleyemediği için anahtar RASTGELE PAROLAYLA şifreli PEM olarak geçici
    dosyaya yazılır, `load_cert_chain` döner dönmez `finally` ile silinir (yükleme patlasa da).
    Parola hiçbir yere yazılmaz. ECDSA P-256, SAN = IP, 1 gün; TLS ≥ 1.2. Parmak izi = DER'in
    SHA-256'sı base64url dolgusuz (QR'daki `f`).
97. **Kimlik HER ŞEYDEN ÖNCE** (`_Istek._isle`): yetkisiz istek yol/metot ne olursa olsun 401 alır
    (404/405 yalnız doğrulanmış isteğe), her başarısızlık KAYNAK IP başına sayılır: bir IP 5.'de o oturum
    boyunca engellenir (bağlantısı yanıtsız kapanır; oturum ÖLMEZ, ağdaki biri tokensız 5 istekle
    eşleştirmeyi bozamasın), tüm IP'lerden toplam 50'de oturum kapanır. Kimliğin
    doğrulandığı `_kimlikli` BAYRAĞIYLA izlenir, `Expect` başlığına güvenilmez: HTTP/1.0 +
    `Expect: 100-continue` `handle_expect_100`'e hiç uğramaz. `Expect` akışı da sayılır, 100
    Continue yetkisiz ya da 16 MiB üstü gövdeye verilmez. Karşılaştırma `hmac.compare_digest`.
98. **Gövde sınırı başlıkta uygulanır.** `Content-Length` zorunlu (411; chunked de 411), 16 MiB
    üstü gövde OKUNMADAN 413. Reddedilen küçük (≤1 MiB) gövde okunup atılır, yoksa kapanan
    bağlantıda TCP sıfırlaması yanıtı ezer (kural 77'deki tuzağın aynısı; PUT testi yakaladı).
    Dosya doğrulaması `ice.dogrula` = `ice_aktar`ın doğrulayıcısı (derinlik/boyut/kayıt
    kuralları AYNI, RecursionError → 400); doğrulanmadan arayüze HİÇBİR şey gitmez.
99. **Onay olmadan yazılmaz.** POST doğrulanır → oturum `onay_bekliyor` → arayüz Birleştir/Reddet
    → yalnız onayda `ice_aktar`. Karar POST'un ALINDIĞI andan 60 sn bekler (408); oturumun kapanış süresi onay bitene kadar uzar;
    ret 403, süre 408, ikinci eşzamanlı POST `dogrula`dan ÖNCE 409 (CPU yedirmez); `isleniyor`
    fazında İptal yok sayılır. Doğrulamanın CPU bütçesi: en çok 20.000 etkinlik, sınırlı serilerin
    toplam 500.000 örneği (`ice.MAKS_ETKINLIK/MAKS_TOPLAM_ORNEK`, dosya içe aktarmayla ortak). Onay penceresi "Reddet" odağıyla açılır
    (`wifiOnayKutusu`): yanlışlıkla Enter veri birleştirmesin. Başarılı/reddedilen/zaman aşımına
    uğrayan POST'tan sonra oturum kapanır; geçersiz dosya (400) kapatmaz.
100. **Thread düzeni.** Eşleştirme sunucusu thread'li (`TCPServer`+`ThreadingMixIn`; `HTTPServer`
    DEĞİL: `server_bind` Windows'ta saniyelerce ters DNS bekliyor), çünkü POST 60 sn onay
    bekliyor. Ana sunucunun tek-thread kuralı (16) bozulmuyor: her istek `depo_ac()` ile KENDİ
    sqlite bağlantısını açıp kapatır (bellek DB'sinde ortak bağlantı, yalnız geliştirme). TLS
    el sıkışması kabul döngüsünde değil istek thread'inde (takılan istemci diğerlerini tutmasın);
    eşzamanlı bağlantı en çok 8, kaynak IP başına 2; kimliksiz bağlantının TOPLAM ömrü 10 sn (TLS dahil;
    soket-başı zaman aşımı damlatan istemciyi kesmez), kimlikli POST gövdesi toplam 30 sn
    (`_Istek._sayac_kur`). Geçici PEM silinemezse (virüs tarayıcısı) yutulur, çıkışta silinir. Yeni `baslat` eski oturumu kapatır (token'ı ölür); uygulama
    kapanışında `_TakvimSunucu.server_close` açık oturumu temizler. `bitir` önce token'ı öldürür
    (`faz="bitti"`), dinleyiciyi hemen arkasından kapatır.
101. **Günlük ve arayüz.** Günlük yalnız "oturum açıldı/kapandı, sonuç, istek sayısı" (`print`);
    token, IP, port, dosya içeriği ve istisna iletisi YAZILMAZ (`handle_error` yalnız sayar).
    Bağlantı (içinde token var) YALNIZ `POST /api/senkron/wifi/baslat` yanıtında döner; `durum`
    yoklaması dönmez. Uçlar yazan uçlarla aynı `Host` + `Origin`/`Sec-Fetch-Site` korumalarında,
    `durum` GET'i de dahil. QR her zaman siyah-beyaz (koyu temada da; temayı izleyen QR okunmaz),
    4 modül sessiz bölge, SVG DOM ile kurulur (satır içi betik/`innerHTML` yok). QR doğrulaması:
    tarayıcıda çizilen SVG → canvas → PNG → `zxing-cpp` (geçici venv) ile çözülüp
    bağlantı metniyle karşılaştırıldı (en kötü durum: 374 karakter, 85x85 modül, de çözüldü;
    projeye bağımlılık eklenmedi).
