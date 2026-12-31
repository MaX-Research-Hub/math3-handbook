---
title: Soluzioni
source: content/T1-elementary-number-theory/05-arithmetic-functions/solutions.md
source_hash: "49d960ef"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:arf-functions
1. $30 = 2 \cdot 3 \cdot 5$ dà $\tau = 8$, $\sigma = 3 \cdot 4 \cdot 6 = 72$, $\mu = \lambda = -1$. $32 = 2^5$ dà $\tau = 6$, $\sigma = 63$, $\mu = 0$, $\lambda = -1$. $45 = 3^2 \cdot 5$ dà $\tau = 6$, $\sigma = 13 \cdot 6 = 78$, $\mu = 0$, $\lambda = -1$.
2. Per un prodotto di $k$ primi distinti, $\Omega(n) = k$, quindi $\lambda(n) = (-1)^k = \mu(n)$. Inoltre $\mu(n) \neq 0$ esattamente quando $n$ è privo di quadrati.
3. Per $n = 1$ e per i primi. Per $p^a$ con $a \geq 2$, $\Lambda = \log p < \log n$; altrimenti $\Lambda(n) = 0 < \log n$.
:::

::: answer chk:arf-multiplicative
1. $1000 = 2^3 \cdot 5^3$, quindi $\tau(1000) = 4 \cdot 4 = 16$ e $\sigma(1000) = 15 \cdot 156 = 2340$. $\sigma_2(12) = (1 + 4 + 16)(1 + 9) = 210$.
2. Sì, poiché $\omega(mn) = \omega(m) + \omega(n)$ per $m$ e $n$ coprimi. Non è completamente moltiplicativa: $f(4) = 2$ ma $f(2)^2 = 4$.
3. La somma è moltiplicativa per il @thm:arf-multiplicative-sum, e in $p^a$ vale $1 + 1 = 2$.
:::

::: answer chk:arf-perfect
1. $496 = 2^4 \cdot 31$ dà $\sigma = 31 \cdot 32 = 992 = 2 \cdot 496$. $8128 = 2^6 \cdot 127$ dà $\sigma = 127 \cdot 128 = 16256 = 2 \cdot 8128$.
2. $2^3 - 1 = 7$ e $2^5 - 1 = 31$ dividono $2^{15} - 1$; 7 e $2^7 - 1 = 127$ dividono $2^{21} - 1$.
3. La dimostrazione mostra che $m$ è il primo $2^k - 1$. Quindi $m = 3$, $k = 2$, e $n = 6$ è l'unico caso.
:::

::: answer chk:arf-convolution
1. $(\mathrm{id} * \mathrm{id})(n) = \sum_{d \mid n} d \cdot (n/d) = n \, \tau(n)$, quindi il valore in 12 è $12 \cdot 6 = 72$.
2. $g(n) = -\sum_{d \mid n, d < n} g(d)$ dà $1, -1, -1, 0, -1, 1$, i valori di $\mu$.
3. Prendi $f = \varepsilon$ e $g(n) = n + 1$. Allora $f * g = g$ non è moltiplicativa.
:::

::: answer chk:arf-mobius
1. La prima somma è 0, poiché $60 > 1$. La seconda è $(\mu * \mathrm{id})(60) = \varphi(60) = 16$ per la @prop:arf-phi-mobius.
2. $P_2(6) = 2^6 - 2^3 - 2^2 + 2 = 54$, quindi ci sono $54/6 = 9$ collane primitive. Scritte con la rotazione più piccola, sono $000001$, $000011$, $000101$, $000111$, $001011$, $001101$, $001111$, $010111$ e $011111$.
3. $N_5(2) = (25 - 5)/2 = 10$ e $N_3(3) = (27 - 3)/3 = 8$.
:::

::: answer chk:arf-averages
1. I valori di $\tau$ per $n = 1, \dots, 10$ sono $1, 2, 2, 3, 2, 4, 2, 4, 3, 4$, con somma $D(10) = 27$. Con $s = 3$: $2(10 + 5 + 3) - 9 = 27$.
2. $10 \log 10 = 23.03\ldots$, quindi le stime sono $13.03\ldots < 27 \leq 33.03\ldots$.
3. $\Phi(10) = 1 + 1 + 2 + 2 + 4 + 2 + 6 + 4 + 6 + 4 = 32$ e $C(10) = 63$. Quindi $C(10)/100 = 0.63$, contro $6/\pi^2 = 0.6079\ldots$.
:::

## Esercizi

::: solution exr:arf-compute
$210 = 2 \cdot 3 \cdot 5 \cdot 7$: $\tau = 16$, $\sigma = 3 \cdot 4 \cdot 6 \cdot 8 = 576$, $\varphi = 1 \cdot 2 \cdot 4 \cdot 6 = 48$, $\mu = 1$.

$1024 = 2^{10}$: $\tau = 11$, $\sigma = 2^{11} - 1 = 2047$, $\varphi = 512$, $\mu = 0$.

$2025 = 3^4 \cdot 5^2$: $\tau = 5 \cdot 3 = 15$, $\sigma = 121 \cdot 31 = 3751$, $\varphi = 54 \cdot 20 = 1080$, $\mu = 0$.
:::

::: solution exr:arf-sigma-odd
Poiché $\sigma$ è moltiplicativa, $\sigma(n)$ è dispari esattamente quando ogni fattore $\sigma(p^a)$ è dispari. $\sigma(2^a) = 2^{a+1} - 1$ è dispari. Per $p$ dispari, $\sigma(p^a)$ è una somma di $a + 1$ termini dispari, dispari esattamente quando $a$ è pari. Quindi $\sigma(n)$ è dispari esattamente quando $n = 2^b m^2$ con $m$ dispari: un quadrato per $b$ pari, il doppio di un quadrato per $b$ dispari.
:::

::: solution exr:arf-convolution-12
Per $(\mu * \tau)(12)$ i termini $\mu(d) \tau(12/d)$ per $d = 1, 2, 3, 4, 6, 12$ sono $6, -4, -3, 0, 2, 0$, con somma 1. Questo è coerente con $\mu * \tau = \mu * \mathbf{1} * \mathbf{1} = \mathbf{1}$. Per $(\varphi * \sigma)(12)$ i termini sono $28, 12, 14, 8, 6, 4$, con somma 72. Infatti $\varphi * \sigma = \varphi * \mathbf{1} * \mathrm{id} = \mathrm{id} * \mathrm{id}$, che è $n \tau(n)$, che vale 12 in 4 e 6 in 3.
:::

::: solution exr:arf-amicable
Poiché $k \geq 2$, i primi $p$ e $q$ sono dispari e diversi da $r$, quindi si applicano le formule della @prop:arf-tau-sigma-formulas. Con $p + 1 = 3 \cdot 2^{k-1}$, $q + 1 = 3 \cdot 2^k$ e $r + 1 = 9 \cdot 2^{2k-1}$,
$$
\sigma(2^k p q) = (2^{k+1} - 1) \cdot 9 \cdot 2^{2k-1} = \sigma(2^k r) .
$$
Sviluppando, $pq + r = 9 \cdot 2^{2k} - 9 \cdot 2^{k-1} = 9 \cdot 2^{k-1}(2^{k+1} - 1)$, quindi $2^k p q + 2^k r$ è questo valore comune di $\sigma$.

Per $k = 2$: $p = 5$, $q = 11$, $r = 71$, la coppia $(220, 284)$. Per $k = 4$: $p = 23$, $q = 47$, $r = 1151$, la coppia $(17296, 18416)$. Per $k = 3$: $p = 11$ e $q = 23$ sono primi, ma $r = 287 = 7 \cdot 41$ non lo è.
:::

::: solution exr:arf-inverse-completely
Supponi che $f$ sia completamente moltiplicativa. Allora $f(d) f(n/d) = f(n)$, quindi
$$
(f * \mu f)(n) = \sum_{d \mid n} f(d) \, \mu(n/d) f(n/d) = f(n) \sum_{d \mid n} \mu(n/d) = f(n) \, \varepsilon(n) = \varepsilon(n) .
$$
Viceversa, se $f * \mu f = \varepsilon$, allora in $p^a$ restano solo due termini: $f(p^a) - f(p^{a-1}) f(p) = 0$. Per induzione $f(p^a) = f(p)^a$, quindi $f$ è completamente moltiplicativa. Infine $\lambda^{-1} = \mu \lambda = \mu^2$, poiché $\lambda = \mu$ dove $\mu \neq 0$.
:::

::: solution exr:arf-liouville-sum
La somma è $(\lambda * \mathbf{1})(n)$, una funzione moltiplicativa. In $p^a$ vale $1 - 1 + 1 - \dots + (-1)^a$, che è 1 per $a$ pari e 0 per $a$ dispari. Quindi il prodotto è 1 quando ogni esponente in $n$ è pari, cioè quando $n$ è un quadrato, e 0 altrimenti.
:::

::: solution exr:arf-tau-bound
Abbina ogni divisore $d < \sqrt{n}$ con $n/d > \sqrt{n}$. Ci sono meno di $\sqrt{n}$ coppie di questo tipo, più il divisore $\sqrt{n}$ quando $n$ è un quadrato, quindi $\tau(n) < 2\sqrt{n}$.

$\tau(n)/n^{1/3}$ è il prodotto di $(a + 1)/p^{a/3}$ sui fattori $p^a$ di $n$. Per $p \geq 8$, $p^{a/3} \geq 2^a \geq a + 1$. I fattori maggiori per $p = 2, 3, 5, 7$ sono $2$, $3/9^{1/3} < 1.45$, $2/5^{1/3} < 1.17$ e $2/7^{1/3} < 1.05$, con prodotto minore di 4. Quindi $\tau(n) \leq 4n^{1/3} \leq \sqrt{n}$ per $n \geq 4^6 = 4096$. La ricerca trova 52 valori di $n$ con $\tau(n) > \sqrt{n}$, il maggiore $1260$.
:::

::: solution exr:arf-even-perfect-digits
Per il @thm:arf-euclid-euler e la @prop:arf-mersenne-prime-exponent, $n = 2^{p-1}(2^p - 1)$ con $p$ primo.

1. $p = 2$ dà 6. Le cifre finali di $2^j$ si ripetono: $2, 4, 8, 6$. Per $p \equiv 1 \pmod 4$, $n$ finisce come $6 \cdot 1$; per $p \equiv 3 \pmod 4$, come $4 \cdot 7 = 28$.
2. $p = 3$ dà $28 \equiv 1$. Per $p \geq 5$, $p \equiv 1$ o $5 \pmod 6$ e $2^6 \equiv 1 \pmod 9$. Quindi $n \equiv 1 \cdot 1$ oppure $n \equiv 16 \cdot 31 \equiv 7 \cdot 4 \equiv 1 \pmod 9$.
:::

::: solution exr:arf-mu-floor
Il termine $\lfloor x/n \rfloor$ conta gli $m \geq 1$ con $nm \leq x$. Raggruppando le coppie $(n, m)$ per $k = nm$,
$$
\sum_{n \leq x} \mu(n) \Big\lfloor \frac{x}{n} \Big\rfloor = \sum_{k \leq x} \sum_{n \mid k} \mu(n) = \sum_{k \leq x} \varepsilon(k) = 1 .
$$
Tutte e due le somme dell'ultimo enunciato usano solo $n \leq N = \lfloor x \rfloor$, quindi prendi $x = N$. Scrivi $\lfloor N/n \rfloor = N/n - \theta_n$ con $0 \leq \theta_n < 1$ e $\theta_1 = 0$. Allora $N \sum_{n \leq N} \mu(n)/n = 1 + \sum_{n \leq N} \mu(n) \theta_n$, e l'ultima somma ha valore assoluto minore di $N - 1$ per $N \geq 2$. Quindi $\big| \sum_{n \leq N} \mu(n)/n \big| \leq 1$, e per $N = 1$ la somma è 1.
:::

::: solution exr:arf-irreducible
1. $N_2(n)$ per $n \leq 6$ è $2, 1, 2, 3, 6, 9$. $N_3(2) = 3$: $x^2 + 1$, $x^2 + x + 2$ e $x^2 + 2x + 2$, i polinomi monici di secondo grado senza radici modulo 3.
2. In $n N_p(n) = \sum_{d \mid n} \mu(d) p^{n/d}$, il termine $d = 1$ è $p^n$. Gli altri termini hanno esponenti distinti $n/d \leq n/2$, quindi la loro somma ha valore assoluto al massimo
$$
\sum_{j=1}^{\lfloor n/2 \rfloor} p^j < \frac{p^{\lfloor n/2 \rfloor + 1}}{p - 1} \leq 2 p^{n/2} ,
$$
usando $p/(p - 1) \leq 2$. Quindi $n N_p(n) > p^n - 2p^{n/2} = p^{n/2}(p^{n/2} - 2)$, che è almeno 0 per $n \geq 2$. Per $n = 1$, $N_p(1) = p$. Quindi $N_p(n) \geq 1$ per ogni $n$.
3. La stessa stima dà $|n N_p(n)/p^n - 1| < 2 p^{-n/2}$, che tende a 0.
:::

::: solution exr:arf-odd-perfect
1. $\sigma(p^a)/p^a = (p^{a+1} - 1)/(p^a (p - 1)) < p/(p - 1)$, e $\sigma(n)/n$ è moltiplicativa.
2. $p/(p - 1)$ decresce in $p$. Con al più due primi dispari, $\sigma(n)/n < \frac{3}{2} \cdot \frac{5}{4} = \frac{15}{8} < 2$.
3. Se $p \geq 5$, il prodotto è al massimo $\frac{5}{4} \cdot \frac{7}{6} \cdot \frac{11}{10} = \frac{385}{240} < 2$. Quindi $p = 3$. Se $q \geq 7$, il prodotto è al massimo $\frac{3}{2} \cdot \frac{7}{6} \cdot \frac{11}{10} = \frac{231}{120} < 2$. Quindi $q = 5$. Allora $\frac{15}{8} \cdot \frac{r}{r - 1} > 2$ dà $15r > 16r - 16$, quindi $r < 16$, e $r$ è 7, 11 o 13.
:::

::: solution exr:arf-lambert
Lavora con serie formali di potenze. Ogni coefficiente qui sotto è una somma finita, poiché $x^{mn}$ ha grado almeno $m$ e $n$.

1. $F(x) = \sum_m \sum_n a_n x^{mn}$. Il coefficiente di $x^N$ raccoglie le coppie con $mn = N$, quindi è $\sum_{n \mid N} a_n = (a * \mathbf{1})(N)$.
2. $\sum_m \mu(m) F(x^m) = \sum_m \mu(m) \sum_k b_k x^{mk}$, e il coefficiente di $x^N$ è $\sum_{m \mid N} \mu(m) b_{N/m} = (\mu * b)(N) = a_N$ per il @thm:arf-mobius-inversion.
3. Con $a = \mathbf{1}$, $f(x) = x/(1 - x)$, quindi $F(x) = \sum_m x^m/(1 - x^m)$ e $b = \mathbf{1} * \mathbf{1} = \tau$. Allo stesso modo il coefficiente di $x^N$ in $\sum_m \varphi(m) x^m/(1 - x^m)$ è $(\varphi * \mathbf{1})(N) = N$, e $\sum_N N x^N = x/(1 - x)^2$.
4. Prendi $a = \varepsilon$, quindi $f(x) = x$ e $F(x) = \sum_m x^m = x/(1 - x)$. La parte 2 dà $x = \sum_m \mu(m) x^m/(1 - x^m)$.
:::

::: solution exr:arf-dirichlet-divisor
1. Scrivi $\lfloor x/d \rfloor = x/d - \theta_d$ con $0 \leq \theta_d < 1$. Allora $\sum_{d \leq s} \lfloor x/d \rfloor = x H(s) - \sum_{d \leq s} \theta_d$, e la @prop:arf-hyperbola dà $D(x) = 2x H(s) - s^2 + E_1$ con $|E_1| \leq 2s$.
2. $\log s = \frac{1}{2} \log x + \log(1 - u)$ con $u = t/\sqrt{x} \leq 1/2$ per $x \geq 4$. Allora $\log(1 - u) = -u + \eta$ con $|\eta| \leq u^2$, quindi $2x \log s = x \log x - 2t\sqrt{x} + E_2$ con $|E_2| = 2x|\eta| \leq 2t^2$. La stima su $\eta$ segue dalla serie: $|\log(1 - u) + u| \leq \frac{u^2}{2}(1 + u + u^2 + \dots) \leq u^2$.
3. Con $H(s) = \log s + \gamma + \delta(s)$ e $s^2 = x - 2t\sqrt{x} + t^2$,
$$
D(x) = x \log x + (2\gamma - 1) x + E_2 + 2x \delta(s) - t^2 + E_1 .
$$
I termini $\pm 2t\sqrt{x}$ si annullano. Ora $|E_2| + t^2 < 3$, $|E_1| \leq 2\sqrt{x}$, e $|2x\delta(s)| \leq 2x/s \leq 4\sqrt{x}$, poiché $s \geq \sqrt{x} - 1 \geq \sqrt{x}/2$ per $x \geq 4$. Poiché $3 \leq 1.5\sqrt{x}$, l'errore è al massimo $7.5\sqrt{x}$, quindi $C = 8$ funziona.
:::

::: solution exr:arf-abundant-compute
Riempi un array con $\sigma(n)$ usando l'@alg:arf-sieve, oppure aggiungendo ogni $d$ ai suoi multipli, e conserva gli $n$ con $\sigma(n) > 2n$. I conteggi fino a $10^k$ per $k = 2, \dots, 5$ sono $21$, $245$, $2487$ e $24794$, quindi la proporzione si assesta intorno a $0.248$. I dispari iniziano con 945, 1575, 2205.
:::
