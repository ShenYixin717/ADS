# Week 15 — Preparing for the Open-Book Coding Challenge


---

来源提取文件：`lec115.txt`

=== Slide 1:  ===
2026-12-21

=== Slide 2: Learning outcomes ===
Learning outcomes
 At the end of this lecture you should be able to:
 Understand how to prepare for the final open-book coding challenge;
 Understand what we expect you to do;
 Understand how the marking is done;
 Improve your study skills;
 Practice open-book assessments.

=== Slide 3: GENERAL EXPLANATIONS ===
GENERAL EXPLANATIONS

=== Slide 4: What is the coding challenge and why are we doing this? ===
What is the coding challenge and why are we doing this?
 The coding challenge includes:
 3 problems (not just coding!); 25% each
 document everything in R Markdown 25%
 3 hours in total
 The Internet will be opened for anything that is allowed to be used in China
 Yet, you are not allowed to use your phones, external storage devices, or install apps.

=== Slide 5: How will the exam look? ===
How will the exam look?
 You will receive:
 A Windows computer with 2 monitors
 An password-protected archive with the exam materials
 The password will be revealed just before the beginning of the exam
 An RMD template that you need to rename with your roll number (see later).
 You need to submit
 A PDF file (preferably) with your answers and complete code (except anything that may deanonymize you).
 REMEMBER!
 No cheating
 The tasks are based on the course materials: lectures, practicals, problem sets 
 Do not forget to save the RMD file somewhere where you can find it easily and do not forget to save your progress from time to time!!!

=== Slide 6: Packages that are available on the computers in the computer class ===
Packages that are available on the computers in the computer class
 all basic packages
 tidyverse 
 dplyr 
 ggplot2 
 tidyr 
 stringr 
 lubridate 
 rmarkdown 
 knitr 
 tinytex 
 All tasks can be solved using just these basic libraries.
 Also, you should be able to install packages from https://cran.rstudio.com/ . You may ask to install additional packages before the exam.

=== Slide 7: What is allowed and what is not ===
What is allowed and what is not
 Allowed:
 To install external packages from the Internet ( https://cran.rstudio.com/ worked well);
 To access ADS2 materials from BB Learn (will be loaded on each PC as a ZIP archive);
 To access the Internet
 Bring your printed or handwritten (the preferred way) materials.
 Not allowed:
 To communicate with each other either in person, through chats, or any other means;
 To use your phone or other devices;
 To use external apps on the provided computer downloaded either from the Internet or from your USB drive;

=== Slide 8: EXAM QUESTIONS ===
EXAM QUESTIONS

=== Slide 9: What we expect from you and why: ===
What we expect from you and why:
 Our expectations 
 The reason for our expectations 
 You are able to handle data: import it, diagnose it briefly, and clean it if needed. 
 Data cleaning is an important part of your future work. We stressed its importance before. There was a very detailed tutorial about it. 
 You are able to make illustrative plots. 
 By year 2, you should know how to describe different types of data appropriately. Also, we had a profound training on data visualization. 
 You are familiar with the main analytical approaches discussed during the study period . 
 You were introduced to the respective approaches in all the details we could grant you including lectures, detailed solutions, and discussion with our course team. 
 You are able to produce nicely formatted and easy-to-read reports. We also expect a reasonable level of English 
 We do not expect your writing to be perfect, but it must be at least readable.

=== Slide 10: Topics you studied during this semester ===
Topics you studied during this semester
 R basics
 Probability basics and probability distributions
 The idea behind sampling and sampling distribution
 The idea behind hypothesis testing
 Data cleaning
 Data visualization
 t-test and alternatives (including the WMW U-test)
 R Markdown
 Understanding of the data analysis pipeline
 Power analysis

=== Slide 11: Plots are not that unique ===
Plots are not that unique

=== Slide 12: Plots are not that unique ===
Plots are not that unique

=== Slide 13: Look for the clues! ===
Look for the clues!
 Import the data and clean it to remove any inconsistencies (if they are available).
 Plot it in a way that addresses the question we are interested in.
 Choose the appropriate statistical test and explain your choice, formulate the correct hypotheses, and check assumptions for this test.
 … and name at least N possible ways in which the study could be improved or followed up on.
 … There is no need to do something .
 … Do this analysis in a certain way .

=== Slide 14: How to label your submission ===
How to label your submission
 You get an RMD template
 Write your roll number only in its title: xxxx.rmd . So, the knitted report will have the same name (but a different extension).
 Modify the author YAML argument in the header with your roll number only :
 ---
title: "ADS2 Coding Challenge 2"
author: "WRITE YOUR ROLL NUMBER HERE" # Only 4 digits
date: "Semester 1, 2025-26"
output: pdf_document
--- 
 Do not mention your name or ID anywhere in the document.

=== Slide 15: GETTING READY FOR THE EXAM ===
GETTING READY FOR THE EXAM

=== Slide 16: Simple data cleaning maneuvers ===
Simple data cleaning maneuvers
 Check for NAs ;
 Check for duplications;
 Check which values are in each column ( table() , unique() , any other ideas?);
 Convert to the wide format if applicable;
 Arrange and merge data if it looks reasonable;
 Make your data suitable for your analysis .
 If you see Check your data carefully , you should be careful about the data. It may require data cleaning.

=== Slide 17: How to describe continuous data ===
How to describe continuous data
 Variables 
 Plot 
 Independent: categorical 
 Boxplot 
 Data: unpaired 
 Whisker plot (+SD/SE/CI/IQR) 
 Strip chart 
 Independent: categorical 
 All above with the primary points that are linked 
 Data: paired 
 Histogram of the difference 
 Dependent: continuous 
 2D scatter plot or similar 
 Independent: continuous 
 A trend line would be helpful 
 Independent: categorical 
 Barchart 
 Table (with percentages) 
 Pie chart

=== Slide 18: How to deal with data ===
How to deal with data
 www.scibbr.com, Rebecca Bevans, 2020

=== Slide 19: Why do we want you to write statistical hypotheses? ===
Why do we want you to write statistical hypotheses?
 We want you to demonstrate that you understand how the respective test works, but not do it mechanically just because you heard it is used under these circumstances.
 Some approaches (bootstrapping) require you to understand what you are doing.
 In some cases, better results can be obtained if you use the one-sided hypothesis vs the two-sided one correctly .
 Source

=== Slide 20: How to discuss results? ===
How to discuss results?
 Formal summary of your results with some statistics, p-value (but not only the p-value), possibly, effect size estimate, and your conclusion.
 What do these data mean? Why do you think it means something good/bad?
 Are there any shortcomings in the study (apart from the sample size)? Was something not done? Is the mechanism of the effect clear? Are all the clinical covariates included in the explanation?
 Is the power of the study good enough? No? Why do you think so? Can you say how many replicates to add? Power analysis would make your words more convincing !
 Don’t write memoires. Be reasonably succinct. 
 www.uk.assignmentgeek.com

=== Slide 21: How to prepare for an open-book assignment? ===
How to prepare for an open-book assignment?
 You can look up anything, but you cannot look up everything!
 Have your code and lecture materials/notes where you can find them;
 Label code that did and didn’t work;
 Write good data-wrangling maneuvers;
 Make a hand-written “cheat sheet”, e.g. of frequently-used commands, statistical tests, and their assumptions, and plots;
 Bookmark what you can find in each of the allowed resources (remember to cite when using in assessment) ;
 Make sure you are familiar with the assessment instructions (check Blackboard Learn)

=== Slide 22: Learn to knit! ===
Learn to knit!
 Prepare a list of useful commands and knitr code chunks options.
 Be aware of the limitations of R Markdown and LaTeX.
 Got troubles?
 Check whether the .MD and .TEX files are generated at all (set keep_md: true or keep_tex: true in the RMD file header).
 Check whether these files include any weird symbols and correct them.
 Let me know. (It is quite unlikely that I will accept possible issues with knitting as an excuse.)
 Submit whatever you have (RMD? R? Any other output?).

=== Slide 23: FINAL REMARKS ===
FINAL REMARKS

=== Slide 24: Conclusions ===
Conclusions
 Now, you should understand:
 how marking is done;
 what we likely look at in your submission;
 what likely to expect during the exam;
 what likely to use in some situations;
 how to prepare for the exam;
 there will be an in-class test session.

=== Slide 25: THANK YOU FOR YOUR ATTENTION! ===
THANK YOU FOR YOUR ATTENTION!

=== Slide 26:  ===

