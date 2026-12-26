# One Translate to a JSON Array: C-Scanner RLE Decoder

[![make.fun · u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8](https://make.fun/badge/u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8.svg)](https://make.fun/bounty/u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8)
[![rank](https://make.fun/badge/u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8/renprayoga/u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8/rank.svg)](https://make.fun/bounty/u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8/leaderboard)
[![reward](https://make.fun/badge/u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8/renprayoga/u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8/reward.svg)](https://make.fun/bounty/u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8)

Entry for the [make.fun bounty](https://make.fun/bounty/u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8)
"Fastest Run-Length Decoder in Python 3.13".

## What it does

`main.py` reads the one run-length encoded line the grader places in
`/input/<id>.in` (pairs like `a3b12c1`) and writes the decoded string
plus a single newline to `/output/<id>.out`. With no grader files it
falls back to stdin/stdout, so `echo a3b2c1 | python3 main.py` prints
`aaabbc`.

## How it is fast

Every stage runs in a C loop; Python never walks the pairs:

- `str.translate` rewrites each letter to a comma, turning the line
  into the body of a JSON array of counts (`a3b12c1` -> `,3,12,1`).
- The C scanner behind the standard `json` module (`_json`, imported
  directly so the `json` package and `re` never load) parses that
  array into a list of ints in one pass.
- A second `translate` deletes the digits, leaving the letters.
- `map(operator.mul, letters, counts)` repeats each letter its count
  of times and `str.join` stitches the runs together.

Final input names `f01`..`f10` are tried directly, so the common path
needs no directory listing; any other name is found by listing
`/input` once. Reads and writes use single `os.read`/`os.write` calls
for the sizes the brief allows (at most 100,000 pairs decoding to at
most 1,000,000 letters).

## Edge cases

- One pair with the largest count (`k1000000`), adjacent pairs with
  the same letter (`a2a3`), counts with internal zeros (`e101`), and
  the empty line all decode exactly.
- Corrupt input (uppercase, stray characters, a letter with no count)
  falls back to a small forgiving decoder instead of crashing, even
  though the brief promises valid input.

## Run

```sh
python3 main.py            # grader mode: /input/<id>.in -> /output/<id>.out
echo x10y1z3 | python3 main.py
```

Standard library only, no network, deterministic output.
