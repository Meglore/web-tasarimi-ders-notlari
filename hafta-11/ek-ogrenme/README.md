# Hafta 11 · Ek Öğrenme

[← 11. hafta ders notu](../README.md)

> [!NOTE]
> Bu klasör isteğe bağlıdır. Derste işlenmeyen yapıları, sayı okuma ve düğme olayları gibi bu hafta gördüğün örnekler üzerinden deneyebilirsin.

| Uygulama | Öğrenme hedefi |
| --- | --- |
| [01 · Tür ve sayı dönüşümü](./01-tur-ve-sayi-donusumu.html) | `typeof`, `parseInt()`, `Number()` ve `Number.isNaN()` sonuçlarını karşılaştır. |
| [02 · Diziler ve join](./02-dizi-ve-join.html) | Bir diziye `push()` ile değer ekle, `join()` ile okunabilir bir metin oluştur. |
| [03 · Form ve geçerli girdi](./03-form-ve-gecerli-girdi.html) | `submit` olayını dinle ve `Number.isSafeInteger()` ile hesaplamada kullanılacak sayıları kontrol et. |

Her HTML dosyasını doğrudan tarayıcıda açabilirsin. Aşağıdaki örneklerde önce beklediğin sonucu belirle, ardından uygulamada dene.

## Türü görmek ve sayıya dönüştürmek

Dersin [sayı okuma örneğinde](../06-dom-ve-sayi-okuma.html) `input.value` ile okunan metinleri topladık. `typeof`, elindeki değerin türünü bir metin olarak verir. Bir giriş alanından `"42"` okuduğunda `typeof metin` sonucu `"string"` olur. Bu metin `Number(metin)` ile dönüştürülürse elde edilen `42` değerinin türü `"number"` olur.

~~~js
const metin = "12abc";

console.log(typeof metin);       // "string"
console.log(parseInt(metin, 10)); // 12
console.log(Number(metin));       // NaN
~~~

`parseInt(metin, 10)` metnin başındaki tam sayı bölümünü onluk tabanda okur. `Number(metin)` metnin tamamını sayısal bir değer olarak yorumlamaya çalışır. Sonuç dönüştürülemediğinde `NaN` olur. `Number.isNaN(deger)`, değerin `NaN` olup olmadığını sınar.

| Girdi metni | `parseInt(metin, 10)` | `Number(metin)` |
| --- | --- | --- |
| `"42"` | `42` | `42` |
| `"12abc"` | `12` | `NaN` |
| `"3.5"` | `3` | `3.5` |
| Boş metin `""` | `NaN` | `0` |

Özellikle boş girişin `Number()` ile `0` olmasına dikkat et. Boş alana ayrı bir açıklama göstermek için form örneğinde dönüşümden önce metni kontrol ediyoruz.

[Tür ve sayı dönüşümü örneğini aç](./01-tur-ve-sayi-donusumu.html)

## Diziden okunabilir metin oluşturmak

Dersin [döngü örneğinde](../04-kosullar-ve-donguler.html) bir sayacı artırarak değerleri sırayla işledik. Dizi, birden fazla değeri sırayla tutar. İlk öğeye `[0]` ile ulaşılır. `.length` öğe sayısını verir. `push()` dizinin sonuna yeni bir değer ekler.

~~~js
const konular = ["Değişkenler", "Döngüler"];

konular.push("Fonksiyonlar");
console.log(konular[0]);          // "Değişkenler"
console.log(konular.length);      // 3
console.log(konular.join(" / ")); // "Değişkenler / Döngüler / Fonksiyonlar"
~~~

`join()` araya verdiğin ayırıcıyı koyarak bir metin döndürür. Dizideki öğeler ve sıraları korunur. Ayırıcıyı `", "` veya `" / "` yaparak yalnızca görüntülenen metni değiştirebilirsin.

[Diziler ve join uygulamasını aç](./02-dizi-ve-join.html)

## Form gönderimi ve girdi doğrulama

Dersin [hesap makinesinde](../07-hesap-makinesi.html) hesabı düğmenin `click` olayı başlatır. Bu uygulamada **Topla** düğmesi bir formun içindedir. Düğmeyi etkinleştirdiğinde veya bir metin alanındayken Enter tuşuna bastığında formun `submit` olayı çalışır.

1. `olay.preventDefault()` ile tarayıcının normal form gönderimini durdur. Böylece sonucu aynı sayfada yazabilirsin.
2. Her metni `trim()` ile baştaki ve sondaki boşluklarından arındır. Alanlardan biri boşsa bir açıklama göster.
3. Metinleri `Number()` ile sayıya dönüştür. `Number.isSafeInteger()` ile dönüşümün güvenli bir tam sayı ürettiğini kontrol et.
4. İki sayıyı topla ve sonucu da aynı kontrolden geçir. Güvenli iki tam sayının toplamı güvenli aralığın dışına çıkabilir.

JavaScript’in `number` türünde güvenli tam sayı aralığı −9.007.199.254.740.991 ile +9.007.199.254.740.991 arasındadır. `Number.isSafeInteger()` bu aralığa ve değerin tam sayı olmasına bakar. `3.5`, `NaN` ve bu sınırın dışındaki değerler için `false` döner.

| Deneme | Beklenen |
| --- | --- |
| 4 ve 6 | Toplam 10 |
| Bir alan boş | İki alanı doldurma mesajı |
| 3.5 ve 2 | Güvenli tam sayı girme mesajı |
| 9007199254740991 ve 1 | Toplamın güvenli aralığı aştığı mesajı |

[Form ve geçerli girdi örneğini aç](./03-form-ve-gecerli-girdi.html)
