---
title: Esercizi
source: content/G5-algebraic-topology/10-cup-products/exercises.md
source_hash: "27129d5e"
translator: agent
reviewed_by: ""
---

::: exercise exr:cup-torus-table {level=1}
Prendi il complesso Delta del toro della @prop:cup-torus.

1. Calcola le nove cocatene $x^* \smile y^*$ per $x, y \in \{ a, b, c \}$.
2. Ricava da queste i prodotti dell'@eq:cup-torus per bilinearità.
3. Dimostra che $c^* \smile c^*$ è $0$ benché $c^*$ non sia un cociclo.
:::

::: exercise exr:cup-s2xs2 {level=1}
Sia $u$ un generatore di $H^2(S^2)$, e siano $x = u \times 1$ e $y = 1 \times u$ in $H^*(S^2 \times S^2)$.

1. Usa il @thm:cup-kunneth per trovare una base di ogni gruppo, e dimostra che $x^2 = y^2 = 0$ e $x y = y x = u \times u$.
2. Dimostra che $(x + y)^2 = 2 \, u \times u$.
3. Dimostra che $S^2 \times S^2$ e $S^2 \vee S^2 \vee S^4$ hanno gli stessi gruppi ma non sono omotopicamente equivalenti.
:::

::: exercise exr:cup-odd-square {level=1}
Siano $p$ e $q$ dispari, e siano $a \in H^p(X)$ e $b \in H^q(X)$.

1. Dimostra che $(a + b)^2 = a^2 + b^2$ e $(a b)^2 = - a^2 b^2$.
2. Dimostra che $2 a^k = 0$ per ogni $k \ge 2$, usando $2 a^2 = 0$ dalla Sezione 10.2.
3. Dimostra che $\alpha \smile \alpha = 0$ per ogni $\alpha \in H^1(T^n)$, usando che $H^2(T^n)$ è libero oppure usando la @prop:cup-tn.
:::

::: exercise exr:cup-h0 {level=1}
Sia $X$ connesso per archi.

1. Dimostra che $H^0(X; R) \cong R$, generato dalla classe $1$ della cocatena costante.
2. Dimostra che $r \smile a = r a$ per $r \in R = H^0(X; R)$ e per ogni classe $a$.
3. Ora $X$ abbia due componenti per archi $X_1$ e $X_2$, e sia $e_i \in H^0(X)$ la classe che vale $1$ su $X_i$ e $0$ sull'altra componente. Dimostra che $e_1 + e_2 = 1$, $e_i^2 = e_i$ e $e_1 e_2 = 0$.
:::

::: exercise exr:cup-klein {level=2}
Usa l'@ex:cup-klein.

1. Trova tutti gli $x \in H^1(K; \mathbb{Z}/2)$ tali che $x \smile x \ne 0$.
2. Dimostra che $H^*(K; \mathbb{Z}/2)$ e $H^*(T^2; \mathbb{Z}/2)$ non sono isomorfi come anelli, benché abbiano gli stessi gruppi.
3. Dimostra che $x \mapsto x \smile x$ è un omomorfismo $H^1(K; \mathbb{Z}/2) \to H^2(K; \mathbb{Z}/2)$, e trova il suo nucleo.
:::

::: exercise exr:cup-genus {level=2}
Usa la @prop:cup-surfaces.

1. Dimostra che per ogni $x \ne 0$ in $H^1(M_g)$ esiste $y \in H^1(M_g)$ con $x \smile y \ne 0$.
2. Sia $g \ge 1$. Dimostra che $M_g$ non è omotopicamente equivalente a un wedge $X \vee Y$ di due complessi CW con $\tilde{H}^*(X) \ne 0$ e $\tilde{H}^*(Y) \ne 0$.
3. Trova il rango dell'applicazione $x \mapsto (y \mapsto x \smile y)$ da $H^1(M_g)$ a $\operatorname{Hom}(H^1(M_g), H^2(M_g))$.
:::

::: exercise exr:cup-cpn-maps {level=2}
1. Dimostra che $\mathbb{C}P^3$ e $S^2 \times S^4$ hanno gli stessi gruppi ma anelli diversi.
2. Dimostra che ogni applicazione $S^4 \to \mathbb{C}P^2$ induce $0$ su $H^4$.
3. Sia $q \colon \mathbb{C}P^2 \to \mathbb{C}P^2 / \mathbb{C}P^1 \cong S^4$ l'applicazione quoziente. Dimostra che non esiste un'applicazione $s \colon S^4 \to \mathbb{C}P^2$ con $q s \simeq 1$.
:::

::: exercise exr:cup-s1xs2 {level=2}
1. Usa il @thm:cup-kunneth per trovare l'anello $H^*(S^1 \times S^2)$.
2. Dimostra che $S^1 \times S^2$ e $S^1 \vee S^2 \vee S^3$ hanno gli stessi gruppi.
3. Dimostra che i loro anelli sono diversi, e che i loro gruppi fondamentali non li distinguono.
:::

::: exercise exr:cup-torus-degree {level=2}
Sia $f \colon T^2 \to T^2$ un'applicazione, e siano $f^* \alpha = k \alpha + l \beta$ e $f^* \beta = m \alpha + n \beta$ nella base della @prop:cup-torus.

1. Dimostra che $f^* \gamma = (k n - l m) \gamma$.
2. Deduci che un'applicazione del toro che è l'identità su $H^1$ è l'identità su $H^2$.
3. Trova un'applicazione con $f^* \gamma = 5 \gamma$.
:::

::: exercise exr:cup-compute {level=2 compute=true}
Usa le funzioni `FromFacets`, `Cup`, `Coboundary` e `Table` di `examples/G5/cup/cup.go`.

1. Verifica l'@eq:cup-leibniz e l'associatività su cocatene casuali del toro con $7$ vertici.
2. Calcola la matrice dell'@alg:cup-table per il toro e per $M_2$ modulo $2$ e $3$, e per $\mathbb{R}P^2$ con $6$ vertici e per la bottiglia di Klein modulo $2$. Confronta con la Sezione 10.3, e spiega perché `Table` non funziona per gli ultimi due modulo $3$.
3. Usa `Polygon` per calcolare la matrice modulo $2$ per la superficie $N_3$ della parola $a a b b c c$. Spiega il risultato con un'applicazione quoziente $N_3 \to \mathbb{R}P^2 \vee \mathbb{R}P^2 \vee \mathbb{R}P^2$, come nella dimostrazione della @prop:cup-surfaces.
:::

::: exercise exr:cup-lean-square {level=2 lean=true}
Nell'algebra esterna su $\mathbb{Z}$, il quadrato di una classe di grado $1$ è $0$. Dimostralo con `ExteriorAlgebra.ι_sq_zero`, e poi dimostra che due classi di grado $1$ anticommutano, come nella @prop:cup-tn.

```lean
import Mathlib.LinearAlgebra.ExteriorAlgebra.Basic

example {M : Type*} [AddCommGroup M] [Module ℤ M] (x : M) :
    ExteriorAlgebra.ι ℤ x * ExteriorAlgebra.ι ℤ x = 0 := by
  sorry

example {M : Type*} [AddCommGroup M] [Module ℤ M] (x y : M) :
    ExteriorAlgebra.ι ℤ x * ExteriorAlgebra.ι ℤ y =
      -(ExteriorAlgebra.ι ℤ y * ExteriorAlgebra.ι ℤ x) := by
  sorry
```
:::

::: exercise exr:cup-commutative-proof {level=3}
Questo esercizio completa il @thm:cup-commutative.

1. Verifica che $\varepsilon_n = (-1)^n \varepsilon_{n-1}$, e completa il passo 1 della dimostrazione.
2. Verifica che $(p+q)(p+q+1)/2 = p(p+1)/2 + q(q+1)/2 + p q$, e le facce del simplesso invertito usato nel passo 3.
3. Dimostra che le applicazioni $D$ del passo 2 mandano $C_\bullet(A)$ in $C_\bullet(A)$, e deduci il teorema per $H^*(X, A; R)$.
:::

::: exercise exr:cup-rpn-proof {level=3}
Questo esercizio completa il @thm:cup-projective dimostrando la parte 1.

1. Dimostra che la restrizione $H^k(\mathbb{R}P^n; \mathbb{Z}/2) \to H^k(\mathbb{R}P^{n-1}; \mathbb{Z}/2)$ è un isomorfismo per $k \le n - 1$.
2. Per $1 \le i \le n - 1$, definisci $P \cong \mathbb{R}P^i$, $Q \cong \mathbb{R}P^{n-i}$, $A$, $B$ e $U \cong \mathbb{R}^n$ come nella Sezione 10.5, e scrivi il diagramma dell'@eq:cup-projective-diagram.
3. Dimostra che le applicazioni verticali sono isomorfismi, usando il @lem:cup-local con coefficienti in $\mathbb{Z}/2$, e completa la dimostrazione.
:::

::: exercise exr:cup-borsuk-ulam-proof {level=3}
Questo esercizio completa il @thm:cup-borsuk-ulam con le sue altre forme.

1. Dimostra che la parte 2 implica la parte 1, quindi le due parti sono equivalenti.
2. Dimostra che se $S^n$ è l'unione di insiemi chiusi $F_1, \ldots, F_{n+1}$, allora un $F_i$ contiene una coppia $x$, $-x$. Usa $f(x) = (d(x, F_1), \ldots, d(x, F_n))$.
3. Dimostra che ogni applicazione dispari $g \colon S^n \to \mathbb{R}^n$ ha uno zero.
:::

::: exercise exr:cup-ham-sandwich {level=3}
Questo esercizio completa il @cor:cup-ham-sandwich.

1. Dimostra che $|f_i(u) - f_i(v)| \le \operatorname{vol}(A_i \cap (S_u \triangle S_v))$, dove $\triangle$ è la differenza simmetrica.
2. Sia $A_i$ contenuto nella palla di raggio $r$. Dimostra che $\operatorname{vol}(A_i \cap (S_u \triangle S_v)) \to 0$ per $v \to u$, sia per $u' \ne 0$ sia per $u = (\pm 1, 0)$, e deduci che $f$ è continua.
3. Hai due insiemi finiti di punti nel piano. Dimostra che una retta divide ogni insieme in due metà, dove i punti sulla retta si possono contare da una parte o dall'altra.
:::

::: exercise exr:cup-tn-cover {level=3}
Un insieme aperto $U \subseteq X$ è contraibile in $X$ se l'inclusione $U \to X$ è omotopa a un'applicazione costante.

1. Dimostra che $\alpha_1 \alpha_2 \cdots \alpha_n \ne 0$ in $H^n(T^n)$, e che ogni prodotto di $n + 1$ classi di grado positivo in $H^*(T^n)$ è $0$.
2. Sia $U \subseteq X$ aperto e contraibile in $X$, e sia $a \in H^k(X; R)$ con $k \ge 1$. Dimostra che $a$ è l'immagine di una classe di $H^k(X, U; R)$.
3. Sia $X = U_1 \cup \cdots \cup U_m$ con ogni $U_i$ aperto e contraibile in $X$. Dimostra che ogni prodotto di $m$ classi di grado positivo è $0$. Deduci che $T^n$ non è l'unione di $n$ insiemi di questo tipo.
:::

::: exercise exr:cup-whitney1938b {level=4 source=whitney1938b}
Whitney definì prodotti di cocatene su un complesso simpliciale i cui vertici sono ordinati, con le facce anteriori e le facce posteriori.

1. Dai due ordinamenti dei vertici del bordo di un tetraedro, e due $1$-cocatene i cui prodotti differiscono nei due ordinamenti.
2. Dimostra con la parte 3 del @thm:cup-properties che i due prodotti coincidono in coomologia.
3. Whitney definì inoltre un prodotto di una cocatena e di una catena. Definisci $\varphi \frown \sigma = \varphi(\sigma | [v_0, \ldots, v_p]) \, \sigma | [v_p, \ldots, v_n]$, e dimostra che $\psi(\varphi \frown \sigma) = (\varphi \smile \psi)(\sigma)$.
:::

::: exercise exr:cup-hopf1931 {level=4 source=hopf1931}
Hopf definì il suo invariante con i numeri di allacciamento delle controimmagini di due punti.

1. Dimostra che $h^{-1}([1 : 0])$ e $h^{-1}([0 : 1])$ sono le circonferenze $C_1 = \{ (\lambda, 0) \}$ e $C_2 = \{ (0, \lambda) \}$ in $S^3$.
2. La proiezione stereografica da $(0, -1) \in \mathbb{C}^2$ manda $C_2$ privato di quel punto in una retta, e $C_1$ in una circonferenza. Dimostra che la retta incontra il disco che ha per bordo la circonferenza in un punto.
3. Dimostra che $S^3 \setminus C_1$ si retrae per deformazione su $C_2$, e deduci che $C_2$ non si può contrarre in un punto nel complementare di $C_1$.
:::
