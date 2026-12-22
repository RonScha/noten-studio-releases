# Noten Studio – Releases

Öffentliche Ablage für die Android-App **Noten Studio** (toolmanufaktur). Hier liegen nur die fertigen Installationsdateien (APK) und die Update-Information, kein Quellcode.

## Installieren

1. Unter [Releases](../../releases) die neueste Datei `noten-studio-x.y.z.apk` auf das Handy laden.
2. Öffnen und die Installation bestätigen. Android fragt beim ersten Mal, ob dein Browser Apps installieren darf. Das einmal erlauben.

## Updates

Die App prüft nur auf Knopfdruck (Einstellungen, „App-Update“, „Nach Updates suchen“). Sie liest dafür die Datei `version.json` in diesem Repo und lädt die APK nur von dieser Adresse. Danach bestätigst du die Installation im Android-Installer. Deine Noten bleiben erhalten.

## Für den Betreiber: neue Version veröffentlichen

1. In `app.json` der App `version` und `android.versionCode` erhöhen (der `versionCode` muss immer höher sein als der vorige).
2. APK mit dem Release-Schlüssel bauen und in `noten-studio-<version>.apk` umbenennen.
3. Hier ein neues Release mit dem Tag `v<version>` anlegen und die APK anhängen.
4. **Erst danach** `version.json` anpassen (`version`, `versionCode`, `apkUrl`, `notes`) und pushen. So zeigt die App nie ein Update, dessen Download noch fehlt.

Die Signatur der APK muss immer dieselbe sein, sonst lehnt Android das Update ab.
