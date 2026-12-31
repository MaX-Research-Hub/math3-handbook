---
title: Tori massimali e gruppo di Weyl
source: content/G12-lie-groups/08-maximal-tori/index.md
source_hash: "6774494f"
translator: agent
reviewed_by: ""
---

Sposta di una posizione le cinque coordinate di un vettore in $\mathbb{R}^5$, mettendo in prima l'ultima. Questa applicazione $Q$ conserva tutte le lunghezze e il suo determinante è $1$. Quindi è una rotazione. Ma ruota di quali angoli? La @fig:mtor-opening lo mostra: $\mathbb{R}^5$ è la somma di una retta fissata da $Q$ e di due piani perpendicolari. Nel primo piano $Q$ ruota di $72^\circ$, nel secondo di $144^\circ$.

::: figure fig:mtor-opening {fig=g12-mtor-opening width=1.0}
La traslazione ciclica $Q$ delle coordinate di $\mathbb{R}^5$. I vettori unitari $\mathbf{e}_0, \dots, \mathbf{e}_4$ sono proiettati sui due piani fissati da $Q$, e ogni freccia va da $\mathbf{e}_j$ a $Q\mathbf{e}_j = \mathbf{e}_{j+1}$. A sinistra: una rotazione di $72^\circ$. A destra: una rotazione di $144^\circ$.
:::

Ogni rotazione di $\mathbb{R}^5$ ha questa forma. Bastano quindi due angoli per descriverla, a meno della scelta degli assi. Le rotazioni con piani fissi formano un toro $T$ di dimensione $2$ dentro il gruppo $SO(5)$ di dimensione $10$. Ogni elemento di $SO(5)$ è coniugato a un elemento di $T$. E due elementi di $T$ sono coniugati esattamente quando un gruppo finito di otto simmetrie manda uno nell'altro.

In questo capitolo dimostriamo la stessa cosa per tutti i gruppi compatti connessi. La Sezione 8.2 definisce i tori massimali, e la Sezione 8.3 il gruppo finito $W$ che agisce su un tale toro. La Sezione 8.4 mostra che i coniugati di un toro massimale riempiono il gruppo. La dimostrazione conta quante volte un'applicazione ricopre $G$. Poi troviamo gli centralizzatori e le classi di coniugio. Le Sezioni 8.6 e 8.7 introducono le radici di A9 e mostrano che $W$ è il gruppo generato dalle riflessioni nelle radici. La Sezione 8.8 calcola tutto questo per i gruppi classici, e la Sezione 8.9 fa trovare il toro a un computer.

Il Capitolo 9 scrive l'integrale su $G$ come integrale su $T$ e ne ricava tutti i caratteri irriducibili.

## Obiettivi

Dopo questo capitolo potrai:

- trovare i piani e gli angoli di una rotazione;
- decidere se un elemento di un toro genera un sottogruppo denso;
- calcolare il gruppo di Weyl di un toro massimale, per i gruppi classici a mano;
- dire quando due elementi di un gruppo compatto connesso sono coniugati;
- leggere le radici, le coradici e il centro di un gruppo compatto dal suo toro;
- trovare un toro massimale e le radici con un computer.

## Prerequisiti

Capitoli da 1 a 6. Da G4 Capitolo 10: il grado di un'applicazione. Dall'A2 Capitolo 9: operatori normali. Dall'A9 Capitoli da 6 a 8: radici, sistemi di radici e relativi gruppi di Weyl.
