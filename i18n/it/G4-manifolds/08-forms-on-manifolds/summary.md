---
title: Riepilogo
source: content/G4-manifolds/08-forms-on-manifolds/summary.md
source_hash: "621489d7"
translator: agent
reviewed_by: ""
---

- Un $k$-tensore alternato su uno spazio vettoriale cambia segno quando si scambiano due argomenti (@def:dfm-alternating-tensor). Il prodotto esterno di covettori è il determinante dei loro valori @eq:dfm-wedge-det. I prodotti esterni $dx^{i_1} \wedge \dots \wedge dx^{i_k}$ con $i_1 < \dots < i_k$ formano una base di $\Lambda^k(V^*)$, di dimensione $\binom{n}{k}$ (@prop:dfm-wedge-basis). Il prodotto interno $i_v$ mette $v$ nella prima posizione (@def:dfm-interior-product) ed è un'antiderivazione (@eq:dfm-interior-antiderivation).
- Una $k$-forma su una varietà $M$ è una sezione liscia di $\Lambda^kT^*M$ (@def:dfm-k-form). In una carta è $\sum_I \omega_I \, dx^I$ e le sue componenti si trasformano secondo l'@eq:dfm-basis-change. La forma d'area di $S^2$ è $\omega_p(v, w) = \det(p, v, w)$, che in coordinate sferiche è $\sin\varphi \, d\varphi \wedge d\theta$. Le forme esistono anche su $T^2$, $\mathbb{R}P^2$ e $SO(3)$.
- Con un'applicazione liscia $F$ le forme hanno un pullback (@def:dfm-pullback). Il pullback è lineare e commuta con il prodotto esterno. Per un'applicazione tra varietà di dimensione $n$ moltiplica una forma di grado massimo per il determinante jacobiano (@prop:dfm-top-pullback). Il pullback della forma d'area di $S^2$ con l'applicazione di Hopf è $-4(dx_1 \wedge dy_1 + dx_2 \wedge dy_2)$ su $S^3$ (@ex:dfm-hopf-pullback).
- Esiste una sola derivata esterna $d \colon \Omega^k(M) \to \Omega^{k+1}(M)$ che estende $f \mapsto df$, soddisfa la regola del prodotto con il segno $(-1)^k$ e ha $d(df) = 0$ (@thm:dfm-exterior-derivative). Si ha $d \circ d = 0$ (@thm:dfm-dd-zero) e $d$ commuta con i pullback (@thm:dfm-pullback-d). Su $\mathbb{R}^3$ dà gradiente, rotore e divergenza (@prop:dfm-grad-curl-div) e sulle $1$-forme ha la formula invariante @eq:dfm-invariant-formula.
- La derivata di Lie delle forme soddisfa la formula di Cartan $\mathcal{L}_X = d \, i_X + i_X \, d$ (@thm:dfm-cartan) e commuta con $d$. Le rotazioni di $S^2$ conservano la forma d'area, mentre il flusso del gradiente dell'altezza ha $\mathcal{L}_Y \omega = -2z \, \omega$. Su $\mathbb{R}^n$ si ha $\mathcal{L}_X \mathrm{vol} = (\operatorname{div} X) \, \mathrm{vol}$ (@prop:dfm-divergence-free).
- Una forma è chiusa se $d\omega = 0$ ed esatta se $\omega = d\eta$ (@def:dfm-closed, @def:dfm-exact). Le forme esatte sono chiuse. Ogni $1$-forma su $S^1$ è della forma $c \, d\theta + df$ e $d\theta$ non è esatta (@prop:dfm-angle-form). La forma d'area di $S^2$ è chiusa e il suo pullback con l'applicazione di Hopf è esatto su $S^3$ (@prop:dfm-area-form-closed). Su un aperto stellato di $\mathbb{R}^n$ ogni forma chiusa è esatta.
- I campi elettrico e magnetico formano una $2$-forma $F$ su $\mathbb{R}^4$. Le equazioni di Maxwell sono $dF = 0$ (@prop:dfm-maxwell) e $d{\star}F = j$, e $dj = 0$ è la conservazione della carica. Su $\mathbb{R}^4$ si ha $F = dA$ per un potenziale $A$, unico a meno di $A \mapsto A + df$.
- La $1$-forma tautologica $\lambda = \sum_i p_i \, dq^i$ su $T^*M$ non richiede scelte (@def:dfm-tautological-form). La forma $-d\lambda = \sum_i dq^i \wedge dp_i$ è simplettica, chiusa e non degenere (@def:dfm-symplectic-form, @thm:dfm-symplectic-canonical).
- Il campo vettoriale hamiltoniano $X_H$ soddisfa $i_{X_H} \omega = dH$ (@def:dfm-hamiltonian-field). Il suo flusso conserva $H$, $\omega$ e il volume $\omega^n$ (@thm:dfm-hamiltonian-flow). Il pendolo su $T^*S^1$ e le rotazioni di $S^2$ ne sono esempi.
- Al computer, le forme a coefficienti polinomiali sono applicazioni da insiemi di indici a polinomi, con il prodotto esterno e il pullback (@alg:dfm-exterior-algebra), e con $d$, $i_X$ e $\mathcal{L}_X$ (@alg:dfm-d).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\Lambda^k(V^*)$ | lo spazio vettoriale dei $k$-tensori alternati su uno spazio vettoriale $V$ | @sec:dfm-alternating |
| $\alpha \wedge \beta$ | il prodotto esterno di due tensori alternati o di due forme | @sec:dfm-alternating |
| $i_v$ | il prodotto interno con un vettore tangente $v$ o con un campo vettoriale | @sec:dfm-alternating |
| $\Lambda^kT^*M$ | il fibrato dei $k$-tensori alternati sugli spazi tangenti di $M$ | @sec:dfm-forms |
| $\Omega^k(M)$ | lo spazio vettoriale delle $k$-forme lisce su una varietà $M$ | @sec:dfm-forms |
| $F^*\omega$ | il pullback di una forma $\omega$ mediante un'applicazione liscia $F$ | @sec:dfm-pullback |
| $d\omega$ | la derivata esterna di una forma $\omega$ | @sec:dfm-exterior-derivative |
| $\mathcal{L}_X$ | la derivata di Lie lungo un campo vettoriale $X$ | @sec:dfm-cartan |
| $\star F$ | la stella di Hodge rispetto alla metrica di Minkowski, applicata a una $2$-forma $F$ su $\mathbb{R}^4$ | @sec:dfm-maxwell |
| $\lambda$ | la forma tautologica su un fibrato cotangente | @sec:dfm-symplectic |
| $X_H$ | il campo vettoriale hamiltoniano di una funzione $H$ | @sec:dfm-symplectic |
