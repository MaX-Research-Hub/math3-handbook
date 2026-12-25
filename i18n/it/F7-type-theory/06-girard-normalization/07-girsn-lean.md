---
title: "Candidati in Lean"
source: content/F7-type-theory/06-girard-normalization/07-girsn-lean.md
source_hash: "49a72eae"
translator: agent
reviewed_by: ""
---

La definizione di candidato quantifica sui termini, e l'interpretazione di $\forall X.A$ quantifica su tutti i candidati. In Lean, un insieme di termini è un predicato `R : T → Prop`, e il quantificatore su tutti i candidati è un termine della forma `∀ R : T → Prop, ...`. Questa sezione scrive le condizioni in Lean e mostra dove l'impredicatività di `Prop` (@sec:sysf-impredicative) sorregge la dimostrazione.

Il codice seguente funziona per qualsiasi tipo `T` di termini con una riduzione in un passo `Step` e un predicato `Neutral`. SN è un predicato induttivo: un termine appartiene a SN quando tutti i suoi ridotti in un passo vi appartengono, che è la forma della dimostrazione di CR3 nella @prop:girsn-sn-candidate. Un candidato è una struttura con un campo per ciascuna condizione.

```lean
namespace Girsn
universe u
variable {T : Type u} (Step : T → T → Prop) (Neutral : T → Prop)

inductive SN : T → Prop where
  | intro {m : T} : (∀ n, Step m n → SN n) → SN m

structure Candidate (R : T → Prop) : Prop where
  cr1 : ∀ m, R m → SN Step m
  cr2 : ∀ m n, R m → Step m n → R n
  cr3 : ∀ m, Neutral m → (∀ n, Step m n → R n) → R m

theorem sn_candidate : Candidate Step Neutral (SN Step) where
  cr1 := fun _ h => h
  cr2 := fun _ _ h hs => match h with | .intro k => k _ hs
  cr3 := fun _ _ k => .intro k
```

L'intersezione della @prop:girsn-forall è la riga per $\forall X.A$ della @def:girsn-interpretation, con `F R` l'interpretazione di $A$ quando $X$ è letto come `R`:

```lean
def Inter (F : (T → Prop) → T → Prop) : T → Prop :=
  fun m => ∀ R, Candidate Step Neutral R → F R m

theorem inter_candidate (F : (T → Prop) → T → Prop)
    (hF : ∀ R, Candidate Step Neutral R → Candidate Step Neutral (F R)) :
    Candidate Step Neutral (Inter Step Neutral F) where
  cr1 := fun m h => (hF _ (sn_candidate Step Neutral)).cr1 m (h _ (sn_candidate Step Neutral))
  cr2 := fun m n h hs R hR => (hF R hR).cr2 m n (h R hR) hs
  cr3 := fun m hn k R hR => (hF R hR).cr3 m hn (fun n hs => k n hs R hR)
end Girsn
```

La dimostrazione di `cr1` usa il candidato SN, come fa la dimostrazione del @thm:girsn-candidates: la famiglia deve avere un membro. Lean 4.36.0 accetta il file, e `#print axioms Girsn.inter_candidate` riporta che non dipende da nessun assioma.

Il tipo di `Inter` mostra l'impredicatività. `#check @Girsn.Inter` dà

```text
{T : Type u_1} → (T → T → Prop) → (T → Prop) → ((T → Prop) → T → Prop) → T → Prop
```

Il valore `Inter Step Neutral F m` quantifica su tutti gli `R : T → Prop`, un tipo in `Type u`, eppure è un `Prop`. Quindi `Inter Step Neutral F` è di nuovo un predicato `T → Prop`, uno degli `R` su cui quantifica, e una dimostrazione successiva può passarlo a `hF`. Questo è il passo del caso ${\forall}\mathrm{E}$ nel @thm:girsn-adequacy, dove il candidato $[\![C]\!]\rho$ può essere costruito con la stessa intersezione. Con insiemi di termini di tipo `Type`, la stessa definizione esce dall'universo:

```lean
def InterT (F : (Nat → Type) → Nat → Type) (m : Nat) := ∀ R : Nat → Type, F R m
#check @InterT   -- ((Nat → Type) → Nat → Type) → Nat → Type 1
```

Il risultato sta in `Type 1`, quindi `InterT F` non è uno degli `R : Nat → Type` e non può essere passato di nuovo a `F`. Una teoria predicativa, con una gerarchia di universi e nessun sort impredicativo, non può enunciare l'interpretazione di $\forall X.A$ in questa forma. La dimostrazione completa del @thm:girsn-girard in Lean aggiunge i termini del Sistema F con indici di de Bruijn, i lemmi di sostituzione e l'induzione del @thm:girsn-adequacy, e l'@exr:girsn-lean-cr2 la inizia.
