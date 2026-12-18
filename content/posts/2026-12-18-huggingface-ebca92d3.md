---
title: 'Arabic ASR with NVIDIA Nemotron 3.5 Transcribe: Why the Prompt Language Matters'
title_original: 'Arabic ASR with NVIDIA Nemotron 3.5 Transcribe: Why the Prompt Language
  Matters'
date: '2026-12-18'
source: Hugging Face Blog
source_url: https://huggingface.co/blog/nvidia/nemotron-transcribe-arabic-prompts
author: ''
summary: '[翻译失败，原文如下]


  # Arabic ASR with NVIDIA Nemotron 3.5 Transcribe: Why the Prompt Language Matters


  If the prompt already says “Use Arabic script only,” d...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-18T07:36:47.780926'
---

[翻译失败，原文如下]

# Arabic ASR with NVIDIA Nemotron 3.5 Transcribe: Why the Prompt Language Matters

If the prompt already says “Use Arabic script only,” does it matter whether it’s written in English or Arabic?

For Arabic transcription, it’s worth testing both. On the 6,189-clip SADA test set, NVIDIA Nemotron 3.5 Transcribe’s word error rate (WER) was19.9% lowerwith the Arabic instruction. Follow-up experiments showed that both instruction language and wording contributed to the improvement.

On one Arabic recording, the English prompt produced text in Tamil script. The Arabic prompt produced a transcript that matched the reference after normalization.

A separate comparison across all six Open Universal Arabic ASR Leaderboard test sets also showed lower error rates with the Arabic instruction, although the English and Arabic runs used different hardware.

## Why does instruction language matter for Arabic ASR?

Nemotron 3.5 Transcribeis an instruction-following speech model. As described in thetechnical report, the model combines a speech encoder that turns audio into embeddings and a language model that generates the transcript from those embeddings and the user's text instruction. The instruction can ask for verbatim text, a cleaned written form, translation, speaker labels, or other output styles. It is therefore part of the transcription configuration.

Arabic makes that relationship easy to observe. Speech varies across Modern Standard Arabic (MSA) and regional dialects, while a reference transcript also reflects choices about spelling, disfluencies, numbers, and code-switching. A wrong writing system is visible immediately, but subtler differences require a fixed scorer. TheOpen Universal Arabic ASR Leaderboardprovides six test sets drawn from SADA, Common Voice 18.0, MASC clean and noisy, MGB-2, and Casablanca. The manifests used in this evaluation contain 46,757 clips, roughly 60 hours of audio.

## How much does an Arabic instruction help on the same audio?

The matched comparison evaluated all 6,189 clips in the SADA test set under two instructions. The audio, model weights, decoding settings, and scorer stayed fixed; only the instruction changed. Full inference and scoring details appear in Measurement and reproducibility notes.

English instruction

Audio transcription. Language: as spoken. Wording: verbatim, including fillers and repetitions. Formatting: punctuation and capitalization. Output: transcript only. Use Arabic script only.

Arabic instruction

فرّغ هذا التسجيل الصوتي كما نُطق حرفياً، باللهجة العربية المنطوقة (فصحى أو عامية)، بالحروف العربية. لا تترجم ولا تصحح الكلام. أخرج النص فقط.

The Arabic instruction asks for a verbatim transcript in the spoken Arabic variety, using Arabic letters, without translation or correction. The paired results were:

The WER improvement was 11.28 percentage points.

In the initial comparison, predominantly non-Arabic outputs fell from 2,317 to 422 clips. For this count, a nonempty output with letters is predominantly non-Arabic when fewer than half its letters use Arabic script. Pairing each clip’s two predictions shows where the WER gain came from (Figure 1).

![Of the 11.28-point WER decrease, 9.24 points came from clips that switched to Arabic script, 1.82 from clips with Arabic script under both prompts, and 0.22 from other transitions.](/images/posts/a46951f20445.png)

Figure 1. Contributions to the 11.28-point WER decrease. On 1,900 clips, the English prompt produced predominantly non-Arabic text and the Arabic prompt produced Arabic script; those clips contributed 9.24 points. The 3,835 clips with Arabic-script output under both prompts contributed 1.82 points. The remaining 454 clips contributed about 0.22 points net. Clips that switched to Arabic script account for most of the gain; accuracy also improved overall across clips with Arabic-script output under both prompts.

The opening clip is one of those transitions. The saved predictions are:

Reference:هذا معناه انك انسان ضعيف وخواف

English-prompt output:அதன் எனக் தான் தவிர் குவாஸ்.

Arabic-prompt output:هذا معناه إنك إنسان ضعيف وخواف.

The English instruction explicitly requested Arabic script, yet its outputs on some clips used Tamil, Devanagari, Latin, Cyrillic, or other writing systems. The two instructions also differ in wording, so this comparison alone cannot separate the effect of instruction language from the effect of content.

## Is it the instruction language or the wording?

To distinguish those factors, the next test translated the English instruction into Arabic and the Arabic instruction into English. This created a two-by-two comparison on the same SADA clips: each row keeps the requested content approximately fixed, while the columns change the instruction language. The translations preserve the intended instructions as closely as possible, although no translation preserves every nuance.

With the original English instruction content, switching the prompt language to Arabic lowered WER by 10.47 points. With the other instruction content, switching from English to Arabic lowered WER by 5.90 points. The 4.57-point difference between these effects (95% source-recording resampling interval: 3.38 to 5.62 points) is an interaction: the effect of prompt language depended on the wording.

Wording also mattered within a language. In English, the second instruction's content lowered WER by 5.38 points. In Arabic, the content difference was 0.81 points. No single number describes a universal benefit from Arabic instructions; the result applies to these prompts and this test set.

## Where do prompt effects appear in the model?

The model architecture helps locate the effect. The audio passes through a Parallel Expert Encoder: an ASR branch processes the acoustic features while a frozen diarization branch supplies speaker activity. A projection maps the combined frames into the language model's embedding space. Those projected frames replace an audio placeholder in the user turn. The Nemotron 3.5 Lightning language model then reads the text instruction and audio embeddings in one sequence and predicts the transcript token by token.

![The encoder produced identical audio embeddings for eight clips under both prompts. In a separate test, the first script-bearing token was Arabic on 62% of clips with the English prompt and 93% with the Arabic prompt.](/images/posts/6d5efc68646f.png)

Figure 2. Simplified experimental view of the model architecture described in the technical report. In eight inspected clips, the encoder output and audio embeddings entering the language model were identical under both prompts. The bars show the script class of the first chosen token carrying script information in a separate 6,189-clip probe; preceding script-neutral tokens were skipped, and tokenizer bytes were used to classify partial UTF-8 prefixes.

For those eight clips, the encoder output was bitwise identical under the English and Arabic prompts, as were the embeddings inserted at the audio positions of the language model input. The prompts also changed the surrounding text and may have shifted the audio embeddings' token positions. Once the language model processed each sequence, its hidden states at the audio positions differed. This locates the observed divergence after audio encoding for those clips; it does not isolate a particular instruction feature or internal circuit.

[翻译失败，原文如下]

A separate probe examined the first chosen token carrying script information, skipping earlier script-neutral tokens and using tokenizer bytes to classify partial UTF-8 prefixes. With the English prompt, that token was classified as Arabic on 3,825 SADA clips and Tamil on 590. With the Arabic prompt, Arabic was first on 5,767 clips and Tamil on 178. These counts closely track the scripts of the completed transcripts. On clips where the English prompt yielded a predominantly non-Arabic transcript, Arabic candidates often did not appear among the returned top 20 tokens; Arabic candidates within those lists accounted for a mean 3% of probability mass. The probe shows that the script difference was often visible at the first script-bearing generation step. The returned top 20 do not measure probability assigned to Arabic tokens outside that list.

Together, these observations suggest that the instruction influences how the language model renders the encoded audio, with differences visible from the first script-bearing token. They do not establish how the model internally represents the spoken language.

## Does naming Arabic in an English prompt help?

Would explicitly naming Arabic in English produce a similar gain? Two English alternatives were tested on all 6,189 SADA clips while model and inference settings stayed unchanged. One was simply “Transcribe this Arabic audio.” The other kept the original prompt but replaced “Language: as spoken” with “Language: Arabic.”

The short English request lowered WER by 2.31 points relative to the original English instruction; the Arabic instruction lowered it by a further 8.97 points. Changing only the language field to “Arabic” did not improve WER.

## What else affects script choice?

Additional probes tested how language identification, decoding constraints, and message placement affected script choice.

### Language identification showed a similar Tamil association

Under an English request to name the spoken language, the model answered “Tamil” for 714 SADA clips. That included 428 of the 585 clips that the original English transcription prompt rendered in Tamil script. The identification prompt was also in English, so the result could share the same prompt sensitivity. It shows the Tamil association recurring across tasks; it does not independently prove that the audio was recognized as Tamil.

### Testing an Arabic-only decoding constraint

A decoding constraint blocked tokens containing non-Arabic letters while still allowing digits, punctuation, and whitespace. Applied to the original English prompt, this increased WER from 56.55% to 75.85%. On 1,267 clips, the output had no letters at all; many responses used allowed symbols or ran to the length limit. In this experiment, restricting the available script did not improve transcription accuracy.

### Message placement and dialect hints changed less

Moving the Arabic instruction from the user message to the system message reduced Tamil-script outputs from 172 to 32, while WER rose from 45.27% to 47.93%. Other wrong-script responses rose, as did generation-limit hits from 21 to 57. Specifying a Saudi dialect for every SADA clip increased WER by 0.23 points; using each clip's annotated dialect lowered it by 0.04 points. Using each Casablanca clip's country label as a dialect hint lowered that set's WER by 0.60 points. These controls did not reproduce the larger gain from the Arabic user instruction.

## Does the gain hold across six Arabic test sets?

The matched experiment measured the effect of changing the instruction on one dataset under a shared inference setup. The Arabic instruction was then run across all six test sets. For comparison, earlier English-prompt predictions were rescored with the same pinned scorer. This six-set comparison uses different inference runs and hardware for English and Arabic, so it is broader evidence of a pattern rather than a second fully matched prompt experiment.

Both metrics decreased on every set. The mean WER fell by 5.12 points and CER by 5.77 points. The mean is an unweighted average of the six corpus-level scores, not one score pooled over all clips. The 56.41% English SADA result here comes from the earlier run; the 56.55% result above comes from the matched rerun.

The Open Universal Arabic ASR Leaderboard has listed Nemotron 3.5 Transcribe since November 25, 2026. As of December 9, 2026, itspublic entryreports 37.55% mean WER and 20.80% mean CER. The 30.89% WER and 13.32% CER reported in this post come from our separate Arabic-instruction evaluation. Nemotron 3.5 Transcribe is a general-purpose multilingual transcription model, and models built specifically for Arabic report lower averages on that leaderboard. If prompt testing leaves an accuracy gap on your target dialect or domain, consider fine-tuning. The resources at the end of this post include a Saudi-dialect fine-tuning walkthrough.

## Benchmark coverage and regional performance

The six test sets cover different types of Arabic speech, from read sentences in Common Voice 18 and YouTube recordings in MASC to broadcast speech in MGB-2, Saudi television programs in SADA, and TV series in Casablanca.

SADA provides speaker-dialect labels, while Casablanca covers eight country groups across North Africa, Egypt, the Levant, and the Arabian Peninsula.

Aggregate scores can mask differences in transcription accuracy across regional speech varieties. For example, with the Arabic instruction, WER on Casablanca was 63.32% overall and 43.97% on the 825 clips labeled Egypt.

### SADA: results by speaker-dialect label

### Casablanca: results by country label

As in the six-set comparison, Casablanca uses the earlier English run and a separate Arabic run on different hardware.

Differences between groups can reflect speech content and recording conditions as well as dialect. WER can exceed 100% when insertions push the error count above the reference word count.

These results come with limits. The evaluation uses six published benchmark test sets, and SADA, the set used for the matched comparison, is weighted toward Najdi, Khaliji, and Hijazi speech. Casablanca had the highest WER of the six test sets with the Arabic instruction, at 63.32%. The instructions tested are a small sample of the instructions developers could write.

## How the scores are computed

We score all conditions with the leaderboard’sunmodifiedeval.pyat commit070341f8. Before comparison, the scorer applies the same normalization to references and predictions: removing specified punctuation and Arabic diacritics, normalizing selected hamza and alef forms, converting Eastern Arabic digits to Western digits, and joining a standalone و to the following word. For example, إلى and الى become equivalent. Latin letters remain in the comparison, including code-switched text. Within each test set, WER divides the total word errors across all clips by the total number of reference words.

## Measurement and reproducibility notes

The matched comparison ran on one NVIDIA DGX Station GB300 withBF16 checkpoint revision9d8cd6b7, vLLM 0.32.0, theNeMo Speech plugin at commit2ed70ab, 16 kHz audio, temperature 0, and reasoning disabled. Both instructions appeared in the user message before the audio. Requests alternated in blocks; all 6,189 clips completed under both instructions without failed or missing requests.

Scores use the unmodified leaderboard scorer at commit070341f8, which normalizes reference and prediction text before computing corpus-level WER and CER. For every condition, decoded outputs passed through the model card’s generation-loop guardrail before scoring. The guardrail collapses long exact repeated sequences.

Resampling source recordings while keeping both prompts’ predictions paired gave a 95% bootstrap interval of9.94–12.65 percentage pointsfor the WER improvement. This estimates uncertainty from the recording sample; it does not measure variation from rerunning inference.

[翻译失败，原文如下]

## What the experiments establish

Across the prompt experiments, translating the original instruction into Arabic captured most of the prompt gain (10.47 of the 11.28 WER points on SADA); simply naming Arabic in English did not. For the eight inspected clips, the audio encoder supplied identical representations under both instructions, while the language model's hidden states differed. In a separate test, we saw the prompt’s effect as early as the first script-bearing token. The difference appears inside the language model, but these tests do not fully explain why.

The gain from Arabic instructions was unexpected because training used English instruction prompts, apart from context-biasing keywords.

The broader six-set comparison showed the same direction of improvement on each set, although its runs and hardware differed. For instruction-following speech models, the instruction belongs in the evaluation protocol alongside the decoder and scorer. For the Arabic speech evaluated here, testing target-language instructions alongside English revealed substantial accuracy gains without changing the model weights. The size of that benefit should be measured for the prompts and speech used in each deployment.

In practice, when using Nemotron 3.5 Transcribe for Arabic audio, start with the Arabic instruction above and keep it in the user message, before the audio. Do not rely on naming Arabic inside an English instruction or on blocking non-Arabic tokens at decoding time; neither recovered the gain in these tests. Then score your English and Arabic instructions on a representative sample of your own audio with a fixed scorer, such as the leaderboard'seval.py, before choosing one.

## Get started

Nemotron 3.5 Transcribe is available as an open-weight model on Hugging Face. To test an Arabic instruction on your own audio, and to go further on a specific dialect, start with these resources:

- Download the weights from theNVIDIA Nemotron 3.5 Transcribe model card, which also documents the generation-loop guardrail used in these experiments.
- Read theNemotron 3.5 Transcribe technical reportfor architecture and evaluation details.
- See the model's other instruction modes, including translation and speaker-attributed transcription, in theNVIDIA Nemotron 3.5 Transcribe and Granary v2 launch blog.
- Score your own runs with the leaderboard'seval.pyand compare models on theOpen Universal Arabic ASR Leaderboard.
- Adapt a model to Saudi dialects withFine-Tuning NVIDIA Nemotron for Saudi Arabic Dialects, a NeMo workflow for Nemotron 3.5 ASR that uses SADA.
- Apply the same approach to other dialects and domains withHow to Fine-Tune Nemotron 3.5 ASR for Your Language, Domain, or Accent.

---

> 本文由AI自动翻译，原文链接：[Arabic ASR with NVIDIA Nemotron 3.5 Transcribe: Why the Prompt Language Matters](https://huggingface.co/blog/nvidia/nemotron-transcribe-arabic-prompts)
> 
> 翻译时间：2026-12-18 07:36
