# Contributing

Thank you for considering a contribution to QBIT NOVA Native.

## Before opening a change

- Read the project README and the architecture notes in `docs/`.
- Keep the software-virtual-QCPU boundary explicit. Do not describe this project as physical quantum hardware.
- Keep hardware-dependent behavior fail-closed and document the hardware/driver assumptions.
- Avoid adding secrets, credentials, private keys, personal data, generated binaries, or local environment files.

## Development and tests

Requirements are listed in the README. Build and run the full test suite with:

```bash
make
make test
```

Use the repository's strict C17 warning flags. Include relevant test coverage and the exact commands/results in your pull request.

## Pull requests

- Explain the problem and the proposed change.
- Describe compatibility or security implications.
- Include test results, or explain why tests could not be run.
- Keep changes focused and preserve existing evidence provenance.
- Do not claim hardware validation unless you provide reproducible hardware evidence.

By intentionally submitting a contribution for inclusion, you agree that it is submitted under the Apache License, Version 2.0, unless you and the maintainer agree otherwise in writing.
