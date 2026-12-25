---
title: Riepilogo
source: content/A1-linear-algebra/01-vectors/summary.md
source_hash: "577b231a"
translator: agent
reviewed_by: ""
---

- Un vettore in $\mathbb{R}^n$ è un elenco di $n$ numeri reali. In $\mathbb{R}^2$ e $\mathbb{R}^3$ è anche una freccia, e i due punti di vista danno le stesse somme e gli stessi multipli.
- I vettori si sommano e si moltiplicano per un numero componente per componente. La somma di due frecce è la diagonale del loro parallelogramma, e le otto regole della @prop:vector-arithmetic seguono dalle regole dei numeri.
- Una combinazione lineare è una somma di multipli di vettori. Un vettore non nullo genera una retta, due vettori un piano o una retta, e tre vettori di $\mathbb{R}^3$ tutto lo spazio o qualcosa di meno.
- Il robot dell'inizio raggiunge $(8, 9)$ con 3 mosse $\mathbf{u}$ e 2 mosse $\mathbf{v}$, e ogni punto del piano con frazioni di mosse.
- Il prodotto scalare $\mathbf{u} \cdot \mathbf{v} = u_1 v_1 + \dots + u_n v_n$ dà la lunghezza $\lVert \mathbf{v} \rVert = \sqrt{\mathbf{v} \cdot \mathbf{v}}$, l'angolo tramite $\mathbf{u} \cdot \mathbf{v} = \lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert \cos\theta$, e il criterio $\mathbf{u} \cdot \mathbf{v} = 0$ per gli angoli retti.
- La disuguaglianza di Cauchy-Schwarz $|\mathbf{u} \cdot \mathbf{v}| \leq \lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert$ vale in ogni $\mathbb{R}^n$, con uguaglianza esattamente quando un vettore è un multiplo dell'altro. Dà la disuguaglianza triangolare e rende la formula dell'angolo una definizione in $\mathbb{R}^n$.
- Una retta è $\mathbf{p} + t\mathbf{d}$. Un piano in $\mathbb{R}^3$ è $\mathbf{n} \cdot \mathbf{x} = \mathbf{n} \cdot \mathbf{p}$, determinato da un punto e da un vettore normale, e la distanza di un punto dal piano è un'ombra sulla normale.
- Il prodotto vettoriale $\mathbf{u} \times \mathbf{v}$ in $\mathbb{R}^3$ è ortogonale a $\mathbf{u}$ e $\mathbf{v}$, e la sua lunghezza è l'area del loro parallelogramma. Il prodotto misto $\mathbf{u} \cdot (\mathbf{v} \times \mathbf{w})$ è un volume con segno.
- Tutto tranne il prodotto vettoriale funziona in $\mathbb{R}^n$ per ogni $n$, dove le dimostrazioni sostituiscono le figure.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\mathbf{v}$ | un vettore, in grassetto | @sec:arrows-and-lists |
| $\mathbb{R}^n$ | i vettori con $n$ componenti reali | @sec:arrows-and-lists |
| $\mathbf{0}$ | il vettore nullo | @sec:sums-and-multiples |
| $\operatorname{span}(\mathbf{v}_1, \dots, \mathbf{v}_k)$ | il sottospazio generato da un elenco di vettori | @sec:linear-combinations |
| $\mathbf{e}_i$ | il vettore della base canonica con componente 1 nella posizione $i$ | @sec:linear-combinations |
| $\mathbf{u} \cdot \mathbf{v}$ | il prodotto scalare | @sec:dot-length-angle |
| $\lVert \mathbf{v} \rVert$ | la lunghezza di un vettore | @sec:dot-length-angle |
| $\mathbf{u} \times \mathbf{v}$ | il prodotto vettoriale in $\mathbb{R}^3$ | @sec:cross-product |
