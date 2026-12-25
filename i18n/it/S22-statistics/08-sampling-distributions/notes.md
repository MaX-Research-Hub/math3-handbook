---
title: Note
source: content/S22-statistics/08-sampling-distributions/notes.md
source_hash: "f7d5ed55"
translator: agent
reviewed_by: ""
---

## Storia

Abraham de Moivre (1667-1754) fu un matematico francese che visse a Londra. In un opuscolo in latino del 13 novembre 1733 dimostrò che la distribuzione binomiale per un gran numero di lanci di una moneta è vicina a una curva che oggi chiamiamo curva normale [@oconnor2004m]. Questo è il primo utilizzo della curva normale come approssimazione. Pubblicò il risultato in inglese nelle edizioni successive del suo libro sul caso [@demoivre1756]. Nel linguaggio di questo capitolo, scoprì che il numero di teste $X$ in $n$ lanci ha una distribuzione con forma normale quando $n$ è grande.

Pierre-Simon Laplace (1749-1827) scrisse la sua Théorie analytique des probabilités nel 1812 [@laplace1812; @oconnor1999la]. Studiò somme di molti piccoli errori di osservazione e trovò che la forma normale compare anche per queste somme. Le condizioni esatte del teorema arrivarono in seguito. Fischer racconta questa storia, da Laplace alla teoria moderna delle probabilità [@fischer2011].

Nel 1908 William Gosset, che scriveva con lo pseudonimo di Student, trovò la distribuzione campionaria esatta di una statistica per campioni piccoli provenienti da una popolazione normale [@student1908]. Il Capitolo 9 racconta questa parte della storia.

## Dove porta questo capitolo

Il Capitolo 9 ribalta la @prop:sdi-95. Se $\hat{p}$ è entro $1.96\operatorname{SE}$ da $p$ nel 95% di tutti i campioni, allora $p$ è entro $1.96\operatorname{SE}$ da $\hat{p}$ nel 95% di tutti i campioni. Questo dà l'intervallo di confidenza. Il Capitolo 10 chiede se un risultato di un campione è lontano da un valore dichiarato, misurato in errori standard. Entrambi i capitoli hanno bisogno dell'errore standard di questo capitolo. In P1 la varianza di una somma, la legge dei grandi numeri e il teorema del limite centrale vengono presentati con dimostrazioni complete per variabili casuali generali.

## Altri libri

Freedman, Pisani e Purves [@freedman2007] spiegano l'errore standard con un modello a scatola: la popolazione è una scatola di biglietti e un campione è un insieme di estrazioni dalla scatola. I loro esercizi sulla legge della radice quadrata sono un buon allenamento. Diez, Çetinkaya-Rundel e Barr [@diez2019] costruiscono la distribuzione campionaria di $\hat{p}$ per simulazione, come fa la Sezione 2, e danno la regola dei 10 successi e 10 insuccessi. Stigler [@stigler1986] racconta la storia dell'approssimazione normale da de Moivre a Laplace e oltre.
