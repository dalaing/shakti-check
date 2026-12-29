# Cookbook

Recipes for things that programs over data do: joins, an upsert, tables written to disk, a feed handler, serialisation,
bars, a sorted list, an allocation, text that needs escaping. Most recipes have a bug planted in them, so that you
see the report you would get, and then the fix, so that you see the passing run too. In some of them the code is
right and it is the rule that gives way.

Each goes the same way: what is tested and which kind of rule fits it, the generator, the property, the report and how
to read it, and the fix. [`README.md`](../README.md) explains the ideas, and [`REFERENCE.md`](REFERENCE.md) lists every function.

Every block of code is a script of its own, run after `import qc` with the seed 7 and no failure database, and what
follows it is what it prints. The test suite runs them all and requires the output shown.

| recipe | kind of rule | what it shows |
|---|---|---|
| [An as-of join by symbol](#an-as-of-join-by-symbol) | an oracle | tables that share a drawn list of symbols; `ascending` |
| [An upsert](#an-upsert) | an oracle | `tables` with a `key`; narrow and wide ranges |
| [A table that reads back changed](#a-table-that-reads-back-changed) | a round trip | `like`; files |
| [A feed handler](#a-feed-handler) | a model and an invariant | `machine`; a table as a command's input |
| [Serialisation, over any value](#serialisation-over-any-value) | a round trip | `values`; narrowing a generator to what a rule covers |
| [Bars](#bars) | an oracle, and laws that need none | `ascending` |
| [A sorted list](#a-sorted-list) | an oracle | `map` to make input that is valid |
| [FIFO allocation](#fifo-allocation) | an oracle and two conservation laws | two lists |
| [Joins and repeated keys](#joins-and-repeated-keys) | an oracle, then two joins that differ | `key` on one side only |
| [A feed that sends the wrong type](#a-feed-that-sends-the-wrong-type) | an invariant on types | `one_of`; a fix at the door |
| [Text that needs escaping](#text-that-needs-escaping) | a round trip | `strs` over a hostile alphabet |
| [The best of each group, and a filter](#the-best-of-each-group-and-a-filter) | two queries that should agree | |
| [The last n items](#the-last-n-items) | two functions that should agree | a count beside a list |
| [Forward fill, by symbol](#forward-fill-by-symbol) | an invariant | `frequency` for gaps |
| [Large ints](#large-ints) | an invariant over a range | finding a limit |
| [A call that must refuse](#a-call-that-must-refuse) | a refusal | `outcome` |
| [A loop that does not end](#a-loop-that-does-not-end) | that a call comes back | `main` with `crash` and `limit` |
| [Two versions that both refuse](#two-versions-that-both-refuse) | two functions that should agree | `outcome` and `label`, when the messages differ |
| [A pivot that loses a value](#a-pivot-that-loses-a-value) | a conservation law | keys that repeat |
| [Running totals, and splitting the input](#running-totals-and-splitting-the-input) | a split | a table beside a count |
| [Merging two dicts](#merging-two-dicts) | three laws | `dicts` |
| [An append log](#an-append-log) | a model of a file | a command that reopens |

An order's lifecycle, with its table of transitions as the model, is `examples/order.ie`, and a whole system of orders,
positions and splits is `examples/oms.ie`.

## An as-of join by symbol

**The rule.** You have written a join, and there is an obvious, slow way to compute the same answer: for each trade, look
through the quotes. The slow way is the *oracle*, and the rule is that the two agree on every input. The fast one
here goes through trades and quotes together, once. Its bug is `<` where `<=` was meant.

**The generators.** The two tables should share their symbols, or a trade would seldom find a quote and the rule
would pass while testing very little. So a list of symbols is drawn first, and both tables take theirs from it.

```python
def tables():
    syms : qc.lists(qc.elements(["a", "b", "c"]), 1, 3)
    s : qc.elements(qc.draw(syms))
    at : qc.ascending(qc.ints(0, 9), qc.ints(0, 9))
    return {"quotes": qc.draw(qc.tables({"time": at, "sym": s, "px": qc.ints(0, 9)}, 1)),
            "trades": qc.draw(qc.tables({"time": at, "sym": s}, 1))}

def slow(ts, qs):
    out : []
    for i in range(len(ts)):
        p : None
        for j in range(len(qs)):
            if qs.sym[j] = ts.sym[i] and qs.time[j] <= ts.time[i]:
                p : qs.px[j]
        out.append(p)
    return out

def fast(ts, qs, strict):
    out : []
    last : {}
    j : 0
    for i in range(len(ts)):
        while j < len(qs) and (qs.time[j] < ts.time[i] or (not strict and qs.time[j] = ts.time[i])):
            last[qs.sym[j]] : qs.px[j]
            j : j + 1
        out.append(last.get(ts.sym[i]))
    return out

qc.check(tables, lambda d: qc.eq(fast(d["trades"], d["quotes"], True), slow(d["trades"], d["quotes"]), "loose"))
print("fixed:")
qc.check(tables, lambda d: qc.eq(fast(d["trades"], d["quotes"], False), slow(d["trades"], d["quotes"]), "loose"))
```
```text
FAIL falsified after 0 tests, 0 shrinks (24 attempts, seed 7)
d: {"quotes": table({"time": [0], "sym": ["a"], "px": [0]}), "trades": table({"time": [0], "sym": ["a"]})}
qc.eq
  where  why   a              b
  [0]    type  NoneType None  int 0
rerun: qc.again()  or  qc.recheck(gen, prop, [1, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 0])
fixed:
ok 100 tests (seed 7)
```

`time` is `ascending`: it starts between 0 and 9 and each row adds between 0 and 9 to the row before, so the column is in
order by construction, and two rows can share a time. Times are small ints because nothing in the rule depends on what
kind of number a time is, and small ints are easier to read.

**The report.** One symbol, one quote and one trade at the same time. Nothing can be taken away. The slow join
finds the price and the fast one does not, so the fault is in how it treats equal times.

## An upsert

**The rule.** Another oracle: rows of new values go into a table that holds one row for each key. The hand-rolled upsert
appends them, which looks right and keeps both rows of a key that the two tables share. The oracle keeps the rows in a dict.

**The generator.** `key:"k"` makes the keys of one table distinct. They come from 0 to 3, so two tables drawn
separately are likely to share one, which is the case the rule is about.

```python
def oracle(t, u):
    d : {}
    for x in [t, u]:
        for r in x:
            d[r["k"]] : r["v"]
    out : []
    for k, v in d:
        out.append({"k": k, "v": v})
    return out
def upsert(t, u, look):
    out : list(t)
    for r in u:
        at : -1
        if look:
            for i in range(len(out)):
                if out[i]["k"] = r["k"]:
                    at : i
        if at < 0:
            out.append(r)
        else:
            out[at] : r
    return out

narrow : qc.tables({"k": qc.ints(0, 3), "v": qc.ints(0, 9)}, 0, 4, key:"k")
wide : qc.tables({"k": qc.ints(0, 1000000), "v": qc.ints(0, 9)}, 0, 4, key:"k")
qc.check([narrow, narrow], lambda t, u: qc.eq(upsert(t, u, False), oracle(t, u)))
print("wide:")
qc.check([wide, wide], lambda t, u: qc.eq(upsert(t, u, False), oracle(t, u)))
print("fixed:")
qc.check([narrow, narrow], lambda t, u: qc.eq(upsert(t, u, True), oracle(t, u)))
```
```text
FAIL falsified after 5 tests, 5 shrinks (24 attempts, seed 7)
t: a table, 1 row
  k  v
  0  0
u: a table, 1 row
  k  v
  0  0
qc.eq
  where  why    a  b
  value  count  2  1
rerun: qc.again()  or  qc.recheck(gen, prop, [1, 0, 0, 0, 1, 0, 0, 0])
wide:
FAIL falsified after 4 tests, 6 shrinks (32 attempts, seed 7)
t: a table, 1 row
  k  v
  0  0
u: a table, 1 row
  k  v
  0  0
qc.eq
  where  why    a  b
  value  count  2  1
rerun: qc.again()  or  qc.recheck(gen, prop, [1, 0, 0, 0, 1, 0, 0, 0])
fixed:
ok 100 tests (seed 7)
```

**The report.** One row in each table, with the same key. The values did not matter, so they shrank to 0.

**A wider range of keys.** With keys from 0 to a million you might expect the rule to pass for a long time. It
does not, and the counterexample is the same. `ints` does not draw evenly: small values, and the ends of the range, come far
more often than those between, because that is where bugs are. A narrow range says what is meant, but the
bug does not hide behind a wide one.

## A table that reads back changed

**The rule.** A *round trip*: write a value, read it back, and you should have what you started with. It is the rule
to reach for whenever two functions are meant to undo each other.

**The generator.** `like` reads a generator off a sample: the same columns, of the same types.

```python
f : "/tmp/qc_cookbook_table"
trades : qc.like(table(sym:["a", "b"], px:[1.5, 2.5], n:[1, 2]))
def through_json(t):
    write(f, json_dumps(t))
    rows : json_loads(read(f))
    cols : {"sym": [], "px": [], "n": []}
    for r in rows:
        for c in cols.keys():
            cols[c].append(r[c])
    return table(cols)
def through_iefs(t):
    save(t, f + ".iefs")
    return load(f + ".iefs")
qc.check(trades, lambda t: qc.eq(through_json(t), t))
print("iefs:")
qc.check(trades, lambda t: qc.eq(through_iefs(t), t))
x : sh("rm -f " + f + " " + f + ".iefs")
```
```text
FAIL falsified after 0 tests, 0 shrinks (1 attempt, seed 7)
t: a table, 0 rows
  sym  px  n
qc.eq
  where  why   a        b
  .px    type  list []  list[float] list[float]()
  .n     type  list []  list[int] list[int]()
rerun: qc.again()  or  qc.recheck(gen, prop, [0])
iefs:
ok 100 tests (seed 7)
```

**The report.** The rule fails on the first example, a table of no rows. JSON writes a table as a list of rows, and with no rows
there is nothing left to say that `px` held floats and `n` ints. The two tables print the same, and are not the same to
any code that asks for a type. A file in Shakti's own format holds the table as it is.

## A feed handler

**The rule.** A handler has no answer to check. It changes a table, and what matters is the table after many calls. That calls
for a stateful test. The *model* is the simplest thing that can say what the table should hold: here, a count of the rows
that have been fed. The rule is an *invariant*, checked after every call. This handler keeps one row for each symbol, so
a symbol that comes twice loses a row.

```python
S : {"rows": {}, "log": [], "keyed": True}
def upd(t):
    for i in range(len(t)):
        S["rows"][t.sym[i]] : t.px[i]
        S["log"].append([t.sym[i], t.px[i]])
def held():
    return len(S["rows"].keys()) if S["keyed"] else len(S["log"])
def fresh():
    S["rows"] : {}
    S["log"] : []
    return 0
batch : qc.tables({"sym": qc.elements(["a", "b"]), "px": qc.ints(1, 9)}, 1, 5)
feed : qc.machine(
    {"upd": {"gen": lambda m: batch, "run": upd, "next": lambda m, t, r: m + len(t)}},
    start:fresh, inv:lambda m: m = held())
qc.check(feed, None)
S["keyed"] : False
print("appending:")
qc.check(feed, None)
```
```text
FAIL falsified after 2 tests, 2 shrinks (23 attempts, seed 7)
qc.inv
  step  cmd  arg                                       res   model
  0     upd  table({"sym": ["a", "a"], "px": [1, 1]})  None  2      <-
rerun: qc.again()  or  qc.recheck(gen, prop, [1, 0, 1, 0, 1, 1, 0, 1, 0])
appending:
ok 100 tests (seed 7)
```

`gen` takes the model and gives the generator of the command's input. `run` makes the call. `next` moves the model on.
There is no `pre`, since the command can always run, and no `post`, since there is no answer. `start` empties the table
before every sequence and gives the first model.

**The report.** `qc.inv` says that the invariant was false, and the trace is one step long: a batch of two rows for one
symbol. The model says 2, and the table had one.

## Serialisation, over any value

**The rule.** A round trip again, over every kind of value there is: `values` draws atoms, lists, vectors, matrices, dicts and tables.

```python
f : "/tmp/qc_cookbook_value.iefs"
def kept(x):
    save(x, f)
    return load(f)
def json(x):
    return json_loads(json_dumps(x))
qc.check(qc.values(), lambda x: qc.eq(kept(x), x))
x : sh("rm -f " + f)
print("json:")
qc.check(qc.values(), lambda x: qc.eq(json(x), x))
print("json, records of text and numbers:")
def rec(px):
    return {"id": qc.ints(-1000, 1000), "px": px, "ok": qc.bools(), "s": qc.strs()}
qc.check(qc.lists(rec(qc.floats())), lambda x: qc.eq(json(x), x))
print("by value:")
qc.check(qc.lists(rec(qc.floats())), lambda x: qc.eq(json(x), x, "loose"))
print("by value, nan and the infinities too:")
qc.check(qc.lists(rec(qc.floats(special:True))), lambda x: qc.eq(json(x), x, "loose"))
```
```text
ok 100 tests (seed 7)
json:
FAIL falsified after 2 tests, 1 shrink (15 attempts, seed 7)
x: 0x00
qc.eq
  where  why   a      b
  value  type  int 0  char 0x00
rerun: qc.again()  or  qc.recheck(gen, prop, [0, 0, 3, 0])
json, records of text and numbers:
FAIL falsified after 1 test, 0 shrinks (10 attempts, seed 7)
x: [{"id": 0, "px": 0.0, "ok": False, "s": ""}]
qc.eq
  where      why   a      b
  [0]["px"]  type  int 0  float 0.0
rerun: qc.again()  or  qc.recheck(gen, prop, [1, 0, 0, 0, 0, 0, 0, 0])
by value:
ok 100 tests (seed 7)
by value, nan and the infinities too:
FAIL falsified after 7 tests, 10 shrinks (70 attempts, seed 7)
x: [{"id": 0, "px": nan, "ok": False, "s": ""}]
qc.eq
  where      why   a              b
  [0]["px"]  type  NoneType None  float nan
rerun: qc.again()  or  qc.recheck(gen, prop, [1, 0, 1, 0, 0, 0, 0, 0, 0, 0])
```

**Narrowing the rule.** Shakti's own format is the identity on all of them. JSON is not, and it cannot be fixed: the rule
as stated is false. What can be said is *which* values survive, and the way to find out is to try a narrower generator
and read the counterexample. A char goes out as a number. With records of text and numbers, a float that is whole
comes back as an int. That may not matter, and `"loose"` says so: it compares numbers by value. The rule then holds for every finite float,
and not for the others, which JSON has no way to write.

The rule that stands says what JSON carries for you: records of ints, finite floats, bools and text, if an int will do
for a whole float. Each condition came from a counterexample.

## Bars

**The rule.** An oracle once more: bars are made in one pass, and the high of each is checked against a second, simpler
function that computes only the highs. The bug: the high never moves after the first price.

```python
trades : qc.tables({"time": qc.ascending(qc.ints(0, 86400), qc.ints(0, 60)), "px": qc.ints(1, 100)}, 1, 50)
def bars(t, right):
    out : {}
    for r in t:
        m : r["time"] // 60
        if m not in out:
            out[m] : {"open": r["px"], "high": r["px"], "low": r["px"], "close": r["px"]}
        b : out[m]
        if right:
            b["high"] : max(b["high"], r["px"])
        b["low"] : min(b["low"], r["px"])
        b["close"] : r["px"]
    return out
def highs(t):
    m : t.time // 60
    out : {}
    for k, at in group(list(m)):
        best : 0
        for i in at:
            best : max(best, t.px[i])
        out[k] : best
    return out
def agree(t, right):
    got : {}
    for m, b in bars(t, right):
        got[m] : b["high"]
    return qc.eq(got, highs(t))
qc.check(trades, lambda t: agree(t, False))
print("fixed:")
qc.check(trades, lambda t: agree(t, True))
print("a rule with no oracle:")
def ordered(t):
    for m, b in bars(t, False):
        if b["high"] < b["open"] or b["high"] < b["close"] or b["low"] > b["open"] or b["low"] > b["close"]:
            return False
    return True
qc.check(trades, ordered)
```
```text
FAIL falsified after 2 tests, 7 shrinks (39 attempts, seed 7)
t: a table, 2 rows
  time  px
  0     1
  0     2
qc.eq
  where  why    a  b
  [0]    value  1  2
rerun: qc.again()  or  qc.recheck(gen, prop, [1, 0, 1, 1, 0, 2, 0])
fixed:
ok 100 tests (seed 7)
a rule with no oracle:
FAIL falsified after 2 tests, 7 shrinks (39 attempts, seed 7)
t: a table, 2 rows
  time  px
  0     1
  0     2
rerun: qc.again()  or  qc.recheck(gen, prop, [1, 0, 1, 1, 0, 2, 0])
```

**The report.** Two trades in one minute, the second at a higher price. One trade could not show the bug, since the first
price of a bar of one trade is its highest, and two at falling prices could not either.

**A rule with no oracle** would have caught the same bug: in every bar the high is at least the open and the close, and the
low at most. Rules of that kind, true of every right answer, are cheap to write and worth keeping beside the oracle. They are
weaker than it, since a high that is too high would pass this one.

## A sorted list

**The rule.** `at(xs, t)` is the index of the last item of a sorted list at or before `t`, or -1. The oracle counts the
items at or before `t` and takes one off. The bug is in where the halving stops.

**The generator.** `map(sorted)` gives a function that needs sorted input nothing else.

```python
times : qc.lists(qc.ints(0, 20), 1, 10).map(sorted)
def at(xs, t, right):
    lo : 0
    hi : len(xs)
    while lo < hi:
        mid : (lo + hi) // 2
        if xs[mid] < t or (right and xs[mid] = t):
            lo : mid + 1
        else:
            hi : mid
    return lo - 1
def count(xs, t):
    n : 0
    for x in xs:
        if x <= t:
            n : n + 1
    return n - 1
qc.check([times, qc.ints(0, 20)], lambda xs, t: qc.eq(at(xs, t, False), count(xs, t)))
print("fixed:")
qc.check([times, qc.ints(0, 20)], lambda xs, t: qc.eq(at(xs, t, True), count(xs, t)))
print("and the built-in:")
qc.check([times, qc.ints(0, 20)], lambda xs, t: qc.eq(bin(xs, t), count(xs, t)))
```
```text
FAIL falsified after 0 tests, 0 shrinks (6 attempts, seed 7)
xs: [0]
t: 0
qc.eq
  where  why    a   b
  value  value  -1  0
rerun: qc.again()  or  qc.recheck(gen, prop, [1, 0, 0, 0])
fixed:
ok 100 tests (seed 7)
and the built-in:
ok 100 tests (seed 7)
```

**The report.** One item and a `t` equal to it: the search looks for the last item *before* `t`.

## FIFO allocation

**The rule.** Sells are filled from buys in order: the first sell takes from the first buys until it is filled, and the next
carries on from there. Overlaps of running totals do it without keeping track of what is left. The obvious loop is
easier to believe, and the rule is that the two agree. Two conservation laws come with it: a sell gets what was left for it
and no more, and no buy gives more than it has.

```python
def loop(buys, sells):
    left : list(buys)
    out : []
    for s in sells:
        row : []
        for j in range(len(left)):
            k : min(s, left[j])
            left[j] : left[j] - k
            s : s - k
            row.append(k)
        out.append(row)
    return out
def overlap(buys, sells, right):
    out : []
    s0 : 0
    for s in sells:
        row : []
        b0 : 0
        for b in buys:
            k : min(s0 + s, b0 + b) - max(s0, b0)
            row.append(max(0, k) if right else k)
            b0 : b0 + b
        out.append(row)
        s0 : s0 + s
    return out
book : [qc.lists(qc.ints(0, 9), 1, 5), qc.lists(qc.ints(0, 9), 1, 5)]
qc.check(book, lambda buys, sells: qc.eq(overlap(buys, sells, False), loop(buys, sells)))
print("fixed:")
qc.check(book, lambda buys, sells: qc.eq(overlap(buys, sells, True), loop(buys, sells)))
print("the total sold is the lesser of the two sides, and no buy gives too much:")
def laws(buys, sells):
    a : overlap(buys, sells, True)
    given : 0
    for j in range(len(buys)):
        g : 0
        for row in a:
            g : g + row[j]
        if g > buys[j]:
            return False
        given : given + g
    return qc.eq(given, min(sum(buys), sum(sells)))
qc.check(book, laws)
```
```text
FAIL falsified after 1 test, 4 shrinks (52 attempts, seed 7)
buys: [0]
sells: [1, 0]
qc.eq
  where   why    a   b
  [1][0]  value  -1  0
rerun: qc.again()  or  qc.recheck(gen, prop, [1, 0, 0, 1, 1, 1, 0, 0])
fixed:
ok 100 tests (seed 7)
the total sold is the lesser of the two sides, and no buy gives too much:
ok 100 tests (seed 7)
```

**The report** shows the smallest book that tells them apart: two intervals that do not meet have an overlap below
zero, which is no quantity.

## Joins and repeated keys

**The rule.** A join has an oracle in a lookup: for each row on the left, find its key on the right. That is right as long as
no key on the right comes twice, and `key:"k"` on its generator says so. Take it away and the two differ.

```python
orders : qc.tables({"k": qc.ints(0, 4), "c": qc.ints(0, 9)}, 1, 5)
once : qc.tables({"k": qc.ints(0, 3), "v": qc.ints(0, 9)}, 1, 4, key:"k")
often : qc.tables({"k": qc.ints(0, 3), "v": qc.ints(0, 9)}, 1, 4)
def lookup(a, b):
    d : {}
    for r in b:
        d[r["k"]] : r["v"]
    out : []
    for r in a:
        if r["k"] in d:
            out.append({"k": r["k"], "c": r["c"], "v": d[r["k"]]})
    return out
def joined(a, b):
    j : a , b
    return list(j)
qc.check([orders, once], lambda a, b: qc.eq(joined(a, b), lookup(a, b)))
print("a key that repeats:")
qc.check([orders, often], lambda a, b: qc.eq(joined(a, b), lookup(a, b)))
```
```text
ok 100 tests (seed 7)
a key that repeats:
FAIL falsified after 5 tests, 3 shrinks (27 attempts, seed 7)
a: a table, 1 row
  k  c
  0  0
b: a table, 2 rows
  k  v
  0  0
  0  0
qc.eq
  where  why    a  b
  value  count  2  1
rerun: qc.again()  or  qc.recheck(gen, prop, [1, 0, 0, 0, 1, 0, 0, 1, 0, 0, 0])
```

**The report.** One row on the left and two on the right with the same key: the join gives two rows and the lookup one.
Which is right depends on what the right table is: a table of keys, where a repeat is a bug to find, or a
table of events, where the join is what was meant.

## A feed that sends the wrong type

**The rule.** A handler appends what it is sent to a column of floats. The feed mostly sends floats, and sometimes an int.
The rule is that the column keeps its type, whatever comes.

```python
def add(col, x, cast):
    r : list(col)
    r.append(float(x) if cast else x)
    return r
def kinds(xs, cast):
    col : []
    for x in xs:
        col : add(col, x, cast)
    ks : {}
    for x in col:
        ks[type(x)] : True
    return ks.keys()
feed : qc.lists(qc.one_of([qc.floats(1.0, 9.0), qc.ints(1, 9)]), 1, 5)
qc.check(feed, lambda xs: qc.eq(kinds(xs, False), ["float"]))
print("cast at the door:")
qc.check(feed, lambda xs: qc.eq(kinds(xs, True), ["float"]))
```
```text
FAIL falsified after 1 test, 2 shrinks (14 attempts, seed 7)
xs: [1]
qc.eq
  where  why    a      b
  [0]    value  "int"  "float"
rerun: qc.again()  or  qc.recheck(gen, prop, [1, 1, 1, 0])
cast at the door:
ok 100 tests (seed 7)
```

**The fix** is to cast where the value arrives, so that the types of the table are the handler's business and not the feed's.

## Text that needs escaping

**The rule.** Fields go out as a line with commas between them, and come back. The usual strings are letters, digits and
spaces, which no encoding has trouble with. The characters an encoding must escape are the ones to draw: the delimiter,
quotes, backslashes, newlines.

```python
hard : qc.strs("a,\"\\\n", 0, 5)
fields : qc.lists(hard, 1, 4)
def quoted(s):
    return "\"" + s.replace("\"", "\"\"") + "\""
def line(xs):
    out : []
    for x in xs:
        out.append(quoted(x))
    return ",".join(out)
def parse(s):
    out : []
    f : ""
    i : 1
    while i < len(s):
        if s[i] = "\"" and i + 1 < len(s) and s[i + 1] = "\"":
            f : f + "\""
            i : i + 2
        elif s[i] = "\"":
            out.append(f)
            f : ""
            i : i + 3
        else:
            f : f + s[i]
            i : i + 1
    return out
qc.check(fields, lambda xs: qc.eq(",".join(xs).split(","), xs))
print("quoted:")
qc.check(fields, lambda xs: qc.eq(parse(line(xs)), xs))
print("json:")
qc.check(fields, lambda xs: qc.eq(json_loads(json_dumps(xs)), xs))
```
```text
FAIL falsified after 6 tests, 3 shrinks (20 attempts, seed 7)
xs: [","]
qc.eq
  where  why    a   b
  value  count  2   1
  [0]    value  ""  ","
rerun: qc.again()  or  qc.recheck(gen, prop, [1, 1, 1, 0, 0])
quoted:
ok 100 tests (seed 7)
json:
ok 100 tests (seed 7)
```

**The report.** One field that is a comma comes back as two empty ones. With each field in quotes, and a quote in it
written twice, the round trip holds, and so does JSON's.

## The best of each group, and a filter

**The rule.** "The best price for each symbol on exchange N" has two steps, a filter and a maximum, and it seems not to
matter which comes first.

```python
quotes : qc.tables({"sym": qc.elements(["a", "b"]), "ex": qc.elements(["N", "M"]), "px": qc.ints(1, 9)}, 1, 6)
def best(rows):
    top : {}
    for r in rows:
        top[r["sym"]] : max(top.get(r["sym"], 0), r["px"])
    out : []
    for r in rows:
        if r["px"] = top[r["sym"]]:
            out.append(r)
    return out
def on_n(rows):
    out : []
    for r in rows:
        if r["ex"] = "N":
            out.append(r)
    return out
qc.check(quotes, lambda t: qc.eq(best(on_n(list(t))), on_n(best(list(t)))))
```
```text
FAIL falsified after 8 tests, 7 shrinks (57 attempts, seed 7)
t: a table, 2 rows
  sym  ex   px
  "a"  "N"  1
  "a"  "M"  2
qc.eq
  where  why    a  b
  value  count  1  0
rerun: qc.again()  or  qc.recheck(gen, prop, [1, 0, 0, 1, 1, 0, 1, 2, 0])
```

**The report.** A price on `N` and a better one on `M`. With the filter first the row on `N` is the best; with the maximum
first the row on `M` is, and then the filter throws it away. Neither is wrong; they ask different questions, and the one that was
meant is the first.

## The last n items

**The rule.** `xs[-n:]` is how the last n items are often written. The other way counts from the front.

```python
def tail_(xs, n):
    return xs[max(0, len(xs) - n):]
g : [qc.lists(qc.ints(0, 9)), qc.ints(0, 9)]
qc.check(g, lambda xs, n: qc.eq(xs[-n:], tail_(xs, n), "loose"))
print("n of at least 1:")
qc.check([qc.lists(qc.ints(0, 9)), qc.ints(1, 9)], lambda xs, n: qc.eq(xs[-n:], tail_(xs, n), "loose"))
```
```text
FAIL falsified after 10 tests, 0 shrinks (7 attempts, seed 7)
xs: [0]
n: 0
qc.eq
  where  why    a  b
  value  count  1  0
rerun: qc.again()  or  qc.recheck(gen, prop, [1, 0, 0, 0])
n of at least 1:
ok 100 tests (seed 7)
```

**The report.** `-0` is 0, so none of the items is written the same way as all of them. An `n` that is
computed can be 0, and that is the case nobody types by hand.

## Forward fill, by symbol

**The rule.** A table of quotes with gaps in the price, and a fill that carries the last price forward. Done without a look at
the symbol, `b` gets `a`'s price. The rule is that a symbol's filled prices are only ever prices that symbol had.
`frequency` draws a gap once in four, so that gaps are common but not the rule.

```python
quotes : qc.lists({"sym": qc.elements(["a", "b"]), "px": qc.frequency([[3, qc.ints(1, 9)], [1, None]])}, 1, 6)
def fill(rows, by):
    last : {}
    out : []
    for r in rows:
        k : r["sym"] if by else "all"
        if type(r["px"]) != "NoneType":
            last[k] : r["px"]
        out.append(last.get(k))
    return out
def own(rows, by):
    had : {"a": [], "b": []}
    for r in rows:
        had[r["sym"]].append(r["px"])
    f : fill(rows, by)
    for i in range(len(rows)):
        if type(f[i]) != "NoneType" and f[i] not in had[rows[i]["sym"]]:
            return False
    return True
qc.check(quotes, lambda rows: own(rows, False))
print("by symbol:")
qc.check(quotes, lambda rows: own(rows, True))
```
```text
FAIL falsified after 2 tests, 3 shrinks (42 attempts, seed 7)
rows: [{"sym": "a", "px": 1}, {"sym": "b", "px": None}]
rerun: qc.again()  or  qc.recheck(gen, prop, [1, 0, 0, 1, 1, 1, 1, 0])
by symbol:
ok 100 tests (seed 7)
```

**The report.** Two rows: a price for one symbol and a gap for the other, which is filled with it.

## Large ints

**The rule.** The Fibonacci numbers are ints. An int in Shakti has 64 bits, and a sum that does not fit becomes a float.

```python
def fib(n):
    a : 1
    b : 1
    for i in range(n):
        c : a + b
        a : b
        b : c
    return b
qc.check(qc.ints(0, 200), lambda n: qc.eq(type(fib(n)), "int"))
```
```text
FAIL falsified after 6 tests, 3 shrinks (27 attempts, seed 7)
n: 91
qc.eq
  where  why    a        b
  value  value  "float"  "int"
rerun: qc.again()  or  qc.recheck(gen, prop, [91])
```

**The report.** Shrinking found the first `n` that fails, because every one after it fails too. A rule about a range of
inputs like this one is also the cheapest way to document a limit.

## A call that must refuse

**The rule.** Some inputs should be refused, and the refusal is what to test. `outcome` makes data of what a call does, raised or
given back, so the property can ask for the refusal, and for the message.

```python
def price(p):
    if p <= 0:
        raise "price must be positive"
    return p
def forgets(p):
    return p
def refuses(f, p):
    want : {"ok": True, "value": p} if p > 0 else {"ok": False, "error": "price must be positive"}
    return qc.eq(qc.outcome(f, p), want)
qc.check(qc.floats(-9.0, 9.0), lambda p: refuses(price, p))
print("one that forgets:")
qc.check(qc.floats(-9.0, 9.0), lambda p: refuses(forgets, p))
```
```text
ok 100 tests (seed 7)
one that forgets:
FAIL falsified after 0 tests, 0 shrinks (3 attempts, seed 7)
p: 0.0
qc.eq
  where      why      a     b
  ["value"]  missing  0.0
  ["error"]  missing        "price must be positive"
  ["ok"]     value    True  False
rerun: qc.again()  or  qc.recheck(gen, prop, [0, 0, 0])
```

**The report.** The function that forgets to refuse takes a price of 0.

## A loop that does not end

**The rule.** Whatever it is given, the function comes back. `root` looks for the whole part of a square root: from a guess, it takes the mean of the guess and
`n` over the guess, until that no longer changes. A property cannot see that a call never returns, so the suite is run with `crash`,
which stops an example that takes longer than `limit` seconds.

```python
def root(n):
    x : n
    while True:
        y : (x + n // x) // 2
        if y = x:
            return x
        x : y
def mended(n):
    x : n
    while True:
        y : (x + n // x) // 2
        if y >= x:
            return x
        x : y
def rule(f):
    def p(n):
        r : f(n)
        return r * r <= n and (r + 1) * (r + 1) > n
    return p
g : qc.ints(1, 10000)
qc.main(argv, {"root": [g, rule(root)], "mended": [g, rule(mended)]}, crash:True, limit:1)
```
```text
FAIL root
     FAIL died after 5 tests, 1 shrink (9 attempts, seed 7)
     n: 3
     it was stopped: no end in 1 second
     rerun: qc.recheck(gen, prop, [3])
ok   mended: 100 tests (seed 7)
1 of 2 properties ok
```

**The report.** From 3 the guesses are 2, 1, 2, 1 and so on. It is so for every `n` that is one less than a square. The guesses go down until they are there, so
the fix stops at the first that does not. `main` reads the options of the command line, so `--limit 30` gives a slow machine more time.
A call that crashes the interpreter is found in the same way. While it waits to be mended, `xcrash:"its number"` in the settings of the property keeps the suite passing.

## Two versions that both refuse

**The rule.** A new version of a function should do what the old one does, for every input. Where both refuse, the words of
the refusal may differ, and often that is no fault: `eq` on the two outcomes would stop at the first such input. Say what counts
as agreeing in a function of your own, and count those cases with a label, so that you see how many there are. A misspelt name can make both
refuse every time, so `cover` asks that enough inputs have an answer.

```python
def old(a, b):
    return a // b
def new(a, b):
    if b = 0:
        raise "cannot divide by nothing"
    return int(a / b)
def agree(a, b):
    x : qc.outcome(old, a, b)
    y : qc.outcome(new, a, b)
    qc.cover("an answer", 20, x["ok"])
    if not x["ok"] and not y["ok"]:
        qc.label("both refuse" if x["error"] = y["error"] else "both refuse, in other words")
        return True
    return qc.eq(y, x)
qc.check([qc.ints(0, 99), qc.ints(0, 9)], agree)
print("below zero:")
qc.check([qc.ints(-99, 99), qc.ints(0, 9)], agree)
```
```text
ok 100 tests (seed 7)
  label                        n   %      needs
  an answer                    53  53.54  20.00
  both refuse, in other words  46  46.46
below zero:
FAIL falsified after 3 tests, 2 shrinks (29 attempts, seed 7)
a: -1
b: 2
qc.eq
  where      why    a  b
  ["value"]  value  0  -1
rerun: qc.again()  or  qc.recheck(gen, prop, [-1, 2])
  label                        n  %       needs
  an answer                    2  100.00  20.00
  both refuse, in other words  0  0.00
```

**The report.** One side refusing where the other gives an answer is still a difference, since only one of the outcomes has a `value`. If
the messages matter too, leave out the `if`: `eq` compares them as it does answers. To let one pair of messages pass and no
other, compare them in the `if`.

## A pivot that loses a value

**The rule.** A pivot turns rows of symbol, day and quantity into one row for each symbol with a column for each day. Whatever
its shape, the total should be the same: a *conservation law*, which needs no oracle.

```python
sales : qc.lists({"sym": qc.elements(["a", "b"]), "day": qc.elements(["mon", "tue"]), "n": qc.ints(0, 9)}, 1, 6)
def pivot(rows, add):
    out : {}
    for r in rows:
        if r["sym"] not in out:
            out[r["sym"]] : {}
        d : out[r["sym"]]
        d[r["day"]] : r["n"] + (d.get(r["day"], 0) if add else 0)
    return out
def total(p):
    n : 0
    for k, d in p:
        n : n + sum(d.values())
    return n
def kept(rows, add):
    want : 0
    for r in rows:
        want : want + r["n"]
    return qc.eq(total(pivot(rows, add)), want)
qc.check(sales, lambda rows: kept(rows, False))
print("adding:")
qc.check(sales, lambda rows: kept(rows, True))
```
```text
FAIL falsified after 6 tests, 4 shrinks (42 attempts, seed 7)
rows: [{"sym": "a", "day": "mon", "n": 1}, {"sym": "a", "day": "mon", "n": 0}]
qc.eq
  where  why    a  b
  value  value  0  1
rerun: qc.again()  or  qc.recheck(gen, prop, [1, 0, 0, 1, 1, 0, 0, 0, 0])
adding:
ok 100 tests (seed 7)
```

**The report.** Two rows for one symbol and day: the later replaced the earlier. A pivot has to say what it does with
two values for one cell, and the law asks.

## Running totals, and splitting the input

**The rule.** A total kept as rows arrive should not depend on how the rows were cut into batches. So: the whole at once, against the
first `k` and then the rest. This needs no oracle, only the function itself. The bug: each batch starts from nothing.

```python
rows : qc.lists(qc.ints(0, 9), 0, 8)
def totals(xs, start):
    out : []
    n : start
    for x in xs:
        n : n + x
        out.append(n)
    return out
def split(xs, k, carry):
    a : totals(xs[:k], 0)
    b : totals(xs[k:], a[-1] if carry and len(a) > 0 else 0)
    return a + b
qc.check([rows, qc.ints(0, 8)], lambda xs, k: qc.eq(split(xs, k, False), totals(xs, 0)))
print("carried over:")
qc.check([rows, qc.ints(0, 8)], lambda xs, k: qc.eq(split(xs, k, True), totals(xs, 0)))
```
```text
FAIL falsified after 11 tests, 4 shrinks (49 attempts, seed 7)
xs: [1, 0]
k: 1
qc.eq
  where  why    a  b
  [1]    value  0  1
rerun: qc.again()  or  qc.recheck(gen, prop, [1, 1, 1, 0, 0, 1])
carried over:
ok 100 tests (seed 7)
```

**The report.** Two rows, cut between them, the first not 0.

## Merging two dicts

**The rule.** A merge of settings into defaults: the right side wins, nothing is lost, and merging twice is merging once. The bug
is a test for a value that is there which also skips 0.

```python
d : qc.dicts(qc.elements(["a", "b", "c"]), qc.ints(0, 9), 0, 3)
def merge(x, y, right):
    out : {}
    for k, v in x:
        out[k] : v
    for k, v in y:
        if right or v:
            out[k] : v
    return out
def laws(x, y, right):
    m : merge(x, y, right)
    for k in y.keys():
        qc.eq(m.get(k), y[k])
    for k in x.keys():
        if k not in y:
            qc.eq(m.get(k), x[k])
    return qc.eq(merge(m, y, right), m)
qc.check([d, d], lambda x, y: laws(x, y, False))
print("fixed:")
qc.check([d, d], lambda x, y: laws(x, y, True))
```
```text
FAIL falsified after 1 test, 0 shrinks (9 attempts, seed 7)
x: {}
y: {"a": 0}
qc.eq
  where  why   a              b
  value  type  NoneType None  int 0
rerun: qc.again()  or  qc.recheck(gen, prop, [0, 1, 0, 0, 0])
fixed:
ok 100 tests (seed 7)
```

**The report.** An empty dict and one with a 0 in it, which is lost.

## An append log

**The rule.** Records are added to a file, one to a line, and read back. The model is the list of them. The third
command stands for a restart: the writer is opened again, and this one starts its file afresh.

```python
F : "/tmp/qc_cookbook_log"
W : {"wipes": True}
def reopen(_):
    if W["wipes"]:
        write(F, "")
def append(x):
    write(F, read(F) + json_dumps(x) + "\n")
def all_(_):
    out : []
    for l in read(F).split("\n"):
        if l != "":
            out.append(json_loads(l))
    return out
def fresh():
    write(F, "")
    return []
log : qc.machine({
    "append": {"gen": lambda m: qc.strs(), "run": append, "next": lambda m, x, r: m + [x]},
    "reopen": {"run": reopen},
    "read": {"run": all_, "post": lambda m, x, r: qc.eq(r, m)}
}, start:fresh, steps:[0, 12])
qc.check(log, None)
W["wipes"] : False
print("kept:")
qc.check(log, None)
sh("rm -f " + F)
```
```text
FAIL falsified after 7 tests, 5 shrinks (32 attempts, seed 7)
qc.post qc.eq
  step  cmd     arg   res  model
  0     append  ""    3    [""]   ok
  1     reopen  None  0    [""]   ok
  2     read    None  []   None   <-
  where  why    a  b
  value  count  0  1
rerun: qc.again()  or  qc.recheck(gen, prop, [1, 0, 0, 1, 1, 1, 2])
kept:
ok 100 tests (seed 7)
```

**The report.** One record, a restart, and nothing there. A test of `append` and `read` alone would never have seen it: the
command that seems to do nothing is the one that finds the bug.
