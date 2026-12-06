# Rubik's Cube Solver — make.fun entry (run 20261206)

A two-phase Rubik's cube solver for the make.fun competition
`rubiks-cube-solver-01-run-20261206`. One program answers every cube of
a drawn set: it reads `<input>/<id>/cube.txt` (54-letter facelet
strings, Kociemba order U,R,F,D,L,B) and writes
`<output>/<id>/solution.txt` with a solving move sequence in the
half-turn metric, as short as it can find within a deterministic
node-count budget shared by the whole set (no clock is ever read, so
repeated runs write identical bytes).

## Method

- Kociemba two-phase search, implemented in Rust and compiled to
  WebAssembly, embedded in `main.ts` as base64; the tables are built
  at startup, so the repository stays small.
- Six frames (three whole-cube axis rotations x normal/inverse); the
  three best-bound frames are searched.
- Pruning tables: (twist x slice), (flip x slice), (twist x flip) for
  phase 1; (corner perm x slice perm) and (edge perm x slice perm)
  for phase 2, which is solved optimally at every subgroup entry;
  plus a (corner perm x slice position) table used as a total-length
  bound inside the phase-1 enumeration.
- The phase-1 enumeration of each frame is an explicit resumable
  stack search whose progress persists inside the WASM session, so
  repeated budget pumps never re-walk a finished depth round.
- Set-level budget policy: a probe pass solves every cube, then the
  cubes are visited hardest-first — an equal share of the remaining
  pool each, plus a deep bonus for the three hardest cubes, whose
  shortest solutions hide in deep single-frame rounds. Solutions are
  written after every pass, so the output on disk is always complete.

## Layout

- `main.ts` — the whole entry: driver, facelet conversion, and the
  embedded WASM core.

## License

MIT — see `LICENSE`.
