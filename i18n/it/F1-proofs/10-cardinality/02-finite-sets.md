---
title: Insiemi finiti
source: content/F1-proofs/10-cardinality/02-finite-sets.md
source_hash: "2170371c"
translator: agent
reviewed_by: ""
---

Quando conti gli elementi di un insieme, li indichi uno dopo l'altro e dici «uno, due, tre, quattro, cinque». Il conteggio costruisce una biiezione da $\{1, 2, 3, 4, 5\}$ all'insieme. Se un amico conta lo stesso insieme in un altro ordine, anche lui si ferma a cinque. Questo sembra ovvio, ma è un teorema, e questa sezione lo dimostra. La dimostrazione si fonda sul fatto che $n + 1$ oggetti non entrano mai in $n$ posti senza che due di essi finiscano nello stesso posto.

## Insiemi finiti e infiniti

::: definition def:finite-set (Insieme finito)
Un insieme $A$ è **finito** se $A \approx \{1, 2, \dots, n\}$ per un certo $n \in \mathbb{N}$. Per $n = 0$ l'insieme $\{1, \dots, n\}$ è l'insieme vuoto. Un insieme che non è finito è **infinito**.
:::

Quindi $\{a, e, i, o, u\}$ è finito, poiché è equinumeroso a $\{1, 2, 3, 4, 5\}$, e l'insieme vuoto è finito. Per dimostrare che un insieme è infinito, devi dimostrare che non è equinumeroso a nessuno degli insiemi $\{1, \dots, n\}$. Noi lo facciamo per $\mathbb{N}$ alla fine della sezione.

## Nessuna iniezione da n + 1 elementi in n

::: theorem thm:no-injection-succ (Nessuna iniezione da n + 1 elementi in n)
Per ogni $n \in \mathbb{N}$, non esiste una funzione iniettiva da $\{1, \dots, n + 1\}$ a $\{1, \dots, n\}$.
:::

::: proof
Usiamo l'induzione su $n$ (@thm:induction).

Caso base, $n = 0$. Non esiste alcuna funzione da $\{1\}$ a $\varnothing$, poiché l'elemento 1 richiede un valore.

Passo induttivo. Sia $n \in \mathbb{N}$ e supponiamo che non esista una funzione iniettiva da $\{1, \dots, n + 1\}$ a $\{1, \dots, n\}$. Supponiamo che $f \colon \{1, \dots, n + 2\} \to \{1, \dots, n + 1\}$ sia iniettiva. Costruiamo una funzione iniettiva $g$ da $\{1, \dots, n + 1\}$ a $\{1, \dots, n\}$, il che contraddice l'ipotesi. Ci sono due casi.

Caso 1: nessun $k \leq n + 1$ ha $f(k) = n + 1$. Allora sia $g$ la restrizione di $f$ a $\{1, \dots, n + 1\}$. I suoi valori appartengono a $\{1, \dots, n\}$, ed è iniettiva perché $f$ lo è.

Caso 2: qualche $k \leq n + 1$ ha $f(k) = n + 1$. Poiché $f$ è iniettiva, questo $k$ è unico, e $f(n + 2) \neq n + 1$. Definiamo $g$ su $\{1, \dots, n + 1\}$ ponendo $g(k) = f(n + 2)$ e $g(i) = f(i)$ per $i \neq k$. Quindi $g$ è $f$, tranne che l'elemento $k$ prende il valore di $n + 2$. Ogni valore di $g$ è un valore $f(i)$ con $i \neq k$, che non è $n + 1$, quindi i valori di $g$ appartengono a $\{1, \dots, n\}$. Sia $g(i) = g(j)$ con $i \neq j$. Se né $i$ né $j$ è $k$, allora $f(i) = f(j)$, quindi $i = j$, una contraddizione. Se $i = k$, allora $f(n + 2) = g(k) = g(j) = f(j)$ con $j \leq n + 1$, quindi $j = n + 2$, ancora una contraddizione. Il caso $j = k$ è analogo. Quindi $g$ è iniettiva.

In entrambi i casi abbiamo una contraddizione. Perciò $f$ non esiste, e l'enunciato vale per $n + 1$.
:::

::: lean thm:no-injection-succ
:::

Il secondo caso è il cuore della dimostrazione. L'elemento $k$ usa il valore massimo $n + 1$, quindi diamo a $k$ il valore dell'ultimo elemento $n + 2$ invece, ed eliminiamo $n + 2$. Il valore massimo è così libero, e il problema si riduce di uno.

::: corollary cor:card-no-injection (Nessuna iniezione in un insieme più piccolo)
Se $m > n$, non esiste una funzione iniettiva da $\{1, \dots, m\}$ a $\{1, \dots, n\}$.
:::

::: proof
Se $f$ fosse una tale funzione, allora la restrizione di $f$ a $\{1, \dots, n + 1\}$ sarebbe iniettiva, poiché $n + 1 \leq m$. Questo contraddice il @thm:no-injection-succ.
:::

## Il numero di elementi

::: corollary cor:card-well-defined (La cardinalità di un insieme finito è ben definita)
Se $A \approx \{1, \dots, m\}$ e $A \approx \{1, \dots, n\}$, allora $m = n$.
:::

::: proof
Per la @prop:card-equinumerous-equivalence, $\{1, \dots, m\} \approx \{1, \dots, n\}$. Supponiamo $m \neq n$, diciamo $m > n$. Allora una biiezione da $\{1, \dots, m\}$ a $\{1, \dots, n\}$ è iniettiva, il che contraddice il @cor:card-no-injection. Il caso $m < n$ è analogo, con la biiezione inversa.
:::

::: definition def:cardinality-finite (Numero di elementi di un insieme finito)
Sia $A$ un insieme finito. L'unico $n \in \mathbb{N}$ tale che $A \approx \{1, \dots, n\}$ è il numero di elementi, o la **cardinalità**, di $A$. Scriviamo $\lvert A \rvert = n$.
:::

Questa è la $\lvert A \rvert$ del Capitolo 4, ora con una definizione. Contare un insieme significa costruire una biiezione da $\{1, \dots, n\}$ ad esso, e il @cor:card-well-defined dice che ogni conteggio dello stesso insieme dà lo stesso $n$. Due insiemi finiti sono equinumerosi esattamente quando hanno lo stesso numero di elementi, per la @prop:card-equinumerous-equivalence.

Il teorema ha anche una forma popolare. Se metti 10 lettere in 9 caselle, qualche casella riceve due lettere. La @fig:pigeonhole mostra il caso più piccolo interessante.

::: corollary cor:card-pigeonhole (Principio dei cassetti)
Siano $A$ e $B$ insiemi finiti con $\lvert A \rvert > \lvert B \rvert$. Allora ogni funzione $f \colon A \to B$ ha due elementi diversi $a \neq a'$ con $f(a) = f(a')$.
:::

::: proof
Sia $m = \lvert A \rvert$ e $n = \lvert B \rvert$, e prendiamo le biiezioni $u \colon \{1, \dots, m\} \to A$ e $v \colon B \to \{1, \dots, n\}$. Se $f$ fosse iniettiva, allora $v \circ f \circ u$ sarebbe una funzione iniettiva da $\{1, \dots, m\}$ a $\{1, \dots, n\}$ per la @prop:comp-injective, con $m > n$. Questo contraddice il @cor:card-no-injection.
:::

L'enunciato è il **principio dei cassetti**. È la versione per insiemi finiti di «nessuna iniezione da un insieme più grande», e ha molti usi che sembrano sorprendenti.

::: figure fig:pigeonhole {fig=f1-pigeonhole width=0.55}
Una funzione da un insieme di cinque elementi a un insieme di quattro. Due frecce arrivano sempre allo stesso elemento; qui sono le frecce da 2 e 5, disegnate a colori.
:::

::: example ex:card-pigeonhole-socks (Calzini e compleanni)
1. Un cassetto contiene calzini neri, bianchi e grigi. Se prendi quattro calzini al buio, due di essi hanno lo stesso colore: la funzione «da calzino a colore» va da un insieme di 4 a un insieme di 3.
2. In un gruppo di 367 persone, due hanno lo stesso compleanno, poiché in un anno ci sono al più 366 giorni.
3. Tra 6 interi qualsiasi, due hanno una differenza divisibile per 5. La funzione «intero al suo resto nella divisione per 5» va da 6 interi ai 5 resti $0, 1, 2, 3, 4$. Due interi con lo stesso resto $r$ sono $5q + r$ e $5q' + r$, e la loro differenza è $5(q - q')$.
:::

::: example ex:card-pigeonhole-points (Cinque punti in un quadrato)
Metti cinque punti in un quadrato di lato 2. Allora due di essi hanno distanza al massimo $\sqrt{2}$. Dividi il quadrato in quattro quadrati di lato 1. Cinque punti in quattro quadratini: due punti si trovano nello stesso quadratino, per il principio dei cassetti, e due punti di un quadrato di lato 1 hanno distanza al massimo pari alla sua diagonale, $\sqrt{2}$. (Un punto su una linea di taglio appartiene a due quadratini; assegnalo a uno di essi.)
:::

## Sottoinsiemi di insiemi finiti

::: proposition prop:card-subset-finite (Sottoinsiemi di insiemi finiti)
Sia $A$ un insieme finito e $S \subseteq A$. Allora $S$ è finito e $\lvert S \rvert \leq \lvert A \rvert$. Se $\lvert S \rvert = \lvert A \rvert$, allora $S = A$.
:::

::: proof
Primo, sia $A = \{1, \dots, n\}$. Usiamo l'induzione su $n$. Per $n = 0$, l'unico sottoinsieme è $S = \varnothing = A$, che ha 0 elementi.

Supponiamo che l'enunciato valga per $\{1, \dots, n\}$ e sia $S \subseteq \{1, \dots, n + 1\}$. Se $n + 1 \notin S$, allora $S \subseteq \{1, \dots, n\}$. Per l'ipotesi induttiva, $S$ è finito con $\lvert S \rvert \leq n < n + 1$. Se $n + 1 \in S$, sia $S' = S \setminus \{n + 1\}$, un sottoinsieme di $\{1, \dots, n\}$. Per l'ipotesi induttiva, $S'$ è finito, con $k = \lvert S' \rvert \leq n$. Prendiamo una biiezione $b \colon \{1, \dots, k\} \to S'$ ed estendila con $b(k + 1) = n + 1$. La funzione estesa è una biiezione da $\{1, \dots, k + 1\}$ a $S$, quindi $\lvert S \rvert = k + 1 \leq n + 1$. Se $\lvert S \rvert = n + 1$, allora il primo caso è impossibile, e nel secondo caso $k = n$, quindi $S' = \{1, \dots, n\}$ per l'ipotesi e $S = \{1, \dots, n + 1\}$.

Ora sia $A$ un insieme finito qualsiasi con $\lvert A \rvert = n$, e sia $u \colon A \to \{1, \dots, n\}$ una biiezione. Allora $u$ induce una biiezione da $S$ al sottoinsieme $u(S)$ di $\{1, \dots, n\}$. Per la prima parte $u(S)$ è finito con al massimo $n$ elementi, quindi anche $S$ lo è. Se $\lvert S \rvert = n$, allora $u(S) = \{1, \dots, n\}$, e poiché $u$ è una biiezione, $S = A$.
:::

::: proposition prop:card-finite-proper-subset (Un insieme finito è più grande dei suoi sottoinsiemi propri)
Un insieme finito non è equinumeroso a nessun suo sottoinsieme proprio.
:::

::: proof
Sia $A$ finito e $S \subsetneq A$. Per la @prop:card-subset-finite, $S$ è finito e $\lvert S \rvert \leq \lvert A \rvert$, e l'uguaglianza darebbe $S = A$. Quindi $\lvert S \rvert < \lvert A \rvert$, e $S \not\approx A$, per il @cor:card-well-defined.
:::

::: proposition prop:card-nat-infinite (I numeri naturali formano un insieme infinito)
L'insieme $\mathbb{N}$ è infinito. Più in generale, un insieme $A$ è infinito se esiste una funzione iniettiva $f \colon \mathbb{N} \to A$.
:::

::: proof
La funzione $n \mapsto n + 1$ è una biiezione da $\mathbb{N}$ al suo sottoinsieme proprio $\mathbb{N} \setminus \{0\}$, come nell'@ex:card-hilbert-hotel. Se $\mathbb{N}$ fosse finito, ciò contraddirebbe la @prop:card-finite-proper-subset. Per il secondo enunciato, $f$ è una biiezione da $\mathbb{N}$ al sottoinsieme $f(\mathbb{N})$ di $A$. Se $A$ fosse finito, allora $f(\mathbb{N})$ sarebbe finito per la @prop:card-subset-finite, e così anche $\mathbb{N}$.
:::

Quindi $\mathbb{Z}$, $\mathbb{Q}$ e $\mathbb{R}$ sono infiniti, poiché ciascuno contiene $\mathbb{N}$. Nel 1888 Richard Dedekind capovolse la @prop:card-finite-proper-subset e la usò come definizione: un insieme è infinito quando è equinumeroso a un suo sottoinsieme proprio. Le due definizioni coincidono, ma la dimostrazione che ogni insieme infinito nel nostro senso contiene una copia di $\mathbb{N}$ richiede una forma dell'assioma della scelta (@exr:card-infinite-countable-subset).

::: pitfall pit:card-pigeonhole-direction
Il principio dei cassetti dice che qualche casella riceve due piccioni. Non dice quale casella, e non dice che ogni casella ne riceva una. Con 5 piccioni e 4 caselle, tre caselle possono essere vuote.
:::

::: pitfall pit:card-finite-counting
«Conta gli elementi uno a uno» non è una dimostrazione che un insieme è finito, poiché il conteggio deve terminare. Un insieme è finito quando esiste una biiezione con qualche $\{1, \dots, n\}$. Per esempio, l'insieme dei numeri primi non ha una tale biiezione, per il @thm:infinitely-many-primes, anche se puoi contarne il primo milione di elementi.
:::

::: check chk:card-finite
1. Quale passo della dimostrazione del @thm:no-injection-succ usa il fatto che $f$ è iniettiva per mostrare che $f(n + 2) \neq n + 1$?
2. Dimostra con il principio dei cassetti che tra 13 persone qualsiasi, due sono nate nello stesso mese.
3. Perché l'insieme $\{n^2 \mid n \in \mathbb{N}\}$ è infinito?
:::
