# 1. Introduction

Onshape is the browser-based CAD program where all of Team 2928's robot design lives. This guide covers how we use it, so a lot of people can work on the same robot at the same time seamlessly.

## What Onshape is

Onshape runs in a web browser, so there's nothing to install. Everyone edits the same design live, and every change is saved in a history you can go back to. It has built in processes for branching (similar to code in github if you are familiar with that), doing releases, support for scripts that anyone can make to streamline their workflow. 

A few words you'll see all through this guide:

| Term | What it means |
|---|---|
| Document | One project file in Onshape, such as "2026 Robot". It holds many tabs. |
| Part Studio | A tab where you model parts (sketches, extrudes, holes). |
| Assembly | A tab where you position parts relative to each other and add mates. |
| Workspace (branch) | A working copy of a document. The default one is called Main. |
| Version | A saved snapshot of a workspace that can't be edited. |
| FeatureScript | A small program that adds a custom tool to Onshape, such as Origin Cube. |

## Why 2928 has design rules

A robot is hundreds of parts designed by many people in a few weeks. Without shared habits, parts end up in different positions, work gets duplicate (or lost), and one person's edit breaks someone else's assembly. The [rules in section 3](rules/index.md) are how we avoid that.

If anything is unclear or would benifit from extra informatiom, let one of the design mentors know and we can make edits to this guide.

## Learning resources

You don't need to read all of these before you start. If you're new to onshape, begin with the FRCDesign.org Learning Course, its fantastic for getting you up to speed with how onshape is used for FRC.

| Resource | What it gives you |
|---|---|
| [FRCDesign.org Learning Course](https://frcdesign.org/learning-course/) | A guided course from basic Onshape to modeling a full robot. |
| [High Fidelity Block CAD slides](https://docs.google.com/presentation/d/1xWj62HjiANdADNsP5ZN-zCswwD9ZUl7yibvG5EnrUBg/edit) (FRC 3005 RoboChargers) and [video](https://www.youtube.com/watch?v=GBdY-TMNkeI) | The design approach behind Rule 4. |
| [FRCDesign.org FeatureScripts list](https://frcdesign.org/resources/featurescripts/) | Every community FeatureScript we use, with links to add them. |
| [FRCDesignLib](https://frcdesign.org/resources/frcdesignlib/) | A shared library of FRC off-the-shelf parts, and a tool for quickly modeling robot architectures. |
| [FRCDesign.org Practice Design Challenges](https://frcdesign.org/resources/design-challenges/) | Practice prompts for building design skill. |
| [Origin Cube example document](https://cad.onshape.com/documents/321c197a842fc5f1a29e6621/w/fc3cdd5ca7edcd93e02f13cc/e/5abed6fb539ec4f242fdc565) | Shows the Origin Cube functions in use. Used in Rule 5. |
| [Onshape branching and merging help](https://cad.onshape.com/help/Content/merge.htm) | The official explanation of the tools in Rule 2. |
| [ReCalc](https://www.reca.lc) | Online calculators for FRC mechanisms such as gearing, belts and arms. |

## Our 2026 robot as an example

The [2026 robot document](https://cad.onshape.com/documents/c41e5b5e0489e0e9413cd997/w/2ffbdb1c9cd280eb809d5198/e/99871744b623f46b84ba0ae9) is the best example we have (so far) of everything in this guide. Open it next to each rule and look at how the sketches, Part Studios and assemblies are laid out.

**Next:** [2. Getting Started](getting-started.md)
