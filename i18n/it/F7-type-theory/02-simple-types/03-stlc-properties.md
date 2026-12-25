---
title: Proprietà fondamentali
source: content/F7-type-theory/02-simple-types/03-stlc-properties.md
source_hash: "b25f1eee"
translator: agent
reviewed_by: ""
---

Questa sezione dimostra i fatti sulla tipizzazione che ogni dimostrazione successiva utilizza. Un contesto può crescere, una tipizzazione può essere scomposta regola per regola, un termine tipato può essere sostituito a una variabile del suo tipo e un passo β conserva il tipo. Quest'ultima proprietà è la **conservazione del tipo** (*subject reduction*). L'inverso non vale, e la sezione si chiude con un termine che lo mostra.

Gli enunciati sono dati nello stile di Curry, per λ-termini puri. Le dimostrazioni funzionano nello stile di Church senza nessuna modifica, poiché le regole hanno la stessa forma in entrambi gli stili (@sec:stlc-rules), e ogni dimostrazione esamina le regole una alla volta. Dove i due stili differiscono, l'enunciato lo precisa.

## Indebolimento e generazione

Scriviamo $\Gamma \subseteq \Delta$ quando ogni voce $x : A$ di $\Gamma$ è una voce di $\Delta$. Allora $\Delta$ può avere più voci di $\Gamma$, e in un ordine diverso.

::: proposition prop:stlc-weakening (Variabili libere e indebolimento)
Sia $\Gamma \vdash M : A$.

1. Ogni variabile libera di $M$ appartiene a $\operatorname{dom}(\Gamma)$.
2. Se $\Gamma \subseteq \Delta$, allora $\Delta \vdash M : A$.
3. Se $\Gamma'$ è la parte di $\Gamma$ formata dalle variabili in $\operatorname{FV}(M)$, allora $\Gamma' \vdash M : A$.
:::

::: proof
I punti 1 e 2 si dimostrano per induzione sull'altezza della derivazione di $\Gamma \vdash M : A$, per tutti i $\Delta$ contemporaneamente. Se l'ultima regola è var, allora $M = x$ con $x : A$ in $\Gamma$, quindi $x \in \operatorname{dom}(\Gamma)$, e $x : A$ è in $\Delta$, quindi var dà $\Delta \vdash x : A$. Se l'ultima regola è ${\to}\mathrm{E}$, entrambi i punti seguono dall'ipotesi induttiva sulle due premesse, poiché $\operatorname{FV}(P Q) = \operatorname{FV}(P) \cup \operatorname{FV}(Q)$.

Se l'ultima regola è ${\to}\mathrm{I}$, allora $M = \lambda x.P$, $A = B \to C$ e $\Gamma, x : B \vdash P : C$. Per il punto 1, l'ipotesi induttiva dà $\operatorname{FV}(P) \subseteq \operatorname{dom}(\Gamma) \cup \{ x \}$, e $\operatorname{FV}(\lambda x.P) = \operatorname{FV}(P) \setminus \{ x \}$. Per il punto 2, la variabile $x$ potrebbe stare in $\operatorname{dom}(\Delta)$. Rinominiamola prima: scegliamo $x'$ che non compaia in $\Delta$ né in nessun punto della derivazione. Sostituendo $x$ con $x'$ ovunque nella derivazione di $\Gamma, x : B \vdash P : C$ si ottiene una derivazione di $\Gamma, x' : B \vdash P[x := x'] : C$ della stessa altezza, poiché ogni regola resta una regola. L'induzione è sull'altezza, quindi l'ipotesi si applica a questa derivazione, con $\Gamma, x' : B \subseteq \Delta, x' : B$, e dà $\Delta, x' : B \vdash P[x := x'] : C$. Allora ${\to}\mathrm{I}$ dà $\Delta \vdash \lambda x'.P[x := x'] : B \to C$, e $\lambda x'.P[x := x'] =_\alpha \lambda x.P$. Il punto 3 è l'@exr:stlc-strengthening.
:::

::: lean prop:stlc-weakening
:::

Il punto 2 con $\Delta$ un riordinamento di $\Gamma$ mostra che l'ordine di un contesto non conta. Il punto 3 mostra che un termine tipato e chiuso ha un tipo nel contesto vuoto.

::: proposition prop:stlc-generation (Lemma di generazione)
1. Se $\Gamma \vdash x : A$, allora $x : A$ è in $\Gamma$.
2. Se $\Gamma \vdash M N : B$, allora esiste un tipo $A$ tale che $\Gamma \vdash M : A \to B$ e $\Gamma \vdash N : A$.
3. Se $\Gamma \vdash \lambda x.M : C$ e $x \notin \operatorname{dom}(\Gamma)$, allora $C = A \to B$ per opportuni $A$ e $B$ con $\Gamma, x : A \vdash M : B$. Nello stile di Church, con il termine $\lambda x{:}A.M$, il tipo $A$ è quello scritto sulla $\lambda$.
4. Ogni sottotermine di un termine tipato è tipato.
:::

::: proof
Ogni forma di termine è la conclusione di una sola regola. Quindi l'ultima regola di una derivazione di $\Gamma \vdash M : A$ è var se $M$ è una variabile, ${\to}\mathrm{E}$ se $M$ è un'applicazione e ${\to}\mathrm{I}$ se $M$ è un'astrazione. I punti 1 e 2 sono le premesse di var e ${\to}\mathrm{E}$. Per il punto 3 l'ultima regola è ${\to}\mathrm{I}$, con premessa $\Gamma, x' : A \vdash M' : B$ per un certo $\lambda x'.M' =_\alpha \lambda x.M$; rinominando $x'$ in $x$ in questa derivazione, come nella dimostrazione della @prop:stlc-weakening, si ottiene $\Gamma, x : A \vdash M : B$. Il punto 4 segue dai punti 2 e 3 per induzione sul termine: le parti di un'applicazione hanno tipi in $\Gamma$, e il corpo di un'astrazione ha un tipo in $\Gamma, x : A$.
:::

::: lean prop:stlc-generation
:::

Il lemma di generazione è usato in ogni dimostrazione seguente, per passare da un giudizio su un termine a giudizi sulle sue parti. È il motivo per cui ogni dimostrazione per induzione sulle derivazioni può anche leggersi come una dimostrazione per induzione sui termini.

::: proposition prop:stlc-unique-type (Unicità dei tipi)
Nello stile di Church, se $\Gamma \vdash M : A$ e $\Gamma \vdash M : A'$, allora $A = A'$.
:::

::: proof
Per induzione su $M$. Se $M = x$, allora $x : A$ e $x : A'$ sono entrambi in $\Gamma$ per il punto 1 della @prop:stlc-generation, e $\Gamma$ ha una sola voce per $x$, quindi $A = A'$. Se $M = \lambda x{:}B.P$, allora $A = B \to C$ e $A' = B \to C'$ con $\Gamma, x : B \vdash P : C$ e $\Gamma, x : B \vdash P : C'$, per il punto 3; l'ipotesi induttiva dà $C = C'$. Se $M = P Q$, il punto 2 dà $\Gamma \vdash P : B \to A$ e $\Gamma \vdash P : B' \to A'$, e l'ipotesi induttiva per $P$ dà $B \to A = B' \to A'$, quindi $A = A'$.
:::

::: lean prop:stlc-unique-type
:::

Nello stile di Curry la proposizione non vale: $\vdash \lambda x.x : o \to o$ e $\vdash \lambda x.x : (o \to o) \to o \to o$. È nel caso dell'astrazione che la dimostrazione ha bisogno del tipo scritto sulla $\lambda$. Lean segue lo stile di Church, e il suo `#check` stampa l'unico tipo di un termine:

```lean
#check fun (x : Nat) => x
#check fun (f : Nat → Nat) (x : Nat) => f (f x)
```

Lean stampa `fun x => x : Nat → Nat` e `fun f x => f (f x) : (Nat → Nat) → Nat → Nat`.

::: proposition prop:stlc-no-omega (L'autoapplicazione non ha tipo)
Nessun termine tipato ha un sottotermine della forma $x x$, per una variabile $x$. Quindi i termini $\lambda x.x x$, $\Omega = (\lambda x.x x)(\lambda x.x x)$ e $Y = \lambda f.(\lambda x.f(x x))(\lambda x.f(x x))$ non hanno tipo, in nessun contesto.
:::

::: proof
Per il punto 4 della @prop:stlc-generation, basta mostrare che $x x$ non ha tipo. Se $\Gamma \vdash x x : B$, allora il punto 2 dà un tipo $A$ con $\Gamma \vdash x : A \to B$ e $\Gamma \vdash x : A$, e il punto 1 dà $x : A \to B$ e $x : A$ in $\Gamma$. Poiché $\Gamma$ ha una sola voce per $x$, $A = A \to B$. Ma il tipo $A \to B$, come albero, ha più nodi della sua parte $A$, quindi i due tipi non sono uguali.
:::

::: lean prop:stlc-no-omega
:::

## Sostituzione e conservazione del tipo

::: proposition prop:stlc-substitution (Lemma di sostituzione per la tipizzazione)
Se $\Gamma, x : A \vdash M : B$ e $\Gamma \vdash N : A$, allora $\Gamma \vdash M[x := N] : B$.
:::

::: proof
Per induzione su $M$, per tutti i $\Gamma$ e $B$ contemporaneamente. Siano $\Gamma, x : A \vdash M : B$ e $\Gamma \vdash N : A$.

Se $M = x$, allora $B = A$ per il punto 1 della @prop:stlc-generation, e $M[x := N] = N$ ha tipo $A$. Se $M = y$ con $y \ne x$, allora $y : B$ è in $\Gamma$, e $M[x := N] = y$ ha tipo $B$ in $\Gamma$ per var. Se $M = P Q$, allora il punto 2 dà $\Gamma, x : A \vdash P : C \to B$ e $\Gamma, x : A \vdash Q : C$ per un opportuno $C$, l'ipotesi induttiva dà $\Gamma \vdash P[x := N] : C \to B$ e $\Gamma \vdash Q[x := N] : C$, e ${\to}\mathrm{E}$ dà $\Gamma \vdash (P Q)[x := N] : B$.

Se $M = \lambda y.P$, rinominiamo $y$ in modo che $y \ne x$, $y \notin \operatorname{dom}(\Gamma)$ e $y \notin \operatorname{FV}(N)$. Allora $M[x := N] = \lambda y.P[x := N]$ per la @def:ulc-substitution. Il punto 3 dà $B = C \to D$ con $\Gamma, x : A, y : C \vdash P : D$, e per la @prop:stlc-weakening questo equivale a $\Gamma, y : C, x : A \vdash P : D$, con $\Gamma, y : C \vdash N : A$. L'ipotesi induttiva, con il contesto $\Gamma, y : C$, dà $\Gamma, y : C \vdash P[x := N] : D$, e ${\to}\mathrm{I}$ dà $\Gamma \vdash \lambda y.P[x := N] : C \to D$.
:::

::: lean prop:stlc-substitution
:::

Il lemma è la forma tipata di una regola logica: se $B$ segue da $\Gamma$ e $A$, e $A$ segue da $\Gamma$, allora $B$ segue da $\Gamma$. La dimostrazione di $A$ prende posto in ogni punto in cui la dimostrazione di $B$ usava l'ipotesi $A$. Questa è la lettura della sostituzione nel Capitolo 3.

::: theorem thm:stlc-subject-reduction (Conservazione del tipo)
Se $\Gamma \vdash M : A$ e $M \to_\beta N$, allora $\Gamma \vdash N : A$. Quindi se $\Gamma \vdash M : A$ e $M \twoheadrightarrow_\beta N$, allora $\Gamma \vdash N : A$.
:::

::: proof
Per induzione sulla definizione di $\to_\beta$ (@def:ulc-beta-eta), per tutti i $\Gamma$ e $A$ contemporaneamente. Il caso che contiene l'idea è il passo alla radice, $M = (\lambda x.P) Q \to_\beta P[x := Q] = N$, con $x \notin \operatorname{dom}(\Gamma)$ dopo una rinominazione. Il punto 2 della @prop:stlc-generation dà un tipo $B$ con $\Gamma \vdash \lambda x.P : B \to A$ e $\Gamma \vdash Q : B$. Il punto 3, applicato al primo giudizio, dà $\Gamma, x : B \vdash P : A$; il tipo $B$ di $x$ è lo stesso $B$, poiché $B \to A = B' \to A'$ impone $B = B'$. Ora la @prop:stlc-substitution dà $\Gamma \vdash P[x := Q] : A$.

Gli altri casi sono i passi interni a un termine. Se $M = P Q \to_\beta P' Q = N$ con $P \to_\beta P'$, allora il punto 2 dà $\Gamma \vdash P : B \to A$ e $\Gamma \vdash Q : B$; l'ipotesi induttiva dà $\Gamma \vdash P' : B \to A$, e ${\to}\mathrm{E}$ dà $\Gamma \vdash P' Q : A$. Un passo nell'argomento è analogo. Se $M = \lambda x.P \to_\beta \lambda x.P' = N$, allora il punto 3 dà $A = B \to C$ e $\Gamma, x : B \vdash P : C$, l'ipotesi induttiva dà $\Gamma, x : B \vdash P' : C$, e ${\to}\mathrm{I}$ dà $\Gamma \vdash \lambda x.P' : A$. La seconda frase segue per induzione sul numero di passi.
:::

::: lean thm:stlc-subject-reduction
:::

Quindi i passi β conservano i tipi. Questa è la proprietà per cui, in un linguaggio tipato, i programmi non vanno in errore durante l'esecuzione: il valore calcolato da un programma di tipo $A$ è a sua volta di tipo $A$. Nello stile di Curry un passo può ingrandire l'insieme dei tipi: $N$ conserva tutti i tipi di $M$ e può averne di più. `ExampleTypable` verifica il teorema su tutti i termini chiusi di dimensione al massimo $10$, dove la dimensione è il numero di nodi dell'albero, come nel Capitolo 1. Per ogni termine tipato $M$ e ogni suo ridotto in un passo $N$, calcola i tipi principali, definiti nella @sec:stlc-inference, e verifica che $N$ sia tipato e che ogni tipo di $M$ sia un tipo di $N$. La sua uscita inizia con la riga `10180 6376 5417 301`.

Ci sono $10180$ termini chiusi di dimensione al massimo $10$, e $6376$ di essi sono tipati. Hanno in tutto $5417$ ridotti in un passo, e il controllo non trova alcun fallimento. In $301$ coppie il ridotto ha strettamente più tipi del termine. Il primo di essi, nell'ordine di ricerca, è
$$ \lambda x.\lambda y.(\lambda z.y)(y x) \;:\; \alpha \to (\alpha \to \beta) \to \alpha \to \beta, \qquad \lambda x.\lambda y.y \;:\; \alpha \to \beta \to \beta. $$
Il termine a sinistra applica $y$ a $x$, quindi il tipo di $y$ deve avere il tipo di $x$ come argomento. Il passo elimina $y x$, e il ridotto non lega più i due tipi.

Il viceversa del teorema, la conservazione del tipo per espansione, non vale: un termine il cui ridotto è tipato non è necessariamente tipato. `ExampleTypable_expansion` cerca i termini chiusi per dimensione, e il primo termine senza tipo ma con un ridotto tipato è
$$ \lambda x.(\lambda y.x)(x x) \to_\beta \lambda x.x \;:\; \alpha \to \alpha. $$
Il membro a sinistra ha il sottotermine $x x$, quindi non ha tipo per la @prop:stlc-no-omega, ma il passo elimina $x x$. La funzione $\lambda y.x$ ignora il suo argomento, e l'argomento è proprio la parte che non ha tipo. Quindi l'insieme dei termini tipati è chiuso per riduzione ma non per espansione. Il calcolo tipato ha anche meno equazioni di quello non tipato: $(\lambda y.x)(x x) =_\beta x$ vale tra termini non tipati, ma solo uno dei due membri è un termine tipato.

::: check chk:stlc-properties
1. Usa la @prop:stlc-generation per mostrare che $\lambda x.\lambda y.x y(y x)$ non ha tipo nel contesto vuoto.
2. Nel passo $(\lambda x.x)(\lambda y.y) \to_\beta \lambda y.y$, il ridotto ha tipo principale $\alpha \to \alpha$. Qual è il tipo principale del termine a sinistra, e il passo ingrandisce l'insieme dei tipi?
3. Dove la dimostrazione della @prop:stlc-substitution usa la condizione $y \notin \operatorname{FV}(N)$?
:::
