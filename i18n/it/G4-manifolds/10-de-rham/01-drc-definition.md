---
title: I gruppi di de Rham
source: content/G4-manifolds/10-de-rham/01-drc-definition.md
source_hash: "51353089"
translator: agent
reviewed_by: ""
---

Sul piano privato dell'origine la forma angolare $d\theta = (x \, dy - y \, dx)/(x^2 + y^2)$ è chiusa. Non è esatta, poiché il suo integrale lungo la circonferenza unitaria vale $2\pi$ e non $0$ (@eq:stk-angle-integral). Su $\mathbb{R}^2$ ogni $1$-forma chiusa è esatta (@thm:poincare-lemma-forms). Quindi la differenza tra forme chiuse ed esatte «vede» il buco nell'origine. Questa sezione misura questa differenza con uno spazio vettoriale.

## Forme chiuse a meno di forme esatte

Sia $M$ una varietà di dimensione $n$. La derivata esterna $d \colon \Omega^k(M) \to \Omega^{k+1}(M)$ è lineare. Il suo nucleo è lo spazio $Z^k(M)$ delle $k$-forme chiuse (@def:dfm-closed) e la sua immagine in grado $k$ è lo spazio $B^k(M)$ delle $k$-forme esatte (@def:dfm-exact). Poiché $d \circ d = 0$ (@thm:dfm-dd-zero), ogni forma esatta è chiusa e $B^k(M) \subseteq Z^k(M)$. Poni $\Omega^{-1}(M) = 0$, così $B^0(M) = 0$.

::: definition def:drc-de-rham-group (Gruppo di de Rham) {lean="none: Mathlib has no de Rham cohomology"}
Il gruppo di **coomologia di de Rham** di grado $k$ di $M$ è lo spazio quoziente
$$ H^k(M) = \frac{Z^k(M)}{B^k(M)} = \frac{\ker \big( d \colon \Omega^k(M) \to \Omega^{k+1}(M) \big)}{\operatorname{im} \big( d \colon \Omega^{k-1}(M) \to \Omega^k(M) \big)} . $$ {#eq:drc-de-rham-group}
La classe laterale $[\omega] = \omega + B^k(M)$ di una forma chiusa $\omega$ è la sua **classe di coomologia**. Due forme chiuse sono coomologhe quando hanno la stessa classe, cioè quando la loro differenza è esatta.
:::

Alcuni libri scrivono $H^k_{\mathrm{dR}}(M)$. Il quoziente è quello della @def:quo-quotient-space in A2. Una forma chiusa è esatta se e solo se la sua classe è $0$. Per $k > n$ non esistono forme di grado $k$ diverse da $0$, poiché $\Lambda^k(T_p^*M) = 0$. Quindi $H^k(M) = 0$ per $k > n$, e anche per $k < 0$.

::: example ex:drc-line (La retta reale)
Su $M = \mathbb{R}$ ogni $1$-forma è $g(t) \, dt$, e $d$ di essa è una $2$-forma su una varietà di dimensione $1$, quindi vale $0$. Così ogni $1$-forma è chiusa. Ognuna è anche esatta: $g \, dt = df$ con $f(t) = \int_0^t g(s) \, ds$. Quindi $H^1(\mathbb{R}) = 0$. Una $0$-forma chiusa è una funzione $f$ con $f' = 0$, cioè una costante. Quindi $H^0(\mathbb{R}) \cong \mathbb{R}$.
:::

Lo stesso ragionamento sull'unione disgiunta di due rette dà due costanti, una su ognuna delle due rette. In grado $0$ il gruppo di de Rham conta le componenti di $M$.

::: proposition prop:drc-h0 (Grado zero) {lean="none: the statement uses de Rham cohomology, which Mathlib does not have"}
$H^0(M)$ è lo spazio delle funzioni localmente costanti su $M$. Se $M$ ha $m$ componenti, con $m$ finito, allora $H^0(M) \cong \mathbb{R}^m$.
:::

::: proof
Poiché $B^0(M) = 0$, $H^0(M) = Z^0(M)$ è lo spazio delle funzioni lisce con $df = 0$. In una carta, $df = 0$ dice che ogni derivata parziale di $f$ vale $0$. Quindi su una palla della carta $f$ è costante, per il teorema del valor medio. Quindi $f$ è localmente costante. Viceversa ogni funzione localmente costante è liscia con $df = 0$. Una funzione localmente costante è costante su ogni insieme connesso. Le componenti di $M$ sono aperte, poiché $M$ è localmente connessa. Quindi l'applicazione che manda $f$ nei suoi valori sulle $m$ componenti è un isomorfismo su $\mathbb{R}^m$.
:::

L'@exr:drc-lean dimostra il passo principale in Lean, per un insieme aperto e connesso di $\mathbb{R}$.

## Prodotti di classi

Il prodotto esterno tra forme passa alle classi. Sia $\omega$ una $k$-forma chiusa e $\eta$ una $l$-forma chiusa. Allora $d(\omega \wedge \eta) = d\omega \wedge \eta + (-1)^k \omega \wedge d\eta = 0$. Se $\eta = d\sigma$ è esatta, allora $\omega \wedge \eta = (-1)^k d(\omega \wedge \sigma)$ è esatta, e lo stesso vale scambiando i ruoli di $\omega$ ed $\eta$. Quindi
$$ [\omega] \wedge [\eta] = [\omega \wedge \eta] $$ {#eq:drc-wedge}
è ben definito. La somma diretta $H^*(M) = \bigoplus_{k=0}^n H^k(M)$ è un anello con questo prodotto, e $[\eta] \wedge [\omega] = (-1)^{kl} [\omega] \wedge [\eta]$. Sul toro $T^2$ con gli angoli $\theta$ e $\varphi$ si ha $[d\theta] \wedge [d\varphi] = [d\theta \wedge d\varphi]$, e la @sec:drc-spheres-tori mostra che questa classe non è $0$.

## Applicazioni indotte

Sia $F \colon M \to N$ un'applicazione liscia. Il pullback commuta con $d$ (@thm:dfm-pullback-d). Quindi $F^*$ manda forme chiuse in forme chiuse e forme esatte in forme esatte: $F^*(d\eta) = d(F^*\eta)$.

::: definition def:drc-induced-map (Applicazione indotta) {lean="none: the definition uses de Rham cohomology, which Mathlib does not have"}
L'**applicazione indotta** di un'applicazione liscia $F \colon M \to N$ in grado $k$ è l'applicazione lineare
$$ F^* \colon H^k(N) \to H^k(M), \qquad F^*[\omega] = [F^*\omega] . $$ {#eq:drc-induced-map}
:::

Poiché $(G \circ F)^* = F^* \circ G^*$ sulle forme, lo stesso vale sulle classi, e $\mathrm{id}^* = \mathrm{id}$. Se $F$ è un diffeomorfismo, $F^*$ ha come inversa $(F^{-1})^*$. Quindi varietà diffeomorfe hanno gruppi di de Rham isomorfi in ogni grado. L'applicazione indotta rispetta anche il prodotto dell'@eq:drc-wedge, poiché $F^*(\omega \wedge \eta) = F^*\omega \wedge F^*\eta$.

## La circonferenza

Il Capitolo 8 ha trovato tutte le forme chiuse della circonferenza. Ogni $1$-forma $\eta$ su $S^1$ è $c \, d\theta + df$, con $c = \frac{1}{2\pi} \int_{S^1} \eta$ (@prop:dfm-angle-form). Nel linguaggio di questa sezione questo è il primo gruppo di de Rham di grado positivo che calcoliamo.

::: proposition prop:drc-circle (La circonferenza) {lean="none: the statement uses de Rham cohomology, which Mathlib does not have"}
L'integrale dà un isomorfismo
$$ H^1(S^1) \to \mathbb{R}, \qquad [\eta] \mapsto \int_{S^1} \eta , $$ {#eq:drc-circle}
e $H^1(S^1)$ è generato da $[d\theta]$. Inoltre $H^0(S^1) \cong \mathbb{R}$ e $H^k(S^1) = 0$ per $k \ge 2$.
:::

::: proof
Ogni $1$-forma su $S^1$ è chiusa. L'integrale di una forma esatta $df$ su $S^1$ vale $0$ (@prop:stk-exact-zero), quindi l'applicazione dell'@eq:drc-circle è ben definita. È lineare ed è suriettiva poiché $\int_{S^1} d\theta = 2\pi$. Se $\int_{S^1} \eta = 0$, allora $c = 0$ nell'@eq:dfm-circle-forms e $\eta = df$ è esatta. Quindi l'applicazione è iniettiva. Gli altri gradi seguono dalla @prop:drc-h0 e da $\dim S^1 = 1$.
:::

La dimostrazione ha due parti, e la teoria generale le ripete. Il teorema di Stokes mostra che una forma chiusa con integrale non nullo non è esatta. Una costruzione mostra che una forma chiusa con integrale $0$ è esatta. Qui la costruzione era una primitiva lungo la circonferenza; in generale sono l'operatore di omotopia della @sec:drc-homotopy e la successione di Mayer-Vietoris della @sec:drc-mayer-vietoris.

::: check chk:drc-definition
1. Trova $H^0$ e $H^1$ dell'unione disgiunta di $\mathbb{R}$ e $S^1$.
2. Sia $\omega = d\theta$ e $\eta = d\theta + d(\cos\theta)$ su $S^1$. $\omega$ ed $\eta$ sono coomologhe? Quanto vale $[\omega] \wedge [\eta]$?
3. Sia $F \colon S^1 \to S^1$ l'applicazione $F(\theta) = 3\theta$ scritta con l'angolo. Trova $F^*[d\theta]$ come multiplo di $[d\theta]$.
:::
