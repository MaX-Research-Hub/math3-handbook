---
title: Contare i numeri primi
source: content/T1-elementary-number-theory/10-chebyshev-bertrand/01-cheb-counting.md
source_hash: "bd4ef6bf"
translator: agent
reviewed_by: ""
---

::: definition def:cheb-prime-counting (La funzione di conteggio dei primi)
Per $x$ reale, la **funzione di conteggio dei primi** $\pi(x)$ è il numero di numeri primi $p \leq x$.
:::

Quindi $\pi(10) = 4$ e $\pi(100) = 25$. Qui $\pi$ non è il numero $3.14159\ldots$; il contesto permette sempre di distinguere i due. Un crivello calcola $\pi(x)$ per $x$ fino a circa $10^{10}$ su un portatile. Valori maggiori richiedono metodi più ingegnosi, che contano i primi senza elencarli.

| $x$ | 10 | $10^2$ | $10^3$ | $10^4$ | $10^6$ | $10^9$ | $10^{12}$ |
| --- | --- | --- | --- | --- | --- | --- | --- |
| $\pi(x)$ | 4 | 25 | 168 | 1229 | 78498 | 50847534 | 37607912018 |
| $x/\pi(x)$ | 2.5 | 4.0 | 6.0 | 8.1 | 12.7 | 19.7 | 26.6 |

L'ultima riga cresce di circa $6.9$ ogni volta che $x$ si moltiplica per 1000, e di $6.9/3 \approx 2.3$ per ogni fattore 10. Poiché $\log 10 = 2.30\ldots$, questo significa che $x/\pi(x)$ è vicino a $\log x$, e quindi $\pi(x)$ è vicino a $x/\log x$.

## Le congetture di Gauss e Legendre

Gauss contò i numeri primi in blocchi di 1000 numeri, a partire da tavole che arrivavano a tre milioni. In una lettera del 1849 ricordò che intorno al 1792, a quindici anni, aveva trovato che la loro densità vicino a $x$ era circa $1/\log x$. La @fig:cheb-gauss-table ripete il suo conteggio fino a $100000$.

::: figure fig:cheb-gauss-table {fig=t1-cheb-gauss-table width=0.85}
Il numero di primi in ogni blocco di 1000 numeri fino a 100000 (punti), e la densità $1000/\log x$ (curva). Il primo blocco ha 168 primi, il centesimo 87.
:::

Legendre pubblicò la congettura $\pi(x) \approx x/(A \log x + B)$ nel 1798, e nel 1808 diede $A = 1$ e $B = -1.08366$ [@legendre1798; @legendre1808]. Nessuno dei due riuscì a dimostrare che $\pi(x) \log x / x$ resta limitato. Ci riuscì Chebyshev nel 1852, con il metodo elementare di questo capitolo [@chebyshev1852].

## Le funzioni di Chebyshev

Se dai a ogni primo il peso $\log p$, le somme diventano più facili da trattare.

::: definition def:cheb-theta-psi (Funzioni di Chebyshev)
Per $x > 0$ reale le **funzioni di Chebyshev** sono
$$
\theta(x) = \sum_{p \leq x} \log p, \qquad \psi(x) = \sum_{n \leq x} \Lambda(n) = \sum_{p^k \leq x} \log p ,
$$
dove $p$ varia tra i numeri primi e $\Lambda$ è la funzione di von Mangoldt del Capitolo 5.
:::

Quindi $\theta(x)$ è il logaritmo del prodotto dei primi fino a $x$, e $\psi(x)$ è il logaritmo del minimo comune multiplo di $1, 2, \dots, \lfloor x \rfloor$ (@exr:cheb-lcm). Per esempio $\theta(10) = \log 210$ e $\psi(10) = \log 2520$. Le potenze di primi $p^k$ con $k \geq 2$ aggiungono poco: poiché $p^k \leq x$ impone $p \leq \sqrt x$,
$$
\psi(x) = \theta(x) + \theta(x^{1/2}) + \theta(x^{1/3}) + \cdots ,
$$
una somma finita, dato che $\theta(y) = 0$ per $y < 2$. Le funzioni $\pi$ e $\theta$ danno stime l'una dell'altra. Ogni primo $p \leq x$ soddisfa $\log p \leq \log x$, quindi $\theta(x) \leq \pi(x) \log x$. Una disuguaglianza nel verso opposto è nella @sec:cheb-bounds.

## Intervalli tra primi

In media i primi vicino a $x$ distano $\log x$ l'uno dall'altro. Alcuni intervalli sono molto più lunghi. Per la @prop:pc-prime-gaps di F1, i numeri $n! + 2, \dots, n! + n$ sono tutti composti, quindi esistono intervalli di ogni lunghezza. Quella costruzione trova però sequenze molto lontane. La prima sequenza di 13 composti inizia a 114, non vicino a $14!$, e il primo intervallo di lunghezza almeno 100 segue il primo 370261. Nel verso opposto, la @sec:cheb-bertrand mostra che l'intervallo dopo un primo $p$ è sempre minore di $p$.

::: check chk:cheb-counting
1. Calcola $\pi(50)$, $\theta(12)$ e $\psi(12)$.
2. Usa la @prop:pc-prime-gaps per trovare cinque numeri composti consecutivi, e poi trova la prima sequenza di cinque.
3. Perché vale $\psi(x) - \theta(x) \leq \sqrt x \log x$ per $x \geq 1$?
:::
