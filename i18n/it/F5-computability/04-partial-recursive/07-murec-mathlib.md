---
title: "Il modello di Mathlib"
source: content/F5-computability/04-partial-recursive/07-murec-mathlib.md
source_hash: "af00cfa5"
translator: agent
reviewed_by: ""
---

Mathlib, la biblioteca di matematica per l'assistente di dimostrazione Lean [@mathlib2026], fonda la calcolabilità sulle funzioni ricorsive parziali, non sulle macchine. Questa sezione mette a confronto le sue definizioni con quelle del capitolo. I nomi qui sotto sono stati verificati con `#check` rispetto al Mathlib del volume.

## Valori parziali

Una funzione parziale ha bisogno di un modo per dire che un valore può mancare. Mathlib usa il tipo `Part α`: un elemento è una proposizione `Dom`, che afferma che il valore esiste, insieme al valore dato una dimostrazione di `Dom`. Una funzione parziale `ℕ →. ℕ` è una funzione `ℕ → Part ℕ`, e `x ∈ f n` dice che `f n` è definita con valore `x`. Questo è l'$f(n) \downarrow$ e $f(n) = x$ del Capitolo 1. La proposizione `Dom` non deve essere decidibile, e per una funzione di ricerca non lo è: è questo il punto di una funzione parziale.

La ricerca è `Nat.rfind : (ℕ →. Bool) → Part ℕ`. Il suo valore è il minimo `n` tale che `true ∈ p n`, con `p m` definita e uguale a `false` per ogni `m < n`, cioè la @def:murec-minimization per il predicato `p`. Le due metà della definizione sono i teoremi `Nat.rfind_spec`, il valore supera il test, e `Nat.rfind_min`, nessun numero più piccolo lo supera.

## La classe

`Nat.Partrec : (ℕ →. ℕ) → Prop` è la classe delle funzioni ricorsive parziali di un argomento. Più argomenti vengono raggruppati in uno tramite l'accoppiamento `Nat.pair`, come nel Capitolo 3. Le sue otto regole sono:

- `zero`, `succ`, e `left` e `right`, le due metà di una coppia, `(Nat.unpair n).1` e `(Nat.unpair n).2`;
- `pair`: da `f` e `g`, la funzione `n ↦ Nat.pair (f n) (g n)`;
- `comp`: da `f` e `g`, la funzione `n ↦ f (g n)`;
- `prec`: ricorsione primitiva sulla seconda metà di una coppia, con il passo applicato a `Nat.pair a (Nat.pair y h)`;
- `rfind`: la ricerca `Nat.rfind` per il primo zero di `f (Nat.pair a n)`.

Quindi le proiezioni si costruiscono con `left` e `right`, e la composizione con più funzioni si costruisce con `pair`. La classe è quella della @def:murec-partial-recursive, letta attraverso l'accoppiamento. `Nat.Partrec'` lavora su vettori di $k$ argomenti, con regole vicine a quelle di questo capitolo: ogni funzione ricorsiva primitiva, composizione e ricerca su una funzione totale, con la variabile di ricerca al primo posto. Non ha una regola di ricorsione primitiva per funzioni parziali, e `Nat.Partrec'.part_iff` dimostra che essa dà le stesse funzioni di `Partrec`, la versione per tipi qualsiasi con una codifica in $\mathbb{N}$. Le funzioni totali hanno `Computable f`, che dice che `f`, vista come funzione parziale, è `Partrec`, e `Primrec` è la classe delle funzioni ricorsive primitive del Capitolo 3.

## I codici come linguaggio di programmazione

Il tipo `Nat.Partrec.Code` trasforma i termini in dati. I suoi costruttori sono le regole di sopra: `zero`, `succ`, `left`, `right`, `pair`, `comp`, `prec` e `rfind'`, una ricerca che parte da un numero dato. La funzione `Code.eval : Code → ℕ →. ℕ` dà il significato di un codice, e `Code.exists_code` dice che `Nat.Partrec f` vale esattamente quando `f = Code.eval c` per un qualche codice `c`. Quindi `Code` è un linguaggio di programmazione per le funzioni ricorsive parziali, con `eval` come interprete. La funzione `Code.encodeCode` numera i codici, come la @prop:rgm-numbering numera i programmi a registri.

La @fig:murec-code-tree rappresenta il codice `prec Code.id (comp succ (comp right right))`, dove `Code.id = pair left right`. Sull'ingresso `Nat.pair a n` parte da `a` e aggiunge $1$ in ciascuno di $n$ passi, quindi calcola $a + n$. Il suo numero secondo `encodeCode` è $1\,215\,777\,621$.

::: figure fig:murec-code-tree {fig=f5-murec-code-tree width=1.0}
Il codice `prec Code.id (comp succ (comp right right))` di `Nat.Partrec.Code` come albero. La base `Code.id = pair left right` viene applicata ad `a` e lo restituisce. Il passo legge la metà destra della metà destra di `Nat.pair a (Nat.pair y h)`, che è `h`, e aggiunge $1$. Su `Nat.pair 3 4` = $19$ dà $7$. Accanto a ogni nodo c'è il suo numero secondo `encodeCode`: $1$, $2$, $3$, $48$, $66$, $17\,434$ e $1\,215\,777\,621$ alla radice.
:::

La funzione `Code.evaln : ℕ → Code → ℕ → Option ℕ` è il valutatore con un budget dell'@alg:murec-eval. `evaln k c n` è `some x` quando l'esecuzione di `c` su `n` termina entro il budget `k`, e `none` altrimenti; il budget di Mathlib limita anche gli argomenti delle chiamate, che devono restare minori di `k`. I teoremi `evaln_sound` e `evaln_complete` dicono che `x ∈ eval c n` esattamente quando `evaln k c n = some x` per un qualche `k`, e `evaln_mono` che un budget maggiore mantiene la risposta. Per il codice della @fig:murec-code-tree su `Nat.pair 3 4`, il budget $1\,000$ dà `none` e $2\,000$ dà `some 7`: il passo viene chiamato su `Nat.pair 3 (Nat.pair 3 6)` = $1\,524$, e il budget deve superarlo.

## Come le dimostrazioni seguono il capitolo

Il teorema `Code.primrec_evaln` dice che `evaln` è ricorsiva primitiva, come funzione del budget, del codice e dell'ingresso. Questo è il ruolo del @thm:murec-step-primitive e del predicato $T$: un'esecuzione limitata è ricorsiva primitiva, e una ricerca illimitata sul budget dà ogni funzione ricorsiva parziale. La dimostrazione di Mathlib che l'interprete è a sua volta ricorsivo parziale, il teorema `Code.eval_part`, passa per `evaln` in questo modo, e quindi è una funzione universale nel senso del Capitolo 6.

L'altra direzione, dai termini alle macchine, è `Turing.PartrecToTM2.tr_eval`. Esso compila un codice in una macchina con più stack e dimostra che la macchina si ferma con il valore di `eval` esattamente quando il codice è definito. I suoi codici sono quelli di `Turing.ToPartrec.Code`, una variante basata su liste di numeri anziché su coppie, quindi è l'analogo del @thm:murec-recursive-computable per un linguaggio leggermente diverso, non per `Nat.Partrec.Code` stesso.

::: check chk:murec-mathlib
1. Quanto vale `Code.eval Code.id (Nat.pair 5 2)`?
2. Quale regola di `Nat.Partrec` sostituisce la composizione $g \circ (f_1, f_2)$ di questo capitolo, e come?
3. Perché `evaln 20` dà `none` sul codice della @fig:murec-code-tree in `Nat.pair 3 4`, benché il valore sia definito?
:::
