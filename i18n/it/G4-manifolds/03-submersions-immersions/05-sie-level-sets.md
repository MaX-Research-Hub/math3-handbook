---
title: Valori regolari e insiemi di livello
source: content/G4-manifolds/03-submersions-immersions/05-sie-level-sets.md
source_hash: "ae03eb25"
translator: agent
reviewed_by: ""
---

N2 ha dimostrato che un insieme di livello $\mathbf{G} = \mathbf{c}$ di un'applicazione liscia su $\mathbb{R}^m$ è una superficie liscia vicino a ogni punto regolare (@def:regular-value, @prop:tangent-space-kernel). Questa sezione dimostra lo stesso risultato per applicazioni lisce tra varietà, con la conclusione che l'insieme di livello è una sottovarietà regolare. È la fonte principale di esempi: le sfere, i gruppi ortogonali e il gruppo lineare speciale ne vengono tutti in poche righe.

## Punti critici e valori regolari

::: definition def:sie-critical-point (Punti critici e valori critici)
Sia $F \colon M \to N$ un'applicazione liscia. Un punto $p \in M$ è un **punto critico di un'applicazione liscia** $F$ quando $dF_p \colon T_pM \to T_{F(p)}N$ non è suriettiva, e un punto regolare di $F$ quando $dF_p$ è suriettiva. Un punto $c \in N$ è un **valore critico di un'applicazione liscia** $F$ quando l'insieme di livello $F^{-1}(c)$ contiene un punto critico.
:::

::: lean def:sie-critical-point
:::

::: definition def:sie-regular-value (Valore regolare)
Un punto $c \in N$ è un **valore regolare di un'applicazione liscia** $F \colon M \to N$ quando ogni punto di $F^{-1}(c)$ è un punto regolare di $F$. Un insieme di livello $F^{-1}(c)$ di un valore regolare è un **insieme di livello regolare**.
:::

::: lean def:sie-regular-value
:::

Quindi $F$ è una submersione esattamente quando ogni punto di $M$ è un punto regolare. Un punto $c$ fuori dall'immagine $F(M)$ è un valore regolare, poiché la condizione su $F^{-1}(c) = \varnothing$ è vuota. Se $\dim M < \dim N$, allora nessuna $dF_p$ è suriettiva, quindi ogni punto di $M$ è critico, e i valori regolari sono i punti fuori da $F(M)$. Per una funzione $f \colon M \to \mathbb{R}$, il punto $p$ è critico esattamente quando $df_p = 0$, perché un'applicazione lineare in $\mathbb{R}$ è suriettiva a meno che non sia nulla. Sul toro in piedi dell'@ex:sie-torus-height, l'altezza ha quattro punti critici, e i suoi valori critici sono $3, 1, -1, -3$.

## Il teorema dell'insieme di livello regolare

::: theorem thm:sie-regular-level-set (Insiemi di livello regolari) {lean="none: the proof needs the inverse function theorem for manifolds, which Mathlib does not have"}
Sia $F \colon M \to N$ un'applicazione liscia, con $m = \dim M$ e $n = \dim N$, e sia $c \in N$ un valore regolare di $F$ con $F^{-1}(c) \ne \varnothing$. Allora $S = F^{-1}(c)$ è una sottovarietà regolare chiusa di $M$ di dimensione $m - n$, e per ogni $p \in S$
$$ T_pS = \ker dF_p . $$ {#eq:sie-kernel}
:::

::: proof
L'insieme $S$ è chiuso, come controimmagine di un punto con un'applicazione continua.

Sia $W$ l'insieme dei punti regolari di $F$, dove il rango di $F$ è $n$. È aperto: per la @prop:sie-rank-semicontinuous il rango è almeno $n$ vicino a ogni punto di $W$, ed è al più $n$. Quindi $F|_W$ è una submersione, e $S \subseteq W$. Sia $p \in S$. Per il @cor:sie-local-forms esistono carte $(U, \varphi)$ in $p$ e $(V, \psi)$ in $c$, con $U \subseteq W$ e $F(U) \subseteq V$, in cui $\psi \circ F \circ \varphi^{-1}(x^1, \dots, x^m) = (x^1, \dots, x^n)$. Dopo aver sottratto la costante $\psi(c)$ da $\psi$ e il punto $(\psi(c), \mathbf{0})$ da $\varphi$, possiamo assumere $\psi(c) = \mathbf{0}$. Allora
$$ \varphi(U \cap S) = \{ \mathbf{x} \in \varphi(U) : x^1 = \dots = x^n = 0 \} . $$
Dopo aver spostato le prime $n$ coordinate in fondo, questa è una carta adattata per $S$ di dimensione $m - n$. Per il @thm:sie-slice-chart, $S$ è una sottovarietà regolare di dimensione $m - n$.

L'applicazione $F \circ \iota \colon S \to N$ è costante, quindi per la regola della catena $dF_p \circ d\iota_p = 0$, e $T_pS \subseteq \ker dF_p$. L'applicazione $dF_p$ è suriettiva su $T_cN$, di dimensione $n$, quindi il suo nucleo ha dimensione $m - n = \dim T_pS$. I due spazi sono quindi uguali.
:::

La dimostrazione usa solo i punti regolari vicino a $S$. Lo stesso risultato vale se $F^{-1}(c)$ viene sostituito dalla sua intersezione con un insieme aperto su cui ogni punto dell'insieme di livello è regolare.

La sfera è il primo esempio. La funzione $f(\mathbf{x}) = \lVert \mathbf{x} \rVert^2$ su $\mathbb{R}^{n+1}$ ha differenziale $df_{\mathbf{x}}(\mathbf{v}) = 2\, \mathbf{x} \cdot \mathbf{v}$, che è suriettiva su $\mathbb{R}$ per $\mathbf{x} \ne \mathbf{0}$. Quindi $1$ è un valore regolare, e $S^n = f^{-1}(1)$ è una sottovarietà regolare chiusa di dimensione $n$ con $T_{\mathbf{p}} S^n = \mathbf{p}^\perp$. Per il @thm:sie-slice-chart la struttura è unica, quindi è la struttura del @thm:smf-sphere, come la @sec:sie-submanifolds ha già mostrato con i grafici.

## Un cono

Sia $g(x, y, z) = x^2 + y^2 - z^2$ su $\mathbb{R}^3$. Il suo differenziale ha matrice $(2x, 2y, -2z)$, che è nulla solo nell'origine. Quindi l'unico punto critico è $\mathbf{0}$, e l'unico valore critico è $g(\mathbf{0}) = 0$. La @fig:sie-level-sets disegna tre insiemi di livello.

::: figure fig:sie-level-sets {fig=g4-sie-level-sets width=1.0}
Insiemi di livello di $g(x, y, z) = x^2 + y^2 - z^2$. (a) L'insieme di livello regolare $g = 1$, un iperboloide a una falda. (b) L'insieme di livello regolare $g = -1$, un iperboloide a due falde. (c) L'insieme di livello $g = 0$ del valore critico, un cono doppio, con il punto critico nel vertice.
:::

Per $c \ne 0$ l'insieme di livello $g^{-1}(c)$ è una superficie regolare, per il @thm:sie-regular-level-set. Il cono $C = g^{-1}(0)$ non è una sottovarietà regolare di nessuna dimensione vicino a $\mathbf{0}$. Supponi che lo fosse, di dimensione $k$. Per ogni angolo $u$ la retta $t \mapsto t(\cos u, \sin u, 1)$ è una curva liscia in $\mathbb{R}^3$ a valori in $C$. Per la @prop:sie-tangent-subspace la sua velocità $(\cos u, \sin u, 1)$ appartiene a $T_{\mathbf{0}}C$. Questi vettori generano $\mathbb{R}^3$, quindi $k = 3$. Una sottovarietà regolare di codimensione $0$ è aperta, poiché in una carta adattata riempie il dominio della carta. Ma $C$ non contiene alcuna palla aperta. Quindi $C$ non è una sottovarietà regolare.

Il teorema fornisce una condizione sufficiente, non necessaria. La funzione $h(x, y) = y^2$ su $\mathbb{R}^2$ ha il valore critico $0$, e ogni punto di $h^{-1}(0)$ è critico, ma $h^{-1}(0)$ è l'asse $x$, una sottovarietà regolare.

## Gruppi di matrici

Sia $M(n, \mathbb{R})$ lo spazio delle matrici reali $n \times n$, uno spazio vettoriale di dimensione $n^2$, e sia $\mathrm{Sym}(n)$ il sottospazio delle matrici simmetriche, di dimensione $n(n+1)/2$. Il gruppo ortogonale $O(n)$ è l'insieme delle matrici $A$ con $A^{\mathsf{T}} A = I$.

::: proposition prop:sie-orthogonal-group (Il gruppo ortogonale) {lean="none: the proof needs the theorem on regular level sets, which this library has not stated yet"}
Il gruppo ortogonale $O(n)$ è una sottovarietà regolare compatta di $M(n, \mathbb{R})$ di dimensione $n(n-1)/2$. Il suo spazio tangente in $I$ è lo spazio delle matrici antisimmetriche, $T_I O(n) = \{ B : B^{\mathsf{T}} = -B \}$.
:::

::: proof
Sia $F \colon M(n, \mathbb{R}) \to \mathrm{Sym}(n)$, $F(A) = A^{\mathsf{T}} A$. I suoi valori sono simmetrici, e $O(n) = F^{-1}(I)$. Per una matrice $B$,
$$ dF_A(B) = \frac{d}{dt}\Big|_{t=0} (A + tB)^{\mathsf{T}} (A + tB) = B^{\mathsf{T}} A + A^{\mathsf{T}} B . $$
Sia $A \in O(n)$ e $C \in \mathrm{Sym}(n)$, e poni $B = AC/2$. Allora $B^{\mathsf{T}} A + A^{\mathsf{T}} B = C^{\mathsf{T}} A^{\mathsf{T}} A/2 + A^{\mathsf{T}} A C/2 = C$. Quindi $dF_A$ è suriettiva, e $I$ è un valore regolare di $F$. Per il @thm:sie-regular-level-set, $O(n)$ è una sottovarietà regolare chiusa di dimensione $n^2 - n(n+1)/2 = n(n-1)/2$, e $T_I O(n) = \ker dF_I = \{ B : B^{\mathsf{T}} + B = 0 \}$. Le colonne di $A \in O(n)$ sono versori, quindi gli elementi di $A$ appartengono a $[-1, 1]$, e $O(n)$ è limitato. Chiuso e limitato in $\mathbb{R}^{n^2}$, è compatto.
:::

Per $n = 2$ la dimensione è $1$. Le matrici di $O(2)$ sono le rotazioni $\begin{pmatrix} \cos t & -\sin t \\ \sin t & \cos t \end{pmatrix}$ e le riflessioni $\begin{pmatrix} \cos t & \sin t \\ \sin t & -\cos t \end{pmatrix}$, due circonferenze. Il vettore tangente in $I$ della curva delle rotazioni è $\begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$, una matrice antisimmetrica. La @fig:sie-orthogonal le disegna.

::: figure fig:sie-orthogonal {fig=g4-sie-orthogonal width=1.0}
Il gruppo ortogonale $O(2)$. (a) La sua immagine con $A \mapsto (a_{11}, a_{21}, \det A)$: le rotazioni formano la circonferenza ad altezza $1$ e le riflessioni la circonferenza ad altezza $-1$, con l'identità $I$ e il suo vettore tangente antisimmetrico. (b) Una matrice di $O(2)$ ha una prima colonna unitaria $\mathbf{a}_1$ e uno dei due versori ortogonali ad essa come seconda colonna.
:::

Il determinante di una matrice in $O(n)$ è $\pm 1$. Quindi il gruppo ortogonale speciale $SO(n) = \{ A \in O(n) : \det A = 1 \}$ è aperto e chiuso in $O(n)$, ed è una sottovarietà regolare di $M(n, \mathbb{R})$ della stessa dimensione, con lo stesso spazio tangente in $I$.

::: proposition prop:sie-so3 (Le due strutture sul gruppo delle rotazioni coincidono) {lean="none: the statement uses the Cayley atlas of the rotation group, which this library has not defined yet"}
La struttura liscia di $SO(3)$ data dalle carte di Cayley del @thm:smf-so3 è la struttura di sottovarietà regolare di $M(3, \mathbb{R}) = \mathbb{R}^9$. Quindi coincide con la struttura della @prop:sie-orthogonal-group, di dimensione $3$.
:::

::: proof
L'inversa della carta di Cayley, $\mathbf{w} \mapsto (I - \hat{\mathbf{w}})(I + \hat{\mathbf{w}})^{-1}$, è liscia in $\mathbb{R}^9$. La carta stessa, $A \mapsto (I - A)(I + A)^{-1}$ seguita dall'applicazione dalle matrici antisimmetriche a $\mathbb{R}^3$, è la restrizione di un'applicazione liscia sull'insieme aperto $\{ \det(I + A) \ne 0 \}$ di $M(3, \mathbb{R})$. Lo stesso vale per le carte $c_B(A) = c(B^{-1}A)$. Quindi le carte di Cayley soddisfano le condizioni della @prop:tgt-level-set, e $d\iota_A$ è iniettiva in ogni $A$. La topologia del Capitolo 1 è la topologia indotta, quindi l'inclusione è un embedding liscio. Per l'unicità del @thm:sie-slice-chart, le due strutture sono uguali.
:::

Il gruppo lineare speciale $SL(n, \mathbb{R}) = \{ A : \det A = 1 \}$ è un altro insieme di livello regolare. La funzione $\det$ è omogenea di grado $n$, quindi $\det\big( (1 + t)A \big) = (1 + t)^n \det A$, e $d\det_A(A) = n \det A$. Quando $\det A = 1$ questo è $n \ne 0$, quindi $d\det_A$ è suriettiva su $\mathbb{R}$. Quindi $SL(n, \mathbb{R})$ è una sottovarietà regolare chiusa di dimensione $n^2 - 1$. Lo sviluppo $\det(I + tB) = 1 + t \operatorname{tr} B + O(t^2)$ dà $d\det_I(B) = \operatorname{tr} B$, quindi $T_I SL(n, \mathbb{R})$ è lo spazio delle matrici di traccia $0$.

Lo stesso metodo funziona per il gruppo che conserva la forma $x^2 + y^2 - z^2$ del cono qui sopra. Sia $J = \operatorname{diag}(1, 1, -1)$ e $O(2, 1) = \{ A \in M(3, \mathbb{R}) : A^{\mathsf{T}} J A = J \}$.

::: proposition prop:sie-lorentz (Un gruppo del cono) {lean="none: the proof needs the theorem on regular level sets, which this library has not stated yet"}
Il gruppo $O(2, 1)$ è una sottovarietà regolare chiusa di $M(3, \mathbb{R})$ di dimensione $3$, e non è compatto. L'insieme $O^+(2, 1)$ delle sue matrici con $a_{33} \ge 1$ è aperto e chiuso in $O(2, 1)$.
:::

::: proof
Sia $F(A) = A^{\mathsf{T}} J A$, da $M(3, \mathbb{R})$ a $\mathrm{Sym}(3)$. Allora $dF_A(B) = B^{\mathsf{T}} J A + A^{\mathsf{T}} J B$. Per $A \in O(2, 1)$ e $C \in \mathrm{Sym}(3)$, poni $B = AJC/2$. Con $J^2 = I$ e $A^{\mathsf{T}} J A = J$,
$$ B^{\mathsf{T}} J A + A^{\mathsf{T}} J B = \tfrac12 C J A^{\mathsf{T}} J A + \tfrac12 A^{\mathsf{T}} J A J C = \tfrac12 C J^2 + \tfrac12 J^2 C = C . $$
Quindi $J$ è un valore regolare di $F$, e $O(2, 1) = F^{-1}(J)$ ha dimensione $9 - 6 = 3$. Il suo spazio tangente in $I$ è il nucleo di $dF_I$, lo spazio delle matrici $B$ con $B^{\mathsf{T}} J + J B = 0$. Le matrici
$$ \begin{pmatrix} \cosh s & 0 & \sinh s \\ 0 & 1 & 0 \\ \sinh s & 0 & \cosh s \end{pmatrix} $$
appartengono a $O(2, 1)$ per ogni $s$, quindi il gruppo non è limitato. La terza colonna di $A \in O(2, 1)$ soddisfa $a_{13}^2 + a_{23}^2 - a_{33}^2 = -1$, quindi $a_{33}^2 \ge 1$. Quindi $O(2, 1)$ è l'unione dei due insiemi chiusi $\{ a_{33} \ge 1 \}$ e $\{ a_{33} \le -1 \}$, che sono disgiunti, e ognuno è aperto in $O(2, 1)$.
:::

Le matrici di $O(2, 1)$ mandano in sé ogni insieme di livello $g = c$ della @fig:sie-level-sets, e $O^+(2, 1)$ manda in sé ogni falda di $g = -1$. Questo gruppo conserva la forma $x^2 + y^2 - z^2$ su $\mathbb{R}^3$, e G2 lo studia come gruppo di Lorentz di quella forma.

## Calcolo del rango

Un programma trova il rango di $dF_p$ dalla matrice jacobiana nelle carte. Il rango di una matrice calcolato in virgola mobile non è un intero ben definito, poiché l'arrotondamento trasforma una matrice di rango $1$ in una di rango $2$. I valori singolari misurano quanto una matrice è lontana dalle matrici di rango inferiore, quindi si contano i valori singolari sopra una tolleranza.

::: algorithm alg:sie-rank (Rango numerico di un'applicazione liscia)
In ingresso: un'applicazione liscia $F$ in coordinate, un punto $\mathbf{x}$, un passo $h$ e una tolleranza $\tau$.

1. Calcola la matrice jacobiana $A$ di $F$ in $\mathbf{x}$ con le differenze centrali, come nell'@alg:tgt-pushforward.
2. Calcola gli autovalori di $A^{\mathsf{T}} A$ con il metodo di Jacobi ciclico, e prendine le radici quadrate $\sigma_1 \ge \sigma_2 \ge \dots \ge 0$, i valori singolari di $A$.
3. Conta i $\sigma_i$ con $\sigma_i > \tau \max(\sigma_1, 1)$.

In uscita: il conteggio, il rango numerico di $F$ in $\mathbf{x}$.
:::

```go file=examples/G4/rank/rank.go region=rank
// Rank returns the numerical rank of a: the number of its singular values above tol times the larger of 1 and the
// largest singular value.
func Rank(a [][]float64, tol float64) int {
    sv := SingularValues(a)
    r := 0
    for _, s := range sv {
        if s > tol*math.Max(sv[0], 1) {
            r++
        }
    }
    return r
}

// RankAt returns the numerical rank of the Jacobian matrix of f at x, by central differences with the step h.
func RankAt(f tangent.Map, x []float64, h, tol float64) int {
    return Rank(tangent.Jacobian(f, x, h), tol)
}
```

I test verificano l'applicazione $(x, y) \mapsto (x^2, y)$ del @chk:sie-rank: il suo rango numerico è $2$ in $(0.5, 1)$ e $1$ in $(0, 1)$. La funzione `Critical` dello stesso pacchetto esamina una griglia sul quadrato degli angoli per trovare i punti dove il gradiente è minimo, e li raffina con il metodo di Newton. Per l'altezza del toro in piedi dell'@ex:sie-torus-height trova i quattro punti critici $(\pm\pi/2, 0)$ e $(\pm\pi/2, -\pi)$, con i valori critici $-3, -1, 1, 3$. Ogni altro valore in $(-3, 3)$ è regolare, e il suo insieme di livello sul toro è una sottovarietà regolare compatta di dimensione $1$.

::: check chk:sie-level-sets
1. $0$ è un valore regolare di $f(x, y) = x^2 - y^2$? E $1$?
2. Qual è la dimensione di $O(4)$? E di $SL(3, \mathbb{R})$?
3. Dimostra che $T_{\mathbf{p}} S^2 = \mathbf{p}^\perp$ dall'@eq:sie-kernel.
:::
