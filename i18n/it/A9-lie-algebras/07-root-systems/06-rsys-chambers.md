---
title: Camere di Weyl
source: content/A9-lie-algebras/07-root-systems/06-rsys-chambers.md
source_hash: "88a8e293"
translator: agent
reviewed_by: ""
---

Vettori regolari diversi possono dare la stessa base. Vediamo ora esattamente quando ciò accade.

## Regioni tra gli specchi

Per $\alpha \in \Phi$ sia $P_\alpha = \{v \in E : (v, \alpha) = 0\}$ lo specchio di $s_\alpha$. È un iperpiano di $E$, e $P_{-\alpha} = P_\alpha$. Un vettore è regolare esattamente quando non appartiene a nessuno degli $P_\alpha$.

::: definition def:rsys-chamber (Camera di Weyl) {lean="none: Mathlib has no Weyl chambers for root systems"}
Due vettori regolari $\gamma, \gamma' \in E$ stanno dallo stesso lato di tutti gli specchi se $(\gamma, \alpha)$ e $(\gamma', \alpha)$ hanno lo stesso segno per ogni $\alpha \in \Phi$. Questa è una relazione di equivalenza sui vettori regolari, e le sue classi sono le **camere di Weyl** di $\Phi$.
:::

Le camere sono le parti connesse di $E$ private degli iperpiani $P_\alpha$. Infatti, se $\gamma$ e $\gamma'$ appartengono alla stessa camera, allora per $0 \leq t \leq 1$ il numero $((1 - t)\gamma + t\gamma', \alpha)$ ha lo stesso segno di $(\gamma, \alpha)$. Quindi il segmento da $\gamma$ a $\gamma'$ resta nella camera. Se appartengono a camere diverse, allora per un certo $\alpha$ i numeri $(\gamma, \alpha)$ e $(\gamma', \alpha)$ hanno segni diversi. Lungo un cammino continuo da $\gamma$ a $\gamma'$ il prodotto scalare con $\alpha$ è continuo, quindi si annulla da qualche parte. Il cammino incontra $P_\alpha$.

## Camere e basi

Per una base $\Delta$ poniamo
$$ C(\Delta) = \{v \in E : (v, \alpha) > 0 \text{ per ogni } \alpha \in \Delta\} . $$ {#eq:rsys-fundamental}

::: proposition prop:rsys-chambers-bases (Camere e basi) {lean="none: needs Weyl chambers, which Mathlib does not have"}
Sia $\Phi$ un sistema di radici in $E$.

1. Se $\gamma$ e $\gamma'$ appartengono alla stessa camera di Weyl, allora $\Delta(\gamma) = \Delta(\gamma')$.
2. Per ogni base $\Delta$, l'insieme $C(\Delta)$ è una camera di Weyl.
3. Le applicazioni $C \mapsto \Delta(\gamma)$ con $\gamma \in C$, e $\Delta \mapsto C(\Delta)$, sono inverse l'una dell'altra. Quindi stabiliscono una corrispondenza biunivoca tra le camere di Weyl e le basi di $\Phi$.
:::

::: proof
1. Per definizione i numeri $(\gamma, \alpha)$ e $(\gamma', \alpha)$ hanno gli stessi segni. Quindi $\Phi^+(\gamma) = \Phi^+(\gamma')$, e gli elementi indecomponibili sono gli stessi.

2. Per il @thm:rsys-base-exists esiste un vettore regolare $\gamma$ tale che $\Delta = \Delta(\gamma)$ e $\Phi^+ = \Phi^+(\gamma)$. Mostriamo che $C(\Delta)$ è la camera di $\gamma$. Sia $v \in C(\Delta)$. Ogni radice positiva è una combinazione di $\Delta$ con coefficienti $\geq 0$ non tutti nulli, quindi $(v, \beta) > 0$ per ogni $\beta \in \Phi^+$, e $(v, \beta) < 0$ per ogni $\beta \in \Phi^-$. Dunque $v$ è regolare e appartiene alla camera di $\gamma$. Viceversa, sia $v$ nella camera di $\gamma$. Per $\alpha \in \Delta$ si ha $(\gamma, \alpha) > 0$, quindi $(v, \alpha) > 0$. Dunque $v \in C(\Delta)$.

3. La prima applicazione non dipende dalla scelta di $\gamma \in C$, per il punto 1. Sia $C$ una camera, $\gamma \in C$ e $\Delta = \Delta(\gamma)$. Per la dimostrazione del punto 2, $C(\Delta)$ è la camera di $\gamma$, cioè $C$. Ora sia $\Delta$ una base. Nella dimostrazione del punto 2 abbiamo trovato $\gamma \in C(\Delta)$ con $\Delta(\gamma) = \Delta$. Quindi la prima applicazione manda $C(\Delta)$ in $\Delta$.
:::

Se fissiamo una base $\Delta$, allora $C(\Delta)$ è la camera fondamentale di $\Delta$ (@fig:rsys-chambers-a2). È l'insieme delle soluzioni di $\ell$ disuguaglianze strette, una per ogni radice semplice. Le altre radici positive non aggiungono condizioni. Ognuna di esse è una somma di radici semplici con coefficienti $\geq 0$, quindi il suo prodotto scalare con $v$ è positivo quando lo sono quelli delle radici semplici.

::: figure fig:rsys-chambers-a2 {fig=a9-rsys-chambers-a2 width=0.58}
Le sei camere di Weyl di $A_2$. La camera fondamentale della base $\alpha_1, \alpha_2$ è ombreggiata. Il suo bordo sta sugli specchi di $\alpha_1$ e $\alpha_2$, e la radice $\alpha_1 + \alpha_2$ punta lungo la sua linea mediana.
:::

::: example ex:rsys-a2-sectors (Sei settori e sei basi)
Nella @fig:rsys-chambers-a2 la radice $\alpha_1$ ha direzione $0^\circ$ e $\alpha_2$ ha $120^\circ$. Gli specchi hanno direzioni $30^\circ$, $90^\circ$ e $150^\circ$. Quindi la linea mediana di ogni settore punta lungo una radice, e prendiamo questa radice come $\gamma$. Le radici positive sono $\gamma$ e le sue due vicine, e $\gamma$ è la loro somma. Quindi le vicine formano la base.

| Linea mediana | $\gamma$ | Base $\Delta(\gamma)$ |
| --- | --- | --- |
| $60^\circ$ | $\alpha_1 + \alpha_2$ | $\alpha_1$, $\alpha_2$ |
| $120^\circ$ | $\alpha_2$ | $\alpha_1 + \alpha_2$, $-\alpha_1$ |
| $180^\circ$ | $-\alpha_1$ | $\alpha_2$, $-\alpha_1 - \alpha_2$ |
| $240^\circ$ | $-\alpha_1 - \alpha_2$ | $-\alpha_1$, $-\alpha_2$ |
| $300^\circ$ | $-\alpha_2$ | $-\alpha_1 - \alpha_2$, $\alpha_1$ |
| $0^\circ$ | $\alpha_1$ | $-\alpha_2$, $\alpha_1 + \alpha_2$ |

Da una riga alla successiva si attraversa uno specchio. La radice semplice di questo specchio cambia segno.
:::

::: example ex:rsys-chambers-rank-two (Camere nel piano)
Le $2m$ radici di $R_m$ hanno $m$ specchi, e $m$ rette per $0$ dividono il piano in $2m$ settori. Quindi $A_1 \times A_1$ ha $4$ camere, $A_2$ ne ha $6$, $B_2$ ne ha $8$ e $G_2$ ne ha $12$ (@fig:rsys-chambers-g2). Gli specchi hanno direzioni che sono multipli di $180^\circ/m$, a meno di una rotazione comune, quindi ogni settore ha angolo $180^\circ/m$. Per la @prop:rsys-chambers-bases questi sono anche i numeri delle basi.
:::

::: figure fig:rsys-chambers-g2 {fig=a9-rsys-chambers-g2 width=0.62}
Le dodici camere di Weyl di $G_2$ tra i suoi sei specchi, ciascuna con angolo di $30^\circ$. La camera fondamentale di $\alpha_1, \alpha_2$ è ombreggiata.
:::

In rango $2$ il numero delle camere coincide con quello delle radici. Questo è un caso particolare del piano. Prendiamo $A_3$, il sistema di radici di $\mathfrak{sl}_4$. Le sue $12$ radici sono $\varepsilon_i - \varepsilon_j$ nello spazio dei vettori di $\mathbb{R}^4$ con somma delle coordinate pari a $0$ (Sezione 7.9). Ha $24$ camere. Lo specchio di $\varepsilon_i - \varepsilon_j$ è dato da $v_i = v_j$. Quindi una camera è l'insieme dei vettori le cui coordinate hanno un ordine fissato, come $v_2 > v_4 > v_1 > v_3$, e ci sono $4! = 24$ ordini. Ogni ordine delle coordinate si realizza in questo spazio, poiché si può sottrarre la media.

## Gli specchi spostano le camere

Una riflessione $s_\alpha$ con $\alpha \in \Phi$ conserva il prodotto scalare e manda $\Phi$ in $\Phi$. Quindi manda vettori regolari in vettori regolari. Conserva anche le camere: se $\gamma$ e $\gamma'$ hanno gli stessi segni rispetto a tutte le radici, allora $(s_\alpha\gamma, \beta) = (\gamma, s_\alpha\beta)$ e $(s_\alpha\gamma', \beta) = (\gamma', s_\alpha\beta)$ hanno lo stesso segno per ogni radice $\beta$. Quindi $s_\alpha$ manda ogni camera in una camera. Poiché $s_\alpha^2 = 1$, la manda su tutta quella camera. Allo stesso modo $s_\alpha(\Delta)$ è una base quando $\Delta$ è una base.

Nella @fig:rsys-chambers-a2 gli specchi spostano la camera fondamentale in tutte e sei le camere, una dopo l'altra. Ciò vale in ogni sistema di radici, e si possono contare le camere in questo modo? Il Capitolo 8 risponde a entrambe le domande con il gruppo generato dale riflessioni, e spiega i numeri $6$, $8$, $12$ e $24$.

::: check chk:rsys-chambers
1. Per $B_2$ con la base $\varepsilon_1 - \varepsilon_2$, $\varepsilon_2$, descrivi la camera fondamentale mediante disuguaglianze e disegnala.
2. Quale base di $A_2$ appartiene alla camera opposta a quella fondamentale?
3. Quante camere ha un sistema di radici di rango $1$?
:::
