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

Full license texts: see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
Licenses follow the respective upstream projects; see each project's
repository for the authoritative license text.
