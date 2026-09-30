# Repeated measures

Deze pagina lezen in het [Nederlands](Herhaalde-metingen).

> **Author:** dr. ir. N van Geloven  
> **Co-author:** prof. dr. A.H. Zwinderman  
> [Authorship](Authorship-EN)
>
> *This page was translated from the [Dutch-language original](Herhaalde-metingen) using AI and has not been fully reviewed. Where the two differ, the Dutch version takes precedence.*

## Contents

  - [What is meant by repeated measures?](#what-is-meant-by-repeated-measures)
  - [Why can't you use a standard regression model with repeated measures?](#why-cant-you-use-a-standard-regression-model-with-repeated-measures)
  - [What analyses are available for repeated measures?](#what-analyses-are-available-for-repeated-measures)
  - [How can I conveniently calculate an area under the curve in SPSS when there are many repeated measures?](#how-can-i-conveniently-calculate-an-area-under-the-curve-in-spss-when-there-are-many-repeated-measures)
  - [How can I combine data from 4 experiments?](#how-can-i-combine-data-from-4-experiments)
- [References](#references)
- [Additional resources](#additional-resources)
- [Software tips](#software-tips)

## What is meant by repeated measures?

Repeated measures are multiple measurements of the same variable in the same person, patient, laboratory animal, or, more generally, the same observational unit. Examples:

- **repetition over time**: when the same measurement is performed repeatedly in a patient, for example before and after a treatment, or during a follow-up period;
- **multiple locations**: when measurements are taken at multiple locations in the same person's body (left and right eye, multiple sections in a biopsy, multiple slices in an MRI image);
- **multiple conditions**: when the same patient is measured under different conditions (e.g. two treatments or test conditions), for example in a cross-over study or when comparing raters;
- **repetitions for the sake of precision**: when a measurement has large within-person variation (or a large measurement error), or when, for example, a limited sample size requires greater precision for reasons of power, it can be worthwhile to take a number of separate measurements;
- **(other) multilevel structures**: when measurements are taken from multiple people who are part of the same group, or when it can otherwise be assumed that measurements from people within the same cluster resemble each other more than two measurements from people in a different cluster. For example: patients who have the same general practitioner (especially if the intervention was carried out per general practice) or who are treated in the same hospital often cannot be regarded as independent observations. The classic example here is pupils who have the same teacher, and teachers who in turn belong to the same school.

## Why can't you use a standard regression model with repeated measures?

In a standard regression model, it is assumed that all measurements are independent of each other. With repeated measures, it is likely that two measurements from the same person resemble each other more than two measurements from different people. If that is the case, the measurements within the same person are not independent. If this dependency is not taken into account with repeated measures, the standard errors and p-values are generally (incorrectly!) too small.
Moreover, the outcome of the regression analysis can even be completely wrong, as illustrated in the image below. This figure shows the observations of 12 people, and each person shows a clearly increasing trend. If the dependency of the observations is ignored, the best-fitting regression line through the total cloud of points is the orange, downward-sloping line, and this does not give a correct representation of the trend per patient.

![](14189829-0.jpg)

## What analyses are available for repeated measures?

- **Simple methods**: Sometimes repeated measures can be summarized in a single relevant measure. For example, you can use the measurement from just one time point or the change between two measurement points, calculate a summary measure such as the mean or the [area under the curve](Repeated-measures-EN#how-can-i-conveniently-calculate-an-area-under-the-curve-in-spss-when-there-are-many-repeated-measures), or analyze the time to reaching a certain threshold value of the outcome measure ([survival analysis](Survival-analysis-EN)).

The simple methods use only part of the collected information, which often results in less discriminative power. On the other hand, their interpretation is potentially much more intuitive than when using more advanced methods.

- **Advanced methods**: There are also methods that do use all the repeated measurements and correct for the dependency of the measurements. Examples of analyses suitable for repeated measures include [mixed effects models](Mixed-effects-models-EN) (including the [repeated measures ANOVA](Repeated-measures-ANOVA-EN)) and [generalized estimating equations](Mixed-effects-models-EN#what-is-a-gee-model) (GEE).

Repeated measurements ANOVA is a specific variant of mixed effects models, specifically for [continuous, normally distributed](Choosing-the-right-test-EN#what-type-is-my-data) dependent variables measured at fixed and identical time points in all patients.
Mixed effects models and GEE models are more flexible than the [repeated measures ANOVA](Repeated-measures-ANOVA-EN) and are available for both continuous, normally distributed dependent variables and, for example, [dichotomous](Choosing-the-right-test-EN#what-type-is-my-data) dependent variables. Moreover, unlike the [repeated measures ANOVA](Repeated-measures-ANOVA-EN), mixed effects models can also handle a certain amount of [missing values](Missing-values-EN), namely when the data are [missing at random](Missing-values-EN#what-types-of-missing-values-are-there).

## How can I conveniently calculate an area under the curve in SPSS when there are many repeated measures?

*I would like to determine the 'area under the curve' for a particular measurement over time, measured at various time points. I can't figure it out in SPSS. I need to determine about 300 of them... do you have any advice?*

Within SPSS you can use 'loops' to carry out operations or recoding efficiently. You can use the following [syntax](Syntax_for_calculating_AUC.doc), which calculates an area under the curve per patient. At the top of the document it is described how you need to have the variables set up in SPSS.

## How can I combine data from 4 experiments?

*I split the experiments I carried out into 4 sessions, because it was not feasible to process all the samples at once. It now turns out that the comparison groups (different diagnoses) within each series are actually quite small, and I am wondering whether and how I could combine the data from the 4 series.*

In this kind of setting, a factor correction is commonly applied. See also the reference to the paper by Ruijter [<a href="#ref-Ruijter2006">1</a>] at the bottom of this page. You can also include a correction for 'clustering' within sessions in a statistical model, for example by using a [mixed](Mixed-effects-models-EN) model or [repeated measures ANOVA](Repeated-measures-ANOVA-EN). You then treat the experiments as 'repeated measures' within a session.

# References

<ol>
<li><a id="ref-Ruijter2006"></a>Ruijter JM, Thygesen HH, Schoneveld OJ, Das AT, Berkhout B, and Lamers WH. <em>Factor correction as a tool to eliminate between-session variation in replicate experiments: application to molecular biology and retrovirology.</em> Retrovirology. 2006 Jan 6;3:2. <a href="https://doi.org/10.1186/1742-4690-3-2">DOI: 10.1186/1742-4690-3-2</a> | <a href="https://pubmed.ncbi.nlm.nih.gov/16398936/">PMID: 16398936</a></li>
<li><a id="ref-Gueorguieva2004"></a>Gueorguieva R and Krystal JH. <em>Move over ANOVA: progress in analyzing repeated-measures data and its reflection in papers published in the Archives of General Psychiatry.</em> Arch Gen Psychiatry. 2004 Mar;61(3):310-7. <a href="https://doi.org/10.1001/archpsyc.61.3.310">DOI: 10.1001/archpsyc.61.3.310</a> | <a href="https://pubmed.ncbi.nlm.nih.gov/14993119/">PMID: 14993119</a></li>
<li><a id="ref-West2009"></a>West BT. <em>Analyzing longitudinal data with the linear mixed models procedure in SPSS.</em> Eval Health Prof. 2009 Sep;32(3):207-28. <a href="https://doi.org/10.1177/0163278709338554">DOI: 10.1177/0163278709338554</a> | <a href="https://pubmed.ncbi.nlm.nih.gov/19679634/">PMID: 19679634</a></li>
</ol>

# Additional resources

- This post by Jonathan Bartlett about [Odds ratios, collapsibility, marginal vs. conditional, GEE vs GLMMs](http://thestatsgeek.com/2017/05/11/odds-ratios-collapsibility-marginal-vs-conditional-gee-vs-glmms/) explains the difference between the GEE and GLMM (mixed model) approaches for binary outcomes.
- [The analysis factor - The Repeated and Random Statements in Mixed Models for Repeated Measures](http://www.theanalysisfactor.com/repeated-and-random-2/) information on the distinction between the repeated and random statements in SPSS mixed.
- [The analysis factor](http://www.theanalysisfactor.com/repeated-measures-approaches/) information on the different approaches for repeated measures: repeated measurements ANOVA, marginal model, mixed model.
- [Robin Beaumont Heath Informatics course material](http://www.floppybunny.org/robin/web/virtualclassroom/stats/course2.html) Freely usable course material on linear mixed models with explanation of specification in both SPSS and R, see weeks 6, 7 and 8. Includes accompanying Youtube instructional videos.

# Software tips

- [GLLAMM](http://www.gllamm.org/) A family of functions (freely downloadable) in [Stata](Statistical-software-EN#stata), offering options for modeling repeatedly measured non-continuous outcome measures (dichotomous, ordinal, etc).
- [SuperMix](https://ssicentral.com/index.php/product/supermix/) A standalone program suitable for modeling repeatedly measured non-continuous outcome measures (dichotomous, ordinal, etc).

---

Finished reading? You can go to the [Overview](Overview-EN) of all topics, or to [Choosing a test](Choosing-the-right-test-EN) for help picking a suitable test or analysis. Want to learn more about biostatistics? Then follow the [AMC e-learning Practical Biostatistics](https://elearningbiostatistics.com). Did you find something on these pages that isn't correct? Does a link not work? Or would you like to contribute to the wiki? Then get in [touch](Contributing-EN) with us.

This biostatistics wiki is an initiative of the former statistics helpdesk of Amsterdam UMC, location AMC.
Amsterdam UMC staff can request statistical support via
[intranet](https://intranet.amc.nl/web/organisatie/clusters/afdelingsoverzicht/eds-consult.htm).
