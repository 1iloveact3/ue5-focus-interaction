# Rebuild the door and light demo

Use a blank or First Person UE 5.9 project with the Focus Interaction plugin enabled. The example uses engine primitives and native components; the repository does not ship a binary map.

## Player

- Add **Focus Interactor Component** to the player character.
- In the player’s Enhanced Input mapping context, map a digital `IA_Interact` to **F**. Connect its **Started** output to `Try Interact From View`.
- For a prompt, call `Query Focus From View` at a modest rate while the HUD is visible. Show the target's `Get Interaction Prompt` only for **Ready**. Clear it immediately for any other result.
- The trace uses **Visibility**, 300 cm by default. For a camera pose that differs from the player controller’s view, pass the actual camera location and forward vector to the **From Pose** functions, for both prompt and input.

## Door

1. Make a Blueprint Actor with a stationary root and a movable Scene Component at one edge of the doorway. Add the **component tag** `FocusDoorPivot` to the pivot. This is not an Actor Tag.
2. Attach simple door-panel and handle meshes to that pivot. Both should have query collision and **Block** Visibility. Keep the stationary trim outside the panel so it does not intercept the test ray.
3. Add exactly one **Focus Door Component**. Default open angle is 90°, with a 0.45-second travel. Aim at either mesh and press F twice to verify open and close.

## Light

1. Make another Blueprint Actor with a switch mesh and a Movable Point Light. Set the mesh to **Block** Visibility and tag the light component `FocusControlledLight`.
2. Add exactly one **Focus Light Switch Component**. Aim at the switch mesh and press F twice. The lamp may illuminate a fixture elsewhere, but the controlled light component must belong to the same actor.
3. Place a box wall in front of the switch or door with **Visibility: Block**. Repeat the same press; the object should not react. Move the wall away, then step beyond 300 cm and test again.

Want another behavior? Use **Focus Interactable Component**, bind its event or subclass it in Blueprint, and keep the state change in the receiving object.
