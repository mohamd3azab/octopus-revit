<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-white.png">
    <img alt="Octopus, the model brain for Revit" src="assets/logo-black.png" width="260">
  </picture>
</p>

Octopus connects Revit to AI. It learns a project from its model, keeps what it learned, and works in the model with you.

**[mohamdazab.com/octopus](https://mohamdazab.com/octopus/)** · Free preview · Autodesk Revit 2025 on Windows

This repository presents Octopus. The source code is private.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/overview-dark.png">
  <img alt="The Resources page: what Octopus reads, what it keeps and what you get" src="assets/overview-light.png">
</picture>

## Why it exists

Ask an AI how many washbasins are on the third floor and it may well give you a number it made up. On a real project that number goes into a schedule, an order or a meeting, and someone has to answer for it.

In Octopus the AI understands the question and code does the counting. If Octopus has not read a category yet, the answer is "unknown". It does not report zero and it does not guess.

## What it does

**It knows the project.** Octopus groups the levels into real floors, reads the rooms of the model and its links, and matches elements to their rooms. You review the matches and approve them.

**It remembers.** Team decisions, client wishes and office rules are kept with their source. One person's preference stays apart from an office rule.

**It shows what changed.** After a sync it lists the changed elements and who last saved them. You can follow the categories you care about.

**It checks rules.** Each rule returns Pass, Fail, Unknown or Exempt. Missing data never counts as a pass.

**It does the repetitive work.** Ceiling centring, shadow gaps, bulkheads, room dimensions and tags, sheets from Excel, schedules to Excel and back, families placed from a consultant's DWG, printing and export.

**It learns your jobs.** Teach it a job once. It becomes a skill you run again, share with the team or put on the ribbon as a button.

<img alt="The project brain: each cell is something Octopus knows about the project" src="assets/project-brain.png">

<sub>The pictures show the Octopus interface with invented sample data. "Tower Hospital" is not a real project.</sub>

## How it changes a model

You choose how much freedom it has. With **Ask before acting**, a preview opens in Revit and nothing changes until you press Apply. With **Act directly**, the change is made at once. Either way the change is a single undo step.

## Which AI it uses

Use the built-in Octopus chat, or connect Claude, Codex or another MCP client. There is a command line too:

```
OctopusMcp.exe tools                  list the tools
OctopusMcp.exe run project_overview   ask the open model
```

The numbers come from the same Octopus code whichever one you use.

## Your data

Octopus does not upload Revit model files. What it learns is kept on your computer and in your model.

When you ask a question, the question and the project information needed to answer it go to the AI service you use. That can include room names, quantities and notes. If your project is confidential, settle this with your IT department before you start.

## Try it

1. Go to [mohamdazab.com/octopus](https://mohamdazab.com/octopus/).
2. Write to [hello@mohamdazab.com](mailto:hello@mohamdazab.com?subject=Octopus%20access%20code) for an access code. It is free during the preview.
3. Install it. It needs no administrator rights.

It is a preview, so check every result before you rely on it. When something is wrong, [open an issue](https://github.com/mohamd3azab/octopus-revit/issues) or write to me. Please leave client names and project files out of public issues.

## Skills

The skill catalog is open: [octopus-skills](https://github.com/mohamd3azab/octopus-skills). You can read the code of every skill in it and propose your own.

## Who makes it

[Mohammad Azab](https://github.com/mohamd3azab), an architect in Amman, Jordan.

---

© 2026 Mohammad Azab. All rights reserved. Octopus is used under its [licence agreement](https://mohamdazab.com/octopus/license.html). Autodesk and Revit are trademarks of Autodesk, Inc. Octopus is an independent product and is not made, endorsed or supported by Autodesk.
