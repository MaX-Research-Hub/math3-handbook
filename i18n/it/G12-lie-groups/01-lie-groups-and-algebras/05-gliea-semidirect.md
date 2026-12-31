---
title: Prodotti semidiretti
source: content/G12-lie-groups/01-lie-groups-and-algebras/05-gliea-semidirect.md
source_hash: "1f712247"
translator: agent
reviewed_by: ""
---

A3 ha costruito il [[semidirect-product|prodotto semidiretto]] di due gruppi astratti. Qui sono nuovi la versione liscia, la sua algebra di Lie e quattro gruppi che ricompaiono in tutto il libro.

Un moto del piano è $x \mapsto Rx + b$ con $R \in O(2)$ e $b \in \mathbb{R}^2$. Prima $x \mapsto R'x + b'$ e poi $x \mapsto Rx + b$ dà $x \mapsto RR'x + (b + Rb')$. Le rotazioni agiscono sulle traslazioni (@fig:gliea-semidirect).

::: definition def:gliea-semidirect (Prodotto semidiretto di gruppi di Lie) {lean="none: Mathlib has the semidirect product of groups, but not of Lie groups"}
Siano $N$ e $H$ gruppi di Lie. Per ogni $h \in H$ sia $\alpha_h$ un automorfismo di $N$, con $\alpha_{hh'} = \alpha_h \circ \alpha_{h'}$, tale che $(h, n) \mapsto \alpha_h(n)$ sia liscia. Il **prodotto semidiretto di gruppi di Lie** $N \rtimes H$ è la varietà $N \times H$ con il prodotto
$$ (n, h)(n', h') = \big( n \, \alpha_h(n'), \, hh' \big) . $$ {#eq:gliea-semidirect}
:::

A3 ha verificato le leggi di gruppo (@thm:sdp-semidirect-group). Il prodotto è liscio, così come $(n, h)^{-1} = (\alpha_{h^{-1}}(n^{-1}), h^{-1})$. Gli elementi $(n, e)$ formano un sottogruppo normale chiuso, gli elementi $(e, h)$ formano un sottogruppo chiuso, e
$$ (e, h)(n, e)(e, h)^{-1} = (\alpha_h(n), e) . $$ {#eq:gliea-conjugation}

::: figure fig:gliea-semidirect {fig=g12-gliea-semidirect width=0.95}
Due moti del piano come coppie $(b, R)$ e il loro prodotto. Una bandiera nell'origine contrassegna l'identità. Il moto $(b, R)$ ruota la bandiera di $R$ e poi sposta il suo piede in $b$. Il prodotto $(b, R)(b', R')$ sposta il piede in $b + Rb'$: la seconda traslazione è ruotata di $R$.
:::

I differenziali $a_h = d(\alpha_h)_e$ sono automorfismi dell'algebra di Lie $\mathfrak{n}$ di $N$, e $a_{hh'} = a_h a_{h'}$. L'applicazione $h \mapsto a_hY$ è liscia: $a_hY$ è il valore del differenziale di $(h, n) \mapsto \alpha_h(n)$ nel vettore $(0, Y)$ in $(h, e)$ (@prop:tgt-global-differential). Quindi $a \colon H \to GL(\mathfrak{n})$ è un omomorfismo di gruppi di Lie. Sia $\delta = da_e \colon \mathfrak{h} \to \mathfrak{gl}(\mathfrak{n})$.

::: proposition prop:gliea-semidirect-algebra (L'algebra di Lie di un prodotto semidiretto) {lean="none: Mathlib has no semidirect product of Lie algebras"}
Ogni $\delta(A)$ è una [[lie-derivation|derivazione]] di $\mathfrak{n}$. L'algebra di Lie di $N \rtimes H$ è $\mathfrak{n} \oplus \mathfrak{h}$ con la parentesi
$$ [(X, A), (Y, B)] = \big( [X, Y] + \delta(A)Y - \delta(B)X, \; [A, B] \big) . $$ {#eq:gliea-semidirect-bracket}
:::

::: proof
Poni $h = \exp(tA)$ in $a_h[X, Y] = [a_hX, a_hY]$. La derivata in $t = 0$ è $\delta(A)[X, Y] = [\delta(A)X, Y] + [X, \delta(A)Y]$. Quindi $\delta(A)$ è una derivazione.

Le inclusioni $n \mapsto (n, e)$ e $h \mapsto (e, h)$ sono omomorfismi. Quindi la formula vale se $A = B = 0$ oppure $X = Y = 0$. Resta da mostrare che $[(0, A), (Y, 0)] = (\delta(A)Y, 0)$.

Calcoliamo i campi invarianti a sinistra in $(n, h)$. Poiché $(n, h)(e, \exp tA) = (n, h\exp tA)$, il campo di $(0, A)$ è $(0, A^L)$. Poiché $(n, h)(\exp tY, e) = (n\alpha_h(\exp tY), h)$, il campo di $(Y, 0)$ è $\big( (a_hY)^L(n), 0 \big)$. Scegli una base $Y_i$ di $\mathfrak{n}$ e scrivi $a_hY = \sum_i c_i(h) Y_i$. Allora il secondo campo è $\sum_i c_i(h) W_i$, dove $W_i$ è il campo $(Y_i^L(n), 0)$. Il campo $(0, A^L)$ e i $W_i$ agiscono su fattori diversi, quindi la loro parentesi è $0$ per l'@eq:vff-bracket-coordinates. Per la parte 3 del @thm:vff-bracket-jacobi la parentesi di $(0, A^L)$ e $\sum_i c_iW_i$ è $\sum_i (A^Lc_i) W_i$. In $(e, e)$ questa vale
$$ \sum_i \frac{d}{dt}\Big|_{t=0} c_i(\exp tA) \, Y_i = \frac{d}{dt}\Big|_{t=0} a_{\exp tA}Y = \delta(A)Y . $$
:::

Se $N$ è uno spazio vettoriale $V$ e $H$ agisce con un omomorfismo $H \to GL(V)$, allora $\alpha_h$ è lineare, $\mathfrak{n} = V$ ha parentesi $0$, e $\delta(A)$ è l'azione di $A$ su $V$.

## Quattro gruppi

**Moti di $\mathbb{R}^n$.** $E(n) = \mathbb{R}^n \rtimes O(n)$ ha dimensione $n + n(n-1)/2$. È il gruppo di tutte le applicazioni di $\mathbb{R}^n$ che conservano le distanze: un'applicazione di questo tipo con $f(0) = 0$ conserva i prodotti scalari, quindi manda $\sum x_ie_i$ in $\sum x_if(e_i)$ e è ortogonale. Per $n = 2$ siano $P_1, P_2$ le traslazioni e $\Theta$ il generatore delle rotazioni. Allora $[\Theta, P_1] = P_2$, $[\Theta, P_2] = -P_1$ e $[P_1, P_2] = 0$.

**Le applicazioni $x \mapsto ax + b$ con $a > 0$.** Questo è $\mathbb{R} \rtimes \mathbb{R}_{>0}$, dove $a$ agisce su $\mathbb{R}$ come moltiplicazione per $a$. Scrivi $(a, b)$ con la scala prima, come in G4, dove $(a, b)$ è la matrice $\begin{pmatrix} a & b \\ 0 & 1 \end{pmatrix}$. L'algebra di Lie ha base $v_1$ (scala) e $v_2$ (traslazione) con $[v_1, v_2] = v_2$. La @fig:gliea-axb mostra i suoi campi.

::: figure fig:gliea-axb {fig=g12-gliea-axb width=1.0}
Il gruppo delle applicazioni $ax + b$ come semipiano $a > 0$, con $b$ a destra e $a$ verso l'alto. (a) I campi invarianti a sinistra $v_1^L = a \, \partial_a$ e $v_2^L = a \, \partial_b$ hanno lunghezze che crescono con $a$. (b) I campi invarianti a destra sono $v_1^R = a \, \partial_a + b \, \partial_b$ e $v_2^R = \partial_b$. In $e = (1, 0)$, il punto contrassegnato, le due coppie coincidono.
:::

**Il gruppo di Poincaré.** Sia $\mathbb{R}^{1,3}$ $\mathbb{R}^4$ con la forma $I_{1,3}$ e le coordinate $x_0$ (tempo), $x_1, x_2, x_3$. Il **gruppo di Poincaré** è $\mathbb{R}^{1,3} \rtimes O(1, 3)$, di dimensione $4 + 6 = 10$. Alcuni libri usano questo nome per la sua componente dell'identità.

**Il gruppo di Heisenberg.** Il **gruppo di Heisenberg** $\mathrm{Heis}$ è $\mathbb{R}^3$ con
$$ (x, y, z)(x', y', z') = (x + x', \, y + y', \, z + z' + xy') , $$ {#eq:gliea-heisenberg}
che è il prodotto delle matrici $\begin{pmatrix} 1 & x & z \\ 0 & 1 & y \\ 0 & 0 & 1 \end{pmatrix}$. È $\mathbb{R}^2 \rtimes \mathbb{R}$, dove $x$ agisce con $\alpha_x(y, z) = (y, z + xy)$. La sua algebra di Lie è $\mathfrak{n}_3$ di A9 (@def:lalg-heisenberg), con $[x, y] = z$ per i tre vettori di base.

::: example ex:gliea-poincare (Un boost e una traslazione)
Siano $P_0, \dots, P_3$ le traslazioni lungo gli assi di $\mathbb{R}^{1,3}$. Il boost $B_s$ ha $\cosh s$ sulla diagonale e $\sinh s$ fuori dalla diagonale nelle coordinate $x_0, x_1$. Il suo generatore $K_1$ manda $e_0$ in $e_1$ e $e_1$ in $e_0$. Quindi l'@eq:gliea-semidirect-bracket dà
$$ [K_1, P_1] = P_0 , \qquad [K_1, P_0] = P_1 . $$
Sia $T_c$ la traslazione di $c$. Nel gruppo, l'@eq:gliea-conjugation dà $B_sT_{e_1}B_s^{-1} = T_c$ con $c = (\sinh s, \cosh s, 0, 0)$. Il boost trasforma una traslazione nello spazio in una con una componente temporale. In fisica $P_1$ rappresenta la quantità di moto lungo $x_1$ e $P_0$ l'energia. Quindi la parentesi di un boost con la quantità di moto dà l'energia.
:::

::: check chk:gliea-semidirect
1. Trova $(b, R)^{-1}$ in $E(n)$.
2. Per quali azioni $\alpha$ il prodotto semidiretto $N \rtimes H$ è il prodotto diretto $N \times H$ dei gruppi, con l'identità come isomorfismo?
3. Usa l'@eq:gliea-semidirect-bracket per calcolare $[(b, A), (b', A')]$ nell'algebra di Lie di $E(n)$.
:::
