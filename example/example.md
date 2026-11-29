# Example

`dna_audanika` is a DNA layer: it bundles the topic layers of the audanika
repos and ships the audanika identity variables and the LICENSE, no library
code. Declare it as a dependency and instantiate it once:

```bash
dart pub add dna_audanika
gg dna init
gg dna build
```

The repo then gets the README structure, the guides, the translations, the
index, the blog format, the install guides, the VS Code settings, the clean
code and test conventions, and the gg workflow. Every file header names the
audanika copyright holder:

```text
Copyright (c) Audanika. All Rights Reserved.
```

The placed test instantiates the layer on every test run.
