# Statistical software

Deze pagina lezen in het [Nederlands](Statistische-software).

> **Author:** dr. ir. N van Geloven  
> [Authorship](Authorship-EN)
>
> *This page was translated from the [Dutch-language original](Statistische-software) using AI and has not been fully reviewed. Where the two differ, the Dutch version takes precedence.*

## Contents

- [General statistical packages](#general-statistical-packages)
  - [SPSS](#spss)
  - [R](#r)
  - [Stata](#stata)
  - [SAS](#sas)
- [Randomization software](#randomization-software)
- [Sample size calculations and power analyses](#sample-size-calculations-and-power-analyses)
  - [nQuery Advisor](#nquery-advisor)
  - [PASS](#pass)
- [Meta-analyses](#meta-analyses)

## General statistical packages

### SPSS

SPSS (short for *Statistical Package for the Social Sciences*) is by far the most widely used package in medical research because of its user-friendliness (almost all analyses can be run via menus).

- [Manual for basic analyses in SPSS](https://wikistatistiek.amc.nl/images/Handleiding_voor_SPSS_20_%28versie_1.0%29.pdf) written by Saskia le Cessie (LUMC) - This manual is limited to the statistical methods most commonly used in medical research, such as descriptive statistics, creating graphs, statistical methods for comparing two or more groups of observations, calculating correlations, and performing linear, logistic, and Cox proportional hazards regression.

### R

R is a freely available statistical package that can be downloaded at [http://www.r-project.org](http://www.r-project.org/). Go to Download -> CRAN, select a 'mirror', and install the package. Because R has a so-called open source structure, new statistical developments are directly available via new downloadable packages. It is a very powerful and flexible package.

- Introductory manual: [Simple statistical analyses in R.pdf](http://cran.r-project.org/doc/contrib/Verzani-SimpleR.pdf). If you work through the first few pages of this manual, you will know the basics of the package.
- [Short refcard](http://cran.r-project.org/doc/contrib/Short-refcard.pdf) Handy cheat sheet with commonly used functions in R.
- Handy YouTube instructional videos on importing data from SPSS into R: [video 1](http://youtu.be/gQTASLjgviE), [video 2](http://youtu.be/jGPl8I6lSsM), [video 3](http://youtu.be/9kImnwZHQyc).
- YouTube channel ['Intro to R'](http://www.youtube.com/playlist?list=PLOU2XLYxmsIK9qQfztXeybpHvru-TrqAP).

### Stata

### SAS

## Randomization software

It is preferable for the randomization of an RCT to be computer-driven and/or performed by an independent person. Two computer-driven options for this are ALEA and Castor.

[ALEA](https://www.aleaclinical.eu/) is an application designed by the Netherlands Cancer Institute. ALEA is validated for use in GCP trials. With ALEA, you can carry out the randomization procedure online. When a new patient is included, the web can be queried to determine which study arm that patient has been randomized to. Patients are randomized via the ALEA website within their own protected study implementation. ALEA can support all types of randomized studies.

Castor is an online platform for building Electronic Case Report Forms (eCRFs). This platform can also perform a form of randomization: stratified block randomization with alternating block sizes.

## Sample size calculations and power analyses

### nQuery Advisor

For calculating [sample sizes](Power-analysis-EN), the program nQuery Advisor is available within Amsterdam UMC. nQuery is a validated and user-friendly program that offers the ability to calculate the desired group size and statistical power for various study designs and types of data.

### PASS

PASS is an alternative program for calculating [sample sizes](Power-analysis-EN). It supports more different designs than nQuery. A free trial version of the program can be downloaded from [the PASS website](http://www.ncss.com/download/pass/free-trial/).

## Meta-analyses

Within the general statistical packages, there are several options for performing meta-analyses:

- There are various packages for R for performing meta-analyses. A good starting point is [the CRAN task view on meta-analysis](https://cran.r-project.org/web/views/MetaAnalysis.html).

- STATA has had a meta-analysis command since version 16, and various packages for meta-analysis have also been written for it. You can read more about this on the [STATA website](https://www.stata.com/support/faqs/statistics/meta-analysis/).

- The most recent versions of SPSS also offer several pre-programmed routines. [This SPSS documentation](https://www.ibm.com/docs/en/spss-statistics/28.0.0?topic=features-meta-analysis) shows which ones.

In addition to the general statistical packages, Review Manager (RevMan) is a commonly used option. RevMan is designed for writing a Cochrane Review and, uniquely among those listed here, facilitates both data extraction and various types of meta-analyses. The (offline) desktop version ([RevMan 5](https://community.cochrane.org/news/what-you-need-know-about-improvements-data-management-revman)), however, is no longer supported by Cochrane. It has been replaced by RevMan Web, for which a Cochrane account is required.

Note: For diagnostic meta-analysis, the meta-analysis routines in RevMan and SPSS version 28 are not sufficient. In that case, two outcome measures are relevant (for example, proportion of true positives and proportion of false positives); these are dependent on each other and need to be analyzed simultaneously/within a single model. Such more advanced analyses are offered elsewhere, including [in SAS, R, and STATA](https://methods.cochrane.org/sdt/software-meta-analysis-dta-studies) and in [R-based (web) applications](http://www.nihrcrsu.org/guidance/apps/).

---

Finished reading? You can go to the [Overview](Overview-EN) of all topics, or to [Choosing a test](Choosing-the-right-test-EN) for help picking a suitable test or analysis. Want to learn more about biostatistics? Then follow the [AMC e-learning Practical Biostatistics](https://elearningbiostatistics.com). Did you find something on these pages that isn't correct? Does a link not work? Or would you like to contribute to the wiki? Then get in [touch](Contributing-EN) with us.

This biostatistics wiki is an initiative of the former statistics helpdesk of Amsterdam UMC, location AMC.
Amsterdam UMC staff can request statistical support via
[intranet](https://intranet.amc.nl/web/organisatie/clusters/afdelingsoverzicht/eds-consult.htm).
