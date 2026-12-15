---
title: Python 3.15 is now available on Vercel
title_original: Python 3.15 is now available on Vercel
date: '2026-12-15'
source: Vercel Blog
source_url: https://vercel.com/changelog/python-3-15-is-now-available-on-vercel
author: ''
summary: '[翻译失败，原文如下]


  Python 3.15is now available for builds and Vercel Functions.


  This releaseincludes:


  - Lazy imports:Mark an import aslazyand Python won’t...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-15T21:05:03.471065'
---

[翻译失败，原文如下]

Python 3.15is now available for builds and Vercel Functions.

This releaseincludes:

- Lazy imports:Mark an import aslazyand Python won’t load the module until your code first uses it.
- Async tasks:Once you have the result you need, you can cancel the remaining tasks in a group withasyncio.TaskGroup.cancel().
- Base64:Encoding and decoding are both faster in Python’s standard library.

Lazy imports:Mark an import aslazyand Python won’t load the module until your code first uses it.

Async tasks:Once you have the result you need, you can cancel the remaining tasks in a group withasyncio.TaskGroup.cancel().

Base64:Encoding and decoding are both faster in Python’s standard library.

### Copy link to headingUsing Python 3.15

Your project continues to use the Python version that you’ve already configured, or Python 3.12 by default. To switch to 3.15, setrequires-pythoninpyproject.tomland redeploy:

```
1[project]2requires-python = "==3.15.*"
```

Python 3.15 is also available as amanaged image for Vercel Sandbox.

Learn more aboutsetting your project’s Python version.

## Contributors

James Clarke,Shohei Maeda

---

> 本文由AI自动翻译，原文链接：[Python 3.15 is now available on Vercel](https://vercel.com/changelog/python-3-15-is-now-available-on-vercel)
> 
> 翻译时间：2026-12-15 21:05
