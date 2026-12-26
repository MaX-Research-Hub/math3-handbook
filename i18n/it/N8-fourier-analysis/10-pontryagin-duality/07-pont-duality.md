---
title: Dualità di Pontryagin
source: content/N8-fourier-analysis/10-pontryagin-duality/07-pont-duality.md
source_hash: "0b375718"
translator: agent
reviewed_by: ""
---

Il duale $\hat G$ è un gruppo LCA, quindi ha un duale $\hat{\hat G}$. Per $x \in G$ sia
$$ e_x \colon \hat G \to \mathbb{T} , \qquad e_x(\chi) = \chi(x) . $$ {#eq:pont-evaluation}
È un omomorfismo per la definizione del prodotto in $\hat G$. È continuo, poiché $\chi \in W(\{x\}, \varepsilon)$ implica $|e_x(\chi) - 1| < \varepsilon$. Quindi $e_x$ è un carattere di $\hat G$, e $e_{x+y} = e_x e_y$. La @fig:pont-double-dual mostra entrambi i ruoli dei valori $\chi(x)$.

::: figure fig:pont-double-dual {fig=n8-pont-double-dual width=0.95}
I valori $\chi_k(j) = e^{2\pi i jk/8}$ per $\mathbb{Z}/8\mathbb{Z}$, ognuno disegnato come una lancetta nella direzione $e^{2\pi i jk/8}$. La riga $k = 3$ è il carattere $\chi_3$ del gruppo. La colonna $j = 2$ è il carattere $e_2$ del gruppo duale.
:::

::: theorem thm:pont-duality (Dualità di Pontryagin) {lean="none: Mathlib has the Pontryagin dual but not the duality theorem"}
Sia $G$ un gruppo LCA. L'applicazione $x \mapsto e_x$ è un isomorfismo di gruppi topologici da $G$ su $\hat{\hat G}$.
:::

Questo è il **teorema di dualità di Pontryagin**. Lo dimostriamo per i gruppi
$$ G = \mathbb{R}^n \times \mathbb{T}^m \times \mathbb{Z}^k \times F \qquad (F \text{ finito}) . $$ {#eq:pont-elementary}

::: proof
Sia prima $G$ uno dei quattro gruppi del @thm:pont-dual-examples.

- $G = \mathbb{R}$. Qui $\hat G$ è $\mathbb{R}$, e $e_x$ è la funzione $\xi \mapsto e^{2\pi i x \xi}$. La parte 1 del teorema, applicata a questa seconda retta, è l'enunciato.
- $G = \mathbb{T}$. Qui $\hat G$ è $\mathbb{Z}$, e $e_\theta$ è la funzione $n \mapsto e^{in\theta}$. La parte 3 del teorema è l'enunciato.
- $G = \mathbb{Z}$. Qui $\hat G$ è $\mathbb{T}$, e $e_n$ è la funzione $\theta \mapsto e^{in\theta}$. La parte 2 è l'enunciato.
- $G = \mathbb{Z}/N\mathbb{Z}$. Qui $\hat G$ è $\mathbb{Z}/N\mathbb{Z}$, e $e_j$ è la funzione $k \mapsto e^{2\pi i jk/N}$. La parte 4 è l'enunciato.

Supponi ora che l'enunciato valga per $G$ e per $H$. Per la @prop:pont-dual-product, usata due volte, il duale di $\widehat{G \times H} \cong \hat G \times \hat H$ è $\hat{\hat G} \times \hat{\hat H}$. La coppia $(e_x, e_y)$ corrisponde a $e_{(x, y)}$, poiché $(\chi \otimes \psi)(x, y) = \chi(x) \psi(y)$. Quindi l'enunciato vale per $G \times H$. Un gruppo abeliano finito è un prodotto di gruppi ciclici, e l'@eq:pont-elementary segue per induzione.
:::

Per un $G$ qualsiasi enunciamo il teorema senza dimostrazione. Pontryagin lo dimostrò per i gruppi compatti e per i gruppi discreti con base numerabile [@pontryagin1934], e van Kampen lo estese ai gruppi LCA [@vankampen1935]. Il libro di Weil contiene una dimostrazione con integrazione [@weil1940]. Una dimostrazione classica usa il teorema di struttura: ogni gruppo LCA ha un sottogruppo aperto isomorfo a $\mathbb{R}^n \times K$ con $K$ compatto.

La dualità rende il @thm:pont-compact-discrete un'equivalenza: se $\hat G$ è discreto, allora $G \cong \hat{\hat G}$ è compatto, e se $\hat G$ è compatto, allora $G$ è discreto. Spiega anche il segno nell'inversione. Se $f$ e $\hat f$ sono integrabili, allora
$$ \hat{\hat f}(e_x) = \int_{\hat G} \hat f(\chi) \, \overline{\chi(x)} \, d\chi = f(-x) $$ {#eq:pont-twice}
per quasi ogni $x$.

## Sottogruppi e quozienti

Sia $H$ un sottogruppo chiuso di $G$ e sia $\pi \colon G \to G/H$ la proiezione. Il quoziente $G/H$ è un gruppo LCA: è di Hausdorff poiché $H$ è chiuso, e l'applicazione aperta $\pi$ manda intorni compatti in intorni compatti. L'annullatore di $H$ è
$$ H^\perp = \{ \chi \in \hat G : \chi(x) = 1 \text{ per ogni } x \in H \} , $$ {#eq:pont-annihilator}
un sottogruppo chiuso di $\hat G$.

::: proposition prop:pont-subgroups (Sottogruppi e quozienti) {lean="none: Mathlib has no annihilators of closed subgroups in the Pontryagin dual"}
Sia $H$ un sottogruppo chiuso del gruppo LCA $G$.

1. L'applicazione $\omega \mapsto \omega \circ \pi$ è un isomorfismo di gruppi topologici $\widehat{G/H} \cong H^\perp$.
2. I punti di $G$ su cui ogni $\chi \in H^\perp$ vale $1$ sono i punti di $H$, quindi $(H^\perp)^\perp = H$ quando identifichiamo $\hat{\hat G}$ con $G$. La restrizione dei caratteri a $H$ dà un isomorfismo $\hat G / H^\perp \cong \hat H$.
:::

::: proof
1. Un carattere di $G$ che vale $1$ su $H$ si fattorizza attraverso $\pi$, e il fattore è continuo per la topologia quoziente. Quindi l'applicazione è un omomorfismo biettivo. Per $K \subseteq G$ compatto, $\omega \circ \pi \in W(K, \varepsilon)$ vuol dire $\omega \in W(\pi(K), \varepsilon)$. Le topologie coincidono se ogni compatto $C \subseteq G/H$ è della forma $\pi(K)$ per un compatto $K$. Un numero finito di traslati dell'immagine di un intorno compatto $L$ di $0$ ricopre $C$: siano quelle di $\pi(x_1), \dots, \pi(x_r)$. Allora $K = \pi^{-1}(C) \cap \bigcup_i (x_i + L)$ è compatto con $\pi(K) = C$.
2. Questa parte usa il @thm:pont-duality per $G$, $G/H$ e $\hat G / H^\perp$, quindi qui è dimostrata solo nei casi in cui lo è quel teorema. Sia $x \notin H$. Allora $\pi(x) \ne 0$ e, per la dualità per $G/H$, esiste un carattere $\omega$ tale che $\omega(\pi(x)) \ne 1$. Quindi $\omega \circ \pi \in H^\perp$ non vale $1$ in $x$, e la prima affermazione è dimostrata. Applica ora la parte 1 al sottogruppo $H^\perp$ di $\hat G$. Il duale di $\hat G / H^\perp$ è l'annullatore $(H^\perp)^\perp = H$, dove a $x \in H$ corrisponde il carattere $\chi H^\perp \mapsto \chi(x)$. Prendendo di nuovo i duali, dalla dualità per $\hat G / H^\perp$ ottieni che questo gruppo è $\hat H$, e $\chi H^\perp$ corrisponde alla restrizione di $\chi$ a $H$.
:::

La @fig:pont-subgroups mostra un caso finito, in cui entrambe le parti sono dimostrate.

::: figure fig:pont-subgroups {fig=n8-pont-subgroups width=0.9}
A sinistra: $G = \mathbb{Z}/12\mathbb{Z}$ su una circonferenza e il sottogruppo $H = \{0, 3, 6, 9\}$ (colorato). A destra: il duale $\hat G = \mathbb{Z}/12\mathbb{Z}$ e l'annullatore $H^\perp = \{0, 4, 8\}$ (colorato). Ogni poligono unisce i punti di una classe laterale, quindi $G/H$ ha $3$ elementi come $H^\perp$, e $\hat G/H^\perp$ ne ha $4$ come $H$.
:::

::: example ex:pont-subgroups (Reticoli)
Sia $G = \mathbb{R}^n$ e sia $L$ un reticolo. Il carattere $e^{2\pi i x \cdot \xi}$ vale $1$ su $L$ esattamente quando $\xi$ appartiene al reticolo duale $L^*$ (@def:psum-lattice-dual), quindi $L^\perp = L^*$. Il duale del toro $\mathbb{R}^n / L$ è $L^*$, e il duale di $L$ è $\mathbb{R}^n / L^*$. Nella formula di somma di Poisson (@thm:psum-lattice) la somma di $f$ su $L$ è la somma di $\hat f$ su $L^\perp$, a meno del fattore delle misure.
:::

::: check chk:pont-duality
1. Quali sono gli $e_x$ e la loro legge di gruppo per $G = \mathbb{T}$?
2. Sia $G = \mathbb{Z}$ e $H = 5\mathbb{Z}$. Determina $H^\perp \subseteq \mathbb{T}$ e $\hat G / H^\perp$.
3. Esiste un gruppo LCA $G$ tale che $\hat G \cong \mathbb{Q}$, con la topologia discreta su $\mathbb{Q}$? È compatto?
:::
