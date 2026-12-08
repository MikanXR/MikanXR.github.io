---
title: "Calibration"
sidebar_position: 9
draft: true
---

# Calibration

## Video frame processing

- `VideoFrameDistortionView`
- `CVVideoFrameProcessor`
- `GLVideoFrameProcessor`

## Pattern finding

- `VideoFramePatternFinder`
- `CalibrationPatternFinder`

## Lens calibration

- `MonoLensDistortionCalibrator`

## Camera to tracker alignment

- `ITrackerPoseCalibrator`
- `MonoLensTrackerPoseCalibrator`
- `MonoLensHandEyeCalibrator`
- `VRDevicePoseSampler`

## Marker alignment

- `ArucoMarkerPoseSampler`
- `CaptureMarkerAlignment`
- `FrameCoupledAlignment`
- `ARKitMarkerAutoAligner`

## Tracking delay

- `TrackerDelayCalibrator`

## Anchors, stencils, and point clouds

- `AnchorTriangulator`
- `StencilAligner`
- `ModelPointCloudAligner`
- `NaturalFeatureCloudBuilder`

## ML estimators

- `SceneLightingEstimator`
- `MarigoldInference`
- `MoGeInference`
- `DepthMeshGenerator`
- `Sam2Segmenter`

## Tests
