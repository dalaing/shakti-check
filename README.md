# shakti-check

Property-based testing for [Shakti](https://github.com/fshakti/shakti). You state a rule your code should obey;
`qc` generates inputs, finds one that breaks the rule, and cuts it down to a simple input that still does.

```python
import qc
qc.check(qc.lists(qc.ints(0, 100)), lambda xs: xs = sorted(xs))
```
```text
FAIL falsified after 2 tests, 2 shrinks (49 attempts, seed 7)
xs: [1, 0]
rerun: qc.again()  or  qc.recheck(gen, prop, [1, 1, 1, 0, 0])
```

It is one file, `qc.ie`, with no dependencies. A failure is reported with its simplest input, a diff where two values
were compared, and a line that reproduces it. Cutting an input down needs nothing written by you, whatever the inputs
are and however you built them. A system that keeps state is tested with sequences of calls.

It is a port of Dave Laing's qcheck, whose engine works the way
[Hypothesis](https://hypothesis.readthedocs.io) does. [`docs/PORTING.md`](docs/PORTING.md) says what changed on the way.

## The idea

An ordinary test checks one input you thought of against the answer you worked out by hand. A property-based test has

- a **generator**, which describes the inputs: `qc.lists(qc.ints(0, 100))` is any list of ints from 0 to 100, the
  empty list included;
- a **property**, a function of such an input that says whether the rule holds.

`qc.check(gen, prop)` draws *examples*, the simplest first and then random ones that grow, and calls the property on
each. A hundred passes print a line that begins `ok 100 tests`. The first failure ends the run, and the library
*shrinks* that example, keeping every simpler one that still fails in the same way, until none of the edits it knows gives one. That is
nearly always a simplest one, though not certain to be. The report above was false on purpose:

| in the report | what it says |
|---|---|
| `falsified after 2 tests` | two examples passed and the next one broke the rule |
| `2 shrinks (49 attempts` | 49 other inputs were tried, and two of them failed and were simpler than the one before |
| `xs: [1, 0]` | the counterexample, under the property's own name for it |
| `seed 7` | the same seed draws the same examples, in any process and on any machine |
| `rerun:` | `qc.again()` tests this counterexample again, which is how you see that a fix worked; the longer form does it in another session |

A property passes when it gives `True`, a `list[bool]` that is all true, or `None`, as a function made of `assert`s does.
An error is a failure like any other, raised or given as a value: Shakti has both, and `qc` looks for both. Where the
answer has a type and a value to compare, `qc.eq(a, b)` fails with a diff. To it, `nan` is `nan` and `1` is not `1.0`.
If `a` or `b` is an error the property fails with that error, even when both are the same one: a function whose name is misspelt on both
sides gives that. To compare refusals, compare what `qc.outcome(f, x)` says of each.

```python
def mean(xs):
    return sum(xs) / len(xs)
qc.check(qc.lists(qc.ints(-9, 9)), lambda xs: mean(xs) <= max(xs))

def parse(text):
    return [int(text.split(",")[0]), int(text.split(",")[-1])]
def round_trip(a, b):
    return qc.eq(parse(str(a) + "," + str(b)), [b, a])
qc.check([qc.ints(0, 9), qc.ints(0, 9)], round_trip)
```
```text
FAIL falsified after 0 tests, 0 shrinks (1 attempt, seed 7)
xs: []
division by zero
rerun: qc.again()  or  qc.recheck(gen, prop, [0])
FAIL falsified after 1 test, 0 shrinks (4 attempts, seed 7)
a: 0
b: 1
qc.eq
  where  why    a  b
  [0]    value  0  1
  [1]    value  1  0
rerun: qc.again()  or  qc.recheck(gen, prop, [0, 1])
```

## Getting started

Put `qc.ie` beside your script, or in the directory that `SHAKTI_LIB` names, and `import qc`. It is tested on Shakti
0.17.0. Give one generator to a property of one argument; a list of generators, one for each argument; or a dict
of them, by the names of the arguments:

```python
qc.check(qc.ints(), lambda x: x + 0 = x)
qc.check([qc.ints(), qc.ints()], lambda x, y: x + y = y + x)
qc.check({"n": qc.ints(0, 5), "xs": qc.lists(qc.ints())}, lambda xs, n: len(xs[:n]) = min(n, len(xs)))
```
```text
ok 100 tests (seed 7)
ok 100 tests (seed 7)
ok 100 tests (seed 7)
```

Settings are given by name (`qc.check(g, p, n:1000, seed:3)`) or for every check in `qc.cfg`.

## Generators

```python
qc.ints(0, 9)                                    # an int; shrinks towards 0
qc.floats(0.0, 1.0)                              # a float; qc.floats(special:True) has nan and the infinities
qc.strs("abc", 1, 5)                             # a str of 1 to 5 of these characters
qc.lists(qc.strs(), 0, 4, unique:True)           # a list, its items distinct
qc.vectors("bool", 3, 3)                         # list[bool], and so on for each kind of vector
qc.matrices("float", [1, 4], [2, 2])             # from 1 to 4 rows of 2
qc.dicts(qc.strs(), qc.ints(), 1, 5)             # a dict
qc.tables({"id": qc.distinct(qc.ints(0, 99)), "at": qc.ascending(qc.ints(0, 9), qc.ints(1, 5)), "s": qc.strs()})
qc.elements(["red", "green"])                    # one of these
qc.one_of([qc.ints(), qc.strs()])                # one of these generators
qc.frequency([[9, qc.ints()], [1, None]])        # with weights
qc.optional(qc.ints())                           # an int or None
qc.values()                                      # any value at all: atoms, lists, vectors, matrices, dicts, tables
qc.like({"id": 1, "tags": ["a", "b"]})           # values shaped like this one
{"name": qc.strs(), "age": qc.ints(0, 120)}      # a dict of generators is a generator of dicts
[qc.ints(), qc.ints()]                           # and so with a list of them
```

Make others with `map`, `filter` and `bind`, or write a function that draws:

```python
evens : qc.ints(0, 50).map(lambda n: 2 * n)
odd : qc.ints(0, 99).filter(lambda n: n % 2 = 1)

def interval():
    lo : qc.draw(qc.ints(0, 100))
    return {"lo": lo, "hi": qc.draw(qc.ints(lo, 100))}

qc.seed(7)
print(qc.sample(evens, 5), qc.sample(odd, 5))
print(qc.sample(interval, 2))
qc.check(qc.lists(interval), lambda xs: len(xs) < 2 or xs[0]["hi"] < 5)
```
```text
[0, 42, 16, 4, 14] [1, 17, 17, 1, 1]
[{"lo": 0, "hi": 6}, {"lo": 1, "hi": 4}]
FAIL falsified after 2 tests, 2 shrinks (196 attempts, seed 7)
xs: [{"lo": 0, "hi": 5}, {"lo": 0, "hi": 0}]
rerun: qc.again()  or  qc.recheck(gen, prop, [1, 0, 5, 1, 0, 0, 0])
```

`qc.sample` shows what a generator draws. `qc.trees` and `qc.recursive` make nested data (`examples/tree.ie`).

Everything drawn comes from one sequence of small integer choices, and shrinking edits the sequence, not the values. So a
shrunk value is always one that its generator could have drawn (the `hi` above is never below its `lo`), and there
is nothing to write for a type of your own.

## Were the examples any good?

```python
def prop(xs):
    qc.classify("empty", len(xs) = 0)
    qc.cover("has a repeat", 20, len(group(xs)) < len(xs))
    return len(sorted(xs)) = len(xs)
qc.check(qc.lists(qc.ints(0, 99)), prop)
```
```text
ok 100 tests (seed 7)
  label         n   %      needs
  has a repeat  91  92.86  20.00
  empty         4   4.08
```

`classify`, `label` and `collect` count; `cover` asks for a percentage, and the run goes on until it can tell
whether the rate is met, to at most ten times `n`. With a `cover` the examples are of full size from the start, and
the counts leave out those before it was first called, two here. A rate
that is met fails less than once in a million runs; a rate a little too low may pass. `qc.assume(cond)` drops an example
the rule does not speak of. When that is nearly all of them the run fails, rather than pass having tested nothing.

When a generator has few inputs, each may be tried once, and the pass is a proof, which the report says. That takes a generator whose choices can be
put together in no more than `n` ways; one with a filter, or whose length varies, may have more of those than inputs, and is sampled:

```python
qc.check([qc.bools(), qc.bools()], lambda a, b: (not (a and b)) = ((not a) or (not b)))
```
```text
ok 4 tests, every input tried (seed 7)
```

## State

`qc.machine` runs a random sequence of commands on a real system and keeps a model beside it. When an answer is not
what the model says, the sequence is cut down, commands and inputs together. `examples/stack.ie` tests a stack whose
`pop` goes wrong once three items are on it:

```text
a stack, checked against a list (pop is wrong once three items are stacked):
FAIL falsified after 15 tests, 1 shrink (55 attempts, seed 7)
qc.post
  step  cmd   arg   res   model
  0     push  0     None  [0]        ok
  1     push  0     None  [0, 0]     ok
  2     push  1     None  [0, 0, 1]  ok
  3     pop   None  0     None       <-
rerun: qc.again()  or  qc.recheck(gen, prop, [1, 0, 0, 1, 0, 0, 1, 0, 1, 1, 1])
```

## Suites, and known findings

`examples/suite.ie` is a script for CI: properties marked `@qc.given(name, gen)`, and `qc.main(argv)`, which runs them
and exits with the number that failed; its last line is `4 of 4 properties ok`. A failure in a suite is saved under `.qc` and tried first the next time.
`examples/files.ie` is a suite of several files. Each of them has to be joined, `qc.join(m.qc)`, or its properties are not run:
see [More than one module](docs/REFERENCE.md#more-than-one-module). `qc.main(argv, count:12)` refuses to run any other number of properties, so
that one that is lost, there or by a slip such as `@qc.givn`, is noticed.

With `--crash` the properties run in a process of their own. One that crashes the interpreter, calls `exit`, or never returns is then a failure like the others: its input is
found, shrunk and reported, and the rest of the suite runs. See [Crashes](docs/REFERENCE.md#crashes).

`qc.known` registers a finding that is understood and not yet fixed. A property that asks `qc.excuse` about a mismatch then
passes over what the finding explains, counts it, and still fails on anything else (`examples/programs.ie`, which
also shows how to test a language: programs generated as text, run with `eval`, and compared with a model).

## Speed

On an Apple M2 with some other work running, Shakti 0.17.0, tests a second of a property that does nothing:

| generator | tests a second |
|---|---|
| `qc.ints()` | 18,000 |
| `[qc.ints(), qc.ints()]`, and an addition | 10,000 |
| `qc.lists(qc.ints(), 0, 10)` | 3,500 |
| `qc.strs()` | 2,000 |
| `qc.lists(qc.ints())`, up to 50 items | 1,300 |
| a machine of two commands, up to 50 steps | 830 |
| `qc.values()` | 640 |
| `qc.tables` of two columns, up to 50 rows | 220 |

`t/bench.ie` measures them again. Shrinking takes from ten to a few hundred attempts for most failures, each about the price of a test of that
input. For a large one that cannot be made much smaller it is up to 2000, the setting `shrinks`: a table of at least 200 rows can take over a minute. The setting `secs` limits it by time.

## Tests

```sh
SHAKTI=/path/to/shakti /path/to/shakti test.ie          # every file of t/, each in its own process; exits 1 on a failure
```

Three files run at a time; `QC_JOBS=1` runs them one by one, and `QC_FULL=1` has `t/whole.ie` try every combination and not a third of
them. After `test.ie` come the names of files, for some of them only.

[`docs/REFERENCE.md`](docs/REFERENCE.md) has every function and setting, and [`docs/COOKBOOK.md`](docs/COOKBOOK.md) twenty-two
recipes, most with a bug to find. `examples/oms.ie` tests a small order management system, piece by piece and then whole. The licence is MIT: see `LICENSE`.
