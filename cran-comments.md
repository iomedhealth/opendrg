## CRAN Submission

This is a new submission (initial release of `opendrg` v0.1.0).

## Test environments
* local macOS (aarch64-apple-darwin, R 4.6.1)
* GitHub Actions CI (ubuntu-latest, macos-latest, windows-latest)

## R CMD check results

0 errors | 0 warnings | 1 note

* `New submission`

## Notes for CRAN maintainers
* `opendrg` evaluates hospital casemix classifications (CMS MS-DRG, NHS England HRG4+, and NHS England Prescribed Specialised Services) in pure R directly from official published rule tables, without vendor or platform-specific binaries, including read-only `dbplyr` adapters for Observational Medical Outcomes Partnership (OMOP) Common Data Model (CDM) databases.
* Bundled rule tables in `inst/extdata/` (~1.3 MB total) are derived from publicly released US Federal Government CMS MS-DRG specifications (public domain) and UK NHS England National Casemix Office workbooks published under the Open Government Licence v3.0 (compatible with MIT).
