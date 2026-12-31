---
title: "Gruppi iperbolici"
source: content/G17-geometric-group-theory/04-hyperbolic-groups/index.md
source_hash: "4369a7d1"
translator: agent
reviewed_by: ""
---

In un triangolo grande nel piano il punto medio di un lato può essere lontano dagli altri due lati. In un albero questo è impossibile: ogni lato sta dentro gli altri due. Il piano iperbolico si comporta quasi come un albero. Per grande che sia un triangolo, ogni lato resta entro la distanza $0.8814$ dagli altri due (@fig:hypg-opening).

::: figure fig:hypg-opening {fig=g17-hypg-opening width=1.0}
Un triangolo nel piano, in un albero e nel modello del disco del piano iperbolico. La regione colorata è l'intorno di due lati, con raggio $1$ in (a) e $0.8814$ in (c). In (b) il terzo lato sta dentro gli altri due.
:::

Gromov prese questa proprietà dei triangoli come definizione. Ha senso per ogni spazio geodetico, quindi anche per il grafo di Cayley di un gruppo. Controlla le presentazioni del gruppo, il suo problema della parola, i suoi sottogruppi e la sua forma all'infinito.

## Obiettivi

Dopo questo capitolo potrai:

- stabilire per esempi se uno spazio è iperbolico, e calcolare una costante;
- dimostrare che una quasi-geodetica in uno spazio iperbolico resta vicina a una geodetica;
- risolvere il problema della parola in un gruppo iperbolico con l'algoritmo di Dehn;
- dimostrare che un gruppo non è iperbolico, per mezzo di un sottogruppo che contiene;
- trovare sottogruppi liberi con il lemma del ping-pong;
- usare il bordo di un gruppo iperbolico per distinguere i gruppi.

## Prerequisiti

Dal Capitolo 1 servono gli spazi geodetici (@def:wmet-geodesic-space), i grafi di Cayley e l'area di una parola e le funzioni di Dehn (@def:wmet-area, @def:wmet-dehn-function). Dal Capitolo 2 servono le quasi-isometrie (@def:qiso-quasi-isometry), il lemma di Švarc-Milnor (@thm:qiso-svarc-milnor), il piano iperbolico con la sua distanza (@prop:qiso-hyperbolic) e la tassellazione a ottagoni (@thm:qiso-octagon). La Sezione 4.7 usa gli spazi compatti e metrizzabili, e la Sezione 4.8 i complessi simpliciali (@def:shom-simplicial-complex).

Tutti gli spazi sono non vuoti. Per punti $x, y$ di uno spazio geodetico, $[x, y]$ è una geodetica da $x$ a $y$, e anche la sua immagine. Un enunciato su $[x, y]$ vale per ognuna di queste geodetiche. Per elementi di un gruppo $[a, b]$ è il commutatore. In un gruppo con un insieme finito $S$ di generatori $|g|$ è la lunghezza della parola, $B(r)$ è la palla di raggio $r$ attorno a $1$, e $\ell(w)$ è il numero di lettere di una parola $w$. Scrivi $d(p, A) = \inf_{a \in A} d(p, a)$ per un insieme $A$. La lettera $\delta$ è sempre la costante di uno spazio iperbolico, e scriviamo «la funzione di Dehn» a parole.
