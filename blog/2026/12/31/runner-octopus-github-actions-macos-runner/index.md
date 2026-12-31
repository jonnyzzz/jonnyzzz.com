# Runner Octopus: GitHub Actions macOS Runner in Blood with a Fresh VM for Every Job

**Date:** December 31, 2026  
**Author:** Eugene Petrenko  
**Tags:** github-actions, macos, ci, blood, ai-coding, open-source

---

When my Mac is on, the macOS jobs of my GitHub repositories run on it. When it is off, they run on GitHub's own Macs.
After one line in each workflow, nobody switches anything by hand.

[Runner Octopus][repo] is a small menu bar app that does it, and it is written entirely in [Blood][blood]. Every job
gets a brand-new macOS virtual machine, cloned from a clean image and deleted after the job. The job code never runs on
the Mac itself

![Runner Octopus menu: the runner is on, macOS jobs of 4 repositories come here, a redvig build is running](https://jonnyzzz.com/images/posts/2026-12-31-runner-octopus-menu.png)

## Why My Own Mac

My repositories need macOS for real work. [redvig][redvig-post] ships binaries for macOS, and its end-to-end tests run
there. GitHub's Macs are fine, and free for public repositories. But in private repositories macOS minutes are the most
expensive ones, and an Apple Silicon Mac on my desk is idle most of the day.

The obvious answer is a self-hosted runner. The obvious answer is also a bad one for a public repository: a runner that
lives on my Mac runs whatever a job asks for, next to my files, my keys, and my VPN.

So the rules were set first:

- **A fresh VM for every job.** Each job gets a copy-on-write clone of a clean macOS image and a single-use runner
  registration. The VM is deleted when the job ends.
- **No way into the Mac.** The VM reaches the internet, and nothing else: not the Mac, not my home network, not
  Tailscale. [Tart][tart]'s softnet network does that by default, and the image check tests it. (There is a NAT
  option for jobs that need the local network, it opens exactly that.)
- **Only my runs.** A guard inside the VM kills any job that I did not start or approve. A pull request from a stranger
  waits for my approval before it is even queued.

## One Line in the Workflow

I wanted the workflows to stay as they were. The first idea: register my runner with GitHub's own label, `macos-15`.
GitHub accepts the label on a self-hosted runner. It does not route jobs by it. In my test, a `runs-on: macos-15` job
went to a GitHub-hosted Mac while my runner, with the same label, was online and idle.

So the workflow names its runner through a repository variable, with GitHub's Mac as the fallback:


```yaml
jobs:
  build:
    runs-on: ${{ fromJSON(vars.MACOS_RUNNER || '"macos-15"') }}
```


The app owns that variable. When the runner starts, it sets `MACOS_RUNNER` to the labels of its VMs in every repository
I chose. When I stop it, quit the app, or change its settings, it removes the variable, and new jobs go to GitHub's Macs
again. On my four repositories, the stop took 3 seconds. It never touches a value that somebody else set.

The proof was redvig. I started its CI by hand, with no change in redvig, and its macOS job went to a fresh VM on my
desk and passed.

There are honest limits. A job that was already queued for my Mac when it stopped waits for the Mac to come back. Only
the new jobs fall back. And if the Mac loses power without a clean stop, nobody removes the variable, so the new jobs
wait too, until the app starts again.

## Next: Signing, With the Keys Kept Out of the VM

A macOS app needs a Developer ID signature and Apple's notarization. The usual CI recipe imports the certificate from a
secret into a keychain on the build machine. In my setup that machine is the job's VM, and the job's code runs there.
Whatever the job can read, it can steal. So the keys will never enter a VM

The plan is the other way around. The keys stay in the keychain of my Mac. A job leaves its `.app`, `.pkg`, or `.dmg`
in the VM and waits. The app copies it out, signs it, sends it to Apple for notarization, staples the ticket, and puts
the result back for the job to upload.

That turns the app into a signing service, and the danger moves: now a job could get any code signed under my name. So
every request asks me first. A dialog from the menu bar shows the repository, the run, the tag, who started it, and the
SHA-256 of every file. Nothing gets signed without my click. It is not built yet, it is the next thing I am building.

## Written in Blood

There is no service to install. You start the app, the runner works. You quit it, the runner stops, and the jobs go
back to GitHub.

![Runner Octopus Settings: 1 or 2 VMs, CPU, memory, disk, network, repositories, allowed users](https://jonnyzzz.com/images/posts/2026-12-31-runner-octopus-settings.png)

In the settings I pick one or two VMs (two is Apple's limit per Mac), their size, the repositories, and the people whose
runs may use the Mac. The menu shows the running builds, and a click opens one on GitHub. The octopus has a dot: green
while it builds, gray when idle, red after a failed build.

All of it is [Blood][blood], the language of my [Blood plugin for IntelliJ][blood-post]. It started as a pile of shell
scripts and a launchd service. Now it is about 2,900 lines of Blood in one binary, and that binary is everything: the
menu bar app, the dispatcher that polls GitHub, each job slot that clones and starts a VM, the image updates, and the
Settings window. Apart from an install script, the only shell scripts left are the ones that run inside the VMs.

The menu talks to AppKit through Blood's Objective-C bridge, the Settings window is Blood's own UI toolkit, and the
GitHub client is Blood's HTTP package with TLS from AWS-LC. Every package comes from the Blood project, no third-party
package is used.

What I like most for this kind of tool is that a signature says what a function may touch. This is the code that sets
the repository variable:

```
pub fn route_here(gh: Gh, repo: str) -> bool needs { http.Client } fails { GhError } {
```

It may make HTTP calls, and that is all: it cannot read a file, start a process, or touch a VM. And the only failure it
can return is a GitHub error, so the caller has to decide what to do about that one. The function that draws the menu
has no `needs` at all, it cannot reach the network or the disk, which also makes it trivial to test. There are 19 tests,
they run with every build

I built it with an AI Agent, and Codex reviewed the code and the security model. Its findings were fixed before the
first release. The app is built, tested, and released on its own runner, in fresh VMs, of course.

## The 35-Second Lookup

I started with the macOS 27 image and lost hours to a strange failure. redvig's tests said "the server did not start".
The cause: in the VM, every lookup of a local name, the hostname or `127.0.0.1`, took 35 seconds, but only from binaries
built for macOS 27. Homebrew's tools are all built that way, the system Python was fast. Changing the DNS servers or
`/etc/hosts` did not help. I moved the jobs to macOS 15, where the same tests passed

A day later the stall seemed gone, and I had a neat theory: the VMs had moved from Tart's NAT network to softnet in the
meantime, and on softnet the lookups took 0.01 seconds. So the jobs went back to macOS 27. The theory was wrong. A fresh
VM is fast for its first half minute, and my softnet test was simply quick. A minute after boot, softnet stalls too.

The real cause is in the system log: `Local network access to query(...) policy 'pending'`. It is macOS's Local Network
Privacy. A program built for macOS 27 looks up a local name, and macOS wants to ask me whether it may use the local
network. Nobody can answer that dialog in a VM, so the lookup waits for 35 seconds. Root is exempt, but nothing else I
tried is: not a daemon, not Terminal, not SSH. Apple says this policy is not controlled by TCC or MDM.

So the jobs run macOS 15 again. It had a smaller problem of its own: a lookup of the VM's own `.local` name waited 5
seconds for an mDNS answer. That one `/etc/hosts` does fix. The image check now waits until the VM has been up for 90
seconds before it times a lookup.

## Try It

[Runner Octopus 0.3.0][release] is on GitHub, with the setup in the [README][repo]: two commands in the Terminal for
Tart, then the app's menu does the rest.

If you sign macOS apps in CI, how do you keep the keys today? Write me on LinkedIn or X, it shapes the signing part.

[repo]: https://github.com/jonnyzzz/github-runner-mac
[release]: https://github.com/jonnyzzz/github-runner-mac/releases/tag/v0.3.0
[tart]: https://github.com/openai/tart
[blood]: https://blood-lang.org
[blood-post]: https://jonnyzzz.com/blog/2026/12/24/blood-plugin-for-intellij/
[redvig-post]: https://jonnyzzz.com/blog/2026/12/29/redvig-faster-ai-agents-in-large-repositories/