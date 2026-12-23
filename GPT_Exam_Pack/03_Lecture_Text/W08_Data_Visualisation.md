# Week 8 — Data Visualisation in R


---

来源提取文件：`ADS2_Lec_1.8_Data_Visualisation_in_R.txt`

Data visualisation in R

Nicola Roman - nicola.romano@ed.ac.uk
Based on slides by Dmytro Shytikov and Chaochen Wang

                                                                                                                                                                                                            1 of 41
Learning objectives

   By the end of this lecture you should be able to:
        Make and customise plots with base graphics and ggplot2
        Choose a plot that suits your data, and spot misleading ones
        Deal with skewed data, overplotting and several groups
        Pick colourblind-safe colours and export figures properly

                                                                                                                                                                                                                     2 of 41
Why visualise data?
Good visuals help you

   1. Present data
       Large data sets in a
       limited space

   2. Provide more information
       Counts, distribution,
       trends, irregularities

   3. Tell a story
       Relationships, interesting
       regions, decisions

                                                                                          Harris J, Greensword L. What Just Happened. Poster, joint 3rd place, World Data Visualization Prize 2023.
                                                                                          Information is Beautiful / World Government Summit.
                                                                                          https://informationisbeautiful.net/2023/the- winners-of- the-world- dataviz-prize- 2023/

                                                                                                                                                                                                     3 of 41
Features of good data visualisation

           Make the design fit the data, not the other way around
           Don't manipulate the data to make it fit your argument
           Show the data: individual points whenever n is small
           Label axes with units; keep text readable
           Cite the sources of your data
           Use colourblind-safe colours
           Tell a story from the data

                                                                                                                                                                                                                     4 of 41
Choosing a plot

                 Question                                    Plot
                 Distribution of one continuous variable     histogram, density
                 Continuous variable across groups, small n  points + summary
                 Continuous variable across groups, large n  boxplot, violin
                 Two continuous variables                    scatter plot
                 Large number of points                      transparency, binning
                 Counts or proportions of categories         bar chart

Skewed data (concentrations, counts)? Consider a log scale.

                                                                                    5 of 41
Charts that mislead

           Truncated axes on bar charts exaggerate differences
           Bars of means alone hide n, spread and outliers
           Pie charts: angles and areas are hard to compare; use a bar or dot plot
           Dual y-axes invite spurious relationships
           3D effects and rainbow palettes distort perception
           ...

                                                                                                                                                                                                                     6 of 41
Same data, different impression

                                                                                                                                                                                                                      7 of 41
Same data, different impression

                                                                                                                                                                                                                      7 of 41
Same data, different impression

                                                                                                                                                                                                                      7 of 41
Plotting systems in R

           base graphics (graphics): draw on a canvas step by step
           ggplot2: build a plot from layers of a "grammar of graphics"
           Other systems exist (lattice, plotly, plot3D), not covered here
      We use one data set throughout, so you can compare the two systems directly. You can download
      the data from Learn to try the examples yourself!

                                                                                                                                                                                                                     8 of 41
Base graphics
Our data: a simulated patient cohort
      We simulate a cohort of patients with different severity of inflammation
           3000 simulated patients
           Age, sex, and BMI + inflammation severity (Control > Mild > Moderate > Severe > Critical)
           Biomarkers: IL-6 (pg/mL), CRP (mg/L), TNF (pg/mL)
         cohort <- read.csv("inflammation.csv")

                                                                                                                                                                                                                     9 of 41
Our data: a simulated patient cohort
      We simulate a cohort of patients with different severity of inflammation
           3000 simulated patients
           Age, sex, and BMI + inflammation severity (Control > Mild > Moderate > Severe > Critical)
           Biomarkers: IL-6 (pg/mL), CRP (mg/L), TNF (pg/mL)
         cohort <- read.csv("inflammation.csv")
         cohort$severity <- factor(cohort$severity,
         levels = c("Control", "Mild", "Moderate", "Severe", "Critical"))

                                                                                                                                                                                                                     9 of 41
Our data: a simulated patient cohort

We simulate a cohort of patients with different severity of inflammation

    3000 simulated patients
    Age, sex, and BMI + inflammation severity (Control > Mild > Moderate > Severe > Critical)
    Biomarkers: IL-6 (pg/mL), CRP (mg/L), TNF (pg/mL)

cohort <- read.csv("inflammation.csv")

cohort$severity <- factor(cohort$severity,

levels = c("Control", "Mild", "Moderate", "Severe", "Critical"))

head(cohort, 4)

## patient_id age sex bmi severity il6 crp tnf

## 1  P0001 46 M 26.8 Critical 10.53 36.23 15.2

## 2  P0002 53 M 20.7 Critical 12.75 59.21 16.7

## 3  P0003 40 M 22.2 Control 0.34 0.72 5.2

## 4  P0004 67 F 29.1 Severe 8.70 15.14 11.9

dim(cohort)

## [1] 3000 8

                                                                                                9 of 41
Base graphics: plotting step by step

         1. Arrange your data
         2. (optional) Set figure-wide graphical parameters (margins, multiple panels) with par()
         3. Call a major plotting function, e.g. plot(), hist(), boxplot() adding arguments to customise

            the plot
         4. Add objects: lines(), points(), abline(), arrows(), rect()
         5. Adjust axes and annotate: axis(), title(), text(), mtext(), legend()

                                                                                                                                                                                                                    10 of 41
A first scatter plot

       plot(crp ~ il6, data = cohort)
    or, equivalently:

       plot(x = il6, y = crp, data = cohort)
    Defaults work, but:

         skewed data: most points sit in one corner
         axis labels are variable names
         large empty circles as markers make it difficult

          to see individual points
         vertical axis labels are hard to read

                                                            11 of 41
Graphical parameters and labels

       # Set margins: bottom, left, top, right
       par(mar = c(4.5, 4.5, 2, 1))

       plot(crp ~ il6,
          data = cohort,
          xlab = "IL-6 (pg/mL)",
          ylab = "CRP (mg/L)",
          # Plotting parameters
          # see ?par and ?points for details
          pch = 16, # solid circle
          cex = 0.8, # size - default is 1
          las = 1 # make axes labels horizontal

       )

      You can also add a title with main = "...", but it is not really needed here.

                                                                                     12 of 41
Colour by group

       par(mar = c(4.5, 4.5, 2, 1))

       palette <- c("green", "orange", "red",
       "purple", "blue")

       plot(crp ~ il6, data = cohort,
          col = palette[cohort$severity],

       [...]
       )

                                               13 of 41
Colour by group

       par(mar = c(4.5, 4.5, 2, 1))

       palette <- c("green", "orange", "red",
       "purple", "blue")

       plot(crp ~ il6, data = cohort,
          col = palette[cohort$severity],

       [...]
       )

We defined a colour palette manually; R also has built-in palettes, try exploring functions like
hcl.colors, rainbow, blues9 or the Rcolorbrewer package.

Dots are still too clumped to see the colours clearly.

                                                                                                  13 of 41
Use transparency to show density

      We use adjustcolor() to make the points semi-transparent. Dense regions now look darker.
      Smaller points could also help.
       plot(crp ~ il6, data = cohort,
       col = adjustcolor(pal[cohort$severity],
       alpha.f = 0.3),
       [...]
       )

                                                                                                                                                                                                                    14 of 41
Adding a regression line

      plot(...)

      abline(lm(crp ~ il6, data = cohort), lwd = 2)
   Note how we created a linear model with lm() and
   passed it to abline() to draw the line. R
   automatically extracts the intercept and slope from
   the model object, but we could also have passed the
   values directly with abline(a = intercept, b =
   slope).

                                                        15 of 41
Adding a regression line

      plot(...)

      abline(lm(crp ~ il6, data = cohort), lwd = 2)
   Note how we created a linear model with lm() and
   passed it to abline() to draw the line. R
   automatically extracts the intercept and slope from
   the model object, but we could also have passed the
   values directly with abline(a = intercept, b =
   slope).

      A straight line fits poorly: the relationship is curved and the data are skewed.

                                                                                        15 of 41
Log transformation

       plot(crp ~ il6, data = cohort,
          log = "xy",
          [...]

       )

       abline(lm(log10(crp) ~ log10(il6),
                       data = cohort), lwd = 2)

    With log = "xy" the plot coordinates are log10, so
    we fit the model on log10 values.

                                                        16 of 41
Several panels: par(mfrow)

        par(mfrow = c(2, 3), # 2 rows, 3 columns
        mar = c(4, 4, 2, 1))

        lv <- levels(cohort$severity)

        # Loop over the levels
        for (l in lv) {

                                                  17 of 41
Several panels: par(mfrow)

        par(mfrow = c(2, 3), # 2 rows, 3 columns
        mar = c(4, 4, 2, 1))

        lv <- levels(cohort$severity)

        # Loop over the levels
        for (l in lv) {

              sub <- subset(cohort, severity == l)
              plot(crp ~ il6, data = sub, log = "xy",

                      xlim = range(cohort$il6),
                         ylim = range(cohort$crp),

                      ...)

                                                       17 of 41
Several panels: par(mfrow)

par(mfrow = c(2, 3), # 2 rows, 3 columns                                                       17 of 41
mar = c(4, 4, 2, 1))

lv <- levels(cohort$severity)

# Loop over the levels
for (l in lv) {

       sub <- subset(cohort, severity == l)
       plot(crp ~ il6, data = sub, log = "xy",

               xlim = range(cohort$il6),
                  ylim = range(cohort$crp),

               ...)
       abline(lm(log10(crp) ~ log10(il6),

                  data = sub), lwd = 2)
    }

We use the same axis limits in every panel to make the plots comparable. To ensure we see all
points, we set the limits to the range of the whole cohort.

Note I did not use colour to distinguish the groups here: the panels are already separated by
severity and colour would be redundant.
Skewed data: histograms               18 of 41

       par(mfrow = c(1, 2),
       mar = c(4, 4, 2, 1)
       )

       hist(cohort$crp,
          breaks = 50,
          main = "CRP",
          xlab = "CRP (mg/L)",
          col = "black",
          las = 1)

       hist(log10(cohort$crp),
          breaks = 50,
          main = "log10(CRP)",
          xlab = "log10 CRP (mg/L)",
          col = "black",
          las = 1)
Comparing groups: boxplot

      boxplot(crp ~ severity,
         data = cohort,
         log = "y", col = palette,
         xlab = "Severity",
         ylab = "CRP (mg/L)",
         [...]

      )

   Note that points outside the whiskers are
   plotted individually.
   These should not be removed from the data
   set without a good reason.

                                              19 of 41
Comparing groups: boxplot

      boxplot(crp ~ severity,
         data = cohort,
         log = "y", col = palette,
         xlab = "Severity",
         ylab = "CRP (mg/L)",
         [...]

      )

   Note that points outside the whiskers are
   plotted individually.
   These should not be removed from the data
   set without a good reason.

      Fine with many observations per group. What if n is small?

                                                                  19 of 41
Small samples: show every point

                                 par(mar = c(4.5, 4.5, 2, 1))

                                 stripchart(crp ~ severity, data = small,
                                    vertical = TRUE, log = "y",
                                    method = "jitter", jitter = 0.15,
                                    pch = 16,
                                    xlab = "Severity", ylab = "CRP (mg/L)")

                                                                             20 of 41
Small samples: show every point

                                 par(mar = c(4.5, 4.5, 2, 1))

                                 stripchart(crp ~ severity, data = small,
                                    vertical = TRUE, log = "y",
                                    method = "jitter", jitter = 0.15,
                                    pch = 16,
                                    xlab = "Severity", ylab = "CRP (mg/L)")

                                 # Get the median CRP for each severity level
                                 # tapply() applies a function to subsets
                                 # of a vector, defined by a factor
                                 medians <- tapply(small$crp, small$severity,

                                                             median)
                                 points(1:5, medians,

                                       pch = "-", cex = 5, col = "red")

n = 10 per group: show the points and the median (red line).  20 of 41
ggplot2
ggplot2: a layered grammar

      A plot is built from components, added with +:
         1. Data (a data frame)
         2. Aesthetic mapping: which variable goes to x, y, colour, . . .
         3. Geometric objects and statistical transformations
         4. Scales
         5. Facets
        6. Additional modifications: labels, themes

                                                                           21 of 41
ggplot2 needs tidy data

In ggplot you need tidy data: one row per observation, one column per variable. Depending on
what you are plotting, and what you define as "observation", you may need to reshape your data
between wide and long format.

Wide format                                   Long format

patient_id age sex bmi severity il6 crp tnf   patient_id age sex  bmi severity biomarker value

1  P0001 46 M 26.8 Critical 10.53 36.23 15.2  1  P0001 46 M       26.8 Critical il6  10.5

2  P0002 53 M 20.7 Critical 12.75 59.21 16.7  2  P0001 46 M       26.8 Critical crp  36.2

3  P0003 40 M 22.2 Control 0.34 0.72 5.2      3  P0001 46 M       26.8 Critical tnf  15.2

4  P0004 67 F 29.1 Severe 8.70 15.14 11.9     4  P0002 53 M       20.7 Critical il6  12.8

5  P0005 43 M 25.5 Moderate 6.14 8.64 24.1    5  P0002 53 M       20.7 Critical crp  59.2

6  P0006 60 F 24.8  Mild 3.46 3.11 29.4       6  P0002 53 M       20.7 Critical tnf  16.7

                                                                                                22 of 41
Wide to long with pivot_longer()

         library(tidyr)

         long <- pivot_longer(cohort,
            cols = c(il6, crp, tnf),
            names_to = "biomarker",
            values_to = "value")

      We can use pivot_longer() to convert from wide to long format. We can also use pivot_wider()
      to go back to wide format.
      These functions are part of the tidyverse package, you can see some good introductions to it
      here:
      Data Processing with Tidyverse by Dr Jill Mackay at the University of Edinburgh:
      https://open.ed.ac.uk/data-processing-with-tidyverse/
      And, the R for Data Science book: https://r4ds.hadley.nz/

                                                                                                                                                                                                                    23 of 41
Building a plot layer by layer: points

       g <- ggplot(data = cohort,
          mapping = aes(x = il6, y = crp,
          colour = severity))

                                           24 of 41
Building a plot layer by layer: points

       g <- ggplot(data = cohort,
          mapping = aes(x = il6, y = crp,
          colour = severity))

       g1 <- g +
          geom_point(size = 1, alpha = 0.3)

       print(g1)

      We use geom_point() to add points. The aesthetics (e.g. color) are inherited from the mapping in
      ggplot().

                                                                                                                                                                                                                    24 of 41
Building a plot layer by layer: smooth

       g2 <- g1 +
          geom_smooth(method = "lm",
          formula = y ~ x)

       print(g2)

      Because we have a colour mapping, geom_smooth() fits one regression line per severity group
      automatically!
      Note how the legend is updated (automatically) to include the smooth lines.

                                                                                                                                                                                                                    25 of 41
Building a plot layer by layer: scales

       g3 <- g2 +
          scale_x_log10() +
          scale_y_log10()

       print(g3)
    Scale transformations happen before the statistics,
    so the models are fitted on log10 values.

                                                         26 of 41
Building a plot layer by layer: facets

       g4 <- g3 +
       facet_wrap(~severity, ncol = 3)
       print(g4)

                                        27 of 41
Building a plot layer by layer: finishing touches

       g5 <- g4 +
          labs(
             x = "IL-6 (pg/mL)",
             y = "CRP (mg/L)",
             colour = "Inflammation severity") +
          theme_minimal() +
          theme(legend.position = "bottom")

                                                   28 of 41
The same plot in base graphics and ggplot2

base graphics                                  ggplot2

   pal <- c("green", "orange", "red",             ggplot(cohort,
                 "purple", "blue")                   aes(il6, crp, colour = severity)) +
                                                     geom_point(alpha = 0.3, size = 1) +
   plot(crp ~ il6, data = cohort,                    scale_x_log10() +
      log = "xy", pch = 16, cex = 0.6,               scale_y_log10() +
      col = adjustcolor(pal[cohort$severity],        labs(x = "IL-6 (pg/mL)",
                0.3),                                   y = "CRP (mg/L)",
      xlab = "IL-6 (pg/mL)",                            colour = "Severity")
      ylab = "CRP (mg/L)")

   legend("bottomright", pch = 16, cex = 0.7,
      col = pal, title = "Severity",
      legend = levels(cohort$severity))

                                                                                          29 of 41
Aesthetic mapping

p <- ggplot(cohort, aes(x = bmi, y = il6)) +  p <- ggplot(cohort, aes(x = bmi, y = il6)) +
        geom_point(aes(colour = sex))                 geom_point(aes(size = age), alpha = 0.3)

Note how alpha is set outside aes(): it is a parameter, not a variable.

                                                                         30 of 41
Be careful where you put parameters!
         p + geom_point(colour = "darkblue")

         # Probably not what you want!
         p + geom_point(aes(colour = "darkblue"))

Inside aes() the string becomes a (constant) variable: default palette plus a legend.              31 of 41

As a rule of thumb, if you want to set a parameter to a single value, do it outside aes(). If you
want to map a variable to an aesthetic, put it inside aes().
Geoms

       df <- data.frame(
          x = c(3, 1, 5),
          y = c(2, 4, 6),
          label = c("a", "b", "c"))

       p <- ggplot(df, aes(x, y, label = label)) +
          geom_xxx()

                                                    32 of 41
Combining geoms

           You can combine multiple geoms in a single plot
           Each geom can have its own mapping and parameters
           The order of the layers matters: later layers are drawn on top of earlier ones

ggplot(cohort,
   aes(x = severity, y = il6)) +

geom_boxplot(outlier.shape = NA) +
geom_jitter(width = 0.1,

                   alpha = 0.2,
                   size = 1) +
scale_y_log10() +
labs(x = "",
       y = "IL-6 (pg/mL)")

outlier.shape = NA removes the points outside the whiskers from the boxplot, so they don't  33 of 41
obscure the jittered points.
Distributions: histograms on a log scale

         library(cowplot) # for plot_grid()

         h1 <- ggplot(cohort, aes(x = crp)) +
            geom_histogram(bins = 50)

         h2 <- h1 + scale_x_log10()

         plot_grid(h1, h2, nrow = 1)

                                               34 of 41
Stats: counts or density

       ggplot(cohort, aes(x = crp)) +
          geom_histogram(
             aes(y = after_stat(density)),
             bins = 50, fill = "grey70") +
          geom_density(colour = "red") +
          scale_x_log10()

    after_stat(density) rescales the bars so the
    histogram and the density curve share an axis.

                                                    35 of 41
Position adjustment

         p <- ggplot(cohort, aes(severity, fill = sex)) +
            guides(x = guide_axis(angle = 45))

         p1 <- p + geom_bar(position = "stack") + ggtitle("stack")
         p2 <- p + geom_bar(position = "dodge") + ggtitle("dodge")
         p3 <- p + geom_bar(position = "fill") + ggtitle("fill")

         plot_grid(p1, p2, p3, nrow = 1)

                                                                    36 of 41
Choosing colours

           About 1 in 12 men has some form of colour vision deficiency: avoid red versus green
           Ordered groups (severity, dose): sequential palette, e.g. viridis
           Unordered groups (sex, treatment): qualitative palette, e.g. Okabe-Ito
           Avoid rainbow(): no natural order, uneven brightness
           Check your figure in greyscale
      Palette viewer (color-blind simulation available): https://paletton.com/

                                                                                                                                                                                                                    37 of 41
Colour palettes in R

> colors() # Shows all the in-built named colors in R

[1] "white"           "aliceblue"               "antiquewhite"

[4] "antiquewhite1"   "antiquewhite2"           "antiquewhite3"

[...]

[652] "yellow"        "yellow1"                        "yellow2"

[655] "yellow3"       "yellow4"                        "yellowgreen"

# Create a custom palette of 5 colours from red to purple
# Colors are represented in hexadecimal RGB format (red, green, blue)
# each component is represented by two hexadecimal digits (00 to FF)
> colorRampPalette(c("red", "purple"))(5)

   [1] "#FF0000" "#E7083C" "#CF1078" "#B718B3" "#A020F0"

> rainbow(7)
   [1] "#FF0000" "#FFDB00" "#49FF00" "#00FF92" "#0092FF" "#4900FF" "#FF00DB"

> library(RColorBrewer)
> brewer.pal(3, "BuGn")

   [1] "#EDF8FB" "#B2E2E2" "#66C2A4" "#238B45"

                                                                              38 of 41
Saving your graph to a file

      Base graphics: open a device, plot, close the device
         # Also, jpeg(), tiff(), pdf(), svg() etc.
         png("crp_il6.png",
                width = 6, height = 4.5,
                units = "in", res = 300)
         plot(crp ~ il6, data = cohort, log = "xy")
         dev.off()

      ggplot2
         ggsave("crp_il6.png", plot = g8,
                    width = 6, height = 4.5, dpi = 300)

      Vector formats (PDF, SVG) for line art; PNG or TIFF for dense scatter plots. Check the journal's size
      and dpi requirements.

                                                                                                                                                                                                                    39 of 41
Base graphics or ggplot2?

base graphics                            ggplot2
    quick exploration                       consistent grammar
    no extra packages                       groups, legends, facets automatic
    full manual control                     easy to restyle
    groups, legends and panels by hand      needs tidy data

Pick one system per figure, and keep a consistent look within a paper/report/thesis.

                                                                                      40 of 41
Exercise

      Using inflammation_cohort.csv:
         1. Plot tnf against il6 in base R. Do you need log axes?
         2. Recreate it in ggplot2, coloured by sex
         3. Compare tnf across severity using only 8 patients per group. Show the points
         4. Export your best figure as a 300 dpi PNG, 6  4 inches
         5. Now try redrawing a misleading chart you have found (paper, news) honestly!

                                                                                                                                                                                                                    41 of 41

