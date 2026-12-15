# Performance and memory

Unless said otherwise, the numbers on this page were measured on **one machine**: an NVIDIA RTX 6000 Ada (48 GB) with 62 GB of system RAM on RunPod, Forge Neo `neo 2.32` (`a31a8ba0`), the extension at v0.1.0. Smaller cards have not been tested yet.

The files were the INT8 ones of that time (`PAN2_int8_convrot_full`, `PAN2_qwen3_5_int8_convrot`, `PAN2_vae_fp16`), which are no longer on Hugging Face - today's are [Comfy-Org's](https://huggingface.co/Comfy-Org/PAN2) - with the official recipe of the **PAN 2** UI preset: Euler, Simple, 50 steps, CFG 2.5, Shift 9.

## Time

| Size | Frames | Per step | Whole clip |
| --- | ---: | ---: | ---: |
| **1248×704** (the trained size) | 121 (5 s) | 16.8 s | 912 s, about 15 minutes |
| 832×512 | 121 (5 s) | about 8 s | - |
| 832×480 | 193 (8 s) | 13.7 s | 845 s, with the model switched in |
| 640×384 | 121 (5 s) | 5.3 s | 282 s |
| 640×352 | 49 (2 s) | 1.8 s ([below](#check-your-setup-with-a-small-clip-first)) | - |

The whole clip is the full request through Forge's API - text encoder, 50 steps, decode and MP4 - with the model already loaded unless noted. At CFG 2.5 every step runs the model twice (with the prompt and with the negative prompt), so 50 steps are 100 passes of a 29-billion-parameter model: time grows quickly with the size and the length of the clip. The clips themselves are on the [Examples](https://github.com/eduardoabreu81/pan2-forge-neo/wiki/Examples) page.

## FastPAN2, and reForge

Measured on another machine: an NVIDIA A40 (48 GB) with 50 GB of system RAM on RunPod, the extension at v0.3.0, Comfy-Org's INT8 files, 121 frames (5 seconds). The whole request with the model loaded, unless noted.

| Model | Size | Forge Neo | reForge |
| --- | --- | ---: | ---: |
| **FastPAN2**, 8 steps, CFG 1 | 640×384 | 53 s | 27 s |
| **FastPAN2**, 8 steps, CFG 1 | 832×480 | - | 45 s |
| **FastPAN2**, 8 steps, CFG 1 | 1248×704 | - | 146 s, with the model switched in |
| **PAN 2**, 50 steps, CFG 2.5 | 640×384 | 376 s | 208 s |

## Check your setup with a small clip first

[![A potter shapes clay on a spinning wheel, a 2-second check clip at 640x352](https://raw.githubusercontent.com/wiki/eduardoabreu81/pan2-forge-neo/media/potter-quick-check.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/pan2-forge-neo/media/potter-quick-check.mp4)

The potter description from the [README](https://github.com/eduardoabreu81/pan2-forge-neo#-tips) at **640×352 and 49 frames** (2 seconds): 1.8 s per step, about a minute and a half for the 50 steps. A clip like this shows in a few minutes that the files, the VAE and FFmpeg are right before you start a long one. This one was made on a newer Forge Neo (`308fa6f9`, after the GGUF update) to check that the extension still works there.

## Memory

| | INT8 files |
| --- | --- |
| **VRAM** | 46 of the 48 GB at 1248×704 with 121 frames |
| **System RAM** | 62 GB was enough |

- **Longer clips at 1248×704** need more than 48 GB: plan for an 80-96 GB card, or use a smaller size such as 832×480 (8 seconds fit on the 48 GB card).
- Start with the defaults of Forge Neo's memory management; Never OOM and 24 GB cards have not been tested yet. If you try PAN 2 on a smaller card, please share your results in the [issues](https://github.com/eduardoabreu81/pan2-forge-neo/issues).

## INT8 or NVFP4

Both files load and generate. NVFP4 runs natively only on RTX 50 series cards: on the RTX 6000 Ada it was emulated and **slower** - about 2.9 s per step against 1.6 s with INT8 in a short test clip, with a nearly identical picture. On cards before the RTX 50 series, use INT8, which is also closer to the original model.

## Loading and switching

- **The first load of a new model file is slow.** Forge reads the whole file once to compute its hash: about 2 minutes from RunPod's network disk. Later loads skip it.
- **Added a file while Forge is open?** The refresh button next to the **Checkpoint** list also refreshes the **VAE / Text Encoder** list; no restart needed. (Forge's API refresh calls do not update the VAE / Text Encoder list.)
- **Do not change the UI preset while a clip is generating** - for example one started from the API or another browser tab. Forge switches the model in the middle of the run.
