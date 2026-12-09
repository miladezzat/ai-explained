---
title: Model provenance and AI SBOMs
slug: ai-sbom
description: How AI bills of materials (CycloneDX ML-BOM, SPDX 3 AI profile) document what is in a model, and how model signing with Sigstore proves where it came from.
date: 2026-12-09
series: ai-explained
youtube: 2M-bl15qxuc
facebook: https://facebook.com/reel/1027583317060384
instagram: https://www.instagram.com/p/DgukJyVjJA8/
tags: security, supply chain, mlops, ai engineering, open source
---
You download a model file from the internet. **Do you know where it came from?** Software teams answer that question with SBOMs and signatures. AI needs the same: which model, which data, who changed it, and whether the file you have is the one that was published.

## Model files can be risky

The file format matters. The [safetensors](https://github.com/huggingface/safetensors) project was built to store tensors "safely (as opposed to pickle) and that is still fast." Its comparison of formats is blunt: "Pickle: Unsafe, runs arbitrary code." Loading an untrusted pickle-based checkpoint can execute whatever code it carries.

## AI bills of materials

A software bill of materials (SBOM) lists every component inside a product (general practice). Two open standards now extend that idea to AI.

**CycloneDX ML-BOM.** [CycloneDX](https://github.com/CycloneDX/specification) supports a "Machine Learning Bill of Materials (ML-BOM)." Version 1.5, released 26 June 2023, added a `machine-learning-model` component type and a `modelCard` with sections such as `modelParameters` (including datasets), `quantitativeAnalysis` and `considerations`. CycloneDX is published as the Ecma standard ECMA-424, and the OWASP Foundation and Ecma's TC54 committee drive its development.

**SPDX 3 AI profile.** In [SPDX 3](https://github.com/spdx/spdx-3-model), "components can include software, AI/ML models and dataset." Its AI profile is "designed to provide a standardized way of documenting and sharing information about AI software packages." An `AIPackage` can record fields such as `informationAboutTraining`, `limitation`, `safetyRiskAssessment` and `energyConsumption`.

## Provenance: where did it come from?

A bill of materials says what is inside. Provenance proves where it came from (general framing).

The OpenSSF [model-transparency](https://github.com/sigstore/model-transparency) project aims to provide "*verifiable* claims about the integrity and provenance" of models. Its model signing tool hashes the model's files and signs a statement whose subjects are "a list of (file path, digest) pairs."

With [Sigstore](https://www.sigstore.dev/), signing works "without requiring management of cryptographic key material," and signing events are recorded to "Sigstore's append-only transparency log." Model signers should monitor the log for their own signing identity, so they can "check for any unexpected signing events."

To verify, the tool checks the signature and then recomputes "the model's file hashes again to compare against the signed ones." If the signature comes from a trusted identity and the hashes match, you know the model "hasn't been tampered with after training."

## In practice

- Prefer safetensors over pickle-based formats for weights you did not create.
- Verify model signatures before loading, and sign the models you publish.
- Keep an ML-BOM for every model you ship, listing its base model, datasets and known limitations.

(General practice, based on the projects above.)

Know what you run. Prove where it came from.

## Sources

- [safetensors README](https://github.com/huggingface/safetensors) (Hugging Face)
- [CycloneDX specification](https://github.com/CycloneDX/specification) (README and bom-1.5 schema; [ECMA-424](https://ecma-international.org/publications-and-standards/standards/ecma-424/))
- [SPDX 3 model, AI profile](https://github.com/spdx/spdx-3-model) (spdx/spdx-3-model)
- [Model Transparency: model signing](https://github.com/sigstore/model-transparency) (OpenSSF / Sigstore)
