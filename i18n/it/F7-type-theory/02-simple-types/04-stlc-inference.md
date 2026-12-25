---
title: Inferenza del tipo
source: content/F7-type-theory/02-simple-types/04-stlc-inference.md
source_hash: "6a05e682"
translator: agent
reviewed_by: ""
---

Questa sezione si chiede, per un λ-termine puro nello stile di Curry, quali tipi ha. Trasforma la domanda in un insieme di equazioni tra tipi, le risolve mediante l'unificazione di Robinson e dimostra che un termine tipabile ha un tipo di cui tutti i suoi tipi sono istanze. L'algoritmo stampa ogni equazione e ogni passo della soluzione.

## Sostituzioni e istanze

Una sostituzione di tipi è una funzione $s$ da un numero finito di variabili di tipo ai tipi. Agisce su un tipo $A$ mettendo $s(\alpha)$ per ogni variabile $\alpha$ di $A$ che sta nel suo dominio, e lascia invariati i tipi base e le altre variabili; $s(A)$ è il risultato. Un tipo $A$ è un'istanza di un tipo $B$ se $A = s(B)$ per qualche sostituzione $s$. Quindi $o \to (o \to o) \to o$ è un'istanza di $\alpha \to \beta \to \alpha$, con $s(\alpha) = o$ e $s(\beta) = o \to o$, e $\alpha \to \alpha$ è un'istanza di $\alpha \to \beta$, ma non il contrario. Se due tipi sono ciascuno un'istanza dell'altro, allora differiscono solo nei nomi delle loro variabili.

La sostituzione conserva le derivazioni: se $\Gamma \vdash M : A$, allora $s(\Gamma) \vdash M : s(A)$, dove $s(\Gamma)$ applica $s$ a ogni tipo in $\Gamma$. Applicare $s$ a ogni tipo della derivazione dà la nuova derivazione, poiché ogni regola resta una regola. Quindi i tipi di un termine chiuso sono chiusi rispetto alle istanze, e la migliore risposta alla domanda «quali tipi ha $M$?» è un tipo di cui tutti gli altri sono istanze.

::: definition def:stlc-unifier (Unificatore e tipo principale)
1. Un'equazione di tipi è una coppia di tipi, scritta $A = B$. Un **unificatore** di un insieme finito $E$ di equazioni di tipi è una sostituzione $s$ con $s(A) = s(B)$ per ogni equazione $A = B$ in $E$.
2. Un unificatore $\sigma$ di $E$ è il più generale se ogni unificatore $s$ di $E$ si fattorizza attraverso di esso: $s(A) = s(\sigma(A))$ per ogni tipo $A$.
3. Un **tipo principale** di un termine puro chiuso $M$ è un tipo $A$ con $\vdash M : A$ tale che ogni tipo $B$ con $\vdash M : B$ sia un'istanza di $A$.
:::

::: lean def:stlc-unifier
:::

L'identità $\lambda x.x$ ha il tipo principale $\alpha \to \alpha$: ciascuno dei suoi tipi è $B \to B$ per un certo $B$, che è l'istanza $\alpha := B$. Due tipi principali di uno stesso termine sono istanze l'uno dell'altro, quindi differiscono solo nei nomi delle loro variabili, e parliamo del tipo principale.

Nel punto 2 la condizione dice che $s = s \circ \sigma$, quindi $s$ fa prima ciò che fa $\sigma$ e poi qualcosa in più. Quindi $s(A)$ è un'istanza di $\sigma(A)$ per ogni $A$: l'unificatore più generale fa il minor numero di scelte.

## Equazioni di tipi

Per dare un tipo a un termine chiuso $M$, assegna a ogni variabile legata di $M$ una nuova variabile di tipo, una per ogni $\lambda$, e assegna a ogni applicazione in $M$ una nuova variabile di tipo per il suo valore. Allora le regole della @def:stlc-typing dicono quale deve essere il tipo di ogni sottotermine. Il tipo $\tau(P)$ di un sottotermine $P$ è la variabile di $x$ se $P$ è la variabile $x$. È $t_x \to \tau(Q)$ se $P = \lambda x.Q$ e $t_x$ è la variabile di $x$, ed è la nuova variabile $t_P$ se $P$ è un'applicazione $Q R$. Ogni applicazione $Q R$ dà l'equazione
$$ \tau(Q) = \tau(R) \to t_{Q R}, $$
che dice che $Q$ è una funzione che manda il tipo di $R$ nel tipo di $Q R$. L'insieme $E(M)$ di queste equazioni ha un'equazione per ogni applicazione in $M$.

La funzione `Equations` del pacchetto calcola $\tau(M)$ ed $E(M)$ in una sola visita del termine.

Per $S = \lambda x.\lambda y.\lambda z.x z(y z)$ le variabili di $x$, $y$ e $z$ sono $t_1$, $t_2$ e $t_3$, e le applicazioni $x z$, $y z$ e $x z(y z)$ prendono $t_4$, $t_5$ e $t_6$. Le tre equazioni sono
$$ t_1 = t_3 \to t_4, \qquad t_2 = t_3 \to t_5, \qquad t_4 = t_5 \to t_6, $$
e $\tau(S) = t_1 \to t_2 \to t_3 \to t_6$.

::: proposition prop:stlc-equations (I tipi sono le soluzioni delle equazioni) {lean="none: the type equations are defined on named terms with distinct bound variables, and the proof of both parts is long"}
Sia $M$ un termine puro chiuso le cui variabili legate sono tutte diverse, e siano $\tau(M)$ ed $E(M)$ come sopra.

1. Se $s$ è un unificatore di $E(M)$, allora $\vdash M : s(\tau(M))$.
2. Se $\vdash M : B$, allora esiste un unificatore $s$ di $E(M)$ con $s(\tau(M)) = B$.
:::

::: proof
Per un sottotermine $P$ di $M$, sia $\Gamma_P$ il contesto che assegna a ogni variabile legata da una $\lambda$ sopra $P$ la sua variabile di tipo. Il punto 1 segue dall'enunciato $s(\Gamma_P) \vdash P : s(\tau(P))$ per ogni sottotermine $P$, che si dimostra per induzione su $P$. Per una variabile è la regola var. Per $P = \lambda x.Q$ segue dall'enunciato per $Q$, il cui contesto è $\Gamma_P, x : t_x$, per ${\to}\mathrm{I}$. Per $P = Q R$ gli enunciati per $Q$ e $R$ danno i tipi $s(\tau(Q))$ e $s(\tau(R))$, e poiché $s$ è un unificatore, $s(\tau(Q)) = s(\tau(R)) \to s(t_P)$; quindi si applica ${\to}\mathrm{E}$. Per $P = M$ il contesto è vuoto.

Per il punto 2, prendiamo una derivazione di $\vdash M : B$. Ogni sottotermine $P$ di $M$ è il termine di esattamente un giudizio della derivazione, poiché le regole seguono l'albero del termine. Ogni $\lambda x$ di $M$ è trattata da una regola ${\to}\mathrm{I}$, che assegna a $x$ un tipo. Sia $s(t_x)$ questo tipo di $x$, e $s(t_P)$ il tipo del giudizio dell'applicazione $P$. Per induzione su $P$, il giudizio di $P$ ha il tipo $s(\tau(P))$; alla radice questo dà $s(\tau(M)) = B$. Per un'applicazione $Q R$, la regola ${\to}\mathrm{E}$ assegna a $Q$ il tipo $s(\tau(R)) \to s(t_{Q R})$, che è anche $s(\tau(Q))$, quindi $s$ soddisfa l'equazione di $Q R$.
:::

Quindi i tipi di $M$ sono i valori $s(\tau(M))$ degli unificatori di $E(M)$, e trovarli significa risolvere equazioni tra alberi.

## Unificazione

::: algorithm alg:stlc-infer (Inferenza del tipo per unificazione)
Ingressi: un termine puro chiuso $M$. Uscita: il tipo principale di $M$, oppure la risposta che $M$ non ha tipo.

1. Rinomina le variabili legate di $M$ in modo che siano tutte diverse. Calcola $\tau(M)$ e la lista $E = E(M)$, e sia $\sigma$ la sostituzione vuota.
2. Se $E$ è vuota, fermati: l'uscita è $\sigma(\tau(M))$, con le variabili rinominate $\alpha, \beta, \gamma, \dots$ nell'ordine in cui compaiono per la prima volta.
3. Prendi la prima equazione $A = B$ da $E$.
4. Se $A$ e $B$ sono lo stesso tipo, scarta l'equazione.
5. Altrimenti, se un lato è una variabile $\alpha$ e l'altro lato è un tipo $C$: se $\alpha$ compare in $C$, fallisci. Altrimenti, metti $C$ al posto di $\alpha$ in ogni equazione di $E$ e in ogni tipo $\sigma(\beta)$, e aggiungi $\alpha \mapsto C$ a $\sigma$.
6. Altrimenti, se $A = A_1 \to A_2$ e $B = B_1 \to B_2$, metti in testa a $E$ le due equazioni $A_1 = B_1$ e $A_2 = B_2$.
7. Altrimenti fallisci: l'equazione pone un tipo base uguale a un altro tipo base o a una freccia.
8. Torna al passo 2.
:::

::: lean alg:stlc-infer
:::

Il passo 5 è quello che ricava una variabile, e il controllo che contiene si chiama controllo dell'occorrenza. L'equazione $t_1 = t_1 \to t_2$ del termine $\lambda x.x x$ fallisce proprio lì: nessun albero è uguale a un albero che lo ha come parte propria. I passi da 4 a 7 sono la funzione `Unify`, che scrive una riga nel suo registro a ogni passo: «drop» per il passo 4, «put» per il passo 5, «split» per il passo 6 e «fail».

```go file=examples/F7/stlc/infer.go region=stlc-unify
// Unify solves the equations by Robinson's method and logs each step. It
// takes the first equation: if both sides are equal it drops it; if one side
// is a variable that does not occur in the other side, it puts the other
// side for the variable everywhere; if both sides are arrows it replaces the
// equation by the equations of the two halves; otherwise there is no
// solution.
func Unify(eqs []Equation, log *[]string) (Subst, error) {
    s := Subst{}
    todo := append([]Equation(nil), eqs...)
    for len(todo) > 0 {
        e := todo[0]
        todo = todo[1:]
        l, r := e.L, e.R
        switch {
        case TEqual(l, r):
            *log = append(*log, "drop "+e.String())
        case l.Kind == TVar || r.Kind == TVar:
            if l.Kind != TVar {
                l, r = r, l
            }
            if occurs(l.Name, r) {
                *log = append(*log, fmt.Sprintf("fail %s: %s occurs in %s", e, l, r))
                return nil, fmt.Errorf("no solution: %s occurs in %s", l, r)
            }
            *log = append(*log, fmt.Sprintf("put %s for %s", r, l))
            one := Subst{l.Name: r}
            for x, b := range s {
                s[x] = one.Apply(b)
            }
            s[l.Name] = r
            for k := range todo {
                todo[k] = Equation{one.Apply(todo[k].L), one.Apply(todo[k].R)}
            }
        case l.Kind == r.Kind && l.Kind != Base:
            *log = append(*log, "split "+e.String())
            todo = append([]Equation{{l.L, r.L}, {l.R, r.R}}, todo...)
        default:
            *log = append(*log, "fail "+e.String())
            return nil, fmt.Errorf("no solution: %s", e)
        }
    }
    return s, nil
}

```

::: proposition prop:stlc-unification (Unificazione di Robinson) {lean="none: the proof of termination and of the most general unifier needs a long measure argument on the equations"}
I passi da 3 a 8 dell'@alg:stlc-infer si fermano su ogni lista finita $E$ di equazioni di tipi. Se falliscono, $E$ non ha unificatore. Se si fermano con $E$ vuota, la sostituzione $\sigma$ è un unificatore più generale della lista da cui sono partiti.
:::

::: proof
Per la terminazione, sia $v$ il numero di variabili di tipo diverse in $E$ all'inizio di un giro, equazione scelta compresa. Sia $n$ il numero di simboli in $E$ in quel momento, con ogni atomo e ogni freccia come simbolo. Il passo 4 non aumenta $v$ e diminuisce $n$. Il passo 5 diminuisce $v$. Dopo di esso, $\alpha$ non compare più in $E$, poiché $C$ è stato messo al posto di ciascuna delle sue occorrenze e $C$ non contiene $\alpha$, e le variabili di $C$ stavano già in $E$. Il passo 6 non cambia $v$ e diminuisce $n$ di $2$, le due frecce di $A$ e $B$. Quindi la coppia $(v, n)$ decresce nell'ordine lessicografico a ogni passo che non si ferma, e una sequenza strettamente decrescente di coppie di numeri naturali in questo ordine è finita.

Per il resto, sia $E_0$ la lista iniziale, e scriviamo $\bar{\sigma}$ per l'insieme delle equazioni $\alpha = \sigma(\alpha)$ con $\alpha$ nel dominio di $\sigma$. L'invariante è: una sostituzione $s$ è un unificatore di $E_0$ esattamente quando è un unificatore di $E \cup \bar{\sigma}$, e nessuna variabile nel dominio di $\sigma$ compare in $E$ o in qualche tipo $\sigma(\beta)$. Esso vale all'inizio, quando $E = E_0$ e $\sigma$ è vuota. Il passo 4 rimuove un'equazione che ogni sostituzione soddisfa. Il passo 6 sostituisce $A_1 \to A_2 = B_1 \to B_2$ con $A_1 = B_1$ e $A_2 = B_2$, e due tipi freccia sono uguali esattamente quando lo sono le loro due metà. Nel passo 5, una sostituzione $s$ con $s(\alpha) = s(C)$ dà $s(D) = s(D')$ per ogni tipo $D$ e il tipo $D'$ che si ottiene da $D$ mettendo $C$ al posto di $\alpha$. Quindi $s$ soddisfa le vecchie equazioni esattamente quando soddisfa $\alpha = C$ e quelle nuove. Dopo il passo 5, $\alpha$ non compare in $E$ né nei tipi di $\sigma$, e $C$ non contiene alcuna variabile del dominio del vecchio $\sigma$, poiché $C$ stava in $E$. Quindi la seconda metà dell'invariante vale di nuovo.

Se il passo 5 fallisce, allora $\alpha$ compare in $C$ e $C \ne \alpha$, quindi per ogni $s$ l'albero $s(C)$ ha $s(\alpha)$ come parte propria, e $s(\alpha) \ne s(C)$. Se il passo 7 fallisce, l'equazione è $o = o'$ per due tipi base diversi, oppure $o = B_1 \to B_2$, oppure $B_1 \to B_2 = o$, e nessuna sostituzione cambia un tipo base. In entrambi i casi qualche equazione di $E$ non ha unificatore, e per l'invariante $E_0$ non ne ha nessuno.

Se i passi si fermano con $E$ vuota, l'invariante dice che gli unificatori di $E_0$ sono gli unificatori di $\bar{\sigma}$. La sostituzione $\sigma$ è uno di essi: $\sigma(\sigma(\alpha)) = \sigma(\alpha)$, poiché $\sigma(\alpha)$ non contiene variabili del dominio di $\sigma$. Ogni unificatore $s$ soddisfa $s(\alpha) = s(\sigma(\alpha))$ per $\alpha$ nel dominio di $\sigma$, e per ogni altra variabile $\sigma(\alpha) = \alpha$. Quindi $s(\sigma(A)) = s(A)$ per ogni tipo $A$, e $\sigma$ è il più generale.
:::

::: theorem thm:stlc-principal (Tipi principali) {lean="none: the proof needs the correctness of unification and of the type equations, which are not yet in Lean"}
Un termine puro chiuso $M$ è tipabile esattamente quando l'@alg:stlc-infer ha successo su di esso, e in tal caso l'uscita è un tipo principale di $M$.
:::

::: proof
Se l'algoritmo fallisce, allora $E(M)$ non ha unificatore per la @prop:stlc-unification, e $M$ non ha tipo per il punto 2 della @prop:stlc-equations. Se ha successo, finisce con un unificatore più generale $\sigma$ di $E(M)$. Per il punto 1 della @prop:stlc-equations, $\vdash M : \sigma(\tau(M))$, e la rinomina delle variabili nel passo 2 non altera questo fatto, poiché una rinominazione è una sostituzione. Se $\vdash M : B$, allora il punto 2 dà un unificatore $s$ con $s(\tau(M)) = B$. Poiché $\sigma$ è il più generale, $B = s(\tau(M)) = s(\sigma(\tau(M)))$, che è un'istanza di $\sigma(\tau(M))$.
:::

## Esecuzioni

Il resoconto del pacchetto contiene le equazioni, il registro dell'unificazione e il tipo. La @fig:stlc-unification illustra l'esecuzione su $S$.

::: figure fig:stlc-unification {fig=f7-stlc-unification width=1.0}
Inferenza del tipo per $S = \lambda x.\lambda y.\lambda z.x z(y z)$. A sinistra, l'albero di $S$ con la variabile di tipo di ogni variabile legata e di ogni applicazione. Al centro, le tre equazioni, una per ogni applicazione. A destra, i tre passi dell'unificazione, ciascuno dei quali mette un tipo al posto di una variabile, e il tipo principale che ne risulta dopo la rinomina delle variabili.
:::

`ExampleReport` esegue l'inferenza su sette termini; la sua uscita inizia così

```text
λx.x
  type α → α
λx.λy.x
  type α → β → α
λx.λy.λz.xz(yz)
  equation t1 = t3 → t4
  equation t2 = t3 → t5
  equation t4 = t5 → t6
  put t3 → t4 for t1
  put t3 → t5 for t2
  put t5 → t6 for t4
  type (α → β → γ) → (α → β) → α → γ
```

$I$ e $K$ non hanno applicazioni, quindi non hanno equazioni, e i loro tipi sono semplicemente $\tau$. Per $S$ i tre passi ricavano nell'ordine $t_1$, $t_2$ e $t_4$, e $\sigma(\tau(S))$ è $(t_3 \to t_5 \to t_6) \to (t_3 \to t_5) \to t_3 \to t_6$, che la rinomina stampa con $\alpha$, $\beta$, $\gamma$. Questa è la forma dell'assioma H2 del sistema di Hilbert di F2, $(\varphi \to (\psi \to \chi)) \to ((\varphi \to \psi) \to (\varphi \to \chi))$, e il tipo $\alpha \to \beta \to \alpha$ di $K$ ha la forma del suo assioma H1, $\varphi \to (\psi \to \varphi)$, come Curry notò nel 1934 [@curry1934]. Su $\lambda f.\lambda x.f(f x)$ le due equazioni sono $t_1 = t_2 \to t_3$ e $t_1 = t_3 \to t_4$. Dopo aver ricavato $t_1$, la seconda diventa $t_2 \to t_3 = t_3 \to t_4$, e il passo 6 impone $t_2 = t_3 = t_4$: una funzione applicata al proprio valore deve avere lo stesso tipo per il suo argomento e per il suo valore. Su $\lambda x.x x$ l'unica equazione $t_1 = t_1 \to t_2$ fallisce al controllo dell'occorrenza. L'esecuzione su $S K K$ ha $5$ equazioni e $15$ passi e finisce con $\alpha \to \alpha$, il tipo dell'identità, la funzione che $S K K$ calcola (@exr:stlc-skk).

Il tipo principale della cancellazione di un termine nello stile di Church dice quali tipi nello stile di Church sono possibili: se $\vdash M : A$ nello stile di Church, allora $A$ è un'istanza del tipo principale di $|M|$. Il test `TestChurchCurry` verifica questo su quattro termini, con una funzione `Instance` che confronta un tipo con un altro.

## Let e Lean

Il termine $(\lambda i.i\,i)(\lambda x.x)$ non ha tipo, poiché $i\,i$ non ne ha alcuno, benché il suo ridotto $\lambda x.x$ ne abbia uno. Spesso in un programma si vuole dare un nome a una funzione e usarla con due tipi, come qui si usa $i$. Il linguaggio ML di Milner aggiunge una forma $\operatorname{let} x = N \operatorname{in} M$, che viene tipata come se ogni $x$ in $M$ fosse una copia di $N$. Il tipo principale di $N$ viene calcolato prima, le sue variabili di tipo vengono rese generali, e ogni occorrenza di $x$ in $M$ prende un'istanza propria [@milner1978]. Quindi $\operatorname{let} i = \lambda x.x \operatorname{in} i\,i$ ha il tipo $\alpha \to \alpha$. Milner dimostrò che un programma ML tipato non va incontro a errori durante l'esecuzione, e diede l'algoritmo W, che estende l'@alg:stlc-infer a $\operatorname{let}$. Damas e Milner dimostrarono nel 1982 che W trova comunque i tipi principali [@damasmilner1982]. Questa è l'inferenza del tipo di ML, OCaml e Haskell. L'@exr:stlc-milner la sviluppa passo per passo.

Lean non inferisce tipi principali, perché segue lo stile di Church. Quando un legatore non ha un tipo, l'elaboratore risolve il tipo mancante dal resto del termine, per unificazione come nel passo 5. L'elaboratore è la parte di Lean che F4 descrive in [[elaboration|elaborazione]]. Non rende generali le variabili rimanenti. Quindi `#check fun f x => f (f x)` è un errore, con il messaggio che in `f` ci si aspettava una funzione: nulla fissa il tipo di `f`, e Lean non lo rende una variabile di tipo. Una funzione polimorfa deve prendere il suo tipo come argomento, come spiega il Capitolo 5.

```lean
example : (Nat → Nat) → Nat → Nat := fun f x => f (f x)
def twice {α : Type} (f : α → α) (x : α) : α := f (f x)
#check @twice
```

La prima riga viene verificata: l'elaboratore ricava i tipi di `f` e `x` dal tipo atteso. La seconda dà la variabile di tipo come argomento implicito, e `#check @twice` stampa `@twice : {α : Type} → (α → α) → α → α`, il tipo principale di $\lambda f.\lambda x.f(f x)$ con $\alpha$ come parametro.

::: check chk:stlc-inference
1. Scrivi le equazioni di $\lambda x.\lambda y.y x$, risolvile e dai il suo tipo principale.
2. $o \to o \to o$ è un'istanza di $\alpha \to \beta \to \alpha$? E $(o \to o) \to o \to o$? $\alpha \to \alpha$ è un'istanza di $\alpha \to \beta \to \alpha$?
3. Quale passo dell'@alg:stlc-infer fallisce su $\lambda x.\lambda y.x y(y x)$?
:::
