# Microship Types

MST 0.1.0 · Distribution · MSA 0.4.0 package index 1

Copyright © 2026 Lucas Nicolás Masiero. All rights reserved.

## 1. Read a distribution tag

An engineer looking for a component can start with its class and the size and complexity of the circuit. The full contracts, pinout and measurements remain in the assembly package.

~~~text
M 1 1 - users - 1.0.0
│ │ │   │       └── component release
│ │ │   └────────── component name
│ │ └────────────── structural complexity
│ └──────────────── Core size
└────────────────── class
~~~

Write the identifier without spaces as `csx-<name>-<version>`. Preserve the case and spelling of both values in `schema.json`. For example, `X23-pricing-engine-2.0.0` describes a custom component with a medium Core and high structural complexity. Read the structured fields when a name or version contains hyphens.

| Field | Who decides | Values |
| --- | --- | --- |
| `c` | The author | `M` standard, designed for reuse. `X` custom, designed for a specific integration. |
| `s` | MST size rule | `1` small, `2` medium, `3` large |
| `x` | MST complexity rule | `1` simple, `2` medium, `3` complex |

The author must declare one class. Both classes can be public or private. A tag conveys neither a license nor a claim of MSP conformance. Distribution does not imply publishing to a service or creating a Git tag.

## 2. Measure the Core

Take $n$ from `core.components` and $e$ from `core.connections` in the packaged `meta.toml`. MSA derives these counts from the MSN schematic. It counts Core leaves and distinct ordered pairs linked by direct initiation. A return channel, a duplicate trace and an adapter outside the Core add no pairs.

$$
0 \leq e \leq n(n-1)
$$

Both inputs must be nonnegative integers. Use the following thresholds for MST 0.1.0. Future editions can define different thresholds. Store the edition with every result.

| Grade | Size by component count | Complexity by directed connections |
| --- | --- | --- |
| 1 | $0 \le n \le 10$ | $e \le n$ |
| 2 | $11 \le n \le 30$ | $n < e \le 2n$ |
| 3 | $n \ge 31$ | $e > 2n$ |

For nonempty circuits, complexity measures the mean number of distinct outgoing dependencies per leaf. Comparing integers avoids rounding. A measured empty Core has zero connections and scores 1 and 1. Missing measurements have no score. For $n\ge2$, the MSA interconnectivity must agree with $e/(n(n-1))$ rounded to six decimal places, ties up. For smaller circuits omit density.

**Why separate the scores?** A 31-component pipeline with 30 connections is large and simple. Ten components sharing 21 directed dependencies form a small, complex circuit. Neither grade estimates runtime, throughput, code quality or maintenance cost.

## 3. From Assembly to Distribution

1. Open the portable `packing/` directory. Read its `schema.json`, check schema version 1 and format 3, then locate the packaged measurements, circuit, report, presentation, cover and C, D and F diagrams.
2. Validate the component identity and assets. The name follows MSA identifiers. This profile accepts three numeric version components separated by dots with an optional leading `v` and an optional suffix starting with `-` or `+`. Each indexed path must point to a nonempty regular file within the package. Reject links and outside paths.
3. Require the MSN pair and directed counts. If the design is absent, or the direction of initiation is ambiguous, correct the source and repack. Never substitute zero for an unavailable measure.
4. Combine the declared class with the two scores and identity. Write a separate `packing/mst.json` after validation. Preserve the original index and assets. The Assembly and Distribution operations can run on separate machines.
5. Verify the record before distribution. Recompute all fields and compare each asset fingerprint. When an input changes, review and classify the new package.

### Record format

The record contains `mst` (edition), `tag`, `class`, `name` and `version` as strings. It records `components`, `connections`, `size` and `complexity` as integers. The `sha256` object maps `schema.json` and every distinct indexed asset path to the lowercase hexadecimal SHA-256 of its exact bytes. Exclude `mst.json` itself and unindexed files. These fingerprints detect changes. They do not authenticate an author.

### Example

For Users, $n=5$ and $e=3$. The scores are $s=1$ and $x=1$. Changing only the class changes `M11-users-1.0.0` to `X11-users-1.0.0`.

~~~sh
mua packing run
mut inspect
mut tag --class M
mut verify
~~~

The first operation belongs to Assembly. The remaining three need only the portable package. A catalog can read `mst.json` for the classification and `schema.json` for its presentation and circuit.
