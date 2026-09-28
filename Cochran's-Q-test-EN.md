# Cochran's Q test

Deze pagina lezen in het [Nederlands](Cochran's-Q-toets).

> *This page was translated from the [Dutch-language original](Cochran's-Q-toets) using AI and has not been fully reviewed. Where the two differ, the Dutch version takes precedence.*

## How do I compare proportions across three paired levels?

*In our study we looked at the presence of a particular type of cell in biopsies taken from different areas of the esophagus. For each patient we took three biopsies (1 from each area). The outcome of the biopsies is dichotomous (presence or absence of the cell type). The outcome was as shown in the table. How do I test whether there is a difference across the three areas?*

<table>
<tr>
  <td align="left"></td>
  <td align="center">area 1</td>
  <td align="center">area 2</td>
  <td align="center">area 3</td>
</tr>
<tr>
  <td>Present</td>
  <td align="center">1</td>
  <td align="center">4</td>
  <td align="center">12</td>
</tr>
<tr>
  <td>Absent</td>
  <td align="center">14</td>
  <td align="center">11</td>
  <td align="center">3</td>
</tr>
<tr>
  <td>Total</td>
  <td align="center">15</td>
  <td align="center">15</td>
  <td align="center">15</td>
</tr>
</table>

For this comparison you can use Cochran's Q test. This tests, in a single test, whether there is a difference across the three paired areas. If a difference is found, you can optionally zoom in on a pairwise comparison between 2 areas using [McNemar's test](McNemar's-test-EN).

## Where do I find Cochran's Q test in SPSS?

You will find the test in two places: 1) via Analyze -> Nonparametric Tests -> Legacy Dialogs -> K Related Samples and 2) via Analyze -> Nonparametric Tests -> Related Samples.

## References

- [YouTube video showing how to use the test in SPSS](http://www.youtube.com/watch?v=td5lZvp07Kg)

---

Finished reading? You can go to the [Overview](Overview-EN) of all topics, or to [Choosing a test](Choosing-the-right-test-EN) for help picking a suitable test or analysis. Want to learn more about biostatistics? Then follow the [AMC e-learning Practical Biostatistics](https://elearningbiostatistics.com). Did you find something on these pages that isn't correct? Does a link not work? Or would you like to contribute to the wiki? Then get in [touch](Contributing-EN) with us.

This biostatistics wiki is an initiative of the former statistics helpdesk of Amsterdam UMC, location AMC.
Amsterdam UMC staff can request statistical support via
[intranet](https://intranet.amc.nl/web/organisatie/clusters/afdelingsoverzicht/eds-consult.htm).
