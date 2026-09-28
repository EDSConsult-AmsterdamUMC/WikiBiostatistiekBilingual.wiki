# Correlation

Deze pagina lezen in het [Nederlands](Correlatie).

> **Author:** prof. dr. R.J. de Haan  
> [Authorship](Authorship-EN)
>
> *This page was translated from the [Dutch-language original](Correlatie) using AI and has not been fully reviewed. Where the two differ, the Dutch version takes precedence.*

## Contents

- [Pearson's *r*](#pearsons-r)
  - [When do I use Pearson's *r*?](#when-do-i-use-pearsons-r)
  - [How do I interpret Pearson's *r*?](#how-do-i-interpret-pearsons-r)
  - [Where do I find Pearson's r in SPSS?](#where-do-i-find-pearsons-r-in-spss)
- [Spearman's rho](#spearmans-rho)
  - [When do I use Spearman's rank correlation?](#when-do-i-use-spearmans-rank-correlation)
  - [Where do I find Spearman's rank correlation in SPSS?](#where-do-i-find-spearmans-rank-correlation-in-spss)

## Pearson's *r*

Pearson's correlation coefficient *r*, sometimes also called the product-moment correlation coefficient (PMCC), expresses the strength of a linear relationship between two variables as a single number. The use of Pearson's *r* requires both variables to be continuous in nature.

### When do I use Pearson's *r*?

You use this coefficient when you are interested in the linear relationship (= correlation) between two continuous variables X and Y, for example a study into the relationship between age and scores on a cognitive test. The values of the coefficient can range from -1 to +1. If there is a positive correlation, then as the value of X increases, the value of Y also increases. With a negative (opposite) correlation, as the value of X increases, the value of Y decreases. With a correlation of +1 or -1, there is a perfect relationship. In that case, the value of Y can be fully derived from the value of X (and vice versa). At a value of 0, there is no linear relationship at all.

The correlation value is so-called dimensionless; this means that the correlation value is insensitive to the units in which X and Y are measured. Stated somewhat more statistically: r is insensitive to linear transformations of the variables X and Y. So if you had calculated a correlation between a patient's weight in kilograms and his body fat percentage, that correlation would be identical to what you would find if you had measured the patient's weight in pounds.

### How do I interpret Pearson's *r*?

Pearson's *r* is a simple statistical measure. Yet its interpretation is not always easy. When interpreting it, you need to take a number of things into account. If the correlation is 0, there is no linear relationship. That does not mean there cannot be some other kind of relationship. It is therefore important to always make a scatterplot first. You must also take into account the fact that Pearson's r is very sensitive to extreme values ([outliers](Outliers-EN)) in your dataset. Also, do not confuse the concept of association with causation. X is the cause of Y if a change in Y is the result of a change in X. If there is a correlation between X and Y, that relationship does not have to be causal in nature. There may, after all, be mutual influence, or the correlation between X and Y may (partly) be explained by all kinds of other factors.

### Where do I find Pearson's r in SPSS?

You can find this correlation technique in SPSS under Analyze -> Correlate -> Bivariate.

## Spearman's rho

### When do I use Spearman's rank correlation?

The variables X and Y are not always continuous in nature. If both, or one, of the variables is not continuous (but [discrete ordinal](Choosing-the-right-test-EN#what-type-is-my-data)) in nature, a Pearson correlation cannot be calculated. In that case, you can best express the association between X and Y as a Spearman rank correlation. The Spearman rank correlation coefficient is essentially equal to the Pearson correlation coefficient, calculated on the ranks of the data. The Spearman correlation is also a good alternative to the Pearson correlation when your dataset contains outliers. By replacing the data with ranks, outliers are given much less weight than when calculating the Pearson correlation.

### Where do I find Spearman's rank correlation in SPSS?

You can find this correlation technique in SPSS under Analyze -> Correlate -> Bivariate -> click Spearman.

---

Finished reading? You can go to the [Overview](Overview-EN) of all topics, or to [Choosing a test](Choosing-the-right-test-EN) for help picking a suitable test or analysis. Want to learn more about biostatistics? Then follow the [AMC e-learning Practical Biostatistics](https://elearningbiostatistics.com). Did you find something on these pages that isn't correct? Does a link not work? Or would you like to contribute to the wiki? Then get in [touch](Contributing-EN) with us.

This biostatistics wiki is an initiative of the former statistics helpdesk of Amsterdam UMC, location AMC.
Amsterdam UMC staff can request statistical support via
[intranet](https://intranet.amc.nl/web/organisatie/clusters/afdelingsoverzicht/eds-consult.htm).
