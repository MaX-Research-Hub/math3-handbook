---
title: Scelte golose
source: content/D11-olympiad-combinatorics/11-construction-proofs/03-cons-greedy.md
source_hash: "e409bc0c"
translator: agent
reviewed_by: ""
---

Una costruzione golosa fa la scelta migliore a ogni passo e non torna mai indietro. Il lavoro sta nella dimostrazione. Dobbiamo dimostrare che la regola golosa non si blocca mai e che il suo risultato è sufficientemente buono. A volte la regola fallisce, e allora un piccolo esempio mostra dove.

## Frazioni egizie

Gli scribi dell'antico Egitto scrivevano le frazioni come somme di frazioni unitarie $1/n$ con denominatori distinti, ad esempio $3/4 = 1/2 + 1/4$. Ogni frazione tra 0 e 1 si può scrivere in questo modo? Tra le regole del suo Liber Abaci del 1202, Leonardo di Pisa diede una regola golosa [@sigler2002]: prendi la più grande frazione unitaria che non supera il resto, e ripeti.

::: proposition prop:cons-egyptian (Il metodo goloso per le frazioni egizie)
Siano $p$ e $q$ interi positivi con $p < q$. Il metodo goloso scrive $p/q$ come somma di frazioni unitarie con denominatori distinti, e ne usa al massimo $p$.
:::

::: proof
Sia $r = p/q$ il resto, ridotto ai minimi termini, con $0 < r < 1$. La più grande frazione unitaria $1/n$ con $1/n \le r$ ha $n = \lceil q/p \rceil$. Quindi $n - 1 < q/p \le n$, da cui

$$
(n - 1) p < q \le np \qquad \text{e} \qquad \frac{1}{n} \le \frac{p}{q} < \frac{1}{n - 1}.
$$ {#eq:cons-ceiling}

Qui $n \ge 2$, poiché $p < q$. Il resto dopo il passo è

$$
\frac{p}{q} - \frac{1}{n} = \frac{np - q}{qn}.
$$

Il suo numeratore soddisfa $0 \le np - q < p$ per l'@eq:cons-ceiling, e ridurre la frazione può solo abbassare il numeratore. Quindi il numeratore del resto diminuisce a ogni passo. Non può diminuire all'infinito, quindi dopo al massimo $p$ passi il resto è 0 e il metodo si ferma.

I denominatori sono distinti. Per l'@eq:cons-ceiling il resto è minore di

$$
\frac{1}{n - 1} - \frac{1}{n} = \frac{1}{n(n - 1)} \le \frac{1}{n}.
$$

Quindi la frazione unitaria successiva è minore di $1/n$, e il suo denominatore è più grande di $n$. I denominatori crescono a ogni passo.
:::

Il numeratore è un monovariante, come nel Capitolo 3: un numero naturale che diminuisce a ogni passo. J. J. Sylvester diede questa dimostrazione nel 1880 [@sylvester1880]. Il primo riquadro della @fig:cons-greedy mostra il metodo su $7/15$. Il primo passo prende $1/3$ e lascia $2/15$. Il secondo prende $1/8$, poiché $\lceil 15/2 \rceil = 8$, e lascia $1/120$. Quindi $7/15 = 1/3 + 1/8 + 1/120$.

::: figure fig:cons-greedy {fig=d11-cons-greedy}
Primo riquadro: il metodo goloso scrive $7/15$ come $1/3 + 1/8 + 1/120$. La barra in alto ha lunghezza 1, con $7/15$ ombreggiato, e sotto di essa le tre frazioni unitarie riempiono la stessa lunghezza; l'ultima è una striscia sottile. Secondo riquadro: monete di valori 1, 3 e 4 e l'importo 6. Il metodo goloso prende la moneta più grande che ci sta e usa tre monete, $4 + 1 + 1$, ma due monete, $3 + 3$, bastano.
:::

La dimostrazione dà una stima di $p$ termini, e il metodo non sempre usa pochi termini o denominatori piccoli. Per $5/121$ il metodo goloso dà

$$
\frac{5}{121} = \frac{1}{25} + \frac{1}{757} + \frac{1}{763309} + \frac{1}{873960180913} + \frac{1}{1527612795642093418846225},
$$

mentre $5/121 = 1/33 + 1/121 + 1/363$ usa tre termini e denominatori piccoli.

Il programma in examples/D11/debruijn esegue il metodo con frazioni esatte di qualsiasi dimensione. Il resto `r` è una frazione $a/b$ ridotta ai minimi termini, e $\lceil b/a \rceil$ viene calcolato come $\lfloor (b + a - 1)/a \rfloor$.

```go file=examples/D11/debruijn/debruijn.go region=greedy
for r.Sign() > 0 {
    a, b := r.Num(), r.Denom()
    n := new(big.Int).Add(b, new(big.Int).Sub(a, big.NewInt(1)))
    n.Quo(n, a) // n = ceil(b/a)
    dens = append(dens, n)
    r.Sub(r, new(big.Rat).SetFrac(big.NewInt(1), n))
}
```

## Quando il metodo goloso fallisce

Paga un importo con monete, usando il minor numero possibile di monete. La regola golosa prende la moneta più grande che ci sta, più volte. Con monete di 1, 3 e 4, l'importo 6 mostra il fallimento: il metodo goloso paga $4 + 1 + 1$ con tre monete, ma $3 + 3$ ne usa due. Il secondo riquadro della @fig:cons-greedy mostra entrambi i pagamenti. Con le monete 1, 2, 5 e 10 il metodo goloso è sempre il migliore, e l'@exr:cons-coins-best lo dimostra con un ragionamento di scambio.

Una regola golosa può non essere ottimale eppure essere abbastanza buona. La [[greedy-coloring|colorazione golosa]] di D1 (@alg:greedy-coloring) colora i vertici uno alla volta, ciascuno con il colore più piccolo che nessun vicino ha già. Può usare più colori del necessario, ma non ne usa mai più di $\Delta + 1$, dove $\Delta$ è il grado massimo. Ecco un secondo esempio di questo tipo.

::: example ex:cons-independent (Un insieme grande senza archi)
Un insieme di vertici di un grafo è **indipendente** quando nessun arco unisce due suoi vertici. Prendi un grafo con $n$ vertici, tutti di grado al massimo $\Delta$. Allora il grafo ha un insieme indipendente con almeno $n/(\Delta + 1)$ vertici.

La regola golosa: scegli un vertice qualsiasi, mettilo nell'insieme, e cancellalo insieme ai suoi vicini. Ripeti finché restano vertici. I vertici scelti sono indipendenti, poiché i vicini di ogni vertice scelto sono stati cancellati prima della scelta successiva. Ogni passo cancella al massimo $\Delta + 1$ vertici, quindi ci sono almeno $n/(\Delta + 1)$ passi, e l'insieme ha almeno $n/(\Delta + 1)$ vertici.
:::

La stima non si può migliorare: un grafo formato da $n/(\Delta + 1)$ copie del grafo completo $K_{\Delta + 1}$ non ha un insieme indipendente più grande, poiché ogni copia contiene al massimo un suo vertice. L'@exr:cons-caro-wei rende la regola golosa più selettiva e ottiene una stima migliore quando i gradi sono diversi.

::: check chk:cons-greedy
1. Esegui il metodo goloso su $3/7$.
2. Perché l'@eq:cons-ceiling dà $n \ge 2$?
3. Trova l'importo più piccolo per cui il metodo goloso fallisce con le monete 1, 3 e 4.
4. Nell'@ex:cons-independent, applica la regola al ciclo $C_6$. Quali dimensioni può avere l'insieme, a seconda delle scelte, e che cosa promette la stima?
:::
