# PlugMind for Windows

PlugMind brings project chat, image, video and audio tools into one desktop workspace.

[Command guide](#chat-commands) · [Türkçe kullanım rehberi](#türkçe-kullanım-rehberi) · [Updates](#updates)

## Get started

1. [Download PlugMind.zip for Windows](https://github.com/ByErdem/PlugMind-Release/releases/latest/download/PlugMind.zip). This link always points to the latest stable release.
2. Right-click **PlugMind.zip**, choose **Extract All**, and select a folder you can write to. Open the extracted folder and run **PlugMind.exe** on 64-bit Windows.
3. Sign in with your email and password or choose **Continue with Google**. To register, choose **Create account** to open the [PlugMind registration page](https://plugmindapp.web.app/giris?mode=kayit&source=desktop). Verify your email, then return to the app. If you forgot your password, choose **Forgot password?** and request a reset on the website.
4. Choose **Models** to explore providers. Select a model and enter its API key if required. PlugMind sign-in does not include provider credits.

## Your first task

Open **Chat** and choose **Add Project** to work with a folder, or use **No project** for a standalone conversation. Select **New task**, choose a model and enter a request. Use **+** to attach a reference. Review project permissions before letting a model run commands or edit files.

Use **Image**, **Video** or **Audio** to select a model, add a prompt and adjust the available settings. Check the provider's pricing before generating. Your prompt and any references may be sent to that provider.

## Chat commands

![PlugMind command guide showing design, images, video, audio, Windows and project tools](assets/chat-commands.svg)

### How to start

1. Open **Chat** and create a task. For code questions, select the project folder first. For a standalone brief, **No project** is enough.
2. Type `$` at the start of an empty message. The suggestions include `$design`, `$imagegen`, `$ImageDesign`, `$CreateAudio`, `$plugmind-docs` and `$split`. Select a suggestion to open its options. You can also type commands such as `$videoagent`, `$music`, `$compose`, `$desktop` and `$map` directly. Use the spelling shown here and leave a space before your instructions.
3. Attach any reference with **+**. Specify the deliverable, audience, format, required text and anything to avoid. Review the selected model and permissions before sending.
4. Check the result in the same task. For a revision, name the file or scene and say what must stay unchanged. Keep the original if you need to compare versions. A new submission can use another request.

### Design and images

| Command | When to use it | What to do |
| --- | --- | --- |
| `$design` | Plan or revise a screen | Select the design options, describe the layout and mark any exact interface copy with quotes. For an edit, select the existing design and name the specific change. |
| `$imagegen` | Generate standalone images | Choose an image model and the number of outputs. Add the subject, composition, lighting and aspect ratio. |
| `$ImageDesign` | Start a screen design from generated artwork | Choose the image count and describe how the artwork should fit the interface. Check both generation and design settings. |
| `$split` | Extract separate PNG pieces locally | Attach a source image or select a recent image, then confirm the output folder if prompted. Clearly separated elements work best. A flattened picture cannot reveal hidden parts of an object. |

```text
$design Create a desktop dashboard for a greenhouse. Show moisture, light and temperature above a weekly chart. Use “Water now” for the primary action.
```

```text
$imagegen [2] A small glass greenhouse at sunrise, soft mist, wide shot, 16:9. Leave the left third empty for a headline. No text.
```

```text
$ImageDesign [1] Create a garden app welcome screen with a watercolor greenhouse on the right and a readable sign-in form on the left.
```

```text
$split Extract the separate icons from the attached sheet as individual transparent PNG files.
```

The number in brackets is an output count. The image count field accepts 1–100. Start with one while testing. Each output may use provider quota, and providers can impose lower limits. The format and available settings depend on the selected model.

### Video Agent

Use `$videoagent` for a sequence that needs direction, timing and an ending. For a single provider-generated clip, the **Video** tab lets you pick the model directly. Check the available image, voice and video settings before requesting external media.

```text
$videoagent Make a 15-second vertical 9:16 launch video for a greenhouse sensor.
0–4 s: macro shot of dew. Show “Every drop counts”.
4–11 s: reveal the sensor and a simple moisture chart.
11–15 s: hold the product name “Sprout” in the center.
Use a gentle piano theme, soft transition sounds and no narration.
```

For narration, include the language, tone and exact lines. For a revision, identify the original clip and time range, for example “Keep the first 11 seconds and music. Replace only the closing title with ‘Sprout Mini’.” Inspect the exported file for timing, readable captions and audio balance. A requested effect or voice may require a compatible provider.

### Speech and music

- **Read a script aloud** with `$CreateAudio`. Select it from the menu, pick the provider and voice or model, and enter only the words to be spoken after the inserted model label. Try a short sentence first to check pronunciation. Example script: “Good morning. Your greenhouse is ready for watering.”
- **Write instrumental music locally** with `$music`. Give a duration, tempo, instruments and mood. Include “without AI” for local composition. This avoids a separate music generation service. PlugMind sign-in and request rules still apply.
- **Ask a chat model to write the score** with `$compose`. Configure a chat model first. The model can supply note and arrangement instructions for local playback. This can send your brief to the chat provider. Instrument sounds are rendered, and the available timbres and playing techniques vary.

```text
$music 30 seconds of calm instrumental music without AI, 78 BPM, soft piano and warm strings, no drums, quiet ending.
```

```text
$compose Write a 24-second cinematic theme in D minor. Introduce a four-note piano motif, answer with electric guitar and resolve softly.
```

### Windows tasks and files

Use `$desktop` or `$masaüstü` followed by the application, source file, action and destination. Some operations require an interactive Windows session, installed software or additional permission. Start with a read-only action. Check the target before allowing edits. Never put passwords or keys in a prompt.

```text
$desktop Open the most recent PNG from this task in Paint. Leave the original file unchanged.
```

For a local image link, select **Open** to inspect it in PlugMind or **Show in folder** to locate it in Explorer. If a file is missing, check the task, project folder and full filename. A chat message about an intended edit is not proof that the file changed.

### Project map and help

Select a project and type `$map` for the available queries. Use paths relative to the project root. Replace the sample symbols and paths below with names from your code.

| Example | What to look for |
| --- | --- |
| `$map view` | Interactive project map |
| `$map symbol loadSettings` | Matching symbol definitions |
| `$map callers loadSettings` | Functions that invoke the symbol |
| `$map calls loadSettings` | Functions invoked by the symbol |
| `$map refs loadSettings` | References to the symbol |
| `$map file src/settings.ts` | File overview |
| `$map deps src/settings.ts` | File dependencies |
| `$map impact src/settings.ts` | Potentially affected code |
| `$map tests src/settings.ts` | Related tests to review |

Map coverage depends on the indexed project. Confirm important findings in source and run the relevant tests. Use `$plugmind-docs` for a documentation question with a compatible agent. Include your version and the exact label you see.

```text
$plugmind-docs How do I change the chat model order and find the output of an earlier task?
```

### Models and troubleshooting

- **Working** means a recent request succeeded. **Failed** records a failed check. **Access / quota** indicates a key, permission, billing or rate limit issue. **Unverified** includes timeouts and results older than seven days. Results can differ across accounts and devices. A fresh installation may have no recorded results.
- **Free** describes the provider offering. It does not guarantee remaining daily quota or a positive PlugMind balance. Check both before generating a batch.
- In the chat model picker, add models with **+** and use the arrows to set the fallback order. If a request stops after editing files, inspect the current state before retrying.
- If a tool is unavailable, verify the active task, model capability, key and permissions. When reporting a problem, include the app version, command, provider and error message. Remove private paths and account details.

## Free requests

The free allowance is set when you register. Open your account menu to see how many requests you have left. Chat, project tasks, design, local splitting, images, video and audio share one balance. Each submission temporarily reserves one request. A successful result uses that request. Provider errors release it. If the app loses contact with the server, an unresolved reservation expires after two hours. Automatic continuations within the same task do not use another request.

Once the balance reaches zero, you can still review saved work, browse models and open account settings. New requests require an active membership. Active annual members and administrators have unlimited PlugMind requests. Separate model provider charges and limits still apply.

## Updates

If you use version 1.4.3 or earlier, download the latest ZIP manually and extract it after closing PlugMind. Those versions cannot install ZIP updates.

Starting with version 1.4.4, PlugMind checks GitHub Releases after sign-in and once an hour while running. When **Update available** appears, select **View release notes** to see the details. Choose **Later** to keep working and reopen the notice from the top bar. Save your work and finish running tasks before choosing **Update and restart**. PlugMind verifies the download and restarts. Sign in again if prompted. Version 1.4.5 can remember your session on this Windows account until sign-out or session expiry.

If updating fails, check your connection and folder permissions. You can also close PlugMind and extract the latest ZIP to replace the executable.

## Sign out

Open the account menu and select **Sign out**. PlugMind returns to the sign-in screen. Signing out does not delete local projects or clear your browser session. Use separate Windows accounts on shared computers.

## Türkçe kullanım rehberi

**İlk adım** — [Güncel Windows paketini indirin](https://github.com/ByErdem/PlugMind-Release/releases/latest/download/PlugMind.zip). ZIP dosyasının tamamını yazma izniniz olan bir klasöre çıkarın ve PlugMind.exe’yi çalıştırın. Google veya e-posta ile giriş yapın. **Modeller** bölümünde kullanmak istediğiniz sağlayıcıyı seçip gerekiyorsa API anahtarını tanımlayın.

**Komut seçimi** — Sohbet sekmesinde yeni görev açın. Mesajın başına `$` yazınca önerilen araçlardan birini seçebilirsiniz. Listede görünmeyen komutları da aşağıdaki gibi doğrudan yazabilirsiniz. Her örneği ayrı mesaj olarak gönderin. Referans gerekiyorsa göndermeden önce **+** ile ekleyin.

| İhtiyacınız | Örnek ve kullanım |
| --- | --- |
| Arayüz tasarımı | `$design Bir sera takip paneli tasarla. Üstte üç ölçüm kartı, altta haftalık nem grafiği olsun.` Tasarım seçeneklerini kontrol edin. Revizyonda mevcut ekranı seçip korunacak alanları belirtin. |
| Görsel üretimi | `$imagegen [2] Gün doğumunda cam sera, geniş açı, solda başlık için boşluk, yazısız.` Köşeli parantezdeki sayı görsel adedidir. Önce tek görselle deneyin. |
| Görselden ekran tasarımı | `$ImageDesign [1] Sağında suluboya sera illüstrasyonu, solunda giriş formu olan bir ekran hazırla.` Hem görsel üretimi hem tasarım ayarlarını kontrol edin. |
| PNG parçaları | `$split Ekteki simgeleri ayrı ayrı şeffaf PNG olarak çıkar.` Kaynak görseli ekleyin. Birbirine değmeyen öğeler daha iyi ayrılır. |
| Seslendirme | `$CreateAudio` önerisini seçin. Model etiketinden sonra yalnızca okunacak metni yazın. Örneğin “Seranızın bugünkü nem oranı yüzde altmış.” Önce kısa bir cümleyle telaffuzu dinleyin. |
| Yerel müzik | `$music Model kullanmadan 25 saniye, 80 BPM, sakin piyano ve hafif yaylılar, yumuşak kapanış.` Ayrı bir müzik servisi gerekmez. |
| Nota ve düzenleme | `$compose Re minörde dört notalık bir piyano teması yaz. İkinci bölümde elektrogitar eşlik etsin.` Nota planı için sohbet modeli kullanılabilir. Ses yerel olarak oluşturulur. |
| Video | `$videoagent 15 saniyelik dikey bir ürün tanıtımı hazırla. İlk 4 saniyede ürünü göster, sonra faydasını anlat, son 3 saniyede logoyu tut.` Seslendirme istiyorsanız dil, ton ve okunacak metni belirtin. |
| Windows uygulamaları | `$masaüstü Bu görevdeki son PNG dosyasını Paint’te aç. Özgün dosyayı değiştirme.` Aynı araç için `$desktop` da kullanılabilir. Uygulama, dosya ve yapılacak işlemi açıkça yazın. |
| Proje haritası | Önce proje klasörünü seçin. `$map view` ile haritayı açın. `$map callers loadSettings` ile bu fonksiyonu çağıranları araştırın. Kendi projenizdeki fonksiyon adını kullanın. |
| Yardım | `$plugmind-docs Sohbet modeli geçiş sırasını nasıl değiştiririm?` Kullandığınız sürümü ve gördüğünüz hata mesajını ekleyin. |

### Örnek çalışma akışı

1. **Görsel hazırlayın.** Ürünün fotoğrafını ekleyin. `$imagegen` ile alternatif bir arka plan isteyin. Beğendiğiniz dosyanın adını not edin.
2. **Videoyu tarif edin.** Aynı görevde `$videoagent` ile seçtiğiniz dosyayı belirtin. Süreyi, ekran oranını, sahne sırasını ve ekranda yazacak metni verin.
3. **Sonucu kontrol edin.** Videoyu açıp yazıları, sahne geçişlerini ve müziğin konuşmayı bastırıp bastırmadığını inceleyin. Değişiklik için “İlk 10 saniyeyi koru, yalnızca kapanıştaki başlığı değiştir” gibi sınırları net bir istek gönderin.
4. **Dosyayı bulun.** Görselin altındaki bağlantıdan önizlemeyi açın. **Klasörde göster** ile dosyaya Windows Gezgini’nde ulaşın.

### Model, kredi ve güncelleme

**Çalışıyor** yakın zamanda başarılı sonuç alınan modelleri gösterir. **Çalışmıyor** başarısız kontrolleri, **Erişim / kota** anahtar ve limit sorunlarını, **Doğrulanmadı** sonuç alınamayan veya yedi günden eski kontrolleri kapsar. Yeni kurulumda sonuçlar boş olabilir. Sohbet modelinin yanındaki **+** ile geçiş sırasına ekleyin ve oklarla önceliği değiştirin.

Sağlayıcının ücretsiz kotası ve PlugMind istek bakiyesi ayrıdır. Birden fazla çıktı sağlayıcı kotasını daha hızlı tüketebilir. Anahtarınızı sohbete yazmayın. Harici sağlayıcıya gönderilecek metin ve eklerde kişisel bilgileri kontrol edin.

**Güncelleme** — v1.4.4 ve sonrasında uygulama girişten sonra ve saatte bir GitHub’ı kontrol eder. Bildirimi açın, çalışmalarınızı kaydedin ve güncelleyip yeniden başlatma seçeneğini kullanın. v1.4.3 ve öncesinde uygulamayı kapatıp yeni ZIP’i elle çıkarın. Paylaşılan bilgisayarda işiniz bittiğinde hesap menüsünden çıkış yapın.

