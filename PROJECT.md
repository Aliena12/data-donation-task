# PROJECT.md

## Nutzung der Repo-Map

Dieses Projekt ist ein pnpm-Monorepo (`pnpm-workspace.yaml`, Workspace-Glob `packages/*`).
Die Repo-Struktur gliedert sich in drei Hauptpakete:

- `packages/python/` — Python-Extraktionscode (läuft per Pyodide im Browser-Worker)
- `packages/feldspar/` — Workflow-UI-Framework (Fork von eyra/feldspar, React + Rollup)
- `packages/data-collector/` — Host-App / Dev-Server mit Custom-UI-Komponenten (React + Vite)

Hinweis: Der `tree`-Befehl lieferte bei der letzten Ausführung einen Fehler
(`/run: Is a directory`); die Struktur hier basiert auf den gesichteten Dateien
(README, CHANGELOG, package.json-Dateien, pyproject.toml, scripts/, port/-Module).

## Stichprobe wichtiger Dateien (package.json / README)

- **Zweck:** Port — ein Data-Donation-Frontend (Fork von Feldspar), das Teilnehmende
  durch den Prozess der Datenspende für wissenschaftliche Forschung führt
  (Upload → Validierung → Extraktion → Consent → Donation). Wird zusammen mit der
  Next-Plattform von Eyra genutzt.
- **Architektur:**
  - *Frontend:* `packages/feldspar` (UI-Framework, Rollup-Build, exportiert als
    ESM-Bundle + `styles.css`, Peer-Dependencies React 19.2) und
    `packages/data-collector` (Host-App, Vite 8, Tailwind CSS v4, React 19,
    Recharts, d3-cloud für Visualisierungen).
  - *Backend/Extraktion:* `packages/python` — Python >= 3.11, pandas ^2.3, Poetry.
    Plattformmodule unter `port/platforms/`, generierte UI-Konfigurationen unter
    `port/configs/`. Der Python-Code läuft per Pyodide im Browser-Worker; das
    Wheel wird beim Build nach `packages/data-collector/public` kopiert.
  - *Packages:* pnpm-Workspace; `@eyra/feldspar` wird von `@eyra/data-collector`
    als Workspace-Dependency (`workspace:*`) konsumiert.
- **Wichtigste Befehle:** siehe Abschnitt „Wichtige Befehle".

## Ziel

Teilnehmenden einen sicheren, geführten Data-Donation-Flow bieten: Datei-Upload,
Validierung des DDP (Data Donation Package), Extraktion relevanter Daten,
Review durch die Teilnehmenden (Consent-Form) und finale Spende an die
Forschungsplattform. Forscher:innen sollen neue Plattformen mit minimalem
Aufwand hinzufügen können (Template: `packages/python/port/platforms/example.py`).

## Aktueller Status

- Version v3.0.0 (2026-07-16) released; siehe `CHANGELOG.md`.
- Plattform-Extraktion ist config-getrieben: jede Plattform hat eine
  `configs/<platform>_config.json` (Titel, Spalten-Header, Visualisierungen),
  generiert aus Docstring-Metadaten (`pnpm generate-config`). Nur
  `example_config.json` ist committed; der Generator überschreibt bestehende
  Dateien nicht.
- `script.py` ist ein fester Orchestrator, der `port.platforms.<platform>` über
  die Pflicht-Umgebungsvariable `VITE_PLATFORM` lädt und die Config vor dem
  Import validiert (`validate_or_raise`).
- Upload-Pipeline streamt `PayloadFile` end-to-end (kein Materialisieren auf
  Disk, ADR-0026); `validate_zip` und `ZipArchiveReader` nehmen einen
  `SeekableBinaryReader` (`archive=`-Keyword statt Pfad).
- Unterstützte Plattformen: LinkedIn, Instagram, Facebook, YouTube, TikTok,
  Netflix, ChatGPT, WhatsApp, X, Chrome — plus `example` als Template.
- TikTok-TXT-Parser, `SafeData`-Helper (noch nicht von Built-in-Plattformen
  genutzt), Extractor-Integrationstest-Framework (`tests/ddp/`, git-ignored)
  vorhanden.
- Playwright-e2e-Suite läuft wieder (Fixture + Spec in v3.0.0 überholt).

## Architektur

```
packages/
  python/         Python-Extraktion (Pyodide im Browser-Worker)
    port/
      platforms/  Ein Modul pro Plattform (FlowBuilder-Subklasse,
                  DDP_CATEGORIES, Extractor-Funktionen, process(session_id))
      configs/    Generierte UI-Konfigurationen (nur example_config.json
                  committed)
      helpers/    ZipArchiveReader, validate, flow_builder, safe_data,
                  table_extractor, uploads
      api/        Props-Typen (props.py, d3i_props.py)
  feldspar/       UI-Framework (upstream Eyra), Rollup-Build, ESM + styles.css
  data-collector/ Host-App / Dev-Server, Vite, Tailwind v4, Custom-UI-Komponenten
```

Plattform-Flow (pro Plattform, `FlowBuilder`-Subklasse):
1. File-Prompt → Teilnehmende laden DDP-Zip hoch
2. Validierung → DDP-Kategorie-Erkennung via `DDP_CATEGORIES`
3. Extraktion → `ZipArchiveReader` liest Dateien aus gecachtem Archiv-Inventar;
   config-getrieben via `table_extractor.py` (`TableConfig`, `run_extraction`)
4. Consent → Teilnehmende prüfen extrahierte Tabellen
5. Donation → Daten gehen an die Host-Plattform
   (Donation-Key: `{session_id}-{platform_name}`)

Architekturentscheidungen: `docs/decisions/` (flaches, chronologisches Format,
verwaltet vom `adg`-Tool).

## Konventionen

- **Sprachen/Stack:** TypeScript (Frontend, TS 6 in feldspar, ^5.8/^6 im
  Workspace), Python >= 3.11 (Extraktion). React 19.2, Tailwind CSS v4.
- **Python:** Black mit `line-length = 120` (`pyproject.toml`); pytest für
  Tests, Pyright für Typchecks (`pyrightconfig.json`).
- **Plattformmodule:** Standard-Deklaration — Docstring-Metadaten,
  `DDP_CATEGORIES`, FlowBuilder-Subklasse mit `validate_file()` /
  `extract_data()`, `process(session_id)`. Extractor-Funktionen tragen ihre
  Table-Config als JSON-Block (`Table config::`) im Docstring.
- **Configs:** generiert via `pnpm generate-config <platform>`, danach manuell
  editierbar; der Generator überschreibt bestehende Dateien nicht.
- **PII-Logging:** Host-sichtbare Log-Milestones nur über explizite
  `CommandSystemLog`-Yields (`ph.emit_log`); lokale Logger für Diagnostik.
  `SafeData.get_errors()` kann Datenwerte enthalten — niemals in Host-Logs
  (ADR-0022/0023).
- **Streaming-Invariante:** Uploads niemals auf Disk materialisieren; file-like
  Reader durchreichen (ADR-0026, `archive=`-Keyword statt Pfad).
- **Versionierung:** Semantic Versioning ab v2.0.0; Changelog-Einträge pro
  Release inkl. Migrationsnotizen für Downstream-Forks. Releases per Tag-Push
  (`v*`).
- **Git-Hooks:** Husky (`prepare`-Script).

## Wichtige Befehle

| Befehl | Beschreibung |
|---|---|
| `pnpm install` | Node-Dependencies installieren |
| `cd packages/python && poetry install` | Python-Dependencies installieren |
| `pnpm doctor` | Umgebungscheck (13 Checks) |
| `VITE_PLATFORM=<platform> pnpm start` | Dev-Server mit Hot Reload (localhost:3000); baut Wheel + feldspar, startet nodemon-Watch |
| `pnpm test` / `pnpm test:py` | Python-Tests (pytest via `scripts/py-run.sh`) |
| `pnpm test:py -- tests/test_x.py -q` | Spezifische Tests ausführen |
| `pnpm typecheck:py` | Pyright-Typcheck |
| `pnpm verify:py` | Tests + Typcheck |
| `pnpm generate-config <platform>` | Config aus Extractor-Docstrings generieren |
| `pnpm run build` | Produktionsbuild (Wheel + feldspar + data-collector) |
| `pnpm release` | Release-Zips, eines pro Plattform (auto-discovered aus `configs/`) |
| `VITE_PLATFORM=<platform> pnpm release` | Release-Zip für eine einzelne Plattform |
| `pnpm test:e2e` | Playwright-End-to-End-Tests (`:ui` / `:debug` / `:report` Varianten) |
| `pnpm clean` | Alle Packages + node_modules aufräumen |

## Bekannte Probleme

- **React 19.2 / iOS-Speicher:** Consent-Seiten mit sehr großen Tabellen
  erhöhen den Peak-Browser-Speicher um ~200 MB (gemessen ~1.020 MB vs.
  ~824 MB bei 65k-Zeilen-DDP). WebKit beendet Pages ab ~1–1,5 GB — Vorsicht
  bei sehr großen Tabellen für iOS-Teilnehmende. Mitigation (Trimming der
  Visualizer-Worker-Payloads) geplant.
- CI typcheckt Python noch nicht (Pyright nur lokal).
- `SafeData` ist verfügbar, aber von Built-in-Plattformen noch nicht im Einsatz.

## Unbekanntes (TODO)

- [ ] Details zu `docs/decisions/` (ADR-Inhalt) — nur über README/CHANGELOG
  erschlossen, ADR-Dateien selbst nicht gesichtet.
- [ ] Implementierungsdetails der Consent-Form-Komponente
  (`packages/data-collector/src/components/consent_form/`) — Dateien nicht
  gesichtet; relevant für die geplante Funktion „Spalten löschen".
- [ ] Zustand der e2e-Test-Abdeckung pro Plattform (nur ChatGPT-Extractor-
  Integrationstest explizit erwähnt).
- [ ] Deployment-/Hosting-Setup (Next-Integration jenseits der
  README-Erwähnung).
- [ ] Repo-Struktur via `tree` verifizieren (letzter Aufruf schlug fehl:
  `/run: Is a directory` — vermutlich falsch aufgerufen, z. B.
  `tree -L 3 -I 'node_modules|dist|data' --dirsfirst` ohne `/run`-Präfix).
