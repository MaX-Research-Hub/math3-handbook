---
title: "Che cosa nasconde il principio di Dirichlet"
source: content/N9-partial-differential-equations/08-energy-methods/03-pne-counterexample.md
source_hash: "4c117e00"
translator: agent
reviewed_by: ""
---

Riemann usò il principio per dimostrare che esiste una funzione armonica con dati al bordo assegnati: prendi la funzione con l'integrale di Dirichlet minimo. Questo ragionamento ha due lacune. L'integrale può essere infinito per tutte le funzioni con questi valori al bordo. E se è finito, i suoi valori hanno un estremo inferiore, ma niente garantisce che qualche funzione lo raggiunga.

## Dati continui con integrali infiniti

::: proposition prop:pne-hadamard (Esempio di Hadamard) {lean="none: needs a series of harmonic functions on the disc with a nonintegrable Dirichlet integral, a computation with Fourier series of the boundary not done here"}
Sia $B$ il disco unitario e sia $g(\theta) = \sum_{n=1}^\infty n^{-2} \sin(n! \, \theta)$ sul suo bordo.

1. La funzione $g$ è continua. La funzione $u(r, \theta) = \sum_{n=1}^\infty n^{-2} \, r^{n!} \sin(n! \, \theta)$ è continua su $\bar B$, armonica in $B$ e coincide con $g$ su $\partial B$.
2. Per $0 < \rho < 1$ l'integrale di Dirichlet di $u$ sul disco $r < \rho$ è $\pi \sum_{n=1}^\infty n! \, n^{-4} \rho^{2 \cdot n!}$, che tende a $\infty$ per $\rho \to 1$.
3. Ogni $v \in C(\bar B) \cap C^1(B)$ con $v = g$ su $\partial B$ ha $D(v) = \infty$.
:::

::: proof
*Parte 1.* I termini sono in valore assoluto al più $n^{-2}$ per ogni $r \le 1$. Quindi entrambe le serie convergono uniformemente e le somme sono continue. Ogni termine è armonico, essendo la parte immaginaria di $n^{-2} (x + iy)^{n!}$. Un limite uniforme di funzioni armoniche ha la proprietà del valor medio, quindi è armonico (@thm:plp-converse).

*Parte 2.* Per $r \le \rho$ la serie derivata converge uniformemente. Le funzioni $\sin m\theta$ con $m$ diverso sono ortogonali su $(0, 2\pi)$, e lo sono anche i $\cos m\theta$. Quindi l'integrale è la somma degli integrali dei termini, e per il calcolo nell'@ex:pne-disc il termine $r^m \sin m\theta$ dà $\pi m \rho^{2m}$. Per ogni $N$ la somma è almeno la somma dei primi $N$ termini, che tendono a $\pi \sum_{n \le N} n! \, n^{-4}$ per $\rho \to 1$. Questo è grande quanto vogliamo, perché $n! \, n^{-4} \to \infty$.

*Parte 3.* Per $m \ge 1$ sia $b_m(r) = \frac1\pi \int_0^{2\pi} v(r, \theta) \sin m\theta \, d\theta$. La funzione $b_m$ è continua su $[0, 1]$ con $b_m(0) = 0$, e $b_m(1)$ è il coefficiente dei seni di $g$. Per $0 < r < 1$ vale $b_m' = \frac1\pi \int_0^{2\pi} v_r \sin m\theta \, d\theta$ e, integrando per parti, $m b_m = \frac1\pi \int_0^{2\pi} v_\theta \cos m\theta \, d\theta$. Per la disuguaglianza di Bessel, per ogni $M$,
$$ \int_0^{2\pi} \Big( v_r^2 + \frac{v_\theta^2}{r^2} \Big) r \, d\theta \ge \pi \sum_{m=1}^{M} \Big( r \, b_m'^2 + \frac{m^2 b_m^2}{r} \Big) \ge \pi \sum_{m=1}^M 2m \, b_m b_m' = \pi \sum_{m=1}^M m \, (b_m^2)' . $$
Integra su $\varepsilon < r < 1 - \varepsilon$ e fai tendere $\varepsilon \to 0$. Quindi
$$ D(v) \ge \pi \sum_{m=1}^{M} m \, b_m(1)^2 . $$ {#eq:pne-fourier-bound}
Per $M = N!$ il secondo membro è $\pi \sum_{n \le N} n! \, n^{-4}$, che non è limitato.
:::

La @fig:pne-hadamard mostra la funzione $g$ e la crescita dell'integrale.

::: figure fig:pne-hadamard {fig=n9-pne-hadamard width=0.95}
(a) Le somme parziali di $g$ con $3$ e con $5$ termini per $0 \le \theta \le \pi$. I termini successivi cambiano la somma di meno di $\sum_{n > 5} n^{-2} < 0.182$. (b) L'integrale di Dirichlet della somma parziale di $u$ con $N$ termini su tutto il disco, diviso per $\pi$, per $N = 1, \dots, 10$, in scala logaritmica.
:::

Quindi il problema di Dirichlet per $g$ ha una soluzione, e il principio di Dirichlet non riesce a trovarla. Hadamard pubblicò questo ragionamento con le frequenze $2^{2p}$ e i coefficienti $2^{-p}$ [@hadamard1906b]. La funzione $g$ è continua, ma il suo grafico è così irregolare che una membrana tesa sopra questo grafico avrebbe bisogno di un'energia infinita.

## Un estremo inferiore non raggiunto

Weierstrass segnalò la seconda lacuna. Sia $J(v) = \int_{-1}^1 x^2 v'(x)^2 \, dx$ per ogni $v$ di classe $C^1$ su $[-1, 1]$ con $v(-1) = 0$ e $v(1) = 1$. Le funzioni che salgono da $0$ a $1$ in uno strato sottile intorno a $x = 0$ rendono $J(v)$ piccolo quanto vogliamo, perché lì $x^2$ è piccolo. Quindi l'estremo inferiore è $0$. Ma $J(v) = 0$ impone $v' = 0$, e allora $v(-1) = v(1)$. L'@exr:pne-weierstrass contiene il calcolo, e una disuguaglianza con cui Hilbert colmò la lacuna per l'integrale di Dirichlet.

## Il minimo nello spazio dell'energia

Oggi si colma la lacuna con uno spazio completo. Sia $U$ un aperto limitato non vuoto, con un bordo qualsiasi. Lo spazio dell'energia $V(U)$ della @def:psv-energy è formato dai limiti delle funzioni test, e con $D(u, v) = \int_U \nabla u \cdot \nabla v \, dx$ è uno spazio di Hilbert, per la disuguaglianza di Poincaré (@prop:psv-poincare). Qui $D(v) = D(v, v)$.

::: theorem thm:pne-weak (L'energia minima) {lean="none: Mathlib has no Sobolev space H^1_0 with the Riesz representation of the Dirichlet form"}
Sia $U$ un aperto limitato non vuoto, e sia $f \in L^2(U)$. Per $v \in V(U)$ sia $J(v) = \frac12 D(v) - \int_U f v \, dx$.

1. Esiste uno e un solo $u \in V(U)$ tale che $D(u, v) = \int_U f v \, dx$ per ogni $v \in V(U)$.
2. Per ogni $v \in V(U)$ vale $J(v) = J(u) + \frac12 D(v - u)$. Quindi $J$ ha un minimo su $V(U)$ e $u$ è l'unica funzione che lo raggiunge.
3. La funzione $u$ risolve $-\Delta u = f$ nel senso che
$$ -\int_U u \, \Delta\psi \, dx = \int_U f \psi \, dx \qquad \text{per ogni } \psi \in C_c^\infty(U) . $$ {#eq:pne-weak}
:::

::: proof
Il piano: leggere $\int_U f v \, dx$ come un funzionale su uno spazio di Hilbert e rappresentarlo.

*Parte 1.* L'applicazione $\ell(v) = \int_U f v \, dx$ è lineare su $V(U)$. Per la disuguaglianza di Cauchy-Schwarz e per l'@eq:psv-poincare, $|\ell(v)| \le \lVert f \rVert \lVert v \rVert \le \frac d\pi \lVert f \rVert D(v)^{1/2}$, dove $U$ è contenuto tra due piani paralleli a distanza $d$. Quindi $\ell$ è limitato. Per il teorema di Riesz-Fréchet (@thm:hilb-riesz-frechet) esiste uno e un solo $u \in V(U)$ tale che $D(u, v) = \ell(v)$ per ogni $v$.

*Parte 2.* Sia $\varphi = v - u \in V(U)$. Allora $J(u + \varphi) = J(u) + D(u, \varphi) - \ell(\varphi) + \frac12 D(\varphi)$ e i due termini centrali si cancellano. Se $D(\varphi) = 0$, allora $\varphi = 0$ per l'@eq:psv-poincare.

*Parte 3.* Le funzioni test appartengono a $V(U)$. Per $v = \psi$ la parte 1 dà $\int_U \nabla u \cdot \nabla\psi \, dx = \int_U f \psi \, dx$. Per l'@eq:psv-gradient, con $\partial_i \psi$ al posto di $\psi$, il primo membro è $-\int_U u \, \Delta\psi \, dx$.
:::

Questa è l'esistenza, per ogni aperto limitato. Il prezzo è un significato più debole. Non affermiamo che $u$ abbia derivate seconde, né che $u(x) \to 0$ in ogni punto del bordo. Il valore $0$ su $\partial U$ compare solo nell'enunciato $u \in V(U)$. Se $f = 0$ su un aperto $W \subseteq U$, allora lì $u$ è armonica dopo una modifica su un insieme di misura nulla, per il lemma di Weyl (@thm:plp-weyl). E una soluzione classica si ritrova: sia $u_0 \in C^2(U) \cap C(\bar U)$ con $-\Delta u_0 = f$, $u_0 = 0$ su $\partial U$ e $D(u_0) < \infty$. Allora $u_0 \in V(U)$ per la @prop:psv-classical. Integrando per parti, $D(u_0, \psi) = \int_U f \psi \, dx$ per le funzioni test $\psi$, e passando al limite vale $D(u_0, v) = \int_U f v \, dx$ per ogni $v \in V(U)$. Quindi $u_0 = u$.

I valori al bordo entrano attraverso una funzione nota. Sia $G$ di classe $C^2$ su $\bar U$ e sia $w$ la soluzione in $V(U)$ per la sorgente $\Delta G$. Allora $D(w, \varphi) = -D(G, \varphi)$ per ogni $\varphi \in V(U)$ e, come nell'@eq:pne-expand, la funzione $G + w$ ha l'integrale di Dirichlet minimo nella classe $G + V(U)$. Quindi, con valori al bordo in questo senso più debole, il programma di Riemann funziona appena una funzione $G$ ha i valori al bordo assegnati.

::: check chk:pne-counterexample
1. Per quali $s > 0$ la funzione $\sum_{k=1}^\infty 2^{-sk} \, r^{2^k} \cos(2^k \theta)$ ha un integrale di Dirichlet finito sul disco unitario?
2. Sia $f = 1$ e $U = (0, 1)$. Trova $u$ e il valore minimo di $J$.
3. In quale punto della dimostrazione del @thm:pne-weak si usa che $V(U)$ è completo?
:::
