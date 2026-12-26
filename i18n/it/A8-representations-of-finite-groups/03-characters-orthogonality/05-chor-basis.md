---
title: I caratteri irriducibili formano una base
source: content/A8-representations-of-finite-groups/03-characters-orthogonality/05-chor-basis.md
source_hash: "0d3ad8d6"
translator: agent
reviewed_by: ""
---

I caratteri irriducibili sono ortonormali in $\mathcal{C}(G)$, quindi sono linearmente indipendenti, e ce ne sono al più $r$, dove $r$ è il numero delle classi. Per $S_3$ e $S_4$ abbiamo trovato esattamente $3$ e $5$. Questa sezione mostra che ciò accade sempre.

::: theorem thm:chor-basis (I caratteri irriducibili formano una base) {lean="none: the proof needs that the irreducible characters form a basis of the class functions, which Mathlib does not have, and is left to a later pass"}
I caratteri irriducibili di $G$ formano una base ortonormale di $\mathcal{C}(G)$.
:::

::: proof
Per il @thm:chor-orthogonality, caratteri irriducibili distinti sono ortogonali e hanno norma $1$. Quindi sono linearmente indipendenti: se $\sum_\chi c_\chi\chi = 0$, il prodotto scalare con $\psi$ dà $c_\psi = 0$. Resta da contarli. Per il @thm:rgal-modules, le rappresentazioni irriducibili di $G$ sono i $\mathbb{C}[G]$-moduli semplici, e l'equivalenza è l'isomorfismo di moduli. Per il @cor:chor-determines e l'osservazione dopo la @def:chor-character, due rappresentazioni irriducibili sono equivalenti esattamente quando hanno lo stesso carattere. Quindi $|\operatorname{Irr}(G)|$ è il numero dei $\mathbb{C}[G]$-moduli semplici a meno di isomorfismo. Per il @thm:artw-sum-of-squares, $\mathbb{C}[G] \cong M_{n_1}(\mathbb{C}) \times \dots \times M_{n_r}(\mathbb{C})$, dove $r$ è il numero delle classi. Per il @thm:artw-artin-wedderburn, questo $r$ è anche il numero dei moduli semplici. Quindi $|\operatorname{Irr}(G)| = r = \dim \mathcal{C}(G)$, e $r$ vettori indipendenti in uno spazio di dimensione $r$ formano una base.
:::

La conta è l'unico passaggio che richiede A6. L'@exr:chor-basis-fourier dimostra il teorema con i caratteri e il lemma di Schur, senza usare la struttura di $\mathbb{C}[G]$. La @fig:chor-class-functions mostra il teorema per $S_3$. Moltiplichiamo il valore su ogni classe $C$ per $\sqrt{|C|/|G|}$. Allora il prodotto scalare della @def:chor-inner-product diventa il prodotto standard di $\mathbb{C}^3$, e i tre caratteri irriducibili diventano tre vettori ortonormali.

::: figure fig:chor-class-functions {fig=a8-chor-class-functions width=0.8}
Le funzioni di classe di $S_3$ come vettori in $\mathbb{R}^3$, con il valore su ogni classe $C$ moltiplicato per $\sqrt{|C|/6}$. I tre caratteri irriducibili diventano $(0.408, 0.707, 0.577)$, $(0.408, -0.707, 0.577)$ e $(0.816, 0, -0.577)$. Sono tre vettori ortonormali, quindi formano una base.
:::

::: corollary cor:chor-sum-squares (Conteggio dei caratteri irriducibili) {lean="none: the proof needs that the irreducible characters form a basis of the class functions, which Mathlib does not have, and is left to a later pass"}
Il numero dei caratteri irriducibili di $G$ è il numero delle classi di coniugio di $G$, e $|G| = \sum_{\chi \in \operatorname{Irr}(G)}\chi(1)^2$.
:::

::: proof
La prima affermazione è la conta nella dimostrazione del @thm:chor-basis, e la seconda è il @cor:chor-regular.
:::

Ecco la forma del @thm:artw-sum-of-squares che A6 aveva promesso: gli $n_i$ lì sono i gradi $\chi(1)$. La @fig:chor-sum-squares lo mostra per $S_4$. Qui il corollario da solo determina i gradi. Ci sono $5$ classi, quindi $24$ deve essere una somma di cinque quadrati, uno dei quali è l'$1$ del carattere banale. Una breve ricerca mostra che $1 + 1 + 4 + 9 + 9$ è l'unica somma di questo tipo.

::: figure fig:chor-sum-squares {fig=a8-chor-sum-squares width=0.9}
I gradi dei caratteri irriducibili di $S_4$ come quadrati di lato $1, 1, 2, 3$ e $3$. Le loro aree $1 + 1 + 4 + 9 + 9$ riempiono un rettangolo $4 \times 6$ di $24$ caselle unitarie, una casella per ogni elemento di $S_4$.
:::

## Inversione di Fourier

Sia $f: G \to \mathbb{C}$ una funzione qualsiasi, non necessariamente una funzione di classe. Per una rappresentazione $\rho$, poniamo $\hat{f}(\rho) = \sum_{g}f(g)\rho(g)$, una matrice della stessa dimensione di $\rho(g)$. Per ogni classe di rappresentazioni irriducibili ne scegliamo una, $\rho$, di grado $d_\rho$. Per $G = C_n$ tutte le $\rho$ hanno grado $1$, e $\hat f$ è la [[discrete-fourier-transform|trasformata di Fourier discreta]].

::: theorem thm:chor-fourier-inversion (Inversione di Fourier e Plancherel) {lean="none: the proof needs that the irreducible characters form a basis of the class functions, which Mathlib does not have, and is left to a later pass"}
Siano $f, h: G \to \mathbb{C}$, e poniamo $h^{*}(g) = \overline{h(g^{-1})}$. Allora
$$ f(g) = \frac{1}{|G|}\sum_{\rho}d_\rho\operatorname{tr}\bigl(\rho(g^{-1})\hat{f}(\rho)\bigr), $$
$$ \sum_{g \in G}f(g)\overline{h(g)} = \frac{1}{|G|}\sum_{\rho}d_\rho\operatorname{tr}\bigl(\hat{f}(\rho)\widehat{h^{*}}(\rho)\bigr), $$
con una sola $\rho$ per ogni classe di rappresentazioni irriducibili.
:::

::: proof
Entrambi i membri della prima formula sono lineari in $f$, quindi basta prendere $f = \delta_x$, con valore $1$ in $x$ e $0$ altrove. Allora $\hat{f}(\rho) = \rho(x)$, e il secondo membro è $\frac{1}{|G|}\sum_\rho d_\rho\chi_\rho(g^{-1}x)$. Per il @cor:chor-regular questo è $\frac{1}{|G|}\chi_{\mathrm{reg}}(g^{-1}x)$, che vale $1$ quando $g = x$ e $0$ altrimenti, cioè $\delta_x(g)$.

Per la seconda formula, poniamo $(f * k)(x) = \sum_y f(y)k(y^{-1}x)$. Ponendo $x = yz$ si ha $\widehat{f * k}(\rho) = \sum_{y, z}f(y)k(z)\rho(y)\rho(z) = \hat{f}(\rho)\hat{k}(\rho)$. Applichiamo la prima formula a $f * h^{*}$ in $g = 1$. Il primo membro è $(f * h^{*})(1) = \sum_y f(y)h^{*}(y^{-1}) = \sum_y f(y)\overline{h(y)}$.
:::

Quando $\rho$ è unitaria (@exr:chor-basic-proof), $\widehat{h^{*}}(\rho)$ è la trasposta coniugata di $\hat{h}(\rho)$. Le funzioni di classe sono le $f$ per cui $\hat{f}(\rho)$ è scalare per ogni $\rho$, e per queste le formule danno lo sviluppo nella base $\operatorname{Irr}(G)$ (@exr:chor-fourier-proof).

Come esempio, sia $f$ la funzione su $S_3$ che vale $1$ in $1$ e nella rotazione $r$, e $0$ altrove, e usiamo le matrici intere della @sec:rgal-opening per il piano. Allora $\hat{f}(1) = 2$, $\hat{f}(\operatorname{sgn}) = 2$, e
$$ \hat{f}(\chi) = I + r = \begin{pmatrix} 1 & -1 \\ 1 & 0 \end{pmatrix}. $$
In $g = r$, $\operatorname{tr}(r^{-1}(I + r)) = \operatorname{tr}(r^2 + I) = -1 + 2 = 1$, e la formula dà $\frac{1}{6}(2 + 2 + 2 \cdot 1) = 1 = f(r)$. In $g = r^2$ dà $\frac{1}{6}(2 + 2 + 2\operatorname{tr}(r + r^2)) = \frac{1}{6}(4 - 4) = 0$. La @fig:chor-fourier mostra la funzione e i suoi coefficienti. Per Plancherel con $h = f$, $\widehat{f^{*}}(\chi) = I + r^2$ e $\operatorname{tr}((I + r)(I + r^2)) = \operatorname{tr}(2I + r + r^2) = 2$, quindi il secondo membro è $\frac{1}{6}(4 + 4 + 2 \cdot 2) = 2$, il numero degli elementi dove $f = 1$.

::: figure fig:chor-fourier {fig=a8-chor-fourier width=0.95}
A sinistra: la funzione $f$ su $S_3$ con valore $1$ su $1$ e $r$, disegnata sui sei elementi con due di essi riempiti. A destra: i suoi coefficienti di Fourier, i numeri $\hat{f}(1) = 2$ e $\hat{f}(\operatorname{sgn}) = 2$ e la matrice $\hat{f}(\chi) = I + r$, di tipo $2 \times 2$. I pesi $d_\rho = 1, 1, 2$ della formula di inversione sono riportati sotto.
:::

::: check chk:chor-basis
1. Quanti caratteri irriducibili ha $D_4$, e di quali gradi?
2. Una funzione di classe $\varphi$ soddisfa $\langle \varphi, \chi \rangle = 0$ per ogni $\chi \in \operatorname{Irr}(G)$. Quanto vale $\varphi$?
3. Per $f = \delta_1$, quanto vale $\hat{f}(\rho)$, e che cosa dice la formula di inversione in $g = 1$?
:::
