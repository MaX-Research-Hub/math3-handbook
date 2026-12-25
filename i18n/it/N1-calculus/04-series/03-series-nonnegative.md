---
title: Serie a termini non negativi
source: content/N1-calculus/04-series/03-series-nonnegative.md
source_hash: "839a8da4"
translator: agent
reviewed_by: ""
---

La serie $\sum 1/n^2 = 1 + \tfrac14 + \tfrac19 + \cdots$ converge? I suoi termini tendono a 0, ma anche quelli della serie armonica lo fanno. Le somme parziali sono $s_{10} = 1.5498$, $s_{100} = 1.6350$, $s_{1000} = 1.6439$. Crescono, ma ogni volta di meno, e sembrano restare sotto 2. Per dimostrarlo, confronta ogni termine con un termine della serie telescopica dell'@ex:ser-telescoping. Per $k \ge 2$,
$$ \frac{1}{k^2} < \frac{1}{k(k - 1)} = \frac{1}{k - 1} - \frac1k , $$
quindi
$$ s_n < 1 + \Bigl(1 - \frac12\Bigr) + \Bigl(\frac12 - \frac13\Bigr) + \dots + \Bigl(\frac1{n-1} - \frac1n\Bigr) = 2 - \frac1n < 2 . $$
Le somme parziali crescono e restano sotto 2. Per il @thm:monotone-convergence convergono. Eulero trovò nel 1734 che la somma è $\pi^2/6 \approx 1.6449$; non ci serve conoscere quel valore per sapere che la somma esiste.

Questo ragionamento funziona per ogni serie a termini $a_n \ge 0$, e questa sezione lo trasforma in criteri.

::: proposition prop:ser-nonneg-bounded (Serie a termini non negativi)
Sia $a_n \ge 0$ per ogni $n$. Allora $\sum a_n$ converge se e solo se le sue somme parziali sono limitate superiormente. Se non lo sono, $\sum a_n = \infty$.
:::

::: proof
Poiché $s_{n+1} = s_n + a_{n+1} \ge s_n$, le somme parziali crescono. Una successione crescente limitata superiormente converge, per il @thm:monotone-convergence. Una successione convergente è limitata (@prop:convergent-bounded), il che dà il viceversa. Se le somme parziali non sono limitate, allora per ogni $M$ qualche $s_N$ è maggiore di $M$, e lo sono anche tutti gli $s_n$ con $n \ge N$; quindi $s_n \to \infty$.
:::

::: lean prop:ser-nonneg-bounded
:::

Quindi per una serie a termini non negativi ci sono solo due casi: una somma finita, oppure la somma $\infty$. Le somme non possono oscillare come quelle di $1 - 1 + 1 - \cdots$.

## Confronto

::: theorem thm:comparison-test (Criterio di confronto)
Sia $0 \le a_n \le b_n$ per ogni $n \ge N$.

1. Se $\sum b_n$ converge, allora $\sum a_n$ converge, e $\sum_{n=N}^\infty a_n \le \sum_{n=N}^\infty b_n$.
2. Se $\sum a_n$ diverge, allora $\sum b_n$ diverge.
:::

::: proof
Per la @prop:ser-tail possiamo eliminare i termini precedenti a $N$ e supporre $N = 1$. Le somme parziali soddisfano $a_1 + \dots + a_n \le b_1 + \dots + b_n \le B$, dove $B = \sum b_n$, perché ogni termine della successione crescente delle somme parziali di $\sum b_n$ è al massimo il suo limite. Quindi le somme parziali di $\sum a_n$ sono limitate da $B$, e $\sum a_n$ converge per la @prop:ser-nonneg-bounded. La sua somma è al massimo $B$ per la @prop:limit-preserves-le. La parte 2 è la parte 1 letta al contrario: se $\sum b_n$ convergesse, allora $\sum a_n$ convergerebbe.
:::

Per usare il criterio, indovina l'ordine di grandezza di $a_n$ per $n$ grande e confronta con una serie che conosci. Le serie geometriche, la serie armonica e $\sum 1/n^2$ sono le prime da provare.

::: example ex:ser-comparison (Tre confronti)
1. $\sum \frac{1}{2^n + n}$ converge, poiché $\frac{1}{2^n + n} \le \frac{1}{2^n}$.
2. $\sum \frac{1}{\sqrt n}$ diverge, poiché $\sqrt n \le n$ dà $\frac{1}{\sqrt n} \ge \frac1n$.
3. $\sum \frac{1}{n!}$ converge, poiché $n! = 1 \cdot 2 \cdots n \ge 2^{n-1}$ dà $\frac{1}{n!} \le \frac{1}{2^{n-1}}$. La sua somma, aggiungendo davanti il termine $\frac{1}{0!} = 1$, è il numero $e$ della @def:euler-number. Questo si dimostra nel Capitolo 16.
:::

::: example ex:ser-comparison-wrong (Un confronto che non decide nulla)
Da $\frac{1}{n^2} \le \frac1n$ e dalla divergenza di $\sum \frac1n$ non impariamo nulla su $\sum \frac{1}{n^2}$. Una serie che sta sotto una serie divergente può convergere o divergere. Allo stesso modo, una serie che sta sopra una serie convergente può fare l'una o l'altra cosa. La disuguaglianza deve andare nel verso giusto.
:::

Spesso i termini sono complicati, ma si comportano come una successione più semplice per $n$ grande. Allora trovare la disuguaglianza esatta è noioso, e basta un limite.

::: proposition prop:ser-limit-comparison (Criterio di confronto asintotico)
Siano $a_n > 0$ e $b_n > 0$, e sia $a_n / b_n \to c$ con $0 < c < \infty$. Allora $\sum a_n$ e $\sum b_n$ convergono entrambe o divergono entrambe.
:::

::: proof
Prendiamo $\varepsilon = c/2$ nella definizione di limite. Esiste un $N$ tale che $|a_n/b_n - c| < c/2$, quindi $\tfrac{c}{2} b_n < a_n < \tfrac{3c}{2} b_n$ per $n \ge N$. Se $\sum b_n$ converge, allora anche $\sum \tfrac{3c}{2} b_n$ converge (@prop:ser-linear), e la disuguaglianza di destra con il @thm:comparison-test mostra che $\sum a_n$ converge. Se $\sum a_n$ converge, la disuguaglianza di sinistra mostra nello stesso modo che $\sum b_n$ converge.
:::

::: example ex:ser-limit-comparison (Decidono i termini dominanti)
Per $a_n = \frac{2n + 1}{n^3 + n}$, prendi $b_n = \frac{1}{n^2}$. Allora $\frac{a_n}{b_n} = \frac{2n^3 + n^2}{n^3 + n} \to 2$, e $\sum a_n$ converge perché converge $\sum \frac{1}{n^2}$. Per $a_n = \frac{1}{2n - 1}$, prendi $b_n = \frac1n$; il rapporto tende a $\tfrac12$, quindi $1 + \tfrac13 + \tfrac15 + \cdots$ diverge come la serie armonica.
:::

## Condensazione e la serie $p$

Il raggruppamento che ha dimostrato la @prop:harmonic-diverges funziona per ogni successione decrescente. La @fig:ser-condensation lo mostra per $a_k = k^{-3/2}$.

::: figure fig:ser-condensation {fig=n1-condensation width=1}
Le barre $a_k = 1/k^{3/2}$ su $[k, k + 1]$, in blocchi $2^j \le k < 2^{j+1}$ di lunghezza $1, 2, 4, 8$. La prima barra di ogni blocco è la più alta, quindi il blocco sta sotto il rettangolo tratteggiato di larghezza $2^j$ e altezza $a_{2^j}$, che ha area $2^j a_{2^j}$.
:::

::: proposition prop:ser-condensation (Criterio di condensazione di Cauchy)
Sia $(a_n)$ decrescente con $a_n \ge 0$. Allora $\sum_{n=1}^\infty a_n$ converge se e solo se $\sum_{j=0}^\infty 2^j a_{2^j}$ converge.
:::

::: proof
Sia $s_n$ la somma parziale di $\sum a_n$, e $t_k = \sum_{j=0}^{k} 2^j a_{2^j}$. Il blocco di indici $2^j \le n < 2^{j+1}$ ha $2^j$ termini, ciascuno al massimo $a_{2^j}$, come in figura. Sommando i blocchi per $j = 0, \dots, k$ si ottiene
$$ s_{2^{k+1} - 1} \le t_k . $$
Il blocco $2^{j-1} < n \le 2^j$ ha $2^{j-1}$ termini, ciascuno almeno $a_{2^j}$. Sommando questi blocchi per $j = 1, \dots, k$ si ottiene
$$ s_{2^k} \ge a_1 + \sum_{j=1}^{k} 2^{j-1} a_{2^j} \ge \frac12 t_k . $$
Se $(t_k)$ è limitata, la prima disuguaglianza limita $s_n$ per $n \le 2^{k+1} - 1$, e quindi per ogni $n$. Se $(s_n)$ è limitata, la seconda disuguaglianza limita $(t_k)$. Per la @prop:ser-nonneg-bounded le due serie convergono entrambe o divergono entrambe.
:::

La serie condensata $\sum 2^j a_{2^j}$ usa solo i termini con indice potenza di 2, ma ciascuno conta $2^j$ volte. Per $a_n = 1/n$ è $\sum 1$, che diverge: è di nuovo la serie armonica. Per $a_n = 1/n^p$ è una serie geometrica.

::: proposition prop:p-series (La serie $p$)
Sia $p$ un numero razionale. La serie $\sum_{n=1}^\infty \frac{1}{n^p}$ converge se $p > 1$ e diverge se $p \le 1$.
:::

::: proof
Se $p \le 0$, allora $1/n^p = n^{-p} \ge 1$, quindi i termini non tendono a 0 e la serie diverge per la @prop:ser-terms-to-zero. Sia $p > 0$. Allora $n^p$ cresce con $n$, quindi $a_n = 1/n^p$ decresce, e si può applicare la condensazione. La serie condensata è
$$ \sum_{j=0}^\infty 2^j \frac{1}{(2^j)^p} = \sum_{j=0}^\infty \bigl(2^{1-p}\bigr)^j , $$
una serie geometrica di ragione $r = 2^{1-p}$. Converge esattamente quando $r < 1$, cioè quando $1 - p < 0$. Per la @prop:ser-condensation la serie $p$ converge esattamente quando $p > 1$.
:::

La proposizione chiede $p$ razionale solo perché le potenze $x^p$ con esponente reale arrivano nel Capitolo 16. La dimostrazione non cambia per $p$ reale. La @fig:ser-p-series-map mostra i tre casi che contano di più.

::: figure fig:ser-p-series-map {fig=n1-p-series-map width=1}
(a) Somme parziali di $\sum 1/k^p$ per $p = \tfrac12, 1, 2$ fino a $n = 40$, con $s_{40} \approx 11.27$, $4.279$ e $1.620$. Per $p = 2$ si appiattiscono sotto 2; per $p = 1$ e $p = \tfrac12$ crescono senza limite. (b) La retta degli esponenti: divergenza per $p \le 1$, convergenza per $p > 1$.
:::

Il caso limite $p = 1$ sta dalla parte della divergenza. Quindi le serie $p$ fanno da scala di riferimento: una serie i cui termini sono dell'ordine di $1/n^{1.01}$ converge, mentre una i cui termini sono dell'ordine di $1/n$ diverge. Nella pratica la maggior parte dei confronti è con una serie $p$ o con una serie geometrica.

::: pitfall pit:ser-comparison-signs
I criteri di confronto richiedono $a_n \ge 0$, almeno da un certo indice in poi. Per termini di entrambi i segni possono fallire. I termini $(-1)^n$ soddisfano $(-1)^n \le \frac{1}{n^2}$, e $\sum \frac{1}{n^2}$ converge, ma $\sum (-1)^n$ diverge. Per serie a termini di entrambi i segni, confronta invece $|a_n|$ (@sec:series-absolute).
:::

::: check chk:ser-nonnegative
1. Decidi con un confronto se convergono: $\sum \frac{1}{n^2 + 5}$, $\sum \frac{n}{n^2 + 1}$, $\sum \frac{1}{3^n - 2}$.
2. Trova la serie condensata di $\sum \frac{1}{n^{3/2}}$ e la sua somma.
3. Per quali $p$ razionali $\sum \frac{n}{n^{p} + 1}$ converge?
:::
