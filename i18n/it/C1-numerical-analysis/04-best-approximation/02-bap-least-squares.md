---
title: Minimi quadrati e polinomi ortogonali
source: content/C1-numerical-analysis/04-best-approximation/02-bap-least-squares.md
source_hash: "1f98e44c"
translator: agent
reviewed_by: ""
---

Approssima $f$ su $[0, 1]$ in norma 2 con $p(x) = c_0 + c_1 x + \dots + c_{n - 1} x^{n - 1}$. Per la @prop:bap-unique-2-norm l'errore deve essere ortogonale a ogni $x^{i}$, il che porta alle [[normal-equations|equazioni normali]] di A1 (@def:normal-equations):
$$ \sum_{j = 0}^{n - 1} \Bigl( \int_0^1 x^{i + j} \, dx \Bigr) c_j = \int_0^1 x^{i} f(x) \, dx \qquad (i = 0, \dots, n - 1) . $$ {#eq:bap-normal}
La matrice ha un nome famoso.

::: definition def:bap-hilbert (Matrice di Hilbert)
La **matrice di Hilbert** di ordine $n$ è la matrice $H_n$, $n \times n$, con elementi $(H_n)_{ij} = 1/(i + j + 1)$, $i, j = 0, \dots, n - 1$. È la matrice di Gram $\int_0^1 x^{i} x^{j} \, dx$ dei monomi su $[0, 1]$.
:::

::: lean def:bap-hilbert
:::

$H_n$ è simmetrica e definita positiva, poiché $c^{\mathsf T} H_n c = \int_0^1 p(x)^2 \, dx > 0$ per $c \ne 0$. Ma il suo numero di condizionamento cresce rapidamente, come mostra la @fig:bap-hilbert. Per $n = 12$ supera $10^{16}$, quindi le equazioni normali di grado 11 in doppia precisione possono perdere tutte le cifre. Il motivo è che $x^{10}$ e $x^{11}$ sono quasi paralleli in norma 2: l'angolo tra loro è di circa $0.045$ radianti, meno di 3 gradi.

::: figure fig:bap-hilbert {fig=c1-bap-hilbert width=0.75}
Il numero di condizionamento $\kappa_2(H_n)$ della matrice di Hilbert in funzione di $n$, in scala logaritmica. È $19.3$ per $n = 2$, $1.6 \cdot 10^{13}$ per $n = 10$ e supera $1/u \approx 10^{16}$ (linea tratteggiata) per $n = 12$. Ogni nuova riga lo moltiplica per un fattore tra 25 e 34.
:::

Il rimedio è scegliere una base migliore. Se la base è ortogonale, la matrice delle equazioni normali è diagonale e ogni coefficiente è un singolo prodotto interno.

## Polinomi ortogonali

Sia $w$ una funzione peso su $(a, b)$: continua, positiva su $(a, b)$, con $\int_a^b \lvert x \rvert^{k} w(x) \, dx$ finita per ogni $k$. Definisce il [[inner-product|prodotto interno]]
$$ \langle f, g \rangle = \int_a^b f(x) g(x) w(x) \, dx . $$ {#eq:bap-weighted}

::: definition def:bap-orthogonal-polynomials (Polinomi ortogonali)
Una successione $p_0, p_1, p_2, \dots$ di polinomi con $\deg p_k = k$ e $\langle p_j, p_k \rangle = 0$ per $j \ne k$ è una successione di **polinomi ortogonali** rispetto al peso $w$. È monica se ogni $p_k$ ha coefficiente direttivo 1.
:::

::: lean def:bap-orthogonal-polynomials
:::

Il [[gram-schmidt|processo di Gram-Schmidt]] (@thm:gram-schmidt) applicato a $1, x, x^2, \dots$ produce una successione di questo tipo. È unica a meno di un fattore in ogni $p_k$: i polinomi di grado al più $k$ ortogonali a $\mathcal{P}_{k - 1}$ formano uno spazio di dimensione 1. Poiché $p_0, \dots, p_n$ è una base ortogonale di $\mathcal{P}_n$, la migliore approssimazione di grado $n$ in norma 2 pesata è
$$ p^*(x) = \sum_{k = 0}^{n} \frac{\langle f, p_k \rangle}{\langle p_k, p_k \rangle} \, p_k(x) . $$ {#eq:bap-ls-orth}
Non si risolve alcuna matrice, e aumentare il grado aggiunge un termine senza modificare gli altri.

Il processo di Gram-Schmidt richiede $O(n^2)$ prodotti interni e può perdere l'ortogonalità in virgola mobile. Esiste una via molto più breve.

::: theorem thm:bap-three-term (Ricorrenza a tre termini) {lean="none: Mathlib has no orthogonal polynomials for a general weight"}
I polinomi ortogonali monici rispetto a un peso $w$ soddisfano $p_0 = 1$, $p_1 = x - \alpha_0$ e la **ricorrenza a tre termini**
$$ p_{k + 1}(x) = (x - \alpha_k) \, p_k(x) - \beta_k \, p_{k - 1}(x) \qquad (k \ge 1) , $$ {#eq:bap-three-term}
con
$$ \alpha_k = \frac{\langle x p_k, p_k \rangle}{\langle p_k, p_k \rangle} , \qquad \beta_k = \frac{\langle p_k, p_k \rangle}{\langle p_{k - 1}, p_{k - 1} \rangle} > 0 . $$
:::

::: proof
Il polinomio $x p_k - p_{k + 1}$ ha grado al più $k$, quindi è una combinazione $\sum_{j \le k} c_j p_j$ con $c_j = \langle x p_k - p_{k + 1}, p_j \rangle/\langle p_j, p_j \rangle = \langle p_k, x p_j \rangle/\langle p_j, p_j \rangle$. Qui abbiamo usato $\langle p_{k + 1}, p_j \rangle = 0$ e $\langle x p_k, p_j \rangle = \langle p_k, x p_j \rangle$, che vale perché $x$ è reale. Per $j \le k - 2$ il polinomio $x p_j$ ha grado minore di $k$, quindi è ortogonale a $p_k$ e $c_j = 0$. Per $j = k$ ottieni $c_k = \alpha_k$. Per $j = k - 1$, $x p_{k - 1} = p_k + q$ con $\deg q < k$, quindi $c_{k - 1} = \langle p_k, p_k \rangle/\langle p_{k - 1}, p_{k - 1} \rangle = \beta_k$. Il caso $k = 0$ è analogo senza $p_{-1}$.
:::

Quindi ogni nuovo polinomio richiede due prodotti interni, e valutare $p_0(x), \dots, p_n(x)$ in un punto costa $O(n)$ operazioni. Un caso contrario mostra che la ricorrenza dipende dalla simmetria $\langle x f, g \rangle = \langle f, x g \rangle$. Per il prodotto interno $\langle f, g \rangle + f'(0) g'(0)$ la moltiplicazione per $x$ non è simmetrica, e i polinomi ortogonali richiedono tutti i termini precedenti.

## Polinomi di Legendre

Per $w = 1$ su $[-1, 1]$ i polinomi ortogonali normalizzati con $P_k(1) = 1$ sono i **polinomi di Legendre**. Soddisfano $P_0 = 1$, $P_1 = x$ e
$$ (k + 1) P_{k + 1}(x) = (2k + 1) \, x P_k(x) - k P_{k - 1}(x) , $$ {#eq:bap-legendre}
un esercizio ricava questa formula dal @thm:bap-three-term. Quindi $P_2 = \frac{1}{2}(3x^2 - 1)$ e $P_3 = \frac{1}{2}(5x^3 - 3x)$, e $\langle P_k, P_k \rangle = 2/(2k + 1)$. La @fig:bap-legendre mostra i primi sei.

::: figure fig:bap-legendre {fig=c1-bap-legendre width=0.75}
I polinomi di Legendre $P_0, \dots, P_5$ su $[-1, 1]$, con $P_5$ in colore. Tutti valgono $1$ in $x = 1$, e $P_k$ ha $k$ zeri nell'intervallo.
:::

La funzione Go li calcola con la ricorrenza:

```go file=examples/C1/approx/approx.go region=legendre
p := make([]float64, n+1)
p[0] = 1
if n > 0 {
    p[1] = x
}
for k := 1; k < n; k++ {
    p[k+1] = (float64(2*k+1)*x*p[k] - float64(k)*p[k-1]) / float64(k+1)
}
return p
```

Per $e^{x}$ su $[-1, 1]$, l'@eq:bap-ls-orth con $\langle e^{x}, 1 \rangle = e - e^{-1}$ e $\langle e^{x}, x \rangle = 2 e^{-1}$ dà di nuovo la retta $\sinh 1 + (3/e) x$ della @sec:bap-normed. Con la base di Legendre l'adattamento ai minimi quadrati di grado 30 non è più difficile di quello di grado 1, mentre la base monomiale fallisce già al grado 11.

## Gli zeri

Gli zeri di $P_k$ nella @fig:bap-legendre sono reali, semplici e interni all'intervallo. Lo stesso vale per ogni peso, e il Capitolo 6 usa questi zeri come nodi della quadratura di Gauss.

::: proposition prop:bap-zeros-real (Zeri dei polinomi ortogonali) {lean="none: Mathlib has no orthogonal polynomials for a general weight"}
Per $k \ge 1$ il polinomio ortogonale $p_k$ rispetto a un peso $w$ su $(a, b)$ ha $k$ zeri reali distinti, tutti in $(a, b)$.
:::

::: proof
Siano $z_1 < \dots < z_m$ i punti di $(a, b)$ dove $p_k$ cambia segno, e poni $q(x) = (x - z_1) \cdots (x - z_m)$, con $q = 1$ se $m = 0$. Allora $p_k q$ non cambia segno su $(a, b)$ e non è identicamente nullo, quindi $\langle p_k, q \rangle \ne 0$. Se $m < k$ allora $\deg q < k$ e $\langle p_k, q \rangle = 0$, il che è falso. Quindi $m \ge k$, e poiché $p_k$ ha grado $k$, i suoi zeri sono esattamente $z_1, \dots, z_k$, ciascuno semplice.
:::

::: pitfall pit:bap-monomial-normal
Non cercare polinomi ai minimi quadrati con la base monomiale. Le equazioni normali (@eq:bap-normal) hanno la matrice di Hilbert su $[0, 1]$, e su altri intervalli una matrice dello stesso tipo, che è altrettanto mal condizionata. Usa una base ortogonale, oppure la fattorizzazione QR del Capitolo 7 su un insieme discreto di punti.
:::

::: check chk:bap-least-squares
1. Scrivi le equazioni normali per la migliore retta per $f(x) = x^2$ su $[0, 1]$ e risolvile.
2. Trova i polinomi ortogonali monici $p_0$, $p_1$, $p_2$ per $w = 1$ su $[0, 1]$.
3. Verifica che $P_2$ dell'@eq:bap-legendre sia ortogonale a $1$ su $[-1, 1]$.
:::
