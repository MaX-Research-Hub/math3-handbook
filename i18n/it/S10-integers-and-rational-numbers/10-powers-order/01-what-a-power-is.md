---
title: Che cos'è una potenza
source: content/S10-integers-and-rational-numbers/10-powers-order/01-what-a-power-is.md
source_hash: "89d795ed"
translator: agent
reviewed_by: ""
---

Le cellule della figura iniziale raddoppiano ogni ora. Dopo 5 ore il loro numero è $2 \times 2 \times 2 \times 2 \times 2$, un prodotto di cinque fattori tutti uguali a 2. Una fila di fattori uguali è lunga da scrivere, ed è facile sbagliare a contarli. Per questo scriviamo il fattore una volta sola e, in piccolo, in alto alla sua destra, il numero dei fattori.

::: definition def:pwr-power (Potenza, base ed esponente) {lean="none: the school definition as a repeated product for a whole exponent of at least 1; Mathlib defines Monoid.npow by recursion, with pow_succ"}
Sia $a$ un numero e $n$ un numero naturale con $n \ge 1$. La **potenza** $a^{n}$ è il prodotto di $n$ fattori, ciascuno uguale ad $a$:
$$a^{n} = a \times a \times \cdots \times a \quad (n \text{ fattori}).$$
Il numero $a$ è la **base** della potenza e $n$ è l'**esponente**. Per $n = 1$ il prodotto ha un solo fattore, quindi $a^{1} = a$.
:::

$2^{5}$ si legge «2 elevato alla quinta» o «2 alla quinta». Una potenza con esponente 2 si chiama quadrato e una potenza con esponente 3 si chiama cubo. I nomi vengono dalla geometria, come mostra la @fig:pwr-square-cube. Un quadrato di lato 4 ha $4^{2} = 16$ quadratini, e un cubo di spigolo 2 ha $2^{3} = 8$ cubetti unitari.

::: figure fig:pwr-square-cube {fig=s10-pwr-square-cube width=0.6}
A sinistra: un quadrato di lato 4 contiene $4 \times 4 = 4^{2} = 16$ quadratini. A destra: un cubo di spigolo 2 contiene $2 \times 2 \times 2 = 2^{3} = 8$ cubetti unitari.
:::

::: example ex:pwr-power (Potenze)
1. $2^{5} = 2 \times 2 \times 2 \times 2 \times 2 = 32$. La base è 2 e l'esponente è 5.
2. $5^{2} = 5 \times 5 = 25$, «5 al quadrato».
3. $3^{4} = 3 \times 3 \times 3 \times 3 = 81$.
4. $1^{7} = 1$: ogni potenza di 1 è 1.
5. $0^{3} = 0 \times 0 \times 0 = 0$.
6. $(\tfrac{1}{2})^{3} = \tfrac{1}{2} \times \tfrac{1}{2} \times \tfrac{1}{2} = \tfrac{1}{8}$.
:::

::: example ex:pwr-power-non (Un controesempio)
Leo scrive $2^{5} = 10$. Ha moltiplicato la base per l'esponente. Ma $2 \times 5$ è la somma di cinque 2, mentre $2^{5}$ è il prodotto di cinque 2. Il prodotto è $2 \times 2 \times 2 \times 2 \times 2 = 32$, non 10.
:::

## Potenze di 10

Le potenze di 10 sono facili da scrivere: $10^{1} = 10$, $10^{2} = 100$, $10^{3} = 1000$, e $10^{6}$ è un milione. Le usiamo per le misure grandi. Un chilometro è $10^{3}$ metri, e un chilometro quadrato è $10^{6}$ metri quadrati.

::: proposition prop:pwr-ten (Potenze di 10)
Per ogni numero naturale $n \ge 1$, il numero $10^{n}$ si scrive come la cifra 1 seguita da $n$ zeri. Per numeri naturali $m$ e $n$ almeno uguali a 1, vale $10^{m} \times 10^{n} = 10^{m + n}$.
:::

::: proof
Per moltiplicare un numero naturale per 10, si scrive uno 0 in fondo. La potenza $10^{n}$ si ottiene partendo da 1 e moltiplicando per 10 in tutto $n$ volte, quindi dopo l'1 ci sono $n$ zeri. Per la seconda parte, $10^{m} \times 10^{n}$ è un prodotto di $m$ fattori uguali a 10 e poi altri $n$ fattori uguali a 10. In tutto sono $m + n$ fattori uguali a 10, cioè $10^{m + n}$.
:::

Lo stesso conteggio vale per ogni base: $a^{m} \times a^{n} = a^{m + n}$, perché $m$ fattori $a$ e altri $n$ fattori $a$ sono in tutto $m + n$ fattori $a$. Per esempio, $2^{3} \times 2^{2} = 2^{5} = 32$. S15 studia questa regola e le altre regole delle potenze.

## Un metodo per calcolare una potenza

::: example ex:pwr-method-power (Calcolare una potenza passo per passo)
Calcola $3^{5}$ senza calcolatrice.

Passo 1. Scrivi il prodotto: $3^{5} = 3 \times 3 \times 3 \times 3 \times 3$.

Passo 2. Moltiplica da sinistra, un fattore alla volta: $3 \times 3 = 9$, poi $9 \times 3 = 27$, poi $27 \times 3 = 81$.

Passo 3. Moltiplica per l'ultimo fattore: $81 \times 3 = 243$.

Passo 4. Conta i fattori per controllare: dopo il primo 3 hai moltiplicato per 3 quattro volte, quindi i fattori sono cinque. Dunque $3^{5} = 243$.
:::

Ogni potenza è la precedente moltiplicata per la base: $3^{5} = 3^{4} \times 3$. Per questo le potenze crescono in fretta. Le potenze di 2 sono 2, 4, 8, 16, 32, 64, 128, 256, 512 e 1024.

::: pitfall pit:pwr-swap (La base e l'esponente non si scambiano)
$2^{3} = 8$ ma $3^{2} = 9$. In una potenza la base e l'esponente hanno ruoli diversi, quindi non si possono scambiare. L'unica eccezione, con due numeri naturali diversi, è $2^{4} = 16 = 4^{2}$.
:::

::: check chk:pwr-what-a-power-is
1. Scrivi come potenza: $7 \times 7 \times 7$ e $\tfrac{2}{3} \times \tfrac{2}{3}$.
2. Calcola $2^{6}$, $4^{3}$ e $10^{5}$.
3. Indica la base e l'esponente di $9^{4}$.
4. Qual è più grande: $2^{10}$ o $10^{3}$?
:::
