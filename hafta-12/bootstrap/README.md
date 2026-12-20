# Bootstrap’a Giriş

[← 12. hafta](../README.md)

Bir yazıyı mavi yapmak istediğini düşün. HTML ile yazının bir paragraf olduğunu belirtirsin. Yazının rengini ise CSS belirler. **Bootstrap**, renkler, butonlar ve sayfa düzeni için önceden hazırlanmış CSS kuralları sunar. Bu kuralları kullanmak için HTML etiketine uygun sınıf adını eklersin.

Bu bölümde yalnızca Bootstrap’ın CSS dosyasını kullanacağız. Her örneği kendi başına tarayıcıda açabilirsin.

| Örnek dosyası | Bu örnekte hangi soruyu cevaplayacağız? |
| --- | --- |
| [01 · İlk sınıf](./01-ilk-sinif.html) | `class` yazdığımda ne değişir? |
| [02 · Butonlar](./02-butonlar.html) | Aynı etikete iki sınıf nasıl eklenir? |
| [03 · Mesaj kutuları](./03-mesaj-kutulari.html) | Bir kutunun rengini mesajın anlamına göre nasıl seçerim? |
| [04 · Sütunlar](./04-sutunlar.html) | İki kutuyu nasıl yan yana yerleştiririm? |

## 1. Bootstrap’ı sayfaya eklemek

Aşağıdaki kod çalışır bir HTML sayfasıdır. Boş bir dosyaya kopyalayıp `ilk-sayfam.html` adıyla kaydedebilirsin. Hazır bir dosyadan ilerlemek istersen [ilk örneği](./01-ilk-sinif.html) aç.

~~~html
<!doctype html>
<html lang="tr">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>İlk Bootstrap sayfam</title>
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.9/dist/css/bootstrap.min.css">
</head>
<body>
  <p>Merhaba dünya!</p>
  <p class="text-primary">Merhaba dünya!</p>
</body>
</html>
~~~

**Sayfayı açtığında** aynı cümleyi iki kez görürsün. İlk cümle normal metin renginde, ikinci cümle mavi görünür. Önce bu farkı oluşturan iki satırı inceleyelim.

### Tarayıcı renk bilgisini nereden alıyor?

~~~html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.9/dist/css/bootstrap.min.css">
~~~

Bu satır `head` bölümüne yazılır. `rel="stylesheet"` tarayıcıya bir stil dosyası yükleyeceğini söyler. `href` o dosyanın adresidir. Tarayıcı bu adresten Bootstrap’ın CSS dosyasını indirir. Böylece dosyada tanımlı sınıfları sayfanda kullanabilirsin.

### Renk hangi paragrafa uygulanıyor?

~~~html
<p class="text-primary">Merhaba dünya!</p>
~~~

- `<p>` bir paragraf başlatır. `</p>` paragrafı bitirir.
- `class`, bu öğeye hangi sınıfları verdiğini belirtir. Bir sınıfı, bir grup CSS kuralına verilmiş ad olarak düşünebilirsin.
- `text-primary` Bootstrap’ta metne ana tema rengini veren sınıftır. Burada kullandığımız varsayılan renk mavidir.

İlk paragrafın etiketinde `text-primary` yoktur. Bu yüzden yalnızca ikinci paragraf mavi görünür.

**Sen dene.** İkinci paragraftaki `text-primary` yerine `text-success` yaz. Kaydet ve sayfayı yenile. İkinci yazı yeşile döner. Şimdi `class="text-success"` kısmını tamamen kaldır. İki cümle yeniden aynı renkte görünür.

> [!TIP]
> Hazır dosyalarda `<main class="container mt-4">` satırını göreceksin. `main` ana içeriği kapsar. `container` içeriğin sayfa kenarlarına yapışmasını önler. `mt-4` yukarıda boşluk bırakır. Buradaki `4`, Bootstrap’ın boşluk ölçeğindeki bir adımdır.

## 2. Bir butona iki sınıf vermek

[02 · Butonlar](./02-butonlar.html) dosyasını aç. Üç butonda da aynı yazı var. Her adımda yalnızca `class` bölümüne bak.

~~~html
<button type="button">Kaydet</button>
<button type="button" class="btn">Kaydet</button>
<button type="button" class="btn btn-primary">Kaydet</button>
~~~

| Adım | Eklenen sınıf | Ekranda ne görürsün? |
| --- | --- | --- |
| 1 | Sınıf yok | Tarayıcının temel buton görünümünü görürsün. |
| 2 | `btn` | Yazının çevresindeki boşluk ve kenarlık biçimi değişir. Zemin saydam olduğu için buton sade bir yazı gibi görünebilir. |
| 3 | `btn-primary` | Aynı buton mavi zemin ve beyaz yazıyla görünür. |

`class="btn btn-primary"` ifadesinde iki ayrı sınıf vardır. Aralarındaki boşluk onları birbirinden ayırır. `btn` temel buton biçimini, `btn-primary` ise renklerini belirler.

**Sen dene.** `btn` sınıfını yerinde bırak. Yanındaki sınıfı aşağıdaki seçeneklerden biriyle değiştir.

| Yazdığın değer | Beklenen görünüm |
| --- | --- |
| `class="btn btn-success"` | Yeşil buton |
| `class="btn btn-danger"` | Kırmızı buton |
| `class="btn btn-outline-primary"` | Mavi yazılı, mavi çerçeveli buton |

**Kaydet butonuna basınca ne olur?** Bu örnekte `type="button"` ile bir buton oluşturduk ve görünümünü düzenledik. Bir kaydetme işlemi tanımlamadığımız için tıkladığında dosya kaydedilmez.

## 3. Mesaj kutusu oluşturmak

[03 · Mesaj kutuları](./03-mesaj-kutulari.html) dosyasını aç. Bir dosyanın kaydedildiğini kullanıcıya bildirmek istediğimizi düşün.

~~~html
<div class="alert alert-success">Dosya kaydedildi.</div>
~~~

`div` içeriği bir arada tutan bir HTML öğesidir. `alert` bu öğeye kutu görünümü verir. `alert-success` ise başarı mesajı için açık yeşil bir arka plan ve koyu renkli bir yazı sağlar.

Buton örneğindeki kural burada da geçerli. Bir sınıf kutunun temel görünümünü, diğeri renklerini belirler.

| Amaç | Temel sınıf | Renk sınıfı | Örnek metin |
| --- | --- | --- | --- |
| Başarı | `alert` | `alert-success` | Dosya kaydedildi. |
| Uyarı | `alert` | `alert-warning` | Dosya adı boş bırakılamaz. |
| Hata | `alert` | `alert-danger` | Dosya kaydedilemedi. |

Bunlar sayfa içinde görünen mesajlardır. Her kutunun metni HTML dosyasına yazılmıştır. Örneği açtığında üçünü de aynı anda görürsün.

**Sen dene.** İlk kutunun altına bir bilgi mesajı ekle. Metni “Dosya bekliyor.” olsun. Önce kendin yaz, ardından cevabı aç.

<details>
<summary>Bilgi mesajının kodunu göster</summary>

~~~html
<div class="alert alert-info">Dosya bekliyor.</div>
~~~

`alert` kutu görünümünü korur. `alert-info` arka planı açık mavi yapar.

</details>

## 4. İki kutuyu yan yana yerleştirmek

[04 · Sütunlar](./04-sutunlar.html) dosyasını aç. Şimdiye kadar kutular alt alta duruyordu. İki kutunun aynı satırı paylaşmasını istiyoruz.

Bootstrap’ın sütun sisteminde bir satırı **12 eşit parçaya** böldüğünü düşün. Bu parçaların altısını ilk kutuya, diğer altısını ikinci kutuya verirsen ikisi de satırın yarısını kaplar.

~~~html
<div class="row">
  <div class="col-6">Sol sütun</div>
  <div class="col-6">Sağ sütun</div>
</div>
~~~

Dıştaki `div`, `row` sınıfıyla bir satır oluşturur. İçteki iki `div` ise o satırın sütunlarıdır. `col-6` içindeki `6`, tek bir sütunun 12 parçadan kaçını kullanacağını söyler. Hazır dosyada sütunları ayırt etmek için içlerine renkli mesaj kutuları koyduk.

| Sol sütun | Sağ sütun | Sonuç |
| --- | --- | --- |
| `col-6` | `col-6` | İki sütun eşit genişlikte olur. |
| `col-4` | `col-8` | Sağ sütun solun iki katı genişlikte olur. |
| `col-8` | `col-4` | Sol sütun sağın iki katı genişlikte olur. |
| `col-12` | `col-12` | Her sütun tam satır kaplar. İkinci sütun alta geçer. |

**Sen dene.** İlk sütunu `col-4`, ikinciyi `col-8` yap. Sonra yalnızca ilkini `col-6` olarak değiştir. 6 + 8 toplamı 12’yi aştığı için ikinci sütunun alt satıra geçtiğini göreceksin.

## Kendini kontrol et

<details>
<summary>Bir paragraf yeşil, bir buton yeşil olacak. İkisine de aynı sınıfı mı verirsin?</summary>

Paragrafta `text-success`, butonda `btn btn-success` kullanırsın. İlkinde yazının, ikincisinde butonun zemininin yeşil olmasını istiyoruz.

</details>

<details>
<summary>İki sınıfı yazarken aralarına virgül koyarsan ne olur?</summary>

`class="btn, btn-primary"` yazarsan ilk sınıfın adı `btn,` olur. Tarayıcı bunu `btn` olarak tanımaz. Doğru yazım `class="btn btn-primary"` şeklindedir.

</details>

<details>
<summary>Bir satıra üç eşit sütun yerleştirmek için hangi sınıfı kullanırsın?</summary>

12 ÷ 3 = 4 olduğu için aynı `row` içine üç tane `col-4` yerleştirirsin.

</details>

**Renkler görünmüyorsa** internet bağlantını kontrol et. `link` satırının `head` içinde olduğundan ve dosya adresinin eksiksiz kopyalandığından emin ol. Ardından sınıf adındaki kısa çizgileri kontrol et.

[Bootstrap başlangıç belgesi](https://getbootstrap.com/docs/5.3/getting-started/introduction/) · [Butonlar](https://getbootstrap.com/docs/5.3/components/buttons/) · [Mesaj kutuları](https://getbootstrap.com/docs/5.3/components/alerts/) · [Sütun sistemi](https://getbootstrap.com/docs/5.3/layout/grid/)
