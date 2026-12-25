---
title: "I cammini formano un gruppoide"
source: content/F7-type-theory/11-identity-types/03-idty-groupoid.md
source_hash: "e2cc8f23"
translator: agent
reviewed_by: ""
---

L'uguaglianza è simmetrica e transitiva, e in Lean questi sono i teoremi `Eq.symm` e `Eq.trans`. Per il tipo identità sono operazioni sui cammini, e le loro leggi valgono a meno di cammini di livello superiore. Ognuna si dimostra per induzione sui cammini, e ogni dimostrazione è un termine che il kernel verifica.

::: proposition prop:idty-symm (Simmetria)
Esiste un termine $\mathrm{sym} : \Pi x\,y{:}A.\,\mathrm{Id}_A(x, y) \to \mathrm{Id}_A(y, x)$ tale che $\mathrm{sym}(\mathrm{refl}_x) \equiv \mathrm{refl}_x$.
:::

::: proof
Per induzione sui cammini con motivo $C\,x\,y\,p = \mathrm{Id}_A(y, x)$. Il caso $C\,x\,x\,\mathrm{refl}_x = \mathrm{Id}_A(x, x)$ ha il termine $\mathrm{refl}_x$. Quindi $\mathrm{sym}(p) = \mathrm{J}_C(\lambda x.\,\mathrm{refl}_x, x, y, p)$, e la regola di calcolo di J dà $\mathrm{sym}(\mathrm{refl}_x) \equiv \mathrm{refl}_x$. ∎
:::

::: lean prop:idty-symm
:::

Qui e nel seguito omettiamo gli estremi quando si possono leggere dal cammino, e scriviamo $\mathrm{sym}(p)$ per $\mathrm{sym}\,x\,y\,p$.

::: proposition prop:idty-trans (Transitività)
Esiste un termine $\mathrm{trans} : \Pi x\,y\,z{:}A.\,\mathrm{Id}_A(x, y) \to \mathrm{Id}_A(y, z) \to \mathrm{Id}_A(x, z)$ tale che $\mathrm{trans}(p, \mathrm{refl}_y) \equiv p$ per ogni $p : \mathrm{Id}_A(x, y)$.
:::

::: proof
Fissiamo $x$ e $p : \mathrm{Id}_A(x, y)$ e usiamo l'induzione sui cammini con base sul secondo cammino $q$, con punto base $y$ e motivo $C\,w\,q = \mathrm{Id}_A(x, w)$. Il caso $C\,y\,\mathrm{refl}_y = \mathrm{Id}_A(x, y)$ ha il termine $p$. Quindi $\mathrm{trans}(p, q)$ è $\mathrm{Id.rec}$ applicato a $p$ e $q$, e la regola di calcolo dà $\mathrm{trans}(p, \mathrm{refl}_y) \equiv p$. ∎
:::

::: lean prop:idty-trans
:::

La definizione sceglie un'induzione su $q$. Un'induzione su $p$ darebbe un secondo termine con $\mathrm{trans}(\mathrm{refl}_x, q) \equiv q$, e un'induzione su entrambi ne darebbe un terzo che si riduce solo quando entrambi i cammini sono $\mathrm{refl}$. I tre sono uguali a meno di un cammino, per induzione sui cammini, ma non a meno di $\equiv$. Con la nostra scelta, $\mathrm{trans}(\mathrm{refl}_x, q)$ resta bloccato quando $q$ è una variabile, e il kernel non accetta $\mathrm{refl}$ come dimostrazione di $\mathrm{Id}(\mathrm{trans}(\mathrm{refl}_x, q), q)$. A quell'equazione serve una dimostrazione propria.

::: theorem thm:idty-groupoid (Le leggi del gruppoide)
Per tutti $p : \mathrm{Id}_A(w, x)$, $q : \mathrm{Id}_A(x, y)$ e $r : \mathrm{Id}_A(y, z)$ esistono cammini, ognuno dei quali è un termine del tipo identità di un tipo identità:

1. $\mathrm{trans}(p, \mathrm{refl}_x) = p$ e $\mathrm{trans}(\mathrm{refl}_w, p) = p$;
2. $\mathrm{trans}(p, \mathrm{sym}(p)) = \mathrm{refl}_w$ e $\mathrm{trans}(\mathrm{sym}(p), p) = \mathrm{refl}_x$;
3. $\mathrm{sym}(\mathrm{sym}(p)) = p$;
4. $\mathrm{trans}(p, \mathrm{trans}(q, r)) = \mathrm{trans}(\mathrm{trans}(p, q), r)$.

Qui $u = v$ per due cammini $u, v : \mathrm{Id}_A(a, b)$ sta per il tipo $\mathrm{Id}_{\mathrm{Id}_A(a, b)}(u, v)$.
:::

::: proof
La prima equazione della legge 1 vale per $\equiv$ (@prop:idty-trans), quindi $\mathrm{refl}_p$ la dimostra. Ogni altra equazione si dimostra per induzione sui cammini su un cammino, fissati gli altri, e in ogni caso le regole di calcolo riducono il caso base a $\mathrm{refl}$ di un cammino.

Per $\mathrm{trans}(\mathrm{refl}_w, p) = p$, usiamo l'induzione con base su $p$ con punto base $w$ e motivo $C\,v\,s = \mathrm{Id}(\mathrm{trans}(\mathrm{refl}_w, s), s)$. Nel caso base $\mathrm{trans}(\mathrm{refl}_w, \mathrm{refl}_w) \equiv \mathrm{refl}_w$, quindi $C\,w\,\mathrm{refl}_w \equiv \mathrm{Id}(\mathrm{refl}_w, \mathrm{refl}_w)$, che ha il termine $\mathrm{refl}_{\mathrm{refl}_w}$.

Per le leggi del punto 2 usiamo l'induzione su $p$ con l'enunciato della legge per $p$ come motivo. Nel caso base $\mathrm{sym}(\mathrm{refl}_w) \equiv \mathrm{refl}_w$ e $\mathrm{trans}(\mathrm{refl}_w, \mathrm{refl}_w) \equiv \mathrm{refl}_w$, quindi entrambi i membri sono $\mathrm{refl}_w$. La legge 3 è identica: $\mathrm{sym}(\mathrm{sym}(\mathrm{refl}_w)) \equiv \mathrm{refl}_w$.

Per la legge 4, fissiamo $p$ e $q$ e usiamo l'induzione con base su $r$ con punto base $y$. Nel caso base, il membro di sinistra è $\mathrm{trans}(p, \mathrm{trans}(q, \mathrm{refl}_y)) \equiv \mathrm{trans}(p, q)$, e il membro di destra è $\mathrm{trans}(\mathrm{trans}(p, q), \mathrm{refl}_y) \equiv \mathrm{trans}(p, q)$. Quindi $\mathrm{refl}_{\mathrm{trans}(p, q)}$ lo dimostra. ∎
:::

::: lean thm:idty-groupoid
:::

Le leggi sono quelle di un gruppoide, una categoria in cui ogni freccia ha un inverso. I punti di $A$ sono gli oggetti, i cammini sono le frecce, $\mathrm{trans}$ è la composizione, $\mathrm{refl}$ è l'identità e $\mathrm{sym}$ è l'inverso. La @fig:idty-groupoid li disegna. Ma le leggi valgono a meno di cammini, non come equazioni di termini, e questi cammini a loro volta soddisfano leggi a meno di cammini del livello successivo. I cammini tra cammini, e i cammini tra questi, formano una torre senza cima. La struttura è un gruppoide superiore, un ∞-gruppoide. Lumsdaine, e in modo indipendente van den Berg e Garner, dimostrarono che ogni tipo della teoria dei tipi di Martin-Löf ha una struttura di questo genere [@lumsdaine2010; @vandenberg2011].

::: figure fig:idty-groupoid {fig=f7-idty-groupoid width=1.0}
Le leggi del gruppoide come figure di cammini. A sinistra: $p$ da $w$ a $x$ e $q$ da $x$ a $y$ danno $\mathrm{trans}(p, q)$ da $w$ a $y$. Al centro: $p$ e $\mathrm{sym}(p)$ vanno e vengono, e la loro composizione è un cappio in $w$ unito a $\mathrm{refl}_w$ da un cammino tra cammini. A destra: tre cammini $p$, $q$, $r$ in fila, e il cammino di associatività tra i due modi di comporli.
:::

Una funzione agisce sui cammini. Per $f : A \to B$, applichiamo J al motivo $\mathrm{Id}_B(f\,x, f\,y)$.

::: proposition prop:idty-ap (Le funzioni agiscono sui cammini)
Per $f : A \to B$ esiste un termine $\mathrm{ap}_f : \Pi x\,y{:}A.\,\mathrm{Id}_A(x, y) \to \mathrm{Id}_B(f\,x, f\,y)$ tale che $\mathrm{ap}_f(\mathrm{refl}_x) \equiv \mathrm{refl}_{f\,x}$. Per $p : \mathrm{Id}_A(x, y)$ e $q : \mathrm{Id}_A(y, z)$ esistono i cammini $\mathrm{ap}_f(\mathrm{trans}(p, q)) = \mathrm{trans}(\mathrm{ap}_f(p), \mathrm{ap}_f(q))$ e $\mathrm{ap}_f(\mathrm{sym}(p)) = \mathrm{sym}(\mathrm{ap}_f(p))$.
:::

::: proof
Il termine è $\mathrm{J}$ con motivo $\mathrm{Id}_B(f\,x, f\,y)$ e caso base $\mathrm{refl}_{f\,x}$. Per il primo cammino, fissiamo $p$ e usiamo l'induzione con base su $q$: nel caso base entrambi i membri si riducono ad $\mathrm{ap}_f(p)$, poiché $\mathrm{trans}(p, \mathrm{refl}_y) \equiv p$ e $\mathrm{ap}_f(\mathrm{refl}_y) \equiv \mathrm{refl}_{f\,y}$. Per il secondo, usiamo l'induzione su $p$: entrambi i membri si riducono a $\mathrm{refl}_{f\,x}$. ∎
:::

::: lean prop:idty-ap
:::

Quindi $f$ è un funtore tra i gruppoidi, e il nome di Lean per $\mathrm{ap}_f$ è `congrArg f`. L'ultima operazione sposta un termine lungo un cammino, dalla fibra su un punto di una famiglia alla fibra sull'altro.

::: definition def:idty-transport (Trasporto)
Sia $P : A \to \mathrm{Type}$ una famiglia. Il **trasporto lungo un cammino** è il termine
$$ \mathrm{transport}^P : \Pi x\,y{:}A.\,\mathrm{Id}_A(x, y) \to P\,x \to P\,y, $$
definito per un fissato $u : P\,x$ per induzione sui cammini con base, con motivo $\lambda y\,p.\,P\,y$ e caso base $u$. Scriviamo $\mathrm{transport}^P(p, u)$.
:::

::: lean def:idty-transport
:::

::: proposition prop:idty-transport (Leggi del trasporto)
Per $u : P\,x$, $p : \mathrm{Id}_A(x, y)$ e $q : \mathrm{Id}_A(y, z)$:

1. $\mathrm{transport}^P(\mathrm{refl}_x, u) \equiv u$;
2. esiste un cammino $\mathrm{transport}^P(\mathrm{trans}(p, q), u) = \mathrm{transport}^P(q, \mathrm{transport}^P(p, u))$;
3. esistono i cammini
   $$ \begin{aligned} \mathrm{transport}^P(\mathrm{sym}(p), \mathrm{transport}^P(p, u)) &= u, \\ \mathrm{transport}^P(p, \mathrm{transport}^P(\mathrm{sym}(p), v)) &= v \end{aligned} $$
   per $v : P\,y$, quindi $\mathrm{transport}^P(p, {-})$ ha un inverso a meno di cammini.
:::

::: proof
La parte 1 è la regola di calcolo. Per la parte 2, fissiamo $p$ e usiamo l'induzione con base su $q$; nel caso base entrambi i membri si riducono ad $\mathrm{transport}^P(p, u)$. Per ogni cammino della parte 3, usiamo l'induzione su $p$ con $u$ o $v$ nel motivo; nel caso base entrambi i membri si riducono a $u$ o a $v$. ∎
:::

::: lean prop:idty-transport
:::

La @fig:idty-transport disegna una famiglia su $A$ come una colonna di fibre. Il punto $u$ nella fibra su $x$ si muove lungo $p$ alla fibra su $y$. Il trasporto è la regola di Leibniz, secondo cui cose uguali si possono sostituire l'una all'altra, vista come funzione: una dimostrazione che $x$ ha la proprietà $P$ diventa una dimostrazione che ce l'ha $y$.

::: figure fig:idty-transport {fig=f7-idty-transport width=1.0}
Trasporto in una famiglia. In basso, il tipo base $A$ con un cammino $p$ da $x$ a $y$. In alto, la famiglia $P$, con la fibra $P\,x$ su $x$ e la fibra $P\,y$ su $y$. Il punto $u$ di $P\,x$ si muove lungo il sollevamento di $p$ al punto $\mathrm{transport}^P(p, u)$ di $P\,y$.
:::

## Le leggi nel kernel

Le operazioni e le leggi sono termini, quindi il kernel del Capitolo 9 le verifica. Il pacchetto `examples/F7/idty` le contiene nella notazione del kernel.

::: algorithm alg:idty-paths (Le operazioni del gruppoide come termini verificati) {lean="none: the kernel of Chapter 9 has no inductive declarations, so the terms cannot be checked by it"}
Ingressi: l'ambiente dell'@alg:idty-j. Uscita: le definizioni `sym`, `trans`, `ap` e `transport`, e una dimostrazione verificata di ogni legge del @thm:idty-groupoid e del primo cammino della @prop:idty-ap.

1. Definisci ogni operazione con un uso di `Id.rec.{1}`, con il motivo e il caso base della dimostrazione vista prima, e verifica il corpo rispetto al tipo.
2. Per ogni legge, scrivi l'enunciato come tipo e la dimostrazione come termine: `Id.refl` del cammino per la prima legge, e `Id.rec.{1}` con il motivo della dimostrazione per le altre.
3. Verifica ogni dimostrazione rispetto al suo enunciato, e stampa le conversioni della verifica.
:::

Il comando `idty -laws` esegue l'algoritmo e stampa ogni conversione di ogni verifica per esteso. Una dimostrazione per `Id.rec` richiede due conversioni. Nella prima, il caso base della dimostrazione, il cui tipo è `Id (Id α x x) (Id.refl α x) (Id.refl α x)` o simile, deve combaciare con il motivo nel punto base. Nella seconda, due passi β fanno combaciare il motivo con l'enunciato nell'estremo. Il test `Example_laws` del pacchetto stampa i passi della prima conversione di ogni legge:

```text
trans_refl true: δ trans, β, β, β, β, β, β, ι Id.rec
refl_trans true: β, β, δ trans, β, β, β, β, β, β, ι Id.rec
trans_sym  true: β, β, δ trans, β, β, β, β, β, β, δ sym, β, β, β, β, ι Id.rec, ι Id.rec
sym_trans  true: β, β, δ trans, β, β, β, β, β, β, ι Id.rec, δ sym, β, β, β, β, ι Id.rec
sym_sym    true: β, β, δ sym, β, β, β, β, δ sym, β, β, β, β, ι Id.rec, ι Id.rec
assoc      true: β, β, δ trans, β, β, β, β, β, β, ι Id.rec, δ trans, β, β, β, β, β, β, δ trans, β, β, β, β, β, β, ι Id.rec, δ trans, β, β, β, β, β, β
ap_trans   true: β, β, δ trans, β, β, β, β, β, β, ι Id.rec, δ ap, β, β, β, β, β, β, δ trans, β, β, β, β, β, β, δ ap, β, β, β, β, β, β, ι Id.rec, ι Id.rec, δ ap, β, β, β, β, β, β
```

Leggi la riga di `trans_sym`. Due passi β applicano il motivo al punto base e a `Id.refl α x`. Il kernel poi espande `trans` e gli dà i suoi sei argomenti. Il passo ι di `trans` attende la sua premessa principale, `sym α x x (Id.refl α x)`, quindi il kernel espande `sym`, e un passo ι lo riduce a `Id.refl α x`. A questo punto parte il passo ι di `trans`. I due membri sono ora lo stesso termine. Per `refl_trans` il kernel rifiuta anche la dimostrazione più breve `Id.refl`, con la risposta `Id (Id α x y) p p ≢ Id (Id α x y) (trans α x x y (Id.refl α x) p) p` sotto i legatori, come osserva la nota dopo la @prop:idty-trans.

## Il trasporto in Lean

In Lean il trasporto ha tre nomi. `cast : α = β → α → β` è il trasporto nella famiglia dei tipi stessi, $P\,X = X$, e `Eq.mpr : α = β → β → α` è lo stesso lungo il cammino letto al contrario. Entrambi sono applicazioni di `Eq.rec`. Per una famiglia `P` e `h : a = b`, il termine `h ▸ u` è il trasporto di `u : P a` lungo `h`. Lean stampa

```text
@cast : {α β : Sort u_1} → α = β → α → β
@Eq.mpr : {α β : Sort u_1} → α = β → β → α
```

e la prima legge della @prop:idty-transport vale per `rfl` per entrambi.

Il trasporto spiega anche `HEq`, l'uguaglianza eterogenea di Lean. Per `a : α` e `b : β` il tipo `a = b` è ben formato solo se $\alpha \equiv \beta$, ma `HEq a b` lo è, con tipo `@HEq : {α : Sort u_1} → α → {β : Sort u_1} → β → Prop`. Il suo unico costruttore è `HEq.refl a : HEq a a`. Per `e : α = β`, il teorema `cast_eq_iff_heq` rende equivalenti `cast e a = b` e `HEq a b`, e `heq_iff_eq` rende equivalenti `HEq a b` e `a = b` quando i tipi coincidono. Lean 4.36.0 stampa `HEq a b` come `a ≍ b`. In una teoria dei tipi con cammini si scrive la stessa cosa come un cammino sopra un cammino: un cammino da `transport h a` a `b` nella fibra sull'estremo.

::: check chk:idty-groupoid
1. Con $\mathrm{trans}$ definito per induzione sul secondo cammino, quale tra $\mathrm{trans}(p, \mathrm{refl})$ e $\mathrm{trans}(\mathrm{refl}, p)$ si riduce a $p$ per una variabile $p$?
2. Quanto vale $\mathrm{transport}^P(p, u)$ quando $P$ è la famiglia costante $\lambda x.\,B$, a meno di un cammino?
:::
