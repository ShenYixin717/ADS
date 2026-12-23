# Week 14 — Power Analysis in R


---

来源提取文件：`ADS2_Lec_1.14_Power_analysis_in_R.txt`

Power analysis in R

   Applied Data Sciences 2, week 14
               Dmytro Shytikov

                           2026-12-14

                                dmytroshytikov@intl.zju.edu.cn
Learning objectives

At the end of this lecture you should be able to:
 Explain why type 2 statistical error should be avoided as well as type 1 statistical error.
 Describe the principles behind power analysis.
 Define statistical power and related concepts (e.g., effect size).
 Perform power analysis using R.
 Define the concept of pseudo-replication

2026-12-14  dmytroshytikov@intl.zju.edu.cn                                                     2
STATISTICAL TESTS AND
TYPE I ERROR

2026-12-14  dmytroshytikov@intl.zju.edu.cn  3
Statistical test workflow

In a classical statistical test you...
1. Determine your test hypotheses.
2. Preprocess and summarize your data, choose a suitable test.
3. Check assumptions for the test.
4. Calculate a "test statistic";
5. Compare this test statistic with a "null distribution";
6. Calculate p-value;
7. Make inference.

2026-12-14  dmytroshytikov@intl.zju.edu.cn                      4
Losing weight

data = read.csv(...)

head(data, 2)

   patient Conditions bmi

1           1 placebo 34.90

2           2 placebo 29.73

tail(data, 2)

     patient Conditions bmi

119         119  drug 25.67

120         120  drug 32.20

 How would we analyze these data?
       unpaired t-test

 What are our hypotheses?

       H0: difference between the groups = 0
       HA: difference between the groups  0

2026-12-14                                     dmytroshytikov@intl.zju.edu.cn  5
Running a test

test_result <- t.test(bmi ~ Conditions,
                                        data_ori,
                                        var.eq = TRUE)

test_result

Two Sample t-test

data: bmi by Conditions

t = 1.8562, df = 118, p-value = 0.06591

alternative hypothesis: ....

95 percent confidence interval:

-0.06336365 1.96003032

sample estimates:

mean in group placebo    mean in group
drug

            29.34033

28.39200

2026-12-14                       dmytroshytikov@intl.zju.edu.cn  6
Test results as an R variable

> str(test_result)                      test_result$statistic
List of 10                                          t

 $ statistic : Named num 1.86           1.856246
   ..- attr(*, "names")= chr "t"        test_result$parameter

 $ parameter : Named num 118             df
   ..- attr(*, "names")= chr "df"       118
                                        test_result$p.value
 $ p.value : num 0.0659                 [1] 0.06591309
 $ conf.int : num [1:2] -0.0634 1.96    test_result$stderr
                                        [1] 0.5108878
   ..- attr(*, "conf.level")= num 0.95
   [list output truncated]
 - attr(*, "class")= chr "htest"
   ...

2026-12-14  dmytroshytikov@intl.zju.edu.cn                     7
Calculating the p-value

              =   Parameter  =  1 - 2
                 Parameter      1-2

We need to determine the area under that part of
the curve that is higher or equal to our observed t-
value.

 Our observed t-value is 1.856. How many values are
   higher or equal than it?

2026-12-14                             dmytroshytikov@intl.zju.edu.cn  8
Calculating the p-value

We need to determine the area under that part of
the curve that is higher or equal to our observed t-
value.

Our observed t-value is 1.856. What is the
corresponding p-value?

Area under the curve can be found by using the
cumulative probability density function.

   pt(q = test_result$statistic,
        df = test_result$parameter,
        lower.tail = FALSE)

                   t

   0.03295655

 But does it agree with our hypotheses?
       We need to take into account values on the
         other side of the distribution.

2026-12-14  dmytroshytikov@intl.zju.edu.cn            9
Calculating the p-value

We need to determine the area under that part of
the curve that is higher or equal to our observed t-
value.
 Our observed t-value is 1.856. What is the

   corresponding p-value?
 0.033 of area under the curve.
 Our hypothesis is 2-sided  the actual p-value is

   0.0659.
 When would we reject H0 at  = 0.05 (0.025 on each

   side)?

2026-12-14  dmytroshytikov@intl.zju.edu.cn            10
Calculating the p-value

We need to determine the area under that part of
the curve that is higher or equal to our observed t-
value.
 Our observed t-value is 1.856. What is the

   corresponding p-value?
 0.033 of area under the curve.
 Our hypothesis is 2-sided  the actual p-value is

   0.0659.
 When would we reject H0 at  = 0.05 (0.025 on each

   side)?
 At the t-value of 1.9803.

2026-12-14  dmytroshytikov@intl.zju.edu.cn            11
Could there be an error?

2026-12-14  dmytroshytikov@intl.zju.edu.cn  12
Tests and reality

H0 was correct      Keep H0         Reject H0
H0 was wrong    True negative    False positive
                                 Type I error ()
                Correct result
                  (specificity)   True positive
                                 Correct result
                False negative    (sensitivity or

                 Type II error        power)
                       ()

Power = 1 -   ability to detect the difference given it
really exists

2026-12-14                       dmytroshytikov@intl.zju.edu.cn  13
STATISTICAL TESTS AND
TYPE II ERROR

2026-12-14  dmytroshytikov@intl.zju.edu.cn  14
Could we see the difference at all?

We will use the z-distribution for our case here.
(The actual power analysis uses a different
distribution. But if the sample size is large enough,
the t-distribution approaches the z-distribution.)

 We would reject H0 at  = 0.05 (0.025 on each side)
   at a z-value of 1.96. (qnorm(p = 0.975,
   lower.tail = T))

 But how would our distribution look under HA?
 We need to build the probability distribution (here, z-

   distribution) that corresponds to our hypothesis!

2026-12-14  dmytroshytikov@intl.zju.edu.cn                 15
Could we see the difference at all?

We will use the z-distribution for our case here.
(The actual power analysis uses a different
distribution.)
 We would reject H0 at  = 0.05 (0.025 on each side)

   at a z-value of 1.96.
 But how would our distribution look under HA?
 We need to build the probability distribution (here, z-

   distribution) that corresponds to our hypothesis!
 Essentially, it is a z-distribution that is centered

   around the test statistic we observed (as the best
   estimate we have)  1.856.

2026-12-14  dmytroshytikov@intl.zju.edu.cn                 16
Could we see the difference at all?

Probability of HA can be determined as follows:

 Build a probability distribution that is centered
   around our observed t-value (1.856)  it is the best
   estimate we have!

 Determine the AUC of the part of this distribution that
   is  1.96.

 And it will be the probability of accepting HA (or
   rejecting H0)!

 It will be 0.459
       the corresponding R code is pnrom(q =
         1.96, mean = 1.856, lower.tail =
         FALSE)

 Is this a good probability?

 But what probability is good?

2026-12-14  dmytroshytikov@intl.zju.edu.cn                 17
Could we see the difference at all?

Probability of HA can be determined as follows:
 Build a probability distribution that is centered

   around our observed t-value (1.856)  it is the best
   estimate we have!

 Determine the AUC of the part of this distribution that
   is  1.96.

 And it will be the probability of accepting HA (or
   rejecting H0)!

 It will be 0.459
       pnrom(q = 1.96, mean = 1.856,
         lower.tail = FALSE)

 Is this a good probability?
       The higher, the better.

 But what probability is good?
       0.8 is usually regarded as good enough.

2026-12-14  dmytroshytikov@intl.zju.edu.cn                 18
POWER AND TESTS

2026-12-14  dmytroshytikov@intl.zju.edu.cn  19
What affects power of the test?

1. Test thresholds;
Critical t-values for df = 4:

   qt(p=c(0.975,0.995,0.9975), df=4)
   [1] 2.776445 4.604095 5.597568

2026-12-14  dmytroshytikov@intl.zju.edu.cn  20
What affects power of the test?

1. Test threshold:
   # Critical t-values for df = 4:
   qt(p=c(0.975,0.995,0.9975), df=4)
   [1] 2.776445 4.604095 5.597568

2. Sample size;
   # T-distribution with different sample
   sizes
   qt(p = 0.975, df = c(4:6, 60))
   [1] 2.776445 2.570582 2.446912 2.000298

2026-12-14  dmytroshytikov@intl.zju.edu.cn  21
What affects power of the test?

1. Test threshold;
2. Sample size;
3. Effect size (non-centrality of the alternative t-

      distribution).

2026-12-14  dmytroshytikov@intl.zju.edu.cn            22
POWER ANALYSIS IN R

2026-12-14  dmytroshytikov@intl.zju.edu.cn  23
Losing weight

test_result

Two Sample t-test

data: bmi by Conditions

t = 1.8562, df = 118, p-value = 0.06591

alternative hypothesis: true difference in means between group placebo and group
drug is not equal to 0

95 percent confidence interval:

-0.06336365 1.96003032

sample estimates:

mean in group placebo mean in group drug

             29.34033            28.39200

2026-12-14                       dmytroshytikov@intl.zju.edu.cn                   24
Retrospective power analysis

our_sample <- ... # N for one group                Two-sample t test power
our_diff <-                               calculation
abs(diff(test_result$estimate))
our_sd <- ... # Pooled SD                                          n = 60
                                                            delta = 0.9483333
power.t.test(
   # observations per group                                      sd = 2.798248
   n = our_sample,                                  sig.level = 0.05
   # The observed difference
   delta = our_diff,                                        power = 0.4527043
   # SD of the difference                        alternative = two.sided
   sd = our_sd,
   # alpha                                NOTE: n is number in *each* group
   sig.level = 0.05,
   ###
   power = NULL, # the unknown parameter
   ###
   type = "two.sample",
   alternative = "two.sided"

)

2026-12-14  dmytroshytikov@intl.zju.edu.cn                                      25
Sample size estimation

power.t.test(                                      Two-sample t test power
   # observations per group               calculation
   ###
   n = NULL, # unknown                                             n = 137.6416
   ###                                                      delta = 0.9483333
   # The observed difference
   delta = our_diff,                                             sd = 2.798248
   # SD of the difference                           sig.level = 0.05
   sd = our_sd,
   # alpha                                                  power = 0.8
   sig.level = 0.05,                             alternative = two.sided
   power = NULL, # the unknown parameter
   type = "two.sample",                   NOTE: n is number in *each* group
   alternative = "two.sided"

)

2026-12-14  dmytroshytikov@intl.zju.edu.cn                                       26
Power vs sample size

group_size <- seq(60, 200, 10)
power_simul <- sapply(

   X = group_size,
   FUN = function(x) {

       power.t.test(
              n = x, delta = our_diff,
              sd = our_sd, sig.level = 0.05,
              power = NULL, type =

"two.sample",
              alternative = "two.sided"

          )$power
   }
)

plot(x = 2L:50L,
         y = power_simul,
         bty = "l",
         ...)

2026-12-14  dmytroshytikov@intl.zju.edu.cn    27
Common effect size measures

Effect size measures are indicators that quantify the magnitude of a difference or association, independent of
sample size. (Test statistics change depending on the sample size.)

 Plain difference and confidence interval: 1 - 2 (95% CI);

  Cohen's  d:    =  ; |1-2|

                     

  2  =           2  =  ; 
         2+(1+2-2)
                        

 Common Language Effect Size Statistic;

  point-biserial  =          =  2+2;
                        2+4

 Cohen's f (for ANOVA);

 and many, many more.

2026-12-14                                dmytroshytikov@intl.zju.edu.cn  28
Cohen's d as a commonly used effect
size indicator

Effect size measures are indicators that quantify the magnitude of a difference or association, independent of
sample size. (Test statistics change depending on the sample size.)

 Plain difference and confidence interval: 1 - 2 (95% CI);

  Cohen's  d:    =  ; |1-2|

                     

   0.2  small effect

   0.5  moderate effect

   0.8  large effect              |1 - 2|     -0.948
                                                2.798
                                =           =                =  -0.339

2026-12-14                         dmytroshytikov@intl.zju.edu.cn       29
Why making power analysis?

Pros:
 To estimate the sample size necessary for your experiment.
 To determine whether it is worth doing an experiment where sample size is forcedly limited. (To be done before

   collecting the data.)
 Important for grant applications.
 Post hoc power calculations can be used to determine the power of an experiment that has already been

   conducted. This has to be taken with extreme care as post hoc calculations can be misinterpreted easily. Some
   people argue you should never do post-hoc power analysis.

Cons:
 While increasing sample size generally increases power, this does not work indefinitely (e.g. increased cost with

   not much increase in power).
 Power analysis is based on certain assumptions, which may be wrong or inadequate.

2026-12-14  dmytroshytikov@intl.zju.edu.cn  30
PSEUDOREPLICATIONS

2026-12-14  dmytroshytikov@intl.zju.edu.cn  31
Testing a biomaterial in vitro

You want to check whether a certainly treated surface
facilitates cell adhesion.
You get two pieces of the glass covered with this
special surface coating.
You take 9 photos from each sample.
How many observations per type of materials do
you have? Do you need to do more trials?

2026-12-14  dmytroshytikov@intl.zju.edu.cn             32
Testing a biomaterial in vitro

You want to check whether a certainly treated surface
facilitates cell adhesion.
You get two pieces of the glass covered with this
special surface coating.
You take 9 photos from each sample.
How many observations per type of materials do
you have? Do you need to do more trials?
We have:
 two types of the surface coating and the same type

   of cells planted on them;
 9 observations per each sample.

2026-12-14  dmytroshytikov@intl.zju.edu.cn             33
Testing a biomaterial in vitro: results

You want to check whether a certainly treated surface
facilitates cell adhesion.
You get two pieces of the glass covered with this
special surface coating.
You take 9 photos from each sample.
How many observations per type of materials do
you have? Do you need to do more trials?
We have:
 two types of the surface coating and the same type

   of cells planted on them;
 9 observations per each sample.

2026-12-14  dmytroshytikov@intl.zju.edu.cn             34
Testing a biomaterial in vitro: results

You want to check whether a certainly treated surface
facilitates cell adhesion.

You get two pieces of the glass covered with this
special surface coating.

You take 9 photos from each sample.

How many observations per type of materials do
you have? Do you need to do more trials?

We have:

 two types of the surface coating and the same type
   of cells planted on them;

 9 observations per each sample.

Your actual sample size for the whole experiment is
N = 1.

Measurements are not independent. Cells are also
derived from the same culture.

2026-12-14  dmytroshytikov@intl.zju.edu.cn             35
Pseudoreplications and experiments

Pseudoreplication: the process of (maliciously or not) artificially inflating the number of samples or replicates in a
study by treating correlated observations as if they were independent.
Adapted from Wikipedia
Can we avoid it?

2026-12-14  dmytroshytikov@intl.zju.edu.cn                                                                              36
Pseudoreplications and experiments

Pseudoreplication: the process of (maliciously or not) artificially inflating the number of samples or replicates in a
study by treating correlated observations as if they were independent.
Adapted from Wikipedia
Can we avoid it? Not always possible, not always needed
Try to make it working for you!
 Design your experiments better. Sometimes there is value in designs that may be prone to pseudoreplications
 Correctly report your sample size
 Correctly account for any correlated measure (you will see how in IBMS3!)

2026-12-14  dmytroshytikov@intl.zju.edu.cn                                                                              37
FINAL REMARKS

2026-12-14  dmytroshytikov@intl.zju.edu.cn  38
Conclusions

Now, you should:
 Be aware of two types of statistical errors;
 Understand the importance of power analysis;
 Be able to determine power of the criterion you used in your study;
 Be able to estimate the effect size;
 Be able to estimate the sample size before the study;
 Understand why pseudoreplications require special treatment.

2026-12-14  dmytroshytikov@intl.zju.edu.cn                             39
THANK YOU FOR
ATTENTION!

2026-12-14  dmytroshytikov@intl.zju.edu.cn  40
Noncentral t-distribution

            t-distribution (Assheton 2017)  Noncentral t-distribution (Cumming 2006)

2026-11-06                                  dmytroshytikov@intl.zju.edu.cn            41
Useful functions in R:

# One argument must be set to NULL
power.t.test(

   n = ..., # observations per group
   delta = ..., # observed difference
   sd = ..., # pooled SD
   sig.level = 0.05, # alpha
   power = NULL, # the unknown parameter
   type = "paired",
   alternative = "two.sided"
)

# Useful built-in functions
power.anova.test()
power.prop.test()
power.t.test()

# Useful packages
library(pwr)
library(Superpower)

2026-11-06  dmytroshytikov@intl.zju.edu.cn  42
Further reading and references

5 Complete Block Designs  ANOVA and Mixed Models. n.d. Accessed November 13, 2024.
https://people.math.ethz.ch/~meier/teaching/anova/block-designs.html.

Accurate Design of in Vitro Experiments  Why Does It Matter? - Paasp Network. n.d. Accessed December 7,
2024. https://paasp.net/accurate-design-of-in-vitro-experiments-why-does-it-matter/.

Assheton, Phil. 2017. "Understanding the Shape of the t-Distribution." In Maths, Meet Stats.
https://philassheton.blogs.lincoln.ac.uk/2017/01/30/understanding-the-shape-of-the-t-distribution/.

Cumming, Geoff. 2006. "How the Noncentral t Distribution Got Its Hump." Proceedings of the Seventh International
Conference On Teaching Statistics (ICOTS-7) (Salvador, Bahia, Brazil).
http://www.stat.auckland.ac.nz/~iase/publications/17/C106.pdf.

Ialongo, Cristiano. 2016. "Understanding the Effect Size and Its Measures." Biochemia Medica 26 (2): 15063.
https://doi.org/10.11613/BM.2016.015.

"What Is: Noncentral T-Distribution." n.d. In LEARN STATISTICS EASILY. Accessed November 13, 2024.
https://statisticseasily.com/glossario/what-is-noncentral-t-distribution/.

2026-12-14  dmytroshytikov@intl.zju.edu.cn  43

