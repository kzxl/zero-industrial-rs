# `zero-motion`

Robotics kinematics and 7-phase jerk-limited S-curve trajectory generator (`#![no_std]` capable).

## Capabilities

- **`kinematics`**: 6-Axis (`Articulated6Dof`, `DhParam`), SCARA (`ScaraRobot`), and Cartesian FK/IK solvers
- **`scurve`**: 7-phase jerk-limited `SCurvePlanner` and continuous `SCurveTrajectory` sampling
- **`types`**: `Point3D`, `Pose`, `Vector3D` geometric primitives

## Usage

```toml
[dependencies]
zero-motion = { git = "https://github.com/kzxl/zero-industrial-rs.git", tag = "v0.1.0" }
```
