---
title: Esercizi
source: content/N1-calculus/04-series/exercises.md
source_hash: "d206d2be"
translator: agent
reviewed_by: ""
---

::: exercise exr:ser-first-partial-sums {level=1}
Per la serie $\sum_{n=1}^\infty \frac{3}{4^n}$, calcola $s_1, s_2, s_3, s_4$ come decimali, trova una formula per $s_n$ e trova la somma. Quanti termini servono perché $s_n$ sia maggiore di $0.999$?
:::

::: exercise exr:ser-decide-basic {level=1}
Decidi se ciascuna serie converge e indica il criterio che usi.

1. $\sum \frac{n}{3n + 1}$.
2. $\sum \frac{1}{n^2 + n + 1}$.
3. $\sum \frac{5}{2^n}$.
4. $\sum \frac{1}{\sqrt[3]{n}}$.
5. $\sum \frac{n + 1}{n^3}$.
:::

::: exercise exr:ser-ratio-basic {level=1}
Usa il criterio del rapporto per decidere se ciascuna serie converge: $\sum \frac{n^3}{3^n}$, $\sum \frac{4^n}{n!}$, $\sum \frac{n!}{10^n}$. Per quale delle tre, se c'è, il criterio del rapporto non dà risposta?
:::

::: exercise exr:ser-alternating-basic {level=1}
Dimostra che $1 - \frac13 + \frac15 - \frac17 + \cdots$ converge. Quanti termini richiede il @thm:alternating-series-test per garantire la somma a meno di $10^{-2}$? (Nel Capitolo 16 la somma è $\pi/4$.)
:::

::: exercise exr:ser-abs-cond {level=1}
Indica per ciascuna serie se converge assolutamente, converge condizionalmente o diverge.

1. $\sum \frac{(-1)^n}{\sqrt{n}}$.
2. $\sum \frac{(-1)^n}{n^3}$.
3. $\sum (-1)^n \frac{n}{n^2 + 1}$.
4. $\sum (-1)^n \frac{2^n}{n^2}$.
:::

::: exercise exr:ser-telescoping-two {level=2}
Scrivi $\frac{1}{n(n + 2)}$ come $\frac{A}{n} + \frac{B}{n + 2}$. Trova $s_n$ per $\sum_{n=1}^\infty \frac{1}{n(n + 2)}$ e la somma della serie.
:::

::: exercise exr:ser-nth-root-n {level=2}
Dimostra che $\sqrt[n]{n} \to 1$. Scrivi $\sqrt[n]{n} = 1 + h_n$ con $h_n \ge 0$ e usa il teorema del binomio per dimostrare che $n \ge \frac{n(n - 1)}{2} h_n^2$ per $n \ge 2$.
:::

::: exercise exr:ser-limit-comparison {level=2}
Decidi se queste serie convergono.

1. $\sum \bigl(\sqrt{n + 1} - \sqrt{n}\bigr)$.
2. $\sum \frac{\sqrt{n + 1} - \sqrt{n}}{n}$.
3. $\sum \frac{1}{n^{1 + 1/n}}$.
:::

::: exercise exr:ser-condensation-log {level=2}
Questo esercizio usa $\ln$, che il Capitolo 16 definisce; usa solo il fatto che $\ln$ è crescente, positiva su $(1, \infty)$ e che $\ln 2^k = k \ln 2$. Dimostra con la @prop:ser-condensation che $\sum_{n \ge 2} \frac{1}{n \ln n}$ diverge e che $\sum_{n \ge 2} \frac{1}{n (\ln n)^2}$ converge.
:::

::: exercise exr:ser-brackets {level=2}
Sia $\sum a_n$ convergente a $L$ e sia $1 \le n_1 < n_2 < \cdots$. Raggruppa i termini come $b_1 = a_1 + \dots + a_{n_1}$, $b_2 = a_{n_1 + 1} + \dots + a_{n_2}$, e così via. Dimostra che $\sum b_k$ converge a $L$. Dimostra con un esempio che il viceversa non vale.
:::

::: exercise exr:ser-error-compute {level=2 compute=true}
Usa la funzione `AlternatingSum` della @sec:series-alternating, oppure un tuo programma, su $1 - \frac13 + \frac15 - \cdots$ (la cui somma è $\pi/4$ secondo il Capitolo 16).

1. Quanti termini aggiunge per le tolleranze $10^{-2}$, $10^{-4}$ e $10^{-6}$? Confronta gli errori veri con le stime.
2. Usa `RatioSum` su $\sum_{n \ge 1} \frac{1}{n^2 2^n}$ con $q = \tfrac12$ e $m = 1$. Perché questi valori di $q$ e $m$ sono validi? Quanti termini servono per ottenere la somma a meno di $10^{-10}$?
:::

::: exercise exr:ser-mertens-check {level=2 compute=true}
Sia $a_n = \frac{(-1)^n}{n + 1}$ e $b_n = \frac{1}{2^n}$ per $n \ge 0$, quindi $\sum a_n = \ln 2$ (Capitolo 16) e $\sum b_n = 2$. Calcola con un programma i termini $c_n$ del prodotto di Cauchy e le somme parziali $C_N = c_0 + \dots + c_N$ per $N = 10, 100, 1000$. Confronta con $2 \ln 2 \approx 1.386294$. Quale risultato del capitolo prevede che $C_N$ converga, benché $\sum a_n$ converga solo condizionalmente?
:::

::: exercise exr:ser-root-stronger {level=3}
1. Sia $a_n = 2^{-n + (-1)^n}$. Dimostra che i rapporti $a_{n+1}/a_n$ non hanno limite, ma che $\sqrt[n]{a_n} \to \tfrac12$. La serie $\sum a_n$ converge?
2. Sia $a_n > 0$ con $a_{n+1}/a_n \to q$, dove $0 < q < \infty$. Dimostra che $\sqrt[n]{a_n} \to q$. Quindi ogni volta che il criterio del rapporto decide, il criterio della radice decide nello stesso modo.
:::

::: exercise exr:ser-rearrange-infinity {level=3}
Trova un riordinamento di $1 - \frac12 + \frac13 - \frac14 + \cdots$ le cui somme parziali tendano a $\infty$. Dimostra che ogni termine compare esattamente una volta e che le somme parziali tendono a $\infty$.
:::

::: exercise exr:ser-pos-neg-parts {level=3}
Per un numero reale $x$ sia $x^+ = \max(x, 0)$ e $x^- = \max(-x, 0)$, quindi $x = x^+ - x^-$ e $|x| = x^+ + x^-$. Dimostra che $\sum a_n$ converge assolutamente esattamente quando $\sum a_n^+$ e $\sum a_n^-$ convergono entrambe, e che allora $\sum a_n = \sum a_n^+ - \sum a_n^-$. Dimostra che per una serie convergente condizionalmente sia $\sum a_n^+$ che $\sum a_n^-$ divergono.
:::

::: exercise exr:ser-sqrt-terms {level=3}
Sia $a_n \ge 0$ e sia $\sum a_n$ convergente. Dimostra che $\sum \frac{\sqrt{a_n}}{n}$ converge. Dimostra con un esempio che $\sum \sqrt{a_n}$ può divergere.
:::

::: exercise exr:ser-n-an {level=3}
Sia $(a_n)$ decrescente con $a_n \ge 0$ e sia $\sum a_n$ convergente. Dimostra che $n a_n \to 0$. Dimostra con un esempio che la condizione «decrescente» è necessaria.
:::

::: exercise exr:ser-primes {level=4 source=aigner2018}
Siano $p_1 = 2, p_2 = 3, p_3 = 5, \dots$ i numeri primi. Dimostra che $\sum_i \frac{1}{p_i}$ diverge con questo ragionamento di Erdős, che si basa sul contare. Supponiamo che la serie converga. Allora esiste un $k$ tale che $\sum_{i > k} \frac{1}{p_i} < \frac12$. Chiama piccoli i primi $p_1, \dots, p_k$ e grandi gli altri, e fissa un $N$ grande.

1. Dimostra che al massimo $N/2$ dei numeri $1, \dots, N$ hanno un fattore primo grande.
2. Scrivi ogni numero $n \le N$ con soli fattori primi piccoli come $n = m^2 r$ con $r$ prodotto di primi piccoli distinti. Dimostra che esistono al massimo $2^k \sqrt{N}$ di questi numeri.
3. Trova un $N$ per cui i punti 1 e 2 si contraddicono.
:::

## Parliamone

- Discuti con un compagno che cosa significa sommare infiniti numeri. L'uguaglianza $0.999\ldots = 1$ è un fatto sui numeri o una scelta di definizione?
- La serie armonica diverge, ma se un computer ne somma i termini in virgola mobile, a un certo punto la somma smette di crescere. Discuti perché, e che cosa dice questo sulle prove numeriche di convergenza.
- Discuti perché l'ordine dei termini conta per $1 - \frac12 + \frac13 - \cdots$ ma non per $1 - \frac14 + \frac19 - \cdots$. Usa la @fig:ser-rearrangement.
- Spiega a un amico, con la @fig:ser-harmonic-blocks, perché $1 + \frac12 + \frac13 + \cdots$ supera qualsiasi limite benché i suoi termini tendano a 0.
- Un piccolo progetto: scrivi un programma che applica la regola golosa del @thm:riemann-rearrangement per un obiettivo $c$ scelto dall'utente e disegna le somme parziali. Quanti termini servono per restare a meno di $0.01$ da $c = 2$? Confronta con $c = -1$.
