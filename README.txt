# JARVIS phone starter

This is a small installable PWA starter, not a full AI assistant yet.

## Use it on Android
1. Upload the contents of this folder to a static HTTPS host (for example GitHub Pages or Netlify).
2. Open the published HTTPS address in Chrome on your Android phone.
3. Open Chrome menu (⋮) and choose **Install app** or **Add to Home screen**.
4. Allow microphone access when asked.
5. In Voice Settings, choose a male-sounding device voice if one is listed.

## Current features
- Bengali speech recognition where supported by the browser
- Device text-to-speech voices
- Text command input
- Quick links for YouTube, WhatsApp, Maps and Google Search
- Simple built-in commands

## Important limitations
- This version has no Gemini/ChatGPT API connection, account system, cloud memory or server.
- A PWA cannot directly switch protected Android settings such as Wi-Fi or Bluetooth.
- Voice gender and availability depend on voices installed on the phone.
- Do not add secret API keys to browser-side code. A real AI backend must keep keys on a server.
