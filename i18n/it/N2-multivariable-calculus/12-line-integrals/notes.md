---
title: Note
source: content/N2-multivariable-calculus/12-line-integrals/notes.md
source_hash: "b9a81134"
translator: agent
reviewed_by: ""
---

## Storia

Il test $\partial P / \partial y = \partial Q / \partial x$ per un'espressione esatta $P \, dx + Q \, dy$ è più antico dei campi vettoriali. Compare negli articoli di Clairaut del 1739 e 1740 sulle equazioni differenziali [@katz1981], dove si stabilisce se l'equazione $P \, dx + Q \, dy = 0$ ha una soluzione della forma $f(x, y) = \text{cost}$. Nel XIX secolo Green, Cauchy e Riemann usarono gli integrali di linea per gli integrali nel piano, e questi entrarono a far parte della teoria del potenziale della gravità e dell'elettricità. La parola potenziale per una funzione il cui gradiente è una forza risale a Green nel 1828 e a Gauss nel 1840 [@green1828; @gauss1840].

La dimostrazione del @thm:poincare-lemma tramite l'integrale lungo segmenti da un centro è la dimostrazione standard del lemma di Poincaré per le forme differenziali. Poincaré studiò integrali di questo tipo su superfici nei suoi articoli del 1886 e 1887 sugli integrali doppi [@poincare1887]. Vito Volterra enunciò e dimostrò il lemma in $n$ dimensioni nel 1889 [@volterra1889; @samelson2001]. Il campo angolare è il primo esempio di campo chiuso non esatto. Il numero di esempi indipendenti di questo tipo su un insieme aperto ne misura i buchi, e questa idea si è sviluppata nella coomologia di de Rham del XX secolo.

La tesi di Gauss del 1799 diede una dimostrazione del teorema fondamentale dell'algebra che si fonda sulla geometria delle curve piane [@gauss1799]. Gauss considerò le curve su cui la parte reale e la parte immaginaria del polinomio sono nulle, lontano dall'origine e all'interno di un cerchio grande, e sostenne che devono incontrarsi. Alcuni passaggi sul comportamento di queste curve non furono dimostrati, anche secondo i criteri del suo tempo [@smale1981]. Alexander Ostrowski colmò la lacuna nel 1920 [@ostrowski1920]. La dimostrazione dell'@exr:li-fta, con il numero di avvolgimento e un'omotopia di curve, è una forma moderna della stessa idea.

## Dove porta

Il Capitolo 13 dimostra il teorema di Green, che trasforma un integrale di linea lungo il bordo di una regione piana in un integrale doppio sulla regione. Il teorema spiega l'@exr:li-ellipse-circulation e l'@ex:li-square, e calcola il numero di avvolgimento di una curva chiusa semplice. I Capitoli 14 e 15 integrano su superfici e dimostrano i teoremi di Stokes e di Gauss nello spazio. Il Capitolo 16 scrive $P \, dx + Q \, dy$ come forma differenziale di grado 1, i campi chiusi di questo capitolo come forme chiuse e i campi conservativi come forme esatte. Un volume di analisi complessa usa gli integrali di linea nel piano complesso, e il numero di avvolgimento dà il principio dell'argomento e il teorema dei residui. In topologia, il numero di avvolgimento è il grado di un'applicazione della circonferenza in sé, e mostra che nel piano privato di un punto alcuni lacci non si possono contrarre in un punto.

## Altri libri

[@fulton1995, Parte I] costruisce un primo corso di topologia sugli integrali di linea e i numeri di avvolgimento di insiemi piani, e dimostra il teorema fondamentale dell'algebra e il teorema della curva di Jordan. [@spivak1965, Capitolo 4] dimostra il lemma di Poincaré per forme di ogni grado su insiemi stellati, con lo stesso integrale lungo segmenti. [@munkres1991, Capitolo 6] e [@hubbard2015, Capitolo 6] trattano gli integrali di linea come integrali di forme lungo curve e dimostrano il lemma nello stesso modo. Mathlib contiene l'integrale di linea di una $1$-forma lungo un cammino come `curveIntegral`, e la derivata di un integrale rispetto a un parametro come `hasFDerivAt_integral_of_dominated_of_fderiv_le` [@mathlib2026].
