---
title: Connessioni di Galois
source: content/F6-category-theory/06-adjunctions/06-adj-galois.md
source_hash: "6005b05c"
translator: agent
reviewed_by: ""
---

Le aggiunzioni tra insiemi parzialmente ordinati sono le aggiunzioni più semplici, e sono anteriori alla teoria delle categorie. In un insieme parzialmente ordinato c'è al massimo un morfismo tra due oggetti, quindi la naturalità nella @def:adj-adjunction vale automaticamente, e valgono anche le identità triangolari. Un'aggiunzione tra insiemi parzialmente ordinati è una condizione su due applicazioni monotone, senza dati aggiuntivi.

::: definition def:adj-galois (Connessione di Galois)
Siano $P$ e $Q$ [[partial-order|insiemi parzialmente ordinati]]. Una **connessione di Galois** tra $P$ e $Q$ è una coppia di applicazioni monotone $f \colon P \to Q$ e $g \colon Q \to P$ tali che
$$ f(x) \le y \iff x \le g(y) $$ {#eq:adj-galois}
per ogni $x \in P$ e $y \in Q$. Chiamiamo $f$ aggiunto inferiore e $g$ aggiunto superiore. Alcuni libri usano applicazioni $f$ e $g$ che invertono l'ordine, con $y \le f(x) \iff x \le g(y)$. Una tale coppia è una connessione di Galois tra $P$ e l'insieme parzialmente ordinato opposto $Q^{\mathrm{op}}$.
:::

::: lean def:adj-galois
:::

Una connessione di Galois è un'aggiunzione $f \dashv g$ tra le categorie di $P$ e $Q$. L'unità dice $x \le g(f(x))$ e la counità dice $f(g(y)) \le y$. Ecco tre esempi.

1. *Parte intera inferiore e superiore.* Sia $i \colon \mathbb{Z} \to \mathbb{R}$ l'inclusione. Per $n \in \mathbb{Z}$ e $r \in \mathbb{R}$, si ha $n \le r$ esattamente quando $n \le \lfloor r \rfloor$, e $r \le n$ esattamente quando $\lceil r \rceil \le n$. Quindi $\lceil - \rceil \dashv i \dashv \lfloor - \rfloor$.
2. *Immagini dirette.* Per un'applicazione di insiemi $f \colon X \to Y$, $f_\ast \dashv f^\ast \dashv \forall_f$, come nella @sec:adj-gallery.
3. *Chiusura.* Sia $X$ uno spazio topologico, sia $\mathcal{F}$ l'insieme parzialmente ordinato dei suoi insiemi chiusi e sia $j \colon \mathcal{F} \to \mathcal{P}(X)$ l'inclusione. Per un sottoinsieme $A$ e un insieme chiuso $C$, $\overline{A} \subseteq C$ esattamente quando $A \subseteq C$, poiché $\overline{A}$ è il più piccolo insieme chiuso che contiene $A$. Quindi la chiusura è l'aggiunto sinistro di $j$.

Due connessioni classiche invertono l'ordine. Sia $k$ un campo. Per un insieme $S$ di polinomi in $k[x_1, \dots, x_n]$, sia $V(S) \subseteq k^n$ l'insieme dei loro zeri comuni e, per un insieme $A \subseteq k^n$, sia $I(A)$ l'insieme dei polinomi che si annullano su $A$. Allora $A \subseteq V(S)$ esattamente quando $S \subseteq I(A)$. Entrambe le condizioni dicono che ogni polinomio di $S$ si annulla in ogni punto di $A$. Allo stesso modo, sia $L/K$ un'estensione di campi, $E$ un campo intermedio e $H$ un gruppo di automorfismi di $L$ su $K$. Allora $E$ è contenuto nel campo fisso di $H$ esattamente quando ogni elemento di $H$ fissa $E$. Questa è la connessione della teoria di Galois, che A5 studia, ed è quella che ha dato il nome alla nozione.

## Elementi chiusi

::: proposition prop:adj-galois-closure (Elementi chiusi di una connessione di Galois)
Siano $f \colon P \to Q$ e $g \colon Q \to P$ una connessione di Galois, e sia $c = g \circ f$.

1. $f \circ g \circ f = f$ e $g \circ f \circ g = g$.
2. $c$ è monotona, $x \le c(x)$ e $c(c(x)) = c(x)$ per ogni $x$.
3. Gli elementi $x$ tali che $c(x) = x$ sono esattamente gli elementi $g(y)$. Gli elementi $y$ tali che $f(g(y)) = y$ sono esattamente gli elementi $f(x)$. Le applicazioni $f$ e $g$ si restringono a isomorfismi d'ordine, uno inverso dell'altro, tra questi due insiemi.
4. $g(y)$ è il più grande $x$ tale che $f(x) \le y$, e $f(x)$ è il più piccolo $y$ tale che $x \le g(y)$. Quindi ciascuna tra $f$ e $g$ determina l'altra.
:::

::: proof
1. L'unità in $g(y)$ dà $g(y) \le g(f(g(y)))$. La counità dà $f(g(y)) \le y$, e $g$ è monotona, quindi $g(f(g(y))) \le g(y)$. Dunque $g \circ f \circ g = g$. Allo stesso modo, $f(x) \le f(g(f(x)))$ poiché $f$ è monotona e $x \le g(f(x))$, e $f(g(f(x))) \le f(x)$ per la counità in $f(x)$.
2. $c$ è un composto di applicazioni monotone, $x \le c(x)$ è l'unità, e $c(c(x)) = g(f(g(f(x)))) = g(f(x))$ per il punto 1.
3. Se $c(x) = x$, allora $x = g(f(x))$ è nell'immagine di $g$. Viceversa $c(g(y)) = g(y)$ per il punto 1. La seconda affermazione è identica con $f$ e $g$ scambiate. Per un $x$ chiuso, $g(f(x)) = x$, e per $y = f(x')$, $f(g(y)) = y$. Quindi $f$ e $g$ sono biiezioni inverse tra i due insiemi, ed entrambe sono monotone.
4. Per l'@eq:adj-galois, l'insieme dei $x$ tali che $f(x) \le y$ è l'insieme dei $x$ tali che $x \le g(y)$, e il suo elemento massimo è $g(y)$. La seconda affermazione è identica.
:::

::: lean prop:adj-galois-closure
:::

Per il punto 4, un'applicazione monotona ha al massimo un aggiunto destro e al massimo un aggiunto sinistro, cioè il @thm:adj-unique per gli insiemi parzialmente ordinati. In un insieme parzialmente ordinato un limite è un estremo inferiore e un colimite è un estremo superiore. Quindi il @thm:adj-preserves-limits dice che un aggiunto sinistro conserva tutti gli estremi superiori che esistono, e un aggiunto destro conserva tutti gli estremi inferiori. Per esempio, $f^\ast$ conserva unioni e intersezioni, poiché ha aggiunti da entrambe le parti, mentre $f_\ast$ conserva le unioni ma non necessariamente le intersezioni. Per i reticoli completi vale il viceversa, senza condizioni di grandezza.

::: proposition prop:adj-galois-meets (Aggiunzioni tra reticoli completi)
Siano $P$ e $Q$ reticoli completi, e sia $g \colon Q \to P$ un'applicazione monotona che conserva tutti gli estremi inferiori. Allora $g$ ha l'aggiunto sinistro
$$ f(x) = \bigwedge \{ y \in Q : x \le g(y) \} . $$
:::

::: proof
Sia $T_x = \{ y : x \le g(y) \}$. Poiché $g$ conserva gli estremi inferiori, $g(f(x)) = \bigwedge_{y \in T_x} g(y)$, e $x$ è un minorante di questi elementi, quindi $x \le g(f(x))$. Se $f(x) \le y$, allora $x \le g(f(x)) \le g(y)$. Se $x \le g(y)$, allora $y \in T_x$, quindi $f(x) \le y$. L'applicazione $f$ è monotona, poiché $x \le x'$ implica $T_{x'} \subseteq T_x$.
:::

::: lean prop:adj-galois-meets
:::

La chiusura di uno spazio è un esempio. Gli insiemi chiusi di $X$ formano un reticolo completo, l'inclusione $j$ conserva le intersezioni, e la formula dà $\overline{A}$ come intersezione degli insiemi chiusi che contengono $A$. La @prop:adj-galois-closure dà allora due degli assiomi di Kuratowski di G1, il @thm:tsp-closure-axioms, cioè $A \subseteq \overline{A}$ e $\overline{\overline{A}} = \overline{A}$, e anche $\overline{A} \subseteq \overline{B}$ per $A \subseteq B$. Gli altri due assiomi valgono perché $\varnothing$ è chiuso e un'unione di due insiemi chiusi è chiusa. Gli elementi chiusi di $\mathcal{P}(X)$ sono gli insiemi chiusi. La @fig:adj-closure mostra ciò per uno spazio con tre punti.

::: figure fig:adj-closure {fig=f6-adj-closure width=0.85}
La chiusura di Kuratowski dei sottoinsiemi di uno spazio con $3$ punti, come operatore di chiusura. Lo spazio $X = \{1, 2, 3\}$ ha come insiemi aperti $\varnothing$, $\{1\}$, $\{1, 2\}$ e $X$, quindi i suoi insiemi chiusi sono $X$, $\{2, 3\}$, $\{3\}$ e $\varnothing$. A sinistra: i sottoinsiemi di $X$ nel loro diagramma di Hasse, con gli insiemi chiusi contrassegnati. A destra: ogni sottoinsieme $A$, a sinistra, ha una freccia verso la sua chiusura $\operatorname{cl}(A)$, a destra. La chiusura è l'aggiunto sinistro dell'inclusione degli insiemi chiusi in tutti i sottoinsiemi: $\operatorname{cl}(A) \subseteq C$ esattamente quando $A \subseteq C$, per ogni $C$ chiuso. Il programma calcola $\operatorname{cl}(A)$ come il più piccolo insieme chiuso che contiene $A$, verifica l'aggiunzione per tutte le coppie e verifica che $\operatorname{cl}$ sia monotona, estensiva e idempotente, con $\operatorname{cl}(\varnothing) = \varnothing$ e $\operatorname{cl}(A \cup B) = \operatorname{cl}(A) \cup \operatorname{cl}(B)$.
:::

Per le immagini di un'applicazione $f \colon X \to Y$, i sottoinsiemi chiusi di $X$ sono gli insiemi $f^{-1}(B)$, le unioni di fibre intere. I sottoinsiemi chiusi di $Y$ sono gli insiemi $f(A)$, i sottoinsiemi dell'immagine di $f$. Il punto 3 della @prop:adj-galois-closure dice che queste due famiglie corrispondono, e la @fig:adj-galois le mostra per un'applicazione da tre punti a tre punti. Nella teoria di Galois, il punto 3 è la prima metà del teorema principale: i sottogruppi chiusi corrispondono ai campi intermedi chiusi. La seconda metà dice che per un'estensione di Galois finita ogni sottogruppo e ogni campo intermedio è chiuso.

::: figure fig:adj-galois {fig=f6-adj-galois width=0.85}
Una connessione di Galois tra due insiemi parzialmente ordinati finiti, con gli elementi chiusi contrassegnati. L'applicazione $f \colon \{1, 2, 3\} \to \{a, b, c\}$ con $f(1) = f(2) = a$ e $f(3) = b$ dà l'immagine diretta $f_\ast$ dai sottoinsiemi di $\{1, 2, 3\}$ ai sottoinsiemi di $\{a, b, c\}$, e la controimmagine $f^\ast$ in senso inverso. Ogni insieme delle parti è disegnato nel suo diagramma di Hasse, con le inclusioni rivolte verso l'alto. $f_\ast$ è l'aggiunto sinistro di $f^\ast$. Gli insiemi contrassegnati a sinistra sono gli $A$ tali che $f^\ast f_\ast (A) = A$, e quelli contrassegnati a destra sono i $B$ tali che $f_\ast f^\ast (B) = B$. Il programma verifica che $f_\ast(A) \subseteq B$ esattamente quando $A \subseteq f^\ast(B)$, per tutte le $64$ coppie, e che ogni lato ha $4$ insiemi contrassegnati. Verifica anche che $f_\ast$ è una biiezione dagli insiemi contrassegnati a sinistra a quelli a destra, con inversa $f^\ast$.
:::

## Calcolo degli aggiunti di applicazioni monotone

Il punto 4 della @prop:adj-galois-closure è un algoritmo. Per gli insiemi parzialmente ordinati finiti, il pacchetto `galois` memorizza un insieme parzialmente ordinato tramite la sua relazione d'ordine, una tabella `Leq` di booleani, e un'applicazione monotona tramite la lista dei suoi valori. La funzione `LeftAdjoint` cerca l'elemento minimo di ogni insieme $\{ y : x \le G(y) \}$, e `RightAdjoint` cerca l'elemento massimo di ogni insieme $\{ x : F(x) \le y \}$.

::: algorithm alg:adj-galois (Aggiunto sinistro di un'applicazione monotona tra insiemi parzialmente ordinati finiti)
1. per ogni $x \in P$
2. | sia $\ell$ il primo elemento di $T_x = \{ y \in Q : x \le G(y) \}$, e per ogni $y \in T_x$ successivo con $y \le \ell$, poni $\ell = y$; se $T_x$ è vuoto, fermati: non esiste un aggiunto sinistro
3. | se qualche $y \in T_x$ ha $\ell \not\le y$, fermati: $T_x$ non ha un elemento minimo e non esiste un aggiunto sinistro
4. | poni $F(x) = \ell$
5. verifica l'@eq:adj-galois per tutti gli $x$ e $y$; se fallisce, $G$ non è monotona e non esiste un aggiunto sinistro
:::

::: lean alg:adj-galois
:::

Il passo 2 scorre $Q$ una volta e mantiene un candidato. Se $T_x$ ha un elemento minimo, il candidato diventa quell'elemento quando il ciclo lo incontra, e poi resta tale. Il passo 3 verifica che il candidato sia minore o uguale a tutti gli elementi di $T_x$. Ogni passo richiede $O(|Q|)$ confronti per ogni $x$, e il passo 5 richiede $O(|P| \, |Q|)$, quindi l'intero algoritmo richiede tempo $O(|P| \, |Q|)$. Ecco il ciclo.

```go file=examples/F6/galois/galois.go region=left
for x := 0; x < P.N; x++ {
    least := -1
    for y := 0; y < Q.N; y++ {
        if !P.Leq[x][G[y]] {
            continue // y is not in the set {y : x ≤ G(y)}
        }
        if least == -1 || Q.Leq[y][least] {
            least = y
        }
    }
    if least == -1 {
        return nil, false // the set is empty
    }
    for y := 0; y < Q.N; y++ {
        if P.Leq[x][G[y]] && !Q.Leq[least][y] {
            return nil, false // the set has no least element
        }
    }
    F[x] = least
}
if !IsGalois(P, Q, F, G) {
    return nil, false // G is not monotone
}
```

La funzione `Closure` restituisce l'operatore di chiusura $c = G \circ F$ e la lista dei suoi elementi chiusi.

```go file=examples/F6/galois/galois.go region=closure
c = make([]int, len(F))
for x := range F {
    c[x] = G[F[x]]
    if c[x] == x {
        closed = append(closed, x)
    }
}
```

I test verificano i tre esempi di questa sezione. `TestFloor` prende gli interi da $-5$ a $5$ e i quarti $k/4$ da $-5$ a $5$, come due catene. Trova la parte intera inferiore come aggiunto destro e quella superiore come aggiunto sinistro dell'inclusione. `TestImages` prende $300$ applicazioni casuali tra insiemi con al massimo $4$ elementi, e trova $f_\ast$ e $\forall_f$ come i due aggiunti di $f^\ast$. `TestKuratowski` prende ciascuna delle $29$ topologie su $3$ punti, trova la chiusura come aggiunto sinistro dell'inclusione degli insiemi chiusi, e verifica gli assiomi di Kuratowski. `TestFixedPoints` verifica il punto 3 della @prop:adj-galois-closure per applicazioni casuali. `TestNoAdjoint` verifica che sulla catena $0 < 1 < 2$ l'applicazione costante $1$ non ha né aggiunto sinistro né aggiunto destro, poiché non conserva né l'elemento minimo né quello massimo.

::: check chk:adj-galois
1. Sia $m \colon \mathbb{Z} \to \mathbb{Z}$ la moltiplicazione per $3$. Trova l'aggiunto destro di $m$ e stabilisci se $m$ ha un aggiunto sinistro.
2. Sulla catena $0 < 1 < 2$, quali applicazioni monotone $\{0, 1, 2\} \to \{0, 1, 2\}$ hanno un aggiunto destro? Usa il duale della @prop:adj-galois-meets.
3. Per $f$ come nella @fig:adj-galois, elenca i sottoinsiemi chiusi di $\{1, 2, 3\}$ e di $\{a, b, c\}$, e verifica che $f_\ast$ non conserva l'intersezione di $\{1\}$ e $\{2\}$.
:::
