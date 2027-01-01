---
title: Interpolazione di dati periodici
source: content/C1-numerical-analysis/05-trigonometric-fft/01-tgi-interpolation.md
source_hash: "17b20b8d"
translator: agent
reviewed_by: ""
---

Una stazione meteorologica registra la temperatura ogni 3 ore, quindi ha $N = 8$ valori al giorno. I dati si ripetono, più o meno, da un giorno all'altro. Per stimare la temperatura alle 10:00, o l'istante del massimo giornaliero, vogliamo una funzione periodica e liscia che passi per gli 8 valori. Riscala la giornata a $[0, 2\pi)$ e poni
$$ x_j = \frac{2\pi j}{N}, \qquad f_j = f(x_j), \qquad j = 0, \dots, N - 1 . $$ {#eq:tgi-points}
Cerchiamo l'interpolante tra le combinazioni delle onde $e^{ikx} = \cos kx + i \sin kx$.

## Quali onde

Sia $\omega = \omega_N = e^{2\pi i/N}$, come in A2. Nei punti, $e^{ikx_j} = \omega^{jk}$. Poiché $\omega^{N} = 1$, le onde $e^{ikx}$ e $e^{i(k + N)x}$ hanno gli stessi valori in tutti gli $N$ punti. Quindi sui punti si distinguono solo $N$ onde, e servono proprio $N$ coefficienti. Prendi le $N$ onde di frequenza più bassa, quelle con $\lvert k \rvert \le N/2$. Per $N$ dispari sono esattamente $N$ onde. Per $N$ pari ce n'è una in più: $e^{iNx/2}$ e $e^{-iNx/2}$ coincidono nei punti, perché lì valgono entrambe $(-1)^{j}$. Teniamo la loro media, $\cos(Nx/2)$.

I coefficienti si ricavano dai campioni. Il coefficiente di Fourier esatto (@eq:cip-fourier-coefficient) è $c_k = \frac{1}{2\pi} \int_0^{2\pi} f(x) e^{-ikx} \, dx$. La regola dei trapezi con gli $N$ punti, che per una funzione periodica assegna lo stesso peso $2\pi/N$ a ogni punto, lo sostituisce con
$$ \tilde{c}_k = \frac{1}{N} \sum_{j = 0}^{N - 1} f_j \, \omega^{-jk} = \frac{F_k}{N}, \qquad F_k = \sum_{j = 0}^{N - 1} f_j \, \omega^{-jk} . $$ {#eq:tgi-coefficients}
Il vettore $(F_0, \dots, F_{N - 1})$ è la [[discrete-fourier-transform|trasformata discreta di Fourier]] di $f$ senza il fattore $1/\sqrt{N}$ della @def:cip-dft: $F_k = \sqrt{N} X_k$. La maggior parte dei programmi, il nostro pacchetto Go compreso, usa questa forma non normalizzata. Chiamiamo $\tilde{c}_k$ i coefficienti di Fourier discreti. Sono periodici in $k$, $\tilde{c}_{k + N} = \tilde{c}_k$, quindi $\tilde{c}_{-k} = \tilde{c}_{N - k}$.

::: proposition prop:tgi-inverse (La trasformata inversa)
Per ogni vettore $f \in \mathbb{C}^{N}$,
$$ f_j = \sum_{k = 0}^{N - 1} \tilde{c}_k \, \omega^{jk} = \frac{1}{N} \sum_{k = 0}^{N - 1} F_k \, \omega^{jk}, \qquad j = 0, \dots, N - 1 . $$ {#eq:tgi-inverse}
L'inversa è anche una trasformata diretta: $f = \frac{1}{N} \overline{G}$, dove $G$ è la trasformata del vettore $\overline{F}$.
:::

::: proof
Per la @prop:cip-dft-unitary la matrice $U$ con elementi $\omega^{jk}/\sqrt{N}$ è unitaria, e $F = \sqrt{N} \, U^{*} f$. Quindi $f = U U^{*} f = \frac{1}{\sqrt{N}} U F$, che è l'@eq:tgi-inverse. Per la seconda affermazione, $G_j = \sum_k \overline{F_k} \, \omega^{-jk}$, quindi $\overline{G_j} = \sum_k F_k \, \omega^{jk} = N f_j$.
:::

::: lean prop:tgi-inverse
:::

Quindi un programma per la trasformata diretta calcola anche l'inversa, con due coniugazioni e una divisione per $N$.

## L'interpolante

::: definition def:tgi-interpolant (Interpolante trigonometrico)
Siano $f_0, \dots, f_{N - 1}$ i campioni nei punti dell'@eq:tgi-points. Per $N = 2n + 1$ dispari l'**interpolante trigonometrico** è
$$ p(x) = \sum_{k = -n}^{n} \tilde{c}_k \, e^{ikx} . $$
Per $N = 2n$ pari è
$$ p(x) = \sum_{k = -n + 1}^{n - 1} \tilde{c}_k \, e^{ikx} + \tilde{c}_n \cos nx . $$ {#eq:tgi-interpolant}
In entrambi i casi $\tilde{c}_k$ è dato dall'@eq:tgi-coefficients.
:::

::: lean def:tgi-interpolant
:::

Indichiamo con $\mathcal{T}_N$ lo spazio generato dalle onde della definizione: $e^{ikx}$ con $\lvert k \rvert \le n$ per $N$ dispari, e $e^{ikx}$ con $\lvert k \rvert < n$ insieme a $\cos nx$ per $N$ pari. In entrambi i casi ha dimensione $N$.

::: theorem thm:tgi-interpolant (Interpolazione trigonometrica)
L'interpolante trigonometrico $p$ soddisfa $p(x_j) = f_j$ per $j = 0, \dots, N - 1$, ed è l'unica funzione in $\mathcal{T}_N$ con questi valori. Se tutti gli $f_j$ sono reali, allora $p(x)$ è reale per ogni $x$ reale.
:::

::: proof
In $x_j$ si ha $e^{ikx_j} = \omega^{jk}$, e per $N$ pari anche $\cos nx_j = (-1)^{j} = \omega^{jn}$. Ogni indice $k$ nella somma della definizione è congruo modulo $N$ a esattamente un indice in $\{0, \dots, N - 1\}$, e sia $\omega^{jk}$ sia $\tilde{c}_k$ dipendono solo da $k$ modulo $N$. Quindi $p(x_j) = \sum_{k = 0}^{N - 1} \tilde{c}_k \, \omega^{jk} = f_j$ per la @prop:tgi-inverse.

L'applicazione che manda una funzione di $\mathcal{T}_N$ nei suoi $N$ valori nei punti è lineare da uno spazio di dimensione $N$ a $\mathbb{C}^{N}$. Abbiamo appena visto che è suriettiva, quindi è anche iniettiva, e l'interpolante in $\mathcal{T}_N$ è unico.

Per $f_j$ reali, $\overline{\tilde{c}_k} = \frac{1}{N} \sum_j f_j \, \omega^{jk} = \tilde{c}_{-k}$. Quindi i termini per $k$ e $-k$ sono coniugati e la loro somma è reale, il termine $k = 0$ è reale, e per $N$ pari il coefficiente $\tilde{c}_n = \frac{1}{N} \sum_j (-1)^{j} f_j$ è reale.
:::

::: lean thm:tgi-interpolant
:::

Per dati reali la coppia di termini $k$ e $-k$ è $2 \operatorname{Re}(\tilde{c}_k e^{ikx}) = a_k \cos kx + b_k \sin kx$ con $a_k = 2 \operatorname{Re} \tilde{c}_k$ e $b_k = -2 \operatorname{Im} \tilde{c}_k$. Quindi $p$ è una somma di coseni e seni, con il coseno di frequenza più alta dimezzato, nel senso che il suo coefficiente è $\tilde{c}_n$ e non $2\tilde{c}_n$.

::: example ex:tgi-four (Quattro campioni)
Prendi $N = 4$ e $f = (1, 2, 3, 4)$. Qui $\omega = i$, e l'@eq:tgi-coefficients dà $F = (10, -2 + 2i, -2, -2 - 2i)$, quindi $\tilde{c}_0 = \frac{5}{2}$, $\tilde{c}_1 = -\frac{1}{2} + \frac{1}{2} i$, $\tilde{c}_2 = -\frac{1}{2}$ e $\tilde{c}_{-1} = \tilde{c}_3 = -\frac{1}{2} - \frac{1}{2} i$. Allora
$$ p(x) = \frac{5}{2} - \cos x - \sin x - \frac{1}{2} \cos 2x . $$
In $x = 0, \frac{\pi}{2}, \pi, \frac{3\pi}{2}$ assume i valori $1, 2, 3, 4$.
:::

La funzione Go `DFT` calcola l'@eq:tgi-coefficients con la somma diretta, con una tabella delle $N$ potenze $\omega^{-m}$:

```go file=examples/C1/fourier/fourier.go region=dft
n := len(f)
w := make([]complex128, n) // w[m] = exp(-2 pi i m/N)
for m := range w {
    w[m] = cmplx.Rect(1, -2*math.Pi*float64(m)/float64(n))
}
F := make([]complex128, n)
for k := 0; k < n; k++ {
    var s complex128
    for j := 0; j < n; j++ {
        s += f[j] * w[j*k%n]
    }
    F[k] = s
}
return F
```

Nella @fig:tgi-opening i campioni di $e^{\sin 2x}$ vengono trasformati in questo modo, e poi $p$ viene valutato su una griglia fitta. L'interpolante è diverso dal polinomio interpolatore del Capitolo 3 negli stessi punti: è periodico, e il suo errore diminuisce rapidamente al crescere di $N$. La @sec:tgi-aliasing spiega perché.

Un caso contrario mostra perché il termine di grado massimo deve essere un coseno. Per $N = 2n$ pari, sostituisci $\cos nx$ con $\sin nx$. Nei punti $\sin nx_j = \sin \pi j = 0$, quindi il nuovo spazio contiene una funzione che si annulla in tutti i punti e l'interpolazione non è più unica. Se sostituisci $\cos nx$ con $e^{inx}$, l'interpolazione torna unica, ma l'interpolante di dati reali non è reale: per $f = (1, -1, 1, -1)$ è $e^{2ix}$ e non $\cos 2x$.

::: pitfall pit:tgi-index-order
Un programma FFT restituisce $F_0, \dots, F_{N - 1}$, e l'elemento con indice $k > N/2$ appartiene alla frequenza $k - N$. Se sommi $\sum_{k = 0}^{N - 1} \tilde{c}_k e^{ikx}$ con gli indici così come sono memorizzati, il risultato assume comunque i valori $f_j$ nei punti, ma tra un punto e l'altro oscilla moltissimo con frequenze fino a $N - 1$. Leggi l'indice $k$ come $k - N$ per $k > N/2$, e dimezza il coseno per $k = N/2$.
:::

::: check chk:tgi-interpolation
1. Trova l'interpolante dei campioni $(3, 0, 0)$ per $N = 3$.
2. Per $N$ pari, dimostra che $\tilde{c}_{N/2}$ è la media alternata $\frac{1}{N} \sum_j (-1)^{j} f_j$.
3. Qual è la dimensione di $\mathcal{T}_6$, e quali onde la generano?
:::
