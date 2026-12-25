---
title: Un piccolo progetto
source: content/F6-category-theory/13-mathlib/07-ctml-project.md
source_hash: "ae730505"
translator: agent
reviewed_by: ""
---

Questa sezione costruisce dall'inizio un piccolo pezzo di teoria delle categorie in Lean. Prende due insiemi parzialmente ordinati finiti, trasforma un'applicazione monotona in un funtore, trasforma una connessione di Galois in un'aggiunzione e verifica le identità triangolari.

## Due insiemi parzialmente ordinati finiti

Il tipo `Fin n` ha come elementi i numeri $0, 1, \dots, n - 1$, ordinati per grandezza. Per la @prop:ctml-preorder-thin, `Fin 4` e `Fin 8` sono categorie con un morfismo `i ⟶ j` per ogni coppia $i \le j$, quindi hanno rispettivamente $10$ e $36$ morfismi. Il progetto usa l'applicazione che raddoppia e l'applicazione che dimezza:
```lean
def dbl (i : Fin 4) : Fin 8 := ⟨2 * i.val, by omega⟩
def half (j : Fin 8) : Fin 4 := ⟨j.val / 2, by omega⟩
```
Un elemento di `Fin n` è un numero accompagnato dalla dimostrazione che è minore di $n$, e la tattica `omega` dimostra le limitazioni $2i < 8$ e $\lfloor j/2 \rfloor < 4$. La divisione `j.val / 2` tra numeri naturali arrotonda per difetto.

## Le applicazioni monotone sono funtori

Un funtore tra preordini manda ogni morfismo `i ⟶ j` in un morfismo `f i ⟶ f j`, quindi richiede che `f i ≤ f j` ogni volta che `i ≤ j`. I due assiomi di un funtore sono uguaglianze tra morfismi di un preordine, e valgono per la @prop:ctml-preorder-thin.

::: proposition prop:ctml-functor-monotone (Le applicazioni monotone sono funtori)
Siano `α` e `β` preordini e sia `f : α → β` monotona. Sia `h` una dimostrazione che `f` è monotona. Allora `Monotone.functor h : α ⥤ β` è un funtore con `obj = f` che manda il morfismo `i ⟶ j` nel morfismo `f i ⟶ f j`.
:::

::: proof
Il morfismo `i ⟶ j` dà `i ≤ j` per `leOfHom`, quindi `h` dà `f i ≤ f j` e `homOfLE` dà il morfismo `f i ⟶ f j`. Gli assiomi `map_id` e `map_comp` confrontano due morfismi `f i ⟶ f k`, e due di questi qualsiasi sono uguali.
:::

::: lean prop:ctml-functor-monotone
:::

Il successore su $\mathbb{N}$ è un esempio. Il lemma `Nat.succ_le_succ` porta $m \le n$ in $m + 1 \le n + 1$, quindi dimostra la monotonia.
```lean
def succF : ℕ ⥤ ℕ := Monotone.functor (f := Nat.succ) (fun _ _ h => Nat.succ_le_succ h)
example : succF.obj 3 = 4 := rfl
```
Anche le applicazioni `dbl` e `half` sono monotone, quindi danno i funtori `Fin 4 ⥤ Fin 8` e `Fin 8 ⥤ Fin 4`. Un terzo esempio è la parte intera inferiore $\mathbb{Q} \to \mathbb{Z}$, che è monotona.

## Le connessioni di Galois sono aggiunzioni

In Mathlib, `GaloisConnection l u` afferma che `l a ≤ b ↔ a ≤ u b` per tutti gli `a` e i `b`: è la condizione dell'@eq:adj-galois per l'aggiunto sinistro `l` e l'aggiunto destro `u`. Le dimostrazioni `gc.monotone_l` e `gc.monotone_u` mostrano che `l` e `u` sono monotone, quindi sono funtori per la @prop:ctml-functor-monotone.

::: theorem thm:ctml-galois-adjunction (Le connessioni di Galois sono aggiunzioni)
Siano `α` e `β` preordini e sia `gc : GaloisConnection l u`. Allora `gc.adjunction : gc.monotone_l.functor ⊣ gc.monotone_u.functor` è un'aggiunzione.
:::

::: proof
Per la @prop:ctml-preorder-thin, il tipo `l a ⟶ b` ha un elemento quando `l a ≤ b` e nessuno negli altri casi. Il tipo `a ⟶ u b` ha un elemento quando `a ≤ u b` e nessuno negli altri casi. Per la connessione di Galois le due condizioni sono equivalenti, quindi esiste una biiezione tra i due tipi. Le uguaglianze di naturalità di `Adjunction.mkOfHomEquiv` confrontano due morfismi di un preordine con la stessa sorgente e la stessa destinazione, quindi valgono. Mathlib costruisce `gc.adjunction` proprio così.
:::

::: lean thm:ctml-galois-adjunction
:::

Per `dbl` e `half` la connessione di Galois afferma che $2i \le j$ esattamente quando $i \le \lfloor j/2 \rfloor$. La tattica `omega` lo dimostra una volta svolte le definizioni.
```lean
theorem gc : GaloisConnection dbl half := by
  intro i j
  simp only [dbl, half, Fin.le_iff_val_le_val]
  omega

def adjDH : gc.monotone_l.functor ⊣ gc.monotone_u.functor := gc.adjunction
```
Il lemma `Fin.le_iff_val_le_val` trasforma `i ≤ j` in `Fin n` nella stessa disuguaglianza tra numeri naturali. Altre due connessioni di Galois di Mathlib danno aggiunzioni nello stesso modo. La prima è `Int.gc_coe_floor`: per un numero razionale $x$ e un intero $n$, $n \le x$ esattamente quando $n \le \lfloor x \rfloor$. La seconda è `Set.image_preimage`: per un'applicazione $f$, l'immagine $f(A)$ sta in $B$ esattamente quando $A$ sta in $f^{-1}(B)$.

## Le identità triangolari

L'unità di `adjDH` in $i$ è il morfismo $i \to \lfloor 2i/2 \rfloor = i$, e la counità in $j$ è il morfismo $2 \lfloor j/2 \rfloor \to j$. L'unità è un'identità, e la counità è un'identità esattamente quando $j$ è pari. La @fig:ctml-project disegna i due funtori.

::: figure fig:ctml-project {fig=f6-ctml-project width=0.95}
Il progetto della sezione. A sinistra: gli insiemi parzialmente ordinati `Fin 4` e `Fin 8` come due catene, con `dbl` che manda $i$ in $2i$ e `half` che manda $j$ in $\lfloor j/2 \rfloor$. A destra: la counità $2 \lfloor j/2 \rfloor \le j$, un'identità per i $4$ valori pari di $j$ e una disuguaglianza stretta per i $4$ valori dispari di $j$. Il programma verifica che $2i \le j$ esattamente quando $i \le \lfloor j/2 \rfloor$, per tutte le $32$ coppie.
:::

Un'identità triangolare è un'uguaglianza tra due morfismi di un preordine con la stessa sorgente e la stessa destinazione, quindi vale per la @prop:ctml-preorder-thin. In Lean, `Subsingleton.elim` la dimostra.
```lean
example (j : Fin 8) : adjDH.unit.app (half j) ≫ (gc.monotone_u.functor).map (adjDH.counit.app j)
    = 𝟙 (half j) := Subsingleton.elim _ _

example (i : Fin 4) : half (dbl i) = i := by
  ext
  simp only [dbl, half]
  omega
```
Il secondo `example` è il fatto che sta dietro l'unità: dimezzare dopo aver raddoppiato restituisce $i$. Quindi l'unità è un isomorfismo e `dbl` immerge `Fin 4` in `Fin 8` come i numeri pari. La counità in $j$ sceglie il più grande numero pari che non supera $j$.

## Strutture e classi {#sec:ctml-link-f4 link=F4}

Questa sezione collega il capitolo a F4, e il resto del libro non dipende da essa. F4 insegna strutture, classi e istanze in Lean, e chiama [[bundled-structure|incapsulata]] una nozione quando una struttura contiene i dati e le dimostrazioni (@def:cls-bundled). Le categorie della @sec:ctml-bundled applicano questa idea due volte. Un morfismo di `GrpCat` contiene un omomorfismo `A →* B`, che F4 chiama incapsulato, e un oggetto di `GrpCat` contiene un tipo con la sua istanza della classe `Group`. Le coercizioni di F4 sono le conversioni della @sec:ctml-bundled, da un oggetto al suo sostegno e da un morfismo alla sua funzione. La classe `Category` è una classe nel senso di F4, e Lean ne trova le istanze con la ricerca di F4.

::: check chk:ctml-project
1. Quali sono i morfismi della counità di `adjDH` in $j = 5$ e in $j = 6$?
2. `half` è anche un aggiunto sinistro di qualche applicazione `Fin 4 → Fin 8`?
3. Perché `Subsingleton.elim` dimostra ogni identità triangolare di `adjDH`?
:::
