---
title: Spazi anellati
source: content/G13-schemes/01-locally-ringed-spaces/05-lrs-ringed.md
source_hash: "69ffb2ad"
translator: agent
reviewed_by: ""
---

## La definizione

::: definition def:lrs-ringed (Spazio anellato)
Uno **spazio anellato** è una coppia $(X, \mathcal{O}_X)$ formata da uno spazio topologico $X$ e un fascio di anelli $\mathcal{O}_X$ su $X$. Il fascio $\mathcal{O}_X$ è il **fascio strutturale** di $X$. Le sue sezioni su $U$ sono dette *funzioni* su $U$, e la sua spiga in $x$ si scrive $\mathcal{O}_{X,x}$.

Un *morfismo di spazi anellati* $(X, \mathcal{O}_X) \to (Y, \mathcal{O}_Y)$ è una coppia $(f, f^\flat)$ formata da un'applicazione continua $f : X \to Y$ e da un morfismo di fasci di anelli su $Y$
$$ f^\flat : \mathcal{O}_Y \to f_\ast\mathcal{O}_X . $$
:::

::: lean def:lrs-ringed
:::

Quindi per ogni aperto $V \subseteq Y$ esiste un omomorfismo di anelli $f^\flat_V : \mathcal{O}_Y(V) \to \mathcal{O}_X(f^{-1}(V))$, e questi commutano con le restrizioni. Pensa a $f^\flat(h)$ come al pullback di $h$ lungo $f$. Quando le funzioni sono applicazioni, spesso è $h \circ f$. In generale $f$ non determina $f^\flat$.

Per l'@eq:lrs-stalk-map il morfismo $f^\flat$ induce un omomorfismo di anelli sulle spighe per ogni $x \in X$,
$$ f^\flat_x : \mathcal{O}_{Y,f(x)} \to \mathcal{O}_{X,x} , \qquad h_{f(x)} \mapsto f^\flat(h)_x . $$ {#eq:lrs-stalk-ring}

La composizione di $f : X \to Y$ e $g : Y \to Z$ ha come applicazione $g \circ f$ e come omomorfismi $\mathcal{O}_Z(V) \to \mathcal{O}_Y(g^{-1}(V)) \to \mathcal{O}_X(f^{-1}(g^{-1}(V)))$. Sulle spighe questo dà $(g \circ f)^\flat_x = f^\flat_x \circ g^\flat_{f(x)}$. Gli spazi anellati quindi formano una categoria. Un morfismo è un isomorfismo esattamente quando $f$ è un omeomorfismo e $f^\flat$ è un isomorfismo di fasci. Di solito scriviamo $X$ per $(X, \mathcal{O}_X)$ e $f$ per $(f, f^\flat)$.

## Esempi

::: example ex:lrs-ringed (Cinque spazi anellati)
1. *Funzioni continue.* Sia $\mathcal{C}_X(U)$ l'anello delle funzioni continue $U \to \mathbb{R}$ su uno spazio topologico $X$. Allora $(X, \mathcal{C}_X)$ è uno spazio anellato. Un'applicazione continua $f : X \to Y$ induce un morfismo con $f^\flat(h) = h \circ f$.
2. *Funzioni regolari.* Ogni spazio con funzioni di G7 (@def:vspc-space), e quindi ogni prevarietà, è uno spazio anellato con il suo fascio di funzioni regolari.
3. *Un insieme finito.* Sia $X$ un insieme di $n$ punti, ciascuno aperto, e sia $\mathcal{O}_X(U)$ l'anello di tutte le funzioni $U \to k$. Sono localmente costanti, quindi $\mathcal{O}_X = \underline{k}$, e $\Gamma(X, \mathcal{O}_X) = k^n$. Per $n = 2$ e $1 + 1 \ne 0$ questo è l'intersezione della parabola con $y = 1$.
4. *Un punto.* Un fascio di anelli su un punto è un anello $A$. Si ottiene uno spazio anellato $(\{\ast\}, A)$ per ogni anello $A$. Per $A = k[\varepsilon]$ si ottiene il punto doppio.
5. *Due punti.* Lo spazio dell'@ex:lrs-two-point con un omomorfismo di anelli $R \to K$.
:::

L'anello $k \times k$ corrisponde a due punti nel terzo esempio, ma dà anche uno spazio anellato con un solo punto. La sezione seguente esclude il secondo.

::: example ex:lrs-map-from-point (Morfismi da un punto)
Sia $P = (\{\ast\}, A)$ e sia $Y$ uno spazio anellato. Un morfismo $P \to Y$ consiste in un punto $y \in Y$, l'immagine, e in omomorfismi di anelli compatibili $\mathcal{O}_Y(V) \to A$ per tutti gli aperti $V$ che contengono $y$. (Per $V$ che non contiene $y$ il codominio è l'anello nullo.) Questi equivalgono a un solo omomorfismo dal colimite. Quindi un morfismo $P \to Y$ è un punto $y$ con un omomorfismo di anelli $\mathcal{O}_{Y,y} \to A$. Per un punto $Y = (\{\ast\}, B)$ i morfismi $P \to Y$ sono gli omomorfismi di anelli $B \to A$, in direzione opposta.
:::

## Spazi con funzioni

In uno spazio con funzioni $X$ su $k$, un germe $h_x$ ha il valore $h(x) \in k$, e ciò induce un omomorfismo di anelli $\mathcal{O}_{X,x} \to k$. È suriettivo, grazie alle costanti. Se $h(x) \ne 0$, allora per la terza condizione della @def:vspc-space $1/h$ è una funzione regolare sull'aperto $D(h)$ intorno a $x$, quindi $h_x$ è un'unità. Se $h(x) = 0$, allora $h_x$ non è un'unità, poiché $h_x g_x = 1$ darebbe $0 \cdot g(x) = 1$. Quindi i germi con valore $0$ sono esattamente le non unità.

In G7 un morfismo è un'applicazione con una proprietà: le composizioni $h \circ \varphi$ sono regolari. Per gli spazi anellati l'omomorfismo $f^\flat$ è un dato aggiuntivo. Le due nozioni coincidono quando $f^\flat$ è lineare su $k$.

::: proposition prop:lrs-functions (Gli spazi con funzioni sono spazi anellati) {lean="none: the proof is long and is left to a later pass"}
Sia $k$ un campo algebricamente chiuso e siano $X$ e $Y$ spazi con funzioni su $k$ nel senso di G7.

1. $X$ con le sue funzioni regolari è uno spazio anellato. Una sezione di $\mathcal{O}_X$ su $U$ è una funzione $U \to k$, ed è determinata dai suoi valori.
2. L'applicazione $\varphi \mapsto (\varphi, \varphi^*)$, con $\varphi^*(h) = h \circ \varphi$, è una biiezione dai morfismi $X \to Y$ di spazi con funzioni ai morfismi $(f, f^\flat) : X \to Y$ di spazi anellati per cui tutti gli omomorfismi $f^\flat_V$ sono $k$-lineari.
:::

La dimostrazione è nell'@exr:lrs-functions.

::: remark rem:lrs-linear (Perché serve la linearità)
La coniugazione complessa è un automorfismo del campo $\mathbb{C}$. Con l'applicazione identità è un morfismo di spazi anellati dal punto $(\{\ast\}, \mathbb{C})$ a se stesso. Non è della forma $(\varphi, \varphi^*)$ e non è $\mathbb{C}$-lineare. Nel Capitolo 4 il campo $k$ è una base, e la linearità diventa la condizione che un morfismo rispetti la base.
:::

::: check chk:lrs-ringed
1. Quali sono i morfismi da $(\{\ast\}, \mathbb{Z})$ a $(\{\ast\}, \mathbb{Q})$, e quali sono i morfismi nella direzione opposta?
2. Sia $X$ un insieme finito con la topologia discreta e $\mathcal{O}_X = \underline{k}$. Quanto vale $\mathcal{O}_{X,x}$?
3. Da' due morfismi diversi di spazi anellati con la stessa applicazione continua.
:::
