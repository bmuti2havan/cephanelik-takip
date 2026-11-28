# Cephanelik Takip

Cephanelik mal sorumluları için, internete bağlanmadan çalışan tek dosyalık kayıt ve evrak uygulaması.

## Ne yapar?
- Depo kontrolü (iki haftada bir), mühimmat giriş/çıkış, sayım ve 6 aylık kontrol kayıtlarını tutar.
- Stok, NPA, kapasite, müşterek depolama, ısı-nem, gecikme, depolama ömrü ve atışı men uyarıları verir.
- EK-5, EK-6, EK-7, EK-8, EK-9, EK-10, EK-11, sayım tutanağı, durum raporu ve aylık raporu PDF olarak hazırlar.
- Örnek mod, resimli kullanım kılavuzu, PIN kilidi, yedek alma ve yedek birleştirme.

## Kullanım
1. `index.html` dosyasını telefonda veya bilgisayarda Chrome / Edge ile açın.
2. **Diğer → Ayarlar → Veri paketini yükle** ile `cephanelik_veri_paketi.json` dosyasını bir kez yükleyin.
3. **Başlayalım** ile cephaneliği ve mühimmatı ekleyin.

## Veri paketi hakkında
Talimnameden alınan bilgiler (mühimmat kataloğu, form şablonları, kurallar, kılavuz görselleri) **HİZMETE ÖZEL** olduğu için bu repoda bulunmaz. Bu bilgiler ayrı bir veri paketi dosyasıyla birlik içinde dağıtılır. Veri paketi ve kayıt yedekleri bu repoya eklenmemelidir (`.gitignore`).

Uygulama internete bağlanmaz; kayıtlar yalnızca kullanılan cihazın tarayıcısında saklanır. Resmi kayıt, ıslak imzalı formlardır.

## Kullanılan açık kaynak bileşenler
- [jsPDF](https://github.com/parallax/jsPDF) (MIT)
- Liberation Serif yazı tipi (SIL Open Font License 1.1)
