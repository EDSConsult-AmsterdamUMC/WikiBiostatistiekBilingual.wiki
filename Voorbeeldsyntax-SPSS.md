# Voorbeeldsyntax SPSS

Read this page in [English](Example-SPSS-syntax-EN).

# Grafisch testen van de proportional hazards-aanname in een Cox proportional hazards-model

Variabelen: 

survt -> follow up tijd per patiënt

status -> status (1=event, 0=gecensureerd)

treatment -> behandeling (1=treatment A, 2=treatment B)

gender -> geslacht (m/v)

age -> leeftijd (continu)

Met de volgende syntax zou de PH-aanname voor de variabele gender getest kunnen worden:

COXREG survt 

/STATUS=status(1) 

/STRATA=gender

/CONTRAST (treatment)=Indicator(1)

/METHOD=ENTER age treatment

/PLOT LML

/CRITERIA=PIN(.05) POUT(.10) ITERATE(20).

---

Klaar met lezen? Je kunt naar het [Overzicht](Overzicht) van alle statistische onderwerpen op deze wiki gaan of naar de pagina [Keuze toets](KEUZE-TOETS) voor hulp bij het uitzoeken van een geschikte toets of analyse. Wil je meer leren over biostatistiek? Volg dan de [AMC e-learning Practical Biostatistics](https://elearningbiostatistics.com). Vind je op deze pagina's iets dat niet klopt? Werkt een link niet? Of wil je bijdragen aan de wiki? Neem dan [contact](Meeschrijven) met ons op.

De wiki biostatistiek is een initiatief van de voormalige helpdesk statistiek van Amsterdam UMC, locatie AMC.
Medewerkers van Amsterdam UMC kunnen via [intranet](https://intranet.amc.nl/web/organisatie/clusters/afdelingsoverzicht/eds-consult.htm)
ondersteuning aanvragen.
