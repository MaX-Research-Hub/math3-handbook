---
title: Esercizi
source: content/A2-advanced-linear-algebra/08-complex-inner-products/exercises.md
source_hash: "3514605b"
translator: agent
reviewed_by: ""
---

::: exercise exr:cip-inner-c2 {level=1}
Siano $z = (2 - i, 3i)$ e $w = (1 + i, 1)$ in $\mathbb{C}^2$.

1. Calcola $\langle z, w \rangle$, $\langle w, z \rangle$, $\lVert z \rVert$ e $\lVert w \rVert$, e verifica la disuguaglianza di Cauchy-Schwarz.
2. Calcola $\langle iz, w \rangle$ e $\langle z, iw \rangle$, e confronta con la parte 1.
:::

::: exercise exr:cip-conjugate-transpose {level=1}
Sia $A = \begin{pmatrix} 1 & 2i & 0 \\ 3 & 1 - i & i \end{pmatrix}$. Trova $A^*$, calcola $AA^*$, e verifica che $AA^*$ sia hermitiana.
:::

::: exercise exr:cip-unitary-check {level=1}
Quali di queste matrici sono unitarie? Usa il criterio 6 del @thm:cip-unitary-equivalent.

1. $\frac12\begin{pmatrix} 1 + i & 1 - i \\ 1 - i & 1 + i \end{pmatrix}$
2. $\begin{pmatrix} 0 & i \\ i & 0 \end{pmatrix}$
3. $\frac{1}{\sqrt2}\begin{pmatrix} 1 & 1 \\ i & -i \end{pmatrix}$
4. $\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$

Per la matrice della parte 2, trova gli autovalori e verifica che stanno sulla circonferenza goniometrica.
:::

::: exercise exr:cip-orthonormal-coords {level=1}
Mostra che $e_1 = (1, i)/\sqrt2$ e $e_2 = (i, 1)/\sqrt2$ formano una base ortonormale di $\mathbb{C}^2$. Trova le coordinate di $v = (3, 1 + i)$ con due prodotti scalari, verifica l'identità di Parseval (@eq:cip-parseval), e ricostruisci $v$ dalle sue coordinate.
:::

::: exercise exr:cip-adjoint-poly {level=2}
Sia $V$ lo spazio dei polinomi $a + bx$ a coefficienti complessi, con $\langle p, q \rangle = \int_0^1 \overline{p(x)}\,q(x)\,dx$, e sia $Dp = p'$.

1. Verifica che $e_1 = 1$ e $e_2 = \sqrt3\,(2x - 1)$ formano una base ortonormale di $V$.
2. Trova la matrice di $D$ in questa base, poi la matrice di $D^*$, e il polinomio $D^*1$.
3. Controlla la tua risposta: $\langle D^*1, p \rangle = \langle 1, Dp \rangle$ per ogni $p$ in $V$.
4. L'@ex:cip-derivative ha trovato $D^* = -D$ sui polinomi trigonometrici. Spiega perché qui non funziona.
:::

::: exercise exr:cip-hermitian-skew {level=2}
1. Mostra che $A^*A$ e $AA^*$ sono hermitiane per ogni matrice complessa $A$, e che $A - A^*$ è antihermitiana.
2. Trova la decomposizione cartesiana $T = A + iB$ di $T = \begin{pmatrix} i & 2 \\ 0 & 1 \end{pmatrix}$.
3. Mostra che gli elementi diagonali di una matrice antihermitiana stanno sull'asse immaginario.
:::

::: exercise exr:cip-dft-four {level=2 compute=true}
Trova la trasformata discreta di Fourier di ordine 4 di ogni vettore, e spiega ogni risposta con la base di Fourier $f_0, f_1, f_2, f_3$.

1. $(1, 0, 0, 0)$
2. $(0, 1, 0, 0)$
3. $(1, -1, 1, -1)$
4. $(1, i, -1, -i)$
:::

::: exercise exr:cip-riesz-functional {level=2}
1. Trova il vettore di Riesz $u$ del funzionale $\varphi(z) = z_1 + (1 + i)z_2 - iz_3$ su $\mathbb{C}^3$. Trova il valore massimo di $|\varphi(z)|$ sui versori $z$, e un versore in cui si ottiene.
2. Nello spazio dell'@exr:cip-adjoint-poly, trova il vettore di Riesz di $\varphi(p) = p(1)$. Mettilo in relazione con l'@ex:cip-riesz-poly mediante il cambio $x \mapsto 1 - x$.
:::

::: exercise exr:cip-gram-schmidt-c3 {level=2 compute=true}
Applica a mano l'@alg:cip-gram-schmidt a $a_1 = (1, 0, i)$, $a_2 = (i, 1, 0)$ e $a_3 = (0, 0, 1)$. Scrivi il risultato come $A = QR$, verifica $Q^*Q = I$, e controlla i tuoi numeri con la funzione `GramSchmidt` del pacchetto `cqr`.
:::

::: exercise exr:cip-parallelogram {level=2}
1. Dimostra la legge del parallelogramma $\lVert u + v \rVert^2 + \lVert u - v \rVert^2 = 2\lVert u \rVert^2 + 2\lVert v \rVert^2$ in uno spazio con prodotto scalare complesso.
2. Su $\mathbb{C}^2$ poni $\lVert z \rVert_\infty = \max(|z_1|, |z_2|)$. Mostra che la legge del parallelogramma non vale per $u = (1, 0)$ e $v = (0, 1)$. Spiega perché nessun prodotto scalare hermitiano ha $\lVert \cdot \rVert_\infty$ come sua lunghezza.
:::

::: exercise exr:cip-polarization-real {level=3 lean=true}
1. In uno spazio con prodotto scalare reale, dimostra $\langle u, v \rangle = \frac14\left(\lVert u + v \rVert^2 - \lVert u - v \rVert^2\right)$.
2. In uno spazio con prodotto scalare complesso, mostra che lo stesso membro di destra è uguale a $\operatorname{Re}\langle u, v \rangle$, e che $\operatorname{Im}\langle u, v \rangle = \operatorname{Re}\langle iu, v \rangle$.
3. Usa la parte 2 per dare una seconda dimostrazione della @prop:cip-polarization.
:::

::: lean exr:cip-polarization-real
:::

::: exercise exr:cip-kernel-range {level=3 lean=true}
Sia $T : V \to W$ un'applicazione lineare tra spazi con prodotto scalare complesso di dimensione finita.

1. Dimostra $\operatorname{range} T^* = (\ker T)^{\perp}$ dalla prima equazione dell'@eq:cip-kernel-range.
2. Mostra che $T$ è iniettiva se e solo se $T^*$ è suriettiva.
3. Mostra che $\ker T^*T = \ker T$, e deduci che $T^*T$ e $T$ hanno lo stesso rango.
:::

::: lean exr:cip-kernel-range
:::

::: exercise exr:cip-gram-psd {level=3}
Siano $v_1, \dots, v_m$ vettori di uno spazio con prodotto scalare complesso, e sia $G$ la matrice $m \times m$ con elementi $G_{jk} = \langle v_j, v_k \rangle$, la matrice di Gram della lista.

1. Mostra che $G$ è hermitiana.
2. Mostra che $c^*Gc = \lVert c_1v_1 + \dots + c_mv_m \rVert^2$ per ogni $c$ in $\mathbb{C}^m$, quindi $c^*Gc \ge 0$.
3. Mostra che $G$ è invertibile se e solo se $v_1, \dots, v_m$ sono linearmente indipendenti.
4. Per $m = 2$, mostra che $\det G \ge 0$ è la disuguaglianza di Cauchy-Schwarz.
:::

::: exercise exr:cip-unitary-hermitian {level=3}
1. Sia $P$ la proiezione ortogonale su un sottospazio $U$ di $V$. Mostra che $P^* = P$ e che $U_P = 2P - I$ è sia unitaria che autoaggiunta. Descrivi $U_P$ a parole.
2. Viceversa, sia $S$ sia unitaria che autoaggiunta. Mostra che $S^2 = I$, che gli autovalori di $S$ sono tra $1$ e $-1$, e che $P = (S + I)/2$ è una proiezione ortogonale.
:::

::: exercise exr:cip-convolution {level=3 compute=true}
Per $x$ e $y$ in $\mathbb{C}^N$, la convoluzione ciclica è il vettore $x \ast y$ con elementi $(x \ast y)_j = \sum_{m=0}^{N-1} x_m\,y_{(j - m) \bmod N}$.

1. Siano $X$, $Y$ e $Z$ le trasformate discrete di Fourier di $x$, $y$ e $x \ast y$. Mostra che $Z_k = \sqrt N\,X_kY_k$.
2. Una matrice circolante $C$ ha elementi $C_{jm} = c_{(j - m) \bmod N}$, quindi $Cy = c \ast y$. Deduci che ogni vettore di Fourier $f_k$ è un autovettore di $C$, e trova il suo autovalore.
3. Verifica la parte 1 in Go con la funzione `DFT` per vettori casuali di ordine 16.
:::

::: exercise exr:cip-numerical-range {level=4 source=toeplitz1918}
Dimostra il teorema di Toeplitz [@toeplitz1918] e Hausdorff [@hausdorff1919]: l'immagine numerica $W(T)$ di un operatore $T$ su uno spazio con prodotto scalare complesso di dimensione finita è convesso. Prendi due punti $\alpha = \langle u, Tu \rangle$ e $\beta = \langle v, Tv \rangle$ di $W(T)$, con versori $u$ e $v$, e mostra che il segmento da $\alpha$ a $\beta$ appartiene a $W(T)$.
:::

::: exercise exr:cip-fft {level=4 compute=true source=cooley1965}
Sia $N$ pari, e siano $E$ e $O$ le trasformate discrete di Fourier unitarie di ordine $N/2$ dei vettori $(x_0, x_2, \dots, x_{N-2})$ e $(x_1, x_3, \dots, x_{N-1})$.

1. Mostra che per $0 \le k < N/2$, con $\omega = e^{2\pi i/N}$,
$$ X_k = \frac{E_k + \omega^{-k}O_k}{\sqrt2}, \qquad X_{k + N/2} = \frac{E_k - \omega^{-k}O_k}{\sqrt2} . $$
2. Usa la parte 1 ripetutamente per calcolare la trasformata di ordine $N = 2^p$ con circa $N\log_2 N$ moltiplicazioni complesse.
3. Scrivi il metodo in Go, testalo rispetto a `DFT` per $N$ fino a 1024, e confronta i tempi di esecuzione.
:::

## Parliamone

- Spiega a un amico, con il vettore $(1, i)$, perché il prodotto scalare di A1 non può misurare lunghezze complesse.
- Discuti perché l'aggiunta richiede un prodotto scalare mentre l'applicazione duale del Capitolo 3 no.
- Un piccolo progetto: prendi la trasformata discreta di Fourier di un suono breve con il pacchetto `fourier`, tieni il decimo più grande dei coefficienti, e trasforma di nuovo. Usa l'@eq:cip-parseval per spiegare cosa perdi.
