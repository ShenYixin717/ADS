# Week 12 — The t-test: Applications and Variants


---

来源提取文件：`ADS2_Lec_1.12_The_t-test_applications_and_variants_pre.txt`

     ADS2 Lecture 1.12
   The t-test: practical
applications and variants

                         Dr Duncan MacGregor
                    duncan.macgregor@ed.ac.uk

                          Semester 1, Week 12
                                  2026-27
Learning Objectives

      After this lecture you should be able to . . .

        Describe variants of the t-test
              1-tailed vs 2-tailed
              1- vs 2-sample
              Paired vs unpaired

        Choose an appropriate type of t-test for a given problem
        Describe and use non-parametric alternatives to the t-test
Our earlier example

                        Is the factory filling each bottle with enough
                        Guinness?
Our earlier example

Is the factory filling each bottle with enough
Guinness?

measured mean        target mean
(495ml)              (500ml)
Our earlier example

Is the factory filling each bottle with enough
Guinness?

measured mean        target mean
(495ml)              (500ml)
one tailed vs two tailed t-test

   Compare the following two questions:
          Is the factory filling each bottle with too little Guinness?
          Is the factory filling each bottle with an incorrect volume (different from
             500ml)?
one tailed vs two tailed t-test

   Compare the following two questions:
          Is the factory filling each bottle with too little Guinness?
          Is the factory filling each bottle with an incorrect volume (different from
             500ml)?

1-tailed - Area of interest is only on one side  2-tailed - Area of interest is on both sides of
of                                               the
the distribution (e.g. 5%)                       distribution (e.g. 2.5% on each side)
Which one should I use?

                                                  One-tailed
                                                         If we look for outcomes in one direction
                                                            only, e.g. A > B (or A < B)
                                                         H0: A is not greater (or smaller) than B
                                                         H1: A is greater (or not smaller) than B

                                                  Two-tailed
                                                         If we look for outcomes in both
                                                           directions, e.g. A  B
                                                         H0: A is equal to B
                                                         H1: A is not equal to B
Critical values for 1-tailed and 2-tailed tests

 For the same significance level, the critical values for 1-tailed and 2-tailed tests are
 different!
1-sample vs 2-sample t-test

                                   Compare the following two
                                   questions

Is the factory filling each bottle with a volume  Is the factory in Dublin filling each bottle
different from 500ml?                             with a
                                                  volume different from the factory in
                                                  Glasgow?
1-sample vs 2-sample t-test

                                   Compare the following two
                                   questions

    Is the factory filling each bottle with a volume   Is the factory in Dublin filling each bottle
    different from 500ml?                              with a
                                                       volume different from the factory in
      difference from ref. value                       Glasgow?

                      - 
                 = / n

sample standard deviation
(estim, of the population  standard error of the mean
1-sample vs 2-sample t-test

                                   Compare the following two
                                   questions

    Is the factory filling each bottle with a volume   Is the factory in Dublin filling each bottle
    different from 500ml?                              with a
                                                       volume different from the factory in
      difference from ref. value                       Glasgow?

                      -                                diff. of means
                 = / n
                                                        = 1 - 2                    = 1 - 2
sample standard deviation                                     1      1
(estim, of the population  standard error of the mean         n1  +  n2           s12  +             s22
                                                                                  n1                 n2

                                                                  combined error

                                                       Equal variances            Unequal variances
                                                       Student's t-test               Welch's t-test
2-sample t-test  an example

   Example :
   Sample 1: 4, 6, 8, 10
   Sample 2: 1, 5, 3, 4

   H0 : 1 = 2
   HA : 1  2

   What should we do to test this hypothesis?
2-sample t-test  an example

   Example :
   Sample 1: 4, 6, 8, 10
   Sample 2: 1, 5, 3, 4

   H0 : 1 = 2
   HA : 1  2

   What should we do to test this hypothesis?

 = 1 - 2     1 = 7 2 =
             3.25
s12  +  s22
n1      n2   s1 = 2.58 s2 = 1.71
2-sample t-test  an example

   Example :
   Sample 1: 4, 6, 8, 10
   Sample 2: 1, 5, 3, 4

   H0 : 1 = 2
   HA : 1  2

   What should we do to test this hypothesis?

 = 1 - 2         1 = 7 2 =
                 3.25

s12  +  s22      s1 = 2.58 s2 = 1.71
n1      n2

              =  7 - 3.25         = 2.42

                 2.582  +  1.712
                   4         4
2-sample t-test  an example

   Example :
   Sample 1: 4, 6, 8, 10
   Sample 2: 1, 5, 3, 4

   H0 : 1 = 2
   HA : 1  2

   What should we do to test this hypothesis?

 = 1 - 2         1 = 7 2 =                     dof = (n1  1) + (n2  1) = 6
                 3.25                           = 0.05

s12  +  s22      s1 = 2.58 s2 = 1.71           t0.025, 6 = 2.45 > 2.42
n1      n2

                 7 - 3.25                      critical value  degrees of freedom

              =  2.582     1.712  = 2.42
                   4         4
                        +
2-sample t-test  an example

   Example :
   Sample 1: 4, 6, 8, 10
   Sample 2: 1, 5, 3, 4

   H0 : 1 = 2
   HA : 1  2

   What should we do to test this hypothesis?

 = 1 - 2         1 = 7 2 =                     dof = (n1  1) + (n2  1) = 6
                 3.25                           = 0.05

s12  +  s22      s1 = 2.58 s2 = 1.71           t0.025, 6 = 2.45 > 2.42
n1      n2

                 7 - 3.25                      critical value  degrees of freedom

              =  2.582     1.712  = 2.42
                   4         4
                        +

                                               We can't reject H0!
Paired vs unpaired t-test

    Paired t-test: Same subjects are measured at different times or under different conditions.
    Unpaired t-test: Different subjects are measured at different times or under different conditions.
Paired vs unpaired t-test

    Paired t-test: Same subjects are measured at different times or under different conditions.
    Unpaired t-test: Different subjects are measured at different times or under different conditions.
    Paired t-test example: You want to study the effect of a drug on the blood pressure of 10 patients.
    You measure the blood pressure of each patient before and after the administration of the drug.
Paired t-test  calculating t statistics

     The paired t-test is effectively a 1-sample t-test on the differences between the two
     measurements (with reference value = 0).

                                                                                      avg. difference between paired measurements

                                           
                                    = sd

                                            n

                                    standard deviation of the differences
t-test variants in R

    Use the t.test()function in R to perform a t-
    test.

       t.test(x, y = NULL,
       alternative = c("two.sided", "less", "greater"),
       mu = 0, paired = FALSE, var.equal = FALSE,
       conf.level = 0.95, ...)
t-test variants in R

    Use the t.test()function in R to perform a t-
    test.

       t.test(x, y = NULL,
       alternative = c("two.sided", "less", "greater"),
       mu = 0, paired = FALSE, var.equal = FALSE,
       conf.level = 0.95, ...)

                    1 sample                              2 sample
            mu = reference value   Must provide two vectors of values as x and

                     1-tailed                                      y
alternative = "greater" or "less"
                                        For Welch's t-test var.equal = FALSE

                                                           2-tailed
                                     alternative = "two.sided" (default)

      Paired                                  Unpaired
                                   paired = FALSE (default)
paired = TRUE
How to choose the appropriate type of t-test?

     State the hypothesis. What is H0 and what is HA?
           1. Are the assumptions met?
How to choose the appropriate type of t-test?

     State the hypothesis. What is H0 and what is HA?
           1. Are the assumptions met?
                  Samples must be independent (not applicable to paired t-test)
How to choose the appropriate type of t-test?

     State the hypothesis. What is H0 and what is HA?
           1. Are the assumptions met?
                  Samples must be independent (not applicable to paired t-test)
                  Samples must be random
How to choose the appropriate type of t-test?

     State the hypothesis. What is H0 and what is HA?
           1. Are the assumptions met?
                  Samples must be independent (not applicable to paired t-test)
                  Samples must be random
                  Normality of the sample(s)
                        For paired t-test, the differences must be normally distributed.
How to choose the appropriate type of t-test?

     State the hypothesis. What is H0 and what is HA?
           1. Are the assumptions met?
                  Samples must be independent (not applicable to paired t-test)
                  Samples must be random
                  Normality of the sample(s)
                        For paired t-test, the differences must be normally distributed.
                  Homogeneity of variances (not applicable to one-sample t-test)
How to choose the appropriate type of t-test?

     State the hypothesis. What is H0 and what is HA?
           1. Are the assumptions met?
                  Samples must be independent (not applicable to paired t-test)
                  Samples must be random
                  Normality of the sample(s)
                        For paired t-test, the differences must be normally distributed.
                  Homogeneity of variances (not applicable to one-sample t-test)
           2. What direction are you looking at? 1-tailed or 2-tailed?
How to choose the appropriate type of t-test?

     State the hypothesis. What is H0 and what is HA?
           1. Are the assumptions met?
                  Samples must be independent (not applicable to paired t-test)
                  Samples must be random
                  Normality of the sample(s)
                        For paired t-test, the differences must be normally distributed.
                  Homogeneity of variances (not applicable to one-sample t-test)
           2. What direction are you looking at? 1-tailed or 2-tailed?
           3. Are you comparing 1-sample or 2-samples?
How to choose the appropriate type of t-test?

     State the hypothesis. What is H0 and what is HA?
           1. Are the assumptions met?
                  Samples must be independent (not applicable to paired t-test)
                  Samples must be random
                  Normality of the sample(s)
                        For paired t-test, the differences must be normally distributed.
                  Homogeneity of variances (not applicable to one-sample t-test)
           2. What direction are you looking at? 1-tailed or 2-tailed?
           3. Are you comparing 1-sample or 2-samples?
           4. Are the observations paired or unpaired?
What to do when assumptions are not met?

    Normality of the sample(s)

           If the deviation from normality is small, the t-test is robust to it, and we can
             still use it.

           If the deviation from normality is large, we can try transforming the data
             and see if the data become more normal. Examples of transformations
             include log, square root, inverse, etc.

           If the data cannot be transformed, we can use a non-parametric test instead
             (see next slides - and be careful with this... you might not be testing what
             you think you are testing!)
What to do when assumptions are not met?

    Normality of the sample(s)
           If the deviation from normality is small, the t-test is robust to it, and we can
             still use it.
           If the deviation from normality is large, we can try transforming the data
             and see if the data become more normal. Examples of transformations
             include log, square root, inverse, etc.
           If the data cannot be transformed, we can use a non-parametric test instead
             (see next slides - and be careful with this... you might not be testing what
             you think you are testing!)

    Homogeneity of variances
           We can use Welch's t-test instead of Student's t-test.
Non-parametric tests

    A non-parametric (or distribution-free) test is a statistical test that does not
    assume that the data follow a particular distribution.
    As alternatives to the t-test, we can use the following non-parametric tests:

           Wilcoxon signed-rank test - for paired data or one-sample data
           Mann-Whitney U test - for unpaired data
Non-parametric tests

    A non-parametric (or distribution-free) test is a statistical test that does not
    assume that the data follow a particular distribution.
    As alternatives to the t-test, we can use the following non-parametric tests:

           Wilcoxon signed-rank test - for paired data or one-sample data
           Mann-Whitney U test - for unpaired data
    The idea of these two tests is very similar, and in R you can use the same
    function wilcox.test() to perform both tests.
    Wilcoxon: wilcox.test(x, y, paired = TRUE, ...)
    Wilcoxon, one-sample: wilcox.test(x, mu = 0, ...)
    Mann-Whitney: wilcox.test(x, y, paired = FALSE, ...)
The idea behind non-parametric tests

     Wilcoxon and Mann-Whitney tests are based on the rank of the observations.
     They do not assume a particular distribution of the data, but they do assume
     that the observations are independent and that the distribution of the
     observations is the same (or similar) in the two groups.
The idea behind non-parametric tests

     Wilcoxon and Mann-Whitney tests are based on the rank of the observations.
     They do not assume a particular distribution of the data, but they do assume
     that the observations are independent and that the distribution of the
     observations is the same (or similar) in the two groups.

     Non-parametric tests have less statistical power than the t-test, so they are less
     likely to detect a difference when there is one. However, they are more robust
     to deviations from normality and to outliers.

     IMPORTANT: these tests will tell you if the distribution of the two groups is
     different, not if the means are different, which is what you will be most
     interested in most of the time in biology.
How non-parametric tests work

      Mann-Whitney test:
             Combine all observations and rank
                 them from smallest to largest
             Sum the ranks in each group
             Calculate the test statistic U and
                 compare it to the critical value
                 (we're not going to do this by hand,
                 but R will do it for you!)
How non-parametric tests work

Mann-Whitney test:                        Wilcoxon test:

 Combine all observations and rank        Calculate the difference between
    them from smallest to largest             the two observations in each pair

 Sum the ranks in each group              Rank the differences from smallest
                                              to largest
 Calculate the test statistic U and
    compare it to the critical value       Sum the ranks of the positive
    (we're not going to do this by hand,      differences and the ranks of the
    but R will do it for you!)                negative differences

                                           Calculate the test statistic W and
                                              compare it to the critical value
Learning Objectives

      You should now be able to . . .

        Describe variants of the t-test
              1-tailed vs 2-tailed
              1- vs 2-sample
              Paired vs unpaired

        Choose an appropriate type of t-test for a given problem
        Describe and use non-parametric alternatives to the t-test

