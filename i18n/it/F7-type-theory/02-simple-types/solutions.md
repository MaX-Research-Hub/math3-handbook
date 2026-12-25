---
title: Soluzioni
source: content/F7-type-theory/02-simple-types/solutions.md
source_hash: "63175b3f"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:stlc-rules
1. Con $\Gamma = x : o, y : o \to o$,
$$ \dfrac{\dfrac{\dfrac{\dfrac{}{\Gamma \vdash y : o \to o}\ \mathrm{var} \quad \dfrac{}{\Gamma \vdash x : o}\ \mathrm{var}}{\Gamma \vdash y x : o}\ {\to}\mathrm{E}}{x : o \vdash \lambda y{:}o \to o.y x : (o \to o) \to o}\ {\to}\mathrm{I}}{\vdash \lambda x{:}o.\lambda y{:}o \to o.y x : o \to (o \to o) \to o}\ {\to}\mathrm{I} $$
2. Solo il secondo. Per il primo, ${\to}\mathrm{E}$ richiederebbe $x : A \to o$ e $x : A$, ma il contesto assegna a $x$ il solo tipo $o \to o$. Quindi $A \to o = o \to o$, da cui $A = o$, e $A = o \to o$, che insieme danno $o = o \to o$. Il secondo ha la derivazione var, var, ${\to}\mathrm{E}$ per $f x : o$ in $f : o \to o, x : o$, e poi ${\to}\mathrm{I}$. Nel terzo, la $\lambda x$ interna lega la $x$ del corpo. Dopo la rinomina in $\lambda x{:}o.\lambda x'{:}o \to o.x'$ di cui ha bisogno un contesto con variabili distinte, il corpo ha tipo $o \to o$, quindi il termine ha tipo $o \to (o \to o) \to o \to o$ e non $o \to (o \to o) \to o$.
3. $M = \lambda x{:}o \to o.x$.
:::

::: answer chk:stlc-properties
1. Sia $\vdash \lambda x.\lambda y.x y(y x) : C$. La parte 3 della @prop:stlc-generation, usata due volte, dà $x : A, y : B \vdash x y(y x) : D$. La parte 2 dà i tipi di $x y$ e $y x$, e poi la parte 2 ancora e la parte 1 danno $A = B \to E$ per $x y$ e $B = A \to F$ per $y x$, per certi $E$ e $F$. Quindi $A = (A \to F) \to E$, e $A$ sarebbe una parte di sé stesso, come nella dimostrazione della @prop:stlc-no-omega. Un tipo simile non esiste.
2. Il termine $(\lambda x.x)(\lambda y.y)$ ha pure il tipo principale $\alpha \to \alpha$: l'argomento ha un tipo $A \to A$ e la funzione il tipo $(A \to A) \to A \to A$. I due termini hanno gli stessi tipi, tutti i tipi $A \to A$, quindi questo passo non fa crescere l'insieme.
3. Nel caso $M = \lambda y.P$. Qui $y \notin \operatorname{FV}(N)$ fa sì che $M[x := N] = \lambda y.P[x := N]$, senza rinomina secondo la @def:ulc-substitution, e $y \notin \operatorname{dom}(\Gamma)$ fa sì che $\Gamma, y : C$ sia un contesto, nel quale $N$ mantiene il suo tipo per la @prop:stlc-weakening.
:::

::: answer chk:stlc-inference
1. Con $t_1$ per $x$, $t_2$ per $y$ e $t_3$ per $y x$, si ha $\tau = t_1 \to t_2 \to t_3$ ed $E = \{ t_2 = t_1 \to t_3 \}$. Il passo 5 sostituisce $t_1 \to t_3$ a $t_2$, e il tipo principale è $t_1 \to (t_1 \to t_3) \to t_3$, che rinominato diventa $\alpha \to (\alpha \to \beta) \to \beta$.
2. Sì: metti $o$ al posto di $\alpha$ e di $\beta$. No: $\alpha \to \beta \to \alpha$ è $\alpha \to (\beta \to \alpha)$, e adattarlo a $(o \to o) \to (o \to o)$ richiede $\alpha = o \to o$ e $\alpha = o$. No: un'istanza di un tipo ha almeno tante occorrenze di atomi quante il tipo, e $\alpha \to \alpha$ ne ha due, contro tre.
3. Passo 5, al controllo dell'occorrenza. Le equazioni sono $t_1 = t_2 \to t_3$, $t_2 = t_1 \to t_4$ e $t_3 = t_4 \to t_5$. La prima sostituisce $t_2 \to t_3$ a $t_1$, e la seconda diventa $t_2 = (t_2 \to t_3) \to t_4$, con $t_2$ su entrambi i lati.
:::

::: answer chk:stlc-weak
1. $\delta(o \to o \to o) = 3$, $\delta((o \to o) \to o) = 3$ e $\delta(N_{o \to o}) = 4$, poiché $N_{o \to o} = N \to N$ e $\delta(N) = 3$.
2. Il passo dà $(\lambda z{:}o.z)\,y$, un nuovo redex, per il caso 3: il corpo $x y$ ha il sottotermine $x\,y$ e $Q = \lambda z{:}o.z$ è un'astrazione. Il suo grado è $\delta(o \to o) = 2$, minore del grado $\delta((o \to o) \to o) = 3$ del redex contratto.
3. Il redex più a sinistra di grado massimo può avere un altro redex dello stesso grado nel suo argomento, e il passo copia quel redex una volta per ogni occorrenza della variabile. Allora il numero $n$ aumenta e la coppia non diminuisce. L'@exr:stlc-creation fornisce un esempio.
:::

::: answer chk:stlc-tait
1. Sia $N \in \mathrm{Red}_o = \mathrm{SN}$. Una riduzione di $(\lambda x.x) N$ compie passi interni a $N$, e forse una volta il passo alla radice, che dà un ridotto di $N$; dopo, i passi sono passi di un ridotto di $N$. Poiché $N$ e i suoi ridotti sono in SN, ogni riduzione di $(\lambda x.x) N$ è finita. Quindi $(\lambda x.x) N \in \mathrm{Red}_o$ e $\lambda x.x \in \mathrm{Red}_{o \to o}$.
2. Sì: $\lambda x.x x$ è in forma normale, quindi è in $\mathrm{SN} = \mathrm{Red}_o$. No: $\lambda x.x x \in \mathrm{SN} = \mathrm{Red}_o$, e $(\lambda x.x x)(\lambda x.x x) = \Omega$ non è in SN.
3. CR1 per $A$ dà $N \in \mathrm{SN}$, quindi $\nu(N)$ esiste. CR2 per $A$ dà $N' \in \mathrm{Red}_A$.
:::

::: answer chk:stlc-expressive
1. $\mathit{zero}\,\overline{0} \to_\beta \lambda f.\lambda x.\overline{0}\,(\lambda y.x)\,(f x) \to_\beta \lambda f.\lambda x.(\lambda x'.x')(f x) \to_\beta \lambda f.\lambda x.f x = \overline{1}$, in $3$ passi, omettendo i tipi. Inoltre $\mathit{zero}\,\overline{2} \to_\beta \lambda f.\lambda x.\overline{2}\,(\lambda y.x)\,(f x)$, che si riduce a $\lambda f.\lambda x.(\lambda y.x)((\lambda y.x)(f x))$ e poi a $\lambda f.\lambda x.x = \overline{0}$.
2. Applica $\lambda y.f x$ a $x$, $n$ volte. Per $n = 0$ il risultato è $x$, e per $n \ge 1$ è $f x$. Quindi è la funzione che vale $0$ in $0$ e $1$ altrove, il polinomio esteso $\operatorname{ifzero}(n, 0, 1)$.
3. Un numerale ha due $\lambda$ alla radice, mentre $\lambda f{:}o \to o.f$ ne ha una. È η-uguale a $\overline{1} = \lambda f{:}o \to o.\lambda x{:}o.f x$, che con un passo η diventa proprio quel termine.
:::

## Esercizi

::: solution exr:stlc-first-types
1. Con $\Gamma = x : o \to o, y : o$: var dà $\Gamma \vdash x : o \to o$ e $\Gamma \vdash y : o$, ${\to}\mathrm{E}$ dà $\Gamma \vdash x y : o$ e ${\to}\mathrm{I}$ applicato due volte dà il giudizio.
2. Con $\Gamma = x : o, f : o \to o \to o$: var dà $\Gamma \vdash f : o \to o \to o$ e $\Gamma \vdash x : o$, ${\to}\mathrm{E}$ dà $\Gamma \vdash f x : o \to o$, ${\to}\mathrm{E}$ ancora con $\Gamma \vdash x : o$ dà $\Gamma \vdash f x x : o$ e ${\to}\mathrm{I}$ applicato due volte dà il giudizio.
3. Con $\Gamma = g : (o \to o) \to o$: var dà $\Gamma, z : o \vdash z : o$ e ${\to}\mathrm{I}$ dà $\Gamma \vdash \lambda z{:}o.z : o \to o$. Var dà $\Gamma \vdash g : (o \to o) \to o$, ${\to}\mathrm{E}$ dà $\Gamma \vdash g(\lambda z{:}o.z) : o$ e ${\to}\mathrm{I}$ dà il giudizio.
4. Non derivabile. L'ultima regola sarebbe ${\to}\mathrm{I}$, da $x : o \to o \vdash x x : o$, e questo giudizio verrebbe da ${\to}\mathrm{E}$ con $x : A \to o$ e $x : A$. La parte 1 della @prop:stlc-generation rende entrambi i tipi $o \to o$, quindi $A = o$ e poi $A = o \to o$, il che è impossibile. Il comando `stlc` stampa `(→E) x needs an argument of type o, but x has type o → o`.
:::

::: solution exr:stlc-typable
1. $\alpha \to (\alpha \to \beta) \to \beta$.
2. $((\alpha \to \alpha) \to \beta) \to \beta$.
3. $(\alpha \to \alpha \to \beta) \to \alpha \to \beta$: entrambi gli argomenti di $x$ sono $y$, quindi hanno uno stesso tipo.
4. Nessun tipo: il sottotermine $z z$ non ne ha (@prop:stlc-no-omega). L'@alg:stlc-infer fallisce al controllo dell'occorrenza, sull'equazione $t_3 = t_3 \to t_4$ di $z z$. Il suo ridotto $\lambda y.y$ ha tipo $\alpha \to \alpha$.
5. $\alpha \to \beta \to \beta$.

Il comando `stlc -infer` stampa questi tipi e l'errore.
:::

::: solution exr:stlc-twice
1. $\overline{0} : \alpha \to \beta \to \beta$, $\overline{1} : (\alpha \to \beta) \to \alpha \to \beta$, e sia $\overline{2}$ sia $\overline{3}$ hanno tipo $(\alpha \to \alpha) \to \alpha \to \alpha$. In $\overline{1}$ la funzione $f$ viene applicata una volta, quindi nulla lega il tipo del suo valore al tipo del suo argomento. In $\overline{2}$ il valore di $f$ è a sua volta un argomento di $f$, e l'equazione per $f(f x)$ rende uguali i due tipi.
2. Il tipo principale di $\mathit{twice}\,\mathit{twice}$ è $(\alpha \to \alpha) \to \alpha \to \alpha$. Nella sua derivazione la seconda copia ha tipo $N_\alpha = (\alpha \to \alpha) \to \alpha \to \alpha$, e la prima copia ha tipo $N_{\alpha \to \alpha} = ((\alpha \to \alpha) \to \alpha \to \alpha) \to (\alpha \to \alpha) \to \alpha \to \alpha$, come per $2_{o \to o}\,2_o$ nella @sec:stlc-weak. Nello stile di Curry un singolo termine può assumere entrambi i tipi; nello stile di Church le due copie sono termini diversi.
:::

::: solution exr:stlc-church-s
$S_{A,B,C} = \lambda x{:}A \to B \to C.\lambda y{:}A \to B.\lambda z{:}A.x z(y z)$ ha tipo $(A \to B \to C) \to (A \to B) \to A \to C$, e $K_{A,B} = \lambda x{:}A.\lambda y{:}B.x$ ha tipo $A \to B \to A$. Per $S K K : A \to A$ prendi $C = A$. Il primo $K$ deve avere tipo $A \to B \to A$ e il secondo tipo $A \to B$, quindi $B$ deve essere una freccia $B' \to A$ per il secondo $K$, che è $K_{A,B'}$. Dunque
$$ S_{A,\,B' \to A,\,A}\;K_{A,\,B' \to A}\;K_{A,\,B'} : A \to A $$
per ogni tipo $B'$. Per $A = B' = o$, il comando `go run ./F7/stlc/cmd/stlc '(λx:o->(o->o)->o.λy:o->o->o.λz:o.xz(yz))(λx:o.λy:o->o.x)(λx:o.λy:o.x)'` stampa una derivazione la cui prima riga, la conclusione, termina con `: o → o`.
:::

::: solution exr:stlc-expansion
1. $(\lambda x.\lambda y.y)(\lambda z.z z) \to_\beta \lambda y.y$, di tipo $\alpha \to \alpha$. Il termine ha il sottotermine $z z$, quindi non ha tipo per la @prop:stlc-no-omega.
2. Il ridotto $(\lambda x.x)(\lambda x.x)$ ha tipo $\alpha \to \alpha$, con le due copie in $(\alpha \to \alpha) \to \alpha \to \alpha$ e $\alpha \to \alpha$. Il termine ha il sottotermine $i\,i$, quindi non ha tipo: prima del passo le due copie sono un'unica variabile con un unico tipo.
3. Per induzione su $P$, per ogni $\Gamma$ e $B$ insieme. Se $P = x$, allora $\Gamma \vdash Q : B$, quindi $B = A$ per la @prop:stlc-unique-type, e la regola var dà $\Gamma, x : A \vdash x : A$. Se $P = y \ne x$, l'indebolimento dà $\Gamma, x : A \vdash y : B$. Se $P = P_1 P_2$ oppure $P = \lambda y{:}C.P_1$, con $y$ rinominata in modo che non sia $x$ e non stia in $\operatorname{dom}(\Gamma)$, le parti 2 e 3 della @prop:stlc-generation scompongono la derivazione di $P[x := Q]$. L'ipotesi induttiva (con l'indebolimento di $Q$ a $\Gamma, y : C$ nel secondo caso) dà gli stessi giudizi per le parti di $P$ nel contesto con $x : A$. La regola ${\to}\mathrm{E}$ oppure ${\to}\mathrm{I}$ le ricompone. Quindi ${\to}\mathrm{I}$ e ${\to}\mathrm{E}$ danno $\Gamma \vdash (\lambda x{:}A.P) Q : B$. Il caso $P = x$ usa la @prop:stlc-unique-type, che non vale nello stile di Curry; è di lì che passano le parti 1 e 2.
:::

::: solution exr:stlc-skk
Le variabili $x$, $y$ e $z$ in $S$ sono $t_1$, $t_2$ e $t_3$, e le sue tre applicazioni danno $t_4$, $t_5$ e $t_6$. Il primo $K$ ha $t_7$ e $t_8$, l'applicazione $S K$ dà $t_9$, il secondo $K$ ha $t_{10}$ e $t_{11}$, e il termine intero dà $t_{12}$. Le equazioni sono
$$ \begin{gathered} t_1 = t_3 \to t_4, \quad t_2 = t_3 \to t_5, \quad t_4 = t_5 \to t_6, \\ t_1 \to t_2 \to t_3 \to t_6 = (t_7 \to t_8 \to t_7) \to t_9, \quad t_9 = (t_{10} \to t_{11} \to t_{10}) \to t_{12}. \end{gathered} $$
Il comando `go run ./F7/stlc/cmd/stlc -infer '(λx.λy.λz.xz(yz))(λx.λy.x)(λx.λy.x)'` le stampa insieme ai $15$ passi di unificazione e termina con `type α → α`. Lungo il percorso assegna $(t_7 \to t_8) \to t_7 \to t_7$ a $t_9$, il tipo di $S K$, poi $t_{10}$ a $t_7$, $t_{11} \to t_{10}$ a $t_8$ e $t_{10} \to t_{10}$ a $t_{12}$. Il tipo del termine intero è $\tau(M) = t_{12}$, quindi è $t_{10} \to t_{10}$, che il comando stampa come `α → α`. Quindi il primo $K$ è usato con il tipo $t_{10} \to (t_{11} \to t_{10}) \to t_{10}$ e il secondo al tipo $t_{10} \to t_{11} \to t_{10}$, come nell'@exr:stlc-church-s con $A = t_{10}$ e $B' = t_{11}$.
:::

::: solution exr:stlc-weak-trace
Entrambi i redex hanno funzioni di tipo $(o \to o) \to o \to o$, quindi entrambi hanno grado $3$: la radice, la cui funzione è $\lambda x{:}o \to o.\lambda y{:}o.x(x y)$, e l'argomento $(\lambda z{:}o \to o.z)(\lambda w{:}o.w)$, al percorso `a`. Il comando `stlc -weak` stampa

```text
0   (3,2)  contract degree 3 at "a"  (λx.λy.x(xy))((λz.z)(λw.w))
1   (3,1)  contract degree 3 at ""  (λx.λy.x(xy))(λw.w)
2   (2,2)  contract degree 2 at "ba"  λy.(λw.w)((λw.w)y)
3   (2,1)  contract degree 2 at "b"  λy.(λw.w)y
4   (0,0)  normal  λy.y
```

Il redex in `a` inizia a destra della radice e viene contratto per primo. Il passo sulla radice crea due redex di grado $2$, per il caso 3 del @lem:stlc-created, poiché $x$ compare due volte in una posizione di funzione. La forma normale è $\lambda y{:}o.y$, dopo $4$ passi. Se si contrae prima la radice, il risultato è $\lambda y{:}o.((\lambda z.z)(\lambda w.w))(((\lambda z.z)(\lambda w.w))\,y)$, con due copie del redex di grado $3$, quindi la coppia resta $(3, 2)$ e non diminuisce.
:::

::: solution exr:stlc-closed-normal
Come nella dimostrazione del @lem:stlc-closed-normal, un termine in forma normale è un'astrazione oppure $y\,Q_1 \cdots Q_m$ con $m \ge 0$ e $y$ nel contesto, dato che un'astrazione applicata a un argomento è un redex. In ogni parte, le variabili legate finora hanno tipo $o$, tranne $f$ nelle parti 2 e 3, che è legata per ultima, quando il tipo rimasto è $o$. Perciò finché il tipo rimasto è un tipo freccia, un termine $y\,Q_1 \cdots Q_m$ avrebbe tipo $o$, e il termine è un'astrazione. È per questo che ogni termine comincia con una λ per ogni freccia principale del suo tipo.

1. Il termine è $\lambda x{:}o.\lambda y{:}o.Q$ con $Q$ in forma normale di tipo $o$ in $x : o, y : o$. La testa di $Q$ ha tipo $o$, quindi $m = 0$, e $Q$ è $x$ oppure $y$. I termini sono $\lambda x{:}o.\lambda y{:}o.x$ e $\lambda x{:}o.\lambda y{:}o.y$.
2. Il termine è $\lambda f{:}o \to o.Q$ con $Q$ di tipo $o$ in $f : o \to o$. Allora $Q = f\,Q_1$ con $Q_1$ di nuovo di tipo $o$ nello stesso contesto, e un tale $Q$ più breve ne darebbe uno ancora più breve. Quindi non ne esiste nessuno. Il Capitolo 3 legge questo come il fatto che $(o \to o) \to o$ non ha dimostrazione.
3. Il termine è $\lambda x{:}o.\lambda f{:}o \to o.Q$ con $Q$ di tipo $o$ in $x : o, f : o \to o$, quindi $Q = x$ oppure $Q = f\,Q_1$, e $Q = f^n x$. I termini sono $\lambda x{:}o.\lambda f{:}o \to o.f^n x$ per $n \ge 0$, i numerali con i loro argomenti nell'altro ordine.
:::

::: solution exr:stlc-infer-combinators
Per $C$, con $t_1, t_2, t_3$ per $x, y, z$ e $t_4, t_5$ per $x z$ e $x z y$, le equazioni sono $t_1 = t_3 \to t_4$ e $t_4 = t_2 \to t_5$, e il tipo è $(t_3 \to t_2 \to t_5) \to t_2 \to t_3 \to t_5$. Per $B$, con $t_4$ per $y z$ e $t_5$ per $x(y z)$, sono $t_2 = t_3 \to t_4$ e $t_1 = t_4 \to t_5$. Il comando stampa

| Termine | Tipo principale |
| --- | --- |
| $S K$ | $(\alpha \to \beta) \to \alpha \to \alpha$ |
| $K I$ | $\alpha \to \beta \to \beta$ |
| $C$ | $(\alpha \to \beta \to \gamma) \to \beta \to \alpha \to \gamma$ |
| $B$ | $(\alpha \to \beta) \to (\gamma \to \alpha) \to \gamma \to \beta$ |
| $\lambda x.\lambda y.x(\lambda z.y)$ | $((\alpha \to \beta) \to \gamma) \to \beta \to \gamma$ |

Il tipo di $S K$ è un'istanza del tipo di $K I$, con $\alpha \to \beta$ per $\alpha$ e $\alpha$ per $\beta$. Entrambi i termini si riducono a un termine che restituisce il suo secondo argomento, ma $S K$ applica il suo primo argomento al secondo, quindi impone una condizione in più. Nessun altro tipo è un'istanza di un altro. Un'istanza ha almeno tante occorrenze di atomi quante il tipo di partenza, quindi solo un tipo con meno occorrenze o uguali potrebbe essere più generale. Confrontare ciascuno degli ultimi tre con $\alpha \to \beta \to \beta$ oppure $(\alpha \to \beta) \to \alpha \to \alpha$ obbliga una variabile a essere uguale a due tipi diversi. Tra gli ultimi tre, i tipi di $C$ e $B$ hanno ciascuno sei occorrenze di atomi. Quindi uno è un'istanza dell'altro solo se la sostituzione mette un atomo per ogni variabile, cosa che mantiene la forma, ma le loro forme sono diverse. Il tipo di $\lambda x.\lambda y.x(\lambda z.y)$ ne ha cinque, quindi è l'unico candidato a un tipo più generale di uno degli altri due. Il tipo del suo primo argomento è $(\alpha \to \beta) \to \gamma$, mentre i tipi del primo argomento di $C$ e $B$ iniziano con una variabile, $\alpha \to \beta \to \gamma$ e $\alpha \to \beta$. Una sostituzione dovrebbe rendere la freccia $\alpha \to \beta$ uguale a quella variabile, e nessuna sostituzione lo fa.
:::

::: solution exr:stlc-tower-count
I comandi, con `N` per il tipo $(o \to o) \to o \to o$ di $2_o$ e $3_o$ come nella @sec:stlc-weak, sono `stlc -weak '(λf:N.λx:o->o.f(fx))(λf:o->o.λx:o.f(f(fx)))'` e simili. Danno

| Termine | Passi | Prime coppie | Forma normale |
| --- | --- | --- | --- |
| $2_{o \to o}\,3_o$ | $6$ | $(4,1), (3,2), (3,1), (2,3)$ | $\overline{9}$ |
| $3_{o \to o}\,2_o$ | $10$ | $(4,1), (3,3), (3,2), (3,1)$ | $\overline{8}$ |
| $3_{o \to o}\,3_o$ | $16$ | $(4,1), (3,3), (3,2), (3,1)$ | $\overline{27}$ |

e $3^2 = 9$, $2^3 = 8$ e $3^3 = 27$. Il primo passo produce tanti redex di grado $3$ quante sono le occorrenze di $f$ nel primo numerale. Poi i giri di grado $2$ hanno $3$, $6$ e $12$ passi: il termine $3_{o \to o}\,2_o$ ha un valore minore di $2_{o \to o}\,3_o$, ma la sua riduzione è più lunga.
:::

::: solution exr:stlc-lean-numerals
Il file seguente è stato verificato con Lean 4.

```lean
def Num (α : Type) := (α → α) → α → α

def num {α : Type} : Nat → Num α
  | 0 => fun _ x => x
  | n + 1 => fun f x => f (num n f x)

def two {α : Type} : Num α := fun f x => f (f x)
def four {α : Type} : Num α := fun f x => f (f (f (f x)))

example : two (α := Nat → Nat) two = (four : Num Nat) := rfl
example : (two : Num Nat) = num 2 := rfl

def pow {α : Type} (m : Num (α → α)) (n : Num α) : Num α := m n

example : pow (num 3) (num 2) = (num 8 : Num Nat) := rfl
example : pow (num 2) (num 3) = (num 9 : Num Nat) := rfl

def toNat (n : Num Nat) : Nat := n Nat.succ 0

example : toNat (pow (num 3) (num 3)) = 27 := rfl

#reduce two (α := Nat → Nat) two
```

L'ultima riga stampa `fun x x_1 => x (x (x (x x_1)))`, il numerale $4$. La funzione `pow` calcola $n^m$ a partire da numerali su due tipi, come fa $2_{o \to o}\,2_o$ nella @sec:stlc-weak; la @sec:stlc-expressive mostra che nessun termine lo fa su un solo tipo. Il termine `two (α := Nat) two` produce un errore: l'argomento `two` ha tipo `Num ?m.1`, ma il primo `two` si aspetta un argomento di tipo `Nat → Nat`. È lo stesso motivo per cui $2_o\,2_o$ non ha un tipo: su un solo tipo, un numerale non può essere applicato a un numerale.
:::

::: solution exr:stlc-strengthening
Per induzione sulla derivazione di $\Gamma \vdash M : A$, per ogni $\Gamma$ e $A$ insieme. Per var, $\Gamma'$ è $x : A$. Per ${\to}\mathrm{E}$, con $M = P Q$, l'ipotesi induttiva dà un tipo a $P$ e a $Q$ nelle parti di $\Gamma$ con le loro variabili libere. Entrambe le parti sono contenute in $\Gamma'$, poiché $\operatorname{FV}(P Q) = \operatorname{FV}(P) \cup \operatorname{FV}(Q)$, quindi la parte 2 della @prop:stlc-weakening e ${\to}\mathrm{E}$ danno $\Gamma' \vdash P Q : A$. Per ${\to}\mathrm{I}$, con $M = \lambda x.P$, $A = B \to C$ e $x \notin \operatorname{dom}(\Gamma)$, l'ipotesi induttiva dà un tipo a $P$ in una parte di $\Gamma, x : B$ che è contenuta in $\Gamma', x : B$, poiché $\operatorname{FV}(P) \subseteq \operatorname{FV}(\lambda x.P) \cup \{ x \}$. La parte 2 e ${\to}\mathrm{I}$ danno $\Gamma' \vdash \lambda x.P : B \to C$.
:::

::: solution exr:stlc-unify-size
1. Con $t_1, t_2$ per $y, f$ e $t_3, t_4$ per $f y$ e $f y y$, le equazioni sono $t_2 = t_1 \to t_3$ e $t_3 = t_1 \to t_4$, e il tipo è $t_1 \to (t_1 \to t_1 \to t_4) \to t_4$, cioè $\alpha \to (\alpha \to \alpha \to \beta) \to \beta$. Il termine $D$ ha $2$ astrazioni, $2$ applicazioni e $3$ variabili, quindi la sua dimensione è $7$. Il termine $M_k$ ha la $\lambda x$, $k$ copie di $D$, $k$ applicazioni e la variabile $x$, quindi la sua dimensione è $1 + 7k + k + 1 = 8k + 2$.
2. Sia $A_0 = \alpha$ e $A_{j + 1} = (A_j \to A_j \to \gamma_{j + 1}) \to \gamma_{j + 1}$, con variabili nuove $\gamma_j$. Una copia di $D$ ha tipo $t \to (t \to t \to t') \to t'$ con $t$ e $t'$ proprie, quindi applicata a un termine di tipo $A_j$ ha tipo $A_{j + 1}$. Quindi il tipo principale di $M_k$ è $\alpha \to A_k$. Il numero $a_j$ di atomi in $A_j$ soddisfa $a_0 = 1$ e $a_{j + 1} = 2 a_j + 2$, quindi $a_k = 3 \cdot 2^k - 2$, e il tipo di $M_k$ ha $3 \cdot 2^k - 1$ atomi, contro la dimensione $8k + 2$ del termine. Come grafo che condivide le parti uguali, il tipo ha dimensione lineare in $k$.
3. Il comando `stlc -infer` dà $\alpha \to (\alpha \to \alpha \to \beta) \to \beta$ per $M_1$, $\alpha \to (((\alpha \to \alpha \to \beta) \to \beta) \to ((\alpha \to \alpha \to \beta) \to \beta) \to \gamma) \to \gamma$ per $M_2$, e per $M_3$ un tipo con $23$ atomi, come dice la formula, che per $k = 1, 2, 3$ dà $5$, $11$ e $23$.
:::

::: solution exr:stlc-creation
1. $M$ ha due redex, entrambi con una funzione di tipo $N$, quindi entrambi di grado $3$: $3_o(2_o\,x)$ al percorso `b` e $2_o\,x$ al percorso `ba`. La coppia è $(3, 2)$.
2. Quello più a sinistra è in `b`. Contraendolo si ottiene $\lambda x{:}o \to o.\lambda y{:}o.(2_o\,x)((2_o\,x)((2_o\,x)\,y))$, con tre copie del redex $2_o\,x$ di grado $3$. La coppia è $(3, 3)$.
3. Sia $R$ un redex di grado $d$, il grado massimo, che non contiene redex di grado $d$. Gli altri redex di grado $d$ stanno fuori da $R$ oppure contengono $R$, quindi ognuno ha un residuo di grado $d$. I residui dei redex interni a $R$ hanno grado minore di $d$ e per il @lem:stlc-created lo stesso vale per i redex creati. Quindi $n$ diminuisce di uno e il resto della dimostrazione del @thm:stlc-weak-normalization non cambia. Un redex interno a $R = (\lambda x.P) Q$ inizia a destra del primo simbolo di $R$. Perciò se $R$ è il redex di grado $d$ che inizia più a destra, nessun redex di grado $d$ è interno a esso.
:::

::: solution exr:stlc-products
1. Ogni nuova forma è la conclusione di una regola, quindi la generazione si estende: da $\Gamma \vdash \operatorname{fst} \langle M, N \rangle : A$ si ottiene $\Gamma \vdash \langle M, N \rangle : A \times B$ e poi $\Gamma \vdash M : A$, che è il nuovo caso della conservazione del tipo. Il caso di $\operatorname{snd}$ è identico, e un passo all'interno di una coppia o di una proiezione usa l'ipotesi induttiva.
2. CR1: una riduzione infinita di $M$ darebbe una di $\operatorname{fst} M \in \mathrm{Red}_A \subseteq \mathrm{SN}$. CR2: se $M \to M'$, allora $\operatorname{fst} M \to \operatorname{fst} M'$, e si applica CR2 per $A$. CR3: se $M$ è neutro, non è una coppia, quindi i ridotti in un passo di $\operatorname{fst} M$ sono i termini $\operatorname{fst} M'$ con $M \to M'$; essi stanno in $\mathrm{Red}_A$, e CR3 per $A$ dà $\operatorname{fst} M \in \mathrm{Red}_A$. Lo stesso vale per $\operatorname{snd}$. Le vecchie dimostrazioni restano valide, poiché l'applicazione di un termine che non è né un'astrazione né una coppia non è un redex alla radice.
3. Si dimostra $\operatorname{fst} \langle M, N \rangle \in \mathrm{Red}_A$ per CR3 e induzione su $\nu(M) + \nu(N)$: i suoi ridotti in un passo sono $M$ e i termini $\operatorname{fst} \langle M', N \rangle$ e $\operatorname{fst} \langle M, N' \rangle$. Lo stesso funziona per $\operatorname{snd}$. Questo dà il caso ${\times}\mathrm{I}$ del @thm:stlc-tait, la definizione di $\mathrm{Red}_{A \times B}$ dà i casi ${\times}\mathrm{E}_1$ e ${\times}\mathrm{E}_2$, e il @thm:stlc-strong-normalization segue come prima.
:::

::: solution exr:stlc-extended
Omettendo i tipi, $\mathit{add}\,\overline{m}\,\overline{n} \twoheadrightarrow_\beta \lambda f.\lambda x.f^m(f^n x) = \overline{m + n}$ e $\mathit{mul}\,\overline{m}\,\overline{n} \twoheadrightarrow_\beta \lambda f.\lambda x.(\lambda x.f^n x)^m x \twoheadrightarrow_\beta \overline{m n}$. Il termine $\mathit{zero}\,\overline{n}$ è $\overline{1}$ per $n = 0$ e $\overline{0}$ negli altri casi, e $\mathit{nz}\,\overline{n}$ il contrario (@chk:stlc-expressive).

Scrivi $\lambda \vec{n}$ per $\lambda n_1{:}N \cdots \lambda n_k{:}N$. Per induzione sulle regole, ogni polinomio esteso $f$ ha un termine $F$ che lo definisce. Le costanti sono $\lambda \vec{n}.\overline{0}$ e $\lambda \vec{n}.\overline{1}$, e le proiezioni sono $\lambda \vec{n}.n_i$. Se $F$ e $G$ definiscono $f$ e $g$, allora $\lambda \vec{n}.\mathit{add}\,(F \vec{n})\,(G \vec{n})$ definisce $f + g$, poiché $=_\beta$ è una congruenza, e $\mathit{mul}$ dà $f \cdot g$ nello stesso modo. Per la regola 3, $\operatorname{ifzero}(f, g, h) = \mathit{zero}(f) \cdot g + \mathit{nz}(f) \cdot h$, e il termine $\lambda \vec{n}.\mathit{add}\,(\mathit{mul}\,(\mathit{zero}\,(F \vec{n}))\,(G \vec{n}))\,(\mathit{mul}\,(\mathit{nz}\,(F \vec{n}))\,(H \vec{n}))$ lo definisce. Ognuno di questi termini ha tipo $N \to \cdots \to N \to N$.
:::

::: solution exr:stlc-tait1967
CR1, CR2 e CR3 valgono per $\mathbb{N}$ come per un atomo, e per le frecce come prima, poiché i nuovi termini neutri non sono astrazioni: un termine neutro $M$ applicato a $N$ non produce un redex alla radice. I termini $0$ e $S\,n$ per $n \in \mathrm{SN}$ appartengono a $\mathrm{SN} = \mathrm{Red}_{\mathbb{N}}$.

Un termine $n \in \mathrm{SN}$ ha solo un numero finito di ridotti, poiché ogni termine ha solo un numero finito di ridotti in un passo e l'albero delle riduzioni da $n$ non ha cammini infiniti, quindi per il lemma di König l'albero è finito. Per tali $n$ di tipo $\mathbb{N}$, sia $\ell(n)$ il più grande numero di $S$ in testa a un ridotto di $n$. Se $n \to n'$, allora $\ell(n') \le \ell(n)$, poiché i ridotti di $n'$ sono ridotti di $n$. Se $n = S\,m$, allora $\ell(m) < \ell(n)$, poiché $m \to^* m'$ dà $S\,m \to^* S\,m'$. Questo non richiede confluenza. Si dimostra che $R_A\,a\,g\,n \in \mathrm{Red}_A$ per induzione sulla coppia $(\ell(n), \nu(a) + \nu(g) + \nu(n))$ nell'ordine lessicografico. Il termine è neutro, quindi per CR3 basta mostrare che i suoi ridotti in un passo stanno in $\mathrm{Red}_A$. Un passo interno a $a$, $g$ o $n$ lascia riducibili i tre termini per CR2, non aumenta $\ell(n)$ e abbassa la somma, quindi l'ipotesi si applica. Se $n = 0$, il passo alla radice dà $a \in \mathrm{Red}_A$. Se $n = S\,m$, il passo alla radice dà $g\,m\,(R_A\,a\,g\,m)$. Qui $m \in \mathrm{SN}$ e $\ell(m) < \ell(n)$, quindi l'ipotesi dà $R_A\,a\,g\,m \in \mathrm{Red}_A$; poi $g\,m \in \mathrm{Red}_{A \to A}$ e $g\,m\,(R_A\,a\,g\,m) \in \mathrm{Red}_A$. La prima componente è necessaria qui: $\nu(m) = \nu(S\,m)$, quindi la somma non diminuisce passando da $R_A\,a\,g\,(S\,m)$ a $R_A\,a\,g\,m$.

La dimostrazione del @thm:stlc-tait aggiunge allora altri tre casi: $0$, $S\,n$ e $R_A\,a\,g\,n$, ciascuno ottenuto dall'ipotesi induttiva e dai fatti precedenti, e il @thm:stlc-strong-normalization segue come prima. L'esposizione di Girard dimostra la normalizzazione forte del sistema T in questa forma [@girard1989, Capitolo 7].
:::

::: solution exr:stlc-milner
1. Con $\Gamma = i : \forall \alpha.\alpha \to \alpha$, var assegna a $i$ le due istanze $(\alpha \to \alpha) \to \alpha \to \alpha$ e $\alpha \to \alpha$, e ${\to}\mathrm{E}$ dà $\Gamma \vdash i\,i : \alpha \to \alpha$. Poiché $\vdash \lambda x.x : \alpha \to \alpha$ e $\alpha$ non è libera nel contesto vuoto, la regola let dà $\vdash \operatorname{let} i = \lambda x.x \operatorname{in} i\,i : \alpha \to \alpha$.
2. Sia $A$ il tipo principale di $N$ e $\sigma = \forall \vec{\alpha}.A$. Se il termine let ha tipo $B$, ogni uso di var per $x$ dà un'istanza di un tipo di $N$, quindi un tipo di $N$. Mettendo a ogni posto la derivazione corrispondente di $N$ si ottiene $\vdash M[x := N] : B$. Viceversa, se $\vdash N : A'$ e $\vdash M[x := N] : B$, ogni copia di $N$ ha un tipo che è un'istanza di $A$, e sostituendo le copie con $x$, come nella parte 3 dell'@exr:stlc-expansion, si ottiene $x : \sigma \vdash M : B$. Allora la regola let dà il giudizio. L'ipotesi $\vdash N : A'$ è necessaria quando $x$ non compare in $M$.
3. Per una variabile, W prende una nuova istanza del suo schema. Per $\lambda x$ e per un'applicazione funziona come l'@alg:stlc-infer, ma unifica subito. Per $\operatorname{let} x = N \operatorname{in} M$ trova una sostituzione $s_1$ e un tipo $A$ per $N$, generalizza le variabili di $A$ che non sono libere in $s_1(\Gamma)$, e continua con $M$ in $s_1(\Gamma), x : \forall \vec{\alpha}.A$.
:::
