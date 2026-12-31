---
title: Divisori di Weil
source: content/G13-schemes/09-line-bundles-and-divisors/04-lbd-weil.md
source_hash: "c35c1e28"
translator: agent
reviewed_by: ""
---

## Ordini e divisori

In questa sezione $X$ è uno schema normale noetheriano integro con campo delle funzioni $K = K(X)$.

::: definition def:lbd-weil (Divisore primo, divisore di Weil)
Un **divisore primo su uno schema** $X$ è un sottoschema chiuso integro $Y$ di codimensione $1$. Un **divisore di Weil** su $X$ è un elemento $D = \sum_Y n_Y Y$ del gruppo abeliano libero $\operatorname{Div}(X)$ sui divisori primi: $n_Y \in \mathbb{Z}$, e solo un numero finito di $n_Y$ non è $0$. Il divisore $D$ è *effettivo*, $D \geq 0$, se tutti gli $n_Y \geq 0$.
:::

::: lean def:lbd-weil
:::

Un sottoschema chiuso integro è determinato dal suo punto generico. Quindi i divisori primi corrispondono ai punti $y$ con $\dim\mathcal{O}_{X, y} = 1$. Un anello locale di questo tipo è noetheriano e integralmente chiuso. Quindi è un anello di valutazione discreta (@thm:dede-dvr), con una valutazione $v_Y : K^\times \to \mathbb{Z}$. Chiamiamo $v_Y(f)$ l'*ordine* di $f$ lungo $Y$. Se è positivo, allora $f$ ha uno zero lungo $Y$; se è negativo, ha un polo.

::: lemma lem:lbd-finite (Un numero finito di zeri e poli) {lean="none: the proof is long and is left to a later pass"}
Per $f \in K^\times$ solo un numero finito di divisori primi $Y$ ha $v_Y(f) \neq 0$.
:::

::: proof
Lo schema $X$ è un'unione finita di aperti affini $U = \operatorname{Spec} A$. I divisori primi che incontrano $U$ corrispondono ai primi di altezza $1$ di $A$. Sia $f = a/b$ con $a, b \in A$ non nulli. Se $v_{\mathfrak{p}}(f) \neq 0$, allora $a \in \mathfrak{p}$ oppure $b \in \mathfrak{p}$. Un primo di altezza $1$ che contiene $a \neq 0$ è minimale su $(a)$, e in un anello noetheriano ce n'è solo un numero finito (@cor:prsp-minimal-components, @thm:prsp-components).
:::

Quindi è definito il *divisore della funzione* $f$:
$$ \operatorname{div} f = \sum_Y v_Y(f)\,Y . $$ {#eq:lbd-div}
Poiché $v_Y(fg) = v_Y(f) + v_Y(g)$, i divisori delle funzioni formano un sottogruppo. Sono detti *principali*.

::: definition def:lbd-class-group (Gruppo delle classi) {lean="none: the definition is left to a later pass, with the results that use it"}
Il **gruppo delle classi dei divisori di Weil** di $X$ è il quoziente $\operatorname{Cl}(X)$ di $\operatorname{Div}(X)$ modulo i divisori principali. Due divisori sono *linearmente equivalenti*, $D \sim E$, se $D - E$ è principale.
:::

Per $X = \operatorname{Spec} A$ con $A$ dominio di Dedekind, i divisori primi sono i primi non nulli. Per il @thm:dede-factorization il gruppo $\operatorname{Div}(X)$ è il gruppo degli ideali frazionari, e $\operatorname{Cl}(X) = \operatorname{Cl}(A)$. Per esempio $\operatorname{div}(12) = 2(2) + (3)$ su $\operatorname{Spec}\mathbb{Z}$.

::: example ex:lbd-plane-function (Una funzione sul piano)
Sia $k$ un campo e $f = (x^2 - y^2)/z^2$ su $\mathbb{P}^2_k$. L'unico divisore primo che non incontra $D_+(z)$ è $V_+(z)$. Su $D_+(z)$ la funzione è $(x/z - y/z)(x/z + y/z)$. Se la caratteristica non è $2$, i fattori non sono proporzionali, e
$$ \operatorname{div} f = V_+(x - y) + V_+(x + y) - 2V_+(z) . $$ {#eq:lbd-plane-function}
Il coefficiente di $V_+(z)$ si calcola su $D_+(x)$: lì $f = (1 - (y/x)^2)/(z/x)^2$, e il numeratore non è divisibile per $z/x$. In caratteristica $2$ le due rette coincidono, e $\operatorname{div} f = 2V_+(x - y) - 2V_+(z)$. La cubica su un cubo della @fig:lbd-divisor funziona allo stesso modo.
:::

::: figure fig:lbd-divisor {fig=g13-lbd-divisor width=0.9}
La funzione $f = z(xy - z^2)/(x + y)^3$ sul piano, disegnata nelle coordinate $x/z$ e $y/z$. L'iperbole $xy = z^2$ è uno zero di ordine $1$. La retta $x + y = 0$ è un polo di ordine $3$. La retta $z = 0$ all'infinito non è nel disegno, e lì $f$ ha uno zero di ordine $1$. I segni mostrano dove $f$ è positiva e dove è negativa.
:::

::: proposition prop:lbd-factorial-ring (Gruppo delle classi nullo) {lean="none: the statement uses the class group of a scheme, which this library has not stated yet"}
Sia $A$ un dominio noetheriano integralmente chiuso. Allora $\operatorname{Cl}(\operatorname{Spec} A) = 0$ esattamente quando $A$ è un dominio a fattorizzazione unica. In questo caso i divisori primi sono i $V(f)$ per gli elementi primi $f$, e $\operatorname{div} f = V(f)$.
:::

::: proof
Per la @prop:kpit-ufd l'anello $A$ è un dominio a fattorizzazione unica esattamente quando ogni primo di altezza $1$ è principale. Se $\mathfrak{p} = (f)$ ha altezza $1$, allora $v_{\mathfrak{p}}(f) = 1$. Per un altro primo $\mathfrak{q}$ di altezza $1$ si ha $f \notin \mathfrak{q}$, quindi $v_{\mathfrak{q}}(f) = 0$. Quindi $\operatorname{div} f = V(\mathfrak{p})$. Viceversa, sia $V(\mathfrak{p}) = \operatorname{div} f$. Per il @thm:lbd-intersection $f \in A$, e quindi $f \in \mathfrak{p}A_{\mathfrak{p}} \cap A = \mathfrak{p}$. Per $g \in \mathfrak{p}$, $g \neq 0$, tutti gli ordini di $g/f$ sono almeno $0$. Quindi $g/f \in A$ per lo stesso teorema, e $\mathfrak{p} = (f)$.
:::

Quindi $\operatorname{Cl}(\mathbb{A}^n_k) = 0$ per ogni campo $k$, e $\operatorname{Cl}(\mathbb{A}^n_{\mathbb{Z}}) = 0$, poiché gli anelli polinomiali su $k$ e su $\mathbb{Z}$ hanno fattorizzazione unica.

## Togliere un sottoinsieme chiuso

::: proposition prop:lbd-open (Gruppo delle classi di un aperto) {lean="none: the statement uses the class group of a scheme, which this library has not stated yet"}
Sia $Z$ un sottoinsieme chiuso di $X$ con $Z \neq X$, e $U = X \setminus Z$. Siano $Z_1, \dots, Z_r$ le componenti irriducibili di $Z$ che hanno codimensione $1$ in $X$. Allora la successione
$$ \mathbb{Z}^r \xrightarrow{\ (n_i) \mapsto \sum n_i[Z_i]\ } \operatorname{Cl}(X) \xrightarrow{\ Y \mapsto Y \cap U\ } \operatorname{Cl}(U) \to 0 $$ {#eq:lbd-open}
è esatta. Qui $Y \cap U$ conta come $0$ se è vuoto. In particolare $\operatorname{Cl}(X) \cong \operatorname{Cl}(U)$ se ogni componente di $Z$ ha codimensione almeno $2$.
:::

::: proof
I punti di codimensione uno di $U$ sono quelli di $X$ che stanno in $U$, con gli stessi anelli locali. Quindi $Y \mapsto Y \cap U$ è una biiezione dai divisori primi di $X$ che incontrano $U$ ai divisori primi di $U$, e conserva gli ordini. Quindi $\operatorname{div}_X f$ si restringe a $\operatorname{div}_U f$. La seconda applicazione è definita ed è suriettiva. La composizione delle due applicazioni è $0$.

Sia $D \in \operatorname{Div}(X)$ che si restringe a $\operatorname{div}_U f$. Allora solo divisori primi $Y \subseteq Z$ compaiono in $D - \operatorname{div}_X f$. Un $Y$ così è contenuto in una componente irriducibile $Z'$ di $Z$, e $Z' \neq X$. Poiché la codimensione di $Y$ è $1$, si ha $Y = Z'$. Quindi $Y$ è uno dei $Z_i$.
:::

::: theorem thm:lbd-class-pn (Gruppo delle classi dello spazio proiettivo) {lean="none: the statement uses the class group of a scheme, which this library has not stated yet"}
Sia $k$ un campo e $n \geq 1$. I divisori primi di $\mathbb{P}^n_k$ sono i $V_+(F)$ per le forme irriducibili $F$, e $F$ è unico a meno di un fattore in $k^\times$. L'applicazione $V_+(F) \mapsto \deg F$ dà un isomorfismo
$$ \deg : \operatorname{Cl}(\mathbb{P}^n_k) \to \mathbb{Z} . $$ {#eq:lbd-class-pn}
:::

::: proof
Sia $S = k[x_0, \dots, x_n]$. Sia $F$ una forma irriducibile di grado $d$. Allora $(F)$ è un primo omogeneo di $S$. È un punto $y$ di $\operatorname{Proj} S = \mathbb{P}^n_k$, poiché $n \ge 1$ (@prop:prj-projective-space), e la sua chiusura è $V_+(F)$. Se $x_i \notin (F)$, allora il primo di $y$ in $A_i = S_{(x_i)}$ è formato dagli elementi $FG/x_i^{d + e}$ con $G \in S_e$. Quindi è generato da $F/x_i^d$. Ha altezza $1$ per il @thm:kpit-principal. Quindi $V_+(F)$ è un divisore primo, e $F/x_i^d$ ha ordine $1$ lungo di esso. Lungo gli altri divisori primi che incontrano $U_i$ il suo ordine è $0$.

Sia $H = V_+(x_0)$. Dalle ultime due frasi, per $F \ne cx_0$,
$$ \operatorname{div}(F/x_0^d) = V_+(F) - dH . $$ {#eq:lbd-form-divisor}
Per il coefficiente di $H$ prendi qualche $i \neq 0$. Su $U_i$ la funzione è $(F/x_i^d)/(x_0/x_i)^d$, e $F/x_i^d$ ha ordine $0$ lungo $H$.

Viceversa, sia $Y \neq H$ un divisore primo. Incontra $U_0$, poiché un divisore primo contenuto in $H$ è uguale a $H$. Allora $Y \cap U_0 = V(g)$ con un elemento primo $g$ di $A_0$ per la @prop:lbd-factorial-ring. Per il più piccolo $d$ tale che $F = x_0^dg \in S$, la forma $F$ non è divisibile per $x_0$. È irriducibile, poiché una fattorizzazione di $F$ darebbe una di $g$. L'insieme $V_+(F)$ è irriducibile, e coincide con $Y$ su $U_0$. Quindi $V_+(F) = Y$.

Per l'@eq:lbd-form-divisor ogni classe è un multiplo di $[H]$. Supponi che $mH = \operatorname{div} f$. Su $U_0 = \mathbb{A}^n_k$ questo divisore è $0$. Quindi $f$ è un'unità di $A_0$ per il @cor:lbd-codim-one, cioè una costante, e $m = 0$. Quindi $m \mapsto m[H]$ è un isomorfismo $\mathbb{Z} \to \operatorname{Cl}(\mathbb{P}^n_k)$. La classe di $V_+(F)$ è $\deg(F)[H]$.
:::

Insieme alla proposizione precedente questo dà il gruppo delle classi del piano privato di una curva (@fig:lbd-complement).

::: corollary cor:lbd-complement (Il piano privato di una curva) {lean="none: the statement uses the class group of a scheme, which this library has not stated yet"}
Sia $F$ una forma irriducibile di grado $d$ in tre variabili su $k$. Il gruppo delle classi di $\mathbb{P}^2_k \setminus V_+(F)$ è $\mathbb{Z}/d$.
:::

::: proof
Nell'@eq:lbd-open l'immagine di $\mathbb{Z}$ in $\operatorname{Cl}(\mathbb{P}^2_k) = \mathbb{Z}$ è $d\mathbb{Z}$.
:::

::: figure fig:lbd-complement {fig=g13-lbd-complement width=0.95}
Il piano privato di una conica $C$. Una retta $L$ è un divisore sul complementare $U$ e ha classe $1$. Il suo doppio è linearmente equivalente a $C$ sul piano, con la funzione $\ell^2/F$. Su $U$ la curva $C$ manca, quindi lì $2L$ è principale. Il gruppo delle classi di $U$ ha due elementi, la classe di $L$ e $0$.
:::

::: example ex:lbd-real-conic (Il campo conta)
Su $\mathbb{R}$ la forma $F = x^2 + y^2$ è irriducibile. Quindi il piano su $\mathbb{R}$ privato di $V_+(F)$ ha gruppo delle classi $\mathbb{Z}/2$. Su $\mathbb{C}$ la forma ha i fattori $x \pm iy$, e il complementare delle due rette ha gruppo delle classi $0$, perché la classe di una retta è $1$. Non c'è contraddizione. Il gruppo delle classi su $k$ è formato da forme con coefficienti in $k$, e né $x + iy$ né una sua potenza moltiplicata per una costante è una forma di questo tipo.
:::

::: check chk:lbd-weil
1. Trova il divisore di $y^2/(x(x - z))$ su $\mathbb{P}^2_k$. Verifica che il suo grado è $0$.
2. Sia $X = \operatorname{Spec}\mathbb{Z}[x]$. Trova il divisore di $(x^2 - 4)/6$.
3. Trova $\operatorname{Cl}(U)$ per $U = \mathbb{P}^3_k \setminus Z$, dove $Z$ è una retta, e dove $Z$ è l'unione di un piano e di un cono quadrico.
4. Sia $U$ come nel @cor:lbd-complement con $d = 2$, e sia $\ell$ una forma lineare. Trova una funzione su $U$ con divisore $2(V_+(\ell) \cap U)$.
:::
