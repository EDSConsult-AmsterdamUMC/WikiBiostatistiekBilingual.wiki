# Repeated measures ANOVA

Read this page in [English](Repeated-measures-ANOVA-EN).


## Inhoud

- [Aannames bij repeated measures ANOVA](#aannames-bij-repeated-measures-anova)
- [Wanneer kan ik een repeated measurements ANOVA gebruiken?](#wanneer-kan-ik-een-repeated-measurements-anova-gebruiken)
- [Hoe kan ik post hoc testen doen bij een two-way repeated measures ANOVA?](#hoe-kan-ik-post-hoc-testen-doen-bij-een-two-way-repeated-measures-anova)
- [Waar vind ik de repeated measurements ANOVA in SPSS?](#waar-vind-ik-de-repeated-measurements-anova-in-spss)

Repeated measurements ANOVA is een wat oudere term voor speciale vormen van [mixed models](Mixed-effects-modellen) voor het analyseren van herhaalde metingen van een kwantitatieve afhankelijke variabele die normaal verdeeld is. Binnen SPSS wordt deze techniek aangeduid als GLM - repeated. Zoals eerder opgemerkt is deze procedure specifieke variant van mixed models, maar is alleen beschikbaar voor continue normaal verdeelde afhankelijke variabelen, die op vaste en dezelfde tijdstippen zijn gemeten in alle patiënten. 

## Aannames bij repeated measures ANOVA

Repeated measures ANOVA zoals in SPSS geïmplementeerd, geeft twee soorten analyses, namelijk onder de aanname dat de correlaties tussen de herhaalde metingen allemaal dezelfde waarde hebben (compound symmetry) of zonder aannames over de correlaties (unstructured). In de SPSS output worden de compound-symmetry resultaten onder het kopje Tests of Within-Subjects Effects gerapporteerd en de unstructured resultaten onder het kopje Multivariate Tests. Wel handig is dat Mauchly's Test of Sphericity wordt gegeven; dat is een statistische toets van de nulhypothese dat de compound symmetry aanname klopt (kleine p-waardes van deze test zijn een indicatie dat compound symmetry niet goed past bij de data). Als sphericity (i.e. compound symmetry) wordt verworpen, dan kunnen ofwel de multivariate toets resultaten gebruikt worden, ofwel een Greenhouse-Geisser of een Huynh-Feldt correctie worden toegepast op de Tests of Within-Subjects Effects.

## Wanneer kan ik een repeated measurements ANOVA gebruiken?

Je kunt een repeated measurements ANOVA gebruiken als:
- de afhankelijke variabele continue is en (per level van de onafhankelijke voorspeller) normaal verdeeld is,
- de herhaalde metingen op vaste tijdstippen in alle patienten zijn gedaan,
- er geen missende waardes zijn.

## Hoe kan ik post hoc testen doen bij een two-way repeated measures ANOVA?

*Ik heb twee onafhankelijke groepen (patiënt/controle is between subject factor) waarbij  bij beide op 5 tijdsmomenten data is verzameld (5 timepoints als within subject factor). Nu run ik een two-way repeated measures anova om het interactie effect tussen groep en tijd te bekijken. Indien dit significant is wil ik graag weten op welke tijdsmomenten de controle groep verschilde van de patient groep. Er is geen optie in SPSS om een Tukey post hoc test te doen. Mag je in deze situatie een independent t-test gebruiken op ieder tijdstip om te bepalen op welke verschillende tijdsmomenten de twee groepen met elkaar verschilden?* 
 
*Zo niet, dan wil ik graag een Tukey met de hand uitrekenen, dit heb ik al wel gedaan voor de one-way repeated measures anova waarin ik bij de patient groep heb gekeken op welke tijdsmomenten de data verschilde met de data van de baseline meting. Maar kan je dit ook doen bij een two way anova met 2 onafhankelijke groepen?* 

Je kunt de losse (t-)testen doen (t0 patient minus t0 controle, t1 patient minus t1 controle etc.). En vervolgens moet je de uitkomsten van die testen corrigeren voor het feit dat je [multiple comparisons](Multiple-testing) doet. Ik zou daar zelf niet direct zien hoe Tukey toe te passen, omdat je daarbij uitgaat van een aantal means met hypothese dat ze allemaal (aan elkaar) gelijk zijn. Nu is het een ander geval, namelijk je wilt kijken of de means telkens 2 aan 2 gelijk aan elkaar zijn. Ik zou daarom een andere correctiemethode gebruiken (zoals [Bonferroni](Multiple-testing#hoe-kan-ik-corrigeren-met-de-bonferroni-methode) of [Bonferroni-Holms](Multiple-testing#hoe-kan-ik-corrigeren-met-de-bonferroni-methode)). 

Let bij je eerdere analyse (post hoc op de within factor) ook goed op dat je de vergelijkingen wel gepaard uitvoert. Overigens kun je deze (within) vergelijking wel door spss laten doen. Namelijk door onder 'Options' de factor 'tijd' naar 'Display means for' te brengen en dan 'compare main effects' aan te klikken, met gewenste correctiemethode.

Op deze [site van David Howell](https://www.uvm.edu/~statdhtx/StatPages/More_Stuff/RepMeasMultComp/RepMeasMultComp.pdf) staan zeer veel adviezen over de zin en onzin van post hoc tests bij repeated measurements ANOVA's.

## Waar vind ik de repeated measurements ANOVA in SPSS?

Je vindt de repeated measurements ANOVA in SPSS 16 onder Analyze->General Linear Model->Repeated measures.

Er geldt voor de repeated measurements ANOVA dat de herhaalde metingen van de patienten in aparte kolommen naast elkaar in de SPSS file moeten staan. Stel dat er drie herhaalde metingen van drie patienten zijn, dan ziet de data file er als volgt uit met vier kolommen:

<table>
<tr>
  <th>patientnummer</th>
  <th>meting1</th>
  <th>meting2</th>
  <th>meting3</th>
</tr>
<tr>
  <td align="center">1</td>
  <td align="center">10</td>
  <td align="center">9</td>
  <td align="center">11</td>
</tr>
<tr>
  <td align="center">2</td>
  <td align="center">8</td>
  <td align="center">11</td>
  <td align="center">12</td>
</tr>
<tr>
  <td align="center">3</td>
  <td align="center">5</td>
  <td align="center">8</td>
  <td align="center">9</td>
</tr>
</table>

---

Klaar met lezen? Je kunt naar het [Overzicht](Overzicht) van alle statistische onderwerpen op deze wiki gaan of naar de pagina [Keuze toets](KEUZE-TOETS) voor hulp bij het uitzoeken van een geschikte toets of analyse. Wil je meer leren over biostatistiek? Volg dan de [AMC e-learning Practical Biostatistics](https://elearningbiostatistics.com). Vind je op deze pagina's iets dat niet klopt? Werkt een link niet? Of wil je bijdragen aan de wiki? Neem dan [contact](Meeschrijven) met ons op.

De wiki biostatistiek is een initiatief van de voormalige helpdesk statistiek van Amsterdam UMC, locatie AMC.
Medewerkers van Amsterdam UMC kunnen via [intranet](https://intranet.amc.nl/web/organisatie/clusters/afdelingsoverzicht/eds-consult.htm)
ondersteuning aanvragen.
