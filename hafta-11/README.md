# Hafta 11 · JavaScript Temelleri, DOM ve Olaylar

[← Haftalık ilerleme matrisi](../README.md) · [Hafta 10 · CSS ve etkileşim](../hafta-10/) · [Uygulama dosyaları ↓](#uygulama-dosyaları)

HTML sayfadaki öğeleri oluşturur, CSS bu öğelerin görünümünü düzenler, JavaScript ise olaylara nasıl tepki vereceklerini belirler. Geçen hafta bir düğmenin görünümünü CSS ile değiştirdik. Bu hafta aynı düğmeye tıklandığında metin alanlarını okuyor, seçilen işlemi yapıyor ve sonucu sayfaya yazıyoruz.

| Konu | Bu bölümde neyi öğreneceksin? |
| --- | --- |
| [HTML’e JavaScript eklemek](#htmle-javascript-eklemek) | Harici dosyanın, dahili betiğin ve satır içi kodun ne zaman çalıştığını ayırt etmek |
| [Değişkenler ve kapsam](#değişkenler-ve-kapsam) | Bildirim, başlangıç değeri ve yeniden atama arasındaki farkı izlemek |
| [Operatörler ve veri türleri](#operatörler-ve-veri-türleri) | Bir ifadenin sayısal sonuç mu yoksa doğru veya yanlış değeri mi ürettiğini belirlemek |
| [Koşullar ve döngüler](#koşullar-ve-döngüler) | Bir koşula göre işlem seçmek ve bir işlemi belirli sayıda tekrarlamak |
| [Fonksiyonlar ve hata ayıklama](#fonksiyonlar-ve-hata-ayıklama) | Değer göndermek, sonuç almak ve DevTools’ta kodu adım adım izlemek |
| [DOM ve tıklama olayları](#dom-ve-tıklama-olayları) | HTML öğelerini seçmek ve bir tıklamada güncel giriş değerlerini okumak |
| [Hesap makinesi](#hesap-makinesi) | Beş işlemden birini seçmek, sonucu yazmak ve öğelerin stilini değiştirmek |

## HTML’e JavaScript eklemek

İlk uygulamada üç farklı JavaScript yazma biçimini aynı sayfada görürüz. Harici dosya ile HTML içindeki betik sekme açılırken çalışır. Düğmeye bağlı kod, düğmeyi etkinleştirmeni bekler.

| Yöntem | Kod nerede? | Uygulamada ne zaman çalışır? |
| --- | --- | --- |
| Harici | HTML’deki `src` niteliğiyle bağlanan `.js` dosyasında | Tarayıcı `script` öğesine geldiğinde dosyayı yükler ve çalıştırır. |
| Dahili | HTML belgesindeki `<script>…</script>` bloğunda | Tarayıcı bu bloğa geldiğinde çalışır. |
| Satır içi | Düğmenin `onclick` niteliğinde | Düğme etkinleştirildiğinde çalışır. |

~~~html
<script src="./01-javascript-ekleme.js"></script>
<script>
  alert("Dahili JavaScript çalıştı.");
</script>
~~~

`./01-javascript-ekleme.js` yolu, harici betik dosyasını HTML dosyasıyla aynı klasörde arar. Örnekte harici betik `head` içinde önce yer aldığı için ilk bildirimi o açar. `alert()` penceresini kapattığında tarayıcı bir sonraki betiğe geçer.

~~~html
<button type="button" onclick="alert('Satır içi JavaScript çalıştı.')">Tıkla</button>
~~~

Sayfada görünen bir bildirim için `alert()`, çalışırken bir değeri takip etmek için `console.log()` kullanılır. Tarayıcıda DevTools’u açıp **Console** sekmesine geçersen `console.log()` çıktılarını görebilirsin. JavaScript büyük ve küçük harfe duyarlıdır. Bu yüzden `console.log()` yazımındaki harflerin yerini ve biçimini kontrol et.

[Üç ekleme yöntemini dene](./01-javascript-ekleme.html)

## Değişkenler ve kapsam

**Bildirim** kodda bir ad tanımlar. **Atama** bu ada bir değer verir. `var sayi1;` ile değişkeni bildirir, `sayi1 = 26;` ile ona değer verirsin. `let sayi2 = 13;` satırı iki adımı birlikte yapar. `26` sayısının türü `number`, tırnak içindeki `"26"` değerinin türü `string` olur.

| Bildirim | Başlangıç değeri | Yeniden atama | Kapsam |
| --- | --- | --- | --- |
| `var` | Sonradan verilebilir. | Yapılabilir. Aynı kapsamda `var` ile yeniden bildirim de yapılabilir. | Bir fonksiyon içinde kullanıldığında fonksiyon kapsamındadır. `if` ve `for` blokları tek başına yeni bir `var` kapsamı oluşturmaz. |
| `let` | Sonradan verilebilir. | Yapılabilir. Aynı kapsamda ikinci kez bildirim yapmak hataya yol açar. | Bildirildiği blokta kullanılabilir. |
| `const` | Bildirim sırasında verilir. | Yeniden atama hata üretir. | Bildirildiği blokta kullanılabilir. |

Kapsam, bir değişken adına kodun hangi bölümünden erişilebildiğini söyler. Örneğin bir `if` bloğunun içinde `let` ile bildirilen bir değişkeni o bloğun içinde kullanabilirsin.

### Dersteki toplamı adım adım izle

~~~js
var sayi1;
sayi1 = 26;
console.log(sayi1); // 26

let sayi2 = 13;
console.log(sayi1 + sayi2); // 39

const sayi3 = 33;
console.log(sayi1 + sayi2 + sayi3); // 72

sayi2 = -10;
console.log(sayi1 + sayi2 + sayi3); // 49

var sayi1 = 10;
console.log(sayi1 + sayi2 + sayi3); // 33
~~~

| Adım | Hesap | Sonuç |
| --- | --- | --- |
| İlk bildirim ve atama | `sayi1` değerini göster | 26 |
| İkinci sayı eklenir | 26 + 13 | 39 |
| Üçüncü sayı eklenir | 26 + 13 + 33 | 72 |
| `sayi2` değerine −10 atanır | 26 − 10 + 33 | 49 |
| `sayi1` aynı kapsamda 10 ile yeniden bildirilir | 10 − 10 + 33 | 33 |

`const sayi3;` yazımı, başlangıç değeri eksik olduğu için `SyntaxError` üretir. Geçerli bir `const sayi3 = 33;` bildiriminden sonra `sayi3 = 1;` yazmak ise çalıştırma sırasında `TypeError` üretir. Uygulamayı açtıktan sonra Console sekmesine `sayi3 = 1` yazarak derste görülen yeniden atama hatasını tekrar görebilirsin.

[Değişkenler uygulamasını aç](./02-degiskenler.html)

## Operatörler ve veri türleri

### İşlem sonucunu tahmin et

| Grup | Operatörler | Örnek sonuç |
| --- | --- | --- |
| Aritmetik | `+`, `-`, `*`, `/`, `%`, `**` | `10 % 3` sonucu `1`, `2 ** 3` sonucu `8` olur. |
| Karşılaştırma | `>`, `<`, `>=`, `<=`, `!=`, `==`, `===` | `5 >= 3` sonucu `true`, `5 < 3` sonucu `false` olur. |
| Mantıksal VE | `&&` | `5 > 3 && 5 < 10` ifadesindeki iki koşul da doğrudur. |
| Mantıksal VEYA | `\|\|` | Örneğin `5 < 3` ve `5 === 5` koşullarından ikincisi doğru olduğu için VEYA işlemi `true` verir. |

`%` bölme işleminin kalanını verir. `10` sayısı `3` sayısına bölündüğünde kalan `1` olur. `**` üs alır. `2 ** 3` ifadesinde işlem 2 × 2 × 2 şeklinde yapılır ve sonuç `8` olur.

### Atama ve eşitlik yazımlarını ayırt et

| Yazım | İşlem | Örnek |
| --- | --- | --- |
| `=` | Değer atar. | `sayi1 = 26`, değişkene 26 değerini verir. |
| `==` | Karşılaştırırken tür dönüşümü yapabilir. | `5 == "5"` sonucu `true` olur. |
| `===` | Tür dönüşümü yapmadan karşılaştırır. | `5 === "5"` sonucu `false`, `5 === 5` sonucu `true` olur. |
| `!=` | Değerlerin eşit olmadığını sınar ve gerektiğinde tür dönüşümü yapar. | `5 != 3` sonucu `true` olur. |

| Derste anılan tür | Açıklama |
| --- | --- |
| `number` | Sayısal değerler. Örneğin `26`. |
| `boolean` | `true` ve `false` değerleri. Karşılaştırma sonuçları bu türdedir. |
| `bigint` | Büyük tam sayıları kesin olarak temsil eden sayı türü. |
| `string` | Metin. Örneğin `"26"`. |
| `object` | İlgili değerleri özellikler altında tutabilen nesne. |
| `symbol` | Benzersiz bir sembol değeri. |

[Operatörleri tarayıcı konsolunda dene](./03-operatorler-ve-turler.html)

## Koşullar ve döngüler

### Koşula göre karar verme

`if` parantezindeki koşul doğruysa kendi bloğu çalışır. Koşul yanlışsa varsa `else` bloğu çalışır. Birden fazla koşul olduğunda `else if` ile sonraki koşulu sınayabilirsin. Zincirde ilk doğru koşulun bloğu çalışır. Hesap makinesinde bu yapı, seçilen işlem simgesine göre karar vermemizi sağlar.

~~~js
var sayi = 8;

if (sayi % 2 === 0) {
  console.log("Çift");
} else {
  console.log("Tek");
}
~~~

`8 % 2` sonucu `0` olduğu için `"Çift"` yazılır. Değeri `5` yaparsan kalan `1` olur ve `else` bloğu `"Tek"` yazar.

### Başlangıç, koşul ve artış

~~~js
for (var i = 0; i < 5; i++) {
  console.log(i);
}
~~~

1. `var i = 0` başlangıç değerini bir kez belirler.
2. `i < 5` her turdan önce sınanır. Koşul doğruysa o anki değer konsola yazılır.
3. `i++` her turun sonunda sayacı bir artırır. Sayaç `5` olduğunda koşul yanlış olur ve döngü sona erer.

Örnek `0, 1, 2, 3, 4` değerlerini yazar. Derste gösterilen `i < 100` koşuluyla aynı düzen `0` ile `99` arasındaki değerler için çalışır.

~~~js
var sayac = 0;

while (sayac < 5) {
  console.log(sayac);
  sayac++;
}
~~~

`while` örneğinde sayaç döngüden önce hazırlanır, artış gövdenin içinde yapılır. Bu iki örnek aynı değerleri yazar. `while` içinde artışı kaldırırsan sayaç sürekli `0` kalır ve döngü bitmez.

Derste bir HTML tablosunun satır sayısı veriye göre değiştiğinde döngü kullanılabileceği konuşuldu. Hesap makinesinde aynı düşünceyi seçilen girişleri dolaşmak için kullanıyoruz. Üst sınırı eşleşen öğelerin sayısından alıyoruz.

[Koşulları ve döngüleri dene](./04-kosullar-ve-donguler.html)

## Fonksiyonlar ve hata ayıklama

Fonksiyon, bir işlemi adlandırıp farklı değerlerle tekrar çağırmamızı sağlar. `topla` fonksiyonunun bildirimindeki `sayi1` ve `sayi2` birer **parametredir**. `topla(4, 2)` çağrısında ilk parametre `4`, ikinci parametre `2` değerini alır.

~~~js
function topla(sayi1, sayi2) {
  return sayi1 + sayi2;
}

var toplam = topla(4, 2);
console.log(toplam); // 6
~~~

`return` hesaplanan değeri çağrının yapıldığı yere geri verir. Bu örnekte `toplam` değişkenine `6` atanır. Fonksiyonun içinde sadece `console.log(sayi1 + sayi2)` çalışırsa konsola yine `6` yazılır ve çağrının dönüş değeri `undefined` olur. `topla()` çağrısında ise parametrelere değer gönderilmediğinden bu örneğin toplama işlemi `NaN` üretir.

### DevTools’ta değerin nereden geldiğini izle

1. **Console** sekmesinde çıktıya ve varsa hata mesajındaki dosya ile satır numarasına bak.
2. **Sources** sekmesinde `topla(4, 2)` çağrısının olduğu satıra tıklayarak kesme noktası koy.
3. Sayfayı yenile. Çalışma durunca fonksiyonun içine adımla. **Scope** alanında iki parametrenin aldığı değerleri incele.
4. `return` satırını geçip çağrının sonrasına geldiğinde `toplam` değişkenindeki sonuca bak.

[Fonksiyon ve kesme noktası örneğini aç](./05-fonksiyonlar.html)

## DOM ve tıklama olayları

**DOM**, tarayıcının HTML belgesini öğelerden oluşan bir ağaç olarak temsil etmesidir. Örneğin `<input id="birinci-sayi">` öğesine `document.getElementById("birinci-sayi")` ile ulaşırız. Geçen haftalarda form etiketlerini giriş alanlarıyla eşleştirirken kullandığımız `id` burada da öğeyi tanımlar. [Hafta 06 · Formlar](../hafta-06/)

| Öğe veya olay | JavaScript’teki karşılığı |
| --- | --- |
| Düğmeyi ve giriş alanlarını bul | `document.getElementById("karsilastir")` ve girişlerin kendi `id` değerleri |
| Düğmeye basılmasını bekle | `dugme.addEventListener("click", function () { … })` |
| Bir girişteki güncel metni oku | `birinciAlan.value` |
| Metnin başındaki tam sayıyı oku | `parseInt(birinciMetin)` |

### Neden 4 ve 6 yan yana geldi?

~~~js
var dugme = document.getElementById("karsilastir");
var birinciAlan = document.getElementById("birinci-sayi");
var ikinciAlan = document.getElementById("ikinci-sayi");

dugme.addEventListener("click", function () {
  var birinciMetin = birinciAlan.value;
  var ikinciMetin = ikinciAlan.value;

  console.log(topla(birinciMetin, ikinciMetin));
  alert(topla(parseInt(birinciMetin), parseInt(ikinciMetin)));
});
~~~

Olay dinleyicisini sayfa açılırken bağlarız. İçindeki fonksiyon her tıklamada çalışır ve o andaki giriş metinlerini okur. Öğeleri bir kez seçmemiz yeterlidir. Değerleri tıklama sırasında almak, öğrencinin sonradan yazdığı sayıları kullanmamızı sağlar.

İki metin üzerinde `+` birleştirme yapar. Bu yüzden `"4" + "6"`, `"46"` üretir. `parseInt()` ile tam sayı olarak okunan `4` ve `6` toplandığında sonuç `10` olur. Uygulamada ilk sonucu Console’da, ikinci sonucu uyarı penceresinde görebilirsin.

> [!TIP]
> `Cannot read properties of null (reading 'addEventListener')` hatasında önce düğmenin `id` değerini kontrol et. HTML’deki değer, `getElementById()` çağrısındaki metinle eşleşmelidir. Ardından betiğin yerine bak. Uygulamadaki `script` bloğu, düğme ve girişler oluşturulduktan sonra çalışması için kapanış `</body>` etiketinden önce yer alır.

[Sayı okuma uygulamasını aç](./06-dom-ve-sayi-okuma.html)

## Hesap makinesi

### Girdiden sonuca

1. İki `input` öğesinden sayı metinlerini, `select` öğesinden seçili işlem simgesini al.
2. **Hesapla** düğmesinin `click` olayında girişleri `parseInt()` ile sayıya dönüştür.
3. `if` ve `else if` koşullarında işlem simgesine bakıp hesabı yap.
4. Sonucu `innerText` ile paragrafta göster. Düğmenin arka plan rengini `style.backgroundColor` ile değiştir.

~~~js
var operator = operatorAlani.value;
var sonuc;

if (operator === "+") {
  sonuc = sayi1 + sayi2;
} else if (operator === "-") {
  sonuc = sayi1 - sayi2;
} else if (operator === "*") {
  sonuc = sayi1 * sayi2;
} else if (operator === "/") {
  sonuc = sayi1 / sayi2;
} else {
  sonuc = sayi1 % sayi2;
}

sonucAlani.innerText = "Sonuç: " + sonuc;
~~~

Örneğin alanlarda `10` ve `3`, işlem listesinde `%` seçiliyse ilk dört koşul yanlış olur. Son `else` bloğu bölme kalanını hesaplar ve paragrafta **Sonuç: 1** görünür.

`innerText`, bir öğenin ekranda görünen metnini değiştirmek için kullanılır. `innerHTML` ise HTML içeriğini ayarlar. İkisi de özelliktir ve `=` ile değer alır. Derste görülen `sonucAlani.innerHTML(sonuc)` çağrısı bu yüzden `TypeError` üretir. Hesap makinesi sonucu `innerText` ile düz metin olarak yazar.

### Aynı sınıftaki iki girişi biçimlendirme

~~~js
var girisler = document.querySelectorAll(".giris");

for (var i = 0; i < girisler.length; i++) {
  girisler[i].style.color = "green";
}
~~~

`querySelector(".giris")` ilk eşleşen öğeyi bulur. `querySelectorAll(".giris")` tüm eşleşmeleri getirir. İki giriş alanı da `.giris` sınıfını taşıdığı için `girisler.length` değeri `2` olur. Döngü `i` değeri `0` iken ilk girişe, `1` iken ikinci girişe renk verir. `i` değeri `2` olduğunda koşul yanlış olur ve döngü biter. Hesap makinesindeki `display: flex` kuralı giriş alanlarını ve işlem seçiciyi yan yana dizer.

[Hesap makinesini aç](./07-hesap-makinesi.html)

## Uygulama dosyaları

HTML dosyalarını depo klasöründen tarayıcıda açabilirsin. İlk örneğin HTML ve JavaScript dosyaları aynı klasörde durmalıdır. Konsola yazan örneklerde önce **Console** sekmesini açıp sayfayı yenile.

| Dosya | İlk deney |
| --- | --- |
| [01 · JavaScript eklemek](./01-javascript-ekleme.html) · [Harici betik](./01-javascript-ekleme.js) | Sayfayı yenile, ilk iki uyarıyı kapat ve düğmeye tıkla. |
| [02 · Değişkenler](./02-degiskenler.html) | `sayi2 = -10` satırını değiştir ve son iki toplamı yeniden hesapla. |
| [03 · Operatörler ve türler](./03-operatorler-ve-turler.html) | `5 == "5"` ve `5 === "5"` ifadelerinin sonuçlarını karşılaştır. |
| [04 · Koşullar ve döngüler](./04-kosullar-ve-donguler.html) | `sayi` değerini 5, iki döngünün sınırını 3 yap. |
| [05 · Fonksiyonlar](./05-fonksiyonlar.html) | `topla(4, 2)` çağrısına kesme noktası koy. |
| [06 · DOM ve sayı okuma](./06-dom-ve-sayi-okuma.html) | `4` ve `6` girişleriyle `46` ile `10` sonuçlarının nerede göründüğüne bak. |
| [07 · Hesap makinesi](./07-hesap-makinesi.html) | `10 % 3` hesapla. Sonucu ve düğmenin rengini gözle. |

## Kendini kontrol et

<details>
<summary>const sayi3 = 33 satırından sonra sayi3 = 1 yazarsan ne olur?</summary>

İkinci satır yeniden atama girişimidir ve çalıştırıldığında `TypeError` oluşur.

</details>

<details>
<summary>for döngüsünde sayaç 0'dan başlayıp i &lt; 5 koşuluyla kaç tur döner?</summary>

Beş tur döner. Sayaç sırasıyla `0`, `1`, `2`, `3` ve `4` değerlerini alır.

</details>

<details>
<summary>Fonksiyon konsola 6 yazdığı hâlde dönüş değeri neden undefined olabilir?</summary>

`console.log()` konsola yazar. Fonksiyon `return` ile bir değer vermezse çağrının dönüş değeri `undefined` olur.

</details>

<details>
<summary>İki metin alanına 4 ve 6 yazınca toplama neden 46 verebilir?</summary>

`.value` metin döndürür ve `+` iki metni birleştirir. İki girdiyi `parseInt()` ile sayıya dönüştürdüğünde toplama `10` verir.

</details>

<details>
<summary>Aynı sınıftaki tüm alanların rengini tek bir döngüyle nasıl değiştirirsin?</summary>

`querySelectorAll(".giris")` ile eşleşen öğeleri seç. `i < girisler.length` koşuluyla her öğeye sırayla ulaş ve `girisler[i].style.color` özelliğine bir renk ata.

</details>

## İsteğe bağlı ek öğrenme

Dersin devamı olarak sayı dönüşümünü, dizileri ve giriş doğrulamayı denemek istersen [Ek Öğrenme](./ek-ogrenme/) klasöründeki bağımsız uygulamaları açabilirsin.

[↑ Hafta 11 başına dön](#hafta-11--javascript-temelleri-dom-ve-olaylar)
