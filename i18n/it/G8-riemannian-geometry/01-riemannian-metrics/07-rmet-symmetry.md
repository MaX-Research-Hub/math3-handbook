---
title: Simmetria
source: content/G8-riemannian-geometry/01-riemannian-metrics/07-rmet-symmetry.md
source_hash: "8f7bd6df"
translator: agent
reviewed_by: ""
---

Una sfera ha lo stesso aspetto da ognuno dei suoi punti e in ogni direzione. Un cilindro ha lo stesso aspetto da ogni punto, ma intorno a esso e lungo di esso le direzioni sono diverse.

::: definition def:rmet-homogeneous (Varietà omogenee e isotrope)
Una varietà riemanniana $M$ è una **varietà riemanniana omogenea** se per ogni $p, q \in M$ esiste un'isometria $\varphi$ di $M$ tale che $\varphi(p) = q$. È una **varietà riemanniana isotropa** se per ogni $p \in M$ e per ogni versore $u, v \in T_pM$ esiste un'isometria $\varphi$ con $\varphi(p) = p$ e $d\varphi_p u = v$.
:::

Su una varietà omogenea basta calcolare in un punto.

::: proposition prop:rmet-models-symmetric (I modelli sono omogenei e isotropi)
Sia $M$ uguale a $\mathbb{R}^n$, $S^n$ oppure $\mathbb{H}^n$. Per due punti qualsiasi $p, q \in M$ e per basi ortonormali qualsiasi $(u_i)$ di $T_pM$ e $(v_i)$ di $T_qM$ esiste un'isometria $\varphi$ con $\varphi(p) = q$ e $d\varphi_p u_i = v_i$ per ogni $i$.
:::

::: proof
Basta fissare un punto $p$ e una base $(u_i)$, poiché si può comporre con l'inversa. Per $\mathbb{R}^n$ prendi $p = 0$ e la base standard. L'applicazione $x \mapsto Ax + q$, dove $A$ ha per colonne i $v_i$, è un'isometria.

Per $S^n$ prendi $p = e_{n+1}$ e $u_i = e_i$. La matrice $A$ con colonne $v_1, \dots, v_n, q$ è ortogonale, poiché $T_qS^n = q^\perp$. Quindi $x \mapsto Ax$ è un'isometria di $S^n$.

Per $\mathbb{H}^n$ prendi gli stessi $p$, $u_i$ e $A$. Le colonne soddisfano $\langle v_i, v_j \rangle_{\mathrm{L}} = \delta_{ij}$, $\langle v_i, q \rangle_{\mathrm{L}} = 0$ e $\langle q, q \rangle_{\mathrm{L}} = -1$. Quindi $A$ lascia invariante $\langle \cdot, \cdot \rangle_{\mathrm{L}}$ e manda l'iperboloide in sé. Manda la falda superiore, che è connessa, nella falda che contiene $Ae_{n+1} = q$, cioè in quella superiore. Lo stesso vale per $A^{-1}$. Quindi $A$ determina un'isometria di $\mathbb{H}^n$.
:::

::: example ex:rmet-hyperbolic-distance (La distanza nello spazio iperbolico)
Per $x, y \in \mathbb{H}^n$ si ha $\cosh d(x, y) = -\langle x, y \rangle_{\mathrm{L}}$. Le isometrie $A$ dell'ultima dimostrazione lasciano invariati i due membri, quindi possiamo prendere $x = e_{n+1}$. Allora $y = (\sinh r \, \omega, \cosh r)$ con $r = d(x, y)$ per l'@eq:rmet-hyperbolic-polar, e $-\langle x, y \rangle_{\mathrm{L}} = \cosh r$.

Siano $x$ e $y$ corrispondenti ai punti $a, b$ della palla. Per l'@eq:rmet-sigma-inverse,
$$ -\langle x, y \rangle_{\mathrm{L}} = \frac{(1 + |a|^2)(1 + |b|^2) - 4 a \cdot b}{(1 - |a|^2)(1 - |b|^2)} = 1 + \frac{2 |a - b|^2}{(1 - |a|^2)(1 - |b|^2)} . $$
Siano $p = \kappa(a)$ e $q = \kappa(b)$. Elevando al quadrato si vede che $|\iota(z) - \iota(w)| = \frac{2|z - w|}{|z| |w|}$, quindi $|p - q| = \frac{2|a - b|}{|a + e| |b + e|}$. Con le altezze dell'@eq:rmet-kappa-height ottieni nel semispazio
$$ d(p, q) = \operatorname{arcosh} \Big( 1 + \frac{|p - q|^2}{2 p_n q_n} \Big) . $$ {#eq:rmet-half-space-distance}
Per $p = (-1, 1)$ e $q = (1, 1)$ si ha $\operatorname{arcosh} 3 = 1.76275$.
:::

Un toro piatto $\mathbb{R}^n/\Lambda$ con $n \ge 2$ è omogeneo, per le traslazioni, ma non isotropo. Per la dimostrazione della @prop:rmet-flat-tori, un'isometria che fissa $q(0)$ ha differenziale $A \in O(n)$ con $A\Lambda = \Lambda$. Queste $A$ sono in numero finito, poiché $\Lambda$ ha solo un numero finito di vettori lunghi quanto i generatori $v_i$.

## Metriche sui gruppi di Lie

Sia $G$ un gruppo di Lie con elemento neutro $e$. Una metrica su $G$ è invariante a sinistra se tutte le traslazioni a sinistra $L_g$ sono isometrie. Ogni prodotto scalare su $T_eG$ si estende in modo unico a una metrica per cui ogni $d(L_g)_e$ è un'isometria da $T_eG$ a $T_gG$. È liscia, poiché le sue componenti in un riferimento di campi invarianti a sinistra (@prop:lgp-orientable) sono costanti. Con una metrica così $G$ è omogenea.

::: definition def:rmet-biinvariant (Metrica biinvariante)
Una **metrica biinvariante** su un gruppo di Lie è una metrica riemanniana per cui tutte le traslazioni a sinistra e tutte le traslazioni a destra sono isometrie.
:::

Per $h \in G$ sia $\operatorname{Ad}(h)$ il differenziale in $e$ dell'applicazione $x \mapsto hxh^{-1}$. È un'applicazione lineare di $T_eG$, liscia in $h$, e $\operatorname{Ad}(gh) = \operatorname{Ad}(g)\operatorname{Ad}(h)$. Poiché $R_h(x) = xh = h(h^{-1}xh)$, vale $d(R_h)_e = d(L_h)_e \circ \operatorname{Ad}(h^{-1})$. Le traslazioni a destra commutano con le traslazioni a sinistra. Quindi per una metrica invariante a sinistra tutte le $R_h$ sono isometrie esattamente quando lo sono nel punto $e$, cioè se
$$ \langle \operatorname{Ad}(h)X, \operatorname{Ad}(h)Y \rangle_e = \langle X, Y \rangle_e \qquad \text{per ogni } h \in G, \ X, Y \in T_eG . $$ {#eq:rmet-ad-invariant}

::: proposition prop:rmet-biinvariant (I gruppi compatti hanno una metrica biinvariante)
Ogni gruppo di Lie compatto $G$, connesso o meno, ha una metrica biinvariante.
:::

::: proof
Prima serve un integrale che le traslazioni a destra lasciano invariato. Siano $v_1, \dots, v_n$ una base di $T_eG$ e sia $F_k(g) = d(R_g)_e v_k$. Come nella @prop:lgp-orientable, questi campi formano un riferimento liscio, e $d(R_h) F_k(g) = F_k(gh)$. Sia $\mu$ la $n$-forma tale che $\mu(F_1, \dots, F_n) = 1$. Allora $R_h^*\mu = \mu$. Orienta $G$ con $\mu$, così $R_h$ conserva l'orientamento. Per una funzione liscia $u$ l'integrale $\int_G u \, \mu$ della @def:stk-integral esiste, poiché $G$ è compatto, e per il @thm:stk-integral-well-defined
$$ \int_G (u \circ R_h) \, \mu = \int_G R_h^*(u\mu) = \int_G u \, \mu . $$ {#eq:rmet-group-integral}

Ora prendi la media di un prodotto scalare $\langle \cdot, \cdot \rangle_0$ su $T_eG$ sul gruppo:
$$ \langle X, Y \rangle_e = \int_G u_{X, Y} \, \mu , \qquad u_{X, Y}(g) = \langle \operatorname{Ad}(g)X, \operatorname{Ad}(g)Y \rangle_0 . $$
Questa è bilineare e simmetrica. Per $X \ne 0$ la funzione $u_{X, X}$ è positiva, poiché $\operatorname{Ad}(g)$ è invertibile, quindi $\langle X, X \rangle_e > 0$. Per $h \in G$ si ha $u_{\operatorname{Ad}(h)X, \operatorname{Ad}(h)Y}(g) = u_{X, Y}(gh)$, poiché $\operatorname{Ad}(g)\operatorname{Ad}(h) = \operatorname{Ad}(gh)$. Per l'@eq:rmet-group-integral vale l'@eq:rmet-ad-invariant. Quindi la metrica invariante a sinistra con valore $\langle \cdot, \cdot \rangle_e$ in $e$ è biinvariante.
:::

Un gruppo non compatto può non avere una metrica così (@exr:rmet-sl2).

::: example ex:rmet-su2 (SU(2) è la sfera unitaria)
Sullo spazio delle matrici complesse $2 \times 2$ prendi il prodotto scalare $\frac12 \operatorname{Re} \operatorname{tr}(X^*Y)$. La moltiplicazione per una matrice unitaria da tutti e due i lati lo lascia invariante. Quindi la sua restrizione a $SU(2)$ è una metrica biinvariante. Per l'@eq:lgp-su2 una matrice $A$ di $SU(2)$ ha prima colonna $(\alpha, \beta)$ con $|\alpha|^2 + |\beta|^2 = 1$, e $\frac12 \operatorname{Re} \operatorname{tr}(A^*A') = \operatorname{Re}(\bar{\alpha}\alpha' + \bar{\beta}\beta')$ è il prodotto scalare di $\mathbb{R}^4$. Quindi l'applicazione $A \mapsto (\alpha, \beta)$ è un'isometria da $SU(2)$ alla sfera unitaria $S^3$. Per il @thm:lgp-su2-so3, $SO(3)$ è il quoziente per $\{ 1, -1 \}$. Con la metrica della @prop:rmet-covering-metric è isometrica a $\mathbb{R}P^3$, e questa metrica è pure biinvariante.
:::

::: check chk:rmet-symmetry
1. Il prodotto $S^2 \times \mathbb{R}$ è omogeneo?
2. Perché ogni metrica invariante a sinistra su un gruppo di Lie abeliano è biinvariante?
3. Sia $x \in \mathbb{H}^2$ con $x_3 = 2$. Quanto dista $x$ da $(0, 0, 1)$?
:::
