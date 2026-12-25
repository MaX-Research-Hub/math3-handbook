---
title: Insiemi chiusi e non limitati
source: content/F3-set-theory/09-filters-clubs/04-club-clubs.md
source_hash: "02970c44"
translator: agent
reviewed_by: ""
---

Su $\omega$, i candidati naturali a insiemi «grandi» sono quelli cofiniti. Su $\omega_1$ ce ne sono altri. Un sottoinsieme numerabile di $\omega_1$ è limitato, per la @prop:wo-sup e la @prop:cho-countable-union, quindi gli insiemi con complementare numerabile formano un filtro che contiene ogni coda. Ma l'ordine di $\omega_1$ dà una nozione più fine. È l'oggetto del resto del capitolo. In questa sezione e nelle tre successive, $\kappa$ è un cardinale regolare più che numerabile (@def:cof-regular), e puoi pensare a $\kappa = \omega_1$. Ogni cardinale successore è regolare per il @thm:cof-successor-regular, quindi $\omega_1$ e $\omega_2$ sono esempi.

::: definition def:club-club (Club)
Sia $C \subseteq \kappa$. L'insieme $C$ è *chiuso* in $\kappa$ se $\alpha \in C$ per ogni ordinale limite $\alpha < \kappa$ con $\sup(C \cap \alpha) = \alpha$. È *non limitato* in $\kappa$ se per ogni $\beta < \kappa$ esiste $\gamma \in C$ con $\gamma \ge \beta$. Un **club** in $\kappa$ è un sottoinsieme chiuso e non limitato di $\kappa$.
:::

::: lean def:club-club
:::

Un insieme $C$ è chiuso se e solo se $\sup X \in C$ per ogni $X \subseteq C$ non vuoto con $\sup X < \kappa$. Se $X$ ha un elemento massimo, $\sup X$ è quell'elemento. Altrimenti, $\alpha = \sup X$ è un ordinale limite e $\sup (C \cap \alpha) = \alpha$. Quindi il limite di ogni successione crescente di punti di $C$ appartiene a $C$, se è minore di $\kappa$. La @fig:club-club mostra un club in $\omega_1$.

::: figure fig:club-club {fig=f3-club-club width=0.9}
Un club in $\omega_1$, disegnato su una retta che arriva fino a $\omega_1$. Ogni successione crescente di punti del club, in colore, ha il suo estremo superiore nel club, segnato con un anello. Gli ordinali successori, come punti vuoti, formano un insieme non limitato ma non chiuso.
:::

*Esempi in* $\omega_1$. L'insieme $\omega_1$ è un club, e lo è ogni coda $\{\alpha : \beta < \alpha < \omega_1\}$. Gli ordinali limite numerabili formano un club: l'estremo superiore di ordinali limite è un ordinale limite, e $\beta + \omega$ è un limite maggiore di $\beta$. Gli ordinali successori formano un insieme non limitato ma non chiuso: $\omega$ è l'estremo superiore dei successori minori di esso. Un insieme numerabile non è un club, poiché è limitato. L'insieme $\omega + 1 = \{0, 1, \dots, \omega\}$ è chiuso ma limitato.

Il teorema seguente è lo strumento principale. Richiede $\operatorname{cf} \kappa > \omega$, ed è il motivo per cui prendiamo $\kappa$ regolare e più che numerabile.

::: theorem thm:club-club-filter (Il filtro dei club)
Sia $\kappa$ un cardinale regolare più che numerabile.

1. L'intersezione di meno di $\kappa$ club in $\kappa$ è un club.
2. Gli insiemi $A \subseteq \kappa$ che contengono un club formano un filtro su $\kappa$, il *filtro dei club*. Contiene l'intersezione di ogni famiglia di meno di $\kappa$ dei suoi elementi, e non contiene alcun insieme limitato.
:::

::: proof
*Punto 1.* Sia $\lambda < \kappa$, e sia $C_\xi$ un club per ogni $\xi < \lambda$, con intersezione $C$. Sia $\alpha < \kappa$ un limite con $\sup(C \cap \alpha) = \alpha$. Per ogni $\xi$, $C_\xi \cap \alpha \supseteq C \cap \alpha$, quindi $\sup (C_\xi \cap \alpha) = \alpha$ e $\alpha \in C_\xi$. Quindi $C$ è chiuso.

Per mostrare che $C$ non è limitato, sia $\beta < \kappa$. Costruiamo $\beta_0 < \beta_1 < \dots$ minori di $\kappa$. Sia $\beta_0 = \beta$. Dato $\beta_n$, sia $\gamma_{n, \xi}$ l'elemento minimo di $C_\xi$ maggiore di $\beta_n$, per ogni $\xi < \lambda$, e sia $\beta_{n+1} = \sup_{\xi < \lambda} (\gamma_{n, \xi} + 1)$. Questo è un estremo superiore di $\lambda < \kappa$ ordinali minori di $\kappa$, quindi $\beta_{n+1} < \kappa$, poiché $\kappa$ è regolare. Sia $\alpha = \sup_n \beta_n$. Allora $\alpha < \kappa$, poiché $\operatorname{cf} \kappa > \omega$, e $\alpha$ è un ordinale limite. Per ogni $\xi$, i punti $\gamma_{n, \xi}$ di $C_\xi$ soddisfano $\beta_n < \gamma_{n, \xi} < \beta_{n+1} < \alpha$. Quindi $\sup (C_\xi \cap \alpha) = \alpha$, e $\alpha \in C_\xi$. Quindi $\alpha \in C$ e $\alpha > \beta$.

*Punto 2.* L'insieme $\kappa$ è un club. L'insieme vuoto non contiene alcun club, poiché un club è non limitato e quindi non è vuoto. Un sovrainsieme di un insieme che contiene un club lo contiene a sua volta. Se $A_\xi \supseteq C_\xi$ per $\xi < \lambda < \kappa$, allora $\bigcap_\xi A_\xi$ contiene il club $\bigcap_\xi C_\xi$, per il punto 1. Un insieme limitato non contiene alcun insieme non limitato, quindi non contiene alcun club.
:::

::: lean thm:club-club-filter
:::

Per $\kappa = \omega_1$, il filtro dei club è chiuso per intersezioni numerabili, e non contiene alcun insieme numerabile. La Sezione 9.7 mostra che non è un ultrafiltro. Le funzioni normali danno molti club. Il Capitolo 4 le ha definite su tutti gli ordinali (@def:tfr-normal). Qui una funzione $f : \kappa \to \kappa$ è *normale* se è strettamente crescente e $f(\alpha) = \sup_{\beta < \alpha} f(\beta)$ per ogni limite $\alpha < \kappa$. Come nel Capitolo 4, $f(\beta) \ge \beta$ per ogni $\beta$ (@lem:wo-increasing).

::: proposition prop:club-fixed-points (Club da funzioni normali)
Sia $\kappa$ un cardinale regolare più che numerabile, e sia $f : \kappa \to \kappa$ normale. Allora l'immagine di $f$ e l'insieme $\{\alpha < \kappa : f(\alpha) = \alpha\}$ dei punti fissi di $f$ sono club in $\kappa$.
:::

::: proof
*L'immagine.* È non limitato, poiché $f(\beta) \ge \beta$. Sia $\alpha < \kappa$ un limite con $\sup(\operatorname{ran} f \cap \alpha) = \alpha$. L'insieme $\{\beta : f(\beta) < \alpha\}$ è un segmento iniziale di $\kappa$, quindi è un ordinale $\delta$, e $0 < \delta \le \alpha$. Se $\delta = \gamma + 1$, allora $f(\gamma)$ è l'elemento massimo di $\operatorname{ran} f \cap \alpha$, e l'estremo superiore è $f(\gamma) < \alpha$. Quindi $\delta$ è un limite, e $f(\delta) = \sup_{\beta < \delta} f(\beta) = \sup(\operatorname{ran} f \cap \alpha) = \alpha$.

*I punti fissi.* Sia $\alpha < \kappa$ un limite con $\sup(D \cap \alpha) = \alpha$, dove $D$ è l'insieme dei punti fissi. Allora $f(\alpha) = \sup_{\beta < \alpha} f(\beta) = \sup_{\beta \in D \cap \alpha} f(\beta) = \sup (D \cap \alpha) = \alpha$, poiché $f$ è crescente e $D \cap \alpha$ è cofinale in $\alpha$. Quindi $D$ è chiuso. Per mostrare che non è limitato, sia $\beta < \kappa$, e siano $\beta_0 = \beta + 1$ e $\beta_{n+1} = f(\beta_n)$. La successione non decresce, e $\alpha = \sup_n \beta_n < \kappa$ poiché $\operatorname{cf} \kappa > \omega$. Se la successione è costante da un certo $n$ in poi, $\alpha = \beta_n$ è un punto fisso. Altrimenti, $\alpha$ è un limite, e $f(\alpha) = \sup_n f(\beta_n) = \sup_n \beta_{n+1} = \alpha$. In entrambi i casi $\alpha > \beta$.
:::

::: lean prop:club-fixed-points
:::

La seconda metà è il @thm:tfr-fixed-point dentro $\kappa$. Per esempio, $\alpha \mapsto \omega^\alpha$ è normale per la @prop:oar-exp-laws, e manda $\omega_1$ in $\omega_1$. Quindi i numeri epsilon minori di $\omega_1$ formano un club in $\omega_1$. Anche l'applicazione $\alpha \mapsto \omega \cdot \alpha$ è normale, e la sua immagine è $0$ insieme agli ordinali limite numerabili.

::: check chk:club-clubs
1. Quali di questi insiemi sono club in $\omega_1$? (a) $\{\omega \cdot \alpha : \alpha < \omega_1\}$. (b) $\{\alpha + 1 : \alpha < \omega_1\}$. (c) $\{\alpha : \omega^2 < \alpha < \omega_1\}$. (d) L'insieme degli $\alpha$ numerabili tali che $\alpha$ sia un limite di ordinali limite.
2. Perché un sottoinsieme numerabile di $\omega_1$ è limitato?
3. Dove la dimostrazione del @thm:club-club-filter usa il fatto che $\kappa$ è regolare, e dove usa $\operatorname{cf} \kappa > \omega$?
:::
