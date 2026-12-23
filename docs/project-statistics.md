# Projektstatistik / Project Statistics — tvision

> **Lebendiges Dokument / Living document** — nach jedem abgeschlossenen Feature,
> jeder Spec-Kit-Phase und auf explizite Anfrage aktualisieren.
>
> *Update after every completed feature, Spec-Kit phase, or on explicit request.*

---

## Fortschreibungsprotokoll / Update Log

Ältester Eintrag oben, neuester Eintrag unten.
*Oldest entry at top, newest entry at bottom.*

| Datum / Date | Phase / Branch | Aktivtage ges. | Zeilen ges. | Commits ges. | Hauptarbeitspakete / Main Work Packages |
|---|---|---:|---:|---:|---|
| 2026-08-09 | 0 — Bootstrap | 1 | — | 1 | Documentation Impact `UpdateRequired`: Level-2-Governance, C++14/CMake-Kontext, begruendete Nicht-MSL-Ausnahme, Zwölfer-Presetprofil und Wartungspaket via `bootstrap-project`; bestehende Upstream-README und Produktquellen bleiben unverändert. |
| 2026-08-11 | Cross-platform development guide | 26 | 202979 | 53 | Documentation Impact `UpdateRequired`: ausfuehrliche bilinguale Anleitung fuer CLion, CMake-Kommandozeile und VS Code Light unter macOS, Windows und Linux; macOS Develop-First, reproduzierbares FetchContent-Pinning und 8-GB-/Small-Disk-Profil. |
| 2026-08-11 | Stand-alone tvision calculator | 26 | 204194 | 54 | Documentation Impact `UpdateRequired`: kopierbares Calculator-CMake-Projekt mit gepinntem FetchContent, getrennter Rechen-Engine, tastaturbedienbarer TUI, CTest und dauerhaftem macOS-/Linux-/Windows-Matrixjob. |
| 2026-08-12 | Visual Studio Community 2022/2026 | 27 | 205024 | 55 | Documentation Impact `UpdateRequired`: bilinguale Windows-Voll-IDE-Anleitung, generatorneutrale Presets, lokale Side-by-Side-Auswahl und dauerhafte Calculator-Build-/CTest-Nachweise fuer VS 2022/v143 und VS 2026/v145. |
| 2026-08-12 | gitignore.io IDE and tool baseline | 27 | 205680 | 55 | Documentation Impact `NoUpdateRequired`: Root-`.gitignore` um den unveraenderten gitignore.io-Block fuer den bestaetigten C++-/CMake-/IDE-/Drei-OS-Stack ergaenzt; Produkt-, Build- und Bedienungsdokumentation bleibt sachlich unveraendert. |
| 2026-08-17 | Open Watcom DOS/DPMI intake authoring | 29 | 220447 | 61 | Documentation Impact `UpdateRequired`: zweistufige, nachgelagerte Authoring-Serie aus Machbarkeitspruefung und bedingter CI-Migration mit Schema-2.0-Receipts, offizieller Lizenz-/Release-Provenienz und unveraenderter aktiver Sequencing-Serie. |

---

| 2026-09-13 | Intake-Lifecycle-Preset-Rollout / Intake lifecycle preset rollout | N/A | N/A | N/A | Vorhandene Authoring-/Review-/Sequencing-Presets auf 0.3.2/0.2.2/0.2.4 aktualisiert; optionale Profile und Dokumentation nachgefuehrt. Pruefnachweise in docs/maintenance/intake-lifecycle-fleet-rollout.json. / Update existing presets and profile references; preserve other presets and project extensions. |
| 2026-09-13 | Mermaid und Abschlussberichte | N/A | N/A | N/A | Neue textbasierte Diagrammregel, Berichtsvorlage, Agent-Paritaet und versionierte Governance; kein Produktcode. / Text-first diagram and completion-report governance; no product code. |

| 2026-09-19 | Statistik-/Assurance-Rollout / Statistics and assurance rollout | N/A | N/A | N/A | Assurance v0.1.3 und Statistik v0.1.0; getrennte Projekttransparenz, Legacy 80/80 unveraendert, keine Produkt- oder Freigabeaenderung. / Separate transparency, unchanged references, no product or acceptance changes. |

## Gesamtstand des Repositories / Repository Snapshot

Stand / As of: 2026-08-09 — *Erste Einträge nach dem initialen Arbeitspaket eintragen.*

| Kategorie / Category | Dateien / Files | Zeilen / Lines | Anteil / Share |
|---|---:|---:|---:|
| Produktionscode / Production code | — | — | — |
| Tests / Tests | — | — | — |
| Dokumentation / Documentation (.md) | — | — | — |
| **Gesamt / Total** | — | — | — |

---

### 2026-09-19 - OpenCode-Pfadmigration / OpenCode path migration

41 Befehlsdateien unter `.opencode/command/` vereinheitlicht; Inhalte
hashgeprüft, Manifestpfade und Ignore-Regeln angepasst. Drei Paritätstests
bestanden. Documentation Impact: UpdateRequired.
[Nachweis / Evidence](maintenance/opencode-path-migration-20260919.md).

*Migrated 41 commands to the singular path with hash verification,
manifest and ignore alignment. Three parity tests passed.*

## Statistikprofil-1-Archiv / Statistics Profile 1 Archive
*Wird nach dem ersten dokumentierten Arbeitspaket befüllt.*
*To be filled after the first documented work package.*

| Kennzahl / Metric | Verdichteter Gesamtblick / Condensed Overview |
|---|---:|
| Artefaktbasis gesamt | — |
| Beobachtbarer Projektzeitraum | 2026-08-09 bis — |
| Sichtbare Git-Aktivtage | — |
| Repo-weiter Speedup gg. 80-Zeilen-Referenz | — |
| Repo-weiter Speedup gg. Thorsten-Referenz | — |

## Dokumentationsauswirkung / Documentation Impact

Die im Fortschreibungsprotokoll erfasste Entscheidung `UpdateRequired` gilt
für das jeweilige Arbeitspaket.

*The `UpdateRequired` decision recorded in each update-log entry applies to
that work package.*

- Quelle und Owner / Source and owner: Benutzerauftrag und Level-0-Flottenmanifest; Owner Thorsten Hindermann.
- Betroffene Dokumente / Affected documents: erhaltene Upstream-`README.md`, `constitution.md`, gemeinsame Agenten-Guidance, Skriptreferenz, Wartungs- und Preset-Dokumentation.
- Zielgruppen und Leserpfad / Audiences and reader path: C++-/CLion-Nutzende und KI-Agenten starten in `README.md`, wechseln zu `constitution.md` und folgen für Automationen `docs/scripts/`.
- Kanonische Quelle, Navigation und Dokumentklasse / Canonical source, navigation, and document class: `home-baseline-source` für Governance, `hindermath/tvision` für den Fork; verteilte Level-2-Governance mit bilingualer DE/EN-Führung.
- Plattform- und Beispielnachweis / Platform and example evidence: macOS/Darwin, Bash-Vorschau und produktiver Lauf, C++14/CMake-Kontext sowie zwölf Presets exakt gegen die Matrix geprüft.
- Distribution und Home-Sync / Distribution and home sync: repository distribution; kein zusätzlicher Home-Sync erforderlich.
- Re-Evaluation / Re-evaluation: bei Änderung von C++-ABI-/Plattformzielen, Nicht-MSL-Begründung, Presetprofil oder Wartungspaket.

### Cross-platform development guide 2026-08-11

- Quelle und Owner / Source and owner: Benutzerauftrag, lokale CMake-Zieldefinitionen und native macOS-Validierung; Owner Thorsten Hindermann.
- Betroffene Dokumente / Affected documents: `docs/clion-cross-platform-tvision-development.md` und dieses Statistik-Ledger.
- Zielgruppen und Leserpfad / Audiences and reader path: Entwickler waehlen CLion, CMake-Kommandozeile oder VS Code Light und bauen danach denselben gepinnten Fork-Stand nativ auf macOS, Windows und Linux.
- Kanonische Quelle, Navigation und Dokumentklasse / Canonical source, navigation, and document class: Level-2-CMake-Code als technische Quelle; bilingualer Entwicklerguide unter `docs/`.
- Plattform- und Beispielnachweis / Platform and example evidence: CMake-Preset-Schema, AppleClang-FetchContent-Build und interaktiver TUI-Start auf dem 8-GB-Develop-First-Mac; Windows und Linux bleiben native Kontrollschritte.
- Distribution und Home-Sync / Distribution and home sync: repository-spezifische Quellcode-Abhaengigkeit ueber FetchContent; kein Home-Sync.
- Re-Evaluation / Re-evaluation: bei Aenderung von tvision-CMake-Zielen, Plattformen, CMake Presets, CLion oder den Microsoft-Erweiterungen C/C++ und CMake Tools.

### Stand-alone tvision calculator 2026-08-11

- Quelle und Owner / Source and owner: Benutzerauftrag, `tvision::tvision`-Ziel und ausfuehrbares Calculator-Verhalten; Owner Thorsten Hindermann.
- Betroffene Dokumente / Affected documents: `docs/clion-cross-platform-tvision-development.md`, `docs/examples/tvision-calculator/`, `.github/workflows/cmake.yml` und dieses Statistik-Ledger.
- Zielgruppen und Leserpfad / Audiences and reader path: Entwickler legen ein eigenes Verzeichnis an oder kopieren das Referenzprojekt, konfigurieren den gepinnten Fork und bauen, testen sowie starten den Calculator mit CMake, CLion oder VS Code.
- Kanonische Quelle, Navigation und Dokumentklasse / Canonical source, navigation, and document class: Calculator-Quellcode und CMake-Vertrag unter `docs/examples/tvision-calculator/`; der bilinguale Entwicklerguide verlinkt den Einstieg.
- Plattform- und Beispielnachweis / Platform and example evidence: lokaler AppleClang-Build, CTest, Remote-FetchContent und interaktiver PTY-Start sowie dauerhafter Calculator-Matrixjob fuer macOS, Linux und Windows.
- Distribution und Home-Sync / Distribution and home sync: eigenstaendige repository-spezifische Quellcode-Abhaengigkeit ueber gepinntes FetchContent; kein Home-Sync und keine Binaerdistribution.
- Re-Evaluation / Re-evaluation: bei Aenderung von Calculator-Verhalten, tvision-CMake-Ziel, FetchContent-Pin, Presets, Host-Toolchains oder Drei-OS-Matrix.

### Visual Studio Community 2022/2026 2026-08-12

- Quelle und Owner / Source and owner: Benutzerauftrag, offizielle Microsoft- und CMake-Generatorvertraege sowie Calculator-CMake-Ziel; Owner Thorsten Hindermann.
- Betroffene Dokumente / Affected documents: `docs/clion-cross-platform-tvision-development.md`, `docs/examples/tvision-calculator/`, `.github/workflows/cmake.yml` und dieses Statistik-Ledger.
- Zielgruppen und Leserpfad / Audiences and reader path: Windows-Entwickler waehlen Community 2022/v143 oder 2026/v145, oeffnen das vorhandene CMake-Projekt, bauen und testen den gepinnten Fork und pruefen die TUI in einem echten Terminal.
- Kanonische Quelle, Navigation und Dokumentklasse / Canonical source, navigation, and document class: generatorneutrale Projekt-Presets und CMake-Ziele bleiben kanonisch; maschinenbezogene Visual-Studio-Auswahl liegt nur in ignorierten User-Presets.
- Plattform- und Beispielnachweis / Platform and example evidence: lokaler generatorneutraler AppleClang-Build mit CTest sowie dauerhafte Windows-Runner fuer `Visual Studio 17 2022`/`v143` und `Visual Studio 18 2026`/`v145` mit expliziter Cache-Evidenz.
- Distribution und Home-Sync / Distribution and home sync: unveraenderte repository-spezifische Quellcode-Abhaengigkeit ueber gepinntes FetchContent; keine Solution-, Projekt-, Binaer- oder Home-Sync-Distribution.
- Re-Evaluation / Re-evaluation: bei Aenderung von Visual-Studio-Systemanforderungen, Community-Lizenz, MSVC-Toolsets, CMake-Generatornamen, Runner-Labels oder Preset-Schema.

### gitignore.io IDE and tool baseline 2026-08-12

- Quelle und Owner / Source and owner: Benutzerauftrag und kombinierte Live-Ausgabe der gitignore.io/Toptal-API; Owner Thorsten Hindermann.
- Gepruefter Dokumentationsbereich / Reviewed documentation area: Root-`.gitignore`, `.gitattributes`, die Ignore-Beispiele im plattformuebergreifenden Entwicklerguide und die Calculator-Dokumentation; bestehende Aussagen bleiben korrekt.
- Zielgruppen und Leserpfad / Audiences and reader path: Entwickler verwenden weiterhin die dokumentierten CMake-, CLion-, VS-Code-, Visual-Studio- und Xcode-Wege; lokale IDE-, Build- und Betriebssystemartefakte werden automatisch ausgeschlossen.
- Kanonische Quelle, Navigation und Dokumentklasse / Canonical source, navigation, and document class: Root-`.gitignore` als Level-2-Vertrag mit einem unveraenderten, quellenmarkierten Generatorblock; keine Navigationsaenderung.
- Plattform- und Beispielnachweis / Platform and example evidence: kombinierte Vorlagen fuer C++, CMake, Ninja, CLion, VS Code, Visual Studio, Xcode, macOS, Linux und Windows, repraesentative `git check-ignore`-Pruefungen einschliesslich verschachtelter CLion-/VS-Code-Zustaende sowie eine pfadspezifische Git-Whitespace-Ausnahme fuer die erforderlichen Finder-Icon-CR-Bytes.
- Distribution und Home-Sync / Distribution and home sync: repository-spezifische Quellkonfiguration; kein Home-Sync und keine Aenderung der Bibliotheksdistribution.
- Re-Evaluation / Re-evaluation: bei Aenderung des primaeren IDE-/Build-Stacks, der gitignore.io-Vorlagen oder der Level-2-Allowlist.

### Open Watcom DOS/DPMI intake authoring 2026-08-17

- Quelle und Owner / Source and owner: genehmigter Intake-Series-Vorschlag, aktueller BCC32-/DPMI32-Workflow, Borland-DOS32-Makefiles sowie offizielle Open-Watcom-Lizenz- und Release-Snapshots; Owner Thorsten Hindermann.
- Betroffene Dokumente / Affected documents: zwei neue Intakes, deren Schema-2.0-Receipts und Authoring-Serie, `Lastenheft_Abarbeitungsreihenfolge.md` sowie dieses Statistik-Ledger.
- Zielgruppen und Leserpfad / Audiences and reader path: Maintainer sowie Build-/CI-Verantwortliche beginnen in der sichtbaren Reihenfolge, pruefen zuerst die Machbarkeit und duerfen die bedingte Migration nur nach dokumentiertem `Go` betrachten.
- Kanonische Quelle, Navigation und Dokumentklasse / Canonical source, navigation, and document class: die hashgebundene Authoring-Serie unter `specs/intake-authoring-series/tvision-open-watcom-dos-dpmi-port/`; aktiver semantischer Intake-Vertrag mit nachgelagertem Reader Path.
- Sprachpartner und A11Y / Language partners and accessibility: kurze Dokumente enthalten Deutsch zuerst und Englisch danach, CEFR B2, erklaeren Fachbegriffe und stellen Reihenfolge, Status, Blocker und naechste Aktion textorientiert dar; keine getrennten Sprachpartner.
- Plattform- und Beispielnachweis / Platform and example evidence: Windows-BCC32-/DPMI32-Workflow, DOS32-Bibliotheksbuild sowie TVDemo-, TVEdit- und TVHC-Makefiles sind hashgebundene Quellen; diese Authoring-Aenderung fuehrt noch keinen Build oder CI-Cutover aus.
- Distribution und Home-Sync / Distribution and home sync: repository-spezifische `sourceOnly`-Artefakte; kein Home-Sync, keine Toolchain- oder Binaerdistribution.
- Re-Evaluation / Re-evaluation: beim Abschluss der aktiven Beispiel-/Dokumentationsserie, Drift offizieller Open-Watcom-Snapshots oder ausdruecklichem Auftrag fuer Review beziehungsweise operative Sequenzierung.

### 2026-11-03 - Dependabot-Wartung / Dependabot maintenance

DE: Branch `codex/dependabot-maintenance-20261103`, Arbeitsfenster 2026-11-03.
Repository-spezifische Versions-/Sicherheitsgruppen und zweisprachige
Wartungshinweise ergaenzt. Kein Produktions- oder Testcode geaendert;
Konfigurations-/Dokumentationsumfang ist im PR-Diff belegt. Profil 2 wird
aus der committed Inhaltsrevision gerendert; bestehende Referenzen bleiben.
YAML/Schema, Manifestabdeckung, Policy, Dokumentation, Liefermenge und
Secret-Scan bestanden. Hosted-Checks werden am PR verfolgt. Keine Pakete
aktualisiert; Git-basierte Statistik misst keine KI-Zeitersparnis.

EN: Branch `codex/dependabot-maintenance-20261103`, work window 2026-11-03.
Adds repository-specific version/security groups and bilingual maintenance
guidance. No production or test code changed; the PR diff records the exact
configuration/documentation scope. Profile 2 is rendered from the committed
content revision with existing references. YAML/schema, manifest coverage,
policy, documentation, delivery scope and secret scan passed. Hosted checks
are tracked on the PR. No packages updated; Git statistics do not measure
AI time savings.

### 2026-11-09 - Dependabot PR #31 / Dependabot maintenance

DE: Branch codex/dependabot-repair-20261109-tvision--31; sichtbares Wartungsfenster 09.11.2026, keine
Stoppuhrmessung. chore(deps): bump astral-sh/setup-uv from 6.8.0 to 10.3.3. Dokumentationsentscheidung: UpdateRequired
fuer die technische Aenderung; GeneratedUpdate fuer beide vorhandenen
Statistikprofile. Bestehende Referenzwerte bleiben erhalten. Die beobachtete
Liefermenge ist keine Messung von Lernleistung oder KI-Zeitersparnis.
Aktuelle Head-/Plattform-Pruefungen sind vor dem Merge erforderlich.
Owner: Repository-Maintainer; Source-only, kein Home-Sync.

EN: Branch codex/dependabot-repair-20261109-tvision--31; observable maintenance window 9 November 2026,
not stopwatch time. chore(deps): bump astral-sh/setup-uv from 6.8.0 to 10.3.3. Documentation impact: UpdateRequired for
the technical change; GeneratedUpdate for the existing statistics profiles.
Existing references remain unchanged. Delivery volume is not a measurement
of learning outcomes or AI time savings. Current head/platform checks are
required before merge. Owner: repository maintainer; source-only, no Home sync.
### 2026-11-12 — Sicherheitsrichtlinie / Security policy

DE: Genehmigte Sicherheitsrichtlinie DE zuerst/EN danach auf CEFR-B2-Niveau
harmonisiert, projektspezifische Grenzen und bestehende Reaktionsziele erhalten.
Private Advisory-Links und Sprach-/Überschriftenstruktur geprüft.
Documentation Impact: UpdateRequired; Nachweis unter
`docs/documentation-impact/security-policy-2026-11-12.json`.
Keine Produktlogik geändert; CodeQL unter Tools wird nach Lieferung separat
eingerichtet. Keine AI-Scan-Aktivierung oder neue praktische A11Y-Abnahme.

EN: Harmonised the approved German-first/English-second security policy at
CEFR B2, preserving project boundaries and existing response targets. Checked
private advisory links, language boundaries and heading structure.
Documentation Impact: UpdateRequired; see the evidence path above.
No product logic changed; CodeQL under Tools is configured separately after
delivery. No AI Scan activation or new practical accessibility acceptance.

### 2026-11-13 — Gemeinsame Preset-Sicherheitswartung / Shared preset security maintenance

Vierzehn veroeffentlichte Patch-Releases sind ueber echte Quellen- und Installationsbindungen uebernommen. Gemeinsame Workflow-Rechte sind explizit begrenzt; Produktlogik und Lifecycle bleiben unveraendert. Offene CodeQL-Belegluecken bleiben offen, ohne automatische Alert-Verwerfung.

Fourteen published patches are recorded through real source and installed bindings. Shared workflow permissions are explicitly restricted; product logic and lifecycle remain unchanged. Open CodeQL evidence gaps remain open without automatic alert dismissal.

Documentation Impact: UpdateRequired; [Wartungsnachweis / maintenance evidence](maintenance/shared-security-rollout-2026-11-13.md).

### 2026-11-13 — Intake Authoring 0.3.14 / Intake-Authoring-Folgekorrektur

DE: Die geprüfte Patch-Version 0.3.14 ergänzt den Sicherheitsrollout; Quellen- und Installationsbindungen sowie kompatible Nachweise bleiben getrennt nachvollziehbar. Keine neue Produktfunktion oder menschliche Sicherheitsabnahme.

EN: Verified patch 0.3.14 supplements the security rollout; source, installation and compatible evidence remain separately traceable. No new product feature or human security acceptance.

Documentation Impact: UpdateRequired; [Nachweis / evidence](maintenance/shared-security-rollout-2026-11-13.md).

### 2026-11-13 — npm-Agent-Proben begrenzt / Bound npm agent probes

DE: Die verteilten Wartungsskripte begrenzen npm-Agent-Proben vor der Ausfuehrung. TinyPl0 behaelt seine ausdrueckliche Freigabe fuer alternative Registries. Es wird kein Spec-Kit-Lauf hinzugezaehlt.

EN: Distributed maintenance scripts bound npm agent probes before execution. TinyPl0 retains its explicit opt-in for alternate registries. No Spec Kit run is added.

Documentation Impact: UpdateRequired; [Nachweis / evidence](maintenance/shared-security-rollout-2026-11-13.md).

### 2026-11-13 — Vollstaendiger Preset-Payload / Complete preset payload

DE: Sechs durch die Ignore-Regel ausgelassene, unveraenderte Release-Logs sind nun getrackt; der vorhandene Installations-Lock bindet alle 117 Dateien. Kein neuer Spec-Kit-Lauf.

EN: Six unchanged release logs previously omitted by the ignore rule are now tracked; the existing installed-state lock binds all 117 files. No new Spec Kit run.

Documentation Impact: UpdateRequired; [Nachweis / evidence](maintenance/shared-security-rollout-2026-11-13.md).

+### 2026-11-13 — npm-Cachepfad gebunden / Bound npm cache path

DE: Die verteilte Speicherwartung liest den tatsächlich konfigurierten
npm-Cachepfad, prüft ihn innerhalb des Home-Verzeichnisses und bindet genau
diesen Pfad an verify und clean. Eine abweichende Projekt-.npmrc kann die
spätere Bereinigung nicht mehr umleiten. Kein Spec-Kit-Lauf wird ergänzt.

EN: Distributed storage maintenance reads npm's effective cache path, checks
it inside home, and binds that exact path to verify and clean. A different
project .npmrc path can no longer redirect the later cleanup. No Spec Kit run
is added.

Documentation Impact: UpdateRequired; [Nachweis / evidence](documentation-impact/npm-cache-boundary-2026-11-13.json).
## Gesamtstatistik / Overall Statistics

<!-- project-statistics-v2:begin -->

Profil 2 verwendet Git-getrackte Textdateien und sichtbare Git-Aktivitaet. Die Werte beschreiben Lieferdichte, keine persoenliche Arbeitszeit.

*Profile 2 uses Git-tracked text files and visible Git activity. The values describe delivery density, not personal working time.*

| Kennzahl / Metric | Wert / Value |
|---|---:|
| Textbasis / Text base | 296616 lines |
| Textdateien / Text files | 1994 |
| Beobachtbarer Zeitraum / Observable period | 2025-12-28..2026-12-22 |
| Aktivtage / Active days | 44 |
| Relevante Commits / Relevant commits | 116 |
| Zeilen je Aktivtag / Lines per active day | 6741.3 |
| Peak-Tag im Fenster / Peak day in window | 2026-08-09 / 133528 |
| Peak-Woche im Fenster / Peak week in window | 2026-08-09 / 153139 |
| Laengste Serie / Longest streak | 9 days |
| Speedup vs. 80 lines/day | 84.3x |
| Speedup vs. 80 lines/day | 84.3x |
| Methodik / Methodology | v2; source `c329f225e58a` |

### Artefaktmix / Artifact Mix

```text
Produktiv / Production          [####................]  20.4% | 60557
Tests                           [#...................]   4.8% | 14222
Dokumentation / Documentation   [###########.........]  53.5% | 158606
Skripte / Scripts               [####................]  17.6% | 52317
Konfiguration / Configuration   [#...................]   2.8% | 8178
Daten und Medien / Data and media [....................]   0.0% | 0
Sonstiger Text / Other text     [#...................]   0.9% | 2736
```

Die Balken teilen die aktuelle getrackte Textbasis in stabile Kategorien. Prozent und Zeilenwert sind die genaue, textorientierte Aussage.

*The bars split the current tracked text base into stable categories. Percentages and line counts provide the exact text-first result.*

### Tagesaktivitaet / Daily Activity

```text
Wochen / Weeks 01..26 | 2025-12-28..2026-06-27
So/Su  0 0 1 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 2 0 0 0 0 0 0
Mo/Mo  3 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0
Di/Tu  0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 1 0 0 0 0 0 0
Mi/We  0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0
Do/Th  0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0
Fr/Fr  0 0 0 0 0 0 0 0 0 0 0 0 1 0 0 0 0 0 0 0 0 0 0 0 0 0
Sa/Sa  0 0 0 0 0 0 0 0 0 0 0 0 0 1 0 0 0 0 0 0 0 0 0 0 0 0
```

```text
Wochen / Weeks 27..52 | 2026-06-28..2026-12-26
So/Su  0 0 0 0 0 0 4 4 0 0 0 4 4 0 0 0 0 0 0 0 0 0 0 0 0 0
Mo/Mo  0 4 0 0 0 0 2 3 0 0 0 0 0 0 0 0 0 0 0 2 0 1 0 1 0 0
Di/Tu  0 0 0 0 0 0 4 0 0 2 0 0 0 0 0 0 0 0 3 0 0 0 0 0 0 1
Mi/We  0 0 0 0 0 0 4 2 2 0 0 0 0 0 0 0 1 0 0 0 0 0 0 0 1 -
Do/Th  0 0 0 0 0 0 4 1 1 0 0 2 0 0 0 0 0 0 0 2 0 0 0 0 0 -
Fr/Fr  0 0 0 0 0 0 2 0 0 0 0 1 0 0 1 0 0 0 1 4 3 0 0 0 4 -
Sa/Sa  0 0 0 0 0 0 2 3 0 0 3 4 2 0 0 0 0 0 0 2 0 0 0 1 0 -
```

DE: 0 = keine Aenderung; 1 = 1..79; 2 = 80..399; 3 = 400..1599; 4 = 1600+ geaenderte Textzeilen; - = noch nicht abgelaufen.

*EN: 0 = no change; 1 = 1..79; 2 = 80..399; 3 = 400..1599; 4 = 1600+ changed text lines; - = not elapsed.*

### Wochenvolumen / Weekly Volume

```text
Wochen / Weeks 01..26 | 2025-12-28..2026-06-27
     cap 500 | . . . . . . . . . . . . . . . . . . . . . . . . . .
         417 | # . . . . . . . . . . . . . . . . . . . . . . . . .
         333 | # . . . . . . . . . . . . . . . . . . . . . . . . .
         250 | # . . . . . . . . . . . . . . . . . . . . . . . . .
         167 | # . . . . . . . . . . . . . . . . . . # . . . . . .
          83 | # . . . . . . . . . . . . . . . . . . # . . . . . .
           0 +-----------------------------------------------------
```

```text
Wochen / Weeks 27..52 | 2026-06-28..2026-12-26
  cap 200000 | . . . . . . . . . . . . . . . . . . . . . . . . . .
      166667 | . . . . . . . . . . . . . . . . . . . . . . . . . .
      133333 | . . . . . . # . . . . . . . . . . . . . . . . . . .
      100000 | . . . . . . # . . . . . . . . . . . . . . . . . . .
       66667 | . . . . . . # . . . . . . . . . . . . . . . . . . .
       33333 | . . . . . . # . . . . . . . . . . . . # . . . . . .
           0 +-----------------------------------------------------
```

Das Wochenvolumen zeigt Additionen plus Loeschungen. Es ist Aenderungsaktivitaet, nicht die aktuelle Groesse des Repositories.

*Weekly volume shows additions plus deletions. It represents change activity, not the current repository size.*

### Kumulative Entwicklung / Cumulative Development

```text
Wochen / Weeks 01..26 | 2025-12-28..2026-06-27
    cap 1000 | . . . . . . . . . . . . . . . . . . . . . . . . . .
         833 | . . . . . . . . . . . . . . . . . . . . . . . . . .
         667 | . . . . . . . . . . . . . . . . . . . # # # # # # #
         500 | . . # # # # # # # # # # # # # # # # # # # # # # # #
         333 | # # # # # # # # # # # # # # # # # # # # # # # # # #
         167 | # # # # # # # # # # # # # # # # # # # # # # # # # #
           0 +-----------------------------------------------------
```

```text
Wochen / Weeks 27..52 | 2026-06-28..2026-12-26
  cap 500000 | . . . . . . . . . . . . . . . . . . . . . . . . . .
      416667 | . . . . . . . . . . . . . . . . . . . . . . . . . .
      333333 | . . . . . . . . . . . . . . . . . . . . . . . . . .
      250000 | . . . . . . . . . . . . . . . . . . . . . . . . # #
      166667 | . . . . . . . . . . . # # # # # # # # # # # # # # #
       83333 | . . . . . . # # # # # # # # # # # # # # # # # # # #
           0 +-----------------------------------------------------
```

Die kumulative Kurve summiert nur das Brutto-Aenderungsvolumen im Fenster. Sie darf nicht als aktuelle Codebasis gelesen werden.

*The cumulative curve sums gross change volume within the window only. It must not be read as the current code base.*

### Monatsvolumen / Monthly Volume

```text
Last 12 calendar months
  cap 200000 | . . . . . . . . . . . .
      166667 | . . . . . . . . . . . .
      133333 | . . . . . . . # . . . .
      100000 | . . . . . . . # . . . .
       66667 | . . . . . . . # . . . .
       33333 | . . . . . . . # . . # .
           0 +-------------------------
```

Es liegen keine belastbaren Phasendaten vor. Deshalb zeigt dieses Diagramm Monate und erfindet keine Projektphasen.

*No reliable phase series is available. This chart therefore shows months and does not invent project phases.*

### Beschleunigungsfaktoren / Acceleration Factors

```text
Scale: 0..100x
80 lines/day       [#################...] 84.3x
80 lines/day       [#################...] 84.3x
```

Die Faktoren vergleichen sichtbare Lieferdichte mit den dokumentierten manuellen Referenzen. Sie messen keine Arbeitszeit.

*The factors compare visible delivery density with documented manual references. They do not measure working time.*

### Durchsatzvergleich / Throughput Comparison

```text
Scale: 0..10000 lines/day
Experienced manual [#...................] 80
Thorsten solo      [#...................] 80
Visible repository [#############.......] 6741.3
```

Die gemeinsame Skala vergleicht Referenzen und sichtbare Lieferdichte. Sie schreibt die Git-Aktivitaet keiner Person oder KI pauschal zu.

*The common scale compares references with visible delivery density. It does not attribute Git activity to a person or AI by default.*

### Textalternative / Text Alternative

DE: Das Fenster beginnt am 2025-12-28 und endet am 2026-12-22. Es enthaelt 44 aktive und 316 inaktive vergangene Tage. Peak-Tag: 2026-08-09 / 133528. Peak-Woche: 2026-08-09 / 153139. Laengste Serie: 9 Tage (2026-08-09..2026-08-17).

*EN: The window starts on 2025-12-28 and ends on 2026-12-22. It contains 44 active and 316 inactive elapsed days. Peak day: 2026-08-09 / 133528. Peak week: 2026-08-09 / 153139. Longest streak: 9 days (2026-08-09..2026-08-17).*

| Monat / Month | Geaenderte Textzeilen / Changed text lines |
|---|---:|
| 2026-01 | 34 |
| 2026-02 | 0 |
| 2026-03 | 2 |
| 2026-04 | 16 |
| 2026-05 | 190 |
| 2026-06 | 0 |
| 2026-07 | 2764 |
| 2026-08 | 157441 |
| 2026-09 | 21068 |
| 2026-10 | 12 |
| 2026-11 | 59723 |
| 2026-12 | 13310 |

<!-- project-statistics-v2:end -->
