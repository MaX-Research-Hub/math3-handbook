---
title: Note
source: content/S23-vectors-and-complex-numbers/02-coordinates/notes.md
source_hash: "d8f3992f"
translator: agent
reviewed_by: ""
---

## Storia

René Cartesio pubblicò il suo metodo delle coordinate nel 1637, come appendice del suo *Discorso sul metodo*. Pierre de Fermat ebbe la stessa idea più o meno nello stesso periodo, in un manoscritto che circolava tra amici [@stillwell2010, Capitolo 7]. Entrambi indicarono i punti con coppie di numeri e trasformarono le curve in equazioni. Nessuno dei due scrisse i vettori come coppie di numeri.

Le componenti dei vettori arrivarono con i quaternioni di William Rowan Hamilton nel 1843. Un quaternione ha una parte fatta di tre numeri, con tre simboli unitari $i$, $j$ e $k$, e Hamilton chiamò questa parte un vettore [@crowe1967]. Negli anni Ottanta dell'Ottocento Josiah Willard Gibbs e Oliver Heaviside mantennero le lettere $\mathbf{i}$, $\mathbf{j}$ e $\mathbf{k}$ per i versori degli assi [@crowe1967]. Per questo molti libri le usano ancora oggi. Questo libro scrive $\mathbf{e}_1$, $\mathbf{e}_2$ e $\mathbf{e}_3$, come fa A1, *Algebra lineare*, (@rem:coord-ij).

## Dove porta questo capitolo

Il Capitolo 3 usa le componenti per calcolare gli angoli tra vettori con un nuovo prodotto, il prodotto scalare. Il Capitolo 5 aggiunge una terza componente per i vettori nello spazio. La formula del punto di divisione, il @thm:coord-section, ha la stessa forma nello spazio.

In A1, *Algebra lineare*, un vettore è una lista di $n$ numeri, scritta come colonna, e le regole della @prop:coord-rules diventano la definizione di somma e multiplo. Il numero $u_1 v_2 - u_2 v_1$ della @prop:coord-parallel è il determinante dei due vettori. Misura l'area del parallelogramma che i due vettori generano (@exr:coord-area), e A1, *Algebra lineare*, gli dedica un intero capitolo.

Nella libreria Lean di questo libro un vettore del piano in componenti è una funzione che assegna un numero reale a ciascuno dei due indici. Le regole della @prop:coord-rules si dimostrano allora calcolando ogni componente.

## Altri libri

Gelfand, Glagoleva e Kirillov [@gelfand1990] hanno scritto un breve libro sul metodo delle coordinate per studenti delle superiori, con molti problemi. Strang e Herman [@strang2016, Sezione 2.1] trattano le componenti con esempi di fisica. Rusczyk [@rusczyk2009] ha problemi sui vettori in coordinate a livello di gara. Hefferon [@hefferon2020, Capitolo Uno, Sezione II] passa dalle frecce alle colonne di numeri, come fa A1, *Algebra lineare*.
