---
title: Parametri locali e serie di potenze
source: content/G7-algebraic-varieties/05-tangent-spaces-of-varieties/05-tspc-parameters.md
source_hash: "e5cd3268"
translator: agent
reviewed_by: ""
---

## Coordinate vicino a un punto liscio

In un punto liscio una varietà dovrebbe avere tante coordinate quanta è la sua dimensione. Sulla circonferenza $x^2 + y^2 = 1$ la funzione $x$ basta vicino a $(0, 1)$, perché $y$ si può ricavare da $x$. Se $\operatorname{char} k \ne 2$, nessun polinomio in $x$ dà $y$, ma una serie di potenze sì.

::: definition def:tspc-parameters (Parametri locali)
Sia $p$ un punto liscio di $X$ e sia $r = \dim_p X$. Le funzioni $u_1, \dots, u_r \in \mathfrak{m}_p$ sono **parametri locali in un punto** $p$ se le loro classi formano una base di $\mathfrak{m}_p/\mathfrak{m}_p^2$.
:::

::: lean def:tspc-parameters
:::

Questo è un [[regular-system-of-parameters|sistema regolare di parametri]] dell'anello $\mathcal{O}_{X,p}$ (A7, @def:rlr-regular-parameters). Per il @thm:tspc-cotangent è lo stesso dire che i differenziali $d_pu_1, \dots, d_pu_r$ formano una base di $(T_pX)^*$. Quindi per $X \subseteq \mathbb{A}^n$ possiamo sempre scegliere $r$ tra le funzioni $x_i - p_i$. Per il lemma di Nakayama i parametri locali generano l'ideale $\mathfrak{m}_p$.

Prendi la circonferenza con $\operatorname{char} k \ne 2$. In $p = (0, 1)$ la retta tangente è $2v_2 = 0$, quindi $x$ è un uniformizzante e $y - 1$ non lo è. Infatti $(y - 1)(y + 1) = -x^2$ e $y + 1$ è un'unità in $\mathcal{O}_{X,p}$, quindi $y - 1 \in \mathfrak{m}_p^2$.

Ora sia $f \in \mathcal{O}_{X,p}$. La differenza $f - f(p)$ sta in $\mathfrak{m}_p$, quindi è $\sum_i c_iu_i$ a meno di un elemento di $\mathfrak{m}_p^2$, con $c_i \in k$. Quell'elemento è una forma quadratica negli $u_i$ a coefficienti costanti, a meno di un elemento di $\mathfrak{m}_p^3$. E si va avanti così.

::: proposition prop:tspc-power-series (Serie di Taylor in un punto liscio) {lean="none: Mathlib has no local ring of a variety at a smooth point, so the Taylor series in local parameters has no statement there"}
Siano $u_1, \dots, u_r$ parametri locali nel punto liscio $p$ di $X$. Per ogni $f \in \mathcal{O}_{X,p}$ esiste una sola serie di potenze formale $T(f) \in k[[U_1, \dots, U_r]]$ tale che
$$ f - T_m(f)(u_1, \dots, u_r) \in \mathfrak{m}_p^{m + 1} \qquad \text{per ogni } m \ge 0 , $$ {#eq:tspc-taylor}
dove $T_m(f)$ è la somma dei termini di $T(f)$ di grado al più $m$. L'applicazione $f \mapsto T(f)$ è un omomorfismo iniettivo di $k$-algebre.
:::

::: proof
*Esistenza.* I prodotti di $m$ tra gli $u_i$ generano l'ideale $\mathfrak{m}_p^m$. Un coefficiente $a \in \mathcal{O}_{X,p}$ di un prodotto così si può sostituire con $a(p)$, perché $a - a(p) \in \mathfrak{m}_p$. Quindi ogni elemento di $\mathfrak{m}_p^m$ è una forma di grado $m$ negli $u_i$ a coefficienti in $k$, più un elemento di $\mathfrak{m}_p^{m + 1}$. Partiamo da $f(p)$ e aggiungiamo una forma per ogni grado.

*Unicità.* Supponi che due serie vadino bene e che la loro differenza cominci con la forma $G \ne 0$ di grado $m$. Allora $G(u_1, \dots, u_r) \in \mathfrak{m}_p^{m + 1}$. Questo è impossibile in un anello locale regolare: i monomi di grado $m$ negli $u_i$ formano una base di $\mathfrak{m}_p^m/\mathfrak{m}_p^{m + 1}$ (A7, @thm:rlr-graded).

*Omomorfismo.* La serie $T(f) + T(g)$ va bene per $f + g$, e $T(f)T(g)$ va bene per $fg$. Per l'unicità sono $T(f + g)$ e $T(fg)$. Se $T(f) = 0$, allora $f \in \mathfrak{m}_p^m$ per ogni $m$. Quindi $f = 0$ per il teorema dell'intersezione di Krull (A7, @thm:acmp-krull-intersection).
:::

::: example ex:tspc-circle-series (La circonferenza come serie)
Per la circonferenza in $(0, 1)$ con il parametro $u = x$ e $\operatorname{char} k \ne 2$, la serie $T(y)$ soddisfa $T(y)^2 = 1 - u^2$ e comincia con $1$. Confronta i coefficienti. In caratteristica $0$ questo dà (@fig:tspc-power-series)
$$ T(y) = 1 - \frac{u^2}{2} - \frac{u^4}{8} - \frac{u^6}{16} - \dots . $$
A ogni passo dividiamo solo per $2$. Quindi la formula vale in ogni caratteristica tranne $2$. In caratteristica $2$ l'equazione è $(x + y + 1)^2 = 0$, e la «circonferenza» è una retta.
:::

::: figure fig:tspc-power-series {fig=g7-tspc-power-series width=0.62}
La circonferenza $x^2 + y^2 = 1$ vicino a $(0, 1)$ e le prime somme parziali della serie di $y$ nel parametro $x$. Su $\mathbb{R}$ e $\mathbb{C}$ convergono per $\lvert x \rvert < 1$. Le congruenze @eq:tspc-taylor non hanno bisogno di limiti.
:::

Per A7, @exr:rlr-completion, l'anello $k[[U_1, \dots, U_r]]$ è il completamento di $\mathcal{O}_{X,p}$. Quindi tutti i punti lisci delle varietà di dimensione $r$ hanno lo stesso anello locale completato.

## Intersezioni trasversali

::: definition def:tspc-transversal (Intersezione trasversale)
Siano $X$ e $Y$ sottoinsiemi chiusi di aperti di $\mathbb{A}^n$ o di $\mathbb{P}^n$, e sia $p \in X \cap Y$. Le varietà $X$ e $Y$ si incontrano *trasversalmente* in $p$ se $p$ è un punto liscio sia di $X$ sia di $Y$ e $T_pX + T_pY$ è tutto lo spazio tangente $T_p\mathbb{A}^n$ o $T_p\mathbb{P}^n$. Un'**intersezione trasversale di varietà** è un'intersezione che è trasversale in ogni punto comune.
:::

::: lean def:tspc-transversal
:::

::: proposition prop:tspc-transversal (Le intersezioni trasversali sono lisce) {lean="none: Mathlib has no dimension of a variety at a point that would bound the tangent space of an intersection from below"}
Supponi che $X$ e $Y$ si incontrino trasversalmente in $p$, con $r = \dim_p X$ e $s = \dim_p Y$. Allora $p$ è un punto liscio di $X \cap Y$, $\dim_p(X \cap Y) = r + s - n$, e $T_p(X \cap Y) = T_pX \cap T_pY$.
:::

::: proof
La questione è locale, quindi sia $p \in \mathbb{A}^n$. Poiché $X \cap Y$ è contenuto sia in $X$ sia in $Y$, si ha $T_p(X \cap Y) \subseteq T_pX \cap T_pY$. La formula della dimensione dell'algebra lineare dà $\dim(T_pX \cap T_pY) = r + s - n$. Per la @prop:tspc-one-component c'è una sola componente di $X$ per $p$, e ha dimensione $r$. Lo stesso vale per $Y$ e $s$. Sostituisci $X$ e $Y$ con le chiusure di queste due componenti; vicino a $p$ non cambia niente. Per il @thm:vdim-intersection ogni componente di $X \cap Y$ per $p$ ha dimensione almeno $r + s - n$. Insieme all'@eq:tspc-dim-bound,
$$ r + s - n \le \dim_p(X \cap Y) \le \dim T_p(X \cap Y) \le \dim(T_pX \cap T_pY) = r + s - n . $$
Quindi tutti questi numeri sono uguali.
:::

La dimostrazione non ha bisogno di generatori dell'ideale $I(X \cap Y)$.

La condizione è sufficiente ma non necessaria. La parabola $y = x^2$ e la retta $y = 0$ si incontrano in un punto, che è una varietà liscia di dimensione $0 = 1 + 1 - 2$. Ma le due rette tangenti sono uguali, quindi non si incontrano trasversalmente. Nel Capitolo 7 un punto così conta due volte.

::: check chk:tspc-parameters
1. Per quali punti $p$ della circonferenza $x^2 + y^2 = 1$ la funzione $x - p_1$ è un uniformizzante, se $\operatorname{char} k \ne 2$?
2. Sia $u = x$ sulla cubica $y = x + y^3$ nell'origine. Trova la serie di $y$ fino al grado $5$.
3. Due superfici lisce in $\mathbb{A}^3$ si incontrano trasversalmente in $p$. Qual è la dimensione dell'intersezione in $p$, e qual è il suo spazio tangente?
:::
