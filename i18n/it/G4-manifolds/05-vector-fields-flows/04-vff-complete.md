---
title: Campi completi
source: content/G4-manifolds/05-vector-fields-flows/04-vff-complete.md
source_hash: "a83d799d"
translator: agent
reviewed_by: ""
---

La rotazione della sfera continua per sempre, mentre le curve di $x^2 \, \partial/\partial x$ terminano. La differenza è una proprietà del campo.

::: definition def:vff-complete (Campo completo)
Un campo vettoriale liscio $X$ su $M$ è un **campo vettoriale completo** quando ognuna delle sue curve integrali massimali è definita su tutto $\mathbb{R}$, cioè quando $\mathcal{D} = \mathbb{R} \times M$.
:::

::: lean def:vff-complete
:::

I campi di $S^1$, $S^2$, $T^2$ e $S^3$ nella @sec:vff-fields sono completi, poiché abbiamo trovato le loro curve su $\mathbb{R}$. Il campo $x^2 \, \partial/\partial x$ su $\mathbb{R}$ non è completo. Né lo è $\partial/\partial x$ su $(0, 1)$, mentre la stessa formula su $\mathbb{R}$ dà un campo completo. Quindi la completezza dipende sia dalla varietà sia dalla formula.

## Campi a supporto compatto

Il supporto di un campo $X$ è la chiusura dell'insieme dei punti dove $X_p \ne 0$.

::: lemma lem:vff-uniform-time (Un tempo uniforme) {lean="none: the statement uses the maximal flow of a vector field, which this library has not defined yet"}
Sia $K \subseteq M$ compatto. Esiste un $\varepsilon > 0$ tale che $(-\varepsilon, \varepsilon) \times K \subseteq \mathcal{D}$.
:::

::: proof
Per il @thm:vff-fundamental-flows, $\mathcal{D}$ è aperto e contiene $\{0\} \times K$. Quindi ogni $p \in K$ ha un intorno $(-\varepsilon_p, \varepsilon_p) \times U_p$ in $\mathcal{D}$. Un numero finito di $U_p$ ricopre $K$. Sia $\varepsilon$ il minimo dei loro $\varepsilon_p$.
:::

::: theorem thm:vff-compact-complete (Il supporto compatto dà la completezza) {lean="none: this library has not stated it yet"}
Un campo vettoriale liscio a supporto compatto è completo. In particolare ogni campo vettoriale liscio su una varietà compatta è completo.
:::

::: proof
Sia $K$ il supporto di $X$, e prendi $\varepsilon$ dal @lem:vff-uniform-time. Per $p \notin K$ si ha $X_p = 0$, e la curva costante in $p$ è una curva integrale su $\mathbb{R}$. Quindi $(-\varepsilon, \varepsilon) \times M \subseteq \mathcal{D}$: ogni curva integrale massimale è definita per $|t| < \varepsilon$ attorno a ognuno dei suoi punti iniziali.

Supponi che $J_p = (a, b)$ con $b < \infty$. Prendi $s \in J_p$ con $s > b - \varepsilon$, e sia $q = \theta_s(p)$. Per il @lem:vff-group-law, $J_q = J_p - s$, il cui estremo destro è $b - s < \varepsilon$. Ma $J_q \supseteq (-\varepsilon, \varepsilon)$. Questa è una contraddizione, quindi $b = \infty$. Allo stesso modo $a = -\infty$.
:::

La dimostrazione dà di più. Se una curva integrale massimale ha un estremo finito, non può restare in un insieme compatto vicino a tale estremo.

::: proposition prop:vff-escape (Lemma di fuga) {lean="none: this library has not stated it yet"}
Sia $\gamma \colon J \to M$ una curva integrale massimale di un campo liscio $X$, e sia $b = \sup J < \infty$. Allora per ogni compatto $K \subseteq M$ esiste un $t_0 \in J$ tale che $\gamma(t) \notin K$ per $t_0 < t < b$.
:::

::: proof
Prendi $\varepsilon$ per $K$ dal @lem:vff-uniform-time. Se $\gamma(s) \in K$ per qualche $s \in J$ con $s > b - \varepsilon$, allora la curva per $q = \gamma(s)$ è definita per $|t| < \varepsilon$. Per il @lem:vff-group-law, $J - s = J_q \supseteq (-\varepsilon, \varepsilon)$, quindi $J \supseteq (s - \varepsilon, s + \varepsilon)$. Poiché $s + \varepsilon > b = \sup J$, questo è falso. Quindi qualsiasi $t_0 \in J$ con $t_0 > b - \varepsilon$ va bene.
:::

Per $x^2 \, \partial/\partial x$ la fuga è visibile nella @fig:vff-escape: la curva per $x_0 > 0$ lascia ogni intervallo $[-R, R]$ prima del tempo $1/x_0$. Anche su $(0, 1)$ le curve del campo $\partial/\partial x$ fuggono, verso l'estremo mancante $1$. Una curva su una varietà compatta non ha un posto dove fuggire, e questa è un'altra dimostrazione del @thm:vff-compact-complete.

Il teorema ha un uso che va oltre le varietà compatte. Moltiplica un campo qualsiasi $X$ per una funzione liscia $\beta$ a supporto compatto. Il campo $\beta X$ è completo, e vicino ai punti dove $\beta = 1$ le sue curve sono le curve di $X$. Questo trucco, con le funzioni a gobba del @lem:tgt-bump, trasforma molte domande locali sui flussi in domande sui flussi completi.

## Gruppi a un parametro

Il flusso di un campo completo è un'applicazione liscia $\theta \colon \mathbb{R} \times M \to M$ con
$$ \theta_0 = \mathrm{id}_M , \qquad \theta_s \circ \theta_t = \theta_{s + t} \quad \text{per ogni } s, t \in \mathbb{R} . $$ {#eq:vff-one-parameter}
Ogni $\theta_t$ è un diffeomorfismo di $M$, con inversa $\theta_{-t}$. Un'applicazione liscia $\theta \colon \mathbb{R} \times M \to M$ con le proprietà @eq:vff-one-parameter è un **gruppo a un parametro di diffeomorfismi** di $M$. Quindi $t \mapsto \theta_t$ è un omomorfismo dal gruppo additivo $\mathbb{R}$ al gruppo dei diffeomorfismi di $M$.

::: proposition prop:vff-one-parameter (I gruppi a un parametro sono flussi) {lean="none: this library has not stated it yet"}
Sia $\theta$ un gruppo a un parametro di diffeomorfismi di $M$. Definisci $X_p = \frac{d}{dt}\big|_{t = 0} \theta_t(p)$, la velocità in $0$ della curva $t \mapsto \theta_t(p)$. Allora $X$ è un campo vettoriale liscio completo, e $\theta$ è il suo flusso.
:::

::: proof
In una carta, le componenti di $X_p$ sono le derivate parziali rispetto a $t$ in $t = 0$ dell'applicazione liscia $\theta$ in coordinate, quindi sono lisce in $p$. Per $p$ e $t$ fissati, @eq:vff-one-parameter dà $\theta_{t + s}(p) = \theta_s(\theta_t(p))$. La derivata rispetto a $s$ in $s = 0$ è la velocità di $t \mapsto \theta_t(p)$ in $t$ a sinistra, e $X_{\theta_t(p)}$ a destra. Quindi questa curva è una curva integrale di $X$ su $\mathbb{R}$ che parte da $p$. È massimale, ed è $\gamma_p$.
:::

Quindi i campi completi e i gruppi a un parametro di diffeomorfismi sono la stessa cosa. Lie chiamava il campo $X$ la trasformazione infinitesimale del gruppo. Le rotazioni $R_t$ dell'@ex:vff-sphere-flow formano un gruppo a un parametro di $S^2$, con il campo $Z$. Il flusso di Kronecker su $T^2$ è il gruppo delle traslazioni di $(t, \alpha t)$ negli angoli. Su $S^{2n - 1}$, il flusso del campo @eq:vff-odd-field è il gruppo a un parametro $\theta_t(z) = e^{it} z$ in coordinate complesse.

::: check chk:vff-complete
1. Il campo $(1 + x^2) \, \partial/\partial x$ su $\mathbb{R}$ è completo? Trova la sua curva per $0$.
2. $x \, \partial/\partial x$ è completo su $\mathbb{R}$? Su $(0, \infty)$? Su $(0, 1)$?
3. Dimostra che $\theta_t(x) = e^t x$ è un gruppo a un parametro di $\mathbb{R}$, e trova il suo campo.
:::
