---
name: define
description: Use when the user runs /define or wants to capture requirements: records them in Plan.md, works out implementation details, asks about unclear points, and queues them in Tasks.md.
---
# /define: Anforderungen definieren
Arbeitsordner: das lokale Projektverzeichnis. Dateien: Plan.md, Tasks.md, Review.md (anlegen, falls sie fehlen).
## Ablauf
1. Nimm die genannten Anforderungen auf (eine oder mehrere).
2. Lege jede im Rohtext in Plan.md ab: ID (R-001, R-002 ...), Titel, Ziel, Originalwunsch, Datum.
3. Überlege pro Anforderung, wie sie im Detail umgesetzt werden kann: betroffene Dateien/Stellen im Code, Schritte, Risiken, Abnahmekriterien (prüfbar).
4. Ist etwas unklar, frage nach, bevor du die Anforderung in Tasks.md übernimmst. Stelle gebündelt wenige gezielte Fragen. Unklare Anforderungen bleiben in Plan.md mit Status "Rückfrage offen".
5. Übertrage geklärte Anforderungen nach Tasks.md im Format:
## R-001 Titel
Status: offen | läuft | wartet auf Andreas | erledigt
Ziel: ...
Umsetzung:
- Schritt 1
- Schritt 2
Abnahmekriterien:
- [ ] ...
Risiken/Notizen: ...
6. Mehrere Anforderungen sammeln sich in Tasks.md als Warteschlange; vorhandene Einträge nie überschreiben, nur ergänzen.
7. Schließe mit einer kurzen Übersicht: was ist neu in der Queue, was braucht Rückfragen. Hinweis auf /develop.
