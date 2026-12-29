---
title: "AI Disclosure"
sidebar_position: 0
---

# AI Usage Disclosure

In the interest of full transparency I felt it was important to disclose where and how AI is and is not used in this project. 

I do this for a few reasons:

1. Users should be able to make an informed choice up front if they want to engage with a project that uses AI
1. If you can't look at AI generated code for legal reasons, you should know which files are safe to look at
1. When looking at code you should know what areas are in need of human review
1. If you want to build a similar project with AI it's useful to know how to efficiently use it and what it cost to use it

## AI Usage History
This project was started back on Aug 23, 2022, which was well before AI code generation was seriously viable. Around mid-May in 2025 I started experimenting with Claude Code for small batches of refactoring, but was initially skeptical of the code it generated, as it often required a second human edited pass. That changed with the introduction of the Claude 5 models. Starting in July of 2026 substantial feature development work using AI began. While the core of MikanXR is human designed and written, at this point around 75% of this project has been created by AI tools.

## AI Usage Cost
I also wanted to try and keep track of the cost involved in my AI usage. Originally I was trying to track power and water usage as GitHub project badges, but this is difficult to pin an exact number to due to lack of official metrics. So instead, a ledger tracks token/model usage and GitHub stats badges show the totals. There is a generated report that makes some estimates for power and water usage along with the methods used to do the modeling.  

See [TOKEN_STATS.md](https://github.com/MikanXR/MikanXR/blob/main/TOKEN_STATS.md) for details.

## AI Disclosure Caveats
Since the AI disclosure markup started on 2026-12-28 rather than since the beginning of the project there are some caveats worth mentioning:

1. A file without a header means AI usage is undisclosed. It may or may not have AI use.
1. An `ai-assisted` label says nothing about how much changed. 
1. The labels were assigned in bulk from git history on 2026-12-28 plus human audited. I made my best attempt to make these headers reliable, but there might be mislabels.

## Optional ML-Models Used in MikanXR
MikanXR can optionally leverage some open source machine learning models for depth, lighting and image segmentation tools. These models run locally inside the editor through [ONNX Runtime](https://onnxruntime.ai/). Since the ML models are evaluated locally, no image data leaves the machine. The GPU provider is [DirectML](https://learn.microsoft.com/en-us/windows/win32/direct3d12/dml-redirect) on Windows, [CUDA](https://developer.nvidia.com/cuda) on Linux, and [CoreML](https://developer.apple.com/documentation/coreml) on macOS, with a CPU fallback everywhere. None of them ship with the build, and none run unless you use the feature, which will then prompt the model download.

### MoGe-2 Depth
* Microsoft's [MoGe-2](https://github.com/microsoft/moge) ViT-L model.
* Takes in a video frame and emits metric depth and surface normals
* Used for the depth proxy mesh generation which is used as a stand-in for the depth data of the video frame.

### Marigold lighting
* ETH Zurich's [Marigold](https://github.com/prs-eth/marigold) prs-eth/marigold-iid-lighting-v1-1 diffusion model.
* Takes in a video frame and emits albedo, diffuse shading and a lighting residual.
* Used by the scene lighting estimator. The shading is fit to spherical harmonics, which drives the skydome lighting in client apps. It uses MoGe-2 for the normals.

### SAM 2.1 segmentation
* Meta's [Segment Anything 2.1](https://github.com/facebookresearch/sam2) small model.
* Takes in a pre-recorded image frame and emits object masks.
* Used for the occlusion matte generation. It corrects the silhouette edges of the LiDAR occlusion mesh generated from ARKit so that a composited character is better masked behind real objects.

## Allowed AI Uses
Generally speaking, using AI for code is allowed and using it for content is not allowed. The intent being that I am fine with coders opting in to AI usage, but I want to support content creators.

### Code, Shaders, and Markdown
Usage of AI coding assistants is allowed in source and related files, with Claude Code being the preferred AI tool. The `CLAUDE.md` provides a working agreement with the AI agent along with the `docs/reference/` subfolder that provides code summaries for the agents to reference so that it doesn't have to re-scan the `src/` folder to understand what is in the project.

All code related files adopt the [ai-disclosure](https://github.com/ggfevans/ai-disclosure) header convention, with some specific exceptions:

* Third-party and vendored code
* Generated bindings 
* Shaders the Material compiler writes
* `.claude/` folder
* JSON and other formats with no comment syntax

The `SPDX-AI-Disclosure` field can be one of:

* `none` - Human authored, AI hasn't touched this file (whitespace modification is ok)
* `ai-assisted` - Human and AI edited file
* `ai-generated` - AI-generated with human prompting and review

So for example:

```code
// SPDX-AI-Disclosure: ai-assisted
// SPDX-AI-Provider: Anthropic
```

The SPDX-AI-Disclosure in the spec can also be `autonomous` meaning "AI-generated without meaningful human oversight" but I don't allow this case. All changes come through a human PR review process.

As part of a PR submission we check for the presence of the AI usage header using `python tools/ai_disclosure.py --check`. You can manually run this command to see if you are missing the header anywhere.

Finally when submitting a commit that has been touched by AI please end the commit message with one of the following footers so that it's easier to keep track of changes that used AI.

For fully AI generated changes:
```code
🤖 Generated with [Claude Code](https://claude.com/claude-code)
```

For AI assisted changes:
```code
🤖 Assisted by [Claude Code](https://claude.com/claude-code)
```

### Placeholder Translations
In order to validate glyph rendering, the app's non-English UI text can have placeholder machine translated text, but these should be replaced with human translations. The goal for MikanXR is to have 100% human generated translations. To support this, MikanXR uses [Weblate](https://weblate.org/) for translation management. Localized strings can be edited in the browser at [hosted.weblate.org/projects/mikanxr](https://hosted.weblate.org/projects/mikanxr/). See [TRANSLATING.md](https://github.com/MikanXR/MikanXR/blob/main/docs/TRANSLATING.md) for details.

## Disallowed/Restricted AI Uses
Generally speaking any content added to MikanXR should be human authored.

### Art (Icons, Logos, Splash Screens, Textures, Fonts, etc)
Adding any images, icons, splash screens, models, or fonts should be human authored and should include an entry in an adjacent `credits.txt` giving attribution. If there is concern from an artist about having content checked in to a public GitHub repo due to risk of AI Training, there is a private repo the content can be checked in to that the build scripts pull from when generating the build. Add a note to the PR for this content and a reviewer who has access to the private repro can help with that.

### Website Documentation
Generally speaking, any documentation on the https://mikanxr.org website should ultimately be human written in their final form. It's ok to use AI to generate an outline for a page, but a human should fill in the final details. I want people reading the documentation to have confidence they are not reading AI slop. 

### Human Translations
As mentioned in the translation section, it's ok to have AI generated placeholder translations, since we have tracking for what is temporary and what is not. But once a translation has been marked as translated in Weblate, AI generated text should not edit it. If we need to replace a string with AI generated temp text due to the source string changing, it should be marked as needing translation again.  
