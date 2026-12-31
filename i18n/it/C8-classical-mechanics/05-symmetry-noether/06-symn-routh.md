---
title: Riduzione mediante una coordinata ciclica
source: content/C8-classical-mechanics/05-symmetry-noether/06-symn-routh.md
source_hash: "4f4210c3"
translator: agent
reviewed_by: ""
---

Nel Capitolo 1 il campo centrale è diventato un problema sulla semiretta $r > 0$ con un potenziale efficace. La forma generale di questo passaggio prende il nome da Routh. Se conosci il momento di una coordinata ciclica, puoi eliminare la coordinata dalla lagrangiana [@marsdenratiu1999, Capitolo 8; @landau1976, §41].

## La funzione di Routh

Sia $q^1$ una coordinata ciclica di $L$ in una carta, e poni $\bar{q} = (q^2, \dots, q^n)$ e $\bar{v} = (v^2, \dots, v^n)$ per le restanti. Fissa un valore $c$ e considera i moti con $p_1 = c$. L'equazione
$$ \frac{\partial L}{\partial v^1}(\bar{q}, v^1, \bar{v}, t) = c $$ {#eq:symn-level}
dovrebbe determinare $v^1$. Per questo supponiamo $\partial^2L/\partial(v^1)^2 \ne 0$. Per il [[implicit-function|teorema della funzione implicita]] (@thm:implicit-function), l'@eq:symn-level ha allora vicino a ognuna delle sue soluzioni esattamente una soluzione liscia $v^1 = \psi(\bar{q}, \bar{v}, t)$. Per un sistema naturale, $\partial^2L/\partial(v^1)^2 = g_{11} > 0$, l'equazione è lineare in $v^1$ e $\psi$ è definita ovunque.

::: definition def:symn-routhian (Funzione di Routh)
Sia $q^1$ ciclica e sia $v^1 = \psi(\bar{q}, \bar{v}, t)$ una soluzione dell'@eq:symn-level. La funzione
$$ R(\bar{q}, \bar{v}, t) = L(\bar{q}, \psi, \bar{v}, t) - c\,\psi $$ {#eq:symn-routhian}
è la **funzione di Routh** di $L$ sul livello $p_1 = c$. Si chiama anche routhiana.
:::

::: lean def:symn-routhian
:::

::: proposition prop:symn-routh (Riduzione di Routh)
Sia $q^1$ ciclica, sia $\partial^2L/\partial(v^1)^2 \ne 0$ e sia $R$ la funzione di Routh sul livello $p_1 = c$.

1. Lungo ogni moto con $p_1 = c$ e $v^1 = \psi$, le coordinate $\bar{q}(t)$ soddisfano le equazioni di Lagrange di $R$.
2. Viceversa, se $\bar{q}(t)$ soddisfa le equazioni di Lagrange di $R$ e poni $q^1(t) = q^1_0 + \int_{t_0}^t \psi(\bar{q}, \bar{q}', \tau)\,d\tau$, allora $(q^1(t), \bar{q}(t))$ è un moto di $L$ con $p_1 = c$.
:::

::: proof
Sia $y$ una delle variabili $q^a$, $v^a$ con $a \ge 2$. Per la regola della catena,
$$ \frac{\partial R}{\partial y} = \frac{\partial L}{\partial y} + \Bigl( \frac{\partial L}{\partial v^1} - c \Bigr)\frac{\partial\psi}{\partial y} = \frac{\partial L}{\partial y} $$ {#eq:symn-routh-derivative}
in $v^1 = \psi$, poiché lì la parentesi è nulla. Quindi lungo una curva con $(q^1)' = \psi$ le equazioni di $R$ per le $q^a$ coincidono con le equazioni di $L$ per le $q^a$. Questa è la parte 1. Nella parte 2 la curva ha $(q^1)' = \psi$, quindi soddisfa le equazioni di $L$ per $a \ge 2$. L'equazione per $q^1$ è $\frac{d}{dt}p_1 = 0$ ed è verificata poiché $p_1 = c$.
:::

::: lean prop:symn-routh
:::

Un sistema con $n$ gradi di libertà ne diventa uno con $n - 1$. Alla fine un integrale restituisce la coordinata eliminata.

::: pitfall pit:symn-routh-sign (Sottrai prima $cv^1$)
È sbagliato sostituire $v^1 = \psi$ in $L$ e usare il risultato come lagrangiana. Per il campo centrale ottieni $\frac12mr'^2 + \frac{c^2}{2mr^2} - U$. La sua equazione ha la forza centrifuga con il segno sbagliato.
:::

## Sistemi naturali

Sia $L = \frac12\sum g_{ij}v^iv^j - U$ con $g_{ij}$ e $U$ indipendenti da $q^1$. Se $g_{1a} = 0$ per $a \ge 2$, allora $p_1 = g_{11}v^1$, $\psi = c/g_{11}$ e
$$ R = \frac12\sum_{a, b \ge 2} g_{ab}v^av^b - U_{\mathrm{eff}}(\bar{q}) , \qquad U_{\mathrm{eff}} = U + \frac{c^2}{2g_{11}} . $$ {#eq:symn-amended}
Quindi il sistema ridotto è di nuovo naturale, con un nuovo termine nella sua energia potenziale. Se qualche $g_{1a} \ne 0$, allora con $\beta = \sum_a g_{1a}v^a$ lo stesso calcolo dà
$$ R = \frac12\sum_{a, b \ge 2} \Bigl( g_{ab} - \frac{g_{1a}g_{1b}}{g_{11}} \Bigr)v^av^b + \frac{c\beta}{g_{11}} - U - \frac{c^2}{2g_{11}} . $$ {#eq:symn-routh-general}
Il termine $c\beta/g_{11}$ è lineare nelle velocità, come il termine magnetico dell'@eq:lagm-charge-l.

::: example ex:symn-central (Il campo centrale)
Per l'@eq:symn-polar la coordinata ciclica è $\theta$, con $g_{11} = mr^2$ e $c = M$. Quindi
$$ R = \tfrac12mr'^2 - \Bigl( U(r) + \frac{M^2}{2mr^2} \Bigr) . $$
Questo è il [[effective-potential|potenziale efficace]] della @def:nwtn-effective-potential. L'equazione di Lagrange di $R$ è @eq:nwtn-radial e $\theta' = \psi = M/(mr^2)$.
:::

## Il pendolo sferico

La lagrangiana @eq:lagm-spherical-l ha la coordinata ciclica $\varphi$, con $g_{11} = m\ell^2\sin^2\theta$ e nessun termine misto. Il suo momento è $p_\varphi = m\ell^2\sin^2\theta\,\varphi' = M_z$. Sul livello $M_z = c$, l'@eq:symn-amended dà
$$ R = \tfrac12m\ell^2\theta'^2 - U_{\mathrm{eff}}(\theta) , \qquad U_{\mathrm{eff}}(\theta) = \frac{c^2}{2m\ell^2\sin^2\theta} - mg\ell\cos\theta . $$ {#eq:symn-spherical-r}
Quindi il pendolo nello spazio è un punto sull'intervallo $0 < \theta < \pi$. Per $c \ne 0$ il potenziale tende a $+\infty$ ai due estremi. Un moto con energia $E$ resta dove $U_{\mathrm{eff}} \le E$, quindi non raggiunge mai i poli, dove la carta non vale.

::: pitfall pit:symn-poles (Momento angolare verticale nullo)
Per $c = 0$ tutte e due le barriere scompaiono. La pallina resta in un piano verticale. Quando passa per il punto più basso o per quello più alto, $\varphi$ salta di $\pi$. La riduzione vale solo tra due passaggi. Per il moto completo usa l'angolo del pendolo piano, che può essere negativo.
:::

::: example ex:symn-spherical (Un pendolo lanciato lateralmente)
Sia $m = \ell = g = 1$. Tieni la pallina all'altezza del centro, $\theta = \pi/2$, e lanciala orizzontalmente con velocità $1$. Allora $c = 1$ ed $E = \frac12$. I punti di inversione di $\theta$ soddisfano $U_{\mathrm{eff}}(\theta) = \frac12$. Con $z = \cos\theta$ questo diventa
$$ (1 + 2z)(1 - z^2) = 1 , \qquad z\,(2 - z - 2z^2) = 0 . $$
Le radici in $(-1, 1)$ sono $z = 0$ e $z = \frac14(\sqrt{17} - 1) = 0.780776$. Quindi $\theta$ varia tra $38.67$ gradi e $90$ gradi, come mostra la @fig:symn-reduced. Con un'integrazione numerica, un'oscillazione di $\theta$, verso il basso e di nuovo verso l'alto, richiede il tempo $3.4731$. In questo tempo $\varphi$ aumenta di $279.5$ gradi. Quindi la traiettoria della @fig:symn-spherical-pendulum non si chiude dopo un'oscillazione.
:::

::: figure fig:symn-reduced {fig=c8-symn-reduced width=0.85}
Il potenziale efficace del pendolo sferico per $m = \ell = g = 1$ e $c = 1$. Il moto dell'@ex:symn-spherical ha energia $\frac12$ e resta nella banda colorata tra i suoi due punti di inversione.
:::

::: figure fig:symn-spherical-pendulum {fig=c8-symn-spherical-pendulum width=0.6}
Il moto dell'@ex:symn-spherical visto dall'alto, per cinque oscillazioni di $\theta$. Il punto indica l'inizio. La traiettoria resta tra la circonferenza unitaria, che incontra all'altezza del centro, e la circonferenza interna di raggio $\sin 38.67^\circ$.
:::

::: check chk:symn-routh
1. Per quali valori di $c$ l'espressione $U_{\mathrm{eff}}$ dell'@eq:symn-spherical-r ha il suo minimo in $\theta = 60$ gradi, se $m = \ell = g = 1$?
2. Sia $L = \frac12(v^1)^2 + v^1v^2 + (v^2)^2 - U(q^2)$. Calcola $R$ sul livello $p_1 = c$ e l'equazione di Lagrange per $q^2$.
3. Perché il metodo non funziona per $L = q^2v^1 + \frac12(v^2)^2$?
:::
