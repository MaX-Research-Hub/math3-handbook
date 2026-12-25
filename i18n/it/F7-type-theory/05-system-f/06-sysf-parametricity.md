---
title: "Parametricità"
source: content/F7-type-theory/05-system-f/06-sysf-parametricity.md
source_hash: "daee767f"
translator: agent
reviewed_by: ""
---

Un termine di tipo $\forall X.X \to X$ riceve un tipo $B$ e un elemento di $B$, e deve restituire un elemento di $B$. Non sa nulla di $B$: il Sistema F non ha alcun test della forma «se $X$ è $\mathrm{Bool}$». Quindi l'unica cosa che può restituire è il suo argomento. Reynolds trasformò questa idea in un teorema. Un termine di tipo polimorfo, usato con due tipi, manda argomenti correlati a risultati correlati, per ogni relazione tra i due tipi.

## Relazioni tra tipi

In questa sezione un tipo chiuso non ha variabili di tipo libere, e tutti i termini sono chiusi e tipati. Per tipi chiusi $B$ e $C$, una relazione $R : B \leftrightarrow C$ è un insieme di coppie $(b, c)$ con $\vdash b : B$ e $\vdash c : C$, chiusa per conversione: se $(b, c) \in R$, $b =_\beta b'$ e $c =_\beta c'$, con $\vdash b' : B$ e $\vdash c' : C$, allora $(b', c') \in R$.

::: definition def:sysf-relation (Interpretazione relazionale)
Un ambiente $\rho$ assegna a ogni variabile di tipo $X$ di un insieme finito $\operatorname{dom}(\rho)$ due tipi chiusi $\rho_1 X$ e $\rho_2 X$ e una relazione $\rho X : \rho_1 X \leftrightarrow \rho_2 X$. Per un tipo $A$ con $\operatorname{FTV}(A) \subseteq \operatorname{dom}(\rho)$, siano $\rho_1 A$ e $\rho_2 A$ il tipo $A$ con ogni $X$ libera sostituita rispettivamente con $\rho_1 X$ e con $\rho_2 X$. La relazione $[\![A]\!]\rho : \rho_1 A \leftrightarrow \rho_2 A$ è definita per induzione su $A$:
1. $[\![X]\!]\rho = \rho X$;
2. $(f, g) \in [\![A \to B]\!]\rho$ se $(f\,a, g\,b) \in [\![B]\!]\rho$ per ogni $(a, b) \in [\![A]\!]\rho$;
3. $(f, g) \in [\![\forall X.A]\!]\rho$ se $(f\,[B], g\,[C]) \in [\![A]\!]\rho[X \mapsto R]$ per tutti i tipi chiusi $B$, $C$ e ogni relazione $R : B \leftrightarrow C$.

Qui $\rho[X \mapsto R]$ è $\rho$ con $X$ mandato a $B$, $C$ e $R$. Per un tipo chiuso $A$ scriviamo $[\![A]\!]$ per $[\![A]\!]\rho$ con un qualsiasi $\rho$.
:::

::: lean def:sysf-relation
:::

Il punto 3 afferma che i termini polimorfi correlati danno istanze correlate su due tipi qualsiasi, per ogni relazione tra di essi. La @fig:sysf-relation illustra il punto 2 per il tipo $X \to X$.

::: figure fig:sysf-relation {fig=f7-sysf-relation width=1.0}
La relazione su $X \to X$. A sinistra, una relazione $R : \mathrm{Nat} \leftrightarrow \mathrm{Bool}$, disegnata come linee per i numerali fino a $\overline{4}$: $\overline{n}$ è correlato a $\mathrm{true}$ quando $n$ è pari e a $\mathrm{false}$ quando $n$ è dispari. A destra, la coppia $(\mathrm{succ}, \mathrm{not})$ è in $[\![X \to X]\!]\rho$ con $\rho X = R$. Le due linee tratteggiate sono i risultati per le coppie correlate $(\overline{1}, \mathrm{false})$ e $(\overline{2}, \mathrm{true})$.
:::

Il punto 3 quantifica su tutte le relazioni, tra cui $[\![\forall X.A]\!]\rho$ stessa. È impredicativo, ma non circolare: la definizione è per induzione sul tipo, e le relazioni $R$ si usano solo nel tipo più piccolo $A$.

::: lemma lem:sysf-relation (Proprietà dell'interpretazione)
1. Ogni $[\![A]\!]\rho$ è una relazione $\rho_1 A \leftrightarrow \rho_2 A$, cioè è chiusa per conversione.
2. Se $X$ non è libera in $A$, allora $[\![A]\!]\rho[X \mapsto R] = [\![A]\!]\rho$.
3. $[\![A[X := B]]\!]\rho = [\![A]\!]\rho[X \mapsto [\![B]\!]\rho]$, dove $X$ è mandato a $\rho_1 B$, $\rho_2 B$ e $[\![B]\!]\rho$.
:::

::: proof
Ogni parte si dimostra per induzione su $A$.
1. Per $X$ vale poiché $\rho X$ è una relazione. Se $(f, g) \in [\![A \to B]\!]\rho$ e $f =_\beta f'$, $g =_\beta g'$, allora $f'\,a =_\beta f\,a$ e $g'\,b =_\beta g\,b$, quindi l'ipotesi induttiva per $B$ dà $(f'\,a, g'\,b) \in [\![B]\!]\rho$. Il caso di $\forall$ è lo stesso con $f'\,[B] =_\beta f\,[B]$.
2. La relazione di un tipo dipende solo dai valori di $\rho$ sulle sue variabili libere.
3. Per $A = X$ entrambi i membri sono $[\![B]\!]\rho$, e per un'altra variabile entrambi sono il suo valore. Il caso di $\to$ segue dall'ipotesi induttiva. Per $A = \forall Y.D$, rinominiamo $Y$ in modo che $Y \ne X$, $Y \notin \operatorname{dom}(\rho)$ e $Y \notin \operatorname{FTV}(B)$. Allora $A[X := B] = \forall Y.D[X := B]$, e per ogni $R$ l'ipotesi induttiva dà $[\![D[X := B]]\!]\rho[Y \mapsto R] = [\![D]\!]\rho[Y \mapsto R][X \mapsto [\![B]\!]\rho[Y \mapsto R]]$. Per la parte 2, $[\![B]\!]\rho[Y \mapsto R] = [\![B]\!]\rho$, e i due aggiornamenti commutano poiché $X \ne Y$.
:::

::: lean lem:sysf-relation
:::

## Il teorema di astrazione

Per un termine $M$ con $\operatorname{FTV}(M) \subseteq \operatorname{dom}(\rho)$, siano $\rho_1 M$ e $\rho_2 M$ il termine $M$ con $\rho_1 X$ e $\rho_2 X$ al posto di ogni $X$ libera nei suoi tipi.

::: theorem thm:sysf-abstraction (Teorema di astrazione) {lean="none: the proof by induction on the typing, with closed substitutions of types and terms, is long"}
Sia $x_1 : C_1, \dots, x_k : C_k \vdash M : A$, sia $\rho$ un ambiente il cui dominio contiene le variabili di tipo libere di $M$, di $A$ e dei $C_i$, e sia $(a_i, b_i) \in [\![C_i]\!]\rho$ per ogni $i$. Scriviamo $\vec{x} := \vec{a}$ per la sostituzione di ogni $a_i$ al posto di $x_i$, e siano $M_1 = (\rho_1 M)[\vec{x} := \vec{a}]$ e $M_2 = (\rho_2 M)[\vec{x} := \vec{b}]$. Allora $(M_1, M_2) \in [\![A]\!]\rho$. In particolare $(M, M) \in [\![A]\!]$ per ogni termine chiuso $M$ di un tipo chiuso $A$.
:::

::: proof
Per induzione sulla derivazione, per tutti i $\rho$, $\vec{a}$ e $\vec{b}$ insieme. Per un sottotermine $P$, $P_1$ e $P_2$ sono definiti come $M_1$ e $M_2$.

Se $M$ è $x_i$, allora $(M_1, M_2) = (a_i, b_i)$, che è in $[\![C_i]\!]\rho$ per ipotesi. Se $M = P\,N$ con $P : B \to A$ e $N : B$, l'ipotesi induttiva dà $(P_1, P_2) \in [\![B \to A]\!]\rho$ e $(N_1, N_2) \in [\![B]\!]\rho$, e il punto 2 dà $(P_1 N_1, P_2 N_2) \in [\![A]\!]\rho$.

Se $M = \lambda y{:}B.P$ con $A = B \to D$, sia $(a, b) \in [\![B]\!]\rho$. Allora $M_1\,a \to_\beta (\rho_1 P)[\vec{x} := \vec{a}, y := a]$, e lo stesso vale per $M_2\,b$, con $\vec{b}$ e $b$. L'ipotesi induttiva per $P$, con la coppia $(a, b)$ per $y$, mette questi due termini in $[\![D]\!]\rho$, e la parte 1 del @lem:sysf-relation ci mette anche $(M_1\,a, M_2\,b)$.

Se $M = \Lambda X.P$ con $A = \forall X.D$ e $X$ non libera nei $C_i$, rinominiamo $X$ in modo che $X \notin \operatorname{dom}(\rho)$. Siano $B$, $C$ tipi chiusi, $R : B \leftrightarrow C$, e $\rho' = \rho[X \mapsto R]$. Allora $M_1\,[B] \to_\beta (\rho'_1 P)[\vec{x} := \vec{a}]$, poiché gli $a_i$ sono chiusi, e lo stesso vale per $M_2\,[C]$. Per la parte 2 del @lem:sysf-relation, $(a_i, b_i) \in [\![C_i]\!]\rho'$, poiché $X$ non è libera in $C_i$. Quindi l'ipotesi induttiva con $\rho'$ e la parte 1 danno $(M_1\,[B], M_2\,[C]) \in [\![D]\!]\rho'$. Questo vale per tutti i $B$, $C$ e $R$, quindi $(M_1, M_2) \in [\![\forall X.D]\!]\rho$.

Se $M = P\,[B]$ con $P : \forall X.D$ e $A = D[X := B]$, l'ipotesi induttiva dà $(P_1, P_2) \in [\![\forall X.D]\!]\rho$. Il punto 3 con i tipi $\rho_1 B$, $\rho_2 B$ e la relazione $[\![B]\!]\rho$ dà $(P_1\,[\rho_1 B], P_2\,[\rho_2 B]) \in [\![D]\!]\rho[X \mapsto [\![B]\!]\rho]$, che è $[\![D[X := B]]\!]\rho$ per la parte 3 del @lem:sysf-relation. I due termini sono $M_1$ e $M_2$.
:::

Il teorema afferma che ogni termine del Sistema F è correlato a sé stesso: questa è la **parametricità**. La dimostrazione non richiede la normalizzazione.

## Teoremi gratuiti

Il teorema di astrazione dà informazioni su un termine chiuso a partire dal suo tipo, senza guardare il termine. Wadler li chiamò **teoremi gratuiti** [@wadler1989b].

::: theorem thm:sysf-identity (Identità) {lean="none: the proof needs the abstraction theorem, which is not yet in Lean"}
Se $\vdash M : \forall X.X \to X$, allora $M\,[B]\,b =_\beta b$ per ogni tipo chiuso $B$ e ogni termine chiuso $b$ del tipo $B$.
:::

::: proof
Per il @thm:sysf-abstraction, $(M, M) \in [\![\forall X.X \to X]\!]$. Sia $R : B \leftrightarrow B$ l'insieme delle coppie $(u, v)$ con $u =_\beta b$ e $v =_\beta b$, una relazione. Il punto 3 con $B$, $B$ e $R$ dà $(M\,[B], M\,[B]) \in [\![X \to X]\!]\rho$ con $\rho X = R$. Poiché $(b, b) \in R$, il punto 2 dà $(M\,[B]\,b, M\,[B]\,b) \in R$, quindi $M\,[B]\,b =_\beta b$.
:::

Con la normalizzazione del Capitolo 6 c'è una seconda dimostrazione a partire dalle forme normali, come nella @prop:sysf-booleans.

Un termine $r$ del tipo $\forall X.\mathrm{List}\,X \to \mathrm{List}\,X$ riordina liste senza guardare i loro elementi: può scartarli, copiarli o riordinarli, ma lo fa allo stesso modo a ogni tipo. Quindi commuta con $\mathrm{map}$. Per termini chiusi $b_1, \dots, b_n$ del tipo $B$, la lista standard $[b_1, \dots, b_n]_B$ è $\mathrm{cons}\,[B]\,b_1\,(\cdots (\mathrm{cons}\,[B]\,b_n\,(\mathrm{nil}\,[B])) \cdots)$.

::: proposition prop:sysf-map (Teorema gratuito delle liste) {lean="none: the proof needs the abstraction theorem, which is not yet in Lean"}
Sia $\vdash r : \forall X.\mathrm{List}\,X \to \mathrm{List}\,X$, sia $f$ un termine chiuso del tipo $B \to C$, e siano $l = [b_1, \dots, b_n]_B$ e $l' = [f\,b_1, \dots, f\,b_n]_C$. Allora
$$ \mathrm{map}\,[B]\,[C]\,f\,(r\,[B]\,l) =_\beta r\,[C]\,l'\,[\mathrm{List}\,C]\,(\mathrm{cons}\,[C])\,(\mathrm{nil}\,[C]). $$
:::

::: proof
Sia $R : B \leftrightarrow C$ l'insieme delle coppie $(u, v)$ con $f\,u =_\beta v$, una relazione, e $\rho X = R$.

Prima di tutto, $(l, l') \in [\![\mathrm{List}\,X]\!]\rho$. Siano $D$, $E$ tipi chiusi, $S : D \leftrightarrow E$, $(c_1, c_2) \in [\![X \to Y \to Y]\!]\rho[Y \mapsto S]$ e $(n_1, n_2) \in S$. Poiché $\mathrm{cons}\,[B]\,b\,t\,[D]\,c\,n$ si riduce a $c\,b\,(t\,[D]\,c\,n)$, il termine $l\,[D]\,c_1\,n_1$ è β-uguale a $c_1\,b_1\,(\cdots (c_1\,b_n\,n_1) \cdots)$, e $l'\,[E]\,c_2\,n_2$ a $c_2\,(f\,b_1)\,(\cdots (c_2\,(f\,b_n)\,n_2) \cdots)$. Ogni coppia $(b_i, f\,b_i)$ è in $R$, quindi per il punto 2, dall'interno verso l'esterno, questi due termini sono in relazione secondo $S$, usando la parte 1 del @lem:sysf-relation.

Per il @thm:sysf-abstraction e i punti 3 e 2, $(r\,[B]\,l, r\,[C]\,l') \in [\![\mathrm{List}\,X]\!]\rho$. Usiamo il punto 3 con $D = E = \mathrm{List}\,C$ e la relazione $S$ di β-uguaglianza, e poi il punto 2 con
$$ c_1 = \lambda a{:}B.\lambda t{:}\mathrm{List}\,C.\mathrm{cons}\,[C]\,(f\,a)\,t, \qquad c_2 = \mathrm{cons}\,[C], \qquad n_1 = n_2 = \mathrm{nil}\,[C]. $$
La coppia $(c_1, c_2)$ è in $[\![X \to Y \to Y]\!]\rho[Y \mapsto S]$: se $f\,a =_\beta a'$ e $t =_\beta t'$, allora $c_1\,a\,t =_\beta \mathrm{cons}\,[C]\,a'\,t'$. Quindi $r\,[B]\,l\,[\mathrm{List}\,C]\,c_1\,n_1 =_\beta r\,[C]\,l'\,[\mathrm{List}\,C]\,c_2\,n_2$. Il membro di sinistra è β-uguale a $\mathrm{map}\,[B]\,[C]\,f\,(r\,[B]\,l)$ per la definizione di $\mathrm{map}$.
:::

Il membro di destra ricostruisce la lista $r\,[C]\,l'$ con $\mathrm{cons}$ e $\mathrm{nil}$. Se $r\,[C]\,l'$ è β-uguale a una lista standard, la ricostruzione dà la stessa lista, e il teorema si legge $\mathrm{map}\,f \circ r_B = r_C \circ \mathrm{map}\,f$ sulle liste standard (@fig:sysf-free-theorem). La funzione `FreeTheorem` verifica l'equazione su termini cancellati:

```go file=examples/F7/sysf/reduce.go region=sysf-free
// FreeTheorem gives the erased normal forms of map f (r l) and
// r l' [List] cons nil, for l = [u, v, w] and l' = [f u, f v, f w],
// and whether they are equal.
func FreeTheorem(r *Term) (lhs, rhs *ulc.Term, equal bool) {
    f, u, v, w := ulc.NVar("f"), ulc.NVar("u"), ulc.NVar("v"), ulc.NVar("w")
    l := list(u, v, w)
    l2 := list(app(f, u), app(f, v), app(f, w))
    left := app(Erase(defs["map"]), f, app(Erase(r), l))
    right := app(Erase(r), l2, Erase(defs["cons"]), Erase(defs["nil"]))
    lhs, rhs = nf(left), nf(right)
    return lhs, rhs, ulc.Equal(lhs, rhs)
}
```

Il comando `sysf -free` verifica tre termini. Per $r = \mathrm{rev}$ stampa le due forme normali, che sono uguali:

```text
r = rev : ∀A.List A → List A
  map f (r l)    λc.λn.c(fw)(c(fv)(c(fu)n))
  r l′ cons nil  λc.λn.c(fw)(c(fv)(c(fu)n))
  equal true
```

::: figure fig:sysf-free-theorem {fig=f7-sysf-free-theorem width=1.0}
Il teorema gratuito delle liste per $r = \mathrm{rev}$. La riga superiore è $\mathrm{rev}\,[B]$ sulla lista $[u, v, w]$, quella inferiore è $\mathrm{rev}\,[C]$ su $[f\,u, f\,v, f\,w]$, e le frecce verticali sono $\mathrm{map}\,f$. Entrambi i percorsi dall'angolo in alto a sinistra danno $[f\,w, f\,v, f\,u]$, le forme normali stampate da `sysf -free`.
:::

::: check chk:sysf-parametricity
1. Scrivi esplicitamente $(f, g) \in [\![\forall X.X \to X \to X]\!]$ con i punti 3 e 2.
2. Nella dimostrazione del @thm:sysf-identity, perché $R$ è chiusa per conversione?
3. Che cosa afferma la @prop:sysf-map per $r = \Lambda X.\lambda l{:}\mathrm{List}\,X.\mathrm{nil}\,[X]$?
:::
