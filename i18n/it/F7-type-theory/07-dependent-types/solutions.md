---
title: Soluzioni
source: content/F7-type-theory/07-dependent-types/solutions.md
source_hash: "25096439"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:dept-why
1. `Fin 3` contiene il termine `3` e in `(n : Nat) → Fin (n + 1)` il tipo risultato dipende dall'argomento `n`. `Nat → Nat` non ha dipendenze e `(α : Type) → α → α` dipende da un tipo, come nel Sistema F.
2. $\mathrm{cons}\,\mathrm{zero} : \mathrm{Nat} \to \mathrm{Vec}\,\mathrm{zero} \to \mathrm{Vec}\,(\mathrm{succ}\,\mathrm{zero})$.
:::

::: answer chk:dept-pi
1. $\Pi\mathrm{E}$ con $\mathrm{zero}$ dà $\mathrm{cons}\,\mathrm{zero} : \mathrm{Nat} \to \mathrm{Vec}\,\mathrm{zero} \to \mathrm{Vec}\,(\mathrm{succ}\,\mathrm{zero})$. Due usi del caso freccia, con $\mathrm{zero} : \mathrm{Nat}$ e $\mathrm{nil} : \mathrm{Vec}\,\mathrm{zero}$, danno $\mathrm{Vec}\,(\mathrm{succ}\,\mathrm{zero})$.
2. No. La variabile $n$ è libera in $\mathrm{Vec}\,n \to \mathrm{Nat}$. Il tipo interno $\mathrm{Vec}\,n \to \mathrm{Nat}$ è una freccia.
3. Il tipo $\mathrm{Vec}\,n$ usa $n$ prima che $n$ sia dichiarata, quindi non è un tipo nel contesto che la precede.
:::

::: answer chk:dept-sigma
1. $\mathrm{fst}\,(\mathrm{zero}, \mathrm{nil}) : \mathrm{Nat}$ e $\mathrm{snd}\,(\mathrm{zero}, \mathrm{nil}) : \mathrm{Vec}\,(\mathrm{fst}\,(\mathrm{zero}, \mathrm{nil}))$, che è convertibile con $\mathrm{Vec}\,\mathrm{zero}$.
2. `PSigma`, `Subtype` ed `Exists`. In ciascuno di essi la prima parte ha un tipo in un qualsiasi sort `Sort u`, che può essere `Prop`. `Sigma` richiede entrambe le parti in `Type`.
:::

::: answer chk:dept-cube
1. Il genere $\mathrm{Nat} \to *$ è un Π su un tipo verso un genere, quindi richiede $(*, \square)$. I vertici $\lambda P$, $\lambda P2$, $\lambda P\underline{\omega}$ e $\lambda C$ lo hanno.
2. Il tipo è $(* \to *) \to *$ e sia $* \to *$ sia questo tipo richiedono la regola $(\square, \square)$ e nessuna altra regola. Quindi il termine ha un tipo in $\lambda\underline{\omega}$, $\lambda\omega$, $\lambda P\underline{\omega}$ e $\lambda C$.
3. Un sort ha un tipo solo se un assioma $s : s'$ lo fornisce. L'unico assioma è $* : \square$, che ha $*$ a sinistra.
:::

::: answer chk:dept-coc
1. Di sort $*$. In $\lambda C$ le regole sono $(s_1, s_2, s_2)$ e il corpo $P$ ha il sort $*$, quindi la regola $(\square, *)$ rende il prodotto un tipo. Questa è l'impredicatività di $*$.
2. $A \vee B := \Pi C{:}*.\,(A \to C) \to (B \to C) \to C$.
3. $\mathrm{Eq}\,A : A \to A \to *$ ed entrambi i prodotti in questo genere vanno da un tipo a un genere, per la regola $(*, \square)$.
:::

::: answer chk:dept-checking
1. La sua conclusione ha lo stesso termine della premessa, quindi la forma del termine non dice quando usarlo.
2. $x\,y$, se $x$ ha un tipo Π nel contesto, e il termine annotato, che deduce $A \to A$. Una λ semplice può solo essere verificato.
3. Chiama la chiusura su una variabile fresca, $x'$, e restituisce $\lambda x'.\,x'$.
:::

::: answer chk:dept-lean
1. $\Pi \alpha{:}\mathrm{Type}\,u.\,\Pi n{:}\mathrm{Nat}.\,\Pi m{:}\mathrm{Nat}.\,\mathrm{Vector}\,\alpha\,n \to \mathrm{Vector}\,\alpha\,m \to \mathrm{Vector}\,\alpha\,(n + m)$.
2. Risolve le metavariabili ${?}\alpha$, ${?}n$ e ${?}m$ e ottiene $\mathrm{Nat}$, $2$ e $3$. Il kernel controlla il termine con le soluzioni al loro posto.
3. Sì. `n + 1 + 0` si calcola in `n + 1`, quindi la regola di conversione si applica.
:::

## Esercizi

::: solution exr:dept-replicate
Il tipo è $\mathrm{replicate} : \Pi n{:}\mathrm{Nat}.\,\mathrm{Nat} \to \mathrm{Vec}\,n$. Poiché $\mathrm{succ}\,\mathrm{zero} : \mathrm{Nat}$, la regola $\Pi\mathrm{E}$ dà $\mathrm{replicate}\,(\mathrm{succ}\,\mathrm{zero}) : (\mathrm{Nat} \to \mathrm{Vec}\,n)[n := \mathrm{succ}\,\mathrm{zero}]$, che è $\mathrm{Nat} \to \mathrm{Vec}\,(\mathrm{succ}\,\mathrm{zero})$. Un secondo uso con $\mathrm{zero} : \mathrm{Nat}$, dove la variabile legata non è libera nel codominio, dà $\mathrm{replicate}\,(\mathrm{succ}\,\mathrm{zero})\,\mathrm{zero} : \mathrm{Vec}\,(\mathrm{succ}\,\mathrm{zero})$.
:::

::: solution exr:dept-arrow
Per la @prop:dept-arrow, $\Pi x{:}A.B$ è una freccia quando $x$ non è libera in $B$.

1. Non è una freccia: $n$ è libera in $\mathrm{Vec}\,n$.
2. È una freccia: $\mathrm{Nat} \to \mathrm{Nat}$.
3. È una freccia: $\mathrm{Vec}\,\mathrm{zero} \to \mathrm{Vec}\,(\mathrm{succ}\,\mathrm{zero})$.
4. Non è una freccia: $A$ è libera in $A \to A$. Il tipo interno $A \to A$ è una freccia.
:::

::: solution exr:dept-pair-projections
Per $\Sigma\mathrm{E}_1$, $\mathrm{fst}\,p : \mathrm{Nat}$. Per $\Sigma\mathrm{E}_2$, $\mathrm{snd}\,p : (\mathrm{Vec}\,n)[n := \mathrm{fst}\,p] = \mathrm{Vec}\,(\mathrm{fst}\,p)$. La regola $\mathrm{fst}\,(a, b) \to a$ dà $\mathrm{fst}\,p \to \mathrm{succ}\,\mathrm{zero}$ e la conversione è una congruenza, quindi $\mathrm{Vec}\,(\mathrm{fst}\,p) \equiv \mathrm{Vec}\,(\mathrm{succ}\,\mathrm{zero})$.
:::

::: solution exr:dept-corner
1. $F\,(F\,X) : *$. L'astrazione su $X : *$ dà il tipo $* \to *$ per la regola $(\square, \square)$ e l'astrazione su $F$ dà $(* \to *) \to * \to *$ per la stessa regola. Il vertice più piccolo è $\lambda\underline{\omega}$.
2. $P\,x \to P\,x : *$ per $(*, *)$. L'astrazione su $x : A$ dà $A \to *$ per $(*, \square)$. Il dominio $A \to *$ ha il genere $\square$, quindi l'astrazione su $P$ dà $(A \to *) \to A \to *$ per $(\square, \square)$. Il vertice più piccolo è $\lambda P\underline{\omega}$.
3. $\Pi Z{:}*.\,(X \to Y \to Z) \to Z : *$ per $(\square, *)$ e le due astrazioni danno $* \to * \to *$ per $(\square, \square)$. Il vertice più piccolo è $\lambda\omega$.
:::

::: solution exr:dept-elim-from-proj
Sia $\Gamma, z : \Sigma x{:}A.B \vdash C : s$, sia $\Gamma, x : A, y : B \vdash c : C[z := (x, y)]$ e sia $\Gamma \vdash p : \Sigma x{:}A.B$. Le proiezioni danno $\mathrm{fst}\,p : A$ e $\mathrm{snd}\,p : B[x := \mathrm{fst}\,p]$. La sostituzione per $x$ e poi per $y$ (@lem:dept-pts-basic) dà
$$ \Gamma \vdash c[x := \mathrm{fst}\,p, y := \mathrm{snd}\,p] : C[z := (\mathrm{fst}\,p, \mathrm{snd}\,p)]. $$
Per la regola η e per la congruenza, $C[z := (\mathrm{fst}\,p, \mathrm{snd}\,p)] \equiv C[z := p]$. Sostituendo nella premessa $C$ si ottiene $\Gamma \vdash C[z := p] : s$, quindi la conversione dà il tipo $C[z := p]$ di $\Sigma\mathrm{E}$. Su una coppia $p = (a, b)$ il termine si riduce a $c[x := a, y := b]$ per le due regole delle proiezioni, che è la regola di calcolo dell'eliminatore.

Senza la regola η il tipo non torna. Prendi una famiglia $P$ sul tipo Σ, $C = P\,z$ e una variabile $p$. Allora $P\,(\mathrm{fst}\,p, \mathrm{snd}\,p)$ e $P\,p$ sono forme normali distinte, quindi non sono convertibili per il @thm:dept-decidable.
:::

::: solution exr:dept-place
Il Sistema F è $\lambda 2$, con le regole $(*, *)$ e $(\square, *)$. Il termine $\lambda X{:}*.\,\lambda x{:}X.\,x$ richiede $(\square, *)$, quindi non ha tipo in $\lambda{\to}$. Il sistema $F\omega$ è $\lambda\omega$, con $(*, *)$, $(\square, *)$ e $(\square, \square)$. Il termine $\lambda X{:}*.\,\lambda Y{:}*.\,\Pi Z{:}*.\,(X \to Y \to Z) \to Z$ della parte 3 dell'@exr:dept-corner richiede sia $(\square, *)$ sia $(\square, \square)$, quindi non ha tipo né in $\lambda 2$ né in $\lambda\underline{\omega}$. LF è $\lambda P$, con $(*, *)$ e $(*, \square)$. Nel contesto $A : *$, il termine $\lambda x{:}A.\,A$ ha il tipo $A \to *$, che richiede $(*, \square)$, quindi non ha tipo in $\lambda{\to}$. L'esecuzione dell'@alg:dept-pts nella @sec:dept-cube conferma il primo e l'ultimo.
:::

::: solution exr:dept-conversion
I tipi sono mantenuti in forma normale, quindi il tipo dato diventa $\mathrm{Vec}\,(\mathrm{succ}\,(\mathrm{succ}\,\mathrm{zero}))$ con un passo β. Il termine non è né una λ né una coppia, quindi si applica il cambio di modalità e il verificatore ne deduce il tipo. La regola per le costanti dà $\mathrm{cons} \Rightarrow \Pi n{:}\mathrm{Nat}.\,\mathrm{Nat} \to \mathrm{Vec}\,n \to \mathrm{Vec}\,(\mathrm{succ}\,n)$. La regola dell'applicazione verifica $\mathrm{succ}\,\mathrm{zero} \Leftarrow \mathrm{Nat}$ e deduce
$$ \mathrm{cons}\,(\mathrm{succ}\,\mathrm{zero}) \Rightarrow \mathrm{Nat} \to \mathrm{Vec}\,(\mathrm{succ}\,\mathrm{zero}) \to \mathrm{Vec}\,(\mathrm{succ}\,(\mathrm{succ}\,\mathrm{zero})). $$
Due altre applicazioni verificano $\mathrm{zero} \Leftarrow \mathrm{Nat}$ e $\mathrm{cons}\,\mathrm{zero}\,\mathrm{zero}\,\mathrm{nil} \Leftarrow \mathrm{Vec}\,(\mathrm{succ}\,\mathrm{zero})$, quest'ultima come nella @fig:dept-conversion. Il termine deduce $\mathrm{Vec}\,(\mathrm{succ}\,(\mathrm{succ}\,\mathrm{zero}))$. Il cambio di modalità esterno lo confronta con il tipo dato. Per come sono scritti, il tipo dato contiene il redex e il tipo dedotto no: è qui che la regola di conversione si usa su due tipi diversi. Tutti gli altri cambi di modalità confrontano termini uguali.
:::

::: solution exr:dept-exists-snd
1. Una seconda proiezione sarebbe un termine $\mathrm{snd}' : \Pi h{:}(\exists n{:}\mathrm{Nat}.\,P\,n).\,P\,(w\,h)$ per un termine $w$ di tipo $(\exists n{:}\mathrm{Nat}.\,P\,n) \to \mathrm{Nat}$. Dovrebbe dare una dimostrazione di $P$ per il testimone di $h$, quindi $w$ deve restituire il testimone: $w\,\langle n, q\rangle = n$. Quindi $w$ è una prima proiezione. Per $P\,n := \mathrm{True}$, la @prop:dept-exists mostra che nessun $w$ soddisfa $w\,\langle n, \mathrm{trivial}\rangle = n$. Quindi non si può formare il tipo di una seconda proiezione.
2. Il messaggio dice che il ricursore `Exists.casesOn` si può eliminare solo in `Prop`. È la restrizione su `Exists` della @sec:dept-sigma: il suo eliminatore dà solo termini di un tipo $C$ che è una proposizione. Qui $C$ è `Nat`, che non è una proposizione.
3. La dimostrazione è `fun ⟨n, hn⟩ => ⟨n, by omega⟩`. Il testimone serve a costruire una dimostrazione di una proposizione, cosa che l'eliminatore consente.
:::

::: solution exr:dept-leibniz
Sia
$$ \mathrm{sym} := \lambda A{:}*.\,\lambda x{:}A.\,\lambda y{:}A.\,\lambda h{:}\mathrm{Eq}\,A\,x\,y.\ h\,(\lambda z{:}A.\,\mathrm{Eq}\,A\,z\,x)\,(\mathrm{refl}\,A\,x). $$
Nel contesto $A : *, x : A, y : A$, il tipo $\mathrm{Eq}\,A\,x\,y$ si converte in $\Pi P{:}A \to *.\,P\,x \to P\,y$. La proprietà $Q := \lambda z{:}A.\,\mathrm{Eq}\,A\,z\,x$ ha tipo $A \to *$. Quindi $h\,Q : Q\,x \to Q\,y$, che per β si converte in $\mathrm{Eq}\,A\,x\,x \to \mathrm{Eq}\,A\,y\,x$. Poiché $\mathrm{refl}\,A\,x : \mathrm{Eq}\,A\,x\,x$, il corpo ha tipo $\mathrm{Eq}\,A\,y\,x$ e le astrazioni danno il tipo dell'esercizio. In Lean lo stesso termine è `fun h => h (fun z => Leibniz z x) (Leibniz.refl x)`.
:::

::: solution exr:dept-nbe-hand
La variabile libera $y$ va nel valore neutro $y$. La valutazione di $\lambda x\,y.\,x$ dà una chiusura. La valutazione dell'argomento dà il neutro $y$ e la chiamata valuta il corpo $\lambda y.\,x$ con $x$ mandata nel neutro $y$. Il valore è una chiusura $c$ per $\lambda y.\,x$ in cui $x$ è la $y$ libera. La rilettura trova che $y$ è in uso, quindi prende il nome fresco $y'$ e chiama $c$ sul neutro $y'$. Il corpo $x$ dà il neutro $y$, che viene riletto come $y$. Il risultato è $\lambda y'.\,y$. Con il nome $y$ il risultato sarebbe $\lambda y.\,y$, l'identità: la variabile legata catturerebbe quella libera (@def:ulc-substitution).
:::

::: solution exr:dept-compute
Dalla cartella `examples` i comandi sono `go run ./F7/dept/cmd/dept -check "λn v. cons n zero v" -type "Π(n : Nat). Vec n → Vec (succ n)"` e lo stesso con `-check "(one, cons zero zero nil)" -type "Σ(n : Nat). Vec n"`. L'esempio Π stampa 17 righe: 6 di verifica, 7 di deduzione e 4 passi di conversione. Le sue prime righe sono

```text
check λn. λv. cons n zero v ⇐ Π(n : Nat). Vec n → Vec (succ n)
  check λv. cons n zero v ⇐ Vec n → Vec (succ n)
    check cons n zero v ⇐ Vec (succ n)
      infer cons n zero v ⇒ Vec (succ n)
```

L'esempio Σ stampa 19 righe: 6 di verifica, 8 di deduzione e 5 passi di conversione. La sua quinta e la sua sesta riga sono

```text
  check cons zero zero nil ⇐ Vec (succ zero)
    infer cons zero zero nil ⇒ Vec (succ zero)
```

La regola per le coppie verifica la seconda parte rispetto a $(\mathrm{Vec}\,n)[n := \mathrm{one}] = \mathrm{Vec}\,\mathrm{one}$. Il valore di $\mathrm{one}$ è il valore della sua definizione, quindi il tipo viene stampato come $\mathrm{Vec}\,(\mathrm{succ}\,\mathrm{zero})$ e l'ultimo passo di conversione lo confronta con il tipo dedotto. Il tipo è cambiato per la regola δ.
:::

::: solution exr:dept-sr-sigma
La dimostrazione usa tre fatti, con le dimostrazioni del @lem:dept-pts-basic. Generazione: se $\Gamma \vdash (a, b) : C$, allora $\Gamma \vdash a : A'$, $\Gamma \vdash b : B'[x := a]$ e $C \equiv \Sigma x{:}A'.B'$ per alcuni $A'$ e $B'$; se $\Gamma \vdash \mathrm{fst}\,p : C$, allora $\Gamma \vdash p : \Sigma x{:}A.B$ con $C \equiv A$; se $\Gamma \vdash \mathrm{snd}\,p : C$, lo stesso con $C \equiv B[x := \mathrm{fst}\,p]$. Iniettività: $\Sigma x{:}A.B \equiv \Sigma x{:}A'.B'$ dà $A \equiv A'$ e $B \equiv B'$, poiché un ridotto comune dei due è un tipo Σ per il @thm:dept-decidable.

Sia $\Gamma \vdash \mathrm{fst}\,(a, b) : C$. La generazione dà $\Gamma \vdash (a, b) : \Sigma x{:}A.B$ con $C \equiv A$, e poi $\Gamma \vdash a : A'$ con $\Sigma x{:}A'.B' \equiv \Sigma x{:}A.B$. L'iniettività dà $A' \equiv A \equiv C$. Il tipo $C$ è tipato, come lo sono i tipi, quindi la conversione dà $\Gamma \vdash a : C$.

Sia $\Gamma \vdash \mathrm{snd}\,(a, b) : C$. Come prima, $\Gamma \vdash b : B'[x := a]$ con $B' \equiv B$ e $C \equiv B[x := \mathrm{fst}\,(a, b)]$. Poiché $\mathrm{fst}\,(a, b) \to a$ e $\equiv$ è una congruenza, $B'[x := a] \equiv B[x := a] \equiv C$, e la conversione dà $\Gamma \vdash b : C$. I passi interni a un termine sono trattati come nella dimostrazione del @thm:dept-subject-reduction, con $\equiv$ al posto dell'uguaglianza β.
:::

::: solution exr:dept-decidable-go
Siano $A$ e $B$ tipi tipati con valori $a$ e $b$. La valutazione manda ogni variabile libera in sé stessa e ogni costante definita nel valore della sua definizione, che è un passo δ, quindi la @prop:dept-nbe vale con δ aggiunto: la dimostrazione tratta un passo δ come un passo β. I termini $A$ e $B$ sono fortemente normalizzanti, per l'ipotesi dell'@rem:dept-sn-hypothesis. Quindi `Quote` restituisce le loro forme normali. L'insieme `used` contiene ogni nome in uso, quindi i nomi freschi non causano catture e `Alpha` confronta i risultati a meno dei nomi legati. Per la parte 2 del @thm:dept-decidable, `conv` risponde sì esattamente quando $A \equiv B$.

Per la seconda parte, prendi $(\lambda x.\,y)\,\Omega$ con $\Omega = (\lambda x.\,x\,x)\,(\lambda x.\,x\,x)$. La sua forma normale è $y$, ma `Eval` calcola prima l'argomento $\Omega$ e quel calcolo non termina. Il passo che fallisce è la terminazione nella dimostrazione della @prop:dept-nbe: le chiamate delle chiusure formano una riduzione infinita dal termine, il che è possibile poiché il termine non è fortemente normalizzante.
:::

::: solution exr:dept-bidir-annotate
Scrivi $t^\dagger$ per $t$ senza i domini e con le annotazioni aggiunte. Ogni λ applicata o ogni coppia proiettata $u$ di tipo $T$ diventa $(u' : T')$, dove $u'$ è $u$ con le stesse modifiche fatte al suo interno e $T'$ è la forma normale di $T$. Un tipo in forma normale non è mai una λ né una coppia, poiché questi hanno tipi Π e tipi Σ e non sort. Quindi $T'$ è un sort, un tipo Π, un tipo Σ o un termine neutro, e la dimostrazione della parte 2 del @thm:dept-bidirectional mostra che deduce il proprio sort.

Dimostriamo per induzione su $t$ che $\Gamma \vdash t : A$ dà $\Gamma \vdash t^\dagger \Leftarrow A'$ per ogni $A' \equiv A$. Dimostriamo anche che se $t$ non è né una λ né una coppia, allora $t^\dagger$ deduce un tipo convertibile con $A$. I casi delle variabili, delle λ, delle coppie, dei sort, dei tipi Π e dei tipi Σ sono quelli della dimostrazione della parte 2 del @thm:dept-bidirectional. Per un'applicazione $f\,u$ dove $f$ non è una λ, l'ipotesi induttiva deduce un tipo per $f^\dagger$ e il caso procede come per un termine neutro. Se $f$ è una λ di tipo $T$, allora $f^\dagger = (f' : T')$. Qui $T'$ deduce un sort e l'ipotesi induttiva verifica $f' \Leftarrow T'$, poiché $T' \equiv T$. Quindi la regola per le annotazioni deduce $T'$, che è un tipo Π, e la regola dell'applicazione si applica come prima. Le proiezioni di una coppia annotata sono analoghe con i tipi Σ. Il cambio di modalità dà poi la tesi per la verifica.
:::

::: solution exr:dept-fomega
Il sistema $F\omega$ ha generi $K ::= * \mid K \to K$, tipi $A ::= X \mid A \to A \mid \forall X{:}K.\,A \mid \lambda X{:}K.\,A \mid A\,A$ e termini $x$, $\lambda x{:}A.\,t$, $t\,u$, $\Lambda X{:}K.\,t$ e $t\,A$. Definisci $|*| = *$ e $|K \to K'| = |K| \to |K'|$ sui generi; $|X| = X$, $|A \to B| = |A| \to |B|$, $|\forall X{:}K.\,A| = \Pi X{:}|K|.\,|A|$, $|\lambda X{:}K.\,A| = \lambda X{:}|K|.\,|A|$ e $|A\,B| = |A|\,|B|$ sui tipi; e $|\Lambda X{:}K.\,t| = \lambda X{:}|K|.\,|t|$, $|t\,A| = |t|\,|A|$, con gli stessi casi per le variabili, le λ e l'applicazione dei termini. Sui contesti di $F\omega$ la traduzione agisce dichiarazione per dichiarazione.

Per induzione sulle derivazioni: $\vdash |K| : \square$, per l'assioma e la regola $(\square, \square)$; $\Theta \vdash A : K$ dà $|\Theta| \vdash |A| : |K|$, con la regola $(\square, *)$ per $\forall$, la regola $(*, *)$ per $\to$ e $(\square, \square)$ per $\lambda X{:}K$; e $\Theta; \Gamma \vdash t : A$ dà $|\Theta|, |\Gamma| \vdash |t| : |A|$. La traduzione commuta con la sostituzione, $|A[X := B]| = |A|[X := |B|]$, quindi un passo β di tipi va in un passo β. La regola di $F\omega$ che cambia un tipo in uno β-uguale va quindi nella regola di conversione, e il caso $t\,B$ dà $|t|\,|B| : |A|[X := |B|] = |A[X := B]|$ per la regola dell'applicazione.
:::

::: solution exr:dept-coquand1988
1. Sia $t$ chiuso e normale con $\vdash t : \bot$. Non è una variabile né un termine neutro, poiché è chiuso. Non è un sort né un prodotto, poiché i loro tipi sono sort e $\bot$ è una forma normale diversa da un sort. Quindi $t = \lambda C{:}D.\,u$. La generazione e l'iniettività di Π danno $D \equiv *$ e $C : * \vdash u : C$, e $D = *$ poiché entrambi sono normali. Ora $u$ è normale. Non è una λ, poiché $C$ non è convertibile con un prodotto. Non è un sort né un prodotto, poiché $C$ non è un sort. Quindi $u$ è neutro con testa $C$, l'unica variabile. Poiché $C : *$ non è un prodotto, $u = C$, e allora $C : * \vdash C : C$ richiede $* \equiv C$, che non vale. Se $\vdash t : \bot$ per un certo $t$, allora $t$ ha una forma normale per il @thm:dept-coc-sn, e la forma normale ha tipo $\bot$ per il @thm:dept-subject-reduction. Quindi nessun termine chiuso ha tipo $\bot$ e $\lambda C$ è coerente.
2. Come nella parte 1, un $t$ chiuso e normale di tipo $\Pi X{:}*.\,X \to X$ è $\lambda X{:}*.\,u$ con $X : * \vdash u : X \to X$. Un $u$ neutro avrebbe testa $X$, di tipo $*$, che non è convertibile con $X \to X$. Quindi $u = \lambda x{:}X.\,v$ con $X : *, x : X \vdash v : X$. Il termine $v$ non è una λ, né un sort, né un prodotto, quindi è neutro con testa $X$ o $x$. Nessun tipo è un prodotto, quindi $v$ è $X$ o $x$, e solo $x$ ha tipo $X$. L'unico termine chiuso normale è $\lambda X{:}*.\,\lambda x{:}X.\,x$.
:::

::: solution exr:dept-barendregt1992
Sui generi, $|K| = *$ per ogni genere $K$, quindi una variabile $P : K$ diventa una variabile di tipo $P : *$. Per induzione su un tipo $B$, $|B[x := t]| = |B|$ per un termine $t$, poiché la mappa cancella i termini nei tipi. Sui termini, $|t[x := u]| = |t|[x := |u|]$ per induzione su $t$.

1. Un passo β in un tipo contrae un redex di termini all'interno di un argomento di una famiglia, che la mappa cancella, oppure un redex $(\lambda x{:}A.B)\,t \to B[x := t]$ di una famiglia. Nel secondo caso entrambi i lati vanno in $|B|$ per il primo fatto. Un passo all'interno di una parte di un tipo Π non cambia nessuna parte di $|A| \to |B|$, per induzione. Quindi un passo β lascia invariata l'immagine, e così pure $\equiv$, che è generato dai passi.
2. Per induzione sulla derivazione, insieme alla tesi che un tipo $A$ dà $|\Gamma| \vdash |A| : *$. Per la regola di astrazione con $\Gamma, x : A \vdash b : B$, l'ipotesi induttiva dà $\lambda x{:}|A|.\,|b| : |A| \to |B|$. Per la regola dell'applicazione con $f : \Pi x{:}A.B$ e $a : A$, essa dà $|f|\,|a| : |B|$, e $|B[x := a]| = |B|$. Le regole inizio e indebolimento mantengono le variabili di termine con i loro tipi cancellati. Per la regola di conversione, la parte 1 dà $|A| = |B|$.
3. Il passo $(\lambda x{:}A.\,t)\,u \to t[x := u]$ va in $(\lambda x{:}|A|.\,|t|)\,|u| \to |t|[x := |u|] = |t[x := u]|$. Nel contesto $\mathrm{Nat} : *, \mathrm{Vec} : \mathrm{Nat} \to *, \mathrm{zero} : \mathrm{Nat}$, il passo $\lambda v{:}(\lambda n{:}\mathrm{Nat}.\,\mathrm{Vec}\,n)\,\mathrm{zero}.\,v \to \lambda v{:}\mathrm{Vec}\,\mathrm{zero}.\,v$ va in nessun passo: entrambi i lati vanno in $\lambda v{:}\mathrm{Vec}.\,v$.
:::

::: solution exr:dept-lean-sigma
```lean
def p : (n : Nat) × Fin (n + 1) := ⟨3, 2⟩
example : p.fst = 3 := rfl
example : p.snd = 2 := rfl
```

Il termine `p.snd` ha tipo `Fin (p.fst + 1)`, per la regola $\Sigma\mathrm{E}_2$. Quindi il secondo enunciato è un'uguaglianza in quel tipo e il numerale `2` viene elaborato come termine di `Fin (p.fst + 1)`. Entrambe le dimostrazioni sono `rfl`, quindi il kernel decide ciascuna per conversione. Svolge `p` per la regola δ e contrae la proiezione della coppia. Allora `p.fst` diventa `3` e il tipo di `2` diventa `Fin (3 + 1)`, che si calcola in `Fin 4`.
:::
