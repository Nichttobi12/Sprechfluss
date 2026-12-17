# Sprechfluss für den Mac

**Diktiere direkt ins aktive Textfeld.** Klicke in eine Nachricht, eine Notiz oder ein Dokument und drücke Fn. Nach dem Diktat fügt Sprechfluss den Text am Cursor ein. Du entscheidest, wann du ihn abschickst.

## [Sprechfluss 2.0.0 herunterladen ↓](https://github.com/Nichttobi12/Sprechfluss/releases/download/v2.0.0/Sprechfluss-2.0.0-Apple-Silicon.dmg)

**Apple Silicon · macOS 14 oder neuer · ca. 2 MB**  
Ohne Konto oder Abo. Das Sprachmodell braucht beim ersten Start einmalig rund 650 MB. Anschließend funktioniert die Spracherkennung offline und ohne Minutenlimit.

### Installation

1. Öffne die DMG und ziehe **Sprechfluss** in den Ordner **Programme**. Wirf das Installationsvolume aus. Öffne die App aus „Programme“.
2. Die App ist nicht von Apple notarisiert. Wenn macOS das Öffnen wegen eines unbekannten Entwicklers blockiert, prüfe die Herkunft. Wenn du dem Download vertraust, kannst du nach dem ersten Versuch unter **Systemeinstellungen → Datenschutz & Sicherheit** bei Sprechfluss **Dennoch öffnen** wählen. [Anleitung von Apple](https://support.apple.com/de-de/guide/mac-help/mh40616/mac)
3. Wähle **Sprachmodell laden**. Die Vorbereitung auf deinem Mac kann mehrere Minuten dauern. Bei einer Unterbrechung kannst du den Download erneut starten.
4. Erlaube das **Mikrofon** bei der ersten Aufnahme. Für die Fn-Taste in anderen Apps und das Einfügen aktiviere Sprechfluss unter **Datenschutz & Sicherheit → Bedienungshilfen**. Ab macOS 27 heißt der Bereich **Gerätesteuerung und Datenzugriff**. Die Schaltfläche „Freigabe reparieren“ in der App hilft dabei.
5. Klicke zum Testen in ein leeres TextEdit-Dokument. Drücke **Fn**, sprich einen Satz und drücke **Fn** erneut. Lass das Textfeld aktiv, bis der Satz erscheint.

### So diktierst du

| Wunsch | Einstellung |
| --- | --- |
| Beim Loslassen einfügen | Unter „Fn-Verhalten“ die Option „Gedrückt halten“ wählen. |
| Freihändig diktieren | „Einmal antippen“ wählen. Zum Stoppen erneut Fn drücken. |
| Andere Tastenkombination nutzen | Control + Option + Leertaste drücken. Falls Fn die Emoji-Auswahl öffnet, in den macOS-Tastatureinstellungen für die 🌐-Taste „Keine Aktion“ wählen. |
| Kurz warten | „Schnell einfügen“ aktiviert lassen. Längere Diktate werden abschnittsweise verarbeitet. |
| Namen und Fachbegriffe korrigieren | Im Wörterbuch die häufig erkannte Form und die gewünschte Schreibweise hinterlegen. |
| Text gliedern | „Neuer Absatz“ oder „Neue Zeile“ sagen. Optional steht bei verfügbarer lokaler Apple Intelligence eine zusätzliche Überarbeitung zur Verfügung. |

Das Sprechblasen-Symbol oben in der Menüleiste öffnet die App. Die kleine Anzeige unten erscheint während des Diktats und der Verarbeitung. Den Start bei der Anmeldung kannst du in den Einstellungen ausschalten.

### Was bleibt auf dem Mac?

Die Spracherkennung nutzt [WhisperKit](https://github.com/argmaxinc/argmax-oss-swift) mit [Whisper Large v3 Turbo für Core ML](https://huggingface.co/argmaxinc/whisperkit-coreml). Beim Einrichten lädt Sprechfluss die Modelldateien und den [Tokenizer](https://huggingface.co/openai/whisper-large-v3) von Hugging Face und prüft ihre SHA-256-Werte. Die App lädt keine Diktate zu diesen Diensten hoch.

Der Verlauf liegt lokal. Beim automatischen Einfügen wird der Text auch in die Zwischenablage kopiert. Erfolgreich verarbeitete Audioabschnitte werden gelöscht. Bei Fehlern können einzelne Abschnitte lokal zur Wiederherstellung erhalten bleiben. Prüfe wichtige Namen und Zahlen vor dem Absenden.

### Version 2.0.0

- Neuer lokaler Filter für gleichmäßiges Rauschen und Brummen.
- Frühere Verarbeitung in Sprechpausen und besseres Zusammenfügen langer Diktate.
- Zusätzliche Prüfung auf Wortschleifen, lange Zeichenketten und leere Erkennungsergebnisse.
- Nativ für Apple Silicon, mit Core ML und Neural Engine. Getestet auf dem M2. Ein Praxistest auf dem M5 steht noch aus.

Die DMG enthält die App, eine Anleitung und Lizenzhinweise. Die automatisch von GitHub erzeugten Archive enthalten die Projektbeschreibung. Für die Installation verwende die **DMG**.

**SHA-256** `7489572056d05a0dbb82557d96f891eca68020a5273ee63da77405a6c2f460be`
