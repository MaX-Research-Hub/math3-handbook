---
title: Altri sviluppi celebri
source: content/T1-elementary-number-theory/07-continued-fractions/06-cfr-famous.md
source_hash: "22ceb436"
translator: agent
reviewed_by: ""
---

Gli sviluppi degli irrazionali quadratici sono periodici. Altri numeri possono avere uno schema chiaro, nessuno schema noto, oppure lo schema di un numero tipico.

## Il numero $e$

Eulero trovò lo sviluppo di $e$ nello stesso articolo del 1737 in cui studiò gli sviluppi periodici [@euler1744]:
$$
e = [2; 1, 2, 1, 1, 4, 1, 1, 6, 1, 1, 8, \dots] ,
$$
con i quozienti parziali $1, 2k, 1$ per $k = 1, 2, 3, \dots$. Il risultato è enunciato senza dimostrazione. Lo sviluppo è infinito, quindi $e$ è irrazionale. Non è periodico, quindi per la @prop:cfr-euler-periodic e il @thm:cfr-lagrange-periodic, $e$ non è nemmeno un irrazionale quadratico. Le sue convergenti $2, 3, \frac83, \frac{11}{4}, \frac{19}{7}, \frac{87}{32}, \dots$ si avvicinano rapidamente a $e = 2.71828\dots$.

## Il numero $\pi$

Non si conosce nessuno schema in $\pi = [3; 7, 15, 1, 292, 1, 1, 1, 2, 1, 3, 1, 14, 2, 1, \dots]$. I test Go calcolano questi termini a partire da un valore di $\pi$ con 50 cifre. Un valore con 50 cifre esatte determina solo qualche decina di quozienti parziali, poiché l'errore di $p_n/q_n$ decresce come $1/q_n^2$.

Il primo tentativo di dimostrare che $\pi$ è irrazionale usò anch'esso le frazioni continue, benché non semplici. In un articolo del 1768 per l'Accademia di Berlino, Lambert sviluppò $\tan x$ come frazione continua. Da ciò dimostrò che $\tan x$ è irrazionale per ogni razionale $x \neq 0$ [@oconnor2004l]. Poiché $\tan(\pi/4) = 1$ è razionale, $\pi/4$ è irrazionale, e così anche $\pi$. Niven diede una breve dimostrazione di una pagina nel 1947 (@exr:cfr-niven).

## Un numero tipico

Come appaiono i quozienti parziali di un numero tipico? La @fig:cfr-gauss-kuzmin li conta per 10 000 numeri estratti a caso, con 20 quozienti parziali per ognuno. Circa il 41 per cento sono 1, circa il 17 per cento sono 2, e i valori grandi sono rari.

::: figure fig:cfr-gauss-kuzmin {fig=t1-cfr-gauss-kuzmin width=0.95}
La quota di quozienti parziali uguali a $k$ tra i primi 20 quozienti parziali di 10 000 numeri casuali (barre), e la legge di Gauss-Kuzmin $\log_2\bigl(1 + \frac{1}{k(k + 2)}\bigr)$ (punti), per $k = 1, \dots, 10$.
:::

Le barre seguono una legge che Gauss trovò nel 1800. La enunciò in una lettera a Laplace nel 1812 [@knuth1997], e Kuzmin la dimostrò nel 1928 [@kuzmin1932].

::: proposition prop:cfr-gauss-kuzmin (La legge di Gauss-Kuzmin)
Per un $x$ casuale estratto con distribuzione uniforme da $(0, 1)$, la probabilità che $a_n = k$ tende a $\log_2\bigl(1 + \frac{1}{k(k + 2)}\bigr)$ al crescere di $n$.
:::

I valori sono $0.415$ per $k = 1$, $0.170$ per $k = 2$ e $0.093$ per $k = 3$. La loro somma è 1, poiché la somma su $k \leq K$ è telescopica e dà $\log_2 \frac{2(K + 1)}{K + 2}$. La legge vale per quasi tutti gli $x$, ma non per gli irrazionali quadratici, i cui quozienti parziali sono limitati, né per $e$. Per $\pi$ nessuno lo sa.

::: check chk:cfr-famous
1. Calcola le convergenti di $e$ fino a $\frac{87}{32}$ dallo sviluppo.
2. Perché lo sviluppo di $e$ mostra che $e$ non è radice di $A x^2 + B x + C$ con $A, B, C$ interi, non tutti nulli?
3. Verifica che i valori di Gauss-Kuzmin per $k = 1, 2, 3$ hanno per somma $\log_2 \frac{8}{5}$.
:::
