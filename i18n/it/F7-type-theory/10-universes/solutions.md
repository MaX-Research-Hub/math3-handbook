---
title: Soluzioni
source: content/F7-type-theory/10-universes/solutions.md
source_hash: "365b9ca9"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:univ-why
1. $* \to *$ ha tipo $\square$, per la regola $(\square, \square)$. $\Pi A{:}*.\,A$ ha tipo $*$, per la regola $(\square, *)$. $\square \to *$ non ha tipo, poiché $\square$ non ha tipo nel calcolo delle costruzioni.
2. `Type : Type 1`, quindi `Type → Type` vive in `Sort (imax 2 2)`, che è `Type 1`.
:::

::: answer chk:univ-hierarchy
1. `Bool : Type`, quindi `ULift.{3} Bool : Type (max 0 3)`, che è `Type 3`.
2. Un tipo in `Type`: `PLift : Sort u → Type u`, e con `u = 0` il risultato è `Type 0`. Lean stampa `PLift (1 = 1) : Type`.
:::

::: answer chk:univ-levels
1. $\mathrm{imax}\,3\,0 = 0$, $\mathrm{imax}\,0\,3 = 3$ e $\mathrm{imax}\,u\,(v + 1) \equiv \max\,u\,(v + 1)$, poiché $v + 1 \ge 1$ per ogni valore di $v$.
2. Entrambi valgono. $\max\,u\,u = u$ per ogni valore. Per $\mathrm{imax}\,u\,u$, il valore è 0 quando $u = 0$ e $\max\,u\,u = u$ quando $u \ge 1$. `univ -leq` conferma entrambe le direzioni in ogni caso.
:::

::: answer chk:univ-prop
1. In `Prop`. `Nonempty α : Prop`, quindi il tipo Π vive in `Sort (imax 5 0)`, che è `Prop`, benché `Type 3 : Type 4`. Lean stampa `∀ (α : Type 3), Nonempty α : Prop`.
2. `def PExists {α : Sort u} (p : α → Prop) : Prop := ∀ c : Prop, (∀ x, p x → c) → c`.
:::

::: answer chk:univ-girard-paradox
1. $* : *$ e la regola $(*, *)$ danno $\Pi q{:}*.\,q : *$. Un termine $t$ di questo tipo dà $t\,A : A$ per ogni $A : *$, per la regola di applicazione.
2. La regola $(\triangle, \square)$. Il tipo $U = \Pi X{:}\square.\,\dots$ quantifica su tutti i generi, e quindi ne ha bisogno.
:::

::: answer chk:univ-irrelevance
1. No. Il suo costruttore `Nonempty.intro (val : α)` ha l'argomento `val`, che è un dato e non un indice, quindi `Nonempty.rec` ha il motivo in `Prop`. Nessun termine di Lean ricava un termine di `α` da una dimostrazione di `Nonempty α`, e `Classical.choice` deve essere un assioma.
2. Sono uguali per definizione: `⟨4, h₄⟩` e `⟨5, h₅⟩` sono due dimostrazioni di una stessa proposizione, quindi `f ⟨4, h₄⟩ ≡ f ⟨5, h₅⟩`, e `rfl` dimostra l'equazione.
:::

::: answer chk:univ-sizes
1. Uno. Il tipo è una proposizione, e ha una dimostrazione `fun _ h => h`, quindi il suo insieme è $\{\emptyset\}$.
2. `Type 0` contiene `ℕ`, il cui insieme $\omega$ è infinito. Ogni elemento di $V_\omega$ è finito, quindi $\omega \notin V_\omega$.
:::

## Soluzioni

::: solution exr:univ-nat-prop
`ℕ : Sort 1` e `Prop : Sort 1`, quindi `ℕ → Prop` vive in `Sort (imax 1 1) = Sort 1`, che è `Type`. Poi `ℕ → ℕ → Prop` è `ℕ → (ℕ → Prop)`, con entrambe le parti in `Sort 1`, quindi anch'esso sta in `Type`. Lean stampa `ℕ → Prop : Type`. Un predicato su `ℕ` è un dato, non una proposizione, poiché il codominio `Prop` è un tipo e non una proposizione.
:::

::: solution exr:univ-poly-id
Nel contesto `α : Type`, il tipo `α → α` vive in `Sort (imax 1 1) = Sort 1`. Il dominio `Type` vive in `Sort 2`, quindi `∀ α : Type, α → α` vive in `Sort (imax 2 1) = Sort 2`, che è `Type 1`. Con `α : Sort u`, il tipo `α → α` vive in `Sort (imax u u)`, e il dominio `Sort u` in `Sort (u + 1)`. Quindi il tipo intero vive in $\mathrm{imax}\,(u + 1)\,(\mathrm{imax}\,u\,u)$. Per la @prop:univ-imax-prop, $\mathrm{imax}\,u\,u \equiv u$, quindi il livello è $\mathrm{imax}\,(u + 1)\,u$, e Lean stampa `Sort (imax (u + 1) u)`. È 0 quando $u = 0$ e $u + 1$ altrimenti.
:::

::: solution exr:univ-imax-1-0
$\mathrm{imax}\,1\,0 = 0$, poiché il secondo argomento è 0. Il tipo `∀ n : ℕ, n = n` ha il dominio in `Sort 1` e il codominio in `Prop`, quindi vive in `Prop`. $\mathrm{imax}\,0\,1 = \max\,0\,1 = 1$. Il tipo `1 = 1 → ℕ`, le funzioni dalle prove di `1 = 1` ai numeri, vive in `Type`, e Lean stampa `1 = 1 → ℕ : Type`. Lean dimostra anche `Sort (imax 1 0) = Prop` e `Sort (imax 0 1) = Type` per `rfl`.
:::

::: solution exr:univ-constraint-fails
1. Non vale. Nel caso $u \ge 1$ il membro di destra è $u + 1 \ge 2$, ma nel caso $u = 0$ è 1. `univ` stampa `u≥1: 2 ≤ u+1 yes` e `u=0: 2 ≤ 1 no`.
2. Vale. Il secondo argomento $v + 1$ è almeno 1 per ogni valore, quindi il membro di destra è $\max\,u\,(v + 1)$ in ogni caso, e `univ` risponde `true`.
3. Non vale. Nel caso $u \ge 1$, $v = 0$, $w \ge 1$, il membro di sinistra è $\mathrm{imax}\,u\,w = \max\,u\,w$, e quello destro è $\mathrm{imax}\,0\,w = w$. `univ` stampa `u≥1 v=0 w≥1: max(u, w) ≤ w no`. Con $u = 2$, $v = 0$, $w = 1$ i valori sono 2 e 1.
:::

::: solution exr:univ-ulift
`Bool : Type`, quindi `ULift.{2} Bool : Type (max 0 2)`, che è `Type 2`. `Type 1 : Type 2`, quindi `ULift.{0} (Type 1) : Type (max 2 0)`, che è `Type 2`. `2 + 2 = 4 : Prop`, quindi `PLift (2 + 2 = 4) : Type`. Lean stampa questi tre universi. Le applicazioni sono `toU b := ULift.up b` e `ofU x := x.down`. Poi `ofU (toU b) ≡ b` per la regola ι della proiezione, e `toU (ofU x) ≡ x` per la regola η delle strutture, come nella @prop:univ-ulift. Lean accetta entrambe per `rfl`.
:::

::: solution exr:univ-or-large
La dimostrazione del @thm:univ-no-large-or usa due dimostrazioni di una stessa proposizione costruite con costruttori diversi, `Or.inl trivial` e `Or.inr trivial` di `True ∨ True`. L'irrilevanza delle dimostrazioni le rende uguali, e le regole ι le mandano a valori diversi. Una dimostrazione di `Ev 4` costruita con i costruttori non ha questa scelta. Il costruttore `zero` dà solo `Ev 0`, quindi una dimostrazione di `Ev 4` è `add_two 2 h`. Poi `h : Ev 2` è `add_two 0 h'`, e `h' : Ev 0` è `zero`. Quindi `Ev 4` ha una sola dimostrazione costruita con i costruttori, `add_two 2 (add_two 0 zero)`, e l'argomento non si applica. Lean dà comunque a `Ev.rec` il motivo `(a : ℕ) → Ev a → Prop`, poiché la @def:univ-subsingleton-elim conta i costruttori, e `Ev` ne ha due.
:::

::: solution exr:univ-subsingleton-test
1. Solo `Prop`. L'argomento `p` ha tipo `Prop`, che è un tipo e non una proposizione, quindi `p` è un dato, e `Box` non ha indici. Con l'eliminazione grande, una dimostrazione di `Box` restituirebbe una proposizione.
2. Ogni sort. L'argomento `h : a` è una dimostrazione.
3. Ogni sort. L'argomento `x` è l'indice del risultato `Pt α x`.
4. Solo `Prop`. L'argomento `y` è un dato, e l'unico indice del risultato è `x`.

Lean dà a `Box.rec` e `Sq.rec` motivi in `Prop`, e a `Wrap.rec` e `Pt.rec` motivi in `Sort u_1`. `LargeElim` dà le stesse risposte.
:::

::: solution exr:univ-pand
`def POr (a b : Prop) : Prop := ∀ c : Prop, (a → c) → (b → c) → c`. È una proposizione per la @prop:univ-prop-impredicative. Da `h : POr a b`, il termine `h (a ∨ b) Or.inl Or.inr` dimostra `a ∨ b`. Viceversa, da `h : a ∨ b`, il termine `fun c f g => h.elim f g` dimostra `POr a b`. Lean accetta entrambi. Nessuna dimostrazione di `POr a b` calcola un `Bool`. Il quantificatore percorre `c : Prop`, e `Bool` non è una proposizione. Inoltre `POr a b` è una proposizione, quindi ogni funzione da essa a `Bool` è costante per la @prop:univ-exists-truncated, la cui dimostrazione vale per ogni proposizione.
:::

::: solution exr:univ-compute-levels
Per `Arr`, il corpo `α → β` vive in `Sort (imax (w + 1) (z + 1))`, e il tipo dichiarato è `Sort (max w z + 1)`, che è $\max\,(w + 1)\,(z + 1)$. `univ -leq "imax (w+1) (z+1)" -than "max (w+1) (z+1)"` riesce in tutti e quattro i casi, e così la direzione opposta. Per `Fam`, il corpo `Type w → Type w` vive in `Sort (imax (w + 2) (w + 2))`, e il tipo dichiarato è `Sort (w + 2)`; entrambe le direzioni riescono. Per `Pred`, il corpo `α → Prop` vive in `Sort (imax w 1)`, e il tipo dichiarato `Type` è `Sort 1`. La disuguaglianza $1 \le \mathrm{imax}\,w\,1$ vale, ma `univ -leq "imax w 1" -than "1"` stampa `w≥1: w ≤ 1 no`, e con $w = 2$ il valore è 2. Lean accetta `Arr` e `Fam`, e rifiuta `Pred` con il messaggio che `α → Prop` ha tipo `Sort (max 1 w)`, mentre si aspettava `Type`. La dichiarazione con risultato `Sort (max 1 w)` viene accettata.
:::

::: solution exr:univ-compute-hurkens
Il termine ha 2553 nodi all'inizio. Ogni 1000 passi le dimensioni sono 19175, 26083, 31383, 36695, 40151, 43847, 47311, 50503, 52583, 58331, 57883, 61883, 66203, 67035, 68507, 71415, 73371, 76763, 75715 e 79239, e l'esecuzione termina con `no normal form within 20000 steps`. La dimensione non cresce da ogni riga alla successiva: cala da 58331 a 57883 e da 76763 a 75715. In λC il programma segnala che `Π(X : *). (((X → *) → *) → X) → (X → *) → *` non sta in `*`. Questo è $U$, un genere di λC, e in $\sigma = \lambda s{:}U.\,s\,U\,\tau$ il termine $s$ prende un tipo di `*` come primo argomento, quindi non può prendere $U$.
:::

::: solution exr:univ-lean-prop
Lean accetta l'esempio per `rfl`, poiché i due membri sono lo stesso termine. Qui `Eq` prende i suoi due membri nel tipo `Prop : Type`, quindi l'equazione è tra due proposizioni, che sono termini di `Prop`. Il tipo `∀ α : Type, α → α` quantifica su `Type`, e `Type : Type 1`, quindi vive in `Sort (imax 2 1)`, che è `Type 1`. Lean stampa `(α : Type) → α → α : Type 1`. Se stesse in `Type`, allora `Type` conterrebbe un tipo che quantifica su tutto `Type`, cosa che la regola della @def:univ-imax vieta per ogni universo tranne `Prop`.
:::

::: solution exr:univ-lean-lift
`example (α : Type) : Type 1 := ULift.{1} α` viene accettato, poiché `ULift.{1} α : Type (max 0 1)`. Le due dimostrazioni sono `fun _ h₁ h₂ => proof_irrel h₁ h₂` e `fun _ _ _ => rfl`. La seconda usa l'irrilevanza definizionale delle dimostrazioni, come nella @prop:univ-irrelevance. Lean accetta tutte e tre.
:::

::: solution exr:univ-imax-prop-proof
La dimostrazione è come nel testo. Se $b = 0$, allora $\mathrm{imax}\,a\,b = 0 \le \max\,a\,b$. Se $b \ge 1$, allora $\mathrm{imax}\,a\,b = \max\,a\,b \ge 1$. Quindi $\mathrm{imax}\,a\,b = 0$ esattamente quando $b = 0$, e valgono entrambe le parti. Per l'associatività, prendiamo $a = 2$, $b = 0$ e $c = 1$. Allora $\mathrm{imax}\,2\,(\mathrm{imax}\,0\,1) = \mathrm{imax}\,2\,1 = 2$, ma $\mathrm{imax}\,(\mathrm{imax}\,2\,0)\,1 = \mathrm{imax}\,0\,1 = 1$. Per l'ultima identità, se $b = c = 0$, entrambi i membri sono 0. Se $b \ge 1$ e $c \ge 1$, entrambi i membri sono $\max\,a\,b\,c$. Se $b \ge 1$ e $c = 0$, il membro di sinistra è $\max\,a\,b$, e quello destro è $\max\,(\max\,a\,b)\,0 = \max\,a\,b$. Il caso $b = 0$, $c \ge 1$ è analogo.
:::

::: solution exr:univ-level-decidable-proof
Fissa un caso $Z$ e una valutazione $\rho$ del caso, con $\rho(u) = 0$ per $u \in Z$ e $\rho(u) \ge 1$ altrimenti. Dimostriamo per induzione su $l$ che la forma $F(l)$ del passo 2 ha valore $[\![l]\!]_\rho$. Per $0$ la forma è $0$. Per una variabile di $Z$ è $0$, che è il suo valore. Per una variabile $u$ fuori da $Z$ è $u + 0$. Per $l + 1$, aggiungere 1 a ogni parte e alla costante aggiunge 1 al massimo. Per $\max\,l\,m$, si mantengono le parti di entrambe le forme, l'offset maggiore per ogni variabile e la costante maggiore, e si ottiene il massimo dei due valori. Per $\mathrm{imax}\,l\,m$: se $F(m)$ è $0$, allora $[\![m]\!]_\rho = 0$ e il valore è 0. Altrimenti $F(m)$ ha una costante $c \ge 1$ o una parte $u + k$ con $\rho(u) \ge 1$, quindi $[\![m]\!]_\rho \ge 1$, e il valore è il $\max$ dei due valori. Scartare $c$ mantiene il valore quando una parte $u + k$ ha $k + 1 \ge c$, poiché $\rho(u) + k \ge k + 1 \ge c$.

Se il passo 3 riesce in un caso, ogni parte di $F(l)$ è al massimo una parte di $F(m)$ per ogni $\rho$ del caso: $u + k \le u + k'$, e $c \le d$ oppure $c \le k' + 1 \le \rho(v) + k'$. Quindi $[\![l]\!]_\rho \le [\![m]\!]_\rho$. Se il passo 3 fallisce per una parte $u + k$, sia $K$ un limite per la costante e gli offset di $F(m)$. Poni $\rho(u) = N$ con $N > K + 1$, le altre variabili fuori da $Z$ a 1, e quelle di $Z$ a 0. Allora $[\![l]\!]_\rho \ge N + k$, ma ogni parte di $F(m)$ è al massimo $K + 1 < N$ oppure $N + k'$ con $k' < k$. Se il passo 3 fallisce per $c$, poni ogni variabile fuori da $Z$ a 1. Allora $[\![l]\!]_\rho \ge c$, ma $F(m)$ ha valore $\max\,(d, k'_1 + 1, \dots) < c$. Quindi $l \le m$ vale esattamente quando il passo 3 riesce in ciascuno dei $2^n$ casi, e $l \equiv m$ richiede due verifiche di questo tipo.
:::

::: solution exr:univ-subsingleton-proof
La dimostrazione è quella del @thm:univ-subsingleton. Scrivi $c : \Pi \vec{x}.\,T\,\vec{p}\,\vec{\imath}(\vec{x})$, e siano $c\,\vec{a}$ e $c\,\vec{b}$ con uno stesso tipo. Per induzione su $k$, $a_j \equiv b_j$ per $j < k$, quindi i $k$-esimi argomenti hanno lo stesso tipo. Se è una proposizione, $a_k \equiv b_k$ per l'irrilevanza delle dimostrazioni. Altrimenti il $k$-esimo argomento è un indice $\imath_j$ del risultato, e i due tipi $T\,\vec{p}\,\vec{\imath}(\vec{a})$ e $T\,\vec{p}\,\vec{\imath}(\vec{b})$ sono uguali, quindi $a_k \equiv b_k$. I ridotti ι sono costruiti dagli stessi pezzi, quindi sono uguali. Per il trasporto, `h ▸ x` è `Eq.rec` con motivo `fun b _ => C b`, il valore `x` e la dimostrazione `h`. Poiché `h : a = a` e `Eq.refl a : a = a`, l'irrilevanza delle dimostrazioni dà `h ≡ Eq.refl a`. La regola ι di `Eq` riduce `Eq.rec x (Eq.refl a)` a `x`. Le due regole sono l'irrilevanza definizionale delle dimostrazioni e la regola ι. Lean accetta `(h ▸ x : C a) = x := rfl`.
:::

::: solution exr:univ-hurkens-steps
Espandi $\sigma$ e $\tau$. Allora $\sigma\,(\tau\,t) \to \tau\,t\,U\,\tau$, e i tre argomenti $t$, $U$ e $\tau$ di $\tau$ entrano con un passo β ciascuno, e si ottiene $\lambda p{:}\mathcal{P}U.\,t\,(\lambda x{:}U.\,p\,(\tau\,(x\,U\,\tau)))$. Il termine $x\,U\,\tau$ è il ridotto di $\sigma\,x$, quindi l'@eq:univ-sigma-tau vale a meno di β.

In $\ell_1$, $p : \mathcal{P}U$ e $h_1 : \Pi x{:}U.\,\sigma\,x\,p \to p\,x$. Allora $h_1\,\Omega : \sigma\,\Omega\,p \to p\,\Omega$. Con $t_0 = \lambda p{:}\mathcal{P}U.\,\Pi x{:}U.\,(\sigma\,x\,p \to p\,x)$, si ha $\Omega = \tau\,t_0$, e $\sigma\,\Omega\,p =_\beta t_0\,p' =_\beta \Pi x{:}U.\,\sigma\,x\,p' \to p'\,x$. Poi, $h_1\,(\tau\,(\sigma\,x)) : \sigma\,(\tau\,(\sigma\,x))\,p \to p\,(\tau\,(\sigma\,x))$, che è β-uguale a $\sigma\,x\,p' \to p'\,x$. Quindi $\lambda x{:}U.\,h_1\,(\tau\,(\sigma\,x))$ ha tipo $\sigma\,\Omega\,p$ per conversione, e $\ell_1\,p\,h_1 : p\,\Omega$.

La regola $(\triangle, \square)$ dà il tipo a $U$: $X : \square$ con $\square : \triangle$, e il corpo $(\mathcal{P}\mathcal{P}X \to X) \to \mathcal{P}\mathcal{P}X$ è un genere per la regola $(\square, \square)$. Il tipo $\mathcal{P}\mathcal{P}U \to U$ è un tipo Π da un genere a un genere, quindi la regola $(\square, \square)$ gli dà il tipo.
:::

::: solution exr:univ-girard1972
La tesi segue il paradosso di Burali-Forti (@thm:wo-burali-forti). Si forma nel sistema U il tipo di tutti gli ordini ben fondati, ordinati per grandezza, e si mostra che anche quest'ordine è ben fondato, quindi appartiene al tipo ed è minore di sé stesso. La regola $(\triangle, *)$ forma proposizioni che quantificano su tutti i generi. Il termine di Hurkens non ha proposizioni di questo tipo. Il suo unico quantificatore con dominio $\square$ è in $U = \Pi X{:}\square.\,\dots$, il cui corpo è un genere, quindi usa la regola $(\triangle, \square)$. Le sue proposizioni quantificano su punti e classi di $U$, per le regole $(\square, *)$ e $(*, *)$. Quindi λU⁻ basta.
:::

::: solution exr:univ-hurkens1995
Nella notazione degli insiemi, l'equazione è $\sigma(\tau(t)) = \{p \mid \{y \mid \tau(\sigma(y)) \in p\} \in t\}$ per ogni $t$ in $\mathcal{P}\mathcal{P}U$: una classe $p$ appartiene a $\sigma(\tau(t))$ quando la classe dei punti $y$ con $\tau(\sigma(y)) \in p$ appartiene a $t$. Nei termini dell'@eq:univ-hurkens-defs, l'appartenenza è applicazione, e la classe $\{y \mid \tau(\sigma(y)) \in p\}$ è $p' = \lambda y{:}U.\,p\,(\tau\,(\sigma\,y))$. Quindi l'equazione dice $\sigma\,(\tau\,t)\,p =_\beta t\,p'$, che è l'@eq:univ-sigma-tau, verificata nell'@exr:univ-hurkens-steps. Il punto di cui si dimostra e si confuta che è ben fondato è $\Omega$.
:::
