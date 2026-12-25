---
title: "Ricorsione primitiva"
source: content/F5-computability/03-primitive-recursion/02-prec-recursion.md
source_hash: "59edc9a5"
translator: agent
reviewed_by: ""
---

F1 ha definito successioni con un valore iniziale e una regola che ricava ogni valore dal precedente (@prop:recursion-unique). La ricorsione primitiva è quella definizione con un parametro $x$ che si porta dietro, e con un valore iniziale e una regola presi dalla classe.

::: definition def:prec-primitive-recursion (Ricorsione primitiva)
Sia $k \ge 1$, $f \colon \mathbb{N}^k \to \mathbb{N}$ e $g \colon \mathbb{N}^{k + 2} \to \mathbb{N}$. La funzione $h = \operatorname{Rec}(f, g) \colon \mathbb{N}^{k + 1} \to \mathbb{N}$ definita per **ricorsione primitiva** da $f$ e $g$ è data da
$$ h(x, 0) = f(x), \qquad h(x, y + 1) = g(x, y, h(x, y)). $$ {#eq:prec-schema}
Per un numero $a$ e $g \colon \mathbb{N}^2 \to \mathbb{N}$, la funzione $h = \operatorname{Rec}(a, g) \colon \mathbb{N} \to \mathbb{N}$ è data da $h(0) = a$ e $h(y + 1) = g(y, h(y))$.
:::

::: lean def:prec-primitive-recursion
:::

Per ogni $x$ fissato, la successione $y \mapsto h(x, y)$ è definita da un valore iniziale e una regola, quindi la @prop:recursion-unique mostra che al massimo una funzione soddisfa l'@eq:prec-schema. Una funzione esiste: calcola $h(x, 0)$, poi $h(x, 1)$, e così via fino a $h(x, y)$, e prende l'ultimo valore come $h(x, y)$. Questo ciclo è l'algoritmo dello schema. La @fig:prec-schema lo esegue per la moltiplicazione definita sotto.

::: figure fig:prec-schema {fig=f5-prec-schema width=1.0}
Lo schema dell'@eq:prec-schema come ciclo, per $h = \operatorname{mult}$ e $x = 3$. Il valore iniziale $f(x) = 0$ dà $h(3, 0)$ e ogni freccia applica una volta il passo $g(x, y, \cdot)$, che aggiunge $x$. Dopo $y = 4$ frecce il ciclo contiene $h(3, 4) = 12$. Il numero di frecce è l'ultimo argomento, noto prima che il ciclo cominci.
:::

::: definition def:prec-primitive-recursive (Funzione ricorsiva primitiva)
Le **funzioni ricorsive primitive** formano la più piccola classe di funzioni che contiene le funzioni iniziali della @def:prec-initial ed è chiusa rispetto alla composizione e rispetto alla ricorsione primitiva in entrambe le forme della @def:prec-primitive-recursion.
:::

::: lean def:prec-primitive-recursive
:::

«La più piccola» significa: una funzione è ricorsiva primitiva esattamente quando un termine costruito con $\operatorname{zero}$, $\operatorname{succ}$, le proiezioni, la composizione e le due forme di $\operatorname{Rec}$ la denota. L'insieme delle funzioni che i termini denotano contiene le funzioni iniziali ed è chiuso rispetto alle regole, e ogni classe con queste proprietà lo contiene. Per dimostrare che ogni funzione ricorsiva primitiva ha una data proprietà, basta mostrare che le funzioni iniziali la hanno e che le regole la preservano. Questa è *induzione sui termini*, e la usano la maggior parte delle dimostrazioni di questo capitolo.

## Aritmetica

::: proposition prop:prec-arithmetic (L'aritmetica è ricorsiva primitiva)
Le funzioni $x + y$, $x \cdot y$, $x^y$ con $x^0 = 1$, e $x!$ sono ricorsive primitive. Lo sono anche il predecessore $\operatorname{pred}(x) = x \mathbin{\dot -} 1$ e la sottrazione troncata $x \mathbin{\dot -} y$, che è $x - y$ se $x \ge y$ e $0$ altrimenti. Lo sono anche il segno $\operatorname{sg}(x)$, che è $0$ per $x = 0$ e $1$ altrimenti, e le funzioni $\overline{\operatorname{sg}}(x) = 1 \mathbin{\dot -} \operatorname{sg}(x)$, $|x - y|$, $\min(x, y)$ e $\max(x, y)$.
:::

::: proof
Diamo una ricorsione per ciascuna, con il passo espresso in termini di funzioni già trattate. Le proiezioni che selezionano gli argomenti sono sottintese, come convenuto nella @sec:prec-initial.

- $\operatorname{add}(x, 0) = x$ e $\operatorname{add}(x, y + 1) = \operatorname{succ}(\operatorname{add}(x, y))$. Come termine, $\operatorname{add} = \operatorname{Rec}(\operatorname{proj}^1_1, \operatorname{succ} \circ \operatorname{proj}^3_3)$.
- $\operatorname{mult}(x, 0) = 0$ e $\operatorname{mult}(x, y + 1) = \operatorname{add}(\operatorname{mult}(x, y), x)$, quindi $\operatorname{mult} = \operatorname{Rec}(\operatorname{zero}, \operatorname{add} \circ (\operatorname{proj}^3_3, \operatorname{proj}^3_1))$.
- $\operatorname{pow}(x, 0) = 1$ e $\operatorname{pow}(x, y + 1) = \operatorname{mult}(\operatorname{pow}(x, y), x)$.
- $0! = 1$ e $(y + 1)! = \operatorname{mult}(y + 1, y!)$, quindi $y \mapsto y! = \operatorname{Rec}(1, \operatorname{mult} \circ (\operatorname{succ} \circ \operatorname{proj}^2_1, \operatorname{proj}^2_2))$.
- $\operatorname{pred}(0) = 0$ e $\operatorname{pred}(y + 1) = y$, quindi $\operatorname{pred} = \operatorname{Rec}(0, \operatorname{proj}^2_1)$.
- $x \mathbin{\dot -} 0 = x$ e $x \mathbin{\dot -} (y + 1) = \operatorname{pred}(x \mathbin{\dot -} y)$.
- $\operatorname{sg}(0) = 0$ e $\operatorname{sg}(y + 1) = 1$, una ricorsione il cui passo è la costante $1$. Allora $\overline{\operatorname{sg}}(x) = 1 \mathbin{\dot -} \operatorname{sg}(x)$ è una composizione.
- $|x - y| = (x \mathbin{\dot -} y) + (y \mathbin{\dot -} x)$, $\min(x, y) = x \mathbin{\dot -} (x \mathbin{\dot -} y)$ e $\max(x, y) = x + (y \mathbin{\dot -} x)$ sono composizioni.

Ogni equazione vale per definizione della funzione a sinistra, per esempio $x \mathbin{\dot -} (y + 1) = (x \mathbin{\dot -} y) \mathbin{\dot -} 1$. Per la @prop:recursion-unique la ricorsione definisce quella funzione.
:::

::: lean prop:prec-arithmetic
:::

Un termine è un albero, e la @fig:prec-tree disegna il termine per $\operatorname{mult}$. I suoi nodi interni sono le regole, e le sue foglie sono funzioni iniziali. La stessa funzione ha altri termini; per esempio $\operatorname{mult} \circ (\operatorname{proj}^2_2, \operatorname{proj}^2_1)$ denota pure $x \cdot y$, per la legge commutativa, ma la calcola in un altro modo.

::: figure fig:prec-tree {fig=f5-prec-tree width=1.0}
Il termine $\operatorname{mult} = \operatorname{Rec}(\operatorname{zero}, \operatorname{add} \circ (\operatorname{proj}^3_3, \operatorname{proj}^3_1))$ come albero, con l'arità di ogni nodo di regola tra parentesi quadre. Il sottoalbero $\operatorname{add} = \operatorname{Rec}(\operatorname{proj}^1_1, \operatorname{succ} \circ \operatorname{proj}^3_3)$ ha $5$ nodi e l'albero intero ne ha $10$. Un nodo di composizione elenca prima $g$ e poi $f_1, \dots, f_l$.
:::

## Valutazione

Un termine è un programma, e la sua valutazione è una visita ricorsiva dell'albero.

::: algorithm alg:prec-eval (Valutare un termine)
Ingressi: un termine ben formato $t$ di arità $k$, e $x \in \mathbb{N}^k$. Uscita: il valore $t(x)$.

1. se $t = \operatorname{zero}$, restituisci $0$; se $t = \operatorname{succ}$, restituisci $x_1 + 1$; se $t = \operatorname{proj}^k_i$, restituisci $x_i$
2. se $t = g \circ (f_1, \dots, f_l)$: per $j = 1, \dots, l$ sia $y_j \leftarrow \operatorname{Eval}(f_j, x)$; restituisci $\operatorname{Eval}(g, y_1, \dots, y_l)$
3. se $t = \operatorname{Rec}(f, g)$ e $x = (x', y)$: sia $v \leftarrow \operatorname{Eval}(f, x')$; per $i = 0, 1, \dots, y - 1$ sia $v \leftarrow \operatorname{Eval}(g, x', i, v)$; restituisci $v$
4. se $t = \operatorname{Rec}(a, g)$ e $x = (y)$: sia $v \leftarrow a$; per $i = 0, 1, \dots, y - 1$ sia $v \leftarrow \operatorname{Eval}(g, i, v)$; restituisci $v$
:::

Il metodo `Eval` del pacchetto realizza l'algoritmo. Conta le proprie chiamate, una per ogni nodo che visita, così che si può misurare il costo di un termine:

```go file=examples/F5/prec/prec.go region=eval
// Eval returns t(x) and adds to *calls the number of applications of
// initial functions and of rules that the evaluation makes, one for each
// call of eval. The recursion runs as a loop that counts y up from 0.
func (t *Term) Eval(calls *int, x ...int) int {
    *calls++
    switch t.Kind {
    case KZero:
        return 0
    case KSucc:
        return x[0] + 1
    case KProj:
        return x[t.I-1]
    case KComp:
        ys := make([]int, len(t.Sub)-1)
        for j, f := range t.Sub[1:] {
            ys[j] = f.Eval(calls, x...)
        }
        return t.Sub[0].Eval(calls, ys...)
    case KRec:
        k := len(x) - 1
        h := t.Sub[0].Eval(calls, x[:k]...)
        for y := 0; y < x[k]; y++ {
            h = t.Sub[1].Eval(calls, append(append([]int{}, x[:k]...), y, h)...)
        }
        return h
    default: // KRec0
        h := t.A
        for y := 0; y < x[0]; y++ {
            h = t.Sub[0].Eval(calls, y, h)
        }
        return h
    }
}
```

Su $\operatorname{add}(x, y)$ la visita fa $3y + 2$ chiamate: una per la radice, una per $\operatorname{proj}^1_1$, e tre per ogni passo del ciclo, per la composizione, la proiezione e il successore. Su $\operatorname{mult}(x, y)$ fa $2 + y(3x + 5)$ chiamate, poiché il passo $i$ costa tre chiamate e poi un'addizione con l'ultimo argomento $x$. Quindi $\operatorname{mult}(3, 4)$ richiede $58$ chiamate e $\operatorname{mult}(2, 3)$ richiede $35$. Il fattoriale $4! = 24$ richiede $178$ chiamate. I termini di questa sezione calcolano contando in unità, come fanno i programmi a registri, e i costi crescono con i valori.

::: theorem thm:prec-computable (Le funzioni ricorsive primitive sono calcolabili) {lean="none: the proof needs register programs for the basic functions and the rules, which this library has not stated yet"}
Ogni funzione ricorsiva primitiva è totale e calcolabile da un programma a registri.
:::

::: proof
Per induzione sui termini. Le funzioni iniziali sono totali, e ciascuna è calcolata da un breve programma a registri. Il programma per $\operatorname{zero}$ si ferma subito, quello per $\operatorname{succ}$ sposta $R_1$ in $R_0$ e aggiunge $1$, e quello per $\operatorname{proj}^k_i$ sposta $R_i$ in $R_0$.

Una composizione $g \circ (f_1, \dots, f_l)$ di funzioni totali calcolabili è totale, ed è calcolabile per la @prop:rgm-macro.

Sia $h = \operatorname{Rec}(f, g)$ con $f$ e $g$ totali e calcolate dai programmi $F$ e $G$. La funzione $h$ è totale: per ogni $x$, l'induzione su $y$ mostra che $h(x, y)$ è definita. Prendiamo tre registri nuovi $c$, $d$ ed $e$. Il programma con macro prima imposta $R_c \leftarrow F(R_1, \dots, R_k)$, $R_d \leftarrow 0$ e $R_e \leftarrow R_{k + 1}$. Poi esegue un ciclo: se $R_e = 0$, esce dal ciclo; altrimenti sottrae $1$ da $R_e$, imposta $R_c \leftarrow G(R_1, \dots, R_k, R_d, R_c)$, aggiunge $1$ a $R_d$ e torna indietro. Dopo il ciclo imposta $R_0 \leftarrow R_c$ e si ferma. Il test e la sottrazione sono un'unica istruzione $\mathrm{dec}(e, \cdot)$. Per induzione sui passi, dopo il passo $i$ il registro $R_c$ contiene $h(x, i)$ e $R_d$ contiene $i$, e il ciclo esegue $y$ passi. Quindi il programma si ferma con $h(x, y)$ in $R_0$, e la @prop:rgm-macro lo trasforma in un programma a registri. La forma $\operatorname{Rec}(a, g)$ è identica con $R_c \leftarrow a$ all'inizio.
:::

Ogni funzione ricorsiva primitiva è totale perché il numero di passi del ciclo di una ricorsione è noto quando il ciclo inizia. Questa è la proprietà che manca ai programmi a registri del Capitolo 1: un ciclo con $\mathrm{dec}$ e un salto può girare per sempre.

::: check chk:prec-recursion
1. Scrivi $\operatorname{pow}$ come termine, nello stile del termine per $\operatorname{mult}$.
2. Sia $h = \operatorname{Rec}(\operatorname{proj}^1_1, \operatorname{mult} \circ (\operatorname{proj}^3_3, \operatorname{proj}^3_3))$. Calcola $h(2, 0)$, $h(2, 1)$, $h(2, 2)$ e $h(2, 3)$, e dai una formula per $h(x, y)$.
3. Quante chiamate fa l'@alg:prec-eval su $\operatorname{add}(5, 4)$, e su $\operatorname{add}(4, 5)$?
:::
