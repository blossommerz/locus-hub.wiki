<!-- breadcrumb -->
[Ana Sayfa](Home) › Giriş

‹ Önceki: [Genel bakış](node-library) | Sonraki: [Kaydırıcı](node-slider) ›

# Düğüm Kütüphanesi

<!-- /breadcrumb -->

<h1><img src="../images/icons/nodes-input.png" width="60" alt="">&nbsp;&nbsp;&nbsp;Giriş düğümleri</h1>

*Düğüm paletinin Giriş kategorisi.*

<p align="center"><a href="../images/tr/diagrams/nodes-input-family.png"><img src="../images/tr/diagrams/nodes-input-family.png" width="100%" alt="Bir düğüm grafiği. Solda, yukarıdan aşağıya istiflenmiş üç kaynak düğümü: Yarıçap adında bir Kaydırıcı (60'ta bir tutamaç) sayı çıkışıyla, açık (doğru) konuma alınmış bir Anahtar mantıksal çıkışıyla, ve bir basma kontrolü ile bir tetikleyici çıkışı olan bir Düğme. Kaydırıcının sayı kablosu bir Çember: Merkez Yarıçap düğümünün Yarıçap girişini besliyor; Çemberin bölge çıkışı Döndür'ün Geometri'sini besliyor; Anahtarın mantıksal kablosu Döndür'ün Orijinali koru girişini besliyor; Döndür'ün çıkışı bir Önizleme'yi ve bir Kesişim sayımı'nı besliyor; Düğmenin tetikleyici kablosu Kesişim sayımı'nın Hesapla girişini besliyor."></a></p>

*Giriş düğümleri, değerlerin bir düğüm grafiğine girdiği yerdir. Her biri tek tür bir değer üretir — bir Kaydırıcı veya Sayı bir **sayı** verir, bir Anahtar bir **doğru/yanlış** verir, bir Düğme bir **tetikleyici** verir — bunu aşağı akışta eşleşen bir girişe kablolarsın. Yukarıda: bir Kaydırıcı bir çemberin yarıçapını yönlendiriyor, bir Anahtar Döndür'ün Orijinali koru'sunu çeviriyor ve bir Düğme Kesişim sayımı'nın Hesapla'sını ateşliyor.*

Bunları düğüm menüsündeki **Giriş**'ten ekleyin. Her biri kendi sayfasına bağlanır.

<img src="../images/icons/node-slider.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Kaydırıcı](node-slider)** — birçok girişe bağlayabileceğin bir sayı kaynağı.

<img src="../images/icons/node-number.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Sayı](node-number)** — bir sayı sabiti; yenisini girmek için değerine tıklayın.

<img src="../images/icons/node-text.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Metin](node-text)** — bir metin dizesi kaynağı; yazmak için çift tıklayın. Desene göre koru'nun Deseni gibi dize girişlerini besler.

<img src="../images/icons/node-toggle.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Anahtar](node-toggle)** — bir doğru/yanlış kaynağı; Orijinali koru gibi mantıksal bir girişe bağlayın.

<img src="../images/icons/node-color.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Renk](node-color)** — bir RGBA renk kaynağı; rengi vektör olarak verir.

<img src="../images/icons/node-random.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Rastgele](node-random)** — tohumlu bir rastgele sayı, Kaydırıcı'nın rastgele kuzeni.

<img src="../images/icons/node-button.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Düğme](node-button)** — basıldığında bir darbe yayar; o düğümü çalıştırmak için bir tetikleyici girişine bağlayın.
