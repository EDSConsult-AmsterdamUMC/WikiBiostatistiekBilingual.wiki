# One-way ANOVA

Deze pagina lezen in het [Nederlands](One-way-ANOVA).

> **Author:** dr. ir. N. van Geloven  
> [Authorship](Authorship-EN)
>
> *This page was translated from the [Dutch-language original](One-way-ANOVA) using AI and has not been fully reviewed. Where the two differ, the Dutch version takes precedence.*

## Contents

- [When do I use the One-way ANOVA?](#when-do-i-use-the-one-way-anova)
- [What should I do if my data does not meet the assumption of equal variances across groups?](#what-should-i-do-if-my-data-does-not-meet-the-assumption-of-equal-variances-across-groups)
- [Where do I find the One-way ANOVA in SPSS?](#where-do-i-find-the-one-way-anova-in-spss)
- [References](#references)

The One-way ANOVA (short for One-way ANalysis Of VAriance) is a parametric testing procedure for testing hypotheses about the means of (semi-)continuous data. The ANOVA tests whether the means of 2 or more independent groups are equal.

## When do I use the One-way ANOVA?

If you want to test whether the means of 2 or more groups are equal to each other, you can use the unpaired One-way ANOVA. As a rule, the One-way ANOVA is only used when comparing at least 3 groups. For comparing two groups, the One-way ANOVA is equivalent to performing an [unpaired t-test](T-test-EN#unpaired-t-test).

The One-way ANOVA assumes that the groups come from a multivariate normal distribution (within each group, the variable is normally distributed). It then tests whether the means of these distributions are equal or not. The One-way ANOVA also assumes that the groups come from a distribution with the same variance (spread). With, for example, Levene's Test for equality of variance, you can test whether the variance in the groups can be assumed to be equal. If these conditions are not met, a non-parametric [Kruskal Wallis](Kruskal-Wallis-EN) analysis can be considered.

Example of the use of the One-way ANOVA:
Suppose you want to test whether the log10 CD4 count is equal for three arms in a study.

<table>
<tr>
  <th colspan="5" align="left">Table 1. log 10 CD4 counts in the three treatment arms</th>
</tr>
<tr>
  <td align="left">Variable*</td>
  <td align="center">Treatment arm 1</td>
  <td align="center">Treatment arm 2</td>
  <td align="center">Treatment arm 3</td>
  <td align="center">p-value**</td>
</tr>
<tr>
  <td>Log 10 CD4 counts</td>
  <td align="center">4.5 (1.3)</td>
  <td align="center">4.0 (1.5)</td>
  <td align="center">4.1 (1.6)</td>
  <td align="center">0.66</td>
</tr>
<tr>
  <td colspan="5" rowspan="2">*Variables are denoted as mean (SD). **Group differences were tested with one-way ANOVA.</td>
</tr>
</table>
![](Figuur_ANOVA0.jpg)

## What should I do if my data does not meet the assumption of equal variances across groups?

*We have an animal experimental study in which rats were ventilated using different strategies and either did or did not receive pharmacological pretreatment. Each of the 4 experimental groups included 6 rats. I used the one-way ANOVA when the test for equal variances (Bartlett's test for equal variances) did not produce a significant value. If the p-value of this test was <0.05, I applied a log transformation to the data and ran the ANOVA analysis on this. If the p-value after transformation was still well below 0.05, I used the Kruskal-Wallis analysis. According to the checklist provided by GraphPad Prism, this would be statistically justified. However, I have a question about one analysis. Bartlett's test gives a value of p<0.0001 when the data are not transformed, and a value of 0.0318 after log transformation. Both the ANOVA and Kruskal-Wallis indicate a statistically significant difference between the different experimental groups, but the post-hoc analyses differ considerably, with the post-hoc analysis for the non-parametric test (Dunn's test) showing almost no differences between the groups.
Now, the explanation provided with the program says that you should look critically at whether to reject the ANOVA if Bartlett's test does not come out far below 0.05, since with small numbers the Kruskal-Wallis is not such a powerful test. Can I indeed do this, because when I look at the graphs, the post-hoc analysis of the ANOVA (the Newman-Keuls test) gives a result that fits the visual data much better?*

Your reasoning is correct. Tests for equal variances are sometimes strict (particularly with small numbers). A p-value of 0.04 is close to the threshold at which you may accept it. I would indeed look at the raw (log) values and consider what you see there. With small numbers, outliers in particular can lead to different results. So that is something you could look into further. If you do indeed have a large outlier, you should check whether, once it is removed, the ANOVA of the ln value is still significant.
Non-parametric tests are indeed often stricter (and thus less likely to reach significance) than parametric tests, but are also much less influenced by outliers.

## Where do I find the One-way ANOVA in SPSS?

You can find the One-way ANOVA in SPSS under Analyze->Compare Means.

## References

- A short guide to running ANOVA:s in SPSS. By Jörgen Ripa - explains how one-way ANOVAs, as well as more advanced ANOVAs, can be specified in SPSS. Very useful for better understanding ANOVA SPSS syntax. *(The original link, `http://www.teorekol.lu.se/statistics_for_biologists/SPSS_ANOVA_guide.pdf`, no longer works.)*

---

Finished reading? You can go to the [Overview](Overview-EN) of all topics, or to [Choosing a test](Choosing-the-right-test-EN) for help picking a suitable test or analysis. Want to learn more about biostatistics? Then follow the [AMC e-learning Practical Biostatistics](https://elearningbiostatistics.com). Did you find something on these pages that isn't correct? Does a link not work? Or would you like to contribute to the wiki? Then get in [touch](Contributing-EN) with us.

This biostatistics wiki is an initiative of the former statistics helpdesk of Amsterdam UMC, location AMC.
Amsterdam UMC staff can request statistical support via
[intranet](https://intranet.amc.nl/web/organisatie/clusters/afdelingsoverzicht/eds-consult.htm).
