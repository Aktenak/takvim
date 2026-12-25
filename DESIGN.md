---
name: Takvim
description: Koyu zemin ve mercan vurgulu, yerel çalışan takvim; açık temada "Kâğıt" paleti
colors:
  zemin: "#101114"
  yuzey: "#171a20"
  yuzey-2: "#22252c"
  yuzey-3: "#3c3f45"
  bugun: "#16191f"
  cizgi: "#333844"
  cizgi-soluk: "#23262e"
  cizgi-hayalet: "rgba(255, 255, 255, .06)"
  kenar-ince: "rgba(255, 255, 255, .18)"
  metin: "#edeef1"
  metin-soluk: "#b9bfcb"
  metin-silik: "#8b919f"
  vurgu: "#ff563c"
  vurgu-acik: "#ff6d57"
  vurgu-ink: "#14161a"
  uyari-kenar: "#6b2318"
  uyari-metin: "#ff8f7a"
  rozet-kenar: "#7a5b1e"
  rozet-metin: "#e3b341"
  rozet-zemin: "#2a2113"
  takvim-varsayilan: "#8ea3c9"
  zemin-acik: "#f5f2ec"
  yuzey-acik: "#fffdf9"
  yuzey-2-acik: "#ece7dd"
  yuzey-3-acik: "#ddd6c9"
  bugun-acik: "#fbf8f2"
  cizgi-acik: "#d6cfc1"
  cizgi-soluk-acik: "#e6e0d3"
  cizgi-hayalet-acik: "rgba(29, 27, 24, .07)"
  kenar-ince-acik: "rgba(29, 27, 24, .22)"
  metin-acik: "#1d1b18"
  metin-soluk-acik: "#4a463f"
  metin-silik-acik: "#6b665c"
  vurgu-tema-acik: "#c2331d"
  vurgu-acik-tema-acik: "#a82a16"
  vurgu-ink-acik: "#ffffff"
  uyari-acik: "#a32616"
  rozet-kenar-acik: "#c9a24a"
  rozet-metin-acik: "#7a5410"
  rozet-zemin-acik: "#f6e9c8"
  takvim-varsayilan-acik: "#4f6aa0"
typography:
  headline:
    fontFamily: "system-ui, -apple-system, \"Segoe UI\", Roboto, sans-serif"
    fontSize: "20px"
    fontWeight: 550
  body:
    fontFamily: "system-ui, -apple-system, \"Segoe UI\", Roboto, sans-serif"
    fontSize: "13px"
    lineHeight: 1.5
  label:
    fontFamily: "system-ui, -apple-system, \"Segoe UI\", Roboto, sans-serif"
    fontSize: "12px"
  day-number:
    fontSize: "16px"
    fontWeight: 500
    lineHeight: 1.25
rounded:
  yaricap: "6px"
  hucre: "10px"
  yaricap-kart: "14px"
  modal: "20px"
spacing:
  bosluk-1: "4px"
  bosluk-2: "8px"
  bosluk-3: "12px"
  bosluk-4: "16px"
  bosluk-5: "24px"
  bosluk-6: "32px"
  bosluk-7: "48px"
components:
  dugme:
    backgroundColor: "{colors.yuzey-2}"
    textColor: "{colors.metin}"
    rounded: "{rounded.yaricap}"
    padding: "0 12px"
    height: "36px"
  dugme-hover:
    backgroundColor: "{colors.yuzey-3}"
  dugme-birincil:
    backgroundColor: "{colors.vurgu}"
    textColor: "{colors.vurgu-ink}"
  dugme-birincil-hover:
    backgroundColor: "{colors.vurgu-acik}"
  dugme-tehlike:
    backgroundColor: "{colors.uyari-kenar}"
    textColor: "{colors.uyari-metin}"
  girdi:
    backgroundColor: "{colors.zemin}"
    textColor: "{colors.metin}"
    rounded: "{rounded.yaricap}"
    padding: "8px 10px"
  modal:
    backgroundColor: "{colors.yuzey}"
    rounded: "{rounded.modal}"
    padding: "20px"
    width: "420px"
  ay-hucre:
    backgroundColor: "{colors.yuzey}"
    rounded: "{rounded.hucre}"
    padding: "4px"
  rozet:
    backgroundColor: "{colors.yuzey-2}"
    textColor: "{colors.metin-soluk}"
    rounded: "{rounded.yaricap}"
    padding: "2px 8px"
---

# Design System: Takvim

Bu belge mevcut kodu olduğu gibi anlatır (2026-12-25). Yeni bir yön önermez. Kaynak kısaltmaları: `css` = `ui/static/style.css`, `js` = `ui/static/app.js`, `mobil/` = `../takvim-mobil/lib/`.

## Overview

**Creative North Star:** bulunamadı. Kodda adlandırılmış bir metafor yok. Kimlik `mobil/ui/uygulama.dart:17` satırında "koyu zemin + mercan vurgu" ve açık "Kâğıt" paleti olarak geçiyor.

Yoğun, araç hissi veren bir masaüstü takvimi: 13px gövde yazısı, sabit üst çubuk, kenar çubuğu, ızgara. Yüzeyler üç tonla katmanlanır, ızgara çizgileri "hayalet"tir (`css:37-40`: sınır değil ipucu). Tek vurgu rengi seçimi, bugünü, birincil eylemi ve şimdi çizgisini işaretler. Kalan renk kullanıcının takvim renklerinden gelir.

**Key Characteristics:**
- Koyu tema varsayılan, açık ve sistem seçenekli (`ui/static/tema.js`)
- Metin renkleri için elle hesaplanmış WCAG AA kontrastı (`css:7-10`, `css:70-75`)
- Sistem yazı tipi, gömülü font yok
- Tek ikon dili: Lucide çizgileri, inline SVG (`css:346-347`)
- Ağ bağımlılığı olmayan, derlemesiz düz CSS

## Colors

Nötr, hafif mavi-gri bir koyu skala (açıkta sıcak kâğıt) üstünde tek mercan vurgu. Tanımlar: `css:6-68` (koyu), `css:76-100` (açık).

### Primary
- **Mercan** (`vurgu` / `vurgu-tema-acik`): seçili görünüm, bugün, birincil düğme, odak halkası, şimdi çizgisi, sürükle-bırak hedefi.
- **Mercan mürekkebi** (`vurgu-ink`): vurgu dolgusu üstündeki yazı.

### Tertiary
- **Uyarı** (`uyari-kenar`, `uyari-metin`): hata, silme, gecikmiş görev. Zemini `color-mix(uyari-kenar 30%, yuzey)` (`css:687`).
- **Amber rozet** (`rozet-*`): yalnız `.rozet.override` (`css:665`).

### Neutral
- **Zemin / yüzey / yüzey-2 / yüzey-3**: sayfa; çubuk, panel, modal; düğme ve girdi; hover.
- **Metin / soluk / silik**: ana yazı; ikincil; etiket ve yardımcı yazı.
- **Çizgi / soluk / hayalet**: bölme çizgisi; iç ayraç; saat ve gün ızgarası.

### Takvim renkleri
Kullanıcı verisidir, serbest hex. Masaüstünde yeni takvim varsayılanı `#3b82f6` (`js:645`, `ui/server.py:1771`, `ui/__main__.py:160`). Etkinlik zemini rengin %22'si, solda 3px tam renk (`js:112-115`, `css:576`).

### Named Rules
**Vurgu Üstünde Mürekkep Kuralı.** Vurgu dolgulu her öğede yazı `--vurgu-ink` ile yazılır, `--metin` ile değil (`css:21-24`).

**Hayalet Çizgi Kuralı.** `--cizgi-hayalet` yalnız dekordur; hiçbir bilgi onunla taşınmaz (`css:37-40`).

## Typography

**Body Font:** `system-ui, -apple-system, "Segoe UI", Roboto, sans-serif` (`css:117`). Ayrı display veya mono yazı tipi yok.

### Hierarchy
- **Headline** (550-650, 20px): tarih başlığı `css:195`, gün sayısı `css:472`, panel `css:647`, modal `css:1110`, boş durum `css:705`.
- **Day number** (500, 16px, `--yazi-gun-no`): ay hücresi (`css:60`, `css:894`).
- **Body** (400, 13px/1.5): düğme, girdi, liste, blok (blok satır yüksekliği 1.3).
- **Label** (12px): yardımcı yazı; bölüm başlıklarında büyük harf ve .06-.8px (`css:269`, `css:293`).
- **Gün adı** (11px, büyük harf, .6px): yalnız hafta başlığı (`css:471`).

Vurgu ağırlıkları 550, 600, 650 ve 700 olarak karışık kullanılıyor.

## Layout

- Üst çubuk 56px, kenar çubuğu 240px (ray 56px), sağ panel 340px, saat sütunu 64px (`css:62-67`).
- Saat yüksekliği 48px; Ctrl+Scroll ile 24-160px, 4px adım (`js:15-18`). 32px ve altında saat yazısı gizlenir, 100px ve üstünde konum görünür (`js:2384-2389`, `css:603-604`).
- Tek kırılım 1040px: altında kenar çubuğu ikon rayına iner, görev listesi gizlenir, hızlı ekleme düğmeye döner, panel üste biner (`css:406-431`).
- Pencere en küçük 940×560 (`ui/pencere.py:50`).
- Izgara `repeat(7, minmax(0, 1fr))`; bloklar yüzdeyle konumlanır.
- Ay görünümü: 4px aralık, hücre en az 90px (`css:868-889`).
- Boşluk ölçeği `--bosluk-1..7`; 2, 3, 6, 7, 9, 10px gibi ölçek dışı değerler de sık.
- `pointer: coarse` durumunda dokunma hedefi en az 44px (`css:1305-1310`).

## Elevation & Depth

Varsayılan düz: derinlik yüzey tonu ve 1px çizgiyle. Gölge yalnız üste binen öğelerde.

### Shadow Vocabulary
- **Dar pencerede panel** `-8px 0 24px rgba(0,0,0,.4)` (`css:426`)
- **Bildirim** `0 6px 20px rgba(0,0,0,.45)` (`css:978`)
- **Sürüklenen blok** `0 6px 18px rgba(0,0,0,.5)` (`css:1011`)
- **Açılır gün listesi** `0 10px 34px rgba(0,0,0,.55)` (`css:1040`)
- **Modal** `0 18px 48px rgba(0,0,0,.6)` (`css:1108`), perde `rgba(6,8,12,.62)` (`css:1093`)

Gölgeler açık temada da aynı siyah değerleri kullanır.

### Hareket
Neredeyse yok. Tek geçiş: blok `filter .12s` (`css:579`), hover `brightness(1.18)` (gün listesinde 1.25, geçişsiz). Düğme basışı `translateY(1px)` (`css:190`). `@keyframes` yok. `prefers-reduced-motion` desteklenir (`css:1295-1302`). Easing token'ı bulunamadı.

## Shapes

- `--yaricap` 6px: düğme, girdi, blok, rozet, bildirim.
- Ay hücresi 10px (`css:881`), bugün rozeti 10px (hafta, `css:475`) ve 8px (ay, `css:899`).
- `--yaricap-kart` 14px: modal alan grubu (`css:1121`).
- Modal 20px (`css:1103`).
- Etkinlik kimliği: 3px sol renk kenarı. Resmi tatil: 1px kesikli vurgu kenarı, dolgusuz (`css:499-511`).

## Components

### Buttons
- **Varsayılan:** `.dugme` / `.ikon-dugme`, 36px, yüzey-2, 1px çizgi, 6px (`css:174-188`). Hover yüzey-3.
- **Birincil / tehlike:** `css:1163-1166`. Panel işlemlerinde `.islem-dugme` tam genişlik, sola yaslı (`css:950-963`).
- **Kenar eylemi:** zeminsiz, 16px ikon + metin (`css:374-388`).
- **Odak:** 2px vurgu outline, 2px offset, yalnız klavye (`css:124-128`).

### Görünüm anahtarı
Gün / Hafta / Ay bölmeli grup; seçili bölme vurgu dolgulu (`css:737-757`).

### Chips
`.rozet` (`css:656-665`); arama filtresi kenarlıklı, basılıyken vurgu kenarı (`css:826-837`).

### Cards / Containers
Ay hücresi çizgisiz, tonla ayrılır (`css:879-892`). Modal en çok 420px (`js` 460 ve 540px'e genişletebilir).

### Inputs / Fields
36px, 6px, 1px çizgi; odakta vurgu kenarı. Zemin bağlama göre: üst çubukta yüzey-2 (`css:160`, `css:774`), modal ve görevde zemin (`css:1149`, `css:1195`). Onay kutusu `accent-color: vurgu`, 14px (blokta 12px). Girdi hata/disabled stili bulunamadı.

### Navigation
Üst çubuk (gezinme, başlık, hızlı ekle, arama, görünüm) ve kenar çubuğu (marka, mini ay, takvimler, görevler, eylemler). Takvim satırındaki düzenle/sil yalnız hover ve odakta görünür (`css:325-341`).

### Etkinlik bloğu
%22 takvim rengi, 3px sol kenar, 6px; seçili 2px vurgu outline; altta 7px boyutlandırma tutamağı; biten görev .55 opaklık ve üstü çizili (`css:570-604`, `css:1000-1023`, `css:1273-1276`).

### Şimdi çizgisi
2px vurgu + 8px nokta (`css:606-621`).

## Masaüstü ve Android farkları

Android: Flutter Material 3. 16 renk rolü `mobil/ui/uygulama.dart:19-57` içinde elle tanımlı; yüzey, metin ve vurgu değerleri masaüstüyle aynı.

| Konu | Masaüstü | Android |
|---|---|---|
| Android'e özel renk | yok | `primaryContainer #5A2218 / #FBD9D2`, `secondaryContainer #2B2F38 / #ECE7DD` |
| Yazı | 11-20px sabit | Material `textTheme`; şeritlerde 8-12px; font ailesi tanımsız |
| Gezinme | üst + kenar çubuğu | alt `NavigationBar` (Takvim, Görevler, Ayarlar) + FAB (`uygulama.dart:188-219`) |
| Görünümler | Gün, Hafta, Ay | ayrıca Yıl (`ui/yil_gorunumu.dart`) |
| Saat yüksekliği | 48px, yakınlaştırılır | sabit 56 (`ui/saat_izgarasi.dart:20`) |
| Saatli blok | %22 ton + 3px kenar | dolu renk, 5 yarıçap, yazı beyaz ya da `#111827` (`saat_izgarasi.dart:379-396`, `bicim.dart:51-52`) |
| Ay şeridi | %22 + 3px, 6px | %24 + 2.5, 4 yarıçap (`ay_gorunumu.dart:194-196`) |
| Kartlar | 10 / 14 / 20 | 24 (form `_Kart`, gün listesi); `cardTheme` 8 + kenarlık |
| Bugün | 10 / 8 yarıçap | 8 (ay), 12 (hafta), 4 (yıl) |
| Şimdi çizgisi | vurgu | `colorScheme.error` (`saat_izgarasi.dart:334-335`) |
| Hareket | yalnız hover filtresi | Material varsayılanları + 250ms `easeOut` sayfa geçişi (`takvim_sayfasi.dart:200`) |
| Takvim rengi seçimi | renk girdisi | 10 hazır renk (`bicim.dart:55-58`) |

`tertiary`, `tertiaryContainer` ve `surfaceContainer` `ColorScheme` içinde tanımlı değil; Flutter yedek rollere düşer (`secondary`, `tertiary`, `surface`).

## Bilinen tutarsızlıklar

- `ui/pencere.py:54` `#0f1115`; `css:11` `#101114`. Yorum ikisinin aynı olması gerektiğini söylüyor.
- `--takvim-varsayilan` (`css:46`, `css:92`) hiçbir yerde kullanılmıyor; gerçek varsayılan `#3b82f6`.
- `css:1279` görev hedefi `rgba(255, 86, 60, .07)` sabit; açık temada koyu vurgu kalıyor.
- `js:2274`, `js:2296` yedek renk `#6b7280`; `css:7` bu rengi kontrast yüzünden terk edilmiş olarak anıyor (burada kenar rengi).
- `css:171-173` ve `css:733` yorumları 32px diyor; token 36px.
- Android'de tatil rengi: ay görünümünde `error` (`ay_gorunumu.dart:109`), yıl ve saat ızgarasında `tertiary` (`yil_gorunumu.dart:82`, `saat_izgarasi.dart:251-252`).

## Do's and Don'ts

### Do:
- **Do** renkleri `:root` değişkenlerinden al; her yeni token için açık tema karşılığını da yaz.
- **Do** vurgu dolgusu üstünde `--vurgu-ink` kullan.
- **Do** metin kontrastını üç zeminde de 4.5:1 üstünde tut.
- **Do** ikonları 16px, 1.75 çizgi, inline Lucide SVG olarak ekle.
- **Do** `[hidden]` genel kuralına güven (`css:104-110`).
- **Do** masaüstünde renk değiştirirsen `uygulama.dart` içinde de değiştir.

### Don't:
- **Don't** Unicode karakteri ikon olarak kullanma (`css:346`). `index.html` arama kapatma düğmesinde hâlâ `×` var.
- **Don't** tarayıcının `prompt()` / `confirm()` kutularını kullanma; `.perde` + `.modal` kullan (`css:1086-1088`).
- **Don't** ızgara çizgisine anlam yükleme.
- **Don't** QR kodunu temaya uydurma; her zaman siyah-beyaz (`css:1130-1133`).
