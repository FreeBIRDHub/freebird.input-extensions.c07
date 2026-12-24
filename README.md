# freebird.input-extensions.c07

SM Cubes 2.0 module in the v1.3.0 publication.

Repository: https://github.com/FreeBIRDHub/freebird.input-extensions.c07

Import `prototype_repo_manifest.json` using the standard module repository workflow.

The manifest declares this module and its immediate dependencies at the coordinated release tag.

Content is selected from [OpenSINT_COREP_SMC2](https://github.com/RBirdwatcher/OpenSINT_COREP_SMC2/tree/c4454fae9961686085f1bc4988bde0a777217051) and converted to the current SM Cubes 2.0 headers. `PUBLICATION_PROVENANCE.json` records the source revision, selection rule, conversions and payload checksums.

`C07_INPUT_RECORDS.md` describes the records `CNTRPRTY_OR_ISSR_EXPSR_RSK_EXPSR_DT` holds: the figures a bank's credit risk engine has already calculated, one record per exposure and stage, how substitution inflows and outflows are stored, and what the report's sums assume. Each record carries its exposure class (`EXPSR_CLSS`, input subdomain `EXPSR_CLSS_domain`).

`CRDT_OR_CTRPRTY_RSK_EXPSR_DT_RSK_MTGNT_ASSGNMNT` assigns what mitigates the credit risk of an exposure risk data record: either an instrument role (a guarantee, held as an instrument: the `Instrument_*` key items point at `INSTRMNT_RL`) or a collateral (the `Collateral_*` key items point at `CLLTRL`), never both.
