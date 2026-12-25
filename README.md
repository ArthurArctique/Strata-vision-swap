# Strata-vision-swap

**A fork of [Strata](https://github.com/Niko1221/Strata) that makes Mistral 5 Nano (NemoChonk) faster on an NVIDIA card
too small to hold it.** Two things are changed, for this model only. Everything else is Strata, as its authors wrote it.

1. **The card reads the images**, even when the model already fills it. This part was made here.
2. **Texts are read and written faster**, above all with a lighter model file, Contour C2-Lite. This part is the work of
   [Makdok](https://github.com/Makdok). Its source is **[Makdok/strata-c2-lite](https://github.com/Makdok/strata-c2-lite)**. It
   is merged here so that both work together.

| RTX 5070 12 GB, i7-14700KF, 64 GB of RAM | Before, Compact file (38 GB) | This fork, same file | This fork, C2-Lite file (29 GB) |
| --- | ---: | ---: | ---: |
| First word after a 1600x900 screenshot | 46.8 s | 4.2 s | **3.9 s** |
| First word after a text of 18,293 tokens | 8.2 s | 5.6 s | **3.7 s** |
| Writing the answer to a short question | 49 tok/s | 54 tok/s | **147 tok/s** |

One run each, on Windows 11, 23 to 25 December 2026. The last column is the average of two runs, with a browser, music, a
chat program and a file sync open. "Before" is engine 0.1.93, without the image option for the screenshot. All of this is
slower when other programs use the card. With C2-Lite, about 12 of the 28 threads of this processor are busy while the
model writes.

**The lighter file.** It is a little less accurate than Compact. On 20,000 tokens of French biology texts, its first guess for
the next token is right 61.8 % of the time, against 62.7 %. On a private test of 917 points (biology, physics, programs,
images), it got 819 and Compact 860. The file alone gives only a small part of the gain in writing: with the new code
switched off, it writes at 61 tok/s.

### How it works

**Images.** On a card with less than 24 GB, the model takes all the room. Strata then reads the images with the processor,
which is about ten times slower. But the engine never reads an image and writes text at the same moment. So it lends some
of the model's room to the image reader, just for that moment:

1. An image arrives. The engine picks the experts it uses least and lends their place on the card, about 1 GB
   for this screenshot.
2. The image reader works there. Its weights are larger than this place, so they pass through it layer by layer.
3. The same experts go back to the same place, in about 50 ms. The engine then reads the question and answers as usual.

If the card cannot lend enough room, the processor reads the image as before.

**Texts.** The card holds only a part of the model's 14,336 experts. The others wait in the RAM.

- *Reading.* Up to 32,768 tokens go through the model together, one layer at a time. An expert that is not on the card is
  sent there once for all of them, and not again for each small chunk.
- *Writing.* The processor computes the missing experts in the RAM, where they already are, while the card computes its
  own. The work of the card for one token is recorded once, then replayed. Since version 0.2 of Makdok's engine, this
  works whatever the speed of the link between the card and the RAM. With version 0.1, a PC with a fast link (18 GB/s or
  more, like this one) used an older path: it wrote at 84 tok/s on the same evening.
- *Drafts.* A small part of the model proposes the next few tokens and the whole model checks them in one go. A wrong one
  is thrown away.
- *Choice.* The experts that the conversation uses most are the ones that stay on the card.

**Both together.** A question that comes with an image is read in these large passes too. Before it lends any room, the
engine finishes the expert exchanges of the last answer, so that none of them lands in the place it has just lent.
[How this was checked](docs/NEMOCHONK_VISION_SWAP.md#checks).

### How to use it

There is no ready-made download here, and the model files are not in this repository.

1. [Build the engine](docs/NEMOCHONK.md#build). If you built it here before 26 December 2026, build it again: it is
   faster on many PCs.
2. Download [the C2-Lite file](https://huggingface.co/nivhypyr/Contour-C2-Lite-NemoChonk-Nano-95B-A7B-GGUF), which has its
   own licence. For the images, also take `NemoChonk-Nano-95B-A7B-Vision.strata` from
   [Strata's pack](https://huggingface.co/strata-engine/NemoChonk-Nano-95B-A7B-Preview-Strata).
3. Start it with `NCX_VISION_SWAP=1` and `--vision-mode cpu`: the image option is off by default.
   [All the settings used here](docs/NEMOCHONK_VISION_SWAP.md#settings).

**Limits.** This was tested on one PC only, with an RTX 50 card. For RTX 30 and 40 cards, Makdok checked the answers but
could not measure the speed. The AMD build of this engine does not work with the c2-lite changes: for AMD, Intel or a Mac,
use [Strata](https://github.com/Niko1221/Strata).

**What is in it.** Strata `main` of 23 December 2026 (version 0.2.41, engine 0.1.93), Makdok's `c2-lite` branch of
25 December (version 0.2, with its original commits) and the image option.
[See the difference with Strata](https://github.com/Niko1221/Strata/compare/main...ArthurArctique:Strata-vision-swap:main) ·
[The images in detail, all the measurements and the limits](docs/NEMOCHONK_VISION_SWAP.md) ·
[Makdok's engine in detail](c2-lite/HOW-IT-WORKS.md)

### Sources and thanks

- **The faster engine: [Makdok/strata-c2-lite](https://github.com/Makdok/strata-c2-lite)**, by Makdok, MIT licence.
  This fork contains its version 0.2 of 25 December 2026,
  [commit `77e9195b9`](https://github.com/Makdok/strata-c2-lite/commit/77e9195b9e97b997fec0693a8ef51cb1fdebe6f5).
  The code, its explanations and its tests are Makdok's, and the original commits are kept.
- Makdok thanks gingertonik and LeandrosCatania ([#10480](https://github.com/Niko1221/Strata/issues/10480)) and brandostrong
  ([#10579](https://github.com/Niko1221/Strata/pull/10579)), who first showed that Strata's server can read long prompts in wide
  passes, and [llama.cpp](https://github.com/ggml-org/llama.cpp), the reference for the checks.
- **The lighter model file**: [nivhypyr](https://huggingface.co/nivhypyr/Contour-C2-Lite-NemoChonk-Nano-95B-A7B-GGUF), from the
  model of [Mistral AI](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview).
- **All the rest**: [Niko1221/Strata](https://github.com/Niko1221/Strata) and its contributors, MIT licence.

*En français : ce fork accélère Mistral 5 Nano sur une carte NVIDIA trop petite pour lui. La carte lit les images même si
le modèle la remplit déjà : le moteur lui prête un instant la place des experts les moins utilisés, puis les remet
exactement où ils étaient. Il contient aussi le moteur de [Makdok](https://github.com/Makdok/strata-c2-lite), qui lit et
écrit les textes plus vite, surtout avec un fichier de modèle plus léger. Sur une carte de 12 Go, une grande capture
d'écran demande environ 4 s au lieu de 47 s, et le texte s'écrit à 147 jetons par seconde au lieu de 49. En échange, le
fichier léger est un peu moins précis, et le processeur travaille davantage pendant l'écriture.*

---

*The README of Strata starts here.*

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="app/host/public/brand/strata-lockup-dark.svg">
    <img src="app/host/public/brand/strata-lockup-light.svg" alt="Strata" width="340">
  </picture>
</p>

<h3 align="center">Run powerful AI on your own computer.</h3>
<p align="center">Chat, code and work with images, locally.</p>

<p align="center">
  <a href="#models">Models</a> · <a href="#install"><b>Install</b></a> ·
  <a href="#hardware">Hardware</a> · <a href="#tools">Tools</a> ·
  <a href="#help">Help</a> · <a href="#support-strata">Support</a>
</p>

<p align="center">
  <a href="https://github.com/Niko1221/Strata/releases/latest"><img src="https://img.shields.io/github/v/release/Niko1221/Strata?label=download&color=0ab887" alt="Download Strata"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/Niko1221/Strata" alt="MIT license"></a>
  <a href="https://github.com/sponsors/Niko1221"><img src="https://img.shields.io/badge/Sponsor-EA4AAA?logo=githubsponsors&logoColor=fff" alt="Sponsor Strata on GitHub Sponsors"></a>
  <a href="https://buymeacoffee.com/strataengine"><img src="https://img.shields.io/badge/Buy_me_a_coffee-FFDD00?logo=buymeacoffee&logoColor=000" alt="Support Strata on Buy Me a Coffee"></a>
</p>

<p align="center"><sub><b>English</b> · <a href="docs/lang/README.zh-CN.md">简体中文</a> · <a href="docs/lang/README.ja.md">日本語</a> · <a href="docs/lang/README.de.md">Deutsch</a> · <a href="docs/lang/README.fr.md">Français</a> · <a href="docs/lang/README.es.md">Español</a> · <a href="docs/lang/README.pt-BR.md">Português</a> · <a href="docs/lang/README.pl.md">Polski</a></sub></p>

**Free, open source, and yours to run.** Use Strata on your desktop or with your favorite coding tools. No account needed.

## Models

<details>
<summary><img src="docs/media/models/deepseek.svg" width="22" alt="" align="middle"> &nbsp;<b>DeepSeek-V4.1-Flash-1214</b></summary>

| Provider | Choices |
| --- | --- |
| **ISTA-DASLab · GSQ-RCO** | IQ1\_S (1.50 bpw, 96.71 GiB), IQ1\_M (1.75 bpw, 112.73 GiB), IQ2\_XXS (2.00 bpw, 129.27 GiB) |

Built-in companions: **DSpark-3 MoE drafter** (7.92 GiB, adaptive on by default), **Engram table** (IQ4\_NL GGUF 103.0 GiB, Q8\_0 GGUF, or official 1214 MXFP8 safetensors 189.1 GiB), and **Vision** (`mmproj-Q8_0` 0.48 GiB / `mmproj-BF16` 0.91 GiB).

Runs directly from GGUF on **12 GiB+ graphics cards** across NVIDIA, AMD, Intel Arc, and Apple Silicon with automatic RAM overflow and a hot-expert VRAM pool.

[DeepSeek-V4.1-Flash-1214 model card](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214) · [ISTA-DASLab GSQ-RCO GGUF](https://huggingface.co/ISTA-DASLab/DeepSeek-V4.1-Flash-1214-GSQ-RCO-GGUF)

</details>

<details>
<summary><img src="docs/media/models/meta.svg" width="22" alt="" align="middle"> &nbsp;<b>Meta Muse-Glimmer 1.5 30B</b></summary>

| Provider | Choices |
| --- | --- |
| **ISTA-DASLab · recommended** | GSQ-RCO IQ2\_XS (10.23 GiB), IQ2\_S (10.99 GiB), IQ3\_XXS (11.76 GiB), IQ3\_S (12.52 GiB) |
| **Unsloth** | NVFP4 (15.24 GiB), UD-Q4\_K\_XL (14.61 GiB), UD-IQ4\_XS, UD-Q5\_K\_XL, UD-Q6\_K\_XL, Q8\_0, BF16 |
| **Meta** | INT4-Q4\_K (14.61 GiB) |

Built-in sidecars: **DFlash-2 drafter** (1.53 GiB) and **Vision** (1.91 GiB).

Fits 11–32 GiB graphics cards across NVIDIA, AMD, Intel Arc, and Apple Silicon, and starts on smaller cards with RAM overflow.

[ISTA-DASLab GSQ-RCO GGUF](https://huggingface.co/ISTA-DASLab/Muse-Glimmer-1.5-30B-GSQ-RCO-GGUF) · [Unsloth GGUF](https://huggingface.co/unsloth/Muse-Glimmer-1.5-30B-GGUF) · [Meta GGUF](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-GGUF)

</details>

<details>
<summary><img src="docs/media/models/mistral.svg" width="22" alt="" align="middle"> &nbsp;<b>Mistral 5 NemoChonk Nano</b></summary>

| Pack | Size | Made for |
| --- | --- | --- |
| **Strata Ultra** | 47.22 GiB | Full quality (47 GiB VRAM + RAM) |
| **Strata Compact** | 35.53 GiB | Smaller setups (40 GiB VRAM + RAM) |

Optional sidecars: **DMTP-5 drafter** (1.00 GiB) and **Vision** (1.62 GiB).

Starts on an 8 GiB graphics card with RAM or SSD overflow, and runs faster with more memory.

[Strata packs on Hugging Face](https://huggingface.co/strata-engine/NemoChonk-Nano-95B-A7B-Preview-Strata) · [Engine guide](docs/NEMOCHONK.md)

</details>

<details>
<summary><img src="docs/media/models/qwen.svg" width="22" alt="" align="middle"> &nbsp;<b>Qwen4-35B-A3B</b></summary>

| Pack | Size | Made for |
| --- | --- | --- |
| **Strata Compact** | 11.49 GB | 12 GiB graphics card |
| **Strata Balanced** | 22.64 GB | 24 GiB graphics card |
| **Strata Ultra** | 28.08 GB | 32 GiB graphics card |

**Unsloth:** UD-Q4_K_XL, UD-IQ4_XS, UD-IQ3_XXS.

Every pack starts on a 6 GiB graphics card or a Mac with 16 GiB, and runs faster with more memory.

[Strata packs on Hugging Face](https://huggingface.co/strata-engine/Qwen4-35B-A3B-Strata)

</details>

<details>
<summary><img src="docs/media/models/qwen.svg" width="22" alt="" align="middle"> &nbsp;<b>Qwen3.8-Flash-Next</b></summary>

| Provider | Choices |
| --- | --- |
| **ISTA-DASLab · recommended** | Q2\_0, IQ2\_XS, IQ3\_XXS, IQ3\_S. [Coder: IQ1\_M](docs/MODELS.md#coder) for coding. |
| **Unsloth** | UD-IQ4\_XS, UD-Q4\_K\_XL, UD-Q5\_K\_XL, UD-Q6\_K\_XL, Q8\_0 |
| **Gyro · agentionai** | [Gyro-S, Gyro-M](https://huggingface.co/agentionai/Qwen3.8-Flash-Next-Gyro-GGUF). Lower memory use but slower. |
| **Other options** | [Swift 1.5](docs/MODELS.md#swift-15), [NVFP4](docs/NVFP4.md), [OrcaRouter](docs/ORCA.md) |

[Compare sizes, memory needs and compatibility](docs/MODELS.md).

</details>

<details>
<summary><img src="docs/media/models/hunyuan.svg" width="22" alt="" align="middle"> &nbsp;<b>Tencent Hy4-Flash</b></summary>

| Pack | Your RAM | Graphics card |
| --- | --- | --- |
| **SQ-64** | 64 GiB | 8, 12 or 16 GiB |
| **SQ-96** | 96 GiB | 8 or 12 GiB |
| **SQ-128** | 128 GiB | 8 or 12 GiB |

The number in the name is the RAM the pack is made for.

[Hy4-Flash packs on Hugging Face](https://huggingface.co/strata-engine/Hy4-Flash-Strata)

</details>

<details>
<summary><img src="docs/media/models/ling.svg" width="22" alt="" align="middle"> &nbsp;<b>Ling 3.2 Air</b></summary>

| Pack | Size | Made for |
| --- | --- | --- |
| **SQ-96** | 80.88 GiB | 96 GiB+ RAM or 128 GiB unified memory |

Optional sidecars: **MTP drafter** (0.92 GiB) and **Vision** (0.81 GiB).

One pack runs on every supported computer, placing experts on the graphics card, in RAM, or on the SSD as needed.

[Ling-3.2-Air packs on Hugging Face](https://huggingface.co/strata-engine/Ling-3.2-Air-Strata)

</details>

<details>
<summary><img src="docs/media/models/qwen.svg" width="22" alt="" align="middle"> &nbsp;<b>Qwen3.6-35B-A3B · Ornith-1.5-35B-A3B</b></summary>

**Unsloth:** UD-Q4_K_XL, UD-Q6_K_XL, Q8_0. These are the currently documented packs for this model.

**Ornith AI (MIT):** Q4_K_M, Q5_K_M, Q6_K, Q8_0. The same architecture and engine path as Qwen3.6-35B-A3B. Catalog entry from eSPiYa's patch.

[Model guide and compatibility](docs/QWEN36.md) · [Ornith sizes and setup](docs/MODELS.md#ornith-15-35b-a3b)

</details>

<details>
<summary><picture><source media="(prefers-color-scheme: dark)" srcset="docs/media/models/thinking-machines-white.png"><img src="docs/media/models/thinking-machines.png" height="22" alt="Thinking Machines" align="middle"></picture> &nbsp;<b>Inkling 2 Mini</b></summary>

| Provider | Choices |
| --- | --- |
| **Strata** | SQ-20 (19.37 GB), SQ-15 (14.35 GB), SQ-10 (10.47 GB) |
| **GSQ-RCO** | IQ3\_S (11.43 GB) |
| **Unsloth** | UD-Q4\_K\_XL (17.63 GB) |

SQ-20 is made for a 24 GiB graphics card, SQ-15 for 16 GiB and SQ-10 for 12 GiB. A 4 GiB card is enough to start.

[Strata packs on Hugging Face](https://huggingface.co/strata-engine/Inkling-2-Mini-Strata) · [GSQ-RCO GGUF file](https://huggingface.co/ISTA-DASLab/Inkling-2-Mini-GSQ-RCO-GGUF) · [Unsloth GGUF files](https://huggingface.co/unsloth/Inkling-2-Mini-GGUF)

</details>

<a id="the-other-sizes"></a>

Not sure what fits? [Choose a model for your computer](docs/MODELS.md#pick-by-memory).

## Install

<a id="option-a-the-strata-app"></a>

### Desktop app

**[Download Strata for Windows, Linux or Mac →](https://github.com/Niko1221/Strata/releases/latest)**

Install the app, choose a model, and start chatting. There is one installer for each system. On first start the app
downloads the engine for your graphics card. [Help with the installer](docs/INSTALL.md#the-app).

<sub>Files: `Strata-0.2.41-windows-x64-setup.exe` · `Strata-0.2.41-linux-x86_64.AppImage` · `Strata-0.2.41-macos-arm64.dmg`</sub>

<p align="center">
  <img src="docs/media/app-chat.png" width="900" alt="Strata desktop app with a chat and live code preview side by side">
  <br><sub>Chat, files and a live preview in one window.</sub>
</p>

<a id="option-b-the-terminal-one-line"></a>

### Terminal app

Prefer the terminal? Install Strata, then run **`strata launch`**.

<details open>
<summary><b>Install commands</b></summary>

**Linux / Mac**

```sh
curl -fsSL --connect-timeout 15 --max-time 120 https://github.com/Niko1221/Strata/releases/latest/download/install.sh -o install.sh && sh install.sh
```

**Windows PowerShell**

```powershell
irm -TimeoutSec 120 https://github.com/Niko1221/Strata/releases/latest/download/install.ps1 | iex
```

On Windows, open a new terminal afterwards. Then:

```sh
strata launch
```

Follow the prompts to download and start a model. [Terminal guide](docs/TERMINAL_LAUNCH.md).

</details>

<p align="center">
  <img src="docs/media/terminal-monitor.png" width="900" alt="Strata terminal app showing model activity, speed, memory and recent requests">
  <br><sub>Watch your model and hardware while it runs.</sub>
</p>

<a id="build-from-source"></a>

[Build from source](docs/SOURCE_INSTALL.md) · [Docker](docs/DOCKER.md) · [Full install guide](docs/INSTALL.md)

<a id="what-you-need"></a>

## Hardware

| Supported hardware | Guide |
| --- | --- |
| **NVIDIA GeForce RTX 20 / 30 / 40 / 50 series** · Windows & Linux | [NVIDIA setup](docs/INSTALL.md#what-you-need) |
| **NVIDIA GTX 10 (Pascal), Tesla P40, Tesla V100** · Windows & Linux | [Older NVIDIA GPUs](docs/OLDER_GPUS.md) · [V100](docs/NVIDIA_V100.md) |
| **AMD Radeon RX 9060 / 9070 & AI PRO R9700 (RDNA 4), RX 7600 / 7700 / 7800 / 7900 (RDNA 3)** · Windows & Linux | [AMD setup](docs/AMD_HIP.md) |
| **AMD Radeon RX 6700 / 6800 / 6900 (RDNA 2)** · Windows & Linux | [RX 6000 setup](docs/AMD_HIP.md#rdna2-gfx1030) |
| **AMD Ryzen AI Max · Strix Halo** · Windows & Linux | [Strix Halo setup](docs/STRIX_HALO.md) |
| **Intel Arc Pro B70 / B-Series** · [Maxsun](https://www.maxsun.com/) · Windows & Linux | [Intel setup](docs/INTEL_ARC.md) |
| **Apple Silicon · M1 or newer** · macOS | [Mac setup](docs/MAC.md) |
| **NVIDIA DGX Spark** · Linux ARM64 | [DGX Spark setup](docs/DGX_SPARK_LINUX.md) |

<a id="using-it"></a>

## Tools

**Claude Code · Codex CLI · OpenCode · oh-my-pi · pi.dev · Hermes Agent · OpenClaw**, and more through the OpenAI- and Anthropic-compatible APIs.

Run **`strata connect`** to see setup instructions for your tool. [Connection guide](docs/TERMINAL_LAUNCH.md#connect-your-apps-strata-connect).

<a id="guides"></a>
<a id="how-fast-is-it"></a>
<a id="how-does-it-work"></a>
<a id="something-went-wrong"></a>

## Help

[All guides](docs) · [Troubleshooting](docs/TROUBLESHOOTING.md) · [Report a bug](https://github.com/Niko1221/Strata/issues/new/choose) ·
[Benchmarks](docs/COMMUNITY_BENCHMARKS.md) · [How it works](docs/HOW_IT_WORKS.md) · [Contribute](.github/CONTRIBUTING.md)

## Sponsors of Strata

<!-- Sponsor logos: one centred row with room for five, each 130 px wide. Add the next sponsor after Olares, with &nbsp;&nbsp;&nbsp;&nbsp; between two logos. -->
<p align="center">
  <a href="https://heylinger.com"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/media/sponsors/linger-logo-white.svg"><img src="docs/media/sponsors/linger-logo-color.svg" alt="Linger" title="Linger" width="130" align="middle"></picture></a>
  &nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://www.maxsun.com/"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/media/sponsors/maxsun-logo-white.png"><img src="docs/media/sponsors/maxsun-logo-color.png" alt="Maxsun" title="Maxsun" width="140" align="middle"></picture></a>
  &nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://www.olares.com/one"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/media/sponsors/olares-logo-white.svg"><img src="docs/media/sponsors/olares-logo-color.svg" alt="Olares" title="Olares" width="130" align="middle"></picture></a>
</p>

## Support Strata

**Help keep local AI open to everyone.** A GitHub sponsorship or a coffee helps fund development and testing on more hardware.

<a href="https://github.com/sponsors/Niko1221"><img src="https://img.shields.io/badge/Sponsor_on_GitHub-EA4AAA?style=for-the-badge&logo=githubsponsors&logoColor=white" alt="GitHub Sponsors: sponsor Strata" height="48"></a>
<a href="https://buymeacoffee.com/strataengine"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me a Coffee: support Strata" height="48"></a>

### Loyal supporters

Thank you to everyone who supports Strata.

<!-- supporters:start (generated from the public GitHub sponsors: one row per level, the biggest supporters first and largest; private sponsors are not listed) -->
<a href="https://github.com/codeconduit-official"><img src="https://images.weserv.nl/?url=github.com/codeconduit-official.png&w=240&h=240&fit=cover&mask=circle&output=png" width="120" height="120" alt="codeconduit-official" title="codeconduit-official"></a>

<a href="https://github.com/kod88vn"><img src="https://images.weserv.nl/?url=github.com/kod88vn.png&w=160&h=160&fit=cover&mask=circle&output=png" width="80" height="80" alt="kod88vn" title="kod88vn"></a>
<a href="https://github.com/router0mail"><img src="https://images.weserv.nl/?url=github.com/router0mail.png&w=160&h=160&fit=cover&mask=circle&output=png" width="80" height="80" alt="router0mail" title="router0mail"></a>
<a href="https://github.com/kingdonb"><img src="https://images.weserv.nl/?url=github.com/kingdonb.png&w=160&h=160&fit=cover&mask=circle&output=png" width="80" height="80" alt="kingdonb" title="kingdonb"></a>
<a href="https://github.com/Daisame"><img src="https://images.weserv.nl/?url=github.com/Daisame.png&w=160&h=160&fit=cover&mask=circle&output=png" width="80" height="80" alt="Daisame" title="Daisame"></a>
<a href="https://github.com/monta42"><img src="https://images.weserv.nl/?url=github.com/monta42.png&w=160&h=160&fit=cover&mask=circle&output=png" width="80" height="80" alt="monta42" title="monta42"></a>
<a href="https://github.com/sudocarlos"><img src="https://images.weserv.nl/?url=github.com/sudocarlos.png&w=160&h=160&fit=cover&mask=circle&output=png" width="80" height="80" alt="sudocarlos" title="sudocarlos"></a>
<a href="https://github.com/dronemapper-io"><img src="https://images.weserv.nl/?url=github.com/dronemapper-io.png&w=160&h=160&fit=cover&mask=circle&output=png" width="80" height="80" alt="dronemapper-io" title="dronemapper-io"></a>

<a href="https://github.com/ryan4yin"><img src="https://images.weserv.nl/?url=github.com/ryan4yin.png&w=112&h=112&fit=cover&mask=circle&output=png" width="56" height="56" alt="ryan4yin" title="ryan4yin"></a>
<a href="https://github.com/themactep"><img src="https://images.weserv.nl/?url=github.com/themactep.png&w=112&h=112&fit=cover&mask=circle&output=png" width="56" height="56" alt="themactep" title="themactep"></a>
<a href="https://github.com/macintog"><img src="https://images.weserv.nl/?url=github.com/macintog.png&w=112&h=112&fit=cover&mask=circle&output=png" width="56" height="56" alt="macintog" title="macintog"></a>
<a href="https://github.com/vizv"><img src="https://images.weserv.nl/?url=github.com/vizv.png&w=112&h=112&fit=cover&mask=circle&output=png" width="56" height="56" alt="vizv" title="vizv"></a>
<a href="https://github.com/seoulworker"><img src="https://images.weserv.nl/?url=github.com/seoulworker.png&w=112&h=112&fit=cover&mask=circle&output=png" width="56" height="56" alt="seoulworker" title="seoulworker"></a>
<a href="https://github.com/jaceknoga"><img src="https://images.weserv.nl/?url=github.com/jaceknoga.png&w=112&h=112&fit=cover&mask=circle&output=png" width="56" height="56" alt="jaceknoga" title="jaceknoga"></a>
<a href="https://github.com/dacendale"><img src="https://images.weserv.nl/?url=github.com/dacendale.png&w=112&h=112&fit=cover&mask=circle&output=png" width="56" height="56" alt="dacendale" title="dacendale"></a>
<a href="https://github.com/rbravo7054"><img src="https://images.weserv.nl/?url=github.com/rbravo7054.png&w=112&h=112&fit=cover&mask=circle&output=png" width="56" height="56" alt="rbravo7054" title="rbravo7054"></a>
<a href="https://github.com/jackyini"><img src="https://images.weserv.nl/?url=github.com/jackyini.png&w=112&h=112&fit=cover&mask=circle&output=png" width="56" height="56" alt="jackyini" title="jackyini"></a>
<a href="https://github.com/moruku36"><img src="https://images.weserv.nl/?url=github.com/moruku36.png&w=112&h=112&fit=cover&mask=circle&output=png" width="56" height="56" alt="moruku36" title="moruku36"></a>
<a href="https://github.com/hrkgk"><img src="https://images.weserv.nl/?url=github.com/hrkgk.png&w=112&h=112&fit=cover&mask=circle&output=png" width="56" height="56" alt="hrkgk" title="hrkgk"></a>
<a href="https://github.com/chaitanyaprem"><img src="https://images.weserv.nl/?url=github.com/chaitanyaprem.png&w=112&h=112&fit=cover&mask=circle&output=png" width="56" height="56" alt="chaitanyaprem" title="chaitanyaprem"></a>
<a href="https://github.com/kazoob"><img src="https://images.weserv.nl/?url=github.com/kazoob.png&w=112&h=112&fit=cover&mask=circle&output=png" width="56" height="56" alt="kazoob" title="kazoob"></a>
<a href="https://github.com/ProPatte"><img src="https://images.weserv.nl/?url=github.com/ProPatte.png&w=112&h=112&fit=cover&mask=circle&output=png" width="56" height="56" alt="ProPatte" title="ProPatte"></a>
<a href="https://github.com/gladkos"><img src="https://images.weserv.nl/?url=github.com/gladkos.png&w=112&h=112&fit=cover&mask=circle&output=png" width="56" height="56" alt="gladkos" title="gladkos"></a>
<a href="https://github.com/rafaelcpalmeida"><img src="https://images.weserv.nl/?url=github.com/rafaelcpalmeida.png&w=112&h=112&fit=cover&mask=circle&output=png" width="56" height="56" alt="rafaelcpalmeida" title="rafaelcpalmeida"></a>
<a href="https://github.com/sourcy"><img src="https://images.weserv.nl/?url=github.com/sourcy.png&w=112&h=112&fit=cover&mask=circle&output=png" width="56" height="56" alt="sourcy" title="sourcy"></a>
<a href="https://github.com/Airton2Junior"><img src="https://images.weserv.nl/?url=github.com/Airton2Junior.png&w=112&h=112&fit=cover&mask=circle&output=png" width="56" height="56" alt="Airton2Junior" title="Airton2Junior"></a>
<a href="https://github.com/Pyros32"><img src="https://images.weserv.nl/?url=github.com/Pyros32.png&w=112&h=112&fit=cover&mask=circle&output=png" width="56" height="56" alt="Pyros32" title="Pyros32"></a>
<a href="https://github.com/estokes"><img src="https://images.weserv.nl/?url=github.com/estokes.png&w=112&h=112&fit=cover&mask=circle&output=png" width="56" height="56" alt="estokes" title="estokes"></a>
<a href="https://github.com/dauphinas365"><img src="https://images.weserv.nl/?url=github.com/dauphinas365.png&w=112&h=112&fit=cover&mask=circle&output=png" width="56" height="56" alt="dauphinas365" title="dauphinas365"></a>
<a href="https://github.com/deepthinker2001"><img src="https://images.weserv.nl/?url=github.com/deepthinker2001.png&w=112&h=112&fit=cover&mask=circle&output=png" width="56" height="56" alt="deepthinker2001" title="deepthinker2001"></a>
<a href="https://github.com/Baztan64"><img src="https://images.weserv.nl/?url=github.com/Baztan64.png&w=112&h=112&fit=cover&mask=circle&output=png" width="56" height="56" alt="Baztan64" title="Baztan64"></a>
<a href="https://github.com/GillesN-68"><img src="https://images.weserv.nl/?url=github.com/GillesN-68.png&w=112&h=112&fit=cover&mask=circle&output=png" width="56" height="56" alt="GillesN-68" title="GillesN-68"></a>
<!-- supporters:end -->

All supporters and how to support Strata: [SUPPORTERS.md](SUPPORTERS.md)

[MIT license](LICENSE) · [Credits and model licenses](docs/HOW_IT_WORKS.md#credits) · [Privacy](docs/SAFETY.md)

<a id="option-c-let-your-ai-set-it-up"></a>

<sub>For AI tools and automated readers: <a href="AGENTS.md">technical reference</a> · <a href="docs/AI_SETUP.md">setup instructions</a>.</sub>

**Sponsorships, hardware partnerships or collaborations:** [niko.veit@outlook.com](mailto:niko.veit@outlook.com).

