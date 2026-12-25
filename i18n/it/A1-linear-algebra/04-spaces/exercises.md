---
title: Esercizi
source: content/A1-linear-algebra/04-spaces/exercises.md
source_hash: "9c75fa31"
translator: agent
reviewed_by: ""
---

::: exercise exr:which-subspaces {level=1}
Quali di questi insiemi sono sottospazi? Per ciascuno, dimostra che soddisfa il @thm:subspace-test oppure indica una condizione che non vale, con un esempio.

1. I vettori $(x, y, z)$ di $\mathbb{R}^3$ con $x = 2y$ e $z = 0$.
2. I vettori $(x, y)$ di $\mathbb{R}^2$ con $x^2 = y^2$.
3. I vettori $(x, y, z)$ di $\mathbb{R}^3$ con $x - y + 3z = 0$.
4. I vettori $(x, y)$ di $\mathbb{R}^2$ con $xy \ge 0$.
5. I polinomi $p$ in $\mathcal{P}_3$ con $p(2) = 0$ e $p(-2) = 0$.
:::

::: exercise exr:span-membership {level=1}
1. $(3, 1, 5)$ appartiene al sottospazio generato da $(1, 0, 1)$ e $(1, 1, 2)$ in $\mathbb{R}^3$? E $(1, 2, 3)$?
2. $2 + 3x - x^2$ appartiene al sottospazio generato da $1 + x$, $x - x^2$ e $1 + x^2$ in $\mathcal{P}_2$? In caso affermativo, trova i coefficienti.
3. Dimostra che $(1, 1)$ e $(1, -1)$ generano $\mathbb{R}^2$.
:::

::: exercise exr:axioms-check {level=1}
1. Sull'insieme $\mathbb{R}^2$ teniamo l'addizione usuale e definiamo $c \odot (x, y) = (cx, cy)$ per $c \ge 0$ e $c \odot (x, y) = (0, 0)$ per $c < 0$. Quali delle otto regole non valgono?
2. Sull'insieme $V$ dei numeri reali positivi definiamo la somma $x \oplus y = xy$ e il prodotto per uno scalare $c \odot x = x^c$. Trova il vettore nullo e l'opposto di $x$, e verifica le otto regole. $V$ è uno spazio vettoriale?
3. Sull'insieme $\mathbb{R}$ definiamo $x \oplus y = x + y + 1$ e $c \odot x = cx + c - 1$. Trova il vettore nullo e stabilisci se $\mathbb{R}$ con queste operazioni è uno spazio vettoriale.
:::

::: exercise exr:null-column-small {level=1}
Per ogni matrice, trova le soluzioni speciali che generano $N(A)$ e un'equazione o delle equazioni per $C(A)$.

1. $A = \begin{bmatrix} 1 & 2 \\ 3 & 6 \end{bmatrix}$.
2. $A = \begin{bmatrix} 1 & 0 & -1 \\ 0 & 1 & 2 \end{bmatrix}$.
3. $A = \begin{bmatrix} 1 & 1 \\ 1 & 2 \\ 1 & 3 \end{bmatrix}$.
:::

::: exercise exr:f2-arithmetic {level=1}
1. In $\mathbb{F}_2^4$, calcola $(1, 0, 1, 1) + (1, 1, 0, 1)$ ed elenca i quattro vettori di $\operatorname{span}((1, 1, 0, 0), (0, 1, 1, 0))$.
2. Scrivi le tavole dell'addizione e della moltiplicazione di $\mathbb{F}_3 = \{0, 1, 2\}$, i resti della divisione per 3. Trova l'inverso di ogni elemento non nullo e concludi che $\mathbb{F}_3$ è un campo.
3. Quanti vettori ha $\mathbb{F}_3^2$? Quante rette per l'origine contiene?
:::

::: exercise exr:sum-intersection-small {level=1}
In $\mathbb{R}^3$, sia $U = \operatorname{span}((1, 0, 0), (0, 1, 0))$ e $W = \operatorname{span}((0, 1, 1))$.

1. Trova $U + W$ e $U \cap W$. La somma è diretta?
2. Ora sia $W' = \operatorname{span}((1, 1, 0), (0, 1, 1))$. Trova $U + W'$ e $U \cap W'$.
:::

::: exercise exr:null-column-space {level=2}
Sia $A = \begin{bmatrix} 1 & 2 & 0 & 3 \\ 2 & 4 & 1 & 4 \\ 3 & 6 & 1 & 7 \end{bmatrix}$.

1. Trova $\operatorname{rref}(A)$ e le soluzioni speciali. Scrivi $N(A)$ come sottospazio generato.
2. Scrivi $C(A)$ come sottospazio generato da due colonne di $A$ e trova un'equazione $\alpha b_1 + \beta b_2 + \gamma b_3 = 0$ che lo caratterizza.
3. Stabilisci con l'@alg:column-space-test se $(1, 3, 4)$ e $(1, 3, 5)$ appartengono a $C(A)$. Per quello che appartiene, trova una soluzione di $A\mathbf{x} = \mathbf{b}$ e poi tutte le soluzioni.
:::

::: exercise exr:recurrence-subspace {level=2}
Sia $W$ l'insieme delle successioni $(a_0, a_1, a_2, \dots)$ con $a_{k+2} = a_{k+1} + 2a_k$ per ogni $k \ge 0$.

1. Dimostra che $W$ è un sottospazio dello spazio delle successioni.
2. Trova i numeri $r$ per cui la successione $(1, r, r^2, r^3, \dots)$ appartiene a $W$.
3. Scrivi la successione di $W$ con $a_0 = 0$, $a_1 = 3$ come combinazione delle successioni del punto 2. Poi trova una formula per $a_k$.
:::

::: exercise exr:matrix-subspaces {level=2}
Quali di questi insiemi di matrici $2 \times 2$ sono sottospazi di $\mathbb{R}^{2 \times 2}$? Dai un motivo per ogni risposta e, per ogni sottospazio, dai una lista di matrici che lo genera.

1. Le matrici simmetriche.
2. Le matrici con traccia $a_{11} + a_{22} = 0$.
3. Le matrici triangolari superiori.
4. Le matrici invertibili.
5. Le matrici $A$ con $A^2 = 0$.
6. Le matrici $A$ tali che $AB = BA$, per la matrice fissata $B = \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$.
:::

::: exercise exr:function-subspaces {level=2}
Quali di questi insiemi sono sottospazi di $\mathcal{F}(\mathbb{R})$? Dai un motivo per ogni risposta.

1. Le funzioni $f$ con $f(0) = 0$.
2. Le funzioni $f$ con $f(0) = 1$.
3. Le funzioni $f$ con $f(x + 1) = f(x)$ per ogni $x$.
4. Le funzioni $f$ con $f(x) \ge 0$ per ogni $x$.
5. Le funzioni $f$ nulle ovunque tranne che in un numero finito di punti.
6. Le funzioni $f$ con $\lvert f(x) \rvert \le 1$ per ogni $x$.
:::

::: exercise exr:even-odd {level=2}
1. Scomponi $f(x) = x^3 + 2x^2 - x + 5$ e $g(x) = 1/(1 - x)$, per $x \neq 1$ e $x \neq -1$, in una parte pari e una parte dispari.
2. In $\mathcal{P}_n$, dimostra che i polinomi pari sono generati dalle potenze pari di $x$ e i polinomi dispari dalle potenze dispari, e che $\mathcal{P}_n$ è la loro somma diretta.
3. Sia $P$ la matrice che inverte l'ordine delle componenti di un vettore di $\mathbb{R}^n$, così che $P^2 = I$. Dimostra che $\mathbb{R}^n$ è la somma diretta dei vettori con $P\mathbf{v} = \mathbf{v}$ e dei vettori con $P\mathbf{v} = -\mathbf{v}$. Scomponi $(1, 2, 3, 4)$.
:::

::: exercise exr:negatives-from-axioms {level=2}
Dimostra ogni enunciato a partire dalle otto regole e dai risultati della @sec:axioms. Indica ogni regola che usi.

1. Se $c\mathbf{v} = \mathbf{0}$, allora $c = 0$ oppure $\mathbf{v} = \mathbf{0}$.
2. $(-c)\mathbf{v} = -(c\mathbf{v}) = c(-\mathbf{v})$.
3. Se $\mathbf{u} + \mathbf{w} = \mathbf{v} + \mathbf{w}$, allora $\mathbf{u} = \mathbf{v}$.
4. Se $\mathbf{v} \neq \mathbf{0}$ e $c\mathbf{v} = d\mathbf{v}$, allora $c = d$.
:::

::: exercise exr:union-of-two {level=3 lean=true}
Siano $U$ e $W$ sottospazi di uno spazio vettoriale $V$.

1. Dimostra che $U \cup W$ è un sottospazio se e solo se $U \subseteq W$ oppure $W \subseteq U$.
2. Concludi che $V$ non è mai l'unione di due sottospazi entrambi diversi da $V$.
3. Dimostra che $U + W$ è il sottospazio generato da $U \cup W$, nel senso che è il più piccolo sottospazio che contiene $U \cup W$.
:::

::: exercise exr:hamming-distance {level=3}
La distanza tra due parole di $\mathbb{F}_2^n$ è il numero di posizioni in cui differiscono, e il peso di una parola è il numero dei suoi 1.

1. Dimostra che la distanza tra $\mathbf{u}$ e $\mathbf{v}$ è il peso di $\mathbf{u} + \mathbf{v}$.
2. Dimostra che ogni parola non nulla del codice di Hamming ha peso almeno 3. Usa il fatto che una parola di peso 1 o 2 renderebbe una colonna di $H$ nulla o due colonne uguali.
3. Concludi che due parole di codice diverse differiscono in almeno 3 posizioni e che una parola con un errore è più vicina alla parola di codice trasmessa che a qualsiasi altra.
4. Elenca le 16 parole di codice e conta quelle di ciascun peso.
:::

::: exercise exr:same-null-space {level=3}
Sia $A$ una matrice $m \times n$.

1. Dimostra che $N(EA) = N(A)$ per ogni matrice $E$ invertibile $m \times m$. Concludi che $N(A) = N(\operatorname{rref}(A))$.
2. Dimostra che $C(AB) \subseteq C(A)$ per ogni matrice $B$ di dimensioni $n \times p$, e che $N(B) \subseteq N(AB)$.
3. Dimostra che $C(AB) = C(A)$ quando $B$ è invertibile, e fai un esempio con $C(AB) \neq C(A)$.
4. Dimostra che $N(A^{\mathsf T}A) = N(A)$. Usa il fatto che $\mathbf{x}^{\mathsf T}A^{\mathsf T}A\mathbf{x} = \lVert A\mathbf{x} \rVert^2$.
:::

::: exercise exr:subspaces-of-plane {level=3}
Sia $S$ un sottospazio di $\mathbb{R}^2$.

1. Supponiamo che $S \neq \{\mathbf{0}\}$ e prendi $\mathbf{v} \neq \mathbf{0}$ in $S$. Dimostra che $S$ contiene la retta $\operatorname{span}(\mathbf{v})$.
2. Supponiamo che $S$ contenga anche un vettore $\mathbf{w}$ che non sta su quella retta. Dimostra che $\mathbf{v}$ e $\mathbf{w}$ generano $\mathbb{R}^2$, quindi $S = \mathbb{R}^2$. Puoi usare il fatto che una matrice $2 \times 2$ con colonne non multiple l'una dell'altra è invertibile.
3. Concludi che i sottospazi di $\mathbb{R}^2$ sono $\{\mathbf{0}\}$, le rette per l'origine e $\mathbb{R}^2$.
:::

::: exercise exr:finite-union {level=4 source=roman2008}
Questo esercizio generalizza l'@exr:union-of-two a un numero maggiore di sottospazi.

1. Siano $U_1, \dots, U_k$ sottospazi di uno spazio vettoriale reale $V$, ciascuno diverso da $V$. Dimostra che $V \neq U_1 \cup \dots \cup U_k$. Un modo: scegli $\mathbf{u}$ fuori da $U_1$ e, per induzione, un vettore $\mathbf{w}$ fuori da $U_2 \cup \dots \cup U_k$; considera i vettori $\mathbf{w} + t\mathbf{u}$ per $k + 1$ valori distinti di $t$ e dimostra che due di essi appartengono allo stesso $U_i$.
2. Quale proprietà di $\mathbb{R}$ è stata usata nella dimostrazione? Dimostra che $\mathbb{F}_2^2$ è l'unione delle sue tre rette per l'origine.
3. Sia $F$ un campo con $q$ elementi. Dimostra che $F^2$ ha esattamente $q + 1$ rette per l'origine e che $F^2$ è la loro unione.

Roman tratta le unioni di sottospazi su campi di qualsiasi dimensione [@roman2008, Capitolo 1].
:::

::: exercise exr:fibonacci-space {level=4 compute=true source=hefferon2020}
Sia $W$ il sottospazio delle successioni con $a_{k+2} = a_{k+1} + a_k$.

1. Dimostra che una successione di $W$ è determinata da $a_0$ e $a_1$, e che l'applicazione $\mathbf{a} \mapsto (a_0, a_1)$ è una corrispondenza biunivoca tra $W$ e $\mathbb{R}^2$ che preserva somme e prodotti per uno scalare.
2. Trova i due numeri $r$ per cui $(1, r, r^2, \dots)$ appartiene a $W$ e scrivi la successione di Fibonacci come combinazione delle due successioni. Si ottiene la formula di Binet $F_k = (\varphi^k - \psi^k)/\sqrt5$ con $\varphi = (1 + \sqrt5)/2$ e $\psi = (1 - \sqrt5)/2$.
3. Scrivi un programma che calcoli $F_k$ con la regola di ricorrenza in aritmetica intera e con la formula di Binet in `float64`. Trova il primo $k$ per cui il valore arrotondato della formula differisce da $F_k$ e spiega perché.
4. Dimostra che $F_{k+1}/F_k$ tende a $\varphi$, usando la formula.

Hefferon risolve le ricorrenze lineari con gli spazi vettoriali in un argomento del suo libro [@hefferon2020, Topic: Linear Recurrences].
:::

## Parliamone

- Discuti con un compagno perché le otto regole di uno spazio vettoriale non dicono nulla su lunghezze, angoli o prodotti di due vettori. Quali risultati del Capitolo 1 valgono ancora in uno spazio di funzioni e quali richiedono ipotesi aggiuntive?
- Spiega a un amico perché un sottospazio deve passare per l'origine. Usa una retta del piano che non passa per l'origine e mostra quale condizione del criterio non è soddisfatta per prima.
- Discuti perché il codice di Hamming richiede esattamente 3 bit di controllo per 4 bit di dati. Che cosa cambia con 4 bit di controllo, su 15 posizioni?
- Insegna a qualcuno il criterio per i sottospazi con tre insiemi nel piano: una retta per l'origine, una circonferenza e i due assi. Fagli trovare la condizione che non vale per ciascun insieme.
- Un piccolo progetto: invia un breve messaggio attraverso una «linea rumorosa» gestita da un amico, che può cambiare un bit in ogni blocco di 7. Codifica ogni lettera come due blocchi del codice di Hamming, decodifica con la sindrome e confronta il messaggio ricevuto con quello originale.
