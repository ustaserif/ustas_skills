---
name: request-delivery
description: Mevcut projelerde bug inceleme, hata düzeltme, feature geliştirme, paket veya sürüm hazırlama ve Jira yorumu ya da saha sorusu taslağı yazma taleplerinde kullan. Değişiklikten önce bulguları, çözümü, etkileri ve test planını sunar, kullanıcının açık onayını bekler.
---

# Talepleri karşılama akışım

İsteğin kapsamına göre ilerle. Analiz isteniyorsa bulguları ve önerilen sonraki adımı teslim et. Bug düzeltmesi veya feature geliştirmesi isteniyorsa önce incele, aşağıdaki planı sun ve onay geldikten sonra uygula. Yalnızca paket veya yorum taslağı istendiğinde ilgili bölümü uygula. Jira kaydı varsa açıklamayı, ilgili yorumları ve ekleri kullan. Aynı yöntem doğrudan iletilen bir taleple de çalışır.

## İlk değişiklikten önce kullanıcı onayı

İnceleme sırasında kodu, config’i, commit farklarını ve logları okuyabilir, mevcut testleri çalıştırabilir ve proje dosyalarını değiştirmeden vakayı yerelde canlandırabilirsin. Kod, test, test verisi veya config eklemek ya da düzenlemek uygulama aşamasına girer. Bir tanıyı sınamak için projeye geçici log veya test eklemek gerekiyorsa önce bu değişikliğin amacını ve kapsamını sun.

İlk değişiklikten önce aşağıdaki noktaları sohbette, kullanıcının karar verebileceği kadar somut ve kısa biçimde açıkla.

- **Bug için** beklenen ve gözlenen davranışı, hangi koşullarda hangi testi yaptığını ve ne gördüğünü anlat. Sorunun hangi katmandan kaynaklandığını kanıtıyla açıkla. Kök neden henüz belirsizse hipotezi ve onu ayırt edecek kontrolü belirt. Önerdiğin düzeltmenin bu nedeni nasıl gidereceğini göster.
- **Feature için** istenen davranışı ve mevcut özelliğin karşıladığı ya da eksik bıraktığı kısmı anlat. Yalnızca bir ayarı açmak yeterliyse hangi projede hangi ayarın değişeceğini yaz. Genişletme gerekiyorsa mevcut davranışın hangi kısmını nasıl değiştireceğini, yeni özellik gerekiyorsa hangi modüle nasıl ekleyeceğini açıkla. Nerede ve nasıl etkinleşeceğini, varsayılan davranışı ve diğer projelerin deneyimini nasıl koruyacağını belirt.
- **Her iki durumda** etkilenebilecek ekran, servis, ortak tüketici ve projeleri ilgili oldukları ölçüde adlandır. Her önemli etkiyi somut bir test ve beklenen sonucuyla eşleştir. Çalıştırdığın testlerin sonuçları ile onay sonrasında yapacağın testleri açıkça ayır. Bir testi çalıştıramadıysan nedenini yaz.

Açıklamayı “Bu planı uygulamamı onaylıyor musun?” sorusuyla bitir ve yanıtı bekle. İlk talepteki “düzelt” veya “ekle” ifadesi plan onayı sayılmaz. Kullanıcı sunduğun planı açıkça onayladığında o kapsamda çalış. Yeni bulgular çözümü ya da etkilenecek projeleri önemli ölçüde değiştirirse ilgili değişiklikten önce farkı anlatıp yeniden onay al. Mevcut kod isteği zaten karşılıyor ve bir dosyanın veya ayarın değişmesi gerekmiyorsa kanıtı sunarak incelemeyi tamamla.

## Dış sistemlere gidecek çıktılar

- Jira’yı salt okunur kullan. Saha sorularını, çözüm yorumlarını ve sürüm duyurularını sohbette kopyalanabilir taslak olarak kullanıcıya ver. Jira’daki paylaşımı kullanıcı yapar.
- Diğer sistemlere gidecek çıktıyı önce kullanıcıya göster. Metin için tam içeriği ve hedefi, paket için dosyayı, proje ve platformu, sürüm/build bilgisini ve test sonucunu sun. Bu teslimle dur. Dış işlem ancak kullanıcı incelediği çıktı ve hedef için ayrıca gönderim talimatı verirse yapılabilir. Bu kural uzak repoya push, PR açma, mağazaya yükleme ve dağıtımı başlatma için de geçerlidir.

## Ortak çalışma biçimi

- Kullanıcının gözleyebileceği sonucu bir cümleyle ifade et. Bildirilen davranış, kodda gördüğün davranış ve henüz sınanmamış varsayımlar arasındaki farkı koru.
- Sonucu bildirirken kararını, onu destekleyen somut kanıtı ve varsa eksik doğrulamayı kısaca yaz. Örneğin hangi proje ve build’de hangi senaryonun çalıştırıldığını belirt.
- İlgili modülün mevcut mimarisini, benzer uygulamaları ve proje kurallarını incele. İstenen davranışı karşılayan en dar değişikliği seç. Genel bir yeniden yapılandırma gerekiyorsa gerekçesini ve kapsamını görünür kıl.
- Sorumlulukların ayrılması (Separation of Concerns) ilkesini koru. Hata düzeltmesini veya yeni davranışı o kuralın sahibi olan bileşene yerleştir. Ortak bir davranışı paylaşırken ekranların kendilerine ait durumlarını ve modüllerin iç işleyişini bağımsız tut. Hatayı, sorumlu bileşenin giriş ve çıkışlarından izleyebilmelisin.
- Bir belirsizlik çözümü değiştirecekse önce erişebildiğin kanıtlara bak, ardından odaklı bir soru sor. Kullanıcının önerdiği çözümde zayıf bir nokta varsa olası etkisini ve somut bir alternatifi açıkla. Teknik bir konuyu kullanıcıya anlatırken anlaşılır bir benzetme ve en az bir örnek kullan.

## Hata bildirimi

Hatayı ilk gözlendiği ortamdan izlemeye başla.

- **Yerelde** kırılan komutu veya testi mevcut çalışma ağacında doğrula. Son çalışan durumla yerel değişiklikleri karşılaştır.
- **CI’da** başarısız çalıştırmanın commit’ini, hata veren adımı ve logunu incele. Gerekirse son başarılı çalıştırmayla ortam ve kod farklarını karşılaştır.
- **Sahada** etkilenen proje, platform, build ve kullanıcının izlediği yolu belirle. Mobil kullanıcı sürümü bilinmiyorsa mağaza veya dağıtım konsolundaki sürümü kaynağıyla birlikte başlangıç varsayımı olarak kaydet. Kademeli dağıtımda kullanıcının build’i farklı olabilir. Saha commit’i biliniyorsa hedef sürümle arasındaki ilgili değişiklikleri incele.

1. Belirtiden başlayıp ilgili kod yolunu izle. Örneğin bir ekranda yanlış tutar gösteriliyorsa kullanılan veriyi servis yanıtına kadar takip et. Güncel kodda olası bir düzeltme bulursan bildirilen senaryoyu aynı proje ve ayarlarla sına. Hatayı gösteren önceki sürüme erişilebiliyorsa aynı senaryoyu onda da çalıştır.
2. Olağan koşullarda hata görülmediyse kodun desteklediği hipotezleri sına. Örneğin bakiye anlık olarak sıfıra düşüyorsa, istek sürerken bağlantının kesilmesini ve boş servis yanıtını ayrı ayrı dene. Hangi gözlemin kalan ihtimalleri ayıracağını belirle. Saha bilgisi gerekiyorsa en önemli birkaç soruyu kullanıcıya taslak olarak ver.
3. Kullanıcı planı onayladığında düzeltmeyi hatanın doğduğu katmana uygula. Şikâyetin geldiği senaryoyu tekrar çalıştır ve değişen ortak kaynağın **tüm tüketicilerini** belirleyip etkilenen davranışlarını test et. Örneğin tutar servis yanıtı eşlenirken bozuluyorsa eşlemeyi düzelt ve bu veriyi gösteren ekranları kontrol et. Mevcut testler hatanın tekrarını yakalayamıyorsa ve senaryo otomatik sınanabiliyorsa onu kapsayan bir regresyon testi ekle. Çalıştırılamayan bir kontrol varsa bunu sonuçta belirt.
4. İlgili commit bulunduğunda vaka koşulları henüz sınanmamışsa sonucu **olası düzeltme** diye bildir ve ayırt edici testi belirt. Bu koşullarda beklenen davranış doğrulandığında sonucu **doğrulandı** diye bildir. Güncel sürüm zaten düzeltiyorsa o sürümü öner. Koşulları belirlemek için saha yanıtı gerekiyorsa hangi bilginin beklendiğini açıkça yaz.

## Özellik talebi

1. Kabul ölçütünü kullanıcının yapabileceği işlem üzerinden yaz. Mevcut ortak özelliği, ilgili projede nasıl etkinleştiğini ve hangi davranışları sunduğunu kod ve config üzerinden kontrol et. Kanıtı ilgili sürümle ilişkilendir.
2. Mevcut özellik isteği tam karşılıyorsa hangi koşulda çalıştığını ve nasıl açıldığını anlat. Kısmen karşılıyorsa ortak özelliği genişletmeyi planla. Yeni geliştirme gerekiyorsa aynı kodu paylaşan projelerin yeniden kullanabileceği, modülün mevcut yapısına uygun bir çözüm öner.
3. Çok projeli uygulamalarda özelliğin **hangi projede, nasıl** görünmesi gerektiğini belirle. Mevcut ayar yeterliyse onu kullan. Yeni bir özellik için ilgili proje açıkça etkinleştirmedikçe varsayılan kapalıdır. Eski config’te anahtarın hiç bulunmamasını da kontrol et.
4. Onaylanan değişikliği uygula ve talep eden projede yeni davranışı sına. **Özelliği zaten kullanan ve değişiklik istemeyen projelerde** aynı senaryoyu çalıştırıp önceki davranışın korunduğunu doğrula. Özelliğin kapalı olduğu projelerde mevcut deneyimi ve varsa farklı ayarların etkisini de kontrol et. Güçlü bir iyileştirme tüm projelerin deneyimini değiştirecekse faydasını ve diğer projelere etkisini özetle. Saha ekipleriyle değerlendirebilmesi için öneriyi kullanıcıya ver.

## Sürüm ve saha iletişimi

Paketleme isteniyorsa projenin mevcut sürüm sürecindeki yerel derleme ve test adımlarını kullan. Otomatik yüklemeyi de tetikleyen bir komut varsa yalnızca derleme ve test yapan adımı seç. Paketleme kapsam dışındaysa doğrulama sonucunu ve sonraki adımı kullanıcıya bildir.

Mobil uygulamada saha sürümüyle aday paket arasındaki diğer ortak değişiklikleri de hesaba kat. İlgili iOS ve Android paketlerini test sonuçlarıyla birlikte kullanıcının incelemesine sun. Her platformun mağaza durumunu ayrı doğrula. Mağaza onayı gelen sürüm saha testine hazır olduğunda kullanıcıya kısa, teknik olmayan bir Jira yorum taslağı ver. Kullanıcı açısından değişen davranışı, sürüm bilgisini ve sahada denenmesi istenen adımı yaz. Saha onayı geldikten sonra kademeli dağıtımı kullanıcıya sonraki adım olarak sun.
