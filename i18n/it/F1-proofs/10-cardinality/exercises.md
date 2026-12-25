---
title: Esercizi
source: content/F1-proofs/10-cardinality/exercises.md
source_hash: "c7599faf"
translator: agent
reviewed_by: ""
---

::: exercise exr:card-explicit-bijections {level=1}
Dai una biiezione fra ciascuna coppia di insiemi e la sua inversa. Verifica che le due funzioni sono inverse una dell'altra.

1. $\mathbb{N}$ e $\{5, 6, 7, \dots\}$.
2. $\mathbb{N}$ e l'insieme $\{0, 3, 6, 9, \dots\}$ dei multipli di 3 in $\mathbb{N}$.
3. $\mathbb{Z}$ e l'insieme dei numeri interi dispari.
4. $[0, 1]$ e $[2, 5]$.
5. $\{1, 2, 3\} \times \{1, 2\}$ e $\{1, 2, 3, 4, 5, 6\}$.
:::

::: exercise exr:card-finite-or-not {level=1}
Stabilisci se ciascun insieme è finito, numerabile o più che numerabile. Dai una breve motivazione, citando un risultato del capitolo ogni volta che puoi.

1. $\{n \in \mathbb{N} \mid n^2 < 1000\}$.
2. L'insieme dei numeri primi.
3. L'insieme dei numeri razionali in $[0, 1]$.
4. L'insieme dei numeri irrazionali in $[0, 1]$.
5. $\mathcal{P}(\{1, 2, \dots, 10\})$.
6. L'insieme di tutte le parole di lunghezza finita con le lettere dalla a alla z.
7. $\mathcal{P}(\mathbb{N})$.
:::

::: exercise exr:card-pairing-compute {level=1 compute=true}
Sia $\pi(m, n) = T(m + n) + n$ l'accoppiamento di Cantor della @prop:card-pairing, con $T(d) = d(d + 1)/2$.

1. Calcola $\pi(5, 2)$ e $\pi(0, 10)$.
2. Trova le coppie che occupano i posti 50 e 1000.
3. Dimostra che vale $T(d) \leq p$ se e solo se $2d + 1 \leq \sqrt{8p + 1}$. Concludi che la diagonale del ponendo $p$ è $d = \big\lfloor (\sqrt{8p + 1} - 1)/2 \big\rfloor$, dove $\lfloor x \rfloor$ è il più grande intero minore o uguale a $x$.
4. Scrivi un programma che calcoli l'inversa di $\pi$ con questa formula. Usa una radice quadrata intera, come `math/big` in Go o `math.isqrt` in Python, così che non entri alcun errore di arrotondamento. Verificalo confrontandolo con `Unpair` dell'@alg:pairing per $p = 0, 1, \dots, 10^5$.
:::

::: exercise exr:card-pigeonhole-apply {level=1}
Usa il principio dei cassetti (@cor:card-pigeonhole). Indica in ogni punto quali sono i piccioni e quali le caselle.

1. In ogni gruppo di 367 persone, due hanno lo stesso compleanno.
2. Scegli sei numeri distinti in $\{1, 2, \dots, 10\}$. Dimostra che due di loro hanno somma 11.
3. Fra cinque numeri qualsiasi, due hanno una differenza che è un multiplo di 4.
4. Scegli 51 numeri distinti in $\{1, 2, \dots, 100\}$. Dimostra che due di loro sono consecutivi.
:::

::: exercise exr:card-diagonal-list {level=1}
Una lista di successioni di 0 e 1 inizia così. Sono mostrati solo i primi cinque termini di ogni successione.

| | | | | | |
| --- | --- | --- | --- | --- | --- |
| $f(0)$ | 0 | 0 | 0 | 0 | 0 |
| $f(1)$ | 1 | 1 | 1 | 1 | 1 |
| $f(2)$ | 0 | 1 | 0 | 1 | 0 |
| $f(3)$ | 1 | 0 | 1 | 0 | 1 |
| $f(4)$ | 1 | 1 | 0 | 0 | 1 |

1. Scrivi i primi cinque termini della successione $d$ del @thm:cantor-diagonal.
2. Per ogni $k \leq 4$, trova il primo posto in cui $d$ differisce da $f(k)$.
3. Il tuo amico aggiunge $d$ alla lista come nuova prima riga e sposta le altre righe verso il basso. La nuova lista contiene tutte le successioni? Spiega.
:::

::: exercise exr:card-lean-pigeonhole {level=1 lean=true}
Completa la dimostrazione in Lean con Mathlib:

```lean
example (f : Fin 10 → Fin 9) : ∃ x y, x ≠ y ∧ f x = f y := by
  sorry
```

Usa il lemma della @sec:cardinality-in-lean. Di' a parole che cosa significa l'enunciato per 10 piccioni e 9 caselle.
:::

::: exercise exr:card-finite-subsets {level=2}
Sia $F$ l'insieme dei sottoinsiemi finiti di $\mathbb{N}$.

1. Per un insieme finito $S \subseteq \mathbb{N}$, poni $b(S) = \sum_{n \in S} 2^n$, con $b(\varnothing) = 0$. Calcola $b(\{0, 2, 3\})$ e trova l'insieme $S$ con $b(S) = 100$.
2. Dimostra che $b \colon F \to \mathbb{N}$ è una biiezione. (Usa la scrittura di un numero in base 2.)
3. Concludi che l'insieme dei sottoinsiemi infiniti di $\mathbb{N}$ è più che numerabile.
:::

::: exercise exr:card-interval-bijection {level=2}
1. Dimostra che $x \mapsto \frac{x}{1 - x}$ è una biiezione da $(0, 1)$ a $(0, \infty)$ e trova la sua inversa.
2. Dimostra che $x \mapsto \frac1x$ è una biiezione da $(0, 1)$ a $(1, \infty)$.
3. Dai una biiezione da $\mathbb{R}$ a $(0, \infty)$.
4. Usa i punti 1 e 3 e la @prop:card-equinumerous-equivalence per dare una seconda dimostrazione di $(0, 1) \approx \mathbb{R}$, diversa da quella dell'@ex:card-interval-line.
:::

::: exercise exr:card-union-finite {level=2}
1. Siano $A$ e $B$ insiemi finiti disgiunti con $\lvert A \rvert = m$ e $\lvert B \rvert = n$. Costruisci una biiezione da $A \cup B$ a $\{1, \dots, m + n\}$ e concludi che $\lvert A \cup B \rvert = m + n$.
2. Per insiemi finiti qualsiasi $A$ e $B$, dimostra che $\lvert A \cup B \rvert = \lvert A \rvert + \lvert B \rvert - \lvert A \cap B \rvert$. (Scrivi $A \cup B$ come unione degli insiemi disgiunti $A$ e $B \setminus A$.)
3. Dimostra che $\lvert A \times B \rvert = \lvert A \rvert \cdot \lvert B \rvert$ per induzione su $\lvert B \rvert$.
:::

::: exercise exr:card-equinumerous-power {level=2}
Sia $h \colon A \to B$ una biiezione.

1. Dimostra che $S \mapsto h(S)$ è una biiezione da $\mathcal{P}(A)$ a $\mathcal{P}(B)$. (Trova la sua inversa.)
2. Dimostra che $(a, a') \mapsto (h(a), h(a'))$ è una biiezione da $A \times A$ a $B \times B$.
3. Concludi che $\mathcal{P}(\mathbb{Q}) \approx \mathcal{P}(\mathbb{N})$ e $\mathbb{Q} \times \mathbb{Q} \approx \mathbb{N}$.
:::

::: exercise exr:card-calkin-wilf-compute {level=2}
Usa l'albero di Calkin-Wilf della @fig:calkin-wilf-tree.

1. Scrivi le 16 frazioni del quinto livello, da sinistra a destra.
2. Il genitore di $\frac ab$ è $\frac{a}{b - a}$ se $a < b$, e $\frac{a - b}{b}$ se $a > b$. Spiega perché, e risali la catena dei genitori di $\frac37$ fino alla radice.
3. Scrivi il percorso dalla radice fino a $\frac37$ come parola in L (figlio sinistro) e R (figlio destro). Leggi la parola come un numero in base 2, con L pari a 0 e R pari a 1. Confrontala con il posto di $\frac37$ nel suo livello, contando da 0 a partire da sinistra.
4. A quale posto compare $\frac37$ nella lista di tutti i razionali positivi, contando da 1?
:::

::: exercise exr:card-irrationals-uncountable {level=2}
1. Dimostra che l'insieme $\mathbb{R} \setminus \mathbb{Q}$ dei numeri irrazionali è più che numerabile. (Se fosse numerabile, che cosa direbbe la @prop:card-union-two su $\mathbb{R}$?)
2. Dimostra che ogni intervallo $(a, b)$ con $a < b$ contiene un'infinità più che numerabile di numeri irrazionali.
3. Un numero reale è algebrico se è radice di un polinomio a coefficienti interi non nullo, e trascendente altrimenti. Supponi il risultato dell'@exr:card-algebraic-countable. Dimostra che esistono numeri trascendenti.
:::

::: exercise exr:card-no-universal-set {level=2}
Supponiamo che esista un insieme $V$ che contiene ogni insieme come elemento.

1. Dimostra che $\mathcal{P}(V) \subseteq V$.
2. Usa l'inclusione $\mathcal{P}(V) \to V$ per costruire una funzione suriettiva da $V$ a $\mathcal{P}(V)$.
3. Concludi con il @thm:cantor-power-set che un tale insieme $V$ non esiste.
4. Scrivi l'insieme $D$ della dimostrazione del teorema di Cantor per la tua suriezione del punto 2 e confrontalo con l'insieme di Russell del @thm:russell.
:::

::: exercise exr:card-lean-cantor {level=2 lean=true}
La dimostrazione `diagonal` della @sec:cardinality-in-lean funziona per qualsiasi tipo al posto di `ℕ`. Completa la dimostrazione:

```lean
example {α : Type} (f : α → α → Bool) : ¬ Function.Surjective f := by
  intro hf
  obtain ⟨a, ha⟩ := hf (fun x => !f x x)
  sorry
```

Poi spiega perché questo risultato, per $\alpha = \mathbb{N}$, è il @thm:cantor-diagonal, e perché, per un $\alpha$ qualsiasi, è una forma del @thm:cantor-power-set.
:::

::: exercise exr:card-closed-open-interval {level=3}
1. Dai una biiezione da $[0, 1]$ a $(0, 1)$. (Sposta i punti $0, 1, \frac12, \frac13, \frac14, \dots$ come si spostano gli ospiti nell'albergo di Hilbert, e lascia fissi tutti gli altri punti.)
2. Dai una biiezione da $[0, 1)$ a $(0, 1)$.
3. Sia $A$ un insieme infinito e $a \in A$. Supponiamo che $A$ abbia un sottoinsieme infinito numerabile. Dimostra che $A \setminus \{a\} \approx A$.
:::

::: exercise exr:card-functions-uncountable {level=3}
Sia $\mathbb{N}^{\mathbb{N}}$ l'insieme di tutte le funzioni da $\mathbb{N}$ a $\mathbb{N}$.

1. Dimostra con un ragionamento diagonale che $\mathbb{N}^{\mathbb{N}}$ è più che numerabile. (Da una lista $f_0, f_1, \dots$ costruisci $g$ con $g(n) \neq f_n(n)$.)
2. Dai una seconda dimostrazione con un'iniezione da $\{0, 1\}^{\mathbb{N}}$.
3. Dimostra che l'insieme delle funzioni strettamente crescenti $\mathbb{N} \to \mathbb{N}$ è più che numerabile. (Metti in relazione una tale funzione con il suo insieme dei valori e usa l'@exr:card-finite-subsets.)
4. Dimostra che l'insieme delle funzioni $\mathbb{N} \to \mathbb{N}$ che sono 0 da un certo punto in poi è numerabile.
:::

::: exercise exr:card-infinite-countable-subset {level=3}
Sia $A$ un insieme infinito.

1. Costruisci una successione iniettiva $a_0, a_1, a_2, \dots$ di elementi di $A$: scegli $a_0 \in A$ e scegli $a_{n+1}$ in $A \setminus \{a_0, \dots, a_n\}$. Spiega perché questo insieme non è mai vuoto.
2. Concludi che $A$ ha un sottoinsieme infinito numerabile. Quale assioma usa il punto 1?
3. Dimostra che $A$ è equinumeroso a un sottoinsieme proprio di sé stesso. (Sposta ogni $a_n$ in $a_{n+1}$, come nell'albergo di Hilbert.) Questo è il viceversa della @prop:card-finite-proper-subset.
:::

::: exercise exr:card-divisor-pigeonhole {level=3}
Sia $n \geq 1$ e scegli $n + 1$ numeri distinti in $\{1, 2, \dots, 2n\}$.

1. Scrivi ogni numero scelto come $2^k m$ con $k \in \mathbb{N}$ e $m$ dispari. Quanti valori può assumere $m$?
2. Dimostra che uno dei numeri scelti divide un altro.
3. Mostra che $n$ numeri non bastano: trova $n$ numeri in $\{1, \dots, 2n\}$ di cui nessuno divide un altro.
4. Dimostra che due dei numeri scelti non hanno un divisore comune maggiore di 1.
:::

::: exercise exr:card-lean-odd {level=3 lean=true}
Segui `evenEquiv` della @sec:cardinality-in-lean e completa la biiezione fra $\mathbb{N}$ e i numeri naturali dispari:

```lean
def oddEquiv : ℕ ≃ {n : ℕ // Odd n} where
  toFun n := ⟨2 * n + 1, odd_two_mul_add_one n⟩
  invFun m := m.1 / 2
  left_inv n := by
    sorry
  right_inv m := by
    sorry
```

In Mathlib, `Odd n` significa `∃ k, n = 2 * k + 1`. Calcola a mano `(oddEquiv 4).1` e `oddEquiv.symm ⟨11, by decide⟩`, poi verificali con `#eval`.
:::

::: exercise exr:card-algebraic-countable {level=4 source=cantor1874}
Un numero reale è algebrico se è radice di un polinomio a coefficienti interi non nullo. Nel 1874 Cantor dimostrò che i numeri algebrici formano un insieme numerabile e trovò così una nuova dimostrazione dell'esistenza dei numeri trascendenti [@cantor1874].

1. Dimostra che un polinomio di grado $k \geq 1$ ha al massimo $k$ radici reali. (Usa il teorema dei fattori: se $p(r) = 0$, allora $p(x) = (x - r) q(x)$ per un polinomio $q$ di grado $k - 1$.)
2. Usa l'@ex:card-polynomials e la @prop:card-countable-union per dimostrare che l'insieme dei numeri algebrici è numerabile.
3. Cantor non usò una lista di polinomi. Assegnò a ogni polinomio $c_0 + c_1 x + \dots + c_k x^k$ con $c_k \neq 0$ l'altezza $N = k + \lvert c_0 \rvert + \lvert c_1 \rvert + \dots + \lvert c_k \rvert$. Dimostra che per ogni $N$ ci sono solo finitamente molti polinomi di altezza $N$ e dai una seconda dimostrazione del punto 2 con questo fatto.
4. Elenca i polinomi di altezza al più 3 e i numeri algebrici che essi danno.
:::

::: exercise exr:card-plane-line {level=4 source=cantor1878}
Nel 1877 Cantor scoprì che un quadrato ha tanti punti quanti è un suo lato, e scrisse a Dedekind «Lo vedo, ma non lo credo». Pubblicò la dimostrazione nel 1878 [@cantor1878]. Sia $Q = (0, 1) \times (0, 1)$.

1. Dai un'iniezione da $(0, 1)$ a $Q$.
2. Scrivi ogni $x \in (0, 1)$ come decimale $0.x_1 x_2 x_3 \dots$ che non termini con soli 9. Poni $g(x, y) = 0.x_1 y_1 x_2 y_2 x_3 y_3 \dots$, dove le cifre di $x$ e di $y$ si alternano. Dimostra che $g$ è un'iniezione da $Q$ a $(0, 1)$.
3. Dimostra che $g$ non è suriettiva. (Guarda il numero $0.191919\dots$.)
4. Concludi che $Q \approx (0, 1)$ e poi che $\mathbb{R} \times \mathbb{R} \approx \mathbb{R}$.
:::

## Parliamone

- L'albergo di Hilbert è pieno eppure accoglie un nuovo ospite. Spiega a un amico quale proprietà dei insiemi finiti non vale qui, e trova il punto della @sec:finite-sets in cui gli insiemi finiti si comportano diversamente.
- Nel 1638 Galileo vide che i quadrati si possono accoppiare con tutti i numeri e concluse che «meno», «uguale» e «più» non si applicano agli insiemi infiniti. Cantor conservò le parole e diede loro un nuovo significato. Discuti con un compagno chi aveva ragione e che cosa deve fare una buona definizione di «stessa grandezza».
- La maggior parte dei numeri reali non ha una descrizione finita (@sec:diagonal-argument). Esistono numeri di questo tipo nello stesso senso di cui esistono $\sqrt 2$ o $\pi$? Discuti che cosa significa «esistere» in una dimostrazione.
- L'ipotesi del continuo non può essere né dimostrata né confutata dagli assiomi abituali. È vera o falsa, oppure la domanda non ha senso? Raccogli argomenti per ogni punto di vista.
