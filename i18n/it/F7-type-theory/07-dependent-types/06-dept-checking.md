---
title: Verifica dei tipi con tipi dipendenti
source: content/F7-type-theory/07-dependent-types/06-dept-checking.md
source_hash: "1d82d2d0"
translator: agent
reviewed_by: ""
---

Con i tipi dipendenti un tipo può contenere un termine che calcola, quindi un verificatore non può confrontare i tipi solo per come sono scritti. Deve decidere quella che Lean chiama uguaglianza definizionale (@def:typ-definitional-equality).

::: definition def:dept-conversion (Conversione)
Fissa una firma di costanti e definizioni $c := d$. La conversione $A \equiv B$ è la più piccola congruenza sui termini che contiene la regola β, le regole $\mathrm{fst}\,(a, b) \to a$ e $\mathrm{snd}\,(a, b) \to b$, la cancellazione $(t : A) \to t$ di un'annotazione (definita più sotto), e la regola δ $c \to d$ per ogni definizione. Scrivi $\twoheadrightarrow$ per la chiusura riflessiva e transitiva di questi passi. La **regola di conversione** è
$$ \dfrac{\Gamma \vdash t : A \quad \Gamma \vdash B : s \quad A \equiv B}{\Gamma \vdash t : B}\ \mathrm{conversion} $$
:::

::: lean def:dept-conversion
:::

Senza tipi Σ e senza definizioni, $\equiv$ è l'uguaglianza β, ed è la regola di conversione della @def:dept-pts. La @fig:dept-conversion mostra un giudizio che la richiede.

::: figure fig:dept-conversion {fig=f7-dept-conversion width=1.0}
Un giudizio che richiede la regola di conversione. Il tipo atteso è normalizzato con un passo β, il tipo del termine viene inferito, e le due forme normali sono uguali a meno dei nomi delle variabili legate.
:::

Un sistema di tipi puro è funzionale se da $s : s'$ e $s : s''$ segue $s' = s''$, e da $(s_1, s_2, s_3)$ e $(s_1, s_2, s_3')$ segue $s_3 = s_3'$. La conclusione della regola di conversione ha lo stesso termine della premessa, quindi un verificatore deve sapere dove usarla, e deve decidere $A \equiv B$. Il teorema qui sotto risolve il secondo problema, e la verifica bidirezionale il primo.

::: theorem thm:dept-decidable (Decisione della conversione) {lean="none: the proof needs the confluence of beta reduction on all terms and the normalization of typed terms, which are long"}
1. I passi della @def:dept-conversion sono confluenti, e $A \equiv B$ vale esattamente quando $A$ e $B$ si riducono a un termine comune.
2. Se $A$ e $B$ sono fortemente normalizzanti, allora $A \equiv B$ vale esattamente quando le loro forme normali sono uguali a meno dei nomi delle variabili legate. Quindi la conversione è decidibile sui termini fortemente normalizzanti.
3. In un sistema di tipi puro funzionale i cui termini tipati sono fortemente normalizzanti, come ogni vertice del λ-cubo, il giudizio $\Gamma \vdash t : A$ è decidibile.
:::

::: proof
Per la parte 1, i lati sinistri dei passi non si sovrappongono, e nessun lato sinistro usa una variabile due volte. Quindi il metodo della riduzione parallela del Capitolo 1 si estende (@lem:ulc-parallel, @thm:ulc-church-rosser): la riduzione parallela contrae insieme un insieme qualsiasi di redex β, proiezioni di coppie e costanti, e il suo sviluppo completo ha la proprietà del triangolo. Quindi $\twoheadrightarrow$ è confluente. Se $A \equiv B$ per una catena di passi in avanti o all'indietro, l'induzione sulla sua lunghezza con la confluenza dà un ridotto comune. Il viceversa è immediato.

Per la parte 2, le forme normali $A'$ e $B'$ esistono, e sono uniche per confluenza (@prop:ulc-unique-normal-form). Se $A \equiv B$, la parte 1 dà un ridotto comune $C$, e la forma normale di $C$ è una forma normale di $A$ e di $B$, quindi $A' = B'$ a meno dei nomi legati. Il viceversa vale poiché $A \equiv A' = B' \equiv B$. Qualsiasi strategia raggiunge le forme normali, quindi il confronto termina.

Per la parte 3, esegui l'@alg:dept-pts con $\equiv$ al posto dell'uguaglianza β. Ogni passo è un caso di generazione (@lem:dept-pts-basic), quindi l'algoritmo restituisce un tipo di $t$ quando $t$ ne ha uno. Normalizza solo tipi di termini tipati, che sono tipati, quindi termina per la parte 2. In un sistema funzionale ogni termine ha un tipo a meno di $\equiv$ [@barendregt1992], quindi $\Gamma \vdash t : A$ vale esattamente quando $A$ è un sort o un termine tipato e il tipo trovato è convertibile con $A$. I vertici del λ-cubo sono funzionali e fortemente normalizzanti per il @thm:dept-coc-sn.
:::

Il verificatore di questo capitolo è $\lambda C$, con sort $\mathrm{Type} : \mathrm{Kind}$, e tipi Σ su $\mathrm{Type}$. La dimostrazione della parte 3 del @thm:dept-decidable vale anche per lui solo se i suoi termini tipati sono fortemente normalizzanti, e non lo dimostriamo qui.

::: remark rem:dept-sn-hypothesis (Ipotesi di normalizzazione forte)
In questa sezione assumiamo come ipotesi che ogni termine tipato di $\lambda C$ con tipi Σ su $\mathrm{Type}$ sia fortemente normalizzante. Senza i tipi Σ questo è il @thm:dept-coc-sn [@coquand1988]. Luo dimostra la normalizzazione forte per il calcolo delle costruzioni esteso, che aggiunge tipi Σ a $\lambda C$ su una torre di universi predicativi sopra il sort impredicativo [@luo1994]. I nostri tipi Σ vivono sul sort impredicativo $\mathrm{Type}$ stesso, un caso che il suo teorema non copre. Quindi la decidibilità della verifica dei tipi e la terminazione del verificatore qui sotto poggiano su questa ipotesi.
:::

## Verifica e inferenza

La parte 3 del @thm:dept-decidable richiede il dominio di ogni λ. La **verifica bidirezionale dei tipi** ha due giudizi: nell'inferenza, $\Gamma \vdash t \Rightarrow A$, il tipo si ricava dal termine, e nella verifica, $\Gamma \vdash t \Leftarrow A$, il tipo è dato. Una λ e una coppia sono verificate, quindi non richiedono un dominio. I termini verificabili $c$ e i termini inferibili $e$ sono
$$ c ::= \lambda x.\,c \mid (c, c) \mid e, \qquad e ::= x \mid e\,c \mid \mathrm{fst}\,e \mid \mathrm{snd}\,e \mid (c : e) \mid \mathrm{Type} \mid \Pi x{:}e.\,e \mid \Sigma x{:}e.\,e. $$
Il termine $(c : A)$ è un'annotazione. Le regole sono
$$ \begin{gathered} \dfrac{x : A \in \Gamma}{\Gamma \vdash x \Rightarrow A} \qquad \dfrac{\Gamma \vdash A \Rightarrow s \quad \Gamma \vdash c \Leftarrow A}{\Gamma \vdash (c : A) \Rightarrow A} \\[8pt] \dfrac{\Gamma \vdash e \Rightarrow \Pi x{:}A.B \quad \Gamma \vdash c \Leftarrow A}{\Gamma \vdash e\,c \Rightarrow B[x := c]} \qquad \dfrac{\Gamma \vdash e \Rightarrow \Sigma x{:}A.B}{\Gamma \vdash \mathrm{snd}\,e \Rightarrow B[x := \mathrm{fst}\,e]} \end{gathered} $$ {#eq:dept-infer}
per l'inferenza, con la regola per $\mathrm{fst}$ analoga all'ultima e le regole per $\mathrm{Type}$ e Π come nella @def:dept-pts e per Σ come nella @def:dept-sigma, e
$$ \dfrac{\Gamma, x : A \vdash c \Leftarrow B}{\Gamma \vdash \lambda x.\,c \Leftarrow \Pi x{:}A.B} \qquad \dfrac{\Gamma \vdash c_1 \Leftarrow A \quad \Gamma \vdash c_2 \Leftarrow B[x := c_1]}{\Gamma \vdash (c_1, c_2) \Leftarrow \Sigma x{:}A.B} \qquad \dfrac{\Gamma \vdash e \Rightarrow A' \quad A' \equiv A}{\Gamma \vdash e \Leftarrow A} $$ {#eq:dept-check}
per la verifica. I tipi si tengono in forma normale, quindi la premessa $e \Rightarrow \Pi x{:}A.B$ significa che il tipo trovato per $e$ si normalizza in un tipo Π. La @fig:dept-modes disegna le regole.

::: figure fig:dept-modes {fig=f7-dept-modes width=1.0}
Le regole bidirezionali. L'ultima regola cambia modalità: inferisce un tipo, lo confronta con quello dato, ed è l'unico uso della regola di conversione.
:::

Per $c$ verificato rispetto ad $A$, scrivi $c^A$ per il termine in cui ogni λ riceve il dominio del tipo Π rispetto al quale è verificata, e ogni annotazione $(c : A)$ diventa $c$.

::: theorem thm:dept-bidirectional (La verifica bidirezionale è corretta e completa)
1. Correttezza: se $\Gamma \vdash e \Rightarrow A$, allora $\Gamma \vdash e^* : A$, e se $\Gamma \vdash c \Leftarrow A$ con $A$ un tipo, allora $\Gamma \vdash c^A : A$. Qui $e^*$ è $e$ con i domini riempiti dalla derivazione, e in un tipo un termine verificabile $c$ rappresenta $c^A$.
2. Completezza: sia $t$ un termine in forma normale con $\Gamma \vdash t : A$, e sia $t^\circ$ il termine $t$ con i domini delle sue λ rimossi. Allora $\Gamma \vdash t^\circ \Leftarrow A'$ per ogni $A' \equiv A$.
:::

::: proof
La parte 1 si dimostra per induzione sulla derivazione. Una variabile usa le regole inizio e indebolimento. Per λ, l'ipotesi induttiva dà $\Gamma, x : A \vdash c^B : B$, e l'astrazione dà $\Gamma \vdash \lambda x{:}A.\,c^B : \Pi x{:}A.B$. Per un'applicazione, la conversione trasforma il tipo di $e^*$ in $\Pi x{:}A.B$, e la regola di applicazione dà $\Gamma \vdash e^*\,c^A : B[x := c^A]$. Un'annotazione è immediata. Il cambio di modalità è la regola di conversione. Per una coppia, le ipotesi induttive e $\Sigma\mathrm{I}$ danno il tipo $\Sigma x{:}A.B$. Una proiezione è analoga a un'applicazione.

Per la parte 2, un termine in forma normale è una λ, una coppia, un sort, un tipo Π, un tipo Σ, o un termine neutro. Un termine neutro è $h\,u_1 \cdots u_n$ con $h$ una variabile e ogni $u_i$ un argomento o una proiezione. Per induzione su $t$ dimostriamo anche che un termine neutro $t$ con $\Gamma \vdash t : A$ inferisce un tipo $A'' \equiv A$. Per una variabile, la generazione dà $x : B \in \Gamma$ con $B \equiv A$, e la regola per le variabili inferisce $B$. Per un neutro $f\,u$, l'ipotesi induttiva inferisce un tipo $C$ per $f$, e la generazione dà $C \equiv \Pi x{:}D.E$ con $\Gamma \vdash u : D$ e $A \equiv E[x := u]$. Un ridotto comune di $C$ e $\Pi x{:}D.E$ (@thm:dept-decidable) è un tipo Π, quindi $C$ si normalizza in qualche $\Pi x{:}D'.E'$, e l'iniettività dà $D' \equiv D$ e $E' \equiv E$. L'ipotesi induttiva verifica $u^\circ \Leftarrow D'$, quindi la regola di applicazione inferisce $E'[x := u]$, che è convertibile con $A$. Per $t = \lambda x{:}B.b$, la generazione dà $A' \equiv A \equiv \Pi x{:}B.E$ con $\Gamma, x : B \vdash b : E$, quindi come prima la forma normale di $A'$ è $\Pi x{:}B'.E'$ con $B' \equiv B$ e $E' \equiv E$. La conversione nel contesto dà $\Gamma, x : B' \vdash b : E$, l'ipotesi induttiva dà $b^\circ \Leftarrow E'$ in quel contesto, e la regola di λ si applica. Un termine neutro inferisce un tipo $A''$ con $A'' \equiv A \equiv A'$, e il cambio di modalità si applica. Generazione e iniettività valgono per i tipi Σ con le stesse dimostrazioni, quindi una coppia è analoga a una λ, e una proiezione è analoga a un'applicazione. I sort, i tipi Π e i tipi Σ sono analogi ai termini neutri.
:::

::: lean thm:dept-bidirectional
:::

Un termine che non è normale richiede annotazioni: in $(\lambda x.\,x)\,\mathrm{zero}$ la λ in testa può solo essere verificata, ma $(\lambda x.\,x : \mathrm{Nat} \to \mathrm{Nat})\,\mathrm{zero}$ inferisce $\mathrm{Nat}$.

::: algorithm alg:dept-check (Verifica bidirezionale per Π e Σ) {lean="none: the terms in Lean have no Sigma types, no pairs and no signature"}
Ingressi: una firma, un contesto, e $c$ con un tipo $A$, oppure $e$. Uscita: successo o il tipo di $e$, con un registro delle modalità, oppure la prima regola che fallisce.

1. Per verificare $c \Leftarrow A$: se $c$ è una λ e $A$ un tipo Π, o $c$ una coppia e $A$ un tipo Σ, usa la regola dell'@eq:dept-check. Altrimenti inferisci $c \Rightarrow A'$ e verifica $A' \equiv A$.
2. Per inferire $e \Rightarrow {?}$: usa la regola dell'@eq:dept-infer per la forma esterna di $e$, e fallisci se $e$ è una λ o una coppia.
3. Per verificare $A' \equiv A$: calcola entrambe le forme normali con l'@alg:dept-nbe e confrontale a meno dei nomi delle variabili legate.
:::

La modalità di verifica di `check.go` mantiene i tipi come valori dell'@alg:dept-nbe; `conv` rilegge due valori e li confronta con `Alpha`.

```go file=examples/F7/dept/check.go region=dept-check
// Check is the mode ⇐: it tests t against the type a. A λ goes under a Π
// and a pair goes into a Σ; any other term changes mode, and its inferred
// type must be convertible with a.
func (k *Checker) Check(t Term, a Value) error {
    k.Log = append(k.Log, fmt.Sprintf("%scheck %s ⇐ %s", strings.Repeat("  ", k.depth), Show(t), k.show(a)))
    k.depth++
    defer func() { k.depth-- }()
    switch t := t.(type) {
    case *Lam:
        pi, ok := a.(*VPi)
        if ok && t.A == nil {
            x, done := k.bind(t.X, pi.A)
            defer done()
            return k.Check(t.Body, pi.B(x))
        }
    case *Pair:
        if sg, ok := a.(*VSigma); ok {
            if err := k.Check(t.L, sg.A); err != nil {
                return err
            }
            return k.Check(t.R, sg.B(k.eval(t.L)))
        }
    }
    b, err := k.Infer(t)
    if err != nil {
        return err
    }
    return k.conv(b, a)
}

```

Una coppia la cui seconda parte ha la lunghezza sbagliata fallisce al cambio di modalità:

```text
check (zero, nil) ⇐ Σ(n : Nat). Vec (succ n)
  check zero ⇐ Nat
    infer zero ⇒ Nat
    conv Nat ≡ Nat
  check nil ⇐ Vec (succ zero)
    infer nil ⇒ Vec zero
    conv Vec zero ≢ Vec (succ zero)
dept: Vec zero and Vec (succ zero) are not convertible
```

## Normalizzazione per valutazione

La **normalizzazione per valutazione** dà a un termine un significato nel linguaggio ospitante e lo rilegge come termine in forma normale. Una λ diventa una chiusura di Go, quindi è il linguaggio ospitante a eseguire ogni passo β. Un valore è una chiusura, una coppia, un sort, un tipo Π o Σ, o un valore neutro con una variabile in testa.

::: algorithm alg:dept-nbe (Normalizzazione per valutazione) {lean="none: the evaluation into closures needs a domain of values, which is not yet defined in Lean"}
Ingressi: un termine $t$ e un valore per ogni variabile libera. Uscita: la forma normale di $t$.

1. Valuta. Una variabile riceve il suo valore, e una costante definita il valore della sua definizione. Una λ diventa una chiusura che valuta il corpo con il suo argomento aggiunto. Per $f\,a$, chiama la chiusura di $f$ sul valore di $a$, oppure costruisci un'applicazione neutra se $f$ non dà una chiusura. Le proiezioni sono analoghe, e un'annotazione $(c : A)$ si valuta come $c$.
2. Rileggi. Per una chiusura, chiamala su una variabile neutra fresca $y$, rileggi il risultato $N$, e restituisci $\lambda y.\,N$; i tipi Π e Σ sono analoghi. Gli altri valori si rileggono parte per parte.
:::

I casi principali della valutazione sono

```go file=examples/F7/dept/nbe.go region=dept-eval
case *Lam:
    var a Value
    if t.A != nil {
        a = Eval(env, t.A)
    }
    return &VLam{t.X, a, func(v Value) Value { return Eval(env.Extend(t.X, v), t.Body) }}
case *App:
    return Apply(Eval(env, t.F), Eval(env, t.Arg))
```

dove `Apply` chiama la chiusura di un `VLam` e costruisce un `NApp` su qualsiasi altro valore. La rilettura `Quote` mantiene l'insieme `used` dei nomi in uso, e i casi per chiusure e applicazioni sono

```go file=examples/F7/dept/nbe.go region=dept-quote
under := func(x string, f func(Value) Value) (string, Term) {
    y := Fresh(used, x)
    used[y] = true
    defer delete(used, y)
    return y, Quote(used, f(&NVar{y}))
}
switch v := v.(type) {
case *VLam:
    var a Term
    if v.A != nil {
        a = Quote(used, v.A)
    }
    y, b := under(v.X, v.F)
    return &Lam{y, a, b}
case *NApp:
    return &App{Quote(used, v.F), Quote(used, v.Arg)}
```

e `Normalize` valuta e poi rilegge. La @fig:dept-nbe segue il primo di questi quattro termini; il terzo mostra una rinominazione che evita la cattura:

```text
(λf x. f (f x)) (λy. succ y)  ⇝  λx. succ (succ x)
λp. (snd p, fst p)  ⇝  λp. (snd p, fst p)
(λx y. x) y  ⇝  λy'. y
fst ((λz. z), w) a  ⇝  a
```

::: figure fig:dept-nbe {fig=f7-dept-nbe width=1.0}
Normalizzazione per valutazione di $(\lambda f\,x.\,f\,(f\,x))\,(\lambda y.\,\mathrm{succ}\,y)$. La valutazione dà una chiusura. La rilettura la chiama su una variabile fresca $x$, che dà il valore neutro $\mathrm{succ}\,(\mathrm{succ}\,x)$, e lo rilegge sotto $\lambda x$.
:::

::: proposition prop:dept-nbe (La normalizzazione per valutazione è corretta) {lean="none: the proof needs a model of normalization by evaluation, which is long"}
Sia $t$ un termine fortemente normalizzante. Allora l'@alg:dept-nbe su $t$, con ogni variabile libera mandata in sé stessa come valore neutro, termina e restituisce la forma normale di $t$ a meno dei nomi delle variabili legate.
:::

::: proof
Rileggi ogni valore $v$ come termine $\lceil v \rceil$. Una chiusura che valuta $b$ in $\rho$ esteso con $x$ è $(\lambda x.\,b)[\rho]$, dove $[\rho]$ mette il termine di $\rho(y)$ al posto di ogni $y$ libera, e gli altri valori si leggono parte per parte. Primo, se la valutazione di $u$ in $\rho$ dà $v$, allora $u[\rho] \twoheadrightarrow \lceil v \rceil$. La dimostrazione è per induzione sulla valutazione, e il suo caso principale è $u = f\,a$ dove $f$ dà una chiusura di $\lambda x.\,b$ in $\sigma$, $a$ dà $w$, e la chiamata dà $v$. Allora $u[\rho] \twoheadrightarrow ((\lambda x.\,b)[\sigma])\,\lceil w \rceil$, un passo β dà $b[\sigma, x := \lceil w \rceil]$, e l'ipotesi induttiva dà $\twoheadrightarrow \lceil v \rceil$. Per $u = (c : A)$ un passo di cancellazione dà $c[\rho]$. Secondo, la rilettura $N$ di $v$ ha $\lceil v \rceil \twoheadrightarrow N$: per una chiusura questa è la prima affermazione sotto $\lambda y$, poiché $(\lambda x.\,b)[\rho] = \lambda y.\,b[\rho, x := y]$ a meno dei nomi legati. E $N$ è normale, poiché un valore neutro ha una variabile in testa. Quindi $t \twoheadrightarrow N$ con $N$ normale, e $N$ è la forma normale di $t$ per confluenza. Per la terminazione, le chiamate di chiusure, le proiezioni di coppie, le annotazioni cancellate e le costanti espanse di un'esecuzione formano una riduzione che parte da $t$, che è finita. Tra due di questi passi l'esecuzione compie un numero limitato di altri passi.
:::

La normalizzazione forte è necessaria: la valutazione calcola prima ogni argomento, quindi su $(\lambda x.\,y)\,\Omega$ non si ferma (@prop:ulc-omega). Il verificatore normalizza solo termini tipati, che sono fortemente normalizzanti per l'@rem:dept-sn-hypothesis, quindi `conv` decide la conversione per la parte 2 del @thm:dept-decidable.

::: check chk:dept-checking
1. Perché la regola di conversione non è guidata dalla sintassi?
2. Di quali tra $\lambda x.\,x$, $x\,y$ e $(\lambda x.\,x : A \to A)$ si può inferire il tipo?
3. Che cosa restituisce la rilettura del valore di $\lambda x.\,x$, se il nome $x$ è in uso?
:::
