---
title: Invarianza per omotopia e lemma di Poincaré
source: content/G4-manifolds/10-de-rham/02-drc-homotopy.md
source_hash: "2ec110e8"
translator: agent
reviewed_by: ""
---

Nel piano privato da un punto, un laccio che compie un giro attorno all'origine si può trasportare sulla circonferenza unitaria senza attraversare l'origine. L'integrale di una $1$-forma chiusa non cambia durante il trasporto, poiché i due lacci sono il bordo di un nastro al quale si applica il teorema di Stokes (@exr:df-annulus). La @fig:drc-homotopy mostra due lacci di questo tipo e il nastro che li unisce. Questa sezione dimostra l'enunciato generale: due applicazioni omotope in modo liscio inducono le stesse applicazioni sulla coomologia di de Rham.

::: figure fig:drc-homotopy {fig=g4-drc-homotopy width=1.0}
Un'omotopia nel piano privato da un punto. (a) La circonferenza unitaria e un secondo laccio che compie un giro attorno all'origine, uniti da un'omotopia liscia $H(\cdot, t)$, disegnata in cinque istanti $t$. (b) Il cilindro $S^1 \times [0, 1]$, sul quale è definita $H$, con le sue due circonferenze di bordo. Il pullback $H^*\omega$ di una $1$-forma chiusa è chiuso sul cilindro, e il teorema di Stokes dà lo stesso integrale sulle due circonferenze.
:::

## L'operatore di omotopia

Sia $M$ una varietà e sia $i_t \colon M \to M \times \mathbb{R}$ l'applicazione $i_t(p) = (p, t)$. Sia $\partial_t$ il campo vettoriale su $M \times \mathbb{R}$ lungo il fattore $\mathbb{R}$. Il suo flusso è $\theta_s(p, t) = (p, t + s)$ e vale $i_{t+s} = \theta_s \circ i_t$.

::: definition def:drc-homotopy-operator (Operatore di omotopia) {lean="none: this library has no homotopy operator yet"}
L'**operatore di omotopia** di $M$ è l'applicazione lineare $K \colon \Omega^k(M \times \mathbb{R}) \to \Omega^{k-1}(M)$, per $k \ge 1$, definita da
$$ K\omega = \int_0^1 i_t^* \big( i_{\partial_t} \omega \big) \, dt . $$ {#eq:drc-homotopy-operator}
Per $k = 0$ poni $K\omega = 0$.
:::

L'integrale si calcola punto per punto: in $p \in M$ e per vettori tangenti $v_1, \dots, v_{k-1}$, il valore di $K\omega$ è $\int_0^1 \omega_{(p, t)}(\partial_t, v_1, \dots, v_{k-1}) \, dt$. La funzione integranda è liscia in $(p, t)$, quindi $K\omega$ è una forma liscia. In coordinate locali $x$ su $M$, scrivi $\omega = \sum_I a_I \, dx^I + \sum_J b_J \, dt \wedge dx^J$. Allora $K\omega = \sum_J \big( \int_0^1 b_J(x, t) \, dt \big) dx^J$.

::: lemma lem:drc-homotopy-formula (Formula di omotopia) {lean="none: the statement uses the exterior derivative on a manifold, which this library has not defined yet"}
Per ogni $k$-forma $\omega$ su $M \times \mathbb{R}$,
$$ i_1^*\omega - i_0^*\omega = d(K\omega) + K(d\omega) . $$ {#eq:drc-homotopy-formula}
:::

::: proof
Poiché $i_{t+s} = \theta_s \circ i_t$, si ha $i_{t+s}^*\omega = i_t^*(\theta_s^*\omega)$. Deriva in $s = 0$. La derivata di $\theta_s^*\omega$ in $s = 0$ è la derivata di Lie $\mathcal{L}_{\partial_t}\omega$ (@def:tlie-lie-derivative), quindi $\frac{d}{dt} i_t^*\omega = i_t^*(\mathcal{L}_{\partial_t}\omega)$. La formula di Cartan, l'@eq:dfm-cartan, dà
$$ \frac{d}{dt} i_t^*\omega = i_t^* \, d(i_{\partial_t}\omega) + i_t^* \, i_{\partial_t}(d\omega) = d\big( i_t^* i_{\partial_t}\omega \big) + i_t^* i_{\partial_t}(d\omega) . $$
Integra da $t = 0$ a $t = 1$. L'integrale del primo membro è $i_1^*\omega - i_0^*\omega$, per il teorema fondamentale del calcolo integrale in ogni punto. A destra, $d$ commuta con l'integrale in $t$, poiché in coordinate $d$ deriva i coefficienti in $x$ e si può derivare sotto il segno di integrale. Questo dà l'@eq:drc-homotopy-formula.
:::

## Invarianza per omotopia

Ricorda che un'omotopia liscia da $F$ a $G$ è un'applicazione liscia $H \colon M \times \mathbb{R} \to N$ con $H \circ i_0 = F$ e $H \circ i_1 = G$ (@def:pou-smooth-homotopy).

::: theorem thm:drc-homotopy-invariance (Invarianza per omotopia) {lean="none: the statement uses de Rham cohomology, which Mathlib does not have"}
Siano $F, G \colon M \to N$ applicazioni omotope in modo liscio. Allora $F^* = G^*$ come applicazioni $H^k(N) \to H^k(M)$, per ogni $k$.
:::

::: proof
Sia $H$ un'omotopia liscia da $F$ a $G$ e sia $\omega$ una $k$-forma chiusa su $N$. Allora $H^*\omega$ è chiusa su $M \times \mathbb{R}$. Per l'@eq:drc-homotopy-formula,
$$ G^*\omega - F^*\omega = i_1^* H^*\omega - i_0^* H^*\omega = d\big( K H^*\omega \big) + K\big( H^* d\omega \big) = d\big( K H^*\omega \big) . $$
Quindi $G^*\omega$ e $F^*\omega$ sono coomologhe.
:::

Il teorema è l'**invarianza per omotopia** della coomologia di de Rham. Un'applicazione liscia $F \colon M \to N$ è un'equivalenza omotopica se esiste un'applicazione liscia $G \colon N \to M$ tale che $G \circ F$ sia omotopa in modo liscio a $\mathrm{id}_M$ e $F \circ G$ sia omotopa in modo liscio a $\mathrm{id}_N$. Allora $F^* \circ G^* = \mathrm{id}$ e $G^* \circ F^* = \mathrm{id}$, quindi $F^*$ è un isomorfismo in ogni grado. Varietà omotopicamente equivalenti hanno gruppi di de Rham isomorfi, anche quando le loro dimensioni sono diverse.

::: example ex:drc-punctured (Lo spazio privato dell'origine)
Sia $\iota \colon S^{n-1} \to \mathbb{R}^n \setminus \{0\}$ l'inclusione e $r(x) = x/|x|$. Allora $r \circ \iota = \mathrm{id}$ e $\iota \circ r$ è omotopa in modo liscio all'identità con $H(x, t) = (1 - h(t)) \, x/|x| + h(t) \, x$, con il gradino liscio $h$ dell'@eq:pou-step. $H$ non è mai $0$, poiché con $h(t) \in [0, 1]$ è un multiplo positivo di $x$. Quindi
$$ H^k(\mathbb{R}^n \setminus \{0\}) \cong H^k(S^{n-1}) \quad \text{per ogni }  k . $$ {#eq:drc-punctured}
Per $n = 2$, $H^1(\mathbb{R}^2 \setminus \{0\}) \cong H^1(S^1) \cong \mathbb{R}$, generato dalla classe della forma angolare. La corona circolare $1 < |x| < 2$ dell'@exr:df-annulus ha gli stessi gruppi, per la stessa omotopia.
:::

## Il lemma di Poincaré

Un insieme $U \subseteq \mathbb{R}^n$ si dice stellato rispetto a $0$ se $tx \in U$ per ogni $x \in U$ e ogni $t \in [0, 1]$. Una palla centrata in $0$, un insieme convesso che contiene $0$ e un cono con vertice $0$ sono stellati. La corona circolare non lo è. La @fig:drc-star mostra i raggi lungo i quali l'operatore di omotopia integra.

::: figure fig:drc-star {fig=g4-drc-star width=1.0}
Il lemma di Poincaré. (a) Un insieme aperto stellato di $\mathbb{R}^2$ che non è convesso, con i segmenti dal centro $0$ a vari punti. La primitiva $f(x) = \int_0^1 \omega_{tx}(x) \, dt$ di una $1$-forma chiusa integra lungo questi segmenti. (b) La corona circolare non è stellata: il segmento da $0$ a un punto non sta nell'insieme, e su di essa la forma angolare non ha primitive.
:::

::: theorem thm:drc-poincare-lemma (Lemma di Poincaré) {lean="none: the statement uses de Rham cohomology, which Mathlib does not have"}
Sia $U \subseteq \mathbb{R}^n$ un insieme aperto stellato rispetto a $0$. Allora $H^0(U) \cong \mathbb{R}$ e $H^k(U) = 0$ per $k \ge 1$.
:::

::: proof
Sia $h$ il gradino liscio dell'@eq:pou-step, con $h(t) = 0$ per $t \le 0$, $h(t) = 1$ per $t \ge 1$ e valori in $[0, 1]$. L'applicazione $H(x, t) = h(t) \, x$ manda $U \times \mathbb{R}$ in $U$, poiché $U$ è stellato. È un'omotopia liscia dall'applicazione costante $c(x) = 0$ all'identità. L'applicazione $c$ passa per la varietà di un solo punto $\{0\}$, e un punto non ha forme di grado positivo. Quindi $c^*\omega = 0$ per ogni $k$-forma $\omega$ con $k \ge 1$. Per il @thm:drc-homotopy-invariance, ogni $k$-forma chiusa $\omega$ su $U$ con $k \ge 1$ soddisfa $[\omega] = \mathrm{id}^*[\omega] = c^*[\omega] = 0$. In grado $0$, $U$ è connesso, poiché è unione di segmenti per $0$, e si applica la @prop:drc-h0.
:::

La dimostrazione fornisce una primitiva esplicita, $\omega = d(KH^*\omega)$. Per una $1$-forma chiusa $\omega = \sum_i a_i \, dx^i$ si ha $H^*\omega = \sum_i a_i(h(t)x) \big( h(t) \, dx^i + h'(t) \, x^i \, dt \big)$, e la sostituzione $s = h(t)$ dà
$$ KH^*\omega = \int_0^1 \sum_{i=1}^n a_i(h(t) x) \, x^i \, h'(t) \, dt = \int_0^1 \sum_{i=1}^n a_i(s x) \, x^i \, ds . $$ {#eq:drc-ray-primitive}
Questo è l'integrale di linea di $\omega$ lungo il segmento da $0$ a $x$. La stessa sostituzione in ogni grado $k$ trasforma $KH^*\omega$ nell'operatore cono di N2. Quindi il @thm:drc-poincare-lemma dimostra il @thm:poincare-lemma-forms di N2, che N2 enuncia senza dimostrazione. Ogni punto di una varietà ammette una carta su una palla, quindi ogni forma chiusa di grado positivo è esatta in un intorno di ogni punto. I gruppi di de Rham misurano l'ostacolo a incollare le primitive locali.

::: check chk:drc-homotopy
1. Calcola $H^k(\mathbb{R}^n)$ per ogni $k$ e $H^k$ di una palla aperta.
2. Dimostra che $\mathbb{R}^3 \setminus \{0\}$ e $S^2$ hanno gli stessi gruppi di de Rham. Quale forma su $\mathbb{R}^3 \setminus \{0\}$ ristretta a $S^2$ è la forma d'area?
3. Calcola $K$ della $2$-forma $\omega = t \, dt \wedge dx$ su $\mathbb{R} \times \mathbb{R}$, con $M = \mathbb{R}$ e la coordinata $x$.
:::
