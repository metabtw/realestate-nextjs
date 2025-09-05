# Emlak İlan Sitesi

Modern ve kullanıcı dostu bir emlak ilanları web sitesi. Next.js 14, TypeScript ve Tailwind CSS kullanılarak geliştirilmiştir.

## 🚀 Özellikler

### Ana Özellikler
- **Responsive Tasarım**: Tüm cihazlarda mükemmel görünüm
- **Modern UI/UX**: Tailwind CSS ile şık ve kullanıcı dostu arayüz
- **Hızlı Performans**: Next.js 14 App Router ile optimize edilmiş
- **TypeScript Desteği**: Tip güvenliği ve geliştirici deneyimi
- **SEO Optimizasyonu**: Arama motorları için optimize edilmiş

### İlan Yönetimi
- **İlan Listeleme**: Tüm ilanları grid formatında görüntüleme
- **Detaylı Filtreleme**: Konum, fiyat aralığı ve oda sayısına göre filtreleme
- **İlan Detayları**: Her ilan için detaylı bilgi sayfası
- **Öne Çıkan İlanlar**: Ana sayfada özel olarak vurgulanan ilanlar
- **Görsel Galeri**: Her ilan için yüksek kaliteli görseller

### Admin Paneli
- **Güvenli Giriş**: JWT tabanlı authentication sistemi
- **İlan Yönetimi**: İlan ekleme, düzenleme ve silme
- **Dashboard**: İstatistikler ve genel bakış
- **Kullanıcı Dostu Arayüz**: Kolay kullanılabilir admin paneli

### Veritabanı
- **SQLite**: Hafif ve hızlı veritabanı çözümü
- **Otomatik Kurulum**: İlk çalıştırmada otomatik tablo oluşturma
- **Örnek Veriler**: Test için hazır örnek ilanlar

## 🛠️ Teknolojiler

- **Frontend**: Next.js 14, React 18, TypeScript
- **Styling**: Tailwind CSS
- **Veritabanı**: SQLite3
- **Authentication**: JWT (JSON Web Tokens)
- **Validation**: Zod
- **Icons**: Lucide React
- **Image Optimization**: Next.js Image Component

## 📦 Kurulum

### Gereksinimler
- Node.js 18+ 
- npm veya yarn

### Adım Adım Kurulum

1. **Projeyi klonlayın**
   ```bash
   git clone <repository-url>
   cd emlakilan
   ```

2. **Bağımlılıkları yükleyin**
   ```bash
   npm install
   ```

3. **Geliştirme sunucusunu başlatın**
   ```bash
   npm run dev
   ```

4. **Tarayıcıda açın**
   ```
   http://localhost:3000
   ```

## 🗂️ Proje Yapısı

```
emlakilan/
├── src/
│   ├── app/                    # Next.js App Router
│   │   ├── admin/              # Admin paneli sayfaları
│   │   │   ├── dashboard/      # Admin dashboard
│   │   │   ├── login/          # Admin giriş sayfası
│   │   │   └── properties/     # İlan yönetimi
│   │   ├── api/                # API rotaları
│   │   │   ├── admin/          # Admin API'leri
│   │   │   └── properties/     # İlan API'leri
│   │   ├── contact/            # İletişim sayfası
│   │   ├── properties/         # İlan sayfaları
│   │   ├── globals.css         # Global CSS
│   │   ├── layout.tsx          # Ana layout
│   │   └── page.tsx            # Ana sayfa
│   ├── components/             # React bileşenleri
│   │   ├── Footer.tsx          # Footer bileşeni
│   │   ├── Header.tsx          # Header bileşeni
│   │   ├── PropertyCard.tsx    # İlan kartı bileşeni
│   │   └── PropertyFilter.tsx  # Filtreleme bileşeni
│   └── lib/                    # Yardımcı kütüphaneler
│       ├── auth.ts             # Authentication
│       └── database.ts         # Veritabanı işlemleri
├── public/                     # Statik dosyalar
├── database.sqlite             # SQLite veritabanı
├── next.config.ts              # Next.js konfigürasyonu
├── tailwind.config.ts          # Tailwind CSS konfigürasyonu
└── tsconfig.json               # TypeScript konfigürasyonu
```

## 🔧 Konfigürasyon

### Veritabanı
Proje SQLite kullanır ve ilk çalıştırmada otomatik olarak `database.sqlite` dosyası oluşturulur.

### Admin Paneli
Varsayılan admin bilgileri:
- **Kullanıcı Adı**: admin
- **Şifre**: admin123

### Görsel Yönetimi
Görseller için Unsplash API'si kullanılmaktadır. `next.config.ts` dosyasında görsel domainleri yapılandırılmıştır.

## 📱 Sayfalar ve Özellikler

### Ana Sayfa (`/`)
- Hero section
- Öne çıkan ilanlar
- Hızlı filtreleme
- İstatistikler

### İlanlar Sayfası (`/properties`)
- Tüm ilanların listelenmesi
- Gelişmiş filtreleme seçenekleri
- Sayfalama
- Grid/Liste görünümü

### İlan Detay Sayfası (`/properties/[id]`)
- Detaylı ilan bilgileri
- Yüksek çözünürlüklü görseller
- İletişim bilgileri
- Benzer ilanlar

### İletişim Sayfası (`/contact`)
- İletişim formu
- Harita entegrasyonu
- İletişim bilgileri

### Admin Paneli (`/admin`)
- **Giriş** (`/admin/login`): Güvenli admin girişi
- **Dashboard** (`/admin/dashboard`): Genel bakış ve istatistikler
- **İlan Yönetimi** (`/admin/properties`): İlan ekleme, düzenleme, silme

## 🔒 Güvenlik

- JWT tabanlı authentication
- API rotalarında yetkilendirme kontrolü
- XSS koruması
- CSRF koruması
- Input validation (Zod ile)

## 🎨 Tasarım Sistemi

### Renkler
- **Primary**: Blue (Mavi tonları)
- **Secondary**: Gray (Gri tonları)
- **Success**: Green
- **Error**: Red
- **Warning**: Yellow

### Tipografi
- **Font**: Inter (Google Fonts)
- **Başlıklar**: Font weights 600-700
- **Metin**: Font weight 400-500

### Bileşenler
- **Buttons**: Rounded corners, hover effects
- **Cards**: Shadow effects, hover animations
- **Forms**: Focus states, validation feedback
- **Navigation**: Responsive menu, active states

## 📊 API Endpoints

### İlan API'leri
- `GET /api/properties` - Tüm ilanları getir
- `GET /api/properties/[id]` - Belirli bir ilanı getir
- `POST /api/properties` - Yeni ilan ekle (Admin)
- `PUT /api/properties/[id]` - İlan güncelle (Admin)
- `DELETE /api/properties/[id]` - İlan sil (Admin)

### Admin API'leri
- `POST /api/admin/login` - Admin girişi
- `GET /api/admin/properties` - Admin için ilanları getir
- `GET /api/admin/stats` - Dashboard istatistikleri

## 🧪 Test

```bash
# Linting
npm run lint

# Type checking
npm run type-check

# Build test
npm run build
```

## 📈 Performans Optimizasyonları

- **Image Optimization**: Next.js Image component
- **Code Splitting**: Otomatik route-based splitting
- **Lazy Loading**: Bileşenler ve görseller için
- **Caching**: API responses ve static assets
- **Minification**: CSS ve JavaScript

## 🔄 Gelecek Özellikler

- [ ] Kullanıcı kayıt sistemi
- [ ] Favori ilanlar
- [ ] Gelişmiş arama (harita tabanlı)
- [ ] Email bildirimleri
- [ ] Çoklu dil desteği
- [ ] Dark mode
- [ ] PWA desteği
- [ ] Real-time chat

## 🤝 Katkıda Bulunma

1. Fork edin
2. Feature branch oluşturun (`git checkout -b feature/amazing-feature`)
3. Commit edin (`git commit -m 'Add amazing feature'`)
4. Push edin (`git push origin feature/amazing-feature`)
5. Pull Request açın

## 📞 İletişim

Sorularınız için:
- Email: tahtalime@gmail.com


## 🙏 Teşekkürler

- [Next.js](https://nextjs.org/) - React framework
- [Tailwind CSS](https://tailwindcss.com/) - CSS framework
- [Unsplash](https://unsplash.com/) - Görseller için
- [Lucide](https://lucide.dev/) - İkonlar için

---

**Not**: Bu proje eğitim ve demo amaçlı geliştirilmiştir. Üretim ortamında kullanmadan önce güvenlik ve performans testlerini tamamlayın.
