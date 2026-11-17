# Örnek Vize Sınavı

[← Hafta 08](../) · [Konu anlatım özeti](../konu-ozeti/) · [Soru haritası ↓](#soru-haritası)

**33 çoktan seçmeli soru · Kolay–orta düzey**

Her soruda bir doğru seçenek var. Seçimini yaptıktan sonra sorunun altındaki **Cevabı ve açıklamayı göster** bölümünü açabilirsin.

## Soru haritası

| Bölüm | Doğrudan soruya git |
| --- | --- |
| [Web ve DevTools](#web-ve-devtools) | [01](#01-yüklenmeyen-görsel) · [02](#02-istemci-ve-sunucu) · [03](#03-http-isteği) · [04](#04-başarılı-http-yanıtı) |
| [HTML temelleri](#html-temelleri) | [05](#05-belge-başlığı) · [06](#06-bağıl-dosya-yolu) · [07](#07-liste-yapısı) · [08](#08-görseli-açıklamak) · [09](#09-metinde-önem) · [10](#10-karakter-kodlaması)<br>[11](#11-bağlantıyı-yeni-sekmede-açma) · [12](#12-aynı-paragraf-içinde-satır-sonu) |
| [HTML5 uygulamaları](#html5-uygulamaları) | [13](#13-satırlara-yayılan-hücre) · [14](#14-tablo-alt-satırı) · [15](#15-video-denetimleri) · [16](#16-etikete-tıklama) · [17](#17-form-verisine-eklenmeyen-alan) · [18](#18-tek-seçim)<br>[19](#19-semantik-gezinme) · [20](#20-sesin-tekrar-çalması) · [21](#21-zorunlu-e-posta-alanı) · [22](#22-açılır-liste-seçenekleri) |
| [CSS temelleri](#css-temelleri) | [23](#23-harici-stil-dosyası) · [24](#24-seçici-eşleşmesi) · [25](#25-yazı-rengi-ve-arka-plan) · [26](#26-satır-içi-stil) · [27](#27-kartın-iç-boşluğu) · [28](#28-arka-plan-görseli)<br>[29](#29-sabit-yükseklikte-taşma) · [30](#30-yazı-renginin-kalıtımı) · [31](#31-görünmeyen-kenarlık) · [32](#32-metni-ortalama-ve-satır-yüksekliği) · [33](#33-boş-öğenin-arka-planı) |

---

## Web ve DevTools

### 01. Yüklenmeyen görsel

Sayfa açılıyor ancak bir görsel yüklenmiyor. Tarayıcının görsel için hangi adrese istek gönderdiğini ve o isteğin yanıt kodunu aynı yerde görmek istiyorsun. Hangi sekmeyi açarsın?

- **A)** Elements
- **B)** Network
- **C)** Console
- **D)** Sources

<details>
<summary><strong>Cevabı ve açıklamayı göster</strong></summary>

**B) Network**

Network, sayfa ve alt kaynakların isteklerini ayrı ayrı gösterir. Görsel isteğini seçerek URL ve durum koduna bakabilirsin.

</details>

---

### 02. İstemci ve sunucu

Tarayıcı bir ders notu sayfası istediğinde sunucunun görevi hangisidir?

- **A)** HTML içeriğini kullanıcıya ekranda çizmek
- **B)** Tarayıcının adres çubuğunda URL'yi göstermek
- **C)** Gelen isteği karşılayıp tarayıcıya yanıt göndermek
- **D)** Tarayıcıdaki sekmeleri yönetmek

<details>
<summary><strong>Cevabı ve açıklamayı göster</strong></summary>

**C) Gelen isteği karşılayıp tarayıcıya yanıt göndermek**

Tarayıcı istemci olarak sayfayı ister. Sunucu isteği karşılar ve yanıt döndürür. Gelen içeriği ekranda yorumlayan taraf tarayıcıdır.

</details>

---

### 03. HTTP isteği

Tarayıcı bir sayfanın içeriğini almak için sunucuya genellikle hangi yöntemi kullanarak HTTP isteği gönderir?

- **A)** GET
- **B)** POST
- **C)** PUT
- **D)** DELETE

<details>
<summary><strong>Cevabı ve açıklamayı göster</strong></summary>

**A) GET**

Bir bağlantıyı takip ettiğinde veya adres çubuğundan bir web sayfası açtığında tarayıcı normalde kaynağı almak için GET isteği gönderir.

</details>

---

### 04. Başarılı HTTP yanıtı

Network sekmesinde bir sayfa isteğinin durum kodu 200 görünüyor. Bu kod ne anlama gelir?

- **A)** İstenen sayfa bulunamadı.
- **B)** İstek başarılı oldu.
- **C)** Sunucuda bir hata oluştu.
- **D)** İstek başka bir adrese yönlendirildi.

<details>
<summary><strong>Cevabı ve açıklamayı göster</strong></summary>

**B) İstek başarılı oldu.**

200 OK, sunucunun isteği başarıyla karşıladığını gösterir. Sayfa ve içindeki görseller ayrı istekler olduğundan bir sayfa isteğinin 200 dönmesi diğer kaynakların da yüklendiğini göstermez.

</details>

---

## HTML temelleri

### 05. Belge başlığı

Tarayıcı sekmesinde “Haftalık Notlar”, sayfanın içinde ise ana başlık olarak “Web Tasarımı” yazması isteniyor. Doğru yerleşim hangisi?

- **A)** Her iki metin de `body` içindeki ayrı `h1` öğelerinde
- **B)** “Haftalık Notlar” `h1` içinde, “Web Tasarımı” `title` içinde
- **C)** Her iki metin de aynı `title` öğesinde
- **D)** “Haftalık Notlar” `head` içindeki `title` öğesinde, “Web Tasarımı” `body` içindeki `h1` öğesinde

<details>
<summary><strong>Cevabı ve açıklamayı göster</strong></summary>

**D) “Haftalık Notlar” `head` içindeki `title` öğesinde, “Web Tasarımı” `body` içindeki `h1` öğesinde**

`title` sekmenin adını, `h1` sayfada görünen ana başlığı belirler.

</details>

---

### 06. Bağıl dosya yolu

`sayfalar/program.html` dosyasına, onun bir üst klasöründe bulunan `resimler/plan.jpg` görselini ekliyorsun. Doğru `src` değeri hangisi?

- **A)** `../resimler/plan.jpg`
- **B)** `resimler/plan.jpg`
- **C)** `../plan.jpg`
- **D)** `../../resimler/plan.jpg`

<details>
<summary><strong>Cevabı ve açıklamayı göster</strong></summary>

**A) `../resimler/plan.jpg`**

`../` önce `sayfalar` klasöründen çıkar. Yol daha sonra `resimler/plan.jpg` hedefine gider.

</details>

---

### 07. Liste yapısı

Adımların tarayıcıda varsayılan olarak numaralı görünmesi için iki boşluğa hangi etiket gelmelidir?

```html
<___>
  <li>Dosyayı indir.</li>
  <li>Dosyayı tarayıcıda aç.</li>
</___>
```

- **A)** `ul`
- **B)** `div`
- **C)** `ol`
- **D)** `nav`

<details>
<summary><strong>Cevabı ve açıklamayı göster</strong></summary>

**C) `ol`**

`ol` sıralı liste oluşturur. Her madde `li` olarak kalır.

</details>

---

### 08. Görseli açıklamak

Bu görsel iki bilgisayarın bir ağ anahtarına nasıl bağlandığını gösteriyor. Ekran okuyucunun da aktarabileceği bir metin alternatifi için ne eklenmeli?

```html
<img src="resimler/baglanti.jpg" width="320">
```

- **A)** `width="640"`
- **B)** `alt="İki bilgisayarı aynı ağ anahtarına bağlayan şema"`
- **C)** `title="baglanti.jpg"`
- **D)** `id="ag-semasi"`

<details>
<summary><strong>Cevabı ve açıklamayı göster</strong></summary>

**B) `alt="İki bilgisayarı aynı ağ anahtarına bağlayan şema"`**

`alt` görselin taşıdığı bilgiyi metinle aktarır. `width` yalnızca boyutu değiştirir.

</details>

---

### 09. Metinde önem

“Son teslim cuma” ifadesinin güçlü önem taşıdığını HTML ile nasıl belirtirsin?

- **A)** `<strong>Son teslim cuma</strong>`
- **B)** `<b>Son teslim cuma</b>`
- **C)** `<span>Son teslim cuma</span>`
- **D)** `<u>Son teslim cuma</u>`

<details>
<summary><strong>Cevabı ve açıklamayı göster</strong></summary>

**A) `<strong>Son teslim cuma</strong>`**

`strong` güçlü önem taşır. `b` metne dikkat çekebilir ve genellikle kalın görünür.

</details>

---

### 10. Karakter kodlaması

Belge UTF-8 olarak kaydedilmiş. Tarayıcıya bu kodlamayı bildirmek için `head` bölümüne hangi satırı eklemelisin?

- **A)** `<meta charset="utf-8">`
- **B)** `<meta name="viewport" content="width=device-width">`
- **C)** `<title>Türkçe</title>`
- **D)** `<link rel="stylesheet" href="stil.css">`

<details>
<summary><strong>Cevabı ve açıklamayı göster</strong></summary>

**A) `<meta charset="utf-8">`**

`charset` tarayıcıya HTML metninin hangi karakter kodlamasıyla okunacağını bildirir. UTF-8, Türkçe karakterleri de kapsar.

</details>

---

### 11. Bağlantıyı yeni sekmede açma

Bağlantının hedef adresini koruyarak sayfayı yeni bir sekmede açmak istiyorsun. `a` etiketine hangi nitelik eklenir?

- **A)** `target="_self"`
- **B)** `rel="stylesheet"`
- **C)** `target="_blank"`
- **D)** `src="rehber.html"`

<details>
<summary><strong>Cevabı ve açıklamayı göster</strong></summary>

**C) `target="_blank"`**

`target="_blank"` bağlantıyı yeni bir gezinme bağlamında, genellikle yeni bir sekmede açar. Hedef adresi `href` belirlemeye devam eder.

</details>

---

### 12. Aynı paragraf içinde satır sonu

Aşağıdaki metinde adresin ikinci satırı yeni bir paragraf oluşturmadan alt satırdan başlamalı. Boşluğa ne gelmelidir?

~~~html
<p>Kampüs C Blok ___ Kat 2, Oda 14</p>
~~~

- **A)** `<hr>`
- **B)** `<p>`
- **C)** `<h2>`
- **D)** `<br>`

<details>
<summary><strong>Cevabı ve açıklamayı göster</strong></summary>

**D) `<br>`**

`br` metin akışı içinde satır sonu ekler. `p` ise ayrı bir paragraf oluşturur.

</details>

---

## HTML5 uygulamaları

### 13. Satırlara yayılan hücre

“Salı” hücresi iki veri satırının Gün sütununu kaplamalı. Boşluğa ne gelmeli?

```html
<table>
  <tr><th>Gün</th><th>Saat</th></tr>
  <tr><td ___>Salı</td><td>10.00</td></tr>
  <tr><td>11.00</td></tr>
</table>
```

- **A)** `colspan="2"`
- **B)** `rowspan="1"`
- **C)** `rowspan="3"`
- **D)** `rowspan="2"`

<details>
<summary><strong>Cevabı ve açıklamayı göster</strong></summary>

**D) `rowspan="2"`**

`rowspan="2"` hücreyi kendi satırına ve bir sonraki satıra yayar. İkinci satıra yalnızca saat hücresi yazılır.

</details>

---

### 14. Tablo alt satırı

Üç sütunlu bir tabloda “Toplam 4 kayıt” metni son satırda tek hücre olarak bütün sütunları kaplamalı. Hangi satır bunu sağlar?

- **A)** `<tr><td rowspan="3">Toplam 4 kayıt</td></tr>`
- **B)** `<tr><td colspan="2">Toplam 4 kayıt</td></tr>`
- **C)** `<tr><td colspan="3">Toplam 4 kayıt</td></tr>`
- **D)** `<tr><td>Toplam 4 kayıt</td><td></td><td></td></tr>`

<details>
<summary><strong>Cevabı ve açıklamayı göster</strong></summary>

**C) `<tr><td colspan="3">Toplam 4 kayıt</td></tr>`**

`colspan="3"` bir hücreyi yatayda üç sütuna yayar.

</details>

---

### 15. Video denetimleri

Videonun standart oynat ve duraklat düğmeleri görünsün. Oynatma başlamadan önce de `kapak.jpg` gösterilsin. Açılış etiketi hangisi olmalı?

- **A)** `<video autoplay poster="kapak.jpg">`
- **B)** `<video controls poster="kapak.jpg">`
- **C)** `<video controls src="kapak.jpg">`
- **D)** `<video loop muted>`

<details>
<summary><strong>Cevabı ve açıklamayı göster</strong></summary>

**B) `<video controls poster="kapak.jpg">`**

Oynatma düğmelerini `controls`, video kapağını `poster` sağlar.

</details>

---

### 16. Etikete tıklama

“E-posta” metnine tıklayınca giriş alanı odaklanmıyor. Giriş alanına dokunmadan etikette hangi değişikliği yapmalısın?

```html
<label for="email">E-posta</label>
<input type="email" id="eposta" name="email">
```

- **A)** `for="email"` yerine `for="E-posta"` yazmak
- **B)** `for="email"` niteliğini kaldırmak
- **C)** `for="email"` yerine `for="kullanici-eposta"` yazmak
- **D)** `for="email"` yerine `for="eposta"` yazmak

<details>
<summary><strong>Cevabı ve açıklamayı göster</strong></summary>

**D) `for="email"` yerine `for="eposta"` yazmak**

`label` üzerindeki `for`, giriş alanının `id` değeriyle eşleşmelidir. `name="email"` gönderim anahtarını belirler.

</details>

---

### 17. Form verisine eklenmeyen alan

Gönderilebilir bir formdaki bu metin kutusu dolduruluyor. Değerin `ad` anahtarıyla gönderilebilmesi için giriş alanına ne eklenmeli?

```html
<input id="kullanici-adi" type="text">
```

- **A)** `placeholder="ad"`
- **B)** `title="ad"`
- **C)** `name="ad"`
- **D)** `required`

<details>
<summary><strong>Cevabı ve açıklamayı göster</strong></summary>

**C) `name="ad"`**

Form verisindeki anahtar `name` niteliğinden gelir. `id` öğenin belge içindeki kimliğidir.

</details>

---

### 18. Tek seçim

Kullanıcı “Sabah” veya “Öğleden sonra” seçeneklerinden en fazla birini işaretleyebilmeli. Hangi yapı bu davranışı sağlar?

- **A)** İki `radio` alanı ve ikisinde de `name="oturum"`
- **B)** İki `checkbox` alanı ve ikisinde de `name="oturum"`
- **C)** İki `radio` alanı ve farklı `name` değerleri
- **D)** İki `checkbox` alanı ve ikisinde de `required`

<details>
<summary><strong>Cevabı ve açıklamayı göster</strong></summary>

**A) İki `radio` alanı ve ikisinde de `name="oturum"`**

Tarayıcı aynı formda aynı `name` değerini paylaşan `radio` düğmelerini tek seçim grubu olarak değerlendirir.

</details>

---

### 19. Semantik gezinme

Ana sayfa, ders notları ve iletişim bağlantılarından oluşan menüyü hangi etiketle gruplamak en uygundur?

- **A)** `<article>`
- **B)** `<aside>`
- **C)** `<nav>`
- **D)** `<main>`

<details>
<summary><strong>Cevabı ve açıklamayı göster</strong></summary>

**C) `<nav>`**

`nav`, sayfanın temel gezinme bağlantılarını temsil eder.

</details>

---

### 20. Sesin tekrar çalması

Tarayıcının ses denetimleri zaten görünüyor. Kullanıcı sesi başlattıktan sonra kayıt bittiğinde kendiliğinden başa dönüp yeniden çalması için ne eklemelisin?

~~~html
<audio src="anlatim.mp3" controls></audio>
~~~

- **A)** `autoplay`
- **B)** `loop`
- **C)** `muted`
- **D)** `poster="kapak.jpg"`

<details>
<summary><strong>Cevabı ve açıklamayı göster</strong></summary>

**B) `loop`**

`loop`, kayıt sona erdiğinde oynatmayı baştan sürdürür. `autoplay` sayfa yüklendiğinde otomatik oynatma talep eder.

</details>

---

### 21. Zorunlu e-posta alanı

Bu giriş alanının boş bırakılması normal form gönderiminde tarayıcı tarafından engellensin. Hangi niteliği eklemelisin?

~~~html
<input type="email" name="eposta">
~~~

- **A)** `placeholder="E-posta"`
- **B)** `id="eposta"`
- **C)** `value=""`
- **D)** `required`

<details>
<summary><strong>Cevabı ve açıklamayı göster</strong></summary>

**D) `required`**

`required`, gönderim öncesi tarayıcı doğrulamasında alanın boş bırakılmasını engeller. `type="email"` ise girilen değerin temel e-posta biçimini denetler.

</details>

---

### 22. Açılır liste seçenekleri

Bir formda şehirler açılır listede seçilecek. Listedeki her şehri hangi etiketle yazmalısın?

~~~html
<select name="sehir">
  <!-- Şehir seçenekleri -->
</select>
~~~

- **A)** `<option>`
- **B)** `<li>`
- **C)** `<label>`
- **D)** `<textarea>`

<details>
<summary><strong>Cevabı ve açıklamayı göster</strong></summary>

**A) `<option>`**

`select` açılır listeyi oluşturur. İçindeki her `option` bir seçeneği temsil eder.

</details>

---

## CSS temelleri

### 23. Harici stil dosyası

`index.html` ile `stil.css` aynı klasörde. Stil dosyasını `head` bölümünden bağlayan satır hangisi?

- **A)** `<link rel="stylesheet" src="stil.css">`
- **B)** `<link rel="stylesheet" href="stil.css">`
- **C)** `<style href="stil.css"></style>`
- **D)** `<a href="stil.css">Stil dosyası</a>`

<details>
<summary><strong>Cevabı ve açıklamayı göster</strong></summary>

**B) `<link rel="stylesheet" href="stil.css">`**

`rel="stylesheet"` bağlantının stil dosyası olduğunu, `href` ise dosyanın yolunu belirtir.

</details>

---

### 24. Seçici eşleşmesi

Yalnızca `duyuru` sınıfı taşıyan iki paragrafı aynı anda seçmek istiyorsun. Hangi seçici bunu sağlar?

```html
<p id="ilk" class="duyuru">Laboratuvar açıldı.</p>
<p class="duyuru">Son teslim cuma.</p>
<p>Geçen haftanın notları arşivlendi.</p>
```

- **A)** `#duyuru`
- **B)** `#ilk`
- **C)** `p`
- **D)** `.duyuru`

<details>
<summary><strong>Cevabı ve açıklamayı göster</strong></summary>

**D) `.duyuru`**

Nokta sınıf seçicisidir. `#ilk` tek öğeyi, `p` ise üç paragrafı da seçer.

</details>

---

### 25. Yazı rengi ve arka plan

Kurallar aynı stil dosyasına verilen sırayla yazılıyor. `<p class="duyuru">Program değişti.</p>` nasıl görünür?

```css
.duyuru { color: maroon; }
p { color: navy; background-color: white; }
p { background-color: lavender; }
```

- **A)** Bordo yazı, lavanta rengi arka plan
- **B)** Lacivert yazı, lavanta rengi arka plan
- **C)** Bordo yazı, beyaz arka plan
- **D)** Lacivert yazı, beyaz arka plan

<details>
<summary><strong>Cevabı ve açıklamayı göster</strong></summary>

**A) Bordo yazı, lavanta rengi arka plan**

`.duyuru` yazı rengi için daha özgüldür. Arka planı belirleyen iki `p` kuralı eşit özgüllükte olduğu için son değer uygulanır.

</details>

---

### 26. Satır içi stil

Aşağıdaki CSS kuralı uygulandığında `<p class="uyari" style="color: red">Sınav yarın.</p>` hangi renkte görünür?

```css
.uyari { color: blue !important; }
```

- **A)** Kırmızı, çünkü renk satır içi stilde yazılmıştır
- **B)** Siyah, çünkü iki renk bildirimi birbirini iptal eder
- **C)** Mavi, çünkü renk bildiriminde `!important` kullanılmıştır
- **D)** Üst öğenin rengi, çünkü paragraf rengi üst öğeden alır

<details>
<summary><strong>Cevabı ve açıklamayı göster</strong></summary>

**C) Mavi, çünkü renk bildiriminde `!important` kullanılmıştır**

Aynı yazarın `!important` içeren `color` bildirimi normal satır içi `color` bildiriminden önceliklidir.

</details>

---

### 27. Kartın iç boşluğu

Kartın kenarlığı ile içerideki metin arasındaki mesafe çok az. Yalnızca iç boşluğu artırmak için hangi özelliği kullanırsın?

- **A)** `margin`
- **B)** `padding`
- **C)** `border-radius`
- **D)** `text-indent`

<details>
<summary><strong>Cevabı ve açıklamayı göster</strong></summary>

**B) `padding`**

`padding` içerikle kenarlık arasındaki boşluğu artırır. `margin` kenarlığın dışına boşluk ekler.

</details>

---

### 28. Arka plan görseli

Kutudaki arka plan görselinin bir kez yerleştirilip ortalanmasını hangi iki bildirim sağlar?

- **A)** `background-repeat: no-repeat;` ve `background-position: center;`
- **B)** `background-repeat: repeat-x;` ve `background-position: center;`
- **C)** `background-repeat: no-repeat;` ve `background-position: left top;`
- **D)** `background-repeat: repeat-y;` ve `background-size: cover;`

<details>
<summary><strong>Cevabı ve açıklamayı göster</strong></summary>

**A) `background-repeat: no-repeat;` ve `background-position: center;`**

`no-repeat` tekrarı kapatır. `center` görseli arka plan alanında ortalar.

</details>

---

### 29. Sabit yükseklikte taşma

Bir bilgi kutusu sabit yükseklikte kalmalı. Metin sığmadığında kullanıcı kaydırarak geri kalanını okuyabilmeli. Hangi bildirim uygundur?

- **A)** `overflow: hidden;`
- **B)** `overflow: visible;`
- **C)** `line-height: 1.5;`
- **D)** `overflow: auto;`

<details>
<summary><strong>Cevabı ve açıklamayı göster</strong></summary>

**D) `overflow: auto;`**

`overflow: auto` sabit yüksekliği değiştirmeden, içerik taştığında kaydırma olanağı sağlar.

</details>

---

### 30. Yazı renginin kalıtımı

Paragrafa veya `div` öğesine başka bir yazı rengi verilmemiş. Aşağıdaki kurallara göre `div` içindeki paragrafın yazısı hangi renkte görünür?

~~~css
body { color: navy; }
div { background-color: gold; }
~~~

- **A)** Altın sarısı
- **B)** Tarayıcının varsayılan rengi
- **C)** Lacivert
- **D)** Beyaz

<details>
<summary><strong>Cevabı ve açıklamayı göster</strong></summary>

**C) Lacivert**

`color` kalıtılır. Paragraf, üst öğeleri üzerinden `body` için tanımlanan lacivert yazı rengini alır. `background-color` ise `div` öğesinin arka planını boyar.

</details>

---

### 31. Görünmeyen kenarlık

Aşağıdaki kutuda kenarlık görünmüyor. Başka bir kenarlık kuralı yoksa düz çizgiyi görünür yapmak için hangi bildirimi eklemelisin?

~~~css
.kutu {
  border-width: 2px;
  border-color: navy;
}
~~~

- **A)** `border-radius: 8px;`
- **B)** `border-style: solid;`
- **C)** `outline-offset: 2px;`
- **D)** `padding: 2px;`

<details>
<summary><strong>Cevabı ve açıklamayı göster</strong></summary>

**B) `border-style: solid;`**

Kenarlık stili varsayılan olarak `none` değerindedir. `border-style: solid;` eklenince verilen kalınlık ve renkte düz çizgi görünür.

</details>

---

### 32. Metni ortalama ve satır yüksekliği

Bir paragrafın metni kendi kutusunda yatayda ortalansın. Ayrıca her satır için yazı boyutunun 1,5 katı yükseklik ayrılsın. Hangi bildirim çifti uygundur?

- **A)** `text-align: center;` ve `line-height: 1.5;`
- **B)** `text-indent: 15px;` ve `line-height: 1.5;`
- **C)** `text-align: left;` ve `line-height: 1.5;`
- **D)** `text-align: center;` ve `font-weight: 700;`

<details>
<summary><strong>Cevabı ve açıklamayı göster</strong></summary>

**A) `text-align: center;` ve `line-height: 1.5;`**

`text-align: center` metni yatayda ortalar. Birimsiz `line-height: 1.5` değeri, satır yüksekliğini yazı boyutunun 1,5 katı yapar.

</details>

---

### 33. Boş öğenin arka planı

Boş bir `div` öğesine arka plan rengi verildiği hâlde renk görünmüyor. Normal akışta öğenin içeriği, kenarlığı ve iç boşluğu yoksa görünür bir alan oluşturmak için hangisi eklenebilir?

~~~css
.kutu { background-color: lightblue; }
~~~

- **A)** `color: navy;`
- **B)** `text-align: center;`
- **C)** `margin-top: 32px;`
- **D)** `min-height: 32px;`

<details>
<summary><strong>Cevabı ve açıklamayı göster</strong></summary>

**D) `min-height: 32px;`**

`min-height` boş kutuya asgari yükseklik verir. Böylece arka planın boyayabileceği bir alan oluşur.

</details>

---

[↑ Soru haritasına dön](#soru-haritası) · [Konu anlatım özetini aç →](../konu-ozeti/)
