# Vision swap for NemoChonk (Mistral 5 Nano)

**En bref.** Sur une carte de moins de 24 Go, Strata analyse les images avec le processeur : environ 34 s pour une grande
capture d'écran. Avec `NCX_VISION_SWAP=1`, la carte graphique s'en charge le temps de l'analyse (3 s), dans la mémoire
prêtée par les experts les moins utilisés, puis tout revient exactement à sa place. La vitesse du texte ne change pas.
Depuis le 25 décembre 2026, ce fork contient aussi le moteur de Makdok, qui accélère le texte ; cette page explique
comment les deux marchent ensemble.

This page describes an experimental option of the `strata-nemochonk` engine in this fork. It is off by default. Since 25
December 2026 the engine also contains the work of Makdok, which makes texts faster: its source is
[Makdok/strata-c2-lite](https://github.com/Makdok/strata-c2-lite), and [this page](../c2-lite/HOW-IT-WORKS.md) explains it. How
the two work together is explained [below](#together-with-the-c2-lite-engine). The fork now contains its version 0.2.

## Why

On cards below 24 GB the vision encoder runs on the CPU, because its weights and activations (about 3 GiB for a large
screenshot) would be taken away from the expert pool for good: with `--vision-mode gpu` a 12 GB card reads images fast
but writes text a third slower, all the time.

The encoder is only needed for a moment, between two requests. So the GPU can do that work too, if the memory is
borrowed instead of reserved.

## How to use it

Set the environment variable `NCX_VISION_SWAP=1` for the engine and keep `--vision-mode cpu`. In a Strata run config:

```json
"env": { "NCX_VISION_SWAP": "1" }
```

The engine log says `[vision-swap] on: ...` at the start, then two lines per image. All the settings of the test PC are in
[Settings](#settings).

| Variable | Effect |
| --- | --- |
| `NCX_VISION_SWAP=1` | Images run on the GPU inside lent expert slots; prompts with images are read in big chunks. |
| `NCX_IMG_PP=0` | Goes back to `--tmax` chunks for prompts with new images (`1` turns the big chunks on without the swap). |

## Results

RTX 5070 12 GB, i7-14700KF, 64 GB of RAM, Windows 11, Compact pack, `--ctx 180000 --tmax 128 --cpu-experts 0`,
`NCX_RESERVE_GIB=1.5` (2.75 for the resident GPU encoder, which does not start with less). Greedy decoding, one run each,
engine 0.1.88.

| Request | | Encoder on the CPU | Encoder resident on the GPU | Vision swap |
| --- | --- | ---: | ---: | ---: |
| 1600x900 screenshot (1772 tokens) | image | 33.7 s | 3.0 s | 3.0 s |
| | prompt | 6.4 s | 7.0 s | 1.0 s |
| | first token after | **40.1 s** | **10.0 s** | **4.1 s** |
| 800x430 crop (519 tokens) | image | 5.9 s | 0.5 s | 0.6 s |
| | prompt | 2.5 s | 2.7 s | 0.9 s |
| | first token after | **8.4 s** | **3.2 s** | **1.5 s** |
| Text decoding right after an image | | 46-49 tok/s | 32 tok/s | 46-48 tok/s |

### Newer engines

The same 1600x900 screenshot on 23 December 2026, same PC and settings. One run per line, unless the line says otherwise.

| Engine | Swap | Image | Prompt | First token after | Writing |
| --- | --- | ---: | ---: | ---: | ---: |
| 0.1.91, official build | not available | 38.8 s | 7.3 s | **46.1 s** | 50 tok/s |
| 0.1.91, this fork | on | 3.3 s | 1.1 s | **4.4 s** | 50 tok/s |
| 0.1.93, this fork | off | 38.3 s | 8.4 s | **46.8 s** | 52 tok/s |
| 0.1.93, this fork, quiet PC | on | 3.1 s | 1.1 s | **4.2 s** | 49 tok/s |
| 0.1.93, this fork, PC in use (4 runs) | on | 3.8 to 5.2 s | 1.2 to 1.6 s | **5.1 to 6.8 s** | 38 to 42 tok/s |

"PC in use" means that a browser, music and a file sync were running. The option off was not measured in that state. One more
request in that state, through the Strata server this time, had its first word after 8.5 s. All the answers were right.

### With the c2-lite engine, version 0.1

Same PC and same screenshot, on 25 December 2026, through the server, with `NCX_KV_MARGIN_MIB` at 256. One run per line,
unless the line says otherwise. "First token" is the wait after sending the request. The numbers in brackets are the
reading speeds in tok/s.

| Engine and model file | Short question, writing | 18,293 tokens, first token | 57,723 tokens, first token | Screenshot, first token |
| --- | ---: | ---: | ---: | ---: |
| This fork before the merge, Compact | 49 tok/s | 8.2 s (2,228) | 23 to 120 s, see below | 4.2 s, on 23 December |
| This fork, Compact | 54 tok/s | 5.6 s (3,285) | not measured | 4.2 s |
| **This fork, C2-Lite** | **94 tok/s** | **3.6 s (5,132)** | **10.3 s (5,594)** | **3.7 s** |
| Makdok's engine, C2-Lite (2 runs) | 82 and 89 tok/s | 3.6 and 3.5 s (5,111 and 5,190) | 10.4 s (5,576), one run | 35.4 s, encoder on the CPU |
| The same, its new code switched off | 61 tok/s | 8.2 s (2,235) | 25.5 s (2,268) | not measured |
| Makdok's engine, Compact | 50 tok/s | 5.6 s (3,279) | 16.8 s (3,431) | not measured |

The line "new code switched off" separates the two causes. The lighter file alone brings the writing from 49 to 61 tok/s,
the code brings the rest. Over several hours of varied questions, this fork wrote at 56 tok/s on average with Compact and
at 98 tok/s with C2-Lite.

### With the c2-lite engine, version 0.2

Version 0.2 of Makdok's engine writes about 1.8 times as fast on this PC. Both versions were measured one after the other
on the evening of 25 December 2026, with the settings of the table above. A browser, music, a chat program and a file sync
were open, so version 0.1 is slower here than above.

| This fork, C2-Lite | Short question, writing | 18,293 tokens, first token | 57,723 tokens, first token | Screenshot, first token |
| --- | ---: | ---: | ---: | ---: |
| With version 0.1 (one run) | 84 tok/s | 3.6 s (5,024) | 10.6 s (5,424) | 3.9 s |
| **With version 0.2 (2 runs)** | **141 and 153 tok/s** | 3.9 and 3.6 s (4,737 and 5,047) | 11.5 and 10.6 s (5,003 and 5,433) | 4.0 and 3.7 s |

**Why.** When a token needs an expert that is not on the card, the engine can copy it to the card, or let the processor
compute it in the RAM. At each start, Strata and version 0.1 time the processor and the link between the card and the RAM.
These are the medians on the test PC, for three experts:

| Engine and model file | Starts | Copied to the card, from the speed of the link | Computed by the processor |
| --- | ---: | ---: | ---: |
| 0.1.85, Compact | 27 | **185 us** | 277 us |
| This fork with version 0.1, C2-Lite | 19 | 226 us | **88 us** |

Strata does not use the processor while it writes drafts when the link between the card and the RAM is fast, 18 GB/s or
more. The link of this PC usually gives 24 to 31 GB/s. This was the right choice with Compact. Makdok's code for the
processor is faster, and the recorded graphs of the card need it. Version 0.1 still followed the rule, so it used the older
path on such a PC. Version 0.2 does not follow it for GGUF files.

- The setting `NCX_SPEC_CPU=1` does the same with version 0.1: 151 and 147 tok/s with it, 65 and 81 without, in four
  alternated runs with a context of 262,144 tokens and a margin of 1024.
- While the model writes, about 12 of the 28 threads of the processor are busy, instead of one. With `NCX_CPU_EXPERTS=8`,
  7 are busy and it writes at 134 tok/s (one run, version 0.1 with the setting).
- Compact was not measured again. The changes of version 0.2 are for GGUF files only.

### When other programs use the card

The engine keeps some memory of the card free while a conversation grows. The size
is `NCX_KV_MARGIN_MIB`, 256 in Makdok's settings. On the test PC this was not enough when another program took 1.9 GB of
the card after the model was loaded. Windows moved a part of the model out of the card, although the driver still reported
free memory:

| Another program takes 1.9 GB after the start | Reading a long text | Writing |
| --- | ---: | ---: |
| This fork, Compact, margin 256 | 69 tok/s | 23 to 55 tok/s |
| This fork, Compact, margin 1024 | 2,677 tok/s | 46 to 52 tok/s |
| This fork, C2-Lite, margin 1024 | 4,393 tok/s | 72 to 95 tok/s |

On a free card, the margin of 1024 costs about 5 % of the writing speed with Compact. It was not measured with C2-Lite.
The engine before the merge had the same trouble in another form: 57,723 tokens took 23 s with 1.4 GB used by other
programs, and 120 s with 1.9 GB.

## Settings

These are the settings of the test PC, in the form of a Strata run config. The paths are shortened.

```json
"args": [
  "--model", "Contour-C2-Lite-95B-A7B-MTP.gguf", "--ctx", "180000",
  "--vision", "NemoChonk-Nano-95B-A7B-Vision.strata", "--vision-mode", "cpu",
  "--conversation-cache-mib", "4096", "--kv", "bf16", "--tmax", "64",
  "--spec", "1", "--dmtp5", "gguf", "--vram-reserve-mib", "1024"
],
"nemochonk_vision": "NemoChonk-Nano-95B-A7B-Vision.strata",
"nemochonk_vision_device": "cpu",
"nemochonk_vision_ram_gib": 1.62,
"env": {
  "NCX_VISION_SWAP": "1", "NCX_KV_MARGIN_MIB": "1024", "NCX_PROFILE": "c2-lite/experts.profile",
  "NCX_CPU_ISA": "avx2", "NCX_RAM_KEEP_GIB": "3", "NCX_SCRATCH_MAX": "16", "NCX_PP_STAGE": "128,512",
  "NCX_PP_LM_MAX": "32768", "NCX_PP_FRAC": "0.92", "NCX_PP_LM_FRAC": "0.92", "NCX_SPEC_SAMPLED": "1"
}
```

- With the Compact pack: `NCX_PROFILE` is `0`, `--tmax 128 --cpu-experts 0` replaces `--tmax 64`, and
  `--spec 1 --dmtp5 gguf` is left out.
- To leave more of the processor to other programs, add `"NCX_CPU_EXPERTS": "8"`.
- What each variable does is listed in [Makdok's page](../c2-lite/HOW-IT-WORKS.md).
- `c2-lite/start.ps1` gives the engine the same settings from `c2-lite/config.json`, but with a margin of 256 and without
  the images. The three `nemochonk_vision` keys go in `server` there, the variables in `engine_env` and the arguments in
  `engine_args`. This way was run with Makdok's engine, not with this one.
- The engine of the test PC was built with CUDA 13.0 and the compiler of Visual Studio 2022, for RTX 50 cards only
  (`-DCMAKE_CUDA_ARCHITECTURES=120a`, target `ncx`). The server expects the program under the name `strata-nemochonk.exe`.
  Makdok uses CUDA 12.9 and has a script for all this, `c2-lite/build.ps1`.

## How it works

1. A request arrives with an image that is not in the conversation cache. No forward pass is running.
2. `Engine::lend_hot_tail()` waits for the device, notes which experts sit in the last hot slots (the coldest ones) and
   hands their memory to the encoder. Nothing is allocated, unmapped or moved, so the VRAM footprint stays the same and
   other programs on the card are not disturbed.
3. `NcxVision::encode_lent()` runs the usual GPU encoder in that block. The 1.68 GiB of weights do not have to fit: they
   are streamed from the pack, layer by layer, through two buffers (one uploads while the other is used). The FFN buffers
   share the memory of the attention scores and the softmax runs in place.
4. `Engine::take_back_hot_tail()` copies the same experts back into the same slots (50 to 80 ms).
5. The prompt is read in the big chunks already used for text prompts, and in passes of several chunks when it is long.

If the pool cannot lend enough memory, or if the GPU encoder fails, the CPU encoder does the work as before.

| Image after resizing | Memory with the resident encoder | Lent block |
| --- | ---: | ---: |
| 812x448 | 2.30 GiB | 0.56 GiB |
| 1540x868 | 3.15 GiB | 1.03 GiB |
| 1540x1540 (the largest) | 4.14 GiB | 1.59 GiB |

### Together with the c2-lite engine

Makdok's engine writes with recorded CUDA graphs, exchanges experts between two tokens, and reads long prompts in passes
of up to 32,768 tokens. The swap borrows the memory of these same experts. Four things were needed for both to work
together:

- **Exchanges are finished first.** `lend_hot_tail()` calls `c2_settle()` before it takes any slot. Without it, an expert
  promoted during the last answer could be registered in a slot that has just been lent.
- **Prompts with new images take the wide path.** Makdok's engine reads them with the older loop. Here they follow the
  same plan as text prompts when the swap is on (`wide_read` in `ncx_serve.inc`). `NCX_IMG_PP=0` goes back to the older
  loop.
- **The answer about an image uses the recorded graphs.** Once the last image row is in the context, the request counts as
  a text request again.
- **The warm-up stays.** Makdok's engine skips the recording of the graphs at the start as soon as there is an image
  encoder. It is now skipped only when the encoder lives on the card for good.

## Checks

`ncx_vision_test --pack Vision.strata --image X.png --gpu --lent` runs an image through both GPU paths. It fails if one
value of the output differs, or if one byte around the lent block has changed.

With the option off, the answers are those of the engine without this change. Use `--spec 0` to compare two builds: the
length of the speculative drafts depends on measured time, so two runs of the same engine can otherwise differ by a few
words.

After the merge with version 0.2 of the c2-lite engine, with the C2-Lite file:

- The `golden` command was run on three texts. The output is the same, byte for byte, as with version 0.1 when the processor's
  help is forced on (`NCX_CPU_EXPERTS=14`, `NCX_CPU_ADMIT=2`). It was not compared with Makdok's own build of version 0.2.
- 24 short questions and 8 images with known answers were asked again: 77 of 78 points, against 78 with version 0.1.
  The missing point is chance: asked 20 times, that question gets the point 17 times with version 0.2 and 17 times with 0.1.
  On a document of 108,402 tokens, 7 answers of 7 were right.
- Images were sent in several ways: a screenshot, a second question about it, two images at once, an image inside a long
  text, a request cut during an image, then a text and the same image again. The card read them all and no error came up.
  One number asked from the long text was that of the next line, as with version 0.1 and the same file.
- The five test files of the repository that name this engine pass: 146 tests, 1 skipped.

After the first merge, with version 0.1:

- The `golden` command was run on three texts with both model files. The output is the same as Makdok's, byte for byte.
- The server tests (`terminal/serve`) were run on Windows: 3,681 tests, 3,582 passed, 95 skipped, 4 failed. Three of these
  four fail in the same way without the merge. The fourth passes when it is run alone.
- `check_no_ggml.py` and `check_no_mmq.py` find nothing in the sources and in the built program.
- The builds for other cards and systems were not tried.

## Limits

- One GPU and an expert pool are required; with every expert in VRAM or with `--peer-device` nothing is lent.
- A STOP is answered after the image being encoded, not in the middle of it.
- The answer is not always word for word the one given with the CPU encoder: the two encoders round differently, as with
  `--vision-mode gpu`.
- Small text is not read better. A 1920x1080 screenshot is reduced to 1540x868 in every mode, and one letter of a file name was
  misread with the CPU encoder as well as with the swap. Both read a crop of the same screen correctly.
- Tested on one PC only (Windows, one RTX 50 card). Other NVIDIA generations have not been tried. Makdok reports that the
  AMD build of this engine does not work with the c2-lite changes.
- The merge was made with version 0.2 of Makdok's engine, of 25 December 2026.
