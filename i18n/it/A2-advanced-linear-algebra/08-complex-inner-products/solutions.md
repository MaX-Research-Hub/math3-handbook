---
title: Soluzioni
source: content/A2-advanced-linear-algebra/08-complex-inner-products/solutions.md
source_hash: "8ceba457"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:cip-first-slot
Uno scalare esce coniugato dal primo argomento, quindi $\langle iu, v \rangle = \overline{i}(2 + i) = -i(2 + i) = 1 - 2i$. Dal secondo argomento esce invariato: $\langle u, iv \rangle = i(2 + i) = -1 + 2i$. Per la simmetria hermitiana $\langle v, u \rangle = 2 - i$.
:::

::: answer chk:cip-coordinates
$\langle e_1, v \rangle = \frac{1}{\sqrt2}(\overline{1} \cdot 1 + \overline{i} \cdot 0) = \frac{1}{\sqrt2}$, e nello stesso modo $\langle e_2, v \rangle = \frac{1}{\sqrt2}$.
:::

::: answer chk:cip-riesz-c3
Per il @thm:cip-riesz con la base canonica, $u = (\overline{2}, \overline{0}, \overline{-i}) = (2, 0, i)$.
:::

::: answer chk:cip-adjoint-scalar
Per l'@eq:cip-adjoint-rules, $(3iI)^* = \overline{3i}\,I^* = -3iI$. In generale $(cI)^* = \overline{c}\,I$, quindi $(cI)^* = cI$ esattamente quando $c$ è reale.
:::

::: answer chk:cip-unitary
Sì. Le colonne sono $(1, i)/\sqrt2$ e $(i, 1)/\sqrt2$. Ognuna ha lunghezza 1 e il loro prodotto scalare è $\frac12(i - i) = 0$. Gli autovalori sono $(1 \pm i)/\sqrt2 = e^{\pm i\pi/4}$, sulla circonferenza goniometrica.
:::

::: answer chk:cip-self-adjoint
Solo la seconda. Nella prima, gli elementi simmetrici rispetto alla diagonale sono $i$ e $i$, che non sono coniugati. Nella terza, l'elemento diagonale $i$ non è reale.
:::

::: answer chk:cip-dft-constant
Il vettore costante è $\sqrt N\,f_0$, quindi le sue coordinate nella base di Fourier sono $X = (\sqrt N, 0, \dots, 0)$. Un segnale costante contiene solo l'onda di frequenza 0. Come verifica, $\lVert X \rVert^2 = N = \lVert x \rVert^2$.
:::

## Esercizi

::: solution exr:cip-inner-c2
1. $\langle z, w \rangle = (2 + i)(1 + i) + (-3i) \cdot 1 = (1 + 3i) - 3i = 1$, e $\langle w, z \rangle = \overline{1} = 1$. Inoltre $\lVert z \rVert^2 = 5 + 9 = 14$ e $\lVert w \rVert^2 = 2 + 1 = 3$. Cauchy-Schwarz dà $1 \le \sqrt{14}\sqrt3 = \sqrt{42} \approx 6.48$.
2. $\langle iz, w \rangle = \overline{i}\langle z, w \rangle = -i$ e $\langle z, iw \rangle = i\langle z, w \rangle = i$. I due differiscono, benché $iz$ e $iw$ contengano lo stesso scalare.
:::

::: solution exr:cip-conjugate-transpose
$$ A^* = \begin{pmatrix} 1 & 3 \\ -2i & 1 + i \\ 0 & -i \end{pmatrix}, \qquad AA^* = \begin{pmatrix} 5 & 1 + 2i \\ 1 - 2i & 12 \end{pmatrix} . $$
Gli elementi diagonali sono reali e gli elementi simmetrici rispetto alla diagonale sono coniugati, quindi $AA^*$ è hermitiana.
:::

::: solution exr:cip-unitary-check
1. Unitaria. Ogni colonna ha lunghezza al quadrato $\frac14(2 + 2) = 1$, e il prodotto scalare tra le colonne è $\frac14\left((1 - i)^2 + (1 + i)^2\right) = 0$.
2. Unitaria. Le colonne $(0, i)$ e $(i, 0)$ sono versori con prodotto scalare 0.
3. Unitaria. Le colonne $(1, i)/\sqrt2$ e $(1, -i)/\sqrt2$ hanno prodotto scalare $\frac12(1 - 1) = 0$.
4. Non unitaria. La seconda colonna $(1, 1)$ ha lunghezza $\sqrt2$.

La matrice della parte 2 ha polinomio caratteristico $\lambda^2 - i^2 = \lambda^2 + 1$, quindi i suoi autovalori sono $i$ e $-i$, entrambi di modulo 1.
:::

::: solution exr:cip-orthonormal-coords
Ogni vettore ha lunghezza 1, e $\langle e_1, e_2 \rangle = \frac12(i - i) = 0$. Le coordinate sono
$$ \langle e_1, v \rangle = \tfrac{1}{\sqrt2}\left(3 - i(1 + i)\right) = \tfrac{4 - i}{\sqrt2}, \qquad \langle e_2, v \rangle = \tfrac{1}{\sqrt2}\left(-3i + 1 + i\right) = \tfrac{1 - 2i}{\sqrt2} . $$
Parseval: $\frac{17}{2} + \frac52 = 11 = 9 + 2 = \lVert v \rVert^2$.
:::

::: solution exr:cip-adjoint-poly
1. $\lVert e_1 \rVert^2 = 1$, $\lVert e_2 \rVert^2 = 3\int_0^1 (2x - 1)^2\,dx = 3 \cdot \frac13 = 1$, e $\langle e_1, e_2 \rangle = \sqrt3\int_0^1 (2x - 1)\,dx = 0$.
2. $De_1 = 0$ e $De_2 = 2\sqrt3 = 2\sqrt3\,e_1$. Quindi $D$ ha matrice $\begin{pmatrix} 0 & 2\sqrt3 \\ 0 & 0 \end{pmatrix}$, e $D^*$ ha la sua trasposta coniugata $\begin{pmatrix} 0 & 0 \\ 2\sqrt3 & 0 \end{pmatrix}$. Quindi $D^*1 = 2\sqrt3\,e_2 = 12x - 6$.
3. Per $p = a + bx$, $\langle 1, Dp \rangle = \int_0^1 b\,dx = b$, e $\langle 12x - 6, p \rangle = \int_0^1 (12x - 6)(a + bx)\,dx = 6a + 4b - 6a - 3b = b$.
4. L'integrazione per parti lascia il termine $\overline{p(1)}q(1) - \overline{p(0)}q(0)$, che è 0 per funzioni periodiche ma non qui. Infatti $-D1 = 0$ mentre $D^*1 \neq 0$.
:::

::: solution exr:cip-hermitian-skew
1. Per l'@eq:cip-adjoint-rules, $(A^*A)^* = A^*(A^*)^* = A^*A$, e nello stesso modo $(AA^*)^* = AA^*$. Inoltre $(A - A^*)^* = A^* - A = -(A - A^*)$.
2. $T^* = \begin{pmatrix} -i & 0 \\ 2 & 1 \end{pmatrix}$, quindi $A = \frac12(T + T^*) = \begin{pmatrix} 0 & 1 \\ 1 & 1 \end{pmatrix}$ e $B = \frac{1}{2i}(T - T^*) = \begin{pmatrix} 1 & -i \\ i & 0 \end{pmatrix}$. Verifica: $A + iB = \begin{pmatrix} i & 2 \\ 0 & 1 \end{pmatrix}$.
3. $A^* = -A$ dà $\overline{a_{kk}} = -a_{kk}$, quindi $2\operatorname{Re} a_{kk} = a_{kk} + \overline{a_{kk}} = 0$.
:::

::: solution exr:cip-dft-four
Per $N = 4$ la base di Fourier è $f_0 = \frac12(1, 1, 1, 1)$, $f_1 = \frac12(1, i, -1, -i)$, $f_2 = \frac12(1, -1, 1, -1)$ e $f_3 = \frac12(1, -i, -1, i)$.

1. $X = \frac12(1, 1, 1, 1)$. Ogni $f_k$ ha primo elemento $\frac12$, quindi il vettore contiene ogni onda equamente.
2. $X_k = \frac12(-i)^k$, quindi $X = \frac12(1, -i, -1, i)$. Uno spostamento del segnale di un passo moltiplica $X_k$ per $\omega^{-k} = (-i)^k$.
3. Il vettore è $2f_2$, quindi $X = (0, 0, 2, 0)$.
4. Il vettore è $2f_1$, quindi $X = (0, 2, 0, 0)$.

In ogni caso $\lVert X \rVert = \lVert x \rVert$. La funzione `DFT` del pacchetto `fourier` dà gli stessi numeri.
:::

::: solution exr:cip-riesz-functional
1. $u = (1, 1 - i, i)$, i coniugati dei coefficienti. Per Cauchy-Schwarz $|\varphi(z)| = |\langle u, z \rangle| \le \lVert u \rVert = \sqrt{1 + 2 + 1} = 2$ per $z$ unitario, con uguaglianza per $z = u/2$.
2. Le condizioni sono $\langle u, 1 \rangle = 1$ e $\langle u, x \rangle = 1$. Per $u = a + bx$ si scrivono $a + \frac{b}{2} = 1$ e $\frac{a}{2} + \frac{b}{3} = 1$, quindi $a = -2$, $b = 6$, e $u = 6x - 2$. Il cambiamento $t = 1 - x$ trasforma $p(1)$ in $q(0)$ con $q(x) = p(1 - x)$, e trasforma $4 - 6x$ in $4 - 6(1 - t) = 6t - 2$.
:::

::: solution exr:cip-gram-schmidt-c3
$q_1 = (1, 0, i)/\sqrt2$. Poi $r_{12} = \langle q_1, a_2 \rangle = i/\sqrt2$ e $w_2 = a_2 - r_{12}q_1 = (\frac{i}{2}, 1, \frac12)$, di lunghezza $\sqrt{3/2}$, quindi $q_2 = (i, 2, 1)/\sqrt6$. Inoltre $r_{13} = \langle q_1, a_3 \rangle = -i/\sqrt2$ e $r_{23} = \langle q_2, a_3 \rangle = 1/\sqrt6$, quindi $w_3 = (0, 0, 1) + \frac{i}{2}(1, 0, i) - \frac16(i, 2, 1) = \frac13(i, -1, 1)$, di lunghezza $1/\sqrt3$, e $q_3 = (i, -1, 1)/\sqrt3$. Dunque
$$ Q = \begin{pmatrix} 1/\sqrt2 & i/\sqrt6 & i/\sqrt3 \\ 0 & 2/\sqrt6 & -1/\sqrt3 \\ i/\sqrt2 & 1/\sqrt6 & 1/\sqrt3 \end{pmatrix}, \qquad R = \begin{pmatrix} \sqrt2 & i/\sqrt2 & -i/\sqrt2 \\ 0 & \sqrt{3/2} & 1/\sqrt6 \\ 0 & 0 & 1/\sqrt3 \end{pmatrix} . $$
:::

::: solution exr:cip-parallelogram
1. Per l'@eq:cip-expand, $\lVert u \pm v \rVert^2 = \lVert u \rVert^2 \pm 2\operatorname{Re}\langle u, v \rangle + \lVert v \rVert^2$. Basta sommare le due uguaglianze.
2. $\lVert u + v \rVert_\infty = \lVert u - v \rVert_\infty = 1$, quindi il membro di sinistra è 2, mentre quello di destra è $2 + 2 = 4$. Per la parte 1, nessun prodotto scalare hermitiano dà questa lunghezza.
:::

::: hint exr:cip-polarization-real
1. Sviluppa $\lVert u \pm v \rVert^2 = \lVert u \rVert^2 \pm 2\langle u, v \rangle + \lVert v \rVert^2$ e sottrai.
2. Su $\mathbb{C}$ la stessa sottrazione dà $4\operatorname{Re}\langle u, v \rangle$ per l'@eq:cip-expand. Inoltre $\langle iu, v \rangle = -i\langle u, v \rangle$, e $\operatorname{Re}(-ia) = \operatorname{Im} a$.
3. $\langle u, v \rangle = \operatorname{Re}\langle u, v \rangle + i\operatorname{Re}\langle iu, v \rangle$. Applica la parte 2 a entrambe le parti reali e confronta con i quattro termini della @prop:cip-polarization.
:::

::: hint exr:cip-kernel-range
1. Applica la prima equazione a $T^*$, con $(T^*)^* = T$: $\ker T = (\operatorname{range} T^*)^{\perp}$. Prendi i complementi ortogonali e usa $(U^{\perp})^{\perp} = U$ in dimensione finita.
2. $\ker T = \{0\}$ se e solo se $(\ker T)^{\perp} = V$.
3. Se $T^*Tv = 0$, allora $0 = \langle v, T^*Tv \rangle = \langle Tv, Tv \rangle$. Usa poi il teorema del rango per $T$ e per $T^*T$, che hanno lo stesso dominio.
:::

::: hint exr:cip-gram-psd
1. $G_{kj} = \langle v_k, v_j \rangle = \overline{\langle v_j, v_k \rangle}$.
2. $c^*Gc = \sum_{j,k} \overline{c_j}\,\langle v_j, v_k \rangle\,c_k = \langle \sum_j c_jv_j, \sum_k c_kv_k \rangle$ per le regole dei due argomenti.
3. Se $Gc = 0$, allora $c^*Gc = 0$, quindi $\sum c_jv_j = 0$. Se $\sum c_kv_k = 0$, allora $(Gc)_j = \langle v_j, \sum_k c_kv_k \rangle = 0$.
4. $\det G = \lVert v_1 \rVert^2\lVert v_2 \rVert^2 - |\langle v_1, v_2 \rangle|^2$.
:::

::: hint exr:cip-unitary-hermitian
1. Poiché $v - Pv$ è ortogonale a $U$, $\langle Pu, v \rangle = \langle Pu, Pv \rangle = \langle u, Pv \rangle$. Con $P^2 = P$, $U_P^*U_P = (2P - I)^2 = 4P - 4P + I = I$. L'applicazione $U_P$ fissa ogni vettore di $U$ e manda ogni vettore di $U^{\perp}$ nel suo opposto: è la riflessione rispetto a $U$.
2. $S^2 = S^*S = I$, e $Sv = \lambda v$ dà $\lambda^2 = 1$. Quindi $P^2 = \frac14(S^2 + 2S + I) = P$ e $P^* = P$, per cui $\langle Pu, v - Pv \rangle = \langle u, Pv - P^2v \rangle = 0$: il vettore $v - Pv$ è ortogonale all'immagine di $P$.
:::

::: hint exr:cip-convolution
1. In $\sqrt N\,Z_k = \sum_j \omega^{-jk}\sum_m x_my_{j-m}$, poni $l = j - m$ modulo $N$ e usa $\omega^{-jk} = \omega^{-mk}\omega^{-lk}$. La doppia somma si spezza in $\sqrt N X_k$ per $\sqrt N Y_k$.
2. $(Cf_k)_j = \frac{1}{\sqrt N}\sum_l c_l\,\omega^{(j - l)k} = \left(\sum_l c_l\omega^{-lk}\right) f_k(j)$. Quindi $f_k$ è un autovettore con autovalore $\sum_l c_l\omega^{-lk}$, che è $\sqrt N$ volte la trasformata di $c$ in $k$. In altre parole, $U^*CU$ è diagonale.
3. Confronta i due membri entro $10^{-12}$.
:::

::: hint exr:cip-numerical-range
Sia $M$ il sottospazio generato da $u$ e $v$, e sia $S$ l'applicazione $PT$ ristretta a $M$, con $P$ la proiezione ortogonale su $M$. Allora $W(S)$ è contenuta in $W(T)$ e contiene $\alpha$ e $\beta$, quindi basta trattare la dimensione 2. Scegli una base ortonormale di $M$ il cui primo vettore sia un autovettore di $S$. Allora $S$ ha matrice $\begin{pmatrix} \lambda_1 & c \\ 0 & \lambda_2 \end{pmatrix}$. Poiché $W(aS + bI) = aW(S) + b$, puoi portare $\lambda_1$ a 0 e $\lambda_2$ a 1, oppure a 0 quando $\lambda_1 = \lambda_2$. Per $x = (\cos t, e^{is}\sin t)$ calcola $\langle x, Sx \rangle$ e dimostra che i valori riempiono un'ellisse con fuochi $\lambda_1$ e $\lambda_2$ e semiasse minore $|c|$, come nella @fig:cip-cartesian. Un'ellisse piena è convessa. Questa è la via di Toeplitz [@toeplitz1918] e Hausdorff [@hausdorff1919].
:::

::: hint exr:cip-fft
1. Spezza $X_k = \frac{1}{\sqrt N}\sum_j \omega^{-jk}x_j$ nei termini con $j = 2m$ e $j = 2m + 1$. Usa $\omega^2 = e^{2\pi i/(N/2)}$, e $\omega^{-(k + N/2)} = -\omega^{-k}$, con $\sqrt{N} = \sqrt2\sqrt{N/2}$.
2. Se $M(N)$ conta le moltiplicazioni, allora $M(N) = 2M(N/2) + N/2$, quindi $M(2^p) = \frac{p}{2}2^p$.
3. Il pacchetto `fourier` esegue la suddivisione senza i fattori $1/\sqrt2$ e moltiplica per $1/\sqrt N$ una sola volta alla fine:

```go file=examples/A2/fourier/fourier.go region=fft
n := len(x)
if n == 1 {
    return []complex128{x[0]}
}
if n%2 != 0 {
    panic("fourier: FFT needs a power of 2")
}
even, odd := make([]complex128, n/2), make([]complex128, n/2)
for j := 0; j < n/2; j++ {
    even[j], odd[j] = x[2*j], x[2*j+1]
}
e, o := fft(even), fft(odd)
y := make([]complex128, n)
for k := 0; k < n/2; k++ {
    t := cmplx.Rect(1, -2*math.Pi*float64(k)/float64(n)) * o[k]
    y[k], y[k+n/2] = e[k]+t, e[k]-t
}
return y
```

Il rapporto $N^2$ contro $\frac12N\log_2 N$ prevede un guadagno vicino a 200 per $N = 1024$.
:::
