# mytune-models

Model files downloaded by the **My Tune** Android app (vocal removal / MR maker).
The app downloads these files only when the user turns on vocal removal. No personal data is sent.

## htdemucs_int8.onnx

| | |
|---|---|
| Model | HT-Demucs v4 (`htdemucs`, 4 stems: drums, bass, other, vocals) |
| Original | [facebookresearch/demucs](https://github.com/facebookresearch/demucs) — MIT License, © Meta Platforms, Inc. and affiliates |
| ONNX export | [StemSplitio/htdemucs-onnx](https://huggingface.co/StemSplitio/htdemucs-onnx) (`htdemucs.onnx`, MIT) |
| Change | Dynamic int8 quantization of MatMul/Gemm weights (onnxruntime `quantize_dynamic`) |
| Input / output | `mix` [1, 2, 343980] float32, 44.1 kHz → `stems` [1, 4, 2, 343980] |
| Size | 223,368,646 bytes |
| SHA-256 | `ee0b87c415ed77e05c11424ea1705ae1c71ea784ce7c8e1593e974b9ce6fb475` |

Download: see [Releases](../../releases).

## License

MIT — see [LICENSE](LICENSE).
