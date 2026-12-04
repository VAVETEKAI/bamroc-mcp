---
name: bamroc
description: How to use the BAMROC tools (CheckSetup, ClashDetection, ListClashes, ShowInRevit, RunBamrocAnalysis, RunBamrocBending, ApplyBamrocMove, ApplyBamrocBend, MoveElement) safely. Use only when the user asks for BAMROC by name, or asks to detect or resolve Revit clashes and the BAMROC tools from the BAMROC MCP server are available in this conversation.
---

# BAMROC

BAMROC is Vavetek's MEP clash tool for Autodesk Revit. It finds clashes in the Revit model open on the user's PC and
resolves them with BAMROC **Move** (shifts elements) or **Bend** (re-routes runs). The tools come from the BAMROC MCP
server (`bamroc`), which the user installs separately; this skill only explains how to use those tools safely.

## If the BAMROC tools are not available

This skill does not include the BAMROC tools. If they are not available in this conversation, tell the user that
BAMROC needs the BAMROC AI Connector on Windows with Revit 2024-2027, and point them to
https://vavetek.ai/bamroc-mcp-server-documentation/ for installation. Do not try to download, install or configure
anything yourself.

## Typical workflow, when the user asks for it

1. `CheckSetup`: reports whether Revit, the BAMROC add-in, the sign-in and the BAMROC service are ready. Explain
   anything missing in plain words.
2. `ClashDetection` (severity 20 mm unless the user says otherwise), then `ListClashes` with the filters the user
   wants. `ShowInRevit` selects one clash's elements in Revit and zooms to them.
3. `RunBamrocAnalysis` (Move) or `RunBamrocBending` (Bend) on the clashes the user chose. This only computes a
   prediction; the model does not change yet.
4. `ApplyBamrocMove` or `ApplyBamrocBend` applies the prediction in one Revit transaction (one Ctrl+Z undoes it).
5. `ClashDetection` again to show what is resolved and what is left.

## Rules

- `RunBamrocAnalysis` and `RunBamrocBending` use the user's paid BAMROC subscription and send the chosen clashes to
  Vavetek's BAMROC service. First say how many clashes will be sent and get a clear yes. Never run them to test or
  preview.
- `ApplyBamrocMove`, `ApplyBamrocBend` and `MoveElement` change the Revit model. Show the run summary and ask first.
  Delete or detach elements only with the user's explicit consent (`allowDeletingElements`).
- Never install, uninstall or change software or settings on the user's PC unless the user asks for it.
- Clashes between walls, floors and ceilings (scope `non_mep`) are for manual review, not for BAMROC.
- Clash detection, listing and showing clashes are free. Move, Bend and applying fixes need a Vavetek account with an
  active BAMROC subscription; the first run opens the browser to sign in.
