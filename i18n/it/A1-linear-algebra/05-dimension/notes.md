---
title: Note
source: content/A1-linear-algebra/05-dimension/notes.md
source_hash: "f9d0bea5"
translator: agent
reviewed_by: ""
---

## Storia

Hermann Grassmann costruì la prima teoria degli spazi di un numero qualsiasi di dimensioni nel suo libro del 1844 [@grassmann1844]. Formava quantità a partire da una lista di unità mediante somme e multipli, si chiedeva quando una quantità può essere costruita da altre e contava le unità di cui un sistema di quantità ha bisogno. La formula del @thm:dimension-of-sum è spesso chiamata con il suo nome. I suoi lettori trovarono il libro difficile e le sue idee si diffusero lentamente, come raccontano le note del Capitolo 4.

Il lemma di scambio porta il nome di Ernst Steinitz, che lo dimostrò nel 1913 [@steinitz1913]. Il suo argomento non era l'algebra lineare. Riemann aveva mostrato che i termini di una serie di numeri reali che converge solo condizionatamente si possono riordinare in modo da avere una somma qualsiasi. Steinitz pose la stessa domanda per serie di vettori in $\mathbb{R}^n$ e gli serviva un lemma che sostituisse i vettori di una lista generatrice, uno alla volta, con i vettori di una lista linearmente indipendente. La dimostrazione mediante un sistema omogeneo nella @sec:exchange è quella della maggior parte dei libri moderni.

Paul Halmos scrisse nel 1942 un libro sugli spazi vettoriali di dimensione finita nello stile astratto che John von Neumann usava per gli spazi della meccanica quantistica. La sua seconda edizione del 1958 divenne il modello per una generazione di corsi [@halmos1958, Sezioni 5-8]. L'ordine di questo capitolo, indipendenza, basi, dimensione e coordinate, segue tale modello. I quattro sottospazi della @sec:four-subspaces provengono dall'altra tradizione, che parte dalla matrice. Gilbert Strang chiama i fatti su di essi il teorema fondamentale dell'algebra lineare e disegnò la figura della @fig:four-subspaces in un articolo del 1993 [@strang1993].

Il teorema di Oddtown dell'@exr:oddtown è un esempio classico del «metodo dell'algebra lineare» in combinatoria, dove un limite per un conteggio deriva dalla dimensione di uno spazio. László Babai e Péter Frankl raccolsero molte dimostrazioni di questo tipo [@babai1992].

## Dove porta questo capitolo

Il Capitolo 6 usa le basi per scrivere ogni applicazione lineare tra spazi di dimensione finita come una matrice. Trasforma l'@eq:dim-column-null nel teorema del rango per le applicazioni: la dimensione dello spazio è la dimensione dello spazio nullo più la dimensione dell'immagine. Il cambio di base della @sec:coordinate-vectors diventa lì una relazione tra le matrici di un'applicazione. Il Capitolo 10 mostra che lo spazio delle righe e lo spazio nullo sono complementi ortogonali, e costruisce basi i cui vettori sono versori ortogonali tra loro. Per ogni matrice $A$, il Capitolo 13 trova una base dello spazio delle righe e una base dello spazio delle colonne che $A$ mette in corrispondenza. La matrice manda ogni vettore della prima base in un multiplo di un vettore della seconda. Questa è la decomposizione ai valori singolari. A2 tratta spazi privi di una base finita, dove l'esistenza di una base richiede l'assioma di scelta.

## Altri libri

[@axler2024, Capitolo 2] dimostra il lemma di scambio con il metodo di Steinitz e sviluppa la dimensione senza usare matrici. [@hefferon2020, Capitolo Due] dimostra gli stessi risultati con molti esempi svolti, e dedica un approfondimento ai quadrati dell'@exr:equal-sum-squares. [@strang2023, Capitolo 3] mette i quattro sottospazi al centro e calcola tutto dalla forma ridotta. [@halmos1958] resta un'esposizione breve e chiara per chi apprezza il punto di vista astratto.
