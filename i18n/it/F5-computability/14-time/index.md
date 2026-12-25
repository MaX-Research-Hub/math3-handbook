---
title: "Tempo: il ponte verso P, NP e il teorema di Cook e Levin"
source: content/F5-computability/14-time/index.md
source_hash: "2840840e"
translator: agent
reviewed_by: ""
---

I primi tredici capitoli hanno chiesto se un problema sia risolvibile da un programma. Questo capitolo chiede quanti passi il programma compie, e la teoria della calcolabilità si trasforma nella teoria della complessità (@fig:pnp-opening).

::: figure fig:pnp-opening {fig=f5-pnp-opening width=1.0}
Ogni nozione di calcolabilità ha una versione corrispondente con un limite polinomiale: insiemi decidibili e P, insiemi r.e. e NP, l'insieme di arresto $K$ e SAT, riduzioni molti-uno e riduzioni in tempo polinomiale.
:::

La risposta dipende dalla macchina solo entro un polinomio, e la tavola di Church, ridotta a dimensione polinomiale, dimostra il teorema di Cook e Levin. Il pacchetto Go è `examples/F5/time`.

## Obiettivi

Dopo questo capitolo saprai:

- definire il tempo e dimostrare che macchine a più nastri e programmi a registri lo cambiano al massimo di un polinomio;
- dimostrare che l'arresto limitato sta in P con un limite unario e non con uno binario;
- descrivere NP come gli insiemi $\Sigma_1$ con un limite polinomiale;
- scrivere un'esecuzione di $T$ passi come formula CNF e dedurne il teorema di Cook e Levin;
- spiegare perché le dimostrazioni che relativizzano non possono decidere P contro NP.

## Prerequisiti

Macchine di Turing con nastro illimitato da un solo lato e a più nastri (@thm:turm-one-way, @thm:turm-multitape), il problema dell'arresto (@thm:halt-halting), la tavola di Church (@prop:rice-tableau-sentence) e macchine con oracolo (@def:ahier-oracle). Da F2: soddisfacibilità e DPLL (@def:bool-sat, @alg:bool-dpll) e aritmetica di Presburger (@thm:pa-presburger-complete).
