---
title: Quando l'ordine conta
source: content/N6-measure/07-fubini-tonelli/05-fub-counterexamples.md
source_hash: "69f4c369"
translator: agent
reviewed_by: ""
---

Ogni condizione dei due teoremi è necessaria. Questa sezione dà tre esempi in cui i due integrali iterati differiscono. Nei primi due, $f$ assume entrambi i segni e non è integrabile. Nel terzo, $f \ge 0$ ma una delle misure non è σ-finita.

## Una serie doppia

Sia $a_{mn} = 1$ quando $m = n$, $a_{mn} = -1$ quando $m = n + 1$, e $a_{mn} = 0$ negli altri casi, per $m, n \ge 1$, come nella @fig:fub-double-series.

::: figure fig:fub-double-series {fig=n6-fub-double-series width=0.55}
L'angolo $m, n \le 5$ della matrice $a_{mn}$: $1$ sulla diagonale, $-1$ subito sotto la diagonale, $0$ altrove. Le somme di riga a destra sono $1, 0, 0, 0, 0$. Le somme di colonna in basso sono tutte $0$; la colonna $5$ contiene inoltre il $-1$ nella riga $6$.
:::

::: proposition prop:fub-double-series
Per questa matrice,
$$ \sum_{m=1}^{\infty} \sum_{n=1}^{\infty} a_{mn} = 1, \qquad \sum_{n=1}^{\infty} \sum_{m=1}^{\infty} a_{mn} = 0 . $$
:::

::: proof
La riga $1$ contiene solo $a_{11} = 1$. La riga $m \ge 2$ contiene $a_{m, m-1} = -1$ e $a_{mm} = 1$, con somma $0$. Quindi la somma delle somme di riga è $1$. La colonna $n$ contiene $a_{nn} = 1$ e $a_{n+1, n} = -1$, con somma $0$.
:::

Si tratta di un integrale rispetto alla misura di conteggio su $\mathbb{N} \times \mathbb{N}$, che è σ-finita. Il teorema di Tonelli non si applica, poiché i termini assumono entrambi i segni. Il teorema di Fubini non si applica, poiché $\sum_{m, n} |a_{mn}| = \infty$.

::: algorithm alg:fub-double-series (Sommare una matrice doppia per righe e per colonne)
1. data una matrice $a$, un numero $M$ di righe e colonne e un troncamento $K$
2. per $i = 1, \dots, M$
3. | poni $r_i = \sum_{j \le K} a_{ij}$, la somma della riga $i$, e $c_i = \sum_{j \le K} a_{ji}$, la somma della colonna $i$
4. restituisci $\sum_{i \le M} r_i$ e $\sum_{i \le M} c_i$
:::

Il pacchetto Go calcola con frazioni esatte:

```go file=examples/N6/fubini/fubini.go region=series
byRows, byCols = new(big.Rat), new(big.Rat)
for i := 1; i <= M; i++ {
    row, col := new(big.Rat), new(big.Rat)
    for j := 1; j <= K; j++ {
        row.Add(row, a(i, j)) // row i, column j
        col.Add(col, a(j, i)) // row j, column i
    }
    byRows.Add(byRows, row)
    byCols.Add(byCols, col)
}
return byRows, byCols
```

Con $K = M + 1$ ogni riga e ogni colonna è completa, e i risultati sono $1$ e $0$ per ogni $M$. Con $K = M$ le due somme riguardano lo stesso quadrato e valgono entrambe $1$: una somma finita si può eseguire in qualsiasi ordine. La differenza nasce dalla massa che sfugge all'infinito lungo la diagonale, come nel Capitolo 6.

## Una funzione sul quadrato unitario

::: proposition prop:fub-bad-function
Sia $f(x, y) = \dfrac{x^2 - y^2}{(x^2 + y^2)^2}$ su $(0, 1]^2$. Allora
$$ \int_0^1 \Big( \int_0^1 f(x, y) \, dy \Big) dx = \frac{\pi}{4}, \qquad \int_0^1 \Big( \int_0^1 f(x, y) \, dx \Big) dy = -\frac{\pi}{4} , $$
e $\int |f| \, dm_2 = \infty$.
:::

::: proof
Per $x > 0$ fissato, $\frac{\partial}{\partial y} \frac{y}{x^2 + y^2} = f(x, y)$, quindi $\int_0^1 f(x, y) \, dy = \frac{1}{1 + x^2}$, e il suo integrale rispetto a $x$ è $\arctan 1 = \frac{\pi}{4}$. Poiché $f(y, x) = -f(x, y)$, l'altro ordine dà $-\frac{\pi}{4}$. Sull'insieme dove $0 < y < \frac{x}{2}$ si ha $x^2 - y^2 \ge \frac34 x^2$ e $x^2 + y^2 \le \frac54 x^2$, quindi $f \ge \frac{12}{25 x^2}$. Il teorema di Tonelli dà allora
$$ \int |f| \ge \int_0^1 \frac{x}{2} \cdot \frac{12}{25 x^2} \, dx = \frac{6}{25} \int_0^1 \frac{dx}{x} = \infty . $$
:::

La @fig:fub-bad-function mostra perché. Vicino all'origine $|f|$ è grande: per $y$ vicino a $0$, $f(x, y)$ è circa $\frac{1}{x^2}$, e per $x$ vicino a $0$ è circa $-\frac{1}{y^2}$. È positiva sotto la diagonale e negativa sopra. I due ordini cancellano queste parti in modi diversi.

::: figure fig:fub-bad-function {fig=n6-fub-bad-function width=0.95}
A sinistra: le curve di livello $f = c$ per $c = \pm 1, \pm 2, \pm 4, \pm 8$ sul quadrato unitario, con $f > 0$ sotto la diagonale e $f < 0$ sopra. A destra: gli integrali interni $\int_0^1 f(x, y) \, dy = \frac{1}{1 + x^2}$ e $\int_0^1 f(x, y) \, dx = -\frac{1}{1 + y^2}$, con le aree $\frac{\pi}{4}$ e $-\frac{\pi}{4}$.
:::

## Una misura non σ-finita

Sia $X = Y = [0, 1]$ con gli insiemi di Borel. Metti la misura di conteggio $\mu$ su $X$ e la misura di Lebesgue $m$ su $Y$. La diagonale $D = \{(x, x)\}$ è chiusa, quindi appartiene alla σ-algebra prodotto per la @prop:fub-borel-plane. Ogni sezione è un punto, come nella @fig:fub-diagonal. Quindi $m(D_x) = 0$ e $\mu(D^y) = 1$, e
$$ \int_X m(D_x) \, d\mu(x) = 0, \qquad \int_Y \mu(D^y) \, dm(y) = 1 . $$
La conclusione del teorema di Tonelli non vale per $f = \mathbf{1}_D \ge 0$. La condizione che manca è la σ-finitezza: $[0, 1]$ non è un'unione numerabile di insiemi finiti.

::: figure fig:fub-diagonal {fig=n6-fub-diagonal width=0.8}
La diagonale del quadrato unitario. A sinistra: la retta verticale per $x$ la incontra in un punto dell'asse $y$, che ha misura di Lebesgue $0$. A destra: la retta orizzontale per $y$ la incontra in un punto dell'asse $x$, che ha misura di conteggio $1$.
:::

Un quarto esempio è più profondo. Sierpiński costruì, nell'ipotesi del continuo, un insieme $E \subseteq [0, 1]^2$ le cui sezioni verticali sono tutte numerabili e le cui sezioni orizzontali hanno tutte complementari numerabili [@sierpinski1920]. Con la misura di Lebesgue su entrambi i fattori, i due integrali iterati di $\mathbf{1}_E$ valgono $0$ e $1$. Qui entrambe le misure sono finite e ogni sezione è misurabile. Quindi $E$ non è misurabile secondo Lebesgue nel piano, per il @thm:fub-complete.

::: check chk:fub-counterexamples
1. Cambia la matrice in $b_{mn} = 1$ quando $m = n$, $b_{mn} = -1$ quando $n = m + 1$. Trova le due somme iterate.
2. Nella @prop:fub-bad-function, verifica che $\frac{\partial}{\partial y} \frac{y}{x^2 + y^2} = f(x, y)$.
3. Per la diagonale, quale tra $\int_X m(D_x) \, d\mu$ e $\int_Y \mu(D^y) \, dm$ chiameresti l'area di $D$?
:::
