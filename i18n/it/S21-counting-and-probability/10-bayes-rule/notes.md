---
title: Note
source: content/S21-counting-and-probability/10-bayes-rule/notes.md
source_hash: "b1c1d39a"
translator: agent
reviewed_by: ""
---

## Storia

Thomas Bayes nacque a Londra nel 1702 e morì a Tunbridge Wells nel 1761. Il suo amico Richard Price trovò un saggio sulla probabilità tra le sue carte e lo inviò alla Royal Society [@oconnor2004ba]. Il saggio apparve nelle *Philosophical Transactions* [@bayes1763]. Vi si determina la probabilità di una causa a partire dagli eventi che osserviamo. Le note della @sec:given-information indicano quali delle sue proposizioni danno le regole di quel capitolo.

Pierre-Simon Laplace trattò la stessa questione, la probabilità delle cause a partire dagli eventi, in una memoria del 1774 [@laplace1986]. La sua *Théorie analytique des probabilités* del 1812 contiene la regola di questo capitolo. Henri Poincaré le diede il nome di Bayes molto più tardi [@oconnor1999la].

La domanda dell'@ex:bay-casscells fu posta nel 1978 a 60 medici e studenti di medicina della Harvard Medical School. Solo 11 dei 60 diedero la risposta corretta, circa il 2%. La risposta più comune fu il 95%, data da 27 di loro [@casscells1978; @manrai2014]. Una ripetizione dello studio, pubblicata nel 2014, pose la stessa domanda a 61 medici e studenti in un ospedale vicino a Boston. Solo 14 diedero la risposta corretta e 27 risposero ancora 95% [@manrai2014].

Steve Selvin espose il problema delle tre porte e la sua soluzione in una lettera a *The American Statistician* nel 1975 [@selvin1975].

## Dove porta questo capitolo

P1, *Probabilità*, usa di nuovo il teorema di Bayes per le variabili aleatorie. Nel metodo bayesiano della statistica, la probabilità a priori e quella a posteriori diventano distribuzioni intere, e ogni nuovo dato le aggiorna come nella @sec:bay-update. Il teorema di Bayes è anche alla base di molti metodi che apprendono dai dati, dai filtri della posta indesiderata alle diagnosi in medicina.

## Altri libri

Grinstead e Snell [@grinstead1997, Capitolo 4] trattano il teorema di Bayes con le diagnosi mediche e il problema delle tre porte, e danno simulazioni. Blitzstein e Hwang [@blitzstein2019, Capitolo 2] spiegano la regola con molti esempi raccontati, compresa la forma con la quota (odds).
