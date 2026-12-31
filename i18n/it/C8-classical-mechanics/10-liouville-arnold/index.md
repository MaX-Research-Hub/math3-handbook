---
title: Il teorema di Liouville-Arnold
source: content/C8-classical-mechanics/10-liouville-arnold/index.md
source_hash: "977b2c9b"
translator: agent
reviewed_by: ""
---

Un pianeta ritorna al suo posto dopo un periodo. La curva della @fig:larn-opening non ritorna mai, ma non è priva di ordine: ha due frequenze e riempie uniformemente un rettangolo. Un corpo rigido libero si muove in modo analogo. Le traiettorie del pendolo doppio nel Capitolo 2 sembrano diverse: due moti con condizioni iniziali quasi identiche si separano rapidamente. Che cosa fa la differenza?

::: figure fig:larn-opening {fig=c8-larn-opening width=0.95}
Moto di due oscillatori che non agiscono l'uno sull'altro, nel piano di $q^1$ e $q^2$. (a) Le frequenze sono $1$ e $2$. L'orbita si chiude dopo il tempo $2\pi$. (b) Le frequenze sono $1$ e $\sqrt2$, fino al tempo $80$. L'orbita non si chiude mai e si avvicina a ogni punto del rettangolo.
:::

La risposta di questo capitolo è un conteggio. Un sistema con $n$ gradi di libertà che possiede $n$ integrali indipendenti in involuzione si muove su tori di dimensione $n$. Con angoli opportuni ogni moto su un toro di questo tipo è una retta percorsa con velocità costante. Questo è il teorema di Liouville-Arnold. Le aree di $n$ curve chiuse sui tori danno i momenti migliori. Sono le variabili d'azione, e trasformano le equazioni di Hamilton in $I' = 0$ e $\varphi' = \nu(I)$.

## Obiettivi

Dopo questo capitolo potrai:

- decidere se funzioni date rendono integrabile un sistema, e trovare dove sono dipendenti;
- spiegare perché un insieme di livello regolare compatto di $n$ integrali è un toro;
- trovare una base di un sottogruppo discreto di $\mathbb{R}^n$;
- dire quali moti su un toro sono periodici, quali sono densi, e calcolare le loro medie nel tempo;
- calcolare le azioni come aree, e i periodi come derivate delle azioni, a mano e al calcolatore;
- costruire le variabili azione-angolo, e indicare dove non esistono;
- trovare le frequenze di un campo centrale, e spiegare perché il problema di Keplero ne ha solo una.

## Prerequisiti

Dal Capitolo 8 servono la parentesi di Poisson (@def:cano-poisson-bracket), la @prop:cano-bracket-fields e le coordinate canoniche (@def:cano-canonical-coordinates). Dal Capitolo 1 servono il potenziale efficace (@def:nwtn-effective-potential) e il periodo del pendolo (@prop:nwtn-pendulum-period). Da G4 servono gli insiemi di livello regolari (@thm:sie-regular-level-set), le sezioni locali di submersioni (@thm:sie-submersion-sections), i campi completi (@thm:vff-compact-complete), i flussi che commutano (@thm:vff-commuting-flows), le azioni lisce di [[lie-group|gruppi di Lie]] (@def:lgp-smooth-action) e il lemma di Poincaré (@thm:drc-poincare-lemma). La Sezione 10.5 usa il teorema di Stone-Weierstrass di N3 (@thm:sw-complex).
