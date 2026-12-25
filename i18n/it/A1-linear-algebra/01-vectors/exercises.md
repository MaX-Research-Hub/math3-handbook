---
title: Esercizi
source: content/A1-linear-algebra/01-vectors/exercises.md
source_hash: "48b2800f"
translator: agent
reviewed_by: ""
---

::: exercise exr:vector-arithmetic {level=1}
Siano $\mathbf{u} = (1, 2, -1)$ e $\mathbf{v} = (3, 0, 2)$. Calcola $\mathbf{u} + \mathbf{v}$, $2\mathbf{u} - 3\mathbf{v}$, $\mathbf{u} \cdot \mathbf{v}$, $\lVert \mathbf{u} \rVert$ e $\lVert \mathbf{v} \rVert$.
:::

::: exercise exr:angles-given {level=1}
Trova l'angolo tra i due vettori di ciascuna coppia.

1. $(1, 1, 0)$ e $(0, 1, 1)$.
2. $(1, 2)$ e $(-2, 1)$.
3. $(2, -1)$ e $(-4, 2)$.
:::

::: exercise exr:unit-vectors {level=1}
1. Trova il versore nella direzione di $(3, 4, 12)$.
2. Trova il vettore di lunghezza 2 che ha verso opposto a $(1, -2, 2)$.
:::

::: exercise exr:combination-2d {level=1}
Scrivi $(5, 3)$ e $(0, 7)$ come combinazioni lineari di $(1, 2)$ e $(3, -1)$. Disegna le due combinazioni come percorsi di frecce.
:::

::: exercise exr:line-plane-equations {level=1}
1. Scrivi un'equazione parametrica della retta passante per $(2, -1, 3)$ e $(4, 0, 1)$.
2. Scrivi l'equazione normale del piano passante per $(1, 0, 2)$ con vettore normale $(3, -1, 4)$.
:::

::: exercise exr:cross-compute {level=1}
Calcola $(1, 2, 3) \times (4, 5, 6)$. Verifica che il risultato sia ortogonale a entrambi i fattori e trova l'area del parallelogramma generato da $(1, 2, 3)$ e $(4, 5, 6)$.
:::

::: exercise exr:plane-through-points {level=2}
Trova l'equazione normale del piano passante per $(1, 0, 0)$, $(0, 1, 0)$ e $(1, 1, 1)$. Il punto $(2, 3, 4)$ appartiene a questo piano?
:::

::: exercise exr:distances {level=2}
1. Trova la distanza dal punto $(2, 1, 3)$ al piano $x + y - z = 1$.
2. I piani $x + 2y + 2z = 3$ e $x + 2y + 2z = 12$ hanno lo stesso vettore normale. Trova la distanza tra loro.
:::

::: exercise exr:span-a-plane {level=2}
Per quale valore di $h$ i vettori $(1, 2, 0)$, $(0, 1, 1)$ e $(2, h, 1)$ stanno su un piano passante per l'origine? Per quel valore di $h$, scrivi $(2, h, 1)$ come combinazione lineare degli altri due vettori.
:::

::: exercise exr:point-line-distance {level=2}
Trova il punto sulla retta $\{\, t(1, 2) : t \in \mathbb{R} \,\}$ più vicino a $(4, 1)$ e la distanza da $(4, 1)$ alla retta. Disegna la figura.
:::

::: exercise exr:triangle-equality-case {level=2}
Siano $\mathbf{u}$ e $\mathbf{v}$ vettori in $\mathbb{R}^n$. Dimostra che $\lVert \mathbf{u} + \mathbf{v} \rVert = \lVert \mathbf{u} \rVert + \lVert \mathbf{v} \rVert$ esattamente quando uno dei vettori è un multiplo $c$ dell'altro con $c \geq 0$.
:::

::: exercise exr:rhombus-diagonals {level=2}
Siano $\mathbf{u}$ e $\mathbf{v}$ i lati di un parallelogramma, in modo che le sue diagonali siano $\mathbf{u} + \mathbf{v}$ e $\mathbf{u} - \mathbf{v}$. Dimostra che le diagonali sono ortogonali esattamente quando $\lVert \mathbf{u} \rVert = \lVert \mathbf{v} \rVert$, cioè quando il parallelogramma è un rombo.
:::

::: exercise exr:cs-discriminant {level=3 lean=true}
Dai una seconda dimostrazione del @thm:cauchy-schwarz. Per vettori $\mathbf{u}$ e $\mathbf{v}$ in $\mathbb{R}^n$ con $\mathbf{v} \neq \mathbf{0}$, considera la funzione $f(t) = \lVert \mathbf{u} + t\mathbf{v} \rVert^2$ di un numero reale $t$. Scrivi $f(t)$ come un polinomio di secondo grado in $t$ e usa il fatto che $f(t) \geq 0$ per ogni $t$.
:::

::: exercise exr:parallelogram-norms {level=3}
1. Dimostra che $\mathbf{u} \cdot \mathbf{v} = \tfrac14 \left( \lVert \mathbf{u} + \mathbf{v} \rVert^2 - \lVert \mathbf{u} - \mathbf{v} \rVert^2 \right)$ per ogni $\mathbf{u}$ e $\mathbf{v}$ in $\mathbb{R}^n$. Quindi le lunghezze determinano il prodotto scalare.
2. Le funzioni $N_1(x, y) = |x| + |y|$ e $N_\infty(x, y) = \max(|x|, |y|)$ misurano anch'esse quanto è grande un vettore di $\mathbb{R}^2$. Dimostra che nessuna delle due soddisfa la legge del parallelogramma della @prop:parallelogram-law.
3. Sia $N$ una funzione da $\mathbb{R}^2$ ai numeri $\geq 0$ che soddisfa $N(\mathbf{u} + \mathbf{v})^2 + N(\mathbf{u} - \mathbf{v})^2 = 2N(\mathbf{u})^2 + 2N(\mathbf{v})^2$ per ogni $\mathbf{u}$ e $\mathbf{v}$. Definisci $\langle \mathbf{u}, \mathbf{v} \rangle = \tfrac14 \left( N(\mathbf{u} + \mathbf{v})^2 - N(\mathbf{u} - \mathbf{v})^2 \right)$. Dimostra che $N(\mathbf{0}) = 0$, che $\langle \mathbf{u}, \mathbf{v} \rangle = \langle \mathbf{v}, \mathbf{u} \rangle$, che $\langle \mathbf{u}, \mathbf{u} \rangle = N(\mathbf{u})^2$ e che $\langle \mathbf{u} + \mathbf{w}, \mathbf{v} \rangle + \langle \mathbf{u} - \mathbf{w}, \mathbf{v} \rangle = 2\langle \mathbf{u}, \mathbf{v} \rangle$.
:::

::: exercise exr:lagrange-cs {level=3}
Usa l'identità di Lagrange, parte 2 della @prop:cross-orthogonal, per dare una seconda dimostrazione del @thm:cauchy-schwarz per vettori in $\mathbb{R}^3$, compreso il caso dell'uguaglianza.
:::

::: exercise exr:double-cross {level=3}
Siano $\mathbf{u}$, $\mathbf{v}$, $\mathbf{w}$ vettori in $\mathbb{R}^3$.

1. Dimostra che $\mathbf{u} \times (\mathbf{v} \times \mathbf{w}) = (\mathbf{u} \cdot \mathbf{w})\mathbf{v} - (\mathbf{u} \cdot \mathbf{v})\mathbf{w}$.
2. Deduci che $\mathbf{u} \times (\mathbf{v} \times \mathbf{w}) + \mathbf{v} \times (\mathbf{w} \times \mathbf{u}) + \mathbf{w} \times (\mathbf{u} \times \mathbf{v}) = \mathbf{0}$.
3. Usa la parte 1 per spiegare l'esempio di non associatività nella @sec:cross-product.
:::

::: exercise exr:cube-diagonals {level=4 source=hefferon2020}
Il cubo $[-1, 1]^n$ in $\mathbb{R}^n$ ha $2^n$ vertici, cioè i vettori le cui componenti sono tutte uguali a $1$ oppure a $-1$. Una diagonale principale unisce un vertice $\mathbf{c}$ al vertice opposto $-\mathbf{c}$.

1. Trova tutti gli angoli che si formano tra due diagonali principali, come funzione di $n$.
2. Dimostra che esistono due diagonali principali ortogonali esattamente quando $n$ è pari.
3. Trova il limite, al crescere di $n$, dell'angolo non nullo più piccolo tra due diagonali principali e dell'angolo tra una diagonale principale e uno spigolo.
:::

::: exercise exr:heron {level=4 source=heath1921}
Un triangolo ha lati di lunghezza $a$, $b$, $c$ e area $A$. Metti un vertice nell'origine e gli altri due vertici in $\mathbf{u}$ e $\mathbf{v}$ in $\mathbb{R}^3$, con $\lVert \mathbf{u} \rVert = a$, $\lVert \mathbf{v} \rVert = b$ e $\lVert \mathbf{u} - \mathbf{v} \rVert = c$. Usa la @prop:cross-orthogonal per dimostrare la formula di Erone
$$ 16A^2 = (a + b + c)(-a + b + c)(a - b + c)(a + b - c) . $$
:::

## Parliamone

- Spiega a un amico perché i vettori $(1, 2)$ e $(2, 4)$ non possono raggiungere ogni punto del piano, mentre $(1, 2)$ e $(2, 3)$ sì. Usa un disegno senza formule.
- Discuti con un compagno: in $\mathbb{R}^{100}$ non puoi disegnare un angolo. Perché l'angolo tra due vettori ha comunque senso anche lì, e quale teorema di questo capitolo serve per definirlo?
- Insegna il prodotto scalare a qualcuno con parole tue, come «una lunghezza moltiplicata per un'ombra». Poi chiedigli di calcolare il prodotto scalare tra due liste della spesa e una lista di prezzi, e discuti di che cosa significa quel numero.
- Un piccolo progetto: scrivi un programma che legge due liste di numeri della stessa lunghezza e stampa il loro prodotto scalare, le loro lunghezze e l'angolo tra loro. Usalo su due righe di una tabella che ti interessa, come i passi giornalieri o i voti di due settimane, e mostra il risultato agli altri.
