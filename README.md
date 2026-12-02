# RH Atom Builder

**[Open the public platform](https://maryamsa.github.io/RH-Atom-Builder/)**

A UV/optical transition catalogue and source-backed RH model assembler for solar and stellar physicists.

## What is available in v0.2

- **3,732 NIST ASD records** across 90–1000 **vacuum nm**: H I: 269; C I: 1009, C II: 1040, C III: 606, C IV: 122; Mg I: 388, Mg II: 298.
- Browse by element, ion, wavelength, configuration/term, and RH source coverage. There is no minimum oscillator-strength cutoff. Different radiative channels can appear at the same wavelength.
- Twelve source atoms: the supplied H model and the eleven additional Al, Ba, C, Ca, Mg, Na, O and Si examples.
- Select diagnostics individually or by page, then inspect whether **one** source model covers every selected line.
- Export an RH atom when source coverage checks pass. Supporting radiative transitions are retained by default. An explicit experimental-subset mode removes unselected radiative lines while retaining all source levels, continua and collisions.
- If a selection is unsupported, retain every selected record in a **JSON model-building request** with its missing data. The application does not silently drop targets or fabricate rates.

This version does **not** generate a complete new non-LTE atom for an arbitrary catalogue selection. It does not synthesize new radiative rows, add missing levels, merge incompatible models, or obtain missing collision/photoionization data. Catalogue coverage is much broader than the available RH source-model coverage.

## Use the platform

The repository-root `index.html` is a standalone distribution containing the catalogue and source atoms. GitHub Pages serves it directly. You can also download and open it in a modern browser.

`RH-Atom-Builder-source.zip` contains the modular source, data snapshots, tests and build scripts. To run the extracted source:

```sh
python3 -m http.server 8080 --directory dist
```

Open http://localhost:8080. Use HTTP for the modular version because data are loaded with fetch.

1. Choose a species. Broad NIST snapshots currently cover H, C and Mg. Other species use their loaded RH model transitions or accept browser-local model imports.
2. Filter the catalogue. Familiar air wavelengths differ from displayed vacuum wavelengths.
3. Select your diagnostic records, then open **Your selection**.
4. Review the reference atom, missing data, rate-network checks and adopted-data notes.
5. Download the RH atom where available, and its JSON provenance report. For unsupported selections download the full request/report.

Selections and imports remain in the browser; they are not sent to a server and are cleared by refresh. No analytics, external fonts or API keys are used.

## Matching and scientific limits

- NIST energies are compared in the ion's own energy reference against the RH atom's cumulative level energies. Explicit zero-energy NIST ground records are included for reference checks.
- Matching uses ion, energy, statistical weight/J, and available term/configuration information. A default 5 cm^-1 tolerance is a candidate-matching criterion, not a wavelength-accuracy guarantee.
- Grouped terms/superlevels are not silently substituted for resolved fine-structure components.
- Distinct E1 and forbidden multipole channels are not conflated merely because they share endpoints. Non-E1 NIST channels need an explicit reviewed source-process mapping. Native source rows remain directly selectable.
- NIST identifies diagnostics; exports preserve the **source RH atom's** oscillator strengths, continua, collision rates, broadening, sampling and PRD/CRD choices. Numerical differences between catalogue and source strengths are recorded, not silently replaced.
- Models with no recognized collisions, disconnected declared rate networks, unvalidated sections, or flagged collision-table spikes are blocked from complete active-atom export. The original source file remains available for inspection.
- `Na.atom` has no collision section and isolated levels 9–15. `O.atom` has isolated levels 12–22. Both are labelled background versions. Compact `C_I+II_9.atom` contains suspicious 9000-K OMEGA entries at source lines 365–366; these are preserved and block active export until reviewed. No source values were corrected by inference.
- A connected declared graph does not prove that all relevant processes are included or nonzero under an atmosphere's conditions.
- The current mapper cannot complete the C IV doublet from `C_I-V.atom`, which lacks one required upper fine-structure level. The complete two-line selection remains a draft rather than silently exporting one line.
- Source-backed export, RH execution, numerical convergence and diagnostic accuracy are separate. RH is **not run** here. No source atom is claimed to be scientifically benchmarked by this application.
- A model atom is one RH input component. Atmospheres, abundances, background opacity data and solver configuration are still required.

## Data provenance

[NIST Atomic Spectra Database](https://www.nist.gov/pml/atomic-spectra-database) supplies the catalogue snapshot. The exact queries request vacuum wavelengths at all wavelengths, cm^-1 energies, allowed/forbidden transitions, radiative probabilities, and level/reference fields. Ritz wavelengths are preferred when unambiguous, otherwise observed wavelengths; both values and available uncertainty fields are retained. Missing or qualified values are not converted into invented numbers.

Seven raw TSV responses and exact query metadata/checksums are in `scripts/nist-snapshots`. The catalogue records and `dist/data/catalogue-validation.json` preserve source references and validation results. Snapshot retrieved 2 December 2026. The catalogue is not a real-time query on every visit.

Rebuild from the archived responses:

```sh
python3 scripts/fetch_nist_catalogue.py --offline
```

Refresh from NIST or change the selected spectra/range explicitly:

```sh
python3 scripts/fetch_nist_catalogue.py --refresh
python3 scripts/fetch_nist_catalogue.py --spectra 'C I' 'C II' 'Mg I' 'Mg II' --min-nm 90 --max-nm 1000
```

Refreshes change the scientific input dataset and should be reviewed before release. They require an internet connection and system curl.

Source-model manifest/checksums are in `dist/data/manifest.json`. Original file comments and attributions are retained. The supplied atom values and their source citations have not been independently verified. No blanket license is applied to third-party atomic data; preserve their attributions and applicable terms.

Other relevant references: [TOPbase](https://cdsarc.cds.unistra.fr/ftp/ftp/topbase/userman.pdf), [CHIANTI](https://www.chiantidatabase.org/), [RH input documentation](https://rh15d.readthedocs.io/en/latest/input.html).

## Development

Node.js 20+ and Python 3, no npm dependencies:

```sh
npm test
python3 scripts/build_standalone.py
```

Tests include actual catalogue-to-source mappings, E1/M2 distinctions, grouped levels, ambiguous levels, missing data, network completeness, exact preservation, export/report counts and the earlier parser compatibility fixes.

- `dist/model.js`: RH parser, conservative line exporter and source report
- `dist/assembler.js`: matching, single-model coverage assessment, assembly and request reports
- `dist/app.js`, `dist/index.html`, `dist/style.css`: browser interface
- `dist/data/`: archived catalogue and source atoms
- `scripts/`: reproducible catalogue fetch/build, archived NIST responses
- `tests/`: Node built-in tests

GitHub Pages currently deploys the root `index.html` from `main`. Rebuild that file when modular sources or datasets change. The source archive also contains a GitHub Actions workflow for a future unpacked-source deployment; it is not the active root-branch deployment.
