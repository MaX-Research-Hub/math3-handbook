---
title: Note
source: content/G7-algebraic-varieties/09-blowing-up/notes.md
source_hash: "34cd1a97"
translator: agent
reviewed_by: ""
---

## Storia

Max Noether spiegò in una nota del 1871 come una curva piana viene trasformata in una curva con soli punti multipli ordinari [@noether1871]. Usò la trasformazione quadratica, applicata ripetutamente nei punti cattivi, come nell'@exr:blw-noether-ordinary. Nel 1874 Alexander Brill e Noether studiarono i gruppi di punti che altre curve tagliano su una curva data [@brillnoether1874].

Patrick Du Val descrisse nel 1934 i punti singolari isolati delle superfici che non cambiano le condizioni di aggiunzione [@duval1934]. Le superfici dell'@exr:blw-double-points appartengono a questa classe. Oscar Zariski diede nel 1939 una dimostrazione algebrica che ogni superficie proiettiva in caratteristica $0$ ammette una risoluzione [@zariski1939]. Heisuke Hironaka dimostrò la risoluzione in ogni dimensione nel 1964, di nuovo in caratteristica $0$ [@hironaka1964].

## Dove porta

Nel Capitolo 11 una superficie cubica liscia è il piano con sei punti scoppiati. Le classi della Sezione 9.8 descrivono quindi le sue rette. Il Capitolo 12 incolla varietà affini senza uno spazio ambiente, e le due carte di $B$ ne sono un esempio.

Nel linguaggio degli schemi, lo scoppiamento di una varietà affine lungo l'ideale $I$ del suo anello delle coordinate $A$ è $\operatorname{Proj}$ dell'anello graduato $A \oplus I \oplus I^2 \oplus \cdots$. Per l'ideale massimale di un punto questo è lo scoppiamento della @def:blw-variety. Il Volume G13 riguarda gli schemi. Il Volume G29 tratta la risoluzione in dimensione superiore. Per le curve in caratteristica $0$ usa anche serie di potenze con esponenti frazionari.

In Mathlib [@mathlib2026] `reesAlgebra` è l'anello graduato qui sopra. Non c'è ancora uno scoppiamento di una varietà né una risoluzione di una curva. Mathlib ha la normalizzazione di uno schema in un altro.

## Altri libri

Fulton risolve le curve piane nel Capitolo 7 con scoppiamenti e trasformazioni quadratiche [@fulton1969]. Harris tratta lo scoppiamento nella Lezione 7 e i coni tangenti nella Lezione 20 [@harris1992]. Shafarevich tratta gli scoppiamenti nel Capitolo II, Sezione 4, e i numeri di intersezione, con le applicazioni birazionali delle superfici, nel Capitolo IV [@shafarevich2013]. Il libro di Kollár riguarda solo la risoluzione. Il suo primo capitolo dà molte dimostrazioni per le curve [@kollar2007].
