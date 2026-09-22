# Statistiek rapporteren

Read this page in [English](Statistiek-rapporteren-EN).

> **Auteur:** dr. ir. N. van Geloven  
> [Auteurschap op deze site](Auteurschap)

## Inhoud

- [Hoe rapporteer ik de de resultaten van niet significante bevindingen?](#hoe-rapporteer-ik-de-de-resultaten-van-niet-significante-bevindingen)
- [Hoe rapporteer ik zeer kleine p waarden?](#hoe-rapporteer-ik-zeer-kleine-p-waarden)
- [Richtlijnen](#richtlijnen)
- [Aanvullende bronnen](#aanvullende-bronnen)

## Hoe rapporteer ik de de resultaten van niet significante bevindingen?

*Momenteel zijn wij bezig met het opschrijven van een onderzoek waarbij wij logistische regressie hebben gebruikt. Er bestaat enige twijfel hoe wij deze uitkomsten het best kunnen noteren in het uiteindelijke artikel. Het gaat om de resultaten met een niet significante uitkomst waarbij we nu de p-waarde hebben genoteerd en daarbij de B waarde (wanneer significant noteren we OR en confidence interval).* 

Er zijn nog steeds veel verschillen in hoe de resultaten van statistische analyses worden getoond. Je zou de volgende insteek kunnen aanhouden: als je een tabel maakt met daarin de resultaten van je analyses, vermeld dan alle getoetste variabelen. Dus ook degenen die niet significant waren. Daarmee laat je duidelijk zien wat er in je model zat en iedereen die  later nog eens onderzoek wil doen naar die niet-significante factoren kan precies zien wat er uit jouw analyse kwam. Bij een [logistische regressie](Logistische-regressie) is vermelding van de combinatie van OR - confidence interval - p-waarde vaak voldoende. De B staat in directe relatie tot de OR (OR=e^B, dakje betekent tot de macht), dus met de een kun je zelf altijd de ander berekenen.
Als je de resultaten uit de tabel ook bespreekt in de teksts, dan kun je de significante aanhalen met het getal erbij en de niet significante zonder getallen (die zijn op te zoeken in de tabel). 

Let wel op: sommige journals zijn heel streng op overlappende informatie in de tabel en de tekst. In dat geval kies je voor een van de twee manieren. Iig zou ik er voor zorgen dat ook de OR/conf int/p-waarde van niet-significante resultaten ergens genoemd staan.

## Hoe rapporteer ik zeer kleine p waarden?

*Van een reviewer kreeg ik de volgende vraag:* 

*Statistics are reported to be p=0.00 in several instances. Usually one chooses a priori the risk of a type I error by deciding that p < 0.05 will be considered statistically significant. Some authors report the actual p-value if less than 0.05 to signify a strong probability that the null hypothesis is wrong. If p-values are to be reported, the necessary number of digits must be reported, e.g. p<0.001 or similar, but the p-value should not be abbreviated to 0.00 unless the test actually returns this value, highly unlikely.* 

*Wat kan ik het beste rapporteren?*

In het algemeen is afronden ok, alleen als er dan 0.00 uitkomt is onduidelijk of dit bijv is 0.004 of 0.0000000000000000000000000000001 is. Het beste kun je zo'n getal rapporteren met meer cijfers achter de komma (0.004), of met bijvoorbeeld <0.001 wanneer er nog steeds nullen zijn op 3 cijfers achter de komma.

## Richtlijnen

- [The SAMPL Guidelines.](http://www.equator-network.org/reporting-guidelines/sampl/) Basic Statistical Reporting for Articles Published in Biomedical Journals: The “Statistical Analyses and Methods in the Published Literature” or The SAMPL Guidelines
- [CONSORT statement](http://www.consort-statement.org/) The CONsolidated Standards of Reporting Trials Statement is intended to improve the reporting of a randomized controlled trial (RCT), enabling readers to understand a trial's design, conduct, analysis and interpretation, and to assess the validity of its results
- [EMA Scientific guideline](https://www.ema.europa.eu/en/ich-e9-statistical-principles-clinical-trials-scientific-guideline) ICH Topic E9 Statistical Principles for Clinical Trials
- [Statisticians in the Pharmaceutical Industry: Guidelines For Standard Operating Procedures for Good Statistical Practice in Clinical Research](https://journals.sagepub.com/doi/epdf/10.1177/009286159402800237) - Richtlijnen voor het volgens GCP standaarden uitvoeren en rapporteren van statistische analyses.

## Aanvullende bronnen

- [The Equator Network](http://www.equator-network.org/) biedt alle laatste versies van guidelines behorend bij specifieke designs (meta-analyse, diagnostische studie, observationele studie etc.)
- [Writing the Empirical Journal Article, Daryl J. Bem](https://psychology.yale.edu/sites/default/files/bemempirical.pdf) - Veel nuttige adviezen over wat er in een artikel moet staan. Ook adviezen over taalgebruik/vorm en over het beantwoorden van commentaar van reviewers.
- [Gardner MJ, Machin D, Campbell MJ, “Use of Check Lists in Assessing the Statistical Content of Medical Studies” BMJ. 1986;292:810-2](http://www.ncbi.nlm.nih.gov/pubmed/3082452)
- [Bailar JC, Mosteller F, “Guidelines for Statistical Reporting in Articles for Medical Journals” Ann Intern Med. 1988;108:226-73](http://www.ncbi.nlm.nih.gov/pubmed/3341656)

---

Klaar met lezen? Je kunt naar het [Overzicht](Overzicht) van alle statistische onderwerpen op deze wiki gaan of naar de pagina [Keuze toets](KEUZE-TOETS) voor hulp bij het uitzoeken van een geschikte toets of analyse. Wil je meer leren over biostatistiek? Volg dan de [AMC e-learning Practical Biostatistics](https://elearningbiostatistics.com). Vind je op deze pagina's iets dat niet klopt? Werkt een link niet? Of wil je bijdragen aan de wiki? Neem dan [contact](Meeschrijven) met ons op.

De wiki biostatistiek is een initiatief van de voormalige helpdesk statistiek van Amsterdam UMC, locatie AMC.
Medewerkers van Amsterdam UMC kunnen via [intranet](https://intranet.amc.nl/web/organisatie/clusters/afdelingsoverzicht/eds-consult.htm)
ondersteuning aanvragen.
