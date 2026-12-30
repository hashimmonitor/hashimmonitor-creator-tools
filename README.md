# Hashim Monitor Creator Tools

[Open the live app](https://hashimmonitor.github.io/hashimmonitor-creator-tools/) · [Source code](index.html) · [Report a bug](https://github.com/hashimmonitor/hashimmonitor-creator-tools/issues/new)

अपने जाँचे हुए तथ्यों से वीडियो का ड्राफ्ट बनाएं और उसी स्क्रीन पर उसकी प्रैक्टिस करें।

A mobile-friendly script planner and teleprompter for YouTube, Instagram and Facebook. Version 3.0 includes Hindi, Hinglish and English templates. No account or API key is needed.

<p>
  <img src="./brief.png" width="285" alt="Hindi video brief with the undersea internet example">
  <img src="./prompter.png" width="285" alt="Teleprompter with Hindi text, playback, font size and speed controls">
</p>

## मोबाइल पर पहला वीडियो बनाएं

1. ऊपर **Open the live app** दबाएं। भाषा चुनें और पहले से भरा उदाहरण देखें।
2. अपना विषय लिखें। हर लाइन में एक जाँचा हुआ तथ्य डालें। प्लेटफ़ॉर्म चुनें और कीवर्ड कॉमा से अलग करें।
3. हुक का अंदाज़ चुनकर **ड्राफ्ट बनाएं** दबाएं। नीचे वॉइसओवर, टाइटल, कैप्शन, हैशटैग, थंबनेल टेक्स्ट और शॉट लिस्ट देखें।
4. वॉइसओवर में अपने शब्दों में बदलाव करें। **टेलीप्रॉम्प्टर खोलें** दबाएं। शुरू करने के लिए ▶ और दोबारा पढ़ने के लिए ↺ दबाएं।
5. **TXT डाउनलोड** से ड्राफ्ट बचाएं। हाथ से बदला वॉइसओवर सुरक्षित रखने के लिए **+ सेव करें** दबाएं। नए तथ्यों से वॉइसओवर बदलने के लिए **फिर से बनाएं** दबाएं।

## Quick start

Choose a language before editing. Replace the sample topic and facts, pick a platform and hook style, then select **Build draft**. Edit the voice-over, rehearse it and save the draft as a text file before changing the brief or closing the tab.

| Control | What it does |
| --- | --- |
| A− / A+ | Changes the reading size |
| 60–240 WPM | Adjusts scroll speed and the estimated speaking time |
| Play / Pause / ↺ | Starts, pauses or restarts the script |
| Moon / Sun | Switches between dark and light themes |

Timing is approximate. For example, 35 words at 140 words per minute takes about 15 seconds before pauses. Templates use your input directly. Verify your facts and write them in the desired language. The app does not translate or record video.

## Studio tools in v3.0

- **आवाज़ / Voice** — Timer से अभ्यास करें या Record दबाकर माइक की अनुमति दें। टेलीप्रॉम्प्टर में Record दबाने पर स्क्रिप्ट अपने आप चलेगी। Stop दबाएं, सुनें और पेज बंद करने से पहले ऑडियो डाउनलोड करें।
- **थंबनेल / Cover** — अपना फोटो चुनें, टेक्स्ट और रंग बदलें, फिर PNG डाउनलोड करें। JPG, PNG और WebP फोटो इस्तेमाल कर सकते हैं।
- **संगीत / Music** — वीडियो के मूड के अनुसार टेम्पो और सर्च शब्द चुनें। संगीत की फ़ाइल शामिल नहीं है।
- **हिस्ट्री / History** — स्क्रिप्ट पैनल में सेव किए गए आखिरी 20 ड्राफ्ट इसी ब्राउज़र में मिलेंगे। साइट डेटा हटने पर ड्राफ्ट भी हटेंगे।

Record from the live HTTPS page in a browser that supports MediaRecorder. Grant microphone access only when prompted. The practice timer runs separately from recording. Export each take before reloading. Audio format depends on your browser. Photos and audio stay on your device. Draft history uses local storage and does not sync between devices.

For thumbnails, choose landscape (1280 × 720), portrait (1080 × 1920) or square (1080 × 1080). The photo is cropped to fill the frame. Music suggestions include keywords and tempos only. Check the license of any tracks you choose.

## Run offline

Download [index.html](index.html) using GitHub’s **Download raw file** option and open it in a modern browser. All styles and scripts are included. No installation or build step is required. If clipboard access is blocked, copy the selected text manually.

## Contribute

Try a short script on your phone. If something breaks, [open an issue](https://github.com/hashimmonitor/hashimmonitor-creator-tools/issues/new) with your browser, language, steps, expected result and actual result. Use sample text and remove personal details from screenshots.

For code changes, edit `index.html` and test the three languages, both themes, teleprompter controls and TXT export before opening a pull request.

Maintained by [Mohd Hashim](https://github.com/hashimmonitor) · [MIT License](LICENSE)
