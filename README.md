# Mutant Genesis Logbuch – Android-Projekt

Ein kleines, offline nutzbares Android-Projekt (Java Activity + lokale HTML-Oberfläche). Die App speichert Eingaben lokal im WebView-LocalStorage und kann JSON-Backups exportieren/importieren.

## APK bauen
1. Projektordner in Android Studio öffnen.
2. Gradle-Synchronisierung abwarten (Android Gradle Plugin 8.7.3, SDK 35 erforderlich).
3. Menü **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
4. APK liegt anschließend unter `app/build/outputs/apk/debug/app-debug.apk`.

Dieses Arbeitsverzeichnis enthält den Quellcode, nicht bereits eine kompilierte APK.
