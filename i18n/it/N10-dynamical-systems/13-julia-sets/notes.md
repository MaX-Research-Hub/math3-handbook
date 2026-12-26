---
title: Note
source: content/N10-dynamical-systems/13-julia-sets/notes.md
source_hash: "748ba3ad"
translator: agent
reviewed_by: ""
---

## Storia

Cayley si chiese nel 1879 quale radice di un polinomio trova il metodo di Newton da un dato punto iniziale complesso, risolse il caso di secondo grado e trovò difficile quello di terzo [@cayley1879]. Böttcher dimostrò nel 1904 che un polinomio vicino a $\infty$ è coniugato a una potenza [@bottcher1904]. La teoria delle iterazioni cominciò con le memorie di Julia [@julia1918] e Fatou [@fatou1919], con le famiglie normali di Montel come strumento. Julia scrisse la sua per il Grand Prix dell'Accademia di Parigi del 1918. Dimostrarono l'invarianza completa, la densità dei cicli repulsivi e delle orbite all'indietro, che ogni ciclo attrattivo attira un punto critico, e la dicotomia del @thm:jul-dichotomy. La memoria di Julia vinse il premio. Il lavoro di Fatou, in tre lunghe parti, uscì nello stesso periodo, e i due erano arrivati in modo indipendente a molti risultati uguali. Il teorema di Montel sui valori eccezionali diede loro lo strumento per dimostrare che l'insieme di Julia è grande. Poi l'argomento dormì per sessant'anni. Lo svegliarono le immagini al calcolatore: Brooks e Matelski disegnarono l'insieme dei parametri nel 1978 [@brooks1981], e Mandelbrot lo disegnò e lo studiò nel 1980 [@mandelbrot1980]. Douady e Hubbard dimostrarono che $M$ è connesso e ne costruirono la combinatoria nelle note di Orsay [@douady1982; @douady1984]. Shishikura dimostrò che $\partial M$ ha dimensione $2$ [@shishikura1998], e Klebanoff spiegò il $\pi$ nei numeri di passi di fuga vicino alla cuspide [@klebanoff2001].

## Dove porta

N41, *Dinamica olomorfa*, studia le applicazioni razionali sulla sfera di Riemann con gli strumenti di N29. Lì le coordinate di Böttcher e i raggi esterni descrivono $J_c$ e $M$, il teorema di Sullivan dice che ogni componente dell'insieme di Fatou è definitivamente periodica, e torna la questione aperta della connessione locale di $M$.

## Altri libri

[@devaney2003] tratta la famiglia quadratica nei casi reale e complesso al livello di questo capitolo. [@carleson1993] è un breve testo per la laurea magistrale, e [@milnor2006] è quello di riferimento; tutti e due dimostrano il @thm:jul-dichotomy e il teorema di Montel sui valori eccezionali.

In Mathlib [@mathlib2026], `Function.IsFixedPt` dice che un punto è fisso e `Function.IsFixedPt.iterate` che resta fisso per le iterate, mentre `Function.iterate_add_apply` scompone $f^{m+n}$ (@exr:jul-lean). `Polynomial.Chebyshev.T_two` e `Polynomial.Chebyshev.T_mul` danno i polinomi di Chebyshev del @thm:jul-chebyshev, e `Polynomial.newtonMap` è l'applicazione di Newton dell'ultima sezione. Gli insiemi di Julia, l'insieme di Mandelbrot e l'insieme di Fatou non sono ancora in Mathlib.
