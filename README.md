# sculptplus-refcanvas-models

AI models that Sculpt+ and RefCanvas fetch when the user asks for them. They aren't built into the apps.

## u2netp.onnx

The sticker pack maker's AI cut-out: U²-Net-p, the small version of U²-Net, a salient object detection model.

- **Authors:** Xuebin Qin, Zichen Zhang, Chenyang Huang, Masood Dehghan, Osmar R. Zaiane, Martin Jagersand. Paper: "U²-Net: Going Deeper with Nested U-Structure for Salient Object Detection" (Pattern Recognition, 2020).
- **Source:** github.com/xuebinqin/U-2-Net. This copy is the ONNX export rembg publishes: github.com/danielgatis/rembg/releases/download/v0.0.0/u2netp.onnx.
- **License:** Apache License 2.0 (see LICENSE). Unchanged from that copy.
- **Size:** 4,574,861 bytes.
- **SHA-256:** `309c8469258dda742793dce0ebea8e6dd393174f89934733ecc8b14c76f4ddd8`. The apps refuse any other file.
- **Input:** `input.1`, 1×3×320×320, RGB divided by its maximum, then (x − mean) / std with mean (0.485, 0.456, 0.406) and std (0.229, 0.224, 0.225).
- **Output:** the first output, 1×1×320×320, how sure the model is that each pixel is the subject.
