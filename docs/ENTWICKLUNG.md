# Entwicklung

Regeln für die Arbeit am Repo stehen in [`AGENTS.md`](../AGENTS.md). Hier die Abläufe.

## Prüfen und bauen

```bash
python3 tests/check.py     # Manifeste, Versionen, Frontmatter, Verweise
bash scripts/pakete.sh     # prüft, dann dist/voice-hormones-berater.plugin und dist/<skill>.skill
```

`tests/check.py` prüft:

- beide Manifeste haben denselben Namen, dieselbe Version und Beschreibung,
- `CHANGELOG.md` hat einen Abschnitt für die aktuelle Version,
- jedes Frontmatter besteht aus einzeiligen `key: value`-Zeilen (mehrzeiliges YAML lässt den Upload scheitern),
- der Name im Frontmatter passt zum Ordner bzw. zur Datei,
- jeder im Text genannte Skill oder Agent existiert.

## Eine Zahl in der Dosierung ändern

1. Klon des Pakets bereitstellen, auf dem Stand, der in `AGENTS.md` steht.
2. Kopie des Profils anlegen, Änderung eintragen.
3. Nachrechnen:
   ```bash
   cd ~/voice-hormones
   PYTHONPATH=src python3 -m voice_hormones simulieren /tmp/kopie.toml <lage[:stärke]> …
   ```
4. Vorher und nachher vergleichen. Ändert sich das Profil nicht, ist das Rezept wirkungslos und gehört nicht in den Skill.
5. Ergebnis im PR nennen.

## Neue Version des Pakets übernehmen

1. Paket-Repo auf den neuen Stand bringen.
2. Die vier Skills aus `plugins/voice-hormones/skills/` vergleichen und Änderungen übernehmen. Die hier ergänzten Verweise auf `voice-hormones-dosierung` erhalten.
3. Katalog neu erzeugen:
   ```bash
   python3 scripts/katalog.py ~/voice-hormones > skills/voice-hormones-dosierung/references/katalog.md
   ```
4. Zahlen in `voice-hormones-dosierung` und `references/forschung.md` nachrechnen.
5. Stand in `README.md`, `AGENTS.md` und `docs/PRUEFSTAND.md` nachziehen.

## Release

1. Version in `.claude-plugin/plugin.json` und `plugin.json` gleich setzen.
2. Abschnitt in `CHANGELOG.md`, Stand-Zeile im `README.md`.
3. `bash scripts/pakete.sh`.
4. PR auf `main`. Tag `vX.Y.Z` nur mit Freigabe des Owners.
