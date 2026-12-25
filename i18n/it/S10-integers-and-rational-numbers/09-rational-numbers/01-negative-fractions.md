---
title: Frazioni negative
source: content/S10-integers-and-rational-numbers/09-rational-numbers/01-negative-fractions.md
source_hash: "dd779f21"
translator: agent
reviewed_by: ""
---

Lunedì il livello del lago è di $-\tfrac{3}{4}$ metri. Dove si trova questo numero sulla retta dei numeri? Parti da $\tfrac{3}{4}$. È tre quarti a destra di 0, tra 0 e 1. Il suo [[opposite-number|opposto]] $-\tfrac{3}{4}$ è il suo simmetrico rispetto a 0. Quindi sta tre quarti a sinistra di 0, tra $-1$ e 0, come mostra la @fig:rq-opening. Lo stesso ragionamento colloca ogni frazione negativa.

::: definition def:rq-negative-fraction (Frazione negativa) {lean="none: school language for the opposite of a positive fraction; in Mathlib it is the negation of a positive element of Rat"}
Una frazione negativa è l'opposto di una frazione positiva. Per numeri naturali $a$ e $b$ con $a$ e $b$ maggiori di 0, il numero $-\tfrac{a}{b}$ è il punto a distanza $\tfrac{a}{b}$ da 0, a sinistra di 0.
:::

Quindi $\lvert -\tfrac{a}{b} \rvert = \tfrac{a}{b}$ e $-\tfrac{a}{b} + \tfrac{a}{b} = 0$, come per ogni numero e il suo opposto.

::: example ex:rq-negative-fractions (Frazioni negative sulla retta)
1. $-\tfrac{1}{2}$ è a metà tra $-1$ e 0.
2. $-\tfrac{5}{2} = -2\tfrac{1}{2}$ è a metà tra $-3$ e $-2$. Come numero decimale è $-2.5$.
3. $-\tfrac{6}{8} = -\tfrac{3}{4}$, perché $\tfrac{6}{8} = \tfrac{3}{4}$ e numeri uguali hanno opposti uguali.
4. $-\tfrac{8}{4} = -2$. Alcune frazioni negative sono numeri interi.
:::

::: example ex:rq-negative-fractions-non (Un controesempio)
Leo colloca $-\tfrac{3}{4}$ tra $-3$ e $-4$, perché vede le cifre 3 e 4. Ma $\tfrac{3}{4}$ è minore di 1. Quindi il suo simmetrico $-\tfrac{3}{4}$ dista meno di 1 unità da 0. Si trova tra $-1$ e 0, non tra $-4$ e $-3$.
:::

## Tre modi per scrivere una frazione negativa

La barra di frazione indica la divisione. Nel Capitolo 6 abbiamo visto che $\tfrac{-12}{3} = (-12) \div 3 = -4$ e $\tfrac{12}{-3} = 12 \div (-3) = -4$. Lo stesso vale per ogni frazione. La @fig:rq-share mostra $-\tfrac{3}{4}$ in due modi. Sulla retta in alto sono tre passi di $-\tfrac{1}{4}$. Sulla retta in basso è una delle 4 parti uguali di $-3$, quindi è $(-3) \div 4$.

::: figure fig:rq-share {fig=s10-rq-share width=0.9}
In alto: tre passi di $-\tfrac{1}{4}$ arrivano a $-\tfrac{3}{4}$. In basso: 4 passi uguali di $-\tfrac{3}{4}$ arrivano a $-3$, quindi $(-3) \div 4 = -\tfrac{3}{4}$.
:::

::: proposition prop:rq-three-ways (Tre modi per scrivere una frazione negativa)
Per numeri naturali $a$ e $b$ con $b$ diverso da 0,
$$-\frac{a}{b} = \frac{-a}{b} = \frac{a}{-b}, \qquad \frac{-a}{-b} = \frac{a}{b}.$$
:::

::: proof
La frazione $\tfrac{-a}{b}$ significa $(-a) \div b$. Nel Capitolo 6 il quoziente $(-a) \div b$ è l'unico numero $c$ tale che $c \times b = -a$. Proviamo con $c = -\tfrac{a}{b}$. Un numero negativo per un numero positivo dà un numero negativo, quindi $(-\tfrac{a}{b}) \times b = -(\tfrac{a}{b} \times b) = -a$. Quindi $c = -\tfrac{a}{b}$ va bene, e il quoziente è unico. Perciò $\tfrac{-a}{b} = -\tfrac{a}{b}$. Allo stesso modo, $(-\tfrac{a}{b}) \times (-b) = \tfrac{a}{b} \times b = a$, perché due fattori negativi danno un prodotto positivo. Quindi $\tfrac{a}{-b} = -\tfrac{a}{b}$. Infine, $\tfrac{a}{b} \times (-b) = -a$, quindi $\tfrac{-a}{-b} = \tfrac{a}{b}$.
:::

Quindi un segno meno davanti a una frazione può passare al numeratore o al denominatore. Due segni meno in una frazione si annullano. In questo libro mettiamo il segno meno davanti o al numeratore e teniamo il denominatore positivo.

::: example ex:rq-three-ways (Spostare il segno meno)
1. $\tfrac{-5}{8} = \tfrac{5}{-8} = -\tfrac{5}{8}$.
2. $\tfrac{-6}{-10} = \tfrac{6}{10} = \tfrac{3}{5}$.
3. $\tfrac{7}{-21} = -\tfrac{7}{21} = -\tfrac{1}{3}$. Per semplificare, dividi per $\gcd(7, 21) = 7$, come nel Capitolo 8.
4. $-\tfrac{-2}{3} = \tfrac{2}{3}$, perché l'opposto di $-\tfrac{2}{3}$ è $\tfrac{2}{3}$.
:::

## Un metodo per collocare una frazione negativa

::: example ex:rq-method-place (Collocare una frazione negativa)
Colloca $-\tfrac{7}{3}$ sulla retta dei numeri.

Passo 1. Per il momento lascia da parte il segno e scrivi $\tfrac{7}{3}$ come numero misto: $7 = 2 \times 3 + 1$, quindi $\tfrac{7}{3} = 2\tfrac{1}{3}$.

Passo 2. Colloca $\tfrac{7}{3}$: è tra 2 e 3, a un terzo della strada da 2 a 3.

Passo 3. Prendi il simmetrico rispetto a 0. Quindi $-\tfrac{7}{3}$ è tra $-3$ e $-2$, a un terzo della strada da $-2$ a $-3$.

Passo 4. Verifica: $-\tfrac{7}{3} = -2\tfrac{1}{3}$ e $-3 < -2\tfrac{1}{3} < -2$.
:::

::: pitfall pit:rq-mixed (Un numero misto negativo)
Il numero misto $-2\tfrac{1}{3}$ è l'opposto di $2\tfrac{1}{3}$. Quindi $-2\tfrac{1}{3} = -(2 + \tfrac{1}{3}) = -2 - \tfrac{1}{3}$. Non è $-2 + \tfrac{1}{3}$, che è $-1\tfrac{2}{3}$. Il segno meno riguarda tutto il numero misto, sia la parte intera sia la parte frazionaria.
:::

::: check chk:rq-negative-fractions
1. Tra quali due numeri interi si trova $-\tfrac{11}{4}$? Scrivilo come numero misto.
2. Scrivi $\tfrac{9}{-12}$ con il segno meno davanti e ridotto ai minimi termini.
3. $\tfrac{-4}{-5}$ è positivo o negativo?
4. Quale numero è $-1\tfrac{1}{2}$: $-\tfrac{1}{2}$ o $-\tfrac{3}{2}$?
:::
