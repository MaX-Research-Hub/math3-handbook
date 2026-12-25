---
title: Esercizi
source: content/N1-calculus/12-techniques/exercises.md
source_hash: "b1a44c94"
translator: agent
reviewed_by: ""
---

::: exercise exr:tech-table-practice {level=1}
Calcola gli integrali con la tabella della @sec:tech-table e con le tre regole che la estendono.

1. $\int_0^1 (e^x + 2x) \, dx$
2. $\int_0^{\pi/4} \cos 2x \, dx$
3. $\int_1^e \frac{\ln x}{x} \, dx$
4. $\int_0^1 2x \, e^{x^2} \, dx$
5. $\int_0^3 \frac{dx}{\sqrt{1 + x}}$
:::

::: exercise exr:tech-parts-practice {level=1}
Calcola gli integrali per parti.

1. $\int_0^1 x \, e^x \, dx$
2. $\int_1^e x \ln x \, dx$
3. $\int_0^\pi x^2 \sin x \, dx$
4. $\int_0^{\pi/2} e^x \cos x \, dx$
:::

::: exercise exr:tech-pf-practice {level=1}
Calcola gli integrali con i fratti semplici.

1. $\int_2^3 \frac{dx}{x^2 - 1}$
2. $\int_0^1 \frac{x^2}{x + 1} \, dx$
3. $\int_1^2 \frac{dx}{x^2 (x + 1)}$
4. $\int_0^1 \frac{dx}{x^2 + x + 1}$. Completa il quadrato e usa $\arctan \sqrt 3 = \pi/3$ e $\arctan(1/\sqrt 3) = \pi/6$ (@exr:elem-special-values).
:::

::: exercise exr:tech-improper-practice {level=1}
Stabilisci se ciascun integrale improprio converge. Calcola il valore quando converge.

1. $\int_1^\infty \frac{dx}{x^3}$
2. $\int_0^1 \ln x \, dx$
3. $\int_0^\infty x \, e^{-x} \, dx$
4. $\int_2^\infty \frac{dx}{x \ln x}$
5. $\int_{-1}^{1} \frac{dx}{x^2}$
:::

::: exercise exr:tech-trig-powers {level=2}
Calcola gli integrali con l'@eq:tech-half-angle.

1. $\int_0^{\pi/2} \sin^4 x \, dx$
2. $\int_0^{\pi/2} \cos^5 x \, dx$. Scrivi $\cos^5 = (1 - \sin^2)^2 \cos$.
3. $\int_0^{\pi} \sin^2 x \cos^2 x \, dx$
:::

::: exercise exr:tech-weierstrass {level=2}
Sia $g(t) = 2 \arctan t$ per $t \in \mathbb{R}$.

1. Dimostra che $\cos g(t) = \frac{1 - t^2}{1 + t^2}$ e $\sin g(t) = \frac{2t}{1 + t^2}$. Usa $\cos 2\theta = \frac{1 - \tan^2 \theta}{1 + \tan^2 \theta}$ e $\sin 2\theta = \frac{2 \tan \theta}{1 + \tan^2 \theta}$, che seguono dalla @prop:elem-addition.
2. Calcola $\int_0^{\pi/2} \frac{dx}{2 + \cos x}$ con la sostituzione $x = g(t)$.
3. Spiega perché questa sostituzione trasforma ciascun integrale di una funzione razionale di $\sin x$ e $\cos x$ in un integrale di una funzione razionale di $t$.
:::

::: exercise exr:tech-quadratic-recursion {level=2}
Per ogni intero $k \ge 1$ sia $J_k = \int_0^1 \frac{dx}{(1 + x^2)^k}$.

1. Integra per parti $1 \cdot (1 + x^2)^{-k}$ e mostra che $2k \, J_{k+1} = 2^{-k} + (2k - 1) J_k$.
2. Calcola $J_1$, $J_2$ e $J_3$. Confronta $J_2$ con l'@ex:tech-tan-substitution.
3. Mostra nello stesso modo che una primitiva di $(1 + x^2)^{-k-1}$ è $\frac{x}{2k (1 + x^2)^k}$ più $\frac{2k - 1}{2k}$ volte una primitiva di $(1 + x^2)^{-k}$.
:::

::: exercise exr:tech-sin-over-x {level=2}
1. Integra per parti su $[1, b]$ e mostra che $\int_1^\infty \frac{\sin x}{x} \, dx$ converge.
2. Mostra che $|\sin x| \ge \sin^2 x = \frac{1 - \cos 2x}{2}$ e deduci che $\int_1^\infty \frac{|\sin x|}{x} \, dx$ diverge.
3. La funzione $\frac{\sin x}{x}$ tende a 1 per $x \to 0^+$. Spiega perché $\int_0^\infty \frac{\sin x}{x} \, dx$ converge, ma non assolutamente.
:::

::: exercise exr:tech-gamma-recursion {level=2}
1. Dimostra che $\Gamma(x + 1) = x \, \Gamma(x)$ per ogni numero reale $x > 0$. Integra per parti su $[c, b]$, con $0 < c < b$, e usa la @prop:exp-dominates-polynomials per il limite a $\infty$.
2. Calcola $\Gamma(\tfrac52)$ e $\Gamma(\tfrac72)$.
3. Dimostra che $\Gamma(n + \tfrac12) = \frac{(2n)!}{4^n \, n!} \sqrt \pi$ per ogni intero $n \ge 0$.
:::

::: exercise exr:tech-which-converge {level=2}
Stabilisci se ciascun integrale improprio converge. Calcola il valore quando puoi.

1. $\int_1^\infty \frac{dx}{x \sqrt{1 + x}}$
2. $\int_0^1 \frac{dx}{x (1 + x)}$
3. $\int_0^\infty \frac{dx}{\sqrt x \, (1 + x)}$. Sostituisci $x = u^2$.
4. $\int_0^1 \frac{\ln x}{\sqrt x} \, dx$
5. $\int_1^\infty \frac{\ln x}{x^2} \, dx$
6. $\int_0^{\pi/2} \frac{dx}{\sin x}$. Usa $\sin x \le x$ per $x \ge 0$.
:::

::: exercise exr:tech-tail-not-zero {level=2}
1. Costruisci una funzione continua $f \ge 0$ su $[1, \infty)$ con $f(n) = 1$ per ogni intero $n \ge 2$ tale che $\int_1^\infty f$ converga. Usa un triangolo di altezza 1 e area $1/n^2$ in ogni $n$.
2. Mostra che se $f \ge 0$ è decrescente su $[a, \infty)$ e $\int_a^\infty f$ converge, allora $f(x) \to 0$ per $x \to \infty$. Confronta $f(x)$ con $\frac{2}{x - a} \int_{(a+x)/2}^{x} f$.
3. Mostra che se $\int_a^\infty f$ converge e $f(x)$ tende a un limite $L$ per $x \to \infty$, allora $L = 0$.
:::

::: exercise exr:tech-zeta-tails {level=2}
Usa l'@eq:tech-tail-bounds.

1. Quanti termini di $\sum 1/k^2$ ti servono perché la coda sia inferiore a $10^{-6}$?
2. Mostra che $\sum_{k=1}^{n} \frac{1}{k^2} + \frac{1}{n + 1} \le \sum_{k=1}^{\infty} \frac{1}{k^2} \le \sum_{k=1}^{n} \frac{1}{k^2} + \frac1n$. Quanto è ampio questo intervallo per $n = 1000$?
3. Quanti termini di $\sum 1/k^4$ ti servono perché la coda sia inferiore a $10^{-6}$?
:::

::: exercise exr:tech-harmonic-compute {level=2 compute=true}
Usa il programma della @sec:tech-integral-test, oppure scrivine uno tuo.

1. Stampa $H_n - \ln n$ per $n = 10, 100, 1000, 10^4, 10^5, 10^6$ e verifica che gli errori $\varepsilon_n$ sono vicini a $\frac{1}{2n}$.
2. Trova il più piccolo $n$ tale che $H_n \ge 10$ e confronta con $e^{10 - \gamma}$.
3. Il programma somma i termini da $k = n$ fino a $k = 1$. Sommali nell'altro ordine con numeri in virgola mobile a 32 bit per $n = 10^7$ e confronta. Spiega la differenza.
:::

::: exercise exr:tech-gaussian-moments {level=2}
1. Integra per parti e mostra che $\int_{-\infty}^{\infty} x^2 e^{-x^2} \, dx = \frac{\sqrt \pi}{2}$.
2. Mostra che $\int_0^\infty x^{2n} e^{-x^2} \, dx = \frac12 \Gamma(n + \tfrac12)$ per ogni intero $n \ge 0$. Sostituisci $t = x^2$.
3. Mostra che $\int_{-\infty}^{\infty} x^2 \frac{e^{-x^2/2}}{\sqrt{2\pi}} \, dx = 1$. Nel volume sulla probabilità, questo afferma che la legge normale dell'@ex:tech-normal-density ha varianza 1.
:::

::: exercise exr:tech-limit-comparison {level=2}
Siano $f$ e $g$ continue e positive su $[a, \infty)$, con $f(x)/g(x) \to L$ per $x \to \infty$ per un certo $L > 0$.

1. Mostra che $\int_a^\infty f$ converge se e solo se $\int_a^\infty g$ converge. Usa la @prop:improper-comparison con $\frac L2 g \le f \le 2L g$ per $x$ abbastanza grande.
2. Stabilisci la convergenza di $\int_1^\infty \frac{dx}{\sqrt{x^3 + 1}}$ e di $\int_1^\infty \frac{x + 1}{x^2 + 5} \, dx$.
3. Stabilisci la convergenza di $\int_1^\infty \frac{\sqrt{x + 1} - \sqrt x}{x} \, dx$.
:::

::: exercise exr:tech-euler-constant {level=3}
Sia $d_n = H_n - \ln n$ e $\varepsilon_n = d_n - \gamma$, come nella @sec:tech-integral-test. Per $k \ge 1$ sia $t_k = \frac12 \big( \frac1k + \frac{1}{k + 1} \big) - \int_k^{k+1} \frac{dx}{x}$, l'area tra la corda e il grafico di $1/x$.

1. Mostra che $d_k - d_{k+1} = \frac12 \big( \frac1k - \frac{1}{k + 1} \big) - t_k$ e deduci che $\varepsilon_n = \frac{1}{2n} - \sum_{k \ge n} t_k$.
2. Usa la convessità per mostrare che $t_k \ge 0$ e che $\int_k^{k+1} \frac{dx}{x} \ge \frac{2}{2k + 1}$, il valore nel punto medio. Deduci che $0 \le t_k \le \frac{1}{2k (k + 1)(2k + 1)}$.
3. Mostra che $\frac{1}{2k (k + 1)(2k + 1)} \le \frac18 \big( \frac{1}{k^2} - \frac{1}{(k + 1)^2} \big)$ e deduci che $\frac{1}{2n} - \frac{1}{8n^2} \le \varepsilon_n \le \frac{1}{2n}$.
4. Con $H_{10} - \ln 10 \approx 0.6263832$, mostra che $0.5763 < \gamma < 0.5777$.
:::

::: exercise exr:tech-central-binomial {level=3}
Siano $W_n$ gli integrali dell'@eq:tech-wallis-integrals.

1. Mostra che $n \, W_n W_{n-1} = \frac\pi2$ per ogni $n \ge 1$.
2. Mostra che $W_{2n} = \frac\pi2 \binom{2n}{n} 4^{-n}$.
3. Usa $W_{2n+1} \le W_{2n} \le W_{2n-1}$ per mostrare che
$$ \frac{4^n}{\sqrt{\pi (n + \frac12)}} \le \binom{2n}{n} \le \frac{4^n}{\sqrt{\pi n}} . $$
4. Verifica le disuguaglianze per $n = 10$, dove $\binom{20}{10} = 184756$.
:::

::: exercise exr:tech-dirichlet-test {level=3}
Sia $f$ continua su $[a, \infty)$ e sia $F(x) = \int_a^x f$ limitata, con $|F| \le M$. Sia $g$ con derivata continua su $[a, \infty)$, decrescente e tendente a 0.

1. Integra per parti e mostra che $\int_a^\infty f g$ converge. Usa $|F g'| \le -M g'$ e la @prop:improper-comparison.
2. Deduci che $\int_1^\infty \frac{\sin x}{x^p} \, dx$ converge per ogni $p > 0$.
3. Per quali $p > 0$ converge assolutamente?
:::

::: exercise exr:tech-stirling-bounds {level=4 source=stirling1730}
Sia $a_k = (k + \tfrac12) \ln(1 + \tfrac1k) - 1$, come nella dimostrazione del @thm:stirling.

1. Mostra che il rapporto $r_n = \frac{n!}{\sqrt{2\pi n} \, (n/e)^n}$ è $e^{\sum_{k \ge n} a_k}$.
2. Mostra che $a_k \le \frac{1}{12 k (k + 1)}$.
3. Deduci che $1 \le r_n \le e^{1/(12n)}$ per ogni $n \ge 1$.
4. Calcola $\sqrt{100\pi} \, (50/e)^{50}$ e moltiplicalo per $e^{1/600}$, e confrontali con $50! \approx 3.0414 \times 10^{64}$. Quale dei due è più vicino?
:::

## Parliamone

- La tabella della @sec:tech-table ha un motivo in ogni riga, e la @sec:tech-table termina con funzioni che non hanno una primitiva in forma chiusa. Discuti con un compagno o una compagna che cosa significa «forma chiusa» e perché $\ln$ e $\arctan$ contano come forme chiuse mentre $\int_0^x e^{-t^2} \, dt$ no.
- Un integrale improprio è un limite di integrali, e una serie infinita è un limite di somme. Fai un elenco dei risultati di questo capitolo che hanno un gemello nel Capitolo 4, e spiega a un amico quali invece non valgono per gli integrali.
- Il criterio dell'integrale confronta una somma con un integrale nelle due direzioni. Discuti perché la dimostrazione richiede che $f$ decresca, e trova una funzione $f \ge 0$ per cui $\sum f(k)$ converge mentre $\int_1^\infty f$ diverge.
- Nella dimostrazione del @thm:stirling, la costante $\sqrt{2\pi}$ deriva dal prodotto di Wallis, che deriva dagli integrali di $\sin^n$. Discuti perché una questione sui fattoriali porta al numero $\pi$.
- Un piccolo progetto: scrivi un programma che stampi $n!$, la stima di Stirling e il loro rapporto per $n = 1, \dots, 170$. Che cosa va storto dopo $n = 170$ con i numeri in virgola mobile a 64 bit, e come risolvono il problema i logaritmi?
