## Spreadsheets

You can do the spreadsheet exercises on any spreadsheet application you like. The recommendation here is Google Docs. Other possibilities: LibreOffice, Microsoft Office, Apple Numbers.

The spreadsheet functions are mostly the same in different programs, so you can make use of any tutorial for OpenOffice/Excel you may find on the internet even if you’re using Google Docs (and vice versa).

Materials

- Google: http://docs.google.com/support/
- OpenOffice: http://wiki.services.openoffice.org/wiki/Documentation
- LibreOffice: http://www.libreoffice.org/get-help/documentation/
- Collection of tips: http://openoffice.blogs.com/

The [list of functions](https://support.google.com/docs/table/25273) in Google Docs might be useful to have open all the way through.

# [table-warmup]

Referencing and copying cell contents.

**Open Google Docs** (or any other spreadsheet app you chose). Create a new spreadsheet document. Warm up with the following operations. If you know all this stuff already, you can skip this bit (very useful practice if you’re rusty though!).

1. In cell A1, type in the number 1, and below it in cell A2, the number 2..
2. Select cell A2. Click with the mouse on the little cross in the bottom right-hand corner of the cell (the handle) and drag downwards to about cell A10. What is copied?
3. Select cells A1-A2. Click on the same handle and drag down to A10. What’s copied this time round?
4. In cell B1, type in 1, and in cell B2 ,type in the formula "=B1+1". Drag down from the handle of B2, to cell B10. What gets copied?
5. Select row 5 (the entire row five, that is) by clicking on the row number. Empty out the entire row by pressing the del-button (delete) What happens? Why?
6. In cell A12, type in the formula "=sum(A1:A11)". Embolden the cell with ctrl-b. Copy into the cell next to it, B12. You can copy either with the handle or the clipboard, the result is the same.
7. In cell C1, type in the formula "=B1/B$12". Change the format of the cell to percent. Copy (drag from handle) down to cell C12.
8. Add a column between columns A and B. Copy the cells D1:D12 into the cells B1:B12 of the new column.
9. **You’re ready for some tougher tasks!**

Spreadsheet formulas always have the equal-sign (=) at the beginning. In your formulas you can refer to other cells: B2 (a single cell), B2:B10 (a one-dimensional table), B2:D10 (a two-dimensional table).

References are relative by default: if you copy a formula into the next cell along, the reference will grow accordingly by one. Absolute references are available with the dollar sign ($): $B2 (column B will not be changed when you copy the formula), B$2 (the row 2 won’t be changed) or $B$2.

# [table-bloodmoney 1/4]

Matti and Sampe have been on an adventure in Berlin. Have a look at the list of bloodmoney of the two lads, copied from a notebook:

| What? | Matti-Sampe |
| ----- | ----------: |
| ab-ticket | 2,1 |
| Wombats beer | -2,8 |
| Sushi | 9 |
| 8mm tequila | -2 |
| Yesterday | 2,8 |
| Taxi | -4,5 |
| Breakfast | 11,5 |
| Inflatable octo | -7,5 |
| | |
| Sample to pay | **4,30 €** |

In the list the enjoyments paid for by Matti are in the plusses, and Sampe’s are in the minuses. If you assume each of the boys enjoyed the entertainment equally (fifty-fifty shares), you can calculate the balance with the formula `sum(shoppings)/2`.

Expand the list to include the balances for three or four peeps! Now the two-dimensional positive/negative -balances won’t do any more. You’ll need additional calculation logic.

In the Google Spreadsheet document you created before, add a new sheet with the button in the bottom bar. Copy the above list into it. The What-column is all you need at this point.

# [table-bloodmoney 2/4]

Put Sampe in his own column. Include a third and fourth person as well (name them after your imaginary friends).

1. **Delete all numbers from your table.** 
2. Add the following two:
	- For Matti (column B) ab-ticket "2".
	- For Sampe (column C) wombats beer  "2".
3. Where the sum "4,30 €" was in column B, type in the formula "=sum(B2:B10)". This should now read 2.
4. Copy the formula into the columns for the other people (by dragging from the little cross in the bottom right-hand corner). The cells should now read 2 2 0 0.

# [table-bloodmoney 3/4]

Add the following formulas:

1. How much was paid altogether (the sum of all the people). The result should be 4 (for now).
2. The total sum divided by the number of people (the "mean payoff" value). The result should be 1.

*OBS: since the mean value is only in one cell, you must refer to it with an absolute reference, so that the formula for how much each person should pay can be copied for the other persons automatically. If your mean value is in the cell F12, the absolute reference to it is $F$12.*

# [table-bloodmoney 4/4]

You’ve got it now: the deficit/surplus for each person is exactly how much the sum they paid differs from the mean value.

For each person, add a formula “to pay”, which gives the difference between their sum and the mean value. Your table should look rather like this:

| What?           | Matti | Sampe | Eero  | Peke  |       |
| --------------- | ----: | ----: | ----: | ----: | ----: |
| ab-ticket       | 2     |       |       |       |       |
| Wombats beer    |       | 2     |       |       |       |
| Sushi           |       |       |       |       |       |
| 8mm tequila     |       |       |       |       |       |
| Yesterday       |       |       |       |       |       |
| Taxi            |       |       |       |       |       |
| Hostel          |       |       |       |       |       |
| Breakfast       |       |       |       |       |       |
| Inflatable octo |       |       |       |       |       |
| **TOT**         | **2** | **2** | **0** | **0** | **4** |
| /4              |       |       |       |       | 1     |
| to pay          | -1    | -1    | 1     | 1     |       |

Now (and only now) you can start adding more numbers into your table. Always check, after you’ve added a figure, that your formulas work correctly. Make especially sure that the sum of the figures on the row “to pay” is zero (0)!

**All done!** This table makes no recommendation as to whom each person should pay their debts to. A possible procedure could be that each person who owes money pays their debts into a common pile, and each person who is owed money then takes their due. This table also assumes that each person participated equally in all purchases, which probably isn’t true in the case of all the fun stuff they did.

# [table-studyplan 1/4]

We’ll be doing a little study-plan/history. Should look something like the following. Below we have the courses Computing Tools for CS studies and TVT-driver’s licence completed in Autumn 2014, and the course Introduction to CS completed in Spring 2015.

| course          |        | credits      | x | Autumn 2014 | Spring 2015 | Summer 2015 | ... |
|-----------------|-------:|-------------:|--:|:-----------:|:-----------:|:-----------:|-----|
| Computing tools |        | 1            | 1 | x           |             |             |     |
| TVT-licence     |        | 3            | 1 | x           |             |             |     |
| Intro to CS     |        | 5            | 1 |             | x           |             |     |
| Basic Java      |        | 5            | 0 |             |             |             |     |
| Advanced Java   |        | 5            | 0 |             |             |             |     |
| ...             |        | 0            | 0 |             |             |             |     |
| **TOTAL (op)**  | **10** | **/19**      | 3 | **4**       | **6**       | **0**       |     |

Add a new sheet to the spreadsheet you created before. Insert/copy what’s above.

Some columns will be too wide, so adjust them (by dragging) to the right width. At least the columns “credits” and “x” will never contain anything more than three characters per cell.

# [table-studyplan 2/4]

In the column x (between the columns credits and Autumn 2014) type in a formula which counts how many times that course was taken, that is, how many x’s there are in the columns to the right of it. The function [counta](https://wiki.openoffice.org/wiki/Documentation/How_Tos/Conditional_Counting_and_Summation) is the solution (you can count up also other letters/numbers in addition to x, as long as you don’t count empty cells). In practice the cells in column x should always have either the value 0, or 1.

Change the background colour of the entire column x to light grey, as it is by nature an auxiliary column.

# [table-studyplan 3/4]

In the row TOTAL, type in formulas that calculate the following:

1. In the column credits you should have a slash “/” and the sum of all the credits of the courses in the list (totalling 300 if you went crazy and added all your courses into the table). You can use the &-sign to combine things:: ‘="/" & SUM(…)’.
2. In the column x the sum of all courses completed.
3. In the columns Autumn-Spring-Summer you should have the sum of all the x’s in the column (you may notice this is the same thing as in the previous task, but in vertical direction).
4. In the column to the left of the credits-column (add a new column if there isn’t an empty one present) you should calculate the total sum of the credits of the completed courses. Getting a bit tough! Cf. the function [sumif](https://wiki.openoffice.org/wiki/Documentation/How_Tos/Conditional_Counting_and_Summation).
	- Make it so that the total credits is correct in the situation, when a course is redone, and a new "x" is marked for that course.

# [table-studyplan 4/4]

In fact, in the columns Autumn-Spring-Summer, where above, on the row TOTAL, we calculated the sum of x’s in the columns (meaning how many courses were taken in the semester), it would be more interesting to know how many credits were collected in that period.

Change the functions on the TOTAL-row in the columns Autumn-Spring-Summer so that they show the number of credits completed in each semester. The same sumif-function, as was used to count the total collected credits, will work, but for you to be able to copy the formula into multiple cells (in future semesters also), you will need an absolute reference to the cell in the credits-column.

**HC MEGABONUS.** It might be possible to make also this per-semester credits don't count for redone courses. Let us know if you do! [One exercise point awarded!]

## LaTeX

For those thoroughly fed up with Microsoft Word and other conventional word processors, there is also another option: LaTeX. If HTML is the way coders create web pages, LaTeX is the way computer scientists (and all other respectful natural scientists as well) create documents.

It’s especially good for writing for maths, but it is very easy to implement the basic features in scientific writing style: automatic page numbers, index, front page and bibliography. There are very simple commands in LaTeX for all of these, so you don’t have to do much thinking at all.

To even things out, some things are considerably harder to do with LaTeX. For example, exact positioning of images takes some practice, and all the finesses of the language can’t be learnt in one night.

A good reference source on the topic is this [longish introduction to the use of LaTeX](http://tobi.oetiker.ch/lshort/lshort.pdf). The LaTeX tutorials in [Wikibooks](http://en.wikibooks.org/wiki/LaTeX) are also good for learning the basics, and as a reference.

LaTeX comes pre-installed in the Ubuntu workstations at the department, and you can get it for Windows/OS X as well: http://www.latex-project.org/ftp.html

Also you should try lovely https://www.writelatex.com/ online.

# [latex-template]

In your home directory (preferably in a new directory) create a file called mine.tex. Into this file copy the following LaTeX-template.

```latex
\documentclass[a4paper, 12pt, english]{article}

\usepackage{babel}

\usepackage[utf8]{inputenc}

\usepackage[T1]{fontenc}

\title{\LaTeX-example}

\author{Tessa Trademark}

\date{21.9.2011}

\begin{document}

 \maketitle

 \LaTeX{} is a \textbf{document preparation system} built on the \TeX{}-typesetting program. It will automatically take care of e.g. line wrapping and pagination, positioning of images and tables, cross-referencing, and indexing. \LaTeX{} is especially well-suited for presenting and publishing \textit{mathematical} material:

 % This is a comment, and will not be visible in the final document

\end{document}
```

After this convert your document into a pdf-file by executing the following in Terminal:

`pdflatex mine.tex`

The compiler will print out a lot of different kinds of information. If the conversion was successful, in your directory there should now be a file called mine.pdf, which looks rather like the original .tex file (without the markup commands).

# [latex-section]

Add more text into the document and create sections with the command `\section`. The command can take a header as a parameter, as follows:

```latex
\section{Introduction}
```

Add an index into your document by adding the command `\tableofcontents` straight after the command `\maketitle`. If you’d like to have your index on a separate page, you can include the command `\newpage`.

Convert your document again. You may have to convert it twice before the index gets updated. LaTeX is a bit slow in this regard.

# [latex-math]

Add [mathematical formulas](http://en.wikibooks.org/wiki/LaTeX/Mathematics) into your document. For instance the [Quadratic Formula](http://en.wikipedia.org/wiki/Quadratic_equation#Quadratic_formula). For the mathematics bit to work correctly, you should add a new command at the beginning of the document: `\usepackage{amsmath}`

This command enables the LaTeX-components required to display basic mathematical expressions. After including the command you can write mathematical formulas either within normal text with the \( -and \) -commands:

```latex
Ordinary text and the equation \( y = x^2 \), describing a parabola.
```

or on its own line, with the commands \[ and \]: `\[ E = mc^2 \]`

# [latex-graphicx]

Add some [images](http://en.wikibooks.org/wiki/LaTeX/Importing_Graphics) to your document. Using and positioning images is a tad more difficult with LaTeX. You can get started by enabling the usepackage graphicx.

After including the package you can use the command `\includegraphics{filename}` to include an image file in your document. The filename must be without the filename extension. LaTeX then knows to look for image files, at least in the formats jpg, png and pdf. Try adding [captions and setting your images to float](http://en.wikibooks.org/wiki/LaTeX/Floats,_Figures_and_Captions).

# [Feedback]

Give out [course feedback](https://ilmo.cs.helsinki.fi/kurssit/servlet/Valinta?kieli=en)!!  You’ll get an exercise point!

End of exercises, have fun 🐱 🐱 🐱

Checkpoint

Last week we had a couple of risky exercises. It is possible that you have abandoned cronjobs running around paja computers & some shady unprotected ssh keys in your home dir. Or maybe your .htaccess file has slipped into the wrong dir and prevents the world from seeing your website. Let us get these fixed.

        

1. Check that you have applied a passphrase to your ssh key.
2. Check that you have no cronjobs running.
3. Check that your home dir is not gigantic due to the wget-images script. If you have large files / directories that are not useful to you, delete them all.

I will publish a checklist for the marked exercise points after the last deadline, so stay tuned to the course blog.

 ♥ ♥ ♥ ♥ Have a very lovely autumn and cheers for your other ongoing studies! ♥ ♥ ♥ ♥