---
title: Esercizi
source: content/A5-galois-theory/05-finite-fields/exercises.md
source_hash: "bc24ab66"
translator: agent
reviewed_by: ""
---

::: exercise exr:ffld-f8-inverse {level=1}
In $\mathbb{F}_8 = \mathbb{F}_2[x]/(x^3 + x + 1)$ dell'@ex:ffld-f8, calcola $(\alpha^2 + \alpha + 1)^{-1}$ e $\alpha^{100}$. Trova l'elemento $b$ tale che $b^2 = \alpha$.
:::

::: exercise exr:ffld-f13-generator {level=1}
Dimostra che 2 genera $\mathbb{F}_{13}^\times$ e che 3 non lo genera. Elenca tutti i generatori di $\mathbb{F}_{13}^\times$.
:::

::: exercise exr:ffld-f64-subfields {level=1}
Disegna il reticolo dei sottocampi di $\mathbb{F}_{64}$ e di $\mathbb{F}_{4096}$. Quali sottocampi di $\mathbb{F}_{64}$ contengono un elemento di ordine 7? Un elemento di ordine 9?
:::

::: exercise exr:ffld-frobenius-f27 {level=1}
Dimostra che $x^3 - x - 1$ è irriducibile su $\mathbb{F}_3$. In $\mathbb{F}_{27} = \mathbb{F}_3[x]/(x^3 - x - 1)$, sia $\beta$ la classe di $x$. Calcola $\operatorname{Fr}(\beta)$ e $\operatorname{Fr}^2(\beta)$, e verifica che la loro somma con $\beta$ sia 0.
:::

::: exercise exr:ffld-f32-generators {level=2}
Dimostra che ogni elemento di $\mathbb{F}_{32}$ diverso da 0 e 1 genera $\mathbb{F}_{32}^\times$. Deduci che esistono sei polinomi irriducibili monici di grado cinque su $\mathbb{F}_2$ e che ciascuno di essi è primitivo.
:::

::: exercise exr:ffld-discrete-log {level=2}
Usa la tabella dell'@ex:ffld-f16 per calcolare $(\alpha^3 + \alpha + 1)(\alpha^3 + \alpha^2 + \alpha)/(\alpha^2 + 1)$ e per trovare $b$ tale che $b^2 = \alpha^3 + \alpha$. Poi trova $\operatorname{ind}_{\alpha^7}(\alpha^3 + \alpha)$.
:::

::: exercise exr:ffld-count-degree-six {level=2}
Conta i polinomi irriducibili monici di grado 6 su $\mathbb{F}_3$ e di grado 12 su $\mathbb{F}_2$.
:::

::: exercise exr:ffld-sum-two-squares {level=2}
Dimostra che ogni elemento di un campo finito è somma di due quadrati. (Per $q$ dispari, conta i quadrati e confronta gli insiemi $\{a^2\}$ e $\{c - b^2\}$.)
:::

::: exercise exr:ffld-x4-plus-1 {level=2}
Il polinomio $x^4 + 1$ è irriducibile su $\mathbb{Q}$. Dimostra che è riducibile su $\mathbb{F}_p$ per ogni primo $p$. (Per $p$ dispari, dimostra che una radice appartiene a $\mathbb{F}_{p^2}$.)
:::

::: exercise exr:ffld-lfsr-cycles {level=2}
Fai avanzare il registro con polinomio di retroazione $x^4 + x^3 + x^2 + x + 1$ a partire dallo stato $1000$, ed elenca gli stati fino a quando ritorna al punto di partenza. In quanti cicli cadono i quindici stati non nulli? Scrivi il ciclo di $1100$.
:::

::: exercise exr:ffld-primitive-table {level=2 compute=true}
Un polinomio irriducibile monico $f$ di grado $n$ su $\mathbb{F}_2$ è primitivo quando la classe di $x$ genera $(\mathbb{F}_2[x]/(f))^\times$. Questo non è il senso di A4, dove un polinomio primitivo ha coefficienti con massimo comune divisore 1. Usa `Irreducibles` e `IsGenerator` del pacchetto `examples/A5/gf` per contare i polinomi primitivi di ogni grado $n \leq 8$. Confronta i risultati con $\varphi(2^n - 1)/n$.
:::

::: exercise exr:ffld-lean-generator {level=1 lean=true}
Dimostra in Lean che 3 genera $\mathbb{F}_7^\times$, nella forma della @prop:ffld-generators: $3^6 = 1$, mentre $3^{6/2} \neq 1$ e $3^{6/3} \neq 1$. In `ZMod 7` la tattica `decide` può verificare ogni potenza.

```lean
example : (3 : ZMod 7) ^ 6 = 1 ∧ (3 : ZMod 7) ^ 2 ≠ 1 ∧ (3 : ZMod 7) ^ 3 ≠ 1 := by
  sorry
```
:::

::: lean exr:ffld-lean-generator
:::

::: exercise exr:ffld-wilson {level=3}
Dimostra che il prodotto di tutti gli elementi non nulli di $\mathbb{F}_q$ è $-1$. Per $q = p$ questo è il teorema di Wilson. Dimostra inoltre che $\sum_{a \in \mathbb{F}_q} a^k = 0$ per $0 < k < q - 1$.
:::

::: exercise exr:ffld-euler-criterion {level=3}
Sia $q$ dispari e $a \in \mathbb{F}_q^\times$. Dimostra che $a$ è un quadrato esattamente quando $a^{(q-1)/2} = 1$, e che metà degli elementi di $\mathbb{F}_q^\times$ sono quadrati. Deduci che $-1$ è un quadrato in $\mathbb{F}_q$ esattamente quando $q \equiv 1 \pmod 4$.
:::

::: exercise exr:ffld-intersection {level=3}
Siano $m$ e $n$ divisori di $N$, e considera $\mathbb{F}_{p^m}$ e $\mathbb{F}_{p^n}$ come sottocampi di $\mathbb{F}_{p^N}$. Dimostra che la loro intersezione è $\mathbb{F}_{p^d}$ con $d = \gcd(m, n)$, e che il più piccolo sottocampo che li contiene entrambi è $\mathbb{F}_{p^e}$ con $e = \operatorname{lcm}(m, n)$.
:::

::: exercise exr:ffld-trace {level=3}
Sia $q$ una potenza di un primo, $n \geq 1$, e $\operatorname{Tr}(a) = a + a^q + a^{q^2} + \dots + a^{q^{n-1}}$ per $a \in \mathbb{F}_{q^n}$. Dimostra che $\operatorname{Tr}$ è $\mathbb{F}_q$-lineare, che assume valori in $\mathbb{F}_q$, e che manda $\mathbb{F}_{q^n}$ su tutto $\mathbb{F}_q$.
:::

::: exercise exr:ffld-closure {level=3}
Dimostra che un campo algebricamente chiuso è infinito. (Per un campo finito $K$, considera $1 + \prod_{a \in K}(x - a)$.) Poi sia $\Omega$ l'unione della catena $\mathbb{F}_{p^{1!}} \subset \mathbb{F}_{p^{2!}} \subset \mathbb{F}_{p^{3!}} \subset \cdots$, ogni campo contenuto nel successivo per il @thm:ffld-subfields. Dimostra che ogni polinomio non costante su $\Omega$ ha una radice in $\Omega$.
:::

::: exercise exr:ffld-galois-imaginaries {level=4 source=galois1830}
Galois [@galois1830] prese un polinomio irriducibile $F$ di grado $\nu$ modulo $p$ e un simbolo $i$ con $F(i) = 0$. Dimostra che le $p^\nu$ espressioni $a_0 + a_1i + \dots + a_{\nu-1}i^{\nu-1}$ formano un campo, e che ciascuna non nulla soddisfa $x^{p^\nu - 1} = 1$. Galois affermò poi che una di esse ha ordine esattamente $p^\nu - 1$. Dimostra questo fatto senza usare la @prop:fab-field-cyclic, contando gli elementi di ogni ordine $d$ che divide $p^\nu - 1$.
:::

::: exercise exr:ffld-moore {level=4 source=moore1893}
Moore [@moore1893] dimostrò che ogni campo finito è uno dei campi di Galois. Dai una dimostrazione che eviti i campi di spezzamento. Sia $K$ un campo con $p^n$ elementi, sia $g$ un generatore di $K^\times$, e sia $m$ il suo polinomio minimo su $\mathbb{F}_p$. Dimostra che $K \cong \mathbb{F}_p[x]/(m)$. Se $K'$ è un altro campo con $p^n$ elementi, dimostra che $m$ ha una radice in $K'$, e deduci che $K \cong K'$.
:::
