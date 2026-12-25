---
title: Riepilogo
source: content/A1-linear-algebra/06-linear-maps/summary.md
source_hash: "f9ab2da5"
translator: agent
reviewed_by: ""
---

- Un'applicazione lineare $T \colon V \to W$ conserva somme e multipli. Manda $\mathbf{0}$ in $\mathbf{0}$ e ogni combinazione lineare nella stessa combinazione delle immagini. Matrici, derivata, integrale, valutazione, trasposta, traccia e gli spostamenti di successioni sono applicazioni lineari.
- Un'applicazione lineare è determinata dai suoi valori su una base, e tali valori possono essere scelti liberamente (@prop:map-from-basis).
- Il nucleo $\ker T$ e l'immagine $\operatorname{im} T$ sono sottospazi. L'applicazione è iniettiva esattamente quando $\ker T = \{\mathbf{0}\}$. Le soluzioni di $T\mathbf{v} = \mathbf{w}$ sono una soluzione più il nucleo.
- Il teorema del rango: $\dim V = \dim \ker T + \dim \operatorname{im} T$ per $V$ di dimensione finita. Un'applicazione iniettiva non può abbassare la dimensione, un'applicazione suriettiva non può alzarla, e tra spazi con la stessa dimensione finita iniettiva e suriettiva coincidono.
- Ogni applicazione lineare da $\mathbb{R}^n$ a $\mathbb{R}^m$ è una matrice, con colonne $T\mathbf{e}_j$. In basi $\mathcal{B}$ e $\mathcal{C}$, la matrice $[T]_{\mathcal{C}\mathcal{B}}$ ha colonne $[T\mathbf{v}_j]_{\mathcal{C}}$, e $[T\mathbf{v}]_{\mathcal{C}} = [T]_{\mathcal{C}\mathcal{B}}[\mathbf{v}]_{\mathcal{B}}$. La matrice di una composizione è il prodotto delle matrici.
- La matrice di cambio di base $P$ ha come colonne i nuovi vettori di base, nelle vecchie coordinate. Trasforma le nuove coordinate nelle vecchie, e la matrice di un operatore nella nuova base è $P^{-1}AP$.
- Le matrici di un operatore in basi diverse sono simili. Matrici simili hanno la stessa traccia e lo stesso rango, ma tracce e ranghi uguali non rendono due matrici simili.
- Un isomorfismo è un'applicazione lineare biiettiva, e la sua inversa è lineare. Due spazi di dimensione finita sono isomorfi esattamente quando hanno la stessa dimensione.
- Per una matrice quadrata $A$, sette enunciati dicono la stessa proprietà. Sono: $A$ è invertibile, $A\mathbf{x} = \mathbf{0}$ ha solo la soluzione $\mathbf{0}$, le colonne sono indipendenti, le colonne generano lo spazio, il rango è pieno, la forma ridotta è $I$, e $A$ è un prodotto di matrici elementari.
- Le coordinate omogenee aggiungono un'ultima componente uguale a 1. Traslazioni, rotazioni attorno a un punto qualsiasi e la prospettiva di una telecamera diventano così matrici, e un'intera catena di passi diventa un unico prodotto.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\ker T$ | il nucleo di un'applicazione lineare, i vettori che manda in 0 | @sec:kernel-and-image |
| $\operatorname{im} T$ | l'immagine di un'applicazione lineare, i vettori $T\mathbf{v}$ che raggiunge | @sec:kernel-and-image |
| $[T]_{\mathcal{C}\mathcal{B}}$ | la matrice di $T$ nella base $\mathcal{B}$ del dominio e nella base $\mathcal{C}$ del codominio | @sec:matrix-of-a-map |
| $V \cong W$ | gli spazi vettoriali $V$ e $W$ sono isomorfi | @sec:isomorphisms |
