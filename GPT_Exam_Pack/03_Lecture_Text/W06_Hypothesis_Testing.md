# Week 6 — Hypothesis Testing (PPTX text)


---

来源提取文件：`1.6_pptx.txt`


--- Slide 1 ---
ADS2 – LectureHypothesis Testing
Mikael Bjorklund mikael.bjorklund@ed.ac.uk

Based on Dr Duncan MacGregor’s slides
Semester 1, Week 6 
2026-27

--- Slide 2 ---
Why do we need statistical tests?
https://www.ted.com/talks/hans_rosling_shows_the_best_stats_you_ve_ever_seen

--- Slide 3 ---
Why do we need statistical tests?

--- Slide 4 ---
Why do we need statistical tests?
Example:

--- Slide 5 ---
What is wrong, and how do we fix it?
1. Intuition* is useful but is vulnerable to bias and outdated information

2. small samples may differ by chance, so a difference between two means
could be noise (remember previous week’s lecture)

Solution: A more objective, scientific approach!


Form your question and prediction before gathering data
*In this case: Our intuition about the level of child mortality maybe misleading
“Hypothesis”
“testing”
+

--- Slide 6 ---
What is wrong, and how do we fix it?
1. Intuition* is useful but is vulnerable to bias and outdated information

2. small samples may differ by chance, so a difference between two means
could be noise (remember previous week’s lecture)

Solution: A more objective, scientific approach!


Form your question and prediction before gathering data
*In this case: Our intuition about the level of child mortality maybe misleading
“Hypothesis”
“testing”
+
question

what can I measure or count to address question?

what is big or small? form some comparison

formalise your comparison, your prediction

--- Slide 7 ---
The hypothesis testing procedure
Formulate the Null Hypothesis, Alternative Hypothesis.

Design your experiment, choose a significance level and collect data.

Summarise and describe your data, visualise.

Think about what you would expect if Null Hypothesis (H0) was true.

Could your data be explained by the Null Hypothesis? 

Determine the probability of your data given H0.

Interpret your p value and make a decision.

Be aware that hypothesis tests are not perfect.

--- Slide 8 ---
Null and Alternative Hypotheses
Null hypothesis: nothing is happening

In our example: Swedish students are able to distinguish child mortality between countries where it differs with a ratio 2:1 same as chimpanzees

--- Slide 9 ---
Null and Alternative Hypotheses
Null hypothesis: nothing is happening

In our example: Swedish students are able to distinguish child mortality between countries where it differs with a ratio 2:1 same as chimpanzees



Alternative hypothesis: something is happening

In our example: Swedish students are able to distinguish child mortality between countries where it differs with a ratio 2:1 worse than chimpanzees

--- Slide 10 ---
Null and Alternative Hypotheses
Null hypothesis: nothing is happening

In our example: Swedish students are able to distinguish child mortality between countries where it differs with a ratio 2:1 same as chimpanzees



Alternative hypothesis: something is happening

In our example: Swedish students are able to distinguish child mortality between countries where it differs with a ratio 2:1 worse than chimpanzees



T-test p < 0.05 => decision: reject null hypothesis
T-test p ≥ 0.05 => decision: fail to reject null hypothesis

--- Slide 11 ---
Statistical models: what are they?
Extract patterns from available data (training data)

Can be used to predict new data (testing data)

--- Slide 12 ---
Statistical models: what are they?
Extract patterns from available data (training data)

Can be used to predict new data (testing data)

Are models all wrong…
    …but some are useful! (George Box)

--- Slide 13 ---
Statistical models: what are they?
Extract patterns from available data (training data)

Can be used to predict new data (testing data)

Are models all wrong…
    …but some are useful! (George Box)

What are their main elements?

The generating process, e.g. y = f(x)

Parameters that control it, e.g.

--- Slide 14 ---
Null and Alternative Hypotheses - formally speaking
Null hypothesis:
no difference between two parameters or a parameter and a constant

Alternative hypothesis:
difference between two parameters or a parameter and a constant



Subtypes of tests

Two-tailed: can be less or more (default)

One-tailed: (need to be justified):

One should be bigger than the other (right tailed)

One should be smaller than the other (left tailed)
-You use your test to decide either to “reject or not to reject H0” 
-You never “accept H0” or “confirm H0”

--- Slide 15 ---
Other examples – null
Null Hypothesis (H0): “Nothing is happening”

The effect of the medication is the same as that of a placebo.

Lack of sleep does not affect cognitive function.

Wildtype mice and FMRP knockout mice show the same level of synaptic activity.

Rates of TB infection have not changed between 1920 and 2010.

--- Slide 16 ---
Other examples – alternative
Null Hypothesis (H0): “Nothing is happening”

The effect of the medication is the same as that of a placebo.

Lack of sleep does not affect cognitive function.

Wildtype mice and FMRP knockout mice show the same level of synaptic activity.

Rates of TB infection have not changed between 1920 and 2010.


Alternative hypothesis (HA): “Something is happening”

The medication has a different effect than a placebo.

Lack of sleep affects cognitive function.

Wildtype mice and FMRP knockout mice show different levels of synaptic activity.

Rates of TB infection changed between 1920 and 2010.

--- Slide 17 ---
Statistical tests: the procedure
Use data obtained from sample(s) to make a decision whether or not to reject the null hypothesis



Swedish students sample (number of correct answers):
2     1     2     2     1     2     1     2     2     1     2     2     1     2     3     2     2     2     2     2

Swedish professors sample:
2     3     2     3     2     3     2     2     2     2     3     2     3     2     3     2     3     2     2     3	

Chimpanzees?
Presumably
50-50!...

--- Slide 18 ---
Example: t-tests
Swedish students sample:
1     2     2     1     2     1     2     2     1     2     2     1     2     3     2     2     2     2     2
mean = 1.8

Swedish professors sample:
3     2     3     2     3     2     2     2     2     3     2     3     2     3     2     3     2     2     3
mean = 2.4	

Chimpanzees?  Presumably 50% chance, mean = 2.5 correct out of 5 questions

Students vs. Professors: p = 7 * 10-4

Students vs. Chimpanzees: p = 9 * 10-6

Professors vs. Chimpanzees: p = 0.38

--- Slide 19 ---
What is a P value?
Probability of observing a value as or more extreme as the one you observed if the null hypothesis were true.


What do we do with it?

Level of significance – convention (no maths or magic!)

p < 0.05: reject the null hypothesis

p > 0.05: cannot reject the null hypothesis (not the same as confirming it!)

--- Slide 20 ---
Quiz: What does p = 0.03 mean? 
	(a) 3% chance H0 is true
	(b) 3% chance of data this extreme if H0 is true

--- Slide 21 ---
Interpreting the p value
With p=0.05 and if H0 is true, you expect such finding 5 times if you
perform test 100 times

Your finding doesn’t suddenly become “true” with p<0.05

P value does NOT tell you how big the effect is

P value does NOT tell about the importance of the findings

--- Slide 22 ---
Different outcomes
 | Something is happening | Nothing is happening
We found something | True positive
(correct) | False positive
(Type 1 error)
We found nothing | False negative
(Type 2 error) | True negative
(correct)
Error here means incorrect conclusion about the null hypothesis.

--- Slide 23 ---
Quiz: A test for cancer identifies a healthy patient which error?	
 Type 1
 Type 2

--- Slide 24 ---
Type 1 and 2 errors
https://i1.wp.com/statisticsbyjim.com/wp-content/uploads/2018/07/TypesErrorHypothesisTests.png?fit=600%2C400
Where should the critical value be?
If you reduce the chance for a false positive, you increase the the chance for a false negative.

It could be better to fail to detect an effect when it exists than conclude an effect exists when it doesn’t. Think about convicting an innocent person (type I error; H0 person is innocent) vs freeing a guilty person (type II error). However, type I error is easier to publish …

--- Slide 25 ---
Critical values and critical regions
Significance level need not always be 0.05!
https://image.slidesharecdn.com/statisticshypothesistesting-130115004420-phpapp02/95/statistics-hypothesis-testing-14-638.jpg?cb=1358210733
Professors vs chimps (p = 0.38): “fail to reject doesn’t mean no difference”
We observed means of 2.4 vs 2.5.

--- Slide 26 ---
Hypothesis Testing Steps
Formulate a hypothesis
Choose a significance level
Calculate the critical value
Calculate the test statistic
Calculate p value

Make a decision
Either reject or not reject the null hypothesis
based on your evidence (data gathered)

Your statistical analysis does not magically make
something “true” or “untrue”
