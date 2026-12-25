---
title: Esercizi
source: content/S23-vectors-and-complex-numbers/03-dot-product/exercises.md
source_hash: "25d37810"
translator: agent
reviewed_by: ""
---

::: exercise exr:dot-compute {level=1}
Calcola i prodotti scalari.

(a) $(2, 3) \cdot (4, -1)$ (b) $(-1, 5) \cdot (5, 1)$ (c) $(0, 7) \cdot (3, -2)$ (d) $(3, 4) \cdot (3, 4)$
:::

::: exercise exr:dot-number-or-vector {level=1}
Siano $\mathbf{u} = (1, 2)$, $\mathbf{v} = (3, -1)$ e $\mathbf{w} = (2, 2)$. Per ogni espressione, di' se è un numero, se è un vettore o se non ha senso. Calcola quelle che hanno senso.

(a) $\mathbf{u} \cdot \mathbf{v}$ (b) $(\mathbf{u} \cdot \mathbf{v})\,\mathbf{w}$ (c) $\mathbf{u} \cdot (\mathbf{v} \cdot \mathbf{w})$ (d) $\mathbf{u} \cdot \mathbf{v} + \mathbf{w}$ (e) $(\mathbf{u} + \mathbf{v}) \cdot \mathbf{w}$ (f) $\lVert \mathbf{u} \rVert\,\mathbf{v}$

(g) Ali scrive $\mathbf{u} \cdot \mathbf{v} = (3, -2)$. Spiega l'errore ad Ali in una frase.
:::

::: exercise exr:dot-angles {level=1}
Trova l'angolo tra i vettori.

(a) $(1, 0)$ e $(1, 1)$ (b) $(1, \sqrt{3})$ e $(-1, \sqrt{3})$ (c) $(2, -1)$ e $(-4, 2)$
:::

::: exercise exr:dot-perpendicular-k {level=1}
(a) Trova $k$ tale che $(k, 3)$ e $(2, -4)$ siano perpendicolari.

(b) Trova tutti i valori di $k$ tali che $(k, 2)$ e $(k, -8)$ siano perpendicolari.
:::

::: exercise exr:dot-projection-basic {level=1}
Sia $\mathbf{u} = (5, 1)$. Trova $\operatorname{proj}_{\mathbf{v}} \mathbf{u}$ per $\mathbf{v} = (1, 0)$, per $\mathbf{v} = (0, 1)$ e per $\mathbf{v} = (1, 1)$. Disegna le tre proiezioni.
:::

::: exercise exr:dot-expand-rules {level=2}
Siano $\lVert \mathbf{u} \rVert = 3$, $\lVert \mathbf{v} \rVert = 2$ e $\mathbf{u} \cdot \mathbf{v} = -1$. Calcola

(a) $(\mathbf{u} + \mathbf{v}) \cdot (\mathbf{u} - \mathbf{v})$; (b) $\lVert \mathbf{u} + \mathbf{v} \rVert$; (c) $(2\mathbf{u} - \mathbf{v}) \cdot (\mathbf{u} + 3\mathbf{v})$.

Indica la regola della @prop:dot-rules usata in ogni passo della (c).
:::

::: exercise exr:dot-triangle-angles {level=2}
Trova i tre angoli del triangolo di vertici $A = (0, 0)$, $B = (4, 0)$ e $C = (1, 3)$, arrotondati al decimo di grado. Verifica che la loro somma sia $180^\circ$.
:::

::: exercise exr:dot-rhombus {level=2}
Un rombo ha quattro lati di uguale lunghezza. Siano $\mathbf{u}$ e $\mathbf{v}$ i lati uscenti da un vertice, con $\lVert \mathbf{u} \rVert = \lVert \mathbf{v} \rVert$. Dimostra che le sue diagonali sono perpendicolari.
:::

::: exercise exr:dot-sled-work {level=2}
Una slitta viene trainata di 40 m su neve piana da una corda inclinata di $25^\circ$ rispetto al suolo, con una forza di 60 N. Trova il lavoro, prima con $\lVert \mathbf{F} \rVert \, \lVert \mathbf{d} \rVert \cos\theta$ e poi con le componenti. Le due risposte devono coincidere.
:::

::: exercise exr:dot-unit-perpendicular {level=2}
Trova i due versori perpendicolari a $(3, 4)$.
:::

::: exercise exr:dot-split {level=2}
Scrivi $\mathbf{u} = (1, 7)$ come $\mathbf{p} + \mathbf{q}$, dove $\mathbf{p}$ è parallelo a $\mathbf{v} = (1, 2)$ e $\mathbf{q}$ è perpendicolare a $\mathbf{v}$. Verifica entrambe le condizioni.
:::

::: exercise exr:dot-same-product {level=2}
Sia $\mathbf{u} = (1, 1)$.

(a) Trova due vettori diversi $\mathbf{v}$ e $\mathbf{w}$ tali che $\mathbf{u} \cdot \mathbf{v} = \mathbf{u} \cdot \mathbf{w} = 4$.

(b) Descrivi tutti i vettori $\mathbf{x} = (x, y)$ con $\mathbf{u} \cdot \mathbf{x} = 4$: dove terminano le loro frecce con origine in $O$?
:::

::: exercise exr:dot-median-length {level=3}
Nel triangolo $ABC$, sia $M$ il punto medio di $BC$, e siano $a = BC$, $b = CA$ e $c = AB$. Usa l'@ex:dot-diagonals per dimostrare che
$$ AM^2 = \frac{2b^2 + 2c^2 - a^2}{4}. $$
Trova la lunghezza della mediana $AM$ quando $a = 6$, $b = 5$ e $c = 7$.
:::

::: exercise exr:dot-sum-of-squares {level=3}
Applica i'@rem:dot-bound a $\mathbf{u} = (a, b)$ e $\mathbf{v} = (1, 1)$, e dimostra che $(a + b)^2 \le 2(a^2 + b^2)$ per tutti i numeri $a$ e $b$. Quando vale l'uguaglianza?
:::

::: exercise exr:dot-bisector {level=3}
Siano $\mathbf{u}$ e $\mathbf{v}$ vettori non nulli e non paralleli, e sia $\mathbf{w} = \lVert \mathbf{v} \rVert\,\mathbf{u} + \lVert \mathbf{u} \rVert\,\mathbf{v}$. Dimostra che l'angolo tra $\mathbf{w}$ e $\mathbf{u}$ è uguale all'angolo tra $\mathbf{w}$ e $\mathbf{v}$. Quindi $\mathbf{w}$ è diretto lungo la bisettrice dell'angolo tra $\mathbf{u}$ e $\mathbf{v}$.
:::

::: exercise exr:dot-square-midpoints {level=3}
Sia $ABCD$ un quadrato, sia $M$ il punto medio di $BC$ e sia $N$ il punto medio di $CD$. Dimostra che i segmenti $AM$ e $BN$ sono perpendicolari.
:::

::: exercise exr:dot-triangle-inequality {level=3}
Usa l'@eq:dot-square-sum e i'@rem:dot-bound per dimostrare che $\lVert \mathbf{u} + \mathbf{v} \rVert \le \lVert \mathbf{u} \rVert + \lVert \mathbf{v} \rVert$ per tutti i vettori $\mathbf{u}$ e $\mathbf{v}$. Confronta con il @pit:sum-of-lengths del Capitolo 1.
:::

::: exercise exr:dot-altitudes {level=4 source=coxeter1967}
Le altezze di un triangolo sono le tre rette che passano per un vertice e sono perpendicolari al lato opposto. Dimostra con il prodotto scalare che le tre altezze di ogni triangolo passano per un punto.
:::

## Parliamone

1. Alcuni libri definiscono il prodotto scalare come $\lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert \cos\theta$ e poi dimostrano la formula con le componenti. Questo capitolo ha seguito il percorso inverso. Discutete che cosa deve dimostrare ciascuno dei due percorsi, e quale definizione funziona per vettori con dieci componenti.
2. Spiega a un amico perché il prodotto scalare di un vettore con sé stesso non può mai essere negativo, mentre il prodotto di due vettori diversi può esserlo.
3. Un amico dice: «Se $\mathbf{u} \cdot \mathbf{v} = 0$, allora $\mathbf{u} = \mathbf{0}$ oppure $\mathbf{v} = \mathbf{0}$, come per i numeri.» Trovate un controesempio e formulate l'enunciato corretto.
4. Progetto: lega uno spago a un automobildino e tiralo con un dinamometro a diversi angoli rispetto al pavimento, percorrendo sempre la stessa distanza. Annota la lettura del dinamometro e l'angolo, e confronta i prodotti $\lVert \mathbf{F} \rVert \cos\theta$ per i vari angoli.
