---
title: La classificazione dei gruppi di Lie compatti
source: content/G12-lie-groups/10-compact-classification/index.md
source_hash: "1cdd6bd2"
translator: agent
reviewed_by: ""
---

Prendi le coppie di quaternioni unitari, quindi il gruppo $SU(2) \times SU(2)$. Il suo centro ha solo quattro elementi, $(\pm1, \pm1)$, e questi quattro formano un gruppo con cinque sottogruppi. Se dividiamo per uno dei cinque, otteniamo un gruppo compatto connesso. Tutti e cinque i risultati hanno la stessa algebra di Lie, di dimensione $6$. Quanti gruppi diversi ci sono allora? La @fig:ccls-opening mostra la risposta: ce ne sono quattro, perché due dei cinque sono immagini speculari l'uno dell'altro.

::: figure fig:ccls-opening {fig=g12-ccls-opening width=1.0}
(i cinque sottogruppi del centro di $SU(2) \times SU(2)$ e i quozienti per essi. I punti pieni sono gli elementi del sottogruppo. Il secondo e il terzo quoziente sono isomorfi, per lo scambio dei due fattori. Quindi l'algebra di Lie di $SU(2) \times SU(2)$ appartiene a quattro gruppi compatti connessi.)
:::

Due dei quattro sono $SO(4)$ e $SO(3) \times SU(2)$. Tutti e due hanno gruppo fondamentale $\mathbb{Z}/2$ e un centro di ordine $2$, ma non sono isomorfi. Quindi l'algebra di Lie, il centro e il gruppo fondamentale insieme non determinano il gruppo. Che cosa lo determina?

La risposta di questo capitolo è un piccolo dato in un reticolo. Un toro massimale $T$ ha un reticolo di caratteri e un reticolo di sottogruppi a un parametro chiusi. Nel primo stanno le radici, nel secondo le coradici. Questi due reticoli con i loro insieme finiti costituiscono il dato radicale di $G$. Dimostriamo che il dato radicale determina un gruppo compatto connesso, e che ogni dato radicale si realizza. Per quattro dei tipi eccezionali, la seconda parte si basa su un teorema di Serre che l'A9 enuncia senza dimostrazione. Quindi un elenco di diagrammi e reticoli descrive tutti i gruppi compatti connessi.

La Sezione 10.2 mostra che un gruppo compatto connesso è un toro per parti semplici, diviso per un gruppo finito. La Sezione 10.3 legge il gruppo fondamentale e il centro dai reticoli. La Sezione 10.4 costruisce una forma compatta per ogni algebra di Lie complessa semisemplice. Le Sezioni 10.5 e 10.6 definiscono il dato radicale e dimostrano la classificazione. La Sezione 10.7 dà la tabella dei gruppi semplici. La Sezione 10.8 costruisce a mano un gruppo eccezionale: $G_2$ è il gruppo delle simmetrie degli ottonioni, che sono $\mathbb{R}^8$ con una moltiplicazione. Nella Sezione 10.9 un calcolatore trova gli invarianti di un gruppo a partire dai suoi interi.

Il Capitolo 11 usa la forma compatta della Sezione 10.4 per studiare i gruppi che non sono compatti.

## Obiettivi

Dopo questo capitolo potrai:

- scrivere un gruppo compatto connesso come un toro per un gruppo semplicemente connesso, diviso per un gruppo finito;
- calcolare il gruppo fondamentale e il centro dalle radici e dalle coradici;
- elencare tutti i gruppi compatti connessi con una data algebra di Lie;
- trovare la forma compatta di un'algebra di Lie complessa semisemplice;
- decidere dai dati radicali se due gruppi sono isomorfi, e trovare il duale di un dato radicale;
- moltiplicare gli ottonioni, e spiegare perché il loro gruppo di simmetrie ha dimensione $14$.

## Prerequisiti

Capitoli da 1 a 6, 8 e 9. Dall'A9 Capitolo 4: la forma di Killing. Dall'A9 Capitoli da 6 a 9: radici, sistemi di radici, gruppi di Weyl e diagrammi di Dynkin. Dall'A9 Capitolo 11: il reticolo dei pesi. Da G5 Capitolo 4: rivestimenti. Dall'A4 Capitolo 9: la forma normale di Smith.
