# Regal Takip: APK kurulum rehberi

Regl, yumurtlama ve döngü takip uygulaması. İki telefon aynı kayıtları görür.
Kayıtlar telefonda şifrelenir, sonra senin Firebase veritabanına yüklenir.
Firebase yalnızca şifreli veriyi görür.

Toplam süre: yaklaşık 40 dakika. Bilgisayardan yapman önerilir.

---

## BÖLÜM 1: GitHub'da APK'yı derlet

### 1.1 Hesap ve depo
1. github.com adresine gir. Hesabın yoksa **Sign up** ile oluştur.
2. Sağ üstte **+** > **New repository**.
3. **Repository name:** `dongum`
4. **Private** seç. Diğer kutulara dokunma.
5. **Create repository**.

### 1.2 Dosyaları yükle
1. Bu zip'i bilgisayarında aç (sağ tık > Ayıkla). `dongum-apk` klasörü çıkar.
2. GitHub'da boş deponun sayfasında **uploading an existing file** bağlantısına bas.
3. `dongum-apk` klasörünün **içindekileri** (www klasörü, package.json,
   capacitor.config.json, firebase-kurallari.json, README.md) seç ve sayfaya sürükle.
   Klasörün kendisini değil, içindekileri sürükle.
4. Aşağıda **Commit changes** düğmesine bas.

### 1.3 Derleme dosyasını elle ekle
`.github` klasörü gizli olduğu için sürüklemede kaybolabilir. Elle ekliyoruz.
1. Depoda **Add file** > **Create new file**.
2. Dosya adı kutusuna aynen yaz: `.github/workflows/build-apk.yml`
3. Aşağıdaki içeriği kutuya yapıştır:

```yaml
name: APK derle

on:
  push:
    branches: [main, master]
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Depoyu al
        uses: actions/checkout@v4

      - name: Node.js kur
        uses: actions/setup-node@v4
        with:
          node-version: 22

      - name: Java kur
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 21

      - name: Paketleri kur
        run: npm install

      - name: Android projesini oluştur
        run: |
          npx cap add android
          npx cap sync android

      - name: Debug APK derle
        working-directory: android
        run: ./gradlew assembleDebug

      - name: APK dosyasını yükle
        uses: actions/upload-artifact@v4
        with:
          name: dongum-apk
          path: android/app/build/outputs/apk/debug/app-debug.apk
          if-no-files-found: error
```
4. **Commit changes** (iki kez bas: biri sayfada, biri açılan pencerede).

(`.github` klasörü zip'te de var. Depoda `.github/workflows/build-apk.yml`
zaten görünüyorsa bu adımı atla.)

### 1.4 Derlemeyi izle ve APK'yı indir
1. Depoda **Actions** sekmesine bas. "APK derle" çalışıyor olmalı.
   Çalışmıyorsa soldan **APK derle** > **Run workflow** > **Run workflow**.
2. 5-8 dakika bekle. Yeşil tik = başarılı. Kırmızı çarpı = hata, işe tıkla,
   hata metnini bana gönder.
3. Biten işe tıkla, en alta in. **Artifacts** altındaki **dongum-apk** dosyasına bas.
   Zip iner, içinden `app-debug.apk` çıkar.

### 1.5 Telefona yükle
1. `app-debug.apk` dosyasını telefona gönder (USB, e-posta, Drive).
2. Telefonda dosyaya dokun. "Bilinmeyen uygulamaları yükleme" izni isterse
   **Ayarlar**'a bas, dosyayı açtığın uygulama için izni aç, geri dön.
3. Play Protect uyarısı çıkarsa **Yine de yükle**.
4. İkinci telefona aynı APK'yı yükle.

Bu noktada uygulama çalışır, ama iki telefon henüz aynı veriyi görmez.
Bunun için Bölüm 2'yi yap.

---

## BÖLÜM 2: İki telefonu eşleştir (Firebase)

Firebase, Google'ın ücretsiz veritabanı hizmetidir. Veriler telefonda şifrelenir,
Firebase'e şifreli gider. Bunun için Google hesabı yeterli, ödeme bilgisi gerekmez.

### 2.1 Proje oluştur
1. console.firebase.google.com adresine git, Google hesabınla gir.
2. **Create a project** (Proje oluştur) bas.
3. Ad olarak `dongum` yaz, **Continue**.
4. Google Analytics sorusunda anahtarı **kapat**, **Create project** bas.
5. Hazır olunca **Continue**.

### 2.2 Veritabanı oluştur
1. Soldaki menüden **Build** (Derle) > **Realtime Database** seç.
2. **Create Database** bas.
3. Konum: **Belgium (europe-west1)** seç (Türkiye'ye en yakın seçeneklerden).
4. Güvenlik kuralları sorusunda **Start in locked mode** (Kilitli modda başlat) seç.
   **Enable** bas.

### 2.3 Kuralları yapıştır
1. Veritabanı sayfasında üstte **Rules** (Kurallar) sekmesine bas.
2. Kutudaki her şeyi sil ve aşağıdakini yapıştır
   (aynısı zip'teki `firebase-kurallari.json` dosyasında da var):

```json
{
  "rules": {
    ".read": false,
    ".write": false,
    "rooms": {
      "$room": {
        ".read": true,
        ".write": true,
        ".validate": "newData.isString() && newData.val().length < 3000000"
      }
    }
  }
}
```
3. **Publish** (Yayınla) bas.

### 2.4 Veritabanı adresini kopyala
1. **Data** (Veri) sekmesine dön.
2. Üstte `https://dongum-xxxxx-default-rtdb.europe-west1.firebasedatabase.app`
   gibi bir adres görürsün. Bunu kopyala.
   Sonuna `/` ya da başka bir şey ekleme.
3. Bu adresi telefonuna not et ya da kendine mesaj at.

### 2.5 Birinci telefon
1. Uygulamayı aç. **Ayarlar** sekmesine git.
2. **İki telefonu eşleştir** kartında **Firebase veritabanı adresi** kutusuna adresi yapıştır.
3. **Eşleşme anahtarı oluştur** bas. (Örnek veriler silinir.)
4. Anahtar ekranda görünür. **Anahtarı kopyala** bas.
5. Üstte "Son eşitleme ..." yazısını görmelisin. Hata yazarsa bölümün sonundaki
   Sorun giderme'ye bak.
6. Anahtarı ikinci telefona kendine özel bir mesajla gönder (e-posta, kendine
   WhatsApp mesajı). **Başkasıyla paylaşma.**

### 2.6 İkinci telefon
1. Uygulamayı aç, **Ayarlar** sekmesine git.
2. **2. telefon: anahtarı gir** altındaki kutuya anahtarı yapıştır.
3. **Bağlan** bas.
4. "Son eşitleme ..." görünce eşleşme tamam. Birinci telefondaki kayıtlar gelir.

Artık bir telefonda yaptığın kayıt diğerinde yaklaşık 20 saniye içinde görünür
(uygulama açıkken). Hemen görmek istersen Ayarlar > **Şimdi eşitle**.

### 2.7 Kendi verini başlat
Birinci telefonda **Ayarlar > Kendi verimle başla** bölümüne son regl tarihini,
döngü, regl ve luteal evre sürelerini gir, **Başlat** bas. Veriler iki telefona yayılır.

---

## Uygulamada yumurtlama nasıl hesaplanır

- Her gün için bazal ısı, LH testi, servikal mukus, cinsel aktivite, ilaç, belirti,
  ruh hali ve not girebilirsin.
- Yumurtlama günü şu sırayla belirlenir: bazal ısıda kalıcı yükselme (BBT),
  pozitif LH testi (ertesi gün), yumurta akı kıvamında mukus.
  Bunlardan hiçbiri yoksa tahmin kullanılır (sonraki regl tarihi eksi luteal evre).
- Tamamlanan döngülerde yumurtlamadan sonraki gün sayısı luteal evre olarak ölçülür
  ve sonraki tahminler buna göre düzelir.
- Doğurgan pencere yumurtlamadan 5 gün önce başlar, yumurtlamadan 1 gün sonra biter.
- Tüm değerler tahmindir. Uygulama doğum kontrol yöntemi değildir.

## Sorun giderme

**"Firebase izin vermedi"** Kuralları 2.3'teki gibi yapıştırıp **Publish** bastığından emin ol.

**"Veritabanı adresi bulunamadı"** Adresi Firebase Data sekmesinden aynen kopyala.
`https://` ile başlamalı, sonunda `/` olmamalı.

**"Anahtar bu kayıtla uyuşmuyor"** Anahtarı eksiksiz kopyala. Gerekirse birinci
telefonda **Anahtarı göster** ile yeniden kopyala.

**"Bağlantı yok"** İnternet bağlantısını kontrol et. Uygulama bağlanınca kendi eşitler.

**Actions'ta kırmızı çarpı** İşe tıkla, kırmızı adıma bas, hata metnini bana gönder.

## Bilmen gerekenler

- Bu bir debug APK'dır, kendi cihazların için yeterlidir. Play Store için imzalı sürüm gerekir.
- Telefonlar aynı anda aynı günü değiştirirse son yapılan değişiklik kalır.
- PIN her telefonda ayrı ayarlanır ve eşitlenmez.
- Anahtarı kaybedersen eşleşmeyi kaldırıp yeniden oluştur. Kayıtlar telefonda durur.
- Uygulamayı silersen o telefondaki kayıtlar gider. Eşleşmişsen diğer telefonda ve
  Firebase'de şifreli kopya kalır; anahtarla geri alabilirsin.
