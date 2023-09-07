The experiment notebook: https://github.com/open-spaced-repetition/fsrs4anki/blob/benchmark/benchmark.ipynb

# Dataset

59 collections submitted by users, 2936244 reviews in total.

# Baselines

[SM-2](https://super-memory.com/english/ol/sm2.htm), [Memrise](https://memrise.zendesk.com/hc/en-us/articles/360015889057-How-does-the-spaced-repetition-system-work-), [LSTM](https://en.wikipedia.org/wiki/Long_short-term_memory) and [FSRS](https://github.com/open-spaced-repetition/fsrs4anki/wiki/The-Algorithm).

> If you are interested in SM-15/SM-17, please see these comparisons: [fsrs-vs-sm15](https://github.com/open-spaced-repetition/fsrs-vs-sm15) and [fsrs-vs-sm17](https://github.com/open-spaced-repetition/fsrs-vs-sm17)

# Metrics

Log Loss, R-squared, Root-mean-square error (RMSE) and Mean absolute error (MAE).

# Results

| Model   | Log loss | R-squared | RMSE     | MAE      |
| ------- | -------- | --------- | -------- | -------- |
| FSRS v4.5.1 | **0.37** | **0.73**  | **4.0%** | **2.3%** |
| LSTM    | 0.40     | -0.58     | 6.3%     | 4.3%     |
| FSRS v3.26.2 | 0.41     | -1.76     | 7.0%     | 4.7%     |
| SM-2    | 0.55     | -29.55    | 18.5%    | 12.6%    |
| Memrise | 0.69     | -51.50    | 18.0%    | 14.6%    |

- Note that negative values of R-squared are not the result of a bug. R-squared can be negative in some cases.
- The best results are highlighted in bold.
- There were originally 66 collections. Two of them were so big they crashed Google Collab due to a lack of RAM, five were deemed outliers and therefore excluded.
- The metrics are weighted by the logarithm of the number of reviews in each collection.

Raw data: [raw_data.xlsx](https://github.com/open-spaced-repetition/fsrs4anki/files/12299646/raw_data.xlsx)

# Acknowledgements

Thanks to [@Expertium](https://github.com/Expertium), who conducted the benchmark experiment.

# Update

The new benchmark works in progress: https://github.com/open-spaced-repetition/fsrs-benchmark