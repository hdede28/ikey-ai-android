# iKey AI v2.3 — Açık Kaynak iOS Hissiyatlı Yapay Zeka Android Klavyesi

**iKey AI**, iOS klavyesinin tuş geometrisini, büyüme balonunu (pop-up), uzun basma aksan menüsünü ve Taptic titreşim hissiyatını Android'e getiren; **Gemini**, **Groq (LLM + Whisper Sesle Yazma/Çeviri)** ve **Çevrimdışı (ML Kit)** motorlarını tek çubukta birleştiren açık kaynaklı (MIT) Android klavyesidir.

## v2.3 Yenilikleri & Özellikler

### iOS Klavye & Kişiselleştirme
- **Akıllı 3 Katmanlı Kelime Öneri & Tahmin Motoru**:
  - **8.000 Türkçe + 5.000 İngilizce** frekans sıralı yerel sözlük (anlık 0 ms öneri)
  - **Fuzzy Yazım Düzeltme**: Harf yer değişimi veya eksik harfte bile düzeltme (`güzle → ✓ güzel`, `mrhaba → ✓ merhaba`) + kişisel ikili kelime (bigram) öğrenme
  - **✦ Bağlama Göre AI Tahmini**: 3+ harf veya cümle bağlamına göre Groq/Gemini üzerinden o cümleye en uygun 3 kelime tamamlama veya sonraki kelime önerisi
- **Kaydırarak Yazma (QuickPath / Swipe)**: iOS mavi akıcı kaydırma izi, 13.000 kelimelik sözlükle Türkçe/İngilizce çözümleyici, üst şeritte anlık alternatif değişimi ve tek Backspace ile kelime geri silme.
- **Sabit Üst Kelime Öneri & Yazım Düzeltme Şeridi**: iOS gibi sabit duran, anlık yazım düzeltme (`herkez → ✓ herkes`), Türkçe karakter eşleştirme (`gorus → görüşürüz`), sonraki kelime tahmini ve tek dokunuşla kapat/aç (`✕` / `💡`).
- **iOS Türkçe Q & English QWERTY**: Doğru Türkçe büyük harf (`i → İ`, `ı → I`), `123`/`#+=` sembol sayfaları, uzun basma aksan şeridi.
- **🖼️ Çıkartma (Sticker) Sistemi & Online Galeri**: 12 hazır çıkartma + galeriden/yazıdan özel çıkartma + **Online Çıkartma Galerisinde Arama** (anahtarsız şeffaf PNG galerisi + isteğe bağlı GIPHY Stickers). WhatsApp, Telegram, Instagram destekli.
- **💻 KDE Connect Bilgisayara Gönder**: Yazdığınız metni (üst çubuktan) veya **📋 Pano Geçmişi** içindeki herhangi bir kaydı tek dokunuşla KDE Connect üzerinden bilgisayarınıza gönderin (uzun basma: sessiz pano eşzamanlama).
- **🔄 GitHub Otomatik Güncelleme**: Yeni bir GitHub sürümü yayınlandığında uygulama otomatik algılar, APK'yı indirir ve tek dokunuşla kurulumu başlatır.
- **Taptic Titreşim Kontrolü**: Klavyeden tek dokunuşla aç/kapa (`📳`/`🔕`) + Ayarlardan **Hafif / Orta / Güçlü** şiddet.
- **Temalar & Boyut**: **Material You (Android 12+ Dinamik Renk)**, Sistem, iOS Açık, iOS Koyu ve **Kompakt / Normal / Büyük** klavye yüksekliği.
- **Tek El Modu (`✋`)**, **Boşluk Tuşu Trackpad**, **Metin Düzenleme Paneli (`✂️`)**, **iOS Emoji Seçici (`😀`)**, **Pano Yöneticisi (`📋`)**, **Hızlı Metin Kısayolları (Snippets)**, **Gizlilik Koruması (`🔒`)** ve **`⚙️ Ayarlar`** kısayolu.

### Yapay Zeka Araçları
- **3 Motor Arasında Anlık Geçiş**: `✦ Gemini` (Ücretsiz API) • `⚡ Groq` (Ücretsiz Hızlı API + 404 otomatik model keşfi) • `✈ Çevrimdışı` (Google ML Kit TR↔EN + yerel yazım düzeltme).
- **🎤 Groq Whisper Sesle Yazma & Sesli Çeviri**: Konuşarak doğrudan yazın (**✓ Yaz**) veya Türkçe konuşup anında İngilizce yazdırın (**🌐 EN Çevir**).
- **🌐 Çevir**, **✓ Düzelt**, **🎭 Ton** (`Resmi`, `Samimi`, `Profesyonel`, `Kısa & Öz`, `Akıcı EN/TR`), **✨ Özel AI** (kayıtlı şablonlarla) ve **↩ Geri Al**.

## Kurulum (APK)
1. [Releases](../../releases/latest) sayfasından `iKeyAI-v2.3.0.apk` dosyasını indirip kurun.
2. Sonraki sürümler uygulama içindeki **GitHub Güncelleme** kartından otomatik olarak bildirilip tek dokunuşla güncellenebilir.

## Kaynaktan Derleme
```bash
./gradlew testDebugUnitTest assembleDebug
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

## Lisans
Bu proje [MIT Lisansı](LICENSE) ile açık kaynak olarak lisanslanmıştır.
