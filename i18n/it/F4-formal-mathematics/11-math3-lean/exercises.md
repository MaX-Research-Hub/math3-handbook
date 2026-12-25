---
title: Esercizi
source: content/F4-formal-mathematics/11-math3-lean/exercises.md
source_hash: "4429ed9a"
translator: agent
reviewed_by: ""
---

Gli esercizi usano math3-lean al pin di questo libro, tag v0.2.8. Per gli esercizi con Lean, usa Mathlib allo stesso pin. Per quelli che riguardano `book.json`, usa la copia nella cartella `lean/` del manuale.

::: exercise exr:m3l-find-ties {level=1}
Usa `book.json` per trovare la dichiarazione Lean, il file e lo stato delle etichette `thm:cauchy-schwarz`, `thm:rank-nullity` e `def:orthogonal` di A1.
:::

::: exercise exr:m3l-read-entry {level=1}
Il teorema `Math3Test.double_ne_one` della libreria di test porta l'etichetta `cor:double-ne-one`, e la sua dimostrazione usa l'assioma `Math3Test.fixtureAxiom`. Qual è il suo stato in `book.json`, e quale regola della Sezione 11.2 lo assegna? Una dichiarazione come questa sarebbe ammessa in A1?
:::

::: exercise exr:m3l-labels {level=1}
Quali di queste stringhe sono etichette nel senso della @def:m3l-tie? Per ciascuna che non lo è, indica il motivo: `thm:cauchy-schwarz`, `thm:Cauchy-Schwarz`, `exr:2x2`, `alg:-euclid`, `ex:sum`, `lem:a--b`, `def:`.
:::

::: exercise exr:m3l-extra-axiom {level=2 lean=true}
Scrivi un file con un assioma tuo, un teorema che lo usa e un teorema dimostrato con `native_decide`. Esegui `#print axioms` su entrambi i teoremi. Quale di essi `checkaxioms` rifiuterebbe in una libreria principale, e perché? Dimostra di nuovo il secondo in modo che passi.
:::

::: exercise exr:m3l-stub {level=2 lean=true}
Scrivi, nella forma di math3-lean, un esercizio che dica che $n(n+1)$ è pari per ogni numero naturale $n$: un enunciato di tipo `Prop` con un'etichetta, uno scheletro con `sorry` e una soluzione. Dimostra la soluzione con `Nat.even_mul_succ_self`. Indica il namespace e il file di ogni parte, come se l'esercizio appartenesse al Capitolo 1 di F1.
:::

::: exercise exr:m3l-imports {level=2}
Usa `volumes.json` (Sezione 11.1) e le regole di `checkimports` per decidere quali di questi import passano. Per ciascuno che fallisce, indica il motivo.

1. `Math3/P1/Ch02Random.lean` importa `Math3.A1.Basic`.
2. `Math3/N2/Ch01Paths.lean` importa `Math3.F1.Basic`.
3. `Math3/D1/Ch03Counting.lean` importa `Math3.Exercises.D1.Ch03Counting`.
4. `Math3/Solutions/N1/Ch02Sequences.lean` importa `Math3.Exercises.N1.Ch02Sequences`.
5. `Math3/Core/Order.lean` importa `Mathlib.Order.Basic`.
:::

::: exercise exr:m3l-stated-predicate {level=2}
L'etichetta `def:orthogonal` di A1 appartiene a `Math3.A1.Orthogonal`, con stato `stated`, mentre `def:dot-product` appartiene a `Math3.A1.dot`, con stato `defined`. Entrambe sono definizioni. Spiega la differenza secondo le regole della Sezione 11.2. Una voce `stated` è una lacuna nella libreria?
:::

::: exercise exr:m3l-solution-form {level=3 lean=true}
Enuncia, nella forma della libreria `Exercises`, che $\operatorname{tr}(AB) = \operatorname{tr}(BA)$ per tutte le matrici reali $2 \times 2$ $A$ e $B$, e dimostralo nella forma di `Solutions` con `Matrix.trace_mul_comm`. Quali voci `book.json` registra per l'etichetta, con quali tipi e stati?
:::

::: exercise exr:m3l-renamed {level=3 lean=true}
Al pin, ciascuna di queste dimostrazioni compila con un avviso di deprecazione. Correggi entrambe e verifica le correzioni con `#print axioms`.

```text
example : ¬ BddAbove {p | Nat.Prime p} := Nat.not_bddAbove_setOf_prime

example (s : Finset ℕ) (f g : ℕ → ℕ) (h : ∀ i ∈ s, f i ≤ g i) :
    ∏ i ∈ s, f i ≤ ∏ i ∈ s, g i :=
  Finset.prod_le_prod' h
```
:::

::: exercise exr:m3l-golden {level=3}
Una pull request modifica `bookexport` in modo che scriva anche la data di esecuzione in `book.json`. Quale passaggio di `scripts/ci.sh` fallisce, e perché? Supponi che l'autore aggiorni poi il file golden. Perché la modifica resta comunque una cattiva idea per il manuale?
:::

::: exercise exr:m3l-axioms-exercises {level=3}
Enuncia e dimostra l'analogo della @prop:m3l-axioms-check per una dichiarazione della libreria `Exercises`. Poi spiega la seconda riga della risposta di `checkaxioms` sul modulo di prova nella Sezione 11.3: perché viene segnalato `Math3Test.fixtureAxiom`, benché non sia un teorema?
:::

::: exercise exr:m3l-design {level=4 source=math3lean2026}
In math3-lean un legame collega un'etichetta a una dichiarazione. Progetta un legame più fine che colleghi la dimostrazione del libro, passo per passo, a parti di una dimostrazione Lean, per esempio un legame per ogni lemma della dimostrazione. Indica che cosa memorizzerebbe l'attributo, che cosa conterrebbe `book.json`, che cosa potrebbe verificare `mhb check` e che cosa si romperebbe quando Lean o Mathlib cambiano.
:::
