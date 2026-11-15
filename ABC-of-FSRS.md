FSRS (Free Spaced Repetition Scheduler) is a modern [spaced repetition](https://en.wikipedia.org/wiki/Spaced_repetition) algorithm developed by Jarrett Ye, a researcher at [MaiMemo Inc.](https://www.maimemo.com/). It aims to learn your memory patterns and schedule reviews more efficiently than the popular but outdated SM-2 algorithm.

The goal of a spaced repetition algorithm is to calculate the optimal intervals between reviews. But what makes an interval “optimal”? In FSRS, an interval is considered optimal if it corresponds to a specific probability of recalling a card. For example, if you want to be 90% sure that you will successfully recall a card the next time you see it, the optimal interval is the one at which the probability of recall is 90%.

FSRS is based on the [DHP model](https://www.maimemo.com/paper/), which in turn is based on the “Three-Component Model of Memory.” The model asserts that three variables are sufficient to describe the state of a unitary memory in the human brain. These variables are:

* Retrievability (R): The probability that a person can successfully recall a particular piece of information at a given moment. It depends on the time elapsed since the last review and the memory stability (S).

* Stability (S): In FSRS-6 and earlier versions, S is the time, in days, required for R to decrease from 100% to 90%. For example, S = 365 means that, under those versions, a year will pass before the probability of recalling a particular card drops to 90%. FSRS-7 uses two stability values, S_long and S_short. Neither value directly means the time for R to drop to 90%; that time (S90) can be calculated separately from the combined forgetting curve.

* Difficulty (D): The inherent complexity of a particular piece of information. It represents how difficult it is to increase memory stability after a review. In FSRS, it affects how quickly stability—and hence intervals—grows after each review.

In FSRS, these three values are collectively called the “memory state.” The value of R changes over time, while D and S change only after a card has been reviewed. Older versions of FSRS take into account only the first review of the day; FSRS-6 and FSRS-7 use all reviews. Each card has its own DSR values—in other words, its own memory state. In FSRS-7, stability is split into two variables: long-term S and short-term S.

To estimate the DSR values, FSRS analyzes the user’s review history and uses machine learning to calculate parameters that best fit it. The latest version, FSRS-7, uses 34 parameters in its formulas for D, S, and R. Eleven of these parameters control the shape of the forgetting curve. If you are interested in the details, you can read the following wiki pages: [The Algorithm](https://github.com/open-spaced-repetition/awesome-fsrs/wiki/The-Algorithm) and [The mechanism of optimization](https://github.com/open-spaced-repetition/awesome-fsrs/wiki/The-mechanism-of-optimization). If a user has not optimized parameters for their own review history, the default parameters are used. These defaults were found by running the FSRS optimizer on several hundred million reviews from about 10,000 users. Even with the default parameters, FSRS is better than the SM-2 algorithm.

Users should not tweak the parameters manually. To adjust scheduling, all you need to do is choose an appropriate desired-retention value. Values between 70% and 97% are considered reasonable. FSRS lets users target a specific retention value, allowing them to balance how much they remember against how many reviews they need to do. Higher retention leads to more reviews per day.

Besides allowing users to control their desired retention, FSRS has other advantages over the SM-2 algorithm. With FSRS, users have to do 20–30% fewer reviews than with the SM-2 algorithm to achieve the same retention level (2026-02-12 update: this figure is based on very old simulation results, take it with a grain of salt). FSRS is also much better at scheduling cards that have been reviewed late—for example, after the user took a break from spaced repetition for a few weeks or months.

To see how FSRS performs compared with other algorithms, read [Benchmark](https://github.com/open-spaced-repetition/fsrs-benchmark) and [FSRS vs SM-17](https://github.com/open-spaced-repetition/fsrs-vs-sm17). SM-17 is one of the most recent SuperMemo algorithms.

To learn more about spaced repetition algorithms, see [Spaced Repetition Algorithm: A Three‐Day Journey from Novice to Expert](https://github.com/open-spaced-repetition/awesome-fsrs/wiki/Spaced-Repetition-Algorithm:-A-Three%E2%80%90Day-Journey-from-Novice-to-Expert).

If you find this introduction helpful, I’d be grateful if you gave it a star:

[![Star on GitHub](https://img.shields.io/github/stars/open-spaced-repetition/awesome-fsrs.svg?style=social)](https://github.com/open-spaced-repetition/awesome-fsrs)