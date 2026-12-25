---
title: Esercizi
source: content/F1-proofs/08-integers/exercises.md
source_hash: "bdf0d34c"
translator: agent
reviewed_by: ""
---

::: exercise exr:div-gcd-by-hand {level=1}
Per ciascuna coppia, calcola il MCD con l'@alg:euclid, poi trova interi $x$ e $y$ tali che $ax + by = \gcd(a, b)$ con l'algoritmo esteso. Controlla ogni risposta.

1. $a = 84$, $b = 60$.
2. $a = 1001$, $b = 221$.
3. $a = 377$, $b = 233$. (Questi sono numeri di Fibonacci; conta le divisioni.)
:::

::: exercise exr:div-division-practice {level=1}
1. Trova il quoziente e il resto della divisione di $a$ per $b$ per $(a, b) = (47, 6)$, $(-47, 6)$, $(0, 6)$ e $(6, 47)$.
2. Per $b < 0$, esistono, e sono unici, $q$ e $r$ tali che $a = qb + r$ e $0 \leq r < \lvert b \rvert$. Dimostralo a partire dal @thm:division-algorithm, e trova $q$ e $r$ per $a = 47$ e $b = -6$.
:::

::: exercise exr:div-true-false {level=1}
Vero o falso? Dimostra ogni enunciato vero a partire dalla @def:divides, e dai un controesempio per ogni enunciato falso.

1. Se $a \mid b$, allora $a \mid bc$ per ogni intero $c$.
2. Se $a \mid b + c$, allora $a \mid b$ oppure $a \mid c$.
3. Se $a \mid b$ e $c \mid d$, allora $ac \mid bd$.
4. Se $a \mid c$ e $b \mid c$, allora $ab \mid c$.
5. Se $a^2 \mid b^2$, allora $a \leq b$.
:::

::: exercise exr:div-bases-convert {level=1}
1. Scrivi 100 in base 2, base 5 e base 16.
2. Converti $(2101)_3$, $(777)_8$ e $(BEEF)_{16}$ in base 10.
3. Esegui la somma $(1011)_2 + (111)_2$ in base 2, cifra per cifra con i riporti, e verifica la somma in base 10.
:::

::: exercise exr:int-order-proofs {level=1}
Dimostra i punti 1, 2 e 4 della @prop:int-order-rules a partire dalle regole della @def:integers e della @def:int-order.
:::

::: exercise exr:div-gcd-scaling {level=2}
Siano $a$ e $b$ interi, non entrambi nulli, e sia $d = \gcd(a, b)$.

1. Dimostra che $\gcd(ka, kb) = k \gcd(a, b)$ per ogni intero $k \geq 1$. Usa il @thm:bezout e il @cor:div-divides-gcd.
2. Dimostra che $\gcd(a/d, b/d) = 1$.
3. Calcola $\gcd(4200, 3600)$ usando il punto 1, senza l'algoritmo di Euclide.
:::

::: exercise exr:div-fibonacci-coprime {level=2}
Siano $F_n$ i numeri di Fibonacci della @def:fibonacci.

1. Dimostra per induzione che $\gcd(F_{n+1}, F_n) = 1$ per ogni $n \geq 1$.
2. Dimostra che l'@alg:euclid esegue esattamente $n$ divisioni sulla coppia $(F_{n+2}, F_{n+1})$ per ogni $n \geq 1$.
:::

::: exercise exr:div-remainders {level=2}
1. Dimostra che il quadrato di ogni intero dispari lascia resto 1 nella divisione per 8.
2. Dimostra che $n^3 - n$ è divisibile per 6 per ogni intero $n$, per casi rispetto a $n \bmod 6$, oppure con un ragionamento più breve usando il @cor:div-coprime-product.
3. Dimostra che nessun intero della forma $8k + 7$ è somma di tre quadrati. (Trova prima i resti dei quadrati nella divisione per 8.)
:::

::: exercise exr:div-gcd-sum {level=2}
Dimostra che $\gcd(a, b) = \gcd(a, b + ka)$ per tutti gli interi $a$, $b$ e $k$. Poi calcola $\gcd(n, 2n + 1)$ e $\gcd(2n + 1, 3n + 1)$ per ogni intero $n \geq 1$.
:::

::: exercise exr:div-lean-division {level=2 lean=true}
In Lean il quoziente e il resto tra interi sono `a / b` e `a % b`. Mathlib dimostra `Int.mul_ediv_add_emod a b : b * (a / b) + a % b = a`, `Int.emod_nonneg a : b ≠ 0 → 0 ≤ a % b` e `Int.emod_lt_of_pos a : 0 < b → a % b < b`. Usa questi risultati per dimostrare l'esistenza nel @thm:division-algorithm:

```lean
theorem div_alg (a b : ℤ) (hb : 0 < b) :
    ∃ q r : ℤ, a = q * b + r ∧ 0 ≤ r ∧ r < b := by
  sorry
```

Dai i testimoni con `refine ⟨a / b, a % b, ?_, ?_, ?_⟩`, e chiudi il primo obiettivo con `linear_combination`.
:::

::: exercise exr:div-steps-compute {level=2 compute=true}
Usa la funzione Go `GCD` della @sec:gcd, che restituisce anche il numero di divisioni.

1. Per ogni $n \leq 100$, trova il numero massimo di divisioni sulle coppie $a > b \geq 1$ con $a \leq n$, e verifica che esso cresca esattamente nei numeri di Fibonacci, come nella @fig:gcd-steps-cost.
2. Trova il numero medio di divisioni su tutte le coppie $1 \leq b < a \leq N$ per $N = 100$, 1000 e 10000. Come cresce al variare di $N$?
3. Per $a = 10^{18}$, trova un $b < a$ per cui l'algoritmo esegua più divisioni che puoi, e confronta con la stima della @prop:div-euclid-halving.
:::

::: exercise exr:div-lame {level=3}
Questo esercizio dimostra il teorema di Lamé. Siano $F_n$ i numeri di Fibonacci.

1. Supponiamo che l'@alg:euclid esegua $n \geq 1$ divisioni su una coppia $a > b \geq 1$. Dimostra per induzione su $n$ che $b \geq F_{n+1}$ e $a \geq F_{n+2}$.
2. Usa $F_{n+5} > 10 F_n$ per $n \geq 2$ per mostrare che il numero di divisioni è al massimo cinque volte il numero di cifre decimali di $b$.
:::

::: exercise exr:div-all-solutions {level=3}
Siano $a$ e $b$ interi, non entrambi nulli, sia $d = \gcd(a, b)$, e sia $(x_0, y_0)$ una soluzione intera di $ax + by = c$.

1. Dimostra che le soluzioni intere sono esattamente le coppie $x = x_0 + (b/d) t$, $y = y_0 - (a/d) t$ con $t \in \mathbb{Z}$. Usa l'@exr:div-gcd-scaling e il @lem:div-coprime-divides.
2. Trova tutte le soluzioni intere di $3x + 5y = 1$ e di $252x + 198y = 36$.
3. Trova tutte le soluzioni con $x, y \geq 0$ di $7x + 11y = 100$.
:::

::: exercise exr:div-gcd-of-powers {level=3}
1. Dimostra che se $m = qn + r$, allora $2^m - 1 = (2^n - 1) \cdot s + (2^r - 1)$ per un intero $s$.
2. Deduci che $\gcd(2^m - 1, 2^n - 1) = 2^{\gcd(m, n)} - 1$ per $m, n \geq 1$, seguendo l'algoritmo di Euclide sugli esponenti.
3. Calcola $\gcd(2^{36} - 1, 2^{24} - 1)$.
:::

::: exercise exr:div-balanced-ternary {level=3}
Dimostra che ogni intero $n$, inclusi i negativi, può essere scritto in modo unico nella forma $n = \sum_{i=0}^{k} d_i 3^i$ con $d_i \in \{-1, 0, 1\}$ e $d_k \neq 0$ quando $n \neq 0$. Usa l'algoritmo della divisione con resti $-1, 0, 1$ al posto di $0, 1, 2$. Scrivi 10 e $-10$ in questa forma. Che cosa ci dicono queste rappresentazioni sul pesare oggetti con pesi di 1, 3, 9 e 27 grammi su una bilancia a due piatti?
:::

::: exercise exr:div-lean-gcd {level=3 lean=true}
Ecco l'algoritmo di Euclide in Lean, con la dimostrazione che termina: il secondo argomento diminuisce a ogni chiamata.

```lean
def euclidGcd (a b : ℕ) : ℕ :=
  if h : b = 0 then a else euclidGcd b (a % b)
termination_by b
decreasing_by exact Nat.mod_lt a (Nat.pos_of_ne_zero h)

#eval euclidGcd 252 198   -- 18

theorem euclidGcd_eq_gcd (a b : ℕ) : euclidGcd a b = Nat.gcd a b := by
  sorry
```

Dimostra il teorema per induzione seguendo la definizione, `induction a, b using euclidGcd.induct`. Nel secondo caso usa `Nat.gcd_rec`, la forma del @lem:gcd-step in Mathlib, e `Nat.gcd_comm`. Quale parte del @thm:euclid-algorithm dimostra la riga `decreasing_by`?
:::

::: exercise exr:div-frobenius {level=4 source=ramirezalfonsin2005}
Siano $a$ e $b$ interi coprimi con $a, b \geq 2$. Un numero naturale $n$ è pagabile se $n = ax + by$ con $x$ e $y$ numeri naturali, come con francobolli da $a$ e $b$ centesimi nell'@ex:ind-stamps.

1. Dimostra che $ab - a - b$ non è pagabile.
2. Dimostra che ogni $n > ab - a - b$ è pagabile. Parti da una soluzione intera di $ax + by = n$, e usa l'@exr:div-all-solutions per portare $x$ nell'intervallo $0 \leq x < b$.
3. Dimostra che esattamente $(a - 1)(b - 1)/2$ numeri naturali non sono pagabili. Metti in coppia $n$ con $ab - a - b - n$.
:::

## Parliamone

- Le regole della @def:integers valgono anche per i razionali. Che cosa non funziona con l'algoritmo della divisione e con il MCD in $\mathbb{Q}$?
- La dimostrazione del @thm:bezout mostra che $x$ e $y$ esistono, e l'algoritmo esteso le trova. Quale dimostrazione preferisci, e perché un matematico potrebbe volerle entrambe?
- Perché un computer memorizza i numeri in base 2 e non in base 10? Che cosa cambierebbe negli algoritmi di questo capitolo in base 10?
- La @prop:div-euclid-halving dà al massimo circa $2 \log_2 a$ divisioni, e il teorema di Lamé dà una stima migliore. Perché è importante che il costo cresca con il numero di cifre, non con la grandezza dei numeri?
