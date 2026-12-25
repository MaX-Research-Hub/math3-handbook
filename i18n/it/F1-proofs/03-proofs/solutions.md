---
title: Soluzioni
source: content/F1-proofs/03-proofs/solutions.md
source_hash: "e1745b4e"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:pf-what
1. Nessuna riga la nomina, ma ogni riga la usa: ogni legge che citiamo vale per tutti i numeri reali, quindi vale per $a$ e $b$. Per i numeri interi la stessa dimostrazione funziona, perché le stesse leggi valgono per gli interi.
2. No. Si controllano tre coppie, mentre l'enunciato riguarda infinite coppie. Le verifiche suggeriscono una congettura, non sono una dimostrazione.
3. L'ipotesi è «il triangolo ha un angolo retto». La tesi è «i suoi altri due angoli hanno per somma $90°$».
:::

::: answer chk:pf-direct
1. $-11 = 2 \cdot (-6) + 1$, quindi il testimone è $k = -6$. $100 = 2 \cdot 50$, quindi il testimone è $k = 50$.
2. Sia $m = 2k$ e $n = 2l + 1$ con $k$ e $l$ interi. Allora $m + n = 2(k + l) + 1$, e $k + l$ è un intero, quindi $m + n$ è dispari.
3. L'ultimo passo: il testimone $k + l + 1$ deve essere un intero, perché la @def:even richiede un intero $k$. Con un testimone non intero, il passo non dimostrerebbe nulla, come mostra il controesempio $\frac12$.
:::

::: answer chk:pf-contrapositive
1. Il contronominale è «se $n$ è pari, allora $n^2$ è pari». Dimostrazione: se $n = 2k$, allora $n^2 = 2(2k^2)$.
2. Il contronominale è «se $m$ è pari oppure $n$ è pari, allora $mn$ è pari». Dimostrazione per casi: se $m = 2k$, allora $mn = 2(kn)$; se $n = 2l$, allora $mn = 2(ml)$.
3. Il secondo enunciato è il viceversa del primo, non il suo contronominale, quindi la dimostrazione del primo non lo dimostra. Il secondo enunciato è vero, ma richiede una sua dimostrazione: se $n + 1 = 2k + 1$, allora $n = 2k$.
:::

::: answer chk:pf-contradiction
1. Supponiamo che $r$ sia il più piccolo numero razionale positivo. Allora $\frac{r}{2}$ è razionale e positivo, e $\frac{r}{2} < r$. Questo contraddice la scelta di $r$.
2. Nell'ultimo passo: «$p$ e $q$ sono entrambi pari» è una contraddizione solo perché abbiamo scelto $p$ e $q$ non entrambi pari.
3. Da $p^2 = 4q^2$ segue che $p$ è pari, $p = 2k$, e poi $4k^2 = 4q^2$, quindi $q^2 = k^2$. Questo non mostra che $q$ è pari, quindi non c'è contraddizione. Infatti $\sqrt4 = 2 = \frac21$ è razionale.
:::

::: answer chk:pf-cases
1. Se $n = 2k$, allora $n^2 + n + 1 = 2(2k^2 + k) + 1$. Se $n = 2k + 1$, allora $n^2 + n + 1 = 4k^2 + 6k + 3 = 2(2k^2 + 3k + 1) + 1$. In entrambi i casi il numero è dispari.
2. Due casi. Se $x \ge 0$, allora $|x| = x \ge x$. Se $x < 0$, allora $|x| = -x > 0 > x$. Ogni numero reale rientra in uno dei due casi.
3. No. $4444447 = 4 \cdot 1111111 + 3$ ha la forma $4j + 3$ e finisce con la cifra 7. Ognuno dei due fatti mostra che non è un quadrato.
:::

::: answer chk:pf-counterexamples
1. $a = 1$ e $b = -1$: allora $a^2 = b^2 = 1$, ma $a \ne b$.
2. No: 4 non è primo, quindi non soddisfa l'ipotesi. Il numero 2 è un controesempio: è primo e pari.
3. Sì. È un enunciato con «esiste», quindi basta un solo testimone per dimostrarlo: $n = 40$ dà $1681 = 41 \cdot 41$.
:::

::: answer chk:pf-lean
1. Il contesto è `m n k l : ℤ`, `hk : m = 2 * k + 1` e `hl : n = 2 * l + 1`. L'obiettivo è `⊢ Even (m + n)`.
2. L'ultima riga diventa `exact ⟨k - l, by omega⟩`, perché $m - n = 2k - 2l = (k - l) + (k - l)$.
3. Il teorema `Odd.mul` ha due ipotesi, una per ogni fattore del prodotto. Per `n * n` entrambe sono `Odd n`.
:::

## Esercizi

::: solution exr:pf-parity-facts
1. Sia $m = 2k$. Allora $mn = 2(kn)$, e $kn$ è un intero.
2. Sia $m = 2k$ e $n = 2l + 1$. Allora $m + n = 2(k + l) + 1$.
3. Sia $n = 2k + 1$. Allora $n + 1 = 2(k + 1)$.
4. Sia $m = 2k + 1$ e $n = 2l + 1$. Allora $m - n = 2(k - l)$.
5. Sia $n = 2k$. Allora $-n = 2(-k)$.
:::

::: solution exr:pf-odd-square
Sia $n = 2k + 1$. Allora $n^2 = 4k^2 + 4k + 1 = 2(2k^2 + 2k) + 1$, che è dispari.

Per la seconda parte, $n^2 + 3n = n(n + 3)$. Con $n = 2k + 1$ si ha $n + 3 = 2(k + 2)$, quindi $n(n + 3) = 2(2k + 1)(k + 2)$ è pari.
:::

::: solution exr:sum-of-two-evens
Su carta: siano $m = 2a$ e $n = 2b$ con $a$ e $b$ interi. Allora $m + n = 2(a + b)$ è pari. In Lean:

```lean
example : ∀ m n : ℤ, Even m → Even n → Even (m + n) := by
  intro m n hm hn
  rcases hm with ⟨r, hr⟩
  rcases hn with ⟨s, hs⟩
  exact ⟨r + s, by omega⟩
```

Qui `hr : m = r + r` e `hs : n = s + s`, e `omega` dimostra che $m + n = (r + s) + (r + s)$.
:::

::: solution exr:pf-write-contrapositive
1. Contronominale: se $n$ è pari, allora $n^2$ è pari. È la forma più facile. Dimostrazione: se $n = 2k$, allora $n^2 = 2(2k^2)$.
2. Contronominale: se $n$ è pari, allora $3n + 1$ è dispari. È la forma più facile. Dimostrazione: se $n = 2k$, allora $3n + 1 = 2(3k) + 1$.
3. Contronominale: se $x \ge 0$, allora $x^2 + x \ge 0$. È la forma più facile. Dimostrazione: $x^2 \ge 0$ e $x \ge 0$, quindi la somma è almeno 0.
:::

::: solution exr:pf-find-counterexamples
1. $n = 3$: $2^3 + 1 = 9 = 3 \cdot 3$. (I valori per $n = 0, 1, 2$ sono 2, 3 e 5, che sono primi.)
2. $a = 4$ e $b = 2$: 4 divide $b^2 = 4$, ma 4 non divide 2.
3. $x = \frac12$: allora $\frac1x = 2 > \frac12$.
4. $4$: gli unici modi di scrivere 4 come somma di due interi positivi sono $1 + 3$ e $2 + 2$. Il numero 1 non è primo, e $2 + 2$ usa due volte lo stesso primo.
:::

::: solution exr:pf-lean-change-line
1. Cambia l'enunciato in `Even (m - n)` e l'ultima riga in `exact ⟨k - l, by omega⟩`.
2. Cambia l'enunciato in `Even (m + n + 4)` e l'ultima riga in `exact ⟨k + l + 3, by omega⟩`, poiché $m + n + 4 = 2k + 2l + 6 = 2(k + l + 3)$.
:::

::: solution exr:pf-sqrt-three
Prima il lemma, per contronominale: se $n$ non è multiplo di 3, allora $n^2$ non è multiplo di 3. La divisione con resto dà $n = 3k + 1$ oppure $n = 3k + 2$. Nel primo caso $n^2 = 3(3k^2 + 2k) + 1$. Nel secondo caso $n^2 = 9k^2 + 12k + 4 = 3(3k^2 + 4k + 1) + 1$. Un numero $3i + 1$ non è un multiplo $3j$ di 3: altrimenti $3(j - i) = 1$ e $j - i = \frac13$.

Ora supponi che $x = \frac{p}{q}$ e $x^2 = 3$. Semplifica i fattori 3, in modo che $p$ e $q$ non siano entrambi multipli di 3. Allora $p^2 = 3q^2$, quindi 3 divide $p^2$, e per il lemma $p = 3k$. Allora $9k^2 = 3q^2$, quindi $q^2 = 3k^2$, e per il lemma 3 divide $q$. Entrambi sono multipli di 3, il che è una contraddizione.
:::

::: solution exr:pf-sqrt-six
Supponiamo che $x = \frac{p}{q}$ con $p$ e $q$ non entrambi pari, e $x^2 = 6$. Allora $p^2 = 6q^2 = 2(3q^2)$ è pari, quindi $p$ è pari per la @prop:square-even-iff. Scrivi $p = 2k$. Allora $4k^2 = 6q^2$, quindi $2k^2 = 3q^2$. Quindi $3q^2$ è pari. Se $q$ fosse dispari, allora $q^2$ sarebbe dispari e $3q^2$ sarebbe dispari, per la @prop:pf-odd-product. Quindi $q$ è pari. Sia $p$ che $q$ sono pari, una contraddizione.
:::

::: solution exr:pf-two-and-three
Siano $a$ e $b$ interi positivi. Allora $2^a = 2 \cdot 2^{a-1}$ è pari. Il numero $3^b$ è un prodotto di $b$ fattori uguali a 3, e ogni fattore è dispari. Per la @prop:pf-odd-product, usata più volte, $3^b$ è dispari. Per la @prop:even-or-odd nessun intero è sia pari sia dispari, quindi $2^a \ne 3^b$.

La condizione «positivo» è importante: per $a = b = 0$ entrambi i membri valgono 1.
:::

::: solution exr:pf-squares-mod-three
Tre casi, con la divisione con resto per 3. Se $n = 3k$, allora $n^2 = 3(3k^2)$. Se $n = 3k + 1$, allora $n^2 = 3(3k^2 + 2k) + 1$. Se $n = 3k + 2$, allora $n^2 = 3(3k^2 + 4k + 1) + 1$.

Ora supponi che $3j + 2 = n^2$. Allora $3j + 2 = 3i$ oppure $3j + 2 = 3i + 1$ per un intero $i$. Quindi $3(i - j) = 2$ oppure $3(i - j) = 1$. Nessuna delle due cose è possibile, poiché $i - j$ sarebbe $\frac23$ oppure $\frac13$.
:::

::: solution exr:pf-fourth-powers
Come nell'@ex:pf-last-digit, l'ultima cifra di $m^2$ dipende solo dall'ultima cifra di $m$. Per lo stesso esempio, l'ultima cifra di $n^2$ è 0, 1, 4, 5, 6 oppure 9. Ora $n^4 = (n^2)^2$, quindi la sua cifra ultima è l'ultima cifra di $0^2$, $1^2$, $4^2$, $5^2$, $6^2$ oppure $9^2$. Questi sono 0, 1, 16, 25, 36 e 81, con ultime cifre 0, 1, 6, 5, 6 e 1. Quindi $n^4$ finisce con 0, 1, 5 oppure 6.
:::

::: solution exr:pf-find-the-error
1. La dimostrazione usa una sola lettera $k$ per entrambi i numeri, quindi tratta solo il caso $m = n$ (@pit:pf-same-letter). L'affermazione è falsa: $3 \cdot 5 = 15$ non è un quadrato.
2. La dimostrazione prova il viceversa, «se $n$ è multiplo di 4, allora $n^2$ è multiplo di 4». L'affermazione è falsa: $n = 2$ dà $n^2 = 4$.
3. La dimostrazione controlla solo quattro esempi. L'affermazione è vera. Dimostrazione per casi: se $n \le 0$, allora $n^2 \ge 0 \ge n$. Se $n \ge 1$, allora $n^2 = n \cdot n \ge n \cdot 1 = n$.
:::

::: solution exr:pf-lean-parity
```lean
example (n : ℤ) (h : Odd n) : Odd (n + 2) := by
  rcases h with ⟨k, hk⟩
  exact ⟨k + 1, by omega⟩

example (n : ℤ) (h : Even n) : Even (n * n) := by
  rcases h with ⟨k, hk⟩
  exact ⟨k * n, by rw [hk]; ring⟩

example (n : ℤ) : Odd (2 * n + 7) := by
  exact ⟨n + 3, by ring⟩
```

Nella seconda dimostrazione, `hk : n = k + k`, e l'obiettivo è $n \cdot n = kn + kn$. Dopo `rw [hk]` entrambi i membri sono polinomi in $k$, e `ring` verifica che sono uguali.
:::

::: hint exr:pf-sqrt2-plus-sqrt3
Supponiamo che $r = \sqrt2 + \sqrt3$ sia razionale. Eleva al quadrato: $r^2 = 5 + 2\sqrt6$. Ricava $\sqrt6$ e dimostra che è razionale. Poi usa la soluzione dell'@exr:pf-sqrt-six.
:::

::: hint exr:pf-four-consecutive
Per $n = 1, 2, 3$ ottieni $25$, $121$ e $361$, i quadrati di 5, 11 e 19. Moltiplica i fattori esterni e quelli interni: $n(n + 3) = n^2 + 3n$ e $(n + 1)(n + 2) = n^2 + 3n + 2$. Poni $t = n^2 + 3n + 1$. Allora il prodotto è $(t - 1)(t + 1) = t^2 - 1$.
:::

::: hint exr:pf-sum-of-two-squares
Per l'@ex:pf-squares-mod-four ogni quadrato è $4j$ oppure $4j + 1$. Somma due numeri di questo tipo, in tutti i casi. La somma ha la forma $4j$, $4j + 1$ oppure $4j + 2$. Poi dimostra, come nella @prop:even-or-odd, che un intero di una di queste forme non è anche della forma $4i + 3$.
:::

::: hint exr:pf-primes-six
Dividi $p$ per 6: $p = 6k + r$ con $r$ da 0 a 5. Dimostra che $r = 0, 2, 4$ rendono $p$ pari e $r = 3$ rende $p$ multiplo di 3. Il viceversa è falso: prova con $6 \cdot 4 + 1$.
:::

::: hint exr:pf-irrational-power
Usa due casi. Se $\sqrt2^{\sqrt2}$ è razionale, prendi $a = b = \sqrt2$. Se è irrazionale, prendi $a = \sqrt2^{\sqrt2}$ e $b = \sqrt2$, e calcola $a^b$ con la regola $(x^y)^z = x^{yz}$. Questa dimostrazione è di Dov Jarden (1953) [@jarden1953]. Un teorema molto più difficile mostra che $\sqrt2^{\sqrt2}$ è irrazionale, ma la dimostrazione qui sopra non ha bisogno di saperlo.
:::
