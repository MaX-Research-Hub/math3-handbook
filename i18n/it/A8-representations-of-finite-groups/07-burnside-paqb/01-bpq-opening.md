---
title: Un teorema sugli ordini
source: content/A8-representations-of-finite-groups/07-burnside-paqb/01-bpq-opening.md
source_hash: "eb4b8ede"
translator: agent
reviewed_by: ""
---

Un gruppo finito è risolubile quando ha una catena di sottogruppi, ciascuno normale nel successivo, con quozienti abeliani (@def:solv-solvable). Un gruppo semplice risolubile è ciclico di ordine primo (@lem:solv-simple). Quindi il gruppo semplice $A_5$ non è risolubile. Quali ordini può avere un gruppo semplice non abeliano? Questa sezione espone la risposta di Burnside e il piano della sua dimostrazione.

In tutto il capitolo, $G$ è un gruppo finito e i caratteri sono i caratteri delle rappresentazioni di dimensione finita su $\mathbb{C}$.

## Due primi non bastano

Per primi $p$ e $q$, un gruppo di ordine $p^a$ è nilpotente, quindi è risolubile (@prop:solv-p-group-nilpotent e la @prop:solv-nilpotent-solvable). A3 ha dimostrato con un conteggio che i gruppi di ordine $pq$ e $p^2q$ sono risolubili (@cor:solv-pq). Il caso generale di due primi non si lascia risolvere con i conteggi di Sylow. Il teorema di Burnside lo stabilisce: per primi $p$ e $q$, ogni gruppo di ordine $p^aq^b$ è risolubile. In A3 è enunciato come il @thm:solv-burnside, e la Sezione 7.5 lo dimostra come il @thm:bpq-burnside.

Con il @lem:solv-simple, il teorema afferma che l'ordine di un gruppo semplice non abeliano ha almeno tre fattori primi distinti. Il limite è ottimale, poiché $A_5$ ha ordine $2^2 \cdot 3 \cdot 5$. La @fig:bpq-orders mostra quanti ordini copre il teorema.

::: figure fig:bpq-orders {fig=a8-bpq-orders width=0.95}
I numeri da $1$ a $1000$ in $25$ righe di $40$. Una casella colorata è un numero $p^aq^b$ con al più due fattori primi distinti, e ce ne sono $702$. Ogni gruppo di un ordine del genere è risolubile. Le $298$ caselle bianche hanno tre o più fattori primi. I cinque ordini $60$, $168$, $360$, $504$ e $660$ dei gruppi semplici non abeliani sono contrassegnati.
:::

## Il piano della dimostrazione

Sia $|G| = p^aq^b$ con $a, b \ge 1$. La dimostrazione ha un passo di teoria dei gruppi e un passo con i caratteri.

1. Sia $Q$ un $q$-sottogruppo di Sylow e sia $g \ne 1$ un elemento del centro di $Q$. Il centralizzatore $C_G(g)$ contiene $Q$, quindi la classe di $g$ ha una dimensione che divide $p^a$.
2. Un gruppo con una classe di dimensione $p^k > 1$ non è semplice (@thm:bpq-prime-power-class).

Il punto 2 parte dall'ortogonalità delle colonne, il @thm:ctab-column-orthogonality. Per $g \ne 1$ essa dà
$$ \sum_{\chi \in \operatorname{Irr}(G)} \chi(1)\chi(g) = 0 . $$
Il carattere banale contribuisce con $1$. Se gli altri termini con $p \nmid \chi(1)$ si annullano, allora $-1/p$ è una somma dei numeri $\frac{\chi(1)}{p}\chi(g)$. Il primo membro è una frazione. Il secondo membro è un intero in senso largo, ed è questa la contraddizione. Due strumenti rendono il ragionamento preciso.

1. Un anello di numeri che contiene tutti i valori dei caratteri e che interseca $\mathbb{Q}$ solo in $\mathbb{Z}$. Sono gli interi algebrici della Sezione 7.2.
2. Una condizione che fa annullare $\chi(g)$. Se $|C|$ e $\chi(1)$ sono coprimi, allora $\chi(g) = 0$ oppure $|\chi(g)| = \chi(1)$. È il lemma delle classi di Burnside della Sezione 7.4.

La tabella di $S_4$ mostra la somma all'opera. La classe di $(1\ 2\ 3)$ ha $8 = 2^3$ elementi e i gradi sono $1, 1, 2, 3, 3$. I caratteri di grado $3$ si annullano in $(1\ 2\ 3)$ e la somma è $1 + 1 + 2 \cdot (-1) + 0 + 0 = 0$. Qui il carattere segno ha $|\operatorname{sgn}(g)| = 1 = \operatorname{sgn}(1)$, e ciò avviene perché $S_4$ ha il sottogruppo normale $A_4$.

::: check chk:bpq-opening
1. Quali ordini minori di $60$ hanno tre fattori primi distinti?
2. La classe di $(1\ 2)(3\ 4)$ in $S_4$ ha $3$ elementi. Verifica la somma $\sum_\chi \chi(1)\chi(g) = 0$ in quel caso. Quali caratteri $\chi$ con $3 \nmid \chi(1)$ hanno $|\chi(g)| = \chi(1)$?
3. Usa il centro per dimostrare che un gruppo di ordine $p^a$ con $a \ge 2$ non è semplice.
:::
