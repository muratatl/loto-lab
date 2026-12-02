# Loto Lab – Yayına Alma

Bu paket, Loto Lab'in herkese açık paylaşılabilir web uygulamasıdır.

## Özellikler
- Tek bir herkese açık bağlantı üzerinden erişim
- Kullanıcı hesabı yok
- Çekiliş verileri ve ayarlar tarayıcının yerel depolamasında tutulur
- TXT / CSV içe aktarma
- Çevrimdışı kullanım için Service Worker önbelleği
- iPhone, Android ve masaüstü tarayıcı desteği
- Mevcut kolon üretim kuralları korunmuştur

## GitHub Pages ile ücretsiz yayınlama
1. GitHub'da yeni bir public repository oluştur: `loto-lab`
2. Bu klasördeki dosyaların tamamını (index.html, manifest.webmanifest, sw.js, icon.svg) repository'nin kök dizinine yükle.
3. Repository > Settings > Pages bölümünü aç.
4. Build and deployment altında `Deploy from a branch` seç.
5. Branch olarak `main`, klasör olarak `/ (root)` seç ve Save'e bas.
6. GitHub'ın verdiği `https://KULLANICI.github.io/loto-lab/` adresini arkadaşlarınla paylaş.

## iPhone'da ana ekrana ekleme
1. Yayınlanan adresi Safari'de aç.
2. Paylaş simgesine dokun.
3. `Ana Ekrana Ekle` seçeneğini seç.

## Gizlilik
Veriler merkezi bir sunucuya gönderilmez. Her kullanıcının verileri kendi tarayıcısında saklanır. Bu nedenle bir kullanıcının yüklediği çekiliş dosyası diğer kullanıcılara görünmez. Tarayıcı verileri silinirse yerel kayıtlar da silinebilir.

## Önemli
Bu araç istatistik ve simülasyon içindir; çekilişleri tahmin etmez ve kazanç garantisi vermez.
