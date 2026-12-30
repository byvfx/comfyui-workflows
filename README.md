# ComfyUI workflows

Two ComfyUI graphs from a VFX artist, built around render passes: one takes passes in, the other gets passes out.

| Workflow | In | Out |
|---|---|---|
| [render_passes_to_creature.json](workflows/render_passes_to_creature.json) | Depth, line and color-mask passes from a 3D render | A finished photoreal creature image |
| [still_to_exr_passes.json](workflows/still_to_exr_passes.json) | One flat still | Seven 32-bit float EXRs for compositing: beauty, depth and five mattes |

Both were last run on ComfyUI 0.44 with a 12 GB NVIDIA card on 20 December 2026.

## Render passes to creature

![Masks, depth and lines go in, the finished creature comes out](examples/render_passes_to_creature.jpg)

The 3D render decides the shape, and the prompts decide the surface. Depth and line passes hold the model in place, while the mask pass gives skin, eyes and background a prompt each, so you can change one without disturbing the others.

**How to use it**

1. Copy the three `creature_*.png` files from `inputs/` into your ComfyUI `input` folder.
2. Load the workflow and run it. The seed is fixed so you can see what each change does.
3. Swap in your own passes. Paint the mask pass in pure red, green and blue, one color per region.

**Settings to change first**

- **Shape drifts from your model:** raise the depth strength (0.94 here).
- **Result looks traced:** lower the line strength (0.89 here).
- **Hard edges between regions:** raise the blur on the mask for that region.

**Models**

| File | Folder | Where |
|---|---|---|
| An SDXL Turbo checkpoint. I used WildCardX-XL Turbo V10; pick yours in the first node | `checkpoints` | Your choice |
| `control-lora-depth-rank256.safetensors` | `controlnet` | [stabilityai/control-lora](https://huggingface.co/stabilityai/control-lora/tree/main/control-LoRAs-rank256) |
| `mistoLine_rank256.safetensors` | `controlnet` | [TheMistoAI/MistoLine](https://huggingface.co/TheMistoAI/MistoLine) |

**Custom nodes:** [Inspire Pack](https://github.com/ltdrdata/ComfyUI-Inspire-Pack), [Impact Pack](https://github.com/ltdrdata/ComfyUI-Impact-Pack), [ComfyUI essentials](https://github.com/cubiq/ComfyUI_essentials), [KJNodes](https://github.com/kijai/ComfyUI-KJNodes)

A different checkpoint will need its own steps and CFG. The 15 steps and CFG 5 here suit the one I used.

## Still to EXR passes

![One still split into beauty, depth and five mattes](examples/still_to_exr_passes.jpg)

A flat image gives a compositor nothing to grab. This graph gives you a linear beauty pass, a depth pass and a matte for each part of the picture, so you can relight, defocus and grade in comp.

Segment Anything handles the large shapes. The antenna and the worn floorboards are too thin or too ragged for it, so those mattes are keyed from the color channels inside a garbage box.

**How to use it**

1. Copy `inputs/tv_set_still.png` into your ComfyUI `input` folder.
2. Turn on EXR support before ComfyUI starts, by setting the environment variable `OPENCV_IO_ENABLE_OPENEXR=1`. Without it the EXR nodes can't write files.
3. Load the workflow and run it. The EXRs land in `output/exr_passes`.

For your own image, move the Segment Anything points and the garbage boxes. They are placed for this shot.

**Good to know**

- Depth is relative, with near as bright. It isn't measured in real units.
- The still starts as 8-bit, so the beauty EXR is linear but holds no extra highlight range.

**Models:** Depth Anything V2 Large and SAM 2.1 Large. The loader nodes download both the first time you run the graph.

**Custom nodes:** [DepthAnythingV2](https://github.com/kijai/ComfyUI-DepthAnythingV2), [segment-anything-2](https://github.com/kijai/ComfyUI-segment-anything-2), [KJNodes](https://github.com/kijai/ComfyUI-KJNodes), [HQ Image Save](https://github.com/spacepxl/ComfyUI-HQ-Image-Save)

---

Made by [Brandon Young](https://byvfx.com/vfx/). I also make [Comfyless](https://github.com/byvfx/comfyless), an extension for ComfyUI.

## License

[MIT](LICENSE)
