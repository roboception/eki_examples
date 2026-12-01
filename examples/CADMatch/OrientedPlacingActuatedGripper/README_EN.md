# CADMatchOrientedPlace - Oriented Placing with an Actuated Gripper

`CADMatchOrientedPlace` picks objects lying randomly in a bin and places them at **one fixed place pose, always in the same object orientation**, no matter which grasp was used or how the object was lying.

It also drives an **actuated gripper** (e.g. an electric parallel gripper): for each grasp, CADMatch returns how far the fingers must open before grasping and where they touch the object. The program opens to exactly that width, so the fingers fit between neighbouring objects in the bin.

> [!WARNING]
> **Do not execute this program as is.** Teach the poses and implement the gripper functions first, and test in T1.

## Requirements

- rc_cube / rc_visard with CADMatch and the **`rc_cadmatch-detect_object_extended`** service (newer firmware). Only this service returns the object (match) pose for every grasp; the plain `detect_object` does not.
- The EKI XML files for `detect_object_extended`, `start` and `stop` on the controller. For the actuated gripper, the `detect_object_extended` XML must contain the fields `stroke_per_finger_approach_mm` and `stroke_per_finger_grasp_mm`. Use the XML files that match your rc_cube firmware.
- A CADMatch template with grasps defined (e.g. with [TeachGrasps](../TeachGrasps/README_EN.md)). The more grasps the template has, the more often a reachable place pose is found.

## How it works

1. Detect objects with `detect_object_extended`. For each grasp the program reads the gripper pose and the object pose.
2. For each grasp, compute the object pose in the gripper (match-in-hand): `INV_POS(grasp) : match`.
3. From the desired object pose `F_PLACE_POSE`, compute the gripper pose for placing: `F_PLACE_POSE : INV_POS(match_in_hand)`.
4. Check with `INVERSE()` whether the robot can reach that gripper pose and the pre-place pose above it. The axis configuration of the grasp is used as reference, so the robot stays in the same configuration and does not flip.
5. The first grasp with a reachable place pose is picked and placed at `F_PLACE_POSE`.
6. If no grasp allows a reachable place pose, the object is picked with the first grasp the robot can reach and dropped at `OVER_BIN_POSE` (e.g. a rework bin). If the robot cannot reach any grasp, the program stops.
7. Repeat until no object is detected. Then `HandleDetectionFailure()` shows a message and halts; after you resume, the program ends.

Because the pose of the object in the gripper is known for every grasp, the object ends up on `F_PLACE_POSE` in the same orientation for any grasp.

## Actuated gripper

If the grasps in the CADMatch template have stroke values (gripper with variable opening), the result contains per grasp:

| Field | Meaning | Used as |
|---|---|---|
| `stroke_per_finger_approach_mm` | stroke of each finger before grasping | approach opening = 2 × value |
| `stroke_per_finger_grasp_mm` | stroke of each finger when it touches the object | expected grasp width = 2 × value |

Sequence per pick:

1. At the pre-grasp pose: `GripperOpen(approach opening)`.
2. At the grasp pose: `GripperClose(expected grasp width)`.
3. At the place pose: `GripperOpen(approach opening)`. The gripper opens only as far as needed, so the fingers do not hit objects next to the place pose.

If the result has no stroke values (e.g. a template for a gripper with a fixed stroke), `defaultOpening` is used for opening and the expected grasp width is `0`. Stroke values are only used if every grasp in the result has them.

The opening is the distance between the fingers in mm. If your gripper is commanded differently (stroke per finger, percent, analog value), convert it in `GripperOpen()` / `GripperClose()`.

## Setup

In the `.src` file:
- `Configure()`: service names, `TEMPLATE_ID`, and optionally `LOAD_CARRIER_ID`, `ROI_ID` and `GRIPPER_ID`; `defaultOpening`: opening in mm for grasps without stroke values.
- `GripperInit()`, `GripperOpen()` and `GripperClose()` for your gripper.

In the `.dat` file:
- `STARTPOSE`: a pose from which the camera sees the bin.
- `OVER_BIN_POSE`: where objects are dropped that cannot be placed in the fixed orientation.
- `F_PLACE_POSE`: the **object** pose at the place, in the robot base (not the gripper pose). It is the pose the matched object has when it lies where it should be placed. The easiest way to get it: put one object by hand where it should go, run a detection on it, and use the reported match pose.
- `fDatDefault`: your tool and base numbers.

## Notes

- `INVERSE()` only checks the kinematics (axis limits, singularities). It does not check collisions on the way or at the place pose.
- Offsets, set in `Configure()`: `MOT_PRE_GRASP_Z_OFFSET` (mm) moves the pre-grasp pose along the gripper Z axis; `MOT_PRE_PLACE_Z_OFFSET` (mm) is the height of the pre-place pose above the place pose in the base; `PRE_GRASP_OFFSET_Z` (m, sent to the rc_cube) is the pre-grasp offset used for the collision check. Keep `PRE_GRASP_OFFSET_Z` equal to `MOT_PRE_GRASP_Z_OFFSET` / 1000.
- The program does not check whether the gripper really holds the object. Add such a check (e.g. the finger position after `GripperClose()`) if your gripper provides one.
