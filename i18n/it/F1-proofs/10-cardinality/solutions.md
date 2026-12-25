---
title: Soluzioni
source: content/F1-proofs/10-cardinality/solutions.md
source_hash: "4c33ca1f"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:card-same-size
1. $n \mapsto n - 1$. La sua inversa è $n \mapsto n + 1$.
2. $f(x) = 4x + 3$, con inversa $f^{-1}(y) = \frac{y - 3}{4}$. Entrambe sono funzioni lineari crescenti, e $f(0) = 3$, $f(1) = 7$.
3. $k(3) = \frac{3}{1 + 3} = \frac34$ e $h(-\frac12) = \frac{-1/2}{1 - 1/2} = -1$. Verifica: $k(-1) = \frac{-1}{1 + 1} = -\frac12$.
:::

::: answer chk:card-finite
1. Caso 2. Lì $f(k) = n + 1$ per un certo $k \leq n + 1$. Poiché $k \neq n + 2$ e $f$ è iniettiva, $f(n + 2) \neq f(k) = n + 1$.
2. I piccioni sono le 13 persone e le caselle sono i 12 mesi. Una funzione da un insieme di 13 elementi a un insieme di 12 elementi non è iniettiva, quindi due persone condividono un mese.
3. La funzione $n \mapsto n^2$ da $\mathbb{N}$ a questo insieme è iniettiva, poiché $n^2 = m^2$ con $n, m \geq 0$ dà $n = m$. Per la @prop:card-nat-infinite l'insieme è infinito.
:::

::: answer chk:card-countable
1. $\pi(2, 5) = T(7) + 5 = 28 + 5 = 33$. Per la posizione 20: $T(5) = 15 \leq 20 < 21 = T(6)$, quindi $d = 5$, $n = 20 - 15 = 5$ e $m = 0$. La coppia è $(0, 5)$.
2. $\frac57 \leftarrow \frac52 \leftarrow \frac32 \leftarrow \frac12 \leftarrow \frac11$. Una frazione minore di 1 è un figlio sinistro, quindi il suo genitore è $\frac{a}{b - a}$. Una frazione maggiore di 1 è un figlio destro, con genitore $\frac{a - b}{b}$.
3. La funzione $n \mapsto 2n + 1$ è una biiezione da $\mathbb{N}$ ai numeri dispari positivi. Un altro motivo: l'insieme è un sottoinsieme di $\mathbb{N}$ (@cor:card-subset-countable).
:::

::: answer chk:card-unions
1. La stanza $\pi(3, 2) = T(5) + 2 = 17$.
2. $c(a_1, a_2, a_3) = 2^{a_1 + 1} 3^{a_2 + 1} 5^{a_3 + 1}$, quindi $a_1 + 1 = 2$, $a_2 + 1 = 4$ e $a_3 + 1 = 1$. La lista è $(1, 3, 0)$.
3. È $\mathbb{Q} \times \mathbb{Q}$, un prodotto di due insiemi numerabili (@prop:card-product-countable).
:::

::: answer chk:card-diagonal
1. La diagonale è $f(0)_0 = 1$, $f(1)_1 = 0$, $f(2)_2 = 1$. Scambia ciascuno: $d$ inizia con $(0, 1, 0)$.
2. $(1, 0, 0, 1, 0, 0, 1)$. Le posizioni 0, 3 e 6 sono multipli di 3.
3. Sì. Una successione che è 0 da una certa posizione in poi è data da una lista finita di 0 e 1, i suoi termini fino all'ultimo 1. Le liste finite di numeri naturali formano un insieme numerabile (@prop:card-finite-sequences), quindi anche queste successioni.
:::

::: answer chk:card-cantor
1. $1 \notin f(1) = \varnothing$, quindi $1 \in D$. E $2 \in f(2)$, quindi $2 \notin D$. Quindi $D = \{1\}$, che non è né $f(1)$ né $f(2)$.
2. Ogni $n$ appartiene a $f(n) = \{0, \dots, n\}$, quindi $D = \varnothing$. Ogni valore $f(n)$ contiene 0, quindi $\varnothing$ non è un valore.
3. L'inclusione $n \mapsto n$ da $\mathbb{N}$ a $\mathbb{Q}$ è iniettiva.
:::

::: answer chk:card-sb
1. $h(6) = 7$ poiché 6 è pari, e $h(7) = 6$ poiché 7 è dispari.
2. $g(B)$ è l'insieme dei numeri pari, quindi $C_0$ è l'insieme dei numeri dispari. Allora $C_1 = g(f(C_0)) = \{4m \mid m \text{ dispari}\}$ e $C_2 = \{16m \mid m \text{ dispari}\}$.
3. L'inclusione $\mathbb{N} \to \mathbb{Z}$, e $n \mapsto 2n$ per $n \geq 0$ con $n \mapsto -2n - 1$ per $n < 0$ da $\mathbb{Z}$ a $\mathbb{N}$.
:::

::: answer chk:card-ch
1. La cardinalità $\aleph_0$ di $\mathbb{N}$ e la cardinalità del continuo, la cardinalità di $\mathbb{R}$, che è anche la cardinalità di $\mathcal{P}(\mathbb{N})$. L'ipotesi afferma che nessuna cardinalità sta strettamente fra le due.
2. L'unione numerabile di insiemi numerabili (@prop:card-countable-union) usa la scelta numerabile. Il teorema di Cantor e il teorema di Schröder-Bernstein non richiedono la scelta.
:::

::: answer chk:card-lean
1. Il valore è 5. La riga `invFun m := m.1 / 2` lo calcola: $10 / 2 = 5$.
2. È $d_n$, il complemento dell'elemento diagonale $f(n)_n$, quindi $d_n = 1 - f(n)_n$ con 0 e 1 per `false` e `true`.
3. L'obiettivo è `False`, con l'ipotesi `hf` che `f` è suriettiva.
:::

## Esercizi

::: solution exr:card-explicit-bijections
1. $n \mapsto n + 5$, con inversa $m \mapsto m - 5$.
2. $n \mapsto 3n$, con inversa $m \mapsto m / 3$.
3. $n \mapsto 2n + 1$, con inversa $m \mapsto \frac{m - 1}{2}$. Ogni intero dispari $m$ dà un intero $\frac{m - 1}{2}$.
4. $x \mapsto 3x + 2$, con inversa $y \mapsto \frac{y - 2}{3}$.
5. $(a, b) \mapsto 2(a - 1) + b$. L'inversa manda $k$ in $(\lceil k/2 \rceil, 2 - (k \bmod 2))$, dove $\lceil x \rceil$ è il più piccolo intero maggiore o uguale a $x$. In una tabella: $1 \mapsto (1, 1)$, $2 \mapsto (1, 2)$, $3 \mapsto (2, 1)$, $4 \mapsto (2, 2)$, $5 \mapsto (3, 1)$, $6 \mapsto (3, 2)$.

In ogni caso, componi le due funzioni in entrambi gli ordini e verifica di ottenere l'identità.
:::

::: solution exr:card-finite-or-not
1. Finito, con 32 elementi $0, 1, \dots, 31$, poiché $31^2 = 961$ e $32^2 = 1024$.
2. Infinito numerabile. È un sottoinsieme di $\mathbb{N}$, ed è infinito per il teorema di Euclide (@thm:infinitely-many-primes).
3. Infinito numerabile. È un sottoinsieme di $\mathbb{Q}$, e $n \mapsto \frac{1}{n + 1}$ è un'iniezione da $\mathbb{N}$ in esso.
4. Più che numerabile. Vedi @exr:card-irrationals-uncountable.
5. Finito, con $2^{10} = 1024$ elementi.
6. Infinito numerabile. Una parola è una lista finita di lettere, quindi si applica la @prop:card-finite-sequences, e le parole a, aa, aaa, e così via, mostrano che l'insieme è infinito.
7. Più che numerabile, per il @cor:card-power-nat-uncountable.
:::

::: solution exr:card-pairing-compute
1. $\pi(5, 2) = T(7) + 2 = 30$ e $\pi(0, 10) = T(10) + 10 = 65$.
2. $T(9) = 45 \leq 50 < 55 = T(10)$, quindi $d = 9$, $n = 5$, $m = 4$: la coppia $(4, 5)$. E $T(44) = 990 \leq 1000 < 1035 = T(45)$, quindi $d = 44$, $n = 10$, $m = 34$: la coppia $(34, 10)$.
3. $T(d) \leq p$ significa $d^2 + d \leq 2p$, cioè $4d^2 + 4d + 1 \leq 8p + 1$, cioè $(2d + 1)^2 \leq 8p + 1$. Entrambi i membri sono positivi, quindi ciò equivale a $2d + 1 \leq \sqrt{8p + 1}$, cioè $d \leq (\sqrt{8p + 1} - 1)/2$. La diagonale di $p$ è il più grande $d$ tale che $T(d) \leq p$, che è la parte intera del membro di destra. Per $p = 1000$: $\sqrt{8001} \approx 89{,}45$, e $(89{,}45 - 1)/2 \approx 44{,}2$, quindi $d = 44$.
4. In Python: `d = (math.isqrt(8*p + 1) - 1) // 2`, poi `n = p - d*(d + 1)//2` e `m = d - n`. La radice quadrata intera dà $\lfloor \sqrt{8p + 1} \rfloor$, e poiché $2d + 1$ è un intero, $2d + 1 \leq \sqrt{8p+1}$ vale esattamente quando $2d + 1 \leq \lfloor \sqrt{8p+1} \rfloor$. Quindi la formula è esatta per ogni $p$.
:::

::: solution exr:card-pigeonhole-apply
1. I piccioni sono le 367 persone, e le caselle sono al massimo i 366 giorni dell'anno.
2. Le caselle sono le cinque coppie $\{1, 10\}$, $\{2, 9\}$, $\{3, 8\}$, $\{4, 7\}$ e $\{5, 6\}$, e ogni numero finisce nella sua coppia. Sei numeri in cinque caselle: due stanno nella stessa coppia, e la loro somma è 11.
3. Le caselle sono i quattro resti $0, 1, 2, 3$ nella divisione per 4. Due dei cinque interi hanno lo stesso resto, quindi la loro differenza è un multiplo di 4.
4. Le caselle sono le cinquanta coppie $\{1, 2\}, \{3, 4\}, \dots, \{99, 100\}$. Due dei 51 numeri stanno nella stessa coppia, quindi sono consecutivi.
:::

::: solution exr:card-diagonal-list
1. La diagonale è $0, 1, 0, 0, 1$, quindi $d$ inizia con $1, 0, 1, 1, 0$.
2. $d$ differisce da $f(0)$ alla posizione 0, da $f(1)$ alla posizione 1, da $f(2)$ alla posizione 0, da $f(3)$ alla posizione 3 e da $f(4)$ alla posizione 1. La dimostrazione garantisce una differenza alla posizione $k$, ma una precedente è possibile.
3. No. La nuova lista è di nuovo una lista di successioni, quindi il @thm:cantor-diagonal si applica anche a essa, e la sua diagonale scambiata manca. Aggiungere successioni una alla volta non completa mai la lista.
:::

::: solution exr:card-lean-pigeonhole
```lean
example (f : Fin 10 → Fin 9) : ∃ x y, x ≠ y ∧ f x = f y :=
  Fintype.exists_ne_map_eq_of_card_lt f (by simp)
```

Il `by simp` dimostra `Fintype.card (Fin 9) < Fintype.card (Fin 10)`, cioè $9 < 10$. L'enunciato dice: se 10 piccioni si posano su 9 caselle, allora due piccioni diversi $x$ e $y$ si posano nella stessa casella.
:::

::: solution exr:card-finite-subsets
1. $b(\{0, 2, 3\}) = 1 + 4 + 8 = 13$. E $100 = 64 + 32 + 4 = 2^6 + 2^5 + 2^2$, quindi $S = \{2, 5, 6\}$.
2. Ogni numero naturale ha una sola scrittura in base 2, come somma di potenze distinte di 2. L'esistenza dà che $b$ è suriettiva, e l'unicità dà che $b$ è iniettiva. L'inversa manda $m$ nell'insieme delle posizioni delle cifre 1 di $m$ in base 2.
3. Per il punto 2 l'insieme $F$ è numerabile. Se l'insieme $I$ dei sottoinsiemi infiniti fosse anch'esso numerabile, allora $\mathcal{P}(\mathbb{N}) = F \cup I$ sarebbe numerabile per la @prop:card-union-two. Questo contraddice il @cor:card-power-nat-uncountable.
:::

::: solution exr:card-interval-bijection
1. Per $0 < x < 1$, il valore $\frac{x}{1 - x}$ è positivo. Per $y > 0$, l'equazione $y = \frac{x}{1 - x}$ dà $x = \frac{y}{1 + y}$, che appartiene a $(0, 1)$. Quindi $y \mapsto \frac{y}{1 + y}$ è l'inversa, e la funzione è una biiezione per il @thm:bijective-iff-inverse.
2. Per $0 < x < 1$, $\frac1x > 1$. La funzione $y \mapsto \frac1y$ da $(1, \infty)$ a $(0, 1)$ è la sua inversa, poiché $\frac{1}{1/x} = x$.
3. $x \mapsto e^x$, con inversa $y \mapsto \ln y$.
4. Il punto 1 dà $(0, 1) \approx (0, \infty)$, e il punto 3 dà $\mathbb{R} \approx (0, \infty)$. Per simmetria e transitività, $(0, 1) \approx \mathbb{R}$. Una biiezione esplicita è $x \mapsto \ln \frac{x}{1 - x}$.
:::

::: solution exr:card-union-finite
1. Siano $f \colon A \to \{1, \dots, m\}$ e $g \colon B \to \{1, \dots, n\}$ biiezioni. Sia $h(a) = f(a)$ per $a \in A$, e $h(b) = m + g(b)$ per $b \in B$. Poiché $A$ e $B$ sono disgiunti, questo definisce un'unica funzione su $A \cup B$. La sua inversa manda $k \leq m$ in $f^{-1}(k)$ e $k > m$ in $g^{-1}(k - m)$.
2. $A$ e $B \setminus A$ sono disgiunti con unione $A \cup B$. Inoltre $B$ è l'unione disgiunta di $A \cap B$ e $B \setminus A$. Per il punto 1, $\lvert A \cup B \rvert = \lvert A \rvert + \lvert B \setminus A \rvert$ e $\lvert B \rvert = \lvert A \cap B \rvert + \lvert B \setminus A \rvert$. Sottrai.
3. Se $\lvert B \rvert = 0$, allora $B = \varnothing$, e $A \times B = \varnothing$. Supponiamo che la formula valga per insiemi con $n$ elementi, e sia $\lvert B \rvert = n + 1$. Scegli $b \in B$ e sia $B' = B \setminus \{b\}$. Allora $A \times B$ è l'unione disgiunta di $A \times B'$ e $A \times \{b\}$, che hanno $\lvert A \rvert n$ e $\lvert A \rvert$ elementi. Per il punto 1, $\lvert A \times B \rvert = \lvert A \rvert (n + 1)$.
:::

::: solution exr:card-equinumerous-power
1. Sia $H(S) = h(S)$ per $S \subseteq A$, e $K(T) = h^{-1}(T)$ per $T \subseteq B$, l'immagine tramite la funzione inversa. Allora $K(H(S)) = h^{-1}(h(S)) = S$, poiché ogni elemento $h(s)$ torna a $s$. Allo stesso modo $H(K(T)) = T$. Quindi $H$ è una biiezione.
2. La funzione $(b, b') \mapsto (h^{-1}(b), h^{-1}(b'))$ è la sua inversa.
3. Prendi una biiezione $h \colon \mathbb{Q} \to \mathbb{N}$ (@thm:rationals-countable). Il punto 1 dà $\mathcal{P}(\mathbb{Q}) \approx \mathcal{P}(\mathbb{N})$. Il punto 2 dà $\mathbb{Q} \times \mathbb{Q} \approx \mathbb{N} \times \mathbb{N}$, e $\mathbb{N} \times \mathbb{N} \approx \mathbb{N}$ per la @prop:card-pairing.
:::

::: solution exr:card-calkin-wilf-compute
1. $\frac15, \frac54, \frac47, \frac73, \frac38, \frac85, \frac57, \frac72, \frac27, \frac75, \frac58, \frac83, \frac37, \frac74, \frac45, \frac51$.
2. Un figlio sinistro $\frac{a}{a + b}$ è minore di 1, e un figlio destro $\frac{a + b}{b}$ è maggiore di 1. Quindi per $\frac ab$ con $a < b$ il genitore $\frac{a'}{b'}$ ha $a' = a$ e $a' + b' = b$, cioè è $\frac{a}{b - a}$. Il caso $a > b$ è analogo con il figlio destro. I genitori di $\frac37$ sono $\frac34$, $\frac31$, $\frac21$ e $\frac11$.
3. Dalla radice: $\frac21$ è un figlio destro, $\frac31$ un figlio destro, $\frac34$ un figlio sinistro e $\frac37$ un figlio sinistro. La parola è RRLL, che è $1100$ in base 2, cioè 12. Nel punto 1, la frazione $\frac37$ si trova alla posizione 12, contata da 0.
4. I primi quattro livelli hanno $1 + 2 + 4 + 8 = 15$ frazioni, quindi $\frac37$ è la frazione numero $15 + 13 = 28$.
:::

::: solution exr:card-irrationals-uncountable
1. $\mathbb{R} = \mathbb{Q} \cup (\mathbb{R} \setminus \mathbb{Q})$. Se entrambe le parti fossero numerabili, allora $\mathbb{R}$ sarebbe numerabile per la @prop:card-union-two, il che contraddice l'@ex:card-reals-uncountable.
2. La funzione $x \mapsto a + (b - a) x$ è una biiezione da $(0, 1)$ a $(a, b)$, quindi $(a, b)$ è più che numerabile. I suoi numeri razionali formano un insieme numerabile, quindi per il ragionamento del punto 1 i suoi numeri irrazionali formano un insieme più che numerabile.
3. Se ogni numero reale fosse algebrico, allora $\mathbb{R}$ sarebbe numerabile. Quindi qualche numero reale è trascendente, e per il ragionamento del punto 1 i numeri trascendenti formano perfino un insieme più che numerabile.
:::

::: solution exr:card-no-universal-set
1. Ogni sottoinsieme $S$ di $V$ è un insieme, quindi $S \in V$.
2. $V$ non è vuoto, poiché $\varnothing \in V$. Sia $r(x) = x$ se $x$ è un sottoinsieme di $V$, e $r(x) = \varnothing$ altrimenti. Allora $r \colon V \to \mathcal{P}(V)$, e $r(S) = S$ per ogni $S \in \mathcal{P}(V)$, quindi $r$ è suriettiva. È un'inversa sinistra dell'inclusione, come nella @prop:left-inverse-injective.
3. Il @thm:cantor-power-set afferma che nessuna funzione $V \to \mathcal{P}(V)$ è suriettiva. Quindi $V$ non esiste.
4. $D = \{x \in V \mid x \notin r(x)\}$. Per ogni insieme $x$ che è un sottoinsieme di $V$, che per il punto 1 è ogni insieme, $r(x) = x$, quindi $D = \{x \mid x \notin x\}$. Questo è l'insieme di Russell. La dimostrazione di Cantor applicata all'insieme di tutti gli insiemi dà il paradosso di Russell, ed è così che Russell lo trovò.
:::

::: solution exr:card-lean-cantor
```lean
example {α : Type} (f : α → α → Bool) : ¬ Function.Surjective f := by
  intro hf
  obtain ⟨a, ha⟩ := hf (fun x => !f x x)
  have h := congrFun ha a
  simp at h
```

Le righe sono quelle di `diagonal`, con `α` al posto di `ℕ`. Per $\alpha = \mathbb{N}$, una funzione `ℕ → Bool` è una successione di 0 e 1, quindi `f` è una lista di successioni, e il risultato è il @thm:cantor-diagonal. Per un qualsiasi $\alpha$, una funzione $\alpha \to$ `Bool` è l'indicatore di un sottoinsieme di $\alpha$, come nella @sec:diagonal-argument. Quindi `f` assegna un sottoinsieme a ogni elemento di $\alpha$, e il risultato afferma che nessuna assegnazione di questo tipo raggiunge ogni sottoinsieme. La diagonale scambiata `fun x => !f x x` è l'indicatore dell'insieme di Cantor $D$.
:::

::: hint exr:card-closed-open-interval
1. Sia $h(0) = \frac12$, $h(1) = \frac13$, $h(\frac1n) = \frac{1}{n + 2}$ per $n \geq 2$, e $h(x) = x$ per ogni altro $x$. I punti $0, 1, \frac12, \frac13, \dots$ sono gli ospiti, e ognuno si sposta di due stanze in avanti. Verifica che $h$ è iniettiva e che ogni punto di $(0, 1)$ è un valore.
2. Usa la stessa idea con $0 \mapsto \frac12$ e $\frac1n \mapsto \frac{1}{n + 1}$ per $n \geq 2$.
3. Siano $c_0, c_1, \dots$ gli elementi di un sottoinsieme infinito numerabile, scelto con $c_0 = a$. (Se $a$ non appartiene al sottoinsieme, aggiungilo.) Manda $c_n$ in $c_{n+1}$ e fissa tutti gli altri elementi. Questa è una biiezione da $A$ a $A \setminus \{a\}$.
:::

::: hint exr:card-functions-uncountable
1. Sia $g(n) = f_n(n) + 1$. Allora $g(n) \neq f_n(n)$, quindi $g \neq f_n$ per ogni $n$.
2. Una successione di 0 e 1 è una funzione $\mathbb{N} \to \mathbb{N}$ con valori 0 e 1, quindi l'inclusione è un'iniezione. Un sottoinsieme di un insieme numerabile è numerabile.
3. Una funzione strettamente crescente $f$ è determinata dal suo insieme dei valori $f(\mathbb{N})$, che è un sottoinsieme infinito di $\mathbb{N}$. Ogni sottoinsieme infinito è l'insieme dei valori di una funzione strettamente crescente: elenca i suoi elementi in ordine crescente. Per l'@exr:card-finite-subsets i sottoinsiemi infiniti formano un insieme più che numerabile.
4. Una tale funzione è data dalla lista finita dei suoi valori fino all'ultimo valore diverso da 0, quindi si applica la @prop:card-finite-sequences.
:::

::: hint exr:card-infinite-countable-subset
1. Se $A \setminus \{a_0, \dots, a_n\}$ fosse vuoto, allora $A = \{a_0, \dots, a_n\}$ sarebbe finito. Gli elementi sono distinti, poiché ogni nuovo elemento evita i precedenti.
2. $n \mapsto a_n$ è una biiezione da $\mathbb{N}$ a $\{a_0, a_1, \dots\}$. Il punto 1 richiede infinite scelte senza una regola, quindi usa l'assioma della scelta, in una forma detta scelta dipendente. Senza scelta, alcuni modelli della teoria degli insiemi contengono insiemi infiniti privi di un sottoinsieme infinito numerabile.
3. Sia $h(a_n) = a_{n+1}$, e $h(x) = x$ per ogni $x$ che non appartiene alla successione. Allora $h$ è una biiezione da $A$ a $A \setminus \{a_0\}$.
:::

::: hint exr:card-divisor-pigeonhole
1. La parte dispari $m$ appartiene a $\{1, 3, 5, \dots, 2n - 1\}$, che ha $n$ elementi.
2. Due numeri scelti hanno la stessa parte dispari: $2^k m$ e $2^l m$ con $k < l$. Il primo divide il secondo.
3. $\{n + 1, n + 2, \dots, 2n\}$. Il quoziente di due di essi è maggiore di 1 e minore di 2.
4. Usa le $n$ coppie $\{1, 2\}, \{3, 4\}, \dots, \{2n - 1, 2n\}$ come caselle. Due numeri consecutivi non hanno un divisore comune maggiore di 1.
:::

::: hint exr:card-lean-odd
Entrambe le dimostrazioni seguono `evenEquiv`. Per `left_inv` l'obiettivo è `(2 * n + 1) / 2 = n`, dopo `show`, e `omega` lo dimostra. Per `right_inv`, inizia con `obtain ⟨k, hk⟩ := m.2` e `ext`, poi `show 2 * (m.1 / 2) + 1 = m.1` e `omega`. I valori sono `(oddEquiv 4).1 = 9` e `oddEquiv.symm ⟨11, by decide⟩ = 5`.
:::

::: hint exr:card-algebraic-countable
1. Induzione su $k$. Un polinomio di grado 1 ha una radice. Se $p$ di grado $k + 1$ ha una radice $r$, allora le altre radici sono radici di $q$.
2. Per ogni polinomio $p \neq 0$ l'insieme delle sue radici reali è finito. I polinomi formano un insieme numerabile, quindi i numeri algebrici sono un'unione numerabile di insiemi finiti.
3. Ogni $\lvert c_i \rvert \leq N$ e $k \leq N$, quindi ci sono al massimo $N (2N + 1)^{N + 1}$ polinomi di altezza $N$. Elenca le radici dei polinomi di altezza 1, poi quelle di altezza 2, e così via, saltando i duplicati. Così la scelta non serve.
4. L'altezza minima è 2, per $x$ e $-x$. L'altezza 3 dà $\pm 2x$, $\pm x \pm 1$ e $\pm x^2$. Le radici sono $0$, $1$ e $-1$.
:::

::: hint exr:card-plane-line
1. $x \mapsto (x, \frac12)$.
2. Se $g(x, y) = g(x', y')$, confronta le cifre nelle posizioni dispari e in quelle pari. Il decimale di $g(x, y)$ non termina con soli 9, quindi è l'unica scrittura di questo tipo del numero.
3. Se $0.1919\dots = g(x, y)$, allora tutte le cifre di $y$ sono 9.
4. Usa il @thm:schroeder-bernstein con i punti 1 e 2. Allora $\mathbb{R} \times \mathbb{R} \approx (0, 1) \times (0, 1)$, come nell'@exr:card-equinumerous-power, punto 2.
:::
