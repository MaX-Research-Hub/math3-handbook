---
title: Esercizi
source: content/N1-calculus/02-sequences/exercises.md
source_hash: "b4c46154"
translator: agent
reviewed_by: ""
---

::: exercise exr:seq-rational-limits {level=1}
Calcola ogni limite con il @thm:limit-algebra. Dividi prima il numeratore e il denominatore per la potenza più alta di $n$.

1. $\dfrac{3n^2 - n}{2n^2 + 5}$.
2. $\dfrac{n + 1}{n^2 + 1}$.
3. $\dfrac{2n - \sqrt{n}}{n + 3}$.
4. $\dfrac{(1 - 2n)^3}{n^3 + n}$.
:::

::: exercise exr:seq-epsilon-proofs {level=1}
Dimostra ogni limite dalla @def:sequence-limit. Poi trova il più piccolo $N$ che funziona per $\varepsilon = 0.01$.

1. $\dfrac{2n + 3}{n} \to 2$.
2. $\dfrac{n^2 - 1}{n^2 + 1} \to 1$.
3. $\dfrac{1}{n + \sqrt{n}} \to 0$.
:::

::: exercise exr:seq-negation {level=1}
1. Scrivi per esteso, con i quantificatori, che cosa significa che $(a_n)$ non converge a $L$.
2. Usa il tuo enunciato per dimostrare che $1/n$ non converge a $0.1$. Indica quale $\varepsilon$ usi e spiega perché nessun $N$ funziona.
3. Dimostra che la successione costante $5, 5, 5, \dots$ non converge a $5.01$.
:::

::: exercise exr:seq-standard-limits {level=1}
Calcola ogni limite con i risultati della @sec:seq-standard-limits e con il @thm:limit-algebra.

1. $0.99^n \, n^5$.
2. $\sqrt[n]{5}$ e $\sqrt[n]{n^2}$.
3. $\dfrac{n^3 + 2^n}{3^n}$.
4. $\dfrac{2^n + n}{2^n - n}$.
:::

::: exercise exr:seq-cesaro {level=2}
Sia $a_n \to L$ e sia $s_n = (a_1 + a_2 + \dots + a_n)/n$ la media dei primi $n$ termini.

1. Dimostra che $s_n \to L$. Spezza la somma a un indice $K$ dopo il quale $\lvert a_k - L \rvert < \varepsilon/2$.
2. Mostra con $a_n = (-1)^n$ che $(s_n)$ può convergere mentre $(a_n)$ diverge.
:::

::: exercise exr:seq-abs-limit {level=2}
1. Dimostra che $a_n \to L$ implica $\lvert a_n \rvert \to \lvert L \rvert$. Usa $\big\lvert \lvert x \rvert - \lvert y \rvert \big\rvert \le \lvert x - y \rvert$.
2. Mostra che il viceversa è falso.
3. Dimostra che $\lvert a_n \rvert \to 0$ implica $a_n \to 0$.
:::

::: exercise exr:seq-root-limit {level=2}
Sia $a_n \ge 0$ per ogni $n$ e $a_n \to a$. Dimostra che $\sqrt{a_n} \to \sqrt{a}$. Tratta separatamente i casi $a > 0$ e $a = 0$. Nel primo caso usa $\sqrt{x} - \sqrt{y} = (x - y)/(\sqrt{x} + \sqrt{y})$.
:::

::: exercise exr:seq-sqrt-difference {level=2}
1. Dimostra che $\sqrt{n + 1} - \sqrt{n} \to 0$.
2. Trova $\lim (\sqrt{n^2 + n} - n)$. Calcola prima il termine per $n = 100$ e fai una congettura.
3. Spiega perché le due parti non si contraddicono, benché entrambe abbiano la forma $\infty - \infty$.
:::

::: exercise exr:seq-squeeze-roots {level=2}
1. Dimostra che $\sqrt[n]{2^n + 3^n} \to 3$. Trova una stima della forma $3 \le a_n \le 3 \sqrt[n]{c}$.
2. Dimostra che $\sqrt[n]{n^2 + 5} \to 1$.
3. Calcola $\sqrt[n]{2^n + 3^n}$ per $n = 1, 5, 20$ con quattro cifre decimali.
:::

::: exercise exr:seq-index-compute {level=2 compute=true}
Sia $d_n = 1 + (-1)^n \, 10/n^2$, così che $d_n \to 1$.

1. Trova a mano il più piccolo $N$ tale che $\lvert d_n - 1 \rvert < \varepsilon$ per ogni $n \ge N$, per $\varepsilon = 1/10$, $1/100$ e $1/1000$.
2. Scrivi $d_n$ come funzione di tipo `Seq` e controlla le tue risposte con `Index` della @sec:seq-limit-definition, con `max` uguale a $100000$.
3. Che cosa restituisce `Index` per $\varepsilon = 1/1000$ con `max` uguale a 20? Perché questo non dimostra che $d_n$ diverge?
:::

::: exercise exr:seq-even-odd {level=2}
Supponiamo che $a_{2k} \to L$ e $a_{2k+1} \to L$ per $k \to \infty$. Dimostra che $a_n \to L$. Poi fai un esempio in cui $a_{2k}$ e $a_{2k+1}$ convergono, ma $(a_n)$ diverge.
:::

::: exercise exr:seq-infinity-rules {level=2}
1. Dimostra dalla @def:tends-to-infinity che $(n^2 - 3n)/(n + 1) \to \infty$.
2. Dimostra che $2^n/n^2 \to \infty$ con la @prop:seq-power-over-exp e la @prop:seq-reciprocal-infinity.
3. Dai esempi di successioni $a_n \to \infty$ e $b_n \to \infty$ in cui $a_n / b_n$ tende a 0, a 5 e a $\infty$.
:::

::: exercise exr:seq-nth-root-amgm {level=3}
La disuguaglianza tra media aritmetica e media geometrica afferma che $\sqrt[n]{x_1 x_2 \cdots x_n} \le (x_1 + x_2 + \dots + x_n)/n$ per $x_1, \dots, x_n \ge 0$. Applicala agli $n$ numeri $\sqrt{n}, \sqrt{n}, 1, 1, \dots, 1$ per dimostrare che
$$ 1 \le \sqrt[n]{n} < 1 + \frac{2}{\sqrt{n}} \qquad (n \ge 2) . $$
Deduci di nuovo la @prop:seq-nth-root-n. Confronta questa stima con la stima $1 + \sqrt{2/(n - 1)}$ per $n = 100$.
:::

::: exercise exr:seq-golden-ratio {level=3}
Sia $a_1 = 1$ e $a_{n+1} = 1 + 1/a_n$, e sia $\varphi = (1 + \sqrt{5})/2$, così che $\varphi = 1 + 1/\varphi$.

1. Calcola $a_1$ fino ad $a_6$ e confrontali con $\varphi \approx 1.618034$. Quali numeri compaiono nelle frazioni?
2. Dimostra che $a_n \ge 1$ per ogni $n$.
3. Dimostra che $\lvert a_{n+1} - \varphi \rvert \le \lvert a_n - \varphi \rvert / \varphi$ e deduci $\lvert a_n - \varphi \rvert \le \varphi^{-(n-1)}$.
4. Concludi che $a_n \to \varphi$.
:::

::: exercise exr:seq-ratio-limit {level=3}
Sia $a_n > 0$ per ogni $n$ e $a_{n+1}/a_n \to q$ con $q < 1$. Dimostra che $a_n \to 0$. Usa il risultato per calcolare i limiti di $n^5/2^n$ e $10^n/n!$. Mostra con $a_n = 1/n$ e $a_n = n$ che il caso $q = 1$ non decide nulla.
:::

::: exercise exr:seq-root-ratio {level=3}
Sia $a_n > 0$ per ogni $n$ e $a_{n+1}/a_n \to q$ con $q > 0$. Dimostra che $\sqrt[n]{a_n} \to q$. Usa il risultato per ricalcolare $\lim \sqrt[n]{n}$ e per calcolare $\lim \sqrt[n]{\binom{2n}{n}}$.
:::

::: exercise exr:seq-sine-iteration {level=4 source=polya1972}
Sia $0 < a_1 < \pi$ e $a_{n+1} = \sin a_n$. Dimostra che $a_n \to 0$ e che $\sqrt{n} \, a_n \to \sqrt{3}$. Il problema viene dalla raccolta di Pólya e Szegő [@polya1972, Parte prima]. Puoi usare $\sin x < x$ per $x > 0$ e la disuguaglianza $\lvert \sin x - x + x^3/6 \rvert \le x^5/120$ per $x > 0$.
:::

## Parliamone

- Spiega a un amico perché l'ordine di «per ogni $\varepsilon$» e «esiste un $N$» è importante. Trova un enunciato della vita quotidiana il cui significato cambia quando si scambiano i due.
- Fai il gioco della @sec:seq-limit-definition con un compagno per la successione $(3n + 1)/(n + 2)$. Uno sceglie $\varepsilon$, l'altro deve rispondere con un $N$ e spiegare perché funziona.
- Discuti se un computer può dimostrare che una successione converge. Che cosa mostra `Index`, e che cosa lascia aperto?
- Confronta le due dimostrazioni che $\sqrt[n]{n} \to 1$, quella con il teorema binomiale e quella con la disuguaglianza tra le medie. Quale stima è migliore, e quale dimostrazione è più facile da ricordare?
- Un piccolo progetto: leggi le prime pagine dell'articolo di Grabiner sulle origini del linguaggio con $\varepsilon$ e $\delta$ [@grabiner1983]. Scrivi mezza pagina su che cosa scrisse Cauchy e che cosa aggiunse Weierstrass.
