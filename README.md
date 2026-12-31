# AURA Windows agent — V1 status

The first prototype uses a deliberately small, allow-listed Windows action in the backend: opening Notepad, Calculator, Paint, File Explorer, or Chrome.

Next desktop-agent milestones:
1. Move local actions into a separate Windows companion process.
2. Add explicit pairing/authentication between cloud backend and local agent.
3. Add user-approved screen capture and UI Automation inspection.
4. Add bounded click/type actions with visible activity log, cancellation, and confirmation for consequential actions.
5. Add task verification before reporting completion.

Do not expose an unauthenticated desktop-control endpoint to the public internet.
