---
title: "Positività stretta"
source: content/F7-type-theory/08-inductive-types/04-indt-positivity.md
source_hash: "b9f0c299"
translator: agent
reviewed_by: ""
---

La ricetta della @def:indt-recursor dà un ricursore per qualsiasi dichiarazione, ma per alcune il ricursore rompe la normalizzazione e in `Prop` dimostra `False`. La colpa è di un costruttore che prende una funzione che parte dal tipo dichiarato.

::: definition def:indt-positive (Positività stretta)
Sia $T$ il tipo dichiarato. Un tipo $A$ è **strettamente positivo** in $T$ se $T$ non compare in $A$, oppure se $A = (y_1 : B_1) \to \cdots \to (y_k : B_k) \to T\,\vec{p}\,\vec{\imath}$ con $k \ge 0$ e parametri $\vec{p}$, dove $T$ non compare in nessun $B_j$ e in nessun indice $\vec{\imath}$. Una dichiarazione è strettamente positiva se ogni tipo di argomento di ogni costruttore è strettamente positivo in $T$, e ogni costruttore restituisce $T\,\vec{p}$ applicato a indici in cui $T$ non compare.
:::

::: lean def:indt-positive
:::

Leggi una freccia come un cambio di segno: il posto alla sua sinistra è negativo, quello alla sua destra è positivo, quindi $T$ in $(T \to \mathrm{Bool}) \to \mathrm{Bool}$ è di nuovo positivo. La positività stretta chiede di più: $T$ può comparire solo come risultato finale di un argomento, mai a sinistra di una freccia, e non dentro l'argomento di un altro tipo, come in `List T`. Lean accetta questi tipi annidati con una traduzione descritta nel Capitolo 9.

## Un tipo con un costruttore negativo

Prendi `inductive D | lam : (f : D → D) → D`, con `D` a sinistra di una freccia in `D → D`. La ricetta dà comunque il caso `(f : D → D) → ((a : D) → motive (f a)) → motive (D.lam f)` e la regola ι $D.\mathrm{rec}\,F\,(\mathrm{lam}\,f) \to F\,f\,(\lambda a.\,D.\mathrm{rec}\,F\,(f\,a))$. Una funzione `D → D` dà un elemento di `D`, e il ricursore restituisce la funzione, quindi `D` può ospitare il λ-calcolo non tipato del Capitolo 1, e il termine Ω riappare.

::: theorem thm:indt-negative (Costruttori negativi)
1. Aggiungi al calcolo con tipi semplici il tipo $D$, il costruttore $\mathrm{lam} : (D \to D) \to D$ e il ricursore $D.\mathrm{rec}$ della @def:indt-recursor, con il motivo $\lambda \_.\,D \to D$. Allora esiste un termine chiuso di tipo $D$ senza forma normale.
2. Aggiungi alla logica di Lean una proposizione `Bad` con un costruttore `mk : (Bad → False) → Bad` e l'analisi per casi `Bad.rec' : ((Bad → False) → C) → Bad → C` per ogni proposizione `C`. Allora `False` ha una dimostrazione.
:::

::: proof
1. Sia $F = \lambda f.\,\lambda h.\,f$, di tipo $(D \to D) \to (D \to D \to D) \to D \to D$, che è il caso di $\mathrm{lam}$ per il motivo $\lambda \_.\,D \to D$. Sia
$$ \omega = \lambda x.\,D.\mathrm{rec}\,F\,x\,x : D \to D, \qquad \delta = \mathrm{lam}\,\omega : D, \qquad \Omega = \omega\,\delta : D. $$
Con $H = \lambda y.\,D.\mathrm{rec}\,F\,(\omega\,y)$, il termine si riduce come
$$ \omega\,\delta \to_\beta D.\mathrm{rec}\,F\,\delta\,\delta \to_\iota F\,\omega\,H\,\delta \to_\beta (\lambda h.\,\omega)\,H\,\delta \to_\beta \omega\,\delta. $$
I redex interni a $H$ sono $\omega\,y$, che dà $H' = \lambda y.\,D.\mathrm{rec}\,F\,(D.\mathrm{rec}\,F\,y\,y)$, e $H'$ non ha redex, poiché $y$ è una variabile. I termini $\omega$, $F$ e $\delta$ non hanno redex. Quindi l'insieme dei quattro termini del ciclo, con $H$ o $H'$ al posto di $H$, è chiuso rispetto a un passo di riduzione in qualsiasi posizione. Ogni termine dell'insieme ha un redex in testa, quindi nessuno è normale. Tutti i ridotti di $\Omega$ stanno nell'insieme, quindi $\Omega$ non ha forma normale.
2. Sia `notBad : Bad → False` il termine `fun b => Bad.rec' (fun f => f b) b`, con `C := False`: il caso riceve `f : Bad → False` e lo applica a `b`. Allora `notBad (Bad.mk notBad) : False`.
:::

::: lean thm:indt-negative
:::

Entrambe le parti usano solo l'analisi per casi, poiché $F$ scarta l'ipotesi induttiva, quindi la colpa sta nel costruttore, non nella forza del ricursore. La @fig:indt-negative disegna il ciclo: $\delta$ contiene la funzione $\omega$, e $\omega$ applicata a $\delta$ apre di nuovo $\delta$.

::: figure fig:indt-negative {fig=f7-indt-negative width=1.0}
Il termine costruito dal costruttore negativo $\mathrm{lam} : (D \to D) \to D$. Un passo ι e tre passi β riportano $D.\mathrm{rec}\,F\,\delta\,\delta$ in sé stesso, quindi il termine non raggiunge mai una forma normale.
:::

Lean rifiuta entrambe le dichiarazioni, con l'errore `(kernel) arg #1 of 'D.lam' has a non positive occurrence of the datatypes being declared` e lo stesso per `Bad.mk`. La parte 2 funziona solo con gli assiomi al posto della dichiarazione:

```lean
axiom Bad : Prop
axiom Bad.mk : (Bad → False) → Bad
axiom Bad.rec' {C : Prop} : ((Bad → False) → C) → Bad → C
theorem notBad : Bad → False := fun b => Bad.rec' (fun f => f b) b
theorem oops : False := notBad (Bad.mk notBad)
#print axioms oops
```

L'ultima riga elenca `[Bad, Bad.mk, Bad.rec']`, i tre assiomi che una dichiarazione avrebbe aggiunto in silenzio.

## Positivo ma non strettamente positivo

Il tipo `P` con `mk : ((P → Bool) → Bool) → P` ha `P` in una posizione positiva, e Lean lo rifiuta con lo stesso messaggio. Nel Sistema F, i tipi induttivi positivi, anche se non strettamente, mantengono i termini fortemente normalizzanti [@mendler1991]. Con un `Prop` impredicativo, un tipo così rompe la coerenza: Coquand e Paulin mostrarono che un costruttore del tipo $((A \to \mathrm{Prop}) \to \mathrm{Prop}) \to A$ dà una dimostrazione di `False` nel calcolo delle costruzioni [@coquand1990]. Il motivo è che $X \mapsto \mathrm{mk}\,(\lambda p.\,p = X)$ da $A \to \mathrm{Prop}$ ad $A$ è iniettiva, e l'argomento di Cantor si applica. Lean, Coq e Agda richiedono tutti la positività stretta.

## Il controllo

Il controllo segue la @def:indt-positive. Scompone il tipo di ogni argomento nei suoi legatori e nel suo risultato, rifiuta $T$ in un legatore, e chiede che il risultato sia $T$ applicato ai parametri; l'ausiliario `self` verifica quest'ultima parte:

```go file=examples/F7/indt/positive.go region=indt-positivity
// Positive checks that d is strictly positive. The error names the first
// bad occurrence.
func Positive(d *Decl) error {
    for _, c := range d.Ctors {
        args, res := d.Args(c)
        if err := d.self(res); err != nil {
            return fmt.Errorf("%s.%s returns %s: %v", d.Name, c.Name, res, err)
        }
        for i, a := range args {
            if err := d.strict(a.Ty); err != nil {
                return fmt.Errorf("%s.%s, argument %d of type %s: %v", d.Name, c.Name, i+1, a.Ty, err)
            }
        }
    }
    return nil
}

// strict accepts a type in which T does not occur, and a type
// (y1 : B1) → ... → (yk : Bk) → T ... in which T occurs in no Bj.
func (d *Decl) strict(a *Ty) error {
    if !Occurs(d.Name, a) {
        return nil
    }
    bs, res := Spine(a)
    for _, b := range bs {
        if Occurs(d.Name, b.Ty) {
            return fmt.Errorf("%s occurs to the left of an arrow, in %s", d.Name, b.Ty)
        }
    }
    return d.self(res)
}
```

Sulle quattro dichiarazioni che rifiuta, il controllo stampa

```text
D.lam, argument 1 of type D → D: D occurs to the left of an arrow, in D
Bad.mk, argument 1 of type Bad → False: Bad occurs to the left of an arrow, in Bad
P.mk, argument 1 of type (P → Bool) → Bool: P occurs to the left of an arrow, in P → Bool
Rose.node, argument 1 of type List Rose: Rose occurs inside an argument of List, in List Rose
```

e accetta le altre dodici dichiarazioni del programma. Lean accetta `Rose`, poiché il suo kernel esamina l'interno di `List`, e rifiuta le altre tre.
