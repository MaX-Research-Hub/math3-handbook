---
title: Intersezioni diagonali e insiemi stazionari
source: content/F3-set-theory/09-filters-clubs/05-club-stationary.md
source_hash: "0ff9493b"
translator: agent
reviewed_by: ""
---

Per il @thm:club-club-filter, meno di $\kappa$ club hanno intersezione non limitata. Per $\kappa$ club questo non è più vero: le code $\{\xi : \xi > \alpha\}$ per $\alpha < \kappa$ sono club, e la loro intersezione è vuota. Una forma diagonale dell'intersezione rimedia. In tutta questa sezione, $\kappa$ è un cardinale regolare più che numerabile.

::: definition def:club-diagonal-intersection (Intersezione diagonale)
Sia $X_\alpha \subseteq \kappa$ per ogni $\alpha < \kappa$. L'**intersezione diagonale** della successione è
$$
\mathop{\Delta}_{\alpha < \kappa} X_\alpha = \{\xi < \kappa : \xi \in X_\alpha \text{ per ogni } \alpha < \xi\}.
$$ {#eq:club-diagonal}
:::

::: lean def:club-diagonal-intersection
:::

Un punto $\xi$ appartiene all'intersezione diagonale se appartiene a ciascun insieme della successione il cui indice è minore di $\xi$. Non è necessario che appartenga a $X_\alpha$ per $\alpha \ge \xi$. Per le code, $\xi > \alpha$ per ogni $\alpha < \xi$, quindi l'intersezione diagonale delle code è tutto $\kappa$. La @fig:club-diagonal mostra la definizione sotto forma di tavola.

::: figure fig:club-diagonal {fig=f3-club-diagonal width=0.75}
Una tavola con una riga per ogni insieme $X_\alpha$ e una colonna per ogni $\xi$. Un punto indica che $\xi \in X_\alpha$. Contano solo le celle sopra la diagonale $\alpha < \xi$, nel triangolo colorato. Un $\xi$ appartiene all'intersezione diagonale, e la sua colonna è colorata, quando tutte le sue celle nel triangolo hanno un punto.
:::

::: proposition prop:club-diagonal (Intersezioni diagonali di club)
Se $C_\alpha$ è un club in $\kappa$ per ogni $\alpha < \kappa$, allora $\Delta_{\alpha < \kappa} C_\alpha$ è un club in $\kappa$.
:::

::: proof
Sia $D_\alpha = \bigcap_{\beta \le \alpha} C_\beta$. È un'intersezione di meno di $\kappa$ club, quindi è un club per il @thm:club-club-filter. La successione $(D_\alpha)$ è decrescente, e $\xi \in D_\alpha$ per ogni $\alpha < \xi$ se e solo se $\xi \in C_\beta$ per ogni $\beta < \xi$. Quindi le due successioni hanno la stessa intersezione diagonale $C$, e possiamo supporre che $(C_\alpha)$ sia decrescente.

*Chiuso.* Sia $\xi < \kappa$ un limite con $\sup (C \cap \xi) = \xi$, e sia $\alpha < \xi$. Ogni $\nu \in C$ con $\alpha < \nu < \xi$ appartiene a $C_\alpha$, per definizione di $C$. Quindi $\sup (C_\alpha \cap \xi) = \xi$, e $\xi \in C_\alpha$ poiché $C_\alpha$ è chiuso. Vale per ogni $\alpha < \xi$, quindi $\xi \in C$.

*Non limitato.* Sia $\beta < \kappa$. Sia $\beta_0 = \beta$, e sia $\beta_{n+1}$ l'elemento minimo di $C_{\beta_n}$ maggiore di $\beta_n$. Sia $\xi = \sup_n \beta_n$. Allora $\xi < \kappa$, poiché $\operatorname{cf} \kappa > \omega$, e $\xi$ è un limite. Sia $\alpha < \xi$, e prendiamo $n$ con $\alpha < \beta_n$. Per ogni $m \ge n$, $\beta_{m+1} \in C_{\beta_m} \subseteq C_\alpha$, poiché la successione è decrescente. Quindi $\sup (C_\alpha \cap \xi) = \xi$ e $\xi \in C_\alpha$. Quindi $\xi \in C$, e $\xi > \beta$.
:::

::: lean prop:club-diagonal
:::

Un club interseca ogni altro club. Gli insiemi con questa proprietà sono l'oggetto del resto del capitolo.

::: definition def:club-stationary (Insieme stazionario)
Un insieme $S \subseteq \kappa$ è **stazionario** in $\kappa$ se $S \cap C \ne \emptyset$ per ogni club $C$ in $\kappa$.
:::

::: lean def:club-stationary
:::

Ogni club è stazionario, poiché due club hanno intersezione non limitata. Più in generale, ogni insieme del filtro dei club è stazionario. Un insieme non è stazionario esattamente quando il suo complementare contiene un club, quindi gli insiemi non stazionari formano l'ideale duale del filtro dei club, l'*ideale non stazionario*. Se $S$ è stazionario e $C$ è un club, allora $S \cap C$ è stazionario: per ogni club $D$, $S \cap C \cap D = S \cap (C \cap D) \ne \emptyset$. Se un insieme stazionario è l'unione di meno di $\kappa$ insiemi $S_i$, allora qualche $S_i$ è stazionario. In caso contrario, prendi un club $C_i$ disgiunto da $S_i$ per ogni $i$. Il club $\bigcap_i C_i$ è disgiunto da $S$, una contraddizione.

Un insieme stazionario non è per forza un club, né lo contiene. Su $\omega_2$, gli ordinali di cofinalità $\omega$ danno un esempio.

::: proposition prop:club-cof-omega-stationary (Un insieme stazionario che non è un club)
L'insieme $S = \{\alpha < \omega_2 : \operatorname{cf} \alpha = \omega\}$ è stazionario in $\omega_2$, e non è un club.
:::

::: proof
*Stazionario.* Sia $C$ un club in $\omega_2$. Poiché $C$ è non limitato, possiamo scegliere $c_0 < c_1 < \dots$ in $C$, con ogni $c_{n+1}$ l'elemento minimo di $C$ maggiore di $c_n$. Sia $\alpha = \sup_n c_n$. Allora $\alpha < \omega_2$, poiché $\omega_2$ è regolare, e $\alpha \in C$, poiché $C$ è chiuso. L'insieme $\{c_n : n \in \omega\}$ è cofinale in $\alpha$ e ha tipo d'ordine $\omega$, quindi $\operatorname{cf} \alpha = \omega$ e $\alpha \in S$.

*Non chiuso.* Per ogni $\xi < \omega_1$, l'ordinale $\omega \cdot (\xi + 1) = \omega \cdot \xi + \omega$ ha cofinalità $\omega$, quindi appartiene a $S$. Questi ordinali sono cofinali in $\omega_1$, quindi $\sup (S \cap \omega_1) = \omega_1$. Ma $\operatorname{cf} \omega_1 = \omega_1$, quindi $\omega_1 \notin S$, e $S$ non è chiuso.
:::

La stessa dimostrazione, con una successione crescente di lunghezza $\omega_1$ al posto di $c_0 < c_1 < \dots$, mostra che gli ordinali di cofinalità $\omega_1$ formano un insieme stazionario in $\omega_2$ (@exr:club-stationary-unbounded). Questo insieme è disgiunto da $S$. Quindi né $S$ né il suo complementare contengono un club, e il filtro dei club su $\omega_2$ non è un ultrafiltro.

::: check chk:club-stationary
1. Trova $\Delta_{\alpha < \omega_1} X_\alpha$ per $X_\alpha = \{\xi : \xi > \alpha + 1\}$.
2. L'insieme degli ordinali successori è stazionario in $\omega_1$?
3. Sia $S \subseteq \omega_1$ stazionario. Dimostra che $S \setminus A$ è stazionario per ogni insieme numerabile $A$.
:::
