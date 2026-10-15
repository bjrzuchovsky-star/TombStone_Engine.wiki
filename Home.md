# TombStone Engine documentation

These pages are written from the source in this repository (`src/`, `apps/`, `sdk/`, `templates/`, `cmake/`). Where a page cites a file, that file is the place to check the details.

| Page | Covers |
|---|---|
| [[Getting started (Windows, VS2022, CMake)|Getting-Started]] | Requirements, configure and build, the executables, first run, smoke tests |
| [[Editor guide|Editor-Guide]] | Admin flow, the 2D and 3D editors, tools, TileMaps, the Stable, Play mode, the Telegraph |
| [[Project types and templates|Projects-and-Templates]] | 2D / 3D / VR, `project.json`, claim templates, plugins per project |
| [[The Trading Post|Trading-Post]] | Plugin store, sources, the plugin cache, signed indexes, the plugin system |
| [[Scripting|Scripting]] | Lua, visual graphs (Brand Book), C++ scripts with hot reload, C# |
| [[Audio|Audio]] | `ts_audio`, buses, Audio Source, Lua `audio.*`, the Saloon Band mixer |
| [[UI and fonts|UI-and-Fonts]] | `ts_ui`, fonts, widgets, `.ui.json`, Lua `ui.*` |
| [[Particles and lighting|Particles-and-Lighting]] | `ts_fx` emitters and presets, 2D lighting, 3D lights |
| [[Export and the Freight Office|Export]] | Export UI and CLI, profiles, `.tspak`, the output folder |
| [[3D, VR and animation|3D-VR-and-Animation]] | `ts_render3d`, the 3D editor, VR / OpenXR, 2D sprite and 3D skeletal animation |
| [[Multiplayer (the posse)|Multiplayer]] | `ts_server`, `ts_client`, protocol, prediction, Play with Posse |

## Coming soon

- **Physics (Jolt / Box2D):** in progress, not documented yet. Right now `src/physics/Physics2D.h` is only a stub class (`init`, `shutdown`, `step`), and the repository contains no Jolt or Box2D code. 2D collision currently lives in `src/runtime/World_Collision.cpp` (see the editor guide). 3D collision is a capsule against static box / capsule colliders in `World3D`.
- **AI (`ts.ai`):** in progress. Its only appearance in the source is a "Coming soon" entry in the Trading Post (`Pathfinder (AI Toolkit)`, `src/store/TradingPost.cpp`).

## Note on the top-level README

The "Build Requirements" section of the root `README.md` mentions "Vulkan/DirectX/OpenGL". The source only has OpenGL renderers: a fixed-function GL path for 2D `ts_game` and an OpenGL 3.3 core renderer in `src/render3d`. It has no Vulkan or DirectX backend.
