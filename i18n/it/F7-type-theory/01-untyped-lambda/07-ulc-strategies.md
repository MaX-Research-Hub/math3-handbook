---
title: Strategie
source: content/F7-type-theory/01-untyped-lambda/07-ulc-strategies.md
source_hash: "da1da171"
translator: agent
reviewed_by: ""
---

Una strategia sceglie il redex del passo successivo. Per il @thm:ulc-church-rosser, due strategie che raggiungono una forma normale raggiungono la stessa, ma una strategia può raggiungerla mentre un'altra gira per sempre. Questa sezione confronta le due principali strategie.

## Ordine normale e ordine applicativo

I redex di un termine sono ordinati dalla posizione del loro primo simbolo, da sinistra a destra, come in `Redexes`. Un redex è esterno se nessun altro redex lo contiene, e interno se non contiene altri redex.

::: algorithm alg:ulc-reduce (Ordine normale e ordine applicativo)
Ingressi: un termine $M$, una strategia e un limite $n$ sul numero di passi. Uscita: i termini della riduzione, e se l'ultimo è in forma normale.

1. Se $M$ non ha redex, fermati: $M$ è in forma normale.
2. Nell'ordine normale, scegli il redex più a sinistra. È esterno, poiché un redex che ne contiene un altro inizia alla sua sinistra. Nell'ordine applicativo, scegli il redex interno più a sinistra.
3. Contrai il redex scelto, e passa al passo 1 con il nuovo termine, a meno che non siano stati fatti $n$ passi.
:::

::: lean alg:ulc-reduce
:::

```go file=examples/F7/ulc/reduce.go region=reduce
// Reduce runs the strategy on m for at most limit steps. It gives the terms
// of the reduction, m first, and says whether the last one is in normal form.
func Reduce(s Strategy, m *Term, limit int) ([]*Term, bool) {
    trace := []*Term{m}
    for len(trace) <= limit {
        p, ok := Choose(s, m)
        if !ok {
            return trace, true
        }
        m = Contract(m, p)
        trace = append(trace, m)
    }
    return trace, Normal(m)
}

```

`ExampleReduce` esegue le due strategie sul termine della @fig:ulc-opening. L'ordine normale contrae prima il redex alla radice e copia l'argomento, quindi ha bisogno di tre passi. L'ordine applicativo riduce prima l'argomento, quindi ne ha bisogno di due:

```text
0  (λx.xx)((λy.y)z)
1  (λy.y)z((λy.y)z)
2  z((λy.y)z)
3  zz
normal: true
0  (λx.xx)((λy.y)z)
1  (λx.xx)z
2  zz
normal: true
```

L'ordine applicativo può però girare per sempre dove l'ordine normale si ferma. In $(\lambda x.y)\,\Omega$ il redex più a sinistra è l'intero termine, e il redex interno più a sinistra è $\Omega$. Quindi `ExampleReduce_strategies` dà, con al massimo tre passi,

```text
0  (λx.y)((λx.xx)(λx.xx))
1  y
normal: true
0  (λx.y)((λx.xx)(λx.xx))
1  (λx.y)((λx.xx)(λx.xx))
2  (λx.y)((λx.xx)(λx.xx))
3  (λx.y)((λx.xx)(λx.xx))
normal: false
```

La @fig:ulc-strategies rappresenta entrambi gli esempi nei loro grafi di riduzione.

::: figure fig:ulc-strategies {fig=f7-ulc-strategies width=1.0}
Due strategie in due grafi di riduzione. A sinistra, il grafo di $(\lambda x.x x)((\lambda y.y)z)$: l'ordine normale impiega tre passi per arrivare a $z z$ (tratto continuo), e l'ordine applicativo ne impiega due (tratteggiato). A destra, $(\lambda x.y)\,\Omega$: l'ordine normale raggiunge $y$ in un passo, mentre l'ordine applicativo gira per sempre su $(\lambda x.y)\,\Omega$.
:::

L'ordine applicativo fallisce su $(\lambda x.y)\,\Omega$ perché riduce un argomento che la funzione poi elimina. L'ordine normale non lo fa mai: contrae un redex solo quando nessun redex alla sua sinistra potrebbe eliminarlo o copiarlo. Questa è l'idea del teorema successivo.

::: theorem thm:ulc-normalization (Normalizzazione) {lean="none: the proof needs the standardization theorem, which is long and not yet in Lean"}
Se $M$ ha una forma normale $N$, allora la riduzione di $M$ in ordine normale è finita e termina in $N$.
:::

Non dimostriamo qui questo teorema. La dimostrazione usuale passa per il teorema di standardizzazione di Curry [@curry1958]. Dice che se $M \twoheadrightarrow_\beta N$, allora esiste una riduzione da $M$ a $N$ che lavora da sinistra a destra. Ciò significa che dopo ogni passo, nessun passo successivo contrae ciò che resta di un redex che si trovava a sinistra del redex di quel passo. Takahashi dà una breve dimostrazione di entrambi i teoremi con la riduzione parallela [@takahashi1995], e Barendregt dà le dimostrazioni classiche [@barendregt1984, Capitoli 11 e 13].

## Venti termini

`ExampleReduce_twenty` esegue entrambe le strategie su venti termini, con al massimo $50$ passi. La tabella dà il numero di passi dell'ordine normale (ON) e dell'ordine applicativo (OA), con un trattino quando non c'è una forma normale entro $50$ passi, e la forma normale. Qui $B = \lambda x.\lambda y.\lambda z.x(y z)$ e $Y = \lambda f.(\lambda x.f(x x))(\lambda x.f(x x))$, con $I$, $K$ e $S$ come nella @sec:ulc-beta-eta.

| | Termine | ON | OA | Forma normale |
|---|-----------|---|---|-----------|
| 1 | $(\lambda x.x x)((\lambda y.y)z)$ | 3 | 2 | $z z$ |
| 2 | $(\lambda x.x((\lambda y.y)x))((\lambda z.z)w)$ | 4 | 3 | $w w$ |
| 3 | $(\lambda x.y)\,\Omega$ | 1 | - | $y$ |
| 4 | $\Omega$ | - | - | - |
| 5 | $S K K$ | 4 | 4 | $\lambda z.z$ |
| 6 | $K I \Omega$ | 2 | - | $\lambda x.x$ |
| 7 | $(\lambda x.\lambda y.x)a b$ | 2 | 2 | $a$ |
| 8 | $\lambda x.(\lambda y.y)x$ | 1 | 1 | $\lambda x.x$ |
| 9 | $(\lambda f.\lambda x.f(f x))(\lambda f.\lambda x.f(f x))$ | 6 | 5 | $\lambda x.\lambda x'.x(x(x(x x')))$ |
| 10 | $(\lambda x.x x x)(\lambda x.x x x)$ | - | - | - |
| 11 | $\lambda z.(\lambda x.\lambda y.x)z$ | 1 | 1 | $\lambda z.\lambda y.z$ |
| 12 | $(\lambda x.\lambda y.x y)y$ | 1 | 1 | $\lambda y'.y y'$ |
| 13 | $(\lambda x.x x)(\lambda y.(\lambda z.z)y)$ | 4 | 3 | $\lambda y.y$ |
| 14 | $S I I a$ | 5 | 5 | $a a$ |
| 15 | $B f g x$ | 3 | 3 | $f(g x)$ |
| 16 | $Y f$ | - | - | - |
| 17 | $(\lambda x.\lambda y.y x)a(\lambda z.z)$ | 3 | 3 | $a$ |
| 18 | $(\lambda x.\lambda y.y)\,\Omega$ | 1 | - | $\lambda y.y$ |
| 19 | $(\lambda n.\lambda f.\lambda x.f(n f x))(\lambda f.\lambda x.f x)$ | 3 | 3 | $\lambda f.\lambda x.f(f x)$ |
| 20 | $(\lambda x.x x)(\lambda x.\lambda y.y)$ | 2 | 2 | $\lambda y.y$ |

Nella tabella si vedono tre schemi. Dove entrambe le strategie si fermano, danno la stessa forma normale, come dice la @prop:ulc-unique-normal-form. Dove l'ordine applicativo si ferma, si ferma anche l'ordine normale, come dice il @thm:ulc-normalization, e può richiedere più passi (righe 1, 2, 9 e 13), poiché copia argomenti non ancora ridotti. Inoltre nelle righe 3, 6 e 18 l'ordine applicativo gira per sempre su un argomento che la funzione elimina. La riga 12 mostra una rinominazione: la $y$ libera dell'argomento finisce sotto $\lambda y$, quindi la sostituzione rinomina la variabile legata in $y'$. L'@exr:ulc-twenty chiede di calcolare a mano alcuni di questi numeri.

## Strategie nei linguaggi di programmazione

Un linguaggio di programmazione fissa una strategia, e non riduce sotto una $\lambda$: una funzione è un valore, e il suo corpo viene eseguito solo quando la funzione viene chiamata. La chiamata per valore riduce l'argomento a un valore prima della chiamata, come l'ordine applicativo; la maggior parte dei linguaggi funziona così, e così fa anche il codice che Lean compila. La chiamata per nome passa l'argomento non ridotto, come l'ordine normale.

Il kernel di Lean e le sue tattiche riducono anch'essi i termini. Un termine è in forma normale debole di testa se è una λ-astrazione oppure ha la forma $x M_1 \dots M_n$ con una variabile $x$ e $n \ge 0$. La funzione `whnf` di Lean si ferma a un tale termine e non riduce all'interno di una λ né all'interno degli argomenti. Il comando `#reduce` riduce fino alla forma normale completa.

```lean
import Lean
#reduce fun (f : Nat → Nat) (x : Nat) => (fun (g : Nat → Nat) => g (g x)) f

open Lean Elab Term Meta in
#eval show TermElabM Unit from do
  let e ← elabTerm (← `(fun (f : Nat → Nat) => (fun (g : Nat → Nat) (x : Nat) => g (g x)) f)) none
  let e ← instantiateMVars e
  logInfo m!"whnf: {← whnf e}"
  logInfo m!"reduce: {← reduce e}"
  let a ← elabTerm (← `((fun (g : Nat → Nat) (x : Nat) => g (g x)) (fun n => n + 1))) none
  let a ← instantiateMVars a
  logInfo m!"whnf: {← whnf a}"
```

```text
fun f x => f (f x)
whnf: fun f => (fun g x => g (g x)) f
reduce: fun f x => f (f x)
whnf: fun x => (fun n => n + 1) ((fun n => n + 1) x)
```

Il primo `whnf` non cambia nulla, poiché il termine è già una λ-astrazione. Il secondo contrae il redex in testa, ottiene una λ-astrazione e si ferma, con due redex rimasti all'interno.

::: check chk:ulc-strategies
1. Riduci $K I \Omega$ in ordine normale, e di' che cosa fa l'ordine applicativo.
2. Scrivi i quattro passi dell'ordine normale su $(\lambda x.x((\lambda y.y)x))((\lambda z.z)w)$.
3. $\lambda x.(\lambda y.y)x$ è in forma normale debole di testa? E $(\lambda y.y)(\lambda x.x)$?
:::
