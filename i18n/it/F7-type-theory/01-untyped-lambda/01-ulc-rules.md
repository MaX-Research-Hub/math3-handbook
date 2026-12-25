---
title: Le funzioni come regole
source: content/F7-type-theory/01-untyped-lambda/01-ulc-rules.md
source_hash: "0ea79bfc"
translator: agent
reviewed_by: ""
---

F1 ha definito una funzione come un insieme di coppie, il suo grafo (@def:function). Nel lavoro quotidiano una funzione è più spesso una regola: «eleva al quadrato e aggiungi uno».

## La funzione e il suo valore

La matematica scrive $x^2 + 1$ sia per la funzione sia per il suo valore in $x$. La frase «$x^2 + 1$ è crescente» riguarda la funzione, mentre «$x^2 + 1$ è positivo» riguarda ogni valore. La notazione $x \mapsto x^2 + 1$ separa le due nozioni, e Church la scrisse come

$$ \lambda x.\, x^2 + 1 $$ {#eq:ulc-lambda}

in un articolo del 1932 sui fondamenti della logica [@church1932]. Il termine $\lambda x.M$ è la funzione il cui valore in $x$ è $M$, e la variabile $x$ è legata dalla $\lambda$, così come la $x$ di $\forall x$ è legata dal quantificatore (@sec:for-all-there-exists). L'applicazione di una funzione $F$ a un argomento $A$ si scrive $F A$, senza parentesi intorno ad $A$. Applicare @eq:ulc-lambda a $3$ dà il termine $(\lambda x.\, x^2 + 1)\, 3$, e la regola di computazione sostituisce $3$ a $x$ nel corpo:

$$ (\lambda x.\, x^2 + 1)\, 3 \;\to\; 3^2 + 1. $$

Questa sola regola, chiamata β, costituisce tutta la computazione del λ-calcolo. F4 l'ha usata in ogni capitolo: `fun x => x ^ 2 + 1` è la notazione di Lean per l'@eq:ulc-lambda, e `(fun x => x ^ 2 + 1) 3` si valuta in `10` (@sec:typ-functions).

## Funzioni di più argomenti

Una funzione di due argomenti, come $(x, y) \mapsto x - y$, non richiede una notazione nuova. Prendi il primo argomento e restituisci una funzione del secondo:

$$ \lambda x.\, \lambda y.\, x - y. $$

Applicata a $5$, dà $\lambda y.\, 5 - y$, la funzione che sottrae da $5$; applicata a $5$ e poi a $2$, dà $5 - 2$. L'applicazione $F\,5\,2$ si legge come $(F\,5)\,2$. Questo trucco si chiama currificazione, da Curry, che l'ha usata in tutto il suo lavoro sui combinatori [@curry1958]. Quindi le funzioni di un solo argomento bastano, e il λ-calcolo ne ha solo queste. Lean fa lo stesso. Il suo tipo `Nat → Nat → Nat` è `Nat → (Nat → Nat)`, e una funzione di due argomenti è una funzione che restituisce una funzione.

```lean
#check fun (x y : Nat) => x - y
#check (fun (x y : Nat) => x - y) 5
#reduce (fun (x y : Nat) => x - y) 5 2
```

```text
fun x y => x - y : Nat → Nat → Nat
(fun x y => x - y) 5 : Nat → Nat
3
```

## Regole e nient'altro

Il calcolo di Church va un passo oltre gli esempi precedenti: elimina i numeri, il $+$ e il $-$, e conserva solo variabili, applicazione e $\lambda$. Il calcolo puro non ha altri termini. Allora ogni termine è una funzione, e ogni termine può essere applicato a ogni termine, anche a sé stesso: $\lambda x.\, x x$ applica il proprio argomento a sé stesso. Senza tipi che dicano che cosa può essere applicato a che cosa, un termine può calcolare all'infinito, e la @sec:ulc-beta-eta dà l'esempio più breve. Il Capitolo 2 aggiunge i tipi, che vietano $x x$, e il resto di questo volume si costruisce su di essi fino alla teoria dei tipi di Lean. Il calcolo non tipato viene prima perché ogni calcolo tipato del volume ha i suoi termini e la sua regola β. I teoremi del calcolo non tipato sulla sostituzione e sulla riduzione valgono, con le stesse dimostrazioni, anche in tutti gli altri.

::: check chk:ulc-rules
1. Scrivi la funzione $x \mapsto 2x + 1$ in notazione λ, applicala a $4$ ed esegui il passo β.
2. Scrivi la funzione $(x, y, z) \mapsto x + y z$ come funzione di un argomento alla volta.
3. Che cos'è $(\lambda x.\, \lambda y.\, x - y)\, 5$ dopo un passo β, e quale funzione denota?
:::
