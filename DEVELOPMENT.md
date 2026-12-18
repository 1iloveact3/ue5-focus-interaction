# Development logic

## Start from player behavior

Define a rule you can observe: if the crosshair hits any usable part of the door at normal interaction range, one press opens it. Pressing again closes it. A wall between that point and the player blocks it. Avoid adding props, UI polish, or animation before those cases work in a room made of simple boxes.

## Separate responsibilities

| Layer | Owns | Does not own |
| --- | --- | --- |
| Input | When an interaction is requested | What a particular door does |
| Focus | View origin, trace channel, maximum range, first blocking hit | Internal door or light state |
| Receiver | Whether the action is allowed and what it changes | Key binding or camera |
| Presentation | Prompt, motion, sound, and visual feedback | Permission to act |

Use the same targeting logic for the prompt and for input, but resolve the target again at the instant the player presses F. That way a prompt left over from the last frame cannot activate an object that no longer has line of sight.

## Make the example before the real scene

1. **Block out** a room with a door, a handle mesh, a lamp and switch, and a movable wall.
2. **Wire one action** and verify it toggles once per press, not every frame while the key is held.
3. **Test boundaries**: aim at the handle, panel edge, unrelated wall, and an object beyond interaction range.
4. **Add visuals independently**: substitute meshes and add sound or feedback without moving the trace decision into the animation.
5. **Verify in the shipped context**: test in Play in Editor, then again in a packaged build. A draft screenshot is not proof that input and collision work in the package.

## Manual checks

| Case | Expected |
| --- | --- |
| Aim at door panel, press F | Door opens once |
| Aim at handle, press F | Same door receiver runs |
| Hold F | No repeat if input is wired to Started |
| Move out of range | No action |
| Put a wall between reticle and door | Wall is the first hit; no action |
| Aim back at the lamp switch | A fresh press toggles the light |
| Aim off the object before pressing | No action from stale focus |

### Common issues

- **The handle doesn't work:** check that the handle has query collision, blocks the interaction trace channel, and maps to the same receiver as the door.
- **The wall doesn't block interaction:** check that it has query collision and actually blocks the chosen channel. Do not filter it out of the trace.
- **Holding F toggles constantly:** bind the input’s **Started** event, not a continuously triggered event.
- **The press acts on the wrong object:** visualize the camera trace and confirm that the prompt and execution use the same target rules.
