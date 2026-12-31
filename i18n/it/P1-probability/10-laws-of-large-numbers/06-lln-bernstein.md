---
title: Polinomi da lanci di moneta
source: content/P1-probability/10-laws-of-large-numbers/06-lln-bernstein.md
source_hash: "01d35c42"
translator: agent
reviewed_by: ""
---

Nel Capitolo 14 di N1 abbiamo incontrato il polinomio di Bernstein di una funzione $f$ su $[0, 1]$ (@def:bernstein-polynomial),
$$ B_n f(x) = \sum_{k=0}^n f\!\left(\frac kn\right) \binom nk x^k (1 - x)^{n-k} , $$
e abbiamo dimostrato che $B_n f \to f$ uniformemente per ogni $f$ continua (@thm:weierstrass-approximation). Sergej Bernstein trovò questi polinomi nel 1912, e li trovò con la probabilità [@bernstein1912]. La sua dimostrazione è la legge debole dei grandi numeri, usata per tutte le monete insieme. In questa sezione rileggiamo la dimostrazione di N1 in questo linguaggio.

Fissa $x \in [0, 1]$ e lancia $n$ volte una moneta che mostra testa con probabilità $x$. Sia $S_n$ il numero di teste. Allora $S_n$ è binomiale con parametri $n$ e $x$ (@def:binomial), quindi $\mathbb{P}(S_n = k) = \binom nk x^k (1 - x)^{n-k}$. Per il @thm:lotus,
$$ B_n f(x) = \mathbb{E}\Big[ f\Big( \frac{S_n}{n} \Big) \Big] . $$ {#eq:lln-bernstein-mean}
Quindi $B_n f(x)$ è la media di $f$ calcolata nella frequenza delle teste. Per la legge dei grandi numeri, la frequenza $\frac{S_n}{n}$ è vicina a $x$ con alta probabilità. Una funzione $f$ continua varia poco vicino a $x$, quindi $f(\frac{S_n}{n})$ è vicino a $f(x)$ con alta probabilità, e anche la sua media lo è. Resta solo da rendere le maggiorazioni indipendenti da $x$.

::: proposition prop:bernstein-polynomials (Polinomi di Bernstein dalla legge dei grandi numeri)
Sia $f$ continua su $[0, 1]$, con $|f| \le M$. Sia $\varepsilon > 0$ e sia $\delta > 0$ tale che $|f(s) - f(t)| \le \varepsilon$ ogni volta che $|s - t| < \delta$. Allora per ogni $n \ge 1$ e ogni $x \in [0, 1]$,
$$ |B_n f(x) - f(x)| \le \varepsilon + \frac{M}{2n\delta^2} . $$
Quindi $B_n f \to f$ uniformemente su $[0, 1]$.
:::

::: proof
Un $\delta$ di questo tipo esiste per il @thm:heine-cantor, poiché $f$ è continua su un intervallo chiuso e limitato (@def:uniformly-continuous). Fissa $x$ e sia $A$ l'evento $\{|\frac{S_n}{n} - x| \ge \delta\}$. La frequenza $\frac{S_n}{n}$ ha media $x$ e varianza $\frac{x(1 - x)}{n} \le \frac{1}{4n}$, quindi la disuguaglianza di Chebyshev dà
$$ \mathbb{P}(A) \le \frac{x(1 - x)}{n\delta^2} \le \frac{1}{4n\delta^2} . $$
Questa maggiorazione non dipende da $x$. Per l'@eq:lln-bernstein-mean e la monotonia del valore atteso,
$$ |B_n f(x) - f(x)| = \Big| \mathbb{E}\Big[ f\Big(\frac{S_n}{n}\Big) - f(x) \Big] \Big| \le \mathbb{E}\Big[ \Big| f\Big(\frac{S_n}{n}\Big) - f(x) \Big| \Big] . $$
Separa l'ultima media su $A$ e sul suo complementare. Fuori da $A$ la funzione integranda è al più $\varepsilon$. Su $A$ è al più $2M$. Quindi
$$ |B_n f(x) - f(x)| \le \varepsilon + 2M \, \mathbb{P}(A) \le \varepsilon + \frac{2M}{4n\delta^2} = \varepsilon + \frac{M}{2n\delta^2} . $$
Per un dato $\varepsilon$, il secondo membro è inferiore a $2\varepsilon$ per ogni $n > \frac{M}{2\varepsilon\delta^2}$, per ogni $x$ insieme.
:::

::: lean prop:bernstein-polynomials
:::

La dimostrazione è quella di N1, riga per riga. La terza somma del @lem:fs-bernstein-moments è la varianza di $\frac{S_n}{n}$, e il passaggio che separa gli indici $k$ è la disuguaglianza di Chebyshev. La probabilità spiega perché le somme funzionano: $B_n f(x)$ è una media di $f$ vicino a $x$, con i pesi di una legge binomiale. La @fig:lln-bernstein mostra i polinomi e i pesi.

::: figure fig:lln-bernstein {fig=p1-bernstein width=1}
(a) La funzione $f(x) = \sin(2\pi x)$ (in grigio) e i suoi polinomi di Bernstein per $n = 5$ (linea punteggiata), $20$ (linea tratteggiata) e $100$ (linea continua). Gli errori massimi sono $0.54$, $0.18$ e $0.039$, tra $x = 0.27$ e $x = 0.3$, e nei punti simmetrici. (b) I pesi $\binom nk x^k (1 - x)^{n-k}$ in $x = 0.3$, in funzione di $\frac kn$, per $n = 20$ (barre) e $n = 100$ (punti). Il peso fuori da $[0.2, 0.4]$ scende da $0.22$ a $0.021$.
:::

::: example ex:lln-bernstein-sine (Quanto è veloce per una funzione regolare)
Per $f(x) = \sin(2\pi x)$ possiamo prendere $M = 1$, e $|f'| \le 2\pi$, quindi funziona $\delta = \frac{\varepsilon}{2\pi}$. La maggiorazione della @prop:bernstein-polynomials diventa allora $\varepsilon + \frac{2\pi^2}{n\varepsilon^2}$. La scelta migliore $\varepsilon = (4\pi^2/n)^{1/3}$ dà la maggiorazione $\frac32 (4\pi^2/n)^{1/3}$, dell'ordine di $n^{-1/3}$. Per $n = 100$ è circa $1.10$. L'errore effettivo per $n = 100$ è $0.039$. La maggiorazione è valida, ma è grossolana.

Una stima migliore usa uno sviluppo di Taylor di $f$ in $x$ (@thm:taylor-lagrange):
$$ f\Big(\frac{S_n}{n}\Big) = f(x) + f'(x) \Big( \frac{S_n}{n} - x \Big) + \frac12 f''(\xi) \Big( \frac{S_n}{n} - x \Big)^2 $$
per un opportuno $\xi$ compreso tra $x$ e $\frac{S_n}{n}$. Prendi le medie. Il termine centrale ha media 0, e l'ultimo termine ha media circa $\frac12 f''(x) \frac{x(1 - x)}{n}$. In $x = \frac14$ questa media vale $\frac12 (-4\pi^2) \frac{3}{16n} \approx -\frac{3.70}{n}$. Per $n = 100$ la previsione è $-0.037$, e il valore calcolato è $B_{100} f(\frac14) - 1 = -0.036$.
:::

La disuguaglianza di Hoeffding migliora il termine di coda. La frequenza $\frac{S_n}{n}$ è una media di $n$ variabili indipendenti a valori in $[0, 1]$, quindi il @thm:hoeffding dà $\mathbb{P}(A) \le 2e^{-2n\delta^2}$. La maggiorazione della @prop:bernstein-polynomials diventa $\varepsilon + 4M e^{-2n\delta^2}$. Per un $\delta$ fisso, il termine di coda ora decresce esponenzialmente in $n$, e l'ampiezza dell'errore dipende soprattutto da $\varepsilon$, cioè dalla regolarità di $f$.

::: pitfall pit:lln-bernstein-interpolate (I polinomi di Bernstein non interpolano)
$B_n f$ non interpola $f$: in generale $B_n f(\frac kn) \ne f(\frac kn)$. Coincide con $f$ solo agli estremi, poiché $S_n = 0$ per $x = 0$ e $S_n = n$ per $x = 1$. Inoltre $B_n$ non preserva i polinomi: $B_n f \ne f$ per $f(x) = x^2$ (@ex:fs-bernstein-small). I polinomi di Bernstein sono uno strumento per le dimostrazioni. Per il miglior polinomio di un dato grado, l'analisi numerica ha metodi migliori.
:::

::: check chk:lln-bernstein
1. Usa l'@eq:lln-bernstein-mean e $\operatorname{Var}(\frac{S_n}{n}) = \frac{x(1 - x)}{n}$ per trovare $B_n f$ con $f(x) = x^2$.
2. Sia $f$ continua e $f \ge 0$ su $[0, 1]$. Perché $B_n f \ge 0$ su $[0, 1]$?
3. Per $f(x) = |x - \frac12|$, quanto vale $B_n f(\frac12) - f(\frac12)$ in termini di $S_n$? Usa la disuguaglianza di Jensen per dimostrare che è al più $\frac{1}{2\sqrt n}$.
:::
