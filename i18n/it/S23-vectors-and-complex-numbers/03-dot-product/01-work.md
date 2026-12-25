---
title: Lavoro e prodotto scalare
source: content/S23-vectors-and-complex-numbers/03-dot-product/01-work.md
source_hash: "b3efef6a"
translator: agent
reviewed_by: ""
---

In fisica, una forza costante $\mathbf{F}$ che sposta un oggetto lungo il vettore $\mathbf{d}$ compie lavoro. Quando la forza è diretta come il movimento, il lavoro è il modulo della forza moltiplicato per la distanza, $\lVert \mathbf{F} \rVert \, \lVert \mathbf{d} \rVert$. Una trazione di 50 N per 20 m compie un lavoro di 1000 J (joule). Quando la forza forma un angolo con il movimento, conta solo la sua componente lungo il movimento (@fig:dot-work).

::: figure fig:dot-work {fig=s23-dot-work width=0.95}
Il lavoro di una forza in tre passi. (a) La forza $\mathbf{F}$ è diretta come il movimento $\mathbf{d}$. (b) La forza forma un angolo con il movimento. (c) Si scompone $\mathbf{F}$ in una parte lungo $\mathbf{d}$ e una parte perpendicolare; solo la prima compie lavoro.
:::

Prendiamo l'asse $x$ lungo il movimento, così che $\mathbf{d} = (d_1, 0)$ con $d_1 > 0$, e sia $\mathbf{F} = (F_1, F_2)$. La componente della forza lungo il movimento è $F_1\mathbf{e}_1$, mentre la componente $F_2\mathbf{e}_2$ è perpendicolare al movimento. Quindi il lavoro è $F_1 d_1$. Poiché $d_2 = 0$, possiamo scriverlo anche come $F_1 d_1 + F_2 d_2$. Questa somma di prodotti di componenti è il nuovo prodotto.

::: definition def:dot-coordinates (Prodotto scalare in componenti)
Siano $\mathbf{u} = (u_1, u_2)$ e $\mathbf{v} = (v_1, v_2)$. Il prodotto scalare di $\mathbf{u}$ e $\mathbf{v}$ è il numero
$$ \mathbf{u} \cdot \mathbf{v} = u_1 v_1 + u_2 v_2. $$ {#eq:dot-coordinates}
:::

::: lean def:dot-coordinates
:::

Il [[dot-product>|prodotto scalare]] moltiplica le prime componenti, moltiplica le seconde componenti e somma i due risultati. Il suo risultato è un numero, non un vettore. Da qui viene il nome [prodotto scalare]{.idx}: «scalare» vuol dire numero. Leggiamo $\mathbf{u} \cdot \mathbf{v}$ come «u scalare v». Nella Sezione 3 dimostreremo che il prodotto scalare dà il lavoro per un movimento in qualsiasi direzione, non solo lungo l'asse $x$.

::: example ex:dot-compute
$$ \begin{bmatrix} 3 \\ -1 \end{bmatrix} \cdot \begin{bmatrix} 2 \\ 5 \end{bmatrix} = 3 \cdot 2 + (-1) \cdot 5 = 1, \qquad \begin{bmatrix} 1 \\ 2 \end{bmatrix} \cdot \begin{bmatrix} -2 \\ 1 \end{bmatrix} = -2 + 2 = 0. $$
Inoltre $\mathbf{e}_1 \cdot \mathbf{e}_1 = 1$, $\mathbf{e}_2 \cdot \mathbf{e}_2 = 1$ e $\mathbf{e}_1 \cdot \mathbf{e}_2 = 0$.
:::

::: example ex:dot-sled
Il bambino della pagina iniziale tira con 50 N lungo una corda a $30^\circ$ rispetto al suolo, e la slitta si sposta di 20 m. Con l'asse $x$ lungo il suolo,
$$ \mathbf{F} = 50\begin{bmatrix} \cos 30^\circ \\ \sin 30^\circ \end{bmatrix} \approx \begin{bmatrix} 43.3 \\ 25 \end{bmatrix}, \qquad \mathbf{d} = \begin{bmatrix} 20 \\ 0 \end{bmatrix}. $$
Il lavoro è $\mathbf{F} \cdot \mathbf{d} \approx 43.3 \cdot 20 + 25 \cdot 0 = 866$ J. La componente verticale di 25 N non compie lavoro. Una trazione lungo il suolo con gli stessi 50 N compirebbe 1000 J.
:::

## Il prodotto scalare di un vettore con sé stesso

Il primo legame tra prodotto scalare e modulo è diretto.

::: proposition prop:dot-self (Un vettore per sé stesso)
Per ogni vettore $\mathbf{v}$,
$$ \mathbf{v} \cdot \mathbf{v} = \lVert \mathbf{v} \rVert^2. $$ {#eq:dot-self}
:::

::: proof
Per $\mathbf{v} = (v_1, v_2)$, $\mathbf{v} \cdot \mathbf{v} = v_1^2 + v_2^2$, e questo è $\lVert \mathbf{v} \rVert^2$ per l'@eq:coord-length.
:::

::: lean prop:dot-self
:::

Quindi $\lVert \mathbf{v} \rVert = \sqrt{\mathbf{v} \cdot \mathbf{v}}$. In A1, *Algebra lineare*, questa è la definizione di modulo, per vettori con un numero qualsiasi di componenti.

::: pitfall pit:dot-is-a-number (Il prodotto scalare è un numero)
$(1, 2) \cdot (3, 4)$ è $3 + 8 = 11$, un numero. Non è il vettore $(3, 8)$. Poiché il risultato è un numero, alcune espressioni non hanno senso. In $\mathbf{u} \cdot \mathbf{v} \cdot \mathbf{w}$ il primo prodotto scalare dà un numero, e tra un numero e il vettore $\mathbf{w}$ non c'è prodotto scalare. L'espressione $(\mathbf{u} \cdot \mathbf{v})\,\mathbf{w}$ ha senso: è il vettore $\mathbf{w}$ moltiplicato per il numero $\mathbf{u} \cdot \mathbf{v}$. Prima di calcolare, chiediti per ogni parte: è un numero o un vettore?
:::

La stessa domanda smaschera un secondo errore. Il modulo di un vettore si scrive con i tratti doppi, $\lVert \mathbf{v} \rVert$. Un prodotto scalare è un numero, quindi il suo valore assoluto si scrive con i tratti semplici: $|\mathbf{u} \cdot \mathbf{v}|$.

::: check chk:dot-work
1. Calcola $(4, -3) \cdot (2, 6)$ e $(-1, -5) \cdot (-2, 3)$.
2. L'espressione $(\mathbf{u} \cdot \mathbf{v})(\mathbf{v} \cdot \mathbf{w})$ è un numero, un vettore o non ha senso? E $\mathbf{u} + \mathbf{v} \cdot \mathbf{w}$?
3. Una forza $(6, 8)$ N sposta un oggetto di $(3, 0)$ m. Trova il lavoro.
:::
