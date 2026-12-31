---
title: "Verso l'infinito"
source: content/G17-geometric-group-theory/05-ends-of-groups/01-gend-opening.md
source_hash: "e306871e"
translator: agent
reviewed_by: ""
---

Sia $X$ un grafo con vertici $V$, e sia $K \subseteq V$ un insieme finito. Scrivi $X \setminus K$ per il grafo che si ottiene eliminando i vertici di $K$ e tutti i lati che li toccano. Si spezza in componenti, e consideriamo ogni componente come il suo insieme di vertici. Alcune sono finite e alcune sono infinite. Ci chiediamo quante siano infinite.

::: example ex:gend-first (Tre gruppi)
**Gli interi.** Sia $X$ il grafo di Cayley di $\mathbb{Z}$ con il generatore $1$, e sia $K = \{ -n, \dots, n \}$. Allora $X \setminus K$ ha due componenti, i numeri maggiori di $n$ e i numeri minori di $-n$. Ogni insieme finito è contenuto in un $K$ così. Quindi un insieme finito non lascia mai più di due componenti infinite.

**Il reticolo del piano.** Sia $X$ il grafo di Cayley di $\mathbb{Z}^2$, e sia $K$ il quadrato $[-n, n]^2$ di punti. Fuori da $K$ puoi camminare attorno al quadrato, quindi $X \setminus K$ è connesso. Per l'anello $K = \{ (p, q) : \max(|p|, |q|) = n \}$ ci sono due componenti, ma una di esse è l'interno dell'anello, ed è finito.

**Il gruppo libero.** Sia $X$ il grafo di Cayley di $F_2$ con la base $a, b$, che è l'albero $T_4$. Sia $K = B(n)$. Per ogni elemento $g$ di lunghezza $n + 1$, gli elementi la cui parola ridotta inizia con $g$ formano una componente, e ogni elemento esterno a $B(n)$ appartiene a una di queste. Ci sono $4 \cdot 3^n$ parole ridotte di lunghezza $n + 1$, quindi ci sono $4 \cdot 3^n$ componenti infinite.
:::

L'albero ha infinite estremità, poiché il numero $4 \cdot 3^n$ non è limitato. Un gruppo potrebbe lasciare esattamente tre componenti infinite, per ogni insieme finito sufficientemente grande? Un grafo può farlo: unisci tre raggi in un punto. Ma un grafo di Cayley ha lo stesso aspetto da ogni suo vertice, e la @fig:gend-three mostra perché questo esclude il numero $3$.

::: figure fig:gend-three {fig=g17-gend-three width=0.95}
Tre estremità ne danno un quarto. A sinistra un insieme finito $K$ lascia tre componenti infinite. A destra un elemento $g$ del gruppo sposta $K$ lontano nella prima componente $C$, che è la parte a destra della linea tratteggiata. Attorno a $gK$ ci sono di nuovo tre componenti infinite. Una di esse contiene $K$, e le altre due, $D_1$ e $D_2$, stanno in $C$. Quindi $K$ e $gK$ insieme lasciano almeno quattro.
:::

::: example ex:gend-generators (Altri generatori)
Prendi $\mathbb{Z}$ con i generatori $1$ e $2$. Ora l'eliminazione del vertice $0$ non separa il grafo, poiché il lato da $-1$ a $1$ resta. L'eliminazione di $\{ 0, 1 \}$ lo fa, e intervalli più grandi lasciano due componenti infinite come prima. Quindi un singolo insieme $K$ dice poco. Ciò che conta è il comportamento per tutti gli insiemi finiti sufficientemente grandi.
:::

Nelle Sezioni 5.2-5.4 togliamo insiemi finiti di vertici, poiché questo si adatta alla metrica. Dalla Sezione 5.5 in poi togliamo insiemi finiti di lati, poiché i lati sono più facili da contare. In un grafo localmente finito tutti e due i modi vedono le stesse estremità: un insieme finito di vertici ha solo un numero finito di lati, e un insieme finito di lati ha solo un numero finito di estremi.

::: check chk:gend-opening
1. Quante componenti infinite ha il grafo di Cayley di $\mathbb{Z}$ con i generatori $1$ e $3$ dopo aver eliminato $0$, $1$ e $2$?
2. Elimina un vertice dal grafo di Cayley di $\mathbb{Z}/2 * \mathbb{Z}/3$ (@exr:wmet-triangle-tree). Quante componenti restano?
3. Trova un insieme finito di vertici del grafo di Cayley di $\mathbb{Z}^2$ la cui eliminazione lascia esattamente cinque componenti.
:::
