L'Imbarco Veg - Gestione Cucina (Android WebView)

Questo è un progetto Android Studio che incapsula il file HTML originale in un'app Android.
Funzionalità e interfaccia dell'HTML sono mantenute, senza riscrivere la logica della web app.

Per generare l'APK:
1. Installa Android Studio sul PC.
2. Apri Android Studio e scegli Open, selezionando la cartella ImbarcoVegAndroid.
3. Attendi la sincronizzazione Gradle.
4. Vai su Build > Build Bundle(s) / APK(s) > Build APK(s).
5. L'APK di debug sarà in app/build/outputs/apk/debug/app-debug.apk.

Nota: l'HTML originale richiama Tailwind, Lucide e Google Fonts da CDN, quindi per la resa completa iniziale serve una connessione Internet. Il contenuto dell'app è incluso localmente; il progetto conserva i dati secondo il comportamento già previsto dall'HTML/WebView.

Build automatico APK su GitHub Actions:
- Crea un repository GitHub e carica il contenuto di questa cartella.
- Apri la scheda Actions e seleziona il workflow "Build Android APK".
- Premi Run workflow (oppure esegui push sul branch main).
- A compilazione completata, apri la run e scarica l'artifact "ImbarcoVeg-APK".
- Estrai lo ZIP dell'artifact: contiene app-debug.apk installabile su Android.
