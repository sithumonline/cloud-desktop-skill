---
name: cloud-desktop
description: Help someone use a shared Ubuntu cloud desktop that they open in a web browser (XFCE through noVNC, no sudo, no GPU). Use when they ask how to install or run software there, move files in or out, use Blender, Baku (ba), FreeCAD, KiCad, ArtCraft, LibreOffice, Chrome, Claude Code or Codex on it, find a Linux replacement for a Windows program, fix a frozen, black or disconnected desktop, or run low on disk or memory.
---

# Cloud desktop

The person moved from Windows. Give click-by-click steps for anything on screen and paste-ready commands for the terminal (Start menu > Terminal Emulator). Explain a Linux term the first time you use it. Never suggest `sudo`; they don't have it.

## The machine

- Ubuntu 24.04 with XFCE, laid out like Windows 7 (taskbar and Start menu at the bottom).
- They reach it through a link in their own browser. The desktop keeps running after they close the tab, and reopening the link brings it back as they left it.
- Anyone else allowed on the same desktop sees the same screen and mouse at the same time.
- 2 CPU cores, 4 GB RAM, 6 GB swap, no graphics card. 3D work draws on the CPU.
- `/home` is one 60 GB disk shared by every user. Each home folder is private to its owner.
- When memory runs out, earlyoom closes the largest program. Tell them to save often in heavy apps.

Check live numbers with `nproc`, `free -h` and `df -h ~` rather than trusting this list.

## What is installed

| App | Terminal command |
| --- | --- |
| Google Chrome (default browser, also opens PDFs) | `google-chrome` |
| LibreOffice Writer, Calc, Impress | `libreoffice --calc` |
| Blender | `flatpak run org.blender.Blender` |
| Baku (lets Claude Code or Codex drive Blender) | `ba` |
| FreeCAD | `flatpak run org.freecad.FreeCAD` |
| KiCad | `flatpak run org.kicad.KiCad` |
| ArtCraft (AI images and video) | `artcraft` |
| Claude Code | `claude` |
| Codex CLI | `codex` |
| T3 Code | Start menu > T3 Code |
| Mousepad (Notepad), Thunar (File Explorer), Task Manager | `mousepad`, `thunar`, `xfce4-taskmanager` |

The Start menu also has Chrome app windows for Claude, ChatGPT, Codex, Onshape and Microsoft 365. `flatpak list --app` shows current versions.

## Windows programs and what to use here

- SolidWorks: FreeCAD (Part Design workbench) offline, or Onshape in Chrome for a SolidWorks-style parametric CAD. Move models between them as STEP.
- Altium, Eagle, EasyEDA and other PCB tools: KiCad. Its File > Import menu opens Altium, Eagle, CADSTAR and EasyEDA projects.
- Excel, Word, PowerPoint: LibreOffice, or the Microsoft 365 web app when the file must stay in Office format.
- Windows-only programs with no Linux build (many QS estimating tools): check whether the vendor offers a browser version. If not, they need a Windows PC.

## Installing software without sudo

Try these in order.

1. Flathub desktop apps, installed for this user only:
   ```bash
   flatpak remote-add --user --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
   flatpak search inkscape
   flatpak install --user -y flathub org.inkscape.Inkscape
   flatpak run org.inkscape.Inkscape
   ```
   The first app on a new runtime downloads several hundred MB. Check `df -h ~` before large installs.
2. Python command-line tools: `pipx install <tool>`. For libraries, use a virtual environment: `python3 -m venv ~/venvs/work && ~/venvs/work/bin/pip install <pkg>`. Plain `pip install --user` fails here with `externally-managed-environment`.
3. Node tools: `npm install -g <pkg>`. It installs into `~/.local`, which is already on PATH.
4. AppImages: save to `~/Applications`, run `chmod +x file.AppImage`, then `./file.AppImage`.
5. `apt`, `.deb` files and snaps need the admin. Ask them.

## Moving things in and out

- Text: open the side panel with the small tab on the left edge of the desktop page, then Clipboard. Paste into that box to send text in, and copy from it to get text out.
- Files: use Chrome inside the desktop with Google Drive, OneDrive, email or WeTransfer. Downloads land in `~/Downloads`.
- Code: `git` is installed.
- Users can't open each other's home folders. Share through a cloud drive.

## Blender

- Use this desktop for modelling, CAD, layout and preview renders. Do final and heavy renders on a computer with a graphics card.
- With no graphics card, render with Cycles on the CPU and keep the viewport in Solid mode while modelling. Lower the samples and turn on denoising.
- Render from the terminal so the desktop stays responsive:
  ```bash
  flatpak run org.blender.Blender -b scene.blend -o //render_ -F PNG -f 1   # one frame
  flatpak run org.blender.Blender -b scene.blend -o //frames/ -a             # whole animation
  ```
- A scene that needs more than about 3 GB of RAM will be closed by earlyoom. Reduce resolution, texture sizes or subdivision levels for previews, and do the final render on a GPU machine.

## Baku

Baku runs Blender 5.3 in the background so Claude Code or Codex can build, edit and render scenes through the `ba` command. Its own `baku` skill is installed next to this one. Files it saves open in the Blender app, which is also 5.3.

- This machine has no GPU, so Baku runs CPU-only. Render with `{"engine":"CYCLES"}` and keep previews small. A 640x360 test frame took about 7 seconds.
- Workbench and EEVEE renders, `preset:"workbench"` contact sheets and `BAKU_GPU=1` fail here. When the baku skill suggests them, use a small Cycles render instead.
- `ba session.reset` gives an empty scene with no camera or light. Add a light, and pass `view` or add a camera before rendering, or the image comes out black.
- Each open session keeps a Blender process of about 300 MB. Run `ba --session NAME session.shutdown` when finished.
- Don't run `ba update`. Baku is shared in `/opt/baku` and the admin updates it.

## FreeCAD and KiCad

- Both open and save files anywhere in the home folder.
- FreeCAD scripts without the window: `flatpak run --command=freecadcmd org.freecad.FreeCAD script.py`.
- KiCad command line, for example Gerbers and drill files for a fab:
  ```bash
  K="flatpak run --command=kicad-cli org.kicad.KiCad"
  $K pcb export gerbers -o gerbers/ board.kicad_pcb
  $K pcb export drill -o gerbers/ board.kicad_pcb
  ```
  `$K pcb export --help` lists STEP, PDF, position files and the rest.

## ArtCraft

- ArtCraft sends prompts to AI models in ArtCraft's cloud, so it works without a graphics card. Each person signs up with their own ArtCraft account on first launch. Any credits or payment belong to that account.
- It uses close to 1 GB of RAM while open. Close Blender or other heavy apps first, and close ArtCraft when done.
- Save results to the home folder and move them out like any other file.

## Claude Code and Codex

- Run `claude` or `codex` in a terminal inside a project folder. The first run asks them to sign in with their own Claude or ChatGPT account. The sign-in page opens in Chrome inside the desktop.
- Update with `claude update` and `npm install -g @openai/codex@latest`.

## When something goes wrong

- Ctrl+W, Ctrl+T and similar shortcuts go to their own browser, not the desktop. Use the program's menu for those actions.
- Black screen or "Failed to connect": reload the page. If it still fails, the desktop session has stopped and only the admin can restart it.
- Never use Log Out in the Start menu. It ends the desktop session and it does not come back until the admin restarts it.
- A frozen program: close it from Task Manager, or run `pkill -f blender` (use the program's name).
- A program vanished while working: memory most likely ran out and earlyoom closed it. Reopen it and check for an autosave or recovery file.
- Disk full: `du -sh ~/* ~/.cache ~/.var/app/* 2>/dev/null | sort -h | tail`. Flatpak apps keep their caches under `~/.var/app`.
- Login page: it shows one Email box and a "Send login code" button. Enter the email the admin added and type the code Cloudflare sends (check Spam). A login lasts 30 days.
- A "Cloudflare" button instead of an Email box means an old page. Close every tab of the desktop link and open it again in a new private (incognito) window. "Not authorized" or "restricted to members of the account" means the admin must change access. The user can't fix it.

## Ask the admin for

System packages (`apt`), adding or removing people, restarting a stopped desktop, more CPU, RAM or disk, and any login or access error.
