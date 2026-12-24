---
title: "Il teorema binomiale"
source: content/S21-counting-and-probability/05-binomial-expansion/02-bnt-theorem.md
source_hash: "2173a6f4"
translator: agent
reviewed_by: ""
---

Una somma di due termini, come $a + b$, $x + 2$ o $2x - 3$, si chiama binomio. Questa sezione dà tutti i termini di una potenza di un binomio in una volta sola.

## L'enunciato

Per la @prop:bnt-strings, il coefficiente di $a^{n-k} b^k$ in $(a + b)^n$ è il numero di stringhe di lunghezza $n$ con esattamente $k$ lettere b. Una stringa di questo tipo è determinata quando sappiamo quali $k$ delle $n$ posizioni contengono una lettera b, e il Capitolo 3 conta queste scelte: ce ne sono $\binom{n}{k}$.

::: theorem thm:bnt-binomial (Il teorema binomiale)
Per ogni numero intero $n \ge 0$ e per tutti i numeri $a$ e $b$,
$$ (a + b)^n = \sum_{k=0}^{n} \binom{n}{k} a^{n-k} b^k = a^n + \binom{n}{1} a^{n-1} b + \binom{n}{2} a^{n-2} b^2 + \dots + \binom{n}{n-1} a b^{n-1} + b^n. $$
:::

Questo enunciato è il **teorema binomiale**, noto anche come formula del binomio di Newton. La somma ha $n + 1$ termini. Al crescere di $k$ da 0 a $n$, la potenza di $a$ scende da $n$ a 0 e la potenza di $b$ sale da 0 a $n$. In ogni termine le due potenze hanno somma $n$. I coefficienti sono la riga $n$ del triangolo di Tartaglia. Qui $a^0 = b^0 = 1$, anche quando $a$ o $b$ vale 0.

::: proof
Per $n = 0$ entrambi i membri valgono 1. Sia $n \ge 1$. Per la @prop:bnt-strings, il coefficiente di $a^{n-k} b^k$ è il numero di stringhe di lunghezza $n$ con esattamente $k$ lettere b. Per costruire una stringa di questo tipo, scegliamo le $k$ posizioni delle lettere b tra le $n$ posizioni, e mettiamo la lettera a nelle altre posizioni. Ogni scelta di $k$ posizioni dà esattamente una stringa, e scelte diverse danno stringhe diverse. Quindi queste stringhe sono $\binom{n}{k}$, e il coefficiente è $\binom{n}{k}$.
:::

## Una seconda dimostrazione, per induzione

La prima dimostrazione conta. La seconda dimostrazione usa solo la regola di Tartaglia (@thm:pas-rule) e l'induzione di S20. Spiega perché i coefficienti di ogni potenza derivano dai coefficienti della potenza precedente, come nelle righe del triangolo di Tartaglia.

::: proof
Dimostriamo l'enunciato per induzione su $n$. Per $n = 0$ entrambi i membri valgono 1.

Supponiamo che l'enunciato sia vero per un certo $n \ge 0$. Allora
$$ (a + b)^{n+1} = a(a + b)^n + b(a + b)^n = \sum_{k=0}^{n} \binom{n}{k} a^{n+1-k} b^k + \sum_{k=0}^{n} \binom{n}{k} a^{n-k} b^{k+1}. $$
Nella seconda somma, scriviamo $j$ al posto di $k + 1$. La somma diventa allora $\sum_{j=1}^{n+1} \binom{n}{j-1} a^{n+1-j} b^j$. Ora raccogliamo i termini con $a^{n+1-j} b^j$:

- per $j = 0$, solo la prima somma dà un termine, con coefficiente $\binom{n}{0} = 1 = \binom{n+1}{0}$;
- per $1 \le j \le n$, entrambe le somme danno un termine, e il coefficiente è $\binom{n}{j} + \binom{n}{j-1} = \binom{n+1}{j}$ per la regola di Tartaglia;
- per $j = n + 1$, solo la seconda somma dà un termine, con coefficiente $\binom{n}{n} = 1 = \binom{n+1}{n+1}$.

Quindi $(a + b)^{n+1} = \sum_{j=0}^{n+1} \binom{n+1}{j} a^{n+1-j} b^j$, che è l'enunciato per $n + 1$. Per induzione, l'enunciato è vero per ogni $n \ge 0$.
:::

## Usare il teorema

::: example ex:bnt-x-plus-two (Sviluppa $(x + 2)^5$)
La riga 5 del triangolo di Tartaglia è 1, 5, 10, 10, 5, 1. Poni $a = x$ e $b = 2$:
$$ (x + 2)^5 = x^5 + 5 \cdot 2x^4 + 10 \cdot 4x^3 + 10 \cdot 8x^2 + 5 \cdot 16x + 32 = x^5 + 10x^4 + 40x^3 + 80x^2 + 80x + 32. $$
Per verificare il risultato, poni $x = 1$. Il primo membro è $3^5 = 243$, e il secondo è $1 + 10 + 40 + 80 + 80 + 32 = 243$.
:::

Quando il binomio ha un segno meno, includi il segno in $b$. Allora le potenze di un $b$ negativo hanno segni alterni: i termini con $k$ dispari sono negativi.

::: example ex:bnt-minus (Sviluppa $(2x - 3)^4$)
Poni $a = 2x$ e $b = -3$, e usa la riga 4, che è 1, 4, 6, 4, 1:
$$ (2x - 3)^4 = (2x)^4 + 4(2x)^3(-3) + 6(2x)^2(-3)^2 + 4(2x)(-3)^3 + (-3)^4 = 16x^4 - 96x^3 + 216x^2 - 216x + 81. $$
Verifica con $x = 1$: il primo membro è $(-1)^4 = 1$, e il secondo è $16 - 96 + 216 - 216 + 81 = 1$.
:::

Due casi speciali sono usati così spesso che li scriviamo esplicitamente.

::: corollary cor:bnt-special (Due casi speciali)
Per ogni numero intero $n \ge 0$ e per tutti i numeri $a$, $b$ e $x$,
$$ (1 + x)^n = \sum_{k=0}^{n} \binom{n}{k} x^k \quad \text{e} \quad (a - b)^n = \sum_{k=0}^{n} (-1)^k \binom{n}{k} a^{n-k} b^k. $$
:::

::: proof
Poniamo $a = 1$ e $b = x$ nel @thm:bnt-binomial, e usiamo $1^{n-k} = 1$. Per la seconda formula, poniamo $-b$ al posto di $b$, e usiamo $(-b)^k = (-1)^k b^k$.
:::

::: pitfall pit:bnt-whole-power (Eleva l'intero termine alla potenza)
In $(2x - 3)^4$ il termine con $k = 1$ è $4(2x)^3(-3)$, e $(2x)^3 = 8x^3$, non $2x^3$. Inoltre $(-3)^3 = -27$, non 27 e non $-9$. Metti ogni parte del binomio tra parentesi, con il suo numero e il suo segno, prima di elevarla a potenza. Poi verifica lo sviluppo completo con $x = 1$.
:::

::: check chk:bnt-theorem
1. Sviluppa $(x + 1)^6$ usando la riga 6 del triangolo di Tartaglia.
2. Sviluppa $(x - 2)^3$ e $(3 + y)^4$.
3. Nella dimostrazione per induzione, quali due termini di $(a + b)^3$ danno, sommati, il termine $6a^2 b^2$ di $(a + b)^4$?
4. Verifica la tua risposta alla domanda 2 con $x = 1$ e $y = 1$.
:::
