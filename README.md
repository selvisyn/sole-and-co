# sole-and-co
Premium ayakkabı e-ticaret arayüzü. HTML, CSS ve JavaScript ile sıfırdan geliştirildi: sepet, favoriler, kategori filtreleri ve arama.

# SOLE & CO

Premium ayakkabı markası için geliştirdiğim, çok sayfalı bir e-ticaret arayüzü. HTML, CSS ve JavaScript ile, çerçeve (framework) kullanmadan sıfırdan yazıldı.

**Canlı demo:** https://selvisyn.github.io/sole-and-co/

<!-- Ekran görüntüsünü repoya "screenshot.png" adıyla yükleyip aşağıdaki satırı açın:
![SOLE & CO ana sayfa](screenshot.png)
-->

> Bu proje bir portföy/demo çalışmasıdır. Ürünler ve görseller temsilidir, ödeme entegrasyonu bulunmaz.

## Özellikler

- **Sepet:** Ürün ekleme, çıkarma, adet artırma/azaltma ve otomatik toplam hesaplama
- **Favoriler:** Kalp ikonuyla favoriye ekleme/çıkarma, ayrı bir favoriler sayfası
- **Kalıcı veri:** Sepet ve favoriler `localStorage` ile saklanır, sayfa yenilense de kaybolmaz
- **Canlı sayaçlar:** Navbar'daki sepet ve favori rozetleri anlık güncellenir
- **Kategori filtreleri:** Klasik, loafer, spor, topuklu ve indirim kategorilerinde animasyonlu filtreleme
- **Bildirimler:** Sepete ekleme ve favori işlemleri için toast mesajları
- **Duyarlı tasarım:** Mobil menü ve farklı ekran boyutlarına uyumlu yerleşim
- **Ekstra:** Scroll animasyonları, beden seçimi, bülten ve iletişim formu doğrulaması

## Kullanılan Teknolojiler

- HTML5, CSS3, JavaScript (ES6+)
- Bootstrap 5 ve Bootstrap Icons (CDN)
- Google Fonts (Playfair Display, Inter)

## Proje Yapısı

```
├── index.html       # Ana sayfa (kategoriler, koleksiyon, hakkımızda, iletişim)
├── sepet.html       # Sepet sayfası
├── favoriler.html   # Favoriler sayfası
├── shoe-style.css   # Tüm site stilleri
└── shoe-main.js     # Sepet, favoriler, filtreleme ve arayüz mantığı
```

## Yerel Çalıştırma

Kurulum gerektirmez.

```bash
git clone https://github.com/selvisyn/sole-and-co.git
cd sole-and-co
```

Ardından `index.html` dosyasını tarayıcıda açmanız yeterli.

## Notlar

- Ödeme adımı bilinçli olarak eklenmemiştir. "Ödemeye Geç" butonu demo bilgilendirmesi gösterir.
- Ürün görselleri harici kaynaklardan yüklenir ve yalnızca gösterim amaçlıdır.

## Geliştirici

**Selvinaz Sayın** — Bilgisayar Mühendisi
[GitHub](https://github.com/selvisyn) · [LinkedIn](https://www.linkedin.com/in/selvinaz-sayin/)
