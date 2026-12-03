# RH Atom Builder

[Open the public platform](https://maryamsa.github.io/RH-Atom-Builder/)

Build RH model-atom files from atomic databases for a selected species, ion stages and vacuum wavelength range. The supplied RH atom files are **format examples only**. Their level lists, transitions and rates do not restrict generation, and their data are never borrowed by the database builder.

## Species and range workflow

1. Choose an element and one or more ion stages.
2. Enter the wavelength interval in **vacuum nm**.
3. **Load wavelength range** selects every matching database record across all pages. Review or deselect individual records if needed. There is no oscillator-strength cutoff or automatic importance ranking.
4. Click **Build RH input file (.atom)** beside the selection controls or at the top of **Selected transitions**. The browser downloads a file such as `Mg_RH_DRAFT.atom`.
5. The build result provides permanent download links for the generated atom and its JSON data report. Inspect levels, rates, numerical settings and missing data there. Unresolved selections remain downloadable as recipes; structural inconsistencies prevent atom export.

The public snapshot contains **40,706 NIST records for 17 species**, spanning 90–1000vacuum nm: H, He, C, N, O, Na, Mg, Al, Si, S, K, Ca, Ti, Fe, Ni, Sr and Ba. It covers I–II for most species, H I, C I–IV, O I–III and Fe I–III. The interface shows the ion/range coverage explicitly. This is the set returned by NIST ASD, not a claim that every physically possible line has been measured or catalogued.

Large queries are recursively divided into wavelength intervals before combining records, preventing page-size truncation. Fe I–III contributes 22,000 records. Raw responses, exact query parameters, source references, checksums and retrieval timestamps are included.

## Direct RH export in v0.4.1

The visible Build button generates and downloads the atom directly; there is no acknowledgment checkbox to find. A missing continuum/collision process is reported as missing data in an unvalidated draft. Structural/data errors still prevent an invalid file from being exported and are displayed beside the build result using ion/wavelength names. Changing selections or numerical settings invalidates old file links so they cannot be mistaken for the new selection.

## Atomic data, not RH templates

- **NIST ASD:** transition and level identifications, energies, J/statistical weights, oscillator strengths or EinsteinA, and cumulative ionization thresholds. Resolved fine-structure levels remain distinct.
- **CHIANTI 11.0.2:** observed-level/configuration/term/parity/J/g matching, electron effective collision strengths descaled from SCUPS (Burgess–Tully types1–4) into RH `OMEGA` tables, and natural-width estimates from all stored outgoing WGFA channels. Source branching cutoffs and model truncation remain explicit.
- **Verner et al. 1996:** ground-state photoionization fits sampled in nm/m² and exported as RH `EXPLICIT` continua. These are resonance-smoothed fits with an **effective next-ground branch**, not resolved residual-ion branching. Source parameters and validity ranges are retained. The fit is evaluated on the NIST threshold grid only when source thresholds agree within 0.5%; the difference is reported.

The bundled rate snapshot contains 487 matched Mg II excitation tables across the full Mg catalogue and 37 ground-state fit records across supported ions. Only rates whose physical endpoints occur in the assembled model are exported. The range 279.62–280.37nm for Mg II includes 7 NIST records and produces 6 levels, 7 radiative rows, 1 continuum and 10 excitation tables. Selecting only the two E1 h/k records produces 4 levels, 2 lines, 1 continuum and 3 excitation tables.

Other CHIANTI ions are queried by the live adapter when available. The upstream download host timed out during this build, so the bundled collision data cover Mg II only; unavailable rates are recorded rather than invented. Additional temperature-dependent ionization/recombination, H/proton/charge-transfer rates, excited-level continua, Stark widths and supporting transitions outside the wavelength range remain scientific work. TOPbase/NORAD data need reviewed term/fine-structure and residual-ion mappings before automatic adoption; this release does not claim those integrations.

## Live retrieval and command line

The GitHub Pages site uses the bundled snapshot without a service. Download and extract `RH-Atom-Builder-source.zip` for arbitrary supported ions/ranges, refreshed data or local operation. Requires Python 3.10+, Node.js 20+ and system curl; no pip/npm packages or API keys are required.

```sh
cd RH-Atom-Builder
python3 -m rh_builder.server --cache scripts/provider-snapshots
```

Open http://127.0.0.1:8765 and choose **Live query through the Python data service**. The server binds only to localhost. GitHub Pages itself cannot run Python. A public live-query service would need separate server hosting; no public backend has been deployed.

The CLI retrieves all returned records in the requested range and invokes the same compiler used in the browser:

```sh
python3 -m rh_builder build --element Mg --stages 1 --min-nm 279.62 --max-nm 280.37 --profile PRD --cache scripts/provider-snapshots --output atomic-output --allow-incomplete
```

Ionic stages are absolute charges: 0=I, 1=II, 2=III. `fetch` writes only the acquired data; `build` also writes a model report and an atom when structural checks and explicit incomplete-export acknowledgment permit it. `--offline` requires the exact query to be cached. When records lack required data, the CLI exits 2 and retains the whole selection in its report.

```sh
python3 scripts/build_database.py
python3 scripts/build_standalone.py
```

The first command rebuilds the bundled dataset from checked archived responses, without network access. `--refresh` explicitly queries the providers again and changes the scientific dataset.

## RH structure and scientific limits

Counts `Nlevel Nline Ncont Nfixed`, zero-based level indices, line/continuum/collision references, charge stages, cumulative energies and exact-width 20-character ASCII labels are generated together. Every ion represented by selected lines has a ground and a following ion ground; intermediate stages are included. Full configurations, terms, J, source identities, adopted values and units remain in the recipe. Compact labels are for **unpolarized use** and are not Zeeman quantum-label encodings.

Distinct E1 and supported multipole channels sharing endpoints retain separate radiative rows. Non-E1 rows use an explicitly enabled equivalent unpolarized RH strength derived from EinsteinA; they use CRD/VOIGT. E1 rows retain the chosen PRD/CRD profile. Multipole polarization and redistribution are not implemented. Identical records of the same channel can merge only when strengths agree; conflicting data require review.

A selected wavelength range is not automatically a complete statistical-equilibrium model. Missing/qualified level identifications, inconsistent quantum data, autoionizing levels, unsupported channels or absent strengths remain blockers. All selected records remain in the report, and unresolved-wavelength query records are also retained. Explicit user-reviewed UNSOLD settings and remaining zero damping placeholders are identified as approximations/missing data.

Every newly generated atom is an **unvalidated draft**, even when it has continuum and collision rows. Parser acceptance, RH execution, solver convergence and physical adequacy are separate. This application has **not run RH or benchmarked the emergent spectrum**.

## Verification and source layout

74 Node tests and 7 Python tests cover real provider data, multi-ion energy offsets, complete range selection, E1/M2 channels, stable regenerated references, continuum edges/units, collision interpolation/descaling, missing data and parser round trips.

```sh
npm test
python3 -m unittest discover -s tests -p 'test_*.py'
```

- `dist/nist-builder.js`: shared model construction and RH rendering.
- `rh_builder/`: NIST/CHIANTI/Verner providers, CLI, pipeline and localhost service.
- `dist/data/database*.json`, `rates.json`: public database snapshots.
- `scripts/provider-snapshots/`: original responses and checksummed query metadata.
- `scripts/build_database.py`, `build_standalone.py`: reproducible builds.
- `dist/model.js`: RH parser and format checks.
- `examples/`: example generated drafts and reports, with limitations.
- Original supplied `.atom` files and legacy mapping code/tests remain archived for format history; the website does not use their transitions or rates to construct models.

The root `index.html` is a portable distribution with gzip-embedded data, served by GitHub Pages from `main`; it requires a modern browser with `DecompressionStream`. The source zip includes modular files. Imports and selections stay in the browser and clear on refresh. Live data queries send the requested public species/ion/range to the configured service. No account, analytics, external fonts or API keys are used.

Data references and original attribution are retained. No blanket license is applied to third-party scientific data. Acknowledge NIST, CHIANTI and the original calculations/fits when using their data.
