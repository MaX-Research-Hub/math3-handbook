---
title: Molti archi impongono triangoli
source: content/D11-olympiad-combinatorics/09-olympiad-graphs/03-ogr-many-edges.md
source_hash: "bdb9b062"
translator: agent
reviewed_by: ""
---

Un triangolo in un grafo è un insieme di tre vertici, uniti a due a due. Molti problemi olimpici affermano che un gruppo con abbastanza conoscenze contiene tre persone che si conoscono tutte a vicenda. Il Capitolo 6 ha dimostrato la stima fondamentale di questo tipo con un doppio conteggio (@ex:dbc-mantel). Questa sezione lo dimostra di nuovo per induzione e poi conta quanti triangoli gli archi in più impongono.

## La stima di Mantel per induzione

::: proposition prop:ogr-triangle (Mantel)
Un grafo su $n$ vertici senza triangoli ha al massimo $n^2/4$ archi.
:::

::: proof
Usiamo l'induzione su $n$, a passi di due. Un grafo su un vertice ha $0 \le 1/4$ archi, e un grafo su due vertici ha al massimo $1 = 4/4$ arco. Sia $n \ge 3$ e sia $G$ un grafo su $n$ vertici senza triangoli. Se $G$ non ha archi, non c'è niente da dimostrare. Altrimenti prendi un arco $uv$.

Nessun vertice è unito sia a $u$ sia a $v$, perché un tale vertice chiuderebbe un triangolo. Quindi i vicini di $u$ e i vicini di $v$ sono insiemi di vertici disgiunti, e $\deg(u) + \deg(v) \le n$. Gli archi incidenti a $u$ o a $v$ sono $\deg(u) + \deg(v) - 1 \le n - 1$, perché l'arco $uv$ è contato due volte. Togli $u$ e $v$. Il resto è un grafo su $n - 2$ vertici senza triangoli e, per ipotesi induttiva, ha al massimo $(n - 2)^2/4$ archi. Quindi
$$ e \le \frac{(n - 2)^2}{4} + n - 1 = \frac{n^2 - 4n + 4 + 4n - 4}{4} = \frac{n^2}{4} . $$
:::

::: lean prop:ogr-triangle
:::

Per $n$ pari la stima è raggiunta dal [[complete-bipartite-graph|grafo bipartito completo]] $K_{n/2, n/2}$. Non ha triangoli, perché le sue due parti non hanno archi interni, e un triangolo dovrebbe avere due dei suoi tre vertici nella stessa parte. La @fig:ogr-triangle-free mostra questo grafo per $n = 8$ e il passo della dimostrazione.

::: figure fig:ogr-triangle-free {fig=d11-ogr-triangle-free}
Primo riquadro: il grafo bipartito completo $K_{4,4}$, con $16 = 8^2/4$ archi e nessun triangolo. Un arco in più dentro la parte in alto (linea tratteggiata) chiude un triangolo, evidenziato in colore. Secondo riquadro: un arco $uv$ in un grafo su otto vertici senza triangoli. Nessun vertice è unito sia a $u$ sia a $v$, quindi $\deg(u) + \deg(v) \le 8$; qui la somma è 7.
:::

Mantel dimostrò la stima nel 1907. Se al posto di un triangolo si vieta una [[clique|clique]] di $r$ vertici, i grafi estremali suddividono i vertici in $r - 1$ parti quasi uguali e uniscono ogni coppia di vertici in parti diverse. Questo è il teorema di Turán, oggetto del Capitolo 8 di D3, e l'@exr:ogr-k4-free tratta il caso $r = 4$.

## Contare i triangoli

Un grafo su $n$ vertici con più di $n^2/4$ archi ha un triangolo. Con più archi ha più triangoli, e la dimostrazione della @prop:ogr-triangle mostra come contarli. Sia $t$ il numero di triangoli.

::: proposition prop:ogr-many-triangles (Triangoli da archi)
Un grafo su $n$ vertici con $m$ archi ha almeno
$$ t \ge \frac{m (4m - n^2)}{3n} $$ {#eq:ogr-many-triangles}
triangoli.
:::

::: proof
Prendi un arco $uv$. I vicini di $u$ e i vicini di $v$ sono fra gli $n$ vertici. Quindi almeno $\deg(u) + \deg(v) - n$ vertici sono vicini di entrambi, e ciascuno di essi forma un triangolo con $u$ e $v$. Somma questa quantità sugli $m$ archi. Un triangolo ha tre archi, quindi è contato tre volte:
$$ 3t \ge \sum_{uv} \bigl( \deg(u) + \deg(v) \bigr) - mn = \sum_{v} \deg(v)^2 - mn . $$
Il secondo passaggio conta ogni vertice $v$ una volta per ciascuno dei suoi $\deg(v)$ archi, come nell'@ex:dbc-mantel. I gradi hanno somma $2m$ e la loro media è $d = 2m/n$. Allora
$$ 0 \le \sum_v \bigl( \deg(v) - d \bigr)^2 = \sum_v \deg(v)^2 - 2d \cdot 2m + n d^2 = \sum_v \deg(v)^2 - \frac{4m^2}{n} . $$
Quindi $3t \ge 4m^2/n - mn = m(4m - n^2)/n$.
:::

Per $m \le n^2/4$ la stima non dice niente, in accordo con $K_{n/2, n/2}$. Oltre $n^2/4$ archi cresce rapidamente.

::: example ex:ogr-ten-people (Dieci persone, 26 amicizie)
In un gruppo di 10 persone ci sono 26 coppie di amici. Allora l'@eq:ogr-many-triangles dà
$$ t \ge \frac{26 \cdot (104 - 100)}{30} = \frac{104}{30} > 3 , $$
quindi ci sono almeno quattro terne di persone in cui ciascuna coppia è amica. La stima $n^2/4 = 25$ ne garantisce solo una.
:::

La stima non è sempre esatta, ma per alcuni grafi lo è. Un [[regular-graph|grafo regolare]] in cui ogni arco appartiene a esattamente $2d - n$ triangoli la raggiunge, perché allora entrambe le disuguaglianze della dimostrazione sono uguaglianze. Il grafo completo $K_n$ è un esempio: $m = \binom{n}{2}$, $d = n - 1$, e la stima dà $\binom{n}{3}$, il numero dei suoi triangoli. Un conteggio più preciso è oggetto dell'@exr:ogr-rademacher.

::: check chk:ogr-many-edges
1. Trova un grafo su 5 vertici con 6 archi e senza triangoli. Perché nessun grafo di questo tipo ha 7 archi?
2. Nella dimostrazione della @prop:ogr-triangle con $n = 6$, quanti archi possono toccare $u$ o $v$?
3. Calcola l'@eq:ogr-many-triangles per $K_4$ e confronta con il numero di triangoli di $K_4$.
4. Un grafo su 8 vertici ha 20 archi. Quanti triangoli garantisce la @prop:ogr-many-triangles?
:::
