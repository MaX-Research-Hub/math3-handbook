---
title: Serie di Fourier e sistema di Haar
source: content/N7-functional-analysis/02-hilbert-spaces/06-hilb-fourier.md
source_hash: "ea8d3407"
translator: agent
reviewed_by: ""
---

In A2 abbiamo ricavato dalla disuguaglianza di Bessel che $\sum_k 1/k^2 \le \pi^2/6$, e abbiamo previsto l'uguaglianza (@ex:cip-sawtooth). Questa sezione la dimostra con l'identità di Parseval, e poi costruisce il sistema di Haar di funzioni a gradini.

Prendi $f(x) = x$ su $[-\pi, \pi]$ e il prodotto scalare $\langle f, g \rangle = \frac{1}{2\pi} \int_{-\pi}^{\pi} \overline{f} g$. Con $e_n(x) = e^{i n x}$, un'integrazione per parti dà $\langle e_0, f \rangle = 0$ e
$$ c_n = \langle e_n, f \rangle = \frac{1}{2\pi} \int_{-\pi}^{\pi} x e^{-i n x} \, dx = \frac{(-1)^n i}{n} \qquad (n \ne 0) . $$
I termini per $n$ e $-n$ si combinano in un seno, e la somma di Fourier di grado $N$ è
$$ S_N(x) = \sum_{0 < |n| \le N} c_n e^{i n x} = 2 \sum_{n = 1}^{N} \frac{(-1)^{n+1}}{n} \sin n x . $$
Il riquadro sinistro della @fig:hilb-fourier mostra $S_1$, $S_3$ e $S_{10}$. Per il @thm:hilb-decomposition, l'errore quadratico è $\lVert x - S_N \rVert^2 = \lVert x \rVert^2 - \sum_{0 < |n| \le N} |c_n|^2 = \frac{\pi^2}{3} - 2 \sum_{n \le N} \frac{1}{n^2}$. Vale $1.290$ per $N = 1$, $0.568$ per $N = 3$ e $0.190$ per $N = 10$.

::: figure fig:hilb-fourier {fig=n7-hilb-fourier width=0.95}
A sinistra: la funzione $x$ su $[-\pi, \pi]$ (nero) e le sue somme di Fourier $S_1$, $S_3$ e $S_{10}$. Ogni somma vale $0$ in $\pm \pi$, e vicino a $\pm \pi$ le somme superano la funzione. A destra: la funzione $x^2$ e le sue somme di Fourier di grado $1$ e $3$, che le sono vicine su tutto l'intervallo.
:::

## Il sistema trigonometrico è completo

::: theorem thm:hilb-trig-complete (Il sistema trigonometrico)
Le funzioni $e_n(x) = e^{i n x}$, $n \in \mathbb{Z}$, formano un sistema ortonormale completo di $L^2[-\pi, \pi]$ con il prodotto scalare $\langle f, g \rangle = \frac{1}{2\pi} \int_{-\pi}^{\pi} \overline{f} g$.
:::

::: proof
L'ortonormalità è un integrale immediato. Per la completezza, approssima $f$ in $L^2$ con una funzione continua a supporto compatto, modificala in modo che si annulli in $\pm \pi$, e approssima il risultato uniformemente con un polinomio trigonometrico (@cor:sw-trigonometric). L'@exr:hilb-trig-complete dà i dettagli.
:::

::: lean thm:hilb-trig-complete
:::

Per il @thm:hilb-parseval, ogni $f \in L^2[-\pi, \pi]$ è la somma della sua serie di Fourier nella norma di $L^2$, e $\lVert f \rVert^2 = \sum_{n \in \mathbb{Z}} |\langle e_n, f \rangle|^2$.

::: proposition prop:hilb-basel (La somma dei quadrati inversi)
$$ \sum_{n = 1}^{\infty} \frac{1}{n^2} = \frac{\pi^2}{6} . $$
:::

::: proof
Applica l'identità di Parseval a $f(x) = x$. I coefficienti sono $c_0 = 0$ e $|c_n|^2 = \frac{1}{n^2}$ per $n \ne 0$, e $\lVert f \rVert^2 = \frac{1}{2\pi} \int_{-\pi}^{\pi} x^2 \, dx = \frac{\pi^2}{3}$. Quindi $\frac{\pi^2}{3} = \sum_{n \ne 0} \frac{1}{n^2} = 2 \sum_{n \ge 1} \frac{1}{n^2}$.
:::

::: lean prop:hilb-basel
:::

Gli stessi passaggi con $x^2$, i cui coefficienti sono $c_0 = \frac{\pi^2}{3}$ e $c_n = \frac{2 (-1)^n}{n^2}$, danno $\sum 1/n^4 = \pi^4/90$ nell'@exr:hilb-basel-four.

## Convergenza in $L^2$ e punto per punto

La convergenza in $L^2$ dice poco sui singoli punti. In $x = \pi$ ogni $S_N$ vale $0$, mentre $f(\pi) = \pi$. In $x = \frac{\pi}{2}$ le somme danno $2 (1 - \frac13 + \frac15 - \dots) = \frac{\pi}{2}$, la serie di Leibniz, quindi lì la serie converge a $f$. N3 ha mostrato, con il teorema di Baire, che la serie di Fourier di una certa funzione continua diverge in $0$ (@cor:baire-fourier-divergence). Un volume successivo, sull'analisi di Fourier, studia la convergenza punto per punto.

## Il sistema di Haar

Le serie di Fourier usano onde lisce, e un salto di $f$ si diffonde su tutti i coefficienti. Il sistema di Haar usa invece gradini. Sia $\psi = \mathbf{1}_{[0, 1/2)} - \mathbf{1}_{[1/2, 1)}$ su $[0, 1]$. Per $j \ge 0$ e $0 \le k < 2^j$, poni
$$ \psi_{j,k}(x) = 2^{j/2} \, \psi(2^j x - k) . $$
Così $\psi_{j,k}$ vale $2^{j/2}$ nella metà sinistra e $-2^{j/2}$ nella metà destra dell'intervallo $[k 2^{-j}, (k + 1) 2^{-j})$, e $0$ altrove. Il sistema di Haar è la costante $1$ insieme a tutte le $\psi_{j,k}$. La @fig:hilb-haar mostra le sue prime otto funzioni.

::: figure fig:hilb-haar {fig=n7-hilb-haar width=0.95}
Le prime otto funzioni del sistema di Haar su $[0, 1]$: la costante $1$ e le funzioni $\psi_{j,k}$ dei livelli $j = 0, 1, 2$, con le altezze $\pm 1$, $\pm \sqrt 2$ e $\pm 2$. Generano le funzioni a gradini con $8$ gradini uguali.
:::

Due funzioni di Haar dello stesso livello hanno supporti disgiunti. Per due livelli $j < j'$, la funzione $\psi_{j,k}$ è costante sul supporto di $\psi_{j',k'}$, e $\psi_{j',k'}$ ha integrale $0$. Quindi il sistema di Haar è ortogonale, e $\int \psi_{j,k}^2 = 2^j \cdot 2^{-j} = 1$ lo rende ortonormale.

::: proposition prop:hilb-haar-complete (Il sistema di Haar è completo)
Il sistema di Haar è un sistema ortonormale completo di $L^2[0, 1]$. Per ogni $n$, sia $V_n$ lo spazio delle funzioni a gradini che sono costanti su ogni intervallo $[m 2^{-n}, (m + 1) 2^{-n})$. È lo spazio generato da $1$ e dalle $\psi_{j,k}$ con $j < n$, e la proiezione $P_{V_n} f$ sostituisce $f$ con il suo valore medio su ciascuno di questi intervalli.
:::

::: lean prop:hilb-haar-complete
:::

L'@exr:hilb-haar-complete dà la dimostrazione. Le funzioni $1$ e $\psi_{j,k}$ con $j < n$ sono $2^n$ vettori ortonormali di $V_n$, e l'unione dei $V_n$ è densa.

::: example ex:hilb-haar-x (La serie di Haar di $x$)
Sia $f(x) = x$. Allora $\langle 1, f \rangle = \frac12$ e $\langle \psi_{0,0}, f \rangle = \int_0^{1/2} x \, dx - \int_{1/2}^1 x \, dx = \frac18 - \frac38 = -\frac14$. Quindi $P_{V_1} f = \frac12 - \frac14 \psi_{0,0}$, che vale $\frac14$ su $[0, \frac12)$ e $\frac34$ su $[\frac12, 1)$, i due valori medi. Allo stesso modo, $\langle \psi_{j,k}, f \rangle = -\frac14 \, 2^{-3j/2}$, e l'identità di Parseval lo conferma:
$$ \frac14 + \sum_{j \ge 0} 2^j \cdot \frac{1}{16} \, 2^{-3j} = \frac14 + \frac{1}{16} \cdot \frac43 = \frac13 = \int_0^1 x^2 \, dx . $$
Su un gradino di lunghezza $h$ la media del quadrato di $x$ meno il suo valore medio è $\frac{h^2}{12}$, quindi $\lVert f - P_{V_n} f \rVert^2 = \frac{4^{-n}}{12}$.
:::

::: check chk:hilb-fourier
1. Trova i coefficienti di Fourier di $f = \mathbf{1}_{[0, \pi]}$ su $[-\pi, \pi]$, e usa l'identità di Parseval per trovare $\sum_{n \text{ dispari}, \, n > 0} \frac{1}{n^2}$.
2. Trova i coefficienti di Haar di $f = \mathbf{1}_{[0, 1/4)}$, e verifica l'identità di Parseval.
3. Le somme di Fourier di $x$ valgono tutte $0$ in $x = \pi$. Perché questo non contraddice $S_N \to f$ in $L^2$?
:::
