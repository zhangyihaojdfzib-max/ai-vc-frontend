---
title: Seedance 2.6 Flash now available on AI Gateway - Vercel
title_original: Seedance 2.6 Flash now available on AI Gateway - Vercel
date: '2026-12-22'
source: Vercel Blog
source_url: https://vercel.com/changelog/seedance-2-6-flash-now-available-on-ai-gateway
author: ''
summary: '[翻译失败，原文如下]


  Seedance 2.6 Flashfrom ByteDance is now available onAI Gateway. It is the lower-cost
  edition of Seedance 2.6 and generates video with nat...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-24T08:07:22.073193'
---

[翻译失败，原文如下]

Seedance 2.6 Flashfrom ByteDance is now available onAI Gateway. It is the lower-cost edition of Seedance 2.6 and generates video with native audio from text, a first frame, or image, video, and audio references. It can also edit or extend an existing clip.

Compared with Seedance 2.5 Flash, it adds 1080p output and follows multi-step prompts more closely. Motion stays steadier in fast action, faces, clothing, and props stay consistent across shots, and edits and extensions of existing clips are more reliable.

Clips run from 4 to 30 seconds at 24 frames per second, in 480p, 720p, or 1080p. A request takes up to 10 reference images, 5 videos, and 5 audio clips. 4K is not available on this model.

Usebytedance/seedance-2.6-flashas the model name. Generate a video with audio from a text prompt:

```
1import { experimental_generateVideo as generateVideo } from 'ai';2
3const { videos } = await generateVideo({4  model: 'bytedance/seedance-2.6-flash',5  prompt: 'A paper boat drifts down a rainy street, then the camera rises to the rooftops.',6  aspectRatio: '16:9',7  duration: 5,8});
```

Pass reference images and videos withinputReferences, and refer to them in the prompt by position:

```
1import { experimental_generateVideo as generateVideo } from 'ai';2
3const { videos } = await generateVideo({4  model: 'bytedance/seedance-2.6-flash',5  prompt: 'The cat from [Image 1] watches the bunny from [Video 1].',6  aspectRatio: '16:9',7  duration: 5,8  inputReferences: [9    {10      data: 'https://raw.githubusercontent.com/vercel/ai/refs/heads/main/examples/ai-functions/data/comic-cat.png',11      mediaType: 'image/png',12    },13    {14      data: 'https://test-videos.co.uk/vids/bigbuckbunny/mp4/h264/720/Big_Buck_Bunny_720_10s_1MB.mp4',15      mediaType: 'video/mp4',16    },17  ],18});
```

Try Seedance 2.6 Flash in themodel playground.

AI Gateway provides a unified API for calling models, tracking usage and cost, and configuring retries, failover, and performance optimizations for higher-than-provider uptime. It includes built-incustom reporting,Zero Data Retention support,budgets for API keys,routing rules, and more.

AI Gateway reflects provider pricing with no markup and does not charge a platform fee on inference, including onBring Your Own Key(BYOK) requests.

You can viewall video modelsavailable on AI Gateway.

---

> 本文由AI自动翻译，原文链接：[Seedance 2.6 Flash now available on AI Gateway - Vercel](https://vercel.com/changelog/seedance-2-6-flash-now-available-on-ai-gateway)
> 
> 翻译时间：2026-12-24 08:07
