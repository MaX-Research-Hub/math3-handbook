---
title: Note
source: content/S11-expressions-and-equations/04-same-expressions/notes.md
source_hash: "132a3f8c"
translator: agent
reviewed_by: ""
---

## Storia

La regola del quadrato di una somma è più antica dell'uso delle lettere per i numeri. Il Libro II degli *Elementi* di Euclide, un libro greco studiato da circa 24 secoli, la enuncia come un fatto sui quadrati e i rettangoli. La Proposizione 4 divide un segmento in due parti e afferma che il quadrato costruito sul segmento intero è uguale alla somma dei quadrati costruiti sulle due parti più il doppio del rettangolo costruito sulle due parti [@joyce1996]. È la @fig:sam-area-letters detta a parole.

Eulero scrisse i suoi *Elementi di algebra* in tedesco, e il libro fu stampato nel 1770. Nel capitolo sui quadrati delle quantità composte moltiplica $a + b$ per $a + b$, riga per riga, e ottiene $a^2 + 2ab + b^2$ [@euler1984, Parte I, Sezione II, Capitolo VI]. È la dimostrazione della @prop:sam-square-of-sum.

::: note {for=history}
Lo sapevi? Eulero usava la regola per calcolare i quadrati a mente. Scriveva 13 come $10 + 3$, quindi $13^2 = 100 + 60 + 9 = 169$ [@euler1984, Parte I, Sezione II, Capitolo VI]. Prova con $21^2$ e con $32^2$.
:::

## Dove porta questo capitolo

Nel Capitolo 5 il segno «$=$» compare tra due espressioni non equivalenti, e cerchiamo i numeri che le rendono uguali. Quelle frasi sono equazioni. Per risolvere un'equazione, la si trasforma passo per passo in un'equazione più semplice, e ogni passo usa le proprietà di questo capitolo. I capitoli successivi dimostrano altre regole come la @prop:sam-square-of-sum, per $(a - b)^2$ e per $(a + b)(a - b)$. I volumi successivi mostrano che il criterio dei due valori della @prop:sam-two-values si estende a una regola per espressioni con $x^2$, $x^3$ e potenze superiori. Nell'assistente di dimostrazioni Lean, il comando `ring` della libreria Mathlib verifica queste equivalenze a partire dalle proprietà dei numeri [@mathlib2026].

## Altri libri

Gelfand e Shen [@gelfand1993] dimostrano molte regole come il quadrato di una somma con brevi catene di passi, e chiedono al lettore di trovare controesempi. Wu [@wu2020] scrive per insegnanti. Spiega perché ogni passo di una catena deve derivare da una proprietà delle operazioni, e perché una tabella dei valori non è una dimostrazione.
