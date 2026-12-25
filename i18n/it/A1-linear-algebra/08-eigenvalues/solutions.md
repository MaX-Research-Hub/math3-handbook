---
title: Soluzioni
source: content/A1-linear-algebra/08-eigenvalues/solutions.md
source_hash: "b33b20e0"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:eig-eigenvectors
1. Sì. $\begin{bmatrix} 3 & 1 \\ 1 & 3 \end{bmatrix}(1, -1) = (2, -2) = 2(1, -1)$, quindi l'autovalore è 2.
2. Per la @prop:eig-powers, $A^4\mathbf{v} = 3^4\mathbf{v} = 81\mathbf{v}$ e $(A - 5I)\mathbf{v} = (3 - 5)\mathbf{v} = -2\mathbf{v}$.
3. La riflessione lascia invariato ogni vettore dell'asse $x$, quindi $(1, 0)$ è un autovettore relativo a 1. Inverte ogni vettore dell'asse $y$, quindi $(0, 1)$ è un autovettore relativo a $-1$. La matrice è $\begin{bmatrix} 1 & 0 \\ 0 & -1 \end{bmatrix}$.
:::

::: answer chk:eig-charpoly
1. La traccia è 3 e il determinante è $2 - 6 = -4$, quindi $p(\lambda) = \lambda^2 - 3\lambda - 4 = (\lambda - 4)(\lambda + 1)$. Gli autovalori sono 4 e $-1$.
2. La traccia è $1 + 1 + 3 = 5$ e il determinante è $1 \cdot 1 \cdot 3 = 3$, per il @thm:trace-det-eigenvalues.
3. La matrice è triangolare superiore, quindi per la @prop:eig-triangular i suoi autovalori sono 2, $-1$ e 5.
:::

::: answer chk:eig-eigenspaces
1. Per $5I$, la matrice $5I - 5I = 0$ ha rango 0, quindi $E_5 = \mathbb{R}^2$. Per $\begin{bmatrix} 5 & 1 \\ 0 & 5 \end{bmatrix}$, la matrice $A - 5I = \begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}$ ha rango 1, e $E_5$ è l'asse $x$.
2. No. Per la @prop:eig-union-independent le dimensioni degli autospazi hanno somma al massimo 3, e $2 + 2 + 2 = 6$.
3. No. Se $A(\mathbf{u} + \mathbf{v}) = \mu(\mathbf{u} + \mathbf{v})$, allora $2\mathbf{u} + 7\mathbf{v} = \mu\mathbf{u} + \mu\mathbf{v}$, quindi $(2 - \mu)\mathbf{u} + (7 - \mu)\mathbf{v} = \mathbf{0}$. Per il @thm:eigenvectors-independent entrambi i coefficienti sono 0, quindi $\mu = 2$ e $\mu = 7$, il che è impossibile.
:::

::: answer chk:eig-diagonalization
1. Gli autovalori sono 1 e 3. Per 1, $A - I = \begin{bmatrix} 0 & 2 \\ 0 & 2 \end{bmatrix}$ dà $(1, 0)$. Per 3, $A - 3I = \begin{bmatrix} -2 & 2 \\ 0 & 0 \end{bmatrix}$ dà $(1, 1)$. Quindi $P = \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$ e $D = \begin{bmatrix} 1 & 0 \\ 0 & 3 \end{bmatrix}$. Verifica: $AP = \begin{bmatrix} 1 & 3 \\ 0 & 3 \end{bmatrix} = PD$.
2. Sì. Ha tre autovalori distinti, quindi si applica il @cor:distinct-eigenvalues.
3. $A^2 = PD^2P^{-1} = PIP^{-1} = I$.
:::

::: answer chk:eig-multiplicities
1. L'unico autovalore è 3, con molteplicità algebrica 3. La matrice $A - 3I$ ha un'unica riga non nulla $(0, 1, 0)$, quindi il suo rango è 1 e la molteplicità geometrica è 2. Poiché $2 < 3$, la matrice non è diagonalizzabile.
2. Per il @thm:multiplicity-bound è 1 oppure 2.
3. Per ogni $b$. Gli autovalori 1 e 4 sono distinti, quindi si applica il @cor:distinct-eigenvalues.
:::

::: answer chk:eig-complex
1. La traccia è 2 e il determinante è 2, quindi $\lambda^2 - 2\lambda + 2 = 0$ e $\lambda = 1 \pm i$. Il modulo è $\sqrt{2}$ e gli argomenti sono $\pm 45^\circ$. La matrice è $\sqrt{2}$ volte la rotazione di $45^\circ$.
2. Il terzo autovalore è $1 - i$ per la @prop:eig-conjugate. La traccia è $2 + (1 + i) + (1 - i) = 4$ e il determinante è $2(1 + i)(1 - i) = 4$.
3. Se gli autovalori non fossero reali, sarebbero una coppia $\lambda, \bar{\lambda}$ con prodotto $\lambda\bar{\lambda} = |\lambda|^2 \ge 0$. Ma il prodotto è $\det A < 0$. Quindi sono reali e, poiché il loro prodotto è negativo, uno è positivo e l'altro è negativo.
:::

::: answer chk:eig-recurrences
1. Con $\mathbf{u}_k = (a_{k+1}, a_k)$, $A = \begin{bmatrix} 3 & -2 \\ 1 & 0 \end{bmatrix}$ e $p_A(\lambda) = \lambda^2 - 3\lambda + 2 = (\lambda - 1)(\lambda - 2)$. Gli autovalori sono 1 e 2.
2. $a_k = c_1 + c_2 2^k$ con $c_1 + c_2 = 1$ e $c_1 + 2c_2 = 3$. Quindi $c_2 = 2$, $c_1 = -1$ e $a_k = 2^{k+1} - 1$. Verifica: $a_2 = 3 \cdot 3 - 2 \cdot 1 = 7 = 2^3 - 1$.
3. La ricorrenza è la regola di Fibonacci, con la stessa matrice $F$, quindi la crescita è determinata da $\varphi \approx 1.618$. Infatti $L_k = \varphi^k + \psi^k$.
:::

::: answer chk:eig-power
1. $A\mathbf{x}_0 = (2, 1)$, normalizzato in $(1, 0.5)$. Poi $A\mathbf{x}_1 = (2, 0.5)$, normalizzato in $(1, 0.25)$. Il metodo trova l'autovalore 2 con l'autovettore $(1, 0)$, e la seconda componente si dimezza a ogni passo, con rapporto $1/2$.
2. Il rapporto è $9/10$, e $0.9^k = 10^{-3}$ per $k = 3/\log_{10}(10/9) \approx 66$ passi.
3. Un numero vicino a 2 ma diverso da 2, ad esempio $\sigma = 1.9$. Il valore $\sigma = 2$ stesso rende $B - 2I$ singolare, e il sistema del passo 3 non ha soluzione unica. Con $\sigma = 1.9$ le distanze dagli autovalori 1, 2, 4 sono 0.9, 0.1 e 2.1, e il rapporto è $0.1/0.9 \approx 0.11$.
:::

## Esercizi

::: solution exr:eig-find-two
1. $p(\lambda) = \lambda^2 - 4\lambda + 3 = (\lambda - 3)(\lambda - 1)$. Per 3: $(1, 1)$. Per 1: $(1, -1)$. La somma è $4 = \operatorname{tr} A$ e il prodotto è $3 = \det A$.
2. $p(\lambda) = \lambda^2 - 3\lambda + 2 = (\lambda - 1)(\lambda - 2)$. Per 1: $A - I = \begin{bmatrix} 4 & -2 \\ 6 & -3 \end{bmatrix}$ dà $(1, 2)$, e $A(1, 2) = (1, 2)$. Per 2: $A - 2I = \begin{bmatrix} 3 & -2 \\ 6 & -4 \end{bmatrix}$ dà $(2, 3)$, e $A(2, 3) = (4, 6)$. La somma è 3 e il prodotto è 2.
3. Si ottiene di nuovo $p(\lambda) = \lambda^2 - 3\lambda + 2$, con autovalori 1 e 2. Per 1: $(1, 1)$, e $A(1, 1) = (1, 1)$. Per 2: $(1, 2)$, e $A(1, 2) = (2, 4)$.
:::

::: solution exr:eig-test-vectors
$A(1, 1, 0) = (3, 3, 0)$, quindi $(1, 1, 0)$ è un autovettore relativo a 3. $A(1, -1, 0) = (-1, 1, 0)$, un autovettore relativo a $-1$. $A(0, 0, 1) = (0, 0, 3)$, un autovettore relativo a 3. $A(1, 0, 0) = (1, 2, 0)$ non è un multiplo di $(1, 0, 0)$, quindi non è un autovettore. La matrice $A - 3I = \begin{bmatrix} -2 & 2 & 0 \\ 2 & -2 & 0 \\ 0 & 0 & 0 \end{bmatrix}$ ha rango 1, quindi $E_3$ ha dimensione 2, con base $(1, 1, 0)$, $(0, 0, 1)$.
:::

::: solution exr:eig-charpoly-three
1. La matrice è triangolare, quindi $p(\lambda) = (\lambda - 1)(\lambda - 4)(\lambda - 6)$ e gli autovalori sono 1, 4 e 6.
2. La traccia è 6. I minori principali di ordine 2 sono $M_{11} = 0 \cdot 6 - (-11) \cdot 1 = 11$, $M_{22} = 0 \cdot 6 - 6 \cdot 0 = 0$ e $M_{33} = 0 \cdot 0 - 0 \cdot 1 = 0$, con somma 11. Sviluppando lungo la prima riga, $\det A = 6 \cdot (1 \cdot 1 - 0 \cdot 0) = 6$. Quindi $p(\lambda) = \lambda^3 - 6\lambda^2 + 11\lambda - 6 = (\lambda - 1)(\lambda - 2)(\lambda - 3)$, con autovalori 1, 2 e 3. Questa matrice è la matrice compagna del polinomio, come nella @sec:recurrences.
:::

::: solution exr:eig-from-trace-det
1. $\lambda^2 - 5\lambda + 6 = (\lambda - 2)(\lambda - 3)$, quindi gli autovalori sono 2 e 3.
2. Una risposta è $\begin{bmatrix} 1 & 2 \\ 2 & 1 \end{bmatrix}$. La sua traccia è 2 e il suo determinante è $-3$, quindi $p(\lambda) = \lambda^2 - 2\lambda - 3 = (\lambda - 3)(\lambda + 1)$.
3. $\operatorname{tr} A = 2 + 2 - 1 = 3$ e $\det A = 2 \cdot 2 \cdot (-1) = -4$. Poiché $\det A \neq 0$, la matrice è invertibile.
:::

::: solution exr:eig-diagonalize-two
La traccia è 2 e il determinante è $-3$, quindi gli autovalori sono 3 e $-1$. Per 3, $A - 3I = \begin{bmatrix} -2 & 4 \\ 1 & -2 \end{bmatrix}$ dà $(2, 1)$. Per $-1$, $A + I = \begin{bmatrix} 2 & 4 \\ 1 & 2 \end{bmatrix}$ dà $(2, -1)$. Quindi
$$ P = \begin{bmatrix} 2 & 2 \\ 1 & -1 \end{bmatrix} , \quad D = \begin{bmatrix} 3 & 0 \\ 0 & -1 \end{bmatrix} , \quad P^{-1} = \frac{1}{4}\begin{bmatrix} 1 & 2 \\ 1 & -2 \end{bmatrix} , $$
e
$$ A^k = PD^kP^{-1} = \frac{1}{4}\begin{bmatrix} 2 \cdot 3^k + 2(-1)^k & 4 \cdot 3^k - 4(-1)^k \\ 3^k - (-1)^k & 2 \cdot 3^k + 2(-1)^k \end{bmatrix} . $$
Per $k = 3$ si ottiene $\begin{bmatrix} 13 & 28 \\ 7 & 13 \end{bmatrix}$. Per prodotto di matrici, $A^2 = \begin{bmatrix} 5 & 8 \\ 2 & 5 \end{bmatrix}$ e $A^3 = A^2A = \begin{bmatrix} 13 & 28 \\ 7 & 13 \end{bmatrix}$.
:::

::: solution exr:eig-complex-two
La traccia è 4 e il determinante è $3 + 2 = 5$, quindi $\lambda^2 - 4\lambda + 5 = 0$ e $\lambda = 2 \pm i$, con modulo $\sqrt{5}$. Per $\lambda = 2 - i$, la seconda riga di $A - \lambda I = \begin{bmatrix} -1 + i & -2 \\ 1 & 1 + i \end{bmatrix}$ dà $v_1 = -(1 + i)v_2$, quindi $\mathbf{v} = (-1 - i, 1)$. Poi $\mathbf{x} = (-1, 1)$, $\mathbf{y} = (-1, 0)$, $a = 2$, $b = 1$, e
$$ P = \begin{bmatrix} -1 & -1 \\ 1 & 0 \end{bmatrix} , \qquad C = \begin{bmatrix} 2 & -1 \\ 1 & 2 \end{bmatrix} . $$
Sia $AP$ sia $PC$ valgono $\begin{bmatrix} -3 & -1 \\ 2 & -1 \end{bmatrix}$.
:::

::: solution exr:eig-polynomial
1. Per la @prop:eig-powers, $A^j\mathbf{v} = \lambda^j\mathbf{v}$ per ogni $j$, e $I\mathbf{v} = \mathbf{v}$. Quindi $q(A)\mathbf{v} = \sum_j c_jA^j\mathbf{v} = \sum_j c_j\lambda^j\mathbf{v} = q(\lambda)\mathbf{v}$.
2. Con $q(t) = t^3 - 2t + 1$, gli autovettori $(1, 1)$ e $(1, -2)$ di $A$ danno gli autovalori $q(5) = 116$ e $q(2) = 5$. Verifica: $A^3 - 2A + I = \begin{bmatrix} 79 & 37 \\ 74 & 42 \end{bmatrix}$ ha traccia $121 = 116 + 5$.
3. Sia $q(t) = t^2 - t$. Allora $q(A) = A^2 - A = 0$. Per un autovettore $\mathbf{v}$, il punto 1 dà $\mathbf{0} = q(A)\mathbf{v} = (\lambda^2 - \lambda)\mathbf{v}$. Poiché $\mathbf{v} \neq \mathbf{0}$, $\lambda^2 = \lambda$, quindi $\lambda = 0$ oppure $\lambda = 1$.
:::

::: solution exr:eig-transpose
1. $\lambda I - A^{\mathsf T} = (\lambda I - A)^{\mathsf T}$, e per la @prop:det-transpose le due matrici hanno lo stesso determinante.
2. $A^{\mathsf T} = \begin{bmatrix} 4 & 2 \\ 1 & 3 \end{bmatrix}$. Per 5: $A^{\mathsf T} - 5I = \begin{bmatrix} -1 & 2 \\ 1 & -2 \end{bmatrix}$ dà $(2, 1)$. Per 2: $A^{\mathsf T} - 2I = \begin{bmatrix} 2 & 2 \\ 1 & 1 \end{bmatrix}$ dà $(1, -1)$. Gli autovalori sono gli stessi di $A$, ma gli autovettori no.
3. $(2, 1) \cdot (1, -2) = 0$. In generale, sia $A^{\mathsf T}\mathbf{w} = 5\mathbf{w}$ e $A\mathbf{v} = 2\mathbf{v}$. Allora $5\,\mathbf{w} \cdot \mathbf{v} = (A^{\mathsf T}\mathbf{w}) \cdot \mathbf{v} = \mathbf{w} \cdot A\mathbf{v} = 2\,\mathbf{w} \cdot \mathbf{v}$, quindi $\mathbf{w} \cdot \mathbf{v} = 0$.
:::

::: solution exr:eig-nilpotent
1. Se $N\mathbf{v} = \lambda\mathbf{v}$ con $\mathbf{v} \neq \mathbf{0}$, allora $\mathbf{0} = N^k\mathbf{v} = \lambda^k\mathbf{v}$, quindi $\lambda = 0$. E 0 è un autovalore, poiché $(\det N)^k = \det N^k = 0$ rende $N$ singolare (@prop:eig-zero-singular).
2. Se $N = PDP^{-1}$, gli elementi diagonali di $D$ sono autovalori di $N$, quindi $D = 0$ per il punto 1, e $N = P0P^{-1} = 0$.
3. $N$ è triangolare con zeri sulla diagonale, quindi $p_N(\lambda) = \lambda^3$. Allora $N^2 = \begin{bmatrix} 0 & 0 & 3 \\ 0 & 0 & 0 \\ 0 & 0 & 0 \end{bmatrix}$ e $N^3 = N^2N = 0$.
:::

::: solution exr:eig-projection
1. $\mathbf{x} = P\mathbf{x} + (\mathbf{x} - P\mathbf{x})$ è evidente. Inoltre $P(P\mathbf{x}) = P^2\mathbf{x} = P\mathbf{x}$, e $P(\mathbf{x} - P\mathbf{x}) = P\mathbf{x} - P^2\mathbf{x} = \mathbf{0}$.
2. Per il punto 1, gli autospazi $E_1$ e $E_0$ generano insieme $\mathbb{R}^n$ (se uno di essi è $\{\mathbf{0}\}$, l'altro è tutto $\mathbb{R}^n$). Le loro basi si combinano in una lista linearmente indipendente per la @prop:eig-union-independent, quindi danno una base di $\mathbb{R}^n$, e $P$ è diagonalizzabile. Allora $\operatorname{tr} P$ è la somma degli autovalori, che è $\dim E_1$. Ogni $P\mathbf{x}$ sta in $E_1$, e ogni $\mathbf{y}$ in $E_1$ è $P\mathbf{y}$, quindi $E_1$ è lo spazio delle colonne di $P$, e $\dim E_1 = \operatorname{rank} P$.
3. La traccia è $\frac{4}{5} + \frac{1}{5} = 1$, e il rango è 1, poiché la seconda colonna è metà della prima.
:::

::: solution exr:eig-double-root
1. Per $a_k = r^k$: $p\,r^{k+1} + q\,r^k = r^k(2r^2 - r^2) = r^{k+2}$. Per $a_k = k\,r^k$: $p(k + 1)r^{k+1} + qk\,r^k = r^{k+2}(2k + 2 - k) = (k + 2)r^{k+2}$.
2. Per il punto 1 e la linearità, $(c_1 + c_2 k)r^k$ è soluzione per ogni $c_1, c_2$. Dati $a_0$ e $a_1$, scegli $c_1 = a_0$ e $c_2 = a_1/r - a_0$, in modo che i primi due termini coincidano. Una soluzione è determinata dai suoi primi due termini, per induzione su $k$, quindi coincide con $(c_1 + c_2 k)r^k$.
3. Qui $r = 2$, $c_1 = 0$ e $c_2 = \frac{1}{2}$, quindi $a_k = k\,2^{k-1}$, come nell'@ex:eig-repeated-root.
:::

::: solution exr:eig-two-state
1. $M(b, a) = ((1 - a)b + ab, ab + (1 - b)a) = (b, a)$, quindi $(b, a)$ è un autovettore per 1. $M(1, -1) = (1 - a - b, a - 1 + b) = (1 - a - b)(1, -1)$, quindi $(1, -1)$ è un autovettore per $1 - a - b$. Anche la somma dei due autovalori dà la traccia $2 - a - b$.
2. Poiché $0 < a + b < 2$, si ha $-1 < 1 - a - b < 1$. Scrivi $(1, 0) = \frac{1}{a + b}(b, a) + \frac{a}{a + b}(1, -1)$. Per la @prop:eig-recurrence, $M^k(1, 0) = \frac{1}{a + b}(b, a) + \frac{a}{a + b}(1 - a - b)^k(1, -1)$, che tende a $\frac{1}{a + b}(b, a)$.
3. Il limite è $\frac{1}{0.4}(0.3, 0.1) = (0.75, 0.25)$.
:::

::: solution exr:eig-defective-family
La matrice è triangolare, quindi $p_A(t) = (t - 1)^2(t - 2)$. L'autovalore 2 ha entrambe le molteplicità uguali a 1. Per l'autovalore 1, la molteplicità algebrica è 2, e $A - I = \begin{bmatrix} 0 & a & b \\ 0 & 0 & c \\ 0 & 0 & 1 \end{bmatrix}$. Se $a = 0$, le sue righe sono multipli di $(0, 0, 1)$, il rango è 1 e la molteplicità geometrica è 2. Se $a \neq 0$, le righe $(0, a, b)$ e $(0, 0, 1)$ sono indipendenti, il rango è 2 e la molteplicità geometrica è 1. Per il @cor:eig-diagonalizable-multiplicities, $A$ è diagonalizzabile esattamente quando $a = 0$, per ogni $b$ e $c$.
:::

::: solution exr:eig-commuting
1. Sia $A\mathbf{v} = \lambda\mathbf{v}$. Allora $A(B\mathbf{v}) = BA\mathbf{v} = \lambda B\mathbf{v}$, quindi $B\mathbf{v}$ sta in $E_\lambda(A)$.
2. Ogni autovalore di $A$ ha molteplicità algebrica 1, quindi per il @thm:multiplicity-bound ogni autospazio di $A$ è una retta. Se $\mathbf{v}$ è un autovettore di $A$, allora $B\mathbf{v}$ sta sulla retta di $\mathbf{v}$ per il punto 1, quindi $B\mathbf{v} = \mu\mathbf{v}$ per un numero $\mu$. Poiché $\mathbf{v} \neq \mathbf{0}$, è un autovettore di $B$, eventualmente con $\mu = 0$.
3. Sia $P$ una matrice che ha come colonne una base di autovettori di $A$. Per il punto 2 sono anche autovettori di $B$, quindi per il @thm:diagonalizable-criterion sia $P^{-1}AP$ sia $P^{-1}BP$ sono diagonali.
:::

::: hint exr:eig-shifted-power
1. Da $\mathbf{x}_0 = \frac{1}{2}(1, 1) + \frac{1}{2}(1, -1)$, il vettore $\mathbf{x}_k$ è un multiplo di $(1 + 0.9^k, 1 - 0.9^k)$ e l'errore è $2 \cdot 0.9^k/(1 + 0.9^k)$. Scende sotto $10^{-8}$ dopo 182 passi.
2. Gli autovalori di $G - 0.85I$ sono 0.15 e 0.05, con rapporto $1/3$, e gli autovettori non cambiano. L'errore è circa $2 \cdot 3^{-k}$ e bastano 18 passi.
3. $G - 0.95I = 0.05\begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$ ha autovalori $0.05$ e $-0.05$, di uguale modulo. Le iterazioni alternano tra $(1, 0)$ e $(0, 1)$, come nell'@ex:eig-power-fail.
:::

::: solution exr:eig-cayley-hamilton
1. Per $A = \begin{bmatrix} a & b \\ c & d \end{bmatrix}$, $A^2 = \begin{bmatrix} a^2 + bc & ab + bd \\ ac + cd & bc + d^2 \end{bmatrix}$ e $(a + d)A = \begin{bmatrix} a^2 + ad & ab + bd \\ ac + cd & ad + d^2 \end{bmatrix}$. La differenza è $(bc - ad)I = -(\det A)I$.
2. Il punto 1 dà $A\big((\operatorname{tr} A)I - A\big) = (\det A)I$, quindi $A^{-1} = \frac{1}{\det A}\big((\operatorname{tr} A)I - A\big)$. Per $A = \begin{bmatrix} 4 & 1 \\ 2 & 3 \end{bmatrix}$ si ottiene $\frac{1}{10}\begin{bmatrix} 3 & -1 \\ -2 & 4 \end{bmatrix}$, e il prodotto con $A$ dà $I$.
3. Sia $A = PDP^{-1}$. Allora $A^j = PD^jP^{-1}$, quindi $p_A(A) = P\,p_A(D)\,P^{-1}$. La matrice $p_A(D)$ è diagonale con elementi $p_A(d_i)$, che sono 0 perché ogni $d_i$ è un autovalore. Quindi $p_A(A) = 0$. L'enunciato vale per tutte le matrici quadrate. È il teorema di Cayley-Hamilton, e le note di questo capitolo ne raccontano la storia.
:::

::: hint exr:eig-gershgorin
1. La riga $i$ dà $(\lambda - a_{ii})v_i = \sum_{j \neq i} a_{ij}v_j$. Prendi i moduli, usa $|v_j| \le |v_i|$ e dividi per $|v_i| > 0$.
2. I dischi hanno centri 10, 5 e 1 e raggi 1, 2 e 1. Sulla retta reale coprono $[9, 11]$, $[3, 7]$ e $[0, 2]$, e non si intersecano. Gli autovalori calcolati sono circa $10.197$, $5.045$ e $0.758$, uno in ogni disco. Nota che il terzo disco tocca 0, quindi i dischi da soli non dimostrano che la matrice è invertibile.
3. Se $|a_{ii}| > R_i$ per ogni $i$, allora 0 non appartiene a nessun disco, quindi 0 non è un autovalore. Usa la @prop:eig-zero-singular.
:::

::: hint exr:eig-ab-ba
1. Moltiplica: entrambi i membri valgono $\begin{bmatrix} AB & ABA \\ B & BA \end{bmatrix}$.
2. La matrice $S = \begin{bmatrix} I_m & A \\ 0 & I_n \end{bmatrix}$ ha inversa $\begin{bmatrix} I_m & -A \\ 0 & I_n \end{bmatrix}$, quindi le due matrici a blocchi sono simili. La prima è triangolare a blocchi inferiore con blocchi diagonali $AB$ e $0_n$, quindi il suo polinomio caratteristico è $t^n p_{AB}(t)$; prendi la trasposta per usare l'@exr:block-triangular. La seconda dà $t^m p_{BA}(t)$.
3. Prendi $m = 1$, $A = \mathbf{w}^{\mathsf T}$ e $B = \mathbf{u}$. Allora $AB = \mathbf{w} \cdot \mathbf{u}$ è $1 \times 1$ e $BA = \mathbf{u}\mathbf{w}^{\mathsf T}$, quindi $p_{\mathbf{u}\mathbf{w}^{\mathsf T}}(t) = t^{n-1}(t - \mathbf{w} \cdot \mathbf{u})$. Poiché $p_{I + M}(t) = \det((t - 1)I - M) = p_M(t - 1)$, gli autovalori di $I + \mathbf{u}\mathbf{w}^{\mathsf T}$ sono quei numeri più 1, con le stesse molteplicità, quindi per il @thm:trace-det-eigenvalues il determinante è $1^{n-1}(1 + \mathbf{w} \cdot \mathbf{u})$.
:::
