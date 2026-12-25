---
title: Soluzioni
source: content/F7-type-theory/01-untyped-lambda/solutions.md
source_hash: "393eaa3b"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:ulc-rules
1. La funzione è $\lambda x.\, 2x + 1$. Applicata a $4$, dà $(\lambda x.\, 2x + 1)\, 4$, e un passo β produce $2 \cdot 4 + 1$, che è $9$ una volta eseguiti i calcoli.
2. $\lambda x.\, \lambda y.\, \lambda z.\, x + y z$.
3. Un passo dà $\lambda y.\, 5 - y$, la funzione che sottrae il proprio argomento da $5$.
:::

::: answer chk:ulc-terms
1. $(\lambda x.(\lambda y.((x y) x)))$. Il suo albero ha due nodi $\lambda$, due nodi di applicazione e tre foglie, quindi la sua dimensione è $7$.
2. $\{ y, z \}$. La prima $y$ è libera; la $y$ in $\lambda y.y z$ è legata; $z$ è libera; $x$ è legata.
3. No: le variabili libere sono $\{ y \}$ e $\{ x \}$, e i termini α-equivalenti hanno le stesse variabili libere (@prop:ulc-alpha). Sì: in entrambi i termini la $\lambda$ interna lega l'ultima variabile, ed entrambi si traducono in $\lambda.\lambda.0$.
:::

::: answer chk:ulc-substitution
1. Si applica il punto 5, poiché $z$ è libera in $z w$. Il primo tra $z', z'', \dots$ che non è $x$ e non appartiene a $\{ x, z, w \}$ è $z'$, quindi il risultato è $\lambda z'.z w z'$.
2. $y(\lambda x.x)$. La prima $x$ è libera e viene sostituita. La seconda è legata, e il punto 3 si ferma a $\lambda x$.
3. Il punto 3, poiché $x \notin \operatorname{FV}(y)$. Il risultato è $\lambda y.y$.
:::

::: answer chk:ulc-de-bruijn
1. $\lambda.\lambda.0\,1$ e $\lambda.\lambda.1\,(1\,0)$.
2. $\lambda x.\lambda y.y(x y)$.
3. Sotto la $\lambda$ la soglia è $2$, quindi $0$ e $1$ restano e $2$ diventa $4$: il risultato è $\lambda.0\,1\,4$.
:::

::: answer chk:ulc-beta-eta
1. $(\lambda x.\lambda y.y x)\,a\,(\lambda z.z) \to_\beta (\lambda y.y a)(\lambda z.z) \to_\beta (\lambda z.z)a \to_\beta a$.
2. Sì: è $\lambda x.M x$ con $M = \lambda y.y$ e $x \notin \operatorname{FV}(M)$, e il suo ridotto è $\lambda y.y$. Il passo β al suo interno dà lo stesso termine. No: $\lambda x.f x x$ richiederebbe $M = f x$, e $x$ è libera in $f x$.
3. È debolmente normalizzante, poiché $K I \Omega \to_\beta (\lambda y.\lambda x.x)\,\Omega \to_\beta \lambda x.x$. Non è fortemente normalizzante, poiché contraendo $\Omega$ si ottiene di nuovo $K I \Omega$, all'infinito.
:::

::: answer chk:ulc-confluence
1. Il termine ha due redex, quello alla radice e $(\lambda z.z)w$. I suoi ridotti paralleli sono il termine stesso, $(\lambda x.y)w$ e $y$; contrarre entrambi i redex dà pure $y$, poiché il passo alla radice elimina l'argomento. Lo sviluppo completo è $y[x := w] = y$.
2. No. Il termine $\lambda x.f x$ ha un passo η, verso $f$. Prendi questo passo due volte, come $M \to_\eta N_1$ e $M \to_\eta N_2$ con $N_1 = N_2 = f$. Il termine $f$ non ha passi, quindi nessun $P$ ha $f \to_\eta P$.
3. Un termine può non avere forma normale, come mostra $\Omega$. La proposizione dice che il numero di forme normali è $0$ oppure $1$.
:::

::: answer chk:ulc-strategies
1. $K I \Omega \to_\beta (\lambda y.\lambda x.x)\,\Omega \to_\beta \lambda x.x$ in ordine normale. Anche l'ordine applicativo compie il primo passo, poiché $K I$ è il redex interno più a sinistra, e poi contrae $\Omega$ in sé stesso all'infinito.
2. $(\lambda z.z)w((\lambda y.y)((\lambda z.z)w))$, poi $w((\lambda y.y)((\lambda z.z)w))$, poi $w((\lambda z.z)w)$, poi $w w$.
3. Sì: è una λ-astrazione, benché contenga un redex al suo interno. No: $(\lambda y.y)(\lambda x.x)$ è un redex in testa, non è né una λ-astrazione né una variabile applicata a termini.
:::

## Esercizi

::: solution exr:ulc-free-variables
1. $\lambda x.((x y)(\lambda y.(y x)))$. Entrambe le $x$ sono legate da $\lambda x$. La prima $y$ è libera, mentre la seconda è legata da $\lambda y$. $\operatorname{FV} = \{ y \}$ e la dimensione è $9$.
2. $((\lambda x.(x x))(\lambda y.(y z)))\,x$. Le due $x$ in $\lambda x.x x$ sono legate, $y$ è legata, mentre $z$ e l'ultima $x$ sono libere. $\operatorname{FV} = \{ x, z \}$ e la dimensione è $11$.
3. $(x(\lambda x.(\lambda y.(x z))))\,y$. La prima $x$ è libera, mentre la seconda è legata da $\lambda x$. La $\lambda y$ non lega nessuna occorrenza, $z$ è libera e l'ultima $y$ è libera, poiché non si trova nel corpo di $\lambda y$. $\operatorname{FV} = \{ x, y, z \}$ e la dimensione è $9$.
4. $\lambda x.(\lambda y.(y(\lambda z.(z x))))$. Ogni occorrenza è legata, quindi il termine è chiuso e la sua dimensione è $8$.

Solo il quarto termine è chiuso.
:::

::: solution exr:ulc-reduce-k
$(\lambda x.\lambda y.x)a b \to_\beta (\lambda y.a)b \to_\beta a$, e $(\lambda x.\lambda y.y)a b \to_\beta (\lambda y.y)b \to_\beta b$. Quindi $K$ applicato a due argomenti restituisce il primo. In ordine normale,
$$ S K K a \to_\beta (\lambda y.\lambda z.K z(y z))K a \to_\beta (\lambda z.K z(K z))a \to_\beta K a(K a) \to_\beta (\lambda y.a)(K a) \to_\beta a, $$
in $5$ passi. Poiché $a$ è una variabile qualsiasi, $S K K$ si comporta come l'identità $I$, e infatti $S K K \twoheadrightarrow_\beta \lambda z.z$ (riga 5 della tabella della @sec:ulc-strategies).
:::

::: solution exr:ulc-indices
1. $\lambda.\lambda.1\,(\lambda.0\,1)$, poi $\lambda.(\lambda.0\,1)\,(\lambda.1\,0)$, e $Y$ è $\lambda.(\lambda.1\,(0\,0))\,(\lambda.1\,(0\,0))$.
2. $\lambda x.\lambda y.y(\lambda z.x y z)$ e $(\lambda x.x x)(\lambda x.\lambda y.x)$, che è $\omega K$. Altri nomi danno risposte α-equivalenti; il pacchetto stampa $\lambda x.\lambda x'.x'(\lambda x''.x x' x'')$ per il primo termine.
:::

::: solution exr:ulc-alpha
1. Sì. Con la @def:ulc-alpha, rinomina $x$ e $y$ a sinistra, e $y$ e $x$ a destra, con le nuove variabili $u$ e $v$; entrambi i corpi diventano $u v(\lambda z.z)$ e $u v(\lambda x.x)$, che sono α-equivalenti. Entrambi i termini si traducono in $\lambda.\lambda.1\,0\,(\lambda.0)$.
2. No. Le variabili libere sono $\{ z \}$ e $\{ x \}$. Le traduzioni sono $\lambda.\lambda.1\,0\,z$ e $\lambda.\lambda.1\,0\,x$.
3. No. Dopo aver rinominato le variabili esterne in $u$, i corpi sono $u(\lambda x.x)$ e $u(\lambda x.u)$, e $\lambda x.x \neq_\alpha \lambda x.u$. Le traduzioni sono $\lambda.0\,(\lambda.0)$ e $\lambda.0\,(\lambda.1)$.
4. Sì. In entrambi i termini la $\lambda x$ interna lega la $x$, e la $\lambda$ esterna non lega nulla. Entrambi si traducono in $\lambda.\lambda.0$.
:::

::: solution exr:ulc-rename
1. Alla $\lambda y$: $y \neq x$, $x$ è libera in $x y$ e $y$ è libera in $y z$, quindi si applica il punto 5. Il primo candidato $y'$ non è $x$ e non appartiene a $\{ x, y \} \cup \{ y, z \}$. Il risultato è $\lambda y'.(x y')[x := y z] = \lambda y'.y z y'$.
2. Alla $\lambda x$: $x \neq z$, $z$ è libera nel corpo e $x$ è libera in $x y$, quindi il punto 5 rinomina $x$ in $x'$, il primo candidato non appartenente a $\{ x, z \} \cup \{ x, y \}$. La rinomina $(\lambda y.x y z)[x := x']$ usa il punto 4 in $\lambda y$, poiché $y \neq x$, $x$ è libera in $x y z$ e $y$ non è libera in $x'$, quindi il corpo diventa $\lambda y.x' y z$. Poi per $[z := x y]$ il punto 5 si applica in $\lambda y$, poiché $y$ è libera in $x y$, e rinomina $y$ in $y'$. Il risultato è $\lambda x'.\lambda y'.x' y'(x y)$.
3. La variabile $x$ non è libera in $y(\lambda x.x y)$, quindi il punto 3 si applica alla $\lambda y$ esterna e il termine non cambia: $\lambda y.y(\lambda x.x y)$.

La funzione `SubstNamed` dà gli stessi tre risultati, con le rinominazioni $\lambda y$ in $\lambda y'$ nella parte 1, e $\lambda x$ in $\lambda x'$ e $\lambda y$ in $\lambda y'$ nella parte 2.
:::

::: solution exr:ulc-develop
1. Per induzione su $M$, seguendo la @def:ulc-development. Una variabile dà $x \Rightarrow x$ per la regola 1. Se $M = \lambda x.P$, l'ipotesi induttiva $P \Rightarrow P^*$ e la regola 2 danno $M \Rightarrow \lambda x.P^*$. Se $M = (\lambda x.P) Q$, le ipotesi $P \Rightarrow P^*$ e $Q \Rightarrow Q^*$ e la regola 4 danno $M \Rightarrow P^*[x := Q^*]$. Altrimenti $M = P Q$, e la regola 3 dà $M \Rightarrow P^* Q^*$.
2. $\Omega^* = (x x)[x := \omega] = \Omega$, poiché $\omega$ è in forma normale. Per il secondo termine, $((\lambda y.y x)z)^* = z x$, quindi $M^* = (z x)[x := w] = z w$. Per il terzo, con $D = \lambda x.x x x$, $M^* = (x x x)[x := D] = D D D$, il termine $T_1$ della @prop:ulc-omega.
3. $(\lambda y.(\lambda z.z)y)^* = \lambda y.y$, quindi $M^* = (x x)[x := \lambda y.y] = (\lambda y.y)(\lambda y.y)$, che è un redex. Allora $M^{**} = y[y := \lambda y.y] = \lambda y.y$, la forma normale della riga 13 della tabella della @sec:ulc-strategies. Il redex di $M^*$ è stato creato dalla sostituzione, quindi lo sviluppo di $M$ non poteva contrarlo.
:::

::: solution exr:ulc-weak-not-strong
1. $K I \Omega$, che è chiuso. Raggiunge $\lambda x.x$ in due passi (riga 6 della tabella), e $K I \Omega \to_\beta K I \Omega$ tramite il passo all'interno di $\Omega$.
2. Sia $P$ un sottotermine di $M$ e sia $P = P_0 \to_\beta P_1 \to_\beta \cdots$ infinito. Le tre regole di chiusura della @def:ulc-beta-eta permettono ciascuno di questi passi all'interno di $M$, al posto di $P$, quindi anche $M$ ha una riduzione infinita. Per contrapposizione, se $M$ è fortemente normalizzante, lo è anche $P$.
3. $(\lambda x.y)\,\Omega$ è debolmente normalizzante, e il suo sottotermine $\Omega$ non ha forma normale.
4. $M = N = \omega = \lambda x.x x$. È in forma normale, quindi è fortemente normalizzante, e $\omega\,\omega = \Omega$ non ha forma normale.
:::

::: solution exr:ulc-eta
Un passo η non cambia le variabili libere: $\operatorname{FV}(\lambda x.P x) = \operatorname{FV}(P)$, poiché $x \notin \operatorname{FV}(P)$, e le regole di chiusura mantengono il resto del termine. Procediamo ora per induzione sulla dimensione di $M$ e osserviamo i punti in cui avvengono i due passi.

Se entrambi i passi avvengono nella stessa posizione, $N_1 = N_2$. Se $M = P Q$ e i passi sono in parti diverse, diciamo $P \to_\eta P'$ e $Q \to_\eta Q'$, allora sia $P' Q$ sia $P Q'$ passano a $P' Q'$ in un passo. Se entrambi i passi sono nella stessa parte di un'applicazione, o entrambi nel corpo di una $\lambda$, l'ipotesi induttiva dà $N_1 = N_2$ oppure un ridotto comune in un passo. Le regole di chiusura lo estendono a $M$.

L'unico caso rimanente ha un passo alla radice: $M = \lambda x.P x \to_\eta P = N_1$, con $x \notin \operatorname{FV}(P)$, e l'altro passo nel corpo $P x$. Una variabile non ha passi e $P x$ non è una λ-astrazione, quindi il passo è dentro $P$: $P \to_\eta P'$ e $N_2 = \lambda x.P' x$. Poiché $\operatorname{FV}(P') = \operatorname{FV}(P)$, la variabile $x$ non è libera in $P'$, quindi $N_2 \to_\eta P'$. Inoltre $N_1 = P \to_\eta P'$. Quindi $P'$ è il ridotto comune.
:::

::: solution exr:ulc-substitution-lemma-fails
Poni $M = y$, $N = z$ e $L = x$, quindi $x \in \operatorname{FV}(L)$. Il membro di sinistra è $y[x := z][y := x] = y[y := x] = x$. Il membro di destra è $y[y := x][x := z[y := x]] = x[x := z] = z$. Questi sono diversi. La dimostrazione usa la condizione nel caso $M = y$, dove le serve $L[x := N[y := L]] = L$.
:::

::: solution exr:ulc-twenty
Scrivi $K$ per $\lambda x.\lambda y.x$. Riga 5, ordine normale:
$$ S K K \to_\beta (\lambda y.\lambda z.K z(y z))K \to_\beta \lambda z.K z(K z) \to_\beta \lambda z.(\lambda y.z)(K z) \to_\beta \lambda z.z. $$
L'ordine applicativo compie lo stesso primo passo. Poi il redex interno più a sinistra è $K z$ dentro la funzione, non alla radice:
$$ (\lambda y.\lambda z.K z(y z))K \to_\beta (\lambda y.\lambda z.(\lambda y.z)(y z))K \to_\beta (\lambda y.\lambda z.z)K \to_\beta \lambda z.z. $$
Entrambi compiono $4$ passi. Riga 13, ordine normale:
$$ (\lambda x.x x)(\lambda y.(\lambda z.z)y) \to_\beta (\lambda y.(\lambda z.z)y)(\lambda y.(\lambda z.z)y) \to_\beta (\lambda z.z)(\lambda y.(\lambda z.z)y) \to_\beta \lambda y.(\lambda z.z)y \to_\beta \lambda y.y, $$
in $4$ passi. L'ordine applicativo riduce prima l'argomento: $(\lambda x.x x)(\lambda y.y) \to_\beta (\lambda y.y)(\lambda y.y) \to_\beta \lambda y.y$, in $3$ passi. La riga 19 ha un solo redex a ogni passo, quindi le due strategie coincidono:
$$ \begin{aligned} (\lambda n.\lambda f.\lambda x.f(n f x))(\lambda f.\lambda x.f x) &\to_\beta \lambda f.\lambda x.f((\lambda f.\lambda x.f x)f x) \\ &\to_\beta \lambda f.\lambda x.f((\lambda x.f x)x) \to_\beta \lambda f.\lambda x.f(f x), \end{aligned} $$
in $3$ passi. I comandi `go run ./F7/ulc/cmd/ulc 'S K K'` e `go run ./F7/ulc/cmd/ulc -a 'S K K'`, eseguiti in `examples`, producono queste tracce, e allo stesso modo i comandi per le altre due righe.
:::

::: solution exr:ulc-lean-shift
Il file qui sotto è stato verificato con Lean 4. La dimostrazione di `Tm.size_shift` è per induzione sul termine, per tutte le soglie contemporaneamente, come nella dimostrazione della @prop:ulc-shift. Per un indice, entrambi i rami dell'`if` danno un termine di dimensione $1$.

```lean
inductive Tm where
  | var : Nat → Tm
  | lam : Tm → Tm
  | app : Tm → Tm → Tm
  deriving Repr, DecidableEq

def Tm.shift (c : Nat) : Tm → Tm
  | .var i => if i < c then .var i else .var (i + 1)
  | .lam m => .lam (m.shift (c + 1))
  | .app m n => .app (m.shift c) (n.shift c)

def Tm.size : Tm → Nat
  | .var _ => 1
  | .lam m => m.size + 1
  | .app m n => m.size + n.size + 1

example : Tm.shift 0 (.var 3) = .var 4 := rfl
example : Tm.shift 1 (.var 0) = .var 0 := rfl
example : Tm.shift 0 (.app (.var 0) (.lam (.app (.var 0) (.var 1)))) =
    .app (.var 1) (.lam (.app (.var 0) (.var 2))) := rfl

theorem Tm.size_shift (m : Tm) (c : Nat) : (m.shift c).size = m.size := by
  induction m generalizing c with
  | var i =>
    simp only [Tm.shift]
    split <;> rfl
  | lam m ih => simp [Tm.shift, Tm.size, ih]
  | app m n ihm ihn => simp [Tm.shift, Tm.size, ihm, ihn]
```

:::

::: solution exr:ulc-substitution-alpha
1. Per induzione sulla dimensione di $M$. Se $M$ è una variabile, non è $x$, e il punto 1 dà $M$. Se $M = P Q$, allora $x$ non è libera in nessuna delle due parti, e il punto 2 con l'ipotesi induttiva dà $P Q$. Se $M = \lambda y.P$, allora $y = x$ oppure $x \notin \operatorname{FV}(P)$, e il punto 3 dà $\lambda y.P$.

Per le variabili libere, procediamo per induzione sulla dimensione di $M$, con $x \in \operatorname{FV}(M)$. Se $M = x$, entrambi i membri sono $\operatorname{FV}(N)$. Se $M = P Q$, le parti in cui $x$ è libera seguono dall'ipotesi induttiva, e una parte in cui $x$ non è libera resta invariata per la parte 1. Se $M = \lambda y.P$ con $y \neq x$ e $x \in \operatorname{FV}(P)$, il punto 4 dà $\operatorname{FV}(P[x := N]) \setminus \{ y \} = ((\operatorname{FV}(P) \setminus \{ x \}) \cup \operatorname{FV}(N)) \setminus \{ y \}$, che è $(\operatorname{FV}(M) \setminus \{ x \}) \cup \operatorname{FV}(N)$ poiché $y \notin \operatorname{FV}(N)$. Il punto 5 è lo stesso calcolo con $P[y := z]$ al posto di $P$ e $z$ al posto di $y$. L'ipotesi induttiva si applica a $P[y := z]$, che ha la dimensione di $P$, e $z$ non è libera né in $P$ né in $N$.

2. Serve prima un lemma sulla rinominazione: se $w$ non compare in nessuno tra $P$, $N$, $P[x := N]$ e $x$, e $y \neq x$ e $y \notin \operatorname{FV}(N)$, allora $(P[x := N])\{w/y\} =_\alpha P\{w/y\}[x := N]$. Vale per induzione sulla dimensione di $P$. Qui $N$ non contiene né $y$ libera né $w$, e la $w$ che a sinistra prende il posto di $y$ non può essere catturata, perché $w$ non compare in nessuna parte di $P[x := N]$. I due membri possono differire nei nomi che il punto 5 sceglie, quindi coincidono solo a meno di α. La condizione su $P[x := N]$ è necessaria: per $P = \lambda u.x y$, $N = u$ e $w = u'$, il punto 5 rinomina $\lambda u$ in $\lambda u'$, il membro di sinistra è $\lambda u'.u u'$ e quello di destra è $\lambda u''.u u'$. Dal lemma, se $y \neq x$ e $x \in \operatorname{FV}(P)$, allora per ogni $w$,
$$ (\lambda y.P)[x := N] =_\alpha \lambda w.(P\{w/y\}[x := N]), $$
poiché nel punto 4 il membro di destra rinomina $y$ in $w$ in $\lambda y.P[x := N]$, e nel punto 5 rinomina $z$ in $w$.

Ora procediamo per induzione sulla dimensione di $M$, con $M =_\alpha M'$. Le variabili e le applicazioni seguono dalle clausole della @def:ulc-alpha e dall'ipotesi induttiva. Sia $M = \lambda y.P$ e $M' = \lambda y'.P'$. Se $x$ non è libera in $M$, allora non è libera nemmeno in $M'$ (@prop:ulc-alpha), e la parte 1 dà $M[x := N] = M =_\alpha M' = M'[x := N]$. Altrimenti scegli $w$ che non compare in nessuno tra $M$, $M'$, $N$, $M[x := N]$, $M'[x := N]$ e $x$. Allora $P\{w/y\} =_\alpha P'\{w/y'\}$, poiché la scelta della nuova variabile nel punto 3 non è rilevante. Questi termini sono più piccoli di $M$, quindi l'ipotesi induttiva dà $P\{w/y\}[x := N] =_\alpha P'\{w/y'\}[x := N]$, e la formula qui sopra dà $M[x := N] =_\alpha M'[x := N]$.
:::

::: solution exr:ulc-de-bruijn-proof
Servono prima due fatti. Se nessun nome di $\Gamma$ è libero in $N$, allora $\ulcorner N \urcorner_\Gamma = \ulcorner N \urcorner$, per induzione su $N$. Inoltre $\ulcorner N \urcorner$ non ha alcun indice che punti fuori da esso, quindi ogni spostamento lo lascia invariato. Infatti, a profondità $e$ sotto la radice un indice è minore di $e$, mentre lo spostamento cambia soltanto gli indici maggiori o uguali a $c + e$.

Siano ora le variabili legate di $M$ distinte da $x$ e dalle variabili libere di $N$. Dimostriamo per induzione su $M$, per ogni lista $\Gamma$ di nomi di variabili legate di $M$ di lunghezza $k$, che $\ulcorner M[x := N] \urcorner_\Gamma = \ulcorner M \urcorner_{x, \Gamma}[k := \ulcorner N \urcorner]$. Nella lista $x, \Gamma$, il nome $x$ ha indice $k$ e non appartiene a $\Gamma$.

Se $M = x$, il membro di sinistra è $\ulcorner N \urcorner_\Gamma = \ulcorner N \urcorner$ e quello di destra è $k[k := \ulcorner N \urcorner] = \ulcorner N \urcorner$. Se $M$ è una variabile $y \neq x$ in $\Gamma$, entrambi i membri sono lo stesso indice $i < k$; se $y$ non è in $\Gamma$, entrambi i membri sono $y$. Le applicazioni seguono dall'ipotesi induttiva. Se $M = \lambda y.P$, allora $y \neq x$ e $y \notin \operatorname{FV}(N)$, quindi $M[x := N] = \lambda y.P[x := N]$ per il punto 4, oppure per il punto 3 e la parte 1 dell'@exr:ulc-substitution-alpha. Il membro di sinistra è $\lambda.\ulcorner P[x := N] \urcorner_{\Gamma, y}$, che per ipotesi induttiva, per la lista $\Gamma, y$ di lunghezza $k + 1$, è $\lambda.(\ulcorner P \urcorner_{x, \Gamma, y}[k + 1 := \ulcorner N \urcorner])$. Il membro di destra è $(\lambda.\ulcorner P \urcorner_{x, \Gamma, y})[k := \ulcorner N \urcorner] = \lambda.(\ulcorner P \urcorner_{x, \Gamma, y}[k + 1 := \mathrm{shift}^1_0(\ulcorner N \urcorner)])$, e lo spostamento lascia invariato $\ulcorner N \urcorner$.

Con $k = 0$ ciò dà $\ulcorner M[x := N] \urcorner = \ulcorner M \urcorner_x[0 := \ulcorner N \urcorner]$. Nel teorema, $\mathrm{shift}^1_0(\ulcorner N \urcorner) = \ulcorner N \urcorner$, e gli unici indici di $\ulcorner M \urcorner_x$ che puntano fuori dal termine sono quelli di $x$, che la sostituzione rimpiazza, quindi $\mathrm{shift}^{-1}_0$ lascia invariato il risultato. Per la parte 1 del teorema, la scelta dei nomi legati non cambia nessuno dei due membri.
:::

::: solution exr:ulc-triangle-proof
Prima di tutto, $M \Rightarrow M'$ implica $\operatorname{FV}(M') \subseteq \operatorname{FV}(M)$, per induzione sulle regole. Le regole da 1 a 3 sono immediate. Nella regola 4, $\operatorname{FV}(M'[x := N']) \subseteq (\operatorname{FV}(M') \setminus \{ x \}) \cup \operatorname{FV}(N')$ per l'@exr:ulc-substitution-alpha, anche nella sua parte 1, e questo è contenuto in $\operatorname{FV}((\lambda x.M) N)$ per le ipotesi induttive.

Ora fissiamo $N \Rightarrow N'$ e procediamo per induzione sulle regole di $M \Rightarrow M'$. Per la convenzione della @sec:ulc-terms, le variabili legate di $M$ non sono $x$ e non sono libere in $N$, quindi non lo sono nemmeno in $N'$.

1. $M = M'$ è una variabile. Se è $x$, allora $M[x := N] = N \Rightarrow N' = M'[x := N']$. Altrimenti entrambi i membri sono la variabile e si applica la regola 1.
2. $M = \lambda y.P \Rightarrow \lambda y.P'$. Allora $M[x := N] = \lambda y.P[x := N]$, e l'ipotesi induttiva insieme alla regola 2 dà $\lambda y.P[x := N] \Rightarrow \lambda y.P'[x := N'] = M'[x := N']$.
3. $M = P Q \Rightarrow P' Q'$. L'ipotesi induttiva per entrambe le parti e la regola 3.
4. $M = (\lambda y.P) Q \Rightarrow P'[y := Q']$, con $P \Rightarrow P'$ e $Q \Rightarrow Q'$. Allora $M[x := N] = (\lambda y.P[x := N])\, Q[x := N]$, e la regola 4 con le ipotesi induttive dà $M[x := N] \Rightarrow P'[x := N'][y := Q'[x := N']]$. Il lemma di sostituzione (@thm:ulc-substitution-lemma), con le variabili $y \neq x$ e la condizione $y \notin \operatorname{FV}(N')$, dice che questo termine è $P'[y := Q'][x := N'] = M'[x := N']$.
:::

::: solution exr:ulc-church-rosser-proof
La relazione $\downarrow$ è riflessiva (si prende $P = M$) e simmetrica. Per la transitività, siano $M \twoheadrightarrow_\beta P_1$, $N \twoheadrightarrow_\beta P_1$, $N \twoheadrightarrow_\beta P_2$ e $L \twoheadrightarrow_\beta P_2$. Per il @thm:ulc-church-rosser applicato a $N$, esiste un $Q$ tale che $P_1 \twoheadrightarrow_\beta Q$ e $P_2 \twoheadrightarrow_\beta Q$, e quindi $M \twoheadrightarrow_\beta Q$ e $L \twoheadrightarrow_\beta Q$. Se $M \to_\beta N$, allora $N$ è un ridotto comune, quindi $\downarrow$ contiene $\to_\beta$. Poiché $=_\beta$ è la relazione di equivalenza minima che contiene $\to_\beta$, essa è contenuta in $\downarrow$. Viceversa, $M \twoheadrightarrow_\beta P$ e $N \twoheadrightarrow_\beta P$ danno $M =_\beta P =_\beta N$. Questa è la parte 1 della @prop:ulc-unique-normal-form.

Se $M =_\beta N$ con $N$ in forma normale, la parte 1 dà un $P$ con $M \twoheadrightarrow_\beta P$ e $N \twoheadrightarrow_\beta P$. Un termine in forma normale non ha passi, quindi $P = N$, e $M \twoheadrightarrow_\beta N$.
:::

::: solution exr:ulc-nu
1. Supponiamo che l'albero sia infinito. La radice ha un numero finito di figli e ogni nodo diverso dalla radice sta sotto uno di essi, quindi il sottoalbero di qualche figlio è infinito. Scegliamo un tale figlio e ripetiamo il ragionamento in esso. Si ottiene così un cammino infinito dalla radice, che l'albero per ipotesi non ha.
2. Siano i nodi dell'albero le riduzioni finite $M = M_0 \to_\beta \cdots \to_\beta M_n$ e i figli di una riduzione siano le sue estensioni di un passo. Un termine ha un numero finito di redex, quindi ogni nodo ha un numero finito di figli e un cammino infinito sarebbe una riduzione infinita di $M$. Per il punto 1 l'albero è finito, quindi le sue riduzioni hanno una lunghezza massima, $\nu(M)$. Se $M \to_\beta N$, allora $N \in \mathrm{SN}$, e la riduzione più lunga di $N$ con il passo $M \to_\beta N$ davanti mostra che $\nu(M) \ge \nu(N) + 1$.
3. Ogni cammino nella @fig:ulc-opening dal termine in alto a $z z$ ha $2$ oppure $3$ passi, e $z z$ non ha passi, quindi la riduzione più lunga ha $3$ passi.
:::

::: solution exr:ulc-church1941
1. In $K = \lambda x.\lambda y.x$, la variabile $y$ non è libera nel corpo $x$. In $I = \lambda x.x$ e $\omega = \lambda x.x x$ la variabile è libera nel corpo, e $\Omega$ è un'applicazione di termini λI. In $\lambda x.y$ la variabile $x$ non è libera in $y$.
2. Per induzione sul passo. Per un passo alla radice, $(\lambda x.M) N \to_\beta M[x := N]$ con $x \in \operatorname{FV}(M)$, l'@exr:ulc-substitution-alpha dà $\operatorname{FV}(M[x := N]) = (\operatorname{FV}(M) \setminus \{ x \}) \cup \operatorname{FV}(N) = \operatorname{FV}((\lambda x.M) N)$. Ogni $\lambda z.P$ dentro $M[x := N]$ proviene da $M$ o da $N$, oppure da una rinominazione del punto 5, e il suo corpo mantiene la variabile libera $z$ dalla stessa formula. Un passo dentro $\lambda z.P$ mantiene le variabili libere di $P$, quindi mantiene $z$ libera nel corpo.
3. Poiché $x \in \operatorname{FV}(M)$, il punto 1 della @def:ulc-substitution inserisce una copia di $N$ in $M[x := N]$; le rinominazioni del punto 5 cambiano solo le variabili legate di $M$, e nessuna variabile libera di $N$ viene catturata. Una riduzione infinita di $N$ avviene all'interno di questa copia, per le regole di chiusura.
4. In $(\lambda x.y)\,\Omega$, il passo alla radice elimina $\Omega$, che ha una riduzione infinita; ciò richiede $\lambda x$ con $x$ non libera nel corpo. In $K I \Omega$, il secondo passo $(\lambda y.I)\,\Omega \to_\beta I$ elimina $\Omega$, e $\lambda y$ deriva da $K$. Per la parte 3 nessun passo di un termine λI elimina un tale sottotermine. Church e Rosser dimostrarono di più: nella λI-calcolo un termine con forma normale è fortemente normalizzante [@churchrosser1936]. Barendregt lo presenta come teorema di conservazione per la λI-calcolo [@barendregt1984, Sezione 11.3].
:::

::: solution exr:ulc-takahashi
La riduzione parallela $\Rightarrow$ è la minima relazione che soddisfa queste quattro regole. Prima: $a \Rightarrow a$ per ogni variabile e per $\mathsf{K}$ e $\mathsf{S}$. Seconda: se $P \Rightarrow P'$ e $Q \Rightarrow Q'$, allora $P Q \Rightarrow P' Q'$. Terza: se $P \Rightarrow P'$, allora $\mathsf{K} P Q \Rightarrow P'$ per ogni $Q$. Quarta: se $P \Rightarrow P'$, $Q \Rightarrow Q'$ e $R \Rightarrow R'$, allora $\mathsf{S} P Q R \Rightarrow P' R'(Q' R')$. Come nel @lem:ulc-parallel, $P \Rightarrow P$ per ogni termine, un passo è un passo parallelo e un passo parallelo è una sequenza di passi. Lo sviluppo completo è $a^* = a$ per ogni atomo, $(\mathsf{K} P Q)^* = P^*$, $(\mathsf{S} P Q R)^* = P^* R^*(Q^* R^*)$ e $(P Q)^* = P^* Q^*$ per ogni altra applicazione.

Proprietà del triangolo: se $M \Rightarrow N$, allora $N \Rightarrow M^*$. Per induzione sulla dimensione di $M$. Un atomo ha $N = M = M^*$. Se $M = \mathsf{K} P Q$, ci sono due casi. O $N = P'$ con $P \Rightarrow P'$, e l'ipotesi induttiva dà $P' \Rightarrow P^* = M^*$. Oppure l'ultima regola è la regola per l'applicazione. Allora, poiché $\mathsf{K} P$ non ha la forma di un passo, $N = \mathsf{K} P' Q'$, e la regola per $\mathsf{K}$ con $P' \Rightarrow P^*$ dà $N \Rightarrow P^*$. Se $M = \mathsf{S} P Q R$, o $N = P' R'(Q' R')$, e la regola per l'applicazione applicata tre volte con le ipotesi induttive dà $N \Rightarrow P^* R^*(Q^* R^*)$; oppure $N = \mathsf{S} P' Q' R'$, e la regola per $\mathsf{S}$ dà lo stesso risultato. Per ogni altra applicazione $M = P Q$, si applica solo la regola per l'applicazione, quindi $N = P' Q'$, e $N \Rightarrow P^* Q^* = M^*$. A differenza del λ-calcolo, non serve alcun lemma di sostituzione, poiché i passi si limitano a spostare sottotermini.

Quindi $\Rightarrow$ ha la proprietà del rombo e il @lem:ulc-tiling, con l'osservazione che lo segue, mostra che i passi sono confluenti.
:::
