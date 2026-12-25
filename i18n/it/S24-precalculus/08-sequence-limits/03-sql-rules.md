---
title: "Regole per i limiti"
source: content/S24-precalculus/08-sequence-limits/03-sql-rules.md
source_hash: "66e8a6f8"
translator: agent
reviewed_by: ""
---

Trovare un $N$ per ogni $\varepsilon$ funziona, ma è lento. In questa sezione dimostriamo alcune regole una volta per tutte. Poi i limiti di somme, prodotti e quozienti si deducono dai limiti delle loro parti, e per la maggior parte dei limiti l'$\varepsilon$ non serve più.

## Somme, prodotti e quozienti

::: theorem thm:sql-rules (Le regole per i limiti)
Sia $a_n \to A$ e $b_n \to B$, e sia $c$ un numero. Allora
1. $a_n + b_n \to A + B$ e $a_n - b_n \to A - B$;
2. $c\,a_n \to cA$;
3. $a_n b_n \to AB$;
4. se $B \ne 0$, allora $b_n \ne 0$ da un certo indice in poi, e $\frac{a_n}{b_n} \to \frac{A}{B}$.
:::

::: proof
1. Sia $\varepsilon > 0$. Esiste un $N_1$ tale che $|a_n - A| < \frac{\varepsilon}{2}$ per $n \ge N_1$, e un $N_2$ tale che $|b_n - B| < \frac{\varepsilon}{2}$ per $n \ge N_2$. Sia $N$ il maggiore dei due. Per $n \ge N$, il @thm:ieq-triangle dà
$$ |(a_n + b_n) - (A + B)| \le |a_n - A| + |b_n - B| < \frac{\varepsilon}{2} + \frac{\varepsilon}{2} = \varepsilon. $$
La differenza è la stessa con $-b_n \to -B$, che è la parte 2 con $c = -1$.

2. Questa è la parte 3 con la successione costante $a_n = c$.

3. Scriviamo
$$ a_n b_n - AB = a_n(b_n - B) + B(a_n - A). $$
Per la @prop:sql-bounded esiste un $K > 0$ tale che $|a_n| \le K$ per ogni $n$. Sia $\varepsilon > 0$. Da un certo indice in poi, $|b_n - B| < \frac{\varepsilon}{2K}$ e $|a_n - A| < \frac{\varepsilon}{2(|B| + 1)}$. Allora
$$ |a_n b_n - AB| \le K \cdot \frac{\varepsilon}{2K} + |B| \cdot \frac{\varepsilon}{2(|B| + 1)} < \frac{\varepsilon}{2} + \frac{\varepsilon}{2} = \varepsilon. $$

4. Da un certo indice in poi, $|b_n - B| < \frac{|B|}{2}$, e allora $|b_n| \ge |B| - |B - b_n| > \frac{|B|}{2} > 0$. Per questi $n$,
$$ \left|\frac{1}{b_n} - \frac{1}{B}\right| = \frac{|B - b_n|}{|b_n|\,|B|} < \frac{2}{B^2}\,|b_n - B|. $$
Dato $\varepsilon > 0$, da un certo indice in poi $|b_n - B| < \frac{B^2 \varepsilon}{2}$, e allora il primo membro è minore di $\varepsilon$. Quindi $\frac{1}{b_n} \to \frac1B$. La parte 3 con $a_n$ e $\frac{1}{b_n}$ dà $\frac{a_n}{b_n} \to \frac{A}{B}$.
:::

Con $\frac1n \to 0$ e la parte 3, si ottiene $\frac{1}{n^2} = \frac1n \cdot \frac1n \to 0$, e per induzione $\frac{1}{n^k} \to 0$ per ogni numero intero $k \ge 1$.

::: example ex:sql-divide (Dividere per la potenza più alta)
Trova il limite di $a_n = \frac{3n^2 + 1}{n^2 - 5n}$ per $n \ge 6$.

Le regole non si applicano al numeratore e al denominatore, perché non hanno limiti. Dividi entrambi per $n^2$, la potenza più alta di $n$ nel denominatore:
$$ a_n = \frac{3 + \frac{1}{n^2}}{1 - \frac{5}{n}}. $$
Ora il numeratore tende a $3 + 0 = 3$ e il denominatore a $1 - 0 = 1 \ne 0$. Per la parte 4, $a_n \to 3$.
:::

Lo stesso passo risolve ogni quoziente di due polinomi in $n$. Se il numeratore ha grado minore, il quoziente tende a 0. Se i gradi sono uguali, tende al quoziente dei coefficienti direttori. Se il numeratore ha grado maggiore, il quoziente non ha limite, e la @sec:sql-growth dice come cresce.

::: pitfall pit:sql-rules-exist (Le regole richiedono che i limiti esistano)
Le regole partono da $a_n \to A$ e $b_n \to B$. Senza queste ipotesi, non dicono nulla. Le successioni $(-1)^n$ e $-(-1)^n$ non hanno limiti, ma la loro somma è $0$ per ogni $n$. La successione $n$ non ha limite, ma $n \cdot \frac1n = 1$ per ogni $n$, mentre $n \cdot \frac{1}{n^2} \to 0$ e $n^2 \cdot \frac1n$ non ha limite. Il prodotto di una successione che cresce senza fine e di una che tende a 0 può comportarsi in qualsiasi modo, quindi «infinito per zero» non è una regola.
:::

## Il confronto

::: theorem thm:sql-squeeze (Teorema del confronto)
Supponiamo che $a_n \le c_n \le b_n$ da un certo indice in poi, e che $a_n \to L$ e $b_n \to L$. Allora $c_n \to L$.
:::

::: proof
Sia $\varepsilon > 0$. Da un certo indice in poi, $|a_n - L| < \varepsilon$, $|b_n - L| < \varepsilon$ e $a_n \le c_n \le b_n$. Allora $L - \varepsilon < a_n \le c_n \le b_n < L + \varepsilon$, quindi $|c_n - L| < \varepsilon$.
:::

::: example ex:sql-sin-n (La successione seno di $n$ su $n$)
Per ogni $n$, $-1 \le \sin n \le 1$, quindi $-\frac1n \le \frac{\sin n}{n} \le \frac1n$. I due termini esterni tendono a 0, quindi $\frac{\sin n}{n} \to 0$ per il confronto (@fig:sql-squeeze). Il numeratore $\sin n$ non ha limite, quindi qui la regola del quoziente non aiuta.
:::

::: figure fig:sql-squeeze {fig=s24-sql-squeeze width=0.9}
I termini $\frac{\sin n}{n}$, con $n$ in radianti, stanno tra $-\frac1n$ e $\frac1n$. Entrambe le successioni tendono a 0, e i termini in mezzo sono costretti a fare lo stesso.
:::

Il confronto dimostra anche che una successione tende a 0 quando lo fa il suo valore assoluto: $-|a_n| \le a_n \le |a_n|$. In questo modo il @thm:gsq-size di S20 dice che $r^n \to 0$ ogni volta che $|r| < 1$.

::: proposition prop:sql-root (Radici di un numero fisso)
Per ogni numero $b > 0$, $b^{1/n} \to 1$.
:::

::: proof
Sia $b > 1$. Allora $b^{1/n} > 1$, quindi $b^{1/n} = 1 + d_n$ con $d_n > 0$. Per la disuguaglianza di Bernoulli, @prop:dbl-bernoulli,
$$ b = (1 + d_n)^n \ge 1 + n d_n, \qquad \text{quindi} \qquad 0 < d_n \le \frac{b - 1}{n}. $$
Il confronto dà $d_n \to 0$, quindi $b^{1/n} \to 1$. Per $b = 1$ non c'è nulla da dimostrare. Per $0 < b < 1$, $b^{1/n} = \frac{1}{(1/b)^{1/n}}$ tende a $\frac11 = 1$ per la parte 4 del @thm:sql-rules.
:::

## Limiti dentro le funzioni

Per completare il gioco della calcolatrice ci serve un'ultima regola di tipo diverso: se gli ingressi tendono a $L$, i valori di $\cos$ tendono a $\cos L$.

::: proposition prop:sql-inside (Limiti dentro il coseno, il seno e la radice quadrata)
Sia $a_n \to L$. Allora $\cos a_n \to \cos L$ e $\sin a_n \to \sin L$. Se $a_n \ge 0$ per ogni $n$, allora $\sqrt{a_n} \to \sqrt{L}$.
:::

::: proof
Prima di tutto, $|\sin u| \le |u|$ per ogni $u$. Per $0 < |u| < \frac{\pi}{2}$ questo è il @thm:nfo-sinc, e per $|u| \ge \frac{\pi}{2} > 1$ vale perché $|\sin u| \le 1$. Le formule di addizione danno $\cos(p + q) - \cos(p - q) = -2\sin p \sin q$. Con $p = \frac{a + b}{2}$ e $q = \frac{a - b}{2}$ si ottiene
$$ |\cos a - \cos b| = 2\left|\sin\frac{a + b}{2}\right|\left|\sin\frac{a - b}{2}\right| \le 2 \cdot 1 \cdot \frac{|a - b|}{2} = |a - b|. $$
Quindi $|\cos a_n - \cos L| \le |a_n - L|$, e il confronto dà $\cos a_n \to \cos L$. Per il seno è analogo, con $\sin(p + q) - \sin(p - q) = 2\cos p \sin q$.

Per la radice, $L \ge 0$, poiché un limite di numeri $a_n \ge 0$ non può essere negativo (@exr:sql-sign). Se $L > 0$, allora
$$ \left|\sqrt{a_n} - \sqrt{L}\right| = \frac{|a_n - L|}{\sqrt{a_n} + \sqrt{L}} \le \frac{|a_n - L|}{\sqrt{L}}, $$
che tende a 0. Se $L = 0$, allora $\sqrt{a_n} < \varepsilon$ appena $a_n < \varepsilon^2$.
:::

Questa proposizione spiega dove possono andare i termini di una regola ricorsiva. Sia $x_{n+1} = g(x_n)$, con $g$ una delle funzioni della proposizione o costruita da esse con le regole, e sia $x_n \to L$. Allora la successione $x_{n+1}$ tende anch'essa a $L$, poiché è la stessa successione, avanti di un passo. Ma tende anche a $g(L)$. Per la @prop:sql-unique, $g(L) = L$.

::: example ex:sql-fixed (Il limite di una radice annidata)
Supponiamo che $x_0 = 0$ e $x_{n+1} = \sqrt{2 + x_n}$ abbia un limite $L$. Allora $L = \sqrt{2 + L}$, quindi $L^2 = L + 2$ e $(L - 2)(L + 1) = 0$. Poiché $L \ge 0$, si ha $L = 2$. Allo stesso modo, se la regola di Erone ha un limite $L > 0$, allora $L = \frac12\left(L + \frac2L\right)$, quindi $L^2 = 2$ e $L = \sqrt2$.
:::

::: pitfall pit:sql-fixed (Prima dimostra che il limite esiste)
L'equazione $g(L) = L$ trova il limite solo se esiste. Per $x_0 = 1$ e $x_{n+1} = 2x_n$, l'equazione $L = 2L$ dà $L = 0$, ma i termini $1, 2, 4, 8, \dots$ non hanno limite. La @sec:sql-growth dà un modo di dimostrare che un limite esiste.
:::

::: check chk:sql-rules
1. Trova $\lim_{n \to \infty} \frac{5n^3 - n}{2n^3 + 7}$ e $\lim_{n \to \infty} \frac{4n + 1}{n^2 + 1}$.
2. Dimostra che $\frac{\cos(n^2)}{\sqrt n} \to 0$.
3. Dimostra che $\sqrt{n + 1} - \sqrt{n} \to 0$. Moltiplica e dividi per $\sqrt{n + 1} + \sqrt{n}$.
4. Supponiamo che $x_{n+1} = \frac{x_n}{2} + 3$ abbia un limite. Quale numero deve essere?
:::
