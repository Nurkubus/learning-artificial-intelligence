##Networking (Ağ Temelleri)
##IP (Internet Protocol)
Ağ üzerindeki cihazın adresidir,
Her cihazın benzersiz bir IP'si vardır,
Ör: 192.168.1.10
IP : Bu cihaz nerede ? sorusunun cevabıdır.
##Port
Aynı IP üzerinde hangi uygulamaya gideceğini belirtir,
0 – 65535 arası,
Örnek:
HTTP → 80,
HTTPS → 443,
MySQL → 3306.
Port: Cihazdaki hangi program? sorusunun cevabıdır.
##DNS (Domain Name System)
Alan adını IP'ye çevirir,
İnsanlar isimle, bigisayarlar IP ile çalışır
Örnek:
google.com → 142.250.184.206
DNS: Telefon Rehberi
##TCP (Transmission Control Protocol)
Bağlantı tabanlı,
Verinin eksiksiz ve sıralı gitmesini sağlar,
Hata kontrolü vardır,
Yavaştır ama güvenlidir.
Kullanım:
Web (HTTP/HTTPS),
E-posta,
Dosya transferi.
TCP: Sağlam ama yavaş.
##UDP (User Datagram Protocol)
Bağlantısız,
Hızlı ama paket kaybı olabilir,
Hata kontrolü yoktur.
Kullanım:
Video / ses akışı,
Online oyunlar,
DNS.
UDP: Hızlı ama riskli.
##Paket Yapısı Nasıl Çalışır?
Veri internet üzerinden parçalara (paketlere) bölünerek gönderilir.
Bir Paket İçeriği:
Kaynak IP,
Hedef IP,
Kaynak Port,
Hedef Port,
Sıra numarası,
Veri (payload).
Büyük dosya → küçük paketler → hedefte tekrar birleştirilir
##TCP Paket Akışı
Bağlantı kurulur (3-way handshake),
Paketler sırayla gider,
Eksik paket varsa tekrar istenir,
Bağlantı kapatılır.
##Ping – Traceroute – Nslookup Ne İşe Yarar?
##Ping
Karşı taraf ulaşılabilir mi?
Gecikme süresini ölçer.
Örnek:
ping google.com
"Bu siteye erişebiliyor muyum?"
##Traceroute (Mac/Linux: traceroute, Windows: tracert)
Paketlerin hangi yollardan geçtiğini gösterir
Ağ sorunlarını bulmak için kullanılır.
##Nslookup
DNS sorgusu yapar,
Domain → IP dönüşümünü gösterir
Örnek:
nslookup google.com
"Bu alan adının IP'si ne"

##Buraya kadar olan kısmı kısaca özetlersek;
IP → cihaz adresi
Port → uygulama adresi
DNS → isim → IP çevirici
TCP → güvenli, sıralı
UDP → hızlı, bağlantısız
Ping → erişim testi
Traceroute → yol analizi
Nslookup → DNS sorgusu

##OSI & TCP/IP Katmanları##


##OSI Modeli (7 Katman)
OSI (Open Systems Interconnection), ağ iletişimini 7 katmana bölerek açıklar.
Teorik bir modeldir.

##7-Application (Uygulama)
Kullanıcının doğrudan kullandığı katman.
Uygulamalar burada çalışır.
Protokoller;
HTTP / HTTPS
FTP
SMTP
DNS
Örnek: Tarayıcıdan web sitesine girmek


##6-Presentation (Sunum)
Veriyi dönüştürür.
Şifreleme/şifre çözme.
Sıkıştırma
Örnek:  HTTPS → verinin şifrelenmesi

##5-Session (Oturum)
Oturum açma/kapama.
İki cihaz arasındaki iletişimi kontrol eder.
Örnek:  Kullanıcı giriş yaptıktan sonra oturumun açık kalması.

##4-Transport (Taşıma)
Verinin parçalara ayrılması,
Hata kontrolü,
Port numaraları.
Protokoller;
TCP
UDP
Örnek:  Veri paketlerinin sıralı ve eksiksiz gitmesi.

##3-Network (Ağ)
IP adresleme,
Yönlendirme(routing).
Protokoller;
IP
ICMP
Örnek: Paket hangi ağdan gidecek?


##2-Data Link (Veri Bağlantı)
MAC adresleri,
Aynı ağ içindeki iletişim,
Çerçeveleme (frame).
Protokoller;
Ethernet
ARP
Örnek:  Modem → bilgisayar arası iletişim.

##1-Physical (Fiziksel)
Kablolar,
Elektrik sinyalleri,
Bitlerin iletimi.
Örnek:  Ethernet kablosu, Wi-Fi sinyali

##OSI Ezber İpucu:
“All People Seem To Need Data Processing”
(Application, Presentation, Session, Transport, Network, Data Link, Physical)


##TCP/IP Modeli (4 Katman)
Gerçek hayatta kullanılan modeldir.
İnternet bu modelle çalışır.


##4-Application
OSI’nin:
_Application
_Presentation
_Session
katmanlarını kapsar.

Protokoller;
HTTP
FTP
SMTP
DNS

##3-Transport
TCP
UDP
Port numaraları.


##2-Internet
IP adresleme
Routing

Protokoller;
IP
ICMP

##1-Network Access
OSI’nin:
_Data Link
_Physical
katmanlarını kapsar.
Örnek:Ethernet, Wi-Fi


##“Bir web sitesine girdiğimizde arkada neler olur?”
Örnek olarak  www.google.com alalım;
##1-URL girilir (Application Katmanı)
Kullanıcı tarayıcıya adresi yazar.
Tarayıcı isteği hazırlar.
https://www.google.com

##2-DNS Sorgusu Yapılır (Application – Internet)
www.google.com → 142.250.xxx.xxx

##3-TCP Bağlantısı Kurulur (Transport)
Tarayıcı ↔ Sunucu arasında 3-way handshake
#TCP 3’lü el sıkışma:
SYN → bağlantı isteği
SYN-ACK → kabul
ACK → onay
Amacı; Güvenli ve sıralı iletişim.

##4-HTTPS ise Şifreleme Kurulur (Presentation)
Amacı;Verinin başkaları tarafından okunmasını engellemek

##5-HTTP İsteği Gönderilir (Application)
GET / HTTP/1.1
Host: www.google.com

##6_Paketleme ve Gönderim (Transport – Network)
IP → yön bulur
TCP → sıra ve bütünlük sağlar

##7-Sunucu İsteği Alır ve Yanıtlar
Sunucu isteği işler
HTML, CSS, JS dosyalarını hazırlar

200 OK
HTML içeriği

##8-Veri Geri Gönderilir
Yanıt paketlere bölünür
İstemciye ulaşır
Eksik paket varsa TCP yeniden ister

##9-Tarayıcı Sayfayı Render Eder
HTML → DOM
CSS → stil
JS → etkileşim

Ekranda web sitesi görünür :D

##10-Bağlantı Kapatılır (Session / Transport)
TCP bağlantısı kapatılır
Oturum sonlanır

