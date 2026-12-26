---
title: Somme di Fourier e trasformata discreta di Fourier
source: content/A2-advanced-linear-algebra/08-complex-inner-products/07-cip-fourier.md
source_hash: "efcb386b"
translator: agent
reviewed_by: ""
---

Le funzioni $e_k(x) = e^{ikx}$ sono ortonormali rispetto al prodotto scalare dell'@eq:cip-integral, come mostra l'@ex:cip-functions. Le coordinate di una funzione rispetto a esse sono i suoi coefficienti di Fourier. Campionate in $N$ punti, le funzioni $e_k$ diventano la base di Fourier di $\mathbb{C}^N$ della @fig:cip-opening, e le coordinate diventano la trasformata discreta di Fourier.

## Coefficienti di Fourier e somme di Fourier

Sia $f$ una funzione su $[0, 2\pi]$ per la quale l'integrale dell'@eq:cip-integral ha senso. I suoi [[fourier-coefficient|coefficienti di Fourier]] sono i prodotti scalari
$$ c_k = \langle e_k, f \rangle = \frac{1}{2\pi}\int_0^{2\pi} e^{-ikx}f(x)\,dx \qquad (k \in \mathbb{Z}) . $$ {#eq:cip-fourier-coefficient}
Il coniugato di $e_k$ è $e^{-ikx}$, quindi il segno meno nell'esponente deriva dal primo argomento. La [somma di Fourier]{.idx} di ordine $N$ è
$$ S_Nf = \sum_{k=-N}^{N} c_k\,e_k . $$
Per l'@eq:cip-projection, $S_Nf$ è la proiezione ortogonale di $f$ sul sottospazio generato da $e_{-N}, \dots, e_N$. Quindi, tra tutti i polinomi trigonometrici di grado al massimo $N$, $S_Nf$ è quello più vicino a $f$ rispetto alla lunghezza dell'@eq:cip-integral.

::: example ex:cip-sawtooth (Il dente di sega)
Sia $f(x) = (\pi - x)/2$ per $0 < x < 2\pi$. Letta come funzione periodica, $f$ è un dente di sega che salta di $\pi$ a ogni multiplo di $2\pi$. Allora $c_0 = 0$, e per $k \neq 0$ un'integrazione per parti dà
$$ c_k = -\frac{1}{4\pi}\int_0^{2\pi} x\,e^{-ikx}\,dx = -\frac{i}{2k} . $$
I termini per $k$ e $-k$ si combinano in un seno: $c_ke^{ikx} + c_{-k}e^{-ikx} = -\frac{i}{2k}(e^{ikx} - e^{-ikx}) = \frac{\sin kx}{k}$. Quindi
$$ S_Nf(x) = \sin x + \frac{\sin 2x}{2} + \dots + \frac{\sin Nx}{N} . $$
:::

La @fig:cip-fourier-sums disegna $S_1f$, $S_3f$ e $S_{10}f$. Le somme si avvicinano a $f$ al crescere di $N$, e tra i salti convergono a $f$. Presso ogni salto le somme superano il valore di circa il 9 percento del salto, per ogni $N$. Questo è il [fenomeno di Gibbs]{.idx}. La regione della sovraelongazione si restringe, quindi la sua quota dell'integrale di $|f - S_Nf|^2$ tende a 0.

::: figure fig:cip-fourier-sums {fig=a2-cip-fourier-sums width=0.95}
Le somme di Fourier $S_1f$, $S_3f$ e $S_{10}f$ (a colori) del dente di sega $f(x) = (\pi - x)/2$ (in grigio) su $[0, 2\pi]$. Ogni somma è la proiezione ortogonale di $f$ sui polinomi trigonometrici del suo grado. Presso i salti in $0$ e $2\pi$ le somme mostrano la sovraelongazione.
:::

Il dente di sega non è continuo, ma l'@eq:cip-integral ha comunque senso. Le dimostrazioni dell'@eq:cip-projection e della @prop:cip-bessel non usano la regola 3, quindi si applicano.

## La disuguaglianza di Bessel per i coefficienti di Fourier

Per ogni $N$ la lista $e_{-N}, \dots, e_N$ è ortonormale, quindi la @prop:cip-bessel dà
$$ \sum_{k=-N}^{N} |c_k|^2 \le \lVert f \rVert^2 = \frac{1}{2\pi}\int_0^{2\pi} |f(x)|^2\,dx . $$
Il maggiorante non dipende da $N$, quindi la serie $\sum_k |c_k|^2$ converge e $c_k \to 0$ quando $|k| \to \infty$.

Per il dente di sega, $|c_k|^2 = 1/(4k^2)$ e $\lVert f \rVert^2 = \frac{1}{2\pi}\int_0^{2\pi} \frac{(\pi - x)^2}{4}\,dx = \frac{\pi^2}{12}$. Nella @fig:cip-bessel-bars le somme dei $|c_k|^2$ restano sotto $\pi^2/12$ e vi si avvicinano. Per ogni $f$ di questo tipo le somme convergono a $\lVert f \rVert^2$. Questo è il [teorema di Parseval]{.idx}, la cui dimostrazione appartiene all'analisi. Per il dente di sega dà $2\sum_{k=1}^{\infty} \frac{1}{4k^2} = \frac{\pi^2}{12}$, cioè
$$ \sum_{k=1}^{\infty} \frac{1}{k^2} = \frac{\pi^2}{6} . $$

::: figure fig:cip-bessel-bars {fig=a2-cip-bessel-bars width=0.95}
La disuguaglianza di Bessel per il dente di sega. A sinistra: le barre $|c_k|^2 = 1/(4k^2)$ per $-8 \le k \le 8$, disegnate 10 volte più alte. A destra: le somme delle barre per $|k| \le N$ con $N = 1, \dots, 20$ (punti colorati, sulla stessa scala) restano sotto la linea tratteggiata a $\lVert f \rVert^2 = \pi^2/12$, e vi si avvicinano.
:::

## La base di Fourier di $\mathbb{C}^N$

Un computer memorizza un segnale come $N$ campioni $x = (x_0, \dots, x_{N-1})$ in $\mathbb{C}^N$, numerati da 0. Sia $\omega = e^{2\pi i/N}$, una radice $N$-esima primitiva dell'unità. Campioniamo $e_k$ negli $N$ punti $2\pi j/N$ e dividiamo per $\sqrt N$. Si ottiene il vettore $f_k$ con le componenti
$$ f_k(j) = \frac{\omega^{jk}}{\sqrt N} = \frac{e^{2\pi ijk/N}}{\sqrt N}, \qquad j = 0, \dots, N - 1 . $$
Poiché $\omega^N = 1$, i vettori $f_k$ e $f_{k+N}$ sono uguali, quindi ci sono $N$ vettori distinti $f_0, \dots, f_{N-1}$. La @fig:cip-opening li disegna per $N = 8$.

::: proposition prop:cip-dft-unitary (La base di Fourier è ortonormale) {lean="none: Mathlib has the discrete Fourier transform on ZMod N, but not the unitary matrix of the Fourier basis of C to the N"}
Per ogni $N \ge 1$, i vettori $f_0, \dots, f_{N-1}$ formano una base ortonormale di $\mathbb{C}^N$. Quindi la matrice $U$ di dimensione $N \times N$ con elementi $U_{jk} = \omega^{jk}/\sqrt N$, le cui colonne sono gli $f_k$, è unitaria.
:::

::: proof
Per l'@eq:cip-standard,
$$ \langle f_j, f_k \rangle = \frac1N\sum_{m=0}^{N-1} \overline{\omega^{mj}}\,\omega^{mk} = \frac1N\sum_{m=0}^{N-1} q^m, \qquad q = \omega^{k - j} , $$
poiché $\overline{\omega} = \omega^{-1}$. Se $j = k$, allora $q = 1$ e la somma è $N$, quindi $\langle f_k, f_k \rangle = 1$. Se $j \neq k$, allora $0 < |k - j| < N$, quindi $q \neq 1$, mentre $q^N = 1$. La somma geometrica è $(q^N - 1)/(q - 1) = 0$. Quindi la lista è ortonormale. Una lista ortonormale di $N$ vettori in $\mathbb{C}^N$ è una base, e la matrice delle sue colonne è unitaria per il criterio 6 del @thm:cip-unitary-equivalent.
:::

## La trasformata discreta di Fourier

::: definition def:cip-dft (Trasformata discreta di Fourier)
La **trasformata discreta di Fourier** di $x$ in $\mathbb{C}^N$ è il vettore $X = U^*x$ delle sue coordinate nella base di Fourier:
$$ X_k = \langle f_k, x \rangle = \frac{1}{\sqrt N}\sum_{j=0}^{N-1} e^{-2\pi ijk/N}\,x_j, \qquad k = 0, \dots, N - 1 . $$
:::

::: lean def:cip-dft
:::

La coordinata $X_k$ misura quanto dell'onda $f_k$ è contenuto nel segnale. Poiché $U$ è unitaria, la trasformata inversa è $x = UX = \sum_k X_kf_k$, con il segno più nell'esponente. Per l'@eq:cip-parseval la trasformata conserva lunghezze e prodotti scalari: $\lVert X \rVert = \lVert x \rVert$ e $\langle X, Y \rangle = \langle x, y \rangle$.

::: example ex:cip-dft-four (Una trasformata di ordine 4)
Per $N = 4$, $\omega = i$ e $\sqrt N = 2$. Prendiamo $x = (1, 2, 3, 4)$. Le potenze $e^{-2\pi ijk/4} = (-i)^{jk}$ danno
$$ X_0 = \tfrac12(1 + 2 + 3 + 4) = 5, \qquad X_1 = \tfrac12(1 - 2i - 3 + 4i) = -1 + i , $$
$$ X_2 = \tfrac12(1 - 2 + 3 - 4) = -1, \qquad X_3 = \tfrac12(1 + 2i - 3 - 4i) = -1 - i . $$
Come verifica, $\lVert X \rVert^2 = 25 + 2 + 1 + 2 = 30 = 1 + 4 + 9 + 16 = \lVert x \rVert^2$.
:::

::: check chk:cip-dft-constant
Trova la trasformata discreta di Fourier del vettore costante $x = (1, 1, \dots, 1)$ di $\mathbb{C}^N$.
:::

Molti programmi, numpy tra questi, non inseriscono alcun fattore nella trasformata e $1/N$ nell'inversa. La loro trasformata è $\sqrt N\,X$, e la sua matrice non è unitaria. La nostra forma, con $1/\sqrt N$ da entrambe le parti, è l'unica scala che rende la trasformata unitaria.

## Calcolo della trasformata

La formula della @def:cip-dft calcola ogni $X_k$ come un prodotto scalare di lunghezza $N$.

::: algorithm alg:cip-dft (Trasformata discreta di Fourier)
1. ingressi: un vettore $x = (x_0, \dots, x_{N-1})$ di $\mathbb{C}^N$
2. per $m = 0, \dots, N - 1$:
3. | $w_m \leftarrow e^{-2\pi im/N}/\sqrt N$
4. per $k = 0, \dots, N - 1$:
5. | $X_k \leftarrow \sum_{j=0}^{N-1} w_{jk \bmod N}\,x_j$
6. restituisci $X$
:::

Il passo 5 usa $\omega^{-jk} = \omega^{-(jk \bmod N)}$, quindi le $N$ radici del passo 3 sono tutte le potenze di cui la somma ha bisogno. La funzione Go `DFT` segue i passi.

```go file=examples/A2/fourier/fourier.go region=dft
n := len(x)
w := make([]complex128, n) // w[m] = exp(-2 pi i m/N)/sqrt N
for m := range w {
    w[m] = cmplx.Rect(1/math.Sqrt(float64(n)), -2*math.Pi*float64(m)/float64(n))
}
X := make([]complex128, n)
for k := 0; k < n; k++ {
    var sum complex128
    for j := 0; j < n; j++ {
        sum += w[j*k%n] * x[j] // conj(f_k(j)) x_j
    }
    X[k] = sum
}
return X
```

Il test verifica che $U^*U = I$ per $N \le 32$ e l'@ex:cip-dft-four. La funzione costa $N^2$ moltiplicazioni complesse, circa $2 \times 10^9$ per un secondo di suono a 44100 campioni al secondo. La trasformata rapida di Fourier di Cooley e Tukey [@cooley1965] richiede circa $N\log_2 N$ prodotti quando $N$ è una potenza di 2. L'@exr:cip-fft la deriva.
