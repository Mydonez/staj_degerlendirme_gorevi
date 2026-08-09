**UÇTAN UCA ÖZELLİK TASARIMI**
  *1.Kullanıcı hangi ekranlardan geçer?*
  a)Giriş Ekranı
    uygulamada hesap açılmamışsa giriş/ kayıt ekranı.
		                  açılmışsa kullanıcının şifresinin sorulduğu şifre giriş ekranı.
  b)Anasayfa Ekranı
    - Arama ekranı, profil bilgilerini bulundurduğumuz profil butonu bulunduran kullanıcı için karmaşık olmayan arka planı güzel olan görünüşlü bir anasayfa olabilir. 
    - Burada neye göre arama yapmak isteniliyorsa ona göre seçenek sunulur (hizmet türü, hizmet yerinin adı, hizmet salonun türü )
    - Ve şehir,ilçe filtrelemesi yapılır.
  c)Listeleme Ekranı
    -Burada salonlar(güzellik merkezi,kuaför) belli bir sıraya göre sıralanır listelenir. (hizmet salonunun id'si/ alfabetik isim/konuma olan uzaklık gibi)
    -Salon kartlarında salon ismi, bulundupu şehir ve ilçe, aldığı yorumların ortalama değerlendirmesi gibi bilgiler gösterilir.
    -salon seçilir
  d)Salonun Profili
    -Salon bilgileri daha detaylı bir şekilde gösterilir. (açık adres, iletişim, müşterilerin yaptığı yorumlar, salon fotoğrafları)
    -Salondaki hizmet türleri listelenir ve seçilir.
    -Seçildikten sonra randevu saati seçilir. Ardından randevu sepetine eklenir. 
    -Birden fazla hizmet seçilirse randevular sırasıyla randevu sepetine eklenir ve ona özel boş randevu saatleri gösterilir.
	  -Hizmet sırasında sonraki hizmet ile önceki hizmet arasında (aynı salon ise ) ilk hizmetin ortalama bitiş süresinden minimum 5/10 dk 	sonra diğer hizmetin başlayabileceği şekilde randevu saatlerinin seçilmesine izin verilir.
  e)Ödeme Ekranı
	  -ödeme başarılı ise başarılı olduğunu gösteren bir ekran ve randevuya özel kullanıcıya randevu/bilet numarası verilr. Ekranda randevu bilgileri yazdırılır.Ardından anasayfaya yönlendirilir.	
    -başarısız ise ödeme ekranına tekrar yönlendirilir.
  b.2) Anasayfa Ekranı
    -Burada profiline tıklayarak profil bilgilerinin bulunduğu ekrana gider.
    -Profil ekranında hesap bilgilerini, aktif ve geçmiş randevularını gösteren butonlar olur. 
   f) Randevularım Ekranı
    -Aktif randevularını iptal edebilir.
    -Geçmiş randevuları için yorum yapabilir veya yorumunu güncelleyebilir.

  *2.Backend'de hangi endpoint'ler gerekir?*
    POST /api/auth/register //kayıt olma
    POST /api/auth/login    //giriş yapma
    GET  /api/salons        //salonları listeleme
    GET /api/salons/:id     //seçilen salonun bilgileri
    GET /api/salons/:id/services  //seçilen salonun sahip olduğu hizmetlerin bilgileri
    POST /api/appointments  //randevu oluşturma
    GET /api/appointments    //oluşturulan randevuların bilgileri
    DELETE /api/appointments/:id  //randevu iptali

  *3.Hangi veritabanı tabloları veya alanları gerekir?*
    -kullanicılar Tablosu
      id              (integer)(PK) 
      ad              (string)
      soyad           (string)
      cinsiyet        (enum: erkek,kadın)
      email           (string) (Unique)
      sifre_hash      (string)
      telefon_no      (numeric)
      kullanici_turu  (enum: turist,yerli)
      kayit_tarihi    (datetime)


    -salonlar Tablosu  / /sistemdeki salonları tutar
      id              (integer)(PK)
      ad              (string)  
      tur             (string)  //salon türü
      sehir           (string)
      ilce            (string) 
      email           (string)
      telefon_no      (numeric)
      adres           (string)  
      ortalama_puan   (float)
      durum           (string)
    
    -hizmetler Tablosu //sistemdeki tüm hizmetleri tutar
      id              (integer)(PK)
      ad              (string)  
    
    -salon_hizmetleri Tablosu   //salonlara göre hizmetleri tutar (her salonun aynı hizmet türü farklı fiyatı veya süresi olabilir)
      id              (integer)(PK)
      salon_id        (integer)(FK -> salonlar.id)
      hizmet_id       (integer)(FK -> hizmetler.id)
      fiyat           (float)
      sure_dk         (integer)

    -randevular Tablosu
      id                  (integer)(PK)
      kullanici_id        (integer)(FK -> kullanicilar.id)
      salon_id            (integer)(FK -> salonlar.id)
      toplam_fiyat        (float)
      odeme_durumu        (enum: basarili, basarisiz, bekliyor)
      olusturulma_tarihi  (datetime)


    -randevu_detaylari Tablosu
      id                  (integer)(PK)
      randevu_id          (integer)(FK -> randevular.id)
      salon_hizmeti_id    (integer)(FK -> salon_hizmetleri.id)
      ucret               (float) 
      baslangic_saati     (datetime)
      bitis_saati         (datetime)
      durum               (enum: aktif, iptal, tamamlandi)


  *4.Randevu oluştururken hangi validation kuralları olmalıdır?*
    -Geçmiş tarihte bir randevu oluşturulamamalıdır ve ileri tarih için alınabilecek maksimum bir zaman dilimi olmalıdır.
    -Seçilen hizmetin türü o salonda bulunuyor mu?
    

  *5.Aynı saate iki kişinin randevu alması nasıl engellenir?*
    -Race Condition ile çözeriz
    -Bir kullanıcı o randevu saatine tıkladığı anda belirli bir süre kadar(5-10dk) o randevu saati kilitlenir.
    -Pessimistic Locking: burada ise o saat dilimini önce seçen kişi tarafından ödeme tamamlanana veya iptal edilene kadar veri tabanından o saat dilimine kilit konulur ve bir başkası işlem yapamaz.
    Optimistic: Veritabanına bir versiyon kolonu ekleriz. Her işlemde bu kolonun değeri 1 artar. İşleme başlanıldığındaki versiyonla bitişteki versiyon aynı ise işlem onaylanır ve veritabanında versiyon 1 arttırılır. Aynı işlemi bir kaç saniye sonra bitiren kullanıcı ise başladığı versiyonla bitirdiği versiyon aynı olmadığı için bir hata ekranı gösterilerek işlem reddedilir.
  *6.Hangi hata durumları kullanıcıya gösterilmelidir?*
    -Randevu çakışması
    -Geçmiş tarihe randevu alınmaya çalışıldığı zaman
    -Aynı salondan alınan arka arkaya iki hizmetin arasında belli bir süre hazırlık süresi olması.
    -Giriş Hatası (şifre ile email adresi uyuşmuyor)
    -Kayıt Hatası (böyle bir email adresi bulunamadı)
    -Ödeme işleminin reddedilmesi halinde. 
    -İnternet bağlantınızı olmadığı zaman.
  *7.Bu özellik için hangi testler yazılmalıdır?*
    -Birim (Unit) Testi: Bu süreçteki kodun kendi içerisindeki fonksiyonların salon bilgisilerini gösteren , kayıt olmaya yarayan, fiyat hesaplayan, gibi en basit fonksiyonların çalışıp çalışmadığına denetler.
    -Entegrasyon Testi: Parçaları birleştirdiğimizde birleşen parçaları bir bütün halinde test eder. Burada veritabanı, ödeme sistemi ve fonksiyonların birbiri ile uyumlu çalışıp çalışmadığını denetler. Race Condition Testi, sahte  mock(kartlarla) yapılan ödeme testleri simüle edilir. Bir işlem yapıldığında veri tabanındaki bilginin güncellenip güncellenmediğini test eder.

**KOD OKUMA VE HATA BULMA**
  1.*Kodda hangi sorunları görüyorsunuz? Her birini ilgili satır numarası ve gerekçesiyle açıklayın.*
    -9.satırdaki ifade rezervasyonun durumu zaten iptal edildiği koşulu sağlandığında 10.satırda false döndürülmeli. Çünkü iptal edilmiş bir rezerve iptal edilemez.
    -13. satırda kullanıcının id si ile rezervasyonu yapılan kullanıcının id si karşılaştırılıyor. İptal işlemini yapabilmemiz adına rezervasyon yapan kullanıcı ile işlemi yapan kullanıcının aynı olması gerekiyor. Bir kullanıcının buna yetkisi olmaması gerekir o yüzden 14.satırda false döndürülmesi grekiyor.
    -aşağıdakinde muhtemelen rezervasyona 1 saatten çok olduğunda true döndürmemiz gerekiyor. Zaten çok olduğunda true dönüyor.

  *2.Bu sorunların kullanıcı, veri bütünlüğü veya güvenlik üzerindeki olası etkileri nelerdir?*
    Bir kullanıcı başka bir kullanıcının randevusunu iptal edebilir. Bu büyük bir güvenlik sorunu teşkil eder. Zaten iptal edilmiş bir randevunun iptal edilebilir gözükmesi sistemde tutarsızlık oluşturur.

  *3.Fonksiyonu nasıl düzeltirdiniz? Düzeltilmiş kodu paylaşın.*
export function canCancelBooking(booking: Booking, currentUserId: string, now: Date): boolean {
  if (booking.status === 'CANCELLED') {
    return false;
  }
  if (booking.userId !== currentUserId) {
    return false;
  }
  const startsAt = new Date(booking.startsAt);
  const diffMinutes = (startsAt.getTime() - now.getTime()) / 1000;
  return diffMinutes > 60;
}


  *4.Düzeltilmiş fonksiyon için hangi test senaryolarını yazardınız?*
    -zaten iptal edilmiş bir randevu gönderildiğinde false döndürdüğünü gösteren bir birim testi.
    -bir kullanıcının kendisinden başka bir kullanıcının randevusunu yetki verilmediğini doğrulayan yani false döndüren bir birim testi.
    -Randevu saatine 1 saatten fazla süre olduğunda rezervasyonun iptal edilebilir olduğunu doğrulayan yani true döndüren birim testi.
    -Randevuya 1 saatten az veya tam bir saat kala iptal edilemeyeceğini kanıtlayan bir birim test (false döndürür).

  *5.Doğru davranışı belirlemek için ürün veya ekip tarafına hangi soruları sorardınız?*
    -Sınır kontrolünün doğru olması için tam 60 dakika kala iptal edilebilecek mi edilemeyecek mi diye sınır kontrolünü teyit ederdim.
    -Hizmet türüne göre veya salona göre bu sürenin değişiklik gösteriyor mu veya vip üyeler olacak mı olacaksa bunun için kaç dakika süre belirlemek istersiniz?
    -Eğer randevu bekleme durumundaysa süre fark etmeksizin iptal edilebilir mi diye sorardım.

**KÜÇÜK API VE TEST TASARIMI**
1. Her endpoint için request, response ve olası HTTP durum kodlarını nasıl tasarlardınız?
  - GET/favorites (Favorileri Listeleme)
    Request
      Body: yok(çünkü kayıt olma işlemi gibi POST bir bilgi veri göndermiyoruz.)
      Header: Başta sistemin bize verdiği JWT tokenimizdir. Kimlik doğrulamak için gönderilir.
    Response
      Body: hizmetlerin bilgilerini içeren bir JSON dizisi döner.
    Olası HTTP Kodları
      200 OK -> istek başarılı.
      401 Unauthorized -> Geçersiz token veya giriş yapılmamış.

  - POST /favorites/:providerId (Favoriye Ekleme)
    Request
      Body: URL parametresi olarak :providerId bulunduğu için body gerektirmez.
      Header:  Token zorunludur (Yetki).
    Response
      Başarı mesajı döndürülür.
    Olası HTTP Kodları
      201 Created-> Kayıt başarılı, favorilere eklendi.
      404 Not Found-> Eklenmek istenen hizmet sistemde bulunamadı.
      409 Conflict-> Çakışma durumu, Bu hizmet zaten favori listenizde bulunmaktadır.
      401 Unauthorized-> Yetkiniz bulunmamaktadır.
  
  - DELETE /favorites/:providerId (Favoriden Çıkarma)
    Request
      Body: body yoktur.
      Header: Token zorunludur (Yetki).
    Response
      Body: İşlem sonucunda veri silindiği için ekstra bir veri dönmesine gerek yok o yüzden boş döner.
    Olası HTTP Kodları:
      200 OK-> İşlem başarılı.
      204 No Conten-> Sağlayıcı favorilerden çıkarıldı (veya zaten favorilerde yoktu, amaç gerçekleşti).
      401 Unauthorized-> Yetkiniz bulunmamaktadır.
      
2. Kimlik doğrulama ve yetkilendirme kontrollerini nasıl uygularsınız?*
  - kullanıcının şifresini veritabanında asla direkt olarak tutmamalıyız. Şifre bcrypt gibi algoritmalarla hashlenerek veritabanında tutulmalıdır.
  - Kullanıcı şifresini doğru girdiği zaman kullanıcıya bir JWT oluşturulup kullanıcıya verilir. İstemci, favori ekleme/silme isteklerini yaparken bu tokeni HTTP headerında (Authorization: Bearer <token>) gönderir. Ve her kullanıcı kendi tokeni sayesinde sadece kendi hesabında bir hizmeti favorileyebilir.Backendde middleware tokeni çözerek userId yi elde eder ve kullanıcının sadece kendi favori listesinde işlem yapmasını sağlar.

3. Bu özellik için nasıl bir veritabanı modeli ve hangi kısıtları kullanırsınız?
  - Bir kullanıcının birden fazla favori hizmeti olabilir. Bir hizmetin de birden fazla favori müşterisi olabilir. Burada many-to-many ilişkisini kurarız. Bunun için bir ara tabloya ihtiyacımız olur.
  - kullanici_favorileri
    id            (integer)(PK)
    kullanici_id  (integer)(FK)
    provider_id   (integer)(FK)
    eklenme_tarihi(datetime)
  - Kısıt: Bir kullanıcı aynı hizmeti/salonu iki kere favorilere eklemesini veritabanında engellemek adına kullanici_id ve provider_id kolonlarına Unique kısıtı eklerim.
4. Aynı favorinin birden fazla kez eklenmesi durumunda API nasıl davranmalıdır?
  - Veritabanındaki Unique kısıtından dolayı bu durum yakalanmalı ve tekrar yazılmamalıdır.
  - Kullanıcıya hizmetin zaten favori listesinde olduğunu gösteren bir hata mesajı fırlatılmalıdır. (409 Conflict veya 400 Bad Request HTTP kodu ile bir hata mesajı)

5. Var olmayan, pasif veya silinmiş bir hizmet sağlayıcı için nasıl davranılmalıdır?
  - POST işleminde; olmayan veya silinmiş bir sağlayıcıyı favoriye eklemek istersek 404 Not Found veya 400 Bad Request hatası döndürülmelidir.
  - GET işleminde; Kullanıcı favoriye ekledikten sonra salon kapanmış olma durumunda ise API listeyi dönerken is_active: false gibi bir bayrak koymalıdır. Böylece hizmet vermiyor şeklinde kullanıcı bilgilendrilebilir.

6. Favoriden kaldırma işleminin tekrar çağrılması durumunda nasıl bir sonuç dönmelidir? Kararınızı gerekçelendirin.
  - DELETE işlemleri REST standarlarında etkisiz/tekrarlanabilir (idempotency) olmalıdır. Eğer veri zaten silinmişse, sistemi hata fırlatarak yormak veya kullanıcıya hata göstermek (çift tıklama yapıldıysa) kötü bir kullanıcı deneyimidir. Bu yüzden, veri zaten silinmişse bile işlem başarıyla sonuçlanmış gibi 204 No Content veya 200 OK  HTTP kodu dönülmesi en iyi pratiktir. 


7. FAvori listesinin sıralama ve gerekirse sayfalama davranışını nasıl tanımlarsınız?
  - Sistemi yormamak adına sayfalama sayısını 10 - 20 gibi bir sayı ile sınırlandırırım ve sayfalama(pagination) sistemi kullanırım. Çünkü çok fazla favoriyi sistem tek seferde yüklemeye sistem çökebilir.
  - Favori listesini sıralamasını da, favorilenme tarihine göre azalan bir şekilde sıralarım bu sayede en son eklenen en üstte kalır.

8. Bu özellik için hangi unit ve integration testlerini yazardınız?
  - Favoriyi getiren fonksiyon için bir birim testi
  - Favorilere ekleyen fonksiyon için birim testi
  - Favorileri silen fonksiyon için birim testi.
  - POST /favorites/ endpointi için için geçerli bir JWT ile geçerli bir istek (providerId) atıldığında ve veritabanında bilginin güncellenmesini ve başarılı bir HTTP kodu (201 Created) dönüp dönmediği denetleyen bir entegrasyon testi. 
  