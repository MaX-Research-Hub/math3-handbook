---
title: La funzione di Carmichael
source: content/T1-elementary-number-theory/02-primitive-roots/06-ord-carmichael.md
source_hash: "9c9428a8"
translator: agent
reviewed_by: ""
---

Modulo 15 non esiste radice primitiva, e ogni elemento invertibile soddisfa $a^4 \equiv 1$, benché $\varphi(15) = 8$. Per moduli privi di radice primitiva, l'esponente di Eulero è troppo grande. Il miglior esponente ha un nome.

::: definition def:ord-carmichael (Funzione di Carmichael)
Sia $n \geq 2$. La **funzione di Carmichael** $\lambda_C(n)$ è il più piccolo $e \geq 1$ tale che $a^e \equiv 1 \pmod n$ per ogni elemento invertibile $a$ modulo $n$.
:::

La maggior parte dei testi scrive $\lambda(n)$. In questo volume scriviamo $\lambda_C(n)$, perché il Capitolo 5 usa $\lambda(n)$ per la funzione di Liouville. Per la @prop:ord-divides, $a^e \equiv 1$ per ogni elemento invertibile esattamente quando ogni ordine divide $e$. Quindi $\lambda_C(n)$ è il minimo comune multiplo degli ordini degli elementi invertibili, e divide $\varphi(n)$.

::: proposition prop:ord-carmichael-formula (Calcolo della funzione di Carmichael)
1. Per un primo dispari $p$ e $k \geq 1$, $\lambda_C(p^k) = \varphi(p^k) = p^{k-1}(p - 1)$. Inoltre $\lambda_C(2) = 1$, $\lambda_C(4) = 2$, e $\lambda_C(2^k) = 2^{k-2}$ per $k \geq 3$.
2. Se $\gcd(m, n) = 1$, allora $\lambda_C(mn) = \operatorname{lcm}(\lambda_C(m), \lambda_C(n))$.
3. Esiste un elemento invertibile modulo $n$ di ordine $\lambda_C(n)$.

Quindi $\lambda_C(n) = \varphi(n)$ esattamente quando $n$ ha una radice primitiva.
:::

::: proof
1. Quando $n$ ha una radice primitiva, il suo ordine $\varphi(n)$ è uno degli ordini, quindi $\lambda_C(n) = \varphi(n)$. Per $2^k$ con $k \geq 3$, ogni elemento invertibile soddisfa $a^{2^{k-2}} \equiv 1$, e 5 ha ordine $2^{k-2}$, per la @prop:ord-two-power.
2. Per il @thm:zn-crt-map, gli elementi invertibili modulo $mn$ corrispondono alle coppie formate da un elemento invertibile modulo $m$ e un elemento invertibile modulo $n$. Un elemento invertibile $a$ soddisfa $a^e \equiv 1 \pmod{mn}$ esattamente quando $a^e \equiv 1$ modulo $m$ e modulo $n$. Quindi $a^e \equiv 1$ vale per tutti gli elementi invertibili modulo $mn$ esattamente quando $\lambda_C(m) \mid e$ e $\lambda_C(n) \mid e$.
3. Scrivi $n = q_1 \cdots q_r$ con potenze di primi $q_i$ a due a due coprimi. Per la parte 1, ogni $q_i$ ha un elemento invertibile $g_i$ di ordine $\lambda_C(q_i)$. Per il teorema cinese dei resti esiste un $a$ con $a \equiv g_i \pmod{q_i}$ per ogni $i$. Il suo ordine modulo $n$ è il minimo comune multiplo degli ordini modulo i vari $q_i$, che è $\lambda_C(n)$ per la parte 2.

L'ultima affermazione segue dalla parte 3: $\lambda_C(n) = \varphi(n)$ significa che qualche elemento invertibile ha ordine $\varphi(n)$.
:::

Alcuni valori:

$$
\begin{array}{c|ccccccccc} n & 8 & 12 & 15 & 16 & 20 & 24 & 65 & 105 & 561 \\ \hline \varphi(n) & 4 & 4 & 8 & 8 & 8 & 8 & 48 & 48 & 320 \\ \lambda_C(n) & 2 & 2 & 4 & 4 & 4 & 2 & 12 & 12 & 80 \end{array}
$$

Per $561 = 3 \cdot 11 \cdot 17$, $\lambda_C(561) = \operatorname{lcm}(2, 10, 16) = 80$. Poiché 80 divide $560$, ogni elemento invertibile soddisfa $a^{560} \equiv 1 \pmod{561}$, come se 561 fosse un primo. Carmichael trovò questo numero nel 1910, e il Capitolo 11 studia questi numeri, che ingannano il test di Fermat. Modulo 24, $\lambda_C(24) = 2$, quindi ogni elemento invertibile è l'inverso di se stesso.

La funzione di Carmichael dà anche il miglior esponente per RSA. Se $n = pq$ e $ed \equiv 1 \pmod{\lambda_C(n)}$, allora $(m^e)^d \equiv m$ per ogni elemento invertibile $m$, perché $m^{ed} = m \cdot (m^{\lambda_C(n)})^t \equiv m$. Qui $\lambda_C(pq) = \operatorname{lcm}(p - 1, q - 1)$, che è minore di $\varphi(pq) = (p - 1)(q - 1)$, poiché tutti e due i fattori sono pari.

::: check chk:ord-carmichael
1. Calcola $\lambda_C(100)$ e $\lambda_C(1001)$, dove $1001 = 7 \cdot 11 \cdot 13$.
2. Trova un elemento invertibile modulo 15 di ordine 4.
3. Dimostra che $a^{12} \equiv 1 \pmod{65}$ per ogni $a$ coprimo con 65.
:::
