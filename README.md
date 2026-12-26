# Murat Kanlıdere — Bursa Özel Direksiyon Eğitimi

Tek dosyalı (`index.html`), mobil öncelikli, yüksek güven veren ve uydurma veri içermeyen Türkçe özel direksiyon eğitmeni web sitesi.

## Dosya Yapısı

- `index.html` — Tüm HTML, CSS ve JavaScript tek dosya içinde.
- `README.md` — Yayına alma ve düzenleme kontrol listesi.
- `.gitignore` — Gereksiz sistem/geçici dosyaları hariç tutar.

## Yayına Almadan Önce Doldurulacak `CONFIG` Alanları

`index.html` dosyasındaki `<script>` bloğunun en üstünde yer alan `CONFIG` nesnesini açın. Sayfadaki tüm ilgili metinler, telefon/WhatsApp bağlantıları ve hizmet bilgileri otomatik olarak bu nesneden okunur.

### Şu An Girili Olan Bilgiler
- `INSTRUCTOR_NAME`: `"Murat Kanlıdere"`
- `PHONE_DISPLAY`: `"+90 535 810 83 16"`
- `WHATSAPP_NUMBER`: `"905358108316"` *(sadece rakamlar ve ülke kodu ile, `+`, boşluk veya tire olmadan)*
- `SERVICE_AREAS`: `"Bursa (Tüm İlçeler)"`

### Murat Kanlıdere'den Alınıp Güncellenecek Alanlar
- [ ] `TRANSMISSION`: Vites tipi (`"Manuel"`, `"Otomatik"` veya `"Manuel & Otomatik"`)
- [ ] `CAR_INFO`: Eğitim aracı marka, model, yıl ve çift pedal durumu (örn. `"Çift pedallı ..."` — teyit edilmeden yazmayın)
- [ ] `LESSON_DURATION`: Tek ders süresi (örn. `"60 dk"` veya `"2 x 45 dk"`)
- [ ] `LESSON_PRICE`: Ders ücreti (örn. güncel ücret ya da `"WhatsApp'tan bilgi alabilirsiniz"`)
- [ ] `EXPERIENCE_YEARS`: Eğitmenlik/direksiyon eğitimi deneyim süresi (örn. `"15 Yıl"`)
- [ ] `WORKING_HOURS`: Çalışma günleri ve saat aralığı (örn. `"Pazartesi – Pazar, 09:00 – 19:00"`)

> Not: `WHATSAPP_NUMBER` alanı boş bırakılırsa veya köşeli parantezli bir yer tutucu (`[...]`) olarak kalırsa, WhatsApp butonları ölü bir bağlantıya gitmez; kullanıcıya anlaşılır bir bilgi mesajı gösterir.

## Yerel Önizleme

```bash
cd projects/murat-direksiyon
python3 -m http.server 8000
```

Ardından tarayıcınızda `http://localhost:8000` adresini açın.

## Yayına Alma (Deploy)

Bu proje sıfır derleme (no-build) statik bir sitedir. Aşağıdaki yöntemlerden biriyle dakikalar içinde ücretsiz yayına alabilirsiniz:

1. **GitHub Pages:** Bu klasörü bir GitHub deposuna gönderin → *Settings → Pages → Deploy from a branch (`main` / root)*.
2. **Netlify / Cloudflare Pages / Vercel:** Depoyu bağlayın veya `index.html` dosyasını sürükleyip bırakın (build komutu gerekmez, yayın dizini `/`).
3. **Alan Adı & SEO:** Yayına aldıktan sonra Google'da daha kolay bulunabilmesi için site adresini Google Search Console'a ve varsa Google İşletme Profili'ne ekleyin.
