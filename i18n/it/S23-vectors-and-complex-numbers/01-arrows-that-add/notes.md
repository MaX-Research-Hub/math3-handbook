---
title: Note
source: content/S23-vectors-and-complex-numbers/01-arrows-that-add/notes.md
source_hash: "59187359"
translator: agent
reviewed_by: ""
---

## Storia

La regola del parallelogramma è più antica della parola «vettore». Isaac Newton la enunciò per le forze nei suoi *Principia* del 1687, come primo corollario delle leggi del moto. Un corpo spinto contemporaneamente da due forze si muove lungo la diagonale del parallelogramma delle due spinte [@crowe1967]. Per due secoli dopo Newton, forze, velocità e spostamenti venivano sommati con questa regola, ma nessuno li scrisse come grandezze a sé.

Quel passo lo compì in Italia Giusto Bellavitis, negli anni Trenta dell'Ottocento. Bellavitis chiamava «equipollenti» due segmenti orientati quando erano paralleli, di uguale lunghezza e avevano lo stesso verso: è la nostra @def:vector-of-segment. E calcolava con le equipollenze come con le equazioni [@crowe1967]. Nel 1844 Hermann Grassmann pubblicò una teoria delle somme di segmenti orientati in un numero qualsiasi di dimensioni, che pochi all'epoca seppero capire [@crowe1967]. William Rowan Hamilton introdusse la parola «vettore» negli anni Quaranta dell'Ottocento, nel suo lavoro sui quaternioni [@crowe1967]. La parola deriva dal latino *vehere*, portare: un vettore trasporta un punto in un altro, come accade in questo capitolo. L'algebra vettoriale che oggi usano la fisica e l'ingegneria prese forma negli anni Ottanta dell'Ottocento, con Josiah Willard Gibbs e Oliver Heaviside [@crowe1967].

Il teorema secondo cui le mediane di un triangolo si incontrano in un punto è molto più antico dei vettori; il @thm:medians-meet dà la breve dimostrazione vettoriale. L'@exr:ceva-vectors porta al teorema di Ceva su tre rette per i vertici di un triangolo, che puoi leggere con una dimostrazione tramite le aree in [@coxeter1967, Sezione 1.2].

## Dove porta questo capitolo

Nel prossimo capitolo introduciamo una griglia nel piano, e ogni vettore diventa una coppia di numeri, le sue componenti. Allora le somme e i multipli diventano somme e multipli di numeri, e le dimostrazioni di questo capitolo diventano calcoli. Nel @thm:two-directions le due direzioni possono essere qualsiasi coppia di vettori non paralleli. Questa libertà ritorna in A1, *Algebra lineare*, dove un vettore può essere scritto in molti sistemi di coordinate, uno per ogni scelta di direzioni.

Le regole del @thm:addition-rules e della @prop:multiple-rules sono le regole che A1, *Algebra lineare*, prende come definizione di spazio vettoriale. Lì, liste di numeri, polinomi e funzioni sono anche loro vettori, perché soddisfano le stesse regole.

La libreria di questo libro in Lean mantiene la distinzione tra un punto e un vettore che il @pit:vector-has-no-place sottolinea. Lì il piano è un insieme di punti, i vettori agiscono su di esso come spostamenti, e $\overrightarrow{AB}$ è scritto come differenza di due punti. I matematici chiamano spazio affine un insieme di punti così, insieme con i suoi spostamenti.

## Altri libri

Strang e Herman [@strang2016, Sezione 2.1] trattano i vettori nel piano con molti esempi svolti di fisica. Rusczyk [@rusczyk2009] ha un capitolo di problemi sui vettori a livello di gare di matematica. Hefferon [@hefferon2020, Capitolo I, Sezione II] collega le frecce alle liste di numeri e porta all'algebra lineare. Coxeter e Greitzer [@coxeter1967] dimostrano i fatti classici sui triangoli senza vettori, e confrontare le loro dimostrazioni con le nostre è un buon esercizio.
