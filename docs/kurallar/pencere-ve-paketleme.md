# Pencere, tepsi, açılış ve paketleme

[AGENTS.md](../../AGENTS.md) §3'ün parçası. Kural numaraları kodda ve testlerde geçiyor: yeniden numaralama. Yeni kural bir sonraki
boş numarayı alır (bütün konu dosyalarında ortak sayaç, son numara: 110). Her kuralın testi var;
test kırmızıya dönerse testi değil kodu düzelt.

25. **Konsol çıktısı `errors="replace"` ile yapılandırılıyor**
    (`core/console.py`). Windows konsolu cp1254; basılamayan tek bir karakter
    `UnicodeEncodeError` fırlatır ve uzun yaşayan hatırlatıcı döngüsünü
    öldürebilir. Bir etkinlik başlığı yüzünden hatırlatıcının susması kabul
    edilemez.
26. **İlk açılışta varsayılan takvim açılır** (`varsayilan_takvim_saglat`).
    Takvim yoksa hızlı ekleme reddediyor ve kullanıcı hiçbir şey yapamıyor.
27. **`takvim.spec` içindeki `datas` listesi kritik.** `ui/static/*` ve
    `store/migrations/*.sql` DOSYA olarak okunuyor; PyInstaller yalnızca
    import edilen modülleri topluyor. Yeni bir veri dosyası eklersen
    spec'e de ekle, yoksa `.exe` açılır ama boş sayfa gösterir.
28. **Tarayıcı soket BAĞLANDIKTAN sonra açılır** (`serve(..., on_ready=)`).
    Önce açılıyordu ve hızlı makinede "siteye ulaşılamıyor" çıkıyordu --
    son kullanıcı için bu "uygulama çalışmıyor" demek.
29. **Port sondası BAĞLANARAK yapılır, bind ile DEĞİL.** Windows'ta
    `SO_REUSEADDR`, Unix'in aksine dinlenen bir porta bind etmeye de izin
    veriyor; bind sondası dolu portu "boş" sanıyordu.

<!-- numara atlıyor: listeyi böl -->

32. **`webview.start()` ANA THREAD'de çalışır ve pencere kapanana kadar
    DÖNMEZ.** Bu yüzden HTTP sunucusu arka plan thread'ine taşındı ve `Repo`
    `check_same_thread=False` ile açılıyor. Sunucu hâlâ TEK THREAD'li (kural
    16 duruyor); değişen tek şey o tek thread'in artık ana thread olmaması.
    `make_server()` doğrudan çağrılıyor ki pencere kapanınca `shutdown()`
    edilecek bir tutamak elimizde olsun.
33. **`webview.settings["ALLOW_DOWNLOADS"] = True` ŞART.** pywebview
    indirmeleri varsayılan olarak İPTAL ediyor. Kapalıyken "Dışa aktar"
    düğmesi hiçbir şey yapmıyor: ne dosya, ne hata, ne mesaj. Ölçüldü:
    açıkken Windows'un kendi "Farklı Kaydet" penceresi çıkıyor.
34. **`private_mode=True` ile `storage_path` BİRLİKTE VERİLMEZ.** O bileşimde
    pywebview verilen klasörü `shutil.rmtree` ile SİLİYOR. Kod bu yüzden
    ikisini birbirinin tersi olarak kuruyor.
35. **Pencere ölçüsü `closing` olayında okunur, `closed`'da DEĞİL.** `closed`
    anında pencere yok olmuş oluyor ve `pencere.width` hata veriyor. `closing`
    senkron çalışıyor; oradan `False` DÖNDÜRME, kapanmayı iptal eder.
36. **Küçültülmüş başlatma stiline karşı `shown` olayında `restore()`.**
    Kısayol süreci "küçültülmüş" stille başlatabiliyor (eski sürümde konsol
    göze batmasın diye böyle kurulmuştu) ve o stil uygulama penceresine de
    uygulanıyor: kullanıcı tıklıyor, ekranda hiçbir şey açılmıyor. Gerçekten
    yaşandı; kısayolu düzeltmek yetmez, kopyalanan kısayol aynı tuzağa düşer.
37. **WebView2 yoksa pywebview İSTİSNA ATMAZ**, sessizce eski Internet
    Explorer motoruna düşüp bembeyaz bir pencere gösterir. Bu yüzden
    `pencere_ac()` en başta kayıt defterinden sürümü soruyor ve yoksa kendisi
    `RuntimeError` fırlatıyor — ancak o zaman tarayıcı geri düşüşü çalışıyor.
38. **Geri düşüş yalnızca pencere GÖRÜNMEDEN önceki hatalar için.**
    `webview.start()` pencerenin tüm ömrü boyunca bloklar; onu saran
    `except` kapanış hatalarını da yakalar ve kullanıcı uygulamayı
    kapattıktan sonra karşısında bir tarayıcı sekmesi bulurdu.
39. **Tek örnek: mutex + SÜREÇ NUMARASI.** Pencereyi yalnızca başlıktan
    aramak yanlış pencereyi öne alıyor: veri klasörünün adı da "Takvim" ve
    Explorer'da açılınca pencere başlığı da tam olarak "Takvim" oluyor.

<!-- numara atlıyor: listeyi böl -->

41. **pywebview'in WebView2 DLL'lerini ELLE EKLEME.** Paket kendi PyInstaller
    hook'unu getiriyor (`webview/__pyinstaller/hook-webview.py`) ve
    `webview/lib` + `webview/js` klasörlerini topluyor; elle eklemek mükerrer
    dosya üretir.
42. **`console=False` ile `stdout`/`stderr` None oluyor.** `takvim_app.py`
    bunları `%LOCALAPPDATA%/Takvim/takvim.log` dosyasına yönlendiriyor:
    penceresiz uygulamada kullanıcıya "ekranda ne yazıyordu" diye
    soramıyoruz. Aynı sebeple hatırlatıcının PowerShell toast'ı
    `CREATE_NO_WINDOW` ile çalışıyor — yoksa her bildirimde siyah bir konsol
    çakıyor.

<!-- numara atlıyor: listeyi böl -->

60. **`--no-browser` tek-örnek kilidini ALMAZ.** Penceresiz arka plan
    kopyası (otomatik başlatma) kilidi tutarsa kısayol tıklaması "zaten
    açık" deyip kapanır — öne alınacak pencere olmadığı hâlde. Arka plan
    kopyaları birbirini engellemez (`reminder_fired` UNIQUE + `bos_port_bul`).
61. **Pencere arama gizli pencereyi de bulur.** Tepsideyken uygulama penceresi
    YOK; yerinde görünmez "Takvim" başlıklı boş bir form var (kural 83) ve
    ikinci tık onu bulmalı: yalnızca görünürleri listelemek tıkı boşa düşürür.
    Öne alırken önce `SW_SHOW`, sonra `SW_RESTORE` (tek komut iki hâli kapsamıyor).

<!-- numara atlıyor: listeyi böl -->

80. **Açılışta bozukluk `Repo.open`'DAN ÖNCE, salt okunur denetlenir**
    (`ui/kurtarma.py::bozuksa_kurtar`): açılış migration çalıştırıp hemen yedek
    alıyor, ikisi de bozuk dosyaya dokunmamalı. Kurallar, hepsinin testi
    (`tests/test_bozuk_veritabani.py`) mutasyonla doğrulandı:
    - **Kilit bozukluk SAYILMAZ** (`OperationalError` → None). Arka plan kopyası
      yazarken sağlam dosyayı kenara almak verinin yarısını yedekte bırakırdı.
    - **Soru yalnızca pencereli açılışta.** `--no-browser` (otomatik başlatma)
      kullanıcının karşısında olmayabilir: hiçbir şeye dokunmadan, kısayoldan
      açmasını söyleyen bir hatayla durur.
    - **Bozuk dosya SİLİNMEZ**, `bozuk-takvim-<zaman>.db` olarak kenara alınır
      (yedekten sonra girilmiş veri içinde olabilir). `-journal`/`-wal`/`-shm`
      eşleri de taşınır: yerinde kalan sıcak günlük yeni dosyaya "geri alma"
      diye uygulanıp onu bozardı.
    - **Yedek önce geçici ada kopyalanıp yeniden doğrulanır**, bozuğa ancak
      sonra dokunulur. En yeni yedeğe körü körüne güvenilmez
      (`son_saglam_yedek` her adayı denetler): bu koruma gelmeden önceki
      sürümler bozuk kopyayı yedeklemiş olabilir.
    - Diyaloglar tkinter (`takvim.spec` hiddenimports; pencere henüz yok,
      WebView2'ye dayanılamaz). Testlerde `sor`/`bildir` dışarıdan veriliyor.

<!-- numara atlıyor: listeyi böl -->

82. **Release, derlenen exe'yi `scripts/exe_duman.py` ile çalıştırır**, SHA256 ve
    attestation'dan ÖNCE: bozuk exe'ye özet üretilmesin. Geçici bir veritabanıyla
    açıp sürümü (etiket = `ui/surum.py` = exe'nin bildirdiği), paketlenmiş arayüz
    dosyalarını, şemayı, açılış yedeğini, yazma + `.ics` dışa aktarmayı ve
    gerçek `%LOCALAPPDATA%\Takvim\takvim.db`'ye dokunulmadığını sınar. Geçici DB
    BİR ÖNCEKİ şemada (içinde bir takvimle) önceden kurulur: boş dosya "yeni
    kurulum" sayılıp yedeklenmez; yedeğin migration'dan ÖNCE alındığı (yedek
    `user_version` = önceki şema) ve verinin yükseltmede korunduğu ancak böyle
    görünür. Tek dosyalık exe önyükleyici + asıl süreç: kapatırken `taskkill /T` (yalnızca
    önyükleyiciyi öldürmek portu açık bırakır). Ayarlar kutusundaki günlük yolu
    (`ui/server.py::gunluk_yolu`) `takvim_app._gunluk_yolu` ile aynı olmalı (testi
    var); oradan import edilmiyor, çünkü `takvim_app` günlüğü `ui`'den önce bağlıyor.
83. **Tepsiye inmek pencereyi GİZLEMEZ, KAPATIR** (`pencere_ac` döngüsü,
    `_tepside_bekle`). Gizli bir WebView2 ~170 MB tutuyordu (ölçüldü: tepside toplam
    241 → 72 MB); düşük bellek hedefi yalnızca 14 MB kazandırdı, `TrySuspendAsync`
    gizli formda hata verdi. Pencere kapanınca `webview.start()` döner, simgeyi
    `Application.Run()` pompalar; "Aç" döngüyü bitirir ve pencere yeniden
    kurulur (pywebview aynı süreçte ikinci `start`'ı destekliyor, denendi).
    `closing` kapanışı ASLA iptal etmez. İkinci kısayol tıkı için tepside görünmez
    (ekran dışı, 1x1, görev çubuğunda yok) "Takvim" başlıklı bir form tutulur;
    `pencereyi_one_al` onu gösterince `VisibleChanged`/`Activated` "Aç" sayılır.
    "Arka planda çalışıyor" balonu yalnızca ilk inişte (`Tepsi.kur(baloncuk=)`).
