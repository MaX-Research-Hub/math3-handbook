---
title: Soluzioni
source: content/A1-linear-algebra/06-linear-maps/solutions.md
source_hash: "4f91625f"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:linear-maps
1. $(x, y) \mapsto (y, x)$ e $(x, y) \mapsto (2x - y, 0)$ sono lineari. L'applicazione $(x, y) \mapsto (x + 1, y)$ non lo è, poiché manda $\mathbf{0}$ in $(1, 0)$. L'applicazione $(x, y) \mapsto (|x|, y)$ non lo è, poiché manda $(-1, 0)$ in $(1, 0)$, non in $-T(1, 0) = (-1, 0)$.
2. $(2, 0) = (1, 1) + (1, -1)$, quindi $T(2, 0) = (3, 1) + (1, -1) = (4, 0)$. Inoltre $(0, 1) = \tfrac12(1, 1) - \tfrac12(1, -1)$, quindi $T(0, 1) = \tfrac12(3, 1) - \tfrac12(1, -1) = (1, 1)$.
3. $x(p + q) = xp + xq$ e $x(cp) = c(xp)$. La moltiplicazione per $x$ aumenta il grado di uno, quindi manda $\mathcal{P}_2$ in $\mathcal{P}_3$.
:::

::: answer chk:kernel-and-image
1. $(x - y, y - z) = \mathbf{0}$ esattamente quando $x = y = z$, quindi il nucleo è la retta per $(1, 1, 1)$. L'immagine contiene $T(1, 0, 0) = (1, 0)$ e $T(0, 0, -1) = (0, 1)$, quindi è $\mathbb{R}^2$.
2. Non è iniettiva: $x(x - 1)$ va in $(0, 0)$. È suriettiva: la costante $c$ va in $(c, c)$ e $x$ va in $(0, 1)$, e questi vettori generano $\mathbb{R}^2$.
3. Una soluzione è la costante $2$. Il nucleo della valutazione in 0 è l'insieme dei polinomi $bx + cx^2$. Quindi le soluzioni sono $2 + bx + cx^2$ per tutte le costanti $b$, $c$.
:::

::: answer chk:rank-nullity
1. L'immagine è $\mathbb{R}^3$, quindi il nucleo ha dimensione $5 - 3 = 2$.
2. No. $\dim \mathcal{P}_4 = 5 > 4 = \dim \mathbb{R}^{2 \times 2}$, quindi per il @cor:dimension-bounds l'applicazione non è iniettiva.
3. La costante $c$ va in $c$, quindi l'applicazione è suriettiva e il rango è 1. La nullità è $4 - 1 = 3$.
:::

::: answer chk:matrix-of-a-map
1. $\begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$, e $\begin{bmatrix} 0 & 0 & 1 \\ 1 & 0 & 0 \end{bmatrix}$, poiché $\mathbf{e}_1 \mapsto (0, 1)$, $\mathbf{e}_2 \mapsto (0, 0)$ e $\mathbf{e}_3 \mapsto (1, 0)$.
2. $T1 = (1, 0)$, $Tx = (1, 1)$ e $Tx^2 = (0, 2)$, quindi la matrice è $\begin{bmatrix} 1 & 1 & 0 \\ 0 & 1 & 2 \end{bmatrix}$.
3. $\begin{bmatrix} 0 & 1 & 0 \\ 0 & 0 & 2 \\ 0 & 0 & 0 \end{bmatrix}$. Manda $(4, -2, 5)$ in $(-2, 10, 0)$, quindi $D(4 - 2x + 5x^2) = -2 + 10x$.
:::

::: answer chk:change-of-basis
1. $P = \begin{bmatrix} 2 & 1 \\ 1 & 1 \end{bmatrix}$ e $P^{-1} = \begin{bmatrix} 1 & -1 \\ -1 & 2 \end{bmatrix}$. Le nuove coordinate di $(3, 4)$ sono $P^{-1}(3, 4) = (-1, 5)$, e infatti $-(2, 1) + 5(1, 1) = (3, 4)$.
2. $P = \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$, $AP = \begin{bmatrix} 1 & 3 \\ 0 & 3 \end{bmatrix}$ e $P^{-1}AP = \begin{bmatrix} 1 & 0 \\ 0 & 3 \end{bmatrix}$. Il vettore $(1, 1)$ è dilatato del fattore 3.
3. No. Le loro tracce sono 3 e 4, e per la @prop:similar-trace matrici simili hanno la stessa traccia.
:::

::: answer chk:isomorphisms
1. $\mathbb{R}^6$, $\mathcal{P}_5$ e $\mathbb{R}^{2 \times 3}$ hanno dimensione 6, quindi sono isomorfi tra loro. $\mathcal{P}_6$ ha dimensione 7 e $\mathbb{R}^{3 \times 3}$ ha dimensione 9, quindi nessuno di questi due è isomorfo agli altri.
2. L'applicazione ha matrice $\begin{bmatrix} 1 & 1 \\ 1 & -1 \end{bmatrix}$, quindi è lineare. Se $x + y = 0$ e $x - y = 0$, allora $x = y = 0$, quindi è iniettiva, e per il @cor:injective-iff-surjective è un isomorfismo. L'inversa è $(u, v) \mapsto \bigl(\tfrac12(u + v),\ \tfrac12(u - v)\bigr)$.
3. No. La seconda colonna è il doppio della prima, quindi le colonne sono dipendenti, l'enunciato 3 non vale, e di conseguenza non vale nemmeno l'enunciato 4.
:::

::: answer chk:graphics
1. $\begin{bmatrix} 1 & 0 & -1 \\ 0 & 1 & 3 \\ 0 & 0 & 1 \end{bmatrix}$. Manda $(2, 2, 1)$ in $(1, 5, 1)$, il punto $(1, 5)$.
2. La rotazione di $180^\circ$ attorno a $\mathbf{c} = (1, 1)$ è $\mathbf{v} \mapsto -(\mathbf{v} - \mathbf{c}) + \mathbf{c} = -\mathbf{v} + (2, 2)$, con matrice $\begin{bmatrix} -1 & 0 & 2 \\ 0 & -1 & 2 \\ 0 & 0 & 1 \end{bmatrix}$.
3. Per l'@eq:perspective, $(3, 0, -6)$ appare in $(3/6, 0) = (0.5, 0)$, e $(3, 0, -12)$ in $(0.25, 0)$: il doppio della distanza, la metà della distanza dal centro.
:::

## Esercizi

::: solution exr:which-linear
1. Non lineare: $T(2(1, 1)) = (4, 4)$, ma $2T(1, 1) = (4, 2)$.
2. Lineare: è l'applicazione di matrice $\begin{bmatrix} 2 & 0 & -1 \\ 0 & 0 & 0 \end{bmatrix}$.
3. Lineare: è la somma di due valutazioni.
4. Non lineare: $(2 \cdot 1)^2 = 4$, ma $2 \cdot 1^2 = 2$.
5. Lineare: $B(A + C) = BA + BC$ e $B(cA) = c(BA)$.
6. Non lineare: $(2I)^{\mathsf T}(2I) = 4I$, ma $2(I^{\mathsf T}I) = 2I$.
:::

::: solution exr:standard-matrices
1. $\mathbf{e}_1 \mapsto (\cos\theta, \sin\theta)$ e $\mathbf{e}_2 \mapsto (-\sin\theta, \cos\theta)$, quindi la matrice è $\begin{bmatrix} \cos\theta & -\sin\theta \\ \sin\theta & \cos\theta \end{bmatrix}$.
2. Il punto più vicino a $\mathbf{e}_1$ sulla retta è $(\tfrac12, \tfrac12)$, e lo stesso vale per $\mathbf{e}_2$. La matrice è $\frac12\begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix}$.
3. $\begin{bmatrix} 1 & -1 & 0 \\ 0 & 0 & 2 \end{bmatrix}$.
4. $\mathbf{e}_1 \mapsto \mathbf{e}_2$, $\mathbf{e}_2 \mapsto \mathbf{e}_3$ e $\mathbf{e}_3 \mapsto \mathbf{e}_1$, quindi la matrice è $\begin{bmatrix} 0 & 0 & 1 \\ 1 & 0 & 0 \\ 0 & 1 & 0 \end{bmatrix}$. Tre passi riportano ogni coordinata al suo posto, quindi il cubo è $I$.
:::

::: solution exr:matrix-in-bases
1. $T1 = (1, 1)$, $Tx = (0, 1)$ e $Tx^2 = (0, 1)$, quindi la matrice è $\begin{bmatrix} 1 & 0 & 0 \\ 1 & 1 & 1 \end{bmatrix}$.
2. $T\bigl(x(x - 1)\bigr) = (0, 0)$, quindi la matrice è $\begin{bmatrix} 1 & 0 & 0 \\ 1 & 1 & 0 \end{bmatrix}$.
3. Le prime due colonne sono indipendenti, quindi il rango è 2, e la terza colonna mostra che $x(x - 1)$ appartiene al nucleo. Per il @thm:rank-nullity-maps la nullità è $3 - 2 = 1$, quindi il nucleo è l'insieme dei multipli di $x(x - 1)$.
:::

::: solution exr:kernels-images
1. $D^2p = 0$ esattamente quando $p$ ha grado al massimo 1, quindi $\ker D^2 = \mathcal{P}_1$, di dimensione 2. L'immagine è $\mathcal{P}_2$, di dimensione 3, e $5 = 2 + 3$.
2. Il nucleo è l'insieme delle matrici di traccia 0, di dimensione 8. L'immagine è $\mathbb{R}$, e $9 = 8 + 1$.
3. Il nucleo è l'insieme delle matrici simmetriche, di dimensione $n(n + 1)/2$: gli elementi sulla diagonale e sopra sono liberi. Ogni $B = A - A^{\mathsf T}$ ha $B^{\mathsf T} = -B$, e lo spazio delle matrici di questo tipo ha dimensione $n(n - 1)/2$. Per il teorema l'immagine ha dimensione $n^2 - n(n + 1)/2 = n(n - 1)/2$, quindi è tutto quello spazio.
4. $MX = 0$ esattamente quando ogni colonna di $X$ appartiene a $N(M)$, i multipli di $(2, -1)$. Quindi il nucleo ha dimensione 2. Le colonne di $MX$ appartengono a $C(M)$, i multipli di $(1, 2)$, e ogni matrice di questo tipo è un valore: quindi l'immagine ha dimensione 2, e $4 = 2 + 2$.
:::

::: solution exr:shift-polynomial
1. $(p + q)(x + 1) = p(x + 1) + q(x + 1)$ e $(cp)(x + 1) = c\,p(x + 1)$. Poiché $S1 = 1$, $Sx = 1 + x$ e $Sx^2 = 1 + 2x + x^2$, la matrice è $\begin{bmatrix} 1 & 1 & 1 \\ 0 & 1 & 2 \\ 0 & 0 & 1 \end{bmatrix}$.
2. L'applicazione $p(x) \mapsto p(x - 1)$ inverte $S$. La sua matrice è $\begin{bmatrix} 1 & -1 & 1 \\ 0 & 1 & -2 \\ 0 & 0 & 1 \end{bmatrix}$, e il prodotto delle due matrici è $I$.
3. $D1 = 0$, $D(x + 1) = 1$ e $D(x + 1)^2 = 2(x + 1)$, quindi la matrice è $\begin{bmatrix} 0 & 1 & 0 \\ 0 & 0 & 2 \\ 0 & 0 & 0 \end{bmatrix}$, la stessa nella base $1, x, x^2$. La matrice di cambio di base $P$ ha colonne $[1]$, $[x + 1]$, $[(x + 1)^2]$, quindi $P = [S]$. Per il @thm:change-of-basis e il @thm:composition-matrix la nuova matrice è $[S]^{-1}[D][S] = [S^{-1}DS]$. La derivata di $p(x + 1)$ è $p'(x + 1)$, quindi $DS = SD$ e $S^{-1}DS = D$.
:::

::: solution exr:x-derivative
1. $T x^k = x \cdot kx^{k-1} = kx^k$, quindi la matrice è diagonale con elementi $0, 1, 2, 3$.
2. Il nucleo è l'insieme delle costanti. L'immagine è generata da $x$, $x^2$, $x^3$: è l'insieme dei polinomi con $p(0) = 0$.
3. $T - cI$ ha matrice diagonale con elementi $-c, 1 - c, 2 - c, 3 - c$. È un isomorfismo esattamente quando nessun elemento è 0, cioè quando $c$ non è 0, 1, 2 o 3.
:::

::: solution exr:projection-change
1. $T(1, 2) = (1, 2)$ e $T(-2, 1) = \mathbf{0}$, quindi la matrice è $\begin{bmatrix} 1 & 0 \\ 0 & 0 \end{bmatrix}$.
2. Con $P = \begin{bmatrix} 1 & -2 \\ 2 & 1 \end{bmatrix}$, $A = P\begin{bmatrix} 1 & 0 \\ 0 & 0 \end{bmatrix}P^{-1} = \begin{bmatrix} 1 & 0 \\ 2 & 0 \end{bmatrix} \cdot \frac15\begin{bmatrix} 1 & 2 \\ -2 & 1 \end{bmatrix} = \frac15\begin{bmatrix} 1 & 2 \\ 2 & 4 \end{bmatrix}$.
3. $A^2 = \frac1{25}\begin{bmatrix} 5 & 10 \\ 10 & 20 \end{bmatrix} = A$. Un punto che è già sulla retta non si muove, quindi una seconda proiezione non cambia nulla.
:::

::: solution exr:sequence-shifts
1. $LR(a_1, a_2, \dots) = L(0, a_1, a_2, \dots) = (a_1, a_2, \dots)$. Invece $RL(a_1, a_2, \dots) = (0, a_2, a_3, \dots)$, che differisce dalla successione quando $a_1 \neq 0$.
2. $\ker L$ è l'insieme delle successioni $(c, 0, 0, \dots)$, e $L$ è suriettiva. $\ker R = \{\mathbf{0}\}$, e $\operatorname{im} R$ è l'insieme delle successioni con $a_1 = 0$. Poiché $R$ è iniettiva, $\ker RL = \ker L$, e $\operatorname{im} RL = \operatorname{im} R$.
3. In una base, $S$ e $T$ diventano matrici quadrate con $[S][T] = I$ per il @thm:composition-matrix. Per il @thm:one-sided-inverse vale anche $[T][S] = I$, quindi $TS = I$.
:::

::: solution exr:isomorphism-basis
1. Se $\sum c_i\,T\mathbf{v}_i = \mathbf{0}$, allora $T(\sum c_i\mathbf{v}_i) = \mathbf{0}$, e poiché $T$ è iniettiva, $\sum c_i\mathbf{v}_i = \mathbf{0}$. L'indipendenza dà $c_i = 0$ per ogni $i$.
2. Ogni $\mathbf{w}$ in $W$ è $T\mathbf{v}$ per un certo $\mathbf{v}$, e $\mathbf{v} = \sum c_i\mathbf{v}_i$. Quindi $\mathbf{w} = \sum c_i\,T\mathbf{v}_i$.
3. $T(U)$ è l'immagine di $T$ ristretta a $U$, un'applicazione lineare da $U$ a $W$, quindi è un sottospazio per la @prop:kernel-image-subspaces. La restrizione è iniettiva, quindi per il @thm:rank-nullity-maps $\dim T(U) = \dim U - 0$.
:::

::: solution exr:affine-moves
1. La riflessione manda $(x, y)$ in $(x, 2 - y)$, con matrice $\begin{bmatrix} 1 & 0 & 0 \\ 0 & -1 & 2 \\ 0 & 0 & 1 \end{bmatrix}$.
2. Con $R = \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$ e $\mathbf{c} = (1, 2)$, $R\mathbf{c} = (-2, 1)$ e $\mathbf{c} - R\mathbf{c} = (3, 1)$. La matrice è $\begin{bmatrix} 0 & -1 & 3 \\ 1 & 0 & 1 \\ 0 & 0 & 1 \end{bmatrix}$, e fissa $(1, 2)$.
3. La rotazione di $\theta$ attorno a $\mathbf{c}$ ha matrice con blocchi $R_\theta$ e $\mathbf{c} - R_\theta\mathbf{c}$, e la rotazione di $-\theta$ attorno a $\mathbf{d}$ ha blocchi $R_{-\theta}$ e $\mathbf{d} - R_{-\theta}\mathbf{d}$. Per la @prop:affine-matrix la composizione ha blocco in alto a sinistra $R_{-\theta}R_\theta = I$, quindi è una traslazione.
:::

::: hint exr:rank-nullity-second-proof
Per l'indipendenza, applica $T$ a $\sum a_i\mathbf{u}_i + \sum b_j\mathbf{k}_j = \mathbf{0}$: si ottiene $\sum a_i\mathbf{w}_i = \mathbf{0}$. Per la generazione, scrivi $T\mathbf{v} = \sum a_i\mathbf{w}_i$ e dimostra che $\mathbf{v} - \sum a_i\mathbf{u}_i$ appartiene al nucleo. L'immagine ha dimensione finita perché $T$ manda una base di $V$ in una lista finita che genera $\operatorname{im} T$.
:::

::: hint exr:kernel-equals-image
1. Dimensioni uguali $k$ darebbero $3 = k + k$.
2. Prova con $T(x_1, x_2, x_3, x_4) = (x_3, x_4, 0, 0)$.
3. Ogni $T\mathbf{v}$ appartiene all'immagine, quindi al nucleo, e $T(T\mathbf{v}) = \mathbf{0}$. Viceversa, $T(T\mathbf{v}) = \mathbf{0}$ dice che $T\mathbf{v}$ appartiene al nucleo.
:::

::: hint exr:product-rank
1. Ogni $ST\mathbf{v}$ è un valore di $S$. L'immagine di $ST$ è l'immagine di $S$ ristretta a $\operatorname{im} T$, quindi la sua dimensione è al massimo $\dim \operatorname{im} T$ per il @thm:rank-nullity-maps.
2. Usa il @thm:composition-matrix con le basi canoniche.
3. Prova con $A = \begin{bmatrix} 1 & 0 \\ 0 & 0 \end{bmatrix}$ e $B = \begin{bmatrix} 0 & 0 \\ 0 & 1 \end{bmatrix}$.
:::

::: hint exr:st-and-ts
1. Se $T\mathbf{v} = \mathbf{0}$, allora $\lambda\mathbf{v} = S(T\mathbf{v}) = \mathbf{0}$, il che è impossibile. Quindi $TS(T\mathbf{v}) = T(ST\mathbf{v}) = T(\lambda\mathbf{v}) = \lambda\,T\mathbf{v}$.
2. Prova con $T(x, y) = x$ e $S(x) = (x, 0)$, con $\mathbf{v} = (0, 1)$.
:::

::: hint exr:space-of-maps
1. Le coordinate rispettano somme e multipli, quindi $[S + T] = [S] + [T]$ e $[cT] = c[T]$ colonna per colonna. Per la @prop:map-from-basis ogni matrice è la matrice di esattamente un'applicazione lineare.
2. Usa il @thm:isomorphic-iff-dimension.
3. La matrice con elemento 1 in posizione $(i, j)$ appartiene all'applicazione che manda $\mathbf{v}_j$ in $\mathbf{w}_i$ e gli altri vettori di $\mathcal{B}$ in $\mathbf{0}$.
:::

::: hint exr:rank-normal-form
1. Prendi $\mathcal{B} = (\mathbf{v}_1, \dots, \mathbf{v}_r, \mathbf{k}_1, \dots, \mathbf{k}_q)$ dalla dimostrazione, ed estendi $T\mathbf{v}_1, \dots, T\mathbf{v}_r$ a una base $\mathcal{C}$ di $W$.
2. Entrambe le matrici sono uguali alla stessa matrice $N_r$ dopo un cambio di base di $\mathbb{R}^n$ e $\mathbb{R}^m$. Per il viceversa, i fattori invertibili non cambiano il rango, come nella dimostrazione della @prop:similar-trace.
:::

::: hint exr:hermite-interpolation
1. $p(0) = p'(0) = 0$ dà $p = x^2(a + bx)$. Quindi $p(1) = a + b = 0$ e $p'(1) = 2a + 3b = 0$ danno $a = b = 0$. Entrambi gli spazi hanno dimensione 4, quindi usa il @cor:injective-iff-surjective.
2. $p = 1 + cx^2 + dx^3$ con $1 + c + d = 0$ e $2c + 3d = 0$, quindi $p = 1 - 3x^2 + 2x^3$.
3. I quattro polinomi $H^{-1}\mathbf{e}_i$ formano una base di $\mathcal{P}_3$. Ogni pezzo di una curva con estremi e pendenze agli estremi assegnati è una loro combinazione, e i pezzi contigui si uniscono senza spigoli.
:::

::: hint exr:sylvester-rank
L'applicazione di $A$ su $C(B)$ ha immagine $C(AB)$ e nucleo $N(A) \cap C(B)$. Quindi $\operatorname{rank}(AB) = \operatorname{rank} B - \dim(N(A) \cap C(B)) \ge \operatorname{rank} B - \dim N(A)$, e $\dim N(A) = n - \operatorname{rank} A$. Perché ci sia uguaglianza con $AB = 0$, prendi le matrici diagonali $n \times n$ $A$ con $r$ uni e poi zeri, e $B$ con $r$ zeri e poi uni.
:::

::: hint exr:rodrigues-rotation
1. La rotazione fissa $(\mathbf{k} \cdot \mathbf{v})\mathbf{k}$. Nel piano ortogonale a $\mathbf{k}$, il vettore $\mathbf{k} \times \mathbf{v}_\perp$ è $\mathbf{v}_\perp$ ruotato di $90^\circ$, con la stessa lunghezza, quindi la rotazione manda $\mathbf{v}_\perp$ in $(\cos t)\mathbf{v}_\perp + (\sin t)\,\mathbf{k} \times \mathbf{v}_\perp$. Usa $\mathbf{k} \times \mathbf{v}_\perp = \mathbf{k} \times \mathbf{v}$.
2. $(\mathbf{k} \cdot \mathbf{v})\mathbf{k} = \mathbf{k}\mathbf{k}^{\mathsf T}\mathbf{v}$ e $\mathbf{k} \times \mathbf{v} = K\mathbf{v}$.
3. Con $\cos t = -\tfrac12$, $\sin t = \tfrac{\sqrt3}{2}$ e $\mathbf{k}\mathbf{k}^{\mathsf T}$ la matrice con tutti gli elementi $\tfrac13$, il risultato è $R = \begin{bmatrix} 0 & 0 & 1 \\ 1 & 0 & 0 \\ 0 & 1 & 0 \end{bmatrix}$.
4. Porta $\mathbf{c}$ nell'origine, ruota, e riportalo indietro, come nell'@ex:rotation-about-point. La funzione `RotateAxis` in `examples/A1/graphics/transform.go` costruisce la rotazione attorno a una retta per l'origine.
:::
