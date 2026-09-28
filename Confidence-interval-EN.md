# Confidence interval

Deze pagina lezen in het [Nederlands](Betrouwbaarheidsinterval).

> **Author:** dr. ir. N. van Geloven  
> [Authorship](Authorship-EN)
>
> *This page was translated from the [Dutch-language original](Betrouwbaarheidsinterval) using AI and has not been fully reviewed. Where the two differ, the Dutch version takes precedence.*

## Contents

- [When do I use a confidence interval?](#when-do-i-use-a-confidence-interval)
- [Which confidence intervals belong with the tests I have performed?](#which-confidence-intervals-belong-with-the-tests-i-have-performed)
- [How do I calculate the confidence interval around a relative risk belonging to a paired (McNemar) comparison?](#how-do-i-calculate-the-confidence-interval-around-a-relative-risk-belonging-to-a-paired-mcnemar-comparison)
- [How do I calculate a confidence interval for a difference between two medians?](#how-do-i-calculate-a-confidence-interval-for-a-difference-between-two-medians)
- [Possibly also of interest on this wiki](#possibly-also-of-interest-on-this-wiki)
- [References](#references)

The confidence interval (CI) is used to indicate how certain you are of an estimated value. It is an interval within which you expect the true value to lie. Formally, the interval says something about which values would be expected if an experiment were repeated multiple times. The 95% confidence interval is often used. With this you are essentially saying: if I were to repeat my study 100 times, I expect the true value (parameter) to lie within the (separately constructed, for each study) 95% confidence interval at least 95 times.

## When do I use a confidence interval?

You can use a confidence interval for any estimate you make. For example: if I have measured the average weight of a group of patients, I can estimate the average weight of the entire patient population by taking the mean of my sample, and indicate the certainty of this estimate with a confidence interval.

In medical research, a confidence interval is often given around the estimate of a particular effect (or a particular difference between groups). For example: "women receiving treatment were less likely to report severe pain (risk ratio 0.41, 95% confidence interval 0.32 to 0.55)".

## Which confidence intervals belong with the tests I have performed?

*In my study I perform a Chi-square test, Mann-Whitney test and a Kaplan-Meier analysis to compare two groups with each other. In the first version of my article I had reported the p-values. Because we have only a limited number of participants, one of my co-authors suggested reporting the 95% confidence interval instead of the p-value. As I understand it, I cannot get this interval for the above tests from the analyses in SPSS. Is that correct? Do you have any ideas on how I can obtain the intervals?*

You can calculate a 95% confidence interval around an '[effect measure](Effect-measures-EN)'. For each of the comparisons mentioned, you would then need to choose which effect measure you want to report and calculate the confidence interval for that.

- For a [Chi-square test](Chi-square-test-EN) (comparing proportions) you could think of a [risk difference, risk ratio or odds ratio](Association-measures-2x2-table-EN). The last 2 can be requested including confidence interval in the crosstabs procedure of SPSS (tick 'risk', paying close attention to which group is chosen as the reference). A risk difference is, as far as I know, not offered in the crosstabs procedure. You could obtain that, for example, via the 'two by two table' calculator on the [OpenEpi website](http://www.openepi.com).

- for a [Mann-Whitney U test](Mann-Whitney-U-test-EN) you could think of reporting the confidence intervals around the two medians of both groups and an estimated difference between the medians + confidence interval. As far as I know, SPSS does not offer an option for the latter.

- [Kaplan Meier analysis](Survival-analysis-EN): if you only plot one (or several) survival curve(s) with it, it makes sense to report a 95% confidence interval around the estimated survival (or event) percentage. SPSS provides this for, for example, mean and median survival (if both can be calculated). For the curve itself, SPSS does not provide a confidence interval. You could possibly calculate this with [R](Statistical-software-EN#r), function survfit. Perhaps you are more interested in an estimate of the difference in terms of a ratio between 2 curves at a certain point. You could possibly calculate that yourself using the standard errors that SPSS provides plus a delta method adjustment.

## How do I calculate the confidence interval around a relative risk belonging to a paired (McNemar) comparison?

*We compared our matched dichotomous outcome measure with paired tests ([McNemar test](McNemar's-test-EN)), which yield some very nice p-values. However, to lend more weight to these findings, we would also like to present a [relative risk](Association-measures-2x2-table-EN#relative-risk) with confidence interval alongside this. However, if you calculate these relative risks in the 'usual' way, the conclusion about significance based on the confidence interval does not always match the p-value from the McNemar test. For instance, the confidence interval may contain 1, yet the P may be <0.05, or vice versa. This difference can probably be explained by the fact that this relative risk with confidence interval does not take into account the fact that this is paired data. My question is therefore whether there is a way to calculate the relative risk with confidence interval for paired data, in such a way that we can present both this confidence interval and the p-value from the McNemar test together in a table.*

After a brief search I came across the following [method by Bonett and Price](http://www.ncbi.nlm.nih.gov/pubmed/16345058).
On this [website](https://www.researchgate.net/publication/305073462_Excel_spreadsheet_to_calculate_Bonett-Price_confidence_interval_for_a_ratio_of_paired_proportions_or_of_sizes_of_overlapping_groups) an implementation of this is offered in the form of an Excel calculator. Note that the calculator assumes the following data structure:
<table>
<tr>
  <td></td>
  <td></td>
  <td colspan="2" align="center">Cases (or paired group 1)</td>
</tr>
<tr>
  <td align="left"></td>
  <td align="center"></td>
  <td width="120" align="center">positive</td>
  <td width="120" align="center">negative</td>
</tr>
<tr>
  <td rowspan="2" align="center">Controls (or paired group 2)</td>
  <td align="center">positive</td>
  <td align="center">a</td>
  <td align="center">b</td>
</tr>
<tr>
  <td align="center">negative</td>
  <td align="center">c</td>
  <td align="center">d</td>
</tr>
</table>

## How do I calculate a confidence interval for a difference between two medians?

*Background: we are conducting a randomized cross-over study in which two interventions are compared. For normally distributed data, I report per intervention:*

*Mean + SD, plus a paired difference, an SD of the paired difference, and a 95%CI of the paired difference*

*A number of (secondary) outcome measures are not normally distributed. For these I now report per intervention:*

*Median + IQR, plus paired difference and an IQR of the paired difference.*

*I would also like to give a confidence interval for this non-normally distributed data. Is that possible?*

Yes, that is possible. I understand that you want to calculate a confidence interval for the paired difference. You could use the Hodges-Lehmann procedure for this. In [SPSS](Statistical-software-EN#spss) 28 you can request such a confidence interval under Analyze -> Nonparametric Tests -> Related Samples.

Do pay attention to exactly which difference you are estimating. This Hodges-Lehmann procedure estimates the median difference (= the median of all paired differences). This is not the same as the difference between the two medians per intervention group.

## Possibly also of interest on this wiki

[How do I determine a confidence interval for a proportion?](Proportions-EN#how-do-i-determine-a-confidence-interval-for-a-proportion-in-spss)

[How do I calculate the confidence interval of an odds ratio?](Association-measures-2x2-table-EN#how-can-i-obtain-the-confidence-interval-of-an-odds-ratio-in-spss-if-i-only-have-a-cross-tabulation)

## References

- Douglas G. Altman, David Machin, Trevor N. Bryant, Martin J. Gardner, Statistics with confidence, BMJ books.
- [Douglas G. Altman, J Martin Bland, Statistical Notes, Standard deviations and standard errors, BMJ 2005;331:903](http://www.bmj.com/cgi/reprint/331/7521/903)
- [OpenEpi](http://www.openepi.com) Dean AG, Sullivan KM, Soe MM. OpenEpi: Open Source Epidemiologic Statistics for Public Health, Version 2.3.1. www.OpenEpi.com, updated 2011/23/06, accessed 2011/11/28.
- [Bonett DG, Price RM. Confidence intervals for a ratio of binomial proportions based on paired data. Stat Med. 2006 Sep 15;25(17):3039-47.](http://www.ncbi.nlm.nih.gov/pubmed/16345058)

---

Finished reading? You can go to the [Overview](Overview-EN) of all topics, or to [Choosing a test](Choosing-the-right-test-EN) for help picking a suitable test or analysis. Want to learn more about biostatistics? Then follow the [AMC e-learning Practical Biostatistics](https://elearningbiostatistics.com). Did you find something on these pages that isn't correct? Does a link not work? Or would you like to contribute to the wiki? Then get in [touch](Contributing-EN) with us.

This biostatistics wiki is an initiative of the former statistics helpdesk of Amsterdam UMC, location AMC.
Amsterdam UMC staff can request statistical support via
[intranet](https://intranet.amc.nl/web/organisatie/clusters/afdelingsoverzicht/eds-consult.htm).
