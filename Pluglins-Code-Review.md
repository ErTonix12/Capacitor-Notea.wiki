# Pluglins Code Review

## Camera Plugin
This is one of the native plugins of *Capacitor* that I implemented in Notea, this plugins allows the user to use the 
camera of their device to take a photo to set ther profile pictures if they have loged with Email and not with Google.

~~~typescript
import { Camera, CameraResultType, CameraSource, ImageOptions, Photo } from '@capacitor/camera';



  /**
   * Método que obtiene una foto en base64 y la guarda 
   * en el localStorage, creando un nuevo item o 
   * sobreescribiendo el que había, guarda la imagen por 
   * el correo del usuario.
   */
  public async hazFoto() {
    let options: ImageOptions = {
      resultType: CameraResultType.DataUrl,  
      allowEditing: false,
      quality: 90,
      source: CameraSource.Camera,
      saveToGallery: true
    }
    
    let result: Photo = await Camera.getPhoto(options);
    this.image = result.dataUrl;
    this.ns.image = this.image;
    this.storage.setItem(this.user.email + "-userPic", this.image);
  }
  ~~~

## SpeechRecognition Plugin

**Installation**

To use npm

```bash
npm install @capacitor-community/speech-recognition
```

To use yarn

```bash
yarn add @capacitor-community/speech-recognition
```

Sync native files

```bash
npx cap sync
```

iOS Platform: No further action required.

Android Platform: Register the plugin in your main activity:

```java
import com.getcapacitor.community.speechrecognition.SpeechRecognition;

public class MainActivity extends BridgeActivity {

  @Override
  public void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);

    // Initializes the Bridge
    this.init(
        savedInstanceState,
        new ArrayList<Class<? extends Plugin>>() {

          {
            // Additional plugins you've installed go here
            // Ex: add(TotallyAwesomePlugin.class);
            add(SpeechRecognition.class);
          }
        }
      );
  }
}
```

**Configuration**

No configuration required for this plugin

**Supported methods**

| Name                  | Android | iOS  | Web  |
| :-------------------- | :------ | :--- | :--- |
| available             | ✅       | ✅    | ❌    |
| start                 | ✅       | ✅    | ❌    |
| stop                  | ✅       | ✅    | ❌    |
| getSupportedLanguages | ✅       | ✅    | ❌    |
| hasPermission         | ✅       | ✅    | ❌    |
| requestPermission     | ✅       | ✅    | ❌    |

**Usage**

```typescript
import { SpeechRecognition } from "@capacitor-community/speech-recognition";

/**
 * This method will check if speech recognition feature is available on the device.
 * @param none
 * @returns available - boolean true/false for availability
 */
SpeechRecognition.available();

/**
 * This method will start to listen for utterance.
 * @param language - language key returned from getSupportedLanguages()
 *        maxResults - maximum number of results to return (5 is max)
 *        prompt - prompt message to display on popup (Android only)
 *        partialResults - return partial results if found
 *        popup - display popup window when listening for utterance (Android only)
 * @returns void
 */
SpeechRecognition.start({
  language: "en-US",
  maxResults: 2,
  prompt: "Say something",
  partialResults: true,
  popup: true,
});

/**
 * This method will stop listening for utterance
 * @param none
 * @returns void
 */
SpeechRecognition.stop();

/**
 * This method will return list of languages supported by the speech recognizer.
 * @param none
 * @returns languages - array string of languages
 */
SpeechRecognition.getSupportedLanguages();

/**
 * This method will check for audio permissions.
 * @param none
 * @returns permission - boolean true/false if permissions are granted
 */
SpeechRecognition.hasPermission();

/**
 * This method will prompt the user for audio permission.
 * @param none
 * @returns void
 */
SpeechRecognition.requestPermission();
```
## Text to Speech Plugin
**Installation**

```
npm install @capacitor-community/text-to-speech
npx cap sync
```

**Android**

According to the [Android documentation](https://developer.android.com/reference/android/speech/tts/TextToSpeech), apps targeting *Android 11* should declare [TextToSpeech.Engine.INTENT_ACTION_TTS_SERVICE](https://developer.android.com/reference/android/speech/tts/TextToSpeech.Engine#INTENT_ACTION_TTS_SERVICE) in the queries elements of their manifest:

```xml
<queries>
  <intent>
    <action android:name="android.intent.action.TTS_SERVICE" />
  </intent>
</queries>
```

[Here](https://github.com/robingenz/capacitor-plugin-demo/commit/b7dc6c6d6652be9356d354df1faeb6a40e442797) you can find an example commit.

**Configuration**

No configuration required for this plugin.

**Demo**

A working example can be found here: [robingenz/capacitor-plugin-demo](https://github.com/robingenz/capacitor-plugin-demo)

**Usage**

```typescript
import { TextToSpeech } from '@capacitor-community/text-to-speech';

const speak = async () => {
  await TextToSpeech.speak({
    text: 'This is a sample text.',
    lang: 'en_US',
    rate: 1.0,
    pitch: 1.0,
    volume: 1.0,
    category: 'ambient',
  });
};

const stop = async () => {
  await TextToSpeech.stop();
};

const getSupportedLanguages = async () => {
  const languages = await TextToSpeech.getSupportedLanguages();
};

const getSupportedVoices = async () => {
  const voices = await TextToSpeech.getSupportedVoices();
};

const isLanguageSupported = async (lang: string) => {
  const isSupported = await TextToSpeech.isLanguageSupported({ lang });
};
```

**API**

<docgen-index>

- [Pluglins Code Review](#pluglins-code-review)
  - [Camera Plugin](#camera-plugin)
  - [SpeechRecognition Plugin](#speechrecognition-plugin)
  - [Text to Speech Plugin](#text-to-speech-plugin)

</docgen-index>

<docgen-api>
<!--Update the source file JSDoc comments and rerun docgen to update the docs below-->

**speak(...)**

```typescript
speak(options: TTSOptions) => Promise<void>
```

Starts the TTS engine and plays the desired text.

| Param         | Type                                              |
| ------------- | ------------------------------------------------- |
| **`options`** | <code><a href="#ttsoptions">TTSOptions</a></code> |

---

**stop()**

```typescript
stop() => Promise<void>
```

Stops the TTS engine.

---

**getSupportedLanguages()**

```typescript
getSupportedLanguages() => Promise<{ languages: string[]; }>
```

Returns a list of supported BCP 47 language tags.

**Returns:** <code>Promise&lt;{ languages: string[]; }&gt;</code>

---

**getSupportedVoices()**

```typescript
getSupportedVoices() => Promise<{ voices: SpeechSynthesisVoice[]; }>
```

Returns a list of supported voices.

**Returns:** <code>Promise&lt;{ voices: SpeechSynthesisVoice[]; }&gt;</code>

---

**isLanguageSupported(...)**

```typescript
isLanguageSupported(options: { lang: string; }) => Promise<{ supported: boolean; }>
```

Checks if a specific BCP 47 language tag is supported.

| Param         | Type                           |
| ------------- | ------------------------------ |
| **`options`** | <code>{ lang: string; }</code> |

**Returns:** <code>Promise&lt;{ supported: boolean; }&gt;</code>

---

**openInstall()**

```typescript
openInstall() => Promise<void>
```

Verifies proper installation and availability of resource files on the system.

Only available for Android.

---
