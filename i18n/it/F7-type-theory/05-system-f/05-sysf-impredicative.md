---
title: "Impredicatività"
source: content/F7-type-theory/05-system-f/05-sysf-impredicative.md
source_hash: "4ddc952c"
translator: agent
reviewed_by: ""
---

Una definizione è impredicativa quando quantifica su una raccolta che contiene l'oggetto che essa definisce. Russell e Poincaré vedevano in queste definizioni l'origine dei paradossi, e la teoria dei tipi ramificata di Russell le vieta. Il tipo $\forall X.X \to X$ è impredicativo: $X$ varia su tutti i tipi, e $\forall X.X \to X$ è uno di essi. Perciò il Sistema F ammette l'istanza $\mathrm{id}\,[\forall X.X \to X]$, e $\mathrm{id}\,[\forall X.X \to X]\,\mathrm{id}$ è un termine del tipo di $\mathrm{id}$.

Le codifiche della @sec:sysf-encodings dipendono da questo. Il predecessore usa il numerale $\overline{n}$, un elemento di $\mathrm{Nat} = \forall X.(X \to X) \to X \to X$, sul tipo $\mathrm{Nat} \times \mathrm{Nat}$, che contiene $\mathrm{Nat}$. Un sistema predicativo, in cui $\forall X$ varia solo su tipi più piccoli del tipo che definisce, vieta questa istanza. È la stessa caratteristica a rendere difficile la normalizzazione. Il metodo di Tait nel Capitolo 2 definisce i termini riducibili di un tipo a partire da quelli delle sue parti. Ma le parti di $\forall X.A$ sono tutte le sue istanze $A[X := B]$, e alcune di esse sono più grandi di $\forall X.A$. Il Capitolo 6 mostra come Girard aggirò il problema.

## Nessun modello negli insiemi

Nel λ-calcolo con tipi semplici un tipo può essere letto come un insieme: un atomo come un insieme qualsiasi, e $A \to B$ come l'insieme di tutte le funzioni dall'insieme di $A$ a quello di $B$. Un termine è allora una funzione, e termini β-uguali sono la stessa funzione. Per il Sistema F questa lettura non funziona.

::: theorem thm:sysf-reynolds (Reynolds) {lean="none: the statement is about models of System F in classical set theory, which are not defined in Lean"}
Sia dato un modello del Sistema F nella teoria degli insiemi classica che associ un insieme a ogni tipo e un elemento di quell'insieme a ogni termine, una volta che le variabili libere sono mandate a insiemi ed elementi. Supponiamo che il modello abbia queste proprietà:
1. una variabile di tipo dà l'insieme a cui è mandata, e $A \to B$ dà l'insieme di tutte le funzioni dall'insieme di $A$ a quello di $B$;
2. un elemento dell'insieme di $\forall X.A$ dà un elemento dell'insieme di $A$ per ogni insieme a cui $X$ è mandato, ed è determinato da essi;
3. $A[X := B]$ dà l'insieme di $A$ con $X$ mandato all'insieme di $B$;
4. $M\,N$ dà la funzione di $M$ applicata all'elemento di $N$, $M\,[B]$ dà l'elemento di $M$ nell'insieme di $B$, e termini β-uguali danno lo stesso elemento.

Allora $\mathrm{true}$ e $\mathrm{false}$ danno lo stesso elemento.
:::

Enunciamo il teorema senza dimostrazione [@reynolds1984]. La dimostrazione prende il tipo $T = \forall X.(F(X) \to X) \to X$ con $F(X) = (X \to \mathrm{Bool}) \to \mathrm{Bool}$. In un modello così l'insieme di $T$ conterrebbe una copia dell'insieme delle proprie parti, e il teorema di Cantor lo vieta.

## Impredicatività in Lean

Lean ha l'impredicatività in un solo punto: il tipo `Prop` delle proposizioni. Una proposizione può quantificare su tutte le proposizioni, mentre un tipo che quantifica su tutti i tipi di `Type` vive in un universo più in alto, come F4 ha spiegato per gli universi (@def:typ-universe):

```lean
#check (∀ p : Prop, p)        -- ∀ (p : Prop), p : Prop
#check (∀ α : Type, α → α)    -- (α : Type) → α → α : Type 1

theorem pid : ∀ p : Prop, p → p := fun _ h => h
example : ∀ p : Prop, p → p := pid (∀ p : Prop, p → p) pid

def tid : ∀ α : Type, α → α := fun _ a => a
```

Lean applica la dimostrazione `pid` di $\forall p.\,p \to p$ al proprio enunciato e a sé stessa, come il Sistema F fa con $\mathrm{id}$. La stessa applicazione di `tid` non funziona. Per `tid (∀ α : Type, α → α) tid` Lean segnala un errore di tipo nell'applicazione: l'argomento `(α : Type) → α → α` ha tipo `Type 1`, ma `tid` si aspetta un tipo di `Type`. L'impredicatività di `Prop` è innocua perché una dimostrazione di una proposizione non porta dati, per l'irrilevanza delle dimostrazioni di F4 (@prop:typ-proof-irrelevance), e Lean non ha un tipo di tutti i tipi, che sarebbe incoerente (@prop:typ-no-type-in-type). Il Capitolo 10 ritorna su questo paradosso.
