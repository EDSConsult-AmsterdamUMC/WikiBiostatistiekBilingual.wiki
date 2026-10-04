# Kruskal Wallis

Read this page in [English](Kruskal-Wallis-EN).

> **Auteur:** dr. ir. N. van Geloven  
> [Auteurschap op deze site](Auteurschap)

## Inhoud

- [Wanneer gebruik ik Kruskal Wallis?](#wanneer-gebruik-ik-kruskal-wallis)
- [Kan in na een Kruskal Wallis een 'post hoc' analyse doen op de groepen onderling?](#kan-in-na-een-kruskal-wallis-een-post-hoc-analyse-doen-op-de-groepen-onderling)
- [Waar vind ik Kruskal Wallis in SPSS?](#waar-vind-ik-kruskal-wallis-in-spss)
- [Referenties](#referenties)

De Kruskal-Wallis toets is een niet parametrische toetsingsprocedure voor het testen van hypothesen over de medianen van (semi-continue) data. De Kruskal Wallis toetst of de medianen van twee of meer onafhankelijke groepen gelijk zijn. Intuitief is de Kruskal Wallis gelijk aan een [One-way ANOVA](One-way-ANOVA), waarbij de data vervangen zijn door hun rangpositie.

## Wanneer gebruik ik Kruskal Wallis?

Als je wilt toetsen of de medianen van twee of meer groepen aan elkaar gelijk zijn, kun je de Kruskal Wallis gebruiken. In de praktijk wordt de Kruskal Wallis alleen gebruikt bij het vergelijken van drie of meer groepen. Voor de vergelijking van twee groepen wordt de [Mann-Whitney U toets](Mann-Whitney-U-toets) gebruikt. De Kruskal Wallis veronderstelt geen normaal verdeelde data. Hij wordt daarom vaak gebruikt wanneer niet aan de aannames van de [One-way ANOVA](One-way-ANOVA) voldaan zijn.

Voorbeeld van het gebruik van de Kruskal Wallis:
Stel je wilt testen of het aantal kinderen per gezin gelijk is in Nederland, België, Frankrijk en Duitsland.

<table>
<tr>
  <th colspan="6" align="left">Table 1. A comparison of family size in different countries</th>
</tr>
<tr>
  <td align="left">Variable*</td>
  <td align="center">Netherlands</td>
  <td align="center">Belgium</td>
  <td align="center">France</td>
  <td align="center">Germany</td>
  <td align="center">p-value**</td>
</tr>
<tr>
  <td>Family size</td>
  <td align="center">1,8 (1,1 ; 3,4)</td>
  <td align="center">1,6 (0,9 ; 4,1)</td>
  <td align="center">2,2 (1,2 ; 4,2)</td>
  <td align="center">2,1 (1,5 ; 3,6)</td>
  <td align="center">0,12</td>
</tr>
<tr>
  <td colspan="6" rowspan="2">*Variables are denoted as median (25%th quartile ; 75%th quartile). **Group differences were tested with Kruskal Wallis.</td>
</tr>
</table>

## Kan in na een Kruskal Wallis een 'post hoc' analyse doen op de groepen onderling?

*Ik heb drie patientgroepen (poliepgrootte 1-5 mm, 6-9 mm of >10 mm). Ik wil kijken of er tussen deze groepen een verschil is in absolute bloedwaarde (in ngHb/ml). Deze waarde, de absolute FIT-waarde genoemd, is niet normaal verdeeld. Hieruit concludeer ik dat als ik wil weten of er significante verschillen zitten tussen de 3 poliepgroepen, ik dit moet onderzoeken met de Kruskal-wallis test. Hier komt een p-waarde uit van 0.000 dus significant. Ik weet nu echter nog niet waar het grote verschil in zit, tussen groep 1 en 2, 1 en 3 etc. Als ik dit zou willen weten in een normaal verdeelde groep, zou ik na de [one-way ANOVA](One-way-ANOVA) post-hoc analysis doen. Is dit ook mogelijk na een Kruskal Wallis toets?*

Ja, dat is inderdaad mogelijk. Je zou de groepen onderling (1 vs 2, 2 vs 3, 1 vs 3) kunnen vergelijken met losse [Mann Whitney U toetsen](Mann-Whitney-U-toets) om te zien waar het verschil precies optreedt. Hou wel het aantal toetsen en bijbehorende problemen met [multiple testing](Multiple-testing) in het oog. Wellicht kun je met 2 van de 3 onderlinge toetsen af? Eventueel kun je voor deze 'inzoomtoetsen' een [strenger significantieniveau aanhouden](Multiple-testing#wanneer-moet-ik-corrigeren-voor-multiple-testing). 

## Waar vind ik Kruskal Wallis in SPSS?

Je vindt de Kruskal Wallis toets in SPSS onder Analyze -> Nonparametric Tests -> (Legacy Dialogs) -> K Independent Samples of via de Analyze -> Nonparametric Tests -> Independent samples wizard.

## Referenties

---

Klaar met lezen? Je kunt naar het [Overzicht](Overzicht) van alle statistische onderwerpen op deze wiki gaan of naar de pagina [Keuze toets](KEUZE-TOETS) voor hulp bij het uitzoeken van een geschikte toets of analyse. Wil je meer leren over biostatistiek? Volg dan de [AMC e-learning Practical Biostatistics](https://elearningbiostatistics.com). Vind je op deze pagina's iets dat niet klopt? Werkt een link niet? Of wil je bijdragen aan de wiki? Neem dan [contact](Meeschrijven) met ons op.

De wiki biostatistiek is een initiatief van de voormalige helpdesk statistiek van Amsterdam UMC, locatie AMC.
Medewerkers van Amsterdam UMC kunnen via [intranet](https://intranet.amc.nl/web/organisatie/clusters/afdelingsoverzicht/eds-consult.htm)
ondersteuning aanvragen.
