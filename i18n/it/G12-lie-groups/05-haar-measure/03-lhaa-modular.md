---
title: La funzione modulare
source: content/G12-lie-groups/05-haar-measure/03-lhaa-modular.md
source_hash: "591f891b"
translator: agent
reviewed_by: ""
---

Sia $g \in G$. La misura $A \mapsto \mu_G(Ag)$ è invariante a sinistra, perché $(hA)g = h(Ag)$. È una misura di Haar a sinistra. Per il @thm:lhaa-haar è un multiplo positivo di $\mu_G$, e il fattore non dipende dalla scelta di $\mu_G$.

::: definition def:lhaa-modular (Funzione modulare)
La **funzione modulare** di un gruppo di Lie $G$ è la funzione $\Delta_G \colon G \to (0, \infty)$ tale che
$$ \mu_G(Ag) = \Delta_G(g) \, \mu_G(A) $$ {#eq:lhaa-modular}
per ogni insieme di Borel $A$. Il gruppo $G$ è **unimodulare** se $\Delta_G = 1$, cioè se $\mu_G$ è anche una misura di Haar a destra.
:::

::: lean def:lhaa-modular
:::

Per la funzione indicatrice di $A$ si ha $1_A(xg^{-1}) = 1_{Ag}(x)$. Quindi per ogni funzione di Borel $f \ge 0$
$$ \int_G f(xg) \, d\mu_G(x) = \Delta_G(g)^{-1} \int_G f(x) \, d\mu_G(x) . $$ {#eq:lhaa-right-translate}

::: proposition prop:lhaa-modular (La funzione modulare e la rappresentazione aggiunta) {lean="none: the statement uses the adjoint representation of a Lie group, which Mathlib does not have"}
Sia $G$ un gruppo di Lie.

1. $\Delta_G$ è un omomorfismo liscio, e $\Delta_G(g) = |\det\operatorname{Ad}(g^{-1})|$.
2. Per ogni funzione di Borel $f \ge 0$,
$$ \int_G f(x^{-1}) \, d\mu_G(x) = \int_G f(x)\Delta_G(x)^{-1} \, d\mu_G(x) . $$ {#eq:lhaa-inversion}
Questo integrale dà una misura di Haar a destra su $G$, e ogni misura di Haar a destra ne è un multiplo.
3. Se $K$ è un sottogruppo compatto di $G$, allora $\Delta_G = 1$ su $K$.
:::

::: proof
1\. Sia $\omega$ una $n$-forma invariante a sinistra, $\omega \ne 0$, e $\mu_G = |\omega|$. La forma $R_g^*\omega$ è anch'essa invariante a sinistra, perché $R_g$ commuta con le traslazioni a sinistra. Quindi è un multiplo di $\omega$, e calcoliamo il fattore in $e$. Per $X_1, \dots, X_n \in \mathfrak{g}$
$$ (R_g^*\omega)_e(X_1, \dots, X_n) = \omega_g(dR_gX_1, \dots, dR_gX_n) = \omega_e(\operatorname{Ad}(g^{-1})X_1, \dots, \operatorname{Ad}(g^{-1})X_n) , $$
perché $\omega_g = (L_{g^{-1}})^*\omega_e$ e $dL_{g^{-1}}dR_g = \operatorname{Ad}(g^{-1})$ su $\mathfrak{g}$. Quindi $R_g^*\omega = \det\operatorname{Ad}(g^{-1}) \, \omega$. La parte 2 del @lem:lhaa-density dà la formula. $\operatorname{Ad}$ è un omomorfismo liscio per il @thm:gliea-ad, e il determinante non è $0$. Quindi $\Delta_G$ è liscio ed è un omomorfismo nel gruppo commutativo $(0, \infty)$.

2\. Sia $\lambda(A) = \int_A \Delta_G^{-1} \, d\mu_G$. È invariante a destra:
$$ \lambda(Ag) = \int_G 1_A(xg^{-1})\Delta_G(x)^{-1} \, d\mu_G(x) = \Delta_G(g)^{-1} \int_G (1_A\Delta_G^{-1})(xg^{-1}) \, d\mu_G(x) = \lambda(A) . $$
L'ultimo passaggio è l'@eq:lhaa-right-translate per $g^{-1}$. La misura $\mu'(A) = \mu_G(A^{-1})$ è anch'essa invariante a destra, poiché $(Ag)^{-1} = g^{-1}A^{-1}$. L'inversione scambia le misure di Haar a sinistra e a destra. Quindi le misure di Haar a destra sono uniche a meno di un fattore per il @thm:lhaa-haar, e $\mu' = c\lambda$. Per determinare $c$, sia $\varepsilon > 0$ e scegli un intorno compatto $A = A^{-1}$ di $e$ con $|\Delta_G^{-1} - 1| \le \varepsilon$ su $A$. Allora $\mu'(A) = \mu_G(A) > 0$ e $|\lambda(A) - \mu_G(A)| \le \varepsilon\mu_G(A)$, quindi $|1/c - 1| \le \varepsilon$. Poiché $\varepsilon$ è arbitrario, $c = 1$.

3\. $\Delta_G(K)$ è un sottogruppo compatto di $(0, \infty)$. Se contenesse un $t \ne 1$, conterrebbe tutte le potenze di $t$, e queste diventano grandi quanto vuoi e vicine a $0$ quanto vuoi. Quindi è $\{1\}$.
:::

Quindi l'inversione trasforma $\mu_G$ nella misura $\Delta_G^{-1}\mu_G$. In un gruppo unimodulare i cambi di variabile $x \to gx$, $xg$ e $x^{-1}$ conservano tutti l'integrale.

::: example ex:lhaa-axb-modular (Un rettangolo e le sue traslazioni)
Nel gruppo delle applicazioni $ax + b$ la matrice di $\operatorname{Ad}(a, b)$ ha determinante $a$ (@ex:gliea-ad-affine). Quindi $\Delta_G(a, b) = 1/a$, e $\Delta_G^{-1} \cdot \frac{da \, db}{a^2} = \frac{da \, db}{a}$, che è coerente con l'@ex:lhaa-axb. Sia $Q$ il rettangolo $1 \le a \le 2$, $0 \le b \le 1$ e $g = (2, 1)$. La traslazione a sinistra $gQ$ è il rettangolo $2 \le a \le 4$, $1 \le b \le 3$, di nuovo con misura a sinistra $\frac12$. La traslazione a destra $Qg$ è formata dai punti $(2a, a + b)$, un parallelogramma con vertici $(2, 1)$, $(4, 2)$, $(4, 3)$, $(2, 2)$. La sua misura a sinistra è $\int_2^4 a^{-2} \, da = \frac14$, che è $\Delta_G(2, 1) \cdot \frac12$ (@fig:lhaa-modular).
:::

::: figure fig:lhaa-modular {fig=g12-lhaa-modular width=0.9}
Il rettangolo $Q$ nel semipiano delle applicazioni $ax + b$, la sua traslazione a sinistra $gQ$ e la sua traslazione a destra $Qg$ per $g = (2, 1)$. Le misure di Haar a sinistra sono $\frac12$, $\frac12$ e $\frac14$.
:::

## Gruppi unimodulari

I gruppi commutativi sono unimodulari, perché le traslazioni a sinistra e a destra coincidono.

::: proposition prop:lhaa-unimodular (Quattro classi di gruppi unimodulari)
Un gruppo di Lie $G$ è unimodulare in ognuno di questi casi:

1. $G$ è compatto.
2. L'algebra di Lie $\mathfrak{g}$ è [[semisimple-lie-algebra|semisemplice]]. $G$ può avere un numero qualsiasi di componenti.
3. $G$ è connesso e $\mathfrak{g}$ è [[nilpotent-lie-algebra|nilpotente]].
4. $G$ è discreto.
:::

::: proof
1\. Questa è la parte 3 della @prop:lhaa-modular con $K = G$.

2\. Sia $g \in G$. L'applicazione $\operatorname{Ad}(g)$ è un automorfismo di $\mathfrak{g}$ per il @thm:gliea-ad, quindi conserva la [[killing-form|forma di Killing]] $\kappa$ per la @prop:kill-iso. Sia $B$ la matrice di $\kappa$ e $M$ la matrice di $\operatorname{Ad}(g)$ in una base. Allora $M^{\mathsf{T}}BM = B$, e $\det B \ne 0$ per il @thm:kill-cartan-semisimple. Quindi $(\det M)^2 = 1$.

3\. Ogni $\operatorname{ad} X$ è un'applicazione nilpotente, quindi la sua traccia è $0$. Per l'@eq:gliea-ad-exp $\det\operatorname{Ad}(\exp X) = \det e^{\operatorname{ad} X} = e^{\operatorname{tr}\operatorname{ad} X} = 1$. Gli elementi $\exp X$ generano il gruppo connesso $G$ (@lem:lgp-generated), e $\Delta_G$ è un omomorfismo.

4\. Il numero di elementi di un insieme è invariante da tutte e due le parti.
:::

::: lean prop:lhaa-unimodular
:::

Nella parte 2 il determinante di $\operatorname{Ad}(g)$ può essere $-1$, come per una riflessione $g$ in $O(4)$. Il caso 3 è falso senza la parola «connesso». Sia $G$ il gruppo delle applicazioni $x \mapsto 2^kx + b$ con $k \in \mathbb{Z}$ e $b \in \mathbb{R}$. La sua algebra di Lie è $\mathbb{R}$, che è commutativa. L'applicazione $\operatorname{Ad}(2^k, b)$ è la moltiplicazione per $2^k$, quindi $\Delta_G(2^k, b) = 2^{-k}$.

::: pitfall pit:lhaa-subgroup
Un sottogruppo chiuso di un gruppo unimodulare non è per forza unimodulare. Le matrici $\begin{pmatrix} a & b \\ 0 & 1/a \end{pmatrix}$ con $a > 0$ formano un sottogruppo chiuso del gruppo unimodulare $SL(2, \mathbb{R})$. Agiscono con $x \mapsto a^2x + ab$, quindi questo sottogruppo è isomorfo al gruppo delle applicazioni $ax + b$. Il termine «unimodulare» per una matrice con determinante $\pm 1$ ha un altro significato.
:::

::: check chk:lhaa-modular
1. Sia $\mu_G(A) = 3$ e $\Delta_G(g) = 2$. Calcola $\mu_G(gA)$, $\mu_G(Ag)$ e $\mu_G(Ag^{-1})$.
2. Sia $G$ connesso. Dimostra che $G$ è unimodulare esattamente quando $\operatorname{tr}\operatorname{ad} X = 0$ per ogni $X \in \mathfrak{g}$.
3. Perché $SL(n, \mathbb{R})$ è unimodulare? E perché $GL(n, \mathbb{R})$?
:::
