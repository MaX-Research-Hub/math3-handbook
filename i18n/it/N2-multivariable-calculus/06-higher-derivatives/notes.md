---
title: Note
source: content/N2-multivariable-calculus/06-higher-derivatives/notes.md
source_hash: "6fc9bf91"
translator: agent
reviewed_by: ""
---

## Storia

Eulero e Clairaut utilizzarono l'uguaglianza $f_{xy} = f_{yx}$ intorno al 1740, nei loro lavori sulle famiglie di curve e sulle forme differenziali. I loro ragionamenti, e diversi altri successive, davano per scontato lo scambio di due limiti, che è il punto difficile del @thm:schwarz. Hermann Amandus Schwarz fornì nel 1873 una dimostrazione con un'ipotesi esplicita, la continuità di una derivata parziale mista [@schwarz1873]. Nell'analisi di Genocchi del 1884, edita con molte aggiunte da Giuseppe Peano, Peano mostrò con un esempio del tipo dell'@ex:hder-peano-counterexample che è necessaria un'ipotesi [@genocchi1884].

Laplace utilizzò l'equazione $\Delta u = 0$ per il potenziale gravitazionale negli anni 1780. Gauss fondò la teoria di tali potenziali in una memoria del 1840 [@gauss1840]. Egli dimostrò che il potenziale è la media dei suoi valori su ciascuna sfera in una regione priva di masse, e che ivi non ha né massimo né minimo. Queste sono la proprietà del valor medio dell'@exr:hder-mean-value-property e il principio di massimo dell'@exr:hder-maximum-principle. Il nome «funzione armonica» arrivò dopo, nel XIX secolo.

La notazione con multi-indici divenne comune nel XX secolo, con la teoria delle equazioni differenziali alle derivate parziali. Trasforma la formula di Taylor in $n$ variabili nella formula di una variabile con $\alpha$ al posto di $k$.

## Dove porta

Il Capitolo 7 usa la formula di Taylor del secondo ordine per classificare i punti critici: in un punto con $\nabla f = \mathbf{0}$, la matrice hessiana decide nella maggior parte dei casi tra un minimo, un massimo e una sella, come nella @fig:hder-hessian-shapes. Il Capitolo 8 richiede applicazioni di classe $C^1$ e $C^k$ per i teoremi della funzione inversa e delle funzioni implicite. Il laplaciano ritorna nel Capitolo 15 con il teorema di Gauss, che dà $\int \Delta u = \int \nabla u \cdot \mathbf{n}$, e nei volumi sulle equazioni differenziali con le equazioni del calore, delle onde e di Laplace. La formula a cinque punti è l'inizio dei metodi numerici per tali equazioni.

## Altri libri

[@spivak1965, Capitolo 2] dimostra la simmetria delle derivate seconde con la differenza doppia, come qui. [@rudin1976, Capitolo 9] enuncia il teorema di Schwarz con ipotesi più deboli e dà la formula di Taylor per applicazioni di classe $C^k$. [@hubbard2015, Capitolo 3] tratta i polinomi di Taylor in più variabili con multi-indici e molti esempi. [@axler2001] è una breve e leggibile introduzione alle funzioni armoniche, con la proprietà del valor medio e il principio di massimo all'inizio. [@evans2010, Capitolo 2] dimostra gli stessi risultati per l'equazione di Laplace in $\mathbb{R}^n$ come parte di un corso sulle equazioni differenziali alle derivate parziali.
