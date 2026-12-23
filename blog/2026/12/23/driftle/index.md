# Driftle. Who Else Is Changing This Line?

**Date:** December 23, 2026  
**Author:** Eugene Petrenko  
**Tags:** driftle, git, ai-agents, ai-coding, mcp, dev-tools

---

How many people or Agents do you need to have a merge conflict? In my case one is enough

In February I wrote about [giving each AI Agent a full Git checkout][fork]. I can switch branches, build the
project and run tests in one checkout while several AI Agents do the same in their own copies of the project.

There is one small inconvenience. I can now work on the same line of code in several places simultaneously.

I would like to know about it while I am still typing. So we started [Driftle][site].

## Line 43

Open the [demo][demo] and select `services/auth/session.ts`. It is a made-up project. Mira needs to reduce
the session timeout from one hour to 15 minutes. Here is her change in the `fix/expiry` branch.

```diff
-  const ttl = 3600
+  const ttl = 900
```

In another worktree Pico, an AI Agent, is implementing session refresh in `feat/refresh`.

```diff
-  const ttl = 3600
+  const ttl = config.ttl
+  scheduleRefresh(user, ttl)
```

[![Mira and Pico changing line 43 of session.ts in two Git worktrees](https://jonnyzzz.com/images/posts/2026-12-23-driftle.png)][demo]

Which of the two changes would you keep?

I would keep Pico's version of the function. Where did the 15 minutes go?

Open `services/auth/token.ts`. There is another overlap. Mira changes `3600` to `900`, while Pico reads
`env.TOKEN_TTL` instead. I would ask Pico to use 900 seconds as the default when `TOKEN_TTL` is missing.
And I would ask Mira to write a test for this case.

We have just changed the tasks for both of them. I would like to have this discussion before they start.

There is a third change to `session.ts` in the demo. Ari is changing line 86. Try switching between the pairs
of changes. A list of people editing the file would have sent all three of them to a meeting

## A Map of the Repository

Imagine a map showing where the snowplows are working in your city. You can zoom out to see the districts,
zoom in to a street, or replay the last few hours to see which streets have already been cleaned.

What would be a street on such a map for a software project?

Try folding the `services/auth/` folder in the demo. You see the people and AI Agents working there.
Expand it and you can find Mira several times. Click on her changes in `session.ts` and `cookies.ts`.
Same person, two different branches, two different worktrees.

Click **1 day** to replay the work in about 20 seconds. The selection follows the person or AI Agent making
the change. Click a file to stop and read the diff.

This part is a simulation. The Git client that will report local worktree changes is still in development.
I want to be able to share the fact that I am working on a file and decide separately if I want to share the diff.

## Try Your Repository

Open [driftle.dev][site], click **Connect your repository** and paste a public GitHub URL.
You can start with [Driftle itself][source]. On `main`, open [`39d3ae6`][main-change] and select `website/app.js`.
Switch to the `website` branch, open [`fe6fc09`][published] and select `app.js`. Recognize the diff?
You are looking at the change that added the branch selector you just used. We publish the contents of the
`website/` directory from `main` to the root of the `website` branch.

For a busier example, try `microsoft/vscode`. Click **Open PRs**, then **Overlaps**. The interesting question
is which lines the two patches remove or replace in the original file. Line numbers in the two new versions
can already be different. Two insertions at the same place are interesting too.

The [comparison][diff] needs the same file path and target revision. GitHub may omit parts of a patch.
And of course, one can break a caller by changing a function in a completely different file.

Your browser reads GitHub directly, without signing in. We [sample][source] the ten most recently updated
open pull requests and up to 100 files per pull request. You can browse up to 100 branches and the latest
100 commits on the selected branch, even if nobody has opened a pull request.

On a public repository the replay follows commits. **Live** checks for new commits every five minutes.
A week in a busy repository can be considerably more than 100 commits, so you may see only part of it.
The diff you selected stays on screen.

## Can I Ask My AI Agent to Check?

Yes. There are two different questions I can ask.

*I am about to edit lines 40 to 60. Is there a pull request changing any of them?*

After [setting up the Git command][cli], try this on the VS Code repository.

```sh
git driftle overlaps microsoft/vscode src/vs/editor/editor.api.ts 40 60
```

When I ran it, I got `no_matches_in_sample`. The important word here is *sample*. We checked ten open pull
requests. The eleventh one may well be changing these lines.

*We have both committed our changes locally. Will these two branches merge?*

I put the two changes from the beginning of this post into a small Git repository. With both branches
available locally I ran

```sh
git driftle merge-check fix/expiry feat/refresh
```

Git reported one conflict in `services/auth/session.ts`. I was still on `fix/expiry`, with a clean working tree.
[The implementation][checks] uses `git merge-tree` with the default merge drivers. It checks committed revisions.
Uncommitted edits stay out of this check.

The [MCP server][cli] exposes the same two operations as `driftle_overlaps` and `driftle_merge_check`.
I can give an AI Agent access to the public pull request check alone, or also enable the local Git check.

## When Would You Like to Know?

What if Pico could tell Mira *I am going to make the session timeout configurable* before writing the first
line of code? At that point there is no diff to show. Would you want to see that on the map?

[Try Driftle][site] and [tell me on GitHub][issues] about the last merge conflict you could have avoided.
At what point did you have enough information to do the work differently?

You can also [sponsor the work on GitHub][sponsor] or [get in touch](https://jonnyzzz.com/services/) if you would like to try
this with your team.

[fork]: https://jonnyzzz.com/blog/2026/02/02/git-fork-pattern/
[site]: https://driftle.dev/
[demo]: https://driftle.dev/#explore
[source]: https://github.com/jonnyzzz/driftle
[main-change]: https://github.com/jonnyzzz/driftle/commit/39d3ae65d7f114283e8c04c7442b9baf3330a433
[published]: https://github.com/jonnyzzz/driftle/commit/fe6fc0913038485b62f9a707f6542746209f08f2
[diff]: https://github.com/jonnyzzz/driftle/blob/main/website/diff.js
[cli]: https://github.com/jonnyzzz/driftle#cli-and-mcp
[checks]: https://github.com/jonnyzzz/driftle/blob/main/client/checks.mjs
[issues]: https://github.com/jonnyzzz/driftle/issues
[sponsor]: https://github.com/sponsors/jonnyzzz