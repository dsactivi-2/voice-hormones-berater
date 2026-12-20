# Prüfstand

Stand 2026-12-20, Plugin 0.5.1, gegen voice-hormones 0.3.1 (Commit 3f9d3ba), Python 3.13.

## Geprüft

| Was | Wie | Ergebnis |
|---|---|---|
| Befehle in den Skills | `liste`, `neu`, `pruefen`, `simulieren`, `tabellen` ausgeführt, wie sie dastehen | laufen |
| Namen in den Skills | jede genannte Funktion, Einstellung und jedes Profil im Paket-Code gesucht | vorhanden; nicht prüfbar waren zwei Hermes-Begriffe im Guide (`platform_toolsets`, `telegram`) |
| Zahlen der Dosierung | 23 Fälle mit der Engine nachgerechnet | stimmen, nach vier Korrekturen in 0.4.0 |
| Hormon auf null | Kopie von `stepsales_de`, drei Varianten | nur Grundwert 0 wirkt nicht; Grundwert 0 plus Deltas gestrichen wirkt |
| 16 Hormon-Blöcke im Profil, 11 auf null | Kopie von `stepsales_de` | `pruefen` OK, Simulation identisch zum Original |
| Lage streichen, Lage ergänzen | Kopie von `stepsales_de` | wirkt wie beschrieben; ohne `neutral` meldet `pruefen` einen Fehler |
| Rechenbeispiele der Recherche | fünf Folgen aus `docs/forschung/RECHERCHE.md` | stimmen, auch 103 Szenarien mit 21 Gegenproben |
| Tests des Pakets | `pytest` ohne die Dateien, die LiveKit brauchen | 58 bestanden |
| Manifeste, Frontmatter, Verweise | `tests/check.py` | OK |

## Nicht geprüft

| Was | Warum | Risiko |
|---|---|---|
| Installation in Claude Desktop | von der Bau-Umgebung aus nicht sichtbar | Upload könnte an einer Regel scheitern, die `tests/check.py` nicht kennt |
| Installation und Laden in Hermes | kein laufender Hermes | Format ist dem Plugin `voice-hormones` nachgebaut, nicht bestätigt |
| Codex | kein Marktplatz-Eintrag, nicht ausprobiert | unbekannt |
| Zwei Testdateien des Pakets (`test_controller.py`, `test_kit.py`) | brauchen `livekit-agents` | Zustellung der Hinweise hier nicht nachgewiesen |
| Wirkung im Gespräch | keine Telefonate, keine Live-Tests | Simulation zeigt das Profil, nicht den Klang |
| Die 31 Paper selbst | nicht neu gelesen; Grundlage ist die Verifikation vom 14.12.2026 | Fehler der Verifikation würden übernommen |
| Abstandsregel 0,10 zur Schwelle | Erfahrungsregel aus dem Paket-Guide | nicht gemessen |

## Bekannte Abweichungen

- Der Hormon-Regler zeigt ein anderes Modell als das Paket (siehe `docs/ENTSCHEIDUNGEN.md`, E7).
- Das Repo `dsactivi-2/voice-hormones` ist öffentlich lesbar; seine Doku nennt es privat.
