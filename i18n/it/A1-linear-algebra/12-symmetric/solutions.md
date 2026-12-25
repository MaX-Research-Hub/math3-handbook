---
title: Soluzioni
source: content/A1-linear-algebra/12-symmetric/solutions.md
source_hash: "3705d4ab"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:sym-real
1. Il polinomio caratteristico è $(1 - \lambda)^2 - 9$, con radici 4 e $-2$. Gli autovettori sono $(1, 1)$ per 4 e $(1, -1)$ per $-2$, e $(1, 1) \cdot (1, -1) = 0$.
2. $\bar{\mathbf{x}}^{\mathsf T}\mathbf{x} = |1 + i|^2 + |2i|^2 = 2 + 4 = 6$.
3. Gli autovalori sono distinti, quindi gli autovettori sono ortogonali per il punto 2 del @thm:symmetric-real-eigenvalues: $2 + 2a - 2 = 0$, quindi $a = 0$.
:::

::: answer chk:sym-spectral
1. $Q = \frac{1}{\sqrt2}\begin{bmatrix} 1 & 1 \\ 1 & -1 \end{bmatrix}$ e $\Lambda = \begin{bmatrix} 4 & 0 \\ 0 & -2 \end{bmatrix}$.
2. $2\mathbf{e}_1\mathbf{e}_1^{\mathsf T} + 5\mathbf{e}_2\mathbf{e}_2^{\mathsf T}$, con $P_1 = \begin{bmatrix} 1 & 0 \\ 0 & 0 \end{bmatrix}$ e $P_2 = \begin{bmatrix} 0 & 0 \\ 0 & 1 \end{bmatrix}$, le proiezioni sui due assi.
3. $2\mathbf{q}_1\mathbf{q}_1^{\mathsf T} - \mathbf{q}_2\mathbf{q}_2^{\mathsf T} = \frac{2}{25}\begin{bmatrix} 9 & 12 \\ 12 & 16 \end{bmatrix} - \frac{1}{25}\begin{bmatrix} 16 & -12 \\ -12 & 9 \end{bmatrix} = \frac{1}{25}\begin{bmatrix} 2 & 36 \\ 36 & 23 \end{bmatrix}$.
:::

::: answer chk:sym-principal
1. $A = \begin{bmatrix} 3 & -1 \\ -1 & 3 \end{bmatrix}$, con l'autovalore 4 lungo $(1, -1)/\sqrt2$ e 2 lungo $(1, 1)/\sqrt2$. La curva è $4u^2 + 2v^2 = 1$, un'ellisse con i semiassi $\tfrac12$ lungo $(1, -1)/\sqrt2$ e $1/\sqrt2$ lungo $(1, 1)/\sqrt2$.
2. La prima matrice è $\begin{bmatrix} 1 & 3 \\ 3 & 2 \end{bmatrix}$ con determinante $-7 < 0$, quindi gli autovalori hanno segni opposti e la curva è un'iperbole. La seconda è $\begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$ con determinante 3 e traccia 4, quindi entrambi gli autovalori sono positivi e la curva è un'ellisse.
3. $A = \begin{bmatrix} 1 & 0 & 2 \\ 0 & 2 & -1 \\ 2 & -1 & -1 \end{bmatrix}$. Ogni termine misto $c\,x_ix_j$ mette $c/2$ nei due elementi $(i, j)$ e $(j, i)$.
:::

::: answer chk:sym-tests
1. Il primo elemento 4 è positivo, e il determinante $36 - b^2$ è positivo esattamente quando $|b| < 6$.
2. L'eliminazione produce le righe $(1, 2, 0)$, $(0, 1, 3)$ e $(0, 0, 1)$, quindi i pivot sono $1, 1, 1$ e la matrice è definita positiva. L'energia è $(x_1 + 2x_2)^2 + (x_2 + 3x_3)^2 + x_3^2$.
3. Il determinante è 0 e la traccia è 5, quindi gli autovalori sono 5 e 0. La matrice è semidefinita positiva, e $(2, -1)$ ha energia 0.
:::

::: answer chk:sym-cholesky
1. $l_{11} = 3$, $l_{21} = 1$ e $l_{22} = \sqrt{5 - 1} = 2$, quindi $L = \begin{bmatrix} 3 & 0 \\ 1 & 2 \end{bmatrix}$.
2. $l_{11} = 1$ e $l_{21} = 2$. Per $j = 2$ il numero $d = 3 - 4 = -1$ è negativo, quindi l'algoritmo si ferma al passo 3. La matrice non è definita positiva; il suo determinante è $-1$, quindi è indefinita.
3. Quattro moltiplicazioni: i quadrati $l_{21}^2$, $l_{31}^2$ e $l_{32}^2$ al passo 2, e il prodotto $l_{31}l_{21}$ al passo 5. Ci sono anche tre divisioni e tre radici quadrate.
:::

::: answer chk:sym-rayleigh
1. $R(1, 0) = 2$, $R(1, 1) = 6/2 = 3$ e $R(1, -1) = 2/2 = 1$. I valori 3 e 1 sono gli autovalori, con autovettori rispettivamente $(1, 1)$ e $(1, -1)$.
2. $R(1, 1, 1) = 12/3 = 4$, quindi $\lambda_1 \ge 4$. La stima non si può migliorare: $(1, 1, 1)$ è un autovettore e $\lambda_1 = 4$.
3. Per una matrice $2 \times 2$ una rotazione produce una matrice diagonale con gli stessi autovalori. La traccia è 3 e il determinante è $-4$, quindi gli autovalori sono 4 e $-1$, e il risultato è $\begin{bmatrix} 4 & 0 \\ 0 & -1 \end{bmatrix}$. L'angolo è al massimo di $45^\circ$, quindi l'autovalore maggiore prende il posto dell'elemento diagonale maggiore.
:::

## Esercizi

::: solution exr:sym-diagonalize-two
1. Gli autovalori sono 3 e $-1$, con i rispettivi autovettori unitari $(1, 1)/\sqrt2$ e $(1, -1)/\sqrt2$. Quindi $Q = \frac{1}{\sqrt2}\begin{bmatrix} 1 & 1 \\ 1 & -1 \end{bmatrix}$ e $\Lambda = \begin{bmatrix} 3 & 0 \\ 0 & -1 \end{bmatrix}$.
2. Il determinante è 0 e la traccia è 5, quindi gli autovalori sono 5 e 0, con i rispettivi autovettori unitari $(2, -1)/\sqrt5$ e $(1, 2)/\sqrt5$. Quindi $Q = \frac{1}{\sqrt5}\begin{bmatrix} 2 & 1 \\ -1 & 2 \end{bmatrix}$ e $\Lambda = \begin{bmatrix} 5 & 0 \\ 0 & 0 \end{bmatrix}$. La matrice è $5\mathbf{q}_1\mathbf{q}_1^{\mathsf T}$, di rango 1.
:::

::: solution exr:sym-diagonalize-three
Il vettore $\mathbf{e}_2$ è un autovettore relativo all'autovalore 1. Sul piano di $x_1$ e $x_3$ la matrice agisce come $\begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix}$, con autovalori 2 e 0. Quindi gli autovalori sono 2, 1, 0, con autovettori ortonormali $(1, 0, 1)/\sqrt2$, $(0, 1, 0)$ e $(1, 0, -1)/\sqrt2$. La somma spettrale è
$$ A = 2 \cdot \tfrac12\begin{bmatrix} 1 & 0 & 1 \\ 0 & 0 & 0 \\ 1 & 0 & 1 \end{bmatrix} + 1 \cdot \begin{bmatrix} 0 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 0 \end{bmatrix} + 0 \cdot \tfrac12\begin{bmatrix} 1 & 0 & -1 \\ 0 & 0 & 0 \\ -1 & 0 & 1 \end{bmatrix} . $$
:::

::: solution exr:sym-classify-forms
1. $\begin{bmatrix} 2 & 1 \\ 1 & 1 \end{bmatrix}$ ha i pivot 2 e $\tfrac12$: definita positiva. L'energia è $2(x + y/2)^2 + y^2/2$.
2. $\begin{bmatrix} 1 & -3 \\ -3 & 1 \end{bmatrix}$ ha gli autovalori 4 e $-2$: indefinita.
3. La forma è $(2x + y)^2$, e la matrice $\begin{bmatrix} 4 & 2 \\ 2 & 1 \end{bmatrix}$ ha gli autovalori 5 e 0: semidefinita positiva.
4. La forma è $-(x - y)^2 - 2y^2$, che è negativa tranne in $(0, 0)$: definita negativa.
:::

::: solution exr:sym-real-condition
1. Il polinomio caratteristico è $(1 - \lambda)^2 - ab$, con radici $1 \pm \sqrt{ab}$. Sono reali esattamente quando $ab \ge 0$.
2. Esattamente quando $a = b$. Se $ab > 0$, gli autovettori sono $(a, \sqrt{ab})$ e $(a, -\sqrt{ab})$, con prodotto scalare $a^2 - ab = a(a - b)$, che è 0 solo per $a = b$. Se $a = b = 0$, allora $A = I$ e ogni coppia di vettori ortogonali funziona. Se uno tra $a$ e $b$ è 0 e l'altro no, allora 1 è un autovalore doppio e $A - I$ ha rango 1, quindi esiste una sola retta di autovettori. Se $ab < 0$ non ci sono autovettori reali.
:::

::: solution exr:sym-five-tests
I minori principali di guida sono $1$, $2 - 1 = 1$ e $\det A = 1$, tutti positivi (test 4). L'eliminazione produce le righe $(1, 1, 1)$, $(0, 1, 1)$, $(0, 0, 1)$, quindi i pivot sono $1, 1, 1$ (test 5). L'elemento $(i, j)$ di $A$ è $\min(i, j)$ e la matrice triangolare superiore di tutti 1 $R = \begin{bmatrix} 1 & 1 & 1 \\ 0 & 1 & 1 \\ 0 & 0 & 1 \end{bmatrix}$ soddisfa $R^{\mathsf T}R = A$. Quindi
$$ \mathbf{x}^{\mathsf T}A\mathbf{x} = |R\mathbf{x}|^2 = (x_1 + x_2 + x_3)^2 + (x_2 + x_3)^2 + x_3^2 . $$
Il prodotto degli autovalori è $\det A = 1$ e la loro somma è la traccia, 6.
:::

::: solution exr:sym-conic
1. $A = \begin{bmatrix} 3 & 1 \\ 1 & 3 \end{bmatrix}$ ha autovalore 4 lungo $(1, 1)/\sqrt2$ e 2 lungo $(-1, 1)/\sqrt2$. La curva è $4u^2 + 2v^2 = 8$, ovvero $u^2/2 + v^2/4 = 1$: un'ellisse con semiassi $\sqrt2$ lungo $(1, 1)/\sqrt2$ e 2 lungo $(-1, 1)/\sqrt2$.
2. $A = \begin{bmatrix} 2 & -2 \\ -2 & -1 \end{bmatrix}$ ha autovalore 3 lungo $(2, -1)/\sqrt5$ e $-2$ lungo $(1, 2)/\sqrt5$. La curva è $3u^2 - 2v^2 = 6$, ovvero $u^2/2 - v^2/3 = 1$: un'iperbole che interseca l'asse $u$ in $u = \pm\sqrt2$. Gli asintoti sono le rette dove la forma è nulla, $v = \pm\sqrt{3/2}\,u$; nelle coordinate originali, $2x^2 - 4xy - y^2 = 0$ dà $y = (-2 \pm \sqrt6)x$.
:::

::: solution exr:sym-cholesky-hand
1. Colonna 1: $l_{11} = 1$, $l_{21} = 2$, $l_{31} = 3$. Colonna 2: $l_{22} = \sqrt{8 - 4} = 2$ e $l_{32} = (10 - 3 \cdot 2)/2 = 2$. Colonna 3: $l_{33} = \sqrt{22 - 9 - 4} = 3$. Quindi $L = \begin{bmatrix} 1 & 0 & 0 \\ 2 & 2 & 0 \\ 3 & 2 & 3 \end{bmatrix}$.
2. $L\mathbf{y} = (4, 12, 25)$ dà $\mathbf{y} = (4, 2, 3)$ e $L^{\mathsf T}\mathbf{x} = \mathbf{y}$ dà $\mathbf{x} = (1, 0, 1)$. Verifica: $A(1, 0, 1) = (4, 12, 25)$.
3. $l_{11} = 1$, $l_{21} = 1$, $l_{31} = 1$, e poi $d = 1 - 1 = 0$ per $j = 2$. L'algoritmo si ferma al passo 3: il minore principale $2 \times 2$ è 0, quindi la matrice non è definita positiva. Il vettore $(1, -2, 1)$ ha $A\mathbf{x} = (0, 1, 0)$ ed energia $\mathbf{x} \cdot A\mathbf{x} = -2$, quindi la matrice è indefinita.
:::

::: solution exr:sym-spectral-powers
1. $\mathbf{q}_1 = (2, 1)/\sqrt5$ e $\mathbf{q}_2 = (-1, 2)/\sqrt5$, quindi
$$ A = \frac65\begin{bmatrix} 4 & 2 \\ 2 & 1 \end{bmatrix} + \frac15\begin{bmatrix} 1 & -2 \\ -2 & 4 \end{bmatrix} . $$
2. $P_1^2 = P_1$, $P_2^2 = P_2$ e $P_1P_2 = P_2P_1 = 0$, quindi $A^m = 6^mP_1 + P_2$. Con $m = -1$, $A^{-1} = \tfrac16P_1 + P_2 = \frac16\begin{bmatrix} 2 & -2 \\ -2 & 5 \end{bmatrix}$, che coincide con la formula per l'inversa di una matrice $2 \times 2$.
3. $B = \sqrt6\,P_1 + P_2 = \frac15\begin{bmatrix} 4\sqrt6 + 1 & 2\sqrt6 - 2 \\ 2\sqrt6 - 2 & \sqrt6 + 4 \end{bmatrix}$.
:::

::: solution exr:sym-skew
1. Il numero $\mathbf{x}^{\mathsf T}A\mathbf{x}$ è uguale alla sua trasposta $\mathbf{x}^{\mathsf T}A^{\mathsf T}\mathbf{x} = -\mathbf{x}^{\mathsf T}A\mathbf{x}$, quindi è 0.
2. Sia $A\mathbf{x} = \lambda\mathbf{x}$ con un complesso $\mathbf{x} \neq \mathbf{0}$, e sia $z = \bar{\mathbf{x}}^{\mathsf T}A\mathbf{x} = \lambda\,\bar{\mathbf{x}}^{\mathsf T}\mathbf{x}$. Poiché $A$ è reale, $\bar z = \mathbf{x}^{\mathsf T}A\bar{\mathbf{x}}$, e questo numero è uguale alla sua trasposta $\bar{\mathbf{x}}^{\mathsf T}A^{\mathsf T}\mathbf{x} = -z$. Quindi $z$ ha parte reale 0. Il numero $\bar{\mathbf{x}}^{\mathsf T}\mathbf{x}$ è reale e positivo per l'@eq:sym-complex-length, quindi $\lambda = z/\bar{\mathbf{x}}^{\mathsf T}\mathbf{x}$ ha anch'esso parte reale 0.
3. Il polinomio caratteristico è $\lambda^2 + 1$, con radici $i$ e $-i$.
:::

::: solution exr:sym-rayleigh-bounds
In $(1, -1, 1)$: $K\mathbf{x} = (3, -4, 3)$, quindi $R = 10/3 \approx 3.333$, una stima dal basso per $\lambda_1$. In $(1, 1.4, 1)$: $K\mathbf{x} = (0.6, 0.8, 0.6)$, quindi $R = 2.32/3.96 \approx 0.58586$, una stima dall'alto per $\lambda_3$. Gli autovalori sono $2 + \sqrt2 \approx 3.414$, $2$ e $2 - \sqrt2 \approx 0.58579$. Il secondo vettore è vicino all'autovettore $(1, \sqrt2, 1)$, con un angolo di circa $0.005$, e l'errore in $R$ è dell'ordine del quadrato di quell'angolo, come spiega la @sec:rayleigh.
:::

::: solution exr:sym-hessian
1. $H = \begin{bmatrix} 2 & 3 \\ 3 & 2 \end{bmatrix}$ ha determinante $-5$, quindi è indefinita e $(0, 0)$ è un punto di sella. Sulla retta $y = -x$ la funzione vale $-x^2$, mentre su $y = x$ vale $5x^2$.
2. $H = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$; il termine $x^4$ non aggiunge nulla alle derivate seconde in 0. $H$ è definita positiva, quindi $(0, 0)$ è un minimo locale.
3. $H = \begin{bmatrix} -2 & 1 \\ 1 & -2 \end{bmatrix}$ ha autovalori $-1$ e $-3$. È definita negativa, quindi $(0, 0)$ è un massimo locale.
:::

::: solution exr:sym-jacobi-rotation
1. $\tau = (3 - 4)/2 = -\tfrac12$ e $t = -1/(\tfrac12 + \sqrt{5}/2) = -(\sqrt5 - 1)/2 \approx -0.618$. Allora $c \approx 0.851$ e $s \approx -0.526$.
2. $J^{\mathsf T}AJ \approx \begin{bmatrix} 4.618 & 0 & 0.526 \\ 0 & 2.382 & 0.851 \\ 0.526 & 0.851 & 2 \end{bmatrix}$. Prima della rotazione, $\operatorname{off}(A)^2 = 2(1^2 + 1^2) = 4$. Dopo è $2(0.526^2 + 0.851^2) = 2(s^2 + c^2) = 2$, una diminuzione di $2a_{12}^2 = 2$.
3. È $-s \cdot a_{23} \approx 0.526$. La rotazione mescola le righe 1 e 2, e la riga 2 aveva l'elemento non nullo $a_{23} = 1$ nella colonna 3. Ecco perché il metodo richiede molte passate.
:::

::: solution exr:sym-cholesky-tridiagonal
1. Per l'@eq:pivot-minors i pivot sono $d_k = \det K_k / \det K_{k-1} = (k + 1)/k$, quindi $l_{kk} = \sqrt{d_k} = \sqrt{(k + 1)/k}$. Per induzione sulle colonne, la riga $k + 1$ di $L$ ha zeri prima della colonna $k$: gli elementi $a_{k+1,j}$ con $j < k$ sono 0 e le somme nel passo 5 dell'@alg:cholesky hanno termini nulli. Quindi $l_{k+1,k} = a_{k+1,k}/l_{kk} = -\sqrt{k/(k + 1)}$ e tutti gli altri elementi sotto la diagonale sono 0.
2. Il test costruisce $K_{100}$ e confronta ogni elemento di $L$ con la formula.

```go file=examples/A1/chol/chol_test.go region=k100
n := 100
a := make(Matrix, n)
for i := range a {
    a[i] = make([]float64, n)
    a[i][i] = 2
    if i > 0 {
        a[i][i-1], a[i-1][i] = -1, -1
    }
}
l, err := Cholesky(a)
if err != nil {
    t.Fatal(err)
}
for i := range l {
    k := float64(i + 1) // rows and columns count from 1 in the text
    for j := range l[i] {
        want := 0.0
        switch {
        case j == i:
            want = math.Sqrt((k + 1) / k)
        case j == i-1:
            want = -math.Sqrt((k - 1) / k)
        }
        if !near(l[i][j], want, 1e-14) {
            t.Fatalf("L[%d][%d] = %v, want %v", i, j, l[i][j], want)
        }
    }
}
```

Nella riga $i$ del programma, contata da 0, il testo ha $k = i + 1$ e l'elemento a sinistra della diagonale è $l_{k,k-1} = -\sqrt{(k - 1)/k}$. Il test passa: l'arrotondamento modifica questi elementi al massimo di poche unità nell'ultima cifra.
:::

::: solution exr:sym-ata
1. $\mathbf{x}^{\mathsf T}A^{\mathsf T}A\mathbf{x} = (A\mathbf{x}) \cdot (A\mathbf{x}) = |A\mathbf{x}|^2 \ge 0$ e $A^{\mathsf T}A$ è simmetrica.
2. L'energia $|A\mathbf{x}|^2$ è 0 esattamente quando $A\mathbf{x} = \mathbf{0}$. Quindi è positiva per ogni $\mathbf{x} \neq \mathbf{0}$ esattamente quando lo spazio nullo di $A$ è $\{\mathbf{0}\}$, cioè quando le colonne di $A$ sono linearmente indipendenti.
3. Per il punto 2 con $A^{\mathsf T}$ al posto di $A$, $AA^{\mathsf T}$ è definita positiva esattamente quando le righe di $A$ sono linearmente indipendenti. Entrambe sono definite positive solo quando il rango è $n$ e $m$ contemporaneamente, quindi solo quando $m = n$.
:::

::: solution exr:sym-sum-pd
1. $\mathbf{x}^{\mathsf T}(A + B)\mathbf{x} = \mathbf{x}^{\mathsf T}A\mathbf{x} + \mathbf{x}^{\mathsf T}B\mathbf{x} > 0$ per $\mathbf{x} \neq \mathbf{0}$.
2. $A^{-1}$ è simmetrica. Se $A = Q\Lambda Q^{\mathsf T}$, allora $A^{-1} = Q\Lambda^{-1}Q^{\mathsf T}$, con gli autovalori positivi $1/\lambda_k$.
3. $C^{\mathsf T}AC$ è simmetrica, e $\mathbf{x}^{\mathsf T}C^{\mathsf T}AC\mathbf{x} = (C\mathbf{x})^{\mathsf T}A(C\mathbf{x})$. Questa è positiva ogni volta che $C\mathbf{x} \neq \mathbf{0}$, quindi è positiva per ogni $\mathbf{x} \neq \mathbf{0}$ esattamente quando le colonne di $C$ sono linearmente indipendenti.
4. No: $AB = \begin{bmatrix} 2 & 1 \\ 4 & 4 \end{bmatrix}$ non è simmetrica, quindi non è definita positiva. I suoi autovalori $3 \pm \sqrt5$ sono però positivi. Questo accade sempre: sia $S$ la matrice definita positiva con $S^2 = A$ dell'@exr:sym-square-root. Allora $S^{-1}(AB)S = SBS$, che è definita positiva per il punto 3, quindi $AB$ ha gli autovalori positivi di $SBS$.
:::

::: solution exr:sym-square-root
Esistenza: se $A = Q\Lambda Q^{\mathsf T}$, allora $B = Q\sqrt\Lambda Q^{\mathsf T}$ è semidefinita positiva e $B^2 = A$.

Unicità: sia $C$ semidefinita positiva con $C^2 = A$, e scrivi $C = \sum_k \mu_k\mathbf{p}_k\mathbf{p}_k^{\mathsf T}$ con $\mu_k \ge 0$. Allora $A\mathbf{p}_k = C^2\mathbf{p}_k = \mu_k^2\mathbf{p}_k$. Quindi ogni $\mathbf{p}_k$ appartiene all'autospazio di $A$ relativo a $\lambda = \mu_k^2$, e $C\mathbf{p}_k = \sqrt\lambda\,\mathbf{p}_k$, perché $\mu_k \ge 0$. I vettori $\mathbf{p}_k$ in un autospazio di $A$ lo generano, poiché sono ortonormali e gli autospazi di $A$ danno tutto $\mathbb{R}^n$. Quindi su ogni autospazio di $A$ relativo a $\lambda$, la matrice $C$ moltiplica per $\sqrt\lambda$. Lo stesso vale per $B$, quindi $B$ e $C$ coincidono su una base di $\mathbb{R}^n$, e $B = C$.
:::

::: solution exr:sym-courant-fischer
Sia $V$ di dimensione $k$ e sia $W$ il sottospazio generato da $\mathbf{q}_k, \dots, \mathbf{q}_n$, di dimensione $n - k + 1$. Le dimensioni danno $n + 1$, quindi $V \cap W$ contiene un vettore $\mathbf{x} \neq \mathbf{0}$. Nella base di autovettori, $\mathbf{x} = c_k\mathbf{q}_k + \dots + c_n\mathbf{q}_n$, e
$$ R(\mathbf{x}) = \frac{\lambda_kc_k^2 + \dots + \lambda_nc_n^2}{c_k^2 + \dots + c_n^2} \le \lambda_k . $$
Quindi il minimo di $R$ su $V$ è al massimo $\lambda_k$. Per $V$ uguale al sottospazio generato da $\mathbf{q}_1, \dots, \mathbf{q}_k$, lo stesso calcolo dà $R(\mathbf{x}) \ge \lambda_k$ su $V$, con uguaglianza in $\mathbf{q}_k$. Quindi il massimo su tutte le $V$ è $\lambda_k$.

Per la perturbazione, sia $\rho$ il più grande $|\lambda|$ di $E$. Per il @thm:rayleigh, $|\mathbf{x}^{\mathsf T}E\mathbf{x}| \le \rho\,\mathbf{x}^{\mathsf T}\mathbf{x}$, quindi il quoziente di Rayleigh di $A + E$ è al massimo quello di $A$ più $\rho$ in ogni $\mathbf{x}$. Si prende il minimo su $V$ e poi il massimo su $V$: $\lambda_k(A + E) \le \lambda_k(A) + \rho$. Lo stesso ragionamento con $A = (A + E) + (-E)$ dà $\lambda_k(A) \le \lambda_k(A + E) + \rho$.
:::

::: solution exr:sym-sylvester-semidefinite
1. Sia $P$ la matrice $n \times k$ con colonne $\mathbf{e}_{i_1}, \dots, \mathbf{e}_{i_k}$. La sottomatrice è $P^{\mathsf T}AP$, e $\mathbf{y}^{\mathsf T}P^{\mathsf T}AP\mathbf{y} = (P\mathbf{y})^{\mathsf T}A(P\mathbf{y}) \ge 0$. Quindi la sottomatrice è semidefinita positiva, i suoi autovalori sono almeno 0 e il suo determinante, cioè il loro prodotto, è almeno 0.
2. $A = \begin{bmatrix} 0 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & -1 \end{bmatrix}$ ha minori principali di guida $0, 0, 0$, e $\mathbf{e}_3$ ha energia $-1$. Il minore principale di righe e colonne 3 è $-1$.
3. Supponiamo che tutti i minori principali siano almeno 0. Allora ogni $E_k \ge 0$, quindi $\det(tI + A) \ge t^n > 0$ per ogni $t > 0$. Se $A$ avesse un autovalore $\lambda < 0$, allora $t = -\lambda > 0$ darebbe $\det(tI + A) = \det(A - \lambda I) = 0$. Quindi tutti gli autovalori sono almeno 0 e $A$ è semidefinita positiva.
:::

::: hint exr:sym-real-condition
Trova gli autovettori per $1 + \sqrt{ab}$ e $1 - \sqrt{ab}$ e calcola il loro prodotto scalare. Tratta a parte i casi $ab = 0$.
:::

::: hint exr:sym-five-tests
Guarda gli elementi di $A$: l'elemento $(i, j)$ è il minore tra $i$ e $j$. Prova una $R$ triangolare con tutti i suoi elementi non nulli uguali a 1.
:::

::: hint exr:sym-skew
Confronta $z = \bar{\mathbf{x}}^{\mathsf T}A\mathbf{x}$ con il suo coniugato, come nella dimostrazione del punto 1 del @thm:symmetric-real-eigenvalues.
:::

::: hint exr:sym-jacobi-rotation
Solo le righe e le colonne 1 e 2 cambiano. La colonna 3 di $AJ$ è la colonna 3 di $A$, e poi la riga 1 di $J^{\mathsf T}(AJ)$ è $c$ volte la riga 1 meno $s$ volte la riga 2.
:::

::: hint exr:sym-cholesky-tridiagonal
Per il punto 1, dimostra per induzione su $j$ che la colonna $j$ di $L$ ha elementi non nulli solo nelle righe $j$ e $j + 1$. Per il punto 2, il pacchetto ha già una funzione `near` per il confronto.
:::

::: hint exr:sym-ata
L'energia di $A^{\mathsf T}A$ in $\mathbf{x}$ è il quadrato della lunghezza di un vettore.
:::

::: hint exr:sym-sum-pd
Per il punto 4, calcola il prodotto e guarda la sua trasposta.
:::

::: hint exr:sym-square-root
Scrivi una seconda radice come $C = \sum_k \mu_k\mathbf{p}_k\mathbf{p}_k^{\mathsf T}$ e chiediti come agisce $A = C^2$ su ciascun $\mathbf{p}_k$.
:::

::: hint exr:sym-courant-fischer
Un sottospazio di dimensione $k$ e un sottospazio di dimensione $n - k + 1$ in $\mathbb{R}^n$ hanno sempre in comune un vettore non nullo. Scegli il secondo come sottospazio generato dagli ultimi $n - k + 1$ autovettori.
:::

::: hint exr:sym-sylvester-semidefinite
Per il punto 1, una sottomatrice principale è $P^{\mathsf T}AP$ con $P$ matrice le cui colonne sono alcuni degli $\mathbf{e}_i$. Per il punto 3, un autovalore $\lambda < 0$ di $A$ rende nullo $\det(tI + A)$ per un $t$ positivo.
:::
