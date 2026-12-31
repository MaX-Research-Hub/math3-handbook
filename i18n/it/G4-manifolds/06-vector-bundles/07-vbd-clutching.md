---
title: Incollare fibrati
source: content/G4-manifolds/06-vector-bundles/07-vbd-clutching.md
source_hash: "43ab70b2"
translator: agent
reviewed_by: ""
---

La sfera $S^2$ è formata da due dischi incollati lungo l'equatore. Un fibrato su ognuno dei due dischi è un prodotto, e il fibrato intero è determinato da come i due prodotti vengono incollati lungo l'equatore. L'incollamento è un laccio di matrici. Questa sezione legge il fibrato tangente $TS^2$ in questo modo e dimostra il @thm:vbd-ts2-nontrivial.

## Fibrati da lacci di matrici

Usa le carte stereografiche $\varphi_N$ su $S^2 \setminus \{ N \}$ e $\varphi_S$ su $S^2 \setminus \{ S \}$ dell'@eq:smf-stereographic. La loro intersezione $S^2 \setminus \{ N, S \}$ è una copia di $\mathbb{R}^2 \setminus \{ \mathbf{0} \}$ nella coordinata $\mathbf{u} = \varphi_N(p)$, e l'equatore è la circonferenza $\lVert \mathbf{u} \rVert = 1$, sulla quale $\varphi_S = \varphi_N$ per l'@eq:smf-inversion. Scrivi i punti di $S^1$ come $\mathbf{u} = (\cos\theta, \sin\theta)$.

::: definition def:vbd-clutching (Funzione di incollamento) {lean="none: this library has no clutching functions yet"}
Una **funzione di incollamento** è un'applicazione liscia $c \colon S^1 \to \mathrm{GL}(k, \mathbb{R})$. Il fibrato $E_c$ su $S^2$ è il fibrato del @thm:vbd-cocycle per il ricoprimento $S^2 \setminus \{ N \}$, $S^2 \setminus \{ S \}$ e la funzione di transizione
$$ g_{SN}(p) = c\Big( \frac{\mathbf{u}}{\lVert \mathbf{u} \rVert} \Big) , \qquad \mathbf{u} = \varphi_N(p) \ne \mathbf{0} . $$ {#eq:vbd-clutching}
Viceversa, se $E$ è un fibrato di rango $k$ su $S^2$ con banalizzazioni locali su $S^2 \setminus \{ N \}$ e $S^2 \setminus \{ S \}$, la funzione di incollamento di $E$ è la sua funzione di transizione $g_{SN}$ sull'equatore.
:::

Con due insiemi la condizione di cociclo richiede solo $g_{NS} = g_{SN}^{-1}$, quindi ogni applicazione liscia $c$ determina un fibrato. Il laccio costante $c = I$ dà il fibrato banale. Per $k = 2$ i lacci $R_m(\theta)$, la rotazione di angolo $m\theta$ per un intero $m$, danno fibrati $E_{R_m}$ di rango $2$. Per il fibrato tangente con le banalizzazioni date dalle coordinate, l'@eq:vbd-ts2-transition dà la funzione di incollamento
$$ c_{TS^2}(\theta) = I - 2\mathbf{u}\mathbf{u}^{\mathsf T} = \begin{pmatrix} -\cos 2\theta & -\sin 2\theta \\ -\sin 2\theta & \cos 2\theta \end{pmatrix} . $$ {#eq:vbd-ts2-clutching}
Sulla circonferenza $\lVert \mathbf{u} \rVert = r$ la funzione di transizione è $r^{-2}$ volte la stessa matrice.

## Il numero di avvolgimento di un laccio di matrici

Per un laccio $A \colon [0, 2\pi] \to \mathrm{GL}(2, \mathbb{R})$ con $A(0) = A(2\pi)$, la prima colonna $A(\theta)\mathbf{e}_1$ non è mai $\mathbf{0}$. Quindi è una curva chiusa in $\mathbb{R}^2 \setminus \{ \mathbf{0} \}$. Chiamiamo numero di avvolgimento $w(A)$ del laccio il [[winding-number|numero di avvolgimento]] di questa curva attorno a $\mathbf{0}$. Il determinante di $A(\theta)$ non è mai $0$, quindi ha sempre lo stesso segno lungo il laccio.

::: example ex:vbd-winding-examples (Tre numeri di avvolgimento)
1. Il laccio di rotazione $R_m$ ha prima colonna $(\cos m\theta, \sin m\theta)$, quindi $w(R_m) = m$ e $\det R_m = 1$.
2. La prima colonna dell'@eq:vbd-ts2-clutching è $(-\cos 2\theta, -\sin 2\theta)$, il punto di angolo $2\theta + \pi$. Compie due giri attorno all'origine, quindi $w(c_{TS^2}) = 2$ e $\det c_{TS^2} = -1$.
3. Un laccio costante ha numero di avvolgimento $0$.
:::

::: lemma lem:vbd-winding-homotopy (Le deformazioni conservano il numero di avvolgimento) {lean="none: this library has not stated it yet"}
Siano $A_s(\theta)$, per $0 \le s \le 1$ e $0 \le \theta \le 2\pi$, matrici invertibili $2 \times 2$ con $A_s(0) = A_s(2\pi)$, tali che $A_s(\theta)$ e $\partial_\theta A_s(\theta)$ siano continue in $(s, \theta)$. Allora $w(A_s)$ non dipende da $s$.
:::

::: proof
Sia $\boldsymbol{\gamma}_s(\theta) = A_s(\theta)\mathbf{e}_1 = (x, y)$. Per l'@eq:li-winding,
$$ w(A_s) = \frac{1}{2\pi} \int_0^{2\pi} \frac{x \, \partial_\theta y - y \, \partial_\theta x}{x^2 + y^2} \, d\theta . $$
La funzione integranda è continua sul rettangolo compatto $[0, 1] \times [0, 2\pi]$, poiché il denominatore non è mai $0$. Quindi è uniformemente continua e l'integrale è una funzione continua di $s$. Per il @thm:winding-integer questa funzione assume valori interi. Una funzione continua da $[0, 1]$ a $\mathbb{Z}$ è costante, per il teorema dei valori intermedi.
:::

::: proposition prop:vbd-clutching-degree (La funzione di incollamento di TS^2 compie due giri) {lean="none: this library has not stated it yet"}
La funzione di incollamento @eq:vbd-ts2-clutching di $TS^2$ ha numero di avvolgimento $2$ e determinante $-1$. Su ogni circonferenza $\lVert \mathbf{u} \rVert = r$ la funzione di transizione $g_{SN}$ ha anch'essa numero di avvolgimento $2$.
:::

::: proof
La prima parte è l'@ex:vbd-winding-examples. Sulla circonferenza di raggio $r$ la matrice è $r^{-2} c_{TS^2}(\theta)$ e il fattore positivo non cambia l'angolo della prima colonna.
:::

La @fig:vbd-clutching mostra i due emisferi con i loro riferimenti, e la prima colonna di $c_{TS^2}$ mentre compie due giri.

::: figure fig:vbd-clutching {fig=g4-vbd-clutching width=1.0}
(a) La sfera con il vettore coordinato $\partial/\partial u^1$ di $\varphi_N$ (blu) e di $\varphi_S$ (arancione) in dodici punti dell'equatore. I due riferimenti sono incollati con l'@eq:vbd-ts2-clutching. (b) La prima colonna di $c_{TS^2}(\theta)$, disegnata nel punto $(\cos\theta, \sin\theta)$ per dodici valori di $\theta$. Compie due giri mentre il punto ne compie uno.
:::

Il computer legge il numero di avvolgimento da alcuni campioni.

::: algorithm alg:vbd-clutching (Il numero di avvolgimento di un laccio di matrici)
In ingresso: un laccio $A$ di matrici invertibili $2 \times 2$ e un numero $n$ di campioni.

1. Per $j = 0, 1, \dots, n$, sia $\theta_j = 2\pi j / n$ e sia $\mathbf{a}_j$ la prima colonna di $A(\theta_j)$. Verifica che $\det A(\theta_j)$ abbia il segno di $\det A(0)$.
2. Per $j = 1, \dots, n$, sia $\delta_j$ l'angolo da $\mathbf{a}_{j-1}$ a $\mathbf{a}_j$ in $(-\pi, \pi]$, calcolato come $\operatorname{atan2}$ del prodotto vettoriale e del prodotto scalare.

In uscita: $w = \frac{1}{2\pi} \sum_j \delta_j$ e il segno del determinante.
:::

```go file=examples/G4/bundle/bundle.go region=clutching
// Loop is a loop of invertible 2 by 2 matrices, a map of the angle t in [0, 2 pi] with Loop(2 pi) = Loop(0).
type Loop func(t float64) Mat2

// Det returns the determinant of A.
func Det(A Mat2) float64 { return A[0][0]*A[1][1] - A[0][1]*A[1][0] }

// ErrDet reports a loop whose determinant is 0 or changes its sign at a sample point.
var ErrDet = errors.New("bundle: the determinant vanishes or changes its sign along the loop")

// Winding returns the winding number of the loop A, sampled at the n angles 2 pi k/n, and the sign of its
// determinant. The determinant must keep one sign, so the loop stays in one of the two parts of GL(2, R). The winding
// number is the sum of the angle steps of the first column, each step taken in (-pi, pi], divided by 2 pi. It is
// correct when each true step is less than pi in size, which holds for n large enough.
func Winding(A Loop, n int) (w float64, sign int, err error) {
    col := func(t float64) Vec2 { M := A(t); return Vec2{M[0][0], M[1][0]} }
    d0 := Det(A(0))
    if d0 == 0 {
        return 0, 0, ErrDet
    }
    sum := 0.0
    prev := col(0)
    for k := 1; k <= n; k++ {
        t := 2 * math.Pi * float64(k) / float64(n)
        if Det(A(t))*d0 <= 0 {
            return 0, 0, ErrDet
        }
        c := col(t)
        sum += math.Atan2(prev[0]*c[1]-prev[1]*c[0], prev[0]*c[0]+prev[1]*c[1])
        prev = c
    }
    sign = 1
    if d0 < 0 {
        sign = -1
    }
    return sum / (2 * math.Pi), sign, nil
}

// TS2Clutching is the clutching map of TS^2 for the stereographic charts: the transition from North to South on the
// circle |u| = r, at the angle t. On the equator r = 1 it is the reflection I - 2 u u^T.
func TS2Clutching(r float64) Loop {
    return func(t float64) Mat2 { return InversionJacobian(Vec2{r * math.Cos(t), r * math.Sin(t)}) }
}

// Rotation returns the loop of rotations by the angle k t.
func Rotation(k float64) Loop {
    return func(t float64) Mat2 {
        c, s := math.Cos(k*t), math.Sin(k*t)
        return Mat2{{c, -s}, {s, c}}
    }
}
```

Il test `TestWinding` trova $w = 2.000000000000$ con segno del determinante $-1$ per la funzione di transizione sulle circonferenze $r = 0.3$, $1$ e $2.5$, con $n = 100$. Il metodo è corretto quando ogni passo effettivo dell'angolo è minore di $\pi$. Con $n = 3$ i passi effettivi di $c_{TS^2}$ sono $4\pi/3$, ognuno letto come $-2\pi/3$, e l'output è $-1$. Con $n = 5$ e $n = 8$ l'output è di nuovo $2$ (@exr:vbd-compute).

## Il fibrato tangente di S^2 non è banale

Ora dimostriamo il @thm:vbd-ts2-nontrivial. Supponi che $X_1, X_2$ sia un riferimento globale di $TS^2$. Su $S^2 \setminus \{ N \}$, scrivi $X_j = \sum_i a_{ij} \, \partial/\partial u^i$ nelle coordinate di $\varphi_N$. Questo dà un'applicazione liscia $a \colon S^2 \setminus \{ N \} \to \mathrm{GL}(2, \mathbb{R})$, a valori in $\mathrm{GL}(2, \mathbb{R})$ poiché $X_1, X_2$ è una base. Allo stesso modo le coordinate di $\varphi_S$ danno un'applicazione liscia $b \colon S^2 \setminus \{ S \} \to \mathrm{GL}(2, \mathbb{R})$. Sull'intersezione, le colonne di $b$ sono le colonne di $a$ modificate da $g_{SN}$, quindi $b = g_{SN} \, a$ e
$$ g_{SN}(p) = b(p) \, a(p)^{-1} , \qquad p \in S^2 \setminus \{ N, S \} . $$ {#eq:vbd-frame-split}
Ora stringi l'equatore verso i poli. Per $0 \le s \le 1$ sia
$$ A_s(\theta) = b\big( \varphi_S^{-1}((1 - s)\mathbf{u}) \big) \, a\big( \varphi_N^{-1}((1 - s)\mathbf{u}) \big)^{-1} , \qquad \mathbf{u} = (\cos\theta, \sin\theta) . $$
Il punto $\varphi_S^{-1}((1 - s)\mathbf{u})$ si muove dall'equatore a $N$, dove $b$ è definita, e $\varphi_N^{-1}((1 - s)\mathbf{u})$ si muove a $S$, dove $a$ è definita. Quindi $A_s(\theta)$ è invertibile e liscia in $(s, \theta)$. Per $s = 0$ tutti e due i punti sono il punto $\mathbf{u}$ dell'equatore, e $A_0 = c_{TS^2}$ per l'@eq:vbd-frame-split. Per $s = 1$ il laccio $A_1(\theta) = b(N) \, a(S)^{-1}$ è costante. Per il @lem:vbd-winding-homotopy, $w(c_{TS^2}) = w(A_1) = 0$. Questo contraddice la @prop:vbd-clutching-degree, quindi un riferimento globale non esiste.

Lo stesso argomento dimostra di più. Se un fibrato su $S^2$ con banalizzazioni sulle due calotte è banale, la sua funzione di incollamento si può deformare in un laccio costante e il suo numero di avvolgimento è $0$. Quindi $E_{R_m}$ non è banale per $m \ne 0$. Si può dimostrare che le classi di isomorfismo dei fibrati orientati di rango $2$ su $S^2$ corrispondono agli interi, con il numero di avvolgimento di una funzione di incollamento con determinante positivo [@steenrod1951]. Se si cambia la carta $\varphi_S$ con la riflessione $(u^1, u^2) \mapsto (u^1, -u^2)$, la funzione di incollamento di $TS^2$ diventa un laccio di rotazioni con numero di avvolgimento $-2$ (@exr:vbd-clutching-ts2).

## Fibrati in linea sulla circonferenza

La circonferenza è formata da due archi incollati in due punti, e un fibrato in rette su di essa è determinato da due segni.

::: theorem thm:vbd-line-bundles-circle (Fibrati in linea sulla circonferenza) {lean="none: the proof is long and is left to a later pass"}
Ogni fibrato in rette liscio su $S^1$ è isomorfo al cilindro $E_0$ o al nastro di Möbius $E_1$, ma non a tutti e due.
:::

::: proof
Sia $L$ un fibrato in rette su $S^1$. Ogni punto ha un intorno su cui $L$ è banale. Fissa $\eta = 0.1$. Per compattezza, per $m \ge 3$ abbastanza grande, $L$ è banale su ogni arco aperto $I_j$ degli angoli tra $(2\pi(j - 1) - \eta)/m$ e $(2\pi j + \eta)/m$, per $j = 1, \dots, m$. Allora $I_j$ incontra solo $I_{j-1}$ e $I_{j+1}$, con gli indici presi modulo $m$, e ogni intersezione $I_j \cap I_{j+1}$ è un arco breve, che è connesso. Fissa banalizzazioni locali $\Phi_j$ su $I_j$.

La funzione di transizione $g_{j, j+1}$ è una funzione continua sull'arco connesso $I_j \cap I_{j+1}$ senza zeri, quindi ha un segno costante $\epsilon_j$. Sia $\epsilon(L) = \epsilon_1 \cdots \epsilon_m$. Ogni altra banalizzazione su $I_j$ ha la forma $\lambda_j \Phi_j$, dove $\lambda_j$ non ha zeri sull'arco $I_j$, quindi ha un segno costante. Le nuove funzioni di transizione sono $\lambda_j g_{j, j+1} / \lambda_{j+1}$. Ogni $\lambda_j$ entra nel prodotto due volte, quindi $\epsilon(L)$ non dipende dalle banalizzazioni. Un isomorfismo $L \to L'$ trasporta banalizzazioni di $L'$ in banalizzazioni di $L$ con le stesse funzioni di transizione, quindi $\epsilon(L) = \epsilon(L')$.

Supponi che $\epsilon(L) = 1$. Cambia il segno di $\Phi_2$ se $\epsilon_1 = -1$, poi quello di $\Phi_3$ se il nuovo $\epsilon_2 = -1$, e così via fino a $\Phi_m$. Allora $\epsilon_1 = \dots = \epsilon_{m-1} = 1$ e $\epsilon_m = \epsilon(L) = 1$. Ora tutte le funzioni di transizione sono positive. Sia $\sigma_j = \Phi_j^{-1}(\cdot, 1)$ su $I_j$ e siano $\psi_j$ una partizione dell'unità liscia su $S^1$ con $\operatorname{supp} \psi_j \subseteq I_j$, per il @thm:pou-partition-exists. La sezione $s = \sum_j \psi_j \sigma_j$ è liscia. In un punto $p \in I_l$, il suo valore nella banalizzazione $\Phi_l$ è $\sum_j \psi_j(p) \, g_{lj}(p)$, una somma sui $j$ con $p \in I_j$. Ogni $g_{lj}(p)$ è positivo e i $\psi_j(p)$ non sono negativi e hanno somma $1$, quindi questo valore è positivo. Quindi $s$ non ha zeri e $L$ è banale per il @thm:vbd-frame-trivial.

Per il nastro di Möbius, prendi $\Phi_j$ dall'@eq:vbd-mobius-chart con gli angoli di $I_j$ nell'intervallo di prima. Su $I_j \cap I_{j+1}$ per $j < m$ tutti e due usano lo stesso angolo, quindi $g_{j, j+1} = 1$. Su $I_m \cap I_1$ l'angolo di $\Phi_1$ è l'angolo di $\Phi_m$ meno $2\pi$, e come nella dimostrazione della @prop:vbd-mobius, $g_{m, 1} = -1$. Quindi $\epsilon(E_1) = -1$, mentre $\epsilon(E_0) = 1$, e i due fibrati non sono isomorfi.

Supponi che $\epsilon(L) = -1$. Il fibrato $\mathrm{Hom}(E_1, L)$ ha funzioni di transizione $g^L_{j, j+1} / g^{E_1}_{j, j+1}$, per la @sec:vbd-constructions, con i segni $\epsilon_j(L) \, \epsilon_j(E_1)$. Il loro prodotto è $(-1)(-1) = 1$, quindi $\mathrm{Hom}(E_1, L)$ è banale e ha una sezione $F$ senza zeri. Allora $F$ è un omomorfismo di fibrati $E_1 \to L$ che è un isomorfismo su ogni fibra, ed è un isomorfismo per il @lem:vbd-fibrewise-iso.
:::

Quindi il prodotto dei segni $\epsilon(L)$ è un invariante completo dei fibrati in rette sulla circonferenza. Il prodotto tensoriale di fibrati in rette moltiplica questo invariante, poiché le funzioni di transizione si moltiplicano. Ritroviamo così $E_1 \otimes E_1 \cong E_0$, e i fibrati in rette su $S^1$ formano un gruppo con due elementi rispetto a $\otimes$.

::: check chk:vbd-clutching
1. Qual è il numero di avvolgimento del laccio $\theta \mapsto \operatorname{diag}(e^{\cos\theta}, 1) \, R_3(\theta)$?
2. Calcola $\epsilon(L)$ per il fibrato in rette su $S^1$ con un ricoprimento di tre archi e i segni di transizione $\epsilon_1 = -1$, $\epsilon_2 = -1$, $\epsilon_3 = 1$. Quale fibrato è?
3. Dimostra che $w(R_m R_l) = m + l$ per i lacci di rotazione.
:::
