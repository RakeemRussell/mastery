# incident-journal.md

**What this file is for:** every break/fix, every real error you hit and resolved — whether it's
a deliberate Break/Fix Friday scenario or just something that broke while you were trying to do
something else. Format: symptom → hypothesis → confirmed → root cause → fix → prevent →
**surprised**. That last line matters more than the rest — it's the edge of what you didn't know.
By week 26 this becomes your interview story bank for "tell me about a time you debugged something."

---

## INC-01 — `VBoxManage` not recognized (setup, ~10 min)

**Symptom:** `VBoxManage --version` returned `CommandNotFoundException` immediately after installing
VirtualBox via `winget install -e --id Oracle.VirtualBox`.

**Hypothesis:** Either the install silently failed, or the install succeeded but PowerShell's
current session doesn't know the new `PATH` entry yet.

**Confirmed:** `Test-Path "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe"` returned `True` —
the binary existed on disk, so this ruled out a failed install.

**Root cause:** `winget` writes the updated `PATH` to the Windows registry, but an already-open
PowerShell process doesn't re-read environment variables from the registry — it only has the
`PATH` it started with.

**Fix:** Added the VirtualBox install directory to `PATH` for the current session
(`$env:Path += ";C:\Program Files\Oracle\VirtualBox"`) and then made it permanent at the machine
level via `[Environment]::SetEnvironmentVariable(...)` from an elevated PowerShell.

**Prevent:** After any `winget install` of a CLI tool, open a **new** terminal window before
assuming the install failed — don't debug in the same session that predates the install.

**Surprised:** That a successful install can still produce a "command not found" error purely
because of *when* the terminal was opened relative to the install — the tool and the shell were
both right, just out of sync with each other.

---

## INC-02 — Ubuntu ISO download returned 404 (setup, ~5 min)

**Symptom:** `Invoke-WebRequest -Uri "https://releases.ubuntu.com/24.04/ubuntu-24.04.1-desktop-amd64.iso"`
returned `Not Found` from the Ubuntu mirror server.

**Hypothesis:** The specific point-release filename (`24.04.1`) no longer exists on the server —
Ubuntu periodically replaces older point releases with newer ones under the same `24.04/` directory.

**Confirmed:** Fetching the directory listing directly (`Invoke-WebRequest -UseBasicParsing`
against `https://releases.ubuntu.com/24.04/`) and filtering `.Links` for anything matching
`desktop-amd64.iso$` returned a different, newer filename (`ubuntu-24.04.5.1-desktop-amd64.iso`).

**Root cause:** Hardcoding a specific point-release version number in a URL is fragile — Ubuntu's
`24.04/` directory only ever hosts the *current* point release, and old ones get removed once
superseded.

**Fix:** Scraped the directory listing at request time to find the current filename instead of
hardcoding one, then downloaded using that discovered name.

**Prevent:** For any "latest version" download, prefer scripting a lookup of the current filename/
version over hardcoding one — especially for anything that will be re-run more than once (this
exact problem will recur for Terraform providers, AMIs, and Kubernetes versions later in the
program).

**Surprised:** How quickly a copy-pasted command from even a few days earlier had already gone
stale — the URL structure was stable, but the specific file wasn't, and there was no error message
warning that the version itself was the problem rather than the URL being wrong.

---

## INC-03 — Anki import failed: "stream did not contain valid UTF-8" (setup, ~10 min)

**Symptom:** Importing a deck failed with `Failed to read '.../__MACOSX/mastery/curriculum/_shared/anki/._devsecops-observability.tsv': stream did not contain valid UTF-8`.

**Hypothesis:** The file picked wasn't a real text file, since the path contains `__MACOSX` and the filename starts with `._`.

**Confirmed:** The path and filename matched the pattern of macOS zip metadata. The real deck sits at `curriculum/_shared/anki/devsecops-observability.tsv`, outside `__MACOSX`. Importing the real files worked, and all four decks imported.

**Root cause:** The curriculum zip was created on a Mac. macOS adds a `__MACOSX/` folder of `._name` "AppleDouble" files holding resource-fork metadata. They are binary, so Anki can't read them as UTF-8 text.

**Fix:** Import the real `.tsv` files from `curriculum/_shared/anki/`, not the `._` shadow copies.

**Prevent:** After unzipping anything made on a Mac, delete `__MACOSX/` before working with the files.

**Surprised:** The error message blamed the encoding, but the real problem was that I'd picked the wrong file. The message pointed at the symptom, not the cause.

---

## INC-04 — Anki deck showed "Congratulations! You have finished this deck" with cards missing (setup)

**Symptom:** The kubernetes deck showed the "finished for now" message even though it should have had cards. Separately, only 20 of the 22 kubernetes cards moved into the deck.

**Hypothesis:** (1) The move into the new deck didn't actually transfer the cards, so the deck was empty and the cards were still in Default. (2) The 2 missing cards had a different or blank tag, were skipped as duplicates, or had malformed rows in the `.tsv`.

**Confirmed:** Russell reported the Anki problem solved afterwards. **TODO: fill in what the check actually showed** (counts on the main screen, `deck:` / `tag:` searches in Browse, or the import summary).

**Root cause:** TODO — fill in once known.

**Fix:** TODO — fill in what was done.

**Prevent:** After any bulk "Change Deck", check the New/Learn/Due counts on the main screen and search `deck:<name>` in Browse before assuming the move worked.

**Surprised:** TODO. Also worth noting: "no cards due" and "no cards exist" produce the same message. Anki's daily new-card limit (20 by default) is separate from how many cards a deck can hold.

---

## INC-05 — Lab VM not up (OPEN, in progress)

**Symptom:** The VM was supposed to be running for Lab 1 but isn't. The earlier `VBoxManage` commands didn't leave a working, reachable VM, and a later command printed VBoxManage's full usage text, which means it didn't parse the arguments.

**Hypotheses (from reading the VBoxManage 7.2 help output, not yet confirmed on this machine):**
1. `createvm` in 7.2 needs `--platform-architecture x86`. Without it the command fails, so the VM may never have been created.
2. `unattended install` takes `--user-password`, not `--password`.
3. A NAT-mode VM isn't reachable over SSH at its guest IP. A port-forward rule is needed (`--nat-pf1 "ssh,tcp,127.0.0.1,2222,,22"`), and Ubuntu Desktop needs `openssh-server` installed.

**Confirmed:** Not yet. Next check is `VBoxManage list vms` to see whether `lab` exists.

**Root cause / Fix / Prevent:** TODO — fill in once the VM boots and SSH works.

**Surprised:** Commands copied from a tutorial or from me can be wrong for the exact version installed (7.2.20). `VBoxManage <subcommand>` help output is the quickest way to check a flag.

---

## REF-01 — Mechanism notes: how the tracking-folder commands actually work

*Not an incident — nothing broke here. Filed as a reference note rather than a real entry above, so
it doesn't get mixed up with actual break/fix material later. Covers what's really happening
underneath:*

```bash
mkdir -p ~/mastery/progress && cd ~/mastery && git init
touch progress/progress.md progress/incident-journal.md progress/decisions.md
```

**`mkdir -p`:** creating a directory allocates a new inode — the data structure holding a file or
directory's metadata (permissions, owner, timestamps, pointers to its data) — and adds an entry for
it in its parent directory's listing. `-p` makes `mkdir` walk the given path component by component
(`mastery`, then `progress`), checking at each step whether that piece already exists before
creating it, instead of trying to create only the final component directly and failing if a parent
is missing.

**`cd`:** the shell keeps a "current working directory" as part of its own process state — visible
on Linux as the `cwd` symlink under `/proc/<pid>/cwd`. `cd` issues the `chdir()` system call, asking
the kernel to update that pointer for the shell's own process only. It has no effect on any other
open terminal or process, which is why a fresh terminal window always resets to wherever it started.

**`git init`:** creates a hidden `.git/` directory holding Git's internal state: an `objects/`
folder (empty at this point) where every version of every tracked file's content will eventually be
stored as compressed, SHA-1-addressed blobs; a `refs/` folder where branches are literally small
text files containing a commit hash; a `HEAD` file pointing at the current branch; and a `config`
file for repo settings. At the moment `git init` runs, none of that has anything to track yet — it
installs the tracking apparatus, it doesn't start tracking any specific file.

**`touch`:** for a file that doesn't exist, this makes the same underlying system call a program
uses to open a file for writing, then closes it immediately without writing any bytes — producing a
real, zero-length file. For a file that already exists, `touch` instead updates its modification
timestamp via `utime()` without touching its contents.

**Why the new files aren't tracked yet:** a file existing on disk and a `.git/` folder existing in
the same directory are independent facts. Git only builds its picture of "what changed" when you
run `git status`, `git add`, or `git commit` — until then, files created by `touch` are just
ordinary files that happen to sit inside a directory Git is watching.