---
title: Note
source: content/C5-data-analysis/09-spectral-clustering/notes.md
source_hash: "3bc792e6"
translator: agent
reviewed_by: ""
---

## Cenni storici

W. Zachary osservò per tre anni un club di karate universitario, finché non si divise in due club [@zachary1977]. Registrò i legami tra i suoi 34 membri e previde la scissione con un taglio minimo tra l'istruttore e il responsabile. Il suo taglio collocò tutti i membri tranne uno, il membro 9, nel club a cui si erano uniti. I dati della @sec:spc-opening sono i suoi.

W. Donath e A. Hoffman proposero nel 1973 di partizionare un grafo con i suoi autovettori e stimarono il taglio con gli autovalori [@donath1973]. Nello stesso anno M. Fiedler chiamò il secondo autovalore del laplaciano la connettività algebrica del grafo [@fiedler1973]. J. Cheeger dimostrò nel 1970 che la costante isoperimetrica di una varietà riemanniana compatta dà una minorazione del primo autovalore non nullo del suo laplaciano [@cheeger1970]. N. Alon e V. Milman dimostrarono disuguaglianze di questo tipo per i grafi nel 1985 [@alon1985]. A. Sinclair e M. Jerrum usarono la conduttanza nel 1989 per stimare la rapidità con cui una catena di Markov si mescola, con la disuguaglianza del @thm:spc-cheeger per la matrice di transizione [@sinclair1989]. F. Chung costruì la teoria del laplaciano normalizzato nel suo libro del 1997 [@chung1997].

J. Shi e J. Malik introdussero il taglio normalizzato nel 2000 per segmentare immagini, usando gli autovettori di $L_{\mathrm{rw}}$ come suo rilassamento [@shimalik2000]. A. Ng, M. Jordan e Y. Weiss proposero l'algoritmo dell'@alg:spc-njw nel 2002 e ne spiegarono il successo con il caso ideale e una stima di perturbazione [@ngjordanweiss2002]. U. von Luxburg paragonò i tre laplaciani e i tre grafi nella sua rassegna del 2007 [@vonluxburg2007].

## Sbocchi futuri

Il Capitolo 11 di questo volume interpreta i pesi gaussiani come un kernel. Il volume C12 Matematica dell'apprendimento automatico usa i laplaciani di grafo per l'apprendimento sui grafi e con poche etichette.

## Altri libri

F. Chung [@chung1997] dimostra la disuguaglianza di Cheeger e molte altre stime per il laplaciano normalizzato, con le passeggiate aleatorie come applicazione principale. U. von Luxburg [@vonluxburg2007] offre una breve panoramica del clustering spettrale, con le sue tre derivazioni da tagli, passeggiate aleatorie e teoria delle perturbazioni, oltre a consigli pratici sulla scelta del grafo.
