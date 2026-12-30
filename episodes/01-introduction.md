---
title: Introduction
teaching: 10
exercises: 0
---

::::::::::::::::::::::::::::::::::::::: objectives

- Describe OpenRefine’s uses and applications.
- Differentiate data cleaning from data organization.
- Understand that OpenRefine runs locally on your computer and how it compares to spreadsheets and scripting.

::::::::::::::::::::::::::::::::::::::::::::::::::

:::::::::::::::::::::::::::::::::::::::: questions

- What is OpenRefine useful for?
- When should you use OpenRefine instead of a spreadsheet application or a script?

::::::::::::::::::::::::::::::::::::::::::::::::::

::::: instructor

## Please help improve this page

There is an open issue related to this section of the lesson:

- [the Other Resources section needs refinement (#172)][issue-172]

[issue-172]: https://github.com/datacarpentry/openrefine-socialsci/issues/172

Your input on this issue would be much appreciated!

::::::::::::::::

## Motivations for the OpenRefine Lesson

- Data is often very messy. OpenRefine provides a set of tools to allow you to
  identify and amend the messy data.
- It is important to know what you did to your data. Additionally, journals,
  granting agencies, and other institutions are requiring documentation of the
  steps you took when working with your data. With OpenRefine, you can capture
  all actions applied to your raw data and share them with your publication as
  supplemental material.
- All actions are easily reversed in OpenRefine.
- If you save your work it will be to a new file. OpenRefine always uses a copy
  of your data and *does not* modify your original dataset.
- Data cleaning steps often need repeating with multiple files. OpenRefine
  keeps track of all of your actions and allows them to be applied to different datasets.
- Some concepts such as clustering algorithms are quite complex, but OpenRefine
  makes it easy to introduce them, use them, and show their power.

## Data cleaning vs. data organization

When preparing tabular data for analysis, it helps to distinguish between **data organization** and **data cleaning**:

- **Data organization** focuses on how a dataset is structured—for example, combining data from multiple files, reordering columns, moving a table so that headers start in the top-left cell, or splitting and combining values across columns.
- **Data cleaning** focuses on making values within that structure consistent and accurate—for example, correcting typos and spelling variations, normalizing capitalization, standardizing date formats (such as `.`, `/`, or `-` separators), standardizing missing-value indicators, and inspecting outliers.

OpenRefine is primarily designed for exploratory data cleaning, while also supporting common restructuring tasks such as splitting, joining, and reordering columns. In this lesson we clean selected columns of a survey dataset rather than cleaning every column in the file.

## Comparing OpenRefine to spreadsheets and scripts

OpenRefine sits between spreadsheet programs and programming languages: it displays your data in a familiar tabular view like a spreadsheet, while offering repeatable, column-wide transformations similar to a scripting environment.

- **Compared to spreadsheets (such as Excel or LibreOffice Calc)**:
  - OpenRefine is not intended for manual data entry and does not use cell formatting (colors, fonts), formulas, or cell comments to store information; imported spreadsheets should be tabular.
  - Every operation is recorded in an undo/redo history that can be exported and reapplied to other files with the same structure.
  - Edits apply cleanly across an entire column or a filtered subset of rows at once, rather than relying on manual find-and-replace across individual cells.
  - Built-in clustering algorithms detect spelling and punctuation variations automatically, even when you do not know in advance which variants exist in your data.
- **Compared to writing a script (such as in R or Python)**:
  - OpenRefine excels at interactive, exploratory cleaning when you need to inspect values, discover unexpected inconsistencies, and refine steps iteratively.
  - Scripts are a better choice once your cleaning rules are fully known and automated, when datasets exceed what fits comfortably in OpenRefine's memory, or when transformations require custom programmatic logic or statistical models.

## Features

- Open source ([source on GitHub](https://github.com/OpenRefine/OpenRefine)).
- A large growing community, from novice to expert, ready to help. See Getting
  Help section below.
- Works with large-ish datasets (100,000 rows). Can adjust memory allocation to
  accommodate larger datasets.
- OpenRefine always keeps your data private on your own computer until you
  choose to share it. It works by running a small server on your computer and
  using your web browser to interact with it, but your private data never
  leaves your computer unless you want it to.


::: instructor

### Data privacy when using APIs or reconciliation

Most functionality does not require an Internet connection and keeps your data
within the computer.
Some functions, however, like looking up data from URLs or reconciling values
in your dataset with online services, necessarily require that data is sent to
the online services.
While this lesson does not cover these functions, it may be important to know
how data could be shared with outside parties, especially if you work with
sensitive or confidential data.

::::::::::::::

## Before we get started

Note: this is a Java program that runs on your machine (not in the cloud). It
runs inside your browser, but no web connection is needed.

Follow the [Setup](../learners/setup.md) instructions to install OpenRefine.

If after installation and running OpenRefine, it does not automatically open
for you, point your browser at [http://127.0.0.1:3333/](https://127.0.0.1:3333/)
or [http://localhost:3333](https://localhost:3333) to launch the program.



::: instructor

### Zooming hides buttons

OpenRefine is used through its graphical user interface in this lesson.
In classroom settings or in online classes, you probably want to zoom in on the
interface so that text is readable to all.
However, when you zoom in, some controls may fall outside the view.
Dialog windows in OpenRefine cannot be dragged, so the only way to show buttons
that were outside the view is to zoom out again.

If you are planning to teach this lesson to a big room, you may want to check
if the main projector screen or monitor is large enough to show all of the
user interface while having the text large enough that all learners can see it.

::::::::::::::

:::::::::::::::::::::::::::::::::::::::: keypoints

- OpenRefine is a powerful, free, and open source tool that can be used for data cleaning.
- OpenRefine runs locally on your own computer through a web browser, so your data stays private unless you explicitly query online services.
- OpenRefine will automatically track any steps allowing you to backtrack as needed and providing a record of all work done.

::::::::::::::::::::::::::::::::::::::::::::::::::


