# GNSS-Denied-OffHighway-Localization
Purpose of LiDAR in Off-Highway ADAS & Localization
🎯 Objectives

Accuracy – Precise distance estimation to surrounding objects and terrain

Precision – Consistent, repeatable measurements across consecutive scans

Confidence – High reliability through dense spatial sampling and redundancy

LiDAR performs hundreds of thousands of distance measurements per second, generating a dense 3D point cloud of the environment. This makes it a highly reliable active remote sensing system, independent of ambient light and GNSS availability.

How LiDAR Measures Distance
🔦 Working Principle

The LiDAR sensor emits laser pulses toward the environment

Pulses interact with objects (ground, trees, buildings, vehicles)

The reflected signals return to the sensor

The time-of-flight (ToF) is measured for each pulse

Distance Calculation Formula
Distance
=
Speed of Light
×
Time of Flight
2
Distance=
2
Speed of Light×Time of Flight
	​


Division by 2 accounts for the outgoing and return path

This calculation is performed for each reflected object

Results are aggregated into a 3D point cloud

Why LiDAR is Critical in GNSS-Challenged Environments

Works independently of GNSS satellites

Unaffected by buildings, trees, tunnels, or canopy

Enables:

LiDAR Odometry & Mapping (LOAM)

Obstacle detection & free-space estimation

Localization drift correction when GNSS degrades

Provides high-integrity localization input for sensor fusion pipelines

