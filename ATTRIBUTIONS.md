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
