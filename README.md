# Linux Lab Setup and Troubleshooting Journal

My working log from setting up a Linux lab on Windows 11 Home. Every problem is written up with the symptom, my first hypothesis, what confirmed the cause, the fix, and how to prevent it.

**What this shows:** how I troubleshoot. I diagnose before fixing, record the wrong guesses, and turn each fix into a check that stops it happening again.

## What is here

| File | What it holds |
|---|---|
| `progress/incident-journal.md` | Five incident write-ups (INC-01 to INC-05) and a reference note on how the shell and git commands work underneath |
| `progress/decisions.md` | Three decisions with the alternatives I rejected: VirtualBox instead of Multipass (no Hyper-V on Windows Home), a scripted `VBoxManage` build instead of the GUI, and an ISO filename looked up at download time instead of hardcoded |
| `progress/progress.md` | Progress log: focus, hours logged, and what surprised me |

## Example: INC-01, VBoxManage not recognized

- **Symptom:** `VBoxManage --version` failed right after `winget install`.
- **Confirmed:** `Test-Path` showed the binary was on disk, so the install had worked.
- **Root cause:** the open PowerShell session still had the old `PATH`.
- **Fix:** added the VirtualBox folder to `PATH` for the session and at machine level.
- **Prevent:** open a new terminal after any `winget install` before deciding it failed.

## Tools

Windows 11 Home, PowerShell, winget, VirtualBox and `VBoxManage`, Ubuntu 24.04, Git.

## Status

Setup stage. INC-05 (lab VM not reachable yet) is open.
