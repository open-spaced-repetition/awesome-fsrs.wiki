The experiment notebook: https://github.com/open-spaced-repetition/fsrs4anki/blob/benchmark/benchmark.ipynb

# Setting

**Dataset**: My own collection with 56909 reviews.

**Baselines**: [SM-2](https://supermemo.guru/wiki/SuperMemo_1.0_for_DOS_(1987)#Algorithm_SM-2), [Memrise](https://memrise-users.fandom.com/wiki/Memrise_Spaced_Repetition_Intervals), LSTM and FSRS series.

**Metrics**: [Log Loss](https://pytorch.org/docs/stable/generated/torch.nn.BCELoss.html), [R-squared](https://en.wikipedia.org/wiki/Coefficient_of_determination), [Root-mean-square error (RMSE)](https://en.wikipedia.org/wiki/Root-mean-square_deviation) and [Mean absolute error (MAE)](https://en.wikipedia.org/wiki/Mean_absolute_error).

# Metrics

| Model | Log Loss | R-squared | RMSE | MAE |
| ----- | -------- | ----- | ---- | ---- |
| FSRSv4 | **0.3125** | **0.9700** | **0.0134** | 0.0056 |
| FSRSv3 | 0.3176 | 0.9370 | 0.0180 | **0.0053** |
| LSTM | 0.3284 | 0.7076 | 0.0334 | 0.0186 |
| SM-2 | 0.4163 | -9.8058 | 0.1669 | 0.0918 |
| MEMRISE | 0.4462 | -28.8330 | 0.1016 | 0.0766 |

> bold font for the best


