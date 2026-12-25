---
title: Varietà stabili e instabili
source: content/N4-ordinary-differential-equations/09-linearization/05-lzn-stable-manifold.md
source_hash: "1de52be1"
translator: agent
reviewed_by: ""
---

Il teorema di Hartman-Grobman dice che i punti le cui soluzioni tendono a un equilibrio iperbolico formano una copia topologica di $E^s$. Questa sezione dimostra di più: formano una superficie liscia, il grafico di una funzione liscia su $E^s$, che tocca $E^s$ nell'equilibrio. Queste varietà stabili e instabili organizzano il ritratto di fase. Nell'esempio di competizione separano i due esiti, e si possono calcolare con il metodo di Runge-Kutta del Capitolo 1.

## Insiemi stabili

::: definition def:lzn-stable-set (Insiemi stabile e instabile)
Sia $\mathbf{p}$ un equilibrio dell'@eq:lzn-system. L'**insieme stabile** di $\mathbf{p}$ è l'insieme $W^s(\mathbf{p})$ dei punti $\boldsymbol{\xi} \in W$ la cui soluzione esiste per ogni $t \ge 0$ e soddisfa $\varphi_t(\boldsymbol{\xi}) \to \mathbf{p}$ per $t \to \infty$. L'**insieme instabile** $W^u(\mathbf{p})$ si definisce nello stesso modo con $t \le 0$ e $t \to -\infty$. Per un intorno $U$ di $\mathbf{p}$, l'*insieme stabile locale* $W^s_U(\mathbf{p})$ è l'insieme dei punti $\boldsymbol{\xi} \in U$ tali che $\varphi_t(\boldsymbol{\xi}) \in U$ per ogni $t \ge 0$.
:::

::: lean def:lzn-stable-set
:::

Entrambi gli insiemi sono invarianti: insieme a $\boldsymbol{\xi}$ contengono tutta la sua orbita. Per il sistema lineare $\mathbf{y}' = A\mathbf{y}$ con $A$ iperbolico, l'insieme stabile di $\mathbf{0}$ è $E^s$ e quello instabile è $E^u$. Per un pozzo, $W^s(\mathbf{p})$ è il bacino di attrazione, un insieme aperto per il @thm:lzn-attracting. Per un punto di sella è sottile. Per l'@eq:lzn-quadratic-saddle è la parabola $y = -x^2/3$, e l'insieme instabile è l'asse $y$.

::: theorem thm:lzn-stable-manifold (Teorema della varietà stabile)
Sia $\mathbf{f}$ di classe $C^k$, $k \ge 1$, sull'insieme aperto $W \subseteq \mathbb{R}^n$, e sia $\mathbf{p}$ un equilibrio iperbolico di $\mathbf{x}' = \mathbf{f}(\mathbf{x})$, con i sottospazi stabile e instabile $E^s$ ed $E^u$ di $A = D\mathbf{f}(\mathbf{p})$. Esistono un intorno $U$ di $\mathbf{p}$, un intorno $B$ di $\mathbf{0}$ in $E^s$ e un'applicazione $\boldsymbol{\psi} \colon B \to E^u$ di classe $C^k$, con $\boldsymbol{\psi}(\mathbf{0}) = \mathbf{0}$ e $D\boldsymbol{\psi}(\mathbf{0}) = 0$, tali che
$$ W^s_U(\mathbf{p}) = \{ \mathbf{p} + \mathbf{u} + \boldsymbol{\psi}(\mathbf{u}) : \mathbf{u} \in B \} . $$
Tutte le soluzioni che partono da questo insieme tendono a $\mathbf{p}$ con velocità esponenziale, e $W^s(\mathbf{p})$ è l'unione degli insiemi $\varphi_{-t}\big(W^s_U(\mathbf{p})\big)$ per $t \ge 0$. Lo stesso vale per $W^u_U(\mathbf{p})$, con un'applicazione da un intorno di $\mathbf{0}$ in $E^u$ a $E^s$.
:::

L'insieme $W^s_U(\mathbf{p})$ è la **varietà stabile locale** di $\mathbf{p}$, e $W^s(\mathbf{p})$ è la sua **varietà stabile**. Allo stesso modo $W^u(\mathbf{p})$ è la sua **varietà instabile**. La varietà stabile locale è un grafico su $E^s$, della dimensione di $E^s$, ed è tangente a $E^s$ in $\mathbf{p}$, poiché $D\boldsymbol{\psi}(\mathbf{0}) = 0$. La varietà stabile globale può ripiegarsi e avvolgersi nello spazio delle fasi, come nella @fig:lzn-stable-manifold. L'ultimo enunciato del teorema vale perché una soluzione che tende a $\mathbf{p}$ entra in $U$ e da un certo istante in poi vi resta.

## La sella piana

Dimostriamo il teorema per una sella nel piano, in coordinate in cui la parte lineare è diagonale e la parte non lineare ha una costante di Lipschitz globale piccola. Il caso generale segue le stesse linee, con $E^s$ ed $E^u$ al posto dei due assi e con le norme adattate del @lem:lzn-adapted al posto dei valori assoluti [@teschl2012, sezione 9.2]. Nel piano usiamo la norma del massimo $|\mathbf{z}| = \max(|x|, |y|)$ per $\mathbf{z} = (x, y)$.

::: proposition prop:lzn-planar-saddle (Varietà stabile di una sella piana)
Siano $\lambda, \mu > 0$ e consideriamo
$$ x' = -\lambda x + g(x, y) , \qquad y' = \mu y + h(x, y) , $$ {#eq:lzn-planar-saddle}
dove $g$ e $h$ si annullano in $\mathbf{0}$ e soddisfano $|g(\mathbf{z}) - g(\mathbf{w})| \le L |\mathbf{z} - \mathbf{w}|$ e $|h(\mathbf{z}) - h(\mathbf{w})| \le L |\mathbf{z} - \mathbf{w}|$ per ogni $\mathbf{z}, \mathbf{w} \in \mathbb{R}^2$, con $4L \le \min(\lambda, \mu)$. Esiste allora una funzione $\psi \colon \mathbb{R} \to \mathbb{R}$ con $\psi(0) = 0$ e $|\psi(\xi) - \psi(\eta)| \le \frac13 |\xi - \eta|$ tale che:

1. La soluzione per $(\xi, \zeta)$ è limitata per $t \ge 0$ esattamente quando $\zeta = \psi(\xi)$.
2. Queste soluzioni soddisfano $|\mathbf{z}(t)| \le 2 |\xi| e^{-\lambda t / 2}$ per $t \ge 0$.
3. Se $h$ è di classe $C^1$ con $Dh(\mathbf{0}) = 0$, allora $\psi$ è derivabile in $0$ con $\psi'(0) = 0$.

Quindi l'insieme stabile di $\mathbf{0}$ è il grafico di $\psi$.
:::

::: proof
Il membro di destra dell'@eq:lzn-planar-saddle è globalmente lipschitziano, quindi cresce al massimo linearmente, e tutte le soluzioni esistono per ogni $t$ per la @prop:exu-linear-growth. Sia $X$ lo spazio delle applicazioni continue limitate $\mathbf{z} \colon [0, \infty) \to \mathbb{R}^2$ con la norma $\lVert \mathbf{z} \rVert = \sup_{t \ge 0} |\mathbf{z}(t)|$. È completo: per il @thm:cmpl-bounded-functions le funzioni limitate formano uno spazio completo, e un limite uniforme di funzioni continue è continuo.

*Le soluzioni limitate sono punti fissi.* Sia $\mathbf{z} = (x, y)$ una soluzione limitata per $t \ge 0$, con $x(0) = \xi$, e scriviamo $g(s)$ e $h(s)$ per $g(\mathbf{z}(s))$ e $h(\mathbf{z}(s))$. Sono limitate, poiché $|h(\mathbf{z})| \le L|\mathbf{z}|$. La variazione delle costanti (@thm:lsys-variation-constants) dà
$$ x(t) = e^{-\lambda t} \xi + \int_0^t e^{-\lambda(t - s)} g(s) \, ds , \qquad y(t) = e^{\mu t} \Big( y(0) + \int_0^t e^{-\mu s} h(s) \, ds \Big) . $$
L'integrale $\int_0^\infty e^{-\mu s} h(s) \, ds$ converge. Poiché $y$ è limitata e $e^{\mu t} \to \infty$, la parentesi tende a $0$, quindi $y(0) = -\int_0^\infty e^{-\mu s} h(s) \, ds$ e
$$ y(t) = -\int_t^\infty e^{-\mu(s - t)} h(s) \, ds . $$
Quindi $\mathbf{z}$ è un punto fisso dell'operatore $T_\xi$ su $X$ definito da
$$ T_\xi(\mathbf{z})(t) = \Big( e^{-\lambda t} \xi + \int_0^t e^{-\lambda(t - s)} g(\mathbf{z}(s)) \, ds , \; -\int_t^\infty e^{-\mu(s - t)} h(\mathbf{z}(s)) \, ds \Big) . $$ {#eq:lzn-saddle-operator}
Viceversa, un punto fisso di $T_\xi$ è derivabile, risolve l'@eq:lzn-planar-saddle, come si vede derivando i due integrali, ed è limitato, poiché appartiene a $X$.

*$T_\xi$ è una contrazione.* Per $\mathbf{z} \in X$ le due componenti di $T_\xi(\mathbf{z})$ sono continue e limitate rispettivamente da $|\xi| + \frac{L}{\lambda} \lVert \mathbf{z} \rVert$ e $\frac{L}{\mu} \lVert \mathbf{z} \rVert$, quindi $T_\xi$ manda $X$ in $X$. Per $\mathbf{z}, \mathbf{w} \in X$,
$$ \Big| \int_0^t e^{-\lambda(t - s)} \big( g(\mathbf{z}(s)) - g(\mathbf{w}(s)) \big) ds \Big| \le L \lVert \mathbf{z} - \mathbf{w} \rVert \int_0^t e^{-\lambda(t - s)} ds \le \frac{L}{\lambda} \lVert \mathbf{z} - \mathbf{w} \rVert , $$
e allo stesso modo le seconde componenti differiscono al massimo di $\frac{L}{\mu} \lVert \mathbf{z} - \mathbf{w} \rVert$. Quindi $\lVert T_\xi(\mathbf{z}) - T_\xi(\mathbf{w}) \rVert \le \frac14 \lVert \mathbf{z} - \mathbf{w} \rVert$. Per il @thm:cmap-banach, $T_\xi$ ha un unico punto fisso $\mathbf{z}_\xi$. Esiste quindi una e una sola soluzione limitata con $x(0) = \xi$, e parte da $(\xi, \psi(\xi))$ con
$$ \psi(\xi) = -\int_0^\infty e^{-\mu s} h(\mathbf{z}_\xi(s)) \, ds . $$
Questo dimostra 1. Poiché $T_0(\mathbf{0}) = \mathbf{0}$, si ha $\mathbf{z}_0 = \mathbf{0}$ e $\psi(0) = 0$.

*Stima di Lipschitz.* Gli operatori $T_\xi$ e $T_\eta$ differiscono solo per il termine $e^{-\lambda t} \xi$, quindi
$$ \lVert \mathbf{z}_\xi - \mathbf{z}_\eta \rVert \le \lVert T_\xi(\mathbf{z}_\xi) - T_\xi(\mathbf{z}_\eta) \rVert + \lVert T_\xi(\mathbf{z}_\eta) - T_\eta(\mathbf{z}_\eta) \rVert \le \tfrac14 \lVert \mathbf{z}_\xi - \mathbf{z}_\eta \rVert + |\xi - \eta| , $$
e $\lVert \mathbf{z}_\xi - \mathbf{z}_\eta \rVert \le \frac43 |\xi - \eta|$. Allora $|\psi(\xi) - \psi(\eta)| \le \frac{L}{\mu} \cdot \frac43 |\xi - \eta| \le \frac13 |\xi - \eta|$.

*Decadimento.* Sia $\alpha = \lambda / 2$ e sia $X_\alpha$ lo spazio delle applicazioni continue $\mathbf{z}$ con $\lVert \mathbf{z} \rVert_\alpha = \sup_{t \ge 0} e^{\alpha t} |\mathbf{z}(t)| < \infty$, una norma del sup con peso come nella @def:cmap-weighted-norm, ma con un peso crescente. È completo per lo stesso motivo di $X$, e $X_\alpha \subseteq X$. Per $\mathbf{z}, \mathbf{w} \in X_\alpha$,
$$ e^{\alpha t} \int_0^t e^{-\lambda(t - s)} L |\mathbf{z}(s) - \mathbf{w}(s)| \, ds \le L \lVert \mathbf{z} - \mathbf{w} \rVert_\alpha \int_0^t e^{-(\lambda - \alpha)(t - s)} ds \le \frac{2L}{\lambda} \lVert \mathbf{z} - \mathbf{w} \rVert_\alpha , $$
$$ e^{\alpha t} \int_t^\infty e^{-\mu(s - t)} L |\mathbf{z}(s) - \mathbf{w}(s)| \, ds \le L \lVert \mathbf{z} - \mathbf{w} \rVert_\alpha \int_t^\infty e^{-(\mu + \alpha)(s - t)} ds \le \frac{L}{\mu} \lVert \mathbf{z} - \mathbf{w} \rVert_\alpha , $$
e $e^{\alpha t} e^{-\lambda t} |\xi| \le |\xi|$. Quindi $T_\xi$ manda $X_\alpha$ in sé stesso e lì è una contrazione con costante $\frac12$. Il suo punto fisso in $X_\alpha$ è un punto fisso in $X$, quindi è $\mathbf{z}_\xi$. Da $\lVert \mathbf{z}_\xi \rVert_\alpha \le |\xi| + \frac12 \lVert \mathbf{z}_\xi \rVert_\alpha$ segue $\lVert \mathbf{z}_\xi \rVert_\alpha \le 2|\xi|$, che è 2.

*Tangente.* Sia $\eta(r)$ la norma massima di $Dh(\mathbf{w})$ per $|\mathbf{w}| \le r$. Allora $\eta(r) \to 0$ per $r \to 0$, e $|h(\mathbf{w})| \le \eta(r) |\mathbf{w}|$ per $|\mathbf{w}| \le r$, per la disuguaglianza del valor medio. Per il punto 2, $|\mathbf{z}_\xi(s)| \le 2|\xi|$ per ogni $s \ge 0$, quindi
$$ |\psi(\xi)| \le \int_0^\infty e^{-\mu s} \eta(2|\xi|) \, 2|\xi| \, ds = \frac{2 \eta(2|\xi|)}{\mu} |\xi| , $$
che è $o(|\xi|)$. Questo è il punto 3.
:::

Per l'enunciato locale del @thm:lzn-stable-manifold in una sella piana, scriviamo il sistema vicino a $\mathbf{p}$ nelle coordinate degli autovettori. Prende allora la forma @eq:lzn-planar-saddle con $g$ e $h$ di classe $C^1$. Le loro derivate si annullano in $\mathbf{0}$, quindi la costante di Lipschitz di $g$ e $h$ su un quadrato piccolo $|\mathbf{z}| \le r$ è piccola. Sostituiamo $g$ con $g \circ \boldsymbol{\pi}$ e $h$ con $h \circ \boldsymbol{\pi}$. Qui $\boldsymbol{\pi}$ è la proiezione radiale sul quadrato: $\boldsymbol{\pi}(\mathbf{z}) = \mathbf{z}$ per $|\mathbf{z}| \le r$ e $\boldsymbol{\pi}(\mathbf{z}) = r\mathbf{z}/|\mathbf{z}|$ altrimenti. La proiezione ha costante di Lipschitz $2$, quindi per $r$ piccolo il nuovo sistema soddisfa le ipotesi della proposizione e coincide con quello vecchio sul quadrato. Una soluzione che resta nel quadrato aperto per $t \ge 0$ è una soluzione limitata del nuovo sistema, quindi parte dal grafico di $\psi$. Viceversa, per 2 una soluzione che parte dal grafico con $|\xi| < r/2$ resta nel quadrato e tende a $\mathbf{0}$.

## Varietà stabili come limiti

La contrazione nella dimostrazione si può disegnare. Partiamo dalla retta $E^s$, la prima approssimazione di $W^s$, e facciamola tornare indietro nel tempo con il flusso. Un punto che raggiunge $E^s$ dopo il tempo $t$ è vicino alla varietà stabile, poiché intorno a $\mathbf{p}$ la retta $E^s$ le è vicina, e il flusso inverso attrae i punti verso $W^s$ e li allontana da $W^u$. Quindi le curve $\varphi_{-t}(E^s)$ convergono a $W^s$ vicino a $\mathbf{p}$ quando $t$ cresce. Per l'@eq:lzn-quadratic-saddle la formula della soluzione della @sec:lzn-hartman-grobman le dà esplicitamente: i punti con $\varphi_t(x, y)$ sull'asse $x$ sono i punti con
$$ y = -\frac{x^2}{3} \big( 1 - e^{-3t} \big) , $$
che tendono alla parabola $y = -x^2/3$, come mostra la @fig:lzn-graph-transform.

::: figure fig:lzn-graph-transform {fig=n4-lzn-graph-transform width=0.62}
Le curve $\Gamma_k = \varphi_{-kT}(E^s)$ per l'@eq:lzn-quadratic-saddle con $T = 0.3$ e $k = 0, \dots, 4$, a partire dall'asse $x$, $\Gamma_0 = E^s$. Si avvicinano alla varietà stabile $y = -x^2/3$ (in colore).
:::

## Calcolo delle varietà

Per la varietà instabile il disegno è ancora più semplice. I punti vicini a $\mathbf{p}$ su $E^u$ sono vicini a $W^u$, e il flusso in avanti attrae i punti verso $W^u$. Quindi la soluzione che parte da $\mathbf{p} + \varepsilon \mathbf{v}$, con $\mathbf{v}$ un autovettore unitario dell'autovalore positivo e $\varepsilon$ piccolo, segue da vicino un ramo di $W^u$. Il suo errore è dell'ordine di $\varepsilon^2$ all'inizio, per la tangenza, e non cresce, poiché le soluzioni vicine si avvicinano a $W^u$. La varietà stabile è la varietà instabile del sistema invertito $\mathbf{x}' = -\mathbf{f}(\mathbf{x})$, quindi lo stesso metodo la dà a tempo invertito.

::: algorithm alg:lzn-unstable-manifold (I rami delle varietà di una sella piana)
1. ingressi: il campo $\mathbf{f}$, la sella $\mathbf{p}$, un $\varepsilon > 0$ piccolo, un passo $h$, un numero $n$ di passi e un raggio $r$
2. calcola la matrice jacobiana $A$ di $\mathbf{f}$ in $\mathbf{p}$ con le differenze centrali, e termina con un errore se non è $\det A < 0$
3. calcola gli autovalori $\lambda_s < 0 < \lambda_u$ di $A$ e gli autovettori unitari $\mathbf{v}_s$ e $\mathbf{v}_u$
4. per ciascuno di $\mathbf{v} = \pm \mathbf{v}_u$, con $\sigma = 1$, e $\mathbf{v} = \pm \mathbf{v}_s$, con $\sigma = -1$:
5. $\quad$ poni $\mathbf{z}_0 = \mathbf{p} + \varepsilon \mathbf{v}$
6. $\quad$ per $i = 0, \dots, n - 1$: calcola $\mathbf{z}_{i+1}$ con un passo dell'@alg:foe-rk4 di ampiezza $h$ per il campo $\sigma \mathbf{f}$, e fermati quando $|\mathbf{z}_{i+1} - \mathbf{p}| > r$
7. $\quad$ restituisci i punti $\mathbf{z}_0, \mathbf{z}_1, \dots$ come un ramo
:::

Il pacchetto Go `manifold` di questo volume contiene il metodo come funzione `Manifolds`, che chiama `Jacobian` e `Saddle` per i passi 2 e 3 e `Branch` per ogni ramo. I passi da 5 a 7 sono queste righe di `Branch`, con il passo di Runge-Kutta `rk.RK4` del Capitolo 1.

```go file=examples/N4/manifold/manifold.go region=unstable-manifold
s := 1.0
if backward {
    s = -1
}
field := func(_ float64, z []float64) []float64 {
    u, w := f(z[0], z[1])
    return []float64{s * u, s * w}
}
z := []float64{p[0] + eps*v[0], p[1] + eps*v[1]}
pts := [][2]float64{{z[0], z[1]}}
for i := 0; i < n; i++ {
    z = rk.RK4(field, 0, z, h)
    pts = append(pts, [2]float64{z[0], z[1]})
    if math.Hypot(z[0]-p[0], z[1]-p[1]) > r {
        break
    }
}
return pts
```

I test del pacchetto verificano il metodo su due sistemi in cui la risposta è nota. Per l'@eq:lzn-quadratic-saddle i rami instabili calcolati stanno sull'asse $y$ e quelli stabili sulla parabola $y = -x^2/3$, con un errore dell'ordine di $10^{-8}$. Per $x' = y$, $y' = x - x^3$ la funzione $H = \frac12 y^2 - \frac12 x^2 + \frac14 x^4$ è costante lungo le soluzioni, e il ramo destro instabile della sella $\mathbf{0}$ è la curva $H = 0$. Va fino a $x = \sqrt 2$ e torna alla sella. I test confermano $H = 0$ lungo il ramo con un errore dell'ordine di $10^{-9}$, il valore massimo di $x$ con un errore dell'ordine di $10^{-4}$ e il ritorno con un errore dell'ordine di $10^{-3}$. Un'orbita di questo tipo, che lascia una sella e vi ritorna, è un'orbita omoclina. Si spezza per piccole modifiche del sistema, e l'esempio successivo mostra come.

Con un po' di smorzamento si spezza. La @fig:lzn-stable-manifold mostra le varietà della sella dell'equazione di Duffing smorzata
$$ x' = y , \qquad y' = x - x^3 - \tfrac14 y . $$ {#eq:lzn-duffing}
Ora $H' = -\frac14 y^2 \le 0$. I due rami della varietà instabile entrano a spirale nei pozzi $(\pm 1, 0)$. I due rami della varietà stabile arrivano da lontano e si avvolgono tra i due. Dividono il piano nei due bacini di attrazione dei pozzi, che si avvolgono l'uno attorno all'altro.

::: figure fig:lzn-stable-manifold {fig=n4-lzn-stable-manifold width=0.7}
L'equazione di Duffing smorzata @eq:lzn-duffing nel rettangolo $[-2, 2] \times [-1.5, 1.5]$, calcolata con l'@alg:lzn-unstable-manifold. La varietà stabile (linea continua in colore) e la varietà instabile (linea tratteggiata in colore) della sella $\mathbf{0}$ vi toccano le rette degli autovettori (tratteggiate, chiare). I rami instabili si avvolgono nei pozzi $(\pm 1, 0)$. Le orbite nere dai bordi del rettangolo terminano in un pozzo o nell'altro, da una parte o dall'altra della varietà stabile.
:::

Nell'esempio di competizione, la varietà stabile della sella $(1, 1)$ è la curva della @fig:lzn-competition che separa le orbite che terminano in $(3, 0)$ da quelle che terminano in $(0, 2)$. La sua varietà instabile è composta da due orbite, una verso ciascun nodo.

::: check chk:lzn-stable-manifold
1. Quali sono gli insiemi stabile e instabile dell'origine per $x' = -x$, $y' = -2y$?
2. Per $x' = -x$, $y' = y + x^2$, quali soluzioni sono limitate per $t \ge 0$?
3. Nell'@alg:lzn-unstable-manifold, perché i rami stabili usano il campo $-\mathbf{f}$?
:::
