# PROJECT.md

## Ziel

Teilnehmenden einen sicheren, geführten Data-Donation-Flow bieten: Datei-Upload,
Validierung des DDP (Data Donation Package), Extraktion relevanter Daten,
Review durch die Teilnehmenden (Consent-Form) und finale Spende an die
Forschungsplattform. Forscher:innen sollen neue Plattformen mit minimalem
Aufwand hinzufügen können (Template: `packages/python/port/platforms/example.py`).

## Architektur

pnpm-Monorepo (`pnpm-workspace.yaml`, Workspace-Glob `packages/*`) mit drei
Hauptpaketen:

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

- *Frontend:* `packages/feldspar` (UI-Framework, Rollup-Build, exportiert als
  ESM-Bundle + `styles.css`, Peer-Dependencies React 19.2) und
  `packages/data-collector` (Host-App, Vite 8, Tailwind CSS v4, React 19,
  Recharts, d3-cloud für Visualisierungen).
- *Backend/Extraktion:* `packages/python` — Python >= 3.11, pandas ^2.3, Poetry.
  Der Python-Code läuft per Pyodide im Browser-Worker; das Wheel wird beim
  Build nach `packages/data-collector/public` kopiert.
- *Packages:* `@eyra/feldspar` wird von `@eyra/data-collector` als
  Workspace-Dependency (`workspace:*`) konsumiert.

Plattform-Flow (pro Plattform, `FlowBuilder`-Subklasse in
`port/helpers/flow_builder.py`):
1. File-Prompt → Teilnehmende laden DDP-Zip hoch (`PayloadFile`, Streaming
   via `AsyncFileAdapter`)
2. Safety-Check → Größenprüfung über JS-Metadaten
   (`uploads.check_payload_size`, kein Read)
3. Validierung → DDP-Kategorie-Erkennung via `DDP_CATEGORIES`
   (`validate.ValidateInput`); bei Invalidität Retry-Prompt
4. Extraktion → `ZipArchiveReader` liest Dateien aus gecachtem
   Archiv-Inventar; config-getrieben via `table_extractor.py`
   (`TableConfig`, `run_extraction`); optionaler `variables`-Filter
   beschränkt die Spalten des extrahierten DataFrames
5. Consent → Teilnehmende prüfen extrahierte Tabellen
6. Donation → Daten gehen an die Host-Plattform
   (Donation-Key: `{session_id}-{platform_name}`)

`script.py` ist ein fester Orchestrator, der `port.platforms.<platform>` über
die Pflicht-Umgebungsvariable `VITE_PLATFORM` lädt und die Config vor dem
Import validiert (`validate_or_raise`).

Architekturentscheidungen: `docs/decisions/` (flaches, chronologisches Format,
verwaltet vom `adg`-Tool).

## Aktueller Status

- Version v3.0.0 (2026-07-16) released; siehe `CHANGELOG.md`.
- Plattform-Extraktion ist config-getrieben: jede Plattform hat eine
  `configs/<platform>_config.json` (Titel, Spalten-Header, Visualisierungen),
  generiert aus Docstring-Metadaten (`pnpm generate-config`). Nur
  `example_config.json` ist committed; der Generator überschreibt bestehende
  Dateien nicht.
- `TableConfig` unterstützt ein optionales `variables`-Liste: nur die
  genannten Spalten landen im extrahierten DataFrame (Spalten, die nicht
  existieren, werden still ignoriert). Relevant für die geplante Funktion
  „Spalten aus der Consent-Tabelle löschen".
- Upload-Pipeline streamt `PayloadFile` end-to-end (kein Materialisieren auf
  Disk, ADR-0026); `validate_zip` und `ZipArchiveReader` nehmen einen
  `SeekableBinaryReader` (`archive=`-Keyword statt Pfad).
- `release.sh` auto-discovered Plattformen aus `configs/*_config.json`;
  mit `VITE_PLATFORM` wird nur eine einzelne Plattform gebaut.
- Unterstützte Plattformen: LinkedIn, Instagram, Facebook, YouTube, TikTok,
  Netflix, ChatGPT, WhatsApp, X, Chrome — plus `example` als Template.
- TikTok-TXT-Parser, `SafeData`-Helper (noch nicht von Built-in-Plattformen
  genutzt), Extractor-Integrationstest-Framework (`tests/ddp/`, git-ignored)
  vorhanden.
- Playwright-e2e-Suite läuft wieder (Fixture + Spec in v3.0.0 überholt).

## Konventionen

- **Sprachen/Stack:** TypeScript (Frontend, TS 6 in feldspar, ^5.8/^6 im
  Workspace), Python >= 3.11 (Extraktion). React 19.2, Tailwind CSS v4.
- **Python:** Black mit `line-length = 120` (`pyproject.toml`); pytest für
  Tests, Pyright für Typchecks (`pyrightconfig.json`).
- **Plattformmodule:** Standard-Deklaration — Docstring-Metadaten,
  `DDP_CATEGORIES`, FlowBuilder-Subklasse mit `validate_file()` /
  `extract_data()`, `process(session_id)`. Extractor-Funktionen tragen ihre
  Table-Config als JSON-Block (`Table config::`) im Docstring; der
  `EXTRACTOR_REGISTRY` mappt Config-Namen auf Funktionen.
- **Configs:** generiert via `pnpm generate-config <platform>`, danach manuell
  editierbar; der Generator überschreibt bestehende Dateien nicht. Optionales
  `variables`-Key pro Tabelle beschränkt die extrahierten Spalten.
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

## Offene Punkte (TODO)

- [ ] Details zu `docs/decisions/` (ADR-Inhalt) — nur über README/CHANGELOG
  erschlossen, ADR-Dateien selbst nicht gesichtet.
- [ ] Implementierungsdetails der Consent-Form-Komponente
  (`packages/data-collector/src/components/consent_form/`) — Dateien nicht
  gesichtet; relevant für die geplante Funktion „Spalten löschen".
- [ ] Zustand der e2e-Test-Abdeckung pro Plattform (nur ChatGPT-Extractor-
  Integrationstest explizit erwähnt).
- [ ] Deployment-/Hosting-Setup (Next-Integration jenseits der
  README-Erwähnung).
