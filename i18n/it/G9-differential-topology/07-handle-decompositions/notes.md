---
title: Note
source: content/G9-differential-topology/07-handle-decompositions/notes.md
source_hash: "dce376da"
translator: agent
reviewed_by: ""
---

## Storia

I manici sono apparsi prima in dimensione $3$. Nella sua tesi del 1898, pubblicata in francese nel 1916, Heegaard divide una 3-varietà in due corpi con manici [@heegaard1916]. Poincaré usò uno spezzamento di questo tipo, di genere $2$ nel 1904 per descrivere una varietà che ha l'omologia di $S^3$ e non è $S^3$ [@poincare1904]. Dehn prese un toro solido attorno a un nodo dalla sfera e lo ricollò in un altro modo, trovando così molte varietà di questo tipo [@dehn1910]. Questa è una chirurgia su un nodo. Nel 1933 Reidemeister e Singer dimostrarono che due spezzamenti della stessa varietà diventano equivalenti dopo aver aggiunto coppie standard a tutte e due [@reidemeister1933; @singer1933].

Nel 1960 e nel 1961 la chirurgia divenne un metodo per tutte le dimensioni, nel lavoro di Wallace [@wallace1960], che parla di modifiche sferiche, e di Milnor [@milnor1961]. Negli stessi anni Smale ordinò i punti critici di una funzione secondo i loro indici ed eliminò coppie di essi. Ciò diede la congettura di Poincaré in dimensione $5$ e superiore [@smale1961]. Il suo articolo del 1962 costruisce varietà da manici, e gli scorrimenti cambiano le matrici [@smale1962]. Le lezioni di Milnor dimostrano gli stessi risultati con funzioni e campi di tipo gradiente [@milnor1965b].

Lickorish e Wallace mostrarono che la chirurgia sui link nella sfera dà ogni 3-varietà chiusa orientata, con due dimostrazioni diverse [@lickorish1962; @wallace1960]. Kirby trovò le mosse tra i link nel 1978 [@kirby1978].

## Dove porta

Il Capitolo 8 usa la chirurgia e la sua traccia. Due varietà sono cobordanti esattamente quando chirurgie le collegano, e con le orientazioni la segnatura è un'ostruzione. Il Capitolo 9 chiede quando le matrici della @sec:hndl-complex bastano per eliminare manici. Sia $W$ un cobordismo semplicemente connesso di dimensione $n \geq 6$ con estremi semplicemente connessi, e sia $2 \leq \lambda \leq n - 4$. Allora un manico di indice $\lambda$ e un manico di indice $(\lambda+1)$ con l'elemento $\pm 1$ possono essere eliminati, e non solo la coppia standard della @prop:hndl-standard-pair. Il Capitolo 10 costruisce una varietà come quella dell'@ex:hndl-e8 in dimensione $8$. Il suo bordo è una sfera con un'altra struttura liscia.

Mathlib [@mathlib2026] ha i determinanti e la forma normale di Smith su un dominio a ideali principali. Ha la matrice di Cartan di $E_8$ con il suo determinante. Non ha incollaggio di varietà lungo un bordo, quindi nessun enunciato sui manici può essere scritto lì. La soluzione dell'@exr:hndl-lean-matrices dimostra due fatti sulle matrici di questo capitolo.

## Altri libri

Kosinski [@kosinski1993, Capitoli 6 e 7] tratta i manici, il loro ordine e la cancellazione in tutte le dimensioni, con cura per gli angoli. Milnor [@milnor1965b, Sezioni 4-6] lavora con funzioni: la Sezione 4 ordina i punti critici, e le Sezioni 5 e 6 eliminano coppie di essi. La nostra dimostrazione del @thm:hndl-rearrangement è vicina alla sua. Matsumoto [@matsumoto2002] disegna molti manici e scorrimenti, anche in dimensione $4$. Gompf e Stipsicz [@gompfstipsicz1999, Capitoli 4 e 5] è il libro per le figure di 4-varietà.
