---
sidebar_position: 2
title: Support
---

# MikanARStreamer Support

## Get help

- **Email**: [brendan@mikanxr.org](mailto:brendan@mikanxr.org)
- **Bug reports and feature requests**: the [MikanARStreamer issue tracker](https://github.com/MikanXR/MikanARStreamer/issues)

When you report a problem, include the iPhone model, the iOS version, the MikanXR version and what the app's status bar showed.

## What you need

- An iPhone that supports ARKit, running iOS 16 or later
- A Windows PC running the [MikanXR editor](https://github.com/MikanXR/MikanXR/releases)
- Both on the same local network

An iPhone with a LiDAR sensor also records depth with each take. The app streams and captures without one.

## Common problems

### The app does not find the editor

- Check that the phone and the PC are on the same network. A guest Wi-Fi network often blocks devices from seeing each other.
- Allow MikanARStreamer in Settings, Privacy & Security, Local Network on the phone.
- Turn on "Allow connections from other machines" in the MikanXR editor's settings.
- If discovery still fails, turn off automatic discovery in the app's settings and enter the PC's address by hand.

### The app connects but the editor shows no video

- Check that the editor has an ARKit video source on the same base port the app's settings show.
- Check that the Windows firewall allows MikanXR on private networks.

### An upload fails

- Uploads use the editor's HTTP port, which needs "Allow connections from other machines" turned on in the editor.

### The camera view is black

- Allow MikanARStreamer in Settings, Privacy & Security, Camera on the phone.

## Privacy

The app sends data only to the MikanXR editor on your own network. See the [privacy policy](./privacy.md).
