---
title: Stabilità
source: content/A1-linear-algebra/09-markov-graphs-odes/06-stability.md
source_hash: "e3eb867c"
translator: agent
reviewed_by: ""
---

Un pendolo che pende verso il basso ritorna alla posizione di quiete dopo una piccola spinta. Una matita in equilibrio sulla punta cade. Entrambi sono in quiete all'inizio, e la differenza si vede solo quando qualcosa li spinge. Vicino a uno stato di quiete, molti sistemi seguono $\mathbf{x}' = A\mathbf{x}$, dove $\mathbf{x}$ è la piccola distanza dalla quiete. La quiete è sicura se ogni distanza di questo tipo si spegne. Questa sezione mostra che lo decidono gli autovalori di $A$, e che la stessa domanda per le iterazioni ha una risposta analoga.

## Sistemi stabili

::: definition def:stable (Stabilità)
Il sistema $\mathbf{x}' = A\mathbf{x}$ è **stabile** se ogni soluzione soddisfa $\mathbf{x}(t) \to \mathbf{0}$ al crescere di $t$. L'iterazione $\mathbf{u}_{k+1} = A\mathbf{u}_k$ è stabile se ogni soluzione soddisfa $\mathbf{u}_k \to \mathbf{0}$ al crescere di $k$.
:::

Molti testi usano «stabilità asintotica» per questa proprietà, e riservano «stabilità» alla proprietà più debole che le soluzioni restino limitate. Per una matrice diagonalizzabile la risposta sta nell'@eq:dyn-solution e nell'@eq:eig-recurrence. Ammettiamo autovalori e autovettori complessi, e usiamo l'esponenziale complesso $e^{(a+bi)t} = e^{at}(\cos bt + i\sin bt)$. Il suo modulo è $|e^{(a+bi)t}| = e^{at}$, poiché $\cos^2 bt + \sin^2 bt = 1$. Con questa definizione, $(e^{\lambda t})' = \lambda e^{\lambda t}$ vale anche per $\lambda$ complesso, e la @prop:dyn-diagonalizable vale con numeri complessi.

::: proposition prop:stability (Stabilità dagli autovalori)
Sia $A$ una matrice reale $n \times n$ diagonalizzabile sui numeri complessi, con autovalori $\lambda_1, \dots, \lambda_n$.

1. Il sistema $\mathbf{x}' = A\mathbf{x}$ è stabile esattamente quando ogni autovalore ha parte reale negativa.
2. L'iterazione $\mathbf{u}_{k+1} = A\mathbf{u}_k$ è stabile esattamente quando ogni autovalore soddisfa $|\lambda_i| < 1$.
:::

::: proof
1. Scriviamo $\mathbf{x}_0 = \sum c_i\mathbf{v}_i$ in una base di autovettori. La soluzione $\mathbf{x}(t) = \sum c_ie^{\lambda_i t}\mathbf{v}_i$ ha termini di modulo $|c_i|e^{(\operatorname{Re}\lambda_i)t}\|\mathbf{v}_i\|$. Se ogni parte reale è negativa, ogni termine tende a $\mathbf{0}$, e così pure $\mathbf{x}(t)$. Se qualche $\lambda = a + bi$ ha $a \ge 0$, con autovettore $\mathbf{v}$, allora $e^{\lambda t}\mathbf{v}$ è una soluzione di modulo $e^{at}\|\mathbf{v}\| \ge \|\mathbf{v}\|$. La sua parte reale e la sua parte immaginaria sono soluzioni reali, poiché $A$ è reale. Non tendono entrambe a $\mathbf{0}$, perché $e^{\lambda t}\mathbf{v}$ non lo fa. Quindi il sistema non è stabile.
2. Lo stesso ragionamento con $\lambda_i^k$ al posto di $e^{\lambda_i t}$, di modulo $|\lambda_i|^k$.
:::

::: lean prop:stability
:::

La proposizione vale anche per ogni $A$, diagonalizzabile o no, ma la dimostrazione richiede la forma di Jordan dell'@rem:eig-jordan. Per la matrice $\lambda I + N$ dell'@ex:dyn-exp-examples, le soluzioni contengono $te^{\lambda t}$, che tende a 0 quando $\lambda < 0$, poiché l'esponenziale prevale sul fattore $t$. Il volume A2 dà la dimostrazione generale.

## La traccia e il determinante

Per una matrice $2 \times 2$ il criterio non richiede affatto gli autovalori.

::: corollary cor:dyn-trace-det (Stabilità di un sistema $2 \times 2$)
Un sistema reale $2 \times 2$ $\mathbf{x}' = A\mathbf{x}$ è stabile esattamente quando $\operatorname{tr} A < 0$ e $\det A > 0$.
:::

::: proof
Se gli autovalori sono reali, entrambi sono negativi esattamente quando la loro somma $\operatorname{tr} A$ è negativa e il loro prodotto $\det A$ è positivo. Se sono $a \pm bi$ con $b \ne 0$, allora $\operatorname{tr} A = 2a$ e $\det A = a^2 + b^2 > 0$, e la parte reale $a$ è negativa esattamente quando $\operatorname{tr} A < 0$. Le matrici con un autovalore doppio $\lambda$ non diagonalizzabili hanno $\operatorname{tr} A = 2\lambda$ e $\det A = \lambda^2$, e sono stabili esattamente quando $\lambda < 0$, per l'osservazione dopo la @prop:stability.
:::

La @fig:trace-det-stability colloca i quattro tipi di ritratto della @sec:linear-odes nel piano traccia-determinante della @fig:trace-det-plane. Sotto l'asse $\det A = 0$ si trovano i punti di sella. Al di sopra, la parabola $\det A = (\operatorname{tr} A)^2/4$ separa i nodi dalle spirali, e l'asse $\det$ positivo contiene i centri. I sistemi stabili riempiono il quadrante in alto a sinistra.

::: figure fig:trace-det-stability {fig=a1-trace-det-stability width=0.75}
Il piano traccia-determinante dei sistemi $2 \times 2$ $\mathbf{x}' = A\mathbf{x}$. I sistemi stabili riempiono il quadrante colorato, $\operatorname{tr} A < 0$ e $\det A > 0$. La parabola $\det A = (\operatorname{tr} A)^2/4$ separa i nodi (autovalori reali) dalle spirali (autovalori complessi), i punti di sella stanno sotto l'asse della traccia e i centri stanno sull'asse del determinante positivo. I punti contrassegnano le quattro matrici della @fig:phase-gallery.
:::

::: example ex:dyn-spring (Una molla smorzata)
Una massa su una molla con attrito obbedisce a $y'' + cy' + ky = 0$ con $k > 0$ e $c \ge 0$. Come sistema, $A = \begin{bmatrix} 0 & 1 \\ -k & -c \end{bmatrix}$, con $\operatorname{tr} A = -c$ e $\det A = k > 0$. Il sistema è stabile esattamente quando $c > 0$: qualsiasi attrito porta la massa alla quiete. Per $c^2 < 4k$ il punto $(\operatorname{tr} A, \det A)$ sta sopra la parabola, il ritratto è una spirale, e la massa oscilla con ampiezza decrescente. Per $c^2 > 4k$ è un nodo, e la massa ritorna lentamente senza oscillare. Per $c = 0$ è un centro, e la massa oscilla per sempre.
:::

## Iterazioni

Per un'iterazione la retta $\operatorname{Re}\lambda = 0$ è sostituita dal cerchio $|\lambda| = 1$. Una catena di Markov non è mai stabile nel senso della @def:stable, perché ha l'autovalore 1, e infatti i suoi stati tendono a $\mathbf{q}$, non a $\mathbf{0}$. Ma l'errore $\mathbf{e}_k = \mathbf{x}_k - \mathbf{q}$ soddisfa $\mathbf{e}_{k+1} = P\mathbf{e}_k$ e ha somma delle componenti pari a 0. Sul sottospazio di questi vettori, gli autovalori di una catena regolare soddisfano $|\lambda| < 1$, per il @thm:perron-positive, e l'iterazione degli errori è stabile.

Un computer che risolve $\mathbf{x}' = A\mathbf{x}$ lo sostituisce con un'iterazione. Il metodo più semplice, il [metodo di Eulero]{.idx}, prende un piccolo passo di tempo $h$ e segue la freccia $A\mathbf{x}$ per quel tempo:
$$ \mathbf{x}_{k+1} = \mathbf{x}_k + hA\mathbf{x}_k = (I + hA)\mathbf{x}_k . $$
La matrice $I + hA$ è formata dai primi due termini della serie di $e^{hA}$, ed $e^{hA}$ dà il passo esatto, per la @sec:matrix-exponential. I suoi autovalori sono $1 + h\lambda_i$, quindi per la @prop:stability il metodo è stabile esattamente quando ogni $|1 + h\lambda_i| < 1$. Questo può fallire quando il sistema stesso è stabile, e può valere quando non lo è. Un programma confronta le due iterazioni.

::: algorithm alg:phase-portrait (Passi di Eulero confrontati con la soluzione esatta)
1. da $\mathbf{x}_0$, calcola i passi di Eulero $\mathbf{x}_{k+1} = \mathbf{x}_k + hA\mathbf{x}_k$ per $k = 0, \dots, n - 1$
2. calcola $E = e^{hA}$ una volta con l'@alg:expm, e i campioni esatti $\mathbf{y}_{k+1} = E\mathbf{y}_k$ da $\mathbf{y}_0 = \mathbf{x}_0$
3. restituisci entrambe le liste di punti
:::

```go file=examples/A1/ode/phase.go region=euler
pts := [][]float64{x0}
x := x0
for range n {
    ax := mulVec(a, x)
    y := make([]float64, len(x))
    for i := range x {
        y[i] = x[i] + h*ax[i] // one step along the arrow Ax
    }
    x = y
    pts = append(pts, x)
}
return pts
```

```go file=examples/A1/ode/phase.go region=exact
step := Expm(a, h) // computed once
pts := [][]float64{x0}
for k := range n {
    pts = append(pts, mulVec(step, pts[k]))
}
return pts
```

::: example ex:dyn-euler-center (Il metodo di Eulero su un centro)
Per $J = \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$ le soluzioni sono circonferenze. La matrice di Eulero $I + hJ = \begin{bmatrix} 1 & -h \\ h & 1 \end{bmatrix}$ è una matrice rotazione-dilatazione con autovalori $1 \pm hi$ di modulo $\sqrt{1 + h^2} > 1$. Quindi ogni passo di Eulero moltiplica la lunghezza per $\sqrt{1 + h^2}$, e i punti si allontanano a spirale. Con $h = 0.25$, i 25 passi fino a $t = 6.25$, circa un giro completo, moltiplicano la lunghezza per $(1.0625)^{12.5} \approx 2.13$. La @fig:euler-vs-exact mostra la spirale.
:::

::: figure fig:euler-vs-exact {fig=a1-euler-vs-exact width=0.6}
Il metodo di Eulero per $\mathbf{x}' = J\mathbf{x}$ da $(1, 0)$ con passi $h = 0.25$ (punti, 25 passi) e $h = 0.1$ (la spirale interna, 63 passi), confrontato con i campioni esatti $e^{khJ}\mathbf{x}_0$ sulla circonferenza goniometrica (in colore). I passi esatti restano sulla circonferenza; quelli di Eulero la abbandonano.
:::

Per un sistema stabile il pericolo è un passo troppo grande. Per $x' = -10x$ il passo di Eulero moltiplica per $1 - 10h$, e l'iterazione è stabile solo per $h < 0.2$. Un passo $h = 0.3$ dà il fattore $-2$, e i numeri esplodono cambiando segno a ogni passo, benché ogni vera soluzione decada. Un sistema con autovalori di grandezze molto diverse, un [sistema rigido]{.idx}, costringe il metodo di Eulero a un $h$ minuscolo, e l'analisi numerica usa altri metodi per questi sistemi.

::: pitfall pit:dyn-transient (Stabile non significa piccolo)
La matrice $A = \begin{bmatrix} -1 & 20 \\ 0 & -1 \end{bmatrix}$ ha l'autovalore doppio $-1$, e $\mathbf{x}' = A\mathbf{x}$ è stabile. Ma $e^{tA} = e^{-t}\begin{bmatrix} 1 & 20t \\ 0 & 1 \end{bmatrix}$, e partendo da $(0, 1)$ la prima componente $20te^{-t}$ raggiunge $20/e \approx 7.4$ per $t = 1$ prima di decrescere. Gli autovalori decidono il comportamento a lungo termine, non la grandezza delle soluzioni lungo la strada.
:::

::: check chk:dyn-stability
1. $\mathbf{x}' = A\mathbf{x}$ è stabile per $A = \begin{bmatrix} -3 & 2 \\ 1 & -2 \end{bmatrix}$? $\mathbf{u}_{k+1} = A\mathbf{u}_k$ è stabile per la stessa $A$?
2. Per quali passi $h > 0$ il metodo di Eulero è stabile per $x' = -4x$?
3. Una matrice $2 \times 2$ ha traccia $-1$ e determinante $-6$. Quale tipo di ritratto ha $\mathbf{x}' = A\mathbf{x}$?
:::
