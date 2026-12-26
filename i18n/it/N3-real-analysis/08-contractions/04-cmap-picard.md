---
title: Il teorema di Picard-Lindelöf
source: content/N3-real-analysis/08-contractions/04-cmap-picard.md
source_hash: "4ab1244a"
translator: agent
reviewed_by: ""
---

N1 ha dimostrato il teorema di Picard-Lindelöf per un'equazione, su un intervallo che può essere molto più corto di quello in cui $f$ è data (@thm:picard-lindelof). Questa sezione lo dimostra per i sistemi, sull'intero intervallo, come punto fisso di una contrazione.

Su $\mathbb{R}^n$ usiamo la norma del massimo $|y| = \max_i |y_i|$. Tutte le norme su $\mathbb{R}^n$ sono equivalenti (@prop:nsp-norms-equivalent), quindi una condizione di Lipschitz per una norma dà una condizione per ciascuna delle altre norme, con un'altra costante. Sia $f \colon [a, b] \times \mathbb{R}^n \to \mathbb{R}^n$ continua, e supponiamo che $f$ soddisfi una [condizione di Lipschitz]{.idx} in $y$ con costante $L$:
$$ |f(t, y) - f(t, z)| \le L \, |y - z| \qquad \text{per ogni } t \in [a, b] \text{ e } y, z \in \mathbb{R}^n . $$ {#eq:cmap-lipschitz}
Il problema di Cauchy chiede una funzione derivabile $y \colon [a, b] \to \mathbb{R}^n$ tale che
$$ y'(t) = f(t, y(t)) \quad (a \le t \le b) , \qquad y(a) = y_0 . $$ {#eq:cmap-ivp}

## L'equazione integrale

Lo spazio $C([a, b], \mathbb{R}^n)$ delle funzioni continue $[a, b] \to \mathbb{R}^n$, con la norma $\lVert y \rVert_\infty = \max_t |y(t)|$, è uno spazio di Banach. Una sua successione converge uniformemente esattamente quando lo fa ogni coordinata, e $C[a, b]$ è completo per il @thm:nsp-ck-banach. L'integrale di una funzione $v \colon [a, b] \to \mathbb{R}^n$ è il vettore degli integrali delle sue coordinate. Per la norma del massimo, $\big| \int_a^t v \big| \le \int_a^t |v|$, coordinata per coordinata.

Una funzione continua $y$ risolve l'@eq:cmap-ivp esattamente quando
$$ y(t) = y_0 + \int_a^t f(s, y(s)) \, ds \qquad (a \le t \le b) . $$ {#eq:cmap-ivp-integral}
Questo è il @lem:ode-integral-equation di N1, applicato a ogni coordinata. Quindi le soluzioni sono i punti fissi dell'operatore di Picard $\Phi$, che manda $y \in C([a, b], \mathbb{R}^n)$ nella funzione
$$ \Phi y(t) = y_0 + \int_a^t f(s, y(s)) \, ds . $$
La funzione $s \mapsto f(s, y(s))$ è continua, quindi $\Phi y$ è continua per il @thm:ftc-first. Le iterate $\Phi^k y_0$ della funzione costante $y_0$ sono le iterate di Picard di N1.

Per due funzioni $y$ e $z$, l'@eq:cmap-lipschitz dà
$$ |\Phi y(t) - \Phi z(t)| \le \int_a^t L \, |y(s) - z(s)| \, ds \le L (t - a) \lVert y - z \rVert_\infty . $$ {#eq:cmap-picard-difference}
Quindi $\Phi$ è una contrazione per la norma del massimo quando $L(b - a) < 1$. Su un intervallo più lungo questo ragionamento non funziona, e l'@eq:cmap-picard-difference mostra il perché: la differenza delle immagini cresce con $t - a$. Una norma che conta meno i valori vicino a $b$ rispetto a quelli vicino a $a$ assorbe questa crescita.

## Una norma pesata

::: definition def:cmap-weighted-norm (Norma pesata)
Sia $K \ge 0$. La **norma del sup pesata** su $C([a, b], \mathbb{R}^n)$ con esponente $K$ è
$$ \lVert y \rVert_K = \max_{a \le t \le b} e^{-K(t - a)} \, |y(t)| . $$
:::

Il peso è positivo e continuo, quindi $\lVert \cdot \rVert_K$ è una norma. Il peso è compreso tra $e^{-K(b - a)}$ e $1$, quindi
$$ e^{-K(b - a)} \lVert y \rVert_\infty \le \lVert y \rVert_K \le \lVert y \rVert_\infty . $$ {#eq:cmap-weighted-equivalent}
Le due norme sono equivalenti (@def:nsp-equivalent-norms). Hanno le stesse successioni di Cauchy e gli stessi limiti, quindi $C([a, b], \mathbb{R}^n)$ è uno spazio di Banach anche per $\lVert \cdot \rVert_K$. La @fig:cmap-weighted-norm mostra come il peso agisce su una funzione che cresce come un'esponenziale.

::: figure fig:cmap-weighted-norm {fig=n3-cmap-weighted-norm width=0.65}
La funzione $u(t) = e^t - 1 - t$ su $[0, 2]$, il peso $e^{-2t}$ e il prodotto $e^{-2t} u(t)$. La norma del massimo di $u$ è $e^2 - 3 \approx 4.39$, all'estremo $t = 2$. La norma pesata con $K = 2$ è il massimo $0.10$ del prodotto, assunto vicino a $t = 1.26$. Il peso conta molto meno i valori vicino a $t = 2$ rispetto a quelli vicino a $t = 0$.
:::

::: theorem thm:cmap-picard-lindelof (Teorema di Picard-Lindelöf)
Sia $f \colon [a, b] \times \mathbb{R}^n \to \mathbb{R}^n$ continua, e soddisfi la condizione di Lipschitz dell'@eq:cmap-lipschitz. Allora per ogni $y_0 \in \mathbb{R}^n$ il problema di Cauchy dell'@eq:cmap-ivp ha esattamente una soluzione su $[a, b]$. Le iterate di Picard convergono a essa uniformemente su $[a, b]$.
:::

::: proof
Se $L = 0$, allora $f$ non dipende da $y$, e $\Phi y$ è la stessa funzione per ogni $y$. Questa funzione è la soluzione. Sia $L > 0$ e $K = 2L$. Per $y, z \in C([a, b], \mathbb{R}^n)$ e $a \le s \le b$, la definizione di norma pesata dà $|y(s) - z(s)| \le e^{K(s - a)} \lVert y - z \rVert_K$. Quindi per $a \le t \le b$,
$$ |\Phi y(t) - \Phi z(t)| \le L \lVert y - z \rVert_K \int_a^t e^{K(s - a)} \, ds \le \frac{L}{K} \, e^{K(t - a)} \lVert y - z \rVert_K . $$
Moltiplichiamo per $e^{-K(t - a)}$ e prendiamo il massimo in $t$: $\lVert \Phi y - \Phi z \rVert_K \le \tfrac12 \lVert y - z \rVert_K$. Quindi $\Phi$ è una contrazione di uno spazio completo, e il @thm:cmap-banach dà esattamente un punto fisso $y$. Le iterate $\Phi^k y_0$ convergono a $y$ per $\lVert \cdot \rVert_K$, e quindi uniformemente, per l'@eq:cmap-weighted-equivalent. I punti fissi di $\Phi$ sono le soluzioni dell'@eq:cmap-ivp.
:::

La dimostrazione dà la disuguaglianza $\lVert \Phi^k y_0 - y \rVert_K \le 2^{1-k} \lVert \Phi y_0 - y_0 \rVert_K$ dall'@eq:cmap-apriori. Per l'@eq:cmap-weighted-equivalent, l'errore uniforme è al massimo $e^{2L(b - a)}$ volte questa stima. Il fattore è grande su un intervallo lungo, ma non dipende da $k$.

Un sistema lineare $y' = A(t) y + g(t)$, con $A$ a elementi continui e $g$ continua, soddisfa l'@eq:cmap-lipschitz su $[a, b]$ con $L = \max_t \lVert A(t) \rVert$. Quindi un sistema lineare ha una soluzione su ogni intervallo in cui i suoi coefficienti sono continui. Lo stesso vale per ogni $f$ con derivata parziale in $y$ limitata, come il secondo membro $(y_2, -\sin y_1)$ del pendolo.

::: example ex:cmap-picard-gauss (Iterate di Picard per $y' = -2ty$)
Prendiamo $y' = -2ty$, $y(0) = 1$ su $[0, \tfrac32]$, con $L = 3$. Le iterate da $\varphi_0 = 1$ sono
$$ \varphi_1(t) = 1 - t^2 , \qquad \varphi_2(t) = 1 - t^2 + \frac{t^4}{2} , \qquad \varphi_k(t) = \sum_{j=0}^{k} \frac{(-t^2)^j}{j!} , $$
per induzione. Convergono a $e^{-t^2}$, la soluzione. La @fig:cmap-picard-iterates mostra che diventano buone prima vicino a $0$. In $t = \tfrac32$ i valori $\varphi_1, \dots, \varphi_6$ sono circa $-1.25$, $1.28$, $-0.62$, $0.45$, $-0.03$ e $0.15$, mentre $e^{-9/4} \approx 0.105$.
:::

::: figure fig:cmap-picard-iterates {fig=n3-cmap-picard-iterates width=0.65}
Le iterate di Picard $\varphi_1, \dots, \varphi_5$ di $y' = -2ty$, $y(0) = 1$ su $[0, \tfrac32]$, e la soluzione $e^{-t^2}$. Vicino a $t = 0$ le iterate coincidono subito con la soluzione. Vicino a $t = \tfrac32$ oscillano da entrambe le parti, e le oscillazioni si riducono come i termini della serie di $e^{-t^2}$.
:::

## Il teorema locale

La condizione di Lipschitz dell'@eq:cmap-lipschitz per ogni $y \in \mathbb{R}^n$ è una richiesta forte. La funzione $f(t, y) = y^2$ non la soddisfa, e la soluzione $1/(1 - t)$ di $y' = y^2$, $y(0) = 1$ non esiste su $[0, 1]$. N1 trovò l'enunciato giusto: una condizione di Lipschitz vicino al dato iniziale dà una soluzione su un intervallo corto.

::: theorem thm:cmap-picard-local (Esistenza e unicità locali)
Siano $\alpha, r > 0$, sia $B = \{ y \in \mathbb{R}^n : |y - y_0| \le r \}$, e sia $f \colon [a, a + \alpha] \times B \to \mathbb{R}^n$ continua. Sia $|f| \le M$ su questo insieme per un numero $M > 0$, e supponiamo che $f$ soddisfi l'@eq:cmap-lipschitz per $y, z \in B$. Sia $h = \min(\alpha, r/M)$. Allora il problema dell'@eq:cmap-ivp ha esattamente una soluzione $y$ su $[a, a + h]$ con valori in $B$.
:::

::: proof
Sia $F$ l'insieme delle funzioni continue $y \colon [a, a + h] \to B$. Un limite uniforme di funzioni a valori nell'insieme chiuso $B$ ha valori in $B$, quindi $F$ è un insieme chiuso di $C([a, a + h], \mathbb{R}^n)$. Per il @thm:cmpl-closed-subspace è completo, anche per $\lVert \cdot \rVert_K$. Per $y \in F$, $|\Phi y(t) - y_0| \le M(t - a) \le Mh \le r$, quindi $\Phi$ manda $F$ in $F$. La stima nella dimostrazione del @thm:cmap-picard-lindelof, con $K = 2L$, mostra che $\Phi$ è una contrazione di $F$.
:::

Con la sostituzione $t \mapsto 2a - t$ il teorema dà una soluzione anche su $[a - h, a]$. Per $y' = y^2$, $y(0) = 1$, la scelta $\alpha = r = 1$ dà $M = 4$, $L = 4$ e $h = \tfrac14$.

## Iterazione di Picard su una griglia

Un computer non può memorizzare una funzione, ma può memorizzarne i valori su una griglia, e la regola dei trapezi di N1 li integra (@thm:trapezoidal-error). L'algoritmo seguente esegue l'iterazione di Picard su una griglia, e si ferma con la stima a posteriori della @prop:cmap-a-posteriori nella norma pesata.

::: algorithm alg:cmap-picard (Iterazione di Picard su una griglia)
1. dati $f$ con costante di Lipschitz $L > 0$ in $y$, un intervallo $[a, b]$, un valore $y_0$, un numero $m$ di celle e una tolleranza $\tau$
2. Poni $h = (b - a)/m$, $t_i = a + ih$, $K = 2L$ e $q = \tfrac12 L h \coth(Lh)$, e fermati se $q \ge 1$
3. Poni $y_i = y_0$ per $i = 0, \dots, m$
4. ripeti
5. | poni $z_0 = y_0$ e $z_i = z_{i-1} + \tfrac{h}{2} \big( f(t_{i-1}, y_{i-1}) + f(t_i, y_i) \big)$ per $i = 1, \dots, m$
6. | poni $\delta = \max_i e^{-K(t_i - a)} |z_i - y_i|$, e poi $y_i = z_i$ per ogni $i$
7. finché $q \delta / (1 - q) \le \tau$
8. restituisci $y_0, \dots, y_m$
:::

Il passo 5 è una contrazione dei vettori $(y_0, \dots, y_m)$ per la norma del massimo pesata, con costante $q$. La somma di $e^{K(t_j - a)}$ con la regola dei trapezi supera l'integrale di un fattore $Lh \coth(Lh)$, e questo fattore dà $q$ al posto di $\tfrac12$ (@exr:cmap-grid-constant). Per $Lh \le \tfrac12$ dà $q < 0.55$. Alla fine, la distanza pesata da $y$ al punto fisso del passo 5 è al massimo $\tau$. Quel punto fisso è il metodo dei trapezi per l'equazione differenziale, e il suo errore è dell'ordine $h^2$.

```go file=examples/N3/picard/picard.go region=step
z := make([][]float64, m+1)
z[0] = append([]float64(nil), y0...)
prev := f(t[0], y[0])
delta := 0.0
for i := 1; i <= m; i++ {
    cur := f(t[i], y[i])
    z[i] = make([]float64, len(y0))
    for c := range y0 {
        z[i][c] = z[i-1][c] + h/2*(prev[c]+cur[c])
        w := math.Exp(-k * (t[i] - a))
        delta = math.Max(delta, w*math.Abs(z[i][c]-y[i][c]))
    }
    prev = cur
}
y = z
```

Per $y' = y$ su $[0, 1]$ con $m = 1000$ celle e $\tau = 10^{-10}$, il programma si ferma dopo 13 passi, e il suo valore in $1$ differisce da $e$ di $2.3 \times 10^{-7}$.

::: check chk:cmap-picard
1. Trova una costante di Lipschitz in $y$ per $f(t, y) = t \sin y + \cos t$ su $[0, 2] \times \mathbb{R}$. L'equazione $y' = f(t, y)$, $y(0) = 0$ ha una soluzione su $[0, 2]$?
2. Per $f(t, y) = y$ su $[0, 3]$, l'applicazione $\Phi$ è una contrazione per la norma del massimo? E per $\lVert \cdot \rVert_2$?
3. Calcola $\lVert y \rVert_1$ per $y(t) = e^t$ su $[0, 1]$, e per $y(t) = t$ su $[0, 2]$.
:::
