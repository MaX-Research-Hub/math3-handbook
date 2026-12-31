---
title: Morfismi
source: content/G7-algebraic-varieties/03-morphisms-rational-maps/03-mrat-morphisms.md
source_hash: "d7e9f64a"
translator: agent
reviewed_by: ""
---

Un'applicazione polinomiale tra varietà affini riporta indietro funzioni polinomiali a funzioni polinomiali. Per le varietà quasi-proiettive prendiamo questa proprietà come definizione. Le funzioni sugli insiemi aperti sostituiscono l'anello delle coordinate, perché una varietà proiettiva può avere troppo poche funzioni definite dappertutto.

::: definition def:mrat-morphism (Morfismo di varietà)
Siano $X$ e $Y$ varietà quasi-proiettive. Un **morfismo di varietà** $\varphi : X \to Y$ è un'applicazione continua con la seguente proprietà: per ogni insieme aperto $V \subseteq Y$ e ogni $f \in \mathcal{O}_Y(V)$, la funzione $\varphi^*f = f \circ \varphi$ su $\varphi^{-1}(V)$ è regolare. Un morfismo con un'inversa che è un morfismo è un *isomorfismo*.
:::

::: lean def:mrat-morphism
:::

L'identità e le composizioni di morfismi sono morfismi. L'inclusione di una sottovarietà è un morfismo. Un'applicazione verso una sottovarietà $Y \subseteq \mathbb{P}^m$ è un morfismo verso $Y$ esattamente quando è un morfismo verso $\mathbb{P}^m$. Il motivo è che una funzione regolare su un sottoinsieme aperto di $Y$ è, vicino a ogni punto, la restrizione di un quoziente di forme. Essere un morfismo è una proprietà locale: se $X$ ha un ricoprimento aperto tale che la restrizione di $\varphi$ a ogni insieme del ricoprimento è un morfismo, allora $\varphi$ è un morfismo.

## Applicazioni verso varietà affini

Se il codominio è un sottoinsieme chiuso di $\mathbb{A}^m$, basta verificare le coordinate.

::: proposition prop:mrat-to-affine (Applicazioni verso una varietà affine) {lean="none: the Lean files define morphisms of quasi-projective varieties, but Mathlib has no regular functions on them that would give the bijection with homomorphisms of rings"}
Sia $X$ una varietà quasi-proiettiva, sia $Y \subseteq \mathbb{A}^m$ chiuso e sia $\varphi : X \to Y$ un'applicazione con coordinate $\varphi_1, \dots, \varphi_m : X \to k$.

1. $\varphi$ è un morfismo se e solo se tutte le $\varphi_i$ sono funzioni regolari su $X$.
2. $\varphi \mapsto \varphi^*$ è una biiezione dai morfismi $X \to Y$ agli omomorfismi di $k$-algebre $k[Y] \to \mathcal{O}_X(X)$.
:::

La dimostrazione è nell'@exr:mrat-to-affine. Per $X$ affine si ha $\mathcal{O}_X(X) = k[X]$. Quindi per la parte 1 i morfismi tra varietà affini sono le applicazioni polinomiali della @def:avar-polynomial-map, e la parte 2 è il @thm:avar-pullback.

La proprietà «chiuso in qualche $\mathbb{A}^n$» dipende dall'embedding. D'ora in poi chiamiamo una varietà quasi-proiettiva *affine* se è isomorfa a un sottoinsieme chiuso di qualche $\mathbb{A}^n$. Per queste $X$ scriviamo $k[X] = \mathcal{O}_X(X)$.

::: proposition prop:mrat-affine-basis (Insiemi aperti affini) {lean="none: Mathlib has no affine open subsets of quasi-projective varieties, so the basis of the topology has no statement there"}
1. Sia $X$ affine e $f \in k[X]$. Allora l'insieme aperto $D(f)$ è affine.
2. In ogni varietà quasi-proiettiva gli insiemi aperti affini formano una base della topologia.
:::

::: proof
1. Sia $X \subseteq \mathbb{A}^n$ chiuso. Per la @prop:avar-principal, $p \mapsto (p, 1/f(p))$ è una biiezione da $D(f)$ al chiuso $X_f \subseteq \mathbb{A}^{n + 1}$ dell'@eq:avar-xf. Le sue coordinate sono regolari su $D(f)$, quindi è un morfismo per la @prop:mrat-to-affine. L'inversa dimentica l'ultima coordinata, quindi è un morfismo.
2. Sia $X$ aperto nella varietà proiettiva $Z$. Gli insiemi $X \cap U_i$ ricoprono $X$, e $X \cap U_i$ è aperto nella varietà affine $Z \cap U_i$. Quindi i suoi sottoinsiemi aperti sono unioni di aperti principali di $Z \cap U_i$, e questi sono affini per la parte 1.
:::

## Applicazioni date da forme

::: proposition prop:mrat-forms (Morfismi verso lo spazio proiettivo) {lean="none: Mathlib has no morphisms of quasi-projective varieties given by forms, so the local description of a morphism to P^m has no statement there"}
Sia $X \subseteq \mathbb{P}^n$ una varietà quasi-proiettiva.

1. Siano $F_0, \dots, F_m$ forme dello stesso grado senza zeri comuni in $X$. Allora $p \mapsto [F_0(p) : \dots : F_m(p)]$ è un morfismo $X \to \mathbb{P}^m$.
2. Sia $\varphi : X \to \mathbb{P}^m$ un morfismo. Allora ogni punto di $X$ ha un intorno aperto in $X$ su cui $\varphi$ è dato da forme come nella parte 1.
:::

::: proof
1. Un fattore $\lambda$ nelle coordinate di $p$ dà il fattore $\lambda^d$ in tutte le $F_i(p)$, quindi l'applicazione è ben definita. Gli aperti $X_i = X \setminus V(F_i)$ ricoprono $X$. L'applicazione manda $X_i$ nel pezzo $U_i \cong \mathbb{A}^m$ di $\mathbb{P}^m$, con coordinate $F_j/F_i$. Queste sono regolari su $X_i$, quindi l'applicazione è un morfismo su ogni $X_i$.
2. Sia $\varphi(p) \in U_i$. Le coordinate di $\varphi$ in $U_i$ sono funzioni regolari su $\varphi^{-1}(U_i)$. Quindi vicino a $p$ sono quozienti $G_j/H_j$ di forme con $\deg G_j = \deg H_j$, per $j \ne i$. Sia $H$ il prodotto di tutte le $H_j$. Allora vicino a $p$ le forme $F_i = H$ e $F_j = HG_j/H_j$ hanno lo stesso grado e danno $\varphi$.
:::

::: example ex:mrat-circle (La circonferenza è una retta proiettiva)
Sia $\operatorname{char} k \ne 2$ e sia $C \subseteq \mathbb{P}^2$ la conica $x^2 + y^2 = z^2$. Le forme $s^2 - t^2$, $2st$, $s^2 + t^2$ non hanno zeri comuni, quindi definiscono un morfismo $\psi : \mathbb{P}^1 \to C$. Nella direzione opposta
$$ \varphi : C \to \mathbb{P}^1 , \qquad \varphi([x : y : z]) = [x + z : y] = [y : z - x] . $$
Le due espressioni coincidono su $C$ dove tutte e due hanno senso, perché $(x + z)(z - x) = y^2$. Se $x + z = y = z - x = 0$, allora $x = y = z = 0$. Quindi una di esse è sempre definita, e $\varphi$ è un morfismo. Le composizioni sono l'identità. Prima di tutto $\varphi(\psi([s : t])) = [2s^2 : 2st] = [s : t]$ se $s \ne 0$. Nell'altra direzione $y^2 = (x + z)(z - x)$ dà $\psi([x + z : y]) = [2x(x + z) : 2y(x + z) : 2z(x + z)] = [x : y : z]$ se $x + z \ne 0$. I punti rimanenti $[0 : 1]$ e $[-1 : 0 : 1]$ si scambiano. Quindi $C$ è isomorfa a $\mathbb{P}^1$.
:::

La @prop:pvar-conic-line dà una biiezione da $\mathbb{P}^1$ alla conica $xz = y^2$. È un isomorfismo in ogni caratteristica (@exr:mrat-conic).

::: pitfall pit:mrat-bijective (Un morfismo biiettivo può non essere un isomorfismo)
L'applicazione $t \mapsto (t^2, t^3)$ da $\mathbb{A}^1$ alla cubica cuspidale è un morfismo biiettivo. È un omeomorfismo, perché in tutte e due le curve gli insiemi chiusi diversi dalla curva intera sono finiti (@prop:avar-plane-closed). Ma la sua inversa non è un morfismo (@ex:avar-cusp). Per dimostrare un isomorfismo, scrivi l'inversa e verifica che sia regolare in ogni punto.
:::

## Il piano senza l'origine

Il complementare di un punto in $\mathbb{A}^1$ è affine. Nel piano questo è falso.

::: proposition prop:mrat-punctured (Il piano forato) {lean="none: the regular functions on the punctured plane need Hartogs-type extension over the ring k[x, y], which Mathlib does not have for varieties"}
Sia $U = \mathbb{A}^2 \setminus \{ (0, 0) \}$. Ogni funzione regolare su $U$ è la restrizione di un polinomio di $k[x, y]$. La varietà $U$ non è affine.
:::

::: proof
L'insieme $U$ è l'unione di $D(x)$ e $D(y)$ (@fig:mrat-punctured). Sia $f \in \mathcal{O}_U(U)$. Per il @thm:mrat-affine-regular si ha $f = g/x^m$ su $D(x)$ e $f = h/y^n$ su $D(y)$, con polinomi $g$ e $h$. Su $D(xy)$ valgono tutte e due, quindi lì $y^ng = x^mh$. Questo insieme è denso in $\mathbb{A}^2$, quindi $y^ng = x^mh$ in $k[x, y]$. Per la fattorizzazione unica $x^m$ divide $g$. Quindi $f$ è uguale al polinomio $g/x^m$ su $D(x)$, e poi su $U$ per il @lem:mrat-continuous.

Sia $j : U \to \mathbb{A}^2$ l'inclusione. Abbiamo mostrato che $j^* : k[x, y] \to \mathcal{O}_U(U)$ è un isomorfismo. Se $U$ fosse affine, allora $j$ sarebbe un morfismo di varietà affini il cui pullback è un isomorfismo. Allora $j$ sarebbe un isomorfismo (@thm:avar-pullback). Ma $j$ non è suriettiva.
:::

::: figure fig:mrat-punctured {fig=g7-mrat-punctured width=0.95}
Il piano privato del suo asse verticale, il piano privato del suo asse orizzontale, e la loro unione $U$. I primi due insiemi sono affini. Su $D(x)$ è ammesso un denominatore $x^m$, su $D(y)$ un denominatore $y^n$, e sull'unione nessuno dei due.
:::

Quindi una funzione che è regolare intorno a un punto del piano, punto escluso, è regolare anche nel punto stesso. In analisi complessa lo stesso vale per le funzioni olomorfe di due variabili.

::: check chk:mrat-morphisms
1. $[x : y] \mapsto [x^2 : xy]$ è un morfismo su $\mathbb{P}^1$ così com'è scritto? L'applicazione che si ottiene per $x \ne 0$ è la restrizione di un morfismo su $\mathbb{P}^1$?
2. Dimostra che $[x : y : z] \mapsto [y : x]$ è un morfismo da $\mathbb{P}^2 \setminus \{ [0 : 0 : 1] \}$ a $\mathbb{P}^1$.
3. Quale morfismo $\mathbb{A}^1 \setminus \{ 0 \} \to \mathbb{A}^2$ ha come immagine l'iperbole $xy = 1$? Perché è un isomorfismo sull'immagine?
:::
