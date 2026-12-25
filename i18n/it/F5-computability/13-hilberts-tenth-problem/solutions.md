---
title: Soluzioni
source: content/F5-computability/13-hilberts-tenth-problem/solutions.md
source_hash: "f93f096e"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:mrdp-problem
1. $a = 2x$ e $a = 3x + 1$.
2. $a \ne b$ esattamente quando $(a - b)^2 = x + 1$ per un certo $x$.
3. Con $x_1$ al posto di $x_1 + 2$, il valore $x_1 = 1$ darebbe $a = x_2 + 2$, ogni numero da $2$ in poi, primi inclusi.
:::

::: answer chk:mrdp-goal
1. No. $K$ è r.e., quindi diofanteo per il @thm:mrdp-mrdp, ma $\overline{K}$ non è r.e. (@prop:cenum-k-ce), quindi non è diofanteo per il @thm:mrdp-ce.
2. Senza di esso, i valori positivi di $1 - p^2$ sono solo $1$. Il fattore $a$ rende il valore uguale ad $a$ dove $p(a, x) = 0$.
3. Un metodo su $\mathbb{Z}$ darebbe un metodo su $\mathbb{N}$ tramite la sostituzione dei quattro quadrati della @sec:mrdp-problem, e su $\mathbb{N}$ non ce n'è nessuno.
:::

::: answer chk:mrdp-pell
1. $x_3(3) = 99$ e $y_3(3) = 35$, e $99^2 - 8 \cdot 35^2 = 9801 - 9800 = 1$.
2. Per la parte 1 con $a - 1 = 4$, $y_{10}(5) \equiv 10 \equiv 2 \pmod 4$.
3. Per $i = 0$ non funziona: con $a = 2$ e $n = 1$, $x_0 \equiv x_2 \pmod{x_1}$, e $2$ non è né $0$ né $4$.
:::

::: answer chk:mrdp-exponential
1. L'equazione (7), con $t \equiv j \pmod{4y}$ da $b \equiv 1 \pmod{4y}$ in (5). L'equazione (6), con $s \equiv x_j \pmod u$ da $b \equiv a \pmod u$ in (5).
2. Sì: $5 = 101_2$ e $13 = 1101_2$. Infatti $\binom{13}{5} = 1287$ è dispari.
3. Le cifre $\binom{n}{i}$ devono essere minori della base, altrimenti i riporti le mescolano, e possono arrivare fino a $2^n$.
:::

::: answer chk:mrdp-bounded
1. Ogni primo $p \le Q$ divide $Q! = t$, e nessun primo divide sia $t$ sia $1 + kt$.
2. $288 = 15 \cdot 19 + 3$.
3. Serve un $Q$ che superi $u$ e limiti $|P|$ su tutti i testimoni, così che i resti modulo ogni $p > Q$ siano testimoni $x_i \le u$. Senza $u$ non esiste un tale $Q$. Il @cor:mrdp-bounded elimina quindi il limite facendo di $u$ un'incognita.
:::

::: answer chk:mrdp-theorem
1. Il caso $\forall z < t \, \psi$, tramite il @cor:mrdp-bounded.
2. $L_1$ ha le cifre $1, 0, 0, 1, 0, 0, 1, 0$ e $M_1$ ha $1, 0, 0, 1, 0, 0, 0, 0$.
3. Un registro che nessuna istruzione modifica mantiene $0$ per tutta l'esecuzione, quindi $\mathrm{dec}(z, n + 1)$ salta sempre a $n + 1$.
:::

## Esercizi

::: solution exr:mrdp-odd-composites
$a = (2x + 3)(2y + 3)$: entrambi i fattori sono dispari e almeno $3$, e ogni composto dispari ammette una tale scomposizione.
:::

::: solution exr:mrdp-order
$x \le y$ è $\exists w \, (x + w = y)$. Allora $z = \max(x, y)$ è $(z = x \wedge y \le x) \vee (z = y \wedge x \le y)$, e il $\min$ è analogo con $\le$ invertito. Usa la @prop:mrdp-closure.
:::

::: solution exr:mrdp-descent
Il passo è $(x, y) \mapsto (2x - 3y, 2y - x)$. Dà $(26, 15)$, $(7, 4)$, $(2, 1)$, $(1, 0)$, quattro passi, quindi $(97, 56) = (x_4(2), y_4(2))$.
:::

::: solution exr:mrdp-coprime
Per $a, b \ge 1$, $\gcd(a, b) = 1$ esattamente quando $a x = b y + 1$ per opportuni $x, y \in \mathbb{N}$. Se $\gcd(a, b) = 1$, prendi $x \ge 1$ con $a x \equiv 1 \pmod b$. Viceversa un divisore comune divide $1$. Poiché $\gcd(a, 0) = a$, l'insieme è $\{ (a, b) : \exists x \, \exists y \, a x = b y + 1 \} \cup \{ (0, 1) \}$, e l'equazione copre $(1, 0)$.
:::

::: solution exr:mrdp-not-divides
$x \nmid y$ esattamente quando $x = 0$ e $y \ge 1$, oppure $y = q x + r$ con $1 \le r < x$. Entrambe le parti sono diofantee, con $r = s + 1$ e $r + w + 1 = x$, e anche la loro unione lo è.
:::

::: solution exr:mrdp-double
Con $m = n$, $x_{2n} = x_n^2 + d y_n^2 = 2 x_n^2 - 1$, poiché $d y_n^2 = x_n^2 - 1$, e $y_{2n} = 2 x_n y_n$. Quindi $x_6(2) = 2 \cdot 676 - 1 = 1351$ e $y_6(2) = 2 \cdot 26 \cdot 15 = 780$.
:::

::: solution exr:mrdp-mod-a
Induzione su $n$ con $x_{n + 1} = 2a x_n - x_{n - 1}$. Modulo $a - 1$, $2a \equiv 2$ e $x_0 = 1$, $x_1 = a \equiv 1$, e $2 - 1 = 1$. Modulo $a + 1$, $2a \equiv -2$ e $x_1 = a \equiv -1$, e $-2 (-1)^n - (-1)^{n - 1} = (-1)^{n + 1}$.
:::

::: solution exr:mrdp-power-two
$a$ non è una potenza di $2$ esattamente quando $a = 0$ oppure $a$ ha un fattore dispari almeno $3$. Quindi l'insieme è $\{ 0 \} \cup \{ (2x + 3)(y + 1) : x, y \in \mathbb{N} \}$, unione di due insiemi diofantei. Le potenze di $2$ sono $\{ a : \exists k \, a = 2^k \}$, diofantee per il @thm:mrdp-exponential e la @prop:mrdp-closure.
:::

::: solution exr:mrdp-primes-bounded
$p$ è primo esattamente quando $p \ge 2$ e $\forall k \le p \, (k \le 1 \vee k = p \vee k \nmid p)$. La relazione tra parentesi è diofantea per l'@exr:mrdp-not-divides e la @prop:mrdp-closure, quindi il @cor:mrdp-bounded con $y = p$ rende diofantea l'intera relazione.
:::

::: solution exr:mrdp-register-small
L'esecuzione è $(1; 0, 3)$, $(2; 0, 2)$, quindi $s = 1$. Serve $B/2 > 2$ e $B/2 > 3 + 1$, quindi $K = 4$ e $B = 16$. Allora $I = 17$, $R_1 = 3 + 2 \cdot 16 = 35$, $Z_1 = 17$, $L_1 = 1$, $L_2 = 16$, $M_1 = 1$ e $X_1 = 16$. La condizione (9) per $R_1$ diventa $35 + 16 = 51 \equiv 3 + 16 \cdot 35 = 563 \pmod{256}$, che vale. `TestRegisterSmall` verifica questi numeri.
:::

::: solution exr:mrdp-pell-units
Se $y \ge 1$, allora $x^2 = 1 + d y^2 \ge a^2$, quindi $x + y \sqrt{d} \ge \varepsilon$. Sia $\alpha = x + y \sqrt{d} \ge 1$, e scegli $n$ con $\varepsilon^n \le \alpha < \varepsilon^{n + 1}$. Allora $\beta = \alpha (a - \sqrt{d})^n = r + s \sqrt{d}$ con interi $r, s$, $r^2 - d s^2 = 1$ e $1 \le \beta < \varepsilon$. Il suo inverso $r - s \sqrt{d}$ appartiene a $(0, 1]$, quindi $r > 0$ e $s \ge 0$. Per la prima parte $(r, s) = (1, 0)$, quindi $\alpha = \varepsilon^n$.
:::

::: solution exr:mrdp-gcd-y
Se $m = 0$ oppure $n = 0$ l'affermazione è immediata, poiché $y_0 = 0$. Sia $g = \gcd(m, n)$. Per la parte 4 della @prop:mrdp-congruences, $y_g$ divide $y_m$ e $y_n$. Viceversa scrivi $u m = v n + g$ con $u, v \in \mathbb{N}$. Allora $y_{um} = x_g y_{vn} + x_{vn} y_g$. Un divisore comune $c$ di $y_m$ e $y_n$ divide $y_{um}$ e $y_{vn}$, quindi $x_{vn} y_g$. Poiché $\gcd(x_{vn}, y_{vn}) = 1$, $c \mid y_g$.
:::

::: solution exr:mrdp-infinitely-many
Dato $p(x_1, \dots, x_k)$, consideralo come polinomio in $x_1, \dots, x_k, z$ in cui $z$ non compare. Ha infiniti zeri in $\mathbb{N}^{k + 1}$ esattamente quando $p$ ha uno zero in $\mathbb{N}^k$. Quindi un algoritmo per il nuovo problema risolverebbe il problema di Hilbert, in contrasto con il @thm:mrdp-tenth.
:::

::: solution exr:mrdp-positive
$p(x_1, \dots, x_k) = 0$ ha una soluzione in $\mathbb{N}$ esattamente quando $p(x_1 - 1, \dots, x_k - 1) = 0$ ne ha una in interi positivi. Un algoritmo per gli interi positivi risolverebbe il problema su $\mathbb{N}$, in contrasto con il @thm:mrdp-tenth.
:::

::: solution exr:mrdp-matiyasevich1970
L'identità vale per $n = 0$, e il valore in $n + 1$ è $F_{n + 2} F_n - F_{n + 1}^2$, che è l'opposto del valore in $n$. Per le soluzioni usa l'induzione su $y$. Se $y \le 1$, sono $(0, 1)$ e $(1, 1)$. Se $y \ge 2$, allora $1 \le x < y$, e $y > 2x$ darebbe $y(y - x) - x^2 > x^2 \ge 1$. Quindi $(y - x, x)$ è una soluzione con $y - x \le x < y$, pari a $(F_n, F_{n + 1})$, e $(x, y) = (F_{n + 1}, F_{n + 2})$.

Con $Q = \left(\begin{smallmatrix} 1 & 1 \\ 1 & 0 \end{smallmatrix}\right)$, $Q^n = F_n Q + F_{n - 1} \mathrm{Id}$, quindi $Q^{nl} \equiv F_{n - 1}^l \mathrm{Id} + l F_{n - 1}^{l - 1} F_n Q \pmod{F_n^2}$ e $F_{nl} \equiv l F_{n - 1}^{l - 1} F_n$. Come nella parte 4 della @prop:mrdp-congruences, $F_n \mid F_m$ dà $m = nl$ per $n \ge 3$. Scrivi $m = qn + r$ con $0 \le r < n$. Se $q \ge 1$, la formula di addizione $F_{i + j} = F_i F_{j + 1} + F_{i - 1} F_j$ dà $F_m = F_{qn} F_{r + 1} + F_{qn - 1} F_r$. Qui $F_n \mid F_{qn}$, e $\gcd(F_{qn}, F_{qn - 1}) = 1$ per l'identità, quindi $F_n \mid F_r$. Questo vale anche per $q = 0$, e $F_r < F_n$ forza $r = 0$. Allora $F_n^2 \mid F_m$ dà $F_n \mid l F_{n - 1}^{l - 1}$, quindi $F_n \mid l$.
:::

::: solution exr:mrdp-davis1973
Se $p = rs$ con $1 < r < p$, allora $r \mid (p - 1)!$. Se $p$ è primo, nessun fattore di $(p - 1)!$ è divisibile per $p$. Quindi $p$ è primo esattamente quando $p \ge 2$, $m = (p - 1)!$ e $\gcd(m, p) = 1$, il che è diofanteo per la @prop:mrdp-binomial e l'@exr:mrdp-coprime. I primi gemelli sono i $p$ tali che $p$ e $p + 2$ sono primi, una congiunzione. Che questo insieme sia infinito è un enunciato $\forall n \, \exists p > n$, non una questione di risolubilità, e per l'@exr:mrdp-infinitely-many nessun metodo generale decide questioni di questo tipo.
:::

::: solution exr:mrdp-compute
1. `CheckPell` non trova alcun errore. Verifica l'equazione, i limiti, le formule di addizione e le parti 1, 3 e 4 della @prop:mrdp-congruences per ogni indice fino a $50$, e la parte 5 e la @prop:mrdp-step-down modulo $x_m$ per $m \le 12$.
2. `Check` passa per ogni ingresso pari, e $s = 3x/2 + 1$: ogni due decrementi richiedono tre passi, e l'ultimo test della riga 1 ne richiede uno.
3. La condizione (9) per $R_1$ fallisce, poiché le cifre non seguono più l'esecuzione.
:::

::: solution exr:mrdp-lean
```lean
import Mathlib.NumberTheory.PellMatiyasevic

example : (26 : ℤ) ^ 2 - 3 * 15 ^ 2 = 1 := by norm_num

example (n : ℕ) :
    Pell.xn (by norm_num : 1 < 2) n * Pell.xn (by norm_num : 1 < 2) n
      - 3 * Pell.yn (by norm_num : 1 < 2) n * Pell.yn (by norm_num : 1 < 2) n = 1 :=
  Pell.pell_eq (by norm_num : 1 < 2) n
```

In Mathlib, `Pell.pell_eq` afferma $x_n^2 - (a \cdot a - 1) y_n^2 = 1$ in $\mathbb{N}$, e per $a = 2$ il fattore $2 \cdot 2 - 1$ si riduce a $3$ per calcolo. Questa è l'identità della @def:mrdp-pell-sequence, e $(26, 15)$ è la coppia con $n = 3$.
:::
