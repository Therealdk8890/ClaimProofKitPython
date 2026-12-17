# ClaimProofKit — Python implementation

**Apache-2.0 licensed** · Evidence-bound claim verification · Zero runtime dependencies

ClaimProofKit implements **Claim Proof Specification v1**: it checks whether the material claims in a generated document are supported by supplied evidence, and blocks publication when claims are unsupported or when no material claims can be extracted. It uses only the Python standard library at runtime.

The Swift [ClaimProofKit](https://github.com/Therealdk8890/ClaimProofKit) is the reference implementation. This Python implementation is held in **locked parity** with it through the golden vectors under `conformance/vectors`. Fingerprints, verifier verdicts, and canonical payload bytes are checked across both implementations.

## License

ClaimProofKit is licensed under the [Apache License, Version 2.0](LICENSE). You may use, modify, distribute, and include it in commercial products subject to the license terms. **No separate production-use license is required.** See [NOTICE](NOTICE) and [Licensing and commercial use](COMMERCIAL_LICENSING.md).

The Apache-2.0 license applies to the code in this repository; it does not grant rights to project trademarks or imply endorsement.

## Install from PyPI

Use Python 3.9+ and install the CLI in a fresh environment.

```sh
python -m pip install --upgrade claimproofkit==0.1.1
```

Save this example as `input.json`.

```json
{
  "document": "The court denied the request for an extension.",
  "evidence": [{
    "id": "order-1",
    "source": "Scheduling Order",
    "sourceType": "courtRecord",
    "text": "The court denied the request for an extension."
  }]
}
```

```sh
claimproofkit verify input.json
```

The matching passage should pass (exit `0`). Change only the document to say
`granted` instead of `denied` and run it again. Expect a blocked report
(exit `2`). An unreadable input returns `65`.

For development and conformance testing, install the repository with its development extra as shown below.

### 0.1.1 publication record

The [PyPI release](https://pypi.org/project/claimproofkit/0.1.1/#files) was published on 2026-10-14 UTC by [GitHub Actions run 38501716429](https://github.com/Therealdk8890/ClaimProofKitPython/actions/runs/38501716429) from commit [`1153f3d`](https://github.com/Therealdk8890/ClaimProofKitPython/commit/1153f3d911ed083cd09bd4048c43f596cb168eb9). The Git tag [`v0.1.1`](https://github.com/Therealdk8890/ClaimProofKitPython/tree/v0.1.1) points to the preceding commit [`3c594d6`](https://github.com/Therealdk8890/ClaimProofKitPython/commit/3c594d6ff573f70a6ca5ec63f58e6098237186af), where `pyproject.toml` still declares `0.1.0`. The [comparison](https://github.com/Therealdk8890/ClaimProofKitPython/compare/3c594d6ff573f70a6ca5ec63f58e6098237186af...1153f3d911ed083cd09bd4048c43f596cb168eb9) shows only the version bump. Use the PyPI files to install 0.1.1 and the publishing commit to inspect its source; the tag alone does not reproduce the published package version.

| PyPI artifact | SHA-256 | Publishing provenance |
| --- | --- | --- |
| `claimproofkit-0.1.1-py3-none-any.whl` | `26fc536e0964946a898d69fe1fb512113fc2bd73424d2acad03daf8d35b144aa` | [Wheel record](https://pypi.org/integrity/claimproofkit/0.1.1/claimproofkit-0.1.1-py3-none-any.whl/provenance) |
| `claimproofkit-0.1.1.tar.gz` | `e1f5519b551092e630e13c16fb43a68bdaa538141aab1916916e5457cecbf58d` | [Source archive record](https://pypi.org/integrity/claimproofkit/0.1.1/claimproofkit-0.1.1.tar.gz/provenance) |

This records publication provenance and artifact identity, not a reproducible build, runtime qualification, or independent validation.

## Install and test

```sh
git clone https://github.com/Therealdk8890/ClaimProofKitPython.git
cd ClaimProofKitPython
python -m pip install -e ".[dev]"
pytest
python conformance/run_conformance.py
```

## Verify a document

A document with no extractable material claims is **not** considered safe to publish. A successful verification gate requires at least one claim, and every extracted claim must have an approved verdict. This avoids treating an empty or unrecognized document as verified by vacuous success.

```python
from claimproofkit import ClaimVerifier, EvidencePassage, SourceType

evidence = [
    EvidencePassage(
        id="order-1",
        source="Scheduling Order",
        source_type=SourceType.COURT_RECORD,
        text="The court denied the request for an extension.",
    )
]
report = ClaimVerifier().verify_document(
    "The court denied the request for an extension.", evidence
)
assert report.is_safe_to_publish
```

The CLI accepts one input JSON file or a folder of input JSON files. Each JSON file must contain the usual `document` string and `evidence` array. Folder mode checks top-level `*.json` files in filename order, prints a report for every file, and returns a failing exit code if any document is blocked or unreadable. It does not recursively scan subfolders.

```sh
# Verify one document
claimproofkit verify input.json

# Verify every JSON document directly inside ./documents
claimproofkit verify ./documents

# Optional: write one provenance trace per document into ./traces
claimproofkit verify ./documents --provenance ./traces

# Benchmark a corpus
claimproofkit benchmark corpus.json [--json]
```

The CLI exposes the same core verification semantics and exit codes as the Swift binary (0 published, 2 blocked, 3 benchmark gate failed, 64 usage, 65 unreadable input, 73 trace write failed). In folder mode, exit code 0 means **every** discovered JSON document passed; 2 means at least one document was blocked; 65 means at least one document could not be read or parsed; 73 means a requested provenance trace could not be written.

## Working with DProvenanceKit

`claimproofkit.provenance` exports a verification run as a DProvenanceKit-compatible trace, identical to the Swift bridge's output: stable `cpk_*` event vocabulary, canonical payload bytes (Trace Specification v1 §2), lineage edges, and the §5 run fingerprint.

```python
from claimproofkit import ProvenanceExporter, VerificationPolicy

trace = ProvenanceExporter().trace(report, VerificationPolicy())
trace.events_json()    # decodes as [TraceEvent<AnyTraceableEvent>] in Swift DProvenanceKit
trace.manifest_json()  # full manifest with fingerprints and edges
```

The conformance runner proves the fingerprint against the real Python [dprovenancekit](https://github.com/Therealdk8890/DProvenanceKitPython) package when it is importable: recording the trace through its SQLite store reproduces the bridge's run fingerprint byte-for-byte. The same trace fingerprints identically in Swift ClaimProofKit, Swift DProvenanceKit, and Python dprovenancekit.

## Changing locked behavior

Specification changes originate in the Swift repo ([`Docs/PROOF_SPEC_V1.md`](https://github.com/Therealdk8890/ClaimProofKit/blob/main/Docs/PROOF_SPEC_V1.md)): bump the spec/verifier version there, regenerate vectors, then re-sync here with `conformance/sync-vectors.sh` and update this implementation to conform.
