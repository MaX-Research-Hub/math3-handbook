---
title: Una velocità che varia
source: content/N9-partial-differential-equations/02-transport-characteristics/02-pfo-flow.md
source_hash: "58dedc82"
translator: agent
reviewed_by: ""
---

Un fiume scorre veloce al centro e lentamente sulle sponde. Supponi che la velocità dipenda dal luogo: $b \colon \mathbb{R}^n \to \mathbb{R}^n$ è un [[vector-field|campo vettoriale]] di classe $C^1$, e
$$ u_t + b(x) \cdot \nabla u = 0 . $$ {#eq:pfo-transport}
Una particella nel flusso si muove lungo una soluzione di $x' = b(x)$. La regola della catena dà
$$ \frac{d}{dt} u(x(t), t) = u_t + b(x(t)) \cdot \nabla u = 0 , $$
quindi anche qui $u$ è costante lungo la traiettoria di ogni particella.

::: definition def:pfo-characteristic (Curva caratteristica)
Una **curva caratteristica** dell'@eq:pfo-transport è una curva $t \mapsto (x(t), t)$ in $\mathbb{R}^n \times \mathbb{R}$ con $x'(t) = b(x(t))$. Risolvere un'equazione del primo ordine con un'equazione differenziale ordinaria lungo queste curve è il **metodo delle caratteristiche**.
:::

::: lean def:pfo-characteristic
:::

Sia $\varphi_t$ il [[ode-flow|flusso]] di $b$, in modo che $\varphi_t(\xi)$ sia la posizione al tempo $t$ della particella che parte da $\xi$.

::: theorem thm:pfo-transport (Trasporto con un flusso) {lean="none: Mathlib has no transport along the flow of a time-dependent vector field with the Jacobian of the flow"}
Sia $b \colon \mathbb{R}^n \to \mathbb{R}^n$ di classe $C^1$ e supponi che ogni soluzione massimale di $x' = b(x)$ esista per ogni $t \in \mathbb{R}$. Sia $g \in C^1(\mathbb{R}^n)$. Allora l'@eq:pfo-transport ha una e una sola soluzione $u$ di classe $C^1$ su $\mathbb{R}^n \times [0, \infty)$ con $u(x, 0) = g(x)$, vale a dire
$$ u(x, t) = g\big( \varphi_{-t}(x) \big) . $$ {#eq:pfo-flow-solution}
:::

::: proof
Unicità. Sia $u$ una soluzione e $\xi \in \mathbb{R}^n$. La curva $s \mapsto (\varphi_s(\xi), s)$ è caratteristica, quindi $u(\varphi_s(\xi), s)$ non dipende da $s \ge 0$, e
$$ u(\varphi_t(\xi), t) = g(\xi) \qquad (t \ge 0) . $$ {#eq:pfo-along}
Per il @thm:exu-flow, $\varphi_t$ è una biiezione di $\mathbb{R}^n$ con inversa $\varphi_{-t}$. Poni $\xi = \varphi_{-t}(x)$ e ottieni l'@eq:pfo-flow-solution.

Esistenza. Per il @cor:dep-ck con $k = 1$, l'applicazione $(t, \xi) \mapsto \varphi_t(\xi)$ è di classe $C^1$ su $\mathbb{R} \times \mathbb{R}^n$. Quindi la funzione $u$ dell'@eq:pfo-flow-solution è di classe $C^1$ e $u(x, 0) = g(x)$. Soddisfa l'@eq:pfo-along, poiché $\varphi_{-t}(\varphi_t(\xi)) = \xi$. Deriva l'@eq:pfo-along rispetto a $t$:
$$ u_t(\varphi_t(\xi), t) + b(\varphi_t(\xi)) \cdot \nabla u(\varphi_t(\xi), t) = 0 . $$
Ogni $(x, t)$ ha la forma $(\varphi_t(\xi), t)$, quindi l'@eq:pfo-transport vale in ogni punto.
:::

L'ipotesi sul flusso è soddisfatta quando $\lVert b(x) \rVert \le A + B \lVert x \rVert$ con costanti $A$ e $B$ (@prop:exu-linear-growth), in particolare quando $b$ è limitata. Se la velocità dipende anche dal tempo, la stessa dimostrazione funziona con l'applicazione soluzione di $x' = b(x, t)$ al posto di $\varphi_t$ (@cor:dep-ck copre questo caso).

Confrontiamo i due lati del metodo. L'equazione ordinaria $x' = b(x)$ può essere non lineare e difficile da risolvere, mentre l'@eq:pfo-transport è lineare in $u$. Un unico flusso risolve l'equazione di trasporto per tutti i valori iniziali $g$ insieme.

::: example ex:pfo-shear (Rotazione con taglio)
Sia $n = 2$ e $b(x) = \omega(|x|) (-x_2, x_1)$ con $\omega(r) = \frac{2}{1 + r^2}$. Una particella rimane sulla sua circonferenza $|x| = r$, poiché $x \cdot b(x) = 0$, e ruota con velocità angolare $\omega(r)$. Quindi $\varphi_t$ è la rotazione della circonferenza di raggio $r$ dell'angolo $\omega(r) t$. Il campo è di classe $C^1$ e $\lVert b(x) \rVert \le 2 \lVert x \rVert$, e il @thm:pfo-transport si applica. In coordinate polari, con $g = g(r, \theta)$, la soluzione è $u = g(r, \theta - \omega(r) t)$. Le particelle vicine al centro ruotano più velocemente di quelle esterne. La @fig:pfo-flow mostra come una fila rettilinea di particelle diventa una spirale.
:::

::: figure fig:pfo-flow {fig=n9-pfo-flow width=0.95}
Il flusso dell'@ex:pfo-shear ai tempi $0$, $1$ e $3$. Una fila di particelle sul segmento da $(0, 0)$ a $(3, 0)$ si trasforma in una spirale. Ogni particella rimane sulla sua circonferenza, e quelle interne ruotano più velocemente.
:::

Un'equazione stazionaria $b(x) \cdot \nabla u = 0$ non contiene il tempo, ma il metodo è lo stesso: $u$ è costante lungo le soluzioni di $x' = b(x)$. Anche queste curve in $\mathbb{R}^n$ si chiamano allora curve caratteristiche.

::: example ex:pfo-rotation (Rotazione)
Considera $xu_y - yu_x = 0$ nel piano. La velocità è $(-y, x)$, con traiettorie $(r \cos s, r \sin s)$. Quindi $u$ è costante su ogni circonferenza centrata nell'origine, e ogni soluzione $C^1$ nel piano ha la forma $u(x, y) = f(\sqrt{x^2 + y^2})$ con $f(r) = u(r, 0)$. I valori $f(r)$ sulla semiretta $x = r \ge 0$, $y = 0$ possono essere prescritti arbitrariamente, poiché ogni circonferenza la incontra una sola volta. Per una soluzione $C^1$, $f$ deve essere di classe $C^1$ con $f'(0) = 0$, poiché $u$ è differenziabile nell'origine e $u(-r, 0) = u(r, 0)$. I valori su tutto l'asse $x$ non possono essere prescritti liberamente: una circonferenza incontra l'asse in due punti, e $u(-r, 0) = u(r, 0)$ è imposto.
:::

::: pitfall pit:pfo-global (Un flusso che proviene dall'infinito)
Sia $u_t + x^2 u_x = 0$ sulla retta, con $u(x, 0) = 0$. Il campo $x^2$ è regolare, ma le sue soluzioni esplodono in tempo finito, come nell'@ex:exu-flow-quadratic. La funzione
$$ u(x, t) = \begin{cases} \big( t + \tfrac1x \big)^2 & \text{se } x < 0 \text{ e } t + \tfrac1x > 0 , \\ 0 & \text{altrimenti} \end{cases} $$
È una seconda soluzione di classe $C^1$ su $\mathbb{R} \times [0, \infty)$. Infatti $t + \frac1x$ è costante lungo le curve caratteristiche con $x < 0$. Inoltre $s \mapsto \max(s, 0)^2$ è di classe $C^1$ e $u = 0$ vicino a ogni punto $(0, t)$. Le curve per i punti con $x < -\frac1t$ non partono da $t = 0$: percorse all'indietro nel tempo, vanno a $-\infty$ prima di arrivarci. I valori iniziali non dicono niente su di loro.
:::

L'@alg:pfo-characteristics trasforma l'@eq:pfo-flow-solution in un calcolo. Segue la particella a ritroso da $(x, t)$ fino al tempo $0$, con il metodo classico di Runge-Kutta di ordine 4 (@prop:dep-rk4-order), e legge $g$ in quel punto.

::: algorithm alg:pfo-characteristics (La soluzione in un punto)
1. In ingresso: il campo $b$, il valore iniziale $g$, un punto $x$, un tempo $t > 0$ e un numero $N$ di passi
2. Poni $s = -t/N$ e $y = x$
3. Ripeti $N$ volte: calcola $k_1 = b(y)$, $k_2 = b(y + \frac s2 k_1)$, $k_3 = b(y + \frac s2 k_2)$ e $k_4 = b(y + sk_3)$, e poni $y = y + \frac s6 (k_1 + 2k_2 + 2k_3 + k_4)$
4. Restituisci $g(y)$
:::

```go file=examples/N9/transport/transport.go region=characteristics
y := append([]float64(nil), x...)
s := -t / float64(steps)
for k := 0; k < steps; k++ {
    k1 := b(y)
    k2 := b(along(y, s/2, k1))
    k3 := b(along(y, s/2, k2))
    k4 := b(along(y, s, k3))
    for i := range y {
        y[i] += s / 6 * (k1[i] + 2*k2[i] + 2*k3[i] + k4[i])
    }
}
return g(y)
```

Per $u_t + xu_x = 0$ la soluzione esatta è $g(xe^{-t})$. Con $g(x) = e^{-x^2}$, il punto $(2, 1)$ e $N = 10$ passi, il programma dà un errore inferiore a $10^{-6}$, e con $20$ passi l'errore è circa $16$ volte più piccolo. Non è necessaria una griglia, e il valore in un punto richiede una sola curva.

::: check chk:pfo-flow
1. Risolvi $u_t + u_x + 2yu_y = 0$ per $u(x, y, t)$ con $u(x, y, 0) = g(x, y)$.
2. Trova tutte le soluzioni $C^1$ di $2u_x + 3u_y = 0$ nel piano.
3. Nell'@ex:pfo-shear, una particella si trova in $(1, 0)$ al tempo $t = \pi$. Di quanti gradi ha ruotato da $t = 0$? Calcola $u(1, 0, \pi)$ per $g(x) = x_1$.
:::
