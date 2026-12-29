# redvig: Faster AI Agents in Large Repositories

**Date:** December 29, 2026  
**Author:** Eugene Petrenko  
**Tags:** redvig, devrig, mcp-steroid, mcp, ai-agents, ai-coding, cli, dev-tools

---

Who calls this function? Ask an AI Agent that in a large repository and watch what it does. It runs a text search,
opens a few files, and searches again. After each step it waits for the model.

[redvig][site] answers such a question with one command. It keeps an index of the text, declarations, and uses
in your repository, and it works with the AI Agent and the model you already have. In a small trial with questions
like this one, the agent needed [56% less time](#does-the-agent-finish-sooner).

![Finding a name in the 298,191 files of intellij-community: ripgrep 3,518 ms, redvig 31 ms, 113 times faster](https://jonnyzzz.com/images/posts/2026-12-29-redvig-share.png)

## From Shared Indexes to redvig

At JetBrains I worked on [Shared Indexes for IntelliJ][shared-indexes-talk], so that not every IDE has to index
the same code again. That was for people.

Then I started to make AI Agents faster. [MCP Steroid][mcp-steroid] gives an agent the IDE itself,
with its refactorings, inspections, and debugger. [devrig][devrig] connects the agent to a running IDE, or downloads
and starts one. The idea is the same in both: one precise call to a tool replaces many small steps of the agent

But most of the steps I see are still a search. The agent runs `grep` over the same code, again and again.
Do we need to start an IDE only to ask who calls a function? In redvig we build special indexes for the questions
that agents ask, to get the best result for them: fewer steps and less waiting. The index is redvig's own, it stays on
your machine, and no IDE has to run.

## One Question, One Command

Who calls `NewSchedulerCommand` in Kubernetes? This is the whole answer, in the terminal on my Mac:

[![The terminal with the redvig refs command and its four lines of output](https://jonnyzzz.com/images/posts/2026-12-29-redvig-terminal.png)](https://jonnyzzz.com/images/posts/2026-12-29-redvig-terminal.png)

It is plain text, made for an agent. For people, here is the same answer again. I added the colors, line breaks,
and numbers:

![The same output, explained: a summary line, then three calls, each with its file and line, the function around it, and the line of code](https://jonnyzzz.com/images/posts/2026-12-29-redvig-refs.png)

<details markdown="1">
<summary>The same output as text</summary>

```text
$ redvig refs -k call NewSchedulerCommand
3 uses of the name NewSchedulerCommand; 1 declaration has it; 2 other lines have the word (2 comment), and rg -w NewSchedulerCommand finds no more
cmd/genkubedocs/gen_kube_docs.go:71: call in main (37-93): scheduler := schapp.NewSchedulerCommand()
cmd/genman/gen_kube_man.go:88: call in main (41-118): scheduler := schapp.NewSchedulerCommand()
cmd/kube-scheduler/scheduler.go:30: call in main (29-33): command := app.NewSchedulerCommand()
```

</details>

Look at `call in main (37-93)`, number 3. That is the function around the call, with its first and last line,
so the agent can often skip opening the file. The summary, number 1, matters even more. It says that a text search finds
nothing else here, and the agent has no reason to repeat the work with `grep`.

With `-k call` you get only the calls. A function can also be passed as a value, `redvig refs` without `-k` shows
such uses too.

There are a few more commands:

| Question                                      | Command                                    |
|-----------------------------------------------|--------------------------------------------|
| Who uses it?                                  | `redvig refs NAME`                         |
| What implements or extends it, at all levels? | `redvig refs -k inherit NAME`              |
| Where is it declared?                         | `redvig def NAME`                          |
| Where is code of this shape?                  | `redvig code 'kmalloc($SIZE, GFP_ATOMIC)'` |
| Where is this text or regex?                  | `redvig rg -n PATTERN`                     |

Text search works in any language. The other commands know Java, Kotlin, C, C++, C#, Go, Python,
JavaScript, TypeScript, and Rust.

## 31 Milliseconds

The index is a set of memory-mapped files. A command loads only the pages it needs, parallel commands share them, and
there is no server to keep running. Before every answer redvig checks which files have changed,
so it sees the line your agent has just edited.

This is the time to find a name in the whole repository:

| Repository         | Files   | ripgrep  | redvig |
|--------------------|---------|----------|--------|
| Keycloak           | 13,692  | 110 ms   | 19 ms  |
| Kubernetes         | 32,126  | 221 ms   | 24 ms  |
| Linux              | 98,261  | 580 ms   | 55 ms  |
| intellij-community | 298,191 | 3,518 ms | 31 ms  |

It is redvig 0.11.1 against ripgrep 16.0.0 on a Mac M5, with the index built and the files in memory. The numbers are
medians over 12 names from random source files, 6 names in intellij-community. Both tools gave the same lines.

ripgrep is a great tool, and redvig uses its libraries for matching. A regex without any fixed text
may gain little from an index. In Kubernetes redvig was even slower than ripgrep on it.

## Does the Agent Finish Sooner?

A faster search alone changes little, because an agent spends much of its time waiting for the model.
Fewer steps change more. In the trial below, the agent made 5.3 calls for a question with redvig on average,
and 7.9 without it.

We gave six questions such as "who calls this?" to Kilo, a coding agent, with the open-weights model Qwen4 35B-A3B.
The questions were about Keycloak, Kubernetes, and Linux. Each was asked 3 times with redvig 0.11.1 and 3 times without,
and the index was built before.

- **56% less time**, the likely range is 39% to 68%
- **32% fewer input tokens**, the likely range is 9% to 49%

This is a small trial, and we used the same six questions to improve redvig. So the numbers may flatter it.

Our stricter test has 18 mixed tasks, with renames and small code changes, and 180 runs. That was redvig 0.9.1
with the model Inkling 2 Mini. The agent needed **9% less time**, the range is 1% to 22%. There was no clear difference
in input tokens, and the same number of tasks was solved, 89 of 90 with and without redvig.

Why only 9%? We cannot say for sure, but in 50 of the 90 runs with redvig the agent did not call it at all.
That is what we work on next.

We also tried questions that describe a function in words, without its name. There redvig did not make
the agent faster. All of it is on the [benchmarks page][benchmarks], losses included, and you can
[repeat the runs][agent-benchmark] with your own model.

## A New Worktree Starts Fast

Give each agent its own Git worktree, and each of them needs an index. redvig does not build it from zero.
It reuses the matching parts of an index of the same repository.

In a new worktree of Kubernetes the first `redvig refs` took 0.5 seconds, the next ones 24 ms.
These are medians of four runs.

## Command Line or MCP?

It is one binary, and it is both. In February I wrote that [AI Agents already speak CLI][cli-post].
For redvig it means that an agent with a shell needs no MCP setup. Tell it about the command in `AGENTS.md`:

```text
For questions about code use the shell command `redvig` before grep or rg:
redvig refs NAME            uses of a name, with the function around each; the first line says if text search finds more
redvig refs -k call NAME    only the calls
redvig refs -k inherit NAME what implements or extends it, at all levels
redvig def NAME             where it is declared
One call is usually the whole answer. Do not repeat it with rg when its first line says that rg finds no more.
```

For Claude Code, add it as an MCP server:

```sh
claude mcp add --scope user redvig -- ~/.redvig/bin/redvig mcp
```

Which one is better? We only had a first look, with redvig 0.11.1, the same six questions, and one or two runs each.
Claude Code with MCP took 45 seconds instead of 74 for all six. Codex took 181 seconds without redvig,
132 with the command in its shell, and 203 with MCP. So give Codex the command.

If you use a JetBrains IDE, redvig can also [connect your agent to it][ide].

## Where It Does Not Help

- **Small repositories.** `grep` does the job there without an index.
- **Types.** redvig matches names and reads the syntax. When several declarations share a name, it says so and lists
  the uses of all of them. A compiler or an IDE knows types.
- **C macros.** Declarations made by a macro and uses inside macros are not found.
- **Two rare missed edits.** On macOS, with 50,000 files or more, redvig asks the system which files have changed,
  and can miss an edit for up to 10 minutes. And on any system, it does not see an edit that keeps the size of the file
  and restores its time stamps.
- **The first question waits for the index.** redvig builds it once in a repository, and the larger the repository,
  the longer it takes.

## Try It

On macOS with Apple silicon, or on Linux:

```sh
curl -fsSL https://redvig.dev/install.sh | sh
```

On Windows, in PowerShell:

```powershell
irm https://redvig.dev/install.ps1 | iex
```

Then open a new terminal in your repository, and ask about a function you know. The first question builds the index,
the second one shows the real speed:

```sh
redvig refs -k call NAME
```

Or paste this into the chat with your agent:

> Read https://redvig.dev/agents.md. If redvig is not installed, ask me before you install it. Then pick a function
> from my current changes, and show me its likely callers with file and line.

redvig is free for personal use, and the [source is on GitHub][source]. From redvig 0.14, usage statistics are off
until you say yes. redvig asks in a terminal, and `redvig telemetry off` stops them at any time.
They contain no code. [Here is what redvig sends][privacy].

## Work With Us

**A pilot for your company.** We agree on the repository, the agents, and the tasks that matter to you, tune redvig to
your setup, and compare these tasks with and without it. The pilot is paid, and you also see where redvig does not help.

**One index for all.** This is where I come back to Shared Indexes. A shared index for companies is in development:
the repository is indexed once, for all agents and people, and no laptop, container, or CI machine has to do the same
work again. The index will stay in your private cloud or on-premises, because it holds the text of your sources.
We are looking for first teams to build it with.

**Tests with more models, and on your repositories.** Our full tests cover one agent so far, because each series takes
hundreds of runs. I want to run them with models from OpenAI, Anthropic, and others, and on your repositories.
For that we need support: funding, or API credits. Write to me, and I will tell you what a test takes.

**A public index.** I want to build an index of well-known open-source repositories, so that an agent can ask about
them without cloning anything. It does not exist yet, and it needs support too: funding, and computing power to keep it
up to date.

For any of these, write to [poc@redvig.dev](mailto:poc@redvig.dev). For a pilot, tell us the number of files, which agents
you use, and one task they do slowly. No source code, please.

Do you maintain a public project? [Open an issue][issues] with the repository and what agents do slowly there.
We want to test on it too, and to support your use case. And if you just try redvig, tell us about a question
where it did not help.

## More on Tools for AI Agents

- [Agentic Experience and Tools](https://jonnyzzz.com/blog/2026/03/24/agentic-experience-and-tools/)
- [MCP Steroid Is Now Open Source](https://jonnyzzz.com/blog/2026/04/07/mcp-steroid-open-source/)
- [devrig: MCP Steroid Goes Level 3](https://jonnyzzz.com/blog/2026/06/02/devrig-mcp-steroid-level-3/)

[site]: https://redvig.dev/
[shared-indexes-talk]: https://www.youtube.com/watch?v=xJKff0QUd3c
[mcp-steroid]: https://jonnyzzz.com/blog/2026/04/07/mcp-steroid-open-source/
[devrig]: https://jonnyzzz.com/blog/2026/06/02/devrig-mcp-steroid-level-3/
[benchmarks]: https://redvig.dev/benchmarks/
[agent-benchmark]: https://github.com/jonnyzzz/redvig/tree/main/benchmarks/agent
[cli-post]: https://jonnyzzz.com/blog/2026/02/20/cli-tools-for-ai-agents/
[ide]: https://redvig.dev/ide/
[source]: https://github.com/jonnyzzz/redvig
[issues]: https://github.com/jonnyzzz/redvig/issues
[privacy]: https://redvig.dev/privacy/