---
title: "Un programma per ogni tipo"
source: content/F7-type-theory/05-system-f/01-sysf-why.md
source_hash: "b279e8f4"
translator: agent
reviewed_by: ""
---

Nel λ-calcolo con tipi semplici un termine porta i tipi scritti al suo interno. L'identità sull'atomo $o$ è $\lambda x{:}o.x$, di tipo $o \to o$, e l'identità su $o \to o$ è $\lambda x{:}o \to o.x$, un altro termine. La composizione, lo scambio di una coppia e ogni funzione sulle liste esistono in una copia per ogni tipo, e le copie differiscono solo per le etichette. Il calcolo è lo stesso in ogni copia: una volta cancellati i tipi, tutte le identità sono $\lambda x.x$.

Lean non funziona così. L'identità della sua libreria è dichiarata una volta sola, come `def id {α : Sort u} (a : α) : α := a`, e `id 3`, `id true` e `id id` sono tutti accettati. Il tipo `α` è un argomento di `id`, scritto tra graffe perché Lean lo ricava dall'altro argomento.

Il Sistema F rende l'argomento di tipo una parte del calcolo. Un tipo può essere una variabile $X$, un termine può prendere un tipo come argomento, scritto $\Lambda X.M$, e un termine può essere applicato a un tipo, scritto $M\,[A]$. L'identità è
$$ \mathrm{id} = \Lambda X.\lambda x{:}X.x \quad\text{di tipo}\quad \forall X.X \to X, $$
e $\mathrm{id}\,[A]$ è l'identità $\lambda x{:}A.x$ di ogni tipo $A$. Il tipo $\forall X.X \to X$ dice: per ogni tipo $X$, una funzione da $X$ a $X$.

Anche la composizione è un solo termine dello stesso genere:
$$ \begin{aligned} \mathrm{comp} &= \Lambda X.\Lambda Y.\Lambda Z.\lambda g{:}Y \to Z.\lambda f{:}X \to Y.\lambda x{:}X.g\,(f\,x) \\ &:\ \forall X.\forall Y.\forall Z.(Y \to Z) \to (X \to Y) \to X \to Z. \end{aligned} $$
Il tipo di un termine del Sistema F dice molto su che cosa fa quel termine, perché il termine deve funzionare allo stesso modo per ogni tipo. La @sec:sysf-parametricity lo dice con precisione.

Girard trovò il calcolo nel 1972 come sistema di termini di prova della logica del secondo ordine e lo chiamò Sistema F [@girard1972]. Reynolds lo trovò nel 1974 come λ-calcolo polimorfo, un linguaggio in cui un solo programma serve per molti tipi [@reynolds1974]. Queste sono le due facce della corrispondenza di Curry-Howard del Capitolo 3, e questo capitolo usa entrambe.
