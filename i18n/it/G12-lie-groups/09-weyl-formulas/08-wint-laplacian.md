---
title: L'operatore di Laplace e la varietà delle bandiere
source: content/G12-lie-groups/09-weyl-formulas/08-wint-laplacian.md
source_hash: "6cbc4a18"
translator: agent
reviewed_by: ""
---

I coefficienti matriciali di $V(\lambda)$ sono autofunzioni di un operatore differenziale su $G$, e alcuni di essi formano una copia di $V(\lambda)$.

## L'operatore di Casimir

Scegli su $\mathfrak{g}$ un prodotto scalare invariante rispetto a $\operatorname{Ad}(G)$ e una base ortonormale $X_1, \dots, X_d$. Le traslations del prodotto scalare definiscono su $G$ una metrica riemanniana invariante a sinistra e a destra. Un vettore $X \in \mathfrak{g}$ agisce sulle funzioni lisce come campo invariante a sinistra, $(Xf)(g) = \frac{d}{ds}f(g\exp sX)$ in $s = 0$. L'operatore di Casimir è
$$ \Omega f = \sum_{k=1}^d X_k(X_kf) . $$ {#eq:wint-omega}
Non dipende dalla base, perché il passaggio da una base ortonormale all'altra è ortogonale. È l'[[laplace-beltrami|operatore di Laplace-Beltrami]] della metrica: il flusso di $X_k$ è formato da traslazioni a destra, che lasciano invariata la misura di Haar, quindi $\operatorname{div} X_k = 0$, e la dimostrazione della @prop:sutw-casimir si applica. Con l'@eq:mtor-form il prodotto scalare induce prodotti scalari su $i\mathfrak{t}$ e su $i\mathfrak{t}^*$. In questa sezione scriviamo $|\mu|^2 = (\mu, \mu)$.

::: proposition prop:wint-laplacian (Autovalori dell'operatore di Laplace) {lean="none: the statement uses the Laplace operator of a compact Lie group, which Mathlib does not have"}
Ogni coefficiente matriciale $\varphi$ di $V(\lambda)$ soddisfa
$$ -\Omega\varphi = c_\lambda\varphi , \qquad c_\lambda = |\lambda + \rho|^2 - |\rho|^2 = |\lambda|^2 + 2(\lambda, \rho) . $$ {#eq:wint-casimir}
Inoltre $c_\lambda > 0$ per $\lambda \ne 0$.
:::

::: proof
Per $\varphi(g) = \langle v, gw \rangle$ si ha $X\varphi(g) = \langle v, gXw \rangle$. Quindi $\Omega\varphi$ è il coefficiente di $v$ e $Cw$ con $C = \sum_k X_k^2$ su $V(\lambda)$. Per $g \in G$ gli elementi $\operatorname{Ad}(g)X_k$ formano ancora una base ortonormale, quindi $gCg^{-1} = C$. Per il lemma di Schur $C$ è un numero. Lo calcola su un vettore $v_\lambda \ne 0$ di peso $\lambda$.

*Toro.* Siano $H_1, \dots, H_r$ una base ortonormale di $i\mathfrak{t}$. I $iH_j$ formano una base ortonormale di $\mathfrak{t}$, e $\sum_j (iH_j)^2v_\lambda = -\sum_j \lambda(H_j)^2v_\lambda = -|\lambda|^2v_\lambda$.

*Radici.* Il complementare ortogonale di $\mathfrak{t}$ è la somma ortogonale dei piani $\mathfrak{g} \cap (\mathfrak{g}_\alpha \oplus \mathfrak{g}_{-\alpha})$ con $\alpha \in \Phi^+$. Prendi $E = Y + iZ$ e $F = -\sigma E = -Y + iZ$ come nel @thm:mtor-su2-root. Per l'estensione bilineare $B$ del prodotto scalare si ha $B(E, E) = 0$, perché $\operatorname{Ad}(T)$ lascia invariata $B$ e $2\alpha \ne 0$. Quindi $Y \perp Z$ e $|Y| = |Z|$. La dimostrazione del teorema dà $|Y|^2 + |Z|^2 = 2/(\alpha, \alpha)$. Quindi $\sqrt{(\alpha, \alpha)}\,Y$ e $\sqrt{(\alpha, \alpha)}\,Z$ formano una base ortonormale del piano. Con $Y = \frac12(E - F)$ e $Z = \frac1{2i}(E + F)$ ottieni $Y^2 + Z^2 = -\frac12(EF + FE)$. Ora $Ev_\lambda = 0$, perché $\lambda + \alpha$ non è un peso. Quindi $EFv_\lambda = [E, F]v_\lambda = \lambda(\alpha^\vee)v_\lambda$, e il piano contribuisce
$$ (\alpha, \alpha)(Y^2 + Z^2)v_\lambda = -\tfrac12(\alpha, \alpha)\lambda(\alpha^\vee)v_\lambda = -(\lambda, \alpha)v_\lambda . $$
La somma su tutti i piani è $-2(\lambda, \rho)v_\lambda$. Da questo segue $c_\lambda$. Poiché $\lambda$ è dominante, $(\lambda, \rho) \ge 0$. Quindi $c_\lambda \ge |\lambda|^2$.
:::

Per il @thm:pewe-peter-weyl i coefficienti generano un sottospazio denso di $L^2(G)$. Quindi i numeri $c_\lambda$ sono tutti gli autovalori di $-\Omega$, e $V(\lambda)$ contribuisce $d_{V(\lambda)}^2$ alla molteplicità di $c_\lambda$.

::: example ex:wint-casimir ($SU(2)$ e $SU(3)$)
Prendi $\langle X, Y \rangle = -2\operatorname{tr}(XY)$. Allora $(\alpha, \alpha) = 1$ per ogni radice. Per $SU(2)$ e $\lambda = m\frac\alpha2$ ottieni $c_\lambda = \frac14(m + 1)^2 - \frac14 = \frac14m(m + 2)$, come nella @prop:sutw-casimir. Per $SU(3)$ e $\lambda = a\omega_1 + b\omega_2$
$$ c_\lambda = \tfrac13(a^2 + ab + b^2) + a + b . $$ {#eq:wint-casimir-su3}
Per le rappresentazioni di dimensione $3$, $8$, $6$, $10$ e $27$ il numero $c_\lambda$ vale $\frac43$, $3$, $\frac{10}3$, $6$ e $8$. Il più piccolo autovalore diverso da $0$ è $\frac43$, con molteplicità $9 + 9 = 18$ proveniente da $V(1, 0)$ e $V(0, 1)$.
:::

## La rappresentazione come spazio di funzioni

Per $\lambda \in X^*(T)$ sia $\Gamma(\lambda)$ lo spazio delle funzioni lisce $f \colon G \to \mathbb{C}$ tali che
$$ f(gt) = e^{-\lambda}(t)f(g) \;\; (t \in T) , \qquad Zf = 0 \;\; (Z \in \mathfrak{g}_{-\alpha}, \; \alpha \in \Phi^+) . $$ {#eq:wint-sections}
Qui $(X + iY)f = Xf + i(Yf)$. Il gruppo agisce con $(af)(g) = f(a^{-1}g)$.

::: theorem thm:wint-borel-weil (Teorema di Borel e Weil) {lean="none: the statement uses holomorphic sections of line bundles on the flag manifold, which Mathlib does not have"}
Se $\lambda$ è dominante, allora $\Gamma(\lambda) \cong V(\lambda)$. Se $\lambda$ non è dominante, allora $\Gamma(\lambda) = 0$.
:::

::: proof
Sia $V = V(\mu)$. Per il @thm:pewe-frobenius ogni applicazione $G$-equivariante da $V$ alle funzioni che soddisfano la prima condizione ha la forma $u \mapsto f_u$, con $f_u(g) = \langle w, g^{-1}u \rangle$ e $w \in V$. La condizione su $T$ dice $tw = e^\lambda(t)w$. Per $X \in \mathfrak{g}$ ottieni $Xf_u(g) = \langle w, -Xg^{-1}u \rangle = \langle Xw, g^{-1}u \rangle$. Quindi $Zf_u(g) = \langle (\sigma Z)w, g^{-1}u \rangle$, poiché il prodotto scalare è antilineare nella prima variabile. I vettori $g^{-1}u$ generano $V$, e $\sigma\mathfrak{g}_{-\alpha} = \mathfrak{g}_\alpha$. Quindi tutte le $f_u$ stanno in $\Gamma(\lambda)$ esattamente quando $w$ ha peso $\lambda$ e $\mathfrak{g}_\alpha w = 0$ per ogni $\alpha \in \Phi^+$.

Sia $w \ne 0$ un tale vettore. Nella dimostrazione della @prop:wint-laplacian possiamo prendere $w$ al posto di $v_\lambda$, quindi $C$ agisce su $w$ come $-(|\lambda + \rho|^2 - |\rho|^2)$. Ma $C$ è il numero $-(|\mu + \rho|^2 - |\rho|^2)$. Quindi $|\lambda + \rho| = |\mu + \rho|$. Il vettore $w$ è annichilito da $E$, quindi nella rappresentazione di $SU(2)$ associata a $\alpha$ ha peso $\lambda(\alpha^\vee) \ge 0$. Quindi $\lambda$ è dominante. Sia $\kappa = \mu - \lambda$. Allora $\kappa \ge 0$, e $|\mu + \rho|^2 = |\lambda + \rho|^2 + 2(\lambda + \rho, \kappa) + |\kappa|^2$. Gli ultimi due termini sono $\ge 0$, quindi $\kappa = 0$. Quindi $\Gamma(\lambda)$ contiene $V(\lambda)$ una volta se $\lambda$ è dominante, e nessun altro $V(\mu)$.

Resta da mostrare che $\Gamma(\lambda)$ non ha altri elementi. Sia $f \in \Gamma(\lambda)$. Per $V = V(\mu)$ la funzione $f_V = d_V\int_G \overline{\chi_V(a)}\,(af) \, da$ sta ancora in $\Gamma(\lambda)$, perché tutte e due le condizioni sono lineari e commutano con l'azione. È la parte di $f$ in $\mathcal{M}(\overline V)$, somma di copie di $V$ rispetto all'azione di $G$ (@thm:pewe-plancherel). Quindi $f_V = 0$ per $\mu \ne \lambda$, e $f$ sta nella copia di $V(\lambda)$ oppure è $0$.
:::

::: example ex:wint-borel-weil (Polinomi)
Sia $G = SU(2)$ e $\lambda = m\frac\alpha2$, quindi $e^\lambda(d(t)) = e^{imt}$. La prima colonna di $g$ è determinata dalla seconda colonna $z \in S^3$, così una funzione su $G$ è una funzione $h(z)$ su $S^3$. La prima condizione è $h(e^{-it}z) = e^{-imt}h(z)$. Lo spazio $\mathfrak{g}_{-\alpha}$ è generato da $F$. Un polinomio $h$ in $z_1, z_2$, senza $\bar z_1, \bar z_2$, è una funzione olomorfa della matrice $g$, anche su $SL(2, \mathbb{C})$. Quindi $Ff(g)$ è la derivata di $h$ lungo $g\exp(sF)$ in $s = 0$. Questa matrice ha la stessa seconda colonna di $g$, quindi $Ff = 0$. I polinomi omogenei di grado $m$ soddisfano tutte e due le condizioni e hanno dimensione $m + 1$. Per il teorema sono tutti $\Gamma(\lambda)$. L'azione $h(a^{-1}z)$ è quella dell'@eq:sutw-action. Quindi $\Gamma(\lambda)$ è lo spazio $V_m$ del Capitolo 6. Per $m < 0$ non esistono questi polinomi, e $\Gamma(\lambda) = 0$.
:::

La prima condizione dice che $f$ è una sezione di un fibrato in linea su $G/T$, come nella Sezione 7.8. La varietà $G/T$ si chiama varietà delle bandiere, perché per $U(n)$ i suoi punti sono le catene $L_1 \subset \dots \subset L_n = \mathbb{C}^n$ di sottospazi con $\dim L_k = k$. Enunciamo senza dimostrazione la forma usuale del teorema (Knapp [@knapp2023], Bröcker e tom Dieck [@broeckertomdieck1985]). La varietà $G/T$ e il fibrato in linea hanno strutture complesse, e la seconda condizione dice che la sezione è olomorfa. Quindi $V(\lambda)$ è lo spazio delle sezioni olomorfe.

::: check chk:wint-laplacian
1. Trova $c_\lambda$ per $SO(3)$ con il prodotto scalare $-\frac12\operatorname{tr}(XY)$ sulle matrici $3 \times 3$, per cui $(\alpha, \alpha) = 1$. Trova anche la molteplicità di ogni autovalore su $L^2(SO(3))$.
2. Quanto vale $\Gamma(0)$?
3. Che cosa cambia nella @prop:wint-laplacian se sul prodotto scalare di $\mathfrak{g}$ si moltiplica per $s > 0$?
:::
