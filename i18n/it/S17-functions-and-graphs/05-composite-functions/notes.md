---
title: Note
source: content/S17-functions-and-graphs/05-composite-functions/notes.md
source_hash: "8daff7f7"
translator: agent
reviewed_by: ""
---

## Storia

Leonhard Euler (Eulero) usò per la prima volta la notazione $f(x)$ nel 1734 [@miller2026fn]. Richard Dedekind, in un lavoro del 1888, descrisse una funzione come un'applicazione di un insieme in un altro insieme. Lì introdusse la composizione tra applicazioni, l'applicazione identità e le applicazioni iniettive [@miller2026fn]. L'@exr:fcomp-dedekind usa le sue idee.

G. H. Hardy usò il nome «composite function», cioè funzione composta, nel suo libro *A Course of Pure Mathematics* del 1908, insieme al nome «funzione di funzione». Seguiva il nome francese «fonction composée» [@miller2026c].

## Dove porta

Il Capitolo 6 fa funzionare una macchina al contrario. L'inversa $f^{-1}$ di una funzione $f$ soddisfa $f^{-1} \circ f = \mathrm{id}$, e l'identità della Sezione 2 è il fulcro di quel capitolo. In S18 l'esponenziale e il logaritmo formano una coppia di questo tipo. Molte funzioni di S18 e di S24 sono composizioni di poche funzioni di base, e S24 studia proprio in questo modo le funzioni costruite a partire da altre.

In N1 la regola di derivazione delle funzioni composte calcola la pendenza di una funzione composta a partire dalle pendenze delle sue macchine. La scomposizione della Sezione 4 è il primo passo di ogni applicazione della regola di derivazione delle funzioni composte. Le iterate e i punti fissi tornano in S20, dove una successione $x_{n + 1} = f(x_n)$ è definita per ricorrenza. Il metodo di Erone nella Sezione 5 è un caso del metodo di Newton in N1.

## Altri libri

Gelfand, Glagoleva e Shnol [@gelfand1990b] costruiscono i grafici di funzioni complicate a partire dai grafici di funzioni semplici, passo dopo passo, nel modo della Sezione 4. Rusczyk e Crawford [@rusczyk2008] trattano funzioni e loro composizioni con molti problemi di gara, alcuni nello spirito dell'@exr:fcomp-cycle. Il libro giapponese per il decimo anno di scuola [@kodaira1996] sposta il grafico di $y = ax^2$ in un nuovo vertice. Nel linguaggio di questo capitolo, un tale spostamento è una composizione con macchine lineari, come nella @prop:fcomp-combined.
