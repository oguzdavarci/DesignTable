# DesignTable proje biçimi

Bir DesignTable projesi, içinde `project.json` olan sıradan bir klasördür. Ekranlar HTML, akışlar JSON,
renkler CSS değişkenidir. Hiçbir dosya DesignTable'a özel değildir: ekranlar tarayıcıda da açılır.
Proje klasörü işin ait olduğu repoda durur (ör. `my-app/design/`); DesignTable sadece klasörün yolunu hatırlar.
Eksiksiz bir örnek: [`examples/coffee-shop/`](../examples/coffee-shop).

```
project-folder/
  project.json        ad, cihaz, değişken grupları (temalar), ekran ve akış listesi
  shared/styles.css   bütün ekranların ortak stili; varsayılan değişken değerleri burada
  shared/*.js         (isteğe bağlı) ortak bileşenler, ör. <dt-kart> gibi özel etiketler
  screens/*.html      her ekran bir dosya
  flows/*.json        her akış bir dosya
  store/*.html        (isteğe bağlı) mağaza görselleri, her biri kendi ölçüsünde
  components.html     (isteğe bağlı) bileşenleri gösteren serbest boyutlu sayfa
  assets/             yazı tipi, görsel, SVG
```

**Adlandırma:** Klasör ve dosya adları İngilizce, küçük harf, kelimeler tireyle (`main-menu.html`,
`screen-flow.json`). Ekranın ve akışın `id`'si dosya adıyla aynıdır. İçerik (`ad`, `not`, ekrandaki yazılar) Türkçe olabilir.

## project.json

```json
{
  "ad": "King",
  "aciklama": "Tek satırlık açıklama",
  "cihaz": { "ad": "iPhone 15/16", "genislik": 390, "yukseklik": 844 },
  "degiskenler": [
    { "id": "tema", "ad": "Tema", "varsayilan": "bordo", "secenekler": [
      { "id": "bordo", "ad": "Bordo ve Altın", "renk": "#7A2335", "degerler": { "--Table": "#7A2335", "--Accent": "#E8C46A" } }
    ] }
  ],
  "ekranlar": [
    { "id": "main-menu", "ad": "Ana menü", "dosya": "screens/main-menu.html", "durum": "maket", "not": "Kısa açıklama" }
  ],
  "akislar": [ { "id": "screen-flow", "ad": "Ekran akışı", "dosya": "flows/screen-flow.json" } ],
  "bilesenler": "components.html",
  "magaza": [
    { "id": "feature-graphic", "ad": "Tanıtım görseli", "grup": "Google Play", "dosya": "store/feature-graphic.html",
      "genislik": 1024, "yukseklik": 500, "durum": "maket", "not": "Kısa açıklama" }
  ]
}
```

- **degiskenler**: Figma'daki "mod"ların karşılığı. Her grup üst çubukta bir seçici olur (Tema, Deste…).
  Seçilen seçeneğin `degerler`i, ekran HTML'ine `:root{...}` olarak `styles.css`'ten sonra eklenir.
  Bu yüzden ekranlarda renk kodu yazılmaz, hep `var(--Rol)` kullanılır. `renk` sadece seçicideki noktadır.
- **ekranlar**: sıra ızgaradaki sıradır. `durum`: `maket` (onaylı tasarım) ya da `taslak` (sarı etiketle gösterilir).
  `screens/` klasöründe olup listede olmayan HTML dosyaları da "project.json'da yok" etiketiyle görünür.
- **akislar**: listede olmayan `flows/*.json` dosyaları da görünür.
- **magaza** (isteğe bağlı): mağaza görselleri. Ayrıntı: [Mağaza görselleri](#mağaza-görselleri).
- **prototip** (isteğe bağlı): `{ "baslangic": "main-menu" }`. Prototip sekmesinin açıldığı ekran; yazılmazsa listedeki ilk ekran.

## Ekran dosyası

```html
<!doctype html>
<html lang="tr">
<head>
<meta charset="utf-8">
<title>Ana menü</title>
<link rel="stylesheet" href="../shared/styles.css">
<script src="../shared/components.js"></script>
</head>
<body>
<div class="ekran">
  <div class="a ctr" style="left:143px;top:439px;width:104px;height:104px;border-radius:50%;background:var(--Accent)">Oyna</div>
</div>
</body>
</html>
```

- Kök eleman `.ekran`, cihaz ölçüsünde (ör. 390 × 844). Öğeler çoğunlukla mutlak konumlu (`.a` + `left/top/width/height`),
  ölçüler doğrudan tasarım dokümanındaki pt değerleri.
- Renkler sadece `var(--...)`. Temadan bağımsız sabitler de `styles.css`'te değişken olarak tanımlanır.
- Yazı tipi `styles.css`'te `@font-face` ile `assets/`dan yüklenir; ekran ve PNG gerçek yazı tipiyle çıkar.
- SVG içinde renk gerekiyorsa öznitelik değil stil kullan: `style="fill:var(--Accent)"` (öznitelikte `var()` çalışmaz).

## Mağaza görselleri

Play ve App Store görselleri ekranlarla aynı projede durur; aynı `shared/styles.css`, `shared/*.js` ve tema seçicileriyle
tasarlanır. Ekranlardan farkı: her öğenin ölçüsü kendinedir. Görseller üst çubuktaki **Mağaza** sekmesinde görünür. Sekme her projede vardır;
`magaza` listesi yoksa ya da boşsa nasıl ekleneceğini anlatır.

| Alan | Açıklama |
| --- | --- |
| `id` | Dosya adıyla aynı (`feature-graphic`) |
| `ad` | Sekmede görünen ad |
| `dosya` | Yazılmazsa `store/<id>.html` |
| `genislik`, `yukseklik` | Piksel. PNG bu ölçüde çıkar (ölçek 1) |
| `grup` | İsteğe bağlı; sekmede başlık olur (`Google Play`, `App Store`). Zip'te alt klasör olur |
| `durum` | `maket` ya da `taslak` (sarı etiket) |
| `not` | Kısa açıklama |

Sık kullanılan ölçüler: Play tanıtım görseli 1024 × 500, Play simgesi 512 × 512, Play telefon ekran görüntüsü 1080 × 1920,
App Store 6,9" iPhone 1290 × 2796, App Store 6,5" iPhone 1284 × 2778.

```html
<!doctype html>
<html lang="tr">
<head>
<meta charset="utf-8">
<title>Play ekran görüntüsü</title>
<link rel="stylesheet" href="../shared/styles.css">
<script src="../shared/components.js"></script>
</head>
<body>
<div class="magaza" style="width:1080px;height:1920px;background:var(--Vurgu)">
  <div class="a" style="left:80px;top:120px;font-size:76px;color:var(--VurguUstu)">Başlık</div>
  <!-- Ekranı gömmek: 390 × 844 ekran 1,8 kat büyütülür -->
  <div class="telefon" style="left:189px;top:340px;width:702px;height:1519px">
    <iframe src="../screens/home.html" style="width:390px;height:844px;transform:scale(1.8)"></iframe>
  </div>
</div>
</body>
</html>
```

- Kök eleman `.magaza`, öğenin kendi ölçüsünde (`project.json`'daki `genislik` × `yukseklik` ile aynı). `.magaza` ve `.telefon`
  sınıfları projenin `styles.css`'inde tanımlanır (örnek: [`examples/coffee-shop/shared/styles.css`](../examples/coffee-shop/shared/styles.css)).
- Ekranlardaki kurallar geçerli: renkler sadece `var(--Rol)`, bileşenler `shared/*.js`'ten, yazı tipi `assets/`tan.
- Gömülen ekran (`<iframe src="../screens/…">`): DesignTable seçili temayı ve seçenekleri gömülen ekrana da geçirir;
  ekran değişince mağaza görseli de yenilenir. Proje kökü dışındaki dosyalar okunmaz, symlink gerekmez.
- `assets/`taki görseller (`../assets/logo.svg`) doğrudan kullanılabilir.

## Akış dosyası

```json
{
  "ad": "Ekran akışı",
  "aciklama": "Tek satır",
  "olcek": 0.42,
  "dugumler": [
    { "id": "menu", "ekran": "main-menu", "x": 330, "y": 320 },
    { "id": "basla", "tur": "durum", "baslik": "Parti başladı", "alt": "4 oyuncu", "vurgu": true, "x": 40, "y": 70, "gen": 150, "yuk": 64 },
    { "id": "tur", "tur": "grup", "baslik": "Tur oynanıyor", "x": 980, "y": 30, "gen": 600, "yuk": 150 }
  ],
  "oklar": [
    { "kaynak": "menu", "hedef": "table", "etiket": "Devam", "cikis": "sag", "giris": "sol", "cikisKaydir": 40, "kulvar": 262, "cift": false }
  ],
  "notlar": [ { "metin": "Açıklama notu", "x": 640, "y": 1086, "gen": 520 } ]
}
```

- **Düğüm türleri**: `ekran` (küçük resim, `olcek` ile boyut; `baslik` ve `alt` isteğe bağlı), `durum` (kutu), `grup` (kesik çerçeve; içindeki düğümlerle birlikte sürüklenir).
  Ekran düğümünün altında 60 birimlik ad alanı vardır; `alt` kenara bağlanan oklar bu alanın altına bağlanır.
- **Oklar** dik açılıdır ve kendiliğinden çizilir. İnce ayar:
  - `cikis` / `giris`: `sol`, `sag`, `ust`, `alt` (yazılmazsa konuma göre seçilir)
  - `cikisKaydir` / `girisKaydir`: kenarın ortasından kaydırma (birim). Paralel okları ayırmak için.
  - `kulvar`: orta parçanın konumu (yatay-yatay oklarda x, dikey-dikey oklarda y). Okları kutuların dışından dolaştırmak için.
  - `cift: true` iki yönlü ok, `kesik: true` kesik çizgi, `etiketKonum: [x, y]` etiketi elle yerleştirme, `yol: [[x,y],…]` tamamen elle çizme.
- Kutular uygulamada sürüklenebilir; yeni `x`, `y` dosyaya yazılır. Elle verilen `etiketKonum` ve `yol` sürüklemeyle değişmez.

## Prototip (tıklanabilir akış)

Prototip sekmesi ekranları gerçek boyutta oynatır. Bağlantılar ekran HTML'inin içindedir:

```html
<div class="a ctr" data-hedef="settings" style="...">…</div>    <!-- tıklayınca settings ekranına gider -->
<div style="flex:1;…" data-hedef="geri">Vazgeç</div>               <!-- bir önceki ekrana döner -->
<div class="ekran" data-sonra="trump-round" data-sure="1500">       <!-- 1,5 sn sonra kendiliğinden geçer -->
```

- `data-hedef`: gidilecek ekranın `id`'si ya da `geri`. Herhangi bir öğeye (buton, kart, satır) konabilir;
  iç içe öğelerde tıklanan yere en yakın olan geçerlidir. Kökteki `.ekran`'a konursa ekranın her yeri tıklanabilir olur.
- `data-sonra` + `data-sure` (ms): ekran kökünde, kendiliğinden geçiş (ör. tur sonu özeti, bot seçiyor).
- Olmayan bir ekrana giden bağlantı oynatıcıda "kırık bağlantı" olarak işaretlenir.
- Bu öznitelikler ekranın görünüşünü değiştirmez; ekranlar normal tarayıcıda da aynı görünür.

## Yapay zeka için çalışma notu

1. Ekranı değiştirmek: ilgili `screens/*.html` dosyasını düzenle. DesignTable açıksa ekran anında yenilenir.
2. Yeni ekran: `screens/<id>.html` oluştur ve `project.json` `ekranlar` listesine ekle (`durum`, `not` ile).
   Prototipte nereden açılıyorsa o öğeye `data-hedef="<id>"`, kapatma/vazgeç öğesine `data-hedef="geri"` ekle.
3. Yeni akış: `flows/<id>.json` oluştur ve `project.json` `akislar` listesine ekle.
4. Mağaza görseli: `store/<id>.html` oluştur, kökü `.magaza` ve öğenin ölçüsünde; `project.json` `magaza` listesine
   `genislik`, `yukseklik`, `grup`, `durum` ile ekle. Ekran göstermek için `.telefon` içine `../screens/<id>.html` iframe'i koy.
   Kontrol: `--magaza-png <proje> <id> <çıktı.png>` ile al ve ölçüsüne bak.
5. Renk ve yazı: rol değişkenlerini kullan, renk kodu yazma. Yeni rol gerekiyorsa her temanın `degerler`ine ve `styles.css`'e ekle.
6. Kontrol: işini görüntü alarak doğrula (DesignTable klasöründe):

```bash
npx electron . --png <proje klasörü> <ekran id | hepsi> <çıktı.png | klasör> [--olcek=2] [--tema=<seçenek>]
npx electron . --magaza-png <proje klasörü> <öğe id | hepsi> <çıktı.png | klasör> [--olcek=1] [--tema=<seçenek>]
npx electron . --akis-png <proje klasörü> <akış id> <çıktı.png> [--olcek=1.5]
npx electron . --zip <proje klasörü> <çıktı.zip> [--png-dahil]
npx electron . --arayuz-goruntusu <çıktı.png> --proje=<proje klasörü> [--sekme=ekranlar|akislar|prototip|bilesenler|magaza] [--akis=<id>] [--ekran=<id>]
npx electron . --arayuz-goruntusu <çıktı.png> --proje=<proje klasörü> --sekme=prototip [--pekran=<id>] [--vurgu=1] [--tikla='[data-hedef="x"]|[data-hedef="y"]'] [--bekle=ms]
```

`--png` bir mağaza öğesinin id'sini de kabul eder; o zaman öğenin kendi ölçüsünde ve varsayılan `--olcek=1` ile çıkar.
`--sekme=magaza --ekran=<öğe id>` mağaza öğesinin büyük önizlemesini açar.
Değişken grubu seçimi aynı biçimde verilir: `--<grup id>=<seçenek id>` (ör. `--tema=gece --deste=dort-renk`).
