# VAG ABS Coding Calculator — Wiki

[English](Home) · [Türkçe](TR-Home)

> Ayrıntılı belgeler depodaki `docs/` klasöründe de tutulmaktadır.

## İçindekiler

1. [Ana sayfa](TR-Home) — genel bakış *(bu sayfa)*
2. [Kurulum](TR-Installation) — Windows, macOS, Linux
3. [Kod çözümleme](TR-Decoding)
4. [Kod üretme](TR-Generating)
5. [VIN çözümleme](TR-VIN)
6. [Modül aileleri](TR-Families)
7. [Ayna kuralı](TR-Mirror-Rule)
8. [Veri setini genişletme](TR-Dataset)
9. [Kaynaktan derleme](TR-Building)

## Program ne yapar

VAG araçlarının ABS/ESP uzun kodlamasını okuyan ve üreten masaüstü araç.
Tamamen çevrimdışı çalışır; veri seti programla birlikte gelir.

Program **araçla konuşmaz**. CAN veya tanı arayüzü yoktur. Kodlamayı kontrol
ünitesinden okuyup burada çözümler, neyi değiştirmek istediğinizi anlarsınız,
yeniden kod üretir ve kendi tanı aracınızla geri yazarsınız.

> ⚠️ Yazmadan önce orijinal kodlamayı yedekleyin. Kabul edilen bir kod bile
> arıza kaydı bırakabilir.

## Tasarım ilkeleri

**Veri seti programdır.** Bayt rolleri, ayna haritaları ve VIN ofsetleri
`src/data/mk100_dataset.json` içindedir, kodda değil. Yeni bir aile eklemek veri
düzenlemektir, kod yazmak değil.

**Her şey gerçek araçlardan türetilir.** Bir ayna haritası yalnızca o ailenin
gerçek araç kayıtlarında geçerliyse kabul edilir. Doğrulayıcı geçer oranını
bildirir ve %90'ın altını reddeder.

**Hiçbir şey gizlenmez.** Girdinizden çözülemeyen bir bayt için program en sık
görülen değeri kullanır ve bunu yüzdesiyle birlikte söyler.

**İki dil, karışmadan.** Türkçe ve İngilizce eksiksiz ve ayrıdır. Dil değiştirildiğinde
hata mesajları dahil her metin değişir.