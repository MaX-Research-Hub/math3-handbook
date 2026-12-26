---
title: Funzioni ellittiche
source: content/N5-complex-analysis/13-elliptic/index.md
source_hash: "005a3dfd"
translator: agent
reviewed_by: ""
---

Le funzioni $\sin z$ ed $e^{z}$ si ripetono lungo una direzione: $e^{z + 2\pi i} = e^z$. Una funzione intera non costante non può ripetersi lungo due direzioni indipendenti, poiché sarebbe limitata su un parallelogramma e quindi su tutto $\mathbb{C}$. Una funzione meromorfa invece può. La @fig:ell-opening mostra la griglia dei punti $m \omega_1 + n \omega_2$ lungo i quali una funzione di questo tipo si ripete, e una cella della griglia che contiene tutti i suoi valori.

::: figure fig:ell-opening {fig=n5-ell-opening width=0.6}
Un reticolo $\Lambda = \mathbb{Z} \omega_1 + \mathbb{Z} \omega_2$ con un parallelogramma fondamentale $P$ (evidenziato) e alcune sue traslazioni per punti del reticolo. Una funzione ellittica assume lo stesso valore in $z$ e in ogni punto $z + \omega$, $\omega \in \Lambda$.
:::

Queste funzioni sono dette ellittiche, perché apparirono per la prima volta come funzioni inverse degli integrali per la lunghezza di un'ellisse. L'oscillazione di un pendolo, la lunghezza di un'ellisse e la legge di gruppo su una cubica vengono tutti da un'unica funzione, la funzione di Weierstrass $\wp$.

## Obiettivi

Dopo questo capitolo potrai:

- enunciare e usare i teoremi di Liouville sulle funzioni ellittiche: una funzione senza poli è costante, i residui hanno somma $0$, e zeri e poli hanno lo stesso numero;
- definire $\wp$ tramite la sua somma sul reticolo, determinarne la serie di Laurent e dedurne l'equazione differenziale;
- spiegare perché $z \mapsto (\wp(z), \wp'(z))$ manda il toro su una cubica, e sommare punti sulla curva;
- calcolare gli integrali ellittici completi e il periodo di un pendolo mediante la media aritmetico-geometrica;
- descrivere i reticoli a meno di scala tramite il gruppo modulare e l'invariante $j$.

## Prerequisiti

Il capitolo usa il teorema di Liouville (@thm:cif-liouville), le serie di Laurent e i poli (@thm:laur-laurent, @def:laur-pole, @def:laur-meromorphic), il teorema dei residui (@thm:res-residue-theorem) e il principio dell'argomento (@thm:argp-argument-principle). Le trasformazioni di Möbius del semipiano superiore vengono dal Capitolo 9 (@def:conf-mobius).
