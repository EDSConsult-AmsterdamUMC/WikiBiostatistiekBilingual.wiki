# Wilcoxon signed-rank test

Deze pagina lezen in het [Nederlands](Wilcoxon-signed-rank-toets).

> *This page was translated from the [Dutch-language original](Wilcoxon-signed-rank-toets) using AI and has not been fully reviewed. Where the two differ, the Dutch version takes precedence.*


## Contents

- [When do I use the Wilcoxon signed-rank test?](#when-do-i-use-the-wilcoxon-signed-rank-test)
- [Can I use the Wilcoxon signed-rank test to compare two visualization methods with each other?](#can-i-use-the-wilcoxon-signed-rank-test-to-compare-two-visualization-methods-with-each-other)
- [Where do I find the Wilcoxon signed-rank test in SPSS?](#where-do-i-find-the-wilcoxon-signed-rank-test-in-spss)
- [References](#references)

The Wilcoxon signed-rank test is a non-parametric test for comparing a (semi-)continuous variable between two [paired](Choosing-the-right-test-EN#do-i-have-paired-or-unpaired-data) groups.

## When do I use the Wilcoxon signed-rank test?

If you want to test whether the values of a twice-measured, paired, (semi-)continuous variable differ, you can use the Wilcoxon signed-rank test. For example, if you want to test whether the results of two CT scans of a patient differ from each other.

The Wilcoxon signed-rank test is often used as an alternative to the [paired t-test](T-test-EN), because the Wilcoxon signed-rank test does not assume normally distributed data. The test may always be used, for all [ordinal](Choosing-the-right-test-EN#ordinal-variables) data.

Example of the use of the Wilcoxon signed-rank test:

<table>
<tr>
  <th colspan="4" align="left">Table 1. Results of repeated CT scans.</th>
</tr>
<tr>
  <td align="left">Variable*</td>
  <td align="center">scan 1</td>
  <td align="center">scan 2</td>
  <td align="center">p-value**</td>
</tr>
<tr>
  <td>CT measurement</td>
  <td align="center">1004 [565;1222]</td>
  <td align="center">1114 [668;1485]</td>
  <td align="center">0.03</td>
</tr>
<tr>
  <td colspan="4" rowspan="2">*Variables are denoted as median [inter quartile range]. **Differences between the two scans were tested with the Wilcoxon signed-rank test.</td>
</tr>
</table>

## Can I use the Wilcoxon signed-rank test to compare two visualization methods with each other?

*In the study I used 2 different methods in 73 patients to visualize tumors during surgery. I want to investigate whether method 1 can visualize abnormal/suspicious spots better than method 2. I therefore want to calculate whether method 1 visualizes significantly more spots than method 2. My proposal is to do this using the Wilcoxon signed-rank test. Is this the right test for this?*

Do I understand correctly that you used both visualization methods in each patient and therefore have paired observations? The Wilcoxon signed-rank test then sounds like a good option for comparing the measured tumors with each other. You are then essentially comparing the median number of tumors per patient (instead of the mean, as with a t-test).

## Where do I find the Wilcoxon signed-rank test in SPSS?

You will find the test in SPSS 28 under Analyze -> Non-parametric Tests -> Related Samples.

## References

---

Finished reading? You can go to the [Overview](Overview-EN) of all topics, or to [Choosing a test](Choosing-the-right-test-EN) for help picking a suitable test or analysis. Want to learn more about biostatistics? Then follow the [AMC e-learning Practical Biostatistics](https://elearningbiostatistics.com). Did you find something on these pages that isn't correct? Does a link not work? Or would you like to contribute to the wiki? Then get in [touch](Contributing-EN) with us.

This biostatistics wiki is an initiative of the former statistics helpdesk of Amsterdam UMC, location AMC.
Amsterdam UMC staff can request statistical support via
[intranet](https://intranet.amc.nl/web/organisatie/clusters/afdelingsoverzicht/eds-consult.htm).
