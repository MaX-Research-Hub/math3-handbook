---
title: Soluzioni
source: content/T1-elementary-number-theory/02-primitive-roots/solutions.md
source_hash: "37a5a92e"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:ord-order
1. $3^3 = 27 \equiv 1$, quindi $\operatorname{ord}_{13}(3) = 3$. Per il 2 si provano i divisori di 12: $2^2 = 4$, $2^3 = 8$, $2^4 \equiv 3$ e $2^6 = 64 \equiv 12$ non sono 1, quindi $\operatorname{ord}_{13}(2) = 12$.
2. Esattamente quando $3 \mid m$. Poiché $100 = 3 \cdot 33 + 1$, si ha $2^{100} \equiv 2 \pmod 7$.
3. $a^8$ ha ordine $12/\gcd(8, 12) = 3$, e $a^5$ ha ordine $12/\gcd(5, 12) = 12$.
:::

::: answer chk:ord-counting
1. I divisori di 20 sono 1, 2, 4, 5, 10 e 20, e $1 + 1 + 2 + 4 + 4 + 8 = 20$.
2. $\varphi(5) = 4$ elementi invertibili hanno ordine 5 e $\varphi(6) = 2$ hanno ordine 6. Nessuno ha ordine 7, poiché 7 non divide 30.
3. Gli elementi invertibili di ordine 2 modulo 15 sono 4, 11 e 14. Sono tre, più di $\varphi(2) = 1$, perché 15 non è primo.
:::

::: answer chk:ord-primitive-p
1. 3 e 5. Le potenze di 3 sono $3, 2, 6, 4, 5, 1$, e $5 \equiv 3^5$ con $\gcd(5, 6) = 1$.
2. $28 = 2^2 \cdot 7$, quindi si provano gli esponenti 14 e 4. $2^4 = 16$, e $2^7 = 128 \equiv 12$, quindi $2^{14} \equiv 144 \equiv -1$. Nessuno dei due è 1.
3. Le potenze $3^k$ con $k$ dispari: 3, 10, 5, 11, 14, 7, 12 e 6.
:::

::: answer chk:ord-which-n
1. $18 = 2 \cdot 9$, $25$, $50 = 2 \cdot 25$ e $54 = 2 \cdot 27$ ne hanno una. $28 = 4 \cdot 7$ e $100 = 4 \cdot 25$ non ne hanno nessuna.
2. Modulo 9, $2^2 = 4$ e $2^3 = 8$ non valgono 1, quindi 2 ha ordine $6 = \varphi(9)$. Poiché $2^{3-1} = 4 \not\equiv 1 \pmod 9$, la parte 1 della @prop:ord-lift-prime-power mostra che 2 è una radice primitiva anche modulo 27.
3. $5^2 = 25 \equiv 9$, e $7 \equiv -9$, quindi $7 \equiv -5^2 \pmod{16}$.
:::

::: answer chk:ord-indices
1. $\operatorname{ind}_2(10) = 10$ e $\operatorname{ind}_2(12) = 6$. Ora $120 \equiv 3 \pmod{13}$, e $\operatorname{ind}_2(3) = 4 \equiv 10 + 6 \pmod{12}$.
2. Qui $\gcd(3, 12) = 3$, quindi un elemento invertibile è un cubo esattamente quando il suo indice è un multiplo di 3. Quindi 2 (indice 1) non è un cubo, mentre 5 (indice 9) e 8 (indice 3) lo sono: $7^3 \equiv 5$ e $2^3 = 8$.
3. La chiave è $19^3 \bmod 23$. Ora $19^2 = 361 \equiv 16$ e $16 \cdot 19 = 304 \equiv 5$, quindi la chiave è 5.
:::

::: answer chk:ord-carmichael
1. $\lambda_C(100) = \operatorname{lcm}(\lambda_C(4), \lambda_C(25)) = \operatorname{lcm}(2, 20) = 20$, e $\lambda_C(1001) = \operatorname{lcm}(6, 10, 12) = 60$.
2. 2 ha ordine 4 modulo 15: $2^2 = 4$ e $2^4 = 16 \equiv 1$.
3. $\lambda_C(65) = \operatorname{lcm}(\lambda_C(5), \lambda_C(13)) = \operatorname{lcm}(4, 12) = 12$.
:::

::: answer chk:ord-decimals
1. $\operatorname{ord}_{21}(10) = \operatorname{lcm}(\operatorname{ord}_3(10), \operatorname{ord}_7(10)) = \operatorname{lcm}(1, 6) = 6$, e $1/21 = 0.047619\ldots$. Poiché $1000 = 37 \cdot 27 + 1$, $\operatorname{ord}_{27}(10) = 3$, e $1/27 = 0.037037\ldots$.
2. 4 è un quadrato. Per un primo dispari $p$, $4^{(p-1)/2} = 2^{p-1} \equiv 1$, quindi l'ordine di 4 è al più $(p - 1)/2$.
3. Il periodo è 5 esattamente quando $p \mid 10^5 - 1$ e $p \nmid 10 - 1$. Quindi $p = 41$ oppure $p = 271$: $1/41 = 0.02439\ldots$ e $1/271 = 0.00369\ldots$.
:::

## Esercizi

::: solution exr:ord-by-hand
Modulo 17, $2^4 = 16 \equiv -1$, quindi $2^8 \equiv 1$, e l'ordine di 2 è 8. Inoltre $3^4 = 81 \equiv 13$ e $3^8 \equiv 169 \equiv -1$, quindi 3 ha ordine 16. Anche $5^2 \equiv 8$, $5^4 \equiv 13$ e $5^8 \equiv -1$, quindi 5 ha ordine 16. Modulo 20, $3^2 = 9$ e $3^4 = 81 \equiv 1$, quindi 3 ha ordine 4. E $7^2 = 49 \equiv 9$, quindi $7^4 \equiv 1$, e 7 ha ordine 4.
:::

::: solution exr:ord-find-roots
Modulo 13: 2, 6, 7 e 11, che sono $\varphi(12) = 4$ radici. Modulo 17: 3, 5, 6, 7, 10, 11, 12 e 14, che sono $\varphi(16) = 8$. Modulo 25: 2 è una radice primitiva modulo 5, e $2^4 = 16 \not\equiv 1 \pmod{25}$, quindi 2 è una radice primitiva modulo 25 per la @prop:ord-lift-prime-power. Tutte le radici primitive modulo 25 sono le $2^k$ con $\gcd(k, 20) = 1$: 2, 3, 8, 12, 13, 17, 22 e 23, che sono $\varphi(20) = 8$.
:::

::: solution exr:ord-small-periods
I periodi sono 6, 6 e 16, poiché $\operatorname{ord}_7(10) = 6$, $\operatorname{ord}_{13}(10) = 6$ e $\operatorname{ord}_{17}(10) = 16$. Le cifre decimali di $k/7$ sono $0.142857\ldots$, $0.285714\ldots$, $0.428571\ldots$, $0.571428\ldots$, $0.714285\ldots$ e $0.857142\ldots$. Moltiplicando $1/7$ per $10^j$ si spostano le sue cifre di $j$ posizioni a sinistra, e la parte frazionaria di $10^j/7$ è $r/7$ con $r = 10^j \bmod 7$. Poiché 10 è una radice primitiva modulo 7, $r$ percorre $1, \dots, 6$, quindi ogni $k/7$ è uno spostamento del blocco di $1/7$.
:::

::: solution exr:ord-index-solve
Per $x^2 \equiv 10$: $2y \equiv \operatorname{ind}_2(10) = 10 \pmod{12}$, quindi $y \equiv 5 \pmod 6$, $y = 5$ oppure 11, e $x \equiv 6$ oppure 7. Infatti $36 \equiv 49 \equiv 10$. Per $5^x \equiv 8$: $9x \equiv 3 \pmod{12}$, quindi $3x \equiv 1 \pmod 4$ e $x \equiv 3 \pmod 4$. Modulo 12, $x = 3, 7, 11$, poiché 5 ha ordine 4.
:::

::: solution exr:ord-product-roots
Sia $g$ una radice primitiva. Le radici primitive sono $g^k$ con $1 \leq k < p - 1$ e $\gcd(k, p - 1) = 1$, quindi il loro prodotto è $g^S$ con $S$ la somma di questi $k$. L'applicazione $k \mapsto p - 1 - k$ le accoppia, quindi $S = \varphi(p - 1)(p - 1)/2$. Per $p > 3$, $\varphi(p - 1)$ è pari, quindi $p - 1$ divide $S$, e $g^S \equiv 1$. Per $p = 3$ l'unica radice primitiva è $2 \equiv -1$.
:::

::: solution exr:ord-inverse-order
$(n - 1)^2 \equiv (-1)^2 = 1$, e $-1 \not\equiv 1$ per $n \geq 3$, quindi l'ordine è 2. Inoltre $(a^{-1})^k \equiv 1$ esattamente quando $a^k \equiv 1$, quindi $a$ e $a^{-1}$ hanno lo stesso ordine. Sia $a$ di ordine dispari $d$. Se $(-a)^m \equiv 1$ con $m$ dispari, allora $a^m \equiv -1$, quindi $a^{2m} \equiv 1$ e $d \mid 2m$, quindi $d \mid m$ e $a^m \equiv 1 \not\equiv -1$, una contraddizione. Quindi $m$ è pari, $a^m \equiv 1$ e $d \mid m$, quindi $2d \mid m$. Inoltre $(-a)^{2d} = a^{2d} \equiv 1$. Quindi $-a$ ha ordine $2d$.
:::

::: solution exr:ord-fifth-powers
Qui $\varphi(11) = 10$. Per $k = 5$, $d = 5$, e $3^{10/5} = 9 \not\equiv 1$, quindi non esiste soluzione. Per $k = 3$, $d = 1$, quindi esiste esattamente una soluzione. Poiché $3 \cdot 7 = 21 \equiv 1 \pmod{10}$, $x = 3^7$ funziona: $(3^7)^3 = 3^{21} = (3^{10})^2 \cdot 3 \equiv 3$. Dato che $3^5 = 243 \equiv 1$, si ha $x \equiv 3^7 \equiv 9$, e $9^3 = 729 \equiv 3$. Le quinte potenze degli elementi invertibili formano $10/5 = 2$ classi, 1 e 10.
:::

::: solution exr:ord-fermat-primes
$p - 1 = 2^{2^m}$ ha l'unico fattore primo 2. Per la @prop:ord-test, $g$ è una radice primitiva esattamente quando $g^{(p-1)/2} \not\equiv 1$. Per il @thm:ord-power-residue con $k = 2$, $g$ è un quadrato esattamente quando $g^{(p-1)/2} \equiv 1$. Quindi le radici primitive sono i non quadrati, e ce ne sono $\varphi(p - 1) = (p - 1)/2$. Modulo 17, $3^8 \equiv -1$, quindi 3 è una radice primitiva.
:::

::: solution exr:ord-order-crt
Poiché $\gcd(m, n) = 1$, $a^e \equiv 1 \pmod{mn}$ esattamente quando $a^e \equiv 1$ modulo $m$ e modulo $n$, cioè quando tutti e due gli ordini dividono $e$, per la @prop:ord-divides. Il più piccolo di tali $e$ è il loro minimo comune multiplo. Quindi $\operatorname{ord}_{91}(2) = \operatorname{lcm}(3, 12) = 12$ e $\operatorname{ord}_{143}(3) = \operatorname{lcm}(5, 3) = 15$.
:::

::: solution exr:ord-safe-prime
$\varphi(q) = 2p$, quindi ogni ordine è 1, 2, $p$ oppure $2p$. L'ordine 1 significa $a = 1$. L'ordine 2 significa $a^2 \equiv 1$. Per il @thm:zn-lagrange, $x^2 - 1$ ha solo le radici $\pm 1$, quindi $a \equiv -1$. Se $a$ ha ordine $p$, allora $(-a)^p = -a^p \equiv -1$ e $(-a)^2 = a^2 \not\equiv 1$, quindi $-a$ ha ordine $2p$. Se $a$ ha ordine $2p$, allora $a^p \equiv -1$, poiché il suo quadrato è 1 e non è 1, quindi $(-a)^p \equiv 1$ e $-a$ ha ordine $p$. Per $q = 23$, 5 ha ordine 22, e $-5 \equiv 18$ ha ordine 11.
:::

::: solution exr:ord-power-sums
Sia $g$ una radice primitiva. Gli elementi invertibili $1, \dots, p - 1$ sono $g^0, \dots, g^{p-2}$, quindi la somma è $\sum_{i=0}^{p-2} r^i$ con $r = g^k$. Se $(p - 1) \mid k$, allora $r \equiv 1$ e la somma è $p - 1 \equiv -1$. Altrimenti $r \not\equiv 1$, e $(r - 1) \sum_{i=0}^{p-2} r^i = r^{p-1} - 1 \equiv 0$. Poiché $r - 1$ è invertibile, la somma è $\equiv 0$.
:::

::: solution exr:ord-universal-exponent
1. Ogni ordine divide $\varphi(n)$, quindi anche il loro minimo comune multiplo lo fa. Per $n \geq 3$, l'elemento invertibile $-1$ ha ordine 2, quindi $2 \mid \lambda_C(n)$.
2. Per la @prop:ord-carmichael-formula, $\lambda_C(n)$ è il minimo comune multiplo di $\lambda_C(q)$ sulle potenze di primi $q$ di $n$. Quindi $\lambda_C(n) \leq 2$ esattamente quando ogni $\lambda_C(q) \leq 2$. Tra le potenze di primi dispari solo $q = 3$ ha $\lambda_C(q) = p^{k-1}(p - 1) \leq 2$, e tra le potenze di 2 solo 2, 4 e 8 lo hanno. Quindi $\lambda_C(n) \leq 2$ esattamente quando $n \mid 24$, e $\lambda_C(n) = 2$ per i divisori $n \geq 3$ di 24.
:::

::: solution exr:ord-midy
1. Per $0 < a < n$, le cifre di $a/n$ si ripetono con periodo $j$ a partire dalla prima cifra esattamente quando $(10^j - 1)a/n$ è un intero. Poiché $\gcd(a, n) = 1$, questo significa $n \mid 10^j - 1$, come nella @prop:ord-decimal-period. Aggiungere un intero ad $a/n$ non cambia le sue cifre dopo la virgola. Quindi il periodo è $\operatorname{ord}_n(10)$. È 42 per $1/49$ e $\operatorname{lcm}(6, 2) = 6$ per $1/77$.
2. $(10^k)^2 \equiv 1$ e $10^k \not\equiv 1$, quindi $10^k \equiv -1$ per il @thm:zn-lagrange. Scrivi $10^k = pt - 1$. Allora la parte frazionaria di $10^k/p$ è $1 - 1/p$. Sia il blocco $H \cdot 10^k + L$ con metà $H$ e $L$. Le cifre di $10^k/p$ dopo la virgola sono quelle di $1/p$ spostate di $k$ posizioni, quindi la sua parte frazionaria è $(L \cdot 10^k + H)/(10^{2k} - 1)$. Ora $1/p = (H \cdot 10^k + L)/(10^{2k} - 1)$, e la somma di $1/p$ e della parte frazionaria di $10^k/p$ è 1. Quindi $(H + L)(10^k + 1) = 10^{2k} - 1$, e $H + L = 10^k - 1$.
:::

::: hint exr:ord-hooley
Il prodotto sugli primi minori di 1000 è circa $0.37400$, mentre il prodotto completo è $0.3739558\ldots$, vicino al conteggio. Per un primo $p$, 2 non è radice primitiva esattamente quando $2^{(p-1)/q} \equiv 1$ per un primo $q \mid p - 1$, cioè quando 2 è un residuo $q$-esimo, per il @thm:ord-power-residue. Euristicamente, $q \mid p - 1$ per una frazione $1/(q - 1)$ dei primi, e in tal caso 2 è una $q$-esima potenza per una frazione $1/q$ di essi. Se questi eventi fossero indipendenti per diversi $q$, la proporzione di primi che hanno 2 come radice primitiva sarebbe $A$. Il lavoro di Hooley mostra che l'errore in questa stima è piccolo, sotto l'ipotesi.
:::

::: hint exr:ord-heath-brown
1. I numeri 2, 3 e 5 sono primi, e nessuno è $-1$ o un quadrato. Al massimo due primi non soddisfano la congettura, quindi uno dei tre la soddisfa.
2. Per il @thm:ord-power-residue con $k = 2$, un elemento invertibile è un quadrato esattamente quando il suo indice è pari. Se $\operatorname{ind}(a)$ e $\operatorname{ind}(b)$ sono dispari, allora $\operatorname{ind}(ab) \equiv \operatorname{ind}(a) + \operatorname{ind}(b)$ è pari modulo il numero pari $p - 1$. Un quadrato non è una radice primitiva, quindi se $a$ e $b$ sono radici primitive, allora $ab$ non lo è.
:::

::: hint exr:ord-diffie-hellman-paper
Da $A$ l'ascoltatore calcola $a = \operatorname{ind}_g(A)$ e poi la chiave $B^a$. Con $p = 101$ e $g = 2$: $A = 2^{37} \bmod 101 = 55$ e $B = 2^{58} \bmod 101 = 47$, e sia $47^{37}$ che $55^{58}$ sono $\equiv 82$.
:::

::: solution exr:ord-least-roots-compute
Esegui un ciclo sui primi minori di $10^5$ ottenuti da un crivello e chiama `PrimitiveRoot`. La più grande tra le radici primitive minime è 44, per $p = 71761$. Tra i 9591 primi dispari minori di $10^5$, 3603 hanno la radice primitiva minima 2, una frazione pari a $0.3757$, vicina alla costante di Artin $0.3739558$. Il numero 10 è una radice primitiva per una frazione $0.3772$ dei primi diversi da 2 e 5.
:::
