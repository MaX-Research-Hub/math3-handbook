---
title: "I tipi W"
source: content/F7-type-theory/08-inductive-types/05-indt-w-types.md
source_hash: "f5878339"
translator: agent
reviewed_by: ""
---

Martin-Löf trovò un tipo induttivo che li comprende tutti [@martinlof1984]. I suoi valori sono alberi ben fondati: un nodo porta un'etichetta, e l'etichetta dice quanti rami escono dal nodo e come sono indicizzati.

::: definition def:indt-w-type (Tipo W)
Sia $A$ un tipo e $B : A \to \mathrm{Type}$. Il **tipo W** $\mathrm{W}_{a : A}\,B\,a$ è il tipo induttivo con un unico costruttore
$$ \mathrm{sup} : (a : A) \to (B\,a \to \mathrm{W}_{a : A}\,B\,a) \to \mathrm{W}_{a : A}\,B\,a. $$
Un valore $\mathrm{sup}\,a\,f$ è un nodo con etichetta $a$ e un sottoalbero $f\,b$ per ogni $b : B\,a$. Un'etichetta $a$ con $B\,a$ vuoto dà una foglia.
:::

::: lean def:indt-w-type
:::

Qui $(a : A) \to \dots$ è il tipo $\Pi a{:}A.\dots$ della @def:dept-pi nella notazione di Lean. L'argomento di $\mathrm{sup}$ di tipo $B\,a \to \mathrm{W}$ è strettamente positivo, con $\mathrm{W}$ come risultato, quindi si applica la ricetta della @def:indt-recursor. Scrivendo $\mathrm{W}$ per $\mathrm{W}_{a : A}\,B\,a$, il ricursore e la sua regola ι sono
$$ \begin{aligned} \mathrm{W.rec} : {} & \{\mathrm{motive} : \mathrm{W} \to \mathrm{Sort}\,u\} \\ &\to \big((a : A) \to (f : B\,a \to \mathrm{W}) \to ((b : B\,a) \to \mathrm{motive}\,(f\,b)) \to \mathrm{motive}\,(\mathrm{sup}\,a\,f)\big) \\ &\to (t : \mathrm{W}) \to \mathrm{motive}\,t, \end{aligned} $$
$$ \mathrm{W.rec}\,s\,(\mathrm{sup}\,a\,f) \to s\,a\,f\,(\lambda b.\,\mathrm{W.rec}\,s\,(f\,b)). $$
Questa è la regola di eliminazione di Martin-Löf. In Lean il tipo è `WType β` per `β : α → Type`, con costruttore `WType.mk` per $\mathrm{sup}$.

## Numeri e alberi

Per i numeri naturali prendiamo due etichette, `zero` senza rami e `succ` con uno. Mathlib le ha come `WType.Natα`, con `WType.Natβ zero = Empty` e `WType.Natβ succ = Unit`. La @fig:indt-w-tree disegna l'albero del numero 2.

::: figure fig:indt-w-tree {fig=f7-indt-w-tree width=1.0}
Due alberi di tipi W. A sinistra, il numero 2 come $\mathrm{sup}\,\mathrm{succ}\,(\lambda \_.\,\mathrm{sup}\,\mathrm{succ}\,(\lambda \_.\,\mathrm{sup}\,\mathrm{zero}\,e))$, dove $e$ è la funzione dal tipo vuoto. A destra, l'albero binario con radice $5$, una foglia a sinistra e il nodo $6$ a destra, con etichette in `Option Nat` e rami indicizzati da `Bool`.
:::

::: proposition prop:indt-nat-w (ℕ come tipo W)
Sia $N = \mathrm{W}_{a : \mathrm{Nat}\alpha}\,\mathrm{Nat}\beta\,a$ e definiamo $\mathit{to} : \mathbb{N} \to N$ e $\mathit{from} : N \to \mathbb{N}$ con
$$ \begin{gathered} \mathit{to}\,0 = \mathrm{sup}\,\mathrm{zero}\,e, \quad \mathit{to}\,(n + 1) = \mathrm{sup}\,\mathrm{succ}\,(\lambda \_.\,\mathit{to}\,n), \\ \mathit{from}\,(\mathrm{sup}\,\mathrm{zero}\,f) = 0, \quad \mathit{from}\,(\mathrm{sup}\,\mathrm{succ}\,f) = \mathit{from}\,(f\,()) + 1, \end{gathered} $$
dove $e : \mathrm{Empty} \to N$ è la funzione dal tipo vuoto. Allora $\mathit{from}\,(\mathit{to}\,n) = n$ per ogni $n$, e con l'estensionalità funzionale $\mathit{to}\,(\mathit{from}\,w) = w$ per ogni $w$.
:::

::: proof
La funzione $\mathit{to}$ è `Nat.rec`, e $\mathit{from}$ è `W.rec` con un'analisi per casi sull'etichetta, quindi le equazioni sono passi ι. Per induzione su $n$, $\mathit{from}\,(\mathit{to}\,(n+1)) = \mathit{from}\,(\mathit{to}\,n) + 1 = n + 1$.

Per l'altro verso usiamo il ricursore di $N$ con valori nelle proposizioni. Per $\mathrm{sup}\,\mathrm{zero}\,f$ otteniamo $\mathit{to}\,0 = \mathrm{sup}\,\mathrm{zero}\,e$, e $e = f$ per l'estensionalità funzionale, poiché due funzioni dal tipo vuoto coincidono in ogni punto. Per $\mathrm{sup}\,\mathrm{succ}\,f$ l'ipotesi è $\mathit{to}\,(\mathit{from}\,(f\,b)) = f\,b$ per ogni $b : \mathrm{Unit}$. Allora $\mathit{to}\,(\mathit{from}\,(\mathrm{sup}\,\mathrm{succ}\,f)) = \mathrm{sup}\,\mathrm{succ}\,(\lambda \_.\,\mathit{to}\,(\mathit{from}\,(f\,())))$, la cui funzione coincide con $f$ nell'unico punto $()$, quindi è uguale a $f$ per l'estensionalità funzionale.
:::

::: lean prop:indt-nat-w
:::

In Mathlib le funzioni sono `WType.ofNat` e `WType.toNat`, e l'equivalenza è `WType.equivNat`. Una lista è un albero con etichette `Option α`, dove `none` non ha rami e `some a` ne ha uno per la coda. Un albero binario ha le stesse etichette, con due rami per `some a`, indicizzati da `Bool`:

```lean
example : WType.toNat (WType.ofNat 3) = 3 := rfl
#check WType.equivNat   -- WType.equivNat : WType WType.Natβ ≃ ℕ

def TreeB (α : Type) : Option α → Type
  | none => Empty
  | some _ => Bool
abbrev WTree (α : Type) := WType (TreeB α)
def WTree.leaf {α : Type} : WTree α := ⟨none, Empty.elim⟩
def WTree.node {α : Type} (l : WTree α) (a : α) (r : WTree α) : WTree α :=
  ⟨some a, fun b : Bool => cond b r l⟩
theorem leaf_eq {α : Type} (f : TreeB α none → WTree α) : (⟨none, f⟩ : WTree α) = WTree.leaf := by
  congr
  funext e
  exact e.elim
#print axioms leaf_eq   -- 'leaf_eq' depends on axioms: [Quot.sound]
```

Il teorema `leaf_eq` afferma che c'è una sola foglia, e la sua dimostrazione usa `Quot.sound`, l'assioma da cui Lean dimostra `funext`.

## L'algebra iniziale

Con un motivo che non dipende dall'albero, il ricursore di un tipo W è un *fold*. Trasforma un modo di costruire un valore a partire da un'etichetta e dai valori dei rami in una funzione su tutti gli alberi, l'unica che soddisfa l'equazione di fold. Di seguito, $\Sigma_{a : A}\,X$ è il tipo Σ $\Sigma a{:}A.X$ della @def:dept-sigma, e scriviamo le sue coppie come $\langle a, r \rangle$.

::: theorem thm:indt-w-initial (I tipi W sono iniziali)
Sia $C$ un tipo e $c : (\Sigma_{a : A}\,(B\,a \to C)) \to C$. Allora $h = \mathrm{W.rec}\,(\lambda a\,f\,r.\,c\,\langle a, r \rangle) : \mathrm{W} \to C$ soddisfa
$$ h\,(\mathrm{sup}\,a\,f) = c\,\langle a, h \circ f \rangle $$
per ogni $a$ e $f$, come uguaglianza definizionale. Con l'estensionalità funzionale, ogni $k : \mathrm{W} \to C$ che soddisfa la stessa equazione è uguale a $h$ su ogni albero.
:::

::: proof
Per la regola ι, $h\,(\mathrm{sup}\,a\,f) \to c\,\langle a, \lambda b.\,h\,(f\,b) \rangle$, e $\lambda b.\,h\,(f\,b)$ è $h \circ f$. Per l'unicità, dimostriamo $k\,t = h\,t$ per induzione su $t$. Per $\mathrm{sup}\,a\,f$ l'ipotesi dà $k\,(f\,b) = h\,(f\,b)$ per ogni $b : B\,a$, quindi $k \circ f = h \circ f$ per l'estensionalità funzionale, e
$$ k\,(\mathrm{sup}\,a\,f) = c\,\langle a, k \circ f \rangle = c\,\langle a, h \circ f \rangle = h\,(\mathrm{sup}\,a\,f). $$
:::

::: lean thm:indt-w-initial
:::

Quindi $\mathrm{sup}$ rende $\mathrm{W}$ l'algebra iniziale del funtore $X \mapsto \Sigma_{a : A}\,(B\,a \to X)$. In Lean $h$ è `WType.elim C c`, e `WType.equivSigma` dà $\mathrm{W} \simeq \Sigma_{a : A}\,(B\,a \to \mathrm{W})$, con $\mathrm{sup}$ come sua inversa.

## Quali tipi sono tipi W

Prendi una dichiarazione senza indici, in cui ogni argomento ricorsivo ha tipo $(\vec{y} : \vec{B}) \to T\,\vec{p}$ e nessun tipo di argomento usa un argomento ricorsivo. Un'etichetta è un costruttore $c_j$ con valori per i suoi argomenti non ricorsivi, e i suoi rami sono dati da un argomento ricorsivo $l$ con valori per $\vec{y}$, con $\mathrm{Unit}$ quando $r = 0$.

Il ricursore del tipo W dà un fold su $T$ le cui regole ι valgono per definizione, ma il principio di induzione richiede l'estensionalità funzionale, che rende tutti gli alberi $\mathrm{sup}\,\mathrm{zero}\,f$ uguali allo zero codificato. Con essa la codifica è un'equivalenza, come nella @prop:indt-nat-w. Le famiglie richiedono tipi W indicizzati, con etichette per ogni indice. Per questi motivi Lean, Coq e Agda prendono le dichiarazioni induttive come primitive e mantengono `WType` come un tipo induttivo tra gli altri.

::: check chk:indt-w
1. Quali etichette e quali tipi di rami rendono le liste su `α` un tipo W?
2. Quale albero è `WType.ofNat 0`?
:::
