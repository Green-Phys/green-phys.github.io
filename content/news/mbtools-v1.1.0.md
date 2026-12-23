---
title: "green-mbtools 1.1.0 released: new input format"
linkTitle: green-mbtools 1.1.0 released
weight: 9
params:
  date: Nov 24, 2026
---

[`green-mbtools` 1.1.0](https://github.com/Green-Phys/green-mbtools/releases/tag/v1.1.0) stores complex matrices in `input.h5` natively and includes a tool to migrate existing files.

<!--more-->

### Before you upgrade

- **Input files from 1.0 and earlier are no longer accepted.** Regenerate them or [migrate them to format 1.1.0](/docs/components/data-formats/input-file/#format-versions). Use `green-mbtools` 1.1 together with `green-mbpt` 1.1.
- **Python 3.9 or later** is required.
- **PySCF** must be older than 2.15.
- **Prebuilt macOS wheels** now require macOS 15 on Apple silicon.

### What is new

- Space-group subgroup selection for calculations with lowered symmetry, such as antiferromagnetic order (`--symm_ops`, `--symmorphic_only`).
- SEET preprocessing updated for the current symmetry format.
- A fix for symmetric Löwdin orthogonalization with symmetry-reduced k-meshes.

### Install

```shell
pip install green-mbtools==1.1.0
```
