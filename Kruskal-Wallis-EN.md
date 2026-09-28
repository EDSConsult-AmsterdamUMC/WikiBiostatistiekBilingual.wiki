# Kruskal-Wallis test

Deze pagina lezen in het [Nederlands](Kruskal-Wallis).

> **Author:** dr. ir. N. van Geloven  
> [Authorship](Authorship-EN)
>
> *This page was translated from the [Dutch-language original](Kruskal-Wallis) using AI and has not been fully reviewed. Where the two differ, the Dutch version takes precedence.*

## Contents

- [When do I use the Kruskal-Wallis test?](#when-do-i-use-the-kruskal-wallis-test)
- [Can I do a 'post hoc' analysis between the groups after a Kruskal-Wallis test?](#can-i-do-a-post-hoc-analysis-between-the-groups-after-a-kruskal-wallis-test)
- [Where do I find the Kruskal-Wallis test in SPSS?](#where-do-i-find-the-kruskal-wallis-test-in-spss)
- [References](#references)

The Kruskal-Wallis test is a non-parametric testing procedure for testing hypotheses about the medians of (semi-continuous) data. The Kruskal-Wallis test tests whether the medians of two or more independent groups are equal. Intuitively, the Kruskal-Wallis test is equivalent to a [One-way ANOVA](One-way-ANOVA-EN), with the data replaced by their rank position.

## When do I use the Kruskal-Wallis test?

If you want to test whether the medians of two or more groups are equal to each other, you can use the Kruskal-Wallis test. In practice, the Kruskal-Wallis test is only used when comparing three or more groups. For the comparison of two groups, the [Mann-Whitney U test](Mann-Whitney-U-test-EN) is used. The Kruskal-Wallis test does not assume normally distributed data. It is therefore often used when the assumptions of the [One-way ANOVA](One-way-ANOVA-EN) are not met.

Example of the use of the Kruskal-Wallis test:
Suppose you want to test whether the number of children per family is equal in the Netherlands, Belgium, France and Germany.

<table>
<tr>
  <th colspan="6" align="left">Table 1. A comparison of family size in different countries</th>
</tr>
<tr>
  <td align="left">Variable*</td>
  <td align="center">Netherlands</td>
  <td align="center">Belgium</td>
  <td align="center">France</td>
  <td align="center">Germany</td>
  <td align="center">p-value**</td>
</tr>
<tr>
  <td>Family size</td>
  <td align="center">1.8 (1.1 ; 3.4)</td>
  <td align="center">1.6 (0.9 ; 4.1)</td>
  <td align="center">2.2 (1.2 ; 4.2)</td>
  <td align="center">2.1 (1.5 ; 3.6)</td>
  <td align="center">0.12</td>
</tr>
<tr>
  <td colspan="6" rowspan="2">*Variables are denoted as median (25th percentile; 75th percentile). **Group differences were tested with Kruskal Wallis.</td>
</tr>
</table>

## Can I do a 'post hoc' analysis between the groups after a Kruskal-Wallis test?

*I have three patient groups (polyp size 1-5 mm, 6-9 mm or >10 mm). I want to see whether there is a difference between these groups in absolute blood value (in ngHb/ml). This value, called the absolute FIT value, is not normally distributed. From this I conclude that if I want to know whether there are significant differences between the 3 polyp groups, I need to investigate this with the Kruskal-Wallis test. This gives a p-value of 0.000, so significant. However, I still don't know where the large difference lies — between group 1 and 2, 1 and 3, etc. If I wanted to know this for a normally distributed group, I would do a post-hoc analysis after the [one-way ANOVA](One-way-ANOVA-EN). Is this also possible after a Kruskal-Wallis test?*

Yes, that is indeed possible. You could compare the groups pairwise (1 vs 2, 2 vs 3, 1 vs 3) using separate [Mann-Whitney U tests](Mann-Whitney-U-test-EN) to see exactly where the difference occurs. Do keep an eye on the number of tests and the associated issues with [multiple testing](Multiple-testing-EN). Perhaps you can manage with 2 of the 3 pairwise tests? If needed, you could use a [stricter significance level](Multiple-testing-EN#when-should-i-correct-for-multiple-testing) for these 'follow-up tests'. 

## Where do I find the Kruskal-Wallis test in SPSS?

You will find the Kruskal-Wallis test in SPSS under Analyze -> Nonparametric Tests -> (Legacy Dialogs) -> K Independent Samples, or via the Analyze -> Nonparametric Tests -> Independent samples wizard.

## References

---

Finished reading? You can go to the [Overview](Overview-EN) of all topics, or to [Choosing a test](Choosing-the-right-test-EN) for help picking a suitable test or analysis. Want to learn more about biostatistics? Then follow the [AMC e-learning Practical Biostatistics](https://elearningbiostatistics.com). Did you find something on these pages that isn't correct? Does a link not work? Or would you like to contribute to the wiki? Then get in [touch](Contributing-EN) with us.

This biostatistics wiki is an initiative of the former statistics helpdesk of Amsterdam UMC, location AMC.
Amsterdam UMC staff can request statistical support via
[intranet](https://intranet.amc.nl/web/organisatie/clusters/afdelingsoverzicht/eds-consult.htm).
