# Lineaire regressie

Read this page in [English](Linear-regression-EN).

> **Auteur:** prof dr R.J. de Haan  
> [Auteurschap op deze site](Auteurschap)

## Inhoud

- [Wanneer gebruik ik een lineair regressiemodel?](#wanneer-gebruik-ik-een-lineair-regressiemodel)
- [Hoe werkt (enkelvoudige) lineaire regressie?](#hoe-werkt-enkelvoudige-lineaire-regressie)
- [Hoe interpreteer ik mijn SPSS output bij gebruik van een enkelvoudig lineair model?](#hoe-interpreteer-ik-mijn-spss-output-bij-gebruik-van-een-enkelvoudig-lineair-model)
- [Hoe werkt meervoudige lineaire regressie?](#hoe-werkt-meervoudige-lineaire-regressie)
- [Hoe interpreteer ik mijn SPSS output bij gebruik van een meervoudig lineair model?](#hoe-interpreteer-ik-mijn-spss-output-bij-gebruik-van-een-meervoudig-lineair-model)
- [Hoe interpreteer ik de resultaten van mijn lineaire model bij een logtransformatie van de uitkomstmaat?](#hoe-interpreteer-ik-de-resultaten-van-mijn-lineaire-model-bij-een-logtransformatie-van-de-uitkomstmaat)
- [Waar vind ik lineaire regressie in SPSS?](#waar-vind-ik-lineaire-regressie-in-spss)
- [Hoe geef ik categorische variabelen mee bij lineaire regressie in SPSS?](#hoe-geef-ik-categorische-variabelen-mee-bij-lineaire-regressie-in-spss)
- [Mijn voorspeller is niet normaal verdeeld, kan ik nu nog lineaire regressie gebruiken?](#mijn-voorspeller-is-niet-normaal-verdeeld-kan-ik-nu-nog-lineaire-regressie-gebruiken)
- [Hoeveel predictoren mag ik aan mijn model meegeven?](#hoeveel-predictoren-mag-ik-aan-mijn-model-meegeven)
- [Hoe rapporteer ik mijn ANCOVA analyse?](#hoe-rapporteer-ik-mijn-ancova-analyse)
- [Aanvullende bronnen](#aanvullende-bronnen)

## Wanneer gebruik ik een lineair regressiemodel?

Als je een [correlatietechniek](Correlatie) toepast, ben je geïnteresseerd in de mate van samenhang tussen twee variabelen $X$ en $Y$, bijvoorbeeld bij een onderzoek naar de samenhang tussen leeftijd en scores op een cognitieve test. Met lineaire regressie ga je een stap verder. Met deze techniek probeer je de waarden van de uitkomst $Y$ via een lineair verband te voorspellen uit die van $X$. De uitkomstvariabele $Y$ wordt de afhankelijke variabele genoemd, en de voorspeller $X$ de onafhankelijke variabele.
We spreken van enkelvoudige (ook wel *simple* of *univariable*) regressie als we de uitkomst willen voorspellen met één predictor. In de praktijk zal dat in vele gevallen niet voldoende zijn en is het wenselijk om de effecten van twee of meer voorspellers te analyseren. We spreken dan van [meervoudige (ook wel *multiple* of *multivariable*)](Multivariabele-regressie) lineaire regressie.  

Om een lineaire regressie te kunnen gebruiken, moeten de onderzoeksgegevens aan een aantal statistische voorwaarden voldoen: 
1. Over de gehele range van geobserveerde waarden moet sprake zijn van een lineaire samenhang tussen de onafhankelijke variabele $X$ en de afhankelijke variabele $Y$ (tip: maak eerst een scatterplot om de aard van de samenhang tussen $X$ en $Y$ te exploreren);
1. Wat betreft het type data mogen de $X$ variabelen zowel [discreet als continu](KEUZE-TOETS#van-welk-type-is-mijn-data) zijn. De afhankelijke variabele $Y$ mag alleen continu zijn;
1. Voor elke waarde van $X$ moeten de observaties van $Y$ onafhankelijk van elkaar zijn; dat wil zeggen dat de $Y$ variabelen slechts 1 keer bij een persoon zijn gemeten. Lineaire regressie is dus niet geschikt om voor onderzoeksgegevens te analyseren waarbij de patiënten herhaaldelijk in de tijd zijn gemeten (voor [herhaalde metingen](Herhaalde-metingen) bestaan andere technieken).
1. De variabele $Y$ heeft een normaalverdeling voor elke waarde van $X$.
1. De verdelingen van de $Y$ variabele hebben een gelijke variantie (of standaarddeviatie) voor elke waarde van $X$.

De assumpties 1, 4 en 5 kunnen met behulp van de residuen van het lineaire model worden gecontroleerd.

## Hoe werkt (enkelvoudige) lineaire regressie?

In lineaire regressie bepalen we de lineaire regressielijn die het beste de relatie tussen de $X$ en $Y$ variabelen beschrijft. De lineaire regressielijn wordt geschat met behulp van de vergelijking: 

$Y = a+b \times X + \epsilon$

$Y$ is de afhankelijke, uitkomstvariabele; $X$ de onafhankelijke voorspeller; en 'a' en 'b' zijn de regressiecoëfficiënten; $\epsilon$ representeert de afstand tussen de regressielijn en de datapunten (de residuen). Regressiecoëfficiënt ‘a’ wordt ook wel de intercept genoemd, en geeft de waarde van $Y$ aan als $X=0$ (de intercept bepaalt dus de hoogte van de regressielijn). De regressiecoëfficiënt ‘b’ weerspiegelt de helling (*slope*) van de regressielijn, en geeft de gemiddelde toename van $Y$ aan als de $X$ variabele met 1 eenheid toeneemt.

![](LineaireRegressie.png)

## Hoe interpreteer ik mijn SPSS output bij gebruik van een enkelvoudig lineair model?

Stel dat in een steekproef van n=25 de [Pearson’s correlatie](Correlatie) tussen de leeftijd van proefpersonen en hun lichaamsvetpercentage 0.81 is. We willen deze samenhang echter niet alleen beschrijven, maar op basis van de leeftijd van de persoon nu ook een voorspelling doen over zijn of haar lichaamsvetpercentage. Als we in [SPSS](Statistische-software#spss) in de schermen van de module Linear Regression de variabelen ‘vetpercentage’ als afhankelijke (*dependent*) variabele opgeven, en de variabele leeftijd als onafhankelijke (*independent*),  dan zullen de volgende tabellen worden gegenereerd: Model Summary, ANOVA en Coeficients. NB: in de hierna volgende voorbeelden worden sommige SPSS tabellen in verkorte vorm weergegeven.

<table>
<tr>
  <th colspan="5" align="center">Model Summary</th>
</tr>
<tr>
  <td width="100">Model</td>
  <td width="100" style="background:#faecc8"><mark>R</mark></td>
  <td width="100" style="background:#faecc8"><mark>R square</mark></td>
  <td width="100">Adjusted R square</td>
  <td width="100">SE of the estimate</td>
</tr>
<tr>
  <td align="left">1</td>
  <td align="right" style="background:#faecc8"><mark>.821</mark></td>
  <td align="right" style="background:#faecc8"><mark>.659</mark></td>
  <td align="right">.645</td>
  <td align="right">6.3898</td>
</tr>
</table>

De tabel Model Summary geeft de [Pearson’s correlatie](Correlatie) weer tussen de betreffende $X$ en $Y$ variabelen. De kolom 'R square' is een zogenaamde *goodness-of-fit* maat. Deze maat geeft uitdrukking aan hoe goed de geobserveerde data clusteren rond de geschatte regressielijn. In een enkelvoudige lineaire regressie is dat het kwadraat van de correlatie. De proportie wordt meestal in een percentage ‘verklaarde variantie’ uitgedrukt. In dit voorbeeld betekent R square dus dat de totale variatie in vetpercentages voor 66% verklaard kan worden door de lineaire regressie c.q. de verschillen in leeftijd.

<table>
<tr>
  <th colspan="6" align="center">ANOVA</th>
</tr>
<tr>
  <td width="100">Model</td>
  <td width="100">Sum of squares</td>
  <td width="100">df</td>
  <td width="100">Mean Square</td>
  <td style="background:#faecc8" width="100"><mark>F</mark></td>
  <td style="background:#faecc8" width="100"><mark>Sig.</mark></td>
</tr>
<tr>
  <td align="left" width="100">1</td>
  <td width="100">&nbsp;</td>
  <td width="100">&nbsp;</td>
  <td width="100">&nbsp;</td>
  <td style="background:#faecc8" width="100">&nbsp;</td>
  <td style="background:#faecc8" width="100">&nbsp;</td>
</tr>
<tr>
  <td align="left" width="100">Regression</td>
  <td align="right" width="100">1818,362</td>
  <td align="right" width="100">1</td>
  <td align="right" width="100">1818,362</td>
  <td align="right" style="background:#faecc8" width="100"><mark>44,535</mark></td>
  <td align="right" style="background:#faecc8" width="100"><mark>,000</mark></td>
</tr>
<tr>
  <td align="left" width="100">Residuals</td>
  <td align="right" width="100">939,078</td>
  <td align="right" width="100">23</td>
  <td align="right" width="100">40,829</td>
  <td style="background:#faecc8" width="100">&nbsp;</td>
  <td style="background:#faecc8" width="100">&nbsp;</td>
</tr>
<tr>
  <td align="left" width="100">Total</td>
  <td align="right" width="100">2757,440</td>
  <td align="right" width="100">24</td>
  <td width="100">&nbsp;</td>
  <td style="background:#faecc8" width="100">&nbsp;</td>
  <td style="background:#faecc8" width="100">&nbsp;</td>
</tr>
</table>

De F-test in de ANOVA tabel toets de nulhypothese: regressiecoëfficiënt b = 0 (‘er is geen samenhang tussen $X$ en $Y$, dus de regressielijn loopt horizontaal - zonder helling - door de puntenwolk’). Uit de tabel kunnen we opmaken dat leeftijd een significante voorspeller is van het gemeten vetpercentage (regressiecoëfficiënt b ≠ 0). Of, anders geformuleerd, we kunnen concluderen dat het vetpercentages van de proefpersonen significant verklaard kunnen worden door hun verschillen in leeftijd.

<table>
<tr>
  <th colspan="6" align="center">Coefficients</th>
</tr>
<tr>
  <td colspan="2" width="100">&nbsp;</td>
  <td colspan="2" style="background:#faecc8" align="center" width="100"><mark>Unstandardized
coefficients</mark></td>
  <td width="100">t</td>
  <td width="100">Sig.</td>
</tr>
<tr>
  <td>model</td>
  <td style="background:#faecc8">&nbsp;</td>
  <td style="background:#faecc8"><mark>B</mark></td>
  <td>SE</td>
  <td>&nbsp;</td>
  <td>&nbsp;</td>
</tr>
<tr>
  <td rowspan="2">1</td>
  <td align="left" style="background:#faecc8"><mark>(Constant)</mark></td>
  <td align="right" style="background:#faecc8"><mark>2,507</mark></td>
  <td align="right">3,932</td>
  <td align="right">,638</td>
  <td align="right">,530</td>
</tr>
<tr>
  <td align="left" style="background:#faecc8"><mark>Leeftijd</mark></td>
  <td align="right" style="background:#faecc8"><mark>,549</mark></td>
  <td align="right">,082</td>
  <td align="right">6,673</td>
  <td align="right">,000</td>
</tr>
</table>
a. dependent variable: vetpercentage

De t-test in de derde tabel – Coefficients- geeft niet meer informatie dan hetgeen we al wisten uit de F-test in de ANOVA tabel, namelijk dat leeftijd een significante voorspeller is van het gemeten vetpercentage. In deze tabel wordt de lineaire vergelijking $Y = a + b\times X$ weergegeven. De regressiecoëfficiënt a zien we (enigszins verwarrend in SPSS) staan onder de kolom B, rechts van de cel ‘Constant’, en heeft de waarde 2,51. Regressiecoëfficiënt b wordt ook onder de kolom B vermeld, rechts van de variabele ‘leeftijd’, en heeft de waarde 0,55. We kunnen nu de lineaire vergelijking als volgt invullen: vetpercentage  = 2,51 + (0,55 $\times$ leeftijd). Het verwachte vetpercentage van een proefpersoon van 60 jaar oud is dus: 2,507+ (0,549 $\times$ 60) = 35,45%.

## Hoe werkt meervoudige lineaire regressie?

Bij [meervoudige ('multiple' of 'multivariable')](Multivariabele-regressie) lineaire regressie zijn we geïnteresseerd in het tegelijkertijd modelleren van twee of meer onafhankelijke variabelen. Je kunt je voorstellen dat niet alleen de leeftijd, maar ook het geslacht van de proefpersoon een bijdrage levert aan de voorspelling van zijn of haar vetpercentage. Ander voorbeeld: omdat er een associatie is tussen de lengte en het gewicht van een kind, willen we in een onderzoek naar de relatie tussen gewicht en systolische bloeddruk ook de lengte van het kind in de statische analyse betrekken. Kortom, we passen meervoudige lineaire regressie toe om:
1. de waarde van een afhankelijke variabele te voorpellen met een set van onafhankelijke variabelen, en/of
1. na te gaan in welke mate een onafhankelijke $X$ variabele lineair gerelateerd is aan de afhankelijke $Y$ variabele, rekening houdend met (geadjusteerd voor) de invloed van andere $X$ variabelen.

In de meervoudige lineaire regressievergelijking

$Y = a + b_1\times X_1+b_2\times X_2+\ldots+b_k\times X_k + \epsilon$

zijn  $X_i, (i = 1,2,\ldots,k),$ de voorspellende variabelen of covariaten, is $Y$ de afhankelijk variabele, en vormen $b_1, b_2, \ldots, b_k$ de (partiële) regressiecoëfficiënten; $\epsilon$ representeert weer de residuele fout (de afstand van de datapunten tot de regressielijn). De coëfficiënt $b_1$ geeft aan hoeveel $Y$ toeneemt als $X_1$ met één eenheid toeneemt, rekening houdend met (geadjusteerd voor) de invloed van de andere $X$ variabelen door die constant te houden. Op deze wijze kunnen we dus de impact van $X_1$ op $Y$ analyseren onafhankelijk van de invloed van de andere $X$ variabelen.

## Hoe interpreteer ik mijn SPSS output bij gebruik van een meervoudig lineair model?

Stel dat we bij 100 kinderen een onderzoek doen naar de relatie tussen gewicht en systolische bloeddruk. We weten dat er een relatie is tussen het gewicht en de lengte van een kind, en mogelijk speelt het geslacht ook een rol. In een meervoudig lineaire regressie analyseren we nu het effect van gewicht (kg),  lengte (cm) en geslacht (0 = jongen; 1 = meisje). 

<table>
<tr>
  <th colspan="4" align="center">Model Summary</th>
</tr>
<tr>
  <td width="100">Model</td>
  <td width="100">R</td>
  <td width="100">R square</td>
  <td width="130" style="background:#faecc8"><mark>Adjusted R square</mark></td>
</tr>
<tr>
  <td align="left">1</td>
  <td align="right">.564</td>
  <td align="right">.318</td>
  <td align="right" style="background:#faecc8"><mark>.297</mark></td>
</tr>
</table>
a. Adjusted R square betekent dat bij berekening van de verklaarde variantie rekening is gehouden met het aantal verklarende variabelen in het model.

Uit de Model Summary komt naar voren dat de adjusted R square = 0,297. Met andere woorden; ongeveer 30% van de variatie in systolische bloeddruk kan verklaard worden door verschillen in gewicht, lengte en geslacht van de kinderen.

<table>
<tr>
  <th colspan="6" align="center">ANOVA</th>
</tr>
<tr>
  <td width="100">Model</td>
  <td width="100">Sum of squares</td>
  <td width="100">df</td>
  <td width="100">Mean Square</td>
  <td style="background:#faecc8" width="100"><mark>F</mark></td>
  <td style="background:#faecc8" width="100"><mark>Sig.</mark></td>
</tr>
<tr>
  <td align="left" width="100">1</td>
  <td width="100">&nbsp;</td>
  <td width="100">&nbsp;</td>
  <td width="100">&nbsp;</td>
  <td style="background:#faecc8" width="100">&nbsp;</td>
  <td style="background:#faecc8" width="100">&nbsp;</td>
</tr>
<tr>
  <td width="100" align="left">Regression</td>
  <td align="right" width="100">2804,045</td>
  <td align="right" width="100">3</td>
  <td align="right" width="100">934,682</td>
  <td align="right" style="background:#faecc8" width="100"><mark>14,952</mark></td>
  <td align="right" style="background:#faecc8" width="100"><mark>,0001</mark></td>
</tr>
<tr>
  <td width="100" align="left">Residuals</td>
  <td align="right" width="100">6001,261</td>
  <td align="right" width="100">96</td>
  <td align="right" width="100">62,513</td>
  <td style="background:#faecc8" width="100">&nbsp;</td>
  <td style="background:#faecc8" width="100">&nbsp;</td>
</tr>
<tr>
  <td width="100" align="left">Total</td>
  <td align="right" width="100">8805,306</td>
  <td align="right" width="100">99</td>
  <td width="100">&nbsp;</td>
  <td style="background:#faecc8" width="100">&nbsp;</td>
  <td style="background:#faecc8" width="100">&nbsp;</td>
</tr>
</table>

De F-test in de ANOVA tabel toetst de nulhypothese: regressiecoëfficiënten $b_i$ zijn 0. Uit de analyse komt naar voren dat er een significante lineaire relatie is tussen de systolische bloeddruk en minstens één van de onafhankelijke $X$ variabelen.

<table>
<tr>
  <th colspan="6" align="center">Coefficients</th>
</tr>
<tr>
  <td colspan="2" width="100">&nbsp;</td>
  <td colspan="2" style="background:#faecc8"><mark>Unstandardized
coefficients</mark></td>
  <td width="100">t</td>
  <td width="100">Sig.</td>
</tr>
<tr>
  <td width="100">model</td>
  <td style="background:#faecc8" width="100">&nbsp;</td>
  <td style="background:#faecc8" width="100"><mark>B</mark></td>
  <td width="100">SE</td>
  <td>&nbsp;</td>
  <td>&nbsp;</td>
</tr>
<tr>
  <td rowspan="4" align="top" align="left">1</td>
  <td style="background:#faecc8" align="left"><mark>(Constant)</mark></td>
  <td align="right" style="background:#faecc8"><mark>75,211</mark></td>
  <td align="right">17,118</td>
  <td align="right">4,641</td>
  <td align="right">,0001</td>
</tr>
<tr>
  <td style="background:#faecc8" align="left"><mark>Gewicht</mark></td>
  <td align="right" style="background:#faecc8"><mark>1,180</mark></td>
  <td align="right">,261</td>
  <td align="right">4,512</td>
  <td align="right">,0001</td>
</tr>
<tr>
  <td style="background:#faecc8" align="left"><mark>Lengte</mark></td>
  <td align="right" style="background:#faecc8"><mark>-,031</mark></td>
  <td align="right">,172</td>
  <td align="right">-,181</td>
  <td align="right">,857</td>
</tr>
<tr>
  <td style="background:#faecc8" align="left"><mark>Geslacht</mark></td>
  <td align="right" style="background:#faecc8"><mark>4,230</mark></td>
  <td align="right">1,611</td>
  <td align="right">2,626</td>
  <td align="right">,010</td>
</tr>
</table>

De t-test laat zien dat de relatie tussen gewicht en systolische bloeddruk significant is (p < 0,001). Geadjusteerd voor de effecten van lengte en geslacht, voorspelt 1 kilogram gewichtstoename een gemiddelde systolische bloeddrukstijging van 1,18 mmHg. Geadjusteerd voor de invloeden van gewicht en geslacht is de relatie tussen lengte en systolische bloeddruk echter niet significant (p = 0,86). Er is ook een significante relatie (p = 0,01) tussen geslacht en bloeddruk: meisjes hebben - gemiddeld genomen – een 4,23 mmHg hogere systolische bloeddrukwaarde dan jongens, rekening houdend met verschillen in gewicht en lengte tussen kinderen. Kortom, gewicht en geslacht blijken onafhankelijke voorspellers te zijn van de systolische bloeddruk.
Met behulp van de gegeven regressiecoëfficiënten uit de tabel kunnen we de lineaire vergelijking verder invullen. Zo is de verwachte systolische bloeddruk van een meisje van 37 kg met een lengte van 115 cm: 75,21 + (1,18 $\times$ 37) – (0,03 $\times$ 115) + (4,23 $\times$ 1) =  119,65 mmHg.

## Hoe interpreteer ik de resultaten van mijn lineaire model bij een logtransformatie van de uitkomstmaat?

*Ik heb een vraag over de interpretatie van de B-waarden in mijn lineaire regressie analyse. De afhankelijke variabele is namelijk een log-getransformeerde cortisolwaarde waardoor de B-waarde (en wellicht ook de gestandaardiseerde Beta) moeilijker te interpreteren zijn. Ik heb daarom de B-waarden terug getransformeerd (Transformed B (EXP(B-waarde)) en krijg dan waarden rond de 1. 
Mijn vraag is nu: hoe leg ik de B-waarden uit tijdens de presentatie op een congres komende week? Normaal gesproken spreek je van bij 1 unit toename in de onafhankelijke variabele van ...(B-waarde) afname in cortisolwaarde. Zelf dacht ik dat bijvoorbeeld Transformed [EXP(beta)] = 0.97, CI (0.95-0.99), p = .027 nu uitgelegd kan worden als: iedere unit toename van de onafhankelijke variabele geeft een afname van 3% in cortisol. Klopt dit?*

Als je een linear model fit om het effect van X op de log-getransformeerde cortisolwaarde te beoordelen, ziet dat er als volgt uit:

> log(cortisol) = intercept + B*X 

Inderdaad, één unit toename in X geeft B toename van de log(cortisol). Als we dit terug willen vertalen naar "gewone" cortisolwaarden, gebruiken we de inverse van de (natuurlijke) log:

> exp(log(cortisol))  = exp(intercept + B*X), waarbij exp staat voor 'e tot de macht'.

Dit is gelijk aan:

> cortisol = exp(intercept + B*X)

Bekijken we nu het verschil in cortisolwaarden bij toename van 1 unit X:

> cortisol = exp(intercept + B*(X+1)) = exp(intercept + B*X + B)

Dan is dit, gebruikmakend van de rekenregels, gelijk aan:

> cortisol = exp(intercept + B*X)*exp(B) 

Nu is het gearceerde gedeelte van bovenstaande vergelijking precies gelijk aan de cortisolwaarde op het "beginpunt", dus inderdaad: een unit extra X geeft vermenigvuldiging van de cortisolwaarde met de factor exp(B). En ook inderdaad: indien de exp(B) = 0.97, dan geeft vermenigvuldiging hiermee een afname van 3%.

Je interpretatie was dus juist. (In het bovenstaande ben ik er wel vanuit gegaan dat de cortisolwaardes met de natuurlijke logaritme getransformeerd zijn en niet bijvoorbeeld met een 10log).

Zie voor uitgebreidere uitleg over het interpreteren van regressiecoëfficiënten bij gebruik van een logtransformatie deze pagina van [UCLA: Academic Technology Services, Statistical Consulting Group](https://stats.idre.ucla.edu/other/mult-pkg/faq/general/faqhow-do-i-interpret-a-regression-model-when-some-variables-are-log-transformed).

## Waar vind ik lineaire regressie in SPSS?

Je vindt lineaire regressie in SPSS 28 onder Analyze -> Regression -> Linear.

## Hoe geef ik categorische variabelen mee bij lineaire regressie in SPSS?

Voor het gebruiken van [categorische variabelen](KEUZE-TOETS#van-welk-type-is-mijn-data) als voorspeller in een lineair model moeten er in SPSS eerst dummyvariabelen aangemaakt worden. Om bijvoorbeeld het effect van roken (met categorieën 'no', 'previous' of 'current') op systolische bloeddruk te onderzoeken, moeten er twee dummyvariabelen aangemaakt worden. Als we de groep die nooit gerookt heeft als referentie beschouwen, dan maken we een 0/1 variabele voor 'previous smoker' en een 0/1 variabele voor 'current smoker'. In het algemeen geldt: bij n categorieën moeten n-1 dummyvariabelen aangemaakt worden. In de output vinden we nu het voor het verschil previous vs no smoking en current vs no smoking de [regressiecoefficient](Lineaire-regressie#hoe-werkt-enkelvoudige-lineaire-regressie) met bijhorende significantietest. Eventueel kan de "overall test" die weergeeft of de variabele roken überhaupt bijdraagt aan het model verkregen worden door de voorspellers in twee blokken mee te geven aan het regressiemodel: Een blok met alle variabelen behalve roken en een tweede blok met de twee dummyvariabelen voor roken toegevoegd. Als er bij 'Statistics' 'R squared change' staat aangevinkt, dan geeft SPSS ook een p-waarde behorend bij het toevoegen van alle drie de rook-categorieën.

Alternatief kun je in plaats van de standaard *Analyze -> Regression -> Linear* procedure gebruik maken van de *Analyze -> General Linear Model -> Univariate* module. Hierin kun je aangeven wat de categorische variabelen zijn door deze als 'Fixed factor(s)' aan te duiden, de numerieke voorspellers meld je onder 'Covariate(s)'. Onder 'Model...' geef je vervolgens aan welke termen je in het model wilt, plus eventuele interacties. Vraag onder 'Options' om de gebruikelijke regressiecoëfficiënten in de output te zien. Deze module doet hetzelfde als een gewone lineaire regressie, maar heeft meer opties/mogelijkheden die vaak niet van toepassing zijn.

## Mijn voorspeller is niet normaal verdeeld, kan ik nu nog lineaire regressie gebruiken?

*Ik heb een onderzoek gedaan bij patiënten met neurologische afwijking, deze patiënten kunnen afwijkingen in de hersenen hebben. Daarom heb ik een MRI van de hersenen gemaakt en een aantal neuropsychologische testen gedaan. Ik wil onderzoeken of kinderen met véél afwijkingen ook slechter scoren op de neuropsychologische testen. De variabele die de MRI afwijkingen aangeeft is niet normaal verdeeld: de helft van de patiënten heeft geen afwijkingen (afwijkscore is 0), de andere helft van de patiënten heeft afwijkingsscore 5 tot >10.000. Het liefst zou ik een aantal lineaire regressies doen met als voorspeller de afwijkscore en als uitkomst telkens één van de neuropsychologische testen. Een deel van de neuropsychologische testen zijn afhankelijk van de leeftijd, die moet dan dus ook mee in het model als voorspeller. Ik twijfel of ik wel een (multipele) lineaire regressie mag doen gezien de scheve verdeling van de afwijkvariabele. [Logtransformeren](KEUZE-TOETS#hoe-kan-ik-in-spss-mijn-data-transformeren) helpt wel iets maar dan nog is het niet normaal verdeeld. Is er nog een oplossing te vinden zodat ik wel de (multipele) lineaire regressie kan uitvoeren? Een alternatief is een simpel correlatiemodel maken, dat kan ik non-parameterisch m.b.v. een [Spearman's correlatie](Correlatie) doen. Volgens mij mag ik dan gewoon de ongetransformeerde afwijkscore nemen als variabele en kijken wat de Spearman's correlatie is met de neuropsychologische testen. Klopt dat? Maar dan heb ik een probleem in die gevallen waarbij ik de leeftijd ook moet meenemen als variabele, dan moet ik partial correlations doen en dan leeftijd als 'controlling for' variabele meenemen. Maar dat is weer niet non-parametrisch, is er een manier om dat te omzeilen?*

Heel sec bekeken hoeft de voorspeller in een lineaire regressie niet normaal verdeeld te zijn. Die voorwaarde geldt voor de uitkomstmaat (of eigenlijk voor de residuen van uitkomstmaat minus modelvoorspelling). Echter, als je de afwijkscore als numerieke covariaat in het model zou gebruiken, dan maak je wel een andere ferme aanname, namelijk dat iedere 1 punt toename in afwijkscore met een vaste toe- of afname op de uitkomsten van de neuropsychologische testen correspondeert. En dit is gezien de grote spreiding in afwijkingswaarden waarschijnlijk niet realistisch. De schattingen in zo'n regressie zouden onevenredig zwaar beïnvloed worden door de patiënten met >10000 score. 

Een niet-parametrische [Spearman correlatie](Correlatie) berekenen kan inderdaad. Hierbij heb je zoals je zelf al aangeeft echter geen mogelijkheid tot corrigeren voor andere factoren (de partial correlaties zijn eigenlijk gewoon multipele lineaire regressies). 

Wat je alternatief zou kunnen doen is het opdelen van de afwijkvariabele in categorieën. Een grove indeling in wel of geen afwijking zou kunnen, of een meer fijnmazige in bijvoorbeeld 0, >0 tot 50, >500. Het liefst gebruik je 'logische afkappunten'. Let er wel op dat er nog een redelijk aantal patiënten in ieder van de categorieën valt om het schatbaar te houden. Een regressie met deze categorische variabele als voorspeller kan dan kijken of het behoren tot een andere categorie voorspellend is voor de testuitkomsten. Hierbij is het weer mogelijk te corrigeren voor andere factoren. Ook zou je kunnen proberen om door middel van een transformatie de variabele minder scheef verdeeld te krijgen, bijvoorbeeld een [logtransformatie](KEUZE-TOETS#hoe-kan-ik-in-spss-mijn-data-transformeren).

## Hoeveel predictoren mag ik aan mijn model meegeven?

Zie de pagina over steekproefgrootte op deze wiki:
- [poweranalyse bij een predictiemodel](Poweranalyse#hoeveel-patiënten-heb-ik-nodig-om-een-predictiemodel-te-bouwen).

## Hoe rapporteer ik mijn ANCOVA analyse?

*Wij doen een studie waarbij we kijken naar de verandering van een biomarker na 26 weken tov baseline. In een ANCOVA model bekijken we het verschil in verandering tussen twee groepen, gecorrigeerd voor baseline waarde van de biomarker. Nu komt het model in SPSS met een output waarin een "estimated marginal mean" wordt gegeven bij de "pairwise comparison". Met daarbij een bijbehorend 95% confidence interval. Ik dacht dat dit een soort gecorrigeerd gemiddeld verschil is voor de covariaten in het model. Mijn vraag is nu: wat moeten wij rapporteren? De estimated marginal mean met 95% CI en p-waarde uit het ANCOVA model, of is het beter het verschil in verandering over de originele data (dus gewoon een t-test) te rapporteren met 95% CI, met dan aangegeven of het significant is volgens ANCOVA?*

Kijk eens in [dit artikel van Vickers en Altman (Statistical Notes BMJ 2001)](http://www.bmj.com/cgi/content/full/323/7321/1123?view=long&pmid=11701584). Klik op de tabel, je ziet dat daar meerdere scores worden gerapporteerd, wellicht ook iets voor jullie? Ook [dit paper van Gerard van Breukelen (J Clin Epidemiol 2006)](http://www.ncbi.nlm.nih.gov/pubmed/16895814) is misschien interessant voor je.

## Aanvullende bronnen

[Course material on interaction and effect modification](https://isqr.uni-freiburg.de/reginmed2011/interaction.pdf) from the web based distance learning course - Regression Models as a Tool in Medical Research - International School of Quantitative Research, University of Freiburg.

---

Klaar met lezen? Je kunt naar het [Overzicht](Overzicht) van alle statistische onderwerpen op deze wiki gaan of naar de pagina [Keuze toets](KEUZE-TOETS) voor hulp bij het uitzoeken van een geschikte toets of analyse. Wil je meer leren over biostatistiek? Volg dan de [AMC e-learning Practical Biostatistics](https://elearningbiostatistics.com). Vind je op deze pagina's iets dat niet klopt? Werkt een link niet? Of wil je bijdragen aan de wiki? Neem dan [contact](Meeschrijven) met ons op.

De wiki biostatistiek is een initiatief van de voormalige helpdesk statistiek van Amsterdam UMC, locatie AMC.
Medewerkers van Amsterdam UMC kunnen via [intranet](https://intranet.amc.nl/web/organisatie/clusters/afdelingsoverzicht/eds-consult.htm)
ondersteuning aanvragen.
