---
title: L'elevamento a potenza è diofanteo
source: content/F5-computability/13-hilberts-tenth-problem/04-mrdp-exponential.md
source_hash: "bffc18c2"
translator: agent
reviewed_by: ""
---

Un polinomio ha un grado fisso, quindi cresce al massimo come una potenza fissa dei suoi argomenti. La relazione $m = n^k$ cresce più in fretta di qualsiasi polinomio, ma le successioni di Pell permettono a un sistema polinomiale di esprimerla comunque.

::: definition def:mrdp-exponential-diophantine (Relazione diofantea esponenziale)
Una **relazione diofantea esponenziale** è una relazione $R \subseteq \mathbb{N}^n$ della forma $R(a) \iff \exists x_1 \cdots \exists x_k \, E(a, x) = F(a, x)$, dove $E$ e $F$ sono costruiti a partire dalle variabili e dalle costanti in $\mathbb{N}$ mediante $+$, $\cdot$ e $u^v$.
:::

::: lean def:mrdp-exponential-diophantine
:::

Ogni relazione diofantea è diofantea esponenziale. Il teorema successivo dà il viceversa: sostituisci ogni sottotermine $u^v$, partendo dal più interno, con una nuova incognita $w$ con $w = u^v$, e usa la @prop:mrdp-closure.

::: theorem thm:mrdp-exponential (L'elevamento a potenza è diofanteo)
La relazione $\{ (a, k, y) : a \ge 2, \, k \ge 1, \, y = y_k(a) \}$ e la relazione $\{ (m, n, k) : m = n^k \}$ sono diofantee. Quindi ogni relazione diofantea esponenziale è diofantea.
:::

::: proof
Passo 1. Tutte le incognite variano su $\mathbb{N}$ e $d = a^2 - 1$. Mostriamo che per $a \ge 2$ e $k \ge 1$, $y = y_k(a)$ vale esattamente quando esistono incognite tali che
$$ \begin{gathered} x^2 - d y^2 = 1 , \quad u^2 - d v^2 = 1 , \quad s^2 - (b^2 - 1) t^2 = 1 , \quad v = (r + 1) y^2 , \\ b = 1 + 4 p y = a + q u , \quad s = x + c u , \quad t = k + 4 w y , \quad y = k + e . \end{gathered} $$
Scriviamo le equazioni nell'ordine da (1) a (8). Le condizioni $a \ge 2$ e $k \ge 1$ sono $a = g + 2$ e $k = h + 1$.

Supponiamo che le equazioni valgano. Per il @thm:mrdp-pell-solutions, $(x, y) = (x_i, y_i)$, $(u, v) = (x_n, y_n)$ e $(s, t) = (x_j(b), y_j(b))$ per opportuni $i, n, j$, dove $x_i$ sta per $x_i(a)$; da (5) segue $b \ge a \ge 2$. Da (8), $y \ge 1$, quindi $i \ge 1$. Da (4), $y_i^2 \mid y_n$ e $v > 0$, quindi $n \ge 1$, e la parte 4 della @prop:mrdp-congruences dà $y \mid n$. Quindi $i \le y_i \le n$. Da (5) e la parte 1, $t \equiv j \pmod{4y}$, quindi $j \equiv k \pmod{4y}$ per (7). Da (5) e la parte 2, $s \equiv x_j \pmod u$, quindi $x_j \equiv x_i \pmod{x_n}$ per (6). Sia $j'$ il resto di $j$ modulo $4n$. Allora $x_{j'} \equiv x_j$ per la parte 5, e la @prop:mrdp-step-down dà $j' = i$ oppure $j' = 4n - i$. Poiché $4y \mid 4n$, $k \equiv \pm i \pmod{4y}$. Dato che $1 \le i \le y$ e $1 \le k \le y$, $k \equiv -i$ è impossibile, e $k \equiv i$ impone $k = i$. Quindi $y = y_k(a)$.

Viceversa, sia $y = y_k(a)$ e $x = x_k(a)$. Poniamo $N = 2ky$, $u = x_N$ e $v = y_N$. La congruenza $y_{kl} \equiv l \, x_k^{l - 1} y_k \pmod{y_k^3}$ dalla dimostrazione della parte 4, con $l = 2y$, dà $y^2 \mid v$, e $v \ge 1$, e questo determina $r$. Ora $v$ è pari per la parte 1, quindi $u^2 = 1 + d v^2$ è dispari, e $\gcd(u, y) = 1$ poiché $y \mid v$ e $\gcd(u, v) = 1$. Per il teorema cinese dei resti esiste $b \ge a$ con $b \equiv 1 \pmod{4y}$ e $b \equiv a \pmod u$, e questo determina $p$ e $q$. Siano $s = x_k(b)$ e $t = y_k(b)$. Allora $t \equiv k \pmod{4y}$ per la parte 1, e $t \ge k$, e questo determina $w$. Inoltre $s \equiv x \pmod u$ per la parte 2, e $s \ge x$ perché $x_k(a)$ cresce con $a$, e questo determina $c$. Infine $e = y - k \ge 0$.

Passo 2. Siano $n, k \ge 1$, sia $z = y_{k + 1}(n + 1)$, $a = z + n^2 + 1$ e $M = 2an - n^2 - 1$. Allora $n^k < (2n + 1)^k \le z < M$, per la disuguaglianza $(2a - 1)^k \le y_{k + 1}(a)$ con base $n + 1$. La parte 3 della @prop:mrdp-congruences con $m = n \le a$ dà $x_k(a) - y_k(a)(a - n) \equiv n^k \pmod M$. Quindi $m = n^k$ vale esattamente quando esistono $z, a, M, x, y, f, g, h$ con $z = y_{k + 1}(n + 1)$, $a = z + n^2 + 1$, $M = 2an - n^2 - 1$, $x = x_k(a)$, $y = y_k(a)$ e
$$ x + y n + M f = m + y a + M g , \qquad m + h + 1 = M . $$
La seconda equazione dice $m < M$, e la prima dice $m \equiv x - y(a - n) \pmod M$, che determina $m$. Le relazioni $z = y_{k + 1}(n + 1)$ e $y = y_k(a)$ sono diofantee per il Passo 1, e $x = x_k(a)$ aggiunge $x^2 - d y^2 = 1$. I casi $n = 0$ oppure $k = 0$ danno $m = 1$ se $k = 0$, e $m = 0$ se $n = 0 < k$. Combina tutti i casi con la @prop:mrdp-closure.
:::

::: lean thm:mrdp-exponential
:::

I testimoni sono enormi. Per $a = 2$ e $k = 2$, `PellWitness` dà $y = 4$, $N = 16$, $u = 708158977$, $b = 10622384657$, e $s$ ha $21$ cifre. Per $2^3$, `PowWitness` dà $z = 204$, $a = 209$, $M = 831$, $x = 36516689$, $y = 174723$, $f = 0$, $g = 420$ e $h = 822$.

## Binomi, fattoriali e prodotti

::: proposition prop:mrdp-binomial (Binomi, fattoriali, prodotti) {lean="none: the proof is long and is left to a later pass"}
Le seguenti relazioni sono diofantee: $m = \binom{n}{k}$; $m = x!$; $m = \prod_{k = 1}^{y} (a + b k)$ con $b \ge 1$; e $a \preceq b$, nel senso che ogni cifra binaria $1$ di $a$ è una cifra $1$ di $b$.
:::

::: proof
Binomio. Sia $u = 2^n + 1$. Allora $(u + 1)^n = \sum_i \binom{n}{i} u^i$ e ogni $\binom{n}{i} \le 2^n < u$, quindi $\binom{n}{k}$ è la cifra di posizione $k$ di $(u + 1)^n$ in base $u$. Quindi $m = \binom{n}{k}$ esattamente quando $u = 2^n + 1$, $(u + 1)^n = w u^{k + 1} + m u^k + v$, $v < u^k$ e $m < u$ per opportuni $u, v, w$. Questa relazione è diofantea esponenziale, quindi diofantea per il @thm:mrdp-exponential.

Fattoriale. Sia $r > (2x)^{x + 1}$. Allora
$$ \frac{r^x}{\binom{r}{x}} = \frac{x!}{\prod_{i < x} (1 - i / r)} \le \frac{x!}{1 - x^2 / r} = x! + \frac{x! \, x^2}{r - x^2} < x! + 1 , $$
usando $\prod_{i < x} (1 - i/r) \ge 1 - x^2 / r$ e $x! \, x^2 + x^2 < (2x)^{x + 1}$ per $x \ge 1$. Quindi $x! = \lfloor r^x / \binom{r}{x} \rfloor$, cioè $m \binom{r}{x} \le r^x < (m + 1) \binom{r}{x}$ con $r = (2x)^{x + 1} + 1$. Questo vale anche per $x = 0$.

Prodotto. Sia $M = b (a + b y)^y + 1$, quindi $\gcd(b, M) = 1$ ed esiste $q$ con $b q \equiv a \pmod M$. Allora
$$ b^y \, y! \binom{q + y}{y} = \prod_{k = 1}^{y} (b q + b k) \equiv \prod_{k = 1}^{y} (a + b k) \pmod M , $$
e il prodotto è minore di $M$. Quindi è il resto di $b^y y! \binom{q + y}{y}$ modulo $M$, una condizione diofantea per le prime due parti.

Cifre coperte. Questa $a \preceq b$ non è la formula $x \preceq y$ del Capitolo 9, che dice $x \le y$. Il teorema di Lucas dice che $\binom{b}{a} \equiv \prod_i \binom{b_i}{a_i} \pmod 2$, dove $a_i$ e $b_i$ sono le cifre binarie [@lucas1878]. Si deduce da $(1 + X)^b \equiv \prod_i (1 + X^{2^i})^{b_i} \pmod 2$, poiché $(1 + X)^2 \equiv 1 + X^2$. Il fattore $\binom{0}{1}$ è $0$ e gli altri sono $1$, quindi $a \preceq b$ esattamente quando $\binom{b}{a}$ è dispari, cioè $\binom{b}{a} = 2w + 1$ per un certo $w$.
:::

Il pacchetto Go confronta le tre formule con il calcolo diretto per $n \le 20$, $x \le 12$ e $a, b, y \le 6$, e confronta $a \preceq b$ con il controllo bit per bit per $a, b \le 64$.

::: check chk:mrdp-exponential
1. Nel Passo 1, quale equazione impone $j \equiv k \pmod{4y}$, e quale impone $x_j \equiv x_i \pmod u$?
2. Vale $5 \preceq 13$? Calcola $\binom{13}{5} \bmod 2$.
3. Perché il trucco del binomio richiede $u > 2^n$?
:::
