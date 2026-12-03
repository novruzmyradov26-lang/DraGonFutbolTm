# DraGon Futbol TM – Android APK başlangıç projesi

## Önemli
Bu paket, telefondan GitHub Actions ile APK derlemek için hazırlanmış başlangıç projesidir. İçinde otomatik haber servisi, canlı skor API'si, gerçek kullanıcı hesabı, ortak sunucu veya gerçek reklam ağı bulunmaz. Haber ve reklam metinleri yalnızca uygulamanın kurulu olduğu telefonda saklanır. Bu nedenle bu sürümü yayınlanabilir/gelir getiren tamamlanmış ürün olarak görmeyin.

## APK'yı yalnızca telefonla oluşturma
1. Tarayıcıdan github.com adresine girip kendi hesabınla oturum aç. Hesap oluşturma/yaş şartları için ebeveyninden veya vasinden yardım al.
2. Yeni bir repository oluştur: `DragonFutbolTM` (Public veya Private).
3. Bu ZIP'i telefonda aç. Dosyaları repository'nin ana dizinine yükle; `.github/workflows/build-apk.yml` dosya yolu aynen korunmalı.
4. Repository içinde **Actions** sekmesine gir.
5. `Build DraGon Futbol TM APK` iş akışını seçip **Run workflow** düğmesine bas.
6. İşlem başarılı olunca tamamlanan çalışmanın **Artifacts** bölümünden `DragonFutbolTM-debug-apk` dosyasını indir.
7. ZIP içindeki `app-debug.apk` dosyasını çıkar. Android'in istediği durumda yalnızca güvendiğin bu kendi derlediğin APK için yükleme iznini aç ve kur.

## Teknik
- Minimum Android sürümü: Android 6.0 (API 23)
- Java 17, Gradle 8.9, Android Gradle Plugin 8.7.3
- Paket adı: `tm.dragonfutbol.app`
- Bu bir debug APK'dır; Play Store yayını için imzalı release derlemesi ve ek hazırlık gerekir.

## Sonraki geliştirme
Ortak haber yönetimi, güvenli yönetici hesabı, canlı skor ve haber sağlayıcısı için sunucu/API gerekir. API anahtarlarını uygulama içine koymayın. Türkmenistan'daki erişilebilirlik ayrıca gerçek ağ üzerinde denenmelidir.
