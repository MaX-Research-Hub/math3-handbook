---
title: Punti e figure che scivolano
source: content/S8-patterns-rules-and-data/05-points-on-a-grid/04-pog-move.md
source_hash: "f5ef128e"
translator: agent
reviewed_by: ""
---

Il punto di Kim è in $(2, 1)$. Lo fa scivolare di 3 quadretti verso destra e di 2 quadretti verso l'alto. Il punto arriva in $(5, 3)$. La prima coordinata è aumentata di 3 e la seconda coordinata è aumentata di 2.

::: proposition prop:pog-slide (Fai scivolare un punto)
Quando fai scivolare un punto di $a$ quadretti verso destra e di $b$ quadretti verso l'alto, aggiungi $a$ alla sua prima coordinata e $b$ alla sua seconda coordinata. Per farlo scivolare a sinistra o in basso, sottrai invece di aggiungere.
:::

::: proof (Perché funziona)
Ogni quadretto verso destra è uno in più in orizzontale, quindi la prima coordinata aumenta di 1 per ogni quadretto: di $a$ in tutto. Uno spostamento verso destra non cambia l'altezza. Allo stesso modo, lo spostamento verso l'alto aggiunge $b$ alla seconda coordinata e non cambia la prima coordinata.
:::

Per far scivolare una figura, fai scivolare ogni suo vertice nello stesso modo e unisci i nuovi vertici nello stesso ordine. La @fig:pog-move mostra un triangolo che scivola di 4 quadretti verso destra e di 1 quadretto verso l'alto.

::: figure fig:pog-move {fig=s8-pog-move width=0.9}
Il triangolo con vertici $(1, 1)$, $(3, 1)$ e $(1, 4)$ scivola di 4 verso destra e di 1 verso l'alto. I suoi nuovi vertici sono $(5, 2)$, $(7, 2)$ e $(5, 5)$. Ogni vertice si muove lungo la stessa freccia.
:::

::: example ex:pog-slide-triangle (Fai scivolare un triangolo)
Nella @fig:pog-move, il vertice $(1, 1)$ va in $(1 + 4, 1 + 1) = (5, 2)$. Il vertice $(3, 1)$ va in $(7, 2)$ e il vertice $(1, 4)$ va in $(5, 5)$. Il nuovo triangolo ha la stessa dimensione e la stessa forma di quello di partenza: uno spostamento così non deforma la figura e non la ruota.
:::

::: example ex:pog-slide-back (Fai scivolare a sinistra e in basso)
Fai scivolare il punto $(6, 5)$ di 2 quadretti a sinistra e di 3 quadretti in basso. Sottrai: $(6 - 2, 5 - 3) = (4, 2)$.
:::

::: pitfall pit:pog-both-first (Entrambi i numeri sulla prima coordinata)
Per far scivolare $(2, 1)$ di 3 verso destra e di 2 verso l'alto, Ben aggiunge entrambi i numeri alla prima coordinata e ottiene $(7, 1)$. Lo spostamento verso l'alto cambia la seconda coordinata. La risposta giusta è $(5, 3)$.
:::

::: check chk:pog-move
1. Sposta $(3, 4)$ di 5 quadretti a destra e di 1 quadretto in alto.
2. Sposta $(8, 6)$ di 3 quadretti a sinistra e di 6 quadretti in basso. Dove arriva?
3. Uno spostamento porta $(1, 2)$ in $(4, 7)$. Dove porta $(2, 2)$ lo stesso spostamento?
:::
