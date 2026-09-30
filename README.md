# Speaker Notes AI Teleprompter — Language Packs

Distribution mirror for the offline speech-recognition language packs
used by **Speaker Notes AI Teleprompter for PowerPoint** (MIKAN LLC).

These are repackaged (int8-pruned) builds of openly published models,
mirrored here so the app's download URLs stay stable. All credit goes
to the original authors:

| Pack | Model | Author / Source | License |
|------|-------|-----------------|---------|
| zh | Paraformer-large-Chuan (int8 ONNX) | [ASLP-lab / WSChuan-ASR](https://huggingface.co/ASLP-lab/WSChuan-ASR) (WenetSpeech-Chuan project, NPU); a fine-tune of **Paraformer**-large by [Alibaba FunASR](https://github.com/modelscope/FunASR); ONNX export by [csukuangfj](https://huggingface.co/csukuangfj/sherpa-onnx-paraformer-zh-int8-2025-10-07) | Apache-2.0 + [FunASR Model License](https://github.com/modelscope/FunASR/blob/main/MODEL_LICENSE) |
| sensevoice | **SenseVoice**-Small (int8 ONNX, 2024-07-17 export) — Korean pack since app v1.2.2 | [Alibaba FunAudioLLM / FunASR — SenseVoice](https://github.com/FunAudioLLM/SenseVoice); ONNX export by [csukuangfj / k2-fsa](https://github.com/k2-fsa/sherpa-onnx) | [FunASR Model License](https://github.com/modelscope/FunASR/blob/main/MODEL_LICENSE) |
| ko | Zipformer Korean 2024-06-24 (int8) — Korean pack of app v1.1.0 and earlier (kept for those versions) | [johnBamma / icefall](https://huggingface.co/johnBamma/icefall-asr-ksponspeech-zipformer-2024-06-24); trained on KsponSpeech provided by [AI Hub (NIA)](https://aihub.or.kr); ONNX via [k2-fsa](https://huggingface.co/k2-fsa/sherpa-onnx-zipformer-korean-2024-06-24) | Apache-2.0 |
| ru | GigaAM **v2** transducer (int8) | [SberDevices / GigaChat Team](https://github.com/salute-developers/GigaAM); ONNX via k2-fsa/sherpa-onnx | [MIT](https://github.com/salute-developers/GigaAM/blob/main/LICENSE) (Copyright (c) 2024 GigaChat Team) |
| multi | Whisper small (int8 ONNX) | [OpenAI Whisper](https://github.com/openai/whisper); ONNX via k2-fsa/sherpa-onnx | [MIT](https://github.com/openai/whisper/blob/main/LICENSE) (Copyright (c) 2022 OpenAI) |
| nb | **NB-Whisper** small, verbatim variant (int8 ONNX) — Norwegian (Bokmål) pack since app v1.2.3 | [National Library of Norway, NbAiLab — nb-whisper-small-verbatim](https://huggingface.co/NbAiLab/nb-whisper-small-verbatim); a fine-tune of [OpenAI Whisper](https://github.com/openai/whisper) small; ONNX conversion by MIKAN LLC with the k2-fsa/sherpa-onnx export scripts | Apache-2.0 |

## Which file is my language?

Each pack is one `.tar.bz2` in the [packs-v1 release](https://github.com/mikan-japan/teleprompter-models/releases/tag/packs-v1):

| Your language | File to download | Size |
|---|---|---|
| Norwegian (norsk bokmål) — app v1.2.3 or later | `nb.tar.bz2` | 299 MB |
| Korean (한국어) — app v1.2.2 or later | `sensevoice.tar.bz2` | 162 MB |
| Chinese (中文, 简体/繁體) | `zh.tar.bz2` | 225 MB |
| Russian (Русский) | `ru.tar.bz2` | 172 MB |
| Spanish, French, German, Italian, Portuguese, Dutch, Polish, Turkish, Swedish, Danish, Finnish, Czech, Ukrainian, Romanian, Hungarian, Greek, Indonesian, Vietnamese, Thai, Malay (and Norwegian on app v1.2.2 or earlier) | `multi.tar.bz2` | 209 MB |

Japanese and English are built into the app.

## Manual install (when the in-app download is blocked)

1. Download the file for your language from the table above. Do not unpack it.
2. In the app, open the language settings and click **Install from file…**, then pick the downloaded `.tar.bz2`.
3. The app verifies and installs the pack; voice following for that language is available right away.

The file must keep its name (`nb.tar.bz2`, `multi.tar.bz2`, …): the app recognises the pack by the folder inside the archive and by the file name.

All packs were converted to ONNX via [k2-fsa/sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx)
(Apache-2.0) and int8-pruned/repackaged by MIKAN LLC (i.e. the files
are modified from the originals).

Attribution notes:

- The Chinese pack retains the model name "Paraformer" and credits
  Alibaba FunASR as required by the FunASR Model License Agreement.
- The sensevoice pack retains the model name "SenseVoice" and credits
  Alibaba FunAudioLLM / FunASR as required by the same agreement.
- The Korean pack's model was trained using KsponSpeech data from
  AI Hub (한국지능정보사회진흥원, NIA).
- The Norwegian pack is NB-Whisper by the National Library of Norway
  (Nasjonalbiblioteket, AI Lab), trained on Norwegian parliament,
  broadcast-subtitle and audiobook speech; the verbatim variant is used.

Full license texts: see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
Licenses follow the respective upstream projects; see each project's
repository for the authoritative license text.
