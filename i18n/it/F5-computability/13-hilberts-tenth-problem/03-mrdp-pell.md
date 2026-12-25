---
title: Le successioni di Pell
source: content/F5-computability/13-hilberts-tenth-problem/03-mrdp-pell.md
source_hash: "f0c1c0dc"
translator: agent
reviewed_by: ""
---

La strada che va dai polinomi all'elevamento a potenza passa attraverso una famiglia di equazioni, $x^2 - (a^2 - 1) y^2 = 1$. Le sue soluzioni crescono come potenze e i loro resti obbediscono a regole abbastanza precise da poter essere scritte come equazioni.

## Le successioni

Fissiamo $a \ge 2$ e sia $d = a^2 - 1$. Poiché $(a - 1)^2 < d < a^2$, $d$ non è un quadrato, quindi $\sqrt{d}$ è irrazionale e $r + s \sqrt{d}$ con $r, s$ interi determina $r$ e $s$.

::: definition def:mrdp-pell-sequence (Successione di Pell)
Per $a \ge 2$ e $n \ge 0$, i numeri naturali $x_n(a)$ e $y_n(a)$ sono definiti da
$$ x_n(a) + y_n(a) \sqrt{d} = (a + \sqrt{d})^n , \qquad d = a^2 - 1 . $$
:::

::: lean def:mrdp-pell-sequence
:::

Queste sono le **successioni di Pell** di $a$. Scriviamo $x_n$ e $y_n$ quando $a$ è fisso. Allora $x_0 = 1$, $y_0 = 0$, $x_1 = a$ e $y_1 = 1$. Per $a = 2$ le coppie sono $(1, 0)$, $(2, 1)$, $(7, 4)$, $(26, 15)$, $(97, 56)$.

L'applicazione $r + s \sqrt{d} \mapsto r - s \sqrt{d}$ rispetta somme e prodotti, quindi $x_n - y_n \sqrt{d} = (a - \sqrt{d})^n$. Moltiplicando le due uguaglianze si ottiene $x_n^2 - d y_n^2 = (a^2 - d)^n = 1$. Poiché $(a + \sqrt{d})^{-1} = a - \sqrt{d}$, confrontare $(a + \sqrt{d})^{m \pm n}$ con il prodotto delle potenze dà le formule di addizione
$$ x_{m \pm n} = x_m x_n \pm d \, y_m y_n , \qquad y_{m \pm n} = x_n y_m \pm x_m y_n , $$
con $n \le m$ per il segno meno. Sommando le formule per $m + 1$ e $m - 1$ si ottengono le ricorrenze
$$ x_{m + 1} = 2a \, x_m - x_{m - 1} , \qquad y_{m + 1} = 2a \, y_m - y_{m - 1} . $$
Dalla formula di addizione $y_{m + 1} = x_m + a y_m > y_m$, quindi $y_n$ cresce e $y_n \ge n$, e analogamente $x_n$ cresce. La ricorrenza dà allora $(2a - 1) y_m \le y_{m + 1} \le 2a \, y_m$, quindi $(2a - 1)^n \le y_{n + 1} \le (2a)^n$ (@fig:mrdp-growth). Un divisore comune di $x_n$ e $y_n$ divide $x_n^2 - d y_n^2 = 1$, quindi $\gcd(x_n, y_n) = 1$.

::: figure fig:mrdp-growth {fig=f5-mrdp-growth width=0.9}
$y_n(a)$ per $a = 2, 4, 10$ e $1 \le n \le 12$, su scala logaritmica. Ogni successione sta tra le rette $(2a - 1)^{n - 1}$ e $(2a)^{n - 1}$, quindi la pendenza rivela $a$.
:::

::: theorem thm:mrdp-pell-solutions (Tutte le soluzioni)
Sia $a \ge 2$. Le soluzioni $(x, y) \in \mathbb{N}^2$ di $x^2 - (a^2 - 1) y^2 = 1$ sono esattamente le coppie $(x_n(a), y_n(a))$ con $n \ge 0$.
:::

::: proof
Le coppie sono soluzioni. Per il viceversa usiamo l'induzione forte su $y$, con l'ipotesi che ogni soluzione con seconda componente minore di $y$ è una qualche $(x_m, y_m)$. Sia $(x, y)$ una soluzione. Se $y = 0$, allora $x = 1 = x_0$. Se $y \ge 1$, sia
$$ x' + y' \sqrt{d} = (x + y \sqrt{d})(a - \sqrt{d}) , \quad \text{cioè} \quad x' = a x - d y , \; y' = a y - x . $$
Allora $x'^2 - d y'^2 = 1$ per la stessa regola di prima. Abbiamo $y' < y$, poiché $(a - 1)^2 y^2 < 1 + d y^2 = x^2$ dato che $(a - 1)^2 < d$. Abbiamo $y' \ge 0$, poiché $x^2 = 1 + d y^2 \le a^2 y^2$ dato che $y \ge 1$. E $x' > 0$, poiché $d^2 y^2 < a^2 (1 + d y^2) = a^2 x^2$ dato che $d < a^2$. Per l'invariante, $(x', y') = (x_m, y_m)$ per un certo $m$, e $x + y \sqrt{d} = (x_m + y_m \sqrt{d})(a + \sqrt{d})$ dà $(x, y) = (x_{m + 1}, y_{m + 1})$.
:::

::: lean thm:mrdp-pell-solutions
:::

La @fig:mrdp-pell mostra i passi per $a = 2$.

::: figure fig:mrdp-pell {fig=f5-mrdp-pell width=0.9}
L'iperbole $x^2 - 3 y^2 = 1$ con le sue soluzioni $(1, 0)$, $(2, 1)$, $(7, 4)$, $(26, 15)$ in $\mathbb{N}^2$. Ogni freccia moltiplica $x + y \sqrt{3}$ per l'unità $2 + \sqrt{3}$, che manda $(x, y)$ in $(2x + 3y, x + 2y)$.
:::

## Congruenze

::: proposition prop:mrdp-congruences (Congruenze delle successioni di Pell)
Sia $a \ge 2$ e $n, t \ge 0$.

1. $y_n \equiv n \pmod{a - 1}$ e $y_n \equiv n \pmod 2$.
2. Se $b \ge 2$ e $a \equiv b \pmod c$, allora $x_n(a) \equiv x_n(b)$ e $y_n(a) \equiv y_n(b) \pmod c$.
3. Se $1 \le m \le a$, allora $x_n - y_n (a - m) \equiv m^n \pmod{2am - m^2 - 1}$.
4. Se $n \ge 1$, allora $y_n \mid y_t$ esattamente quando $n \mid t$, e $y_n^2 \mid y_t$ implica $y_n \mid t$.
5. Se $n \ge 1$, allora $x_{2n + j} \equiv -x_j$ e $x_{4n + j} \equiv x_j \pmod{x_n}$ per ogni $j \ge 0$, e $x_{2n - j} \equiv -x_j$ e $x_{4n - j} \equiv x_j \pmod{x_n}$ per $0 \le j \le 2n$.
:::

::: proof
Per i punti da 1 a 3, entrambi i membri assumono gli stessi valori in $n = 0$ e $n = 1$, ed entrambi soddisfano $u_{n + 1} \equiv 2a \, u_n - u_{n - 1}$ rispetto al modulo indicato, quindi coincidono per induzione su $n$. Per il punto 1, $n + 1 = 2n - (n - 1)$ e $2a \equiv 2 \pmod{a - 1}$, mentre modulo $2$ entrambi i membri soddisfano $u_{n + 1} \equiv u_{n - 1}$. Per il punto 2, le ricorrenze per $a$ e per $b$ coincidono modulo $c$. Per il punto 3, i valori in $0$ e $1$ sono $1$ e $a - (a - m) = m$, e $m^{n + 1} = 2a \, m^n - m^{n - 1} + m^{n - 1} (m^2 - 2am + 1)$.

Per il punto 4, se $t = n l$ allora $y_n \mid y_{nl}$ per induzione su $l$, da $y_{n(l + 1)} = x_n y_{nl} + x_{nl} y_n$. Viceversa, sia $y_n \mid y_t$ e scriviamo $t = q n + r$ con $0 \le r < n$. Allora $y_t = x_r y_{qn} + x_{qn} y_r$, quindi $y_n \mid x_{qn} y_r$. Un primo che divide $y_n$ e $x_{qn}$ dividerebbe anche $y_{qn}$ e $x_{qn}$, quindi $y_n \mid y_r$. Poiché $y_r < y_n$, si ha $y_r = 0$ e $r = 0$. Per la seconda affermazione, sia $t = nl$ e sviluppiamo $(x_n + y_n \sqrt{d})^l$ con il teorema binomiale. I termini con $y_n^3$ o una potenza superiore scompaiono modulo $y_n^3$, quindi $y_{nl} \equiv l \, x_n^{l - 1} y_n \pmod{y_n^3}$. Ora $y_n^2 \mid y_{nl}$ dà $y_n \mid l \, x_n^{l - 1}$, quindi $y_n \mid l$ e $y_n \mid t$.

Per il punto 5, le formule di addizione danno $x_{2n} = 2 x_n^2 - 1 \equiv -1$ e $y_{2n} = 2 x_n y_n \equiv 0 \pmod{x_n}$. Quindi $x_{2n + j} = x_{2n} x_j + d \, y_{2n} y_j \equiv -x_j$ per ogni $j \ge 0$, e $x_{2n - j} = x_{2n} x_j - d \, y_{2n} y_j \equiv -x_j$ per $j \le 2n$. Usando ancora il segno più, $x_{4n \pm j} = x_{2n + (2n \pm j)} \equiv -x_{2n \pm j} \equiv x_j$.
:::

::: lean prop:mrdp-congruences
:::

Per il punto 5, $x_t \bmod x_n$ è periodico in $t$ con periodo $4n$. Per il punto 2, i resti modulo $c$ dipendono solo da $a \bmod c$ (@fig:mrdp-congruence).

::: figure fig:mrdp-congruence {fig=f5-mrdp-congruence width=1.0}
$x_n(3)$ e $x_n(8)$ modulo $5$ per $n \le 23$. Poiché $3 \equiv 8 \pmod 5$, le due righe coincidono, per il punto 2 della @prop:mrdp-congruences. Entrambe ripetono il blocco $1, 3, 2, 4, 2, 3$ di lunghezza $6$.
:::

L'ultimo fatto è il cuore del ragionamento di Matiyasevich. Permette di recuperare un indice da un resto, come mostra la @fig:mrdp-step-down per $a = 2$.

::: proposition prop:mrdp-step-down (Lemma di discesa)
Sia $n \ge 1$, $0 < i \le n$ e $0 \le j < 4n$. Se $x_i \equiv x_j \pmod{x_n}$, allora $j = i$ oppure $j = 4n - i$.
:::

::: proof
Per prima cosa, $2 x_{n - 1} < x_n$ tranne quando $a = 2$ e $n = 1$. Per $n \ge 2$ la ricorrenza dà $x_n \ge (2a - 1) x_{n - 1} \ge 3 x_{n - 1}$, e per $n = 1$, $x_0 = 1$ e $x_1 = a$. I resti di $x_0 < \cdots < x_{n - 1}$ stanno allora in $(0, x_n / 2)$, il resto di $x_n$ è $0$, e per il punto 5 della @prop:mrdp-congruences i resti di $x_{n + 1}, \dots, x_{2n}$ sono $x_n - x_{n - 1}, \dots, x_n - x_0$, in $(x_n / 2, x_n)$. Quindi $x_0, \dots, x_{2n}$ sono a due a due incongruenti modulo $x_n$. Per $a = 2$ e $n = 1$ i resti di $x_0, x_1, x_2$ sono $1, 0, 1$, e l'unica coincidenza è tra gli indici $0$ e $2$.

Se $j \le 2n$, questo dà $j = i$, poiché la condizione $0 < i \le n$ esclude quella coincidenza. Se $2n < j < 4n$, allora $x_j \equiv x_{4n - j}$ per il punto 5, con $0 < 4n - j < 2n$, quindi $4n - j = i$.
:::

::: lean prop:mrdp-step-down
:::

::: figure fig:mrdp-step-down {fig=f5-mrdp-step-down width=1.0}
Il lemma di discesa per $a = 2$ e $n = 3$, con $x_3 = 26$. In alto: $j = 0, \dots, 11$. In basso: $x_j \bmod 26$. La riga è simmetrica, $x_j \equiv x_{12 - j}$ per $0 < j < 12$, e nessun altro resto si ripete, quindi $x_2 \equiv x_j$ solo per $j = 2$ e $j = 10$.
:::

## Verifica dei fatti

::: algorithm alg:mrdp-pell (Successioni di Pell e loro congruenze)
Ingressi: $a \ge 2$ e un limite $N$.

1. Poni $x_0 = 1$, $x_1 = a$, $y_0 = 0$, $y_1 = 1$, e calcola $x_k, y_k$ per $k \le N$ con le ricorrenze, in numeri grandi.
2. Verifica $x_k^2 - d y_k^2 = 1$, le formule di addizione, i limiti su $y_k$, e i punti 1, 3 e 4 della @prop:mrdp-congruences per tutti gli indici fino a $N$. Verifica il punto 5 e la @prop:mrdp-step-down modulo $x_m$ per ogni $m$ con $4m \le N$.
:::

`CheckPell` esegue le verifiche per ogni $a \le 20$ con $N = 50$ e non trova alcun errore, e `TestShift` verifica il punto 2.

::: check chk:mrdp-pell
1. Calcola $x_3(3)$ e $y_3(3)$, e verifica che soddisfano $x^2 - 8 y^2 = 1$.
2. Quanto vale $y_{10}(5) \bmod 4$?
3. Perché il lemma di discesa suppone $i > 0$?
:::
