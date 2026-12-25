---
title: "Che cosa calcola il Sistema F"
source: content/F7-type-theory/06-girard-normalization/06-girsn-representable.md
source_hash: "f57476ad"
translator: agent
reviewed_by: ""
---

Un termine chiuso $F : \mathrm{Nat} \to \mathrm{Nat}$ del Sistema F definisce una funzione sui numeri naturali: per il @thm:girsn-girard, il @thm:sysf-subject-reduction e il @thm:sysf-church-rosser, $F\,\overline{n}$ si riduce a esattamente un termine chiuso in forma normale di $\mathrm{Nat}$, e la @prop:sysf-booleans elenca questi termini. Quando questo termine è un numerale $\overline{f(n)}$ per ogni $n$, il termine $F$ definisce una funzione $f$, e una tale funzione è totale e calcolabile. Questa sezione si chiede quali siano.

## Le funzioni dimostrabilmente totali

Una funzione $f : \mathbb{N}^k \to \mathbb{N}$ è *definita* nel Sistema F se un termine chiuso $F : \mathrm{Nat} \to \dots \to \mathrm{Nat}$ con $k$ argomenti soddisfa $F\,\overline{n_1} \cdots \overline{n_k} =_\beta \overline{f(n_1, \dots, n_k)}$ per tutti gli argomenti. Una funzione calcolabile è *dimostrabilmente totale* in $\mathsf{PA}_2$ se $\mathsf{PA}_2$ dimostra che un suo programma si ferma su ogni ingresso.

::: theorem thm:girsn-representable (Girard) {lean="none: the statement needs provable totality in second-order arithmetic, which is not defined in Lean"}
Una funzione $f : \mathbb{N}^k \to \mathbb{N}$ è definita nel Sistema F se e solo se è calcolabile e dimostrabilmente totale in $\mathsf{PA}_2$.
:::

Il teorema è enunciato senza dimostrazione [@girard1972; @girard1989]. Una direzione formalizza la normalizzazione dei termini del Sistema F di tipo $\mathrm{Nat}$ in $\mathsf{PA}_2$, che funziona per ogni termine separatamente, come diceva la @sec:girsn-consistency. L'altra è l'interpretazione di $\mathsf{PA}_2$ nel Sistema F alla base del @thm:girsn-unprovable. La classe è ampia. Contiene ogni funzione che l'aritmetica di Peano dimostra essere totale, e anche di più, poiché una funzione costruita per diagonalizzazione sulla normalizzazione di tutti i termini del sistema T è dimostrabilmente totale in $\mathsf{PA}_2$ ma non in $\mathsf{PA}$.

## La funzione di Ackermann-Péter

Il calcolo con tipi semplici con i numerali di un solo tipo definisce solo i polinomi estesi (@thm:stlc-schwichtenberg). Il Sistema F itera su qualsiasi tipo, e un'iterazione sul tipo $\mathrm{Nat} \to \mathrm{Nat}$ va oltre la ricorsione primitiva. Sia
$$ \mathrm{ack} = \lambda m{:}\mathrm{Nat}.\,m\,[\mathrm{Nat} \to \mathrm{Nat}]\,G\,\mathrm{succ}, \qquad G = \lambda f{:}\mathrm{Nat} \to \mathrm{Nat}.\lambda n{:}\mathrm{Nat}.\,n\,[\mathrm{Nat}]\,f\,(f\,\overline{1}). $$

::: proposition prop:girsn-ackermann (Ackermann-Péter nel Sistema F) {lean="none: only the typing and the equations are in reach; the bound on the number of reduction steps needs a cost model of reduction in System F"}
1. Il termine $\mathrm{ack}$ ha tipo $\mathrm{Nat} \to \mathrm{Nat} \to \mathrm{Nat}$, e $\mathrm{ack}\,\overline{m}\,\overline{n} =_\beta \overline{A(m, n)}$ per la funzione di Ackermann-Péter $A$ della @def:prec-ackermann.
2. Il numero di passi di una qualsiasi riduzione della cancellazione di $\mathrm{ack}\,\overline{m}\,\overline{m}$ alla sua forma normale non è limitato da alcuna funzione primitivamente ricorsiva di $m$. Lo stesso vale per il termine stesso, le cui riduzioni hanno almeno tanti passi quante le loro cancellazioni.
:::

::: proof
1. Il tipo segue dalle regole: $n\,[\mathrm{Nat}]\,f\,(f\,\overline{1})$ ha tipo $\mathrm{Nat}$ quando $f : \mathrm{Nat} \to \mathrm{Nat}$, quindi $G : (\mathrm{Nat} \to \mathrm{Nat}) \to \mathrm{Nat} \to \mathrm{Nat}$. Diciamo che un termine $h$ rappresenta una funzione $g : \mathbb{N} \to \mathbb{N}$ se $h\,\overline{k} =_\beta \overline{g(k)}$ per ogni $k$. Abbiamo $\mathrm{ack}\,\overline{m} =_\beta G^m\,\mathrm{succ}$, con $m$ copie di $G$, e dimostriamo per induzione su $m$ che $G^m\,\mathrm{succ}$ rappresenta $A(m, \cdot)$. Per $m = 0$, $\mathrm{succ}$ rappresenta $n \mapsto n + 1$ (@prop:sysf-numerals). Supponiamo che $h$ rappresenti $g = A(m, \cdot)$. Allora $G\,h\,\overline{n} =_\beta \overline{n}\,[\mathrm{Nat}]\,h\,(h\,\overline{1}) =_\beta h^{n+1}\,\overline{1} =_\beta \overline{g^{n+1}(1)}$. Per induzione su $n$, $A(m + 1, n) = g^{n+1}(1)$: per $n = 0$ entrambi i membri sono $A(m, 1)$, e $A(m + 1, n + 1) = g(A(m + 1, n)) = g(g^{n+1}(1))$. Quindi $G\,h$ rappresenta $A(m + 1, \cdot)$.
2. La dimensione di un termine è il numero delle sue variabili, astrazioni e applicazioni. Un passo $(\lambda x.P)\,Q \to_\beta P[x := Q]$ all'interno di un termine di dimensione $s$ produce un termine di dimensione al massimo $s^2$. Infatti il numero di copie di $x$ in $P$ è al massimo la dimensione di $P$, e ogni copia è sostituita da un termine della dimensione di $Q$. Quindi $k$ passi da un termine di dimensione $s_0$ producono una dimensione al massimo $s_0^{2^k}$. Il termine cancellato $\mathrm{ack}\,\overline{m}\,\overline{m}$ ha dimensione $s_0 \le c\,(m + 1)$ per una costante $c$, e la sua forma normale è il numerale di $A(m, m)$, di dimensione maggiore di $A(m, m)$. Se il numero di passi fosse al massimo $p(m)$ per una funzione primitivamente ricorsiva $p$, allora $A(m, m) < (c\,(m + 1))^{2^{p(m)}}$, con un membro di destra $q(m)$ primitivamente ricorsivo. Per il @thm:prec-ackermann-dominates esiste un $m_0$ con $q(m) < A(m_0, m)$ per ogni $m$, e $A(m_0, m) \le A(m, m)$ per $m \ge m_0$ per la @prop:prec-ackermann-monotone. Quindi $A(m, m) < A(m, m)$ per $m \ge m_0$, che è falso.
:::

Il programma scrive $\mathrm{ack}$ nella sintassi del verificatore della @sec:sysf-encodings:

```go file=examples/F7/girsn/ack.go region=girsn-ack
// Ack is the Ackermann function in System F. The step from row m to row
// m + 1 takes f to the function n ↦ f^(n+1)(1), by an iteration at Nat.
const Ack = "λm:Nat.m [Nat → Nat] (λf:Nat → Nat.λn:Nat.n [Nat] f (f 1)) succ"
```

`ExampleAckF` ne verifica il tipo, e `AckF` normalizza in ordine normale il termine cancellato $\mathrm{ack}\,\overline{m}\,\overline{n}$. I valori coincidono con la ricorsione della @def:prec-ackermann, e il numero di passi cresce con i valori:

```text
ack : Nat → Nat → Nat
A(m,n)/steps      n=0      n=1      n=2      n=3
m=0               1/6      2/6      3/6      4/6
m=1              2/10     3/13     4/16     5/19
m=2              3/17     5/33     7/55     9/83
m=3              5/37   13/191   29/881  61/3795
```

La stessa iterazione su un tipo superiore è possibile nel sistema T di Gödel, quindi la funzione di Ackermann-Péter non separa il Sistema F dal sistema T. Ciò che li separa è il @thm:girsn-representable: il sistema T definisce le funzioni che l'aritmetica di Peano dimostra essere totali, e il Sistema F quelle che $\mathsf{PA}_2$ dimostra essere totali.
