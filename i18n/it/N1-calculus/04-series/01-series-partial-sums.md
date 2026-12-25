---
title: Serie e loro somme parziali
source: content/N1-calculus/04-series/01-series-partial-sums.md
source_hash: "d515c005"
translator: agent
reviewed_by: ""
---

Cammina verso un muro a 1 metro di distanza. Prima percorri metà del tragitto, poi metà di ciò che resta, poi metà di quel che resta ancora. Dopo $n$ passi hai percorso
$$ s_n = \frac12 + \frac14 + \dots + \frac1{2^n} = 1 - \frac1{2^n} $$
metri, perché la parte che resta è $1/2^n$. La @fig:ser-geometric-squares mostra la stessa somma come pezzi di un quadrato unitario: ogni pezzo è la metà di ciò che resta. I numeri $s_1, s_2, s_3, s_4$ sono $0.5$, $0.75$, $0.875$, $0.9375$. Non raggiungono mai 1, ma si avvicinano a 1 quanto vuoi, quindi $s_n \to 1$. È naturale dire che la somma infinita $\tfrac12 + \tfrac14 + \tfrac18 + \dots$ vale 1.

::: figure fig:ser-geometric-squares {fig=n1-geometric-squares width=0.5}
Il quadrato unitario suddiviso in pezzi di area $\tfrac12, \tfrac14, \tfrac18, \dots$: ogni pezzo è metà di ciò che resta. Dopo $n$ pezzi la parte rimanente ha area $1/2^n$, quindi le aree hanno somma 1.
:::

L'idea generale è la stessa. Non possiamo sommare infiniti numeri, ma possiamo sommare i primi $n$ per ogni $n$ e poi chiederci se queste somme finite hanno un limite.

::: definition def:series (Serie)
Sia $(a_n)_{n \ge 1}$ una successione di numeri reali. La **serie** di termini $a_n$ è la coppia formata da questa successione e dalla successione delle sue somme parziali (@def:partial-sum). La scriviamo come
$$ \sum_{n=1}^{\infty} a_n \quad\text{oppure}\quad a_1 + a_2 + a_3 + \cdots . $$
:::

::: definition def:partial-sum (Somma parziale)
L'$n$-esima **somma parziale** della serie $\sum_{n=1}^\infty a_n$ è la somma finita
$$ s_n = a_1 + a_2 + \dots + a_n = \sum_{k=1}^{n} a_k . $$
:::

::: definition def:series-converges (Serie convergente, somma)
La serie $\sum_{n=1}^\infty a_n$ è una **serie convergente**, o converge, quando la sua successione di somme parziali $(s_n)$ converge. Il limite $L = \lim_{n \to \infty} s_n$ è la somma della serie, e si scrive $\sum_{n=1}^\infty a_n = L$. Una serie che non converge diverge. Se $s_n \to \infty$ si dice che la serie diverge a $\infty$ e si scrive $\sum_{n=1}^\infty a_n = \infty$.
:::

Quindi una serie è una successione sotto un'altra forma. I termini determinano le somme parziali per addizione, $s_n = s_{n-1} + a_n$, e le somme parziali restituiscono i termini per sottrazione, $a_n = s_n - s_{n-1}$ (con $s_0 = 0$). Ogni enunciato sulle serie è un enunciato sulla successione $(s_n)$, e la @def:sequence-limit dice che cosa significa il suo limite: per ogni $\varepsilon > 0$ esiste un $N$ tale che $|s_n - L| < \varepsilon$ per ogni $n \ge N$.

Il simbolo $\sum_{n=1}^\infty a_n$ fa due lavori. Indica la serie, che converga o no, e indica la sua somma, quando esiste. Dal contesto si capisce sempre quale dei due significati è quello giusto. Una serie può anche iniziare da $n = 0$ o da un altro indice, come $\sum_{n=0}^\infty r^n$; in tal caso $s_n$ è la somma dei termini fino all'indice $n$.

## La serie geometrica

La camminata verso il muro è un caso di una famiglia che ricorre in ogni capitolo successivo. Per un numero reale $r$, la **serie geometrica** di ragione $r$ è
$$ \sum_{n=0}^{\infty} r^n = 1 + r + r^2 + r^3 + \cdots . $$

::: proposition prop:ser-geometric (La serie geometrica)
Sia $r$ un numero reale. Se $|r| < 1$, la serie geometrica converge e
$$ \sum_{n=0}^{\infty} r^n = \frac{1}{1 - r} . $$ {#eq:ser-geometric}
Se $|r| \ge 1$, la serie geometrica diverge.
:::

::: proof
Per $r \neq 1$, moltiplichiamo la somma parziale $s_n = 1 + r + \dots + r^n$ per $1 - r$. Tutti i termini si annullano a coppie tranne il primo e l'ultimo:
$$ (1 - r)s_n = (1 + r + \dots + r^n) - (r + r^2 + \dots + r^{n+1}) = 1 - r^{n+1} . $$
Quindi $s_n = (1 - r^{n+1})/(1 - r)$. Se $|r| < 1$, allora $r^{n+1} \to 0$ per la @prop:geometric-sequence-limit, e l'algebra dei limiti (@thm:limit-algebra) danno $s_n \to 1/(1 - r)$.

Se $|r| \ge 1$, allora $|r^n| = |r|^n \ge 1$ per ogni $n$, quindi i termini non tendono a 0. Una serie i cui termini non tendono a 0 diverge, come mostra la @prop:ser-terms-to-zero nella sezione successiva. (Per $r = 1$ si può vedere direttamente: $s_n = n + 1 \to \infty$.)
:::

::: lean prop:ser-geometric
:::

La camminata è il caso $r = \tfrac12$ senza il primo termine: $\sum_{n=1}^\infty (1/2)^n = 1/(1 - \tfrac12) - 1 = 1$. Altri due esempi mostrano la formula all'opera.

::: example ex:ser-decimal (Un decimale periodico)
Il decimale $0.\overline{36} = 0.363636\ldots$ significa la serie $\tfrac{36}{100} + \tfrac{36}{100^2} + \tfrac{36}{100^3} + \cdots$. Questa è $\tfrac{36}{100}$ volte la serie geometrica con $r = \tfrac1{100}$, quindi la sua somma è
$$ \frac{36}{100} \cdot \frac{1}{1 - \frac{1}{100}} = \frac{36}{99} = \frac{4}{11} . $$
 Allo stesso modo $0.999\ldots = \tfrac{9}{10} \cdot \tfrac{1}{1 - 1/10} = 1$. I due decimali $0.999\ldots$ e $1.000\ldots$ indicano lo stesso numero reale.
:::

::: example ex:ser-telescoping (Una serie telescopica)
I termini di $\sum_{n=1}^\infty \frac{1}{n(n + 1)}$ si decompongono come $\frac{1}{n(n+1)} = \frac1n - \frac1{n+1}$. Nella somma parziale ogni $-\tfrac1{k+1}$ cancella il successivo $+\tfrac1{k+1}$:
$$ s_n = \Bigl(1 - \frac12\Bigr) + \Bigl(\frac12 - \frac13\Bigr) + \dots + \Bigl(\frac1n - \frac1{n+1}\Bigr) = 1 - \frac{1}{n + 1} . $$
Quindi $s_n \to 1$ e $\sum_{n=1}^\infty \frac{1}{n(n+1)} = 1$. Una serie le cui somme parziali si accorciano in questo modo si dice telescopica. È uno dei pochi tipi di serie la cui somma si può calcolare a mano.
:::

::: example ex:ser-grandi (Una serie con somme parziali limitate che diverge)
Le somme parziali di $1 - 1 + 1 - 1 + \cdots$ sono $1, 0, 1, 0, \dots$. Restano comprese tra 0 e 1, ma non hanno un limite, quindi la serie diverge. Raggruppare i termini a coppie come $(1 - 1) + (1 - 1) + \cdots$ dà 0, e raggruppare come $1 + (-1 + 1) + \cdots$ dà 1. Entrambi i raggruppamenti sono nuove serie con altre somme parziali, quindi non dicono nulla sulla serie originale.
:::

## Regole per le serie convergenti

Due serie convergenti si possono sommare termine a termine, e una serie convergente si può moltiplicare per una costante. Entrambe le regole vengono dalle regole analoghe per le successioni.

::: proposition prop:ser-linear (Somme e multipli di serie)
Siano $\sum a_n = A$ e $\sum b_n = B$ serie convergenti, e sia $c$ un numero reale. Allora $\sum (a_n + b_n)$ e $\sum c\,a_n$ convergono, con
$$ \sum_{n=1}^\infty (a_n + b_n) = A + B, \qquad \sum_{n=1}^\infty c\,a_n = cA . $$
:::

::: proof
Le somme parziali di $\sum (a_n + b_n)$ sono $\sum_{k=1}^n (a_k + b_k) = \sum_{k=1}^n a_k + \sum_{k=1}^n b_k$, la somma delle somme parziali delle due serie. Per il @thm:limit-algebra tendono ad $A + B$. Le somme parziali di $\sum c\,a_n$ sono $c$ volte quelle di $\sum a_n$ e tendono a $cA$.
:::

I primi termini di una serie ne cambiano la somma ma non la convergenza. Questo ci permette di dire «i termini soddisfano questa proprietà per $n \ge N$» nei criteri che seguono.

::: proposition prop:ser-tail (Una serie e le sue code)
Sia $N \ge 1$. La serie $\sum_{n=1}^\infty a_n$ converge esattamente quando la coda $\sum_{n=N+1}^\infty a_n$ converge, e allora
$$ \sum_{n=1}^\infty a_n = (a_1 + \dots + a_N) + \sum_{n=N+1}^\infty a_n . $$
In particolare, le code $\sum_{n=N+1}^\infty a_n$ di una serie convergente tendono a 0 al crescere di $N$.
:::

::: proof
Per $n > N$ la somma parziale $t_n = a_{N+1} + \dots + a_n$ della coda è $s_n - s_N$, dove $s_N$ è un numero fisso. Quindi $(t_n)$ converge esattamente quando $(s_n)$ converge, e $\lim t_n = \lim s_n - s_N$. Se la somma è $L$, la coda dopo $N$ ha somma $L - s_N$, che tende a $L - L = 0$.
:::

::: pitfall pit:ser-sequence-or-series
Una serie e la successione dei suoi termini sono cose diverse. La successione $1/n$ converge a 0; la serie $\sum 1/n$ diverge, come mostra la sezione successiva. La successione $1, -1, 1, -1, \dots$ diverge, e anche la serie diverge. Quando leggi «converge», controlla se si parla dei termini $a_n$ o delle somme parziali $s_n$.
:::

::: check chk:ser-partial-sums
1. Calcola le prime quattro somme parziali di $\sum_{n=1}^\infty (-\tfrac13)^n$ e la sua somma.
2. Scrivi $0.\overline{7}$ e $0.1\overline{2} = 0.1222\ldots$ come frazioni usando una serie geometrica.
3. Le somme parziali di una serie sono $s_n = 3 - 2/n$. Trova $a_1$, il termine generale $a_n$ per $n \ge 2$ e la somma.
:::
