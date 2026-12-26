---
title: Note
source: content/G1-topology/02-maps-and-homeomorphisms/notes.md
source_hash: "be618660"
translator: agent
reviewed_by: ""
---

## Storia

La parola venne prima del concetto. Henri Poincaré coniò «homéomorphisme» nel suo articolo Analysis situs del 1895 [@poincare1895], ma le sue applicazioni dovevano avere derivate continue, quindi erano più vicine a quello che oggi chiamiamo diffeomorfismi [@moore2007]. Maurice Fréchet definì la continuità sui suoi spazi astratti nella sua tesi del 1906 [@frechet1906], tramite successioni: un'applicazione è continua quando conserva i limiti, che è la condizione della @prop:tmap-sequential. Nel 1910 chiamò due insiemi omeomorfi quando una biiezione continua in tutte e due le direzioni li mette in corrispondenza [@frechet1910], primo uso del concetto moderno oltre lo spazio euclideo.

Felix Hausdorff definì la continuità tra spazi topologici nel suo libro del 1914 [@hausdorff1914]. I suoi spazi erano dati tramite intorni, quindi la sua definizione era la continuità in un punto nella forma della @def:tmap-continuous-at. Dimostrò poi che un'applicazione è continua in ogni punto esattamente quando la controimmagine di ogni insieme aperto è aperta, e esattamente quando la controimmagine di ogni insieme chiuso è chiusa (@thm:tmap-equivalent-forms). In quel libro non usò la parola omeomorfismo, che entrò nella seconda edizione del 1927, con la parola di Fréchet «bicontinua» [@moore2007]. L'@ex:tmap-cocountable mostra perché la forma tramite successioni ha dovuto cedere il posto alla forma tramite insiemi aperti.

## Dove porta questo capitolo

Il Capitolo 3 costruisce sottospazi, prodotti e quozienti come topologie iniziale e finale, e dimostra che un'applicazione continua in un prodotto è una famiglia di applicazioni continue nei fattori. I Capitoli 4 e 5 dimostrano che le applicazioni continue conservano la connessione e la compattezza, e che una biiezione continua da uno spazio compatto su uno spazio di Hausdorff è un omeomorfismo. Il Capitolo 6 trova gli spazi in cui le successioni decidono la continuità, e il Capitolo 8 sostituisce le successioni con reti e filtri, che la decidono in ogni spazio. Il Capitolo 12 mette una topologia sull'insieme delle applicazioni continue tra due spazi.

## Altri libri

[@munkres2000, Capitolo 2] tratta le applicazioni continue, gli omeomorfismi e il lemma di incollamento al livello di questo capitolo. Mathlib formula la continuità come `Continuous`, con `continuous_def` per la forma con gli insiemi aperti, `continuous_iff_isClosed` per gli insiemi chiusi e `continuous_iff_continuousAt` per la continuità in ogni punto. Gli omeomorfismi sono `Homeomorph`, le immersioni sono `Topology.IsEmbedding` e le applicazioni aperte e chiuse sono `IsOpenMap` e `IsClosedMap`. Le topologie iniziale e finale di un'applicazione sono `TopologicalSpace.induced` e `TopologicalSpace.coinduced`, e per una famiglia si prende l'estremo inferiore o l'estremo superiore di queste al variare delle applicazioni [@mathlib2026].
