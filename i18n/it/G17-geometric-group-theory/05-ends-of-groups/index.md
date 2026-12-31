---
title: "Estremità dei gruppi"
source: content/G17-geometric-group-theory/05-ends-of-groups/index.md
source_hash: "89ca006b"
translator: agent
reviewed_by: ""
---

Immagina una strada infinita in tutte e due le direzioni e chiudine un pezzo in mezzo. Restano due parti infinite. Ora prendi un piano infinito e rimuovi un disco. Resta una sola parte, per grande che sia il disco. In un albero infinito che ramifica in ogni vertice le parti aumentano sempre di più al crescere del disco (@fig:gend-opening).

::: figure fig:gend-opening {fig=g17-gend-opening width=1.0}
I grafi di Cayley di $\mathbb{Z}$, $\mathbb{Z}^2$ e $F_2$ senza la palla di raggio $1$. I vertici rimossi sono cavi. In $\mathbb{Z}$ restano due parti infinite, in $\mathbb{Z}^2$ una, e in $F_2$ dodici.
:::

Il numero di parti che restano infinite è il numero di *estremità*. È lo stesso per ogni insieme finito di generatori di un gruppo. Un gruppo finitamente generato ha $0$, $1$, $2$ oppure infinite estremità, e niente di intermedio. Se ci sono almeno due estremità, allora pochi lati tagliano il grafo di Cayley in due sponde infinite. Da questi tagli costruiamo un albero su cui il gruppo agisce. Questo è il teorema principale del capitolo.

## Obiettivi

Dopo questo capitolo potrai:

- determinare le estremità di un grafo e dimostrare che una quasi-isometria li conserva;
- dimostrare che un gruppo ha una sola estremità, con cammini attorno a un insieme finito;
- riconoscere i gruppi con due estremità come i gruppi che contengono $\mathbb{Z}$ con indice finito;
- trovare i tagli stretti di un grafo di Cayley e contare i lati ai quattro angoli di due tagli;
- costruire un albero a partire da un insieme di tagli annidati e descrivere l'azione del gruppo su di esso.

## Prerequisiti

Servono i grafi di Cayley (@def:cos-cayley-graph), gli alberi (@def:svk-graph), i prodotti liberi (@def:svk-free-product), la metrica delle parole (@def:wmet-word-metric) e gli esempi della @sec:wmet-gallery. Dal Capitolo 2 servono le quasi-isometrie (@def:qiso-quasi-isometry) e il lemma di Švarc e Milnor (@thm:qiso-svarc-milnor). La Sezione 5.3 usa l'insieme di Cantor (@def:cpt-cantor-set).

In questo capitolo un *grafo* è connesso, ha almeno un vertice e non ha lati multipli. I suoi lati hanno lunghezza $1$. È *localmente finito* se ogni vertice ha solo un numero finito di lati. $V$ è l'insieme dei vertici e $d$ è la distanza su $V$. Un insieme di vertici è *connesso* se due qualsiasi suoi punti sono uniti da un cammino interno all'insieme. Per un insieme finito di generatori $S$ di un gruppo $G$ usiamo il grafo di Cayley semplice della @sec:wmet-graph, per cui un elemento di ordine $2$ in $S$ dà un solo lato e non due. Il gruppo $G$ agisce sul grafo da sinistra, e questa azione sui vertici è libera.
