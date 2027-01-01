---
title: Note
source: content/C5-data-analysis/10-random-projections/notes.md
source_hash: "e6113308"
translator: agent
reviewed_by: ""
---

## Storia

W. Johnson e J. Lindenstrauss dimostrarono il lemma nel 1984 come passo di una questione sull'estensione di applicazioni lipschitziane [@johnson1984]. La loro applicazione era la proiezione ortogonale su un sottospazio casuale, riscalata, e la loro costante non era esplicita. P. Frankl e H. Maehara diedero una dimostrazione più breve nel 1988, con un numero esplicito di righe [@frankl1988]. La disuguaglianza di W. Hoeffding per somme limitate risale al 1963 [@hoeffding1963].

P. Indyk e R. Motwani usarono matrici gaussiane nel 1998 e fecero del lemma uno strumento per la ricerca di vicini approssimati [@indyk1998]. S. Dasgupta e A. Gupta diedero una dimostrazione elementare per un sottospazio casuale nel 2003, con la costante del @thm:jll-lemma [@dasgupta2003]. La dimostrazione gaussiana di questo capitolo dà la stessa costante. Nello stesso anno D. Achlioptas mostrò che i segni e i segni sparsi funzionano altrettanto bene [@achlioptas2003], e N. Ailon e B. Chazelle introdussero la trasformazione veloce [@ailon2009].

T. Sarlós applicò il lemma a interi sottospazi nel 2006 e risolse problemi ai minimi quadrati e a basso rango su sketch [@sarlos2006]. K. Larsen e J. Nelson mostrarono nel 2017 che il numero di righe del lemma è il minimo possibile a meno di un fattore costante, per ogni applicazione, lineare o no [@larsen2017].

## Dove porta

Il capitolo sui metodi kernel approssima un kernel con prodotti scalari di caratteristiche casuali. Il volume C26 Algebra lineare numerica randomizzata sviluppa gli sketch della @sec:jll-sketch: immersioni veloci e sparse, campionamento di righe e sketch per l'approssimazione a basso rango. Il volume P3 Teoria della probabilità tratta la concentrazione della misura, di cui le stime della coda di questo capitolo sono l'inizio.

## Altri libri

R. Vershynin [@vershynin2018] costruisce la teoria delle variabili sub-gaussiane, delle reti e delle matrici aleatorie, con il teorema di Gordon e molte applicazioni nella scienza dei dati. A. Blum, J. Hopcroft e R. Kannan [@blumhopcroftkannan2020] dimostrano il lemma e la concentrazione della lunghezza di un vettore aleatorio in un breve capitolo sulle dimensioni alte. La rassegna di N. Halko, P. Martinsson e J. Tropp [@halko2011] è il riferimento standard per l'approssimazione a basso rango randomizzata.
