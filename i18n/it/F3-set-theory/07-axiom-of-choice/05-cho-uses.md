---
title: Il lemma di Zorn in azione
source: content/F3-set-theory/07-axiom-of-choice/05-cho-uses.md
source_hash: "84330300"
translator: agent
reviewed_by: ""
---

Questa sezione applica il lemma di Zorn tre volte. Ogni dimostrazione ha la stessa struttura. Si ordina una famiglia di oggetti parziali per inclusione, si dimostra che l'unione di una catena è ancora un oggetto parziale e si dimostra che un oggetto parziale massimale è completo.

## Estensioni lineari

Un'estensione lineare di un ordine parziale $\le$ su un insieme $A$ è un ordine totale $\preceq$ su $A$ che lo contiene: $x \le y$ implica $x \preceq y$. Per gli insiemi finiti l'algoritmo seguente ne costruisce una senza scelta.

::: algorithm alg:cho-linear-extension (Un'estensione lineare di un insieme parzialmente ordinato finito)
1. dati: un insieme parzialmente ordinato finito $(A, \le)$
2. poni $L$ uguale alla lista vuota
3. finché qualche elemento di $A$ non è in $L$: aggiungi a $L$ un elemento minimale tra gli elementi non in $L$
4. restituisci $L$
:::

Ogni insieme parzialmente ordinato finito non vuoto ha un elemento minimale, quindi il passo 3 trova sempre un elemento. Se $x < y$, allora $y$ non è minimale finché $x$ è presente, quindi $x$ viene prima. Il pacchetto `examples/F3/zorn` prende il punto minimale più piccolo a ogni passo, così il risultato è lo stesso a ogni esecuzione:

```go file=examples/F3/zorn/zorn.go region=linext
left := make([]bool, p.N) // the points not yet listed
for x := range left {
    left[x] = true
}
var out []int
for len(out) < p.N {
    for x := 0; x < p.N; x++ {
        if left[x] && minimalIn(p, left, x) {
            out = append(out, x) // x is minimal among the points left
            left[x] = false
            break
        }
    }
}
return out
```

La @fig:cho-szpilrajn mostra il risultato sui divisori di $12$. Lo stesso pacchetto conta le estensioni lineari di un insieme parzialmente ordinato con $n$ elementi, lavorando sugli insiemi chiusi verso il basso, che sono al più $2^n$. I divisori di $12$ ne hanno $5$. Per gli insiemi infiniti, il lemma di Zorn sostituisce il ciclo.

::: figure fig:cho-szpilrajn {fig=f3-cho-szpilrajn width=0.55}
I divisori di $12$ ordinati per divisibilità, e l'estensione lineare $1, 2, 3, 4, 6, 12$ che l'@alg:cho-linear-extension dà. L'ordine di divisibilità ha in tutto $5$ estensioni lineari.
:::

::: theorem thm:cho-szpilrajn (Teorema di estensione di Szpilrajn)
Supponi l'assioma della scelta. Ogni ordine parziale su un insieme $A$ ha un'estensione lineare.
:::

::: proof
Sia $R$ un ordine parziale su $A$. Sia $P$ l'insieme degli ordini parziali su $A$ che contengono $R$, ordinato per inclusione. Contiene $R$. Sia $C$ una catena non vuota in $P$ e sia $S = \bigcup C$. Due qualsiasi coppie di $S$ appartengono a un elemento di $C$, poiché $C$ è una catena. Quindi $S$ è riflessivo, antisimmetrico e transitivo, e $S \in P$ è un maggiorante di $C$. Per il lemma di Zorn, $P$ ha un elemento massimale $M$.

Supponiamo che $M$ non sia totale. Prendiamo $a$, $b$ tali che né $a \mathrel{M} b$ né $b \mathrel{M} a$. Sia

$$
M' = M \cup \{(x, y) : x \mathrel{M} a \text{ e } b \mathrel{M} y\}.
$$

Allora $M'$ contiene $(a, b)$, quindi è più grande di $M$. L'@exr:cho-szpilrajn-step ti chiede di verificare che $M'$ sia un ordine parziale. Questo contraddice la massimalità di $M$. Quindi $M$ è totale, ed è un'estensione lineare di $R$.
:::

::: lean thm:cho-szpilrajn
:::

Edward Szpilrajn dimostrò il teorema nel 1930 [@szpilrajn1930].

## Carattere finito

Molte famiglie di insiemi hanno questa forma: un insieme appartiene alla famiglia esattamente quando vi appartiene ogni sua parte finita.

::: definition def:cho-finite-character (Carattere finito)
Una famiglia $\mathcal{F}$ di insiemi ha **carattere finito** se, per ogni insieme $X$, $X \in \mathcal{F}$ se e solo se ogni sottoinsieme finito di $X$ è in $\mathcal{F}$.
:::

::: lean def:cho-finite-character
:::

Le catene di un insieme parzialmente ordinato formano una famiglia di carattere finito, poiché un insieme è una catena quando lo è ogni sottoinsieme con due elementi. Lo stesso vale per gli insiemi indipendenti di un grafo e per gli insiemi linearmente indipendenti di uno spazio vettoriale. Una famiglia non vuota di carattere finito contiene $\emptyset$, poiché $\emptyset$ è un sottoinsieme finito di ogni suo elemento.

::: proposition prop:cho-tukey (Lemma di Tukey)
Supponi l'assioma della scelta. Ogni famiglia non vuota di carattere finito ha un elemento massimale rispetto all'inclusione.
:::

Chiamiamo questo enunciato **lemma di Tukey**.

::: proof
Ordina $\mathcal{F}$ per inclusione. La catena vuota ha come maggiorante $\emptyset \in \mathcal{F}$. Sia $C$ una catena non vuota in $\mathcal{F}$ e sia $U = \bigcup C$. Un sottoinsieme finito $\{u_1, \dots, u_k\}$ di $U$ ha ogni $u_j$ in qualche $X_j \in C$. Gli insiemi $X_1, \dots, X_k$ sono annidati, quindi il più grande di essi contiene tutti gli $u_j$. Quindi ogni sottoinsieme finito di $U$ è un sottoinsieme di un elemento di $C$, ed è in $\mathcal{F}$ per carattere finito. Quindi $U \in \mathcal{F}$. Per il lemma di Zorn, $\mathcal{F}$ ha un elemento massimale.
:::

::: lean prop:cho-tukey
:::

::: proposition prop:cho-hausdorff (Principio di massimalità di Hausdorff)
Supponi l'assioma della scelta. In ogni insieme parzialmente ordinato, ogni catena è un sottoinsieme di una catena massimale.
:::

Chiamiamo questo enunciato **principio di massimalità di Hausdorff**.

::: proof
Sia $C$ una catena in $P$. Sia $\mathcal{F}$ la famiglia degli insiemi $X \subseteq P \setminus C$ tali che $C \cup X$ sia una catena. Contiene $\emptyset$ e ha carattere finito, poiché $C \cup X$ è una catena quando $C \cup X_0$ è una catena per ogni $X_0 \subseteq X$ finito. Per il lemma di Tukey, $\mathcal{F}$ ha un elemento massimale $X$, e $C \cup X$ è una catena massimale che contiene $C$.
:::

::: lean prop:cho-hausdorff
:::

::: example ex:cho-independent-set (Un insieme indipendente massimale)
Un insieme di vertici di un grafo è indipendente se nessun arco collega due dei suoi vertici. Un insieme è indipendente se e solo se lo è ogni sottoinsieme con due elementi, quindi gli insiemi indipendenti hanno carattere finito. Per il lemma di Tukey, ogni grafo ha un insieme indipendente massimale. Per un grafo finito, il ciclo goloso dell'@alg:cho-maximal-chain con «non adiacente» al posto di «confrontabile» ne trova uno senza scelta.
:::

Hausdorff enunciò il principio di massimalità nel 1914, nel suo libro di teoria degli insiemi [@hausdorff1914]. Kuratowski diede un principio di massimalità per famiglie di insiemi nel 1922 [@kuratowski1922], e Zorn propose il suo principio per le dimostrazioni in algebra nel 1935 [@zorn1935]. Tukey usò il nome «lemma di Zorn» nel suo libro del 1940 [@tukey1940].

## Basi degli spazi vettoriali {#sec:cho-hamel link=A2}

Il Capitolo 1 di A2 dimostra che ogni spazio vettoriale ha una base, assumendo il lemma di Zorn come assioma. Il lemma di Tukey dà la stessa dimostrazione in due righe. Sia $V$ uno spazio vettoriale su un campo $F$. Un insieme $S \subseteq V$ è linearmente indipendente se e solo se ogni suo sottoinsieme finito lo è, poiché una relazione lineare usa un numero finito di vettori. Quindi gli insiemi indipendenti hanno carattere finito, e il lemma di Tukey dà un insieme indipendente massimale $B$. Se un vettore $v$ fosse fuori dal sottospazio generato da $B$, allora $B \cup \{v\}$ sarebbe indipendente e più grande. Quindi $B$ genera $V$, e $B$ è una base.

Quando $\mathbb{R}$ è visto come spazio vettoriale su $\mathbb{Q}$, A2 chiama una base di questo tipo base di Hamel. Il Capitolo 6 ne determina la cardinalità. Ogni numero reale è una combinazione finita di elementi di $B$ con coefficienti razionali, quindi $\mathfrak{c} \le |B| \cdot \aleph_0$ per il @thm:crd-union-bound. Poiché $B$ è infinito, la @prop:crd-max dà $|B| = \mathfrak{c}$. La base esiste, ma nessuno può elencarla: la sua esistenza deriva dalla scelta.

::: check chk:cho-uses
1. Esegui l'@alg:cho-linear-extension sull'insieme $\{a, b, c, d\}$ con $a < c$, $b < c$ e $b < d$. Quante estensioni lineari ha questo ordine?
2. La famiglia dei sottoinsiemi finiti di $\omega$ ha carattere finito? La famiglia degli insiemi con al più $3$ elementi?
3. Quali catene massimali della @fig:cho-chain contengono la catena $\emptyset \subseteq \{1\}$?
:::
