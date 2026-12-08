# Anestezi Dijital Onam Sistemi – Sesli Asistanlı Mobil Prototip
 
Hastanın anestezi öncesi **bilgilendirme ve rıza (onam) sürecini** telefondan, **sesli yönlendirme** ile tamamlayabildiği bir mobil uygulama prototipi.
 
Hasta, bilgilendirme metnini bölüm bölüm **okuyabilir veya dinleyebilir**, kararını **sesle ya da dokunarak** verir, ekrana **dijital imzasını** atar ve süreç sonunda bir **PDF onam belgesi** oluşturulur.
 
> Bu proje bir **tez çalışması** kapsamında geliştirilmiş akademik bir prototiptir; klinik kullanım için değildir.
> Uygulamadaki hasta kaydı **kurgusaldır**.
>
> ⚠️ **e-Devlet ve e-Nabız ile gerçek bir bağlantı yoktur.** "e-Devlet ile Giriş Yap" ekranı yalnızca akışı göstermek için hazırlanmış bir **simülasyondur**: hiçbir kimlik bilgisi istenmez, hiçbir resmî sisteme istek gönderilmez; butona basıldığında uygulama içindeki kurgusal demo hasta kaydı yüklenir. Uygulama, e-Devlet, Sağlık Bakanlığı veya adı geçen hastanenin resmî bir ürünü değildir.
 
<p align="center">
  <img src="docs/ekranlar/01_giris.jpg" width="200">
  <img src="docs/ekranlar/08_bilgilendirme.jpg" width="200">
  <img src="docs/ekranlar/10_imza.jpg" width="200">
  <img src="docs/ekranlar/13_pdf_belge.jpg" width="200">
</p>
 
---
 
## Neden?
 
Ameliyat öncesi imzalanan anestezi onam formları, tıbbi terimler ve karmaşık cümle yapıları nedeniyle hastaların büyük bölümü için **anlaşılması güç metinlerdir**. Türkçe için geliştirilmiş okunabilirlik ölçütleriyle (Ateşman, Bezirci-Yılmaz) yapılan değerlendirmeler de bu formların zor anlaşılır düzeyde olduğunu göstermektedir.
 
Özellikle yaşlı, okuma güçlüğü çeken veya görme sorunu olan hastalar metni gerçekten anlamadan imzalayabilir; bu da onamın "bilgilendirilmiş" niteliğini zayıflatır. Bu prototip, hastanın metni **dinleyerek** anlamasını ve süreci **konuşarak** tamamlayabilmesini hedefler.
 
---
 
## Özellikler
 
- **Sesli yönlendirme (TTS + STT):** Her ekranda asistan ne yapılacağını sesli anlatır, hastanın sözlü komutlarını dinler. Ekran okumakta zorlanan, yaşlı veya görme güçlüğü olan hastalar için erişilebilirlik hedeflenmiştir.
- **e-Devlet ile giriş (yalnızca simülasyon, gerçek bağlantı yok):** Kurgusal demo hastanın kimlik ve sağlık bilgileri (alerji, kullanılan ilaçlar, bilinen hastalıklar, boy, kilo) forma otomatik gelir; kimlik alanları kilitlenir.
- **Sesli anamnez:** Asistan sigara ve alkol kullanımını sorar; "evet / hayır" ve sayısal cevapları ("on yıldır", "bir paket") anlayıp formu doldurur, sonunda özeti okur.
- **İki dil:** Türkçe ve İngilizce arayüz (sesli yönlendirme şu an Türkçe).
- **Bölüm bölüm bilgilendirme:** Anestezi bilgilendirme metni 10 bölüm halinde gösterilir ve sesli okunur; hasta her bölümü "okudum / anladım" diyerek ya da işaretleyerek onaylar, "tekrar" diyerek yeniden dinleyebilir.
- **Üç karar yolu:** Metni okuyup/dinleyip karar verme, **okumadan onaylama** veya **okumadan reddetme** (son ikisinde ek onay penceresi çıkar).
- **Dijital imza:** Hasta parmağıyla ekrana imza atar; "kaydet / tamamladım" komutu ile imza kaydedilir.
- **PDF belge:** Hasta bilgileri, bilgilendirme durumu, karar ve imza tek bir PDF'te toplanır; paylaşılabilir.
 
---
 
## Uygulama Akışı
 
```
e-Devlet Girişi    ──► Dil Seçimi ──► Hasta Bilgileri ──► Bilgilendirme Seçimi
  (simülasyon)          (TR / EN)     (otomatik + sesli     │
                                       anamnez)             ├─► Metni Oku / Dinle ──► Bölüm bölüm onay ──┐
                                                            ├─► Okumadan Onaylıyorum ────────────────────┤
                                                            └─► Okumadan Reddediyorum ───────────────────┤
                                                                                                         ▼
                                                                            Dijital İmza ──► Tamamlandı (PDF + paylaş)
```
 
| Ekran | Dosya | Açıklama |
|---|---|---|
| Giriş | `app/index.tsx` | e-Devlet girişi simülasyonu (gerçek bağlantı yok), kişisel karşılama |
| Dil seçimi | `app/dil-secimi.tsx` | Türkçe / İngilizce, sesli veya dokunarak |
| Hasta bilgileri | `app/hasta-bilgileri.tsx` | Otomatik dolan form + sesli sigara/alkol soruları |
| Bilgilendirme seçimi | `app/bilgilendirme-secim.tsx` | Oku/dinle, okumadan onayla, okumadan reddet |
| Bilgilendirme | `app/bilgilendirme.tsx` | Bölüm bölüm metin, sesli okuma, onay/ret kararı |
| İmza | `app/imza.tsx` | Dijital imza alanı ve beyan |
| Tamamlandı | `app/tamamlandi.tsx` | PDF oluşturma ve paylaşma |
| Test ekranları | `app/mic-test.tsx`, `app/stt-test.tsx` | Mikrofon izni ve Türkçe ses tanıma testi |
 
![Genel uygulama akışı](docs/diyagramlar/genel_akis.png)
 
### Ekran Görüntüleri
 
<table>
  <tr>
    <td align="center"><img src="docs/ekranlar/01_giris.jpg" width="200"><br><sub>e-Devlet girişi (simülasyon)</sub></td>
    <td align="center"><img src="docs/ekranlar/02_hosgeldiniz.jpg" width="200"><br><sub>Kişisel karşılama</sub></td>
    <td align="center"><img src="docs/ekranlar/03_dil_secimi.jpg" width="200"><br><sub>Dil seçimi</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/ekranlar/04_hasta_bilgileri.jpg" width="200"><br><sub>Otomatik dolan hasta bilgileri</sub></td>
    <td align="center"><img src="docs/ekranlar/05_hasta_bilgileri_aliskanliklar.jpg" width="200"><br><sub>Sesli alışkanlık soruları</sub></td>
    <td align="center"><img src="docs/ekranlar/06_bilgilendirme_secim.jpg" width="200"><br><sub>Bilgilendirme seçimi</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/ekranlar/07_okumadan_onay_dogrulama.jpg" width="200"><br><sub>Okumadan onayda çift doğrulama</sub></td>
    <td align="center"><img src="docs/ekranlar/08_bilgilendirme.jpg" width="200"><br><sub>Bölüm bölüm sesli bilgilendirme</sub></td>
    <td align="center"><img src="docs/ekranlar/09_genel_beyan.jpg" width="200"><br><sub>Genel beyan ve karar</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/ekranlar/10_imza.jpg" width="200"><br><sub>Dijital imza</sub></td>
    <td align="center"><img src="docs/ekranlar/11_imza_uyari.jpg" width="200"><br><sub>İmzasız devam uyarısı</sub></td>
    <td align="center"><img src="docs/ekranlar/12_tamamlandi.jpg" width="200"><br><sub>Kayıt özeti</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/ekranlar/13_pdf_belge.jpg" width="200"><br><sub>Oluşturulan PDF belge</sub></td>
    <td></td>
    <td></td>
  </tr>
</table>
 
### Sesli Komut Örnekleri
 
| Ekran | Komutlar |
|---|---|
| Dil seçimi | "Türkçe", "English", "devam" |
| Hasta bilgileri | "evet", "hayır", "on yıldır", "bir paket" |
| Bilgilendirme (bölüm) | "okudum", "dinledim", "anladım" → sonraki bölüm · "tekrar", "anlamadım" → yeniden oku |
| Bilgilendirme (karar) | "bilgilendirildim ve onaylıyorum" · "bilgilendirildim ve reddediyorum" |
| İmza | "kaydet", "imzayı tamamladım", "devam" |
 
---
 
## Kullanılan Teknolojiler
 
| Alan | Teknoloji |
|---|---|
| Çatı | React Native 0.81 · Expo SDK 54 · React 19 · TypeScript |
| Navigasyon | Expo Router (dosya tabanlı yönlendirme) |
| Metinden sese (TTS) | `expo-speech` |
| Sesten metne (STT) | `expo-speech-recognition` (tr-TR) |
| Dijital imza | `react-native-signature-canvas` |
| PDF ve paylaşım | `expo-print` · `expo-sharing` |
 
---
 
## Sesli Sistem Nasıl Çalışıyor?
 
**Ortak motor + ekran asistanları.** Konuşma (TTS) ve dinleme (STT) mantığı tek bir ortak modülde toplanmıştır: `hooks/useSesliYonlendirme.ts`. Giriş, dil seçimi, bilgilendirme seçimi, bilgilendirme ve imza ekranlarının her biri, bu motoru kendi komut listesiyle kullanan ince bir asistan hook'una sahiptir (`hooks/use…Asistani.ts`). Böylece kod tekrarı önlenir.
 
**Döngü:**
1. Ekran açılır, asistan yönergeyi sesli okur.
2. Okuma bitince mikrofon açılır (`tr-TR`).
3. Hastanın konuşması metne çevrilir.
4. Metin ekranın komut listesiyle eşleşirse ilgili işlem yapılır; eşleşmezse asistan tekrar sorar.
 
**Türkçe komut normalizasyonu.** Ses tanıma motoru Türkçe karakterleri tutarsız döndürebildiği için gelen metin ve komutlar karşılaştırılmadan önce normalize edilir (`ı→i, ş→s, ğ→g, ü→u, ö→o, ç→c`). "oku" ile "okumadan", "dinle" ile "dinledim" gibi birbirini içeren komutlar kelime sınırına göre ayırt edilir.
 
**Tıbbi metin için TTS ön işleme.** Bilgilendirme metni seslendirilmeden önce onlarca dönüştürme kuralından geçer: kısaltmalar anlaşılır okunur (`EKG → "E K G"`, `IV → "damar içi"`), oranlar sözel hale gelir (`1/10.000 → "on binde bir"`), Roma rakamlı maddeler "Birinci madde" şeklinde okunur, tamamı büyük harfli kelimeler harf harf okunmasın diye dönüştürülür.
 
**Hasta bilgileri asistanı.** Sigara/alkol soruları ayrı bir durum makinesiyle (`useHastaBilgileriAsistani.ts`) yönetilir. "Evet/hayır" ve yazıyla söylenen sayıları ("on yıldır", "bir paket") ayıklar; bir soru 3 kez anlaşılmazsa o adımı atlayıp devam eder, böylece hasta takılı kalmaz.
 
**Çift doğrulama.** "Okumadan onaylıyorum" veya "okumadan reddediyorum" seçildiğinde ayrı bir onay penceresi açılır ve karar ikinci kez teyit edilir.
 
> Metinden sese (TTS) cihaz üzerinde çalışır; ses tanıma (STT) cihazın çevrimiçi tanıma servisini kullandığı için internet bağlantısı gerektirir.
 
### Diyagramlar
 
<details>
<summary><b>Sistem mimarisi (katmanlı yapı)</b></summary>
 
![Sistem mimarisi](docs/diyagramlar/sistem_mimarisi.png)
</details>
 
<details>
<summary><b>Ekran bazlı sesli asistan mimarisi</b></summary>
 
![Sesli asistan mimarisi](docs/diyagramlar/sesli_asistan_mimarisi.png)
</details>
 
<details>
<summary><b>Ortak motor ve ekran asistanı ilişkisi (sıra diyagramı)</b></summary>
 
![Sıra diyagramı](docs/diyagramlar/ortak_motor_sira_diyagrami.png)
</details>
 
<details>
<summary><b>Sesli komut işleme akışı</b></summary>
 
![Sesli komut işleme](docs/diyagramlar/sesli_komut_isleme.png)
</details>
 
<details>
<summary><b>Bilgilendirme metni durum makinesi</b></summary>
 
![Durum makinesi](docs/diyagramlar/bilgilendirme_durum_makinesi.png)
</details>
 
<details>
<summary><b>İmza ve PDF üretim akışı</b></summary>
 
![İmza ve PDF akışı](docs/diyagramlar/imza_pdf_akisi.png)
</details>
 
---
 
## Proje Yapısı
 
```
├── app/                         # Ekranlar (Expo Router)
├── hooks/                       # Ekran bazlı sesli asistan hook'ları + ortak STT/TTS motoru
├── data/
│   ├── bilgilendirmeMetinleri.ts   # İki dilli anestezi bilgilendirme metni (10 bölüm)
│   └── mockHastaDatabase.ts        # e-Devlet / e-Nabız simülasyonu (kurgusal demo hasta)
├── assets/images/               # Uygulama ikonları
├── docs/
│   ├── ekranlar/                # Ekran görüntüleri
│   └── diyagramlar/             # Mimari ve akış diyagramları
├── app.json                     # Expo yapılandırması (mikrofon / ses tanıma eklentileri)
└── package.json
```
 
---
 
## Kurulum ve Çalıştırma
 
**Gereksinimler:** Node.js, Android Studio (Android SDK) veya fiziksel bir Android cihaz.
 
```bash
npm install
npx expo run:android
```
 
> **Not:** Ses tanıma (`expo-speech-recognition`) yerel bir modül olduğu için uygulama **Expo Go'da tam çalışmaz**; yukarıdaki komutla bir **development build** oluşturulmalıdır. İlk açılışta mikrofon ve ses tanıma izni istenir.
 
Mikrofon ve Türkçe ses tanımanın cihazda çalıştığını kontrol etmek için `mic-test` ve `stt-test` ekranları kullanılabilir.
 
---
 
## Veri ve Kaynak Notları
 
- **Bilgilendirme metni:** Türkçe metin, K.B.Ü. Karabük Eğitim ve Araştırma Hastanesi'nin *Anestezi Hasta Bilgilendirme ve Rıza Belgesi (HB.RB.01)* belgesine dayanır. İngilizce çeviri bu çalışma kapsamında yapılmıştır ve tıbbi uzman onayı almamıştır; yalnızca arayüz tasarımı amaçlıdır.
- **e-Devlet / e-Nabız:** Uygulamada gerçek bir e-Devlet veya e-Nabız bağlantısı **bulunmaz**. `mockHastaDatabase.ts` içindeki `eDevletGirisYap()` fonksiyonu ağ isteği yapmaz; kısa bir bekleme sonrasında sabit, kurgusal bir demo hasta kaydı döndürür. Hasta kaydındaki ad, T.C. kimlik numarası (`12345678901`) ve sağlık bilgileri tamamen kurgusaldır. Gerçek e-Devlet / e-Nabız entegrasyonu Sağlık Bakanlığı API izinleri ve KVKK kapsamında veri paylaşım protokolleri gerektirdiği için tez kapsamı dışında bırakılmıştır. Simülasyon katmanı, uygulamanın geri kalanı değişmeden gerçek API ile değiştirilebilecek şekilde tasarlanmıştır.
 
## Sınırlamalar ve Geliştirme Fikirleri
 
- Gerçek e-Devlet SSO ve e-Nabız entegrasyonu
- Hasta verilerinin ekranlar arasında Context API / güvenli depolama ile taşınması
- Oluşturulan belgenin hastane bilgi yönetim sistemine (HBYS) ve personel paneline güvenli aktarımı
- İngilizce sesli yönlendirmenin tüm ekranlara genişletilmesi
- Klinik personel ve hastalarla kullanılabilirlik testleri
- Hukuki geçerlilik için zaman damgası, nitelikli elektronik imza ve güvenli saklama
 
---
 
**Geliştiren:** Adnan Kaban · Tez çalışması
 
