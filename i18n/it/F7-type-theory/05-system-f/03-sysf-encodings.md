---
title: "Dati nel Sistema F"
source: content/F7-type-theory/05-system-f/03-sysf-encodings.md
source_hash: "53ac3832"
translator: agent
reviewed_by: ""
---

Il Sistema F non ha tipi base, eppure può definire booleani, numeri, coppie, somme e liste. L'idea è definire un dato attraverso ciò che se ne può fare. Un booleano serve a scegliere tra due valori di qualsiasi tipo, quindi il tipo dei booleani è il tipo delle scelte. Un numero $n$ serve a iterare una funzione $n$ volte, a qualsiasi tipo, quindi un numero è il suo iteratore.

## Le codifiche

::: definition def:sysf-encoding (Codifiche dei dati)
I tipi dei booleani, dei numeri naturali, dei prodotti, delle somme, delle liste e del tipo vuoto sono
$$ \mathrm{Bool} = \forall X.X \to X \to X, \qquad \mathrm{Nat} = \forall X.(X \to X) \to X \to X, \qquad \bot = \forall X.X, $$
$$ \begin{gathered} A \times B = \forall X.(A \to B \to X) \to X, \qquad A + B = \forall X.(A \to X) \to (B \to X) \to X, \\ \mathrm{List}\,A = \forall X.(A \to X \to X) \to X \to X, \end{gathered} $$
dove $X$ non è libera in $A$ né in $B$. I costruttori sono i termini $\mathrm{true}$, $\mathrm{false}$, i numerali $\overline{n} = \Lambda X.\lambda f{:}X \to X.\lambda x{:}X.f^n x$, $\mathrm{succ}$, $\mathrm{pair}$, $\mathrm{inl}$, $\mathrm{inr}$, $\mathrm{nil}$ e $\mathrm{cons}$ della libreria qui sotto. Queste sono le **codifiche impredicative** dei tipi di dati.
:::

::: lean def:sysf-encoding
:::

Il verificatore trova il tipo di ogni voce della libreria, e `sysf -defs` stampa i tipi, per esempio $\mathrm{pair} : \forall A.\forall B.A \to B \to A \times B$ e $\mathrm{map} : \forall A.\forall B.(A \to B) \to \mathrm{List}\,A \to \mathrm{List}\,B$:

```go file=examples/F7/sysf/encode.go region=sysf-encode
// Defs is the library of encodings. An entry may use the names before it.
var Defs = [][2]string{
    {"id", "ΛX.λx:X.x"},
    {"true", "ΛX.λx:X.λy:X.x"},
    {"false", "ΛX.λx:X.λy:X.y"},
    {"not", "λb:Bool.b [Bool] false true"},
    {"succ", "λn:Nat.ΛX.λf:X → X.λx:X.f (n [X] f x)"},
    {"add", "λm:Nat.λn:Nat.m [Nat] succ n"},
    {"mul", "λm:Nat.λn:Nat.m [Nat] (add n) 0"},
    {"iszero", "λn:Nat.n [Bool] (λb:Bool.false) true"},
    {"pair", "ΛA.ΛB.λa:A.λb:B.ΛX.λk:A → B → X.k a b"},
    {"fst", "ΛA.ΛB.λp:A × B.p [A] (λa:A.λb:B.a)"},
    {"snd", "ΛA.ΛB.λp:A × B.p [B] (λa:A.λb:B.b)"},
    {"inl", "ΛA.ΛB.λa:A.ΛX.λf:A → X.λg:B → X.f a"},
    {"inr", "ΛA.ΛB.λb:B.ΛX.λf:A → X.λg:B → X.g b"},
    {"case", "ΛA.ΛB.ΛC.λs:A + B.λf:A → C.λg:B → C.s [C] f g"},
    {"step", "λp:Nat × Nat.pair [Nat] [Nat] (snd [Nat] [Nat] p) (succ (snd [Nat] [Nat] p))"},
    {"pred", "λn:Nat.fst [Nat] [Nat] (n [Nat × Nat] step (pair [Nat] [Nat] 0 0))"},
    {"nil", "ΛA.ΛX.λc:A → X → X.λn:X.n"},
    {"cons", "ΛA.λh:A.λt:List A.ΛX.λc:A → X → X.λn:X.c h (t [X] c n)"},
    {"map", "ΛA.ΛB.λf:A → B.λl:List A.l [List B] (λa:A.λr:List B.cons [B] (f a) r) (nil [B])"},
    {"append", "ΛA.λk:List A.λl:List A.k [List A] (cons [A]) l"},
    {"rev", "ΛA.λl:List A.l [List A → List A] (λa:A.λk:List A → List A.λr:List A.k (cons [A] a r)) (λr:List A.r) (nil [A])"},
    {"twice", "ΛA.λl:List A.append [A] l l"},
    {"exfalso", "ΛA.λe:∀X.X.e [A]"},
}
```

Ogni tipo dice come vengono usati i suoi dati. Un elemento $p$ di $A \times B$ prende una funzione $k : A \to B \to X$ e le passa le due componenti, quindi $\mathrm{fst}$ passa $\lambda a.\lambda b.a$. Un elemento di $A + B$ prende due funzioni e ne chiama una, quindi l'analisi per casi $\mathrm{case}$ le passa soltanto. La lista $[a_1, a_2, a_3]$, costruita con $\mathrm{cons}$ e $\mathrm{nil}$, ha forma normale $\Lambda X.\lambda c.\lambda n.c\,a_1\,(c\,a_2\,(c\,a_3\,n))$, con i tipi omessi: il fold della lista con $c$ al posto di $\mathrm{cons}$ e $n$ al posto di $\mathrm{nil}$. I passi
$$ \mathrm{fst}\,[A]\,[B]\,(\mathrm{pair}\,[A]\,[B]\,a\,b) \twoheadrightarrow_\beta a, \qquad \mathrm{case}\,[A]\,[B]\,[C]\,(\mathrm{inl}\,[A]\,[B]\,a)\,f\,g \twoheadrightarrow_\beta f\,a $$
sono le riduzioni delle deviazioni del Capitolo 3, eseguite con $\beta$ e $\beta\forall$. Il tipo vuoto $\bot$ ha l'eliminatore $\mathrm{exfalso} : \forall A.\bot \to A$, che applica il suo argomento ad $A$.

## Booleani e numeri

Un termine del Sistema F è in forma normale quando non contiene redex. Come nel @lem:cuho-normal-shape, un termine in forma normale è $\lambda x{:}A.N$, $\Lambda X.N$, oppure $x\,P_1 \cdots P_k$ con ogni $P_i$ un termine in forma normale o un tipo $[B]$. Se la testa di un'applicazione non è una variabile, è una $\lambda$ o una $\Lambda$ applicata a qualcosa. In un termine tipato una $\lambda$ è applicata solo a termini e una $\Lambda$ solo a tipi, quindi questo è un redex.

::: proposition prop:sysf-booleans (Booleani e numeri chiusi in forma normale)
1. I termini chiusi in forma normale del tipo $\mathrm{Bool}$ sono $\mathrm{true}$ e $\mathrm{false}$.
2. I termini chiusi in forma normale del tipo $\mathrm{Nat}$ sono i numerali $\overline{n}$ per $n \ge 0$ e $\Lambda X.\lambda f{:}X \to X.f$.
:::

::: proof
Un termine chiuso in forma normale non è una variabile applicata ad argomenti, perché la sua testa sarebbe libera. Quindi un termine chiuso in forma normale di un tipo $\forall X.A$ è $\Lambda X.N$ con $\vdash N : A$, e uno di un tipo $A \to B$ è $\lambda x{:}A.N$, per l'unicità dei tipi.

1. Un termine chiuso in forma normale di $\mathrm{Bool}$ è $\Lambda X.\lambda x{:}X.N$ con $x : X \vdash N : X \to X$ e $N$ normale. Se $N$ fosse $x\,P_1 \cdots P_k$, allora $k = 0$ e $N$ avrebbe tipo $X$, che non è $X \to X$. Quindi $N = \lambda y{:}X.N'$ con $x : X, y : X \vdash N' : X$, e $N'$ è $x$ oppure $y$, poiché una $\lambda$ o una $\Lambda$ non ha tipo $X$ e nessuna delle due variabili prende argomenti.
2. Un termine chiuso in forma normale di $\mathrm{Nat}$ è $\Lambda X.\lambda f{:}X \to X.N$ con $f : X \to X \vdash N : X \to X$. O $N = f$, oppure $N = \lambda x{:}X.N'$ con $f : X \to X, x : X \vdash N' : X$. Nel secondo caso $N'$ è una variabile applicata ad argomenti, e per induzione su $N'$ è $x$ oppure $f\,N''$ per un tale $N''$, quindi $N' = f^n x$ per un certo $n$.
:::

::: lean prop:sysf-booleans
:::

Con il teorema di Girard del Capitolo 6 ogni termine chiuso ha una forma normale, e con il @thm:sysf-church-rosser questa forma è unica. Quindi ogni termine chiuso di $\mathrm{Bool}$ si riduce a esattamente uno tra $\mathrm{true}$ e $\mathrm{false}$.

::: proposition prop:sysf-numerals (Aritmetica dei numerali)
Per tutti i tipi $A$, i termini chiusi $f : A \to A$ e $a : A$, e tutti $m, n \ge 0$:
1. $\overline{n}\,[A]\,f\,a \twoheadrightarrow_\beta f^n a$;
2. $\mathrm{succ}\,\overline{n} \twoheadrightarrow_\beta \overline{n + 1}$, $\mathrm{add}\,\overline{m}\,\overline{n} \twoheadrightarrow_\beta \overline{m + n}$ e $\mathrm{mul}\,\overline{m}\,\overline{n} \twoheadrightarrow_\beta \overline{m n}$;
3. $\mathrm{iszero}\,\overline{0} \twoheadrightarrow_\beta \mathrm{true}$ e $\mathrm{iszero}\,\overline{n + 1} \twoheadrightarrow_\beta \mathrm{false}$.
:::

::: proof
1. Un passo $\beta\forall$ e due passi $\beta$.
2. $\mathrm{succ}\,\overline{n}$ si riduce a $\Lambda X.\lambda f.\lambda x.f\,(\overline{n}\,[X]\,f\,x)$, e la parte 1 sotto i legatori dà $\overline{n + 1}$. Per la parte 1, $\mathrm{add}\,\overline{m}\,\overline{n} \twoheadrightarrow_\beta \mathrm{succ}^m\,\overline{n}$, che si riduce a $\overline{m + n}$ per la prima affermazione, usata $m$ volte. Allo stesso modo $\mathrm{mul}\,\overline{m}\,\overline{n} \twoheadrightarrow_\beta (\mathrm{add}\,\overline{n})^m\,\overline{0}$, che si riduce a $\overline{m n}$ per induzione su $m$.
3. Per la parte 1, $\mathrm{iszero}\,\overline{n} \twoheadrightarrow_\beta (\lambda b{:}\mathrm{Bool}.\mathrm{false})^n\,\mathrm{true}$, che è $\mathrm{true}$ per $n = 0$ e si riduce a $\mathrm{false}$ altrimenti.
:::

::: lean prop:sysf-numerals
:::

I numerali del Capitolo 2 hanno tipo $N_A = (A \to A) \to A \to A$ per un $A$ fissato, e la @prop:stlc-no-predecessor ha mostrato che il predecessore non è definibile su di essi. Nel Sistema F un solo numerale si usa a ogni tipo, e una funzione su $\mathrm{Nat}$ può iterare su un tipo costruito a partire da $\mathrm{Nat}$ stesso. Il predecessore itera sulle coppie: da $(0, 0)$, il passo $(a, b) \mapsto (b, b + 1)$ applicato $n$ volte dà $(n - 1, n)$ per $n \ge 1$, e la prima componente è il risultato.

::: proposition prop:sysf-predecessor (Predecessore)
$\mathrm{pred}\,\overline{0} \twoheadrightarrow_\beta \overline{0}$, e $\mathrm{pred}\,\overline{n + 1} \twoheadrightarrow_\beta \overline{n}$ per tutti $n \ge 0$.
:::

::: proof
Scriviamo $\langle a, b \rangle$ per $\mathrm{pair}\,[\mathrm{Nat}]\,[\mathrm{Nat}]\,a\,b$, e $\mathrm{snd}$ e $\mathrm{fst}$ per le loro istanze con i tipi $\mathrm{Nat}$, $\mathrm{Nat}$. Se $p \twoheadrightarrow_\beta \langle \overline{a}, \overline{b} \rangle$, allora $\mathrm{step}\,p \twoheadrightarrow_\beta \langle \mathrm{snd}\,p, \mathrm{succ}\,(\mathrm{snd}\,p) \rangle \twoheadrightarrow_\beta \langle \overline{b}, \overline{b + 1} \rangle$ per la @prop:sysf-numerals. Per induzione su $k$, $\mathrm{step}^k \langle \overline{0}, \overline{0} \rangle$ si riduce a $\langle \overline{0}, \overline{0} \rangle$ per $k = 0$ e a $\langle \overline{k - 1}, \overline{k} \rangle$ per $k \ge 1$. Ora $\mathrm{pred}\,\overline{n} \twoheadrightarrow_\beta \mathrm{fst}\,(\overline{n}\,[\mathrm{Nat} \times \mathrm{Nat}]\,\mathrm{step}\,\langle \overline{0}, \overline{0} \rangle) \twoheadrightarrow_\beta \mathrm{fst}\,(\mathrm{step}^n \langle \overline{0}, \overline{0} \rangle)$ per la parte 1 della @prop:sysf-numerals, e $\mathrm{fst}$ prende la prima componente.
:::

::: lean prop:sysf-predecessor
:::

Il comando `sysf -norm "pred 3"` riduce il termine in ordine normale e stampa:

```text
type      Nat
typed     59 steps: 36 β, 23 β∀; normal true
typed nf  ΛX.λf:X → X.λx:X.f (f x)
erased    36 steps in normal order; normal true
value     2
```

Legge il valore dalla forma normale usando il suo tipo. La @fig:sysf-pred mostra i conteggi per $n = 0, \dots, 10$: ogni unità di $n$ costa $10$ passi $\beta$ e $6$ passi $\beta\forall$. Quindi il predecessore di questa codifica richiede un tempo lineare in $n$, mentre sul tipo induttivo dei numeri di F4 è un passo del ricursore.

::: figure fig:sysf-pred {fig=f7-sysf-pred width=1.0}
I passi di riduzione di $\mathrm{pred}\,\overline{n}$ in ordine normale per $n = 0, \dots, 10$, da `sysf -norm`: tutti i passi del termine tipato, e i suoi passi $\beta$, che coincidono con i passi del termine cancellato. Da $n = 1$ in poi, il conteggio tipato è $16 n + 11$ e quello cancellato è $10 n + 6$.
:::

Le funzioni che il Sistema F definisce su $\mathrm{Nat}$ vanno ben oltre i polinomi estesi del @thm:stlc-schwichtenberg: la funzione di Ackermann è definibile, con un'iterazione sul tipo $\mathrm{Nat} \to \mathrm{Nat}$. Il Capitolo 6 dice quali funzioni sono definibili.

::: check chk:sysf-encodings
1. Scrivi $\mathrm{and} : \mathrm{Bool} \to \mathrm{Bool} \to \mathrm{Bool}$ con una sola istanza del primo argomento.
2. Perché $\Lambda X.\lambda f{:}X \to X.f$ non è un numerale, e come quale numerale si comporta?
3. Quale termine della libreria è $[a, b]$ nella codifica delle liste, e quanto vale $\mathrm{append}\,[A]\,[a]\,[b]$ in forma normale?
:::
