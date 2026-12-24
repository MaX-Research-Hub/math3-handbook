---
title: "Somme di coefficienti binomiali"
source: content/S21-counting-and-probability/05-binomial-expansion/04-bnt-sums.md
source_hash: "1491e1c8"
translator: agent
reviewed_by: ""
---

Il teorema binomiale vale per tutti i numeri $a$ e $b$. Quando si sostituiscono valori particolari, come $a = b = 1$, il primo membro diventa un numero semplice e il secondo diventa una somma di coefficienti binomiali. Ciascuna di queste somme ha anche una dimostrazione per conteggio.

## La somma di una riga

::: proposition prop:bnt-row-sum (La somma di una riga)
Per ogni numero intero $n \ge 0$,
$$ \binom{n}{0} + \binom{n}{1} + \binom{n}{2} + \dots + \binom{n}{n} = 2^n. $$
:::

::: proof
Poniamo $a = b = 1$ nel @thm:bnt-binomial. Il primo membro è $(1 + 1)^n = 2^n$ e ogni termine del secondo membro è $\binom{n}{k} \cdot 1 \cdot 1$.
:::

La dimostrazione per conteggio considera un insieme con $n$ elementi. Per il Capitolo 1 i suoi sottoinsiemi sono $2^n$. Dividiamoli secondo il loro numero di elementi. Ci sono $\binom{n}{k}$ sottoinsiemi con esattamente $k$ elementi, e ogni sottoinsieme ha un solo numero di elementi, tra 0 e $n$. Quindi la somma dei $\binom{n}{k}$ è il numero di tutti i sottoinsiemi, cioè $2^n$. Per esempio, la riga 10 nella @fig:bnt-row-ten dà come somma $2^{10} = 1024$.

## Pari e dispari

::: proposition prop:bnt-alternating (La somma a segni alterni)
Per ogni numero intero $n \ge 1$,
$$ \binom{n}{0} - \binom{n}{1} + \binom{n}{2} - \dots + (-1)^n \binom{n}{n} = 0. $$
Quindi un insieme con $n \ge 1$ elementi ha tanti sottoinsiemi con un numero pari di elementi quanti con un numero dispari, cioè $2^{n-1}$ di ciascun tipo.
:::

::: proof
Poniamo $a = 1$ e $b = -1$ nel @thm:bnt-binomial. Il primo membro è $(1 - 1)^n = 0^n = 0$, poiché $n \ge 1$, e il secondo è la somma a segni alterni. Portiamo i termini con $k$ dispari dall'altra parte. Allora la somma dei $\binom{n}{k}$ con $k$ pari è uguale alla somma con $k$ dispari. Le due somme danno $2^n$ per la @prop:bnt-row-sum, quindi ciascuna vale $2^{n-1}$.
:::

Per $n = 3$ l'insieme $\{1, 2, 3\}$ ha i sottoinsiemi pari $\{\ \}$, $\{1, 2\}$, $\{1, 3\}$, $\{2, 3\}$ e i sottoinsiemi dispari $\{1\}$, $\{2\}$, $\{3\}$, $\{1, 2, 3\}$: quattro di ciascun tipo, e $1 - 3 + 3 - 1 = 0$.

## Un comitato con un presidente

::: proposition prop:bnt-chair (Ogni coefficiente moltiplicato per il suo $k$)
Per ogni numero intero $n \ge 1$,
$$ 1 \cdot \binom{n}{1} + 2 \cdot \binom{n}{2} + 3 \cdot \binom{n}{3} + \dots + n \cdot \binom{n}{n} = n \cdot 2^{n-1}. $$
:::

::: proof
Un club ha $n$ soci. Contiamo i modi di formare un comitato tra i soci e di designare uno dei membri del comitato come suo presidente. Contiamo in due modi.

Primo modo: dividiamo i casi secondo il numero $k$ di membri del comitato. Ci sono $\binom{n}{k}$ comitati con $k$ membri, e ciascuno ha $k$ scelte per il presidente. Quindi ci sono $k \binom{n}{k}$ modi con un comitato di $k$ membri, e il primo membro dell'uguaglianza conta tutti i modi.

Secondo modo: scegliamo prima il presidente, in $n$ modi. Poi ciascuno degli altri $n - 1$ soci è nel comitato oppure no, quindi ci sono $2^{n-1}$ modi di scegliere il resto del comitato. Questo dà $n \cdot 2^{n-1}$ modi. I due conteggi contano le stesse scelte, quindi sono uguali.
:::

Per $n = 4$: $1 \cdot 4 + 2 \cdot 6 + 3 \cdot 4 + 4 \cdot 1 = 32 = 4 \cdot 2^3$. Il @thm:bdi-mean usa questa somma per trovare la media della distribuzione binomiale.

## Le potenze di 11

Ora possiamo rispondere alla domanda dell'inizio del capitolo. Per il @cor:bnt-special con $x = 10$,
$$ 11^n = (1 + 10)^n = \binom{n}{0} + \binom{n}{1} 10 + \binom{n}{2} 10^2 + \dots + \binom{n}{n} 10^n. $$
Quindi $11^n$ è il numero le cui «cifre» sono $\binom{n}{n}, \dots, \binom{n}{1}, \binom{n}{0}$, lette da sinistra. Per $n \le 4$ tutti i coefficienti sono minori di 10, quindi sono le vere cifre, e $11^4 = 14641$. Alla riga 5 i due numeri 10 non stanno in una sola posizione e ci sono dei riporti:
$$ 11^5 = 1 \cdot 10^5 + 5 \cdot 10^4 + 10 \cdot 10^3 + 10 \cdot 10^2 + 5 \cdot 10 + 1 = 161\,051. $$
La regolarità non si interrompe. È nascosta dai riporti.

## Le potenze crescono in fretta

Quando tutti i termini sono positivi, possiamo toglierne alcuni e ottenere una disuguaglianza.

::: proposition prop:bnt-lower (Una limitazione inferiore per una potenza)
Per ogni numero $x \ge 0$ e per ogni numero intero $n \ge 2$,
$$ (1 + x)^n \ge 1 + nx + \frac{n(n - 1)}{2} x^2 \ge 1 + nx. $$
:::

::: proof
Per il @cor:bnt-special, $(1 + x)^n = 1 + nx + \binom{n}{2} x^2 + \dots + x^n$, e $\binom{n}{2} = \frac{n(n - 1)}{2}$. Per $x \ge 0$ ogni termine è maggiore o uguale a 0. Eliminiamo tutti i termini dopo il terzo e poi anche il terzo.
:::

Per esempio, $1.01^{100} \ge 1 + 100 \cdot 0.01 = 2$. Quindi con un interesse dell'1% in 100 anni un capitale almeno raddoppia. Con $x = 1$ la proposizione dà $2^n \ge 1 + n + \frac{n(n - 1)}{2} > \frac{n^2}{2}$. Quindi $\frac{n}{2^n} < \frac{2}{n}$, e $\frac{n}{2^n}$ diventa piccolo quanto si vuole quando $n$ è grande: $2^n$ cresce molto più in fretta di $n$.

::: check chk:bnt-sums
1. Calcola $\binom{7}{0} + \binom{7}{1} + \dots + \binom{7}{7}$ e $\binom{7}{0} + \binom{7}{2} + \binom{7}{4} + \binom{7}{6}$.
2. Verifica la @prop:bnt-chair per $n = 3$.
3. Calcola $101^3$ con il teorema binomiale.
4. Dimostra che $1.1^{20} \ge 3$ con la @prop:bnt-lower.
:::
