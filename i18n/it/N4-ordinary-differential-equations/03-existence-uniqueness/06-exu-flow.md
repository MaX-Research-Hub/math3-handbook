---
title: Il flusso
source: content/N4-ordinary-differential-equations/03-existence-uniqueness/06-exu-flow.md
source_hash: "193d4130"
translator: agent
reviewed_by: ""
---

N2 ha chiamato *linea di flusso* (@def:flow-line) una curva la cui velocità è un dato campo vettoriale. Per un campo che non dipende dal tempo, i teoremi di questo capitolo dicono che ogni punto appartiene a una sola linea di flusso massimale. Far muovere ogni punto lungo la sua linea di flusso per lo stesso intervallo di tempo definisce un'applicazione dello spazio in sé. Questa sezione studia tali applicazioni.

## Sistemi autonomi

Sia $W \subseteq \mathbb{R}^n$ aperto e sia $\mathbf{f} \colon W \to \mathbb{R}^n$ localmente lipschitziana. Il sistema
$$ \mathbf{x}' = \mathbf{f}(\mathbf{x}) $$ {#eq:exu-autonomous}
è autonomo, come nel Capitolo 1: il membro di destra non dipende da $t$. È un sistema su $U = \mathbb{R} \times W$, e il membro di destra è localmente lipschitziano lì. Come per una singola equazione, una traslazione nel tempo manda soluzioni in soluzioni: se $\mathbf{x}$ risolve @eq:exu-autonomous su $J$, allora $t \mapsto \mathbf{x}(t + s)$ la risolve su $J - s$. Una traslazione di una soluzione massimale è massimale. Quindi la soluzione massimale con $\mathbf{x}(t_0) = \boldsymbol{\xi}$ è la traslata nel tempo, di $t_0$, di quella con $\mathbf{x}(0) = \boldsymbol{\xi}$, e basta partire dal tempo $0$.

::: definition def:exu-flow (Il flusso)
Per $\boldsymbol{\xi} \in W$ sia $J(\boldsymbol{\xi})$ l'intervallo massimale della soluzione dell'@eq:exu-autonomous con $\mathbf{x}(0) = \boldsymbol{\xi}$, e sia $\varphi_t(\boldsymbol{\xi})$ il valore di questa soluzione al tempo $t \in J(\boldsymbol{\xi})$. L'applicazione $(t, \boldsymbol{\xi}) \mapsto \varphi_t(\boldsymbol{\xi})$, sull'insieme $\Omega$ delle coppie con $\boldsymbol{\xi} \in W$ e $t \in J(\boldsymbol{\xi})$, è il **flusso** dell'@eq:exu-autonomous. L'applicazione $\varphi_t$ è l'applicazione al tempo $t$.
:::

::: lean def:exu-flow
:::

Quindi $t \mapsto \varphi_t(\boldsymbol{\xi})$ è la soluzione massimale per $\boldsymbol{\xi}$, e $\boldsymbol{\xi} \mapsto \varphi_t(\boldsymbol{\xi})$ fa muovere tutti i punti per un tempo $t$. L'applicazione al tempo $t$ è definita sui punti $\boldsymbol{\xi}$ con $t \in J(\boldsymbol{\xi})$. Quando tutte le soluzioni esistono per ogni tempo, $\Omega = \mathbb{R} \times W$, e ogni $\varphi_t$ è definita su tutto $W$.

::: example ex:exu-flow-quadratic (Il flusso di $x' = x^2$)
Per $x' = x^2$ su $W = \mathbb{R}$, @ex:exu-quadratic-maximal dà
$$ \varphi_t(\xi) = \frac{\xi}{1 - t\xi} , \qquad J(\xi) = \begin{cases} (-\infty, 1/\xi) & \xi > 0 , \\ \mathbb{R} & \xi = 0 , \\ (1/\xi, \infty) & \xi < 0 . \end{cases} $$
Per $t > 0$ l'applicazione al tempo $t$ è definita su $(-\infty, 1/t)$ e manda questo intervallo su $(-1/t, \infty)$. Un calcolo diretto dà $\varphi_s(\varphi_t(\xi)) = \xi/(1 - (s + t)\xi) = \varphi_{s + t}(\xi)$ ovunque entrambi i membri siano definiti.
:::

## La proprietà di gruppo

::: theorem thm:exu-flow (Proprietà del flusso)
Sia $\mathbf{f} \colon W \to \mathbb{R}^n$ localmente lipschitziana, con flusso $\varphi$. Allora:

1. $\varphi_0(\boldsymbol{\xi}) = \boldsymbol{\xi}$ per ogni $\boldsymbol{\xi} \in W$.
2. Sia $\boldsymbol{\xi} \in W$ e $s \in J(\boldsymbol{\xi})$. Allora $J(\varphi_s(\boldsymbol{\xi})) = J(\boldsymbol{\xi}) - s$, e
$$ \varphi_t(\varphi_s(\boldsymbol{\xi})) = \varphi_{t + s}(\boldsymbol{\xi}) \qquad \text{per ogni } t \in J(\boldsymbol{\xi}) - s . $$ {#eq:exu-group}
3. Se $J(\boldsymbol{\xi}) = \mathbb{R}$ per ogni $\boldsymbol{\xi} \in W$, allora ogni $\varphi_t$ è una biiezione di $W$ su sé stessa, con inversa $\varphi_{-t}$.
:::

::: proof
La parte 1 è la condizione iniziale. Per la parte 2, sia $\boldsymbol{\eta} = \varphi_s(\boldsymbol{\xi})$. L'applicazione $\mathbf{y}(t) = \varphi_{t + s}(\boldsymbol{\xi})$ è una traslazione della soluzione massimale per $\boldsymbol{\xi}$, quindi è una soluzione massimale, su $J(\boldsymbol{\xi}) - s$. Il suo valore in $t = 0$ è $\boldsymbol{\eta}$. Per il @thm:exu-maximal esiste una sola soluzione massimale con $\mathbf{x}(0) = \boldsymbol{\eta}$, quindi $\mathbf{y}$ è quella. Quindi il suo intervallo $J(\boldsymbol{\xi}) - s$ è $J(\boldsymbol{\eta})$, e $\varphi_t(\boldsymbol{\eta}) = \mathbf{y}(t) = \varphi_{t + s}(\boldsymbol{\xi})$.

Per la parte 3, la parte 2 con $t = -s$ dà $\varphi_{-s}(\varphi_s(\boldsymbol{\xi})) = \varphi_0(\boldsymbol{\xi}) = \boldsymbol{\xi}$ per ogni $s$ e ogni $\boldsymbol{\xi}$. Con $-s$ al posto di $s$ si ha anche $\varphi_s(\varphi_{-s}(\boldsymbol{\xi})) = \boldsymbol{\xi}$. Quindi $\varphi_s$ e $\varphi_{-s}$ sono applicazioni inverse di $W$.
:::

Quando tutte le soluzioni esistono per ogni tempo, le applicazioni $\varphi_t$ formano un gruppo rispetto alla composizione, e $t \mapsto \varphi_t$ trasforma la somma dei tempi in composizione di applicazioni. Per il sistema lineare $\mathbf{x}' = A\mathbf{x}$ del Capitolo 2 il flusso è $\varphi_t(\boldsymbol{\xi}) = e^{tA}\boldsymbol{\xi}$, e l'@eq:exu-group è la regola $e^{(t + s)A} = e^{tA}e^{sA}$ dell'@eq:lsys-group.

Il flusso del campo opposto è il flusso indietro nel tempo. Se $\mathbf{x}$ risolve $\mathbf{x}' = \mathbf{f}(\mathbf{x})$, allora $\mathbf{y}(t) = \mathbf{x}(-t)$ risolve $\mathbf{y}' = -\mathbf{f}(\mathbf{y})$. Quindi il flusso $\psi$ di $-\mathbf{f}$ è $\psi_t = \varphi_{-t}$, sugli intervalli riflessi. Un enunciato su $t \to \omega_+$ per il campo $-\mathbf{f}$ è un enunciato su $t \to \omega_-$ per $\mathbf{f}$, e spesso dimostriamo solo uno dei due.

Il Capitolo 4 dimostra che l'insieme $\Omega$ è aperto e che $\varphi$ è continua su di esso, e di classe $C^1$ quando lo è $\mathbf{f}$. Per un campo con costante di Lipschitz globale $L$ la continuità segue dal @thm:cmap-dependence: due soluzioni che partono da $\boldsymbol{\xi}$ e $\boldsymbol{\eta}$ soddisfano $\lVert \varphi_t(\boldsymbol{\xi}) - \varphi_t(\boldsymbol{\eta}) \rVert \le e^{L|t|} \lVert \boldsymbol{\xi} - \boldsymbol{\eta} \rVert$. La @fig:exu-flow-map mostra un'applicazione al tempo $t$ del pendolo: sposta un disco di stati iniziali e lo deforma, ma ne conserva l'area.

::: figure fig:exu-flow-map {fig=n4-exu-flow-map width=0.85}
Il flusso del pendolo $x_1' = x_2$, $x_2' = -\sin x_1$ trasforma il disco di raggio $0.3$ centrato in $(0, 1.5)$ (grigio) nelle sue immagini ai tempi $1$, $2$ e $3$ (blu, arancione, verde). Le curve sottili sono le orbite del centro e di due punti del bordo. I punti vicini alla separatrice per $(\pm\pi, 0)$ si muovono più lentamente degli altri, così il disco si allunga lungo le orbite. Le quattro regioni hanno la stessa area, come dimostra il Capitolo 4 con la formula di Liouville.
:::

La figura è stata calcolata con l'algoritmo seguente, che i capitoli successivi usano per i loro ritratti di fase. Applica l'applicazione al tempo $t$ a una griglia di punti iniziali, oppure ai punti di una curva, con il classico metodo di Runge-Kutta (@alg:foe-rk4).

::: algorithm alg:exu-flow-grid (L'applicazione al tempo $t$ su una griglia)
1. dato un campo piano $\mathbf{f}$, un tempo $t$, un numero $n$ di passi, un raggio $R$, e i punti della griglia $\mathbf{p}_{ij} = (x_0 + i\,\Delta x, \, y_0 + j\,\Delta y)$
2. Poni $h = t/n$
3. per ogni punto della griglia $\mathbf{p}_{ij}$
4. | poni $\mathbf{q} = \mathbf{p}_{ij}$
5. | ripeti $n$ volte: sostituisci $\mathbf{q}$ con un passo dell'@alg:foe-rk4 di ampiezza $h$ per $\mathbf{x}' = \mathbf{f}(\mathbf{x})$, e fermati con «uscito» se $\lVert \mathbf{q} \rVert > R$
6. | registra $\mathbf{q}$ come approssimazione di $\varphi_t(\mathbf{p}_{ij})$
7. restituisci i punti registrati
:::

Un $t$ negativo dà un passo negativo e il flusso inverso. Il criterio del passo 5 è importante perché $\varphi_t(\mathbf{p})$ potrebbe non esistere: per il @cor:exu-blowup-strip la norma di una soluzione con $\omega_+ < t$ cresce senza limite, e il raggio $R$ la intercetta. Il criterio non può dimostrare un'esplosione, e una soluzione soltanto grande viene segnalata come uscita allo stesso modo.

```go file=examples/N4/flow/flow.go region=map
h := t / float64(n)
q = append([]float64(nil), p...)
for k := 0; k < n; k++ {
    q = rk.RK4(f, float64(k)*h, q, h)
    if norm(q) > r || math.IsNaN(norm(q)) {
        return q, false
    }
}
return q, true
```

I test del programma verificano la rotazione $x' = -y$, $y' = x$, la cui applicazione al tempo $t$ è la rotazione di angolo $t$. Verificano anche la proprietà di gruppo @eq:exu-group per il pendolo, e la fuga di un'orbita di $x' = x^2$ prima del tempo di esplosione.

## Orbite

::: definition def:exu-orbit (Orbita)
L'**orbita** di un punto $\boldsymbol{\xi} \in W$ è l'insieme $\{ \varphi_t(\boldsymbol{\xi}) : t \in J(\boldsymbol{\xi}) \}$ dei punti della sua soluzione massimale. Le parti con $t \ge 0$ e con $t \le 0$ sono rispettivamente l'orbita diretta e l'orbita inversa.
:::

::: lean def:exu-orbit
:::

L'orbita dimentica il tempo: è l'immagine della soluzione, non il suo grafico. Il grafico sta in $\mathbb{R} \times W$, mentre l'orbita sta in $W$. Nel piano, i ritratti di fase del Capitolo 2 mostrano le orbite, con una freccia per la direzione del tempo. Un equilibrio, cioè un punto con $\mathbf{f}(\boldsymbol{\xi}) = \mathbf{0}$, ha la soluzione costante, e la sua orbita è il singolo punto $\boldsymbol{\xi}$.

::: proposition prop:exu-orbits-disjoint (Le orbite non si intersecano)
Due orbite dell'@eq:exu-autonomous sono uguali o disgiunte. In particolare, un'orbita che non è un equilibrio non raggiunge mai un equilibrio in tempo finito.
:::

::: proof
Supponiamo che le orbite di $\boldsymbol{\xi}$ e $\boldsymbol{\eta}$ condividano un punto: $\varphi_s(\boldsymbol{\xi}) = \varphi_r(\boldsymbol{\eta})$. Per il @thm:exu-flow l'orbita del punto $\boldsymbol{\zeta} = \varphi_s(\boldsymbol{\xi})$ è $\{ \varphi_{t + s}(\boldsymbol{\xi}) : t \in J(\boldsymbol{\xi}) - s \}$, che è l'orbita di $\boldsymbol{\xi}$. Allo stesso modo è l'orbita di $\boldsymbol{\eta}$. Se l'orbita di $\boldsymbol{\xi}$ contiene un equilibrio $\mathbf{p}$, allora è l'orbita di $\mathbf{p}$, che è $\{\mathbf{p}\}$, quindi $\boldsymbol{\xi} = \mathbf{p}$.
:::

La proposizione è il motivo per cui in un ritratto di fase le orbite non si intersecano. Una soluzione può tendere a un equilibrio per $t \to \infty$, come fanno le soluzioni di un nodo stabile, ma non può raggiungerlo. Per un sistema non autonomo le immagini di due soluzioni in $\mathbb{R}^n$ possono intersecarsi, poiché due soluzioni possono passare per lo stesso punto in tempi diversi e con velocità diverse. Solo i loro grafici in $\mathbb{R} \times \mathbb{R}^n$ restano distinti.

## Insiemi invarianti

::: definition def:exu-invariant (Insieme invariante)
Un insieme $S \subseteq W$ è un **insieme invariante** dell'@eq:exu-autonomous se l'orbita di ogni punto di $S$ sta in $S$: $\varphi_t(\boldsymbol{\xi}) \in S$ per ogni $\boldsymbol{\xi} \in S$ e $t \in J(\boldsymbol{\xi})$. È positivamente invariante se ciò vale per $t \ge 0$.
:::

::: lean def:exu-invariant
:::

Ogni orbita è invariante, e così ogni unione di orbite. Un equilibrio è invariante, e così l'insieme dei punti le cui soluzioni vi tendono per $t \to \infty$. Il complementare di un insieme invariante è invariante, poiché le orbite sono uguali o disgiunte. Per il punto di sella lineare del Capitolo 2 le due rette degli autovettori sono invarianti, e anche i quattro quadranti aperti tra essi sono invarianti. Per i modelli di due popolazioni dei Capitoli 9 e 11 il quadrante aperto $x > 0$, $y > 0$ è invariante, e questo dice che le popolazioni restano positive. L'invarianza positiva è più debole. Un disco chiuso in cui il campo punta verso l'interno in ogni punto del bordo è positivamente invariante (@exr:exu-sublevel): le soluzioni possono entrarvi ma non uscirvi.

::: check chk:exu-flow
1. Trova il flusso di $x' = 1 + x^2$ su $\mathbb{R}$ e verifica @eq:exu-group.
2. Due soluzioni di $\mathbf{x}' = \mathbf{f}(\mathbf{x})$ passano per lo stesso punto, la prima al tempo $0$ e la seconda al tempo $5$. Che legame c'è tra le due soluzioni?
3. Per $x' = x(1 - x)$ su $\mathbb{R}$, elenca le orbite e di' quali intervalli sono invarianti.
:::
