---
title: Soluzioni
source: content/F7-type-theory/05-system-f/solutions.md
source_hash: "eb01b144"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:sysf-rules
1. $\mathrm{id} = \Lambda X.\lambda x{:}X.x$ ha tipo $\forall X.X \to X$ per var, ${\to}\mathrm{I}$ e ${\forall}\mathrm{I}$. Poi ${\forall}\mathrm{E}$ con $B = \forall X.X \to X$ dà $\vdash \mathrm{id}\,[\forall X.X \to X] : (\forall X.X \to X) \to \forall X.X \to X$, e ${\to}\mathrm{E}$ con la seconda copia di $\mathrm{id}$ dà il tipo $\forall X.X \to X$. `sysf -check` stampa lo stesso albero con $\mathrm{id}$ come foglia.
2. $\forall W.X \to W \to Y$: la variabile legata $Y$ viene rinominata, così la $Y$ sostituita non viene catturata.
3. Un passo $\beta\forall$ verso $(\lambda x{:}A.x)\,N$, poi un passo $\beta$ verso $N$. Le cancellazioni sono $(\lambda x.x)\,|N|$, ancora $(\lambda x.x)\,|N|$, e $|N|$.
:::

::: answer chk:sysf-encodings
1. $\mathrm{and} = \lambda a{:}\mathrm{Bool}.\lambda b{:}\mathrm{Bool}.a\,[\mathrm{Bool}]\,b\,\mathrm{false}$.
2. Non ha la forma $\Lambda X.\lambda f.\lambda x.f^n x$, poiché non ha una $\lambda x$. Applicato a $[A]$, $f$ e $a$ dà $f\,a$, come fa $\overline{1}$; la sua espansione η è $\overline{1}$.
3. $\mathrm{cons}\,[A]\,a\,(\mathrm{cons}\,[A]\,b\,(\mathrm{nil}\,[A]))$. La concatenazione è $\Lambda X.\lambda c{:}A \to X \to X.\lambda n{:}X.c\,a\,(c\,b\,n)$, la forma normale di $[a, b]$; `sysf -norm` la trova in $26$ passi per $a = \overline{1}$, $b = \overline{2}$.
:::

::: answer chk:sysf-logic
1. $\lambda p{:}A \wedge B.\Lambda X.\lambda k{:}B \to A \to X.p\,[X]\,(\lambda a{:}A.\lambda b{:}B.k\,b\,a)$.
2. $\Lambda X.\lambda k{:}(\forall Y.Y \to X).k\,[\forall Z.Z \to Z]\,\mathrm{id}$, per la parte 4 della @prop:sysf-connectives con $B = \forall Z.Z \to Z$ e $M = \mathrm{id}$. La formula dice che qualche proposizione vale, e $\forall Z.Z \to Z$ è una di queste.
3. Altrimenti la regola dimostrerebbe troppo. Con $A = Y$, $C = Y$ e $N = y$ trasformerebbe una dimostrazione chiusa di $\exists Y.Y$ in una dimostrazione di $Y$ senza ipotesi aperte, e ${\forall}\mathrm{I}$ darebbe allora una dimostrazione chiusa di $\bot$. In termini, $P\,[Y]$ richiede un argomento di tipo $\forall Y'.Y' \to Y$, dopo la rinomina della variabile legata, e $\Lambda Y.\lambda y{:}Y.y$ non ha questo tipo.
:::

::: answer chk:sysf-parametricity
1. Per tutti i tipi chiusi $B$, $C$, tutte le $R : B \leftrightarrow C$ e tutte le coppie $(b, c), (b', c') \in R$: $(f\,[B]\,b\,b', g\,[C]\,c\,c') \in R$.
2. Se $u =_\beta b$ e $u =_\beta u'$, allora $u' =_\beta b$, poiché $=_\beta$ è un'equivalenza; lo stesso vale per $v$.
3. Entrambi i membri sono β-uguali a $\mathrm{nil}\,[C]$: l'immagine della lista vuota è vuota. La proposizione non dice altro per questo $r$.
:::

## Soluzioni

::: solution exr:sysf-derive
Per $\mathrm{id}\,[\mathrm{Bool}]\,\mathrm{true}$: ${\to}\mathrm{E}$ con le premesse $\vdash \mathrm{id}\,[\mathrm{Bool}] : \mathrm{Bool} \to \mathrm{Bool}$, per ${\forall}\mathrm{E}$ da $\vdash \mathrm{id} : \forall X.X \to X$, e $\vdash \mathrm{true} : \mathrm{Bool}$, per ${\forall}\mathrm{I}$ dopo due ${\to}\mathrm{I}$ e la var $x : X, y : X \vdash x : X$. Per $\mathrm{comp}$: nel contesto $g : Y \to Z, f : X \to Y, x : X$, ${\to}\mathrm{E}$ dà $f\,x : Y$ e poi $g\,(f\,x) : Z$; tre ${\to}\mathrm{I}$ danno $(Y \to Z) \to (X \to Y) \to X \to Z$ nel contesto vuoto, e tre ${\forall}\mathrm{I}$, le cui condizioni sulla variabile valgono poiché il contesto è vuoto, danno il tipo. `sysf -check` stampa $\mathrm{id}$ e $\mathrm{true}$ come foglie `def`.
:::

::: solution exr:sysf-typable
1. $\forall X.X \to (X \to X) \to X$.
2. Fallisce in ${\to}\mathrm{E}$: $x$ ha tipo $\forall X.X \to X$, che non è una freccia. Il termine richiede un'istanza, come in $x\,[\forall X.X \to X]\,x$.
3. Fallisce in ${\forall}\mathrm{E}$: $x$ ha tipo $X$, che non è un tipo $\forall X.A$.
:::

::: solution exr:sysf-bool-ops
$\mathrm{or} = \lambda a{:}\mathrm{Bool}.\lambda b{:}\mathrm{Bool}.a\,[\mathrm{Bool}]\,\mathrm{true}\,b$. In ordine normale, $\mathrm{or}\,\mathrm{false}\,\mathrm{true}$ richiede due passi $\beta$ per arrivare a $\mathrm{false}\,[\mathrm{Bool}]\,\mathrm{true}\,\mathrm{true}$, un passo $\beta\forall$ per arrivare a $(\lambda x{:}\mathrm{Bool}.\lambda y{:}\mathrm{Bool}.y)\,\mathrm{true}\,\mathrm{true}$, e due passi $\beta$ per arrivare a $\mathrm{true}$: $4$ passi $\beta$ e $1$ passo $\beta\forall$, come stampa `sysf -norm`.
:::

::: solution exr:sysf-exp
1. In $\mathrm{exp}_1$, $n\,[\mathrm{Nat}] : (\mathrm{Nat} \to \mathrm{Nat}) \to \mathrm{Nat} \to \mathrm{Nat}$ e $\mathrm{mul}\,m : \mathrm{Nat} \to \mathrm{Nat}$. In $\mathrm{exp}_2$, $m\,[X] : (X \to X) \to X \to X$, che è $(X \to X) \to (X \to X)$, quindi $n\,[X \to X]\,(m\,[X]) : (X \to X) \to X \to X$, e ${\forall}\mathrm{I}$ dà $\mathrm{Nat}$. Per la @prop:sysf-numerals, $\mathrm{exp}_1\,\overline{m}\,\overline{n} \twoheadrightarrow_\beta (\mathrm{mul}\,\overline{m})^n\,\overline{1} \twoheadrightarrow_\beta \overline{m^n}$. Per $\mathrm{exp}_2$, $\overline{m}\,[X]\,f \twoheadrightarrow_\beta \lambda x{:}X.f^m x$ e $\overline{m}\,[X]\,(\lambda x{:}X.f^j x) \twoheadrightarrow_\beta \lambda x{:}X.f^{jm} x$. Quindi per induzione su $n \ge 1$ l'applicazione $n$-pla di $\overline{m}\,[X]$ a $f$ dà $\lambda x{:}X.f^{m^n} x$, e $\mathrm{exp}_2\,\overline{m}\,\overline{n} \twoheadrightarrow_\beta \overline{m^n}$. Per $n = 0$ l'applicazione $0$-pla dà $f$, quindi $\mathrm{exp}_2\,\overline{m}\,\overline{0} \twoheadrightarrow_\beta \Lambda X.\lambda f{:}X \to X.f$, l'altro termine in forma normale della @prop:sysf-booleans. È una forma normale diversa da $\overline{1}$, quindi per il @thm:sysf-church-rosser non è β-uguale a $\overline{1}$, benché $\overline{1}$ sia la sua espansione η.
2. Su $\overline{2}$, $\overline{3}$: $\mathrm{exp}_1$ richiede $206$ passi ($160$ $\beta$, $46$ $\beta\forall$), mentre $\mathrm{exp}_2$ ne richiede $24$ ($16$ $\beta$, $8$ $\beta\forall$). Il primo costruisce ogni potenza come numerale tramite addizioni ripetute; il secondo compone iteratori, e il numerale $\overline{8}$ appare solo nella forma normale.
3. Nessuno dei due, con un solo $N_A$ per tutti. La cancellazione $\lambda m.\lambda n.n\,(\mathrm{mul}\,m)\,\overline{1}$ richiede $n : N_{N_A}$, mentre la cancellazione $\lambda m.\lambda n.n\,m$ di $\mathrm{exp}_2$ richiede $m : N_A$ e $n : N_{A \to A}$. Nel Sistema F un solo numerale si usa con entrambi i tipi.
:::

::: solution exr:sysf-sum-swap
$\mathrm{swap} = \Lambda A.\Lambda B.\lambda s{:}A + B.s\,[B + A]\,(\mathrm{inr}\,[B]\,[A])\,(\mathrm{inl}\,[B]\,[A])$; la prima funzione ha tipo $A \to B + A$ e la seconda $B \to B + A$. Quindi $\mathrm{swap}\,[A]\,[B]\,(\mathrm{inl}\,[A]\,[B]\,a) \twoheadrightarrow_\beta \mathrm{inl}\,[A]\,[B]\,a\,[B + A]\,(\mathrm{inr}\,[B]\,[A])\,(\mathrm{inl}\,[B]\,[A]) \twoheadrightarrow_\beta \mathrm{inr}\,[B]\,[A]\,a$. Per $\overline{2}$, `sysf -norm` richiede $12$ passi ($5$ $\beta$, $7$ $\beta\forall$) per arrivare alla forma normale di $\mathrm{inr}\,[\mathrm{Bool}]\,[\mathrm{Nat}]\,\overline{2}$.
:::

::: solution exr:sysf-two-points
$R$ è chiusa per conversione, $(\mathrm{true}, b) \in R$ poiché $\mathrm{true}\,[B]\,b\,c =_\beta b$, e $(\mathrm{false}, c) \in R$. Per il @thm:sysf-abstraction, $(M, M) \in [\![\forall X.X \to X \to X]\!]$. Il punto 3 con $\mathrm{Bool}$, $B$ e $R$, e il punto 2 due volte, danno $(M\,[\mathrm{Bool}]\,\mathrm{true}\,\mathrm{false}, M\,[B]\,b\,c) \in R$, che è la tesi.
:::

::: solution exr:sysf-exists
1. Prendi $A = Y \times (Y \to \mathrm{Bool})$, $B = \mathrm{Bool}$ e $M = \mathrm{pair}\,[\mathrm{Bool}]\,[\mathrm{Bool} \to \mathrm{Bool}]\,\mathrm{true}\,\mathrm{not}$, di tipo $A[Y := \mathrm{Bool}]$.
2. $\mathrm{run} = \lambda p{:}T.p\,[\mathrm{Bool}]\,(\Lambda Y.\lambda q{:}Y \times (Y \to \mathrm{Bool}).\mathrm{snd}\,[Y]\,[Y \to \mathrm{Bool}]\,q\,(\mathrm{fst}\,[Y]\,[Y \to \mathrm{Bool}]\,q))$, l'eliminazione con $C = \mathrm{Bool}$. `sysf -norm` richiede $31$ passi ($18$ $\beta$, $13$ $\beta\forall$) per arrivare a $\mathrm{false}$, il valore di $\mathrm{not}\,\mathrm{true}$.
3. Lo stato ha tipo $Y$. Per restituirlo, l'eliminazione richiede $C = Y$, ma la condizione sulla variabile vieta $Y$ in $C$. Un programma può usare lo stato solo attraverso il metodo. È così che un tipo $\exists Y.A$ nasconde il tipo dei dati.
:::

::: solution exr:sysf-lean-connectives
```lean
def ImpOr (A B : Prop) : Prop := ∀ C : Prop, (A → C) → (B → C) → C
def ImpEx {α : Type} (P : α → Prop) : Prop := ∀ C : Prop, (∀ a, P a → C) → C

theorem impOr_iff (A B : Prop) : ImpOr A B ↔ A ∨ B :=
  Iff.intro (fun h => h (A ∨ B) Or.inl Or.inr) (fun h _ f g => h.elim f g)

theorem impEx_iff {α : Type} (P : α → Prop) : ImpEx P ↔ ∃ a, P a :=
  Iff.intro (fun h => h (∃ a, P a) (fun a p => ⟨a, p⟩)) (fun ⟨a, p⟩ _ k => k a p)

#print axioms impOr_iff  -- does not depend on any axioms
#print axioms impEx_iff  -- does not depend on any axioms
```
:::

::: solution exr:sysf-erasure
1. Per induzione su $M$; la cancellazione elimina i tipi, e la sostituzione di un tipo cambia solo tipi.
2. Alla radice, $|(\lambda x{:}A.M)\,N| = (\lambda x.|M|)\,|N| \to_\beta |M|[x := |N|] = |M[x := N]|$ per la parte 1, e $|(\Lambda X.M)\,[B]| = |M| = |M[X := B]|$. Un passo all'interno di un termine dà un passo nello stesso punto della cancellazione, oppure nessuno se è un passo $\beta\forall$.
3. Un passo $\beta\forall$ toglie una $\Lambda$ e non ne aggiunge, poiché $M[X := B]$ cambia solo tipi. Quindi il numero delle $\Lambda$ nel termine diminuisce.
4. Per la parte 3 una riduzione infinita di $M$ ha infiniti passi $\beta$, e per la parte 2 la sua cancellazione è una riduzione infinita di $|M|$.
:::

::: solution exr:sysf-numeral-free
Sia $\rho X = R$, la relazione formata dalle coppie $(u, v)$ con $h\,u =_\beta v$. Allora $(k, k') \in [\![X \to X]\!]\rho$: se $h\,u =_\beta v$, allora $h\,(k\,u) =_\beta k'\,(h\,u) =_\beta k'\,v$. Inoltre $(b, h\,b) \in R$. Per il @thm:sysf-abstraction e i punti 3 e 2, $(M\,[B]\,k\,b, M\,[C]\,k'\,(h\,b)) \in R$, la tesi. Per $\overline{n}$ dice $h\,(k^n b) =_\beta k'^n (h\,b)$. Per $\Lambda X.\lambda f{:}X \to X.f$ dice $h\,(k\,b) =_\beta k'\,(h\,b)$, il caso $n = 1$.
:::

::: solution exr:sysf-identity-extension
Sia $b' = b\,[\mathrm{Bool}]\,\mathrm{true}\,\mathrm{false}$, e siano dati $B$, $C$, $R$ e $(u, u'), (v, v') \in R$. Dobbiamo avere $(b\,[B]\,u\,v, b'\,[C]\,u'\,v') \in R$. La relazione $R''$ è chiusa per conversione. Poiché $\mathrm{true}\,[C]\,u'\,v' =_\beta u'$, $(u, \mathrm{true}) \in R''$, e nello stesso modo $(v, \mathrm{false}) \in R''$. Per il @thm:sysf-abstraction, $(b, b) \in [\![\mathrm{Bool}]\!]$, quindi il punto 3 con $B$, $\mathrm{Bool}$ e $R''$ dà $(b\,[B]\,u\,v, b') \in R''$, cioè $(b\,[B]\,u\,v, b'\,[C]\,u'\,v') \in R$.
:::

::: solution exr:sysf-filter
Il teorema è $\mathrm{map}\,[B]\,[C]\,f\,(s\,[B]\,(\lambda u{:}B.p\,(f\,u))\,l) =_\beta s\,[C]\,p\,l'\,[\mathrm{List}\,C]\,(\mathrm{cons}\,[C])\,(\mathrm{nil}\,[C])$. Sia $\rho X = R$ il grafo di $f$, come nella dimostrazione della @prop:sysf-map. Per il @thm:sysf-abstraction, $(t, t) \in [\![\mathrm{Bool}]\!]$ per ogni $t$ chiuso di tipo $\mathrm{Bool}$, quindi per la parte 1 del @lem:sysf-relation ogni coppia di termini chiusi β-uguali di $\mathrm{Bool}$ è in $[\![\mathrm{Bool}]\!]$. Quindi $(\lambda u{:}B.p\,(f\,u), p) \in [\![X \to \mathrm{Bool}]\!]\rho$: se $f\,u =_\beta v$, allora $p\,(f\,u) =_\beta p\,v$. Con $(l, l') \in [\![\mathrm{List}\,X]\!]\rho$ preso da quella dimostrazione, $(s\,[B]\,(\lambda u.p\,(f\,u))\,l, s\,[C]\,p\,l') \in [\![\mathrm{List}\,X]\!]\rho$, e la conclusione di quella dimostrazione dà il teorema. Per un filtro dice che applicare $f$ e poi tenere le voci che soddisfano $p$ equivale a tenere le voci la cui immagine soddisfa $p$ e poi applicare $f$.
:::

::: solution exr:sysf-wadler1989
Sia $E : B \leftrightarrow B$ l'uguaglianza β, $G : B \leftrightarrow C$ il grafo di $f$, e $\rho$ mandi $X$ in $E$ e $Y$ in $G$. Per il @thm:sysf-abstraction e il punto 3 due volte, $(m\,[B]\,[B], m\,[B]\,[C]) \in [\![(X \to Y) \to \mathrm{List}\,X \to \mathrm{List}\,Y]\!]\rho$. La coppia $(\lambda x{:}B.x, f)$ è in $[\![X \to Y]\!]\rho$, poiché $u =_\beta u'$ dà $f\,((\lambda x.x)\,u) =_\beta f\,u'$. Il primo passo della dimostrazione della @prop:sysf-map, con l'identità per $f$, dà $(l, l) \in [\![\mathrm{List}\,X]\!]\rho$. Quindi $(m\,[B]\,[B]\,(\lambda x.x)\,l, m\,[B]\,[C]\,f\,l) \in [\![\mathrm{List}\,Y]\!]\rho$, e la conclusione di quella dimostrazione, con $c_1 = \lambda a.\lambda t.\mathrm{cons}\,[C]\,(f\,a)\,t$, $c_2 = \mathrm{cons}\,[C]$ e $\mathrm{nil}\,[C]$, dà l'equazione.
:::

::: solution exr:sysf-reynolds1984
1. $F(\mathrm{id})(\varphi) = \lambda q.\varphi(q) = \varphi$, e $F(g' \circ g)(\varphi) = \lambda q.\varphi(q \circ g' \circ g) = F(g')(F(g)(\varphi))$.
2. $(F(T), F(\mathrm{in}))$ è un'algebra, quindi esiste $h \colon T \to F(T)$ con $h \circ \mathrm{in} = F(\mathrm{in}) \circ F(h)$. Allora $\mathrm{in} \circ h$ soddisfa $(\mathrm{in} \circ h) \circ \mathrm{in} = \mathrm{in} \circ F(\mathrm{in} \circ h)$, come $\mathrm{id}_T$, quindi $\mathrm{in} \circ h = \mathrm{id}_T$ per unicità. E $h \circ \mathrm{in} = F(\mathrm{in} \circ h) = \mathrm{id}$.
3. Sia $U = S \to D$ e $d_0 \ne d_1$ in $D$. Per l'argomento diagonale non esiste una suriezione da $U$ su $U \to D = F(S)$: per $e \colon U \to F(S)$, la funzione $q \mapsto$ (un elemento diverso da $e(q)(q)$) non è un valore di $e$. L'applicazione che manda $s$ sulla funzione che vale $d_1$ in $s$ e $d_0$ altrove è un'iniezione $S \to U$. Un'iniezione $F(S) \to S$ darebbe un'iniezione $F(S) \to U$, e poiché $F(S)$ non è vuoto, una suriezione $U \to F(S)$.
4. Per la parte 2 l'algebra iniziale dà una biiezione $\mathrm{in} \colon F(T) \to T$, cosa che la parte 3 esclude, poiché $D$ ha i due elementi $\mathrm{true}$ e $\mathrm{false}$.
:::
