# Claude Roblox Blender Skill (UIverse)

Free Claude skills for Roblox creators. Install a skill, give Claude your reference image, and it does the work in your own
Blender and Roblox Studio. Every image below that shows a result is a real render of a model made with the skill.

![Reference sheet to Roblox model](docs/img/banner.jpg)
<sub>Banner artwork. The real results are shown below.</sub>

| Skill | What it makes | Video |
|---|---|---|
| [`blender-3d-uiverse`](skills/blender-3d-uiverse/SKILL.md) | A reference image of a character, creature, pet or prop becomes a clean, low-poly Roblox model split into colourable parts (body, eyes, teeth, tongue, nose, claws…). You get one FBX ready for Roblox Studio. | [Blender to Roblox Studio (YouTube Short)](https://youtube.com/shorts/sj1EwVDSpn8) |

[![Watch the video](https://img.youtube.com/vi/sj1EwVDSpn8/hqdefault.jpg)](https://youtube.com/shorts/sj1EwVDSpn8)

Questions, showcase and help: **[join the UIverse Discord](https://discord.com/invite/FtJFz6UGQX)**.

![Real result: AI shape before, finished Roblox model after](docs/img/before_after.jpg)

## Contents

- [What you need](#what-you-need)
- [Install](#install)
- [Quick start: your first model](#quick-start-your-first-model)
- [How it works](#how-it-works)
- [The steps in detail](#the-steps-in-detail)
- [Rules for a clean model](#rules-for-a-clean-model)
- [Safety](#safety)
- [FAQ](#faq)
- [Credits](#credits)

## What you need

- **Claude Code** (desktop app or CLI). Claude runs the scripts and checks the renders itself.
- **Blender 4.2 or newer**, free from blender.org. Everything here was made on Blender 5.2.
- **A Blender connector for Claude**: the Blender MCP connector, or any Blender add-on that runs Python sent from Claude.
- **Hunyuan3D-2 WinPortable** (YanWenKun build) with the `tencent/Hunyuan3D-2mini` weights. This is the free, local image-to-3D model.
- **An NVIDIA GPU with 8 GB+ VRAM.** One shape takes about 1–2 minutes on a 12 GB card.
- **Python 3 with Pillow** (`pip install pillow`) for the measuring grids.
- **Roblox Studio** to import and colour the result.

## Install

Windows (PowerShell):

```powershell
git clone https://github.com/uiverse-dev/claude-roblox-blender-skill-uiverse.git
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Copy-Item -Recurse -Force claude-roblox-blender-skill-uiverse\skills\* "$HOME\.claude\skills\"
```

macOS / Linux:

```bash
git clone https://github.com/uiverse-dev/claude-roblox-blender-skill-uiverse.git
mkdir -p ~/.claude/skills
cp -r claude-roblox-blender-skill-uiverse/skills/* ~/.claude/skills/
```

Then tell the skill where Hunyuan3D is. Either install it at `E:\AI\Hunyuan3D2_WinPortable`, or set the `HY3D_ROOT`
environment variable to your install folder. Restart Claude Code.

## Quick start: your first model

1. Make a reference sheet of your character. Front, side, back and 3/4 views with a colour palette work best.
2. Open Blender and make sure Claude is connected to it.
3. Open Claude Code in an empty project folder, drop in your reference sheet and paste:

   ```
   /blender-3d-uiverse Make this into a Roblox model with separate parts for body, eyes, teeth, tongue, nose and claws.
   Use clean low-poly topology. Show me check renders before you export.
   ```

4. Claude generates the shape, cleans it, splits the parts, shows you renders, and exports `<Name>_Parts.fbx`.
5. In Roblox Studio use **File → Import 3D**, then colour each part with your palette.

## How it works

![Pipeline: reference, AI shape, parts, clean topology](docs/img/pipeline.jpg)

```
reference image --> Hunyuan3D-2 (local, your GPU) --> raw 3D shape
                                                         |
Claude in your Blender:  clean up -> parts -> clean topology -> FBX (one mesh per part) --> Roblox Studio
```

Be clear about who makes what. The **base 3D shape is made by Hunyuan3D**, an image-to-3D AI that runs on your PC. **Claude does
the rest in Blender**: it orients, scales and fixes the mesh, removes floating chips, splits the parts, rebuilds the topology
and exports the file.

## The steps in detail

1. **Pick one view.** The clearest full-body view (front-3/4 is best) goes to the AI. The rest of the sheet is kept for checking and for the palette.
2. **Generate the shape** with `hy3d_shape.py`. Background removal, the shape, then floater cleanup. About 1–2 minutes.
3. **Clean up** with `blender_cleanup.py`. The model gets its own collection, faces −Y, sits on the floor and is scaled in studs. Normals are fixed and loose floating chips are removed.
4. **Check** with `render_check.py`: 3/4, side, front, back, head and feet renders, compared with the sheet.
5. **Measure the parts.** `ortho_views.py` + `grid_overlay.py` make close-ups with a labelled coordinate grid. Claude reads where the eyes, fangs, nose and toes are.

   ![Coordinate grid](docs/img/measure.jpg)

6. **Make the parts** with `project_parts.py`. Large painted areas are read from your image's colours, but only inside a set area, so lighting can't cause false patches. Small parts (eyes, teeth, nose, claws) are set by exact position.

   ![One mesh per part](docs/img/parts.jpg)

7. **Clean topology** with `clean_topology.py`. Planar mode merges every flat side into one face and keeps part borders: the bear went from **37,742 triangles to 1,803 faces**. Quad mode (QuadriFlow) is there for smooth characters you plan to rig.

   ![Topology before and after](docs/img/topology.jpg)

8. **Export** with `export_parts_fbx.py`: one FBX, one mesh per part, all on the same origin, 1 Blender unit = 1 stud.
9. **Roblox Studio.** Import, colour each part, and optionally add studs with `roblox_studs.luau`.

A full worked example (the bear: settings, reference, input crop and the exported FBX) is in
[`examples/voxel-bear`](examples/voxel-bear) and [`skills/blender-3d-uiverse/examples`](skills/blender-3d-uiverse/examples).

## Rules for a clean model

- **One clean view in, the whole sheet for checking.** Never feed a multi-view sheet to the AI.
- **Bad shape? Change the seed, not the sculpt.** Rerun the generation instead of hand-fixing a broken result.
- **Colour areas always get a box.** AI-rendered reference images have rim light and highlights that look like colours.
- **Small parts by position.** Eyes, teeth and noses are placed from the measuring grid.
- **Low poly for games.** Aim for under 5k triangles for a pet or prop, and never over 20k per part.
- **Check renders before export,** in part colours and with the wireframe showing.

## Safety

- Everything here is plain Python and Luau. Read the scripts before you run them, or ask Claude to explain them.
- The skill only works inside its own `COL_<Name>` collection and leaves the rest of your Blender scene alone.
- Hunyuan3D runs locally. Your images and models are not uploaded anywhere by these scripts.

## FAQ

**Is the 3D shape made by AI?** Yes. Hunyuan3D-2 makes the base shape from your image. Claude does the cleanup, parts, topology and export.

**Do I need an NVIDIA GPU?** For Hunyuan3D, yes (8 GB+ VRAM). The Blender steps run on any PC.

**Can I rig and animate the result?** Planar mode is made for static or simply animated blocky models. For a character you
will rig, use quad mode and check the small parts afterwards.

**Mac or Linux?** The Blender scripts work everywhere. The Hunyuan3D portable build is Windows-only; on other systems
install Hunyuan3D-2 yourself and point `HY3D_ROOT` at it.

**Can I use this for my own games and videos?** Yes, MIT license. A credit or a link back is appreciated.

**Where do I get help?** Ask in the [UIverse Discord](https://discord.com/invite/FtJFz6UGQX), or watch the
[video demo](https://youtube.com/shorts/sj1EwVDSpn8).

## Credits

- Image-to-3D: [Hunyuan3D-2](https://github.com/Tencent/Hunyuan3D-2) by Tencent (Tencent Hunyuan Community License; check it before commercial use)
- [Blender](https://www.blender.org) and its built-in QuadriFlow remesher
- Portable Hunyuan3D build: YanWenKun

## Author

Made by **UIverse** with Claude.
YouTube: [Blender to Roblox Studio (YouTube Short)](https://youtube.com/shorts/sj1EwVDSpn8) ·
Discord: [UIverse](https://discord.com/invite/FtJFz6UGQX)

Post what you make in the Discord showcase channel!

License: [MIT](LICENSE)
