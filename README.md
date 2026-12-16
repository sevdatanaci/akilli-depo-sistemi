# akilli-depo-sistemi
Akıllı Depo Otomasyon Sistemi
Bu proje, Java ve MySQL kullanılarak geliştirilmiş özet bir Depo Stok Takip ve Sipariş Otomasyonu dur. Nesneli Programlama (OOP) prensiplerine uygun olarak; Yönetici, Müşteri ve Depo Çalışanı olmak üzere üç farklı kullanıcı rolü üzerine kurgulanmıştır.

Projenin Amacı
Bir deponun stok alarmlarını aktif olarak takip etmek, azalan ürünler için otomatik sipariş oluşturmak ve merkezlerinde kurallı adres girişleriyle sipariş vermesini sağlamak mümkündür.

Kullanılan Teknolojiler
Dil: Java (JDK 21)
Arayüz (GUI): Java Swing (WindowBuilder)
Veritabanı: MySQL
Bağlantı: JDBC (MySQL Bağlayıcısı)
IDE: Eclipse
Özellikler
1. Yönetici (Admin)
Yeni ürün seçenekleri (Ürün Adı, Stok, Raf Yeri vb.).
ID numarası ile ürün kullanılabilir.
Tüm stok hareketlerini görüyor.
2. Müşteri (Müşteri) Modülü
Ürünleri listeleyip sepete seçenekleri.
Stok Kontrolü: Stoktan fazla ürün eklenmesi engellenir.
Akıllı Telefon ve Adres Kontrolü:
Telefon numarası +90 formatında ve 10 haneli olmalıdır.
Adres içinde "Mahalle", "Cadde/Sokak", "Bina No", "Daire No", "İlçe" gibi ibareler zorunludur.
Sistem sadece İstanbul içi siparişleri kabul eder (Türkçe/İngilizce karakterin gelişimi çözülmüştür).
Otomatik Sipariş: Müşteri satın alma alım yaptığında stok düşer. Eğer stok kritik seviyesinin (Min Stok)” inerse, sistem otomatik olarak depoyu maksimum seviyeye tamamlayacak siparişi verir.
3. Depo Çalışanı (İşçi) Modülü
Anlık stok listesi yenilenebilir.
Kritik Stok Raporu: Tek tuşla stoğu azalan ürünleri analiz edip listeler.
Kurulum
Veritabanı: * MySQL Workbench veya benzeri bir araçta akilli_depolistede bir veri tabanı oluşturulur.
Proje İçeriğindeki SQL kodlarını çalıştırarak tabloları ve UrunEklemeprosedürün birleştirilmesi.
Bağlantı Ayarı:
src/tr/com/akillidepo/veritabani/Baglanti.javadosyalarındaki KULLANICI_ADIve SIFREkendi MySQL bilgilerinizle güncelleyin.
nama:
GirisEkrani.javaparçalarını çalıştırarak uygulamayı başlatın.
Giriş Bilgileri
| Rol | Kullanıcı Adı | Şifre | | Yönetici | müdür | 2025| | Çalışan | calisan | 2025| | Müşteri | musteri | 2025|

Bu proje, Nesne Tabanlı Programlama dersleri kapsamındadır.
