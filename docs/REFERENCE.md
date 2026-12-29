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
| `last_failure()` | Its `gen`, `prop`, `choices` and `size`, as a dict |
| `report(r)` | The report of a result, a list of lines |
| `rerun(choices)` | Choices as the rerun line writes them |
| `suite(tests, **settings)` | Run a dict of name -> `[gen, prop]` or `[gen, prop, settings]`; a list with a row for each |
| `given(name, gen, **settings)` | Decorate a property to add it to what `main` runs |
| `main(argv, tests, **settings)` | Run `tests`, or what `given` collected, and exit with the number that failed |

`gen` is one generator, for a property of one argument; a list, one for each argument; or a dict, by the arguments'
names (a property with one parameter that is not among them gets the whole dict). A list is always one for each
argument: for a property of a constant list, write `qc.just([1, 2])`. If `prop` is `None`, the check is that
generating does not fail, which is how a state machine is run.

A property passes with `True`, `None`, an empty list, or a `list[bool]` or `matrix[bool]` that is all true. `False`, an
error raised or given, and any other value are failures. An error value that the property stores and never looks at is
not seen.

`main` reads `--seed`, `--tests`, `--size`, `--secs`, `--shrinks` and `--verbose`, each with a number, and `--only TEXT`,
which keeps the properties with `TEXT` in their names. Pass it `argv`, since a module cannot see it.

### Settings

Set them for every check in `qc.cfg`, or by name in a call.

| setting | default | |
|---|---|---|
| `n` | 100 | tests in a run |
| `nmax` | `None` | the most a run may take while a coverage question is open; `None` is `10 * n` |
| `seed` | `None` | an int; `None` takes one from the clock |
| `size` | 50 | what examples grow to over a run: the most items in a list, rows in a table, nodes in a tree, steps in a machine, unless the generator is given a length |
| `shrinks` | 2000 | the most attempts at shrinking; 0 turns it off |
| `disc` | 10 | give up after more than `disc * n` discards |
| `tries` | 50 | draws a filter makes before it discards the example |
| `depth` | 100 | how deep generators may nest before the example is discarded |
| `choices` | 8192 | how many choices an example may make before it is discarded |
| `secs` | `None` | stop drawing after so many seconds |
| `same` | `True` | a shrunk example must fail with the same message, the numbers in it aside |
| `clamp` | `True` | a replayed choice out of its range is moved into it; `False` discards |
| `db` | `".qc"` | the directory for the failures of named checks; `None` for none |
| `name` | `None` | the name a failure is saved under. `suite` and `main` name each entry |
| `rows` | 20 | rows of a table that a report shows |
| `v` | 1 | 0 prints nothing; 2 has `suite` print the labels of passes too |
| `rerun` | `True` | end a failure's report with the line that reruns it |

### Results

| key | |
|---|---|
| `ok` | did it pass |
| `why` | `ok`, `falsified`, `error` (in a generator), `gaveup` or `cover` |
| `stop` | `n`, `exhausted`, `cover`, `nmax`, `secs`, `fail` or `gaveup` |
| `n` | tests that passed |
| `x`, `args` | the counterexample: a dict by name, and a list in order |
| `err` | the message of the failure; `false` when the property was false |
| `diff`, `notes`, `trace` | what `eq` found, what `note` was given, the steps of a machine |
| `choices`, `size`, `seed` | what reproduces it |
| `shrinks`, `attempts`, `hist` | simplifications made, examples tried, and each step that got somewhere |
| `cover` | a row for each label: `label n pct need lo hi ok` |
| `disc` | why examples were discarded, and how often |
| `known` | how many examples each mask excused |
| `flaky` | the failure did not come again with the same choices, so it was not shrunk |
| `stale` | (`recheck`) the choices no longer fit the generator |
| `secs` | time taken |

A run stops at the first failure; when a space of at most `n` inputs has been listed; or at `n` tests, unless the rate
of a `cover` is still in doubt.

## Generators

Each shrinks towards the value given last.

| | |
|---|---|
| `ints(lo, hi, origin)` | an int; any at all without a range. Towards the origin: 0, or the end nearest it. `lo` may be a function of the size that gives `[lo, hi]` |
| `widening(lo, hi)` | such a function: from `[lo, lo]` to `[lo, hi]` as the size grows |
| `bools(p)` | `True` with probability `p`; towards `False` |
| `floats(lo, hi, special:False)` | a finite float; with `special`, also nan, the infinities and `-0.0`. Towards whole numbers near 0 |
| `strs(alphabet, lo, hi)` | a str of `lo` to `hi` characters; `qc.AZ` (letters, digits, space) if no alphabet is given, `qc.BYTES` for any byte but 0. Towards `""` and the first characters |
| `chars(alphabet)` | a char |
| `dates(lo, hi)` | a date from one to the other, given as dates or `"2024-02-29"` |
| `times()` | a time of day |
| `datetimes(lo, hi)` | a datetime on such a date |
| `elements(xs)` | an item of a list, vector or str; the first |
| `one_of(gs)` | a value of one of the generators; the first |
| `frequency(ps)` | the same from `[weight, generator]` pairs |
| `optional(g, p:0.8)` | a value of `g` with probability `p`, else `None`; `None` |
| `specials(xs, g)` | a value of `g`, or now and then one of `xs` |
| `just(x)` | `x`, even if it is a function or looks like a generator |
| `lists(g, lo, hi, unique:False)` | a list of values of `g`; a vector or matrix when a literal of them would be. Towards the shortest |
| `vectors(kind, lo, hi, of)` | a vector: `kind` is `"int"`, `"float"`, `"bool"` or `"char"`, even when empty |
| `matrices(kind, rows, cols, of)` | a matrix; `rows` and `cols` are `[lo, hi]` or a number |
| `bulk(lo, hi, least, most)` | a long `list[int]` as a single choice, for large data; quick to draw and to shrink |
| `dicts(keys, vals, lo, hi)` | a dict of distinct keys |
| `tables(cols, lo, hi, key)` | a table from a dict of generators, one for each column; `key` names columns whose combinations are distinct |
| `ascending(first, step)` | a column that starts at a value of `first` and grows by values of `step` |
| `distinct(g)` | a column of distinct values |
| `dependent(f)` | a column whose value is drawn from `f(row)`, the row a dict of the columns before it |
| `trees(leaf, node, lo:2, hi)` | a tree of up to `size` nodes; `node(kids)` builds one from the list of its children. Towards a leaf |
| `recursive(leaf, extend, depth:4, p:0.6)` | a leaf, or a value of `extend(g)`, where `g` is the same generator a level down |
| `atoms()` | an int, float, bool, char, str or `None` |
| `errors(messages)` | an error value |
| `values(depth:3)` | any value but a function or an error |
| `like(x)` | values shaped like `x`: its type, a dict's keys, a table's columns |

A generator `g` from this library has methods: `g.map(f)`, `g.filter(f)`, `g.bind(f)`. The same as functions, for a
generator that is a function, list or dict:

| | |
|---|---|
| `mapped(g, f)` | `f` of a value of `g` |
| `filtered(g, f)` | a value of `g` for which `f` holds; after `tries` failures the example is discarded |
| `bound(g, f)` | a value of the generator `f(x)`, `x` a value of `g` |
| `composite(f)` | a value that `f()` builds, drawing as it goes. A plain function does the same; this gives it the methods |
| `sized(f)` | a value of the generator `f(size)` |
| `small(g)` | `g` at half the size |
| `resize(size, g)` | `g` at this size |

Drawing:

| | |
|---|---|
| `draw(g)` | a value of `g`: inside a generator, a property or a command, part of the example; elsewhere, one of its own |
| `sample(g, n:10)` | a list of `n` values |
| `minimal(g)` | the simplest value |
| `seed(n)` | seed the draws made outside a check. A check has its own seed, and leaves this stream as it was |
| `choices()` | the choices of the last draw |
| `replay(choices, g)` | the value these give; what is out of range is moved into it, and what is missing is at its origin |
| `strict(choices, g)` | the same, but an error if there are too few |
| `is_gen(x)` | is `x` one of this library's generators |

```python
qc.seed(1)
g : qc.lists(qc.ints(0, 99), 2, 4)
x : qc.draw(g)
c : qc.choices()
print(qc.same(qc.replay(c, g), x), qc.minimal(g), qc.replay([1, 7, 1, 8, 0], g))
```
```text
True [0, 0] [7, 8]
```

### Tables

```python
t : qc.tables({
    "id": qc.distinct(qc.ints(1, 99)),
    "at": qc.ascending(qc.ints(0, 9), qc.ints(1, 5)),
    "until": qc.dependent(lambda row: qc.ints(row["at"], 200))
}, 1, 6)
qc.check(t, lambda t: qc.eq(min(t.until - t.at) >= 0, True))
qc.check(t, lambda t: len(t) < 3 or t.at[2] < 9)
```
```text
ok 100 tests (seed 7)
FAIL falsified after 12 tests, 12 shrinks (672 attempts, seed 7)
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
| `eq(a, b, how:"same")` | fail with a diff unless they are the same |
| `close(a, b, rel:1e-9, abs_:0.0)` | `eq` for floats that need only be near |
| `same(a, b, how)` | whether they are, without failing |
| `diff(a, b, how)` | where they differ: a list of dicts `path why a b`, at most 50 |
| `outcome(f, *args)` | what `f(*args)` does, as data: `{"ok": True, "value": v}` or `{"ok": False, "error": message}`, raised or given |
| `note(x)` | show `x` in the report if this example fails |
| `assume(ok)` | discard the example unless `ok` |
| `discard()` | discard it |
| `label(s)`, `classify(s, ok)`, `collect(x)` | count the example under `s`; if `ok`; under its value |
| `cover(s, pct, ok)` | the same, and ask for at least `pct` percent |
| `show(v)` | a value as reports write it, with every digit of a float |
| `source(v)` | text that evaluates to `v` |

`how` is `"same"`: the same types and values, nan the same as nan, `0.0` not the same as `-0.0`, dicts in the same
order, errors by their messages; `"loose"`: numbers and lists by value whatever their types, dicts in any order; or
`[rel, abs]`: loose, with floats that near.

To compare a function with a model of it, errors included:

```python
def model(a, b):
    if b = 0:
        raise "division by zero"
    return (a - a % b) // b
def agree(a, b):
    return qc.eq(qc.outcome(lambda: a // b), qc.outcome(model, a, b))
qc.check([qc.ints(-99, 99), qc.ints(-9, 9)], agree)
```
```text
ok 100 tests (seed 7)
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
| `next(model, input, answer)` | the model after; `None` keeps the one it was given, for a model changed in place |
| `w` | how likely it is to be chosen (1) |
| `errors` | `True`: an error from `run` is its answer, given to `post` and `next`, not a failure |

`start()` empties the system and gives the first model (it may draw), or is that model, copied for each sequence.
`stop()` runs after every sequence, whatever happened. `inv(model)` must hold after every step. `steps` is a range for how
many; left out, up to the size. The trace is in the result as `trace`: a dict for each step with `step cmd arg res model ok`.
`examples/stack.ie` and `examples/order.ie` are complete ones.

## Known findings

| | |
|---|---|
| `known(id, family, matches, tolerate)` | register a mask: `matches(case)` recognises the inputs it is about, `tolerate(case, got)` the outcome it has |
| `excuse(family, case, got)` | the id of a mask that explains this, or `None`; counted in `known` and as a label |
| `unmask(*ids)` | ignore these, or `"all"`. The variable `QC_UNMASK` does the same, with commas between |
| `remask()` | use them all again |
| `mask_hits()` | how many examples each has excused in this process |

In a suite, the setting `xfail:"F17"` says that a property fails for a known reason: it is ok while it does, and not
once it passes.

## More than one module

| | |
|---|---|
| `join(other)` | make `other`, another copy of `qc`, share this one's engine and settings |

Shakti runs a module again for each module that imports it, so a script and a module of generators that both `import qc`
have an engine each. A generator from one is refused by the other. After `import qc` and `import mygens`, say
`qc.join(mygens.qc)`. Each copy takes about 300 of the interpreter's 4096 function slots, so ten modules or so may import it in one process.

## Messages

| in a report | |
|---|---|
| `qc.eq` | `eq` or `close` found a difference |
| `qc.post`, `qc.inv`, `qc.run ...` | a machine's answer was wrong, its invariant broken, its call an error |
| `discard`, `toolarge`, `toodeep` | why examples were discarded: `assume` or a filter, the setting `choices`, the setting `depth` |
| `overrun`, `misaligned` | (`strict`, `clamp:False`) too few choices, or one out of its range |
| `qc: ...` | a mistake in the use of the library, said in words |
