---
title: 'QVAC TranscribePsy2: More Accurate Multilingual Speech Recognition, from Phone
  to GPU'
title_original: 'QVAC TranscribePsy2: More Accurate Multilingual Speech Recognition,
  from Phone to GPU'
date: '2026-12-10'
source: Hugging Face Blog
source_url: https://huggingface.co/blog/qvac/transcribepsy2
author: ''
summary: '[翻译失败，原文如下]


  # QVAC TranscribePsy2: More Accurate Multilingual Speech Recognition, from Phone
  to GPU


  Today, Tether AI Research is releasing Transcrib...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-10T16:13:31.621268'
---

[翻译失败，原文如下]

# QVAC TranscribePsy2: More Accurate Multilingual Speech Recognition, from Phone to GPU

Today, Tether AI Research is releasing TranscribePsy2, the second generation of our open speech recognition family. It comes in two sizes:TranscribePsy2-0.6B, which covers 25 European languages and is more accurate than NVIDIA'sParakeet-TDT-0.6B-v3on every test set of theOpen ASR Leaderboard, andTranscribePsy2-250M-EU-sub, a 254M model for eight languages that makes a quarter fewer errors than thefirst generationat the same size. Both run on phones, laptops and workstations as GGUF (0.6B,250M-EU-sub) withqvac-fabric-speech.cpp, and on GPUs in PyTorch or TensorRT throughfast-gpu-asr.

## Key Highlights

- Two models, one family.TranscribePsy2-0.6B covers 25 European languages; TranscribePsy2-250M-EU-sub covers the 8 languages of Multilingual LibriSpeech at 254M parameters. Both run on phones, laptops and workstations as GGUF, and on GPUs through NVIDIA NeMo or TensorRT (fast-gpu-asr).
- TranscribePsy2-0.6B beats Parakeet-TDT-0.6B-v3 on all 25 Open ASR Leaderboard test sets, with 19% fewer errors in English and 17% fewer in the multilingual track, and makes 20% fewer errors on average across the 24 languages of Common Voice test sets, at the same size and speed.
- TranscribePsy2-250M-EU-sub beats the previous generation on all 25 test sets, with 27% fewer errors in English and 25% fewer in the multilingual track, at the same size.
- Both models set new points on the Open ASR Leaderboard's Pareto frontiersfor accuracy vs speed and accuracy vs model size: TranscribePsy2-0.6B in both the English and the multilingual tracks, and TranscribePsy2-250M-EU-sub in the multilingual track.
- Fast on GPUs.With fast-gpu-asr, TranscribePsy2-0.6B runs 2.5 to 3.3 times faster than in NVIDIA NeMo on the same GPU, and TranscribePsy2-250M-EU-sub runs at over 17,000 times real time in English on one NVIDIA H100 GPU.
- Open weights, released as PyTorch (NeMo) checkpoints, a sample TensorRT build and GGUF builds from 16-bit to 4-bit under Apache 2.0. These models are intended to support researchers and for educational purposes.

## Copyright Complaints

We will take appropriate actions in response to notice of copyright infringement. If you believe your work has been used or copied in a manner that infringes upon your intellectual property rights, please emaildata-apps@tether.ioidentifying and describing both the copyrighted work and alleged infringing content to file a notice of infringement.

## Introducing TranscribePsy2

Tether Data, S.A. de C.V. (Tether AI Research, we, us, our) presents TranscribePsy2 in two models:

- TranscribePsy2-0.6B(627M parameters) covers the same 25 European languages as Parakeet-TDT-0.6B-v3: Bulgarian, Croatian, Czech, Danish, Dutch, English, Estonian, Finnish, French, German, Greek, Hungarian, Italian, Latvian, Lithuanian, Maltese, Polish, Portuguese, Romanian, Russian, Slovak, Slovenian, Spanish, Swedish and Ukrainian. It transcribes verbatim by default and has an optional clean mode for edited transcripts.
- TranscribePsy2-250M-EU-sub(254M parameters) covers the eight languages of Multilingual LibriSpeech: Dutch, English, French, German, Italian, Polish, Portuguese and Spanish. It is the second generation of TranscribePsy-250M-EU-sub, at the same size.

## Results

Leaderboard comparisons in this blog were prepared and internally reviewed against the Open ASR Leaderboard as of 2 December 2026, and do not reflect later models or leaderboard changes.
Every number below is measured with the Open ASR Leaderboard protocol and text normalizer.

### TranscribePsy2-0.6B against Parakeet-TDT-0.6B-v3

TranscribePsy2-0.6B is better on all 25 Open ASR Leaderboard test sets, with 19% fewer errors in English and 17% fewer in the multilingual track.

![tp2_vs_pk3_board](/images/posts/dad40ef65485.gif)

Figure 1. TranscribePsy2-0.6B against Parakeet-TDT-0.6B-v3 on all 25 Open ASR Leaderboard test sets. Lower is better.

On Common Voice 25.0, a multilingual benchmark of 24 languages, it makes 20% fewer errors on average, with the largest gains in Slovenian, Latvian, Bulgarian and Swedish.

![tp2_vs_pk3_cv25](/images/posts/0fe3b78d7ef5.gif)

Figure 2. Common Voice 25.0, 24 languages. Lower is better.

### TranscribePsy2-250M-EU-sub against the first generation

At the same size, TranscribePsy2-250M-EU-sub is better on all 25 test sets, with 27% fewer errors in English and 25% fewer in the multilingual track.

![tp2s_vs_eusub_board](/images/posts/996d898c068c.gif)

Figure 3. TranscribePsy2-250M-EU-sub against TranscribePsy-250M-EU-sub on all 25 Open ASR Leaderboard test sets. Lower is better.

### On the Pareto frontier

Against every open model on the Open ASR Leaderboard, TranscribePsy2 adds new points to the frontiers of accuracy vs speed and accuracy vs model size.

![board_pareto_ml](/images/posts/3a6f602c0b2b.gif)

![board_pareto_ml_size](/images/posts/7aa53b750c26.gif)

![board_pareto_en](/images/posts/b15cf49cbd8d.gif)

![board_pareto_en_size](/images/posts/63c8f54ad4b9.gif)

Figures 4–7. Average word error rate against speed (RTFx) and model size, English and multilingual tracks. Positions are projected from the official leaderboard data; the leaderboard submission is in progress.

## How we built it

TranscribePsy2-0.6B is fine-tuned fromNVIDIA Parakeet-TDT-0.6B-v3. We relabelled the training data withNVIDIA-Nemotron-3.5-Transcribe-30B-A4BandTheStageAI thewhisper-large-v3-turbo, keeping human transcriptions where available. Its optional clean mode builds on the clean-mode module of Fluid Speech Pro by FluidVoice, which we fine-tuned.

TranscribePsy2-250M-EU-sub starts from the first generation, TranscribePsy-250M-EU-sub, and is distilled from TranscribePsy2-0.6B on its eight languages, with the same relabelled training data.

Both models are trained onCommon Voice 25.0,Multilingual LibriSpeech,LibriSpeech(withLibriSpeech-PC),AMI,VCTK, theNational Speech Corpus,VoxPopuli,YODAS2,YODAS-Granary,Libri-Light,Europarl-ASR,FalARandPeople's Speech. A full technical report will follow this post.

## Run it anywhere

### On GPUs, in NeMo

Both models load with NeMo (nemo_toolkit[asr], tested with 2.7.2). Audio must be 16 kHz mono.

```python
import nemo.collections.asr as nemo_asr

model = nemo_asr.models.ASRModel.from_pretrained("qvac/TranscribePsy2-250M-EU-sub").eval()
print(model.transcribe(["audio_en.wav"])[0].text)

```

TranscribePsy2-0.6B holds both transcription modes in one checkpoint, so it loads through the
smalltranscribepsy2.pyscript in its repository; download the script first:

```bash
hf download qvac/TranscribePsy2-0.6B transcribepsy2.py --local-dir .

```

Clean mode is off by default, and we recommend leaving it off unless you want edited text without
repeated words and filler words:

```python
import transcribepsy2

model = transcribepsy2.load("qvac/TranscribePsy2-0.6B")                   
clean = transcribepsy2.load("qvac/TranscribePsy2-0.6B", clean_mode=True)  

```

### On GPUs, in TensorRT with fast-gpu-asr

Both models have the same architecture family as Parakeet-TDT-0.6B-v3 and can be exported tofast-gpu-asrfor much higher throughput on NVIDIA GPUs.

One NVIDIA H100, verbatim transcription on every test set. Speed depends on the GPU, the batch size and the software versions. The Pareto figures above show RTFx for the NVIDIA H200 used by the Open ASR Leaderboard; the numbers here are measured on an H100.

TensorRT engines only run on the GPU they were built on and with the same software versions. Both model repositories include a sample build, but we recommend exporting the NeMo checkpoint on your own GPU. The exporter leaves the clean-mode weights out, so the engine transcribes verbatim.

### On phones and laptops, as GGUF

[翻译失败，原文如下]

The GGUF builds run unchanged in theqvac-fabric-speech.cppengine on CPUs and GPUs. The 8-bit files match the NeMo checkpoints closely; for the 5-bit and 4-bit files, we keep the most sensitive parts of the model at higher precision.

Change in average word error rate (absolute) against the NeMo checkpoint, greedy decoding.

## Intended use and limitations

TranscribePsy2 is intended to support research and education in efficient multilingual speech recognition, such as transcription of meetings, media, dictation and voice interfaces on phones, laptops and GPUs.

- 25 or 8 European languages.Languages outside the list are not supported.
- Batch transcription, not streaming.The current release transcribes complete utterances.
- Clean mode edits the text.It is off by default; do not turn it on where you need an exact record.
- Not for certain uses.Do not use for safety-critical, medical, legal or other high-stakes systems without human oversight.

## License

The PyTorch (NeMo) checkpoints, a sample TensorRT build and GGUF builds from 16-bit to 4-bit which were created as described above, are licensed by Tether Data, S.A. de C.V. under the Apache 2.0 license for research and educational purposes.

## Acknowledgements

Built on NVIDIA's Parakeet-TDT-0.6B-v3 and the NeMo toolkit. Training labels from NVIDIA-Nemotron-3.5-Transcribe-30B-A4B and TheStageAI thewhisper-large-v3-turbo. Clean mode builds on Fluid Speech Pro by FluidVoice. GPU inference with fast-gpu-asr by SoundsGood AI. Evaluated with the Open ASR Leaderboard protocol and text normalizer.

## Citation

```bibtex
@misc{transcribepsy2_2026,
  title        = {{QVAC TranscribePsy2: More Accurate Multilingual Speech Recognition, from Phone to GPU}},
  author       = {{Tether Data, S.A. de C.V. dba Tether AI Research}},
  year         = {2026},
  howpublished = {\url{https://huggingface.co/blog/qvac/transcribepsy2}},
  note         = {Hugging Face blog}
}

```

Technical report: coming soon.

## References

- Parakeet-TDT-0.6B-v3. NVIDIA.https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3
- NVIDIA-Nemotron-3.5-Transcribe-30B-A4B. NVIDIA.https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Transcribe-30B-A4B
- thewhisper-large-v3-turbo. TheStage AI.https://huggingface.co/TheStageAI/thewhisper-large-v3-turbo
- Fluid Speech Pro. FluidVoice.https://huggingface.co/FluidVoice-Labs/fluid-speech-pro
- fast-gpu-asr. SoundsGood AI.https://github.com/SoundsGoodAI/fast-gpu-asr
- Open ASR Leaderboard. Hugging Face.https://huggingface.co/spaces/hf-audio/open_asr_leaderboard
- TranscribePsy (first generation).https://huggingface.co/blog/qvac/transcribepsy-250m
- TranscribePsy-250M. Liu, T. et al. TranscribePsy-250M: Pareto-Optimal Multilingual Speech Recognition for On-Device Use. arXiv, 2026.https://arxiv.org/abs/2612.01891
- CAFE. Liu, T. et al. Confining Feature Distillation to Language-Routed Adapters for Compact Multilingual Automatic Speech Recognition. arXiv, 2026.https://arxiv.org/abs/2610.19134

---

> 本文由AI自动翻译，原文链接：[QVAC TranscribePsy2: More Accurate Multilingual Speech Recognition, from Phone to GPU](https://huggingface.co/blog/qvac/transcribepsy2)
> 
> 翻译时间：2026-12-10 16:13
