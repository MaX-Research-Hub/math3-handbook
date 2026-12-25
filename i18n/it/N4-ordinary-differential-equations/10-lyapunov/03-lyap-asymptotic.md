---
title: Stabilità asintotica e bacini di attrazione
source: content/N4-ordinary-differential-equations/10-lyapunov/03-lyap-asymptotic.md
source_hash: "7b6e112c"
translator: agent
reviewed_by: ""
---

Nell'@ex:lyap-find-quadratic, $V(\mathbf{x}(t)) = V(\boldsymbol{\xi}) e^{-2t}$ tende a $0$, e poiché $V \ge \lVert \mathbf{x} \rVert^2$, ogni soluzione tende a $\mathbf{0}$. Ciò che fa tornare indietro le soluzioni è che $\dot V = -2V$ è negativo in ogni punto tranne l'equilibrio. Questa sezione dimostra che una $\dot V$ negativa dà la stabilità asintotica, e usa gli insiemi di livello di $V$ per trovare una regione di punti attratti.

## Funzioni di Ljapunov strette

Una funzione di Ljapunov $V \colon U \to \mathbb{R}$ in $\mathbf{p}$ con $\dot V(\mathbf{x}) < 0$ per ogni $\mathbf{x} \in U$ con $\mathbf{x} \ne \mathbf{p}$ è una **funzione di Ljapunov stretta**. L'energia del pendolo nell'@ex:lyap-pendulum non è stretta, né con né senza attrito, poiché $\dot E = 0$ ovunque $x_2 = 0$.

::: theorem thm:lyap-asymptotic (Teorema di Ljapunov sulla stabilità asintotica)
Sia $\mathbf{f}$ di classe $C^1$ sull'insieme aperto $W \subseteq \mathbb{R}^n$, e sia $\mathbf{p} \in W$ un equilibrio di $\mathbf{x}' = \mathbf{f}(\mathbf{x})$. Se $\mathbf{f}$ ha una funzione di Ljapunov stretta in $\mathbf{p}$, allora $\mathbf{p}$ è un equilibrio asintoticamente stabile.
:::

::: proof
Idea: $V$ decresce lungo ogni soluzione vicino a $\mathbf{p}$; se il suo limite fosse positivo, la soluzione rimarrebbe dove $\dot V$ è lontana da $0$, e $V$ scenderebbe sotto $0$.

Per il @thm:lyap-stability, $\mathbf{p}$ è stabile. Scegliamo $\varepsilon > 0$ con $\overline{B}_\varepsilon \subseteq U$, e sia $\delta$ come nella @def:lyap-stable per questo $\varepsilon$. Mostriamo che $\eta = \delta$ va bene nella @def:lyap-asymptotic. Sia $\boldsymbol{\xi} \in B_\delta$. Allora $\mathbf{x}(t) = \varphi_t(\boldsymbol{\xi})$ esiste e appartiene a $B_\varepsilon$ per ogni $t \ge 0$. Per l'@eq:lyap-chain la funzione $v(t) = V(\mathbf{x}(t))$ non cresce, e $v \ge 0$. Quindi $v(t)$ tende a un limite $L \ge 0$ per $t \to \infty$, e $v(t) \ge L$ per ogni $t \ge 0$.

Passo 1: $L = 0$. Supponiamo $L > 0$. Poiché $V$ è continua e $V(\mathbf{p}) = 0$, esiste un $\rho \in (0, \varepsilon)$ con $V < L$ su $B_\rho$. Poiché $v(t) \ge L$, la soluzione non entra mai in $B_\rho$. Quindi resta nell'insieme compatto $K = \{ \mathbf{x} : \rho \le \lVert \mathbf{x} - \mathbf{p} \rVert \le \varepsilon \}$. La funzione continua $\dot V$ è negativa su $K$, quindi vi ha un massimo $-\mu < 0$. Allora $v(t) = v(0) + \int_0^t \dot V(\mathbf{x}(s)) \, ds \le v(0) - \mu t$, che è negativo per $t$ grande. Questo contraddice $v \ge 0$.

Passo 2: $\mathbf{x}(t) \to \mathbf{p}$. Supponiamo il contrario. Allora esistono un $\rho \in (0, \varepsilon)$ e tempi $t_k \to \infty$ con $\mathbf{x}(t_k) \in K$, con $K$ come nel Passo 1. Il minimo $m$ di $V$ su $K$ è positivo, quindi $v(t_k) \ge m$ per ogni $k$. Questo contraddice $v(t) \to 0$.
:::

La dimostrazione richiede $\dot V < 0$ solo su $B_\varepsilon$ privato di $\mathbf{p}$, e solo per una soluzione che resta in un insieme compatto. Useremo di nuovo questa forma per gli insiemi di sottolivello.

::: example ex:lyap-cubic-pair (La linearizzazione è una rotazione)
Prendiamo $x_1' = -x_2 - x_1^3$, $x_2' = x_1 - x_2^3$. La linearizzazione in $\mathbf{0}$ è la rotazione $x_1' = -x_2$, $x_2' = x_1$, un centro. Con $V = x_1^2 + x_2^2$,
$$ \dot V = 2 x_1 (-x_2 - x_1^3) + 2 x_2 (x_1 - x_2^3) = -2 (x_1^4 + x_2^4) , $$
che è negativo tranne che in $\mathbf{0}$. Quindi $V$ è una funzione di Ljapunov stretta su $\mathbb{R}^2$, e $\mathbf{0}$ è asintoticamente stabile. Il decadimento è lento: da $x_1^4 + x_2^4 \ge \frac12 V^2$ si ha $\dot V \le -V^2$, quindi $V(\mathbf{x}(t)) \le V(\boldsymbol{\xi}) / (1 + V(\boldsymbol{\xi}) t)$. Da $x_1^4 + x_2^4 \le V^2$ si ha $\dot V \ge -2V^2$ e una minorazione dello stesso tipo. Quindi $V$ decade come $1/t$, non esponenzialmente. La sezione 10.7 mostra che i segni $+x_1^3$ e $+x_2^3$ rendono l'origine instabile (@ex:lyap-cubic-unstable).
:::

## Il bacino di attrazione

L'insieme di tutti i punti attratti da un equilibrio asintoticamente stabile è quello che interessa nelle applicazioni.

::: definition def:lyap-basin (Bacino di attrazione)
Sia $\mathbf{p}$ un equilibrio asintoticamente stabile di $\mathbf{x}' = \mathbf{f}(\mathbf{x})$. Il **bacino di attrazione** di $\mathbf{p}$ è l'insieme $\mathcal{A}(\mathbf{p})$ dei punti $\boldsymbol{\xi} \in W$ la cui soluzione $\varphi_t(\boldsymbol{\xi})$ esiste per ogni $t \ge 0$ e tende a $\mathbf{p}$ per $t \to \infty$.
:::

::: lean def:lyap-basin
:::

Per la @def:lyap-asymptotic il bacino contiene la palla $B_\eta$. È un insieme invariante (@def:exu-invariant), poiché due punti sulla stessa orbita hanno lo stesso futuro a meno di una traslazione nel tempo. È anche aperto, per la continuità del flusso (@exr:lyap-basin-open). Quando $\mathcal{A}(\mathbf{p}) = W$, diciamo che $\mathbf{p}$ è globalmente asintoticamente stabile. Nell'@ex:lyap-cubic-pair l'origine è globalmente asintoticamente stabile, poiché $V$ è stretta su tutto $\mathbb{R}^2$ e ogni disco $V \le c$ è compatto. La proposizione successiva dà questo ragionamento in generale.

::: proposition prop:lyap-sublevel (Gli insiemi di sottolivello stanno nel bacino)
Sia $\mathbf{p}$ un equilibrio di $\mathbf{x}' = \mathbf{f}(\mathbf{x})$, sia $V \colon U \to \mathbb{R}$ una funzione di Ljapunov in $\mathbf{p}$, e sia $c > 0$. Supponiamo che l'insieme
$$ \Omega_c = \{ \mathbf{x} \in U : V(\mathbf{x}) \le c \} $$ {#eq:lyap-sublevel}
sia compatto. Allora $\Omega_c$ è positivamente invariante, e ogni soluzione che parte da $\Omega_c$ esiste per ogni $t \ge 0$. Se inoltre $\dot V(\mathbf{x}) < 0$ per ogni $\mathbf{x} \in \Omega_c$ con $\mathbf{x} \ne \mathbf{p}$, allora $\mathbf{p}$ è asintoticamente stabile e $\Omega_c \subseteq \mathcal{A}(\mathbf{p})$.
:::

::: proof
Sia $\boldsymbol{\xi} \in \Omega_c$ e $\mathbf{x}(t) = \varphi_t(\boldsymbol{\xi})$. Supponiamo che la soluzione lasci $\Omega_c$, e sia $t_1 \ge 0$ l'estremo superiore dei tempi $s$ con $\mathbf{x}([0, s]) \subseteq \Omega_c$. Allora $\mathbf{x}(t_1) \in \Omega_c$, poiché $\Omega_c$ è chiuso. Essendo $U$ aperto, $\mathbf{x}(t) \in U$ per $t$ in un intervallo $[t_1, t_1 + h)$. Su $[0, t_1 + h)$ la soluzione sta in $U$, quindi $V(\mathbf{x}(t))$ lì non cresce, e $V(\mathbf{x}(t)) \le V(\boldsymbol{\xi}) \le c$. Quindi $\mathbf{x}(t) \in \Omega_c$ su $[0, t_1 + h)$, il che contraddice la scelta di $t_1$. Perciò $\mathbf{x}(t) \in \Omega_c$ finché esiste, e per il @thm:exu-blowup esiste per ogni $t \ge 0$.

Supponiamo ora $\dot V < 0$ su $\Omega_c$ privato di $\mathbf{p}$. L'insieme $U' = \{ \mathbf{x} \in U : V(\mathbf{x}) < c \}$ è aperto e contiene $\mathbf{p}$, e $V$ ristretta a $U'$ è una funzione di Ljapunov stretta. Quindi $\mathbf{p}$ è asintoticamente stabile per il @thm:lyap-asymptotic. Per $\boldsymbol{\xi} \in \Omega_c$ i due passi della dimostrazione del @thm:lyap-asymptotic funzionano con $\Omega_c$ al posto di $\overline{B}_\varepsilon$, poiché la soluzione resta nell'insieme compatto $\Omega_c$. Nel Passo 1 l'insieme $K$ è ora $\Omega_c$ privato di $B_\rho$, che è compatto e non contiene $\mathbf{p}$. Quindi $\mathbf{x}(t) \to \mathbf{p}$.
:::

La dimostrazione usa la compattezza di $\Omega_c$. Per $V = x_1^2 / (1 + x_1^2) + x_2^2$ su $\mathbb{R}^2$ l'insieme $V \le c$ non è limitato quando $c \ge 1$, e allora la proposizione non dice nulla al riguardo.

::: example ex:lyap-basin (Un bacino di bordo noto)
Prendiamo il sistema
$$ x_1' = -x_1 + x_1^2 x_2 , \qquad x_2' = -x_2 . $$ {#eq:lyap-basin-system}
Con $V = x_1^2 + x_2^2$ si ha $\dot V = -2 x_1^2 + 2 x_1^3 x_2 - 2 x_2^2$. In coordinate polari questo è $\dot V = 2 r^2 (r^2 \cos^3 s \sin s - 1)$. Il valore massimo di $\cos^3 s \sin s$ è $3\sqrt3/16$, per $s = \pi/6$. Quindi $\dot V < 0$ sul disco $0 < r^2 < c^* = 16 / (3\sqrt3) \approx 3.079$. Ogni disco chiuso $V \le c$ con $c < c^*$ è compatto, quindi per la @prop:lyap-sublevel il disco aperto $V < c^*$ sta nel bacino. Sul suo bordo $\dot V = 0$ agli angoli $\pi/6$ e $7\pi/6$.

Qui il bacino si conosce esattamente. La seconda equazione dà $x_2 = \xi_2 e^{-t}$. Se $\xi_1 = 0$, allora $x_1 = 0$ per ogni $t$. Se $\xi_1 \ne 0$, allora $u = 1/x_1$ risolve l'equazione lineare $u' = u - \xi_2 e^{-t}$, con soluzione $u(t) = C e^t + \frac12 \xi_2 e^{-t}$, dove $C = 1/\xi_1 - \frac12 \xi_2$. Se $1 - \frac12 \xi_1 \xi_2 > 0$, allora $u$ non ha zeri per $t \ge 0$ e $|u| \to \infty$, quindi $x_1 \to 0$. Se $1 - \frac12 \xi_1 \xi_2 \le 0$, allora $x_1$ non tende a $0$, ed esplode in tempo finito a meno che $\xi_1 \xi_2 = 2$ (@exr:lyap-basin-exact). Quindi $\mathcal{A}(\mathbf{0}) = \{ x_1 x_2 < 2 \}$, e il bordo del bacino è l'iperbole $x_1 x_2 = 2$, che è formata da due orbite.
:::

La @fig:lyap-basin mostra che il disco è solo una piccola parte del bacino. Un'altra $V$ dà un'altra regione certamente attratta, e l'unione di queste regioni sta comunque nel bacino.

::: figure fig:lyap-basin {fig=n4-lyap-basin width=0.8}
Il bacino $x_1 x_2 < 2$ dell'origine per l'@eq:lyap-basin-system (in grigio), delimitato dai due rami dell'iperbole $x_1 x_2 = 2$, che sono orbite. Il disco $V < c^*$ (in colore) è la stima della @prop:lyap-sublevel; $\dot V$ si annulla nei due punti segnati del suo bordo. Le orbite interne al bacino tendono a $\mathbf{0}$, e quelle esterne lasciano la figura.
:::

## Bacini calcolati con un programma

Quando il bacino non è noto, un programma può stimarlo.

::: algorithm alg:lyap-basin (Una stima del bacino su una griglia)
1. ingressi: il campo $\mathbf{f}$, l'equilibrio $\mathbf{p}$, una griglia di punti in un rettangolo, un tempo finale $T$, un passo $h$, e due raggi $r < R$
2. per ogni punto $\boldsymbol{\xi}$ della griglia, poni $\mathbf{x} = \boldsymbol{\xi}$ e $t = 0$
3. $\quad$ finché $t \le T$:
4. $\quad\quad$ se $\lVert \mathbf{x} - \mathbf{p} \rVert < r$, segna $\boldsymbol{\xi}$ come attratto e passa al punto successivo
5. $\quad\quad$ se $\lVert \mathbf{x} - \mathbf{p} \rVert \ge R$ oppure $\mathbf{x}$ non è un numero, segna $\boldsymbol{\xi}$ come non attratto e passa al punto successivo
6. $\quad\quad$ sostituisci $\mathbf{x}$ con un passo dell'@alg:foe-rk4 di ampiezza $h$, e $t$ con $t + h$
7. $\quad$ segna $\boldsymbol{\xi}$ come non attratto
:::

Il raggio $r$ va preso abbastanza piccolo perché la palla $B_r$ stia in una regione che si sa attratta, come un insieme $\Omega_c$ della @prop:lyap-sublevel. Allora un punto segnato come attratto è effettivamente attratto, a meno dell'errore dei passi. Un punto segnato come non attratto potrebbe invece essere solo lento, quindi la stima del bacino è per difetto. Il pacchetto Go `lyapunov` di questo volume ha il metodo come `Basin`. Il ciclo dei passi da 3 a 6 è questo.

```go file=examples/N4/lyapunov/lyapunov.go region=lyap-basin
for t := 0.0; t <= T; t += h {
    d := math.Hypot(x[0]-eq[0], x[1]-eq[1])
    switch {
    case d < r:
        return true
    case !(d < R): // also true for NaN
        return false
    }
    x = rk.RK4(f, t, x, h)
}
return false
```

Il test del pacchetto esegue il metodo sull'@eq:lyap-basin-system con una griglia di $41 \times 41$ punti sul quadrato $[-4, 4]^2$, $T = 40$, $h = 0.01$, $r = 10^{-3}$ e $R = 100$. Ogni punto della griglia con $|x_1 x_2 - 2| \ge 0.1$ cade dal lato giusto dell'iperbole. La frazione della griglia segnata come attratta è $0.6847$. La frazione esatta dell'area del quadrato che sta nel bacino è $1 - (28 - 12 \ln 2)/64 \approx 0.6925$, e la differenza dipende dai punti della griglia vicini all'iperbole.

::: check chk:lyap-asymptotic
1. $V = x_1^2 + x_2^2$ è una funzione di Ljapunov stretta in $\mathbf{0}$ per $x_1' = -x_1$, $x_2' = -x_2 + x_1 x_2$ su tutto $\mathbb{R}^2$? Su quale disco è stretta?
2. L'equilibrio $0$ di $x' = -x + x^3$ è asintoticamente stabile. Trova il suo bacino.
3. Perché il bacino di un equilibrio asintoticamente stabile non contiene mai un secondo equilibrio?
:::
