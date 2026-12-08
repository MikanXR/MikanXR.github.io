---
sidebar_position: 1
title: Show a picture from another PC
---

# Show a picture from another PC

A collaborator on another PC can send a picture with transparency into your MikanXR project. They run MikanTap, which reads a Spout2 sender on their machine and sends it to your editor as video. In the editor the picture is a Remote Spout Texture Source, used like any other texture source.

## What each side needs

- **You:** MikanXR 2026.12.08 or newer on Windows, from the [MikanXR releases page](https://github.com/MikanXR/MikanXR/releases).
- **Your collaborator:** MikanTap 0.2.0 or newer on Windows, the `MikanTap_<version>_Win64.zip` on the [MikanTap releases page](https://github.com/MikanXR/MikanTap/releases). They extract it into a folder of its own. Nothing needs installing.
- **Both:** an internet connection. The two machines meet through a relay and then send the picture directly to each other where the networks allow it.

MikanTap is not code signed, so Windows warns about it the first time it is run.

## In the editor: invite

1. Open your project.
2. In the Outliner, press the **Add Remote Spout Texture Source** button on the **Sources** group.
3. Select the source. Its panel shows **Maximum Bitrate (kbps)** and an **Invite** button.
4. Press **Invite**. The **State** row reads **Waiting for client**, and the **Code** row shows a lobby code.
5. Send the code to your collaborator. The button beside the code copies it.

## On the other PC: connect

1. Start the application whose picture is to be sent, with its Spout2 output on.
2. Run `MikanTap.exe`.
3. In the **Connection** panel, type the code into **Lobby code** and a name into **Your name**.
4. Pick the sender in **Spout sender**. **Refresh** reads the list again.
5. Press **Connect**. The **Status** panel reads **Waiting to be accepted** until the editor answers.

The **Picture** panel shows what is being sent. Dragging its tab out of the window makes it a window of its own.

To try the link before a real sender is ready, run `spoutpattern.exe` from the same folder. It publishes a sender named `MikanTapPattern` that carries a test picture.

## In the editor: accept

1. The editor asks whether to accept the client, naming it and the lobby code. Press **Accept**. The source's panel has the same **Accept** and **Reject** buttons.
2. The **State** row reads **Connected**, and the panel shows the path, the bitrate, the round trip, the picture's size and the frame counts.
3. Use the source in a compositor graph: a **Color Source** node that names it supplies its color and alpha.

**Close** in the source's panel ends the invitation.

## The next session: the same code

The code is the source's own. The relay holds it for the source, so the next invitation the source opens has the code the last one had, and the **Code** row marks it **(kept)**. Your collaborator is sent the code once.

To open the invitation without pressing **Invite**, turn on **Keep Invitation Open** in the source's panel. The setting is saved with the project. The editor then opens the invitation when the project loads, and again after a collaborator leaves. You still press **Accept** each time.

MikanTap remembers the last lobby code, so your collaborator presses **Connect**. If your editor is not running yet, or its invitation is not open, their **Status** panel reads **Waiting for the editor** and MikanTap keeps trying until it is.

**Close** also turns **Keep Invitation Open** off, since the invitation would otherwise open again at once.

## Limits

- The picture has color and alpha. It carries no depth and no shadow.
- Both ends are Windows only.
- An invitation serves one collaborator at a time.
- The relay holds a code for 30 days after the editor last left it. After that the source gets a new code, which has to be sent again.
- What proves the code is the source's is saved in the project file. Anyone who has the project file can open that code, so share the project only with people who may.
- A collaborator who drops mid-session presses **Connect** again. MikanTap does not rejoin on its own.
- With an editor older than 2026.12.08 the code is new each session. A MikanTap older than 0.2.0 still connects, but it does not remember the code and does not wait for the editor.
- **Path** reads **Relayed** when the two networks allow no direct path. The picture then goes through a relay server and arrives later.
- A **Link too slow** mark means the link cannot carry the picture even at the lowest rate MikanTap sends at.
