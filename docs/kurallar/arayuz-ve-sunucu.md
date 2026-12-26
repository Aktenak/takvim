# Arayüz ve yerel sunucu

[AGENTS.md](../../AGENTS.md) §3'ün parçası. Kural numaraları kodda ve testlerde geçiyor: yeniden numaralama. Yeni kural bir sonraki
boş numarayı alır (bütün konu dosyalarında ortak sayaç, son numara: 110). Her kuralın testi var;
test kırmızıya dönerse testi değil kodu düzelt.

13. **Gün sınırları `başlangıç + 24 saat` DEĞİL.** DST gününde bir gün 23 veya
    25 saat sürer. `day_bounds()` her iki sınırı da `datetime.combine` ile kurar
    ve `dayMinutes` her gün için ayrı gönderilir. Tüm gün etkinliğinin BİTİŞİ de
    `başlangıç + event.duration` ile toplanmaz: `store/repo.py`'de (`put_override`,
    `task_slots`, `_seriyi_bol`) `core.recurrence._bitis` kullanılır, yoksa DST
    gününde bitiş gece yarısından kayar (`tests/test_dst_tum_gun_ag_kaynak.py`).

<!-- numara atlıyor: listeyi böl -->

15. **Kırpma `layout()`'tan ÖNCE.** Gece yarısını aşan etkinlik her güne
    kırpılıp öyle yerleştirilir; yoksa dünden sarkan blok ertesi sabahı boşuna
    daraltır. Kırpılmış blok ızgarada kesik çizilir ama panelde GERÇEK saatini
    gösterir (`startUtc`/`endUtc` orijinal kalır, yalnızca `startMin`/`endMin`
    kırpılır).
16. **Sunucu TEK THREAD'li.** `ThreadingHTTPServer` yaparsan sqlite3 bağlantısı
    "created in a thread can only be used in that same thread" hatası verir.
    Tek kullanıcıda eşzamanlılık kazandırmıyor; dönmek istersen
    `store.connect()`'e `check_same_thread=False` geçip erişimi kilitle.

<!-- numara atlıyor: listeyi böl -->

31. **Enter açıkça ele alınıyor** (`hizli-girdi` keydown -> `requestSubmit`).
    Tek girdili formda tarayıcının örtük submit davranışına güvenmiyoruz;
    yazıp Enter'a basınca hiçbir şey olmaması "uygulama bozuk" demek.
    Formda ayrıca görünür bir + düğmesi var.

<!-- numara atlıyor: listeyi böl -->

40. **Durum değiştiren isteklerde `Origin`/`Sec-Fetch-Site` denetimi.**
    Sunucu yalnızca 127.0.0.1'i dinliyor ama bu, kullanıcının tarayıcıda
    açtığı başka bir sayfanın buraya POST etmesini engellemiyor (CORS
    yalnızca YANITI okumayı engeller). Başlık hiç yoksa geçiyoruz: testler ve
    komut satırı araçları göndermiyor, saldırı yüzeyi tarayıcı.
    **Ağ kipi** (`--ag-erisimine-izin-ver`, loopback dışı bağlama): tarayıcı telefondan/başka
    makineden `http://<ağ-ip>:port` ile açtığı sayfanın Origin'i loopback olmadığı için eskiden her
    yazma 403 `kaynak_guvensiz` veriyordu. Artık yalnız bu kipte `Origin == "http://" + Host` kabul
    edilir ve Host bir IP olmalıdır (alan adı = DNS rebinding, 403) (sayfa bu sunucudan geldi demek); farklı Origin yine 403, Host yoksa reddedilir. Loopback
    kipinde davranış aynıdır.

<!-- numara atlıyor: listeyi böl -->

43. **Arayüz dosyalarında `hidden` özniteliğine güvenirken CSS'e dikkat.**
    `.perde { display: flex }` tarayıcının `[hidden] { display: none }`
    kuralını EZİYOR; `.perde[hidden] { display: none }` olmadan soru kutusu
    uygulama açılırken ekranda duruyordu. Elle çalıştırınca görüldü.
44. **`POST /api/events` iki biçim kabul ediyor ve karıştırılmamalı.**
    `{"text": ...}` hızlı ekleme: metin ayrıştırılır ve referans BUGÜNDÜR.
    `{"title", "date", "minutes"}` ızgarada boş saate tıklama: gün ve saat
    zaten belli, AYRIŞTIRMA YAPILMAZ. İkincisinde başlığı ayrıştırmak
    "3 ekim toplantısı" adlı etkinliği 3 Ekim'e kaçırırdı; oysa kullanıcı
    başka bir güne tıklamıştı.
45. **Hızlı ekleme kutusu ekrandaki haftayı DEĞİL bugünü referans alır.**
    Bilinçli: "yarın" her yerde yarın demek. Başka bir haftaya eklemenin yolu
    ızgaraya tıklamak ya da "haftaya salı" / "22 eylül" gibi açık ifade.

<!-- numara atlıyor: listeyi böl -->

47. **Klavye kısayolları ve panel düğmeleri AYNI fonksiyonu çağırır**
    (`basligiDegistir`, `ornegiSil`, `seriyiSil`). Ayrı yazılsalardı onay
    metni birinde güncellenip diğerinde unutulurdu; silme geri alınamaz.
48. **`Del`/`Backspace` yalnızca bir etkinlik SEÇİLİYKEN ve odak bir girdi
    kutusunda DEĞİLKEN çalışır.** Hızlı ekleme kutusunda yazarken Del harf
    silmeli, etkinlik değil. `Shift+Del` seriyi siler; ikisi de onay sorar --
    klavye silmeyi hızlandırır, geri alınamaz hâle getirmez.

<!-- numara atlıyor: listeyi böl -->

54. **Takvim rengi `#rrggbb` olarak DOĞRULANIR.** Değer doğrudan
    `style.background` içine yazılıyor; doğrulanmazsa oraya CSS enjekte edilir.

<!-- numara atlıyor: listeyi böl -->

56. **Arayüzde tek bir `setInterval` var** (`canliBaslat`): şimdi çizgisini
    tazeliyor ve gün değişince yeniden çiziyor. Sürükleme ya da açık kutu
    varsa dokunmuyor, `durum.anchor`a da dokunmuyor.

<!-- numara atlıyor: listeyi böl -->

63. **Yapıştırma İKİ yoldan olur: tıklama VE Ctrl+V.** İlk sürümde yalnızca
    Ctrl+V vardı (imleci götür, tuşa bas) ama kullanıcı "tıkladığım yere
    yapışmıyor" dedi -- boş saate tıklamak hâlâ "Yeni etkinlik" kutusunu
    açıyordu. Düzeltme: `izgaraTik` artık en başta `durum.pano` doluysa
    doğrudan `panoyaYaz` çağırıyor, dialog araya girmiyor. Yapıştırma
    TEK SEFERLİK: başarılı yazımdan sonra `panoyaYaz` panoyu temizler, sonraki
    tıklama yine "Yeni etkinlik" kutusunu açar; istek başarısızsa pano dolu
    kalır. `Escape` panoyu elle temizler (`kisayollar.Escape`). `durum.imlecSaat`
    (Ctrl+V'nin hedefi) fare takibiyle dolu kalıyor, `ciz()`'in HER
    çağrısında sıfırlanıyor: aksi hâlde fare kıpırdamadan görünüm/tarih
    değişince (ör. bir saati hoverlayıp fareyi oynatmadan `a`ya basıp ay
    görünümüne geçmek) eski hedef sessizce geçerli sanılıp yanlış güne
    yapıştırma olurdu -- elle denendi, bulundu. Yapıştırılan kopya HER ZAMAN
    tekrarsız tek etkinlik, tüm gün etkinlikler kapsam dışı (süre birimi
    dakika/gün karışıklığı). `Ctrl+X` = kopyala + `ornegiSil` -- yeni bir
    silme yolu açmıyor, mevcut onay + geri alma aynen çalışıyor. `Ctrl+Z`
    yeni bir geri-alma mekanizması değil, görünen bildirimin "Geri al"
    düğmesini tıklıyor.
64. **Saat yüksekliği artık SABİT değil, `durum.saatYukseklik`.** Ctrl+Scroll
    (`izgaraYakinlastir`, `#izgara-kaydirma` üzerinde) 24–160px/saat arasında
    değiştiriyor; `ciz()` her çağrıda hem `gunlerKap.style.height`'ı hem CSS
    değişkeni `--saat-yukseklik`'i (`.saat-etiket` ondan okuyor) YENİDEN
    YAZIYOR -- ikisi elle senkron tutulan iki sabit değil, biri diğerini
    besliyor. Etkinlik blokları (`blokYap`, sürükleme, boyutlandırma) zaten
    YÜZDE ile konumlanıyordu, bu yüzden yükseklik değişince ekstra hesap
    gerekmedi. İmlecin altındaki saat sabit kalsın diye zoom öncesi/sonrası
    aynı oranı hedefleyen bir `scrollTop` hesabı var -- yoksa her tekerlek
    hareketinde ekran farklı bir saate zıplardı. `wheel` dinleyicisi
    `{ passive: false }`: `preventDefault` olmadan tarayıcı SAYFAYI
    yakınlaştırırdı, ızgarayı değil. Yalnızca `e.ctrlKey` true'yken
    devreye giriyor; düz kaydırma dokunulmadan tarayıcıya bırakılıyor.
65. **Güvenlik denetimi (TKV-API-001..005), hepsi ELLE ürettikten sonra
    düzeltildi.** Beş bulgu, `tests/test_guvenlik.py`:
    - **RRULE yoğunluk bütçesi** (`core/recurrence.py`, `_MAKS_ORNEK=10_000`).
      "Sınırlı" (`COUNT`/`UNTIL`) yoğun DEĞİL demek değil: `FREQ=SECONDLY` +
      büyük `COUNT`, `series_end()`'i (`list(_ruleset(event))`) dakikalarca
      kilitleyebiliyordu -- gerçek `COUNT=2_000_000` HTTP isteği 4.9 sn sürdü,
      düzeltmeden sonra 0.02 sn. `itertools.islice` `rruleset`'i TEMBEL
      tüketiyor (dateutil kaynağından doğrulandı: `_iter()` gerçek bir
      üreteç), yani sınırı aşan seri TAMAMEN üretilmeden yakalanıyor.
      `series_end()` REDDEDİYOR (`add_event`/import zamanı, veri hiç girmez);
      `expand()` her RENDER'da çağrıldığı için REDDETMİYOR, sessizce kırpıyor
      -- reddetseydi kalıcı kötü veri o ayı bir daha AÇILAMAZ yapardı. Ayrıca
      `rs.between()` pencereyi TAMAMEN üretip listeye topluyor (dateutil
      kaynağı: `gen = self` sonra tam tüketim); yerine `xafter()`+elle üst
      sınır (`_pencere_ornekleri`) TEMBEL ve `between()`'le birebir aynı
      sonucu veriyor (diferansiyel testle doğrulandı) -- sınırsız+yoğun bir
      seride ay görünümü 17 sn'den 0.06 sn'ye düştü.
    - **`ics/importer.py::_to_calendar`**: `str` girdi ASLA dosya yolu
      sayılmaz. İKİ KATMANDA düzeltildi: önce kendi `BEGIN:VCALENDAR`
      sezgimiz kaldırıldı, ama YETMEDİ -- `icalendar` paketinin KENDİ
      `from_ical`'ı da satır sonu taşımayan bir `str`'i `Path(st).is_file()`
      ile diskte arıyor (paket kaynağında elle doğrulandı). Asıl çözüm:
      `str`'i `.encode("utf-8")` ile `bytes`'a çevirmek -- paket yalnızca
      `str` girdiyi yol olarak deniyor, `bytes`'ı hiç. Uçtan uca kanıtlandı:
      diskteki bir dosyanın yolu POST gövdesi olarak gönderilince önce
      okunup `/api/export`'la sızıyordu, düzeltmeden sonra sızmıyor. `Path`
      açıkça geçilirse dosya okuma (testlerin kullandığı yol) DEĞİŞMEDİ.
    - **`ui/server.py::_statik`**: `startswith()` METİN öneki
      karşılaştırıyordu, dizin sınırı değil -- `ui/static` kökü `ui/static-x`
      gibi bir kardeş dizinle aynı öneki taşır. Gerçek bir kardeş dizin
      kurup `GET /../static-x/sir.txt` ile canlı sızdırıldı; `is_relative_to`
      düzeltti (segment sınırına saygılı).
    - **`ui/server.py::_icerik_uzunlugu`** (`_govde`+`_metin_govde` ortak):
      `Content-Length` negatifse `rfile.read(negatif)` bağlantı kapanana
      kadar okur; sunucu TEK THREAD'li olduğu için TEK bir istek TÜM
      istemcileri kilitliyordu -- ham soketle kanıtlandı, ardından gelen
      ilgisiz bir `GET` 12 sn zaman aşımına uğradı, düzeltmeden sonra
      0.03 sn. `0 <= uzunluk <= _MAKS_GOVDE` dışı her değer artık ANINDA
      400. `_govde` ayrıca sözlük OLMAYAN geçerli JSON'u (`[1,2,3]`) da
      reddediyor -- eskiden çağıranların `govde.get(...)`'i yakalanmayan
      `AttributeError` verirdi.
    - **`ui/__main__.py`**: `--host` loopback (127.0.0.1/::1/localhost)
      dışındaysa `--ag-erisimine-izin-ver` ŞART, yoksa `_ag_erisimi_dogrula`
      `ValueError` atar. API'nin hiçbir kimlik doğrulaması yok;
      `Origin`/`Sec-Fetch-Site` kontrolü CSRF'e karşı, ağdaki başka bir
      cihaza karşı DEĞİL -- bu bayrak olmadan `--host 0.0.0.0` ile açılan
      bir örneğe ağdaki HERKES erişip yazabilirdi.

<!-- numara atlıyor: listeyi böl -->

77. **`Host` başlığı TÜM isteklerde denetlenir** (`ui/server.py::host_gecerli_mi`,
    GET ve statik dosyalar dahil). `Origin`/`Sec-Fetch-Site` (kural 40) yalnızca
    YAZAN isteklere bakar; DNS rebinding ile saldırgan bir sayfa alan adını
    127.0.0.1'e çözdürüp `GET /api/export` ile tüm takvimi okuyabilirdi
    (tarayıcı o durumda `Host: saldirgan.example:PORT` gönderir). Loopback'e
    bağlıyken yalnızca `127.0.0.1:PORT`, `localhost:PORT`, `[::1]:PORT` (PORT =
    GERÇEK port) geçer; başlık hiç yoksa geçer; `--ag-erisimine-izin-ver` ile
    loopback DIŞI bağlıyken denetim atlanır. Yeni bir kaynak denetimi eklerken
    `_loopback_mi` ile `_LOOPBACK_ADRESLERI`'nin uyumunu bozma (testi var).
    Reddedilen isteğin gövdesi OKUNUP atılır (`_guvensizi_reddet`, `Host` ve
    `kaynak_guvensiz` için ortak): başlıkları görüp hemen 403 yazıp kapatmak,
    gövde ayrı/geç gelince TCP sıfırlamasıyla yanıtı ezer ve istemci 403 yerine
    bağlantı hatası görür (ölçüldü: 20/20; tam takımda `urllib` testleri
    kararsız düşüyordu). Reddeden yeni bir yol eklersen aynı yardımcıyı kullan.

<!-- numara atlıyor: listeyi böl -->

81. **Arama görevleri de döndürür** (`/api/search` → `tasks`, `Repo.search_tasks`,
    `_arama_anahtari` ile aynı katlama). `results` (etkinlikler) eski sözleşme,
    değişmedi. Saat planlı görevin BLOĞU etkinlik sonuçlarından ayıklanır, yoksa
    aynı şey iki kez listelenirdi. Ön yüz bugünün görevine "Bugün" etiketini
    KENDİSİ ekler: `gorevMeta` bugünü yazmıyor (listede grup başlığı var), aramada
    boş kalıp "Plansız" sanılıyordu (önizlemede elle görüldü, testi var).

<!-- numara atlıyor: listeyi böl -->

108. **Tema**: `ayarlar.json` → `tema` (`koyu`|`acik`|`sistem`), `ui/static/tema.js` `<html data-tema>`'yı
    açılışta (localStorage önbelleğiyle, göz kırpmasın diye) koyar; renkler yalnız `style.css` jetonlarında
    (`:root` koyu, `:root[data-tema="acik"]` açık). Yeni renk eklerken İKİ temada da tanımla; açık temada
    vurgu bilerek `#c2331d` (mockup'taki `#e5412a` AA'nın altında, hesap CSS yorumunda).
109. **Resmi tatiller KULLANICI VERİSİ DEĞİL** (`core/resmi_tatiller.py`, gömülü tablo + saf sorgu): DB'ye yazılmaz,
    `.ics`/senkron/arama/hatırlatıcı/çakışmaya girmez, düzenlenmez. Görünüm yanıtında etkinliklerden AYRI
    `holidays` alanı (`{name, halfDay, kind}`), ön yüzde tıklanamaz kesikli şerit. Ayar `resmi_tatiller`
    (varsayılan açık). Sabit ulusal günler her yıl kuraldan; dini bayramlar yalnız tablodaki yıllarda
    (kapsam dışında UYDURMA, gösterme). 2028+ dini tarihler tahmindir; mobil AYNI tabloyu kullanır, ikisi
    birlikte güncellenir. Ayar testleri sözlüğün tamamına kilitli: yeni ayar eklerken onları da güncelle.
110. **Düğme HTML'de hazır, veri ilk `yukle()`'den sonra gelir.** `durum.veri`'ye dokunan her düğme
    işleyicisi önce veriyi beklemeli (`gorevFormuAc` örneği); yoksa erken tıklama `TypeError` atıp formu
    açmaz ve CI'da aralıklı zaman aşımı üretir. Playwright'ta modal açan `app.js` fonksiyonunu
    `page.evaluate` ile çağırırken `void` kullan: dönen Söz modal kapanana dek beklenir, test kilitlenir.

## Arayüz dili

Yeni görünen metin eklerken `ui/static/i18n.js`teki İKİ dile de yaz; TR değerler eski metinle
birebir aynı olmalı (varsayılan dil `tr`, eski testler buna kilitli). Sunucu hatalarında `error`
alanını DEĞİŞTİRME (eski sözleşme), kodu `_KodluHata`/`_hata_esle` ile ekle.
