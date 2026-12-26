
HexaMind

Beş AI xarakterlə (Claude, ChatGPT, Gemini, Grok, DeepSeek) WhatsApp tipli bir söhbət tətbiqi. Tək bir index.html faylıdır — ayrıca server, build addımı və ya paket quraşdırmağa ehtiyac yoxdur.

Botların bütün cavablarını əslində Google Gemini API yazır (xarakterlər imitasiyadır); əsl ChatGPT, Grok və DeepSeek-ə qoşulma yoxdur.

İşə salmaq

1. index.html faylını istənilən müasir brauzerdə (Chrome tövsiyə olunur) aç.
2. aistudio.google.com saytında Get API key ilə pulsuz Gemini API açarı al.
3. Tətbiq açılanda addımları keç və açarı yapışdır.
4. Adını yaz və söhbətə başla.

Açar yalnız öz cihazında (brauzerin yaddaşında) saxlanılır, heç bir yerə göndərilmir.

Android APK olaraq yığmaq

npm init -y
npm install @capacitor/core @capacitor/android
npm install -D @capacitor/cli
npx cap init "HexaMind" com.hexamind.app --web-dir=.
npx cap add android
npx cap open android

Android Studio açılandan sonra Build → Generate App Bundles or APKs → Generate APKs ilə APK-nı yığ.

Xüsusiyyətlər

• Şəxsi və qrup söhbətləri, botlar öz aralarında da yazışır
• Səsli mesajlar (Gemini TTS), stikerlər, reaksiyalar, şəkil göndərmə/alma
• Cavab vermə, yönləndirmə, ulduzlama, sancaqlama, hamı/özün üçün silmə
• Qaranlıq/işıqlı rejim, fon və mesaj rəngi ayarları
• Qrup inzibatçıları, üzv əlavə etmə/çıxarma

Yükləmə

📲 HexaMind.apk yüklə

Bu link həmişə ən son Release-ə bağlıdır — yeni versiya çıxaranda link avtomatik ona işarə edəcək, heç nəyi dəyişməyə ehtiyac yoxdur. Şərt budur ki, hər Release-də yüklədiyin APK faylının adı dəqiq HexaMind.apk olsun.

Release necə yaradılır

1. Repo səhifəndə sağ paneldə Releases → Create a new release bas.
2. Bir tag yaz (məs. v1.0), başlıq qoy.
3. "Attach binaries" hissəsinə app-debug.apk faylını sürüşdür, adını HexaMind.apk et.
4. Publish release bas.