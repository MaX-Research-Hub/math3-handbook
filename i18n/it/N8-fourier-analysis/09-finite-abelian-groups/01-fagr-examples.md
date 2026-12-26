---
title: Di nuovo la trasformata discreta
source: content/N8-fourier-analysis/09-finite-abelian-groups/01-fagr-examples.md
source_hash: "386b8975"
translator: agent
reviewed_by: ""
---

A2, *Algebra lineare avanzata*, definisce la trasformata discreta di Fourier di un vettore $x$ in $\mathbb{C}^N$ (@def:cip-dft) con la formula
$$ X_k = \frac{1}{\sqrt N} \sum_{j=0}^{N-1} e^{-2\pi i jk/N} x_j , \qquad k = 0, \dots, N - 1 . $$ {#eq:fagr-unitary}
Con il fattore $\frac{1}{\sqrt N}$ è un'applicazione unitaria (@prop:cip-dft-unitary). Per $x = (1, 2, 3, 4)$ dà $X = (5, -1 + i, -1, -1 - i)$, ed entrambi i vettori hanno lunghezza al quadrato $30$ (@ex:cip-dft-four).

Gli indici $j$ si vedono meglio come classi di resto modulo $N$, perché $e^{-2\pi i jk/N}$ non cambia quando $j$ o $k$ cresce di $N$. Quindi un vettore in $\mathbb{C}^N$ è una funzione su $\mathbb{Z}/N\mathbb{Z}$, e l'@eq:fagr-unitary la confronta con le onde $e^{2\pi i jk/N}$. Onde di questo tipo sono già apparse tre volte in questo libro:

- sulla circonferenza, $e^{in\theta}$ per ogni intero $n$;
- sulla retta, $e^{2\pi i x\xi}$ per ogni $\xi$ reale;
- su $\mathbb{Z}/N\mathbb{Z}$, $e^{2\pi i jk/N}$ per ogni classe $k$.

In ogni caso l'onda ha modulo $1$ e trasforma una somma in un prodotto, come in $e^{in(\theta + \eta)} = e^{in\theta} e^{in\eta}$. La prima domanda di questo capitolo è fino a che punto si estende questa proprietà. La Sezione 9.2 la prende come definizione di onda su un qualunque gruppo abeliano finito, e la Sezione 9.3 dimostra che ci sono sempre abbastanza onde. La Sezione 9.5 spiega i coseni del formato JPEG, di cui parla A1, *Algebra lineare*.

La seconda domanda è come calcolare. La definizione nell'@eq:fagr-unitary richiede $N$ prodotti per ciascuno dei $N$ valori di $k$.

::: algorithm alg:fagr-dft (La trasformata calcolata direttamente)
1. in ingresso numeri complessi $a_0, \dots, a_{N-1}$.
2. Memorizza le potenze $w_r = e^{-2\pi i r/N}$ per $r = 0, \dots, N - 1$.
3. Per ogni $k = 0, \dots, N - 1$ somma i prodotti $a_j w_r$ con $r = jk \bmod N$ per $j = 0, \dots, N - 1$, e chiama la somma $A_k$.
4. Restituisci $A_0, \dots, A_{N-1}$, dopo $N^2$ moltiplicazioni tra numeri complessi.
:::

```go file=examples/N8/fft/fft.go region=dft
A := make([]complex128, N)
for k := range N {
    for j := range N {
        A[k] += a[j] * w[j*k%N]
        count++
    }
}
return A, count
```

Per un secondo di suono con $44100$ campioni si tratta di circa $1.9 \cdot 10^9$ moltiplicazioni. La Sezione 9.6 trova un metodo più veloce.

Davanti alla somma si usano tre fattori diversi, quindi fissiamo subito il nostro. Gli algoritmi, come Mathlib, calcolano la somma senza fattore $A_k$. A2 prende $X_k = \frac{1}{\sqrt N} A_k$. Dalla Sezione 9.3 in poi, la trasformata di una funzione è una media, $\frac1N A_k$, come per i coefficienti di Fourier sulla circonferenza.

::: check chk:fagr-examples
1. Per $x = (1, 2, 3, 4)$, quali sono le somme senza fattore $A_k$ e le medie $\frac14 A_k$?
2. Quali due proprietà condividono le onde sulla circonferenza, sulla retta e su $\mathbb{Z}/N\mathbb{Z}$?
3. Quante moltiplicazioni richiede l'@alg:fagr-dft per $N = 1024$?
:::
