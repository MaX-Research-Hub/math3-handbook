---
title: Connettività forte
source: content/D3-graph-theory/09-directed-graphs/02-dig-strong.md
source_hash: "c54b1938"
translator: agent
reviewed_by: ""
---

In un grafo, $u$ raggiunge $v$ esattamente quando $v$ raggiunge $u$. In un grafo orientato questo non vale, e il grafo si divide in pezzi tra i quali ci si muove in una sola direzione.

## Componenti forti

::: definition def:dig-strongly-connected (Grafo orientato fortemente connesso)
Un grafo orientato è **fortemente connesso**, o [forte]{.idx}, se ogni vertice raggiunge ogni altro vertice.
:::

::: lean def:dig-strongly-connected
:::

Scrivi $u \sim v$ quando $u$ raggiunge $v$ e $v$ raggiunge $u$. Questa relazione è riflessiva e simmetrica. È transitiva, poiché i cammini da $u$ a $v$ e da $v$ a $w$ formano una passeggiata da $u$ a $w$, che contiene un cammino. Quindi $\sim$ è una relazione di equivalenza.

::: definition def:dig-strong-component (Componente forte)
Le **componenti forti** di un grafo orientato $D$ sono i sottografi di $D$ indotti dalle classi della relazione $\sim$.
:::

::: lean def:dig-strong-component
:::

Ogni componente forte è forte. Un cammino tra due vertici di una classe resta nella classe, poiché ogni vertice su di esso raggiunge entrambi gli estremi ed è raggiunto da entrambi. Un vertice che non appartiene a nessun ciclo orientato è da solo una componente forte.

::: definition def:dig-condensation (Condensazione)
La **condensazione** di un grafo orientato $D$ ha un vertice per ogni componente forte di $D$. Ha un arco dalla componente $C$ alla componente $C'$ quando $C \ne C'$ e $D$ ha un arco da un vertice di $C$ a un vertice di $C'$.
:::

::: lean def:dig-condensation
:::

::: theorem thm:dig-condensation (La condensazione è aciclica)
La condensazione di ogni grafo orientato è un grafo orientato aciclico.
:::

::: proof
Supponi che la condensazione abbia un ciclo orientato $C_1, C_2, \dots, C_k, C_1$ con $k \ge 2$. Prendi $u \in C_1$ e $v \in C_2$. L'arco da $C_1$ a $C_2$ e i cammini all'interno delle componenti danno una passeggiata da $u$ a $v$. Proseguendo lungo il ciclo si ottiene una passeggiata da $v$ di nuovo a $u$. Quindi $u \sim v$, e $C_1 = C_2$, una contraddizione.
:::

::: lean thm:dig-condensation
:::

Quindi ogni grafo orientato è un grafo orientato aciclico di componenti forti, come nella @fig:dig-condensation. Per il @thm:dig-topological-order la condensazione ha una componente sorgente, in cui non entra alcun arco, e una componente pozzo, da cui non esce alcun arco. Un grafo orientato è forte esattamente quando la sua condensazione ha un solo vertice.

::: figure fig:dig-condensation {fig=d3-dig-condensation width=0.9}
Primo riquadro: un grafo orientato con nove vertici con le sue tre componenti forti evidenziate. Secondo riquadro: la sua condensazione, con un vertice per ogni componente. La componente $A$ è una sorgente e $C$ è un pozzo.
:::

## Algoritmo di Tarjan

R. Tarjan trovò le componenti forti con una sola visita in profondità nel 1972 [@tarjan1972]. La visita in profondità su un grafo orientato funziona come in D1 (@alg:dfs), ma segue gli archi solo in avanti, dalla coda alla testa. Numera i vertici $1, 2, \dots$ nell'ordine in cui la visita li raggiunge per la prima volta, e chiama questo numero $\operatorname{index}(v)$. La visita mantiene anche una pila dei vertici raggiunti ma non ancora inseriti in una componente.

::: algorithm alg:dig-tarjan (Componenti forti con visita in profondità)
Input: un grafo orientato $D$. Per ogni vertice $v$ non ancora raggiunto, chiama $\operatorname{visit}(v)$:

1. assegna a $v$ l'indice successivo, poni $\operatorname{low}(v) = \operatorname{index}(v)$ e metti $v$ sulla pila
2. per ogni arco $vw$: se $w$ non è ancora stato raggiunto, chiama $\operatorname{visit}(w)$ e poni $\operatorname{low}(v) = \min(\operatorname{low}(v), \operatorname{low}(w))$; altrimenti se $w$ è sulla pila, poni $\operatorname{low}(v) = \min(\operatorname{low}(v), \operatorname{index}(w))$
3. se $\operatorname{low}(v) = \operatorname{index}(v)$: estrai dalla pila fino a $v$ e restituisci i vertici estratti come una componente forte
:::

Il numero $\operatorname{low}(v)$ è l'indice più piccolo che la visita può vedere dai vertici sotto $v$ con un arco a un vertice sulla pila. La visita raggiunge per la prima volta i vertici di una componente forte $C$ in uno di essi, che chiamiamo la [radice]{.idx} di $C$. Mentre $\operatorname{visit}(r)$ viene eseguita per la radice $r$, ogni altro vertice di $C$ può essere raggiunto da $r$ attraverso vertici non ancora raggiunti. Quindi ogni vertice di $C$ è raggiunto all'interno di $\operatorname{visit}(r)$, come discendente di $r$ nell'albero della visita.

::: proposition prop:dig-tarjan (L'algoritmo di Tarjan è corretto) {lean="none: a statement about Tarjan's algorithm, and Mathlib has no model of it"}
Il Passo 3 restituisce esattamente le componenti forti di $D$. Un vertice $v$ viene estratto come ultimo vertice di una componente esattamente quando $v$ è la radice della sua componente, e i vertici estratti con esso sono gli altri vertici della componente.
:::

::: proof
Procediamo per induzione sull'ordine in cui le chiamate raggiungono il Passo 3, e assumiamo l'enunciato per le chiamate precedenti. Allora ogni vertice $u$ sulla pila appartiene a una componente la cui radice si trova in una chiamata non ancora conclusa. Infatti se la chiamata della radice fosse conclusa, avrebbe estratto tutta la componente, con $u$.

Supponi che $\operatorname{visit}(v)$ raggiunga il Passo 3. Supponi prima che $v$ non sia una radice, e sia $r$ la radice della sua componente. Un cammino da $v$ a $r$ esce dal sottoalbero di $v$, poiché $r$ è stato raggiunto prima di $v$. Sia $xw$ il suo primo arco che esce dal sottoalbero. Allora $w$ è stato raggiunto prima di $v$, poiché un vertice raggiunto per la prima volta da $x$ si trova sotto $x$. Inoltre $w$ appartiene alla componente di $v$, perché $w$ raggiunge $r$. Quella componente non è ancora stata restituita, quindi $w$ è sulla pila. Quindi $\operatorname{low}(v) \le \operatorname{index}(w) < \operatorname{index}(v)$, e il Passo 3 non fa nulla.

Ora sia $v$ la radice della sua componente $C$. Supponi che un arco $xw$ con $x$ sotto $v$ termini in un vertice $w$ sulla pila con $\operatorname{index}(w) < \operatorname{index}(v)$. La radice $r'$ della componente di $w$ si trova in una chiamata non ancora conclusa, quindi $r'$ si trova sopra $v$ nell'albero, e $r'$ raggiunge $v$. Inoltre $v$ raggiunge $w$, e $w$ raggiunge $r'$. Quindi $r'$ appartiene a $C$, in contraddizione con la scelta di $v$ come radice. Quindi $\operatorname{low}(v) = \operatorname{index}(v)$, e il Passo 3 estrae. I vertici sopra $v$ sulla pila sono stati raggiunti all'interno di $\operatorname{visit}(v)$. La radice della componente di un vertice $u$ di questi si trova in una chiamata non ancora conclusa, quindi è $v$ o si trova sopra $v$. Se si trova sopra $v$, raggiunge $v$, e $v$ raggiunge $u$, quindi appartiene a $C$, il che è di nuovo impossibile. Quindi i vertici estratti appartengono a $C$. Viceversa, ogni vertice di $C$ è raggiunto all'interno di $\operatorname{visit}(v)$ e non è ancora stato restituito, quindi viene estratto con $v$.
:::

La visita esamina ogni arco una volta, quindi l'algoritmo di Tarjan impiega un tempo proporzionale a $n + m$. Restituisce prima le componenti pozzo: quando $C$ viene estratta, ogni componente in cui entra un arco da $C$ è già stata estratta. Quindi l'ordine inverso è un ordine topologico della condensazione. In `examples/D3/digraph` la funzione `Strong` numera le componenti nell'ordine di restituzione.

```go file=examples/D3/digraph/digraph.go region=tarjan
var visit func(v int)
visit = func(v int) {
    t++
    index[v], low[v] = t, t
    stack = append(stack, v)
    onStack[v] = true
    for _, w := range out[v] {
        if index[w] == 0 {
            visit(w)
            low[v] = min(low[v], low[w])
        } else if onStack[w] { // w is in a component that is not finished
            low[v] = min(low[v], index[w])
        }
    }
    if low[v] == index[v] { // v is the first vertex of its component: pop the component
        for {
            w := stack[len(stack)-1]
            stack = stack[:len(stack)-1]
            onStack[w] = false
            comp[w] = k
            if w == v {
                break
            }
        }
        k++
    }
}
```

Il test confronta il risultato con la raggiungibilità: $u$ e $v$ ricevono lo stesso numero esattamente quando una visita da $u$ raggiunge $v$ e una visita da $v$ raggiunge $u$.

## Orientazioni forti

Le strade di una città sono a doppio senso. Possiamo renderle tutte a senso unico e riuscire ancora ad andare in auto da ogni luogo a ogni altro? H. E. Robbins rispose a questa domanda nel 1939 [@robbins1939].

::: definition def:dig-strong-orientation (Orientazione forte)
Un'**orientazione forte** di un grafo $G$ è un'orientazione di $G$ (@def:lcol-orientation) che è un grafo orientato fortemente connesso.
:::

::: lean def:dig-strong-orientation
:::

::: theorem thm:dig-robbins (Teorema di Robbins) {lean="none: the Digraph library of Mathlib has no walks and no strong connectivity"}
Un grafo con almeno due vertici ha un'orientazione forte se e solo se è 2-connesso per archi.
:::

::: proof
Sia $G$ un grafo con un'orientazione forte $D$. Allora $G$ è connesso. Sia $uv$ un arco, orientato da $u$ a $v$ in $D$. Allora $D$ ha un cammino orientato da $v$ a $u$, e non usa l'arco $uv$. Quindi $G - uv$ è ancora connesso, e $G$ non ha ponti.

Viceversa, sia $G$ 2-connesso per archi. Per il @thm:kcon-closed-ears esso ha una decomposizione in orecchie chiuse $P_0, P_1, \dots, P_k$, dove $P_0$ è un ciclo. Orienta $P_0$ lungo il ciclo. Orienta ogni orecchia successiva come un cammino orientato da un estremo all'altro, e ogni orecchia chiusa lungo il suo ciclo. Sia $H$ l'unione delle parti orientate finora, e supponi che $H$ sia forte. Un'orecchia $P$ da $a$ a $b$ aggiunge nuovi vertici interni. Ognuno di essi è raggiunto da $a$ lungo $P$ e raggiunge $b$ lungo $P$, quindi $H \cup P$ è forte. Un'orecchia chiusa in $a$ funziona nello stesso modo, con $b = a$. Alla fine tutto $G$ è orientato, e l'orientazione è forte.
:::

La @fig:dig-robbins mostra la dimostrazione in azione. La visita in profondità dà una seconda dimostrazione e un algoritmo veloce: orienta ogni arco dell'albero nel verso che si allontana dalla radice e ogni altro arco verso la radice. La funzione `Orient` in `examples/D3/digraph` fa questo, e l'@exr:dig-robbins-dfs chiede la dimostrazione.

::: figure fig:dig-robbins {fig=d3-dig-robbins width=0.8}
Un'orientazione forte costruita orecchia per orecchia. Il ciclo $P_0$ è orientato lungo il ciclo, l'orecchia $P_1$ da $a$ a $b$ come un cammino orientato, e l'orecchia chiusa $P_2$ in $c$ lungo il suo ciclo. I colori indicano le tre parti.
:::

::: check chk:dig-strong
1. Gli archi sono $12$, $23$, $31$, $34$, $45$, $54$ e $56$. Trova le componenti forti e la condensazione.
2. Dimostra che un grafo orientato è forte se e solo se per ogni insieme $X$ con $\varnothing \ne X \ne V$ qualche arco esce da $X$.
3. Quali tra i grafi $K_4$, $K_{2,3}$ e il cammino $P_4$ hanno un'orientazione forte?
:::
