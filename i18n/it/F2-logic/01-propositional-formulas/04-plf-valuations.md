---
title: Assegnazioni di verità
source: content/F2-logic/01-propositional-formulas/04-plf-valuations.md
source_hash: "665848c7"
translator: agent
reviewed_by: ""
---

Fino a ora una formula era una stringa priva di significato. Il significato arriva quando assegniamo a ogni variabile un valore di verità. Allora ogni formula ottiene a sua volta un valore di verità, calcolato dai valori delle sue parti come nelle tavole di verità di F1. In questo libro i valori di verità sono i numeri 1 per vero e 0 per falso, al posto di V e F di F1; i numeri rendono brevi le regole.

## Assegnazioni e loro estensione

::: definition def:plf-truth-assignment (Assegnazione di verità)
Un'**assegnazione di verità** è una funzione $v$ da un insieme di variabili proposizionali a $\{0, 1\}$. Quando il dominio di $v$ contiene $\operatorname{var}(\varphi)$, diciamo che $v$ è un'assegnazione per $\varphi$.
:::

::: lean def:plf-truth-assignment
:::

Le regole dei connettivi sono le tavole di verità del Capitolo 1 di F1, scritte come funzioni su $\{0, 1\}$:
$$ \neg a = 1 - a, \quad a \wedge b = \min(a, b), \quad a \vee b = \max(a, b), \quad (a \to b) = \max(1 - a, b), \quad (a \leftrightarrow b) = \begin{cases} 1 & a = b \\ 0 & a \neq b. \end{cases} $$ {#eq:plf-truth-functions}
Per esempio $a \to b$ vale 0 solo quando $a = 1$ e $b = 0$, come in F1.

::: theorem thm:plf-valuation-extension (Estensione di un'assegnazione)
Sia $v$ un'assegnazione di verità sull'insieme di tutte le variabili. Esiste esattamente una funzione $\overline{v}$ dalle formule a $\{0, 1\}$ tale che $\overline{v}(p) = v(p)$ per ogni variabile $p$, $\overline{v}(\bot) = 0$, $\overline{v}(\neg \psi) = 1 - \overline{v}(\psi)$ e $\overline{v}((\psi \circ \chi)) = \overline{v}(\psi) \circ \overline{v}(\chi)$ con le funzioni dell'@eq:plf-truth-functions.
:::

::: proof
Questa è il @thm:plf-recursion-formulas con $X = \{0, 1\}$, $a(p) = v(p)$, $a(\bot) = 0$, $g_\neg(x) = 1 - x$ e $g_\circ$ la funzione di $\circ$ nell'@eq:plf-truth-functions.
:::

::: lean thm:plf-valuation-extension
:::

Il numero $\overline{v}(\varphi)$ è il valore di $\varphi$ rispetto a $v$. Quando $\overline{v}(\varphi) = 1$, diciamo che $v$ soddisfa $\varphi$. Il valore sale lungo l'albero dalle foglie, come mostra la @fig:plf-valuation-flow.

::: figure fig:plf-valuation-flow {fig=f2-plf-valuation-flow width=0.5}
I valori dei nodi dell'albero di $((p \wedge q) \to \neg r)$ con $p = q = r = 1$. I valori salgono dalle foglie. La radice riceve $1 \to 0 = 0$.
:::

## Il valore dipende dalle variabili della formula

Un'assegnazione di verità assegna un valore a ogni variabile, ma il valore di $\varphi$ usa solo le variabili che compaiono in $\varphi$. È per questo che una tavola di verità elenca solo quelle.

::: proposition prop:plf-coincidence (Coincidenza)
Siano $v$ e $w$ assegnazioni di verità che coincidono su $\operatorname{var}(\varphi)$. Allora $\overline{v}(\varphi) = \overline{w}(\varphi)$.
:::

::: proof
Per induzione su $\varphi$, dimostriamo l'affermazione per ogni $v$ e $w$ insieme. Se $\varphi$ è una variabile $p$, allora $p \in \operatorname{var}(\varphi)$, quindi $\overline{v}(p) = v(p) = w(p) = \overline{w}(p)$. Se $\varphi = \bot$, entrambi i valori sono 0. Se $\varphi = \neg \psi$, allora $\operatorname{var}(\psi) = \operatorname{var}(\varphi)$, quindi $v$ e $w$ coincidono su $\operatorname{var}(\psi)$ e per ipotesi $\overline{v}(\psi) = \overline{w}(\psi)$; dunque $\overline{v}(\varphi) = 1 - \overline{v}(\psi) = \overline{w}(\varphi)$. Se $\varphi = (\psi \circ \chi)$, allora $v$ e $w$ coincidono su $\operatorname{var}(\psi)$ e su $\operatorname{var}(\chi)$, che sono entrambi sottoinsiemi di $\operatorname{var}(\varphi)$. L'ipotesi fornisce valori uguali per $\psi$ e per $\chi$, e quindi per $\varphi$.
:::

::: lean prop:plf-coincidence
:::

Possiamo quindi parlare del valore di $\varphi$ rispetto a un'assegnazione il cui dominio è un qualsiasi insieme che contiene $\operatorname{var}(\varphi)$. Estendila in qualsiasi modo a tutte le variabili; per la @prop:plf-coincidence il valore non dipende dalla scelta.

## Calcolo dei valori e delle tavole

La definizione di $\overline{v}$ è una ricorsione, e lo è anche il suo calcolo.

::: algorithm alg:plf-eval (Il valore di una formula)
1. sia $\varphi$ una formula, data dal suo albero, e $v$ un'assegnazione per $\varphi$
2. se $\varphi$ è una variabile $p$: restituisci $v(p)$
3. se $\varphi$ è $\bot$: restituisci 0
4. se $\varphi$ è $\neg \psi$: calcola $a$, il valore di $\psi$, e restituisci $1 - a$
5. se $\varphi$ è $(\psi \circ \chi)$: calcola i valori $a$ di $\psi$ e $b$ di $\chi$, e restituisci $a \circ b$ secondo l'@eq:plf-truth-functions
:::

Ogni nodo dell'albero è visitato una sola volta, quindi il tempo è lineare nella lunghezza di $\varphi$. Ecco il metodo `Eval` del pacchetto examples/F2/formula. Il tipo `Assignment` associa il nome di una variabile a 0 o 1.

```go file=examples/F2/formula/eval.go region=eval
switch f.Kind {
case Var:
    return v[f.Name]
case Bot:
    return 0
case Not:
    return 1 - f.A.Eval(v)
}
a, b := f.A.Eval(v), f.B.Eval(v)
switch f.Kind {
case And:
    return min(a, b)
case Or:
    return max(a, b)
case Imp:
    return max(1-a, b)
}
if a == b { // Iff
    return 1
}
return 0
```

La tavola di verità di F1 (@alg:truth-table) è ora l'elenco dei valori $\overline{v}(\varphi)$ per tutte le assegnazioni di $\operatorname{var}(\varphi)$.

::: algorithm alg:plf-truth-table (Tavola di verità di una formula)
1. siano $p_1, \dots, p_n$ le variabili di $\varphi$ nell'ordine della loro prima occorrenza
2. per $r = 0, 1, \dots, 2^n - 1$
3. | per $i = 1, \dots, n$: poni $v(p_i) = 0$ se il bit $i$ di $r$, contati da sinistra tra $n$ bit, è 1, e $v(p_i) = 1$ se è 0
4. | calcola $\overline{v}(\varphi)$ con l'@alg:plf-eval e stampa la riga $v(p_1), \dots, v(p_n), \overline{v}(\varphi)$
:::

La prima riga assegna a ogni variabile il valore 1, come nelle tavole di F1. Nel pacchetto Go il ciclo è:

```go file=examples/F2/formula/eval.go region=table
for r := 0; r < 1<<n; r++ {
    v := Assignment{}
    row := make([]int, 0, n+1)
    for i, x := range vars {
        v[x] = 1 - (r>>(n-1-i))&1
        row = append(row, v[x])
    }
    t.Rows = append(t.Rows, append(row, f.Eval(v)))
}
```

La tavola ha $2^n$ righe e ogni riga costa un tempo lineare nella lunghezza $\ell$ di $\varphi$, quindi l'intera tavola costa un tempo dell'ordine di $2^n \ell$. La @sec:plf-counting torna su questo costo.

::: example ex:plf-table (Una tavola letta dall'albero)
Per $\varphi = ((p \wedge q) \to \neg r)$ le variabili sono $p$, $q$ e $r$, e la tavola è quella della @fig:plf-opening. Il valore è 0 esattamente quando $p \wedge q$ vale 1 e $\neg r$ vale 0, cioè quando $p = q = r = 1$. Quindi la tavola ha uno 0 nella sua prima riga e un 1 nelle altre sette.
:::

::: check chk:plf-valuations
1. Sia $v(p) = 1$, $v(q) = 0$ e $v(r) = 0$. Calcola $\overline{v}(\varphi)$ per $\varphi = ((p \to q) \to (\neg p \vee r))$, nodo per nodo.
2. Quante righe ha la tavola di verità di $(p_1 \wedge p_2) \vee (p_3 \to p_1)$?
3. Sia $v(p) = 1$ e $w(p) = 0$, ed entrambe diano a $q$ il valore 1. Trova una formula $\varphi$ con $\overline{v}(\varphi) \neq \overline{w}(\varphi)$ e una con $\overline{v}(\varphi) = \overline{w}(\varphi)$ che contenga $p$.
:::
