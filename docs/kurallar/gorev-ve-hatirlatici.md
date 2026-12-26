# Görevler ve hatırlatıcı

[AGENTS.md](../../AGENTS.md) §3'ün parçası. Kural numaraları kodda ve testlerde geçiyor: yeniden numaralama. Yeni kural bir sonraki
boş numarayı alır (bütün konu dosyalarında ortak sayaç, son numara: 110). Her kuralın testi var;
test kırmızıya dönerse testi değil kodu düzelt.

22. **Ölçüt "ne kadar geciktik" değil, "etkinlik hâlâ güncel mi".**
    `fire_at <= now` VE `occurrence.end > now`. Uygulama bir hafta kapalı
    kalıp açıldığında geçmiş bildirim seli olmasın, ama 5 dakika sonra
    başlayacak toplantı yine bildirilsin diye.
23. **`mark_fired` bildirimden ÖNCE çağrılır ve dönüş değeri KONTROL EDİLİR.**
    `due_reminders`'ın elemesi tek başına yetmez: iki `remind` süreci aynı anda
    çalışıyorsa ikisinin de anlık görüntüsü bayattır. İkinci hat
    `reminder_fired` UNIQUE kısıtı. Sıra da bilinçli: çöküşte nadiren bir
    bildirimi kaçırmak, kullanıcıyı bildirim döngüsüne sokmaktan yeğdir.
24. **Otomatik başlatma KURULMAZ.** Başlangıç klasörü kısayolu / Görev
    Zamanlayıcı kaydı sistem düzeyinde değişiklik. Komut README §9'da; kurmak
    kullanıcının kararı, kendi başına yapma.

<!-- numara atlıyor: listeyi böl -->

67. **Görev takvim etkinliği DEĞİL; saat blokta durur.** Plan üç hâl (plansız /
    gün / saat), ikisi birden olamaz (model + `CHECK`). Saat planlı görevin
    saati `tasks`'ta değil bağlı etkinlikte: bloğu sürüklemek tekrarsız
    etkinlikte de override yazıyor, etkinlik satırı DEĞİŞMİYOR. Bu yüzden
    görevin geçerli saatini `Repo.task_slots` okur (override'ı hesaba katar);
    `events.start_utc`'e bakmak sürüklenmiş bloğun eski saatini verir. Listeden
    yeniden planlama eski override'ı siler (hayalet kalmasın).
68. **Saatsiz görev ızgarada HİÇ görünmez**, tüm gün şeridi dahil. Kullanıcının
    kararı ("bugün yapabilirim" bir randevu değil). Görev bloğu tekrarlı ya da
    tüm gün OLAMAZ (`update_event`/`add_task` reddeder): tüm gün bloğu şeride
    düşüp bu kuralı çiğnerdi, tekrarlıda "tamamlandı" hangi örnek için olurdu.
69. **Başlık/not görev ↔ blok İKİ YÖNLÜ eşit** (`update_task` bloğu, `update_event`
    görevi günceller): panelde bloğun adı değişince liste ayrışmasın. Bloğu
    silmek görevi silmez (`ON DELETE SET NULL` → plansız), görevi silmek
    (`delete_task`) bloğu siler. Takvim silinirse blok gider, görev kalır.
70. **`update_task` yalnızca başlık/not yazar**; plan ve tamamlanma AYRI
    yöntemler (`plan_task_day/slot`, `clear_task_plan`, `set_task_done`): tüm
    `Task`'ı yazan bir güncelleme bayat nesneyle planı sessizce geri alırdı.
    `PATCH /api/tasks` gövdedeki HER ŞEYİ yazmadan önce doğrular; `POST` plan
    yazımı patlarsa görevi geri siler (yarım görev kalmaz).
71. **Hatırlatıcı süzgeci yalnızca daemon'da**: `all_reminders(exclude_done_tasks=
    True)`. Arayüz ÇAĞIRMAZ (tamamlanmış bloğun panelinde hatırlatıcılar
    görünmeli); görev yeniden açılırsa bildirim geri gelir.
72. **`.ics`**: `parse_ics` VTODO'yu ATLAR (eski sözleşme ve testi duruyor);
    görevleri `parse_ics_tasks` okur ve `import_ics` etkinliklerden SONRA
    yazar (blok önce kayıtlı olmalı). Saat planlı görevin VTODO'su bloğun
    VEVENT'ine `X-TAKVIM-BLOK-UID` ile bağlanır; bulunamaz/tekrarlı/dolu ise
    DUE'daki gün planına düşer (veri kaybı yok). `DUE:...Z` yerel güne
    çevrilir. Var olan UID'ye DOKUNULMAZ (görevlerde SEQUENCE yok). Test
    dosyası yazarken `write_text` Windows'ta `\r\n`'yi bozar: `write_bytes`.
73. **Hızlı ekleme `görev:` öneki iki nokta İSTER** ("görev toplantısı yarın
    10:00" bir etkinlik başlığı olabilir). Zaman ayrıştırması etkinlikteki
    AYNISI ama anlam farklı: zaman yok = plansız (etkinlikte tüm gün),
    yalnız tarih = gün planlı, saat = saat planlı. Tekrarlı ve başlıksız
    metin reddedilir. `POST /api/tasks`'ta `title` verilmişse `text` yok sayılır
    (AGENTS 44'ün görevdeki karşılığı).
74. **Arayüz**: listeden ızgaraya sürükleme HTML5 sürükle-bırak, ızgaradaki blok
    sürüklemesi işaretçi olayları: karışmasın diye ayrı. Karşılama perdesi
    görevi "bir şey eklendi" sayar (perde ızgarayı örtüyor, ilk görev
    sürüklenemezdi). Görev bloğu Ctrl+C/X/D'de reddedilir (`panoyaKopyala` tek
    kapı; kopya görevsiz etkinlik olurdu). Görev listesi <1040 px'te gizli.

<!-- numara atlıyor: listeyi böl -->

78. **Hatırlatıcı dili HER TURDA çözülür, tetiklenme kayıtları budanır.**
    `run_forever`/`run_once` `dil`i metin ya da argümansız çağrılabilir olarak
    alır (`_dil_coz`); uygulama içi thread ve `python -m remind` ayar dosyasını
    okuyan çağrılabilir verir, böylece Ayarlar'dan dil değişince bildirim dili
    hemen uyar (eskiden `.exe`'de hep Türkçeydi). `Repo.prune_fired` kaydı
    YALNIZCA örneğin başlangıcı VE bitişi sınırdan eskiyse siler: yalnızca
    başlangıca bakmak, 40 gün süren bir etkinliğin kaydını silip her gün aynı
    bildirimi getirirdi. `run_forever` budamayı başta bir kez, sonra günde bir
    yapar (`_temizlik`); hatası döngüyü öldürmez.
