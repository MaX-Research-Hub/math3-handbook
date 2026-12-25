---
title: Esercizi
source: content/F1-proofs/09-primes-congruences/exercises.md
source_hash: "8240a9fc"
translator: agent
reviewed_by: ""
---

::: exercise exr:pc-compute-mod {level=1}
1. Trova i resti di 1234 e di $-1234$ modulo 9 e modulo 11.
2. Trova tutti gli $x$ con $0 \leq x < 13$ e $5x \equiv 3 \pmod{13}$. Usa l'inverso di 5 modulo 13.
3. Dimostra che $6x \equiv 4 \pmod{9}$ non ha soluzione.
4. Calcola $2^{50} \bmod 7$ in due modi: con $2^3 \equiv 1$, e con l'@alg:modpow.
:::

::: exercise exr:pc-last-digits {level=1}
1. Trova la cifra delle unità di $7^{2026}$ e di $2^{2026}$.
2. Dimostra che $3^{100}$ termina con le due cifre 01. Lavora modulo 100, partendo da $3^{10} = 59049$.
3. $2^{2026} + 1$ è divisibile per 5? Per 3?
:::

::: exercise exr:pc-factor {level=1}
1. Trova le scomposizioni in primi di 2310, 4096 e 9999.
2. Usa la @prop:pc-divisors per contare i divisori positivi di ciascuno.
3. Trova $\gcd(2310, 9999)$ e $\operatorname{lcm}(2310, 9999)$ dalle scomposizioni, e verifica il massimo comun divisore con l'algoritmo di Euclide.
:::

::: exercise exr:pc-sieve-hand {level=1}
Applica a mano il crivello di Eratostene ai numeri da 100 a 150. Quali primi devi usare per cancellare, e perché bastano? Elenca i primi che trovi. Quali numeri dell'intervallo vengono cancellati per la prima volta da 11?
:::

::: exercise exr:pc-n5-n {level=2}
1. Dimostra che $n^5 \equiv n \pmod{2}$, $\pmod{3}$ e $\pmod{5}$ per ogni intero $n$.
2. Concludi che $30 \mid n^5 - n$ per ogni intero $n$.
3. Dimostra nello stesso modo che $42 \mid n^7 - n$.
:::

::: exercise exr:pc-4k3 {level=2}
1. Dimostra che un prodotto di numeri della forma $4k + 1$ ha la forma $4k + 1$.
2. Dimostra che esistono infiniti primi della forma $4k + 3$. Dati alcuni di questi primi $p_1, \dots, p_r$, considera $N = 4 p_1 \cdots p_r - 1$.
3. Perché la stessa idea non funziona per i primi della forma $4k + 1$?
:::

::: exercise exr:pc-div-tests {level=2}
Sia $n$ un numero con cifre decimali $d_k \dots d_1 d_0$.

1. Dimostra che $n \equiv d_k + \dots + d_1 + d_0 \pmod{3}$, ed enuncia un criterio di divisibilità per 3.
2. Dimostra che $n \equiv d_0 - d_1 + d_2 - \dots + (-1)^k d_k \pmod{11}$, ed enuncia un criterio di divisibilità per 11.
3. Applica i criteri a 918082. È divisibile per 3, per 9, per 11?
:::

::: exercise exr:pc-lean-euclid {level=2 lean=true}
Ecco la dimostrazione di Euclide del @thm:infinitely-many-primes in Lean, con due lacune. Per ogni $n$ trova un primo $p > n$, precisamente il più piccolo fattore primo `(n.factorial + 1).minFac` di $n! + 1$.

```lean
theorem exists_prime_gt (n : ℕ) : ∃ p, n < p ∧ p.Prime := by
  have hp : (n.factorial + 1).minFac.Prime := by
    sorry
  refine ⟨(n.factorial + 1).minFac, ?_, hp⟩
  by_contra h
  push_neg at h
  -- now h : (n.factorial + 1).minFac ≤ n
  sorry
```

1. Colma la prima lacuna con `Nat.minFac_prime : n ≠ 1 → n.minFac.Prime`. Ti serve $n! + 1 \neq 1$, che segue da `Nat.factorial_pos n` e `omega`.
2. Colma la seconda lacuna. Mathlib ha `Nat.Prime.dvd_factorial : p.Prime → (p ∣ n ! ↔ p ≤ n)`, `Nat.minFac_dvd n : n.minFac ∣ n` e `Nat.dvd_add_right : k ∣ m → (k ∣ m + n ↔ k ∣ n)`. Dimostra che il primo divide 1 e ricava una contraddizione da `hp.one_lt`.
3. Scrivi ogni passo della dimostrazione in Lean come frase della dimostrazione nella @sec:infinitely-many-primes.
:::

::: exercise exr:pc-rsa-compute {level=2 compute=true}
Usa il pacchetto Go della @sec:rsa con $p = 101$, $q = 113$ ed $e = 3$.

1. Trova $n$, $\varphi(n)$ e $d$.
2. Verifica che decifrando si torna sempre al messaggio di partenza per ogni messaggio $0 \leq m < n$.
3. Conta i messaggi con $m^e \bmod n = m$, che la cifratura non nasconde. Spiega perché 0, 1 e $n - 1$ sono sempre tra questi.
4. Prova con $e = 5$ usando gli stessi primi. Che cosa va storto, e perché?
:::

::: exercise exr:pc-sqrt-irrational {level=2}
1. Sia $p$ un primo. Dimostra che $\sqrt{p}$ è irrazionale, contando i fattori $p$ su entrambi i membri di $a^2 = p b^2$.
2. Dimostra che $\sqrt{n}$ è irrazionale per ogni numero naturale $n$ che non è un quadrato perfetto.
3. Dimostra che $\sqrt[3]{2}$ è irrazionale.
:::

::: exercise exr:pc-wilson {level=3}
Sia $p$ un primo. Dimostra il teorema di Wilson: $(p - 1)! \equiv -1 \pmod{p}$.

1. Verificalo per $p = 2, 3, 5, 7$.
2. Dimostra che $a^2 \equiv 1 \pmod{p}$ solo per $a \equiv 1$ e $a \equiv -1$.
3. Metti in coppia ciascuno tra $2, 3, \dots, p - 2$ con il suo inverso modulo $p$, e completa la dimostrazione.
4. Dimostra il viceversa: se $n \geq 2$ e $(n - 1)! \equiv -1 \pmod{n}$, allora $n$ è primo.
:::

::: exercise exr:pc-divisor-count {level=3}
Sia $n = p_1^{a_1} \cdots p_r^{a_r}$, e sia $\tau(n)$ il numero dei divisori positivi di $n$, e $\sigma(n)$ la loro somma.

1. Dimostra che $\tau(n) = (a_1 + 1) \cdots (a_r + 1)$.
2. Dimostra che $\tau(n)$ è dispari se e solo se $n$ è un quadrato perfetto. Dai una seconda dimostrazione che mette in coppia ogni divisore $d$ con $n / d$.
3. Dimostra che $\sigma(n) = \prod_i (1 + p_i + \dots + p_i^{a_i})$, e calcola $\sigma(28)$.
4. Trova il più piccolo $n$ con $\tau(n) = 12$.
:::

::: exercise exr:pc-necklace-proof {level=3}
Scrivi per intero la dimostrazione con le perline di $a^p \equiv a \pmod{p}$ della @sec:fermat-euler. Una fila è una lista $(c_0, \dots, c_{p-1})$ di colori, e la sua rotazione di $k$ è $(c_k, c_{k+1}, \dots, c_{k-1})$, con gli indici modulo $p$.

1. Dimostra che la relazione «una fila è una rotazione dell'altra» è una relazione di equivalenza.
2. Supponiamo che una rotazione di $k$ con $0 < k < p$ lasci invariata una fila. Dimostra che la rotazione di $1$ la lascia invariata anch'essa, quindi la fila usa un solo colore. Usa un inverso di $k$ modulo $p$.
3. Concludi che ogni classe di una fila con due o più colori contiene esattamente $p$ stringhe, e completa la dimostrazione.
4. Dove la dimostrazione usa che $p$ è primo? Trova una fila di 4 perline con sole 2 rotazioni.
:::

::: exercise exr:pc-lean-congr {level=3 lean=true}
Il libro definisce una sua congruenza e poi la collega a `Int.ModEq` di Mathlib, scritto `a ≡ b [ZMOD n]`:

```lean
def Congr (n a b : ℤ) : Prop := n ∣ b - a

theorem congr_iff_modEq (n a b : ℤ) : Congr n a b ↔ a ≡ b [ZMOD n] := by
  sorry

theorem Congr.add {n a b c d : ℤ} (h1 : Congr n a b) (h2 : Congr n c d) :
    Congr n (a + c) (b + d) := by
  sorry

theorem Congr.mul {n a b c d : ℤ} (h1 : Congr n a b) (h2 : Congr n c d) :
    Congr n (a * c) (b * d) := by
  sorry
```

1. Dimostra `congr_iff_modEq` con `Int.modEq_iff_dvd : a ≡ b [ZMOD n] ↔ n ∣ b - a`.
2. Dimostra `Congr.add`. Separa i testimoni con `obtain ⟨k, hk⟩ := h1`, e chiudi l'obiettivo con `linear_combination`.
3. Dimostra `Congr.mul` nello stesso modo. Quale testimone ti serve? Confronta con la dimostrazione della @prop:pc-congruence-arithmetic.
:::

::: exercise exr:pc-phi-formula {level=3}
1. Dimostra che $\varphi(n) = n \prod_{p \mid n} (1 - 1/p)$, dove il prodotto è esteso ai primi che dividono $n$.
2. Trova tutti gli $n$ con $\varphi(n) = 4$.
3. Dimostra che $\varphi(n)$ è pari per ogni $n \geq 3$.
4. Verifica che $\sum_{d \mid 12} \varphi(d) = 12$, dove $d$ varia tra i divisori positivi di 12. Spiega il risultato ordinando le frazioni $1/12, 2/12, \dots, 12/12$ secondo il denominatore dopo la riduzione ai minimi termini.
:::

::: exercise exr:pc-zagier {level=4 source=zagier1990}
Sia $p = 4k + 1$ un primo. Questo esercizio dimostra che $p = x^2 + y^2$ per alcuni numeri naturali $x$ e $y$, con un ragionamento di Zagier. Sia
$$ S = \{ (x, y, z) \in \mathbb{N}^3 : x, y, z \geq 1, \; x^2 + 4yz = p \} . $$

1. Dimostra che $S$ è finito.
2. Definisci $f$ su $S$ ponendo
$$ f(x, y, z) = \begin{cases} (x + 2z, \, z, \, y - x - z) & \text{se } x < y - z, \\ (2y - x, \, y, \, x - y + z) & \text{se } y - z < x < 2y, \\ (x - 2y, \, x - y + z, \, y) & \text{se } x > 2y. \end{cases} $$
Dimostra che i tre casi coprono $S$, che $f$ manda $S$ in $S$ e che $f(f(s)) = s$ per ogni $s \in S$.
3. Dimostra che $f$ ha esattamente un punto fisso, cioè $(1, 1, k)$.
4. Un'involuzione divide in coppie i punti che non fissa. Concludi che $S$ ha un numero dispari di elementi.
5. Usa l'involuzione $g(x, y, z) = (x, z, y)$ per trovare un punto con $y = z$ e completa la dimostrazione.
6. Trova il punto per $p = 13$ e per $p = 29$.
:::

## Parliamone

- Euclide dimostrò che i primi sono infiniti, ma non come trovare il successivo. Una dimostrazione che qualcosa esiste è meno utile di una dimostrazione che lo trova?
- Gli interi modulo $n$ hanno la loro addizione e la loro moltiplicazione. In che senso $\mathbb{Z}_7$ è simile a $\mathbb{Q}$, e in che senso $\mathbb{Z}_{10}$ ne è diverso?
- RSA è sicuro solo se la scomposizione è difficile, e nessuno lo ha dimostrato. Dobbiamo fidarci di un sistema che si basa su una convinzione? Che cosa cambierebbe se qualcuno trovasse un metodo veloce per scomporre?
- La teoria dei numeri è stata a lungo considerata la parte più pura della matematica, senza applicazioni. Oggi il teorema di Fermat gira in ogni telefono. Che cosa ti dice questo su quale matematica studiare?
