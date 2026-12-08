---
title: "MikanCoreApp"
sidebar_position: 4
draft: true
---

# MikanCoreApp

## Role and dependencies

## Logging and threads

- `Logger`
- `WorkerThread`
- `ThreadUtils`
- `MikanProfiler.h`

## Crash and startup handling

- `CrashHandler`
- `FatalStartupError`
- `DiscreteGpuPreference`

## Plugin module system

- `IMikanModule`
- `MikanModuleManager`

## Device interfaces

- `IVideoDevice`
- `IUsbVideoDevice`
- `INetworkVideoDevice`
- `IARKitVideoDevice`
- `IVRDevice`

## Module interfaces

- `IUsbVideoDeviceModule`
- `INetworkVideoDeviceModule`
- `IARKitVideoDeviceModule`
- `IVRDeviceModule`
- `IRemoteClientHost`
- `IRtpVideoSender`

## Time and sample history

- `SteadyClock`
- `TimedSampleHistory`
- `VRDeviceMath`
