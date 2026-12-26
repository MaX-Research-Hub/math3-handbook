---
title: Prodotti diretti e semidiretti
source: content/A3-groups/07-products/index.md
source_hash: "395daf86"
translator: agent
reviewed_by: ""
---

Disegna un triangolo di frecce per una rotazione $r$ di ordine 3, e un secondo triangolo accanto ad esso. Collega ogni vertice del primo triangolo a un vertice del secondo con un raggio, per un elemento $s$ di ordine 2. Se le frecce di entrambi i triangoli ruotano nello stesso verso, come a sinistra nella @fig:sdp-opening, allora $s$ commuta con $r$ e il grafo è il grafo di Cayley di $\mathbb{Z}/3 \times \mathbb{Z}/2 \cong \mathbb{Z}/6$. Se le frecce del secondo triangolo ruotano nel verso opposto, come a destra, allora attraversare un raggio inverte la rotazione: $s r s^{-1} = r^{-1}$. Il grafo è il grafo di Cayley di $S_3$. Entrambi i gruppi sono costruiti con gli stessi due pezzi, $\mathbb{Z}/3$ e $\mathbb{Z}/2$, e differiscono solo per il modo in cui il secondo pezzo agisce sul primo.

::: figure fig:sdp-opening {fig=a3-sdp-opening width=0.85}
Due grafi di Cayley con i generatori $r$, a tratto continuo, e $s$, tratteggiato. A sinistra: $\mathbb{Z}/3 \times \mathbb{Z}/2$, in cui entrambi i triangoli ruotano nello stesso verso. A destra: $S_3 \cong \mathbb{Z}/3 \rtimes \mathbb{Z}/2$, in cui il triangolo esterno ruota nel verso opposto, perché $s r s^{-1} = r^{-1}$.
:::

Questo capitolo rende precisa questa immagine. Il prodotto diretto mette due gruppi fianco a fianco senza interazione. Il prodotto semidiretto permette a un gruppo di agire sull'altro tramite automorfismi, come $s$ agisce su $\langle r \rangle$ per inversione. Riconosciamo entrambi all'interno di un dato gruppo, tramite un sottogruppo normale e un complemento. Ci chiediamo poi quali azioni danno lo stesso gruppo, e classifichiamo i gruppi di ordine $pq$ per primi $p < q$. Non ogni gruppo è costruito in questo modo: $\mathbb{Z}/4$ e il gruppo dei quaternioni $Q_8$ non sono prodotti di sottogruppi più piccoli, e conducono al problema delle estensioni. Il capitolo si conclude con i prodotti intrecciati, che descrivono le simmetrie di un cubo in ogni dimensione e le posizioni del Rubik.

## Obiettivi

Dopo questo capitolo saprai:

- calcolare in un prodotto diretto, trovare l'ordine di un elemento e decidere se $\mathbb{Z}/m \times \mathbb{Z}/n$ è ciclico;
- riconoscere un gruppo come prodotto diretto interno di due sottogruppi normali;
- moltiplicare in un prodotto semidiretto $N \rtimes_\varphi H$ e riconoscerlo a partire da un sottogruppo normale e un complemento;
- scrivere $D_n$, $S_n$, il gruppo affine di $\mathbb{Z}/p$ e le isometrie del piano come prodotti semidiretti;
- decidere quando due azioni danno prodotti isomorfi ed elencare i gruppi di ordine $pq$;
- decidere se un'estensione si spezza ed enunciare il teorema di Schur-Zassenhaus;
- calcolare in un prodotto intrecciato e usarlo per descrivere le simmetrie del cubo e le posizioni del Rubik.

## Prerequisiti

Da F1 servono il teorema cinese dei resti (@thm:chinese-remainder) e la funzione di Eulero (@def:euler-phi). Da A1 servono le [[orthogonal-matrix|matrici ortogonali]] (@def:orthogonal-matrix). Dai Capitoli 1-6 servono i [[dihedral-group|gruppi diedrali]], i gruppi $U(n)$, i [[normal-subgroup|sottogruppi normali]] e i [[quotient-group|gruppi quoziente]], gli [[automorphism|automorfismi]] e il primo teorema di isomorfismo, il teorema di Cauchy, i teoremi di Sylow e il segno di una permutazione.
