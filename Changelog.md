# Changelog

See also the [releases](https://github.com/eduardoabreu81/pan2-forge-neo/releases).

## v0.3.1 - Off reForge's Verified List

- **Off reForge's list of verified scripts** - the extension no longer adds itself to it, so reForge decides which scripts it has verified. reForge's notice about scripts not verified with a model family may name this extension again

## v0.3.0 - FastPAN2 And reForge

- **FastPAN2** - IFM's distilled PAN 2 makes a clip in **8 steps without CFG**, about 12 times fewer model passes than PAN 2. Pick its checkpoint and the **FastPAN 2** UI preset; it takes the same text encoder, VAE, prompts and first frame
- **Works on reForge** - on [reForge](https://github.com/Panchovix/stable-diffusion-webui-reForge) (Gradio 6), which runs both models itself in its **Video** tab, the extension adds what reForge lacks: a clip that starts from your picture (the **First frame** field), the released negative prompt when yours is empty, descriptions kept as you wrote them, and the released settings under **Family defaults**
- **Comfy-Org's PAN 2 files** - `pan2_int8_convrot` from [Comfy-Org/PAN2](https://huggingface.co/Comfy-Org/PAN2) now loads; before, it stopped with an error. The files the README linked until now are no longer on Hugging Face, so the links are Comfy-Org's

## v0.2.0 - Forge Neo's New Presets

- **Works with Forge Neo's new UI presets** - after Forge Neo's [presets update](https://github.com/Haoming02/sd-webui-forge-classic/pull/1680) the extension stayed disabled; it now loads on the new Forge Neo and on older ones. The preset is now called **PAN 2**, still sets the official recipe with 241 frames at 24 fps, and shows in Forge's **Preset Editor**, where you can change it or save your own variants

## v0.1.0 - First Public Preview

- **PAN 2 text-to-video** - on Forge Neo's own loader, samplers and video output
- **Image-to-video** - your img2img picture becomes the first frame of the clip
- **The released negative prompt** - used on its own when the negative prompt is empty
- **PAN 2 UI preset** - the official sampling recipe in one click
