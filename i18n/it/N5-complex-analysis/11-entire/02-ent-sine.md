---
title: Il prodotto del seno
source: content/N5-complex-analysis/11-entire/02-ent-sine.md
source_hash: "9e0f052f"
translator: agent
reviewed_by: ""
---

Il seno ha zeri semplici $0, \pm 1, \pm 2, \dots$ (@prop:cps-trig-zeros). Il prodotto di Eulero accoppia i fattori per $n$ e $-n$, poiché $(1 - z/n)(1 + z/n) = 1 - z^2/n^2$. La dimostrazione confronta le derivate logaritmiche e per questo ha bisogno della cotangente come somma di fratti semplici.

## La cotangente

::: proposition prop:ent-cotangent (Fratti semplici della cotangente)
Per $z \in \mathbb{C} \setminus \mathbb{Z}$,
$$ \pi \cot \pi z = \frac{1}{z} + \sum_{n=1}^{\infty} \frac{2z}{z^2 - n^2} = \lim_{N \to \infty} \sum_{n = -N}^{N} \frac{1}{z - n} , $$ {#eq:ent-cotangent}
e la serie converge localmente uniformemente su $\mathbb{C} \setminus \mathbb{Z}$.
:::

::: proof
Sia $|z| \le r$ e $n \ge 2r$. Allora $|z^2 - n^2| \ge n^2 - r^2 \ge \frac{3}{4} n^2$, quindi il termine di indice $n$ ha modulo al più $\frac{8r}{3n^2}$. Per il criterio di Weierstrass (@prop:cps-m-test) la serie converge uniformemente su ogni sottoinsieme compatto di $\mathbb{C} \setminus \mathbb{Z}$. Chiamiamo $h(z)$ la somma. Poiché $\frac{2z}{z^2 - n^2} = \frac{1}{z - n} + \frac{1}{z + n}$, la seconda forma nell'@eq:ent-cotangent è la stessa somma.

Per il @cor:cif-series possiamo derivare termine a termine:
$$ h'(z) = -\sum_{n \in \mathbb{Z}} \frac{1}{(z - n)^2} . $$
Il Capitolo 6 ha dimostrato che $\sum_{n \in \mathbb{Z}} (n + a)^{-2} = \pi^2/\sin^2 \pi a$ per $a$ reale (@eq:res-shifted-squares). La dimostrazione usa solo il fatto che $a$ non è un intero, quindi la formula vale per ogni $a \in \mathbb{C} \setminus \mathbb{Z}$. Con $a = -z$ si ottiene $h'(z) = -\pi^2/\sin^2 \pi z$, che è la derivata di $\pi \cot \pi z$. Quindi $\pi \cot \pi z - h(z)$ è costante nella regione $\mathbb{C} \setminus \mathbb{Z}$ (@thm:hol-zero-derivative). Entrambe le funzioni sono dispari, quindi la costante $c$ soddisfa $c = -c$, cioè $c = 0$.
:::

::: lean prop:ent-cotangent
:::

La @fig:ent-cotangent mostra le somme parziali. Convergono lentamente: la coda $\sum_{n > N} \frac{2x}{x^2 - n^2}$ è vicina a $-\frac{2x}{N}$.

::: figure fig:ent-cotangent {fig=n5-ent-cotangent width=0.56}
La funzione $\pi \cot \pi x$ (spessa) e le somme parziali $\frac{1}{x} + \sum_{n=1}^{N} \frac{2x}{x^2 - n^2}$ per $N = 1$ e $4$ (sottili), per $0 < x < 2$. Tutte hanno poli in $0$ e $1$. Per $x = 1/2$ la cotangente vale $0$, e le somme parziali per $N = 1$, $4$ e $20$ valgono $0.667$, $0.222$ e $0.049$.
:::

## Il prodotto di Eulero

::: theorem thm:ent-sine-product (Il prodotto del seno)
Per ogni $z \in \mathbb{C}$,
$$ \sin \pi z = \pi z \prod_{n=1}^{\infty} \Big( 1 - \frac{z^2}{n^2} \Big) , $$ {#eq:ent-sine-product}
e i prodotti parziali convergono localmente uniformemente su $\mathbb{C}$.
:::

::: proof
Sia $S(z)$ il secondo membro. Su $|z| \le r$ i termini $g_n = -z^2/n^2$ soddisfano $\sup |g_n| = r^2/n^2$, e $\sum r^2/n^2 < \infty$. Per il @thm:ent-product-holomorphic il prodotto converge localmente uniformemente, $S$ è intera e i suoi zeri sono gli interi, ciascuno semplice. Su $\mathbb{C} \setminus \mathbb{Z}$, l'@eq:ent-log-derivative e l'@eq:ent-cotangent danno
$$ \frac{S'(z)}{S(z)} = \frac{1}{z} + \sum_{n=1}^{\infty} \frac{-2z/n^2}{1 - z^2/n^2} = \frac{1}{z} + \sum_{n=1}^{\infty} \frac{2z}{z^2 - n^2} = \pi \cot \pi z . $$
Sia $q = S/\sin \pi z$ su $\mathbb{C} \setminus \mathbb{Z}$. Allora
$$ q' = q \Big( \frac{S'}{S} - \frac{\pi \cos \pi z}{\sin \pi z} \Big) = 0 , $$
quindi $q$ è una costante $c$ su questa regione. Per $z \to 0$, sia $S(z)/(\pi z)$ sia $\sin(\pi z)/(\pi z)$ tendono a $1$, quindi $c = 1$. Così $S = \sin \pi z$ fuori dagli interi, e negli interi entrambi i membri valgono $0$.
:::

::: lean thm:ent-sine-product
:::

## Wallis ed Eulero

Poniamo $z = \frac{1}{2}$ nell'@eq:ent-sine-product. Poiché $1 - \frac{1}{4n^2} = \frac{(2n - 1)(2n + 1)}{(2n)^2}$,
$$ 1 = \frac{\pi}{2} \prod_{n=1}^{\infty} \frac{(2n - 1)(2n + 1)}{2n \cdot 2n} , \qquad \frac{\pi}{2} = \frac{2}{1} \cdot \frac{2}{3} \cdot \frac{4}{3} \cdot \frac{4}{5} \cdot \frac{6}{5} \cdot \frac{6}{7} \cdots . $$
Questo è il prodotto di Wallis, che N1 trovò dagli integrali di $\sin^n x$ (@thm:wallis-product).

Eulero ricavò anche la somma di $1/n^2$. Il prodotto parziale $P_N(z) = \pi z \prod_{n \le N} (1 - z^2/n^2)$ è un polinomio, e il suo coefficiente di $z^3$ è $-\pi \sum_{n \le N} 1/n^2$. I coefficienti di $P_N$ sono integrali sulla circonferenza $|z| = 1$ (@eq:cif-coefficients), dove $P_N \to \sin \pi z$ uniformemente. Quindi i coefficienti convergono ai coefficienti di Taylor di $\sin \pi z = \pi z - \frac{\pi^3 z^3}{6} + \cdots$. Così
$$ \sum_{n=1}^{\infty} \frac{1}{n^2} = \frac{\pi^2}{6} , $$
il valore che la @prop:res-basel trovò con i residui. Il coefficiente di $z^5$ dà $\sum 1/n^4 = \pi^4/90$ nello stesso modo.

## Calcolo del prodotto

Il prodotto converge, ma lentamente. Per $x$ reale non intero, i fattori dopo $N$ danno
$$ \frac{\sin \pi x}{P_N(x)} = \prod_{n > N} \Big( 1 - \frac{x^2}{n^2} \Big) \approx 1 - x^2 \sum_{n > N} \frac{1}{n^2} \approx 1 - \frac{x^2}{N} . $$
Quindi l'errore relativo di $P_N$ è vicino a $x^2/N$.

::: algorithm alg:ent-sine-product (Prodotti parziali del seno)
Input: un punto $z$ e un numero $N$ di fattori.

1. poni $p = \pi z$.
2. per $n = 1, \dots, N$ moltiplica $p$ per $1 - z^2/n^2$.
3. restituisci $p$ e l'errore $|p - \sin \pi z|$.
:::

La funzione Go seguente esegue i passi 1 e 2.

```go file=examples/N5/products/products.go region=sine
p := complex(math.Pi, 0) * z
for k := 1; k <= n; k++ {
    kk := complex(float64(k)*float64(k), 0)
    p *= 1 - z*z/kk
}
return p
```

Per $z = \frac{1}{2}$ gli errori per $N = 1$, $10$, $100$ e $1000$ sono $0.178$, $0.0241$, $0.00249$ e $0.000250$. A ogni fattore $10$ in $N$ si guadagna una cifra decimale. Per $z = 2.5$ e $z = 0.5 + i$, $N$ volte l'errore relativo è $6.27$ e $1.249$ per $N = 1000$, vicino a $|z|^2 = 6.25$ e $1.25$. Il prodotto è uno strumento per le dimostrazioni, non per calcolare il seno.

::: check chk:ent-sine
1. Poni $z = i$ nell'@eq:ent-sine-product. Quanto vale $\prod_{n \ge 1} (1 + \frac{1}{n^2})$?
2. Scrivi $\sin z$ come prodotto. Quale fattore del prodotto si annulla per $z = 3\pi$?
3. Quanti fattori richiede l'@alg:ent-sine-product per l'errore relativo $10^{-3}$ in $z = 3.5$?
:::
