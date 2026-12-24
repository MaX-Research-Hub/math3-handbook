---
title: Note
source: content/S15-polynomials-and-quadratic-equations/03-polynomial-arithmetic/notes.md
source_hash: "5efd174e"
translator: agent
reviewed_by: ""
---

## Storia

Per molto tempo l'algebra è stata scritta a parole. Al-Khwārizmī, a Baghdad nella prima metà del IX secolo, scrisse «un quadrato e dieci radici uguagliano trentanove» per $x^2 + 10x = 39$ [@oconnor1999a]. Con le parole, un polinomio di grado 4 o 5 è difficile da leggere e ancora più difficile da moltiplicare. François Viète, un avvocato francese, scrisse nel 1591 un libro in cui le lettere rappresentano i numeri: le vocali per le incognite e le consonanti per i numeri noti [@oconnor2000a]. Con le lettere per i coefficienti si può enunciare una regola per tutti i polinomi di un dato tipo in una volta sola, come in $ax^2 + bx + c$.

L'esponente in alto arrivò dopo. René Descartes scrisse $x^3$ e $x^4$ nella sua Géométrie del 1637, ma spesso scriveva $xx$ al posto di $x^2$, e molti autori dopo di lui fecero lo stesso [@cajori1928]. Descartes iniziò anche l'abitudine di usare le ultime lettere $x$, $y$, $z$ per le incognite e le prime lettere $a$, $b$, $c$ per i numeri noti [@cajori1928].

Il metodo veloce per calcolare un valore nella Sezione 2 porta il nome di William Horner, che pubblicò articoli sul metodo in Inghilterra dal 1819. Paolo Ruffini in Italia aveva trovato il metodo prima di lui, e Zhu Shijie in Cina lo aveva studiato nel XIII secolo [@oconnor2005h].

La parola «polinomio» fu formata sul modello di «binomio», con il greco poly, «molti», al posto di bi, «due». Viète usava già la parola, e il suo primo uso noto in inglese risale al 1674 [@miller2026p]. Quindi un polinomio è un'espressione con molti termini, così come un binomio ne ha due.

## Dove porta

Il Capitolo 4 dà formule brevi per prodotti come $(a + b)^2$, e il Capitolo 5 fa la moltiplicazione al contrario: scrive un polinomio come prodotto. Nel Capitolo 6 il fatto che un prodotto è 0 solo quando un fattore è 0 (@cor:poly-product-nonzero per i polinomi, e lo stesso fatto per i numeri) diventa lo strumento principale per risolvere le equazioni. Dal Capitolo 7 in poi, il polinomio di secondo grado $ax^2 + bx + c$ è l'oggetto principale: le sue radici, il suo grafico e il suo valore massimo o minimo.

In S17 i polinomi si dividono con resto, come i numeri interi, e il teorema della divisione mette in relazione il valore $p(r)$ con la divisione per $x - r$. Nei libri successivi i polinomi di grado elevato approssimano altre funzioni, come $\sin x$ ed $e^x$, e torna il legame con il valore di posizione della Sezione 5: i metodi più veloci dei computer moltiplicano numeri grandi come polinomi.

## Altri libri

Gelfand e Shen [@gelfand1993] trattano i polinomi con molti problemi sui coefficienti, come l'@exr:poly-coefficient, e spiegano la griglia di un prodotto nello stesso modo. Rusczyk [@rusczyk2007] ha una lunga parte sui polinomi, con il metodo dell'@exr:poly-even-coefficients. Jacobs [@jacobs1979] moltiplica i polinomi con il modello dell'area e la griglia, come nella Sezione 4. Il libro giapponese per la terza media [@kodaira1992b] inizia l'anno con lo sviluppo di prodotti di polinomi, prima dei prodotti notevoli del Capitolo 4.
