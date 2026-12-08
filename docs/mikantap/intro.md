---
sidebar_position: 1
slug: /
title: Introduction
---

# MikanTap

MikanTap is a Windows application that sends a picture with transparency from one machine to a MikanXR editor on another, as a video stream over a peer connection. It reads a Spout2 sender on the sending machine, and the editor shows it as a Remote Spout Texture Source.

## Getting MikanTap

A release is `MikanTap_<version>_Win64.zip` on the [MikanTap releases page](https://github.com/MikanXR/MikanTap/releases). Extract it into a folder of its own and run `MikanTap.exe`. Nothing needs installing. It is not code signed, so Windows warns about it the first time it is run.

It pairs with MikanXR 2026.12.07 or newer. [Show a picture from another PC](/docs/mikanxr/how-to/remote-spout-source) walks through both ends.

The source and the build instructions are in the [MikanTap repository](https://github.com/MikanXR/MikanTap).
