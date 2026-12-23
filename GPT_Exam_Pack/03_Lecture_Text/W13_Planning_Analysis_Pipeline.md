# Week 13 — Planning a Data Analysis Pipeline


---

来源提取文件：`1.13_html.txt`


=== Slide 1 ===
2026-12-07

=== Slide 2 ===
Yay, data!

=== Slide 3 ===
Learning Objectives
 Describe different steps of the data analysis pipeline
 Understand the importance of data, privacy, patient protection and know some relevant frameworks
 Identify potential pitfalls in each step and good practices how to avoid them
 Consider a way to test a data analysis pipeline by generating synthetic data
 Understand the concept of open science, its benefits and challenges, relevant platforms, licensing issues

=== Slide 4 ===
PLANNING DATA ANALYSIS

=== Slide 5 ===
What is a data analysis pipeline?
 A data analytics pipeline is a structured process that collects, processes, and delivers data from various sources to a destination where it can be analyzed for insights. It is essential for organizations to manage and utilize their data effectively, enabling better decision-making and supporting business intelligence.
 Source 
 Absolutely essential in data driven research.
 Also important in hypothesis driven research, where there are multiple and/or complicated datasets.

=== Slide 6 ===
Why is it important to have a well designed data analysis pipeline?
 Systematic approach to data handling and analysis
 Documented and reproducible for yourself and others 
 Allows for mistakes to be spotted and corrected

=== Slide 7 ===
Data analysis planning framework

=== Slide 8 ===
Pipelines are OSEMN
 O – O btaining our data
 S – S crubbing / Cleaning our data
 E – E xploring / Visualising our data will allow us to find patterns and trends
 M – M odelling our data will give us predictive power as a wizard
 N – i N terpreting our data

=== Slide 9 ===
O btaining data
 Obtaining data is not only about sampling. It is even more about the data management .
 The data must be stored in a way that is
 Objective
 With minimal data loss
 Secure
 With informed consent
 Protecting privacy
 Easily processable

=== Slide 10 ===
Privacy protection
 Research participants, customers, etc. should be able to understand how their data stored and used
 Anonymisation is not always possible, but de-identification is
 Think about who has access to data, how long it is stored, what happens to it afterwards
 Be aware of government data regulations, such as the EU General Data Protection Regulation (GDPR)
 Research involving human participants or data needs ethics approval institution ethics boards, may also need special licences, e.g. when working with patient data
 Laws set minimum standards - think about the ethical implications of your work beyond that!

=== Slide 11 ===
Data management plans (DMP)
 Increasingly required in grant and research ethics applications
 Needs a description of data analysis pipeline
 Particular focus on data security, data sharing, privacy protection, ethics procedures
 Documentation and proper data analysis also important
 You can create a DMP by yourself: 
 https://dmponline.dcc.ac.uk/

=== Slide 12 ===
S crubbing/Cleaning Data 
 What’s wrong here?

=== Slide 13 ===
Of course you remember “Getting and Cleaning Data” earlier this semester, don’t you?

=== Slide 14 ===
Missing data
 Possible reasons
 Typos or errors
 Study dropout
 Possible solutions
 Data recovery
 Data censoring (survival analysis)
 Error-proof analytical methods (incomplete vs complete block design ANOVA)
 Complete case analysis
 Substitution of the missing values
 Fixed values (not always reasonable)
 Multiple imputations
 etc

=== Slide 15 ===
Numeric vs categorical data
 In many cases, you may need to consider changing numeric data into the categorical form. You may lose some information, but it may be still useful.
 Tumor grades :
 Grade X: Grade cannot be assessed (undetermined grade)
 Grade 1: Well differentiated (low grade)
 Grade 2: Moderately differentiated (intermediate grade)
 Grade 3: Poorly differentiated (high grade)
 Grade 4: Undifferentiated (high grade)
 Histopathology scores 
 And other scenarios
 National Cancer Institute, Tumor Grade

=== Slide 16 ===
E xploring Data 
 Summary statistics, plots, “looking at the data”

=== Slide 17 ===
What is wrong with the figure?

=== Slide 18 ===
Editing the data visualization plots after they were created
 Raster plots
 Raster graphics is easy to understand (pixels)
 It has serious limitations in how the images can be edited.
 R produces mostly raster plots (png, jpeg, tiff, etc). 
 Vector plots
 Vector images include the code to produce the image .
 Such images can be edited using appropriate software profoundly.
 An Adobe-compatible vector graphics device in R
 > library(svglite)
> svglite(filename = filename,
 width = ..., height = ...)
> par(
 mai = ...,
 ...
)
> plot(...)
... # Other stuff
> dev.off() 
 SVG plots can be the link between R and apps that can edit vector graphics – Adobe Illustrator, Inkscape, etc

=== Slide 19 ===
M odelling and i N terpreting Data 
 Hypothesis tests, regression, machine learning, model fitting, . . .

=== Slide 20 ===
How would you test a data analysis pipeline?

=== Slide 21 ===
Synthetic data can help you!
 You can create an imaginary dataset to test the pipeline. It can help address the following questions:
 Is my pipeline working as expected?
 Do my anonymisation/de-identification protocols work ok?
 Can I detect a difference when there is one and none when there is none?
 How big a dataset would I need? What format do I need the data in?
 How does my pipeline deal with problems outliers, incomplete data, typos etc.
 How long does my pipeline take to run?

=== Slide 22 ===
“Ivory tower” of the traditional academia
 https://szpylbert.com/tag/ivory-tower/ 
 https://en.wikipedia.org/wiki/Open_science 
 HAPPINESS, FREE, FOR EVERYONE, AND LET NO ONE BE FORGOTTEN
>
> Roadside Picnic, A. and B. Strugatsky
-->

=== Slide 23 ===
Open science becomes more and more popular
 What are advantages of open science?
 Can you think of times when open science conflicts with other considerations?

=== Slide 24 ===
Open science becomes more and more popular
 What are advantages of open science?
 Can you think of times when open science conflicts with other considerations?
 One of the important problems is licensing!

=== Slide 25 ===
Licensing
 If you share your software e.g. on GitHub, you need a license. Without a license, your code is automatically copyrighted, and nobody else can use it.
 If your code makes use of other people’s code, that may dictate what kind of license you can and can’t use.
 Choosing any license is better than having none. Use tools like https://choosealicense.com

=== Slide 26 ===
Licensing (for open software)

=== Slide 27 ===
Examples of the open license

=== Slide 28 ===
FINAL REMARKS

=== Slide 29 ===
Further reading
 OSEMN has a relatively limited approach and is not the only data analysis pipeline. Consider the following:
 CRISP-DM is more about data mining. It also incorporates AI-based tools into the workflow;
 SEMMA is relatively similar to CRISP-DM but it is more business oriented;
 Microsoft Team Data Science Process incorporates the teamwork aspect;
 Domino Data Labs Life Cycle;
 and others
 Some more useful links:
 https://www.datascience-pm.com/data-science-workflow/ 
 https://www.datascience-pm.com/osemn/

=== Slide 30 ===
Conclusion
 Now, you should be able to:
 Describe different steps of the data analysis pipeline
 Identify potential pitfalls in each step, and good practices to avoid them
 Understand the importance of data, privacy, patient protection, and know some relevant frameworks
 Understand the concept of open science, its benefits and challenges, relevant platforms, licensing issues

=== Slide 31 ===
THANK YOU FOR YOUR ATTENTION!

=== Slide 32 ===
Acknowledgements and Image credits
 This lecture uses materials from ADS2 lectures from previous years by Gedi Luksys and Melanie Steffan. Where not otherwise indicated, images are also from those lectures.
 Box plots. Melanie Steffan, CC BY-SA 3.0, 2019.
 Clipboard. By Schzmo, Public domain, via Wikimedia Commons
 Histogram. Melanie Steffan, CC BY-SA 3.0, 2017.
 Screenshot of a list of gene symbols in mice and humans. Melanie Stefan’s image, based on a figure from BR Zeeberg, J Riss, DW Kane, KJ Bussey, E Uchio, WM Linehan, JC Barrett & JN Weinstein 2004. Mistaken Identifiers: Gene name errors can be introduced inadvertently when using Excel in bioinformatics. BMC Bioinformatics 5,80.
 Spreadsheet. By Softwaregenius, CC BY-SA 4.0, https://creativecommons.org/licenses/by-sa/4.0 , via Wikimedia Commons
 Student presenting data. By Yuuki Guzman and Agoston Tyll Okinawa Institute of Science and Technology, 2015.
 Tool for choosing an open-source license. Screenshot from https://choosealicense.com 
 Tidyverse license. Screenshot from https://tidyverse.tidyverse.org/LICENSE

=== Slide 33 ===
Dates can be troublesome 
 The same date (January 1 st 2025) can have very different fates!
 > # Default format -- Year-month-date
> certain_date <- as.Date("2025/01/01")
> 
> # Only the year, not century
> certain_date_2 <- as.Date("25/01/01")
> 
> # Western-country style -- day-month-year
> certain_date_3 <- as.Date("01/01/25")
> 
> certain_date - certain_date_2 
 Time difference of 730485 days 
 > certain_date - certain_date_3 
 Time difference of 739227 days 
 > certain_date 
 [1] "2025-01-01" 
 > certain_date_2 
 [1] "0025-01-01" 
 > certain_date_3 
 [1] "0001-01-25"

=== Slide 34 ===

