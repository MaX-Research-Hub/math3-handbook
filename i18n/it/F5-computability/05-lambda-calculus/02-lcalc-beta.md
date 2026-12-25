---
title: "β-riduzione"
source: content/F5-computability/05-lambda-calculus/02-lcalc-beta.md
source_hash: "4853c0a8"
translator: agent
reviewed_by: ""
---

Un termine calcola applicando le sue astrazioni ai rispettivi argomenti, un'applicazione alla volta.

::: definition def:lcalc-beta (β-riduzione)
Un **redex** è un termine della forma $(\lambda x.\, M) N$, e il suo contraente è $M[N/x]$. Un termine $P$ si riduce a $Q$ in un passo, scritto $P \to_\beta Q$, quando $Q$ è $P$ con un redex al suo interno sostituito dal rispettivo contraente. La **β-riduzione** $P \twoheadrightarrow_\beta Q$ è la chiusura riflessiva e transitiva di $\to_\beta$: $Q$ si raggiunge da $P$ in zero o più passi. La β-conversione $P =_\beta Q$ è la più piccola relazione di equivalenza che contiene $\to_\beta$.
:::

::: lean def:lcalc-beta
:::

Il redex può trovarsi ovunque in $P$, anche sotto una $\lambda$. Quindi $(\lambda x.\, x x) a \to_\beta a a$, e $(\lambda x y.\, x) a b \to_\beta (\lambda y.\, a) b \to_\beta a$ in $2$ passi.

Un termine con più redex ha più ridotti. La @fig:lcalc-reduction-graph disegna tutti i termini a cui $(\lambda x.\, x x)((\lambda y.\, y) z)$ si riduce. Contrarre prima il redex esterno copia quello interno, che dovrà poi essere contratto due volte.

::: figure fig:lcalc-reduction-graph {fig=f5-lcalc-reduction-graph width=1.0}
A sinistra: il grafo di riduzione di $(\lambda x.\, x x)((\lambda y.\, y) z)$, con $6$ termini e $7$ passi. L'ordine normale, il percorso a sinistra, richiede $3$ passi per arrivare a $z z$, mentre l'ordine applicativo ne richiede $2$. A destra: $\Omega = (\lambda x.\, x x)(\lambda x.\, x x)$ si riduce solo a sé stesso, e $(\lambda x.\, y)\, \Omega$ raggiunge $y$ in un passo con l'ordine normale, mentre l'ordine applicativo riduce $\Omega$ all'infinito.
:::

## Forme normali

::: definition def:lcalc-normal-form (Forma normale β)
Un termine è in **forma normale β** quando non contiene redex. Un termine $M$ ha una forma normale $N$ quando $M \twoheadrightarrow_\beta N$ e $N$ è in forma normale β.
:::

::: lean def:lcalc-normal-form
:::

Un termine in forma normale è un risultato finito, come $\lambda f x.\, f (f x)$ oppure $x (\lambda y.\, y)$. Non ogni termine ne ha una. Il termine
$$ \Omega = (\lambda x.\, x x)(\lambda x.\, x x) $$ {#eq:lcalc-omega}
è l'unico ridotto di sé stesso, quindi la sua riduzione prosegue all'infinito, come un ciclo infinito. Un termine con una forma normale può comunque avere una riduzione infinita: $(\lambda x.\, y)\, \Omega$ dà $y$ in un passo, oppure sé stesso più volte.

## Strategie

Una strategia sceglie il redex da contrarre. Due sono standard.

- L'*ordine normale* contrae il redex più a sinistra e più esterno, quello che inizia più a sinistra: le funzioni prima degli argomenti.
- L'*ordine applicativo* contrae il più a sinistra dei redex che non contengono altri redex: gli argomenti prima delle funzioni.

La @fig:lcalc-reduction-graph le confronta. L'ordine normale è più lento su alcuni termini, ma trova una forma normale ogni volta che esiste (@thm:lcalc-standardization).

::: algorithm alg:lcalc-reduce (Un passo di riduzione)
Ingressi: un termine $t$ e una strategia, normale o applicativa. Uscita: il termine dopo un passo, oppure «normale» quando $t$ è in forma normale β.

1. se $t = \lambda x.\, M$ e $M$ va in $M'$ in un passo, restituisci $\lambda x.\, M'$
2. se $t = P Q$, la strategia è normale e $P = \lambda x.\, M$, restituisci $M[Q/x]$
3. se $t = P Q$, prova un passo in $P$, poi un passo in $Q$, e restituisci il primo che riesce
4. se $t = P Q$ e $P = \lambda x.\, M$, restituisci $M[Q/x]$
5. restituisci «normale»: $t$ è una variabile, oppure nessun caso si è applicato
:::

```go file=examples/F5/lambda/reduce.go region=reduce
// Step contracts one redex of t, chosen by s, and reports false when t is
// in β-normal form. A redex is a term (λx. M) N, and its contractum is M
// with N for x.
func Step(t *Term, s Strategy) (*Term, bool) {
    switch t.Kind {
    case KLam:
        if b, ok := Step(t.F, s); ok {
            return Lam(t.Name, b), true
        }
    case KApp:
        if s == Normal && t.F.Kind == KLam {
            return inst(t.F.F, 0, t.A), true
        }
        if f, ok := Step(t.F, s); ok {
            return App(f, t.A), true
        }
        if a, ok := Step(t.A, s); ok {
            return App(t.F, a), true
        }
        if t.F.Kind == KLam {
            return inst(t.F.F, 0, t.A), true
        }
    }
    return t, false
}
```

`Normalize` ripete il passo fino a un limite. Un limite è necessario, poiché nessun programma decide se un termine ha una forma normale (@exr:lcalc-undecidable).

::: check chk:lcalc-beta
1. Riduci $(\lambda x y.\, y x) a (\lambda z.\, z)$ alla forma normale e conta i passi.
2. Quali tra $\lambda x.\, x x$, $x (\lambda y.\, y)\, z$ e $\lambda x.\, (\lambda y.\, y) x$ sono in forma normale β?
:::
