# Attributions

This benchmark corpus is derived from third-party datasets. Each is credited below as required
by its license. Per-document provenance (upstream id, source revision, license) is in
`ground_truth/corpus_manifest.json`.

## lazyc/READoc

- **Citation:** READoc: A Unified Benchmark for Realistic Document Structured Extraction (arXiv:2409.05137)
- **Source:** https://huggingface.co/datasets/lazyc/READoc
- **License:** MIT
- **Used here:** 2217 accepted documents (per-doc).
- **Modifications:** ground truth normalized to canonical GFM (see README → How the data was modified). Derived GT is a derivative work under the upstream license.

## llamaindex/ParseBench

- **Citation:** ParseBench: A Document Parsing Benchmark for AI Agents, Zhang et al. (arXiv:2604.08538)
- **Source:** https://huggingface.co/datasets/llamaindex/ParseBench
- **License:** Apache-2.0
- **Used here:** 304 accepted documents (reference).
- **Modifications:** ground truth normalized to canonical GFM (see README → How the data was modified). Derived GT is a derivative work under the upstream license.

## bsmock/FinTabNet.c

- **Citation:** Smock et al., "Aligning benchmark datasets for table structure recognition", ICDAR 2023 (arXiv:2303.00716)
- **Source:** https://huggingface.co/datasets/bsmock/FinTabNet.c
- **License:** CDLA-Permissive-2.0
- **Used here:** 80 accepted documents (vendor).
- **Modifications:** ground truth normalized to canonical GFM (see README → How the data was modified). Derived GT is a derivative work under the upstream license.

## federalregister.gov

- **Citation:** U.S. Federal Register (OFR/GPO), federalregister.gov — U.S. Government work, public domain (17 U.S.C. §105)
- **Source:** https://www.federalregister.gov
- **License:** US-PD (17 U.S.C. §105)
- **Used here:** 31 accepted documents (vendor).
- **Modifications:** ground truth normalized to canonical GFM (see README → How the data was modified). Derived GT is a derivative work under the upstream license.

## WordPerfect corpus (`wordperfect/`)

Vendored WordPerfect-family test files. Per-file provenance (upstream path, revision, format/version) is in
`wordperfect/PROVENANCE.md`.

### apache/tika

- **Source:** https://github.com/apache/tika — `tika-parser-miscoffice-module` test documents
- **License:** Apache-2.0
- **Used here:** `wp50.wp`, `wp51.wp`, `wp6.wpd` (WordPerfect 5.0 / 5.1 / 6.x).
- **Modifications:** none to the source files. Markdown/plaintext ground truth is derived (see `wordperfect/PROVENANCE.md`).

### LibreOffice/core (writerperfect)

- **Source:** https://github.com/LibreOffice/core — `writerperfect/qa/unit/data` (libwpd / libwpg test data)
- **License:** MPL-2.0
- **Used here:** `wp42.wp`, `wp_mac1.wpd`, `wp_mac3.wpd`, `graphic_v1.wpg`, `cve_2015_1760_1.wpd`, `cve_2015_1760_2.wpd`, `cve_2007_1735_1.wpd`.
- **Modifications:** none to the source files. Ground truth is derived where applicable.

### OPF format corpus

- **Source:** https://github.com/ross-spencer/opf-format-corpus — `format-corpus/office/wordprocessing/wpd`
- **License:** CC0 (public-domain dedication; corpus README)
- **Used here:** `corel_wp6.wpd` (from `TOPOPREC.WPD`).
- **Modifications:** none to the source file. Ground truth is derived (see `wordperfect/PROVENANCE.md`).

### ImageMagick

- **Source:** https://github.com/ImageMagick/ImageMagick — `PerlMagick/t/input.wpg`
- **License:** ImageMagick License (an Apache-2.0 derivative; permissive, attribution-only) — https://imagemagick.org/license/
- **Used here:** `graphic_v2.wpg` (WordPerfect Graphics 2.0).
- **Modifications:** none to the source file.
