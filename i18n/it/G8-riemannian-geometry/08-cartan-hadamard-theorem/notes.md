---
title: Note
source: content/G8-riemannian-geometry/08-cartan-hadamard-theorem/notes.md
source_hash: "f288b7e0"
translator: agent
reviewed_by: ""
---

## Storia

Per le superfici, la geometria alla base del teorema è più antica di Hadamard. Il suo articolo dice in una nota che Jacobi affermò che su una superficie con $K < 0$ due geodetiche vicine non si incontrano due volte. Cita von Mangoldt [@vonmangoldt1881], che dà, dopo Thomson e Tait, una dimostrazione del fatto che su una superficie semplicemente connessa due geodetiche che si incontrano non si incontrano di nuovo. Hadamard [@hadamard1898] studiò superfici con $K < 0$ che possono non essere semplicemente connesse. Dimostrò che ogni classe di omotopia di curve tra due punti contiene esattamente una geodetica. Studiò inoltre le geodetiche chiuse e quelle asintotiche. Il caso di ogni dimensione sta nel libro di Cartan [@cartan1928].

Il libro [@bridson1999] riporta che Cartan trovò il punto fisso di un gruppo compatto e che usò un centro diverso da quello della palla minima. Bruhat e Tits usarono in seguito la palla minima. Preissmann [@preissmann1943] studiò i gruppi delle varietà chiuse con $K < 0$ e dimostrò il @thm:chad-preissmann. L'estensione ai gruppi risolubili nell'@exr:chad-byers è dovuta a Byers [@byers1970], e la crescita esponenziale nell'@exr:chad-milnor a Milnor [@milnor1968].

Per $K \le 0$ il gruppo di una varietà compatta può contenere $\mathbb{Z}^k$. Gromoll e Wolf [@gromollwolf1971] e Lawson e Yau [@lawsonyau1972] mostrarono che la varietà contiene allora un toro piatto di dimensione $k$, come immagine totalmente geodetica.

## Dove porta

Il Capitolo 9 confronta i triangoli per $K \ge k$, dove le disuguaglianze hanno il verso opposto, e usa le semirette. Il Capitolo 10 costruisce varietà con $K = -1$ come quozienti di $\mathbb{H}^n$. Il Capitolo 11 mostra che le matrici definite positive di determinante $1$ formano una varietà di Hadamard. Usa il @thm:chad-cartan-fixed-point per trovare i sottogruppi compatti massimali di $\mathrm{SL}(n, \mathbb{R})$, e calcola il punto con la media minima dei quadrati delle distanze.

## Altri libri

[@docarmo1992, Capitolo 7] dimostra il teorema di Cartan-Hadamard, e il Capitolo 12 di quel libro tratta i gruppi delle varietà con $K < 0$. [@petersen2016, Capitolo 6] e [@lee2018, Capitolo 12] trattano tutti e due gli argomenti. [@bridsonhaefliger1999, Parte II] lavora con spazi metrici fin dall'inizio: il Capitolo II.2 ha il centro di un insieme limitato, il II.6 gli assi, il II.7 il teorema del toro piatto e il II.8 i punti all'infinito.

Mathlib ha i rivestimenti come `IsCoveringMap` e la legge del parallelogramma, che è il caso di $\mathbb{R}^n$ dell'@eq:chad-cat0 con $t = \frac{1}{2}$. Non ha ancora la curvatura sezionale né il teorema di Cartan-Hadamard [@mathlib2026].
