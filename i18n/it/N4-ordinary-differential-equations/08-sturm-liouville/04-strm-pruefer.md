---
title: L'angolo di Prüfer
source: content/N4-ordinary-differential-equations/08-sturm-liouville/04-strm-pruefer.md
source_hash: "23530f17"
translator: agent
reviewed_by: ""
---

I teoremi di Sturm confrontano due equazioni alla volta. Per contare gli autovalori abbiamo bisogno degli zeri di $y$ come funzione di $\lambda$, per tutti i $\lambda$ contemporaneamente. Nel 1926 Heinz Prüfer scrisse la soluzione in coordinate polari. L'angolo soddisfa allora un'equazione del primo ordine, e gli zeri di $y$ diventano gli istanti in cui l'angolo passa per un multiplo di $\pi$.

## Coordinate polari nel piano delle fasi

Fissiamo $\lambda$ e poniamo $Q = \lambda w - q$. Una soluzione reale $y \ne 0$ di $(p y')' + Q y = 0$ dà la curva $t \mapsto \big( p(t) y'(t), y(t) \big)$ nel piano. Per la @prop:strm-simple questa curva non passa mai per l'origine, quindi si può scrivere in coordinate polari.

::: definition def:strm-pruefer (Trasformazione di Prüfer)
Sia $y \ne 0$ una soluzione reale di $(p y')' + Q y = 0$ su $[a, b]$. La sua **trasformazione di Prüfer** è la coppia di funzioni $\rho > 0$ e $\theta$, continue su $[a, b]$, tali che
$$ y = \rho \sin\theta , \qquad p y' = \rho \cos\theta . $$ {#eq:strm-polar}
La funzione $\theta$ è l'angolo di Prüfer di $y$.
:::

::: lean def:strm-pruefer
:::

Il raggio è $\rho = \sqrt{y^2 + (p y')^2}$. L'angolo è determinato a meno di un multiplo di $2\pi$ in un punto, e poi su tutto $[a, b]$ per continuità, come per l'angolo di una curva chiusa in N2. Derivando $\tan\theta = y / (p y')$, oppure $\theta = \operatorname{atan2}(y, p y')$, si ottiene
$$ \theta' = \frac{(p y') \, y' - y \, (p y')'}{\rho^2} = \frac{(p y')^2 / p + Q y^2}{\rho^2} . $$
Con l'@eq:strm-polar questa diventa
$$ \theta' = \frac{\cos^2\theta}{p} + Q \sin^2\theta , \qquad \rho' = \Big( \frac{1}{p} - Q \Big) \rho \sin\theta \cos\theta . $$ {#eq:strm-pruefer}
La seconda equazione segue nello stesso modo da $\rho \rho' = y y' + (p y') (p y')'$. La prima equazione contiene solo $\theta$, non $\rho$. È un'equazione non lineare del primo ordine, e il suo membro di destra $f(t, \theta)$ è continuo, con $|\partial f / \partial \theta| = |\sin 2\theta \, (Q - 1/p)| \le \max |Q| + \max 1/p$. Quindi per la teoria del Capitolo 3 ogni dato iniziale $\theta(a)$ determina una e una sola soluzione su $[a, b]$. Viceversa, ogni soluzione $\theta$ della prima equazione dà $\rho$ tramite la seconda equazione lineare, e $y = \rho \sin\theta$ risolve l'equazione del secondo ordine.

Tre fatti seguono dall'@eq:strm-pruefer.

1. Gli zeri di $y$ sono i punti in cui $\theta$ è un multiplo di $\pi$.
2. In un punto di questo tipo $\theta' = 1 / p > 0$. Quindi $\theta$ attraversa ogni livello $j \pi$ in senso crescente, e una volta superato il livello resta sopra.
3. La condizione al contorno $\cos\alpha \, y(a) - \sin\alpha \, p(a) y'(a) = 0$ diventa $\rho \sin(\theta(a) - \alpha) = 0$, cioè $\theta(a) \equiv \alpha \pmod{\pi}$. Allo stesso modo la condizione in $b$ è $\theta(b) \equiv \beta \pmod{\pi}$.

Per il problema fissiamo l'angolo iniziale $\theta(a) = \alpha \in [0, \pi)$ e scriviamo $\theta(t, \lambda)$ per la soluzione dell'@eq:strm-pruefer con $Q = \lambda w - q$. La soluzione $y$ dell'equazione con $y(a) = \sin\alpha$ e $p(a) y'(a) = \cos\alpha$ soddisfa la condizione in $a$, e $\theta(\cdot, \lambda)$ è il suo angolo. Per il secondo fatto si ha $\theta(t, \lambda) > 0$ per $t > a$: se $\alpha > 0$, l'angolo non può mai scendere fino al livello $0$, e se $\alpha = 0$ cresce subito. Quindi $\lambda$ è un autovalore esattamente quando
$$ \theta(b, \lambda) = \beta + j \pi \quad \text{for some integer } j \ge 0 . $$ {#eq:strm-eigen-angle}
È per questo che prendiamo $\beta$ in $(0, \pi]$: allora $\beta + j\pi$ per $j \ge 0$ percorre tutti i valori in $(0, \infty)$ che sono $\equiv \beta \pmod \pi$.

## Un lemma di confronto per l'angolo

::: lemma lem:strm-angle-comparison (Confronto tra angoli)
Siano $f_1 \le f_2$ continue su $[a, b] \times \mathbb{R}$, con $|f_2(t, \theta) - f_2(t, \psi)| \le K |\theta - \psi|$. Siano $\theta_1' = f_1(t, \theta_1)$ e $\theta_2' = f_2(t, \theta_2)$ su $[a, b]$ con $\theta_1(a) \le \theta_2(a)$. Allora $\theta_1 \le \theta_2$ su $[a, b]$.
:::

::: proof
Sia $d = \theta_1 - \theta_2$. Allora $d' = f_1(t, \theta_1) - f_2(t, \theta_2) \le f_2(t, \theta_1) - f_2(t, \theta_2) \le K |d|$. Supponiamo che $d(t^*) > 0$ per un certo $t^*$. Sia $s$ l'ultimo punto in $[a, t^*]$ con $d(s) \le 0$. Esiste poiché $d(a) \le 0$, e $d(s) = 0$ e $d > 0$ su $(s, t^*]$. Lì $d' \le K d$, quindi $(e^{-K t} d)' \le 0$, e $e^{-K t^*} d(t^*) \le e^{-K s} d(s) = 0$. Questo è falso.
:::

## L'angolo cresce con il parametro

::: proposition prop:strm-pruefer-monotone (Angolo monotono)
Per un problema regolare di Sturm-Liouville, la funzione $\lambda \mapsto \theta(b, \lambda)$ è continua e strettamente crescente su $\mathbb{R}$, con
$$ \lim_{\lambda \to -\infty} \theta(b, \lambda) = 0 , \qquad \lim_{\lambda \to \infty} \theta(b, \lambda) = \infty . $$
:::

::: proof
La continuità segue dalla @prop:dep-parameters, poiché $\lambda$ entra nel membro di destra dell'@eq:strm-pruefer in modo continuo. Per $\lambda_1 < \lambda_2$ i membri destri $f_1$ e $f_2$ dell'@eq:strm-pruefer differiscono di $(\lambda_2 - \lambda_1) w \sin^2\theta \ge 0$, quindi $\theta_1 \le \theta_2$ per il @lem:strm-angle-comparison, con $\theta_i = \theta(\cdot, \lambda_i)$. Per la crescenza stretta sia $d = \theta_2 - \theta_1 \ge 0$ e sia $K$ una maggiorazione della derivata di $f_2$ rispetto a $\theta$. Allora
$$ d' = \big( f_2(t, \theta_2) - f_2(t, \theta_1) \big) + (\lambda_2 - \lambda_1) w \sin^2 \theta_1 \ge -K d + (\lambda_2 - \lambda_1) w \sin^2\theta_1 , $$
quindi $(e^{K t} d)' \ge (\lambda_2 - \lambda_1) e^{K t} w \sin^2\theta_1$. Il membro di destra è continuo, non negativo, e uguale a $0$ solo dove $\theta_1$ è un multiplo di $\pi$, il che per il secondo fatto sopra accade in punti isolati. Integrando da $a$ si ottiene $e^{K b} d(b) > 0$.

Per $\lambda \to \infty$ confrontiamo con un coefficiente costante. Sia $P = \max p$, $m_w = \min w$ e sia $\lambda$ così grande che $M = \lambda m_w - \max q > 0$. Allora $f(t, \theta) \ge \cos^2\theta / P + M \sin^2\theta = g(\theta)$ e per il lemma si ha $\theta(t, \lambda) \ge \psi(t)$, dove $\psi' = g(\psi)$ e $\psi(a) = \alpha$. Questa equazione è a variabili separabili. Poiché
$$ \int_0^\pi \frac{d\psi}{\cos^2\psi / P + M \sin^2\psi} = \pi \sqrt{\frac{P}{M}} , $$
l'angolo $\psi$ ha bisogno del tempo $\pi \sqrt{P / M}$ per crescere di $\pi$. Quindi $\psi(b) \ge \big( \lfloor (b - a) \sqrt{M / P} / \pi \rfloor \big) \pi$, che tende all'infinito con $M$.

Per $\lambda \to -\infty$ sia $0 < \varepsilon < \pi - \alpha$ e sia $\lambda$ così negativo che $Q = \lambda w - q \le -N$ su $[a, b]$ con $N \sin^2 \varepsilon > \max(1/p) + 1$. Nella striscia $\varepsilon \le \theta \le \pi - \varepsilon$ il membro di destra dell'@eq:strm-pruefer è allora al massimo $\max(1/p) - N \sin^2\varepsilon$, un numero negativo $-C$ con $C \to \infty$ per $\lambda \to -\infty$. Se $\alpha < \varepsilon$, l'angolo non può attraversare verso l'alto il livello $\varepsilon$, poiché la sua derivata lì è negativa, e quindi $0 < \theta(b, \lambda) < \varepsilon$. Se $\alpha \ge \varepsilon$, l'angolo decresce con velocità almeno $C$ finché non raggiunge $\varepsilon$, il che richiede al massimo un tempo $(\alpha - \varepsilon)/C$. Per $C$ grande questo è minore di $b - a$, e di nuovo $0 < \theta(b, \lambda) < \varepsilon$.
:::

La @fig:strm-pruefer mostra $\theta(1, \lambda)$ per la corda dell'@ex:strm-euler, con $\alpha = 0$ e $\beta = \pi$. Cresce da valori vicini a $0$ e attraversa i livelli $\pi$, $2\pi$, $3\pi$ e $4\pi$ per $\lambda = 20.79$, $82.42$, $185.13$ e $328.93$, gli autovalori dell'@eq:strm-euler. La derivata $v = \partial\theta / \partial\lambda$ soddisfa anch'essa un'equazione lineare: per il @cor:dep-parameter-derivative, $v' = (Q - 1/p) \sin(2\theta) \, v + w \sin^2\theta$ con $v(a) = 0$, e la formula della variazione delle costanti mostra ancora una volta che $v(b) > 0$.

::: figure fig:strm-pruefer {fig=n4-strm-pruefer width=1.0}
L'angolo di Prüfer $\theta(1, \lambda)$ della corda $-y'' = \lambda w y$ con $w = 1/(1 + t)^2$ e $y(0) = 0$, per $-40 \le \lambda \le 380$. Cresce con $\lambda$, tende a $0$ quando $\lambda \to -\infty$, e incontra i livelli $\pi$, $2\pi$, $3\pi$, $4\pi$ (tratteggiati) esattamente negli autovalori $20.79$, $82.42$, $185.13$, $328.93$.
:::

## Tiro nel parametro

La proposizione trasforma il problema agli autovalori in un problema di ricerca di uno zero di una funzione crescente, come nel metodo di tiro, l'@alg:bvp-shooting. Lì l'incognita era la pendenza in $a$. Qui l'incognita è $\lambda$, e l'errore è misurato dall'angolo in $b$. La @fig:strm-shooting mostra le soluzioni con $y(0) = 0$ e $y'(0) = 1$ della corda per tre valori di $\lambda$. Sotto $\lambda_1$ la soluzione non è ancora scesa a $0$ in $t = 1$, e sopra $\lambda_1$ la soluzione attraversa $0$ prima di $t = 1$.

::: figure fig:strm-shooting {fig=n4-strm-shooting width=1.0}
Soluzioni di $-y'' = \lambda y / (1 + t)^2$ con $y(0) = 0$ e $y'(0) = 1$ per $\lambda = 14$ (tratteggiata), $\lambda = \lambda_1 = 20.79$ (continua) e $\lambda = 28$ (punteggiata). I valori finali $y(1)$ sono $0.206$, $0$ e $-0.131$. Solo l'autovalore soddisfa la condizione $y(1) = 0$.
:::

Il valore $y(1)$ non è una buona funzione per una ricerca, poiché per $\lambda$ grandi oscilla in $\lambda$ e il suo segno non indica quale autovalore è vicino. L'angolo conta gli zeri, quindi dice quale autovalore è: il $k$-esimo autovalore è la radice di $\theta(b, \lambda) = \beta + (k - 1)\pi$, come dimostra la sezione seguente.

::: algorithm alg:strm-pruefer-shoot (Autovalori tramite l'angolo di Prüfer)
1. ingressi: le funzioni $p$, $q$, $w$, l'intervallo $[a, b]$, gli angoli $\alpha$, $\beta$, l'indice $k \ge 1$, il numero $n$ di passi di Runge-Kutta e una tolleranza $\varepsilon$
2. poni come bersaglio $\tau = \beta + (k - 1)\pi$, e definisci $\Theta(\lambda)$ come il valore in $b$ della soluzione dell'@eq:strm-pruefer con $\theta(a) = \alpha$, calcolata con l'@alg:foe-rk4 a $n$ passi
3. poni $\ell = -1$; finché $\Theta(\ell) \ge \tau$, raddoppia $\ell$
4. poni $h = 1$; finché $\Theta(h) < \tau$, raddoppia $h$
5. finché $h - \ell > \varepsilon \max(1, |h|)$:
6. $\quad$ poni $m = (\ell + h)/2$; se $\Theta(m) < \tau$, poni $\ell = m$, altrimenti poni $h = m$
7. restituisci $(\ell + h)/2$
:::

Il pacchetto Go `sturm` di questo volume contiene il metodo come `Eigenvalue`. I suoi cicli si fermano con un errore dopo $60$ raddoppiamenti, il che accade solo quando il problema non è regolare. I passi da 2 a 7 sono queste righe.

```go file=examples/N4/sturm/sturm.go region=pruefer-shoot
target := pr.Beta + float64(k-1)*math.Pi
lo, hi := -1.0, 1.0
for i := 0; pr.Theta(lo, n) >= target; i++ {
    if i == 60 {
        return 0, ErrNoBracket
    }
    lo *= 2
}
for i := 0; pr.Theta(hi, n) < target; i++ {
    if i == 60 {
        return 0, ErrNoBracket
    }
    hi *= 2
}
for hi-lo > tol*math.Max(1, math.Abs(hi)) {
    mid := (lo + hi) / 2
    if pr.Theta(mid, n) < target {
        lo = mid
    } else {
        hi = mid
    }
}
return (lo + hi) / 2, nil
```

I test del pacchetto verificano il metodo su tre problemi con autovalori noti: $-y'' = \lambda y$ su $[0, 1]$ con condizioni di Dirichlet, dove $\lambda_k = (k\pi)^2$, lo stesso con condizioni di Neumann, dove $\lambda_k = ((k - 1)\pi)^2$, e la corda dell'@ex:strm-euler. Con $n = 4000$ passi e $\varepsilon = 10^{-12}$, i primi cinque autovalori della corda coincidono con quelli dell'@eq:strm-euler con un errore relativo di $10^{-6}$, e la $k$-esima autofunzione ha $k - 1$ cambi di segno. Un quarto test prende il problema della @fig:strm-weyl, con una condizione del terzo tipo, e verifica che $\theta(b, \lambda)$ e gli autovalori crescano.

::: check chk:strm-pruefer
1. Trova l'angolo di Prüfer di $y = \sin t$ per $p = 1$, e verifica l'@eq:strm-pruefer con $Q = 1$.
2. Quale angolo $\theta(a)$ appartiene alla condizione $y'(a) = 0$?
3. Per $-y'' = \lambda y$ su $[0, \pi]$ con $y(0) = 0$, calcola $\theta(\pi, 1)$ e $\theta(\pi, 4)$.
:::
