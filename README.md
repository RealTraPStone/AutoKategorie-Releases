# 🎮 Auto Kategorie für Twitch & Streamer.bot

**Deutsch** · [English](README.en.md)

![Auto Kategorie für Twitch und Streamer.bot](assets/autokategorie-banner.svg)

Auto Kategorie läuft unter Windows im Hintergrund und erkennt das Spiel, das du gerade im Vordergrund hast. Wenn du auf Twitch live bist, setzt es über **Streamer.bot** automatisch die passende Kategorie.

**🔌 Voraussetzung:** Auto Kategorie benötigt Streamer.bot mit verbundenem Twitch-Konto. [Streamer.bot offiziell herunterladen](https://streamer.bot/downloads)

**[⬇️ Neueste Version herunterladen](https://github.com/RealTraPStone/AutoKategorie-Releases/releases/latest)**  
Lade unter **Assets** das ZIP herunter. Es enthält das fertige Programm, die deutsche und englische Anleitung, den Streamer.bot-Importcode und die C#-Dateien für die manuelle Einrichtung.

## ✨ Funktionen

- 🎯 **Automatischer Kategorienwechsel** bei erkanntem Spiel und bestätigtem Live-Status. Demo-Zusätze im Namen werden entfernt.
- 🕹️ **Spielesuche** für Steam, EA, Epic Games und Ubisoft. Du kannst gefundene Spiele gesammelt hinzufügen, eigene EXE-Dateien zuordnen und im Hintergrund nach neuen Installationen suchen lassen.
- 🎲 **Optionale Streamtitel** aus einer gemeinsamen Liste oder aus eigenen Vorlagen pro Spiel. Mit `{Spiel}` fügst du den Spielnamen ein. Titel über 140 Zeichen werden bei der Zufallsauswahl übersprungen.
- 🧪 **Funktionstest** für Spielerkennung, Verbindung und Live-Status, ohne Kategorie oder Titel auf Twitch zu ändern.
- 🎨 **Anpassbares Dashboard** mit Hell- und Dunkelmodus und eigener Akzentfarbe.
- 🔄 **Automatische Updates** ab Version 1.13.0. Das Programm prüft kurz nach dem Start und danach stündlich auf neue stabile GitHub-Releases.
- 🚀 **Windows-Autostart** lässt sich über das Symbol neben der Uhr einschalten.

## ⚙️ Einrichtung

Ab Version 1.17.0 heißt die EXE im ZIP `Auto-Kategorie.exe`. Ältere Installationen erhalten automatische Updates weiterhin unter ihrem bisherigen Dateinamen. Für die Umbenennung das ZIP verwenden und die eigene `einstellungen.json` behalten.

1. ZIP vollständig entpacken und **BITTE-ZUERST-LESEN.txt** öffnen.
2. Twitch in Streamer.bot verbinden und den WebSocket-Server starten.
3. **Auto-Kategorie.exe** starten und unter **Verbindung** den Streamer.bot-Importcode kopieren. Alternativ geht das über **Streamerbot-Import.txt**.
4. In Streamer.bot **Import** öffnen, den Code einfügen und die Vorschau prüfen. Der Import enthält eine gemeinsame Action für Kategorie, Titel und die drei Twitch-Live-Trigger. Die Anleitung erklärt auch die manuelle Einrichtung.
5. Die WebSocket-Daten unter **Verbindung** eintragen und unter **Spiele verwalten** die eigenen Spiele hinzufügen.

| Setup | Verbindung |
| --- | --- |
| 🖥️ **Ein PC** | Auto Kategorie und Streamer.bot laufen auf demselben PC. Standardadresse bei Port 8080 ist `ws://127.0.0.1:8080/`. |
| 🖥️🖥️ **Zwei PCs** | Auto Kategorie läuft auf dem Gaming-PC. Trage die LAN-Adresse und den WebSocket-Port des Streaming-PCs ein, auf dem Streamer.bot läuft. |

Für automatische Updates müssen `AutoKategorie-Update.ps1` und `AutoKategorie.release-id` neben der EXE liegen. Bei einem manuellen Update bleibt deine `einstellungen.json` im bisherigen Programmordner.
