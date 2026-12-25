---
title: "Punti fissi e ricorsione"
source: content/F5-computability/05-lambda-calculus/05-lcalc-fixed-points.md
source_hash: "50c6303a"
translator: agent
reviewed_by: ""
---

Una definizione ricorsiva nomina la funzione che definisce a destra, e un λ-termine non ha nomi. La via d'uscita è leggere la definizione come un'equazione: il fattoriale è un punto fisso dell'applicazione che manda $f$ in $\lambda n.\, \text{se } n = 0 \text{ allora } 1 \text{ altrimenti } n \cdot f(n - 1)$.

::: theorem thm:lcalc-fixed-point (Teorema del punto fisso)
Per ogni termine $F$ esiste un termine $X$ tale che $F X =_\beta X$. Un tale $X$ è $\mathsf{Y} F$, dove
$$ \mathsf{Y} = \lambda f.\, (\lambda x.\, f (x x))(\lambda x.\, f (x x)). $$ {#eq:lcalc-y}
:::

::: proof
Sia $W = \lambda x.\, F (x x)$. Allora $\mathsf{Y} F \to_\beta W W \to_\beta F (W W)$, e $F (\mathsf{Y} F) \to_\beta F (W W)$. Quindi $\mathsf{Y} F$ e $F (\mathsf{Y} F)$ hanno il ridotto comune $F (W W)$, e $F (\mathsf{Y} F) =_\beta \mathsf{Y} F$.
:::

::: lean thm:lcalc-fixed-point
:::

Un termine chiuso $Z$ tale che $Z F =_\beta F (Z F)$ per ogni $F$ è un **combinatore di punto fisso**. $\mathsf{Y}$ è quello di Curry.

::: proposition prop:lcalc-y-combinator (Due combinatori di punto fisso)
1. $\mathsf{Y}$ è un combinatore di punto fisso, ma $\mathsf{Y} g$ non si riduce a $g (\mathsf{Y} g)$ per una variabile $g$.
2. Il termine di Turing $\Theta = A A$, dove $A = \lambda x f.\, f (x x f)$, è un combinatore di punto fisso con $\Theta F \twoheadrightarrow_\beta F (\Theta F)$, in $2$ passi.
:::

::: proof
1. Sia $V = \lambda x.\, f (x x)$, così che $\mathsf{Y} = \lambda f.\, V V$, e sia $W = V[g/f]$. Per induzione sulla lunghezza di una riduzione, ogni ridotto di $\mathsf{Y} g$ è $(\lambda f.\, f^k (V V))\, g$ oppure $g^k (W W)$ per un certo $k \ge 0$. Nessuno di questi è $g (\mathsf{Y} g)$.
2. $\Theta F = A A F \to_\beta (\lambda f.\, f (A A f)) F \to_\beta F (A A F) = F (\Theta F)$.
:::

::: lean prop:lcalc-y-combinator
:::

La @fig:lcalc-y disegna entrambi.

::: figure fig:lcalc-y {fig=f5-lcalc-y width=1.0}
A sinistra: $\mathsf{Y} g$ e $g (\mathsf{Y} g)$ non si riducono l'uno nell'altro, ma entrambi raggiungono $g (W W)$, con $W = \lambda x.\, g (x x)$: in $2$ passi e in $1$. A destra: il $\Theta g$ di Turing raggiunge $g (\Theta g)$ in $2$ passi, quindi lo svolgimento è una riduzione.
:::

## Ricorsione

Una definizione ricorsiva è ora un punto fisso. Per il fattoriale, sia
$$ \mathsf{F} = \lambda f n.\, \mathsf{if}\, (\mathsf{iszero}\, n)\, c_1\, (\mathsf{mult}\, n\, (f\, (\mathsf{pred}\, n))), \qquad \mathsf{fact} = \mathsf{Y}\, \mathsf{F}. $$ {#eq:lcalc-fact}
Allora $\mathsf{fact} =_\beta \mathsf{F}\, \mathsf{fact}$, quindi $\mathsf{fact}\, c_0 =_\beta c_1$, e per $n \ge 1$
$$ \mathsf{fact}\, c_n =_\beta \mathsf{if}\, (\mathsf{iszero}\, c_n)\, c_1\, (\mathsf{mult}\, c_n\, (\mathsf{fact}\, (\mathsf{pred}\, c_n))) =_\beta \mathsf{mult}\, c_n\, (\mathsf{fact}\, c_{n - 1}). $$
Per induzione su $n$, $\mathsf{fact}\, c_n =_\beta c_{n!}$, e per il @thm:lcalc-unique-normal-form, $\mathsf{fact}\, c_n \twoheadrightarrow_\beta c_{n!}$. La @fig:lcalc-factorial conta i passi.

La funzione di Ackermann-Péter (@def:prec-ackermann) ha persino un termine costruito senza un combinatore di punto fisso: $\mathsf{ack} = \lambda m.\, m\, (\lambda f n.\, n f (f c_1))\, \mathsf{succ}$ itera l'iterazione (@exr:lcalc-ackermann).

::: figure fig:lcalc-factorial {fig=f5-lcalc-factorial width=1.0}
I passi in ordine normale da $\mathsf{fact}\, c_n$ a $c_{n!}$, su scala logaritmica, per $n \le 6$, da $12$ a $666\,652$. La linea tratteggiata è $n!$: i passi crescono un po' più velocemente, poiché $c_{n!}$ scrive $n!$ applicazioni di $f$.
:::

L'ordine normale è necessario qui: l'ordine applicativo riduce sotto il $\lambda f$ di $\mathsf{Y}$ e svolge il suo $V V$ all'infinito. I linguaggi che valutano gli argomenti per primi avvolgono la chiamata ricorsiva in un $\lambda$.

::: check chk:lcalc-fixed-points
1. Trova un termine $X$ tale che $X =_\beta X\, a$, usando $\Theta$.
2. Perché $\mathsf{Y}\, \mathsf{I}$, con $\mathsf{I} = \lambda x.\, x$, è un termine senza forma normale?
:::
