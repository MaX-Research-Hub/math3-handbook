---
title: "Un piccolo kernel"
source: content/F7-type-theory/09-inductive-constructions/06-cic-kernel.md
source_hash: "ce17c7ff"
translator: agent
reviewed_by: ""
---

Il pacchetto Go `examples/F7/cic` verifica il calcolo della @def:cic-judgement con numeri come livelli di universo. Prende i termini e il parser di `examples/F7/dept`, aggiunge costanti e legge le dichiarazioni induttive con il parser di `examples/F7/indt`, di cui usa il criterio di positività stretta. Scrive ricursori con tutti gli argomenti espliciti, come fa il kernel di Lean. La @fig:cic-kernel mostra il flusso dei dati.

::: figure fig:cic-kernel {fig=f7-cic-kernel width=1.0}
Il flusso dei dati del kernel. Una dichiarazione viene letta e controllata secondo la @def:cic-inductive, e poi il suo costruttore di tipi, i costruttori e il ricursore entrano nell'ambiente. Una definizione viene verificata ed entra con la sua altezza. Un giudizio $t : A$ viene verificato per inferenza, che chiama la normalizzazione debole di testa e il test di conversione, ed entrambi leggono l'ambiente.
:::

::: algorithm alg:cic-kernel (Un kernel per il calcolo)
Ingressi: un ambiente ben formato $\mathcal{E}$, un contesto $\Gamma$ e un termine $t$. Uscita: un tipo di $t$, oppure la prima regola che fallisce, con ogni giudizio stampato.

1. Se $t = \mathrm{Sort}\,u$, restituisci $\mathrm{Sort}\,(u+1)$.
2. Se $t$ è una variabile di $\Gamma$, restituisci il suo tipo. Se $t$ è una costante di $\mathcal{E}$, stampa e restituisci il suo tipo; un ricursore $T.\mathrm{rec}.\{u\}$ ha il tipo della @def:cic-inductive con il motivo in $\mathrm{Sort}\,u$.
3. Se $t = \Pi x{:}A.B$, trova i livelli $u$ di $A$ e $v$ di $B$, con $x : A$ aggiunto, e restituisci $\mathrm{Sort}\,(\mathrm{imax}(u, v))$.
4. Se $t = \lambda x{:}A.b$, verifica che $A$ abbia un sort, inferisci il tipo $B$ di $b$ con $x : A$ aggiunto, e restituisci $\Pi x{:}A.B$.
5. Se $t = f\,a$, riduci il tipo di $f$ con l'@alg:cic-whnf a $\Pi x{:}A.B$, inferisci il tipo $A'$ di $a$, controlla $A' \equiv A$ con l'@alg:cic-defeq, e restituisci $B[x := a]$.

Per verificare $t : A$, controlla che $A$ abbia un sort, inferisci un tipo di $t$ e controlla che sia convertibile con $A$. Per aggiungere una dichiarazione, controlla le cinque condizioni della @def:cic-inductive in ordine. Per aggiungere una definizione $c : A := d$, verifica $d : A$ e dai a $c$ un'altezza pari a una più della massima altezza di una definizione in $d$.
:::

::: lean alg:cic-kernel
:::

Il passo 5 è l'unico punto in cui il kernel confronta tipi, nella regione `cic-infer-app` di `kernel.go`.

::: algorithm alg:cic-whnf (Forma normale debole di testa)
Ingressi: un termine $t$. Uscita: un termine $t'$ con $t \twoheadrightarrow t'$ la cui testa non è un redex, e la lista dei passi.

1. Separa $t$ nella sua testa $h$ e negli argomenti $a_1, \dots, a_n$.
2. Se $h$ è una λ e $n \ge 1$, esegui un passo β e torna al punto 1.
3. Se $h$ è una definizione, espandila con un passo δ e torna al punto 1. Nella variante senza δ in testa, usata dall'@alg:cic-defeq, salta questo passo.
4. Se $h$ è $T.\mathrm{rec}$ con abbastanza argomenti, porta la premessa principale in forma normale debole di testa. Se è un costruttore $c_j$ di $T$ applicato a tutti i suoi argomenti, esegui il passo ι della @def:indt-recursor e torna al punto 1.
5. Altrimenti restituisci $t$.
:::

::: lean alg:cic-whnf
:::

::: algorithm alg:cic-defeq (Conversione con i passi stampati) {lean="none: only the answer yes is proved correct; that the answer no means the terms are not convertible needs confluence, which is not yet in Lean"}
Ingressi: due termini $a$ e $b$. Uscita: se $a \equiv b$, e la lista dei passi usati.

1. Se $a$ e $b$ sono uguali a meno dei nomi delle variabili legate, restituisci sì.
2. Porta entrambi in forma normale debole di testa senza δ in testa.
3. Se entrambe le teste sono definizioni, espandi quella di altezza maggiore, o entrambe se le altezze sono uguali. Se le teste sono la stessa definizione, confronta prima gli argomenti uno per uno, ed espandi solo se non sono uguali. Se solo una testa è una definizione, espandila. Torna al punto 2.
4. Confronta le parti: due sort per i loro livelli, due tipi Π o due λ per i loro domini e corpi, due applicazioni con la stessa variabile o costante in testa per i loro argomenti. Se un lato è una λ $\lambda x{:}A.c$ e l'altro è un termine $f$ che non lo è, confronta $c$ con $f\,x$; questa è η. Altrimenti rispondi no.
:::

Espandere prima l'altezza maggiore è la riduzione δ pigra di Lean. Per `double 2 ≡ Nat.add 2 2`, dove `double n` è definita come `Nat.add n n`, il kernel espande `double`, esegue un passo β, e a quel punto i due lati sono uguali. Stampa i passi `δ double, β` e non espande mai `Nat.add`. La funzione `Conv` nella regione `cic-conv` di `defeq.go` esegue questi passi.

L'ambiente del capitolo contiene `Nat`, `Bool`, `Eq`, `List`, `Vec`, `TF`, la definizione `Nat.add` dell'@eq:cic-add e `double`. Per `Nat` il kernel stampa

```text
inductive Nat : Type
  constructor Nat.zero : Nat
  constructor Nat.succ : Nat → Nat
  recursor Nat.rec.{1} : Π(motive : Nat → Type). motive 0 → (Π(n : Nat). motive n → motive (Nat.succ n)) → Π(t : Nat). motive t
```

dove un numerale $k$ rappresenta `Nat.succ` applicato $k$ volte a `Nat.zero`. Con gli argomenti impliciti resi espliciti e `Sort u` al posto di `Type`, il tipo di `Nat.rec` è quello che `#print Nat.rec` dà in Lean 4.36.0, che elenca anche le due regole ι.

::: proposition prop:cic-nat-add (n + 0 = n per conversione)
Nell'ambiente del capitolo, $\lambda (n : \mathrm{Nat}).\,\mathrm{Eq.refl}\,\mathrm{Nat}\,n : \Pi (n : \mathrm{Nat}).\,\mathrm{Eq}\,\mathrm{Nat}\,(\mathrm{Nat.add}\,n\,0)\,n$, e il kernel lo accetta con la traccia qui sotto. Il kernel rifiuta il giudizio con $\mathrm{Nat.add}\,0\,n$ al posto di $\mathrm{Nat.add}\,n\,0$.
:::

::: proof
Il kernel stampa, dal giudizio più interno verso l'esterno,

```text
      Eq.refl : Π(α : Type). Π(x : α). Eq α x x
      Nat : Type
    Eq.refl Nat : Π(x : Nat). Eq Nat x x
  Eq.refl Nat n : Eq Nat n n
λ(n : Nat). Eq.refl Nat n : Π(n : Nat). Eq Nat n n
Π(n : Nat). Eq Nat n n ≡ Π(n : Nat). Eq Nat (Nat.add n 0) n by δ Nat.add, β, β, ι Nat.rec
⊢ λ(n : Nat). Eq.refl Nat n : Π(n : Nat). Eq Nat (Nat.add n 0) n
```

Ogni riga è una regola della @def:cic-judgement: const due volte, app due volte, λ, e la regola di conversione alla fine, con i passi che giustificano $\mathrm{Nat.add}\,n\,0 \equiv n$. Per il secondo giudizio, il tipo inferito è lo stesso, e il test di conversione arriva a confrontare $\mathrm{Nat.rec}\,(\lambda \_.\,\mathrm{Nat})\,0\,(\lambda (k\,\mathit{ih} : \mathrm{Nat}).\,\mathrm{Nat.succ}\,\mathit{ih})\,n$ con $n$. Il primo è un ricursore la cui premessa principale è la variabile $n$, quindi entrambi sono forme normali deboli di testa, con teste diverse, e il criterio risponde no.
:::

::: lean prop:cic-nat-add
:::

La @fig:cic-trace disegna la traccia come un albero. Senza η, i due termini sono forme normali distinte, quindi per la parte 1 del @thm:cic-confluence non sono convertibili, e il secondo giudizio non vale. Il kernel si ferma con il messaggio `Π(n : Nat). Eq Nat n n ≢ Π(n : Nat). Eq Nat (Nat.add 0 n) n`. La proposizione vale comunque, per induzione: un termine con $\mathrm{Nat.rec}.\{0\}$ e `Eq.rec` la dimostra, e il kernel lo accetta in 65 righe di traccia. In Lean, `example (n : Nat) : n + 0 = n := rfl` viene accettato, e lo stesso con `0 + n` fallisce con un errore di tipo sbagliato.

::: figure fig:cic-trace {fig=f7-cic-trace width=1.0}
La traccia del kernel su $n + 0 = n$. L'albero dei giudizi, letto dalle foglie verso l'alto: due costanti, due applicazioni e una λ. Alla radice, la regola di conversione cambia il tipo, con i passi δ, β, β e ι del test di conversione.
:::

::: proposition prop:cic-kernel-sound (Il kernel è corretto)
Se il kernel accetta le dichiarazioni di un ambiente $\mathcal{E}$ e poi accetta $t : A$, allora $\mathcal{E}$ è ben formato e $\mathcal{E}; \cdot \vdash t : A$.
:::

::: proof
Primo, ogni passo che l'@alg:cic-whnf esegue è un passo di $\to$. Ogni risposta sì dell'@alg:cic-defeq deriva dall'uguaglianza a meno dei nomi legati, da passi di $\to$, dalla congruenza sulle parti, o da η. Quindi $a \equiv b$ ogni volta che il criterio risponde sì. Secondo, per induzione sulle chiamate dell'@alg:cic-kernel, un tipo $B$ restituito per $t$ in $\Gamma$ dà $\mathcal{E}; \Gamma \vdash t : B$. I contesti che si formano sono ben formati, poiché una dichiarazione $x : A$ viene aggiunto solo dopo che $A$ ha un sort. I passi da 1 a 3 sono le regole per sort, variabili, costanti e Π. Nel passo 4 il tipo $B$ del corpo è un sort o ha un sort, perché i tipi sono tipati, quindi $\Pi x{:}A.B$ ha un sort e la regola per λ si applica. Nel passo 5 il tipo di $f$ si converte in $\Pi x{:}A.B$, e il tipo di $a$ si converte in $A$. Il tipo Π ha un sort per la conservazione del tipo, e due usi della regola di conversione e della regola per l'applicazione danno $f\,a : B[x := a]$. Una verifica di $t : A$ aggiunge un altro uso della regola di conversione, con il sort di $A$ trovato prima. Per l'ambiente, ogni definizione è verificata prima di entrare. Ogni dichiarazione è accettata solo quando i tipi di $T$ e dei suoi costruttori hanno un sort, quando vale la positività stretta con parametri uniformi, come controlla `indt.Positive`, e quando i livelli soddisfano la condizione 5, quindi è ammissibile.
:::

::: lean prop:cic-kernel-sound
:::

Il viceversa è la completezza: il kernel accetta ogni giudizio che vale. Richiede la normalizzazione, perché ogni chiamata termini, e non vale per Lean, come mostra la @sec:cic-limits.

::: check chk:cic-kernel
1. Quali passi stampa il kernel per `double 2 ≡ 4`?
2. Perché il kernel confronta gli argomenti prima di espandere, quando entrambe le teste sono la stessa definizione?
:::
