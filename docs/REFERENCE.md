# Reference

Everything public in `qc.ie`. `g` is a generator throughout: one from this library, a function of no arguments that
draws, a list or dict of generators, or any other value, which stands for itself. Ranges include both ends.

## Running

| | |
|---|---|
| `check(gen, prop, **settings)` | Test `prop` on values of `gen`; prints a report and returns the result, a dict |
| `must(gen, prop, **settings)` | The same for a test in some other framework: silent, and raises the report on a failure |
| `again(**settings)` | The last failure, once more |
| `recheck(gen, prop, choices, **settings)` | The one example these choices give |
| `last_failure()` | Its `gen`, `prop`, `choices`, and the `settings` that `again` gives it, as a dict |
| `report(r)` | The report of a result, a list of lines |
| `rerun(choices)` | Choices as the rerun line writes them |
| `suite(tests, **settings)` | Run a dict of name -> `[gen, prop]` or `[gen, prop, settings]`; a list with a row for each. A mistake in one entry is that entry's failure, `mistake`, and the others still run |
| `given(name, gen, **settings)` | Decorate a property to add it to what `main` runs: `@qc.given("name", gen, n:500)`; several generators go in a list. A wrong call stops the script, but a misspelt `@qc.givn` does not: see [Wrong calls](#wrong-calls) |
| `main(argv, tests, **settings)` | Run `tests`, or what `given` collected, and exit with the number that failed; with nothing to run, an error. `count:12` says how many properties there are to be, before `--only`; with any other number nothing is run |

`gen` is one generator, for a property of one argument; a list, one for each argument; or a dict, by the arguments'
names. Every name must be a parameter, one with a default included, and every parameter without a default must have a
generator; but a property with one parameter that is not among the names gets the whole dict. So does what `like` makes of a dict: for `like({"x": 1})`, a property of `x` gets the int, and one of `d` the dict. A list is always one for each
argument: for a property of a constant list, write `qc.just([1, 2])`. If `prop` is `None`, the check is that
generating does not fail, which is how a state machine is run.

A property passes with `True`, `None`, an empty list, or a list or matrix of bools that is all true. `False`, an
error raised or given, and any other value are failures. An error value that the property stores and never looks at is
not seen.

Three things that Shakti does to a property:

- **A method taken from an instance loses the instance**, so `check(gen, c.ok)` calls `ok` without `self`. Write `lambda x: c.ok(x)`.
- **`eval` runs at the top level of the script or module that calls it**, and what a program binds stays bound. One that
  binds `qc`, or a name that the property uses, breaks the examples after it. Give the names in generated programs a prefix that nothing else has, such as `v_`.
- **An input that crashes the interpreter ends the suite**, and so does code under test that calls `exit`, with `exit(0)` as a success; one that never returns
  stops it for good. Run the suite with `--crash` and each is a failure like any other: see [Crashes](#crashes).

`main` reads `--seed`, `--tests`, `--size`, `--secs`, `--shrinks` and `--verbose`, each with a number (`--secs 0.5`, `--seed -3`)
that goes for every property, whatever its own settings say, and `--only TEXT`, which keeps the properties with `TEXT` in their
names; given again, those with either text. `--crash`, which has no value, is the setting `crash`, and `--limit` goes with it. Pass it `argv`, since a module cannot see it.

### Crashes

With `crash:True`, or `--crash` on the command line, a suite runs its properties in another process, and a property that ends that process is a failure
that has a report: which property, which input, how it ended, and the line that runs it again. The input is shrunk, and saved for the
next run, and the properties after it are run. So is one that never returns: it is stopped when one example has taken longer than the setting `limit`.

```python
def root(n):
    x : n
    while True:
        y : (x + n // x) // 2
        if y = x:
            return x
        x : y
def quit(x):
    exit(0) if x > 20 else None
qc.main(argv, {
    "the root of a square": [qc.ints(1, 99), lambda k: root(k * k) = k],
    "a call that ends the script": [qc.ints(0, 1000), quit],
    "root ends": [qc.ints(1, 1000), lambda n: root(n) * root(n) <= n],
    "one that comes after": [qc.ints(), lambda x: x = x]
}, crash:True, limit:1)
```
```text
ok   the root of a square: 99 tests, every input tried (seed 7)
FAIL a call that ends the script
     FAIL died after 1 test, 2 shrinks (30 attempts, seed 7)
     x: 21
     it ended the process: exit(0)
     rerun: qc.recheck(gen, prop, [21])
FAIL root ends
     FAIL died after 4 tests, 0 shrinks (3 attempts, seed 7)
     n: 3
     it was stopped: no end in 1 second
     rerun: qc.recheck(gen, prop, [3])
ok   one that comes after: 100 tests (seed 7)
2 of 4 properties ok
```

What to know of it:

- **The script is run again**, from its top, once for the whole suite, and for each death some five times more, and once for each step of shrinking. It must come to the same suite with the same properties each time, so
  what it does before that should be quick, and harmless when repeated. What it prints before the suite is shown once, but what it, or a program that it starts, writes there to the standard error comes again with each run of the suite: the first, and one more after each death. What it draws at random must be the same too: say `qc.seed(1)` before `example` or `sample`. What properties print is shown for the first run of the suite, and not when a death is looked into. The
  script finds nothing on its input there.
- **What a property does to the script's own values is gone afterwards**, as it was done in another process: a list that properties add to is empty after the suite, and one that dies starts the next with the values that the script gave them. Write to a file what is to be kept.
  The rows, `last_failure`, `again` and `mask_hits` are as they are without `crash`, in the processes that come later too; after a death, `again` ends the script as the property did.
- **It takes time when something dies**: a process for each step, about 0.1 s when little else runs and up to half a second on a busy machine, with 5 to 30 steps for most inputs. Lists of lists, or a long input, may take 100 steps. `secs` or `shrinks` limits it, and `shrinks:0` has the input as it was found.
- **For one property**, or in a script that has more to do, `r : qc.suite({"name": [gen, prop]}, crash:True, argv:argv)` gives its rows and goes on. `check`, `must` and `recheck` run where they are called, and do not take `crash`.
- **`limit`** is in seconds of the clock on the wall, 10 unless set, for one example: drawing it and running the property, but not what the library does before, after or to write it down. A property that is asked for its parameters, which runs one that takes any (`*xs, **kw`), has the same limit. The script's own code, up to the suite, has none, and a crash there is not caught: a generator is made there, and drawn from in the properties. `None` is no limit. On a machine with much else to do, or for examples that take seconds, give more. An example is never stopped
  sooner, and at the default limit most often two to three seconds after. When one is stopped, so are the processes that it started, but for any that have let go of their parent. If one cannot be stopped, the script says so about ten seconds after the limit, and ends.
- **Shrinking keeps to one end**: an input that ends the process with another signal or status is not taken, unless `same` is `False` (the report then says how the input that it shows ended), and one that fails without ending it never is. Signals 10 and 11 (7 and 11 on Linux) count as one, a bad use of memory. It is done within `shrinks` and `secs`. For
  one that never returns each step takes the `limit`, so without `secs` it is given 20 times the `limit`.
  It is the same shrinker, started again after each step, so it may end at another input than for an ordinary failure, now and then a longer one.
- **It must happen again to be believed.** The input that is reported has ended a new process that ran nothing else. One that depends on what ran before it, or on chance, is reported as `flaky`, with what is known: the seed, and the input that was running if the same seed ends it again.
- **How it ended** is what a shell says, so an `exit` with a status above 128 is told as a signal.
- **A death while another failure is being shrunk**, or shown, is what the report is about, and says so. With `shrinks:0` you most often see the other one.
- **A crash that you know of**: `xcrash:"F17"` in the settings of the property, or in `given`. It is ok while the property ends its process or never returns, and not when it fails in the ordinary way, or passes. When it has failed, and the process ends after that, while the failure is being shrunk or shown, it is the failure that you see and that is saved, with the simplest input that was found by then. A run in which it dies first is ok, whatever would have come later: so it is when an earlier run has saved a death, which is tried first, and when the process ends inside the property, be it as `eq` puts a difference into words. Without `crash` such a property is not run, and is not ok. `xfail` does not cover a death.
- **The input is shown** as text that was written down before the property ran. When the generator itself is what crashes there is no input to show, only the choices.
- Without `crash`, a saved input that ended an earlier run is tried first all the same, and ends this one too; a line that says so comes before it.
- It needs `sh`, `awk`, `mkdir`, `rm` and `sleep`, and on Linux `readlink`, as the systems have them, and an interpreter that may start processes; without, the script stops and says so. For a `limit` it needs `/proc`, or a `ps` that knows `-A`, `-o` and `-p`: with neither the script stops before the first property, and runs with `limit` set to `None`. The time it adds to a run in which nothing dies is one start of the script, about 0.1 s, and a few milliseconds for each property.

Without `crash`, the status of a script does not tell a suite that ended from one that called `exit(0)` on the way. The last line does, `12 of 12 properties ok`: `shakti suite.ie > out.txt && tail -1 out.txt | grep -q "properties ok"`.

### Wrong calls

In Shakti a call with the wrong arguments, or of a name that is not there, gives an error value. As a statement of its own it stops the script,
or fails the property that it is in. Stored, or used as a decorator, it is silent: `r : f(1, 2, 3)` goes on, and `@f(1, 2, 3)` puts the error in the place of the
function below. So `given`, `check`, `must`, `again`, `recheck`, `suite`, `main`, `known`, `unmask` and `join` look at their arguments and raise, which stops
the script in either place. Two things they cannot see:

- **A misspelt name**, `@qc.givn("a", g)` or `r : qc.chek(g, p)`: the property is never registered, or never run, and the suite passes without it. Tell `main` how many
  properties there are, `qc.main(argv, count:12)`, or look at the number in its last line. Call `check` as a statement, or use what it gives.
- **A call stored inside a property**, `x : qc.cover("a", 5)`. Write `note`, `label`, `cover`, `assume` and `eq` as statements.

### Settings

Set them for every check in `qc.cfg`, or by name in a call.

| setting | default | |
|---|---|---|
| `n` | 100 | tests in a run |
| `nmax` | `None` | the most a run may take while a coverage question is open; `None` is `10 * n`. One under `n` counts as `n` |
| `seed` | `None` | an int; `None` takes one from the clock. One gives the same run as itself plus a multiple of 2^62 |
| `size` | 50 | what examples grow to over a run: see [Size](#size) |
| `shrinks` | 2000 | the most attempts at shrinking; 0 turns it off. Each takes about as long as a test of that input, so for a large one `secs` is the better limit |
| `disc` | 10 | give up after more than `disc * n` discards, or `disc` for each test made when coverage takes the run past `n`; or, while no example at all has been kept, after more than `n + 10 * disc` |
| `tries` | 50 | draws a filter makes before it discards the example, at least 1, as `depth` and `choices` are |
| `depth` | 100 | how deep generators may nest before the example is discarded |
| `choices` | 8192 | how many choices an example may make before it is discarded |
| `secs` | `None` | stop drawing after so many seconds, though not before one example has run. A failure is then shrunk for as long again at most, which `unfinished` tells |
| `same` | `True` | a shrunk example must fail with the same message, but for the values in it that are of the input. See [One failure or two](#one-failure-or-two). When a simpler input fails in another way the report says so |
| `clamp` | `True` | a replayed choice out of its range is moved into it; `False` discards |
| `db` | `".qc"` | the directory for the failures of named checks, made when there is one to save, with those above it; `None` for none |
| `name` | `None` | the name a failure is saved under, with the settings it needs: a file for each name, however alike two are. `suite` and `main` name each entry |
| `rows` | 20 | rows of a table that a report shows |
| `v` | 1 | 0 prints nothing; 2 has `suite` print the labels of passes too; more is as 2 |
| `rerun` | `True` | end a failure's report with the line that reruns it |
| `crash` | `False` | for `suite` and `main`: run the properties in processes of their own, and catch one that dies. See [Crashes](#crashes) |
| `limit` | 10 | with `crash`, the seconds one example may take before it is stopped, or `None` |

### Results

| key | |
|---|---|
| `ok` | did it pass |
| `why` | `ok`, `falsified`, `error` (in a generator), `gaveup`, `cover` or `stuck` (a machine in which no command ever ran) |
| `stop` | `n`, `exhausted`, `cover`, `nmax`, `secs`, `fail` or `gaveup` |
| `n` | tests that passed |
| `x`, `args` | the counterexample: a dict by name, and a list in order |
| `err` | the message of the failure; `false` when the property was false |
| `diff`, `notes`, `trace` | what `eq` found, what `note` was given, the steps of a machine |
| `choices`, `size`, `seed` | what reproduces it |
| `settings` | those of `size`, `choices`, `depth` and `tries` that it needs and that are not what `qc.cfg` has, or not what the library comes with; the rerun line has them |
| `hint` | the message of a simpler input that failed in another way, or `""` |
| `first` | the message of the failure as it was found, when the one that is reported differs from it in more than values of the same kind (`[]` for `{}` or for a number, a sign more), or, with `same:False`, in anything else; or `""` |
| `unfinished` | why shrinking stopped before it had no more to try, or `""`: the setting `shrinks` was reached, or `secs` |
| `unsaved` | why the failure could not be saved in `db`, or `""` |
| `shrinks`, `attempts`, `hist` | simplifications made, examples tried, and each step that got somewhere |
| `cover` | a row for each label: `label n pct need lo hi state ok`; `state` is `met`, `low` or `open` |
| `disc` | why examples were discarded, and how often. The first line of a report has it too, unless the property failed |
| `known` | how many of the examples that passed each mask excused |
| `flaky` | the failure does not come every time with the same choices. If it did not come the second time it was not shrunk |
| `saved` | it is the failure that an earlier run saved under this name, tried first. The report says so in place of the seed, which had no part in it |
| `unran` | the commands of a machine that never ran in the run; the first line of a pass has them too |
| `stale` | (`recheck`) the choices no longer fit the generator. The report says so, of a pass too: it was another input that passed |
| `secs` | time taken |

A run stops at the first failure; when every input has been listed, if the choices that make them go together in at most `n` ways; or at `n` tests, unless the rate
of a `cover` is still in doubt.

### One failure or two

Shrinking must not end at another fault than the one that was found, and has only the messages to go by. A number, a str of the input, and a list or dict of these count as values, and may change.
Two failures are taken for one when their messages have the same words in the same order, and between two words either both have a value, or neither has and the signs are the same; a str may be missing, since it may be empty.
When the two differ in more than values of the same kind, down to the signs, the report has the line `before shrinking the message was: ...`, and `first` that message: most often it is the same fault, and the message only got shorter.

The strs of an input are those anywhere in it (a key, a field), in what `draw` gave the property, and in the inputs, answers and models of a machine. What the report cannot tell, and does not say:

- messages that differ only in numbers are one: `error 404` and `error 500`, `rule 1 broken` and `rule 2 broken`;
- so are two whose only different word is a str of the input: `add failed` and `mul failed`, when the input is a list with `"add"` and `"mul"` in it. The same goes for a word that touches a number, when a str of the input has it with some of the digits: `code 40x` and `code 40y`, with `"0x"` and `"0y"`.

Give such faults messages that differ in another word.

### What `cover` promises

A requirement fails only when the examples could hardly have come from a generator that meets it. The test may be made
after every example without misleading: if the true rate is the one asked for or more, a label fails wrongly in less than
one run in a million. For 100 percent a single miss is a failure. The other way there is no such promise: a rate
somewhat too low may pass. A rate counts as `met` when the low end of its 95% interval (`lo`) reaches what was asked; when
neither is clear after `nmax` tests the run passes and the report says `undecided`, on its first line too.

The rate is that of the examples the generator draws at the full size and the property does not discard. The small examples that a
run begins with have other rates, and so have those of a listing of all inputs, so neither counts. Once a property has called
`cover`, the run draws at the full size and counts every label, afresh, from the next example on; after a listing it draws `n` more. So
the counts are of fewer examples than the tests: by a few when each example calls `cover`, by more when it is
first called later.

### Size

A run begins with small examples and grows them to the setting `size`, with every example drawn, kept or discarded, so a filter or an `assume` that refuses small ones is soon past them. `sample` does the same. Where a generator is given no most, that is its least plus the size:
of the items in a list or a str, the rows of a table, the nodes of a tree, the steps of a machine. In a list or a table it is
smaller, so that nested values stay moderate. A most that is given does not depend on the size: at the full size it can come up,
in nested lists too, and on the way there it grows with the run. The last quarter of a run is at the full size. So with the default size `lists(g)` has up to 50 items and
`lists(g, 0, 200)` up to 200.

A length is as likely as another, so a given one takes a run some times as long to come up: `lists(g, 0, 200)` has 200
items about once in 200 examples of full size. An example of more than `choices` choices is discarded, whatever its generator was given; an item
of `lists(ints())` takes two. That many choices take about a second, so a generator that is often too large makes a slow run: `secs` ends it.

"Every input tried" is said of a generator's own inputs only, and not when one was discarded as `toolarge` or `toodeep`. When it is the size that ends a list, or a generator
asks for the size, the run samples instead.

## Generators

Each shrinks towards the value given last.

| | |
|---|---|
| `ints(lo, hi, origin)` | an int; any at all without a range. Towards the origin: 0, or the end nearest it. `lo` may be a function of the size that gives `[lo, hi]` |
| `widening(lo, hi)` | such a function: from `[lo, lo]` to `[lo, hi]` as the size grows |
| `bools(p)` | `True` with probability `p`; towards `False`. `p` is from 0 to 1 here, in `optional` and in `recursive`; anything else is refused, as a percentage would be |
| `floats(lo, hi, special:False)` | a finite float; with `special`, also nan, the infinities and `-0.0`. The ends of a range, and 0 if it is inside, come up often, but not the ends of one that goes past 4e18. In a range whose ends are both under 4e18 the values are multiples of powers of two, so that one with 0 in it gives nothing nearer 0 than a 2^62nd of its greater end, but 0. Towards whole numbers near 0. An end that is an int past 2^53 is rounded to a float |
| `strs(alphabet, lo, hi)` | a str of `lo` to `hi` characters; `qc.AZ` (letters, digits, space) if no alphabet is given, `qc.BYTES` for any byte but 0. Towards `""` and the first characters |
| `chars(alphabet)` | a char |
| `dates(lo:"1970-01-01", hi:"2069-12-31")` | a date from one to the other, given as dates or `"2024-02-29"`, and `datetimes` likewise, with the same two days if they are left out. The days go from 1900-01-01 to 9999-12-31. One outside, or that there is not, such as `"2024-02-30"`, is refused |
| `times()` | a time of day |
| `datetimes(lo, hi)` | a datetime on such a date |
| `elements(xs)` | an item of a list, vector or str, or a row of a matrix; the first |
| `one_of(gs)` | a value of one of the generators; the first |
| `frequency(ps)` | the same from `[weight, generator]` pairs |
| `optional(g, p:0.8)` | a value of `g` with probability `p`, else `None`; `None` |
| `specials(xs, g)` | a value of `g`, or now and then one of `xs` |
| `just(x)` | `x`, even if it is a function or looks like a generator |
| `lists(g, lo, hi, unique:False)` | a list of values of `g`; a vector or matrix when a literal of them would be. With `unique` no value comes twice (see [Distinct values](#distinct-values)). Towards the shortest |
| `vectors(kind, lo, hi, of)` | a vector: `kind` is `"int"`, `"float"`, `"bool"` or `"char"`, even when empty. The floats are finite, as those of `floats()` are, in `matrices` and `like` too; for nan and the infinities, `of:qc.floats(special:True)` What `of` gives must be of the kind, or an int for a float |
| `matrices(kind, rows, cols, of)` | a matrix; `rows` and `cols` are `[lo, hi]` or a number, `[1, 4]` if left out. One of no rows has its width all the same, and is shown as `matrix[int](0 by 3)` |
| `bulk(lo, hi, least, most)` | a long `list[int]` as a single choice, for large data; quick to draw and to shrink. Up to 1000 times the size if `most` is left out. When thousands of its items matter, shrinking may reach the setting `shrinks` first, and the report says so |
| `dicts(keys, vals, lo, hi)` | a dict of `lo` to `hi` distinct keys |
| `tables(cols, lo, hi, key)` | a table from a dict of generators, one for each column; `key` names columns whose combinations are distinct, whatever kinds of column they are |
| `ascending(first, step)` | a column that starts at a value of `first` and grows by values of `step`, from 0. A number, or a date (a step is an int of days), time or datetime (of milliseconds); past the last there is, it stays at the last. Anything else is refused |
| `distinct(g)` | a column of distinct values |
| `dependent(f)` | a column whose value is drawn from `f(row)`, the row a dict of the columns before it. Write `row.at`, which is an error when no column before it has that name; `row["at"]` is then `None`, and `ints(None, 200)` means "no least" |
| `trees(leaf, node, lo:2, hi)` | a tree of up to `size` nodes, its leaves not counted; `node(kids)` builds one from the list of its children, of which each has from `lo` to `hi`: just `lo` if `hi` is left out, so two. With a `lo` of 0 a node may be without any. Towards a leaf |
| `recursive(leaf, extend, depth:4, p:0.6)` | a leaf, or a value of `extend(g)`, where `g` is the same generator a level down |
| `atoms()` | an int, float, bool, char, str, date, time, datetime or `None` |
| `errors(messages)` | an error value |
| `values(depth:3)` | a value of any type but a function, an error or an instance of a class: atoms, vectors, matrices, tables with columns of atoms, and lists and dicts of any of them |
| `like(x)` | values shaped like `x`: its type, a dict's keys, a table's columns, an instance's class and fields. An empty vector or column goes by its type. One that has none, as in `table(s:[])` or `[]`, is refused, as it does not say what it holds |

Where a function makes a value, in `map`, `composite` and `trees`, and as a machine's `start`, `run` or `next`, a class will do: `qc.ints().map(Point)`. So will one that draws in an
`__init__` without arguments, as a generator. Where the answer is a verdict or a generator it is refused, as a call of a class gives neither.

A generator `g` from this library has methods: `g.map(f)`, `g.filter(f)`, `g.bind(f)`. The same as functions, for a
generator that is a function, list or dict:

| | |
|---|---|
| `mapped(g, f)` | `f` of a value of `g` |
| `filtered(g, f)` | a value of `g` for which `f` holds; after `tries` failures the example is discarded |
| `bound(g, f)` | a value of the generator `f(x)`, `x` a value of `g` |
| `composite(f)` | a value that `f()` builds, drawing as it goes. A plain function does the same; this gives it the methods. If `f` gives a generator, that is drawn from too |
| `sized(f)` | a value of the generator `f(size)`, with the size as it is there: smaller in a list |
| `small(g)` | `g` at half the size, for whatever in it goes by the size |
| `resize(size, g)` | `g` at this size, likewise |

Drawing:

| | |
|---|---|
| `draw(g)` | a value of `g`, as part of the example: for use inside a generator, a property or a command. Elsewhere it is refused |
| `example(g)` | one value of `g`, outside a check |
| `sample(g, n:10)` | a list of `n` values, which grow as a run's examples do |
| `minimal(g)` | the simplest value: every choice at its origin. An error if there is none: a filter refuses it, or the simplest choices repeat a value where all must differ, as in `lists(ints(), 3, 3, unique:True)` |
| `seed(n)` | seed the draws made outside a check; refused inside one. A check has its own seed, and leaves this stream as it was |
| `choices()` | the choices of the last draw |
| `replay(choices, g)` | the value these give; what is out of range is moved into it, and what is missing is at its origin |
| `strict(choices, g)` | the same, but an error if there are too few |
| `is_gen(x)` | is `x` one of this library's generators |

```python
qc.seed(1)
g : qc.lists(qc.ints(0, 99), 2, 4)
x : qc.example(g)
c : qc.choices()
print(qc.same(qc.replay(c, g), x), qc.minimal(g), qc.replay([1, 7, 1, 8, 0], g))
```
```text
True [0, 0] [7, 8]
```

### Lists of numbers

Shakti packs a list of numbers when it is written out: `[1, 0.5]` is a `list[float]`, and rows of one length are a matrix. What
`lists` makes, and a column of a table, is packed in the same way, so `lists(one_of([ints(), floats()]))` gives floats as soon as one
of its items is, and `lists([ints(), floats()])` a `matrix[float]`. Where the types matter give the items as dicts, `lists({"n": ints(), "x": floats()})`, or
draw two columns.

The values of a list of generators only travel together, and keep their types: the arguments of a property, and
what `map`, `bind` or a command of a machine gets from `[ints(), floats()]`, are an int and a float.

A list that you write is packed before the library sees it. `elements([1, 0.5])` and `one_of([1, 0.5])` have no int in them, and
`frequency([[1, 0], [0.5, 3]])` gives `0.0` and `3.0`; `just` keeps an int there: `one_of([just(1), 0.5])`.

### Distinct values

`unique`, `distinct`, `key` and the keys of `dicts` go by value: numbers that are equal are one, so `1`, `1.0`, `True` and
`char(1)` are, and `0.0` and `-0.0`, in a list as well as alone. Any one of such equals may come, and the others then do not. A str and a char are not. Dicts with the same items are one in any order. A generator that has fewer distinct
values than are asked for is refused if its values can be counted, and otherwise the example is discarded.
To count the values of a set of functions, or of what shows as another does, each is compared with each: `n * n / 2` comparisons for `n` of them, some 6 seconds for 300.

### Tables

```python
t : qc.tables({
    "id": qc.distinct(qc.ints(1, 99)),
    "at": qc.ascending(qc.ints(0, 9), qc.ints(1, 5)),
    "until": qc.dependent(lambda row: qc.ints(row.at, 200))
}, 1, 6)
qc.check(t, lambda t: qc.eq(min(t.until - t.at) >= 0, True))
qc.check(t, lambda t: len(t) < 3 or t.at[2] < 9)
```
```text
ok 100 tests (seed 7)
FAIL falsified after 6 tests, 19 shrinks (534 attempts, seed 7)
t: a table, 3 rows
  id  at  until
  1   0   0
  2   4   4
  3   9   9
rerun: qc.again()  or  qc.recheck(gen, prop, [1, 0, 0, 0, 1, 0, 4, 4, 1, 0, 5, 9, 0])
```

## In a property

| | |
|---|---|
| `eq(a, b, how:"same")` | fail with a diff unless they are the same. If `a` or `b` is itself an error value, fail with that error, though both are alike |
| `close(a, b, rel:1e-9, abs_:0.0)` | `eq` for floats that need only be near; errors as in `eq`. The two are finite and not negative: near is within `abs_`, or within `rel` times the larger of the two |
| `same(a, b, how)` | whether they are, without failing. It only answers: two errors with one message are the same to it, so a name that is misspelt on both sides is too |
| `diff(a, b, how)` | where they differ: a list of dicts `path why a b`, at most 50; errors as in `same` |
| `outcome(f, *args)` | what `f(*args)` does, as data: `{"ok": True, "value": v}` or `{"ok": False, "error": message}`, raised or given |
| `note(x)` | show `x` in the report if this example fails. An error value fails it, here and in `collect` and `label` |
| `assume(ok)` | discard the example unless `ok`. Like `note`, `label` and `cover` it is refused outside a check. An `eq` that fails outside one says so in place of its diff |
| `discard()` | discard it. An example that is discarded stays so, even if a `try` or `outcome` around the call catches the error |
| `label(s)`, `classify(s, ok)`, `collect(x)` | count the example under `s`; if `ok`; under its value |
| `cover(s, pct, ok)` | the same, and ask for at least `pct` percent, from 0 to 100. That is 30 for three in ten, and not 0.3 |
| `show(v)` | a value as reports write it, with every digit of a float; an instance as `instance({"x": 1})`, by its fields, since the language does not tell the name of its class, and `<cycle>` for a dict or instance inside itself. `same` and `eq` cannot compare two of those: "recursion limit exceeded" |
| `source(v)` | text that evaluates to `v`. Only a list that is not packed, though its items could be, comes back packed, as the language has no literal for it: `[1, 2]` put together with `append` is a `list`, and its text a `list[int]` |

`how` is `"same"`: the same types and values, nan the same as nan, `0.0` not the same as `-0.0`, dicts in the same
order, empty matrices as wide as each other, errors by their messages (in `eq`, those inside a list, dict or table), instances of one class by their fields, functions if the language says so (two built-in ones, even one and itself, count as different, since it cannot compare them); `"loose"`: numbers and lists by value whatever their types, dicts in any order; or
`[rel, abs]`: loose, with floats that near.

To compare a function with a model of it, errors included, compare their outcomes. A slip that makes both sides fail alike, such as a misspelt name in what both call, then
passes, so ask as well that there are answers, with `cover`:

```python
def model(a, b):
    if b = 0:
        raise "division by zero"
    return (a - a % b) // b
def agree(a, b):
    x : qc.outcome(lambda: a // b)
    qc.cover("answers", 20, x["ok"])
    return qc.eq(x, qc.outcome(model, a, b))
qc.check([qc.ints(-99, 99), qc.ints(-9, 9)], agree)
```
```text
ok 100 tests (seed 7)
  label    n   %      needs
  answers  61  61.62  20.00
```

## State machines

`machine(cmds, start:None, stop:None, inv:None, steps:None)` is a generator. Its value is the trace, and drawing it runs the
commands, so `qc.check(qc.machine(...), None)` is the whole test. `cmds` is a dict: name -> a dict with any of

| | |
|---|---|
| `pre(model)` | can it run now; if left out, always |
| `gen(model)` | the generator of its input |
| `run(input)` | call the real system |
| `post(model, input, answer)` | was the answer right, by the model before |
| `next(model, input, answer)` | the model after; `None` keeps the one it was given, for a model changed in place. A function gives its last line, so one that ends in a call such as `model.append(x)` makes what that call gives the model, if it gives anything: end it with `return None` or `return model` |
| `w` | how likely it is to be chosen (1) |
| `errors` | `True`: an error from `run` is its answer, given to `post` and `next`, not a failure. `eq` fails with an error that it is given, so ask `same`, or have `run` call `outcome`. A command with neither `post` nor `next` has nothing to look at it, so there an error of wrong code, such as a name that is not defined, fails all the same |

The system and the model share nothing that `run` was given or gave, so each may keep it or change it. `run` has the input to itself.
`post` and `next` are given another copy of it, one for the two of them, and a copy of the answer made as soon as `run` gave it. The trace has its own copies of input, answer and model.
So an object in an answer does not change with the system: to look at one later, have a command that asks for it. The model that `start()` gives is used as it is; give one that is not a part of the system, unless `inv` is to look at the system through it.

`start()` empties the system and gives the first model (it may draw), or is that model, copied for each sequence (an instance of a
class field by field; if a field is a function that has hold of the instance, give a `start()`).
`stop()` runs after every sequence, whatever happened; an error in it is a failure, or a note if something had failed already. `inv(model)` must hold after every step. `steps` is a range for how
many; left out, up to the size. A sequence ends early when no command can run. That is a failure when it is short of
the least, and when no sequence of the run got past the first model (`why` is then `stuck`), since nothing was tested. An end state, after which no command can run, needs a least it can reach, or none.
Commands that never ran in the whole run are named in the report of a pass.
An error in `pre`, `gen` or `next` is a mistake in the test, reported as an error in a generator, with the command's name and the steps before it. The trace is in the result as `trace`: a dict for each step with `step cmd arg res model ok`.
`examples/stack.ie` and `examples/order.ie` are complete ones.

## Known findings

| | |
|---|---|
| `known(id, family, matches, tolerate)` | register a mask: `matches(case)` recognises the inputs it is about, `tolerate(case, got)` the outcome it has |
| `excuse(family, case, got)` | the id of a mask that explains this, a str, or `False`; counted in `known` and as a label |
| `unmask(*ids)` | ignore these, or `"all"`: `qc.unmask("F1", "F2")`. The variable `QC_UNMASK` does the same, with commas between. An id that no mask has by the end of the next check or suite that prints is told of there, once |
| `remask()` | use them all again |
| `mask_hits()` | the same, over all the checks of this process |

Ask `excuse` only about a mismatch, or it counts what was right. Its answer goes in an `if`, or through `bool` at the end of a property,
since a property that gives a str fails:

```python
qc.known("F1", "half", lambda x: x < 0, lambda x, got: got = x // 2 + 1)
def half(x):
    return int(x / 2)                   # rounds towards zero
def prop(x):
    got : half(x)
    return got = x // 2 or bool(qc.excuse("half", x, got))
qc.check(qc.ints(-99, 99), prop)
```
```text
ok 100 tests (seed 7)
  label     n   %      needs
  known F1  29  29.00
```

In a suite, the setting `xfail:"F17"` says that a property fails for a known reason: it is ok while it does, and not
once it passes. It takes a str that names the reason, or `None` for a property that is to pass.

It covers failures, and not mistakes, which fail the suite all the same:

- a parameter with no generator, and any message that begins `qc:`;
- an error of code that is wrong in itself, in the property, in what it calls, or in a machine's `run`, `post`, `inv` or `stop`: a name that is not
  defined, `'f' is not callable` (what a call of a function that does not exist says), a method that the value does not have, an argument missing, unknown or too many.

A property that kills the interpreter has `xcrash` in its place: see [Crashes](#crashes).

A method of `None` counts as a failure, since a missing value leads to it, and so does an attribute that is not found. If one of the errors above is the finding, compare it by way of
`qc.outcome`, and the property fails with a diff. It is a failure of the property that it covers. A `cover` that is not met, an error in a generator, and a run that gives up for its discards fail the suite, and the report says which. An error that `outcome`, `same` or a `try` has taken in is not seen here, so see the property fail without `xfail` first.

## More than one module

| | |
|---|---|
| `join(other)` | make `other`, another copy of `qc`, one with this |

Shakti runs a module again for each module that imports it, so a script and a module that both `import qc` have a copy each,
with an engine, settings, properties and masks of its own. After `import qc` and `import mygens`, say `qc.join(mygens.qc)`.

**A copy that is not joined is not seen.** (It is one of two ways for a property not to run and nobody to be told. The other is a misspelt decorator: see [Wrong calls](#wrong-calls).) If a module registers properties with `given` and the script that calls `main` does
not join it, they never run, the suite passes without them, and nothing says so: one copy has no way to find another. (Only a
suite with no property at all is an error.) A mask in such a module excuses nothing outside it. A generator from another copy is refused, and
so are the `draw`, `cover` and the like of a function in it, with a message that says to join. So for a suite of several files, let one
script import them, join them from one list and call `main` with the number of properties, `count:3`, or see that the last line has it. This is
`examples/files.ie`, with `examples/files_lists.ie` and `examples/files_text.ie`, which have `import qc` and their properties:

```
import qc
import files_lists
import files_text
for m in [files_lists, files_text]:
    qc.join(m.qc)

qc.main(argv, count:3)
```

What `join` does with the state of the other copy:

- **Properties** that it has registered are added to those here. A name that is in both is an error, and then nothing is
  joined: two functions from different copies cannot be compared, so it is one even if both are from one file. Import a file of properties once.
- **Masks** are added after those here, with their counts in `mask_hits()`. Several masks may have one id, here as in one module. What the module gave to `unmask` is ignored here too.
- **Settings and the seed are the joining script's.** What the module had set in its `qc.cfg`, or with `qc.seed`, is dropped, whether or not
  the script sets the same. A property that needs a setting of its own gives it to `given`. From then on there is one `qc.cfg`: a change in either is a change in both.
- **The last failure**, for `again`, is the script's, or the module's if the script has none.
- **Copies that it had joined** itself are joined too. One of those cannot be joined by itself, past the one that joined it: that is an error.

Joining a copy twice does nothing. Each copy takes about 300 of the interpreter's 4096 function slots, so ten modules or so may import it in one process.

## Messages

| in a report | |
|---|---|
| `qc.eq` | `eq` or `close` found a difference |
| `qc.post`, `qc.inv`, `qc.run ...`, `qc.stop ...` | a machine's answer was wrong, its invariant broken, its call or its `stop` an error |
| `discard`, `toolarge`, `toodeep` | why examples were discarded: `assume` or a filter, the setting `choices`, the setting `depth` |
| `overrun`, `misaligned` | (`strict`, `clamp:False`) too few choices, or one out of its range |
| `qc: ...` | a mistake in the use of the library, said in words |
