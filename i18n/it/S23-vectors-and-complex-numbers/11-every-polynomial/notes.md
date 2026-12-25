---
title: Note
source: content/S23-vectors-and-complex-numbers/11-every-polynomial/notes.md
source_hash: "499868c4"
translator: agent
reviewed_by: ""
---

## Storia

Viète scriveva equazioni con lettere per i numeri noti, e la parola «coefficiente» viene da lui. Sapeva anche come le radici positive di alcune equazioni sono legate ai coefficienti [@oconnor2000a]. Albert Girard andò oltre nella sua *Invention nouvelle en l'algèbre* del 1629. Affermò che un'equazione di grado $n$ ha $n$ soluzioni e diede le relazioni tra le radici e i coefficienti del @thm:fta-vieta [@oconnor2010]. Girard non disse che le soluzioni hanno la forma $a + bi$. Lasciò quindi aperta la possibilità che venissero da un sistema di numeri più ampio [@oconnor1996a].

L'enunciato non fu sempre creduto. Nel 1702 Leibniz affermò che $x^4 + t^4$ non è il prodotto di due fattori reali di secondo grado. In alcune lettere del 1742 Eulero mostrò che non è vero [@oconnor1996a], con una scomposizione simile a quella dell'@ex:fta-leibniz.

D'Alembert fece il primo tentativo serio di dimostrazione nel 1746. La sua idea era quella dell'@exr:fta-min-modulus, ma la sua dimostrazione aveva lacune. Eulero tentò una dimostrazione per coefficienti reali nel 1749. Nella sua tesi di dottorato del 1799, Gauss criticò le dimostrazioni precedenti, perché supponevano che le radici esistessero da qualche parte e poi mostravano che sono numeri complessi. Anche la sua dimostrazione del 1799, di tipo topologico, aveva lacune secondo i criteri moderni. Nel 1814 Argand pubblicò una breve dimostrazione basata sull'idea di d'Alembert. Gauss diede una seconda dimostrazione, completa e corretta, e una terza nel 1816. Nel 1849 diede una quarta dimostrazione, una nuova forma della prima, e ammise coefficienti complessi [@oconnor1996a]. Fine e Rosenberger [@fine1997] raccolgono molte di queste dimostrazioni con dettagli moderni.

## Dove porta questo capitolo

La somma e il prodotto delle radici di un'equazione di secondo grado in S15 sono il caso $n = 2$ del @thm:fta-vieta. In N2, *Analisi in più variabili*, il numero di avvolgimento di una curva chiusa è un integrale, e un esercizio lo usa per dimostrare il teorema fondamentale, come nella Sezione 3. N3, *Analisi reale*, dimostra che una funzione continua su un disco chiuso ha un valore minimo. Insieme all'@exr:fta-min-modulus, questo dà una dimostrazione completa. N5, *Analisi complessa*, dimostra che il numero di avvolgimento conta le radici interne a una circonferenza (è il principio dell'argomento), e lì il teorema si ottiene in poche righe dal teorema di Liouville.

In algebra, un sistema di numeri in cui ogni polinomio di grado almeno $1$ ha una radice si dice algebricamente chiuso. Il teorema dice che $\mathbb{C}$ è algebricamente chiuso. I numeri reali non lo sono, e i numeri complessi sono il più piccolo sistema che li contiene ed è algebricamente chiuso.

Nella libreria Lean di questo libro il teorema è `Complex.exists_root`, e `Complex.isAlgClosed` dice che $\mathbb{C}$ è algebricamente chiuso. Le radici di un polinomio, contate con molteplicità, sono `Polynomial.roots`.

## Altri libri

Fine e Rosenberger [@fine1997] danno dimostrazioni del teorema con l'analisi, con l'algebra e con la topologia. Fefferman [@fefferman1967] dimostra il passo dell'@exr:fta-min-modulus in due pagine. Needham [@needham2023] tratta gli avvolgimenti con molte figure. Stillwell [@stillwell2010] racconta la storia del teorema. Andreescu e Andrica [@andreescu2005] hanno molti problemi sui polinomi e le loro radici.
