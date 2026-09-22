# Wilcoxon signed rank toets

Read this page in [English](Wilcoxon-signed-rank-toets-EN).


## Inhoud

- [Wanneer gebruik ik de Wilcoxon signed-rank toets?](#wanneer-gebruik-ik-de-wilcoxon-signed-rank-toets)
- [Kan ik met de Wilcoxon signed-rank test twee visualisatiemethodes met elkaar vergelijken?](#kan-ik-met-de-wilcoxon-signed-rank-test-twee-visualisatiemethodes-met-elkaar-vergelijken)
- [Waar vind ik de Wilcoxon signed-rank toets in SPSS?](#waar-vind-ik-de-wilcoxon-signed-rank-toets-in-spss)
- [Referenties](#referenties)

De Wilcoxon signed-rank toets is een niet-parametrische toets voor het vergelijken van een (semi-)continue variabele tussen twee [gepaarde](KEUZE-TOETS#heb-ik-gepaarde-of-ongepaarde-data) groepen. 

## Wanneer gebruik ik de Wilcoxon signed-rank toets?

Als je wilt toetsen of de waardes een van twee maal gemeten, gepaarde, (semi-)continue variabele verschillen, kun je de Wilcoxon signed-rank toets gebruiken. Bijvoorbeeld als je wilt testen of de resultaten twee CT scans van een patiënt van elkaar verschillen.

De Wilcoxon signed rank toets wordt vaak gebruikt als alternatief voor de [gepaarde t-toets](T-toets), omdat de Wilcoxon signed rank toets geen normaal verdeelde data veronderstelt. De toets mag altijd gebruikt worden, voor alle [ordinale](KEUZE-TOETS#van-welk-type-is-mijn-uitkomstmaat) data. 

Voorbeeld van het gebruik van de Wilcoxon signed-rank toets:

<table>
<tr>
  <th colspan="4" align="left">Table 1. Results of repeated CT scans.</th>
</tr>
<tr>
  <td align="left">Variable*</td>
  <td align="center">scan 1</td>
  <td align="center">scan 2</td>
  <td align="center">p-value**</td>
</tr>
<tr>
  <td>CT measurement</td>
  <td align="center">1004 [565;1222]</td>
  <td align="center">1114 [668;1485]</td>
  <td align="center">0.03</td>
</tr>
<tr>
  <td colspan="4" rowspan="2"><ul>
<li>Variables are denoted as median [inter quartile range]. **Differences between the two scans were tested with the Wilcoxon signed-rank test.</li>
</ul></td>
</tr>
</table>

## Kan ik met de Wilcoxon signed-rank test twee visualisatiemethodes met elkaar vergelijken?

*In het onderzoek heb ik bij 73 patiënten 2 verschillende methoden gebruikt om tumoren te visualiseren tijdens de operatie. Ik wil onderzoeken of methode 1 afwijkende/verdachte plekken beter kan visualiseren dan methode 2. Daarom wil ik berekenen of methode 1 significant meer plekken visualiseert dan methode 2. Mijn voorstel is dat we dit doen middels de Wilcoxon signed-rank test. Is dit de juiste test hiervoor?*

Begrijp ik goed dat je bij iedere patiënt beide visualisatiemethoden gebruikt hebt en dus gepaarde waarnemingen hebt? De Wilcoxon signed-rank test klinkt dan als een goede optie om de gemeten tumoren met elkaar te vergelijken. Je vergelijkt dan eigenlijk de mediane aantallen tumoren per patiënt (i.p.v. het gemiddelde zoals bij een t-toets).

## Waar vind ik de Wilcoxon signed-rank toets in SPSS?

Je vindt de test in SPSS 28 onder Analyze -> Non-parametric Tests -> Related Samples.

## Referenties

---

Klaar met lezen? Je kunt naar het [Overzicht](Overzicht) van alle statistische onderwerpen op deze wiki gaan of naar de pagina [Keuze toets](KEUZE-TOETS) voor hulp bij het uitzoeken van een geschikte toets of analyse. Wil je meer leren over biostatistiek? Volg dan de [AMC e-learning Practical Biostatistics](https://elearningbiostatistics.com). Vind je op deze pagina's iets dat niet klopt? Werkt een link niet? Of wil je bijdragen aan de wiki? Neem dan [contact](Meeschrijven) met ons op.

De wiki biostatistiek is een initiatief van de voormalige helpdesk statistiek van Amsterdam UMC, locatie AMC.
Medewerkers van Amsterdam UMC kunnen via [intranet](https://intranet.amc.nl/web/organisatie/clusters/afdelingsoverzicht/eds-consult.htm)
ondersteuning aanvragen.
