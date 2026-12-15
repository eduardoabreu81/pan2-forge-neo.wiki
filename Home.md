# PAN 2 for Forge Neo

Generate **videos of up to 20 seconds** with [PAN 2](https://huggingface.co/IFM/PAN2), the world model by the Institute of Foundation Models (MBZUAI), inside [Forge Neo](https://github.com/Haoming02/sd-webui-forge-classic/tree/neo) or [reForge](https://github.com/Panchovix/stable-diffusion-webui-reForge): describe a scene and what happens in it, or start from a picture, and get an MP4 made with the checkpoint, preset and Generate button you already know.

[![A skater drops into a concrete bowl, carves, airs above the coping and rolls out as her dog runs to meet her](https://raw.githubusercontent.com/wiki/eduardoabreu81/pan2-forge-neo/media/skatepark-8s.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/pan2-forge-neo/media/skatepark-8s.mp4)

*Four events and six camera moves in one continuous shot, from one PAN 2 description ([how](Examples#a-story-with-camera-moves-skatepark-8-seconds)).*

> [!IMPORTANT]
> **Work in progress - version 0.3.0.** Checked on an NVIDIA RTX 6000 Ada (48 GB) with 62 GB of system RAM and on an A40 (48 GB) with 50 GB. PAN 2 is a 29-billion-parameter model: plan for a large graphics card and plenty of system RAM.

## Where to start

| | |
| --- | --- |
| Install it | The [README](https://github.com/eduardoabreu81/pan2-forge-neo#-installation): the extension, the three model files and the **PAN 2** UI preset (**pan2** on an older Forge Neo) |
| See what it can do | [Examples](Examples): FastPAN2 from a picture and from text, a story with camera moves, a side-by-side with MiniMax H3, the trained size |
| Use it on reForge | The README's [reForge](https://github.com/eduardoabreu81/pan2-forge-neo#-reforge) section: the **Video** tab, the **First frame** field and **Family defaults** |
| Write a description | [Writing the description](Examples#writing-the-description) |
| How long it takes, what it needs | [Performance and Memory](Performance-and-Memory): time per step at each size, VRAM, INT8 or NVFP4 |
| What changed in each version | [Changelog](Changelog) |

[Repository and README](https://github.com/eduardoabreu81/pan2-forge-neo) · [Report a problem or suggest a feature](https://github.com/eduardoabreu81/pan2-forge-neo/issues)
