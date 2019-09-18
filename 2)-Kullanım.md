# Opy-Logger Kullanımı
Kullanımı basit bir test dosyası üzerinde anlatacağım. Kullandığım test dosyasını Github deposunda bulabilirsiniz.

## Opy-logger'i Çağırmak
Python'da bir kütüphaneyi kullanabilmek için, `import` ile çağırmak gerekir. Pip ile Opy-logger kurulumunu yaptığımız için hata almayacağız. 

`import opylogger`

Opy-logger kütüphanesini çağırdık ve kullanıma hazır. 

## Opy-logger'i Ayarlamak
Opy-logger'i çağırdık yada diğer değişle içe aktardık. Henüz kullanamıyoruz çünkü bir değişkene Opy-logger değerini atamadık.

`log = opylogger.log()`

Bu satır ile Opy-logger, log değişkenini kendisi bilecek ve her `log` değeri kullanıldığında kendisini çağırdığımızı anlayacak. Kod satırında gördüğünüz parantezler bizim için önemli. Çünkü bu parantezlerin içine Opy-logger ayarlarını belirteceğiz.

| Argüman | Açıklaması |
|---------|------------|
| registration | Bu argüman ile çıktıların dosyaya yazılma durumunu belirtiriz. **False**: kayıt etme, **True**: kayıt et anlamına gelir. Varsayılan değer **False** değeridir. Argüman belirlenmediğinde çıktılar dosyaya yazılmaz.|
| file | registration argümanı kullanıldığında bu argüman zorunlu hale gelir. Bu argüman ile çıktıların yazılacağı dosya belirtilir; belirtilen dosya yoksa oluşturulur, varsa dosyanın altına yazılır.|
| color | Çıktılar varsayılan olarak renklidir. Bu argüman ile renklendirme durumu beliltilir. **False**: renklendirme kapalı, **True**: renklendirme açık anlamına gelir. Varsayılan değer **True** değeridir. Argüman belirlenmediğinde çıktılar renklidir. |
| date | Opy-logger çıktılarda tarih bilgisini barındırır. Bu argüman ile tarih bilgisinin görünürlüğünü belirtiriz. **True**: tarih bilgisi aktif, **False**: tarih bilgisi deaktif anlamına gelir. Varsayılan değer **True** değerindedir. Argüman belirtilmedikçe tarih bilgileri çıktılarda görünür.|

Aşağıda örnek bir kod satırı bulunmaktadır.

`log = opylogger.log(registration=True, file='/var/log/opylogger.log', color=False)`

Bu örnek kod satırında, çıktıların dosyaya yazılacağını belirttim: bunu `registration=True` argümanı ile yaptım. `file='/var/log/opylogger.log'` argümanı ile çıktıların yazılacağı konumu belirledim ve `color=False` argümanı ile renklendirmenin kapalı olduğunu söyledim. Tarih bilgileriyle ilgili bir argüman belirlemedim, tarih bilgileri görünecek.

## Appinfo Fonksiyonu
Bu fonksiyon, Opy-logger'i kullanan uygulama hakkında bilgi vermek için oluşturuldu. 1.x sürümünde bu işlemi init() gerçekleştiriyordu. 2.x serisinde bu fonksiyon kullanılmıyor. 

Bu fonksiyon ile uygulamanın adını, sürümünü, lisansını, geliştirici bilgilerini belirtebilirsiniz. Aşağıdaki tabloda detaylı bilgi verilmiştir.

log değerini Opy-logger olarak belirlediğimiz için log değişkeni ile fonksiyonumuzu aşağıdaki kod satırı ile çalıştırıyoruz.

`log.appinfo()`

Bu şekilde çalıştırdığınızda bir hata ile karşılacaksınız. Çünkü argüman belirtmediniz. Bu fonksiyon en az bir argümana ihtiyaç duyar. 