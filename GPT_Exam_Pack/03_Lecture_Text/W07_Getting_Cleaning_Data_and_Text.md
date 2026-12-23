# Week 7 — Getting and Cleaning Data + Working with Text-based Data


---

来源提取文件：`ADS2_Lec_1.7_Getting_and_cleaning_data.txt`

Getting and cleaning data

            Applied Data Sciences 2, week 7
                       Dmytro Shytikov

                                      2026-10-26

                                                dmytroshytikov@intl.zju.edu.cn
Why do we care about cleaning data?

What you imagine a data scientists do:  What data scientists really do:

            www.digitaledge.org                                  www.wini.com

2026-10-26                       dmytroshytikov@intl.zju.edu.cn                2
Data analysis workflow

                                                                               Before you analyze your data, answer these
                                                                               questions:
                                                                                Is your data ready to be analyzed?
                                                                                Is your data ready to be modelled?
                                                                                Is your data ready to be plotted?

2026-10-26  dmytroshytikov@intl.zju.edu.cn                                                                                 3
What does it mean  raw data?

Raw data are "raw" if:       Examples:
 No software processed it;   RNA- and RNA-sequencing data;
 No values are modified;     Data from flow cytometry;
 No data are removed;        Data from image analysis;
 No summary available.       HTML data after data mining;
                              Data from observations;
                              etc.

2026-10-26                   dmytroshytikov@intl.zju.edu.cn   4
Why do we need to clean raw data?

I want to make use of my flow cytometry data. But        FSC.H SSC.H FITC.H Other data
there are a few issues:
                                                     1 370669 40987 309        ...
1. The data are not summarized;
                                                     2 4007789 289260 3751     ...
2. From the current output, you get no valuable
      information;                                   3 1827661 613884 5290     ...

3. You need to process it to get anything valuable.  4 7669807 727412 9280     ...

                                                     5 1228843 229826 3162     ...

                                                     6 1315640 289438 6748     ...

                                                     7 1799229 99692 1558      ...

                                                     8 12735706 1892834 17371  ...

                                                     9 4009833 400802 2410     ...

                                                     10  ...  ... ...          ...

2026-10-26  dmytroshytikov@intl.zju.edu.cn                                              5
Can these data be analyzed?

> library("tidyr")
> data("who2")
> who2 = as.data.frame(who2)
> # Dimensions of our table
> dim(who2)

[1] 7240 58

> # A few last rows of our table
> head(who2[who2$country == "Canada", 1:8])

            country year sp_m_014 sp_m_1524 sp_m_2534 sp_m_3544 sp_m_4554 sp_m_5564

1229 Canada 1980  12          54             75               83  100  108

1230 Canada 1981  8           49             61               64  87   103

1231 Canada 1982  6           52             66               69  90   91

1232 Canada 1983  9           47             63               62  90   92

1233 Canada 1984  3           44             75               58  68   83

1234 Canada 1985  11          42             70               59  77   81

2026-10-26                    dmytroshytikov@intl.zju.edu.cn                         6
"Dirty" data is a problem

The data may not be analyzed easily due to:  > head(who2[who2$country == "Canada",
 Special characters where not needed;       1:4], 10)
 Use of the wrong data structures;
 Duplicated rows;                           country year sp_m_014 sp_m_1524
 Misspelling;
 White spaces;                              1229 Canada 1980  12  54
 Missing data;
 Zeroes instead of NULL or NA values;       1230 Canada 1981  8   49
 Other inaccuracies;
 Poor structure.                            1231 Canada 1982  6   52

                                             1232 Canada 1983  9   47

                                             1233 Canada 1984  3   44

                                             1234 Canada 1985  11  42

                                             1235 Canada 1986  9   58

                                             1236 Canada 1987  9   40

                                             1237 Canada 1988  4   43

                                             1238 Canada 1989  10  45

2026-10-26  dmytroshytikov@intl.zju.edu.cn                                          7
What data scientists really do:

They take these dirty and messy data:   And make it clean and tidy:
 Special characters where not needed;   Free of duplicate rows/values
 Use of the wrong data structures;      Error-free (e.g. free of misspellings)
 Duplicated rows;                       Relevant (e.g. free of special characters)
 Misspelling;                           The appropriate data type for analysis
 White spaces;                          Free of outliers (or only contain outliers that have
 Missing data;
 Zeroes instead of NULL or NA values;     been identified/understood)
 Other inaccuracies;                    Follows a "tidy data" structure.
 Poor structure.

2026-10-26                              dmytroshytikov@intl.zju.edu.cn                          8
Learning objectives

1. Describe features of tidy data and explain advantages of tidy datasets
2. Explain the process of cleaning data
3. Describe ways of handling different data types and data structures in R
4. Introduce the key data cleaning tools: tidyverse package and its elements

2026-10-26  dmytroshytikov@intl.zju.edu.cn                                    9
TIDY DATA

2026-10-26  dmytroshytikov@intl.zju.edu.cn  10
Wide data format

            R for Data Science, 2017

2026-10-26  dmytroshytikov@intl.zju.edu.cn  11
Long data format

            R for Data Science, 2017

2026-10-26  dmytroshytikov@intl.zju.edu.cn  12
Tidy data: main features

            R for Data Science, 2017

2026-10-26  dmytroshytikov@intl.zju.edu.cn  13
Tidy data: advantages

> head(who2[who2$country == "Canada", 1:8], 10)

            country year sp_m_014 sp_m_1524 sp_m_2534 sp_m_3544 sp_m_4554 sp_m_5564

1229 Canada 1980  12  54  75                          83  100  108

1230 Canada 1981  8   49  61                          64  87   103

1231 Canada 1982  6   52  66                          69  90   91

1232 Canada 1983  9   47  63                          62  90   92

1233 Canada 1984  3   44  75                          58  68   83

1234 Canada 1985  11  42  70                          59  77   81

1235 Canada 1986  9   58  73                          62  59   73

1236 Canada 1987  9   40  71                          60  49   64

1237 Canada 1988  4   43  73                          62  52   68

1238 Canada 1989  10  45  56                          60  54   62

2026-10-26            dmytroshytikov@intl.zju.edu.cn                                 14
Tidy data: advantages

 Easy to handle                                      > # ...Some data cleaning magic ...
                                                      > head(tidy_canada, 10)
 Clear and intuitive format
                                                      country year Form Sex Age Cases
 Easily portable between different platforms (R? MS
   Excel? Python? gawk? Anything else?)               1 Canada 2001 sp m 014  6

                                                      2 Canada 2002 sp m 014  0

                                                      3 Canada 2003 sp m 014  1

                                                      4 Canada 2004 sp m 014  2

                                                      5 Canada 2005 sp m 014  3

                                                      6 Canada 2006 sp m 014  2

                                                      7 Canada 2007 sp m 014  5

                                                      8 Canada 2008 sp m 014  2

                                                      9 Canada 2009 sp m 014  2

                                                      10 Canada 2001 sp m 1524 24

2026-10-26  dmytroshytikov@intl.zju.edu.cn                                                 15
DATA CLEANING

2026-10-26  dmytroshytikov@intl.zju.edu.cn  16
The key steps of data cleaning

                                                                               The key steps of the data cleaning:
                                                                                Screen: Check the data set systematically
                                                                                Diagnose: Find out the nature of the problem.
                                                                                Treat: Delete, edit, or leave the data as it is.
                                                                                Document: Comment on each step to make sure

                                                                                   you will not forget the reason of the action and the
                                                                                   original state.

2026-10-26  dmytroshytikov@intl.zju.edu.cn                                                                                               17
The key steps of data cleaning:
Screening

                                                                               Possible signs of the bad data:

                                                                                Lack of data: Some columns/rows have fewer
                                                                                   values. Why?

                                                                                Excess of data: Some rows are duplicated or
                                                                                   include more values than it should be. Were some
                                                                                   rows duplicated? Were there some additional values
                                                                                   added?

                                                                                Outliers: Some values are far beyond the limits of
                                                                                   the data. An error is possible.

                                                                                Strange patterns of data or results: The results
                                                                                   look quite weird. Was there an error or falsification?

2026-10-26  dmytroshytikov@intl.zju.edu.cn  18
The key steps of data cleaning:
Diagnosis

                                                                               Possible reasons of the bad data:

                                                                                Missing data: Some answers were not recorded or
                                                                                   test subjects were lost for the follow-up (dropped out
                                                                                   from the study).

                                                                                Errors or typos: Errors can always take place.

                                                                                No error: The value is strange, but is actually valid.
                                                                                   The researcher has to accept it.

2026-10-26  dmytroshytikov@intl.zju.edu.cn  19
The key steps of data cleaning:
Treatment

                                                                               Possible actions to take:

                                                                                Leave as it is: Consider not changing anything. The
                                                                                   larger the sample size is, the less influencing the
                                                                                   suspect observation is.

                                                                                Correct it: You may change the value if you have
                                                                                   figured out the source of the problem (for example,
                                                                                   clear typos).

                                                                                Delete it: It may be reasonable to get rid of the
                                                                                   suspect values. But which one to discard? And is
                                                                                   there a really good reason for it? Avoid cherry
                                                                                   picking!

                                                                                Repeat the measurement.

2026-10-26  dmytroshytikov@intl.zju.edu.cn  20
The key steps of data cleaning:
Documenting

                                                                               Important principles of documenting your data
                                                                               cleaning:

                                                                                Clearly document the data cleaning process.

                                                                                Keep track of all changes. Create some sort of a
                                                                                   change log with all the relevant information about
                                                                                   where changes were introduced:
                                                                                      Table;
                                                                                      Column, row;
                                                                                      Date changed -> Changed by;
                                                                                      Old value -> New value;
                                                                                      Comments.

                                                                                Document which procedures were done, by
                                                                                   whom, why, and how many responses were
                                                                                   affected.

                                                                                This information must be accessible by you and
                                                                                   by those with whom you share your data.

2026-10-26  dmytroshytikov@intl.zju.edu.cn  21
HANDLING DATA IN R

2026-10-26  dmytroshytikov@intl.zju.edu.cn  22
Working with data frames in R

> head(who2[who2$country == "Canada", 1:8], 10)

            country year sp_m_014 sp_m_1524 sp_m_2534 sp_m_3544 sp_m_4554 sp_m_5564

1229 Canada 1980  12  54  75                          83  100  108

1230 Canada 1981  8   49  61                          64  87   103

1231 Canada 1982  6   52  66                          69  90   91

1232 Canada 1983  9   47  63                          62  90   92

1233 Canada 1984  3   44  75                          58  68   83

1234 Canada 1985  11  42  70                          59  77   81

1235 Canada 1986  9   58  73                          62  59   73

1236 Canada 1987  9   40  71                          60  49   64

1237 Canada 1988  4   43  73                          62  52   68

1238 Canada 1989  10  45  56                          60  54   62

2026-10-26            dmytroshytikov@intl.zju.edu.cn                                 23
Checking the structure of the data frame

> str(who2) # The actual output was truncated by me

'data.frame': 7240 obs. of 58 variables:

$ country : chr "Afghanistan" "Afghanistan" "Afghanistan" "Afghanistan" ...

$ year      : num 1980 1981 1982 1983 1984 ...

$ sp_m_014 : num NA NA NA NA NA NA NA NA NA NA ...

$ sp_m_1524 : num NA NA NA NA NA NA NA NA NA NA ...

$ sp_m_2534 : num NA NA NA NA NA NA NA NA NA NA ...

$ sp_m_3544 : num NA NA NA NA NA NA NA NA NA NA ...

$ sp_m_4554 : num NA NA NA NA NA NA NA NA NA NA ...

$ sp_m_5564 : num NA NA NA NA NA NA NA NA NA NA ...

$ sp_m_65 : num NA NA NA NA NA NA NA NA NA NA ...

$ sp_f_014 : num NA NA NA NA NA NA NA NA NA NA ...

...

2026-10-26  dmytroshytikov@intl.zju.edu.cn                                   24
Other useful commands

   > dim(who2)
   [1] 7240 58
   > anyNA(who2)
   [1] TRUE
   > anyDuplicated(who2)
   [1] 0
   head(who2)
   tail(who2)
   attributes(who2)
   dimnames(who2)
   names(who2)
   colnames(who2)
And many others...

2026-10-26  dmytroshytikov@intl.zju.edu.cn  25
CLEANING DATA IN R:
tidyverse and related

packages

2026-10-26  dmytroshytikov@intl.zju.edu.cn  26
tidyverse and friends

> library(tidyverse)

 Attaching core tidyverse packages  tidyverse 2.0.0 

dplyr       1.1.4     readr  2.1.5

forcats 1.0.0         stringr 1.5.1

ggplot2 3.5.0         tibble 3.2.1

lubridate 1.9.3       tidyr  1.3.1

purrr       1.0.2

 Conflicts  tidyverse_conflicts() 

dplyr::filter() masks stats::filter()

dplyr::lag() masks stats::lag()

   Use the conflicted package (<http://conflicted.r-lib.org/>) to force all
conflicts to become errors

2026-10-26                   dmytroshytikov@intl.zju.edu.cn                  27
Cleaning data in R with dplyr

Subsetting tables in R                   Modifying tables in R
   tibble(), as_tibble()                    mutate(dataframe, new_variable =
   select(dataframe, variables)             your_code)
   relocate(dataframe, variables)           transmute()
   rename(dataframe, variables)
   filter(dataframe, variable == value)     arrange(dataframe, variable_to_arrange)
   slice(dataframe, rows)                   group_by(dataframe, grouping_variable)

                                            summarise(dataframe, summary_stat =
                                            your_code)

                                         Pipe operator  %>%

2026-10-26  dmytroshytikov@intl.zju.edu.cn  28
Subsetting data frames in R

> head(who2[who2$country == "Canada", 1:8], 8)

            country year sp_m_014 sp_m_1524 sp_m_2534 sp_m_3544 sp_m_4554 sp_m_5564

1229 Canada 1980  12  54  75                          83  100  108

1230 Canada 1981  8   49  61                          64  87   103

1231 Canada 1982  6   52  66                          69  90   91

1232 Canada 1983  9   47  63                          62  90   92

1233 Canada 1984  3   44  75                          58  68   83

1234 Canada 1985  11  42  70                          59  77   81

1235 Canada 1986  9   58  73                          62  59   73

1236 Canada 1987  9   40  71                          60  49   64

2026-10-26            dmytroshytikov@intl.zju.edu.cn                                 29
Subsetting data frames in R

> head(who2[who2$country == "Canada", 1:8], 8)

> who2[who2$country == "Canada" & who2$year > 2000 & who2$year < 2010, 1:8][1:8, ]

            country year sp_m_014 sp_m_1524 sp_m_2534 sp_m_3544 sp_m_4554 sp_m_5564

1250 Canada 2001  6  24  49                          56  40  22

1251 Canada 2002  0  25  34                          50  34  27

1252 Canada 2003  1  26  36                          37  32  21

1253 Canada 2004  2  25  34                          38  32  31

1254 Canada 2005  3  37  45                          44  40  20

1255 Canada 2006  2  34  34                          33  42  26

1256 Canada 2007  5  31  41                          51  50  35

1257 Canada 2008  2  39  36                          49  53  38

2026-10-26           dmytroshytikov@intl.zju.edu.cn                                  30
Using pipes while working with data
frames

Our original code to subset who2:
   who2[who2$country == "Canada" & who2$year > 2000 & who2$year < 2010, 1:8][1:5, ]

2026-10-26  dmytroshytikov@intl.zju.edu.cn                                           31
Using pipes while working with data
frames

Our original code to subset who2:
   who2[who2$country == "Canada" & who2$year > 2000 & who2$year < 2010, 1:8][1:5, ]

Using tidyverse instead:

> who2 %>%
+ filter(country == "Canada", year > 2000, year < 2010) %>%
+ select(1:8) %>%
+ slice(1:5)

country year sp_m_014 sp_m_1524 sp_m_2534 sp_m_3544 sp_m_4554 sp_m_5564

1 Canada 2001             6  24  49                          56  40  22

2 Canada 2002             0  25  34                          50  34  27

3 Canada 2003             1  26  36                          37  32  21

4 Canada 2004             2  25  34                          38  32  31

5 Canada 2005             3  37  45                          44  40  20

2026-10-26                   dmytroshytikov@intl.zju.edu.cn                          32
Reshaping dirty data with tidyr

> canada <- who2[who2$country == "Canada" & who2$year > 2000 & who2$year < 2010, ]
> head(canada[, 1:8], 8)

            country year sp_m_014 sp_m_1524 sp_m_2534 sp_m_3544 sp_m_4554 sp_m_5564

1250 Canada 2001  6  24  49                          56  40  22

1251 Canada 2002  0  25  34                          50  34  27

1252 Canada 2003  1  26  36                          37  32  21

1253 Canada 2004  2  25  34                          38  32  31

1254 Canada 2005  3  37  45                          44  40  20

1255 Canada 2006  2  34  34                          33  42  26

1256 Canada 2007  5  31  41                          51  50  35

1257 Canada 2008  2  39  36                          49  53  38

2026-10-26           dmytroshytikov@intl.zju.edu.cn                                  33
Reshaping dirty data with tidyr

> reshaped_canada <- gather(data = canada, key = "Group", value = "Cases",
3:ncol(canada))
> head(reshaped_canada, 8)

country year Group Cases

1 Canada 2001 sp_m_014  6

2 Canada 2002 sp_m_014  0

3 Canada 2003 sp_m_014  1

4 Canada 2004 sp_m_014  2

5 Canada 2005 sp_m_014  3

6 Canada 2006 sp_m_014  2

7 Canada 2007 sp_m_014  5

8 Canada 2008 sp_m_014  2

2026-10-26                 dmytroshytikov@intl.zju.edu.cn                   34
Splitting columns with tidyr

> tidy_canada <- separate(data = reshaped_canada, col = "Group", into = c("Form",
"Sex", "Age"), sep = "_")
> head(tidy_canada, 8)

country year Form Sex Age Cases

1 Canada 2001 sp m 014  6

2 Canada 2002 sp m 014  0

3 Canada 2003 sp m 014  1

4 Canada 2004 sp m 014  2

5 Canada 2005 sp m 014  3

6 Canada 2006 sp m 014  2

7 Canada 2007 sp m 014  5

8 Canada 2008 sp m 014  2

2026-10-26              dmytroshytikov@intl.zju.edu.cn                             35
Subsetting and reshaping your data
further

   > tidy_canada_2000 <- tidy_canada %>% filter(Form == "sp", Age == "2534") %>%
   select(1,2,4,6)
   > head(tidy_canada_2000, 4)

       country year Sex Cases
   1 Canada 2001 m 49
   2 Canada 2002 m 34
   3 Canada 2003 m 36
   4 Canada 2004 m 34

> spread(data = tidy_canada_2000, key = "year", value = "Cases")
   country Sex 2001 2002 2003 2004 2005 2006 2007 2008 2009

1 Canada f 41 31 28 55 40 30 33 39 39
2 Canada m 49 34 36 34 45 34 41 36 41

2026-10-26  dmytroshytikov@intl.zju.edu.cn                                        36
FINAL REMARKS

2026-10-26  dmytroshytikov@intl.zju.edu.cn  37
Conclusions

By now, you should
1. Know the criteria of the tidy data.
2. Know how to clean data.
3. Be aware of different ways how to handle data in R.
4. Be informed about the tidyverse package.

2026-10-26  dmytroshytikov@intl.zju.edu.cn              38
THANK YOU FOR
ATTENTION

2026-10-26  dmytroshytikov@intl.zju.edu.cn  39
References and further reading

The presentation is adapted from Prof. Xianghua Li's slides.

Further reading
 library(swirl) is an R package for self-learning. Try the Exploratory data analysis course
 Wickham H. Tidy data. J Stat Softw [Internet]. 2014;59(10). Available from:

   http://dx.doi.org/10.18637/jss.v059.i10
 Wickham H. Ggplot2: Elegant graphics for data analysis. 2nd ed. Cham, Switzerland: Springer International

   Publishing; 2016.
 A useful R package for cleaning big data is data.table.

2026-10-26  dmytroshytikov@intl.zju.edu.cn                                                                   40



---

来源提取文件：`ADS2_Lec_1.7_Working_with_text-based_data.txt`

Working with text-based data

                 Applied Data Science 2, week 7
                            Dmytro Shytikov

                                            2026-10-29

                                                         dmytroshytikov@intl.zju.edu.cn
Lecture outline

 Learn how to work with different types of data:
      Character strings
      Dates and times
      Factors

 Learn how to use numbers for grouping

2026-10-29  dmytroshytikov@intl.zju.edu.cn         2
WORKING WITH
CHARACTER STRINGS

2026-10-29  dmytroshytikov@intl.zju.edu.cn  3
Text values as a separate type of data

Anything between two " or ' is a text string: "Text string", 'It is also text'.
Without these marks, text data can only survive as special or logical values.

   > char_value <- "This is a proper text string"
   > char_value
   [1] "This is a proper text string"
   > wrong_var <- I hoped it would be treated as a character string too. Do I ask too
   much?
   > wrong_var
   Error in parse(text = input): <text>:1:16: unexpected symbol
   1: wrong_var <- I hoped

                                      ^

2026-10-29  dmytroshytikov@intl.zju.edu.cn                                             4
Properties of the character strings

   > 15 == "15"
   [1] TRUE
   > class(15)
   [1] "numeric"
   > class("15")
   [1] "character"
   > 15 + 2
   [1] 17
   > "15" + 2
   Error in "15" + 2: non-numeric argument to binary operator

2026-10-29  dmytroshytikov@intl.zju.edu.cn                     5
Where do character variables appear?

In your code:
   > files_in_the_dir <- dir()
   > class(files_in_the_dir)
   [1] "character"
   > head(files_in_the_dir, 3)
   [1] "2023_ADS2_Week7_for_instructors.Rmd"
   [2] "2023_Rdata_diamonds_samples100_mdf_corrected.csv"
   [3] "2023_Rdata_diamonds_samples100_mdf_original_old.csv"
   > my_data <- files_in_the_dir[endsWith(x = files_in_the_dir, suffix = "csv")]
   > head(my_data, 2)
   [1] "2023_Rdata_diamonds_samples100_mdf_corrected.csv"
   [2] "2023_Rdata_diamonds_samples100_mdf_original_old.csv"
   > read.csv(file = my_data)

2026-10-29  dmytroshytikov@intl.zju.edu.cn                                        6
Where do character variables appear?

As your data:
   > dna_seq <- readLines(con = "gapdh.txt")
   > head(dna_seq, 3)
   [1] ">NM_001289746.2 Homo sapiens glyceraldehyde-3-phosphate dehydrogenase
   (GAPDH), transcript variant 4, mRNA"
   [2] "GCTCTCTGCTCCTCCTGTTCGACAGTCAGCCGCATCTTCTTTTGCGTCGCCAGGTGAAGACGGGCGGAGA"
   [3] "GAAACCCGGGAGGCTAGGGACGGCCTGAAGGCGGCAGGGGCGGGCGCAGGCCGGATGTGTTCGCGCCGCT"
   > length(dna_seq)
   [1] 23
   > dna_seq <- dna_seq[-1]

2026-10-29  dmytroshytikov@intl.zju.edu.cn                                       7
Basic manipulations with character
variables

   > # Merge the sequences
   > dna_seq_combined <- paste(dna_seq, collapse = "")
   > nchar(dna_seq_combined)

   [1] 1525

   > # Splitting the sequence
   > dna_seq_split <- strsplit(x = dna_seq_combined, split = "") %>%
   + unlist()
   > head(dna_seq_split)

   [1] "G" "C" "T" "C" "T" "C"

   > table(dna_seq_split)

   dna_seq_split

       ACGT

   326 455 446 298

2026-10-29  dmytroshytikov@intl.zju.edu.cn                            8
Pattern matching

   > gregexpr(pattern = "A[TU]G", text = dna_seq_combined) # Detect the pattern
   [[1]]

     [1] 125 192 210 317 417 443 452 462 474 486 525 582 629 696 704
   [16] 713 726 735 762 810 839 852 882 909 1007 1080 1083 1257 1298 1307
   [31] 1444 1492
   attr(,"match.length")

     [1] 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3
   attr(,"index.type")
   [1] "chars"
   attr(,"useBytes")
   [1] TRUE

2026-10-29  dmytroshytikov@intl.zju.edu.cn                                       9
Splitting a string and substituting patterns

> # Create a simple character vector
> gapdh_fragment <- "atggggaaggtgaag" %>% toupper()
> gapdh_fragment

[1] "ATGGGGAAGGTGAAG"

> # Split the sequence into codons
> triplets <- substring(
+ text = gapdh_fragment,
+ first = seq(1, nchar(gapdh_fragment) - 2, 3),
+ last = seq(3, nchar(gapdh_fragment), 3)
+)
> triplets

[1] "ATG" "GGG" "AAG" "GTG" "AAG"

> # Substitute triplets with the corresponding aminoacid

> gsub(pattern = "^ATG",

+           replacement = "M",

+           x = triplets) # Substitute a fragment

[1] "M" "GGG" "AAG" "GTG" "AAG"

2026-10-29                      dmytroshytikov@intl.zju.edu.cn  10
Patterns and special characters

 What does grep() do?
 What is ^A[UT]G?

2026-10-29  dmytroshytikov@intl.zju.edu.cn  11
Patterns and special characters

 What does grep() do?
 What is ^A[UT]G?
grep() stands for "Global Regular Expression Print". It looks for a pattern we provide.
Here, it starts with A, U or T, and G. These symbols are regular expressions.

Note: the stringr package has many nice functions to work with text. Read ("Basic matches," n.d.) for details.

2026-10-29  dmytroshytikov@intl.zju.edu.cn                                                                      12
Escape characters in action

Some characters have several meanings for your computer (see "What is an Escape Sequence?" n.d. for details):

> writeLines("I write text as normal. Then, I add a line break\n\nand continue
writing from the new line\nnot\t\tbreaking the whole\rcommand.")

I write text as normal. Then, I add a line break

and continue writing from the new line

not         breaking the wholecommand.

Try and to incorporate other escape sequences into your string yourself. For example, write
writeLines("Then, I want to delete some characters now\b\b\band continue writing.")
and see what happens.

2026-10-29  dmytroshytikov@intl.zju.edu.cn                                                   13
Escape characters in action

   par(mai = c(0.5, 0.4, 0.4, 0.1))
   layout(1:2)

   plot(..., main = "Title as it is.")

   # I added \n in the middle of the
   string
   plot(..., main = "We can break\na very
   long string.")

2026-10-29  dmytroshytikov@intl.zju.edu.cn  14
Handling strings

2026-10-29        dmytroshytikov@intl.zju.edu.cn  15
WORKING WITH DATES

2026-10-29  dmytroshytikov@intl.zju.edu.cn  16
The key properties of dates

   > today_is <- Sys.Date()
   > # How does it look?
   > today_is # Values separated by certain signs

   [1] "2025-10-28"

   > # What are the properties of this object?
   > class(today_is)

   [1] "Date"

   > str(today_is)

     Date[1:1], format: "2025-10-28"

   # What will happen if...
   today_is - 10
   as.character(today_is) - 10

R works with Unix time stamps (read about the UNIX time and how to work with dates in R in ("Convert UNIX
Timestamp to Date Object in R (2 Examples) Epoch Time," n.d.; Learn, 2020)).

2026-10-29  dmytroshytikov@intl.zju.edu.cn                                                                 17
Creating dates in R

By using certain functions   Converting a text string into the date
   > Sys.Date()                 > certain_date <- "2025-01-01"
   [1] "2025-10-28"             > certain_date
   > class(Sys.Date())          [1] "2025-01-01"
   [1] "Date"                   > class(certain_date)
   > today_is <- Sys.Date()     [1] "character"
   > today_is
   [1] "2025-10-28"             > certain_date <- as.Date(certain_date)
                                > class(certain_date)
                                [1] "Date"

2026-10-29                   dmytroshytikov@intl.zju.edu.cn  18
Working with dates

Add / subtract / compare:
   > # subtract a number
   > today_is
   [1] "2025-10-28"
   > today_is - 10
   [1] "2025-10-18"
   > # difference between two dates
   > Beginning2024 <- as.Date("2024-09-01")
   > today_is - Beginning2024
   Time difference of 422 days
   > # Converting the difference between two dates to numeric data
   > as.numeric(difftime(today_is, Beginning2024))
   [1] 422

2026-10-29  dmytroshytikov@intl.zju.edu.cn                          19
Reformatting dates

The default format is Year-month-date  Using a non-default date format
                                          > certain_date_3 <- "01/01/25"
   > # What if we have a different        > certain_date_3 <-
   separator                              as.Date(certain_date_3)
   > certain_date_2 <- "2025/01/01"       > certain_date_3
   > class(certain_date_2)                [1] "0001-01-25"
                                          > certain_date_3 - Sys.Date()
   [1] "character"                        Time difference of -739527 days
                                          > as.Date("01/01/25", format =
   > certain_date_2                       "%d/%m/%y")
                                          [1] "2025-01-01"
   [1] "2025/01/01"
                                       The available date formats can be obtained from the
   > certain_date_2 <-                 help file of the strptime() function.
   as.Date(certain_date_2)
   > class(certain_date_2)

   [1] "Date"

   > certain_date_2

   [1] "2025-01-01"

2026-10-29  dmytroshytikov@intl.zju.edu.cn                                                  20
WORKING WITH FACTORS

2026-10-29  dmytroshytikov@intl.zju.edu.cn  21
Properties of factors

> x <- factor(c("WT", "WT", "KO", "WT", "KO", "Het", "neither"),

+           levels = c("WT", "Het", "KO"),

+           ordered = T)

>x

[1] WT WT KO WT KO Het <NA>

Levels: WT < Het < KO

2026-10-29                dmytroshytikov@intl.zju.edu.cn          22
Properties of factors

> x <- factor(c("WT", "WT", "KO", "WT", "KO", "Het", "neither"),

+            levels = c("WT", "Het", "KO"),

+            ordered = T)

>x

[1] WT WT KO WT KO Het <NA>

Levels: WT < Het < KO

> length(x)

[1] 7

> # See the underlying representation of the factor
> unclass(x)

[1] 1 1 3 1 3 2 NA

attr(,"levels")

[1] "WT" "Het" "KO"

2026-10-29                 dmytroshytikov@intl.zju.edu.cn         23
Factors can help because they...

 Are better for your code in R

 Allow a more intuitive grouping of your data

 Allow an easier and more intuitive data visualization

   boxplot(
       count ~ spray,
       InsectSprays,
       ...

   )
   InsectSprays$spray <- factor(

       InsectSprays$spray,
       levels = c("F", "A", "B", "C", "E"),
       ordered = T
   )
   boxplot(
       count ~ spray,
       InsectSprays,
       ...
   )

2026-10-29  dmytroshytikov@intl.zju.edu.cn               24
Numbers as grouping variables

> blood_glucose <- round(rnorm(n = 100, mean = 6, sd = 1), 2)
> head(blood_glucose, 10) # Show the first 10 elements

 [1] 5.57 4.95 4.41 5.80 4.83 4.79 4.24 7.01 5.59 5.76

> group_data <- cut(
+ blood_glucose,
+ breaks = quantile(blood_glucose, c(0, .2, .4, .6, 0.8, 1)), # split the data
into categories
+ labels = c("Q1", "Q2", "Q3", "Q4", "Q5"), # Provide names for the categories
+ include.lowest = TRUE
+)
>
> head(group_data, 10)

 [1] Q3 Q2 Q1 Q3 Q1 Q1 Q1 Q5 Q3 Q3

Levels: Q1 Q2 Q3 Q4 Q5

> blood_glucose[group_data == "Q5"][1:10]

 [1] 7.01 6.82 7.34 7.74 7.22 8.45 7.43 6.97 7.15 7.79

2026-10-29  dmytroshytikov@intl.zju.edu.cn                                      25
FINAL REMARKS

2026-10-29  dmytroshytikov@intl.zju.edu.cn  26
Conclusions

Now, you should understand:
 how to work with character data;
 how to deal with dates;
 how to use factors;
 how to group your data using factors.

2026-10-29                               dmytroshytikov@intl.zju.edu.cn  27
THANK YOU FOR
ATTENTION!

2026-10-29  dmytroshytikov@intl.zju.edu.cn  28
Further reading

Basic matches, n.d.
Convert UNIX Timestamp to Date Object in R (2 Examples) Epoch Time, n.d.
Fhnuzoag, 2012. Answer to "Difference between as.POSIXct/as.POSIXlt and strptime for converting character
vectors to POSIXct/POSIXlt". Stack Overflow.
kuong, 2016. Answer to "Difference between as.POSIXct/as.POSIXlt and strptime for converting character vectors
to POSIXct/POSIXlt". Stack Overflow.
Learn, R.A.B.-E.D., 2020. A Comprehensive Introduction to Handling Date & Time in R R-bloggers.
What is an Escape Sequence?, n.d. Computer Hope.
What Is Unix Timestamp, n.d.

2026-10-29  dmytroshytikov@intl.zju.edu.cn  29

