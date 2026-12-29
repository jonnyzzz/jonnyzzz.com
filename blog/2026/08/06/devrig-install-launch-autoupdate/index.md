# Install, Launch, Update: Shipping a CLI on Five Platforms — the devrig Approach

**Date:** August 06, 2026  
**Author:** Eugene Petrenko  
**Tags:** devrig, mcp-steroid, cli, jvm, kotlin, distribution, open-source, ai-agents, ai-coding

---

**TL;DR** — One pasted line installs the tool on five platforms, and after that it keeps itself current. Built
for `devrig`, a JVM CLI where the runtime is bigger than the program, but most of it applies to any CLI you
ship yourself. The narrative reads straight through; the fine print is folded, one block per section.
{: .notice}

![One pasted line installs devrig on five platforms; after that, update means running today's install script](https://jonnyzzz.com/images/posts/2026-08-06-devrig-install-hero.png)

Writing a command-line tool on the JVM is a pleasant afternoon. Kotlin, a `main`, a few subcommands,
`./gradlew installDist`, done.

Shipping it to a stranger is the hard part. That stranger is on Windows on ARM, or on a Mac that has never
had a JDK, or inside a container that turns out to be Alpine. They paste one line from your website, and
whatever happens next is your product's first impression. Three weeks later you ship an update, and every one
of those machines has to get there without you.

We hit this wall with [`devrig`][devrig-doc], the CLI that bridges AI Agents to IntelliJ-family IDEs in
[MCP Steroid][mcp-steroid]. Its [Level 3 write-up](https://jonnyzzz.com/blog/2026/06/02/devrig-mcp-steroid-level-3/)
opened its "cons" with *"JDK 25 is a hard requirement"* and asked, as open question #3, for a bundled JRE. What
it turned into is not a bundled JRE but a small distribution system — and the interesting part is how little of
it lives inside the product. Quoted scripts and paths are the **released** devrig, so you can `curl` them and
check the hashes against my directory names; where `main` has since moved on, I name the issue

* TOC
{:toc}

## The problem, stated properly

> Deliver a reusable JVM command-line tool to five platforms, with a runtime the user does not have,
> installed by one pasteable line, updatable without breaking a running copy, and reproducible enough
> that you can tell a security team exactly what got executed.

Concretely: `macos-arm64`, `linux-x64`, `linux-arm64`, `windows-x64`, `windows-arm64`. Two script languages
(POSIX `sh` and PowerShell), two archive formats, two JDK vendors, one binary. Every obvious answer is wrong
in a way you only discover on someone else's laptop.

* **Require a JDK on `PATH`.** Where 0.100 was, and it cost more support time than everything else combined:
  `JAVA_HOME` points at a forgotten JDK 17, the shell that launches an AI Agent has a different `PATH` than the
  one you tested in, and "install Java 25 first" is a hostile opening for a tool that sells *removing* setup.
* **Publish to Homebrew, apt, winget, Chocolatey, Scoop.** Wrong only as a *first* channel: five review
  processes, five release lags, versions that drift. Desirable second channel, not a viable first one.
* **Ask the network what to install, at install time.** Demos beautifully. Then GitHub's unauthenticated API
  rate-limits you to 60 requests per hour per IP and a whole office behind one NAT fails at once; a vendor
  changes a URL shape and every historical install line breaks retroactively; two users an hour apart get
  different versions. And nobody can say *what* a given install downloaded — a server you do not control
  decided that, at runtime.
* **Install over the previous version.** Overwriting leaves the tree half old and half new, and for an MCP
  server bridging an AI Agent to an IDE a copy is *always* running, so you just swapped its files underneath
  it. Rollback means re-downloading the old version, which you did not keep.
* **Put the update logic inside the binary.** The tempting one, and the expensive one: **your update logic
  ages with the oldest installed copy.** A machine on 0.99 updates using 0.99's updater; if that updater has a
  bug, predates an archive format you switched to, or hardcodes a URL you retired, it is stranded — the only
  code that could fix it is the code that is broken. You discover this exactly once, in public.

## The architecture

Our answer inverts the usual layering: the install script is a **generated, self-contained artifact**, not a
thin wrapper around a smart product, and the product's only job on the install path is to register its own
launcher. Four ideas carry the design:

1. **Resolve at build time, not install time.** Every URL and SHA-256 for every platform is computed in CI and
   baked into the script, which detects *your* platform and *your* tools but never asks a server what to
   install.
2. **Content-address everything.** Each artifact unpacks into `<kind>-<os>-<cpu>-<version>-<sha12>/`, so two
   versions cannot collide: installs are side-by-side and re-installs free.
3. **The binary owns its launcher.** The script never writes the thing on your `PATH`; it hands off to
   `devrig install devrig`, and the binary re-checks and repairs that launcher on *every* start.
4. **Update is install.** Upgrading is running the current install script, so upgrade logic is always the
   newest code, never the oldest.

Here is the whole system (click to zoom)

```mermaid
graph TB
    subgraph BUILD["① Build time — CI, per release"]
        VEND["Vendor metadata<br/>corretto.aws latest alias · Azul Metadata API<br/>GitHub Releases API"]
        MODEL[":installer-gen<br/>resolveAllJdks() → JdkModel<br/>url · sha256 · javaHome"]
        PGP["PgpVerifier<br/>detached vendor signature vs<br/>PINNED fingerprint"]
        GEN["InstallerGenerator<br/>install.sh.tmpl / install.ps1.tmpl<br/>+ generation-time validation"]
        WGEN[":website-gen<br/>reads VERSION + the release"]
        VEND --> MODEL
        PGP -.->|"fail-fast, incl. cache hits"| MODEL
        MODEL --> GEN
        GEN --> SCRIPTS["install.sh + install.ps1<br/>every URL + SHA-256 baked in"]
        WGEN --> VJSON["version.json"]
    end

    subgraph DIST["② Distribution"]
        SITE["devrig.dev — GitHub Pages<br/>deployed from the 'website' branch<br/>(lags main until the release exists)"]
        REL["GitHub Release<br/>devrig-&lt;version&gt;-&lt;hash&gt;.zip"]
        CDN["Vendor CDNs, never mirrored"]
        SCRIPTS --> SITE
        VJSON --> SITE
    end

    subgraph INSTALL["③ Install — one pasted line"]
        ONE["curl -fsSL https://devrig.dev/install.sh #124; sh<br/>irm https://devrig.dev/install.ps1 #124; iex"]
        PRE["preflight<br/>os/arch detect · musl reject · tools"]
        DL["download → SHA-256 verify → unpack verbatim"]
        CA["~/.mcp-steroid/binaries/<br/>&lt;kind&gt;-&lt;os&gt;-&lt;cpu&gt;-&lt;version&gt;-&lt;sha12&gt;/<br/>atomic promote · side-by-side"]
        HAND["devrig install devrig"]
        SITE --> ONE --> PRE --> DL --> CA --> HAND
        REL --> DL
        CDN --> DL
    end

    subgraph RUN["④ Every run"]
        SHIM["~/.mcp-steroid/bin/devrig<br/>pins DEVRIG_JAVA_HOME → exec install tree"]
        HEAL["ensureBinLauncher()<br/>repair if stale · never overwrite a newer one"]
        CHK["DevrigUpdateChecker + AutoUpdater<br/>GET version.json → promoted &gt; current?"]
        HAND --> SHIM
        SHIM --> HEAL
        SHIM --> CHK
    end

    VJSON -.->|"version-base"| CHK
    CHK -.->|"3–8 h tick: fetch today's script, exec it"| ONE

    style BUILD fill:#e1f5ff
    style DIST fill:#e8f5e9
    style INSTALL fill:#fff4e6
    style RUN fill:#f3e5f5
```

*Dense by design — **click it** to open full-screen (Esc closes).*

Now the parts, in that order. Each section is the idea; the fine print is folded underneath it.

## The JDK data model: resolved live, PGP-verified, nothing hand-pinned

[`resolveAllJdks(cache, http)`][f-jdkmodel] produces one `JdkArtifact` per platform, every field *computed*
from the live vendor source: **Amazon Corretto 25** for four platforms ([`CorrettoJdk.kt`][f-corretto]) and
**Azul Zulu 25** for `windows-arm64` ([`AzulJdk.kt`][f-azul]), the one platform Corretto does not publish.
The *major* version is pinned in source, the patch level is not — a pinned `25.0.4.7.1` is a lie that rots
quietly, and the generator's *output* is fully pinned anyway.

`javaHome` is the field that breaks naive implementations: every vendor lays out its archive differently, so it
cannot come from a convention. The model streams the archive entries and **takes the shallowest
`bin/java[.exe]`**, which is also proof against archives nesting a `jre/bin/java` inside.

Both vendors publish detached OpenPGP signatures, and the signing key **fingerprint is pinned in source** — the
key itself is fetched live over HTTPS, so the pin is what defeats a compromised key endpoint.
[`PgpVerifier`][f-pgp] is **fail-fast on every resolve, including cache hits**, because the cache directory is
shared and a cache is not a trust boundary.

<details markdown="1">
<summary><strong>Verification details</strong> — pinned fingerprints, cache rules, vendor layouts</summary>

```kotlin
const val CORRETTO_KEY_FINGERPRINT = "6dc3636dae534049c8b94623a122542ab04f24e3"
const val AZUL_KEY_FINGERPRINT     = "27bc0c8cb3d81623f59bdadcb1998361219bd9c9"
```

* [`PgpVerifier`][f-pgp] (BouncyCastle) checks Corretto's `<file>.sig` and Azul's `signature-binary`, insists
  on `PGPSignature.BINARY_DOCUMENT`, and on a mismatch refuses with *"possible compromised key endpoint"*.
* [`Cache.kt`][f-cache]: `downloadWithEtag` **fails the build if the host exposes no `ETag`**;
  `downloadVerifyingSha256` re-hashes on every return. Archives are cached, never extracted.
* Resolution: Corretto — `HEAD` the vendor `latest` alias, read the version from the resolved URL; Azul —
  Metadata API with `latest=true&release_status=ga`.
* Layouts `javaHome` must survive: `amazon-corretto-25.jdk/Contents/Home` (macOS), `jdk25.0.4_7` (Windows),
  `zulu25.36.15-ca-jdk25.0.4-win_aarch64` (Azul).

</details>

## The generator: a template, a table, and a refusal to guess

[`InstallerGenerator`][f-gen] renders two text templates ([`install.sh.tmpl`][f-shtmpl],
[`install.ps1.tmpl`][f-pstmpl]). The templates hold all the *logic*; the generator injects only the *data* —
version, devrig URL and SHA-256, the per-platform JDK table — and if any `@@PLACEHOLDER@@` survives rendering,
generation fails. The templates are the installer; the generator is 300 lines of validation around them, and
what matters is what it refuses to do: it demands **all five platforms or nothing**, **shell-safety-validates
every vendor-controlled string** before baking it into a script people run via `curl | sh`, **discovers** the
launcher path inside the zip instead of assuming it, and rejects **any non-ASCII byte** in its own output.

One seam pays for the whole test suite: `writeInstallerScripts(outDir, table, devrig, version)` is pure — no
network, no vendor lookups — so tests render a *real* installer from a *synthetic* model pointing at local
fixtures, in seconds instead of downloading 200 MB JDKs.

<details markdown="1">
<summary><strong>The four refusals, and how you test a shell script</strong></summary>

* **All five or nothing.** `validateScriptTable` requires exactly `ALL_PLATFORMS` — missing *and* extra
  platforms fail the build. **ASCII-only output**: any character ≥ 128 fails generation, because PowerShell 5.1
  misreads BOM-less UTF-8 and legacy consoles corrupt Unicode. A tidy `→` in a log message is not worth a
  broken install on Windows 10.
* **Shell-safety validation.** `requireShellSafe` rejects `'`, `"`, `` ` ``, `$`, `\` and ISO control
  characters in every URL, every `javaHome`, the devrig URL, both launcher subpaths and the version string —
  those values are baked verbatim into single-quoted shell literals, where any of them breaks out of the
  string. Today's vendor values are clean; the check exists so a vendor URL change or a crafted archive entry
  name cannot produce an injectable installer.
* **The launcher path in the zip is discovered.** The obvious guess is `devrig-<version>/bin/devrig`, but the
  real top directory carries the build hash — `devrig-0.101-40690055` — so `devrigLaunchers()` scans for
  `*/bin/devrig` and `*/bin/devrig.bat` and *asserts* they exist. The zip is resolved from the `v<version>`
  release, deliberately **not** `latest`.
* **Testing** a shell script needs a container and a seam, not a real machine: logic is hermetic off the pure
  render seam, behaviour runs in containers ([`InstallerBootstrapTest`][f-bootstraptest] — glibc Ubuntu
  end-to-end against an nginx side-car, a refusal on `alpine:3.21`), and PowerShell 5.1, the one thing you
  cannot fake, gets a `windows-latest` runner. The best line in the suite is the constant
  `INSTALLER_HOME_DIR = "/home/tester one"`, where every quoting bug dies for free.

</details>

## The generated script: what a good `curl | sh` looks like

The live one is [`https://devrig.dev/install.sh`][install-sh]: 207 lines, starting with a note that it is
generated. Every choice in it exists because something broke.

**The whole body is a function, invoked on the last line.**

```sh
main() {
  ...
}

main "$@"
```

`curl | sh` streams into a shell that executes as it reads, so a connection dropped at 60 % executes 60 % of
your installer — a half-configured machine with no error message. Wrapping everything in `main()` called at the
very end makes a truncated transfer a no-op: the highest-value line in the file.

**Preflight fails before it downloads.** An unsupported platform or a missing `sha256sum` stops the script
before it fetches 200 MB, and it never installs packages for you: a tool that `sudo`s during install has lost
the argument about trust before it starts.

**An atomic promote, and no lock.** Download to `.tmp.$$.…`, verify SHA-256, unpack into staging, then `mv`
the finished tree into its content-addressed name, so a reader only ever sees a complete tree. `promote_tree`
tolerates *losing* that move — two installers at once is not theoretical, an agent swarm does it routinely —
and since the target name comes from the archive's hash, whoever won unpacked the same archive, so "someone
beat me to it" is a success, not a conflict.

**Everything goes to stderr**, via one `log()` helper: `devrig` speaks MCP over stdio, and one stray byte on
stdout corrupts the protocol frame into an unexplained handshake failure. [`Main.kt`][f-main] takes the rule to
its conclusion and redirects stdout to stderr before arguments are parsed.

[`install.ps1`][install-ps1] comes from the same model, but it is not a translation: it needs no preflight
(`Invoke-WebRequest`, `Get-FileHash` and `Expand-Archive` are built in) and no `main()` wrapper, because
`irm | iex` parses the whole string before executing any of it.

<details markdown="1">
<summary><strong>Field notes from both twins</strong> — two user-facing bugs, three quiet ones, and musl</summary>

* **`$ProgressPreference`** ([#274][issue-274]) — the progress bar redraws on every byte read and every entry
  unpacked, turning a multi-hundred-MB download into a UI-bound crawl. Silenced, and because `irm | iex` runs
  in the *caller's* scope, the old value is saved and restored in a `finally`.
* **Architecture detection** ([#273][issue-273]) — `[RuntimeInformation]::OSArchitecture` does not exist on
  the .NET Framework 4.6.x shipped with base Windows 10, and under `Set-StrictMode -Version Latest` a missing
  property is a hard abort: a real user got *"OSArchitecture cannot be found on this object"*. The fix reads
  `PROCESSOR_ARCHITEW6432` first (WoW64 sets `PROCESSOR_ARCHITECTURE=x86` on 64-bit Windows but exposes the
  true arch there), then `PROCESSOR_ARCHITECTURE`, then the .NET property inside a `try`.
* Three quiet ones: **`Move-Item` nests** the source into an existing destination instead of failing, unlike
  POSIX `mv`, so the PowerShell promote detects and cleans it; TLS 1.2 is pinned via
  `[Net.ServicePointManager]::SecurityProtocol`, which 5.1 does not necessarily negotiate; and both scripts
  close the child's stdin (`< /dev/null`, `$null |`), because a subprocess that inherits the bootstrapping
  shell's stdin and decides to prompt hangs forever.
* On the `sh` side, `DEVRIG_OS` / `DEVRIG_CPU` override the `uname` detection, which is how tests drive every
  platform arm. MCP Steroid drives IntelliJ IDEs, which need glibc, so Alpine is not a platform we can serve:
  musl is caught three ways — `ldd --version`, `/lib/ld-musl-x86_64.so.1`, `/lib/ld-musl-aarch64.so.1` — and
  rejected *before any download*.

</details>

## Content-addressed, side-by-side installs

The on-disk layout does most of the work:

```
~/.mcp-steroid/
├── bin/
│   └── devrig                                    # the stable launcher on your PATH
└── binaries/
    ├── devrig-macos-arm64-0.101-a7c8cf0d16e2/    # <kind>-<os>-<cpu>-<version>-<sha12>
    │   └── devrig-0.101-40690055/bin/devrig      #   <- the zip's own top dir: version + git hash
    └── jdk-macos-arm64-0.101-614107ed76e9/
        └── amazon-corretto-25.jdk/Contents/Home
```

That `a7c8cf0d16e2` is the first 12 hex characters of the SHA-256 of the *downloaded archive* — the same value
that appears as `DEVRIG_SHA256` in the install script, so you can verify the claim from your own shell.

What the naming buys: the target directory existing *is* the "already installed" check, so re-running the
one-liner on a current machine touches the network only for the script; and 0.101 and 0.102 have different
names, so a new install cannot touch an old one, a running process keeps its files, and rollback is a path edit
rather than a download. The unpack is verbatim, which is why `javaHome` rides along in the baked table.

The honest cost: **nothing garbage-collects old versions.** Every upgrade leaves a full devrig tree and a full
JDK behind, and the 0.101 devrig zip alone is 237 MB, most of it the bundled IDE plugin.

<details markdown="1">
<summary><strong>The <code>0.101</code> in the JDK directory name is a bug, and we shipped it</strong></summary>

Both artifacts got stamped with the devrig release version, so a Corretto 25.0.4 tree ended up in a directory
labelled `0.101`. It survived review because there is a story you can tell about it — "the directory records
which release chose this JDK" — and that story is wrong: two consecutive releases pinning the *same* Corretto
build store it twice, and the name lies about its contents. [#362][issue-362] fixed it; each artifact now
carries its own vendor-native version, and an integration test pins a JDK version deliberately different from
the devrig version so the two can never silently re-merge. A plausible rationalization is the most expensive
kind of comment.

Two more soft spots: the already-installed check is *directory existence*, not content, so a tree a user edited
is trusted forever, where a sentinel file recording the full hash would fix it cheaply. And the scheme is **not
parseable by splitting on `-`**, since the version segment can itself contain a hyphen (`0.0.0-test`, in the
tests), so a garbage collector hits a parsing problem before a policy problem. The v7
[deployment spec][f-spec] designs the sweep and none of it is implemented.
[`HomePaths.kt`][f-homepaths] pins the layout and is deliberately not configurable.

</details>

## The handoff: the script does not write the launcher

The install script does **not** create `~/.mcp-steroid/bin/devrig`, does not touch `PATH`, does not edit shell
profiles. Its last real action is:

```sh
DEVRIG_JAVA_HOME="$jdk_home" "$launcher" install devrig \
    --install-script="$launcher" --jdk-home="$jdk_home" < /dev/null \
  || fail "'devrig install devrig' failed - the launcher could not register itself"
```

It runs the freshly-unpacked binary and asks *it* to register itself, under `DEVRIG_JAVA_HOME` — never by
setting the user's `JAVA_HOME`, so the user's environment is untouched. (0.101 still uses `JAVA_HOME`; the
contract below fixed it, and a test pins it.)

Why give up that responsibility? Because **the shape of the launcher is product knowledge, and it changes.**
Adding a pathing JAR to work around Windows' "input line is too long" limit changed what the launcher must
contain. Had the script owned it, the fix would have meant asking every existing user to re-run an installer.
Because the *binary* owns it, the fix shipped with the binary and applied itself on the next start.

What the installer must *not* do is a locked document — [`install-scripts-contract.md`][f-contract], titled
*"install devrig, register PATH — nothing else"*. Two prohibitions: never auto-register `devrig` with an AI
Agent, because that edits Claude's / Codex's / Gemini's own config files, state outside `~/.mcp-steroid`; and
never auto-install the MCP Steroid plugin into an IDE. Instead `devrig install devrig` **promotes** them, ending
by listing the commands you may run next. An installer that quietly rewires your tools turns a "download this
CLI" decision into a "modify my agents" decision you never made.

## The launcher, and self-healing on every start

`~/.mcp-steroid/bin/devrig` on my machine, in full:

```sh
#!/bin/sh
# devrig launcher — managed by the devrig binary. Writes nothing to stdout (MCP stdio channel).
# Pins the JDK devrig runs under via DEVRIG_JAVA_HOME (its supported runtime), then hands off to
# the install-tree devrig launcher.
DEVRIG_JAVA_HOME="/Users/jonnyzzz/.mcp-steroid/binaries/jdk-macos-arm64-0.101-614107ed76e9/amazon-corretto-25.jdk/Contents/Home"; export DEVRIG_JAVA_HOME
exec "/Users/jonnyzzz/.mcp-steroid/binaries/devrig-macos-arm64-0.101-a7c8cf0d16e2/devrig-0.101-40690055/bin/devrig" "$@"
```

Six lines, three of them comments — the entire user-facing surface of the installation. The JDK pin answers
"which Java does it run under?": not the user's `PATH`, not their `JAVA_HOME`, but the runtime it shipped with.
The three-line Windows peer `devrig.cmd` has the same shape and deliberately **no PowerShell at launch** — a
unit test asserts the string is absent, because paying PowerShell startup per agent call is the mistake the
first generation taught us not to make.

[`ensureBinLauncher()`][f-binlauncher] runs on **every** devrig start and makes sure of two things: that the
launcher points at devrig's *own* current install tree and the JDK it is *currently* running under — so it
self-heals if deleted, or stale after an upgrade — and that it is reachable on `PATH`.

**And here is what "rewrite on every start" gets wrong if you stop there.** Two versions coexist by design, so
the moment an *older* devrig starts — an agent holding a stale registration, a session that outlived an
upgrade — it would rewrite the launcher backwards and the newest install would lose. [#373][issue-373] is the
guard: the launcher carries its writer's version in a header line, and `shouldKeepNewerLauncher` refuses to
overwrite a launcher stamped strictly newer than the running build (SNAPSHOT counts as newest). Self-healing
without that check is not self-healing, it is a race — and it took shipping side-by-side installs to see it.
That one stable path is why agent registrations survive every upgrade untouched.

<details markdown="1">
<summary><strong>Launcher edge cases</strong> — the Windows peer, atomic writes, opt-outs</summary>

* `DEVRIG_JAVA_HOME` works because the build patches Gradle's own start-script templates in
  `startScripts.doLast`, injecting a `JAVA_HOME` override ahead of Gradle's "Determine the Java command"
  marker, under a `require(...)` that fails the build if Gradle ever moves that marker.
* After 0.101 the header on `main` gained `# devrig launcher version:` and `# devrig launcher source:` — the
  two machine-parseable lines [#373][issue-373] compares. A kept-newer launcher still gets its `+x` repaired.
* `PATH` reachability: on POSIX, symlink into the first `PATH` directory that is both writable and under
  `$HOME` — pure Java, no subprocess. On Windows, register the bin directory in the HKCU user `PATH`, gated by
  a `bin/.user-path-registered` marker; Windows needs a PowerShell helper for exactly one reason, that pure
  Java cannot *persist* a user `PATH` entry, only check membership.
* A real write stages to `<name>.new<pid>`, `chmod +x` *before* the move, then moves atomically; if that is
  blocked (Windows holding the launcher open) it renames the original to `<name>.old<pid>`, which NTFS permits
  on an open file, moves again, and deletes it. Crash leftovers are never swept: a stray `.old1234` is cheaper
  than a sweeper that could delete a live launcher.
* `DEVRIG_BIN_NO_AUTO_REGISTER` is an undocumented opt-out; self-registration defaults to *off* for `SNAPSHOT`
  builds so a dev build never clobbers a real launcher. The whole thing is best-effort — failing to heal must
  never take down `devrig mcp`. See [`InstallCommand.kt`][f-installcmd].

</details>

## Update: the updater that cannot age

`:website-gen` publishes a `version.json` next to the scripts. It is not a manifest:

```json
{"version-base":"0.101"}
```

One field — what version is promoted right now. [`DevrigUpdateChecker`][f-updatechecker] fetches it with a
cache-busting query and 10-second timeouts, and on a newer version writes to stderr *and* pushes an MCP
`notifications/message` so the agent sees it too. Any failure returns `null`, swallowed at debug level: an
update check must never be able to break a run.

Comparing versions deserved its own type. Comparing strings by prefix is how we got [#360][issue-360]: release
tags and CI tags were not mutually orderable, so either could look like an update to the other.
[`DevrigVersion`][f-version] is `Comparable` with two product rules — `SNAPSHOT` sorts above anything promoted,
and build metadata after the first `-` carries no precedence — and `isUpdateAvailable(current, promoted) =
promoted > current`, so a *downgrade* is not an update.

**And then the upgrade is: run the install script again.** Everything above is what makes that sentence
sufficient — the script is regenerated per release, so it carries the current URLs and hashes; installs are
content-addressed, so a new version lands beside the old one and the binary repoints its own launcher on first
start; and the script is idempotent, so running it when you are current prints `already installed` and
downloads nothing.

For 0.101 that is the whole story: `devrig` tells you, you re-run the line.
[`AutoUpdater`][f-autoupdater] is merged on `main` and **not in 0.101**, so install today and you get the
notify-only behaviour; the next release turns self-update on. Its shape is the reason this post exists:

```kotlin
val scriptUrl = if (isWin) "https://devrig.dev/install.ps1" else "https://devrig.dev/install.sh"
```

That is the entire update algorithm: download today's install script, run it, supervise it. No archive
handling in the binary, no URL construction, no hash table, no unpack logic, no launcher rewriting — **none of
the artifact knowledge that goes stale.** So the escape from "the updater ages with the oldest install" is not
to refuse to self-update, it is to leave nothing in the binary that *can* age: a machine that sat on 0.99 for a
year upgrades using today's ideas about archive formats and vendor URLs, because all 0.99 knows how to do is
fetch and exec.

The title oversells slightly, so let me undersell it: the binary still hardcodes the two script URLs, the OS
branch, the spawn and timeout behaviour, the marker protocol and the version semantics — a real aging surface,
just a small one that does not move when a vendor moves a URL.

<details markdown="1">
<summary><strong>What surrounds that one line</strong> — scheduling, six concurrent agents, supervision</summary>

* **Scheduling, and only where it is safe.** The active updater runs *only* in `devrig mcp` sessions: tick,
  then sleep `Random.nextLong(180, 481).minutes` — 3 to 8 hours, jittered so a fleet does not stampede the CDN.
  A short one-shot command keeps the passive notice and never spawns an installer: nobody's `devrig --version`
  should turn into a 200 MB download.
* **Multi-process coordination**, because on this machine six agents routinely each hold a `devrig mcp`.
  [`UpdateCoordination`][f-updatecoord] writes an `update-<pid>-version-<v>` marker under
  `~/.mcp-steroid/update/`, then **re-checks after announcing** and yields if a lower pid is also in progress.
  Lowest pid wins, losers exit silently, and an `updated-<v>` marker turns the tick into a restart notice, once
  per process. Marker GC is bounded below `min(current, promoted)`, so a session running *newer* than the
  promoted version — what a rollback looks like — cannot delete records older sessions still need.
* **Supervision.** The installer is spawned detached with a one-hour timeout and its own per-pid log file. On
  Windows it prefers `powershell.exe` by absolute System32 path, falling back to `powershell` or `pwsh`.
  Failures retry on the next tick forever, with **no retry cap** — too many transient root causes, and
  diagnosis belongs in the logs, not in a state machine.
* **Three ways off.** SNAPSHOT builds skip it entirely, and either `DEVRIG_NO_AUTO_UPDATE` or the
  launcher-write opt-out `DEVRIG_BIN_NO_AUTO_REGISTER` disables it. Design notes:
  [`devrig-auto-update.md`][f-autodoc].

</details>

## Distribution, and the release-ordering trap

The scripts and `version.json` are static files on GitHub Pages at [devrig.dev][devrig-site] — one canonical
host, with the older `mcp-steroid.jonnyzzz.com` 307-redirecting to it rather than serving a second copy.
Nothing generated is committed; the binaries live on the GitHub Release; the JDKs are never mirrored, so users
download them straight from the vendor.

The non-obvious component here is a *branch*. The site deploys from a long-lived `website` branch, **not**
`main`, and `website` can deliberately lag, because the script's content depends on a GitHub release that does
not exist until you publish it. Deploy from `main` and there is a window — minutes or days — where
`devrig.dev/install.sh` references a release tag that 404s, and every new user in that window gets a broken
install with no explanation. A deploy branch fast-forwarded *after* the release is published closes it.

<details markdown="1">
<summary><strong>The release order, and why each step waits on the one before</strong></summary>

1. Build the artifacts and **publish the GitHub release** for `v<version>`. Nothing about the website has
   moved, so the live site still describes the previous release, correctly.
2. **Generate** — `:installer-gen:generateInstaller` resolves the devrig zip *from that release*, which is why
   the release has to exist first, and the JDKs live from the vendors.
3. **Fast-forward `website` to `main`.** This is the deploy: the one-liner starts pointing at the new release
   in the same push that starts announcing it.
4. Only now does a `devrig` on someone's laptop see a new `version-base` and tell its user.

Between steps 1 and 3, `main` carries an install script for a release that does not exist yet and no user is
exposed to it — as long as nobody advances the branch by hand out of order, which is convention plus a
release-readiness check, not a permission.

</details>

## Trust: what is signed, and what is not

The honest summary is *HTTPS, plus generation-time vendor PGP, plus install-time SHA-256 — with the bootstrap
hop unauthenticated, the promoted-version field unsigned, and a worked-out design for closing both.* If you are
weighing this pattern for your own tool, that is the sentence to weigh.

The first gap is the bootstrap hop: the script you execute is whatever `devrig.dev` served, and it is not
signed — ask for `install.sh.asc` today and you get a 404. Everything downstream is only as strong as that,
because whoever can change the script can change the SHA-256s baked into it. That is the classic `curl | sh`
circularity: verifying a script before executing it requires something already trusted on the machine. The
second is `version.json`, unsigned and fetched on every run — until recently the worst a tampered one could do
was fake an update *notice*, and now it decides whether a script is downloaded and executed. Nothing pins a
*session* to a version either, so an update repoints the shared launcher and the next thing an agent launches
is the new binary, mid-task.

<details markdown="1">
<summary><strong>The chain hop by hop, and the design that closes it</strong></summary>

Two details the summary hides. The JDK hashes were earned by OpenPGP verification against pinned fingerprints,
which protects the release engineer and not the user: none of that evidence travels to the machine, so a user
cannot re-check it. And the devrig zip has **no signature at all** — its only credential is a hash written by
the same unsigned script, so the runtime we did not build gets stronger provenance than the binary we did.

**We solved this before, in the project's own prehistory.** The first generation
([`jonnyzzz/old-devrig-private`][old-devrig], still public) was Go, and fetched a `latest.json` with a `.sig`
verified natively against **two embedded SSH public keys** — one ed25519, one RSA-4096 — via
`golang.org/x/crypto/ssh`. Its bootstrap re-verified the binary's SHA-512 on *every* run, not just after
download.

The current design — v7 of [`devrig-deployment-spec.md`][f-spec], marked *"design ready for implementation"* —
resolves the circularity instead of ignoring it: a `version.properties` manifest, a
`version.properties.signatures` file holding **two ed25519 SSH signatures**, and an `allowed_signers` file
pinning both public keys — **two keys, two operators, two machines**, both of which must verify, so one
compromised laptop is not enough. **Verification is Java-only**: the shell wrapper *fetches and stores* the
signatures and never checks them, and the installed binary verifies on upgrade. That is the key move — the
initial install is trust-on-first-use over HTTPS, every later update is verified by code already installed and
already trusted, so you stop trying to bootstrap trust from a pipe. The manifest also carries a SHA per wrapper
script, so an upgrade can verify the *launchers*.

None of that ships today.

</details>

## What is not solved yet

The list I would want to read if I were evaluating this for my own project.

* **`version.json` is unsigned, and it now triggers code execution.** Top of the list: everything else here is
  inconvenience, this one is a trust gap auto-update promoted from theoretical to live. **The bootstrap hop is
  unauthenticated** for the same reason — design exists, implementation does not. And **no session pinning**:
  an update repoints the shared launcher under a running fleet.
* **No garbage collection, no uninstall, no rollback command, no health-checked activation.** Old trees
  accumulate forever; between the launcher, a `PATH` symlink, an HKCU `PATH` entry, marker files and agent
  registrations there is no supported way to remove any of it; and a release that unpacks cleanly but fails
  to *start* still becomes the launcher's target, with rollback meaning hand-edited paths.
* **No proxy or custom-CA story.** The one that bothers us most: the person we keep describing — corporate
  Windows box, no admin rights — is exactly the person behind a TLS-inspecting proxy. `curl` and
  `Invoke-WebRequest` pick some of that up from the environment by accident, and "by accident" is not a
  support answer.

<details markdown="1">
<summary><strong>Five more, in decreasing order of how much they would bother you</strong></summary>

* **The signing design stops at the happy path.** Rotation, revocation, recovery after a compromise,
  anti-replay for a signed-but-stale manifest, and a migration story for clients installed *before* a verifier
  exists are all unwritten — as are macOS notarization and Windows code-signing.
* **Vendor drift is only caught at release time.** The weekly "HEAD every URL and re-check the SHAs" job is in
  the design, not in `.github/workflows`. And because generation resolves live and the output is not committed,
  no retained record proves which coordinates a given release served — awkward for a post that opened by
  promising you could tell a security team exactly what got executed.
* **Known test gaps.** `requireShellSafe` — security-critical — has no test of its own, nothing exercises the
  `wget` fallback, and `windows-latest` is Server 2025 with a modern .NET, so the machine that actually broke
  in [#273][issue-273] is still not in CI.
* **No download retry or resume**, so a transfer that dies at 80 % is a re-run from zero on a 200 MB JDK. **One
  user per machine**, since `~/.mcp-steroid` is per-`$HOME`. And **two vendors, five platforms**: no Temurin, no
  GraalVM, no Intel macOS, no musl. All deliberate, and all a real "sorry" to real people.

One last warning from the old generation: its `IsUpdateAvailable()` returned `info.Version == thisVersion`, the
inverse of its own comment, so it announced an update precisely when you were current. Update paths need tests
more than cleverness.

</details>

Almost none of those sharp edges were found by design review. The Windows work exists because people ran
`irm | iex`, got an error message instead of a tool, and told us — distribution code is exactly where a second
and third reader pay for themselves, because the failure modes live on machines you do not own.

## Should this be its own open-source project?

The *reusable* part is genuinely small: the JDK data model, the generator with its generation-time validation,
the convention (content-addressed side-by-side installs under a fixed home, the *binary* owning the launcher,
"update" means "run the current install script"), and the test harness around the pure render seam. That is a
plausible *toolkit* — call it *ship-your-jvm-cli*. Not a library yet: the binary-side half is still welded to
this product, and extracting it means pluggable artifact coordinates, a configurable home — which conflicts
with the marker contract that made it fixed — and a finished signing story.

**I will spin this out as a separate open-source project if enough people want it.** That is the only thing
gating it — not the code, the demand. So if *ship-your-jvm-cli* is something you would actually use rather
than nod at, say so: a comment or a repost on [LinkedIn][linkedin] or [X][twitter] is the signal I am counting.

And one question I would genuinely like answered while I wait, because our answer is designed rather than
shipped: has anyone signed a `curl | sh` bootstrap properly, without shipping a package manager?

<details markdown="1">
<summary><strong>Where the code is</strong> — every file this post discusses, for humans and agents</summary>

All of it is in [jonnyzzz/mcp-steroid][mcp-steroid]. The vendor endpoints, regexes and API field names this
post deliberately does not transcribe are in these files:

* **JDK model and generator** (`installer-gen`) — [`JdkModel.kt`][f-jdkmodel], [`CorrettoJdk.kt`][f-corretto],
  [`AzulJdk.kt`][f-azul], [`PgpVerifier.kt`][f-pgp], [`Cache.kt`][f-cache],
  [`InstallerGenerator.kt`][f-gen], [`install.sh.tmpl`][f-shtmpl], [`install.ps1.tmpl`][f-pstmpl].
* **CLI side** (`npx-kt`) — [`BinLauncher.kt`][f-binlauncher], [`InstallCommand.kt`][f-installcmd],
  [`DevrigUpdateChecker.kt`][f-updatechecker], [`AutoUpdater.kt`][f-autoupdater], [`Main.kt`][f-main],
  [`DevrigVersion.kt`][f-version]; in `devrig-common` [`HomePaths.kt`][f-homepaths] (the layout) and
  [`UpdateCoordination.kt`][f-updatecoord] (the marker protocol).
* **Contracts and design** — [`install-scripts-contract.md`][f-contract] (locked),
  [`devrig-auto-update.md`][f-autodoc], and [`devrig-deployment-spec.md`][f-spec] v7 with the signing and GC
  work that is designed but unshipped.
* **Tests** — [`InstallerBootstrapTest.kt`][f-bootstraptest] is the one to read; hermetic:
  [`InstallerGeneratorTest`][f-gentest], [`JdkArtifactsTest`][f-jdktest], [`PgpVerifierTest`][f-pgptest],
  [`CacheTest`][f-cachetest]; Windows: [`InstallerPs1ExecutionTest`][f-ps1exectest],
  [`InstallerScriptTest`][f-scripttest].
* **Website generator** — `:website-gen`'s `generateWebsite` depends on `:installer-gen:generateInstaller` and
  writes `version.json`, `updatePlugins.xml`, `install.sh` and `install.ps1` into
  `website/build/generated-static`, which Hugo folds into the site root. The Pages workflow also rebuilds on
  `release: published`, because `updatePlugins.xml` needs the release's asset URL.
* **Prehistory** — [`jonnyzzz/old-devrig-private`][old-devrig], and the **live artifacts**
  [`install.sh`][install-sh], [`install.ps1`][install-ps1], [devrig.dev][devrig-site].

</details>

[mcp-steroid]: https://github.com/jonnyzzz/mcp-steroid
[devrig-site]: https://devrig.dev/
[devrig-doc]: https://mcp-steroid.jonnyzzz.com/docs/devrig/
[install-sh]: https://devrig.dev/install.sh
[install-ps1]: https://devrig.dev/install.ps1
[old-devrig]: https://github.com/jonnyzzz/old-devrig-private
[f-jdkmodel]: https://github.com/jonnyzzz/mcp-steroid/blob/main/installer-gen/src/main/kotlin/com/jonnyzzz/mcpSteroid/installer/JdkModel.kt
[f-corretto]: https://github.com/jonnyzzz/mcp-steroid/blob/main/installer-gen/src/main/kotlin/com/jonnyzzz/mcpSteroid/installer/CorrettoJdk.kt
[f-azul]: https://github.com/jonnyzzz/mcp-steroid/blob/main/installer-gen/src/main/kotlin/com/jonnyzzz/mcpSteroid/installer/AzulJdk.kt
[f-pgp]: https://github.com/jonnyzzz/mcp-steroid/blob/main/installer-gen/src/main/kotlin/com/jonnyzzz/mcpSteroid/installer/PgpVerifier.kt
[f-cache]: https://github.com/jonnyzzz/mcp-steroid/blob/main/installer-gen/src/main/kotlin/com/jonnyzzz/mcpSteroid/installer/Cache.kt
[f-gen]: https://github.com/jonnyzzz/mcp-steroid/blob/main/installer-gen/src/main/kotlin/com/jonnyzzz/mcpSteroid/installer/InstallerGenerator.kt
[f-shtmpl]: https://github.com/jonnyzzz/mcp-steroid/blob/main/installer-gen/src/main/resources/templates/install.sh.tmpl
[f-pstmpl]: https://github.com/jonnyzzz/mcp-steroid/blob/main/installer-gen/src/main/resources/templates/install.ps1.tmpl
[f-bootstraptest]: https://github.com/jonnyzzz/mcp-steroid/blob/main/installer-gen/src/installerIntegrationTest/kotlin/com/jonnyzzz/mcpSteroid/installer/tests/InstallerBootstrapTest.kt
[f-binlauncher]: https://github.com/jonnyzzz/mcp-steroid/blob/main/npx-kt/src/main/kotlin/com/jonnyzzz/mcpSteroid/devrig/BinLauncher.kt
[f-installcmd]: https://github.com/jonnyzzz/mcp-steroid/blob/main/npx-kt/src/main/kotlin/com/jonnyzzz/mcpSteroid/devrig/InstallCommand.kt
[f-updatechecker]: https://github.com/jonnyzzz/mcp-steroid/blob/main/npx-kt/src/main/kotlin/com/jonnyzzz/mcpSteroid/devrig/DevrigUpdateChecker.kt
[f-main]: https://github.com/jonnyzzz/mcp-steroid/blob/main/npx-kt/src/main/kotlin/com/jonnyzzz/mcpSteroid/devrig/Main.kt
[f-version]: https://github.com/jonnyzzz/mcp-steroid/blob/main/mcp-core/src/main/kotlin/com/jonnyzzz/mcpSteroid/util/text/DevrigVersion.kt
[f-homepaths]: https://github.com/jonnyzzz/mcp-steroid/blob/main/devrig-common/src/main/kotlin/com/jonnyzzz/mcpSteroid/devrig/HomePaths.kt
[f-updatecoord]: https://github.com/jonnyzzz/mcp-steroid/blob/main/devrig-common/src/main/kotlin/com/jonnyzzz/mcpSteroid/devrig/UpdateCoordination.kt
[f-gentest]: https://github.com/jonnyzzz/mcp-steroid/blob/main/installer-gen/src/test/kotlin/com/jonnyzzz/mcpSteroid/installer/InstallerGeneratorTest.kt
[f-jdktest]: https://github.com/jonnyzzz/mcp-steroid/blob/main/installer-gen/src/test/kotlin/com/jonnyzzz/mcpSteroid/installer/JdkArtifactsTest.kt
[f-pgptest]: https://github.com/jonnyzzz/mcp-steroid/blob/main/installer-gen/src/test/kotlin/com/jonnyzzz/mcpSteroid/installer/PgpVerifierTest.kt
[f-cachetest]: https://github.com/jonnyzzz/mcp-steroid/blob/main/installer-gen/src/test/kotlin/com/jonnyzzz/mcpSteroid/installer/CacheTest.kt
[f-ps1exectest]: https://github.com/jonnyzzz/mcp-steroid/blob/main/test-integration-agent-launch/src/test/kotlin/com/jonnyzzz/mcpSteroid/agentlaunch/InstallerPs1ExecutionTest.kt
[f-scripttest]: https://github.com/jonnyzzz/mcp-steroid/blob/main/test-integration-agent-launch/src/test/kotlin/com/jonnyzzz/mcpSteroid/agentlaunch/InstallerScriptTest.kt
[f-spec]: https://github.com/jonnyzzz/mcp-steroid/blob/main/docs/devrig-deployment-spec.md
[issue-273]: https://github.com/jonnyzzz/mcp-steroid/issues/273
[issue-274]: https://github.com/jonnyzzz/mcp-steroid/issues/274
[issue-360]: https://github.com/jonnyzzz/mcp-steroid/issues/360
[issue-362]: https://github.com/jonnyzzz/mcp-steroid/issues/362
[issue-373]: https://github.com/jonnyzzz/mcp-steroid/issues/373
[f-autoupdater]: https://github.com/jonnyzzz/mcp-steroid/blob/main/npx-kt/src/main/kotlin/com/jonnyzzz/mcpSteroid/devrig/AutoUpdater.kt
[f-contract]: https://github.com/jonnyzzz/mcp-steroid/blob/main/docs/install-scripts-contract.md
[f-autodoc]: https://github.com/jonnyzzz/mcp-steroid/blob/main/docs/updates-check/devrig-auto-update.md
[linkedin]: https://www.linkedin.com/in/jonnyzzz/
[twitter]: https://twitter.com/jonnyzzz
</content>