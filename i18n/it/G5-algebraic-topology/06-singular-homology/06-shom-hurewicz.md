---
title: Il gruppo fondamentale e H₁
source: content/G5-algebraic-topology/06-singular-homology/06-shom-hurewicz.md
source_hash: "1b57fdc5"
translator: agent
reviewed_by: ""
---

Un laccio è un'applicazione $I \to X$ con estremi uguali, e un $1$-simplesso singolare è un'applicazione $\Delta^1 \to X$. Quindi ogni laccio è un $1$-ciclo. Questa sezione mostra che la classe del ciclo dipende solo dalla classe di cammini del laccio, e che l'applicazione che ne risulta, da $\pi_1$ a $H_1$ è l'abelianizzazione. Quindi $H_1$ di ogni spazio connesso per archi si ricava dal suo gruppo fondamentale.

## Cammini come catene

Identifichiamo $\Delta^1$ con $I$ come nella @sec:shom-singular, così che ogni cammino $f$ sia un $1$-simplesso singolare con $\partial f = f(1) - f(0)$. Scrivi $c_x$ per il cammino costante in $x$, $f \cdot g$ per il prodotto di cammini e $\bar{f}$ per il cammino inverso, come nel Capitolo 2. Scrivi $a \sim b$ quando due $1$-catene differiscono per un bordo.

::: lemma lem:shom-paths (Cammini a meno di bordi) {lean="none: this library has not stated it yet"}
Siano $f$ e $g$ cammini in $X$.

1. Ogni cammino costante $c_x$ è un bordo.
2. Se $f \simeq_p g$, allora $f \sim g$.
3. Se $f(1) = g(0)$, allora $f \cdot g \sim f + g$.
4. $\bar{f} \sim -f$.
:::

::: proof
Per la parte 1, il $2$-simplesso singolare costante $\kappa$ di valore $x$ ha $\partial \kappa = c_x - c_x + c_x = c_x$.

Per la parte 2, sia $F \colon I \times I \to X$ un'omotopia di cammini da $f$ a $g$. Quindi $F(s, 0) = f(s)$, $F(s, 1) = g(s)$, $F(0, t) = x$ e $F(1, t) = y$. Taglia il quadrato lungo la diagonale nei triangoli $[(0, 0), (1, 0), (1, 1)]$ e $[(0, 0), (0, 1), (1, 1)]$, e componi queste applicazioni affini con $F$. Ottieni i $2$-simplessi singolari $\tau_1$ e $\tau_2$. Sia $d$ l'applicazione $F$ sulla diagonale. Allora
$$ \partial \tau_1 = c_y - d + f , \qquad \partial \tau_2 = g - d + c_x . $$
Quindi $f - g = \partial (\tau_1 - \tau_2) + c_x - c_y$, che è un bordo per la parte 1.

Per la parte 3, definisci $\tau \colon \Delta^2 \to X$ ponendo $\tau(t_0, t_1, t_2) = (f \cdot g)(\tfrac12 t_1 + t_2)$. Il lato $\tau \circ \delta_2$ è $s \mapsto (f \cdot g)(\tfrac12 s) = f(s)$. Il lato $\tau \circ \delta_0$ è $s \mapsto (f \cdot g)(\tfrac12 + \tfrac12 s) = g(s)$. Il lato $\tau \circ \delta_1$ è $f \cdot g$ (@fig:shom-hurewicz). Quindi $\partial \tau = g - f \cdot g + f$.

Per la parte 4, la parte 3 dà $f \cdot \bar{f} \sim f + \bar{f}$. Per la @prop:fgrp-path-laws, $f \cdot \bar{f} \simeq_p c_x$, e $c_x \sim 0$ per le parti 1 e 2. Quindi $f + \bar{f} \sim 0$.
:::

::: figure fig:shom-hurewicz {fig=g5-shom-hurewicz width=0.8}
Il $2$-simplesso singolare $\tau$ del @lem:shom-paths, parte 3. A sinistra il triangolo $\Delta^2$, con le rette su cui $\tau$ è costante. Ognuna di queste rette è parallela al segmento da $e_1$ al punto medio del lato opposto. A destra la sua immagine: i lati sono $f$, $g$ e $f \cdot g$, quindi $\partial \tau = g - f \cdot g + f$.
:::

L'applicazione $\tau$ della parte 3 è la composizione di $f \cdot g$ con una proiezione del triangolo sul suo lato $[e_0, e_2]$, che manda $e_1$ nel punto medio. Quindi $\tau$ riempie il triangolo $f$, $g$, $f \cdot g$ senza alcuna informazione nuova. Quello che conta è che esiste.

## Il teorema di Hurewicz

::: definition def:shom-hurewicz (Omomorfismo di Hurewicz) {lean="none: Mathlib has no Hurewicz homomorphism"}
Sia $x_0 \in X$. L'**omomorfismo di Hurewicz** è l'applicazione $h \colon \pi_1(X, x_0) \to H_1(X)$, $h[f] = [f]$, che manda la classe di cammini di un laccio nella classe di omologia del laccio come $1$-ciclo.
:::

L'applicazione è ben definita per il @lem:shom-paths, parte 2, ed è un omomorfismo per la parte 3: $h([f][g]) = [f \cdot g] = [f] + [g]$. Il gruppo $H_1(X)$ è abeliano. Quindi per la @prop:hom-abelianization, $h$ si fattorizza attraverso l'abelianizzazione $\pi_1(X, x_0)^{\mathrm{ab}} = \pi_1(X, x_0) / [\pi_1, \pi_1]$.

::: theorem thm:shom-hurewicz (Hurewicz) {lean="none: Mathlib has no theorem of Hurewicz"}
Sia $X$ connesso per archi e $x_0 \in X$. Allora $h \colon \pi_1(X, x_0) \to H_1(X)$ è suriettiva, e il suo nucleo è il sottogruppo dei commutatori. Quindi $h$ induce un isomorfismo
$$ \pi_1(X, x_0)^{\mathrm{ab}} \cong H_1(X) . $$
:::

::: proof
Per ogni punto $x$ scegli un cammino $\gamma_x$ da $x_0$ a $x$, con $\gamma_{x_0} = c_{x_0}$. Estendi $x \mapsto \gamma_x$ per linearità a un omomorfismo $\Gamma \colon C_0(X) \to C_1(X)$. Per un cammino $\sigma$ da $x$ a $y$, poni
$$ \langle \sigma \rangle = \gamma_x \cdot \sigma \cdot \bar{\gamma}_y , $$
un laccio in $x_0$. Per il @lem:shom-paths, parti 3 e 4, $h[\langle \sigma \rangle] = [\sigma + \gamma_x - \gamma_y] = [\sigma - \Gamma(\partial \sigma)]$.

L'applicazione $h$ è suriettiva. Sia $z = \sum_k m_k \sigma_k$ un $1$-ciclo. Allora
$$ h \Big( \prod_k [\langle \sigma_k \rangle]^{m_k} \Big) = \Big[ \sum_k m_k \sigma_k - \Gamma \Big( \partial \sum_k m_k \sigma_k \Big) \Big] = [z - \Gamma(\partial z)] = [z] , $$
poiché $\partial z = 0$.

Il nucleo è contenuto nel sottogruppo dei commutatori. Sia $A = \pi_1(X, x_0)^{\mathrm{ab}}$, scritto additivamente, e sia $q \colon \pi_1(X, x_0) \to A$ l'applicazione quoziente. Definisci un omomorfismo $\Phi \colon C_1(X) \to A$ sulla base ponendo $\Phi(\sigma) = q[\langle \sigma \rangle]$. Sia $\tau$ un $2$-simplesso singolare con vertici $x = \tau(e_0)$, $y = \tau(e_1)$ e $z = \tau(e_2)$, e lati $\sigma_0 = \tau \circ \delta_0$, $\sigma_1 = \tau \circ \delta_1$, $\sigma_2 = \tau \circ \delta_2$. Allora
$$ \langle \sigma_2 \rangle \cdot \langle \sigma_0 \rangle \cdot \overline{\langle \sigma_1 \rangle} \simeq_p \gamma_x \cdot (\sigma_2 \cdot \sigma_0 \cdot \bar{\sigma}_1) \cdot \bar{\gamma}_x $$
per la @prop:fgrp-path-laws, poiché i cammini $\bar{\gamma}_y \cdot \gamma_y$ e $\bar{\gamma}_z \cdot \gamma_z$ si cancellano. Il laccio $\sigma_2 \cdot \sigma_0 \cdot \bar{\sigma}_1$ è $\tau$ applicato a un laccio in $\Delta^2$ lungo il bordo. Questo laccio è omotopo come cammino al laccio costante per la @prop:htpy-convex, poiché $\Delta^2$ è convesso. Quindi $\Phi(\sigma_2) + \Phi(\sigma_0) - \Phi(\sigma_1) = 0$, cioè $\Phi(\partial \tau) = 0$. Quindi $\Phi$ si annulla su $B_1(X)$.

Ora sia $f$ un laccio in $x_0$ con $h[f] = 0$. Allora il ciclo $f$ è un bordo, quindi $\Phi(f) = 0$. Ma $\langle f \rangle = c_{x_0} \cdot f \cdot c_{x_0} \simeq_p f$, quindi $\Phi(f) = q[f]$. Quindi $q[f] = 0$, e $[f]$ sta nel sottogruppo dei commutatori.

Il sottogruppo dei commutatori è contenuto nel nucleo, poiché $H_1(X)$ è abeliano. Quindi il nucleo è il sottogruppo dei commutatori, e $h$ induce un isomorfismo $A \cong H_1(X)$ per la @prop:hom-abelianization. La sua inversa è l'applicazione che $\Phi$ induce su $H_1(X)$.
:::

Se $X$ non è connesso per archi, il @lem:shom-components dà $H_1(X)$ come somma diretta degli $H_1$ delle componenti per archi, e il teorema si applica a ognuna.

## Gli spazi ricorrenti

Il teorema di Hurewicz dà $H_1$ di ogni spazio il cui gruppo ci è noto. Con il @thm:shom-h0 dà i primi due gruppi di omologia.

::: corollary cor:shom-h1-examples (Prima omologia degli spazi ricorrenti) {lean="none: the proof needs the theorem of Hurewicz, which Mathlib does not have"}
Questi spazi hanno come primo gruppo di omologia il gruppo indicato.

1. La circonferenza: $H_1(S^1) \cong \mathbb{Z}$, e la sfera $S^n$ per $n \ge 2$: $H_1(S^n) = 0$.
2. Il wedge di $k$ circonferenze: $\mathbb{Z}^k$.
3. Il toro $T^2$: $\mathbb{Z}^2$, e la superficie $M_g$: $\mathbb{Z}^{2g}$.
4. Il piano proiettivo $\mathbb{R}P^2$: $\mathbb{Z}/2$, e la superficie $N_h$: $\mathbb{Z}^{h-1} \oplus \mathbb{Z}/2$, quindi la bottiglia di Klein $K = N_2$ ha $\mathbb{Z} \oplus \mathbb{Z}/2$.
5. Lo spazio proiettivo $\mathbb{R}P^n$ per $n \ge 2$: $\mathbb{Z}/2$, e lo spazio lenticolare $L(m, r)$: $\mathbb{Z}/m$.
:::

::: proof
Ogni spazio è connesso per archi. La parte 1 segue dal @thm:fgrp-circle e dalla @prop:fgrp-sphere. Per la parte 2, la @prop:svk-wedge dà il gruppo libero su $k$ generatori, la cui abelianizzazione è $\mathbb{Z}^k$. Le parti 3 e 4 sono il @cor:svk-abelianization-distinguishes, che calcola le abelianizzazioni dei gruppi della @prop:svk-surfaces. La bottiglia di Klein è $N_2$ per la @prop:cw-klein-rp2. Per la parte 5 i gruppi $\mathbb{Z}/2$ e $\mathbb{Z}/m$ del @cor:covr-rpn e della @prop:covr-lens sono abeliani.
:::

Questi gruppi coincidono con i gruppi simpliciali $H^\Delta_1$ della @prop:shom-torus, della @prop:shom-rp2 e della @prop:shom-klein. Questo è un primo esempio del confronto della @sec:shom-comparison. Il teorema di Hurewicz non dice niente su $H_2$. Per il toro, la @prop:shom-torus ha trovato un $2$-ciclo del complesso simpliciale, e la @sec:shom-comparison afferma che dà $H_2(T^2) \cong \mathbb{Z}$.

Per la circonferenza, l'isomorfismo manda il laccio $\omega_1$ che compie un giro completo in un generatore di $H_1(S^1)$. Un'applicazione $f \colon S^1 \to S^1$ agisce su $H_1(S^1) \cong \mathbb{Z}$ come moltiplicazione per un intero, il grado di $f$. Per la naturalità di $h$, che segue dalla sua definizione, questo intero è l'$n$ tale che $f_*[\omega_1] = [\omega_n]$ in $\pi_1(S^1)$, per un'applicazione $f$ che fissa il punto base. Il Capitolo 7 definisce il grado di un'applicazione $S^n \to S^n$ nello stesso modo, a partire da $H_n(S^n) \cong \mathbb{Z}$.

Il teorema mostra anche cosa l'omologia perde. La figura a otto ha un gruppo libero di rango $2$, che non è abeliano, e $H_1$ conserva solo $\mathbb{Z}^2$. Uno spazio con gruppo fondamentale perfetto, cioè uguale al suo sottogruppo dei commutatori, ha $H_1 = 0$. Poincaré costruì una $3$-varietà chiusa con questa proprietà nel 1904. Il suo gruppo ha $120$ elementi, e la sua omologia è quella di $S^3$.

::: check chk:shom-hurewicz
1. Usa il @lem:shom-paths per dimostrare che $(f \cdot g) \cdot k \sim f + g + k$ per cammini $f$, $g$, $k$ con estremi compatibili.
2. Siano $a$ e $b$ i due lacci della figura a otto. Calcola $h(a b a^{-1} b^{-1})$ e $h(a^2 b^{-1})$.
3. Quale spazio del @cor:shom-h1-examples ha $H_1 \cong \mathbb{Z}/7$?
:::
