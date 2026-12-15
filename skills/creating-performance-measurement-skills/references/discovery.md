# Discovery

What to find in the project, where to look, and how to prove each fact.
Placeholders in square brackets stand for whatever this project uses.

## Facts to find

### Paths worth measuring

- Candidates: the first page or command a user meets, the path with the most
  data behind it, a job with a deadline, anything past issues or commits call
  slow.
- Prefer a whole path a person waits on over one function. A faster function
  matters only as its share of that path.
- For each: the entry point, what starts and ends the wait, and the target
  when the project states one.

### Existing measurements

- Benchmark or load scripts, profiling setup, timing in logs, size budgets,
  and checks CI runs on any of them.
- What each one times, counts, and ignores. Read it before trusting it.

### Production settings

- From the deploy configuration, container files, and environment files: build
  mode, runtime flags, worker and thread counts, connection pools, caches, log
  level, data store.
- The command that runs the project that way on this machine, and the line or
  response that shows it did. A development server is a different program.
- Settings a local run cannot match, such as the network or the hardware. Each
  one limits what the number says.
- A setting that starts work reaching outside, such as a job runner inside the
  server: leave it off, and list it with the settings a local run cannot match.

### Data

- How much data the path handles in production: a figure the project states,
  or the user's answer. Never a guess written down as a fact.
- The command that makes that much data in a disposable store, its run time,
  and how to check the row or file count after. A seed made for development is
  usually too small to show a slow path.
- The shape that matters to the path: rows per parent, text length, the
  largest case.

### Tools

- The timing and profiling tools the project or its runtime already has.
- The profiler command, and where in its output the top cost shows. Warm the
  project up before profiling when the measurement does.

## Running a measurement

- Check the machine's load first, and write down the core count.
- Alternate the two sides by the smallest unit the tool allows, such as one
  request: A, B, A, B. Whole runs that alternate pick up changes in load.
- Restart both sides before every comparison, never one. A process that has
  already done thousands of units can be slower than a new one running the
  same code.
- Discard warmup samples only when production runs warm, and record how many.
- Two versions need two working copies, each with its own build, port, and
  data store. Prove the command that puts uncommitted edits into a copy, and
  check that the copy holds the change before measuring. Two copies of the
  base version report "no difference".
- Take the profile in a separate run. Profilers slow the work down.
- Watch the program that sends the load. When it saturates first, the number
  describes it and not the project.

## Proving a measurement

1. **Same version, both sides.** One comparison is the difference between the
   two sides' medians. Make at least 10, spread over the session. The largest
   difference is the variation, written as a percentage, because load moves the
   medians. Raise it whenever a later same-version comparison exceeds it. A
   difference counts when it is larger than the variation in two of three
   comparisons, in the same direction.
2. **Planted slowdown.** In a scratch copy, add a delay or extra work to the
   measured path, about twice the variation. The measurement must report that
   side as slower. Then plant the same delay outside the path: the result must
   not move. Plant again when the variation rises afterward.
3. **Planted failure.** Make the path fail, for example by removing the data it
   reads. The failure count must rise and the exit code must be nonzero. A
   rejected request is often the fastest one. Then kill the measuring tool's
   own processes mid-run: the run must end, and exit nonzero.
4. **The work happened.** The completed work count matches the requests sent,
   and the output holds the data it should, not just a success status.
5. **The limiter.** The profile's top cost, mapped to a source line or to the
   resource that runs out. A profiler can blame the wrong line. Check it in a
   scratch copy: remove that cost and measure. The time saved should be close
   to its share of the run. When it is not, the profile is wrong.

A variation above about 10% of the baseline hides most real changes. Reduce it
first: more samples per run, a fixed data order, a quieter machine. When it
stays high, say so next to the baseline.
