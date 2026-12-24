---
title: Soluzioni della verifica di tappa
source: content/S17-functions-and-graphs/99-back/02-s17-answers.md
source_hash: "ceb99c7f"
translator: agent
reviewed_by: ""
---

Queste sono le risposte alla @sec:s17-milestone-check. Le risposte alla @sec:s17-are-you-ready sono sulla stessa pagina delle relative domande. Dopo ogni risposta, le parentesi indicano le sezioni di questo libro da rileggere.

1. La radice richiede $x \ge 1$ e il denominatore richiede $x \ne 3$. Quindi il dominio è l'insieme degli $x \ge 1$ con $x \ne 3$. Inoltre, $g(x) = (x - 2)^2 - 3 \ge -3$, e ogni $y \ge -3$ è un valore di $g$, assunto in $x = 2 + \sqrt{y + 3}$. L'immagine è $[-3, \infty)$. (@sec:dom-domain e @sec:dom-range.)
2. $y = 2(x - 3)^2 - 1$. Trasla il grafico di $\sqrt x$ di 2 verso sinistra, ribaltalo rispetto all'asse $x$ e traslalo di 1 verso l'alto. (@sec:tr-left-right, @sec:tr-stretch, @sec:tr-reflect e @sec:tr-combine.)
3. (a) Pari. (b) Dispari. (c) Nessuna delle due, poiché $(x + 1)^2$ vale 4 in 1 e 0 in $-1$. La sua parte pari è $x^2 + 1$ e la sua parte dispari è $2x$. (@sec:eo-even, @sec:eo-odd e @sec:eo-split.)
4. $2x - 3 = x + 3$ dà $x = 6$, e $2x - 3 = -(x + 3)$ dà $x = 0$. Entrambi soddisfano $x + 3 \ge 0$, quindi le soluzioni sono 0 e 6. Per $-2 \le x \le 1$ la somma è $(1 - x) + (x + 2) = 3$. Fuori da questo intervallo è maggiore: $-2x - 1$ a sinistra e $2x + 1$ a destra. Il valore minimo è 3, su tutto l'intervallo $[-2, 1]$. (@sec:abs-equations e @sec:abs-pieces.)
5. $f(g(x)) = (x - 1) + 1 = x$ per $x \ge 1$. $g(f(x)) = \sqrt{x^2} = |x|$ per ogni $x$ reale. Non sono l'una l'inversa dell'altra: $g(f(-2)) = 2$. Ma $g$ è l'inversa di $f$ ristretta a $x \ge 0$. (@sec:fcomp-row, @sec:fcomp-domain e @sec:finv-restrict.)
6. $f(x) = 2 + \frac{7}{x - 3}$. Se $f(a) = f(b)$, allora $\frac{7}{a - 3} = \frac{7}{b - 3}$, quindi $a = b$. Risolvendo $y = \frac{2x + 1}{x - 3}$ rispetto a $x$ si ottiene $x(y - 2) = 3y + 1$, quindi $f^{-1}(x) = \frac{3x + 1}{x - 2}$. Il dominio di $f$ è $x \ne 3$ e la sua immagine è $y \ne 2$. Per l'inversa si scambiano: il dominio è $x \ne 2$ e l'immagine è $y \ne 3$. (@sec:finv-one-to-one, @sec:finv-inverse e @sec:rfn-reciprocal.)
7. $2x^3 - 3x^2 + 4x - 5 = (x^2 + 1)(2x - 3) + 2x - 2$, quindi il risultato è $2x - 3 + \frac{2x - 2}{x^2 + 1}$. La regola di Ruffini con 2 dà la riga 1, 2, 0 e il resto 2: $x^3 - 4x + 2 = (x - 2)(x^2 + 2x) + 2$. (@sec:pdiv-long, @sec:pdiv-synthetic e @sec:pdiv-fractions.)
8. Per il teorema di Ruffini $p(2) = 8 + 4k - 2 + 6 = 0$, quindi $k = -3$. Allora $x^3 - 3x^2 - x + 6 = (x - 2)(x^2 - x - 3)$ e le radici sono 2 e $\frac{1 \pm \sqrt{13}}{2}$. (@sec:rft-remainder e @sec:rft-factor.)
9. I candidati sono $\pm 1$, $\pm 2$, $\pm 3$, $\pm 6$, $\pm \frac12$ e $\pm \frac32$. Il valore in 1 è 0, e $2x^3 - x^2 - 7x + 6 = (x - 1)(2x^2 + x - 6) = (x - 1)(2x - 3)(x + 2)$. Le radici razionali sono 1, $\frac32$ e $-2$. Per $x^3 - 3x - 1$ gli unici candidati sono $\pm 1$, e i valori corrispondenti sono $-3$ e 1. (@sec:rrt-theorem e @sec:rrt-search.)
10. Il termine di grado massimo è $-x^3$, quindi il grafico sale a sinistra e scende a destra. L'intercetta verticale è 2. Il grafico tocca l'asse $x$ in $-1$, la radice doppia, e lo attraversa in 2. È sopra l'asse per $x < 2$, tranne che in $-1$, e sotto per $x > 2$. (@sec:pgr-ends, @sec:pgr-multiplicity e @sec:pgr-sketch.)
11. $f(x) = \frac{(x - 2)(x + 1)}{(x - 1)(x + 1)}$, con dominio $x \ne \pm 1$. Sul dominio $f(x) = \frac{x - 2}{x - 1} = 1 - \frac{1}{x - 1}$. Il buco è in $\left(-1, \frac32\right)$. Gli asintoti sono $x = 1$ e $y = 1$. Le intercette sono $x = 2$ e $y = 2$. Il grafico è un'iperbole di centro $(1, 1)$, con rami in alto a sinistra e in basso a destra rispetto al centro. (@sec:rfn-vertical, @sec:rfn-horizontal e @sec:rfn-sketch.)
12. $x^2 + 3x = (x - 1)(x + 4) + 4$, quindi l'asintoto obliquo è $y = x + 4$. La differenza $\frac{4}{x - 1}$ è positiva per $x > 1$, quindi il grafico sta sopra la retta. (@sec:rfn-slant.)
13. I punti di separazione sono $-2$ (doppia), 1 e 4. I segni sono $+$ su $(-\infty, -2)$ e su $(-2, 1)$, $-$ su $(1, 4)$ e $+$ su $(4, \infty)$. Le soluzioni sono $x = -2$ e $1 \le x \le 4$. (@sec:sgn-chart e @sec:sgn-polynomial.)
14. $\frac{x + 3}{x - 1} - 2 = \frac{5 - x}{x - 1} \ge 0$. Uno schema dei segni con i punti di separazione 1 e 5 dà $1 < x \le 5$. L'errore: per $x < 1$ il fattore $x - 1$ è negativo, e la moltiplicazione inverte il verso della disequazione. Per esempio, $x = 0$ soddisfa $x \le 5$, ma $\frac{3}{-1} = -3 < 2$. (@sec:sgn-rational.)
15. Il dominio è $x \ge -2$. Per $-2 \le x < 0$ il membro di sinistra è maggiore o uguale a 0 e quello di destra è negativo, quindi tutti questi $x$ sono soluzioni. Per $x \ge 0$ entrambi i membri sono maggiori o uguali a 0, quindi si può elevare al quadrato: $x + 2 > x^2$, cioè $(x - 2)(x + 1) < 0$, che dà $0 \le x < 2$. Le soluzioni sono $-2 \le x < 2$. (@sec:sgn-abs-roots.)
