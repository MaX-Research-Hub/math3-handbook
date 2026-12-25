---
title: "I tre assiomi"
source: content/F7-type-theory/12-lean-kernel/05-lkern-axioms.md
source_hash: "588176be"
translator: agent
reviewed_by: ""
---

Lean dichiara quattro assiomi sicuri nella sua libreria `Init`, e otto `unsafe`, come `lcProof`, solo per il compilatore, che il kernel rifiuta in una dichiarazione sicura. Dei quattro, `sorryAx` rappresenta una dimostrazione mancante (@sec:lkern-trust). Gli altri tre sono gli [[standard-axioms|assiomi standard]] di F4 (@def:tac-standard-axioms). Questa sezione dimostra il teorema di Diaconescu, che F4 prometteva (@prop:tac-em-from-choice): la scelta, insieme agli altri due, dà il terzo escluso.

## Gli assiomi

Queste sono le tre dichiarazioni, come appaiono nei file `Init/Core.lean` e `Init/Prelude.lean` di Lean 4.36.0:

```lean
axiom propext {a b : Prop} : (a ↔ b) → a = b
axiom Quot.sound : ∀ {α : Sort u} {r : α → α → Prop} {a b : α},
    r a b → Eq (Quot.mk r a) (Quot.mk r b)
axiom Classical.choice {α : Sort u} : Nonempty α → α
```

Per il kernel, ciascuno è un `axiomDecl` (@def:lkern-environment), con un tipo e senza valore, quindi non c'è niente da espandere.

L'assioma `propext` (@def:sfq-propext) dice che due proposizioni equivalenti sono uguali. L'assioma `Classical.choice` prende una dimostrazione che $A$ ha un elemento, una dimostrazione della proposizione `Nonempty A`, e dà un elemento di $A$. Poiché tutte le dimostrazioni di `Nonempty A` sono uguali (@prop:lkern-proof-irrelevance), `Classical.choice` sceglie un elemento di ogni tipo non vuoto, sempre lo stesso.

Da questo assioma la libreria definisce `Classical.choose`. Per un predicato $P$ su $A$ e una dimostrazione $h$ di $\exists x,\ P\,x$, il termine `Classical.choose h` è un elemento di $A$, e `Classical.choose_spec h` dimostra che quell'elemento ha la proprietà $P$.

## Il teorema di Diaconescu

::: theorem thm:lkern-diaconescu (Diaconescu)
Nella teoria dei tipi di Lean, con gli assiomi `Classical.choice` e `propext` e con l'estensionalità funzionale, ogni proposizione $p$ soddisfa $p \vee \neg p$.
:::

::: proof
Definiamo due predicati su `Prop`:

$$
U\,x := (x = \mathrm{True}) \vee p, \qquad V\,x := (x = \mathrm{False}) \vee p .
$$ {#eq:lkern-diaconescu-uv}

Entrambi hanno un elemento: $U\,\mathrm{True}$ vale per la sua parte sinistra, e lo stesso $V\,\mathrm{False}$. Siano $h_U$ e $h_V$ queste due dimostrazioni di esistenza, e siano $u := \mathrm{choose}\,h_U$ e $v := \mathrm{choose}\,h_V$, così che $U\,u$ e $V\,v$ valgono per `choose_spec`.

Primo, $p$ implica $u = v$. Supponiamo $p$. Allora per ogni $x$, $U\,x$ e $V\,x$ valgono tutte e due per la loro parte destra, quindi $U\,x \leftrightarrow V\,x$, e `propext` dà $U\,x = V\,x$. L'estensionalità funzionale dà $U = V$. Ora riscriviamo $U$ in $V$ nel termine $\mathrm{choose}\,h_U$: diventa $\mathrm{choose}\,h'$, con $h'$ una dimostrazione di $\exists x,\ V\,x$. Per l'irrilevanza delle dimostrazioni $h' \equiv h_V$, quindi $u = \mathrm{choose}\,h' = \mathrm{choose}\,h_V = v$.

Secondo, guardiamo i due fatti $U\,u$ e $V\,v$. Se per uno dei due vale la parte destra, allora $p$ vale, e $p \vee \neg p$ segue. Altrimenti $u = \mathrm{True}$ e $v = \mathrm{False}$. Allora $u \neq v$, poiché $\mathrm{True} = \mathrm{False}$ trasformerebbe una dimostrazione di `True` in una dimostrazione di `False`. Per la prima parte, $p$ darebbe $u = v$, quindi $\neg p$ vale, e $p \vee \neg p$ segue di nuovo.
:::

::: lean thm:lkern-diaconescu
:::

La dimostrazione usa ciascuno dei tre assiomi: `Classical.choice` in $u$ e $v$, `propext` in $U\,x = V\,x$, e `Quot.sound` nell'estensionalità funzionale, tramite il @thm:lkern-funext. Usa anche l'irrilevanza delle dimostrazioni, una regola del kernel e non un assioma. La @fig:lkern-diaconescu disegna i due casi. La funzione di scelta non può distinguere in quale caso si trova, ma le sue due risposte ci dicono qual è. È il **teorema di Diaconescu**: Diaconescu lo dimostrò per i topos [@diaconescu1975], dove la scelta rende la logica del topos booleana.

::: figure fig:lkern-diaconescu {fig=f7-lkern-diaconescu width=1.0}
I due predicati della dimostrazione di Diaconescu, ciascuno disegnato come la regione delle proposizioni per cui vale, con `True` e `False` contrassegnati. A sinistra, $p$ è falsa: $U$ vale solo per `True` e $V$ solo per `False`, e la scelta prende $u = \mathrm{True}$ e $v = \mathrm{False}$, che sono diversi. A destra, $p$ è vera: $U$ e $V$ valgono per ogni proposizione e sono uguali, quindi le scelte sono uguali.
:::

Quindi la logica di Lean è classica. L'istanza `Classical.propDecidable` rende ogni proposizione decidibile con `Classical.choice`, senza nessun algoritmo dietro, quindi il codice che la usa deve essere marcato `noncomputable`.

## Classical.em, riga per riga

La libreria dimostra il teorema con il nome `Classical.em`, nel file `Init/Classical.lean`, con lo stesso argomento:

```lean
theorem em (p : Prop) : p ∨ ¬p :=
  let U (x : Prop) : Prop := x = True ∨ p
  let V (x : Prop) : Prop := x = False ∨ p
  have exU : ∃ x, U x := ⟨True, Or.inl rfl⟩
  have exV : ∃ x, V x := ⟨False, Or.inl rfl⟩
  let u : Prop := choose exU
  let v : Prop := choose exV
  have u_def : U u := choose_spec exU
  have v_def : V v := choose_spec exV
  have not_uv_or_p : u ≠ v ∨ p :=
    match u_def, v_def with
    | Or.inr h, _ => Or.inr h
    | _, Or.inr h => Or.inr h
    | Or.inl hut, Or.inl hvf =>
      have hne : u ≠ v := by simp [hvf, hut]
      Or.inl hne
  have p_implies_uv : p → u = v :=
    fun hp =>
    have hpred : U = V :=
      funext fun x =>
        have hl : (x = True ∨ p) → (x = False ∨ p) :=
          fun _ => Or.inr hp
        have hr : (x = False ∨ p) → (x = True ∨ p) :=
          fun _ => Or.inr hp
        show (x = True ∨ p) = (x = False ∨ p) from
          propext (Iff.intro hl hr)
    have h₀ : ∀ exU exV, @choose _ U exU = @choose _ V exV := by
      rw [hpred]; intros; rfl
    show u = v from h₀ _ _
  match not_uv_or_p with
  | Or.inl hne => Or.inr (mt p_implies_uv hne)
  | Or.inr h   => Or.inl h
```

::: proposition prop:lkern-em-classical (Classical.em) {lean="none: the statement is about a proof term and the output of print axioms, which a statement in Lean cannot express"}
Il termine `Classical.em` di Lean 4.36.0 è la dimostrazione del @thm:lkern-diaconescu, e `#print axioms Classical.em` stampa `[propext, Classical.choice, Quot.sound]`.
:::

::: proof
Leggiamo il termine riga per riga. I due `let` definiscono $U$ e $V$ dell'@eq:lkern-diaconescu-uv; per il kernel, sono nodi `letE`, tolti da passi ζ. I due `have` sono le dimostrazioni di esistenza $h_U$ e $h_V$, e `u`, `v`, `u_def` e `v_def` sono le scelte e le loro proprietà. Il termine `not_uv_or_p` è l'analisi per casi della seconda parte della dimostrazione: il `match` diventa un'applicazione del ricursore di `Or`, e la tattica `simp` dimostra $u \neq v$ da $u = \mathrm{True}$ e $v = \mathrm{False}$. Il termine `p_implies_uv` è la prima parte: `hpred` è $U = V$ per `funext` e `propext`, e `h₀` riscrive $U$ in $V$ con `rw`. Dopo la riscrittura entrambi i membri sono `choose` di una dimostrazione di $\exists x,\ V\,x$, e `rfl` chiude l'obiettivo per l'irrilevanza delle dimostrazioni. L'ultimo `match` mette insieme le due parti, con `mt` per la contronominale. Le costanti `choose` e `choose_spec` dipendono da `Classical.choice`, `funext` da `Quot.sound` (@thm:lkern-funext), e `propext` è usato per nome. Le altre costanti del termine, tra cui quelle della dimostrazione con `simp`, non aggiungono altri assiomi, come `#print axioms` mostra per ciascuna di esse. Quindi la lista contiene questi tre assiomi.
:::

::: check chk:lkern-axioms
1. Quale dei tre assiomi usa la dimostrazione del @thm:lkern-diaconescu nel passo $U = V$?
2. Perché la dimostrazione ha bisogno di $\mathrm{choose}\,h' = \mathrm{choose}\,h_V$ per due dimostrazioni $h'$ e $h_V$, e quale regola del kernel la dà?
:::
