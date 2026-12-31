---
title: Note
source: content/P2-statistics/05-interval-estimation/notes.md
source_hash: "b78e3878"
translator: agent
reviewed_by: ""
---

## Storia

Gli enunciati secondo cui un parametro appartiene a un intervallo con una certa probabilità sono molto anteriori al nome «intervallo di confidenza». Anders Hald trova un'analisi di questo tipo in una memoria di Laplace del 1774, e una non bayesiana in una memoria di Lagrange del 1776 [@miller2026c]. Tutte e due riguardano la probabilità di successo nelle prove di Bernoulli. R. A. Fisher propose l'intervallo fiduciale in un articolo del 1930 intitolato «Inverse Probability» [@fisher1930].

Jerzy Neyman introdusse il termine nel 1934, in un articolo sul metodo campionario rappresentativo. Propose di chiamare certi intervalli «gli intervalli di confidenza» e definì la probabilità scelta il «coefficiente di confidenza» [@neyman1934; @miller2026c]. Nel 1937 diede la teoria generale, in cui il livello di confidenza è una proprietà del metodo su tutti i campioni [@neyman1937]. Questa è l'interpretazione del @pit:cint-probability-of-mu.

Gli intervalli per una proporzione hanno una storia loro. Edwin Wilson trovò l'intervallo della @def:cint-wilson nel 1927, risolvendo una disequazione di secondo grado in $p$ [@wilson1927]. C. J. Clopper ed E. S. Pearson pubblicarono l'intervallo esatto della @def:cint-clopper-pearson nel 1934, in un articolo su «limiti di confidenza o fiduciali» per la distribuzione binomiale [@clopper1934]. Alan Agresti e Brent Coull scoprirono nel 1998 che l'intervallo esatto copre troppo spesso e l'intervallo di Wald troppo raramente. L'intervallo di punteggio di Wilson copre in modo prossimo al livello, e così pure l'intervallo di Wald dopo aver aggiunto due successi e due fallimenti [@agresti1998]. Lawrence Brown, Tony Cai e Anirban DasGupta dimostrarono nel 2001 che la copertura irregolare dell'intervallo di Wald dura molto più a lungo, al crescere di $n$, di quanto si pensasse. Raccomandarono l'intervallo di Wilson, oppure un intervallo basato sulla legge a priori di Jeffreys per $n$ piccolo, e l'intervallo di Agresti e Coull per $n$ più grande [@brown2001].

Il problema a due campioni con varianze disuguali risale alla domanda di Student. F. E. Satterthwaite pubblicò nel 1946 una distribuzione approssimata di stime di componenti di varianza [@satterthwaite1946], e B. L. Welch trattò nel 1947 la generalizzazione del problema di Student a più popolazioni con varianze diverse [@welch1947]. La formula per $\nu$ della @prop:cint-welch è spesso chiamata formula di Welch-Satterthwaite. I dati sul sonno di questo capitolo provengono dall'articolo di Student del 1908 [@student1908], e i calci di cavallo dal libro di Bortkiewicz del 1898 [@bortkiewicz1898].

## Dove porta questo capitolo

Il Capitolo 6 trasforma gli intervalli in test e viceversa: un valore di $\theta$ appartiene a un insieme di confidenza esattamente quando un test al livello $\alpha$ lo accetta. Dà anche il teorema di Wilks, la fonte del numero 1.92 dell'intervallo di verosimiglianza, dimostrato per un parametro ed enunciato per più parametri. Il Capitolo 7 presenta gli intervalli di credibilità bayesiani, che sono enunciati di probabilità su $\theta$ dati i dati, l'interpretazione che il @pit:cint-probability-of-mu vieta per gli intervalli di confidenza. Con una legge a priori piatta, il suo intervallo di credibilità per una media normale coincide con l'intervallo $t$ di questo capitolo. Il Capitolo 9 costruisce intervalli mediante il bootstrap quando non si conosce nessun pivot. P7 tratta gli intervalli asintotici in generale.

## Letture consigliate

Wasserman (2004) tratta gli intervalli di questo capitolo in sezioni brevi, insieme alla fascia DKW [@wasserman2004]. Brown, Cai e DasGupta (2001) confrontano in dettaglio gli intervalli per una proporzione [@brown2001]. Van der Vaart (1998) dimostra in generale i risultati asintotici della @sec:cint-wald e della @sec:cint-likelihood [@vandervaart1998]. Efron e Hastie (2016) mettono gli intervalli di confidenza accanto alle loro alternative bayesiane e bootstrap [@efron2016]. L'articolo di Neyman del 1937 è lungo, ma le sue prime sezioni spiegano l'idea con chiarezza [@neyman1937].

## Lean

Mathlib contiene la legge binomiale come `PMF.binomial` e come misura `ProbabilityTheory.binomial`, la legge normale come `ProbabilityTheory.gaussianReal`, la legge gamma come `ProbabilityTheory.gammaMeasure` e la legge beta come `ProbabilityTheory.betaMeasure`. La funzione di ripartizione di una legge su $\mathbb R$ è `ProbabilityTheory.cdf`. La maggiorazione dell'unione nella dimostrazione della @prop:cint-bonferroni è `MeasureTheory.measure_biUnion_finset_le`. Mathlib non contiene le leggi $t$, chi-quadrato o $F$, quindi il @thm:cint-t-interval ne ha bisogno prima. Un modulo Lean definirebbe un insieme di confidenza come una funzione dai campioni agli insiemi con un limite inferiore sulla copertura, e dimostrerebbe il @thm:cint-pivot-interval, il @thm:cint-clopper-pearson-coverage e la @prop:cint-bonferroni.
