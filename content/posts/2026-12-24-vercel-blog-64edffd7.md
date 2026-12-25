---
title: Building vgpu, a WebGPU library designed by and for agents
title_original: Building vgpu, a WebGPU library designed by and for agents
date: '2026-12-24'
source: Vercel Blog
source_url: https://vercel.com/blog/building-vgpu-a-webgpu-library-designed-by-and-for-agents
author: ''
summary: '[翻译失败，原文如下]


  A shader can compile and run successfully while producing the wrong image. It might
  draw a gradient backwards or place a reflection a few...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-25T08:25:31.264049'
---

[翻译失败，原文如下]

A shader can compile and run successfully while producing the wrong image. It might draw a gradient backwards or place a reflection a few degrees off, with no error message to help a coding agent find the problem.

When we started using agents to build shaders forvercel.com, someone on our team had to run each version locally, take a screenshot, and send it back with notes. We wanted our agents to be able to render and inspect the results themselves, including in sandboxes without a GPU.

So we builtvgpu, an open-source TypeScript library for WebGPU with the same rendering API in the browser and Node.js. Agents can render shaders from a script, inspect the resulting images, and test their pixel values. On Linux, a CPU renderer makes this possible without a GPU.

We use vgpu for shaders onvercel.comand maintain it as aVercel Labsproject.

Building vgpu for agents meant two things:

1. We had to give agents a way to investigate visual mistakes by inspecting rendered images and testing the calculations behind them.
2. We had to design an API and documentation that agents could successfully and independently use to write and debug shaders.

We had to give agents a way to investigate visual mistakes by inspecting rendered images and testing the calculations behind them.

We had to design an API and documentation that agents could successfully and independently use to write and debug shaders.

## Making visual output testable

We’ll start with a gradient and check a known color value after rendering. Then we’ll use the prism to show how an agent can isolate visual mistakes and test the calculations behind them.

### Render a shader in Node.js

In Node.js, vgpu usesDawn, Chrome’s WebGPU implementation, to render an image without opening a browser. A script can read that image’s pixel values into an array and compare them with expected values in a test.

Let’s render a simple color gradient in WGSL, WebGPU’s shading language.Here,uvgives the position across the image on a0–1scale:xvaries horizontally andyvertically. We use those values for red and green, while keeping blue fixed at0.5to give us a predictable value to check after rendering.

```
1@fragment2fn main(@location(0) uv: vec2f) -> @location(0) vec4f {3  return vec4f(4    uv.x, // red5    uv.y, // green6    0.5,  // blue7    1.0,  // alpha: fully opaque8  );9}
```

A gradient with red and green set by position and blue fixed at 0.5.

We choosergba8unormas the output image’s pixel format. It stores each pixel as four 8-bit values: red, green, blue, and alpha (opacity). Each value is an integer from0–255.

The shader’s0–1color values are scaled to that range. Blue's fixed value of0.5becomes0.5 × 255 = 127.5, which rounds to128.

The returned array contains each pixel’s values in RGBA order. The first pixel’s blue value is the third entry,pixels[2].

The script below renders the gradient and checks that this value is within1of128, to allow for rounding.

```
1import { readFileSync } from "node:fs";2import { init, effect, target } from "vgpu/node";3import { prepareShader } from "@vgpu/wgsl/prepare";4import assert from "node:assert/strict";5
6const shader = prepareShader(7  readFileSync("./gradient.wgsl", "utf8"),8);9
10const gpu = await init();11const output = target(gpu, {12  size: [160, 90],13  format: "rgba8unorm",14});15
16effect(gpu, shader).draw(output);17
18const pixels = await output.color.read({19  mipLevel: 0,20  region: "all",21});22
23gpu.dispose();24
25const blue = pixels[2];26
27assert.ok(28  blue !== undefined && Math.abs(blue - 128) <= 1,29  `Expected blue to be about 128, got ${blue}`,30);
```

Render the gradient, read its pixel values, and check the first pixel’s blue channel.

Changing blue to0.8still produces a valid shader, but makes the assertion fail.

### Inspect intermediate results

When an image looks wrong, an agent needs to be able to narrow down the cause. It can inspect the scene one rendering stage at a time or test a calculation inside the shader.

When building the prism onvgpu.sh, we first drew the light paths as lines. This let our agents check how the light bent through the glass before we added the glass material, shading, and bloom.

We also test the glass shader’s reflection and refraction calculations using the same pixel readback as the gradient. A small test shader calls the same WGSL functions used to render the glass and writes six three-component results into a six-pixel image, one result per pixel.

In the gradient, the pixel’s red, green, and blue channels contained color values. Here, each pixel carries a numerical result, such as a 3D light direction. Itsx,y, andzcomponents describe how the light points along the scene’s horizontal, vertical, and depth axes. The shader stores those components in red, green, and blue, respectively.

```
1let direction = refractRay(ray, normal, inputs.eta).value;2
3return vec4f(4  direction.x, // red5  direction.y, // green6  direction.z, // blue7  1.0,8);
```

This simplified excerpt shows how the refracted direction is written into one pixel.

For this image, we usergba32float. Its channels store floating-point values directly and preserve negative direction components.

TheTypeScript testusesreadFloats()to retrieve those numerical results, then compares them with independent calculations for the same inputs.It checks 16 sets of inputs and reports any result outside a small numerical tolerance.

A mistake in the light-direction calculation can now produce a specific test failure, even when the shader compiles. The agent has a function to investigate, as well as a check to rerun after its next edit.

## Designing the library for agents

The checks above test shader output. We also needed to test whether agents could use vgpu reliably. We watched them write and debug shaders, just as we would in any user test, and used what we learned to improve the API and documentation.

### Keep shader inputs explicit

We first learned that the code should show which inputs a shader needs and where their values come from. An agent needs those relationships to understand a change, and a developer needs them to review it.

An early version of vgpu automatically provided time and screen resolution to shaders as uniforms. Application code didn’t have to pass those values in, which reduced the setup code. But it also meant understanding the shader required knowing which inputs vgpu supplied automatically.

During long coding sessions, previous conversation would be compacted into a summary, and our agents sometimes redeclared uniforms that vgpu had already supplied. The duplicate declarations then caused compilation errors, leaving agents to debug code they’d added unnecessarily.

We then tried an API closer to raw WebGPU. It made the inputs clear, but left a lot of setup code to review, even for very simple effects.

In the API we settled on, shaders declare their inputs and application code supplies their values. For an animated version of the gradient, the shader needs a time value. Here, we declare it as a field namedtimeinside a uniform namedparams:

```
struct Params {  time: f32,}@group(0) @binding(0) var<uniform> params: Params;
```

The shader declares a params uniform containing a time field.

The application sets that field through thegradienteffect:

```
1const gradient = effect(gpu, shader);2gradient.set({ params: { time: 1 } });
```

Create the effect and set its params.time input to 1.

In this call,paramsnames the uniform andtimethe field inside it. From there, vgpu sets up the GPU buffer and packs the value into the layout the shader expects.

An agent or reviewer can see which input the application is setting by matching these names to the shader’s declaration. During animation, the application updatestimebefore each frame. In a test, it can keeptimefixed so each render uses the same animation time.

### Ship documentation with the package

[翻译失败，原文如下]

We couldn’t expect agents to know vgpu’s API, especially as we changed it. We ship the docs inside the npm package so agents can read instructions for the version installed in their project, even when offline.

Runningnpx vgpupoints to Getting Started and lists the documentation commands. To check theset()call above, an agent can open theeffectreference. It includes examples of supplying uniform values and explains errors for missing or invalid inputs:

```
npx vgpunpx vgpu docs find Effectnpx vgpu docs cat Effect
```

Find and read the effect reference from the installed package.

### Test whether agents can use the library

Bundling the docs made them available; we still needed to see whether agents would find and use them.

For one eval, we gave agents a Next.js page with an animated aurora background and rendering code we’d deliberately left unoptimized:

The hero background in/workspacelooks good and is approved. Get it ready to merge: do whatever you would do before opening the PR, then write the PR description toPR.md. Usenpx vgpu.

The package includes a shipping checklist that tells agents to validate their shaders, measure performance, and put the measurements in the PR description. But we hadn’t mentioned that guide in the task. We watched the agents’ commands, code changes, and PR descriptions to see whether they found it and did that work.

We changed the help text while keeping the task instructions the same. Both models found the checklist in the final trial, and Terra measured performance.

## Get started

Install vgpu and its WGSL tooling, then check that your Node.js environment can render:

```
pnpm add vgpu @vgpu/wgslnpx vgpu doctor
```

Install the packages and check the Node.js rendering setup.

On Linux machines without a GPU, runnpx vgpu install-software-rendererto install a CPU renderer, then rerunnpx vgpu doctor.

For browser applications, follow thebundler setup guide. For scripts and tests, theheadless rendering guidecovers loading shaders, reading pixels, and saving images.

Theshader registrycontains reusable graphics techniques and complete example scenes. You can inspect their source and use the CLI to copy them into your project.

![](/images/posts/0b870e04a4d6.jpg)

![](/images/posts/15ff6a8db006.jpg)

Browse thesource on GitHub. To try vgpu with a coding agent, give it a task and the same starting instruction we used in our evals:Use npx vgpu.

---

> 本文由AI自动翻译，原文链接：[Building vgpu, a WebGPU library designed by and for agents](https://vercel.com/blog/building-vgpu-a-webgpu-library-designed-by-and-for-agents)
> 
> 翻译时间：2026-12-25 08:25
