---
title: Termini che tendono a zero
source: content/N1-calculus/04-series/02-series-terms-to-zero.md
source_hash: "e2a277c2"
translator: agent
reviewed_by: ""
---

Se una serie converge, le sue somme parziali si stabilizzano, quindi i nuovi termini devono cambiarle sempre meno. Prendi la serie $\sum 1/2^n$ della sezione precedente: la sua somma è 1, e il termine $a_{10} = 1/1024$ sposta $s_9$ in $s_{10}$ di meno di $0.001$. Il primo criterio per una serie chiede solo questo ai termini.

::: proposition prop:ser-terms-to-zero (I termini di una serie convergente tendono a zero)
Se $\sum_{n=1}^\infty a_n$ converge, allora $a_n \to 0$. In altre parole, se $a_n$ non tende a 0, la serie diverge.
:::

::: proof
Sia $L$ la somma. Allora $s_n \to L$ e anche $s_{n-1} \to L$, poiché $(s_{n-1})$ è la stessa successione traslata di una posizione. Per il @thm:limit-algebra, $a_n = s_n - s_{n-1} \to L - L = 0$.
:::

::: lean prop:ser-terms-to-zero
:::

La seconda forma è quella utile. La serie $\sum \frac{n}{n + 1}$ diverge, perché i suoi termini tendono a 1. La serie $\sum (-1)^n$ diverge, perché i suoi termini non tendono a nulla. La serie geometrica con $|r| \ge 1$ diverge, perché $|r^n| \ge 1$; questo completa la dimostrazione della @prop:ser-geometric.

Il viceversa è falso, e l'esempio principale di questo capitolo lo mostra. Che i termini tendano a 0 non basta a far convergere una serie.

## La serie armonica

La **serie armonica** è
$$ \sum_{n=1}^{\infty} \frac{1}{n} = 1 + \frac12 + \frac13 + \frac14 + \cdots . $$
I suoi termini tendono a 0. Le sue somme parziali crescono lentamente: $s_4 = 2.083$, $s_{11} = 3.020$, e superano 10 solo con $n = 12367$. Un computer che somma un milione di termini ottiene $s_{10^6} \approx 14.39$. Numeri come questi non dicono se le somme si fermano sotto un certo limite. Il raggruppamento della @fig:ser-harmonic-blocks, che risale a Oresme nel XIV secolo, mostra che non si fermano.

::: figure fig:ser-harmonic-blocks {fig=n1-harmonic-blocks width=1}
I termini $1/k$ disegnati come barre su $[k - 1, k]$, raggruppati in blocchi $k = 3, 4$, poi $k = 5, \dots, 8$, poi $k = 9, \dots, 16$. Ogni blocco ha $2^{j}$ termini, ciascuno almeno $1/2^{j+1}$, quindi l'area colorata di ogni blocco è almeno $\tfrac12$.
:::

::: proposition prop:harmonic-diverges (La serie armonica diverge)
Le somme parziali della serie armonica soddisfano $s_{2^k} \ge 1 + k/2$ per ogni $k \ge 0$. Quindi $s_n \to \infty$, e $\sum_{n=1}^\infty \frac1n = \infty$.
:::

::: proof
Raggruppiamo i termini dopo il primo in blocchi che finiscono in corrispondenza di una potenza di 2:
$$ s_{2^k} = 1 + \frac12 + \Bigl(\frac13 + \frac14\Bigr) + \Bigl(\frac15 + \dots + \frac18\Bigr) + \dots + \Bigl(\frac{1}{2^{k-1} + 1} + \dots + \frac{1}{2^k}\Bigr) . $$
Il blocco che finisce in $2^j$ ha $2^{j-1}$ termini, e il più piccolo di essi è $1/2^j$. Quindi il blocco vale almeno $2^{j-1} \cdot 2^{-j} = \tfrac12$. Ci sono $k$ blocchi dopo il primo termine (il termine $\tfrac12$ è il blocco per $j = 1$), quindi $s_{2^k} \ge 1 + k/2$.

Le somme parziali crescono, poiché tutti i termini sono positivi. Dato un numero $M$ qualsiasi, scegliamo $k$ con $1 + k/2 > M$; allora $s_n \ge s_{2^k} > M$ per ogni $n \ge 2^k$. Quindi $s_n \to \infty$.
:::

La dimostrazione dà una stima dal basso che cresce come il numero di raddoppi di $n$. Lo stesso raggruppamento, stimato dall'alto, dà un tetto: il blocco che comincia da $2^{j-1}$ ha $2^{j-1}$ termini, ciascuno al massimo $1/2^{j-1}$, quindi ciascuno di questi blocchi vale al massimo 1. In conclusione, $s_n$ cresce come $\log_2 n$ a meno di un fattore tra $\tfrac12$ e 1.

La @fig:ser-harmonic-integral dà un confronto più preciso. Usa il logaritmo naturale, che questo libro definisce nel Capitolo 16; qui serve solo come esempio.

::: figure fig:ser-harmonic-integral {fig=n1-harmonic-integral width=1}
I rettangoli di altezza $1/k$ su $[k, k + 1]$ per $k = 1, \dots, 8$ stanno sopra la curva $y = 1/x$. Quindi $s_8 \approx 2.718$ è maggiore dell'area sotto la curva da 1 a 9, che è $\ln 9 \approx 2.197$ (Capitolo 16).
:::

::: example ex:ser-harmonic-log (La serie armonica e il logaritmo)
L'area sotto $y = 1/x$ da 1 a $n + 1$ è $\ln(n + 1)$, un fatto dimostrato nel Capitolo 16. I rettangoli della @fig:ser-harmonic-integral coprono quest'area, quindi $s_n \ge \ln(n + 1)$. I rettangoli di altezza $1/k$ su $[k - 1, k]$ per $k \ge 2$ stanno sotto la curva, quindi $s_n - 1 \le \ln n$. In conclusione,
$$ \ln(n + 1) \le s_n \le 1 + \ln n . $$
Perché le somme parziali superino 100 serve $\ln n \ge 99$, quindi più di $e^{99} \approx 10^{43}$ termini. Una stima più fine dà circa $1.5 \times 10^{43}$ termini. Un computer che sommasse $10^{9}$ termini al secondo ci metterebbe circa $5 \times 10^{26}$ anni.
:::

## Il criterio di Cauchy per le serie

Per dimostrare che una serie converge, spesso non si conosce la somma in anticipo. Il criterio di Cauchy per le successioni (@thm:cauchy-criterion) dice che una successione converge esattamente quando i suoi termini si avvicinano tra loro. Per le somme parziali, $s_m - s_n$ è un blocco di termini consecutivi.

::: proposition prop:ser-cauchy (Criterio di Cauchy per le serie)
La serie $\sum a_n$ converge se e solo se per ogni $\varepsilon > 0$ esiste un $N$ tale che
$$ |a_{n+1} + a_{n+2} + \dots + a_m| < \varepsilon \quad\text{per ogni } m > n \ge N . $$
:::

::: proof
La somma tra le barre è $s_m - s_n$. Quindi la condizione dice che $(s_n)$ è una successione di Cauchy (@def:cauchy-sequence), e per il @thm:cauchy-criterion ciò vale esattamente quando $(s_n)$ converge.
:::

Il criterio dice che in una serie convergente i blocchi molto avanti sono piccoli, qualunque sia la loro lunghezza. La serie armonica non lo soddisfa: il blocco da $n + 1$ a $2n$ ha $n$ termini, ciascuno almeno $1/(2n)$, quindi vale almeno $\tfrac12$ per ogni $n$. Questa è la dimostrazione della @prop:harmonic-diverges in una riga. Con $m = n + 1$ il criterio dà $|a_{n+1}| < \varepsilon$ per $n \ge N$, che è di nuovo la @prop:ser-terms-to-zero.

::: pitfall pit:ser-terms-zero-converse
«I termini tendono a 0, quindi la serie converge» è l'errore più comune con le serie. La serie armonica ha termini che tendono a 0 e somme parziali che tendono a $\infty$. Il criterio della @prop:ser-terms-to-zero può solo dimostrare la divergenza. Quando $a_n \to 0$, non dice nulla, e deve decidere un altro criterio.
:::

::: check chk:ser-terms-to-zero
1. Per quali di queste serie la @prop:ser-terms-to-zero dimostra la divergenza: $\sum \frac{n^2}{2n^2 + 1}$, $\sum \frac{1}{\sqrt n}$, $\sum (-1)^n \frac{n}{n + 3}$?
2. Usa il raggruppamento nella dimostrazione della @prop:harmonic-diverges per trovare un $n$ con $s_n \ge 6$.
3. Dimostra che il blocco $\frac{1}{n+1} + \dots + \frac{1}{2n}$ è al massimo 1 per ogni $n$.
:::
