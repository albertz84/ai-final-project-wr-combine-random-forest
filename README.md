# Predicting NFL Wide Receiver Success Using NFL Combine Metrics

## Overview

This project uses machine learning to test whether NFL Combine results can predict the early-career success of wide receivers. I built a random forest classifier using combine metrics such as shuttle, 3-cone drill, broad jump, vertical jump, weight, height, 40-yard dash, and bench press.

The goal of this project was not just to maximize prediction accuracy, but also to understand which combine events appear most important when predicting whether a wide receiver becomes successful in the NFL.

## Project Question

Can NFL Combine measurements reliably predict whether a wide receiver will have early-career success in the NFL?

## Definition of Success

For this project, a wide receiver was considered successful if he played **35 or more regular season games in his first three NFL seasons**.

This threshold was chosen because games played gives a simple, objective way to measure whether a player was valuable enough for an NFL team to consistently keep him involved. However, this definition is not perfect. Games played can be affected by injuries, special teams usage, team situation, depth chart, and other factors that do not fully represent player quality.

In the final cleaned dataset, there were:

- **353 total wide receivers**
- **79 successful players**
- **274 unsuccessful players**

This made the dataset imbalanced, since only about 22% of the players were labeled as successful.

## Dataset

The combine data came from a Kaggle dataset of NFL Combine results. I filtered the dataset to include only wide receivers who completed all of the combine events used in the model.

I considered including players with missing combine events, but decided against it because missing values could make the model harder to interpret. For example, the model might learn patterns based on whether a player participated in an event rather than the actual athletic result. Since one of my main goals was to compare the importance of different combine events, I chose to use a smaller but cleaner dataset.

I also cleaned the dataset in Python. For example, player heights were originally stored as strings like `"6-01"`, so I converted them into total inches, such as `73`.

## Features Used

The model used combine-related features including:

- Shuttle
- 3-cone drill
- Broad jump
- Vertical jump
- Weight
- Height
- 40-yard dash
- Bench press

## Model

I used a **Random Forest Classifier** because it can model nonlinear relationships and also provides feature importance values, which helped me analyze which combine drills mattered most.

The main hyperparameters were:

```python
n_estimators = 300
min_samples_split = 10
min_samples_leaf = 5
class_weight = "balanced"
