# Changelog

This file records changes to the model files and repository tooling. Published releases are identified by immutable version tags.

## v3.0.0

- Both T1 MJCF entry points now expose the torso under the URDF name `astribot_torso_base`. It replaces `physical_torso_base`. The chassis IMU site, front lidar and rear camera now attach to this torso frame. At the default pose their positions move up 56.2 mm relative to v2.1.2.
- `astribot_arm_left_tool_link` and `astribot_arm_right_tool_link` now identify the URDF tool frames. Code that used those bodies for gripper mount poses should select `astribot_gripper_left_mount` and `astribot_gripper_right_mount`. Each wrist camera also exposes a zero mount-roll value in MJCF custom numeric data.
- All four T1 wheel joint origins in the chassis and whole-body URDFs and the whole-body SDF move from −15 mm to +20 mm along torso Z, matching the MJCF wheels. See [the upgrade instructions](MIGRATION.md#upgrading-t1-frame-lookups-from-v212-to-v300).

## v2.1.2

- Correct the left and right wrist RGB-D camera mounts in both T1 MJCF entry points. The vertical field of view changes from 60 degrees to approximately 57.8333 degrees, and the matching reference sites move with the cameras.
- Attach the T1 chassis IMU site, front lidar assembly and rear depth camera assembly directly to `chassis_base`. They no longer inherit the 56.2 mm vertical offset of `physical_torso_base`.
- Model entry paths and sensor names are unchanged. S1 models, URDF/SDF files and mesh payloads are unchanged from v2.1.1. See [MIGRATION.md](MIGRATION.md) if you applied custom calibration or used the previous transforms.

## v2.1.1

This version distributes standalone S1/T1 model assets under Apache-2.0. Its scope does not include an integrated host release or a tested combination of other repositories.

### Added

- Separate S1 and T1 model directories with dynamic and kinematic MJCF entry points.
- An asset manifest with file sizes, SHA-256 digests and Git LFS object IDs where applicable.
- English and Chinese usage guides, migration notes and an asset validation tool.

### Changed

- Align the T1 MJCF chassis frame with the model root and add the `physical_torso_base` body at a 56.2 mm local offset.
- Update T1 wheel local positions and add the `torso_tool` site in the dynamic and kinematic MJCF fragments.
- Replace unavailable generation instructions in URDF and SDF comments without changing the model structure or parameters.

### Fixed

- Remove an unresolved material-library reference and its material assignment from the optional `opened_gripper.obj` mesh. Vertex, normal, face and grouping data are unchanged; loaders use their default material appearance. The supported model entry points do not reference this optional mesh.

### Compatibility

- The directory layout and model composition differ from the earlier S1 release. Review [MIGRATION.md](MIGRATION.md), pin the model version and validate it with the consuming application before upgrading.
