---
title: Soluzioni
source: content/A1-linear-algebra/04-spaces/solutions.md
source_hash: "671d8301"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:axioms
1. La retta $y = 2x$ è chiusa: $(a, 2a) + (b, 2b) = (a + b, 2(a + b))$ e $c(a, 2a) = (ca, 2(ca))$. La retta $y = 2x + 1$ non lo è: $(0, 1) + (0, 1) = (0, 2)$ non appartiene alla retta, così come $0(0, 1) = (0, 0)$.
2. Per le regole 1 e 4, $(-\mathbf{v}) + \mathbf{v} = \mathbf{v} + (-\mathbf{v}) = \mathbf{0}$. Quindi $\mathbf{v}$ sommato a $-\mathbf{v}$ dà $\mathbf{0}$, e il punto 2 della @prop:zero-unique, applicata al vettore $-\mathbf{v}$, dà $\mathbf{v} = -(-\mathbf{v})$.
3. Le regole 1, 2, 5, 6 e 7 valgono. Ogni somma $(x, y) \oplus \mathbf{z}$ ha seconda componente pari a 0, quindi non esiste un vettore nullo quando $y \neq 0$: le regole 3 e 4 non valgono. Anche la regola 8 non vale: $(1 + 1)(0, 1) = (0, 2)$, mentre $1(0, 1) \oplus 1(0, 1) = (0, 0)$.
:::

::: answer chk:examples
1. $2 - 2x + 2x^3 - 3x + 3x^2 = 2 - 5x + 3x^2 + 2x^3$, con coefficienti $(2, -5, 3, 2)$.
2. Una funzione su $\{a, b\}$ è la coppia dei suoi valori $(f(a), f(b))$, e le operazioni agiscono su ciascun valore. Quindi $\mathcal{F}(S)$ è $\mathbb{R}^2$ travestito.
3. Con pesi $\alpha$ e $\beta$, i primi due termini danno $0\alpha + 2\beta = 1$ e $\alpha + \beta = 3$, quindi $\beta = \tfrac12$ e $\alpha = \tfrac52$. Entrambi i membri soddisfano l'@eq:fibonacci-rule e coincidono nei primi due termini, quindi coincidono in tutti i termini.
:::

::: answer chk:subspaces
1. Il piano $x + y + z = 0$ è un sottospazio, lo spazio nullo di $\begin{bmatrix} 1 & 1 & 1 \end{bmatrix}$. Il piano $x + y + z = 1$ non contiene $\mathbf{0}$. L'insieme $xyz = 0$ contiene $(1, 1, 0)$ e $(0, 0, 1)$ ma non la loro somma $(1, 1, 1)$.
2. Sì. La matrice nulla ha traccia 0, e la traccia di $A + B$ è $\operatorname{tr} A + \operatorname{tr} B$ e la traccia di $cA$ è $c \operatorname{tr} A$.
3. La condizione $p(0) = p(1)$ è l'equazione omogenea $p(0) - p(1) = 0$, quindi definisce un sottospazio. La condizione $p(0) = 1$ non lo definisce: il polinomio nullo non la soddisfa.
:::

::: answer chk:span
1. $a(1, 0, 1) + b(0, 1, 1) = (a, b, a + b)$. Con $a = 1$ e $b = 2$ si ottiene $(1, 2, 3)$, quindi sì.
2. Sì. $a(1 + x) + b(1 - x) = (a + b) + (a - b)x$ è uguale a $c_0 + c_1x$ per $a = \tfrac12(c_0 + c_1)$ e $b = \tfrac12(c_0 - c_1)$. In particolare $x = \tfrac12(1 + x) - \tfrac12(1 - x)$.
3. Le combinazioni sono $\begin{bmatrix} a & b \\ b & c \end{bmatrix}$, quindi le tre matrici generano lo spazio delle matrici simmetriche $2 \times 2$.
:::

::: answer chk:column-null
1. $N(A)$ è la retta $\operatorname{span}((-1, 1))$, cioè $y = -x$, e $C(A)$ è la retta $\operatorname{span}((1, 1))$, cioè $y = x$.
2. $N(A) = \{\mathbf{0}\}$, poiché $A\mathbf{x} = \mathbf{0}$ dà $\mathbf{x} = A^{-1}\mathbf{0} = \mathbf{0}$, e $C(A) = \mathbb{R}^n$, poiché $\mathbf{x} = A^{-1}\mathbf{b}$ risolve $A\mathbf{x} = \mathbf{b}$ per ogni $\mathbf{b}$.
3. No: $2 - 3 + 4 = 3 \neq 0$.
:::

::: answer chk:sums
1. L'asse $x$ è contenuto nel piano $z = 0$. Quindi $U + W = W$ e $U \cap W = U$. La somma non è diretta, poiché $U \cap W \neq \{\mathbf{0}\}$.
2. Ogni $p$ è $p(0) + (p - p(0))$, una costante più un polinomio di valore 0 in 0. Una costante $c$ con $c = 0$ in 0 è il polinomio nullo, quindi $U \cap W = \{0\}$ e $\mathcal{P}_2 = U \oplus W$.
3. $(3, 1) = (x - y)(1, 0) + y(1, 1)$ con $x = 3$, $y = 1$: le parti sono $(2, 0)$ e $(1, 1)$.
:::

::: answer chk:fields
1. $(1, 1, 0) + (0, 1, 1) = (1, 0, 1)$ e $(1, 0, 1) + (1, 0, 1) = (0, 0, 0)$.
2. $\{000, 111\}$ è un sottospazio: contiene $000$, e $111 + 111 = 000$. L'insieme $\{000, 100, 010\}$ non lo è, poiché $100 + 010 = 110$ non gli appartiene.
3. I dati vanno nelle posizioni 3, 5, 6, 7 come $0, 0, 0, 1$, e $c_1 = c_2 = c_4 = 1$, quindi la parola di codice è $1101001$. Se il bit 2 cambia, la parola ricevuta $1001001$ ha 1 nelle posizioni 1, 4, 7, e la sindrome è la colonna 1 più la colonna 4 più la colonna 7, che è $(0, 1, 0)$, il numero 2.
:::

## Esercizi

::: solution exr:which-subspaces
1. Un sottospazio: è lo spazio nullo di $\begin{bmatrix} 1 & -2 & 0 \\ 0 & 0 & 1 \end{bmatrix}$, la retta generata da $(2, 1, 0)$.
2. Non è un sottospazio. È l'unione delle rette $y = x$ e $y = -x$, e $(1, 1) + (1, -1) = (2, 0)$ non appartiene a nessuna delle due. La condizione 2 non vale.
3. Un sottospazio: lo spazio nullo di $\begin{bmatrix} 1 & -1 & 3 \end{bmatrix}$.
4. Non è un sottospazio. Contiene $(1, 0)$ e $(0, -1)$ ma non $(1, -1)$. La condizione 2 non vale; le condizioni 1 e 3 valgono.
5. Un sottospazio. Ogni condizione è un'equazione lineare omogenea nei coefficienti, quindi ciascuna definisce un sottospazio, e l'insieme è la loro intersezione (@prop:sum-intersection).
:::

::: solution exr:span-membership
1. $a(1, 0, 1) + b(1, 1, 2) = (a + b, b, a + 2b)$. Per $(3, 1, 5)$ le prime due componenti danno $b = 1$, $a = 2$, e quindi $a + 2b = 4 \neq 5$, quindi non appartiene al sottospazio generato. Per $(1, 2, 3)$ danno $b = 2$, $a = -1$, e $a + 2b = 3$: appartiene al sottospazio generato, come $-(1, 0, 1) + 2(1, 1, 2)$.
2. $a(1 + x) + b(x - x^2) + c(1 + x^2) = (a + c) + (a + b)x + (c - b)x^2$. Le equazioni $a + c = 2$, $a + b = 3$, $c - b = -1$ hanno soluzioni $a = t$, $b = 3 - t$, $c = 2 - t$ per ogni $t$. Quindi il polinomio appartiene al sottospazio generato, per esempio come $3(x - x^2) + 2(1 + x^2)$ con $t = 0$. I pesi non sono unici, poiché $1 + x^2 = (1 + x) - (x - x^2)$; il Capitolo 5 approfondisce questo argomento.
3. $(x, y) = \tfrac12(x + y)(1, 1) + \tfrac12(x - y)(1, -1)$.
:::

::: solution exr:axioms-check
1. L'addizione, lo zero e gli opposti sono quelli di $\mathbb{R}^2$, quindi le regole da 1 a 4 valgono, e la regola 5 vale poiché $1 \ge 0$. La regola 7 vale: entrambi i membri sono $\mathbf{0}$ quando $c < 0$. La regola 6 non vale: $((-1)(-1)) \odot \mathbf{v} = \mathbf{v}$, ma $(-1) \odot ((-1) \odot \mathbf{v}) = \mathbf{0}$. La regola 8 non vale: $(1 + (-1)) \odot \mathbf{v} = \mathbf{0}$, ma $1 \odot \mathbf{v} + (-1) \odot \mathbf{v} = \mathbf{v}$.
2. Il vettore nullo è 1, poiché $x \oplus 1 = x$, e l'opposto di $x$ è $1/x$, poiché $x \oplus (1/x) = 1$. Il prodotto $xy$ e la potenza $x^c$ di numeri positivi sono positivi. Le otto regole sono le leggi $xy = yx$, $(xy)z = x(yz)$, $x \cdot 1 = x$, $x \cdot (1/x) = 1$, $x^1 = x$, $x^{cd} = (x^d)^c$, $(xy)^c = x^cy^c$ e $x^{c+d} = x^cx^d$. Tutte valgono, quindi $V$ è uno spazio vettoriale.
3. Il vettore nullo è $-1$, poiché $x \oplus (-1) = x$, e l'opposto di $x$ è $-x - 2$. Sia $\varphi(x) = x + 1$. Allora $\varphi(x \oplus y) = \varphi(x) + \varphi(y)$ e $\varphi(c \odot x) = c\varphi(x)$, quindi le nuove operazioni sono quelle abituali dopo la traslazione di 1. Ogni regola segue dall'analoga regola per i numeri reali; per esempio $(c + d) \odot x = (c + d)x + c + d - 1 = (c \odot x) \oplus (d \odot x)$. Quindi è uno spazio vettoriale.
:::

::: solution exr:null-column-small
1. $\operatorname{rref}(A) = \begin{bmatrix} 1 & 2 \\ 0 & 0 \end{bmatrix}$ e $\mathbf{s} = (-2, 1)$. $C(A)$ è la retta per $(1, 3)$, con equazione $3b_1 - b_2 = 0$.
2. $A$ è già ridotta, con $x_3$ libera e $\mathbf{s} = (1, -2, 1)$. Ci sono due pivot, quindi $C(A) = \mathbb{R}^2$ e non c'è equazione.
3. Entrambe le colonne hanno pivot, quindi $N(A) = \{\mathbf{0}\}$ e non ci sono soluzioni speciali. L'eliminazione su $[A \mid \mathbf{b}]$ lascia l'ultima riga $0 = b_1 - 2b_2 + b_3$, l'equazione del piano $C(A)$.
:::

::: solution exr:f2-arithmetic
1. $(1, 0, 1, 1) + (1, 1, 0, 1) = (0, 1, 1, 0)$. Il sottospazio generato è $\{0000, 1100, 0110, 1010\}$.
2. Addizione: $0 + a = a$, $1 + 1 = 2$, $1 + 2 = 0$, $2 + 2 = 1$. Moltiplicazione: $0a = 0$, $1a = a$, $2 \cdot 2 = 1$. Gli inversi sono $1^{-1} = 1$ e $2^{-1} = 2$. Le altre regole valgono perché valgono per gli interi e il resto di una somma o di un prodotto dipende solo dai resti, come per $\mathbb{F}_2$.
3. $3^2 = 9$ vettori. Ogni retta per l'origine è $\{\mathbf{0}, \mathbf{v}, 2\mathbf{v}\}$ con due vettori non nulli, e gli 8 vettori non nulli si distribuiscono in $8/2 = 4$ rette.
:::

::: solution exr:sum-intersection-small
1. $(x, y, z) = (x, y - z, 0) + z(0, 1, 1)$, quindi $U + W = \mathbb{R}^3$. Un vettore $t(0, 1, 1)$ di $U$ ha $t = 0$, quindi $U \cap W = \{\mathbf{0}\}$, e $\mathbb{R}^3 = U \oplus W$.
2. $W'$ è il piano $x - y + z = 0$. $U + W' = \mathbb{R}^3$, poiché contiene $U$ e $(0, 1, 1)$. $U \cap W'$ è dato da $z = 0$ e $x = y$, la retta generata da $(1, 1, 0)$. Questa somma non è diretta.
:::

::: solution exr:null-column-space
1. $R_2 \to R_2 - 2R_1$, $R_3 \to R_3 - 3R_1$ e $R_3 \to R_3 - R_2$ danno $\operatorname{rref}(A) = \begin{bmatrix} 1 & 2 & 0 & 3 \\ 0 & 0 & 1 & -2 \\ 0 & 0 & 0 & 0 \end{bmatrix}$. Le soluzioni speciali sono $\mathbf{s}_1 = (-2, 1, 0, 0)$ e $\mathbf{s}_2 = (-3, 0, 2, 1)$, e $N(A) = \operatorname{span}(\mathbf{s}_1, \mathbf{s}_2)$.
2. $C(A) = \operatorname{span}((1, 2, 3), (0, 1, 1))$, le colonne con pivot. Gli stessi passi su $[A \mid \mathbf{b}]$ lasciano $0 = -b_1 - b_2 + b_3$, quindi $C(A)$ è il piano $b_1 + b_2 - b_3 = 0$.
3. $(1, 3, 4)$ funziona, poiché $1 + 3 - 4 = 0$, e $(1, 3, 5)$ non funziona. Per $(1, 3, 4)$ la matrice completa ridotta ha ultima colonna $(1, 1, 0)$, quindi l'algoritmo restituisce $\mathbf{x} = (1, 0, 1, 0)$, e $A\mathbf{x} = \mathbf{a}_1 + \mathbf{a}_3 = (1, 3, 4)$. Tutte le soluzioni sono $(1, 0, 1, 0) + c_1\mathbf{s}_1 + c_2\mathbf{s}_2$.
:::

::: solution exr:recurrence-subspace
1. La successione nulla soddisfa la regola. Se $\mathbf{a}$ e $\mathbf{b}$ la soddisfano, allora $a_{k+2} + b_{k+2} = (a_{k+1} + b_{k+1}) + 2(a_k + b_k)$ e $ca_{k+2} = ca_{k+1} + 2ca_k$. Quindi $W$ è un sottospazio per il @thm:subspace-test.
2. La regola per $(1, r, r^2, \dots)$ si scrive $r^{k+2} = r^{k+1} + 2r^k$. Per $k = 0$ questa è $r^2 = r + 2$, quindi $r = 2$ oppure $r = -1$, e allora ogni equazione è $r^k$ volte la prima.
3. Una successione di $W$ è determinata da $a_0$ e $a_1$, poiché la regola determina gli altri termini uno alla volta. La combinazione $\alpha(2^k) + \beta((-1)^k)$ ha $a_0 = \alpha + \beta = 0$ e $a_1 = 2\alpha - \beta = 3$, quindi $\alpha = 1$ e $\beta = -1$. Quindi $a_k = 2^k - (-1)^k$, che dà $0, 3, 3, 9, 15, \dots$
:::

::: solution exr:matrix-subspaces
Indichiamo con $E_{ij}$ la matrice con 1 in posizione $(i, j)$ e 0 altrove.

1. Un sottospazio, generato da $E_{11}$, $E_{12} + E_{21}$ e $E_{22}$.
2. Un sottospazio, poiché la traccia conserva le somme e i multipli. È generato da $E_{11} - E_{22}$, $E_{12}$ e $E_{21}$.
3. Un sottospazio, generato da $E_{11}$, $E_{12}$ e $E_{22}$.
4. Non è un sottospazio: la matrice nulla non è invertibile.
5. Non è un sottospazio: $E_{12}^2 = 0$ e $E_{21}^2 = 0$, ma $(E_{12} + E_{21})^2 = I$.
6. Un sottospazio: se $AB = BA$ e $A'B = BA'$, allora $(A + A')B = B(A + A')$ e $(cA)B = B(cA)$. Con $B = I + E_{12}$, la condizione è $AE_{12} = E_{12}A$, cioè $\begin{bmatrix} 0 & a_{11} \\ 0 & a_{21} \end{bmatrix} = \begin{bmatrix} a_{21} & a_{22} \\ 0 & 0 \end{bmatrix}$. Quindi $a_{21} = 0$ e $a_{11} = a_{22}$, e il sottospazio è generato da $I$ ed $E_{12}$.
:::

::: solution exr:function-subspaces
1. Un sottospazio: $0 + 0 = 0$ e $c \cdot 0 = 0$ nel punto 0.
2. Non è un sottospazio: la funzione nulla non lo soddisfa.
3. Un sottospazio: la condizione è lineare e la funzione nulla la soddisfa.
4. Non è un sottospazio: la costante 1 gli appartiene e la sua opposta no.
5. Un sottospazio: la somma è non nulla solo nei punti in cui $f$ o $g$ è non nulla, e questi sono in numero finito.
6. Non è un sottospazio: la costante 1 gli appartiene, e la costante $2$ no.
:::

::: solution exr:even-odd
1. $f$ ha parte pari $2x^2 + 5$ e parte dispari $x^3 - x$. Per $g$, $g(-x) = 1/(1 + x)$, quindi la parte pari è $\tfrac12\left(\frac{1}{1 - x} + \frac{1}{1 + x}\right) = \frac{1}{1 - x^2}$ e la parte dispari è $\frac{x}{1 - x^2}$.
2. Per $p = a_0 + a_1x + \dots + a_nx^n$, $p(x) - p(-x) = 2\sum_{k \text{ dispari}} a_kx^k$. Quindi $p$ è pari esattamente quando i suoi coefficienti di indice dispari sono 0, ed è allora una combinazione di potenze pari. Allo stesso modo i polinomi dispari sono le combinazioni di potenze dispari. Solo 0 è entrambi, e $p$ è la somma dei suoi termini pari e dei suoi termini dispari, quindi $\mathcal{P}_n$ è la somma diretta.
3. I due insiemi sono $N(P - I)$ e $N(P + I)$, quindi sono sottospazi. Ogni $\mathbf{v}$ è $\tfrac12(\mathbf{v} + P\mathbf{v}) + \tfrac12(\mathbf{v} - P\mathbf{v})$, e $P$ lascia invariata la prima parte e nega la seconda, poiché $P^2 = I$. Un vettore con $P\mathbf{v} = \mathbf{v} = -\mathbf{v}$ è $\mathbf{0}$. Per $(1, 2, 3, 4)$ le parti sono $(2.5, 2.5, 2.5, 2.5)$ e $(-1.5, -0.5, 0.5, 1.5)$.
:::

::: solution exr:negatives-from-axioms
1. Supponiamo $c\mathbf{v} = \mathbf{0}$ e $c \neq 0$. Allora $\mathbf{v} = 1\mathbf{v} = (c^{-1}c)\mathbf{v} = c^{-1}(c\mathbf{v}) = c^{-1}\mathbf{0} = \mathbf{0}$, per le regole 5 e 6 e la @prop:scalar-rules.
2. Per la regola 8 e la @prop:scalar-rules, $c\mathbf{v} + (-c)\mathbf{v} = (c + (-c))\mathbf{v} = 0\mathbf{v} = \mathbf{0}$, quindi $(-c)\mathbf{v} = -(c\mathbf{v})$ per il punto 2 della @prop:zero-unique. Per le regole 7 e 4, $c\mathbf{v} + c(-\mathbf{v}) = c(\mathbf{v} + (-\mathbf{v})) = c\mathbf{0} = \mathbf{0}$, quindi anche $c(-\mathbf{v}) = -(c\mathbf{v})$.
3. Aggiungiamo $-\mathbf{w}$ a destra di entrambi i membri. Per le regole 2, 4 e 3, il membro di sinistra diventa $\mathbf{u} + (\mathbf{w} + (-\mathbf{w})) = \mathbf{u} + \mathbf{0} = \mathbf{u}$, e il membro di destra diventa $\mathbf{v}$.
4. Da $c\mathbf{v} = d\mathbf{v}$, aggiungiamo $-(d\mathbf{v}) = (-d)\mathbf{v}$ a entrambi i membri: $(c - d)\mathbf{v} = \mathbf{0}$ per la regola 8. Poiché $\mathbf{v} \neq \mathbf{0}$, il punto 1 dà $c - d = 0$.
:::

::: hint exr:union-of-two
Per il punto 1, supponi che nessuno dei due sottospazi contenga l'altro, e prendi $\mathbf{u}$ in $U$ ma non in $W$, e $\mathbf{w}$ in $W$ ma non in $U$. Dove può trovarsi $\mathbf{u} + \mathbf{w}$? Se appartiene a $U$, allora anche $\mathbf{w} = (\mathbf{u} + \mathbf{w}) - \mathbf{u}$ vi appartiene. Per il punto 2, $V$ stesso è un sottospazio, quindi il punto 1 si applica. Per il punto 3, usa la @prop:sum-intersection. La libreria Lean dimostra i punti 1 e 2 come `Math3.A1.union_isSubspace_iff` e `Math3.A1.union_ne_univ`.
:::

::: hint exr:hamming-distance
Per il punto 1, una posizione di $\mathbf{u} + \mathbf{v}$ contiene 1 esattamente quando le due parole differiscono in quella posizione. Per il punto 2, una parola $\mathbf{e}_j$ di peso 1 ha $H\mathbf{e}_j$ uguale alla colonna $j$, che non è nulla, e una parola $\mathbf{e}_i + \mathbf{e}_j$ di peso 2 dà la somma di due colonne diverse. Per il punto 3, la somma di due parole di codice è una parola di codice, perché il codice è un sottospazio. Ci sono 1, 7, 7 e 1 parole di codice di peso 0, 3, 4 e 7.
:::

::: hint exr:same-null-space
Per il punto 1, moltiplica $EA\mathbf{x} = \mathbf{0}$ per $E^{-1}$, e ricorda dal Capitolo 3 che $\operatorname{rref}(A) = EA$ per un prodotto $E$ di matrici elementari. Per il punto 2, $AB\mathbf{x} = A(B\mathbf{x})$. Per il punto 3, applica il punto 2 a $(AB)B^{-1}$, e prova con $A = I$ e $B = 0$. Per il punto 4, $A^{\mathsf T}A\mathbf{x} = \mathbf{0}$ dà $\lVert A\mathbf{x} \rVert^2 = 0$.
:::

::: hint exr:subspaces-of-plane
Per il punto 1 usa la condizione 3 del @thm:subspace-test. Per il punto 2, la matrice con colonne $\mathbf{v}$ e $\mathbf{w}$ è invertibile, quindi ogni $\mathbf{b}$ è una combinazione di $\mathbf{v}$ e $\mathbf{w}$, e tale combinazione appartiene a $S$.
:::

::: hint exr:finite-union
Usa l'induzione su $k$. Se due dei $k + 1$ vettori $\mathbf{w} + t\mathbf{u}$ e $\mathbf{w} + t'\mathbf{u}$ appartengono allo stesso $U_i$, anche la loro differenza $(t - t')\mathbf{u}$ vi appartiene, quindi $\mathbf{u}$ appartiene a $U_i$, e allora $\mathbf{w}$ appartiene a $U_i$. Per $i = 1$ questo contraddice la scelta di $\mathbf{u}$, e per $i \ge 2$ quella di $\mathbf{w}$. La dimostrazione richiede $k + 1$ scalari distinti, e $\mathbb{F}_2$ ne ha solo due. In $F^2$ ogni retta per l'origine contiene $q - 1$ dei $q^2 - 1$ vettori non nulli, e ogni vettore non nullo appartiene a una sola retta.
:::

::: hint exr:fibonacci-space
Per il punto 2 i numeri sono le radici di $r^2 = r + 1$, cioè $\varphi$ e $\psi$, e i pesi derivano da $F_0 = 0$ e $F_1 = 1$. Per il punto 3, un `float64` contiene circa 16 cifre significative. L'errore relativo del valore calcolato di $\varphi^k / \sqrt5$ rimane vicino a $10^{-16}$, quindi il suo errore assoluto cresce con $F_k$ e supera $\tfrac12$ quando $F_k$ ha circa 15 cifre. Con la potenza della libreria standard la formula arrotondata sbaglia per la prima volta a $k = 71$, dove $F_{71} = 308061521170129$ e la formula dà un'unità in più. Per il punto 4, $\lvert \psi \rvert < 1$, quindi $\psi^k$ tende a 0.
:::
