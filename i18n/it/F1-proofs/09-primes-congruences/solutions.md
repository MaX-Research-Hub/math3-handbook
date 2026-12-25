---
title: Soluzioni
source: content/F1-proofs/09-primes-congruences/solutions.md
source_hash: "62a95a01"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:pc-primes
1. $51 = 3 \cdot 17$ e $57 = 3 \cdot 19$ sono composti. 53 e 59 sono primi: nessuno tra 2, 3, 5 e 7 li divide, e $7^2 = 49 \leq 59 < 64 = 8^2$, quindi questi primi bastano (@prop:pc-trial-division).
2. Poiché $14^2 = 196 \leq 199 < 225 = 15^2$, devi provare i primi fino a 14: 2, 3, 5, 7, 11 e 13. Nessuno di essi divide 199, quindi 199 è primo.
3. $a = 4$ e $b = 5$. Il lemma di Euclide riguarda un divisore primo, e 10 non è primo.
4. Applica il @thm:euclid-lemma al prodotto $a \cdot a$: $p \mid a$ oppure $p \mid a$.
:::

::: answer chk:pc-infinite
1. $N = 2 \cdot 7 + 1 = 15 = 3 \cdot 5$. La dimostrazione dà i nuovi primi 3 e 5.
2. Un numero $N \geq 2$ ha un divisore primo. Il numero 1 non ne ha nessuno.
3. Con $n = 7$: i numeri da $7! + 2 = 5042$ a $7! + 7 = 5047$.
:::

::: answer chk:pc-fta
1. $1001 = 7 \cdot 11 \cdot 13$, $720 = 2^4 \cdot 3^2 \cdot 5$ e $2024 = 2^3 \cdot 11 \cdot 23$.
2. $(4 + 1)(2 + 1)(1 + 1) = 30$.
3. Il MCD è $2 \cdot 3^2 = 18$ e il mcm è $2^3 \cdot 3^4 \cdot 5 \cdot 7 = 22680$.
4. $k = 1$ significa che $n$ è primo, e lo stesso vale per $l = 1$. Un primo non può essere prodotto di due o più primi, perché un tale prodotto ha un divisore strettamente compreso tra 1 e sé stesso.
:::

::: answer chk:pc-congruences
1. Tutte e tre valgono: $39 - 4 = 35 = 5 \cdot 7$, $-3 - 11 = -14 = -2 \cdot 7$ e $100 - 1 = 99 = 9 \cdot 11$.
2. $2^3 = 8 \equiv 1 \pmod{7}$, quindi $2^{20} = (2^3)^6 \cdot 2^2 \equiv 4$. Il resto è 4.
3. $3^4 = 81 \equiv 1 \pmod{10}$ e $2026 = 4 \cdot 506 + 2$, quindi $3^{2026} \equiv 3^2 = 9$. La cifra delle unità è 9.
4. Se $n = 2k$, allora $n^2 = 4k^2 \equiv 0$. Se $n = 2k + 1$, allora $n^2 = 4(k^2 + k) + 1 \equiv 1 \pmod{4}$.
:::

::: answer chk:pc-fermat
1. $4 \cdot 7 = 28 = 3 \cdot 9 + 1$, quindi l'inverso è 7.
2. Le classi coprime con 12: 1, 5, 7 e 11. Ognuna è il proprio inverso: $5^2 = 25$, $7^2 = 49$ e $11^2 = 121$ sono tutti $\equiv 1 \pmod{12}$.
3. $5^{12} \equiv 1 \pmod{13}$ per il piccolo teorema di Fermat, e $100 = 8 \cdot 12 + 4$. Quindi $5^{100} \equiv 5^4 = 625 = 48 \cdot 13 + 1 \equiv 1$.
4. $\varphi(15) = 8$, contando 1, 2, 4, 7, 8, 11, 13 e 14.
:::

::: answer chk:pc-crt
1. I numeri $\equiv 2 \pmod{5}$ sono 2, 7, 12, 17 e così via. Il primo che è $\equiv 1 \pmod{4}$ è 17. Quindi $x \equiv 17 \pmod{20}$.
2. Le condizioni modulo 2, 3, 4 e 6 seguono da $x \equiv 1 \pmod{12}$, quindi il sistema è $x \equiv 1 \pmod{60}$ e $x \equiv 0 \pmod{7}$. Prova $61, 121, 181, 241, 301$: il primo multiplo di 7 è $301 = 43 \cdot 7$.
3. Tra i numeri da 1 a 100, 50 sono pari, 20 sono multipli di 5 e 10 lo sono entrambi. Quindi $50 + 20 - 10 = 60$ hanno un fattore in comune con 100, e $100 - 60 = 40$ sono coprimi con 100.
:::

::: answer chk:pc-rsa
1. $n = 55$ e $\varphi(n) = 4 \cdot 10 = 40$. Poiché $3 \cdot 27 = 81 = 2 \cdot 40 + 1$, $d = 27$. La cifratura dà $2^3 = 8$, e la decifratura dà $8^{27} \bmod 55 = 2$.
2. Bob ha bisogno di un inverso $d$ di $e$ modulo $\varphi(n)$, e per la @prop:inverse-mod-n esiste solo quando $\gcd(e, \varphi(n)) = 1$.
3. Il piccolo teorema di Fermat richiede $p \nmid m$, quindi il caso $p \mid m$ richiede un ragionamento separato. Esempio: $m = 61$.
:::

## Esercizi

::: solution exr:pc-compute-mod
1. $1234 \equiv 1 + 2 + 3 + 4 = 10 \equiv 1 \pmod{9}$, quindi $-1234 \equiv -1 \equiv 8$. Inoltre $1234 = 112 \cdot 11 + 2$, quindi $1234 \equiv 2$ e $-1234 \equiv 9 \pmod{11}$.
2. $5 \cdot 8 = 40 = 3 \cdot 13 + 1$, quindi 8 è l'inverso di 5. Moltiplica per 8: $x \equiv 24 \equiv 11$. L'unica soluzione è $x = 11$, e $5 \cdot 11 = 55 = 4 \cdot 13 + 3$.
3. Se $9 \mid 6x - 4$, allora $3 \mid 6x - 4$, e quindi $3 \mid 6x - (6x - 4) = 4$. Questo è falso.
4. $50 = 3 \cdot 16 + 2$, quindi $2^{50} \equiv 2^2 = 4$. Con i quadrati ripetuti: $2^2 \equiv 4$, $2^4 \equiv 2$, $2^8 \equiv 4$, $2^{16} \equiv 2$, $2^{32} \equiv 4$, e $50 = 32 + 16 + 2$ dà $2^{50} \equiv 4 \cdot 2 \cdot 4 = 32 \equiv 4$.
:::

::: solution exr:pc-last-digits
1. $7^4 \equiv 1 \pmod{10}$ e $2026 \equiv 2 \pmod{4}$, quindi $7^{2026} \equiv 7^2 \equiv 9$. Le potenze $2^1, 2^2, 2^3, 2^4, \dots$ terminano con $2, 4, 8, 6$, e poi si ripetono. Quindi $2^{2026}$ termina con 4.
2. $3^{10} = 59049 \equiv 49 \pmod{100}$, quindi $3^{20} \equiv 49^2 = 2401 \equiv 1$. Allora $3^{100} = (3^{20})^5 \equiv 1 \pmod{100}$.
3. Modulo 5, $2^{2026} \equiv 4$, quindi $2^{2026} + 1 \equiv 0$: sì. Modulo 3, $2 \equiv -1$, quindi $2^{2026} + 1 \equiv 1 + 1 = 2$: no.
:::

::: solution exr:pc-factor
1. $2310 = 2 \cdot 3 \cdot 5 \cdot 7 \cdot 11$, $4096 = 2^{12}$ e $9999 = 3^2 \cdot 11 \cdot 101$.
2. $2^5 = 32$, $13$ e $3 \cdot 2 \cdot 2 = 12$ divisori.
3. Il MCD è $3 \cdot 11 = 33$ e il mcm è $2 \cdot 3^2 \cdot 5 \cdot 7 \cdot 11 \cdot 101 = 699930$. Euclide: $9999 = 4 \cdot 2310 + 759$, $2310 = 3 \cdot 759 + 33$ e $759 = 23 \cdot 33$.
:::

::: solution exr:pc-sieve-hand
Poiché $13^2 = 169 > 150$, un numero composto fino a 150 ha un fattore primo minore o uguale a 11 (@prop:pc-trial-division). Quindi cancella i multipli di 2, 3, 5, 7 e 11. I primi sono 101, 103, 107, 109, 113, 127, 131, 137, 139 e 149. I multipli di 11 nell'intervallo sono 110, 121, 132 e 143. Di questi, 110 e 132 sono pari, quindi solo $121 = 11^2$ e $143 = 11 \cdot 13$ vengono cancellati per la prima volta da 11.
:::

::: solution exr:pc-n5-n
1. Modulo 2, $n \equiv 0$ oppure 1, ed entrambi soddisfano $n^5 = n$. Modulo 3, $n^3 \equiv n$ per Fermat nella forma $a^p \equiv a$, quindi $n^5 = n^3 n^2 \equiv n^3 \equiv n$. Modulo 5 è il piccolo teorema di Fermat.
2. Quindi 2, 3 e 5 dividono $n^5 - n$. Sono a due a due coprimi, quindi $30 \mid n^5 - n$ per il @cor:div-coprime-product, usato due volte.
3. Modulo 7 questo è Fermat. Modulo 3, $n^7 = (n^3)^2 n \equiv n^2 \cdot n = n^3 \equiv n$. Modulo 2, $n^7 \equiv n$ come nel punto 1. Poiché $42 = 2 \cdot 3 \cdot 7$, $42 \mid n^7 - n$.
:::

::: solution exr:pc-4k3
1. $(4a + 1)(4b + 1) = 4(4ab + a + b) + 1$. Per induzione questo si estende a un numero qualsiasi di fattori.
2. Siano $p_1, \dots, p_r$ primi della forma $4k + 3$ e sia $N = 4 p_1 \cdots p_r - 1$. Allora $N \equiv 3 \pmod{4}$, e $N$ è dispari, quindi ogni fattore primo di $N$ ha la forma $4k + 1$ oppure $4k + 3$. Non possono tutti avere la forma $4k + 1$, per il punto 1. Quindi qualche primo $q \equiv 3 \pmod{4}$ divide $N$. Se $q = p_i$, allora $q$ divide $4 p_1 \cdots p_r - N = 1$, il che è impossibile. Quindi $q$ è un nuovo primo della forma $4k + 3$. Parti dalla lista 3.
3. Un numero $4k + 1$ non necessariamente ha un fattore primo della forma $4k + 1$: per esempio $21 = 3 \cdot 7$. Quindi il ragionamento non trova un nuovo primo di quella forma.
:::

::: solution exr:pc-div-tests
1. $10 \equiv 1 \pmod{3}$, quindi $10^i \equiv 1$, e $n = \sum d_i 10^i \equiv \sum d_i$. Quindi $3 \mid n$ se e solo se 3 divide la somma delle cifre.
2. $10 \equiv -1 \pmod{11}$, quindi $10^i \equiv (-1)^i$, e $n \equiv \sum (-1)^i d_i$. Quindi $11 \mid n$ se e solo se 11 divide la somma alternata delle cifre, a partire dall'ultima cifra.
3. La somma delle cifre è 28, che è $\equiv 1 \pmod{3}$ e $\pmod{9}$, quindi 918082 non è divisibile né per 3 né per 9. La somma alternata è $2 - 8 + 0 - 8 + 1 - 9 = -22$, quindi 11 la divide. Infatti $918082 = 11 \cdot 83462$.
:::

::: solution exr:pc-lean-euclid
```lean
theorem exists_prime_gt (n : ℕ) : ∃ p, n < p ∧ p.Prime := by
  have hp : (n.factorial + 1).minFac.Prime :=
    Nat.minFac_prime (by have := Nat.factorial_pos n; omega)
  refine ⟨(n.factorial + 1).minFac, ?_, hp⟩
  by_contra h
  push_neg at h
  have h1 : (n.factorial + 1).minFac ∣ n.factorial := (hp.dvd_factorial).mpr h
  have h2 := Nat.minFac_dvd (n.factorial + 1)
  have h3 := (Nat.dvd_add_right h1).mp h2
  exact hp.one_lt.ne' (Nat.dvd_one.mp h3)
```

In parole: sia $p$ il fattore primo minore di $n! + 1$, che è primo perché $n! + 1 \neq 1$. Supponiamo che $p \leq n$. Allora $p \mid n!$ (`h1`). Inoltre $p \mid n! + 1$ (`h2`), quindi $p \mid 1$ (`h3`). Allora $p = 1$, ma un primo è maggiore di 1.
:::

::: solution exr:pc-rsa-compute
1. $n = 11413$, $\varphi(n) = 100 \cdot 112 = 11200$, e $d = 7467$, poiché $3 \cdot 7467 = 22401 = 2 \cdot 11200 + 1$.
2. Il ciclo su tutti gli $m < 11413$ non trova nessun errore, come promette la @prop:pc-rsa-correct.
3. Questi messaggi sono 9: 0, 1, 1920, 4746, 4747, 6666, 6667, 9493 e 11412. Sempre $0^e = 0$ e $1^e = 1$. Poiché $e$ è dispari, $(n - 1)^e \equiv (-1)^e = -1 \equiv n - 1$.
4. $\gcd(5, 11200) = 5$, quindi 5 non ha inverso modulo 11200, e `NewKey` restituisce un errore. La cifratura con $e = 5$ manda anche messaggi diversi allo stesso $c$, quindi nessun $d$ potrebbe annullarla.
:::

::: solution exr:pc-sqrt-irrational
1. Se $\sqrt{p} = a/b$, allora $a^2 = p b^2$. L'esponente di $p$ in $a^2$ è pari, e in $p b^2$ è dispari. Questo contraddice il @thm:fundamental-theorem-arithmetic.
2. Se $n$ non è un quadrato perfetto, allora qualche primo $p$ ha esponente dispari in $n$. In $a^2 = n b^2$, l'esponente di $p$ è pari a sinistra e dispari a destra.
3. In $a^3 = 2 b^3$, l'esponente di 2 è un multiplo di 3 a sinistra, e 1 più di un multiplo di 3 a destra.
:::

::: hint exr:pc-wilson
Per il punto 2, $p \mid a^2 - 1 = (a - 1)(a + 1)$, e si applica il lemma di Euclide. Per il punto 3, i numeri $2, \dots, p - 2$ si dispongono in coppie $\{a, a^{-1}\}$ con $a \neq a^{-1}$, e ogni coppia ha prodotto $\equiv 1$. Ciò che resta è $1 \cdot (p - 1) \equiv -1$. Per il punto 4, se $n = ab$ con $1 < a < n$, allora $a \mid (n - 1)!$, quindi $a \nmid (n-1)! + 1$.
:::

::: hint exr:pc-divisor-count
Usa la @prop:pc-divisors: un divisore è una scelta di ogni esponente $b_i$ tra $0, \dots, a_i$. Per il punto 2, il prodotto $(a_1 + 1) \cdots (a_r + 1)$ è dispari esattamente quando ogni $a_i$ è pari. La corrispondenza $d \leftrightarrow n/d$ ha un punto fisso solo quando $d^2 = n$. Per il punto 3, sviluppa il prodotto: ogni termine è un divisore. $\sigma(28) = 56$, e il più piccolo $n$ con $\tau(n) = 12$ è 60.
:::

::: hint exr:pc-necklace-proof
Per il punto 2, una rotazione di $k$ seguita da un'altra rotazione di $k$ è una rotazione di $2k$. Se $kx \equiv 1 \pmod{p}$, allora la rotazione di $kx$ è la rotazione di 1. Per il punto 4, prova la fila con colori $A, B, A, B$.
:::

::: hint exr:pc-lean-congr
`congr_iff_modEq` è `Int.modEq_iff_dvd.symm`. Per `Congr.add`, usa il testimone `k + l` e `linear_combination hk + hl`. Per `Congr.mul`, scrivi $bd - ac = c(b - a) + b(d - c)$. Questo suggerisce il testimone `c * k + b * l` e `linear_combination c * hk + b * hl`.
:::

::: hint exr:pc-phi-formula
Per il punto 1, usa la @prop:pc-phi-multiplicative e $\varphi(p^k) = p^k (1 - 1/p)$. Per il punto 2, ogni primo $p \mid n$ dà un fattore $p - 1$ di $\varphi(n)$, quindi $p \in \{2, 3, 5\}$. Le risposte sono 5, 8, 10 e 12. Per il punto 3, un fattore $p - 1$ con $p$ dispari è pari, e $\varphi(2^k) = 2^{k-1}$. Per il punto 4, le frazioni con denominatore $d$ ridotte ai minimi termini sono $a/d$ con $\gcd(a, d) = 1$.
:::

::: hint exr:pc-zagier
Per il punto 2, i casi $x = y - z$ e $x = 2y$ non possono verificarsi: darebbero $p = (y + z)^2$ oppure $p = 4y(y + z)$. Per il punto 3, un punto fisso si trova nel caso centrale con $x = y$, quindi $p = x(x + 4z)$, e $x = 1$. Per il punto 5, $g$ è anch'essa un'involuzione di $S$, e un'involuzione di un insieme con un numero dispari di elementi ha un punto fisso. Allora $p = x^2 + (2y)^2$. Per $p = 13$ ottieni $9 + 4$, e per $p = 29$ ottieni $25 + 4$.
:::
