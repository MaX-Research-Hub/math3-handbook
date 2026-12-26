---
title: Il metodo di Newton in $\mathbb{R}^n$
source: content/N2-multivariable-calculus/08-inverse-implicit/07-inv-newton.md
source_hash: "99d9d44f"
translator: agent
reviewed_by: ""
---

La dimostrazione del teorema della funzione inversa risolve $\mathbf{f}(\mathbf{x}) = \mathbf{y}$ per iterazione con una matrice fissa $D\mathbf{f}(\mathbf{a})^{-1}$. Ogni passo almeno dimezza l'errore. Il metodo di Newton usa invece la matrice jacobiana nel punto corrente e, vicino a una soluzione, raddoppia il numero delle cifre esatte a ogni passo. N1 ha presentato il metodo per una sola equazione (@alg:newton). Qui risolve un sistema di $n$ equazioni in $n$ incognite.

## Il passo

Sia $U \subseteq \mathbb{R}^n$ aperto e sia $\mathbf{F} \colon U \to \mathbb{R}^n$ differenziabile. Vogliamo un punto $\mathbf{p}$ tale che $\mathbf{F}(\mathbf{p}) = \mathbf{0}$. Vicino a un'approssimazione $\mathbf{x}_k$, la funzione è vicina alla sua approssimazione affine, $\mathbf{F}(\mathbf{x}) \approx \mathbf{F}(\mathbf{x}_k) + D\mathbf{F}(\mathbf{x}_k)(\mathbf{x} - \mathbf{x}_k)$. Il metodo di Newton prende lo zero dell'approssimazione affine come nuova approssimazione. Se $D\mathbf{F}(\mathbf{x}_k)$ è invertibile, si ha
$$ \mathbf{x}_{k+1} = \mathbf{x}_k - D\mathbf{F}(\mathbf{x}_k)^{-1}\mathbf{F}(\mathbf{x}_k) . $$ {#eq:inv-newton-step}
Per $n = 1$ questo è il passo $x - f(x)/f'(x)$ di N1 (@def:newton-iteration). In pratica non si calcola la matrice inversa: si risolve il sistema lineare $D\mathbf{F}(\mathbf{x}_k)\mathbf{s} = -\mathbf{F}(\mathbf{x}_k)$ per il passo $\mathbf{s}$ con eliminazione, e si pone $\mathbf{x}_{k+1} = \mathbf{x}_k + \mathbf{s}$. L'eliminazione con una fattorizzazione LU (@alg:lu) costa circa $\tfrac23 n^3$ operazioni, un terzo del costo dell'inversa.

::: algorithm alg:newton-rn (Metodo di Newton per un sistema)
1. dati $\mathbf{F}$, la sua matrice jacobiana $D\mathbf{F}$, un punto iniziale $\mathbf{x}_0$, una tolleranza $\varepsilon > 0$ e un numero massimo $N$ di passi
2. Poni $\mathbf{x} = \mathbf{x}_0$
3. per $k = 1, \dots, N$
4. | risolvi $D\mathbf{F}(\mathbf{x})\mathbf{s} = -\mathbf{F}(\mathbf{x})$ con una fattorizzazione LU con pivoting; se $D\mathbf{F}(\mathbf{x})$ è singolare, fermati senza risultato
5. | poni $\mathbf{x} = \mathbf{x} + \mathbf{s}$
6. | se $\lVert \mathbf{s} \rVert \le \varepsilon$, restituisci $\mathbf{x}$
7. fermati senza risultato: nessuna convergenza in $N$ passi
:::

La funzione Go `Solve` segue l'algoritmo. Usa la fattorizzazione LU del pacchetto `lu` di A1 e restituisce tutte le iterazioni, così possiamo osservare la convergenza:

```go file=examples/N2/newtonrn/newtonrn.go region=newton
x := append([]float64(nil), x0...)
path := [][]float64{x}
for k := 0; k < maxIter; k++ {
    fx := f(x)
    for i := range fx {
        fx[i] = -fx[i]
    }
    perm, l, u, err := lu.FactorPivot(jac(x))
    if err != nil {
        return path, err // the Jacobian matrix is singular
    }
    s, err := lu.SolvePivot(perm, l, u, fx) // solve DF(x) s = -F(x)
    if err != nil {
        return path, err
    }
    next := make([]float64, len(x))
    for i := range x {
        next[i] = x[i] + s[i]
    }
    x = next
    path = append(path, x)
    if norm(s) <= tol {
        return path, nil
    }
}
return path, ErrNoConvergence
```

Il controllo del passo 6 guarda la lunghezza dello spostamento $\mathbf{s}$, non $\mathbf{F}(\mathbf{x})$. Vicino a una soluzione, il passo $\mathbf{s}$ è una buona stima dell'errore di $\mathbf{x}$ prima del passo, quindi il punto restituito è ancora più vicino a $\mathbf{p}$ di $\varepsilon$.

## Un esempio

::: example ex:inv-newton-circle (Una circonferenza e un'iperbole)
La circonferenza $x^2 + y^2 = 4$ e l'iperbole $xy = 1$ si incontrano in quattro punti. Con $\mathbf{F}(x, y) = (x^2 + y^2 - 4, \ xy - 1)$,
$$ D\mathbf{F}(x, y) = \begin{bmatrix} 2x & 2y \\ y & x \end{bmatrix} . $$
Partiamo da $\mathbf{x}_0 = (2, 1)$. Allora $\mathbf{F}(\mathbf{x}_0) = (1, 1)$ e il primo passo risolve
$$ \begin{bmatrix} 4 & 2 \\ 1 & 2 \end{bmatrix} \mathbf{s} = \begin{bmatrix} -1 \\ -1 \end{bmatrix}, \qquad \mathbf{s} = (0, -0.5), \qquad \mathbf{x}_1 = (2, 0.5) . $$
Poi $\mathbf{F}(\mathbf{x}_1) = (0.25, 0)$ e il secondo passo risolve
$$ \begin{bmatrix} 4 & 1 \\ 0.5 & 2 \end{bmatrix} \mathbf{s} = \begin{bmatrix} -0.25 \\ 0 \end{bmatrix}, \qquad \mathbf{s} = \big(-\tfrac{1}{15}, \tfrac{1}{60}\big), \qquad \mathbf{x}_2 = \big(\tfrac{29}{15}, \tfrac{31}{60}\big) \approx (1.93333, 0.51667) . $$
La soluzione vicina al punto di partenza è $\mathbf{p} = (2\cos 15^\circ, 2\sin 15^\circ) = \big(\tfrac{\sqrt6 + \sqrt2}{2}, \tfrac{\sqrt6 - \sqrt2}{2}\big) \approx (1.9318517, 0.5176381)$. Infatti $x^2 + y^2 = 4$ e $xy = 4\cos 15^\circ \sin 15^\circ = 2\sin 30^\circ = 1$. Gli errori $e_k = \lVert \mathbf{x}_k - \mathbf{p} \rVert$ sono

| $k$ | $e_k$ | $e_k / e_{k-1}^2$ |
|---|---|---|
| 0 | $4.872 \cdot 10^{-1}$ | |
| 1 | $7.039 \cdot 10^{-2}$ | 0.30 |
| 2 | $1.772 \cdot 10^{-3}$ | 0.36 |
| 3 | $1.502 \cdot 10^{-6}$ | 0.48 |
| 4 | $1.128 \cdot 10^{-12}$ | 0.50 |

Il numero di cifre esatte più che raddoppia a ogni passo e il rapporto $e_k/e_{k-1}^2$ si stabilisce intorno a $0.5$. Il test in Go verifica questi errori. La @fig:inv-newton-rn-steps mostra le iterate da altri due punti di partenza. Le altre tre soluzioni sono $-\mathbf{p}$ e $\pm(2\sin 15^\circ, 2\cos 15^\circ)$, e il metodo di Newton le trova ciascuna partendo da un punto vicino a essa.
:::

::: figure fig:inv-newton-rn-steps {fig=n2-newton-rn-steps width=0.95}
Metodo di Newton per $x^2 + y^2 = 4$, $xy = 1$. (a) La circonferenza, l'iperbole (tratteggiata) e le iterate da $(1, 0)$ e da $(0.2, 1.2)$, che raggiungono due soluzioni diverse. (b) L'errore $e_k$ partendo da $(2, 1)$ su scala logaritmica. La curva piega verso il basso sempre più ripidamente: questa è la convergenza quadratica.
:::

## Convergenza quadratica

La tabella suggerisce che $e_{k+1} \le K e_k^2$ per una costante $K$. Il teorema seguente lo dimostra, sotto una condizione di Lipschitz sulla matrice jacobiana. È un teorema sui punti di partenza vicini a una soluzione: suppone che esista una soluzione $\mathbf{p}$ e che si parta da un punto vicino a essa.

::: theorem thm:newton-rn (Convergenza quadratica del metodo di Newton)
Sia $U \subseteq \mathbb{R}^n$ un insieme aperto, sia $\mathbf{F} \colon U \to \mathbb{R}^n$ differenziabile e sia $\mathbf{p} \in U$ con $\mathbf{F}(\mathbf{p}) = \mathbf{0}$. Supponiamo che esistano numeri $r > 0$, $\beta$ e $\gamma$ tali che la palla chiusa $\bar B = \bar B(\mathbf{p}, r)$ sia contenuta in $U$ e che, per ogni $\mathbf{x}, \mathbf{y}$ in $\bar B$,
$$ D\mathbf{F}(\mathbf{x}) \text{ è invertibile, con } \lVert D\mathbf{F}(\mathbf{x})^{-1} \rVert \le \beta, \qquad \lVert D\mathbf{F}(\mathbf{x}) - D\mathbf{F}(\mathbf{y}) \rVert \le \gamma \lVert \mathbf{x} - \mathbf{y} \rVert . $$
Poniamo $K = \beta\gamma$. Se $\lVert \mathbf{x}_0 - \mathbf{p} \rVert \le \rho$ con $\rho = \min(r, 1/(2K))$, allora le iterate di Newton dell'@eq:inv-newton-step restano in $\bar B(\mathbf{p}, \rho)$, convergono a $\mathbf{p}$ e
$$ \lVert \mathbf{x}_{k+1} - \mathbf{p} \rVert \le K \lVert \mathbf{x}_k - \mathbf{p} \rVert^2 \quad \text{per ogni } k \ge 0 . $$ {#eq:inv-newton-quadratic}
:::

::: proof
Sia $\mathbf{x}_k$ in $\bar B(\mathbf{p}, \rho)$ e poniamo $M = D\mathbf{F}(\mathbf{x}_k)$ e $e_k = \lVert \mathbf{x}_k - \mathbf{p} \rVert$. Poiché $\mathbf{F}(\mathbf{p}) = \mathbf{0}$,
$$ \mathbf{x}_{k+1} - \mathbf{p} = \mathbf{x}_k - \mathbf{p} - M^{-1}\big(\mathbf{F}(\mathbf{x}_k) - \mathbf{F}(\mathbf{p})\big) = M^{-1}\Big( M(\mathbf{x}_k - \mathbf{p}) - \big(\mathbf{F}(\mathbf{x}_k) - \mathbf{F}(\mathbf{p})\big) \Big) . $$
Per maggiorare la parentesi grande, poniamo $\mathbf{G}(\mathbf{x}) = \mathbf{F}(\mathbf{x}) - M\mathbf{x}$. La parentesi è $-\big(\mathbf{G}(\mathbf{x}_k) - \mathbf{G}(\mathbf{p})\big)$. La matrice jacobiana di $\mathbf{G}$ è $D\mathbf{F}(\mathbf{x}) - D\mathbf{F}(\mathbf{x}_k)$. Sul segmento $[\mathbf{p}, \mathbf{x}_k]$, che è contenuto nella palla, la sua norma è al più $\gamma \lVert \mathbf{x} - \mathbf{x}_k \rVert \le \gamma e_k$. La disuguaglianza del valor medio (@thm:mean-value-inequality) dà $\lVert \mathbf{G}(\mathbf{x}_k) - \mathbf{G}(\mathbf{p}) \rVert \le \gamma e_k \cdot e_k$. Quindi
$$ e_{k+1} \le \lVert M^{-1} \rVert \, \gamma e_k^2 \le \beta\gamma e_k^2 = K e_k^2 . $$
Poiché $e_k \le \rho \le 1/(2K)$, si ha $e_{k+1} \le (K e_k) e_k \le \tfrac12 e_k$, quindi anche $\mathbf{x}_{k+1}$ appartiene a $\bar B(\mathbf{p}, \rho)$. Per induzione tutte le iterate stanno in questa palla, l'@eq:inv-newton-quadratic vale per ogni $k$ e $e_k \le 2^{-k} e_0 \to 0$.
:::

::: lean thm:newton-rn
:::

Se $\mathbf{F}$ è di classe $C^2$ e $D\mathbf{F}(\mathbf{p})$ è invertibile, allora esistono numeri $r$, $\beta$ e $\gamma$ come nel teorema. Le derivate seconde sono limitate su una piccola palla chiusa, il che fornisce $\gamma$ tramite la disuguaglianza del valor medio applicata alle componenti di $D\mathbf{F}$. La costante $\beta$ viene dal ragionamento del passo 4 nella dimostrazione del @thm:inverse-function: dove $\lVert D\mathbf{F}(\mathbf{p})^{-1} \rVert \, \lVert D\mathbf{F}(\mathbf{x}) - D\mathbf{F}(\mathbf{p}) \rVert \le \tfrac12$, la matrice $D\mathbf{F}(\mathbf{x})$ è invertibile e $\lVert D\mathbf{F}(\mathbf{x})^{-1} \rVert \le 2 \lVert D\mathbf{F}(\mathbf{p})^{-1} \rVert$ (@exr:inv-perturbation). Quindi il metodo di Newton converge quadraticamente da ogni punto di partenza abbastanza vicino a una soluzione in cui la matrice jacobiana è invertibile. In N1, il @thm:newton-quadratic dice lo stesso per una sola equazione.

Il teorema non dice quanto vicino sia abbastanza vicino, perché suppone di conoscere $\mathbf{p}$. Il teorema di Kantorovich nell'@exr:inv-kantorovich usa solo quantità nel punto di partenza $\mathbf{x}_0$ e dimostra che una soluzione esiste.

::: pitfall pit:inv-newton-singular
Il metodo di Newton si blocca dove la matrice jacobiana è singolare. Per la circonferenza e l'iperbole, $\det D\mathbf{F}(x, y) = 2(x^2 - y^2)$, che è zero sulle rette $y = \pm x$. Partendo da $(0, 0)$ la matrice $D\mathbf{F}$ è nulla e la funzione Go restituisce un errore di pivot nullo. Vicino a queste rette i passi sono lunghi e possono saltare lontano. Un punto di partenza lontano da tutte le soluzioni può anche condurre a un ciclo o a punti fuori dal dominio.
:::

## Bacini

Da quali punti di partenza il metodo di Newton raggiunge una data soluzione? L'insieme di questi punti di partenza è il bacino della soluzione. Già nel piano i bacini possono avere una forma complicata. Prendiamo il sistema
$$ x^3 - 3xy^2 = 1, \qquad 3x^2 y - y^3 = 0 , $$
che esprime $z^3 = 1$ per il numero complesso $z = x + iy$, poiché $(x + iy)^3 = x^3 - 3xy^2 + i(3x^2y - y^3)$. Le sue soluzioni sono le tre radici cubiche dell'unità, $(1, 0)$ e $\big(-\tfrac12, \pm\tfrac{\sqrt3}{2}\big)$. La matrice jacobiana dei primi membri è
$$ \begin{bmatrix} 3x^2 - 3y^2 & -6xy \\ 6xy & 3x^2 - 3y^2 \end{bmatrix} , $$
che è la matrice della moltiplicazione per il numero complesso $3z^2 = 3(x^2 - y^2) + 6ixy$. Quindi il passo di Newton dell'@eq:inv-newton-step è la divisione per $3z^2$ e in numeri complessi si scrive $z \mapsto z - (z^3 - 1)/(3z^2)$. La funzione Go `Basin` lo esegue da un punto di partenza e indica quale radice raggiunge:

```go file=examples/N2/basins/basins.go region=basin
for k := 0; k <= maxIter; k++ {
    for i, r := range Roots {
        if cmplx.Abs(z-r) < tol {
            return i, k
        }
    }
    if z == 0 {
        return -1, k // DF(0) is the zero matrix
    }
    z = Step(z)
}
return -1, maxIter
```

La @fig:inv-newton-basins mostra il risultato su una griglia di $200 \times 200$ punti di partenza. Vicino a ogni radice il suo bacino è una regione ampia, come prevede il @thm:newton-rn. Tra i bacini l'immagine presenta dettagli a ogni scala: si può dimostrare che ogni punto del bordo di un bacino appartiene al bordo di tutti e tre. Cayley chiese nel 1879 una descrizione di questi bacini e osservò che la questione per le equazioni cubiche sembrava difficile [@cayley1879]. Una risposta arrivò solo con la teoria dell'iterazione delle funzioni razionali nel XX secolo.

::: figure fig:inv-newton-basins {fig=n2-newton-basins width=0.6}
I bacini del metodo di Newton per $z^3 = 1$, scritto come sistema di due equazioni reali, sul quadrato $[-2, 2]^2$. Ogni punto di partenza ha il colore della radice che il metodo raggiunge partendo da lì. Le tre radici sono contrassegnate. I bacini sono simmetrici rispetto alla rotazione di $120^\circ$ attorno all'origine e alla riflessione rispetto all'asse $x$.
:::

::: check chk:inv-newton
1. Esegui un passo di Newton per il sistema $x^2 + y^2 = 4$, $xy = 1$ partendo da $(1, 0)$ e verifica il punto $(2.5, 1)$ nella @fig:inv-newton-rn-steps.
2. Per un sistema lineare $A\mathbf{x} = \mathbf{b}$ con $A$ invertibile, quanti passi di Newton servono per raggiungere la soluzione da qualsiasi punto di partenza?
:::
