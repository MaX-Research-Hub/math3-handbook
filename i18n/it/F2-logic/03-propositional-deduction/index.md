---
title: Deduzione naturale per la logica proposizionale
source: content/F2-logic/03-propositional-deduction/index.md
source_hash: "b580b6cc"
translator: agent
reviewed_by: ""
---

I Capitoli 1 e 2 decidono se una formula è una tautologia per via computazionale: una tavola di verità, oppure una ricerca come l'algoritmo DPLL. Questo capitolo dà il secondo metodo, una dimostrazione. In F1 una dimostrazione era un testo in italiano, e ogni passo usava una regola logica che il lettore accettava. Qui fissiamo una volta per tutte un breve elenco di regole, e una dimostrazione diventa un albero finito di formule costruito con queste regole, una derivazione. La @fig:pnd-opening mostra una derivazione accanto alla stessa dimostrazione scritta come paragrafo nello stile di F1. Ogni frase del paragrafo corrisponde a un passo dell'albero.

::: figure fig:pnd-opening {fig=f2-pnd-opening width=0.95}
Una derivazione di $(p \to q) \to (\neg q \to \neg p)$ (a sinistra) e la stessa dimostrazione come paragrafo (a destra). L'albero si legge dall'alto verso il basso. Due passi di ${\to}\mathrm{E}$ danno $q$ e poi $\bot$, e tre passi di ${\to}\mathrm{I}$ scaricano le ipotesi con le etichette 1, 2 e 3. Un'ipotesi scaricata è scritta tra parentesi quadre. Ogni frase a destra indica la regola del proprio passo.
:::

Le regole sono quelle della deduzione naturale, che G. Gentzen introdusse per seguire il modo in cui i matematici ragionano [@gentzen1935]. Ogni connettivo ha una regola che lo introduce e una regola che lo usa, e un'ipotesi può essere fatta per una parte della dimostrazione e poi rimossa. Una derivazione è un oggetto finito, e un programma può verificarla in tempo lineare. Il Capitolo 4 dimostra che le formule derivabili sono esattamente le tautologie, quindi i due metodi coincidono. F4 usa le stesse regole in Lean, dove ogni regola è un termine.

## Obiettivi

Dopo questo capitolo saprai:

- enunciare le regole di introduzione ed eliminazione per $\wedge$, $\to$, $\vee$ e $\bot$, e la regola classica RAA;
- costruire una derivazione di una data formula a partire da ipotesi date, e trovare le sue ipotesi aperte;
- trovare l'errore in un albero che non è una derivazione;
- dimostrare proprietà su tutte le derivazioni per induzione, come l'indebolimento e il taglio;
- riconoscere quali derivazioni usano RAA, e derivare con essa il terzo escluso, la doppia negazione e la legge di Peirce;
- derivare formule in un sistema di Hilbert, e dimostrare il teorema di deduzione e l'equivalenza dei due sistemi;
- verificare una derivazione con un programma, e scrivere la stessa derivazione in Lean.

## Prerequisiti

Ti serve il Capitolo 1 di questo libro: le formule (@def:plf-formula), l'induzione sulle formule (@thm:plf-induction-formulas), gli alberi di formazione (@def:plf-formation-tree), le assegnazioni di verità (@def:plf-truth-assignment) e la conseguenza semantica (@def:plf-consequence). Da F1 ti servono le regole logiche del Capitolo 1, in particolare il [[modus-ponens|modus ponens]], e i metodi di dimostrazione del Capitolo 3: la [[proof-by-cases|dimostrazione per casi]] e la [[proof-by-contradiction|dimostrazione per assurdo]]. L'idea di una dimostrazione (@def:proof) è il punto di partenza della @sec:pnd-why. Il Capitolo 2 di questo libro non è necessario.
