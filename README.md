# voice-hormones-berater

Ein Plugin für Coding-Agenten (Claude Desktop, Claude Code, Codex, Hermes), das den ganzen Weg zu einem Hormon-Profil für [voice-hormones](https://github.com/dsactivi-2/voice-hormones) abdeckt: beraten, dosieren, eintragen, Hinweise schreiben, einbauen.

Stand: Version 0.3.0, passend zum Paket voice-hormones v0.3.1.

## Inhalt

| Baustein | Art | Wofür |
|---|---|---|
| `hormon-berater` | Agent | Beratungsgespräch mit konkreten Werten und Begründung |
| `hormon-berater-anleitung` | Skill | Ablauf: was kommt wann, welcher Skill ist zuständig |
| `voice-hormones-dosierung` | Skill | welche Hormone, abschalten, Grundwerte, Deltas, Schwellen, Symptom → Änderung |
| `voice-hormones-profil` | Skill | Profil-Datei anlegen, ändern, prüfen, simulieren |
| `voice-hormones-anweisungen` | Skill | Lage-Hinweise und Prompt-Abschnitte |
| `voice-hormones-einbau` | Skill | Einbau in LiveKit-Agenten |
| `voice-hormones-hermes` | Skill | Gesprächslage in Hermes-Agenten |

Die vier Skills `-profil`, `-anweisungen`, `-einbau` und `-hermes` stammen aus dem Paket-Repo (`plugins/voice-hormones/skills`, Commit 3f9d3ba) und sind hier leicht ergänzt. Ändert sich das Paket, müssen sie hier nachgezogen werden.

## So ist es gedacht

Das Paket rechnet mit **fünf Hormonen** (`cortisol`, `dopamin`, `oxytocin`, `adrenalin`, `gaba`), Werten von 0 bis 1 und Regeln mit Schwellen. Ein Hormon wirkt nur über seine Regel. `cortisol` und `gaba` bleiben immer aktiv, die anderen drei sind je Einsatzfall wählbar. Ein nicht benötigtes Hormon wird abgeschaltet, indem der Grundwert auf 0,00 gesetzt **und** das Hormon aus den Deltas aller Lagen gestrichen wird.

Das Artefakt „Hormon-Regler“ zeigt ein Forschungsmodell mit zehn Hormonen von 0 bis 100. Es hilft, einen Charakter zu beschreiben. Was das Paket tut, zeigt nur `python -m voice_hormones simulieren`.

## Installation

### Claude Desktop und claude.ai

```bash
bash scripts/pakete.sh
```

Das legt `dist/voice-hormones-berater.plugin` an. Auf der Seite „Plugins“ über „Add“ → „Upload plugin“ hochladen, soweit die Organisation das erlaubt. Updates kommen nicht von selbst; nach einer neuen Version erneut hochladen.

### Claude Code

Aus einem Klon:

```bash
claude --plugin-dir ~/voice-hormones-berater
```

### Hermes

Format wie beim Plugin `voice-hormones` (Agent Plugins 1.0.0, `plugin.json` im Wurzelordner):

```bash
hermes -p <profil> plugins install <owner>/voice-hormones-berater --no-enable
hermes -p <profil> plugins enable voice-hormones-berater
hermes -p <profil> tools enable --platform cli skills
```

Skills aus Plugins stehen in Hermes nicht in `hermes skills list`. Das Modell lädt sie mit `skill_view("voice-hormones-berater:voice-hormones-dosierung")`; im Auftrag den Skill deshalb mit Namen nennen. Der Agent `hormon-berater` ist eine Claude-Funktion; in Hermes übernehmen `hormon-berater-anleitung` und `voice-hormones-dosierung` seine Aufgabe. In Hermes noch nicht getestet.

## Benutzung

| Du sagst | Es greift |
|---|---|
| „Wie gehe ich beim Hormon-Profil vor?“ | `hormon-berater-anleitung` |
| „Berate mich: welche Hormone braucht mein Support-Bot im Chat?“ | Agent `hormon-berater` |
| „Adrenalin brauche ich hier nicht, schalte es ab.“ | `voice-hormones-dosierung`, dann `voice-hormones-profil` |
| „Mein Telesales-Agent wirkt pushy, was ändere ich?“ | `voice-hormones-dosierung` |
| „Trag die Werte ins Profil ein und simuliere.“ | `voice-hormones-profil` |
| „Schreib den Hinweis für das Wärme-Profil neu.“ | `voice-hormones-anweisungen` |
| „Bau das in meinen LiveKit-Agenten ein.“ | `voice-hormones-einbau` |
| „Gib meinem Hermes-Bot eine Gesprächslage.“ | `voice-hormones-hermes` |

Der übliche Weg:

1. Rolle, Kanal (Telefon oder Chat), Plattform (LiveKit oder Hermes) und gewünschtes Auftreten nennen.
2. Beraten lassen. Ergebnis ist ein Block mit Ausgangsprofil, aktiven und abgeschalteten Hormonen und den geänderten Werten, als Entwurf.
3. Mit „bestätige“ freigeben. Erst dann wird eine Profil-Datei geschrieben.
4. Profil prüfen und simulieren lassen, Hinweise anpassen lassen, einbauen lassen. Neu eingebaut ist immer zuerst aus.
5. Drei Testgespräche: glatt, harter Einwand, Beleidigung. Bei Abweichung eine Sache ändern und wiederholen.

## Entwicklung

```bash
python3 tests/check.py     # Manifeste, Versionen, Frontmatter, Verweise
bash scripts/pakete.sh     # prüft und baut dist/
```

Bei einer neuen Version die Nummer in `.claude-plugin/plugin.json` und `plugin.json` gleich setzen und einen Abschnitt in `CHANGELOG.md` anlegen; `tests/check.py` prüft beides.

## Hilfsmittel außerhalb des Repos

- Artefakt „Hormon-Regler“: https://claude.ai/artifact/9FJ9NegKyQT6DDYyMzfj5r
- Sheet „Hormon-Katalog voice-hormones“ (Quellen, 27 Paper): https://claude.ai/artifact/6CeGqFzxWbSTDdv1NoKnMT

Keine MCP-Server, keine Umgebungsvariablen, keine Secrets.
