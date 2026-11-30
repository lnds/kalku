# kalku

[![km score](https://lnds.github.io/kalku/km-score.svg)](https://kimun.tools)

<p align="center">
  <img src="docs/img/mascot.png" alt="The kalku mascot: a black bird in a red ninja headband, grinning with a mouthful of teeth" width="380">
</p>

<p align="center"><b>English</b> · <a href="LEEME.md">Español</a></p>

**Mutation testing for humans, CI, and coding agents.** Native where a language has none, and one honest gate over the tools that already exist.

<p align="center">
  <a href="docs/video/kalku-explained.mp4"><img src="docs/img/video-en.jpg" alt="Play the video: Kalku, the sorcerer condor, beside the words 'Your tests pass. All green. But do they actually test anything?'" width="720"></a>
</p>

**New to mutation testing? [Watch kalku explained in three minutes](docs/video/kalku-explained.mp4)** — Kalku, the sorcerer condor, tells what a wekufe is, why 100% coverage is not the same as good tests, and how to close the gap a survivor leaves. Also [in Spanish](LEEME.md).

kalku checks how good a test suite really is by breaking the code on purpose, one small defect at a time, and seeing whether any test notices. A defect that no test catches is a hole in the suite, and kalku reports it with a file, a line, and a diff.

Coding agents write tests fast, but a test can run a line without checking anything about it. Coverage can't catch that; mutation testing can. **Agents write tests fast; kalku tells them whether those tests test anything.**

It targets Elixir first. It is written in [kaikai](https://kaikai-lang.org/) and uses kalku to test its own code.

> **Status: beta.** Kalku for Elixir, Rust, Python, Java, Go, TypeScript, C and C++, and kaikai ship in the binary on Homebrew, and the Elixir one is also on [Hex](https://hex.pm/packages/kalku_elixir). Everything below runs today; [what is done and what is not](#what-works-today) is at the end.

## Install

```sh
brew install lnds/kalku/kalku
```

macOS on Apple Silicon and Linux on x86_64 with GLIBC 2.38 or newer —
the platforms [kaikai](https://kaikai-lang.org/) publishes a
toolchain for, and its floor is kalku's floor. The
same tarballs are on every [release](https://github.com/lnds/kalku/releases):
unpack it and put `kalku`, `kalku-kaikai`, `kalku-rust`, `kalku-python`, `kalku-java`, `kalku-go`, `kalku-typescript` and `kalku-cpp` on your `PATH`.

From source, with kaikai installed (the version in `.kaikai-version`):

```sh
git clone https://github.com/lnds/kalku
cd kalku
make install                  # PREFIX=/usr/local by default
kalku info                    # check it answers
```

### As an MCP server

`kalku mcp` serves the four agent tools over stdio, so a coding agent can
measure, re-cast and read a wekufe without shelling out. It takes no
arguments and reads no configuration of its own: the project is whichever
one the host is working in, or the `root` a tool call names.

Claude Code:

```sh
claude mcp add kalku -- kalku mcp
```

Cursor, Windsurf, Zed, Claude Desktop and anything else that reads an
`mcpServers` block:

```json
{
  "mcpServers": {
    "kalku": {
      "command": "kalku",
      "args": ["mcp"]
    }
  }
}
```

`kalku` has to be on the `PATH` the host starts with, which is not always
the one your shell has — a GUI app on macOS does not read your profile. If
the host cannot find it, give the absolute path from `which kalku`.

The tools are `kalku_run`, `kalku_cast`, `kalku_show` and
`kalku_propose_equivalent`. There is deliberately no tool that suppresses,
excludes or ignores anything; see [For coding agents](#for-coding-agents).

`kalku_run` runs the project's suite many times over and takes minutes, so
point it at a file or two rather than at everything. It takes the same
narrowing as the command line: `since`, a git ref, measures only the lines
changed since it, and needs no file named; `limit` caps how many wekufe are
cast, 100 unless told otherwise and all of them under `since`.

A host that asks to hear of a call, by giving it a `progressToken`, is told
how the run is going as it goes: each stage, how many wekufe are cast,
and any cast that has gone on for 30 s or more, by worker and wekufe.
A run is silent for minutes otherwise, and a host counts that as dead.

A host that calls a run off (`notifications/cancelled`) ends it and goes on
being served. One that closes the pipe while a run is going ends the run
too, and the server with it, and so does SIGTERM; in each case the kalku
are banished. A script that drives `kalku mcp` keeps its end open until it
has read the answer.

## Measure an Elixir project

From the root of the project, with nothing set up:

```sh
kalku run lib/thing.ex        # measure one file
```

A project without a `.kalku.toml` is measured as it is and left as it is.
The run says so, and says where it keeps what it needs: the reni, under
this machine's temporary directory. Nothing is written in the project —
not its `mix.exs`, not its `mix.lock`, not a file beside them.

The Elixir kalku runs *inside* the project it measures — that is how it
loads a wekufe into a warm BEAM instead of rebuilding. For a project that
does not depend on it, the run fetches `kalku_elixir` from Hex into the
reni, in its own version, and builds it there with the project's Elixir.

To keep kalku in a project — a configuration the team shares, equivalents
that are argued and recorded, a gate in CI — set it up:

```sh
kalku init                    # detects Elixir, writes .kalku.toml, .kalku/summon and the kalku_elixir dependency
mix deps.get
```

`init` reads the project's own markers — `mix.exs`, `kai.toml` — says what
it found and what it will write, and asks first (`-y` skips the question).
It writes `.kalku.toml` plus a `.kalku/summon` script holding whatever the
toolchain needs to start the kalku with a clean protocol channel. It never
writes over a file that is there. The Elixir kalku runs inside the project,
so `init` also adds one line to `deps` in `mix.exs`,
`{:kalku_elixir, "~> <version>"}`, and touches nothing else in it. A
`mix.exs` whose `deps` it does not recognise is left alone: `init` prints
the line to add and says why.

Start with one file and a limit. A first whole-project run on a real
codebase is long, and there is nothing to learn from it that a single
file does not already show.

For a first look at the whole project, cast a sample:

```sh
kalku run --all --sample 200
```

A sample draws its wekufe from every file, by their ids rather than by
where they sit in the plan, so two runs at one commit draw the same ones on
any machine. It says what it cast of how many there were, and the range
the whole project's score likely lies in, at 95% confidence. It is an
estimate and says so: it stores no baseline, and a project held to a
threshold or a ratchet gets `could not measure` (exit `2`), not a pass.

A run asks whether the suite kills each wekufe. To ask whether one test
file does, without leaning on tests elsewhere, name it:

```sh
kalku run lib/my_app/parser.ex --tests test/my_app/parser_test.exs
```

Each wekufe is then cast against the tests of that file that reach it, and
a wekufe they do not reach is `no_coverage`. The report says what it was
judged by, since a wekufe only another file's test kills counts as
survived. `--tests` can be repeated. Such a run is not held to the
project's threshold or ratchet, and goes with neither `--store-baseline`,
`--sample` nor `--every-kill`, which are about the whole suite.

The kalku runs with the environment kalku was started in, and nothing
else. A project that sets its environment with direnv gets it from a shell
where direnv is loaded, or with `direnv exec . kalku run lib/thing.ex`; a
run started without it says so.

`workers` in `.kalku.toml` sets how many kalku cast at once. In an Elixir
project each worker compiles a build of its own in the reni, and every
worker but the first runs with a `MIX_TEST_PARTITION` of its own: a
project whose `config/test.exs` names its database after the partition, as
Phoenix's does, gets a database per worker, made by the steps of its
`test` alias before `test`. A `.kalku/summon` written by an older `init`
gives every worker the same build, and a worker other than the first
refuses to start on it: remove it and run `kalku init` to write it again
before raising `workers`.

## What a run tells you

```sh
kalku run lib/green.ex --limit 6 --verbose
```

```
lib/green.ex:4  compare  Green.classify/1
  - >=
  + >
  covered by 4 tests
  No test tells `>=` apart from `>` in `Green.classify/1`. Add a case at the boundary where the two sides are equal.

score 60% · 3 killed · 2 survived · 1 compile error
```

Survivors come first and the score comes after, because the survivor is
the thing you can act on. `covered by 4 tests` is not decoration: the
baseline records which tests reach which lines, and a wekufe is cast
against those tests alone. A site no test reaches is `no_coverage`, never
a kill — and neither is a timeout, a crash, or a wekufe that did not
compile. The score is `killed / (killed + survived)` and nothing else
moves it.

While it runs, kalku says on stderr which phase it is in and how far the
casting has got, with an estimate of what is left: on a terminal as one
line drawn in place, in a CI log as a line per phase and a count every
30 s. A cast that has gone on for 30 s or more is named — `worker 2 is
still on lib/green.ex:4 compare after 95 s` — which is what tells a slow
suite from a hung one. Before the casting, a first build or a first
baseline that a kalku has not answered after 30 s is said the same way,
every 30 s, with the last line the kalku wrote: ``worker 0 is still waiting
for `prepared` after 90 s; it last wrote: Compiling 412 files (.ex)``. `--verbose` says every note, a line per wekufe;
`--quiet` says nothing until the report. stdout carries the report alone.

A casting estimated at ten minutes or more names a shorter way before it
starts: over the whole project, `--sample 200`, a file, or `--since main`;
over some files, `--limit` or `--since main`. It is advice, and the run
goes on as asked. A run over a change is given none, since a gate that
cast part of a change would pass lines nobody looked at.

On a terminal, with the human report, each survivor is shown as soon as
nothing left in the run can change it — where it is, its diff, the tests
that judged it — above the progress line, so the first test can be
written while the run goes on. A survivor an earlier run answered for is
shown before the casting starts. The report at the end lists them all
again, with the score.

Every run also keeps a log in the reni, never in the project: each note
with how far into the run it was made, and every line each kalku wrote on
stderr. Its path is the first thing a run says; `tail -f` on it is how to
look inside a run that seems stuck, and the reni keeps the last 20. The
JSON report and the agent format's summary name it too, in `log`.

A wekufe is named by the text it was cast in, so editing its file renames it; re-casting an old name says so, and a new `kalku run` gives the new ones.

Read one back, or re-cast it after writing a test:

```sh
kalku show <wekufe>            # site, diff, covering tests, hint, history
kalku cast <wekufe>            # re-cast just that one
kalku info outcomes            # what each outcome means
```

### Weigh your tests

Every run says which tests cost the casting most. Which tests kill
nothing, and which are redundant, takes one more thing: a cast stops at
the first test that fails, so a test that would have killed a wekufe
after the one that did is never named.

```sh
kalku run --all --every-kill
```

Each killed wekufe is cast again without its killer until none of the
tests left notices, and the report then lists the tests that kill
nothing, the redundant ones (every wekufe they kill, another test kills
too), dearest first, and apart, the tests that reach no line a spell
touched. A redundant test can go on its own without a wekufe living;
several at once may not, and a test may still catch a defect no spell
models. A wekufe whose chase did not end is counted as unsure and left
out rather than guessed at. It costs one cast per kill, so it is never
the default; `--format json` carries `test_weights`, `redundant_tests`
and `test_costs`.

## Keep it warm

A run spends most of its time setting the project up. `kalku serve` keeps
the kalku a project was measured with, so the next run casts over a warm
one:

```sh
kalku serve                    # a 0600 Unix socket, streaming a run as it happens
```

The pool is thrown away the moment any source or test file changes:
measuring with a kalku that holds yesterday's code is measuring
yesterday's code. It serves one client at a time.

A client hears where the run's log is, and which wekufe a kalku has been
casting for 30 s or more, as events of the run (`log`, `still_casting` in
[the protocol](docs/protocol.md)).

## For coding agents

People read one run and CI gates one run per pull request. An agent
iterates: it finds a survivor, writes a test, checks whether the wekufe is
dead, and repeats. kalku is built for that loop.

```sh
kalku run lib/thing.ex --format agent   # survivors as compact JSON, each with a hint
kalku cast <wekufe>                     # re-cast just that one, against a warm kalku
kalku info agents --snippet             # lines to paste into CLAUDE.md / AGENTS.md
```

- **Everything needed to act in one object:** file, line, enclosing function, the change, the source around it, the tests that cover it, and a hint. Hints come from a fixed template per spell (*"no test tells `i == 0` apart from `i > 0`"*), not from a model.
- **MCP:** `kalku mcp` serves `kalku_run`, `kalku_cast`, `kalku_show` and `kalku_propose_equivalent` over stdio to Claude Code, Cursor and similar hosts. There is deliberately no tool that suppresses, excludes or ignores anything. [How to install it](#as-an-mcp-server).
- **Guardrails:** an agent can only *propose* an equivalent mutant; a person has to accept it. Suppressions added in a pull request appear under their own heading in every report. A test only counts as killing a wekufe if it passes on the original code. A timeout never counts as a kill.

## How it works

```
             kaikai side                          kalku
  ┌───────────────────────────────┐     ┌──────────────────────┐
  │ plan · schedule · cache       │────►│ kalku[elixir] × N    │  warm BEAM nodes,
  │ score · report · gate CI      │◄────│ kalku[kaikai]        │  project loaded once
  └───────────────────────────────┘     └──────────────────────┘
                  versioned NDJSON protocol
```

1. **Baseline.** Run the suite once and record which tests cover which lines. A test that already fails judges nothing, so the run goes on without it and names it in every report, beside a score that is then of the tests that pass; such a run exits `2`. If nothing passes, stop.
2. **Plan.** Find the places where each spell applies, using the language's own parser rather than regexes. Skip lines no test covers and mutants declared equivalent.
3. **Cast.** Load each wekufe into a warm kalku and run only the tests that cover it. Stop at the first failing test.
4. **Report.** List the survivors first. The score comes after as context. Timeouts and crashes are reported separately and never counted as kills.

Warm workers are the point. A timeout is aborted inside the running VM, and a worker is restarted only when it stops responding. A cast also has a memory ceiling (`memory_limit_mb`; by default a quarter of the machine shared between the workers): a wekufe that allocates without limit ends as `crashed` instead of taking the machine, and what the kalku started is ended with it. After the first run, a warm session only re-casts what changed, which makes watch mode and fast CI possible.

## The cast

In Mapuche belief, a *kalku* is a sorcerer who works in a hidden cave, the *reni*, and commands the *wekufe*, spirits that bring harm. kalku borrows that cast:

| Term | Meaning |
|---|---|
| **kalku** | a worker bound to one language, which knows how to break code in that language |
| **wekufe** | a mutant: your program with exactly one defect cast into it |
| **kalkutun** / **spell** | a kind of defect: drop a `case` clause, shift `>=` to `>`, swap `and` for `or`, … *Kalkutun* is the harm a kalku works; code and protocol say `spell` |
| **reni** | an isolated workspace where wekufe are cast. Your working tree is never touched |

Reports use plain words (`killed`, `survived`, `timeout`) so a CI log reads without the glossary.

## Languages

| Language | kalku | How |
|---|---|---|
| Elixir | native | kalku owns the loop: warm BEAM nodes, in-memory loading, coverage-based test selection |
| kaikai | native (thin) | built on `kai mutate`; this is how kalku tests itself |
| Rust | native | sites come from `syn`, Rust's own parser; the **2024 edition only** (Rust 1.85 or later). It finds sites and casts them, answers `abort` in place, and selects tests by coverage where the LLVM tools are. A crate whose build reads files beside it (`include_str!("../../docs/x")`) sets `copy_from = ".."` under `[rust]`, so the copy in the reni holds them |
| Python | native | sites come from `ast` and `tokenize`, Python's own parser; it runs in the **project's own interpreter** (3.12 or later) with the standard library only. Every run of the suite is a forked child, so `abort` is a kill and a wekufe never leaks; coverage per test comes from `sys.monitoring`; the project's own pytest options are kept |
| Java | native | sites come from `javac`, the project's own compiler, through its public tree API; it runs on the **project's own JDK** (11 or later) with no dependencies. It builds the project with Maven in the reni, compiles each wekufe in memory, and runs the tests in a JVM of their own: JUnit 5 or later, JUnit 4, or TestNG. Maven or Gradle, one module or several |
| Go | native | sites come from `go/parser`, Go's own parser; it runs the **module's own `go`** (1.21 or later) and is one static binary of the standard library. A wekufe reaches `go test` through `-overlay` and is never written to a file; coverage per test comes from Go's cover tool, credited by function; only the packages whose tests are built from the mutated one run anew, and `abort` ends the cast's process group |
| TypeScript | native | sites come from the TypeScript compiler's own parser, bundled in the kalku, which reads JavaScript too; it runs on the **project's own Node** (20 or later) with the project's own **Vitest** (3 or later) or **Jest** (29 or later). The wekufe is handed to the runner in memory, through a Vite plugin or around the project's Jest transformer, so nothing is written to the project; coverage per test comes from counters the kalku puts in each statement, served the same way; `abort` ends the run's process group |
| C and C++ | native | one kalku for both: sites come from **Clang's own parser**, through the libclang the machine has, with each file's flags from the build's `compile_commands.json`, so a `.c` file is read as C and a header as whatever the command that compiles beside it compiles; a **CMake** project (3.21 or later) is configured and built with its own toolchain in a copy in the reni, and judged by **CTest**. A cast recompiles what the mutated file reaches, a header included; a test that fails is the kill, one that ends by a signal is `crashed`; `abort` ends the build's or the run's process group. A test is a CTest test, so a suite of test executables — plain, or written with Unity, CMocka or Check — is judged executable by executable, while a Catch2 or doctest executable CTest runs whole is asked for its cases and judged case by case. Under Clang, each test is credited with the lines it ran, from a second build with source-based coverage, so a wekufe faces only the tests that reach it; under GCC the baseline says why there is no coverage |
| others | driver | wraps an existing framework (Stryker, …), normalizes its results, and recomputes the score |

## What works today

| Piece | State |
|---|---|
| **`kalku init`** — detects the language, writes `.kalku.toml` and the summoning script | done |
| **`kalku run <files>`** — measures those files and reports survivors | done |
| **`kalku cast <wekufe>`** — re-cast one wekufe, and `kalku show` to read it back | done |
| **`kalku propose-equivalent`** — an agent proposes, a person accepts | done |
| **`kalku info`** — spells, outcomes, formats and the agent loop, in the binary | done |
| **`kalku mcp`** — the four agent tools, over stdio | done |
| **`kalku serve`** — the client protocol on a `0600` Unix socket, streaming a run as it happens | done: one client at a time |
| **Warm sessions** — the pool a project was measured with survives the run, is told to `reload` what changed, and is replaced only when it cannot take the change | done |
| **Protocol** — both directions, canonical NDJSON, fixtures for every message | done |
| **Core** — planner, test selection, outcomes, score, gate, equivalents, `.kalku.toml`, sharding, changed lines | done |
| **Reports** — human, JSON, GitHub annotations, and `agent` NDJSON with per-spell hints | done |
| **Orchestrator** — kalku pool, scheduler, timeout escalation (abort → reset → kill), restart budget, cancellation | done |
| **Elixir kalku** — sites, `prepare`, `baseline` with per-test coverage, `cast`, `abort`, `reset`, `reload` | done: every protocol message but `delegate` |
| **kaikai kalku** — the one kalku measures itself with | done |
| **Rust kalku** — sites for `arm`, `compare`, `connect`, `negate`, `literal`, `return` (opt-in) from `syn`, behind the kalku protocol | done: finds sites |
| Rust kalku: `prepare`, `baseline` and `cast` in the reni, `abort`, `reload`, per-test coverage with LLVM | done |
| Rust kalku: `kalku init` for Cargo projects, shipped in the release | done |
| **Python kalku** — sites from `ast`, `prepare`/`baseline`/`cast` in forked children, `abort`, per-test coverage with `sys.monitoring`, `kalku init`, shipped in the release | done |
| **Java kalku** — sites for `arm`, `compare`, `connect`, `negate`, `literal`, `call`, `return` (opt-in) from `javac`, behind the kalku protocol, on Java 11, 17, 21 and 25 | done: finds sites |
| Java kalku: `prepare`, `baseline` and `cast` in the reni for a Maven project | done |
| Java kalku: `kalku init` for Maven and Gradle projects, shipped in the release | done |
| Java kalku: `abort`, by ending the JVM the tests run in | done |
| Java kalku: `reload`, compiling an edited source with its module and the modules that use it, so a watch keeps its kalku | done |
| Java kalku: per-test coverage, counted by JaCoCo and withheld wherever it cannot be trusted | done |
| Java kalku: Maven projects of several modules; a site is judged by the tests of every module that uses its own | done |
| Java kalku: Gradle builds, asked by running them with a script added from outside the project | done |
| Java kalku: projects that test with JUnit 4 or with TestNG, run through their JUnit Platform engines | done |
| Java kalku: several workers, whose Maven builds take turns against the one local repository they share | done |
| **Go kalku** — sites for `arm`, `compare`, `connect`, `negate`, `literal`, `call`, `return` from `go/parser`; `prepare`, `baseline` and `cast` in the reni through `-overlay`, `abort`, `kalku init` for Go modules, shipped in the release | done |
| **TypeScript kalku** — sites for `arm`, `compare`, `connect`, `negate`, `literal`, `call`, `return` (opt-in) from the TypeScript parser, in TypeScript and JavaScript; `prepare`, `baseline` and `cast` through the project's own Vitest or Jest with the wekufe served in memory, `abort`, `kalku init` for projects with a `tsconfig.json`, shipped in the release | done |
| **C and C++ kalku** — sites for `arm`, `compare`, `connect`, `negate`, `literal`, `call`, `return` (opt-in) from Clang's parser, in C and C++ sources and headers; `prepare`, `baseline` and `cast` with the project's own CMake build and CTest in the reni, `abort`, `kalku init` for projects with a `CMakeLists.txt`, telling C from C++ by what it asks CMake for, shipped in the release | done, with coverage per test under Clang and a baseline that runs only what changed; projects built without CMake are not yet |
| **Per-test coverage used by a run** — a wekufe is cast against the tests that reach it | done: Elixir, Rust, Python, Java, Go, TypeScript, kaikai |
| **A baseline that runs only what changed** — tests whose kalku fingerprints them as unchanged are reused from a store kept per repository, outside the project | done: Go, Elixir, TypeScript, Python, Rust, kaikai, Java, C and C++ |
| **Outcomes kept between runs** — a kill is recalled while the test that killed it is unchanged, a survivor while the same unchanged tests judge it, so a second run casts only what a change can affect | done: wherever the baseline runs only what changed |
| **A baseline scoped to the files a run is about** — the tests that may reach them run first, and the rest of the suite only when a wekufe is left unkilled or a site unreached | done: Elixir |
| **Parallel workers in an Elixir project** — a build of its own for each, and a test database of its own through `MIX_TEST_PARTITION` and the project's `test` alias | done |
| **Survivors shown as they are found** — on a terminal, each one as the report will show it, once nothing left in the run can change it | done |
| **`--since <ref>`** — measure what a change touched, and block on holes it introduced | done |
| **`--sample <n>`** — a score of the whole project from part of it, with the range it lies in | done |
| **`--tests <file>`** — each wekufe judged by the tests of some files alone, to see what one test file catches by itself | done |
| **`--watch`** — run again on every save, until interrupted; the kalku stay warm between runs and reload what each save changed, and the incremental baseline keeps the suite to what the change can reach | done |
| **`[score] ratchet`** — the score of the whole project may not drop below the baseline stored with `--store-baseline` | done |
| **`kalku merge`** — the reports of `--shard` jobs combined into the whole project's, held to the threshold and the ratchet, refused unless they are every part of one plan | done |
| **`--all` and `--shard i/n`** — the whole project, in parts, for a nightly run | done: a shard says it is one and is not held to the threshold |
| **`kalku_elixir` on Hex** — the Elixir kalku installs like any dependency | done |
| **Release binaries** — `brew install`, or a tarball per platform, built and checksummed by CI | done |
| macOS on Intel, Linux on arm64 (waiting on a kaikai toolchain for them) | not yet |

Both kalku are driven end to end by their own test suites, over real pipes, against real fixture projects — and kalku measures its own suite through the kaikai one (`make self-mutate`).

## In CI

A pull request is gated on what **it** introduced, not on a global score
that punishes whoever touches a file with old debt:

```sh
kalku run --since origin/main
```

That measures only the lines the change touched, and exits `1` when it
introduced a hole: a wekufe that survived on one of those lines, or code on
one that no test reaches at all. Old debt elsewhere in the same file does
not block it. Exit codes separate *"your tests have holes"* (`1`) from
*"kalku could not measure"* (`2`), and `2` is what you get when git cannot
tell what changed — a gate that read that as *"nothing changed"* would pass
every pull request it could not read.

The change is measured from where the branch left `origin/main`, and the
working tree counts, so a change still being written is judged the way it
will be committed. A CI checkout needs enough history to find that point
(`fetch-depth: 0` for `actions/checkout`).

A run asked about a change casts all of it. If you pass `--limit` and it
cuts the change short, a clean result is not an answer, and the run exits
`2` rather than passing over lines nobody looked at.

## Documentation

- [`docs/design.md`](docs/design.md): architecture, run lifecycle, outcomes and score, spells, equivalent mutants, CI, distribution.
- [`docs/protocol.md`](docs/protocol.md): the kalku and client protocols.
- [`CLAUDE.md`](CLAUDE.md) and [`.claude/rules/`](.claude/rules/): project principles and conventions.

## Building

Requires [kaikai](https://kaikai-lang.org/) (version in `.kaikai-version`), plus [`km`](https://github.com/lnds/kimun) and `jq` for the quality gate.

```sh
make build     # _build/kalku
make test      # kaikai tests, and the Elixir kalku's
make ci        # kaikai side: format check, lint, build, tests, km quality gate
make check     # everything: `make ci` plus the Elixir kalku's tests
```

### Releasing

`cz bump` writes the version and the tag; pushing the tag is what
releases. `.github/workflows/release.yml` then builds a tarball on each
platform's own runner — nothing cross-compiles — unpacks it and runs the
binary before publishing, and attaches the tarballs, their checksums and
the Homebrew formula to the release.

```sh
cz bump
git push --follow-tags && git push origin "v$(cat VERSION)"   # cz tags are lightweight
```

The formula is generated by `tools/brew-formula.sh` from the checksums of
the files being published, so it cannot name a tarball it did not see.
The tap in [`lnds/homebrew-kalku`](https://github.com/lnds/homebrew-kalku)
picks it up from the release assets with its own token, on a daily schedule, so
the formula can trail a release by up to a day — there is no
credential for another repository kept here.

`make dist` builds the same tarball locally, for this machine's platform.

The tag publishes both halves: the binaries here, and `kalku_elixir` to
Hex from the same version (`HEX_API_KEY` as a secret; without it the step
says so rather than failing). They are installed separately, so a version
they do not share is a version someone has to reconcile — and the
handshake refuses a mismatch by naming which half to move.

### kalku measured by kalku

`make self-mutate` casts wekufe into kalku's own sources through the
kaikai kalku and reports what its suite did not notice:

```
src/kalku/core/shard.kai:30  literal  shard.wrap32/1
  - 4294967296
  + 0
  covered by 189 tests
  No test depends on the exact value `4294967296` in `shard.wrap32/1`.

score 40% · 2 killed · 3 survived · 1 compile error
```

One module at a time, and slow on purpose: kaikai has no warm runtime to
reload into, so every wekufe rebuilds the package and runs the tests that
reach its line. `SELF_MODULE`, `SELF_LIMIT` and
`SELF_WORKERS` choose how much to measure and how hard. Leave the working
tree alone while it runs — each worker copies the project when it starts,
so an edit mid-run gets measured.

The Python kalku measures itself the same way, from `adapters/python`, where
`.kalku.toml` and `.kalku/summon` are kept, with its own `.pyz` on the
`PATH` (`make adapters/python/dist/kalku-python`):

```sh
cd adapters/python && kalku run --limit 0 src/kalku_python/service.py
```

It has a warm runtime and per-test coverage, so a module takes minutes. The
one wekufe it cannot tell apart from the original is proposed in
`.kalku/equivalent.proposed`, with its reason, for a person to accept.

The Go kalku measures itself from `adapters/go`, with its own binary on the
`PATH` (`make adapters/go/bin/kalku-go`):

```sh
cd adapters/go && PATH="$PWD/bin:$PATH" kalku run --limit 0 kalku/source.go
```

A file takes a few minutes, most of them the baseline: coverage runs each
test alone, and the tests that drive a real kalku over a pipe take seconds
each. Those tests start a binary built from the copy, which a wekufe never
reaches, so they are credited with nothing of it.

The kaikai side's run happens nightly (`.github/workflows/self-mutate.yml`, also
startable by hand with a module and a limit) and its report is attached to
the run. It is advisory: a gate that blocks a pull request has to measure
the lines that pull request changed, and that does not exist yet.

## License

Licensed under either of [Apache License, Version 2.0](LICENSE-APACHE) or
[MIT license](LICENSE-MIT) at your option — `MIT OR Apache-2.0`, the same
terms as kaikai. Apache-2.0 is there because it grants patent rights
explicitly, which is what a company's review asks for; MIT is there
because it is short. Unless you state otherwise, a contribution you
submit for inclusion in kalku is dual licensed on those terms, with no
additional conditions.

## Contributing

[`CONTRIBUTING.md`](CONTRIBUTING.md) has the whole of it. The short
version: open an issue before anything larger than a fix, one pull
request does one thing, every fix brings a fixture that reproduces the
bug, `make ci` has to pass, and code and commits are in English with
[Conventional Commits](https://www.conventionalcommits.org/).
