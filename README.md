# iKey AI v2.0 — Açık Kaynak iOS Hissiyatlı Yapay Zeka Android Klavyesi

**iKey AI**, iOS klavyesinin tuş geometrisini, büyüme balonunu (pop-up), uzun basma aksan menüsünü ve Taptic titreşim hissiyatını Android'e getiren; **Gemini**, **Groq (LLM + Whisper Sesle Yazma/Çeviri)** ve **Çevrimdışı (ML Kit)** motorlarını tek çubukta birleştiren açık kaynaklı (MIT) Android klavyesidir.

## v2.0 Özellikleri

### iOS Klavye & Kişiselleştirme
- **iOS Türkçe Q & English QWERTY**: Doğru Türkçe büyük harf (`i → İ`, `ı → I`), `123`/`#+=` sembol sayfaları, uzun basma aksan şeridi.
- **Taptic Titreşim Kontrolü**: Klavye üst çubuğundan tek dokunuşla aç/kapa (`📳`/`🔕`) + Ayarlardan **Hafif / Orta / Güçlü** şiddet seçimi.
- **Temalar & Boyut**: **Material You (Android 12+ Dinamik Renk)**, Sistem, iOS Açık, iOS Koyu ve **Kompakt / Normal / Büyük** klavye yüksekliği.
- **Tek El Modu (`✋`)**: Sol/Sağ yaslama ve tek dokunuşla tam genişliğe dönüş.
- **Boşluk Tuşu Trackpad** & **Metin Düzenleme Paneli (`✂️`)**: Ok tuşları, `Seç` modu, `Tümü`, `Kes`, `Kopyala`, `Yapıştır`.
- **iOS Emoji Seçici (`😀`)**: Son kullanılanlar + kategorili emoji ızgarası.
- **Pano Yöneticisi (`📋`)**: Kopyalama geçmişi, sabitlenen öğeler (`📌`), tek dokunuşla yapıştırma.
- **Kelime Öneri Şeridi & Hızlı Metin Kısayolları (Snippets)**: Kişisel sözlük öğrenme + `@@`, `slm`, `iban` gibi kısayolları boşlukta otomatik açma.
- **Gizlilik Koruması (`🔒`)**: Şifre alanlarında AI çubuğu, pano kaydı ve kelime öğrenme otomatik olarak devre dışı kalır.

### Yapay Zeka Araçları
- **3 Motor Arasında Anlık Geçiş**: `✦ Gemini` (Ücretsiz API) • `⚡ Groq` (Ücretsiz Hızlı API + 404 otomatik model keşfi) • `✈ Çevrimdışı` (Google ML Kit TR↔EN + yerel yazım düzeltme).
- **🎤 Groq Whisper Sesle Yazma & Sesli Çeviri**: Konuşarak doğrudan yazın (**✓ Yaz**) veya Türkçe konuşup anında İngilizce yazdırın (**🌐 EN Çevir**).
- **🌐 Çevir**, **✓ Düzelt**, **🎭 Ton** (`Resmi`, `Samimi`, `Profesyonel`, `Kısa & Öz`, `Akıcı EN/TR`), **✨ Özel AI** (kayıtlı şablonlarla) ve **↩ Geri Al**.
- **Canlı Model Seçici**: Ayarlardan Gemini/Groq modellerini açılır menüden seçin veya Groq hesabınızdaki güncel modelleri tek dokunuşla yenileyin.

## Kurulum (APK)
1. [Releases](../../releases/latest) sayfasından `iKeyAI-v2.0.0.apk` dosyasını indirip kurun.
2. **iKey AI** uygulamasını açın → **1. Etkinleştir** → **2. Varsayılan Seç** → (İsteğe bağlı) **Mikrofon İzni Ver**.
3. Ücretsiz [Google AI Studio](https://aistudio.google.com/apikey) veya [Groq Console](https://console.groq.com/keys) API anahtarınızı ekleyin ya da çevrimdışı TR↔EN paketini indirin.

## Kaynaktan Derleme
```bash
./gradlew testDebugUnitTest assembleDebug
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

## Lisans
Bu proje [MIT Lisansı](LICENSE) ile açık kaynak olarak lisanslanmıştır.
