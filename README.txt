NOVA PWA STARTER — FIRST PROTOTYPE

What this starter includes:
- A mobile-first Nova dashboard.
- Female-leaning speech output using the device/browser's available English voices.
- Voice input where the browser supports SpeechRecognition.
- Local reminder list saved in this browser on this device.
- PWA manifest and service worker shell for Add to Home Screen.

What it does NOT do yet:
- It does not connect to Gmail or read/send email.
- It does not send reliable background push notifications.
- It does not create dependable iPhone alarms when the app is closed.
- It is not hosted online yet, so it cannot be installed until deployed over HTTPS.

Next development steps:
1. Host this folder on an HTTPS-capable platform.
2. Open the hosted URL in Safari and choose Share > Add to Home Screen.
3. Build a secure backend for Gmail OAuth (never collect or store a Gmail password).
4. Add a push notification service and reminder scheduler.
5. For dependable alarms and deeper iOS integration, move to a native iOS app build.

Gmail safety:
Use Google's OAuth consent flow. Never paste your Gmail password into the app or a chat.
