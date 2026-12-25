---
title: Normalizzazione debole
source: content/F7-type-theory/02-simple-types/05-stlc-weak.md
source_hash: "d4ea2e71"
translator: agent
reviewed_by: ""
---

Questa sezione dimostra che ogni termine tipato ha una forma normale. La dimostrazione assegna a ogni redex un grado, la dimensione del tipo della sua funzione, e contrae un redex di grado massimo. Un passo può copiare redex e crearne di nuovi, ma la dimostrazione mostra che i redex che crea hanno gradi minori. La sezione si conclude con il prezzo della normalizzazione: il numero di passi può essere una torre di esponenziali.

I termini di questa sezione e della successiva sono termini alla Church con la freccia come unico costruttore di tipi, tipati in un contesto $\Gamma$. Per il @thm:stlc-subject-reduction ogni ridotto di un termine tipato è tipato, con lo stesso tipo, quindi ogni sottotermine di ogni ridotto ha a sua volta un tipo.

## Gradi

::: definition def:stlc-degree (Grado)
Il grado $\delta(A)$ di un tipo $A$ è la sua altezza come albero: $\delta(A) = 1$ per un atomo, e $\delta(A \to B) = 1 + \max(\delta(A), \delta(B))$. Il grado di un redex $(\lambda x{:}A.P) Q$ è il grado $\delta(A \to B)$ del tipo $A \to B$ della sua funzione $\lambda x{:}A.P$. Il grado di un termine è il massimo grado tra i suoi redex, e $0$ se non ne ha nessuno.
:::

::: lean def:stlc-degree
:::

Quindi $\delta(o \to o) = 2$ e $\delta((o \to o) \to o \to o) = 3$, e ogni redex ha grado almeno $2$. Scriviamo $N_A$ per il tipo $(A \to A) \to A \to A$, $N$ per $N_o$, e $2_A = \lambda f{:}A \to A.\lambda x{:}A.f(f x)$ per il numerale di Church $2$ sul tipo $A$, che ha tipo $N_A$. Il termine $2_{o \to o}\,2_o$ applica la funzione «applica due volte» di tipo $N_{o \to o}$ alla stessa funzione di tipo $N$. La sua funzione ha tipo $N_{o \to o} = ((o \to o) \to o \to o) \to (o \to o) \to o \to o$, di grado $4$, quindi il suo unico redex ha grado $4$.

La dimostrazione deve sapere da dove provengono i redex di un termine dopo un passo. Sia $M \to_\beta M'$ la contrazione del redex $R = (\lambda x{:}A.P) Q$, dove $P$ ha tipo $B$. Un redex di $M'$ è un residuo di un redex $R'$ di $M$ se è ciò che $R'$ diventa, e ci sono cinque casi. Il redex $R$ stesso non ha residui. Se $R'$ sta fuori da $R$, ha un residuo, nello stesso punto. Se $R'$ contiene $R$, ha un residuo, nello stesso punto, con il ridotto di $R$ al posto di $R$. Se $R'$ sta dentro $P$, ha un residuo in $P[x := Q]$, con $Q$ al posto di $x$ in esso. Se $R'$ sta dentro $Q$, ha un residuo in ogni copia di $Q$, uno per ogni occorrenza libera di $x$ in $P$, quindi magari nessuno, magari molti. Un residuo ha lo stesso grado del redex da cui proviene. Il motivo è che una sostituzione di un termine di tipo $A$ a una variabile di tipo $A$ non cambia il tipo di un sottotermine (@prop:stlc-substitution).

::: lemma lem:stlc-created (Redex creati) {lean="none: the proof needs the residuals of redexes, which are not yet defined in Lean"}
Sia $M \to_\beta M'$ la contrazione del redex $R = (\lambda x{:}A.P) Q$ di grado $\delta(A \to B)$. Ogni redex di $M'$ che non è un residuo di un redex di $M$ ha grado $\delta(A)$ o $\delta(B)$, quindi il suo grado è minore del grado di $R$.
:::

::: proof
Un redex di $M'$ è un'applicazione la cui funzione è una $\lambda$. Il passo modifica $M$ solo in $R$. Quindi un redex di $M'$ che non è un residuo è un'applicazione che in $M$ non era un redex e lo è diventata. La sua funzione, oppure l'applicazione stessa, sta dove è finito il ridotto $P[x := Q]$ o una copia di $Q$. Ci sono tre modi.

1. $R$ è la funzione di un'applicazione $R\,Q'$ in $M$, e $P$ è un'astrazione $\lambda y{:}B_1.P'$. Allora $R\,Q'$ diventa il redex $(\lambda y{:}B_1.P'[x := Q])\,Q'$, la cui funzione ha tipo $B$, quello di $P$.
2. $R$ è la funzione di un'applicazione $R\,Q'$ in $M$, $P = x$ e $Q$ è un'astrazione. Allora $R\,Q'$ diventa $Q\,Q'$, la cui funzione $Q$ ha tipo $A$.
3. $P$ ha un sottotermine $x\,P'$ e $Q$ è un'astrazione. Allora la copia di $Q$ per questa $x$ è la funzione del redex $Q\,P'[x := Q]$, e $Q$ ha tipo $A$.

Nel primo caso il nuovo redex ha grado $\delta(B)$, negli altri due $\delta(A)$. In entrambi i casi è minore di $\delta(A \to B) = 1 + \max(\delta(A), \delta(B))$.
:::

## La dimostrazione

Turing scrisse questa dimostrazione in una nota che non pubblicò, e Gandy la pubblicò nel 1980 [@gandy1980turing]. La dimostrazione sceglie ogni passo con cura.

::: theorem thm:stlc-weak-normalization (Normalizzazione debole)
Ogni termine del λ-calcolo con tipi semplici ha una forma normale. La raggiunge la strategia che, tra i redex di grado massimo, contrae quello che inizia più a destra.
:::

::: proof
Sia $M$ un termine tipato. A ogni termine assegniamo la coppia $(d, n)$, dove $d$ è il suo grado e $n$ è il numero dei suoi redex di grado $d$; un termine in forma normale ha la coppia $(0, 0)$. Supponiamo che $M$ abbia la coppia $(d, n)$ con $d > 0$, e sia $R = (\lambda x{:}A.P) Q$ il redex di grado $d$ che inizia più a destra. Ogni redex dentro $R$, in $P$ o in $Q$, inizia alla destra dell'inizio di $R$, quindi ha un grado minore di $d$. Contraiamo $R$, e guardiamo i redex di grado $d$ nel termine nuovo $M'$. Per il @lem:stlc-created essi sono residui di redex di grado $d$ in $M$, escluso $R$, che non ha residui. Nessuno di questi sta dentro $Q$, quindi ciascuno ha esattamente un residuo. Quindi $M'$ ha $n - 1$ redex di grado $d$, e nessun redex di grado maggiore. La sua coppia è $(d, n - 1)$ se $n > 1$, e una coppia $(d', n')$ con $d' < d$ se $n = 1$.

Quindi la coppia scende nell'ordine lessicografico a ogni passo. Non esiste una successione infinita strettamente decrescente di coppie di numeri naturali in questo ordine. Le prime componenti possono diminuire solo un numero finito di volte, e tra due diminuzioni della prima componente la seconda diminuisce a ogni passo. Quindi la strategia si ferma dopo un numero finito di passi, a un termine con la coppia $(0, 0)$, che è una forma normale di $M$.
:::

::: lean thm:stlc-weak-normalization
:::

La scelta del redex conta. Un redex di grado $d$ dentro $Q$ verrebbe copiato dal passo, una volta per ogni occorrenza di $x$ in $P$, e il conteggio $n$ potrebbe aumentare. Scegliere il redex più a destra di grado massimo evita questo, e la dimostrazione mostra che un passo di questa strategia rimuove un redex di grado massimo e non ne crea nessuno di quel grado. La dimostrazione fornisce un algoritmo.

::: algorithm alg:stlc-normalize (Normalizzazione per gradi) {lean="none: the algorithm needs the degree of each redex and the trace of the pairs, which are not yet defined in Lean"}
Ingressi: un termine $M$ con la freccia come unico costruttore di tipi, tipato in un contesto $\Gamma$. Uscita: la forma normale di $M$, con una traccia delle coppie $(d, n)$.

1. Elenca i redex di $M$ da sinistra a destra, secondo la posizione del loro primo simbolo, ciascuno con il suo grado, calcolato dal tipo della sua funzione.
2. Se non ce ne sono, fermati: $M$ è in forma normale.
3. Sia $d$ il grado massimo e $n$ il numero di redex di grado $d$. Stampa $(d, n)$.
4. Contrai l'ultimo redex di grado $d$ nell'elenco, e passa al passo 1 con il termine nuovo.
:::

`Redexes` elenca i redex con i loro percorsi e con i loro gradi. Un percorso usa la notazione del Capitolo 1: `b` per il corpo di una $\lambda$, `f` per la funzione e `a` per l'argomento di un'applicazione. `Pick` prende l'ultimo di grado massimo, e `WeakNormalize` ripete.

```go file=examples/F7/stlc/normalize.go region=stlc-weak
// Pick chooses the redex that the proof of weak normalization contracts: of
// the redexes of the largest degree, the one that starts furthest to the
// right. No redex of that degree lies inside it.
func Pick(rs []Redex) (Redex, bool) {
    d, _ := Measure(rs)
    for k := len(rs) - 1; k >= 0; k-- {
        if rs[k].Degree == d {
            return rs[k], true
        }
    }
    return Redex{}, false
}

// Step is one line of a trace of WeakNormalize.
type Step struct {
    Term     *Tm
    D, N     int   // the measure of Term
    Contract Redex // the redex contracted next, if Term is not normal
}

// WeakNormalize contracts the redex that Pick chooses until the term is
// normal or limit steps are done.
func WeakNormalize(g Context, m *Tm, limit int) ([]Step, bool) {
    var steps []Step
    for k := 0; ; k++ {
        rs := Redexes(g, m)
        d, n := Measure(rs)
        r, ok := Pick(rs)
        steps = append(steps, Step{Term: m, D: d, N: n, Contract: r})
        if !ok {
            return steps, true
        }
        if k == limit {
            return steps, false
        }
        m = Contract(m, r.Path)
    }
}

```

## Una traccia

Prendi il termine $2_{o \to o}\,2_o$ dell'inizio di questa sezione, con il suo unico redex di grado $4$. `ExampleWeakNormalize` stampa la traccia, con il passo, la coppia $(d, n)$, il redex contratto subito dopo, e il termine con i tipi cancellati. Poi stampa la riga `true`, che dice che la forma normale è stata raggiunta. Il resto dell'uscita è mostrato sotto il prossimo titolo:

```text
0   (4,1)  contract degree 4 at ""  (λf.λx.f(fx))(λf.λx.f(fx))
1   (3,2)  contract degree 3 at "ba"  λx.(λf.λx.f(fx))((λf.λx.f(fx))x)
2   (3,1)  contract degree 3 at "b"  λx.(λf.λx.f(fx))(λx'.x(xx'))
3   (2,2)  contract degree 2 at "bba"  λx.λx'.(λx'.x(xx'))((λx'.x(xx'))x')
4   (2,1)  contract degree 2 at "bb"  λx.λx'.(λx'.x(xx'))(x(xx'))
5   (0,0)  normal  λx.λx'.x(x(x(xx')))
```

Il primo passo contrae il redex di grado $4$ e crea due redex di grado $3$, per il caso 3 del @lem:stlc-created. Il corpo $f(f x)$ ha due occorrenze di $f$ in posizioni di funzione, e l'argomento è un'astrazione. Nel termine del passo 1 entrambi i redex hanno funzione $2_o$, del tipo $N$ di grado $3$. Il redex in `ba` inizia alla destra di quello in `b` e sta dentro il suo argomento, e la strategia lo contrae per primo. Contrarre prima quello in `b` farebbe due copie di quello in `ba`. La @fig:stlc-degrees mostra il termine del passo 1 come albero. Le coppie sono $(4,1)$, $(3,2)$, $(3,1)$, $(2,2)$, $(2,1)$, $(0,0)$, scendendo a ogni passo, e la forma normale è $\lambda x.\lambda x'.x(x(x(x x')))$, il numerale $4$ con $x$ come prima variabile legata.

::: figure fig:stlc-degrees {fig=f7-stlc-degrees width=1.0}
Il termine $\lambda x.2_o\,(2_o\,x)$ del passo 1 della traccia, come albero. I due redex sono segnati con il loro grado $3$, nei percorsi `b` e `ba`. La strategia contrae il redex in `ba`, quello di grado massimo che inizia più a destra, che sta dentro l'argomento dell'altro.
:::

Il comando `go run ./F7/stlc/cmd/stlc -weak '(λf:N.λx:o->o.f(fx))(λf:o->o.λx:o.f(fx))'` stampa questa traccia. Il programma legge `N` come $N_o = (o\to o)\to o\to o$, che è anche $A\to A$ con $A = o\to o$, quindi la prima astrazione è $2_{o\to o}$.

## La lunghezza della normalizzazione

La dimostrazione dà un limite al numero di passi, e il limite è grande. Un passo sostituisce $(\lambda x.P) Q$ con $P[x := Q]$, cioè mette una copia di $Q$ in ciascuna delle occorrenze di $x$, al massimo $|P|$, quindi un termine di dimensione $s \ge 2$ diventa un termine di dimensione al massimo $s^2$. In un turno della strategia, nei passi in cui il grado resta $d$, il conteggio $n$ scende di uno a ogni passo. Quindi un turno che inizia con dimensione $s$ ha al massimo $s$ passi e finisce con dimensione al massimo $s^{2^s} \le 2^{2^{2s}}$. Un termine di grado $d$ richiede al massimo $d - 1$ turni, poiché ogni redex ha grado almeno $2$. Quindi il numero di passi è al massimo la somma di $d - 1$ dimensioni, ciascuna un doppio esponenziale della precedente: una torre di esponenziali la cui altezza cresce con $d$.

Nessuna strategia fa molto meglio su alcuni termini. Scriviamo $2 \uparrow\uparrow k$ per la torre di $k$ cifre $2$, con $2 \uparrow\uparrow 0 = 1$ e $2 \uparrow\uparrow (k + 1) = 2^{2 \uparrow\uparrow k}$. Il termine $T_k$ è $2\,2 \cdots 2$, con $k$ numerali, con le parentesi a sinistra, ciascuno sul tipo che si adatta al numerale successivo. L'ultimo numerale è $2_o$, e ciascuno degli altri è $2_A$ dove $A \to A$ è il tipo del numerale che lo segue. Allora $T_k$ ha tipo $N$ e dimensione $8k - 1$, e per il calcolo del Capitolo 1, dove $\overline{m}\,\overline{n}$ si riduce a $\overline{n^m}$, la sua forma normale è il numerale di $2 \uparrow\uparrow k$, con $2 \cdot (2 \uparrow\uparrow k) + 3$ nodi. Poiché ogni passo al massimo eleva al quadrato la dimensione, $t$ passi raggiungono una dimensione al massimo uguale a $(8k)^{2^t}$, quindi ogni strategia richiede
$$ t \ge 2 \uparrow\uparrow (k - 2) - \log_2 \log_2 (8k) $$ {#eq:stlc-tower-lower}
passi per raggiungere la forma normale. La funzione `Twos` del pacchetto costruisce $T_k$.

`ExampleWeakNormalize` esegue la strategia dell'@alg:stlc-normalize e l'ordine normale su $T_1$, $T_2$ e $T_3$. Stampa il tipo, la dimensione, il grado, i passi di ciascuna, la dimensione della forma normale e il numero che essa rappresenta:

```text
1 (o → o) → o → o 7 0 0 true 0 true 7 2
2 (o → o) → o → o 15 4 5 true 6 true 11 4
3 (o → o) → o → o 23 5 24 true 42 true 35 16
```

Il grado di $T_k$ è $k + 2$ per $k \ge 2$. La strategia della dimostrazione richiede $5$ e $24$ passi su $T_2$ e $T_3$, e l'ordine normale richiede $6$ e $42$. Il termine $T_4$ ha forma normale $\overline{65536}$, di $131075$ nodi, che il programma non raggiunge entro la sua memoria. La forma normale di $T_5$ è il numerale di $2^{65536}$, un numero con $19729$ cifre decimali. La @fig:stlc-tower rappresenta la crescita.

::: figure fig:stlc-tower {fig=f7-stlc-tower width=0.9}
I termini $T_k = 2\,2 \cdots 2$ con $k$ numerali, per $k = 1, \dots, 5$. Le barre mostrano il numero di cifre decimali di $2 \uparrow\uparrow k$, il numerale in cui $T_k$ si riduce, su scala logaritmica: $1, 1, 2, 5, 19729$. Il termine cresce di $8$ nodi da un $k$ al successivo. Le etichette danno i passi della strategia della dimostrazione e dell'ordine normale dove il programma li ha calcolati.
:::

Quindi la normalizzazione vale, ma non dice nulla di utile sul costo di un calcolo. Il termine $T_6$ ha $47$ nodi, e la sua forma normale, il numerale di $2 \uparrow\uparrow 6 = 2^{2^{65536}}$, ha più nodi di quanti atomi ci sono nell'universo osservabile, circa $10^{80}$. Il limite dell'@eq:stlc-tower-lower usa solo la dimensione della forma normale, quindi vale per ogni strategia, e anche per la normalizzazione forte della @sec:stlc-tait.

::: check chk:stlc-weak
1. Calcola i gradi dei tipi $o \to o \to o$, $(o \to o) \to o$ e $N_{o \to o}$.
2. Nel termine $(\lambda x{:}o \to o.x\,y)(\lambda z{:}o.z)$, con $y : o$ nel contesto, quale redex crea il passo, e per quale caso del @lem:stlc-created? Qual è il suo grado?
3. Perché la dimostrazione del @thm:stlc-weak-normalization non sceglie il redex più a sinistra di grado massimo?
:::
