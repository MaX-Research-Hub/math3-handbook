---
title: Re e punteggi
source: content/D3-graph-theory/09-directed-graphs/04-dig-kings-scores.md
source_hash: "1f8b8e79"
translator: agent
reviewed_by: ""
---

Un torneo classifica i suoi giocatori, ma spesso nessuna classifica è equa: in un ciclo orientato di lunghezza 3 ogni giocatore ne batte uno e ne perde contro uno. In questa sezione ci chiediamo che cosa possono dire i punteggi. Un giocatore con il maggior numero di vittorie è vicino a tutti, e le liste possibili dei punteggi hanno un criterio semplice.

## Re

::: definition def:dig-king (Re)
Un **re** di un torneo $T$ è un vertice $v$ che raggiunge ogni altro vertice lungo un cammino orientato di lunghezza al più 2. Quindi per ogni $w \ne v$, oppure $v \to w$, oppure $v \to x \to w$ per qualche vertice $x$.
:::

::: lean def:dig-king
:::

H. G. Landau nel 1953 studiò l'ordine di beccata delle galline [@landau1953]. Notò che la gallina con il maggior numero di vittorie è sempre un re.

::: theorem thm:dig-landau-king (Teorema del re di Landau)
In ogni torneo, un vertice di punteggio massimo è un re.
:::

::: proof
Sia $v$ un vertice di punteggio massimo e sia $w \ne v$ un vertice che $v$ non batte, quindi $w \to v$. Supponi che nessun vertice battuto da $v$ batta $w$. Allora $w$ batte ogni vertice battuto da $v$, e batte anche $v$. Quindi $s(w) \ge s(v) + 1$, in contraddizione con la scelta di $v$. Quindi $v \to x \to w$ per un certo $x$.
:::

::: lean thm:dig-landau-king
:::

La @fig:dig-king mostra i cammini da un re. Un torneo può avere molti re: nel ciclo orientato di lunghezza 3 tutti e tre i vertici sono re. Un vertice che batte tutti gli altri è l'unico re. Se nessun vertice batte tutti gli altri, ci sono almeno tre re (@exr:dig-three-kings).

::: figure fig:dig-king {fig=d3-dig-king width=0.62}
Un torneo con sei vertici. Il re $v$ ha il punteggio massimo, 3. Batte $a$, $b$ e $c$ lungo gli archi spessi, e raggiunge $d$ ed $e$, che battono $v$, lungo i cammini tratteggiati $v \to a \to d$ e $v \to b \to e$. Gli altri archi sono sottili.
:::

## Successioni di punteggi

::: definition def:dig-score-sequence (Successione di punteggi)
La **successione di punteggi** di un torneo con $n$ vertici è la lista dei suoi punteggi in ordine crescente, $s_1 \le s_2 \le \dots \le s_n$.
:::

::: lean def:dig-score-sequence
:::

I punteggi soddisfano una condizione necessaria semplice. Qualsiasi $k$ vertici giocano $\binom{k}{2}$ partite tra loro, e ciascuna di queste partite assegna un punto a uno dei $k$. Quindi la somma dei $k$ punteggi più piccoli è almeno $\binom{k}{2}$. Landau dimostrò che questa condizione è sufficiente.

::: theorem thm:dig-landau-scores (Teorema di Landau sulle successioni di punteggi) {lean="none: Mathlib has no tournaments and no score sequences; the proof is long"}
Gli interi $0 \le s_1 \le s_2 \le \dots \le s_n$ sono la successione di punteggi di un torneo esattamente quando
$$ \sum_{i=1}^{k} s_i \ge \binom{k}{2} \quad \text{per } k = 1, \dots, n, \quad \text{con l'uguaglianza per } k = n . $$ {#eq:dig-landau}
:::

::: proof
Abbiamo mostrato sopra che la condizione è necessaria. Viceversa, supponi che gli $s_i$ soddisfino l'@eq:dig-landau e prendi i vertici $1, \dots, n$. Cerchiamo un'orientazione di $K_n$ in cui il vertice $i$ vinca esattamente $s_i$ partite. Costruisci un grafo bipartito $H$. Il suo lato $X$ ha un vertice per ogni coppia $\{u, v\}$ dei vertici, una partita. Il suo lato $Y$ ha $s_v$ copie di ogni vertice $v$. Una partita $\{u, v\}$ è adiacente a tutte le copie di $u$ e a tutte le copie di $v$.

Verifichiamo la condizione di Hall (@thm:hall) per $X$. Sia $S$ un insieme di partite e sia $U$ l'insieme dei vertici che vi giocano, con $\lvert U \rvert = k$. I vicini di $S$ sono tutte le copie dei vertici di $U$, quindi
$$ \lvert N(S) \rvert = \sum_{v \in U} s_v \ge s_1 + \dots + s_k \ge \binom{k}{2} \ge \lvert S \rvert . $$
La prima disuguaglianza vale perché $s_1, \dots, s_k$ sono i $k$ valori più piccoli, e l'ultima perché le partite di $S$ sono coppie dentro $U$. Quindi $H$ ha un accoppiamento che copre $X$. Entrambi i lati hanno $\binom{n}{2}$ vertici, per l'uguaglianza con $k = n$, quindi l'accoppiamento copre anche $Y$. Il vincitore di ogni partita sia il vertice con una cui copia la partita è accoppiata. Allora il vertice $v$ vince esattamente le $s_v$ partite accoppiate alle sue copie.
:::

Il criterio richiede solo di ordinare i punteggi e di scorrerli una volta. La funzione `Landau` in `examples/D3/digraph` lo fa, e il test la prova su tutti i tornei con al più sei vertici.

```go file=examples/D3/digraph/digraph.go region=landau
s = slices.Sorted(slices.Values(s))
sum := 0
for k, x := range s {
    sum += x
    if sum < (k+1)*k/2 { // the k+1 smallest scores
        return false
    }
}
n := len(s)
return sum == n*(n-1)/2
```

La condizione dice che la successione di punteggi sta sopra la scala $0, 1, \dots, n - 1$ del torneo transitivo, in senso di somme parziali. La @fig:dig-landau mostra le quattro successioni di punteggi con quattro vertici. Un torneo è forte esattamente quando ogni somma parziale con $k < n$ è strettamente maggiore di $\binom{k}{2}$ (@exr:dig-strong-scores).

::: figure fig:dig-landau {fig=d3-dig-landau width=0.9}
Le quattro successioni di punteggi dei tornei con quattro vertici, disegnate come colonne di altezze $s_1, \dots, s_4$. Il profilo tratteggiato è la scala $0, 1, 2, 3$ del torneo transitivo. Le somme parziali di ogni successione sono almeno quelle della scala, e i totali sono tutti 6.
:::

## Triangoli ciclici e pezzi transitivi

I punteggi contano anche i cicli orientati di lunghezza 3, i [triangoli ciclici]{.idx}. Tre vertici formano o un triangolo ciclico o un torneo transitivo, e uno transitivo ha esattamente un vertice che batte gli altri due. Un vertice $v$ batte entrambi i vertici di esattamente $\binom{s(v)}{2}$ coppie. Quindi il numero di triangoli ciclici è
$$ \binom{n}{3} - \sum_{v} \binom{s(v)}{2} . $$ {#eq:dig-cyclic-triangles}
Per convessità la somma è minima quando i punteggi sono il più uguali possibile, quindi la successione di punteggi dice quanto un torneo è lontano da una classifica.

Ogni torneo con $n$ vertici contiene un torneo transitivo con $1 + \lfloor \log_2 n \rfloor$ vertici. Infatti qualche vertice $v$ ha punteggio almeno $(n - 1)/2$, la media, quindi batte almeno $\lfloor n/2 \rfloor$ vertici. Prendi $v$ e, per induzione, un torneo transitivo tra i vertici battuti da $v$. La stima è dell'ordine giusto. Un torneo casuale, con ogni partita decisa da una moneta equilibrata, contiene in media
$$ \binom{n}{k} \, k! \, 2^{-\binom{k}{2}} < \left(n \, 2^{-(k-1)/2}\right)^{k} $$
tornei transitivi con $k$ vertici. Per $k \ge 2 \log_2 n + 2$ questo è minore di 1, quindi per il principio del primo momento (@prop:dp-first-moment) qualche torneo non ne ha nessuno.

::: check chk:dig-kings-scores
1. $(0, 2, 2, 2)$ è una successione di punteggi? E $(0, 0, 3, 3)$?
2. Trova i re del torneo su $\{1, 2, 3, 4\}$ in cui 1 batte tutti gli altri e $2 \to 3 \to 4 \to 2$.
3. Usa l'@eq:dig-cyclic-triangles per contare i triangoli ciclici di un torneo con cinque vertici con tutti i punteggi uguali a 2.
:::
