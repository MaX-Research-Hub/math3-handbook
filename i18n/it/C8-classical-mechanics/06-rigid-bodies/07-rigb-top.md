---
title: La trottola pesante
source: content/C8-classical-mechanics/06-rigid-bodies/07-rigb-top.md
source_hash: "d9182989"
translator: agent
reviewed_by: ""
---

Una trottola che gira non cade, anche se la gravità la tira verso il basso. Il suo asse ruota attorno alla verticale. Questa sezione spiega il fenomeno con tre costanti del moto.

## Il corpo e la sua energia potenziale

::: definition def:rigb-heavy-top (Trottola pesante)
Una **trottola pesante** è un corpo rigido con un punto fisso $\mathbf{0}$ nella gravità costante $-g\,\mathbf{e}_3$ dello spazio, il cui centro di massa $\mathbf{c} \ne \mathbf{0}$ nel corpo non coincide con il punto fisso. È una **trottola di Lagrange** se $I_1 = I_2$ e $\mathbf{c} = l\,\mathbf{e}_3$ con $l > 0$, dove $I_1$ e $I_3$ sono i momenti principali rispetto al punto fisso.
:::

::: lean def:rigb-heavy-top
:::

L'energia potenziale è $mg$ volte l'altezza del centro di massa, $U(R) = mg\,(R\mathbf{c}) \cdot \mathbf{e}_3$. Sia $\boldsymbol{\gamma} = R^{\mathsf T}\mathbf{e}_3$ la direzione verso l'alto nel sistema di riferimento del corpo. Il momento della gravità nel corpo è $\mathbf{N} = \mathbf{c} \times (-mg\boldsymbol{\gamma})$. Un vettore fisso nello spazio ruota nel corpo, quindi con l'@eq:rigb-torque
$$ \mathbf{M}' = \mathbf{M} \times \boldsymbol{\Omega} + mg\,\boldsymbol{\gamma} \times \mathbf{c} , \qquad \boldsymbol{\gamma}' = \boldsymbol{\gamma} \times \boldsymbol{\Omega} . $$ {#eq:rigb-heavy}

::: pitfall pit:rigb-fixed-point (Momenti rispetto al punto fisso)
In questa sezione $I_1$ e $I_3$ sono rispetto al punto di sostegno e non al centro di massa. Per una trottola con momenti $I_1^c, I_3^c$ rispetto al centro di massa, la @prop:rigb-parallel-axis dà $I_1 = I_1^c + ml^2$ e $I_3 = I_3^c$.
:::

Per una trottola di Lagrange $U = mgl\cos\theta$, con l'angolo di Eulero $\theta$ dell'asse. Per l'@eq:rigb-euler-omega la lagrangiana è, per $0 < \theta < \pi$,
$$ L = \tfrac12I_1\bigl(\theta'^2 + \varphi'^2\sin^2\theta\bigr) + \tfrac12I_3\bigl(\psi' + \varphi'\cos\theta\bigr)^2 - mgl\cos\theta . $$ {#eq:rigb-top-lagrangian}
Gli angoli $\varphi$ e $\psi$ non compaiono. Sono ciclici (@def:symn-cyclic), quindi $\partial L/\partial\varphi'$ e $\partial L/\partial\psi'$ sono costanti (@prop:symn-cyclic).

::: proposition prop:rigb-top-integrals (Tre integrali della trottola di Lagrange)
Lungo ogni moto di una trottola di Lagrange, l'energia $E = T + U$, la componente $M_3 = I_3\Omega_3$ del momento angolare lungo l'asse del corpo e la sua componente $M_z = \mathbf{M}_s \cdot \mathbf{e}_3 = \mathbf{M} \cdot \boldsymbol{\gamma}$ lungo la verticale sono costanti. Per $0 < \theta < \pi$,
$$ M_3 = \frac{\partial L}{\partial\psi'} = I_3(\psi' + \varphi'\cos\theta) , \qquad M_z = \frac{\partial L}{\partial\varphi'} = I_1\varphi'\sin^2\theta + M_3\cos\theta . $$ {#eq:rigb-top-integrals}
:::

::: proof
L'energia è costante per il @thm:lagm-energy. Per le altre usiamo l'@eq:rigb-heavy, che vale anche in $\theta = 0$ e $\theta = \pi$, dove gli angoli di Eulero non sono definiti. Con $\mathbf{c} = l\mathbf{e}_3$ la terza componente di $\boldsymbol{\gamma} \times \mathbf{c}$ è $0$, e quella di $\mathbf{M} \times \boldsymbol{\Omega}$ è $(I_1 - I_2)\Omega_1\Omega_2 = 0$. Quindi $M_3' = 0$. Nello spazio, il momento $\mathbf{x} \times (-mg\,\mathbf{e}_3)$ è ortogonale a $\mathbf{e}_3$, quindi $M_z' = 0$.

La formula per $M_3$ è la terza riga dell'@eq:rigb-euler-omega. Per l'@eq:rigb-euler-angles, $\boldsymbol{\gamma} = (\sin\theta\sin\psi, \sin\theta\cos\psi, \cos\theta)$, quindi $I_1(\Omega_1\gamma_1 + \Omega_2\gamma_2) = I_1\varphi'\sin^2\theta$. Tutte e due le espressioni sono derivate dell'@eq:rigb-top-lagrangian.
:::

::: lean prop:rigb-top-integrals
:::

## Un grado di libertà

Le due costanti danno $\varphi'$ e $\psi'$ quando $\theta$ è noto:
$$ \varphi' = \frac{M_z - M_3\cos\theta}{I_1\sin^2\theta} , \qquad \psi' = \frac{M_3}{I_3} - \varphi'\cos\theta . $$ {#eq:rigb-top-rates}
Sostituisci $\varphi'$ nell'energia e ometti la costante $M_3^2/(2I_3)$:
$$ E_* = E - \frac{M_3^2}{2I_3} = \tfrac12I_1\theta'^2 + U_{\mathrm{eff}}(\theta) , \qquad U_{\mathrm{eff}}(\theta) = \frac{(M_z - M_3\cos\theta)^2}{2I_1\sin^2\theta} + mgl\cos\theta . $$ {#eq:rigb-top-energy}

::: proposition prop:rigb-top-reduction (L'asse si muove tra due circonferenze)
Considera i moti di una trottola di Lagrange con $M_z$ e $M_3$ dati, $\lvert M_z\rvert \ne \lvert M_3\rvert$.

1. L'asse non è mai verticale, e $I_1\theta'' = -U_{\mathrm{eff}}'(\theta)$.
2. $U_{\mathrm{eff}}$ ha esattamente un punto critico $\theta_0$ in $(0, \pi)$. È il minimo, e $U_{\mathrm{eff}}''(\theta_0) > 0$.
3. O $\theta = \theta_0$ è costante, oppure $\theta$ oscilla periodicamente tra due angoli $\theta_1 < \theta_2$, soluzioni di $U_{\mathrm{eff}}(\theta) = E_*$.
:::

::: proof
Parte 1. Se $\boldsymbol{\gamma} = \pm\mathbf{e}_3$ in qualche istante, allora $M_z = \mathbf{M} \cdot \boldsymbol{\gamma} = \pm M_3$, e questo è escluso. Quindi gli angoli di Eulero sono definiti per ogni $t$. L'equazione di Lagrange per $\theta$ è $I_1\theta'' = I_1\varphi'^2\sin\theta\cos\theta - M_3\varphi'\sin\theta + mgl\sin\theta$, e con l'@eq:rigb-top-rates il secondo membro è $-U_{\mathrm{eff}}'(\theta)$.

Parte 2. Poni $u = \cos\theta \in (-1, 1)$. Per un numero $e$, sia
$$ f_e(u) = \frac{2}{I_1}(1 - u^2)(e - mgl\,u) - \frac{(M_z - M_3u)^2}{I_1^2} = \frac{2\sin^2\theta}{I_1}\bigl(e - U_{\mathrm{eff}}(\theta)\bigr) . $$ {#eq:rigb-cubic}
Questo è un polinomio di grado $3$ in $u$ con coefficiente direttivo positivo, $f_e(1) < 0$ e $f_e(-1) < 0$. Ha uno zero $u_3 > 1$, e al più due zeri in $(-1, 1)$ contati con la molteplicità. Poiché $U_{\mathrm{eff}} \to \infty$ a tutti e due gli estremi, ha un minimo. Sia $\theta_0$ un punto critico qualsiasi, con $e = U_{\mathrm{eff}}(\theta_0)$ e $u_0 = \cos\theta_0$. Allora $f_e$ e $f_e'$ si annullano in $u_0$. Quindi $f_e(u) = c\,(u - u_0)^2(u - u_3)$ con $c > 0$, che è negativo per tutti gli altri $u \in (-1, 1)$. Quindi $U_{\mathrm{eff}} > e$ per tutti gli altri angoli, e $\theta_0$ è l'unico minimo e l'unico punto critico. Da $f_e''(u_0) = 2c(u_0 - u_3) < 0$ si ricava $U_{\mathrm{eff}}''(\theta_0) > 0$.

Parte 3. Se $E_* = U_{\mathrm{eff}}(\theta_0)$, allora $\theta = \theta_0$. Altrimenti $E_*$ è maggiore. Per la parte 2, $U_{\mathrm{eff}}$ decresce su $(0, \theta_0)$ e cresce su $(\theta_0, \pi)$, quindi assume il valore $E_*$ esattamente in un punto per ogni lato, con $U_{\mathrm{eff}}' \ne 0$. Per la @prop:phpl-period, $\theta$ è periodico tra questi due valori.
:::

::: lean prop:rigb-top-reduction
:::

Il moto di $\theta$ è detto nutazione, e il moto di $\varphi$ è detto precessione. Per l'@eq:rigb-top-rates la precessione cambia direzione dove $\cos\theta = M_z/M_3$. Se questo angolo è strettamente compreso tra $\theta_1$ e $\theta_2$, la traiettoria dell'asse ha dei cappi. Se è esterno all'intervallo, la traiettoria è un'onda. Se è $\theta_1$, la traiettoria ha cuspidi, come nella @fig:rigb-top-nutation. Il caso $\lvert M_z\rvert = \lvert M_3\rvert$ richiede attenzione, poiché l'asse può allora diventare verticale.

::: example ex:rigb-top-release (Una trottola lasciata andare)
Sia $I_1 = 1$, $I_3 = \frac12$, $mgl = 1$ e $M_3 = 3$. Tieni ferma la trottola che gira con l'asse a $60°$ e lasciala andare, quindi $\theta' = \varphi' = 0$ all'inizio. Allora $M_z = 3\cos60° = \frac32$ e $E_* = \cos60° = \frac12$. Il polinomio dell'@eq:rigb-cubic è
$$ f(u) = 2(1 - u^2)(\tfrac12 - u) - 9(\tfrac12 - u)^2 = (\tfrac12 - u)\bigl(2 - 2u^2 - \tfrac92 + 9u\bigr) . $$
Il secondo fattore si annulla in $u = (9 - \sqrt{61})/4 = 0.2974$. Quindi l'asse scende a $72.70°$, risale a $60°$, e così via. Una nutazione richiede il tempo $2.28$ e fa avanzare $\varphi$ di $0.79$. La discesa avvia la precessione: per $\theta > 60°$ il numeratore $M_z - M_3\cos\theta$ è positivo.
:::

::: figure fig:rigb-top-nutation {fig=c8-rigb-top-nutation width=1.0}
La traiettoria dell'asse sulla sfera unitaria, per $I_1 = 1$, $I_3 = \frac12$, $mgl = 1$ e $M_3 = 3$. (a) Un'onda, (b) cuspidi, per la trottola dell'@ex:rigb-top-release, (c) cappi. Le due circonferenze sono $\theta = \theta_1$ e $\theta = \theta_2$.
:::

## La trottola addormentata

Una trottola che gira velocemente con l'asse verticale sembra ferma, ed è detta trottola addormentata. Allora $\boldsymbol{\gamma} = \mathbf{e}_3$ e $\boldsymbol{\Omega} = \Omega_3\mathbf{e}_3$ è costante, e l'@eq:rigb-heavy vale. Gli angoli di Eulero non sono definiti proprio qui, quindi usiamo $\mathbf{M}$ e $\boldsymbol{\gamma}$. Diciamo che la rotazione verticale è stabile se $\lvert\boldsymbol{\gamma} - \mathbf{e}_3\rvert$ e $\lvert\boldsymbol{\Omega} - \Omega_3\mathbf{e}_3\rvert$ restano piccoli quanto vogliamo per ogni $t \ge 0$, quando sono sufficientemente piccoli a $t = 0$.

::: proposition prop:rigb-sleeping-top (Quando una trottola può dormire)
La rotazione verticale di una trottola di Lagrange con velocità angolare $\Omega_3$ è stabile se $I_3^2\Omega_3^2 \ge 4I_1mgl$, ed è instabile se $I_3^2\Omega_3^2 < 4I_1mgl$.
:::

::: proof
Dimostriamo qui la stabilità; l'instabilità è l'@exr:rigb-sleeping-top. Per ogni moto sia $p = M_3$, $s = 1 - \gamma_3 \in [0, 2]$, $\mathbf{x} = (M_1, M_2)$ e $\mathbf{y} = (\gamma_1, \gamma_2)$, quindi $\lvert\mathbf{y}\rvert^2 = 1 - \gamma_3^2 = 2s - s^2$. Per la @prop:rigb-top-integrals il numero
$$ V = \Bigl(E - \frac{p^2}{2I_3} - mgl\Bigr) - \frac{p}{2I_1}(M_z - p) = \frac{\lvert\mathbf{x}\rvert^2}{2I_1} - mgl\,s - \frac{p}{2I_1}(\mathbf{x} \cdot \mathbf{y} - ps) $$
è costante. Completa il quadrato e usa $\lvert\mathbf{y}\rvert^2 = 2s - s^2$:
$$ V = \frac{1}{2I_1}\Bigl\lvert\mathbf{x} - \frac p2\mathbf{y}\Bigr\rvert^2 + \Bigl(\frac{p^2}{4I_1} - mgl\Bigr)s + \frac{p^2}{8I_1}s^2 . $$ {#eq:rigb-sleeping-v}
Sia $p_0 = I_3\Omega_3$ con $p_0^2 \ge 4I_1mgl$, e considera un moto che parte vicino alla rotazione verticale. La sua costante $p$ è vicina a $p_0$, e $V$ è vicino a $0$. Il coefficiente di $s$ può essere negativo, ma è almeno $-\eta$ con un $\eta \ge 0$ piccolo quanto vogliamo. Poiché $s \le 2$, l'@eq:rigb-sleeping-v dà
$$ \frac{p^2}{8I_1}s^2 \le V + 2\eta , \qquad \frac{1}{2I_1}\Bigl\lvert\mathbf{x} - \frac p2\mathbf{y}\Bigr\rvert^2 \le V + 2\eta $$
a ogni istante. Poiché $p^2 \ge p_0^2/2 > 0$ per $p$ vicino a $p_0$, $s$ resta piccolo, quindi anche $\mathbf{y}$, e poi $\mathbf{x}$. Quindi $\boldsymbol{\gamma}$ resta vicino a $\mathbf{e}_3$ e $\boldsymbol{\Omega}$ vicino a $\Omega_3\mathbf{e}_3$.
:::

::: lean prop:rigb-sleeping-top
:::

Arnold enuncia la disuguaglianza stretta [@arnold1989, §31]. Anche il caso di uguaglianza è stabile, grazie al termine con $s^2$.

::: example ex:rigb-sleeping-top (Sopra e sotto la soglia)
Sia $I_1 = 1$, $I_3 = \frac12$ e $mgl = 1$. La soglia è $M_3^2 = 4$, cioè $\Omega_3 = 4$. Prendi $M_z = M_3$. Con $w = \tan^2(\theta/2)$ il potenziale efficace è
$$ U_{\mathrm{eff}} = mgl + \frac{M_3^2}{2I_1}\,w - 2mgl\,\frac{w}{1 + w} . $$ {#eq:rigb-sleeping-potential}
Per $M_3 = 2.5$ cresce con $\theta$, e un piccolo errore resta piccolo. Per $M_3 = 1.6$ prima decresce, e poi torna al valore $mgl$ quando $1 + w = 4/1.6^2 = 1.5625$. Lì $\cos\theta = 2/(1 + w) - 1 = 0.28$ e $\theta = 73.74°$. Quindi una trottola che parte vicino alla verticale si allontana fino a circa $74°$ e poi ritorna. La @fig:rigb-sleeping-top mostra tutti e due i potenziali.
:::

::: figure fig:rigb-sleeping-top {fig=c8-rigb-sleeping-top width=0.8}
Il potenziale efficace $U_{\mathrm{eff}}$ di una trottola verticale con $M_z = M_3$, per $I_1 = mgl = 1$. In $\theta = 0$ ha un minimo per $M_3 = 2.5$ e alla soglia $M_3 = 2$, e un massimo per $M_3 = 1.6$. Il punto segnato indica l'angolo $73.74°$, dove l'ultima curva torna all'altezza $mgl$.
:::

::: check chk:rigb-top
1. La trottola dell'@ex:rigb-top-release gira nel verso opposto, $M_3 = -3$, con la stessa partenza da ferma. In che direzione precessa?
2. Una trottola ha $\theta = \pi/2$ e $M_z = 0$ con $M_3 \ne 0$ all'inizio e $\theta' = 0$. L'asse resta orizzontale?
3. Di quale fattore cambia la soglia di $\Omega_3$ se si raddoppia la massa della trottola, con la stessa forma e le stesse dimensioni?
:::
