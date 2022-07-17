**1) RAM için seçilen çözüm;**

Verinin 100 MB RAM seviyesini geçmemesi için gerekli araştırmalar yapıldı. Araştırma sonucu RAM kullanımının, kod üzerinden _sınırlandırılamadığı_ bilgisine ulaşıldı. RAM sorunu için belli bir miktarda sayının RAM üzerine bir defada alınarak işlenmesi düşünüldü. Yapılan testlerde her defasında 1_000_000 sayının RAM de işleme alınması, yaklaşık 65-75 MB RAM kullanumınına tekabül etti. 100 MB sınırına 25 MB bir tedbir payı bırakıldı.

**2) Sıralama için seçilen çözüm;**

Verinin tümü RAM üzerine yüklenemediğinden N-Way Merge algoritması kullanılarak verinin sıralanmış parçalarından Verinin tümünü sırama yaklaşımı seçildi. Yapılan araştımada C# kütüphanesinin büyük çaplı datalar için QuickSort Algoritması kullandığı anlaşıldı. Bu algoritma diğer algoritmalar ile kıyaslanarak zaman karmaşıklığı araştırıldı. Algoritmanın diğer algoritmalara kıyasla başarısı test sonuçları bakımından da doğrulandı. RAM üzerine alınan 1_000_000 sayı QuickSort ile sıralanıp dosya olarak disk üzerine geçiçi şekilde yazıldı. 

**3) Veri yapısı olarak seçilen çözüm;**

Minimum Heap yapısı kullanılması düşünüldü fakat QuickSort Algoritması arraylar üzerinde hızlı çalıştığından klasik array yapısı kullanıldı. İki array kullanıldı. Bir array verilerin dosyadan yüklenmesi için kullanıldı. İkinci yüklenmiş array ise cpu kullanıp sıralama yapma ve sıralı bir parça olarak dışarıya yazılma işlemi için kullanıldı. Böylece süreklilik sağlandı.

**4) Kaşılaşılan sorunlar**

RAM üzerine alınan veri dosya üzerine yazılmaya çalışıldığında long tipinin string tipine dönüştürmesi gerekli olmaktadır. Veriler bir string builder ile tutulduğunda RAM sınırının aşılmasına sebep vermektedir. Çözüm olarak veriler tek tek çevirilerek dosyaya yazılmıştır.
Task kullanılarak sürekli okumanın sağlanması ve bu verinin RAM üzerine aktarılıp sürekli işlenmesi düşünüldü. Fakat aynı anda dosya okuma işleminin IO tarafından sıraya alınması daha yavaş sonuçlara neden oldu. Böylece senkron okuma işlemi tercih edildi.

**5) Unit Testler**

a) Girdi dosyası ile çıktı dosyasının byte cinsinden kıyaslaması yapılarak eşitliğin kontrol edilmesi,

b) Çıktı dosyasının en başından itibaren her satırın bir sonraki satırdan daha büyük olduğunun kontrol edilmesi,

Test birimleri olarak gerçekleştirilmiştir.

**Not:** 

Gelinen noktada ortaya konulan çözüm;
+ Başarılı bir şekilde çalışmaktadır,
+ Çıktı dosyası girdi dosyası ile aynı byte boyutundadır,
+ Unit Testler yazılmıştır.

_Not:_ 
* Kişisel olarak söylemeliyim ki daha da iyi çalışan bir uygulama yazılabilir.
* Sadece üzerinde daha çok durmak ve araştırma yapmak bunun için yeterli olacaktır.
* Şuan da bir çözüm sunmakla beraber daha iyisini de yazabileceğime inanıyorum.
* Bu düşüncelerimle zaman ayırdığınız için teşekkür ederim.
İyi çalışmalar diliyorum.
