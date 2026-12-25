---
title: Esercizi
source: content/F7-type-theory/02-simple-types/exercises.md
source_hash: "177f9e92"
translator: agent
reviewed_by: ""
---

::: exercise exr:stlc-first-types {level=1}
Deriva ciascun giudizio con le regole della @def:stlc-typing, oppure individua la regola che non funziona.

1. $\vdash \lambda x{:}o \to o.\lambda y{:}o.x y : (o \to o) \to o \to o$
2. $\vdash \lambda x{:}o.\lambda f{:}o \to o \to o.f x x : o \to (o \to o \to o) \to o$
3. $\vdash \lambda g{:}(o \to o) \to o.g(\lambda z{:}o.z) : ((o \to o) \to o) \to o$
4. $\vdash \lambda x{:}o \to o.x x : (o \to o) \to o$
:::

::: exercise exr:stlc-typable {level=1}
Decidi quali di questi termini puri hanno un tipo nello stile di Curry. Dai il tipo principale di ciascuno che ha un tipo, con l'@alg:stlc-infer, e spiega perché gli altri non ne hanno nessuno.

1. $\lambda x.\lambda y.y x$
2. $\lambda x.x(\lambda y.y)$
3. $\lambda x.\lambda y.x y y$
4. $(\lambda x.\lambda y.y)(\lambda z.z z)$
5. $\lambda f.\lambda x.x$
:::

::: exercise exr:stlc-twice {level=1}
Sia $\mathit{twice} = \lambda f.\lambda x.f(f x)$, il numerale non tipato $\overline{2}$.

1. Trova i tipi principali di $\overline{0} = \lambda f.\lambda x.x$, $\overline{1} = \lambda f.\lambda x.f x$, $\overline{2}$ e $\overline{3}$. Perché il tipo principale di $\overline{1}$ è più generale del tipo principale di $\overline{2}$?
2. Dimostra che $\mathit{twice}\,\mathit{twice}$ ha un tipo nello stile di Curry, e dai i tipi delle due copie di $\mathit{twice}$ in una derivazione del suo tipo principale.
:::

::: exercise exr:stlc-church-s {level=2}
Dai le versioni nello stile di Church $S_{A,B,C}$ di $S = \lambda x.\lambda y.\lambda z.x z(y z)$ e $K_{A,B}$ di $K = \lambda x.\lambda y.x$, con i tipi $A$, $B$ e $C$ sulle variabili legate, e dai i loro tipi. Scegli poi i tipi delle tre parti di $S K K$ in modo che il termine nello stile di Church abbia tipo $A \to A$. Verifica la risposta per $A = o$ con il comando `stlc` del pacchetto.
:::

::: exercise exr:stlc-expansion {level=2}
1. Dimostra che $(\lambda x.\lambda y.y)(\lambda z.z z) \to_\beta \lambda y.y$, dove il ridotto ha un tipo e il termine non ne ha nessuno.
2. Fai lo stesso per $(\lambda i.i\,i)(\lambda x.x) \to_\beta (\lambda x.x)(\lambda x.x)$, dove la variabile del redex compare nel suo corpo.
3. Nello stile di Church, sia $\Gamma \vdash Q : A$, con $x \notin \operatorname{dom}(\Gamma)$ e nessuna variabile legata di $P$ libera in $Q$. Dimostra che se $\Gamma \vdash P[x := Q] : B$, allora $\Gamma, x : A \vdash P : B$, e quindi $\Gamma \vdash (\lambda x{:}A.P) Q : B$. Quale proposizione della @sec:stlc-properties si usa nel caso $P = x$?
:::

::: exercise exr:stlc-skk {level=2}
Sia $M = S K K$, con $S$ e $K$ come nell'@exr:stlc-church-s, scritto come termine puro. Scrivi il tipo $\tau(M)$ e le cinque equazioni di $E(M)$, numerando le variabili di tipo come nell'esempio di $S$ nella @sec:stlc-inference, e risolvile con l'@alg:stlc-infer. Controlla i passi con `go run ./F7/stlc/cmd/stlc -infer`, che li stampa.
:::

::: exercise exr:stlc-weak-trace {level=2}
Esegui a mano l'@alg:stlc-normalize sul termine
$$ (\lambda x{:}o \to o.\lambda y{:}o.x(x y))((\lambda z{:}o \to o.z)(\lambda w{:}o.w)). $$
Dai il grado di ogni redex, la coppia $(d, n)$ a ogni passo e la forma normale. Che cosa succede alla coppia se si contrae prima il redex alla radice?
:::

::: exercise exr:stlc-closed-normal {level=2}
Usa il metodo della dimostrazione del @lem:stlc-closed-normal per elencare i termini chiusi in forma normale nello stile di Church di ciascun tipo.

1. $o \to o \to o$
2. $(o \to o) \to o$
3. $o \to (o \to o) \to o$
:::

::: exercise exr:stlc-infer-combinators {level=2 compute=true}
Trova a mano i tipi principali di $S K$, $K I$, $C = \lambda x.\lambda y.\lambda z.x z y$, $B = \lambda x.\lambda y.\lambda z.x(y z)$ e $\lambda x.\lambda y.x(\lambda z.y)$, con $I = \lambda x.x$, per $C$ e $B$, e con `go run ./F7/stlc/cmd/stlc -infer` per tutti e cinque. Quali dei cinque tipi sono istanze l'uno dell'altro?
:::

::: exercise exr:stlc-tower-count {level=2 compute=true}
Esegui la strategia dell'@alg:stlc-normalize con il comando `stlc -weak` sui termini $2_{o \to o}\,3_o$, $3_{o \to o}\,2_o$ e $3_{o \to o}\,3_o$, dove $3_A = \lambda f{:}A \to A.\lambda x{:}A.f(f(f x))$. Per ciascun termine, dai il numero di passi, le coppie dei primi quattro passi e il numerale che è la forma normale. Controlla i numerali con la regola per cui $\overline{m}\,\overline{n}$ si riduce a $\overline{n^m}$.
:::

::: exercise exr:stlc-lean-numerals {level=2 lean=true}
In Lean, definisci `Num (α : Type) := (α → α) → α → α`, i numerali `two` e `four` con un tipo implicito, e una funzione `num : Nat → Num α` che dà il numerale di ogni numero naturale. Dimostra `two (α := Nat → Nat) two = (four : Num Nat)` con `rfl`. Definisci `pow (m : Num (α → α)) (n : Num α) : Num α := m n` e verifica due suoi valori con `rfl`. Poi prova `two (α := Nat) two` e spiega l'errore con la @sec:stlc-weak.
:::

::: lean exr:stlc-lean-numerals
:::

::: exercise exr:stlc-strengthening {level=3}
Dimostra la parte 3 della @prop:stlc-weakening: se $\Gamma \vdash M : A$ e $\Gamma'$ è la parte di $\Gamma$ con le variabili in $\operatorname{FV}(M)$, allora $\Gamma' \vdash M : A$.
:::

::: exercise exr:stlc-unify-size {level=3}
Sia $D = \lambda y.\lambda f.f y y$, e sia $M_k = \lambda x.D(D(\cdots(D x)\cdots))$ con $k$ copie di $D$.

1. Dimostra che $D$ ha tipo principale $\alpha \to (\alpha \to \alpha \to \beta) \to \beta$, e che la dimensione di $M_k$ è $8k + 2$.
2. Dimostra che il tipo principale di $M_k$ ha $3 \cdot 2^k - 1$ occorrenze di variabili di tipo. Quindi il tipo principale, scritto come albero, può essere esponenzialmente più grande del termine.
3. Controlla i tipi di $M_1$, $M_2$ e $M_3$ con `stlc -infer`.
:::

::: exercise exr:stlc-creation {level=3}
Sia $M = \lambda x{:}o \to o.3_o(2_o\,x)$, con $3_o$ come nell'@exr:stlc-tower-count.

1. Trova i redex di $M$ e i loro gradi, e la coppia $(d, n)$.
2. Contrai il redex più a sinistra di grado $d$, e mostra che il nuovo termine ha coppia $(d, n + 1)$.
3. Dimostra che la dimostrazione del @thm:stlc-weak-normalization funziona per ogni strategia che contrae un redex di grado massimo che non ha al suo interno redex di quel grado. Poi dimostra che il redex di grado massimo che inizia più a destra è un tale redex.
:::

::: exercise exr:stlc-products {level=3}
Aggiungi al calcolo con solo la freccia i tipi prodotto $A \times B$, le coppie e le proiezioni della @sec:stlc-rules, con i passi $\operatorname{fst} \langle M, N \rangle \to M$ e $\operatorname{snd} \langle M, N \rangle \to N$ accanto a β.

1. Estendi la @prop:stlc-generation e il @thm:stlc-subject-reduction ai nuovi termini.
2. Chiama neutro un termine che non è né un'astrazione né una coppia, e sia $\mathrm{Red}_{A \times B}$ l'insieme dei termini $M$ tali che $\operatorname{fst} M \in \mathrm{Red}_A$ e $\operatorname{snd} M \in \mathrm{Red}_B$. Dimostra CR1, CR2 e CR3 per $A \times B$.
3. Dimostra che $\langle M, N \rangle \in \mathrm{Red}_{A \times B}$ quando $M \in \mathrm{Red}_A$ e $N \in \mathrm{Red}_B$, ed estendi il @thm:stlc-tait e il @thm:stlc-strong-normalization.
:::

::: exercise exr:stlc-extended {level=3}
Dimostra una direzione del @thm:stlc-schwichtenberg: ogni polinomio esteso è definibile in $N$. Usa i termini $\mathit{add}$, $\mathit{mul}$ e $\mathit{zero}$ della @sec:stlc-expressive e il termine $\mathit{nz} = \lambda n{:}N.\lambda f{:}o \to o.\lambda x{:}o.n\,(\lambda y{:}o.f x)\,x$ del @chk:stlc-expressive, e scrivi $\operatorname{ifzero}(f, g, h)$ con somme e prodotti.
:::

::: exercise exr:stlc-tait1967 {level=4 source=tait1967}
Il sistema T di Gödel è il calcolo della @sec:stlc-expressive con tipo base $\mathbb{N}$, le costanti $0$, $S$ e $R_A$, e i due passi di $R_A$ accanto a β. Dimostra che ogni termine tipato del sistema T è fortemente normalizzante. Scrivi sempre $S$ e $R_A$ con tutti i loro argomenti, come $S\,n$ e $R_A\,a\,g\,n$. Prendi $\mathrm{Red}_{\mathbb{N}} = \mathrm{SN}$, chiama neutro un termine che non è un'astrazione, non è $0$ e non è della forma $S\,n$, e mostra che $R_A\,a\,g\,n \in \mathrm{Red}_A$ per ogni $a \in \mathrm{Red}_A$, $g \in \mathrm{Red}_{\mathbb{N} \to A \to A}$ e $n \in \mathrm{SN}$. Usa un'induzione su $\nu(a) + \nu(g) + \nu(n)$ dentro un'induzione sul numero di simboli $S$ nella forma normale di $n$, e indica dove serve la seconda induzione.
:::

::: exercise exr:stlc-milner {level=4 source=milner1978}
Estendi i termini puri con $\operatorname{let} x = N \operatorname{in} M$, che si riduce a $M[x := N]$. Uno schema di tipo è $\forall \alpha_1 \dots \alpha_n.A$, un contesto assegna a ogni variabile uno schema di tipo, e le regole sono var, che assegna a $x$ qualsiasi istanza del suo schema, ${\to}\mathrm{I}$ e ${\to}\mathrm{E}$ per i tipi, e
$$ \dfrac{\Gamma \vdash N : A \quad \Gamma, x : \forall \vec{\alpha}.A \vdash M : B}{\Gamma \vdash \operatorname{let} x = N \operatorname{in} M : B}\ \mathrm{let}, $$
dove $\vec{\alpha}$ sono le variabili di tipo di $A$ che non sono libere in $\Gamma$.

1. Deriva $\vdash \operatorname{let} i = \lambda x.x \operatorname{in} i\,i : \alpha \to \alpha$.
2. Dimostra che per $N$ chiuso, $\vdash \operatorname{let} x = N \operatorname{in} M : B$ vale esattamente quando $N$ ha un tipo e $\vdash M[x := N] : B$ vale, per $M$ senza $\operatorname{let}$.
3. Estendi l'@alg:stlc-infer a $\operatorname{let}$: inferisci prima il tipo principale di $N$, rendi generali le sue variabili libere e assegna a ogni occorrenza di $x$ in $M$ una nuova istanza. Questo è l'algoritmo W di Milner.
:::
