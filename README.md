<!-- MGD-HEADER -->
<p align="center"><a href="https://Michael-Gahn.de"><img src="assets/mgd-logo.png" alt="Michael Gahn DESIGN" width="48"></a></p>

<p align="center"><img src="assets/banner.svg" alt="MGD Living Documentation" width="100%"></p>

<p align="center">
  <img alt="Lizenz" src="https://img.shields.io/github/license/MichaelGahnDESIGN/MGD_Living-Documentation?label=Lizenz">
  <a href="https://github.com/MichaelGahnDESIGN/MGD_Living-Documentation/releases/latest"><img alt="Release" src="https://img.shields.io/github/v/release/MichaelGahnDESIGN/MGD_Living-Documentation?label=Release"></a>
  <img alt="Sprache" src="https://img.shields.io/badge/Sprache-HTML-2f6fed">
  <a href="https://Michael-Gahn.de"><img alt="by Michael Gahn DESIGN" src="https://img.shields.io/badge/by-Michael%20Gahn%20DESIGN-cd1616"></a>
</p>
<!-- /MGD-HEADER -->

# MGD Living Documentation

Ein universeller, lokaler Skill für **ChatGPT Codex, Claude Code und weitere
Agent-Skills-kompatible Tools**. Er macht Projektdokumentation zu einer
verlässlichen, versionierten Arbeitsgrundlage: Was ist nachweislich umgesetzt?
Welche Entscheidung gilt? Was ist offen? Wo besteht ein Risiko? Was wurde
tatsächlich geprüft?

> [!NOTE]
> Die Dokumentation beschreibt den belegbaren Ist-Zustand, nicht den
> Wunschzustand. Ein Build, ein lokaler Commit oder eine Planung sind keine
> Veröffentlichung, kein erfolgreicher Live-Test und keine fertige Funktion.

## Das Problem

Wichtige Informationen verschwinden oft in Chats, verstreuten Notizen oder
veralteten Wiki-Seiten. Neue Personen und KI-Agenten wissen dann nicht, welche
Entscheidung noch gilt, welcher Stand bestätigt wurde oder welche Risiken offen
sind.

Dieser Skill hält die maßgebliche Dokumentation im Repository. Dadurch bleibt
sie offline verfügbar, frei von externen Diensten, über Git nachvollziehbar und
für Menschen wie Agenten direkt bearbeitbar.

## Funktionen

- Aktueller, überprüfbarer Projektstand statt unklarer Verlaufsnotizen
- Entscheidungen mit Begründung und Änderungsbedingung
- Sichtbare offene Punkte und Risiken
- Test- und Verifikationsnachweise mit tatsächlichem Umfang
- Schlanke Übergaben für neue Teammitglieder oder Agenten
- Verbindliche Verzahnung mit `$autopilot`: Laufvertrag, Grundlinie,
  Gegenprobe und ehrlicher Abschlussbefund gehören zum Arbeitszyklus
- Projekt-Start-Assistent für neue und bestehende Projekte: Dashboard,
  Schutzordner, globale Agentenregeln und gezielter Skill-Audit
- Karte (Graphify): eine automatisch gezeichnete Landkarte deines Projekts,
  neben der Dokumentation. Mit festen Arbeitsschritten und klaren Regeln,
  was auf die Karte und was ins Git darf
- Eine optionale, self-contained HTML-Übersicht: Suche, Filter, Ergänzen,
  Bearbeiten, Entfernen und Export direkt im Browser
- Keine Datenbank, kein Server, kein CDN, kein Tracking

## Enthaltene Dateien

```text
skills/living-documentation/
  SKILL.md                                  # Anweisungen für Coding-Agenten
  references/dokumentationsmodell.md        # Struktur und Vorlagen
  references/karte-graphify.md              # Graphify als Karte: Regeln, Befehle, Ausschlüsse
  agents/openai.yaml                        # Codex-Metadaten
skills/project-start-assistant/
  SKILL.md                                  # Projektstart und Bestandsmigration
  references/                               # Schutz-, Audit- und Migrationsregeln
  assets/                                   # Dashboard und Projektvorlagen
living-documentation/
  LIVING_DOCUMENTATION.template.html        # Lokale interaktive Übersicht
docs/
  setup.md                                  # Installation und Ersteinrichtung
  html-uebersicht.md                        # Datenformat und Browser-Bedienung
  autopilot-integration.md                  # verbindlicher Dokumentationszyklus
  karte-graphify.md                         # Graphify als Karte des Projekts
  projekt-start-assistent.md                # Dashboard, Schutzbereiche und Skill-Audit
wiki/                                       # Quellen für das GitHub-Wiki
```

## Installation

Für den vollständigen Ablauf installiere diese Skill-Ordner:

- `skills/living-documentation` für die laufende, kanonische Dokumentation;
- `skills/project-start-assistant` für Projektstart, Migration, Dashboard und
  Skill-Audit.
- `skills/wissen` für die abgestimmte Pflege von TODO, Graphify und Living
  Documentation. Die identische Fassung liegt zusätzlich im
  [MGD_Todo_SKILL](https://github.com/MichaelGahnDESIGN/MGD_Todo_SKILL), damit
  beide Arbeitsorte dieselben Grenzen und Begriffe verwenden.
- `skills/wissen-ansehen` zum Öffnen vorhandener Projektdokumentation ohne
  Änderungen; derselbe Begleit-Skill ist auch in MGD_Todo_SKILL enthalten.

### ChatGPT Codex – global

Kopiere die benötigten Skill-Ordner jeweils nach:

```text
~/.codex/skills/living-documentation/
~/.codex/skills/project-start-assistant/
~/.codex/skills/wissen/
~/.codex/skills/wissen-ansehen/
```

Mit dem Codex-Skill-Installer kann das Repository über den Pfad
`skills/living-documentation`, `skills/project-start-assistant` oder
`skills/wissen` beziehungsweise `skills/wissen-ansehen` installiert werden.

### Claude Code – projektlokal

Im Zielprojekt:

```bash
mkdir -p .claude/skills
cp -R /pfad/zu/MGD_Living-Documentation/skills/living-documentation \
  .claude/skills/living-documentation
```

### Weitere Agent-Skills-kompatible Tools

Viele Tools erkennen Skills im Projektordner `.agents/skills/`:

```bash
mkdir -p .agents/skills
cp -R /pfad/zu/MGD_Living-Documentation/skills/living-documentation \
  .agents/skills/living-documentation
```

Details, Grenzen und ein sicherer Einrichtungsablauf stehen in
[docs/setup.md](docs/setup.md).

## Schnellstart

1. Bestehende Regeln und Dokumentationsordner im Projekt prüfen.
2. Eine vorhandene kanonische Quelle wie `docs/`, `DOKUMENTATION/` oder `WIKI/`
   weiterführen – keine parallele Ablage erzeugen.
3. Falls noch keine Struktur existiert, eine kurze Einstiegsseite sowie
   Entscheidungen, offene Punkte und Risiken anlegen.
4. Nach jeder relevanten Änderung nur die betroffenen Aussagen aktualisieren.
5. Den Zustand klar als **bestätigt**, **Entscheidung**, **offen** oder
   **Risiko** kennzeichnen.

## `/wissen` – TODO, Graph und Dokumentation zusammen aktualisieren

Nach einer Änderung hilft `/wissen`, den richtigen Projektstand an den
richtigen Orten nachzuziehen. Der Ablauf ist bewusst einfach:

1. `/todo` hält konkrete Restarbeit fest.
2. `/graphify` zeigt die technische Landkarte, falls Graphify im Projekt
   eingerichtet ist.
3. Living Documentation hält Entscheidung, Nachweis, Risiko und offene Punkte
   verständlich fest.

`/wissen` erzeugt keine zweite Aufgabenliste und kopiert nicht automatisch
Informationen in persönliche Wissensspeicher. Eine kurze Anleitung für den
Alltag steht in [docs/wissen.md](docs/wissen.md).

Zum reinen Anzeigen genügt `/wissen-ansehen`. Der Befehl öffnet die
vorhandene Dokumentation, bevorzugt HTML, und verändert keine Inhalte.
Fehlt eine Doku, meldet er dies. Installation und Beispiele stehen unter
[Dokumentation ansehen](docs/wissen.md#dokumentation-ansehen).

Für Antworten, TODOs, READMEs und Wikis gelten diese einfachen Zeichen:

| Zeichen | Bedeutung |
| --- | --- |
| ✅ | Erledigt und belegt |
| ☑️ | Offen oder nächster Schritt |
| ❓ | Frage, die Michael beantworten muss |
| ⚠️ | Wichtiger Hinweis, Risiko oder Grenze |
| ℹ️ | Zusätzliche Information |

Beispiel für eine belastbare Verifikation:

```text
Geprüft: npm test
Ergebnis: 42 Tests erfolgreich
Nicht geprüft: Staging-Deployment und reale Nutzerrollen
```

## Verbindliche Autopilot-Integration

Sobald ein autonomer Lauf mit `$autopilot` arbeitet, ist Living Documentation
kein nachträgliches Protokoll, sondern eine verbindliche Station im Ablauf.
Vor der ersten relevanten Änderung werden Ziel, messbare Abschluss- und
Abbruchbedingung, Grundlinie sowie Sicherheitsleitplanken festgehalten. Nach
jedem Teilziel folgt ein belegbarer Befund; ein positiver Werkzeugtest wird
zusätzlich am tatsächlichen Ziel gegengeprüft.

Der Abschluss dokumentiert Ergebnis, real ausgeführte Prüfungen, Grenzen und
den nächsten Schritt. Nicht erreichte Ziele bleiben sichtbar als offener Punkt
oder Risiko. Die vollständige Anleitung mit Vorlagen steht in
[docs/autopilot-integration.md](docs/autopilot-integration.md).

## Karte (Graphify)

**Kurz gesagt:** Graphify liest dein Projekt und zeichnet eine **Karte**. Auf der
Karte steht, was es gibt und was woran hängt. Zum Beispiel: „Die Anmeldung
ruft die Datenbank auf.“ Die Karte liegt im Ordner `graphify-out/`.
Graphify findest du hier: <https://github.com/Graphify-Labs/graphify>

Die Karte sagt **nicht**, was gilt. Das steht weiter in der Dokumentation.
Jede Aussage hat genau einen Besitzer:

| Frage | Besitzer |
| --- | --- |
| Was ist bestätigt, entschieden, offen oder riskant? | Living Documentation |
| Was gibt es, und was hängt woran? | Graphify (`graphify-out/`) |
| Was ist zu tun? | [MGD_Todo_SKILL](https://github.com/MichaelGahnDESIGN/MGD_Todo_SKILL) |

### So arbeitest du damit

Gibt es eine Karte, schreibt der Skill diese vier Regeln vor:

1. **Erst die Karte fragen, dann suchen.** Zum Beispiel
   `graphify query "Wie funktioniert der Login?"`. Erst danach durchsuchst du
   die Dateien.
2. **Teilziel fertig?** Dann in dieser Reihenfolge: Todo-Liste aktualisieren,
   Dokumentation anpassen, `graphify update .` ausführen. Das frischt die Karte
   auf.
3. **Nenne den Beleg.** Schreibe zu jeder Aussage über den Aufbau auf, woher du
   sie hast: Befehl und Datum.
4. **Die Karte ist keine Entscheidung und kein Testergebnis.** Du änderst sie
   nie von Hand.

`graphify update .` arbeitet nur auf deinem Rechner. Es braucht kein
KI-Modell und kein Internet.

### Was bleibt draußen?

- **Nicht auf die Karte:** die Skill-Ordner deiner Agenten, die Todo-Liste und
  geschützte Ordner wie `SECRETS/`. Das regelt die Datei `.graphifyignore`.
- **Nicht ins Git:** der Zwischenspeicher und zwei Dateien mit Pfaden von
  deinem Rechner (`.graphify_python`, `.graphify_root`). Das regelt die
  `.gitignore`.

### Nur auf deinen Wunsch

Git-Hooks (kleine Programme, die Git nach jedem Commit startet) und Eingriffe
in deine globale oder projektweite Agenten-Konfiguration richtet dein Agent
**nie von selbst** ein. Er fragt dich vorher.

Die ganze Schritt-für-Schritt-Anleitung mit allen Blöcken zum Kopieren steht in
[docs/karte-graphify.md](docs/karte-graphify.md).

### Zusammenspiel mit dem Plattform-Builder

Der [MGD-Plattform-Builder](https://github.com/MichaelGahnDESIGN/MGD-Plattform-Builder)
installiert ab Version 0.7.0 in jedem neuen Projekt drei Begleiter auf einmal:
Living Documentation, Graphify und den Todo-Skill. Er nimmt dabei immer das
**neueste Release**. Ein neues Release hier kommt also automatisch in jedes
neue Projekt.

## Projekt-Start-Assistent – kompatibler Übergang

Der frühere `project-start-assistant` bleibt als kompatibler Verweis für
bestehende Installationen erhalten. Die zentrale Projektzentrale mit
`/Dashboard`, Light/Dark-Modus, Tool-Akzentfarben, Einstellungs-Zahnrad,
Bestandsprojekt-Migration und Skill-Audit ist jetzt der
[MGD_AI-Projektmanager](https://github.com/MichaelGahnDESIGN/MGD_AI-Projektmanager).

So bleibt Living Documentation auf ihre Kernaufgabe konzentriert: die
kanonische, nachweisbare Wissensbasis eines Projekts. Der Projektmanager
verlinkt sie und erzeugt keine zweite Dokumentationswahrheit.

## Interaktive Living Documentation

Die Vorlage
[LIVING_DOCUMENTATION.template.html](living-documentation/LIVING_DOCUMENTATION.template.html)
ist eine vollständige lokale Oberfläche. Sie eignet sich als Ergänzung zur
Markdown-Dokumentation, wenn ein Team schnell nach Informationen suchen und
Einträge manuell verwalten möchte.

| Funktion | Verhalten |
| --- | --- |
| Suche | Durchsucht Titel, Inhalt, Bereich und Quellen lokal im Browser |
| Filter | Filtert nach Status, Typ und Bereich; Optionen entstehen aus den tatsächlichen Daten |
| Hinzufügen | Legt einen neuen Eintrag mit fortlaufender `DNNN`-ID an |
| Bearbeiten | Ändert einen bestehenden Eintrag direkt per Formular |
| Entfernen | Fragt vor dem Entfernen nach; Änderungen sind erst nach Export dauerhaft |
| Export | Lädt eine aktualisierte `LIVING_DOCUMENTATION.html` ohne externe Datenübertragung herunter |
| JSON-Import | Lädt ein kompatibles Datenobjekt nur in die aktuelle Browseransicht |

Browser können lokale Dateien nicht zuverlässig an ihrem Ursprung
überschreiben. Daher ist der sichere Ablauf: bearbeiten → HTML exportieren →
Diff prüfen → die kanonische Datei ersetzen → committen. Details und das
Datenformat stehen in [docs/html-uebersicht.md](docs/html-uebersicht.md).

## Dokumentationsmodell

Der Skill erzwingt keine starre Ordnerstruktur. Für größere Projekte hat sich
aber diese Trennung bewährt:

| Bereich | Inhalt |
| --- | --- |
| Einstieg | Ziel, aktueller Stand, Navigation und kanonische Quelle |
| Entscheidungen | Datum, Entscheidung, Begründung, Änderungsbedingung |
| Architektur und Setup | Nur bestätigte technische Abläufe und Grenzen |
| Offene Punkte | Fehlende Entscheidungen, Abhängigkeiten, nächste Schritte |
| Risiken | Auswirkung, Minderung und Status |
| Karte (optional) | Verweis auf den maschinell erzeugten Graphen in `graphify-out/`; abgeleitet, nie Statusquelle |
| Archiv | Historische Übergaben und alte Entscheidungen – nie einzige Quelle einer geltenden Regel |

Kompakte Vorlagen findest du unter
[dokumentationsmodell.md](skills/living-documentation/references/dokumentationsmodell.md).

## Zusammenarbeit von Menschen und Agenten

- Vor einer Änderung zuerst den aktuellen Projektstand lesen.
- Eine neue Entscheidung zuerst an der maßgeblichen Fachseite dokumentieren,
  danach operative Aufgaben oder Archiv ergänzen.
- Quellen verlinken, wenn sie zur Umsetzung oder Prüfung wirklich gebraucht
  werden; keine Link-Sammlung ohne Nutzen erzeugen.
- Bei gleichzeitiger Arbeit gilt Git als Konfliktlösung. Die HTML-Übersicht ist
  kein Echtzeit-Mehrbenutzersystem.

## Sicherheits- und Veröffentlichungsregeln

> [!WARNING]
> Dokumentation liegt im Repository und kann veröffentlicht werden. Niemals
> Passwörter, Tokens, API-Schlüssel, Recovery-Codes, personenbezogene
> Betriebsdaten, private Infrastrukturpfade oder nicht freigegebene Inhalte
> dokumentieren.

Vor einem Push, Wiki-Sync oder einer anderen Veröffentlichung immer gezielt
prüfen:

1. Keine Secrets oder personenbezogenen Daten.
2. Keine nicht bestätigten Aussagen als Tatsachen.
3. Keine ausnutzbaren Sicherheitsdetails oder internen Betriebsinformationen.
4. Die Repository-Dokumentation bleibt die kanonische Quelle; externe Wikis
   sind nur abgeleitete Kopien.

## Grenzen

- Der Skill ersetzt keine Produktentscheidung, Rechtsberatung, Sicherheitsprüfung
  oder ein Projektmanagement-Tool.
- Die HTML-Übersicht speichert im Browser nicht automatisch in die Datei.
- Gleichzeitige Änderungen können normale Git-Merge-Konflikte erzeugen.
- Historische Dokumente dürfen keine aktuelle Spezifikation überstimmen.

## Empfohlene Begleit-Skills

Living Documentation ist einer von vier zusammengehörigen Skills für Claude
Code und ChatGPT Codex, die im selben Projekt oft sinnvoll zusammenspielen:

| Skill | Repository | Warum er mit Living Documentation zusammenspielt |
| --- | --- | --- |
| MGD_DEV_SKILL | [MichaelGahnDESIGN/MGD_DEV_SKILL](https://github.com/MichaelGahnDESIGN/MGD_DEV_SKILL) | Gleicht vor jedem Release den dokumentierten Stand mit dem tatsächlichen Projektstand ab und hält Sync-, Backup- und Testabläufe fest. |
| Fragenkatalog-Skill | [MichaelGahnDESIGN/Fragenkatalog-Skill](https://github.com/MichaelGahnDESIGN/Fragenkatalog-Skill) | Unbeantwortete Design-Fragen aus dem interaktiven Fragenkatalog fließen als offene Punkte in die Living Documentation ein. |
| MGD_Todo_SKILL | [MichaelGahnDESIGN/MGD_Todo_SKILL](https://github.com/MichaelGahnDESIGN/MGD_Todo_SKILL) | Todos in der selbst-gehosteten `TODO.html` lassen sich auf Dokumentations-Abschnitte verlinken. |
| `/wissen` | Dieser Skill | Aktualisiert die drei Orte abgestimmt, ohne ihren Zweck zu vermischen. |

> [!NOTE]
> Beim allerersten Einsatz von Living Documentation in einem Projekt prüft der
> Skill aktiv per Datei-/Verzeichnisprüfung, ob die anderen drei Skills schon
> installiert sind, und bietet fehlende Skills gezielt zur Installation an –
> kein reiner Prosa-Hinweis. Details stehen im Abschnitt „Begleit-Skill-Check
> (bei Erstlauf)" in
> [skills/living-documentation/SKILL.md](skills/living-documentation/SKILL.md).

Graphify ist ein Werkzeug und kein Skill. Es wird getrennt behandelt: Der Skill
bietet die Karte beim Erstlauf an und richtet sie nur nach Rückfrage ein (siehe
[Karte (Graphify)](#karte-graphify)).

## Wiki

Die ausführlichen, versionierten Wiki-Quellen liegen im Ordner [wiki/](wiki/).
Sie enthalten Einstieg, Installation, Arbeitsweise, HTML-Datenformat,
Sicherheitsgrenzen, Integrationshinweise und die Karte (Graphify). Eine
Anleitung zum kontrollierten Abgleich mit dem GitHub-Wiki steht in
[wiki/README.md](wiki/README.md).

## Änderungen

Der aktuelle Entwicklungsstand und spätere Releases werden in
[CHANGELOG.md](CHANGELOG.md) festgehalten.

## Release-Paket erzeugen

Ein reproduzierbares ZIP-Paket aus dem aktuellen Git-Stand samt SHA-256-Prüfsumme
erzeugst du mit:

```bash
./scripts/build-release-package.sh 0.2.1
```

Das Skript verwendet `git archive`; lokale, ignorierte Dateien wie `SECRETS/`
und `USER CONCEPT/` gelangen nicht in das Paket.

<!-- MGD-RELATED:START -->
## Skill-Empfehlungen

Passt gut dazu:

| Skill | Befehl | Wofür |
|---|---|---|
| [MGD_Todo_SKILL](https://github.com/MichaelGahnDESIGN/MGD_Todo_SKILL) | `/todo` | Aufgabenliste in einer HTML-Datei, dazu /board, /wissen, /fragenkatalog, /prozesse |
| [MGD_DEV_SKILL](https://github.com/MichaelGahnDESIGN/MGD_DEV_SKILL) | `/dev` | Release, Sync, Backup, Cleanup, Tests und Wissensdokumentation |
| [MGD_AI-Thread](https://github.com/MichaelGahnDESIGN/MGD_AI-Thread) | `/thread` | Ehrliche Übergabe, bevor das Kontextfenster voll ist |

## Verwandte MGD Projekte

<details><summary>Alle MGD-Skills und Werkzeuge anzeigen</summary>

| Projekt | Befehl | Wofür |
|---|---|---|
| [MGD_Todo_SKILL](https://github.com/MichaelGahnDESIGN/MGD_Todo_SKILL) | `/todo` | Aufgabenliste in einer HTML-Datei, dazu /board, /wissen, /fragenkatalog, /prozesse |
| [MGD_DEV_SKILL](https://github.com/MichaelGahnDESIGN/MGD_DEV_SKILL) | `/dev` | Release, Sync, Backup, Cleanup, Tests und Wissensdokumentation |
| [MGD_Autopilot_SKILL](https://github.com/MichaelGahnDESIGN/MGD_Autopilot_SKILL) | `/autopilot` | Projektziele sicher unbeaufsichtigt abarbeiten |
| [MGD_Backup_SKILL](https://github.com/MichaelGahnDESIGN/MGD_Backup_SKILL) | `/backup` | Backups lokal, NAS und Cloud mit Prüfsummen |
| [MGD_AI-Thread](https://github.com/MichaelGahnDESIGN/MGD_AI-Thread) | `/thread` | Ehrliche Übergabe, bevor das Kontextfenster voll ist |
| [MGD_ProjectClean_SKILL](https://github.com/MichaelGahnDESIGN/MGD_ProjectClean_SKILL) | `/projectclean` | Abschluss und Aufräumen: Version, Tests, Commit, Doku, Backup |
| [MGD_BugReport_SKILL](https://github.com/MichaelGahnDESIGN/MGD_BugReport_SKILL) | `/bugreport` | Handbuch für Bug-Reports, Feedback und QA in Apps |
| [MGD_AI-PlayTest_SKILL](https://github.com/MichaelGahnDESIGN/MGD_AI-PlayTest_SKILL) | `/playtest` | Test aus Nutzerperspektive für KI-gebaute Funktionen |
| [MGD_AI-Testaccount_SKILL](https://github.com/MichaelGahnDESIGN/MGD_AI-Testaccount_SKILL) | `/testaccount` | Testkonten per Plus-Adresse mit klaren Sicherheitsregeln |
| [MGD_Software-Updater_SKILL](https://github.com/MichaelGahnDESIGN/MGD_Software-Updater_SKILL) | `/software-updater` | Update-Systeme planen und umsetzen |
| [MGD_Divi5-Dev_SKILL](https://github.com/MichaelGahnDESIGN/MGD_Divi5-Dev_SKILL) | `/divi` | WordPress und Divi 5: Animationen, Plugins, Child-Themes |
| [MGD_JTL-OPC_SKILL](https://github.com/MichaelGahnDESIGN/MGD_JTL-OPC_SKILL) | `/jtl-opc` | JTL-Shop-5-Seiten im OnPage Composer automatisch befüllen |
| [MGD-SEO](https://github.com/MichaelGahnDESIGN/MGD-SEO) | `/seo` | SEO-Skill mit lokalem Prüfkern |
| [MGD-Motion-Graphics-Video-Skill](https://github.com/MichaelGahnDESIGN/MGD-Motion-Graphics-Video-Skill) | `/mgd-video` | Reels, YouTube, Werbefilme und Animationen |
| [MGD-Foundry-VTT_Skill](https://github.com/MichaelGahnDESIGN/MGD-Foundry-VTT_Skill) | `/vttl-notizbuch` | Foundry VTT und D&D-Notizbücher |
| [MGD_AI-Basic-Projektordner_TOOL](https://github.com/MichaelGahnDESIGN/MGD_AI-Basic-Projektordner_TOOL) | `Vorlage` | Projektordner für ChatGPT Codex, Cowork und Claude Code |
| [MGD_Docker_Projektbuilder](https://github.com/MichaelGahnDESIGN/MGD_Docker_Projektbuilder) | `Generator` | Docker-Plattform-Gerüste aus sechs Fragen |
| [MGD_Claude-Codex_MCP](https://github.com/MichaelGahnDESIGN/MGD_Claude-Codex_MCP) | `MCP` | Lokales MCP für Aufgaben, Chat und Übergaben zwischen KI-Agenten |

</details>

Mit `/skill-update` (im Todo-Skill) holst du alle lokal installierten MGD-Skills auf den neuesten Stand.
<!-- MGD-RELATED:END -->

## Lizenz

MIT – frei verwendbar, anpassbar und weitergebbar, sofern der Lizenzhinweis
erhalten bleibt. Siehe [LICENSE](LICENSE).

<!-- MGD-USAGE-SUPPORT:START -->
> [!CAUTION]
> **Nutzung auf eigene Gefahr**
>
> Die Nutzung dieses Projekts erfolgt auf eigene Verantwortung. Prüfe Funktionen, Anleitungen und Ergebnisse für deinen konkreten Einsatzzweck und sichere betroffene Daten vor Änderungen. Tests und Beispiele können nicht alle Systemumgebungen und Anwendungsfälle abdecken.

> [!TIP]
> **Support durch Michael Gahn DESIGN**
>
> Unterstützung bei Einrichtung, individuellen Anpassungen und Fehleranalyse erhältst du bei [Michael Gahn DESIGN](https://michael-gahn.de/kontakt/) oder per E-Mail an [Anfrage@Michael-Gahn.de](mailto:Anfrage@Michael-Gahn.de). Der Support kann kostenpflichtig sein; Umfang und Kosten werden vorab abgestimmt.
<!-- MGD-USAGE-SUPPORT:END -->

<!-- MGD-LEGAL -->
---

## Lizenz

Dieses Projekt steht unter der [MIT-Lizenz](https://opensource.org/license/mit). Den vollständigen Text enthält die Datei [LICENSE](LICENSE).

## Impressum

**Angaben gemäß § 5 DDG (Digitale-Dienste-Gesetz)**

Michael Gahn DESIGN  
Michael Gahn  
Dr.-Theodor-Brugsch Str. 12  
08529 Plauen  
Sachsen  
Deutschland

Tel.: +49 (0) 151 59156639  
E-Mail: Anfrage@Michael-Gahn.de

Umsatzsteuer-Identifikationsnummer gemäß § 27 a Umsatzsteuergesetz:  
Ust-ID: DE288143343

Wir sind zur Teilnahme an einem Streitbeilegungsverfahren vor einer Verbraucherschlichtungsstelle weder verpflichtet noch bereit.

**Redaktionell verantwortlich:**

Michael Gahn DESIGN  
Michael Gahn  
Dr.-Theodor-Brugsch Str. 12  
08529 Plauen  
Sachsen  
Deutschland

Tel.: +49 (0) 151 59156639  
E-Mail: Anfrage@Michael-Gahn.de
<!-- /MGD-LEGAL -->

## Begleitbefehle zu /wissen

- [`/idee`](skills/idee/SKILL.md) sammelt und priorisiert Verbesserungen. Einträge entstehen erst nach Auswahl.
- [`/sicherheit`](skills/sicherheit/SKILL.md) prüft Code, Abhängigkeiten und Skills defensiv. Installationen ändern sich erst nach gesonderter Freigabe.
