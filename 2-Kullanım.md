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

## appinfo() Fonksiyonu
Bu fonksiyon, Opy-logger'i kullanan uygulama hakkında bilgi vermek için oluşturuldu. 1.x sürümünde bu işlemi init() gerçekleştiriyordu. 2.x serisinde bu fonksiyon kullanılmıyor. 

Bu fonksiyon ile uygulamanın adını, sürümünü, lisansını, geliştirici bilgilerini belirtebilirsiniz. Aşağıdaki tabloda detaylı bilgi verilmiştir.

log değerini Opy-logger olarak belirlediğimiz için log değişkeni ile fonksiyonumuzu aşağıdaki kod satırı ile çalıştırıyoruz.

`log.appinfo()`

Bu şekilde çalıştırdığınızda bir hata ile karşılacaksınız. Çünkü argüman belirtmediniz. Bu fonksiyon en az bir argümana ihtiyaç duyar. 

| Argüman | Açıklaması |
|---------|------------|
| route   | Çıktıların `tab` (geniş boşluk) yada `line` (satır) olarak görüntülenmesini belirten argümandır. Argüman belirlenmediği taktirde `line` (yani satır) varsayılandır. `tab` ise tek satırda aralarında geniş boşluk bulunarak ekrana yansır. |
| name | Opy-logger kullanan uygulamanın adı belirlenir. |
| version | Opy-logger kullanan uygulamanın sürümü belirlenir. |
| author | Opy-logger kullanan uygulamanın geliştiricisi/sahibi/yazarı belirlenir. |
| email | Opy-logger kullanan uygulamanın geliştiricisinin E-mail adresi belirlenir. |
| lisance | Opy-logger kullanan uygulamanın lisans türü belirlenir. (MIT, GPL, BSD gibi) |
| web | Opy-logger kullanan uygulamanın geliştiricisin/sahibinin/yazarının web adresi belirlenir. |

Aşağıda örnek bir kod satırı bulunmaktadır.

`log.appinfo('line', name='test.py', version='1.2.3', author='Mr. X', lisance='MIT')`

Bu örnek kod satırında, ilk argümanı `line` olarak belirterek, bu bilgilerin alt alta listelenmesini istedim. `name='test.py'` argümanı ile örnek uygulamanın adının test.py olduğunu, `version='1.2.3'` argümanı ile uygulama sürümünün 1.2.3 olduğunu belirttim. `author='Mr. X'` argümanı ile yazarın Mr. X olduğunu söylerken `lisance='MIT'` argümanı ile lisansının MIT olduğunu söyledim. Diğer argümanları kullanmadığım için çıktıda görüntülenmeyecektir.

## sysinfo() Fonksiyonu
Bu fonksiyon, uygulamanın kullanıldığı sistem hakkında bilgi vermesi amacıyla oluşturuldu. Opy-logger kullanan bir uygulama; sorunla karşılaşırsa ve geliştirici hata günlüklerini incelemek isterse, bu argüman çıktısı yardımıyla sorun oluşan sistemin bilgilerini görüntüleyebilir. 

Fonksiyonun çalışması için herhangi bir argüman gerekmiyor. Aşağıda örnek bir kod satırı bulunmaktadır.

`log.sysinfo()`

Bu kod satırının çıktısında sistem çekirdeği, işlemci mimarisi, Python sürümü, derleyici bilgisi ve Opy-logger sürümü bilgisi yer almaktadır.

## moduleinfo() Fonksiyonu
Bu fonksiyon, Opy-logger bilgilerini görüntülemek amacıyla oluşturuldu. 

Aşağıda örnek bir kod satırı bulunmaktadır.

`log.moduleinfo()`

Bu kod satırının çıktısında Opy-logger geliştirici bilgileri ve sürüm bilgileri yer almaktadır. 


## Çıktı Fonksiyonları
Tüm bu fonksiyonlar, çıktıda durum ve bilgi vermek için kullanılır. 

Aşağıda, tüm çıktı fonksiyonlarında kullanılan argümanlar belirtilmiştir.

| Argüman | Açıklaması |
|---------|------------|
| message | Geçerli fonksiyona bilgi mesajını bildirir. Fonksiyon içerisindeki ilk argüman olmalıdır ve değer eklenmesi zorunludur. Burada belirtilen metinler çıktı olarak döner. `message` argümanını fonksiyona eklemek zorunda değilsiniz. |
| category | Çıktıları sınıflandırmak için kategori ekleyebilirsiniz. Fonksiyon içerisindeki ikinci argüman olmalıdır ve eklenmesi zorunlu değildir. `category ` argümanını fonksiyona eklemek zorunda değilsiniz. |
| date | Çıktılardaki tarih durumunu belirtir. Varsayılan olarak çıktılarda tarih görüntülenir. Fonksiyon içerisindeki üçüncü argüman olmalıdır ve eklenmesi zorunlu değildir. `date ` argümanını fonksiyona eklemek zorunda değilsiniz. **True**: tarih görüntülensin, (varsayılan) **False**, tarih görüntülenmesin. |
| hide | Çıktıların görüntülenmeden log dosyasına yazdırılmasıyla ilgili ilgili seçeceği belirtir. Fonksiyon içerisinde dördüncü argüman olmalıdır ve eklenmesi zorunlu değildir. **True**: çıktı gizlensin, **False** çıktılar gizlenmesin. Varsayılan olarak çıktılar görüntülenir.

### info() Fonksiyonu
Çıktı fonksiyonlarından birisidir. Bilgi mesajlarını yazdırmak için kullanılır. Mavi renkle vurgulanmıştır.

Aşağıda örnek kod satırları bulunmaktadır.

`log.info('Bu bir bilgi mesajıdır.')`

`log.info('Bu bir bilgi mesajıdır.', 'KATEGORI', False)`

`log.info('Bu bir bilgi mesajıdır.', 'KATEGORI', False, False)`

### error() Fonksiyonu
Hata mesajlarını yazdırmak için kullanılır. Kırmızı renkle vurgulanmıştır.

Aşağıda örnek kod satırları bulunmaktadır.

`log.error('Bu bir hata mesajıdır.', False)`

`log.error(message='Bu bir hata mesajıdır.', category='Kategori', date=True)`

`log.error(message='Bu bir hata mesajıdır.', category='Kategori', date=True, hide=True)`

### warning() Fonksiyonu
Uyarı mesajlarını yazdırmak için kullanılır. Sarı renkle vurgulanmıştır.

Aşağıda örnek kod satırları bulunmaktadır.

`log.warning('Bu bir uyarı mesajıdır.', 'Kategori', True)`

### critical() Fonksiyonu
Kritik mesajları yazdırmak için kullanılır. Kalın kırmızı renkle vurgulanmıştır.

Aşağıda örnek kod satırları bulunmaktadır.

`log.critical('Bu bir kritik mesajdır.')`

### output() Fonksiyonu
Çıktı mesajlarını yazdırmak için kullanılır. Mor renkle vurgulanmıştır. Bu fonksiyon diğer log modüllerinde bulunmayabilir. Genel amacı, os yada subprocess modüllerindeki çıktıları ekrana yazdırmaktır.

Aşağıda örnek kod satırları bulunmaktadır.

`log.output('Bu ls komutunun çıktısıdır.', date=False)`

### debug() Fonksiyonu
Hata ayıklama mesajlarını yazdırmak için kullanılır. Gri renkle vurgulanmıştır.

Aşağıda örnek kod satırları bulunmaktadır.

`log.debug('Bu bir hata ayıklama mesajıdır.', date=False)`