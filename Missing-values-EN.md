# Missing values

Deze pagina lezen in het [Nederlands](Missing-values).

> **Author:** dr. ir. N van Geloven

## Contents

- [What types of missing values are there?](#what-types-of-missing-values-are-there)
- [Can a GLM handle missing values?](#can-a-glm-handle-missing-values)
- [How do a [mixed model](Herhaalde-metingen-EN#linear-mixed-model) and a GEE analysis account for missing values?](#how-do-a-mixed-modelherhaalde-metingen-enlinear-mixed-model-and-a-gee-analysis-account-for-missing-values)
- [For what percentage of my patients does the data need to be complete to justify imputation?](#for-what-percentage-of-my-patients-does-the-data-need-to-be-complete-to-justify-imputation)
- [Which program is best to use for imputing my missing data?](#which-program-is-best-to-use-for-imputing-my-missing-data)
- [Referenties](#referenties)
- [Additional resources](#additional-resources)

## What types of missing values are there?

In general, three types of missing values are distinguished:
- MCAR - missing completely at random: Here it is assumed that the missing values are entirely random, so there is no reason to assume that higher or lower values are missing more often than other values. In other words: the missing-data process is independent of the outcome and of all other observed or unobserved patient characteristics. MCAR is present, for example, when follow-up data are missing because the measurement device was unavailable on the day the patient concerned had their follow-up visit. 
- MAR - missing at random: Here it is assumed that the missing values are not random, but can depend on, for example, the level of previous observations or other known (patient) characteristics. In other words: the missing-data process depends on observed earlier measurements or known patient characteristics. For example, when patients with a poor outcome at the first follow-up visits are more inclined to drop out of the study than patients with a good outcome at earlier visits.
- Informative dropout / missing not at random: Here it is assumed that the missing values are not random and are influenced by processes that are not observed. In other words: the missing-data process depends on (as yet) unobserved measurements or unknown patient characteristics. For example, in a diagnostic setting where patients who spontaneously improve after the index test is performed no longer show up for the gold standard test, so that the final disease status remains unknown.

## Can a GLM handle missing values?

*I want to use a general linear model (GLM) on a database. I have understood that if you have missing values, you cannot perform this analysis and therefore need to impute the data. Is this correct?* 

You can indeed run a GLM when you have missing values, but it will then only include the patients who have no missing values. It is therefore important to know for what percentage of your patients the data are incomplete. If this is a very small proportion, and the patients with missing values are expected to be fully comparable to patients without missing values (MCAR), you can simply apply a GLM. If not, you could perhaps impute the data or switch to another model that can better handle missing values (for example a [mixed model in the case of repeated measures](Herhaalde-metingen-EN#linear-mixed-model)).

## How do a [mixed model](Herhaalde-metingen-EN#linear-mixed-model) and a GEE analysis account for missing values?

*I have heard that a mixed model and a GEE analysis can already automatically handle missing values/drop-out. What method is precisely applied here, and does this also 'correct' for selective drop-out (missing at random (MAR))?* 

With an assumed missing-at-random mechanism, you are saying that there are -observed- variables that are predictive of the missingness. If these variables are included in a mixed model / GEE, then this is indeed accounted for. So it is important that the relevant variables are included in the model. Sometimes this is straightforward: when the assumption is that the measurements at T1 predict the missingness of the measurements at T2, then the predictive variable T1 is already in the model anyway, and this is thus indeed accounted for 'automatically'. However, if there are also other predictors — for example, women drop out more often than men — then the variable sex does need to be added to the model as a predictor to account for this. For information: if the (unobserved, but existing) value at T2 itself predicts the missingness at T2, then this is a case of 'not at random' missingness, and such a model cannot correct for that.

## For what percentage of my patients does the data need to be complete to justify imputation?

Unfortunately there is no single percentage that can be given that still makes imputation valid. See the [list of additional resources](Missing-values-EN#aanvullende-bronnen) at the bottom of this page for information on the (im)possibilities of (multiple) imputation.

## Which program is best to use for imputing my missing data?

In [SPSS](Statistische-software-EN#spss) there is the option of using *multiple imputation* methods (go to Analyze -> Multiple Imputation). The 'SPSS Missing Values add-on' also offers multiple imputation when using earlier versions. The difference between simple and multiple imputation is, in short: with "simple" imputation you impute the data once, in one way, and use the resulting dataset in your analysis. With multiple imputation methods, you impute multiple times and account for the uncertainty in the imputed values.

Furthermore, packages such as [Stata](Statistische-software-EN#stata), [S-Plus](Statistische-software-EN#s-plus), [SAS](Statistische-software-EN#sas) and [R](Statistische-software-EN#r) (for example **mice** or **Hmisc**) all have routines for multiple imputation.

## Referenties

<ol>
<li><a id="ref-White2010"></a>White IR, Royston P, Wood AM. Multiple imputation using chained equations: Issues and guidance for practice. Statist. Med., 30: 377–399. <a href="http://dx.doi.org/10.1002/sim.4067">DOI:10.1002/sim.4067</a></li>
</ol>

## Additional resources

- [National Research Council. The Prevention and Treatment of Missing Data in Clinical Trials. The National Academies Press, 2010.](http://www.nap.edu/catalog/12955/the-prevention-and-treatment-of-missing-data-in-clinical-trials) 

- [The European Medicines Agency’s (EMA’s) guideline on missing data in confirmatory clinical trials](http://www.ema.europa.eu/docs/en_GB/document_library/Scientific_guideline/2010/09/WC500096793.pdf) came into force on 1 January 2011.

- [Treatment of missing data, website by David C. Howell](https://www.uvm.edu/~statdhtx/StatPages/Missing_Data/Missing.html)

- [Donders AR, van der Heijden GJ, Stijnen T, Moons KG. Review: a gentle introduction to imputation of missing values. J Clin Epidemiol. 2006 Oct;59(10):1087-91.](https://pubmed.ncbi.nlm.nih.gov/16980149/)

- [Clark TG, Altman DG. Developing a prognostic model in the presence of missing data: an ovarian cancer case study. J Clin Epidemiol. 2003 Jan;56(1):28-37.](https://pubmed.ncbi.nlm.nih.gov/12589867/)

- [Van Buuren, Stef. Flexible imputation of missing data. Second edition. CRC press, 2018.](https://stefvanbuuren.name/fimd/sec-nutshell.html) Link to the full online version of the book on the author's website. 

- [Multiple Imputation: 5 Recent Findings that Change How to Use It - article from The Analysis Factor](http://www.theanalysisfactor.com/multiple-imputation-5-recent-findings-that-change-how-to-use-it/).

- [Rekenen met ontbrekende gegevens. RCA Rippe, M den Heijer, S le Cessie. Ned Tijdschr Geneeskd. 2013;157:A5539](http://www.ntvg.nl/publicatie/rekenen-met-ontbrekende-gegevens/volledig).

- [Sterne JA, White IR, Carlin JB, Spratt M, Royston P, Kenward MG, Wood AM, Carpenter JR. Multiple imputation for missing data in epidemiological and clinical research: potential and pitfalls. BMJ. 2009 Jun 29;338:b2393.](https://pubmed.ncbi.nlm.nih.gov/19564179/)

- [Vergouwe Y, Royston P, Moons KG, Altman DG. Development and validation of a prediction model with missing predictor data: a practical approach. J Clin Epidemiol. 2010 Feb;63(2):205-14.](http://www.ncbi.nlm.nih.gov/pubmed/19596181)

- [Moons KG, Donders RA, Stijnen T, Harrell FE Jr. Using the outcome for imputation of missing predictor values was preferred. J Clin Epidemiol. 2006 Oct;59(10):1092-101](http://www.ncbi.nlm.nih.gov/pubmed/16980150)

---

Finished reading? You can go to the [Overview](Overzicht-EN) of all topics, or to [Choosing a test](KEUZE-TOETS-EN) for help picking a suitable test or analysis. Want to learn more about biostatistics? Then follow the [AMC e-learning Practical Biostatistics](https://elearningbiostatistics.com). Did you find something on these pages that isn't correct? Does a link not work? Or would you like to contribute to the wiki? Then get in [touch](Meeschrijven-EN) with us.

This biostatistics wiki is an initiative of the former statistics helpdesk of Amsterdam UMC, location AMC.
Amsterdam UMC staff can request statistical support via
[intranet](https://intranet.amc.nl/web/organisatie/clusters/afdelingsoverzicht/eds-consult.htm).

*This is a translation of the [Dutch-language original](Missing-values); if anything reads oddly, the Dutch page is authoritative.*
