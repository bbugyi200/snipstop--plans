---
tier: tale
title: Restore Snipstop subcommand completion in Zsh
goal:
  Tab after "snipstop " offers commands in a fresh Zsh session with a Cargo install and
  preserves existing completion handlers.
size: small
proposed_by: bbugyi200.athena.1oj
proposed_with: codex/gpt-6.3-astra
create_time: 2026-12-19 08:19:32
status: wip
---

# Restore Snipstop subcommand completion in Zsh

## Reproduction and cause

The recording for `~/bob/sase.md#^fix-snipstop-completions` (`vid/20261219_081046.mp4`)
shows Tab after `snipstop ` listing directory entries at 1.56 s, then selecting `./` on
the second Tab. The dim `completions -h` is a history suggestion. The cursor is at the
first argument.

The Mac uses `~/.cargo/bin/snipstop` 0.1.0. A clean Zsh 5.9 probe found no `_snipstop`
on the managed or Homebrew completion paths and no entry in `_comps[snipstop]`. The
release formula installs an autoload file, but the Cargo binary alone leaves Zsh without
a binding. In isolated interactive shells on both the Mac and Athena, sourcing the
output of `snipstop completions zsh` after `compinit` restored command and option
completion. The existing clap generator in `crates/snipstop/src/commands.rs` already
provides the grammar and calls `compdef` when sourced.

## Changes

1. Use `/sase_repo` to open `chezmoi` and read its `AGENTS.md`. In that checkout's
   `home/dot_zshrc`, add a small guarded block beside the `jj` completion setup, after
   the existing `compinit`. When the external `snipstop` command exists and Zsh has no
   binding for it (`(( $+commands[snipstop] && ! $+_comps[snipstop] ))`), run
   `source <(command snipstop completions zsh 2>/dev/null)`. Preserve any package or
   user registration and skip regeneration on repeated sourcing. Keep startup quiet when
   Snipstop is absent or the generator fails. Leave `fpath`, completion caches, and
   other tools' registrations alone.
2. In chezmoi, add `tests/bash/snipstop_completion_test.sh` using the isolated startup
   fragment pattern in `tests/bash/sase_completion_test.sh`. Exercise the actual new
   block under `zsh -f` with temporary HOME and ZDOTDIR, `compinit -D`, and a controlled
   PATH. A fake binary should record its arguments and emit a minimal function and
   `compdef`. Assert the first load registers a callable `_snipstop`, a second load
   makes no extra call, and a pre-registered handler wins without invoking the binary.
   Cover missing and failing binaries with a clean startup and no spurious binding. Keep
   the tests independent of local installs.
3. In Snipstop's `docs/integrations.md`, extend the shell completions section with the
   Zsh setup for binary-only installs. Show where to source the generated script after
   completion initialization and how to verify it in a fresh shell. Mention when package
   registration already suffices. Leave the Rust CLI, release packaging, generated
   reference, and Bob vault alone.

## Verification and rollout

- In chezmoi, run `zsh -n home/dot_zshrc`, the new Bashunit test, and `just test-bash`.
  In Snipstop, run `just docs-check`.
- With the real binary and the changed startup fragment, use a fresh Zsh pseudo-terminal
  in a directory containing files. Check that `snipstop <Tab><Tab>` offers commands
  including `list`, `show`, and `expand` without filenames or `./`. Check `lis<Tab>` →
  `list`, `completions z<Tab>` → `completions zsh`, and `--pro<Tab>` → `--project-dir=`
  after `snipstop `. Confirm that `--config` still offers file paths.
- Include both repositories in the SASE final declaration. Chezmoi's `sase/sase.yml`
  configures `chezmoi update -a --force` after commit. Distinguish the host apply from
  rollout to the Mac. Verify in a fresh Mac shell once synced, and report any pending
  sync or shell restart.

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact                   | Why                                                              | Uses |
| -------- | -------------------------- | ---------------------------------------------------------------- | ---: |
| cited-by | agent:bbugyi200.athena.1oj | prompt reference @plan:202612/fix_snipstop_completions.md        |    1 |
| read-by  | agent:1oj--code            | Need the approved plan to implement the snipstop completions fix |    1 |

<!-- sase:referenced-by:end -->
