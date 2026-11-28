---
name: develop
description: Use when the user runs /develop: works through open requirements in Tasks.md one after another on its own, verifies them, and logs each finished one in Review.md.
---
# /develop: Anforderungen selbständig abarbeiten
## Ablauf
1. Lies Tasks.md. Nimm alle Einträge mit Status "offen" in der Reihenfolge der Datei (Abhängigkeiten zuerst).
2. Für jeden Eintrag:
- Status auf "läuft" setzen.
- Umsetzung nach den Schritten im Eintrag; bei kleinen Abweichungen selbst entscheiden und notieren.
- Prüfen: Tests/Build laufen lassen, Abnahmekriterien einzeln abhaken.
- Bei Git-Repo: eigener Commit pro Anforderung auf einem gemeinsamen Branch, Commit-Message mit ID (z. B. "R-001: Titel").
- Status auf "erledigt" setzen und einen Eintrag in Review.md anhängen:
## R-001 Titel
Ergebnis: was wurde gebaut
Geänderte Dateien: ...
Prüfung: was wurde wie getestet, Ergebnis
Offene Punkte: ...
Präsentiert: nein
3. Kommt ein Blocker oder eine Frage, die nur Andreas klären kann: Eintrag auf "wartet auf Andreas" setzen, Grund notieren, und mit dem nächsten Eintrag weitermachen. Nicht anhalten.
4. Fehlgeschlagene Prüfungen ehrlich festhalten, nie als erledigt melden.
5. Am Ende kurze Zusammenfassung: erledigt, wartet, fehlgeschlagen. Hinweis auf /present.
