---
title: Esercizi
source: content/F5-computability/05-lambda-calculus/exercises.md
source_hash: "761ae281"
translator: agent
reviewed_by: ""
---

::: exercise exr:lcalc-free {level=1}
Indica le variabili libere di $(\lambda x.\, x y)(\lambda y.\, y z)\, x$ e un termine α-equivalente in cui nessuna variabile è insieme legata e libera.
:::

::: exercise exr:lcalc-first {level=1}
Riduci $(\lambda x y.\, x) a b$ e $(\lambda x y.\, x)(\lambda z.\, z)\, a b$ alla forma normale e conta i passi.
:::

::: exercise exr:lcalc-add {level=2}
Riduci $\mathsf{add}\, c_2 c_3$ a $c_5$ con l'ordine normale, scrivendo ciascuno dei $6$ passi.
:::

::: exercise exr:lcalc-and {level=2}
Dai termini $\mathsf{and}$, $\mathsf{or}$ e $\mathsf{not}$ su $\mathsf{true}$ e $\mathsf{false}$ e verifica le loro tavole di verità.
:::

::: exercise exr:lcalc-strategies {level=2}
Sia $D = \lambda x.\, x x x$. Riduci $(\lambda x.\, z)(D D)$ con l'ordine normale e con l'ordine applicativo. Che cosa succede alla dimensione del termine?
:::

::: exercise exr:lcalc-exp-zero {level=2}
1. Dimostra che $\mathsf{exp}\, c_m c_0 \twoheadrightarrow_\beta \lambda x.\, x$ e che questo non è β-uguale a $c_1$.
2. Dimostra che $\lambda m n.\, n\, (\mathsf{mult}\, m)\, c_1$ calcola $m^n$ per ogni $n$.
:::

::: exercise exr:lcalc-ackermann {level=3}
Sia $T = \lambda f n.\, n f (f c_1)$, quindi $\mathsf{ack} = \lambda m.\, m T\, \mathsf{succ}$.

1. Dimostra che $\mathsf{ack}\, c_m c_n =_\beta c_{A(m, n)}$ per la funzione $A$ della @def:prec-ackermann.
2. Il Capitolo 3 dimostra che $A$ non è ricorsiva primitiva. Perché $\mathsf{ack}$, costruito per iterazione, non contraddice questo fatto?
:::

::: exercise exr:lcalc-weak-cr {level=3}
1. Dimostra che se $M \to_\beta N_1$ e $M \to_\beta N_2$, allora $N_1$ e $N_2$ hanno un ridotto comune.
2. Trova oggetti $a, b, c, d$ e passi tra loro con la proprietà della parte 1, in cui $b$ ha due forme normali diverse. Perché ciò non contraddice il @thm:lcalc-church-rosser?
:::

::: exercise exr:lcalc-eater {level=3}
Trova un termine $M$ tale che $M N =_\beta M$ per ogni termine $N$ e dimostra che $M$ non ha forma normale β.
:::

::: exercise exr:lcalc-bracket-beta {level=3}
Dimostra che la traduzione di un λ-termine $M$ in combinatori, letta come λ-termine tramite l'@eq:lcalc-ski, è β-uguale a $M$.
:::

::: exercise exr:lcalc-undecidable {level=3}
Il Capitolo 6 dimostra che nessun programma decide, per un programma a registri $e$ e un ingresso $x$, se $e$ si ferma su $x$. Concludi che nessun programma decide se un λ-termine chiuso ha una forma normale β.
:::

::: exercise exr:lcalc-church1941 {level=4 source=church1941}
Il libro di Church del 1941 lavora nel λI-calcolo, in cui $\lambda x.\, M$ è un termine solo quando $x$ è libera in $M$.

1. Dimostra che se $M$ è un λ-termineI e $M \to_\beta N$, allora $N$ è un λ-termineI con $\operatorname{FV}(N) = \operatorname{FV}(M)$.
2. Quali tra $c_0$, $c_1$, $\mathsf{succ}$, $\mathsf{add}$, $\mathsf{mult}$ e $\mathsf{K}$ sono termini λI? Perché Church ha fatto iniziare i numerali da $1$?
:::

::: exercise exr:lcalc-schonfinkel1924 {level=4 source=schonfinkel1924}
L'articolo di Schönfinkel contiene, oltre a $\mathsf{S}$ e $\mathsf{K}$, i combinatori $\mathsf{B}$ e $\mathsf{C}$ con $\mathsf{B}\, f g x = f (g x)$ e $\mathsf{C}\, f x y = f y x$. Scrivi $\mathsf{B}$ e $\mathsf{C}$ in termini di $\mathsf{S}$ e $\mathsf{K}$ e verificali con passi deboli.
:::

::: exercise exr:lcalc-compute {level=2 compute=true}
Usa il pacchetto Go `examples/F5/lambda`, con `go test ./F5/lambda` da `examples`, oppure un tuo programma.

1. Riduci $\mathsf{fact}\, c_n$ per $n \le 5$ con l'ordine normale e verifica i passi della @fig:lcalc-factorial.
2. Riduci $\mathsf{ack}\, c_m c_n$ per $m, n \le 3$ e verifica che $\mathsf{ack}\, c_3 c_3$ raggiunge $c_{61}$ in $3\,795$ passi.
3. Traduci $c_2$ in combinatori, applicalo a $f$ e $x$ e conta i passi deboli fino a $f (f x)$.
:::

::: exercise exr:lcalc-lean {level=2 lean=true}
In Lean, con `Church α := (α → α) → α → α`, definisci il prodotto di due numerali e verifica $2 \cdot 3 = 6$ con `rfl`. Definisci l'applicazione `ofNat` da `ℕ` a `Church α` e dimostra che `Church.add (ofNat m) (ofNat n) = ofNat (m + n)`.
:::

::: lean exr:lcalc-lean
:::
