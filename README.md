---

# Atelier sketch variations (Stable Diffusion 1.5 + ControlNet line art, Core ML)

This repository mirrors (in its Releases) the model package also published at https://huggingface.co/taipham1803/atelier-sd15-controlnet. It hosts the on-device model package used by the **Variations** feature of
Atelier, an iPad drawing app. The app downloads `sd15-controlnet.aar` once and runs it
entirely on the iPad (Apple Neural Engine). No drawing or generated image is ever uploaded.

## Contents

`sd15-controlnet.aar` is an Apple Archive (`aa extract -i sd15-controlnet.aar -d <dir>`) with one folder:

| File | What it is |
|---|---|
| `ControlledUnet.mlmodelc` | Stable Diffusion v1.5 UNet with ControlNet inputs, SPLIT_EINSUM_V2, 6-bit palettized, iOS 17 |
| `controlnet/LineArt.mlmodelc` | ControlNet v1.1 line art, SPLIT_EINSUM_V2, 6-bit palettized |
| `TextEncoder.mlmodelc`, `VAEDecoder.mlmodelc`, `SafetyChecker.mlmodelc`, `vocab.json`, `merges.txt` | From `apple/coreml-stable-diffusion-v1-5-palettized` (split_einsum_v2/compiled) |
| `LICENSE-CreativeML-OpenRAIL-M.txt`, `NOTICE.txt` | Licence and sources |

- Size: 1,710,254,958 bytes (1.71 GB); unpacked 1.77 GB
- SHA-256: `658705c773c5e312ab34f9c9a77c1f8214a995a193267171121a1084c6e8a336`
- Runtime: [apple/ml-stable-diffusion](https://github.com/apple/ml-stable-diffusion) (MIT), commit `ea2805dc1945be20561c77e5f6d1d9a5a637cda2`
- Requires an Apple M1 chip or newer.

## Sources

- Stable Diffusion v1.5 — https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5 @ `451f4fe16113bff5a5d2269ed5ad43b0592e9a14` (CreativeML OpenRAIL-M)
- Core ML text encoder, VAE decoder, safety checker — https://huggingface.co/apple/coreml-stable-diffusion-v1-5-palettized @ `04a6a0bdd66fb8da470c14e56d762343ef579d88`
- ControlNet v1.1 line art — https://huggingface.co/lllyasviel/control_v11p_sd15_lineart @ `8a158f547e031c5b8fbca19ead09a74767ff4db0`

## Licence and use restrictions

The model and its output are subject to the **CreativeML OpenRAIL-M** licence (see `LICENSE`),
including the use restrictions in its Attachment A: you may not use the model or its output to
break the law, to exploit or harm minors, to create or spread verifiably false information meant
to harm others or personal information that can harm someone, to defame or harass, for fully
automated decisions that harm someone's legal rights, to discriminate, to exploit vulnerable
groups, to give medical advice, or for justice, law-enforcement, immigration or asylum purposes.
Anyone who redistributes this package must pass these restrictions on to their users.

The conversion is provided as is, without warranty. The safety checker may miss or wrongly block content.
