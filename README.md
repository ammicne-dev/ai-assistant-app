# Maya AI Assistant (Kotlin + Jetpack Compose)

## Build
1. Android Studio (Koala+ / JDK 17) → Open → এই ফোল্ডার।
2. Gradle Sync শেষ হলে Run, অথবা Build > Build APK(s)।
   (Wrapper jar নেই; Android Studio নিজে Gradle 8.7 নামিয়ে নেবে।)

## প্রথমবার সেটআপ
1. Settings → Gemini API Key দিয়ে "Save & Validate" → Maya স্বাগত জানাবে।
2. Permissions Manager থেকে Microphone, Notifications, Accessibility (সবচেয়ে জরুরি),
   Overlay, Battery Optimization, System Settings দাও।
3. হোমে "Assistant" সুইচ অন করলে Foreground Service চালু হবে; সুইচ বা নোটিফিকেশনের Stop দিয়ে বন্ধ হবে।

## সীমাবদ্ধতা
- Wi-Fi/Bluetooth/Data সরাসরি টগল হয় না, Settings Panel খোলে।
- ফোন কল: ডায়ালার খোলে (নম্বর বসানো অবস্থায়)।
- লিপ-সিঙ্ক TTS-এর শব্দ-ইভেন্ট ও অ্যানিমেশন দিয়ে করা (TTS অডিও লেভেল দেয় না)।
- Bangla TTS ভয়েস ফোনে ইনস্টল না থাকলে Settings > Text-to-speech থেকে Google TTS-এর Bangla ডেটা নামাও।
- QUERY_ALL_PACKAGES ও Accessibility Play Store-এ আলাদা অনুমোদন/ঘোষণা চায়।
