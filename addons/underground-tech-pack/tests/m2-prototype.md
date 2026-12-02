# Milestone 2 pipe prototype

Status on 27 November 2026 is **In Progress**. The straight pipe and elbow are ready for device verification as development build 0.1.2. The remaining six families and the final M2 PR depend on verifying the prototype in Minecraft. [Issue #5](https://github.com/steelwater/steelwater-minecraft/issues/5) · [Roadmap](https://docs.google.com/document/d/1CPZ1EgoX2-QF5DlEAsDjBctHagWDV2a0npEUHUG3n9c/edit)

The prototype retains the 1.21.80 format/minimum, the six pack UUIDs and all M1 definitions and textures. It uses block placement traits and quarter-turn transformations, centered 6×6 pipe ends, 16×16 textures and one bounding box per piece. Build 0.1.2 identifies the interim test packages ahead of the planned v0.2 grouping. [Microsoft block traits](https://learn.microsoft.com/en-us/minecraft/creator/documents/intro-block-traits) · [Microsoft block transformations](https://learn.microsoft.com/en-us/minecraft/creator/reference/content/blockreference/examples/blockcomponents/minecraftblock_transformation)

## Reproduction and observed checks

From the repository root:

```sh
python3 tools/utp.py render
python3 tools/utp.py validate
python3 -m unittest discover -s tests -v
python3 tools/utp.py build
python3 -m compileall -q tools tests
git diff --check
(cd dist && shasum -a 256 -c SHA256SUMS)
```

| Package in `dist/` | SHA-256 |
| --- | --- |
| `underground-tech-pack-0.1.2.mcaddon` | `59aa5a521dd63d495461c266e2fa733f05f8aebed01f08e6f7b88b5358184804` |
| `underground-tech-pack-0.1.2-dev.mcaddon` | `e62cce723ae7f0aca5babb5ce04d0d90095a9e480b33da970ef8a1604f63aa5b` |

Local validation checks references, manifest versions, registered placement traits, rectangular bounds and Creative labels. Tests check stable M0/M1 behavior, centered model faces and deterministic packaging with the lab included only in the development build. CI for the final milestone and Minecraft testing are pending.

## Device checklist

No Android device was attached, so the Minecraft version, device model, screenshots and in-game outcomes are pending. Use a fresh dedicated world and report exact Minecraft and Android versions, device, graphics mode, package checksum and content-log warnings. Use a backed-up copy for existing-world upgrade tests. Preserve the original world and its matching packs.

| Check | Expected | Status |
| --- | --- | --- |
| Import | All three packs appear and activate with experiments off | NOT TESTED |
| Discovery and rotation | Both names and icons appear in Construction. Place, break and replace the straight on all axes and the elbow on side, top and underside faces | NOT TESTED |
| Joins | Run the [prototype lab](../../../worlds/underground-tech-pack-lab/README.md#milestone-2-prototype-station). Check seams and clipping on both runs. Build the runs manually and capture screenshots | NOT TESTED |
| Selection and collision | Outlines and collision follow the rotated bounds. Check the elbow's inside corner for usability | NOT TESTED |
| Lighting and persistence | Inspect in bright and dim light, then save and reopen. Confirm both orientations and M1 content persist | NOT TESTED |
| Launcher | Check success once, cancel and retry. Time the copy/load. If copying exceeds three seconds, rotate and force-stop/reopen during copying in separate attempts | NOT TESTED |

The [M1 device checklist](m1-validation.md) remains pending. If geometry or orientation fails in Bedrock, isolate the failing state before implementing the tee, cap, valve, conduit, utility box and drain.

## 0.1.3 placement retest

The [owner’s 0.1.2 report](https://github.com/steelwater/steelwater-minecraft/pull/6#issuecomment-7336728814) passed import, inventory, rendering, basic placement and the lab command. It also confirmed a tested straight-to-elbow join after temporarily removing the wall. Convenient placement alongside the intact wall failed. The 0.1.3 iteration retains the original straight pipe and adds a supported variant. Both updated blocks use native placement states to select pre-oriented geometry and matching bounds. The validator reads the selected models and checks actual boundary cross sections for all 24 face-and-heading pairs per block.

Build with the reproduction commands above. The current files in `dist/` are:

| Package | SHA-256 |
| --- | --- |
| `underground-tech-pack-0.1.3.mcaddon` | `9563f8ddc9249fdbc199b2effcf8116f1d4b91948200d0bcee4c91b01767925c` |
| `underground-tech-pack-0.1.3-dev.mcaddon` | `2f28dccbeb82b2ee8af6f205074dcefb8b1210dc2f4a4ce0cc4af9d5c36162fd` |

1. Import the dev package in a new dedicated Creative world, activate all three packs with experiments off and find all 11 UTP entries. Teleport with `/tp @s 88 90 5` and run `/function utp/m2`. Press **Enter** to submit each command on the tested Android setup.
2. Make a wall running east–west on the south side of your work area. On its north face, place an elbow facing north, a supported straight facing east, and an elbow facing south in adjacent cells from west to east. Use an angle or tap placement to target the wall while keeping the intended heading. The middle pipe should join both elbows with the filler wall intact.
3. On the same wall, face into the wall to place a vertical supported run. On a floor and under a ceiling, place supported pipes facing east and north to check both axes. The bracket plate should sit flush to the clicked surface and the ends should remain centered.
4. Use the lab grid to compare each one of the four horizontal and eight vertical bends with your manual placement. Check outlines, collision, bright/dim visibility and save/reopen. Single-box bounds deliberately include the empty inside elbow corner and space beside the bracket stem at the retained baseline. Record whether those approximations interfere with building.
5. Record Android and Minecraft versions, package checksum and screenshots. The new build’s device results are **NOT TESTED**. The T-junction follows prototype acceptance, then the other five families.

[Microsoft’s collision component reference](https://learn.microsoft.com/en-us/minecraft/creator/reference/content/blockreference/examples/blockcomponents/minecraftblock_collision_box) documents the newer format requirements for multipart bounds.
