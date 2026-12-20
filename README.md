# Rust project ideas
This page contains a list of ideas for various projects that could help improve
the Rust Project and potentially also the wider Rust community.

These project ideas can be used as inspiration for various OSS contribution programs,
such as [Google Summer of Code](https://summerofcode.withgoogle.com/) or [OSPP](https://summer-ospp.ac.cn/).

In the list below, you can find projects from past GSoC runs:

- Google Summer of Code projects
  - [2026](gsoc/runs/2026.md)
  - [2025](gsoc/runs/2025.md)
  - [2024](gsoc/runs/2024.md)

We invite contributors that would like to participate in projects such as GSoC or that would just want to find a Rust project that they would like to work on to examine the project list and use it as an inspiration. Another source of inspiration can be the [Rust Project Goals](https://goals.rust-lang.org/index.html), particularly the orphaned goals. However, you can also work on these projects outside GSoC or other similar projects! We welcome all contributions.

If you would like to participate in GSoC, please read [this](gsoc/README.md), **in particular the guidance around AI usage!**
If you would like to discuss project ideas or anything related to them, you can do so on our [Zulip](https://rust-lang.zulipchat.com/#narrow/channel/421156-gsoc).

We use the GSoC project size parameters for estimating the expected time complexity of the project ideas. The individual project sizes have the following expected amounts of hours:
- Small: 90 hours
- Medium: 175 hours
- Large: 350 hours

## Index
- **Rust Compiler**
    - [Improve Rust User Experience on Windows](#improve-rust-user-experience-on-windows)
- **Infrastructure**
    - [Port rfcbot functionality to triagebot](#port-rfcbot-functionality-to-triagebot)
    - [Modernize and improve triagebot internals](#modernize-and-improve-triagebot-internals)
- **rust-analyzer**
    - [Support virtual macro files](#support-virtual-macro-files)
- **Crate ecosystem**
    - [Modernize the libc crate](#Modernize-the-libc-crate)
    - [Make `cargo-semver-checks` support type-checking lints](#make-cargo-semver-checks-support-type-checking-lints)

# Project ideas
The list of ideas is divided into several categories.

## Rust Compiler

### Improve Rust User Experience on Windows

**Description**

The Rust compiler and its related infrastructure currently include a number of hiccups and roadblocks for Windows users specifically. This can make it more difficult for new contributors using Windows or one of the Unix-to-NT API translation layers (e.g. Cygwin, MSYS2, etc.), to get started with developing the compiler or even using Rust.

It is easy to stumble into rather weird bugs that are both difficult to debug and fix when compiling and working with Rust on Windows. For example, path normalization being done incorrectly for the host OS is a longtime pain point for Unix translation layers (e.g. MSYS2). Additionally, the "put libs wherever you want" strategy Windows has taken with system libraries makes it difficult to configure the build process correctly, especially where linking to external C libraries.

The standard library also has to work around some pecularities of the Windows API. For example, timing on Windows is based on 100ns increments since Jan 1st 1601, whereas most Unix platforms use milliseconds since Jan 1st 1970. In library code, this difference in API behavior is often not well documented and results in many developer surprises. For example, [Checked arithmetic for adding a `Duration` smaller than 100ns results in a noop](https://github.com/rust-lang/rust/issues/149995).

You can find a number of open issues related to Windows in the Rust issue tracker, by filtering for one of the many Windows target categories, for example [O-windows](https://github.com/rust-lang/rust/issues?q=is%3Aissue%20state%3Aopen%20label%3AO-windows).

**Expected result**

An overall improvement to the number of issues and hiccups/roadblocks a compiler developer or Rust user is expected to face when using Rust on Windows-based platforms.

**Desirable skills**

Familiarity with Rust, comfort working with large codebases and, depending on project scope, some of the following (non-exhaustive):
* Familiarity with Windows NT API
* Experience developing on Windows or a translation layer
* A decent amount of experience within your field(s)r of choice

**Project size**

Small to large. (Size is scalable, depending on the scope of the project.)

**Difficulty**

Medium to Hard, depending on the issues to be fixed.

**Mentor**

* Teapot ([GitHub](https://github.com/Teapot4195), [Zulip](https://rust-lang.zulipchat.com/#narrow/dm/583581-Teapot))
  * Teapot is happy to mentor projects fixing most compiler and ecosystem components, or any combination of them as the contributor details in their proposal.
  * If you would like to do this project, please reach out so Teapot can tell you if he can mentor the field you would like to work on!

**Zulip streams**

- [Idea discussion](https://rust-lang.zulipchat.com/#narrow/channel/421156-gsoc/topic/Idea.3A.20Improve.20Rust.20User.20Experience.20on.20Windows/with/574055740)

## Infrastructure

### Port rfcbot functionality to triagebot

**Description**

The Rust Project uses a bot called [rfcbot] to track its decision-making on GitHub, e.g. for voting on [RFCs][rfc-repo]. This bot has not been properly maintained in several years, which makes it hard for us to ensure that it keeps working properly and to implement new features for it.

As a part of our effort to consolidate our bots and tooling, we would like to migrate (a subset) of rfcbot's functionality to another bot, called [triagebot], which is much better maintained. This will allow us to further improve our decision-making automation, and get rid of the old bot. Triagebot already implements basic infrastructure for reading webhooks from GitHub, it has a Postgres database that can be used to store the state of the votes, and it also has a web server that can be used to show the status of [active votes][rfcbot-website]. It also implements a small generalized subset of what rfcbot does (e.g. registering concerns on issues). It is thus a natural fit for this functionality.

Here is a basic plan of how this project could happen:
1. Examine the current functionality of rfcbot and figure out which functionality is still relevant and used today.
2. Write down a plan for which features will be ported to triagebot.
   - Take into account existing triagebot's functionality relevant to votes (registering concerns), and figure out how/whether it will be combined with the ported rfcbot features.
3. Design a database schema that will be used to store the state of individual votes.
4. Add an opt-in mechanism for testing voting in triagebot for selected repositories.
5. Incrementally port over the rfcbot's functionality to triagebot.

Even though we eventually want to implement new voting features, at first we would like to port rfcbot's functionality to triagebot as faithfully as possible (though we could make slight changes where it will make sense). If the project goes well, implementing new voting features and improvements could be added as a stretch goal.

[rfcbot]: https://github.com/rust-lang/rfcbot-rs
[rfcbot-website]: https://rfcbot.rs
[triagebot]: https://github.com/rust-lang/triagebot
[rfc-repo]: https://github.com/rust-lang/rfcs

**Expected result**

All relevant voting functionality is migrated to triagebot, and the rfcbot bot is decommissioned.

**Desirable skills**

Intermediate knowledge of Rust.

**Project size**

Medium.

**Difficulty**

Medium.

**Mentors**
- Jakub Beránek ([GitHub](https://github.com/Kobzol), [Zulip](https://rust-lang.zulipchat.com/#user/266526))
- Urgau ([GitHub](https://github.com/Urgau), [Zulip](https://rust-lang.zulipchat.com/#narrow/dm/327095-Urgau))

**Zulip streams**
- [Infra team](https://rust-lang.zulipchat.com/#narrow/channel/242791-t-infra)

### Modernize and improve triagebot internals

**Description**

The Rust Project has a bot called [triagebot] that handles a vast amount niceties for the Rust project, going from automatically assigning a reviewer on PRs to creating a GitHub release each time a new Rust version is published, to having our own GitHub actions logs viewer.

Over time triagebot has received many new functionality but maintenance and testing has been lagging behind, the goal of this project is to modernize and improve triagebot internals by:
 - Converting triagebot manual rendering to Askama (gh-comments, gh-range-diff, gha-logs, ...)
    - We currently use manual `writeln!` with manual escaping, and while this was okay for small cases, this has become too difficult to maintain properly. A better and safer solution is needed. 
 - Switch to using the newer `X-GitHub-Version` (version 2026, instead of 2022): https://rust-lang.zulipchat.com/#narrow/channel/224082-triagebot/topic/New.20GitHub.20API.20version/with/579352486
    - This will require investigations to list the impact on triagebot and adapt where needed.
 - Add "end-to-end" tests to triagebot
    - [bors] (another bot of ours) has some pretty great end-to-end tests with [wiremock] for mocking GitHub API calls.
    - The goal would be to steal as much as possible from this existing infrastructure to triagebot and add such tests for our main functionalities.

A side quest would be to get rid of the `octocrab` dependency, it's only used sporadically but has a significant dependency footprint.

**Expected result**

Fully implement the main improvements.

**Desirable skills**

Intermediate knowledge of Rust.

**Project size**

Medium.

**Difficulty**

Medium.

**Mentors**
- Urgau ([GitHub](https://github.com/Urgau), [Zulip](https://rust-lang.zulipchat.com/#narrow/dm/327095-Urgau))
- Jakub Beránek ([GitHub](https://github.com/Kobzol), [Zulip](https://rust-lang.zulipchat.com/#user/266526))

**Zulip streams**
- [Triagebot team](https://rust-lang.zulipchat.com/#narrow/channel/224082-triagebot)

[bors]: https://github.com/rust-lang/bors
[wiremock]: https://crates.io/crates/wiremock

## rust-analyzer

### Support virtual macro files

**Description**

rust-analyzer can expand macros and analyze their expansion. It can also show the expansion to the user ("Expand macro recursively"). However macros are not as integrated
in normal IDE as real code. It would be very nice if you could navigate to the expansion of a macro and all IDE functionalities will "just work" there.

This project will involve:

 - Designing the feature. While the general design is known there are unknown details, for example: how to have a stable identifier for macro files, how to show them formatted (macros do not emit whitespaces) but also keep ability to map back to the original expansion so that IDE features can work, and what is the best way to organize the code to require minimal changes to existing features.
 - Implementing the feature. This can go hand-in-hand with designing, to some extent. It will be a good idea to only support few IDE features for the beginning as a way to validate the design.

**Expected result**

There is some way to go from a macro call to its virtual expansion file, and all IDE features (that do not change code - for example, it does not make sense to support autocompletion) work there, or at least some do and there is a clear way to support the others.

**Desirable skills**

Knowledge of Rust. Knowledge of the rust-analyzer codebase is an advantage but should not be required.

**Project size**

Medium.

**Difficulty**

Medium.

**Mentors**

 - Chayim Refael Friedman ([GitHub](https://github.com/ChayimFriedman2/), [Zulip](https://rust-lang.zulipchat.com/#narrow/dm/340138-Chayim-Refael-Friedman))
 - Lukas Wirth ([GitHub](https://github.com/Veykril), [Zulip](https://rust-lang.zulipchat.com/#narrow/dm/300586-Lukas-Wirth))

**Related Links**

 - [A PR by Lukas Wirth implementing a sketch of the idea](https://github.com/rust-lang/rust-analyzer/pull/19130)
 - [A branch by Chayim Refael Friedman building on top of (some version of) Lukas' PR and adding formatting](https://github.com/ChayimFriedman2/rust-analyzer/tree/rustfmt-macro)

## Crate ecosystem

### Modernize the libc crate

**Description**

The [libc](https://github.com/rust-lang/libc) crate is one of the oldest crates of the Rust ecosystem, long predating Rust 1.0. Additionally, it is one of the most widely used crates in the ecosystem (#4 most downloaded on crates.io).
This combinations means that the current version of the libc crate (`v0.2`) is very conservative with breaking changes has accumulated a list of things to do in a 1.0 release. Additionally, some of the infrastructure for `lib` is rather outdated.

Most of the changes required for 1.0 are under the [1.0 milestone](https://github.com/rust-lang/libc/milestone/1). Some of these come from the evolution of the underlying platforms, some come from a desire to use newer language features, while others are simple mistakes that we cannot correct without breaking existing code.

The goal of this project is to prepare and release the next major version of the libc crate.

> Note: there was a project with a similar topic in [GSoC 2025](https://blog.rust-lang.org/2025/11/18/gsoc-2025-results/#modernising-the-libc-crate). But since there is a lot of work to be done, we have published this project idea again. The current idea description reflects the current state.

**Expected result**

The libc crate is cleaned up and modernized, and released as version 0.3.

**Desirable skills**

Intermediate knowledge of Rust.

**Project size**

Medium.

**Difficulty**

Medium.

**Mentor**
- Trevor Gross ([GitHub](https://github.com/tgross35), [Zulip](https://rust-lang.zulipchat.com/#narrow/dm/532317-Trevor-Gross))

**Zulip streams**
- [Idea discussion](https://rust-lang.zulipchat.com/#narrow/stream/421156-gsoc/topic/Idea.3A.20modernize.20the.20libc.20crate)
- [Library team](https://rust-lang.zulipchat.com/#narrow/stream/219381-t-libs)

### Make `cargo-semver-checks` support type-checking lints

**Description**

[`cargo-semver-checks`](https://github.com/obi1kenobi/cargo-semver-checks) is a linter for semantic versioning. It ensures
that Rust crates adhere to semantic versioning by looking for breaking changes in APIs. It's used by many of Rust's
most popular libraries — and even within `cargo` itself.

`cargo-semver-checks` can currently catch ~245 different kinds of breaking changes, meaning there are hundreds of kinds of breaking changes it
still cannot catch! Its largest capability gap is the inability to perform type-checking in lints, which is necessary
to detect the breakage between `pub fn example(x: i64) {}` and `pub fn example(x: String) {}`, for example.

The goal of this project idea is to design and implement the systems required to support the first batch of type-checking lints.
This specifically lays the ground work for shipping such lints *by the hundreds* — we're not looking to handle just a few special cases.
[`cargo-semver-checks` has been adding hundreds of new lints per year](https://predr.ag/blog/cargo-semver-checks-2025-year-in-review/),
and this will be the project that makes that possible for 2026 and beyond!

This would be a challenging "high risk, high reward" type of project: perfect for candidates looking to put forward
a significant amount of effort, determination, and skill toward a difficult problem with serious real world impact,
of course with support and guidance from a mentor. With luck and (quite a lot of) hard work, the culmination of
the project could even be _shipping_ the first set of type-checking lints in a new `cargo-semver-checks` release.

**Expected result**

`cargo-semver-checks` will be able to catch the breakage in cases like:
```diff
- pub fn example(x: i64) {}
+ pub fn example(x: String) {}
```

It will do so by using its declarative query language to notice the API change and capture information regarding it,
then plugging that information into a templating system able to generate a "witness" crate for the API change.
`cargo-semver-checks` would then automatically run `cargo check` on the witness crate, which will either pass 
without errors (indicating no breakage), or error out indicating a breaking change.

A possible witness for the above example is:
```
pub fn witness(x: i64) {
    crate_being_checked::example(x);
}
```
which will obviously only compile if the `example()` function takes an `i64`, not a `String`.

While this approach may seem overly complex at first, consider the following change:
```diff
- pub fn example(x: i64) {}
+ pub fn example(x: impl Into<i64>) {}
```
This is a case where the type of `x` changed, but passing `i64` still works fine — so this isn't a SemVer-major change.
Therefore, merely noticing that a type has changed is *not* sufficient to detect breakage, and we must use witness programs instead.
(It is highly impractical to use `rustc` as a library. It's similarly infeasible to reimplement the type-checker and trait solver ourselves.)

**Desirable skills**

Intermediate knowledge of Rust, or better. Familiarity with databases, query engines, code generation, or query language design is welcome but
not required. Willingness to dive into a complex problem space and find your way around (with guidance, of course) is a must.

Contributors interested in this project idea are strongly encouraged to first familiarize themselves with `cargo-semver-checks`
and its linting system, which expresses lints as queries over a database-like schema ([playground](https://play.predr.ag/rustdoc)).
The project will require writing lints, extending the schema, writing code-generation code to create witness crates,
considering ways to improve performance in order to ensure a positive user experience, and designing the entire lint-writing process
such that type-checking lints are not challenging nor bespoke, but as normal and easy to write as any other lint.

**Project size**

Large

**Difficulty**

High

**Mentor**
- Predrag Gruevski ([GitHub](https://github.com/obi1kenobi/), [Zulip](https://rust-lang.zulipchat.com/#narrow/dm/474284-Predrag-Gruevski-(he-him)))

**Zulip streams**
- [Idea discussion](https://rust-lang.zulipchat.com/#narrow/channel/421156-gsoc/topic/Idea.3A.20Make.20cargo-semver-checks.20support.20type-checking.20lints/with/570662489)

**Related Links**
- [Playground where you can try querying Rust data](https://play.predr.ag/rustdoc)
- [GitHub issues describing not-yet-implemented lints](https://github.com/obi1kenobi/cargo-semver-checks/issues?q=is%3Aissue+is%3Aopen+label%3AE-mentor+label%3AA-lint+)
- [Opportunities to add new schema, enabling new lints](https://github.com/obi1kenobi/cargo-semver-checks/issues/241)
- [Query engine adapter](https://github.com/obi1kenobi/trustfall-rustdoc-adapter)
- [Study of SemVer breakage in Rust, including more details on "witness" programs](https://predr.ag/blog/semver-violations-are-common-better-tooling-is-the-answer/)
- [cargo-semver-checks 2025 year in review, where the "path forward" offers more info about this project idea](https://predr.ag/blog/cargo-semver-checks-2025-year-in-review/)
- [Last year's GSoC project, which built the foundation for type-checking lints that we'd build upon](https://glitchlesscode.ca/posts/2025-11-05a/)
