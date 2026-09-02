<!-- breadcrumb -->
[Ana Sayfa](Home) › [Giriş](nodes-input) › Kaydırıcı

‹ Önceki: [Giriş](nodes-input) | Sonraki: [Sayı](node-number) ›

# Düğüm Kütüphanesi

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-slider.png" width="60" alt="Kaydırıcı düğüm simgesi">&nbsp;&nbsp;&nbsp;Kaydırıcı (düğüm)</h1>

*Aynı anda birçok girişe bağlayabileceğin sürüklenebilir bir sayı kaynağı.*

<p align="center"><a href="../images/tr/diagrams/node-slider.png"><img src="../images/tr/diagrams/node-slider.png" width="282" alt="Kaydırıcı düğüm şeması"></a></p>

**Kaydırıcı**, düğüm grafiğinin iş atı girişidir: sürükleyerek ayarladığınız, istediğiniz kadar aşağı akış girişine bağlanabilen bir sayı. Tüm düğüm grafiği canlı olduğundan, kaydırıcıyı sürüklemek onun beslediği her şeyi gerçek zamanlı günceller — bir tekrar sayısı, bir açı, bir yarıçap, bir boşluk.

Bir kaydırıcı yalnızca kendi serisindeki değerlere iner — **Min**'inden başlayıp **Adım** kadar artarak (Min, Min + Adım, Min + 2·Adım, …) **Maks**'a kadar. İster sürükleyin, ister bir değer yazın, ister yapılandırma iletişim kutusunda ayarlayın — sonuç o serinin gerçek bir üyesine oturur.

**Kategori:** Giriş · **Ekle menüsü:** Giriş ▸ Kaydırıcı

## Çıkışlar

- **Değer** (sayı) — kaydırıcının şu anki değeri.

## Yapılandırma

Yapılandırmasını açmak ve şunları ayarlamak için kaydırıcının sayısına çift tıklayın:

- **Değer** — şu anki değer (seriye oturtulmuş).
- **Min** / **Maks** — aralığın uçları.
- **Adım** — izin verilen değerler arasındaki artış.

> [!TIP]
> Nadiren değiştireceğiniz sabit bir sabit istediğinizde bunun yerine bir **Sayı** düğümüne, sizin için bir seriden seçilen bir değer istediğinizde ise bir **Rastgele** düğümüne başvurun. Bkz. [Giriş düğümleri](nodes-input).
