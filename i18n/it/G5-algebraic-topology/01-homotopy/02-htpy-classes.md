---
title: Classi di omotopia
source: content/G5-algebraic-topology/01-homotopy/02-htpy-classes.md
source_hash: "891c6170"
translator: agent
reviewed_by: ""
---

L'omotopia suddivide le applicazioni da $X$ a $Y$ in classi. Questa sezione mostra che le classi sono ben definite, che la composizione le rispetta e che un'applicazione in un insieme convesso ha una sola classe.

## Una relazione di equivalenza

::: theorem thm:htpy-equivalence-relation (L'omotopia è una relazione di equivalenza)
Siano $X$ e $Y$ degli spazi. Sull'insieme delle applicazioni da $X$ a $Y$, la relazione $f \simeq g$ è una relazione di equivalenza.
:::

::: proof
Riflessiva: $H(x, t) = f(x)$ è un'omotopia da $f$ a $f$. Simmetrica: se $H$ è un'omotopia da $f$ a $g$, allora $\bar{H}(x, t) = H(x, 1 - t)$ è un'omotopia da $g$ a $f$. Transitiva: sia $F$ un'omotopia da $f$ a $g$ e $G$ un'omotopia da $g$ a $h$. Poni
$$ H(x, t) = \begin{cases} F(x, 2t) & 0 \le t \le \tfrac12 , \\ G(x, 2t - 1) & \tfrac12 \le t \le 1 . \end{cases} $$
Gli insiemi $X \times [0, \tfrac12]$ e $X \times [\tfrac12, 1]$ sono chiusi e coprono $X \times I$, e per $t = \tfrac12$ tutte e due le formule danno $g(x)$. Quindi $H$ è continua per il lemma di incollaggio (@thm:tmap-pasting), e va da $f$ a $h$.
:::

La dimostrazione riproduce il film di $F$ a doppia velocità e poi quello di $G$. Non richiede alcuna condizione su $X$, a differenza della dimostrazione con cammini in $C(X, Y)$ di G1.

::: proposition prop:htpy-composition (La composizione rispetta l'omotopia)
Siano $f_0 \simeq f_1 \colon X \to Y$ e $g_0 \simeq g_1 \colon Y \to Z$. Allora $g_0 f_0 \simeq g_1 f_1$.
:::

::: proof
Sia $F$ un'omotopia da $f_0$ a $f_1$ e $G$ un'omotopia da $g_0$ a $g_1$. Allora $K(x, t) = G(F(x, t), t)$ è la composizione dell'applicazione $(x, t) \mapsto (F(x, t), t)$ da $X \times I$ a $Y \times I$ con $G$, quindi è continua. Va da $g_0 f_0$ a $g_1 f_1$.
:::

Spesso un'omotopia deve lasciare fissi alcuni punti, come gli estremi di un cammino nel Capitolo 2.

::: definition def:htpy-rel (Omotopia relativa a un sottospazio)
Sia $A \subseteq X$ e siano $f, g \colon X \to Y$ che coincidono su $A$. Un'**omotopia relativa al sottospazio** $A$ da $f$ a $g$ è un'omotopia $H$ tale che $H(a, t) = f(a)$ per ogni $a \in A$ e $t \in I$. In tal caso scriviamo $f \simeq g \ \mathrm{rel}\ A$.
:::

Le tre omotopie della dimostrazione del @thm:htpy-equivalence-relation lasciano fisso $A$ se lo fanno anche $F$ e $G$. Quindi l'omotopia relativa ad $A$ è pure una relazione di equivalenza.

## L'insieme delle classi

La classe di $f$ rispetto a $\simeq$ è la sua **classe di omotopia** $[f]$, e $[X, Y]$ è l'insieme delle classi di omotopia delle applicazioni da $X$ a $Y$. Per la @prop:htpy-composition la regola $[g] \circ [f] = [g \circ f]$ è ben definita, da $[Y, Z] \times [X, Y]$ a $[X, Z]$. Due casi sono facili da calcolare.

- Un'applicazione da un punto $\{ * \}$ a $Y$ è un punto di $Y$, e un'omotopia tra due applicazioni di questo tipo è un cammino (@def:mcon-path, @def:tcon-path-connected). Quindi $[\{ * \}, Y]$ è l'insieme delle componenti per archi di $Y$ (@def:tcon-path-component).
- Due applicazioni qualsiasi in $\mathbb{R}^n$ sono omotope, con il segmento rettilineo. Quindi $[X, \mathbb{R}^n]$ ha esattamente un elemento.

Il secondo caso vale per ogni insieme convesso, e l'omotopia lascia fissi i punti dove le due applicazioni coincidono.

::: proposition prop:htpy-convex (Applicazioni in un insieme convesso)
Sia $C \subseteq \mathbb{R}^n$ convesso e siano $f, g \colon X \to C$ due applicazioni. Sia $A$ l'insieme dei punti $x$ tali che $f(x) = g(x)$. Allora $f \simeq g \ \mathrm{rel}\ A$, con l'omotopia rettilinea
$$ H(x, t) = (1 - t) f(x) + t g(x) . $$
:::

::: proof
$H$ è continua come applicazione in $\mathbb{R}^n$, poiché la somma e la moltiplicazione per scalari sono continue. Per ogni $x$ e $t$, $H(x, t)$ sta sul segmento da $f(x)$ a $g(x)$, che è contenuto in $C$ perché $C$ è convesso. Quindi $H$ è un'applicazione in $C$. Vale $H_0 = f$ e $H_1 = g$, e per $x \in A$ ottieni $H(x, t) = (1 - t) f(x) + t f(x) = f(x)$ per ogni $t$.
:::

Per esempio, le due applicazioni dell'@exr:fsp-homotopy-plane sono omotope con il segmento rettilineo. La @fig:htpy-straight-line mostra due applicazioni della circonferenza nel disco $D^2$, che è convesso, e l'omotopia rettilinea tra loro.

::: figure fig:htpy-straight-line {fig=g5-htpy-straight-line width=0.8}
Due applicazioni della circonferenza nel disco $D^2$: $f(s) = (-0.45 + 0.3 \cos s, 0.3 \sin s)$, una circonferenza piccola, e $g(s) = (0.4 + 0.35 \cos s, 0.35 \sin 2s)$, una curva che incontra se stessa. I segmenti grigi collegano $f(s)$ a $g(s)$ per dodici valori di $s$, e le curve tratteggiate sono $H_{1/3}$ e $H_{2/3}$. Ogni punto $f(s)$ si muove lungo il proprio segmento verso $g(s)$.
:::

La dimostrazione richiede meno della convessità. Un insieme $C$ si dice **stellato** rispetto a un punto $c$ quando il segmento da $c$ a ogni punto di $C$ è contenuto in $C$. Allora ogni applicazione $f \colon X \to C$ è omotopa all'applicazione costante $c$, con $H(x, t) = (1 - t) f(x) + t c$. La lettera X, disegnata come due segmenti incrociati, è stellata rispetto al proprio centro.

## Applicazioni nullomotope

::: definition def:htpy-nullhomotopic (Applicazione nullomotopa)
Un'applicazione $f \colon X \to Y$ è un'**applicazione nullomotopa** quando è omotopa a un'applicazione costante.
:::

Ogni applicazione in un insieme convesso o stellato è nullomotopa. Anche ogni applicazione $f \colon X \to S^n$ che non è suriettiva è nullomotopa. Se $f$ non raggiunge il punto $p$, allora $f$ assume valori in $S^n \setminus \{ p \}$. Questo insieme è omeomorfo a $\mathbb{R}^n$ con la proiezione stereografica nella dimostrazione della @prop:tcpt-sphere, dopo una rotazione, e in $\mathbb{R}^n$ c'è l'omotopia rettilinea. Per le applicazioni che partono da una sfera esiste un criterio con le estensioni.

::: proposition prop:htpy-nullhomotopic-extends (Applicazioni nullomotope delle sfere) {lean="none: the proof needs the disc as the cone on the sphere, which Mathlib does not have"}
Un'applicazione $f \colon S^n \to Y$ è nullomotopa esattamente quando si estende a un'applicazione $F \colon D^{n+1} \to Y$.
:::

::: proof
Se $F$ estende $f$, allora $H(x, t) = F((1 - t) x)$ è un'omotopia da $f$ all'applicazione costante $F(0)$.

Viceversa, sia $H$ un'omotopia da $f$ all'applicazione costante $y_0$. Sia $p \colon S^n \times I \to D^{n+1}$ l'applicazione $p(x, t) = (1 - t) x$. È continua e suriettiva. Il suo dominio è compatto e $D^{n+1}$ è di Hausdorff, quindi $p$ è un'applicazione chiusa (@thm:tcpt-homeomorphism), e quindi è un'applicazione quoziente (@prop:spq-closed-surjection). Gli insiemi $p^{-1}(z)$ sono punti singoli per $z \neq 0$, e $p^{-1}(0) = S^n \times \{ 1 \}$, su cui $H$ vale $y_0$. Quindi per il @thm:spq-quotient-universal esiste un'applicazione $F \colon D^{n+1} \to Y$ tale che $F((1 - t) x) = H(x, t)$. Per $t = 0$ questo dà $F(x) = f(x)$ su $S^n$.
:::

Quindi la questione se l'identità di $S^1$ sia nullomotopa equivale alla questione se esista una retrazione del disco sulla sua circonferenza di bordo, nel senso della @sec:htpy-retraction. Il Capitolo 2 mostra che non esiste.

::: check chk:htpy-classes
1. Siano $f, g \colon S^1 \to S^1$ date da $f(z) = z$ e $g(z) = -z$, in notazione complessa. Perché l'omotopia rettilinea in $\mathbb{R}^2$ non fornisce un'omotopia di applicazioni in $S^1$?
2. Quanti elementi ha $[\{ * \}, S^0]$? E $[\{ * \}, S^1 \vee S^1]$?
3. Quale applicazione costante è $F(0)$ nella dimostrazione della @prop:htpy-nullhomotopic-extends quando $F(x) = |x|^2$ su $D^2$?
:::
