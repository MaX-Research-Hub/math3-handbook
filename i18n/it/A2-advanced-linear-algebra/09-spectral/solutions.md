---
title: Soluzioni
source: content/A2-advanced-linear-algebra/09-spectral/solutions.md
source_hash: "a1ee7e0f"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:spec-schur
L'unico autovalore è 0, con l'autovettore unitario $(0, 1)$. Poniamo $Q = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$. Allora $Q^*AQ = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}$, che è triangolare superiore.
:::

::: answer chk:spec-normal
Sì, è normale: $A^*A = AA^* = 2I$. Non è autoaggiunta, perché i due elementi fuori diagonale sono $i$ e $i$, che non sono coniugati.
:::

::: answer chk:spec-complex
Gli autovalori sono $i$ e $-i$, con gli autovettori unitari $(1, i)/\sqrt2$ e $(1, -i)/\sqrt2$. Quindi $U = \frac{1}{\sqrt2}\begin{pmatrix} 1 & 1 \\ i & -i \end{pmatrix}$ e $D = \operatorname{diag}(i, -i)$.
:::

::: answer chk:spec-real-normal
La forma normale reale è $\begin{pmatrix} 2 & 0 & 0 \\ 0 & 1 & -1 \\ 0 & 1 & 1 \end{pmatrix}$. La matrice non è di nessuno dei tre tipi. Non è simmetrica, perché $1 \pm i$ non è reale. Non è antisimmetrica, perché 2 non sta sull'asse immaginario. Non è ortogonale, perché $|1 + i| = \sqrt2 \neq 1$.
:::

::: answer chk:spec-commuting
Sì, perché la seconda matrice è $I$ più la prima. I vettori $(1, 1)/\sqrt2$ e $(1, -1)/\sqrt2$ sono autovettori comuni, per gli autovalori 2 e 3, e 0 e 1.
:::

::: answer chk:spec-positive
Solo la seconda e la terza. Gli autovalori sono $3$ e $-1$ per la prima, $1$ e $3$ per la seconda, $0$ e $2$ per la terza, e $0$ e $-1$ per la quarta.
:::

::: answer chk:spec-polar
$T^*T = \operatorname{diag}(4, 9)$, quindi $P = \operatorname{diag}(2, 3)$ e $U = TP^{-1} = \operatorname{diag}(-1, i)$.
:::

## Esercizi

::: solution exr:spec-normal-check
1. $A^{\mathsf T}A = AA^{\mathsf T} = 2I$, quindi $A$ è normale. Non è simmetrica e non è ortogonale perché le sue colonne hanno lunghezza $\sqrt2$. È $\sqrt2$ volte una rotazione di $-45$ gradi.
2. È triangolare superiore e non diagonale, quindi non è normale per il @lem:spec-triangular-normal.
3. $A^* = -A$ e $A^*A = -A^2 = I$. Quindi $A$ è unitaria e normale, ma non autoaggiunta.
4. La diagonale è reale e gli elementi $1 + i$ e $1 - i$ sono coniugati, quindi $A$ è autoaggiunta e normale. La sua prima colonna ha lunghezza $\sqrt6$, quindi non è unitaria.
:::

::: solution exr:spec-schur-2
Il polinomio caratteristico è $\lambda^2 - 6\lambda + 9$, quindi 3 è l'unico autovalore, con autovettore $(1, 1)$. Poniamo $Q = \frac{1}{\sqrt2}\begin{pmatrix} 1 & 1 \\ 1 & -1 \end{pmatrix}$. Allora $Q^*AQ = \begin{pmatrix} 3 & -4 \\ 0 & 3 \end{pmatrix}$. Verifica: $\lVert A \rVert_F^2 = 1 + 4 + 4 + 25 = 34 = 9 + 9 + 16$. Il fattore triangolare non è diagonale, quindi $A$ non è normale per il @lem:spec-triangular-normal. Inoltre, una matrice normale con il solo autovalore 3 è $3I$.
:::

::: solution exr:spec-diagonalize
La matrice è autoaggiunta con autovalori 0 e 2 e autovettori unitari $u_1 = (1, i)/\sqrt2$ e $u_2 = (i, 1)/\sqrt2$. Quindi $U = \frac{1}{\sqrt2}\begin{pmatrix} 1 & i \\ i & 1 \end{pmatrix}$ e $D = \operatorname{diag}(0, 2)$. Le proiezioni sono $P_1 = u_1u_1^* = \frac12\begin{pmatrix} 1 & -i \\ i & 1 \end{pmatrix}$ e $P_2 = u_2u_2^* = \frac12\begin{pmatrix} 1 & i \\ -i & 1 \end{pmatrix}$, con $P_1 + P_2 = I$ e $A = 0P_1 + 2P_2$.
:::

::: solution exr:spec-sqrt-2
$P$ ha autovalore 16 su $(1, 1)$ e 4 su $(1, -1)$. Quindi $\sqrt P$ ha autovalori 4 e 2 sugli stessi vettori, e $\sqrt P = \begin{pmatrix} 3 & 1 \\ 1 & 3 \end{pmatrix}$. Una radice quadrata $R$ commuta con $P = R^2$, quindi manda ogni autospazio di $P$ in sé stesso. Entrambi gli autospazi sono rette, quindi $R$ ha autovalori $\pm4$ e $\pm2$ su di essi. Questo dà quattro radici quadrate, tutte autoaggiunte: $\pm\begin{pmatrix} 3 & 1 \\ 1 & 3 \end{pmatrix}$ e $\pm\begin{pmatrix} 1 & 3 \\ 3 & 1 \end{pmatrix}$.
:::

::: solution exr:spec-polar-2
$T^{\mathsf T}T = \operatorname{diag}(1, 4)$, quindi $P = \operatorname{diag}(1, 2)$ e $U = TP^{-1} = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$. Il fattore $P$ dilata il secondo asse del fattore 2, e $U$ ruota il piano di 90 gradi in senso antiorario. I valori singolari sono 2 e 1.
:::

::: solution exr:spec-normal-parts
1. $T^* = A - iB$. Allora $T^*T = A^2 + iAB - iBA + B^2$ e $TT^* = A^2 - iAB + iBA + B^2$. La differenza è $2i(AB - BA)$.
2. Ciò segue dalla parte 1.
3. $A$ e $B$ commutano, quindi il @thm:spec-commuting dà una base ortonormale $u_1, \dots, u_n$ con $Au_k = a_ku_k$ e $Bu_k = b_ku_k$. Allora $Tu_k = (a_k + ib_k)u_k$. La base diagonalizza $T$, quindi questi sono tutti gli autovalori di $T$.
:::

::: solution exr:spec-circulant
1. $(Sf_k)_j = f_k(j + 1) = \omega^{(j + 1)k}/\sqrt N = \omega^kf_k(j)$. L'indice $j + 1$ è preso modulo $N$, e questo è lecito perché $\omega^{Nk} = 1$.
2. $Cf_k = \sum_j c_jS^jf_k = \sum_j c_j\omega^{jk}f_k$.
3. $\hat c_k = 1 + 2i^k$, quindi gli autovalori sono $3$, $1 + 2i$, $-1$ e $1 - 2i$. Un programma che calcola $U^*CU$ produce $\operatorname{diag}(3, 1 + 2i, -1, 1 - 2i)$, con gli altri elementi sotto $10^{-15}$.
:::

::: solution exr:spec-positive-tests
1. $P + Q$ è autoaggiunta, e $\langle v, (P + Q)v \rangle = \langle v, Pv \rangle + \langle v, Qv \rangle \ge 0$.
2. $\langle v, Pv \rangle = \langle \sqrt Pv, \sqrt Pv \rangle = \lVert \sqrt Pv \rVert^2$. Se questo è 0, allora $\sqrt Pv = 0$, quindi $Pv = \sqrt P\sqrt Pv = 0$.
3. Per il @thm:spec-commuting esiste una base ortonormale $u_k$ con $Pu_k = p_ku_k$ e $Qu_k = q_ku_k$, dove $p_k$ e $q_k$ sono almeno 0. Allora $PQ$ è autoaggiunta con autovalori $p_kq_k \ge 0$, quindi è positiva per il @thm:spec-square-root.
4. Il prodotto è $\begin{pmatrix} 1 & 0 \\ 1 & 0 \end{pmatrix}$, che non è simmetrica.
:::

::: solution exr:spec-rotation-axis
1. Tutti gli autovalori di $Q$ stanno sulla circonferenza goniometrica, quindi la sua forma normale reale ha elementi $\pm1$ e blocchi di rotazione con $r = 1$. Ogni blocco ha determinante 1. Poiché 3 è dispari, c'è almeno un elemento $\pm1$. Con un solo blocco, l'elemento è $\det Q = 1$. Con tre elementi, il loro prodotto è 1, quindi uno di essi è 1. Quindi 1 è un autovalore. Il suo autovettore è l'asse, e sul piano ortogonale $Q$ agisce come un blocco di rotazione.
2. La traccia non cambia sotto $Q \mapsto O^{\mathsf T}QO$, quindi $\operatorname{tr} Q = 1 + 2\cos\theta$.
3. $\operatorname{tr} Q = 2$, quindi $\cos\theta = \frac12$ e $\theta = 60$ gradi. Ogni riga di $3Q$ ha somma 3, quindi $Q(1, 1, 1) = (1, 1, 1)$, e l'asse è la retta per $(1, 1, 1)$.
:::

::: solution exr:spec-skew
1. $T^*T = -T^2 = TT^*$. Se $Tv = \lambda v$ con $\lVert v \rVert = 1$, allora $\overline{\lambda} = \langle Tv, v \rangle = \langle v, T^*v \rangle = -\lambda$. Quindi $\lambda$ sta sull'asse immaginario.
2. Gli autovalori reali di $T$ sono 0 per la parte 1, e i suoi blocchi di rotazione hanno $a = 0$. Poiché $n$ è dispari, la forma normale reale ha almeno un elemento sulla diagonale fuori dai blocchi, e questo elemento è 0. Quindi $\det T = 0$.
3. Gli autovalori $1 - \lambda$ di $I - T$ non sono 0, quindi $I - T$ è invertibile. Poni $W = (I + T)(I - T)^{-1}$. I fattori sono polinomi in $T$, quindi commutano. Allora $W^* = (I + T)^{-1}(I - T)$, e $W^*W = (I + T)^{-1}(I - T)(I + T)(I - T)^{-1} = I$.
:::

::: solution exr:spec-newton-2
1. $T^{-1} = \begin{pmatrix} 0 & 1 \\ -\frac12 & 0 \end{pmatrix}$, quindi $X_0^{-*} = \begin{pmatrix} 0 & -\frac12 \\ 1 & 0 \end{pmatrix}$ e $X_1 = \begin{pmatrix} 0 & -\frac54 \\ 1 & 0 \end{pmatrix}$. Allo stesso modo $X_2 = \begin{pmatrix} 0 & -\frac{41}{40} \\ 1 & 0 \end{pmatrix}$.
2. L'inversa di $\begin{pmatrix} 0 & -s \\ 1 & 0 \end{pmatrix}$ è $\begin{pmatrix} 0 & 1 \\ -1/s & 0 \end{pmatrix}$, e la sua trasposta coniugata è $\begin{pmatrix} 0 & -1/s \\ 1 & 0 \end{pmatrix}$. La media dà la regola.
3. Sei passi. I valori $s_k - 1$ sono $0.25$, $0.025$, $3.0 \cdot 10^{-4}$, $4.6 \cdot 10^{-8}$ e $1.1 \cdot 10^{-15}$, e il sesto passo non cambia nulla. Il risultato è $U = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$ e $P = \operatorname{diag}(1, 2)$, come nell'@exr:spec-polar-2.
:::

::: hint exr:spec-normal-poly
1. $p(T)^* = \overline{p}(T^*)$, dove $\overline{p}$ ha i coefficienti coniugati. Poiché $T$ e $T^*$ commutano, commutano anche $p(T)$ e $\overline{p}(T^*)$.
2. Siano $\lambda_1, \dots, \lambda_m$ gli autovalori distinti. L'interpolazione di Lagrange dà $q$ con $q(\lambda_j) = \overline{\lambda_j}$. Allora $q(T) = \sum_j q(\lambda_j)P_j = \sum_j \overline{\lambda_j}P_j = T^*$, perché ogni $P_j$ è autoaggiunta.
3. Se $ST = TS$, allora $S$ commuta con $q(T) = T^*$.
:::

::: hint exr:spec-schur-inequality
Scrivi $A = QTQ^*$ con $T$ triangolare superiore. La norma di Frobenius non cambia per moltiplicazione per matrici unitarie, quindi l'@eq:spec-schur-norm dà la disuguaglianza. L'uguaglianza vale esattamente quando $T$ è diagonale. Se $T$ è diagonale, allora $A$ è normale. Se $A$ è normale, allora $T$ è normale e triangolare, quindi è diagonale per il @lem:spec-triangular-normal.
:::

::: hint exr:spec-polar-unique
1. $\sqrt{T^*T} = T$, e vanno bene sia $U = I$ sia $U = \operatorname{diag}(1, -1)$.
2. Applica il @thm:spec-polar a $T^*$, il che dà $T^* = V\sqrt{TT^*}$, e prendi le aggiunte.
3. Se $UP = PU$, allora $TT^* = UP^2U^* = P^2 = T^*T$. Viceversa, se $T$ è normale, allora $P^2 = UP^2U^*$. L'operatore $UPU^*$ è positivo e il suo quadrato è $UP^2U^*$, quindi $UPU^* = P$ per l'unicità nel @thm:spec-square-root.
:::

::: hint exr:spec-go-normal
1. $A = \operatorname{diag}(1, 2)$ e $B = \operatorname{diag}(1, 0)$, quindi $H = \operatorname{diag}(1 + c, 2)$. Ha un autovalore ripetuto quando $c = 1$.
2. Con $c = 1$ la matrice $QHQ^*$ è $2I$. Il metodo di Jacobi vede una matrice diagonale e restituisce $U = I$. Quindi i numeri $\langle u_k, T'u_k \rangle$ sono gli elementi diagonali di $T'$, non i suoi autovalori, e $U^*T'U$ non è diagonale. Per esempio, $Q = \frac{1}{\sqrt5}\begin{pmatrix} 1 & 2i \\ 2i & 1 \end{pmatrix}$ dà i valori sbagliati $1.8 + 0.2i$ e $1.2 + 0.8i$.
3. Per un $c$ fisso, prendi due autovalori con $a_k + cb_k = a_l + cb_l$. Per una matrice normale casuale gli autovalori soddisfano questa equazione con probabilità 0.
:::

::: hint exr:spec-numerical-range-normal
1. In una forma di Schur $Q^*TQ = \begin{pmatrix} \lambda_1 & c \\ 0 & \lambda_2 \end{pmatrix}$ la norma di Frobenius è uguale a quella di $T$.
2. L'ellisse è il segmento esattamente quando $c = 0$, e $c = 0$ esattamente quando $T$ è normale, per il @lem:spec-triangular-normal.
3. Entrambi i fuochi sono 0 e l'asse minore è 2, quindi $W(T)$ è il disco chiuso di raggio 1 centrato in 0. Questa è la via di Toeplitz [@toeplitz1918].
:::

::: hint exr:spec-newton-converges
1. $\frac12(s + 1/s) - 1 = (s^2 - 2s + 1)/(2s)$.
2. Scrivi $T = W\Sigma V^*$. Allora $X_k = W\Sigma_kV^*$ e $X_k - U = W(\Sigma_k - I)V^*$. Applica la parte 1 a ogni valore singolare, e usa $\lVert X_k^{-1} \rVert_2 = 1/\min s$.
3. Un $\sigma_n$ piccolo dà un primo passo vicino a $1/(2\sigma_n)$, e i passi successivi dimezzano soltanto i valori singolari grandi. Questo richiede circa $\log_2(1/\sigma_n)$ passi. Con $\mu_k$, i numeri $\mu_k\sigma_1$ e $\mu_k\sigma_n$ hanno prodotto 1, quindi dopo un passo raggiungono lo stesso valore. Higham mostra che il metodo riscalato richiede pochi passi [@higham1986].
:::
