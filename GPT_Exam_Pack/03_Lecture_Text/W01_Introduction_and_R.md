# Week 1 — Introduction and Recalling R


---

来源提取文件：`ADS2_Lec_1.1_Introduction_and_Recalling_R.txt`

ADS2 Lecture 1.1
   Introduction

                     Dr Duncan MacGregor
                duncan.macgregor@ed.ac.uk

                       Semester 1, Week 1
                              2026-27
Well done for making it into year 2 of BMI
                You're a scientist!

                    What now?!
We're going to turn you into a Data Scientist

        Applied Data Science 2

       Objectives for this week
        Learn about how this course is organised
        Think about what data science is, and how to do it
        Refresh your knowledge of R
What is data science?

              Discuss: What is the difference between data and information?
What is data science?

              Discuss: What is the difference between data and information?
                     data is raw facts and measurements
                     two types: quantitative data and qualitative data
                     information is produced by giving structure to the data
What is data science?

              Discuss: What is the difference between data and information?
                     data is raw facts and measurements
                     two types: quantitative data and qualitative data
                     information is produced by giving structure to the data

        organising data, making sense, finding patterns, applying
        context
        joining dots: a simple, literal example is plotting a graph
        this is what the brain does!
What is data science?

              Discuss: What is the difference between data and information?
                     data is raw facts and measurements
                     two types: quantitative data and qualitative data
                     information is produced by giving structure to the data

        organising data, making sense, finding patterns, applying context
        joining dots: a simple, literal example is plotting a graph
        this is what the brain does!

           data science is a set of processes for turning data into information
What will you be doing in ADS2?

 In practise, data science is about statistics
 You learned some statistics and
 programming in 1st year
 Here you'll combine and apply these skills
 Understand probability and statistics
 through running computer simulations
Learning Objectives for ADS2

    After taking this course, you will be able to:

     Critically evaluate statistical representations in the scientific literature, as well as
        popular media

     Describe common methods for statistical inference and hypothesis testing,
        understand what data sets they can be applied to, and perform and interpret
        common hypothesis tests

     Understand the components of a dataset, handle and prepare raw data for further
        analysis, and display and describe datasets in meaningful ways, while considering
        ethical implications of data gathering, storage, analysis, and presentation

     Understand the probabilistic underpinnings of frequentist and Bayesian statistics
Learning Objectives for ADS2

    After taking this course, you will be able to:
     Critically evaluate statistical representations in the scientific literature, as well as

        popular media
     Describe common methods for statistical inference and hypothesis testing,

        understand what data sets they can be applied to, and perform and interpret
        common hypothesis tests
     Understand the components of a dataset, handle and prepare raw data for further
        analysis, and display and describe datasets in meaningful ways, while considering
        ethical implications of data gathering, storage, analysis, and presentation
     Understand the probabilistic underpinnings of frequentist and Bayesian statistics

      Discuss: Which of these do you have some experience with?
Course format                      Computers

     Weekly format                   You should bring your own
                                     computer. If you don't have
        1 Lecture                   one (or if it breaks down),
        1 Practical or Tutorial     contact course organisers as
        Weekly problem set          soon as possible.

          (optional)

     Take note
        Some weeks are different

          (due to holidays)
        Rooms vary with content,

          please double-check!
Assessment

      Summative (graded):

         Open-book timed coding challenge, semester 1 (30%)
              Semester 1 exam period

         Data analysis group project (30 %)
              Deadline: 16 April 2027, noon

         Open-book timed coding challenge, semester 2 (40 %)
              Semester 2 exam period

      Formative (for practise):

         Weekly problem set: mixture of maths, coding and discussion
           questions; should take around 1 hour to complete. Not graded,
           but notes will be provided at the end of the week

         Practice open-book coding challenge, semester 1
Credits for ADS2 and your UoE/ZJE degrees

          You require 55 ZJU credits* to progress to Y3.
          You require 240 UoE credits* to progress to Y3.

          * credits accumulated in Y1 and Y2

          This course is worth
                5 ZJU credits
                20 UoE credits

          This course contributes 3.3% to the final ZJU
          GPA (3.6% for international students).

          Your final UoE mark and classification is calculated from course marks in
          years 3 and 4. Marks for this course will still be included in your UoE
          degree transcript.
Course staff

      Course management

Dr Duncan MacGregor      Dr Dmytro Shytikov        Cheryl (Yanhui) Chen
  Course Organiser            Deputy CO               Course Admin
           UoE                    ZJUE                       ZJUE

Teaching staff

 Teaching staff from ZJE, ZJU and UoE
 Check weekly schedule and materials for details
Communication

      Discuss
Communication

      Discuss

          Where do you get information about the course?
          Who can help you with problems?
          Who should you complain to?
Communication

      Discuss

          Where do you get information about the course?
Communication

      Discuss

          Where do you get information about the course?
               Course handbook, Blackboard Learn, course organiser, instructors,
               course admin
Communication

      Discuss

          Where do you get information about the course?
               Course handbook, Blackboard Learn, course organiser, instructors,
               course admin

          Who can help you with problems?
Communication

      Discuss

          Where do you get information about the course?
               Course handbook, Blackboard Learn, course organiser, instructors,
               course admin

          Who can help you with problems?
               Course organiser, instructors, course admin,
               class cohort tutor, classmates
Communication

      Discuss

          Where do you get information about the course?
               Course handbook, Blackboard Learn, course organiser, instructors,
               course admin

          Who can help you with problems?
               Course organiser, instructors, course admin,
               class cohort tutor, classmates

          Who should you complain to?
Communication

      Discuss

          Where do you get information about the course?
               Course handbook, Blackboard Learn, course organiser, instructors,
               course admin

          Who can help you with problems?
               Course organiser, instructors, course admin,
               class cohort tutor, classmates

          Who should you complain to?
               Hopefully, there won't be reason to complain!
Communication

      Discuss

          Where do you get information about the course?
               Course handbook, Blackboard Learn, course organiser, instructors,
               course admin

          Who can help you with problems?
               Course organiser, instructors, course admin,
               class cohort tutor, classmates

          Who should you complain to?
               Hopefully, there won't be reason to complain!
               But if there is: course organiser, class reps
Feedback from previous years
Feedback from previous years

            We need a refresher on R from 1st year
Feedback from previous years

            We need a refresher on R from 1st year
                  Using the first week to do a refresher on R today, and in the
                 practical
Feedback from previous years

            We need a refresher on R from 1st year
                  Using the first week to do a refresher on R today, and in the
                 practical

            We've been taught this before! e.g. probability in 1st year maths
Feedback from previous years

            We need a refresher on R from 1st year
                  Using the first week to do a refresher on R today, and in the
                 practical

            We've been taught this before! e.g. probability in 1st year maths
                  Sometimes need to reinforce previous learning in the
                 applied context
Feedback from previous years

            We need a refresher on R from 1st year
                  Using the first week to do a refresher on R today, and in the
                 practical

            We've been taught this before! e.g. probability in 1st year maths
                  Sometimes need to reinforce previous learning in the
                 applied context

            You are not posting complete solutions to problem sets
Feedback from previous years

            We need a refresher on R from 1st year
                  Using the first week to do a refresher on R today, and in the
                 practical

            We've been taught this before! e.g. probability in 1st year maths
                  Sometimes need to reinforce previous learning in the
                 applied context

            You are not posting complete solutions to problem sets
                  Yes. Because...
Why don't we post complete solutions to problem sets?

                                                                        Because the process is
                                                                          more important than
                                                                          the end result
Why don't we post complete solutions to problem sets?

                                                                        Because the process is
                                                                          more important than the
                                                                          end result

                                                                        Because it's about
                                                                          learning to problem-
                                                                          solve, not about
                                                                          memorising the "correct"
                                                                           solution
Why don't we post complete solutions to problem sets?

                                                                        Because the process is
                                                                          more important than the
                                                                          end result

                                                                        Because it's about
                                                                          learning to problem-
                                                                          solve, not about
                                                                          memorising the "correct"
                                                                           solution

                                                                        Because there will be no
                                                                          correct answer sheets in
                                                                          your job
Why don't we post complete solutions to problem sets?

                                                                        Because the process is
                                                                          more important than the
                                                                          end result

                                                                        Because it's about
                                                                          learning to problem-
                                                                          solve, not about
                                                                          memorising the "correct"
                                                                           solution

                                                                        Because there will be no
                                                                          correct answer sheets in
                                                                          your job

                                                                        Because your solution
                                                                          may be better than
                                                                          mine!
Use of AI in class

            We do not forbid you from using AI in the class
            BUT, please try to learn to code and solve problems without it

            Good AI use works with human judgement
            You have to develop that judgement by doing things on your own

            The tasks on the course might be simple enough for AI to do alone,
            but you need to do these yourself to develop the skills for more complex tasks

            Some struggle is good!
            Too much AI use will affect your ability to think and learn
Use of AI in assessment

            In ADS2, we allow you to use AI in assessments
            It is very useful with complex and obscure code syntax
            We don't just assess the correct answer
            We assess you justifying and explaining your approach
            The relationship between data and questions is complex
            AI can get this wrong, and has done in previous exams
            We haven't found a fair way to restrict the use of AI in open book exams
Refresher on R

              Why do we use R?
               quick to code
               popular - so lots of tools built for it
               good visualisation tools
               good stats tools
Refresher on R

              Data types in R
               basic types  numeric, character, and logical (TRUE or FALSE)
               vectors  sequence or set of data of single type
               matrix  two-dimensional vector
               data frame  table that can contain data of multiple types
Refresher on R
Refresher on R

              Data Frames
               data frames contain several vectors, which can be different types
               each vector can have a label
Refresher on R

              Data Frames
               data frames contain several vectors, which can be different types
               each vector can have a label
Refresher on R

              Data Frames
               data frames contain several vectors, which can be different types
               each vector can have a label

               data frames are useful for packaging your data
               used for data import and for data plotting
Refresher on R

              Data Import
               In ADS2 mostly use data stored in .csv files
               import using read.csv()
Any questions?

                                 Talk to each other
                                 Use the discussion board!
                                 Email me duncan.macgregor@ed.ac.uk

               Objectives for this week
                Learn about how this course is organised
                Think about what data science is, and how to do it
                Refresh your knowledge of R

