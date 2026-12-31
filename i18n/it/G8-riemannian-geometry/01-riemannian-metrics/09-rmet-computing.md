---
title: Calcolo delle distanze
source: content/G8-riemannian-geometry/01-riemannian-metrics/09-rmet-computing.md
source_hash: "6fed3155"
translator: agent
reviewed_by: ""
---

Per gli spazi modello la distanza ha una formula. Per una metrica generale su un insieme aperto del piano dobbiamo calcolare la distanza. Un programma riceve la metrica come funzione che restituisce $g_{11}$, $g_{12}$, $g_{22}$ in un punto.

La lunghezza di un segmento da $p$ a $q$ è $\int_0^1 |q - p|_{p + t(q - p)} \, dt$, dove $|v|_x$ è la lunghezza di $v$ nella metrica in $x$. La regola del punto medio la calcola, e per una spezzata si sommano i segmenti. Nel semipiano il segmento da $(-1, 1)$ a $(1, 1)$ ha lunghezza $2$, e la spezzata per $(0, \sqrt2)$ ha lunghezza $1.8113$. La distanza è $1.76275$ (@ex:rmet-half-plane-distance).

## Cammini minimi in una griglia

Prendiamo un numero finito di punti e uniamo alcune coppie con spigoli. Il peso di uno spigolo è la lunghezza del suo segmento. L'algoritmo di Dijkstra trova un cammino di peso minimo tra due punti, fra tutti i cammini nel grafo.

::: algorithm alg:rmet-length-grid (Distanza con un grafo di griglia)
1. In ingresso: una metrica $g$ su un rettangolo, una griglia di passo $h$ su di esso, un numero $m$, due punti della griglia $p, q$
2. unisci due punti della griglia se la loro differenza è $h(a, b)$ con interi coprimi $|a|, |b| \le m$
3. assegna a ogni spigolo la lunghezza del suo segmento, con la regola del punto medio
4. poni $D(p) = 0$ e $D(x) = \infty$ per gli altri punti della griglia
5. prendi il punto $x$ con il minor valore di $D(x)$ che non è stato ancora preso
6. se $x = q$, restituisci $D(q)$
7. per ogni vicino $y$ di $x$, sostituisci $D(y)$ con il minore tra $D(y)$ e $D(x) + \text{peso}(x, y)$, e torna al passo 5
:::

Un passo con un fattore comune, come $(2, 4)$, non serve, poiché consiste in due passi $(1, 2)$. Per $m = 5$ ci sono $80$ passi. Il metodo `Distance` in `examples/G8/metrics` tiene i punti in una coda, ordinati per $D$.

La @fig:rmet-grid confronta $m = 1$ e $m = 5$ su una griglia grossolana. Sul quadrato $[-1.25, 1.25] \times [0.5, 3]$ con $N$ passi per lato otteniamo:

| $N$ | risultato per $m = 5$ | eccesso | eccesso in percentuale |
| --- | --- | --- | --- |
| $50$ | $1.763802$ | $0.001055$ | $0.060$ |
| $100$ | $1.763767$ | $0.001019$ | $0.058$ |
| $200$ | $1.763746$ | $0.000999$ | $0.057$ |

I pesi calcolati col punto medio sono qui un po' troppo piccoli. L'eccesso non tende a $0$. Per $N = 200$ e $m = 1, 2, 3, 5$ è $2.61$, $0.69$, $0.23$ e $0.06$ percento. Quindi è il numero delle direzioni a decidere, non il passo della griglia.

::: figure fig:rmet-grid {fig=g8-rmet-grid width=1.0}
Cammini minimi sulla griglia da $(-1, 1)$ a $(1, 1)$ nel semipiano, per il passo $\frac18$, con l'arco della geodetica. (a) Con gli $8$ passi di $m = 1$ la lunghezza è $1.8090$. (b) Con gli $80$ passi di $m = 5$ è $1.7672$. La distanza è $1.7627$.
:::

::: pitfall
Una griglia più fine non dà la distanza nel limite. Nel piano piatto con $m = 5$ il miglior cammino da $(0, 0)$ a $(10, 1)$ ha lunghezza $5 + \sqrt{26} = 10.0990$ su ogni griglia, mentre la distanza è $\sqrt{101} = 10.0499$. Per avere la convergenza prendi $m \to \infty$ e $h \to 0$ con $mh \to 0$.
:::

Due passi vicini formino l'angolo $\alpha$. Un vettore tra i due è una somma di loro multipli non negativi, la cui lunghezza totale è al più $\frac{1}{\cos(\alpha/2)}$ volte. L'angolo massimo è $45$ gradi per $m = 1$ e $11.31$ gradi per $m = 5$, con i fattori $1.0824$ e $1.0049$. Entro un errore che tende a $0$ con $mh$, questo limite vale per ogni metrica conforme a quella piatta.

::: check chk:rmet-computing
1. Quanti passi $(a, b)$ ci sono per $m = 2$?
2. Perché il risultato dell'@alg:rmet-length-grid con pesi esatti non è mai minore della distanza?
:::
