---
title: "Funzioni ricorsive parziali"
source: content/F5-computability/04-partial-recursive/02-murec-partial.md
source_hash: "afe8ccac"
translator: agent
reviewed_by: ""
---

Le regole del Capitolo 3 si applicano alle funzioni parziali così come sono, una volta specificato dove i risultati sono definiti. Con la notazione $\simeq$ della @def:rgm-partial-function, composizione e ricorsione primitiva si scrivono
$$ h(x) \simeq g(f_1(x), \dots, f_l(x)), \qquad h(x, 0) \simeq f(x), \quad h(x, y + 1) \simeq g(x, y, h(x, y)). $$ {#eq:murec-rules}

::: proposition prop:murec-composition-partial (Domini delle regole)
Siano $f$, $g$, $f_1, \dots, f_l$ funzioni parziali con il numero giusto di argomenti.

1. La composizione $h = g \circ (f_1, \dots, f_l)$ è definita in $x$ esattamente quando ogni $f_i(x)$ è definito e $g$ è definito in $(f_1(x), \dots, f_l(x))$.
2. La ricorsione $h = \operatorname{Rec}(f, g)$ è definita in $(x, y)$ esattamente quando $f(x)$ è definito e $g(x, z, h(x, z))$ è definito per ogni $z < y$. Allora $h(x, z)$ è definito per ogni $z \le y$: il dominio di $h(x, \cdot)$ è un segmento iniziale di $\mathbb{N}$.
3. La minimizzazione $h(x) = \mu y \, [\, f(x, y) = 0 \,]$ è definita in $x$ esattamente quando esiste un $y$ con $f(x, y) = 0$ e $f(x, z)$ definito per ogni $z < y$.
:::

::: proof
La parte 1 è il significato di $\simeq$ per una composizione. Per la parte 2, induzione su $y$: $h(x, 0) \simeq f(x)$ è definito quando lo è $f(x)$, e $h(x, y + 1)$ è definito quando lo è $h(x, y)$ e $g$ è definito in $(x, y, h(x, y))$. La parte 3 è la @def:murec-minimization.
:::

::: lean prop:murec-composition-partial
:::

Nella parte 1 la composizione è indefinita quando qualche $f_i(x)$ è indefinito, anche se $g$ non usa quell'argomento: $\operatorname{zero}(f(x))$ è indefinito dove $f$ lo è. Questa è la regola che segue un programma. Il programma calcola ogni argomento prima di chiamare $g$, come fa la macro della @prop:rgm-macro.

::: definition def:murec-partial-recursive (Funzione ricorsiva parziale)
Le **funzioni ricorsive parziali** sono le funzioni parziali $\mathbb{N}^k \rightharpoonup \mathbb{N}$, per $k \ge 1$, nel più piccolo insieme che contiene le funzioni iniziali $\operatorname{zero}$, $\operatorname{succ}$ e $\operatorname{proj}^k_i$ della @def:prec-initial ed è chiuso rispetto a composizione, ricorsione primitiva e minimizzazione. I domini sono quelli della @prop:murec-composition-partial.
:::

::: lean def:murec-partial-recursive
:::

Come nel Capitolo 3, una funzione è ricorsiva parziale esattamente quando qualche termine la denota. I termini sono quelli del Capitolo 3 con una regola in più, $\operatorname{Mu}(f)$, per $\mu y \, [\, f(x, y) = 0 \,]$, dove $f$ ha $k + 1 \ge 2$ argomenti. Non serve la ricorsione costante $\operatorname{Rec}(a, g)$ del Capitolo 3. Poiché $\operatorname{zero}$ e le proiezioni prendono almeno un argomento, una ricorsione a un argomento può portare un primo argomento fittizio, come fa il termine per $\operatorname{pred}$ nel pacchetto `mu`.

::: definition def:murec-total-recursive (Funzione ricorsiva totale)
Una **funzione ricorsiva totale** è una funzione ricorsiva parziale che è totale. Un predicato è *ricorsivo* quando la sua funzione indicatrice è ricorsiva totale.
:::

::: lean def:murec-total-recursive
:::

Molti libri dicono *funzione ricorsiva* per funzione ricorsiva totale, e *insieme ricorsivo* per un insieme con funzione indicatrice ricorsiva. Ogni funzione ricorsiva primitiva è ricorsiva totale, poiché le regole del Capitolo 3 sono tra quelle qui. La funzione di Ackermann-Péter è ricorsiva totale grazie alla ricerca alla fine della @sec:murec-minimization, e non è ricorsiva primitiva. Quindi le funzioni ricorsive totali formano una classe più grande.

## Esempi

::: proposition prop:murec-inverse (Inversa di una funzione crescente)
Sia $f \colon \mathbb{N} \to \mathbb{N}$ ricorsiva totale e strettamente crescente.

1. La funzione parziale $f^{-1}(y) = \mu x \, [\, f(x) = y \,]$ è ricorsiva parziale. È definita esattamente sull'immagine di $f$, e lì $f(f^{-1}(y)) = y$.
2. L'immagine di $f$ è un insieme ricorsivo. Se $f$ è ricorsiva primitiva, l'immagine è un insieme ricorsivo primitivo.
:::

::: proof
1. La funzione $(y, x) \mapsto |f(x) - y|$ è ricorsiva totale, e $f^{-1}$ è la sua minimizzazione. Una funzione $f$ strettamente crescente è iniettiva, quindi $f^{-1}(y)$ è l'unico $x$ con $f(x) = y$ quando esiste, e indefinito altrimenti.
2. Una funzione $f$ strettamente crescente soddisfa $f(x) \ge x$, per induzione su $x$. Quindi $f(x) \ge y$ per $x = y$, e la ricerca $g(y) = \mu x \, [\, f(x) \ge y \,]$ si ferma a qualche $x \le y$. Allora $y$ appartiene all'immagine di $f$ esattamente quando $f(g(y)) = y$, poiché $f(x) < y$ per $x < g(y)$ e $f(x) > f(g(y))$ per $x > g(y)$. La ricerca è limitata da $y$, quindi per una $f$ ricorsiva primitiva è la minimizzazione limitata della @def:prec-bounded-minimization, e il test è ricorsivo primitivo.
:::

::: lean prop:murec-inverse
:::

Per $f(x) = x^2$ questo fornisce la radice quadrata esatta sui quadrati. Per $f(n) = p_n$, l'$n$-esimo primo della @prop:prec-nth-prime, fornisce l'indice di un primo, $\mu n \, [\, p_n = y \,]$, definito sui primi.

L'esempio successivo mostra una funzione ricorsiva parziale che nessuno può ancora calcolare a mano. La congettura di Goldbach afferma che ogni numero pari $2n \ge 4$ è somma di due primi. Sia
$$ \gamma(x) = \mu n \, [\, n \ge 2 \text{ e } 2n \text{ non è somma di due primi} \,]. $$ {#eq:murec-goldbach}
Il predicato tra parentesi quadre è ricorsivo primitivo, con quantificatori limitati da $2n$. Quindi $\gamma$ è ricorsiva parziale. Non dipende da $x$: o è la funzione costante di valore $n$, dove $2n$ è il controesempio minimo, oppure è la funzione vuota, come afferma la congettura. Entrambe sono ricorsive parziali, e nessuno sa quale sia $\gamma$. Una definizione tramite ricerca ci dice che una funzione è ricorsiva parziale. Non ci dice il suo dominio.

## Valutazione con un budget

La ricorsione dell'@alg:prec-eval da sola non può valutare un termine con $\mu$, poiché la valutazione potrebbe non terminare mai. Il valutatore del pacchetto porta un budget di chiamate. Quando il budget si esaurisce, segnala «indefinito per ora»: il valore potrebbe essere indefinito, oppure potrebbe richiedere un budget maggiore, e nessun budget distingue i due casi.

::: algorithm alg:murec-eval (Valutare un termine ricorsivo parziale con un budget)
Ingressi: un termine $t$ di $k$ argomenti, $x \in \mathbb{N}^k$ e un budget $b$. Uscita: $t(x)$, oppure «indefinito per ora».

1. se $b = 0$, segnala «indefinito per ora»; altrimenti sottrai $1$ da $b$
2. per una funzione iniziale, una composizione o una ricorsione, procedi come nell'@alg:prec-eval, e trasmetti «indefinito per ora» verso l'alto appena una parte lo segnala
3. per $\operatorname{Mu}(f)$: per $y = 0, 1, 2, \dots$ valuta $f(x, y)$ con quanto resta di $b$; trasmetti «indefinito per ora» verso l'alto, e restituisci il primo $y$ con valore $0$
:::

```go file=examples/F5/mu/mu.go region=eval
// Eval returns t(x) when the evaluation needs at most *budget calls, one
// for each application of an initial function or a rule, and takes the calls
// from *budget. It returns ok = false, "undefined so far", when the budget
// runs out; the value is then undefined or needs a larger budget.
func (t *Term) Eval(budget *int, x ...int) (v int, ok bool) {
    if *budget == 0 {
        return 0, false
    }
    *budget--
    switch t.Kind {
    case KZero:
        return 0, true
    case KSucc:
        return x[0] + 1, true
    case KProj:
        return x[t.I-1], true
    case KComp:
        ys := make([]int, len(t.Sub)-1)
        for j, f := range t.Sub[1:] {
            if ys[j], ok = f.Eval(budget, x...); !ok {
                return 0, false
            }
        }
        return t.Sub[0].Eval(budget, ys...)
    case KRec:
        k := len(x) - 1
        h, ok := t.Sub[0].Eval(budget, x[:k]...)
        for y := 0; ok && y < x[k]; y++ {
            h, ok = t.Sub[1].Eval(budget, append(append([]int{}, x[:k]...), y, h)...)
        }
        return h, ok
    default: // KMu: try y = 0, 1, 2, ... in turn
        for y := 0; ; y++ {
            v, ok := t.Sub[0].Eval(budget, append(append([]int{}, x...), y)...)
            if !ok {
                return 0, false
            }
            if v == 0 {
                return y, true
            }
        }
    }
}
```

Ogni chiamata consuma un'unità del budget, quindi il ciclo del passo 3 termina: o qualche $f(x, y)$ vale $0$, oppure il budget si esaurisce. Se $t(x)$ è definito, qualche budget è abbastanza grande, in particolare il numero di chiamate che la valutazione effettua. Se $t(x)$ è indefinito, ogni budget si esaurisce. Quindi l'insieme delle coppie $(x, b)$ per cui il valutatore restituisce un valore è decidibile, e $t(x)$ è definito esattamente quando qualche $b$ appartiene a quell'insieme. Il Capitolo 8 trasforma questa struttura, «definito quando qualche ricerca riesce», in una classe di insiemi.

La radice quadrata intera della @fig:murec-search, $\operatorname{Mu}(\operatorname{sq})$ con $\operatorname{sq}(x, y) = (x + 1) \mathbin{\dot -} (y + 1)^2$ costruita da addizione, moltiplicazione e $\mathbin{\dot -}$, restituisce $3$ in $x = 10$ con un budget di $604$ chiamate, e segnala «indefinito per ora» con $603$. Il termine $\operatorname{Mu}(\operatorname{succ} \circ \operatorname{proj}^2_1)$, per $\mu y \, [\, x + 1 = 0 \,]$, segnala «indefinito per ora» per ogni budget.

::: check chk:murec-partial
1. Sia $f$ indefinita ovunque. Dove sono definiti $\operatorname{proj}^2_1(x, f(x))$ e $\operatorname{Rec}(\operatorname{proj}^1_1, f')(x, y)$, dove $f'(x, z, w) \simeq f(w)$?
2. Usa la @prop:murec-inverse per stabilire se $50$ è un valore di $x \mapsto x^2 + 1$.
3. Perché nessun budget può distinguere «indefinito» da «richiede più chiamate»?
:::
