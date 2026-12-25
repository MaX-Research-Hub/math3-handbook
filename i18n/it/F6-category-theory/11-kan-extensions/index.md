---
title: Estensioni di Kan
source: content/F6-category-theory/11-kan-extensions/index.md
source_hash: "a46cb7d7"
translator: agent
reviewed_by: ""
---

Sia $H$ un sottogruppo di un gruppo $G$. Ogni $G$-insieme è un $H$-insieme quando si dimenticano gli elementi fuori da $H$. Nella direzione opposta, un $H$-insieme $X$ dà due $G$-insiemi: il $G$-insieme indotto $G \times_H X$ e il $G$-insieme coindotto $\operatorname{Hom}_H(G, X)$. Sono l'aggiunto sinistro e l'aggiunto destro della restrizione a $H$. Nel linguaggio dei funtori, un $G$-insieme è un funtore $\mathsf{B}G \to \mathsf{Set}$, e la restrizione è la composizione con l'inclusione $\mathsf{B}H \to \mathsf{B}G$.

La @fig:kan-induced mostra il $G$-insieme indotto per un sottogruppo di ordine $2$ in $S_3$.

::: figure fig:kan-induced {fig=f6-kan-induced width=0.95}
Il $S_3$-insieme indotto $G \times_H X$ per $H = \{e, s\}$ con $s = (1\,2)$, e $X = \{0, 1\}$ con $s$ che agisce come scambio. A sinistra: le $12$ coppie $(g, x)$, con una colonna per ogni $g \in S_3$ e le colonne di ogni classe laterale sinistra $g H$ affiancate. Un segmento unisce le due coppie $(g s, x)$ e $(g, s \cdot x)$ di una classe. A destra: le $6$ classi $[g, x]$ in $3$ blocchi, uno per ogni classe laterale $g H$, e l'azione di $t = (1\,2\,3)$, che sposta ogni blocco nel successivo. Il programma trova $6$ classi di $2$ coppie ciascuna, quindi $|G \times_H X| = [G : H] \, |X| = 3 \cdot 2$. Per l'azione banale di $H$ su $X$ trova $6$ classi in $2$ orbite.
:::

Un'estensione di Kan generalizza questa costruzione. Siano $K \colon \mathcal{C} \to \mathcal{D}$ e $F \colon \mathcal{C} \to \mathcal{E}$ funtori. L'estensione di Kan sinistra $\operatorname{Lan}_K F$ è un funtore $\mathcal{D} \to \mathcal{E}$ con una trasformazione $F \Rightarrow (\operatorname{Lan}_K F) \circ K$, che è universale tra tutte queste coppie, e l'estensione di Kan destra $\operatorname{Ran}_K F$ è duale. Colimiti, limiti, funtori aggiunti e il lemma di Yoneda sono tutti casi particolari, tanto che Mac Lane scrisse che tutti i concetti sono estensioni di Kan.

Il capitolo calcola le estensioni di Kan mediante una formula puntuale su categorie comma. Scrive ogni prefascio come colimite di prefasci rappresentabili, ed estende i funtori lungo l'immersione di Yoneda, il che dà il nervo e la realizzazione geometrica. I coend danno un'altra forma della formula.

Un pacchetto Go `kan` calcola categorie comma, estensioni di Kan di funtori verso insiemi finiti e $G$-insiemi indotti, e verifica le proprietà universali.

## Obiettivi

Dopo questo capitolo sei in grado di:

- costruire il $G$-insieme indotto e quello coindotto di un $H$-insieme, e contarne gli elementi;
- definire le estensioni di Kan sinistre e destra, e dimostrare che sono aggiunti della restrizione lungo un funtore;
- calcolare un'estensione di Kan mediante la formula puntuale su una categoria comma;
- dimostrare che funtori aggiunti, colimiti, limiti e funtori rappresentabili sono estensioni di Kan;
- scrivere un prefascio come colimite di rappresentabili, ed estendere un funtore lungo l'immersione di Yoneda;
- definire end e coend, e scrivere trasformazioni naturali come un end;
- calcolare estensioni di Kan di funtori tra categorie finite con un programma.

## Prerequisiti

Il capitolo usa [[group-action|azioni di gruppo]] e [[coset|classi laterali]] da A3 (@def:act-action, @def:cos-left-coset, @def:cos-index), e azioni come funtori (@prop:fnt-actions). Usa [[functor-category|categorie di funtori]] e whiskering (@def:fnt-functor-category, @def:fnt-horizontal), e [[categorical-colimit|colimiti]] e limiti (@def:lim-limit, @prop:lim-set, @thm:lim-pointwise). Usa [[adjunction|aggiunzioni]] con frecce universali (@def:adj-adjunction, @thm:adj-universal-arrows). Usa anche [[comma-category|categorie comma]] (@def:aft-comma), il [[yoneda-lemma|lemma di Yoneda]] (@thm:yon-lemma) e la [[category-of-elements|categoria degli elementi]] (@def:yon-elements).
