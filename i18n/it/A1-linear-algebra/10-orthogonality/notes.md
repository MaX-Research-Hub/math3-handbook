---
title: Note
source: content/A1-linear-algebra/10-orthogonality/notes.md
source_hash: "1b7cb046"
translator: agent
reviewed_by: ""
---

## Storia

Il metodo della @sec:gram-schmidt è più antico del suo nome. Pierre-Simon Laplace ne usò una forma nel 1820, in un trattato sulla probabilità, per separare gli effetti di più incognite in un problema di minimi quadrati. In termini moderni i suoi passi sono vicini a quelli del processo modificato [@leon2013]. Jørgen Pedersen Gram, un attuario danese, incontrò il problema nell'adattamento di serie a dati. In una tesi del 1879, pubblicata in tedesco nel 1883 [@gram1883], costruì funzioni che sono ortogonali rispetto a una somma o a un integrale, una alla volta, e sviluppò una funzione in esse. Erhard Schmidt diede al processo la sua forma moderna nel 1907 [@schmidt1907], per funzioni con il prodotto interno $\int f g$, come un passo del suo lavoro sulle equazioni integrali. Schmidt stesso scrisse che la procedura era in sostanza quella di Gram. Il nome «Gram-Schmidt» arrivò dopo, e la forma matriciale $A = QR$ comparve con i computer.

Lo spazio con prodotto interno astratto nacque dallo studio delle funzioni. David Hilbert lavorò con successioni infinite i cui quadrati hanno somma finita, e Schmidt e Frigyes Riesz descrissero lo spazio di queste successioni nel linguaggio della geometria, con lunghezze, angoli e proiezioni. Gli assiomi della @def:inner-product furono formulati per spazi di qualsiasi dimensione negli anni Venti e Trenta, da John von Neumann tra gli altri.

Alston Householder introdusse le sue riflessioni per la fattorizzazione delle matrici nel 1958 [@householder1958]. Dimostrò che una successione di riflessioni riduce una matrice a forma triangolare e confrontò il costo e l'accuratezza con altri metodi. Wallace Givens aveva usato rotazioni piane per lo stesso scopo pochi anni prima. Il metodo di Householder divenne il modo standard per calcolare $A = QR$ e, attraverso di esso, per risolvere problemi di minimi quadrati, dopo che Gene Golub lo usò a questo scopo nel 1965. Che il processo di Gram-Schmidt modificato sia abbastanza accurato per i minimi quadrati, benché la sua $Q$ non sia ortogonale nelle ultime cifre, fu dimostrato da Åke Björck nel 1967 [@leon2013].

## Dove porta questo capitolo

Il Capitolo 11 proietta un vettore $\mathbf{b}$ che non appartiene a $C(A)$ su $C(A)$ e così trova la migliore soluzione di un sistema $A\mathbf{x} = \mathbf{b}$ che non ne ha. Le equazioni normali e la fattorizzazione $A = QR$ di questo capitolo sono i due modi per calcolarla, e la perdita di accuratezza della @fig:loss-of-orthogonality riappare come differenza tra i due. Il Capitolo 11 proietta anche funzioni su polinomi e su somme trigonometriche, con le funzioni ortogonali dell'@ex:orth-orthonormal-lists.

Il Capitolo 12 dimostra che ogni matrice simmetrica $S$ ammette una base ortonormale di autovettori, per cui $S = Q\Lambda Q^{\mathsf T}$ con una matrice ortogonale $Q$. La dimostrazione usa i complementi ortogonali. Il Capitolo 13 determina, per ogni matrice $A$, basi ortonormali dello spazio delle righe e dello spazio delle colonne che $A$ manda l'una nell'altra: è la decomposizione ai valori singolari. Nell'algebra lineare numerica, l'algoritmo QR per gli autovalori ripete più volte la fattorizzazione $A = QR$ e il prodotto $RQ$. A2 studia i prodotti interni sui numeri complessi, dove $\langle \mathbf{u}, \mathbf{v} \rangle$ e $\langle \mathbf{v}, \mathbf{u} \rangle$ sono coniugati. In spazi di dimensione infinita, come lo spazio delle funzioni a quadrato integrabile, la proiezione su un sottospazio chiuso è alla base dell'analisi di Fourier e della meccanica quantistica.

## Altri libri

[@axler2024, Chapter 6] sviluppa gli spazi con prodotto interno, le basi ortonormali, Gram-Schmidt, i complementi ortogonali e il problema di minimizzazione nel quadro astratto di questo capitolo, con scalari complessi fin dall'inizio. [@strang2023, Chapter 4] tratta l'ortogonalità dei quattro sottospazi, le proiezioni, i minimi quadrati e Gram-Schmidt con molte figure ed esempi in $\mathbb{R}^n$. [@trefethenbau1997, Lectures 7 to 10] presenta la fattorizzazione QR, Gram-Schmidt, la sua forma modificata e la triangolazione di Householder dal punto di vista computazionale, con il conteggio delle operazioni. [@higham2002, Chapter 19] dimostra le stime dell'errore per il QR di Householder e per il Gram-Schmidt modificato. [@gallier2011, Chapter 8] dimostra che ogni applicazione ortogonale è un prodotto di riflessioni, il teorema dell'@exr:orth-cartan-dieudonne.
