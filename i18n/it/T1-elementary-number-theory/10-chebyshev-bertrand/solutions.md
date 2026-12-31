---
title: Soluzioni
source: content/T1-elementary-number-theory/10-chebyshev-bertrand/solutions.md
source_hash: "616a1acb"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:cheb-counting
1. $\pi(50) = 15$. $\theta(12) = \log(2 \cdot 3 \cdot 5 \cdot 7 \cdot 11) = \log 2310$, e $\psi(12) = \log(2^3 \cdot 3^2 \cdot 5 \cdot 7 \cdot 11) = \log 27720$.
2. Con $n = 6$: $722, 723, 724, 725, 726$. La prima sequenza di cinque è $24, 25, 26, 27, 28$, tra i primi 23 e 29.
3. $\psi(x) - \theta(x)$ è la somma di $\log p$ sulle potenze di primi $p^k \leq x$ con $k \geq 2$. Ognuno di questi $p$ soddisfa $p \leq \sqrt x$, quindi ci sono al più $\sqrt x$ di questi primi. Ognuno ha al più $\log x/\log p$ potenze fino a $x$, quindi contribuisce al più $\log x$.
:::

::: answer chk:cheb-legendre-formula
1. $33 + 11 + 3 + 1 = 48$. In base 3, $100 = 10201_3$, quindi $s_3(100) = 4$ e $(100 - 4)/2 = 48$.
2. $v_5(1000!) = 200 + 40 + 8 + 1 = 249$, e $v_2$ è maggiore, quindi 249 zeri.
3. $16 + 16 = 10000_2 + 10000_2$ ha un riporto, quindi $v_2\binom{32}{16} = 1$. $9 + 9 = 100_3 + 100_3 = 200_3$ non ne ha, quindi $v_3\binom{18}{9} = 0$.
:::

::: answer chk:cheb-central
1. $184756 = 2^2 \cdot 11 \cdot 13 \cdot 17 \cdot 19$. (1) $2^2 \leq 20$. (2) I primi maggiori di $\sqrt{20}$ compaiono al più una volta. (3) I primi nell'intervallo $(10, 20]$ sono 11, 13, 17 e 19, ognuno una volta. (4) Il primo 7 appartiene a $(20/3, 10]$ e non lo divide.
2. $\binom{2n}{n} = \binom{2n - 1}{n - 1} + \binom{2n - 1}{n} = 2\binom{2n - 1}{n - 1}$, poiché i due termini sono uguali per simmetria.
3. Solo i primi $p \leq 10$ possono comparire più di una volta. Per il teorema di Kummer $v_2 = 3$, $v_3 = 4$, $v_5 = 0$ e $v_7 = 0$. Quindi 2 e 3.
:::

::: answer chk:cheb-bounds
1. Per $n = 100$: $7.5 \leq 25 < 86.9$. Per $n = 1000$: $50.2 \leq 168 < 579.1$.
2. $\binom{3}{1} = 3 \leq 4$, $\binom{5}{2} = 10 \leq 16$ e $\binom{7}{3} = 35 \leq 64$.
3. $\pi(n)/n < 4/\log n$, e $4/\log n \to 0$.
:::

::: answer chk:cheb-bertrand
1. 11, 101 e 1009.
2. 1259, 2503 e 5003. Ognuno è primo, e $1259 < 1262$, $2503 < 2518$ e $5003 < 5006$.
3. Applicalo con $n = 10^{d - 1}$. Il primo appartiene a $(10^{d - 1}, 2 \cdot 10^{d - 1}]$, e questi numeri hanno $d$ cifre.
:::

::: answer chk:cheb-reciprocals
1. $\sum_{p \leq 30} 1/p = 1.533$, mentre $\log \log 30 - 1 = 0.224$ e $\log \log 30 + M = 1.486$.
2. Il prodotto è $1/P(x)$, e la dimostrazione mostra che $P(x) > \log x$.
3. Ogni termine è al più $1/n^2$ per $n = p$, e $\sum 1/n^2$ converge.
:::

::: answer chk:cheb-progressions
1. $\Phi_3 = x^2 + x + 1$, $\Phi_6 = x^2 - x + 1$ e $\Phi_8 = x^4 + 1$, di gradi $2 = \varphi(3)$, $2 = \varphi(6)$ e $4 = \varphi(8)$.
2. $\Phi_6(2) = 3$ e $\Phi_6(5) = 21 = 3 \cdot 7$. Il primo 7 è $\equiv 1 \pmod 6$. Il primo 3 non lo è, ma divide $n = 6$, e la @prop:cheb-cyclotomic-divisors esclude questi primi.
3. $P = 4$ e $\Phi_4(4) = 17$, un primo $\equiv 1 \pmod 4$.
:::

## Esercizi

::: solution exr:cheb-small-values
$\pi(30) = 10$. $\theta(30) = \log(2 \cdot 3 \cdots 29) = \log 6469693230$. Le potenze di primi $p^k \leq 30$ con $k \geq 2$ sono $4, 8, 16, 9, 27, 25$, quindi $\psi(30) = \log(2^4 \cdot 3^3 \cdot 5^2 \cdot 7 \cdot 11 \cdots 29) = \log 2329089562800$. Il minimo comune multiplo contiene ogni primo elevato alla più alta potenza non superiore a 30, che è lo stesso prodotto.
:::

::: solution exr:cheb-legendre-guess
Per $x = 10^3$, $10^6$ e $10^9$, $x/\log x$ vale $145$, $72382$ e $48254942$, mentre la formula di Legendre dà $172$, $78543$ e $50917519$. I valori veri sono 168, 78498 e 50847534. La formula di Legendre è più vicina. A $10^9$ è in eccesso dello $0.14$ per cento, mentre $x/\log x$ è in difetto del $5.1$ per cento.
:::

::: solution exr:cheb-factorial-zeros
Dal @chk:cheb-legendre-formula, $1000!$ termina con 249 zeri. Inoltre, $v_7(1000!) = 142 + 20 + 2 = 164$. In base 7, $1000 = 2626_7$, quindi $s_7(1000) = 16$ e $(1000 - 16)/6 = 164$.
:::

::: solution exr:cheb-legendre-digits
Poni $p = 2$ nel @thm:cheb-legendre-formula. Poiché $s_2(n) \geq 1$ per $n \geq 1$, $v_2(n!) \leq n - 1 < n$. L'uguaglianza $v_2(n!) = n - 1$ significa $s_2(n) = 1$, cioè $n$ ha un solo 1 binario, quindi $n$ è una potenza di 2.
:::

::: solution exr:cheb-kummer-rows
Per la @prop:cheb-kummer, $\binom{n}{k}$ è dispari quando $k + (n - k)$ non produce riporti in base 2. Questo accade esattamente quando le cifre binarie 1 di $k$ sono tra quelle di $n$, e allora $n - k$ ha le altre. Quindi gli elementi dispari corrispondono ai sottoinsiemi delle $s_2(n)$ cifre 1 di $n$, e ce ne sono $2^{s_2(n)}$. Tutti gli elementi sono dispari quando $2^{s_2(n)} = n + 1$, cioè $n = 2^m - 1$. La riga $30 = 11110_2$ ha 16 elementi dispari, e la riga $31 = 11111_2$ ne ha 32.
:::

::: solution exr:cheb-central-lower
Per $n = 1$ tutti e due i membri valgono 2. Il rapporto tra termini consecutivi è $\binom{2n + 2}{n + 1}/\binom{2n}{n} = (2n + 1)(2n + 2)/(n + 1)^2 = 2(2n + 1)/(n + 1)$. Basta che questo sia almeno $4\sqrt n/\sqrt{n + 1}$, cioè $(2n + 1)^2 \geq 4n(n + 1)$, che equivale a $1 \geq 0$. La stima è migliore di $4^n/(2n)$ di un fattore $\sqrt n$.
:::

::: solution exr:cheb-lcm
L'esponente di $p$ in $\operatorname{lcm}(1, \dots, n)$ è il più grande $k$ tale che $p^k \leq n$, che è il numero di $k \geq 1$ con $p^k \leq n$. Quindi $\log \operatorname{lcm}(1, \dots, n) = \sum_p \sum_{p^k \leq n} \log p = \psi(n)$. Per la @prop:cheb-central-primes (1), $p^{v_p(N)} \leq 2n$ per $N = \binom{2n}{n}$, quindi $v_p(N)$ è al più l'esponente di $p$ in $\operatorname{lcm}(1, \dots, 2n)$. Quindi $N$ lo divide, e $\psi(2n) \geq \log N \geq n \log 4 - \log 2n$ per la @prop:cheb-central-bounds.
:::

::: solution exr:cheb-theta-pi
Dal @chk:cheb-counting, $\theta(x) \leq \psi(x) \leq \theta(x) + \sqrt x \log x$, e $\sqrt x \log x / x \to 0$. Quindi $\theta(x)/x \to 1$ se e solo se $\psi(x)/x \to 1$. Inoltre, $\theta(x) \leq \pi(x) \log x$. Nel verso opposto, il suggerimento dà
$$
\frac{\theta(x)}{x} \geq (1 - \varepsilon) \Big( \frac{\pi(x) \log x}{x} - \frac{\log x}{x^{\varepsilon}} \Big) ,
$$
e $\log x / x^\varepsilon \to 0$. Se $\pi(x) \log x/x \to 1$, allora $\limsup \theta(x)/x \leq 1$ e $\liminf \theta(x)/x \geq 1 - \varepsilon$ per ogni $\varepsilon$, quindi $\theta(x)/x \to 1$. Se $\theta(x)/x \to 1$, allora $\liminf \pi(x) \log x/x \geq 1$ e $\limsup \pi(x)\log x/x \leq 1/(1 - \varepsilon)$ per ogni $\varepsilon$.
:::

::: solution exr:cheb-nth-prime
Scrivi $p = p_k$, quindi $\pi(p) = k$. La stima dall'alto del @thm:cheb-bounds dà $k < 4p/\log p$. Poiché $p \geq k$, si ha $p > \frac14 k \log p \geq \frac14 k \log k$. La stima dal basso dà $k \geq c\, p/\log p$ con $c = \frac12 \log 2$. Poiché $\log p \leq \sqrt p$, $p/\log p \geq \sqrt p$, quindi $\sqrt p \leq k/c$ e $\log p \leq 2 \log(k/c)$. Allora $p \leq (k/c) \log p \leq (2k/c) \log(k/c)$, e $\log(k/c) \leq \log k + \log(1/c) \leq 3 \log k$ per $k \geq 2$. Quindi $b = 6/c$ funziona.
:::

::: solution exr:cheb-factorial-square
Scrivi $n = 2m$ oppure $n = 2m + 1$ con $m \geq 1$. Per il @thm:cheb-bertrand esiste un primo $p$ con $m < p \leq 2m \leq n$. Allora $p \geq m + 1 > n/2$, quindi $2p > n$ e $v_p(n!) = 1$. L'esponente 1 è dispari, quindi $n!$ non è un quadrato.
:::

::: solution exr:cheb-harmonic-integer
Come nell'@exr:cheb-factorial-square, esiste un primo $p$ con $n/2 < p \leq n$. È l'unico multiplo di $p$ fino a $n$. Sia $L = \operatorname{lcm}(1, \dots, n)$, quindi $v_p(L) = 1$. In $L \cdot H(n) = \sum_{k \leq n} L/k$, ogni termine con $k \neq p$ è un multiplo di $p$, mentre il termine $L/p$ non lo è. Quindi $p \nmid L \cdot H(n)$. Se $H(n)$ fosse un intero, $L \cdot H(n)$ sarebbe un multiplo di $L$, quindi di $p$.
:::

::: solution exr:cheb-erdos-reciprocals
I numeri $n \leq N$ divisibili per $p_i$ sono $\lfloor N/p_i \rfloor \leq N/p_i$. Sommando su $i > k$, meno di $N/2$ numeri hanno un fattore di questo tipo. Ogni altro $n \leq N$ ha la forma $n = r s^2$ con $r$ privo di quadrati. Il fattore $r$ è un prodotto di alcuni tra $p_1, \dots, p_k$, e questo dà al più $2^k$ scelte, e $s \leq \sqrt N$. Quindi ci sono al più $2^k \sqrt N$ numeri $n$ di questo tipo. Quindi $N < N/2 + 2^k \sqrt N$, cioè $\sqrt N < 2^{k + 1}$. Per $N = 4^{k + 1}$ questo è falso.
:::

::: solution exr:cheb-cyclotomic-compute
$\Phi_8 = x^4 + 1$, $\Phi_9 = x^6 + x^3 + 1$, $\Phi_{10} = x^4 - x^3 + x^2 - x + 1$ e $\Phi_{12} = x^4 - x^2 + 1$. Inoltre $\Phi_3(x^3) = x^6 + x^3 + 1 = \Phi_9(x)$, e $\Phi_5(-x) = x^4 - x^3 + x^2 - x + 1 = \Phi_{10}(x)$.
:::

::: solution exr:cheb-run-proof
Per $n = 4$, $P = 4$ dà $\Phi_4(4) = 17$. Con l'elenco $\{17\}$, $P = 68$ e $\Phi_4(68) = 4625 = 5^3 \cdot 37$. Sia 5 sia 37 sono $\equiv 1 \pmod 4$ e nuovi. Per $n = 3$, $\Phi_3(3) = 13$. Per $n = 5$, $\Phi_5(5) = 781 = 11 \cdot 71$, e tutti e due sono $\equiv 1 \pmod 5$.
:::

::: solution exr:cheb-five-mod-six
Siano $p_1, \dots, p_r$ i primi $\equiv 5 \pmod 6$, e sia $N = 6 p_1 \cdots p_r - 1$. Allora $N \equiv 5 \pmod 6$, quindi $N$ è dispari e non è multiplo di 3. Ogni fattore primo di $N$ è $\equiv 1$ o $5 \pmod 6$. Se tutti fossero $\equiv 1$, allora $N \equiv 1$. Quindi c'è un fattore primo $q \equiv 5 \pmod 6$, e $q \neq p_i$ poiché $N \equiv -1 \pmod{p_i}$. Per la classe $1 \pmod 6$, un numero $\equiv 1 \pmod 6$ può essere un prodotto di primi $\equiv 5 \pmod 6$, come $25 = 5 \cdot 5$, quindi non è detto che ci sia un fattore della classe richiesta.
:::

::: solution exr:cheb-chebyshev-source
Per l'@ex:arf-mangoldt-inversion, $\log m = \sum_{d \mid m} \Lambda(d)$. Quindi $T(x) = \sum_{m \leq x} \sum_{d \mid m} \Lambda(d)$. Conta le coppie $(d, n)$ con $dn \leq x$ prima secondo $n$, per ottenere $T(x) = \sum_{n \leq x} \psi(x/n)$. Allora $U(x) = \sum_n c_n \psi(x/n)$, con $c_n = 1 + [30 \mid n] - [2 \mid n] - [3 \mid n] - [5 \mid n]$. Le somme parziali di $c_n$ sono 0 oppure 1, e valgono 1 per $n \leq 5$ e 0 per $n = 6$. Poiché $\psi(x/n)$ decresce in $n$, la somma per parti dà $\psi(x) - \psi(x/6) \leq U(x) \leq \psi(x)$. La formula di Stirling dà $T(x) = x \log x - x + O(\log x)$. I termini in $x \log x - x$ si annullano, poiché $1 + \frac{1}{30} - \frac12 - \frac13 - \frac15 = 0$, e il resto è $Ax + O(\log x)$ con $A = 0.92129$. Quindi $\psi(x) \geq U(x) \geq Ax - O(\log x)$. Inoltre $\psi(x) - \psi(x/6) \leq Ax + O(\log x)$. Sommando questa disuguaglianza in $x, x/6, x/36, \dots$ ottieni $\psi(x) \leq \frac65 Ax + O(\log^2 x)$, e $\frac65 A = 1.10555$ [@chebyshev1852].
:::

::: solution exr:cheb-gaps-compute
$\pi(10^9) = 50847534$, che il test del pacchetto verifica in pochi secondi. L'intervallo più lungo sotto $10^6$ è 114, da 492113 a 492227. Il rapporto massimo è $(1361 - 1327)/1327 = 34/1327 \approx 0.026$. Il postulato di Bertrand permette un rapporto fino a 1, quindi per questi numeri è molto lontano dal valore vero.
:::
