---
title: Insiemi chiusi, chiusura e interno
source: content/G1-topology/01-spaces-and-bases/02-tsp-closed.md
source_hash: "2733d8ab"
translator: agent
reviewed_by: ""
---

In questa sezione $X$ è uno spazio topologico.

::: definition def:tsp-closed (Insieme chiuso)
Un insieme $F \subseteq X$ è un **insieme chiuso** di $X$ quando $X \setminus F$ è aperto. In questo caso diciamo che $F$ è **chiuso**.
:::

::: lean def:tsp-closed
:::

Per le leggi di De Morgan, l'insieme vuoto e $X$ sono chiusi, ogni intersezione di insiemi chiusi è chiusa e ogni unione finita di insiemi chiusi è chiusa. Un insieme può essere sia aperto sia chiuso, come ogni insieme in uno spazio discreto, oppure non essere nessuno dei due, come $[0, 1)$ in $\mathbb{R}$. Nella topologia cofinita gli insiemi chiusi sono $X$ e gli insiemi finiti.

::: definition def:tsp-closure (Chiusura)
La **chiusura** $\overline{A}$ di un insieme $A \subseteq X$ è l'intersezione di tutti gli insiemi chiusi che contengono $A$.
:::

::: lean def:tsp-closure
:::

::: definition def:tsp-interior (Interno)
L'**interno** $\operatorname{int} A$ di $A$ è l'unione di tutti gli insiemi aperti contenuti in $A$.
:::

::: lean def:tsp-interior
:::

::: definition def:tsp-boundary (Bordo)
La **bordo** di $A$ è $\partial A = \overline{A} \setminus \operatorname{int} A$.
:::

::: lean def:tsp-boundary
:::

Quindi $\overline{A}$ è il più piccolo insieme chiuso che contiene $A$, e $\operatorname{int} A$ è il più grande insieme aperto contenuto in $A$. Un insieme $F$ è chiuso esattamente quando $\overline{F} = F$, e $U$ è aperto esattamente quando $\operatorname{int} U = U$. Il complementare trasforma l'uno nell'altro: $X \setminus \overline{A} = \operatorname{int}(X \setminus A)$, poiché il complementare di un insieme chiuso $F \supseteq A$ è un insieme aperto contenuto in $X \setminus A$. La @fig:tsp-closure-interior mostra i tre insiemi per un insieme del piano.

::: figure fig:tsp-closure-interior {fig=g1-tsp-closure-interior width=1.0}
L'insieme $A$ è il disco aperto con una fessura dal centro al bordo, con un pelo in alto e un punto $q$. Il suo interno è il disco con la fessura. La sua chiusura riempie la fessura e la circonferenza. Il suo bordo è la circonferenza, la fessura, il pelo e $q$.
:::

::: definition def:tsp-limit-point (Punto di accumulazione)
Un punto $x \in X$ è un **punto di accumulazione** di $A$ quando ogni insieme aperto che contiene $x$ contiene un punto di $A$ diverso da $x$.
:::

::: lean def:tsp-limit-point
:::

::: proposition prop:tsp-closure-limit-points (Chiusura e punti di accumulazione)
Un punto $x$ appartiene a $\overline{A}$ esattamente quando ogni insieme aperto che contiene $x$ incontra $A$. Quindi $\overline{A}$ è l'unione di $A$ e dell'insieme dei suoi punti di accumulazione.
:::

::: proof
Il punto $x$ non appartiene a $\overline{A}$ esattamente quando qualche insieme chiuso $F \supseteq A$ non contiene $x$, cioè quando l'insieme aperto $U = X \setminus F$ contiene $x$ e non incontra $A$. Questo dimostra la prima affermazione. Se $x \in A$ oppure $x$ è un punto di accumulazione, ogni intorno aperto di $x$ incontra $A$. Viceversa, se $x \in \overline{A}$ e $x \notin A$, ogni intorno aperto di $x$ incontra $A$ in un punto diverso da $x$.
:::

::: lean prop:tsp-closure-limit-points
:::

In uno spazio metrico questo è il @thm:mtop-closure-limits. Nella topologia indiscreta la chiusura di ogni insieme non vuoto è $X$. Nello spazio di Sierpiński $\overline{\{1\}} = \{0, 1\}$, poiché l'unico insieme aperto che contiene $0$ è l'intero spazio, e $\overline{\{0\}} = \{0\}$.

## L'operatore di chiusura

::: definition def:tsp-kuratowski (Operatore di chiusura di Kuratowski)
Un **operatore di chiusura di Kuratowski** su un insieme $X$ è un'applicazione $c$ che associa a ogni insieme $A \subseteq X$ un insieme $c(A) \subseteq X$, con quattro proprietà per ogni $A, B \subseteq X$.

1. $c(\varnothing) = \varnothing$.
2. $A \subseteq c(A)$.
3. $c(c(A)) = c(A)$.
4. $c(A \cup B) = c(A) \cup c(B)$.
:::

::: lean def:tsp-kuratowski
:::

::: theorem thm:tsp-closure-axioms (Operatori di chiusura e topologie)
1. In ogni spazio topologico, l'applicazione $A \mapsto \overline{A}$ è un operatore di chiusura di Kuratowski.
2. Sia $c$ un operatore di chiusura di Kuratowski su $X$. Allora gli insiemi $F$ con $c(F) = F$ sono gli insiemi chiusi di una sola topologia su $X$, e la chiusura in questa topologia è $c$.
:::

::: proof
Per la parte 1, l'insieme vuoto è chiuso, quindi è la propria chiusura. La proprietà 2 vale per definizione, e la proprietà 3 vale poiché $\overline{A}$ è chiuso. Se $A \subseteq B$, allora ogni insieme chiuso che contiene $B$ contiene anche $A$, quindi $\overline{A} \subseteq \overline{B}$. Questo dà $\overline{A} \cup \overline{B} \subseteq \overline{A \cup B}$. L'insieme $\overline{A} \cup \overline{B}$ è chiuso e contiene $A \cup B$, il che dà l'inclusione opposta.

Per la parte 2, prima di tutto $c$ conserva le inclusioni: se $A \subseteq B$, allora $c(B) = c(A \cup B) = c(A) \cup c(B) \supseteq c(A)$. Sia $\mathcal{F}$ la famiglia degli insiemi $F$ con $c(F) = F$. Contiene $\varnothing$ per la proprietà 1, e $X$ poiché $X \subseteq c(X) \subseteq X$. È chiusa per unioni finite per la proprietà 4. Sia $F$ l'intersezione di una famiglia di elementi $F_i$ di $\mathcal{F}$. Per ogni $i$, $c(F) \subseteq c(F_i) = F_i$, quindi $c(F) \subseteq F$, e $F \subseteq c(F)$ per la proprietà 2. Per le leggi di De Morgan i complementari degli elementi di $\mathcal{F}$ formano una topologia, e $\mathcal{F}$ è la sua famiglia di insiemi chiusi.

In questa topologia $c(A)$ è chiuso per la proprietà 3 e contiene $A$, quindi $\overline{A} \subseteq c(A)$. Ogni insieme chiuso $F \supseteq A$ soddisfa $c(A) \subseteq c(F) = F$, quindi $c(A) \subseteq \overline{A}$. Una topologia con chiusura $c$ ha come insiemi chiusi quelli con $c(F) = F$, quindi è proprio questa topologia.
:::

::: lean thm:tsp-closure-axioms
:::

Quindi una topologia si può determinare dagli insiemi aperti, dagli insiemi chiusi o dal proprio operatore di chiusura.

## Quattordici insiemi

Scrivi $c(A) = \overline{A}$ e $k(A) = X \setminus A$, e scrivi le loro composizioni come parole, così che $ck A = \overline{X \setminus A}$. Allora $\operatorname{int} A = kck A$, poiché $X \setminus \overline{X \setminus A} = \operatorname{int} A$.

::: theorem thm:tsp-fourteen (Teorema dei quattordici insiemi di Kuratowski)
Chiusura e complementazione, applicate a un insieme $A$ di uno spazio topologico in qualsiasi ordine e qualsiasi numero di volte, producono al più 14 insiemi distinti. In $\mathbb{R}$ l'insieme $A = (0, 1) \cup (1, 2) \cup \{3\} \cup ([4, 5] \cap \mathbb{Q})$ dà esattamente 14 insiemi.
:::

::: proof
Scrivi $i = kck$ per l'interno. Per prima cosa, $cicU = cU$ per ogni insieme aperto $U$. Infatti $icU \subseteq cU$ dà $cicU \subseteq ccU = cU$. Anche $U = iU \subseteq icU$, poiché $U \subseteq cU$ e $i$ conserva le inclusioni, quindi $cU \subseteq cicU$. Per ogni $B$ l'insieme $iB$ è aperto, quindi $ciciB = ciB$. Con $c$ e $k$ questo si scrive $ckckckck = ckck$. Applica tutti e due i membri a $kB$ e usa $kk B = B$: questo dà $ckckckc = ckc$.

Ogni insieme che si ottiene è $wA$ per una parola $w$ in $c$ e $k$. Poiché $kk$ è l'identità e $cc = c$, possiamo accorciare $w$ finché le sue lettere si alternano. Una parola alternata con otto o più lettere contiene le sette lettere $ckckckc$, che sostituiamo con $ckc$. Restano la parola vuota, le due parole alternate di ogni lunghezza da 1 a 6, e $kckckck$. Sono 14 parole.
:::

La @fig:tsp-fourteen mostra i 14 insiemi per l'insieme $A$ del teorema, e l'@exr:tsp-fourteen-distinct dimostra che sono distinti.

::: figure fig:tsp-fourteen {fig=g1-tsp-fourteen width=1.0}
I quattordici insiemi costruiti dall'insieme $A$ di Kuratowski con chiusura $c$ e complementazione $k$. La colonna di sinistra parte da $A$ e quella di destra da $kA$. Una barra tratteggiata a punti segna i punti razionali di $(4, 5)$, una barra tratteggiata i loro punti irrazionali e un punto vuoto un punto mancante.
:::

## Orbite in spazi finiti

In uno spazio finito ogni punto $x$ ha un insieme aperto minimo $U_x$, l'intersezione degli insiemi aperti che contengono $x$, che sono in numero finito. Per la @prop:tsp-closure-limit-points, $x \in \overline{A}$ esattamente quando $U_x$ incontra $A$. Quindi la chiusura è facile da calcolare, e lo è anche l'orbita di un insieme: la famiglia di tutti gli insiemi che si ottengono da questo con chiusura e complementazione.

::: algorithm alg:tsp-orbit (L'orbita di un insieme con chiusura e complementazione)
1. In ingresso: uno spazio finito, dato con gli insiemi $U_x$, e un insieme $A$.
2. Metti $A$ in un elenco $L$.
3. Per ogni insieme $B$ di $L$, in ordine:
4. | Calcola $\overline{B} = \{ x : U_x \cap B \ne \varnothing \}$ e $X \setminus B$, e aggiungi ognuno in fondo a $L$ se non c'è già.
5. In uscita: $L$.
:::

Per il @thm:tsp-fourteen l'elenco ha al più 14 elementi. Il pacchetto Go memorizza un insieme di punti $0, \dots, n - 1$ come i bit di un numero, così l'unione è un «or» tra bit. Il ciclo è:

```go file=examples/G1/finitetop/finitetop.go region=orbit
for i := 0; i < len(queue); i++ {
    for _, b := range [2]uint32{s.Closure(queue[i]), s.Complement(queue[i])} {
        if !contains(queue, b) {
            queue = append(queue, b)
        }
    }
}
```

Con il conteggio della @sec:tsp-bases, il programma esamina tutte le 209 527 topologie su sei punti e ogni insieme di ognuna. Su $n \le 6$ punti l'orbita più grande ha $2n$ elementi. Il primo spazio con un'orbita di 14 insiemi ne ha sette (@exr:tsp-count-compute).

::: check chk:tsp-closed
1. Trova la chiusura, l'interno e il bordo di $\{1\}$ e di $\{0\}$ nello spazio di Sierpiński.
2. Dimostra che $\partial A$ è chiuso, e che $\partial A = \overline{A} \cap \overline{X \setminus A}$.
3. In $\mathbb{R}$, trova un insieme $A$ con $\overline{\operatorname{int} A} \ne \overline{A}$.
:::
