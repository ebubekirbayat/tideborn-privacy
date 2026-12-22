# TIDEBORN 1.0.0 – Yayın kontrol listesi

## Hazır olanlar (bilgisayarda doğrulandı)

| Konu | Durum |
|---|---|
| Play Store dosyası | `build/tideborn-1.0.0.aab` (~125 MB, sınır 200 MB), sürüm kodu 22, sürüm adı 1.0.0 |
| Testçiler için APK | `build/tideborn-1.0.0.apk` (64 bit), `build/tideborn-1.0.0-32bit.apk` (eski telefonlar) |
| İmza | Sürüm anahtarı `~/gamedev-tools/keys` (CN=TIDEBORN, 2054'e kadar geçerli). **Bu klasörü ve şifresini yedekle**: kaybolursa güncelleme yüklenemez |
| Android sürümü | En az Android 7.0 (SDK 24), hedef SDK 36 |
| İzinler | Hiçbiri (internet, konum, depolama yok) |
| Yedekleme | Kapalı: kayıt cihazdan çıkmaz |
| Test araçları | Yalnızca test sürümünde var; mağaza sürümünde test paneli yok |
| Diller | Türkçe, İngilizce |
| Metinler | `magaza-metinleri.md` (ad, kısa ve tam açıklama, iki dil) |
| Gizlilik politikası | `gizlilik-politikasi.md` ve web'e konacak hâli `gizlilik-politikasi.html` (iki dil). Geliştirici: Ebubekir Bayat, iletişim: ebubekirbayatt@gmail.com |
| Görseller | `gorseller/icon_512.png`, `gorseller/feature_1024x500.png`, `gorseller/tr/` ve `gorseller/en/` içinde 8'er telefon ekranı |
| Lisanslar | Yazı tipi Barlow (SIL OFL, `assets/fonts/Barlow-OFL.txt`); diğer görsel ve sesler projede üretildi |

## Senin yapacakların (Google Play Console)

1. Geliştirici hesabı (tek seferlik ücretli) ve kimlik doğrulaması.
2. **Uygulama oluştur:** ad "TIDEBORN: Beyond the Horizon", varsayılan dil İngilizce (veya Türkçe), Oyun, Ücretsiz.
3. **Gizlilik politikası:** `gizlilik-politikasi.html` dosyasını herkese açık bir adrese koy (örneğin GitHub Pages ya da Google Sites) ve adresi Play Console'a gir.
   - **Geliştirici adı:** Ebubekir Bayat · **İletişim e-postası:** ebubekirbayatt@gmail.com (Play Console bu adresi mağaza sayfasında herkese gösterir).
4. **Uygulama erişimi:** "Tüm işlevler özel erişim olmadan kullanılabilir".
5. **Reklamlar:** "Uygulamamda reklam yok".
6. **Yaş derecelendirmesi (IARC) yanıtları:**
   - Kategori: Oyun
   - Şiddet: Evet, *fantastik / çizgi film tarzı*. Gemiler topla birbirine ateş eder ve batar. Kan, insan yaralanması ve gerçekçi şiddet yok.
   - Korku, cinsellik, küfür, uyuşturucu, alkol, tütün: Hayır
   - Kumar / şans oyunu, gerçek parayla alışveriş: Hayır
   - Kullanıcılar arası iletişim, konum paylaşımı: Hayır
   - Beklenen sonuç: PEGI 7 / ESRB Everyone 10+ civarı
7. **Hedef kitle:** 13 yaş ve üzeri (13 altını seçmek "Aileler" politikasının ek şartlarını getirir).
8. **Veri güvenliği formu:**
   - Uygulama kullanıcı verisi topluyor ya da paylaşıyor mu? **Hayır.**
   - Veriler aktarım sırasında şifreleniyor mu? Veri aktarılmıyor.
   - Kullanıcı verilerin silinmesini isteyebilir mi? Veri toplanmıyor; oyunu silmek cihazdaki her şeyi siler.
9. **Hükümet uygulaması / finans / sağlık:** Hayır.
10. **Mağaza girişi:** `magaza-metinleri.md` metinleri, `gorseller/` dosyaları. Telefon ekranları için en az 2, en çok 8 resim.
11. **Sürüm:** Önce **Dahili test** kanalına `tideborn-1.0.0.aab` yükle. Play App Signing'i kabul et. Kendi telefonunda Play'den kurup bir tur oyna.
    Sonra **Kapalı test**: yeni kişisel hesaplarda üretim için en az 12 testçi ve 14 gün şartı olabilir. Ardından **Üretim**.

## App Store (iPhone)

Godot'tan iOS sürümü yalnızca **macOS ve Xcode** ile derlenebilir ve Apple Developer üyeliği (yıllık ücretli) gerekir.
Bu bilgisayar Windows olduğu için iOS paketi burada üretilemez. Oyunun kodu ve içeriği iOS'a uygun: dokunmatik denetim,
dikey ekran, gl_compatibility görüntüleyici. Bir Mac'e erişimin olunca ekleyebiliriz.

## Bilinen sınırlar

- Telefon ve tabletlerde fizik saniyede 30 adım çalışır (`project.godot`, `physics_ticks_per_second.mobile`); ara kare
  yumuşatması görüntüyü 60 FPS akıcı tutar. Lenovo tablette Krallar Yolu'nda 90 saniye boyunca FPS 60'ın altına inmedi
  (60 adımda 17 FPS'e düşen takılmalar vardı). Daha zayıf telefonlarda ölçülmedi.
- Testlerden biri ("bir yerde çok fazla gemi", `tests/test_sealife.gd`) nadiren 9 yerine 10 gemi görüp başarısız olabiliyor; rastgele bir sınır, oynanışı etkilemiyor.
- Bulut kaydı yok: telefon değişince ilerleme taşınmaz.
