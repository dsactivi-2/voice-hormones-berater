# Changelog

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
