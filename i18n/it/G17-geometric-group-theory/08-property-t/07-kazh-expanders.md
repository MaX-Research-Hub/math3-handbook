---
title: Espansori
source: content/G17-geometric-group-theory/08-property-t/07-kazh-expanders.md
source_hash: "678f2d22"
translator: agent
reviewed_by: ""
---

In una buona rete ogni insieme di al più metà dei nodi ha molti cavi verso gli altri nodi, benché ogni nodo abbia solo pochi cavi. Nel 1973 Margulis trovò le prime reti esplicite di questo tipo, e la proprietà (T) fu il suo strumento [@margulis1973; @hoory2006].

::: definition def:kazh-expander (Famiglia di espansori)
Una **famiglia di espansori** è una successione di grafi finiti connessi $\Gamma_1, \Gamma_2, \dots$ con le seguenti proprietà. Tutti i vertici di tutti i grafi hanno lo stesso numero $d$ di lati, il numero dei vertici tende all'infinito, ed esiste un $c > 0$ tale che $\lambda_1(\Gamma_i) \geq c$ per ogni $i$. Qui $\lambda_1$ è il più piccolo autovalore positivo di $1 - A$, e $A$ è la media sui $d$ vicini.
:::

Sono ammessi lacci e lati multipli, e contano tutti. Il numero $\lambda_1$ è il *gap* del grafo. Il ciclo con $n$ vertici ha gap $1 - \cos\frac{2\pi}{n}$, che tende a $0$, quindi i cicli non formano una famiglia di espansori. Per un insieme $F$ di vertici sia $\partial F$ l'insieme dei lati tra $F$ e il suo complementare.

::: proposition prop:kazh-boundary (Un gap dà bordi grandi)
Sia $\Gamma$ un grafo finito connesso con $d$ lati in ogni vertice, e sia $F$ un insieme di al più metà dei suoi vertici. Allora $|\partial F| \geq \frac{d}{2}\lambda_1|F|$.
:::

::: proof
Sia $V$ l'insieme dei vertici e $f = 1_F - \frac{|F|}{|V|}$. Questa funzione ha somma $0$, quindi $\langle (1 - A)f, f \rangle \geq \lambda_1\|f\|^2$. Come nell'@eq:kazh-link-energy il primo membro è $\frac1d \sum |f(x) - f(y)|^2$ sui lati, che vale $\frac1d|\partial F|$. Inoltre $\|f\|^2 = |F|\big( 1 - \frac{|F|}{|V|} \big) \geq \frac12|F|$.
:::

Ora sia $G$ un gruppo con l'insieme finito $S$ di generatori, e sia $N$ un sottogruppo normale di indice finito. Sia $\Gamma(G/N)$ il grafo con insieme dei vertici $G/N$ in cui ogni $s \in S$ dà un lato da $x$ a $xs$ per ogni $x$. Quindi ogni vertice ha $2|S|$ lati, anche se alcuni generatori diventano uguali in $G/N$.

::: theorem thm:kazh-margulis (Margulis)
Sia $(S, \varepsilon)$ una coppia di Kazhdan di $G$. Per ogni sottogruppo normale $N \neq G$ di indice finito
$$ \lambda_1(\Gamma(G/N)) \geq \frac{\varepsilon^2}{2|S|} . $$ {#eq:kazh-margulis}
Quindi se $G$ ha sottogruppi normali $N_1, N_2, \dots$ di indice finito e l'indice tende all'infinito, allora i grafi $\Gamma(G/N_i)$ formano una famiglia di espansori.
:::

::: proof
L'insieme $S$ genera $G$ per il @thm:kazh-generated, quindi il grafo è connesso. Fai agire $G$ sulle funzioni $f \colon G/N \to \mathbb{C}$ di somma $0$ con $(\rho(g)f)(x) = f(xg)$. Una funzione invariante è costante, quindi è $0$. Quindi per ogni $f$ esiste un $s_0 \in S$ tale che $\|\rho(s_0)f - f\| \geq \varepsilon\|f\|$. L'operatore $A$ è la media dei $2|S|$ operatori $\rho(s)$ e $\rho(s^{-1})$ con $s \in S$. Come nell'@eq:grow-energy,
$$ \langle (1 - A)f, f \rangle = \frac{1}{4|S|} \sum_{s \in S} \big( \|\rho(s)f - f\|^2 + \|\rho(s^{-1})f - f\|^2 \big) \geq \frac{2\varepsilon^2}{4|S|}\|f\|^2 , $$
poiché $s_0$ e $s_0^{-1}$ spostano $f$ della stessa lunghezza.
:::

::: example ex:kazh-sl3-gaps (I gruppi SL(3, Z/p))
La riduzione modulo un primo $p$ manda $SL(3, \mathbb{Z})$ su $SL(3, \mathbb{Z}/p)$, poiché anche le matrici elementari generano questo gruppo. Il suo ordine è $p^3(p^3 - 1)(p^2 - 1)$. Con le sei matrici elementari ogni vertice ha $12$ lati. Per $p = 2$ ogni $e_{ij}$ è inversa di se stessa e i suoi lati sono doppi. I gap vengono da un programma, e accanto ci sono i gap dei cicli con lo stesso numero di vertici (@fig:kazh-gaps).

| $p$ | vertici | gap per $SL(3, \mathbb{Z}/p)$ | gap del ciclo |
|---|---|---|---|
| $2$ | $168$ | 0.264 | $7.0 \cdot 10^{-4}$ |
| $3$ | $5616$ | 0.226 | $6.3 \cdot 10^{-7}$ |
| $5$ | $372000$ | 0.147 | $1.4 \cdot 10^{-10}$ |
| $7$ | $5630688$ | 0.123 | $6.2 \cdot 10^{-13}$ |

La stima dell'@eq:kazh-margulis con $\varepsilon = \frac{1}{480}$ dà solo $3.6 \cdot 10^{-7}$, ma vale per ogni $p$. La dimostrazione al calcolatore di [@kalubanowak2018] dà $0.0450$ per tutti i quozienti finiti di $SL(3, \mathbb{Z})$.
:::

::: figure fig:kazh-gaps {fig=g17-kazh-gaps width=0.85}
Il gap in funzione del numero dei vertici, tutti e due in scala logaritmica. I gap dei cicli decrescono con pendenza $-2$. I gap dei gruppi $SL(3, \mathbb{Z}/p)$ per $p = 2, 3, 5, 7$ restano sopra la linea tratteggiata a $0.0450$.
:::

::: algorithm alg:kazh-gap (Il gap di un grafo di Cayley)
In ingresso: un gruppo finito con un elenco di generatori che contiene gli inversi, e una tolleranza $\tau$. In uscita: un'approssimazione di $\lambda_1$ dall'alto.

1. Trova tutti gli elementi a partire da $1$, moltiplicando per i generatori, e memorizza l'elenco dei vicini di ogni elemento.
2. Inizia con una funzione $f$ a valori casuali. Sottrai la sua media e dividila per la sua norma.
3. Calcola $Af$ e l'energia $E = \langle f, (1 - A)f \rangle$. Se $E$ è diminuita di meno di $\tau$ nell'ultimo passo, restituisci $E$.
4. Sostituisci $f$ con $\frac12(f + Af)$, normalizzala come nel passo 2, e torna al passo 3.
:::

Tutti gli autovalori di $\frac12(1 + A)$ stanno in $[0, 1]$. Sulle funzioni di somma $0$ il più grande è $1 - \frac12\lambda_1$, e i suoi autovettori prevalgono. Vale sempre $E \geq \lambda_1$, quindi il risultato non è mai troppo piccolo, a parte gli arrotondamenti.

```go file=examples/G17/property_t/gap.go region=gap
// Gap restituisce il più piccolo autovalore positivo di 1 - A per un grafo
// regolare connesso con una lista simmetrica di vicini. Itera (1 + A)/2 sulle
// funzioni di somma 0.
func Gap(next [][]int32, tolerance float64) float64 {
    n := len(next)
    f, h := make([]float64, n), make([]float64, n)
    x := uint64(1)
    for i := range f { // un inizio senza simmetria
        x = x*6364136223846793005 + 1442695040888963407
        f[i] = float64(x>>40) / (1 << 24)
    }
    for old := math.Inf(1); ; {
        normalize(f)
        energy := 0.0
        for i, row := range next {
            mean := 0.0
            for _, j := range row {
                mean += f[j]
            }
            mean /= float64(len(row))
            energy += f[i] * (f[i] - mean)
            h[i] = (f[i] + mean) / 2
        }
        if old-energy < tolerance {
            return energy
        }
        old = energy
        f, h = h, f
    }
}
```

::: check chk:kazh-expanders
1. Per quali $n$ il gap del ciclo con $n$ vertici è minore di $\frac{1}{100}$?
2. Un grafo con $4$ lati in ogni vertice ha $1000$ vertici e gap $0.1$. Quanti lati escono almeno da un insieme di $500$ vertici?
3. $\mathbb{Z}$ ha i quozienti finiti $\mathbb{Z}/n$. In che punto la dimostrazione del @thm:kazh-margulis non vale per questi quozienti?
:::
