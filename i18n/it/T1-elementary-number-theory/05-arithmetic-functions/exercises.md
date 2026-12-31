---
title: Esercizi
source: content/T1-elementary-number-theory/05-arithmetic-functions/exercises.md
source_hash: "5e85a638"
translator: agent
reviewed_by: ""
---

::: exercise exr:arf-compute {level=1}
Calcola $\tau(n)$, $\sigma(n)$, $\varphi(n)$ e $\mu(n)$ per $n = 210$, $1024$ e $2025$.
:::

::: exercise exr:arf-sigma-odd {level=1}
Dimostra che $\sigma(n)$ è dispari se e solo se $n$ è un quadrato o il doppio di un quadrato. Esamina $\sigma(p^a)$ per $p$ dispari e per $p = 2$.
:::

::: exercise exr:arf-convolution-12 {level=2}
Calcola $(\mu * \tau)(12)$ e $(\varphi * \sigma)(12)$ dalla definizione. Poi spiega il primo valore con l'@ex:arf-convolution-examples, e verifica il secondo con i valori in 4 e 3.
:::

::: exercise exr:arf-amicable {level=2}
Thābit ibn Qurra, nel nono secolo, diede questa regola. Sia $k \geq 2$, e siano $p = 3 \cdot 2^{k-1} - 1$, $q = 3 \cdot 2^k - 1$ e $r = 9 \cdot 2^{2k-1} - 1$ tutti primi. Dimostra che $2^k p q$ e $2^k r$ formano una coppia amichevole. Trova le coppie per $k = 2$ e $k = 4$, e dimostra che la regola non funziona per $k = 3$.
:::

::: exercise exr:arf-inverse-completely {level=2}
Sia $f$ moltiplicativa. Dimostra che $f$ è completamente moltiplicativa se e solo se $f^{-1} = \mu f$, il prodotto puntuale. Deduci che l'inverso di $\lambda$ è $\mu^2$.
:::

::: exercise exr:arf-liouville-sum {level=2}
Dimostra che $\sum_{d \mid n} \lambda(d)$ vale 1 quando $n$ è un quadrato e 0 altrimenti.
:::

::: exercise exr:arf-tau-bound {level=2}
Dimostra che $\tau(n) < 2\sqrt{n}$ per ogni $n \geq 1$. Poi dimostra che $\tau(n) \leq 4 n^{1/3}$ con una maggiorazione di $(a + 1)/p^{a/3}$ per ogni primo $p$. Deduci che $\tau(n) > \sqrt{n}$ vale solo per un numero finito di $n$. Una ricerca al calcolatore mostra che il più grande di essi è 1260.
:::

::: exercise exr:arf-even-perfect-digits {level=3}
Sia $n$ un numero perfetto pari.

1. Dimostra che l'ultima cifra di $n$ è 6 oppure 8.
2. Dimostra che $n \equiv 1 \pmod 9$ per $n \neq 6$. Usa il fatto che $p$ è dispari e che $2^6 \equiv 1 \pmod 9$.
:::

::: exercise exr:arf-mu-floor {level=3}
Dimostra che $\sum_{n \leq x} \mu(n) \lfloor x/n \rfloor = 1$ per ogni reale $x \geq 1$. Conta le coppie $(n, m)$ con $nm \leq x$ secondo il loro prodotto. Deduci che $\big| \sum_{n \leq x} \mu(n)/n \big| \leq 1$.
:::

::: exercise exr:arf-irreducible {level=3}
Sia $N_p(n)$ il numero di polinomi irriducibili monici di grado $n$ modulo $p$, come nella @sec:arf-mobius.

1. Calcola $N_2(n)$ per $n \leq 6$ e $N_3(2)$. Elenca i polinomi irriducibili di grado 2 modulo 3.
2. Dimostra che $n N_p(n) > p^n - 2 p^{n/2}$, e deduci che esiste un polinomio irriducibile di ogni grado modulo $p$.
3. Mostra che $n N_p(n)/p^n$ tende a 1, quindi circa un polinomio monico di grado $n$ ogni $n$ è irriducibile.
:::

::: exercise exr:arf-odd-perfect {level=3}
Sia $n$ un numero perfetto dispari.

1. Dimostra che $\sigma(p^a)/p^a < p/(p - 1)$ per ogni potenza di primo, e che $\sigma(n)/n < \prod_{p \mid n} p/(p - 1)$.
2. Deduci che $n$ ha almeno tre fattori primi distinti.
3. Supponi che $n$ abbia esattamente tre fattori primi distinti $p < q < r$. Dimostra che $p = 3$, $q = 5$ e $r$ è 7, 11 oppure 13.
:::

::: exercise exr:arf-lambert {level=4 source=mobius1832}
Questo esercizio segue l'articolo di Möbius sull'inversione di serie. Lavora con serie formali di potenze, oppure con $x$ reale in $(0, 1)$ e serie assolutamente convergenti. Sia $f(x) = \sum_{n \geq 1} a_n x^n$ e
$$
F(x) = \sum_{m \geq 1} f(x^m) .
$$

1. Dimostra che $F(x) = \sum_{N \geq 1} b_N x^N$ con $b = a * \mathbf{1}$.
2. Dimostra che $f(x) = \sum_{m \geq 1} \mu(m) \, F(x^m)$.
3. Mostra che $\sum_{m \geq 1} x^m/(1 - x^m) = \sum_N \tau(N) x^N$ e $\sum_{m \geq 1} \varphi(m) x^m/(1 - x^m) = x/(1 - x)^2$.
4. Dimostra che $\sum_{m \geq 1} \mu(m) x^m/(1 - x^m) = x$.
:::

::: exercise exr:arf-dirichlet-divisor {level=4 source=hardy2008}
Usa il fatto, da N1, che $H(m) = \log m + \gamma + \delta(m)$ con $|\delta(m)| \leq 1/m$ per gli interi $m \geq 1$.

1. Con la @prop:arf-hyperbola e $s = \lfloor \sqrt{x} \rfloor$, mostra che $D(x) = 2x H(s) - s^2 + E_1$ con $|E_1| \leq 2s$.
2. Scrivi $s = \sqrt{x} - t$ con $0 \leq t < 1$. Mostra che $2x \log s = x \log x - 2t\sqrt{x} + E_2$ con $|E_2| \leq 2t^2$ per $x \geq 4$, usando $|\log(1 - u) + u| \leq u^2$ per $0 \leq u \leq 1/2$.
3. Concludi che $|D(x) - x \log x - (2\gamma - 1)x| \leq C\sqrt{x}$ per $x \geq 4$, con un $C$ esplicito.
:::

::: exercise exr:arf-abundant-compute {level=2 compute=true}
Scrivi un programma che elenchi i numeri abbondanti minori di $10^5$ con un crivello per $\sigma$, come nell'@alg:arf-sieve. Verifica che ce ne sono 24794, che il più piccolo dispari è 945, e che 210 di essi sono dispari. Poi stampa la proporzione di numeri abbondanti minori di $10^k$ per $k = 2, \dots, 5$.
:::
