---
title: Dove si trovano gli autovalori
source: content/A2-advanced-linear-algebra/13-matrix-analysis/04-man-gershgorin.md
source_hash: "7b243e14"
translator: agent
reviewed_by: ""
---

Gli autovalori di una matrice grande sono costosi da calcolare, ma una regione che li contiene costa solo una passata sugli elementi. A1 ha incontrato questa regione nell'@exr:eig-gershgorin. Qui dimostriamo il risultato nella sua versione completa, che conta gli autovalori in ciascuna parte della regione, e poi chiediamo di quanto si spostano gli autovalori quando la matrice varia.

::: definition def:man-gershgorin-disc (Disco di Gershgorin)
Sia $A$ una matrice complessa $n \times n$ e sia $R_i = \sum_{j \ne i} |a_{ij}|$. Il **disco di Gershgorin** numero $i$ di $A$ è il disco chiuso $D_i = \{ z \in \mathbb{C} : |z - a_{ii}| \le R_i \}$.
:::

::: lean def:man-gershgorin-disc
:::

::: theorem thm:man-gershgorin (Gershgorin)
Sia $A$ una matrice complessa $n \times n$.

1. Ogni autovalore di $A$ appartiene all'unione $D_1 \cup \dots \cup D_n$.
2. Se l'unione di $k$ dischi non incontra nessuno degli altri $n - k$ dischi, allora contiene esattamente $k$ autovalori di $A$, contati con la loro molteplicità algebrica.
:::

::: proof
1. Sia $Ax = \lambda x$ con $x \ne 0$, e sia $|x_i|$ il più grande tra i $|x_j|$. La riga $i$ dà $(\lambda - a_{ii}) x_i = \sum_{j \ne i} a_{ij} x_j$, quindi $|\lambda - a_{ii}| \, |x_i| \le R_i |x_i|$ e $\lambda \in D_i$.
2. Sia $D$ la diagonale di $A$ e sia $A(t) = D + t(A - D)$ per $0 \le t \le 1$. I dischi di $A(t)$ hanno centri $a_{ii}$ e raggi $t R_i$, quindi sono contenuti nei dischi di $A$. Sia $G$ l'unione dei $k$ dischi e $H$ l'unione degli altri. Per la parte 1, gli autovalori di ogni $A(t)$ appartengono a $G \cup H$, e $G$ e $H$ sono chiusi e disgiunti. Le radici di un polinomio dipendono continuamente dai suoi coefficienti [@hornjohnson2013, Appendice D], quindi gli autovalori di $A(t)$ si muovono lungo cammini continui, e nessun cammino può saltare da $G$ a $H$. Per $t = 0$ gli autovalori sono i centri, e $k$ di essi appartengono a $G$. Quindi $G$ contiene $k$ autovalori per ogni $t$, anche per $t = 1$.
:::

::: lean thm:man-gershgorin
:::

La @fig:man-eigenvalue-paths disegna i cammini della dimostrazione per una matrice di ordine 4. La @fig:man-opening all'inizio del capitolo mostra il conteggio per una matrice di ordine 6. Un gruppo di dischi che si sovrappongono può contenere i propri autovalori in qualunque punto della loro unione, anche tutti in un solo disco, ma non può cederne nessuno all'esterno.

::: figure fig:man-eigenvalue-paths {fig=a2-man-eigenvalue-paths width=0.95}
Gli autovalori di $A(t) = D + t(A - D)$ per $0 \le t \le 1$, con $D = \operatorname{diag}(0, 1.8, 4.5 + 1.2i, 1.5 - 2.5i)$. I cammini partono dai centri (punti vuoti) e terminano agli autovalori di $A$ (punti pieni). I dischi 1 e 2 si sovrappongono, e i loro due cammini si avvicinano vicino a $t = 0.95$, ma restano entrambi nell'unione dei due dischi. I dischi singoli contengono ciascuno un autovalore.
:::

Poiché $A^{\mathsf T}$ ha gli stessi autovalori di $A$, il teorema vale anche per i dischi di colonna, con raggi $\sum_{i \ne j} |a_{ij}|$. Una similitudine $S^{-1} A S$ con $S = \operatorname{diag}(s_1, \dots, s_n)$ e tutti gli $s_i > 0$ conserva gli autovalori e i centri, e trasforma i raggi in $\sum_{j \ne i} |a_{ij}| s_j / s_i$. Una scelta opportuna di $S$ può rendere un disco piccolo e isolare così un autovalore, come mostra l'@exr:man-gershgorin-compute.

::: corollary cor:man-diagonally-dominant (Matrici a diagonale dominante)
Se $|a_{ii}| > R_i$ per ogni $i$, allora $A$ è invertibile.
:::

::: proof
Nessun disco contiene $0$, quindi $0$ non è un autovalore.
:::

::: lean cor:man-diagonally-dominant
:::

Una matrice con $|a_{ii}| > R_i$ per ogni $i$ si dice a diagonale strettamente dominante. Matrici di questo tipo provengono da molti modelli discreti, e l'iterazione di Jacobi dell'@exr:man-iteration converge per esse. I dischi di `examples/A2/gershgorin` si ottengono con una singola passata sulle righe:

```go file=examples/A2/gershgorin/gershgorin.go region=discs
discs := make([]Disc, n)
for i := 0; i < n; i++ {
    r := 0.0
    for j := 0; j < n; j++ {
        if j != i {
            r += cmplx.Abs(a[i][j])
        }
    }
    discs[i] = Disc{Center: a[i][i], Radius: r}
}
```

La funzione `Groups` raggruppa poi i dischi che si sovrappongono, direttamente o attraverso altri dischi, e fornisce il conteggio di ciascun gruppo.

## Il teorema di Bauer e Fike

I dischi dicono dove si trovano gli autovalori di $A$. Una seconda domanda è di quanto si spostano quando $A$ diventa $A + E$. Se $A$ è diagonale, i dischi di $A + E$ danno subito una risposta. Per una matrice diagonalizzabile $A$ cambiamo prima la base.

::: proposition prop:man-bauer-fike (Bauer e Fike) {lean="none: the statement uses the condition number in the p-norms for p equal to 1, 2 and infinity, which this library does not have"}
Sia $A = V \Lambda V^{-1}$ con $\Lambda = \operatorname{diag}(\lambda_1, \dots, \lambda_n)$, e sia $p$ uguale a $1$, $2$ o $\infty$. Ogni autovalore $\mu$ di $A + E$ soddisfa
$$ \min_i |\mu - \lambda_i| \le \kappa_p(V) \, \lVert E \rVert_p . $$
:::

::: proof
Se $\mu$ è un autovalore di $A$ non c'è nulla da dimostrare. Altrimenti $\Lambda - \mu I$ è invertibile, e
$$ A + E - \mu I = V (\Lambda - \mu I) \left( I + K \right) V^{-1}, \qquad K = (\Lambda - \mu I)^{-1} V^{-1} E V . $$
Questa matrice è singolare, quindi $I + K$ è singolare e $-1$ è un autovalore di $K$. Per la @prop:man-rho-norm, $1 \le \rho(K) \le \lVert K \rVert_p$. Una matrice diagonale ha norma $p$ pari a $\max_i |d_i|$ per l'@eq:man-norm-formulas, quindi $\lVert (\Lambda - \mu I)^{-1} \rVert_p = 1 / \min_i |\mu - \lambda_i|$. Quindi $1 \le \kappa_p(V) \, \lVert E \rVert_p / \min_i |\mu - \lambda_i|$.
:::

Per una matrice normale $V$ può essere unitaria, quindi $\kappa_2(V) = 1$: ogni autovalore si sposta al massimo di $\lVert E \rVert_2$. Per una matrice lontana dall'essere normale, $\kappa(V)$ è grande, e una matrice non diagonalizzabile non ha affatto una matrice $V$. Il blocco di Jordan della @prop:jor-perturbation sposta il proprio autovalore $0$ di $|\varepsilon|^{1/n}$ per una perturbazione di ampiezza $|\varepsilon|$. La @fig:man-bauer-fike confronta i due casi.

::: figure fig:man-bauer-fike {fig=a2-man-bauer-fike width=0.95}
Gli autovalori di $A + E$ per 60 matrici complesse casuali $E$ con $\lVert E \rVert_2 = 10^{-4}$, per due matrici di ordine 8. (a) $A = 0.3 C$, con $C$ la permutazione ciclica, è normale, e gli autovalori di $A + E$ si dispongono attorno agli otto autovalori di $A$. (b) $A = J_8(0)$: l'autovalore $0$ si spezza in otto valori vicino alla circonferenza di raggio $(10^{-4})^{1/8} \approx 0.32$ (tratteggiata).
:::

::: check chk:man-gershgorin
1. Disegna i dischi di Gershgorin di $\begin{bmatrix} 4 & 1 & 0 \\ 1 & 0 & 1 \\ 0 & 1 & -4 \end{bmatrix}$. Quanti autovalori contiene ciascun disco?
2. La matrice $\begin{bmatrix} 3 & 1 & 1 \\ 1 & -4 & 2 \\ 0 & 1 & 2 \end{bmatrix}$ è invertibile?
3. Una matrice normale ha autovalori 1, 2 e 3, e $\lVert E \rVert_2 = 0.1$. Dove si trovano gli autovalori di $A + E$?
:::
