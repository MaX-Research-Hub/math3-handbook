---
title: "La gerarchia aritmetica"
source: content/F5-computability/10-arithmetical-hierarchy/index.md
source_hash: "51eb07e0"
translator: agent
reviewed_by: ""
---

Il Capitolo 9 ha mostrato che gli insiemi r.e. sono definiti da un blocco di $\exists$ davanti a una formula limitata. L'insieme $\mathrm{Tot}$ dei programmi totali richiede $\forall \exists$. Questo capitolo conta le alternanze e classifica gli insiemi in livelli $\Sigma_n$ e $\Pi_n$. Una seconda scala conta i salti di cui una macchina con oracolo ha bisogno, e il teorema di Post mostra che le due scale coincidono.

::: figure fig:ahier-opening {fig=f5-ahier-opening width=1.0}
La gerarchia aritmetica. Il livello $n$ contiene $\Sigma_n$ a sinistra e $\Pi_n$ a destra, e $\Delta_n$, gli insiemi che stanno in entrambi, sta sotto di essi. Una linea sale da ogni classe alle classi che la contengono. $K$ sta in $\Sigma_1$, $\mathrm{Tot}$ in $\Pi_2$, $\mathrm{Fin}$ in $\Sigma_2$ e $\mathrm{Cof}$ in $\Sigma_3$.
:::

Il lemma del limite descrive gli insiemi $\Delta_2$ tramite congetture, e la verità in $\mathfrak{N}$ si trova sopra ogni livello. Il pacchetto Go è `examples/F5/hier`.

## Obiettivi

Dopo questo capitolo saprai:

- definire le relazioni $\Sigma_n$, $\Pi_n$ e $\Delta_n$ e dimostrare le loro proprietà di chiusura;
- collocare $\mathrm{Tot}$, $\mathrm{Fin}$ e $\mathrm{Cof}$ nella gerarchia e dimostrare che $\mathrm{Tot}$ e $\mathrm{Fin}$ sono completi;
- definire macchine con oracolo, Turing-riducibilità e salto;
- dimostrare il teorema di Post e dedurne che la gerarchia è propria;
- dimostrare il lemma del limite;
- dimostrare che la verità non è aritmetica.

## Prerequisiti

Da F2 servono: formule limitate (@def:pa-delta-zero), forma prenessa (@thm:fol-prenex), insiemi definibili (@def:dfn-definable) e teorema di Tarski (@thm:inc-tarski). Dai Capitoli da 1 a 6: la funzione coppia (@alg:rgm-pair), predicato $T$ di Kleene (@def:murec-t-predicate) e teorema s-m-n (@thm:halt-smn). Dai Capitoli da 7 a 9: riduzioni (@def:rice-many-one), insiemi r.e. (@thm:cenum-equivalent-forms) e insiemi $\Sigma_1$ (@thm:ginc-ce-sigma-one).
