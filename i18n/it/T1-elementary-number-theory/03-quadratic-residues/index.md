---
title: Residui quadratici e il simbolo di Legendre
source: content/T1-elementary-number-theory/03-quadratic-residues/index.md
source_hash: "b33b7cdc"
translator: agent
reviewed_by: ""
---

Eleva al quadrato i numeri $1, 2, \dots, 12$ modulo 13. I risultati sono $1, 4, 9, 3, 12, 10, 10, 12, 3, 9, 4, 1$. Appaiono solo sei classi, 1, 3, 4, 9, 10 e 12, e ognuna appare due volte, poiché $x$ e $13 - x$ hanno lo stesso quadrato. La @fig:qres-opening rappresenta l'applicazione di elevamento al quadrato come frecce. Le sei classi raggiunte sono i residui quadratici modulo 13, e le sei mancanti sono i non residui.

::: figure fig:qres-opening {fig=t1-qres-opening width=0.5}
I quadrati modulo 13. Una freccia va da ogni $x$ sulla circonferenza esterna a $x^2 \bmod 13$ sulla circonferenza interna. I sei residui 1, 3, 4, 9, 10 e 12 (arancione) ricevono ognuno due frecce, mentre le altre sei classi non ne ricevono nessuna.
:::

Quali classi sono quadrati modulo un primo $p$? Una tabella dei quadrati risponde a questa domanda per un singolo $p$, e richiede $p$ moltiplicazioni. Questo capitolo dà risposte migliori. Il criterio di Eulero stabilisce se $a$ è un quadrato con una sola potenza, $a^{(p-1)/2}$, e il simbolo di Legendre esprime la risposta come $\pm 1$. Troviamo poi i primi per cui $-1$ e $2$ sono quadrati, con il lemma di Gauss. Con questi fatti dimostriamo che esistono infiniti primi in alcune progressioni.

Sapere che esiste una radice quadrata non equivale a trovarla. Per $p \equiv 3 \pmod 4$ una sola potenza la dà, mentre per gli altri primi ci pensa l'algoritmo di Tonelli-Shanks. Risolviamo poi le congruenze quadratiche modulo un generico $n$ e concludiamo con somme di simboli di Legendre. Servono a contare i punti di una circonferenza modulo $p$ e a limitare il più piccolo non residuo. Il Capitolo 4 continua con la legge di reciprocità quadratica, che mette in relazione le domande «$p$ è un quadrato modulo $q$?» e «$q$ è un quadrato modulo $p$?».

## Obiettivi

Dopo questo capitolo potrai:

- elencare i residui quadratici modulo un primo e usare le regole per i loro prodotti;
- calcolare un simbolo di Legendre con il criterio di Eulero e con il lemma di Gauss;
- stabilire per quali primi $-1$, $2$ e $-2$ sono quadrati e usarlo per trovare infiniti primi in una progressione;
- calcolare una radice quadrata modulo un primo con l'algoritmo di Tonelli-Shanks;
- contare le soluzioni di una congruenza quadratica modulo un generico $n$;
- valutare somme semplici di simboli di Legendre e limitare il più piccolo non residuo.

## Prerequisiti

Dal Capitolo 1 servono gli [[unit-mod-n|elementi invertibili modulo n]], il [[lagrange-root-bound|teorema di Lagrange sulle radici]] di una congruenza polinomiale, il [[wilson-theorem|teorema di Wilson]], il [[hensel-lifting|sollevamento di Hensel]], il conteggio delle radici della @prop:zn-root-count e l'[[modular-exponentiation|elevamento al quadrato ripetuto]]. Dal Capitolo 2 servono gli [[multiplicative-order|ordini]], le [[primitive-root|radici primitive]] e gli elementi invertibili modulo $2^k$ (@prop:ord-two-power). Da F1, Capitolo 9, servono il [[fermat-little-theorem|piccolo teorema di Fermat]] e il [[chinese-remainder-theorem|teorema cinese dei resti]].
