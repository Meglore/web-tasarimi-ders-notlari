# Vize Konu Anlatım Özeti

[← Hafta 08](../) · [Hızlı tekrar ↓](#hızlı-tekrar) · [Örnek vize sınavı →](../ornek-sinav/)

Bu özet, bir sayfanın tarayıcıya nasıl geldiğinden başlayıp HTML ile içeriğin kurulmasına ve CSS ile biçimlendirilmesine kadar dersin teknik akışını izler. 1. ve 5. haftada ders işlenmedi. 2. hafta dersin işleyişine ayrıldı.

## İçindekiler

| Bölüm | Konular |
| --- | --- |
| [Web ve HTTP](#web-ve-http) | Tarayıcı, sunucu, DNS, HTTPS, durum kodları, DevTools |
| [HTML temelleri](#html-temelleri) | Belge iskeleti, metin, bağlantı, görsel, liste |
| [HTML5 uygulamaları](#html5-uygulamaları) | Tablolar, ses ve video, formlar, semantik bölümler |
| [CSS temelleri](#css-temelleri) | Stili bağlama, seçiciler, öncelik, arka plan, metin, kutu modeli |
| [Hızlı tekrar](#hızlı-tekrar) | Birbirine karışan etiket ve özellikler |

---

## Web ve HTTP

Bir web sayfasını açtığında **tarayıcı istemci** olarak kaynak ister. **Sunucu** isteği işler ve yanıt döndürür. Yeni bir HTTPS bağlantısının ders kapsamındaki basitleştirilmiş akışı şöyledir.

1. Tarayıcı alan adına karşılık gelen adresi bulmak için **DNS** çözümlemesi yapar.
2. Sunucuyla bağlantı kurulur. Derste incelenen TCP tabanlı HTTPS akışında **TLS** de devreye girer ve iletişimi korur.
3. Tarayıcı sayfa için bir **HTTP isteği** gönderir. Sunucu durum kodu ve varsa içerikle **yanıt** verir.
4. Tarayıcı HTML’i yorumlayarak sayfanın öğe ağacını, yani **DOM**’u oluşturur. HTML’de başvurulan CSS ve görseller gibi kaynaklar için de ayrı istekler yapılabilir.

| Kod grubu | Anlamı | Örnek |
| --- | --- | --- |
| `1xx` | Bilgilendirme | `100 Continue` |
| `2xx` | Başarılı işlem | `200 OK`, `201 Created`, `204 No Content` |
| `3xx` | Yönlendirme veya önbellekle ilgili yanıt | `301` kalıcı, `302` geçici yönlendirme, `304` kaynak değişmedi |
| `4xx` | İstek veya erişimle ilgili durum | `400` geçersiz istek, `401` kimlik doğrulaması gerekir, `403` erişim reddedildi, `404` kaynak bulunamadı |
| `5xx` | Sunucu tarafındaki hata veya hizmet sorunu | `500` sunucu hatası, `503` hizmet geçici olarak kullanılamıyor |

> [!TIP]
> Örneğin sayfanın kendisi `200` ile yüklenebilir, içindeki bir görsel ise yanlış dosya yolu nedeniyle `404` döndürebilir. DevTools’ta **Network** sekmesini açıp sayfayı yenilediğinde her iki isteği ayrı satırlarda görebilirsin.

| DevTools sekmesi | Nerede işe yarar? |
| --- | --- |
| **Elements** | Sayfanın o anki HTML öğelerini, uygulanan CSS kurallarını ve kutu ölçülerini inceleme |
| **Network** | İstek adresini, yöntemini, yanıt durumunu ve form verisini görme |
| **Console** | Hata ve uyarı mesajlarını inceleme |
| **Sources** | Tarayıcının yüklediği kaynak dosyalara bakma |

[Ders notu · Hafta 03](../../hafta-03/) · [DevTools ve HTML · Hafta 04](../../hafta-04/)

---

## HTML temelleri

### Belge iskeleti

HTML etiketleri içeriğin işlevini belirtir. Örneğin `<h1>` ana başlığı, `<p>` paragrafı, `<a>` ise bağlantıyı temsil eder. Etiketler başka etiketlerin içinde yer alabilir. `<p><strong>Önemli</strong> duyuru</p>` örneğinde vurgu paragrafın içinde başlar ve orada biter.

~~~html
<!doctype html>
<html lang="tr">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Ders Notları</title>
  </head>
  <body>
    <h1>Web Tasarımı</h1>
    <p>Bu hafta <strong>HTML</strong> konusunu işliyoruz.</p>
  </body>
</html>
~~~

| Parça | Görevi |
| --- | --- |
| `<!doctype html>` | Tarayıcıya belgeyi standart modda işlemesi gerektiğini bildirir. |
| `<html lang="tr">` | Belgenin kök öğesini ve dilini belirtir. |
| `<head>` | Karakter kodlaması, sekme başlığı ve stil dosyası bağlantısı gibi belge bilgilerini taşır. |
| `<meta charset="utf-8">` | Türkçe karakterler dahil metnin doğru kodlamayla yorumlanmasını sağlar. |
| `viewport` | Mobil cihazlarda sayfanın başlangıçtaki görünüm alanını ayarlar. |
| `<title>` ve `<h1>` | İlki tarayıcı sekmesindeki adı, ikincisi sayfada görünen ana başlığı belirler. |
| `<body>` | Sayfada gösterilen metin, bağlantı, görsel ve form gibi içeriği barındırır. |

`<h1>`–`<h6>` düzeyleri içeriğin başlık hiyerarşisini kurar. `<p>` yeni paragraf, `<br>` aynı metin akışında satır sonu oluşturur. `<strong>` güçlü önem, `<em>` vurgu, `<mark>` ilgili parçayı işaretlemek için kullanılır. `<b>` ve `<i>` tarayıcıda genellikle kalın ve eğik görünür, fakat `strong` ve `em` ile aynı anlamı taşımaz. `<u>` varsayılan olarak altı çizili görüntülenir. HTML yorumları `<!-- açıklama -->` biçimindedir.

### Bağlantı, görsel ve liste

~~~html
<a href="sayfalar/program.html">Ders programı</a>

<img src="resimler/laboratuvar.jpg"
     alt="Bilgisayar laboratuvarı"
     width="320" height="180">

<ol>
  <li>Ders notunu oku.</li>
  <li>Örneği tarayıcıda aç.</li>
</ol>
~~~

- **Bağlantı** için `href` hedefi belirler. Varsayılan `_self` bağlantıyı aynı gezinme bağlamında açar. `target="_blank"` yeni sekme veya pencere açar.
- **Görsel** için `src` dosyayı, `alt` ise görselin işlevini veya anlamını aktaran metin alternatifini belirtir. `width` ve `height` sayısal boyut değerleri alır. `img` ve `br` kapanış etiketi olmayan öğelerdir.
- **Liste** için `ul` sırasız, `ol` sıralı liste oluşturur. Her maddenin etiketi `li` olur.

| HTML dosyasına göre hedef | Bağıl yol örneği |
| --- | --- |
| Aynı klasörde | `program.html` |
| Alt klasörde | `sayfalar/program.html` |
| Bir üst klasörde | `../program.html` |

Örneğin `sayfalar/detay.html` dosyasından ana klasördeki `resimler/kapak.jpg` görseline erişmek için `../resimler/kapak.jpg` yazılır. Tarayıcı önce `sayfalar` klasöründen çıkar, sonra `resimler` klasörüne girer.

[Ders notu ve uygulamalar · Hafta 04](../../hafta-04/)

---

## HTML5 uygulamaları

### Tablolar

Veri tablosunda `table` bütünü, `thead` başlık grubunu, `tbody` veri grubunu, `tr` satırı temsil eder. `th` başlık hücresi, `td` veri hücresidir.

~~~html
<table>
  <thead>
    <tr>
      <th>Gün</th>
      <th>Saat</th>
      <th>Konu</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="2">Salı</td>
      <td>10.00</td>
      <td>HTML</td>
    </tr>
    <tr>
      <td>11.00</td>
      <td>CSS</td>
    </tr>
    <tr>
      <td colspan="3">İki oturum tamamlandı.</td>
    </tr>
  </tbody>
</table>
~~~

<details>
<summary><strong>Tablonun görünümünü aç</strong></summary>

<table>
  <thead>
    <tr><th>Gün</th><th>Saat</th><th>Konu</th></tr>
  </thead>
  <tbody>
    <tr><td rowspan="2">Salı</td><td>10.00</td><td>HTML</td></tr>
    <tr><td>11.00</td><td>CSS</td></tr>
    <tr><td colspan="3">İki oturum tamamlandı.</td></tr>
  </tbody>
</table>

</details>

- **`rowspan="2"`** hücreyi mevcut satır ve bir alt satır boyunca dikey uzatır. İkinci satırda Gün hücresi yeniden yazılmaz, çünkü Salı hücresi o konumu zaten kaplar.
- **`colspan="3"`** hücreyi aynı satırda yatay olarak üç sütuna yayar. Örneğin son satırı tek hücreyle doldurur.
- Tablo çizgileri, hücre aralıkları ve hizalama gibi görünüm ayarları CSS ile verilir. `border-collapse: collapse;` bitişik tablo kenarlıklarını birleştirir.

### Video ve ses

~~~html
<video controls poster="kapak.jpg" width="480">
  <source src="ders.webm" type="video/webm">
  <source src="ders.mp4" type="video/mp4">
  Tarayıcın video öğesini desteklemiyor.
</video>

<audio controls loop>
  <source src="anlatim.mp3" type="audio/mpeg">
  Tarayıcın ses öğesini desteklemiyor.
</audio>
~~~

| Parça | Etkisi |
| --- | --- |
| `controls` | Tarayıcının oynatma, duraklatma ve ses denetimlerini gösterir. |
| `poster` | Video başlamadan önce kapak görseli gösterebilir. |
| `loop` | Oynatma sona erdiğinde baştan başlatır. |
| `muted` | Başlangıçta sesi kapatır. |
| `autoplay` | Otomatik oynatma talep eder. Tarayıcı, özellikle sesli otomatik oynatmayı engelleyebilir. |
| `<source>` | Alternatif dosyalar ve türlerini sunar. Tarayıcı listedeki kullanabildiği ilk kaynağı seçer. |

### Formlar ve veri gönderimi

`form` kullanıcı girişlerini toplar. `action` gönderim adresini, `method` istek yöntemini belirler. `name` gönderimdeki alan adıdır. `id` öğeyi belge içinde tanımlar ve `label` öğesinin `for` niteliğiyle eşleşir.

~~~html
<form action="/arama" method="get">
  <label for="arama-alani">Ders ara</label>
  <input id="arama-alani" name="q" type="search" required>
  <button type="submit">Ara</button>
</form>
~~~

Kullanıcı `css` yazıp formu gönderdiğinde URL `/arama?q=css` biçimini alır. Etikete basıldığında giriş alanını odaklayan ilişki `for="arama-alani"` ile `id="arama-alani"` arasındadır. URL’de görülen `q` ise `name="q"` değerinden gelir.

| Form öğesi veya nitelik | Kullanım |
| --- | --- |
| `type="email"`, `required` | E-posta biçimini tarayıcıda denetler ve alanın doldurulmasını ister. |
| `type="number"`, `min` / `max` | Sayısal girdi ve belirtilen alt/üst sınırlar. Tarih alanlarında da sınır verilebilir. |
| `type="password"` | Giriş sırasında karakterleri ekranda maskeler. |
| `type="radio"` | Aynı formda aynı `name` değerini paylaşan düğmelerden birini seçtirir. |
| `type="checkbox"` | Birden çok bağımsız seçeneğin işaretlenmesini sağlar. |
| `select` ve `option` | Açılır liste ve liste seçenekleri oluşturur. |
| `textarea` | Birden çok satır metin alınmasını sağlar. |
| `type="file"` ve `accept` | Dosya seçtirir. `accept` seçicideki türleri filtreler. |
| `type="submit"` ve `type="reset"` | Formu gönderir veya alanları başlangıç değerlerine döndürür. |

- **GET** form verisini URL’nin sorgu bölümüne ekler. Arama ve filtreleme yaygın örneklerdir.
- **POST** form verisini HTTP isteğinin gövdesinde taşır. Kayıt veya veri gönderimi için yaygın bir seçenektir. Ağ üzerindeki aktarımı koruyan katman HTTPS’tir.
- Dosya yükleyen klasik formda **`method="post"`** ile **`enctype="multipart/form-data"`** birlikte kullanılır. Gerçek kayıt ve dosya doğrulama sunucu tarafında yapılır.
- Gönderimi incelerken **Network** sekmesinde önce isteğin yöntemine ve adresine, sonra sorgu parametrelerine veya **Payload** bölümündeki verilere bakılır.

### Semantik yapı ve öğe davranışı

| Etiket | Sayfadaki rolü |
| --- | --- |
| `header` | Bir sayfanın veya bölümün giriş ve üst bilgi alanı |
| `nav` | Gezinme bağlantıları |
| `main` | Sayfanın ana içeriği |
| `section` | Ortak bir konuya ait içerik bölümü |
| `article` | Kendi başına anlam taşıyan yazı, duyuru veya benzer içerik |
| `aside` | Ana içeriğe dolaylı bağlı destekleyici bilgi |
| `footer` | Sayfa veya bölüm alt bilgisi |

`div` ve `span` genel amaçlı kapsayıcılardır. Normal akışta varsayılan **blok** davranışındaki `div` ve `p` yeni satırdan başlar. Varsayılan **satır içi** davranışındaki `span` ve `a` metnin akışı içinde yer alabilir. CSS ile bu görüntüleme davranışı değiştirilebilir. Semantik etiket seçerken bölümün görevi esas alınır.

[Ders notu ve uygulamalar · Hafta 06](../../hafta-06/)

---

## CSS temelleri

### Stil ekleme ve öğe seçme

HTML öğelerinin renk, boşluk, kenarlık ve yazı tipi gibi görünüm özelliklerini CSS belirler. `p { color: navy; }` kuralında **`p` seçici**, **`color` özellik**, **`navy` değer** ve **`color: navy;` bildirimdir**.

| Yöntem | Örnek | Nerede kullanılır? |
| --- | --- | --- |
| Harici | `<link rel="stylesheet" href="stil.css">` | HTML’nin `head` bölümünden ayrı CSS dosyası bağlanır. |
| Dahili | `<style>p { color: navy; }</style>` | Kural HTML belgesindeki `style` bloğuna yazılır. |
| Satır içi | `<p style="color: navy">Merhaba</p>` | Bildirim tek öğenin `style` niteliğine yazılır. |

| Seçici | Eşleşme |
| --- | --- |
| `p` | Tüm paragraf öğeleri |
| `.duyuru` | Sınıfları arasında `duyuru` olan öğeler |
| `#ana-duyuru` | Kimliği `ana-duyuru` olan öğe. Bir `id` değeri belge içinde benzersiz olmalıdır. |
| `body p` | `body` içindeki paragraflar |
| `body, p` | `body` öğesi ve tüm paragraflar ayrı ayrı |

### Hangi bildirim uygulanır?

Dersteki örneklerde aynı stil kaynağında bir özellik için birden fazla kural çakışıyorsa şu sırayla düşün.

1. **Önem düzeyi.** Bir bildirimdeki `!important`, aynı yazarın normal bildirimlerine üstün gelir. Yalnızca yazıldığı özelliği etkiler.
2. **Özgüllük.** Aynı önem düzeyindeki normal kurallarda ID seçicisi sınıftan, sınıf etiket seçicisinden daha özgüldür. Normal satır içi bildirim aynı yazarın normal seçici kurallarından önceliklidir.
3. **Yazım sırası.** İki kural eşit öncelikteyse aynı özellik için son bildirim geçerli olur. Önceki kuralın çakışmayan özellikleri de uygulanır.

~~~css
.duyuru { color: green; }
p { color: navy; background-color: #f0f4ef; }
p { background-color: #fff4cc; }
~~~

`<p class="duyuru">Sınav duyurusu</p>` için yazı **yeşil** olur, çünkü sınıf seçicisi renk konusunda daha özgüldür. Arka plan, eşit özgüllükteki iki `p` kuralından sonra yazılan **`#fff4cc`** değerini alır.

> [!TIP]
> CSS çakışmalarını değerlendirirken her özelliği ayrı ele al. Rengi belirleyen bildirim ve arka planı belirleyen bildirim farklı kurallardan gelebilir.

### Renk, kalıtım ve arka plan

`color` yazı rengini, `background-color` arka plan rengini belirler. `body { color: navy; }` kuralı altında kendi rengi tanımlanmamış bir paragraf lacivert rengi kalıtım yoluyla alabilir. `background-color` varsayılan olarak kalıtılmaz. Sayfanın arka planının saydam öğelerin arkasında görünmesi, öğelerin aynı arka plan değerini devraldığı anlamına gelmez.

Renkler adla (`aqua`), HEX (`#00ffff`) veya RGB (`rgb(0, 255, 255)`) biçiminde yazılabilir. Bu üç örnek aynı renktir. **RGBA** rengin saydamlık düzeyini de ifade edebilir. **HSL** tonu, doygunluğu ve açıklığı kullanır.

~~~css
.kapak {
  min-height: 160px;
  background-color: #e2e8f0;
  background-image: url("resimler/kapak.jpg");
  background-repeat: no-repeat;
  background-position: center;
  background-size: cover;
}
~~~

- `background-repeat`, görselin tekrarlanmasını yönetir. `repeat-x` yatay, `repeat-y` dikey tekrar, `no-repeat` tek yerleşim sağlar.
- `background-position: center;` görseli arka plan alanında ortalar.
- `background-size: cover;` en-boy oranını koruyarak alanı doldurur. Oranlar farklıysa görsel kırpılabilir. `auto` ve `110px auto` gibi değerler de kullanılabilir.
- `url()` içindeki bağıl yol harici CSS dosyasındaysa o dosyanın, dahili CSS’teyse HTML belgesinin konumuna göre çözülür.
- İçeriği ve yüksekliği olmayan boş bir `div` öğesinde arka planın boyayacağı bir yükseklik oluşmayabilir. Arka plan görseli kendi başına kutuya yükseklik kazandırmaz.

### Kenarlık ve kutu modeli

Kutuyu içten dışa **içerik → padding → border → margin** olarak düşün.

| Katman | Görevi |
| --- | --- |
| İçerik | Metin, görsel veya başka öğelerin bulunduğu alan |
| `padding` | İçerik ile kenarlık arasındaki boşluk |
| `border` | İçeriği ve iç boşluğu saran çizgi |
| `margin` | Kenarlığın dışındaki boşluk |

~~~css
.kart {
  padding: 12px;
  border: 2px solid #315564;
  border-radius: 8px;
  margin-left: 20px;
}
~~~

`border: 2px solid #315564;` kalınlık, çizgi biçimi ve rengi bir arada belirtir. Çizgi stili `none` kalırsa kenarlık görünmez. `border-left` gibi özellikler tek kenarı değiştirir. `border-radius` köşeleri yuvarlar. Örnekte `padding` metni dört yandan kenarlıktan uzaklaştırır, `margin-left` sol dış boşluğu artırır.

### Metin ve taşma

| Özellik | Örnek ve sonuç |
| --- | --- |
| `text-align` | `center` metni kendi kutusunda ortalar. |
| `text-decoration` | `underline` altına, `overline` üstüne, `line-through` ortasına çizgi ekler. |
| `font-family` | `Arial, sans-serif` önce Arial’ı, yoksa genel sans-serif ailesini dener. |
| `font-weight` | `700` gibi bir değer yazının kalınlığını belirler. |
| `font-style` | `italic` yazıyı eğik gösterir. |
| `text-indent` | `24px` paragrafın ilk satırını içeri kaydırır. |
| `line-height` | `1.5` her satır için yazı boyutunun 1,5 katı yükseklik ayırır. |

Sabit yüksekliği olan bir kutuya uzun metin girildiğinde `overflow` taşan kısmın davranışını belirler.

| Değer | Ne olur? |
| --- | --- |
| `visible` | Taşan içerik kutu dışında görünebilir. |
| `hidden` | Taşan kısım görünür alandan kırpılır. |
| `auto` | Gerektiğinde kaydırma sağlar. |
| `scroll` | Taşma olmasa da kaydırma kapsayıcısı oluşturur. Çubuğun görünümü tarayıcı ve işletim sistemine bağlı olabilir. |

[Ders notu ve uygulamalar · Hafta 07](../../hafta-07/)

---

## Hızlı tekrar

| Karışan kavramlar | Hatırlama yolu |
| --- | --- |
| `title` ve `h1` | Sekmedeki ad ve sayfa içindeki başlık |
| `href` ve `src` | Bağlantı veya stil hedefi ve öğeye yüklenen kaynak |
| `ul`, `ol`, `li` | Sırasız liste, sıralı liste ve liste maddesi |
| `rowspan` ve `colspan` | Alt satırlara ve yan sütunlara yayılma |
| `id` ve `name` | Belge içindeki kimlik ve gönderilen form alanının adı |
| `for` ve `name` | Etiketin bağlandığı `id` ve istekteki veri anahtarı |
| `padding` ve `margin` | Kenarlığın içindeki ve dışındaki boşluk |
| `text-align` ve `text-indent` | Metin hizası ve ilk satır girintisi |
| `font-weight` ve `line-height` | Yazı kalınlığı ve satır yüksekliği |

[↑ İçindekilere dön](#içindekiler) · [Örnek vize sınavına geç →](../ornek-sinav/)
