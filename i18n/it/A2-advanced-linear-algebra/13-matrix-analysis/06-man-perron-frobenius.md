---
title: Matrici non negative
source: content/A2-advanced-linear-algebra/13-matrix-analysis/06-man-perron-frobenius.md
source_hash: "d0f4bda1"
translator: agent
reviewed_by: ""
---

A1 ha usato il teorema di Perron per le matrici stocastiche a elementi positivi, il @thm:perron-positive, e ne ha lasciato la dimostrazione a questo volume. Noi dimostriamo qui una forma più forte, dovuta a Perron [@perron1907] e Frobenius [@frobenius1912], per matrici non negative i cui elementi possono essere nulli.

Scriviamo $A \ge 0$ quando ogni elemento di $A$ è almeno $0$, e $A > 0$ quando ogni elemento è positivo. Gli stessi simboli valgono per i vettori, e $|x|$ è il vettore dei valori assoluti $|x_i|$. Se $A \ge 0$ e $x \ge y$, allora $Ax \ge Ay$. Lo schema degli zeri di $A$ è un grafo orientato sui vertici $1, \dots, n$, con un arco $j \to i$ quando $a_{ij} > 0$. Allora l'elemento $(i, j)$ di $A^k$ è positivo esattamente quando il grafo ha un cammino di lunghezza $k$ da $j$ a $i$.

::: definition def:man-irreducible (Matrice irriducibile)
Chiamiamo **matrice irriducibile** una matrice quadrata $A \ge 0$ tale che per ogni $i$ e $j$, anche per $i = j$, il suo grafo abbia un cammino di lunghezza almeno 1 da $j$ a $i$.
:::

::: lean def:man-irreducible
:::

::: definition def:man-primitive (Matrice primitiva)
Chiamiamo **matrice primitiva** una matrice quadrata $A \ge 0$ tale che $A^m > 0$ per un certo $m \ge 1$.
:::

::: lean def:man-primitive
:::

Una matrice primitiva è irriducibile, poiché $A^m > 0$ garantisce un cammino di lunghezza $m$ tra due vertici qualsiasi. Il viceversa non vale. La permutazione ciclica $C = \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$ è irriducibile, ma le sue potenze sono $C$ e $I$, e contengono sempre degli zeri. I suoi autovalori $1$ e $-1$ hanno lo stesso valore assoluto. Per una matrice stocastica, primitiva significa regolare nel senso della @def:regular-chain.

::: lemma lem:man-irreducible-positive (Una potenza positiva) {lean="none: the proof needs the paths of the graph of an irreducible matrix and a count of their lengths, and it is long"}
Se una matrice $n \times n$ $A \ge 0$ è irriducibile, allora $(I + A)^{n - 1} > 0$.
:::

::: proof
$(I + A)^{n - 1}$ è la somma dei termini $\binom{n-1}{k} A^k$ per $0 \le k \le n - 1$. Per $i \ne j$, un cammino minimo da $j$ a $i$ non visita nessun vertice due volte, quindi la sua lunghezza $k$ è al massimo $n - 1$, e $(A^k)_{ij} > 0$. Per $i = j$ il termine $k = 0$ dà $1$.
:::

Per $x \ge 0$ con $x \ne 0$, sia $r(x)$ il minimo dei quozienti $(Ax)_i / x_i$ sugli $i$ con $x_i > 0$. Allora $r(x)$ è il più grande $t$ tale che $Ax \ge t x$, e $r(cx) = r(x)$ per $c > 0$. L. Collatz [@collatz1942] e H. Wielandt [@wielandt1950] hanno usato questa funzione per caratterizzare l'autovalore di Perron come massimo.

::: theorem thm:man-perron-frobenius (Perron e Frobenius)
Sia $A \ge 0$ una matrice $n \times n$ irriducibile e sia $r = \rho(A)$.

1. $r > 0$, e $r$ è un autovalore di $A$ con un autovettore $x > 0$.
2. L'autovalore $r$ ha molteplicità algebrica 1.
3. Ogni autovettore $y \ge 0$ di $A$ è un multiplo di $x$.
4. Se $A$ è primitiva, ogni autovalore $\lambda \ne r$ soddisfa $|\lambda| < r$.
:::

::: proof
Sia $B = (I + A)^{n - 1}$. Allora $B > 0$ per il @lem:man-irreducible-positive, e $B$ commuta con $A$. Seguiamo cinque passi.

*Passo 1: un massimo.* Sia $\Delta$ l'insieme degli $x \ge 0$ con elementi di somma $1$. Se $Ax \ge tx$, allora $A Bx = B Ax \ge t Bx$, quindi $r(Bx) \ge r(x)$. L'insieme $B(\Delta)$ è compatto e contiene solo vettori positivi, e $r$ è continua su di esso. Quindi $r$ raggiunge un valore massimo $s$ su $B(\Delta)$ in qualche $z > 0$, e $r(x) \le r(Bx) \le s$ per ogni $x \in \Delta$.

*Passo 2: un autovettore.* Abbiamo $Az - sz \ge 0$. Se $Az - sz \ne 0$, allora $B(Az - sz) > 0$, quindi $A(Bz) > s Bz$ e $r(Bz) > s$, il che è falso. Quindi $Az = sz$. Inoltre $s > 0$, poiché $Az = 0$ con $z > 0$ comporterebbe $A = 0$. Il ragionamento dimostra di più: se $w \ge 0$, $w \ne 0$ e $Aw \ge sw$, allora $Aw = sw$.

*Passo 3: $s = r$.* Sia $Aw = \lambda w$ con $w \ne 0$. La disuguaglianza triangolare dà $|\lambda| \, |w| = |Aw| \le A|w|$, quindi $|\lambda| \le r(|w|) \le s$. Quindi $s = \rho(A) = r$, e la parte 1 vale con $x = z$.

*Passo 4: un solo autovettore.* Sia $Aw = rw$ con $w$ reale e non multiplo di $x$. Cambiamo il segno di $w$ se necessario, in modo che $w$ abbia un elemento positivo, e prendiamo il più grande $t$ tale che $x - tw \ge 0$. Allora $v = x - tw$ è un autovettore per $r$ con un elemento nullo, ma $v = Bv / (1 + r)^{n - 1} > 0$, il che è falso. Per un $w$ complesso applichiamo il ragionamento alla parte reale e a quella immaginaria. Quindi l'autospazio di $r$ è la retta generata da $x$. Ora $A^{\mathsf T}$ è anch'essa irriducibile, quindi ha un autovettore $u > 0$ con $u^{\mathsf T} A = r u^{\mathsf T}$. Se $r$ avesse molteplicità algebrica almeno 2, la forma di Jordan fornirebbe un $v$ con $(A - rI) v = x$, e allora $u^{\mathsf T} x = u^{\mathsf T} (A - rI) v = 0$. Ma $u^{\mathsf T} x > 0$. Questo dimostra la parte 2. Per la parte 3, sia $Ay = \mu y$ con $y \ge 0$, $y \ne 0$. Allora $r u^{\mathsf T} y = u^{\mathsf T} A y = \mu u^{\mathsf T} y$, e $u^{\mathsf T} y > 0$, quindi $\mu = r$.

*Passo 5: il caso primitivo.* Sia $A^m > 0$, $Aw = \lambda w$, $w \ne 0$ e $|\lambda| = r$. Il passo 3 dà $A|w| \ge r|w|$, quindi $A|w| = r|w|$ per il passo 2, e $|w| = c x > 0$. Allora $|A^m w| = r^m |w| = A^m |w|$. Nella riga $i$ ciò significa $|\sum_j (A^m)_{ij} w_j| = \sum_j (A^m)_{ij} |w_j|$, con ogni $(A^m)_{ij} > 0$. L'uguaglianza nella disuguaglianza triangolare impone a tutti i $w_j$ di avere lo stesso argomento, quindi $w = e^{i\theta} |w|$. Allora $\lambda w = e^{i\theta} A|w| = r w$, e $\lambda = r$.
:::

::: lean thm:man-perron-frobenius
:::

Chiamiamo $r = \rho(A)$ la **radice di Perron** di $A$. L'autovettore positivo $x$ con elementi di somma $1$ è il vettore di Perron. Il passo 1 ha trovato $r$ come massimo di $r(x)$, e il vettore sinistro $u$ del passo 4 fornisce la maggiorazione superiore corrispondente.

::: corollary cor:man-collatz-wielandt (Collatz e Wielandt)
Sia $A \ge 0$ irriducibile con radice di Perron $r$. Per ogni $x > 0$,
$$ \min_i \frac{(Ax)_i}{x_i} \le r \le \max_i \frac{(Ax)_i}{x_i} . $$
In particolare $r$ è compresa tra la minima e la massima somma di riga di $A$.
:::

::: proof
Siano $m$ e $M$ i due limiti, quindi $mx \le Ax \le Mx$. Moltiplichiamo per $u^{\mathsf T}$ con $u > 0$ come nel passo 4: $m \, u^{\mathsf T} x \le r \, u^{\mathsf T} x \le M \, u^{\mathsf T} x$. Dividiamo per $u^{\mathsf T} x > 0$. Per le somme di riga prendiamo $x = (1, \dots, 1)$.
:::

::: lean cor:man-collatz-wielandt
:::

La @fig:man-perron-cone mostra la geometria. Una matrice positiva trasforma il cono $Q$ dei vettori $x \ge 0$ in sé stesso, e le sue potenze lo stringono fino alla retta del vettore di Perron. Lungo il percorso i due limiti del @cor:man-collatz-wielandt convergono a $r$.

::: figure fig:man-perron-cone {fig=a2-man-perron-cone width=0.95}
(a) Per $A = \begin{bmatrix} 1 & 1 \\ 1/4 & 1 \end{bmatrix}$, con autovalori $3/2$ e $1/2$, i coni $A(Q) \supset A^2(Q) \supset A^3(Q)$ convergono alla retta del vettore di Perron $(2, 1)$. (b) Per una matrice non negativa $4 \times 4$ $M$ con $r \approx 3.548$, i limiti del @cor:man-collatz-wielandt per $x = M^k (1, 1, 1, 1)$, $k = 0, \dots, 12$. Partono dalle somme di riga $3$ e $4$.
:::

Questi limiti danno un calcolo che conosce il proprio errore. `examples/A2/perron` esegue il metodo delle potenze di A1 su $A + I$ e si ferma quando i limiti coincidono entro una tolleranza relativa:

```go file=examples/A2/perron/perron.go region=power
x := make([]float64, n)
for i := range x {
    x[i] = 1 / float64(n)
}
y := make([]float64, n)
for step := 1; step <= maxSteps; step++ {
    sum := 0.0
    for i, row := range a {
        s := x[i] // the shift: (A + I)x
        for j, v := range row {
            s += v * x[j]
        }
        y[i] = s
        sum += s
    }
    for i := range x {
        x[i] = y[i] / sum
    }
    lo, hi := Bounds(a, x)
    if hi-lo <= tol*hi {
        return Result{Lower: lo, Upper: hi, X: x, Steps: step}, nil
    }
}
```

Lo shift di $I$ è importante. Gli autovalori di $A + I$ sono i numeri $\lambda + 1$, e $|\lambda + 1| \le |\lambda| + 1 \le r + 1$, con uguaglianza solo per $\lambda = r$. Quindi $r + 1$ ha valore assoluto maggiore di ogni altro autovalore di $A + I$, anche quando $A$ non è primitiva, come nel caso della permutazione ciclica.

Ora la dimostrazione del @thm:perron-positive è breve. Sia $P > 0$ stocastica. Allora $P$ è primitiva, e il vettore $(1, \dots, 1)$ è un autovettore positivo di $P^{\mathsf T}$ per l'autovalore $1$. Per la parte 3 applicata a $P^{\mathsf T}$, $\rho(P) = 1$. Le parti 1, 2 e 4 danno quindi uno stato stazionario positivo $q$, la molteplicità 1 e il limite $|\lambda| < 1$. La convergenza $P^k x \to q$ è l'argomento della prossima sezione.

::: check chk:man-perron-frobenius
1. Quali tra $\begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$, $\begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$ e $\begin{bmatrix} 0 & 1 \\ 1 & 1 \end{bmatrix}$ sono irriducibili, e quali sono primitive?
2. Limita la radice di Perron di $\begin{bmatrix} 1 & 2 & 0 \\ 0 & 1 & 3 \\ 1 & 1 & 1 \end{bmatrix}$.
3. Trova la radice di Perron e il vettore di Perron di $\begin{bmatrix} 1 & 1 \\ 2 & 2 \end{bmatrix}$.
:::
