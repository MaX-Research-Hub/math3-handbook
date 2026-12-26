---
title: Rappresentazioni e moduli sull'algebra di gruppo
source: content/A8-representations-of-finite-groups/01-representations-modules/index.md
source_hash: "3409664a"
translator: agent
reviewed_by: ""
---

Un triangolo equilatero ha sei simmetrie: tre rotazioni e tre riflessioni. Ciascuna è un'applicazione lineare del piano, quindi ciascuna ha una matrice $2 \times 2$, e il prodotto di due simmetrie ha come matrice il prodotto delle loro matrici. La @fig:rgal-opening mostra le sei matrici. Le stesse sei simmetrie permutano anche i tre vertici, e così agiscono su $\mathbb{R}^3$ mediante matrici di permutazione $3 \times 3$. In quanti modi un gruppo può agire per matrici, e che cosa ci dicono queste azioni sul gruppo?

::: figure fig:rgal-opening {fig=a8-rgal-opening width=0.95}
Le sei simmetrie del triangolo con vertici $1, 2, 3$. Ogni pannello mostra dove la simmetria manda i vertici etichettati, e la matrice $2 \times 2$ della simmetria nella base standard. La riga superiore contiene le rotazioni $1, r, r^2$, e la riga inferiore contiene le riflessioni $s_1, s_2, s_3$, dove $s_i$ fissa il vertice $i$.
:::

Questo capitolo introduce il linguaggio del libro. Una rappresentazione di un gruppo $G$ è un omomorfismo da $G$ alle applicazioni lineari invertibili di uno spazio vettoriale. Vediamo molti esempi: matrici di permutazione, la rappresentazione regolare, radici dell'unità per i gruppi ciclici, il quadrato, i quaternioni, e le rotazioni di un tetraedro e di un cubo. Le applicazioni equivarianti confrontano due rappresentazioni, e le rappresentazioni irriducibili sono quelle che non hanno parti più piccole. Mostriamo poi che una rappresentazione è la stessa cosa di un modulo sull'algebra di gruppo, così che i risultati di A6 si applicano. Costruiamo nuove rappresentazioni a partire da quelle vecchie, troviamo i vettori che il gruppo fissa, e determiniamo a mano tutte le rappresentazioni irriducibili di alcuni gruppi piccoli. Un pacchetto Go costruisce un gruppo dai suoi generatori e verifica se le matrici definiscono una rappresentazione.

## Obiettivi

Dopo questo capitolo saprai:

- scrivere una rappresentazione di un gruppo piccolo come matrici, verificarla e cambiare base;
- dare le rappresentazioni banale, segno, di permutazione, regolare e standard, e le rappresentazioni di $C_n$, $D_4$, $Q_8$, $A_4$ e $S_4$ di questo capitolo;
- stabilire se un'applicazione è un'applicazione equivariante e se un sottospazio è una sottorappresentazione, e dimostrare che una rappresentazione è irriducibile;
- passare tra rappresentazioni di $G$ su $k$ e moduli su $k[G]$, e usare il lemma di Schur;
- costruire il duale, il prodotto tensoriale e la rappresentazione su $\operatorname{Hom}(V, W)$, e trovare i vettori invarianti e i caratteri lineari;
- elencare tutte le rappresentazioni irriducibili di $C_n$, $C_2 \times C_2$, $S_3$ e $D_4$ su $\mathbb{C}$.

## Prerequisiti

Da A6 servono l'[[group-algebra|algebra di gruppo]] $k[G]$ e i suoi moduli (Capitolo 1), il [[dual-module|modulo duale]] (Capitolo 6) e i [[simple-module|moduli semplici]] con il [[schur-lemma|lemma di Schur]] (Capitolo 10). Da A3 servono le [[group-action|azioni di gruppo]], orbite e stabilizzatori (Capitolo 4), i [[dihedral-group|gruppi diedrali]] (Capitolo 1), il [[quaternion-group|gruppo dei quaternioni]] (Capitolo 2) e il [[commutator-subgroup|sottogruppo dei commutatori]] (Capitolo 3). Da A2 servono gli [[dual-space|spazi duali]] (Capitolo 3) e il [[tensor-product|prodotto tensoriale]] con il [[kronecker-product|prodotto di Kronecker]] (Capitolo 11).
