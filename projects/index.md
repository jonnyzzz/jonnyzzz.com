# Projects

> Information on projects I do on free time

This is what I do in my free time, and some of it is now my work: I test IntelliJ plugins with AI Agents for teams, see [Services](https://jonnyzzz.com/services/). You may also check for my [contributions to open source](https://jonnyzzz.com/contrib) or [talks](https://jonnyzzz.com/talks). [GitHub](https://github.com/jonnyzzz) profile contains some experiments I work with.

![Driftle logo](https://jonnyzzz.com/images/driftle.svg)

## Driftle

I am changing a line of code. Is an AI Agent already changing it in another branch?

[Driftle](https://driftle.dev/) shows the two diffs side by side. Connect a public GitHub repository to compare open pull requests, browse branches and commits, or replay a day or a week of activity. Try the demo to see how I want this to work for uncommitted changes across Git worktrees too.

The Git command and MCP server let an AI Agent check a range of lines against open pull requests and ask Git if two local commits will merge.

[Try Driftle](https://driftle.dev/) · [GitHub](https://github.com/jonnyzzz/driftle) · [Blog Post](https://jonnyzzz.com/blog/2026/12/23/driftle/) · [Sponsor](https://github.com/sponsors/jonnyzzz)

Tags: [driftle](https://jonnyzzz.com/tags/#driftle), [git](https://jonnyzzz.com/tags/#git), [ai-agents](https://jonnyzzz.com/tags/#ai-agents), [mcp](https://jonnyzzz.com/tags/#mcp)

![Rattle and AnTT logo](https://jonnyzzz.com/images/rattle-antt-logo.png)

## Rattle and AnTT

A plugin for IntelliJ IDEA, Android Studio, and other IntelliJ-based IDEs that supports [Rattle](https://github.com/anthropics/rattle), a Rust-like language from Anthropic where functions carry contracts and proofs, and AnTT, the language these are written in

One click leads from a function to its proof and back. Go to Declaration, Find Usages, and Rename work across code, specs, and proofs. Quick Documentation shows the whole contract, and typing `\to` gives you `→`.

It is an unofficial open-source plugin.

[Rattle and AnTT plugin demo](https://www.youtube.com/embed/Q4tq-J0325A)

[![A Rattle function on the left, and its proof in AnTT on the right](https://jonnyzzz.com/images/posts/2026-12-22-rattle-proof.png)](https://jonnyzzz.com/images/posts/2026-12-22-rattle-proof.png)
We plan to turn the plugin into a standalone IDE for Rattle at [ratchet-ide.dev](https://ratchet-ide.dev/). Would you use it? [Vote with a 👍 on GitHub issue #4](https://github.com/jonnyzzz/ij-rattle/issues/4)

[GitHub](https://github.com/jonnyzzz/ij-rattle) · [JetBrains Marketplace](https://plugins.jetbrains.com/plugin/37607-rattle-and-antt/) · [GitHub Releases](https://github.com/jonnyzzz/ij-rattle/releases) · [Blog Post](https://jonnyzzz.com/blog/2026/12/22/rattle-plugin-for-intellij/) Tags: [rattle](https://jonnyzzz.com/tags/#rattle), [intellij](https://jonnyzzz.com/tags/#intellij), [plugin-development](https://jonnyzzz.com/tags/#plugin-development), [open-source](https://jonnyzzz.com/tags/#open-source)

![Blood Language plugin logo](https://jonnyzzz.com/images/blood-logo.svg)

## Blood Language

A plugin for IntelliJ IDEA, Android Studio, and other IntelliJ-based IDEs that supports [Blood](https://blood-lang.org), an open-source systems language from Anomaly with typed failures, services and contracts.

It runs your own `blood check` when you open or save a file, and shows the compiler’s errors in the editor. Completion, Go to Declaration, and Find Usages know the standard library of the Blood you have installed. Icons in the gutter run `main` and tests

It is an unofficial open-source plugin.

[Blood Language plugin demo](https://www.youtube.com/embed/CSk2-cTvmlk)

[![An error of the Blood compiler in the editor: expected u64, found str](https://jonnyzzz.com/images/posts/2026-12-24-blood-errors.png)](https://jonnyzzz.com/images/posts/2026-12-24-blood-errors.png)
[GitHub](https://github.com/jonnyzzz/ij-blood) · [JetBrains Marketplace](https://plugins.jetbrains.com/plugin/37676-blood-language/) · [GitHub Releases](https://github.com/jonnyzzz/ij-blood/releases) · [Video](https://youtu.be/CSk2-cTvmlk) · [Blog Post](https://jonnyzzz.com/blog/2026/12/24/blood-plugin-for-intellij/) Tags: [blood](https://jonnyzzz.com/tags/#blood), [intellij](https://jonnyzzz.com/tags/#intellij), [plugin-development](https://jonnyzzz.com/tags/#plugin-development), [open-source](https://jonnyzzz.com/tags/#open-source)

![redvig logo](https://jonnyzzz.com/images/redvig-logo.png)

## redvig

Who calls this function? redvig makes AI Agents faster in large repositories. It answers such a question with one command from an index of your repository, and shows the function around each call.

It searches text, declarations, uses, and code patterns. The index is memory-mapped and checked against the disk before every answer. On a Mac, with the index built, redvig 0.11.1 finds a name in the 298,191 files of intellij-community in 31 ms, ripgrep needs 3.5 s ([benchmarks](https://redvig.dev/benchmarks/), losses included). A new Git worktree reuses the matching parts of an index of the same repository, so it starts fast too

One binary is both the command and the MCP server. It works with the AI Agent and the model you already have. It is free for personal use and is built on an open-source core. For companies there is a [paid pilot](https://jonnyzzz.com/services/#services-redvig), and a shared index is in development.

[Homepage](https://redvig.dev/) · [GitHub](https://github.com/jonnyzzz/redvig) · [Blog Post](https://jonnyzzz.com/blog/2026/12/29/redvig-faster-ai-agents-in-large-repositories/) · [poc@redvig.dev](mailto:poc@redvig.dev) Tags: [redvig](https://jonnyzzz.com/tags/#redvig), [devrig](https://jonnyzzz.com/tags/#devrig), [mcp-steroid](https://jonnyzzz.com/tags/#mcp-steroid), [mcp](https://jonnyzzz.com/tags/#mcp), [ai-agents](https://jonnyzzz.com/tags/#ai-agents), [ai-coding](https://jonnyzzz.com/tags/#ai-coding)

![redvig logo](https://jonnyzzz.com/images/redvig-logo.png)

## IntelliJ Plugin Testing with AI Agents

Your plugin runs in a real JetBrains IDE in a Docker container with Xvfb, configured through the IntelliJ APIs. Claude Code, Codex, or Gemini drives it through your scenarios

Every run records a video, screenshots, the agent tool calls, and the IDE logs, plus a thread dump when the IDE hangs. It covers 12 IDE products, and the same plugin binary is checked on newer releases and EAP builds together with the Plugin Verifier. The report is computed from the run data, so failures stay in it. Runs are on Linux by default, macOS and Windows are on request.

There are three ways to use it:

* **Free** – watch the [videos](https://www.youtube.com/playlist?list=PLitZWClhc4Qgz3w8qrtctMR_lpIc81n0f) and take the [code](https://github.com/jonnyzzz/mcp-steroid/tree/main/test-integration), built to measure devrig
* **As a service** – I run your scenarios
* **Consulting** – I help you build it in your CI

[Services](https://jonnyzzz.com/services/) · [Plugin Testing](https://redvig.dev/plugin-testing/) · [poc@redvig.dev](mailto:poc@redvig.dev) Tags: [ai-agents](https://jonnyzzz.com/tags/#ai-agents), [intellij](https://jonnyzzz.com/tags/#intellij), [plugin-development](https://jonnyzzz.com/tags/#plugin-development)

![MCP Steroid logo](https://jonnyzzz.com/images/mcp-steroid-logo.png)

## MCP Steroid

An IntelliJ MCP server that lets AI Agents run Kotlin code inside the IDE, with vision, OCR, and human review gates. The server exposes the full IntelliJ platform: PSI for code understanding, refactorings, inspections, and project model queries.

Agents submit Kotlin scripts via `steroid_execute_code`, and a review gate allows human approval before execution. Vision tools capture screenshots with component trees and OCR, enabling agents to click what they see.

devrig, the CLI of MCP Steroid, published measured runs comparing IDE-backed and shell-only agents, [failures included](https://devrig.dev/docs/experiment-findings/).

[MCP Steroid demo](https://www.youtube.com/embed/dz95tSD9Z-c)

[Homepage](https://mcp-steroid.jonnyzzz.com/) · [GitHub](https://github.com/jonnyzzz/mcp-steroid) Tags: [mcp](https://jonnyzzz.com/tags/#mcp), [mcp-steroid](https://jonnyzzz.com/tags/#mcp-steroid), [devrig](https://jonnyzzz.com/tags/#devrig), [intellij](https://jonnyzzz.com/tags/#intellij), [ai-coding](https://jonnyzzz.com/tags/#ai-coding)

![run-agent.sh logo](https://jonnyzzz.com/images/run-agent-logo.png)

## run-agent.sh

A multi-agent AI orchestration framework for software development. Launch dozens of AI Agents (Claude, Codex, Gemini) in parallel – research, implementation, review, testing, and debugging agents all working on the same codebase simultaneously.

The framework is two files: `run-agent.sh` (a unified runner with full isolation and traceability) and `THE_PROMPT_v5.md` (a 13-stage orchestration workflow with 7 agent roles). Agents coordinate through `MESSAGE-BUS.md`, a file-based append-only trace log. Every run is captured: prompts, stdout/stderr, PIDs, exit codes.

Designed to work outside your project sources – the orchestration lives in its own directory, your codebase stays clean.

[Homepage](https://run-agent.jonnyzzz.com/) · [GitHub](https://github.com/jonnyzzz/run-agent) · [Blog Post](https://jonnyzzz.com/blog/2026/02/06/run-agent-multi-agent-orchestration/) Tags: [ai-agents](https://jonnyzzz.com/tags/#ai-agents), [ai-coding](https://jonnyzzz.com/tags/#ai-coding), [orchestration](https://jonnyzzz.com/tags/#orchestration), [dev-tools](https://jonnyzzz.com/tags/#dev-tools)

## Russian Loto with AI Voices

A fast prototype of a Russian Loto (Bingo) game announcer with 12 AI-generated celebrity voices. It started as a quick AI experiment and turned into great family fun. Each character has a unique personality and tells jokes for every number from 1-90.

The game uses Qwen3-TTS VoiceDesign to generate native Russian voices from text descriptions on a local Mac, which makes iteration fast with no voice samples. Characters include Brezhnev (Soviet leader gravitas), Monetochka (Gen-Z indie pop), Korol i Shut (punk rock horror), Vysotsky (legendary bard), and more.

Features:

* 12 distinct Russian celebrity voice personalities
* Character-specific jokes for all 90 numbers
* Noise detection with exponential backoff (waits for quiet room)
* Runs locally on Apple Silicon with MPS GPU acceleration
* VoiceDesign model generates voices from text descriptions

[GitHub](https://github.com/jonnyzzz/jonnyzzz-loto) · [Blog Post](https://jonnyzzz.com/blog/2026/02/01/russian-loto-ai-voices/) Tags: [ai](https://jonnyzzz.com/tags/#ai), [tts](https://jonnyzzz.com/tags/#tts), [python](https://jonnyzzz.com/tags/#python), [qwen](https://jonnyzzz.com/tags/#qwen)

## Plugin Hot Reload

Hot reload IntelliJ plugins over HTTP without restarting the IDE. Upload a plugin ZIP to a local endpoint, and it unloads the old version, replaces files on disk, and loads the new descriptor—all while the IDE keeps running.

The plugin writes a discovery marker with a bearer token on startup. A Gradle task scans these markers and pushes new builds to running IDEs automatically, cutting the edit-compile-test cycle from minutes to seconds.

[GitHub](https://github.com/jonnyzzz/intellij-plugin-hot-reload) Tags: [intellij](https://jonnyzzz.com/tags/#intellij), [plugin-development](https://jonnyzzz.com/tags/#plugin-development), [hot-reload](https://jonnyzzz.com/tags/#hot-reload)

## Roomtone

A tiny, self-hosted single-room call service with WebSocket control and WebRTC signaling. One room, one URL, no meeting sprawl. Designed for homelab use.

The server keeps in-memory room state and speaks WebSocket for join, leave, and signaling. A Telegram bot issues time-limited, RSA-signed JWT invite links for access control. Two media paths are supported: real-time WebRTC and WebSocket relay using MediaRecorder.

[GitHub](https://github.com/jonnyzzz/roomtone) Tags: [roomtone](https://jonnyzzz.com/tags/#roomtone), [webrtc](https://jonnyzzz.com/tags/#webrtc), [self-hosting](https://jonnyzzz.com/tags/#self-hosting)

## Stevedore

A lightweight GitOps-style deployment loop for Docker Compose on a single host. Push code to GitHub, and your Raspberry Pi updates itself. No CI pipelines to configure, no complex Terraform state to manage.

The daemon polls enabled deployments for changes and runs `docker compose up -d --build`. It handles failed builds gracefully, manages secrets in an encrypted SQLCipher database, and can update itself. Designed for the “fork first” philosophy—your infrastructure, your control.

**Stevedore DynDNS** is a companion service that keeps DNS, HTTPS, and routing in sync. It updates Cloudflare DNS when your IP changes, obtains wildcard certificates via Caddy, and routes subdomains to internal services automatically.

[Stevedore GitHub](https://github.com/jonnyzzz/stevedore) · [DynDNS GitHub](https://github.com/jonnyzzz/stevedore-dyndns) Tags: [stevedore](https://jonnyzzz.com/tags/#stevedore), [gitops](https://jonnyzzz.com/tags/#gitops), [raspberry-pi](https://jonnyzzz.com/tags/#raspberry-pi), [docker](https://jonnyzzz.com/tags/#docker), [dyndns](https://jonnyzzz.com/tags/#dyndns)

## OAuth2-bro

OAuth2 server implementation with implicit authentication and authorization.

The main use case for this authentication server is to establish **implicit** authentication of users, to allow more seamless integration with corporate authentication and authorization systems.

Eugene is focused on establishing management, security, and governance of AI and Developer Tools at a scale of companies. His main focus is on [JetBrains IDE Services](https://jetbrains.com/ide-services), and this server is created to support customers’ requests.

The naming comes from 1984’s Big Brother story. I need your use-cases to extend the tool!

[GitHub](https://github.com/jonnyzzz/oauth2-bro)

## IDE Wrapper

A command-line tool that helps download, install, manage, and configure IDE and development environments for your project. Inspired by the simplicity of Gradle and Maven wrappers, this tool enables a straightforward setup for both new and experienced contributors — simply include the binary and a config file in your repository, and you’re good to go!

I need your contributions or use-cases!

[GitHub](https://github.com/jonnyzzz/ide-wrapper)

## Gradle Lib Sources

A work-in-progress plugin for IntelliJ to allow attaching library and sources to gradle project imports. This is essential for non-maven dependencies, for example, IntelliJ SDK.

[GitHub](https://github.com/jonnyzzz/gradle-lib-with-sources)

## Instrumentation Framework

A work-in-progress instrumentation java agent with ByteBuddy and Gradle. A utility project that helps to record a set of method calls to a given object or interface into a file.

[GitHub](https://github.com/jonnyzzz/mplay)

## Kotlin/Native Clipboard

This tool converts a screenshot image from a clipboard (use CMD+SHIFT+4 on macOS to capture one) into a base64 URI for easier embedding into HTML or Markdown pages.

The project is fully written in Kotlin/Native. It uses the macOS Objective-C API to access the clipboard. It statically links with the `libpng` C library to load and process a PNG file.

[GitHub](https://github.com/jonnyzzz/kotlin-native-clipboard)

## Kotlin/Native Project Template

Setting up Kotlin/Native project in Gradle Kotlin DSL with the Kotlin Multiplatform plugin. The repository contains the set of helpful templates to kickstart your Kotlin/Native journey. Check out repository branches to find the best suitable template to what you need

[GitHub](https://github.com/jonnyzzz/kotlin-native-mpp-template)

## Kotlin Fractals

I started that project as a demo for my [Multiplatform Kotlin in 42 minutes](https://slideslive.com/38908254/multiplatform-kotlin-in-42-minutes) talk. It demonstrates a Multiplatform project with Kotlin. I use the same Kotlin code and compile it to JavaScript, JVM and Native. The resulting app looks nice and useful. I think to host it somewhere and/or to and Android and iOS companion apps too.

Sources: [GitHub](https://github.com/jonnyzzz/kotlin-fractals) Slides: [Slides](https://docs.google.com/presentation/d/1OXoOGdUaCO2gDYPrDzP5NcXyZ3mpT5Vp6_zWgSZYITQ/edit#slide=id.p)

## Java9c

Migration to Java 9 Modules or [jigsaw](http://openjdk.java.net/projects/jigsaw) is what everyone of us will be doing, eventually. Currently, there is a split package problem: it is not allowed to have the same package in several modules (aka .jars), no matter if the package is public or not.

`java9c` is a plugin for Gradle, that helps to detect possible conflicting packages.

Sources: [GitHub](https://github.com/jonnyzzz/gradle-java9c)
 Tags: [java9c](https://jonnyzzz.com/tags/#java9c)

## The DSL Way

There is a alternative way to add a support for a language to an IDE *wihtout* writing any IDE specific code or a plugin. The idea is to back and forth project an unsupported language to some supported language by an IDE. All IDE features and refactorings are projected too. See more read a detailed description in the main [post](https://jonnyzzz.com/blog/2016/03/08/gradle-for-dsl/).

Tags: [the-dsl-way](https://jonnyzzz.com/tags/#the-dsl-way)

## TeamCity2XML

Experimental project to create a DSL with Kotlin, as well as a tool to generate a DSL code from a given input data. The DSL is created to preserve identical map, so that a generated DSL produces exactly same input data as it was used as input. Thanks to the property, the toolset can be used to refactor an input data with the help of Kotlin, DSL, and IDEs. The Gradle plugin is created to simplify usages of the toolset.

Sources: [TeamCity2DSL](https://github.com/jonnyzzz/TeamCity2DSL)
 Tags: [teamcity2dsl](https://jonnyzzz.com/tags/#teamcity2dsl)

## Classes Versions Checker

A tiny java utility to make sure a project was compiled to the right [java class versions](https://en.wikipedia.org/wiki/Java_class_file). It scans application folder/.jar recursively into archives and generated easy-to-understand reports.

Sources: [https://github.com/jonnyzzz/ClassesVersionChecker](https://github.com/jonnyzzz/ClassesVersionChecker)

## Kotlin XML

DSLs are nice to develop with Kotlin. I created a tiny DSL for XML generation. Next I did a DSL-styled XML data binding in Kotlin.

Sources: [https://github.com/jonnyzzz/kotlin.xml.bind](https://github.com/jonnyzzz/kotlin.xml.bind), [https://github.com/jonnyzzz/kotlin.xml.dsl](https://github.com/jonnyzzz/kotlin.xml.dsl)
 Tags: [kotlin-xml-bind](https://jonnyzzz.com/tags/#kotlin-xml-bind)

## TeamCity Book Review

I was in charge of reviewing the [Learning Continuous Integration with TeamCity](https://www.packtpub.com/web-development/learning-continuous-integration-teamcity-raw) book about JetBrains TeamCity, back in 2014

## TeamCity.GitHub

GitHub status API published for TeamCity. Nowadays TeamCity team created [Commit Status Publisher](https://confluence.jetbrains.com/display/TW/Commit+Status+Publisher) plugin with nearly same functions

Sources: [https://github.com/jonnyzzz/TeamCity.GitHub](https://github.com/jonnyzzz/TeamCity.GitHub)
 Tags: [teamcity-github](https://jonnyzzz.com/tags/#teamcity-github)

## TeamCity.Node

Probably the first plugin for TeamCity done in [Kotlin](https://kotlinlang.org). A runners set for TeamCity to support Node.js stack builds. Provides Node.js, NPM, Grunt, Gulp, PhantomJS builds.

Sources: [https://github.com/jonnyzzz/TeamCity.Node](https://github.com/jonnyzzz/TeamCity.Node)
 Tags: [teamcity-node](https://jonnyzzz.com/tags/#teamcity-node)

## TeamCity.Kotlin

Do you use IntelliJ IDEA projects with [Kotlin](https://kotlinlang.org)? I did. So this is a meta-runner for TeamCity to configure TeamCity’s IntelliJ IDEA Project Runner to compile your Kotlin project with specified Kotlin compiler version.

There is also an example build configurations to implement mirroring of Kotlin builds on your local TeamCity server.

Sources: [https://github.com/jonnyzzz/Kotlin.TeamCity](https://github.com/jonnyzzz/Kotlin.TeamCity)

## TeamCity.Virtual

Do you like your build to run in container or VM? This plugin provides build runners for TeamCity to have your build step running in [Docker](https://www.docker.com) container or in [Vagrant](https://www.vagrantup.com) box. We adopted running CI builds in Docker with the help of TeamCity.Virtual plugin.

Sources: [https://github.com/jonnyzzz/TeamCity.Virtual](https://github.com/jonnyzzz/TeamCity.Virtual)
 Tags: [teamcity-virtual](https://jonnyzzz.com/tags/#teamcity-virtual)

## TeamCity.AntMessages

A set of Ant tasks to generate [Service Messages](https://confluence.jetbrains.com/display/TCD9/Build+Script+Interaction+with+TeamCity) for TeamCity. Builds with Gradle and proguard, depends on TeamCity Open API. Thanks to proguard the package is only a few KBs.

Sources: [https://github.com/jonnyzzz/TeamCity.AntMessages](https://github.com/jonnyzzz/TeamCity.AntMessages)
 Tags: [teamcity-antmessages](https://jonnyzzz.com/tags/#teamcity-antmessages), [servicemessage](https://jonnyzzz.com/tags/#servicemessage)

## TeamCity.Meta

Do you like [meta-runners](https://confluence.jetbrains.com/display/TCD9/Working+with+Meta-Runner) in TeamCity? This extension is designed to allow a one-click install of new meta-runners from public repository. Done in [Kotlin](https://kotlinlang.org).

Sources: [https://github.com/jonnyzzz/TeamCity.Meta](https://github.com/jonnyzzz/TeamCity.Meta)

## IDEA.Dependencies

Do you have dependencies between modules in IntelliJ IDEA project that can be removed without any errors? I was needed to solve this task on-and-on during some refactorings. To make things easier the plugin for IntelliJ IDEA was created.

Sources: [https://github.com/jonnyzzz/IDEA.Dependencies](https://github.com/jonnyzzz/IDEA.Dependencies)
 Tags: [idea-dependencies](https://jonnyzzz.com/tags/#idea-dependencies)

## Named Java Frames

In a normal java thread dump you see calls stack. But you do not see anything else. For example, you cannot know what project, repository or other context was around the stack. For my projects it was vital to know the context for each thread. Thread names did not play well for it. The library solves it via tiny classes generation.

Sources: [https://github.com/jonnyzzz/named-java-frames](https://github.com/jonnyzzz/named-java-frames)
 Tags: [named-stack-frames](https://jonnyzzz.com/tags/#named-stack-frames)

## TeamCity.PluginTemplate

This is mostly to simplest way to create IntelliJ IDEA project for new TeamCity plugin unless you use something from [Documentation](https://confluence.jetbrains.com/display/TCD9/Developing+TeamCity+Plugins)

What’s included is a sample IntelliJ IDEA project where your plugin .jsp files will be green as well as Spring Framework configuration files (of course if you are on IntelliJ IDEA Ultimate).

Sources: [https://github.com/jonnyzzz/TeamCity.PluginTemplate](https://github.com/jonnyzzz/TeamCity.PluginTemplate)
 Tags: [teamcity-plugintemplate](https://jonnyzzz.com/tags/#teamcity-plugintemplate)

## Android Battery Tweet

I was wondering to create an application for Google Play and Android. The idea was to have an application that make a phone scream loudly when battery is about to discharge. I was a twitter mega-fun that time, so I made the app to post on Twitter to notify everyone a phone is about to discharge.

You may still try it on [Google Play](https://play.google.com/store/apps/details?id=com.jonnyzzz.android.battery)

Tags: [battery-tweet](https://jonnyzzz.com/tags/#battery-tweet)

## AudioBroadcastr

I was using Windows that time and Spotify. I also had Pioneer audio AV-receiver connected to home network. I wanted to listen Spotify via it. So the goal was to capture all playing sounds from by PC and stream it to the AV-receiver.

I created a tiny (and ugly) HTTP server, found the way to force AV-receover to play an HTTP .mp3 stream form my server. Made use of .mp3 library to encode what-u-head sound stream into an .mp3 stream. Found a way to capture what-u-hear audio stream on Windows. Made a commandline utility out of it. That is a hackathon quality project that solved my need.

It turned out I used it only a few times, quite soon I switched to Mac OS X and started using Air Play for that.

Sources: [https://github.com/jonnyzzz/AudioBroadcastr](https://github.com/jonnyzzz/AudioBroadcastr)

## TeamCity NuGet Support

At the very beginning at JetBrains we decided to try implementing the initial support of NuGet for TeamCity. The project was made under Apache 2.0 license and soon was included into standard TeamCity package. I was supporting and developing the project from the beginning. Currently TeamCity team is supporting it.

Source: https://github.com/JetBrains/teamcity-nuget-support
 Tags: [nuget](https://jonnyzzz.com/tags/#nuget)

## TeamCity.ServiceMessages

Open-source .NET library to generate Service Messages for TeamCity. Available in NuGet

Source: [https://github.com/JetBrains/TeamCity.ServiceMessages](https://github.com/JetBrains/TeamCity.ServiceMessages)
 Tags: [teamcity-servicemessages](https://jonnyzzz.com/tags/#teamcity-servicemessages), [servicemessage](https://jonnyzzz.com/tags/#servicemessage)

## Traffic Lights Controlling

I did hacks on hardware with my friends. We used Arduino to create a USB device that controlled our transistor bridge that controlled relays. Next we used re-programmed WiFi router to work as the HTTP server. At some point the router had to be returned.

Next we implemented another device on Arduino that was able to toggle lights via UDP commands. Unfortunately, our Arduino was too small to fit HTTP server and DHCP inside.

Some archive videos of [v1.0](https://www.youtube.com/watch?v=Y4SNj5ngXXE) and [v2.0](https://www.youtube.com/watch?v=7CBmo_Q4LRQ)

## Dynamic System Investigation Software

I did dynamic systems investigation software for may Master and and PhD degrees. The software was turning a dynamic system into an oriented graph, next we were running graph algorithms to extract system properties from it.

Project was done in C/C++ and C#. Close-sourced.

## Journal Differential Equations and Control Processes

For nearly 15 years I help to maintain the web site of the [Journal Differential Equations and Control Processes](http://www.math.spbu.ru/diffjournal) journal. Back in years (approx. in 2004) I invented a static site generator for the journal. It was not possible that time to use anything else but static HTML on our university hosting.

## The Sources

You may find most of my projects on [GitHub](https://github.com/jonnyzzz)
