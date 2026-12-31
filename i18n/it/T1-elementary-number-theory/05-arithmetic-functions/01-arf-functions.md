---
title: Funzioni aritmetiche
source: content/T1-elementary-number-theory/05-arithmetic-functions/01-arf-functions.md
source_hash: "28c7a294"
translator: agent
reviewed_by: ""
---

Quanti divisori ha $n$, qual è la loro somma, quanti numeri fino a $n$ sono coprimi con $n$? Ogni domanda definisce una funzione di $n$.

::: definition def:arf-arithmetic-function (Funzione aritmetica)
Una **funzione aritmetica** è una funzione $f$ dagli interi positivi ai numeri complessi.
:::

La maggior parte delle nostre funzioni assume valori interi. In questo capitolo $d \mid n$ sotto una somma o un prodotto significa che $d$ percorre i divisori positivi di $n$, e $p$ indica sempre un primo.

## Le funzioni dei divisori

I primi esempi contano e sommano i divisori di $n$. La **funzione dei divisori** $\tau(n)$ è il numero dei divisori positivi di $n$, e la **funzione somma dei divisori** $\sigma(n)$ è la loro somma:
$$
\tau(n) = \sum_{d \mid n} 1, \qquad \sigma(n) = \sum_{d \mid n} d, \qquad \sigma_k(n) = \sum_{d \mid n} d^k .
$$
La terza funzione somma le potenze $k$-esime, quindi $\tau = \sigma_0$ e $\sigma = \sigma_1$. Per esempio i divisori di 12 sono $1, 2, 3, 4, 6, 12$, quindi $\tau(12) = 6$, $\sigma(12) = 28$ e $\sigma_2(12) = 1 + 4 + 9 + 16 + 36 + 144 = 210$. Alcuni testi scrivono $d(n)$ al posto di $\tau(n)$.

Per la @prop:pc-divisors, i divisori di $n = p_1^{a_1} \cdots p_r^{a_r}$ sono i prodotti $p_1^{b_1} \cdots p_r^{b_r}$ con $0 \leq b_i \leq a_i$. Quindi $\tau(n) = (a_1 + 1) \cdots (a_r + 1)$, come F1 ti ha chiesto di dimostrare nell'@exr:pc-divisor-count. La @sec:arf-multiplicative dimostra questa formula e quella per $\sigma$ in un modo che vale per molte funzioni insieme.

## Contare i fattori primi

Due funzioni contano i fattori primi di $n$. Sia $\omega(n)$ il numero dei primi distinti che dividono $n$, e $\Omega(n)$ il numero dei fattori primi contati con la loro multiplicità. Per $n = p_1^{a_1} \cdots p_r^{a_r}$,
$$
\omega(n) = r, \qquad \Omega(n) = a_1 + \dots + a_r .
$$
Quindi $\omega(12) = 2$ e $\Omega(12) = 3$, poiché $12 = 2 \cdot 2 \cdot 3$. Vale sempre $\omega(n) \leq \Omega(n)$, con uguaglianza esattamente quando nessun quadrato maggiore di 1 divide $n$. Un $n$ di questo tipo si dice privo di quadrati. I numeri $1, 2, 3, 5, 6, 7, 10, 11$ sono privi di quadrati, mentre $4, 8, 9, 12$ non lo sono.

## Le funzioni di Möbius, Liouville e von Mangoldt

Le tre funzioni seguenti sembrano strane a prima vista. A che cosa servono diventa chiaro nella @sec:arf-mobius e nel Capitolo 10.

::: definition def:arf-mobius (La funzione di Möbius)
Per un intero positivo $n$ poni
$$
\mu(n) = \begin{cases} 1 & \text{se } n = 1, \\ (-1)^r & \text{se } n = p_1 p_2 \cdots p_r \text{ con i primi distinti } p_i, \\ 0 & \text{se } p^2 \mid n \text{ per qualche primo } p. \end{cases}
$$
:::

Questa $\mu$ è la **funzione di Möbius**. È 0 sui numeri che non sono privi di quadrati, e su un $n$ privo di quadrati vale $(-1)^{\omega(n)}$. Quindi $\mu(2) = \mu(3) = -1$, $\mu(6) = 1$, $\mu(4) = 0$ e $\mu(30) = -1$. La @fig:arf-mobius nella @sec:arf-mobius mostra i suoi valori fino a 100.

La **funzione di Liouville** è $\lambda(n) = (-1)^{\Omega(n)}$. Coincide con $\mu$ sui numeri privi di quadrati, ma non è mai 0: $\lambda(4) = 1$ e $\lambda(12) = -1$. La **funzione di von Mangoldt** è
$$
\Lambda(n) = \begin{cases} \log p & \text{se } n = p^k \text{ per un primo } p \text{ e qualche } k \geq 1, \\ 0 & \text{altrimenti.} \end{cases}
$$
Qui $\log$ è il logaritmo naturale. Quindi $\Lambda(8) = \log 2$, $\Lambda(9) = \log 3$ e $\Lambda(12) = 0$. La somma di $\Lambda(n)$ per $n \leq x$ misura i primi fino a $x$, e il Capitolo 10 la usa per dimostrare le stime di Chebyshev.

La tabella elenca le funzioni di questa sezione per $n \leq 12$.

| $n$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $\tau(n)$ | 1 | 2 | 2 | 3 | 2 | 4 | 2 | 4 | 3 | 4 | 2 | 6 |
| $\sigma(n)$ | 1 | 3 | 4 | 7 | 6 | 12 | 8 | 15 | 13 | 18 | 12 | 28 |
| $\varphi(n)$ | 1 | 1 | 2 | 2 | 4 | 2 | 6 | 4 | 6 | 4 | 10 | 4 |
| $\omega(n)$ | 0 | 1 | 1 | 1 | 1 | 2 | 1 | 1 | 1 | 2 | 1 | 2 |
| $\Omega(n)$ | 0 | 1 | 1 | 2 | 1 | 2 | 1 | 3 | 2 | 2 | 1 | 3 |
| $\mu(n)$ | 1 | $-1$ | $-1$ | 0 | $-1$ | 1 | $-1$ | 0 | 0 | 1 | $-1$ | 0 |
| $\lambda(n)$ | 1 | $-1$ | $-1$ | 1 | $-1$ | 1 | $-1$ | $-1$ | 1 | 1 | $-1$ | $-1$ |
| $\Lambda(n)$ | 0 | $\log 2$ | $\log 3$ | $\log 2$ | $\log 5$ | 0 | $\log 7$ | $\log 2$ | $\log 3$ | 0 | $\log 11$ | 0 |

Altre tre funzioni sono semplici ma utili nella @sec:arf-convolution. Scrivi $\mathbf{1}$ per la funzione costante $\mathbf{1}(n) = 1$, $\mathrm{id}$ per l'identità $\mathrm{id}(n) = n$, e $\varepsilon$ per la funzione con $\varepsilon(1) = 1$ e $\varepsilon(n) = 0$ per $n > 1$.

::: example ex:arf-360 (Tutte le funzioni per 360)
Prendi $n = 360 = 2^3 \cdot 3^2 \cdot 5$. I divisori sono $2^a 3^b 5^c$ con $a \leq 3$, $b \leq 2$, $c \leq 1$, quindi $\tau(360) = 4 \cdot 3 \cdot 2 = 24$. Sviluppando il prodotto $(1 + 2 + 4 + 8)(1 + 3 + 9)(1 + 5)$ si ottiene ogni divisore una volta, quindi $\sigma(360) = 15 \cdot 13 \cdot 6 = 1170$. Inoltre $\varphi(360) = 360 \cdot \frac12 \cdot \frac23 \cdot \frac45 = 96$, $\omega(360) = 3$, $\Omega(360) = 6$, $\mu(360) = 0$ poiché $4 \mid 360$, $\lambda(360) = 1$ e $\Lambda(360) = 0$ poiché 360 non è una potenza di un primo.
:::

Per tabulare queste funzioni fino a $N$, l'@alg:arf-sieve nella sezione successiva evita di scomporre ogni $n$.

::: check chk:arf-functions
1. Calcola $\tau$, $\sigma$, $\mu$ e $\lambda$ per 30, 32 e 45.
2. Dimostra che $\mu(n) = \lambda(n)$ quando $n$ è privo di quadrati, e che $\mu(n)^2 = 1$ esattamente in quel caso.
3. Per quali $n$ è $\Lambda(n) = \log n$?
:::
