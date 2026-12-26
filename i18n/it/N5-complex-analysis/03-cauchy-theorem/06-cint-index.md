---
title: L'indice di una curva
source: content/N5-complex-analysis/03-cauchy-theorem/06-cint-index.md
source_hash: "b3fedf39"
translator: agent
reviewed_by: ""
---

L'integrale di $1/(z - a)$ lungo una curva chiusa è $2\pi i$ volte un numero intero. Il numero intero conta quante volte la curva compie un giro attorno ad $a$, ed è il [[winding-number|numero di avvolgimento]] di N2, Capitolo 12. In analisi complessa viene chiamato indice.

## La definizione

::: definition def:cint-index (Indice di una curva chiusa)
Sia $\gamma$ una curva chiusa liscia a tratti, e sia $a \in \mathbb{C} \setminus \gamma^*$. L'**indice di una curva chiusa** $\gamma$ rispetto ad $a$ è
$$ n(\gamma, a) = \frac{1}{2\pi i} \oint_\gamma \frac{dz}{z - a} . $$ {#eq:cint-index}
:::

::: lean def:cint-index
:::

Per la @prop:cint-circle-powers, $n(C(a, r), a) = 1$. La curva $a + r e^{ikt}$ su $[0, 2\pi]$, per un intero $k$, ha indice $k$ rispetto ad $a$. La curva inversa ha indice opposto, e l'indice di una curva chiusa ottenuta incollando curve chiuse è la somma degli indici, per la @prop:cint-reparametrization.

Scrivi $z - a = X + iY$ lungo la curva. Allora $\frac{dz}{z - a} = \frac{X \, dX + Y \, dY}{X^2 + Y^2} + i \, \frac{X \, dY - Y \, dX}{X^2 + Y^2}$. La parte reale è il gradiente di $\log |z - a|$, quindi il suo integrale lungo una curva chiusa è $0$ per il @thm:gradient-theorem. La parte immaginaria è il campo angolare di N2 con centro $a$ (@def:angle-field). Perciò
$$ n(\gamma, a) = w(\gamma, a) , $$ {#eq:cint-index-winding}
dove $w$ è il numero di avvolgimento della @def:winding-number, e l'indice è un intero per il @thm:winding-integer. La dimostrazione che segue non richiede N2.

## Tre proprietà

::: theorem thm:cint-index-integer (Proprietà dell'indice) {lean="none: Mathlib has no winding number of a closed curve in the plane"}
Sia $\gamma$ una curva chiusa liscia a tratti.

1. Per ogni $a \notin \gamma^*$, l'indice $n(\gamma, a)$ è un intero.
2. La funzione $a \mapsto n(\gamma, a)$ è costante su ogni componente dell'insieme aperto $\mathbb{C} \setminus \gamma^*$.
3. È $0$ sulla componente non limitata di $\mathbb{C} \setminus \gamma^*$.
:::

::: proof
Punto 1. Sia $\gamma \colon [\alpha, \beta] \to \mathbb{C}$, e sia
$$ h(t) = \int_\alpha^t \frac{\gamma'(s)}{\gamma(s) - a} \, ds , \qquad \varphi(t) = e^{-h(t)} \big( \gamma(t) - a \big) . $$
La funzione $h$ è continua, e $h' = \gamma'/(\gamma - a)$ su ogni tratto liscio. Lì
$$ \varphi'(t) = e^{-h(t)} \big( -h'(t) (\gamma(t) - a) + \gamma'(t) \big) = 0 . $$
Quindi $\varphi$ è costante su ogni tratto e, essendo continua, è costante su $[\alpha, \beta]$. Allora $e^{-h(\beta)} (\gamma(\beta) - a) = \gamma(\alpha) - a$. Poiché $\gamma(\beta) = \gamma(\alpha) \ne a$, si ottiene $e^{h(\beta)} = 1$. Per il @thm:cps-exp-periodic, $h(\beta) \in 2\pi i \mathbb{Z}$, e $h(\beta) = 2\pi i \, n(\gamma, a)$.

Punto 2. L'insieme $V = \mathbb{C} \setminus \gamma^*$ è aperto, poiché $\gamma^*$ è compatto. Sia $a \in V$ e sia $\delta$ la distanza di $a$ da $\gamma^*$, che è positiva. Per $|b - a| < \delta/2$ e $z \in \gamma^*$ si ha $|z - b| > \delta/2$, e
$$ \Big| \frac{1}{z - b} - \frac{1}{z - a} \Big| = \frac{|b - a|}{|z - b| \, |z - a|} \le \frac{2 |b - a|}{\delta^2} . $$
Per la stima con la lunghezza, $|n(\gamma, b) - n(\gamma, a)| \le \frac{L(\gamma)}{2\pi} \cdot \frac{2|b - a|}{\delta^2}$. Quindi l'indice è una funzione continua su $V$ a valori interi. Una componente $E$ di $V$ è connessa (@thm:mcon-components). Se l'indice assumesse due valori su $E$, assumerebbe un valore intermedio che non è intero (@cor:mcon-ivt). Quindi è costante su $E$.

Punto 3. Sia $\gamma^* \subseteq D(0, R)$. L'insieme $\{ |a| > R \}$ è connesso e sta in $V$, quindi sta in una sola componente, quella non limitata. Ogni altra componente sta in $D(0, R)$. Per $|a| > R$ si ha $|z - a| \ge |a| - R$ su $\gamma^*$, e
$$ |n(\gamma, a)| \le \frac{L(\gamma)}{2\pi (|a| - R)} \to 0 \qquad (|a| \to \infty) . $$
Un intero costante su una componente e tendente a $0$ è $0$.
:::

A meno della costante $\log(\gamma(\alpha) - a)$, la funzione $h$ nella dimostrazione è un logaritmo di $\gamma(t) - a$ che varia in modo continuo lungo la curva. La sua parte immaginaria è una scelta continua dell'angolo, e la sua variazione totale è $2\pi$ volte l'indice. La @fig:cint-index mostra una curva e gli indici delle componenti del suo complementare.

::: figure fig:cint-index {fig=n5-cint-index width=0.5}
La curva $\gamma(t) = e^{2it} + 0.8 \, e^{it}$, $0 \le t \le 2\pi$, che avvolge due volte $0$. Il suo complementare ha tre componenti. L'indice è $2$ nel piccolo cappio interno che contiene $0$, $1$ nella regione tra i due cappi, e $0$ sulla componente non limitata. Il colore si scurisce all'aumentare dell'indice.
:::

::: example ex:cint-index-circle (L'indice di una circonferenza)
Per la circonferenza $C(c, r)$ il disco aperto $D(c, r)$ è un sottoinsieme connesso del complementare, e contiene $c$. Quindi $n(C(c, r), a) = n(C(c, r), c) = 1$ per $|a - c| < r$. L'insieme $|a - c| > r$ è la componente non limitata, dove l'indice è $0$. Perciò $\oint_{C(c, r)} \frac{dz}{z - a} = 2\pi i$ per ogni $a$ interno alla circonferenza, non solo per il suo centro.
:::

Per una curva chiusa semplice, il teorema di Jordan (@thm:jordan-curve) dice che il complementare ha esattamente due componenti. L'indice è allora $0$ all'esterno e $1$ o $-1$ all'interno, un fatto di cui questo volume non ha bisogno. Per le curve nei nostri esempi, l'indice si può leggere da un disegno. Traccia una semiretta da $a$ che intersechi la curva in un numero finito di punti, senza mai esserle tangente. Conta come $+1$ gli incroci in cui la curva passa da destra a sinistra, visti da $a$, e come $-1$ gli altri. La somma è l'indice.

## L'indice di un poligono

Per un poligono chiuso $[v_0, v_1, \dots, v_{m-1}, v_0]$ che non passa per $a$, l'indice si può calcolare senza un integrale. Lungo il segmento $[v_j, v_{j+1}]$ l'angolo di $z - a$ varia di meno di $\pi$ in valore assoluto. Quindi la variazione è l'argomento principale
$$ \theta_j = \operatorname{Arg} \frac{v_{j+1} - a}{v_j - a} \in (-\pi, \pi) . $$
L'indice è $\frac{1}{2\pi} \sum_j \theta_j$, che è un intero.

::: algorithm alg:cint-index (Indice di un poligono tramite gli angoli di rotazione)
1. dati i vertici $v_0, \dots, v_{m-1}$ di un poligono chiuso e un punto $a$
2. poni $s = 0$
3. per $j = 0, 1, \dots, m - 1$, con $v_m = v_0$
4. | se $a$ appartiene a $[v_j, v_{j+1}]$, fermati con un errore
5. | aggiungi $\operatorname{Arg} \big( (v_{j+1} - a)/(v_j - a) \big)$ a $s$
6. restituisci l'intero più vicino a $s / 2\pi$
:::

Il ciclo calcola l'argomento principale con `cmplx.Phase`.

```go file=examples/N5/contour/contour.go region=index
total := 0.0
for j := 0; j < n; j++ {
    p, q := v[j]-a, v[(j+1)%n]-a
    if onSegment(p, q) {
        return 0, ErrOnCurve
    }
    total += cmplx.Phase(q / p)
}
return int(math.Round(total / (2 * math.Pi))), nil
```

L'arrotondamento finale elimina gli errori di arrotondamento della somma. Una curva può essere sostituita da un poligono passante per molti suoi punti. Se il poligono resta vicino alla curva, a una distanza dalla curva minore di quella di $a$, i due hanno lo stesso indice, per l'@exr:cint-close-curves. Per la curva della @fig:cint-index, un poligono con $400$ vertici dà gli indici $2$, $1$ e $0$ nei punti $0$, $1.2$ e $3$.

::: check chk:cint-index
1. Trova $n(\gamma, 0)$ per $\gamma(t) = 2e^{-3it}$, $0 \le t \le 2\pi$.
2. Sia $\gamma = C(0, 1)$. Calcola $\oint_\gamma \frac{dz}{z - \frac12}$ e $\oint_\gamma \frac{dz}{z - 2}$ senza una parametrizzazione.
3. Per il poligono quadrato $[1, i, -1, -i, 1]$ e $a = 0$, elenca i quattro angoli $\theta_j$ dell'@alg:cint-index.
:::
