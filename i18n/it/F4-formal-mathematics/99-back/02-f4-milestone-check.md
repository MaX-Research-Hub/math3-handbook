---
title: Verifica del traguardo
source: content/F4-formal-mathematics/99-back/02-f4-milestone-check.md
source_hash: "5d6b9607"
translator: agent
reviewed_by: ""
---

Questa verifica controlla il traguardo del libro: puoi formalizzare in modo completo un capitolo di A1, dalle definizioni fino al teorema rango-nullità, nello stile di math3-lean. Contiene 15 domande, una o due per ogni capitolo. Svolgi in Lean, in un progetto con Mathlib al pin del libro, le domande che lo richiedono; per le altre usa una matita. Di solito bastano circa 90 minuti. Le risposte si trovano nella @sec:f4-milestone-answers e ogni risposta indica le sezioni da rileggere.

## Il linguaggio

1. Posiziona il cursore dopo la riga `intro x hx` in una dimostrazione dell'obiettivo `∀ x : ℕ, x > 0 → x ≠ 0`. Scrivi ciò che mostra l'infoview. Quale tattica scrive un `fun` nel termine della dimostrazione?
2. Lean accetta `example (n : ℕ) : n + 0 = n := rfl`, ma rifiuta `example (n : ℕ) : 0 + n = n := rfl`. Spiega perché.
3. Scrivi il tipo `¬p` come tipo funzione. Poi dai una dimostrazione come termine di `p → ¬¬p`, senza tattiche.
4. Dimostra `∀ (p q : Prop), p ∧ q → q ∧ p` due volte: una volta con le tattiche `intro`, `obtain` ed `exact`, e una volta come termine.
5. Le applicazioni lineari `V →ₗ[K] W` di Mathlib sono incapsulate (*bundled*), mentre `Continuous f` è una proprietà di una funzione. Spiega che cosa significa «incapsulato» qui e perché Mathlib incapsula le applicazioni lineari. Che cosa chiedono a Lean le parentesi quadre dell'argomento `[Module K V]`?

## La libreria

6. Indovina i nomi in Mathlib degli enunciati `a < b → a ≤ b` e `a + b = b + a`. Per `h : a < b`, che cosa rappresenta `h.le` e perché Lean lo trova?
7. Scrivi un pattern Loogle che trovi l'enunciato «l'immagine di un'unione è l'unione delle immagini». Indica il nome del lemma che trova.
8. Per ogni obiettivo, indica una tattica che lo chiude. Non usare `exact?`.
    1. `(a + b) ^ 2 = a ^ 2 + 2 * a * b + b ^ 2`, con `a b : ℝ`
    2. `n - 1 ≥ 2`, con `n : ℕ` e `h : n ≥ 3`
    3. `x + y < 5`, con `x y : ℝ`, `h1 : x ≤ 2` e `h2 : y < 3`
    4. `Nat.Prime 97`
    5. `0 < x ^ 2 + 1`, con `x : ℝ`
9. Per l'Obiettivo 3 della Domanda 8, da' il certificato che `linarith` trova: i coefficienti delle ipotesi e dell'obiettivo negato, e la contraddizione che ne deriva.
10. Dimostra in Lean che `f ⁻¹' (s ∩ t) = f ⁻¹' s ∩ f ⁻¹' t` per `f : α → β` e `s t : Set β`, usando `ext` e senza `simp`.
11. Una funzione su un tipo quoziente è costruita con `Quotient.lift`. Quale dimostrazione chiede Lean e perché? Quale assioma di Lean sta dietro `Quotient.sound`?

## Un capitolo formalizzato

12. Un lettore enuncia in Lean il teorema rango-nullità per `T : V →ₗ[K] W` e dimentica l'ipotesi `[FiniteDimensional K V]`. Da' uno spazio `V` e un'applicazione `T` per cui l'enunciato è falso. Perché il verificatore non rileva questo errore quando la dimostrazione è `sorry`?
13. Dimostra in Lean che ogni applicazione lineare `T : (Fin 3 → ℝ) →ₗ[ℝ] (Fin 2 → ℝ)` soddisfa `1 ≤ Module.finrank ℝ (LinearMap.ker T)`. Usa il teorema rango-nullità di Mathlib, `LinearMap.finrank_range_add_finrank_ker`, e il limite `Submodule.finrank_le` su un sottospazio.

## Progetti di grandi dimensioni

14. Un blueprint ha cinque nodi. Il nodo B usa A, il nodo C usa A, il nodo D usa B e C, e il nodo E usa D. I nodi A e B sono dimostrati. Da' un ordine topologico dei nodi e indica quali nodi sono pronti. Due persone possono lavorare contemporaneamente in questo momento?
15. Un teorema di math3-lean porta `@[book "thm:fla-rank-nullity"]`. Che cosa fa l'attributo e che cosa scrive `bookexport` per esso? Lo strumento `checkaxioms` rifiuta il teorema dopo una modifica. Indica i tre assiomi che accetta e da' due cause del rifiuto.

## Da dove iniziare

Se ne sbagli al massimo 3, hai raggiunto il traguardo. Formalizza un capitolo di un altro volume che conosci, nello stesso modo del Capitolo 9: pianifica gli enunciati, scrivili con `sorry`, confronta ogni enunciato con il libro e poi dimostrali. Se hai sbagliato una domanda, rileggi le sezioni indicate nella relativa risposta e riprova.
