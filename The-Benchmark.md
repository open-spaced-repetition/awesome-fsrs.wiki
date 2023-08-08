The experiment notebook: https://github.com/open-spaced-repetition/fsrs4anki/blob/benchmark/benchmark.ipynb

# Dataset

59 collections submitted by users, 2936244 reviews in total.

# Baselines

[SM-2](https://super-memory.com/english/ol/sm2.htm), [Memrise](https://memrise-users.fandom.com/wiki/Memrise_Spaced_Repetition_Intervals), [LSTM](https://en.wikipedia.org/wiki/Long_short-term_memory) and [FSRS](https://github.com/open-spaced-repetition/fsrs4anki/wiki/The-Algorithm).

# Metrics

Log Loss, R-squared, Root-mean-square error (RMSE) and Mean absolute error (MAE).

# Results

| Model   | Log loss | R-squared | RMSE     | MAE      |
| ------- | -------- | --------- | -------- | -------- |
| FSRS v4 | **0.34** | **0.80**  | **3.1%** | **1.7%** |
| LSTM    | 0.35     | 0.67      | 3.7%     | 2.1%     |
| FSRS v3 | 0.36     | -0.20     | 5.0%     | 2.9%     |
| SM-2    | 0.50     | -31.22    | 18.2%    | 11.4%    |
| Memrise | 0.61     | -72.69    | 16.8%    | 13.2%    |

- Note that negative values of R-squared are not the result of a bug. R-squared can be negative in some cases.
- The best results are highlighted in bold.

Raw data: [Benchmark.xlsx](https://github.com/open-spaced-repetition/fsrs4anki/files/12293490/Benchmark.xlsx)