---
title: Soluzioni
source: content/A2-advanced-linear-algebra/10-forms/solutions.md
source_hash: "9c36a3bd"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:form-bilinear
La matrice è $A = \begin{pmatrix} 0 & 1 \\ 1 & 3 \end{pmatrix}$. È simmetrica, quindi $B$ è simmetrica. Poiché $\det A = -1 \neq 0$, la forma è non degenere. Con $P = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$ la nuova matrice è $P^{\mathsf T}AP = \begin{pmatrix} 0 & 1 \\ 1 & 5 \end{pmatrix}$.
:::

::: answer chk:form-orthogonal-bases
La matrice è $\begin{pmatrix} 1 & 3 \\ 3 & 5 \end{pmatrix}$. Tieni $v_1 = (1, 0)$ e sostituisci $e_2$ con $v_2 = e_2 - 3e_1 = (-3, 1)$. Allora $Q(v_2) = 9 - 18 + 5 = -4$, e la matrice nella base $v_1$, $v_2$ è $\operatorname{diag}(1, -4)$. In altri termini, $Q = (x_1 + 3x_2)^2 - 4x_2^2$.
:::

::: answer chk:form-quadratic
La matrice è $\begin{pmatrix} 3 & -2 & 0 \\ -2 & 0 & \frac12 \\ 0 & \frac12 & 0 \end{pmatrix}$. Per l'@eq:form-polarization, $B(e_1, e_2) = \frac12(Q(e_1 + e_2) - Q(e_1) - Q(e_2)) = \frac12(-1 - 3 - 0) = -2$, l'elemento in riga 1 e colonna 2.
:::

::: answer chk:form-inertia
La matrice è $\begin{pmatrix} 1 & 2 & 0 \\ 2 & 1 & 0 \\ 0 & 0 & 2 \end{pmatrix}$. I pivot sono $1$, $1 - 4 = -3$ e $2$, quindi la segnatura è $(2, 1)$. Gli autovalori sono $3$, $-1$ e $2$, con gli stessi segni.
:::

::: answer chk:form-quadrics
La matrice di $3x^2 + 2xy + 3y^2$ è $\begin{pmatrix} 3 & 1 \\ 1 & 3 \end{pmatrix}$, con autovalori 4 e 2. La segnatura è $(2, 0)$, quindi la conica è un'ellisse. La forma $x^2 - y^2 - z^2$ ha segnatura $(1, 2)$. La sua negativa ha segnatura $(2, 1)$ e valore $-1$, quindi la superficie è un iperboloide a due falde.
:::

::: answer chk:form-alternating
La matrice ha $a_{13} = 1$, $a_{23} = 2$, gli opposti sotto la diagonale e zeri altrove. Prendi $e_1 = (1, 0, 0)$ e $f_1 = (0, 0, 1)$, poiché $B(e_1, f_1) = 1$. Il passo 5 dell'@alg:form-symplectic-basis sostituisce $(0, 1, 0)$ con $(0, 1, 0) - 2e_1 = (-2, 1, 0)$, e $B$ è nulla su questo vettore e su ogni vettore. Quindi $z_1 = (-2, 1, 0)$ genera il radicale e il rango è 2.
:::

::: answer chk:form-hermitian
Tieni $v_1 = (1, 0)$ con $H(v_1, v_1) = 1$. Per eliminare $a_{12} = 2i$, poni $v_2 = e_2 - 2ie_1 = (-2i, 1)$. Allora $H(v_1, v_2) = -2i + 2i = 0$ e $H(v_2, v_2) = -3$. La segnatura è $(1, 1)$. Gli autovalori 3 e $-1$ danno lo stesso risultato.
:::

## Esercizi

::: solution exr:form-matrix-change
La matrice è $A = \begin{pmatrix} 1 & 3 \\ 1 & 2 \end{pmatrix}$, e non è simmetrica. Con $P = \begin{pmatrix} 1 & 1 \\ 1 & -1 \end{pmatrix}$,
$$ P^{\mathsf T}AP = \begin{pmatrix} 7 & -3 \\ 1 & -1 \end{pmatrix} . $$
Per esempio $B(w_1, w_2) = 1 - 3 + 1 - 2 = -3$. Poiché $\det A = -1 \neq 0$, la forma è non degenere. Verifica: $\det P^{\mathsf T}AP = -4 = (\det P)^2\det A$. La parte simmetrica ha matrice $\frac12(A + A^{\mathsf T}) = \begin{pmatrix} 1 & 2 \\ 2 & 2 \end{pmatrix}$, e la parte alternante ha matrice $\frac12(A - A^{\mathsf T}) = \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}$. Quindi $B(x, y) = (x_1y_1 + 2x_1y_2 + 2x_2y_1 + 2x_2y_2) + (x_1y_2 - x_2y_1)$.
:::

::: solution exr:form-diagonalize
1. Il pivot $a_{11} = 1$ dà $v_2 = e_2 - e_1$ e lascia il blocco $\begin{pmatrix} 1 & 2 \\ 2 & 5 \end{pmatrix}$. Il prossimo pivot è 1, dà $v_3 = e_3 - 2v_2 = (2, -2, 1)$, e l'ultimo pivot è $5 - 4 = 1$. Quindi la base $(1, 0, 0)$, $(-1, 1, 0)$, $(2, -2, 1)$ è ortogonale, la matrice è $I$, e $Q = (x_1 + x_2)^2 + (x_2 + 2x_3)^2 + x_3^2$. La segnatura è $(3, 0)$.
2. La matrice ha diagonale nulla e $\frac12$ altrove. La correzione $v_1 = e_1 + e_2$ dà il pivot $Q(v_1) = 1$. L'eliminazione dà $v_2 = e_2 - \frac12v_1 = (-\frac12, \frac12, 0)$ con $Q(v_2) = -\frac14$, e $v_3 = e_3 - v_1 = (-1, -1, 1)$ con $Q(v_3) = 1 - 1 - 1 = -1$. Si verifica che $B(v_2, v_3) = 0$. La matrice diagonale è $\operatorname{diag}(1, -\frac14, -1)$, e la segnatura è $(1, 2)$.
:::

::: solution exr:form-classify
1. Il membro di sinistra è $(x - 2y)^2$, di segnatura $(1, 0)$. La curva è la coppia di rette parallele $x - 2y = 1$ e $x - 2y = -1$.
2. La matrice $\begin{pmatrix} 1 & 2 \\ 2 & 1 \end{pmatrix}$ ha determinante $-3$, quindi la segnatura è $(1, 1)$ e la curva è un'iperbole.
3. Il membro di sinistra è $(x + y)^2 + z^2$, di segnatura $(2, 0)$ con radicale generato da $(1, -1, 0)$. La superficie è un cilindro su un'ellisse, con asse lungo $(1, -1, 0)$.
4. Per l'@exr:form-diagonalize la segnatura è $(1, 2)$. La forma negativa ha segnatura $(2, 1)$ e valore $-1$, quindi la superficie è un iperboloide a due falde.
:::

::: solution exr:form-mixed-hessian
Per $f$ l'hessiana è $\begin{pmatrix} 2 & 3 \\ 3 & 2 \end{pmatrix}$, con determinante $-5$. La segnatura è $(1, 1)$, quindi l'origine è un punto di sella. Lungo la retta $y = -x$, $f = -x^2 < 0$. Per $g$ l'hessiana è $\begin{pmatrix} 2 & -1 \\ -1 & 2 \end{pmatrix}$, con pivot 2 e $\frac32$. La segnatura è $(2, 0)$, quindi l'origine è un minimo stretto. Gli elementi diagonali danno solo i valori della forma sui due assi, e il termine $3xy$ rende $f$ negativa tra l'uno e l'altro.
:::

::: solution exr:form-hermitian-2
Per la prima matrice il determinante è $2 - |1 + i|^2 = 0$ e la traccia è 3, quindi gli autovalori sono 3 e 0. La segnatura è $(1, 0)$, e la forma è degenere, con radicale generato da $(1 + i, -2)$. Per la seconda matrice il determinante è $-1$, quindi gli autovalori hanno segni opposti. Sono 1 e $-1$, la segnatura è $(1, 1)$, e la forma è non degenere.
:::

::: solution exr:form-perp-dim
Sia $n = \dim V$ e $k = \dim W$. Mandiamo ogni $v$ in $V$ nel funzionale lineare $w \mapsto B(w, v)$ su $W$. Questa applicazione $V \to W^*$ è suriettiva: l'applicazione $v \mapsto B(\cdot, v)$ da $V$ a $V^*$ è un isomorfismo perché $B$ è non degenere, e ogni funzionale lineare su $W$ si estende a $V$. Il suo nucleo è $W^\perp$, quindi $\dim W^\perp = n - k$. Ogni $w$ in $W$ ha $B(v, w) = \pm B(w, v) = 0$ per $v$ in $W^\perp$, quindi $W \subseteq (W^\perp)^\perp$. Entrambi hanno dimensione $n - (n - k) = k$, quindi sono uguali. Infine $W \cap W^\perp$ è il radicale di $B$ ristretta a $W$. Se è 0, il conteggio delle dimensioni dà $V = W \oplus W^\perp$, e se non è 0, la somma non è diretta.
:::

::: solution exr:form-quadratic-polynomial
Supponiamo che $Q$ sia una forma quadratica. Per la definizione di $B_Q$, $Q(u + v) = Q(u) + Q(v) + B_Q(u, v)$. Applichiamo questa formula a $u = x_1e_1$ e $v = x_2e_2 + \dots + x_ne_n$, e ripetiamo con $v$:
$$ Q(x) = \sum_i x_i^2Q(e_i) + \sum_{i < j} x_ix_jB_Q(e_i, e_j) . $$
Quindi $c_{ii} = Q(e_i)$ e $c_{ij} = B_Q(e_i, e_j)$ per $i < j$. Non appare nessuna divisione, quindi questo funziona in caratteristica 2. Viceversa, un polinomio $Q$ di questa forma soddisfa $Q(ax) = a^2Q(x)$, e $Q(x + y) - Q(x) - Q(y) = \sum_{i \le j} c_{ij}(x_iy_j + y_ix_j)$, che è bilineare.
:::

::: solution exr:form-two-squares
Se $a^2 = b^2$, allora $(a - b)(a + b) = 0$, quindi $b = \pm a$. Per $a \neq 0$ i numeri $a$ e $-a$ sono distinti, perché $p$ è dispari. Quindi i $p - 1$ numeri non nulli danno $(p - 1)/2$ quadrati non nulli, e con 0 ci sono $(p + 1)/2$ quadrati. L'insieme $\{a^2\}$ e l'insieme $\{c - b^2\}$ hanno ciascuno $(p + 1)/2$ elementi di $\mathbb{F}_p$. Insieme hanno $p + 1 > p$ elementi, quindi si intersecano: $a^2 = c - b^2$ per opportuni $a$ e $b$. In $\mathbb{F}_2$ è vero anch'esso, perché $0 = 0^2 + 0^2$ e $1 = 1^2 + 0^2$.
:::

::: solution exr:form-jacobi-minors
Supponiamo che i primi $k - 1$ passi non abbiano richiesto correzioni. Hanno aggiunto multipli di righe precedenti a righe successive, e lo stesso per le colonne. Passi di questo tipo preservano ogni minore principale di guida, e hanno trasformato il blocco in alto a sinistra $k \times k$ nella matrice diagonale $\operatorname{diag}(d_1, \dots, d_k)$. Quindi $D_k = d_1 \cdots d_k$, e $d_k = D_k/D_{k-1} \neq 0$. Quindi nemmeno il passo $k$ richiede correzioni. Ora $d_k < 0$ esattamente quando $D_k$ e $D_{k-1}$ hanno segni opposti, quindi $n_-$ è il numero di cambi di segno. Per l'esempio, $D_1 = 2$, $D_2 = -3$ e $D_3 = -11$. La successione $1, 2, -3, -11$ ha un cambio di segno, e i pivot sono $2$, $-\frac32$ e $\frac{11}{3}$. La segnatura è $(2, 1)$.
:::

::: solution exr:form-parabola
Qui $A = \begin{pmatrix} 1 & -1 \\ -1 & 1 \end{pmatrix}$, $b = (-1, -1)$ e $c = 0$. Il sistema $Ax_0 = -b$ dà $x_0 - y_0 = 1$ e $-x_0 + y_0 = 1$, che non hanno soluzione comune. Nelle nuove coordinate $(x - y)^2 = 2u^2$ e $-2x - 2y = -2\sqrt2\,v$, quindi l'equazione è $v = u^2/\sqrt2$, una parabola. In generale, ruotiamo gli assi con il @thm:spectral-real in modo che $A = \operatorname{diag}(\lambda, 0)$ con $\lambda > 0$. L'equazione è $\lambda x^2 + 2b_1x + 2b_2y + c = 0$. Un centro esiste esattamente quando $b_2 = 0$, quindi qui $b_2 \neq 0$. Completando il quadrato si ottiene $\lambda(x + b_1/\lambda)^2 = -2b_2y + c'$, che è una parabola.
:::

::: solution exr:form-symplectic-4
Poiché $B(e_1, e_2) = 1$, la prima coppia è $e_1 = (1, 0, 0, 0)$, $f_1 = (0, 1, 0, 0)$. Il passo 5 dà $v_3 + e_1 = (1, 0, 1, 0)$ e $v_4 - f_1 = (0, -1, 0, 1)$, e $B$ di questi due è 2. Su $\mathbb{Q}$ la seconda coppia è $e_2 = (1, 0, 1, 0)$ e $f_2 = (0, -\frac12, 0, \frac12)$, e il rango è 4. Su $\mathbb{F}_2$ il numero 2 è 0, quindi i due vettori $(1, 0, 1, 0)$ e $(0, 1, 0, 1)$ generano il radicale, e il rango è 2. Il Pfaffiano è $a_{12}a_{34} - a_{13}a_{24} + a_{14}a_{23} = 1 - 0 + 1 = 2$, e $\det A = 4$. Il rango è 4 esattamente quando $\det A \neq 0$ nel campo, e $4 = 0$ in $\mathbb{F}_2$. In Go, `SymplecticBasis(field.Q{}, a)` restituisce $m = 2$, e la stessa chiamata con il campo `field.NewFp(2)` restituisce $m = 1$.
:::

::: solution exr:form-count-conic
Il programma scorre tutte le $p^2$ coppie. Il primo conteggio è $p + 1$ per $p = 3, 7, 11, 19, \dots$ e $p - 1$ per $p = 5, 13, 17, 29, \dots$, il che è $p - (-1)^{(p-1)/2}$. Il secondo conteggio è 1 quando $p$ dà resto 3 nella divisione per 4, e $2p - 1$ quando dà resto 1. Nel secondo caso $-1 = s^2$, e $x^2 + y^2 = (x - sy)(x + sy)$ è nulla su due rette per 0, che condividono un punto. Una retta per $(-1, 0)$ con pendenza $t$ interseca la curva in un altro punto, tranne quando $1 + t^2 = 0$. Quindi la curva ha un punto per ciascuna delle $p$ pendenze, più $(-1, 0)$ stesso, meno un punto per ogni pendenza isotropa.
:::

::: hint exr:form-signature-stable
Sia $(p, q)$ la segnatura di $A$, con $p + q = n$. Prendi un sottospazio $U$ di dimensione $p$ su cui $x^{\mathsf T}Ax > 0$, e sia $m > 0$ il valore minimo di $x^{\mathsf T}Ax$ sui versori di $U$. Per $\lVert A' - A \rVert < m$, la forma di $A'$ è ancora positiva su $U$. Fai lo stesso per $q$, e usa $n'_+ + n'_- \le n$. Per l'esempio, confronta $\operatorname{diag}(1, \varepsilon)$ e $\operatorname{diag}(1, -\varepsilon)$ vicino a $\operatorname{diag}(1, 0)$.
:::

::: hint exr:form-odd-skew
Confronta $\det A$, $\det A^{\mathsf T}$ e $\det(-A) = (-1)^n\det A$, e dividi per 2. Su $\mathbb{F}_2$ considera la matrice $(1)$ di ordine 1. Una matrice alternante ha rango pari, e un numero pari è minore di un $n$ dispari.
:::

::: hint exr:form-trace-signature
Scomponi $X = S + K$ in una parte simmetrica e una antisimmetrica. Dimostra che $\operatorname{tr}(SK) = 0$, che $\operatorname{tr}(S^2) = \sum_{i,j} s_{ij}^2$, e che $\operatorname{tr}(K^2) = -\sum_{i,j} k_{ij}^2$. Poi conta le dimensioni delle due parti. La forma $\operatorname{tr}(X^{\mathsf T}Y) = \sum_{i,j} x_{ij}y_{ij}$ è definita positiva.
:::

::: hint exr:form-hermitian-real-part
Prendi una base $v_1, \dots, v_n$ come nel @thm:form-hermitian-inertia. Dimostra che $v_1, iv_1, \dots, v_n, iv_n$ è una base reale ortogonale rispetto a $S$, con $S(iv_k, iv_k) = S(v_k, v_k) = H(v_k, v_k)$. Per $\omega$ usa $\omega(u, v) = S(iu, v)$: un vettore nel radicale di $\omega$ sta nel radicale di $S$.
:::

::: hint exr:form-witt-cancellation
Per una base ortogonale di $Q$ basta cancellare una forma $ax^2$ di dimensione 1 con $a \neq 0$. Allora lo spazio intero ha una forma $\Phi$ e due vettori $u$ e $w$ con $\Phi(u) = \Phi(w) = a$, e $Q_1$ e $Q_2$ sono $\Phi$ su $u^\perp$ e su $w^\perp$. Poiché $\Phi(u + w) + \Phi(u - w) = 4a \neq 0$, uno dei due non è 0. Dimostra che $s_{u-w}$ manda $u$ in $w$ nel primo caso, e $s_ws_{u+w}$ lo fa nel secondo. L'applicazione preserva $\Phi$, quindi manda $u^\perp$ in $w^\perp$.
:::

::: hint exr:form-finite-field
Ripeti il conteggio dell'@exr:form-two-squares nel campo con $q$ elementi per dimostrare che $ax^2 + by^2 = c$ ha una soluzione per ogni $a$ e $b$ non nulli. Quindi una forma non degenere di rango almeno 2 prende il valore 1. Separa la retta di un vettore $v$ con $Q(v) = 1$ e usa l'induzione, per arrivare a $x_1^2 + \dots + x_{n-1}^2 + dx_n^2$. La classe di $d$ modulo i quadrati non nulli è quella del determinante, e ci sono due classi di questo tipo.
:::
