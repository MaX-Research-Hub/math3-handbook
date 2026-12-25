---
title: Note
source: content/S23-vectors-and-complex-numbers/07-complex-plane/notes.md
source_hash: "b6e340fa"
translator: agent
reviewed_by: ""
---

## Storia

Caspar Wessel, nato nel 1745 in Norvegia, era un topografo e lavorò al rilevamento della Danimarca per l'Accademia Reale Danese. Nel 1796 aveva finito, e il risultato fu la prima carta accurata del paese [@oconnor2000e]. Dal lavoro di rilevamento nacque un articolo sulle direzioni nel piano, presentato all'Accademia Reale Danese il 10 marzo 1797 e pubblicato nel 1799. L'articolo dava per la prima volta un significato geometrico ai numeri complessi. Secondo lo storico Michael Crowe, Wessel fu la prima persona a sommare vettori [@oconnor2000e].

Quasi nessuno notò l'articolo. Jean-Robert Argand riscoprì la stessa rappresentazione nel 1806 e Carl Friedrich Gauss nel 1831. Solo nel 1895 Juel attirò l'attenzione sull'articolo di Wessel e una traduzione francese apparve nel 1897 [@oconnor2000e]. Molti libri chiamano ancora il piano complesso il [diagramma di Argand]{.idx} o il piano di Gauss.

## Dove porta questo capitolo

Il Capitolo 8 misura la direzione del punto $z$ con un angolo, l'argomento, e scrive $z = |z|(\cos\theta + i\sin\theta)$. Allora la regola $|zw| = |z|\,|w|$ di questo capitolo ha una compagna per gli angoli, e ogni moltiplicazione diventa una rotazione e una dilatazione, come per $i$ nella Sezione 4. Il Capitolo 10 colloca le soluzioni di $z^n = 1$ sulla circonferenza $|z| = 1$ come vertici di un poligono regolare, e il Capitolo 11 usa le circonferenze nel piano per dimostrare che ogni polinomio ha una radice complessa.

All'università, la stessa rappresentazione è il punto di partenza dell'analisi complessa, dove le funzioni di $z$ sono viste come trasformazioni del piano. La disuguaglianza triangolare e la distanza $|z - w|$ rendono $\mathbb{C}$ uno spazio metrico. Nella libreria Lean di questo libro, il modulo di $z$ è scritto $\lVert z \rVert$, la norma.

## Altri libri

Needham [@needham2023, Capitolo 1] costruisce la geometria dei numeri complessi con molte figure e va molto più avanti. Nahin [@nahin2010, Capitolo 3] racconta come Wessel, Argand e Gauss scoprirono la rappresentazione. Andreescu e Andrica [@andreescu2005, Capitolo 3] hanno molti problemi sui numeri complessi in geometria, a livello di gara.
