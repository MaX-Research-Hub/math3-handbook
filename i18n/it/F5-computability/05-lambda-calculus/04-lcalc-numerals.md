---
title: "Numeri, valori di verità e coppie"
source: content/F5-computability/05-lambda-calculus/04-lcalc-numerals.md
source_hash: "902cb90a"
translator: agent
reviewed_by: ""
---

Church codifica il numero $n$ come l'atto di fare qualcosa $n$ volte.

::: definition def:lcalc-church-numeral (Numerale di Church)
Per $n \in \mathbb{N}$, il **numerale di Church** di $n$ è
$$ c_n = \lambda f x.\, f^n x, $$ {#eq:lcalc-numeral}
dove $f^0 x = x$ e $f^{n + 1} x = f (f^n x)$. Quindi $c_0 = \lambda f x.\, x$, $c_1 = \lambda f x.\, f x$ e $c_2 = \lambda f x.\, f (f x)$.
:::

::: lean def:lcalc-church-numeral
:::

I numerali sono forme normali, quindi per il @thm:lcalc-unique-normal-form due numerali diversi non sono β-uguali. Poiché $c_n F A \twoheadrightarrow_\beta F^n A$, le operazioni sono
$$ \begin{aligned} \mathsf{succ} &= \lambda n f x.\, f (n f x), & \mathsf{add} &= \lambda m n f x.\, m f (n f x), \\ \mathsf{mult} &= \lambda m n f.\, m (n f), & \mathsf{exp} &= \lambda m n.\, n m. \end{aligned} $$ {#eq:lcalc-arith}

::: proposition prop:lcalc-arithmetic (Aritmetica dei numerali) {lean="none: the proof follows the reductions of the terms for every numeral, and it is long"}
Per tutti $m, n \in \mathbb{N}$: $\mathsf{succ}\, c_n \twoheadrightarrow_\beta c_{n + 1}$, $\mathsf{add}\, c_m c_n \twoheadrightarrow_\beta c_{m + n}$, $\mathsf{mult}\, c_m c_n \twoheadrightarrow_\beta c_{m n}$, e $\mathsf{exp}\, c_m c_n \twoheadrightarrow_\beta c_{m^n}$ per $n \ge 1$.
:::

::: proof
$\mathsf{succ}\, c_n \twoheadrightarrow_\beta \lambda f x.\, f (c_n f x) \twoheadrightarrow_\beta \lambda f x.\, f (f^n x)$, che è $c_{n + 1}$. $\mathsf{add}\, c_m c_n \twoheadrightarrow_\beta \lambda f x.\, c_m f (c_n f x) \twoheadrightarrow_\beta \lambda f x.\, f^m (f^n x)$, che è $c_{m + n}$. $\mathsf{mult}\, c_m c_n \twoheadrightarrow_\beta \lambda f.\, c_m (c_n f)$, e $c_n f \twoheadrightarrow_\beta \lambda y.\, f^n y$. Applicando questo $m$ volte a $x$ si ottiene $f^{m n} x$, quindi $\mathsf{mult}\, c_m c_n \twoheadrightarrow_\beta c_{m n}$.

Per la potenza, $\mathsf{exp}\, c_m c_n \twoheadrightarrow_\beta \lambda f.\, c_m (c_m (\cdots (c_m f)))$, con $n$ copie di $c_m$, e per induzione su $k \ge 1$, $k$ copie applicate a $f$ si riducono a $\lambda y.\, f^{m^k} y$, come per $\mathsf{mult}$.
:::

Per $n = 0$ la potenza dà $\lambda x.\, x$, non $c_1$ (@exr:lcalc-exp-zero). In ordine normale $\mathsf{succ}\, c_2$ richiede $3$ passi, $\mathsf{add}\, c_2 c_3$ ne richiede $6$, $\mathsf{mult}\, c_2 c_3$ ne richiede $7$, e $\mathsf{exp}\, c_2 c_3$ ne richiede $16$, mentre con ordine applicativo ne richiede $10$. La @fig:lcalc-numerals mostra la riduzione di $c_2 c_2$.

::: figure fig:lcalc-numerals {fig=f5-lcalc-numerals width=1.0}
La riduzione in ordine normale di $c_2 c_2$, la potenza $2^2$, in $6$ passi. Il redex contratto a ogni passo è sottolineato. Le variabili legate vengono rinominate con apici dove due di loro avrebbero lo stesso nome.
:::

::: algorithm alg:lcalc-church (Numerali in ingresso e in uscita)
Ingressi: $n \in \mathbb{N}$, oppure un termine $t$. Uscita: $c_n$, oppure l'$n$ tale che $t = c_n$, oppure «non è un numerale».

1. per costruire $c_n$, applica $f$ a $x$ per $n$ volte e metti $\lambda f x$ davanti
2. per leggere $t = \lambda f x.\, B$, elimina e conta le applicazioni $f (\cdot)$ in $B$, e verifica che resti $x$
:::

`Numeral` e `Int` in `church.go` fanno questo.

## Valori di verità e coppie

Un valore di verità è codificato come una scelta tra due argomenti:
$$ \mathsf{true} = \lambda x y.\, x, \quad \mathsf{false} = \lambda x y.\, y, \quad \mathsf{if} = \lambda b x y.\, b x y, \quad \mathsf{iszero} = \lambda n.\, n (\lambda z.\, \mathsf{false})\, \mathsf{true}. $$ {#eq:lcalc-bool}
Quindi $\mathsf{if}\, \mathsf{true}\, M N \twoheadrightarrow_\beta M$ e $\mathsf{if}\, \mathsf{false}\, M N \twoheadrightarrow_\beta N$. Il test $\mathsf{iszero}\, c_0$ si riduce a $\mathsf{true}$, e $\mathsf{iszero}\, c_{n + 1}$ a $\mathsf{false}$.

Una coppia è un termine che attende un selettore:
$$ \mathsf{pair} = \lambda x y p.\, p x y, \quad \mathsf{fst} = \lambda p.\, p\, \mathsf{true}, \quad \mathsf{snd} = \lambda p.\, p\, \mathsf{false}. $$ {#eq:lcalc-pair}
Quindi $\mathsf{fst}\, (\mathsf{pair}\, a b) \twoheadrightarrow_\beta a$ e $\mathsf{snd}\, (\mathsf{pair}\, a b) \twoheadrightarrow_\beta b$.

## Il predecessore

Aggiungere uno a un numerale è facile, ma un numerale non può applicare $f$ una volta in meno. Kleene trovò il modo nel 1932: iterare su coppie e conservare il valore precedente. Sia
$$ \mathsf{next} = \lambda p.\, \mathsf{pair}\, (\mathsf{snd}\, p)\, (\mathsf{succ}\, (\mathsf{snd}\, p)), \qquad \mathsf{pred} = \lambda n.\, \mathsf{fst}\, (n\, \mathsf{next}\, (\mathsf{pair}\, c_0 c_0)). $$ {#eq:lcalc-pred}

::: proposition prop:lcalc-predecessor (Predecessore) {lean="none: the proof follows the reductions of the terms for every numeral, and it is long"}
$\mathsf{pred}\, c_0 \twoheadrightarrow_\beta c_0$, e $\mathsf{pred}\, c_{n + 1} \twoheadrightarrow_\beta c_n$ per ogni $n$.
:::

::: proof
Sia $P_0 = \mathsf{pair}\, c_0 c_0$. Per induzione su $k \ge 1$, $\mathsf{next}^k P_0 =_\beta \mathsf{pair}\, c_{k - 1} c_k$, poiché $\mathsf{next}\, (\mathsf{pair}\, a\, c_k) =_\beta \mathsf{pair}\, c_k c_{k + 1}$. Poiché $c_{n + 1}\, \mathsf{next}\, P_0 \twoheadrightarrow_\beta \mathsf{next}^{n + 1} P_0$, si ottiene $\mathsf{pred}\, c_{n + 1} =_\beta \mathsf{fst}\, (\mathsf{pair}\, c_n c_{n + 1}) =_\beta c_n$, e $\mathsf{pred}\, c_0 =_\beta \mathsf{fst}\, P_0 =_\beta c_0$. Un numerale è una forma normale, quindi la parte 3 del @thm:lcalc-unique-normal-form trasforma ogni $=_\beta$ in $\twoheadrightarrow_\beta$.
:::

$\mathsf{pred}\, c_3$ richiede $36$ passi in ordine normale e $43$ in ordine applicativo, che riduce i valori non usati nelle coppie.

::: check chk:lcalc-numerals
1. Riduci $\mathsf{succ}\, c_1$ alla forma normale, scrivendo ogni passo.
2. Dimostra che $\mathsf{if}\, (\mathsf{iszero}\, c_2)\, M N \twoheadrightarrow_\beta N$.
:::
