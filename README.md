# Microship Types

[MST 0.1.0](msd/intro.md) classifies a packaged microship in the Distribution phase of [MSP](https://github.com/microships/msp). The author chooses standard (`M`) or custom (`X`). The protocol scores size and structural complexity from the measured Core.

For a package with five components and three directed connections, the standard distribution tag is `M11-users-1.0.0`. The first digit describes size and the second describes complexity.

| Source | Responsibility |
| --- | --- |
| [MSA 0.4.0](https://github.com/microships/msa/tree/v0.4.0) | Portable `packing/schema.json` and verified measurements |
| [MUT 0.1.0](https://github.com/microships/mut/tree/v0.1.0) | Reference implementation of the grading rules |
| [Test vectors](examples/grades.json) | Boundary cases for other implementations |

~~~sh
make dist
mud pdf --hide-ui -o msd/dist/mst.pdf
~~~

## Reference index

[Open the GitHub references](msd/index.toml). Run `make dist` to build `msd/dist/index.html` and `msd/dist/index.toml` together. The source index on `main` supports discovery. Resolve stable Git tags for the actual reading list or use the edition required by the component. See the [developer guide](https://github.com/microships/agents/blob/main/developer.md).

Copyright © 2026 Lucas Nicolás Masiero. All rights reserved. See [LICENSE](LICENSE).
