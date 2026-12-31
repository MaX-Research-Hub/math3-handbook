---
title: Il postulato di Bertrand
source: content/T1-elementary-number-theory/10-chebyshev-bertrand/05-cheb-bertrand.md
source_hash: "85b20ded"
translator: agent
reviewed_by: ""
---

Nel 1845 Joseph Bertrand aveva bisogno, per una questione sulle permutazioni, di un primo $p$ con $m < p < 2m - 2$ per ogni $m > 3$. Verificò questa proprietà per ogni $m$ fino a tre milioni e la usò come postulato [@bertrand1845]. Chebyshev la dimostrò nel 1852 [@chebyshev1852]. Ramanujan diede una dimostrazione più breve nel 1919 [@ramanujan1919]. La dimostrazione che segue è di Erdős, che la pubblicò nel 1932, ancora studente [@erdos1932].

::: theorem thm:cheb-bertrand (Postulato di Bertrand)
Per ogni intero $n \geq 1$ esiste un primo $p$ con $n < p \leq 2n$.
:::

L'enunciato si chiama ancora **postulato di Bertrand**, anche se è un teorema. La dimostrazione ha due parti: per i valori piccoli di $n$ si usa una catena di primi, per i valori grandi di $n$ il coefficiente binomiale centrale.

::: proof
Valori piccoli di $n$. Nella catena di primi
$$
2, \ 3, \ 5, \ 7, \ 13, \ 23, \ 43, \ 83, \ 163, \ 317, \ 631
$$
ogni termine è minore del doppio del termine precedente. Sia $1 \leq n < 631$ e sia $q$ il primo termine della catena con $q > n$. Se $q = 2$, allora $n = 1$ e $p = 2$ funziona. Altrimenti il termine $q'$ che precede $q$ è al più $n$, e $q < 2q' \leq 2n$. Quindi $p = q$ funziona.

Valori grandi di $n$. Sia $n \geq 512$ e supponi che nessun primo appartenga a $(n, 2n]$. Sia $N = \binom{2n}{n}$. Per la @prop:cheb-central-primes, ogni fattore primo $p$ di $N$ soddisfa $p \leq 2n/3$. Dividili in due gruppi.

- I primi $p \leq \sqrt{2n}$. Sono meno di $\sqrt{2n}$ e ognuno contribuisce $p^{v_p(N)} \leq 2n$.
- I primi $\sqrt{2n} < p \leq 2n/3$. Ognuno contribuisce $p^{v_p(N)} \leq p$ e il loro prodotto è minore di $4^{2n/3}$ per la @prop:cheb-primorial.

Con la @prop:cheb-central-bounds, si ottiene
$$
\frac{4^n}{2n} \leq N < (2n)^{\sqrt{2n}} \cdot 4^{2n/3}, \qquad \text{quindi} \qquad 4^{n/3} < (2n)^{1 + \sqrt{2n}} .
$$
Poni $y = \sqrt{2n}$, quindi $y \geq 32$. Prendendo i logaritmi e dividendo per $y$, l'ultima disuguaglianza diventa $h(y) < 0$, dove
$$
h(y) = \frac{\log 2}{3}\, y - 2 \Big( 1 + \frac{1}{y} \Big) \log y .
$$
Ma $h(32) = 7.39\ldots - 7.14\ldots > 0$ e per $y \geq 32$,
$$
h'(y) = \frac{\log 2}{3} - \frac{2}{y} - \frac{2}{y^2} + \frac{2 \log y}{y^2} > 0.231 - 0.063 - 0.002 > 0 .
$$
Quindi $h(y) > 0$ per ogni $y \geq 32$, una contraddizione.
:::

Le due parti si sovrappongono, poiché la catena copre ogni $n < 631$ e la disuguaglianza ogni $n \geq 512$. Un calcolo più accurato mostra che $4^{n/3} < (2n)^{1 + \sqrt{2n}}$ vale per ogni $n \geq 468$. La @fig:cheb-bertrand-chain mostra la catena.

::: figure fig:cheb-bertrand-chain {fig=t1-cheb-bertrand-chain width=0.95}
La catena di primi da 2 a 631 su scala logaritmica, con le potenze di 2 sotto. Ogni primo è minore del doppio del precedente, quindi ogni intervallo $(n, 2n]$ con $n < 631$ contiene un termine della catena.
:::

## Conseguenze

Il postulato di Bertrand dà una stima degli intervalli tra primi consecutivi. Sia $p_k$ il $k$-esimo primo, quindi $p_1 = 2$, $p_2 = 3$ e $p_3 = 5$.

::: proposition prop:cheb-gaps (Intervalli dopo un primo)
Per ogni $k \geq 1$, $p_{k + 1} < 2 p_k$. Quindi $p_k \leq 2^k$ e $\pi(2^k) \geq k$.
:::

::: proof
Per il @thm:cheb-bertrand con $n = p_k$, c'è un primo in $(p_k, 2p_k]$. Non è $2p_k$, quindi $p_{k + 1} < 2p_k$. Per induzione da $p_1 = 2$ ottieni $p_k \leq 2^k$. Quindi i $k$ primi $p_1, \dots, p_k$ sono tutti al più $2^k$ e $\pi(2^k) \geq k$.
:::

Lo stesso metodo dà risultati più forti. Ramanujan dimostrò che $(n, 2n]$ contiene almeno 2, 3, 4 e 5 primi per $n \geq 6$, $9$, $15$ e $21$ [@ramanujan1919]. Soltanto $n = 1, 2, 3, 5$ hanno un solo primo in $(n, 2n]$. Ognuna delle seguenti domande è ancora aperta.

- Legendre chiese se esiste sempre un primo tra $m^2$ e $(m + 1)^2$.
- Esistono infiniti primi gemelli, cioè coppie $p$, $p + 2$ di numeri tutti e due primi?
- Goldbach chiese se ogni numero pari $n \geq 4$ è somma di due primi.

::: check chk:cheb-bertrand
1. Trova il più piccolo primo in $(n, 2n]$ per $n = 10$, $100$ e $1000$.
2. Estendi la catena oltre 631 con altri tre primi, ognuno minore del doppio del precedente.
3. Perché il @thm:cheb-bertrand garantisce un primo con esattamente $d$ cifre decimali per ogni $d \geq 1$?
:::
