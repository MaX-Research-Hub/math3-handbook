---
title: "Collegamento: termini tipizzati in Lean"
source: content/F5-computability/05-lambda-calculus/08-lcalc-link-f4.md
source_hash: "e5922b97"
translator: agent
reviewed_by: ""
---

## λ-termini con tipi {#sec:lcalc-typed-link link=F4}

Questa sezione collega il capitolo ai [[typed-term|termini tipizzati]] di F4 (@def:typ-typed-term). Un termine di Lean come `fun x => x + 1` è una [[lambda-abstraction|λ-astrazione]], $\lambda x.\, x + 1$, e applicarla a `3` e calcolare è un passo β. L'uguaglianza definizionale di Lean (@def:typ-definitional-equality) include la β-conversione, quindi `rfl` dimostra che $(\lambda x.\, M) N = M[N/x]$.

La differenza sta nei tipi. Ogni termine di Lean ha un tipo, e una funzione ha un [[function-type|tipo funzione]] $\alpha \to \beta$ che indica quali argomenti prende. Il termine $\lambda x.\, x x$ non ha tipo: se $x \colon \alpha$, allora $x x$ richiede anche $x \colon \alpha \to \beta$, e nessun tipo $\alpha$ è uguale ad $\alpha \to \beta$. I termini del λ-calcolo semplicemente tipizzato raggiungono sempre una forma normale, come dimostra F7, quindi non possono definire ogni funzione ricorsiva parziale.

I numerali di Church mantengono un tipo. Il numerale $c_n$ prende una funzione $f \colon \alpha \to \alpha$ e un punto di partenza $x \colon \alpha$, quindi ha tipo $(\alpha \to \alpha) \to \alpha \to \alpha$, e i termini dell'@eq:lcalc-arith per $\mathsf{succ}$ e $\mathsf{add}$ sono tipizzati:

```lean
def Church (α : Type) := (α → α) → α → α

variable {α : Type}

def Church.add (m n : Church α) : Church α := fun f x => m f (n f x)

def two : Church α := fun f x => f (f x)
def three : Church α := fun f x => f (f (f x))
def five : Church α := fun f x => f (f (f (f (f x))))

example : Church.add (two : Church α) three = five := rfl
```

Il kernel riduce entrambi i membri a $\lambda f x.\, f^5 x$. Lean ottiene la ricorsione tramite ricursori e ricorsione ben fondata, non tramite punti fissi, ed esclude dalle dimostrazioni i programmi marcati `partial`.

I numerali con $\mathsf{mult}$, e una dimostrazione che il numerale di $m + n$ è la somma dei numerali di $m$ e $n$, sono oggetto dell'@exr:lcalc-lean.
