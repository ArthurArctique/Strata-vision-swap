# Vision swap for NemoChonk (Mistral 5 Nano)

**En bref.** Sur une carte de moins de 24 Go, Strata analyse les images avec le processeur : environ 34 s pour une
grande capture d'écran. Avec `NCX_VISION_SWAP=1`, la carte graphique s'en charge le temps de l'analyse (3 s), dans la
mémoire prêtée par les experts les moins utilisés, puis tout revient exactement à sa place. La vitesse du texte ne
change pas.

This page describes an experimental option of the `strata-nemochonk` engine in this fork. It is off by default.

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

The engine log says `[vision-swap] on: ...` at the start, then two lines per image.

| Variable | Effect |
| --- | --- |
| `NCX_VISION_SWAP=1` | Images run on the GPU inside lent expert slots; prompts with images are read in big chunks. |
| `NCX_IMG_PP=0` | Goes back to `--tmax` chunks for prompts with new images (`1` turns the big chunks on without the swap). |

## Results

RTX 5070 12 GB, i7-14700KF, 64 GB of RAM, Windows 11, Compact pack, `--ctx 180000 --tmax 128 --cpu-experts 0`,
`NCX_RESERVE_GIB=1.5` (2.75 for the resident GPU encoder, which does not start with less). Greedy decoding, one run each.

| Request | | Encoder on the CPU | Encoder resident on the GPU | Vision swap |
| --- | --- | ---: | ---: | ---: |
| 1600x900 screenshot (1772 tokens) | image | 33.7 s | 3.0 s | 3.0 s |
| | prompt | 6.4 s | 7.0 s | 1.0 s |
| | first token after | **40.1 s** | **10.0 s** | **4.1 s** |
| 800x430 crop (519 tokens) | image | 5.9 s | 0.5 s | 0.6 s |
| | prompt | 2.5 s | 2.7 s | 0.9 s |
| | first token after | **8.4 s** | **3.2 s** | **1.5 s** |
| Text decoding right after an image | | 46-49 tok/s | 32 tok/s | 46-48 tok/s |

## How it works

1. A request arrives with an image that is not in the conversation cache. No forward pass is running.
2. `Engine::lend_hot_tail()` waits for the device, notes which experts sit in the last hot slots (the coldest ones) and
   hands their memory to the encoder. Nothing is allocated, unmapped or moved, so the VRAM footprint stays the same and
   other programs on the card are not disturbed.
3. `NcxVision::encode_lent()` runs the usual GPU encoder in that block. The 1.68 GiB of weights do not have to fit: they
   are streamed from the pack, layer by layer, through two buffers (one uploads while the other is used). The FFN buffers
   share the memory of the attention scores and the softmax runs in place.
4. `Engine::take_back_hot_tail()` copies the same experts back into the same slots (50 to 80 ms).
5. The prompt is read in the big chunks already used for text prompts.

If the pool cannot lend enough memory, or if the GPU encoder fails, the CPU encoder does the work as before.

| Image after resizing | Memory with the resident encoder | Lent block |
| --- | ---: | ---: |
| 812x448 | 2.30 GiB | 0.56 GiB |
| 1540x868 | 3.15 GiB | 1.03 GiB |
| 1540x1540 (the largest) | 4.14 GiB | 1.59 GiB |

## Checks

`ncx_vision_test --pack Vision.strata --image X.png --gpu --lent` runs an image through both GPU paths. It fails if one
value of the output differs, or if one byte around the lent block has changed.

With the option off, the answers are those of the unmodified engine. Use `--spec 0` to compare two builds: the length of the
speculative drafts depends on measured time, so two runs of the same engine can otherwise differ by a few words.

## Limits

- One GPU and an expert pool are required; with every expert in VRAM or with `--peer-device` nothing is lent.
- A STOP is answered after the image being encoded, not in the middle of it.
- The answer is not always word for word the one given with the CPU encoder: the two encoders round differently, as with
  `--vision-mode gpu`.
- Small text is not read better. A 1920x1080 screenshot is reduced to 1540x868 in every mode, and one letter of a file name was
  misread with the CPU encoder as well as with the swap. Both read a crop of the same screen correctly.
- Tested on one PC only (Windows, one RTX 50 card). Other NVIDIA generations and AMD cards have not been tried.
