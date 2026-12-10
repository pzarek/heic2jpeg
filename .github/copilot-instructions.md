# Instructions for AI assistants

## Workflow

- **Pull the latest changes before doing anything.** Run `git fetch origin` first and
  work from the current `origin/master`: start new work with
  `git switch -c <branch> origin/master`, or `git pull` when continuing on an existing
  branch. Never build on a stale checkout.
- **Always finish with a pull request.** Make the change on a branch (never commit to
  `master` directly), push the branch, and open a pull request against `master` with
  `gh pr create`. Say in the description what changed and how it was tested.

## README

- **`README.md` is for end users only.** It says what the app does, how to get and
  install it, and how to use it. It is also the package readme on nuget.org.
- **Never put anything technical or architectural in it.** That includes building and
  testing, the release process, CI and workflows, secrets, project structure, libraries
  and dependencies, where texts or translations are stored, design decisions, and how a
  feature works inside. All of that goes in `CONTRIBUTING.md`.
- **Describe behavior as the user sees it.** For example, write "a cancelled run leaves
  the ZIP file untouched", not how the code achieves that.

## Gotchas

Facts that each cost an experiment to find and that the code does not show.

### Packaging and releases

- **Trimming breaks the app.** `PublishTrimmed` (full or partial) makes
  Spectre.Console.Cli fail at startup with "Could not get settings type for
  command", and Native AOT fails the same way. Releases are untrimmed single files of
  about 50–57 MB per platform. Don't try trimming again.
- **No Intel Mac build is possible** without another imaging library: Magick.NET-Q8-AnyCPU
  ships no `osx-x64` native.
- **The `osx-arm64` binary published from Linux is already ad-hoc signed**
  (`LC_CODE_SIGNATURE`), which Apple silicon needs: no `codesign` step.
- **The tool package is about 89 MB** because it carries every native library (NuGet's
  limit is 250 MB). RID-specific tool packages (.NET 10, `RuntimeIdentifiers` +
  `dotnet pack -r`) would cut it to about 30 MB if size ever matters.
- **nuget.org takes a while after a push**: about 7 minutes to validate the package,
  and about 8 more before `dotnet tool install` resolves the new version.
- **Magick.Native's Windows DLLs import no VCRUNTIME**, so the winget manifest needs no
  VCRedist dependency.
- **winget has no heic2jpeg yet.** WinGet Releaser only updates a package that already
  exists, and the first submission (microsoft/winget-pkgs#454906) was closed unmerged
  on 2026-11-25, after Microsoft's validation pipeline failed on its own side. A new
  first version has to be submitted by hand (id `pzarek.heic2jpeg`, zip with a nested
  portable). New-package reviews took weeks in autumn 2026 (median 14–27 days, about a
  third closed unmerged); version updates took hours. Put a winget line in the README
  only once the package is live.
- **Write winget manifests by hand.** Running Komac with the gh token is refused in auto
  mode, because it can fork and submit on the user's behalf.
- **`master` takes no direct pushes, the release bot's included.** Its ruleset requires
  a squashed PR, linear history and the `Test (ubuntu|macos|windows-latest)` checks, with
  no bypass. GitHub rejects the GitHub Actions app as a bypass actor on a
  personal-account repo (HTTP 422), so don't suggest one.
- **The release's manifest PR has never run yet.** v0.2.1 was tagged before that flow
  landed: its direct push to `master` was refused (GH013), so `bucket/` and `Formula/`
  still say 0.2.0. Unverified: whether checks from the `workflow_dispatch` CI run satisfy
  the required checks on the bot's PR. If the next release's manifest PR gets stuck,
  look there first.

### HEIC and Magick.NET

- **HEIC can't be made locally**: Magick.NET decodes it, but writing it throws
  `NoEncodeDelegateForThisImageFormat`. If a second, different sample is ever needed,
  <https://github.com/nokiatech/heif/raw/gh-pages/content/images/autumn_1440x960.heic>
  downloads with `curl`.
- **Magick.NET fires no Progress events** for a HEIC read or a JPEG write, so per-file
  progress can't be real.

### Spectre.Console

- **`SelectionPrompt.EnableSearch()` searches the raw markup and only jumps to the first
  match.** Typing "blue" hits every `[blue]` label, and "fo" lands on "[Use this folder]"
  before a folder named "Football". That's why the folder browser has search off. Keep
  it off unless Spectre starts matching plain text.
- **`SelectionPrompt` throws without ANSI**, so a `TestConsole` needs
  `Profile.Capabilities.Ansi = true`. A label longer than the width wraps onto more
  lines and breaks paging.
- **A prompt cancelled through its token (Ctrl+C) leaves the cursor hidden**, and
  Spectre.Console.Cli doesn't hook Ctrl+C itself.
- **`TextPrompt` appends "(default):" itself**: don't end the prompt text with a colon
  when it has a default.
- **To look at the real menu**, use a private tmux socket:
  `tmux -L heic2jpeg-demo new-session -d -x 100 -y 30 …`, then `send-keys`,
  `capture-pane` and `display -p '#{cursor_flag}'`. A `capture-pane` straight after
  `send-keys` shows the old screen, so capture in a separate call. Never run
  `tmux kill-server`: it would end the user's own sessions.

### Translations and tests

- **Spectre.Console.Cli has no Polish**, its help texts are internal, and the assembly
  is strong-named. So `LocalizedHelpProvider` copies Spectre's help layout and colours.
  English `--help` was diffed byte for byte, ANSI included, against Spectre's own, and
  stays identical. Parser error messages stay English.
- **.NET on Linux and macOS takes the UI culture from `LC_ALL`, then `LC_MESSAGES`, then
  `LANG`**, and the locale doesn't need to be installed. Windows ignores these variables.
- **The spawned app is forced to English with `DOTNET_SYSTEM_GLOBALIZATION_INVARIANT=1`**,
  the only way that works on every OS.
- **Under a Polish locale the test runner prints its summary in Polish** ("suma",
  "zakończone powodzeniem"), so grepping its output for English words finds nothing.
- **To look inside a package, use reflection in a `dotnet run file.cs` script.**
  Installing `ilspycmd` is refused in auto mode. Don't name the script like a satellite
  folder (`de.cs` clashes with `de/`).
