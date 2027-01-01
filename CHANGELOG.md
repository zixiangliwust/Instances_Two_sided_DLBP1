# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.3.0] - 2027-01-01

### Added
- `Instances_setup_0.25_variability/`, `Instances_setup_0.50_variability/`, `Instances_setup_0.75_variability/` and `Instances_setup_1.00_variability/` — 352 two-sided disassembly instances with sequence-dependent setup times from Çil, Kızılay, Li and Öztop (2022). Each source file that listed several cycle times was split into one file per cycle time.

## [1.2.0] - 2026-12-26

### Added
- Expanded README documentation for the two-sided disassembly line balancing instances using `Descriptions of instance set.docx`.
- Tracked `Descriptions of instance set.docx` as the source instance description.
- Added the team GitHub repositories link and a document index entry for the DOCX description.

### Changed
- Corrected conference metadata for reference [2] and standardized README formatting.

## [1.1.0] - 2026-10-21

### Changed
- Unified the instance file format across the entire dataset:
  - All `<tag>` header labels are now lowercased (e.g., `Precedence relations` -> `precedence relations`).
  - `number of mated-station` and `mated-station number` are consolidated to `number of mated-stations`; `number of stations` is left unchanged.
  - Every file now ends with exactly one `<end>` tag; trailing blank lines are removed while internal blank lines are preserved.
- Precedence relations (both the `i,j` and `i j 1` forms) and the task-time column layouts are intentionally left unchanged to keep downstream parsers compatible.


## [1.0.0] - 2026-10-12

### Added
- Unified project documentation: add CHANGELOG.md (this file) and a single-line VERSION, and append a documentation index to README.
