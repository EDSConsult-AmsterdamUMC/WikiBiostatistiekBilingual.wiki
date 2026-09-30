# Meta-analyse

Read this page in [English](Meta-analysis-EN).


## Inhoud

- [Wat is het verschil tussen een meta-analyse en een systematic review?](#wat-is-het-verschil-tussen-een-meta-analyse-en-een-systematic-review)
- [Welke software kan ik gebruiken om een meta-analyse uit te voeren?](#welke-software-kan-ik-gebruiken-om-een-meta-analyse-uit-te-voeren)
- [Ik wil de prevalentie (1 arm) over verschillende studies poolen, welke software is hiervoor beschikbaar?](#ik-wil-de-prevalentie-1-arm-over-verschillende-studies-poolen-welke-software-is-hiervoor-beschikbaar)
- [Hoe kan ik de gemiddelde en standaarddeviatie van een behandel- en een controlegroep poolen om de gemiddelde en standaarddeviatie van beide groepen samen te krijgen?](#hoe-kan-ik-de-gemiddelde-en-standaarddeviatie-van-een-behandel--en-een-controlegroep-poolen-om-de-gemiddelde-en-standaarddeviatie-van-beide-groepen-samen-te-krijgen)
- [Hoe kan ik twee gepaarde gemiddeldes beschreven in verschillende studies vergelijken?](#hoe-kan-ik-twee-gepaarde-gemiddeldes-beschreven-in-verschillende-studies-vergelijken)
- [Kan ik p-waardes in plaats van betrouwbaarheidsintervallen vermelden?](#kan-ik-p-waardes-in-plaats-van-betrouwbaarheidsintervallen-vermelden)
- [Kan ik medianen poolen?](#kan-ik-medianen-poolen)
- [Hoe kan ik een meta-analyse op kwaliteit van leven uitvoeren?](#hoe-kan-ik-een-meta-analyse-op-kwaliteit-van-leven-uitvoeren)
- [Hoe kan ik de resultaten van verschillende studies in mijn scriptie samenvatten?](#hoe-kan-ik-de-resultaten-van-verschillende-studies-in-mijn-scriptie-samenvatten)
- [Hoe kan ik een individual patient data meta-analyse uitvoeren?](#hoe-kan-ik-een-individual-patient-data-meta-analyse-uitvoeren)
- [Referenties](#referenties)
- [Informatie op andere websites](#informatie-op-andere-websites)

In een meta-analyse worden resultaten of data van verschillende studies samengevoegd om tot een meer betrouwbare uitspraak te komen [<a href="#ref-field2010">1</a>]. Als je overweegt om een meta-analyse uit te voeren, is het belangrijk om te beseffen dat je geavanceerd statistische technieken nodig hebt. Het is aan te raden om hiervoor ten minste een [inleidende cursus statistiek](Cursusmateriaal) en het liefst ook een geavanceerde cursus of een cursus specifiek gericht op meta-analyse te volgen.  

## Wat is het verschil tussen een meta-analyse en een systematic review?

De term [systematic review](Systematische-reviews) heeft vooral van doen met het systematisch literatuur zoeken, beoordelen en beschrijven. Een meta-analyse is een statistische analyse waarbij de, meestal samengevatte, resultaten van verschillende studies gecombineerd worden tot een 'overall' resultaat. Dit heeft dus meer te maken met het doen van bepaalde berekeningen waarbij de resultaten van ieder van de gevonden studies input is. Soms worden de studieresultaten van verschillende studies gecombineerd waarbij er van iedere studie niet de samengevatte resultaten als input dienen, maar waarbij er van iedere studie van iedere patiënt informatie is. Het poolen van dergelijke per-patiënt data wordt aangeduid als een 'individual patient data' meta-analyse. Het tutorial artikel *How to do a meta-analysis* [<a href="#ref-field2010">1</a>] geeft stap voor stap aan hoe je een meta-analyse uitvoert.

## Welke software kan ik gebruiken om een meta-analyse uit te voeren?

Er zijn [opties in diverse softwarepakketten](Statistische-software#meta-analyses) om de berekeningen uit te voeren.

## Ik wil de prevalentie (1 arm) over verschillende studies poolen, welke software is hiervoor beschikbaar?

Je kunt deze analyse uitvoeren in [R](Statistische-software) gebruik makend van de *metaprop* functie uit de package *meta*. 

## Hoe kan ik de gemiddelde en standaarddeviatie van een behandel- en een controlegroep poolen om de gemiddelde en standaarddeviatie van beide groepen samen te krijgen?

*Voor een review wil ik voor een overzicht van de geconcludeerde artikelen de gemiddelde en standaarddeviatie van de gehele studie populatie beschrijven. In de artikelen staat echter vaak een aparte gemiddelde en standaarddeviatie voor de behandel- en een voor de controlegroep. Hoe kan ik hiermee een gemiddelde en standaarddeviatie van de gehele studiepopulatie berekenen?*

Stel we noemen de gemiddelde en standaarddeviatie van de controlegroep $`m_1`$ en $`s_1`$ en de mean en standaarddeviatie van de behandelgroep $`m_2`$ en $`s_2`$. Zeg dat de controle groep $`n_1`$ patiënten bevat en de behandelgroep $`n_2`$. De gemiddelde van de twee groepen samen $m$ is dan simpel een gewogen gemiddelde van de twee gemiddelden:

$`m = \frac{(n_1*m_1+n_2*m_2)}{(n_1+n_2)}`$

Voor het berekenen van de gepoolde standaarddeviatie is meer nodig. Hiervoor kun je de volgende formules aanhouden. Het is hierbij belangrijk om te weten dat de variantie gelijk is aan de standaarddeviatie in het kwadraat, oftwel $`\operatorname{Var}_{1}=s_{1}^{2}`$ en $`\operatorname{Var}_{2}=s_{2}^{2}`$. Dan is

$`\operatorname{Var} = \frac{(n_{1}*\operatorname{Var}_{1}+n_{2}*\operatorname{Var}_{2}+n_{1}*(m_{1}-m)^{2}+n_{2}*(m_{2}-m)^{2})}{(n_{1}+n_{2})}`$

Tenslotte kan je de standard deviatie van beide groepen samen, $s$ krijgen door de wortel te nemen: $s = \sqrt{\operatorname{Var}}$.

## Hoe kan ik twee gepaarde gemiddeldes beschreven in verschillende studies vergelijken?

*Voor een systematic review over een bepaalde chirurgische ingreep heb ik data verzameld uit 5 publicaties. Door deze ingreep neemt de hypertrofie, uitgedrukt in gram, een continue variabele af. In deze 5 studies is de gemiddeld preoperatieve hypertrofie bekend met een standaarddeviatie. Ook de gemiddelde hypertrofie na follow-up is bekend, ook met standaarddeviatie. Alle studies laten een afname in de gemiddelde hypertrofie zien na de ingreep. Nu vragen wij ons af of het mogelijk is om aan te geven of de afname significant is. Ik denk dat ik de ruwe data zou moeten hebben zodat ik een [paired t-test](T-toets#gepaarde-t-toets) kan doen. De ruwe data heb ik echter niet. Hoe kan ik de afname gerapporteerd in de verschillende studies testen?*

Om hier een formele toets op te kunnen doen, is er naast de gemiddelde + sd preoperatief en na follow up inderdaad nog extra informatie nodig. Door het gepaarde design heb je gegevens nodig over de mate van correlatie tussen de voor en de nameting. Je zou dat af kunnen leiden als de artikelen bovenop de genoemde mean en sd’s nog een van de volgende zaken vermelden:

- gemiddeld verschil tussen voor en na + sd of se

- of: toetsresultaat, bijv een [paired t-test](T-toets#gepaarde-t-toets): t-statistic of p-waarde is voldoende

Zie ook [Deel 16.1.3.2 van het Cochrane-handboek](http://handbook.cochrane.org/chapter_16/16_1_3_2_imputing_standard_deviations_for_changes_from_baseline.htm) voor verdere uitleg. De [paired t-test](T-toets#ongepaarde-t-toets) kan inderdaad niet. Een mogelijke analyse zou een meta-analyse zijn op basis van changes + sd’s (die je dus eventueel kunt afleiden uit se’s of gepaarde test statistics).

## Kan ik p-waardes in plaats van betrouwbaarheidsintervallen vermelden?

*Ik ben bezig met een systematic review over het effect van een interventie op een dichotome uitkomst. Ik wil in mijn artikel graag een tabel met odds ratio's van univariate analyses weergeven, maar deze staan niet in alle artikelen van de geïncludeerde studies. De p-waardes staan er wel in. We hebben met de informatie in de artikelen wel de Odd's ratio berekend, maar we missen dan de betrouwbaarheidsintervallen. Is het aan te raden om de p-waarde in plaats van het betrouwbaarheidsinterval weer te geven?*

Het is beter om een uniforme weergave in een artikel na te streven en dus voor alle studies de betrouwbaarheidsintervallen te vermelden. Als het lukt om de odds ratio’s te berekenen, heb je waarschijnlijk ook voldoende informatie om de betrouwbaarheidsintervallen zelf te berekenen, zie bijvoorbeeld [<a href="#ref-morris1988">2</a>].

## Kan ik medianen poolen?

*Voor een review wil ik graag waarden voor mediaan overlevingsduur uit de literatuur poolen. Welke mogelijkheden zijn er hiervoor? Hazard ratio’s worden meestal niet gerapporteerd en een individuele patiënt data meta-analyse is niet mogelijk. Is het omrekenen van de mediaan naar gemiddelde en vervolgens te poolen statistisch correct in deze situatie? Is er een mogelijkheid om de mediaan van de medianen te berekenen?*

Onderzoekers hebben methoden ontwikkeld om de gemiddelde en standaarddeviatie op basis van de mediaan, range en steekproefgrootte te berekenen [<a href="#ref-huzo2005">3</a>]. Echter  in het algemeen wordt de mediaan en interkwartiele range (in plaats van de gemiddelde en standaarddeviatie) juist gerapporteerd omdat de uitkomst (hier overlevingsduur) geen normale verdeling volgt. De gemiddelde en standaarddeviatie geven dus geen goede weergave van de verdeling. Andere onderzoekers zeggen wel een verbetering hierin te hebben bereikt [<a href="#ref-wan2014">4</a>]. De kwaliteit van de schattingen lijkt echter ook niet optimaal te zijn bij een niet-normale verdeling.

Er zijn wel methoden ontwikkeld om gepoolde schatters van medianen te krijgen, maar er wordt ook meteen aangegeven dat ze niet helemaal goed zijn [<a href="#ref-michiels2005">5</a>]. De technische details zijn in een paper (ref 22 van [<a href="#ref-michiels2005">5</a>]) dat niet makkelijk verkrijgbaar is. Andere onderzoekers stellen een andere methode voor, maar geven helaas weinig technische details [<a href="#ref-zang2013">6</a>]. Er is helaas geen eenvoudige manier om op een goede manier hierover een meta-analyse uit te voeren. De eenvoudige optie is om de uitkomsten van de verschillende studies te beschrijven.

## Hoe kan ik een meta-analyse op kwaliteit van leven uitvoeren?

*Ik ben bezig met een systematic review waarbij een van de uitkomsten kwaliteit van leven is. In vijf artikelen wordt kwaliteit van leven als uitkomstmaat beschreven. Het lastige is dat ze hiervoor verschillende algemene en ziektespecifieke vragenlijsten gebruiken. Kan ik deze op de een of andere manier aan elkaar gelijk stellen en hier toch een meta-analyse van maken?*

In deze situatie kiest men er vaak voor om de uitkomsten van de verschillende studies om te zetten naar een maat voor effectgrootte, zoals bijvoorbeeld  de standardized mean difference (gemiddelde verschil tussen twee groepen gedeeld door de standaarddeviatie van dit verschil). Het kan echter moeilijk zijn om een klinische betekenis aan deze maat te geven. Onderzoekers hebben verschillende oplossingen hiervoor gevonden [<a href="#ref-thorland2011">7</a>].

## Hoe kan ik de resultaten van verschillende studies in mijn scriptie samenvatten?

*Ik schrijf een scriptie en heb al een systematische review uitgevoerd. Ik wil nu de resultaten uit de verschillende studies samenvatten, maar ik heb onvoldoende statistische kennis om een meta-analyse uit te voeren. Wat kan ik doen en wat moet ik vooral niet doen?*

Veel studenten moeten in de loop van hun studie een of meer systematische reviews schrijven. Vaak lopen ze ertegenaan dat ze de resultaten van de verschillende studies willen samenvatten, maar dat hun kennis van de statistiek nog niet voldoende is om een meta-analyse op de juiste manier uit te voeren. Er zijn mogelijkheden, maar ook valkuilen.  

- Je kunt de resultaten van de verschillende studies in de tekst van je scriptie samenvatten. Bij een kleine aantal studies kan dit al voldoende zijn. Bij een grotere aantal studies, kan je naast het beschrijven van alle studies bij elkaar, subgroepen van studies beschrijven. Mogelijk is het voor jouw vraagstelling interessant om de studies op "gezonde" en "zieke" mensen apart te beschrijven. Of geeft het meer inzicht als je de methodologisch gezien "goede" studies apart toelicht.

- Het kan goed zijn om je resultaten steeds op basis van dezelfde eenheden en aantal cijfers achter de komma te rapporteren. Dit maakt het eenvoudiger voor de lezer om alle informatie te vergelijken. Het is goed mogelijk dat je de resultaten uit sommige studies in andere eenheden zal moeten omzetten. Denk bijvoorbeeld om het omzetten van serum glucose van mg/dL in mmol/L. Gebruik hiervoor een standaard waarde uit het vakgebied en vermeld ook in je methoden hoe je dit hebt gedaan.

- Vaak vermelden niet alle studies alle informatie die je zoekt. Het is niet erg om aan te geven dat een bepaalde stuk informatie niet beschikbaar is. Maar het is goed om na te gaan of je deze informatie kan achterhalen. Soms wordt meer informatie in supplementary tables bij het betreffende publicatie gepresenteerd of wordt een groep patiënten in een andere publicatie uitgebreider beschreven. Maar het kan ook mogelijk zijn om een waarde, zoals een [standaardfout, standaarddeviatie](Standaardfout-standard-error) of [betrouwbaarheidsinterval](Betrouwbaarheidsinterval), te herleiden uit [andere waarden](Meta-analyse#kan-ik-p-waardes-in-plaats-van-betrouwbaarheidsintervallen-vermelden) in een publicatie. 

- Bij een grotere aantal studies kan een tabel meer inzicht in de resultaten van de verschillende studies geven. Hieronder zie je een voorbeeld van een tabel waarbij de uitkomst van interesse is de serum glucose bij opname in het ziekenhuis. In dit voorbeeld zijn de studies gerangschikt op het aantal patiënten. Maar het kan ook inzichtelijk zijn om de studies op een andere kenmerk te rangschikken. Je kunt denken aan jaar van publicatie, de score op een instrument om de kwaliteit van de studie in kaart te brengen of een patiëntkenmerk, zoals de proportie patiënten met diabetes of de patiënten wel of niet nuchter bij opname waren.   

<table>
<tr>
  <th colspan="5" align="center"></th>
  <th colspan="3" align="center">Serum glucose (mmol/L) on hospital admission</th>
</tr>
<tr>
  <td width="120"><strong>First author and year of publication</strong></td>
  <td width="120"><strong>Total number of patients</strong></td>
  <td width="120"><strong>Number of patients with diabetes</strong></td>
  <td width="120"><strong>Proportion of patients with diabetes</strong></td>
  <td width="120"><strong>Fasting on admission</strong></td>
  <td width="120"><strong>Mean</strong></td>
  <td width="120"><strong>Standard deviation</strong></td>
  <td width="120"><strong>95% Confidence interval for the mean</strong></td>
</tr>
<tr>
  <td align="left">Koopman, 2013</td>
  <td align="right">1096</td>
  <td align="right">94</td>
  <td align="right">0.09</td>
  <td align="left">Yes</td>
  <td align="right">4.6</td>
  <td align="right">2.1</td>
</tr>
<tr>
  <td align="left">Buurman, 2011</td>
  <td align="right">532</td>
  <td align="right">0</td>
  <td align="right">0.00</td>
  <td align="left">Yes</td>
  <td align="right">5.5</td>
  <td align="right">3.0</td>
</tr>
<tr>
  <td align="left">Smit, 2011</td>
  <td align="right">789</td>
  <td align="right">562</td>
  <td align="right">0.71</td>
  <td align="left">Yes</td>
  <td align="right">7.5</td>
  <td align="right">5.9</td>
</tr>
<tr>
  <td align="left">Jansen, 2015</td>
  <td align="right">372</td>
  <td align="right">102</td>
  <td align="right">0.27</td>
  <td align="left">No</td>
  <td align="right">8.3</td>
  <td align="right">5.1</td>
</tr>
<tr>
  <td align="left">van de Berg, 2009</td>
  <td align="right">104</td>
  <td align="right">Unknown</td>
  <td align="right">Unknown</td>
  <td align="left">Unknown</td>
  <td align="right">6.7</td>
  <td align="right">3.7</td>
</tr>
<tr>
  <td align="left">Bakker, 1996</td>
  <td align="right">57</td>
  <td align="right">57</td>
  <td align="right">1.00</td>
  <td align="left">No</td>
  <td align="right">16.3</td>
  <td align="right">10.1</td>
</tr>
<tr>
  <td align="left">Meijer, 1973</td>
  <td align="right">45</td>
  <td align="right">Unknown</td>
  <td align="right">Unknown</td>
  <td align="left">Yes</td>
  <td align="right">4.8</td>
  <td align="right">1.7</td>
</tr>
<tr>
  <td align="left">Visser, 1981</td>
  <td align="right">30</td>
  <td align="right">10</td>
  <td align="right">0.33</td>
  <td align="left">Unknown</td>
  <td align="right">10.4</td>
  <td align="right">5.1</td>
</tr>
</table>

- Een forest plot kan nog inzichtelijker zijn dan een tabel [<a href="#ref-lewis2001">8</a>]. Als je geen meta-analyse uitvoert, kan je onderaan geen samenvattende maat geven, maar je kunt wel de betrouwbaarheidsintervallen voor alle studies onder elkaar zetten. Ook hier kan het informatief zijn om de studies op een bepaalde manier in groepen te presenteren. 
- Als je geïnteresseerd bent in een associatie tussen twee uitkomsten, bijvoorbeeld de proportie patiënten met diabetes en de gemiddelde bloed glucose bij ziekenhuisopname, overweeg een [bubble chart](https://en.wikipedia.org/wiki/Bubble_chart) te maken.

## Hoe kan ik een individual patient data meta-analyse uitvoeren?

De aanwijzigen in dit artikel kunnen nuttig zijn [<a href="#ref-riley2015">9</a>].

## Referenties

<ol>
<li><a id="ref-field2010"></a>Field AP, Gillett R. How to do a meta-analysis. Br J Math Stat Psychol. 2010 Nov;63(Pt 3):665-94. <a href="http://dx.doi.org/10.1348/000711010X502733">DOI 10.1348/000711010X502733</a></li>
<li><a id="ref-morris1988"></a>Morris JA, Gardner MJ. Calculating confidence intervals for relative risks (odds ratios) and standardised ratios and rates. Br Med J (Clin Res Ed). 1988 May 7;296(6632):1313-6. <a href="http://www.ncbi.nlm.nih.gov/pubmed/3133061">http://www.ncbi.nlm.nih.gov/pubmed/3133061</a></li>
<li><a id="ref-huzo2005"></a>Hozo SP, Djulbegovic B, Hozo I. Estimating the mean and variance from the median, range, and the size of a sample. BMC Med Res Methodol. 2005 Apr 20;5:13. <a href="http://dx.doi.org/10.1186/1471-2288-5-13">DOI 10.1186/1471-2288-5-13</a></li>
<li><a id="ref-wan2014"></a>Wan X, Wang W, Liu J, Tong T. Estimating the sample mean and standard deviation from the sample size, median, range and/or interquartile range. BMC Med Res Methodol. 2014 Dec 19;14:135. <a href="http://dx.doi.org/10.1186/1471-2288-14-135">DOI 10.1186/1471-2288-14-135</a></li>
<li><a id="ref-michiels2005"></a>Michiels S, Piedbois P, Burdett S, Syz N, Stewart L, Pignon JP. Meta-analysis when only the median survival times are known: a comparison with individual patient data results.  Int J Technol Assess Health Care. 2005 Winter;21(1):119-25. <a href="http://www.ncbi.nlm.nih.gov/pubmed/15736523">http://www.ncbi.nlm.nih.gov/pubmed/15736523</a></li>
<li><a id="ref-zang2013"></a>Zang J, Xiang C, He J. Synthesis of median survival time in meta-analysis. Epidemiology. 2013 Mar;24(2):337-8. <a href="http://dx.doi.org/10.1097/EDE.0b013e318282a66c">DOI 10.1097/EDE.0b013e318282a66c</a></li>
<li><a id="ref-thorland2011"></a>Thorlund K, Walter SD, Johnston BC, Furukawa TA, Guyatt GH. Pooling health-related quality of life outcomes in meta-analysis—a tutorial and review of methods for enhancing interpretability. Research Synthesis Methods. 2011; 2(3): 188–203. <a href="http://dx.doi.org/10.1002/jrsm.46">DOI 10.1002/jrsm.46</a></li>
<li><a id="ref-lewis2001"></a>Lewis S, Clarke M. Forest plots: trying to see the wood and the trees. BMJ 2001;322:1479. <a href="http://dx.doi.org/10.1136/bmj.322.7300.1479">DOI 10.1136/bmj.322.7300.1479</a></li>
<li><a id="ref-riley2015"></a>Riley RD, Price MJ, Jackson D, Wardle M, Gueyffier F, Wang J, Staessen JA, White IR. Multivariate meta-analysis using individual participant data. Research Synthesis Methods. 2015; 6(2): 157–174. <a href="http://dx.doi.org/10.1002/jrsm.1129">DOI 10.1002/jrsm.1129</a></li>
<li><a id="ref-thompson2002"></a>Thompson SG, Higgins JPT. How should meta-regression analyses be undertaken and interpreted? Stat Med. 2002 Jun 15;21(11):1559-73. <a href="http://dx.doi.org/10.1002/sim.1187">DOI 10.1002/sim.1187</a></li>
</ol>

## Informatie op andere websites

- De [PRISMA (Preferred Reporting Items for Systematic Reviews and Meta-Analyses) statement](http://www.prisma-statement.org/) geeft aan wat je minimaal in een systematische review of meta-analyse moet opnemen. Er zijn een aantal extensies van de PRISMA statement. Deze kunnen nuttig zijn bij sommige studies.
- De [Cochrane Handbook for Systematic Reviews of Interventions](http://handbook.cochrane.org/) geeft uitgebreide informatie over het uitvoeren van een meta-analyse.
- [Cochrane Netherlands](http://netherlands.cochrane.org/) ondersteunt auteurs van Cochrane reviews, maakt systematische reviews in opdracht, geeft  methodologisch advies, verzorgt scholing en doet wetenschappelijk onderzoek naar de methoden van evidence based medicine en systematische reviews. Ook geeft deze organisatie overzichten van [beoordelingsformulieren voor verschillende typen studies](http://netherlands.cochrane.org/beoordelingsformulieren-en-andere-downloads) en van [veelgestelde vragen](http://netherlands.cochrane.org/veelgestelde-vragen). 
- [Wikipedia](https://en.wikipedia.org/wiki/Meta-analysis) heeft een uitgebreid artikel over meta-analyses.

---

Klaar met lezen? Je kunt naar het [Overzicht](Overzicht) van alle statistische onderwerpen op deze wiki gaan of naar de pagina [Keuze toets](KEUZE-TOETS) voor hulp bij het uitzoeken van een geschikte toets of analyse. Wil je meer leren over biostatistiek? Volg dan de [AMC e-learning Practical Biostatistics](https://elearningbiostatistics.com). Vind je op deze pagina's iets dat niet klopt? Werkt een link niet? Of wil je bijdragen aan de wiki? Neem dan [contact](Meeschrijven) met ons op.

De wiki biostatistiek is een initiatief van de voormalige helpdesk statistiek van Amsterdam UMC, locatie AMC.
Medewerkers van Amsterdam UMC kunnen via [intranet](https://intranet.amc.nl/web/organisatie/clusters/afdelingsoverzicht/eds-consult.htm)
ondersteuning aanvragen.
