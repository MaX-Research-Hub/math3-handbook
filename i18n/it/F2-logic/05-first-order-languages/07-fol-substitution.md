---
title: Sostituzione
source: content/F2-logic/05-first-order-languages/07-fol-substitution.md
source_hash: "e7074ed4"
translator: agent
reviewed_by: ""
---

Da «ogni $x$ ha la proprietà $\varphi$» possiamo concludere che la possiede l'oggetto indicato da un termine $t$. Per enunciare questa regola, dobbiamo sostituire $t$ al posto di $x$ in $\varphi$. Nel Capitolo 1 abbiamo sostituito formule a variabili proposizionali, e non c'era nessun pericolo (@def:plf-substitution). Qui qualcosa può andare storto: una variabile di $t$ può cadere nell'ambito di un quantificatore e cambiare significato. Questa sezione definisce la sostituzione, individua la condizione che ne preserva il significato e dimostra il lemma di sostituzione sul quale si basano le regole del Capitolo 6.

## Sostituzione di un termine

::: definition def:fol-term-substitution (Sostituzione di un termine)
Sia $t$ un termine e $x$ una variabile. Per un termine $u$, il termine $u[t/x]$ è $u$ con ogni occorrenza di $x$ sostituita da $t$. Per una formula $\varphi$, la formula $\varphi[t/x]$ è definita per ricorsione su $\varphi$:

1. per una formula atomica, sostituisci $x$ con $t$ in ciascuno dei suoi termini, in modo che $R(u_1, \dots, u_n)[t/x] = R(u_1[t/x], \dots, u_n[t/x])$ e $(u_1 = u_2)[t/x] = (u_1[t/x] = u_2[t/x])$, e $\bot[t/x] = \bot$;
2. $(\neg \psi)[t/x] = \neg \psi[t/x]$ e $(\psi \circ \chi)[t/x] = (\psi[t/x] \circ \chi[t/x])$;
3. $(\forall y \, \psi)[t/x] = \forall y \, \psi$ quando $y = x$, e $(\forall y \, \psi)[t/x] = \forall y \, \psi[t/x]$ quando $y \neq x$; lo stesso per $\exists$.

Questa operazione è la **sostituzione** di $t$ per $x$.
:::

Quindi $\varphi[t/x]$ sostituisce esattamente le occorrenze libere di $x$: la clausola 3 si ferma a un quantificatore su $x$. Se $x \notin \operatorname{FV}(\varphi)$, allora $\varphi[t/x] = \varphi$, per induzione su $\varphi$. Quando scriviamo $\varphi(x)$ per una formula, scriviamo $\varphi(t)$ per $\varphi[t/x]$, come in F1, dove un predicato $P(x)$ dava l'enunciato $P(a)$.

Per esempio, sia $\varphi$ la formula $\exists y \, (x < y)$, che in un ordine afferma che $x$ non è l'elemento massimo. Allora $\varphi[S(z)/x]$ è $\exists y \, (S(z) < y)$, e afferma che $S(z)$ non è l'elemento massimo, come ci si aspetta. Ma $\varphi[y/x]$ è $\exists y \, (y < y)$, e questa afferma qualcos'altro: che qualche elemento è minore di sé stesso. La nuova $y$ è stata *catturata* dal quantificatore $\exists y$. La @fig:fol-capture mostra i due casi.

::: figure fig:fol-capture {fig=f2-fol-capture width=0.95}
Cattura. A sinistra: in $\exists y \, (x < y)$ la $x$ libera viene sostituita dal termine $y$, e la nuova $y$ cade sotto il quantificatore $\exists y$, che la lega; il risultato $\exists y \, (y < y)$ è falso in ogni ordine stretto. A destra: prima si rinomina la $y$ legata in una nuova variabile $z$, poi si sostituisce; il risultato $\exists z \, (y < z)$ afferma che $y$ non è l'elemento massimo, come volevamo.
:::

## Termini sostituibili

::: definition def:fol-substitutable (Termine sostituibile)
Un termine $t$ è **sostituibile** per $x$ in $\varphi$ quando vale questa condizione, per ricorsione su $\varphi$:

1. $\varphi$ è atomica; oppure
2. $\varphi$ è $\neg \psi$ oppure $(\psi \circ \chi)$, e $t$ è sostituibile per $x$ in $\psi$ e in $\chi$; oppure
3. $\varphi$ è $\forall y \, \psi$ oppure $\exists y \, \psi$, e vale una di queste: $x \notin \operatorname{FV}(\varphi)$, oppure $y \notin \operatorname{var}(t)$ e $t$ è sostituibile per $x$ in $\psi$.
:::

A parole, $t$ è sostituibile per $x$ in $\varphi$ quando nessuna occorrenza libera di $x$ in $\varphi$ si trova nell'ambito di un quantificatore $\forall y$ o $\exists y$ con $y$ variabile di $t$. In due casi non c'è mai pericolo. Un termine chiuso è sostituibile per ogni variabile in ogni formula, e lo stesso vale per una variabile che non compare in $\varphi$. Il termine $y$ non è sostituibile per $x$ in $\exists y \, (x < y)$, per la clausola 3.

Serve prima un lemma sui termini. Il valore di $u[t/x]$ è il valore di $u$ quando a $x$ si assegna il valore di $t$.

::: lemma lem:fol-term-substitution (Sostituzione nei termini)
Per ogni struttura $\mathfrak{A}$, assegnazione $s$ e termini $u$ e $t$:
$$
(u[t/x])^{\mathfrak{A}}[s] = u^{\mathfrak{A}}[s(x \mid t^{\mathfrak{A}}[s])] .
$$
:::

::: proof
Sia $b = t^{\mathfrak{A}}[s]$ e procediamo per induzione su $u$. Se $u = x$, entrambi i membri sono $b$. Se $u$ è un'altra variabile $y$, entrambi i membri sono $s(y)$. Se $u$ è un simbolo di costante $c$, entrambi i membri sono $c^{\mathfrak{A}}$. Se $u = f(u_1, \dots, u_n)$, allora $u[t/x] = f(u_1[t/x], \dots, u_n[t/x])$, e la tesi segue dall'ipotesi induttiva per ogni $u_i$ e dalla clausola 3 della @prop:fol-term-value.
:::

::: lean lem:fol-term-substitution
:::

::: theorem thm:fol-substitution (Lemma di sostituzione)
Sia $t$ sostituibile per $x$ in $\varphi$. Per ogni struttura $\mathfrak{A}$ e ogni assegnazione $s$,
$$
\mathfrak{A} \models \varphi[t/x][s] \quad \text{se e solo se} \quad \mathfrak{A} \models \varphi[s(x \mid t^{\mathfrak{A}}[s])] .
$$
:::

::: proof
Per induzione su $\varphi$, per tutte le assegnazioni $s$ contemporaneamente. Poniamo $b_s = t^{\mathfrak{A}}[s]$.

Se $\varphi$ è atomica, diciamo $R(u_1, \dots, u_n)$, allora $\varphi[t/x] = R(u_1[t/x], \dots, u_n[t/x])$. Per il @lem:fol-term-substitution il valore di $u_i[t/x]$ rispetto a $s$ è il valore di $u_i$ rispetto a $s(x \mid b_s)$, per ogni $i$. Quindi entrambi i membri affermano che la stessa ennupla appartiene a $R^{\mathfrak{A}}$. Le formule $u_1 = u_2$ e $\bot$ si trattano allo stesso modo. Per $\neg \psi$ e $(\psi \circ \chi)$, il termine $t$ è sostituibile per $x$ in $\psi$ e in $\chi$, e la tesi segue dall'ipotesi induttiva.

Sia $\varphi = \forall y \, \psi$. Ci sono due casi.

Caso 1: $x \notin \operatorname{FV}(\varphi)$. Allora $\varphi[t/x] = \varphi$. Le assegnazioni $s$ e $s(x \mid b_s)$ concordano su $\operatorname{FV}(\varphi)$, quindi entrambi i membri valgono o non valgono insieme per il @thm:fol-coincidence.

Caso 2: $x \in \operatorname{FV}(\varphi)$. Allora $y \neq x$, e poiché $t$ è sostituibile, $y \notin \operatorname{var}(t)$ e $t$ è sostituibile per $x$ in $\psi$. Ora $\varphi[t/x] = \forall y \, \psi[t/x]$, e per ogni $a \in A$:

- poiché $y \notin \operatorname{var}(t)$, le assegnazioni $s(y \mid a)$ e $s$ concordano su $\operatorname{var}(t)$, quindi $b_{s(y \mid a)} = b_s$ per il lemma di coincidenza per i termini;
- poiché $x \neq y$, $s(y \mid a)(x \mid b_s) = s(x \mid b_s)(y \mid a)$.

Quindi $\mathfrak{A} \models \varphi[t/x][s]$ vale quando, per ogni $a$, $\mathfrak{A} \models \psi[t/x][s(y \mid a)]$. Per l'ipotesi induttiva questo significa $\mathfrak{A} \models \psi[s(y \mid a)(x \mid b_{s(y \mid a)})]$, e per i due fatti precedenti significa $\mathfrak{A} \models \psi[s(x \mid b_s)(y \mid a)]$, per ogni $a$. Cioè $\mathfrak{A} \models \forall y \, \psi[s(x \mid b_s)]$. Il caso $\exists y \, \psi$ è analogo con «per un certo $a$».
:::

::: lean thm:fol-substitution
:::

La dimostrazione usa l'ipotesi in un punto: $b_{s(y \mid a)} = b_s$ richiede $y \notin \operatorname{var}(t)$. Nell'esempio della cattura, $t = y$, e il valore di $t$ cambia con $a$, ed è proprio lì che le cose vanno storte.

::: corollary cor:fol-instance (Istanze)
Se $t$ è sostituibile per $x$ in $\varphi$, allora $\forall x \, \varphi \to \varphi[t/x]$ e $\varphi[t/x] \to \exists x \, \varphi$ sono valide.
:::

::: proof
Sia $\mathfrak{A} \models \forall x \, \varphi[s]$. Allora $\mathfrak{A} \models \varphi[s(x \mid a)]$ per ogni $a$, in particolare per $a = t^{\mathfrak{A}}[s]$. Per il @thm:fol-substitution questo equivale a $\mathfrak{A} \models \varphi[t/x][s]$. Per la seconda formula, se $\mathfrak{A} \models \varphi[t/x][s]$, allora $\mathfrak{A} \models \varphi[s(x \mid t^{\mathfrak{A}}[s])]$, quindi $t^{\mathfrak{A}}[s]$ è un testimone per $\exists x \, \varphi$.
:::

Quindi $\forall x \, R(x) \to R(c)$ è valida. Senza l'ipotesi il corollario non vale: $\forall x \, \exists y \, (x < y) \to \exists y \, (y < y)$, il caso $t = y$ per $\varphi = \exists y \, (x < y)$, ha una premessa vera e una conclusione falsa in $(\mathbb{N}, <)$.

## Rinomina delle variabili legate

Il significato di una formula non dipende dai nomi delle sue variabili legate. Per sostituire $t$ per $x$ quando $t$ non è sostituibile, prima si rinomina.

::: proposition prop:fol-renaming (Rinomina di una variabile legata)
Sia $y$ una variabile che non compare in $\varphi$. Allora $\forall x \, \varphi$ è logicamente equivalente a $\forall y \, \varphi[y/x]$, e $\exists x \, \varphi$ è logicamente equivalente a $\exists y \, \varphi[y/x]$.
:::

::: proof
La variabile $y$ non compare in $\varphi$, quindi nessun quantificatore di $\varphi$ lega $y$, e $y$ è sostituibile per $x$ in $\varphi$. Per ogni $a$, il lemma di sostituzione dà $\mathfrak{A} \models \varphi[y/x][s(y \mid a)]$ se e solo se $\mathfrak{A} \models \varphi[s(y \mid a)(x \mid a)]$. Le assegnazioni $s(y \mid a)(x \mid a)$ e $s(x \mid a)$ concordano su $\operatorname{FV}(\varphi)$, poiché $y \notin \operatorname{FV}(\varphi)$. Quindi, per il @thm:fol-coincidence, $\mathfrak{A} \models \varphi[y/x][s(y \mid a)]$ vale esattamente quando $\mathfrak{A} \models \varphi[s(x \mid a)]$. Basta applicare «per ogni $a$» o «per un certo $a$» a entrambi i membri.
:::

La rinomina funziona anche all'interno di una formula, perché l'equivalenza logica si conserva quando una parte di una formula viene sostituita con una parte equivalente.

::: lemma lem:fol-replacement (Sostituzione di sottoformule)
Siano $\psi$ e $\psi'$ logicamente equivalenti, e sia $\varphi'$ il risultato della sostituzione di un'occorrenza della sottoformula $\psi$ in $\varphi$ con $\psi'$. Allora $\varphi$ e $\varphi'$ sono logicamente equivalenti.
:::

::: proof
Per induzione su $\varphi$, come nella @prop:plf-replacement. Se l'occorrenza è $\varphi$ stessa, la tesi è l'ipotesi. Altrimenti l'occorrenza si trova in una parte di $\varphi$, e l'ipotesi induttiva afferma che la parte e la sua sostituzione sono soddisfatte dalle stesse strutture e dalle stesse assegnazioni. Allora lo sono anche $\varphi$ e $\varphi'$, per la clausola della @def:fol-satisfaction relativa al connettivo o quantificatore esterno. Per un quantificatore l'ipotesi viene usata rispetto a ogni assegnazione $s(x \mid a)$, ed è per questo che l'equivalenza logica è definita con tutte le assegnazioni e non solo per gli enunciati.
:::

Con la @prop:fol-renaming e il @lem:fol-replacement, ogni formula è logicamente equivalente a una in cui nessuna variabile è sia libera sia legata, e ogni quantificatore lega una variabile diversa. Inoltre, dato un termine $t$, possiamo rinominare ogni variabile legata di $\varphi$ che compare in $t$ con una nuova variabile. Nel risultato, $t$ è sostituibile per ogni variabile.

## La sostituzione con un programma

Il programma sostituisce e rinomina in un solo passo. Di fronte a un quantificatore $\forall y$ o $\exists y$ il cui ambito contiene un'occorrenza libera di $x$, verifica se $y$ è una variabile di $t$; in tal caso rinomina $y$ in una nuova variabile $z$ prima di procedere.

::: algorithm alg:fol-substitute (Sostituzione con rinomina)
Ingresso: una formula $\varphi$, una variabile $x$, un termine $t$. Uscita: la formula $\varphi[t/x]$, calcolata dopo la rinomina di ogni variabile legata che catturerebbe una variabile di $t$.

1. se $\varphi$ è atomica, sostituisci $x$ con $t$ nei suoi termini
2. se $\varphi$ è $\neg \psi$ oppure $(\psi \circ \chi)$, sostituisci in $\psi$ e $\chi$
3. se $\varphi$ è $Q y \, \psi$ per un quantificatore $Q$, e $y = x$ oppure $x \notin \operatorname{FV}(\psi)$, restituisci $\varphi$
4. se $y \in \operatorname{var}(t)$, scegli una variabile $z$ che non sia in $\operatorname{var}(t)$, non compaia in $\psi$ e non sia $x$; poni $\psi \gets \psi[z/y]$ e $y \gets z$
5. restituisci $Q y \, \psi'$, dove $\psi'$ è il risultato dell'algoritmo applicato a $\psi$, $x$ e $t$
:::

```go file=examples/F2/fol/subst.go region=subst
switch {
case f.Kind == Atom || f.Kind == Eq || f.Kind == Bot:
    return SubstNaive(f, x, t)
case f.Kind == Not:
    return Neg(Subst(f.A, x, t))
case f.Kind.IsBinary():
    return Binary(f.Kind, Subst(f.A, x, t), Subst(f.B, x, t))
}
y, body := f.Var, f.A // f is ∀y body or ∃y body
if y == x || !body.IsFree(x) {
    return f // no free occurrence of x: nothing to replace
}
if slices.Contains(t.Vars(), y) { // y would capture a variable of t
    z := Fresh(append(append(t.Vars(), body.Vars()...), x))
    body = Subst(body, y, V(z)) // rename the bound variable y to z
    y = z
}
return &Formula{Kind: f.Kind, Var: y, A: Subst(body, x, t)}
```

Nel passo 4, $z$ non compare in $\psi$, quindi $\psi[z/y]$ è una rinomina come nella @prop:fol-renaming. Inoltre $z$ non è una variabile di $t$, quindi il nuovo quantificatore non può catturare $t$. Su $\exists y \, (x < y)$ con $t = y$, la funzione `Subst` restituisce $\exists z \, (y < z)$, mentre la funzione ingenua `SubstNaive`, che non rinomina mai, restituisce $\exists y \, (y < y)$.

::: check chk:fol-substitution
1. Calcola $(\forall x \, R(x, y) \wedge \exists y \, R(y, x))[f(x)/y]$ mediante la definizione. $f(x)$ è sostituibile per $y$ in questa formula?
2. $f(z)$ è sostituibile per $x$ in $\forall y \, (R(x, y) \to \exists z \, R(z, x))$?
3. Trova una formula $\varphi$ e un termine $t$ tali che $\exists x \, \varphi \to \varphi[t/x]$ non sia valida, benché $t$ sia sostituibile per $x$ in $\varphi$.
:::
