---
title: Esercizi
source: content/S23-vectors-and-complex-numbers/02-coordinates/exercises.md
source_hash: "25daa3c5"
translator: agent
reviewed_by: ""
---

::: exercise exr:coord-triangle-arrows {level=1}
Siano $A = (2, 1)$, $B = (5, 5)$ e $C = (-1, 3)$.

(a) Trova $\overrightarrow{AB}$, $\overrightarrow{BC}$ e $\overrightarrow{CA}$.

(b) Verifica che $\overrightarrow{AB} + \overrightarrow{BC} + \overrightarrow{CA} = \mathbf{0}$ e indica quale regola del Capitolo 1 lo prevede.
:::

::: exercise exr:coord-compute {level=1}
Siano $\mathbf{u} = (1, -2)$, $\mathbf{v} = (3, 0)$ e $\mathbf{w} = (-2, 5)$. Calcola

(a) $\mathbf{u} + \mathbf{v} - \mathbf{w}$;

(b) $3\mathbf{u} - 2\mathbf{v}$;

(c) $\tfrac{1}{2}(\mathbf{v} + \mathbf{w})$;

(d) $2(\mathbf{u} - \mathbf{w}) + 2\mathbf{w}$.
:::

::: exercise exr:coord-point-or-vector {level=1}
La freccia del vettore $\mathbf{v} = (2, -3)$ ha origine nel punto $P = (4, 1)$.

(a) In quale punto arriva la freccia?

(b) Sam dice che la freccia arriva nel punto $(2, -3)$. Spiega l'errore in una frase.

(c) Quale punto ha come vettore posizione $\mathbf{v}$? Disegna su carta quadrettata entrambe le frecce di $\mathbf{v}$.
:::

::: exercise exr:coord-lengths {level=1}
(a) Trova i moduli di $(6, 8)$, $(-2, -2)$, $(5, -12)$ e $(0, -7)$.

(b) Trova la distanza tra $(-1, 4)$ e $(3, 1)$ e tra $(2, -3)$ e $(2, 5)$.
:::

::: exercise exr:coord-unit-vectors {level=1}
(a) Trova i versori nella direzione di $(-8, 6)$ e $(2, 2)$.

(b) Trova il vettore di modulo 15 nella direzione di $(3, -4)$.
:::

::: exercise exr:coord-solve-combination {level=2}
Scrivi $\mathbf{w} = (4, 9)$ come combinazione $a\mathbf{u} + b\mathbf{v}$ di $\mathbf{u} = (2, 1)$ e $\mathbf{v} = (-1, 3)$. Controlla la risposta e disegna su carta quadrettata il percorso di frecce come nella @fig:coord-decompose.
:::

::: exercise exr:coord-no-combination {level=2}
Siano $\mathbf{u} = (1, 2)$ e $\mathbf{v} = (-2, -4)$.

(a) Dimostra che $\mathbf{u}$ e $\mathbf{v}$ sono paralleli.

(b) Dimostra che non esistono numeri $a$ e $b$ tali che $a\mathbf{u} + b\mathbf{v} = (1, 0)$.

(c) Quali vettori sono combinazioni di $\mathbf{u}$ e $\mathbf{v}$? Descrivili con un disegno.
:::

::: exercise exr:coord-three-parallelograms {level=2}
I punti $A = (1, 0)$, $B = (4, 1)$ e $C = (2, 3)$ sono tre vertici di un parallelogramma. Trova tutti i possibili quarti vertici. Disegna i tre parallelogrammi.
:::

::: exercise exr:coord-collinear-k {level=2}
Trova il numero $k$ per cui i punti $(1, 2)$, $(3, k)$ e $(7, 11)$ sono allineati.
:::

::: exercise exr:coord-ratio {level=2}
Siano $A = (-1, 4)$ e $B = (9, -1)$.

(a) Trova il punto $P$ del segmento $AB$ tale che $AP : PB = 2 : 3$.

(b) Trova il punto $Q$ tale che $AQ : QB = 3 : 2$.

(c) Verifica che $P$ e $Q$ hanno lo stesso punto medio di $A$ e $B$, e spiega perché.
:::

::: exercise exr:coord-isosceles {level=2}
Siano $A = (0, 0)$, $B = (4, 2)$ e $C = (1, 3)$. Dimostra che il triangolo $ABC$ è isoscele e ha un angolo retto. Dov'è l'angolo retto?
:::

::: exercise exr:coord-balance {level=2}
Tre forze agiscono su un anello. Le prime due sono $\mathbf{F}_1 = (3, 4)$ e $\mathbf{F}_2 = (-5, 2)$, in newton. L'anello non si muove, quindi la somma delle tre forze è $\mathbf{0}$. Trova la terza forza $\mathbf{F}_3$ e il suo modulo.
:::

::: exercise exr:coord-midpoint-triangle {level=3}
Sia $ABC$ un triangolo e siano $D$, $E$ e $F$ i punti medi di $BC$, $CA$ e $AB$. Dimostra che i triangoli $ABC$ e $DEF$ hanno lo stesso baricentro.
:::

::: exercise exr:coord-equidistant {level=3}
Siano $A = (2, 1)$ e $B = (6, 5)$.

(a) Trova il punto dell'asse $y$ equidistante da $A$ e $B$.

(b) Dimostra che i punti $P = (x, y)$ con $PA = PB$ sono esattamente i punti con $x + y = 7$.

(c) Verifica che il punto medio di $AB$ soddisfa l'equazione della (b) e spiega perché deve essere così.
:::

::: exercise exr:coord-area {level=3}
Siano $\mathbf{a} = (a_1, a_2)$ e $\mathbf{b} = (b_1, b_2)$, con $0 < b_1 < a_1$ e $0 < a_2 < b_2$, come nella @fig:coord-area. Dimostra che il triangolo $OAB$ ha area $\tfrac{1}{2}(a_1 b_2 - a_2 b_1)$.
:::

::: figure fig:coord-area {fig=s23-coord-area width=0.55}
Il triangolo $OAB$ dentro il rettangolo con vertici $O$ e $(a_1, b_2)$. Tre triangoli rettangoli riempiono il resto del rettangolo.
:::

::: exercise exr:coord-parallelogram-cut {level=3}
Sia $ABCD$ un parallelogramma e sia $M$ il punto medio di $CD$. Il segmento $AM$ incontra la diagonale $BD$ in $P$. Dimostra che $BP : PD = 2 : 1$.
:::

::: exercise exr:coord-plane-wind {level=3}
Un aereo vola a 500 km/h nell'aria, con la prua sulla rotta $060^\circ$ (cioè $60^\circ$ in senso orario dal nord). Il vento soffia verso est a 80 km/h. Prendi $\mathbf{e}_1$ verso est e $\mathbf{e}_2$ verso nord.

(a) Scrivi in componenti la velocità dell'aereo nell'aria e la velocità del vento.

(b) Trova la velocità dell'aereo rispetto al suolo e la sua rotta, approssimata al grado.
:::

::: exercise exr:coord-stewart {level=4 source=coxeter1967}
In un triangolo $ABC$ sia $D$ un punto del lato $BC$ con $BD = m$ e $DC = n$. Sia $a = BC = m + n$, $b = CA$, $c = AB$ e $d = AD$. Dimostra che
$$ b^2 m + c^2 n = a(d^2 + mn). $$
Questo è il teorema di Stewart. Usalo per trovare la lunghezza della mediana relativa al lato di lunghezza 6 nel triangolo di lati 5, 6 e 7.
:::

## Parliamone

1. Un amico dice: «Un punto e un vettore sono la stessa cosa, dato che entrambi sono coppie di numeri.» Trovate un esempio in cui la differenza conta, e mettetevi d'accordo su un modo breve di esprimerla.
2. Il robot della pagina iniziale somma le componenti numero per numero. Funzionerebbe ancora se le linee della griglia non fossero ad angolo retto? Discuti quali parti di questo capitolo richiedono l'angolo retto e quali no.
3. Confronta la dimostrazione che le diagonali di un parallelogramma si tagliano a metà nell'@ex:coord-diagonals con una dimostrazione che usa i triangoli congruenti. Quale delle due è più facile da controllare, e quale è più facile da trovare?
4. Progetto: scegli un percorso nella tua città con tre o quattro tratti rettilinei. Misura ogni tratto su una mappa come un vettore in componenti, sommali e confronta con la distanza in linea retta tra il punto di partenza e quello di arrivo.
