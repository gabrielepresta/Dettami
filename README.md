# Dettami - Backend e CI per build Android

Questo repo contiene:
- Un piccolo backend Node.js (TypeScript) che riceve un file audio e lo inoltra a Gemini per la trascrizione.
- Un workflow GitHub Actions che costruisce l'AAB Android e lo carica automaticamente su Google Play (track: internal).

Attenzione sulla sicurezza: per motivi di sicurezza la chiamata a Gemini viene fatta dal backend (non dal client Android). Se desideri che l'app mobile chiami direttamente Gemini, fammelo sapere ma ti avviso che esporre la API key nel client è rischioso e facilmente estraibile.

Segreti da impostare in Settings → Secrets and variables → Actions:
- GEMINI_API_KEY: API key per Google GenAI (usata dal backend)
- KEYSTORE_BASE64: keystore (.jks) codificato in base64, usato per firmare l'app
- KEYSTORE_PASSWORD: password del keystore
- KEY_ALIAS: alias della chiave
- KEY_PASSWORD: password della chiave
- GOOGLE_PLAY_SERVICE_ACCOUNT_JSON: JSON del service account Google Play (plaintext) per upload automatico
- PACKAGE_NAME: applicationId del tuo progetto Android (es. com.example.dettami)

Deploy backend (locale):
1. cd server (o alla root se non hai cartelle)
2. npm install
3. export GEMINI_API_KEY="<la tua API key>"
4. npm run dev

Endpoint:
- POST /transcribe (multipart/form-data, field: audio) -> ritorna JSON con words: [{text,startTime,endTime}]