**Problem Statement:** Predict whether or not an NFL wide receiver will succeed in the early stages of their career based on their NFL combine metrics. 

This problem is useful because it allows aspiring wide receivers to see how much game success correlates to numerical metrics and helps people understand the relative importance between different NFL combine metrics. Furthermore, this allows analysts to better understand which metrics to look at from the NFL combine when making predictions for NFL wide receiver prospects. 

I will get the data from NFL combines from the past few decades. I will exclude data from the last 3 years because these 3 years will be used to dictate whether or not this athlete had success or not. 

Success will be a binary prediction based on this criteria: Did the athlete play in 25 or more games in their first 3 seasons?

This criteria was chosen because it shows the athlete is still contributing meaningful on a relatively consistent basis to an NFL team through 3 seasons. Using a statistic like yards fails to consider other forms of value receivers can provide to their team (blocking, running good routes, quarterback ability, etc.). 

I will implement a random forest model to make the predictions. 