# Script-Update: kurze Zusammenfassung, Sprache nach Privat/Arbeit

Nur **eine** Datei ändert sich: `DirectUpload`. `Code.gs` bleibt, wie sie ist.

## Was neu ist

- **Nur noch eine Zusammenfassung.** Die von AssemblyAI wird nicht mehr
  bestellt (das spart Kosten). Titel und Kurzfassung kommen aus einem einzigen
  Aufruf des Sprachmodells (Claude Haiku, sonst Gemini Flash Lite).
- **Kurzfassung statt Liste:** 2–3 Sätze, nur damit du sofort erkennst, welches
  Gespräch es war. Das Modell sieht nur Anfang und Ende des Transkripts.
- **Sprache nach Mail-Auswahl der App:** *Arbeit* = Englisch, *Privat* (und
  „keine Mail“) = Deutsch, für Titel und Kurzfassung.
- **Der Betreff hat immer einen Titel:** `Mo 02.11.2026 09:27 · Titel`. Fällt
  das Modell aus, nimmt das Script den Kontext aus der App, sonst die ersten
  Wörter des Transkripts.

## Schritte am Rechner

1. Datei **DirectUpload**: alles ersetzen durch
   [`apps-script/DirectUpload.gs`](DirectUpload.gs) → Speichern.
2. **Bereitstellen → Bereitstellungen verwalten** → die Bereitstellung, deren
   URL auf `…E5KRHWc8ig/exec` endet → Stift → **Neue Version** →
   **Bereitstellen**.
3. App öffnen: unten steht „Server: aktuell ✔“ (braucht die neue App-Version).
