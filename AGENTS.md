# Repository Guidelines

## Domain and Current Product Direction

Linux4Delphi provides Linux-side setup for Delphi PAServer across multiple Delphi releases. Historically, the repository centered on one Bash installer (`scripts/SetupLinux4Delphi.sh`) that installs prerequisites and one selected PAServer version.

Current direction: transition to a router model where `pacommander` owns PAServer version mapping, download/install, launch on a free port, and proxying; keep existing direct script behavior supported during transition.

## Architecture Intent and Ownership Boundaries

Treat responsibilities as two layers:

1. **Bootstrap layer (shell script)**
   - `scripts/SetupLinux4Delphi.sh` should converge on prerequisite installation plus pacommander install/startup.
   - During migration, direct PAServer install/launch behavior remains supported.

2. **Runtime router layer (pacommander)**
   - `pacommander` should own version selection, artifact retrieval, installation, per-version process management, and connection proxying for incoming Delphi sessions.

Avoid split ownership of version mapping logic long-term. Target owner is pacommander; script should become thin bootstrap.

## Key Invariants and Deliberate Non-Invariants

### Invariants to preserve unless explicitly changed
- Keep backward-compatible script entry UX (`sudo SetupLinux4Delphi.sh [version] [pkgmgr]`) while dual mode exists.
- Keep distro/package-manager branches (`apt`, `dnf`, `yum`, `pacman`) explicit and auditable in `scripts/SetupLinux4Delphi.sh`.
- Keep the impact on the host system small: refresh package lists by default, upgrade installed packages only with `--upgrade`, never autoremove packages, and undo only the script's own temporary changes (the `cleanup` exit trap).
- Keep PAServer URL updates tied to Embarcadero DocWiki verification, not inferred from nearby entries.

### Not fixed by policy (may be redesigned)
- Current install/state layout used by script (`/opt/PAServer/$PRODUCT`, `/usr/local/bin/pa$PRODUCT.sh`, `~/.PAServer/$PRODUCT-scratch`) may change if router architecture needs a different storage/process model.

## Entry Points and Startup Flow

- `scripts/SetupLinux4Delphi.sh`
  - Parses version and optional package-manager override.
  - Maps aliases to `COMPILER`, `PRODUCT`, `RELEASE`, `PASERVER_URL` in `case "$PARAM"`.
  - Installs prerequisites by distro.
  - Currently downloads/extracts PAServer and writes `pa$PRODUCT.sh` that runs `paserver -port=64211`.

- `pacommander.dpr`
  - Currently a console skeleton (`System.SysUtils` + TODO in main try/except).
  - This is the intended seam for router bootstrap and host lifecycle orchestration.

- `pacommander.dproj`
  - Console project with `<Platforms>` currently `Win32=True`, `Linux64=False`.
  - Linux-side router delivery requires enabling Linux64 and aligning build/release flow.

## Project Structure and Change Surfaces

- `scripts/SetupLinux4Delphi.sh`: production installer/bootstrap logic.
- `legacy/*.sh`: historical reference only; do not modify unless task explicitly targets legacy behavior.
- `pacommander.dpr`, `pacommander.dproj`: router executable entry and build settings.
- `README.md`: public contract for supported versions, aliases, usage modes, install locations.
- `.github/workflows/commit_test.yml`: CI guard for shell lint + live install/start validation.

## Coupled Changes Playbooks

### A) Add or change PAServer version mapping
Update all of:
1. `scripts/SetupLinux4Delphi.sh` alias map and `PASERVER_URL` entries.
2. `scripts/SetupLinux4Delphi.sh`'s `KNOWN_VERSIONS` array — add the new product version string here too. This is the single source of truth `LATEST_VERSION` (`sort -V | tail -1` over it) is computed from, which in turn drives the default `PARAM` value and the help text's `[DEFAULT]` marker (via `version_tag`). Forgetting this step leaves the default pointed at an old version even though the case branch exists.
3. Script help text (`--help`) — add a line with a `$(version_tag X.Y)` call so the `[DEFAULT]` marker can land on it automatically once it's newest.
4. `README.md` version matrix/alias descriptions.
5. No CI edit needed for routine version additions: `.github/workflows/commit_test.yml`'s `probe_urls` job picks up every new `PASERVER_URL` automatically, and `plan` always targets whatever is newest (via its own independent `grep`/`sort -V` over `PRODUCT="..."` lines — it does not read `KNOWN_VERSIONS`). Only touch the workflow file itself if the *mechanism* needs to change (e.g. how many versions get full install tests, or the guess-probing candidates).

Keep compiler aliases (`37.0`, `23.0`, etc.) mapping to latest point release, while explicit product aliases (`13.0`, `12.2`) stay exact.

### B) Implement or extend router mode in pacommander
Synchronize at minimum:
1. Router behavior in Delphi units rooted from `pacommander.dpr`.
2. Script bootstrap behavior in `scripts/SetupLinux4Delphi.sh` (what it installs/starts by default).
3. README usage/migration explanation (direct mode vs router mode).
4. CI checks for whichever mode is default and any compatibility path still promised.

### C) Change install/state layout
If layout changes for router mode, update together:
- Script output text and generated launcher behavior.
- README installation-location section.
- Router lookup logic for existing installs/state.

## Testing and Verification Guidance

Current automated checks are shell/install focused:
- `shellcheck scripts/SetupLinux4Delphi.sh`
- `bash -n scripts/SetupLinux4Delphi.sh`
- CI in `.github/workflows/commit_test.yml`:
  - `probe_urls` does a lightweight `HEAD` check against every hardcoded `PASERVER_URL` and fails if any have gone dead — cheap enough to run for the whole table, independently of the install jobs below.
  - `plan` finds the newest `PRODUCT="..."` version and also probes `try_guess_paserver_url` for the next minor/major version; if guessing finds a real, not-yet-listed URL, it's added to the test list and flagged via a workflow warning + summary (a prompt to add it explicitly, not an assertion that it's already covered).
  - Ubuntu 26.04 and RHEL 10 each run as a matrix over `plan`'s version list (normally just the latest version; two when guessing finds something newer): install, start `pa<version>.sh`, verify `pgrep paserver`.
  - Older explicit versions are covered only by the `probe_urls` reachability check, not a full install — full install/start testing is deliberately limited to the newest version(s) to keep CI light.

For pacommander router work, testing is mandatory before calling behavior stable. Validate at least:
1. **Version identification**: incoming connection metadata is parsed into the correct target PAServer version.
2. **Connection handoff**: router launches/reuses the correct backend PAServer and connects client traffic to it.
3. **Proxy routing**: bidirectional proxying works without protocol corruption, including disconnect/reconnect behavior.
4. **Missing-version path**: when target version is absent, install flow succeeds and then connection is routed.
5. **Port management**: backend PAServer free-port allocation avoids collisions while router remains on 64211.

There is no dedicated pacommander test project yet; add automated verification (unit/integration/CI command checks) as router implementation progresses.

## Practical Rules for Future Agents

- Prefer targeted edits in `scripts/SetupLinux4Delphi.sh`; keep package-manager logic readable.
- Do not modify `legacy/` for new behavior.
- Other tools run parts of `scripts/SetupLinux4Delphi.sh` directly. Keep the `case "$PARAM"` block, `KNOWN_VERSIONS`/`LATEST_VERSION`, and `try_guess_paserver_url()` extractable, and keep `--packages-only` working.
- Do not claim router behavior exists until implemented in pacommander sources.
- Preserve direct script mode unless a change explicitly removes compatibility and updates docs/CI in the same patch.
- For PAServer URL changes, verify against:
  - https://docwiki.embarcadero.com/RADStudio/en/Installing_the_Platform_Assistant_on_Linux

## Important Caveats / Open Items

- Router protocol detection details (how required PAServer version is inferred from inbound connection data) are not yet implemented/documented in source.
- `README.md` and script alias mapping can drift; always verify both when changing version support.