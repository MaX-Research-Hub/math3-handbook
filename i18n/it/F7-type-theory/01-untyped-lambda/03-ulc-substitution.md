---
title: Sostituzione
source: content/F7-type-theory/01-untyped-lambda/03-ulc-substitution.md
source_hash: "96ead81d"
translator: agent
reviewed_by: ""
---

La regola β sostituisce l'argomento di una funzione al suo legatore. Questa sezione definisce tale operazione, la sostituzione, per tutti i termini.

## Cattura

Prendi la funzione $\lambda x.\lambda y.x y$, che applica il suo primo argomento al secondo, e applicala alla variabile $y$. Il risultato dovrebbe essere la funzione che applica $y$ al suo argomento. Copiare semplicemente $y$ al posto di $x$ nel corpo $\lambda y.x y$ dà $\lambda y.y y$, che applica il proprio argomento a sé stesso. La $y$ che era libera nell'argomento ora è legata da $\lambda y$: è stata catturata. La $y$ legata del corpo è un nome locale, e possiamo rinominarla prima: $\lambda y.x y = \lambda y'.x y'$, e copiare in questo termine dà $\lambda y'.y y'$, la risposta corretta. La @fig:ulc-capture mostra i tre alberi. F2 ha incontrato lo stesso problema per una formula $\exists y\,(x < y)$ (@fig:fol-capture), e le sue regole usano $\varphi[t/x]$ solo quando $t$ è [[substitutable-term|sostituibile]] per $x$ in $\varphi$ (@def:fol-substitutable). Un calcolo delle funzioni non può rifiutare un passo β, quindi rinomina.

::: figure fig:ulc-capture {fig=f7-ulc-capture width=0.9}
Cattura nel passo $(\lambda x.\lambda y.x y)\,y \to {?}$. A sinistra: il corpo $\lambda y.x y$, in cui $y$ deve andare al posto di $x$. Al centro: copiando semplicemente si ottiene $\lambda y.y y$, e la nuova $y$ è legata da $\lambda y$. A destra: rinominando prima $\lambda y$ in $\lambda y'$ si ottiene $\lambda y'.y y'$, in cui $y$ resta libera.
:::

## La definizione

::: definition def:ulc-substitution (Sostituzione senza cattura)
Sia $x$ una variabile e $N$ un termine. Per ogni termine $M$ il termine $M[x := N]$ è definito per ricorsione sulla dimensione di $M$:

1. $x[x := N] = N$, e $y[x := N] = y$ per ogni variabile $y \neq x$;
2. $(P Q)[x := N] = P[x := N]\; Q[x := N]$;
3. $(\lambda y.P)[x := N] = \lambda y.P$ se $y = x$ oppure $x \notin \operatorname{FV}(P)$;
4. $(\lambda y.P)[x := N] = \lambda y.(P[x := N])$ se $y \neq x$, $x \in \operatorname{FV}(P)$ e $y \notin \operatorname{FV}(N)$;
5. $(\lambda y.P)[x := N] = \lambda z.(P[y := z][x := N])$ se $y \neq x$, $x \in \operatorname{FV}(P)$ e $y \in \operatorname{FV}(N)$, dove $z$ è il primo tra $y', y'', y''', \dots$ che non è $x$ e non appartiene a $\operatorname{FV}(P) \cup \operatorname{FV}(N)$.

Questa operazione è la **sostituzione senza cattura**.
:::

::: lean def:ulc-substitution
:::

La definizione segue Curry e Feys [@curry1958]. Il punto 3 si ferma a una $\lambda$ che lega $x$, quindi solo le occorrenze libere di $x$ vengono sostituite, come nel punto 3 della @def:fol-term-substitution. Il punto 5 è la rinomina. Nel punto 5 il termine $P[y := z]$ ha la stessa dimensione di $P$, poiché una variabile sostituisce una variabile, quindi la ricorsione avviene su termini di dimensione minore e termina. Il nuovo nome $z$ non è libero in $N$, quindi nessuna variabile libera di $N$ viene catturata, e non è libero in $P$, quindi nessuna variabile libera di $P$ viene catturata. Una scelta diversa di $z$ dà un risultato α-equivalente e, con la convenzione della @sec:ulc-terms, le variabili legate di $M$ possono essere scelte fuori da $\operatorname{FV}(N) \cup \{ x \}$, così che bastino i punti da 1 a 4.

La funzione `SubstNamed` del pacchetto è questa definizione, punto per punto, e registra ogni rinomina del punto 5.

```go file=examples/F7/ulc/subst.go region=named
// SubstNamed is the substitution M[x := N] on named terms, after Curry. When
// M is λy.P and the λy would capture a free y of N, it first renames y to z,
// the first name of y with one, two, three, ... primes that is not x and is
// free in neither P nor N. The renamings are written to the log, when the log
// is not nil.
func SubstNamed(m *Named, x string, n *Named, log *[]string) *Named {
    switch m.Kind {
    case Var:
        if m.Name == x {
            return n
        }
        return m
    case App:
        return NApp(SubstNamed(m.Fun, x, n, log), SubstNamed(m.Arg, x, n, log))
    }
    y := m.Name
    if y == x || !contains(FreeNames(m), x) {
        return m // x is not free in m, so nothing changes
    }
    if !contains(FreeNames(n), y) {
        return NLam(y, SubstNamed(m.Body, x, n, log))
    }
    z := y + "'"
    for contains(FreeNames(m.Body), z) || contains(FreeNames(n), z) || z == x {
        z += "'"
    }
    if log != nil {
        *log = append(*log, fmt.Sprintf("rename λ%s to λ%s", y, z))
    }
    body := SubstNamed(m.Body, y, NVar(z), log)
    return NLam(z, SubstNamed(body, x, n, log))
}

```

`ExampleSubstNamed` stampa cinque sostituzioni, ciascuna con l'elenco delle sue rinominazioni, che è vuoto quando il punto 5 non viene usato. Nel passo della @fig:ulc-capture rinomina una volta, e su un termine con due legatori che catturano entrambi rinomina due volte:

```text
(λy.xy)[x := y] = λy'.yy' [rename λy to λy']
(λy.λy'.xyy')[x := yy'] = λy''.λy'''.yy'y''y''' [rename λy to λy'' rename λy' to λy''']
(λy.yx)[x := z] = λy.yz []
(λx.yx)[x := z] = λx.yx []
(λz.xz)[x := y] = λz.yz []
```

Nella seconda riga il primo nuovo nome $y'$ è libero in $N = y y'$, quindi il punto 5 prende $y''$ per $\lambda y$. Per il $\lambda y'$ interno i candidati sono $y''$, $y'''$, e così via; $y''$ ora è libera nel corpo, quindi il punto 5 prende $y'''$. Le ultime tre righe non richiedono rinominazioni. Nella terza e nella quinta riga la variabile legata non è libera in $N$, e nella quarta riga $x$ è legata, quindi il punto 3 lascia il termine invariato.

## Il lemma di sostituzione

Due sostituzioni eseguite una dopo l'altra si possono scambiare, se la seconda viene spinta dentro la prima. Le dimostrazioni di confluenza più avanti si basano su questo lemma.

::: theorem thm:ulc-substitution-lemma (Lemma di sostituzione)
Siano $x \neq y$ variabili con $x \notin \operatorname{FV}(L)$. Allora per tutti i termini $M$ e $N$,
$$ M[x := N][y := L] = M[y := L][x := N[y := L]]. $$ {#eq:ulc-substitution-lemma}
:::

::: proof
Servono prima due fatti, ciascuno per induzione sulla dimensione di $M$. Se $x \notin \operatorname{FV}(M)$, allora $M[x := N] = M$. E se $M =_\alpha M'$, allora $M[x := N] =_\alpha M'[x := N]$, quindi la sostituzione è ben definita sui termini a meno di α (@exr:ulc-substitution-alpha).

Per il secondo fatto, entrambi i membri cambiano solo a meno di α quando $M$ viene sostituito da un termine α-equivalente. Quindi per la convenzione della @sec:ulc-terms possiamo prendere le variabili legate di $M$ diverse da $x$ e $y$ e non libere in $N$ o $L$. Per una tale variabile legata $z$, per $u$ uguale a $x$ o $y$, e per ogni termine $Q$ in cui $z$ non è libera,
$$ (\lambda z.P)[u := Q] = \lambda z.(P[u := Q]), $$ {#eq:ulc-under-lambda}
per il punto 4 della @def:ulc-substitution se $u \in \operatorname{FV}(P)$, e per il punto 3 e il primo fatto se $u \notin \operatorname{FV}(P)$. Quindi il punto 5 non serve mai per una $\lambda$ di $M$.

Ora procediamo per induzione sulla dimensione di $M$.

Se $M = x$, entrambi i membri sono $N[y := L]$. Se $M = y$, il membro di sinistra è $y[y := L] = L$, poiché $y \neq x$, e il membro di destra è $L[x := N[y := L]] = L$, per il primo fatto, poiché $x \notin \operatorname{FV}(L)$. Se $M$ è un'altra variabile $z$, entrambi i membri sono $z$. Se $M = P Q$, entrambi i membri si scompongono per il punto 2, e l'ipotesi induttiva per $P$ e per $Q$ dà il risultato. Se $M = \lambda z.P$, allora $z$ non è libera in $N$, $L$ o $N[y := L]$, quindi l'@eq:ulc-under-lambda porta dentro la $\lambda$ entrambe le sostituzioni di ciascun membro:
$$ (\lambda z.P)[x := N][y := L] = \lambda z.P[x := N][y := L] = \lambda z.P[y := L][x := N[y := L]], $$
per l'ipotesi induttiva su $P$ e il punto 3 della @def:ulc-alpha, e il membro di destra è $(\lambda z.P)[y := L][x := N[y := L]]$.
:::

::: lean thm:ulc-substitution-lemma
:::

La condizione $x \notin \operatorname{FV}(L)$ non si può togliere (@exr:ulc-substitution-lemma-fails). Il test `TestSubstitutionLemma` del pacchetto verifica l'@eq:ulc-substitution-lemma su tutti i termini $M$ di dimensione fino a $5$ con variabili libere tra $x$, $y$ e $z$, per tre scelte di $N$ e due di $L$.

::: check chk:ulc-substitution
1. Calcola $(\lambda z.x z)[x := z w]$.
2. Calcola $(x(\lambda x.x))[x := y]$.
3. Quale punto della @def:ulc-substitution si applica a $(\lambda y.y)[x := y]$, e qual è il risultato?
:::
