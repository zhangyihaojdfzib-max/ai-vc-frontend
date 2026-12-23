---
title: Deepgram now available on AI Gateway - Vercel
title_original: Deepgram now available on AI Gateway - Vercel
date: '2026-12-21'
source: Vercel Blog
source_url: https://vercel.com/changelog/deepgram-now-available-on-ai-gateway
author: ''
summary: '[翻译失败，原文如下]


  Deepgramis now available on AI Gateway, adding six audio models across four capabilities:
  recorded speech-to-text, real-time streaming tr...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-23T08:08:47.989760'
---

[翻译失败，原文如下]

Deepgramis now available on AI Gateway, adding six audio models across four capabilities: recorded speech-to-text, real-time streaming transcription with built-in turn detection, batch text-to-speech, and streaming conversational speech.

Building voice agents and audio workflows typically means wiring up separate providers, credentials, and billing dashboards for transcription, turn detection, LLM reasoning, and speech synthesis. With Deepgram on AI Gateway, the full listen, think, and speak loop runs through one API key and one observability view:

- Listen and detect turns:deepgram/flux-general-enanddeepgram/flux-general-multistream live audio and detect when a caller finishes speaking without a separate voice activity detector, whiledeepgram/nova-3anddeepgram/nova-3-medicalhandle general and clinical transcription.
- Think with any model:Route transcripts to any language model in the AI Gateway catalog under the same key and billing account.
- Speak as tokens arrive:Pipe LLM output directly intodeepgram/flux-ttsso your agent starts speaking before the full reply finishes, or usedeepgram/aura-2as a lower-cost option for pre-generated audio.

Listen and detect turns:deepgram/flux-general-enanddeepgram/flux-general-multistream live audio and detect when a caller finishes speaking without a separate voice activity detector, whiledeepgram/nova-3anddeepgram/nova-3-medicalhandle general and clinical transcription.

Think with any model:Route transcripts to any language model in the AI Gateway catalog under the same key and billing account.

Speak as tokens arrive:Pipe LLM output directly intodeepgram/flux-ttsso your agent starts speaking before the full reply finishes, or usedeepgram/aura-2as a lower-cost option for pre-generated audio.

Every request runs at Deepgram's rates with zero markup, appears in the same usage and spend views as your language models, and automatically opts out of Deepgram's Model Improvement Program on Vercel's provider keys at no extra cost.

Model

Best for

deepgram/nova-3

STT, recorded & live

Calls and meetings in 50+ languages

deepgram/nova-3-medical

STT, recorded

Clinical notes and medical dictation

deepgram/flux-general-en

STT, live only

English voice agents with turn detection

deepgram/flux-general-multi

Multilingual voice agents with turn detection (10 languages)

deepgram/aura-2

TTS, single request

Lower-cost option for pre-generated audio like notifications and phone menus (7 languages)

deepgram/flux-tts

TTS, single request & live

Conversational replies streamed as tokens arrive

## Streaming speech

PipestreamTextdirectly intodeepgram/flux-ttswithexperimental_streamSpeechsoaudio starts playingwhile the language model is still generating. Voice, language, speed, and Flux TTS's expressivity control (beta,-2to2) work across both single-request and streaming calls:

```
1import { experimental_streamSpeech as streamSpeech, streamText } from 'ai';2
3const reply = streamText({4  model: 'openai/gpt-6-luna',5  prompt: 'Greet a caller who wants to check an order.',6});7
8const speech = streamSpeech({9  model: 'deepgram/flux-tts',10  text: reply.textStream,11  voice: 'haley',12});13
14for await (const chunk of speech.audioStream) {15  16}
```

## Text-to-speech

Usedeepgram/aura-2withgenerateSpeechas a lower-cost option for pre-generated speech like notifications and phone menus. Passvoiceandlanguage(defaulten), which together must name aDeepgram voice for that language:

```
1import { generateSpeech } from 'ai';2import { writeFile } from 'node:fs/promises';3
4const result = await generateSpeech({5  model: 'deepgram/aura-2',6  text: 'Your order has shipped and arrives on Thursday.',7  voice: 'thalia',8  language: 'en',9});10
11await writeFile('speech.mp3', result.audio.uint8Array);
```

## Streaming transcription

UsestreamTranscriptionwithdeepgram/flux-general-en,deepgram/flux-general-multi, ordeepgram/nova-3totranscribe live PCM, µ-law, or A-law audio. Flux STT emits each completed turn as atranscript-finalpart and supports earlyEagerEndOfTurnandTurnResumedevents ontranscript-partialparts wheneagerEotThresholdis set:

```
1import { streamTranscription } from 'ai';2
3const result = streamTranscription({4  model: 'deepgram/flux-general-en',5  audio: microphone, 6  inputAudioFormat: { type: 'audio/pcm', rate: 16000 },7  providerOptions: { deepgram: { streaming: { eagerEotThreshold: 0.5 } } },8});9
10for await (const part of result.fullStream) {11  if (part.type === 'transcript-final') console.log(part.text);12}
```

## Recorded speech-to-text

Transcribe recorded calls and meetings withtranscribeusingdeepgram/nova-3ordeepgram/nova-3-medical. PassDeepgram optionssuch assmartFormat,diarize,keyterm,redact,detectEntities, orlanguage: 'multi'underproviderOptions.deepgram:

```
1import { transcribe } from 'ai';2import { readFile } from 'node:fs/promises';3
4const result = await transcribe({5  model: 'deepgram/nova-3',6  audio: await readFile('call.mp3'),7  providerOptions: {8    deepgram: { smartFormat: true, diarize: true },9  },10});11
12console.log(result.text);
```

## Get started

Try any Deepgram model in the AI Gatewaymodel playgrounddirectly from your browser, then call it in code with the same API key you use for your language models.

For full voice lists, option rates, multichannel streaming, and BYOK details, see thetext-to-speech docs,speech-to-text docs, andAI SDK Deepgram provider docs.

---

> 本文由AI自动翻译，原文链接：[Deepgram now available on AI Gateway - Vercel](https://vercel.com/changelog/deepgram-now-available-on-ai-gateway)
> 
> 翻译时间：2026-12-23 08:08
