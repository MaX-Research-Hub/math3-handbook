---
title: Distribuzioni discrete classiche
source: content/P1-probability/05-discrete-distributions/index.md
source_hash: "1fbc799f"
translator: agent
reviewed_by: ""
---

Dal 1875 al 1894 l'esercito prussiano registrò, per ogni corpo d'armata e ogni anno, il numero di soldati uccisi dal calcio di un cavallo. Un decesso così è raro e nessuno può prevederlo. Eppure i conteggi seguono una legge. Nel 1898 Ladislaus von Bortkiewicz prese 200 di questi corpo-anni (un corpo d'armata in un anno) e contò quanti erano senza decessi, quanti con un decesso, quanti con due e così via [@bortkiewicz1898]. La @fig:dl-rare-events confronta i suoi conteggi con le previsioni di una formula, $200 \, e^{-\lambda} \lambda^k / k!$ con $\lambda = 0.61$. Le due serie di barre sono quasi uguali.

::: figure fig:dl-rare-events {fig=p1-rare-events width=1}
I dati sui calci di cavallo. (a) Il numero di corpo-anni con 0, 1, 2, 3 e 4 decessi (barre), e il numero previsto dalla legge di Poisson con media 0.61 (punti). (b) Lo stesso confronto come frazione dei 200 corpo-anni, su una scala che rende visibili le celle piccole.
:::

La formula è la distribuzione di Poisson, e questo capitolo spiega perché si adatta. Ogni soldato ha una piccola probabilità di morire in un anno, e i soldati sono molti. Un conteggio di eventi rari tra molte probabilità indipendenti è vicino a Poisson, quali che siano i dettagli. La stessa legge conta gli errori di battitura su una pagina, le chiamate a un servizio di assistenza in un minuto e i decadimenti di atomi in un secondo.

La legge di Poisson è una delle sei distribuzioni discrete classiche. Tutte derivano da un modello semplice: una sequenza di prove, ognuna un successo o un insuccesso. La distribuzione di Bernoulli descrive una prova. La distribuzione binomiale conta i successi in $n$ prove indipendenti. Le distribuzioni geometrica e binomiale negativa contano le prove fino al primo o all'$r$-esimo successo. La distribuzione ipergeometrica conta i successi quando si estrae senza reimmissione da un'urna. La distribuzione di Poisson è il limite della binomiale quando le prove sono molte e i successi rari. Il Capitolo 3 ha incontrato quattro di queste leggi come esempi (nell'@ex:rv-pmf-examples). Qui ognuna riceve la sua media, la sua varianza, la sua forma e le situazioni che descrive. Alla fine, una tabella le raccoglie tutte.

## Obiettivi

Dopo questo capitolo potrai:

- riconoscere le distribuzioni di Bernoulli, binomiale, geometrica, binomiale negativa, ipergeometrica e di Poisson nella descrizione di un esperimento;
- calcolare probabilità, medie e varianze per ognuna di queste, e dimostrare le formule per le medie e le varianze;
- dimostrare la proprietà di assenza di memoria della legge geometrica, e spiegare che cosa significa per un tempo di attesa;
- decidere quando la legge ipergeometrica è vicina alla legge binomiale, e dimostrare il limite;
- dimostrare che le leggi binomiali con $np \to \lambda$ tendono alla legge di Poisson con media $\lambda$, e usare la legge di Poisson per eventi rari;
- adattare una legge di Poisson a conteggi come i dati sui calci di cavallo, e giudicare l'adattamento.

## Prerequisiti

Dal Capitolo 2 servono gli eventi indipendenti e il modello degli infiniti lanci di una moneta (@def:mutually-independent, @thm:cp-coin-tossing). Dal Capitolo 3 servono le variabili aleatorie discrete e le loro funzioni di massa (@def:rv-discrete, @def:pmf). Dal Capitolo 4 servono il valore atteso, la linearità, la varianza e la formula della coda (@def:expectation-discrete, @thm:linearity-expectation, @prop:variance-formula, @prop:tail-formula). Da N1 servono la serie geometrica (@eq:ser-geometric), la derivazione delle serie di potenze (@thm:power-series-differentiable), la serie binomiale (@thm:binomial-series) e il limite $(1 + x/n)^n \to e^x$ (@prop:elem-exp-limit).
