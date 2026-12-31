---
title: Quanto dista un elemento del gruppo da 1?
source: content/G17-geometric-group-theory/01-cayley-graphs/01-wmet-opening.md
source_hash: "a3e495bb"
translator: agent
reviewed_by: ""
---

Negli interi con i passi $\pm 1$, il numero $n$ dista $|n|$ passi da $0$. Con i passi $\pm 2$ e $\pm 3$ si va più in fretta, ma di quanto?

::: example ex:wmet-two-three (Passi di grandezza 2 e 3)
Sia $\ell(n)$ il numero minimo di passi $\pm 2$, $\pm 3$ da $0$ a $n$. Allora $\ell(0) = 0$, $\ell(1) = 2$, $\ell(-n) = \ell(n)$ e $\ell(n) = \lceil n/3 \rceil$ per $n \ge 2$. Una somma di $k$ passi è al più $3k$, quindi $\ell(n) \ge k$ per $k = \lceil n/3 \rceil$. Per l'altro verso, $n$ è $3k$, $3k - 1$ oppure $3k - 2$. Prendi $k$ passi $3$ e sostituiscine zero, uno o due con passi $2$. Questo richiede $k \ge 2$ nell'ultimo caso, il che vale poiché $n \ge 2$. Per $n = 1$ un passo non basta, e $1 = 3 - 2$.
:::

Quindi per ogni $n$ le due distanze da $0$ soddisfano $\frac13 |n| \le \ell(n) \le 2 |n|$. I generatori cambiano la distanza solo entro un fattore costante. La @prop:wmet-change-generators lo dimostra per ogni gruppo.

## Due modi di crescere

Quanti elementi del gruppo puoi raggiungere in $n$ passi? Per $\mathbb{Z}$ con il passo $1$ ce ne sono $2n + 1$, e con i passi $2$ e $3$ ce ne sono $6n + 1$ per $n \ge 2$. Con due generatori la risposta dipende dal gruppo (@fig:wmet-balls).

::: figure fig:wmet-balls {fig=g17-wmet-balls width=0.95}
Le palle di raggio $3$ attorno a $1$ in due grafi di Cayley, con lati da $g$ a $gs$. (a) $\mathbb{Z}^2$ con i generatori $(1, 0)$, a destra, e $(0, 1)$, in alto: $25$ elementi. (b) Il gruppo libero $F_2$ con i generatori $a$, a destra, e $b$, in alto: $53$ elementi. Il punto grande è $1$, e il colore del punto indica la distanza da $1$.
:::

::: example ex:wmet-first-balls (Le palle del piano e del gruppo libero)
In $\mathbb{Z}^2$ con i generatori $(1, 0)$ e $(0, 1)$, il punto $(p, q)$ dista $|p| + |q|$ passi da $0$. Per $k \ge 1$ ci sono $4k$ punti con $|p| + |q| = k$ (@exr:wmet-plane-sphere). Quindi a distanza al più $n$ passi da $0$ ci sono $1 + 4(1 + 2 + \dots + n) = 2n^2 + 2n + 1$ punti.

In $F_2$ gli elementi a distanza $k$ da $1$ sono le parole ridotte di lunghezza $k$. Ce ne sono $4 \cdot 3^{k-1}$ per $k \ge 1$, poiché la prima lettera ha $4$ scelte e ogni lettera successiva ne ha $3$. Quindi a distanza al più $n$ passi da $1$ ci sono $1 + 4(1 + 3 + \dots + 3^{n-1}) = 2 \cdot 3^n - 1$ elementi.
:::

Per $n = 10$ i due numeri sono $221$ e $118\,097$. Per la @prop:wmet-change-generators nessun altro insieme finito di generatori di $\mathbb{Z}^2$ trasforma il polinomio in una funzione esponenziale. Il Capitolo 3 studia la crescita delle palle, e il Capitolo 2 si chiede quali altri fatti restano quando si guarda da lontano.

::: check chk:wmet-opening
1. Trova un cammino minimo da $0$ a $10$ con passi $\pm 2$ e $\pm 3$.
2. Quanti elementi di $F_2$ distano esattamente $4$ passi da $1$?
3. Con i passi $\pm 1$ e $\pm 5$, quanti passi servono da $0$ a $13$?
:::
