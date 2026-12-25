---
title: Note
source: content/N4-ordinary-differential-equations/02-linear-systems/notes.md
source_hash: "b6130f2f"
translator: agent
reviewed_by: ""
---

## Storia

Leonhard Eulero risolse le equazioni lineari di ordine qualsiasi a coefficienti costanti omogenee in un articolo pubblicato nel 1743 [@euler1743]. Ridusse il problema alle radici di un'equazione algebrica, l'equazione caratteristica della @sec:lsys-order-n.

Michael Deakin fa risalire la trasformata di Laplace a Eulero, che nel 1737 cercò soluzioni di equazioni differenziali sotto forma di integrali, fino a Gustav Doetsch, nel cui lavoro la trasformata assunse la forma moderna [@deakin1981; @deakin1982]. Pierre-Simon Laplace costruì la sua Théorie analytique des probabilités del 1812 sulle funzioni generatrici, e trasformate di questo tipo vi compaiono come strumenti di probabilità [@laplace1812]. In un articolo successivo Deakin mostra che la trasformata della @def:lsys-laplace fu usata per la prima volta nella sua forma moderna da Harry Bateman nel 1910, e che Doetsch la codificò negli anni Venti. In quegli anni gli ingegneri risolvevano ancora i loro problemi di Cauchy con il calcolo operazionale di Oliver Heaviside, e la trasformata lo sostituì solo in seguito [@deakin1992].

E. J. Putzer pubblicò il suo metodo nel 1966, con il titolo «Avoiding the Jordan canonical form in the discussion of linear systems with constant coefficients» [@putzer1966]. Il titolo enuncia lo scopo della @prop:lsys-putzer: una formula per $e^{tA}$ che richiede solo gli autovalori e il teorema di Cayley-Hamilton.

Cleve Moler e Charles Van Loan scrissero una rassegna dei modi di calcolare l'esponenziale di una matrice nel 1978, e vi tornarono venticinque anni dopo [@molervanloan2003]. La serie, i metodi tramite autovettori e la forma di Jordan falliscono tutti per alcune matrici, come l'@exr:lsys-dubious mostra per la serie. La loro conclusione è a favore del metodo di scalare ed elevare al quadrato con un'approssimazione di Padé.

## Dove porta questo capitolo

Il Capitolo 3 dimostra esistenza e unicità per sistemi non lineari mediante iterazione di Picard, di cui l'@exr:lsys-picard-series è il caso lineare. Il Capitolo 5 tratta sistemi lineari a coefficienti variabili, dove il @pit:lsys-variable-coefficients mostra che l'esponenziale non funziona più e la matrice fondamentale e il wronskiano ne prendono il posto. Il Capitolo 7 risolve problemi al contorno con le funzioni di Green, che per le condizioni al contorno fanno ciò che la risposta impulsiva fa per i valori iniziali. Il Capitolo 9 linearizza un sistema non lineare in un equilibrio, e la classificazione del @thm:lsys-classification descrive allora il ritratto vicino all'equilibrio, per i tipi che non stanno su un confine. Il Capitolo 10 studia la stabilità con funzioni di Ljapunov, e i sistemi lineari stabili della @sec:lsys-planar ne forniscono i primi esempi. C1 calcola $e^{tA}$ in virgola mobile. N9 tratta l'equazione del calore come un sistema lineare di dimensione infinita, risolto tramite l'esponenziale dell'operatore di Laplace.

## Altri libri

[@hirsch2013, Capitoli 2-6] sviluppano i sistemi lineari piani, i loro ritratti di fase e il piano traccia-determinante, e poi le dimensioni superiori con la forma di Jordan. [@teschl2012, Capitolo 3] dà l'esponenziale di una matrice, i sistemi lineari autonomi e le equazioni di ordine $n$, con la forma di Jordan. [@molervanloan2003] confronta gli algoritmi per $e^{tA}$. In Mathlib l'esponenziale di una matrice è `NormedSpace.exp`. I fatti usati nel capitolo sono `Matrix.exp_diagonal`, `Matrix.exp_blockDiagonal`, `Matrix.exp_add_of_commute` e `hasDerivAt_exp_smul_const`, la derivata di $t \mapsto e^{tA}$. Il prodotto di una matrice e di un vettore è `Matrix.mulVec`. Mathlib non ha una classificazione dei sistemi piani, nessuna formula di Putzer e nessuna trasformata di Laplace di funzioni su $[0, \infty)$ [@mathlib2026].
