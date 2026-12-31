---
title: Linearizzazione
source: content/C8-classical-mechanics/04-small-oscillations/02-sosc-linearization.md
source_hash: "ce2c55a4"
translator: agent
reviewed_by: ""
---

Vicino a un minimo un potenziale ha l'aspetto di una parabola. Se teniamo solo questa parabola, le equazioni diventano lineari. Questa sezione rende preciso questo passaggio e dice che cosa si perde.

## Le parti quadratiche

Sia $p$ un equilibrio del sistema naturale $L = T - U$. Prendi una carta con $q(p) = 0$. Le derivate prime di $U$ sono nulle in $0$, quindi il suo polinomio di Taylor inizia con una costante e una forma quadratica.

::: definition def:sosc-quadratic-parts (Parti quadratiche)
Siano $T_0$ e $U_0$ le matrici simmetriche con elementi
$$ (T_0)_{ij} = g_{ij}(0) , \qquad (U_0)_{ij} = \frac{\partial^2 U}{\partial q^i\partial q^j}(0) . $$
Le parti quadratiche dell'energia cinetica e dell'energia potenziale in $p$ sono
$$ T_2(v) = \tfrac12\, v \cdot T_0v , \qquad U_2(q) = \tfrac12\, q \cdot U_0q . $$ {#eq:sosc-quadratic}
La funzione $L_2(q, v) = T_2(v) - U_2(q)$ è la lagrangiana linearizzata in $p$.
:::

::: lean def:sosc-quadratic-parts
:::

Qui $q$ e $v$ sono colonne di $n$ numeri. La matrice $T_0$ è sempre definita positiva. La matrice $U_0$ è solo simmetrica.

Sia $\tilde{q} = \chi(q)$ un'altra carta con $\chi(0) = 0$ e sia $J = D\chi(0)$. Allora
$$ T_0 = J^{\mathsf T}\tilde{T}_0J , \qquad U_0 = J^{\mathsf T}\tilde{U}_0J . $$ {#eq:sosc-congruence}
La prima regola vale perché $\tilde{v} = Jv$ in $p$. Per la seconda, deriva due volte $U(q) = \tilde{U}(\chi(q))$. I termini con le derivate seconde di $\chi$ portano un fattore $\partial\tilde{U}/\partial\tilde{q}^i$, che è $0$ in $p$.

## Le equazioni lineari

::: proposition prop:sosc-linearized (Il sistema linearizzato)
La linearizzazione del campo $Z$ in $(p, 0)$ è il sistema lineare
$$ q' = v , \qquad T_0v' = -U_0q . $$ {#eq:sosc-first-order}
Le sue soluzioni sono i moti della lagrangiana $L_2$, cioè le soluzioni di
$$ T_0q'' + U_0q = 0 . $$ {#eq:sosc-linear}
:::

::: proof
Per l'@eq:lagm-natural-equations il campo è $Z(q, v) = (v, a(q, v))$ con $G(q)a = -\nabla U(q) - b(q, v)$. Qui $G = (g_{ij})$, $\nabla U$ è la colonna delle derivate parziali e ogni elemento di $b$ è una somma di termini $b_{jk}(q)v^jv^k$. La derivata di $b$ in $(0, 0)$ è $0$, poiché $b$ è quadratica in $v$. Deriva $G(q)a = -\nabla U(q) - b$ in $(0, 0)$, dove $a = 0$. La derivata di $a$ nella direzione $(\delta q, \delta v)$ è allora la soluzione $\delta a$ di $G(0)\,\delta a = -U_0\,\delta q$. Poiché $G(0) = T_0$, questa è l'@eq:sosc-first-order. Le equazioni di Lagrange di $L_2$ sono $\frac{d}{dt}(T_0q') = -U_0q$, che è l'@eq:sosc-linear.
:::

::: lean prop:sosc-linearized
:::

Possiamo quindi linearizzare le equazioni del moto, oppure tenere la parte quadratica di $L$. Il secondo modo è più breve, perché non richiede equazioni del moto.

::: example ex:sosc-hoop-frequency (La perlina su un anello rotante)
Per la @prop:lagm-hoop la perlina su un anello di raggio $R$ ha l'equilibrio $q_*$ con $\cos q_* = g/(R\Omega^2)$ quando $\Omega^2 > g/R$. La sua equazione è quella di $L = \frac12mR^2v^2 - V(q)$ con $V(q) = -mgR\cos q - \frac12mR^2\Omega^2\sin^2 q$. Quindi $T_0 = mR^2$ e $U_0 = V''(q_*) = mgR\cos q_* - mR^2\Omega^2\cos 2q_*$. Sostituisci $g/R = \Omega^2\cos q_*$ e $\cos 2q_* = 2\cos^2 q_* - 1$ in questa espressione. Il risultato è $U_0 = mR^2\Omega^2\sin^2 q_*$. L'equazione lineare è $x'' = -\Omega^2\sin^2 q_*\,x$ con $x = q - q_*$, con la pulsazione $\Omega\sin q_*$ della @prop:lagm-hoop.
:::

## Che cosa decidono le equazioni lineari

Sia $U_0$ definita positiva. Vedremo nella Sezione 4.3 che tutte le soluzioni dell'@eq:sosc-linear sono allora somma di oscillazioni. Per $n = 1$ il sistema linearizzato è un [[center-equilibrium|centro]], e per $n$ maggiore tutti gli autovalori dell'@eq:sosc-first-order sono della forma $\pm i\nu$ con $\nu > 0$. I piccoli termini non lineari potrebbero comunque allontanare il moto su tempi lunghi.

Per sistemi generali questo può accadere. La @prop:lzn-center-fails dà sistemi con lo stesso centro della linearizzazione e con soluzioni che si allontanano a spirale. Quindi la linearizzazione non dimostra la stabilità. In meccanica la dimostrazione arriva dall'energia: se $U_0$ è definita positiva, allora $U$ ha un minimo stretto e il @thm:sosc-lagrange-dirichlet si applica direttamente al sistema non lineare.

Quanto è buona l'approssimazione? Poni $q = \varepsilon x$. Le equazioni per $(x, x')$ sono regolari in $x$, $x'$ ed $\varepsilon$, e per $\varepsilon = 0$ sono le equazioni lineari. Quindi su un intervallo di tempo fissato e limitato, $x$ è vicina alla soluzione dell'@eq:sosc-linear con la stessa condizione iniziale quando $\varepsilon$ è piccolo (@thm:dep-continuous). Su intervalli lunghi questo può fallire: il periodo del pendolo cresce con l'ampiezza, quindi dopo molte oscillazioni i due moti sono sfasati.

::: pitfall pit:sosc-flat (Una matrice $U_0$ singolare)
Se $U_0$ non è definita positiva, la parte quadratica in generale non decide la stabilità. Su $\mathbb{R}$ con $T = \frac12v^2$, i potenziali $q^4$ e $-q^4$ hanno tutti e due $U_0 = 0$ in $0$ e la stessa equazione lineare $q'' = 0$. Il primo ha un minimo stretto, quindi $0$ è stabile. Per il secondo, $q'' = 4q^3$, e un punto che parte da fermo in un qualsiasi $q > 0$ si allontana.
:::

::: check chk:sosc-linearization
1. Trova $T_0$ e $U_0$ per un punto di massa $m$ sul filo $y = kx^2$ dell'@exr:lagm-parabola, in $x = 0$, con la coordinata $x$. Poi trova la pulsazione.
2. Usa come coordinata la lunghezza d'arco dello stesso filo. Perché ottieni la stessa pulsazione senza alcun calcolo?
3. La lagrangiana linearizzata di un sistema è $L_2 = \frac12v^2$. Che cosa sai sulla stabilità dell'equilibrio?
:::
