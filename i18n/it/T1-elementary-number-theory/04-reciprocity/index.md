---
title: Reciprocità quadratica
source: content/T1-elementary-number-theory/04-reciprocity/index.md
source_hash: "59be47c3"
translator: agent
reviewed_by: ""
---

Prendi i primi dispari $p = 7$ e $q = 11$ e disegna i punti a coordinate intere $(x, y)$ con $1 \leq x \leq 3$ e $1 \leq y \leq 5$, come nella @fig:rcp-opening. La diagonale da $(0, 0)$ a $(7/2, 11/2)$ non passa per nessun punto a coordinate intere. Lascia 8 punti sotto e 7 sopra, 15 in tutto. Questa figura risponde a due domande insieme: 7 è un quadrato modulo 11? E 11 è un quadrato modulo 7?

::: figure fig:rcp-opening {fig=t1-rcp-opening width=0.55}
I 15 punti a coordinate intere del rettangolo $1 \leq x \leq 3$, $1 \leq y \leq 5$ per $p = 7$ e $q = 11$. La diagonale di pendenza $11/7$ lascia 8 punti sotto (blu) e 7 sopra (arancione). Il totale $3 \cdot 5 = 15$ è dispari, quindi $\left(\frac{7}{11}\right)$ e $\left(\frac{11}{7}\right)$ sono diversi.
:::

La risposta è la legge di reciprocità quadratica. Per due primi dispari $p$ e $q$, i simboli $\left(\frac{p}{q}\right)$ e $\left(\frac{q}{p}\right)$ sono uguali, a meno che tutti e due i primi non siano $\equiv 3 \pmod 4$, nel qual caso sono opposti. Eulero trovò la legge da tabelle, Legendre la enunciò nella forma che usiamo noi, e Gauss la dimostrò per primo, nel 1796. La chiamò teorema fondamentale e ne diede otto dimostrazioni.

Questo capitolo enuncia la legge e mostra come calcolare simboli di Legendre, senza radici quadrate né potenze grandi. Poi diamo due dimostrazioni. La prima conta punti a coordinate intere, come nella figura qui sopra, usando il lemma di Eisenstein. La seconda usa somme di Gauss, cioè somme dei $\pm 1$ del simbolo di Legendre pesati con potenze di una radice dell'unità, e lavora con polinomi modulo $q$. Il simbolo di Jacobi estende il simbolo di Legendre a moduli dispari e lo calcola come l'algoritmo di Euclide. Concludiamo con i primi che dividono $n^2 + 1$ e altri polinomi, e con il test di Pépin per i numeri di Fermat.

## Obiettivi

Dopo questo capitolo potrai:

- enunciare la legge di reciprocità quadratica e le due leggi supplementari, e usarli per calcolare simboli di Legendre;
- trovare i primi $p$ per cui un dato $a$ è un quadrato modulo $p$, come classi di $p$ modulo $4|a|$;
- dimostrare la legge contando punti a coordinate intere con il lemma di Eisenstein;
- calcolare una somma di Gauss quadratica, dimostrare che $g^2 = \left(\frac{-1}{p}\right) p$ e dimostrare la legge con le somme di Gauss;
- calcolare un simbolo di Jacobi senza fattorizzare, e sapere perché può valere 1 per un non quadrato;
- descrivere i primi che dividono i valori di $n^2 + 1$, $n^2 - 2$ e $n^2 + n + 1$.

## Prerequisiti

Dal Capitolo 3 servono i [[quadratic-residue|residui quadratici]], il [[legendre-symbol|simbolo di Legendre]], il [[euler-criterion|criterio di Eulero]], il [[gauss-lemma-residues|lemma di Gauss]], i valori di $\left(\frac{-1}{p}\right)$ e $\left(\frac{2}{p}\right)$ (il @thm:qres-supplements) e la somma della @prop:qres-quadratic-sum. Dal Capitolo 1 servono gli [[unit-mod-n|elementi invertibili]] e le [[polynomial-congruence|congruenze polinomiali]]. Da F1 servono le [[congruence|congruenze]], l'[[euclidean-algorithm|algoritmo di Euclide]], il [[fermat-little-theorem|piccolo teorema di Fermat]] e i [[binomial-coefficient|coefficienti binomiali]]. La @sec:rcp-gauss-sums usa le radici dell'unità complesse $e^{2\pi i k/p}$ che conosci dalla scuola.
