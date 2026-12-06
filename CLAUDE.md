# CLAUDE.md

Notes for agents working in this repo. The depth lives in `README.md`; this file only holds
what an agent would not find on its own.

## Unreal skills: load the matching one before the work

Six skills from
[gamedev-skills/awesome-gamedev-agent-skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills)
are installed in `.claude/skills/` (Claude Code) and `.agents/skills/` (Codex), pinned by
commit in `skills-lock.json`. They are written for UE 5.8, the engine this project is on
(`EngineAssociation` in `LoomaXRViewerUE58.uproject`). Each holds checked patterns, the traps
of its area and a way to verify the result. **When a task matches a row below, load that
skill first, without being asked, before designing or writing code.**

| The task is about | Load | Here that is |
| --- | --- | --- |
| C++ classes, `UCLASS` and `UPROPERTY` reflection, GC-safe pointers, `Build.cs`, UHT or linker errors, Live Coding, automation tests | `unreal-cpp-gameplay` | `Source/LoomaXRViewerUE58/`: the Live Link readers, retargeting and their `Tests/` |
| Blueprint graphs, how one Blueprint calls another, "cast failed", "Accessed None", Blueprint compile errors | `unreal-blueprints` | `Content/Blueprints/` |
| Input Actions, Mapping Contexts, bindings, rebinding; input that does nothing or fires every frame | `unreal-enhanced-input` | Enhanced Input is the project default (`Config/DefaultInput.ini`), and the module already depends on `EnhancedInput` |
| Shipping builds, cooking, `RunUAT BuildCookRun`, a packaged build with a black screen or a missing map | `unreal-packaging` | nothing is scripted for this yet |
| Niagara systems and emitters, spawning or stopping an effect, an effect that vanishes at the screen edge | `unreal-niagara` | no Niagara assets yet |
| Behavior Trees, Blackboards, EQS, StateTree, an AIController | `unreal-behavior-trees` | no AI in this project yet |

What the skills cannot know about this project:

- **Never begin play from a script.** `BP_LoomaGenerationComponentDemo` in `LVL_Demo` sends a
  text-to-3D job to the backend every time play begins (the warning in `README.md`). Several
  of the skills' checks begin play: a `-game` launch, the smoke run of a packaged build in
  `unreal-packaging`, a functional test that plays a map. Do none of them without the
  person's go-ahead. The `Looma.LiveLink` tests below run in the editor context and do not
  begin play.
- **Use this project's build and test commands**, from the repository root, with the editor
  closed (Live Coding refuses a build while it is open):

  ```powershell
  $ue = 'C:\Program Files\Epic Games\UE_5.8\Engine'
  $proj = "$PWD\LoomaXRViewerUE58.uproject"
  & "$ue\Build\BatchFiles\Build.bat" LoomaXRViewerUE58Editor Win64 Development "-Project=$proj" -WaitMutex -NoHotReload
  & "$ue\Binaries\Win64\UnrealEditor-Cmd.exe" $proj -ExecCmds="Automation RunTests Looma.LiveLink; Quit" -unattended -nullrhi -nosplash -nosound -stdout
  ```

  The skills' own examples use placeholder project names and test filters. A filter that
  matches nothing runs no tests and still looks clean, so confirm in the log that the
  `Looma.LiveLink` tests ran.
- **Assets are binary.** `.uasset` and `.umap` files cannot be read or edited as text.
  `.mcp.json` connects `unreal-mcp` to the running editor on `127.0.0.1:9277`: with the editor
  open and that server connected, make Blueprint and asset changes through it. Without it,
  write the change as a node-by-node recipe for the person, as `unreal-blueprints` says. A
  command-line build needs the editor closed, so ask the person to close it. Do not work
  around an open editor.
- **`Plugins/` holds other repositories.** `LoomaSceneSync`, `glTFRuntime` and
  `glTFRuntimeWebP` are submodules. The skills apply to their code too, but a change there is
  a commit in that repository, then a new pin here.
- **The skills name others that are not installed.** Their "Related skills" sections point at
  the rest of the upstream catalog (`input-systems`, `game-ai`, `shader-programming`,
  `steam-publish` and more). Say which skill was named and that it is missing. Do not go
  looking for it. To add one, run
  `npx skills add gamedev-skills/awesome-gamedev-agent-skills -s <name> -a claude-code -a codex --copy -y`
  and give it a row above.
- **They are third-party files, installed unedited.** Do not edit one in place: an update
  from upstream overwrites the change. Project-specific guidance goes in this file or in
  `README.md`.
