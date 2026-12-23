# Week 9 — R Markdown


---

来源提取文件：`ADS2_Lec_1.9_R_Markdown_WanluLiu.txt`

APPLIED DATA SCIENCE 2

R Markdown

Sharing analysis through
reproducible reports

Wanlu Liu

wanluliu@intl.zju.edu.cn
Applied Data Science 2  Week 9  9 November 2026
Why What How So what

Original lecture materials: Dmytro Shytikov        01
R MARKDOWN                                  02

Today's questions                           What

01                                          What should we share, and how can markup
                                            help?
Why

Why share data and analysis code?

03                                          04

How                                         So what

How does the R Markdown workflow produce a  What do updates and important features enable?
report?

Today's goal: recognise, generate and update a small R Markdown report.

Wanlu Liu  wanluliu@intl.zju.edu.cn                                                  02
WHY

A result needs an explanation

How can someone else understand, rerun and
update your analysis?

 Can a colleague understand your figure?
 Can they see how you produced it?
 Can they update it when new data arrive?

Wanlu Liu  wanluliu@intl.zju.edu.cn        03
WHY

Why share research data?

 Combine measurements across a team               The recipient needs the
 Get help with an analysis                        evidence and enough context to
 Allow others to examine and reuse the            use it.

   evidence                                        Think about a collaborator who was absent when the
 Provide data for collaborators, clients, or the  measurements were collected.

   public

Wanlu Liu  wanluliu@intl.zju.edu.cn               04
WHY

Why share analysis code?

 Show the steps between data and results       Code records the steps
                                                between the data and the result.
 Help collaborators repeat or extend the
   analysis                                     Your future self is also a collaborator.

 Preserve continuity for your future self and
   your team

 Allow others to inspect and discuss your
   methods

Wanlu Liu  wanluliu@intl.zju.edu.cn            05
WHAT

What would you send?

A collaborator asks to check your
cell adhesion analysis.

What files and explanations would you send?

Take 20 seconds to think, then suggest one item.

Wanlu Liu  wanluliu@intl.zju.edu.cn              Cell adhesion example from the original lecture

                                                                                                                                                                                    06
WHAT

Raw data and tidy data

Raw describes the recording stage                             An analysis table still needs variable definitions and processing instructions.
Preserve the measurements as originally
recorded.                                                                                                                                                                                       07
Tidy describes the table structure
Each column is a variable. Each row is an
observation.

Raw and tidy describe different properties; original records
can already be tidy.

Wanlu Liu  wanluliu@intl.zju.edu.cn
WHAT

Documentation gives data meaning

 Variable names and units

 Experimental design and observation
   identifiers

 Choices made when summarising
   measurements

 Enough context for someone else to interpret
   the values

Wanlu Liu  wanluliu@intl.zju.edu.cn            Documentation should explain how to interpret the measurements.

                                                                                                                                                                                  08
WHAT

Processing instructions connect the pieces

01                                         02

Raw measurements                           Processing and tidying steps

Preserve the original records.             Record the operations and the reasons for them.

03                                         04

Analysis-ready data                        Analysis and reported results

Define variables, units and observations.  Keep the calculations linked to the findings.

Precise processing instructions, ideally code, connect each stage.

Wanlu Liu  wanluliu@intl.zju.edu.cn                                                        09
WHAT

But how to share?

How can we combine a readable          Readers need a clear explanation of the
report with executable analysis?         findings.

                                       Collaborators need the data and executable
                                         steps.

                                       The report should stay consistent when the
                                         analysis changes.

Wanlu Liu  wanluliu@intl.zju.edu.cn  10
WHAT

Possible options

Option  Useful for                                      What still needs attention

Data and scripts Inspecting and repeating the analysis  Explaining the result as a coherent report
                                                        Keeping manually inserted results up to date
Word    Familiar editing and report writing             Providing source files for rerunning
                                                        Connecting the output to its analysis source
PDF     A stable reading copy

HTML    Browser access and linked content

R Markdown can generate the reading copy from a source containing text and analysis code.

Wanlu Liu  wanluliu@intl.zju.edu.cn                                                                  11
WHAT

Content and style

 Write the content and document structure in a
   source file.

 Use a template or output settings to control
   presentation.

 Generate the final document in the required
   format.

The source describes content and structure. Output settings
control much of the final appearance.

                                                             Content and style: the distinction used in the original lecture.

Wanlu Liu  wanluliu@intl.zju.edu.cn                                                                                           12
WHAT

Markup languages

 Markup adds information about structure to        A heading written as markup
   plain text.
                                                       <h1>Stopping distance</h1>
 A heading, emphasis or link uses a
   recognisable notation.                           The renderer recognises the heading tags.

 A renderer interprets that notation for display.  The displayed heading

 HTML and Markdown use different markup            Stopping distance
   conventions.

Wanlu Liu  wanluliu@intl.zju.edu.cn                                                           13
WHAT

The same text in HTML and Markdown

HTML                                                     Markdown

   <h2>Stopping distance</h2>                               ## Stopping distance
   <p>We examine                                            We examine **speed**.
   <strong>speed</strong>.</p>                              - Inspect the data
   <ul>                                                     - Draw a figure

       <li>Inspect the data</li>                         Simple punctuation describes the same structure.
       <li>Draw a figure</li>
   </ul>

Tags identify headings, paragraphs, emphasis and lists.

Wanlu Liu  wanluliu@intl.zju.edu.cn                                                                       14
WHAT

Markdown adds structure to plain text

# Stopping distance                            Headings organise the report
                                               Simple marks indicate emphasis and
We examine **speed** and stopping distance.
                                                 links
- Inspect the data                             The source remains readable as text
- Draw a figure
- Explain the result

[R Markdown](https://rmarkdown.rstudio.com/)

Wanlu Liu  wanluliu@intl.zju.edu.cn          15
WHAT

Markdown in a nutshell

 A plain-text source with simple document       Conversion tools and output dependencies connect a Markdown source to
   structure.                                    these formats.

 Readable while writing and straightforward to                                                                                                                                16
   share.

 Conversion tools can produce different output
   formats.

 R Markdown adds executable chunks and
   generated results.

Wanlu Liu  wanluliu@intl.zju.edu.cn
WHAT

Markdown and R Markdown

Markdown                                       R Markdown
Plain text with marks for headings, emphasis,  A document workflow that can execute code
lists and links.                               and insert its results.

   # A heading                                    ```{r data-summary}
                                                  summary(analysis_data)
   Some **important** text.                       ```
A displayed code listing is still text.
                                               Outputs can include HTML, Word and PDF.

Wanlu Liu  wanluliu@intl.zju.edu.cn                                                      17
WHAT

A report and its supporting files

Material                              What it gives the recipient

Rendered report                       A readable explanation of the findings

Data and documentation The evidence and its meaning

Analysis code                         The operations used to obtain the results

R Markdown source                     Explanations and executable code in one document

When data change, manually copied figures and typed results can become inconsistent.

Wanlu Liu  wanluliu@intl.zju.edu.cn                                                    18
HOW

The report we will create

 A question and explanation                             Stopping distance report
 A summary and figure generated by R
 Calculated values inside sentences                     Speed  10 mph
 One source document that can be
                                                         44 observations
   regenerated                                           Mean stopping distance: 47.39 feet

Data: R's built-in cars dataset. Speed in mph, stopping
distance in feet.

Download the complete .Rmd example

Wanlu Liu  wanluliu@intl.zju.edu.cn                                                         19
HOW

R Markdown's workflow

knitr executes the code. Pandoc converts the document.
A LaTeX-based PDF route also needs a TeX installation.

Wanlu Liu  wanluliu@intl.zju.edu.cn                    20
HOW

Create an R Markdown file

 In RStudio: File, New File, R Markdown
 Enter a title and choose HTML output
 Save the file in your project folder
 Keep related source files and data organised

   together

You need R, the rmarkdown package and a rendering setup.
RStudio bundles Pandoc.

                                                          File > New File > R Markdown  choose HTML for the first report.

Wanlu Liu  wanluliu@intl.zju.edu.cn                                                                                        21
HOW

Three parts of an .Rmd file

---                                          1. YAML header
title: "Stopping distance report"
output: html_document                        Title and output settings.
---
                                             2. Markdown text
## Question
How does stopping distance vary with speed?  Question, method and interpretation.

```{r data-filter}                           3. R code chunks
min_speed <- 10
analysis_data <- subset(cars, speed >=       Prepare data and perform calculations.
min_speed)
```

Wanlu Liu  wanluliu@intl.zju.edu.cn                                                 22
HOW                                    The header starts and ends with ---
                                       Title and author describe the
The YAML header
                                         document
   ---                                 output selects the rendered format
   title: "Stopping distance report"   Keep the first report's settings simple
   author: "Wanlu Liu"
   output: html_document                                                                                                                          23
   ---

Wanlu Liu  wanluliu@intl.zju.edu.cn
HOW

Write the explanation as Markdown

## Question                                    State what the data contain
                                               Explain what each analysis step does
How does stopping distance vary with speed?    Use headings to guide the reader
                                               Keep interpretation beside the
The cars data record speed in **mph**
and stopping distance in **feet**.               relevant output

## Interpretation

Within these observations, stopping distance
generally increases with speed.

Wanlu Liu  wanluliu@intl.zju.edu.cn          24
HOW

Displayed code and executable code

Displayed code                                  Executable code chunk

   ```r                                            ```{r data-summary}
   summary(analysis_data)                          summary(analysis_data)
   ```                                             ```

Shows a code listing. This block does not run.  Runs during Knit and can insert its output.

The braces around r identify an executable R chunk.

Wanlu Liu  wanluliu@intl.zju.edu.cn                                                         25
HOW

Generate a summary and a figure

```{r data-summary}                           Use the analysis_data object created
summary(analysis_data)                          earlier
```
                                              Knit inserts the summary as text
```{r stopping-distance-plot}                   output
plot(dist ~ speed, data = analysis_data,
                                              R generates the scatterplot
         xlab = "Speed (mph)",
         ylab = "Stopping distance (feet)",   Label the axes with variables and
         pch = 19)                              units
```

Wanlu Liu  wanluliu@intl.zju.edu.cn         26
HOW

Put calculated values into sentences

   The selected data contain
   `r nrow(analysis_data)` observations.

   The mean stopping distance is
   `r round(mean(analysis_data$dist), 2)` feet.

   Rendered sentence
   The selected data contain 44 observations.
   The mean stopping distance is 47.39 feet.

Wanlu Liu  wanluliu@intl.zju.edu.cn             27
HOW

Three useful chunk options

Chunk setting                         Run the code?  Show code?                             Show output?

echo=FALSE                            Yes            No                                     Yes

eval=FALSE                            No             Yes                                    No new output

include=FALSE                         Yes            No                                     No

Each row changes one option and assumes the other display settings stay at their defaults.

Check your understanding: does echo=FALSE stop the code running?

Wanlu Liu  wanluliu@intl.zju.edu.cn                                                                       28
HOW

Knit the report

 Save the source document
 Click Knit
 Watch the code chunks execute
 Open the generated report and inspect the

   result

Knit normally starts a fresh R session. Put data
preparation and required package loading inside the
document.

                                                     Run the whole document, then inspect the generated report.

Wanlu Liu  wanluliu@intl.zju.edu.cn                                                                             29
SO WHAT

Change the data, regenerate the report

   min_speed <- 10 # change to 15
   analysis_data <- subset(cars, speed >= min_speed)

Speed  10 mph                         Speed  15 mph

44 observations                       27 observations
Mean stopping distance: 47.39 feet    Mean stopping distance: 56.81 feet

Wanlu Liu  wanluliu@intl.zju.edu.cn                                      30
SO WHAT

Important features

01                                                     02

Control report output                                  Choose an editing view

Control the report: figure files, dimensions and code  Choose an editing view: source or visual mode.
visibility.

03                                                     04

Use other code engines                                 Extend document publishing

Extend computation: code engines beyond R.             Extend publishing: Pandoc, citations,
                                                       cross-references and LaTeX.

Wanlu Liu  wanluliu@intl.zju.edu.cn                                                                   31
SO WHAT

Exporting figures

Standard R code                                                   R Markdown chunk options

   png("images/cars.png", units="in",                                ```{r cars-figure, fig.width=5,
           width=5, height=4, res=300)                               fig.height=4, dpi=300}
                                                                     plot(dist ~ speed, data=analysis_data,
   plot(dist ~ speed, data=analysis_data,
             xlab="Speed (mph)",                                               xlab="Speed (mph)",
             ylab="Stopping distance (feet)")                                  ylab="Stopping distance (feet)")
                                                                     ```
   dev.off()

Open a graphics device, draw the plot, then close it. The folder  Add fig.path="images/" and fig.ext="png" to control
must exist.                                                       exported files; fig.cap supplies a caption.

                                                                  Figure width and height use inches.

Wanlu Liu  wanluliu@intl.zju.edu.cn                                                                                   32
SO WHAT

Source and visual editing

Source mode shows Markdown and chunk syntax.  Visual mode provides a formatted editing interface.

Both edit the source. Check the knitted output whichever mode you use.

Wanlu Liu  wanluliu@intl.zju.edu.cn                                                               33
SO WHAT                                       Examples

Not just R                                    R  Python  SQL
                                              Bash  Julia
Inspect the registered engines
                                              Other engines need the relevant software
   sort(names(knitr::knit_engines$get()))     and configuration.
The list depends on your knitr installation.
                                                                                                                                                           34
Wanlu Liu  wanluliu@intl.zju.edu.cn
SO WHAT

RStudio's hidden tools

EXECUTE                               CONVERT                         PDF ROUTE

knitr                                 Pandoc                          LaTeX

Runs the chunks and gathers           Converts the document into the  A LaTeX-based PDF output
their output with the text.           requested format.               needs an installed TeX
                                                                      distribution.

RStudio bundles Pandoc. A LaTeX installation is a separate requirement.

Wanlu Liu  wanluliu@intl.zju.edu.cn                                                            35
SO WHAT

Pandoc

pandoc --version                               Converts between many document
                                                 formats
# Example: convert an existing Markdown file
pandoc report.md -o report.docx                Uses templates and options to control
                                                 output

                                               Supports filters for additional document
                                                 processing

                                               Works on the document after the analysis
                                                 has run

Wanlu Liu  wanluliu@intl.zju.edu.cn          36
SO WHAT

Cross-referencing in R Markdown

---                                               Bibliography citations
output:
                                                  Citation keys identify records in a bibliography file.
   html_document:
       pandoc_args: ["--filter=pandoc-crossref"]  Figure references

bibliography: "references.bib"                    This example needs pandoc-crossref installed
---                                               and available on the system path.

A citation appears here [@reference_key].         The figure and bibliography files must also exist.
                                                  Other supported workflows include bookdown.
See [Figure @fig:cars].
![Stopping distance](images/cars.png){#fig:cars}

Wanlu Liu  wanluliu@intl.zju.edu.cn              37
SO WHAT

R Markdown and LaTeX

 LaTeX is a document preparation system             Mathematical notation

 It supports structured documents and mathematical     $y = \alpha + \beta x$
   notation
                                                     y =  + x
 R Markdown can use a LaTeX-based route to PDF
                                                     A LaTeX-based PDF output requires a LaTeX installation.
 Advanced layout requires additional syntax and     TinyTeX is one recommended option.
   configuration

Wanlu Liu  wanluliu@intl.zju.edu.cn                 38
SO WHAT

Sharing a report that others can use

Send for reading                       Send for rerunning

The rendered HTML, PDF or Word report  The .Rmd source

Definitions, units and interpretation  Required data and supporting files

A clear account of analysis choices    Package requirements and instructions

A reusable analysis needs the source, data and enough context to run it.

Wanlu Liu  wanluliu@intl.zju.edu.cn                                          39
SO WHAT

What can you now explain?

01 Why share data and analysis code?
02 What information belongs with the results?
03 What are the three parts of an .Rmd file?
04 What happens when you click Knit?
05 How do you keep the report consistent after a change?

Wanlu Liu  wanluliu@intl.zju.edu.cn                      40
SO WHAT

               Thank you for your attention!

Wanlu Liu  wanluliu@intl.zju.edu.cn          41
OPTIONAL EXTENSION

An extended YAML header

---                                                  A header can specify templates and
title: "R Markdown"                                    presentation settings
output:
                                                     Bibliography and citation styles can be
   powerpoint_presentation:                            configured here
       reference_doc: "templates/my-template.pptx"
       slide_level: 2                                Use project-relative paths for files that
                                                       travel with the project
bibliography: "references.bib"
csl: "styles/elsevier-harvard.csl"
---

Wanlu Liu  wanluliu@intl.zju.edu.cn                                                             A1
OPTIONAL EXTENSION

Further reading and optional extensions

Optional topics                                 Reading and documentation

 R Notebooks and interactive report workflows   R Markdown: The Definitive Guide
 bookdown and cross-referencing                 R Markdown lessons
 Advanced Pandoc options and filters            bookdown
 LaTeX-based publishing                         Pandoc manual
 Quarto                                         Quarto documentation
                                                 The Leek group guide to data sharing

Wanlu Liu  wanluliu@intl.zju.edu.cn                                                    A2

