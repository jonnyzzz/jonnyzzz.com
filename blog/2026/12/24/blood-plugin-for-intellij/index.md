# Blood in IntelliJ: The Rename That Changed the Result

**Date:** December 24, 2026  
**Author:** Eugene Petrenko  
**Tags:** blood, intellij, android-studio, plugin-development, open-source, ai-coding

---

Here is a small function in Blood. Rename `a` to `b`:

```rust
fn f(a: u64) -> u64 { let b = 2; a + b }
```

You get `b + b`, and that is 4 for every input. An IDE should warn you before it does that.
My new plugin didn't.

The plugin is [Blood Language][source], for IntelliJ IDEA, Android Studio, and other IntelliJ-based IDEs. Claude Code
wrote it, and I was telling it what to do. The rename bug was found by Codex, which I asked to review
all of the code. More on that below, first the plugin itself, in a minute and without sound:

<iframe width="560" height="315" src="https://www.youtube.com/embed/CSk2-cTvmlk" title="Blood Language plugin for IntelliJ IDEA and other IntelliJ-based IDEs" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

## The Signature Tells You What Can Go Wrong

[Blood][blood] is an open-source systems language by Anomaly. It compiles to native code and WebAssembly, and has no
garbage collector. What I'd show first is a signature:

```rust
pub fn main() needs { std.sys.Stdio } fails { std.sys.IoError } {
```

`needs` lists the services that a function uses, and a test can replace them. `fails` lists the errors, by their types.
A failure that you neither catch nor list is an error of the compiler.

So the compiler knows a lot, and the plugin asks it. When you open or save a file, it runs `blood check` from your own
Blood installation, and shows the errors in the editor:

![A string underlined in red in a Blood file, with the message that u64 was expected and str was found](https://jonnyzzz.com/images/posts/2026-12-24-blood-errors.png)

The rest works without the compiler: completion, Go to Declaration, Find Usages, Rename, documentation.
If you have Blood installed, its standard library is there too

![Completion behind a dot, with three fields and a function of the struct Line](https://jonnyzzz.com/images/posts/2026-12-24-blood-completion.png)

There are also icons in the gutter to run `main` or a single test. And **New → Blood File** fills in the namespace

## The Test That Passed on the Mac

What does `c` mean in `a.b().c`? That depends on what `a.b()` returns, and that depends on `a`. The natural
approach is recursion, and a long chain of calls is then a deep recursion.

We had a test for it, with a chain of thousands of calls. It was green on the Mac. On the small GitHub runner
the stack overflowed.

The test was too kind. It resolved the names from the start of the chain, so every step found the previous one in the
cache, and the recursion was never deep. An editor gives no such promise, you can open a file and click
on the last call first.

Now, when lookups nest too deep, the plugin resolves names from the start of the function. And the new tests begin at the
far end of the chain, on a thread with only 512 KB of stack. No need to wait for a small machine to see the problem.

## 33 Findings

Codex read the code, the workflows and the legal documents. It came back with 33 findings, 18 in the code, and 15 in
documents and workflows. Most of them were real. We wrote new tests for the findings in the code, and 17 of these
tests failed before the fixes.

The fixes are in [pull request #11][pr]. Rename now warns you about `b + b`.

After the review we did 390 random renames in 20 of Blood's packages, and let Blood's own compiler judge the result.
It rejected 13 of them, two because of our test setup, the others because of the plugin. For example, renaming
the function `seed()` also renamed the field `seed` of the same struct. Neither the tests nor the review had found that.
These bugs are fixed too.

A function of a trait or a service has to keep the same name in everything that implements it. Rename changes
all of them together, with all calls, and you can start from any of these places. It also warns you if the new name
is already taken.

We gave the compiler more random renames, some with names that were already taken. In the last round it
rejected 14 of 105. The plugin had warned about 13 of these, and the 14th was one more bug, now fixed. The warnings are
careful: 8 of the 91 renames that compiled had one as well

The Blood repository is a good judge as well. All of its 5,931 `.blood` files
parse without a problem. In every eighth file of its packages we also check where the names lead:

| What        | Leads to a declaration |
|-------------|------------------------|
| Names       | 100.0%                 |
| Variants    | 99.9%                  |
| Labels      | 99.1%                  |
| Members     | 97.6%                  |

## What Is Missing

- **No Reformat Code.** Blood has no formatter yet.
- **Errors are for the saved file.** While you type, you see only broken syntax.
- **No type inference as in the compiler.** A member after a `.` may lead to several places.
- **There will be a `.blood` folder in your project.** `blood check` keeps its data there, add it to `.gitignore`

Blood itself is early pre-alpha. Its README says that it will change a lot, that the ownership checker has known gaps,
and that the cryptography and TLS are unaudited and not for production.
We tested the plugin with Blood 0.0.20.

## Try It

You need IntelliJ IDEA or another IntelliJ-based IDE of version 2026.2 or later, or Android Studio 2026.2.1 or later.
And [Blood][blood-source], for the errors and the standard library.

1. Open **Settings → Plugins → Marketplace** and search for "Blood Language"
2. Install [Blood Language][plugin]
3. Open a Blood project and trust it, the plugin runs `blood check` only in trusted projects

You can also download the ZIP from [GitHub Releases][releases] and select it under
**Settings → Plugins → ⚙ → Install Plugin from Disk...**.

The search also shows a plugin named "Blood". That is another one, by Mike Hartington. From his [idea-blood][idea-blood],
under the MIT license, we adapted **New → Blood File**, some of the closing quotes, and the indents. Thanks, Mike!

The [source code][source] is under Apache 2.0. This is an unofficial community plugin, not affiliated with Anomaly
or JetBrains.

Do you have a line of Blood that breaks it? [Send it to me][issues], two AI Agents have already tried

[blood]: https://blood-lang.org
[blood-source]: https://github.com/anomalyco/blood
[plugin]: https://plugins.jetbrains.com/plugin/37676-blood-language/
[idea-blood]: https://github.com/mhartington/idea-blood
[source]: https://github.com/jonnyzzz/ij-blood
[releases]: https://github.com/jonnyzzz/ij-blood/releases
[issues]: https://github.com/jonnyzzz/ij-blood/issues
[pr]: https://github.com/jonnyzzz/ij-blood/pull/11