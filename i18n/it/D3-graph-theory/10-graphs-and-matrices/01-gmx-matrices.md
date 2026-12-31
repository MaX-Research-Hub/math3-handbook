---
title: Le matrici di un grafo
source: content/D3-graph-theory/10-graphs-and-matrices/01-gmx-matrices.md
source_hash: "a3acca1f"
translator: agent
reviewed_by: ""
---

Si può sentire la forma di un grafo? Gli autovalori della sua matrice di adiacenza rivelano il numero di archi e il numero di triangoli. Non sempre rivelano il grafo. In questa sezione troviamo gli autovalori dei grafi più comuni, e due grafi diversi con gli stessi autovalori.

## Quattro matrici

Sia $G$ un grafo con vertici $1, \dots, n$. In A1 abbiamo associato a $G$ queste matrici:

- la matrice di adiacenza $A$, con $a_{ij} = 1$ quando $ij$ è un arco e $a_{ij} = 0$ altrimenti (@def:adjacency-matrix);
- la matrice diagonale $D$ dei gradi;
- la matrice laplaciana $L = D - A$ (@def:graph-laplacian);
- la matrice di incidenza $B$, per una scelta di una direzione su ogni arco, con una riga per ogni arco, l'elemento $-1$ all'inizio dell'arco e $1$ alla sua fine (@def:lap-incidence).

Soddisfano $L = B^{\mathsf T}B$ (@prop:lap-incidence) e
$$ \mathbf{x}^{\mathsf T}L\mathbf{x} = \sum_{ij \in E(G)} (x_i - x_j)^2 $$ {#eq:gmx-laplacian-form}
per ogni $\mathbf{x} \in \mathbb{R}^n$ (@prop:laplacian-form). L'elemento $(i, j)$ di $A^k$ è il numero di passeggiate di lunghezza $k$ da $i$ a $j$ (@thm:walks). Quindi la diagonale di $A^2$ elenca i gradi, e l'elemento $(i, i)$ di $A^3$ è il doppio del numero di triangoli in $i$, poiché un triangolo in $i$ dà due passeggiate chiuse, una in ciascuna direzione. Perciò
$$ \operatorname{tr} A = 0 , \qquad \operatorname{tr} A^2 = 2m , \qquad \operatorname{tr} A^3 = 6 \cdot (\text{il numero di triangoli}) . $$ {#eq:gmx-traces}

## Lo spettro

Le matrici $A$ e $L$ sono simmetriche. Quindi i loro autovalori sono reali (@thm:symmetric-real-eigenvalues), e $\mathbb{R}^n$ ha una base ortonormale di autovettori per ciascuna di esse (@thm:spectral-real).

::: definition def:gmx-spectrum (Spettro di un grafo)
Lo **spettro** di un grafo $G$ è la lista $\lambda_1 \ge \lambda_2 \ge \dots \ge \lambda_n$ degli autovalori della sua matrice di adiacenza, ciascuno tante volte quanto la sua molteplicità. Lo spettro laplaciano è la lista $\mu_1 \le \mu_2 \le \dots \le \mu_n$ degli autovalori di $L$.
:::

::: lean def:gmx-spectrum
:::

Una nuova numerazione dei vertici sostituisce $A$ con $P^{\mathsf T}AP$ per una matrice di permutazione $P$, e questa ha gli stessi autovalori. Quindi lo spettro dipende solo dal grafo. La somma degli autovalori è la traccia, e gli autovalori di $A^k$ sono i numeri $\lambda_i^k$. Quindi l'@eq:gmx-traces dà
$$ \sum_i \lambda_i = 0 , \qquad \sum_i \lambda_i^2 = 2m , \qquad \sum_i \lambda_i^3 = 6 \cdot (\text{il numero di triangoli}) . $$
Per $L$, il vettore $\mathbf{1}$ di uni soddisfa $L\mathbf{1} = \mathbf{0}$, quindi $\mu_1 = 0$. Per l'@eq:gmx-laplacian-form, $\mathbf{x}^{\mathsf T}L\mathbf{x} \ge 0$ per ogni $\mathbf{x}$, quindi ogni $\mu_i \ge 0$. Se $G$ è $k$-regolare, allora $L = kI - A$ e $\mu_i = k - \lambda_i$.

::: proposition prop:gmx-spectra-examples (Alcuni spettri) {lean="none: needs the spectra of six families of graphs, and each one is a long computation"}
1. $K_n$ ha l'autovalore $n - 1$ una volta e $-1$ con molteplicità $n - 1$.
2. $K_{p,q}$ ha gli autovalori $\sqrt{pq}$ e $-\sqrt{pq}$ ciascuno una volta, e $0$ con molteplicità $p + q - 2$.
3. Il ciclo $C_n$ ha gli autovalori $2\cos(2\pi j/n)$ per $j = 0, 1, \dots, n - 1$.
4. Il cammino $P_n$ con $n$ vertici ha gli autovalori $2\cos(\pi j/(n+1))$ per $j = 1, \dots, n$.
5. L'ipercubo $Q_d$ ha l'autovalore $d - 2i$ con molteplicità $\binom{d}{i}$, per $i = 0, 1, \dots, d$.
6. Il grafo di Petersen ha gli autovalori $3$ una volta, $1$ cinque volte e $-2$ quattro volte.
:::

::: proof
1. $A = J - I$, dove $J$ è la matrice di uni. $J\mathbf{1} = n\mathbf{1}$, e $J\mathbf{x} = \mathbf{0}$ per i vettori $\mathbf{x}$ ortogonali a $\mathbf{1}$, che formano uno spazio di dimensione $n - 1$. Sottrai 1.
2. Tutte le righe di $A$ per un lato sono uguali, quindi $A$ ha rango 2, e 0 ha molteplicità $p + q - 2$. Sia $\mathbf{x}$ uguale a $\sqrt{q}$ sul lato di $p$ vertici e $\sqrt{p}$ sull'altro lato. Un vertice del primo lato ha $q$ vicini, quindi $(A\mathbf{x})_v = q\sqrt{p} = \sqrt{pq}\, x_v$. Sull'altro lato vale lo stesso. Con $-\sqrt{p}$ sul secondo lato ottieni $-\sqrt{pq}$.
3. Sia $\omega = e^{2\pi i j/n}$ e $x_v = \omega^v$. Allora $(A\mathbf{x})_v = \omega^{v-1} + \omega^{v+1} = (\omega^{-1} + \omega)\, x_v = 2\cos(2\pi j/n)\, x_v$. Gli $n$ vettori per $j = 0, \dots, n - 1$ sono linearmente indipendenti, come le colonne di una matrice di Vandermonde con nodi distinti. Quindi questi sono tutti gli autovalori, con le loro molteplicità.
4. Sia $\theta = \pi j/(n+1)$ e $x_v = \sin(v\theta)$ per $v = 1, \dots, n$. Allora $x_0 = x_{n+1} = 0$, e $\sin((v-1)\theta) + \sin((v+1)\theta) = 2\cos\theta \sin(v\theta)$ dà $(A\mathbf{x})_v = 2\cos\theta\, x_v$ in ogni vertice. Gli $n$ numeri $2\cos\theta$ sono distinti, quindi sono tutti gli autovalori.
5. I vertici sono le parole $v \in \{0, 1\}^d$, e $v$ è adiacente alle $d$ parole che differiscono da essa in una posizione. Per un insieme $S \subseteq \{1, \dots, d\}$ sia $x_v = (-1)^{|\{i \in S : v_i = 1\}|}$. Un cambio nella posizione $i$ cambia il segno di $x$ esattamente quando $i \in S$, quindi $(A\mathbf{x})_v = (d - 2|S|)\, x_v$. I $2^d$ vettori sono ortogonali, quindi sono indipendenti, e $\binom{d}{i}$ insiemi $S$ hanno $|S| = i$.
6. Il grafo di Petersen è 3-regolare, due vertici adiacenti non hanno un vicino comune, e due vertici non adiacenti ne hanno esattamente uno. Per il @thm:walks questo dice $A^2 = 3I + (J - I - A)$, cioè $A^2 + A - 2I = J$. Prendi una base ortonormale di autovettori con $\mathbf{1}/\sqrt{10}$ come primo vettore. Per ogni altro vettore della base $\mathbf{x}$, con $A\mathbf{x} = \lambda\mathbf{x}$, ottieni $(\lambda^2 + \lambda - 2)\mathbf{x} = J\mathbf{x} = \mathbf{0}$. Quindi $\lambda = 1$ oppure $\lambda = -2$. Se $a$ dei nove sono 1 e $b$ sono $-2$, allora $a + b = 9$ e $3 + a - 2b = \operatorname{tr} A = 0$. Quindi $a = 5$ e $b = 4$.
:::

La @fig:gmx-spectra disegna sei di questi spettri. Gli spettri di $K_{2,3}$, $C_6$, $P_5$ e $Q_3$ sono simmetrici rispetto a 0. Questi quattro grafi sono bipartiti, e la @sec:gmx-eigenvalues dimostra che non è un caso.

::: figure fig:gmx-spectra {fig=d3-gmx-spectra width=0.8}
Gli spettri di sei grafi, ciascuno su una retta da $-3$ a $4$. Un punto è un autovalore, e punti sovrapposti indicano una molteplicità. L'autovalore massimo, l'ultimo della riga, è il grado per i grafi regolari $K_5$, $C_6$, $Q_3$ e il grafo di Petersen.
:::

## Grafi cospettrali

::: definition def:gmx-cospectral (Grafi cospettrali)
Due grafi sono **cospettrali** se hanno lo stesso spettro.
:::

::: lean def:gmx-cospectral
:::

Grafi isomorfi sono cospettrali. Il viceversa non vale. La stella $K_{1,4}$ ha lo spettro $2, 0, 0, 0, -2$ per la @prop:gmx-spectra-examples. Il ciclo $C_4$ ha gli autovalori $2, 0, 0, -2$, e un vertice isolato aggiunge l'autovalore 0. Quindi $K_{1,4}$ e $C_4$ con un vertice in più sono cospettrali, come mostra la @fig:gmx-cospectral. Uno di essi è connesso e l'altro no, e i loro gradi differiscono. Quindi lo spettro non ci dice se un grafo è connesso. Ci dice $n$, $m$ e il numero di triangoli. Gli spettri laplaciani dei due grafi differiscono: $0, 1, 1, 1, 5$ per la stella e $0, 0, 2, 2, 4$ per l'altro grafo. Due zeri indicano le due componenti, per il @thm:laplacian-components.

::: figure fig:gmx-cospectral {fig=d3-gmx-cospectral width=0.55}
Due grafi cospettrali con cinque vertici. Primo riquadro: la stella $K_{1,4}$. Secondo riquadro: il ciclo $C_4$ e un vertice senza archi. Entrambi hanno lo spettro $2, 0, 0, 0, -2$.
:::

## Calcolo dello spettro

Gli autovalori di una matrice simmetrica di dimensione 30 non si trovano come radici del suo polinomio caratteristico. Un metodo stabile risale a C. G. J. Jacobi. Una rotazione nel piano di due coordinate $p$ e $q$ è una matrice ortogonale $J$, e $J^{\mathsf T}MJ$ ha gli autovalori di $M$. Scegli l'angolo in modo che l'elemento $(p, q)$ di $J^{\mathsf T}MJ$ diventi 0.

::: algorithm alg:gmx-jacobi (Gli autovalori di una matrice simmetrica con rotazioni di Jacobi)
Input: una matrice simmetrica reale $M$ di dimensione $n$. Ripeti finché gli elementi fuori dalla diagonale non sono minori di una tolleranza:

1. per ogni coppia $p < q$ con $m_{pq} \ne 0$: sia $\theta = (m_{qq} - m_{pp}) / (2 m_{pq})$, sia $t$ la radice di minor valore assoluto di $t^2 + 2\theta t - 1 = 0$, e sia $c = 1/\sqrt{1 + t^2}$ e $s = tc$
2. sostituisci le colonne $p$ e $q$ di $M$, e poi le righe $p$ e $q$, con quelle di $J^{\mathsf T}MJ$, dove $J$ è la rotazione con $c$ e $s$

Output: la diagonale di $M$.
:::

Ogni passo abbassa la somma dei quadrati degli elementi fuori dalla diagonale di $2m_{pq}^2$. Il blocco di dimensione 2 alle righe e colonne $p$ e $q$ mantiene la sua somma dei quadrati. Quindi la sua diagonale guadagna ciò che gli elementi $(p, q)$ e $(q, p)$ perdono, e gli altri elementi diagonali non cambiano. La funzione `Eigenvalues` in `examples/D3/spectral` esegue il metodo in `float64`:

```go file=examples/D3/spectral/spectral.go region=jacobi
// the rotation with c = cos(phi) and s = sin(phi) where cot(2 phi) = theta
theta := (m[q][q] - m[p][p]) / (2 * m[p][q])
t := math.Copysign(1, theta) / (math.Abs(theta) + math.Sqrt(theta*theta+1))
c := 1 / math.Sqrt(t*t+1)
s := t * c
for k := range n { // the columns p and q: m J
    mkp, mkq := m[k][p], m[k][q]
    m[k][p] = c*mkp - s*mkq
    m[k][q] = s*mkp + c*mkq
}
for k := range n { // the rows p and q: J^T m J, which has 0 at (p, q)
    mpk, mqk := m[p][k], m[q][k]
    m[p][k] = c*mpk - s*mqk
    m[q][k] = s*mpk + c*mqk
}
```

I test del pacchetto verificano ogni spettro della @prop:gmx-spectra-examples con esso.

::: check chk:gmx-matrices
1. Un grafo ha lo spettro $2, 0, 0, 0, -2$. Quanti archi e quanti triangoli ha?
2. Trova lo spettro laplaciano di $K_n$.
3. Trova lo spettro del grafo con quattro vertici e due disgiunti sugli archi.
:::
