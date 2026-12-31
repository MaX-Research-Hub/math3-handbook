---
title: Nuclei e teorema di Galvin
source: content/D3-graph-theory/07-list-coloring/06-lcol-galvin.md
source_hash: "8198996e"
translator: agent
reviewed_by: ""
---

Nel Capitolo 6 abbiamo colorato gli archi di un grafo bipartito $G$ con $\Delta(G)$ colori (@thm:ecol-konig). Vale lo stesso con le liste? Nel 1979 Dinitz pose questa domanda per $K_{n,n}$, come problema sulle matrici $n \times n$ con una lista di $n$ simboli in ogni cella. Galvin rispose nel 1995 [@galvin1995]. La sua dimostrazione unisce le orientazioni con gli accoppiamenti stabili di D1.

## Nuclei

::: definition def:lcol-kernel (Nucleo di un grafo orientato)
Un **nucleo** di un grafo orientato $D$ è un insieme $K$ di vertici con queste due proprietà:

- $K$ è indipendente: nessun arco unisce due vertici di $K$;
- ogni vertice fuori da $K$ è la coda di un arco la cui testa è in $K$.
:::

::: lean def:lcol-kernel
:::

::: definition def:lcol-kernel-perfect (Grafo orientato perfetto rispetto ai nuclei)
Un grafo orientato $D$ è **perfetto rispetto ai nuclei** se per ogni insieme $S$ di vertici il sottografo $D[S]$ indotto da $S$ ha un nucleo.
:::

::: lean def:lcol-kernel-perfect
:::

Non ogni grafo orientato ha un nucleo. La @fig:lcol-kernel mostra il triangolo orientato. Un nucleo può contenere al più uno dei suoi vertici, poiché due qualsiasi sono uniti da un arco. Ma ogni vertice ha un solo arco uscente, e resta sempre un vertice che non manda nessun arco verso quello scelto. Il secondo grafo ha due nuclei. Un grafo orientato privo di cicli orientati è perfetto rispetto ai nuclei (@exr:lcol-acyclic-kernel). Il Capitolo 9 studia i tornei, in cui due vertici qualsiasi sono uniti da un arco. Lì un nucleo è un vertice che riceve un arco da tutti gli altri, quindi la maggior parte dei tornei non ha nucleo.

::: figure fig:lcol-kernel {fig=d3-lcol-kernel width=0.8}
Nuclei. (a) Il triangolo orientato non ha nucleo. (b) Un ciclo orientato di lunghezza 6 con la corda da 0 a 3. L'insieme pieno $\{1, 3, 5\}$ è un nucleo: è indipendente, e da ogni vertice vuoto parte un arco verso di esso. L'insieme $\{0, 2, 4\}$ è l'altro nucleo.
:::

I nuclei danno colorazioni con liste, grazie al teorema seguente. Estende la condizione golosa $|L(v)| > \deg^{+}_D(v)$ dalle orientazioni prive di cicli orientati a tutte quelle perfette rispetto ai nuclei.

::: theorem thm:lcol-kernel-coloring (Le orientazioni perfette rispetto ai nuclei danno colorazioni con liste) {lean="none: Mathlib has no kernels of directed graphs; the proof is long"}
Sia $D$ un'orientazione perfetta rispetto ai nuclei di un grafo $G$, e sia $L$ un'assegnazione di liste con $|L(v)| > \deg^{+}_D(v)$ per ogni vertice $v$. Allora $G$ ha una $L$-colorazione.
:::

::: proof
Procediamo per induzione sul numero di vertici. Un grafo privo di vertici ha la colorazione vuota. Altrimenti prendi un colore $\alpha$ in qualche lista, e sia $S$ l'insieme dei vertici le cui liste contengono $\alpha$. L'insieme $S$ non è vuoto. Sia $K$ un nucleo di $D[S]$. Assegna a ogni vertice di $K$ il colore $\alpha$. Questo è lecito, poiché $K$ è indipendente in $D[S]$, quindi nessun arco di $G$ unisce due vertici di $K$.

Ora sia $G' = G - K$ con l'orientazione $D' = D - K$. Ogni sottografo indotto di $D'$ è un sottografo indotto di $D$, quindi $D'$ è di nuovo perfetto rispetto ai nuclei. Per $v \in S \setminus K$ sia $L'(v) = L(v) \setminus \{\alpha\}$, e per $v \notin S$ sia $L'(v) = L(v)$. Prendi $v \in S \setminus K$. Ha perso un colore. Ha perso anche almeno un arco uscente, poiché $K$ è un nucleo di $D[S]$ e da $v$ parte un arco verso $K$. Quindi $|L'(v)| > \deg^{+}_{D'}(v)$ vale ancora. Un vertice fuori da $S$ mantiene la sua lista, e il suo grado uscente non aumenta. Per induzione $G'$ ha una $L'$-colorazione. Questa colorazione non usa mai $\alpha$, perché $\alpha$ non è in nessuna lista $L'(v)$. Quindi la colorazione di $G'$ insieme al colore $\alpha$ su $K$ forma una $L$-colorazione di $G$.
:::

## Un'orientazione del grafo delle linee

Sia $G$ bipartito con lati $X$ e $Y$. Il grafo delle linee $L(G)$ del Capitolo 6 (@def:ecol-line-graph) ha gli archi di $G$ come vertici, e due archi sono adiacenti se condividono un estremo. Vogliamo un'orientazione perfetta rispetto ai nuclei di $L(G)$ con gradi uscenti piccoli. Prendi una colorazione propria $c$ degli archi di $G$ con i colori $1, \dots, \Delta$, che esiste per il @thm:ecol-konig. Due archi adiacenti $e$ e $f$ condividono esattamente un estremo. Orientiamo così:

- se condividono un estremo $x \in X$, si va dall'arco con il colore minore a quello con il colore maggiore;
- se condividono un estremo $y \in Y$, si va dall'arco con il colore maggiore a quello con il colore minore.

Chiamiamo questa orientazione $D_c$. Un arco $e = xy$ con colore $i$ ha al più $\Delta - i$ archi in $x$ con un colore maggiore, e al più $i - 1$ archi in $y$ con un colore minore. Quindi
$$ \deg^{+}_{D_c}(e) \le (\Delta - i) + (i - 1) = \Delta - 1 . $$

::: lemma lem:lcol-stable-kernel (Gli accoppiamenti stabili sono nuclei) {lean="none: needs stable matchings and kernels; the proof is long"}
L'orientazione $D_c$ è perfetta rispetto ai nuclei.
:::

::: proof
Sia $S$ un insieme di archi di $G$. Troviamo un nucleo di $D_c[S]$ con un accoppiamento stabile (@def:stable-matching). Gli elementi di $X$ fanno le proposte e gli elementi di $Y$ ricevono. Ogni $x$ ordina gli archi di $S$ incidenti in $x$ per colore, dal più grande al più piccolo. Ogni $y$ ordina gli archi di $S$ incidenti in $y$ per colore, dal più piccolo al più grande. In D1 i due lati hanno la stessa dimensione e le liste sono complete. Quindi aggiungi nuovi elementi al lato più piccolo finché i due lati hanno la stessa dimensione. Poi ogni elemento mette in fondo alla sua lista gli elementi dell'altro lato che non ha ancora ordinato. Per il @thm:gale-shapley esiste un accoppiamento stabile $M$. Sia $K$ l'insieme degli archi di $S$ in $M$.

L'insieme $K$ è un accoppiamento, quindi due suoi archi non hanno mai un estremo in comune, e $K$ è indipendente in $D_c[S]$. Sia $e = xy$ un arco di $S$ fuori da $K$. Poiché $M$ è stabile, $(x, y)$ non è una coppia bloccante, quindi $x$ preferisce il suo compagno a $y$, oppure $y$ preferisce il suo compagno a $x$. Nel primo caso, $y$ è nella prima parte della lista di $x$, quindi in quella lista il compagno di $x$ viene prima di $y$. Così il compagno dà un arco $f$ di $S$ incidente in $x$ con un colore maggiore di $e$. Allora $f \in K$, e $D_c$ ha l'arco da $e$ a $f$. Il secondo caso è analogo, con un arco di $K$ incidente in $y$ con un colore minore. Quindi $K$ è un nucleo di $D_c[S]$.
:::

## Il teorema di Galvin

::: definition def:lcol-list-chromatic-index (Indice cromatico con liste)
L'**indice cromatico con liste** $\operatorname{ch}'(G)$ di un grafo $G$ è il più piccolo $k$ tale che per ogni assegnazione di liste di dimensione $k$ agli archi, gli archi hanno una colorazione propria con colori presi dalle loro liste. Così $\operatorname{ch}'(G) = \operatorname{ch}(L(G))$.
:::

::: lean def:lcol-list-chromatic-index
:::

Liste uguali mostrano che $\operatorname{ch}'(G) \ge \chi'(G) \ge \Delta(G)$.

::: theorem thm:lcol-galvin (Teorema di Galvin) {lean="none: rests on kernels and stable matchings; the proof is long"}
Ogni grafo bipartito $G$ soddisfa $\operatorname{ch}'(G) = \Delta(G)$.
:::

::: proof
La stima dal basso $\operatorname{ch}'(G) \ge \Delta(G)$ vale per ogni grafo. Per la stima dall\'alto, prendi $c$ e $D_c$ come sopra. Per il @lem:lcol-stable-kernel, $D_c$ è un'orientazione perfetta rispetto ai nuclei di $L(G)$ con gradi uscenti al più $\Delta - 1$. Liste di dimensione $\Delta$ sono più lunghe di questi gradi uscenti, quindi il @thm:lcol-kernel-coloring dà una colorazione da esse.
:::

La @fig:lcol-galvin mostra l'orientazione per $K_{3,3}$. La dimostrazione del @thm:lcol-kernel-coloring è un algoritmo, e il lemma trova ogni nucleo.

::: figure fig:lcol-galvin {fig=d3-lcol-galvin width=0.8}
L'orientazione di Galvin per $K_{3,3}$. (a) Una colorazione propria degli archi con i colori 1, 2, 3. (b) Il grafo delle linee, con l'arco $x_i y_j$ nella riga $i$ e colonna $j$. In una riga le frecce vanno verso i colori maggiori, e in una colonna verso i minori, quindi ogni vertice ha grado uscente 2. I tre vertici con il colore 3 sono pieni. Formano un nucleo, che è l'accoppiamento stabile in cui ogni $x_i$ preferisce i colori maggiori e ogni $y_j$ i minori.
:::

::: algorithm alg:lcol-galvin (Colorazione propria con liste di Galvin)
Input: un grafo bipartito $G$ e una lista di dimensione $\Delta$ per ogni arco.

1. colora gli archi con $1, \dots, \Delta$ con l'@alg:ecol-bipartite, e sia $D_c$ l'orientazione sopra
2. finché qualche arco non ha un colore, prendi un colore $\alpha$ dalla sua lista
3. sia $S$ l'insieme degli archi senza colore le cui liste contengono $\alpha$
4. trova un accoppiamento stabile di $S$ in cui ogni $x$ preferisce i colori maggiori e ogni $y$ i minori, e assegna a questi archi il colore $\alpha$
5. togli $\alpha$ dalle liste degli altri archi di $S$
:::

In `examples/D3/listcolor` la funzione `Galvin` esegue questo ciclo, e la funzione `Kernel` trova l'accoppiamento stabile con il programma di D1 in `examples/D1/galeshapley`:

```go file=examples/D3/listcolor/listcolor.go region=galvin
a := 0 // a color in the list of some edge without a color
for i := range edges {
    if col[i] == 0 && len(lists[i]) > 0 {
        a = lists[i][0]
        break
    }
}
if a == 0 {
    break
}
var S [][2]int // the edges without a color that have a in their lists
for i, e := range edges {
    if col[i] == 0 && contains(lists[i], a) {
        S = append(S, e)
    }
}
for _, e := range Kernel(left, c, S) { // a kernel of S gets the color a
    if e[0] > e[1] {
        e[0], e[1] = e[1], e[0]
    }
    col[index[e]] = a
}
for _, e := range S { // the rest of S loses a
    if i := index[e]; col[i] == 0 {
        lists[i] = without(lists[i], a)
    }
}
```

I test verificano il risultato su grafi bipartiti casuali con liste casuali di dimensione $\Delta$. Ogni giro colora almeno un arco, quindi ci sono al più $m$ esecuzioni di Gale e Shapley.

Per $K_{n,n}$ il teorema risponde alla domanda di Dinitz: ogni matrice $n \times n$ con liste di dimensione $n$ ha una scelta in cui i simboli di ogni riga e di ogni colonna sono tutti diversi, come in un quadrato latino. L'articolo di Galvin tratta anche i multigrafi bipartiti [@galvin1995].

## La congettura della colorazione con liste

Il teorema di Galvin dice che $\operatorname{ch}'(G) = \chi'(G)$ per i grafi bipartiti. Non si conosce alcun grafo per cui i due numeri differiscano.

::: remark rem:lcol-list-conjecture (La congettura della colorazione con liste)
Ogni multigrafo $G$ soddisfa $\operatorname{ch}'(G) = \chi'(G)$.
:::

La congettura è aperta. Con il teorema di Vizing (@thm:ecol-vizing) darebbe $\operatorname{ch}'(G) \le \Delta(G) + 1$ per ogni grafo semplice, e nemmeno questa stima più debole è dimostrata. Per i vertici il divario può essere grande (@thm:lcol-bipartite-not-choosable), ma per i grafi delle linee non si conosce alcun divario.

::: check chk:lcol-galvin
1. Trova un nucleo del cammino orientato $1 \to 2 \to 3 \to 4$. È unico?
2. Nell'orientazione $D_c$, perché dal vertice di colore $\Delta$ non esce alcun arco dovuto al suo estremo in $X$?
3. Perché la dimostrazione del @thm:lcol-kernel-coloring ha bisogno di un nucleo di $D[S]$, e non di un nucleo di $D$?
:::
