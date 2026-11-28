# claude-workflow

Drei Claude-Skills für einen einfachen Arbeitsablauf von der Anforderung bis zur Freigabe.

## Ablauf

1. **`/define`**: Anforderungen aufnehmen. Sie landen im Rohtext in `Plan.md`, werden im Detail durchdacht, Unklarheiten werden nachgefragt, und geklärte Anforderungen kommen als Warteschlange in `Tasks.md`.
2. **`/develop`**: Offene Einträge aus `Tasks.md` werden selbständig nacheinander umgesetzt und geprüft. Jede erledigte Anforderung wird in `Review.md` protokolliert. Blocker werden markiert, die Arbeit geht mit dem nächsten Eintrag weiter.
3. **`/present`**: Die Ergebnisse aus `Review.md` werden einzeln vorgestellt. Pro Eintrag: freigeben, ändern oder ablehnen. Änderungen gehen zurück in die Queue.

```
/define  -> Plan.md + Tasks.md
/develop -> Review.md
/present -> Freigabe
```

## Installation

Die Ordner unter `skills/` nach `~/.claude/skills/` (global) oder `.claude/skills/` (pro Projekt) kopieren.
