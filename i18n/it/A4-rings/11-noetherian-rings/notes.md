---
title: Note
source: content/A4-rings/11-noetherian-rings/notes.md
source_hash: "6eb62357"
translator: agent
reviewed_by: ""
---

## Storia

Hilbert dimostrò il teorema della base nel 1890 [@hilbert1890]. Lo enunciò per forme in $n$ variabili e lo dimostrò per induzione su $n$. Il suo obiettivo era la teoria degli invarianti. Nello stesso articolo usò il teorema per mostrare che gli invarianti delle forme sono generati da un numero finito di essi, una questione che Gordan aveva risolto per le forme binarie con lunghi calcoli. La dimostrazione di Hilbert mostrò che esiste un insieme finito di generatori senza darne uno esplicito, e questo la rese celebre.

Lasker dimostrò nel 1905 che ogni ideale di un anello di polinomi è intersezione di un numero finito di ideali primari [@lasker1905]. Lasker era il campione mondiale di scacchi a quell'epoca.

Noether capì nel 1921 che la scomposizione richiede solo la condizione della catena [@noether1921]. Il suo articolo fonda la teoria degli ideali degli anelli commutativi su questa condizione e dimostra la scomposizione con ideali irriducibili, come nel @thm:noeth-lasker-noether. Gli anelli con la condizione della catena ascendente portano il suo nome, e gli anelli con la condizione della catena discendente portano il nome di Emil Artin, che li studiò successivamente negli anni Venti.

## Dove porta questo capitolo

A6 usa le condizioni sulle catene per i moduli, e A7 torna sull'argomento di questo capitolo. Lì un anello artiniano risulta noetheriano, i radicali di una scomposizione primaria minima risultano dipendere solo dall'ideale, e il Nullstellensatz descrive $I(V(J))$ su $\mathbb{C}$. Lo scaffale sulla geometria algebrica si basa sulle varietà della @sec:noeth-varieties. Lo scaffale sul calcolo trova le basi di Gröbner con l'algoritmo di Buchberger, e la dimostrazione della @prop:noeth-leading-terms diventa un algoritmo che decide l'appartenenza a un ideale.

## Altri libri

[@dummitfoote2004, Sezione 9.6] dimostra il teorema della base e introduce gli ideali monomiali e le basi di Gröbner, con molti esempi calcolati. Il suo Capitolo 15 tratta gli anelli noetheriani, gli insiemi algebrici affini e il radicale di un ideale, nel linguaggio della geometria algebrica.
