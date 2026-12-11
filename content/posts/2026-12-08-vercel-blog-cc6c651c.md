---
title: Gemini Nano Banana 3 now available on AI Gateway - Vercel
title_original: Gemini Nano Banana 3 now available on AI Gateway - Vercel
date: '2026-12-08'
source: Vercel Blog
source_url: https://vercel.com/changelog/gemini-nano-banana-3-now-available-on-ai-gateway
author: ''
summary: '[翻译失败，原文如下]


  Gemini Nano Banana 3from Google is now available on AI Gateway. It generates images
  from text prompts and edits existing images from an i...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-11T17:27:22.990170'
---

[翻译失败，原文如下]

Gemini Nano Banana 3from Google is now available on AI Gateway. It generates images from text prompts and edits existing images from an instruction, with output up to 4K, and upscales existing images to 2K or 4K. UsegenerateTextorstreamTextinAI SDKto receive the generated image as a file.

Set the output size (1K,2K, or4K) and aspect ratio in aresponseFormatimage entry. For a transparent background, addbackground: 'transparent'to the same entry, and the model returns a PNG with an alpha channel. The model reasons about the prompt before it generates the image. SetthinkingLevelin thegoogleprovider options tominimal,medium, orhigh, the default. Lower levels return images sooner.

```
1import { writeFile } from 'node:fs/promises';2import { generateText } from 'ai';3
4const { files } = await generateText({5  model: 'google/gemini-nano-banana-3',6  prompt: 'A snowboarder mid-air above snowy peaks.',7  providerOptions: {8    google: {9      responseModalities: ['image'],10      responseFormat: [11        {12          type: 'image',13          imageSize: '4K',14          aspectRatio: '16:9',15          mimeType: 'image/png',16        },17      ],18    },19  },20});21
22const image = files.find(file => file.mediaType === 'image/png');23if (!image) throw new Error('No PNG image returned');24
25await writeFile('snowboarder.png', image.uint8Array);
```

To edit an image, send it in a message with the instruction:

```
1import { readFile, writeFile } from 'node:fs/promises';2import { generateText } from 'ai';3
4const { files } = await generateText({5  model: 'google/gemini-nano-banana-3',6  messages: [7    {8      role: 'user',9      content: [10        { type: 'image', image: await readFile('snowboarder.png') },11        { type: 'text', text: 'Change the sky to a sunset.' },12      ],13    },14  ],15  providerOptions: {16    google: {17      responseModalities: ['image'],18      responseFormat: [{ type: 'image', mimeType: 'image/png' }],19    },20  },21});22
23const image = files.find(file => file.mediaType === 'image/png');24if (!image) throw new Error('No PNG image returned');25
26await writeFile('sunset.png', image.uint8Array);
```

Try Gemini Nano Banana 3 in themodel playground, or see theimage generation guide.

AI Gateway provides a unified API for calling models, tracking usage and cost, and configuring retries, failover, and performance optimizations for higher-than-provider uptime. It includes built-incustom reporting,Zero Data Retention support,budgets for API keys,routing rules, and more.

AI Gateway reflects provider pricing with no markup and does not charge a platform fee on inference, including onBring Your Own Key(BYOK) requests.

You can viewall image modelsavailable on AI Gateway.

---

> 本文由AI自动翻译，原文链接：[Gemini Nano Banana 3 now available on AI Gateway - Vercel](https://vercel.com/changelog/gemini-nano-banana-3-now-available-on-ai-gateway)
> 
> 翻译时间：2026-12-11 17:27
