---
title: Indici di de Bruijn
source: content/F7-type-theory/01-untyped-lambda/04-ulc-de-bruijn.md
source_hash: "0f19c458"
translator: agent
reviewed_by: ""
---

I nomi delle variabili legate sono la causa di tutto il lavoro delle ultime due sezioni: l'α-equivalenza, la rinominazione e la convenzione che nasconde entrambe. De Bruijn ha eliminato i nomi. Una variabile legata si scrive come un numero che indica quale $\lambda$ la lega. Allora i termini α-equivalenti sono identici e la sostituzione non richiede rinominazioni.

## Indici

Nell'albero di un termine, il cammino da un'occorrenza legata verso l'alto fino alla sua $\lambda$ attraversa altri nodi $\lambda$. Il loro numero determina il legatore: $0$ per la $\lambda$ più vicina sopra l'occorrenza, $1$ per quella successiva, e così via.

::: definition def:ulc-de-bruijn (Indice di De Bruijn)
I termini con indici sono definiti da queste regole: ogni numero naturale $i$ è un termine, ogni variabile $x$ è un termine, e se $M$ e $N$ sono termini, allora $\lambda.M$ e $M N$ sono termini. La traduzione $\ulcorner M \urcorner_\Gamma$ di un termine con nomi $M$ rispetto a una lista $\Gamma = x_{n-1}, \dots, x_1, x_0$ di nomi, con $x_0$ l'ultimo, è definita per induzione su $M$:

1. $\ulcorner x \urcorner_\Gamma = i$ se $x = x_i$ e $x \neq x_k$ per ogni $k < i$, e $\ulcorner x \urcorner_\Gamma = x$ se $x$ non è in $\Gamma$;
2. $\ulcorner M N \urcorner_\Gamma = \ulcorner M \urcorner_\Gamma\, \ulcorner N \urcorner_\Gamma$;
3. $\ulcorner \lambda x.M \urcorner_\Gamma = \lambda.\ulcorner M \urcorner_{\Gamma, x}$.

La traduzione di $M$ è $\ulcorner M \urcorner = \ulcorner M \urcorner_{\varnothing}$, con la lista vuota. Il numero che sostituisce un'occorrenza legata è il suo **indice di De Bruijn**: il numero di nodi $\lambda$ strettamente tra l'occorrenza e il suo legatore.
:::

::: lean def:ulc-de-bruijn
:::

La lista $\Gamma$ contiene i nomi dei nodi $\lambda$ sopra la posizione corrente, con quello più vicino alla fine. Una variabile libera mantiene il suo nome. Gli indici partono da $0$, come gli indici di Lean. De Bruijn stesso partiva da $1$ [@debruijn1972]. Per esempio,
$$ \ulcorner \lambda x.x(\lambda y.y x)z \urcorner = \lambda.0\,(\lambda.0\,1)\,z. $$
Il primo $x$ sta sotto una $\lambda$, la sua, quindi prende $0$; il secondo $x$ sta sotto $\lambda y$ e poi sotto $\lambda x$, quindi prende $1$. La @fig:ulc-de-bruijn mostra questo termine e uno α-equivalente, con la stessa traduzione. Altri esempi, come li stampa il pacchetto:

```text
S = λx.λy.λz.xz(yz)   λ.λ.λ.2 0 (1 0)
K = λx.λy.x           λ.λ.1
Ω = (λx.xx)(λx.xx)    (λ.0 0) (λ.0 0)
λf.λx.f(fx)           λ.λ.1 (1 0)
λx.x(λy.xy)y          λ.0 (λ.1 0) y
```

::: figure fig:ulc-de-bruijn {fig=f7-ulc-de-bruijn width=1.0}
A sinistra e a destra, gli alberi di $\lambda x.x(\lambda y.y x)z$ e $\lambda u.u(\lambda v.v u)z$, con le loro legami. Al centro, l'albero di entrambi con indici di De Bruijn: ogni occorrenza legata contiene il numero di nodi $\lambda$ tra essa e il suo legatore, e la $z$ libera mantiene il suo nome. Entrambi i termini si traducono in $\lambda.0\,(\lambda.0\,1)\,z$.
:::

## Spostamento e sostituzione sugli indici

Un indice conta i nodi $\lambda$, quindi cambia quando un termine si sposta sotto una $\lambda$. Se $N$ viene posto sotto una $\lambda$ in più, ogni indice di $N$ che punta fuori da $N$ deve aumentare di $1$, mentre gli indici che puntano a una $\lambda$ interna a $N$ devono restare invariati. Lo spostamento fa questo.

::: definition def:ulc-shift (Spostamento e sostituzione sugli indici)
Per interi $d$ e $c \ge 0$, lo spostamento $\mathrm{shift}^d_c(M)$ aggiunge $d$ a ogni indice di $M$ che è almeno $c$:
$$ \mathrm{shift}^d_c(i) = \begin{cases} i + d & \text{se } i \ge c, \\ i & \text{se } i < c, \end{cases} \qquad \mathrm{shift}^d_c(x) = x, $$
$$ \mathrm{shift}^d_c(\lambda.M) = \lambda.\mathrm{shift}^d_{c+1}(M), \qquad \mathrm{shift}^d_c(M N) = \mathrm{shift}^d_c(M)\, \mathrm{shift}^d_c(N). $$
La sostituzione $M[j := N]$ di $N$ all'indice $j$ è
$$ i[j := N] = \begin{cases} N & \text{se } i = j, \\ i & \text{se } i \neq j, \end{cases} \qquad x[j := N] = x, $$
$$ (\lambda.M)[j := N] = \lambda.(M[j + 1 := \mathrm{shift}^1_0(N)]), \qquad (M P)[j := N] = M[j := N]\; P[j := N]. $$
Il passo β sugli indici è
$$ (\lambda.M)\, N \;\to\; \mathrm{shift}^{-1}_0\big(M[0 := \mathrm{shift}^1_0(N)]\big). $$ {#eq:ulc-beta-indices}
:::

::: lean def:ulc-shift
:::

Sotto una $\lambda$ la soglia aumenta di $1$, perché gli indici minori di essa ora puntano a legatori interni al termine. Nella sostituzione, l'indice della variabile sostituita aumenta di $1$ sotto ogni $\lambda$, e $N$ viene spostato di $1$ per mantenere i suoi indici liberi che puntano verso l'esterno. Nell'@eq:ulc-beta-indices la $\lambda$ scompare, quindi gli indici del corpo che puntavano oltre essa diminuiscono di $1$; l'argomento viene prima spostato verso l'alto in modo che questo abbassamento lo lasci com'era. L'algoritmo seguente raccoglie queste tre definizioni; l'@alg:ulc-parse dà la traduzione.

::: algorithm alg:ulc-subst (Spostamento e sostituzione sugli indici)
1. ingressi: un termine $M$ con indici, e $d, c$ per uno spostamento, oppure $j, N$ per una sostituzione
2. spostamento: percorri l'albero di $M$; a un indice $i \ge c$ scrivi $i + d$; sotto una $\lambda$ continua con $c + 1$
3. sostituzione: percorri l'albero di $M$; all'indice $j$ scrivi $N$; sotto una $\lambda$ continua con $j + 1$ e $\mathrm{shift}^1_0(N)$
4. β: per $(\lambda.M) N$, restituisci $\mathrm{shift}^{-1}_0(M[0 := \mathrm{shift}^1_0(N)])$
:::

::: lean alg:ulc-subst
:::

```go file=examples/F7/ulc/subst.go region=shift
// Shift adds d to each index of m that is at least the cutoff c. Indices
// below c are bound inside m and stay as they are.
func Shift(d, c int, m *Term) *Term {
    switch m.Kind {
    case Var:
        if m.Index >= c {
            return &Term{Kind: Var, Index: m.Index + d, Name: m.Name}
        }
        return m
    case Lam:
        return &Term{Kind: Lam, Name: m.Name, Body: Shift(d, c+1, m.Body)}
    case App:
        return A(Shift(d, c, m.Fun), Shift(d, c, m.Arg))
    }
    return m
}

```

```go file=examples/F7/ulc/subst.go region=subst
// Subst replaces the index j in m by n. Under a λ the index of the same
// variable is j+1, and the free indices of n go up by 1.
func Subst(j int, n, m *Term) *Term {
    switch m.Kind {
    case Var:
        if m.Index == j {
            return n
        }
        return m
    case Lam:
        return &Term{Kind: Lam, Name: m.Name, Body: Subst(j+1, Shift(1, 0, n), m.Body)}
    case App:
        return A(Subst(j, n, m.Fun), Subst(j, n, m.Arg))
    }
    return m
}

// Beta gives the result of applying λ.m to n: it puts n for the index 0 in
// the body m, and lowers the other free indices of the body by 1, since the λ
// is gone.
func Beta(m, n *Term) *Term {
    return Shift(-1, 0, Subst(0, Shift(1, 0, n), m))
}

```

I test del pacchetto stampano tre casi. Il passo $(\lambda.\lambda.1\,0)\,y \to \lambda.y\,0$ è il passo della @fig:ulc-capture, $(\lambda x.\lambda y.x y)\,y \to \lambda y'.y y'$, senza rinominare: la $y$ libera non può essere catturata, poiché una variabile legata non ha un nome che possa entrare in conflitto. E per $M = 0\,(\lambda.0\,1)\,z$, che ha l'indice $0$ che punta fuori da esso,
$$ \mathrm{shift}^1_0(M) = 1\,(\lambda.0\,2)\,z, \qquad M[0 := w] = w\,(\lambda.0\,w)\,z. $$

::: proposition prop:ulc-shift (Gli spostamenti si compongono)
Per ogni termine $M$ con indici e ogni $c \ge 0$:

1. $\mathrm{shift}^0_c(M) = M$;
2. $\mathrm{shift}^d_c(\mathrm{shift}^e_c(M)) = \mathrm{shift}^{d+e}_c(M)$ per $d, e \ge 0$;
3. $\mathrm{shift}^{-1}_c(\mathrm{shift}^1_c(M)) = M$.
:::

::: proof
Per induzione su $M$, per tutti i $c$ contemporaneamente, dato che la soglia cambia sotto una $\lambda$. Per un indice $i$: nella parte 1, $i + 0 = i$. Nella parte 2, se $i \ge c$ allora $i + e \ge c$, quindi entrambi i membri sono $i + e + d$; se $i < c$, entrambi i membri sono $i$. Nella parte 3, se $i \ge c$ allora $i + 1 \ge c$, e il risultato è $i + 1 - 1 = i$; se $i < c$, nessuno dei due spostamenti modifica $i$. Una variabile è invariata da ogni spostamento. Per $\lambda.M$ e $M N$ l'ipotesi induttiva, con la soglia $c + 1$ sotto la $\lambda$, dà il risultato.
:::

::: lean prop:ulc-shift
:::

## Ritorno ai nomi

Per stampare un termine con indici, ogni $\lambda$ ha di nuovo bisogno di un nome. Il pacchetto conserva il nome che ogni $\lambda$ aveva, come suggerimento. La traduzione nei due versi è un solo algoritmo.

::: algorithm alg:ulc-parse (Lettura, traduzione e stampa) {lean="none: the algorithm reads and prints strings, and no parser or printer for terms is written in Lean yet"}
1. ingressi: un termine con nomi $M$ come stringa
2. analizza $M$ nel suo albero, con le convenzioni sulle parentesi della @sec:ulc-terms
3. traduci l'albero in indici tramite la @def:ulc-de-bruijn, mantenendo la lista $\Gamma$ dei nomi dei nodi $\lambda$ sopra la posizione corrente
4. per stampare un termine con indici, percorri il suo albero con una lista dei nomi assegnati ai nodi $\lambda$ sopra
5. a una $\lambda$ prendi il suo suggerimento, e aggiungi un apice finché il suggerimento è il nome di una variabile che compare nel corpo ed è legata fuori da questa $\lambda$ o libera
6. a un indice $i$ stampa il nome numero $i$ dalla fine della lista
:::

```go file=examples/F7/ulc/term.go region=toindex
// ToIndex translates a named term to indices. A variable bound by the k-th
// enclosing λ, counted from 0 at the nearest, gets the index k; a free
// variable keeps its name.
func ToIndex(m *Named) *Term { return toIndex(m, nil) }

func toIndex(m *Named, env []string) *Term {
    switch m.Kind {
    case Var:
        for k := len(env) - 1; k >= 0; k-- {
            if env[k] == m.Name {
                return &Term{Kind: Var, Index: len(env) - 1 - k, Name: m.Name}
            }
        }
        return F(m.Name)
    case Lam:
        return LN(m.Name, toIndex(m.Body, append(env[:len(env):len(env)], m.Name)))
    }
    return A(toIndex(m.Fun, env), toIndex(m.Arg, env))
}

```

```go file=examples/F7/ulc/term.go region=tonamed
// ToNamed translates a term with indices back to names. Each λ takes its hint
// (or x when it has none), with primes added until the name differs from
// every name that the body uses for another variable, free or bound
// outside. So no variable is captured, and ToIndex(ToNamed(m)) equals m.
func ToNamed(m *Term) *Named { return toNamed(m, nil) }

func toNamed(m *Term, env []string) *Named {
    switch m.Kind {
    case Var:
        if m.Index >= len(env) {
            panic(fmt.Sprintf("loose index %d", m.Index))
        }
        return NVar(env[len(env)-1-m.Index])
    case Free:
        return NVar(m.Name)
    case Lam:
        x := m.Name
        if x == "" {
            x = "x"
        }
        used := outside(m.Body, 0, env)
        for used[x] {
            x += "'"
        }
        return NLam(x, toNamed(m.Body, append(env[:len(env):len(env)], x)))
    }
    return NApp(toNamed(m.Fun, env), toNamed(m.Arg, env))
}

// outside gives the names that the body of a λ at depth d prints for the
// variables it does not bind itself.
func outside(m *Term, d int, env []string) map[string]bool {
    out := map[string]bool{}
    var walk func(m *Term, d int)
    walk = func(m *Term, d int) {
        switch m.Kind {
        case Var:
            if k := m.Index - d - 1; k >= 0 && k < len(env) {
                out[env[len(env)-1-k]] = true
            }
        case Free:
            out[m.Name] = true
        case Lam:
            walk(m.Body, d+1)
        case App:
            walk(m.Fun, d)
            walk(m.Arg, d)
        }
    }
    walk(m, d)
    return out
}

```

Il test `TestRoundTrip` verifica, sui venti termini della @sec:ulc-strategies, che un termine stampato venga riletto com'è e che la traduzione in nomi e ritorno dia lo stesso termine con indici.

::: theorem thm:ulc-de-bruijn (Nomi e indici) {lean="none: only part 1 is in reach; part 2, that substitution commutes with the de Bruijn translation, needs a long proof over the two syntaxes"}
1. Per termini con nomi $M$ e $N$, $M =_\alpha N$ se e solo se $\ulcorner M \urcorner = \ulcorner N \urcorner$.
2. La sostituzione commuta con la traduzione: per termini con nomi $M$, $N$ e una variabile $x$,
$$ \ulcorner M[x := N] \urcorner = \mathrm{shift}^{-1}_0\big(\ulcorner M \urcorner_{x}[0 := \mathrm{shift}^1_0(\ulcorner N \urcorner)]\big). $$
:::

La parte 2 dice che il passo $(\lambda x.M) N \to M[x := N]$ sui nomi e il passo @eq:ulc-beta-indices sugli indici danno lo stesso termine. Quindi la teoria delle sezioni successive si può sviluppare in una delle due forme.

::: proof
Dimostriamo la parte 1 e lasciamo la parte 2 all'@exr:ulc-de-bruijn-proof. Dimostriamo, per induzione sulla dimensione di $M$, che $M =_\alpha N$ se e solo se $\ulcorner M \urcorner_\Gamma = \ulcorner N \urcorner_\Gamma$, per tutte le liste $\Gamma$ contemporaneamente. Le variabili e le applicazioni seguono dai punti 1 e 2 della @def:ulc-alpha e della @def:ulc-de-bruijn. Per $\lambda x.P$ e $\lambda y.Q$, sia $z$ una variabile che non compare in nessun termine né in $\Gamma$. Rinominare una variabile legata e le sue occorrenze con una variabile che non compare da nessuna parte non cambia gli indici, quindi
$$ \ulcorner \lambda x.P \urcorner_\Gamma = \lambda.\ulcorner P \urcorner_{\Gamma, x} = \lambda.\ulcorner P\{z/x\} \urcorner_{\Gamma, z}, $$
e lo stesso per $\lambda y.Q$. Quindi le traduzioni sono uguali se e solo se $\ulcorner P\{z/x\} \urcorner_{\Gamma, z} = \ulcorner Q\{z/y\} \urcorner_{\Gamma, z}$, che per ipotesi induttiva vale se e solo se $P\{z/x\} =_\alpha Q\{z/y\}$, cioè, per il punto 3 della @def:ulc-alpha, se e solo se $\lambda x.P =_\alpha \lambda y.Q$.
:::

Il test `TestSubstNamedAgrees` verifica la parte 2 del @thm:ulc-de-bruijn per tutti i termini $M$ di dimensione fino a $5$ con variabili libere tra $x$ e $y$, per quattro scelte di $N$. De Bruijn scrisse gli indici per Automath, uno dei primi verificatori di dimostrazioni [@debruijn1972], lo stesso de Bruijn del [[de-bruijn-criterion|criterio di de Bruijn]] di F4. Il kernel di Lean (@def:tac-proof-kernel) memorizza una variabile legata come `bvar i`, con l'indice $i$ di questa sezione, e una variabile libera come `fvar` con un nome unico. Questa combinazione, indici per le variabili legate e nomi per quelle libere, si dice «localmente senza nomi».

```lean
import Lean
open Lean Elab Term Meta in
#eval show TermElabM Unit from do
  let e ← instantiateMVars (← elabTerm (← `(fun (f : Nat → Nat) (x : Nat) => f x)) none)
  IO.println (repr e.bindingBody!.bindingBody!)
```

```text
Lean.Expr.app (Lean.Expr.bvar 1) (Lean.Expr.bvar 0)
```

I nomi `f` e `x` sono conservati solo come suggerimenti per la stampa, come nel pacchetto; il corpo `f x` è `app (bvar 1) (bvar 0)`.

::: check chk:ulc-de-bruijn
1. Traduci $\lambda x.\lambda y.y x$ e $\lambda f.\lambda x.f(f x)$ in indici.
2. Traduci $\lambda.\lambda.0\,(1\,0)$ in nomi.
3. Calcola $\mathrm{shift}^2_1(\lambda.0\,1\,2)$.
:::
