---
title: Che cosa calcolano i termini tipati
source: content/F7-type-theory/02-simple-types/07-stlc-expressive.md
source_hash: "4c06b93a"
translator: agent
reviewed_by: ""
---

Il calcolo non tipato calcola ogni funzione calcolabile. Questa sezione si chiede che cosa calcoli quello tipato, con i numeri codificati come numerali di Church di un tipo. La risposta è una classe ristretta: somme, prodotti e un test per lo zero, e nessun predecessore. La sezione termina con il motivo di questo divario, un argomento diagonale a cui nessun calcolo totale sfugge, e con il passo al sistema T di Gödel, che aggiunge un ricursore.

## Numerali su un tipo

Il numerale di Church di $n$ sul tipo $A$ è il termine nello stile di Church
$$ \overline{n}_A = \lambda f{:}A \to A.\lambda x{:}A.f^n x, $$
di tipo $N_A = (A \to A) \to A \to A$, dove $f^n x$ è $f$ applicata $n$ volte a $x$, come nella sezione Link alla fine del Capitolo 1. La sua cancellazione è il numerale non tipato $\overline{n}$. Come nella @sec:stlc-weak, $N$ è $N_o$, e il termine $2_A$ di quella sezione è $\overline{2}_A$. Scriviamo $\overline{n}$ per $\overline{n}_o$ quando il tipo è chiaro.

Una funzione $f : \mathbb{N}^k \to \mathbb{N}$ è definibile in $N$ se qualche termine chiuso $F$ con $\vdash F : N \to \cdots \to N \to N$, con $k$ argomenti di tipo $N$, soddisfa
$$ F\,\overline{n_1} \cdots \overline{n_k} =_\beta \overline{f(n_1, \dots, n_k)} $$
per tutti $n_1, \dots, n_k \in \mathbb{N}$. Per il @thm:stlc-strong-normalization e il teorema di Church-Rosser, il membro di sinistra ha una sola forma normale, ed è un termine chiuso in forma normale del tipo $N$. Il lemma che segue elenca questi termini.

::: lemma lem:stlc-closed-normal (Termini chiusi in forma normale di tipo N)
I termini chiusi in forma normale nello stile di Church del tipo $N = (o \to o) \to o \to o$ sono i numerali $\overline{n}$ per $n \ge 0$ e il termine $\lambda f{:}o \to o.f$.
:::

::: proof
Un termine in forma normale che non è un'astrazione è un'applicazione $y\,M_1 \cdots M_m$ con una variabile $y$ in testa, dato che una $\lambda$ in testa darebbe un redex. Un termine chiuso non ha variabili libere, quindi un termine chiuso in forma normale è un'astrazione e, per la @prop:stlc-generation, è $\lambda f{:}o \to o.P$ con $f : o \to o \vdash P : o \to o$ e $P$ in forma normale. Se $P$ non è un'astrazione, allora $P = y\,P_1 \cdots P_m$ con $y = f$, l'unica variabile nel contesto; poiché $f$ ha tipo $o \to o$ e $P$ ha lo stesso tipo, $m = 0$ e $P = f$. Se $P = \lambda x{:}o.Q$, allora $Q$ è in forma normale, di tipo $o$ nel contesto $f : o \to o, x : o$, e $Q$ non è un'astrazione perché $o$ non è un tipo freccia. Quindi $Q = y\,Q_1 \cdots Q_m$. Se $y = x$, allora $m = 0$, perché $x$ ha tipo $o$. Se $y = f$, allora $m = 1$ e $Q = f\,Q_1$, con $Q_1$ dello stesso tipo di $Q$. Per induzione sulla dimensione di $Q$, $Q = f^n x$ per un certo $n$, e $\lambda f{:}o \to o.\lambda x{:}o.f^n x = \overline{n}$.
:::

::: lean lem:stlc-closed-normal
:::

Il termine $\lambda f{:}o \to o.f$ è la forma η-ridotta di $\overline{1}$, e non è un numerale. Più avanti avrà un ruolo.

## Tre funzioni definibili

L'addizione, la moltiplicazione e un test per lo zero sono definibili in $N$:
$$ \begin{aligned} \mathit{add} &= \lambda m{:}N.\lambda n{:}N.\lambda f{:}o \to o.\lambda x{:}o.m\,f\,(n\,f\,x), \\ \mathit{mul} &= \lambda m{:}N.\lambda n{:}N.\lambda f{:}o \to o.m\,(n\,f), \\ \mathit{zero} &= \lambda n{:}N.\lambda f{:}o \to o.\lambda x{:}o.n\,(\lambda y{:}o.x)\,(f\,x). \end{aligned} $$
La somma applica $f$ $n$ volte e poi ancora $m$ volte, e il prodotto applica $n\,f$ $m$ volte. Il test applica la funzione costante $\lambda y.x$ a $f x$, $n$ volte: se $n = 0$ il risultato è $f x$, il numerale $1$, altrimenti è $x$, il numerale $0$. `ExampleValue` controlla i tipi e calcola i valori su $0, \dots, 3$, con una riga per ogni primo argomento. `Value` applica il termine cancellato a numerali non tipati, normalizza in ordine normale e legge il risultato come un numerale.

```go file=examples/F7/stlc/expressive.go region=stlc-value
// Value applies the closed term m to the numerals of args, normalizes the
// result in normal order, and reads the normal form as a numeral. It gives
// false if there is no normal form within limit steps or the normal form is
// not a numeral.
func Value(m *ulc.Term, limit int, args ...int) (int, bool) {
    for _, a := range args {
        m = ulc.A(m, Church(a))
    }
    ts, ok := ulc.Reduce(ulc.NormalOrder, m, limit)
    if !ok {
        return 0, false
    }
    return ReadNumeral(ts[len(ts)-1])
}

```

```text
λm:N.λn:N.λf:o→o.λx:o.m f (n f x) true <nil>
0 1 2 3
1 2 3 4
2 3 4 5
3 4 5 6
λm:N.λn:N.λf:o→o.m (n f) true <nil>
0 0 0 0
0 1 2 3
0 2 4 6
0 3 6 9
λn:N.λf:o→o.λx:o.n (λy:o.x) (f x) true <nil>
1 0 0 0
```

La parola `true` dice che `Check` assegna al termine il tipo $N \to N \to N$ oppure $N \to N$. La @fig:stlc-numerals mostra le tre tabelle.

::: figure fig:stlc-numerals {fig=f7-stlc-numerals width=1.0}
I valori dei termini $\mathit{add}$, $\mathit{mul}$ e $\mathit{zero}$ sui numerali da $0$ a $3$ sul tipo $N = (o \to o) \to o \to o$, come calcolati dal pacchetto. A sinistra, $m + n$; al centro, $m \cdot n$; a destra, il test per lo zero, che vale $1$ in $0$ e $0$ altrove. Sotto ogni tabella, il termine che la calcola, con i tipi delle variabili legate omessi.
:::

L'esponenziazione manca. Nel Capitolo 1, $\overline{n}\,\overline{m}$ si riduce a $\overline{m^n}$, e nella @sec:stlc-weak il termine $2_{o \to o}\,2_o$ ha tipo $N$. Ma lì i due numerali hanno tipi diversi, $N_{o \to o}$ e $N_o$, e nessun termine di tipo $N \to N \to N$ calcola $m^n$. Il teorema di Schwichtenberg dice esattamente che cos'è definibile.

## Polinomi estesi

I polinomi estesi sono le funzioni $\mathbb{N}^k \to \mathbb{N}$, per ogni $k$, costruite con queste regole.

1. Le funzioni costanti $0$ e $1$, e le proiezioni $(n_1, \dots, n_k) \mapsto n_i$, sono polinomi estesi.
2. Se $f$ e $g$ sono polinomi estesi di $k$ argomenti, lo sono anche $f + g$ e $f \cdot g$.
3. Se $f$, $g$ e $h$ sono polinomi estesi di $k$ argomenti, lo è la funzione $\operatorname{ifzero}(f, g, h)$, il cui valore in $\vec{n}$ è $g(\vec{n})$ se $f(\vec{n}) = 0$ e $h(\vec{n})$ altrimenti.

Senza la regola 3 si hanno i polinomi a coefficienti naturali. Con essa, una funzione può prendere un polinomio diverso in ciascuna di un numero finito di regioni determinate da test per lo zero, come $\operatorname{ifzero}(n_1, n_2, n_1 \cdot n_2)$, che vale $n_2$ se $n_1 = 0$ e $n_1 n_2$ altrimenti.

::: theorem thm:stlc-schwichtenberg (Schwichtenberg) {lean="none: the proof needs the normal forms of all closed terms from numerals to numerals and the extended polynomials, which is long"}
Una funzione $\mathbb{N}^k \to \mathbb{N}$ è definibile in $N$ nel λ-calcolo con tipi semplici esattamente quando è un polinomio esteso.
:::

Enunciamo il teorema senza dimostrazione [@schwichtenberg1975]. Una direzione è l'@exr:stlc-extended: i tre termini qui sopra, insieme alle costanti e alle proiezioni, danno ogni polinomio esteso. L'altra direzione prende un termine chiuso in forma normale di tipo $N \to \cdots \to N \to N$ e ricava la funzione dalla sua forma, analizzando i termini in forma normale come nel @lem:stlc-closed-normal. Dal solo enunciato si ricava una conseguenza.

::: proposition prop:stlc-no-predecessor (Nessun predecessore) {lean="none: the proof needs the theorem of Schwichtenberg, which is not yet in Lean"}
Il predecessore, con $\operatorname{pred}(0) = 0$ e $\operatorname{pred}(n + 1) = n$, non è definibile in $N$. Né lo è $n \mapsto 2^n$.
:::

::: proof
Prima di tutto, ogni polinomio esteso $f$ di un argomento coincide, per tutti $n \ge 1$, con un polinomio $p$ a coefficienti naturali. Lo si dimostra per induzione sulle regole. Le costanti e l'identità sono polinomi, e somme e prodotti di polinomi sono polinomi. Per $\operatorname{ifzero}(f, g, h)$, supponiamo che $f$, $g$ e $h$ coincidano per $n \ge 1$ con i polinomi $p$, $q$ e $r$. Se $p$ è il polinomio nullo, allora $f(n) = 0$ per ogni $n \ge 1$ e $\operatorname{ifzero}(f, g, h)$ coincide con $q$ lì. Altrimenti $p$ ha un coefficiente $c \ge 1$ in qualche potenza $n^i$, e tutti i suoi coefficienti sono numeri naturali, quindi $p(n) \ge c\,n^i \ge 1$ per $n \ge 1$; allora $\operatorname{ifzero}(f, g, h)$ coincide con $r$ lì.

Se il predecessore fosse definibile, per il @thm:stlc-schwichtenberg esisterebbe un polinomio $p$ a coefficienti naturali con $p(n) = n - 1$ per ogni $n \ge 1$. Il polinomio $p(n) - n + 1$ avrebbe infinite radici, quindi sarebbe nullo, e $p(n) = n - 1$ avrebbe coefficiente costante $-1$, che non è un numero naturale. Per $2^n$, non può esistere un polinomio $p$ di grado $e$ con $p(n) = 2^n$ per ogni $n \ge 1$, perché $2^n / n^e$ non è limitato.
:::

Kleene, studente di Church, trovò il predecessore nel calcolo non tipato all'inizio degli anni Trenta, con coppie di numerali. Il calcolo tipato può usare lo stesso artificio solo cambiando il tipo del numerale, in modo che l'ingresso abbia un tipo più grande dell'uscita; a un solo tipo non ci riesce.

## Nessun interprete

Un calcolo totale non può ospitare un interprete per sé stesso. La dimostrazione è l'[[diagonal-argument|argomento diagonale]] di Cantor, applicato ai termini chiusi di tipo $N \to N$.

::: proposition prop:stlc-no-interpreter (Nessun interprete)
Sia $M \mapsto \ulcorner M \urcorner$ un'applicazione iniettiva qualsiasi dai termini chiusi nello stile di Church di tipo $N \to N$ a $\mathbb{N}$. Non esiste alcun termine chiuso $E$ di tipo $N \to N \to N$ tale che
$$ E\,\overline{\ulcorner M \urcorner}\,\overline{n} =_\beta M\,\overline{n} $$
per ogni termine chiuso $M$ di tipo $N \to N$ e ogni $n \in \mathbb{N}$.
:::

::: proof
Sia $E$ un tale termine. Sia $\mathit{succ} = \lambda n{:}N.\lambda f{:}o \to o.\lambda x{:}o.f(n\,f\,x)$, il successore, e sia $D = \lambda n{:}N.\mathit{succ}\,(E\,n\,n)$. Allora $D$ è chiuso e $\vdash D : N \to N$. Sia $d = \ulcorner D \urcorner$. L'ipotesi dà
$$ E\,\overline{d}\,\overline{d} =_\beta D\,\overline{d} =_\beta \mathit{succ}\,(E\,\overline{d}\,\overline{d}). $$
Il termine $E\,\overline{d}\,\overline{d}$ ha tipo $N$, quindi per il @thm:stlc-strong-normalization e il @thm:stlc-subject-reduction ha una forma normale $P$, chiusa e di tipo $N$. Per il @lem:stlc-closed-normal, $P$ è $\overline{k}$ per un certo $k$ oppure $\lambda f{:}o \to o.f$. Nel primo caso $\mathit{succ}\,\overline{k}$ si riduce a $\overline{k + 1}$, e nel secondo $\mathit{succ}\,(\lambda f{:}o \to o.f)$ si riduce a $\lambda f{:}o \to o.\lambda x{:}o.f(f x) = \overline{2}$. In entrambi i casi $P$ è β-convertibile a un termine in forma normale diverso, $\overline{k + 1}$ oppure $\overline{2}$. Questo contraddice l'unicità delle forme normali, che segue dal teorema di Church-Rosser (@prop:ulc-unique-normal-form).
:::

::: lean prop:stlc-no-interpreter
:::

Nel calcolo non tipato un tale termine $E$ esiste, per una codifica calcolabile, dato che quel calcolo calcola ogni funzione calcolabile. Lì l'argomento non funziona. Il termine $E\,\overline{d}\,\overline{d}$ potrebbe non avere una forma normale, e l'equazione $X =_\beta \mathit{succ}\,X$ ha come soluzione $X = Y\,\mathit{succ}$, che non ne ha nessuna. Quindi un calcolo in cui ogni termine è normalizzante non può interpretare sé stesso, e un calcolo che interpreta sé stesso ha termini che non sono normalizzanti. Lean è totale in questo senso, perché le sue definizioni controllate, diverse da quelle `partial` e `unsafe`, devono terminare, e il suo kernel è scritto fuori da Lean.

## Il passo al sistema T

Il divario tra i polinomi estesi e le funzioni calcolabili si colma in parte aggiungendo i numeri naturali come tipo base con un ricursore, come in F4 ([[recursor|ricursore]]). Il sistema T di Gödel ha un tipo base $\mathbb{N}$ con le costanti $0 : \mathbb{N}$ e $S : \mathbb{N} \to \mathbb{N}$, e per ogni tipo $A$ una costante $R_A : A \to (\mathbb{N} \to A \to A) \to \mathbb{N} \to A$ con i due passi
$$ R_A\,a\,g\,0 \to a, \qquad R_A\,a\,g\,(S\,n) \to g\,n\,(R_A\,a\,g\,n). $$
Il predecessore è $R_{\mathbb{N}}\,0\,(\lambda n.\lambda r.n)$. Ogni funzione primitivamente ricorsiva è definibile, e con $R_{\mathbb{N} \to \mathbb{N}}$ lo è anche la funzione di Ackermann, che cresce più in fretta di tutte queste. Il metodo di Tait dimostra comunque la normalizzazione forte (@exr:stlc-tait1967), e per l'argomento diagonale visto prima il sistema T continua a non definire ogni funzione calcolabile. Il `Nat.rec` di Lean è il ricursore $R_A$ con un tipo dipendente, e il Capitolo 8 lo deriva dalla dichiarazione del tipo induttivo.

::: check chk:stlc-expressive
1. Riduci $\mathit{zero}\,\overline{0}$ e $\mathit{zero}\,\overline{2}$ a forma normale.
2. Quale funzione definisce $\lambda n{:}N.\lambda f{:}o \to o.\lambda x{:}o.n\,(\lambda y{:}o.f x)\,x$? È un polinomio esteso?
3. Perché il termine $\lambda f{:}o \to o.f$ non è un numerale, e a quale numerale è η-uguale?
:::
