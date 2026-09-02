<!-- breadcrumb -->
[Ana Sayfa](Home) › Rastgele döşeme sistemi

‹ Önceki: [Simetri gösterimini okumak](symmetry-notation) | Sonraki: [Phyllotaxis](phyllotaxis) ›

# Desenler ve Simetri

<!-- /breadcrumb -->

# Rastgele döşeme sistemi

*Katı simetriyi korurken hücre başına döşeme karışımı saçan, bir duvar kağıdı grubu içinde denetimli rastgelelik.*

Bazen her hücrede aynı motifi istemezsiniz — çeşitlilik istersiniz. Her hücrenin birkaç döşemeden birini tuttuğu, mekanik değil canlı okunacak şekilde karıştırılmış — ama yine de gerçek bir simetri grubuna kilitlenmiş, böylece tekrar eder ve gürültü değil *desen* olarak okunan bir alan. İşte bu, rastgele döşeme sistemidir ve onu kullanan tasarımlar adlarında `_rand` taşır.

Numara **denetimli** rastgeleliktir. Saçılım hangi döşemenin nereye düştüğü konusunda rastgeledir, ama alttaki duvar kağıdı simetrisi katıdır — grubun her kuralı hâlâ geçerlidir. Aynı anda hem çeşitlilik hem yapı elde edersiniz.

## Yapı taşları

Rastgele döşeme cluster'ları birkaç küçük, sade dilli parçadan bir araya getirilir. Bunları nadiren elle bağlarsınız — `_rand` cluster'ları bunu sizin için yapar — ama her birinin ne yaptığını bilmek tüm işi öngörülebilir kılar.

### Liste uzunluğu + Rastgele

**Liste uzunluğu**, koleksiyonunda kaç döşeme olduğunu sayar. Ona altı döşemelik bir grup verin, altı diye rapor etsin.

**Rastgele**, tohumlu bir zar atışıdır. Ona bir aralık ve bir tohum verin, bir sayı üretsin — ama *aynı* tohum her zaman *aynı* sonucu üretir, bu yüzden desenin tekrarlanabilirdir. Liste uzunluğu'nu Rastgele'nin üst sınırına bağlayın, zarlar tam olarak sağladığınız kadar döşeme boyunca otomatik olarak atılsın. Bir döşeme ekleyin veya çıkarın, aralık kendini yeniden boyutlandırsın.

Rastgele ayrıca bir **nokta-başına** sürüm üretir: tek bir sayı yerine, sorulduğu her konumda bağımsız bir seçim çeker. Bu, tek bir Rastgele'nin kafesteki her hücreye farklı bir döşeme vermesini sağlayan şeydir.

### PlaceVariant — site başına döşeme seçmek

**PlaceVariant**, gerçek saçılımı yapan düğümdür. Her kafes sitesine bir kopya basar ve her sitede koleksiyonunun **hangi** üyesini bırakacağını bir indekse dayanarak seçer. Rastgele'nin nokta-başına çekilişlerini o indekse bağlayın, her hücre kendi döşemesini alsın — siz tohumu değiştirene kadar kararlı, gerçek bir karışım. Bunun yerine sabit bir sayı verin, her hücre aynı döşemeyi göstersin — tek bir seçeneği önizlemek için kullanışlıdır.

### Rastgele Nokta-başına — indekse göre kararlı tohumlama

Başlangıçta, nokta-başına çekiliş her hücrenin *konumuna* bağlıydı. Bu, sinir bozucu bir tuhaflığa neden oluyordu: tüm deseni taşıyın veya ölçekleyin, her hücre yeniden atılır, dikkatli düzenlemenizi karıştırırdı. Düzeltme, her çekilişi hücrenin uzaydaki yeri yerine **indeksine** — yayılma sırasındaki yerine — bağlar. Şimdi deseni dönüştürdüğünüzde karışım yerinde kalır; bir hücre kafesi taşırken, ölçeklerken veya döndürürken döşemesini korur.

> [!TIP]
> Bir `_rand` deseni tohuma dokunmadığınız halde yeniden karışıyorsa, bu eskiden konum-indeks sorunuydu. Güncel bir sürümde karışım dönüşümler boyunca sabit kalmalı — yalnızca tohumu değiştirmek onu yeniden karıştırır.

## Bütün döşemeleri sağlam tutmak

Bir döşeme genellikle tek bir şekilden fazlasıdır — birlikte bir birim oluşturan birkaç bölge. Saçılım, bir döşemeyi parçalarını birbirinden fırlatmadan, *bir bütün olarak* hareket ettirmelidir. Sistem bunu **bir seviyelik liste iç içeliğiyle** yapar: her döşemenin kendi birkaç bölgesini taşıyabildiği bir döşeme koleksiyonu. Liste uzunluğu, gevşek şekilleri değil *döşemeleri* sayar, PlaceVariant ise hücre başına tüm bir döşemeyi — tüm bölgeleriyle birlikte — basar. Bu iç içeliğin nasıl çalıştığı için bkz. [Listeler ve koleksiyonlar](lists-collections).

## Her grup için bir `_rand` cluster'ı

Her duvar kağıdı grubunun bir cluster ön ayarı olarak gönderildiği gibi, **17 grubun her biri de bir `_rand` ikizi olarak gönderilir** — `p1_rand`, `pm_rand`, `pgg_rand`, ta altıgen aileye kadar `p3m1`, `p31m`, `p6` ve `p6m`. Her ikiz, grubunun alanını ve kılavuzlarını tam olarak yeniden kullanır ve yalnızca desen adımını değiştirir: tek bir motifi dizmek yerine, hücre başına rastgele bir döşeme saçar. Onu bırakırsınız ve tek bir motif yerine bir döşeme **koleksiyonu** artı bir **tohum** beslersiniz. Her `_rand` cluster'ı çalıştığını görebilmeniz için kendi örnek dosyasıyla gelir.

## Kopya-başına rastgeleleştirme

Tek bir hücre içinde, bazı gruplar bir döşemenin birkaç kopyasını yapar — örneğin bir `p6` hücresi bir nokta etrafında altı kopyayı döndürür. Varsayılan olarak, altılı rozetin tamamı *aynı* rastgele seçilmiş döşemeyi gösterir. Altısının her birinin bağımsız olarak seçilmesini isterseniz — bir rozette altı farklı döşeme — **simetri-varyant** düğümleri bunu halleder: grubun tam döndürme veya yansıma kümesini her sitede basarlar ve **her kopya için**, yalnızca her hücre için değil, taze bir rastgele çekiliş alırlar. Bu, çeşitliliği hücre-başından kopya-başına taşır, daha zengin bir karışım için.

> [!NOTE]
> Aperiyodik döşemeler — Penrose döşemeleri ve benzerleri, ki bunlar asla tam olarak tekrarlamaz — **kapsam dışıdır**. Rastgele döşeme sistemi katı bir şekilde 17 tekrarlayan duvar kağıdı grubunun içinde kalır: döşemelerin düzenlemesi değişir, ama desen yine de düzlemi periyodik olarak döşer.

## İlgili

- [Listeler ve koleksiyonlar](lists-collections) — bütün döşemeleri sağlam tutan iç içelik.
- [17 duvar kağıdı grubu](wallpaper-groups) — her `_rand` ikizinin üzerine inşa edildiği gruplar.
