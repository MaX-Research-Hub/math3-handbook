---
title: Coomologia e il teorema dei coefficienti universali
source: content/G5-algebraic-topology/09-cohomology/index.md
source_hash: "f85dfa84"
translator: agent
reviewed_by: ""
---

Assegna un numero a ogni lato di un grafo, in modo che attorno a ogni triangolo la somma sia $0$. Ogni numero è la differenza di due valori agli estremi del lato? Su un disco la risposta è sì. Su una corona circolare la risposta può essere no, a causa del buco (@fig:coh-opening). Funzioni di questo tipo sulle catene di uno spazio danno i suoi gruppi di coomologia, oggetto di questo capitolo.

::: figure fig:coh-opening {fig=g5-coh-opening width=0.7}
Una funzione $f$ sui dodici lati della corona circolare $\mathcal{K}$. La freccia di ogni lato va dal suo vertice minore al suo vertice maggiore. Attorno a ognuno dei sei triangoli la somma dei valori è $0$, con un segno $-1$ per ogni lato percorso contro la sua freccia. Attorno al triangolo interno $3, 4, 5$ la somma è $-1$.
:::

La coomologia parte dalle stesse catene dell'omologia, con il funtore $\operatorname{Hom}(\cdot, G)$. Il teorema dei coefficienti universali calcola $H^n(X; G)$ a partire da $\operatorname{Hom}(H_n(X), G)$ e $\operatorname{Ext}(H_{n-1}(X), G)$. Una classe di grado $1$ è un'applicazione verso la circonferenza, e il Capitolo 10 moltiplica le classi in un anello.

Le Sezioni da 9.1 a 9.3 costruiscono le cocatene, il prodotto tensoriale, $\operatorname{Ext}$ e $\operatorname{Tor}$. La Sezione 9.4 definisce la coomologia singolare, la Sezione 9.5 dimostra i teoremi dei coefficienti universali e la Sezione 9.6 calcola esempi. La Sezione 9.7 classifica le applicazioni verso la circonferenza, e la Sezione 9.8 le mette in relazione con F6.

## Obiettivi

Dopo questo capitolo potrai:

- calcolare cocatene, cobordi e coomologia simpliciale dalle matrici di bordo trasposte;
- calcolare prodotti tensoriali, $\operatorname{Hom}$, $\operatorname{Ext}$ e $\operatorname{Tor}$ di gruppi abeliani finitamente generati;
- definire la coomologia singolare e usare le sue successioni esatte lunghe, l'escissione e la successione di Mayer-Vietoris;
- enunciare e dimostrare i teoremi dei coefficienti universali per la coomologia e per l'omologia, e usarli per passare da un gruppo di coefficienti all'altro;
- calcolare la coomologia di sfere, superfici, spazi proiettivi e spazi lenticolari, a mano e con il pacchetto Go `cohomology`;
- descrivere le applicazioni da un complesso CW alla circonferenza a meno di omotopia con $H^1(X; \mathbb{Z})$.

## Prerequisiti

Dal Capitolo 6 ti servono i complessi di catene e l'omologia singolare (@def:shom-chain-complex, @prop:shom-prism, @thm:shom-hurewicz, @prop:shom-rp2). Dal Capitolo 7 ti servono la successione esatta lunga, le catene piccole e la successione di Mayer-Vietoris (@thm:exc-long-exact, @prop:exc-small-chains, @thm:exc-mayer-vietoris), e dal Capitolo 8 ti serve l'omologia cellulare (@thm:cell-cellular-singular). Dai Capitoli da 2 a 4 ti servono il grado di un laccio, gli alberi massimali e il criterio di sollevamento (@def:fgrp-loop-degree, @thm:svk-graph-free, @thm:covr-lifting-criterion). Da A2 ti servono il [[tensor-product|prodotto tensoriale]] (@def:tp-tensor-product) e il [[zorns-lemma|lemma di Zorn]] (@thm:fld-zorn). Da A3 e da A4 ti servono i [[free-abelian-group|gruppi abeliani liberi]], il teorema di struttura (@thm:fab-structure), le [[split-exact-sequence|successioni esatte che si spezzano]] (@thm:modh-split) e la forma normale di Smith (@thm:snf-smith).
