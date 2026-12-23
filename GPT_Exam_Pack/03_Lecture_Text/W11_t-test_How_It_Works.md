# Week 11 — The t-test: How It Works


---

来源提取文件：`ADS2_Lec_1.11_The_t-test_how_it_works.txt`

     ADS2 Lecture 1.11

The mathematics of the t-test -
 Why and when does it work?

                                Dr Duncan MacGregor
                            duncan.macgregor@ed.ac.uk

                                 Semester 1, Week 11
                                          2026-27
This statistics lecture contains trade secrets!

                             William Sealy Gosset, Head Experimental Brewer at
                               Guinness

                             Developed statistical techniques to assess quality of
                               the finished product based on sampling during
                               production.

                             He published his 1908 paper under the pseudonym
                               `Student' which is where the Student in Student's t-
                               distribution comes from.
Student's original paper (actually, Gosset's!)
Rationale for the t-test

        What do we mean when we say two values are `different'?
        Is the difference in values greater than what we might expect?
Rationale for the t-test

        What do we mean when we say two values are `different'?
        Is the difference in values greater than what we might expect?
        Compare the sample mean to a known value or distribution.

              Null hypothesis: the values are equal, they come from the same
                population

        Appropriate for small sample sizes (n < 100)
        Generally, we assume a normal distribution of the underlying population
Learning Objectives

      After this lecture you should be able to . . .

        Understand the mathematics behind the t-test
        Use the Student's t-distribution to determine the significance of a

           given sample.
        Describe the assumptions that need to be met to apply the t-test

           appropriately.
Student's t-distribution

                                                              Continuous probability distribution
                                                              Symmetric and bell-shaped
                                                              Derived from a small sample size

                                                                where the population standard
                                                                deviation is unknown
How to calculate the t-statistic

     Difference

  =    in values
     Uncertainty

     in values
How to calculate the t-statistic

difference from the ref. value

sample mean                       assumed
                                  population mean
            - 
       =  

                                  sample size
standard deviation of the

           sample

  standard error of the mean
Student's t-distribution: approaching the normal distribution

                                                                                    The t-distribution is a
                                                                                   generalization of the
                                                                                   normal distribution.
                                                                                    Symmetric and
                                                                                   bell-shaped
Student's t-distribution: approaching the normal distribution

                                                                                    The t-distribution is a
                                                                                   generalization of the
                                                                                   normal distribution.

                                                                                    Symmetric and
                                                                                   bell-shaped

                                                                                    Depends on a single
                                                                                   parameter, the degrees
                                                                                   of freedom (d.o.f, see
                                                                                   next slide)

                                                                                    Heavier tailed
                                                                                       compared

                                                                                   to the normal at small
                                                                                   d.o.f.

                                                                                    As d.o.f. increase, it
                                                                                   converges to the normal
                                                                                   distribution
The t-distribution  full maths!

 ;      =     +  1       2 -+21                   = 1 -22
              2     1 +                                    2
                 
                 2                      standard normal distribution

where:

 t is the value of the statistic

  is the number of degrees of freedom

  is the gamma function, generalising the factorial

                                    

                      = -1 - 

                                   0
Degrees of freedom

            "The degrees of freedom in a statistical calculation represent how
             many values involved in a calculation have the freedom to vary."

                       Usually (always, in my experience!), this means...
                                                    - 1

                                             where n is the sample size
...or to put it another way
Critical values of the Student's t-distribution

                                                                                    Each t-value has an
                                                                                      associated probability,
                                                                                      determined by the
                                                                                      degrees of freedom.

                                                                                    Critical values can be
                                                                                      looked up in Statistical
                                                                                      Tables like this.

                                                                                    ...but nowadays you just
                                                                                      use a computer
Is the factory filling each bottle with enough Guinness?

measured mean  target mean   Millions of bottles are brewed every day, so
(495ml)        (500ml)         we can't check them all!

                             The volume of 20 bottles has been
                               measured.

                             The mean volume is 494.8 ml, but the
                               required volume is 500 ml.
Calculating the t-statistic

     -  494.8 - 500
 =                           =               = -1.48
      15.8 20

    measured mean               target mean
    (495ml)                     (500ml)
Does this t-statistic show a significant difference?

                                                                                         Observed t = -1.48
                                                                                         How many degrees
                                                                                         of freedom?
Does this t-statistic show a significant difference?

                                                                                         Observed t = -1.48
                                                                                         19 degrees of
                                                                                         freedom (n = 20)
Does this t-statistic show a significant difference?

                                                                                         Observed t = -1.48

                                                                                         19 degrees of
                                                                                         freedom (n = 20)

                                                                                         Assume a threshold
                                                                                         one-tailed p-value
                                                                                         0.05  critical t =
                                                                                         1.729

                                                                                         Is the factory filling
                                                                                         each bottle with
                                                                                         enough Guinness?
t-test in R

                     In R, use t.test(SAMPLE, mu = VALUE)

measured mean  target mean
(495ml)        (500ml)

 Much easier than looking up tables of critical values!
 Reports a p-value, here it is p = 0.15.
Assumptions required for using the t-statistic

     1. Data is continuous and randomly-selected

             (see lecture on sampling)

     2. The sample is normally distributed

             (see lecture on sampling distributions)

     3. The mean and standard error are independent

             (nearly always true, but could test by simulation)
FrequencyWhat if my sample is not normally distributed?

                      Mean Gene
                  Expression (FPKM)
          Gene expression measurements
          are frequently very far from the
          normal or t-distribution.
What if my sample is not normally distributed?

Frequency
                                                               Frequency

            Mean Gene                                                           log2(1 + Mean Gene
        Expression (FPKM)                                                        Expression (FPKM))

Gene expression measurements                                              Transformations, such as the
are frequently very far from the                                          logarithmic, can make your
normal or t-distribution.                                                 data more `normal'.
What if my transformed sample is still not normally
distributed???

                 Could try simulations or sampling from a known
                 distribution

                          see lecture on comparing two means using simulation
Learning Objectives

      Now you should be able to . . .

        Understand the mathematics behind the t-test
        Use the Student's t-distribution to determine the significance of a

           given sample.
        Describe the assumptions that need to be met to apply the t-test

           appropriately.
Next week...

        We are going to look at different variants of the t-test in more detail!

