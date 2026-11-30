# RH Atom Builder

A browser-based workbench for solar and stellar physicists to inspect RH model atoms, select diagnostic transitions, and export traceable RH input files.

**Research preview v0.1.** This release prepares existing atoms. It does not retrieve or merge live NIST data, synthesize missing rates, run RH, or establish diagnostic accuracy.

## Distribution in this repository

`index.html` is the complete standalone platform, including the three example atoms. Download and open it, or serve this repository root with a static server. `RH-Atom-Builder-source.zip` contains the modular source, tests, deployment workflow, and build script described below. Unzip it before using the development commands.

## Use the modular source

Run locally with Python 3:

```sh
python3 -m http.server 8080 --directory dist
```

Open http://localhost:8080 in a browser. Serve over HTTP rather than opening index.html directly, because examples are loaded with fetch.

1. Choose a species. H, C, and Mg have bundled examples supplied by Maryam Saberi. Other catalog species accept imported RH atom files.
2. Choose diagnostic transitions, individually or using the available hydrogen-series/Mg II h & k shortcuts.
3. Inspect levels, continua, collision coverage, original comments, and structural warnings.
4. Keep supporting radiative transitions (default) to export the original atom unchanged. The diagnostic selection is recorded in the separate recipe.
5. Optionally disable supporting lines for an **experimental radiative-line subset**. This changes statistical equilibrium. All original levels, continua, fixed transitions, collisions, sampling and line broadening are retained; no rates are recalculated.
6. Download both the `.atom` file and its JSON recipe/report.

Imported files are processed in the browser and are not uploaded to a server. A refresh clears imported files and selections. No analytics, external fonts, or application API keys are used.

## Species catalog

H, He, C, N, O, Na, Mg, Al, Si, S, K, Ca, Ti, Fe, Ni, Sr, Ba.

A catalog entry does not imply an available or validated model. H, C and Mg are the only bundled examples. O and Fe, for example, require an existing RH atom import. Models for additional species should be added only with documented provenance, redistribution terms and appropriate validation.

## Scientific limits

- Bundled examples are unbenchmarked. Source comments are retained; their attributions and numerical values are not independently verified.
- The Mg example contains three Mg II bound levels and one Mg III continuum level. It is not the four-bound-level plus continuum model described by Leenaarts et al. (2013).
- Wavelengths displayed by the application are **vacuum nm calculated from level-energy differences**. They are not independently measured wavelengths or air wavelengths.
- Parsing checks supported count, index, energy, continuum and collision-table fields. Unknown collision directives are preserved with warnings; this is not complete RH grammar validation.
- Full-atom export preserves the exact imported text. Experimental subset export removes only unselected bound-bound rows and updates Nline, preserving all other data.
- Original broadening approximations and PRD/profile settings are preserved, not optimized for the chosen atmosphere.
- Collision grid coverage does not guarantee validity outside those temperatures. Repeated entries and large adjacent tabulated changes are flagged for review, not corrected automatically.
- Passing structural checks is separate from an RH solver run, numerical convergence, and a diagnostic benchmark. None of the latter is performed here.
- Atom files alone do not constitute a runnable RH simulation; atmosphere, background data, abundances and solver settings are still required.

## Development and tests

Node.js 20+; no npm dependencies:

```sh
npm test
```

Tests cover the three examples, exact full export, subset preservation, wavelengths, malformed indices/counts/grids, selection validation and provenance reporting.

## Repository layout

- `dist/`: deployable static web application
- `dist/model.js`: parser, conservative exporter and report schema
- `dist/data/`: supplied example atoms and SHA-256 manifest
- `tests/`: Node built-in tests
- `docs/ROADMAP.md`: next development stages

The application can be served by any static host. To publish publicly on GitHub Pages, enable Pages with GitHub Actions and use the included workflow (the workflow can also be run manually after Pages is enabled).

## Data sources and next steps

- [NIST Atomic Spectra Database](https://www.nist.gov/pml/atomic-spectra-database): levels, wavelengths, transition probabilities and references.
- [TOPbase documentation](https://cdsarc.cds.unistra.fr/ftp/ftp/topbase/userman.pdf): radiative and photoionization data.
- [CHIANTI](https://www.chiantidatabase.org/): atomic data for plasma diagnostics; assess applicability to each target regime.
- [RH input documentation](https://rh15d.readthedocs.io/en/latest/input.html).
- [Leenaarts et al. (2013)](https://arxiv.org/abs/1306.0668): Mg II model-atom reduction and line formation.

These are reference links, not integrated data services. A future retrieval layer must preserve original references, uncertainties, units, level matching, versions and documented approximations.

No blanket license is applied to third-party example data. Preserve their original attributions and establish applicable redistribution terms before broader reuse.
