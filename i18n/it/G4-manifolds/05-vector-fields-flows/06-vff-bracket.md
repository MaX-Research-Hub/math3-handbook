---
title: La parentesi di Lie
source: content/G4-manifolds/05-vector-fields-flows/06-vff-bracket.md
source_hash: "316b8c04"
translator: agent
reviewed_by: ""
---

Per la @prop:vff-derivation, un campo liscio è una derivazione di $C^\infty(M)$. Due campi $X$ e $Y$ si possono comporre come operatori, $f \mapsto X(Yf)$, ma la composizione non è un campo: coinvolge derivate seconde. Su $\mathbb{R}^2$ siano $X = \partial/\partial x$ e $Y = x \, \partial/\partial y$. Allora
$$ X(Yf) = \frac{\partial}{\partial x}\Big( x \frac{\partial f}{\partial y} \Big) = \frac{\partial f}{\partial y} + x \frac{\partial^2 f}{\partial x \, \partial y} , \qquad Y(Xf) = x \frac{\partial^2 f}{\partial y \, \partial x} . $$
Le derivate seconde si cancellano nella differenza, e $X(Yf) - Y(Xf) = \partial f/\partial y$. Questo è di nuovo un campo.

::: definition def:vff-lie-bracket (Parentesi di Lie)
Siano $X$ e $Y$ campi vettoriali lisci su $M$. La loro **parentesi di Lie** $[X, Y]$ è l'operatore su $C^\infty(M)$ dato da
$$ [X, Y] f = X(Yf) - Y(Xf) . $$ {#eq:vff-bracket}
:::

::: lean def:vff-lie-bracket
:::

L'operatore $[X, Y]$ è lineare e soddisfa la regola del prodotto: quando si sviluppa $X(Y(fg)) - Y(X(fg))$, i termini con una derivata su ogni fattore si cancellano a coppie, come verificherai nell'@exr:vff-bracket-derivation. Quindi per la @prop:vff-derivation, $[X, Y]$ è un campo vettoriale liscio, la **parentesi di Lie di campi vettoriali** $X$ e $Y$. In un punto, $[X, Y]_p f = X_p(Yf) - Y_p(Xf)$.

::: proposition prop:vff-bracket-coordinates (La parentesi in coordinate) {lean="none: this library has not stated it yet"}
In una carta $(x^i)$ con $X = \sum_j X^j \, \partial/\partial x^j$ e $Y = \sum_j Y^j \, \partial/\partial x^j$,
$$ [X, Y] = \sum_{i=1}^n \sum_{j=1}^n \Big( X^j \frac{\partial Y^i}{\partial x^j} - Y^j \frac{\partial X^i}{\partial x^j} \Big) \frac{\partial}{\partial x^i} . $$ {#eq:vff-bracket-coordinates}
Per campi su un insieme aperto di $\mathbb{R}^n$, scritti come applicazioni in $\mathbb{R}^n$, questo è $[X, Y] = DY \, X - DX \, Y$.
:::

::: proof
Per l'@eq:tgt-components, la componente $i$ di $[X, Y]$ è $[X, Y] x^i = X(Y^i) - Y(X^i)$, e $X(Y^i) = \sum_j X^j \, \partial Y^i/\partial x^j$.
:::

Per $X = \partial/\partial x$ e $Y = x \, \partial/\partial y$, sopravvive solo il termine $X^1 \, \partial Y^2/\partial x = 1$, quindi $[X, Y] = \partial/\partial y$, come trovato sopra. I campi coordinati hanno parentesi $0$: $[\partial/\partial x^i, \partial/\partial x^j] f = \partial_i \partial_j \hat{f} - \partial_j \partial_i \hat{f} = 0$.

## Regole della parentesi

::: theorem thm:vff-bracket-jacobi (Proprietà della parentesi)
Siano $X$, $Y$, $Z$ campi vettoriali lisci su $M$ e $f, g \in C^\infty(M)$:

1. La parentesi è bilineare su $\mathbb{R}$ e $[Y, X] = -[X, Y]$.
2. Vale l'**identità di Jacobi**:
$$ [X, [Y, Z]] + [Y, [Z, X]] + [Z, [X, Y]] = 0 . $$ {#eq:vff-jacobi}
3. $[fX, gY] = fg \, [X, Y] + f \, (Xg) \, Y - g \, (Yf) \, X$.
4. Sia $F \colon M \to N$ liscia. Se $X_1$ e $X_2$ sono correlati con $F$ rispettivamente a $Y_1$ e $Y_2$, allora $[X_1, X_2]$ è correlato con $F$ a $[Y_1, Y_2]$.
:::

::: proof
1. Tutte e due le proprietà seguono subito dall'@eq:vff-bracket.
2. Sviluppa le tre parentesi su una funzione $h$. La prima è $XYZh - XZYh - YZXh + ZYXh$, dove $XYZh$ significa $X(Y(Zh))$. Le altre due si ottengono con il cambio ciclico $X \to Y \to Z \to X$:
$$ YZXh - YXZh - ZXYh + XZYh , \qquad ZXYh - ZYXh - XYZh + YXZh . $$
Ogni ordine dei sei termini in $X$, $Y$, $Z$ compare due volte, una volta con ognuno dei due segni, quindi la somma è $0$.
3. Applica $[fX, gY]$ a $h$. Per la regola del prodotto, $fX(gYh) = fg \, XYh + f \, (Xg) \, Yh$, e $gY(fXh) = gf \, YXh + g \, (Yf) \, Xh$. Poi sottrai.
4. Per il @lem:vff-related-functions usato due volte, $X_1 X_2 (f \circ F) = X_1 \big( (Y_2 f) \circ F \big) = (Y_1 Y_2 f) \circ F$. Sottrai la stessa cosa con $1$ e $2$ scambiati, e usa il @lem:vff-related-functions ancora una volta.
:::

::: lean thm:vff-bracket-jacobi
:::

La parte 4 dice che, per un diffeomorfismo, $F_*[X, Y] = [F_*X, F_*Y]$. Quindi la parentesi non dipende da una carta, benché l'@eq:vff-bracket-coordinates ne usi una. La parte 3 mostra che la parentesi non è lineare su $C^\infty(M)$: entrano le derivate di $f$ e $g$. Uno spazio vettoriale con un prodotto bilineare antisimmetrico che soddisfa l'@eq:vff-jacobi è un'algebra di Lie. Quindi $\mathfrak{X}(M)$ è un'algebra di Lie rispetto alla parentesi, di dimensione infinita quando $\dim M \ge 1$.

## I campi di rotazione della sfera

Per $\mathbf{a} \in \mathbb{R}^3$, sia $V_{\mathbf{a}}(\mathbf{x}) = \mathbf{a} \times \mathbf{x}$, il [[cross-product|prodotto vettoriale]] di A1. È il campo di velocità della rotazione attorno all'asse $\mathbf{a}$, ed è tangente a $S^2$, poiché $\mathbf{x} \cdot (\mathbf{a} \times \mathbf{x}) = 0$. I campi dell'@ex:vff-sphere-rotation sono $L_x = V_{\mathbf{e}_1} = (0, -z, y)$, $L_y = V_{\mathbf{e}_2} = (z, 0, -x)$ e $L_z = V_{\mathbf{e}_3} = (-y, x, 0)$.

::: proposition prop:vff-rotation-brackets (Parentesi dei campi di rotazione) {lean="none: this library has not stated it yet"}
Per $\mathbf{a}, \mathbf{b} \in \mathbb{R}^3$, $[V_{\mathbf{a}}, V_{\mathbf{b}}] = -V_{\mathbf{a} \times \mathbf{b}}$ su $\mathbb{R}^3$ e su $S^2$. In particolare
$$ [L_x, L_y] = -L_z , \qquad [L_y, L_z] = -L_x , \qquad [L_z, L_x] = -L_y . $$ {#eq:vff-rotation-brackets}
:::

::: proof
$V_{\mathbf{b}}$ è lineare, quindi $DV_{\mathbf{b}} \, \mathbf{v} = \mathbf{b} \times \mathbf{v}$. Per la @prop:vff-bracket-coordinates,
$$ [V_{\mathbf{a}}, V_{\mathbf{b}}](\mathbf{x}) = \mathbf{b} \times (\mathbf{a} \times \mathbf{x}) - \mathbf{a} \times (\mathbf{b} \times \mathbf{x}) . $$
Il prodotto vettoriale soddisfa la propria identità di Jacobi, $\mathbf{a} \times (\mathbf{b} \times \mathbf{x}) + \mathbf{b} \times (\mathbf{x} \times \mathbf{a}) + \mathbf{x} \times (\mathbf{a} \times \mathbf{b}) = \mathbf{0}$, che segue da $\mathbf{a} \times (\mathbf{b} \times \mathbf{c}) = (\mathbf{a} \cdot \mathbf{c})\mathbf{b} - (\mathbf{a} \cdot \mathbf{b})\mathbf{c}$. Con $\mathbf{x} \times \mathbf{a} = -\mathbf{a} \times \mathbf{x}$ ottieni $\mathbf{b} \times (\mathbf{a} \times \mathbf{x}) - \mathbf{a} \times (\mathbf{b} \times \mathbf{x}) = \mathbf{x} \times (\mathbf{a} \times \mathbf{b}) = -V_{\mathbf{a} \times \mathbf{b}}(\mathbf{x})$. Su $S^2$ i campi sono $\iota$-correlati ai campi di $\mathbb{R}^3$, quindi la parte 4 del @thm:vff-bracket-jacobi trasporta lì il risultato.
:::

Quindi la parentesi dei campi di rotazione è il prodotto vettoriale dei loro assi, a meno del segno. I campi $L_x$, $L_y$, $L_z$ generano un'algebra di Lie di dimensione $3$ dentro $\mathfrak{X}(S^2)$, l'algebra di Lie del gruppo delle rotazioni $SO(3)$. Il Capitolo 12 la ritrova e spiega il segno.

## La parentesi misura lo scarto dei flussi

Cammina lungo $X$ per il tempo $t$, poi lungo $Y$, poi indietro lungo $X$, poi indietro lungo $Y$. Se i flussi commutassero, ritorneresti al punto di partenza. Per $X = \partial/\partial x$ e $Y = x \, \partial/\partial y$ non è così. Da $(x_0, y_0)$ le quattro tappe portano a
$$ (x_0 + t, \, y_0) , \quad (x_0 + t, \, y_0 + t(x_0 + t)) , \quad (x_0, \, y_0 + t(x_0 + t)) , \quad (x_0, \, y_0 + t(x_0 + t) - tx_0) , $$
e l'ultimo punto è $(x_0, y_0 + t^2)$. Lo scarto è $t^2 \, \partial/\partial y = t^2 [X, Y]$, come mostra il riquadro (a) della @fig:vff-bracket-gap.

::: proposition prop:vff-bracket-gap (Lo scarto di quattro flussi) {lean="none: the statement uses the maximal flow of a vector field, which this library has not defined yet"}
Siano $X$ e $Y$ campi lisci su $M$ con flussi $\theta$ e $\psi$, e sia $p \in M$. Per $|t|$ sufficientemente piccolo il punto
$$ c(t) = \psi_{-t} \circ \theta_{-t} \circ \psi_t \circ \theta_t(p) $$
è definito e, in una carta in $p$,
$$ \hat{c}(t) = \hat{p} + t^2 \, [X, Y]^\wedge(\hat{p}) + O(t^3) , $$ {#eq:vff-gap}
dove $\hat{p}$ e $[X, Y]^\wedge$ sono il punto e le componenti della parentesi nella carta.
:::

::: proof
Sia $K$ un intorno compatto di $p$. Per il @lem:vff-uniform-time per tutti e due i campi e per la continuità dei flussi, i quattro punti seguenti sono definiti e restano in $K$ per $|t|$ sufficientemente piccolo. Lavoriamo nella carta, e scriviamo $\mathbf{a} = X(\hat{p})$, $\mathbf{b} = Y(\hat{p})$, $A = DX(\hat{p})$ e $B = DY(\hat{p})$, con i campi come applicazioni in $\mathbb{R}^n$. Poiché $\theta$ è liscia, il teorema di Taylor in $t$ dà
$$ \theta_t(\mathbf{x}) = \mathbf{x} + t \, X(\mathbf{x}) + \tfrac{t^2}{2} \, DX(\mathbf{x}) X(\mathbf{x}) + O(t^3) , $$
uniformemente per $\mathbf{x}$ vicino a $\hat{p}$, poiché $\frac{d^2}{dt^2} \theta_t(\mathbf{x}) = DX(\theta_t(\mathbf{x})) \, X(\theta_t(\mathbf{x}))$. Lo stesso vale per $\psi$ e $Y$. Ognuno dei quattro punti seguenti è $\hat{p} + O(t)$, quindi $X$ e $Y$ lì sono $\mathbf{a}$ e $\mathbf{b}$ più $A$ e $B$ applicati allo spostamento, più $O(t^2)$. Teniamo i termini fino a $t^2$:
$$ \begin{aligned} \mathbf{x}_1 = \theta_t(\hat{p}) &= \hat{p} + t\mathbf{a} + \tfrac{t^2}{2} A\mathbf{a} , \\ \mathbf{x}_2 = \psi_t(\mathbf{x}_1) &= \mathbf{x}_1 + t(\mathbf{b} + tB\mathbf{a}) + \tfrac{t^2}{2} B\mathbf{b} = \hat{p} + t(\mathbf{a} + \mathbf{b}) + t^2 \big( \tfrac12 A\mathbf{a} + B\mathbf{a} + \tfrac12 B\mathbf{b} \big) , \\ \mathbf{x}_3 = \theta_{-t}(\mathbf{x}_2) &= \mathbf{x}_2 - t\big( \mathbf{a} + tA(\mathbf{a} + \mathbf{b}) \big) + \tfrac{t^2}{2} A\mathbf{a} = \hat{p} + t\mathbf{b} + t^2 \big( B\mathbf{a} - A\mathbf{b} + \tfrac12 B\mathbf{b} \big) , \\ \mathbf{x}_4 = \psi_{-t}(\mathbf{x}_3) &= \mathbf{x}_3 - t(\mathbf{b} + tB\mathbf{b}) + \tfrac{t^2}{2} B\mathbf{b} = \hat{p} + t^2 (B\mathbf{a} - A\mathbf{b}) , \end{aligned} $$
ognuno a meno di $O(t^3)$. Per la @prop:vff-bracket-coordinates, $B\mathbf{a} - A\mathbf{b} = DY \, X - DX \, Y = [X, Y]^\wedge(\hat{p})$.
:::

Quindi la parentesi è lo scarto del secondo ordine dei flussi. I termini del primo ordine $t\mathbf{a}$ e $t\mathbf{b}$ si cancellano per due campi qualsiasi, e la parentesi è ciò che resta. Per i campi $\partial/\partial x$ e $x \, \partial/\partial y$ il termine d'errore $O(t^3)$ si annulla. Per i campi di rotazione $L_x$ e $L_y$ non è così, e lo scarto è $t^2 [L_x, L_y] = -t^2 L_z$ solo al secondo ordine. Il riquadro (b) della @fig:vff-bracket-gap lo misura.

::: figure fig:vff-bracket-gap {fig=g4-vff-bracket-gap width=1.0}
(a) Le quattro tappe lungo $X = \partial/\partial x$, $Y = x \, \partial/\partial y$, $-X$ e $-Y$ da $p = (0.3, 0.2)$, ognuna per il tempo $t = 0.8$. Il cammino manca $p$ di uno scarto $(0, t^2) = (0, 0.64)$. (b) Per $L_x$ e $L_y$ in $(0.3, -0.5, 0.7)$, la lunghezza dello scarto in funzione di $t$ per $t = 0.2/2^k$, $k = 0, \dots, 5$, su scale logaritmiche. I punti stanno su una retta di pendenza $2$.
:::

C'è un secondo modo di vedere la parentesi. Il flusso $\theta_{-t}$ trasporta il vettore $Y$ in $\theta_t(p)$ al punto $p$. La derivata del risultato è la parentesi.

::: proposition prop:vff-lie-derivative (La parentesi come derivata lungo un flusso) {lean="none: the statement uses the maximal flow of a vector field, which this library has not defined yet"}
Siano $X$ e $Y$ campi lisci su $M$, sia $\theta$ il flusso di $X$, e sia $p \in M$. Allora
$$ [X, Y]_p = \frac{d}{dt}\Big|_{t = 0} \, d(\theta_{-t})_{\theta_t(p)} \big( Y_{\theta_t(p)} \big) . $$ {#eq:vff-lie-derivative}
:::

::: proof
I vettori a destra stanno in $T_pM$, e in una carta sono lisci in $t$. Con la notazione della dimostrazione precedente, $D\theta_{-t}(\mathbf{x}) = I - t \, DX(\mathbf{x}) + O(t^2)$, poiché $\frac{\partial}{\partial t} D\theta_t(\mathbf{x}) = DX(\theta_t(\mathbf{x})) \, D\theta_t(\mathbf{x})$. In $\mathbf{x} = \theta_t(\hat{p}) = \hat{p} + t\mathbf{a} + O(t^2)$ si ha $Y(\mathbf{x}) = \mathbf{b} + tB\mathbf{a} + O(t^2)$. Quindi il vettore è $(I - tA)(\mathbf{b} + tB\mathbf{a}) + O(t^2) = \mathbf{b} + t(B\mathbf{a} - A\mathbf{b}) + O(t^2)$, la cui derivata in $t = 0$ è $B\mathbf{a} - A\mathbf{b}$.
:::

## Flussi che commutano

La parentesi stabilisce se due flussi commutano. Lo enunciamo per campi completi; l'@exr:vff-commuting-local elimina questa ipotesi vicino a un punto.

::: theorem thm:vff-commuting-flows (Flussi che commutano) {lean="none: the statement uses the maximal flow of a vector field, which this library has not defined yet"}
Siano $X$ e $Y$ campi lisci completi su $M$ con flussi $\theta$ e $\psi$. Le seguenti condizioni sono equivalenti.

1. $[X, Y] = 0$.
2. Ogni $\theta_t$ trasporta $Y$ in se stesso: $(\theta_t)_* Y = Y$ per ogni $t$.
3. I flussi commutano: $\theta_t \circ \psi_s = \psi_s \circ \theta_t$ per ogni $s, t$.
:::

::: proof
1 implica 2. Fissato $p$, poni $V(t) = d(\theta_{-t})_{\theta_t(p)}\big( Y_{\theta_t(p)} \big) \in T_pM$. Sia $q = \theta_t(p)$. Per la legge di gruppo e la regola della catena, $V(t + h) = d(\theta_{-t})_q \Big( d(\theta_{-h})_{\theta_h(q)}\big( Y_{\theta_h(q)} \big) \Big)$. L'applicazione lineare $d(\theta_{-t})_q$ non dipende da $h$, quindi per l'@eq:vff-lie-derivative in $q$, $V'(t) = d(\theta_{-t})_q \big( [X, Y]_q \big) = 0$. Quindi $V(t) = V(0) = Y_p$. Per l'@eq:vff-pushforward, $V(t)$ è il valore di $(\theta_{-t})_* Y$ in $p$, quindi $(\theta_{-t})_* Y = Y$ per ogni $t$.

2 implica 1. Per la 2 e l'@eq:vff-pushforward, il vettore nell'@eq:vff-lie-derivative è $\big( (\theta_{-t})_* Y \big)_p = Y_p$ per ogni $t$, quindi la sua derivata $[X, Y]_p$ è $0$.

2 implica 3. Per la 2, $Y$ è $\theta_t$-correlato a se stesso. Per la @prop:vff-related-flows, $\theta_t$ trasporta il flusso di $Y$ in se stesso: $\theta_t \circ \psi_s = \psi_s \circ \theta_t$.

3 implica 2. Deriva $\theta_t(\psi_s(p)) = \psi_s(\theta_t(p))$ rispetto a $s$ in $s = 0$. La regola della catena dà $d(\theta_t)_p(Y_p) = Y_{\theta_t(p)}$.
:::

Per $\partial/\partial x$ e $\partial/\partial y$ i flussi sono le traslazioni, che commutano. Per $\partial/\partial x$ e $x \, \partial/\partial y$ non commutano, e non commutano nemmeno per le rotazioni attorno a due assi di $\mathbb{R}^3$. Ruotare un libro di un quarto di giro attorno a un asse e poi attorno a un altro dà una posizione diversa rispetto all'ordine inverso.

## Calcolare una parentesi

La parentesi si può calcolare dall'@eq:vff-bracket-coordinates con derivate numeriche, e confrontare con lo scarto della @prop:vff-bracket-gap.

::: algorithm alg:vff-bracket (Una parentesi e lo scarto dei flussi)
In ingresso: campi lisci $X$ e $Y$ su un insieme aperto di $\mathbb{R}^n$, un punto $\mathbf{x}$, un passo $h$ e un tempo $t$.

1. Calcola $DY(\mathbf{x}) X(\mathbf{x})$ e $DX(\mathbf{x}) Y(\mathbf{x})$ con differenze centrali al passo $h$, e restituisci la loro differenza come $[X, Y](\mathbf{x})$.
2. Segui $X$, $Y$, $-X$ e $-Y$ da $\mathbf{x}$ per il tempo $t$ ognuno con l'@alg:vff-flow, e restituisci come scarto il punto finale meno $\mathbf{x}$.

In uscita: $[X, Y](\mathbf{x})$, con un errore dell'ordine di $h^2$, e lo scarto, che è $t^2 [X, Y](\mathbf{x}) + O(t^3)$.
:::

```go file=examples/G4/flow/flow.go region=bracket
// Bracket returns the Lie bracket [X, Y](x) = DY(x) X(x) - DX(x) Y(x) in coordinates, with the derivatives of the
// fields along X(x) and Y(x) by central differences with the step h.
func Bracket(X, Y Field, x []float64, h float64) []float64 {
    dyx := directional(Y, x, X(x), h)
    dxy := directional(X, x, Y(x), h)
    out := make([]float64, len(x))
    for i := range x {
        out[i] = dyx[i] - dxy[i]
    }
    return out
}

// directional returns DF(x) v = (F(x + hv) - F(x - hv))/(2h) for a field F.
func directional(F Field, x, v []float64, h float64) []float64 {
    p, m := F(axpy(x, h, v)), F(axpy(x, -h, v))
    out := make([]float64, len(x))
    for i := range x {
        out[i] = (p[i] - m[i]) / (2 * h)
    }
    return out
}

// Gap returns the point reached from x by following X, Y, -X and -Y for the time t each, minus x: the gap
// theta^Y_{-t} theta^X_{-t} theta^Y_t theta^X_t (x) - x, which is t^2 [X, Y](x) + O(t^3). Each flow takes n steps.
func Gap(X, Y Field, x []float64, t float64, n int) []float64 {
    y := Flow(X, x, t, n)
    y = Flow(Y, y, t, n)
    y = Flow(X, y, -t, n)
    y = Flow(Y, y, -t, n)
    return axpy(y, -1, x)
}
```

I test verificano che $[\partial/\partial x, x \, \partial/\partial y] = \partial/\partial y$ in $(0.4, -1.2)$, e che $[L_x, L_y] = -L_z$ in $(0.3, -0.5, 0.7)$, tutti e due con precisione $10^{-9}$. Lo scarto di $\partial/\partial x$ e $x \, \partial/\partial y$ nell'origine per $t = 0.3$ è $(0, 0.09)$ con precisione $10^{-12}$, come calcolato sopra. Per $L_x$ e $L_y$ in $(0.3, -0.5, 0.7)$, con $50$ passi per ogni flusso, l'errore $\lvert \mathrm{gap}/t^2 - [L_x, L_y] \rvert$ è

| $t$ | $0.2$ | $0.1$ | $0.05$ | $0.025$ |
| --- | --- | --- | --- | --- |
| errore | $0.090874$ | $0.047944$ | $0.024611$ | $0.012465$ |

Si dimezza insieme a $t$, come predice il termine $O(t^3)$ dell'@eq:vff-gap.

::: check chk:vff-bracket
1. Calcola $[x \, \partial/\partial y, \ y \, \partial/\partial x]$ su $\mathbb{R}^2$.
2. Calcola $[\partial/\partial x, \ e^x \, \partial/\partial y]$, e lo scarto dei quattro flussi dall'origine.
3. Usa l'@eq:vff-rotation-brackets per trovare $[L_x, [L_x, L_y]]$, e verifica l'identità di Jacobi per $L_x$, $L_y$ e $L_z$.
:::
