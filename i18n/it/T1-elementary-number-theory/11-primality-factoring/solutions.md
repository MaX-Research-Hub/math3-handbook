---
title: Soluzioni
source: content/T1-elementary-number-theory/11-primality-factoring/solutions.md
source_hash: "f1acc99f"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:prt-cost
1. $560 = (1000110000)_2$ ha 10 cifre binarie, tre delle quali sono 1. Quindi 9 elevamenti al quadrato e 2 moltiplicazioni.
2. I numeri dispari fino a $\sqrt{10^{20}} = 10^{10}$, circa $5 \cdot 10^9$ divisioni.
3. Circa 8 millisecondi, poiché il costo cresce come il cubo del numero di cifre.
:::

::: answer chk:prt-fermat
1. $4^{14} = 16^7 \equiv 1 \pmod{15}$, quindi 15 è uno pseudoprimo in base 4. Ma $2^{14} \equiv 4 \pmod{15}$, quindi non in base 2.
2. $2821$ è privo di quadrati, e $6$, $12$ e $30$ dividono $2820$. Quindi è un numero di Carmichael.
3. $\lambda_C(561) = \operatorname{lcm}(2, 10, 16) = 80$, e $560 = 7 \cdot 80$.
:::

::: answer chk:prt-solovay
1. Poiché $5 \equiv 1 \pmod 4$, la reciprocità dà $\left(\frac{5}{561}\right) = \left(\frac{561}{5}\right) = \left(\frac{1}{5}\right) = 1$, ma $5^{280} \equiv 67 \not\equiv 1$.
2. $1^{(n-1)/2} = 1 = \left(\frac{1}{n}\right)$. Per $n \equiv 1 \pmod 4$, $(n - 1)/2$ è pari, quindi $(-1)^{(n-1)/2} = 1 = \left(\frac{-1}{n}\right)$.
3. Una base con $\left(\frac{a}{n}\right) = 0$ ha $\gcd(a, n) > 1$, quindi $n$ è composto, e il test deve rispondere così. La congruenza da sola può valere lo stesso: per $n = 9$ e $a = 3$, $3^4 = 81 \equiv 0 = \left(\frac{3}{9}\right)$.
:::

::: answer chk:prt-miller-rabin
1. $1104 = 2^4 \cdot 69$, e la catena è $967, 259, 781, 1, 1$. Poiché $781^2 \equiv 1$ e $781 \not\equiv \pm 1$, $\gcd(780, 1105) = 65$ e $\gcd(782, 1105) = 17$ sono divisori propri.
2. $8 = 2^3 \cdot 1$. Un bugiardo soddisfa $a \equiv 1$, oppure $a \equiv -1$, oppure $a^2 \equiv -1$, oppure $a^4 \equiv -1 \pmod 9$. I quadrati degli elementi invertibili modulo 9 sono 1, 4 e 7, e le quarte potenze 1, 4 e 7, quindi nessuno di essi è $8$. I bugiardi sono 1 e 8.
3. $4^{-t} \leq 2^{-128}$ per $t \geq 64$.
:::

::: answer chk:prt-proofs
1. $96 = 2^5 \cdot 3$. Allora $5^{96} = (5^{48})^2 \equiv 1$, mentre $5^{48} \not\equiv 1$ e $5^{32} \not\equiv 1$, quindi 97 è primo. Con $a = 3$ la condizione per $q = 2$ non è soddisfatta, quindi il test non dimostra niente; 3 non è una radice primitiva modulo 97.
2. $4, 14, 194 \equiv 8, 62 \equiv 0$. Quindi $s_3 \equiv 0$, e 31 è primo.
3. $2^{20} - 1 = 1048575$ elevamenti al quadrato.
:::

::: answer chk:prt-factoring
1. $x = 78, 79, 80$ danno $125$, $282$ e $441 = 21^2$. Quindi $5959 = 59 \cdot 101$, dopo tre valori.
2. $L = \operatorname{lcm}(1, \dots, 10) = 2520$, e $60 = 2^2 \cdot 3 \cdot 5$ lo divide, quindi $61 \mid 3^{2520} - 1$. L'ordine di 3 modulo 67 è 22, che non divide 2520, quindi $67 \nmid 3^{2520} - 1$.
3. Modulo 83 i termini sono $2, 5, 26, 13, 4, 17, 41, 22, 70, 4, 17, \dots$, con $t = 4$ e $c = 5$. Il più piccolo $i$ è 5, con $x_5 \equiv x_{10} \equiv 17$.
:::

::: answer chk:prt-rsa
1. $2753 = 45 \cdot 60 + 53 = 52 \cdot 52 + 49$, e $53 \cdot 38 = 2014 = 33 \cdot 61 + 1$.
2. $\gcd(3233, 4087) = 61$, quindi $3233 = 61 \cdot 53$ e $4087 = 61 \cdot 67$.
3. Servono $p$ e $q$. Trovarli a partire da $n$ pubblico significa fattorizzare $n$.
:::

## Esercizi

::: solution exr:prt-fermat-91
Modulo 7, $2^{90} = (2^3)^{30} \equiv 1$; modulo 13, $2^{90} = 2^{84} \cdot 2^6 \equiv 64 \equiv -1$. Quindi $2^{90} \not\equiv 1 \pmod{91}$, e la base 2 dimostra che 91 è composto. Per la base 3, $3^6 \equiv 1$ modulo 7 e $3^3 \equiv 1$ modulo 13, quindi $3^{90} \equiv 1 \pmod{91}$, e 91 è uno pseudoprimo in base 3.
:::

::: solution exr:prt-fermat-6077
$\lceil \sqrt{6077} \rceil = 78$. I valori $x = 78, 79, 80, 81$ danno $7$, $164$, $323$ e $484 = 22^2$. Quindi $6077 = (81 - 22)(81 + 22) = 59 \cdot 103$.
:::

::: solution exr:prt-561-direct
Sia $\gcd(a, 561) = 1$. Per il teorema di Fermat $a^2 \equiv 1 \pmod 3$, $a^{10} \equiv 1 \pmod{11}$ e $a^{16} \equiv 1 \pmod{17}$. Poiché 2, 10 e 16 dividono 560, $a^{560} \equiv 1$ modulo 3, 11 e 17, quindi modulo 561 per il @thm:chinese-remainder.
:::

::: solution exr:prt-carmichael-small
$1105 = 5 \cdot 13 \cdot 17$, e 4, 12 e 16 dividono $1104$. $1729 = 7 \cdot 13 \cdot 19$, e 6, 12 e 18 dividono $1728$. Per 1729, $1728 = 2^6 \cdot 27$, e la base 2 dà la catena $645, 1065, 1, \dots$. Poiché $1065 \not\equiv \pm 1$, la base 2 lo smaschera, con $\gcd(1064, 1729) = 133$.
:::

::: solution exr:prt-carmichael-shape
Per la dimostrazione del @thm:prt-korselt, un $n$ composto pari non è un numero di Carmichael. Un numero di Carmichael è privo di quadrati e non è primo, quindi ha almeno due fattori primi. Se $n = pq$ con $p < q$, allora $n - 1 = p(q - 1) + (p - 1) \equiv p - 1 \pmod{q - 1}$, e $0 < p - 1 < q - 1$. Quindi $q - 1 \nmid n - 1$, in contraddizione con il criterio di Korselt.
:::

::: solution exr:prt-chain-2047
$2046 = 2 \cdot 1023$, e $3^{1023} \equiv 1565$, $3^{2046} \equiv 1013 \pmod{2047}$. Quindi 2047 non è uno pseudoprimo in base 3, e quindi nemmeno uno pseudoprimo forte.
:::

::: solution exr:prt-pepin-small
Modulo 257 le potenze $3^{2^k}$ per $k = 0, \dots, 7$ sono $3, 9, 81, 136, 249, 64, 241, 256$. L'ultima è $3^{128} \equiv -1$, quindi 257 è primo. Modulo 65537, $3^{32768} \equiv 65536 = -1$, quindi 65537 è primo.
:::

::: solution exr:prt-chain-prime
Per il @thm:fermat-little, $a^{2^s d} = a^{n-1} \equiv 1$. Supponi $a^d \not\equiv 1$, e sia $r$ l'indice più piccolo tale che $a^{2^{r+1} d} \equiv 1$, quindi $r < s$. Allora $x = a^{2^r d}$ soddisfa $x^2 \equiv 1$ e $x \not\equiv 1$. Modulo un primo questo impone $x \equiv -1$. Quindi ogni base soddisfa la condizione della @def:prt-strong-pseudoprime, e un $n$ che non la soddisfa per qualche base non può essere primo.
:::

::: solution exr:prt-chernick
Il prodotto è $n = 1296k^3 + 396k^2 + 36k + 1$, quindi $n - 1 = 36k(36k^2 + 11k + 1)$. Questo è un multiplo di $36k$, quindi anche di $6k$, $12k$ e $18k$. I fattori sono primi distinti, quindi $n$ è un numero di Carmichael per il @thm:prt-korselt. I primi valori di $k$ sono 1, che dà $7 \cdot 13 \cdot 19 = 1729$, e 6, che dà $37 \cdot 73 \cdot 109 = 294409$.
:::

::: solution exr:prt-ll-converse
Poiché $p$ è dispari, $M \equiv 3 \pmod 4$ e $M \equiv 2 - 1 = 1 \pmod 3$. Per la reciprocità $\left(\frac{3}{M}\right) = -\left(\frac{M}{3}\right) = -1$. Inoltre $M \equiv 7 \pmod 8$, quindi $\left(\frac{2}{M}\right) = 1$. In $X$, il criterio di Eulero dà $(\sqrt 3)^M = 3^{(M-1)/2} \sqrt 3 = -\sqrt 3$, e $2^{(M-1)/2} = 1$. Poiché $M$ divide i coefficienti binomiali $\binom{M}{k}$ per $0 < k < M$, $(a + b\sqrt 3)^M = a^M + b^M (\sqrt 3)^M = a - b\sqrt 3$. Ora $(1 + \sqrt 3)^2/2 = 2 + \sqrt 3 = \omega$, e
$$
\omega^{(M+1)/2} = \frac{(1 + \sqrt 3)(1 + \sqrt 3)^M}{2 \cdot 2^{(M-1)/2}} = \frac{(1 + \sqrt 3)(1 - \sqrt 3)}{2} = -1 .
$$
Qui $(M + 1)/2 = 2^{p-1}$. Quindi $s_{p-2} = \omega^{2^{p-2}} + \bar\omega^{2^{p-2}} = \bar\omega^{2^{p-2}}(\omega^{2^{p-1}} + 1) = 0$ in $X$, cioè $M \mid s_{p-2}$.
:::

::: solution exr:prt-order-factor
Poiché $\lambda_C(n) \mid k$, $a^{2^s t} = a^k \equiv 1$. La seconda parte della dimostrazione del @lem:prt-half funziona con $n - 1$ sostituito da $k$: $\lambda_C(n)$ è pari, quindi $s \geq 1$, e $b = -1$ ha $b^t \equiv -1$. Quindi al massimo metà degli elementi invertibili ha $a^t \equiv 1$ o incontra $-1$ nella catena, e per gli altri il termine $x$ che precede il primo 1 soddisfa $x^2 \equiv 1$, $x \not\equiv \pm 1$, e $\gcd(x - 1, n)$ è un fattore primo. Per la chiave dell'@ex:pc-rsa-small, $k = 17 \cdot 2753 - 1 = 46800 = 2^4 \cdot 2925$. La base 2 dà $1514, 3232, 1$ e fallisce. La base 3 dà $2256, 794, 1$, e $\gcd(793, 3233) = 61$.
:::

::: solution exr:prt-miller-source
Miller propone il test della @sec:prt-miller-rabin con tutte le basi fino a un limite. Se l'ipotesi di Riemann generalizzata è vera, un $n$ composto ha una base che lo smaschera sotto una costante per $(\log n)^2$, quindi il test funziona in tempo polinomiale. L'articolo dimostra questo mostrando che i bugiardi formano un sottogruppo proprio, e che per l'ipotesi c'è un elemento piccolo fuori da questo sottogruppo [@miller1976].
:::

::: solution exr:prt-rabin-source
Rabin dimostra che al massimo un quarto delle basi sono bugiardi forti, quindi $t$ basi casuali danno una risposta errata con probabilità al più $4^{-t}$. La probabilità deriva dalla scelta casuale delle basi, non dal numero in esame, quindi vale per ogni $n$, e aumentando i giri diventa piccola quanto si vuole [@rabin1980].
:::

::: solution exr:prt-aks-source
Per $\gcd(a, n) = 1$, $n$ è primo se e solo se $(x + a)^n \equiv x^n + a$ modulo $n$, come polinomi. Per un primo, i coefficienti binomiali intermedi si annullano. Per un $n$ composto con un primo $p$ tale che $p^k$ divide esattamente $n$, $p^k \nmid \binom{n}{p}$, quindi il coefficiente di $x^p$ non è 0. Il test verifica l'identità modulo $x^r - 1$ e $n$ per un piccolo $r$ e poche basi $a$, e dimostra che questo decide comunque la primalità [@agrawal2004].
:::

::: solution exr:prt-carmichael-source
Scelgono $L$ con molti divisori, e trovano molti primi $p$ con $p - 1 \mid L$. I resti di questi primi modulo $L$ appartengono al gruppo degli elementi invertibili modulo $L$, e un conteggio mostra che molti prodotti di primi distinti di questo tipo sono $\equiv 1 \pmod L$. Ogni prodotto $n$ di questo tipo ha $p - 1 \mid L \mid n - 1$ per ognuno dei suoi fattori primi, quindi è un numero di Carmichael per il criterio di Korselt [@alford1994].
:::

::: solution exr:prt-rsa250-source
Tutte e due le fattorizzazioni hanno usato il crivello del campo di numeri, con il programma CADO-NFS. La fase di crivello, che raccoglie le relazioni, ha richiesto la maggior parte del tempo, e l'algebra lineare il resto. RSA-240 ha richiesto circa 900 anni di calcolo di un singolo core e RSA-250 circa 2700, misurati su processori a 2.1 GHz [@boudot2020].
:::

::: solution exr:prt-compute-test
I due test concordano. Esattamente due dei numeri sono primi, $10^{100} + 267$ e $10^{100} + 949$. Poiché $\log 10^{100} \approx 230$, il teorema dei numeri primi prevede circa $1000/230 \approx 4.3$ primi.
:::

::: solution exr:prt-compute-rho
$2^{59} - 1 = 179951 \cdot 3203431780337$, trovato con $c = 1$ dopo 444 passi del metodo di Floyd, contro $\sqrt{179951} \approx 424$. Con `math/big`, $2^{67} - 1 = 193707721 \cdot 761838257287$, dopo 5528 passi, contro $\sqrt{193707721} \approx 13918$.
:::
