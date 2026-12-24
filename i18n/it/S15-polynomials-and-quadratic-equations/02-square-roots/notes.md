---
title: Note
source: content/S15-polynomials-and-quadratic-equations/02-square-roots/notes.md
source_hash: "e8836950"
translator: agent
reviewed_by: ""
---

## Storia

Le radici quadrate sono vecchie quanto il teorema di Pitagora. Per trovare la diagonale di un quadrato serve $\sqrt{2}$. Una tavoletta d'argilla babilonese antica, YBC 7289, la dà in base 60 come $1;24,51,10$, che in decimali è $1.4142129\ldots$ e coincide con $\sqrt{2} = 1.4142135\ldots$ fino alla quinta cifra decimale [@oconnor2000py]. I greci della scuola di Pitagora fecero una scoperta che scosse la loro concezione del numero: la diagonale e il lato di un quadrato non hanno una misura comune. Nel nostro linguaggio, $\sqrt{2}$ non è una frazione [@heath1921v1].

Platone racconta nel suo dialogo Teeteto che il suo maestro Teodoro di Cirene dimostrò lo stesso risultato per $\sqrt{3}, \sqrt{5}, \ldots, \sqrt{17}$, una radice alla volta, e si fermò a 17 [@heath1921v1]. Nessuno sa come facesse. Un'ipotesi è che usasse una figura come la spirale della @fig:surd-spiral, che si ferma vicino a $\sqrt{17}$ perché il triangolo successivo si sovrapporrebbe al primo. Il suo allievo Teeteto dimostrò poi la regola generale dell'@exr:surd-whole-or-surd: la radice di un numero intero è un numero intero oppure non ha misura comune con 1. Euclide inserì questa teoria delle lunghezze incomparabili nel Libro X dei suoi Elementi, il libro più lungo dell'opera [@oconnor1999c].

La parola inglese «surd», che indica un radicale irrazionale, ha una storia curiosa. Al-Khwārizmī chiamava i numeri razionali «udibili» e i numeri irrazionali «inudibili». I traduttori arabi del IX secolo resero la parola greca per irrazionale con una parola araba per «sordo», e da lì venne il latino surdus, «sordo» o «muto». Gerardo da Cremona, intorno al 1150, è il primo autore europeo di cui si sa che usò il termine [@miller2026s]. Quindi un «surd» è un numero «sordo».

Il segno $\sqrt{\phantom{a}}$ apparve per la prima volta a stampa in un libro tedesco di algebra di Christoff Rudolff del 1525. Potrebbe derivare da una piccola lettera r, per radix, la parola latina per radice. René Descartes aggiunse la barra sul radicando nel 1637, in modo che $\sqrt{a + b}$ mostri fino a dove si estende la radice [@cajori1928]. Prima della barra, gli autori usavano punti o parentesi allo stesso scopo.

## Dove porta

Nel Capitolo 6 l'equazione $x^2 = c$ diventa un prodotto $\left(x - \sqrt{c}\right)\left(x + \sqrt{c}\right) = 0$. Nel Capitolo 7 ogni equazione di secondo grado viene portata alla forma $(x - h)^2 = k$ dell'@ex:surd-shifted, e nel Capitolo 8 questo porta alla formula risolutiva, con un $\pm\sqrt{\phantom{a}}$ al centro. Quante sono le soluzioni e come sono fatte dipende da questa radice: se esiste e se è irrazionale.

Il coniugato $p - q\sqrt{r}$ riappare in S23, dove il coniugato $a - bi$ di un numero complesso $a + bi$ svolge lo stesso ruolo: il loro prodotto $a^2 + b^2$ è un numero reale. In S18 la radice quadrata diventa la potenza con esponente $\frac{1}{2}$e le regole di questo capitolo diventano proprietà delle potenze. Nei libri successivi di teoria dei numeri, i numeri $p + q\sqrt{r}$ formano un sistema numerico a sé, con i propri numeri primi e la propria scomposizione.

## Altri libri

Gelfand e Shen [@gelfand1993] hanno una breve sezione sulle radici con problemi sul coniugato, come l'@ex:surd-compare-conjugate. Rusczyk [@rusczyk2007] ha un lungo capitolo sui radicali con molti problemi da gara, comprese le radici annidate come $\sqrt{3 + 2\sqrt{2}}$ (vedi l'@exr:surd-nested). Jacobs [@jacobs1979] tratta le radici quadrate con molti esempi di geometria. Il libro giapponese per la terza media [@kodaira1992b] ha un capitolo intero sulle radici quadrate, nello stesso ordine usato qui: significato, prodotti e quozienti, forma semplificata, razionalizzazione.
