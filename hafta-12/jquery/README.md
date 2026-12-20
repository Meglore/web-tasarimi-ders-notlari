# jQuery’ye Giriş

[← 12. hafta](../README.md)

Bir sayfada “Merhaba!” yazan iki paragraf var. Yalnızca ikinci paragrafın “Günaydın!” olarak değişmesini istiyoruz. Bunun için önce doğru paragrafı bulmalı, sonra yazısını değiştirmeliyiz.

**jQuery**, bu tür işlemleri yapmamıza yardımcı olan hazır JavaScript fonksiyonlarından oluşan bir kütüphanedir. Bu bölümde her örneği iki soruyla okuyacağız. **Hangi öğeyi seçiyorum? Bu öğeyle ne yapıyorum?**

| Örnek dosyası | Ne yapacağız? |
| --- | --- |
| [01 · İlk seçim](./01-ilk-secim.html) | Sayfa açılırken bir paragrafın yazısını değiştireceğiz. |
| [02 · Tıklama](./02-tiklama.html) | Yazının değişmesi için butona basılmasını bekleyeceğiz. |
| [03 · Gizle ve göster](./03-gizle-goster.html) | İki paragrafı birlikte seçip gizleyeceğiz. |
| [04 · Değer okuma](./04-deger-okuma.html) | Bir metin kutusuna yazılan kelimeyi alıp başka bir yerde göstereceğiz. |

## 1. jQuery’yi sayfaya eklemek

Aşağıdaki kodun tamamını `ilk-sayfam.html` adıyla kaydedip tarayıcıda açabilirsin. Hazır dosyayla ilerlemek istersen [ilk seçim örneğini](./01-ilk-secim.html) aç.

~~~html
<!doctype html>
<html lang="tr">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>İlk jQuery sayfam</title>
</head>
<body>
  <p>Merhaba!</p>
  <p id="mesaj">Merhaba!</p>

  <script src="https://code.jquery.com/jquery-4.0.0.min.js"></script>
  <script>
    $("#mesaj").text("Günaydın!");
  </script>
</body>
</html>
~~~

**Ekranda ne görürsün?** İlk paragrafta “Merhaba!”, ikinci paragrafta “Günaydın!” yazar. HTML dosyasını düzenleyicide tekrar açarsan iki paragrafta da hâlâ “Merhaba!” yazdığını görürsün. Kod, tarayıcının gösterdiği sayfayı değiştirdi. Bilgisayarındaki dosyanın içeriği aynı kaldı.

### Neden iki script etiketi var?

İlk `script` etiketi, `src` adresinden jQuery dosyasını yükler. İkinci `script` etiketi, bizim yazdığımız JavaScript kodunu içerir.

Tarayıcı bu örneği yukarıdan aşağıya okur. Önce iki paragrafı oluşturur, ardından jQuery’yi yükler ve son olarak bizim komutumuzu çalıştırır. Bu sıra sayesinde kod çalıştığında hem paragraf hem de jQuery hazırdır.

> [!TIP]
> Hazır örneklerdeki `style` bölümü yazı boyutunu ve boşlukları düzenler. Örnekleri incelerken önce `body` içindeki HTML öğelerine, sonra en alttaki `script` bölümüne bakabilirsin.

## 2. Bir paragrafı seçmek ve yazısını değiştirmek

Önce değiştireceğimiz paragrafı belirleyelim.

~~~html
<p id="mesaj">Merhaba!</p>
~~~

`id` bir öğeye verdiğimiz benzersiz kimliktir. Burada paragrafa `mesaj` adını verdik. Aynı sayfada başka bir öğeye bu kimliği vermemeliyiz.

Şimdi bu paragrafı seçip yazısını değiştirelim.

~~~js
$("#mesaj").text("Günaydın!");
~~~

| Kod parçası | Nasıl okunur? |
| --- | --- |
| `$` | jQuery fonksiyonunun kısa adı. |
| `"#mesaj"` | Kimliği `mesaj` olan öğeyi bul. Baştaki `#` işareti, kimlikle seçim yaptığımızı belirtir. |
| `$("#mesaj")` | Bu öğeyi jQuery ile seç. |
| `.text("Günaydın!")` | Seçtiğin öğenin yazısını “Günaydın!” olarak değiştir. |

`$("#mesaj")` kısmı **hangi öğe** sorusunun, `.text("Günaydın!")` kısmı **hangi işlem** sorusunun cevabıdır. Nokta, seçimin ardından uygulayacağımız işlemi yazmamızı sağlar. Satırın sonundaki noktalı virgül komutun bittiğini belirtir.

**Sen dene.** [İlk örnekte](./01-ilk-secim.html) `"Günaydın!"` yerine `"İyi akşamlar!"` yaz. Dosyayı kaydet ve sayfayı yenile. Sadece ikinci paragraf değişir. Çünkü `id="mesaj"` yalnızca onda vardır.

## 3. Butona basılmasını beklemek

[02 · Tıklama](./02-tiklama.html) örneğini aç. Sayfada “Bir haftada kaç gün vardır?” sorusu var. Cevabın, öğrenci düşünme fırsatı bulduktan sonra görünmesini istiyoruz.

~~~html
<button type="button" id="goster">Cevabı göster</button>
<p id="cevap">Cevap burada görünecek.</p>
~~~

Burada iki ayrı görev var. `goster` kimlikli butona tıklanacak. `cevap` kimlikli paragrafın yazısı değişecek.

~~~js
$("#goster").on("click", function () {
  $("#cevap").text("Bir haftada 7 gün vardır.");
});
~~~

### Bu üç satır nasıl çalışıyor?

1. `$("#goster")` butonu seçer. `.on("click", …)` bu butona tıklandığında ne yapılacağını belirler. Tıklama gibi sayfada gerçekleşen bir duruma **olay** denir.
2. `function () { … }` birlikte çalışacak komutları bir araya getirir. Burada bu komutlar, butona her basıldığında çalışır. Süslü parantezlerin içindeki satır cevap paragrafını bulur ve yazısını değiştirir.
3. Son satırdaki `}` fonksiyonun içini bitirir. `)` ile `.on(` çağrısı kapanır. `;` ile komut tamamlanır.

| Ne yaptın? | Paragrafta ne yazıyor? |
| --- | --- |
| Sayfayı açtın. | Cevap burada görünecek. |
| Bir süre bekledin. | Cevap burada görünecek. |
| Butona bastın. | Bir haftada 7 gün vardır. |
| Sayfayı yeniledin. | Cevap burada görünecek. |

**Sen dene.** `$("#cevap").text("Bir haftada 7 gün vardır.");` satırını fonksiyonun içinden çıkarıp `});` satırının altına taşı. Dosyayı kaydedip sayfayı yenile. Bu kez cevap butona basmanı beklemeden görünür. Deneyin sonunda satırı eski yerine koy.

## 4. Birden fazla öğeyi birlikte seçmek

[03 · Gizle ve göster](./03-gizle-goster.html) örneğinde bir meyveyle ilgili iki ipucu var. İkisini aynı anda gizlemek istiyoruz. Bunun için iki paragrafa da aynı `class` değerini veriyoruz.

~~~html
<button type="button" id="gizle">İpuçlarını gizle</button>
<button type="button" id="goster">İpuçlarını göster</button>

<p class="ipucu">Kabuğu sarıdır.</p>
<p class="ipucu">Tadı ekşidir.</p>
~~~

`class` birden fazla öğeye verebildiğimiz ortak bir addır. Seçim yaparken kimliğin başına `#`, sınıfın başına `.` koyarız.

| Seçim | Örnekte neyi bulur? |
| --- | --- |
| `$("#gizle")` | İpuçlarını gizle butonunu |
| `$("#goster")` | İpuçlarını göster butonunu |
| `$(".ipucu")` | İpucu sınıfını taşıyan iki paragrafı |

~~~js
$("#gizle").on("click", function () {
  $(".ipucu").hide();
});

$("#goster").on("click", function () {
  $(".ipucu").show();
});
~~~

İlk butona bastığında `.hide()` iki ipucunu da gizler. İkinci butona bastığında `.show()` aynı ipuçlarını yeniden gösterir. Yazıları tekrar oluşturmamız gerekmez. Gizlenmiş paragraflar sayfada durmaya devam eder.

**Sen dene.** İkinci paragrafı `<p>Tadı ekşidir.</p>` olarak değiştir. Kaydet, yenile ve ipuçlarını gizle. İlk ipucu kaybolur. İkinci paragrafta artık `ipucu` sınıfı bulunmadığı için “Tadı ekşidir.” yazısı ekranda kalır.

## 5. Kullanıcının yazdığı değeri okumak

[04 · Değer okuma](./04-deger-okuma.html) örneğini aç. Bu kez gösterilecek kelimeyi sayfayı kullanan kişi belirleyecek.

~~~html
<label for="kelime">Kelime</label>
<input type="text" id="kelime">
<button type="button" id="aktar">Metni aktar</button>
<p id="sonuc">Yazdığın kelime burada görünecek.</p>
~~~

`input` yazı yazabileceğin kutudur. `label` bu kutunun ne için kullanıldığını açıklar. `for="kelime"` ile `id="kelime"` eşleştiğinden “Kelime” yazısına tıklayınca imleç kutuya geçer.

~~~js
$("#aktar").on("click", function () {
  const kelime = $("#kelime").val();
  $("#sonuc").text(kelime);
});
~~~

Kutuda “elma” yazdığını düşün. **Metni aktar** butonuna bastığında sırasıyla şu işlemler yapılır.

1. `$("#kelime")` metin kutusunu bulur.
2. `.val()` o anda kutuda yazan değeri okur. Örneğimizde okunan değer `"elma"` olur.
3. `const kelime = …` okunan değeri `kelime` adlı bir değişkende tutar. Değişken, bu değeri bir sonraki satırda adıyla kullanmamızı sağlar.
4. `$("#sonuc").text(kelime)` değişkenin içindeki değeri sonuç paragrafına yazar. Ekranda “elma” görünür.

### Nerede val, nerede text kullanılır?

| Yapmak istediğin işlem | Kod |
| --- | --- |
| Metin kutusunda yazanı oku. | `$("#kelime").val()` |
| Paragrafta yazanı oku. | `$("#sonuc").text()` |
| Paragrafa “elma” yaz. | `$("#sonuc").text("elma")` |

**Sen dene.** Kutuya “elma” yaz ve aktar. Ardından kutuya “armut” yaz ama butona henüz basma. Sonuç paragrafında hâlâ “elma” yazar. Çünkü kutudaki değeri okuyan satır tıklama fonksiyonunun içindedir. Tekrar bastığında “armut” görünür.

## Kendini kontrol et

<details>
<summary>HTML’de id="mesaj" yazıyor. jQuery ile seçerken neden başına # koyuyoruz?</summary>

`#` işareti, seçimin bir kimlik adına göre yapılacağını belirtir. `$("#mesaj")` kimliği `mesaj` olan öğeyi arar. `$(".mesaj")` ise `mesaj` sınıfını taşıyan öğeleri arar.

</details>

<details>
<summary>Bir butona tıklayınca kendi yazısı değişebilir mi?</summary>

Evet. Tıklanan butonu ve yazısı değişecek öğeyi aynı kimlikle seçebilirsin. İkinci örnekte butonun adını değiştirmek için aşağıdaki kodu kullanabilirsin.

~~~js
$("#goster").on("click", function () {
  $("#goster").text("Tıkladın!");
});
~~~

</details>

<details>
<summary>.text(kelime) ile .text("kelime") arasında ne fark var?</summary>

`.text(kelime)` değişkende tutulan değeri gösterir. Değer “elma” ise paragrafta “elma” görünür. `.text("kelime")` ise doğrudan “kelime” yazar.

</details>

## Bir örnek çalışmazsa

- **Hiçbir yazı değişmiyorsa** internet bağlantını ve jQuery’yi yükleyen `script` satırını kontrol et. Bu satır kendi kodundan önce gelmeli.
- **Sadece bir buton çalışmıyorsa** HTML’deki kimliği ve koddaki seçiciyi karşılaştır. `id="goster"` için `$("#goster")` yazmalısın.
- **Yazı hemen değişiyorsa** metni değiştiren satırın `function () {` ile `});` arasında olduğundan emin ol.

[jQuery seçicileri](https://api.jquery.com/category/selectors/) · [Olaylar](https://api.jquery.com/on/) · [Metin](https://api.jquery.com/text/) · [Değer okuma](https://api.jquery.com/val/)
