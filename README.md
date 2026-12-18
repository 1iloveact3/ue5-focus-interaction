# Focus Interaction for Unreal Engine 5

A minimal interaction template for single-player scenes. Aim at a door panel or handle and press **F** to interact. A wall in front of the door stops the trace. Interactable examples use only basic geometry and lights; no assets, scripts, or source from the island game are included.

## How it works

1. The player binds a digital Enhanced Input action to **F** and uses its **Started** event.
2. The interaction component traces from the camera along the reticle direction, up to the configured distance (300 cm by default) using the Visibility channel. It evaluates only the first blocking hit.
3. The hit component and its owning actor resolve to an interaction receiver. A door panel and a handle can resolve to the same receiver; unrelated geometry cannot.
4. The receiver checks whether it can interact, then performs the action: open or close the door, toggle a light, or run another Blueprint-defined action.

The player owns input and aiming. Each object owns its own state. Binding input in the host project avoids conflicts with existing controls. This template is scoped to single-player interaction; it does not implement replication or server authority.

## Download

Download the [Focus Interaction source archive](FocusInteraction-Source.zip), then extract it. Copy the included `Plugins/FocusInteraction` directory into your own project. The archive includes the plugin source, test scripts, and documentation; it does not contain a compiled DLL or the island game.

## Blueprint-first setup

1. Enable the plugin in an Unreal Engine 5.9 C++ host project. Install the native compiler and Windows SDK supported by that engine version, then rebuild the host project.
2. Add **Focus Interactor** to your player. Connect the **Started** pin of a digital input action (mapped to **F**) to the component’s interaction call.
3. Add one receiver to the door or lamp actor. Set the separate surfaces you want to aim at to **Block** the Visibility channel. Give walls that must stop interaction the same blocking response.
4. Aiming at the door panel or handle triggers the same receiver. Aiming at a wall that covers it triggers neither. For reproducible steps and the demo layout, see [Rebuild the door and light demo](QUICKSTART.md).

See [Development logic and test checklist](DEVELOPMENT.md) for architecture, troubleshooting, and an example workflow. Source is licensed under the [MIT License](LICENSE).

## Reference

- [Epic: Traces in Unreal Engine](https://dev.epicgames.com/documentation/en-us/unreal-engine/traces-in-unreal-engine---overview)
- [Epic: Enhanced Input](https://dev.epicgames.com/documentation/en-us/unreal-engine/enhanced-input-in-unreal-engine)

## Verification status

An isolated stock UE 5.9 game-mode fixture passed eight trace cases: door panel, edge, handle, ignored foreground geometry, wall occlusion, range limit, miss, and self-ignore. Run `Plugins/FocusInteraction/Tests/Run-VisibilityFixture.ps1 -EngineRoot <UE 5.9 path>` on Windows to reproduce the engine-level check. The fixture checks engine collision behavior; it does not load this C++ plugin.

**Source preview:** a full Windows build of the C++ plugin has not been verified. This test machine lacks the supported MSVC and Windows SDK toolchain. No binary or packaged demo is provided.