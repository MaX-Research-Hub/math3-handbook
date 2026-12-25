---
title: Tracciare un grafico
source: content/N1-calculus/08-mean-value/08-mvt-sketch.md
source_hash: "cf634bb6"
translator: agent
reviewed_by: ""
---

I risultati di questo capitolo determinano la forma di un grafico a partire dai segni di $f'$ e $f''$. Dove $f' > 0$ la funzione cresce, e dove $f' < 0$ decresce (@prop:derivative-sign-monotone). Dove $f'' > 0$ è convessa, e dove $f'' < 0$ è concava (@prop:convex-second-derivative). Pochi valori calcolati fissano poi il grafico sul foglio.

::: definition def:mvt-inflection-point (Punto di flesso)
Sia $f$ derivabile su un intervallo aperto che contiene $c$. Il punto $c$ è un **punto di flesso** di $f$ quando esiste un $\delta > 0$ tale che $f$ è convessa su $(c - \delta, c]$ e concava su $[c, c + \delta)$, oppure concava sul primo intervallo e convessa sul secondo.
:::

::: lean def:mvt-inflection-point
:::

In un punto di flesso il grafico attraversa la propria retta tangente. Se $f''$ è continua e cambia segno in $c$, allora $c$ è un punto di flesso e $f''(c) = 0$ per il @thm:intermediate-value. Ma la condizione $f''(c) = 0$ non basta: $x^4$ ha $f''(0) = 0$ ed è convessa su tutto $\mathbb{R}$.

Per tracciare il grafico di $f$, segui questi passi.

1. Trova il dominio e verifica se $f$ è pari o dispari.
2. Trova gli zeri di $f$ e il suo segno.
3. Calcola $f'$, trova i suoi zeri e il suo segno, e ricava dove $f$ cresce e decresce e i suoi estremi locali.
4. Calcola $f''$, trova il suo segno e ricava dove $f$ è convessa o concava e i suoi punti di flesso.
5. Trova i limiti di $f$ agli estremi del dominio e nei punti dove $f$ non è definita.
6. Segna i punti trovati e uniscili con una curva che cresca, decresca e si pieghi come trovato.

::: example ex:mvt-sketch-cubic (La cubica $x^3 - 3x$)
Sia $f(x) = x^3 - 3x$ su $\mathbb{R}$. È dispari, poiché $f(-x) = -f(x)$, e i suoi zeri sono $0$ e $\pm\sqrt3$. Inoltre $f'(x) = 3x^2 - 3 = 3(x - 1)(x + 1)$ e $f''(x) = 6x$. La tabella raccoglie i segni.

| $x$ | $(-\infty, -1)$ | $-1$ | $(-1, 0)$ | $0$ | $(0, 1)$ | $1$ | $(1, \infty)$ |
| --- | --- | --- | --- | --- | --- | --- | --- |
| $f'$ | $+$ | $0$ | $-$ | $-3$ | $-$ | $0$ | $+$ |
| $f''$ | $-$ | $-6$ | $-$ | $0$ | $+$ | $6$ | $+$ |
| $f$ | cresce, concava | max $2$ | decresce, concava | flesso | decresce, convessa | min $-2$ | cresce, convessa |

Quindi $f$ ha un massimo locale $f(-1) = 2$, un minimo locale $f(1) = -2$ e un punto di flesso in 0, dove la retta tangente $y = -3x$ attraversa il grafico. Per $x \to \infty$, $f(x) = x^3(1 - 3/x^2) \to \infty$, e per $x \to -\infty$, $f(x) \to -\infty$. Quindi nessuno dei due estremi locali è globale. La @fig:mvt-curve-sketch mostra il risultato.
:::

::: figure fig:mvt-curve-sketch {fig=n1-curve-sketch width=0.8}
Il grafico di $f(x) = x^3 - 3x$ con le proprietà dell'@ex:mvt-sketch-cubic: gli zeri $0$ e $\pm\sqrt3$, il massimo locale in $(-1, 2)$, il minimo locale in $(1, -2)$ e il punto di flesso nell'origine. La retta tangente $y = -3x$ nell'origine è tratteggiata. Il grafico è concavo a sinistra di 0 e convesso a destra di 0; la parte convessa è disegnata a colori.
:::

::: example ex:mvt-sketch-rational (Una funzione razionale)
Sia $f(x) = x/(1 + x^2)$ su $\mathbb{R}$. È dispari, ha come unico zero 0, e $f(x) > 0$ per $x > 0$. La regola del quoziente dà
$$ f'(x) = \frac{1 - x^2}{(1 + x^2)^2} , \qquad f''(x) = \frac{2x(x^2 - 3)}{(1 + x^2)^3} . $$
Quindi $f$ decresce su $(-\infty, -1]$, cresce su $[-1, 1]$ e decresce su $[1, \infty)$, con un minimo locale $f(-1) = -\tfrac12$ e un massimo locale $f(1) = \tfrac12$. Il segno di $f''$ cambia in $-\sqrt3$, $0$ e $\sqrt3$, che sono i punti di flesso. Per $x \to \pm\infty$, $f(x) = (1/x)/(1/x^2 + 1) \to 0$, quindi l'asse $x$ è un asintoto orizzontale. Qui gli estremi locali sono globali: $|x|/(1 + x^2) \le \tfrac12$ equivale a $(|x| - 1)^2 \ge 0$.
:::

Il Capitolo 9 aggiunge un criterio rapido per i punti critici: se $f'(c) = 0$ e $f''(c) > 0$, allora $f$ ha un minimo locale in $c$. Spiega anche l'ordine di contatto tra un grafico e la sua retta tangente in un punto di flesso.

::: check chk:mvt-sketch
1. Per $f(x) = x^4 - 4x^3$, trova dove $f$ cresce e dove decresce, dove è convessa e dove è concava, i suoi estremi locali e i suoi punti di flesso.
2. Il punto critico 0 di $x^4 - 4x^3$ è un estremo locale?
:::
