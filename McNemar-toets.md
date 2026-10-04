# McNemar toets

Read this page in [English](McNemar's-test-EN).

> **Auteur:** dr. ir. N. van Geloven  
> [Auteurschap op deze site](Auteurschap)

## Inhoud

- [Wanneer gebruik ik de McNemar toets?](#wanneer-gebruik-ik-de-mcnemar-toets)
- [Kan ik de McNemar gebruiken bij het vergelijken van sens en spec van twee testen uitgevoerd bij dezelfde patienten ?](#kan-ik-de-mcnemar-gebruiken-bij-het-vergelijken-van-sens-en-spec-van-twee-testen-uitgevoerd-bij-dezelfde-patienten-)
- [Kan ik bij een 0 in mijn 2x2 tabel de McNemar toets nog gebruiken?](#kan-ik-bij-een-0-in-mijn-2x2-tabel-de-mcnemar-toets-nog-gebruiken)
- [Waar vind ik de McNemar test in SPSS?](#waar-vind-ik-de-mcnemar-test-in-spss)
- [Referenties](#referenties)

De McNemar toets is een toets voor het vergelijken van [gepaarde](KEUZE-TOETS#heb-ik-gepaarde-of-ongepaarde-data) proporties. Bijvoorbeeld bij het vergelijken van een voor en een na meting. De toets wordt ook wel McNemar's test of symmetry of McNemar symmetry chi-square test genoemd, omdat er gekeken wordt of de cellen van de 2x2 tabel symmetrisch verdeeld zijn.

Als de twee metingen niet gepaard zijn (maar bij verschillende groepen patienten bepaald), wordt er voor het vergelijken van proporties gebruik gemaakt van de [Chi-kwadraat toets](Chi-kwadraat-toets) of [Fisher's exact toets](Fisher's-exact-toets).

## Wanneer gebruik ik de McNemar toets?

Als je wilt toetsen of de waardes een van twee maal gemeten, gepaarde proporties van elkaar verschillen, kun je de McNemar toets gebruiken. Bijvoorbeeld als je wilt testen of twee diagnostische methodes evenvaak een bepaalde diagnose stellen.

Stel we vergelijken of de diagnose "bandletsel" na kneuzing van de enkel op basis van lichamelijk onderzoek hetzelfde resultaat geeft als wanneer er met behulp van echografie aanwezigheid van bandletsel bepaald wordt. Bij 200 gekneusde enkels is de diagnose wel of geen bandletsel vastgesteld op basis van lichamelijk onderzoek en, onafhankelijk daarvan, op basis van echografie. Dit levert de volgende tabel op:

<table>
<tr>
  <td></td>
  <td></td>
  <td colspan="2" align="center">Lichamelijk onderzoek</td>
</tr>
<tr>
  <td align="left"></td>
  <td align="center"></td>
  <td width="120" align="center">wel bandletsel</td>
  <td width="120" align="center">geen bandletsel</td>
</tr>
<tr>
  <td rowspan="2" align="center">Echografie</td>
  <td align="center">wel bandletsel</td>
  <td align="center">150</td>
  <td align="center">11</td>
</tr>
<tr>
  <td align="center">geen bandletsel</td>
  <td align="center">9</td>
  <td align="center">30</td>
</tr>
</table>

In dit geval zijn de proporties 161/200 en 159/200 zeer vergelijkbaar en concludeert de McNemar toets dat beide methodes evenvaak bandletsel aanwijzen (p=0,64).

## Kan ik de McNemar gebruiken bij het vergelijken van sens en spec van twee testen uitgevoerd bij dezelfde patienten ?

*Ik heb een vraag over het vergelijken van [sensitiviteit en specificiteit](Diagnostisch-onderzoek#wat-wordt-bedoeld-met-sensitiviteit-en-specificiteit) van verschillende diagnostische modaliteiten. De betreffende onderzoeker heeft van 2 verschillende modaliteiten de sens en spec bepaald bij dezelfde patienten. Is het mogelijk om deze statistisch te vergelijken om te concluderen dat de ene modaliteit beter is dan de ander? Zo ja, kan het met eenvoudige McNemar testen of moeten we iets anders doen?*

Ja, als je selecteert op iedereen die volgens de gouden standaard positief is, dan kun je een McNemar doen om te zien of de 1 van de 2 modaliteiten meer 'true positives' geeft. Evenzo kun je selecteren op iedereen die volgens de gouden standaard negatief is en dan met een McNemar bekijken of 1 van de 2 modaliteiten meer 'true negatives' geeft.

## Kan ik bij een 0 in mijn 2x2 tabel de McNemar toets nog gebruiken?

*Graag zou ik een vraag stellen over het vergelijken van twee metingen in gepaarde data (het gaat om zeer kleine patientenaantallen, wat gezien de zeldzaamheid van de ziekte helaas niet te verbeteren is). In de eerste meting bereiken 5 v/d 12 patienten de normale waarden, in de tweede soort meting 0/12. Kan ik hier uberhaupt enige statistiek op doen, bijv mcNemar test? Of zijn de getallen gewoon echt te klein? Een 2x2 tabel ziet er dus zo uit:*

<table>
<tr>
  <td></td>
  <td></td>
  <td colspan="2" align="center">Meting 2</td>
</tr>
<tr>
  <td align="left"></td>
  <td align="center"></td>
  <td width="120" align="center">yes</td>
  <td width="120" align="center">no</td>
</tr>
<tr>
  <td rowspan="2" align="center">Meting 1</td>
  <td align="center">yes</td>
  <td align="center">0</td>
  <td align="center">5</td>
</tr>
<tr>
  <td align="center">no</td>
  <td align="center">0</td>
  <td align="center">7</td>
</tr>
</table>

Om op statistisch verantwoorde wijze een toets hierop uit te voeren, zou je de exacte versie van de mcNemar toets kunnen gebruiken. Zie ook deze [website](http://cran.r-project.org/web/packages/exact2x2/vignettes/exactMcNemar.pdf) over mogelijkheden daarvoor, geimplementeerd in [R](Statistische-software) [package exact2x2](http://cran.r-project.org/web/packages/exact2x2/exact2x2.pdf).

## Waar vind ik de McNemar test in SPSS?

Je vindt de McNemar toets in SPSS 16 onder Analyze -> Nonparametric Tests -> Legacy Dialogs -> 2 Related Samples. Vink McNemar aan onder Test Type (Wilcoxon kan uitgevinkt worden).

## Referenties

-

---

Klaar met lezen? Je kunt naar het [Overzicht](Overzicht) van alle statistische onderwerpen op deze wiki gaan of naar de pagina [Keuze toets](KEUZE-TOETS) voor hulp bij het uitzoeken van een geschikte toets of analyse. Wil je meer leren over biostatistiek? Volg dan de [AMC e-learning Practical Biostatistics](https://elearningbiostatistics.com). Vind je op deze pagina's iets dat niet klopt? Werkt een link niet? Of wil je bijdragen aan de wiki? Neem dan [contact](Meeschrijven) met ons op.

De wiki biostatistiek is een initiatief van de voormalige helpdesk statistiek van Amsterdam UMC, locatie AMC.
Medewerkers van Amsterdam UMC kunnen via [intranet](https://intranet.amc.nl/web/organisatie/clusters/afdelingsoverzicht/eds-consult.htm)
ondersteuning aanvragen.
