# `u8_from_bool`: results

`ifnz` treats any non-zero byte string as true, including the text `false` that
comparisons return. In a 200,000 row test, `ifnz` on a comparison kept all rows
without `u8_from_bool` and the correct half with it.

The miner that uses it is the `ifnz-op` branch of Pattern-miner-mm2.

## Setup

- Intel(R) Core(TM) i3-10110U CPU @ 2.10GHz, 4 threads, 7.6 GiB RAM, Linux
- MORK `5464713`, PathMap `233fbba`, with the MM2-Helper and mm2-stdlib wiring
- Larger data: copies of the test facts with renamed individuals (categories shared)
- Old and new runs alternated; times are medians of wall-clock time

## `ifnz-op` against its base

| Run | Before | `ifnz-op` | Peak before | Peak `ifnz-op` |
|---|---|---|---|---|
| Full frequent miner, 1x data, min support 2 | 5.57 s (5.55-5.75) | 4.89 s (4.60-5.36) | 71 MB | 89 MB |
| Full frequent miner, 5x data, min support 10 | 5.24 s (5.04-5.32) | 4.95 s (4.91-5.54) | 9 MB | 12 MB |
| Full frequent miner, 10x data, min support 20 | 32.83 s (32.72-33.03) | 32.32 s (31.58-33.44) | 10 MB | 14 MB |
| Conjunction expansion, 5x data, min support 2 | 4.14 s (3.93-4.29) | 3.92 s (3.90-3.96) | 8 MB | 8 MB |

On 1x data `ifnz-op` was about 12% faster. On the other cases the gain was
about 6% or less and the ranges mostly overlap, so treat those as equal. It was
not slower in any case. It used more peak memory in the full miner because of the
MORK leak (`ifnz` without `else` leaks in the MORK evaluator). Results were identical in every case.
