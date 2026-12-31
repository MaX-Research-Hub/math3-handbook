---
title: Risonanza parametrica
source: content/C8-classical-mechanics/04-small-oscillations/07-sosc-parametric.md
source_hash: "bc6cbfeb"
translator: agent
reviewed_by: ""
---

Un bambino su un'altalena non ha bisogno di una spinta dall'esterno. Basta alzarsi e accovacciarsi due volte per ogni oscillazione. Questo cambia un coefficiente dell'equazione.

## Un pendolo con un punto di sospensione mobile

Prendi un modello semplice con lo stesso effetto: un pendolo di lunghezza $\ell$ il cui punto di sospensione si muove su e giù con altezza $z(t)$. Con l'angolo $q$ dalla posizione più bassa,
$$ L = \tfrac12m\bigl( \ell^2q'^2 + 2\ell z'q'\sin q + z'^2 \bigr) - mg(z - \ell\cos q) , \qquad q'' = -\frac{g + z''}{\ell}\sin q . $$ {#eq:sosc-pivot}
Per angoli piccoli si ottiene l'equazione di Hill
$$ q'' = -c(t)\,q , \qquad c(t) = \frac{g + z''(t)}{\ell} . $$ {#eq:sosc-hill}
Se $z$ è periodica, allora $c$ ha lo stesso periodo, che chiamiamo $\tau$.

Sia $M$ la [[monodromy-matrix|matrice di monodromia]] dell'@eq:sosc-hill (@def:lvar-monodromy): porta $(q, q')$ al tempo $0$ in $(q, q')$ al tempo $\tau$.

::: proposition prop:sosc-trace (Il criterio della traccia)
Sia $c \colon \mathbb{R} \to \mathbb{R}$ continua di periodo $\tau$, e sia $M$ la matrice di monodromia di $q'' = -c(t)q$. Allora $\det M = 1$.

1. Se $\lvert\operatorname{tr}M\rvert < 2$, ogni soluzione è limitata per ogni $t \in \mathbb{R}$, insieme alla sua derivata.
2. Se $\lvert\operatorname{tr}M\rvert > 2$, esiste una soluzione $q \ne 0$ con $q(t + \tau) = \rho\,q(t)$ e $\lvert\rho\rvert > 1$, quindi non è limitata.
3. Sia $c(t) = \nu^2(1 + \varepsilon p(t))$ con $\nu > 0$ e una funzione continua $p$ di periodo $\tau$. Se $\nu$ non è un multiplo di $\pi/\tau$, allora $\lvert\operatorname{tr}M\rvert < 2$ per ogni $\varepsilon$ piccolo.
:::

::: proof
Il sistema in $(q, q')$ ha una matrice di traccia $0$, quindi $\det M = 1$ per la formula di Abel (@thm:lvar-abel). I moltiplicatori sono le radici di $\rho^2 - (\operatorname{tr}M)\rho + 1 = 0$, e il loro prodotto è $1$.

1. Le radici sono $e^{\pm i\alpha}$ con $0 < \alpha < \pi$. Sono distinte e hanno valore assoluto $1$. Quindi le soluzioni sono limitate su $[0, \infty)$ per la parte 2 della @prop:lvar-multiplier-stability. Lo stesso vale per $q(-t)$, la cui matrice di monodromia è simile a $M^{-1}$ e ha la stessa traccia.

2. Le radici sono reali e distinte con prodotto $1$, quindi una di esse ha $\lvert\rho\rvert > 1$. Parti da un autovettore di $M$ relativo a $\rho$. Le soluzioni $q(t + \tau)$ e $\rho\,q(t)$ hanno lo stesso dato iniziale in $t = 0$, quindi sono uguali.

3. Per $\varepsilon = 0$ le soluzioni $\cos\nu t$ e $\sin(\nu t)/\nu$ danno $\operatorname{tr}M = 2\cos\nu\tau$. Questa sta strettamente fra $-2$ e $2$, poiché $\nu\tau$ non è un multiplo di $\pi$. La traccia dipende continuamente da $\varepsilon$ (@thm:dep-continuous).
:::

::: lean prop:sosc-trace
:::

Questo è il criterio @thm:lvar-hill di N4. Il caso $\lvert\operatorname{tr}M\rvert = 2$ non è deciso. Per $c = 0$ la traccia è $2$ e $q = t$ non è limitata. Per $c = 1$ e $\tau = 2\pi$ la traccia è ancora $2$ e ogni soluzione è limitata.

::: definition def:sosc-parametric-resonance (Risonanza parametrica)
Un oscillatore $q'' = -\nu^2(1 + \varepsilon p(t))q$ con $\nu > 0$ e una funzione periodica $p$ è in **risonanza parametrica** se ha una soluzione non limitata.
:::

::: lean def:sosc-parametric-resonance
:::

Per la parte 3, una variazione debole del coefficiente può avere questo effetto solo se $\nu$ è vicino a $j\pi/\tau$ per qualche $j = 1, 2, \dots$. Con la pulsazione $\Omega = 2\pi/\tau$ questo significa $\Omega \approx 2\nu/j$. Per $p = \cos\Omega t$ e $\varepsilon$ piccolo il caso più forte è $j = 1$: si varia il coefficiente al doppio della pulsazione dell'oscillazione. Una forza è in risonanza per $\Omega = \nu$, e il moto cresce come $t$. Qui invece il moto richiede un dato iniziale diverso da $0$, e poi cresce del fattore $\lvert\rho\rvert$ a ogni periodo.

## Il diagramma di Mathieu

Se $z''$ è proporzionale a $\cos\Omega t$, scegliamo l'unità di tempo con $\Omega = 1$ e otteniamo
$$ x'' + (a + b\cos t)\,x = 0 , \qquad \tau = 2\pi . $$ {#eq:sosc-mathieu}
Questa è l'[[mathieu-equation|equazione di Mathieu]] di N4 con $t$ al posto di $2t$: se $x$ risolve l'@eq:sosc-mathieu, allora $y(t) = x(2t)$ risolve $y'' + (4a + 4b\cos 2t)y = 0$. Per $b = 0$ la traccia è $2\cos(2\pi\sqrt{a})$, che ha valore assoluto $2$ in $a = j^2/4$. Lì le lingue d'instabilità della @fig:sosc-mathieu incontrano l'asse.

::: figure fig:sosc-mathieu {fig=c8-sosc-mathieu width=0.85}
Il diagramma di stabilità di $x'' + (a + b\cos t)x = 0$. Nelle regioni colorate si ha $\lvert\operatorname{tr}M\rvert > 2$, e lì ci sono soluzioni non limitate. Le lingue incontrano l'asse $b = 0$ in $a = \frac14$, $1$ e $\frac94$ (punti). Una parte sottile della regione stabile entra in $a < 0$, dove il pendolo sta capovolto.
:::

::: example ex:sosc-swing (Un'altalena spinta al doppio della sua pulsazione)
Sia $a = \frac14$ e $b = 0.05$. La pulsazione dell'oscillazione è $\frac12$, e il coefficiente varia con pulsazione $1$, del $20$ percento in più e in meno. La traccia è $-2.02467$. Il moltiplicatore più grande ha $\lvert\rho\rvert = 1.17$, quindi il moto cresce del $17$ percento a ogni semioscillazione. Dopo $15$ semioscillazioni è più di dieci volte più grande. Con $a = 0.3$ e lo stesso $b$ la traccia è $-1.932$, e il moto resta limitato.
:::

::: algorithm alg:sosc-floquet-trace (La traccia di Floquet)
1. In ingresso: una funzione continua $c$ di periodo $\tau > 0$, e il numero $N \ge 1$ di passi
2. poni $h = \tau/N$, e parti con le due colonne $(x, v) = (1, 0)$ e $(0, 1)$
3. per $i = 0, \dots, N - 1$: fai un passo dell'@alg:foe-rk4 per $x' = v$, $v' = -c(t)x$ da $t = ih$, per tutte e due le colonne
4. sia $M$ la matrice delle due colonne
5. restituisci $\operatorname{tr}M$ e $\det M$
:::

Il determinante esatto è $1$, quindi $\lvert\det M - 1\rvert$ è un controllo su $N$. Questo è un passo del ciclo.

```go file=examples/C8/modes/modes.go region=trace
t := float64(i) * h
a0, a1, a2 := a(t), a(t+h/2), a(t+h)
for j := range x { // the two columns of the matrix
    x1, v1 := v[j], -a0*x[j]
    x2, v2 := v[j]+h/2*v1, -a1*(x[j]+h/2*x1)
    x3, v3 := v[j]+h/2*v2, -a1*(x[j]+h/2*x2)
    x4, v4 := v[j]+h*v3, -a2*(x[j]+h*x3)
    x[j] += h / 6 * (x1 + 2*x2 + 2*x3 + x4)
    v[j] += h / 6 * (v1 + 2*v2 + 2*v3 + v4)
}
```

## Il pendolo capovolto

Un pendolo in posizione verticale cade. Ma se il suo punto di sospensione si muove su e giù abbastanza in fretta, può restare in piedi. Si chiama allora **pendolo di Kapitza**. Sia $\phi$ l'angolo dalla posizione verticale e $z = d\cos\Omega t$ con ampiezza $d > 0$. Nell'@eq:sosc-pivot poni $q = \pi + \phi$, e per $\phi$ piccolo
$$ \phi'' = \frac{g - d\,\Omega^2\cos\Omega t}{\ell}\,\phi . $$ {#eq:sosc-inverted}

::: proposition prop:sosc-kapitza (Il pendolo capovolto)
Siano $\alpha = d/\ell$ e $\kappa = g\ell/(d^2\Omega^2)$, e sia $M$ la matrice di monodromia dell'@eq:sosc-inverted per $\tau = 2\pi/\Omega$. Per $\kappa > 0$ fissato,
$$ \operatorname{tr}M = 2 - 4\pi^2\bigl( \tfrac12 - \kappa \bigr)\alpha^2 + O(\alpha^3) \qquad (\alpha \to 0) . $$ {#eq:sosc-kapitza-trace}
Quindi se $d^2\Omega^2 > 2g\ell$, cioè $\kappa < \frac12$, e $\alpha$ è abbastanza piccolo per questo $\kappa$, allora tutte le soluzioni dell'@eq:sosc-inverted sono limitate. Se $d^2\Omega^2 < 2g\ell$ e $\alpha$ è abbastanza piccolo, esiste una soluzione non limitata.
:::

::: proof
Con $s = \Omega t$ l'equazione è $d^2\phi/ds^2 = f(s)\phi$, dove $f = \beta - \alpha\cos s$ e $\beta = g/(\ell\Omega^2) = \kappa\alpha^2$. Il cambio della variabile di tempo non altera la traccia. Integra due volte: una soluzione soddisfa $\phi(s) = \phi(0) + \phi'(0)s + \int_0^s(s - r)f(r)\phi(r)\,dr$. Inserisci questa formula in se stessa più volte, per le due colonne di $M$. Si ottiene una serie convergente $\operatorname{tr}M = 2 + I_1 + I_2 + \cdots$ con
$$ I_n = \int_{0 < s_1 < \dots < s_n < 2\pi}(2\pi - s_n + s_1)(s_2 - s_1)\cdots(s_n - s_{n-1})\,f(s_1)\cdots f(s_n)\,ds_1\cdots ds_n . $$
Per $f = F$ costante la traccia è $2\cosh(2\pi\sqrt{F})$, quindi $I_n$ vale allora $J_nF^n$ con $J_n = 2(2\pi)^{2n}/(2n)!$. Gli altri fattori sono positivi, quindi in generale $\lvert I_n\rvert \le J_n(\alpha + \beta)^n$. La somma su $n \ge 3$ è $O(\alpha^3)$.

Il primo termine è $I_1 = 2\pi\int_0^{2\pi}f\,ds = 4\pi^2\beta$. In $I_2$ il fattore $h(s_2 - s_1)$ con $h(x) = x(2\pi - x)$ è una funzione pari di $s_2 - s_1$ se si prolunga $h$ con periodo $2\pi$. Quindi $I_2$ è la metà dell'integrale sul quadrato intero. La parte con $\beta^2$ è $O(\alpha^4)$, e la parte con $\alpha\beta$ è $0$, poiché l'integrale di $\cos$ su un periodo è $0$. La parte con $\alpha^2$ è
$$ \frac{\alpha^2}{2}\int_0^{2\pi}h(x)\int_0^{2\pi}\cos s\cos(s + x)\,ds\,dx = \frac{\pi\alpha^2}{2}\int_0^{2\pi}x(2\pi - x)\cos x\,dx = -2\pi^2\alpha^2 . $$
La somma è l'@eq:sosc-kapitza-trace. Per $\kappa < \frac12$ e $\alpha$ piccolo la traccia è un po' sotto $2$, e per $\kappa > \frac12$ un po' sopra. Ora usa la @prop:sosc-trace.
:::

::: lean prop:sosc-kapitza
:::

::: example ex:sosc-kapitza (Un punto di sospensione che si muove di un decimo della lunghezza)
Sia $g/\ell = 1$ e $\alpha = d/\ell = 0.1$. La condizione limite è $\Omega > \sqrt{2g\ell}/d = 14.142$. L'@alg:sosc-floquet-trace con $N = 2000$ dà

| $\Omega$ | $10$ | $14$ | $14.5$ | $15$ | $20$ |
| --- | --- | --- | --- | --- | --- |
| $\operatorname{tr}M$ | $2.206$ | $2.005$ | $1.991$ | $1.979$ | $1.901$ |

Per $\Omega = 10$ la posizione verticale è instabile: una soluzione cresce del fattore $1.568$ a ogni periodo del punto di sospensione. La traccia passa per $2$ per $\Omega = 14.173$, un po' sopra $14.142$. Per $\alpha = 0.05$ i due numeri sono $28.300$ e $28.284$. La @fig:sosc-kapitza mostra la traccia per tutte le pulsazioni.
:::

::: figure fig:sosc-kapitza {fig=c8-sosc-kapitza width=0.85}
La traccia del pendolo capovolto con $d/\ell = 0.1$ e $g/\ell = 1$ in funzione della pulsazione $\Omega$ del punto di sospensione. La parte colorata ha $\operatorname{tr}M < 2$. I punti contrassegnano $\Omega = 10$, $14$, $15$ e $20$. La linea tratteggiata è $\sqrt{2g\ell}/d = 14.142$, vicino al punto in cui la traccia passa per $2$.
:::

La proposizione è dimostrata solo per l'equazione lineare e nel limite di $d/\ell$ piccolo. I numeri per $d/\ell = 0.1$ sono calcolati. Nessuna delle due cose dimostra che il pendolo non lineare sia stabile, per lo stesso motivo della @prop:lzn-center-fails. Il fatto che il punto di sospensione tenga in piedi il pendolo è spiegato dalla @prop:kam-kapitza, che fa la media del moto veloce, anche per angoli grandi.

::: check chk:sosc-parametric
1. Calcola $M$ per $c(t) = \nu^2$ costante e ogni $\tau > 0$, e verifica che $\det M = 1$.
2. Un'altalena ha periodo $3$ s. Con quale periodo deve muoversi il suo punto di sospensione per la risonanza parametrica più forte?
3. Un'asta leggera lunga $\ell = 0.2$ m porta una massa in cima, e il suo punto di sospensione si muove con ampiezza $d = 3$ mm. Stima il minor numero di giri al minuto del motore che lo tiene verticale, con $g = 9.81$ m/s$^2$.
:::
