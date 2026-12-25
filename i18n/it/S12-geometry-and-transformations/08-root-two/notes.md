---
title: Note
source: content/S12-geometry-and-transformations/08-root-two/notes.md
source_hash: "db426564"
translator: agent
reviewed_by: ""
---

## Storia

Gli scribi di Babilonia conoscevano un buon valore di $\sqrt{2}$ quasi 4000 anni fa. La tavoletta YBC 7289 lo dà con circa sei cifre [@oconnor2000py]. Ma nessuna delle tavolette chiede se il valore possa essere esatto.

I Greci fecero questa domanda. I seguaci di Pitagora credevano che il rapporto tra due lunghezze fosse sempre il rapporto tra due numeri interi. Intorno al 400 a.C., uno di loro scoprì che la diagonale e il lato di un quadrato non hanno un rapporto di questo tipo. I Greci dissero che le due lunghezze sono «incommensurabili»: nessuna lunghezza, per quanto piccola, sta un numero intero di volte in entrambe. Scrittori successivi raccontano che un pitagorico di nome Ippaso fu annegato in mare perché rese pubblico questo fatto. La storia potrebbe non essere vera. Aristotele descrive la dimostrazione con i numeri pari e dispari che leggi nella @sec:irr-proof [@heath1921v1].

Il quadrato raddoppiato della @sec:irr-doubled-square viene dal dialogo *Menone* di Platone. In un secondo dialogo, il *Teeteto*, Platone dice che il suo maestro Teodoro di Cirene dimostrò che $\sqrt{3}$, $\sqrt{5}$ e le altre radici fino a $\sqrt{17}$ sono irrazionali, un caso alla volta. Teodoro non aveva un risultato generale. Il suo giovane allievo Teeteto cercò allora una regola che coprisse tutti i casi insieme [@oconnor1999th]. Il @thm:irr-whole-root è una regola così.

::: note {for=history}
La dimostrazione che $\pi$ è irrazionale è molto più difficile della dimostrazione per $\sqrt{2}$. Johann Heinrich Lambert diede la prima dimostrazione in un articolo del 1768 [@oconnor2004l]. Ivan Niven trovò una dimostrazione breve nel 1947, in una pagina, ma usa l'analisi di libri successivi [@niven1947].
:::

Simon Stevin propose le frazioni decimali nel 1585. Le scritture decimali diedero un nome a ogni punto della retta dei numeri, anche ai punti irrazionali. Ma una definizione chiara dei numeri reali arrivò solo nell'800. Richard Dedekind trovò la sua definizione nel 1858 e la pubblicò nel 1872 [@oconnor2005a; @dedekind1872]. Partì dai vuoti tra le frazioni, come nella @fig:irr-closer.

## Dove porta questo capitolo

Il Capitolo 9 dimostra il teorema di Pitagora. Dà la diagonale di ogni rettangolo, e molte di queste lunghezze sono irrazionali. Il Capitolo 10 calcola le distanze tra punti nel piano cartesiano, e queste sono spesso radici come $\sqrt{13}$. In S15, la stessa dimostrazione mostra che molte radici sono radicali, e le regole per i radicali usano la @prop:irr-sum. Un volume successivo di algebra dimostra un criterio generale per le radici razionali delle equazioni. I libri di analisi costruiscono i numeri reali a partire dai numeri razionali, e dimostrano che la retta dei numeri non ha vuoti.

Nella libreria Lean Mathlib, un numero reale $x$ è `Irrational x` quando non è l'immagine di un numero razionale. Il teorema `irrational_sqrt_two` è il @thm:irr-root-two, e `irrational_sqrt_natCast_iff` dice che $\sqrt{n}$ è irrazionale esattamente quando $n$ non è un quadrato, come nel @thm:irr-whole-root [@mathlib2026].

## Altri libri

Kodaira [@kodaira1992b] introduce i numeri irrazionali nel libro giapponese per la terza media insieme alle radici quadrate. Hardy e Wright [@hardy2008] danno diverse dimostrazioni che $\sqrt{2}$ è irrazionale, e il teorema generale per le radici, per chi vuole andare molto più a fondo.
