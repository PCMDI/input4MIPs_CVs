# Changelog

The version number takes the form X.Y.Z, but does not completely follow semantic versioning.
The major number, X, is the CMIP generation we are targeting.
At the moment, this is 6, soon (hopefully Jan 2025) it will be 7.
The minor number, Y, is incremented for breaking changes to the CVs.
The patch number, Z, is incremented for all other changes.

Backward incompatible (breaking) changes will only be introduced in major or minor versions.


<!--
You should *NOT* be adding new changelog entries to this file, this
file is managed by towncrier. See changelog/README.md.

You *may* edit previous changelogs to fix problems like typo corrections or such.
To add a new changelog entry, please see
https://pip.pypa.io/en/latest/development/contributing/#news-entries,
noting that we use the `changelog` directory instead of news, md instead
of rst and use slightly different categories.
-->

<!-- towncrier release notes start -->

## input4MIPs CVs v6.7.67 (2026-12-21)


### 🆕 Features

- Added land-use data for the L scenario under source ID `UofMD-landState-l-3-1` ([#501](https://github.com/PCMDI/input4MIPs_CVs/pull/501))


## input4MIPs CVs v6.7.66 (2026-12-14)


### 📚 Improved Documentation

- Updated the docs page about how to extra scenarios from source IDs ([#497](https://github.com/PCMDI/input4MIPs_CVs/pull/497))
- Updated contact details and added pre-print paper for anthropogenic emissions forcings ([#500](https://github.com/PCMDI/input4MIPs_CVs/pull/500))


## input4MIPs CVs v6.7.65 (2026-11-13)


### 🆕 Features

- - Added a solar forcing extension file with monthly temporal resolution for users who wish to run past 2300 (for background and details, see [https://github.com/PCMDI/input4MIPs_CVs/discussions/475](https://github.com/PCMDI/input4MIPs_CVs/discussions/475))
  - Added land-use data for the ML scenario under source ID `UofMD-landState-ml-3-1`
  - Added emissions and GHG concentration data for the PolMIP SSP2-com-CMIP7 scenario under source IDs `IIASA-IAMC-SSP2-com-CMIP7-1-1-2`, `IIASA-IAMC-SSP2-com-CMIP7-ext-1-1-2`, `CR-SSP2-com-CMIP7-1-1-0` and `CR-SSP2-com-CMIP7-ext-1-1-0`

  ([#492](https://github.com/PCMDI/input4MIPs_CVs/pull/492))

### 🔧 Trivial/Internal Changes

- [#496](https://github.com/PCMDI/input4MIPs_CVs/pull/496)


## input4MIPs CVs v6.7.64 (2026-11-12)


### 🎉 Improvements

- As a result of an issue being found, an updated dataset, `PIK-CMIP-1-0-2`, has been provided.
  This corrects a bug found in `PIK-CMIP-1-0-1` (described in the revision history of the populations page: [https://input4mips-cvs.readthedocs.io/en/latest/dataset-overviews/population/#revision-history](https://input4mips-cvs.readthedocs.io/en/latest/dataset-overviews/population/#revision-history)).
  The implication of this error on existing simulations (and their predicted climate forcing) is deemed to be small.
  Therefore, existing model simulations based on `PIK-CMIP-1-0-1`
  do not need to be rerun if such a rerun is not possible.
  If any modelling centres run historical simulations
  with both the `PIK-CMIP-1-0-1` and `PIK-CMIP-1-0-2` forcing,
  these simulations would be of interest to the Forcings Task Team. ([#495](https://github.com/PCMDI/input4MIPs_CVs/pull/495))


## input4MIPs CVs v6.7.63 (2026-11-03)


### 🆕 Features

- - Added land-use data for the low to negative scenario under source ID `UofMD-landState-ln-3-1`
  - Added ozone zmta data in 1.0 style for the LN, L and ML scenarios
  - Added CFMIP4 forcings and under source IDs of the form `ImperialCollege-AMIP-HadISST1p1-1-0` and `ImperialCollege-piClim-deltaSST*`
  - Added new version of dust forcings under source IDs of the form `UCLA-1-1-0*`

  ([#478](https://github.com/PCMDI/input4MIPs_CVs/pull/478))


## input4MIPs CVs v6.7.62 (2026-10-28)


### 🆕 Features

- Added land-use data for the high to low scenario extension under source ID `UofMD-landState-hl-ext-3-1` ([#488](https://github.com/PCMDI/input4MIPs_CVs/pull/488))


## input4MIPs CVs v6.7.61 (2026-10-13)


### 🆕 Features

- Added the PolMIP datasets into our database. We will not track the versions of these datasets in the docs. See the CMIP7 guidance pages [https://wcrp-cmip.github.io/cmip7-guidance/docs/CMIP7/Experiment_set_up_and_Forcings/#polmip](https://wcrp-cmip.github.io/cmip7-guidance/docs/CMIP7/Experiment_set_up_and_Forcings/#polmip) for guidance about how to use these forcings in PolMIP experiments. ([#462](https://github.com/PCMDI/input4MIPs_CVs/pull/462))


## input4MIPs CVs v6.7.60 (2026-10-12)


### 🆕 Features

- Added ozone and nitrogen deposition data for the remaining ScenarioMIP scenarios. See the source IDs: `FZJ-CMIP-ozone-vl-2-0`, `FZJ-CMIP-ozone-ln-1-0`, `FZJ-CMIP-ozone-ln-2-0`, `FZJ-CMIP-ozone-l-1-0`, `FZJ-CMIP-ozone-l-2-0`, `FZJ-CMIP-ozone-m-2-0`, `FZJ-CMIP-ozone-ml-1-0`, `FZJ-CMIP-ozone-ml-2-0`, `FZJ-CMIP-ozone-hl-2-0`, `FZJ-CMIP-ozone-h-1-0`, `FZJ-CMIP-ozone-h-2-`, `FZJ-CMIP-nitrogen-ln-1-0`, `FZJ-CMIP-nitrogen-l-1-0` and `FZJ-CMIP-nitrogen-ml-1-0`. The v2.0 ozone data is not a problematic update. v2.0 only exists for the `zmta` files. The meaning is unchanged from the v1.0 files. However values which were set to NaN in the v1.0 files because they were below the Earth's surface have been set to the surface values in v2.0. Please be aware of this when processing the files. ([#483](https://github.com/PCMDI/input4MIPs_CVs/pull/483))


## input4MIPs CVs v6.7.59 (2026-10-12)


### 🆕 Features

- Added land-use data for the medium scenario extension under source ID `UofMD-landState-m-ext-3-1` and the high-low scenario under source ID `UofMD-landState-hl-3-1` ([#484](https://github.com/PCMDI/input4MIPs_CVs/pull/484))

### 📚 Improved Documentation

- Added a note clarifying that, while all the greenhouse gas concentration forcing datasets use a standard name of the form `mole_fraction_of_X_in_air`, rather than the more explicit `mole_fraction_of_X_in_dry_air`, all of these forcing datasets are mole fractions in dry air. ([#487](https://github.com/PCMDI/input4MIPs_CVs/pull/487))


## input4MIPs CVs v6.7.58 (2026-09-29)


### 📚 Improved Documentation

- Added a note about an error in the land-use forcing for the H scenario. This error is assessed to be small, hence no re-runs are being requested at this time and no updated dataset will be produced. ([#481](https://github.com/PCMDI/input4MIPs_CVs/pull/481))


## input4MIPs CVs v6.7.57 (2026-09-21)


### 📚 Improved Documentation

- Updated docs and added DOI for PIK historical population data ([#479](https://github.com/PCMDI/input4MIPs_CVs/pull/479))


## input4MIPs CVs v6.7.56 (2026-08-27)


### 📚 Improved Documentation

- Finished updating metagrid related links to point at metagrid.esgf-west.org (not all cases were captured in [#468](https://github.com/PCMDI/input4MIPs_CVs/pull/468)) ([#477](https://github.com/PCMDI/input4MIPs_CVs/pull/477))

### 🔧 Trivial/Internal Changes

- [#473](https://github.com/PCMDI/input4MIPs_CVs/pull/473), [#474](https://github.com/PCMDI/input4MIPs_CVs/pull/474)


## input4MIPs CVs v6.7.55 (2026-08-25)


### 🆕 Features

- Added land-use data for the very-low scenario extension under source ID `UofMD-landState-vl-ext-3-1` ([#472](https://github.com/PCMDI/input4MIPs_CVs/pull/472))


## input4MIPs CVs v6.7.54 (2026-08-19)


### 📚 Improved Documentation

- Clarified that there is only a difference in NOx units between anthropogenic emissions and open biomass burning emissions for historical data. The units are the same for anthropogenic emissions and open biomass burning emissions in the scenario data (historical open biomass burning emissions is the odd one out). ([#467](https://github.com/PCMDI/input4MIPs_CVs/pull/467))


## input4MIPs CVs v6.7.53 (2026-08-19)


### 🆕 Features

- Added land-use data for the high scenario extension under source ID `UofMD-landState-h-ext-3-1` ([#470](https://github.com/PCMDI/input4MIPs_CVs/pull/470))


## input4MIPs CVs v6.7.52 (2026-08-13)


### 📚 Improved Documentation

- Updated metagrid related links to point at metagrid.esgf-west.org as this seems to provide a more stable interface ([#468](https://github.com/PCMDI/input4MIPs_CVs/pull/468))


## input4MIPs CVs v6.7.51 (2026-08-05)


### ⚠️ Breaking Changes

- Released data with source IDs of the form `IIASA-IAMC-*-ext-1-1-2`

  As a result of an issue being found ([this comment](https://github.com/PCMDI/input4MIPs_CVs/discussions/464#discussioncomment-17835122)),
  aviation data needs to come from files with a different source ID than the rest of the data.
  For aviation data, files with source IDs of the form `IIASA-IAMC-*-ext-1-1-2` should be used.
  For all other data, files with source IDs of the form `IIASA-IAMC-*-ext-1-1-1` should be used.

  The implication of this error on existing simulations (and their predicted climate forcing)
  is deemed to be small (due to the small size of this sector in the overall climate system).
  Therefore, existing model simulations based solely on `IIASA-IAMC-*-ext-1-1-1`
  do not need to be rerun if such a rerun is not possible.
  Modelling teams that have not begun their simulations should, however,
  use the latest version of the aviation emission forcings as specified above.
  Modelling teams should record the version of the forcing files they use following the CMIP7 guidance
  (see the 5<sup>th</sup> dot point here [https://wcrp-cmip.github.io/cmip7-guidance/docs/CMIP7/Guidance_for_modellers/#1-requirements-expectations](https://wcrp-cmip.github.io/cmip7-guidance/docs/CMIP7/Guidance_for_modellers/#1-requirements-expectations)).

  If any modelling centres run simulations
  with both the `IIASA-IAMC-*-1-1-2` and `IIASA-IAMC-*-1-1-1` aviation emissions forcing,
  these simulations would be of interest to the Forcings Task Team. ([#465](https://github.com/PCMDI/input4MIPs_CVs/pull/465))


## input4MIPs CVs v6.7.50 (2026-08-05)


No significant changes.


## input4MIPs CVs v6.7.49 (2026-08-03)


### 🆕 Features

- Added aerosol simple plumes extension dataset ([#466](https://github.com/PCMDI/input4MIPs_CVs/pull/466))


## input4MIPs CVs v6.7.48 (2026-07-15)


### 📚 Improved Documentation

- Added information about the non-contiguous time axis of the emissions data to the docs ([#448](https://github.com/PCMDI/input4MIPs_CVs/pull/448))


## input4MIPs CVs v6.7.47 (2026-07-15)


### 🆕 Features

- Added scenario extensions for anthropogenic and biomass burning emissions under source IDs of the form `IIASA-IAMC-*-ext-1-1-1` ([#453](https://github.com/PCMDI/input4MIPs_CVs/pull/453))

### 📚 Improved Documentation

- Added 2026-06-19 IPO email update ([#450](https://github.com/PCMDI/input4MIPs_CVs/pull/450))
- Updated the ScenarioMIP delivery summary view (https://input4mips-cvs.readthedocs.io/en/latest/database-views/input4MIPs_delivery-summary-scenariomip.html) ([#453](https://github.com/PCMDI/input4MIPs_CVs/pull/453))


## input4MIPs CVs v6.7.46 (2026-07-11)


### 🆕 Features

- Added ozone and nitrogen deposition data for the `M` and `HL` scenarios under source IDs `FZJ-CMIP-nitrogen-m-1-0`, `FZJ-CMIP-nitrogen-hl-1-0`, `FZJ-CMIP-ozone-m-1-0` and `FZJ-CMIP-ozone-hl-1-0` ([#458](https://github.com/PCMDI/input4MIPs_CVs/pull/458))


## input4MIPs CVs v6.7.45 (2026-07-11)


### 🆕 Features

- Added land-use data for the `M` scenario under source ID `UofMD-landState-m-3-1` ([#452](https://github.com/PCMDI/input4MIPs_CVs/pull/452))


## input4MIPs CVs v6.7.44 (2026-07-11)


### ⚠️ Breaking Changes

- Released data with source IDs of the form `IIASA-IAMC-*-1-1-2`

  As a result of an issue being found ([#449](https://github.com/PCMDI/input4MIPs_CVs/issues/449)),
  aviation data needs to come from files with a different source ID than the rest of the data.
  For aviation data, files with source IDs of the form `IIASA-IAMC-*-1-1-2` should be used.
  For all other data, files with source IDs of the form `IIASA-IAMC-*-1-1-1` should be used.

  The implication of this error on existing simulations (and their predicted climate forcing)
  is deemed to be small (due to the small size of this sector in the overall climate system).
  Therefore, existing model simulations based solely on `IIASA-IAMC-*-1-1-1`
  do not need to be rerun if such a rerun is not possible.
  Modelling teams that have not begun their simulations should, however,
  use the latest version of the aviation emission forcings as specified above.
  Modelling teams should record the version of the forcing files they use following the CMIP7 guidance
  (see the 5<sup>th</sup> dot point here [https://wcrp-cmip.github.io/cmip7-guidance/docs/CMIP7/Guidance_for_modellers/#1-requirements-expectations](https://wcrp-cmip.github.io/cmip7-guidance/docs/CMIP7/Guidance_for_modellers/#1-requirements-expectations)).

  If any modelling centres run simulations
  with both the `IIASA-IAMC-*-1-1-2` and `IIASA-IAMC-*-1-1-1` aviation emissions forcing,
  these simulations would be of interest to the Forcings Task Team. ([#451](https://github.com/PCMDI/input4MIPs_CVs/pull/451))


## input4MIPs CVs v6.7.43 (2026-05-05)


### 🆕 Features

- Added links to the Zenodo record which contains simple plumes for scenarios other than vl and h ([#445](https://github.com/PCMDI/input4MIPs_CVs/pull/445))


## input4MIPs CVs v6.7.42 (2026-04-23)


### 🆕 Features

- Added direct download links to the repository and documentation about how to use them to get download links in the case of metagrid not being up ([#442](https://github.com/PCMDI/input4MIPs_CVs/pull/442))


## input4MIPs CVs v6.7.41 (2026-04-14)


### ⚠️ Breaking Changes

- Updated versions of the emissions forcing for the `vl` and `h` ScenarioMIP scenarios (`IIASA-IAMC-vl-1-1-1` and `IIASA-IAMC-h-1-1-1`). This update fixes an issue with the biomass burning emissions (which are all zero in `IIASA-IAMC-vl-1-1-0` and `IIASA-IAMC-h-1-1-0`). If you do not use biomass burning emissions, you do not need to re-run. Otherwise, please re-run to use the correct values. ([#432](https://github.com/PCMDI/input4MIPs_CVs/pull/432))

### 🆕 Features

- Added emissions forcing for all ScenarioMIP scenarios (see source IDs of the form `IIASA-IAMC-*-1-1-1`). ([#432](https://github.com/PCMDI/input4MIPs_CVs/pull/432))


## input4MIPs CVs v6.7.40 (2026-04-13)


### 📚 Improved Documentation

- Added pointer to ongoing discussion about the impact of not doing a weighted-average for the stratospheric aerosol optical properties climatology (https://github.com/PCMDI/input4MIPs_CVs/discussions/175#discussioncomment-16130203) ([#440](https://github.com/PCMDI/input4MIPs_CVs/pull/440))


## input4MIPs CVs v6.7.39 (2026-04-10)


### 🆕 Features

- Added ozone and nitrogen deposition forcing for the `vl` and `h` ScenarioMIP scenarios ([#439](https://github.com/PCMDI/input4MIPs_CVs/pull/439))


## input4MIPs CVs v6.7.38 (2026-04-09)


### 🎉 Improvements

- Added land-use data with better metadata (see source IDs `UofMD-landState-2-1-2`, `UofMD-landState-vl-3-1-1`, `UofMD-landState-h-3-1-1`), although the data itself is unchanged so simulations based on the previous versions (`UofMD-landState-3-1-1`, `UofMD-landState-vl-3-1`, `UofMD-landState-h-3-1`) do not need to be re-run ([#438](https://github.com/PCMDI/input4MIPs_CVs/pull/438))


## input4MIPs CVs v6.7.37 (2026-04-09)


### 📚 Improved Documentation

- Added note about which nitrogen deposition forcing data to use if pre-industrial control cannot be re-run ([#437](https://github.com/PCMDI/input4MIPs_CVs/pull/437))


## input4MIPs CVs v6.7.36 (2026-04-02)


### 🆕 Features

- Added extensions (2101-2300) for population forcing (see source IDs `PIK-*-ext-1-0-0`) ([#436](https://github.com/PCMDI/input4MIPs_CVs/pull/436))


## input4MIPs CVs v6.7.35 (2026-03-31)


### 🆕 Features

- Added greenhouse gas concentration forcing for all ScenarioMIP scenarios and their extensions (see source IDs of the form `CR-*-1-1-0`). This includes updates of the already released `vl` and `h` scenario forcings, but these updates are small so if you have already run with the v1.0.0 versions of these forcings for the `vl` or `h` simulations, you do not need to re-run. ([#433](https://github.com/PCMDI/input4MIPs_CVs/pull/433))


## input4MIPs CVs v6.7.34 (2026-03-27)


### 📚 Improved Documentation

- Added documentation clarifying how the stratospheric volcanic aerosol optical depth pre-industrial control data was produced and how it differs from CMIP6 in response to [this discussion](https://github.com/PCMDI/input4MIPs_CVs/discussions/175#discussioncomment-16130203). ([#431](https://github.com/PCMDI/input4MIPs_CVs/pull/431))


## input4MIPs CVs v6.7.33 (2026-03-23)


### 📚 Improved Documentation

- Added 2026-03-20 IPO email update ([#428](https://github.com/PCMDI/input4MIPs_CVs/pull/428))


## input4MIPs CVs v6.7.32 (2026-03-20)


### ⚠️ Breaking Changes

- Added data with the source ID `FZJ-CMIP-nitrogen-2-0`. This data updates the historical forcing data provided in `FZJ-CMIP-nitrogen-1-2`.

  As a result of an issue being found ([#425](https://github.com/PCMDI/input4MIPs_CVs/issues/425)),
  a new version of the nitrogen deposition forcing has been released.

  Modelling centres who have already run their piControl and/or historical simulations do not need to re-run.
  Modelling centres who have not yet started their piControl and/or historical simulations should use the `FZJ-CMIP-nitrogen-2-0` data.
  For further details about the error and recommended action,
  please see [the nitrogen deposition dataset page](https://input4mips-cvs.readthedocs.io/en/latest/dataset-overviews/nitrogen-deposition/).

  If any modelling centres run piControl and/or historical simulations with both the `FZJ-CMIP-nitrogen-2-0` and `FZJ-CMIP-nitrogen-1-2` forcing,
  these simulations would be of interest to the Forcings Task Team. ([#427](https://github.com/PCMDI/input4MIPs_CVs/pull/427))

### 📚 Improved Documentation

- Fixed a typo in the stratospheric aerosol forcing page ([#427](https://github.com/PCMDI/input4MIPs_CVs/pull/427))


## input4MIPs CVs v6.7.31 (2026-03-18)


### 📚 Improved Documentation

- Fixed up broken links in CHANGELOG entries for the historical GHG concentration forcing ([#426](https://github.com/PCMDI/input4MIPs_CVs/pull/426))


## input4MIPs CVs v6.7.30 (2026-03-02)


### 📚 Improved Documentation

- Added email update from IPO from 2026-02-26 and sorted email updates by date ([#424](https://github.com/PCMDI/input4MIPs_CVs/pull/424))

### 🔧 Trivial/Internal Changes

- [#423](https://github.com/PCMDI/input4MIPs_CVs/pull/423)


## input4MIPs CVs v6.7.29 (2026-02-26)


### 🆕 Features

- Added information about where to get the simple plumes datasets to use for ScenarioMIP. These are not distributed via ESGF, hence we cannot point to any specific source IDs. ([#422](https://github.com/PCMDI/input4MIPs_CVs/pull/422))


## input4MIPs CVs v6.7.28 (2026-02-26)


### 📚 Improved Documentation

- Added the CMIP IPO email communication from 2026-02-24 ([#421](https://github.com/PCMDI/input4MIPs_CVs/pull/421))


## input4MIPs CVs v6.7.27 (2026-02-24)


### 🆕 Features

- Added land use datasets for high priority ScenarioMIP simulations under the source IDs `UofMD-landState-vl-3-1` and `UofMD-landState-h-3-1` ([#417](https://github.com/PCMDI/input4MIPs_CVs/pull/417))


## input4MIPs CVs v6.7.26 (2026-02-23)


### ⚠️ Breaking Changes

- Added updated scenario emissions datasets

  These fix minor issues in processing,
  most notably the removal of small negative values.
  If you can, please restart any simulations which used 1.0 datasets
  and run them with the 1.1 datasets instead. ([#418](https://github.com/PCMDI/input4MIPs_CVs/pull/418))


## input4MIPs CVs v6.7.25 (2026-02-17)


### ⚠️ Breaking Changes

- Added data with the source ID `FZJ-CMIP-ozone-2-0`.
  This data updates the historical forcing data provided in `FZJ-CMIP-ozone-1-2`.

  As a result of an issue being found ([#400](https://github.com/PCMDI/input4MIPs_CVs/issues/400)),
  models that rely on exogenous ozone forcing are now required to use different versions of the ozone files
  for pre-industrial control (and related) simulations and historical (and related) simulations.
  For all historical (and related) simulations, files with the source ID `FZJ-CMIP-ozone-2-0` should be used.
  For pre-industrial control (and related) simulations, files with the source ID `FZJ-CMIP-ozone-1-2` should be used
  (note that this guidance differs from the email communication sent by the CMIP IPO on 12 February 2026).
  For details of your options for pre-industrial control simulations,
  please see [the ozone dataset page](https://input4mips-cvs.readthedocs.io/en/latest/dataset-overviews/ozone/).

  The CMIP Panel co-chairs are recommending that,
  for modelling centres who rely on ozone as an external forcing,
  historical, and other relevant DECK (e.g., AMIP), simulations
  should be re-run with the `FZJ-CMIP-ozone-2-0` ozone if possible.
  (Pre-industrial control simulations do not need to be re-run
  because they are unaffected by the release of `FZJ-CMIP-ozone-2-0`.)

  If any modelling centres cannot re-run their historical simulations,
  they should contact the ozone forcing providers for guidance on
  how to ensure a smooth connection between the scenario ozone forcing files.

  If any modelling centres run historical simulations
  with both the `FZJ-CMIP-ozone-1-2` and `FZJ-CMIP-ozone-2-0` forcing,
  these simulations would be of interest to the Forcings Task Team. ([#413](https://github.com/PCMDI/input4MIPs_CVs/pull/413))


## input4MIPs CVs v6.7.24 (2026-02-16)


### 📚 Improved Documentation

- Add an archive of updates about the forcings sent by the CMIP International Project Office (IPO). ([#410](https://github.com/PCMDI/input4MIPs_CVs/pull/410))


## input4MIPs CVs v6.7.23 (2026-02-16)


### 🐛 Bug Fixes

- Update all ESGF links to use the live ORNL node rather than the deprecated aims2 node ([#412](https://github.com/PCMDI/input4MIPs_CVs/pull/412))


## input4MIPs CVs v6.7.22 (2026-02-13)


### 📚 Improved Documentation

- Updated volcanic forcing documentation with updated email address and other information ([#409](https://github.com/PCMDI/input4MIPs_CVs/pull/409))


## input4MIPs CVs v6.7.21 (2026-01-16)


### 🆕 Features

- Added final solar forcing for future (ScenarioMIP) experiments (`SOLARIS-HEPPA-ScenarioMIP-4-6`) ([#405](https://github.com/PCMDI/input4MIPs_CVs/pull/405))


## input4MIPs CVs v6.7.20 (2026-01-14)


### 📚 Improved Documentation

- Updated documentation about expected ScenarioMIP delivery ([#403](https://github.com/PCMDI/input4MIPs_CVs/pull/403))


## input4MIPs CVs v6.7.19 (2026-01-14)


### 🆕 Features

- Added future emissions for the high (h) and very low (vl) scenarios ([#402](https://github.com/PCMDI/input4MIPs_CVs/pull/402))

### 🐛 Bug Fixes

- Added fixed future volcanic emissions files (UOEXETER-ScenarioMIP-2-2-2). The previous files (UOEXETER-ScenarioMIP-2-2-1) had an incorrect mask applied, so did not end up with the same state as the pre-industrial control files. ([#402](https://github.com/PCMDI/input4MIPs_CVs/pull/402))


## input4MIPs CVs v6.7.18 (2025-12-18)


### 🆕 Features

- Added CMIP7 GHG concentration forcings for the first scenarios in the ScenarioMIP running order (see source IDs `CR-*-1-0-0`) ([#399](https://github.com/PCMDI/input4MIPs_CVs/pull/399))


## input4MIPs CVs v6.7.17 (2025-11-24)


### 📚 Improved Documentation

- Added external link to [FuturePop](https://hub.worldpop.org/doi/10.5258/SOTON/WP00849) in the population dataset docs ([#392](https://github.com/PCMDI/input4MIPs_CVs/pull/392))


## input4MIPs CVs v6.7.16 (2025-11-20)


### 🆕 Features

- Added ozone-related zmta (temperature) datasets for FZJ-CMIP-ozone-1-2 ([#390](https://github.com/PCMDI/input4MIPs_CVs/pull/390))

### 🎉 Improvements

- Updated ESGF scrape ([#390](https://github.com/PCMDI/input4MIPs_CVs/pull/390))


## input4MIPs CVs v6.7.15 (2025-10-30)


### 🆕 Features

- Added population forcings for ScenarioMIP (see source IDs `PIK-*-1-0-0`) ([#389](https://github.com/PCMDI/input4MIPs_CVs/pull/389))


## input4MIPs CVs v6.7.14 (2025-10-27)


### ⚠️ Breaking Changes

- Added new nitrogen deposition data (FZJ-nitrogen-1-2) to replace erroneous data (FZJ-nitrogen-1-1).
  If you have started historical simulations, please restart as FZJ-nitrogen-1-1 has factor of 2 errors. ([#387](https://github.com/PCMDI/input4MIPs_CVs/pull/387))

### 🆕 Features

- Added the missing piControl with QBO file for ozone (same source ID i.e. FZJ-ozone-1-2, just make sure you look in the latest version) ([#387](https://github.com/PCMDI/input4MIPs_CVs/pull/387))


## input4MIPs CVs v6.7.13 (2025-10-13)


### 🐛 Bug Fixes

- - Bumped the recommended ozone source ID to `FZJ-CMIP-ozone-1-2` as `FZJ-CMIP-ozone-1-1` had spurious NaN values
  - Bumped the recommend nitrogen deposition source ID to `FZJ-CMIP-nitrogen-1-1` as `FZJ-CMIP-nitrogen-1-0` had files with duplicate tracking IDs (the data is unchanged, so simulations don't have to be restarted but it is better to use `FZJ-CMIP-nitrogen-1-1` if possible)
  - Fixed the URL link for `UOEXETER-ScenarioMIP-2-2-1` so it points to "input4mips-cvs.readthedocs.io" rather than "input4mips-controlled-vocabularies-cvs.readthedocs.io" which is no longer available

  ([#379](https://github.com/PCMDI/input4MIPs_CVs/pull/379))


## input4MIPs CVs v6.7.12 (2025-10-08)


### 🆕 Features

- + Added draft emissions for CMIP6Plus (under source ID `IIASA-IAMC-scendraft1-0-3-0`) ([#380](https://github.com/PCMDI/input4MIPs_CVs/pull/380))


## input4MIPs CVs v6.7.11 (2025-10-07)


### 🆕 Features

- Added nitrogen deposition dataset for CMIP7 (under source ID `FZJ-CMIP-nitrogen-1-0`).
  This now completes the full set of CMIP7 historical forcings. ([#382](https://github.com/PCMDI/input4MIPs_CVs/pull/382))


## input4MIPs CVs v6.7.10 (2025-10-03)


### 🐛 Bug Fixes

- Added new version of ozone under source ID `FZJ-CMIP-ozone-1-1`, which fixes the lack of a fill value in `FZJ-CMIP-ozone-1-0`. `FZJ-CMIP-ozone-1-0` is still usable if you are extremely careful about fill values ([#376](https://github.com/PCMDI/input4MIPs_CVs/pull/376))


## input4MIPs CVs v6.7.9 (2025-10-03)


### 🆕 Features

- Added future solar forcing for testing under source ID `SOLARIS-HEPPA-ScenarioMIP-4-6-a002` ([#369](https://github.com/PCMDI/input4MIPs_CVs/pull/369))


## input4MIPs CVs v6.7.8 (2025-10-03)


### ⚠️ Breaking Changes

- Register source IDs for updated population datasets. 
  These updated datasets will be published under `PIK-CMIP-1-0-1` and `PIK-<scenario-name>-0-2-0`.
  If you have started historical simulations based on `PIK-CMIP-1-0-0`, please restart and use the updated files. ([#374](https://github.com/PCMDI/input4MIPs_CVs/pull/374))

### 🆕 Features

- + added published population data (PIK-CMIP-1-0-1) to the database
  + added new published scenario testing version for the population data (PIK-scenario-0-2-0) ([#377](https://github.com/PCMDI/input4MIPs_CVs/pull/377))


## input4MIPs CVs v6.7.7 (2025-09-30)


### 🆕 Features

- Added volcanic future data for CMIP7 ScenarioMIP simulations ([#361](https://github.com/PCMDI/input4MIPs_CVs/pull/361))


## input4MIPs CVs v6.7.6 (2025-09-28)


### 🆕 Features

- Added test scenario greenhouse gas data ([#365](https://github.com/PCMDI/input4MIPs_CVs/pull/365))


## input4MIPs CVs v6.7.5 (2025-09-24)


### 📚 Improved Documentation

- Fixed the advice about where to go to register new institutes and consortia ([#367](https://github.com/PCMDI/input4MIPs_CVs/pull/367))


## input4MIPs CVs v6.7.4 (2025-09-23)


### 🐛 Bug Fixes

- Fixed up the docs to clarify that CMIP7 historical nitrogen deposition is not released yet ([#364](https://github.com/PCMDI/input4MIPs_CVs/pull/364))


## input4MIPs CVs v6.7.3 (2025-09-22)


### 🆕 Features

- Added CMIP7Plus datasets (for use post-CMIP7) and CMIP6Plus (testing) datasets for populations within ScenarioMIP ([#359](https://github.com/PCMDI/input4MIPs_CVs/pull/359))

### 📚 Improved Documentation

- Added documentation about how to extract the scenario from a source ID ([#359](https://github.com/PCMDI/input4MIPs_CVs/pull/359))

### 🔧 Trivial/Internal Changes

- [#363](https://github.com/PCMDI/input4MIPs_CVs/pull/363)


## input4MIPs CVs v6.7.2 (2025-09-12)


### 🐛 Bug Fixes

- Fixed up entries in the source IDs that had multiple email addresses in author fields (these caused issues for DOI creation and broke the data model) ([#338](https://github.com/PCMDI/input4MIPs_CVs/pull/338))

### 📚 Improved Documentation

- Updated the ozone docs to clarify that the similarity with CMIP6 is in formats only, not the data itself necessarily ([#351](https://github.com/PCMDI/input4MIPs_CVs/pull/351))
- Added sections for documenting data to use for ScenarioMIP. These are currently empty, but will be filled soon ([#352](https://github.com/PCMDI/input4MIPs_CVs/pull/352))
- Added an extra link to the SLFC emissions documentation ([#354](https://github.com/PCMDI/input4MIPs_CVs/pull/354))
- Updated description of how GFDL handled vertical dimension for biomass burning emissions ([#356](https://github.com/PCMDI/input4MIPs_CVs/pull/356))
- Fixed cross-links to ESGF on the dataset overview pages ([#358](https://github.com/PCMDI/input4MIPs_CVs/pull/358))


## input4MIPs CVs v6.7.1 (2025-09-05)


### 📚 Improved Documentation

- Added a section to the dataset overview docs which summarised the licensing arrangements that apply to CMIP7 input4MIPs data ([#350](https://github.com/PCMDI/input4MIPs_CVs/pull/350))


## input4MIPs CVs v6.7.0 (2025-09-05)


### 🆕 Features

- Added released CMIP7 data for ozone (FZJ-CMIP-ozone-1-0) ([#349](https://github.com/PCMDI/input4MIPs_CVs/pull/349))

### 🐛 Bug Fixes

- Added missing author to the "FZJ-CMIP-ozone-1-0" and "FZJ-CMIP-nitrogen-1-0" source IDs ([#345](https://github.com/PCMDI/input4MIPs_CVs/pull/345))

### 🔧 Trivial/Internal Changes

- [#344](https://github.com/PCMDI/input4MIPs_CVs/pull/344), [#349](https://github.com/PCMDI/input4MIPs_CVs/pull/349)


## input4MIPs CVs v6.6.46 (2025-08-23)


### 📚 Improved Documentation

- Updated the post-publication comment for CEDS-CMIP-2025-03-18.
  Previously we had said that CEDS-CMIP-2025-03-18 was fine for use in CMIP7 piControl and historical simulations.
  This is not quite correct, post further investigation (see zenodo.org/records/15127477).
  CEDS-CMIP-2025-03-18 differs from the recommended dataset (CEDS-CMIP-2025-04-18) by 0.001% globally and up to factors of 2 in individual grid cells.
  If you have started simulations with CEDS-CMIP-2025-03-18,
  then please make sure you capture this in reporting and consider updating to use the final, recommended dataset CEDS-CMIP-2025-04-18.
  For full details of this issue, see [#242](https://github.com/PCMDI/input4MIPs_CVs/issues/242). ([#340](https://github.com/PCMDI/input4MIPs_CVs/pull/340))


## input4MIPs CVs v6.6.45 (2025-08-21)


### 🎉 Improvements

- - Added DOIs for a number of datasets that were missing them
  - Updated to the latest scrape of ESGF (only minor updates, mainly to timestamps)

  ([#334](https://github.com/PCMDI/input4MIPs_CVs/pull/334))


## input4MIPs CVs v6.6.44 (2025-08-20)


### 🐛 Bug Fixes

- Updated the status of the simple plumes (it was incorrectly marked as preliminary) ([#333](https://github.com/PCMDI/input4MIPs_CVs/pull/333))


## input4MIPs CVs v6.6.43 (2025-08-20)


### 🆕 Features

- Registered source IDs for the forthcoming ozone and nitrogen deposition data ([#186](https://github.com/PCMDI/input4MIPs_CVs/pull/186))


## input4MIPs CVs v6.6.42 (2025-08-20)


### 📚 Improved Documentation

- Added DOIs to the dataset overview summary, individual dataset info, delivery summary database view and source ID landing pages ([#322](https://github.com/PCMDI/input4MIPs_CVs/pull/322))

### 🔧 Trivial/Internal Changes

- [#317](https://github.com/PCMDI/input4MIPs_CVs/pull/317), [#322](https://github.com/PCMDI/input4MIPs_CVs/pull/322), [#330](https://github.com/PCMDI/input4MIPs_CVs/pull/330)


## input4MIPs CVs v6.6.41 (2025-08-08)


### 🆕 Features

- Added data for CMIP7 AMIP boundary conditions: PCMDI-AMIP-1-1-10 ([#312](https://github.com/PCMDI/input4MIPs_CVs/pull/312))

### 🐛 Bug Fixes

- Fixed a logic error in how we determined publication status. This fixes the status of a number of datasets which were erroneously marked as retracted. ([#313](https://github.com/PCMDI/input4MIPs_CVs/pull/313))

### 📚 Improved Documentation

- Registered PCMDI-AMIP-1-1-10 in anticipation for new data publication for CMIP7
  Fixed PIK-CMIP-1-0-0 dataset_category type ([#305](https://github.com/PCMDI/input4MIPs_CVs/pull/305))
- Updated to indicate that PCMDI-AMIP-1-1-10 will be the source ID to use for CMIP7 ([#309](https://github.com/PCMDI/input4MIPs_CVs/pull/309))

### 🔧 Trivial/Internal Changes

- [#301](https://github.com/PCMDI/input4MIPs_CVs/pull/301)


## input4MIPs CVs v6.6.40 (2025-08-01)


### 🆕 Features

- Updated the ESGF scrape to reflect the shutdown of the LLNL node ([#285](https://github.com/PCMDI/input4MIPs_CVs/pull/285))


## input4MIPs CVs v6.6.39 (2025-07-16)


### 📚 Improved Documentation

- Updated the scrape of ESGF. The entries for PCMDI-AMIP-1-1-9 now point at esgf-node.ornl.gov, the non-replica datasets on ESGF (previously they pointed at eagle.alcf.anl.gov, which was a replica). ([#279](https://github.com/PCMDI/input4MIPs_CVs/pull/279))

### 🔧 Trivial/Internal Changes

- [#279](https://github.com/PCMDI/input4MIPs_CVs/pull/279)


## input4MIPs CVs v6.6.38 (2025-07-15)


### 🔧 Trivial/Internal Changes

- [#276](https://github.com/PCMDI/input4MIPs_CVs/pull/276), [#277](https://github.com/PCMDI/input4MIPs_CVs/pull/277), [#278](https://github.com/PCMDI/input4MIPs_CVs/pull/278)


## input4MIPs CVs v6.6.37 (2025-07-10)


### 📚 Improved Documentation

- Updated expected delivery date for ozone and nitrogen deposition forcings ([#274](https://github.com/PCMDI/input4MIPs_CVs/pull/274))


## input4MIPs CVs v6.6.36 (2025-07-09)


### 🆕 Features

- Added new source_id PIK-CMIP-1-0-0 in preparation for population data submission ([#258](https://github.com/PCMDI/input4MIPs_CVs/pull/258))
- Added information to the database for the population datasets ([#272](https://github.com/PCMDI/input4MIPs_CVs/pull/272))

### 🎉 Improvements

- Switched to scraping the ESGF index using a public API and updated the ESGF scrape in the process ([#264](https://github.com/PCMDI/input4MIPs_CVs/pull/264))

### 🐛 Bug Fixes

- Fixed CVs for population source ID (the authors had one list level too many) ([#272](https://github.com/PCMDI/input4MIPs_CVs/pull/272))

### 📚 Improved Documentation

- - Updated documentation for the population dataset 
  - Updated contributor documentation to reflect new workflows now that the the ESGF poll uses a public API ([#264](https://github.com/PCMDI/input4MIPs_CVs/pull/264))

  ([#270](https://github.com/PCMDI/input4MIPs_CVs/pull/270))
- - Updated the contributing docs to better reflect NERSC based workflows, point to the newly added environment file and add in the need to check `docs/dataset-info/delivery-summary.json` when adding a new source ID
  - Updated `docs/database-views/input4MIPs_delivery-summary_CMIP6Plus.html` so it is a simple redirect to `docs/database-views/input4MIPs_delivery-summary.html`

  ([#272](https://github.com/PCMDI/input4MIPs_CVs/pull/272))

### 🔧 Trivial/Internal Changes

- [#272](https://github.com/PCMDI/input4MIPs_CVs/pull/272)


## input4MIPs CVs v6.6.35 (2025-06-19)


### 🆕 Features

- Added high-resolution emissions data (published under source ID CEDS-CMIP-2025-04-18 with grid label "gr") ([#256](https://github.com/PCMDI/input4MIPs_CVs/pull/256))


## input4MIPs CVs v6.6.34 (2025-06-18)


### 🆕 Features

- Added CO2 isotopes data under source ID ImperialCollege-3-0 ([#240](https://github.com/PCMDI/input4MIPs_CVs/pull/240))


## input4MIPs CVs v6.6.33 (2025-06-18)


### 🆕 Features

- Release the next version of the biomass burning forcing (source ID: DRES-CMIP-BB4CMIP7-2-1).
  This version fixes a bug in NMVOC bulk for 2023 only.
  No other time slices are affected,
  hence any CMIP7 historical runs which use DRES-CMIP-BB4CMIP7-2-0 are fine and can be used 
  (because the data for DRES-CMIP-BB4CMIP7-2-0 and DRES-CMIP-BB4CMIP7-2-1 
  are identical for the period of the CMIP7 historical simulations i.e. for all of 1850-2021 inclusive). ([#248](https://github.com/PCMDI/input4MIPs_CVs/pull/248))


## input4MIPs CVs v6.6.32 (2025-06-17)


### 🆕 Features

- Updated to the next version of the volcanic forcing (source ID: UOEXETER-CMIP-2-2-1). ([#244](https://github.com/PCMDI/input4MIPs_CVs/pull/244))


## input4MIPs CVs v6.6.31 (2025-06-17)


### ⚠️ Breaking Changes

- Updated to the latest scrape of the ESGF.
  Users: note that we are having issues with the scrape.
  The links to ESGF in the pages remain correct.
  However our database views will be out of date until this is fixed
  so please do not rely on them for checking data availability, go to ESGF directly. ([#254](https://github.com/PCMDI/input4MIPs_CVs/pull/254))


## input4MIPs CVs v6.6.30 (2025-06-17)


### 🔧 Trivial/Internal Changes

- [#253](https://github.com/PCMDI/input4MIPs_CVs/pull/253)


## input4MIPs CVs v6.6.29 (2025-05-23)


### 🆕 Features

- Added new version of the simple plumes based on the latest release of the CEDS data ([#241](https://github.com/PCMDI/input4MIPs_CVs/pull/241))


## input4MIPs CVs v6.6.28 (2025-05-23)


### 📚 Improved Documentation

- Updated the latest CEDS source ID in the delivery summary page ([#245](https://github.com/PCMDI/input4MIPs_CVs/pull/245))


## input4MIPs CVs v6.6.27 (2025-05-05)


### 🆕 Features

- Added new version of anthropogenic emissions (CEDS) data. The previous version contained a bug in gridding of 2022 and 2023 data, so any piControl and historical simulations which have been started do not need to be restarted, but if you haven't started yet, please use this new version. ([#239](https://github.com/PCMDI/input4MIPs_CVs/pull/239))


## input4MIPs CVs v6.6.26 (2025-04-16)


### 🆕 Features

- Added the smoothed biomass burning dataset ([#237](https://github.com/PCMDI/input4MIPs_CVs/pull/237))


## input4MIPs CVs v6.6.25 (2025-04-03)


### 📚 Improved Documentation

- Updated the volcanic forcing documentation ([#234](https://github.com/PCMDI/input4MIPs_CVs/pull/234))


## input4MIPs CVs v6.6.24 (2025-04-03)


### 📚 Improved Documentation

- Updated the solar forcings documentation ([#232](https://github.com/PCMDI/input4MIPs_CVs/pull/232))


## input4MIPs CVs v6.6.23 (2025-04-02)


### 📚 Improved Documentation

- Updated the GHG concentration documentation ([#236](https://github.com/PCMDI/input4MIPs_CVs/pull/236))


## input4MIPs CVs v6.6.22 (2025-04-02)


### 🔧 Trivial/Internal Changes

- [#233](https://github.com/PCMDI/input4MIPs_CVs/pull/233)


## input4MIPs CVs v6.6.21 (2025-03-28)


### 🐛 Bug Fixes

- Updated the database after republication of CEDS data ([#230](https://github.com/PCMDI/input4MIPs_CVs/pull/230))


## input4MIPs CVs v6.6.20 (2025-03-27)


### 📚 Improved Documentation

- Cleaned up the README ([#206](https://github.com/PCMDI/input4MIPs_CVs/pull/206))


## input4MIPs CVs v6.6.19 (2025-03-27)


### 🆕 Features

- Added CEDS-CMIP-2025-03-18 and CEDS-CMIP-2025-03-18-supplemental source ID and data ([#228](https://github.com/PCMDI/input4MIPs_CVs/pull/228))


## input4MIPs CVs v6.6.18 (2025-03-26)


### 🆕 Features

- Added UofMD-landState-3-1-1 source ID and associated data ([#229](https://github.com/PCMDI/input4MIPs_CVs/pull/229))


## input4MIPs CVs v6.6.17 (2025-03-24)


### 🆕 Features

- Added UofMD-landState-3-1 source ID and associated land-use data. ([#213](https://github.com/PCMDI/input4MIPs_CVs/pull/213))

### 🐛 Bug Fixes

- Fixed the licence ID of the DRES-CMIP-BB4CMIP7-2-0 entries in the database (too late for the files). ([#213](https://github.com/PCMDI/input4MIPs_CVs/pull/213))


## input4MIPs CVs v6.6.16 (2025-03-20)


### 📚 Improved Documentation

- Added landing pages for all source IDs (except source IDs that were never published) in `docs/source-id-landing-pages`.
  These can then be linked up with ESGF's metadata using the citation info that is placed next to these landing pages. ([#225](https://github.com/PCMDI/input4MIPs_CVs/pull/225))


## input4MIPs CVs v6.6.15 (2025-03-18)


### 📚 Improved Documentation

- Removed any mention of the AR7 fast track. It has now been clarified ([#222](https://github.com/PCMDI/input4MIPs_CVs/issues/222)) that there is only one set of DECK simulations, hence we only need to mention CMIP7 in our docs, not CMIP7 and a separate AR7 fast track. ([#223](https://github.com/PCMDI/input4MIPs_CVs/pull/223))


## input4MIPs CVs v6.6.14 (2025-03-18)


### 📚 Improved Documentation

- Update links to point to input4mips-cvs.readthedocs.io rather than the now deactivated input4mips-controlled-vocabularies-cvs.readthedocs.io. Note that turning off input4mips-controlled-vocabularies-cvs.readthedocs.io did break the further_info_url value in the volcanic files. Please use the new domain instead. ([#226](https://github.com/PCMDI/input4MIPs_CVs/pull/226))


## input4MIPs CVs v6.6.13 (2025-03-13)


### 📚 Improved Documentation

- Updated documentation for how to use the volcanic forcing. ([#217](https://github.com/PCMDI/input4MIPs_CVs/pull/217))

### 🔧 Trivial/Internal Changes

- [#217](https://github.com/PCMDI/input4MIPs_CVs/pull/217)


## input4MIPs CVs v6.6.12 (2025-03-13)


### 🆕 Features

- Added UCLA-1-0-2 source ID and associated data. ([#194](https://github.com/PCMDI/input4MIPs_CVs/pull/194))
- Added DRES-CMIP-BB4CMIP7-2-0 and CR-CMIP-1-0-0 source IDs and associated data. ([#197](https://github.com/PCMDI/input4MIPs_CVs/pull/197))
- Added the UOEXETER-CMIP-2-0-0 source ID and associated data. ([#204](https://github.com/PCMDI/input4MIPs_CVs/pull/204))

### 🐛 Bug Fixes

- Fix DOI associated with Uni. Exeter publications ([#205](https://github.com/PCMDI/input4MIPs_CVs/pull/205))

### 📚 Improved Documentation

- Updated the documentation for biomass burning emissions and greenhouse gas concentrations based on the CMIP7 data releases. ([#197](https://github.com/PCMDI/input4MIPs_CVs/pull/197))
- Add DOI information to the database views. ([#205](https://github.com/PCMDI/input4MIPs_CVs/pull/205))


## input4MIPs CVs v6.6.11 (2025-02-26)


### 🆕 Features

- Added the "authors" field to each source ID. This field provides a machine-readable set of information about the author of the dataset identified by each source ID. ([#195](https://github.com/PCMDI/input4MIPs_CVs/pull/195))

### 🎉 Improvements

- Added an "authors" field to the source ID entries to allow DOI entries to be auto-generated (underlying discussion: https://github.com/PCMDI/input4MIPs_CVs/issues/177). ([#195](https://github.com/PCMDI/input4MIPs_CVs/pull/195))
- Update the source ID CVs so they contain all information required for creating DOIs. ([#200](https://github.com/PCMDI/input4MIPs_CVs/pull/200))

### 🐛 Bug Fixes

- Fixed up incorrect MIP era entry for SOLARIS-HEPPA-CMIP-4-6 in the `CVs/input4MIPs_source_id.json` ([#198](https://github.com/PCMDI/input4MIPs_CVs/pull/198))

### 📚 Improved Documentation

- Fixed minor bugs in the docs (incorrect cross-reference in the CHANGELOG and incorrect information about what version of simple plumes to use for testing). ([#193](https://github.com/PCMDI/input4MIPs_CVs/pull/193))
- - Added database views for the CMIP7 mip era (previous views were CMIP6Plus only).
  - Fixed up the source ID for SOLARIS-HEPPA in the CVs and the delivery summary view.

  ([#199](https://github.com/PCMDI/input4MIPs_CVs/pull/199))


## input4MIPs CVs v6.6.10 (2025-02-24)


### 🆕 Features

- Added SOLARIS-HEPPA 4.6, the first CMIP7 AR7 fast-track dataset. ([#183](https://github.com/PCMDI/input4MIPs_CVs/pull/183))

### 📚 Improved Documentation

- - Put the datasets to use for AR7 CMIP7 fast track first in docs. For datasets which don't have AR7 CMIP7 datasets yet, the testing datasets are still in the docs, they're just further down now (because these docs are less relevant).
  - Directed users to use [the new issue template](https://github.com/PCMDI/input4MIPs_CVs/issues/new?template=data_issue.md) for creating issues that report issues with datasets to help streamline things and capture key information.

  ([#183](https://github.com/PCMDI/input4MIPs_CVs/pull/183))

### 🔧 Trivial/Internal Changes

- [#190](https://github.com/PCMDI/input4MIPs_CVs/pull/190)


## input4MIPs CVs v6.6.9 (2025-02-14)


### 🆕 Features

- Added UCLA-1-0-1 and associated data, source IDs and institution ID to the CVs. ([#164](https://github.com/PCMDI/input4MIPs_CVs/pull/164))


## input4MIPs CVs v6.6.8 (2025-02-14)


### 🗑️ Deprecations

- Deprecated UOEXETER-CMIP-1-3-0 data. ([#180](https://github.com/PCMDI/input4MIPs_CVs/pull/180))

### 🆕 Features

- Added UOEXETER-CMIP-1-3-1 data. ([#180](https://github.com/PCMDI/input4MIPs_CVs/pull/180))

### 🔧 Trivial/Internal Changes

- [#180](https://github.com/PCMDI/input4MIPs_CVs/pull/180), [#185](https://github.com/PCMDI/input4MIPs_CVs/pull/185)


## input4MIPs CVs v6.6.7 (2025-02-07)


### 📚 Improved Documentation

- Updated expected delivery dates for ozone and nitrogen deposition forcing. ([#179](https://github.com/PCMDI/input4MIPs_CVs/pull/179))

### 🔧 Trivial/Internal Changes

- [#179](https://github.com/PCMDI/input4MIPs_CVs/pull/179)


## input4MIPs CVs v6.6.6 (2025-02-03)


### 🆕 Features

- Added UOEXETER-CMIP-1-3-0, i.e. the next release of the volcanic forcing. ([#178](https://github.com/PCMDI/input4MIPs_CVs/pull/178))

### 🔧 Trivial/Internal Changes

- [#178](https://github.com/PCMDI/input4MIPs_CVs/pull/178)


## input4MIPs CVs v6.6.5 (2025-01-09)


### 🆕 Features

- Added source ID UOEXETER-CMIP-1-2-0 to the CVs and associated data to the database. ([#174](https://github.com/PCMDI/input4MIPs_CVs/pull/174))

### 🐛 Bug Fixes

- Added uoexeter to the institution IDs CVs. ([#174](https://github.com/PCMDI/input4MIPs_CVs/pull/174))

### 📚 Improved Documentation

- - Added the link to the [external volcanic forcing documentation](https://docs.google.com/document/d/1blX5kv0We1BteqWzMKs0OuhazAcAonay/edit?usp=sharing&ouid=104358532925985160745&rtpof=true&sd=true)
  - Fixed the ESGF link in the greenhouse gas concentrations overview

  ([#174](https://github.com/PCMDI/input4MIPs_CVs/pull/174))


## input4MIPs CVs v6.6.4 (2025-01-07)


### 📚 Improved Documentation

- Updated anthropogenic emissions, i.e. CEDS, documentation. ([#169](https://github.com/PCMDI/input4MIPs_CVs/pull/169))


## input4MIPs CVs v6.6.3 (2024-12-20)


### 📚 Improved Documentation

- Updated simple plume info in the delivery summary. ([#170](https://github.com/PCMDI/input4MIPs_CVs/pull/170))


## input4MIPs CVs v6.6.2 (2024-12-19)


### 🆕 Features

- Added guidance for aerosol optical properties, i.e. MAC simple plumes users. ([#165](https://github.com/PCMDI/input4MIPs_CVs/pull/165))

### 📚 Improved Documentation

- Added basic examples of how to download data from ESGF. ([#166](https://github.com/PCMDI/input4MIPs_CVs/pull/166))
- Fixed up delivery summary for anthropogenic emissions (CEDS). ([#167](https://github.com/PCMDI/input4MIPs_CVs/pull/167))


## input4MIPs CVs v6.6.1 (2024-12-18)


### 🗑️ Deprecations

- Captured retractions of parts of the CEDS-CMIP-2024-10-21 data. ([#159](https://github.com/PCMDI/input4MIPs_CVs/pull/159))
- - Retracted CR-CMIP-0-3-0.
  - Retracted bulk NMVOC from CEDS-CMIP-2024-11-25.

  ([#162](https://github.com/PCMDI/input4MIPs_CVs/pull/162))

### 🆕 Features

- Added the SOLARIS-HEPPA-CMIP-4-5 dataset. ([#159](https://github.com/PCMDI/input4MIPs_CVs/pull/159))
- Added CEDS-CMIP-2024-11-25 and CEDS-CMIP-2024-11-25-supplemental data. ([#161](https://github.com/PCMDI/input4MIPs_CVs/pull/161))
- Added the CR-CMIP-0-4-0 dataset. ([#162](https://github.com/PCMDI/input4MIPs_CVs/pull/162))

### 📚 Improved Documentation

- Added information about which source ID to use for which phase of CMIP7 in the [dataset overviews](dataset-overviews) section. ([#151](https://github.com/PCMDI/input4MIPs_CVs/pull/151))
- Simplified the description of the testing phase in the dataset overview pages and renamed 'AR7 fast track' to 'CMIP7 AR7 fast track' to avoid confusion. ([#157](https://github.com/PCMDI/input4MIPs_CVs/pull/157))
- - Fixed up the broken "Database views homepage" link in the database views pages
  - Updated the delivery summary view to include a link to our internal documentation pages
  - Updated the greenhouse gas concentration data overview to include the mapping between CMIP6, CMIP7 and 'normal' names

  ([#160](https://github.com/PCMDI/input4MIPs_CVs/pull/160))

### 🔧 Trivial/Internal Changes

- [#160](https://github.com/PCMDI/input4MIPs_CVs/pull/160)


## input4MIPs CVs v6.6.0 (2024-11-12)


### 🆕 Features

- - Added preliminary CEDS data to the database. See the docs (specifically dataset overviews) for details.
  - Added preliminary CEDS data source IDs: "CEDS-CMIP-2024-10-21" and "CEDS-CMIP-2024-10-21-supplemental".

  ([#156](https://github.com/PCMDI/input4MIPs_CVs/pull/156))

### 🎉 Improvements

- Re-validated database with the new version of input4mips-validation.
  The validation status should be more sensible now. ([#155](https://github.com/PCMDI/input4MIPs_CVs/pull/155))

### 📚 Improved Documentation

- Updated expected anthropogenic emissions delivery date. ([#148](https://github.com/PCMDI/input4MIPs_CVs/pull/148))
- - Improved the [usage documentation for users][usage-as-a-data-user]
  - Added an [overview of the GHG concentrations][greenhouse-gas-concentrations]
  - Added an [overview of the solar data][solar]
  - Added placeholder docs for all other data providers in [the dataset overviews][dataset-overviews]
  - Fixed up sub-scripts in docs and related HTML files
  - Fixed a typo in the post-publication comment for "SOLARIS-HEPPA-CMIP-4-3"

  ([#150](https://github.com/PCMDI/input4MIPs_CVs/pull/150))
- Added google analytics to the docs. ([#153](https://github.com/PCMDI/input4MIPs_CVs/pull/153))
- - Marked placeholder CEDS source IDs "CEDS-CMIP-2024-07-08" and "CEDS-CMIP-2024-07-08-supplemental" as never published.
  - Updated the usage instructions in `scripts/pmount-database-generation/db-add-tree.sh`
  - Updated the HTML generation to handle data sets that have multiple source IDs.

  ([#156](https://github.com/PCMDI/input4MIPs_CVs/pull/156))

### 🔧 Trivial/Internal Changes

- [#145](https://github.com/PCMDI/input4MIPs_CVs/pull/145)


## input4MIPs CVs v6.5.23 (2024-10-22)


### 🆕 Features

- Added SOLARIS-HEPPA-CMIP-4-4 dataset ([#137](https://github.com/PCMDI/input4MIPs_CVs/pull/137))

### 📚 Improved Documentation

- - Updated SOLARIS-HEPPA-CMIP-4-3 status (this dataset has been retracted)
  - Fixed missing license_id for UofMD-landState-3-0
  - Fixed missing license_id for DRES-CMIP-BB4CMIP1-1-0

  ([#137](https://github.com/PCMDI/input4MIPs_CVs/pull/137))


## input4MIPs CVs v6.5.22 (2024-10-18)


### 📚 Improved Documentation

- - Added a placeholder for population inputs.
  - Increased the default number of entries shown on the table views to 25 to accomodate the new dataset.

  ([#132](https://github.com/PCMDI/input4MIPs_CVs/pull/132))
- - Updated DRES-CMIP-BB4CMIP7-1-0 dataset status.
  - Added scripts/pmount-database-generation/db-add-tree-bb-workaround.sh to deal with <variable_id> format inconsistency for 4 DRES datasets.

  ([#134](https://github.com/PCMDI/input4MIPs_CVs/pull/134))

### 🔧 Trivial/Internal Changes

- [#129](https://github.com/PCMDI/input4MIPs_CVs/pull/129), [#130](https://github.com/PCMDI/input4MIPs_CVs/pull/130), [#131](https://github.com/PCMDI/input4MIPs_CVs/pull/131)


## input4MIPs CVs v6.5.21 (2024-10-04)


### ⚠️ Breaking Changes

- Re-named the ESGF scrape from `Database/input-data/esgf.json` to `Database/input-data/esgf-input4MIPs.json`. ([#113](https://github.com/PCMDI/input4MIPs_CVs/pull/113))

### 🆕 Features

- Added the UOEXETER-CMIP-1-1-2 source ID. ([#117](https://github.com/PCMDI/input4MIPs_CVs/pull/117))
- Added source IDs for the anthropogenic emissions data. ([#119](https://github.com/PCMDI/input4MIPs_CVs/pull/119))
- Added the published volcanic University of Exeter (UOEXETER-CMIP-1-1-3) entries ([#120](https://github.com/PCMDI/input4MIPs_CVs/pull/120))
- Registered the "UofMD-landState-3-0" source ID. University of Maryland is providing land-use change relevant variables. ([#121](https://github.com/PCMDI/input4MIPs_CVs/pull/121))

### 📚 Improved Documentation

- Moved most of the `README`'s content into the docs.
  This helps avoid broken links in future,
  because links don't always play nice with GitHub's homepage rendering. ([#109](https://github.com/PCMDI/input4MIPs_CVs/pull/109))
- Added a delivery summary view to our docs.
  This provides information about when different datasets are expected to be delivered. ([#111](https://github.com/PCMDI/input4MIPs_CVs/pull/111))
- Update the delivery status view of the datasets. ([#119](https://github.com/PCMDI/input4MIPs_CVs/pull/119))
- Updated the status of dataset publication. ([#126](https://github.com/PCMDI/input4MIPs_CVs/pull/126))
- - Added land-use change information now that it's published on ESGF.
  - Clarified the ESGF publication status in the delivery summary view.

  ([#127](https://github.com/PCMDI/input4MIPs_CVs/pull/127))

### 🔧 Trivial/Internal Changes

- [#108](https://github.com/PCMDI/input4MIPs_CVs/pull/108), [#116](https://github.com/PCMDI/input4MIPs_CVs/pull/116), [#119](https://github.com/PCMDI/input4MIPs_CVs/pull/119), [#122](https://github.com/PCMDI/input4MIPs_CVs/pull/122), [#127](https://github.com/PCMDI/input4MIPs_CVs/pull/127)


## input4MIPs CVs v6.5.20 (2024-08-19)


### 🆕 Features

- Added post-publication note that explains why SOLARIS-HEPPA-CMIP-4-2 was deprecated. ([#91](https://github.com/PCMDI/input4MIPs_CVs/pull/91))
- Added the "never_published" publication status. Applied this to the SOLARIS-HEPPA-4-1 dataset. ([#95](https://github.com/PCMDI/input4MIPs_CVs/pull/95))

### 🐛 Bug Fixes

- Manually added a fix to the licence ID for `MRI-JRA55-do-1-6-0`, `PCMDI-AMIP-1-1-9`, `SOLARIS-HEPPA-CMIP-4-2` and `SOLARIS-HEPPA-CMIP-4-3`.
  Note that this fix appears in the database only.
  The underlying file entries in `Database/input-data/pmount` still reflect the files as they appear on disk. ([#94](https://github.com/PCMDI/input4MIPs_CVs/pull/94))

### 📚 Improved Documentation

- Added the post-publication comment to the datasets view. ([#91](https://github.com/PCMDI/input4MIPs_CVs/pull/91))
- Added a source ID level HTML table view. See `docs/input4MIPs_source-id_CMIP6Plus.html`. ([#92](https://github.com/PCMDI/input4MIPs_CVs/pull/92))
- Added links to our different database views to our README and as the header of our HTML pages.
  Also made the "latest" column more obvious in our database views.
  Also tried to use "input4MIPs" rather than "Input4MIPs" throughout. ([#95](https://github.com/PCMDI/input4MIPs_CVs/pull/95))
- Add Read the Docs build of the docs. ([#105](https://github.com/PCMDI/input4MIPs_CVs/pull/105))

### 🔧 Trivial/Internal Changes

- [#69](https://github.com/PCMDI/input4MIPs_CVs/pull/69), [#103](https://github.com/PCMDI/input4MIPs_CVs/pull/103), [#104](https://github.com/PCMDI/input4MIPs_CVs/pull/104), [#106](https://github.com/PCMDI/input4MIPs_CVs/pull/106)


## input4MIPs CVs v6.5.19 (2024-08-14)


### ⚠️ Breaking Changes

- Re-named "long_name" to "full_name" in `CVs/input4MIPs_target_mip.json` ([#78](https://github.com/PCMDI/input4MIPs_CVs/pull/78))

### 🆕 Features

- Registered the "UOEXETER-CMIP-0-1-0" source ID.
  University of Exeter is providing volcanic eruption relevant variables (emissions and aerosol optical properties). ([#83](https://github.com/PCMDI/input4MIPs_CVs/pull/83))
- - Added published SOLARIS-HEPPA-4-3 files.

  - Added support for the removal of dataset placeholders to our database updating tool.

  ([#84](https://github.com/PCMDI/input4MIPs_CVs/pull/84))
- Added CR-CMIP-0-3-0 files to our database. ([#85](https://github.com/PCMDI/input4MIPs_CVs/pull/85))

### 📚 Improved Documentation

- Fixed reference to how validation is performed using input4MIPs in the README ([#74](https://github.com/PCMDI/input4MIPs_CVs/pull/74))
- Remove placeholder dataset entries from the files view (`docs/input4MIPs_files_CMIP6Plus.html`) ([#79](https://github.com/PCMDI/input4MIPs_CVs/pull/79))
- Updated docs about updating the database and generating the HTML files. ([#84](https://github.com/PCMDI/input4MIPs_CVs/pull/84))

### 🔧 Trivial/Internal Changes

- [#81](https://github.com/PCMDI/input4MIPs_CVs/pull/81), [#83](https://github.com/PCMDI/input4MIPs_CVs/pull/83), [#84](https://github.com/PCMDI/input4MIPs_CVs/pull/84)


## input4MIPs CVs v6.5.18 (2024-08-05)


No significant changes.


## input4MIPs CVs v6.5.17 (2024-08-05)


No significant changes.


## input4MIPs CVs v6.5.16 (2024-08-05)


No significant changes.


## input4MIPs CVs v6.5.15 (2024-08-05)


No significant changes.


## input4MIPs CVs v6.5.14 (2024-08-05)


No significant changes.


## input4MIPs CVs v6.5.13 (2024-08-05)


### 🔧 Trivial/Internal Changes

- [#73](https://github.com/PCMDI/input4MIPs_CVs/pull/73)


## input4MIPs CVs v6.5.12 (2024-08-05)


No significant changes.


## input4MIPs CVs v6.5.11 (2024-08-05)


### 🔧 Trivial/Internal Changes

- [#72](https://github.com/PCMDI/input4MIPs_CVs/pull/72)
