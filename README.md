# Stable Diffusion 1.5 inpainting for the Snapdragon 8 Gen 3 AI chip

A modified copy of [stable-diffusion-v1-5/stable-diffusion-inpainting](https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-inpainting), prepared so that a phone app can run it on the phone itself. The files are under [Releases](../../releases).

It redraws muscle on skin that is already bare, in photos of consenting adults. What it is asked for is fixed and already encoded in `start.bin`; there is no text encoder, so it can't be given other prompts.

## What was changed

These are not the original files. The original model was:

- split into six parts: an encoder, a decoder, and four parts (`a` to `d`) that together are the UNet
- converted to 16-bit numbers and to fixed sizes (512 × 512 pixels)
- compiled for one chip, the SM8650 (Hexagon V75), with Qualcomm QNN 2.51.0 through ONNX Runtime

The text encoder and safety checker are not included. The files only work on that chip, and need ONNX Runtime with its QNN execution provider.

Each part is a pair: `PART-model.onnx` and `PART-model_qnn.bin`. To use one, put both in a folder of their own, named `model.onnx` and `model_qnn.bin`. `SHA256SUMS` lists what every file should be.

## Licence

[CreativeML Open RAIL-M](LICENSE), the same as the original. Copyright (c) 2022 Robin Rombach and Patrick Esser and contributors.

**By using or passing on these files you agree to the use restrictions in paragraph 5 and Attachment A of the licence**, and must hold anyone you pass them on to, and anyone who uses them through your app, to the same restrictions. Among other things, the model must not be used to break the law, to exploit or harm minors, to harass or defame anyone, or to spread false information in order to harm others.

There is no warranty of any kind. This is not made or endorsed by the authors of Stable Diffusion, Qualcomm or Microsoft.
