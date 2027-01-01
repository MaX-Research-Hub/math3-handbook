---
title: Esercizi
source: content/C1-numerical-analysis/05-trigonometric-fft/exercises.md
source_hash: "6f87d3b0"
translator: agent
reviewed_by: ""
---

::: exercise exr:tgi-dft-four {level=1}
Sia $N = 4$ e $f = (2, 1, 0, 1)$.

1. Calcola a mano la trasformata non normalizzata $F_0, \dots, F_3$ dell'@eq:tgi-coefficients, con $\omega = i$.
2. Scrivi l'interpolante trigonometrico $p$ e verifica che assume i quattro valori dati.
3. Verifica che $\sum_k \lvert F_k \rvert^2 = N \sum_j \lvert f_j \rvert^2$.
:::

::: exercise exr:tgi-three-points {level=1}
Trova l'interpolante trigonometrico dei campioni $(1, 2, 0)$ nei punti $0, \frac{2\pi}{3}, \frac{4\pi}{3}$ e scrivilo con coseni e seni.
:::

::: exercise exr:tgi-bit-reverse-13 {level=1}
1. Trova l'inversione dei bit $r(13)$ per $N = 16$ e per $N = 32$.
2. Dimostra che $r(r(j)) = j$ per ogni $j$.
3. Quanti punti fissi ha la permutazione per inversione dei bit per $N = 16$ e per $N = 32$?
:::

::: exercise exr:tgi-circular-four {level=1}
1. Calcola $(1, 2, 3, 4) \circledast (1, 1, 0, 0)$ dalla @def:tgi-circular-convolution.
2. Calcola le trasformate di entrambi i vettori, moltiplicali componente per componente e ritrasformali con l'@eq:tgi-inverse. Verifica di ottenere lo stesso vettore.
3. Calcola la convoluzione lineare delle due sequenze $(1, 2, 3, 4)$ e $(1, 1)$ e spiega la differenza.
:::

::: exercise exr:tgi-alias-trapezoid {level=2}
Sia $f(x) = 1/(2 - \cos x)$, con $c_k = r^{\lvert k \rvert}/\sqrt{3}$ e $r = 2 - \sqrt{3}$.

1. Usa l'@eq:tgi-aliasing per dimostrare che $\tilde{c}_0 = \frac{1}{\sqrt{3}} \frac{1 + r^{N}}{1 - r^{N}}$.
2. Deduci l'errore della regola dei trapezi $T_N$ per $\int_0^{2\pi} f \, dx = 2\pi/\sqrt{3}$ e confrontalo con i valori $3.8 \cdot 10^{-2}$ e $1.9 \cdot 10^{-4}$ per $N = 4$ e $8$ nella @sec:tgi-aliasing.
3. Quanto deve essere grande $N$ affinché l'errore sia inferiore a $10^{-12}$?
:::

::: exercise exr:tgi-cos5 {level=2}
Trova l'interpolante trigonometrico su $N = 8$ punti di ciascuna funzione:

1. $\cos 5x$;
2. $\sin 4x$;
3. $\cos 4x$;
4. $\cos 12x + \sin 9x$.
:::

::: exercise exr:tgi-count-1024 {level=2}
Per $N = 1024$:

1. Quante farfalle usa la FFT in base 2, e quante di esse hanno un fattore di rotazione diverso da 1?
2. Stima il numero di operazioni in virgola mobile reali, considerando 6 per una moltiplicazione complessa e 2 per una somma complessa.
3. Confronta con la somma diretta e con il rapporto dei tempi misurato nella @sec:tgi-fft.
:::

::: exercise exr:tgi-padding {level=2}
Un segnale di lunghezza 100 viene smussato con un filtro di lunghezza 50.

1. Qual è il più piccolo $N$ per cui la @prop:tgi-zero-padding fornisce la convoluzione lineare, e quale potenza di 2 sceglie la funzione Go?
2. Supponi di usare $N = 128$. Dimostra che il risultato è $c_j = l_j + l_{j + 128}$, dove $l$ è la convoluzione lineare, e trova gli indici $j$ in cui il risultato è errato.
:::

::: exercise exr:tgi-sin-exact {level=2}
Sia $N = 2n$ pari.

1. Dimostra che per $n \ge 2$ la derivata spettrale dei campioni di $\sin x$ è esattamente $\cos x_j$.
2. Per quali interi $k \ge 1$ la derivata spettrale dei campioni di $\sin kx$ è esattamente $k \cos kx_j$?
3. Cosa restituisce il metodo per $\sin nx$ e perché?
:::

::: exercise exr:tgi-multiply {level=2 compute=true}
Usa la funzione Go `Multiply` del pacchetto `fourier`.

1. Moltiplica due interi casuali di 10 000 cifre e confronta il prodotto con quello calcolato dal pacchetto `math/big`.
2. Stampa la massima distanza tra un elemento della convoluzione in virgola mobile e l'intero più vicino.
3. Misura i tempi di `Multiply` per 10 000 e 100 000 cifre e confrontali con il costo $O(n^2)$ del metodo scolastico.
:::

::: exercise exr:tgi-strip {level=3}
Sia $f$ periodica di periodo $2\pi$ e analitica nella striscia $\lvert \operatorname{Im} z \rvert < a$, con $\lvert f(z) \rvert \le M$ in essa. Dimostra che $\lvert c_k \rvert \le M e^{-a \lvert k \rvert}$, che è la prima parte del @thm:tgi-geometric. Usa il teorema di Cauchy su un rettangolo con lati $[0, 2\pi]$ e $[0, 2\pi] \mp ib$, con $0 < b < a$.
:::

::: exercise exr:tgi-radix-3 {level=3}
Sia $N = 3M$.

1. Spezza la somma per $F_k$ secondo $j \bmod 3$ e dimostra che $F_k = A_k + \omega_N^{-k} B_k + \omega_N^{-2k} C_k$, dove $A$, $B$ e $C$ sono trasformate di lunghezza $M$.
2. Scrivi $F_k$, $F_{k + M}$ e $F_{k + 2M}$ per $0 \le k < M$ in termini di $A_k$, $\omega_N^{-k} B_k$, $\omega_N^{-2k} C_k$ e $\zeta = e^{-2\pi i/3}$.
3. Per $N = 3^{q}$ conta le moltiplicazioni per fattori di rotazione e dimostra che il costo totale è $O(N \log N)$.
:::

::: exercise exr:tgi-dct-half-length {level=3}
Sia $g$ un vettore reale di lunghezza $2n$ e poni $z_l = g_{2l} + i g_{2l + 1}$ per $l = 0, \dots, n - 1$. Siano $Z$, $E$ e $O$ le trasformate di lunghezza $n$ di $z$, dei campioni pari e dei campioni dispari di $g$.

1. Dimostra che $E_k = \frac{1}{2}(Z_k + \overline{Z_{n - k}})$ e $O_k = \frac{1}{2i}(Z_k - \overline{Z_{n - k}})$, con $Z_n = Z_0$.
2. Deduci che la trasformata $G$ di lunghezza $2n$ di $g$, e quindi la trasformata dei coseni della @prop:tgi-chebyshev-dct, costa una FFT complessa di lunghezza $n$ più $O(n)$ operazioni aggiuntive.
:::

::: exercise exr:tgi-skew {level=3}
Sia $D$ la matrice di derivazione spettrale della @prop:tgi-spectral-derivative per $N$ pari. Senza usare l'@eq:tgi-spectral-matrix, dimostra dall'@eq:tgi-spectral-transform che

1. $D$ è reale;
2. $D$ è antisimmetrica, $D^{\mathsf T} = -D$;
3. gli autovalori di $D$ sono $ik$ per $\lvert k \rvert < N/2$ e $0$, e $D$ ha rango $N - 2$.
:::

::: exercise exr:tgi-gauss {level=4 source=heideman1984}
Segui Heideman, Johnson e Burrus. Descrivi come Gauss nel 1805 calcolò l'interpolante trigonometrico di 12 osservazioni dell'asteroide Giunone suddividendole in gruppi, e scrivi il suo metodo come una suddivisione $N = N_1 N_2$ dell'@eq:tgi-split.
:::

::: exercise exr:tgi-fft-accuracy {level=4 source=higham2002}
Segui Higham. Dimostra il limite dell'@eq:tgi-fft-error per la FFT in base 2 nel modello standard, con fattori di rotazione calcolati con un errore al più $\mu$.
:::

## Approfondimenti

- I punti equispaziati sono la scelta peggiore per l'interpolazione polinomiale e la migliore per l'interpolazione trigonometrica. Che cosa c'è di diverso nei due problemi?
- La FFT ha reso economica la trasformata di Fourier nel 1965. Quali calcoli di oggi non sarebbero possibili con la somma diretta?
- L'aliasing non può essere eliminato dopo il campionamento. Che cosa dovrebbe fare un dispositivo che registra il suono prima di campionare?
- Piccolo progetto: scrivi un programma Go che legge le temperature orarie di una settimana, calcola l'interpolante trigonometrico, stampa l'entità dei coefficienti e trova l'istante della temperatura massima tra i campioni. Provvalo su dati generati da una funzione nota.
