---
title: Successioni esatte ed escissione
source: content/G5-algebraic-topology/07-exact-sequences-excision/index.md
source_hash: "8d052640"
translator: agent
reviewed_by: ""
---

Il Capitolo 6 ha definito l'omologia singolare e ha dimostrato che è un invariante omotopico, ma ha calcolato i gruppi solo per pochi spazi. La sfera $S^2$ è l'unione di due dischi che si incontrano in una fascia, e i dischi non hanno omologia ridotta. Da dove viene la classe di $H_2(S^2)$? Viene dalla fascia: un $2$-ciclo della sfera tagliato lungo la fascia lascia un $1$-ciclo nella fascia (@fig:exc-opening). Questo capitolo trasforma questo taglio in successioni esatte e con esse calcola l'omologia di sfere, superfici e molti altri spazi.

::: figure fig:exc-opening {fig=g5-exc-opening width=0.8}
La sfera come due calotte. La calotta $U$ sopra la circonferenza $z = -\frac{1}{2}$ e la calotta $V$ sotto la circonferenza $z = \frac{1}{2}$ si sovrappongono nella fascia $U \cap V$. Un $2$-ciclo $z$ della sfera si spezza in $u + v$ con $u$ in $U$ e $v$ in $V$, e $\partial u = -\partial v$ è un $1$-ciclo nella fascia che la percorre una volta.
:::

Due strumenti fanno il lavoro. Il primo è algebrico: una successione esatta breve di complessi di catene dà una successione esatta lunga in omologia. Il secondo è geometrico: il teorema di escissione, che afferma che l'omologia relativa non cambia quando togli un insieme che sta ben dentro il sottospazio. La sua dimostrazione taglia i simplessi singolari in pezzi piccoli con la suddivisione baricentrica. Insieme danno la successione di Mayer-Vietoris, l'omologia delle sfere in tutte le dimensioni e i teoremi classici di Brouwer sui punti fissi, sulla dimensione e sugli insiemi aperti.

La Sezione 7.1 richiama le successioni esatte di gruppi abeliani e calcola in modo intuitivo l'omologia di $S^2$. La Sezione 7.2 costruisce la successione esatta lunga, dimostra il lemma dei cinque e definisce l'omologia relativa. La Sezione 7.3 dimostra l'escissione, introduce le coppie buone e dimostra che l'omologia simpliciale e quella singolare coincidono, come promesso nella Sezione 6.7. La Sezione 7.4 calcola $\tilde{H}_k(S^n)$ e dimostra il teorema del punto fisso di Brouwer e l'invarianza della dimensione. La Sezione 7.5 costruisce la successione di Mayer-Vietoris e calcola l'omologia delle superfici, delle somme wedge e della circonferenza a quattro punti. La Sezione 7.6 introduce l'omologia locale e dimostra il teorema di separazione di Jordan-Brouwer e l'invarianza del dominio. La Sezione 7.7 confronta la successione esatta lunga con il lemma del serpente di A6.

## Obiettivi

Dopo questo capitolo potrai:

- seguire gli elementi in un diagramma di successioni esatte, costruire l'omomorfismo di connessione e usare il lemma dei cinque;
- scrivere la successione esatta lunga di una coppia e di una terna, e calcolare gruppi di omologia relativa;
- enunciare e usare il teorema di escissione, e sostituire una coppia buona con il suo quoziente;
- calcolare l'omologia di sfere, di sospensioni e di somme wedge, e dimostrare i teoremi di Brouwer sulle retrazioni e sui punti fissi;
- calcolare l'omologia con la successione di Mayer-Vietoris, a mano per il toro, la bottiglia di Klein e le superfici $M_g$ e $N_h$, e con il pacchetto Go `mayervietoris` per i complessi simpliciali;
- usare l'omologia locale per distinguere punti interni da punti di bordo, e applicare il teorema di Jordan-Brouwer e l'invarianza del dominio.

## Prerequisiti

Dal Capitolo 6 servono i complessi di catene, le applicazioni di catene e le omotopie di catene (@def:shom-chain-complex, @def:shom-chain-map, @prop:shom-chain-homotopy). Servono anche l'omologia singolare e ridotta (@def:shom-singular, @def:shom-reduced, @thm:shom-h0, @thm:shom-point), l'invarianza per omotopia con l'operatore prisma (@prop:shom-prism, @thm:shom-homotopy-invariance), il teorema di Hurewicz (@thm:shom-hurewicz) e i numeri di Betti (@def:shom-betti). Dal Capitolo 1 servono le [[deformation-retraction|retrazioni per deformazione]], le omotopie sui quozienti (@cor:htpy-quotient-homotopy), il cono e la sospensione (@prop:htpy-suspension-sphere) e la circonferenza a quattro punti. Dal Capitolo 3 servono i gruppi delle superfici (@prop:svk-surfaces). Da A2 e A4 servono le [[exact-sequence|successioni esatte]] e le [[split-exact-sequence|successioni esatte che si spezzano]] (@def:quo-exact-sequence, @thm:modh-split). Da N3 serve il [[lebesgue-number|numero di Lebesgue]] di un ricoprimento aperto (@thm:cpt-lebesgue-number).
