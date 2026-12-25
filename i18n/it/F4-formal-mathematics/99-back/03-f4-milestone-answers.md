---
title: Risposte alla verifica del traguardo
source: content/F4-formal-mathematics/99-back/03-f4-milestone-answers.md
source_hash: "f1addb6f"
translator: agent
reviewed_by: ""
---

Queste sono le risposte alla @sec:f4-milestone-check. Le risposte in Lean sono state verificate al pin del libro. Dopo ogni risposta, le parentesi indicano le sezioni da rileggere. Anche un'altra dimostrazione che Lean accetta è corretta.

## Il linguaggio

1. L'infoview mostra il contesto `x : ℕ` e `hx : x > 0`, poi il tornello e la meta: `⊢ x ≠ 0`. La tattica `intro` scrive un `fun` nel termine della dimostrazione, un `fun` per ogni nome. (La @sec:ide-infoview e la @sec:tac-basic.)
2. L'addizione su `ℕ` è definita per ricorsione sul secondo argomento, quindi `n + 0` si calcola in `n`, e i due membri sono uguali per definizione. Il termine `0 + n` non si calcola, poiché `n` è una variabile e la ricorsione non può fare un passo su di essa. Quindi `0 + n = n` richiede una dimostrazione per induzione, come `Nat.zero_add`. (La @sec:typ-recursion e la @sec:typ-defeq.)
3. Il tipo `¬p` è `p → False`. Un termine di dimostrazione di `p → ¬¬p` è `fun hp hnp => hnp hp`: prende una dimostrazione `hp : p` e una dimostrazione `hnp : p → False`, e applica `hnp` a `hp` per ottenere un termine di `False`. (La @sec:typ-propositions e la @sec:tac-terms.)
4. Ecco le due dimostrazioni.

    ```lean
    example : ∀ (p q : Prop), p ∧ q → q ∧ p := by
      intro p q h
      obtain ⟨hp, hq⟩ := h
      exact ⟨hq, hp⟩

    example : ∀ (p q : Prop), p ∧ q → q ∧ p :=
      fun _ _ ⟨hp, hq⟩ => ⟨hq, hp⟩
    ```

    Il termine è il termine di dimostrazione che le tattiche costruiscono, scritto a mano. (La @sec:tac-basic, la @sec:tac-terms e la @sec:tac-translate.)
5. Un'applicazione lineare incapsulata è un singolo valore di una struttura che contiene la funzione e le dimostrazioni delle due leggi. Mathlib incapsula le applicazioni che compone spesso. Allora `f.comp g` e `f + g` sono di nuovo applicazioni incapsulate, con le dimostrazioni date una volta sola nella libreria, e un lemma prende un argomento dove la forma non incapsulata ne richiede due. L'argomento `[Module K V]` chiede a Lean di trovare un'istanza della classe `Module K V` mediante ricerca di istanze. (La @sec:cls-subtypes, la @sec:cls-classes e la @sec:cls-search.)

## La libreria

6. I nomi sono `le_of_lt` e `add_comm`: la conclusione viene prima, poi `_of_` e l'ipotesi. Il termine `h.le` sta per `LT.lt.le h`. La testa del tipo di `h` è `LT.lt`, quindi la notazione con punto cerca `le` nel namespace `LT.lt`, e Mathlib vi mette `le_of_lt` sotto il nome `LT.lt.le`. (La @sec:mlib-naming e la @sec:mlib-namespaces.)
7. La query `⊢ ?f '' (?s ∪ ?t) = ?f '' ?s ∪ ?f '' ?t` chiede questa conclusione, con la stessa applicazione e gli stessi insiemi in tutte le posizioni. Tra le sue risposte c'è `Set.image_union`. Verifica il nome con `#check` nel tuo progetto. (La @sec:srch-pattern e la @sec:srch-guess.)
8. Queste tattiche chiudono i cinque obiettivi. (La @sec:auto-numbers, la @sec:auto-algebra e la @sec:auto-inequalities.)
    1. `ring`, poiché entrambi i membri hanno la stessa forma normale in un anello commutativo.
    2. `omega`, che conosce la sottrazione su `ℕ`.
    3. `linarith`.
    4. `norm_num`.
    5. `positivity`.
9. L'obiettivo negato è $x + y \ge 5$. Somma $1$ volta $2 - x \ge 0$, $1$ volta $3 - y > 0$ e $1$ volta $x + y - 5 \ge 0$. La somma è $0 > 0$, una contraddizione. Quindi i coefficienti sono $1$, $1$ e $1$. (La @sec:auto-inequalities.)
10. Una controimmagine è definita tramite l'appartenenza di `f x`, quindi entrambi i membri dell'appartenenza sono coppie delle stesse due dimostrazioni.

    ```lean
    example {α β : Type*} (f : α → β) (s t : Set β) :
        f ⁻¹' (s ∩ t) = f ⁻¹' s ∩ f ⁻¹' t := by
      ext x
      constructor
      · intro h
        exact ⟨h.1, h.2⟩
      · rintro ⟨hs, ht⟩
        exact ⟨hs, ht⟩
    ```

    (la @sec:sfq-sets e la @sec:sfq-images.)
11. Lean chiede una dimostrazione che la funzione assuma lo stesso valore su due elementi correlati. Senza di essa il valore su una classe dipenderebbe dall'elemento che scegliamo dalla classe, e la funzione non sarebbe ben definita. `Quotient.sound` deriva da `Quot.sound`, uno dei tre assiomi di Lean. (La @sec:sfq-quotients e la @sec:tac-kernel.)

## Un capitolo formalizzato

12. Prendi per `V` il prodotto `K × (ℕ → K)`, di dimensione infinita, e per `T` la proiezione sul secondo fattore. In Mathlib `Module.finrank` è $0$ per uno spazio di dimensione infinita. Il nucleo `K × {0}` ha `finrank` $1$, l'immagine `ℕ → K` ha `finrank` $0$, e `V` ha `finrank` $0$, quindi l'enunciato dice $0 = 1 + 0$. Il verificatore accetta ogni enunciato la cui dimostrazione è `sorry`, vero o falso che sia. Solo chi confronta l'enunciato con A1 trova l'errore. (La @sec:fla-plan e la @sec:fla-dimension.)
13. Il teorema di Mathlib dà `finrank (range T) + finrank (ker T) = 3`. L'immagine è un sottospazio di `Fin 2 → ℝ`, quindi `Submodule.finrank_le` limita la sua `finrank` a 2. Allora `omega` conclude.

    ```lean
    example (T : (Fin 3 → ℝ) →ₗ[ℝ] (Fin 2 → ℝ)) :
        1 ≤ Module.finrank ℝ (LinearMap.ker T) := by
      have h := LinearMap.finrank_range_add_finrank_ker T
      have h2 := Submodule.finrank_le (LinearMap.range T)
      simp only [Module.finrank_fin_fun] at h h2
      omega
    ```

    Quindi il nucleo non è nullo, e nessuna applicazione lineare da $\mathbb{R}^3$ a $\mathbb{R}^2$ è iniettiva. (La @sec:fla-rank-nullity e la @sec:fla-corollaries.)

## Progetti grandi

14. Un ordine topologico è A, B, C, D, E. Il nodo C è pronto, poiché usa solo A, e A è dimostrato. I nodi D ed E non sono pronti, poiché D usa C ed E usa D. Quindi solo un nodo è pronto, e solo una persona può lavorare adesso. Quando C è dimostrato, D è pronto. (La @sec:blue-blueprint.)
15. L'attributo collega la dichiarazione all'etichetta `thm:fla-rank-nullity` del manuale, e verifica che l'etichetta abbia la forma `tipo:slug`. `bookexport` scrive una voce con l'etichetta, il nome, il file, le righe, l'enunciato, gli assiomi, il tipo e lo stato. `checkaxioms` accetta solo `propext`, `Classical.choice` e `Quot.sound`. Un `sorry` nella dimostrazione aggiunge `sorryAx`, e una dimostrazione con `native_decide` aggiunge un assioma che si fida del compilatore. Ciascuno di essi fa sì che `checkaxioms` respinga il teorema. (La @sec:m3l-attribute e la @sec:m3l-checks.)
