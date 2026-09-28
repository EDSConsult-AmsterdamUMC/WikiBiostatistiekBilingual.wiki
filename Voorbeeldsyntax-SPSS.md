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
