---
title: Disegno prospettico
source: content/G2-classical-geometry/08-projective-plane/01-rpp-perspective.md
source_hash: "05c861fa"
translator: agent
reviewed_by: ""
---

Un pittore guarda un pavimento piano attraverso una finestra. Ogni punto $X$ del pavimento si disegna nel punto in cui il raggio dall'occhio a $X$ attraversa la finestra. Questa regola manda una retta $\ell$ del pavimento in una retta della finestra. I raggi dall'occhio ai punti di $\ell$ riempiono un piano, e questo piano taglia la finestra in una retta.

Due rette parallele $\ell$ e $m$ del pavimento determinano due piani per l'occhio. Questi piani si incontrano in una retta per l'occhio, e questa retta è parallela a $\ell$ e $m$. È orizzontale, quindi attraversa la finestra all'altezza dell'occhio. Quel punto c'è nel disegno, ma non è l'immagine di nessun punto del pavimento. È il punto di fuga della classe di rette parallele a $\ell$. I punti di fuga di tutte le classi di parallele stanno su una retta della finestra, l'orizzonte, come nella @fig:rpp-opening.

## Punti all'infinito

Aggiungiamo i punti di fuga al piano stesso. Ricordiamo dalla @sec:hax-incidence che due rette di un piano sono parallele quando sono uguali o non hanno punti comuni. In un piano affine questa relazione è una relazione di equivalenza, come mostra la dimostrazione della @prop:hax-finite-affine-counts.

::: definition def:rpp-point-at-infinity (Punto all'infinito)
Sia $A$ un piano affine. Un **punto all'infinito** di $A$ è una classe di rette parallele di $A$. La **retta all'infinito** è l'insieme di tutti i punti all'infinito. Il piano esteso $\bar{A}$ ha come punti i punti di $A$ e i punti all'infinito. Le sue rette sono la retta all'infinito e, per ogni retta $\ell$ di $A$, l'insieme $\bar{\ell}$ dei punti di $\ell$ insieme alla classe di $\ell$.
:::

::: lean def:rpp-point-at-infinity
:::

Due rette $\bar{\ell}$ e $\bar{m}$ che erano parallele ora si incontrano nel loro comune punto all'infinito. Due rette che si incontravano in un punto di $A$ appartengono a classi diverse, quindi continuano a incontrarsi in esattamente un punto. Ogni retta $\bar{\ell}$ incontra la retta all'infinito nella classe di $\ell$. In $\bar{A}$ due rette distinte qualsiasi si incontrano in esattamente un punto. Dimostriamo questo fatto con gli assiomi del @thm:rpp-affine-completion.

::: example ex:rpp-slope (Il punto all'infinito di una retta)
In $\mathbb{R}^2$ una classe di rette parallele è determinata da una pendenza $m$, oppure dalla direzione verticale. Le rette $y = 2x + 1$ e $y = 2x - 3$ hanno in comune il punto all'infinito di pendenza $2$. La retta all'infinito di $\mathbb{R}^2$ ha un punto per ogni numero reale $m$ e un altro punto per le rette verticali.
:::

## Rette per l'origine

La finestra dà un modello del piano esteso. Mettiamo l'occhio nell'origine $O$ di $\mathbb{R}^3$, e sia la finestra il piano $z = 1$, come nella @fig:rpp-lines-through-origin. Ogni punto $(x, y)$ di $\mathbb{R}^2$ si trova nel punto $(x, y, 1)$ della finestra, e la retta per $O$ e $(x, y, 1)$ lo determina. Una retta $ax + by + c = 0$ della finestra sta nel piano $ax + by + cz = 0$ per $O$.

::: figure fig:rpp-lines-through-origin {fig=g2-rpp-lines-through-origin width=0.6}
Le rette per $O$ che incontrano il piano $z = 1$ corrispondono ai suoi punti, come $P$ e $Q$. Il piano per $O$, $P$ e $Q$ taglia $z = 1$ nella retta $PQ$. La retta orizzontale per $O$, tratteggiata, non incontra mai $z = 1$. Rappresenta un punto all'infinito.
:::

Le rette per $O$ che stanno nel piano $z = 0$ non incontrano mai la finestra. La retta per $O$ nella direzione $(u, v, 0)$ sta in ogni piano $ax + by + cz = 0$ con $au + bv = 0$. Questi piani, escluso $z = 0$, tagliano la finestra nelle rette di direzione $(u, v)$. Quindi la retta orizzontale per $O$ nella direzione $(u, v, 0)$ si comporta come il punto all'infinito delle rette con questa direzione. Il piano $z = 0$ contiene tutte le rette orizzontali, e si comporta come la retta all'infinito.

Quindi il piano esteso di $\mathbb{R}^2$ è l'insieme delle rette per $O$ in $\mathbb{R}^3$, con i piani per $O$ come sue rette. La @sec:rpp-homogeneous costruisce questo modello su ogni campo.

::: check chk:rpp-perspective
1. Quale punto all'infinito sta sulla retta $3x - y = 7$ di $\mathbb{R}^2$? Quali rette della forma $y = mx + b$ lo attraversano?
2. Quale retta per $O$ in $\mathbb{R}^3$ corrisponde al punto $(2, -1)$ di $\mathbb{R}^2$? Quale piano per $O$ corrisponde alla retta $x + y = 1$?
3. Nel modello delle rette per $O$, quale punto è comune alle rette $x = 0$ e $x = 1$ di $\mathbb{R}^2$?
:::
