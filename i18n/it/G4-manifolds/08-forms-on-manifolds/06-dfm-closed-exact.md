---
title: Forme chiuse ed esatte
source: content/G4-manifolds/08-forms-on-manifolds/06-dfm-closed-exact.md
source_hash: "ece7de34"
translator: agent
reviewed_by: ""
---

Fai un giro attorno all'origine del piano e tieni traccia dell'angolo. Torni al punto di partenza, ma l'angolo è cresciuto di $2\pi$. Se cammini lungo un laccio che non racchiude l'origine, l'angolo torna al suo valore iniziale. La @fig:dfm-angle mostra i due lacci. La forma angolare $d\theta$ soddisfa $d(d\theta) = 0$, eppure non è il differenziale di una funzione sul piano forato. Questa differenza tra «chiusa» ed «esatta» misura i buchi della varietà.

::: figure fig:dfm-angle {fig=g4-dfm-angle width=1.0}
La forma angolare su $\mathbb{R}^2 \setminus \{0\}$. (a) I raggi di livello dell'angolo $\theta$ nei multipli di $\pi/6$, con due lacci. Il laccio $A$ è l'ellisse $(0.2 + 1.3 \cos s, -0.1 + 0.9 \sin s)$ attorno all'origine. Il laccio $B$ è la circonferenza di raggio $0.5$ centrata in $(1.6, 1.2)$, che non gira attorno all'origine. (b) L'angolo misurato in modo continuo lungo ogni laccio, come funzione di $s \in [0, 2\pi]$. Lungo $A$ cresce di $2\pi$, l'integrale di $d\theta$ su $A$. Lungo $B$ sale e scende e torna al punto di partenza, quindi l'integrale su $B$ è $0$.
:::

## Chiuse ed esatte

Le due parole sono quelle di N2 (@def:closed-form, @def:exact-form), ora su una varietà.

::: definition def:dfm-closed (Forma chiusa) {lean="none: the definition uses the exterior derivative on a manifold, which this library has not defined yet"}
Una forma $\omega \in \Omega^k(M)$ è chiusa se $d\omega = 0$.
:::

::: definition def:dfm-exact (Forma esatta) {lean="none: the definition uses the exterior derivative on a manifold, which this library has not defined yet"}
Una forma $\omega \in \Omega^k(M)$ con $k \ge 1$ è esatta se $\omega = d\eta$ per qualche $\eta \in \Omega^{k-1}(M)$.
:::

Ogni forma esatta è chiusa, poiché $d(d\eta) = 0$ per il @thm:dfm-dd-zero. Tutte e due le proprietà sono conservate da un pullback: se $d\omega = 0$ allora $d(F^*\omega) = F^*(d\omega) = 0$, e se $\omega = d\eta$ allora $F^*\omega = d(F^*\eta)$, per il @thm:dfm-pullback-d. Ogni $k$-forma con $k = \dim M$ è chiusa, perché non esistono forme diverse da zero di grado maggiore. Quindi la forma d'area $\omega$ di $S^2$ e la forma $d\theta \wedge d\varphi$ di $T^2$ sono chiuse. Una $0$-forma chiusa è una funzione con $df = 0$, cioè costante su ogni componente di $M$.

Le forme chiuse di grado $k$ formano uno spazio vettoriale, e quelle esatte formano un sottospazio. La domanda di questa sezione è quando i due spazi coincidono.

## La forma angolare

La forma angolare $d\theta = (-y \, dx + x \, dy)/(x^2 + y^2)$ su $\mathbb{R}^2 \setminus \{0\}$ è chiusa, ma non è esatta (@prop:tlie-angle-form). Il suo pullback sulla circonferenza $S^1$ è la $1$-forma $d\theta$ della circonferenza. Su $S^1$ ogni $1$-forma è chiusa, e le forme chiuse si possono elencare.

::: proposition prop:dfm-angle-form (Le forme chiuse della circonferenza) {lean="none: this library has not stated it yet"}
Sia $\eta$ una $1$-forma su $S^1$, e sia $c = \frac{1}{2\pi} \int_{S^1} \eta$, l'integrale di linea della @def:tlie-line-integral lungo un giro completo nel senso di $\theta$ crescente. Allora esiste una funzione liscia $f$ su $S^1$, unica a meno di una costante, tale che
$$ \eta = c \, d\theta + df . $$ {#eq:dfm-circle-forms}
Quindi $\eta$ è esatta se e solo se il suo integrale è $0$, e $d\theta$ non è esatta.
:::

::: proof
Poiché $d\theta$ non si annulla, $\eta = g \, d\theta$ per una funzione liscia $g$ su $S^1$. Scrivi $\gamma(t) = (\cos t, \sin t)$. Allora $\int_{S^1} \eta = \int_0^{2\pi} g(\gamma(t)) \, dt$, e $\int_0^{2\pi} \big( g(\gamma(t)) - c \big) \, dt = 0$. Poni $f(\gamma(t)) = \int_0^t \big( g(\gamma(s)) - c \big) \, ds$. La funzione integranda ha periodo $2\pi$, e l'integrale su un periodo è $0$. Quindi il secondo membro ha periodo $2\pi$, e $f$ è una funzione ben definita su $S^1$. È liscia, perché $f \circ \gamma$ è liscia e $\gamma$ ha un'inversa locale liscia vicino a ogni punto di $S^1$, una carta angolare. Allora $df = (g - c) \, d\theta$, e questo dà l'@eq:dfm-circle-forms. Se $df_1 = df_2$, allora $f_1 - f_2$ è costante, perché $S^1$ è connessa. L'integrale di $df$ lungo il laccio è $0$ per la @def:tlie-line-integral, quindi $\eta$ è esatta esattamente quando $c = 0$. Per $d\theta$ stessa, $c = 1$.
:::

Le $1$-forme chiuse di $S^1$ a meno di quelle esatte formano quindi una retta, generata dalla classe di $d\theta$. Il numero $c$, moltiplicato per $2\pi$, è l'aumento dell'angolo che si legge lungo un laccio nel riquadro (b) della @fig:dfm-angle. Sul toro $T^2 = S^1 \times S^1$ lo stesso ragionamento, fatto su ogni fattore, mostra che $d\theta$ e $d\varphi$ sono chiuse e che nessuna combinazione $a \, d\theta + b \, d\varphi$ con $(a, b) \ne (0, 0)$ è esatta. Gli integrali lungo le due circonferenze del toro danno $2\pi a$ e $2\pi b$. Il Capitolo 10 trasforma questi conti nella coomologia di de Rham di $S^1$ e $T^2$.

## La forma d'area della sfera

La forma d'area $\omega$ di $S^2$ è chiusa. È il pullback di una forma chiusa su $\mathbb{R}^3 \setminus \{0\}$, che è la forma di flusso del campo $p/\lvert p \rvert^3$ di una carica puntiforme.

::: proposition prop:dfm-area-form-closed (La forma d'area è chiusa) {lean="none: this library has not stated it yet"}
Sia $r = \lvert p \rvert$, e sia $\sigma = \Phi / r^3$ su $\mathbb{R}^3 \setminus \{0\}$, con $\Phi$ come nell'@eq:dfm-area-form-r3.

1. $\sigma$ è chiusa.
2. Il pullback di $\sigma$ su $S^2$ è la forma d'area $\omega$, che è chiusa.
3. Il pullback $h^*\omega$ con l'applicazione di Hopf $h \colon S^3 \to S^2$ è esatto su $S^3$:
$$ h^*\omega = d\alpha , \qquad \alpha = -2 \, (x_1 \, dy_1 - y_1 \, dx_1 + x_2 \, dy_2 - y_2 \, dx_2) . $$ {#eq:dfm-hopf-exact}
:::

::: proof
Per 1, $d(r^{-3}) = -3 r^{-5} (x \, dx + y \, dy + z \, dz)$, e $(x \, dx + y \, dy + z \, dz) \wedge \Phi = r^2 \, dx \wedge dy \wedge dz$. Con $d\Phi = 3 \, dx \wedge dy \wedge dz$ dall'@eq:dfm-d-phi, la regola del prodotto dà
$$ d\sigma = -3 r^{-3} \, dx \wedge dy \wedge dz + 3 r^{-3} \, dx \wedge dy \wedge dz = 0 . $$
Per 2, $r = 1$ su $S^2$, quindi il pullback di $\sigma$ è il pullback di $\Phi$, che è $\omega$ per la @sec:dfm-forms. È chiusa, sia come pullback di una forma chiusa sia come forma di grado massimo. Per 3, $d(x_j \, dy_j - y_j \, dx_j) = 2 \, dx_j \wedge dy_j$, quindi $d\alpha = -4 (dx_1 \wedge dy_1 + dx_2 \wedge dy_2)$ su $\mathbb{R}^4$. Il suo pullback su $S^3$ è $h^*\omega$ per l'@eq:dfm-hopf-pullback.
:::

$\omega$ è esatta su $S^2$? Se $\omega = d\eta$, allora il teorema di Stokes del Capitolo 9 dà $\int_{S^2} \omega = 0$. Ma l'area di $S^2$ è $4\pi$. Quindi $\omega$ è chiusa e non esatta, e la sfera ha un buco di dimensione $2$, come il piano forato ne ha una di dimensione $1$. Lo stesso ragionamento mostra che $\sigma$ non è esatta su $\mathbb{R}^3 \setminus \{0\}$. La parte 3 mostra che l'applicazione di Hopf elimina il buco: la forma chiusa $\omega$, che non è esatta su $S^2$, ha un pullback esatto su $S^3$. Il Capitolo 10 dimostra che ogni $2$-forma chiusa su $S^3$ è esatta.

## Il lemma di Poincaré {#sec:dfm-closed-exact-link-n2 link=N2}

Su un insieme aperto stellato di $\mathbb{R}^n$, ogni $k$-forma chiusa con $k \ge 1$ è esatta (@thm:poincare-lemma-forms). N2 lo ha dimostrato con un operatore cono $K$ che integra lungo i raggi dal centro. Poiché ogni punto di una varietà ha una carta su una palla, una forma chiusa su $M$ è esatta vicino a ogni punto. L'ostacolo all'esattezza su tutta $M$ è globale, come mostrano la forma angolare e la forma d'area. Incollare le primitive locali non funziona in questi esempi perché le primitive differiscono di forme chiuse sulle intersezioni, che non sono necessariamente esatte. Per le forme di N2, vedi [[closed-form|forme chiuse]] e [[exact-form|forme esatte]].

::: check chk:dfm-closed-exact
1. $\eta = x \, dy - y \, dx$ è chiusa su $\mathbb{R}^2$? Il suo pullback su $S^1$ è esatto?
2. Trova una funzione $f$ su $S^1$ tale che $\iota^*\big( (1 + x) \, d\theta \big) = d\theta + df$.
3. $x \, dy \wedge dz$ è esatta su $\mathbb{R}^3$? In caso affermativo, trova una primitiva.
:::
