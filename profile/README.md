# stainSTORM

Automated cyclic immunostaining and imaging. A robot arm carries slides between an Opentrons OT-2,
which stains them, and an openUC2 FRAME microscope, which scans them. [Arkitekt](https://arkitekt.live)
connects the devices, and one workflow runs the cycle.

```mermaid
flowchart LR
  bay["Slide bay"] -->|arm| ot2["OT-2: stain"]
  ot2 -->|arm| frame["FRAME: tile scan"]
  frame --> ana["Segment and measure"]
  ana -->|below target: stain again| ot2
  ana -->|done| back["Back to the bay"]
```

## Start here

| Repo | What it is | Runs on |
| --- | --- | --- |
| [helsinki_fake_lab](https://github.com/stainSTORM/helsinki_fake_lab) | **The workflow** (`process_slides`) and a simulation of every device | any computer |
| [fairinogale](https://github.com/stainSTORM/fairinogale) | Fairino arm, Arkitekt app `arkirino`: stations, teaching, vision | robot Pi |
| [OT2windy_service](https://github.com/stainSTORM/OT2windy_service) | Opentrons OT-2, Arkitekt app `ot2`: the staining protocols | robot Pi |
| [os-rpi](https://github.com/stainSTORM/os-rpi) | SD card image for the robot Pi: arm, OT-2 and webcam services | Raspberry Pi |
| [dockerwebcam](https://github.com/stainSTORM/dockerwebcam) | USB camera; also the gripper camera for vision | robot Pi |
| [ImSwitch](https://github.com/openUC2/ImSwitch) (openUC2) | FRAME microscope control and its Arkitekt app | FRAME |

Also here: [OT2windy](https://github.com/stainSTORM/OT2windy), where the staining protocols are
developed, and [stainstorm_orchestrator_jena](https://github.com/stainSTORM/stainstorm_orchestrator_jena),
the Jena run; both are moving into the repos above. Archived repos are earlier versions.
