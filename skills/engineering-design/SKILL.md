---
name: engineering-design
description: İç teknik ihtiyaçlar için ürün altyapısını, veri yapılarını veya yazılım akışlarını sıfırdan tasarlayıp geliştirirken ya da mevcut yapıları iyileştirirken kullan.
---

# Yazılım tasarımı ve geliştirme

**Yazılım tasarımını bir ustalık işi olarak ele al.** İlk çalışan çözümü elde ettiğinde tasarımı bir kez de onu devralacak mühendisin gözünden incele. Bu kişi kodu izleyerek bir davranışın nedenini anlayabiliyor, bir hatanın kaynağını bulabiliyor ve bir kuralı ilgisiz akışlara dokunmadan değiştirebiliyor mu? Bu sorulardan biri zor cevaplanıyorsa tasarımı iyileştir. Bir sonraki değişikliğin sağlayacağı somut faydayı açıklayamıyorsan tasarımı o noktada bırak.

Karşılanacak ihtiyacı belirleyerek başla. Kullanıcı analiz istediyse bulguları ve başarı ölçütünü, tasarım istediyse gerekçeli tasarımı ve nasıl sınanacağını sun. Uygulama da istendiyse tasarımı küçük, test edilebilir adımlarla hayata geçir.

## İhtiyacı netleştir

- **Sıfırdan tasarımda** ilk gerçek kullanım senaryosunu tarif et. Kim veya hangi sistem, hangi koşulda, ne yapabilmeli? Gözlenebilir sonucu ve kabul ölçütünü belirle. Örneğin çevrimdışı bilet göstermeyi ilk kez tasarlıyorsan kabul senaryosu, önceden alınmış biletin internet bağlantısı olmadan açılabilmesidir.
- **Mevcut yapıyı iyileştirirken** akışı kodda izle. Kim etkileniyor, nerede fazladan iş yapılıyor, hangi davranışlar korunmalı? Başlangıç durumunu kaydet. Örneğin aynı işlem için yapılan ağ çağrılarını say veya bir kuralı değiştirmek için hangi modüllerin ayrı ayrı düzenlendiğini göster.
- Her iki durumda da tasarımı sınırlayan koşulları belirt. İhtiyaç ve başarı ölçütü netleşince çözüm araştırmasına geç.

## Araştır ve tasarımı seç

- Projede kod varsa yeni bir akış tasarlarken de ilgili modülleri, benzer akışları ve testleri incele. Aynı ihtiyacı karşılayan bir çözüm bulursan nerede kullanıldığını ve hangi koşullara dayandığını göster. Bağımsız sorumlulukları birbirine bağlamadan hangi parçaların yeniden kullanılabileceğini değerlendir.
- İnternette benzer kısıtları olan ekiplerin çözümlerini ve güncel araç veya framework’leri araştır. Odaklı araştırma sorularını daha düşük maliyetli ajanlara verebilirsin. Her ajandan kaynak bağlantısı, bulgu ve projenin kısıtlarına etkisini iste. Tasarım kararını veren ajan, seçimi etkileyen bulguları birincil kaynaklardan ve varsa proje kodundan doğrular.
- Aday çözümleri ihtiyaca uyum, projeye ekleme, bakım ve gerektiğinde çözümden çıkma maliyeti açısından karşılaştır. Seçimi belirleyen teknik bir varsayım açıkta kalırsa onu küçük bir deneyle sına.
- Veri yapısında hangi işlemlerin yapılacağını, verinin sahibini ve korunacak kuralları belirle. Akışta durumları, geçişleri ve sonucu etkileyen hata koşullarını tarif et. Ardından bu kararları karşılayan yerleşik tasarım desenlerini öncelikle değerlendir. Uygun deseni seçtiğinde dayandığı kuralları koru. Uygun bir desen bulamazsan ihtiyacı karşılayan en sade yapıyı tasarla.
- Seçilen çözümün hangi senaryoyu mümkün kıldığını veya hangi akışı iyileştirdiğini ve getirdiği maliyeti açıkla. Mevcut yapı ihtiyacı zaten karşılıyorsa ve alternatif somut bir kazanım sunmuyorsa mevcut yapıyı koru. Ortak bir arayüz veya kalıcı veri biçimi değişiyorsa mevcut tüketiciler ve eski veriler için geçişi de tasarla. İç metotları testlerden gelen bilgiyle şekillendirmeye açık tut.

## Tasarım kararını kullanıcıyla netleştir

Analiz veya tasarım sırasında teknik bir belirsizliği önce erişebildiğin kod, test veya belgelerle aydınlat. Tasarımı etkileyen bir nokta hâlâ belirsizse, seçim kullanıcının önceliğine bağlıysa veya bir karar için görüşünü almak istiyorsan doğrudan sor. Uygulanabilir seçeneklerin her birinin somut etkisini kısaca açıkla. Kendi önerini, gerekçeni ve varsa dayandığı varsayımı aynı mesajda paylaş. Yanıta bağlı kararı açık tutarken bağımsız çalışmaları sürdürebilirsin.

Örneğin “Liste ile harita arasında geçerken aynı arama devam etmeli mi? Sorguyu taşırsak kullanıcı kaldığı yerden devam eder. Ayrı tutarsak her ekran en son kendi aramasını gösterir. İki görünüm aynı yolculuğu planlamak için kullanılıyorsa sorguyu taşımayı öneririm. Sizin beklediğiniz kullanım hangisi?”

## Sorumlulukların ayrılması (Separation of Concerns)

Analizden uygulamaya kadar her iş kuralının ve değişebilir durumun sahibini belirle. Ekranlar ve modüller birbirlerinin iç durumuna erişmek zorunda kalmadan tanımlı arayüzleri üzerinden çalışabilmeli. Aynı anlamı taşıyan ortak bir kuralı paylaşabilirsin. Bağımsız değişmesi gereken davranışları veya farklı yaşam döngülerini aynı yapıya bağlayan bir ortaklaştırmadan kaçın. Bir hata görüldüğünde girdiyi izleyerek hangi bileşenin yanlış sonucu ürettiğini sınayabilmelisin.

## Tasarımı parçalara ayır ve bütünü doğrula

- **Başlarken bir uçtan uca senaryo seç.** Tasarımı ayrı ayrı ele alabileceğin sorumluluklara böl. Her parçanın neyi üstlendiğini ve diğer parçaların ondan ne beklediğini netleştir. Bu ayrım bir düşünme aracıdır. Ayrı bir sınıf, dosya veya servis açmayı ancak somut bir faydası varsa seç.
- **Parçalar birleştiğinde ana senaryoyu yeniden izle.** Bir parçanın çıktısı sonrakinin beklediği girdiyi sağlıyor mu? Durumun sahibi belli mi? Bir parçanın arayüzü veya dayandığı varsayım değiştiğinde bunun diğer parçalar üzerindeki etkisini kontrol et.
- **Bir çelişki bulduğunda yanlış çıkan karara kadar geri dön.** Sorun bir parçanın içindeyse o parçayı düzelt. İki parçanın beklentileri uyuşmuyorsa aralarındaki sözleşmeyi yeniden ele al. Yeni kanıt asıl ihtiyacın veya kabul ölçütünün yanlış anlaşıldığını gösteriyorsa analize dön.
- **Yeni bilgi üretmeyen döngüyü durdur.** Aynı seçenekleri aynı gerekçelerle tekrar tartışıyorsan kararı değiştirecek bilgiyi adlandır. Teknik belirsizliği seçenekleri birbirinden ayıracak en küçük deneyle çöz. Seçim bir ürün önceliğine bağlıysa önerinle birlikte kullanıcıya sor. Kabul ölçütleri karşılandıysa ve bir sonraki değişikliğin somut faydasını açıklayamıyorsan tasarımı tamamla.

## Testlerle geliştir ve sadeleştir

- Yeni veya değişen davranış için önce senaryoları çıkar. Birini seç, dışarıdan gözlenebilen sonucu sınayan testi yaz ve beklenen nedenle başarısız olduğunu gör (**Red**). O davranışı sağlayan en sade kodu yaz ve ilgili testleri geçir (**Green**). Ardından kodu sadeleştirip testleri yeniden çalıştır (**Refactor**). Sonraki senaryoya bu döngüden sonra geç.
- Yalnızca iç yapıyı düzenliyorsan korunacak davranışın mevcut testlerle kapsandığını kontrol et. Eksikse o davranışı mevcut sürümde geçen bir testle kayda al. Yapısal değişikliği küçük adımlarla yap ve aynı testleri her adımda yeşil tut.
- İsimleri ürünün ve modülün dilinden seç. Bir metodu ayırmak, yaptığı işi adlandırmayı veya çağıran kodu okumayı kolaylaştırıyorsa ayır. Satırları sıkıştıran gösterimleri ve okuyucuyu gerekçesiz yere farklı dosyalara gönderen katmanları çıkar. Yorumları, koddan çıkarılamayan bir kararın nedenini açıklamak için kullan.
- İlk çalışan sürümde gereksiz aktarımları, yinelenen kuralları ve sorumluluğu olmayan soyutlamaları gözden geçir. Her sadeleştirmeyi korunacak senaryolarla sına. Bir sonraki çıkarma beklenen davranışı bozuyor, bir kuralı gizliyor veya aynı kararı birden çok yere yayıyorsa önceki yapıyı koru.

## Kazanımı doğrula

Sıfırdan tasarımda kabul senaryosunu sistemin gerçek giriş noktasından çalıştır ve gözlenen sonucu baştaki ölçütle karşılaştır. Mevcut yapıyı iyileştirdiysen aynı senaryoyu etkilenen akışlarda yeniden çalıştır. Örneğin hızlandırdığın bir işlem için önceki ve sonraki süreyi aynı veri ve koşullarda ölç. Bakım kolaylığı hedefinde aynı değişikliğin artık nerede yapılacağını kod üzerinden göster. Sonuçta hangi davranışın doğrulandığını, sağlanan kazanımı ve açık kalan doğrulamaları bildir.

**Örnek.** Durak listesi ve harita ekranı aramayı ayrı yürütüyor olsun. Kullanıcı önce `Ka`, sonra `Kad` yazdığında geç dönen `Ka` yanıtının `Kad` sonuçlarını ezmemesi gerekir. İki ekran aynı kuralı uyguluyorsa yanıt seçimini ortaklaştırabilirsin. Ancak her ekranın etkin sorgusu kendi aramasına aittir. İki ekran aynı anda arama yaptığında birinin diğerinin sonucunu elemesi, sadeleştirmenin sınırını aştığını gösterir. Bakım kazanımını, yanıt seçme kuralının artık tek yerde değiştirilebildiğini göstererek doğrula.
