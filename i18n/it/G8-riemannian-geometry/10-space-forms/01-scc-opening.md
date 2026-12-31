---
title: Lo stesso in ogni punto
source: content/G8-riemannian-geometry/10-space-forms/01-scc-opening.md
source_hash: "140a3dec"
translator: agent
reviewed_by: ""
---

Per il @thm:jac-local-isometry una varietà a curvatura costante $1$, $0$ o $-1$ appare vicino a ogni punto come $S^n$, $\mathbb{R}^n$ o $\mathbb{H}^n$. Una piccola creatura con un righello non può scoprire dove si trova. Su larga scala le varietà differiscono. $S^2$ e $\mathbb{R}P^2$ hanno $K = 1$. Il piano, il cilindro, il toro piatto e la bottiglia di Klein hanno $K = 0$.

Il dodecaedro dà esempi in dimensione $3$. Se guardi una faccia di fronte, la faccia opposta, dietro, è ruotata di $36°$. Quindi un incollaggio delle facce opposte richiede una rotazione di un multiplo dispari di $36°$, cioè di $\frac{1}{10}$, $\frac{3}{10}$ o $\frac{5}{10}$ di un giro completo, a sinistra o a destra. I $30$ spigoli si raggruppano allora in classi: due spigoli stanno nella stessa classe se una catena di incollaggi li mette in corrispondenza. Perché si ottenga una varietà, la somma degli angoli di una classe deve essere $360°$. La funzione `Dodecahedron` in `examples/G8/spaceforms` conta le classi.

| Rotazione | Classi di spigole | Classi di vertici | Angolo necessario | Geometria |
| --- | --- | --- | --- | --- |
| $\frac{1}{10}$ | $10$ classi di $3$ | $5$ | $120°$ | $S^3$ |
| $\frac{3}{10}$ | $6$ classi di $5$ | $1$ | $72°$ | $\mathbb{H}^3$ |
| $\frac{5}{10}$ | $15$ classi di $2$ | $10$ | $180°$ | $S^3$ |

Un dodecaedro in $\mathbb{R}^3$ ha angolo $116.565°$ con ogni grandezza. Sulla sfera l'angolo cresce con la grandezza, e nello spazio iperbolico si riduce. Così si possono costruire tutte e tre le righe. Nell'ultima riga le facce stanno su una stessa sfera massima, il dodecaedro è la metà di $S^3$, e la varietà è $\mathbb{R}P^3$. La prima riga è la sfera di Poincaré (Sezione 10.5), e la seconda è lo spazio di Seifert e Weber (Sezione 10.8).

Nessuna riga riguarda $\mathbb{R}^3$. Ma un cubo con le facce opposte incollate per traslazioni è un toro piatto, poiché gli angoli sono $90°$ e ogni classe ha quattro spigoli.

::: check chk:scc-opening
1. Gli angoli ai vertici di un quadrato sono $90°$. Incolla i lati opposti per traslazioni. Quante classi di vertici ci sono, e qual è la somma degli angoli?
2. Perché una rotazione di $\frac{2}{10}$ non si può usare per il dodecaedro?
3. Una sfera di raggio $2$ e una sfera di raggio $1$ possono avere aperti isometrici?
:::
