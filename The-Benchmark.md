The Benchmark Project: https://github.com/open-spaced-repetition/fsrs-benchmark

# Introduction

Spaced repetition algorithms are computer programs designed to help people schedule reviews of flashcards. A good spaced repetition algorithm helps you remember things more efficiently. Instead of cramming all at once, it spreads out your study sessions over time. To make this efficient, these algorithms try to understand how your memory works. They aim to predict when you're likely to forget something, so they can schedule a review just in time.

This benchmark is a tool to test how well different algorithms do at predicting your memory. It compares several algorithms to see which ones give the most accurate predictions.

# Dataset

The dataset for the FSRS benchmark comes from 20 thousand people who use Anki, a flashcard app. In total, this dataset contains information about ~1.5 billion reviews of flashcards. If you would like to obtain the full dataset, please contact [Damien Elmes](https://github.com/dae), the main Anki developer.

# Evaluation

## Data Split

In the FSRS benchmark, we use a tool called `TimeSeriesSplit`. This is part of the [sklearn](https://scikit-learn.org/) library used for machine learning. The tool helps us split the data by time: older reviews are used for training and newer reviews for testing. That way, we don't accidentally cheat by giving the algorithm future information it shouldn't have. In practice, we use past study sessions to predict future ones. This makes `TimeSeriesSplit` a good fit for our benchmark.

Note: TimeSeriesSplit will remove the first split from evaluation. This is because the first split is used for training, and we don't want to evaluate the algorithm on the same data it was trained on.

## Metrics

We use two metrics in the FSRS benchmark to evaluate how well these algorithms work: log loss and a custom RMSE that we call RMSE (bins).

- Log Loss (also known as Binary Cross Entropy): Utilized primarily for its applicability in binary classification problems, log loss serves as a measure of the discrepancies between predicted probabilities of recall and review outcomes (1 or 0). It quantifies how well the algorithm approximates the true recall probabilities, making it an important metric for model evaluation in spaced repetition systems.
- Weighted Root Mean Square Error in Bins (RMSE (bins)): This is a metric engineered for the FSRS benchmark. In this approach, predictions and review outcomes are grouped into bins according to the predicted probabilities of recall. Within each bin, the squared difference between the average predicted probability of recall and the average recall rate is calculated. These values are then weighted according to the sample size in each bin, and then the final weighted root mean square error is calculated. This metric provides a nuanced understanding of model performance across different probability ranges.

Smaller is better. If you are unsure what metric to look at, look at RMSE (bins). That value can be interpreted as "the average difference between the predicted probability of recalling a card and the measured probability". For example, if RMSE (bins)=0.05, it means that that algorithm is, on average, wrong by 5% when predicting the probability of recall.

## Models

- FSRS v3: the first version of the FSRS algorithm that people actually used.
- FSRS v4: the upgraded version of FSRS, made better with help from the community.
- FSRS-4.5: the minorly improved version based on FSRS v4. The shape of the forgetting curve has been changed. This benchmark also includes FSRS-4.5 with default parameters (which have been obtained by running FSRS-4.5 on all 20 thousand collections) and FSRS-4.5 where only the first 4 parameters (values of initial stability after the first review) are optimized and the rest are set to default.
- FSRS rs: the Rust port of FSRS v4, it's simplified due to the limitations of the Rust-based deep learning framework. See also: https://github.com/open-spaced-repetition/fsrs-rs
- LSTM: a type of neural network that's often used for making predictions based on a sequence of data. It's a classic in the field of machine learning for time-related tasks. Our implementation includes 489 parameters.
- HLR: the model proposed by Duolingo. Its full name is Half-Life Regression, for more details, you can read the paper [here](https://github.com/duolingo/halflife-regression).
- SM-2: one of the early algorithms used by SuperMemo, the first spaced repetition software. It was developed more than 30 years ago, and it's still popular today. [Anki's default algorithm is based on SM-2](https://faqs.ankiweb.net/what-spaced-repetition-algorithm.html), [Mnemosyne](https://mnemosyne-proj.org/principles.php) also uses it.

For more details about the FSRS algorithm, read this wiki page: [The Algorithm](https://github.com/open-spaced-repetition/fsrs4anki/wiki/The-Algorithm).

# Result

Total number of users: 19,990.

Total number of reviews for evaluation: 707,964,360.

The following tables represent the weighted means and the 99% confidence intervals. The best result is highlighted in **bold**. The metrics are weighted by the logarithm of the number of reviews in each collection.

| Algorithm | Log Loss | RMSE (bins) | Parameters |
| --- | --- | --- | --- |
| **FSRS-4.5** | **0.349±0.0031** | **0.073±0.0008** | 17 |
| FSRS-rs | 0.349±0.0030 | 0.074±0.0009 | 17 |
| FSRS v4 | 0.358±0.0032 | 0.080±0.0009 | 17 |
| DASH | 0.355±0.0030 | 0.082±0.0009 | 9 |
| DASH[MCM] | 0.355±0.0031 | 0.084±0.0009 | 9 |
| DASH[ACT-R] | 0.358±0.0032 | 0.087±0.0010 | 5 |
| FSRS-4.5 (only pretrain) | 0.360±0.0031 | 0.088±0.0009 | 4 |
| FSRS v3 | 0.413±0.0043 | 0.103±0.0013 | 13 |
| NN-17 | 0.375±0.0034 | 0.105±0.0012 | 39 |
| FSRS-4.5 (default parameters) | 0.375±0.0032 | 0.105±0.0011 | 0 |
| GRU | 0.431±0.0049 | 0.107±0.0012 | 36 |
| ACT-R | 0.389±0.0036 | 0.112±0.0012 | 5 |
| HLR | 0.448±0.0049 | 0.125±0.0013 | 3 |
| Transformer | 0.55±0.006 | 0.191±0.0018 | 127 |
| SM-2 | 0.68±0.011 | 0.195±0.0021 | 0 |

# Comparisons with SuperMemo 15/16/17

Please go to:
- [fsrs-vs-sm15](https://github.com/open-spaced-repetition/fsrs-vs-sm15)
- [fsrs-vs-sm17](https://github.com/open-spaced-repetition/fsrs-vs-sm17)