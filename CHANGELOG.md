# Changelog

## [0.5.1] – 2026-12-20

### Added
- `AGENTS.md` und `CLAUDE.md` mit den Regeln für die Arbeit am Repo.
- Projektdokumentation unter `docs/`: Architektur, Benutzung, Installation, Abhängigkeiten, Entwicklung, Entscheidungen, Prüfstand.
- Originale der arXiv-Recherche unter `docs/forschung/`.

### Changed
- `README.md` neu geschrieben.

## [0.5.0] – 2026-12-20

### Added
- `skills/voice-hormones-dosierung/references/forschung.md`: Kurzfassung der arXiv-Recherche vom 14.12.2026 (31 Arbeiten) samt Nachprüfung. Die Rechenbeispiele der Recherche sind mit voice-hormones 0.3.1 nachgerechnet.
- Dosierung und Agent: Ursache erst eingrenzen (Erkennen, Rechnen, Zustellen, Wirken), bevor Werte geändert werden.

### Changed
- Symptom-Tabelle: bei „bleibt zu lange“ und „springt hin und her“ zuerst fehlende oder doppelte Meldungen ausschließen.

## [0.4.0] – 2026-12-20

### Added
- Katalog `skills/voice-hormones-dosierung/references/katalog.md`: Hormone, Lagen mit Deltas und Regeln aller sechs eingebauten Profile, erzeugt mit `scripts/katalog.py` aus voice-hormones 0.3.1.
- Dosierung, Schritt 1: Einsatzfall erst über die Lagen analysieren (behalten, streichen, ergänzen), dann über die Hormone.

### Fixed
- Dosierung, nach Nachrechnen mit der Engine: `cortisol`-Grundwert 0,40 sperrt das Ziel-Profil nicht, er erschwert es. Drei Zeilen der Symptom-Tabelle hatten Schwellen, die nichts änderten (pushy 0,75, knapp 0,55, Ärger 0,55); berichtigt.

### Changed
- Feste Regel in Dosierung, Ablauf und Agent: Alle fünf Hormone stehen in jedem Profil; nicht benötigte werden auf null gesetzt, nie gelöscht.

## [0.3.0] – 2026-12-20

### Changed
- `voice-hormones-dosierung` neu geschrieben, passend zum Paket voice-hormones v0.3.1: fünf Hormone, Werte 0 bis 1, Wirkung nur über Regeln. Die frühere Fassung rechnete mit zehn Hormonen auf 0 bis 100 und mit Wechselwirkungen, die das Paket nicht hat.
- Agent `hormon-berater` und Skill `hormon-berater-anleitung` an dasselbe Modell angepasst.
- Skills `voice-hormones-profil`, `-anweisungen`, `-einbau`, `-hermes` aus voice-hormones v0.3.1 (Commit 3f9d3ba) übernommen, mit Verweisen auf die Dosierung. In `-einbau` die Hermes-Installation auf `hermes plugins install` berichtigt.

### Added
- Abschalten eines Hormons („auf null“) als geprüfter Ablauf: Grundwert 0,00 und Hormon aus den Deltas aller Lagen.
- Zuordnung Hormon-Regler → Paket und Weg für weitere Hormone aus dem Forschungs-Katalog.
- `plugin.json` im Format Agent Plugins 1.0.0 für Codex und Hermes, `scripts/pakete.sh`, `tests/check.py`.

## [0.2.0] – 2026-12-20

- Ein Plugin mit Agent und sechs Skills (nur als Datei verteilt).

## [0.1.0] – 2026-12-19

- Agent `hormon-berater` als einzelnes Plugin.
