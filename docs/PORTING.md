# Porting notes

shakti-check is a port of Dave Laing's qcheck (MIT). The source was its working tree at commit
`10bee9218c967696e12cfbbfce929adf90d47262` with uncommitted changes (the tree was being edited), copied on the day of the port. Tested
on Shakti 0.17.0, macOS (Apple M2) and Linux (aarch64).

The engine is the same: an example is a function of a recorded sequence of ints, each drawn in a range with an
origin; replaying the sequence gives the example again, and shrinking edits the sequence. The interface is new, with the names
Python programmers know from Hypothesis where there was one.

## Features

| feature of the source | here | |
|---|---|---|
| choice sequence, clamped and strict replay | ported | `replay`, `strict`, the setting `clamp` |
| spans; delete, zero, sort, descend, lower together, keep a sum or a difference, trade, drop runs | ported | the passes of the shrinker, `_PASSES` |
| | added | passes for a length drawn as a choice of its own, a matrix's columns, blocks, and the three values nearest an origin |
| small spaces listed, "every input tried" | changed | an odometer over the last sequence in place of a tree of what was seen. A generator that reads the size, or that the size cuts short, is never called exhausted |
| size ramp, budgets, discards, giving up | ported | the default size is 50, for the interpreter's speed |
| seeds, `again`, `recheck`, the rerun line | ported | the random numbers are made in the library, as Shakti has none, so a seed gives the same run on every machine |
| labels, classify, collect, cover with confidence bounds | changed | a requirement fails by a test that may be made after every example, not by a 95% interval |
| | added | the setting `secs`; `assume`, `discard` |
| failure database | changed | only for named checks and suite entries: a function has no text to make a key from |
| ints, floats, bools, chars, strs, vectors, lists, dicts, elements, weighted choice, optional | ported | |
| whole values of any kind | ported | `values`, with matrices, and `atoms`; `errors` is apart |
| | added | `matrices`, and `source`, which writes any value as text that evaluates to it |
| typed nulls and the wide family of time types | dropped | Shakti has `None` and no typed nulls; `dates`, `times` and `datetimes` are here |
| tables: sorted, distinct and dependent columns, keys | ported | `ascending`, `distinct`, `dependent`, and `key:` for distinct combinations |
| tables shaped like a sample | changed | `like(x)`, for any value. Attributes, enumerations and foreign keys do not exist here |
| keyed tables, attributes on vectors, a table of blocks | dropped | no such values; draw columns with `bulk` for a large table |
| trees with a range of children | ported | `trees`; the budget is split by uniform cuts. The law on exact counts of nodes was dropped with the older method |
| | added | `recursive`, after Hypothesis, for data that is not a tree of one kind of node |
| map, filter, bind, functions that draw | ported | methods as well as functions |
| properties by position, by name, whole, or drawing for themselves | ported | names are found by asking the function, without running it |
| `eq` with a diff, `note` | ported | a diff has a path, a reason and both sides as text |
| | added | `same`, `diff`, `close`, `outcome` as functions of their own; loose and near comparison |
| errors as failures | changed | an error may be raised or be a value; both count, and `outcome` makes data of either |
| a backtrace in the report | dropped | Shakti gives a program none |
| state machines: pre, gen, run, post, update, weights, invariant, init, a finaliser | ported | a dict of commands. `next` may change the model in place. `errors:True` lets a command fail as part of the test |
| functions named by symbols, to see a fix | not needed | names in a function are looked up when it runs, so `again()` sees a function defined again |
| suites, main, exit codes, options | changed | `main` is given `argv`, which a module cannot see; `given` collects properties; options are names and numbers |
| `must` for other test frameworks | ported | the sample files for three frameworks were dropped: none of them exists for Shakti |
| | added | masks for known findings (`known`, `excuse`, `unmask`) and `xfail` |
| | added | `crash`, `limit` and `xcrash`: a property that kills the interpreter, ends the script or never returns is caught, shrunk and saved |
| | added | `join`, because each import of a module runs it again |
| results as JSON | partly | a result is a dict; `json_dumps` takes the parts that JSON can hold |

Examples ported: a first property, trees, a stack, an order's lifecycle, a suite, the as-of join, and an order management
system (`examples/oms.ie`: rewritten for Shakti in one file, with the end of a day kept in memory and not written to a
database, and without its walkthrough). New: programs as text with a model and a mask. The cookbook has the recipes that carry over, with
their code written afresh. Left out of it are those about things Shakti has not got: a partitioned database, attributes,
functional queries, views, amending by name, compressed files, patterns; some one-line laws of built-ins; and messages between processes. Its
recipes use built-ins only, since a module path is one directory and `sql` lives in another. Not ported: the examples over
sockets (publish and subscribe, a system in another process), the market data pipeline, the walkthroughs and the tour. The tests were rewritten rather than transliterated, by the same division: core, generators,
distribution, shrinking, stopping, outcomes, machines, reports, the library's own laws, suites and documents. Added: a table of
every generator with a spread of arguments (`t/every.ie`), for a test that all it is said to give comes up in a check (`t/ends.ie`) and one
that a listing said to be whole is (`t/whole.ie`).

## Decisions

- **Verdicts.** `None` passes, so a property may be a run of `assert`s. A property that gives a number or a str is taken for a
  mistake and fails with a message that says so.
- **Lists of generators are positional, always.** `check([1, 2], prop)` calls `prop(1, 2)`; a constant list needs `just`.
- **What counts as the same failure**: the phase, and the message but for the values that it tells of. A message is read once, into words, signs and values (a number, a str of the input, a list, a dict), and two questions are
  asked. Whether shrinking may take the one for the other is generous: the same words, values in the same places, and of the signs only those that surely are not of a value. Whether they differ in nothing but values of the same kind is strict,
  and when they do not, the report has the first message too. So a slip to another fault is not taken, or it is said, but for messages that differ in a number or in a str of the input alone. A message that quotes
  the input in some other way (part of a str, a length in words) stops the shrinking early; the report then names the simpler failure it saw. `same:False` accepts any failure.
- **The shrinker always ends.** A pass that asks many thousands of questions in a row and gains nothing is stopped, and the report says so: that is a
  fault in the library. That the budget of attempts ran out is said too.
- **The counterexample is drawn again** from its choices before it is reported, because a property may change its input.
- **A failure that does not come again** with its choices is reported as flaky and not shrunk. The shrunk one is run once more at the
  end, as `recheck` runs it, and is flaky too if it passes.
- **A discard cannot be caught.** `assume`, a filter that gives up and a draw past the end of a replay raise errors, which a property's own
  `try` or `outcome` may catch. The example is discarded all the same: otherwise the shrinker would take the missing draw for a failure.
- **The size grows with what is drawn, not with what passes.** A filter that refuses the empty list would otherwise be asked for one until the run gave up. The price is that a run which
  discards much is at the full size sooner. With nothing kept after `n + 10 * disc` examples it gives up, since full-sized ones that are all refused take long.
- **The last quarter of a run is at the full size**, so that what comes up only there has more than one example to do it in.
- **A length that is given is kept.** The size caps only what has no most of its own. A range that is given is reached at the full
  size, however deep the generator is, which can make nested examples large: give small ones there.
- **Size and replay.** The shrinker works at the full size, so the rerun line needs no more than the choices. When a failure
  comes only at the size it was drawn at, the line gives that size. It gives `choices`, `depth` and `tries` too, where they are not
  what `qc.cfg` has or not what the library comes with.
- **Instances of classes are copied**, field by field, as other values are, so that each example has its own. One that holds itself has a copy that holds itself. The language does not tell whether two values are the same one, so a field is
  changed for a moment in one and looked for in the other.
- **Distinct means distinct by value**, whatever asks for it: `1`, `1.0` and `True` are one, as they are for a dict, because a
  list of ints and floats is packed into floats. An example whose values become equal when packed is discarded.
- **The command line comes first**, then an entry's own settings, then those given to `main`, then `qc.cfg`.
- **`seed` in a check is refused**, as it would restart the stream the examples come from.
- **`draw` outside a check is refused**, and `example` is there for that. Another import of `qc` cannot know that a check
  is running, so this is what stops an unjoined module's function from drawing where nothing is recorded.
- **`join` merges.** A module registers its properties and masks when it is imported, which is before anybody can join it, so
  what it has by then is added to the script's. One name in two modules is refused before anything is changed. Masks may share an id, as they may in one module.
- **The joining script's settings win**, all of them. A module's own would depend on the order of the joins, and one that lowers `n`
  for itself would lower it for every file.
- **A copy that is not joined cannot be found** by `main`: modules share no state and the language lists no names. The
  reference says so first, and shows a layout in which it is hard to miss.
- **What registers or judges takes `*args, **kw`** and looks at them itself, because the language's own refusal is an error value, and a decorator stores it. The cost is
  that the signature is in the docstring. `note`, `cover`, `eq` and the like, which run in every example, are left as they are: as statements they fail the property.
- **`main` takes `count`**, how many properties there are to be. No other way was found to notice a decorator with a misspelt name, or a module that was not joined.
- **Crashes are caught by a parent process**, which never runs a property. The language has no `fork`, and starts processes only by `sh`, so a child is the same script started again. It comes to
  the same suite by the same way, which is what gives it the properties: a function cannot be passed to it. So `crash` is for `main` and `suite`, which have a name for each property, and not for `check`, which has none.
    - One child runs all the properties, and notes only which it is at, so the cost while nothing dies is one start of the script. The input is found afterwards, by running the property again with the same seed and writing down each example before it runs. The run tells of one in a thousand, at least, so only the last thousand are written, and the search has its end there: it takes longer than the run did, so the setting `secs` would end it too soon.
    - What is written down of an example is the state of the random numbers. A child that runs it alone then writes each choice and span as it is made, so the choices are known even when the generator is what died.
    - The shrinker runs in a child too, as it is, and goes on through every candidate that comes back. One that dies becomes the current one, and a new child goes on from it, at the same pass. So a step that helps costs a process, and one that does not costs what it always did.
      What is left is run alone at the end; if that does not die, the shrinking is done once more, with each step run alone before it is taken. A pass finds how far a choice will go by doubling, which a new process has forgotten,
      so a child first makes the last step again, twice as far. Without that a sum of two choices went down one by one, in 354 processes where 26 do.
    - A child is told what the ones before it would have left: the seed, the saved failure that the run tried first (which it may have forgotten since), the last failure, and the counts of the masks. Without the first two the search would count the examples otherwise.
      It is not told what earlier properties did to the script's values, nor to `qc.cfg`; a death that needs that is flaky.
    - An example that never returns is noticed by a loop in the shell that looks at a file; the child writes there no more than once a second or each quarter of `limit`. So the limit is on the clock of the wall, and an example is stopped late, at the default limit by two to three seconds. While a failure is shrunk it is told of the start and end of each example, as the shrinker may take long between two.
    - Choices are written down on the output, which is the one file that the language can add to; a filter in the shell keeps those lines. The time that takes is added to the limit.
    - Files between the processes are in a new directory below `TMPDIR`, one for each child, and are removed at the end, also by the shell's loop when the parent was killed. The file for the child is emptied as it is read: a script that the code under test starts is not taken for a child.
    - A child is given nothing on its input: the first would use up what the next needs.
    - `xcrash` is a word of its own, not a use of `xfail`: who declares a wrong answer does not mean a crash.
- **`xfail` hides failures, not mistakes**, as far as the message tells them apart: an undefined name or function, a method that is not there, a call with the wrong arguments, and any message of `qc` itself
  are mistakes. One of them may be the finding, but a mistake that is told of can be looked at, and one that is hidden cannot; `outcome` is the way round. A method of `None` is left a failure.
- **`eq` fails when it is given an error**, on either side or both. Two errors with one message were equal, and a misspelt helper used on both sides passed every
  input. Comparing refusals is asked for, by `outcome`. Errors inside a value are part of it, and compared by message; `same` and `diff` give an answer and no verdict, so they compare all errors so.
- **A class is taken for a function that makes a value**, since it can be called, and refused where a verdict or a generator is wanted.
- **A machine's system and model share no values.** `run` has a copy of the input, and `post` and `next` see the answer as it was when it was given. With one list for all, a system that lost
  its input and emptied the caller's list passed, as the model saw the emptied one. The price is that an object which `run` gives is a copy too, and does not follow the system.
- **`secs` limits shrinking as well**, to as long again, and not to what is left: a failure found at the last moment would not be shrunk at all.
- **A number that cannot be meant is refused**, not brought into range: 80 for a probability was 1, and `optional` then never gave `None`. `t/numbers.ie` has the odd values for each argument and setting.
- **Lists that may be long are appended to through a function**, `_push`. The language copies the whole list at each append in the function that made it, or to one held in a dict.
- **A machine that is stuck is no pass.** A sequence that ends for want of a command that can run, short of the least that `steps` asks for, is an error of the machine, with its step, its model and the commands that
  refused. With no least, or 0, it may end there, as a machine can have an end state; but when no sequence of the run got past the first model the run fails, as nothing was tested. Until the ninth
  review both passed, as "every input tried". The report of a pass names the commands that never ran.
- **A finite set of values is listed once for each generator**, and what is left of it kept as places, not as values. A set of up to 1024 values is drawn from by place, so nothing is retried, and is now as
  quick as a wider range, which is drawn from again until the value is new.
- **A long list is made plain before it is made short**: its items go to their simplest all together, then by halves. When the length is what matters that is most of the work, and
  of items that are alike the shrinker has to drop only one to know about the others.
- **An empty column or list without a type is refused by `like`**, rather than taken for ints.
- **A long block is shrunk from the coarse to the fine**: chunks dropped, chunks to the origin, all items as near as they can come together; single items come last of all passes, so that they
  use up no attempts that the other choices need.
- **Ids given to `unmask` that no mask has** are told of after a run and not refused, since the mask may be registered later, and `QC_UNMASK` may be set for several scripts.
- **`excuse` gives `False`**, not `None`, when no mask explains a mismatch: a property may end in `or`, and `None` passes.
- **Floats are finite unless asked for**, in vectors, matrices and what `like` makes as in `floats()`. `atoms` and `values`, which are for anything there is, have the others.
- **Coverage** fails on evidence of a million to one, by a likelihood ratio (a uniform mixture over the rates) that holds at every
  look. Rates are measured on random examples at the full size, never on a listing or on the small examples a run begins with,
  so the run stops growing its examples from the first `cover` on.
- **A saved failure** has the settings that decide what an example is, and a file name made from the whole name.
- **An error in a state machine's `run` is a failure**, unless the command says that errors are answers. An error
  in `pre`, `gen` or `next` is a mistake in the test, and is reported as an error in a generator, with the steps so far.
- **A command's number** is its place among all commands, not among those that can run; the record is corrected to
  what ran. So deleting a step does not change what the later ones mean.
- **Lists come out as a literal would**: ints are a `list[int]`, rows of one length a matrix. The values of a list of generators do not: they are
  arguments, or parts of one value, and each keeps its type, so they are packed only where that changes none of them.
- **`eq` is strict** by default (types, the sign of zero, the order of a dict), and `"loose"` is there for a model that
  computes in other types.
- **State** is kept in dicts at the top of `qc.ie`, one for each concern.

## Things about Shakti that shaped the code

- An error value stored in a variable is silent, and raises when it is dropped or used as a condition. So everything
  a user's function gives is looked at (`_raised`), and lists that may hold errors are built with `append`: a literal with an error
  in it is that error.
- `return f()` inside `try` does not catch an error value that `f` gives, so results are stored first.
- `repr` of a vector of floats gives six digits, so `show`, `same` and `source` go item by item.
- `x = None` compares a list item by item, so the code asks for the type.
- A module is run once for each importer, and shares nothing, not even through `eval`, which runs at the top of the module that calls it: see `join` in the reference.
- A call that lacks an argument, or has a keyword it does not know, fails before the body runs; the message has the
  parameter's name. That is how a report knows what to call an input. A property that takes `**kw` is run once more by this,
  when it has no parameter that must be given, or one with a default, or when a dict of generators has names that are not among its parameters.
- `find` on a str takes a second argument and ignores it, so a search from a place is a search of the slice.

## Limits

- A module that has its own import of `qc` and was not joined can still call `sample` or `example` inside a property; those
  values are not part of the example, and nothing says so.
- Properties and masks of a module that was not joined are not seen, and neither is a property under a misspelt decorator. `main` says nothing of them, unless it is given their `count`.
- Without `crash`, a check cannot stop a property that never returns, and an interpreter that crashes leaves no record of the input. With it, `check`, `must` and `recheck` still cannot: only a suite can be run again from outside.
- `crash` runs the script from its top for every child. A script that does something else each time, or cannot be run twice, is refused where that is seen (another argv, other names) and is flaky where it is not.
- A crash that needs what earlier examples did to the process is told as flaky, with the seed. It is not shrunk, as that would be to shrink a whole run.
- Shrinking a death keeps to the kind of its end and not to its place: two faults that both give signal 11 are one to it.
- A process that the code under test starts and lets go of (its parent has ended) is not found when an example is stopped.
- While `crash` looks into a death, the system may write a report of each crash, as macOS does; core files are turned off for all but the first.
- The shrinker is greedy: it ends where no single edit helps. Of 40 arbitrary properties of short lists (`t/self.ie`), it found
  the least counterexample there is for 37.
- Two lists inside a list that must keep the same length are often not made shorter together: over 40 seeds, 18 ended at `[[0], [0]]` where that was the least. As two
  arguments of the property 35 did, and all 40 when both were drawn with one length, `n : qc.draw(qc.ints(0, 50))` and then `qc.lists(g, n, n)` twice.
- The listing of a small space claims to have tried every input. That is false if a generator reads anything but its
  choices, and is caught only when the ranges it asks for change.
