---
title: Stime dell'errore in pratica
source: content/N1-calculus/09-taylor/03-tay-bounds.md
source_hash: "ec852bf4"
translator: agent
reviewed_by: ""
---

Il @cor:tay-bound trasforma un polinomio di Taylor in un calcolo con un errore garantito. Servono due cose: una stima $M$ per $f^{(n+1)}$ tra $a$ e $x$, e l'aritmetica di $T_n(x)$. Questa sezione presenta tre esempi.

::: example ex:tay-e-digits (Le cifre di $e$)
Sia $s_n = \sum_{k=0}^{n} 1/k!$. Per l'@ex:tay-exp-remainder con $x = 1$ esiste un $\xi \in (0, 1)$ tale che
$$ e - s_n = \frac{\exp(\xi)}{(n+1)!} . $$
Poiché $1 < \exp(\xi) < e < 3$ per la monotonia di $\exp$ e per l'@eq:cpl-e-bounds, si ottiene
$$ \frac{1}{(n+1)!} < e - s_n < \frac{3}{(n+1)!} . $$ {#eq:tay-e-error}
La tabella riporta $s_n$ e la stima dall'alto. Per $n = 10$ la stima è inferiore a $10^{-7}$, quindi $e = 2.7182818\ldots$ con sette decimali esatti.

| $n$ | $s_n$ | $3/(n+1)!$ |
|---|---|---|
| 5 | 2.716666666666667 | $4.2 \times 10^{-3}$ |
| 10 | 2.718281801146385 | $7.5 \times 10^{-8}$ |
| 15 | 2.718281828458994 | $1.4 \times 10^{-13}$ |
| 20 | 2.718281828459045 | $5.9 \times 10^{-20}$ |

La stima dal basso nell'@eq:tay-e-error mostra che $e \ne s_n$ per ogni $n$. L'@exr:tay-e-irrational ne ricava una dimostrazione che $e$ è irrazionale.
:::

::: example ex:tay-sqrt (Una radice quadrata a mano)
Per calcolare $\sqrt{1.1}$ prendi $f(x) = \sqrt{1 + x}$ e $T_2(x) = 1 + x/2 - x^2/8$ dall'@ex:tay-polynomials. Allora $T_2(0.1) = 1 + 0.05 - 0.00125 = 1.04875$. La terza derivata è $f'''(t) = \tfrac38 (1 + t)^{-5/2}$, che è al massimo $\tfrac38$ per $t \ge 0$. Per il @cor:tay-bound con $n = 2$,
$$ 0 < \sqrt{1.1} - 1.04875 \le \frac{3/8}{3!} (0.1)^3 = \frac{0.001}{16} = 6.25 \times 10^{-5} . $$
Il resto è positivo poiché $f''' > 0$. Il valore esatto è $\sqrt{1.1} = 1.0488088\ldots$ e l'errore effettivo è $5.88 \times 10^{-5}$, vicino alla stima. La @fig:tay-sqrt mostra $T_1$, $T_2$ e $T_3$ su un intervallo più ampio. Funzionano bene vicino a 0 e male vicino a $-1$, dove le derivate di $f$ non sono limitate.
:::

::: figure fig:tay-sqrt {fig=n1-taylor-sqrt width=0.8}
Il grafico di $\sqrt{1 + x}$ su $(-1, 3]$, in nero, e i suoi polinomi di Taylor $T_1$, $T_2$ e $T_3$ in 0, a colori. I polinomi coincidono con la funzione vicino a 0. In $x = -1$ la funzione ha una tangente verticale e nessun polinomio la segue lì.
:::

Il segno del resto è spesso utile quanto la sua grandezza. Per $\sqrt{1 + x}$ il resto $R_1$ è negativo, poiché $f'' < 0$. Si ottiene così la disuguaglianza $\sqrt{1 + x} \le 1 + x/2$ per $x > -1$: il grafico sta sotto la sua retta tangente, come per ogni funzione concava.

::: example ex:tay-sin-band (Una fascia attorno al seno)
Per $\sin$ in 0 si ha $T_3 = T_4$, quindi possiamo usare il resto di ordine 4. La quinta derivata è $\cos$, con $|\cos| \le 1$, quindi il @cor:tay-bound con $n = 4$ dà
$$ \Big| \sin x - \Big(x - \frac{x^3}{6}\Big) \Big| \le \frac{|x|^5}{120} \quad \text{per ogni reale } x . $$ {#eq:tay-sin-band}
Così il grafico di $\sin$ sta nella fascia compresa tra $T_3(x) - |x|^5/120$ e $T_3(x) + |x|^5/120$, come nella @fig:tay-remainder-band. La fascia è stretta vicino a 0 e larga lontano da 0. Per $x = 1$ dà $\sin 1 = 0.8333\ldots$ con un errore di al massimo $1/120 < 0.0084$. Il valore esatto è $\sin 1 = 0.84147\ldots$.
:::

::: figure fig:tay-remainder-band {fig=n1-remainder-band width=0.8}
Il grafico di $\sin$, in nero, all'interno della fascia tra $T_3(x) - |x|^5/120$ e $T_3(x) + |x|^5/120$, a colori. La curva tratteggiata è $T_3$. La fascia è stretta vicino a 0, dove la stima dell'errore è piccola.
:::

La stima del @cor:tay-bound è buona solo quando $|f^{(n+1)}|$ rimane vicino a $M$. Quando $f^{(n+1)}$ è molto più piccola di $M$ sulla maggior parte dell'intervallo, l'errore effettivo è minore della stima.

::: check chk:tay-bounds
1. Quanto deve essere grande $n$ nell'@eq:tay-e-error per un errore inferiore a $10^{-12}$?
2. Usa $T_1$ di $\sqrt{1 + x}$ in 0 per stimare $\sqrt{1.02}$ e stima l'errore.
3. Che cosa dà l'@eq:tay-sin-band per $x = 10$? Perché non è utile?
:::
