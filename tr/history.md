<!-- breadcrumb -->
[Ana Sayfa](Home) › Locus Nasıl Ortaya Çıktı

‹ Önceki: [Hoş geldiniz](welcome) | Sonraki: [Topluluk ve destek](community) ›

# Başlarken

<!-- /breadcrumb -->

# Locus Nasıl Ortaya Çıktı

*Bir Blender denemesinden, eğrileri tam olarak işleyen yerel bir geometri uygulamasına giden yol.*

Locus, bir kararla başladı: duvar kağıdı simetri gruplarını, üretim için tasarımı yönlendirmenin bir yolu olarak ciddiye almak. Açık soru, bunun ne ile inşa edileceğiydi.

En sevdiğim 3D program olan Blender'da, geometri düğümlerini kullanarak başladım. Simetriyi çalışır hâle getirdi — ama eğrisel şekillere geçtiğim anda, bir köşe/kenar/yüz modelinin sınırları ortaya çıktı. Bir mesh bir eğriye ancak yaklaşabilir, hatta basit parametrik eğriler bile gerçekten mümkün değildi.

Bu yüzden simetri sistemlerini Rhino ve Grasshopper'da yeniden yazdım. Bu, geometrinin çoğunu çözdü, ama aracın kendisi yavaş ve hantal hissettirdi — güçlü, ama temiz geometrik çalışmaya hiçbir zaman tam olarak uymadı.

Sonunda sıfırdan, ince bir web uygulaması olarak yeniden başladım. Uygulama büyüdükçe, giderek daha fazlası gerçek, derlenmiş bir arka uç gerektirdi — ve Locus bugün tam olarak bu: Mac veya Windows için yerel bir uygulamaya derlenen, baştan sona tam doğru doğru-ve-yay geometrisine sahip bir Tauri ve Rust uygulaması.

Son parça, bunu kimlerin kullanabileceğini düşünmekten geldi. Herkes İngilizce konuşmuyor — bu yüzden kelimelere dayanmak yerine, Locus'un şimdi sahip olduğu, araçların resimlerle konuştuğu simge tabanlı arayüzü inşa ettim.

## İlgili

- [Locus Studio'ya Hoş Geldiniz](welcome) — ne olduğu ve iki pencerenin nasıl bir araya geldiği.
