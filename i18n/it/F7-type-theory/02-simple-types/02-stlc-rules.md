---
title: Il λ-calcolo con tipi semplici
source: content/F7-type-theory/02-simple-types/02-stlc-rules.md
source_hash: "9f6cb212"
translator: agent
reviewed_by: ""
---

Questa sezione definisce i tipi semplici, i contesti di tipizzazione e il giudizio di tipizzazione, con le tre regole che lo derivano. Presenta le regole in due stili, alla Church, con un tipo su ogni variabile legata, e alla Curry, con termini non tipati, e si conclude con prodotti e somme.

## Tipi e contesti

::: definition def:stlc-type (Tipo semplice)
Fissiamo un insieme di tipi base $o, o', o'', \dots$ e un insieme di variabili di tipo $\alpha, \beta, \gamma, \dots$; entrambi sono atomi. I **tipi semplici** sono le espressioni costruite con queste due regole.

1. Ogni atomo è un tipo semplice.
2. Se $A$ e $B$ sono tipi semplici, allora $A \to B$ è un tipo semplice.

$A \to B$ è il tipo delle funzioni da $A$ a $B$. La freccia si raggruppa a destra: $A \to B \to C$ è $A \to (B \to C)$, il tipo delle funzioni che prendono un argomento di tipo $A$ e restituiscono una funzione di tipo $B \to C$.
:::

::: lean def:stlc-type
:::

I tipi semplici sono costruiti come le formule della logica proposizionale, con gli atomi come variabili proposizionali e la freccia come unico connettivo. Perciò un enunciato su tutti i tipi si dimostra per [[induction-on-formulas|induzione sulle formule]]. Un tipo è un albero, e due tipi sono uguali quando sono lo stesso albero. I tipi base rappresentano insiemi dati, come il tipo `Nat` di Lean, e le variabili di tipo rappresentano un tipo qualsiasi; sono necessarie nella @sec:stlc-inference, dove si calcola il tipo di un termine.

::: definition def:stlc-context (Contesto di tipizzazione)
Un **contesto di tipizzazione** è una lista finita $\Gamma = x_1 : A_1, \dots, x_n : A_n$ di variabili con tipi, in cui le variabili $x_1, \dots, x_n$ sono diverse tra loro. L'insieme $\{ x_1, \dots, x_n \}$ è il dominio $\operatorname{dom}(\Gamma)$ di $\Gamma$. Per una variabile $x \notin \operatorname{dom}(\Gamma)$, il contesto $\Gamma, x : A$ è $\Gamma$ con $x : A$ aggiunto in fondo. Il contesto vuoto non si scrive: $\vdash M : A$ significa $\emptyset \vdash M : A$.
:::

::: lean def:stlc-context
:::

Un contesto elenca i tipi delle variabili libere di un termine, come le ipotesi di una dimostrazione in deduzione naturale elencano le formule che la dimostrazione assume. L'ordine della lista non conta per le regole seguenti, poiché ogni variabile compare una sola volta.

## Le regole

I termini nello stile di Church sono i λ-termini puri della @def:ulc-term con un tipo su ogni variabile legata:
$$ M, N ::= x \mid \lambda x{:}A.M \mid M N. $$
Le variabili libere, l'α-equivalenza, la sostituzione e la β-riduzione sono come nel Capitolo 1, e il tipo su una $\lambda$ resta dov'è: $(\lambda x{:}A.M)N \to_\beta M[x := N]$. Rinominare una variabile legata ne conserva il tipo, quindi $\lambda x{:}A.x =_\alpha \lambda y{:}A.y$. I termini nello stile di Curry sono proprio i λ-termini puri del Capitolo 1.

::: definition def:stlc-typing (Giudizio di tipizzazione)
Un **giudizio di tipizzazione** è un enunciato $\Gamma \vdash M : A$, che si legge «$M$ ha tipo $A$ nel contesto $\Gamma$». Un giudizio è derivabile nel **λ-calcolo con tipi semplici** nello stile di Church se è la conclusione di un albero finito costruito con le tre regole
$$ \begin{gathered} \dfrac{}{\Gamma \vdash x : A}\ \mathrm{var}\ (x : A \text{ in } \Gamma) \qquad \dfrac{\Gamma, x : A \vdash M : B}{\Gamma \vdash \lambda x{:}A.M : A \to B}\ {\to}\mathrm{I} \\[1ex] \dfrac{\Gamma \vdash M : A \to B \quad \Gamma \vdash N : A}{\Gamma \vdash M N : B}\ {\to}\mathrm{E} \end{gathered} $$
dove in ${\to}\mathrm{I}$ la variabile $x$ non appartiene a $\operatorname{dom}(\Gamma)$. Un tale albero è una derivazione di tipizzazione. Nello stile di Curry, $M$ e $N$ sono λ-termini puri, e la regola ${\to}\mathrm{I}$ conclude $\Gamma \vdash \lambda x.M : A \to B$ da $\Gamma, x : A \vdash M : B$. Un termine $M$ è tipabile se $\Gamma \vdash M : A$ è derivabile per un certo $\Gamma$ e un certo $A$.
:::

::: lean def:stlc-typing
:::

Il giudizio $\Gamma \vdash M : A$ usa il segno $\vdash$ di F2, dove $\Gamma \vdash \varphi$ dice che $\varphi$ è derivabile da $\Gamma$. La coincidenza non è casuale. Se si cancellano i termini da una derivazione di tipizzazione, le regole diventano le regole di F2 per l'implicazione: var è un'assunzione, ${\to}\mathrm{I}$ è l'introduzione di $\to$ e ${\to}\mathrm{E}$ è il *modus ponens*. I nomi delle regole vengono da lì, e il Capitolo 3 tratta questa corrispondenza.

La condizione $x \notin \operatorname{dom}(\Gamma)$ in ${\to}\mathrm{I}$ non costa nulla, poiché i termini si considerano a meno di α-equivalenza: la variabile legata di $\lambda x{:}A.M$ si può rinominare con una variabile fuori da $\operatorname{dom}(\Gamma)$ prima di applicare la regola. Quindi $x : o \vdash \lambda x{:}o \to o.x : (o \to o) \to o \to o$ si deriva come giudizio per $\lambda x'{:}o \to o.x'$.

La @fig:stlc-rules espone le tre regole. Ogni regola ha una sola forma di termine sotto la linea, così l'ultima regola di una derivazione di $\Gamma \vdash M : A$ è determinata dalla forma di $M$. Le regole sono dirette dalla sintassi. È questo che rende il verificatore di F4 un algoritmo. Per trovare il tipo di $M$, applica l'unica regola che si adatta a $M$, e trova i tipi delle parti di $M$ nello stesso modo.

::: figure fig:stlc-rules {fig=f7-stlc-rules width=1.0}
Le tre regole del λ-calcolo con tipi semplici. Ogni casella ha le premesse sopra la linea e la conclusione sotto. La forma del termine nella conclusione, una variabile, una $\lambda$ o un'applicazione, sceglie la regola; il tipo della conclusione si costruisce dai tipi delle premesse.
:::

Ecco la derivazione di $\vdash \lambda f{:}o \to o.\lambda x{:}o.f(f x) : (o \to o) \to o \to o$, con $\Gamma$ per il contesto $f : o \to o, x : o$:
$$ \dfrac{\dfrac{\dfrac{\dfrac{}{\Gamma \vdash f : o \to o}\ \mathrm{var} \qquad \dfrac{\dfrac{}{\Gamma \vdash f : o \to o}\ \mathrm{var} \quad \dfrac{}{\Gamma \vdash x : o}\ \mathrm{var}}{\Gamma \vdash f x : o}\ {\to}\mathrm{E}}{\Gamma \vdash f(f x) : o}\ {\to}\mathrm{E}}{f : o \to o \vdash \lambda x{:}o.f(f x) : o \to o}\ {\to}\mathrm{I}}{\vdash \lambda f{:}o \to o.\lambda x{:}o.f(f x) : (o \to o) \to o \to o}\ {\to}\mathrm{I} $$
Leggendola dal basso, ogni passo applica l'unica regola che si adatta al termine. La regola ${\to}\mathrm{I}$ si usa due volte, per le due $\lambda$, e sposta $f$ e $x$ nel contesto; poi viene ${\to}\mathrm{E}$ per ogni applicazione, e var per ogni variabile. La derivazione ha la forma dell'albero del termine, come mostra la @fig:stlc-opening.

::: algorithm alg:stlc-check (Verifica dei tipi nello stile di Church)
Ingressi: un contesto $\Gamma$ e un termine $M$ nello stile di Church. Uscita: una derivazione di $\Gamma \vdash M : A$ per un certo $A$, oppure la regola che non riesce.

1. Se $M$ è una variabile $x$, cerca $x$ in $\Gamma$. Se $x : A$ è in $\Gamma$, la derivazione è la regola var con conclusione $\Gamma \vdash x : A$; altrimenti l'algoritmo fallisce in var.
2. Se $M = \lambda x{:}A.P$, trova una derivazione di $\Gamma, x : A \vdash P : B$ con questo algoritmo, rinominando prima $x$ se è in $\operatorname{dom}(\Gamma)$. Aggiungi sotto di essa la regola ${\to}\mathrm{I}$, con conclusione $\Gamma \vdash M : A \to B$.
3. Se $M = P Q$, trova le derivazioni di $\Gamma \vdash P : C$ e $\Gamma \vdash Q : A$. Se $C$ non è un tipo freccia, oppure $C = A' \to B$ con $A' \ne A$, l'algoritmo fallisce in ${\to}\mathrm{E}$. Altrimenti metti le due derivazioni sopra la regola ${\to}\mathrm{E}$, con conclusione $\Gamma \vdash P Q : B$.
:::

::: lean alg:stlc-check
:::

La funzione `Check` del pacchetto è questo algoritmo. Mantiene il contesto come una lista in cui una voce successiva nasconde una precedente con lo stesso nome, con lo stesso effetto della rinomina nel passo 2. Perciò un contesto stampato può ripetere un nome, e la voce che conta è quella successiva. Ogni errore indica il nome della regola che non riesce e i tipi che non si adattano.

```go file=examples/F7/stlc/check.go region=stlc-check
// Check finds the type of m in the context g and returns its derivation, or
// an error that names the first rule that cannot be applied.
func Check(g Context, m *Term) (*Deriv, error) {
    d := &Deriv{Ctx: g, Term: m}
    switch m.Kind {
    case Var:
        a, ok := g.lookup(m.Name)
        if !ok {
            return nil, fmt.Errorf("(var) %s is not in the context", m.Name)
        }
        d.Rule, d.Type = "var", a
    case Lam:
        p, err := Check(g.extend(m.Name, m.Ann), m.M)
        if err != nil {
            return nil, err
        }
        d.Rule, d.Type, d.Premises = "→I", Fn(m.Ann, p.Type), []*Deriv{p}
    case App:
        p, err := Check(g, m.M)
        if err != nil {
            return nil, err
        }
        q, err := Check(g, m.N)
        if err != nil {
            return nil, err
        }
        if p.Type.Kind != Arrow {
            return nil, fmt.Errorf("(→E) %s has type %s, not a function type", m.M, p.Type)
        }
        if !TEqual(p.Type.L, q.Type) {
            return nil, fmt.Errorf("(→E) %s needs an argument of type %s, but %s has type %s",
                m.M, p.Type.L, m.N, q.Type)
        }
        d.Rule, d.Type, d.Premises = "→E", p.Type.R, []*Deriv{p, q}
```

`ExampleCheck` verifica il termine della @fig:stlc-opening e due termini senza tipo. La derivazione viene stampata con la conclusione per prima e ogni premessa sotto la sua conclusione, con un passo di rientro, e il nome della regola tra parentesi all'inizio di ogni riga:

```text
(→I) ⊢ λf:o → o.λx:o.f(fx) : (o → o) → o → o
  (→I) f:o → o ⊢ λx:o.f(fx) : o → o
    (→E) f:o → o, x:o ⊢ f(fx) : o
      (var) f:o → o, x:o ⊢ f : o → o
      (→E) f:o → o, x:o ⊢ fx : o
        (var) f:o → o, x:o ⊢ f : o → o
        (var) f:o → o, x:o ⊢ x : o
 <nil>
(→E) x has type o, not a function type
(→E) x needs an argument of type o, but x has type o → o
```

La riga `<nil>` è l'errore vuoto del primo termine. Le ultime due righe sono gli errori per $\lambda x{:}o.x x$ e $\lambda x{:}o \to o.x x$. Qualunque sia il tipo assegnato a $x$, si verifica uno di questi due errori, come ha sostenuto la @sec:stlc-why. Il comando `stlc` del pacchetto esegue il verificatore su un termine scritto da te, quindi `go run ./F7/stlc/cmd/stlc 'λf:o->o.λx:o.f(fx)'`, eseguito in `examples`, stampa la derivazione qui sopra.

## Church e Curry

Nello stile di Church un termine porta i tipi delle sue variabili legate, e la @prop:stlc-unique-type nella sezione seguente dimostra che ne ha al massimo uno in un dato contesto. Nello stile di Curry un termine può avere molti tipi. La cancellazione $|M|$ di un termine $M$ nello stile di Church è il termine puro che si ottiene togliendo i tipi: $|x| = x$, $|\lambda x{:}A.M| = \lambda x.|M|$ e $|M N| = |M|\,|N|$. Una derivazione nello stile di Church diventa una derivazione nello stile di Curry quando si cancella ogni termine che contiene, poiché le regole corrispondono una a una. Viceversa, una derivazione nello stile di Curry di $\Gamma \vdash P : A$ dà un termine $M$ nello stile di Church con $|M| = P$ e $\Gamma \vdash M : A$: scrivi su ogni $\lambda x$ di $P$ il tipo che la regola ${\to}\mathrm{I}$ della derivazione assegna a $x$. Perciò i giudizi nello stile di Curry sono le cancellazioni di quelli nello stile di Church.

La @fig:stlc-church-curry mostra un termine in entrambi gli stili. Il termine nello stile di Curry ha tipo $\alpha \to \beta \to \alpha$, con variabili di tipo, e ogni suo tipo è della forma $A \to B \to A$. Lean lavora nello stile di Church: in `fun (x : Nat) => x` il tipo della variabile legata fa parte del termine. Lean permette però anche di ometterlo, come in `fun x => x + 1`, e allora l'elaboratore trova il tipo, come fa la @sec:stlc-inference per i termini nello stile di Curry. Il Capitolo 5 aggiunge i tipi $\forall \alpha.\,A$ che permettono a un solo termine nello stile di Church di valere come identità per tutti i tipi $A \to A$.

::: figure fig:stlc-church-curry {fig=f7-stlc-church-curry width=1.0}
Un termine in due stili. A sinistra, nello stile di Church, $\lambda x{:}o.\lambda y{:}o \to o.x$ ha esattamente un tipo, $o \to (o \to o) \to o$. A destra, la sua cancellazione $\lambda x.\lambda y.x$ nello stile di Curry ha il tipo più generale $\alpha \to \beta \to \alpha$, il suo tipo principale nel senso della @sec:stlc-inference. Ognuno dei suoi tipi si ottiene assegnando tipi a $\alpha$ e $\beta$. Il tipo di Church a sinistra è il caso $\alpha := o$, $\beta := o \to o$.
:::

## Prodotti e somme

Due forme di tipo in più, $A \times B$ e $A + B$, aggiungono le coppie e la scelta tra due casi. Sono i tipi `A × B` e `A ⊕ B` di Lean (`Prod` e `Sum`), e nel Capitolo 3 diventano la congiunzione e la disgiunzione. I termini sono
$$ M ::= \dots \mid \langle M, N \rangle \mid \operatorname{fst} M \mid \operatorname{snd} M \mid \operatorname{inl}_B M \mid \operatorname{inr}_A M \mid \operatorname{case} M \operatorname{of} \operatorname{inl} x \Rightarrow N_1 \mid \operatorname{inr} y \Rightarrow N_2, $$
dove nell'ultima forma $x$ è legata in $N_1$ e $y$ in $N_2$. Le regole sono
$$ \dfrac{\Gamma \vdash M : A \quad \Gamma \vdash N : B}{\Gamma \vdash \langle M, N \rangle : A \times B}\ {\times}\mathrm{I} \qquad \dfrac{\Gamma \vdash M : A \times B}{\Gamma \vdash \operatorname{fst} M : A}\ {\times}\mathrm{E}_1 \qquad \dfrac{\Gamma \vdash M : A \times B}{\Gamma \vdash \operatorname{snd} M : B}\ {\times}\mathrm{E}_2 $$
$$ \begin{gathered} \dfrac{\Gamma \vdash M : A}{\Gamma \vdash \operatorname{inl}_B M : A + B}\ {+}\mathrm{I}_1 \qquad \dfrac{\Gamma \vdash M : B}{\Gamma \vdash \operatorname{inr}_A M : A + B}\ {+}\mathrm{I}_2 \\[8pt] \dfrac{\Gamma \vdash M : A + B \quad \Gamma, x : A \vdash N_1 : C \quad \Gamma, y : B \vdash N_2 : C}{\Gamma \vdash \operatorname{case} M \operatorname{of} \operatorname{inl} x \Rightarrow N_1 \mid \operatorname{inr} y \Rightarrow N_2 : C}\ {+}\mathrm{E} \end{gathered} $$
e ci sono altri quattro passi di riduzione, uno per ogni modo di smontare ciò che l'introduzione ha costruito:
$$ \begin{gathered} \operatorname{fst} \langle M, N \rangle \to M, \qquad \operatorname{snd} \langle M, N \rangle \to N, \\ \operatorname{case} (\operatorname{inl}_B M) \operatorname{of} \operatorname{inl} x \Rightarrow N_1 \mid \operatorname{inr} y \Rightarrow N_2 \to N_1[x := M], \end{gathered} $$
e lo stesso con $\operatorname{inr}_A M$ e $N_2[y := M]$. Il tipo $B$ su $\operatorname{inl}_B M$ è l'altra metà della somma, che il termine $M$ non mostra; con esso, ogni termine nello stile di Church ha di nuovo al massimo un tipo. Il prodotto lega più della somma, ed entrambi legano più della freccia, così $o \times o \to o + o$ è $(o \times o) \to (o + o)$.

Il lettore del pacchetto accetta queste forme, con `inl[B] M` per $\operatorname{inl}_B M$, e `Check` ha un caso per ogni regola. `ExampleParse` verifica la funzione che scambia le due metà di una coppia e la funzione che scambia i due lati di una somma:

```text
λp:o × o.⟨snd p, fst p⟩ : o × o → o × o <nil>
λs:o + o.case s of inl x ⇒ inr[o] x | inr y ⇒ inl[o] y : o + o → o + o <nil>
```

I teoremi di questo capitolo sono enunciati e dimostrati solo per la freccia, che porta le idee. L'@exr:stlc-products estende le dimostrazioni della @sec:stlc-properties e della @sec:stlc-tait ai prodotti.

::: check chk:stlc-rules
1. Scrivi la derivazione di tipizzazione di $\vdash \lambda x{:}o.\lambda y{:}o \to o.y x : o \to (o \to o) \to o$.
2. Quali dei giudizi $x : o \to o \vdash x x : o$, $\ f : o \to o \vdash \lambda x{:}o.f x : o \to o$ e $\ \vdash \lambda x{:}o.\lambda x{:}o \to o.x : o \to (o \to o) \to o$ sono derivabili?
3. Indica un termine $M$ nello stile di Church con $|M| = \lambda x.x$ e $\vdash M : (o \to o) \to o \to o$.
:::
