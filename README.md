<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-white.png">
    <img alt="Octopus, The AI Engineering Environment" src="assets/logo-black.png" width="300">
  </picture>
</p>

**The AI Engineering Environment.** Octopus is an environment above engineering programs. It runs the work, the project's knowledge and the execution between them, with the AI model you choose. Today it works in Revit, AutoCAD, and Rhino with Grasshopper.

**[mohamdazab.com/octopus](https://mohamdazab.com/octopus/)** · Free beta · Windows · [Download the setup](https://github.com/mohamd3azab/octopus-revit/releases/latest)

This repository holds the setup files and presents Octopus. The source code is private.

## One job across programs

1. **Revit.** You select a wall and say what you want: a diamond pattern on its outer face. Octopus sends the wall to Rhino in its real place and size.
2. **Grasshopper.** The agent builds a definition on the wall's face, with named sliders.
3. **You.** You move the sliders, or ask for a change in words. The agent looks at a picture of each result.
4. **Rhino.** You bake the version you like.
5. **Revit.** It comes back on the same wall, as one shape.

We ran this job from start to end in Revit 2025 and Rhino 8 on 11 December 2026.

## Where it works today

| Program | What Octopus does there | Tested in |
|---|---|---|
| **Revit** 2023 to 2027 | Rooms and floors, project memory, office rules, sheets, dimensions, ceilings, families, Excel, changes after a Sync | Revit 2025. The setup also carries builds for 2023, 2024, 2026 and 2027, not yet tested in those versions |
| **Rhino** 8 | The agent builds in your open document, looks at pictures of it, and sends the result to Revit | Rhino 8 with Revit 2025 |
| **Grasshopper** in Rhino 8 | The agent builds a definition with named sliders and its own script; you bake what you like | Rhino 8 |
| **AutoCAD** 2023 to 2027 | The agent reads the open drawing, draws with a script you approve, and looks at a picture of the result | AutoCAD 2024. The setup also carries 2023, 2025, 2026 and 2027, not yet tested in those versions |

Work passes between Revit, Rhino and Grasshopper. Revit elements are drawn in AutoCAD, and AutoCAD lines and blocks come into Revit. Once Octopus is installed, Claude and Codex reach Rhino and AutoCAD with Revit closed.

## What it knows

Ask an AI how many washbasins are on the third floor and it may well give you a number it made up. On a real project that number goes into a schedule, an order or a meeting, and someone has to answer for it. In Octopus the AI understands the question and code does the counting. If Octopus has not read a category yet, the answer is "unknown".

Today this project knowledge is read from Revit models:

- **Rooms and floors.** Octopus groups the levels into real floors, reads the rooms of the model and its links, and matches elements to their rooms. You review the matches and approve them.
- **Memory.** Team decisions, client wishes and office rules are kept with their source.
- **Changes.** After a Sync it lists the changed elements and who last saved them.
- **Rules.** Each rule returns Pass, Fail, Unknown or Exempt. Missing data never counts as a pass.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/overview-dark.png">
  <img alt="The Resources page: what Octopus reads, what it keeps and what you get" src="assets/overview-light.png">
</picture>

<img alt="The project brain: each cell is something Octopus knows about the project" src="assets/project-brain.png">

<sub>The pictures show the Octopus interface in Revit with invented sample data. "Tower Hospital" is not a real project.</sub>

## What stays in your hands

You choose how much freedom it has, with the same four settings in Revit, Rhino and AutoCAD: **Ask before acting** (the default), **Act directly**, **Act with fewer warnings** and **Bypass**. In Revit a preview shows the change before it is kept, and a kept change is one undo step.

Teach it a job once. It becomes a skill you run again, share with the team, or put on the Revit ribbon as a button.

## Which AI it uses

Connect Claude, Codex, Cursor or another app that supports MCP. The built-in Octopus chat in Revit is paused for now. There is a command line too:

```
OctopusMcp.exe tools                  list the tools
OctopusMcp.exe run project_overview   ask the open Revit model
```

The numbers come from the same Octopus code whichever one you use.

## Your data

Octopus does not upload Revit model files. What it learns is kept on your computer and in your model.

When you ask a question, the question and the project information needed to answer it go to the AI service you use. That can include room names, quantities and notes, and pictures of the agent's work in Rhino and AutoCAD. If your project is confidential, settle this with your IT department before you start.

## Try it

You need a computer with Windows 10 or 11. The setup adds Octopus to the programs it finds: Revit 2023 to 2027, Rhino 8 and AutoCAD 2023 to 2027. It finishes without any of them; when you install one later, run the setup again.

1. Download the setup from [mohamdazab.com/octopus](https://mohamdazab.com/octopus/) and run it. It needs no administrator rights. It is not signed yet, so Windows may ask: choose **More info**, then **Run anyway**.
2. Sign in: open Octopus Flow, go to Settings and choose **Continue with Google**. In Revit you can also sign in on the Octopus tab. To use an access code instead, write to [hello@mohamdazab.com](mailto:hello@mohamdazab.com?subject=Octopus%20access%20code) with the programs and versions you use. It is free during the beta.
3. In Claude or Codex, start a new chat and say "I connected Octopus".

It is a beta, so check every result before you rely on it. The gallery of facade patterns has not been tested on a real project yet. When something is wrong, [open an issue](https://github.com/mohamd3azab/octopus-revit/issues) or write to me. Please leave client names and project files out of public issues.

## New in 0.9.9

- **No Revit needed to install.** The setup finishes on any Windows 10 or 11 computer.
- **Ask what your AI did**, how often, and what went wrong. It reads the records on your computer, and code counts the answer.
- **Very large models:** Rooms opens quickly, and an answer says what Octopus has not read yet.

[What changed in each version](https://mohamdazab.com/octopus/changes.html)

## Also in the setup

- **Octopus Flow**, a window where a job is a chain of steps across the programs.
- **Octopus Hub**, beside the Windows clock: the chat, the running jobs and what waits for your answer, with Revit open or closed.
- **A marketplace** for skills, tools, flows and agents, and agents that read a project and report what changed.
- **Floor plans from a list of rooms**, as pictures with measured numbers. Drawing them in Revit comes next.
- **The project in 3D**, in a window or as one file for a browser.
- **Other programs** through MCP servers you connect.
- **Work in the background**, on a new file or a copy.
- **One folder for each project** in `Documents\Octopus`, which you can move or take to another computer.

## Skills

The skill catalog is open: [octopus-skills](https://github.com/mohamd3azab/octopus-skills). You can read the code of every skill in it and propose your own.

## Who makes it

[Mohammad Azab](https://github.com/mohamd3azab), an architect in Amman, Jordan.

---

© 2026 Mohammad Azab. All rights reserved. Octopus is used under its [licence agreement](https://mohamdazab.com/octopus/license.html). Autodesk, Revit and AutoCAD are trademarks of Autodesk, Inc. Rhino and Grasshopper are trademarks of Robert McNeel & Associates. Other names belong to their owners. Octopus is an independent product and is not made, endorsed or supported by any of them.
