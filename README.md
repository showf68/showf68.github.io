# Hebrew Open AI Models Portal

Live portal: **https://showf68.github.io/**

Open-weights Hebrew AI models ready to self-host on a single GPU:
- **KolAI-Nikud** (Apache-2.0, `kolai-he/KolAI-Nikud`, code and evaluation: https://github.com/kolai-he/KolAI-Nikud): open-weights Hebrew G2P / Nikud ONNX model (73.1% `MILIM-Bench`, best telephony-style accuracy of the open models we measured; trained on public text plus private telephony sentences that are not released)
- **HebVoice** (MIT): Hebrew speech server **built on [BlueTTS / BlueV3](https://github.com/maxmelichov/BlueTTS) by Maxim Melichov, which produces all the speech** (+ `KolAI-Nikud`, 12 mixes of the BlueV3 voices, 40× real-time, FLAC 8 kHz telephony)
- **KolAI-Voice** (MIT, `kolai-he/KolAI-Voice`): the production Hebrew voice style for BlueV3, mixed from voices built into BlueTTS by Maxim Melichov (`jonathan_pro_dp`)
- **KolAI-STT** (Apache-2.0, `kolai-he/KolAI-STT`, served by the HebSTT server): Hebrew telephony Whisper model (`-28%` CER vs official `ivrit.ai` base on 8 kHz calls)
