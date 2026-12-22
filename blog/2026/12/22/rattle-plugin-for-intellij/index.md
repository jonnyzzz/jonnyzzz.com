# Rattle in IntelliJ: From a Function to Its Proof in One Click

**Date:** December 22, 2026  
**Author:** Eugene Petrenko  
**Tags:** rattle, intellij, android-studio, plugin-development, formal-verification, open-source, ai-coding

---

One function, three files. The code is in `src/`, the definitions its contract uses are in `specs/`,
and the proof that it does what it says is in `proofs/`. How do you read that without an IDE?

On December 17, Anthropic released [Rattle][rattle], a Rust-like, dependently-typed language, as a research preview.
In a plain text editor, reading its code means a lot of searching.
So there is now [Rattle and AnTT][plugin], an open-source plugin for IntelliJ IDEA, Android Studio, and
other IntelliJ-based IDEs.

Here is the whole tour in 55 seconds, without sound:

<iframe width="560" height="315" src="https://www.youtube.com/embed/Q4tq-J0325A" title="Rattle and AnTT plugin for IntelliJ IDEA and Android Studio" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

The rest of this post is the same tour, only slower.

> **Do you want a full Rattle IDE?** That is the next big idea, and I'd like to know if you need it.
> [Vote for it on GitHub][ide-issue] with a 👍

## Two Languages in One File

Rattle looks like Rust. What is new are the contracts. A function can say what it `requires` and what it `ensures`,
and the compiler wants a proof of it. Contracts and proofs are written in the second language, AnTT,
which is a proof assistant of its own.

I use the [`exprc` example][exprc] from the Rattle repository for this tour. It is a small verified compiler:
it turns expressions such as `1 2 add 7 mul neg` into an x86 Linux executable. This is its central function:

```rust
pub fn evaluate(expr: Expr) -> Vec<u8>
    ensures { Computes result (twin.eval expr) }
{
    let mut code = Vec::new();
    let mut tasks = vec![Task::Visit(expr)];
    while let Some(task) = tasks.pop() {
        match task {
            Task::Visit(part) => visit(&mut tasks, part),
            Task::Emit(instr) => encode(&mut code, instr),
        }
    }
    tasks.destroy_empty();
    code
}
```

The `ensures` line says that the returned bytes, when a processor runs them, compute the value of the expression.
Everything between these braces is AnTT, with its own keywords, comments, and rules for names.
In AnTT `x+y` without spaces is one name, not a sum!

So the plugin switches languages at the brace. A clause gets AnTT highlighting, and the
code around it stays Rattle:

![A Rattle function with its contract, next to the project tree and the structure view](https://jonnyzzz.com/images/posts/2026-12-22-rattle-overview.png)

Mutable variables are underlined, parameters and fields have their own colors, and the structure view lists
functions, types and their variants. Colors are configurable for each of the languages

## Read the Contract Where You Call

When you call a function in Rattle, its contract is what you get to know about it. The proof of the caller only
sees the contracts of functions it calls. That makes the contract the most useful part of documentation,
so Quick Documentation shows all of it, together with the comment:

![A popup with the signature, the contract and the comment of the visit function](https://jonnyzzz.com/images/posts/2026-12-22-rattle-documentation.png)

No need to leave the line you are reading.

## From the Function to Its Proof

This is the part you will not find in a plugin for Rust. Take the `unary` function from the same file:

```text
fn unary(op: UnOp) -> Instr
    ensures {
        (code : List ℕ)
        → Encodes code result
        → SetsRax code 0 λ before. twin.UnOp-eval op (rax before)
    }
{
    match op {
        UnOp::Neg => Neg(Rax),
        UnOp::Not => Not(Rax),
    }
}
```

Where is the proof? There is no link to it in the code. The Rattle compiler generates a *goal* from the contract and
names it after the function. A proof in `proofs/Evaluate.antt` then refers to that name:

```text
pub evaluate-unary-returns : needs.evaluate-unary-returns-goal
evaluate-unary-returns it = elim it.match-op.branch [
  | inl way ↦ rw (way.in-Neg.is, way.value-is) negates
  | inr way ↦ rw (way.in-Not.is, way.value-is) inverts
]
```

`evaluate` is the file, `unary` is the function, `returns` is about its result. The plugin knows this naming scheme,
so there is an icon in the gutter next to `unary` that opens the proof, and an icon next to the proof that
brings you back:

![The unary function on the left, and its proof in AnTT on the right](https://jonnyzzz.com/images/posts/2026-12-22-rattle-proof.png)

With both in a split editor you see how two branches of `match` become two cases of the proof.

## Following the Names

`Go to Declaration` works across the two languages. In a contract, click on `DoesAll`, and you land in
`specs/Evaluate.antt`, where it is defined. From there, `Find Usages` goes in the opposite direction, and finds all 19
places in code, specs and proofs:

![A popup with the 19 usages of DoesAll in .antt and .rt files](https://jonnyzzz.com/images/posts/2026-12-22-rattle-usages.png)

Rename uses the same knowledge, so changing a definition in the specs also updates the contracts that mention it.
Go to Class and Go to Symbol work too

## How Do I Type `→`?

AnTT code is full of symbols: `→`, `≡`, `∷`, `λ`, `ℕ`. None of them is on a usual keyboard. In the plugin you type a backslash
and a name. `\to` gives `→`, `\==` gives `≡`, and completion shows the rest:

![The completion popup with symbols and their names](https://jonnyzzz.com/images/posts/2026-12-22-rattle-symbols.png)

There was a funny side effect. IntelliJ has an inspection that warns about non-ASCII characters in code. That is a good
idea for Java, and a terrible one for a language where the arrow is a part of the syntax.
We turned it off for AnTT.

## The Obvious Index Was Too Slow

An IDE needs to know where every name is declared. The obvious way is to parse each file and put its
declarations to an index. It worked great on the examples. Then I opened the whole Rattle repository, and the IDE
took too long to analyze it.

The reason is the proofs. The repository has more than 500 MB of AnTT files, a big part of it is Mathlib
translated from Lean. There were two problems:

- **Indexing parsed every proof**, only to find names at its beginning.
- **Resolving a name parsed too much.** A name like `new` is declared in hundreds of files, and we parsed
  each of them to pick the right one.

What we do now:

- For AnTT files, the index doesn't use the parser. It looks only at how lines start, because in AnTT the
  layout tells where a declaration begins. A test compares it with the real parser on the Rattle sources, without Mathlib.
- The index stores enough about each declaration to choose the right one. Only the
  target file is parsed in the end.

The other lesson is about broken code. Code in an editor is broken most of the time, simply because you are typing it.
Our first parsers could hang on some of such inputs, for example on a line starting with `=`.
Now every lookahead has a limit, and tests cut and damage the examples in many ways to check that nothing hangs.

## Built with AI Agents

I did not write this code by hand. Claude Code wrote the plugin, and I was telling it what to do, what to check, and what I
did not like when I tried it. Then I asked Codex to review the result. It found real bugs in scopes and
renaming, and fixed them in a branch. Claude reviewed that branch before we merged it.

The first commit was in the evening of December 21, and version 1.142 was released next morning.

What made it possible is the feedback loop. AI Agents need a way to know that they are wrong, and here
the Rattle repository itself is the best test data. GitHub Actions run all of this on every push:

| Check                                               | Result                                                 |
|-----------------------------------------------------|--------------------------------------------------------|
| Tests of the plugin                                 | 141                                                    |
| Rattle and AnTT files parsed, without Mathlib       | 38,097                                                 |
| Names in `.rt` files of Rattle's tests that resolve | 95.2%                                                  |
| The same for `.antt` files                          | 87.4%                                                  |
| IDEs checked with the Plugin Verifier               | IntelliJ IDEA 2026.2 and 2026.3, Android Studio 2026.2 |

The percentages leave out built-in words, such as `u8`, which have no declaration to open.

I wrote more about testing plugins in a real IDE in
[A Real IntelliJ IDEA Inside Docker](https://jonnyzzz.com/blog/2026/07/05/intellij-in-docker-integration-tests/).

## What It Does Not Do Yet

- **It does not check proofs.** The plugin reads code by itself and never runs the Rattle tools. A proof without red
  marks in the IDE may still be wrong. There are no official Rattle binaries yet, and
  [building the compiler][build] takes four to six hours. Once there are binaries for every OS, I plan to
  download them from the plugin.
- **It does not infer types like the compiler does.** A method after a long chain of calls may lead to several places,
  or to nowhere. The same is true for names that macros generate.
- **Rattle itself is a research preview.** Its README says that it is not maintained and not security audited,
  and that it supports only x86-64 Linux. The plugin works on any OS, since it only reads the code.

If you need the real checker today, AnTT has a language server. Build `antt` from source, and you can connect
`antt lsp` with any LSP client for IntelliJ, next to the plugin.

## Try It

The plugin is in review on JetBrains Marketplace right now. You do not need to wait for it:

1. Download `ij-rattle-1.142.zip` from [GitHub Releases][releases]
2. In the IDE, open **Settings → Plugins → ⚙ → Install Plugin from Disk...** and select the ZIP.
   You need version 2026.2 or newer
3. Clone [Rattle][rattle], and open it in the IDE
4. Start from `rattle/examples/exprc/src/evaluate.rt`, and click the icon next to `unary`

The [source code][plugin] is under Apache 2.0. It is an unofficial community plugin, it is not affiliated with Anthropic
or JetBrains.

Find a name in the Rattle sources that leads to a wrong place, or to nowhere, and
[open an issue][issues] with that line of code. We'll turn it into a test.

## Vote for the Rattle IDE

A plugin is a good start. The goal is bigger: turn it into a full-fledged open-source IDE for Rattle.
That means a focused and lightweight application only for this language, with support for
language servers, and the other features you need to work on code and proofs.

It does not exist yet, and it is a complex project. Before going there, I want to see how many people need it:

👉 [Vote for the Rattle IDE in issue #4][ide-issue], add a 👍 there

A comment helps even more. What do you do with Rattle, and what is missing in your editor today?
I am also looking for pre-seed or other funding for this work, the contact is in the issue

[rattle]: https://github.com/anthropics/rattle
[exprc]: https://github.com/anthropics/rattle/tree/main/rattle/examples/exprc
[build]: https://github.com/anthropics/rattle/blob/main/rattle/README.md#building-from-source
[plugin]: https://github.com/jonnyzzz/ij-rattle
[releases]: https://github.com/jonnyzzz/ij-rattle/releases
[issues]: https://github.com/jonnyzzz/ij-rattle/issues
[ide-issue]: https://github.com/jonnyzzz/ij-rattle/issues/4