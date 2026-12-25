---
title: Esercizi
source: content/F7-type-theory/05-system-f/exercises.md
source_hash: "06abccbc"
translator: agent
reviewed_by: ""
---

::: exercise exr:sysf-derive {level=1}
Scrivi le derivazioni di $\vdash \mathrm{id}\,[\mathrm{Bool}]\,\mathrm{true} : \mathrm{Bool}$ e di $\vdash \mathrm{comp} : \forall X.\forall Y.\forall Z.(Y \to Z) \to (X \to Y) \to X \to Z$, con $\mathrm{comp}$ come nella @sec:sysf-why. Indica la regola a ogni passo e confronta con `sysf -check`.
:::

::: exercise exr:sysf-typable {level=1}
Per ciascun termine trova il tipo, oppure indica la regola in cui ogni tentativo fallisce e il motivo.

1. $\Lambda X.\lambda x{:}X.\lambda f{:}X \to X.f\,(f\,x)$
2. $\lambda x{:}\forall X.X \to X.x\,x$
3. $\Lambda X.\lambda x{:}X.x\,[X]$
:::

::: exercise exr:sysf-bool-ops {level=1}
Scrivi $\mathrm{or} : \mathrm{Bool} \to \mathrm{Bool} \to \mathrm{Bool}$ con una sola istanza del primo argomento. Riduci $\mathrm{or}\,\mathrm{false}\,\mathrm{true}$ a mano in ordine normale, conta i passi $\beta$ e $\beta\forall$ e confronta con `sysf -norm`.
:::

::: exercise exr:sysf-exp {level=2}
Sia $\mathrm{exp}_1 = \lambda m{:}\mathrm{Nat}.\lambda n{:}\mathrm{Nat}.n\,[\mathrm{Nat}]\,(\mathrm{mul}\,m)\,\overline{1}$ e $\mathrm{exp}_2 = \lambda m{:}\mathrm{Nat}.\lambda n{:}\mathrm{Nat}.\Lambda X.n\,[X \to X]\,(m\,[X])$.

1. Dimostra che entrambi hanno tipo $\mathrm{Nat} \to \mathrm{Nat} \to \mathrm{Nat}$ e che entrambi mandano $\overline{m}$, $\overline{n}$ a un termine β-uguale a $\overline{m^n}$ quando $n \ge 1$. Che cosa produce $\mathrm{exp}_2$ per $n = 0$?
2. Conta i passi di entrambi su $\overline{2}$, $\overline{3}$ con `sysf -norm` e spiega la differenza.
3. Quale dei due è tipabile nel λ-calcolo con tipi semplici, con $\mathrm{Nat}$ sostituito da $N_A$ per un $A$ fissato?
:::

::: exercise exr:sysf-sum-swap {level=2}
Scrivi un termine chiuso $\mathrm{swap} : \forall A.\forall B.A + B \to B + A$ con la libreria della @sec:sysf-encodings, e dimostra che $\mathrm{swap}\,[A]\,[B]\,(\mathrm{inl}\,[A]\,[B]\,a) =_\beta \mathrm{inr}\,[B]\,[A]\,a$. Verifica il caso $A = \mathrm{Nat}$, $B = \mathrm{Bool}$, $a = \overline{2}$ con `sysf -norm`.
:::

::: exercise exr:sysf-two-points {level=2}
Sia $\vdash M : \mathrm{Bool}$. Con il @thm:sysf-abstraction e la relazione $R : \mathrm{Bool} \leftrightarrow B$ delle coppie $(u, v)$ con $u\,[B]\,b\,c =_\beta v$, dimostra che $M\,[B]\,b\,c =_\beta M\,[\mathrm{Bool}]\,\mathrm{true}\,\mathrm{false}\,[B]\,b\,c$ per ogni tipo chiuso $B$ e termini chiusi $b$, $c$ di tipo $B$. Non usare la normalizzazione.
:::

::: exercise exr:sysf-exists {level=2}
Sia $T = \exists Y.Y \times (Y \to \mathrm{Bool})$, un tipo di oggetti con uno stato nascosto e un metodo.

1. Dimostra che $\mathrm{pack} = \Lambda X.\lambda k{:}(\forall Y.Y \times (Y \to \mathrm{Bool}) \to X).k\,[\mathrm{Bool}]\,(\mathrm{pair}\,[\mathrm{Bool}]\,[\mathrm{Bool} \to \mathrm{Bool}]\,\mathrm{true}\,\mathrm{not})$ ha tipo $T$, usando la parte 4 della @prop:sysf-connectives.
2. Scrivi un termine chiuso $\mathrm{run} : T \to \mathrm{Bool}$ che applica il metodo allo stato, e riduci $\mathrm{run}\,\mathrm{pack}$ con `sysf -norm`.
3. Perché l'eliminazione di $\exists$ non permette a un programma di estrarre lo stato da un termine di tipo $T$?
:::

::: exercise exr:sysf-lean-connectives {level=2 lean=true}
Nello stile della @sec:sysf-logic, definisci in Lean `ImpOr (A B : Prop) : Prop` e `ImpEx {α : Type} (P : α → Prop) : Prop` tramite le definizioni impredicative di $\vee$ ed $\exists$, dimostra `ImpOr A B ↔ A ∨ B` e `ImpEx P ↔ ∃ a, P a`, e verifica con `#print axioms` che le dimostrazioni non usano nessun assioma.
:::

::: lean exr:sysf-lean-connectives
:::

::: exercise exr:sysf-erasure {level=3}
1. Dimostra che $|M[x := N]| = |M|[x := |N|]$ e $|M[X := B]| = |M|$.
2. Dimostra che un passo $\beta$ $M \to_\beta N$ dà $|M| \to_\beta |N|$, e che un passo $\beta\forall$ dà $|M| = |N|$.
3. Dimostra che ogni riduzione che usa solo passi $\beta\forall$ è finita.
4. Concludi che $M$ è fortemente normalizzante se lo è $|M|$.
:::

::: exercise exr:sysf-numeral-free {level=3}
Sia $\vdash M : \mathrm{Nat}$ e siano $h : B \to C$, $k : B \to B$, $k' : C \to C$ e $b : B$ termini chiusi tali che $h\,(k\,u) =_\beta k'\,(h\,u)$ per ogni $u$ chiuso del tipo $B$. Dimostra che $h\,(M\,[B]\,k\,b) =_\beta M\,[C]\,k'\,(h\,b)$. Che cosa dice per $M = \overline{n}$, e che cosa per $M = \Lambda X.\lambda f{:}X \to X.f$?
:::

::: exercise exr:sysf-identity-extension {level=3}
Dimostra che $(b, b\,[\mathrm{Bool}]\,\mathrm{true}\,\mathrm{false}) \in [\![\mathrm{Bool}]\!]$ per ogni termine chiuso $b$ di tipo $\mathrm{Bool}$, senza normalizzazione. Usa il @thm:sysf-abstraction per $b$ e, per una data $R : B \leftrightarrow C$ e $(u, u'), (v, v') \in R$, la relazione $R'' : B \leftrightarrow \mathrm{Bool}$ delle coppie $(x, y)$ con $(x, y\,[C]\,u'\,v') \in R$.
:::

::: exercise exr:sysf-filter {level=3}
Enuncia e dimostra il teorema gratuito del tipo $\forall X.(X \to \mathrm{Bool}) \to \mathrm{List}\,X \to \mathrm{List}\,X$, nella forma della @prop:sysf-map. Per un termine $s$ di questo tipo, $f : B \to C$ chiuso e $p : C \to \mathrm{Bool}$, e liste standard $l$ e $l'$ come in quella proposizione, confronta $\mathrm{map}\,[B]\,[C]\,f\,(s\,[B]\,(\lambda u{:}B.p\,(f\,u))\,l)$ con $s\,[C]\,p\,l'$. Che cosa dice questo su una funzione che filtra una lista?
:::

::: exercise exr:sysf-wadler1989 {level=4 source=wadler1989b}
Sia $\vdash m : \forall X.\forall Y.(X \to Y) \to \mathrm{List}\,X \to \mathrm{List}\,Y$, sia $f : B \to C$ chiuso e $l = [b_1, \dots, b_n]_B$. Dimostra
$$ m\,[B]\,[C]\,f\,l\,[\mathrm{List}\,C]\,(\mathrm{cons}\,[C])\,(\mathrm{nil}\,[C]) =_\beta \mathrm{map}\,[B]\,[C]\,f\,(m\,[B]\,[B]\,(\lambda x{:}B.x)\,l). $$
Quindi un termine che ha il tipo di $\mathrm{map}$ è determinato, a meno della ricostruzione, da ciò che fa con la funzione identità. Usa il @thm:sysf-abstraction con $X$ mandata nella β-uguaglianza su $B$ e $Y$ nel grafo di $f$.
:::

::: exercise exr:sysf-reynolds1984 {level=4 source=reynolds1984}
Sia $D$ un insieme con almeno due elementi, e sia $F(S) = (S \to D) \to D$ per insiemi $S$, dove $S \to D$ è l'insieme di tutte le funzioni. Per $g \colon S \to S'$ sia $F(g)(\varphi) = \lambda q.\varphi(q \circ g)$.

1. Dimostra che $F$ è un funtore da $\mathsf{Set}$ a $\mathsf{Set}$.
2. Un'$F$-algebra è un insieme $T$ con una funzione $\mathrm{in} \colon F(T) \to T$, ed è iniziale se per ogni algebra $(S, a)$ esiste esattamente un $h \colon T \to S$ con $h \circ \mathrm{in} = a \circ F(h)$. Dimostra che $\mathrm{in}$ è allora una biiezione.
3. Dimostra con il teorema di Cantor che non esiste un'iniezione da $F(S)$ in $S$ per nessun insieme $S$.
4. Sia un modello come nel @thm:sysf-reynolds, e sia $D$ l'insieme di $\mathrm{Bool}$. Il passo difficile della dimostrazione costruisce, dall'insieme del tipo $\forall X.(F(X) \to X) \to X$, un'$F$-algebra iniziale. Dai per buono questo passo e completa la dimostrazione.
:::
