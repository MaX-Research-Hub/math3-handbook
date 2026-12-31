---
title: Spazi localmente anellati
source: content/G13-schemes/01-locally-ringed-spaces/06-lrs-local.md
source_hash: "04987eb3"
translator: agent
reviewed_by: ""
---

## I valori richiedono un ideale massimale

La spiga di uno spazio anellato generale può avere diversi ideali massimali o nessuno. Chiediamo che ce ne sia esattamente uno, come in uno spazio con funzioni.

Ricorda da A6 che un anello commutativo $A$ è un [[local-ring|anello locale]] quando $A \ne 0$ e la somma di due non unità è una non unità (@def:flen-local-ring). Allora le non unità formano un ideale $\mathfrak{m}_A$, ed è l'unico ideale massimale (@prop:flen-local-ideal). Viceversa, un anello con esattamente un ideale massimale $\mathfrak{m}$ è locale, poiché ogni non unità sta in un ideale massimale (@cor:rquo-nonunit-maximal) e quindi in $\mathfrak{m}$.

::: definition def:lrs-local-hom (Omomorfismo locale)
Siano $A$ e $B$ anelli locali con ideali massimali $\mathfrak{m}_A$ e $\mathfrak{m}_B$. Un omomorfismo di anelli $\varphi : A \to B$ è un **omomorfismo locale di anelli locali** se $\varphi(\mathfrak{m}_A) \subseteq \mathfrak{m}_B$.
:::

::: lean def:lrs-local-hom
:::

::: lemma lem:lrs-local-hom (Tre forme della condizione)
Per un omomorfismo $\varphi : A \to B$ di anelli locali sono equivalenti.

1. $\varphi$ è locale.
2. $\varphi^{-1}(\mathfrak{m}_B) = \mathfrak{m}_A$.
3. Se $\varphi(a)$ è un'unità di $B$, allora $a$ è un'unità di $A$.

In questo caso $\varphi$ induce un omomorfismo di campi $A/\mathfrak{m}_A \to B/\mathfrak{m}_B$.
:::

::: proof
Le unità vanno in unità per ogni omomorfismo di anelli, quindi $\varphi^{-1}(\mathfrak{m}_B)$ non contiene unità, e $\varphi^{-1}(\mathfrak{m}_B) \subseteq \mathfrak{m}_A$. La condizione 1 è l'altra inclusione, quindi le condizioni 1 e 2 sono equivalenti. Questa inclusione dice che una non unità $a$ ha $\varphi(a)$ non unità, che è la condizione 3. L'ultima affermazione segue da $\varphi(\mathfrak{m}_A) \subseteq \mathfrak{m}_B$.
:::

::: lean lem:lrs-local-hom
:::

L'inclusione $\mathbb{Z}_{(p)} \to \mathbb{Q}$ non è locale, poiché $p$ diventa un'unità. La riduzione $\mathbb{Z}_{(p)} \to \mathbb{F}_p$ è locale.

::: definition def:lrs-locally-ringed (Spazio localmente anellato)
Uno **spazio localmente anellato** è uno spazio anellato $(X, \mathcal{O}_X)$ tale che la spiga $\mathcal{O}_{X,x}$ è un anello locale per ogni $x \in X$. Scrivi $\mathfrak{m}_x$ per il suo ideale massimale e $\kappa(x) = \mathcal{O}_{X,x}/\mathfrak{m}_x$ per il suo campo residuo. Per una funzione $h \in \mathcal{O}_X(U)$ e $x \in U$, il *valore* $h(x) \in \kappa(x)$ è la classe del germe $h_x$.

Un *morfismo di spazi localmente anellati* è un morfismo $(f, f^\flat) : X \to Y$ di spazi anellati tale che $f^\flat_x : \mathcal{O}_{Y,f(x)} \to \mathcal{O}_{X,x}$ è un omomorfismo locale per ogni $x \in X$.
:::

::: lean def:lrs-locally-ringed
:::

Nessuna spiga di uno spazio localmente anellato è l'anello nullo. Quindi $1 \ne 0$ in $\mathcal{O}_X(U)$ per ogni aperto non vuoto $U$. L'anello $\mathcal{O}_X(\varnothing)$ è nullo, ma l'insieme vuoto non ha spighe. Quindi anche lo spazio vuoto è uno spazio localmente anellato.

Una composizione di omomorfismi locali è locale (@exr:lrs-local-compose), quindi gli spazi localmente anellati formano una categoria. Un isomorfismo di spazi anellati fra due di essi è un morfismo in questa categoria, poiché un isomorfismo di anelli locali è locale.

## Il significato della condizione

::: proposition prop:lrs-vanish (Il pullback conserva gli zeri) {lean="none: the proof is long and is left to a later pass"}
Sia $f : X \to Y$ un morfismo di spazi anellati, e siano $X$ e $Y$ spazi localmente anellati. Sono equivalenti.

1. $f$ è un morfismo di spazi localmente anellati.
2. Per ogni aperto $V \subseteq Y$, ogni $h \in \mathcal{O}_Y(V)$ e ogni $x \in f^{-1}(V)$ con $h(f(x)) = 0$, la funzione $f^\flat(h)$ ha valore $0$ in $x$.

In questo caso esiste un omomorfismo di campi $\kappa(f(x)) \to \kappa(x)$ che manda $h(f(x))$ in $f^\flat(h)(x)$ per ogni $h$. Quindi $h(f(x)) = 0$ esattamente quando $f^\flat(h)(x) = 0$.
:::

::: proof
Il valore di $h$ in $f(x)$ è $0$ esattamente quando il germe $h_{f(x)}$ sta in $\mathfrak{m}_{f(x)}$. Il germe di $f^\flat(h)$ in $x$ è $f^\flat_x(h_{f(x)})$ per l'@eq:lrs-stalk-ring. Ogni elemento di $\mathcal{O}_{Y,f(x)}$ è un germe $h_{f(x)}$. Quindi la condizione 2 dice che $f^\flat_x$ manda $\mathfrak{m}_{f(x)}$ in $\mathfrak{m}_x$ per ogni $x$, e questa è la condizione 1. L'omomorfismo di campi è quello del @lem:lrs-local-hom, ed è iniettivo.
:::

## Tre esempi

::: example ex:lrs-continuous (Funzioni continue)
Sia $h$ una funzione reale continua vicino a un punto $x$ di uno spazio topologico $X$. Se $h(x) \ne 0$, allora $h$ non ha zeri su un intorno aperto di $x$, e $1/h$ è continua lì. Quindi $h_x$ è un'unità. Se $h(x) = 0$, allora $h_x$ non è un'unità. Quindi le non unità sono il nucleo dell'omomorfismo di anelli $\mathcal{C}_{X,x} \to \mathbb{R}$, $h_x \mapsto h(x)$. Perciò $\mathcal{C}_{X,x}$ è un anello locale, $\mathfrak{m}_x$ è questo nucleo, e $\kappa(x) = \mathbb{R}$.

Quindi $(X, \mathcal{C}_X)$ è uno spazio localmente anellato, e il valore astratto $h(x) \in \kappa(x)$ è quello abituale. Per una funzione continua $f : X \to Y$ il morfismo con $f^\flat(h) = h \circ f$ soddisfa la condizione 2 della @prop:lrs-vanish. Allo stesso modo uno spazio con funzioni di G7 è uno spazio localmente anellato con $\kappa(x) = k$, per le osservazioni prima della @prop:lrs-functions.
:::

::: example ex:lrs-not-local (Un morfismo che non è locale)
Sia $R$ un anello di valutazione discreta con campo delle frazioni $K$, e sia $X = \{s, \eta\}$ lo spazio dell'@ex:lrs-two-point con l'inclusione $R \to K$. Le spighe $R$ e $K$ sono anelli locali, quindi $X$ è uno spazio localmente anellato, con $\kappa(s) = R/\mathfrak{m}_R$ e $\kappa(\eta) = K$. Sia $T = (\{\ast\}, K)$. Per l'@ex:lrs-map-from-point un morfismo di spazi anellati $T \to X$ è un punto di $X$ con un omomorfismo dalla sua spiga a $K$. Confrontiamo due di essi (@fig:lrs-local).

1. *Verso il punto aperto.* Manda $\ast$ in $\eta$, con l'identità $K \to K$. Questo omomorfismo è locale. Una funzione su $X$ è un elemento $a \in R$, e ha pullback $a \in K$.
2. *Verso il punto chiuso.* Manda $\ast$ in $s$, con l'inclusione $R \to K$. Questo è un morfismo di spazi anellati. Ma un generatore $\pi$ di $\mathfrak{m}_R$ è un'unità in $K$, quindi l'inclusione non è locale. La funzione $\pi$ ha valore $0$ in $s$, e il suo pullback ha valore $\pi \ne 0$.

Sulle funzioni globali entrambi i morfismi danno lo stesso omomorfismo $R \to K$. La condizione sulle spighe esclude il secondo, e il Capitolo 2 ne ha bisogno.
:::

::: figure fig:lrs-local {fig=g13-lrs-local width=0.95}
Due morfismi di spazi anellati da un punto con il campo $K$. A sinistra: il punto va in $\eta$, con l'identità di $K$. A destra: il punto va in $s$, e l'inclusione di $R$ in $K$ manda la non unità $\pi$ in un'unità. Solo quello a sinistra è un morfismo di spazi localmente anellati. Un cerchio cavo è un punto aperto.
:::

::: example ex:lrs-tangent (Un'applicazione dal punto doppio è una direzione tangente)
Sia $P = (\{\ast\}, k[\varepsilon])$. Un elemento $a + b\varepsilon$ con $a \ne 0$ ha inverso $a^{-1} - a^{-2}b\varepsilon$, e gli elementi $b\varepsilon$ hanno quadrato $0$. Quindi $k[\varepsilon]$ è un anello locale con ideale massimale $(\varepsilon)$ e campo residuo $k$, e $P$ è uno spazio localmente anellato.

Sia $k$ algebricamente chiuso, e sia $Y$ la retta affine $\mathbb{A}^1$ di G7 con le sue funzioni regolari. La sua spiga in $a$ è l'anello delle frazioni $g/h$ di polinomi in $t$ con $h(a) \ne 0$. Cerchiamo i morfismi $k$-lineari $P \to Y$ di spazi localmente anellati. Sia $\ast \mapsto a$. La funzione $t - a$ si annulla in $a$, quindi per la @prop:lrs-vanish il suo pullback ha valore $0$. Perciò $t \mapsto a + b\varepsilon$ per qualche $b \in k$, e come nell'@eq:lrs-derivative un polinomio $g$ va in
$$ g(a + b\varepsilon) = g(a) + b \, g'(a) \, \varepsilon . $$
Per ogni $b$ questo si estende alla spiga in modo unico, poiché ogni $h$ con $h(a) \ne 0$ va in un'unità. Quindi i morfismi $k$-lineari $P \to \mathbb{A}^1$ sono le coppie $(a, b)$ di un punto e di un vettore tangente in esso.
:::

::: check chk:lrs-local
1. Quali di questi spazi anellati con un punto sono anellati locali: gli anelli $\mathbb{Z}$, $\mathbb{Z}/8$, $\mathbb{Z}/6$, $k[\varepsilon]$, l'anello nullo?
2. L'inclusione $k \to k[\varepsilon]$ è locale? L'omomorfismo $k[\varepsilon] \to k$ è locale?
3. Nell'@ex:lrs-not-local sia $\ast \mapsto s$, e sostituisci l'inclusione con l'omomorfismo $R \to R/\mathfrak{m}_R$, con il campo $R/\mathfrak{m}_R$ nel punto. È un morfismo di spazi localmente anellati?
:::
