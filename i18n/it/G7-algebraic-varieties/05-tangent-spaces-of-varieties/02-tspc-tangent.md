---
title: Lo spazio tangente
source: content/G7-algebraic-varieties/05-tangent-spaces-of-varieties/02-tspc-tangent.md
source_hash: "1a46a1bf"
translator: agent
reviewed_by: ""
---

## Parti lineari

Sia $p = (p_1, \dots, p_n) \in \mathbb{A}^n$ e $f \in k[x_1, \dots, x_n]$. Le [[formal-derivative|derivate formali]] di $f$ in $p$ definiscono una forma lineare su $k^n$, la parte lineare di $f$ in $p$:
$$ d_pf(v) = \sum_{i = 1}^n \frac{\partial f}{\partial x_i}(p) \, v_i , \qquad f(p + tv) = f(p) + t \, d_pf(v) + t^2(\dots) . $$ {#eq:tspc-linear-part}
La seconda formula vale in ogni caratteristica. Basta verificarla per i monomi, dove è la regola del prodotto (A5, @prop:sepn-derivative-rules). Dà anche $d_p(fg) = f(p) \, d_pg + g(p) \, d_pf$.

::: definition def:tspc-tangent (Spazio tangente)
Sia $X \subseteq \mathbb{A}^n$ una varietà affine e $p \in X$. Lo **spazio tangente di Zariski** di $X$ in $p$ è lo spazio vettoriale
$$ T_pX = \{ v \in k^n : d_pf(v) = 0 \text{ per ogni } f \in I(X) \} . $$
:::

::: lean def:tspc-tangent
:::

Quindi $v \in T_pX$ significa che ogni equazione di $X$ ha almeno uno zero doppio in $t = 0$ sulla retta $p + tv$. Disegniamo $T_pX$ come il sottospazio affine $p + T_pX$, ma è uno spazio vettoriale con origine in $p$. In breve diciamo *spazio tangente*.

Siano $f_1, \dots, f_m$ generatori di $I(X)$. Per $f = \sum_j g_jf_j$ la regola del prodotto dà $d_pf = \sum_j g_j(p) \, d_pf_j$, poiché $f_j(p) = 0$. Quindi le equazioni $d_pf_j(v) = 0$ dei generatori bastano, e
$$ T_pX = \ker J(p) , \quad \dim T_pX = n - \operatorname{rank} J(p) , \quad J = \left( \frac{\partial f_j}{\partial x_i} \right) . $$ {#eq:tspc-kernel}

::: pitfall pit:tspc-generators (Equazioni che definiscono solo l'insieme)
La retta $y = 0$ incontra la parabola $y = x^2$ solo nell'origine. Quindi $X = V(y, \, y - x^2) = \{ 0 \}$. Le parti lineari di tutti e due i polinomi in $0$ sono $y$, e lasciano la retta $k \times \{ 0 \}$. Ma un punto ha ideale $(x, y)$, e $T_0X = 0$. I due polinomi generano $(y, x^2)$, che è più piccolo di $I(X)$. Prima di usare l'@eq:tspc-kernel, controlla che i tuoi polinomi generino $I(X)$.
:::

Per un'ipersuperficie $X = V(f)$ con $f$ irriducibile si ha $I(X) = (f)$ (@prop:avar-hypersurface). Quindi $T_pX$ è l'ipersuperficie $d_pf = 0$, oppure tutto $k^n$ se tutte le derivate parziali di $f$ si annullano in $p$.

::: example ex:tspc-sl (Traccia nulla)
Sia $X = \mathrm{SL}_n(k) \subseteq \mathbb{A}^{n^2}$, l'insieme degli zeri di $\det - 1$, e sia $p$ la matrice identità $E$. Nello sviluppo di $\det(E + tA)$ solo il prodotto degli elementi diagonali contiene termini di grado $1$ in $t$. Ogni altro prodotto ha almeno due fattori fuori dalla diagonale. Quindi
$$ \det(E + tA) = 1 + t \, \operatorname{tr} A + t^2(\dots) , \qquad d_E(\det - 1) = \operatorname{tr} . $$
Perciò $T_EX \subseteq \{ A : \operatorname{tr} A = 0 \}$, uno spazio di dimensione $n^2 - 1$. Non serve sapere che $\det - 1$ genera $I(X)$. Ogni componente di $X$ ha dimensione $n^2 - 1$ (@exr:vdim-sl), e per l'@eq:tspc-dim-bound uno spazio tangente non è mai più piccolo della varietà. Quindi $T_E \mathrm{SL}_n(k)$ è lo spazio delle matrici di traccia $0$, in ogni caratteristica.
:::

## Senza coordinate

La definizione usa l'embedding in $\mathbb{A}^n$. A7 ha uno spazio senza coordinate: lo [[zariski-cotangent-space|spazio cotangente]] $\mathfrak{m}_p/\mathfrak{m}_p^2$ dell'anello locale $\mathcal{O}_{X,p}$, le funzioni che si annullano in $p$ a meno di prodotti di due di queste funzioni (@fig:tspc-cotangent). I suoi elementi dovrebbero essere le forme lineari su $T_pX$.

::: figure fig:tspc-cotangent {fig=g7-tspc-cotangent width=0.95}
Linee di livello vicino a $p$ su una curva $X$ nel piano. A sinistra: una funzione in $\mathfrak{m}_p$ con parte lineare non nulla su $T_pX$. Varia al primo ordine lungo $X$. A destra: un polinomio senza parte lineare in $p$, quindi la sua classe appartiene a $\mathfrak{m}_p^2$. Lungo $X$ varia solo al secondo ordine.
:::

Una *derivazione in $p$* è un'applicazione $k$-lineare $D : \mathcal{O}_{X,p} \to k$ con $D(fg) = f(p)D(g) + g(p)D(f)$. Le derivazioni in $p$ formano uno spazio vettoriale. Un esempio è la derivata in una direzione $v$.

::: theorem thm:tspc-cotangent (Vettori tangenti senza coordinate) {lean="none: Mathlib has the cotangent space of a local ring, but no local ring of a variety at a point to compare with the tangent space of the Lean files"}
Sia $X \subseteq \mathbb{A}^n$ una varietà affine, $p \in X$, e sia $\mathfrak{m}_p$ l'ideale massimale di $\mathcal{O}_{X,p}$.

1. Le parti lineari definiscono un isomorfismo $\mathfrak{m}_p/\mathfrak{m}_p^2 \to (T_pX)^*$, $g/h \mapsto d_pg/h(p)$. In particolare $\dim T_pX = \dim \mathfrak{m}_p/\mathfrak{m}_p^2$, la dimensione di embedding $\operatorname{edim} \mathcal{O}_{X,p}$ di A7 (@def:rlr-edim).
2. Per $v \in T_pX$ l'applicazione $D_v(g/h) = d_p g(v)/h(p) - g(p) \, d_ph(v)/h(p)^2$ è una derivazione in $p$. L'applicazione $v \mapsto D_v$ è un isomorfismo da $T_pX$ allo spazio delle derivazioni in $p$.
:::

::: proof
Qui $g$ e $h$ sono polinomi con $h(p) \ne 0$, e $\mathcal{O}_{X,p}$ è la localizzazione di $k[X]$ nell'ideale massimale di $p$ (@prop:mrat-local-ring). Sia $W = \{ d_pf : f \in I(X) \} \subseteq (k^n)^*$. È un sottospazio lineare, e $T_pX$ è l'insieme degli zeri comuni di $W$.

*Parte 1, l'applicazione.* Sia $g/h = g'/h'$ in $\mathcal{O}_{X,p}$ con $g(p) = g'(p) = 0$. Esiste allora un polinomio $e$ con $e(p) \ne 0$ e $e(gh' - g'h) \in I(X)$. La parte lineare di questo polinomio in $p$ è $e(p)(h'(p) \, d_pg - h(p) \, d_pg')$, e si annulla su $T_pX$. Quindi $d_pg/h(p)$ e $d_pg'/h'(p)$ coincidono su $T_pX$, e l'applicazione $\mathfrak{m}_p \to (T_pX)^*$ è ben definita. È lineare. Per la regola del prodotto è $0$ sui prodotti di due elementi di $\mathfrak{m}_p$, quindi è $0$ su $\mathfrak{m}_p^2$.

*Parte 1, suriettività.* La funzione $x_i - p_i$ va nell'$i$-esima coordinata di $k^n$, ristretta a $T_pX$. Ogni forma lineare sul sottospazio $T_pX$ è una combinazione di queste.

*Parte 1, iniettività.* Supponi che $g/h$ vada in $0$. Allora $d_pg$ si annulla su $T_pX$. Una forma lineare che si annulla sugli zeri comuni di $W$ appartiene a $W$ (A2, @prop:dual-annihilator-match). Quindi $d_pg = d_pf$ per qualche $f \in I(X)$. Il polinomio $g - f$ non ha termine costante né termine lineare in $p$. Quindi è una somma di prodotti di due polinomi che si annullano in $p$. Poiché $f = 0$ in $\mathcal{O}_{X,p}$, ottieni $g/h \in \mathfrak{m}_p^2$.

*Parte 2.* La formula per $D_v$ è la regola del quoziente. Un altro modo di scriverla è $D_v(\varphi) = \ell_v(\varphi - \varphi(p))$ per $\varphi \in \mathcal{O}_{X,p}$, dove $\ell_v$ è il valore della forma lineare della parte 1 in $v$. Quindi $D_v$ è ben definita e lineare. Scrivi $\varphi = \varphi(p) + \alpha$ e $\psi = \psi(p) + \beta$ con $\alpha, \beta \in \mathfrak{m}_p$. Allora $\varphi\psi - \varphi(p)\psi(p) = \varphi(p)\beta + \psi(p)\alpha + \alpha\beta$, e $\ell_v(\alpha\beta) = 0$. Questa è la regola per una derivazione.

Viceversa, sia $D$ una derivazione in $p$. Da $1 = 1 \cdot 1$ ottieni $D(1) = 2D(1)$, quindi $D$ è $0$ sulle costanti. La regola del prodotto dà $D = 0$ su $\mathfrak{m}_p^2$. Quindi $D(\varphi) = \ell(\varphi - \varphi(p))$ per un'unica forma lineare $\ell$ su $\mathfrak{m}_p/\mathfrak{m}_p^2$. Per la parte 1, $\mathfrak{m}_p/\mathfrak{m}_p^2$ è lo spazio duale di $T_pX$. Uno spazio di dimensione finita è il proprio biduale, quindi $\ell = \ell_v$ per un unico $v \in T_pX$.
:::

Per il vertice del cono, $I(X)$ è generato da $xz - y^2$, quindi $T_oX = k^3$, e le classi di $x, y, z$ sono una base di $\mathfrak{m}_o/\mathfrak{m}_o^2$. A7 ha trovato lo stesso risultato nell'@ex:rlr-cone.

Lo spazio $\mathfrak{m}_p/\mathfrak{m}_p^2$ dipende solo dall'anello locale. Possiamo ora definire lo spazio tangente di una varietà quasi-proiettiva $X$ in $p$ come lo spazio duale di $\mathfrak{m}_p/\mathfrak{m}_p^2$, oppure come lo spazio delle derivazioni in $p$. Un punto ha un intorno aperto affine $U$ in $X$ (@prop:mrat-affine-basis), e $\mathcal{O}_{U,p} = \mathcal{O}_{X,p}$. Quindi per ogni embedding di $U$ in uno spazio affine, $T_pX$ è lo spazio della @def:tspc-tangent. Un isomorfismo $X \to Y$ con $p \mapsto q$ dà $T_pX \cong T_qY$. Se $Y \subseteq X$ è chiusa e $p \in Y$, allora valgono più equazioni su $Y$, e quindi $T_pY \subseteq T_pX$.

La dimensione di Krull di $\mathcal{O}_{X,p}$ è la massima dimensione di una componente di $X$ per $p$. Infatti le catene di primi di $\mathcal{O}_{X,p}$ sono le catene di sottoinsiemi chiusi irriducibili che contengono $p$. Per il @thm:vdim-trdeg ogni componente $Z$ per $p$ ha una catena di lunghezza $\dim Z$ che comincia da $p$. Scriviamo $\dim_p X$ per questo numero, la dimensione di $X$ in $p$. Per un anello locale noetheriano $\dim \le \operatorname{edim}$ (A7, @prop:rlr-dim-edim), quindi
$$ \dim T_pX \ge \dim_p X \qquad \text{per ogni } p \in X . $$ {#eq:tspc-dim-bound}

::: check chk:tspc-tangent
1. Trova gli spazi tangenti di $V(xy)$ in $(0, 0)$ e in $(1, 0)$.
2. Sia $X = \mathbb{A}^n$. Quale derivazione in $p$ corrisponde a $e_i$, e quale classe in $\mathfrak{m}_p/\mathfrak{m}_p^2$ le è duale?
3. I tre assi coordinati in $\mathbb{A}^3$ e tre rette per $0$ in $\mathbb{A}^2$ sembrano in tutti e due i casi tre rette per un punto. Dimostra con gli spazi tangenti che queste due varietà non sono isomorfe.
:::
