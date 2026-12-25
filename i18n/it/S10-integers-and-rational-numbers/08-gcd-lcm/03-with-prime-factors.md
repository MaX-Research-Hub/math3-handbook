---
title: Con i fattori primi
source: content/S10-integers-and-rational-numbers/08-gcd-lcm/03-with-prime-factors.md
source_hash: "2634d06b"
translator: agent
reviewed_by: ""
---

Gli elenchi di divisori e multipli funzionano con numeri piccoli. Per $\gcd(360, 84)$, gli elenchi sono lunghi. Le [[factorization-into-primes|scomposizioni in fattori primi]] danno un metodo più veloce. Scrivi $360 = 2^3 \times 3^2 \times 5$ e $84 = 2^2 \times 3 \times 7$. Per il Capitolo 7, un divisore comune può usare solo i primi presenti in entrambi i numeri, e ogni primo non più volte di quante compare in ciascuno dei due. Quindi il massimo comune divisore prende i primi comuni, ciascuno più volte possibile: $2^2 \times 3 = 12$.

La @fig:gcl-primes mette i primi in due cerchi. I primi comuni sono nella sovrapposizione. Il loro prodotto è il massimo comune divisore. Il prodotto di tutti i numeri nel disegno è il minimo comune multiplo: $2^3 \times 3^2 \times 5 \times 7 = 2520$.

::: figure fig:gcl-primes {fig=s10-gcl-primes width=0.55}
I primi di $360 = 2^3 \times 3^2 \times 5$ e di $84 = 2^2 \times 3 \times 7$. La sovrapposizione contiene i primi comuni 2, 2 e 3. Il loro prodotto è $\gcd(360, 84) = 12$. Il prodotto di tutti i primi nel disegno è $\operatorname{lcm}(360, 84) = 2520$.
:::

::: proposition prop:gcl-exponents (MCD e mcm dagli esponenti)
Scrivi le scomposizioni in fattori primi di $a$ e $b$. Allora:

1. $\gcd(a, b)$ è il prodotto dei primi presenti in entrambe le scomposizioni, ognuno con il minore dei due esponenti;
2. $\operatorname{lcm}(a, b)$ è il prodotto dei primi presenti in almeno una delle due scomposizioni, ognuno con il maggiore dei due esponenti.

Un primo che manca in una scomposizione ha esponente 0 in quella scomposizione.
:::

::: proof
Per il Capitolo 7, $d$ divide $a$ esattamente quando nessun primo compare in $d$ più volte che in $a$. Quindi $d$ divide sia $a$ sia $b$ quando ogni esponente di $d$ non supera il minore degli esponenti in $a$ e in $b$. Il più grande $d$ di questo tipo usa per ogni primo proprio l'esponente minore. Allo stesso modo, $a$ e $b$ dividono entrambi $m$ quando ogni esponente di $m$ è almeno il maggiore dei due. Il più piccolo $m$ di questo tipo usa proprio l'esponente maggiore.
:::

::: proposition prop:gcl-product (Il MCD per il mcm)
Per tutti i numeri $a$ e $b$, $\gcd(a, b) \times \operatorname{lcm}(a, b) = a \times b$.
:::

::: proof
Consideriamo un primo che ha esponente $i$ in $a$ e $j$ in $b$. In $\gcd(a, b)$ ha come esponente il minore tra $i$ e $j$, e in $\operatorname{lcm}(a, b)$ il maggiore. Il minore più il maggiore dà $i + j$. Quindi il primo ha esponente $i + j$ in entrambi i membri dell'uguaglianza. Questo vale per ogni primo, quindi i due membri sono uguali.
:::

::: example ex:gcl-exponents (Usare gli esponenti)
1. $12 = 2^2 \times 3$ e $18 = 2 \times 3^2$. Allora $\gcd(12, 18) = 2 \times 3 = 6$ e $\operatorname{lcm}(12, 18) = 2^2 \times 3^2 = 36$. Verifica: $6 \times 36 = 216 = 12 \times 18$.
2. $\gcd(360, 84) = 12$ e $\operatorname{lcm}(360, 84) = 2520$. Verifica: $12 \times 2520 = 30{,}240 = 360 \times 84$.
3. $45 = 3^2 \times 5$ e $28 = 2^2 \times 7$ non hanno primi comuni, quindi $\gcd(45, 28) = 1$ e $\operatorname{lcm}(45, 28) = 45 \times 28 = 1260$.
:::

::: example ex:gcl-exponents-non (Un controesempio)
Ben trova $\gcd(12, 18)$ usando gli esponenti maggiori: $2^2 \times 3^2 = 36$. Ma 36 non divide 12, quindi non può essere un divisore comune. Gli esponenti maggiori danno il minimo comune multiplo. Il massimo comune divisore usa gli esponenti minori.
:::

## Un metodo con i fattori primi

::: example ex:gcl-method-primes (Il MCD e il mcm di 120 e 252)
Trova $\gcd(120, 252)$ e $\operatorname{lcm}(120, 252)$.

Passo 1. Scrivi le scomposizioni in fattori primi: $120 = 2^3 \times 3 \times 5$ e $252 = 2^2 \times 3^2 \times 7$.

Passo 2. Fai una tabella degli esponenti. Per 2: 3 e 2. Per 3: 1 e 2. Per 5: 1 e 0. Per 7: 0 e 1.

Passo 3. Prendi gli esponenti minori per il MCD: $2^2 \times 3 = 12$.

Passo 4. Prendi gli esponenti maggiori per il mcm: $2^3 \times 3^2 \times 5 \times 7 = 2520$.

Passo 5. Verifica con la @prop:gcl-product: $12 \times 2520 = 30{,}240$ e $120 \times 252 = 30{,}240$.
:::

::: pitfall pit:gcl-missing-prime (Non dimenticare un primo nel mcm)
Un primo che sta in uno solo dei due numeri non è nel MCD, ma è nel mcm. Nell'esempio qui sopra, 5 e 7 stanno ciascuno in un solo numero. Devono comparire nel mcm, altrimenti il mcm non sarebbe un multiplo di entrambi i numeri.
:::

::: check chk:gcl-with-prime-factors
1. Trova $\gcd(2^3 \times 3^2, 2 \times 3^3 \times 5)$ e il mcm degli stessi due numeri.
2. Usa i fattori primi per trovare $\gcd(90, 84)$ e $\operatorname{lcm}(90, 84)$.
3. $\gcd(a, b) = 4$ e $a \times b = 960$. Trova $\operatorname{lcm}(a, b)$.
4. Perché il MCD usa l'esponente minore e non quello maggiore?
:::
