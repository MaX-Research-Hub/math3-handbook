---
title: Sistemi lineari e l'equazione di Ljapunov
source: content/N4-ordinary-differential-equations/10-lyapunov/04-lyap-linear.md
source_hash: "c049ae7b"
translator: agent
reviewed_by: ""
---

Prendiamo $\mathbf{x}' = A\mathbf{x}$ con
$$ A = \begin{pmatrix} 0 & 1 \\ -2 & -3 \end{pmatrix} , $$
i cui autovalori sono $-1$ e $-2$. Ogni soluzione tende a $\mathbf{0}$, quindi dovrebbe esistere una funzione di Ljapunov. Il primo tentativo è $V = \lVert \mathbf{x} \rVert^2$, con $\dot V = 2 \mathbf{x} \cdot A\mathbf{x} = -2 x_1 x_2 - 6 x_2^2$. In $\mathbf{x} = (1, -0.2)$ si ottiene $0.16 > 0$: la soluzione per questo punto si allontana da $\mathbf{0}$ per un momento. Quindi la norma euclidea non è una funzione di Ljapunov, e serve una forma quadratica adatta ad $A$. Questa sezione mostra che una forma di questo tipo esiste esattamente quando tutti gli autovalori di $A$ hanno parte reale negativa, e come calcolarla.

## L'equazione di Ljapunov

Sia $P$ una [[symmetric-matrix|matrice simmetrica]] reale e $V(\mathbf{x}) = \mathbf{x}^{\mathsf T} P \mathbf{x}$. Lungo le soluzioni di $\mathbf{x}' = A\mathbf{x}$,
$$ \dot V(\mathbf{x}) = (A\mathbf{x})^{\mathsf T} P \mathbf{x} + \mathbf{x}^{\mathsf T} P A \mathbf{x} = \mathbf{x}^{\mathsf T} \big( A^{\mathsf T} P + P A \big) \mathbf{x} . $$
Quindi $V$ è una funzione di Ljapunov stretta in $\mathbf{0}$ su $\mathbb{R}^n$ quando $P$ è [[positive-definite|definita positiva]] e $A^{\mathsf T} P + PA$ è definita negativa. Questo ci porta a imporre il membro di destra. Per una matrice simmetrica $Q$ di tipo $n \times n$, l'equazione lineare
$$ A^{\mathsf T} P + P A = -Q $$ {#eq:lyap-equation}
nella matrice incognita $P$ è l'**equazione di Ljapunov** di $A$ e $Q$. Se $P$ la risolve, la risolve anche $P^{\mathsf T}$, poiché $Q$ è simmetrica.

::: example ex:lyap-equation-2x2 (Risoluzione dell'equazione a mano)
Per la matrice $A$ sopra e $Q = I$, poniamo $P = \begin{pmatrix} a & b \\ b & c \end{pmatrix}$. Allora
$$ A^{\mathsf T} P = \begin{pmatrix} -2b & -2c \\ a - 3b & b - 3c \end{pmatrix} , $$
e $PA$ è la sua trasposta. I tre elementi dell'@eq:lyap-equation sulla diagonale e sopra di essa sono
$$ -4b = -1 , \qquad a - 3b - 2c = 0 , \qquad 2b - 6c = -1 . $$
Quindi $b = \frac14$, $c = \frac14$ e $a = \frac54$. I minori principali $\frac54$ e $\frac54 \cdot \frac14 - \frac1{16} = \frac14$ sono positivi, quindi $P$ è definita positiva per il @thm:positive-definite-tests. Il pannello sinistro della @fig:lyap-quadratic mostra le ellissi $\mathbf{x}^{\mathsf T} P \mathbf{x} = c$, attraversate verso l'interno dalle orbite.
:::

::: theorem thm:lyap-equation (L'equazione di Ljapunov)
Sia $A$ una matrice reale $n \times n$. Le seguenti condizioni sono equivalenti.

1. Ogni autovalore di $A$ ha parte reale negativa.
2. Per ogni $Q$ simmetrica definita positiva, l'equazione @eq:lyap-equation ha una e una sola soluzione $P$, e $P$ è simmetrica e definita positiva.
3. Per qualche $Q$ simmetrica definita positiva, l'equazione @eq:lyap-equation ha una soluzione $P$ simmetrica definita positiva.

Quando valgono, la soluzione è
$$ P = \int_0^\infty e^{tA^{\mathsf T}} Q \, e^{tA} \, dt . $$ {#eq:lyap-integral}
:::

::: proof
Idea: sotto la condizione 1 l'integrale converge e risolve l'equazione; viceversa, un autovettore trasforma l'equazione in una condizione di segno sull'autovalore corrispondente.

Dalla 1 alla 2. Scegliamo $\alpha > 0$ tale che ogni autovalore di $A$ abbia parte reale minore di $-\alpha$. La matrice $B = A + \alpha I$ ha autovalori $\lambda + \alpha$, tutti con parte reale negativa, quindi $e^{tB} \to 0$ per $t \to \infty$ per il @cor:jor-stability. Una funzione continua su $[0, \infty)$ che tende a $0$ è limitata, quindi $\lVert e^{tB} \rVert \le M$ per ogni $t \ge 0$. Poiché $A$ e $\alpha I$ commutano, $e^{tA} = e^{-\alpha t} e^{tB}$ per il @lem:lsys-exp-commute, e $\lVert e^{tA} \rVert \le M e^{-\alpha t}$. La stessa stima vale per $e^{tA^{\mathsf T}} = (e^{tA})^{\mathsf T}$. Quindi la funzione integranda dell'@eq:lyap-integral è limitata da $M^2 \lVert Q \rVert e^{-2\alpha t}$, e l'integrale converge.

La matrice $P$ è simmetrica, poiché lo è la funzione integranda. Per $\mathbf{x} \ne \mathbf{0}$,
$$ \mathbf{x}^{\mathsf T} P \mathbf{x} = \int_0^\infty (e^{tA}\mathbf{x})^{\mathsf T} Q (e^{tA}\mathbf{x}) \, dt > 0 , $$
poiché la funzione integranda è continua, mai negativa e positiva in $t = 0$. Quindi $P$ è definita positiva. Per la @prop:lsys-exp-derivative e la regola del prodotto,
$$ \frac{d}{dt} \Big( e^{tA^{\mathsf T}} Q e^{tA} \Big) = A^{\mathsf T} \big( e^{tA^{\mathsf T}} Q e^{tA} \big) + \big( e^{tA^{\mathsf T}} Q e^{tA} \big) A . $$
Integriamo da $0$ a $T$ e facciamo tendere $T \to \infty$. Il membro di sinistra dà $e^{TA^{\mathsf T}} Q e^{TA} - Q \to -Q$, e quello di destra dà $A^{\mathsf T} P + PA$. Quindi $P$ risolve l'@eq:lyap-equation.

Per l'unicità, sia $X$ una soluzione di $A^{\mathsf T} X + XA = 0$. Allora $\frac{d}{dt} \big( e^{tA^{\mathsf T}} X e^{tA} \big) = e^{tA^{\mathsf T}} (A^{\mathsf T} X + XA) e^{tA} = 0$, quindi $e^{tA^{\mathsf T}} X e^{tA} = X$ per ogni $t$. Il membro di sinistra tende a $0$, quindi $X = 0$. La differenza di due soluzioni dell'@eq:lyap-equation è una $X$ di questo tipo.

Dalla 2 alla 3. Prendiamo $Q = I$.

Dalla 3 alla 1. Sia $\lambda \in \mathbb{C}$ un autovalore di $A$ con autovettore $\mathbf{v} \in \mathbb{C}^n$, e poniamo $\mathbf{v}^* = \overline{\mathbf{v}}^{\mathsf T}$. Poiché $A$ è reale, $\mathbf{v}^* A^{\mathsf T} = (A\mathbf{v})^* = \overline{\lambda} \mathbf{v}^*$. Moltiplichiamo l'@eq:lyap-equation a sinistra per $\mathbf{v}^*$ e a destra per $\mathbf{v}$:
$$ (\overline{\lambda} + \lambda) \, \mathbf{v}^* P \mathbf{v} = -\mathbf{v}^* Q \mathbf{v} . $$
Con $\mathbf{v} = \mathbf{a} + i\mathbf{b}$ per $\mathbf{a}$, $\mathbf{b}$ reali, una $P$ simmetrica reale dà $\mathbf{v}^* P \mathbf{v} = \mathbf{a}^{\mathsf T} P \mathbf{a} + \mathbf{b}^{\mathsf T} P \mathbf{b}$, che è positivo poiché $\mathbf{v} \ne \mathbf{0}$. Lo stesso vale per $Q$. Quindi $2 \operatorname{Re} \lambda = -\mathbf{v}^* Q \mathbf{v} / \mathbf{v}^* P \mathbf{v} < 0$.
:::

Il passo dalla 3 alla 1 dice di più: una singola $P$ definita positiva con $A^{\mathsf T} P + PA$ definita negativa certifica che tutti gli autovalori stanno nel semipiano sinistro, senza calcolarli. Per una matrice con un autovalore di parte reale positiva l'equazione può comunque avere una soluzione, ma non è definita positiva. Per il punto di sella $A = \operatorname{diag}(2, -1)$ e $Q = I$, la soluzione è $P = \operatorname{diag}(-\frac14, \frac12)$. Per un centro la soluzione non è unica: quando $A$ ha autovalori $\pm i\omega$, il membro di sinistra dell'@eq:lyap-equation si annulla per un certo $P \ne 0$ (@exr:lyap-sylvester).

## Ancora la linearizzazione

L'equazione di Ljapunov dà una seconda dimostrazione del teorema del Capitolo 9 sugli equilibri attrattivi, con una funzione di Ljapunov esplicita. Indichiamo con $\lVert P \rVert$ la [[operator-norm|norma operatoriale]].

::: corollary cor:lyap-linearization (Una funzione di Ljapunov quadratica dalla linearizzazione)
Sia $\mathbf{f}$ di classe $C^1$ sull'insieme aperto $W \subseteq \mathbb{R}^n$, sia $\mathbf{p} \in W$ un equilibrio e supponiamo che ogni autovalore di $A = D\mathbf{f}(\mathbf{p})$ abbia parte reale negativa. Sia $P$ una soluzione di $A^{\mathsf T} P + PA = -I$. Allora $V(\mathbf{x}) = (\mathbf{x} - \mathbf{p})^{\mathsf T} P (\mathbf{x} - \mathbf{p})$ è una funzione di Ljapunov stretta per $\mathbf{f}$ su una certa palla $B_\rho$ attorno a $\mathbf{p}$, e $\mathbf{p}$ è asintoticamente stabile.
:::

::: proof
Per il @thm:lyap-equation, $P$ è simmetrica e definita positiva, quindi $V$ soddisfa la condizione 1 della @def:lyap-function su tutto $\mathbb{R}^n$. Poniamo $\mathbf{y} = \mathbf{x} - \mathbf{p}$ e $\mathbf{f}(\mathbf{x}) = A\mathbf{y} + \mathbf{g}(\mathbf{x})$. Poiché $\mathbf{f}(\mathbf{p}) = \mathbf{0}$,
$$ \mathbf{g}(\mathbf{x}) = \int_0^1 \big( D\mathbf{f}(\mathbf{p} + s\mathbf{y}) - A \big) \mathbf{y} \, ds , $$
quindi $\lVert \mathbf{g}(\mathbf{x}) \rVert \le \omega(r) \lVert \mathbf{y} \rVert$ per $\lVert \mathbf{y} \rVert \le r$ e per ogni $r > 0$ con $\overline{B}_r \subseteq W$, dove $\omega(r)$ è il valore massimo di $\lVert D\mathbf{f}(\mathbf{z}) - A \rVert$ su $\overline{B}_r$. Poiché $D\mathbf{f}$ è continua, $\omega(r) \to 0$ per $r \to 0$. Ora $\nabla V(\mathbf{x}) = 2P\mathbf{y}$, e
$$ \dot V(\mathbf{x}) = 2 \mathbf{y}^{\mathsf T} P A \mathbf{y} + 2 \mathbf{y}^{\mathsf T} P \mathbf{g}(\mathbf{x}) = -\lVert \mathbf{y} \rVert^2 + 2 \mathbf{y}^{\mathsf T} P \mathbf{g}(\mathbf{x}) \le \big( -1 + 2 \lVert P \rVert \omega(r) \big) \lVert \mathbf{y} \rVert^2 , $$
dove $2 \mathbf{y}^{\mathsf T} P A \mathbf{y} = \mathbf{y}^{\mathsf T} (A^{\mathsf T} P + PA) \mathbf{y}$. Scegliamo $\rho > 0$ con $\overline{B}_\rho \subseteq W$ e $\omega(\rho) < 1 / (4 \lVert P \rVert)$. Allora $\dot V \le -\frac12 \lVert \mathbf{y} \rVert^2 < 0$ su $B_\rho$ escluso $\mathbf{p}$, e si applica il @thm:lyap-asymptotic.
:::

::: lean cor:lyap-linearization
:::

Il corollario dà più del teorema del Capitolo 9: dà il tasso di decadimento (@exr:lyap-exponential), e con la @prop:lyap-sublevel dà una regione del bacino di attrazione.

::: example ex:lyap-pendulum-quadratic (Il pendolo smorzato)
Per $x_1' = x_2$, $x_2' = -\sin x_1 - \frac12 x_2$ la linearizzazione in $\mathbf{0}$ è $A = \begin{pmatrix} 0 & 1 \\ -1 & -\frac12 \end{pmatrix}$, con autovalori $(-1 \pm i\sqrt{15})/4$. Il metodo dell'@ex:lyap-equation-2x2 dà
$$ P = \begin{pmatrix} 9/4 & 1/2 \\ 1/2 & 2 \end{pmatrix} . $$
La derivata di $V = \mathbf{x}^{\mathsf T} P \mathbf{x}$ lungo il campo non lineare è $2 \mathbf{x}^{\mathsf T} P \mathbf{f}(\mathbf{x})$. Un programma trova che è negativa sulle ellissi $V = c$ per $0 < c < c_1 \approx 9.28$, e che si annulla in un punto dell'ellisse $V = c_1$. Per la @prop:lyap-sublevel, con $U = \{ V < c_1 \}$, ogni ellisse chiusa $V \le c$ con $c < c_1$ sta nel bacino di attrazione di $\mathbf{0}$. Il pannello destro della @fig:lyap-quadratic lo mostra. Il programma campiona $2000$ livelli e $720$ angoli, quindi si tratta di un calcolo e non di una dimostrazione. L'@exr:lyap-pendulum-level chiede una dimostrazione per un $c$ più piccolo.
:::

::: figure fig:lyap-quadratic {fig=n4-lyap-quadratic width=1.0}
Funzioni di Ljapunov quadratiche dall'@eq:lyap-equation con $Q = I$. A sinistra: $A = \begin{pmatrix} 0 & 1 \\ -2 & -3 \end{pmatrix}$ e le ellissi $\mathbf{x}^{\mathsf T} P \mathbf{x} = c$ per $c = 0.25$, $0.5$, $1$ e $1.5$, attraversate verso l'interno dalle orbite di $\mathbf{x}' = A\mathbf{x}$. A destra: il pendolo smorzato dell'@ex:lyap-pendulum-quadratic. Il suo $\dot V$ è negativo sulle ellissi con $c < c_1 \approx 9.28$ e si annulla nel punto segnato dell'ellisse $c = c_1$ (in colore).
:::

## Risolvere l'equazione con un programma

L'equazione @eq:lyap-equation è lineare negli $n^2$ elementi di $P$. Il suo elemento $(i, j)$ è
$$ \sum_{k=1}^n \big( a_{ki} \, p_{kj} + p_{ik} \, a_{kj} \big) = -q_{ij} . $$
Per $n = 2$ o $n = 3$ si tratta di un sistema di $4$ o $9$ equazioni, che l'[[gaussian-elimination|eliminazione di Gauss]] risolve.

::: algorithm alg:lyap-solve (L'equazione di Ljapunov come sistema lineare)
1. ingressi: una matrice reale $A$ e una matrice simmetrica $Q$, entrambe $n \times n$
2. numera le incognite $p_{kj}$ come $kn + j$, con $k, j$ da $0$ a $n - 1$
3. per ogni coppia $(i, j)$, scrivi l'equazione dell'elemento $(i, j)$ come riga $in + j$ di una matrice $n^2 \times (n^2 + 1)$. Per ogni $k$ aggiungi $a_{ki}$ nella colonna $kn + j$ e $a_{kj}$ nella colonna $in + k$, e poni $-q_{ij}$ nell'ultima colonna
4. risolvi con l'eliminazione di Gauss con [[partial-pivoting|pivoting parziale]]; se un pivot è minore di $10^{-12}$ volte il coefficiente più grande, segnala che l'equazione non ha soluzione unica
5. restituisci $P$ con gli elementi $(p_{ij} + p_{ji})/2$
6. verifica se $P$ è definita positiva con la [[cholesky-factorization|fattorizzazione di Cholesky]] (@thm:cholesky): esiste con pivot positivi esattamente quando $P$ è definita positiva
:::

Il pacchetto Go `lyapunov` ha i passi da 2 a 5 in `Solve` e il passo 6 in `PosDef`. I passi 2 e 3 sono queste righe.

```go file=examples/N4/lyapunov/lyapunov.go region=lyap-solve
m := n * n
M := make([][]float64, m)
for i := 0; i < n; i++ {
    for j := 0; j < n; j++ {
        // equation (i, j): sum_k A[k][i] P[k][j] + P[i][k] A[k][j] = -Q[i][j]
        row := make([]float64, m+1)
        for k := 0; k < n; k++ {
            row[k*n+j] += A[k][i]
            row[i*n+k] += A[k][j]
        }
        row[m] = -Q[i][j]
        M[i*n+j] = row
    }
}
```

I test verificano `Solve` rispetto all'@ex:lyap-equation-2x2 e rispetto al pendolo dell'@ex:lyap-pendulum-quadratic. Usano anche la matrice $\begin{pmatrix} -1 & 2 & 0 \\ 0 & -1 & 2 \\ 0 & 0 & -1 \end{pmatrix}$, dove la soluzione è $P = \begin{pmatrix} \frac12 & \frac12 & \frac12 \\ \frac12 & \frac32 & 2 \\ \frac12 & 2 & \frac92 \end{pmatrix}$ e il residuo è inferiore a $10^{-12}$. Per il punto di sella $\operatorname{diag}(2, -1)$ verificano che $P$ non è definita positiva, e per il centro con autovalori $\pm i$ che il metodo segnala un sistema singolare.

::: check chk:lyap-linear
1. Risolvi $A^{\mathsf T} P + PA = -I$ con $A = \operatorname{diag}(-1, -3)$.
2. Per quali valori reali di $a$ la matrice $A = \begin{pmatrix} a & 1 \\ 0 & -1 \end{pmatrix}$ dà una soluzione definita positiva di $A^{\mathsf T} P + PA = -I$?
3. Perché la soluzione dell'@eq:lyap-equation è simmetrica quando è unica?
:::
