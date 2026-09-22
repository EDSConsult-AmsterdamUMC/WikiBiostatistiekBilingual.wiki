# Betrouwbaarheidsinterval

Read this page in [English](Betrouwbaarheidsinterval-EN).

> **Auteur:** dr. ir. N. van Geloven  
> [Auteurschap op deze site](Auteurschap)

## Inhoud

- [Wanneer gebruik ik een betrouwbaarheidsinterval?](#wanneer-gebruik-ik-een-betrouwbaarheidsinterval)
- [Welke betrouwbaarheidsintervallen horen er bij de toetsen die ik gedaan heb?](#welke-betrouwbaarheidsintervallen-horen-er-bij-de-toetsen-die-ik-gedaan-heb)
- [Hoe bereken ik het betrouwbaarheidsinterval rondom een relatief risico behorend bij een gepaarde (McNemar) vergelijking?](#hoe-bereken-ik-het-betrouwbaarheidsinterval-rondom-een-relatief-risico-behorend-bij-een-gepaarde-mcnemar-vergelijking)
- [Hoe bereken ik een betrouwbaarheidsinterval behorend bij een verschil tussen twee medianen?](#hoe-bereken-ik-een-betrouwbaarheidsinterval-behorend-bij-een-verschil-tussen-twee-medianen)
- [Mogelijk ook interessant op deze wiki](#mogelijk-ook-interessant-op-deze-wiki)
- [Referenties](#referenties)

Het betrouwbaarheidsinterval (Engels confidence interval (CI)) wordt gebruikt om aan te geven hoe zeker je bent van een geschatte waarde. Het is een interval waar binnen je verwacht dat de werkelijke waarde ligt. Formeel zegt het interval iets over welke waardes verwacht worden als een experiment meerdere keren herhaald zou worden. Vaak wordt het 95% betrouwbaarheidsinterval gebruikt. Hiermee zeg je eigenlijk: stel ik zou mijn onderzoek 100 maal herhalen, dan verwacht ik dat de werkelijke waarde (parameter) minstens 95 keer binnen het (voor ieder onderzoek apart opgestelde) 95% betrouwbaarheidsinterval ligt. 

## Wanneer gebruik ik een betrouwbaarheidsinterval?

Je kunt een betrouwbaarheidsinterval gebruiken bij iedere schatting die je maakt. Bijvoorbeeld:  als ik van een groep patienten het gemiddelde gewicht gemeten heb, dan kan ik het gemiddelde gewicht van de hele patientpopulatie schatten middels door het gemiddelde van mijn steekproef te nemen en de zekerheid van deze schatting aangeven met een betrouwbaarheidsinterval. 

Vaak wordt er in het medisch onderzoek een betrouwbaarheidsinterval gegeven rondom de schatting van een bepaald effect (of een bepaald verschil tussen groepen). Bijvoorbeeld: "women receiving treatment were less likely to report severe pain (risk ratio 0.41, 95% confidence interval 0.32 to 0.55)".

## Welke betrouwbaarheidsintervallen horen er bij de toetsen die ik gedaan heb?

*In mijn onderzoek voer ik een Chi-square test, Mann-Whitney test en een Kaplan-Meier analyse uit om twee groepen met elkaar te vergelijken. In de eerste versie van mijn artikel had ik de p-waarden gerapporteerd. Omdat we slechts een beperkt aantal deelnemers hebben stelde één van mijn co-auteurs voor om ipv de p-waarde het 95%-betrouwbaarheidsinterval te rapporteren. Naar mijn idee kan ik dit interval bij bovengenoemde testen in SPSS echter niet uit de analyses krijgen. Klopt dit? Hebben jullie ideeën over hoe ik de intervallen wel kan verkrijgen?*  

Een 95% betrouwbaarheidsinterval kun je berekenen rondom een ‘[effect maat](Effect-maten)’. Voor ieder van de genoemde vergelijkingen zou je dan moeten gaan kiezen welke effectmaat je wilt rapporteren en daarbij het betrouwbaarheidsinterval uitrekenen.

- Bij een [Chi-kwadraat toets](Chi-kwadraat-toets) (het vergelijken van proporties) kun je denken aan een [risk difference, risk ratio of odds ratio](Associatiematen-2x2-tabel). De laatste 2 kun je inclusief betrouwbaarheidsinterval opvragen in de crosstabs procedure van SPSS (vink ‘risk’ aan, let wel goed op welke groep als referentie gekozen wordt). Een risk difference wordt volgens mij niet aangeboden in de crosstabs procedure. Je zou die bijv kunnen verkrijgen via de ‘two by two table’ calculator op de [OpenEpi website](http://www.openepi.com) .

- bij een [Mann-Whitney U toets](Mann-Whitney-U-toets) kun je denken aan het rapporteren van de betrouwbaarheidsintervallen rondom de twee medianen van beide groepen en een geschat verschil tussen de medianen + betrouwbaarheidsinterval. Volgens mij geeft SPSS voor die laatste geen optie. 

- [Kaplan Meier analyse](Survival-analyse): indien je daar alleen een (of meerdere) survival curves mee plot, dan ligt het voor de hand dat je een 95% betrouwbaarheidsinterval rondom het geschatte survival (of event) percentage rapporteert. SPSS geeft dat voor bijv mean en median survival (indien deze beide berekend kunnen worden). Voor de curve zelf geeft SPSS niet een betrouwbaarheidsinterval. Dit zou je eventueel kunnen berekenen met [R](Statistische-software#r), functie survfit. Wellicht ben je meer geintersseerd in een schatting van het verschil in termen van ratio tussen 2 curves op een bepaald punt. Dat zou je eventueel zelf mbv de standaard errors die SPSS geeft + een delta methode aanpassing kunnen berekenen.

## Hoe bereken ik het betrouwbaarheidsinterval rondom een relatief risico behorend bij een gepaarde (McNemar) vergelijking?

*Onze gematchte dichotome uitkomstmaat hebben we vergeleken met gepaarde testen ([McNemar toets](McNemar-toets)), waar een aantal hele mooie p-waarden uitkomen. Om deze bevindingen echter nog iets meer kracht bij te zetten, zouden we hier ook graag een [relatief risico](Associatiematen-2x2-tabel#relatief-risico) met betrouwbaarheidsinterval bij weer willen geven. Als je echter op de 'gewone' manier deze relatieve risico's berekent, past de conclusie over significantie op basis van het betrouwbaarheidsinterval niet altijd bij de p-waarde uit de McNemar toets. Zo kan het betrouwbaarheidsinterval de 1 bevatten, maar wel een P van <0.05 of andersom. Dit verschil is waarschijnlijk te verklaren doordat dit relatief risico met betrouwbaarheidsinterval geen rekening houdt met het feit dat het om gepaarde data gaat. Mijn vraag is dan ook of er een mogelijkheid is om het relatieve risico met betrouwbaarheidsinterval over gepaarde data te berekenen, zodanig dat we zowel dit betrouwbaarheidsinterval als de p-waarde uit de McNemar-toets samen in een tabel weer kunnen geven.* 

Na een kleine zoektocht kom ik hiervoor op de volgende [methode van Bonett en Price](http://www.ncbi.nlm.nih.gov/pubmed/16345058). 
Op deze [website](https://www.researchgate.net/publication/305073462_Excel_spreadsheet_to_calculate_Bonett-Price_confidence_interval_for_a_ratio_of_paired_proportions_or_of_sizes_of_overlapping_groups) staat een uitwerking hiervan in de vorm van een Excel-calculator aangeboden. Let erop dat er in de calculator van de volgende datastructuur wordt uitgegaan:
<table>
<tr>
  <td></td>
  <td></td>
  <td colspan="2" align="center">Cases (of gepaarde groep 1)</td>
</tr>
<tr>
  <td align="left"></td>
  <td align="center"></td>
  <td width="120" align="center">positief</td>
  <td width="120" align="center">negatief</td>
</tr>
<tr>
  <td rowspan="2" align="center">Controls (of gepaarde groep 2)</td>
  <td align="center">positief</td>
  <td align="center">a</td>
  <td align="center">b</td>
</tr>
<tr>
  <td align="center">negatief</td>
  <td align="center">c</td>
  <td align="center">d</td>
</tr>
</table>

## Hoe bereken ik een betrouwbaarheidsinterval behorend bij een verschil tussen twee medianen?

*Achtergrond: we verrichten een randomized cross-over studie waarbij twee interventies worden vergeleken. Bij normaal verdeelde data geef ik per interventie:*

*Mean + SD, + een paired difference, een SD van de paired difference, en een 95%CI van de paired difference*

*Een aantal (secondaire) uitkomstmaten zijn niet normaal verdeeld. Ik geef hierbij nu per interventie:*

*Median + IQR, + paired difference en een IQR van de paired difference.* 

*Ik zou graag tevens een betrouwbaarheidsinterval geven van deze niet normaal verdeelde data. Is dat mogelijk?*

Ja dat kan. Ik begrijp dat je een betrouwbaarheidsinterval wilt berekenen bij het gepaarde verschil. Je zou hiervoor de Hodges-Lehmann procedure kunnen gebruiken. In [SPSS](Statistische-software#spss) 28 kun je een dergelijk betrouwbaarheidsinterval opvragen onder Analyze ->  Nonparametric Tests -> Related Samples. 

Let wel op welk verschil je precies schat. Déze Hodges-Lehmann procedure schat het mediane verschil (= de mediaan van alle gepaarde verschillen). Dit is niet hetzelfde als het verschil tussen de twee medianen per interventiegroep.

## Mogelijk ook interessant op deze wiki

[Hoe bepaal ik een betrouwbaarheidsinterval voor een proportie?](Proporties#hoe-bepaal-ik-een-betrouwbaarheidsinterval-voor-een-proportie-in-spss)

[Hoe bereken ik het betrouwbaarheidsinterval van een odds ratio?](Associatiematen-2x2-tabel#hoe-kan-ik-in-spss-het-betrouwbaarheidsinterval-van-een-odds-ratio-krijgen-als-ik-enkel-een-kruistabel-heb)

## Referenties

- Douglas G. Altman, David Machin, Trevor N. Bryant, Martin J. Gardner, Statistics with confidence, BMJ books. 
- [Douglas G. Altman, J Martin Bland, Statistical Notes, Standard deviations and standard errors, BMJ 2005;331:903](http://www.bmj.com/cgi/reprint/331/7521/903)
- [OpenEpi](http://www.openepi.com) Dean AG, Sullivan KM, Soe MM. OpenEpi: Open Source Epidemiologic Statistics for Public Health, Version 2.3.1. www.OpenEpi.com, updated 2011/23/06, accessed 2011/11/28.
- [Bonett DG, Price RM. Confidence intervals for a ratio of binomial proportions based on paired data. Stat Med. 2006 Sep 15;25(17):3039-47.](http://www.ncbi.nlm.nih.gov/pubmed/16345058)

---

Klaar met lezen? Je kunt naar het [Overzicht](Overzicht) van alle statistische onderwerpen op deze wiki gaan of naar de pagina [Keuze toets](KEUZE-TOETS) voor hulp bij het uitzoeken van een geschikte toets of analyse. Wil je meer leren over biostatistiek? Volg dan de [AMC e-learning Practical Biostatistics](https://elearningbiostatistics.com). Vind je op deze pagina's iets dat niet klopt? Werkt een link niet? Of wil je bijdragen aan de wiki? Neem dan [contact](Meeschrijven) met ons op.

De wiki biostatistiek is een initiatief van de voormalige helpdesk statistiek van Amsterdam UMC, locatie AMC.
Medewerkers van Amsterdam UMC kunnen via [intranet](https://intranet.amc.nl/web/organisatie/clusters/afdelingsoverzicht/eds-consult.htm)
ondersteuning aanvragen.
