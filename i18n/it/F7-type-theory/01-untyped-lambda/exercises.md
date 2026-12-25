---
title: Esercizi
source: content/F7-type-theory/01-untyped-lambda/exercises.md
source_hash: "11e66156"
translator: agent
reviewed_by: ""
---

::: exercise exr:ulc-free-variables {level=1}
Per ciascun termine, disegna il suo albero, collega ogni occorrenza legata alla sua $\lambda$ come nella @fig:ulc-tree, e trova le sue variabili libere e la sua dimensione. Quali termini sono chiusi?

1. $\lambda x.x y(\lambda y.y x)$
2. $(\lambda x.x x)(\lambda y.y z)x$
3. $x(\lambda x.\lambda y.x z)y$
4. $\lambda x.\lambda y.y(\lambda z.z x)$
:::

::: exercise exr:ulc-reduce-k {level=1}
Riduci $(\lambda x.\lambda y.x)a b$ e $(\lambda x.\lambda y.y)a b$ a forma normale, un passo β alla volta. Poi riduci $S K K a$ in ordine normale, con $S$ e $K$ come nella @sec:ulc-beta-eta, e di' come quale funzione si comporta il termine $S K K$.
:::

::: exercise exr:ulc-indices {level=1}
1. Traduci $\lambda x.\lambda y.x(\lambda z.z y)$, $\lambda x.(\lambda y.y x)(\lambda z.x z)$ e $Y = \lambda f.(\lambda x.f(x x))(\lambda x.f(x x))$ in indici di de Bruijn.
2. Traduci $\lambda.\lambda.0\,(\lambda.2\,1\,0)$ e $(\lambda.0\,0)(\lambda.\lambda.1)$ in termini con nomi.
:::

::: exercise exr:ulc-alpha {level=1}
Decidi quali coppie sono α-equivalenti, prima con la @def:ulc-alpha e poi con la traduzione della @def:ulc-de-bruijn.

1. $\lambda x.\lambda y.x y(\lambda z.z)$ e $\lambda y.\lambda x.y x(\lambda x.x)$
2. $\lambda x.\lambda y.x y z$ e $\lambda z.\lambda y.z y x$
3. $\lambda x.x(\lambda x.x)$ e $\lambda y.y(\lambda x.y)$
4. $\lambda x.\lambda x.x$ e $\lambda y.\lambda x.x$
:::

::: exercise exr:ulc-rename {level=2}
Calcola ciascuna sostituzione con la @def:ulc-substitution, e indica il punto della definizione che si applica a ogni $\lambda$.

1. $(\lambda y.x y)[x := y z]$
2. $(\lambda x.\lambda y.x y z)[z := x y]$
3. $(\lambda y.y(\lambda x.x y))[x := y]$
:::

::: exercise exr:ulc-develop {level=2}
1. Dimostra che $M \Rightarrow M^*$ per ogni termine $M$.
2. Calcola $M^*$ per $M = \Omega$, per $M = (\lambda x.(\lambda y.y x)z)w$, e per $M = (\lambda x.x x x)(\lambda x.x x x)$.
3. Sia $M = (\lambda x.x x)(\lambda y.(\lambda z.z)y)$. Dimostra che $M^*$ non è in forma normale, e che $M^{**}$ è la forma normale di $M$.
:::

::: exercise exr:ulc-weak-not-strong {level=2}
1. Dai un termine chiuso che è debolmente normalizzante ma non fortemente normalizzante.
2. Dimostra che ogni sottotermine di un termine fortemente normalizzante è fortemente normalizzante.
3. Dimostra che la parte 2 non vale per i termini debolmente normalizzanti.
4. Dai termini fortemente normalizzanti $M$ e $N$ tali che $M N$ non sia debolmente normalizzante.
:::

::: exercise exr:ulc-eta {level=2}
Dimostra la prima affermazione della @prop:ulc-eta-confluent: se $M \to_\eta N_1$ e $M \to_\eta N_2$, allora $N_1 = N_2$, oppure esiste un $P$ con $N_1 \to_\eta P$ e $N_2 \to_\eta P$. Prima mostra che un passo η non cambia l'insieme delle variabili libere.
:::

::: exercise exr:ulc-substitution-lemma-fails {level=2}
Mostra con un esempio che il @thm:ulc-substitution-lemma è falso senza la condizione $x \notin \operatorname{FV}(L)$, e trova il caso della dimostrazione che usa la condizione.
:::

::: exercise exr:ulc-twenty {level=2 compute=true}
Riduci a mano le righe 5, 13 e 19 della tabella della @sec:ulc-strategies, in ordine normale e in ordine applicativo, e verifica il numero di passi nella tabella. Poi verifica le tue riduzioni con il comando `ulc` del pacchetto, che stampa la traccia in ordine normale, e con l'opzione `-a` la traccia in ordine applicativo.
:::

::: exercise exr:ulc-lean-shift {level=2 lean=true}
Definisci in Lean i termini con indici e senza variabili con nome come un tipo induttivo `Tm` con i costruttori `var`, `lam` e `app`, e lo spostamento $\mathrm{shift}^1_c$ della @def:ulc-shift come funzione `Tm.shift (c : Nat) : Tm → Tm`. Verifica $\mathrm{shift}^1_0(M) = 1\,(\lambda.0\,2)$ per $M = 0\,(\lambda.0\,1)$ con `rfl`. Poi definisci la dimensione di un termine e dimostra che uno spostamento non la cambia.
:::

::: lean exr:ulc-lean-shift
:::

::: exercise exr:ulc-substitution-alpha {level=3}
Dimostra i due fatti all'inizio della dimostrazione del @thm:ulc-substitution-lemma.

1. Se $x \notin \operatorname{FV}(M)$, allora $M[x := N] = M$, come alberi.
2. Se $M =_\alpha M'$, allora $M[x := N] =_\alpha M'[x := N]$.

Dimostra anche che $\operatorname{FV}(M[x := N]) = (\operatorname{FV}(M) \setminus \{ x \}) \cup \operatorname{FV}(N)$ quando $x \in \operatorname{FV}(M)$.
:::

::: exercise exr:ulc-de-bruijn-proof {level=3}
Dimostra la parte 2 del @thm:ulc-de-bruijn. Scegli le variabili legate di $M$ diverse da $x$ e dalle variabili libere di $N$. Poi dimostra, per induzione su $M$, un enunciato per tutte le liste $\Gamma$ di nomi di variabili legate di $M$, di lunghezza $k$: $\ulcorner M[x := N] \urcorner_\Gamma = \ulcorner M \urcorner_{x, \Gamma}[k := \ulcorner N \urcorner]$.
:::

::: exercise exr:ulc-triangle-proof {level=3}
Dimostra la parte 3 del @lem:ulc-parallel: se $M \Rightarrow M'$ e $N \Rightarrow N'$, allora $M[x := N] \Rightarrow M'[x := N']$. Prima mostra che $M \Rightarrow M'$ implica $\operatorname{FV}(M') \subseteq \operatorname{FV}(M)$.
:::

::: exercise exr:ulc-church-rosser-proof {level=3}
Scrivi $M \downarrow N$ quando $M$ e $N$ hanno un ridotto comune. Dimostra che $\downarrow$ è una relazione di equivalenza, e che contiene $\to_\beta$. Concludi la parte 1 della @prop:ulc-unique-normal-form. Poi dimostra che se $M =_\beta N$ e $N$ è in forma normale, allora $M \twoheadrightarrow_\beta N$.
:::

::: exercise exr:ulc-nu {level=3}
1. Un albero in cui ogni nodo ha un numero finito di figli e che non ha cammini infiniti dalla radice è finito. Dimostra questo fatto.
2. Concludi che $\nu(M)$ esiste per ogni $M \in \mathrm{SN}$, e che $\nu(M) > \nu(N)$ quando $M \to_\beta N$.
3. Mostra dalla @fig:ulc-opening che $\nu((\lambda x.x x)((\lambda y.y)z)) = 3$.
:::

::: exercise exr:ulc-church1941 {level=4 source=church1941}
Nel λI-calcolo, $\lambda x.M$ è un termine solo quando $x \in \operatorname{FV}(M)$. Il calcolo di Church degli anni '30 aveva questa restrizione, e il suo libro tratta la λI-calcolo accanto al calcolo completo [@church1941].

1. Mostra che $K$ non è un termine λI, che $I$ e $\Omega$ lo sono, e che $(\lambda x.y)\,\Omega$ non lo è.
2. Mostra che un passo β trasforma un termine λI in un termine λI, e non cambia il suo insieme di variabili libere.
3. Mostra che nella λI-calcolo un passo β non cancella mai un sottotermine che ha un passo: se $(\lambda x.M) N$ è un termine λI e $N$ ha una riduzione infinita, allora anche $M[x := N]$ ne ha una.
4. Il termine della parte 2 della @prop:ulc-omega e il termine della riga 6 della tabella della @sec:ulc-strategies sono debolmente normalizzanti e non fortemente normalizzanti. Spiega, con la parte 3, perché ciascuno di essi richiede una $\lambda$ che non è ammessa nella λI-calcolo.
:::

::: exercise exr:ulc-takahashi {level=4 source=takahashi1995}
Il metodo di Takahashi funziona per altri sistemi di regole. I termini della logica combinatoria sono costruiti a partire da variabili e le due costanti $\mathsf{K}$ e $\mathsf{S}$ mediante applicazione, con i passi $\mathsf{K} P Q \to P$ e $\mathsf{S} P Q R \to P R(Q R)$ ovunque in un termine. Definisci la riduzione parallela e lo sviluppo completo per questi termini, dimostra la proprietà del triangolo, e concludi che i passi sono confluenti.
:::
