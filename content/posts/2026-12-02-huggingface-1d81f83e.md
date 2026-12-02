---
title: Voice Code Bench joins the Open ASR Leaderboard
title_original: Voice Code Bench joins the Open ASR Leaderboard
date: '2026-12-02'
source: Hugging Face Blog
source_url: https://huggingface.co/blog/voice-code-bench
author: ''
summary: '[翻译失败，原文如下]


  # Voice Code Bench joins the Open ASR Leaderboard


  What happens when a voice agent gets your email or member ID wrong?


  Word Error Rate (...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-02T23:41:04.552876'
---

[翻译失败，原文如下]

# Voice Code Bench joins the Open ASR Leaderboard

What happens when a voice agent gets your email or member ID wrong?

Word Error Rate (WER) measures transcript similarity, treating every word as equal. However, not every word is equal.  For critical entities like email addresses, commands, account identifiers, URLs, dates, file paths, dollar amounts, product codes, and measurements, downstream systems need the exact value to act on.

Besimple builtVoice Code Benchto measure these errors. It’s now part of the English short-form results on Hugging Face’sOpen ASR Leaderboard. The benchmark contains 300 human-recorded English workplace clips with 1,482 annotated values, including command-line flags, file paths, and phone numbers. The leaderboard reportsCritical Token Entity Matchalongside word error rate (WER), so you can see how often a transcript preserves the exact values a workflow depends on.

On Voice Code Bench,Whisper large-v3and NVIDIAParakeet TDT 0.6B v3both landed near 10% WER. Their Entity Match scores were87.31% and 78.81%, respectively. That’s an 8.5 percentage-point gap between two models with nearly the same word error rate on the same recordings.

To score an Entity Match, we use a pinned checkpoint of the open-weightQwen3.8-27Bas a judge. A value gets credit when it can be recovered from the transcript, whether it’s written as--dry-runor spelled out unambiguously. The model weights, dataset revision, and scoring code arepublic, so anyone can inspect the rubric, rerun the evaluation, or suggest improvements.

If your voice application acts on what people say, test the exact values it needs to get right. You can start by sorting the English short-form results byVoiceCodeBench Entity Match.

![English short-form results sorted by VoiceCodeBench Entity Match](/images/posts/1f022d4c18f5.png)

---

> 本文由AI自动翻译，原文链接：[Voice Code Bench joins the Open ASR Leaderboard](https://huggingface.co/blog/voice-code-bench)
> 
> 翻译时间：2026-12-02 23:41
