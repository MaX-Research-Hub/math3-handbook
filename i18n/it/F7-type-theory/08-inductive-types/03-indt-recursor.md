---
title: "Il ricursore"
source: content/F7-type-theory/08-inductive-types/03-indt-recursor.md
source_hash: "ba29a6e8"
translator: agent
reviewed_by: ""
---

Il ricursore ha un caso per ogni costruttore, con un argomento per ogni argomento del costruttore e un'ipotesi di induzione per ogni argomento ricorsivo. Questa sezione rende esatta la ricetta, dimostra che i suoi passi conservano il tipo e legge l'induzione come il ricursore con valori nelle proposizioni.

::: definition def:indt-recursor (Ricursore)
Prendi una dichiarazione come nella @def:indt-declaration. Un motivo è una famiglia `motive : T p⃗ → Sort v`. Per un costruttore $c : (a_1 : A_1) \to \cdots \to (a_m : A_m) \to T\,\vec{p}$, la sua premessa secondaria è il tipo
$$ M_c = (a_1 : A_1) \to \cdots \to (a_m : A_m) \to H_{l_1} \to \cdots \to H_{l_q} \to \mathrm{motive}\,(c\,\vec{a}), $$
dove $l_1 < \cdots < l_q$ sono gli argomenti ricorsivi, e $H_l = (\vec{y} : \vec{B}) \to \mathrm{motive}\,(a_l\,\vec{y})$ quando $A_l = (\vec{y} : \vec{B}) \to T\,\vec{p}$ con $r \ge 0$ legami $\vec{y}$. Il ricursore di $T$, con costruttori $c_1, \dots, c_n$, è una costante di tipo
$$ T.\mathrm{rec} : \{\vec{p}\} \to \{\mathrm{motive}\} \to M_{c_1} \to \cdots \to M_{c_n} \to (t : T\,\vec{p}) \to \mathrm{motive}\,t. $$
Il suo passo per $c_j$, con $\vec{f}$ per i casi $f_1, \dots, f_n$, è
$$ T.\mathrm{rec}\,\vec{f}\,(c_j\,\vec{a}) \to f_j\,\vec{a}\,h_{l_1} \cdots h_{l_q}, \qquad h_l = \lambda \vec{y}.\,T.\mathrm{rec}\,\vec{f}\,(a_l\,\vec{y}). $$
:::

::: lean def:indt-recursor
:::

Questi passi sono le regole ι di $T$ e insieme costituiscono la **riduzione ι**, il calcolo dell'eliminatore. Per $r = 0$ il termine $h_l$ è $T.\mathrm{rec}\,\vec{f}\,a_l$. Nel sistema T, $R_A\,a\,g\,n$ è `Nat.rec (motive := fun _ => A) a g n`, e i suoi due passi nella @def:indt-system-t sono le regole ι di `Nat`. Per `Nat` con un motivo qualsiasi, la definizione dà la @def:typ-recursor di F4, e le regole ι danno le due equazioni del @thm:typ-nat-rec. La @fig:indt-recursor illustra la ricetta.

::: figure fig:indt-recursor {fig=f7-indt-recursor width=1.0}
La ricetta per il tipo di un ricursore. I parametri diventano argomenti impliciti, poi vengono il motivo e una premessa secondaria per ogni costruttore, e infine la premessa principale $t$. Una premessa secondaria copia gli argomenti del suo costruttore, aggiunge un'ipotesi per ogni argomento ricorsivo e termina con il motivo applicato al costruttore.
:::

`Minor` in `examples/F7/indt` segue la definizione e dà alle ipotesi gli stessi nomi di Lean:

```go file=examples/F7/indt/recursor.go region=indt-recursor
// Minor gives the case of the recursor for the constructor c: its arguments,
// a hypothesis for each recursive one, and the motive at c.
func (d *Decl) Minor(c Ctor) *Ty {
    args, res := d.Args(c)
    bs := append([]Binder{}, args...)
    for _, a := range args {
        if !d.Recursive(a) {
            continue
        }
        ys, r := named(a.Ty)
        var yv []*Ty
        for _, y := range ys {
            yv = append(yv, Name(y.Name))
        }
        ih := App("motive", append(d.indices(r), App(a.Name, yv...))...)
        bs = append(bs, Binder{Name: a.Name + "_ih", Ty: Close(ys, ih)})
    }
    goal := App("motive", append(d.indices(res), d.ctorApp(c, args))...)
    return Close(bs, goal)
}
```

Sugli alberi binari, `indt -decl Tree` stampa la dichiarazione, il verdetto `strictly positive` (strettamente positivo), e poi

```text
Tree.rec : {α : Type} → {motive : Tree α → Sort u} → motive Tree.leaf → ((l : Tree α) → (a : α) → (r : Tree α) → motive l → motive r → motive (Tree.node l a r)) → (t : Tree α) → motive t
  Tree.rec leaf node Tree.leaf ⟶ leaf
  Tree.rec leaf node (Tree.node l a r) ⟶ node l a r (Tree.rec leaf node l) (Tree.rec leaf node r)
```

e Lean, con `set_option pp.fieldNotation false`, stampa lo stesso tipo per `#check @Tree.rec`, con `Sort u_1` al posto di `Sort u`. Un argomento ricorsivo di tipo funzione riceve un'ipotesi per ogni valore: il tipo `Ord` del programma ha i costruttori `zero`, `succ` e `lim (f : Nat → Ord)`, e il caso per `lim` è `(f : Nat → Ord) → ((a : Nat) → motive (f a)) → motive (Ord.lim f)`.

::: theorem thm:indt-recursor-type (Tipo del ricursore)
Per ogni dichiarazione come nella @def:indt-declaration, ogni regola ι conserva il tipo: se il membro di sinistra ha un tipo, allora il membro di destra ha lo stesso tipo, $\mathrm{motive}\,(c_j\,\vec{a})$.
:::

::: proof
Supponiamo che il membro di sinistra $T.\mathrm{rec}\,\vec{f}\,(c_j\,\vec{a})$ abbia un tipo, con i parametri e il motivo dati. Allora ogni $f_i$ ha tipo $M_{c_i}$, e $c_j\,\vec{a} : T\,\vec{p}$, quindi ogni $a_l$ ha tipo $A_l$ con gli argomenti precedenti sostituiti. Per la regola dell'applicazione, il membro di sinistra ha tipo $\mathrm{motive}\,(c_j\,\vec{a})$.

A destra, $f_j : M_{c_j}$ applicato a $a_1, \dots, a_m$ ha tipo $H_{l_1} \to \cdots \to H_{l_q} \to \mathrm{motive}\,(c_j\,\vec{a})$, con il vettore $\vec{a}$ dato sostituito in ogni $H_l$; si può fare perché le ipotesi vengono dopo tutti gli argomenti in $M_{c_j}$. Resta da mostrare che $h_l : H_l$. Sia $A_l = (\vec{y} : \vec{B}) \to T\,\vec{p}$. Sotto i legami $\vec{y} : \vec{B}$, il termine $a_l\,\vec{y}$ ha tipo $T\,\vec{p}$, quindi $T.\mathrm{rec}\,\vec{f}\,(a_l\,\vec{y}) : \mathrm{motive}\,(a_l\,\vec{y})$, e l'astrazione su $\vec{y}$ dà $h_l : H_l$. Quindi il membro di destra ha tipo $\mathrm{motive}\,(c_j\,\vec{a})$.
:::

::: lean thm:indt-recursor-type
:::

L'ipotesi $H_l$ è il tipo della chiamata ricorsiva $h_l$, e il passo non richiede altro, quindi il motivo può essere una famiglia qualsiasi e lo stesso ricursore serve sia per le funzioni sia per le dimostrazioni.

## Passi sui valori

La @fig:indt-iota mostra un passo ι sulla lista `[1, 2]`. Le chiamate al ricursore nel risultato sono su liste più piccole, quindi le chiamate terminano.

::: figure fig:indt-iota {fig=f7-indt-iota width=1.0}
Un passo ι su una lista. Il ricursore su `List.cons 1 [2]` diventa il caso `f` applicato alla testa, alla coda e al ricursore sulla coda. Il `cons` alla radice, in arancione, si consuma, e la coda, in blu, compare due volte: come argomento di `f` e sotto il ricursore.
:::

::: proposition prop:indt-iota (Un passo ι per ogni costruttore) {lean="none: the iota steps on the syntax of terms are not defined in Lean, where the recursor is a function"}
Supponiamo che gli argomenti ricorsivi dei costruttori di $T$ abbiano la forma $T\,\vec{p}$, con $r = 0$. Sia $v$ un termine chiuso costruito con costruttori, e sia $|v|$ il numero di occorrenze di costruttori di $T$ in $v$. I casi $\vec{f}$ siano variabili. Allora ogni sequenza di passi ι da $T.\mathrm{rec}\,\vec{f}\,v$ è finita, e ogni sequenza massimale ha $|v|$ passi e termina con un termine privo di ricursore.
:::

::: proof
Assegniamo a un termine il peso $\sum |u|$ sulle occorrenze di $T.\mathrm{rec}\,\vec{f}\,u$ in esso. Ciascuno di questi $u$ è un sottotermine di $v$ di tipo $T\,\vec{p}$, quindi inizia con un costruttore. Un passo ι in $T.\mathrm{rec}\,\vec{f}\,(c\,\vec{a})$ toglie il peso $|c\,\vec{a}| = 1 + \sum_l |a_l|$ e aggiunge $\sum_l |a_l|$, il peso delle chiamate $h_l = T.\mathrm{rec}\,\vec{f}\,a_l$; gli altri argomenti di $c$ non sono di tipo $T\,\vec{p}$ e non contengono ricursori. Quindi ogni passo abbassa il peso di esattamente 1. Un termine con un ricursore ha peso positivo e un redex ι, poiché il suo $u$ inizia con un costruttore. Il termine iniziale ha peso $|v|$, quindi ogni sequenza massimale ha $|v|$ passi e raggiunge il peso 0, senza ricursori.
:::

Nel sistema T il numerale $\underline{n}$ ha $n + 1$ costruttori, e `TestSystemT` verifica che $R_{\mathbb{N}}\,0\,(\lambda k.\lambda r.S\,(S\,r))\,\underline{n}$ richieda $n + 1$ passi ι.

## Induzione

Quando il motivo ha valori in `Prop`, il caso di un costruttore è un caso di una dimostrazione per induzione, e il ricursore dimostra un enunciato per ogni valore.

::: proposition prop:indt-induction (Induzione e unicità)
1. Per un motivo `motive : T p⃗ → Prop`, il tipo di $T.\mathrm{rec}$ è il principio di induzione strutturale per $T$: se la proprietà vale per $c\,\vec{a}$ ogni volta che vale per ciascun argomento ricorsivo, allora vale per ogni $t$.
2. Sia `motive : T p⃗ → Sort v`, con casi $\vec{f}$, e sia $g : (t : T\,\vec{p}) \to \mathrm{motive}\,t$ che soddisfa le regole ι come equazioni: $g\,(c_j\,\vec{a}) = f_j\,\vec{a}\,(\lambda \vec{y}.\,g\,(a_l\,\vec{y}))_l$ per ogni $j$ e ogni $\vec{a}$. Allora $g\,t = T.\mathrm{rec}\,\vec{f}\,t$ per ogni $t$, a meno dell'estensionalità funzionale.
:::

::: proof
La parte 1 è la @def:indt-recursor quando $\mathrm{motive}\,t$ è una proposizione: $M_c$ è il caso di $c$, e $H_l$ è l'ipotesi su $a_l$.

Per la parte 2, dimostriamo $g\,t = T.\mathrm{rec}\,\vec{f}\,t$ con la parte 1 e il motivo `fun t => g t = T.rec f⃗ t`. Per $c_j\,\vec{a}$ le ipotesi danno $g\,(a_l\,\vec{y}) = T.\mathrm{rec}\,\vec{f}\,(a_l\,\vec{y})$ per ogni $\vec{y}$, quindi $\lambda \vec{y}.\,g\,(a_l\,\vec{y}) = h_l$ per l'estensionalità funzionale, che non è necessaria quando $r = 0$. Allora
$$ g\,(c_j\,\vec{a}) = f_j\,\vec{a}\,(\lambda \vec{y}.\,g\,(a_l\,\vec{y}))_l = f_j\,\vec{a}\,(h_l)_l = T.\mathrm{rec}\,\vec{f}\,(c_j\,\vec{a}), $$
per l'equazione di $g$ e per la regola ι.
:::

::: lean prop:indt-induction
:::

Per `Nat`, la parte 2 è l'unicità nel @thm:typ-nat-rec. In Lean, una dimostrazione per induzione sulle liste è `List.rec` con un motivo in `Prop`, e un passo ι è un'uguaglianza definizionale che `rfl` dimostra:

```lean
theorem append_nil' {α : Type} (l : List α) : l ++ [] = l :=
  List.rec (motive := fun l => l ++ [] = l) rfl (fun x _ ih => congrArg (x :: ·) ih) l

example {α β : Type} (a : β) (f : α → List α → β → β) (x : α) (xs : List α) :
    List.rec (motive := fun _ => β) a f (x :: xs) = f x xs (List.rec (motive := fun _ => β) a f xs) := rfl
```

Il caso per `x :: xs` ha tipo `x :: (xs ++ []) = x :: xs` dopo un passo di `List.append`, e `congrArg` lo ricava da `ih : xs ++ [] = xs`.

::: check chk:indt-recursor
1. Quante premesse secondarie ha `Ord.rec`, e quali ipotesi prende ciascuna?
2. Scrivi la regola ι di `Nat.rec` in `Nat.succ n`.
:::
