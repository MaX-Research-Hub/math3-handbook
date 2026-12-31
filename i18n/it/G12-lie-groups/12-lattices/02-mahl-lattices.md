---
title: Reticoli
source: content/G12-lie-groups/12-lattices/02-mahl-lattices.md
source_hash: "a7a18e1b"
translator: agent
reviewed_by: ""
---

Sia $\Gamma$ un sottogruppo discreto di un gruppo di Lie $G$. È chiuso. Infatti se gli elementi di $\Gamma$ convergono in $G$, i quozienti di elementi successivi tendono a $e$, quindi da un certo punto in poi sono $e$. La misura di conteggio è una misura di Haar a sinistra e a destra su $\Gamma$, quindi $\Delta_\Gamma = 1$. Per il @thm:lhaa-quotient-measure lo spazio $G/\Gamma$ ha una misura di Radon invariante diversa da $0$ esattamente quando $\Delta_G = 1$ su $\Gamma$.

::: definition def:mahl-lattice (Reticolo in un gruppo di Lie)
Un sottogruppo discreto $\Gamma$ di un gruppo di Lie $G$ è un **reticolo in $G$** se $G/\Gamma$ ha una misura di Radon $G$-invariante $\lambda$ con $0 < \lambda(G/\Gamma) < \infty$. Il reticolo è *cocompatto* se $G/\Gamma$ è compatto.
:::

::: lean def:mahl-lattice
:::

A parole, un [[lattice-in-lie-group|reticolo in un gruppo di Lie]] è un sottogruppo discreto il cui quoziente ha volume finito.

::: proposition prop:mahl-unimodular (Un gruppo con un reticolo è unimodulare) {lean="none: Mathlib has the modular function, but not this result for groups with a lattice"}
Se $G$ ha un reticolo, allora $\Delta_G = 1$.
:::

::: proof
Sia $\Gamma$ un reticolo con la misura $\lambda$. Allora $\Delta_G = 1$ su $\Gamma$, quindi $D(g\Gamma) = \Delta_G(g)$ è una funzione continua su $G/\Gamma$. Supponi che $c = \Delta_G(h) > 1$ per un $h \in G$. Per $k \in \mathbb{Z}$ poni $E_k = \{ x \in G/\Gamma : c^k \le D(x) < c^{k + 1} \}$. Questi insiemi sono disgiunti e ricoprono $G/\Gamma$. Poiché $D(hx) = c\,D(x)$, si ha $hE_k = E_{k + 1}$ e tutti gli $E_k$ hanno la stessa misura. Poiché $\lambda(G/\Gamma)$ è finita, questa misura è $0$. Allora $\lambda(G/\Gamma) = 0$, e questa è una contraddizione.
:::

Sia ora $G$ unimodulare con una misura di Haar $\mu_G$. Per un sottogruppo discreto $\Gamma$ fissiamo il fattore di $\lambda$ con la formula di Weil, l'@eq:lhaa-weil, con la misura di conteggio su $\Gamma$. Per ogni funzione di Borel $f \ge 0$ su $G$
$$ \int_G f \, d\mu_G = \int_{G/\Gamma} \Big( \sum_{\gamma \in \Gamma} f(g\gamma) \Big) d\lambda(g\Gamma) . $$ {#eq:mahl-unfold}
Il numero $\operatorname{covol}(\Gamma) = \lambda(G/\Gamma) \in (0, \infty]$ è il **covolume di un sottogruppo discreto** $\Gamma$. Dipende dalla scelta di $\mu_G$. Il sottogruppo $\Gamma$ è un reticolo esattamente quando il suo covolume è finito.

::: lemma lem:mahl-count (Volume di un insieme di rappresentanti) {lean="none: the proof is long and is left to a later pass"}
Sia $\Gamma$ un sottogruppo discreto di un gruppo di Lie unimodulare $G$ e sia $F \subseteq G$ un insieme di Borel.

1. $\mu_G(F) = \int_{G/\Gamma} n_F \, d\lambda$, dove $n_F(g\Gamma)$ è il numero di elementi in $g\Gamma \cap F$.
2. Se $F$ incontra ogni classe laterale $g\Gamma$, allora $\operatorname{covol}(\Gamma) \le \mu_G(F)$.
3. Se $F$ incontra quasi ogni classe laterale in esattamente $m$ punti, allora $\operatorname{covol}(\Gamma) = \mu_G(F)/m$.
:::

::: proof
La parte 1 è l'@eq:mahl-unfold con $f = \mathbf{1}_F$. Nella parte 2 si ha $n_F \ge 1$ dappertutto, e nella parte 3 $n_F = m$ quasi dappertutto.
:::

::: example ex:mahl-rn (Reticoli nel gruppo $\mathbb{R}^n$)
Per il @lem:gexp-discrete un sottogruppo discreto di $\mathbb{R}^n$ è $\Gamma = \mathbb{Z}v_1 + \dots + \mathbb{Z}v_k$ con vettori indipendenti. Per $k = n$ la cella incontra ogni classe laterale una volta, quindi $\Gamma$ è un reticolo con covolume $|\det(v_1, \dots, v_n)|$ rispetto alla misura di Lebesgue. Questo è il numero della Sezione 12.1. Per $k < n$ estendi i vettori a una base. L'insieme dei $\sum x_iv_i$ con $0 \le x_i < 1$ per $i \le k$ incontra ogni classe laterale una volta e ha volume infinito, quindi $\Gamma$ non è un reticolo nel gruppo $\mathbb{R}^n$. Per $G = \mathbb{R}^n$ i due significati della parola coincidono.
:::

::: example ex:mahl-heisenberg (I punti interi del gruppo di Heisenberg)
In $\mathrm{Heis}$ con il prodotto dell'@eq:gliea-heisenberg sia $\Gamma$ il sottogruppo dei punti con coordinate intere. Si ha
$$ (x, y, z)(a, b, c) = (x + a, \, y + b, \, z + c + xb) . $$ {#eq:mahl-heis-coset}
Scegli gli interi $a$ e $b$ con $0 \le x + a < 1$ e $0 \le y + b < 1$, e poi $c$ con $0 \le z + c + xb < 1$. Tutte e tre le scelte sono uniche. Quindi la scatola $[0, 1)^3$ incontra ogni classe laterale una volta. Per l'@ex:lhaa-three-groups la misura $dx \, dy \, dz$ è una misura di Haar, quindi $\operatorname{covol}(\Gamma) = 1$. La scatola chiusa è compatta e si proietta su $\mathrm{Heis}/\Gamma$, quindi $\Gamma$ è cocompatto.

La scatola somiglia alla cella di $\mathbb{Z}^3$, ma le sue facce sono incollate in modo diverso (@fig:mahl-heisenberg). Per l'@eq:mahl-heis-coset il punto $(x, 0, z)$ sta nella stessa classe laterale di $(x, 1, z + x)$.
:::

::: figure fig:mahl-heisenberg {fig=g12-mahl-heisenberg width=0.62}
Una scatola che incontra ogni classe laterale dei punti interi di $\mathrm{Heis}$ una volta. La faccia anteriore $y = 0$ è incollata alla faccia posteriore $y = 1$ con $(x, 0, z) \mapsto (x, 1, z + x)$: le linee orizzontali davanti diventano le linee inclinate dietro.
:::

::: example ex:mahl-axb-none (Un gruppo senza reticolo)
Il gruppo delle applicazioni $x \mapsto ax + b$ con $a > 0$ non è unimodulare (@ex:lhaa-axb). Quindi non ha reticoli, per la @prop:mahl-unimodular. Questo può sorprendere, perché la scatola $Q$ dell'@ex:lhaa-axb ha traslazioni che ricoprono il gruppo. Gli elementi $(2^k, 2^km)$ che spostano $Q$ non formano un sottogruppo. Per esempio, $(2, 0)^{-1}(1, 1)(2, 0) = (1, \frac12)$ non è uno di questi.
:::

::: pitfall pit:mahl-finite-not-compact
Un sottogruppo discreto cocompatto è un reticolo (@exr:mahl-cocompact), ma un reticolo non è per forza cocompatto. Nella prossima sezione $SL(2, \mathbb{Z})$ è un reticolo in $SL(2, \mathbb{R})$ e il quoziente non è compatto.
:::

::: check chk:mahl-lattices
1. Quali sottogruppi di $\mathbb{Z}$ sono reticoli in $\mathbb{Z}$ e quali sono reticoli in $\mathbb{R}$?
2. Dimostra che ogni sottogruppo discreto di un gruppo di Lie compatto è un reticolo. Qual è il suo covolume se $\mu_G(G) = 1$?
3. Sostituisci $\mu_G$ con $5\mu_G$. Come cambia $\operatorname{covol}(\Gamma)$?
:::
