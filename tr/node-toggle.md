<!-- breadcrumb -->
[Ana Sayfa](Home) › [Giriş](nodes-input) › Anahtar

‹ Önceki: [Metin](node-text) | Sonraki: [Renk](node-color) ›

# Düğüm Kütüphanesi

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-toggle.png" width="60" alt="Anahtar düğümü simgesi">&nbsp;&nbsp;&nbsp;Anahtar (düğüm)</h1>

*Düğüm grafiğinin mantıksal girişleri için bir doğru/yanlış kaynağı.*

<p align="center"><a href="../images/tr/diagrams/node-toggle.png"><img src="../images/tr/diagrams/node-toggle.png" width="282" alt="Anahtar düğümü diyagramı"></a></p>

**Anahtar**, tek bir açık/kapalı değer çıkarır. Onu herhangi bir mantıksal girişe bağlayın — örneğin bir dönüştürme düğümünün bir **Add OG** ("orijinali koru") girişine — düğüm grafiğini yeniden kurmadan o davranışı açıp kapatmak için.

**Kategori:** Giriş · **Ekle menüsü:** Giriş ▸ Anahtar

## Çıkışlar

- **Value** (mantıksal) — anahtarın durumuna göre `true` veya `false`.

> [!NOTE]
> Anahtar, özellikle mantıksal girişleri besler. Ayrık değerler arasında geçiş yapan bir sayı için, bunun yerine bir [Kaydırıcı](node-slider) veya [Sayı](node-number) kullanın.
