# Veri, tekrar, .ics, hızlı ekleme

[AGENTS.md](../../AGENTS.md) §3'ün parçası. Kural numaraları kodda ve testlerde geçiyor: yeniden numaralama. Yeni kural bir sonraki
boş numarayı alır (bütün konu dosyalarında ortak sayaç, son numara: 110). Her kuralın testi var;
test kırmızıya dönerse testi değil kodu düzelt.

1. **Tekrar genişletmesi UTC'de değil, etkinliğin kendi saat diliminde yapılır.**
   "Her gün 09:00" DST geçişinde 09:00 kalmalı. Türkiye'de DST olmadığı için bu
   hata yerel testlerde görünmez; testler bu yüzden `America/New_York` kullanıyor.
2. **Pencere sorgusu, etkinlik süresi kadar geriye genişletilir:**
   `rs.between(window_start - duration, window_end)`. Yapılmazsa 23:00–01:00
   etkinliği ertesi günün penceresinden sessizce kaybolur.
3. **Override bir örneği pencere dışına taşıyabildiği gibi içine de sokabilir.**
   `expand()` içindeki ikinci döngü bunun için var; silme.
4. **`PRAGMA foreign_keys = ON` her bağlantıda.** SQLite'ta varsayılan kapalı;
   açılmazsa `ON DELETE CASCADE` sessizce hiçbir şey yapmaz.
5. **İki parçalı aday sorgusu.** Tekrarlı etkinlik DB'de tek satır olduğu için
   `WHERE start_utc BETWEEN ?` yetmez. Bkz. `_candidate_events()`.
6. **`event_overrides` tablosunu tarayan ikinci aday sorgusu.** Serisi geçen yıl
   bitmiş bir etkinliğin örneği bu haftaya taşınmış olabilir.
7. **`series_end_utc` her yazımda yeniden hesaplanır** (`add_event` ve
   `update_event`). Bayatlarsa aralık sorgusu etkinlik kaybeder.
8. **Zaman alanları sabit genişlikte UTC metni:** `2024-05-06T07:00:00Z`,
   20 karakter, mikrosaniye YOK. SQLite bunları metin olarak karşılaştırıyor;
   mikrosaniye eklenirse sözlük sırası kronolojik sıradan ayrılır.
9. **`sequence` ve `ics_sequence` AYRI kolonlar, karıştırma.** `sequence`
   Repo'nun yerel revizyon sayacı (`update_event` her çağrıda artırır);
   `ics_sequence` yalnızca `.ics` dosyasından gelen RFC 5545 SEQUENCE'i taşır ve
   `NULL` "hiç içe aktarılmadı" demektir. İkisi bir kez tek kolonda birleşmişti:
   elle düzenlenen etkinlik `sequence`'i artırdığı için `SEQUENCE:0` yazan her
   dosya sonsuza dek "eski" sayılıyor ve içe aktarma SESSİZCE düşüyordu.
   Erişim `repo.get_ics_sequence()` / `repo.set_ics_sequence()` ile; `ics/`
   içinden `repo.conn`'a ham SQL yazma.
10. **`BEGIN`/`COMMIT` migration script'inin İÇİNDE.** `executescript`
   kendisinden önce açılmış transaction'ı örtük commit ediyor; dışarıdan
   sarmak koruma sağlamıyor ve `ROLLBACK` "no transaction is active" ile patlar.
11. **Uygulanmış bir migration DEĞİŞTİRİLMEZ.** Şema değişikliği yeni bir
    dosyadır (`003_...sql`). Aksi hâlde iki makinedeki DB sessizce farklılaşır.
12. **`schema.sql` ile `migrations/` aynı şemayı üretmeli.**
    `test_schema_sql_migrationlarla_ayni` bunu zorluyor -- ham DDL metnini değil
    YAPIYI (kolon/indeks/yabancı anahtar) karşılaştırır, çünkü `ALTER TABLE ADD
    COLUMN` saklanan metni değiştiriyor. Şema değiştirirsen ikisini de güncelle
    ve yeni kolonu `schema.sql`'de SONA yaz (ALTER kolonu sona ekler).

<!-- numara atlıyor: listeyi böl -->

14. **Aware datetime farkını UTC'ye çevirmeden ALMA.** CPython'ın
    `datetime.__sub__`'ı `self._tzinfo is other._tzinfo` ise ofsetleri
    uygulamadan naive farkı döndürüyor. `get_tz` lru_cache'li olduğu için gün
    sınırları aynı `ZoneInfo` nesnesini taşır ve doğrudan çıkarma DST gününde
    24 saat verir. `_dakika()` bu yüzden `astimezone(UTC)` yapıyor.

<!-- numara atlıyor: listeyi böl -->

17. **Ayrıştırma sırası: tarih -> süre -> saat aralığı -> tek saat**, her adım
    bir öncekini MASKELER. İkisi de gerçek hatadan çıktı: "15.10.2026" içindeki
    `15.10` saat sanılıyordu; "2 saat 14:00" içindeki `saat 14:00` deseni
    süreyle çakışıp saati başlıkta bırakıyordu.
18. **İşaretsiz çıplak sayı saat DEĞİL.** "3 ekim 10 kişilik toplantı"da 10'u
    saat sanmaktansa zamanı bulamamış olmayı tercih ediyoruz. Tanınmayan ifade
    `matched=""` ile bildirilir; arayüz kullanıcıyı uyarır.
19. **Dışa aktarmada saatli etkinlikler UTC'ye ÇEVRİLMEZ.** `TZID` + `VTIMEZONE`
    yazılır. UTC'ye çevirseydik tekrarlı etkinliğin duvar saati karşı tarafta
    DST geçişinde kayardı -- kendi düzelttiğimiz hatayı ihraç ederdik.
    Gidiş-dönüş testi bunu KASTEN farklı bir `default_tzid` ile ölçüyor.
20. **Arama katlaması dilbilimsel Türkçe küçültme DEĞİL.** `I`->`ı` doğru
    Türkçedir ama aramada yanlış davranış: "ALGORITMA" yazan "Algoritma"yı
    bulamaz. `_arama_anahtari` I ailesini (I/İ/ı/i) tek harfe indirir ve
    şapkaları düzler. Arama niyet eşleştirir, dil kuralı uygulamaz.
21. **`Occurrence.start_utc` ile `series_slot_utc` AYNI ŞEY DEĞİL.** Taşınmış
    bir örnekte `start_utc` yeni saati, `series_slot_utc` (yani
    `original_start_utc`) override kaydının ANAHTARINI gösterir. API'ye
    gönderilecek olan ikincisidir. Karıştırmak, mevcut override'ı güncellemek
    yerine seriye ait olmayan ikinci bir kayıt yaratır; `expand` onu hayalet
    sayıp atar ve kullanıcının değişikliği SESSİZCE kaybolur. Bu bir kez oldu.

<!-- numara atlıyor: listeyi böl -->

30. **Hızlı eklemede bulunma eki rakama BİTİŞİK olmalı** (`9da`, `14'te`).
    Araya boşluk izni veren desen, ardından gelen kelimenin ilk iki
    harfini ek sanıp yiyordu: "11:30 tasarım" -> başlık "sarım". Türkçede
    bu harflerle başlayan kelime bol (test, deneme, davet, tatil, dava).
    Uygulamayı ELLE denerken çıktı, testler görmemişti.

<!-- numara atlıyor: listeyi böl -->

46. **Niteleyiciden sonra "hafta" isteğe bağlı** (`gelecek hafta salı`).
    Desende yokken ifade hiç tanınmıyor, tarih sessizce BU haftanın salısına
    düşüyor ve "gelecek hafta" başlıkta kalıyordu. Aynı yerde `onumuzdeki`
    (şapkasız) da var: `haftaya`/`gelecek` şapkasız çalışırken o çalışmıyordu.

<!-- numara atlıyor: listeyi böl -->

49. **Tekrarsız etkinlikte "bu örneği sil" KAYDI SİLER.** Eskiden orada da
    iptal override'ı yazılıyordu: etkinlik ızgaradan kayboluyor ama aramada
    çıkıyor ve `.ics` dışa aktarmasına ETKİN yazılıyordu -- yedekten dönünce
    diriliyordu. Ayrımı `Occurrence.recurring` taşıyor.
50. **Tekrar kuralı KAPALI bir kümeden geliyor** (`TEKRAR_SECENEKLERI`),
    serbest RRULE metni değil. Tanınmayan değer sessizce "tekrarsız"a
    düşmüyor, 400 veriyor: sessizce tek seferlik olan bir ders programı hiç
    oluşturulmamış olandan kötü.
51. **"her salı"da yalnızca "her" yutulur**, gün adı tarih çözücüye kalır.
    Gün adını da yutarsak başlangıç bugüne düşer ve seri yanlış günde tekrarlar.
52. **Yeni etkinlik GÖRÜNÜR takvime yazılır.** `list_calendars()` gizlileri de
    veriyor ve ada göre sıralı; alfabede başa düşen gizli bir takvim varsayılan
    olunca "Eklendi" bildirimi çıkıp ekranda hiçbir şey belirmiyordu.
53. **Son takvim silinemez.** Takvimsiz veritabanında hızlı ekleme "önce bir
    takvim oluşturulmalı" diye reddediyor; kullanıcı çıkışsız kalır.

<!-- numara atlıyor: listeyi böl -->

55. **Yedek migration'dan ÖNCE alınır** ve geçici ada yazılıp taşınır. Yarım
    bir "yedek" yedeksizlikten kötüdür: insan ona güvenir.

<!-- numara atlıyor: listeyi böl -->

57. **Seri bölmede COUNT kural düzeyinde sayılır.** Görünür örnek sayısı
    EXDATE düşülmüş hâl; sayaca onu yazmak dışlanmış örnek kadar eski tarafı
    kısa yazar ve örnek kaybolur. Doğrulama görünür listede, sayaç yalın
    RRULE'da (`_seriyi_bol`).
58. **Yeni seri desen üstünden başlar.** Bölme anı RDATE ise yeni DTSTART
    sonraki kural örneğidir (`next_rule_start`), kural metni değişmez.
    Desen dışına düşen DTSTART `INTERVAL` fazını/saat ızgarasını kaydırır ve
    sayaç kayan ızgarayı sayıp örnek düşürür. Bölme anının kendisi RDATE ile
    taşınır.
59. **Yedek temp dosyası süreç-özeldir** (`.gecici-<pid>`). Ön yüzle arka
    plan kopyası aynı gün yedek alırsa ortak temp birbirinin anlık
    görüntüsünü bozar. Bir saatten eski kalıntılar açılışta temizlenir;
    canlı yazana dokunulmaz.

<!-- numara atlıyor: listeyi böl -->

62. **Yedekten dönüş dosya DEĞİŞTİRMEZ, `backup` API'siyle yazar.** Açık
    bağlantı varken `replace` Windows kilidine takılıyor ve eski kod hatayı
    yutup "geri yüklendi" diyordu. Başarısızlık `RuntimeError`, sahte
    başarı yok; aynı depo nesnesi dönüyor.

<!-- numara atlıyor: listeyi böl -->

66. **Kural kümesi render'lar arasında SAKLANIYOR** (`_onbellekli_ruleset`,
    yalnızca `expand()` kullanıyor). Önceden her çizimde her seri DTSTART'tan
    baştan yürünüyordu ve süre serinin yaşıyla doğrusal büyüyordu (3000
    etkinlik + 2 yıllık 150 seride hafta 122 → 36 ms, ay 189 → 97 ms,
    ölçüldü). Dört kural, hepsinin mutasyonla doğrulanmış testi var
    (`tests/test_kural_onbellegi.py`):
    - **Anahtar, `_ruleset`'in okuduğu alanların TAMAMI** (`_kural_anahtari`:
      rrule, start_utc, tzid, rdate, exdate). `_ruleset`'e yeni bir alan
      okutursan anahtara da ekle; yoksa düzenlenen seri ESKİ hâliyle,
      sessizce çizilir.
    - **Thread başına ayrı önbellek** (`threading.local`). dateutil'in
      `_iter_cached`'i yineleme tükenince kilidini bırakmıyor ve kilit
      yeniden girişli değil (2.9.0.post0 kaynağından doğrulandı): sunucu ile
      hatırlatıcı thread'i aynı kümeyi paylaşsaydı biri sonsuza dek
      kilitlenebilirdi. Aynı sebeple bir kümede iki yineleyiciyi iç içe
      kullanma.
    - **İç önbelleği 5.000 örneği aşan küme saklanmaz** (`_buyuduyse_birak`).
      Yoğun bir seri (TKV-API-001) pencereye varana dek on binlerce örneği
      önbelleğe yazar; saklamak o kaynak tüketimini kalıcı yapardı. `_cache`
      dateutil'in özel alanı: bulunamazsa küme saklanmaz (hız kaybolur, sonuç
      bozulmaz) ve `test_ayni_seri_ikinci_renderda_yeniden_kurulmaz`
      kırmızıya döner.
    - **Thread başına en fazla 256 küme**, en uzun süre kullanılmayan düşer.

    Sonucun önbelleksiz hâlle birebir aynı olduğunu diferansiyel bir test
    ölçüyor (ileri/geri/uzağa gezinme, DST haftası, geçen yıldan taşınmış
    override, COUNT'u tükenen seri).

<!-- numara atlıyor: listeyi böl -->

75. **Yedekten dönüşte şema GÜNCELLENİR** (`store/yedek.py::yedekten_don`,
    `migrate(repo.conn)`). Yedek, kendinden sonra gelen bir migration'dan ÖNCEKİ
    şemada olabilir (AGENTS 55: yedek migration'dan önce alınır); uygulama
    yeniden başlamadan aynı bağlantıyla sürdüğü için güncellenmezse v1.5.0
    öncesi bir yedeğe dönüş görev listesini ve hatırlatıcıları "no such table:
    tasks" ile susturuyordu. Güncelleme başarısız olursa kenara alınan hâl geri
    yazılır ve `RuntimeError` fırlar.
76. **`PRAGMA quick_check` SONUCUNA bakılır, yalnızca istisnaya değil**
    (`_bozukluk`). SQLite bozukluğun çoğunu istisnayla değil SATIR olarak
    döndürür; yalnızca `try/except` ile bakan kod bozuk ama açılabilen bir
    yedeği sağlam sayıp canlı verinin üzerine yazıyordu. Testte bozulma
    kasten "çocuk sayfa numarasını kopyalama"yla yapılır: hücre işaretçilerini
    bozmak SQLite içinde belirsiz davranışa yol açar (aynı dosya kimi
    çalıştırmada istisna, kimisinde satır verir).

<!-- numara atlıyor: listeyi böl -->

79. **`yedek_al` bozuk veritabanından yedek ALMAZ** (`_bozukluk` en başta).
    Günde tek dosya olduğu için bozuk kopya o sabahın SAĞLAM yedeğinin üstüne
    yazılıyordu, budama da birkaç gün içinde eski sağlamları siliyordu. Paketli
    exe'de ölçüldü: bozuk ama açılabilen dosyayla uygulama hiçbir şey demeden
    açılıp bugünkü yedeği bozuyordu. "Şimdi yedekle" bu durumda "disk sorunu"
    değil `veritabani_bozuk` kodunu döndürür.
