---
title: Distribuzioni congiunte
source: content/P1-probability/07-joint-distributions/index.md
source_hash: "8c0cadd8"
translator: agent
reviewed_by: ""
---

Nel 1889 Joseph Bertrand pose una domanda semplice [@bertrand1889]. Traccia una corda di una circonferenza a caso. Qual è la probabilità che la corda sia più lunga del lato del triangolo equilatero inscritto nella circonferenza? Diede tre risposte, $\frac13$, $\frac12$ e $\frac14$, e ogni risposta ha una dimostrazione corretta. La @fig:jd-bertrand-chords mostra i tre modi di tracciare la corda.

::: figure fig:jd-bertrand-chords {fig=p1-bertrand-chords width=1}
Tre modi di tracciare una corda casuale della circonferenza unitaria, con 40 corde per ogni modo. Una corda è disegnata in nero quando è più lunga del lato $\sqrt3$ del triangolo inscritto. (a) Due estremi, ognuno uniforme sulla circonferenza: la frazione di corde lunghe è $\frac13$. (b) Una direzione uniforme e una distanza dal centro uniforme su $[0, 1]$: la frazione è $\frac12$. (c) Un punto medio uniforme nel disco: la frazione è $\frac14$.
:::

Le parole «a caso» non descrivono un solo esperimento. Ogni metodo della figura prende due numeri casuali: due angoli, oppure un angolo e una distanza, oppure le due coordinate di un punto. La risposta dipende da come i due numeri sono distribuiti insieme, e i tre metodi usano tre leggi congiunte diverse. Per parlare di una corda casuale, bisogna dire quale legge congiunta si intende.

## Obiettivi

Dopo questo capitolo potrai:

- descrivere una coppia di variabili aleatorie con una funzione di ripartizione congiunta, una funzione di massa o una densità, trovare le marginali e verificare l'indipendenza;
- calcolare la legge di una somma di variabili indipendenti come convoluzione, e dimostrare che le somme di variabili di Poisson indipendenti sono di Poisson;
- calcolare covarianze e correlazioni, e usarle per trovare la varianza di una somma;
- cambiare variabili nel piano, spiegare il paradosso di Bertrand e verificare le sue tre risposte con una simulazione;
- lavorare con la legge normale bivariata: la sua densità, le sue marginali e le sue curve di livello.

## Prerequisiti

Ti servono la continuità della probabilità (@thm:continuity-of-probability), gli eventi mutuamente indipendenti (@def:mutually-independent), le variabili aleatorie con le loro funzioni di ripartizione, funzioni di massa e densità (@def:random-variable, @def:distribution-function, @def:pmf, @def:density), e il valore atteso con le sue regole (@def:expectation-general, @thm:linearity-expectation, @thm:lotus, @def:variance). I Capitoli 5 e 6 danno le leggi con il nome. Due sezioni usano risultati di N2, che non è un prerequisito di questo libro. La @sec:jd-joint-densities introduce gli integrali doppi su regioni semplici, dal Capitolo 10 di N2, e ripassa tutto quello che serve nelle sezioni successive. La @sec:jd-change-of-variables prende la formula di cambio di variabile dal Capitolo 11 di N2.
