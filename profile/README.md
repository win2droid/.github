# Win2Droid

**Researching and documenting PC game compatibility on Android.**

Win2Droid is a community-oriented project for collecting reproducible compatibility observations and benchmark results for PC games running on Android through Windows-compatibility frontends. It aims to make device, frontend, runtime, graphics-driver, game-configuration and test-environment details visible alongside measured results.

## Project components

| Repository | Purpose |
|---|---|
| [**atlas**](https://github.com/win2droid/atlas) | Website, platform API, game/device catalogue, submissions, upload security, moderation and publication. |
| [**benchmark-engine**](https://github.com/win2droid/benchmark-engine) | Frontend diagnostic parsers, normalized configuration facts, telemetry validation and deterministic benchmark calculations. |
| [**analysis**](https://github.com/win2droid/analysis) | Optional evidence-bound analysis of benchmark results, malware scan reports and security workflow findings. |

## How the components work together

```mermaid
flowchart TD
  A[Atlas website and API] --> B[Private upload quarantine]
  B --> C[Security scanning and bounded extraction]
  C --> D[Benchmark engine]
  D --> E[Validated facts and deterministic metrics]
  E --> F[Optional analysis service]
  E --> G[Human moderation]
  F --> G
  G --> H[Public compatibility catalogue]
```

## Project principles

- **Reproducibility:** publish the relevant game build, device identity, frontend/runtime configuration and test conditions with each result.
- **Evidence before assumptions:** distinguish configured, detected, loaded, effective, observed and user-reported settings. Missing evidence stays unknown.
- **Deterministic measurements:** benchmark metrics come from validated telemetry and versioned algorithms, not generated explanations.
- **Security by design:** never execute uploaded game binaries or archive members; keep original uploads private and apply bounded extraction and malware scanning.
- **AI as an assistant, not an authority:** analysis can explain evidence and flag anomalies, but cannot calculate or overwrite metrics, override scanner verdicts or publish submissions.
- **Transparent limitations:** label planned, incomplete, unverified and unsupported functionality accurately.

## Contributing

Start with the repository README and contribution guide for the component you are changing. Cross-component changes must update the relevant versioned contract and include compatibility tests. Use sanitized or synthetic diagnostic fixtures only; do not commit personal data, original uploads, executable game files, credentials or private scanner reports.

## Project status

The repositories currently establish the initial architecture, documentation and service/package skeletons. Frontend parsing, benchmark calculations, upload processing, model-provider integration and public submission workflows are not yet production-complete. Check each repository's README and issue tracker before relying on a feature.

## Contact and security

Use GitHub Issues or Discussions for general project questions. For responsible vulnerability reports, use GitHub's private vulnerability reporting on the relevant public repository. Do not post private uploads, malware samples, credentials or personal diagnostic logs in public issues.
