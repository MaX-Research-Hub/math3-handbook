---
title: Confluenza
source: content/F7-type-theory/01-untyped-lambda/06-ulc-confluence.md
source_hash: "15e3e522"
translator: agent
reviewed_by: ""
---

Un termine può avere molti redex, quindi può avere molte riduzioni. Questa sezione dimostra che la scelta non cambia il risultato finale: due riduzioni di uno stesso termine si possono sempre proseguire fino a un termine comune. Questo è il teorema di Church e Rosser [@churchrosser1936]. Diamo la dimostrazione di Tait e Martin-Löf con la versione di Takahashi [@takahashi1995], che usa la riduzione parallela e lo sviluppo completo di un termine.

## La proprietà del rombo

Sia $\to$ una [[relation|relazione binaria]] su un insieme, e sia $\twoheadrightarrow$ la relazione di zero o più passi di $\to$, come nella @def:ulc-beta-eta.

::: definition def:ulc-confluent (Proprietà del rombo e confluenza)
1. La relazione $\to$ ha la **proprietà del rombo** se per ogni $M$, $N_1$ e $N_2$ con $M \to N_1$ e $M \to N_2$ esiste un $P$ tale che $N_1 \to P$ e $N_2 \to P$.
2. La relazione $\to$ è **confluente** se $\twoheadrightarrow$ ha la proprietà del rombo: se $M \twoheadrightarrow N_1$ e $M \twoheadrightarrow N_2$, allora $N_1 \twoheadrightarrow P$ e $N_2 \twoheadrightarrow P$ per un certo $P$.
:::

::: lean def:ulc-confluent
:::

Il piano più semplice è dimostrare che $\to_\beta$ ha la proprietà del rombo. Non funziona per un motivo da poco: $(\lambda x.x)y \to_\beta y$, e $y$ non ha passi, quindi i due passi uguali da $(\lambda x.x)y$ non si possono chiudere. Il piano successivo è ammettere zero passi e dimostrare la proprietà del rombo per la relazione «$M \to_\beta N$ oppure $M = N$». Anche questo non funziona, ma per un motivo migliore.

::: proposition prop:ulc-diamond-fails (Al più un passo β non ha la proprietà del rombo)
Il termine $M = (\lambda x.x x)((\lambda y.y)z)$ ha i passi $M \to_\beta (\lambda y.y)z((\lambda y.y)z)$ e $M \to_\beta (\lambda x.x x)z$, e nessun termine è raggiungibile da entrambi con al massimo un passo.
:::

::: proof
Il passo alla radice dà $(x x)[x := (\lambda y.y)z]$, e il passo dentro l'argomento dà $(\lambda x.x x)z$. Il termine $(\lambda x.x x)z$ ha un redex, e il suo unico ridotto in un passo è $z z$. Il termine $(\lambda y.y)z((\lambda y.y)z)$ ha due redex, e i suoi ridotti in un passo sono $z((\lambda y.y)z)$ e $(\lambda y.y)z z$. Quindi il primo termine raggiunge sé stesso, $z((\lambda y.y)z)$ e $(\lambda y.y)z z$ con al massimo un passo, e il secondo termine raggiunge sé stesso e $z z$. I due insieme non hanno alcun termine comune.
:::

::: lean prop:ulc-diamond-fails
:::

La @fig:ulc-diamond mostra il problema. Il passo alla radice ha fatto due copie del redex $(\lambda y.y)z$, quindi al lato sinistro servono due passi per raggiungere il lato destro, che ne fa uno solo. Un passo può anche cancellare un redex, come in $(\lambda x.y)\,\Omega \to_\beta y$, e allora l'altro lato ha bisogno di zero passi.

::: figure fig:ulc-diamond {fig=f7-ulc-diamond width=1.0}
A sinistra, la proprietà del rombo: i due passi dati, da $M$, sono a tratto continuo, e i due passi che si incontrano in $P$ sono tratteggiati. A destra, il termine $(\lambda x.x x)((\lambda y.y)z)$ della @fig:ulc-opening. I suoi due ridotti in un passo si incontrano in $z z$, ma quello sinistro ha bisogno di due passi, poiché il passo alla radice ha copiato il redex $(\lambda y.y)z$.
:::

La proprietà del rombo di una relazione passa alle sequenze di passi, accostando rombi come in un mosaico.

::: lemma lem:ulc-tiling (Mosaico)
Se $\to$ ha la proprietà del rombo, allora $\twoheadrightarrow$ ha la proprietà del rombo, quindi $\to$ è confluente.
:::

::: proof
Scriviamo $M \to^n N$ quando $N$ è raggiungibile da $M$ con esattamente $n$ passi. Prima dimostriamo, per [[proof-by-induction|induzione]] su $n$: se $M \to N_1$ e $M \to^n N_2$, allora esiste un $P$ tale che $N_1 \to^n P$ e $N_2 \to P$. Per $n = 0$ prendiamo $P = N_1$. Per $n + 1$, sia $M \to^n N' \to N_2$. L'ipotesi induttiva dà $P'$ con $N_1 \to^n P'$ e $N' \to P'$. La proprietà del rombo, applicata a $N' \to P'$ e $N' \to N_2$, dà $P$ con $P' \to P$ e $N_2 \to P$. Quindi $N_1 \to^{n+1} P$ e $N_2 \to P$.

Ora siano $M \to^m N_1$ e $M \twoheadrightarrow N_2$, e procediamo per induzione su $m$. Per $m = 0$ prendiamo $P = N_2$. Per $m + 1$, sia $M \to^m N' \to N_1$. L'ipotesi induttiva dà $P'$ con $N' \twoheadrightarrow P'$ e $N_2 \twoheadrightarrow P'$. La prima parte, applicata a $N' \to N_1$ e $N' \twoheadrightarrow P'$, dà $P$ con $P' \to P$ e $N_1 \twoheadrightarrow P$. Quindi $N_2 \twoheadrightarrow P' \to P$.
:::

::: lean lem:ulc-tiling
:::

Il lemma del mosaico funziona anche con una seconda relazione al posto di $\to$. Se $\to \subseteq \Rightarrow \subseteq \twoheadrightarrow$ per una qualche relazione $\Rightarrow$, allora zero o più passi di $\Rightarrow$ equivalgono a zero o più passi di $\to$. Quindi se $\Rightarrow$ ha la proprietà del rombo, $\to$ è confluente. Il piano è trovare una tale relazione $\Rightarrow$ per β.

## Riduzione parallela

Un passo parallelo contrae insieme qualsiasi insieme di redex di un termine, incluso l'insieme vuoto.

::: definition def:ulc-parallel (Riduzione parallela)
La relazione $M \Rightarrow N$ sui termini è la relazione minima con queste quattro regole.

1. $x \Rightarrow x$ per ogni variabile $x$.
2. Se $M \Rightarrow M'$, allora $\lambda x.M \Rightarrow \lambda x.M'$.
3. Se $M \Rightarrow M'$ e $N \Rightarrow N'$, allora $M N \Rightarrow M' N'$.
4. Se $M \Rightarrow M'$ e $N \Rightarrow N'$, allora $(\lambda x.M) N \Rightarrow M'[x := N']$.
:::

::: lean def:ulc-parallel
:::

La regola 3 per $(\lambda x.M) N$ mantiene il redex, e la regola 4 lo contrae. Un termine $N$ con $M \Rightarrow N$ è un ridotto parallelo di $M$. Quindi il termine $(\lambda x.x x)((\lambda y.y)z)$ ha quattro ridotti paralleli: sé stesso, $(\lambda y.y)z((\lambda y.y)z)$, $(\lambda x.x x)z$ e $z z$. Quest'ultimo contrae entrambi i redex in un solo passo parallelo, e questo chiude la lacuna della @prop:ulc-diamond-fails.

::: lemma lem:ulc-parallel (Riduzione parallela)
1. $M \Rightarrow M$ per ogni termine $M$.
2. Se $M \to_\beta N$, allora $M \Rightarrow N$. Se $M \Rightarrow N$, allora $M \twoheadrightarrow_\beta N$.
3. Se $M \Rightarrow M'$ e $N \Rightarrow N'$, allora $M[x := N] \Rightarrow M'[x := N']$.
:::

::: proof
1. Per induzione sulla dimensione di $M$, con le regole 1, 2 e 3.
2. La prima affermazione si dimostra per induzione sul passo $M \to_\beta N$. Un passo alla radice è la regola 4 con $M \Rightarrow M$ e $N \Rightarrow N$ dalla parte 1. Un passo dentro un termine è la regola 2 o 3, con la parte 1 per la parte che non cambia. La seconda affermazione si dimostra per induzione sulle regole di $\Rightarrow$. Nella regola 4, l'ipotesi induttiva dà $M \twoheadrightarrow_\beta M'$ e $N \twoheadrightarrow_\beta N'$, quindi $(\lambda x.M) N \twoheadrightarrow_\beta (\lambda x.M') N' \to_\beta M'[x := N']$. Le altre regole sono simili.
3. Per induzione sulle regole di $M \Rightarrow M'$, con il lemma di sostituzione (@thm:ulc-substitution-lemma) nel caso della regola 4. L'@exr:ulc-triangle-proof chiede i dettagli.
:::

::: lean lem:ulc-parallel
:::

Quindi $\to_\beta \subseteq \Rightarrow \subseteq \twoheadrightarrow_\beta$, come richiede il piano.

## Lo sviluppo completo

Un ridotto parallelo di un termine è speciale: quello che contrae tutti i suoi redex.

::: definition def:ulc-development (Sviluppo completo)
Lo **sviluppo completo** $M^*$ di un termine $M$ è definito per ricorsione su $M$:
$$ \begin{gathered} x^* = x, \qquad (\lambda x.M)^* = \lambda x.M^*, \\ ((\lambda x.M) N)^* = M^*[x := N^*], \\ (M N)^* = M^* N^* \text{ se } M \text{ non è una } \lambda\text{-astrazione}. \end{gathered} $$
:::

::: lean def:ulc-development
:::

Per la regola 4 e un'induzione su $M$, $M \Rightarrow M^*$. La funzione `Develop` del pacchetto segue le quattro clausole sui termini con indici, con la funzione `Beta` dell'@alg:ulc-subst per la terza clausola.

```go file=examples/F7/ulc/develop.go region=develop
// Develop gives the complete development M* of m: it contracts every redex
// of m at once, from the inside out. x* = x, (λx.M)* = λx.M*,
// ((λx.M)N)* = M*[x := N*], and (MN)* = M* N* when M is not a λ.
func Develop(m *Term) *Term {
    switch m.Kind {
    case Lam:
        return &Term{Kind: Lam, Name: m.Name, Body: Develop(m.Body)}
    case App:
        if m.Fun.Kind == Lam {
            return Beta(Develop(m.Fun.Body), Develop(m.Arg))
        }
        return A(Develop(m.Fun), Develop(m.Arg))
    }
    return m
}

```

La @fig:ulc-development mostra lo sviluppo completo del termine $(\lambda x.x((\lambda y.y)x))((\lambda z.z)w)$ della @sec:ulc-beta-eta, come tre passi dall'interno verso l'esterno. `ExampleDevelop` stampa $M^*$ e i ridotti paralleli di $M$, e per ognuno dice se raggiunge $M^*$ con un passo parallelo:

```text
(λx.x((λy.y)x))((λz.z)w) * = ww redexes 3
  => (λx.x((λy.y)x))((λz.z)w) true
  => (λx.x((λy.y)x))w true
  => (λx.xx)((λz.z)w) true
  => (λx.xx)w true
  => (λz.z)w((λy.y)((λz.z)w)) true
  => w((λy.y)w) true
  => (λz.z)w((λz.z)w) true
  => ww true
```

Il termine ha tre redex e quindi al massimo $2^3 = 8$ insiemi di redex da contraere, e qui gli otto insiemi danno otto termini diversi.

::: figure fig:ulc-development {fig=f7-ulc-development width=1.0}
Lo sviluppo completo di $M = (\lambda x.x((\lambda y.y)x))((\lambda z.z)w)$, un redex alla volta dall'interno verso l'esterno. L'etichetta sopra ogni freccia è il redex che il passo contrae: prima $(\lambda y.y)x$ dentro la funzione, poi l'argomento $(\lambda z.z)w$, poi il redex alla radice. Il risultato è $M^* = w w$.
:::

::: theorem thm:ulc-triangle (Proprietà del triangolo)
Se $M \Rightarrow N$, allora $N \Rightarrow M^*$.
:::

::: proof
Per induzione sulla dimensione di $M$.

1. Se $M$ è una variabile, allora $N = M = M^*$.
2. Se $M = \lambda x.P$, allora $N = \lambda x.P'$ con $P \Rightarrow P'$, poiché la regola 2 è l'unica regola per una λ-astrazione. L'ipotesi induttiva dà $P' \Rightarrow P^*$, e la regola 2 dà $N \Rightarrow \lambda x.P^* = M^*$.
3. Se $M = P Q$ e $P$ non è una λ-astrazione, allora $N = P' Q'$ con $P \Rightarrow P'$ e $Q \Rightarrow Q'$, per la regola 3. L'ipotesi induttiva e la regola 3 danno $N \Rightarrow P^* Q^* = M^*$.
4. Se $M = (\lambda x.P) Q$, allora $M^* = P^*[x := Q^*]$, e ci sono due casi. Se l'ultima regola è la regola 3, allora $N = (\lambda x.P') Q'$ con $P \Rightarrow P'$ e $Q \Rightarrow Q'$, e la regola 4 con l'ipotesi induttiva $P' \Rightarrow P^*$ e $Q' \Rightarrow Q^*$ dà $N \Rightarrow P^*[x := Q^*]$. Se l'ultima regola è la regola 4, allora $N = P'[x := Q']$ con $P \Rightarrow P'$ e $Q \Rightarrow Q'$, e la parte 3 del @lem:ulc-parallel con le stesse ipotesi induttive dà $N \Rightarrow P^*[x := Q^*]$.
:::

::: lean thm:ulc-triangle
:::

La @fig:ulc-triangle disegna il triangolo e lo mostra su un termine con quattro ridotti paralleli.

::: figure fig:ulc-triangle {fig=f7-ulc-triangle width=1.0}
A sinistra, la proprietà del triangolo: da $M \Rightarrow N$ segue $N \Rightarrow M^*$, quindi ogni ridotto parallelo di $M$ incontra $M^*$ con un ulteriore passo parallelo. A destra, i quattro ridotti paralleli di $(\lambda x.x x)((\lambda y.y)z)$, che raggiungono tutti $M^* = z z$ con un passo parallelo.
:::

La funzione `TriangleCounterexample` del pacchetto verifica la proprietà del triangolo su tutti i termini di dimensione al massimo $8$ le cui variabili libere stanno in $\{ z \}$, inclusi i termini chiusi. La funzione `ExampleTriangleCounterexample` stampa, per ogni dimensione $n$, il numero di tali termini di dimensione $n$, il numero di coppie $M \Rightarrow N$ verificate finora, e se nessuna coppia fallisce:

```text
1 1 1 true
2 2 3 true
3 4 7 true
4 12 21 true
5 38 72 true
6 127 254 true
7 464 973 true
8 1763 3949 true
```

## Il teorema di Church e Rosser

::: theorem thm:ulc-church-rosser (Church e Rosser)
La relazione $\to_\beta$ è confluente: se $M \twoheadrightarrow_\beta N_1$ e $M \twoheadrightarrow_\beta N_2$, allora esiste un termine $P$ tale che $N_1 \twoheadrightarrow_\beta P$ e $N_2 \twoheadrightarrow_\beta P$.
:::

::: proof
Se $M \Rightarrow N_1$ e $M \Rightarrow N_2$, allora $N_1 \Rightarrow M^*$ e $N_2 \Rightarrow M^*$ per il @thm:ulc-triangle, quindi $\Rightarrow$ ha la proprietà del rombo. Per il @lem:ulc-parallel, $\to_\beta \subseteq \Rightarrow \subseteq \twoheadrightarrow_\beta$, quindi zero o più passi di $\Rightarrow$ equivalgono a zero o più passi di $\to_\beta$. Per il @lem:ulc-tiling, $\twoheadrightarrow_\beta$ ha la proprietà del rombo.
:::

::: lean thm:ulc-church-rosser
:::

Il teorema ha conseguenze che il resto del volume usa continuamente.

::: proposition prop:ulc-unique-normal-form (Conseguenze della confluenza)
1. $M =_\beta N$ se e solo se $M$ e $N$ hanno un ridotto comune: $M \twoheadrightarrow_\beta P$ e $N \twoheadrightarrow_\beta P$ per un certo $P$.
2. Un termine ha al massimo una forma normale.
3. Due forme normali diverse non sono β-uguali. In particolare $\lambda x.\lambda y.x \neq_\beta \lambda x.\lambda y.y$, quindi non tutti i termini sono β-uguali.
:::

::: proof
1. Un ridotto comune dà $M =_\beta P =_\beta N$. Per il viceversa, l'@exr:ulc-church-rosser-proof dimostra che la relazione «avere un ridotto comune» è una [[equivalence-relation|relazione di equivalenza]], con il @thm:ulc-church-rosser per la transitività. Contiene $\to_\beta$, quindi contiene $=_\beta$.
2. Se $N_1$ e $N_2$ sono forme normali di $M$, allora hanno un ridotto comune $P$ per il @thm:ulc-church-rosser. Un termine in forma normale non ha passi, quindi $N_1 = P = N_2$.
3. Se $N_1 =_\beta N_2$ sono in forma normale, la parte 1 dà un ridotto comune, e come nella parte 2, $N_1 = N_2$. I termini $\lambda x.\lambda y.x$ e $\lambda x.\lambda y.y$ sono in forma normale, e non sono α-equivalenti.
:::

::: lean prop:ulc-unique-normal-form
:::

La parte 3 è la coerenza del calcolo: non tutte le equazioni sono dimostrabili. Church e Rosser dimostrarono il loro teorema proprio per questo motivo [@churchrosser1936].

## Confluenza con η

Le stesse domande sorgono per η e per βη. Per η la dimostrazione è breve, poiché un passo η non copia né cancella mai un redex.

::: proposition prop:ulc-eta-confluent (η è confluente)
Se $M \to_\eta N_1$ e $M \to_\eta N_2$, allora $N_1 = N_2$ oppure esiste un $P$ tale che $N_1 \to_\eta P$ e $N_2 \to_\eta P$. Quindi $\to_\eta$ è confluente.
:::

::: proof
La prima affermazione è l'@exr:ulc-eta. Dice che la relazione «$M \to_\eta N$ oppure $M = N$» ha la proprietà del rombo. Zero o più passi di questa relazione equivalgono a zero o più passi di $\to_\eta$, quindi il @lem:ulc-tiling dà la seconda affermazione.
:::

::: lean prop:ulc-eta-confluent
:::

Anche la relazione $\to_{\beta\eta}$ è confluente. La dimostrazione mostra che $\twoheadrightarrow_\beta$ e $\twoheadrightarrow_\eta$ commutano, e poi unisce le due relazioni confluenti; vedi Barendregt [@barendregt1984, Capitolo 3]. Quindi un termine ha al massimo una forma normale βη, e $M =_{\beta\eta} N$ se e solo se $M \twoheadrightarrow_{\beta\eta} P$ e $N \twoheadrightarrow_{\beta\eta} P$ per un certo $P$.

::: check chk:ulc-confluence
1. Elenca i ridotti paralleli di $(\lambda x.y)((\lambda z.z)w)$ e trova il suo sviluppo completo.
2. La relazione $\to_\eta$ ha essa stessa la proprietà del rombo? Guarda $\lambda x.f x$.
3. Perché la parte 2 della @prop:ulc-unique-normal-form non dice che un termine ha esattamente una forma normale?
:::
