# /wissen

`/wissen` pflegt nach einer Änderung nur die Informationen, die wirklich
betroffen sind. Der Skill verhindert, dass Aufgaben, technische Karten und
Erklärungen durcheinandergeraten.

| Bereich | Einfache Frage |
| --- | --- |
| TODO | Was müssen wir noch machen? |
| Graphify | Was hängt technisch zusammen? |
| Living Documentation | Was gilt und was ist belegt? |

## Die Statuszeichen

- ✅ erledigt und belegt
- ☑️ offen oder nächster Schritt
- ❓ Frage an Michael
- ⚠️ wichtiges Risiko oder Grenze
- ℹ️ zusätzliche Information

⚠️ Ein grünes Häkchen ersetzt keinen Test. Der Eintrag nennt deshalb immer
kurz, wodurch der Stand belegt ist.

`/wissen` veröffentlicht nichts, löscht nichts und speichert keine Secrets in
der Dokumentation. Der gleiche Skill ist auch Teil von
[MGD_Todo_SKILL](https://github.com/MichaelGahnDESIGN/MGD_Todo_SKILL), damit
Aufgaben und Dokumentation dieselben Grenzen kennen. Details stehen in der
[Arbeitsanweisung](../skills/wissen/SKILL.md) und in
[docs/wissen.md](../docs/wissen.md).

## Vorhandene Dokumentation öffnen

`/wissen-ansehen` zeigt die bestehende Projektdokumentation. HTML wird
bevorzugt; Markdown bleibt der Rückfall. Der Befehl verändert keine Dateien
und erzeugt bei fehlender Dokumentation keine neue Ablage. Details und
Installation: [Anleitung](../docs/wissen.md#dokumentation-ansehen),
[Skill](../skills/wissen-ansehen/SKILL.md).

## Begleitbefehle zu /wissen

- [`/idee`](../skills/idee/SKILL.md) sammelt und priorisiert Verbesserungen. Einträge entstehen erst nach Auswahl.
- [`/sicherheit`](../skills/sicherheit/SKILL.md) prüft Code, Abhängigkeiten und Skills defensiv. Installationen ändern sich erst nach gesonderter Freigabe.
