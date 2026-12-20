# Installation

Das Plugin gibt es einmal, mit zwei Manifesten: `.claude-plugin/plugin.json` für Claude und `plugin.json` (Agent Plugins 1.0.0) für Codex und Hermes.

## Claude Desktop und claude.ai

1. Paket bauen oder die fertige Datei nehmen:
   ```bash
   bash scripts/pakete.sh        # legt dist/voice-hormones-berater.plugin an
   ```
2. Auf der Seite „Plugins“ über „Add“ → „Upload plugin“ hochladen, soweit die Organisation das erlaubt.
3. Alte Einträge abschalten, sonst sind Skills doppelt. Unter „Your plugins“ → „Show all“ beim Eintrag das Drei-Punkte-Menü öffnen: „Disable“ schaltet ab und behält ihn, „Remove“ entfernt ihn. Betroffen:
   - Plugin `voice-hormones` (seine vier Skills stecken in diesem Plugin)
   - einzelne Skills `voice-hormones-dosierung`, `voice-hormones-einbau`, `voice-hormones-profil`, `voice-hormones-anweisungen`
   - ältere Versionen von `voice-hormones-berater`, falls sie nicht ersetzt wurden
4. Neuen Chat öffnen und prüfen: Jeder der sechs Skills steht genau einmal in der Liste, mit dem Präfix `voice-hormones-berater:`.

Updates kommen nicht von selbst. Nach einer neuen Version erneut hochladen.

## Claude Code

```bash
git clone https://github.com/dsactivi-2/voice-hormones-berater ~/voice-hormones-berater
claude --plugin-dir ~/voice-hormones-berater
```

## Hermes

```bash
hermes -p <profil> plugins install dsactivi-2/voice-hormones-berater --no-enable
hermes -p <profil> plugins enable voice-hormones-berater
hermes -p <profil> tools enable --platform cli skills
```

- Skills aus Plugins stehen in Hermes nicht in `hermes skills list`. Geladen wird mit `skill_view("voice-hormones-berater:voice-hormones-dosierung")`. Im Auftrag den Skill deshalb mit Namen nennen.
- Ohne Plugin geht es auch: in `~/.hermes/config.yaml` unter `skills.external_dirs` den Ordner `skills` dieses Repos eintragen.
- Nur Skills aus eigenen Quellen installieren. Ein Hub-Skill mit ähnlichem Namen ist nicht dieses Plugin.
- **Nicht getestet:** Die Hermes-Installation ist nach dem Vorbild des Plugins `voice-hormones` gebaut und in keinem laufenden Hermes geprüft.

## Codex

`plugin.json` im Wurzelordner folgt dem Format Agent Plugins 1.0.0 mit OpenAI-Angaben unter `extensions.com.openai`. Ein Marktplatz-Eintrag für Codex liegt in diesem Repo nicht; nicht getestet.

## Was das Plugin braucht

Nichts außer dem Agenten selbst. Keine MCP-Server, keine Umgebungsvariablen, keine Secrets. Für `pruefen` und `simulieren` braucht der Agent einen Klon von `dsactivi-2/voice-hormones`. Installiert verlangt das Paket Python 3.12 oder 3.13; die Kommandozeile läuft im Klon auch ohne Installation mit `PYTHONPATH=src python3 -m voice_hormones …`. Alles Weitere in [ABHAENGIGKEITEN.md](ABHAENGIGKEITEN.md).
