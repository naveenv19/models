# Hideout model files

The on-device models that the Hideout app downloads, once, when its owner turns on a Smart feature. They run only on
the phone. Each file is checked against its SHA-256 before the app uses it, and the app sends nothing about its owner
or their photos when it downloads them. Nothing else is in this repository. Licences and sources: `licenses/`.

The app downloads from the commit 9eeff0f9b6a391d0334fe2f60b63035dbdf92196 of `main`: `https://raw.githubusercontent.com/naveenv19/models/9eeff0f9b6a391d0334fe2f60b63035dbdf92196/<path>`, so the files it trusts never change under it.

| Path | Bytes | SHA-256 | Used by | Licence |
|---|---|---|---|---|
| `android/clip_bpe.txt.gz` | 1,356,917 | `924691ac288e54409236115652ad4aa250f48203de50a9e4722a6ecd48d6804a` | Photo search | MIT (TinyCLIP; CLIP tokenizer data MIT) |
| `android/clip_image.onnx` | 40,356,733 | `4f30c6fa2aae06f77232bfcc9c55faefb63cd5335693540380d3af16611f9ca3` | Photo search | MIT (TinyCLIP; CLIP tokenizer data MIT) |
| `android/clip_text.onnx` | 45,054,927 | `6fb33f6e6a2bc4352857d13ed02fb4295f365daf1a3a504aefe885477dc25709` | Photo search | MIT (TinyCLIP; CLIP tokenizer data MIT) |
| `android/face_detect_yunet.onnx` | 232,589 | `8f2383e4dd3cfbb4553ea8718107fc0423210dc964f9f4280604804ed2552fa4` | Faces | MIT (YuNet) |
| `android/face_recognize_auraface.onnx.part00` | 94,371,840 | `dbb3b01569145146ff5726a06b2a2001855be74bf7e697b344f09edc505c5339` | Faces | Apache 2.0 (AuraFace) |
| `android/face_recognize_auraface.onnx.part01` | 36,027,878 | `a3f33bb6b00f26a7e79a7c8585c79a2033dbb698c81baeeec00cf82b0cf359c3` | Faces | Apache 2.0 (AuraFace) |
| `android/text_det.onnx` | 2,674,015 | `d1de8192b9c8c0e68a4c341605604b76b7c18d15b0e6167624f49e1e484f7cdb` | Read text | Apache 2.0 (PP-OCRv6 via RapidOCR) |
| `android/text_rec.onnx` | 13,814,888 | `63265309acf16501b70911a08e5cb177b98e405b8c5e5b6b34ebe1721fc841b2` | Read text | Apache 2.0 (PP-OCRv6 via RapidOCR) |
| `android/whisper_decoder.onnx` | 53,692,803 | `dd4761a3f7add26afda3512abff4706920404c2517e85a9f2ff090b0c0987909` | Speech to text | MIT (Whisper) |
| `android/whisper_encoder.onnx` | 23,201,320 | `6e8001198c490bbae018c0044f630c2915efb826bad957006ce36152d0ab2a10` | Speech to text | MIT (Whisper) |
| `android/whisper_vocab.bin.gz` | 212,495 | `9502c8197bf2ee47cf8364c5fb0309dc52c895e1943223b1b10f6e0574799308` | Speech to text | MIT (Whisper) |
| `ios/ClipImage.Manifest.json` | 617 | `801f9f94acb77f02ba325c32f7e3549d6dff2d2823643709fdcc2ff459045882` | Photo search | MIT (TinyCLIP) |
| `ios/ClipImage.model.mlmodel` | 149,049 | `ca0b4b380d5e72d5c67c8341285da2eeab710bd0c8902a01f4f1824540657d11` | Photo search | MIT (TinyCLIP) |
| `ios/ClipImage.weight.bin` | 39,908,544 | `f6df4654d8b4f6c4c769e473deba46cdb7df00c8f85865e7ce9fd6040cb4a4d3` | Photo search | MIT (TinyCLIP) |
| `ios/ClipText.Manifest.json` | 617 | `5f654333edd620f82107b7d42028f733030004869a9aaf8493003197f5ff284b` | Photo search | MIT (TinyCLIP) |
| `ios/ClipText.model.mlmodel` | 77,558 | `c73d393256e7a622cf51424202d74cd3ca270253c8234333785a16e6991046b9` | Photo search | MIT (TinyCLIP) |
| `ios/ClipText.weight.bin` | 69,933,056 | `c87e320d641f7ae9f888fb142d671f980b97313110ee221a60945b6637d8cc47` | Photo search | MIT (TinyCLIP) |
| `ios/FaceDetect.Manifest.json` | 617 | `8ae1b218661ae194e8a9390ae233b129fa10b9882301f8bd449f81d9ca609706` | Faces | MIT (YuNet) |
| `ios/FaceDetect.model.mlmodel` | 84,284 | `bc93f8966c530cab698e6e1ac8eaf162db0ada3226f37ad160494f8ab89eaa66` | Faces | MIT (YuNet) |
| `ios/FaceDetect.weight.bin` | 112,020 | `d6296bc3ae3048bf3815ef7df8ee934fde48018276c0b2278f93ba359556103b` | Faces | MIT (YuNet) |
| `ios/FaceRecognize.Manifest.json` | 617 | `3c134220861050e115d2432cb0ed1a594ff15cd32119a96071b4ffcc8b5a0831` | Faces | Apache 2.0 (AuraFace) |
| `ios/FaceRecognize.model.mlmodel` | 278,190 | `a3b5d1eb02bf5e06fed0a467a5a07033a8efd976b19df89895e76415efae1106` | Faces | Apache 2.0 (AuraFace) |
| `ios/FaceRecognize.weight.bin` | 65,347,136 | `b85a3ad6c8a3c6c189d052c46f6ae86f6562faa91535a8a5276aadf703716048` | Faces | Apache 2.0 (AuraFace) |
| `ios/WhisperDecoder.Manifest.json` | 617 | `2e78e37e0807d0d106b4cd70ecb359b09d1f72ebd1cb1a73f1f15ddf71c9ca41` | Speech to text | MIT (Whisper) |
| `ios/WhisperDecoder.model.mlmodel` | 125,365 | `a4be0c61e1f5816b709bc49f42b5f386a225d98e89f2ba1108b0d71b8adddbbc` | Speech to text | MIT (Whisper) |
| `ios/WhisperDecoder.weight.bin` | 52,348,208 | `eacb891e055f8bc66bb5057312f8c8a985c0b630fd168811e07e85e3d2afa512` | Speech to text | MIT (Whisper) |
| `ios/WhisperEncoder.Manifest.json` | 617 | `2215399ded39a9a884decc4948e60e09b900048cc7b714777aa049561553c6ef` | Speech to text | MIT (Whisper) |
| `ios/WhisperEncoder.model.mlmodel` | 73,247 | `f6d6eb8168319d9b20a759670f11c3faded235110855bdfe411dada99a495ad9` | Speech to text | MIT (Whisper) |
| `ios/WhisperEncoder.weight.bin` | 20,704,000 | `dafc18bbafc7294183199b87874550b0d31fc0c25ffa8cd1eb3102b5f2962ec6` | Speech to text | MIT (Whisper) |
| `ios/clip_bpe.txt` | 3,194,984 | `67603cfda2e032ad77b5f8808af37789d590db664b26df8705d2bf8b3c553fc8` | Photo search | MIT (TinyCLIP; CLIP tokenizer data MIT) |
| `ios/whisper_vocab.bin` | 373,068 | `4adaf8fa656558c811367e3c98d146df680dbda5efb1cc90353923f5a4572acd` | Speech to text | MIT (Whisper) |

`android/face_recognize_auraface.onnx` is in two parts (git takes no file over 100 MB); the app joins them and checks
the whole file: 130,399,718 bytes, SHA-256 `2f1bb55fd852fedb992ab44178205053e84a40d5cd322bfe851c5136c399e3ca`.

On iPhone each Core ML package comes as three files (`<name>.Manifest.json`, `<name>.model.mlmodel`,
`<name>.weight.bin`); the app puts them back as `<name>.mlpackage` and compiles it on the phone.

Android files are ONNX models for ONNX Runtime; iPhone files are Core ML packages converted from the same weights.
