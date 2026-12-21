---
title: Gemini Live 1 and Gemini Live Duplex 1 now available on AI Gateway - Vercel
title_original: Gemini Live 1 and Gemini Live Duplex 1 now available on AI Gateway
  - Vercel
date: '2026-12-16'
source: Vercel Blog
source_url: https://vercel.com/changelog/gemini-live-1-and-gemini-live-duplex-1-now-available-on-ai-gateway
author: ''
summary: '[翻译失败，原文如下]


  Gemini Live 1andGemini Live Duplex 1from Google are now available on AI Gateway.
  Both are real-time audio and video conversation models w...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-21T08:13:00.383786'
---

[翻译失败，原文如下]

Gemini Live 1andGemini Live Duplex 1from Google are now available on AI Gateway. Both are real-time audio and video conversation models with more than 2,000 expressive voices, live camera and screen understanding, automatic implicit context caching, Google Search grounding, and SynthID audio watermarks.

Gemini Live 1 (google/gemini-live-1)is built for production voice agents across 70+ languages, with stronger multilingual task completion, consistent speech over long sessions, and smooth narration while running multi-step tool calls.

Gemini Live Duplex 1 (google/gemini-live-duplex-1)is Google's first full-duplex model for English, streaming audio, live video, and speech in parallel. Users can think out loud or acknowledge mid-sentence without cutting it off, while it gives active-listening cues, interjects to catch mistakes or react to live video as it speaks, and yields when redirected.

Model

Model ID

How it converses

Best for

Gemini Live 1

google/gemini-live-1

Turn-based, with optional thinking

Production voice agents across 70+ languages

Gemini Live Duplex 1

google/gemini-live-duplex-1

Full-duplex: sees, listens, and speaks at once

Real-time audio-visual collaboration in English

## Getting started

Mint a short-lived token on your server, so your AI Gateway API key never reaches the browser:

```
12import { gateway } from 'ai';3
4export async function POST() {5  const token = await gateway.experimental_realtime.getToken({6    model: 'google/gemini-live-1',7  });8  return Response.json(token);9}
```

Then start a voice session from the browser:

```
1'use client';2
3import { gateway } from 'ai';4import { experimental_useRealtime as useRealtime } from '@ai-sdk/react';5
6const model = gateway.experimental_realtime('google/gemini-live-1');7
8export function Voice() {9  const realtime = useRealtime({10    model,11    api: { token: '/api/realtime-token' },12    sessionConfig: {13      instructions: 'You are a helpful voice assistant.',14      outputAudioTranscription: {},15    },16  });17
18  async function start() {19    const mic = await navigator.mediaDevices.getUserMedia({ audio: true });20    await realtime.connect();21    realtime.startAudioCapture(mic);22  }23
24  return <button onClick={start}>{realtime.status}</button>;25}
```

outputAudioTranscriptionadds a text transcript of each spoken reply torealtime.messages. Both models apply implicit context caching automatically with no setup when later turns repeat a long prefix such as system instructions.

## Thinking levels

Both models answer with the lowest latency when thinking is off (the default). For multi-step requests and tool calls, set a thinking level oflow,medium, orhighinsessionConfigso the model reasons and executes tools in the background without pausing the conversation:

```
1providerOptions: { google: { thinkingConfig: { thinkingLevel: 'medium' } } },
```

## Duplex 1 session settings

Gemini Live Duplex 1 takes 16 kHz audio, so set the input format insessionConfig:

```
1inputAudioFormat: { type: 'audio/pcm', rate: 16000 },2outputAudioTranscription: {},
```

AI Gateway streams silence to Google whenever the microphone pauses, so you don't need a keepalive loop. Duplex 1 takes audio and video only (not text messages) and bills per second of session time, at a higher rate for seconds with video, plus tokens for background thinking. Because it listens continuously, let users know when a session is open.

## Send video

Both models take video as JPEG frames sent about once per second, and Gemini Live 1 also accepts PNG. The event is not in the AI SDK types yet, so cast it:

```
1import type { Experimental_RealtimeClientEvent } from 'ai';2
3realtime.sendEvent({4  type: 'input-video-append',5  frame: jpegBase64,6  mediaType: 'image/jpeg',7} as unknown as Experimental_RealtimeClientEvent);
```

TryGemini Live 1andGemini Live Duplex 1in the model playground.

AI Gateway provides a unified API for calling models, tracking usage and cost, and configuring retries, failover, and performance optimizations for higher-than-provider uptime. It includes built-incustom reporting,Zero Data Retention support,budgets for API keys,routing rules, and more.

AI Gateway reflects provider pricing with no markup and does not charge a platform fee on inference, including onBring Your Own Key(BYOK) requests.

You can viewall modelsavailable on AI Gateway.

---

> 本文由AI自动翻译，原文链接：[Gemini Live 1 and Gemini Live Duplex 1 now available on AI Gateway - Vercel](https://vercel.com/changelog/gemini-live-1-and-gemini-live-duplex-1-now-available-on-ai-gateway)
> 
> 翻译时间：2026-12-21 08:13
