---
title: Note
source: content/S12-geometry-and-transformations/07-squares-and-roots/notes.md
source_hash: "a0b87c44"
translator: agent
reviewed_by: ""
---

## Storia

Gli scribi di Babilonia lavoravano con quadrati e radici quadrate quasi 4000 anni fa. Avevano tavole di quadrati e, per trovare una radice quadrata, leggevano al contrario una tavola di quadrati [@oconnor2000z]. Una tavoletta d'argilla conservata all'Università di Yale, YBC 7289, mostra un quadrato con le sue due diagonali. Vicino al centro ha il numero $1;24,51,10$ in base 60 [@oconnor2000py]. Nella nostra base 10, questo corrisponde a circa $1.414213$, e la radice di 2 è circa $1.414214$. I due numeri coincidono nelle prime 5 cifre decimali.

Il libro cinese *Nove capitoli sull'arte matematica* fu scritto tra circa il 200 a.C. e il 50 d.C. Il suo quarto capitolo, «Ampiezze brevi», contiene problemi che trovano il lato di un campo quadrato dall'area, e lo spigolo di un cubo dal volume. I problemi dal 12 al 18 estraggono radici quadrate, e gli ultimi problemi estraggono radici cubiche [@oconnor2003nc]. Il metodo trova una cifra dopo l'altra, in modo simile al procedimento della @sec:sqr-between.

::: note {for=history}
Una vecchia storia greca racconta che gli abitanti dell'isola di Delo chiesero a un oracolo come fermare una pestilenza. La risposta fu di raddoppiare l'altare cubico di Apollo. Gli operai raddoppiarono ogni spigolo e così fecero l'altare 8 volte più grande, non due volte tanto [@heath1921v1, Capitolo VII]. Per raddoppiare un cubo serve uno spigolo $\sqrt[3]{2}$, come nell'@ex:sqr-double-cube.
:::

I geometri greci volevano costruire lo spigolo $\sqrt[3]{2}$ con riga e compasso, e non ci riuscirono. Menaecmo, che visse nel IV secolo a.C., trovò un modo con nuove curve: la parabola e l'iperbole. Scoprì queste curve mentre lavorava al problema della duplicazione del cubo [@oconnor1999m].

Il segno $\sqrt{\phantom{a}}$ apparve a stampa nel libro di algebra *Die Coss* di Christoff Rudolff nel 1525. Molti scrittori pensano che derivi da una piccola lettera r, per la parola latina *radix*, «radice». La barra sopra il numero sotto il segno fu aggiunta dopo, e Cartesio la unì al segno nel 1637 [@cajori1928, Volume 1].

## Dove porta questo capitolo

Il Capitolo 8 dimostra che $\sqrt{2}$ non è una frazione. È il primo numero della serie che non è una frazione. Il Capitolo 9 usa le radici quadrate per trovare i lati di un triangolo rettangolo con il teorema di Pitagora, e il Capitolo 10 le usa per la distanza tra due punti. I Capitoli 11 e 12 usano quadrati e cubi nelle formule per le aree e i volumi dei solidi. In S15, le radici quadrate tornano come radicali, con regole per semplificarli, e con la formula che risolve ogni equazione di secondo grado.

Nella libreria Lean Mathlib, la radice quadrata di un numero reale è `Real.sqrt`. Restituisce 0 per un numero negativo, così ha un valore per ogni numero. Il fatto $\sqrt{x^2} = |x|$ della @prop:sqr-root-abs è chiamato `Real.sqrt_sq_eq_abs`, e la regola per un prodotto del @thm:sqr-product è chiamata `Real.sqrt_mul` [@mathlib2026].

## Altri libri

Rusczyk [@rusczyk2011] ha un capitolo su quadrati e radici quadrate con molti problemi, e i suoi problemi sulla stima delle radici sono un buon passo dopo la @sec:sqr-between. Kodaira [@kodaira1992b] insegna le radici quadrate nel libro giapponese per la terza media, con le regole per prodotti e quozienti. Jacobs [@jacobs1979] ha un capitolo sulle radici quadrate per un primo corso di algebra.
