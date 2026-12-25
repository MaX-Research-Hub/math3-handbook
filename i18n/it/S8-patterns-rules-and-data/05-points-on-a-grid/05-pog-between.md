---
title: Punti tra le linee
source: content/S8-patterns-rules-and-data/05-points-on-a-grid/05-pog-between.md
source_hash: "085dc893"
translator: agent
reviewed_by: ""
---

Un punto non deve per forza stare dove due linee si incrociano. Nella @fig:pog-between, il punto $A$ è a metà tra 2 e 3 in orizzontale, sulla linea orizzontale dell'1. Quindi le sue coordinate sono $(2.5, 1)$. Le coordinate possono essere numeri decimali o frazioni, come su una linea dei numeri.

::: figure fig:pog-between {fig=s8-pog-between width=0.8}
Punti tra le linee: $A(2.5, 1)$, $B(1, 3.5)$ e $C(4.5, 2.5)$. Il punto $M(3, 4)$ è a metà tra $(1, 4)$ e $(5, 4)$.
:::

Il punto $C$ è a metà tra due linee verticali e a metà tra due linee orizzontali. Le sue coordinate sono $(4.5, 2.5)$ e sta proprio in mezzo a un quadretto della griglia.

::: example ex:pog-halfway (Il punto a metà)
I punti $(1, 4)$ e $(5, 4)$ stanno sulla stessa linea orizzontale. Il numero a metà tra 1 e 5 è 3, perché $1 + 5 = 6$ e $6 \div 2 = 3$. Quindi il punto a metà è $M(3, 4)$, come nella @fig:pog-between. Verifica: dista 2 quadretti da ciascuno dei due estremi.
:::

::: pitfall pit:pog-half-square (Una metà dalla parte sbagliata)
Ben segna $(2.5, 1)$ a 2 in orizzontale e 1.5 in verticale. La metà appartiene alla prima coordinata, quindi va in orizzontale. Il punto è a metà tra 2 e 3 in orizzontale, sulla linea orizzontale dell'1.
:::

## Gioco: Navi nascoste

Ogni giocatore ha bisogno di carta quadrettata e una matita, e si gioca in due.

1. Ogni giocatore disegna due griglie da 0 a 6 sia in orizzontale che in verticale: una per le proprie navi e una per i propri tiri. La @fig:pog-ships mostra le due griglie.
2. Ogni giocatore nasconde 3 navi sui punti d'incrocio della propria griglia: una nave di 3 punti, una nave di 2 punti e una nave di 1 punto. Ogni nave sta su una linea dritta, in orizzontale o in verticale. Nessuno mostra la propria griglia.
3. Si tira a turno. Chi tira dice un punto, per esempio «$(4, 2)$». L'altro giocatore dice «colpito» se una delle sue navi è su quel punto, oppure «mancato» se non c'è.
4. Segna ogni tiro sulla tua griglia dei tiri: una croce per un tiro a segno e un cerchio per un tiro mancato.
5. Vince il primo giocatore che colpisce tutti i punti delle navi dell'avversario.

::: figure fig:pog-ships {fig=s8-pog-ships width=1}
Una partita di «Navi nascoste» in corso. (a) Le navi di Kim. (b) I tiri di Kim contro le navi di Ben, con croci per i tiri a segno e cerchi per quelli mancati.
:::

::: check chk:pog-between
1. Segna i punti $(0.5, 2)$, $(3, 1.5)$ e $(5.5, 5.5)$.
2. Trova il punto a metà tra $(2, 3)$ e $(2, 9)$.
3. Nella @fig:pog-ships (b), Kim ha colpito $(4, 2)$ e $(4, 3)$. Quali punti dovrebbe provare adesso? Spiega.
:::
