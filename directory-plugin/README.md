# BAMROC skill for Claude, by Vavetek

**Revit MEP clash detection and BAMROC Move/Bend clash resolution in Claude.** This plugin adds the BAMROC skill: it
teaches Claude the safe way to use the BAMROC tools (check the setup, detect and list clashes, show them in Revit,
resolve chosen clashes with BAMROC Move or Bend only after your approval).

- **Documentation:** https://vavetek.ai/bamroc-mcp-server-documentation/

## What you need

This plugin does not provide the BAMROC tools. It is for users who already have the BAMROC tools available in their
Claude app; without them, the skill only tells you that the tools are not available.

Requirements: Windows 10 or 11 with Autodesk Revit 2024, 2025, 2026 or 2027, with your model open. Clash detection,
listing and showing clashes are free; BAMROC Move, Bend and applying fixes need a Vavetek account with an active BAMROC
subscription.

## Example prompts

1. *"Check my BAMROC setup, then find the clashes in my open Revit model."*
2. *"Show me the worst pipe vs duct clash in Revit."*
3. *"Resolve the MEP vs MEP clashes with BAMROC Move, but skip sprinklers."* (Claude says how many clashes it will
   send and waits for your yes, then shows the result before anything in the model changes.)
4. *"Check the model again and tell me what is left."*

## What this plugin runs, sends and fetches

This plugin contains only a skill (instructions for Claude). It runs no commands, starts no server, and sends or
fetches nothing by itself. The BAMROC tools do the work, under your approval:

- **Talks to Revit** on this PC only, through the BAMROC Revit add-in.
- **Sends** to the BAMROC service (`https://platform.vavetek.ai`, Vavetek, encrypted HTTPS), only when you approve a
  Move or Bend run: the clashes you chose and simplified geometry of the elements involved, with your BAMROC sign-in.
- **Changes your Revit model** only when you approve applying a prediction (one Ctrl+Z undoes it).

No analytics or telemetry.

## Privacy Policy

Full policy: https://vavetek.ai/bamroc-mcp-server-documentation/#privacy

- **Data collection:** your Revit model stays on your PC. Only when you approve a BAMROC Move or Bend run, the clashes
  you chose and simplified geometry of the elements involved (bounding boxes, orientation, size, category, element
  IDs and connections) are sent to the BAMROC service over an encrypted connection. Your .rvt file, project name,
  Windows user name and element parameters are never sent.
- **Usage and storage:** the geometry is used only to compute the prediction you asked for. Your project data is
  never used to train our AI.
- **Third-party sharing:** none, except the infrastructure providers that host the service.
- **Data retention:** project data is kept on Vavetek's servers for at most 24 hours, then deleted automatically.
- **Contact:** VAVETEK AI PRIVATE LIMITED, New Delhi, India. info@vavetek.ai

## Support

Email info@vavetek.ai with your Revit version and the AI app you use. Documentation and troubleshooting:
https://vavetek.ai/bamroc-mcp-server-documentation/

## License

Proprietary. Copyright (c) 2026 VAVETEK AI PRIVATE LIMITED. See [LICENSE](LICENSE).
