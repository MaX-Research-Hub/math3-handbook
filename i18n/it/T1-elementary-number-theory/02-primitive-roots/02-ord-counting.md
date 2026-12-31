---
title: Conteggio per ordini
source: content/T1-elementary-number-theory/02-primitive-roots/02-ord-counting.md
source_hash: "ce2253b2"
translator: agent
reviewed_by: ""
---

Modulo un primo $p$, quanti elementi invertibili hanno ogni ordine? La risposta deriva da un'identità di conteggio di Gauss e dal teorema di Lagrange sulle radici di un polinomio.

::: theorem thm:ord-sum-phi (La somma di phi sui divisori)
Per ogni $n \geq 1$,
$$
\sum_{d \mid n} \varphi(d) = n,
$$
dove la somma è estesa ai divisori positivi $d$ di $n$.
:::

::: proof
Riduci ai minimi termini, nella forma $\frac{j}{d}$, ognuna delle $n$ frazioni $\frac{1}{n}, \frac{2}{n}, \dots, \frac{n}{n}$. Il denominatore $d$ divide $n$, e $1 \leq j \leq d$ con $\gcd(j, d) = 1$. Viceversa, ognuna di queste coppie $(d, j)$ proviene da esattamente una frazione, cioè da $\frac{k}{n}$ con $k = jn/d$. Quindi contare le $n$ frazioni è lo stesso che contare, per ogni divisore $d$ di $n$, i $\varphi(d)$ numeri $j$ coprimi con $d$.
:::

La @fig:ord-sum-phi mostra la dimostrazione per $n = 12$: $1 + 1 + 2 + 2 + 2 + 4 = 12$.

::: figure fig:ord-sum-phi {fig=t1-ord-sum-phi width=0.95}
Le dodici frazioni $\frac{k}{12}$ ridotte ai minimi termini, ordinate per denominatore $d$. La colonna di $d$ contiene le $\varphi(d)$ frazioni $\frac{j}{d}$ con $\gcd(j, d) = 1$, e le sei colonne contengono $1 + 1 + 2 + 2 + 2 + 4 = 12$ frazioni.
:::

Ora contiamo gli elementi invertibili di un dato ordine modulo un primo.

::: proposition prop:ord-count-of-order-d (Elementi invertibili di ogni ordine modulo p)
Sia $p$ un primo e $d$ un divisore di $p - 1$. Allora esattamente $\varphi(d)$ elementi invertibili modulo $p$ hanno ordine $d$.
:::

::: proof
Sia $N(d)$ il numero degli elementi invertibili di ordine $d$. Ogni elemento invertibile ha un ordine che divide $p - 1$, per la @prop:ord-divides, quindi
$$
\sum_{d \mid p - 1} N(d) = p - 1.
$$
Mostriamo che $N(d) \leq \varphi(d)$ per ogni $d$. Se $N(d) = 0$ non c'è niente da dimostrare. Altrimenti sia $a$ un elemento di ordine $d$. I $d$ elementi invertibili $1, a, \dots, a^{d-1}$ sono distinti e ognuno è radice di $x^d - 1$, poiché $(a^i)^d = (a^d)^i \equiv 1$. Per il @thm:zn-lagrange, $x^d - 1$ ha al più $d$ radici modulo $p$, quindi queste sono tutte le sue radici. Un elemento invertibile di ordine $d$ è una radice, quindi è una potenza $a^k$ con $0 \leq k < d$. Per la @prop:ord-order-of-power, $a^k$ ha ordine $d$ esattamente quando $\gcd(k, d) = 1$. Quindi in questo caso $N(d) = \varphi(d)$.

Ora $N(d) \leq \varphi(d)$ per ogni $d$, e per il @thm:ord-sum-phi le somme di $N(d)$ e di $\varphi(d)$ sui divisori di $p - 1$ sono tutte e due uguali a $p - 1$. Quindi $N(d) = \varphi(d)$ per ogni $d$.
:::

Modulo 13 i divisori di 12 sono 1, 2, 3, 4, 6 e 12. La riga del 13 nella @fig:ord-orders-table ha un elemento invertibile di ordine 1 e uno di ordine 2 (l'elemento invertibile 12). Ha due di ordine 3 (3 e 9), due di ordine 4 (5 e 8), due di ordine 6 (4 e 10) e quattro di ordine 12 (2, 6, 7 e 11). Questi conteggi sono $\varphi(1), \varphi(2), \varphi(3), \varphi(4), \varphi(6)$ e $\varphi(12)$.

::: pitfall pit:ord-composite-count (Il conteggio richiede un primo)
La dimostrazione usa il teorema di Lagrange, che vale solo modulo un primo. Modulo 8 non vale: $x^2 \equiv 1$ ha le quattro radici 1, 3, 5, 7. Quindi tre elementi invertibili hanno ordine 2, non $\varphi(2) = 1$, e nessun elemento invertibile ha ordine $4 = \varphi(8)$. Modulo un $n$ composto, il conteggio degli elementi invertibili di ordine $d$ dipende dalla fattorizzazione di $n$, e la @sec:ord-which-n lo determina.
:::

::: check chk:ord-counting
1. Verifica il @thm:ord-sum-phi per $n = 20$.
2. Quanti elementi invertibili modulo 31 hanno ordine 5? Ordine 6? Ordine 7?
3. Elenca gli elementi invertibili di ordine 2 modulo 15 e confronta il loro numero con $\varphi(2)$.
:::
