---
title: Fish Audio S3 Pro and Transcribe 2 Pro now available on AI Gateway for free
  - Vercel
title_original: Fish Audio S3 Pro and Transcribe 2 Pro now available on AI Gateway
  for free - Vercel
date: '2026-12-02'
source: Vercel Blog
source_url: https://vercel.com/changelog/fish-audio-s3-pro-and-transcribe-2-pro-now-available-on-ai-gateway-for-free
author: ''
summary: '[翻译失败，原文如下]


  Fish Audio''s S3 Protext-to-speech model andTranscribe 2 Prospeech-to-text model
  are now available on AI Gateway.


  Both models are free th...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-02T23:41:17.825957'
---

[翻译失败，原文如下]

Fish Audio's S3 Protext-to-speech model andTranscribe 2 Prospeech-to-text model are now available on AI Gateway.

Both models are free through December 31.

S3 Pro is Fish Audio's text-to-speech model for voice agents, with lower latency and more natural, accurate speech than its S2 models. It works with the same Fish Audio voices as earlier models. Text is measured in UTF-8 bytes, so characters outside ASCII, such as Japanese or accented letters, count as more than one character.

- fish-audio/s3-pro-freeis the same S3 Pro model on Fish Audio's free endpoint. It is slower and has no latency or uptime guarantees, so use it for batch work rather than realtime voice.
- Transcribe 2 Pro transcribes recordings with better accuracy and speaker diarization. The transcript marks each speaker with a token such as<|speaker:0|>, and the timestamped segments go down to individual words.

fish-audio/s3-pro-freeis the same S3 Pro model on Fish Audio's free endpoint. It is slower and has no latency or uptime guarantees, so use it for batch work rather than realtime voice.

Transcribe 2 Pro transcribes recordings with better accuracy and speaker diarization. The transcript marks each speaker with a token such as<|speaker:0|>, and the timestamped segments go down to individual words.

## Copy link to headingText-to-speech

Generate spoken audio from text withgenerateSpeechand write the result:

```
1import { generateSpeech } from 'ai';2import { writeFile } from 'node:fs/promises';3
4const result = await generateSpeech({5  model: 'fish-audio/s3-pro',6  text: 'How are you doing today?',7});8await writeFile('speech.mp3', result.audio.uint8Array);
```

## Copy link to headingSpeech-to-text

Transcribe recordings into text withtranscribe. The audio can be a buffer, a base64 string, or a URL:

```
1import { transcribe } from 'ai';2import { readFile } from 'node:fs/promises';3
4const result = await transcribe({5  model: 'fish-audio/transcribe-2-pro',6  audio: await readFile('speech.mp3'),7});8console.log(result.text);9console.log(result.segments);
```

## Copy link to headingPlayground

You can also try S3 Pro and Transcribe 2 Pro without writing any code. Open themodels page, click into a model, and send text or audio to hear or read the result in your browser.

For a full overview of audio models, see thespeech quickstart. For more detail on the provider, see theFish Audio AI SDK docs. You can viewall Fish Audio modelsavailable on AI Gateway.

---

> 本文由AI自动翻译，原文链接：[Fish Audio S3 Pro and Transcribe 2 Pro now available on AI Gateway for free - Vercel](https://vercel.com/changelog/fish-audio-s3-pro-and-transcribe-2-pro-now-available-on-ai-gateway-for-free)
> 
> 翻译时间：2026-12-02 23:41
