---
title: Esercizi
source: content/S24-precalculus/08-sequence-limits/exercises.md
source_hash: "d3359dfc"
translator: agent
reviewed_by: ""
---

::: exercise exr:sql-terms {level=1}
Scrivi i primi cinque termini di ciascuna successione, disegna i punti e di' se sembra avere un limite: (a) $a_n = \frac{n - 1}{n + 1}$; (b) $b_n = (-2)^n$; (c) $c_n = \cos(n\pi)$; (d) $d_n = \frac{n + (-1)^n}{n}$.
:::

::: exercise exr:sql-find-n {level=1}
Sia $a_n = \frac{n + 2}{n}$. Calcola $|a_n - 1|$, trova il più piccolo $N$ tale che $|a_n - 1| < 0.01$ per ogni $n \ge N$, e dimostra che $a_n \to 1$.
:::

::: exercise exr:sql-rational {level=1}
Trova i limiti, oppure di' perché non esistono: (a) $\frac{7n - 2}{3n + 4}$; (b) $\frac{n^2 + 1}{2n^3 - n}$; (c) $\frac{(2n + 1)^2}{n^2 + 5}$; (d) $\frac{n^3}{n^2 + 1}$.
:::

::: exercise exr:sql-cobweb-draw {level=1}
Disegna il diagramma a ragnatela di $x_{n+1} = \frac{x_n}{2} + 1$ partendo da $x_0 = 0$ e da $x_0 = 4$, ed elenca i primi cinque termini di ciascuno. A quale numero si avvicinano entrambi? Dimostra che $x_n - 2$ si dimezza a ogni passo, e concludi che $x_n \to 2$.
:::

::: exercise exr:sql-heron5 {level=1}
Usa la regola di Erone $x_{n+1} = \frac12\left(x_n + \frac{5}{x_n}\right)$ partendo da $x_0 = 2$ per calcolare $x_1$, $x_2$ e $x_3$. Quante cifre decimali corrette di $\sqrt5 = 2.236\,067\,977\ldots$ ha ciascuno?
:::

::: exercise exr:sql-sign {level=2}
Sia $a_n \ge 0$ per ogni $n$, e sia $a_n \to L$. Dimostra che $L \ge 0$. Usa la tolleranza $\varepsilon = -L$ se $L < 0$. Poi deduci: se $a_n \le b_n$ per ogni $n$, $a_n \to A$ e $b_n \to B$, allora $A \le B$. Mostra con un esempio che $a_n < b_n$ per ogni $n$ non implica $A < B$.
:::

::: exercise exr:sql-squeeze-use {level=2}
Usa il teorema del confronto per trovare i limiti: (a) $\frac{2 + \sin n}{n^2}$; (b) $\frac{(-1)^n}{\sqrt{n}}$; (c) $\frac{n + \cos n}{n}$; (d) $\frac{\lfloor 10n/3 \rfloor}{n}$, dove $\lfloor x \rfloor$ è il più grande numero intero minore o uguale a $x$.
:::

::: exercise exr:sql-conjugate {level=2}
Dimostra che $\sqrt{n^2 + n} - n \to \frac12$. Moltiplica e dividi per $\sqrt{n^2 + n} + n$, poi dividi numeratore e denominatore per $n$. Perché è sbagliato dire: $\sqrt{n^2 + n}$ e $n$ sono entrambi circa $n$, quindi la loro differenza tende a 0?
:::

::: exercise exr:sql-infinity {level=2}
Dimostra dalla definizione che $n^2 - 3n \to \infty$. Poi mostra che $\frac{n^2 + 1}{n + 1} \to \infty$ scrivendolo come $n - 1 + \frac{2}{n + 1}$.
:::

::: exercise exr:sql-geometric {level=2}
Sia $|r| < 1$ e $S_n = a + ar + \dots + ar^{n-1} = \frac{a(1 - r^n)}{1 - r}$. Usa $r^n \to 0$ e il @thm:sql-rules per dimostrare che $S_n \to \frac{a}{1 - r}$. Questo è il @thm:igs-sum di S20, dimostrato di nuovo con le regole.
:::

::: exercise exr:sql-compare {level=2}
(a) Ordina per velocità di crescita: $n^3$, $3^n$, $n!$, $\sqrt{n}$, $\log_2 n$, $1.5^n$, $n^n$. (b) Trova i limiti di $\frac{2^n}{n^5}$, $\frac{10^n}{n!}$ e $\frac{n^2 \cdot 2^n}{3^n}$.
:::

::: exercise exr:sql-nth-root {level=3}
Dimostra che $n^{1/n} \to 1$. Scrivi $n^{1/n} = 1 + d_n$ con $d_n \ge 0$, e usa un solo termine del [[binomial-theorem-school|teorema del binomio]] per $(1 + d_n)^n$ per dimostrare che $n \ge \frac{n(n - 1)}{2}\,d_n^2$ per $n \ge 2$.
:::

::: exercise exr:sql-nested {level=3}
Sia $x_1 = 1$ e $x_{n+1} = \sqrt{2 + x_n}$. Dimostra per induzione che $1 \le x_n < x_{n+1} < 2$ per ogni $n$. Usa il @thm:sql-monotone e l'@ex:sql-fixed per trovare il limite. Che cosa cambia se $x_1 = 3$?
:::

::: exercise exr:sql-e-squared {level=3}
Usa la @prop:sql-e-limit e le regole per trovare i limiti di $\left(1 + \frac1n\right)^{2n}$ e $\left(1 + \frac{1}{2n}\right)^{n}$. Per il secondo, prima mostra che $a_{2n} \to e$, dove $a_n = \left(1 + \frac1n\right)^n$.
:::

::: exercise exr:sql-fibonacci {level=3}
Sia $F_n$ la [[fibonacci-sequence|successione di Fibonacci]] e $r_n = \frac{F_{n+1}}{F_n}$, quindi $r_1 = 1$, $r_2 = 2$, $r_3 = 1.5$. Mostra che $r_{n+1} = 1 + \frac{1}{r_n}$ e $r_n \ge 1$. Sia $\varphi = \frac{1 + \sqrt5}{2}$, il [[golden-number|numero aureo]], tale che $\varphi = 1 + \frac{1}{\varphi}$. Dimostra che $|r_{n+1} - \varphi| \le \frac{|r_n - \varphi|}{\varphi}$, e concludi che $r_n \to \varphi$.
:::

::: exercise exr:sql-outside {level=3}
Un poligono regolare di $n$ lati circoscritto alla circonferenza goniometrica, che la tocca nei punti medi dei suoi lati, ha semiperimetro $q_n = n\tan\frac{\pi}{n}$. Calcola $q_6$ e $q_{96}$. Dimostra che $q_n \to \pi$, usando la @prop:sql-pi e la @prop:sql-inside. Archimede trovò $\pi < 3\frac17$ da $q_{96}$. Verifica che $q_{96} < 3\frac17$.
:::

::: exercise exr:sql-cesaro {level=4}
Sia $a_n \to 0$ e $m_n = \frac{a_1 + a_2 + \dots + a_n}{n}$. Dimostra che $m_n \to 0$. Poi mostra che $a_n \to L$ implica $m_n \to L$, e fai un esempio in cui $m_n$ ha un limite ma $a_n$ non ne ha nessuno.
:::

::: exercise exr:sql-sine-button {level=4}
Premi il tasto del seno più volte: $x_{n+1} = \sin x_n$, con un qualsiasi $x_0$. Dimostra che $x_n \to 0$. Usa $0 < \sin x < x$ per $0 < x \le 1$, che segue dal @thm:nfo-sinc. Partendo da $x_0 = 1$, i termini sono $x_{10} = 0.463$ e $x_{100} = 0.169$. Confronta questa velocità con il tasto del coseno della @prop:sql-cos, e spiega la differenza dal punto di vista delle dimostrazioni.
:::

## Parliamone

1. Un amico dice: «$0.999\ldots$ non arriva mai a 1, ci si avvicina soltanto». Usa la definizione di limite, e la successione $1 - 10^{-n}$, per spiegare che cosa significa il decimale $0.999\ldots$ e perché è uguale a 1.
2. I primi milione di termini di una successione bastano per conoscerne il limite? Discuti il @pit:sql-table e la scala di crescita.
3. Perché la definizione di limite dice prima «per ogni $\varepsilon$» e poi «esiste un $N$»? Che cosa significherebbe la definizione con l'ordine invertito: «esiste un $N$ tale che per ogni $\varepsilon$»?

Progetto: Usa un foglio di calcolo per confrontare quattro modi di calcolare $\sqrt{10}$: la regola di Erone partendo da $x_0 = 3$, la regola $x_{n+1} = \frac{10}{x_n}$, la regola $x_{n+1} = \frac{x_n + 10}{x_n + 1}$, e il metodo di bisezione sull'intervallo $[3, 4]$. Per ciascuno, registra il numero di cifre decimali corrette dopo 1, 2, 5 e 10 passi. Disegna i diagrammi a ragnatela delle regole ricorsive, e spiega con i disegni quali regole convergono, quali no, e perché la regola di Erone è la più veloce.
