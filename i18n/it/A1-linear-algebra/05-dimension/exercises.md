---
title: Esercizi
source: content/A1-linear-algebra/05-dimension/exercises.md
source_hash: "f2847226"
translator: agent
reviewed_by: ""
---

::: exercise exr:independent-test {level=1}
Decidi se ogni lista è linearmente indipendente. Per una lista dipendente, dai una dipendenza.

1. $(1, 1, 0)$, $(1, 0, 1)$, $(0, 1, 1)$ in $\mathbb{R}^3$.
2. $(1, 2, 3, 4)$, $(2, 3, 4, 5)$, $(3, 4, 5, 6)$ in $\mathbb{R}^4$.
3. $1 + x$, $1 - x$, $x^2$ in $\mathcal{P}_2$.
4. $\begin{bmatrix} 1 & 1 \\ 0 & 0 \end{bmatrix}$, $\begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$, $\begin{bmatrix} 1 & 0 \\ -1 & 0 \end{bmatrix}$ in $\mathbb{R}^{2 \times 2}$.
:::

::: exercise exr:bases-of-subspaces {level=1}
Trova una base e la dimensione di ciascun sottospazio.

1. Il piano $x - y + 2z = 0$ in $\mathbb{R}^3$.
2. I vettori di $\mathbb{R}^4$ con $x_1 + x_2 = 0$ e $x_3 - x_4 = 0$.
3. I polinomi $p$ in $\mathcal{P}_3$ con $p(1) = 0$.
4. Il sottospazio generato da $(1, 2, 1)$, $(2, 4, 2)$, $(1, 0, 1)$ e $(0, 2, 0)$ in $\mathbb{R}^3$.
:::

::: exercise exr:dimension-count {level=1}
Vero o falso? Dai un motivo o un esempio.

1. Quattro vettori di $\mathbb{R}^3$ possono essere linearmente indipendenti.
2. Tre vettori possono generare $\mathbb{R}^4$.
3. Se quattro vettori generano uno spazio di dimensione 4, ne sono una base.
4. Un sottospazio di $\mathbb{R}^5$ di dimensione 5 è $\mathbb{R}^5$.
5. Due qualsiasi vettori non nulli di $\mathbb{R}^2$ sono una base di $\mathbb{R}^2$.
:::

::: exercise exr:coordinates-r2 {level=1}
1. Trova le coordinate di $(1, 0)$, $(0, 1)$ e $(5, 1)$ nella base $(1, 1)$, $(1, -1)$ di $\mathbb{R}^2$.
2. Trova le coordinate degli stessi tre vettori nella base $(2, 1)$, $(1, 2)$ della @fig:basis-grid.
3. Il vettore $\mathbf{x}$ ha coordinate $(3, -1)$ nella base $(2, 1)$, $(1, 2)$. Quanto vale $\mathbf{x}$?
:::

::: exercise exr:four-small {level=1}
Trova una base e la dimensione di ciascuno dei quattro sottospazi di $A = \begin{bmatrix} 1 & 2 & 3 \\ 2 & 4 & 6 \end{bmatrix}$. Verifica che ogni soluzione speciale è ortogonale alle righe di $R$, e che la base di $N(A^{\mathsf T})$ è ortogonale alle colonne di $A$.
:::

::: exercise exr:extend-small {level=1}
Usa l'@alg:extend-basis per estendere $(1, 2, 0, 0)$ e $(0, 1, 1, 0)$ a una base di $\mathbb{R}^4$.
:::

::: exercise exr:matrices-conditions {level=2}
Trova la dimensione di ciascuno spazio di matrici $n \times n$, con una base per $n = 3$.

1. Le matrici simmetriche, $A^{\mathsf T} = A$.
2. Le matrici antisimmetriche, $A^{\mathsf T} = -A$.
3. Le matrici triangolari superiori.
4. Le matrici con traccia 0.
5. Per $n = 2$ soltanto: le matrici $A$ con $AJ = JA$, dove $J = \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$.
:::

::: exercise exr:polynomials-conditions {level=2}
Trova la dimensione di ciascun sottospazio di $\mathcal{P}_4$, con una base.

1. I polinomi con $p(0) = 0$.
2. I polinomi con $p(1) = p(-1)$.
3. I polinomi pari, $p(-x) = p(x)$.
4. I polinomi con $p(0) = 0$ e $p'(0) = 0$.
5. I polinomi con $\int_{-1}^{1} p(x) \, dx = 0$.
:::

::: exercise exr:coordinates-lagrange {level=2}
1. Scrivi la base di Lagrange $L_{-1}$, $L_0$, $L_1$ di $\mathcal{P}_2$ per i punti $-1$, $0$, $1$.
2. Trova le coordinate di $1$, $x$ e $x^2$ in questa base.
3. Siano le colonne della matrice $M$ di dimensioni $3 \times 3$ le coordinate di $L_{-1}$, $L_0$, $L_1$ nella base monomiale. Siano le colonne di $V$ le coordinate di $1$, $x$, $x^2$ nella base di Lagrange. Dimostra che $MV = I$.
:::

::: exercise exr:four-subspaces-3x4 {level=2}
Sia $A = \begin{bmatrix} 1 & 2 & 0 & 1 \\ 0 & 1 & 1 & 0 \\ 1 & 3 & 1 & 1 \end{bmatrix}$.

1. Riduci $[\,A \mid I\,]$ e trova il rango.
2. Trova una base di ciascuno dei quattro sottospazi, e verifica le quattro dimensioni rispetto alla tabella della @sec:four-subspaces.
3. Trova la condizione su $\mathbf{b}$ perché $A\mathbf{x} = \mathbf{b}$ abbia una soluzione, e mettila in relazione con $N(A^{\mathsf T})$.
:::

::: exercise exr:sum-dimension-r4 {level=2}
In $\mathbb{R}^4$, sia $U$ il sottospazio generato da $(1, 1, 0, 0)$ e $(0, 1, 1, 0)$, e sia $W$ il sottospazio generato da $(1, 2, 1, 0)$ e $(0, 0, 0, 1)$. Trova $\dim (U + W)$ e una base di $U \cap W$, e verifica il @thm:dimension-of-sum.
:::

::: exercise exr:independent-functions {level=2}
Quali liste sono indipendenti in $\mathcal{F}(\mathbb{R})$?

1. $e^x$, $e^{2x}$, $e^{3x}$.
2. $1$, $x$, $\lvert x \rvert$.
3. $\sin x$, $\sin (x + 1)$, $\sin (x + 2)$.
4. $1$, $\cos 2x$, $\cos^2 x$.
:::

::: exercise exr:three-lines {level=2}
Per tre insiemi finiti, $|S \cup T \cup X| = |S| + |T| + |X| - |S \cap T| - |S \cap X| - |T \cap X| + |S \cap T \cap X|$. Dimostra che la formula analoga con $\dim$, somme e intersezioni di sottospazi è falsa: prendi tre rette diverse per $\mathbf{0}$ in $\mathbb{R}^2$.
:::

::: exercise exr:dimension-of-sum-proof {level=3 lean=true}
Dai una seconda dimostrazione del @thm:dimension-of-sum per sottospazi di $\mathbb{R}^m$. Siano le colonne della matrice $A$ di dimensioni $m \times p$ una base di $U$, e le colonne della matrice $B$ di dimensioni $m \times q$ una base di $W$.

1. Dimostra che $U + W = C([\,A \ B\,])$.
2. Dimostra che $(\mathbf{x}, \mathbf{z}) \mapsto A\mathbf{x}$ porta $N([\,A \ B\,])$ su $U \cap W$, e che vettori diversi dello spazio nullo vanno in vettori diversi.
3. Dimostra che una base di $N([\,A \ B\,])$ va in una base di $U \cap W$, e completa la dimostrazione con l'@eq:dim-column-null.
:::

::: exercise exr:rank-of-sum {level=3 lean=true}
Siano $A$ e $B$ matrici $m \times n$.

1. Dimostra che $C(A + B) \subseteq C(A) + C(B)$.
2. Dimostra che $\operatorname{rank}(A + B) \le \operatorname{rank} A + \operatorname{rank} B$.
3. Trova matrici $2 \times 2$ per cui vale l'uguaglianza, e altre per cui $\operatorname{rank}(A + B) < \operatorname{rank} A$.
:::

::: exercise exr:sines-independent {level=3}
Dimostra che le funzioni $\sin x, \sin 2x, \dots, \sin nx$ sono linearmente indipendenti in $\mathcal{F}(\mathbb{R})$ per ogni $n$.
:::

::: exercise exr:hyperplanes {level=3}
Un iperpiano di $\mathbb{R}^n$ è un sottospazio di dimensione $n - 1$.

1. Dimostra che lo spazio nullo di una matrice $1 \times n$ non nulla è un iperpiano, e che ogni iperpiano è di questa forma.
2. Dimostra che $k$ iperpiani di $\mathbb{R}^n$ si intersecano in un sottospazio di dimensione almeno $n - k$.
3. Deduci di nuovo il @cor:more-unknowns dal punto 2.
:::

::: exercise exr:oddtown {level=4 lean=true source=babai1992}
Una città ha $n$ abitanti, e formano $m$ club. Le regole della città dicono che ogni club ha un numero dispari di membri, e che ogni due club diversi hanno un numero pari di membri in comune. Dimostra che $m \le n$. Usa il vettore $\mathbf{v}_i$ in $\mathbb{F}_2^n$ che ha un 1 nella posizione di ogni membro del club $i$, e mostra che $\mathbf{v}_1, \dots, \mathbf{v}_m$ sono indipendenti su $\mathbb{F}_2$. Poi trova una città con $n$ club per ogni $n$, e mostra che il limite non vale per club di dimensione pari.

Babai e Frankl ne fanno il primo esempio del metodo dell'algebra lineare [@babai1992, Capitolo 1].
:::

::: exercise exr:equal-sum-squares {level=4 compute=true source=hefferon2020}
Chiama quadrato a somma uguale una matrice $3 \times 3$ le cui tre righe, tre colonne e due diagonali hanno tutte la stessa somma, la somma comune. Gli elementi possono essere numeri reali qualsiasi. I vecchi rompicapi chiedono quadrati di questo tipo con gli elementi $1, 2, \dots, 9$.

1. Dimostra che i quadrati a somma uguale formano un sottospazio $\mathcal{M}$ di $\mathbb{R}^{3 \times 3}$.
2. Scrivi le condizioni come sistema omogeneo nei 9 elementi e nella somma comune, e trova $\dim \mathcal{M}$ con un programma che usa la funzione Go `RREF`.
3. Trova una base di $\mathcal{M}$. Verifica che il quadrato di Lo Shu, con le righe $(4, 9, 2)$, $(3, 5, 7)$, $(8, 1, 6)$, appartiene a $\mathcal{M}$, e trova le sue coordinate nella tua base.
4. Dimostra che l'elemento centrale di un quadrato a somma uguale è sempre un terzo della somma comune.
5. Trova la dimensione dello spazio dei quadrati in cui solo le righe e le colonne devono avere la stessa somma.

Hefferon tratta questi quadrati in un argomento del suo libro [@hefferon2020].
:::

## Parliamone

- Discuti con un compagno perché la definizione di indipendenza usa tutti i vettori contemporaneamente, e non «nessun vettore è una combinazione degli altri». Quale forma è più facile da verificare con la riduzione per righe?
- Spiega a un amico perché un piano per l'origine in $\mathbb{R}^3$ ha molte basi ma sempre dimensione 2. Disegna due basi dello stesso piano.
- Discuti perché le coordinate di un vettore dipendono dall'ordine della base, mentre la dimensione non dipende affatto dalla base.
- Insegna a qualcuno i quattro sottospazi con la matrice $\begin{bmatrix} 1 & 2 \\ 3 & 6 \end{bmatrix}$ della @fig:row-column-rank. Fagli trovare le quattro rette e verificare gli angoli retti.
- Un piccolo progetto: scopri come viene memorizzato un colore come coordinate in una base di tre colori primari, e che cosa cambia quando uno schermo usa una base di colori diversa.
