---
title: Note
source: content/N4-ordinary-differential-equations/05-variable-coefficients/notes.md
source_hash: "850e5b32"
translator: agent
reviewed_by: ""
---

## Storia

Hoëné Wroński usò i determinanti costruiti a partire da un insieme di funzioni nel suo libro del 1812 contro la teoria lagrangiana delle funzioni analitiche. La storia dei determinanti di Thomas Muir li descrive: le loro righe sono le differenze successive delle funzioni, e in un punto i differenziali prendono il posto delle differenze [@muir1906]. Il determinante della @def:lvar-wronskian, con le derivate disposte nelle righe, porta oggi il nome di Wroński.

Niels Henrik Abel trovò la formula @eq:lvar-abel-two nel 1827 in un articolo sugli integrali definiti [@abel1827]. Per due soluzioni $y_1$, $y_2$ di $y'' + p y' + q y = 0$ eliminò $q$ e integrò, ottenendo $y_1 y_2' - y_2 y_1' = C e^{-\int p}$, l'espressione dell'@exr:lvar-abel-direct. Usò l'identità per trovare relazioni tra integrali definiti che risolvono equazioni di questo tipo. Joseph Liouville dimostrò la forma per equazioni d'ordine $n$ nel 1838 [@liouville1838].

Émile Mathieu incontrò l'equazione @eq:lvar-mathieu nel 1868, quando studiò le vibrazioni di una membrana con bordo ellittico [@mathieu1868]. In coordinate ellittiche l'equazione d'onda si separa, e il fattore angolare $P$ soddisfa $P'' + (R - 2h^2 \cos 2\alpha) P = 0$, che è l'@eq:lvar-mathieu con altri nomi per le costanti.

George William Hill studiò il moto del perigeo della Luna, il punto della sua orbita più vicino alla Terra. La sua memoria fu pubblicata separatamente nel 1877 e uscì di nuovo in Acta Mathematica nel 1886 [@hill1886]. Ridusse il problema a un'equazione lineare del secondo ordine il cui coefficiente è una serie di coseni nel tempo. Scrisse la soluzione come una serie di esponenziali, come nell'@exr:lvar-hill-paper, e ottenne infinite equazioni lineari per i coefficienti. Il loro determinante è di ordine infinito. Hill mostrò che la condizione sull'esponente $c$ prende la forma $\sin^2 \frac{\pi c}{2} = \nabla(0) \sin^2 \frac{\pi \sqrt{\theta_0}}{2}$, dove $\nabla(0)$ è il valore di tale determinante in $c = 0$ e $\theta_0$ è il termine costante del coefficiente. Enunciò il criterio perché $c$ sia reale, che stabilisce se la soluzione resta limitata, il contenuto del @thm:lvar-hill.

Gaston Floquet trattò nel 1883 un'equazione lineare di ordine qualsiasi i cui coefficienti hanno un periodo comune [@floquet1883]. Formò l'equazione di grado $n$ per i moltiplicatori della sostituzione che un periodo produce in un sistema fondamentale, e mostrò che per ogni radice $s$ esiste una soluzione con $f(t + T) = s f(t)$. Per radici ripetute appaiono polinomi in $t$, come nell'@exr:lvar-floquet-paper. Il suo metodo seguiva il lavoro di Fuchs sulle equazioni lineari.

## Dove porta questo capitolo

Il Capitolo 6 trova le soluzioni di equazioni a coefficienti analitici come serie di potenze. Le funzioni di Airy della @fig:lvar-basis e i polinomi di Legendre dell'@ex:lvar-legendre ne derivano, e l'equazione di Eulero-Cauchy dell'@eq:lvar-euler-cauchy è il modello per un punto singolare regolare. Il Capitolo 7 usa la funzione di Green @eq:lvar-green con condizioni al contorno a due estremi al posto delle condizioni iniziali. Il Capitolo 8 dimostra il teorema di confronto di Sturm, che dà l'intreccio degli zeri della @sec:lvar-second-order e degli zeri delle soluzioni oscillanti dell'@exr:lvar-euler-cauchy-solve, e la cui dimostrazione usa il wronskiano.

Il Capitolo 9 linearizza un sistema non lineare lungo una soluzione. Lungo un equilibrio il sistema lineare ha coefficienti costanti, ma lungo un'orbita periodica è un sistema periodico come nella @sec:lvar-floquet. Un moltiplicatore è allora sempre $1$, per lo spostamento lungo l'orbita, e gli altri moltiplicatori decidono la stabilità dell'orbita. Il Capitolo 12 e il volume sui sistemi dinamici usano questo fatto per i cicli limite. I diagrammi di stabilità dell'equazione di Hill riappaiono nel volume sulla fisica matematica, dove le funzioni di Mathieu descrivono onde in regioni ellittiche e in mezzi periodici.

## Altri libri

[@teschl2012, Capitolo 3] tratta i sistemi lineari a coefficienti variabili, la matrice principale, la formula di Liouville e la teoria di Floquet, con l'equazione di Hill come esempio principale. [@hirsch2013, Capitolo 7] incontra un sistema lineare a coefficienti variabili come equazione variazionale lungo una soluzione di un sistema non lineare.

In Mathlib il wronskiano di due funzioni non è definito, ma è il determinante `Matrix.det` di una matrice $2 \times 2$, e `Matrix.det_fin_two_of` lo sviluppa, come si usa nell'@exr:lvar-lean. L'esponenziale di una matrice è `NormedSpace.exp`, e `Matrix.exp_add_of_commute` dà $e^{A + B} = e^A e^B$ per matrici che commutano, il fatto alla base dell'@exr:lvar-scalar-multiple [@mathlib2026].
