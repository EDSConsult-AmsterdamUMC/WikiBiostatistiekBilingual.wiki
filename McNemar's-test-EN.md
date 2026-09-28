# McNemar's test

Deze pagina lezen in het [Nederlands](McNemar-toets).

> **Author:** dr. ir. N. van Geloven  
> [Authorship](Authorship-EN)
>
> *This page was translated from the [Dutch-language original](McNemar-toets) using AI and has not been fully reviewed. Where the two differ, the Dutch version takes precedence.*

## Contents

- [When do I use McNemar's test?](#when-do-i-use-mcnemars-test)
- [Can I use McNemar's test to compare the sensitivity and specificity of two tests performed on the same patients?](#can-i-use-mcnemars-test-to-compare-the-sensitivity-and-specificity-of-two-tests-performed-on-the-same-patients)
- [Can I still use McNemar's test if there is a 0 in my 2x2 table?](#can-i-still-use-mcnemars-test-if-there-is-a-0-in-my-2x2-table)
- [Where do I find McNemar's test in SPSS?](#where-do-i-find-mcnemars-test-in-spss)
- [References](#references)

McNemar's test is a test for comparing [paired](Choosing-the-right-test-EN#do-i-have-paired-or-unpaired-data) proportions. For example, when comparing a before and an after measurement. The test is also known as McNemar's test of symmetry or the McNemar symmetry chi-square test, because it examines whether the cells of the 2x2 table are symmetrically distributed.

If the two measurements are not paired (but determined in different groups of patients), the [Chi-square test](Chi-square-test-EN) or [Fisher's exact test](Fisher's-exact-test-EN) is used to compare proportions.

## When do I use McNemar's test?

If you want to test whether the values of two paired proportions, each measured twice, differ from each other, you can use McNemar's test. For example, if you want to test whether two diagnostic methods give a certain diagnosis equally often.

Suppose we compare whether the diagnosis of "ligament injury" after a bruised ankle based on physical examination gives the same result as when the presence of a ligament injury is determined using ultrasound. For 200 bruised ankles, the diagnosis of ligament injury present or absent was determined based on physical examination and, independently, based on ultrasound. This yields the following table:

<table>
<tr>
  <td></td>
  <td></td>
  <td colspan="2" align="center">Physical examination</td>
</tr>
<tr>
  <td align="left"></td>
  <td align="center"></td>
  <td width="120" align="center">ligament injury present</td>
  <td width="120" align="center">no ligament injury</td>
</tr>
<tr>
  <td rowspan="2" align="center">Ultrasound</td>
  <td align="center">ligament injury present</td>
  <td align="center">150</td>
  <td align="center">11</td>
</tr>
<tr>
  <td align="center">no ligament injury</td>
  <td align="center">9</td>
  <td align="center">30</td>
</tr>
</table>

In this case, the proportions 161/200 and 159/200 are very similar, and McNemar's test concludes that both methods indicate ligament injury equally often (p=0.64).

## Can I use McNemar's test to compare the sensitivity and specificity of two tests performed on the same patients?

*I have a question about comparing the [sensitivity and specificity](Diagnostic-research-EN#what-is-meant-by-sensitivity-and-specificity) of different diagnostic modalities. The researcher in question determined the sensitivity and specificity of 2 different modalities in the same patients. Is it possible to compare these statistically in order to conclude that one modality is better than the other? If so, can this be done with simple McNemar tests, or do we need to do something else?*

Yes, if you select everyone who is positive according to the gold standard, you can perform a McNemar test to see whether one of the two modalities gives more 'true positives'. Likewise, you can select everyone who is negative according to the gold standard and then use a McNemar test to see whether one of the two modalities gives more 'true negatives'.

## Can I still use McNemar's test if there is a 0 in my 2x2 table?

*I would like to ask a question about comparing two measurements in paired data (this concerns very small patient numbers, which unfortunately cannot be improved given the rarity of the disease). In the first measurement, 5 of 12 patients reach the normal values; in the second measurement, 0/12 do. Can I do any statistics on this at all, e.g. a McNemar test? Or are the numbers simply too small? A 2x2 table looks like this:*

<table>
<tr>
  <td></td>
  <td></td>
  <td colspan="2" align="center">Measurement 2</td>
</tr>
<tr>
  <td align="left"></td>
  <td align="center"></td>
  <td width="120" align="center">yes</td>
  <td width="120" align="center">no</td>
</tr>
<tr>
  <td rowspan="2" align="center">Measurement 1</td>
  <td align="center">yes</td>
  <td align="center">0</td>
  <td align="center">5</td>
</tr>
<tr>
  <td align="center">no</td>
  <td align="center">0</td>
  <td align="center">7</td>
</tr>
</table>

To perform a statistically valid test on this, you could use the exact version of McNemar's test. See also this [website](http://cran.r-project.org/web/packages/exact2x2/vignettes/exactMcNemar.pdf) on the possibilities for this, implemented in [R](Statistical-software-EN) [package exact2x2](http://cran.r-project.org/web/packages/exact2x2/exact2x2.pdf).

## Where do I find McNemar's test in SPSS?

You will find McNemar's test in SPSS 16 under Analyze -> Nonparametric Tests -> Legacy Dialogs -> 2 Related Samples. Check McNemar under Test Type (Wilcoxon can be unchecked).

## References

-

---

Finished reading? You can go to the [Overview](Overview-EN) of all topics, or to [Choosing a test](Choosing-the-right-test-EN) for help picking a suitable test or analysis. Want to learn more about biostatistics? Then follow the [AMC e-learning Practical Biostatistics](https://elearningbiostatistics.com). Did you find something on these pages that isn't correct? Does a link not work? Or would you like to contribute to the wiki? Then get in [touch](Contributing-EN) with us.

This biostatistics wiki is an initiative of the former statistics helpdesk of Amsterdam UMC, location AMC.
Amsterdam UMC staff can request statistical support via
[intranet](https://intranet.amc.nl/web/organisatie/clusters/afdelingsoverzicht/eds-consult.htm).
