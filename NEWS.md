# opendrg 0.1.0

* Initial CRAN release.
* **CMS MS-DRG Engine**: Verified record-by-record against CMS's official Java grouper across bundled versions `43.0`, `43.1`, and `44.0` (`msdrg_group()`, `msdrg_tables()`, `msdrg_import_cms()`).
* **NHS England HRG4+ Engine**: Verified against NHS England's published expected outputs across all seven care settings — inpatient episodes and spells (`apc`), outpatients (`nac`), emergency medicine (`em`), adult/paediatric/neonatal critical care (`acc`, `pcc`, `ncc`), and renal dialysis (`nrd`) — for `2024-25-nc` and `2025-26-lp`.
* **NHS England Prescribed Specialised Services (PSS / PSO)**: Bundled `2025-26` and `2025-26-v2` rule engines (`pso_flag_apc()`, `pso_flag_nac()`).
* **OMOP CDM & Spanish CMBD Adapters**: Lazy read-only `dbplyr` adapters and quality diagnostics for `CDMConnector` references and `CohortConstructor` cohorts (`omop_msdrg()`, `omop_hrg()`, `omop_msdrg_quality()`, `omop_hrg_quality()`), plus Spanish RAE-CMBD support (`cmbd_read()`, `cmbd_to_msdrg()`).
