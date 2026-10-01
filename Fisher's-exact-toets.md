# Fisher's exact toets

Read this page in [English](Fisher's-exact-test-EN).

> **Auteur:** dr. ir. N. van Geloven  
> **Co-auteur:** dr. R. Holman  
> [Auteurschap op deze site](Auteurschap)

## Inhoud

- [Wanneer gebruik ik Fisher's exact test?](#wanneer-gebruik-ik-fishers-exact-test)
- [Moet ik Chi-kwadraat of Fisher's exact toetsen gebruiken?](#moet-ik-chi-kwadraat-of-fishers-exact-toetsen-gebruiken)
- [Ik heb in mijn controlearm 0 events, kan ik het verschil tussen beide armen nog wel toetsen?](#ik-heb-in-mijn-controlearm-0-events-kan-ik-het-verschil-tussen-beide-armen-nog-wel-toetsen)
- [Ik heb in mijn controlearm 0 events, hoe reken ik nu de odds ratio uit?](#ik-heb-in-mijn-controlearm-0-events-hoe-reken-ik-nu-de-odds-ratio-uit)
- [Waar vind ik Fisher's exact test in SPSS?](#waar-vind-ik-fishers-exact-test-in-spss)
- [Ik heb meer dan twee categorieën. Kan ik dan ook Fisher's exact toets gebruiken?](#ik-heb-meer-dan-twee-categorieën-kan-ik-dan-ook-fishers-exact-toets-gebruiken)
- [Ik krijg iedere keer een andere p-waarde uit mijn Fisher exact toets, hoe kan dat?](#ik-krijg-iedere-keer-een-andere-p-waarde-uit-mijn-fisher-exact-toets-hoe-kan-dat)
- [Mijn calculator geeft een andere 2-zijdige p-waarde uit de Fisher exact test dan SPSS, hoe kan dat?](#mijn-calculator-geeft-een-andere-2-zijdige-p-waarde-uit-de-fisher-exact-test-dan-spss-hoe-kan-dat)
- [Moet ik een tweezijdig p-waarde of twee keer de eenzijdig p-waarde vermelden?](#moet-ik-een-tweezijdig-p-waarde-of-twee-keer-de-eenzijdig-p-waarde-vermelden)
- [Kan ik Fisher's exact toets ook bij grotere steekproeven gebruiken?](#kan-ik-fishers-exact-toets-ook-bij-grotere-steekproeven-gebruiken)
- [Referenties](#referenties)

Fisher's exact toets beoordeelt of het verschil tussen proporties werkelijk bestaat of slechts "toevallig" is.

## Wanneer gebruik ik Fisher's exact test?

Fisher's exact test kan gebruikt worden om te toetsen of het verschil tussen twee proporties in een klassieke 2x2 tabel significant is. Dergelijke tabellen worden meestal geanalyseerd met een [Chi-kwadraat toets](Chi-kwadraat-toets). Traditioneel wordt er voor de Fisher's exact test gekozen ipv een Chi-kwadraat wanneer er lage aantallen (geobserveerde count ~<10 of expected count <5) in de 2x2 tabel voorkomen. De Chi-kwadraat test is dan niet meer nauwkeurig. Omdat Fisher's Exact test in de huidige statistische pakketten even snel uitgerekend kan worden als een chi-kwadraat test is er geen bezwaar meer om deze exacte test (chi-kwadraat gebruikt een benadering) altijd te gebruiken bij het analyseren van een 2x2 tabel. Er bestaat ook een generalisatie van de Fisher Exact test (de Fisher-Freeman-Halton test) naar een (grotere) m x n tabel. In het algemeen zal de Chi-kwadraat toets minder conservatief (sneller significant) toetsen dan de Fisher's exact toets. 

Voorbeeld van een klassieke 2x2 tabel:

<table>
<tr>
  <td align="left" width="70"></td>
  <td align="right" width="70">Cases</td>
  <td align="right" width="70">Controls</td>
  <td align="right" width="70">Totaal</td>
</tr>
<tr>
  <td>Mannen</td>
  <td align="right" style="background:#faecc8"><mark>0</mark></td>
  <td align="right" style="background:#faecc8"><mark>10</mark></td>
  <td align="right">10</td>
</tr>
<tr>
  <td>Vrouwen</td>
  <td align="right" style="background:#faecc8"><mark>12</mark></td>
  <td align="right" style="background:#faecc8"><mark>2</mark></td>
  <td align="right">14</td>
</tr>
<tr>
  <td>Totaal</td>
  <td align="right">12</td>
  <td align="right">12</td>
  <td align="right">24</td>
</tr>
</table>

## Moet ik Chi-kwadraat of Fisher's exact toetsen gebruiken?

*Voor mijn onderzoek heb ik een aantal uitkomsten geanalyseerd met Chi-kwadraat (X<sup>2</sup>)-testen. Het is niet een heel grote studie (75 patiënten), dus de aantallen patiënten met de symptomen waar het om gaat zijn soms klein. In principe heb ik X<sup>2</sup>-testen gebruikt, alleen in het geval van een "expected count" van minder dan 5 in 20% of meer van de cellen in de tabel heb ik een Fisher's exact test gedaan. Nu doen we deze studie samen met een sponsor en zij hebben ook statistische analyses gedaan. Ik kreeg net de resultaten en zij blijken voor alle uitkomsten Fisher's exact testen gedaan te hebben (ipv X<sup>2</sup>). Dit is nogal jammer want een aantal statistisch significante uitkomsten die ik vond met de X<sup>2</sup>-testen (en die allemaal in dezelfde richting wezen dus leken te kloppen) zijn nu net niet significant meer (tenminste niet als je de uitkomsten van de two-tailed Fisher neemt, zoals de sponsor heeft gedaan). Wat is jullie mening hierover?*

De sponsor heeft een punt: Fisher's exact-toets is nauwkeuriger dan de X<sup>2</sup>-toets en kan tegenwoordig even gemakkelijk uitgerekend worden. In het algemeen: de uitkomst/interpretatie van je studie zou niet moeten hangen om een p-waarde van 0.04 of 0.06, er zijn veel belangrijkere punten te maken dan het wel of niet onder de 0.05 uitkomen van een p-waarde.

## Ik heb in mijn controlearm 0 events, kan ik het verschil tussen beide armen nog wel toetsen?

*Ik heb het voorkomen van hyperthyreoidie bij patienten met veneuze trombose vs controles bekeken. Van de 173 cases hadden 3 patienten een hyperthyreoidie vs 0 van de 344 controles. Statische analyse met behulp van de Fisher's exact test toont dat hyperthyreoidie en veneuze trombose vaker samen voorkomen dan op basis van toeval verwacht kan worden (p=0.037). Volgens een van mijn professoren kunnen bovenstaande getallen echter geen significant verschil opleveren. Kan ik Fisher's exact test wel gebruiken in dit geval?*

Jouw berekeningen kloppen: 3 uit 173 (1.7%) is significant verschillend van 0 uit 344 (0%) en de p-waarde is inderdaad 0.037. Ik kan me de scepsis van de prof wel voorstellen want 3 events is natuurlijk niet heel veel, maar misschien helpt het als je benadrukt dat 0 events uit 344 observaties al behoorlijk veel evidence geeft dat de event-rate in de controls heel erg laag is; feitelijk loopt het 95% [betrouwbaarheidsinterval](Betrouwbaarheidsinterval) nul tot 1.07%, dus de kans dat het in de buurt van de 1.7% ligt is heel erg gering. Je zult wellicht dezelfde scepsis ontmoeten als je dit resultaat wilt publiceren, dus misschien moet je nog wat meer evidence verzamelen.

## Ik heb in mijn controlearm 0 events, hoe reken ik nu de odds ratio uit?

*Ik heb een 0 in een aantal 2x2 tabellen waardoor ik geen OR kan berekenen. Wat is de gebruikelijke oplossing hiervoor?*

De meest gebruikte methode om toch een OR te kunnen uitrekenen, waneer een van de cellen in de tabel nul is, is bij ALLE cellen 0.5 op te tellen. Dit resulteert waarschijnlijk wel in een groter betrouwbaarheidsinterval. Een referentie voor deze correctie en de SE is: Agresti A (1990) Categorical Data Analysis. John Wiley & sons, New York.
p. 54.

## Waar vind ik Fisher's exact test in SPSS?

Je vindt de test in SPSS 28 onder Analyse->Descriptive Statistics->Crosstabs. Vink onder de knop "Statistics..." Chi-square aan. Wanneer er voor beide opgegeven variabelen slechts 2 categorieën zijn (en het dus gaat om een 2x2 tabel), krijg je naast de Chi-kwadraat toets automatisch ook Fisher's exact test in de output. Bij een (grotere) m x n tabel moet er onder het kopje Exact... aanvullend gevraagd worden om een Monte Carlo of Exact berekening.

## Ik heb meer dan twee categorieën. Kan ik dan ook Fisher's exact toets gebruiken?

Strikt genomen, nee. Maar de Fisher-Freeman-Halton exact toets is een uitbreiding van Fisher's exact toets naar de situatie waarin een of beide variabelen meer dan twee categorieën hebben [<a href="#ref-freeman1951">1</a>]. Je kunt [hier](http://www-01.ibm.com/support/docview.wss?uid=swg21479647) meer lezen over het uitvoeren van de Fisher-Freeman-Halton exact toets.

## Ik krijg iedere keer een andere p-waarde uit mijn Fisher exact toets, hoe kan dat?

*Voor een van mijn deelvragen wil ik bepalen of er een verschil is voor het aantal voorgeschreven medicijnen tussen verschillende bloostellingsgroepen. Ik wilde dit weergeven in een  8 x 13 tabel. Waarbij van elk voorkomend aantal medicijnen het percentage wordt weergegeven. De aantallen zijn volgens mij ongepaard en discreet omdat er alleen hele getallen als uitkomst kunnen voorkomen. Als ik dan op wikistatistiek kijk bij '[keuze toets](KEUZE-TOETS)' zou ik een Chi-kwadraat toets kunnen doen. Omdat sommige cellen kleine aantallen bevatten (ook wel eens 0) dacht ik dat het beter was om een Fisher's exact test te doen. Maar als ik de toets herhaal blijkt de uitkomst van de Fisher's exact test steeds te veranderen. De uitkomst van de Chi-kwadraat toets blijft hetzelfde en ik heb tussendoor ook niets aan de data veranderd. Gebruik ik de verkeerde test en kan ik toch beter de Chi-kwadraat test gebruiken?*

Voor het berekenen van de Fisher exact test bij een tabel groter dan 2x2 kun je in SPSS kiezen uit 2 berekenmethoden. Een is de 'exacte', omdat deze lang kan duren kun je aangeven hoelang je max wilt dat er gerekend wordt. De tweede is een 'monte carlo' simulatie. Hierbij wordt er gebruik gemaakt van simulatie. Bij simulatie kan er bij iedere run net op basis van toeval een andere set gesimuleerd worden en kun je dus bij iedere run een ander antwoord krijgen. Dat verklaart waarschijnlijk jouw observatie. Je zou de analyse eens met de instelling 'exact' kunnen draaien. Let overigens op dat bij grote tabellen met lage frequenties er wellicht weinig power is om verschillen te vinden. Het samenvoegen van categorien is soms nodig om meer krachtige vergelijkingen te doen.

## Mijn calculator geeft een andere 2-zijdige p-waarde uit de Fisher exact test dan SPSS, hoe kan dat?

In sommige calculators (oa op [www.openepi.com](http://www.openepi.com)) wordt de 2-zijdige p-waarde van de Fisher exact test benaderd door 2 maal de eenzijdige p-waarde te berekenen. Dit is een te grove benadering, de Fisher exact test statistic heeft in het algemeen geen symmetrische sampling distributie. Dat betekent dat de kans op de geobserveerde 2x2 tabel of tabellen met een extremer verschil in proporties niet gelijk hoeft te zijn een vergelijkbare tabellen waarbij het verschil de andere kant op valt. De asymetrie treedt vooral op bij lage tellingen. SPSS maakt wel de juiste (asymetrische) 2-zijdige p-waarde. 

## Moet ik een tweezijdig p-waarde of twee keer de eenzijdig p-waarde vermelden?

*Een reviewer van mijn manuscript schrijft dat ik de tweezijdig p-waarde beter niet kan rapporteren. Hij schrijft dat ik in plaats hiervan twee keer de eenzijdig p-waarde zou moeten rapporteren. Wat kan ik het beste gebruiken?*

Het lijkt alsof de reviwer naar de “centraal” Fisher's exact toets verwijst [<a href="#ref-fay2010">2</a>]. Men definieert de p-waarde hiervan als twee keer de kleinste van de eenzijdige p-waardes, met een met een maximum van 1. Deze manier om de p-waarde te berekenen vormt een manier om inconsistenties tussen wiskundige definities voor exacte betrouwbaarheidsintervallen en p-waardes op te lossen. Je kunt overwegen om de p-waardes op deze manier te berekenen en een referentie naar het artikel in je manuscript op te nemen.

## Kan ik Fisher's exact toets ook bij grotere steekproeven gebruiken?

*Onlangs las ik dat er geen bezwaar is om de Fisher's exact test altijd te gebruiken bij het analyseren van een 2 bij 2 tabel. Dit is nieuw voor mij, aangezien ik bij eerdere statistiek cursussen geleerd heb dat de Fisher's exact test alleen gebruikt wordt bij lage getallen in de 2 bij 2 tabel, en dat bij grotere samples de chi-kwadraat test de voorkeur geniet.*

Fisher’s exact test is – zoals de naam zeg – een exacte toets. De p-waarde die je hieruit krijgt wordt exact berekend. In de tijd dat deze toets is ontwikkeld (1922 was de eerste publicatie hierover) bestonden computers niet en deze berekeningen namen veel tijd in beslag omdat ze handmatig (letterlijk met potlood en papier) moesten plaatsvinden. Daarom waren resultaten over benaderingen hiervan (zoals de Chi-kwadraat test) van belang. De Chi-kwadraat test is makkelijker te berekenen. De chi-squared-test is echter alleen onder bepaalde omstandigheden een goede benadering van de exacte test. Maar ook als de benadering goed is, blijft het een benadering. Tot 10 tot 15 jaar geleden vroeg het berekenen van Fisher's exact test nog erg veel van de computers van destijds. Maar met de computers van nu is het geen probleem om exacte p-waardes te berekenen, ook voor vrij grote steekproeven. Er is dus nu minder bezwaar om deze waardes gewoon te berekenen, tenzij je meer dan een paar duizend regels in je dataset hebt.

## Referenties

<ol>
<li><a id="ref-freeman1951"></a>Freeman GH, Halton TR. Note on exact treatment of contingency, goodness-of-fit and other problems of significance. Biometrika. 1951; 38: 141-149. <a href="http://www.ncbi.nlm.nih.gov/pubmed/14848119">Pubmed</a></li>
<li><a id="ref-fay2010"></a>Fay MP. Confidence intervals that match Fisher's exact or Blaker's exact tests. Biostatistics. 2010 Apr;11(2):373-4. <a href="http://dx.doi.org/10.1093/biostatistics/kxp050">DOI 10.1093/biostatistics/kxp050</a></li>
</ol>

- Agresti A (1990) Categorical Data Analysis. John Wiley & sons, New York.
- Mehta, C. R.& Patel, N. R. 1997. Exact inference in categorical data. Biometrics, 53(1), 112-117.

---

Klaar met lezen? Je kunt naar het [Overzicht](Overzicht) van alle statistische onderwerpen op deze wiki gaan of naar de pagina [Keuze toets](KEUZE-TOETS) voor hulp bij het uitzoeken van een geschikte toets of analyse. Wil je meer leren over biostatistiek? Volg dan de [AMC e-learning Practical Biostatistics](https://elearningbiostatistics.com). Vind je op deze pagina's iets dat niet klopt? Werkt een link niet? Of wil je bijdragen aan de wiki? Neem dan [contact](Meeschrijven) met ons op.

De wiki biostatistiek is een initiatief van de voormalige helpdesk statistiek van Amsterdam UMC, locatie AMC.
Medewerkers van Amsterdam UMC kunnen via [intranet](https://intranet.amc.nl/web/organisatie/clusters/afdelingsoverzicht/eds-consult.htm)
ondersteuning aanvragen.
