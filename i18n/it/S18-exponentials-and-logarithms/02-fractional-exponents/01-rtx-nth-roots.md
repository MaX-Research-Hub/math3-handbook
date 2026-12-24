---
title: "Radici di ogni ordine"
source: content/S18-exponentials-and-logarithms/02-fractional-exponents/01-rtx-nth-roots.md
source_hash: "05afabd1"
translator: agent
reviewed_by: ""
---

In S12, Capitolo 7, hai incontrato la [[cube-root|radice cubica]]. Ogni numero reale $a$ ha esattamente una radice cubica $\sqrt[3]{a}$ (@thm:sqr-one-cube-root), anche quando $a$ è negativo: $\sqrt[3]{-8} = -2$. La radice quadrata annulla il quadrato, e la radice cubica annulla il cubo. Anche la quarta potenza, la quinta potenza e tutte le potenze superiori hanno le loro radici. Quale numero elevato alla quarta potenza dà 81? Sia 3 sia $-3$. Quale numero elevato alla quinta potenza dà $-32$? Solo $-2$. Le potenze pari si comportano come i quadrati, e le potenze dispari si comportano come i cubi. La @fig:rtx-even-odd mostra il perché.

::: figure fig:rtx-even-odd {fig=s18-rtx-even-odd width=1}
(a) Le potenze pari $y = x^2$ e $y = x^4$. Sono simmetriche rispetto all'asse $y$, e una retta $y = c$ con $c > 0$ incontra ciascuna curva in due punti. (b) Le potenze dispari $y = x^3$ e $y = x^5$. Crescono da sinistra verso destra, e ogni retta orizzontale incontra ciascuna curva in un solo punto.
:::

## Le potenze conservano l'ordine

::: proposition prop:rtx-power-order (Le potenze conservano l'ordine)
Sia $n \ge 1$ un numero intero.

1. Se $0 \le a < b$, allora $a^n < b^n$.
2. Se $n$ è dispari e $a < b$, allora $a^n < b^n$ per tutti i numeri reali $a$ e $b$.
3. Se $n$ è pari, allora $(-a)^n = a^n$ per ogni numero reale $a$.
:::

::: proof
1. Per $n = 1$ non c'è nulla da dimostrare. Supponiamo che $a^k < b^k$ per qualche $k$. Moltiplichiamo questa disuguaglianza per $a \ge 0$, e moltiplichiamo $a < b$ per $b^k > 0$. Si ottiene $a^{k+1} \le a b^k < b^{k+1}$. Quindi l'enunciato passa da $k$ a $k + 1$, e vale per ogni $n$.
2. Se $0 \le a < b$, usiamo la parte 1. Se $a < b \le 0$, allora $0 \le -b < -a$, quindi $(-b)^n < (-a)^n$ per la parte 1. Per $n$ dispari questo dice $-b^n < -a^n$, quindi $a^n < b^n$. Se $a < 0 < b$, allora $a^n < 0 < b^n$, poiché una potenza dispari ha il segno della sua base.
3. $(-a)^n = (-1)^n a^n$, e $(-1)^n = 1$ per $n$ pari.
:::

La parte 1 dice che $x \mapsto x^n$ è una [[increasing-function|funzione crescente]] sui numeri $x \ge 0$. Quindi due numeri diversi, 0 o positivi, non hanno mai la stessa $n$-esima potenza. Questo unico fatto dà tutte le regole della sezione successiva.

## La radice $n$-esima

::: definition def:rtx-nth-root (Radice $n$-esima)
Sia $n \ge 2$ un numero intero.

1. Per $a \ge 0$, la **radice n-esima** di $a$ è il numero che è 0 o positivo e la cui $n$-esima potenza è $a$.
2. Per $n$ dispari e ogni reale $a$, la radice $n$-esima di $a$ è il numero reale la cui $n$-esima potenza è $a$.

La scriviamo $\sqrt[n]{a}$. Il numero $n$ è l'**indice della radice**, e un'espressione con un segno di radice, come $\sqrt[4]{5}$ o $2\sqrt[3]{x}$, è un **radicale**.
:::

Per $n = 2$ scriviamo $\sqrt{a}$ e non $\sqrt[2]{a}$: è la radice quadrata di S15. Per $n = 3$ si ottiene la radice cubica di S12. Per la @prop:rtx-power-order il numero della definizione è unico. Come per le radici quadrate, la loro esistenza si basa sulla retta dei numeri reali. Per $n$ pari e $a < 0$, la radice $\sqrt[n]{a}$ non ha significato, perché una potenza pari non è mai negativa.

Per $n$ dispari, il numero $-\sqrt[n]{a}$ ha come $n$-esima potenza $-a$, quindi $\sqrt[n]{-a} = -\sqrt[n]{a}$. Quindi $\sqrt[4]{81} = 3$, $\sqrt[5]{-32} = -2$, $\sqrt[6]{1\,000\,000} = 10$ e $\sqrt[4]{\frac{1}{16}} = \frac{1}{2}$. L'espressione $\sqrt[4]{-16}$ non ha significato.

## L'equazione $x^n = c$

::: proposition prop:rtx-equation (Le soluzioni di $x^n = c$)
Sia $n \ge 2$ un numero intero e $c$ un numero reale.

1. Se $n$ è dispari, l'equazione $x^n = c$ ha esattamente una soluzione, $x = \sqrt[n]{c}$.
2. Se $n$ è pari e $c > 0$, ha esattamente due soluzioni, $x = \sqrt[n]{c}$ e $x = -\sqrt[n]{c}$.
3. Se $n$ è pari e $c = 0$, la sua unica soluzione è $x = 0$. Se $n$ è pari e $c < 0$, non ha soluzioni.
:::

::: proof
1. Il numero $\sqrt[n]{c}$ è una soluzione per definizione. Per la parte 2 della @prop:rtx-power-order, due numeri diversi hanno potenze dispari diverse. Quindi non esiste un'altra soluzione.
2. Sia $r = \sqrt[n]{c} > 0$. Allora $r^n = c$, e $(-r)^n = r^n = c$ per la parte 3 della @prop:rtx-power-order. Se $x$ è una soluzione qualsiasi, allora $|x|^n = x^n = c$, e $|x| \ge 0$. Per la parte 1, $|x| = r$. Quindi $x = r$ oppure $x = -r$.
3. Se $x \ne 0$, allora $x^n = |x|^n > 0$ per $n$ pari. Quindi $x^n = 0$ solo per $x = 0$, mentre $x^n = c < 0$ non è mai possibile.
:::

Questa è la @prop:surd-square-equation di S15 per ogni $n$ pari. La @fig:rtx-count mostra i tre casi per $n$ pari.

::: figure fig:rtx-count {fig=s18-rtx-count width=0.75}
Il grafico di $y = x^4$ con le rette $y = 2$, $y = 0$ e $y = -1$. Incontrano il grafico rispettivamente in due punti, un punto e nessun punto. Quindi $x^4 = 2$ ha le due soluzioni $\pm\sqrt[4]{2}$, $x^4 = 0$ ne ha una, e $x^4 = -1$ non ne ha nessuna.
:::

::: example ex:rtx-nth-equations
Risolvi (a) $x^4 = 81$, (b) $x^5 + 32 = 0$, (c) $x^6 = -64$ e (d) $3x^4 = 48$.

(a) L'indice 4 è pari e $81 > 0$, quindi $x = 3$ oppure $x = -3$.

(b) $x^5 = -32$, e 5 è dispari, quindi $x = \sqrt[5]{-32} = -2$.

(c) L'indice 6 è pari e $-64 < 0$. Non c'è soluzione.

(d) $x^4 = 16$, quindi $x = 2$ oppure $x = -2$.
:::

## La radice di una potenza

In S15 hai dimostrato che $\sqrt{a^2} = |a|$. Lo stesso vale per ogni indice pari, e un indice dispari non ha bisogno del valore assoluto.

::: proposition prop:rtx-root-of-power (La radice di una potenza)
Sia $n \ge 2$ un numero intero e $a$ un numero reale. Se $n$ è pari, allora $\sqrt[n]{a^n} = |a|$. Se $n$ è dispari, allora $\sqrt[n]{a^n} = a$.
:::

::: proof
Per $n$ pari, il numero $|a|$ è 0 o positivo, e $|a|^n = a^n$ per la parte 3 della @prop:rtx-power-order. Quindi $|a|$ è la radice $n$-esima di $a^n$. Per $n$ dispari, il numero $a$ ha come $n$-esima potenza $a^n$, e la radice dispari è unica.
:::

Quindi $\sqrt[4]{(-3)^4} = 3$, non $-3$, mentre $\sqrt[3]{(-3)^3} = -3$.

::: check chk:rtx-nth-roots
1. Calcola $\sqrt[4]{625}$, $\sqrt[5]{-1}$, $\sqrt[3]{-\frac{64}{27}}$ e $\sqrt[6]{0.000001}$.
2. Quali di queste hanno significato: $\sqrt[4]{-1}$, $\sqrt[7]{-1}$, $\sqrt[8]{0}$?
3. Risolvi $x^4 = 625$, $x^3 = -0.008$ e $x^8 + 1 = 0$.
4. Semplifica $\sqrt[6]{x^6}$ e $\sqrt[5]{x^5}$ per ogni reale $x$.
:::
