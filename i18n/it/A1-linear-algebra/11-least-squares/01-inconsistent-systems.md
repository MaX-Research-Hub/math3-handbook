---
title: Quando Ax = b non ha soluzione
source: content/A1-linear-algebra/11-least-squares/01-inconsistent-systems.md
source_hash: "d74b82fc"
translator: agent
reviewed_by: ""
---

Uno studente misura tre volte la lunghezza di un tavolo e legge 5.1, 4.9 e 5.3 decimetri. La lunghezza incognita $x$ deve soddisfare tre equazioni, $x = 5.1$, $x = 4.9$ e $x = 5.3$, e nessun numero le soddisfa tutte. Eppure lo studente ha una buona risposta: la media $5.1$. Questa sezione dice in che senso la media è la risposta migliore, ed estende la stessa idea a qualsiasi sistema $A\mathbf{x} = \mathbf{b}$.

## Troppe equazioni

I quattro punti $(0, 1)$, $(1, 2)$, $(2, 2)$ e $(3, 4)$ del piano stanno quasi su una retta. Una retta $y = c + dt$ che li contenesse tutti soddisferebbe quattro equazioni nelle due incognite $c$ e $d$:
$$ \begin{aligned} c &= 1 \\ c + d &= 2 \\ c + 2d &= 2 \\ c + 3d &= 4 \end{aligned} \qquad\text{oppure}\qquad \begin{bmatrix} 1 & 0 \\ 1 & 1 \\ 1 & 2 \\ 1 & 3 \end{bmatrix} \begin{bmatrix} c \\ d \end{bmatrix} = \begin{bmatrix} 1 \\ 2 \\ 2 \\ 4 \end{bmatrix} . $$ {#eq:lsq-four-points}
Le prime due equazioni danno $c = 1$ e $d = 1$, e allora la terza dice $1 + 2 = 2$, che è falso. Quindi il sistema non ha soluzione: il vettore $\mathbf{b} = (1, 2, 2, 4)$ non appartiene allo spazio delle colonne della matrice $4 \times 2$. È il caso più comune. Una matrice con più righe che colonne ha uno spazio delle colonne di dimensione al massimo $n$ in $\mathbb{R}^m$ con $m > n$. Un vettore $\mathbf{b}$ di dati misurati, con i suoi piccoli errori, quasi mai gli appartiene.

Quando non c'è soluzione possiamo comunque cercare un $\mathbf{x}$ che renda $A\mathbf{x}$ il più vicino possibile a $\mathbf{b}$. «Vicino» richiede un modo di misurare la distanza, e noi prendiamo la lunghezza del Capitolo 1.

::: definition def:residual (Residuo)
Sia $A$ una matrice $m \times n$, $\mathbf{b}$ un vettore di $\mathbb{R}^m$ e $\mathbf{x}$ un vettore di $\mathbb{R}^n$. Il **residuo** di $\mathbf{x}$ è il vettore $\mathbf{r} = \mathbf{b} - A\mathbf{x}$ di $\mathbb{R}^m$.
:::

::: definition def:least-squares-solution (Soluzione ai minimi quadrati)
Un vettore $\hat{\mathbf{x}}$ di $\mathbb{R}^n$ è una **soluzione ai minimi quadrati** di $A\mathbf{x} = \mathbf{b}$ quando il suo residuo è il più corto possibile:
$$ \lVert \mathbf{b} - A\hat{\mathbf{x}} \rVert \le \lVert \mathbf{b} - A\mathbf{x} \rVert \qquad\text{per ogni } \mathbf{x} \text{ in }  \mathbb{R}^n . $$
:::

Il nome deriva dal quadrato della lunghezza. L'elemento $i$ del residuo è l'errore $r_i = b_i - (A\mathbf{x})_i$ dell'equazione $i$, e $\lVert \mathbf{r} \rVert^2 = r_1^2 + \dots + r_m^2$. Quindi una soluzione ai minimi quadrati rende minima la somma dei quadrati degli errori. La lunghezza e il suo quadrato sono minimi per lo stesso $\mathbf{x}$.

::: example ex:lsq-mean (Tre misurazioni)
Per il tavolo, $A$ è la colonna $(1, 1, 1)$ e $\mathbf{b} = (5.1, 4.9, 5.3)$. La somma dei quadrati degli errori è
$$ (5.1 - x)^2 + (4.9 - x)^2 + (5.3 - x)^2 = 3(x - 5.1)^2 + 0.08 . $$
Per verificare, scrivi ogni termine come $((b_i - 5.1) - (x - 5.1))^2$ e sviluppa. I termini misti danno $-2(x - 5.1)$ moltiplicato per $(0 + (-0.2) + 0.2) = 0$, e restano i quadrati $0^2 + 0.2^2 + 0.2^2 = 0.08$. La somma è minima quando $x = 5.1$, la media. La somma minima è $0.08$ e il residuo è $(0, -0.2, 0.2)$.
:::

Lo stesso calcolo funziona per qualsiasi $m$ numeri $b_1, \dots, b_m$: la soluzione ai minimi quadrati di $x = b_1, \dots, x = b_m$ è la loro media. L'@exr:lsq-mean-minimizes chiede di dimostrarlo.

::: example ex:lsq-not-unique (Una soluzione non unica)
Sia $A$ con le due colonne uguali $(1, 1)$ e $(1, 1)$, e sia $\mathbf{b} = (1, 3)$. Allora $A\mathbf{x} = (x_1 + x_2)(1, 1)$, e l'errore quadratico $(1 - s)^2 + (3 - s)^2$ con $s = x_1 + x_2$ è minimo per $s = 2$. Ogni $\mathbf{x}$ con $x_1 + x_2 = 2$ è una soluzione ai minimi quadrati, per esempio $(2, 0)$, $(1, 1)$ e $(0, 2)$. Hanno tutte lo stesso residuo $(-1, 1)$.
:::

::: example ex:lsq-other-measures (Altri modi di misurare la distanza)
I minimi quadrati sono una scelta tra tante.

1. La somma dei valori assoluti $|r_1| + \dots + |r_m|$ dà il metodo dei minimi valori assoluti. Per i numeri $1$, $2$ e $9$ sceglie la mediana $2$, mentre i minimi quadrati scelgono la media $4$. Il valore grande $9$ trascina la media molto più della mediana.
2. L'errore massimo $\max |r_i|$ dà l'approssimazione minimax. Per $1$, $2$ e $9$ sceglie $5$, il centro dell'intervallo.
3. Nessuna di queste è la lunghezza di un prodotto interno, quindi la geometria del Capitolo 10 non si applica e il miglior $\mathbf{x}$ non si trova con equazioni lineari.
:::

I minimi quadrati vincono in quasi tutte le scienze per il terzo motivo. Il quadrato della lunghezza deriva dal prodotto scalare, quindi il miglior $\mathbf{x}$ è dato da una proiezione, e una proiezione è la soluzione di equazioni lineari.

## La figura

Al variare di $\mathbf{x}$ in $\mathbb{R}^n$, il vettore $A\mathbf{x}$ percorre lo spazio delle colonne $C(A)$. Quindi per una soluzione ai minimi quadrati $A\hat{\mathbf{x}}$ è il punto di $C(A)$ più vicino a $\mathbf{b}$. Il Capitolo 10 ha trovato quel punto.

::: proposition prop:lsq-projection (Minimi quadrati e proiezione)
Sia $\mathbf{p}$ la proiezione ortogonale di $\mathbf{b}$ su $C(A)$. Un vettore $\hat{\mathbf{x}}$ è una soluzione ai minimi quadrati di $A\mathbf{x} = \mathbf{b}$ esattamente quando $A\hat{\mathbf{x}} = \mathbf{p}$. Le soluzioni ai minimi quadrati esistono, e tutte hanno lo stesso residuo $\mathbf{b} - \mathbf{p}$, che appartiene a $C(A)^{\perp}$.
:::

::: proof
Lo spazio delle colonne è un sottospazio di dimensione finita di $\mathbb{R}^m$, quindi ha una base ortonormale per il @cor:orth-basis-exists, e la proiezione $\mathbf{p}$ esiste per la @prop:orth-projection-formula. Poiché $\mathbf{p}$ appartiene a $C(A)$, esiste un $\hat{\mathbf{x}}$ con $A\hat{\mathbf{x}} = \mathbf{p}$. Per il @thm:best-approximation, $\lVert \mathbf{b} - \mathbf{w} \rVert > \lVert \mathbf{b} - \mathbf{p} \rVert$ per ogni $\mathbf{w} \neq \mathbf{p}$ in $C(A)$. Con $\mathbf{w} = A\mathbf{x}$ questo dice due cose. Se $A\hat{\mathbf{x}} = \mathbf{p}$, allora $\hat{\mathbf{x}}$ è una soluzione ai minimi quadrati. Se $A\hat{\mathbf{x}} \neq \mathbf{p}$, allora il residuo di $\hat{\mathbf{x}}$ è più lungo di quello di un vettore $\mathbf{x}$ con $A\mathbf{x} = \mathbf{p}$, quindi $\hat{\mathbf{x}}$ non è una soluzione ai minimi quadrati. Il residuo $\mathbf{b} - \mathbf{p}$ appartiene a $C(A)^{\perp}$ per la @def:orthogonal-projection.
:::

::: lean prop:lsq-projection
:::

Se $\mathbf{b}$ appartiene a $C(A)$, allora $\mathbf{p} = \mathbf{b}$, e le soluzioni ai minimi quadrati sono le soluzioni ordinarie, con residuo $\mathbf{0}$. Quindi i minimi quadrati non cambiano la risposta quando esiste una soluzione. Danno una risposta quando non ce n'è nessuna.

::: example ex:lsq-opening (L'esempio iniziale)
Per le colonne $\mathbf{a}_1 = (1, 1, 0)$ e $\mathbf{a}_2 = (0, 1, 1)$ e $\mathbf{b} = (1, 0, 0)$ della @fig:least-squares-opening, il piano $C(A)$ ha vettore normale $\mathbf{n} = (1, -1, 1)$, poiché $\mathbf{n} \cdot \mathbf{a}_1 = \mathbf{n} \cdot \mathbf{a}_2 = 0$. Quindi $C(A)^{\perp}$ è la retta per $\mathbf{n}$, e il residuo è la proiezione di $\mathbf{b}$ su quella retta:
$$ \mathbf{b} - \mathbf{p} = \frac{\mathbf{b} \cdot \mathbf{n}}{\mathbf{n} \cdot \mathbf{n}}\,\mathbf{n} = \tfrac13(1, -1, 1), \qquad \mathbf{p} = (1, 0, 0) - \tfrac13(1, -1, 1) = (\tfrac23, \tfrac13, -\tfrac13) . $$
Allora $\hat x_1\mathbf{a}_1 + \hat x_2\mathbf{a}_2 = (\hat x_1, \hat x_1 + \hat x_2, \hat x_2) = \mathbf{p}$ dà $\hat x_1 = \tfrac23$ e $\hat x_2 = -\tfrac13$. L'errore quadratico minimo è $\lVert \mathbf{b} - \mathbf{p} \rVert^2 = \tfrac13$.
:::

Questa strada, con il vettore normale, funziona solo quando $C(A)^{\perp}$ è una retta che conosciamo. La @sec:normal-equations ne dà una che funziona sempre.

::: pitfall pit:lsq-scaling
Moltiplicare un'equazione per un numero non cambia le soluzioni di un sistema che ne ha, ma cambia la soluzione ai minimi quadrati. Il sistema $x = 1$, $x = 3$ ha come soluzione ai minimi quadrati $2$. Scriviamo la seconda equazione come $2x = 6$: la somma $(1 - x)^2 + (6 - 2x)^2$ è minima per $x = 2.6$, dove la sua derivata $-2(1 - x) - 4(6 - 2x) = 10x - 26$ è nulla. Ora la seconda equazione pesa quattro volte tanto. La scala di ogni equazione va scelta con intenzione, come fa l'@exr:lsq-weighted.
:::

::: pitfall pit:lsq-vertical
Per una retta $y = c + dt$ gli errori $r_i = y_i - (c + dt_i)$ sono scarti verticali tra i punti e la retta, non distanze dei punti dalla retta. Se scrivi $t$ in funzione di $y$ usi scarti orizzontali e trovi un'altra retta, a meno che tutti i punti non stiano su una stessa retta.
:::

::: check chk:inconsistent-systems
1. Trova la soluzione ai minimi quadrati di $x = 1$, $x = 2$, $x = 6$, e la somma minima dei quadrati degli errori.
2. Dimostra che il sistema $c + dt_i = y_i$ per i punti $(0, 0)$, $(1, 1)$ e $(2, 1)$ non ha soluzione.
3. Se $\mathbf{b}$ è ortogonale a ogni colonna di $A$, quali sono le soluzioni ai minimi quadrati di $A\mathbf{x} = \mathbf{b}$?
:::
