# Hafta 10 · CSS Seçicileri, Etkileşim ve Yerleşim

[← Haftalık ilerleme matrisi](../README.md) · [Hafta 07 · CSS temelleri](../hafta-07/) · [Uygulama dosyaları ↓](#uygulama-dosyaları)

Bir CSS kuralını yazarken önce **hangi öğeyi seçtiğini**, sonra **hangi durumda çalıştığını** ve **öğenin ekranda nasıl yerleştiğini** belirle. Bu hafta, iç içe kutular ve düğmeler üzerinden başlayıp sözde öğelere, dönüşümlere ve katman sırasına geçiyoruz.

| Bölüm | Uygulama |
| --- | --- |
| [İç içe öğeleri seçmek](#iç-içe-öğeleri-seçmek) | Kutu içindeki tüm paragraflarla doğrudan çocukları karşılaştır |
| [Öğe durumlarına stil vermek](#öğe-durumlarına-stil-vermek) | Düğmeye gel, basılı tut ve Tab ile bir alana odaklan |
| [Sözde öğeler ve üretilen içerik](#sözde-öğeler-ve-üretilen-içerik) | Metne işaret ekle, ilk satırı ve seçimi biçimlendir |
| [CSS ölçüleri](#css-ölçüleri) | `px`, `%`, `em` ve `rem` değerlerinin referansını bul |
| [Dönüşüm ve geçiş](#dönüşüm-ve-geçiş) | Bir kutuyu döndür, ölçekle ve değişimin süresini belirle |
| [Display ve normal akış](#display-ve-normal-akış) | Blok, satır içi ve satır içi blok davranışlarını karşılaştır |
| [Konumlandırma ve katman sırası](#konumlandırma-ve-katman-sırası) | Sabit öğeleri ve üst üste binen kutuları incele |

---

## İç içe öğeleri seçmek

`style` niteliği HTML’de doğrudan tek bir öğeye yazılır. Bir görünümü birkaç öğede kullanmak için sınıf tanımlamak daha pratiktir. Kutu örneğini değiştirirken `padding` iç boşluğu, `margin` dış boşluğu, `border-radius` köşeleri ve `overflow: hidden` taşan içeriğin kırpılmasını kontrol eder. [CSS temelleri · Hafta 07](../hafta-07/)

Önceki CSS uygulamalarında `p` etiket adıyla, `.kart` sınıf adıyla ve `#duyuru` kimlikle seçim yapıyordu. Sayfa büyüdüğünde bir öğenin **HTML ağacındaki ilişkisini** de seçiciye ekleyebilirsin.

~~~html
<div class="kart">
  <h2>Duyurular</h2>
  <p>Doğrudan çocuk paragrafı.</p>
  <div class="ic-kutu">
    <p>İç kutudaki paragraf.</p>
  </div>
</div>
<p>Kartın dışındaki paragraf.</p>
~~~

| Seçici | Örnekte eşleşen öğe |
| --- | --- |
| `.kart p` | Kartın içindeki iki paragraf |
| `.kart > p` | Yalnızca kartın doğrudan çocuğu olan ilk paragraf |
| `.kart, h2` | Kart ve tüm `h2` başlıkları. Her seçici ayrı değerlendirilir. |
| `*` | Tüm öğeler |

`>` yalnızca **doğrudan çocuk olma şartı** koyar. Bir kapsayıcıda birden fazla doğrudan `p` çocuğu varsa hepsi eşleşir.

### Kalıtım ve kuralların önceliği

~~~css
.kart {
  color: #253b53;
  font-weight: 700;
  background-color: #e8eff6;
  border: 1px solid #9fb4c8;
}

.kart p { color: #1d4f9a; }
.kart > p { border-left: 3px solid #1d4f9a; }
~~~

`.kart p` iki paragrafın da yazı rengini doğrudan belirler. Paragrafların yazı kalınlığını değiştiren ayrı bir bildirim yoksa `font-weight` üstten kalıtılabilir. Arka plan ve kenarlık normalde kalıtılmaz. İç kutu saydamsa dış kutunun arka planı onun arkasından görünmeye devam eder.

Aynı öğenin aynı özelliği için iki bildirim yarışıyorsa, dersteki normal yazar stillerinde önce seçicinin **özgüllüğüne**, özgüllük eşitse **yazım sırasına** bakılır. Örneğin `.kart p`, dosyada daha sonra yazılan bir `p` kuralından daha özgüldür. `!important` bir bildirimin önem düzeyini değiştirir. Kazananı bulmak için [Hafta 07’deki öncelik örneğine](../hafta-07/README.md#05--bildirim-önceliği-ve-important) de bakabilirsin.

[Seçici karşılaştırmasını aç](./01-seciciler.html)

---

## Öğe durumlarına stil vermek

Sözde sınıflar, uygun duruma geçtiğinde mevcut bir öğeyle eşleşir. Örneğin düğmenin normal stili bir CSS kuralında, işaretçi üzerine geldiğinde uygulanacak farklılık başka bir kuralda yazılır.

| Durum | Ne zaman eşleşir? |
| --- | --- |
| `:hover` | Fare gibi bir işaretçi öğenin üzerindeyken |
| `:active` | Öğenin etkinleştirildiği sırada. Fare düğmesini basılı tutmak buna örnektir. |
| `:focus` | Öğenin odağı aldığı sürece. Bir giriş alanına tıklayınca veya Tab ile gelince gözlenebilir. |

~~~css
.dugme {
  background-color: white;
  border: 1px solid gray;
}
.dugme:hover { background-color: lightblue; }
.dugme:active { background-color: lightgreen; }
~~~

`:active` geçici bir durumdur. Düğmeyi bırakınca çoğu durumda sona erer. `:focus` ise odak başka bir öğeye geçene kadar sürebilir. Aynı anda birden çok seçici eşleşebilir. Yukarıda fare basılıyken iki kural da arka planı değiştirebileceği için, eşit özgüllükteki `:active` kuralı daha sonra yazılmıştır.

### Form alanında border, outline ve placeholder

~~~html
<label for="not">Örnek metin</label>
<input id="not" placeholder="Örneğin CSS">
~~~

~~~css
#not { border: 3px dotted gray; }
#not:focus {
  border: 3px solid navy;
  outline: 2px solid navy;
}
~~~

`border` öğenin kenarlığıdır ve kutunun ölçüsünü etkileyebilir. `outline` kutunun dışında çizilir ve yerleşimde alan kaplamaz. `placeholder` alan boştayken kısa bir örnek gösterir. Alanın adı `label` öğesinde kalır.

[Durum seçicileri deneyini aç](./02-durum-secicileri.html)

---

## Sözde öğeler ve üretilen içerik

Sözde sınıf, var olan bir öğenin belirli bir durumuna veya konumuna uyar. Örneğin `a:hover` işaretçi üzerindeyken bağlantıyı seçer. Sözde öğe ise bir öğenin parçasına veya tarayıcının ürettiği bir kutuya stil verir. Bunun için `p::first-line` gibi çift iki noktalı yazım kullanılır.

### Öğenin içine başta ve sonda içerik eklemek

`::before` mevcut içeriğin önünde, `::after` sonrasında yer alır. İkisi de kuralın uygulandığı öğenin **içinde** üretilir. Paragrafın dışına ikinci bir HTML paragrafı eklenmez.

~~~html
<p class="ornek">CSS ders notları</p>
~~~

~~~css
.ornek::before { content: "["; }
.ornek::after  { content: "]"; }
~~~

Ekranda `[CSS ders notları]` görünür. Köşeli ayraçlar `content` ile eklenir. Örneğin `.ornek::before` içindeki `content` satırını silince soldaki ayraç kaybolur.

### İlk harf, ilk satır ve metin seçimi

| Seçici | Neyi biçimlendirir? | Örnek |
| --- | --- | --- |
| `p::first-letter` | Paragrafın ilk satırındaki ilk harfi. Bazı noktalama işaretleri de kapsama girebilir. | `font-size: 2em` |
| `p::first-line` | Paragrafın tarayıcıda görünen ilk satırını | `font-weight: 700` |
| `p::selection` | O paragrafta kullanıcının işaretlediği metni | `background-color: gold` |

`::first-line` satır sonunu HTML kaynak dosyasındaki satırlardan çıkarmaz. Pencere daralınca ilk satıra daha az kelime sığar. Kural yeni ilk satıra uygulanır. Bu seçiciler bütün CSS özelliklerini kabul etmez. Örneğin `::selection` için metin ve arka plan rengini değiştirerek dene.

[Sözde öğeler uygulamasını aç](./03-sozde-ogeler.html)

---

## CSS ölçüleri

Her değeri okurken neye göre hesaplandığını kontrol et. Özellikle `em`, `rem` ve `%` için tek bir piksel karşılığı yoktur.

| Birim | Referans | Örnek |
| --- | --- | --- |
| `px` | CSS pikseli | `width: 160px` |
| `%` | Kullanıldığı özelliğe göre değişir. Çoğu normal akış kutusunda `width` için kapsayan bloğun genişliğidir. | Kapsayan blok 400 CSS pikseliyse `width: 50%` değeri 200 CSS pikseli olarak hesaplanır. |
| `em` | `font-size` yazarken üst öğenin yazı boyutuna göre hesaplanır. `padding` gibi özelliklerde genellikle öğenin kendi yazı boyutunu kullanır. | Üst öğe 20 px ise `font-size: 1.2em` 24 px olur. Bu öğede `padding: 1em` 24 px olur. |
| `rem` | Kök öğenin (`html`) yazı boyutu | Kök yazı boyutu 16 px ise `1.5rem` 24 px olur. |
| `deg` | Açı, derece cinsinden | `rotate(20deg)` |
| `s`, `ms` | Zaman | `0.4s` ile `400ms` aynı süreyi belirtir. |

`width: 50%` örneğinde referans kapsayıcının genişliğidir. Kapsayıcı daralınca yüzdeyle verilen genişlik de değişir. Yanındaki `120px` örneği aynı ölçüde kalır.

[Ölçüleri karşılaştır](./05-akista-yerlesim.html)

---

## Dönüşüm ve geçiş

**`transform` görünümde ne değişeceğini, `transition` değişimin hangi sürede gerçekleşeceğini belirtir.** İkisi ayrı özelliklerdir. Bir kutunun ölçeği geçişsiz de değişebilir. Arka plan rengi, dönüşüm kullanmadan da geçiş yapabilir.

### Döndürmek ve ölçeklemek

| İşlev | Ekrandaki etkisi |
| --- | --- |
| `rotate(20deg)` | Kutuyu 20 derece döndürür. `rotate(20)` geçerli bir açı gösterimi değildir. |
| `scale(.9)` ve `scale(1.1)` | Kutuyu iki eksende %10 küçültür veya %10 büyütür. `1` özgün ölçeği korur. |
| `scaleX(1.2)` | Yalnızca yatay ölçekte %20 büyütür. |

`transform` genellikle öğenin normal akışta ayrılan yerini değiştirmez. Bu nedenle `scale(1.2)` ile büyüyen bir kutu komşusunun üstüne görsel olarak taşabilir. `width` değiştirmek ise kutunun yerleşim ölçüsünü değiştirir ve komşu öğelerin konumunu etkileyebilir.

### İki değişiklik, iki ayrı süre

~~~css
.genisleyen {
  width: 40%;
  background-color: lightblue;
  transition: width 400ms ease, background-color 1s ease;
}

.genisleyen:hover {
  width: 70%;
  background-color: lightgreen;
}
~~~

`transition` satırındaki ilk tanım genişliğe, ikinci tanım arka plan rengine uygulanır. İşaretçi kutuya gelince genişlik %40’tan %70’e 400 ms’de çıkar. Renk değişimi 1 saniyede tamamlanır. `ease` geçişin hızının süre boyunca nasıl değişeceğini belirtir. Tanım temel kurala yazıldığı için işaretçi ayrıldığında geri dönüş de geçişli olur.

[Dönüşüm ve geçiş deneyini aç](./04-donusum-ve-gecis.html)

---

## Display ve normal akış

Normal akışta paragraf ve `div` gibi blok öğeler genellikle yeni satırdan başlar. `span` ve metin bağlantısı gibi satır içi öğeler ise satırdaki metne katılır. `display`, öğenin çevresindekilerle bu ilişkiyi belirleyebilir.

| Değer | Satırdaki davranış | `width` ve `height` |
| --- | --- | --- |
| `block` | Yeni satırdan başlar. Genişlik `auto` ise genellikle kullanılabilir alanı doldurur. | Uygulanır. |
| `inline` | Satır içindeki metinle birlikte dizilir. | Düz bir `span` kutusuna uygulanmaz. `img` gibi satır içi görseller boyutlandırılabilir. |
| `inline-block` | Yer varsa aynı satırda durur. Sığmadığında kutu olarak bir sonraki satıra geçebilir. | Uygulanır. |

~~~css
.menu-oge {
  display: inline-block;
  width: 8rem;
  padding: .5rem;
}
~~~

Satır içi bloklar arasında HTML kaynak dosyasındaki boşluklar görünebilir. Pencereyi daraltarak satıra sığmayan kutunun bir sonraki satıra geçişini görebilirsin.

[Blok ve satır içi yerleşimi karşılaştır](./05-akista-yerlesim.html)

---

## Konumlandırma ve katman sırası

`position`, bir kutunun normal akışla ilişkisini ve `top`, `right`, `bottom`, `left` uzaklıklarının nasıl yorumlanacağını belirler.

| Değer | Normal akıştaki yeri | Uzaklık neye göre ölçülür? |
| --- | --- | --- |
| `static` | Yerini korur. Varsayılan davranıştır. | Konum uzaklıkları uygulanmaz. |
| `relative` | Kutunun başlangıçta ayrılan yeri korunur. | Kutunun akıştaki başlangıç konumuna göre kaydırılır. |
| `absolute` | Akıştan çıkar. Komşu öğeler onun için yer ayırmaz. | Tipik bir örnekte, `position` değeri `static` olmayan en yakın ataya göre yerleşir. Böyle bir ata yoksa başlangıç kapsayan bloğuna döner. |
| `fixed` | Akıştan çıkar. | Genellikle tarayıcı görünüm alanına göre yerleşir ve ana sayfa kayarken aynı yerde görünür. |
| `sticky` | Akıştaki yeri korunur. | Kaydırma belirlenen eşiğe gelince, kaydırma alanı ve kapsayıcı sınırları içinde tutunur. Örneğin `top: 0`. |

### Kart köşesi ile ekran köşesi

~~~css
.kart { position: relative; }

.kart-etiketi {
  position: absolute;
  top: 8px;
  right: 8px;
}

.sabit-kisayol {
  position: fixed;
  right: 12px;
  bottom: 12px;
}
~~~

`.kart-etiketi` kartın köşesine, `.sabit-kisayol` ise bu örnekte tarayıcının sağ alt köşesine yerleşir. Kartın `position: relative` bildirimini kaldırıp etiketin nasıl yer değiştirdiğini gözle.

`sticky` ilk başta içerikle birlikte hareket eder. Örneğin başlık üst kenara 10 px kalınca tutunsun istiyorsan `top: 10px` yaz. Dikey eksende hem `top` hem `bottom` değeri `auto` kalırsa o eksende tutunacağı bir eşik oluşmaz. Çalışmıyorsa hangi kapsayıcının kaydığını ve başlığın hareket edebileceği alanı kontrol et.

### Hangi kutu üstte kalır?

Aynı yığılma bağlamında üst üste duran iki konumlandırılmış öğede, daha büyük `z-index` değeri genellikle öndeki katmanı belirler. Konum koordinatları değişmez. Örneğin iki kutuya aynı `top` ve `left` verip ilkine `z-index: 1`, ikincisine `z-index: 2` yazdığında ikinci kutu üstte görünür.

Uygulamada iki kutu aynı kapsayıcının içinde kısmen üst üste gelir. Birinci kutunun `z-index` değerini `1` yerine `3` yazarsan birinci kutu öne geçer.

[Konumlandırma ve katman deneyini aç](./06-konumlandirma.html)

---

## Uygulama dosyaları

HTML dosyalarını tarayıcıda aç. Düzenlemeyi denemek için DevTools’ta bir bildirimi geçici olarak kapat veya dosyayı editörde açıp değerleri değiştir.

| Dosya | İlk deney |
| --- | --- |
| [Seçiciler](./01-seciciler.html) | `.kart > p` içindeki `>` işaretini boşlukla değiştir. Çizginin iç kutudaki paragrafa da geçtiğini gör. |
| [Durum seçicileri](./02-durum-secicileri.html) | Düğme üzerinde fareyi beklet, basılı tut ve bırak. Sonra Tab ile giriş alanına geç. |
| [Sözde öğeler](./03-sozde-ogeler.html) | `content` bildirimini kapat. Paragrafın genişliğini değiştirerek ilk satırın yeniden hesaplanmasını gözle. |
| [Dönüşüm ve geçiş](./04-donusum-ve-gecis.html) | Yatay büyütme ve eş oranlı büyütmeyi karşılaştır. Ardından genişlik ile renk geçişinin sürelerine bak. |
| [Sayfa akışı ve ölçüler](./05-akista-yerlesim.html) | Aynı üç öğeyi farklı `display` değerleriyle karşılaştır. Pencereyi daralt ve yüzde genişliğin nasıl değiştiğine bak. |
| [Konumlandırma ve katmanlar](./06-konumlandirma.html) | Birinci kutunun `z-index` değerini değiştir. Kaydırma alanındaki yapışkan başlığı ve ekran köşesindeki sabit kutuyu karşılaştır. |

## Kendini kontrol et

<details>
<summary>Kartın içinde iki farklı derinlikte duran paragrafları tek seçiciyle nasıl hedeflersin?</summary>

`.kart p` kartın altında hangi derinlikte olursa olsun paragraflarla eşleşir. `.kart > p` yalnızca doğrudan çocukları seçer.

</details>

<details>
<summary>Bir öğe büyüdüğünde yanındaki öğenin de yer değiştirmesi gerekiyorsa neyi karşılaştırırsın?</summary>

`scale()` görüntüyü büyütür ve akışta ayrılan başlangıç alanını korur. `width` kutunun yerleşimdeki boyutunu değiştirir. İstenen hareket komşuları da etkileyecekse kutunun genişliğini değiştirmeyi dene.

</details>

<details>
<summary>Mutlak konumlu bir rozet kartın köşesine oturmuyorsa önce nereye bakarsın?</summary>

Kartın konumlandırma referansı olup olmadığını kontrol et. Çoğu basit örnekte kartta `position: relative`, rozet üzerinde `position: absolute` ve uygun uzaklıklar bulunur.

</details>

[↑ Hafta 10 başına dön](#hafta-10--css-seçicileri-etkileşim-ve-yerleşim)
