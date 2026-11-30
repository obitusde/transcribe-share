# Script-Update: eigener Titel aus der App

Nur **eine** Datei ändert sich: `DirectUpload`. `Code.gs` bleibt, wie sie ist.

## Was neu ist

- In der App kannst du bei neuen Aufnahmen einen **Titel** eintragen: schon
  während der Aufnahme oder danach in der Entscheidungskarte. Später geht es
  über Antippen der Überschrift (✎) in der Liste.
- Der Titel steht fett in der Liste und im Betreff:
  `Mo 02.11.2026 09:27 · Dein Titel`, außerdem in der ersten Zeile der TXT.
- Ohne eigenen Titel schreibt das Sprachmodell weiter einen. Ein eigener Titel
  wird nie überschrieben. Die Kurzfassung gibt es in beiden Fällen, der Titel
  geht dabei als Hinweis ans Modell.

## Schritte am Rechner

1. Datei **DirectUpload**: alles ersetzen durch
   [`apps-script/DirectUpload.gs`](DirectUpload.gs) → Speichern.
2. **Bereitstellen → Bereitstellungen verwalten** → die Bereitstellung, deren
   URL auf `…E5KRHWc8ig/exec` endet → Stift → **Neue Version** →
   **Bereitstellen**.
3. Neue App-Version installieren. Unten steht dann „Server: aktuell ✔“.
