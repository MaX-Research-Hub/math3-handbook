---
title: Campi di covettori
source: content/G4-manifolds/07-tensors-lie-derivative/01-tlie-covectors.md
source_hash: "12883678"
translator: agent
reviewed_by: ""
---

Il Capitolo 2 associava a ogni punto $p$ di una varietà $M$ lo spazio cotangente $T_p^*M$, il duale di $T_pM$, e raccoglieva questi spazi nel fibrato cotangente $T^*M$ (@def:tgt-cotangent-bundle). Per la @sec:vbd-constructions, $T^*M$ è il fibrato duale $(TM)^*$, un fibrato vettoriale di rango $n$. Un campo vettoriale è una sezione di $TM$. Allo stesso modo, un campo di covettori è una sezione di $T^*M$.

::: definition def:tlie-covector-field (Campo di covettori)
Sia $M$ una varietà liscia. Un **campo di covettori** su $M$ è una sezione $\omega$ del fibrato cotangente $T^*M$ (@def:vbd-section): assegna a ogni punto $p$ un covettore $\omega_p \in T_p^*M$. È un **campo di covettori liscio** quando $\omega \colon M \to T^*M$ è liscia. I campi di covettori lisci su $M$ formano uno spazio vettoriale $\mathfrak{X}^*(M)$.
:::

::: lean def:tlie-covector-field
:::

I campi di covettori sono detti anche $1$-forme, come in N2, dove una [[one-form|$1$-forma]] su un insieme aperto di $\mathbb{R}^n$ è un campo di funzioni lineari su $\mathbb{R}^n$ (@def:differential-1-form). In una carta $(U, (x^i))$ i covettori $dx^1|_p, \dots, dx^n|_p$ sono la base duale di $\partial/\partial x^1|_p, \dots, \partial/\partial x^n|_p$ (@prop:tgt-dual-basis). Quindi ogni campo di covettori ha componenti su $U$:
$$ \omega = \sum_{i=1}^n \omega_i \, dx^i , \qquad \omega_i(p) = \omega_p\Big( \frac{\partial}{\partial x^i}\Big|_p \Big) . $$ {#eq:tlie-covector-components}
Nella carta naturale di $T^*M$, il rappresentante locale di $\omega$ è $\mathbf{x} \mapsto (\mathbf{x}, \omega_1, \dots, \omega_n)$. Quindi $\omega$ è liscio esattamente quando le sue componenti sono funzioni lisce in ogni carta di un atlante. Un campo di covettori e un campo vettoriale definiscono una funzione $\omega(X)$, con $\omega(X)(p) = \omega_p(X_p)$. In una carta, $\omega(X) = \sum_i \omega_i X^i$, quindi $\omega(X)$ è liscia quando $\omega$ e $X$ sono lisci.

::: example ex:tlie-differential (Il differenziale di una funzione)
Sia $f \in C^\infty(M)$. I differenziali $df_p$ della @def:tgt-differential formano un campo di covettori $df$, con $df(X) = Xf$ per ogni campo vettoriale $X$. Per l'@eq:tgt-df-coordinates le sue componenti in una carta sono le derivate parziali $\partial f/\partial x^i$, che sono lisce. Quindi $df$ è un campo di covettori liscio. Le funzioni coordinate danno i campi di covettori $dx^i$ su $U$, con componenti costanti $\delta^i_j$.
:::

Non tutti i campi di covettori sono differenziali. Se $\omega = df$ su una carta, allora $\omega_i = \partial f/\partial x^i$, e l'uguaglianza delle derivate parziali miste dà
$$ \frac{\partial \omega_i}{\partial x^j} = \frac{\partial \omega_j}{\partial x^i} \qquad \text{per ogni } i, j . $$ {#eq:tlie-closed}
Il campo $x \, dy$ su $\mathbb{R}^2$ non supera questo test, poiché $\partial x/\partial x = 1$ e $\partial 0/\partial y = 0$. Quindi $x \, dy$ non è $df$ per nessuna funzione $f$, su nessun insieme aperto. Il test @eq:tlie-closed è il test per un [[closed-field|campo chiuso]] di N2 (@def:closed-field). La forma angolare, più avanti, lo supera, eppure non è un differenziale.

## Pullback

Un'applicazione liscia $F \colon M \to N$ trasporta in avanti i vettori tangenti, con il suo differenziale. I covettori, invece, li trasporta all'indietro. Per un campo di covettori $\omega$ su $N$, il pullback $F^*\omega$ è il campo di covettori su $M$ dato da
$$ (F^*\omega)_p(v) = \omega_{F(p)}\big( dF_p(v) \big) , \qquad v \in T_pM . $$ {#eq:tlie-pullback-covector}
Qui $F$ può essere un'applicazione liscia qualsiasi. Un campo vettoriale può essere trasportato in avanti solo con un diffeomorfismo (@def:vff-pushforward), poiché un'applicazione può mandare due punti nello stesso punto e può non essere suriettiva. Un campo di covettori su $N$ ha un valore in ogni punto $F(p)$, quindi ha un pullback con ogni applicazione.

In carte $(x^i)$ di $M$ e $(y^j)$ di $N$, poni $v = \partial/\partial x^i$ nell'@eq:tlie-pullback-covector. Allora $dF_p(\partial/\partial x^i) = \sum_j (\partial F^j/\partial x^i) \, \partial/\partial y^j$, dove $F^j = y^j \circ F$, quindi
$$ F^*\Big( \sum_j \omega_j \, dy^j \Big) = \sum_{i, j} (\omega_j \circ F) \, \frac{\partial F^j}{\partial x^i} \, dx^i . $$ {#eq:tlie-pullback-coordinates}
Sostituisci $y^j = F^j(\mathbf{x})$ e $dy^j = \sum_i (\partial F^j/\partial x^i) \, dx^i$, come in analisi. Le componenti sono lisce, quindi $F^*\omega$ è liscio. La regola della catena (@thm:tgt-chain-rule) dà le regole
$$ F^*(df) = d(f \circ F) , \qquad F^*(h \, \omega) = (h \circ F) \, F^*\omega , \qquad (G \circ F)^* = F^* \circ G^* , $$ {#eq:tlie-pullback-rules}
per $f, h \in C^\infty(N)$ e applicazioni lisce $F \colon M \to N$ e $G \colon N \to P$. Per la prima, $(F^*df)_p(v) = df_{F(p)}(dF_p v) = d(f \circ F)_p(v)$. Quando $M$ è una sottovarietà di $N$ e $F = \iota$ è l'inclusione, $\iota^*\omega$ è la restrizione di $\omega$ ai vettori tangenti a $M$.

::: example ex:tlie-polar-pullback (Coordinate polari)
Sia $P(r, t) = (r\cos t, r\sin t)$ su $(0, \infty) \times \mathbb{R}$. Con $dx = \cos t \, dr - r\sin t \, dt$ e $dy = \sin t \, dr + r\cos t \, dt$,
$$ P^*(-y \, dx + x \, dy) = -r\sin t(\cos t \, dr - r\sin t \, dt) + r\cos t(\sin t \, dr + r\cos t \, dt) = r^2 \, dt . $$
Quindi il campo di covettori $\omega = (-y \, dx + x \, dy)/(x^2 + y^2)$ ha pullback $P^*\omega = dt$.
:::

## La forma angolare

Il campo di covettori $\omega$ dell'@ex:tlie-polar-pullback è definito su tutto $\mathbb{R}^2 \setminus \{0\}$, e le sue componenti sono le componenti del [[angle-field|campo angolare]] di N2 (@eq:li-angle-field). Sul piano privato di una semiretta, l'angolo $\theta$ è una funzione liscia, e $d\theta = \omega$ per l'@ex:tgt-polar-covectors. Per questo motivo $\omega$ è detta forma angolare e si scrive $d\theta$, benché nessuna funzione $\theta$ sia liscia su tutto $\mathbb{R}^2 \setminus \{0\}$. La @fig:tlie-angle-form mostra il perché: le linee di livello di $\theta$ sono semirette, e compiendo un giro completo attorno all'origine, $\theta$ cresce di $2\pi$.

::: figure fig:tlie-angle-form {fig=g4-tlie-angle-form width=1.0}
La forma angolare. (a) Le linee di livello $\theta = k\pi/6$ dell'angolo sul piano privato del semiasse $x$ negativo, con $\theta \in (-\pi, \pi)$. Ogni covettore $d\theta_p$ è $0$ sulla semiretta per $p$, e le linee si stringono vicino all'origine, dove $\lVert d\theta_p \rVert = 1/r$ è grande. (b) Il grafico di $\theta$ lungo la circonferenza unitaria, per $\theta \in (-\pi, \pi)$. Salta di $2\pi$ nel taglio, mentre lì $d\theta$ è liscia.
:::

Per verificare se un campo di covettori è un differenziale, lo integriamo lungo curve, come in N2. Una curva $\gamma \colon [a, b] \to M$ è liscia a tratti quando è continua e liscia su ogni intervallo di una partizione $a = t_0 < t_1 < \dots < t_k = b$.

::: definition def:tlie-line-integral (Integrale di linea di un campo di covettori)
Sia $\omega$ un campo di covettori liscio su $M$, e sia $\gamma \colon [a, b] \to M$ liscia a tratti con partizione $t_0 < \dots < t_k$. L'integrale di linea di $\omega$ lungo $\gamma$ è
$$ \int_\gamma \omega = \sum_{m=1}^k \int_{t_{m-1}}^{t_m} \omega_{\gamma(t)}\big( \gamma'(t) \big) \, dt . $$ {#eq:tlie-line-integral}
:::

::: lean def:tlie-line-integral
:::

Se $\gamma$ sta in una carta, l'@eq:tlie-covector-components dà $\omega_{\gamma(t)}(\gamma'(t)) = \sum_i \omega_i(\gamma(t)) \, (\gamma^i)'(t)$. Quindi l'integrale di linea è l'integrale di linea del campo vettoriale $(\omega_1, \dots, \omega_n)$ lungo la curva $\gamma$ in coordinate, nel senso della @def:line-integral-vector. Tre regole seguono dalla definizione.

1. Un cambio di parametro che mantiene il verso non modifica $\int_\gamma \omega$, mentre uno che lo inverte ne cambia il segno. Questa è la regola di sostituzione, poiché la velocità di $\gamma \circ \phi$ è $\phi'(s) \, \gamma'(\phi(s))$.
2. $\int_\gamma df = f(\gamma(b)) - f(\gamma(a))$. Infatti $df(\gamma'(t)) = (f \circ \gamma)'(t)$, e il teorema fondamentale del calcolo integrale si applica su ogni intervallo della partizione.
3. $\int_\gamma F^*\omega = \int_{F \circ \gamma} \omega$ per un'applicazione liscia $F$, poiché $(F^*\omega)(\gamma'(t)) = \omega(dF(\gamma'(t))) = \omega((F \circ \gamma)'(t))$.

Quindi l'integrale di linea di un differenziale lungo una curva chiusa, una con $\gamma(a) = \gamma(b)$, è $0$.

::: proposition prop:tlie-angle-form (La forma angolare non è un differenziale) {lean="none: this library has not stated it yet"}
Sia $\omega = (-y \, dx + x \, dy)/(x^2 + y^2)$ su $\mathbb{R}^2 \setminus \{0\}$, e sia $\iota \colon S^1 \to \mathbb{R}^2 \setminus \{0\}$ l'inclusione.

1. $\omega$ soddisfa l'@eq:tlie-closed, e $\omega = d\theta$ su ogni insieme aperto dove una funzione angolo $\theta$ è liscia.
2. L'integrale di linea di $\omega$ lungo un giro completo della circonferenza unitaria $c(t) = (\cos t, \sin t)$, $t \in [0, 2\pi]$, è $2\pi$.
3. Non esiste una funzione liscia $f$ su $\mathbb{R}^2 \setminus \{0\}$ con $df = \omega$.
4. Il campo di covettori $\iota^*\omega$ su $S^1$ non ha zeri, e non esiste una funzione liscia $f$ su $S^1$ con $df = \iota^*\omega$.
:::

::: proof
1. $\partial_y(-y/r^2) = (y^2 - x^2)/r^4 = \partial_x(x/r^2)$, con $r^2 = x^2 + y^2$. La seconda affermazione è l'@ex:tgt-polar-covectors.
2. $c = P \circ \sigma$ con $\sigma(t) = (1, t)$, quindi per la regola 3 e l'@ex:tlie-polar-pullback l'integrale è $\int_\sigma dt = \int_0^{2\pi} dt = 2\pi$.
3. Se $df = \omega$, la regola 2 dà $\int_c \omega = f(c(2\pi)) - f(c(0)) = 0$, in contraddizione con la parte 2.
4. La carta angolare di $S^1$ è una parametrizzazione $t \mapsto c(t)$, e $c^*\omega = dt$ per la dimostrazione della parte 2. Quindi $(\iota^*\omega)(\partial_t) = 1$ in ogni punto, e $\iota^*\omega$ non ha zeri. Sia $f$ una funzione liscia su $S^1$. Poiché $S^1$ è compatta, $f$ ha un massimo in un punto $p$. Nella carta angolare, $f \circ c$ ha un massimo all'angolo di $p$, quindi lì la sua derivata è $0$, e $df_p = 0$. Quindi $df \ne \iota^*\omega$.
:::

La dimostrazione della parte 4 mostra di più: su una varietà compatta, il differenziale di ogni funzione ha uno zero. Il campo di covettori $\iota^*\omega$ è il campo $d\theta$ dell'angolo sulla circonferenza. Ogni campo di covettori su $S^1$ è un multiplo costante di $\iota^*\omega$ più un differenziale, per l'@exr:tlie-angle-closed. Il Capitolo 10 ne ricava la prima coomologia di de Rham, $H^1(S^1) \cong \mathbb{R}$.

::: check chk:tlie-covectors
1. Trova le componenti di $F^*(x \, dy)$ per l'applicazione $F(s, t) = (s + t, st)$ da $\mathbb{R}^2$ a $\mathbb{R}^2$.
2. Calcola $\int_c x \, dy$ per la circonferenza unitaria $c(t) = (\cos t, \sin t)$, $t \in [0, 2\pi]$. $x \, dy$ è un differenziale su $\mathbb{R}^2 \setminus \{0\}$?
3. $\omega = 2xy \, dx + x^2 \, dy$ è il differenziale di una funzione su $\mathbb{R}^2$? Se lo è, trova la funzione.
:::
