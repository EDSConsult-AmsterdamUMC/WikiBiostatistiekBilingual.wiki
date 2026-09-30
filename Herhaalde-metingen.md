# Herhaalde metingen

Read this page in [English](Repeated-measures-EN).

> **Auteur:** dr. ir. N van Geloven  
> **Co-auteur:** prof. dr. A.H. Zwinderman  
> [Auteurschap op deze site](Auteurschap)

## Inhoud

  - [Wat wordt bedoeld met herhaalde metingen?](#wat-wordt-bedoeld-met-herhaalde-metingen)
  - [Waarom kun je bij herhaalde metingen geen standaard regressiemodel gebruiken?](#waarom-kun-je-bij-herhaalde-metingen-geen-standaard-regressiemodel-gebruiken)
  - [Welke analyses zijn er mogelijk voor herhaalde metingen?](#welke-analyses-zijn-er-mogelijk-voor-herhaalde-metingen)
  - [Hoe bereken ik met SPSS handig een area under the curve bij veel herhaalde metingen?](#hoe-bereken-ik-met-spss-handig-een-area-under-the-curve-bij-veel-herhaalde-metingen)
  - [Hoe kan ik data van 4 experimenten combineren?](#hoe-kan-ik-data-van-4-experimenten-combineren)
- [Referenties](#referenties)
- [Aanvullende bronnen](#aanvullende-bronnen)
- [Sofwaretips](#sofwaretips)

## Wat wordt bedoeld met herhaalde metingen?

Herhaalde metingen zijn meerdere metingen van dezelfde variabele bij dezelfde persoon, patiënt, proefdier, of algemeen geformuleerd, dezelfde observationele eenheid. Voorbeelden:

- **herhaling in de tijd**: als dezelfde meting herhaaldelijk bij een patiënt wordt uitgevoerd, bijvoorbeeld  voor en na een behandeling, of gedurende een follow-up-periode;
- **meerdere locaties**: als metingen worden verricht op meerdere locaties in het lichaam van dezelfde persoon (linker- en rechteroog, meerdere coupes in een biopt, meerdere slices in een MRI beeld);
- **meerdere condities**: als dezelfde patiënt onder verschillende condities (bijv. twee behandelingen of testcondities) wordt gemeten, bijvoorbeeld bij een cross-over-studie of bij het vergelijken van beoordelaars;
- **herhalingen ten bate van nauwkeurigheid**: als een meting een grote variatie binnen een persoon heeft (of een grote meetfout), of wanneer bijvoorbeeld de beperkte steekproefgrootte om een grotere nauwkeurigheid vraagt i.v.m. power, dan kan het zinvol zijn om een aantal aparte metingen te doen;
- **(andere) multilevel structuren**: als metingen bij meerdere personen gedaan zijn die onderdeel uitmaken van dezelfde groep, of waarvan anderszins kan worden verondersteld dat metingen van personen binnen hetzelfde cluster  meer op elkaar lijken dan twee metingen van personen uit een ander cluster. Bijvoorbeeld: Patiënten die dezelfde huisarts hebben (zeker indien de interventie per huisartspraktijk is uitgevoerd) of in hetzelfde ziekenhuis behandeld worden kunnen vaak niet als onafhankelijke observaties worden beschouwd. Het klassieke voorbeeld hier zijn leerlingen die dezelfde docent hebben en docenten die weer bij eenzelfde school horen.

## Waarom kun je bij herhaalde metingen geen standaard regressiemodel gebruiken?

Bij een standaard regressiemodel wordt aangenomen dat alle metingen onafhankelijk van elkaar zijn. Bij herhaalde metingen is het waarschijnlijk dat twee metingen van dezelfde persoon meer op elkaar lijken dan twee metingen van verschillende personen. Als dat zo is, dan zijn de metingen binnen dezelfde persoon niet onafhankelijk. Als bij herhaalde metingen geen rekening wordt gehouden met deze afhankelijkheid, dan zijn i.h.a. de standaardfouten en de p-waardes (onterecht!) te klein. 
Bovendien kan de uitkomst van de regressie-analyse zelfs volkomen fout zijn, zoals geïllustreerd in het plaatje dat hieronder staat. In deze figuur worden de observaties van 12 personen getoond en elke persoon laat een duidelijk stijgende trend zien. Als de afhankelijkheid van de waarnemingen genegeerd wordt, dan is de best passende regressielijn door de totale puntenwolk de oranje dalende lijn en deze geeft geen correcte weergave van de trend per patiënt.

![](14189829-0.jpg)

## Welke analyses zijn er mogelijk voor herhaalde metingen?

- **Simpele methodes**: Soms kunnen herhaalde metingen samengevat worden in een enkele relevante maat. Je kunt bijvoorbeeld de meting van slechts een tijdpunt of de verandering tussen twee meetpunten gebruiken, een samenvattende maat zoals het gemiddelde of de [area under the curve](#hoe-bereken-ik-met-spss-handig-een-area-under-the-curve-bij-veel-herhaalde-metingen) uitrekenen, of de tijd tot het bereiken van een bepaalde grenswaarde van de uitkomstmaat te analyseren ([survival analyse](Survival-analyse)).

De simpele methodes gebruiken maar een deel van de verzamelde informatie en dat levert vaak minder onderscheidingsvermogen (power) op. Daarentegen is de interpretatie ervan mogelijk veel intuïtiever dan bij het gebruiken van geavanceerdere methodes. 

- **Geavanceerde methodes**: Er bestaan ook methodes die wel alle herhaalde metingen gebruiken en corrigeren voor de afhankelijkheid van de metingen. Voorbeelden van analyses die geschikt zijn voor herhaalde metingen zijn o.a. [mixed effects modellen](Mixed-effects-modellen) (waaronder de [repeated measures ANOVA](Repeated-measures-ANOVA)) en [generalized estimating equations](Mixed-effects-modellen#wat-is-een-gee-model) (GEE). 

Repeated measurements ANOVA is een specifieke variant van mixed effects-modellen, specifiek voor [continue normaal verdeelde](KEUZE-TOETS#van-welk-type-is-mijn-data) afhankelijke variabelen die op vaste en dezelfde tijdstippen zijn gemeten in alle patiënten. 
Mixed effects-modellen en GEE-modellen zijn flexibeler dan de [repeated measures ANOVA](Repeated-measures-ANOVA) en zijn beschikbaar voor zowel continue normaal verdeelde afhankelijke variabelen, als voor bijvoorbeeld [dichotome](KEUZE-TOETS#van-welk-type-is-mijn-data) afhankelijke variabelen. Bovendien kunnen de mixed effects modellen, in tegenstelling tot de [repeated measures ANOVA](Repeated-measures-ANOVA) ook omgaan met een zekere mate van [missing values](Missing-values), namelijk wanneer de data [missing at random](Missing-values#welke-soorten-missing-values-zijn-er) zijn.

## Hoe bereken ik met SPSS handig een area under the curve bij veel herhaalde metingen?

*Ik wil graag van een bepaalde meting in de tijd, op verschillende tijdstippen gemeten, de 'area under the curve' bepalen. Ik kom er met SPSS niet uit. Ik moet er namelijk een stuk of 300 bepalen... heeft u nog een advies?*

Binnen SPSS kun je 'loops' gebruiken om bewerkingen of hercoderingen efficiënt uit te voeren. Je kunt de volgende [syntax](Syntax_for_calculating_AUC.doc) gebruiken, deze rekent per patiënt een area under the curve uit. Bovenaan het document staat beschreven hoe je de variabelen in SPSS moet hebben staan.

## Hoe kan ik data van 4 experimenten combineren?

*De experimenten die ik verricht, heb ik in 4 sessies opgesplitst, aangezien het niet behapbaar was alle samples in een keer te verwerken. Nu blijkt dat de vergelijkingsgroepen (verschillende diagnoses) binnen elke serie toch wel erg klein zijn en vraag ik me af of en hoe ik de data van de 4 series zou kunnen combineren.* 

Wat wel gebruikt wordt bij zulk soort settings is het toepassen van een factor-correctie. Zie ook de referentie naar de paper van Ruijter [<a href="#ref-Ruijter2006">1</a>] onderaan op deze pagina. Je kunt ook binnen een statistisch model een correctie voor de 'clustering'  binnen sessies meenemen, bijvoorbeeld door een [mixed](Mixed-effects-modellen) model of [repeated measures ANOVA](Repeated-measures-ANOVA) te gebruiken. Je beschouwt de experimenten dan als 'herhaalde metingen' binnen een sessie.

# Referenties

<ol>
<li><a id="ref-Ruijter2006"></a>Ruijter JM, Thygesen HH, Schoneveld OJ, Das AT, Berkhout B, and Lamers WH. <em>Factor correction as a tool to eliminate between-session variation in replicate experiments: application to molecular biology and retrovirology.</em> Retrovirology. 2006 Jan 6;3:2. <a href="https://doi.org/10.1186/1742-4690-3-2">DOI: 10.1186/1742-4690-3-2</a> | <a href="https://pubmed.ncbi.nlm.nih.gov/16398936/">PMID: 16398936</a></li>
<li><a id="ref-Gueorguieva2004"></a>Gueorguieva R and Krystal JH. <em>Move over ANOVA: progress in analyzing repeated-measures data and its reflection in papers published in the Archives of General Psychiatry.</em> Arch Gen Psychiatry. 2004 Mar;61(3):310-7. <a href="https://doi.org/10.1001/archpsyc.61.3.310">DOI: 10.1001/archpsyc.61.3.310</a> | <a href="https://pubmed.ncbi.nlm.nih.gov/14993119/">PMID: 14993119</a></li>
<li><a id="ref-West2009"></a>West BT. <em>Analyzing longitudinal data with the linear mixed models procedure in SPSS.</em> Eval Health Prof. 2009 Sep;32(3):207-28. <a href="https://doi.org/10.1177/0163278709338554">DOI: 10.1177/0163278709338554</a> | <a href="https://pubmed.ncbi.nlm.nih.gov/19679634/">PMID: 19679634</a></li>
</ol>

# Aanvullende bronnen

- Deze post van Jonathan Bartlett over [Odds ratios, collapsibility, marginal vs. conditional, GEE vs GLMMs](http://thestatsgeek.com/2017/05/11/odds-ratios-collapsibility-marginal-vs-conditional-gee-vs-glmms/) geeft aan wat het verschil is tussen GEE en GLMM (mixed model) aanpak bij binaire uitkomsten. 
- [The analysis factor - The Repeated and Random Statements in Mixed Models for Repeated Measures](http://www.theanalysisfactor.com/repeated-and-random-2/) info over het onderscheid tussen de repeated en de random statement in SPSS mixed.
- [The analysis factor](http://www.theanalysisfactor.com/repeated-measures-approaches/) info over de verschillende aanpakken voor herhaalde metingen: repeated measurements anova, marginal model, mixed model.
- [Robin Beaumont Heath Informatics course material](http://www.floppybunny.org/robin/web/virtualclassroom/stats/course2.html) Vrij te gebruiken cursusmateriaal over linear mixed models met uileg van specificatie in zowel SPSS als R, zie week 6 7 en 8. Inclusief bijbehorende Youtube instructiefilmpjes.

# Sofwaretips

- [GLLAMM](http://www.gllamm.org/) Een familie functies (vrij te downloaden/attachen) in [Stata](Statistische-software#stata), waarbij er opties zijn voor het modelleren van herhaaldelijk gemeten niet continue uitkomstmaten (dichotome, ordinale etc).
- [SuperMix](https://ssicentral.com/index.php/product/supermix/) Een standalone programma geschikt voor het modelleren van herhaaldelijk gemeten niet continue uitkomstmaten (dichotome, ordinale etc).

---

Klaar met lezen? Je kunt naar het [Overzicht](Overzicht) van alle statistische onderwerpen op deze wiki gaan of naar de pagina [Keuze toets](KEUZE-TOETS) voor hulp bij het uitzoeken van een geschikte toets of analyse. Wil je meer leren over biostatistiek? Volg dan de [AMC e-learning Practical Biostatistics](https://elearningbiostatistics.com). Vind je op deze pagina's iets dat niet klopt? Werkt een link niet? Of wil je bijdragen aan de wiki? Neem dan [contact](Meeschrijven) met ons op.

De wiki biostatistiek is een initiatief van de voormalige helpdesk statistiek van Amsterdam UMC, locatie AMC.
Medewerkers van Amsterdam UMC kunnen via [intranet](https://intranet.amc.nl/web/organisatie/clusters/afdelingsoverzicht/eds-consult.htm)
ondersteuning aanvragen.
