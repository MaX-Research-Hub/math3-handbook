---
title: I salti e la funzione di Cantor
source: content/N3-real-analysis/12-bounded-variation/03-bv-jumps.md
source_hash: "72875dd2"
translator: agent
reviewed_by: ""
---

Una funzione crescente può crescere in due modi: per salti in punti singoli, e in modo continuo. Questa sezione separa le due parti. Poi costruisce la funzione di Cantor, che cresce da $0$ a $1$ senza alcun salto, ma solo sull'insieme di Cantor.

## I salti di una funzione crescente

Sia $f$ crescente su $[a, b]$. Per la @prop:cont-monotone-one-sided ha limiti laterali $f(c^-)$ e $f(c^+)$ in ogni punto $c$, con $f(c^-) \le f(c) \le f(c^+)$. Poniamo $f(a^-) = f(a)$ e $f(b^+) = f(b)$. Il salto di $f$ in $c$ è
$$ \sigma(c) = f(c^+) - f(c^-) \ge 0 , $$
e $f$ è continua in $c$ esattamente quando $\sigma(c) = 0$. I salti in punti distinti non possono sovrapporsi: tutti insieme rientrano nell'incremento totale.

::: lemma lem:bv-jump-sum (I salti rientrano nell'incremento)
Sia $f$ crescente su $[a, b]$, siano $a \le x < y \le b$ e $x < c_1 < \dots < c_k < y$. Allora
$$ \big( f(x^+) - f(x) \big) + \sum_{j = 1}^{k} \sigma(c_j) + \big( f(y) - f(y^-) \big) \le f(y) - f(x) . $$
:::

::: proof
Scegliamo i punti $x < w_0 < u_1 < c_1 < w_1 < u_2 < c_2 < \dots < c_k < w_k < u_{k+1} < y$. Poiché $f$ è crescente, $f(x^+) - f(x) \le f(w_0) - f(x)$, $\sigma(c_j) \le f(w_j) - f(u_j)$ e $f(y) - f(y^-) \le f(y) - f(u_{k+1})$. Gli intervalli $[x, w_0]$, $[u_j, w_j]$ e $[u_{k+1}, y]$ non si sovrappongono, quindi gli incrementi di $f$ su di essi sommano al più $f(y) - f(x)$.
:::

Con $x = a$ e $y = b$ il lemma mostra che per ogni $m$ ci sono al più $m (f(b) - f(a))$ punti con $\sigma(c) \ge 1/m$. Quindi i punti di discontinuità sono numerabili, come N1 ha dimostrato nella @prop:monotone-discontinuities-countable, e la somma di tutti i salti è al più $f(b) - f(a)$.

::: definition def:bv-jump-function (Funzione dei salti)
Sia $f$ crescente su $[a, b]$. La sua **funzione dei salti** è
$$ J(x) = \sum_{a \le c < x} \sigma(c) + \big( f(x) - f(x^-) \big) \qquad (a \le x \le b) , $$ {#eq:bv-jump-function}
dove la somma è estesa ai punti $c < x$ con $\sigma(c) > 0$, che sono una quantità numerabile.
:::

La somma ha termini non negativi e, per il lemma, le sue somme parziali sono al più $f(b) - f(a)$, quindi converge. La funzione $J$ raccoglie i salti di $f$ a sinistra di $x$, e la parte del salto in $x$ che $f$ ha già compiuto.

::: theorem thm:bv-jumps (Salti e parte continua)
Sia $f$ crescente su $[a, b]$, con funzione dei salti $J$. Allora $J$ è crescente e la funzione $g = f - J$ è crescente e continua. Quindi ogni funzione crescente è la somma della sua funzione dei salti e di una funzione crescente continua.
:::

::: proof
Siano $a \le x < y \le b$. Per l'@eq:bv-jump-function,
$$ J(y) - J(x) = \big( f(x^+) - f(x) \big) + \sum_{x < c < y} \sigma(c) + \big( f(y) - f(y^-) \big) . $$
Quindi $J(y) \ge J(x)$ e, per il @lem:bv-jump-sum applicato a parti finite della somma, $J(y) - J(x) \le f(y) - f(x)$. Quindi $g(y) \ge g(x)$. La stessa formula dà la stima
$$ 0 \le g(y) - g(x) \le f(y) - f(x) - \big( f(x^+) - f(x) \big) - \big( f(y) - f(y^-) \big) = f(y^-) - f(x^+) . $$
Al diminuire di $y$ verso $x$, il secondo membro tende a $f(x^+) - f(x^+) = 0$, quindi $g$ è continua a destra in $x$. Al crescere di $x$ verso $y$, tende a $f(y^-) - f(y^-) = 0$, quindi $g$ è continua a sinistra in $y$.
:::

Con il @thm:bv-jordan lo stesso vale per ogni $f \in BV[a, b]$: è la differenza di due funzioni dei salti più una funzione continua a variazione limitata.

::: example ex:bv-jumps (Salti che si accumulano)
Sia $f(x) = x/2 + \sum 2^{-n}$ su $[0, 1]$, dove la somma è estesa agli $n \ge 2$ tali che $1/n \le x$. La funzione salta di $2^{-n}$ in ogni punto $1/n$ ed è continua altrove, anche in $0$, poiché i salti a destra di $0$ tendono a zero. La somma dei salti è $\frac12$, quindi $f(1) = 1$. La sua funzione dei salti è la somma, e la sua parte continua è $g(x) = x/2$ (@fig:bv-jumps).
:::

::: figure fig:bv-jumps {fig=n3-bv-jumps width=0.8}
La funzione crescente $f$ dell'@ex:bv-jumps su $[0, 1]$ con salti di ampiezza $2^{-n}$ nei punti $\frac1n$, e la sua parte continua $g(x) = x/2$ (tratteggiata). Un punto pieno indica il valore nel salto e un punto vuoto il limite sinistro. I salti si addensano verso $0$, dove $f$ è continua.
:::

## La funzione di Cantor

L'insieme di Cantor della @def:cpt-cantor-set è l'intersezione degli insiemi $C_n$ dell'@eq:cpt-cantor-step. Cerchiamo una funzione $c$ che sia costante su ogni intervallo eliminato nella costruzione e cresca da $0$ a $1$. Sul terzo centrale dovrebbe valere $\frac12$, e su ciascuno dei due terzi esterni dovrebbe ripetersi con altezza dimezzata. Questa è un'equazione di punto fisso. Sull'insieme
$$ F = \{ g \in C[0, 1] : g(0) = 0, \ g(1) = 1 \} $$
definiamo
$$ (Tg)(x) = \begin{cases} \frac12 g(3x) & 0 \le x \le \frac13 , \\ \frac12 & \frac13 \le x \le \frac23 , \\ \frac12 + \frac12 g(3x - 2) & \frac23 \le x \le 1 . \end{cases} $$ {#eq:bv-cantor-equation}
In $x = \frac13$ e $x = \frac23$ i casi coincidono, poiché $g(1) = 1$ e $g(0) = 0$. Quindi $Tg$ è continua e $T$ manda $F$ in $F$.

::: proposition prop:bv-cantor-function (La funzione di Cantor)
Esiste esattamente un $c \in F$ tale che $Tc = c$. Ha le seguenti proprietà.

1. La funzione $c$ è crescente e continua, con $c(0) = 0$ e $c(1) = 1$.
2. È costante su ogni intervallo di $[0, 1] \setminus C_n$, per ogni $n$.
3. Per $x = \sum_{k \ge 1} a_k 3^{-k}$ con cifre $a_k \in \{0, 2\}$, $c(x) = \sum_{k \ge 1} (a_k / 2) \, 2^{-k}$. Quindi $c$ manda l'insieme di Cantor su tutto $[0, 1]$.
:::

::: proof
Per $g, h \in F$, ogni caso dell'@eq:bv-cantor-equation dà $|Tg(x) - Th(x)| \le \frac12 \lVert g - h \rVert_\infty$, quindi $T$ è una contrazione di costante $\frac12$. L'insieme $F$ è chiuso nello spazio completo $C[0, 1]$ (@cor:cmpl-continuous-functions), quindi il @thm:cmap-banach dà esattamente un punto fisso $c$. Le funzioni crescenti in $F$ formano un insieme chiuso e $T$ lo manda in sé. Infatti $Tg$ cresce da $0$ a $\frac12$ sul primo terzo, resta a $\frac12$, e cresce da $\frac12$ a $1$ sull'ultimo terzo. Le iterate $T^k g_0$ di $g_0(x) = x$ restano in questo insieme e convergono a $c$, quindi $c$ è crescente. Ciò dimostra il punto 1.

Per il punto 2, $[0, 1] \setminus C_1 = (\frac13, \frac23)$, dove $c = \frac12$. Per l'@eq:cpt-cantor-step, ogni intervallo di $[0, 1] \setminus C_{n+1}$ diverso da $(\frac13, \frac23)$ ha la forma $\frac13 I$ o $\frac23 + \frac13 I$, per un intervallo $I$ di $[0, 1] \setminus C_n$. Su $\frac13 I$ si ha $c(x) = \frac12 c(3x)$ con $3x \in I$, che è costante per induzione, e lo stesso vale su $\frac23 + \frac13 I$.

Per il punto 3, sia $x = \sum a_k 3^{-k}$ con cifre in $\{0, 2\}$, e sia $x_m = \sum_{k \ge 1} a_{m+k} 3^{-k}$ il numero con le cifre spostate di $m$ posizioni. Se $a_1 = 0$, allora $x \le \frac13$ e $c(x) = \frac12 c(x_1)$. Se $a_1 = 2$, allora $x \ge \frac23$ e $c(x) = \frac12 + \frac12 c(x_1)$. In entrambi i casi $c(x) = \frac{a_1}{2} \cdot \frac12 + \frac12 c(x_1)$, e con $m$ passi si ottiene
$$ c(x) = \sum_{k = 1}^{m} \frac{a_k}{2} \, 2^{-k} + 2^{-m} c(x_m) . $$
Poiché $0 \le c(x_m) \le 1$, l'ultimo termine tende a $0$. Ogni numero in $[0, 1]$ ha una scrittura binaria $\sum b_k 2^{-k}$, e le cifre $a_k = 2 b_k$ danno un punto dell'insieme di Cantor con $c(x) = \sum b_k 2^{-k}$.
:::

La funzione $c$ è la **funzione di Cantor** (@fig:bv-cantor-function). Cresce da $0$ a $1$, quindi $V_0^1(c) = 1$, e non ha salti, quindi la sua funzione dei salti è $0$. La sua derivata è $0$ su ogni intervallo eliminato, e gli intervalli eliminati hanno lunghezza totale $\sum_{n \ge 0} 2^n / 3^{n+1} = 1$. Quindi $c' = 0$ tranne che su un insieme che non contiene intervalli e ha lunghezza $0$, eppure $c$ non è costante. La formula $c(x) = \int_0^x c'(t) \, dt$ del teorema fondamentale del calcolo non vale per $c$. Il Capitolo 13 rende precise le parole «lunghezza $0$».

::: figure fig:bv-cantor-function {fig=n3-bv-cantor-function width=0.75}
La funzione di Cantor $c$ su $[0, 1]$, con il valore $\frac12$ su $[\frac13, \frac23]$, i valori $\frac14$ e $\frac34$ sui due successivi intervalli eliminati, e così via. L'insieme di Cantor $C_4$ del quarto stadio è disegnato sotto l'asse. La funzione cresce solo sull'insieme di Cantor.
:::

::: check chk:bv-jumps
1. Trova i salti e la funzione dei salti di $f(x) = \lfloor x \rfloor + x$ su $[0, 3]$.
2. Calcola $c(\frac14)$ per la funzione di Cantor. Suggerimento: $\frac14 = \sum_{k \ge 1} 2 \cdot 3^{-2k}$.
3. Dimostra che $c(1 - x) = 1 - c(x)$ per $x \in [0, 1]$.
:::
