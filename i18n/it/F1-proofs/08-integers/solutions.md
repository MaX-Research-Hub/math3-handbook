---
title: Soluzioni
source: content/F1-proofs/08-integers/solutions.md
source_hash: "fe6054c3"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:div-integers
1. Per i numeri naturali la regola 5 non vale: non esiste un numero naturale $-1$. Per i numeri razionali la regola 8 non vale: l'insieme dei razionali positivi non ha un elemento minimo.
2. $(a + b)^2 = (a + b)a + (a + b)b$ per la regola 3 (con la regola 1 per portare il fattore a sinistra). Ancora per le regole 1 e 3 si ottiene $a^2 + ba + ab + b^2$. La regola 1 dà $ba = ab$, e la regola 2 ci permette di raggruppare $ab + ab$. Infine $ab + ab = ab \cdot 1 + ab \cdot 1 = ab(1 + 1) = 2ab$ per le regole 4 e 3.
3. $(b + d) - (a + c) = (b - a) + (d - c)$ per le regole 1, 2 e 5. Sia $b - a$ sia $d - c$ sono positivi oppure uguali a 0. Se entrambi sono positivi, la somma è positiva per la regola 6. Se uno di essi è 0, la somma è l'altro. Quindi la somma è positiva oppure 0, il che significa $a + c \leq b + d$.
:::

::: answer chk:div-divides
1. Sì, poiché $20 = (-4)(-5)$. No, poiché $-4 = 20k$ richiederebbe $0 < \lvert k \rvert < 1$. Sì, poiché $0 = 0 \cdot 0$.
2. 18: 1, 2, 3, 6, 9, 18. 30: 1, 2, 3, 5, 6, 10, 15, 30. In comune: 1, 2, 3, 6.
3. Se $b = ak$, allora $b^2 = a^2 k^2$.
4. $a = 2$, $b = 1$, $c = 1$.
:::

::: answer chk:div-division
1. $100 = 14 \cdot 7 + 2$, quindi $q = 14$ e $r = 2$. $-100 = (-15) \cdot 7 + 5$, quindi $q = -15$ e $r = 5$.
2. La scelta $q = -\lvert a \rvert$ rende $a - qb = a + \lvert a \rvert b$, e questo è almeno $a + \lvert a \rvert \geq 0$. Per $a = -7$ e $b = 5$: $q = -7$ dà $-7 + 35 = 28 \geq 0$, quindi $28 \in S$.
3. Se $n \bmod 2 = 0$, allora $n = 2k$ e $n(n + 1) = 2k(n + 1)$. Se $n \bmod 2 = 1$, allora $n + 1 = 2k + 2 = 2(k + 1)$, e $n(n + 1) = 2n(k + 1)$. In entrambi i casi il prodotto è un multiplo di 2.
:::

::: answer chk:div-gcd
1. I divisori di 36 sono 1, 2, 3, 4, 6, 9, 12, 18, 36, e il più grande che divide 84 è 12. Con l'algoritmo: $84 = 2 \cdot 36 + 12$ e $36 = 3 \cdot 12 + 0$, quindi il MCD è 12.
2. $13 = 0 \cdot 21 + 13$, quindi il primo passo trasforma $(13, 21)$ in $(21, 13)$. Scambia i numeri, e costa una divisione in più.
3. Otto su $(55, 34)$: i resti sono 21, 13, 8, 5, 3, 2, 1, 0. Tre su $(55, 33)$: i resti sono 22, 11, 0.
4. $n + 1 = 1 \cdot n + 1$, quindi $\gcd(n + 1, n) = \gcd(n, 1) = 1$ per il @lem:gcd-step.
:::

::: answer chk:div-bezout
1. Le divisioni sono $21 = 13 + 8$, $13 = 8 + 5$, $8 = 5 + 3$, $5 = 3 + 2$ e $3 = 2 + 1$. L'algoritmo esteso dà $x = 5$ e $y = -8$: $105 - 104 = 1$.
2. $\gcd(6, 15) = 3$. Poiché $3 \mid 9$, la prima ha soluzione, per esempio $x = -6$, $y = 3$. Poiché $3 \nmid 10$, la seconda non ne ha (@prop:div-linear-solvable).
3. $\gcd(21, 6) = 3$, quindi $\operatorname{lcm}(21, 6) = 126 / 3 = 42$.
4. Sia $d$ un divisore comune di $a$ e $a + b$. Allora $d \mid (a + b) - a = b$, quindi $d$ è un divisore comune di $a$ e $b$, e $d \mid 1$. Quindi $\gcd(a, a + b) = 1$.
:::

::: answer chk:div-bases
1. $45 = (101101)_2 = (140)_5$.
2. $(2101)_3$: $2 \to 2 \cdot 3 + 1 = 7 \to 7 \cdot 3 + 0 = 21 \to 21 \cdot 3 + 1 = 64$. $(777)_8$: $7 \to 63 \to 511$.
3. $2^{20} = (1 0 \dots 0)_2$ con venti zeri, quindi 21 cifre. $2^{20} = 4^{10}$, quindi 11 cifre in base 4.
:::

## Esercizi

::: solution exr:div-gcd-by-hand
1. $84 = 60 + 24$, $60 = 2 \cdot 24 + 12$, $24 = 2 \cdot 12$. Quindi il MCD è 12, e $84 \cdot (-2) + 60 \cdot 3 = -168 + 180 = 12$.
2. $1001 = 4 \cdot 221 + 117$, $221 = 117 + 104$, $117 = 104 + 13$, $104 = 8 \cdot 13$. Quindi il MCD è 13, e $1001 \cdot 2 + 221 \cdot (-9) = 2002 - 1989 = 13$.
3. Tutti i quozienti tranne l'ultimo sono 1, e i resti seguono i numeri di Fibonacci 144, 89, 55, ..., 1, 0. L'algoritmo esegue 12 divisioni, il MCD è 1, e $377 \cdot 89 - 233 \cdot 144 = 33553 - 33552 = 1$.
:::

::: solution exr:div-division-practice
1. $47 = 7 \cdot 6 + 5$; $-47 = (-8) \cdot 6 + 1$; $0 = 0 \cdot 6 + 0$; $6 = 0 \cdot 47 + 6$.
2. Applica il @thm:division-algorithm a $a$ e $\lvert b \rvert = -b > 0$: esistono unici $q'$ e $r$ con $a = q' (-b) + r$ e $0 \leq r < \lvert b \rvert$. Poni $q = -q'$. Allora $a = qb + r$. Se anche $a = q_1 b + r_1$ con $0 \leq r_1 < \lvert b \rvert$, allora $a = (-q_1)(-b) + r_1$, e l'unicità nel teorema dà $-q_1 = q'$ e $r_1 = r$. Per $a = 47$ e $b = -6$: $47 = (-7)(-6) + 5$, quindi $q = -7$ e $r = 5$.
:::

::: solution exr:div-true-false
1. Vero. Se $b = ak$, allora $bc = a(kc)$.
2. Falso: $2 \mid 1 + 1$, ma $2 \nmid 1$.
3. Vero. Se $b = ak$ e $d = cl$, allora $bd = (ac)(kl)$.
4. Falso: $4 \mid 12$ e $6 \mid 12$, ma $24 \nmid 12$. Confronta il @cor:div-coprime-product, che richiede $\gcd(a, b) = 1$.
5. Falso: $a = 5$ e $b = 0$ danno $25 \mid 0$, e $a = 2$, $b = -2$ danno $4 \mid 4$. È vero per $a$ e $b$ positivi, per il punto 4 della @prop:divides-rules e la @prop:int-order-rules.
:::

::: solution exr:div-bases-convert
1. $100 = (1100100)_2 = (400)_5 = (64)_{16}$.
2. $(2101)_3 = 64$, $(777)_8 = 511$, $(BEEF)_{16} = 11 \cdot 4096 + 14 \cdot 256 + 14 \cdot 16 + 15 = 48879$.
3. $(1011)_2 + (111)_2 = (10010)_2$. In base 10: $11 + 7 = 18 = 16 + 2$.
:::

::: solution exr:int-order-proofs
1. $c - a = (c - b) + (b - a)$, una somma di due interi positivi, quindi è positiva per la regola 6.
2. $(b + c) - (a + c) = b - a$, che è positivo.
4. $b - a$ è positivo, e $-c$ è positivo per la regola 7. Per la regola 6 il loro prodotto $(b - a)(-c) = ac - bc$ è positivo, quindi $bc < ac$.
:::

::: solution exr:div-gcd-scaling
1. Siano $d = \gcd(a, b)$ ed $e = \gcd(ka, kb)$. Il numero $kd$ divide $ka$ e $kb$, quindi $kd \leq e$. Per il @thm:bezout, $d = ax + by$, quindi $kd = (ka)x + (kb)y$. Poiché $e$ divide $ka$ e $kb$, divide $kd$, quindi $e \leq kd$ per il punto 4 della @prop:divides-rules. Quindi $e = kd$.
2. Scrivi $a = d a'$ e $b = d b'$. Il punto 1 con $k = d$ dà $d = \gcd(a, b) = d \gcd(a', b')$, quindi $\gcd(a', b') = 1$.
3. $4200 = 600 \cdot 7$ e $3600 = 600 \cdot 6$, quindi il MCD è $600 \gcd(7, 6) = 600$.
:::

::: solution exr:div-fibonacci-coprime
1. Per $n = 1$: $\gcd(F_2, F_1) = \gcd(1, 1) = 1$. Passo induttivo: $F_{n+2} = 1 \cdot F_{n+1} + F_n$, quindi $\gcd(F_{n+2}, F_{n+1}) = \gcd(F_{n+1}, F_n) = 1$ per il @lem:gcd-step e l'ipotesi induttiva.
2. Per $n = 1$ la coppia è $(2, 1)$, e $2 = 2 \cdot 1 + 0$ è una divisione. Sia $n \geq 2$. Allora $0 < F_n < F_{n+1}$, quindi la prima divisione è $F_{n+2} = 1 \cdot F_{n+1} + F_n$, e lascia la coppia $(F_{n+1}, F_n)$. Per l'ipotesi induttiva con $n - 1$, questa coppia richiede $n - 1$ divisioni in più. Il totale è $n$.
:::

::: solution exr:div-remainders
1. Scrivi $n = 2k + 1$. Allora $n^2 = 4k(k + 1) + 1$. Uno tra $k$ e $k + 1$ è pari, quindi $8 \mid 4k(k + 1)$.
2. $n^3 - n = (n - 1)n(n + 1)$. Uno tra due interi consecutivi è pari, quindi 2 divide il prodotto. Per l'algoritmo della divisione $n = 3q + r$ con $r \in \{0, 1, 2\}$, e allora 3 divide $n$, $n - 1$ oppure $n + 1$. Quindi 3 divide il prodotto. Poiché $\gcd(2, 3) = 1$, il @cor:div-coprime-product dà $6 \mid n^3 - n$.
3. Con $n = 8q + r$, il resto di $n^2$ è quello di $r^2$, e $r^2$ per $r = 0, \dots, 7$ dà i resti 0, 1, 4, 1, 0, 1, 4, 1. Una somma di tre numeri scelti da $\{0, 1, 4\}$ è uno tra 0, 1, 2, 3, 4, 5, 6, 8, 9 oppure 12. Dividendo per 8 lasciano i resti 0, 1, 2, 3, 4, 5, 6, 0, 1 e 4. Il resto 7 non appare mai.
:::

::: solution exr:div-gcd-sum
Se $d \mid a$ e $d \mid b$, allora $d \mid b + ka$. Se $d \mid a$ e $d \mid b + ka$, allora $d \mid (b + ka) - ka = b$. Quindi le due coppie hanno gli stessi divisori comuni, e lo stesso MCD. Allora $\gcd(n, 2n + 1) = \gcd(n, 1) = 1$, e $\gcd(2n + 1, 3n + 1) = \gcd(2n + 1, n) = \gcd(1, n) = 1$.
:::

::: solution exr:div-lean-division
```lean
theorem div_alg (a b : ℤ) (hb : 0 < b) :
    ∃ q r : ℤ, a = q * b + r ∧ 0 ≤ r ∧ r < b := by
  refine ⟨a / b, a % b, ?_, ?_, ?_⟩
  · have h := Int.mul_ediv_add_emod a b
    linear_combination -h
  · exact Int.emod_nonneg a hb.ne'
  · exact Int.emod_lt_of_pos a hb
```

Il primo obiettivo è $a = (a / b) b + a \bmod b$. Differisce da `h` solo per l'ordine di un prodotto e per i membri scambiati, e `linear_combination -h` verifica che la differenza tra le due equazioni sia 0 con le regole degli anelli. Il secondo obiettivo richiede $b \neq 0$, che `hb.ne'` fornisce.
:::

::: solution exr:div-steps-compute
1. Il numero massimo aumenta di uno in corrispondenza di $a = 2, 3, 5, 8, 13, 21, 34, 55, 89$, e raggiunge 9 per $a \leq 100$, come nella @fig:gcd-steps-cost.
2. Circa 3.5 per $N = 100$, 5.4 per $N = 1000$ e 7.3 per $N = 10000$. La media cresce di circa 1.9 per ogni fattore 10, quindi cresce come una costante per $\log N$.
3. Un buon $b$ si trova vicino a $a / \varphi$, dove $\varphi = (1 + \sqrt{5})/2$, perché allora i quozienti sono 1 per molti passi. Una ricerca vicino a $b = 618033988749894848$ trova $b = 618033988749894611$ con 67 divisioni. La @prop:div-euclid-halving dà al massimo circa $2 \log_2 10^{18} \approx 120$, e il teorema di Lamé (@exr:div-lame) a $5 \cdot 18 = 90$. La coppia di numeri di Fibonacci $(F_{87}, F_{86})$, entrambi inferiori a $10^{18}$, richiede 85 divisioni.
:::

::: hint exr:div-lame
1. Per $n = 1$: $b \geq 1 = F_2$ e $a > b$, quindi $a \geq 2 = F_3$. Per il passo induttivo, la prima divisione $a = qb + r$ lascia la coppia $(b, r)$, che richiede $n - 1$ divisioni. Quindi $b \geq F_{n+1}$ e $r \geq F_n$, e $a \geq b + r$ poiché $q \geq 1$.
2. Se $b$ ha $k$ cifre, allora $F_{n+1} \leq b < 10^k$. Applica $F_{m+5} > 10 F_m$ ripetutamente, partendo da $F_7 = 13 > 10$, per dimostrare che $F_{5k+2} > 10^k$. Quindi $n + 1 < 5k + 2$.
:::

::: hint exr:div-all-solutions
1. Se $(x, y)$ è una soluzione, allora $a(x - x_0) = -b(y - y_0)$. Dividi per $d$, e usa il fatto che $\gcd(a/d, b/d) = 1$ con il @lem:div-coprime-divides per ottenere $(b/d) \mid x - x_0$.
2. Per $3x + 5y = 1$: $x = 2 + 5t$, $y = -1 - 3t$. Per il secondo, moltiplica $252 \cdot 4 - 198 \cdot 5 = 18$ per 2.
3. Una soluzione è $x = 8$, $y = 4$. Quella generale è $x = 8 + 11t$, $y = 4 - 7t$, e solo $t = 0$ dà $x, y \geq 0$.
:::

::: hint exr:div-gcd-of-powers
1. $2^m - 1 = 2^r (2^{qn} - 1) + (2^r - 1)$, e $2^n - 1$ divide $2^{qn} - 1 = (2^n)^q - 1$ per la somma geometrica della @prop:finite-geometric-sum.
2. Per il punto 1 e il @lem:gcd-step, che vale per ogni $q$ e $r$ con $a = qb + r$, $\gcd(2^m - 1, 2^n - 1) = \gcd(2^n - 1, 2^r - 1)$. Questi sono gli stessi passi dell'algoritmo di Euclide su $(m, n)$. Usa l'induzione forte su $n$.
3. $2^{12} - 1 = 4095$.
:::

::: hint exr:div-balanced-ternary
Ogni intero $n$ ha la forma $n = 3q + d$ con $d \in \{-1, 0, 1\}$, in modo unico. Dimostra l'esistenza per induzione forte su $\lvert n \rvert$, poiché $\lvert q \rvert < \lvert n \rvert$ quando $\lvert n \rvert \geq 2$. $10 = 9 + 1$ ha cifre $1, 0, 1$, e $-10$ ha cifre $-1, 0, -1$. Su una bilancia, una cifra 1 è un peso nell'altro piatto, e una cifra $-1$ è un peso nel piatto con l'oggetto. Con pesi di 1, 3, 9 e 27 grammi puoi pesare ogni numero intero di grammi da 1 a 40.
:::

::: hint exr:div-lean-gcd
```lean
theorem euclidGcd_eq_gcd (a b : ℕ) : euclidGcd a b = Nat.gcd a b := by
  induction a, b using euclidGcd.induct with
  | case1 a => simp [euclidGcd]
  | case2 a b hb ih =>
    rw [euclidGcd]
    simp only [hb, ↓reduceDIte]
    rw [ih, Nat.gcd_comm a b, Nat.gcd_rec b a, Nat.gcd_comm]
```

La riga `decreasing_by` dimostra che l'algoritmo termina: il secondo numero diminuisce a ogni chiamata, che è la prima metà del @thm:euclid-algorithm.
:::

::: hint exr:div-frobenius
1. Supponi $ab - a - b = ax + by$ con $x, y \geq 0$. Allora $ab = a(x + 1) + b(y + 1)$. Quindi $a \mid b(y + 1)$, e il @lem:div-coprime-divides dà $a \mid y + 1$, quindi $y + 1 \geq a$. Allo stesso modo $x + 1 \geq b$. Allora $ab \geq ab + ab$, che è falso.
2. Scegli la soluzione con $0 \leq x \leq b - 1$. Allora $by = n - ax > (ab - a - b) - a(b - 1) = -b$, quindi $y > -1$.
3. Per $0 \leq n \leq ab - a - b$, dimostra che esattamente uno tra $n$ e $ab - a - b - n$ è pagabile. Con l'@ex:ind-stamps, $a = 4$ e $b = 5$, i numeri non pagabili sono 1, 2, 3, 6, 7 e 11: sei di essi, e $3 \cdot 4 / 2 = 6$.
:::
