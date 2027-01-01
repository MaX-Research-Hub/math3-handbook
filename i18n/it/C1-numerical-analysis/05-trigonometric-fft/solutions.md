---
title: Soluzioni
source: content/C1-numerical-analysis/05-trigonometric-fft/solutions.md
source_hash: "c03217fc"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:tgi-interpolation
1. $F = (3, 3, 3)$, quindi $\tilde{c}_{-1} = \tilde{c}_0 = \tilde{c}_1 = 1$ e $p(x) = 1 + e^{ix} + e^{-ix} = 1 + 2 \cos x$. Vale $3$ in $0$ e $1 + 2 \cdot (-\frac{1}{2}) = 0$ negli altri due punti.
2. Con $k = N/2$, $\omega^{-jN/2} = e^{-i\pi j} = (-1)^{j}$, quindi $\tilde{c}_{N/2} = \frac{1}{N} \sum_j (-1)^{j} f_j$.
3. $N = 6$ è pari con $n = 3$, quindi $\mathcal{T}_6$ è generata da $e^{ikx}$ per $\lvert k \rvert \le 2$ e $\cos 3x$. La sua dimensione è $5 + 1 = 6$.
:::

::: answer chk:tgi-aliasing
1. Le frequenze $k \equiv 3 \pmod 8$: $-13$, $-5$, $3$, $11$ e $19$.
2. $\cos 9x = \frac{1}{2} e^{9ix} + \frac{1}{2} e^{-9ix}$, quindi $c_9 = c_{-9} = \frac{1}{2}$. Allora $\tilde{c}_1 = c_9 = \frac{1}{2}$ e $\tilde{c}_{-1} = c_{-9} = \frac{1}{2}$, e tutti gli altri $\tilde{c}_k$ si annullano. L'interpolante è $\cos x$.
3. L'errore è circa $4\pi \lvert c_N \rvert$, e $\lvert c_{12} \rvert / \lvert c_8 \rvert \approx 8! / (2^{4} \cdot 12!) \approx 5 \cdot 10^{-6}$. Quindi l'errore è circa $6 \cdot 10^{-12}$; il valore misurato è $6.5 \cdot 10^{-12}$.
:::

::: answer chk:tgi-fft
1. In 3 bit: $0 \to 0$, $1 \to 4$, $2 \to 2$, $3 \to 6$, $4 \to 1$, $5 \to 5$, $6 \to 3$, $7 \to 7$. I punti fissi sono $0$, $2$, $5$ e $7$.
2. $\frac{16}{2} \cdot 4 = 32$ farfalle, e $16 - 1 = 15$ di queste hanno $w = 1$.
3. $E = (4, -2)$ e $O = (6, -2)$. Con $\omega_4^{-1} = -i$: $F_0 = 4 + 6 = 10$, $F_1 = -2 + (-i)(-2) = -2 + 2i$, $F_2 = 4 - 6 = -2$ e $F_3 = -2 - 2i$, come nell'@ex:tgi-four.
:::

::: answer chk:tgi-convolution
1. $(1, 0, 0, 0) \circledast b = b$, e $(0, 1, 0, 0) \circledast b = (b_3, b_0, b_1, b_2)$, lo spostamento ciclico di $b$ di una posizione.
2. La trasformata di $(1, 0, \dots, 0)$ è $(1, 1, \dots, 1)$. L'@eq:tgi-convolution dice allora che la trasformata di $(1, 0, \dots, 0) \circledast b$ è $\hat{b}$, il che è coerente con la parte 1.
3. $L + M - 1 = 128$, una potenza di 2, quindi sceglie $N = 128$.
:::

::: answer chk:tgi-spectral
1. $\tilde{c}_2 = \tilde{c}_{-2} = \frac{1}{2}$ e gli altri coefficienti si annullano. Moltiplicando per $\pm 2i$ ottieni $i e^{2ix} - i e^{-2ix} = -2 \sin 2x$, quindi la derivata spettrale è $-2 \sin 2x_j$, che è esatta.
2. $(-\frac{1}{2}, 0, \frac{1}{2}, 0)$.
3. Circa $\varepsilon N \approx 10^{-5}$.
:::

::: answer chk:tgi-chebyshev
1. I punti sono $\cos 0 = 1$, $\cos \frac{\pi}{2} = 0$ e $\cos \pi = -1$, quindi $g = (1, 0, 1, 0)$. La sua trasformata è $G = (2, 0, 2, 0)$.
2. $c_0 = G_0/4 = \frac{1}{2}$, $c_1 = G_1/2 = 0$ e $c_2 = G_2/4 = \frac{1}{2}$.
3. $\overline{G_k} = \sum_j g_j \omega^{jk}$. Sostituendo $j$ con $2n - j$, che permuta gli indici mod $2n$, e usando $g_{2n - j} = g_j$ si ritrova $\sum_j g_j \omega^{-jk} = G_k$.
:::

::: answer chk:tgi-rounding
1. $10 \cdot 1.1 \cdot 10^{-16} \cdot 30 \approx 3.3 \cdot 10^{-14}$.
2. La matrice $\begin{pmatrix} 1 & w \\ 1 & -w \end{pmatrix}$ con $\lvert w \rvert = 1$ ha colonne ortogonali di lunghezza $\sqrt{2}$, quindi è $\sqrt{2}$ volte una matrice unitaria. Uno stadio agisce su coppie disgiunte, quindi è $\sqrt{2}$ volte una matrice unitaria anch'esso, e moltiplica le norme del vettore e del suo errore per lo stesso fattore.
3. L'errore di ogni componente è dell'ordine di $u \lVert F \rVert_2 \ge 10^{3} u \approx 10^{-13}$, che è un decimo di $F_5$. Aspettati al massimo una cifra corretta, e forse nessuna.
:::

## Esercizi

::: hint exr:tgi-dft-four
$F_k = \sum_j f_j (-i)^{jk}$. Aspettati che due dei quattro valori siano uguali.
:::

::: solution exr:tgi-dft-four
1. $F_0 = 4$, $F_1 = 2 + (-i) + 0 + i = 2$, $F_2 = 2 - 1 + 0 - 1 = 0$ e $F_3 = 2 + i + 0 - i = 2$.
2. $\tilde{c} = (1, \frac{1}{2}, 0, \frac{1}{2})$, quindi $p(x) = 1 + \frac{1}{2} e^{ix} + \frac{1}{2} e^{-ix} = 1 + \cos x$. Assume i valori $2, 1, 0, 1$.
3. $16 + 4 + 0 + 4 = 24 = 4 \cdot (4 + 1 + 0 + 1)$.
:::

::: hint exr:tgi-three-points
$\omega^{-1} = -\frac{1}{2} - \frac{\sqrt{3}}{2} i$, e $\tilde{c}_{-1} = \overline{\tilde{c}_1}$ per dati reali.
:::

::: solution exr:tgi-three-points
$\tilde{c}_0 = 1$ e $\tilde{c}_1 = \frac{1}{3}(1 + 2\omega^{-1}) = \frac{1}{3}(-\sqrt{3} \, i) = -\frac{i}{\sqrt{3}}$. Allora $p(x) = 1 + 2 \operatorname{Re}(-\frac{i}{\sqrt{3}} e^{ix}) = 1 + \frac{2}{\sqrt{3}} \sin x$. Vale $1$ in $0$, $1 + 1 = 2$ in $\frac{2\pi}{3}$ e $1 - 1 = 0$ in $\frac{4\pi}{3}$.
:::

::: hint exr:tgi-bit-reverse-13
$13 = 1101_2$. Per $N = 32$ scrivilo con cinque bit.
:::

::: solution exr:tgi-bit-reverse-13
1. Per $N = 16$, $1101 \to 1011$, quindi $r(13) = 11$. Per $N = 32$, $01101 \to 10110$, quindi $r(13) = 22$.
2. Invertire due volte la lista dei bit restituisce la lista originale.
3. Un punto fisso ha bit che si leggono uguali in entrambi i versi, quindi è determinato dai suoi primi $\lceil p/2 \rceil$ bit. Ce ne sono $2^{2} = 4$ per $N = 16$ e $2^{3} = 8$ per $N = 32$.
:::

::: hint exr:tgi-circular-four
Nella parte 2, $\hat{b} = (2, 1 - i, 0, 1 + i)$.
:::

::: solution exr:tgi-circular-four
1. $(a \circledast b)_j = a_j + a_{j - 1}$ con indici mod 4, il che dà $(1 + 4, 2 + 1, 3 + 2, 4 + 3) = (5, 3, 5, 7)$.
2. $\hat{a} = (10, -2 + 2i, -2, -2 - 2i)$ e $\hat{b} = (2, 1 - i, 0, 1 + i)$, quindi il prodotto è $(20, 4i, 0, -4i)$. Per l'@eq:tgi-inverse l'inversa è $\frac{1}{4}(20 + 4i \cdot i^{j} - 4i \cdot i^{3j})$, che vale $5, 3, 5, 7$ per $j = 0, 1, 2, 3$.
3. La convoluzione lineare è $(1, 3, 5, 7, 4)$, di lunghezza 5. In quella circolare l'ultimo elemento, 4, ricomincia dall'inizio e si somma al primo.
:::

::: hint exr:tgi-alias-trapezoid
Somma la serie geometrica $\sum_{m \ne 0} r^{\lvert m \rvert N}$.
:::

::: solution exr:tgi-alias-trapezoid
1. $\tilde{c}_0 = \frac{1}{\sqrt{3}} \bigl(1 + 2 \sum_{m \ge 1} r^{mN}\bigr) = \frac{1}{\sqrt{3}} \bigl(1 + \frac{2 r^{N}}{1 - r^{N}}\bigr) = \frac{1}{\sqrt{3}} \frac{1 + r^{N}}{1 - r^{N}}$.
2. $T_N = 2\pi \tilde{c}_0$, quindi $T_N - \frac{2\pi}{\sqrt{3}} = \frac{4\pi}{\sqrt{3}} \frac{r^{N}}{1 - r^{N}}$. Con $r^{4} = 5.16 \cdot 10^{-3}$ e $r^{8} = 2.66 \cdot 10^{-5}$ questo dà $3.76 \cdot 10^{-2}$ e $1.93 \cdot 10^{-4}$.
3. Serve $7.26 \, r^{N} < 10^{-12}$, cioè $N > \log(1.38 \cdot 10^{-13})/\log r = 22.5$. Quindi $N = 23$.
:::

::: hint exr:tgi-cos5
Riduci ogni frequenza mod 8 all'intervallo $-4, \dots, 4$, e ricorda il termine con la frequenza massima.
:::

::: solution exr:tgi-cos5
1. $5 \equiv -3$ e $-5 \equiv 3$, quindi i campioni sono quelli di $\cos 3x$, e l'interpolante è $\cos 3x$.
2. $\sin 4x_j = \sin \pi j = 0$, quindi l'interpolante è $0$.
3. $\cos 4x$ appartiene a $\mathcal{T}_8$, quindi l'interpolante è $\cos 4x$ stesso.
4. $12 \equiv 4$ e $9 \equiv 1$, quindi l'interpolante è $\cos 4x + \sin x$.
:::

::: hint exr:tgi-count-1024
Usa il @thm:tgi-fft-count con $p = 10$, e il conteggio $N - 1$ delle farfalle banali.
:::

::: solution exr:tgi-count-1024
1. $512 \cdot 10 = 5120$ farfalle, di cui $5120 - 1023 = 4097$ hanno $w \ne 1$.
2. Una farfalla costa $6 + 2 \cdot 2 = 10$ operazioni reali, quindi circa $5.1 \cdot 10^{4}$.
3. La somma diretta richiede $N^{2} \approx 1.05 \cdot 10^{6}$ moltiplicazioni complesse e altrettante addizioni, circa $8.4 \cdot 10^{6}$ operazioni reali, 164 volte più. Il rapporto dei tempi misurato è 89.
:::

::: hint exr:tgi-padding
Segui la dimostrazione della @prop:tgi-zero-padding e osserva i termini con $j - m < 0$.
:::

::: solution exr:tgi-padding
1. $N \ge 100 + 50 - 1 = 149$, e la funzione Go sceglie $256$.
2. Con $N = 128$ i termini con $j - m < 0$ sono i termini di $l_{j + 128}$, che ricominciano dall'inizio e si sommano a $l_j$. Poiché $l$ ha lunghezza 149, questo accade per $j \le 20$: quegli elementi sono sbagliati, e $l_{128}, \dots, l_{148}$ mancano.
:::

::: hint exr:tgi-sin-exact
Se i campioni sono quelli di una funzione in $\mathcal{T}_N$, l'interpolante è quella funzione.
:::

::: solution exr:tgi-sin-exact
1. Per $n \ge 2$, $\sin x = \frac{1}{2i}(e^{ix} - e^{-ix})$ appartiene a $\mathcal{T}_N$, quindi per il @thm:tgi-interpolant è l'interpolante di se stessa, e $p'(x_j) = \cos x_j$.
2. Per $1 \le k < n$ lo stesso ragionamento funziona. Per $k > n$ i campioni sono quelli di un alias di frequenza più bassa, e il metodo deriva quell'alias, quindi il risultato in generale è sbagliato. La risposta è: esattamente per $1 \le k \le n - 1$.
3. I campioni di $\sin nx$ sono tutti $0$, quindi il metodo restituisce $0$, mentre i valori esatti sono $n (-1)^{j}$. L'onda $\sin nx$ è invisibile sulla griglia.
:::

::: hint exr:tgi-multiply
Genera le cifre con `math/rand`, e converti le stringhe decimali con `SetString` di `big.Int`.
:::

::: solution exr:tgi-multiply
1. I prodotti coincidono, come nel test del pacchetto.
2. Per fattori casuali di 10 000 cifre gli elementi della convoluzione sono minori di circa $10^{9}$, e la loro distanza dall'intero più vicino è dell'ordine di $10^{-7}$, ben sotto $\frac{1}{2}$.
3. Il tempo cresce come $n \log n$: poco più di 10 volte per 10 volte più cifre, contro 100 volte per il metodo scolastico.
:::

::: hint exr:tgi-strip
Per $k > 0$ sposta il cammino in basso fino a $\operatorname{Im} z = -b$, dove $\lvert e^{-ikz} \rvert = e^{-kb}$.
:::

::: solution exr:tgi-strip
Sia $k > 0$ e $0 < b < a$. Per il teorema di Cauchy l'integrale di $g(z) = f(z) e^{-ikz}$ attorno al rettangolo con vertici $0$, $2\pi$, $2\pi - ib$ e $-ib$ è nullo, e i lati verticali si cancellano poiché $g(z + 2\pi) = g(z)$. Quindi
$$ \int_0^{2\pi} f(x) e^{-ikx} \, dx = \int_0^{2\pi} f(x - ib) e^{-ik(x - ib)} \, dx . $$
Sul lato inferiore $\lvert e^{-ik(x - ib)} \rvert = e^{-kb}$ e $\lvert f \rvert \le M$, quindi $\lvert c_k \rvert \le \frac{1}{2\pi} \cdot 2\pi M e^{-kb} = M e^{-kb}$. Passando al limite per $b \to a$ ottieni $\lvert c_k \rvert \le M e^{-ak}$. Per $k < 0$ sposta il cammino in alto fino a $\operatorname{Im} z = b$ nello stesso modo. Per $k = 0$ la stima è $\lvert c_0 \rvert \le M$.
:::

::: hint exr:tgi-radix-3
$\omega_N^{-M} = \zeta$, e $A$, $B$, $C$ hanno periodo $M$.
:::

::: solution exr:tgi-radix-3
1. Con $j = 3l + r$, $r = 0, 1, 2$, e $\omega_N^{3} = \omega_M$, la somma si spezza come $F_k = \sum_r \omega_N^{-rk} \sum_l f_{3l + r} \omega_M^{-lk}$, che è la tesi.
2. Poni $b = \omega_N^{-k} B_k$ e $c = \omega_N^{-2k} C_k$. Poiché $\omega_N^{-(k + M)} = \zeta \omega_N^{-k}$, ottieni $F_k = A_k + b + c$, $F_{k + M} = A_k + \zeta b + \zeta^{2} c$ e $F_{k + 2M} = A_k + \zeta^{2} b + \zeta c$. Questa è una trasformata di lunghezza 3 di $(A_k, b, c)$.
3. Ogni livello usa $2M = \frac{2N}{3}$ moltiplicazioni per i fattori di rotazione e $M$ trasformate di lunghezza 3, ciascuna a costo fisso. Quindi ogni livello costa $O(N)$, ci sono $q = \log_3 N$ livelli, e il totale è $O(N \log N)$, con $\frac{2N}{3} \log_3 N$ moltiplicazioni per i fattori di rotazione.
:::

::: hint exr:tgi-dct-half-length
La trasformata $E$ di un vettore reale soddisfa $\overline{E_{n - k}} = E_k$.
:::

::: solution exr:tgi-dct-half-length
1. Per linearità $Z = E + iO$. Poiché i campioni pari e dispari sono reali, $\overline{E_{n - k}} = E_k$ e $\overline{O_{n - k}} = O_k$. Quindi $\overline{Z_{n - k}} = E_k - iO_k$, e sommando e sottraendo questa a $Z_k = E_k + iO_k$ si ottengono le due formule.
2. Una FFT di lunghezza $n$ dà $Z$, la parte 1 dà $E$ e $O$ con $O(n)$ operazioni, e l'@eq:tgi-butterfly dà $G_k$ e $G_{k + n}$ con $n$ moltiplicazioni in più. Per la trasformata dei coseni della @prop:tgi-chebyshev-dct questo sostituisce una FFT complessa di lunghezza $2n$ con una di lunghezza $n$.
:::

::: hint exr:tgi-skew
Scrivi $D = \frac{1}{N} W^{*} \operatorname{diag}(d) W$, dove $W$ ha elementi $\omega^{-jk}$.
:::

::: solution exr:tgi-skew
Per l'@eq:tgi-coefficients e la @prop:tgi-inverse, $D = \frac{1}{N} W^{*} \operatorname{diag}(d) W$, quindi $D_{jl} = \frac{1}{N} \sum_k d_k \omega^{(j - l)k}$.

1. I numeri $d_k$ sono puramente immaginari con $d_{N - k} = -d_k$ per $0 < k < N$, e $d_0 = d_n = 0$. Quindi $\overline{d_k} = d_{N - k}$, e $\overline{D_{jl}} = \frac{1}{N} \sum_k d_{N - k} \omega^{-(j - l)k} = D_{jl}$ dopo la sostituzione $k \to N - k$.
2. $D$ è reale, quindi $D^{\mathsf T} = D^{*} = \frac{1}{N} W^{*} \operatorname{diag}(\overline{d}) W = -D$, poiché $\overline{d} = -d$.
3. $\frac{1}{\sqrt{N}} W$ è unitaria, quindi le colonne di $W^{*}$ sono autovettori di $D$ con autovalori $d_k$: $ik$ per $\lvert k \rvert < n$ e $0$ per $k = n$. L'autovalore 0 appartiene a $k = 0$ e $k = n$, e $D$ è diagonalizzabile, quindi il suo rango è $N - 2$.
:::
