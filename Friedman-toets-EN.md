# Friedman test

Deze pagina lezen in het [Nederlands](Friedman-toets).

> **Author:** ir. N. van Geloven  
> [Authorship](Auteurschap-EN)
>
> *This page was translated from the [Dutch-language original](Friedman-toets) using AI and has not been fully reviewed. Where the two differ, the Dutch version takes precedence.*

## Contents

- [When do I use the Friedman test?](#when-do-i-use-the-friedman-test)
- [How do I analyze my patients in whom I measured glucose values at 12 time points?](#how-do-i-analyze-my-patients-in-whom-i-measured-glucose-values-at-12-time-points)
- [Where do I find the Friedman test in SPSS?](#where-do-i-find-the-friedman-test-in-spss)
- [The Friedman test does not work with missing data. What now?](#the-friedman-test-does-not-work-with-missing-data-what-now)
- [References](#references)

The Friedman test is a non-parametric test for comparing a (semi-)continuous variable between more than two [paired](KEUZE-TOETS-EN#do-i-have-paired-or-unpaired-data) groups.

## When do I use the Friedman test?

If you want to test whether the values of a paired, (semi-)continuous variable measured more than twice differ, you can use the Friedman test. For example, if you want to test whether the results of 4 repeated measurements of a patient differ from each other.

It is a simple test for analyzing [herhaalde metingen](Herhaalde-metingen-EN), and thus forms a good alternative to, for example, a [repeated measurements ANOVA](Herhaalde-metingen-EN#repeated-measurements-anova) or [linear mixed model](Herhaalde-metingen-EN#linear-mixed-model) analysis.

Example of the use of the Friedman test:

<table>
<tr>
  <th colspan="6" align="left">Table 2. Procedural characteristics</th>
</tr>
<tr>
  <td align="left">Variable*</td>
  <td align="center">measurement 1</td>
  <td align="center">measurement 2</td>
  <td align="center">measurement 3</td>
  <td align="center">measurement 4</td>
  <td align="center">p-value**</td>
</tr>
<tr>
  <td>glucose</td>
  <td align="center">5.0 [4.7;5.7]</td>
  <td align="center">5.2 [4.4;5.8]</td>
  <td align="center">4.9 [4.5;5.4]</td>
  <td align="center">5.4 [4.9;5.8]</td>
  <td align="center">0.56</td>
</tr>
<tr>
  <td colspan="6" rowspan="2">*Variables are denoted as median [min;max]. **Group differences were tested with the Friedman test.</td>
</tr>
</table>

## How do I analyze my patients in whom I measured glucose values at 12 time points?

*For a small study, we collected glucose values at 12 time points in 9 patients, which we now want to analyze. I am trying to do this with the GLM - repeated measurements procedure in SPSS (repeated measurements ANOVA). Is this correct, and if not, which test is most suitable?*

If you are only interested in whether the glucose values differ across the time points, the GLM approach is not necessary. Especially given the small number of patients, you could, for example, also perform a Friedman test. This is a non-parametric test that (like, for example, the Mann-Whitney U test) is based on the ranks of the data. I quote from the SPSS help function:

"The nonparametric tests for multiple related samples are useful alternatives to a repeated measures analysis of variance. They are especially appropriate for small samples and can be used with nominal or ordinal test variables."

The test examines whether the glucose values at the different time points differ significantly from each other (i.e. do not come from the same distribution). The test says nothing about where the differences lie, nor about whether the values increase or decrease over time.

## Where do I find the Friedman test in SPSS?

You will find this test under Analyze -> Nonparametric Tests -> Legacy Dialogs -> K Related Samples. The data in the SPSS data file must be grouped per patient, as follows:

<table>
<tr>
  <td>patient</td>
  <td>gluc1</td>
  <td>gluc2</td>
  <td>gluc3</td>
  <td>....</td>
  <td>gluc12</td>
</tr>
<tr>
  <td>1</td>
  <td>4.5</td>
  <td>4.7</td>
  <td>4.6</td>
  <td>...</td>
  <td>4.4</td>
</tr>
<tr>
  <td>2</td>
  <td>4.9</td>
  <td>4.6</td>
  <td>5.2</td>
  <td>...</td>
  <td>4.6</td>
</tr>
</table>

You can also find the test via Analyze -> Nonparametric Tests -> Related Samples. The advantage of this route is that SPSS also offers a post-hoc analysis here, allowing you to zoom in, once a difference is found in the overall Friedman test, on between which measurements (groups) the differences occur. There, SPSS applies the Dunn-Bonferroni adjustment for [multiple testing](Multiple-testing-EN). More explanation can be found [here](https://www.sheffield.ac.uk/media/35112/download?attachment).

## The Friedman test does not work with missing data. What now?

It is usually not advisable to use the Friedman test if part of the data is missing. If you want to test whether the values of a paired, (semi-)continuous variable measured more than twice differ, and there are missing values, you can use the Skillings–Mack test [<a href="#ref-Chatfield2009">1</a>]. A condition for this, however, is that the data were collected using an incomplete block design, or are [missing completely at random](Missing-values-EN). You can calculate the value of the Skillings–Mack test using the *skilmack* command in Stata and the *Skillings.Mack* package in R. This test has not yet been implemented in SPSS (versions 28 and lower).

## References

<ol>
<li><a id="ref-Chatfield2009"></a>Chatfield M, Mander A. <a href="http://www.ncbi.nlm.nih.gov/pmc/articles/PMC2761045/">The Skillings–Mack test (Friedman test when there are missing data)</a>. <em>Stata J</em>. 2009 April 1; 9(2): 299–305.</li>
</ol>

Back to [OVERZICHT](Overzicht-EN) for an overview of all statistical topics on this wiki.

Back to [KEUZE TOETS](KEUZE-TOETS-EN) for help in finding a suitable test or analysis.
