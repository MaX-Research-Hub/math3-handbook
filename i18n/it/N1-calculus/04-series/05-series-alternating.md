---
title: Serie a segni alterni
source: content/N1-calculus/04-series/05-series-alternating.md
source_hash: "04d404f9"
translator: agent
reviewed_by: ""
---

La serie armonica diverge. Cambia segno a un termine sì e uno no, e considera le somme parziali di
$$ 1 - \frac12 + \frac13 - \frac14 + \frac15 - \cdots . $$
Sono $s_1 = 1$, $s_2 = 0.5$, $s_3 = 0.833$, $s_4 = 0.583$, $s_5 = 0.783$, $s_6 = 0.617$. Ogni passo va nella direzione opposta al precedente e ogni passo è più corto del precedente, perché i termini $1/n$ decrescono. Quindi le somme oscillano in una fascia che si stringe, come nella @fig:ser-alternating-zigzag. Le somme dispari calano, le somme pari crescono, e ogni somma pari sta sotto ogni somma dispari. Si stringono attorno a un unico numero, che è $\ln 2 \approx 0.6931$ (il Capitolo 16 lo dimostra).

::: figure fig:ser-alternating-zigzag {fig=n1-alternating-zigzag width=1}
Le somme parziali $s_n$ di $1 - \tfrac12 + \tfrac13 - \cdots$ per $n \le 16$. Le somme dispari (punti pieni) decrescono, le somme pari (punti vuoti) crescono, e la somma $L = \ln 2$ (tratteggiata; Capitolo 16) sta fra due somme consecutive qualsiasi. La graffa mostra $|L - s_6| \le a_7 = \tfrac17$.
:::

Una serie della forma $\sum_{n=1}^\infty (-1)^{n+1} a_n = a_1 - a_2 + a_3 - \cdots$ con $a_n \ge 0$ per ogni $n$ è una **serie a segni alterni**. I suoi termini cambiano segno a ogni passo.

::: theorem thm:alternating-series-test (Criterio delle serie a segni alterni)
Sia $(a_n)$ una successione decrescente con $a_n \to 0$. Allora la serie a segni alterni $\sum_{n=1}^\infty (-1)^{n+1} a_n$ converge. La sua somma $L$ è compresa tra due somme parziali consecutive, e
$$ |L - s_n| \le a_{n+1} \quad\text{per ogni } n \ge 1 . $$ {#eq:ser-alternating-bound}
:::

::: proof
Consideriamo le somme parziali pari. Poiché $s_{2k+2} = s_{2k} + (a_{2k+1} - a_{2k+2})$ e $a_{2k+1} \ge a_{2k+2}$, le pari crescono. Le dispari soddisfano $s_{2k+1} = s_{2k-1} - (a_{2k} - a_{2k+1})$, quindi decrescono. Inoltre $s_{2k} = s_{2k-1} - a_{2k} \le s_{2k-1}$. Quindi per ogni $k$,
$$ s_2 \le s_4 \le \dots \le s_{2k} \le s_{2k+1} \le \dots \le s_3 \le s_1 . $$
Le somme pari crescono e sono limitate superiormente da $s_1$, quindi per il @thm:monotone-convergence hanno un limite $L_e$. Le somme dispari decrescono e sono limitate inferiormente da $s_2$, quindi hanno un limite $L_o$. Poiché $s_{2k+1} - s_{2k} = a_{2k+1} \to 0$, si ha $L_o = L_e$; chiamiamolo $L$. Una successione i cui termini pari e dispari tendono allo stesso limite $L$ tende a $L$, perché dato $\varepsilon$ si può prendere il maggiore dei due indici $N$. Quindi la serie converge a $L$.

Le somme pari crescono verso $L$ e le dispari decrescono verso $L$, quindi $s_{2k} \le L \le s_{2k+1}$ e $s_{2k+2} \le L \le s_{2k+1}$ per ogni $k$. Quindi $L$ sta fra $s_n$ e $s_{n+1}$ per ogni $n$, e $|L - s_n| \le |s_{n+1} - s_n| = a_{n+1}$.
:::

::: lean thm:alternating-series-test
:::

La stima dell'@eq:ser-alternating-bound è la parte pratica del teorema: l'errore dopo $n$ termini è al massimo il primo termine tralasciato. Inoltre $L - s_n$ ha il segno del primo termine tralasciato, $(-1)^{n} a_{n+1}$.

::: example ex:ser-alternating (Serie a segni alterni e i loro errori)
1. $1 - \frac12 + \frac13 - \cdots$ converge per il criterio. Per essere sicuri della somma a meno di $10^{-3}$ serve $a_{n+1} = \frac{1}{n + 1} \le 10^{-3}$, cioè $n = 999$ termini.
2. $1 - \frac14 + \frac19 - \frac1{16} + \cdots$ converge per il criterio; qui perfino la serie dei moduli $\sum 1/n^2$ converge. Per un errore al massimo $10^{-6}$ serve $\frac{1}{(n+1)^2} \le 10^{-6}$, cioè $n = 999$. La sua somma è $\pi^2/12$.
3. $\sum (-1)^{n+1} \frac{1}{\sqrt n}$ converge, benché $\sum \frac{1}{\sqrt n}$ diverga.
4. $1 - \frac{1}{3!} + \frac{1}{5!} - \cdots$ converge in fretta: quattro termini danno un errore al massimo $\frac{1}{9!} < 3 \times 10^{-6}$. Nel Capitolo 16 questa somma è $\sin 1 \approx 0.841471$.
:::

## Un programma con una regola di arresto

La stima dà una regola di arresto. Somma i termini a segni alterni finché il termine successivo non supera più la tolleranza; allora la somma parziale dista dalla somma al massimo quanto la tolleranza. È quello che fa la funzione Go `AlternatingSum`.

```go file=examples/N1/series/series.go region=alternating
sign := 1.0
for n = 1; ; n++ {
    s += sign * a(n)
    sign = -sign
    if bound = a(n + 1); bound <= tol {
        return s, bound, n
    }
}
```

Per la serie armonica a segni alterni restituisce questi valori. L'errore vero è circa la metà della stima, perché $L$ sta vicino al centro dell'ultimo passo.

| tolleranza | $n$ | somma parziale $s_n$ | stima $a_{n+1}$ | errore vero $\lvert \ln 2 - s_n \rvert$ |
|---|---|---|---|---|
| $10^{-1}$ | 9 | 0.745635 | $1.0 \times 10^{-1}$ | $5.2 \times 10^{-2}$ |
| $10^{-2}$ | 99 | 0.698172 | $1.0 \times 10^{-2}$ | $5.0 \times 10^{-3}$ |
| $10^{-3}$ | 999 | 0.693647 | $1.0 \times 10^{-3}$ | $5.0 \times 10^{-4}$ |
| $10^{-4}$ | 9999 | 0.693197 | $1.0 \times 10^{-4}$ | $5.0 \times 10^{-5}$ |

Ogni nuova cifra decimale costa dieci volte i termini. Confronta con i 14 termini per dieci decimali di $e$ nell'@ex:ser-e-digits: una serie i cui termini si riducono come $1/n$ converge lentamente, e una i cui termini si riducono come $1/n!$ converge in fretta.

::: example ex:ser-alternating-not-decreasing (Termini che si alternano ma non decrescono)
Siano i termini $1, -1, \tfrac12, -\tfrac14, \tfrac13, -\tfrac19, \tfrac14, -\tfrac1{16}, \dots$, così che i termini positivi sono $\tfrac1k$ e quelli negativi sono $-\tfrac1{k^2}$. I segni si alternano e i termini tendono a 0, ma i loro moduli non decrescono. La somma parziale dopo $2k$ termini è
$$ \Bigl(1 + \frac12 + \dots + \frac1k\Bigr) - \Bigl(1 + \frac14 + \dots + \frac1{k^2}\Bigr) \ge \Bigl(1 + \frac12 + \dots + \frac1k\Bigr) - 2 , $$
che tende a $\infty$. Quindi la serie diverge. Il criterio richiede che i termini decrescano.
:::

::: pitfall pit:ser-alternating-check-decrease
Prima di usare il @thm:alternating-series-test, controlla entrambe le condizioni: $a_n \to 0$ e $a_n \ge a_{n+1}$. Basta che i termini decrescano da un certo indice in poi, per la @prop:ser-tail, ma allora la stima dell'errore vale solo da quell'indice. Anche la stima $|L - s_n| \le a_{n+1}$ richiede la decrescita; senza di essa può essere falsa.
:::

::: check chk:ser-alternating
1. $\sum (-1)^{n+1} \frac{n}{n^2 + 1}$ converge? I termini decrescono?
2. Quanti termini di $1 - \frac12 + \frac13 - \cdots$ chiede la stima per un errore al massimo $5 \times 10^{-3}$? Allora $s_n$ sta sopra o sotto $\ln 2$?
3. $\sum (-1)^n \frac{n + 1}{n}$ è una serie a segni alterni? Converge?
:::
