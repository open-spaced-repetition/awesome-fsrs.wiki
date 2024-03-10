# Introduction

Root Mean Square Error in Bins (RMSE (bins)) is a metric designed to evaluate how well FSRS and other spaced repetition algorithms can predict the probability of recall (R).

In our recent algorithm comparison experiment, we found that the RMSE (bins) metric can be "cheated" in certain cases. To prevent cheating algorithms from obtaining artificially low scores, we modified the binning method.

## Old definition

​1​​\) ​Group all predicted values of R into bins. For example, between 1.0 and 0.95, between 0.95 and 0.90, etc.

In the following example, let's group together all predictions between 0.8 and 0.9:

Bin 1 (predictions): [0.81, 0.85, 0.87, 0.87, 0.89]

2\) For each bin, record the real outcome of a review, either 1 or 0. Again = 0. Hard/Good/Easy = 1.

Bin 1 (real): [0, 1, 1, 1, 1, 1, 1]

3\) Calculate the average of all predictions within a bin.

Bin 1 average (predictions) = mean([0.81, 0.85, 0.87, 0.87, 0.89]) = 0.86

4\) Calculate the average of all real outcomes.

Bin 1 average (real) = mean([0, 1, 1, 1, 1, 1, 1]) = 0.86

5\) Calculate the squared difference between the average of predictions and the average of real review outcomes.

6\) Repeat steps 1-5 for each bin. The choice of the number of bins is arbitrary. The number of reviews in each bin will be used for weighting.

7\) Calculate the final value using the following formula: 

$$RMSE=\sqrt\frac{\sum\limits_{i=1}^{n} w\_{i} \cdot (\overline{R}\_{i}^{predicted}-\overline{R}\_{i}^{measured})^2}{\sum\limits_{i=1}^{n} w\_{i}}$$

where $\overline{R}^{predicted}$ is the average of predicted probabilities of recall within a given bin, $\overline{R}^{measured}$ is the average of real review outcomes within a given bin, $w$ is the number of reviews within a given bin, and $n$ is the number of bins.


## How it could be cheated

If an algorithm always outputs a constant that is precisely equal to the average retention in this dataset, it will achieve RMSE = 0%. This is the most extreme example. However, even an algorithm that doesn't cheat so blatantly can still cheat subtly by decreasing the variance of its predictions.

The first image is a calibration graph of an algorithm that doesn't cheat. The second image is a calibration graph of a cheating algorithm.

![image](https://github.com/open-spaced-repetition/fsrs4anki/assets/83031600/948f32d0-a1f9-4b4e-b0be-0964105bb284)

![image](https://github.com/open-spaced-repetition/fsrs4anki/assets/83031600/7ac2e981-49bc-4915-8d56-6d0c9169c3c0)


## New definition

The main difference is the binning method. Instead of grouping the predictions and review outcomes by the predicted probability, the new method groups them based on three features: the interval length, the number of reviews, and the number of lapses. The values of these three features are rounded using rounding formulas specifically designed for this metric; said formulas are mostly arbitrary and can be adjusted. Then, reviews are grouped into bins based on the rounded values. For example, reviews with interval length = 100, n(reviews) = 7, n(lapses) = 0 and reviews with interval length = 101, n(reviews) = 7, n(lapses) = 0 would both fall into the same bin. Previously, the value of the predicted R could affect which bin it would fall into, meaning that binning depended on the distribution of predicted R. Now binning does not depend on the distribution of predicted probabilities anymore.

Below is pseudocode for rounding functions:

`delta_t = round(2.48 * power(2.57, floor(log(x)/log(2.57))), 2)`

`n_reviews = round(1.52 * power(1.58, floor(log(x)/log(1.58))), 0)`

`n_lapses = round(1.4 * power(1.48, floor(log(x)/log(1.48))), 0) if x != 0 else 0`
