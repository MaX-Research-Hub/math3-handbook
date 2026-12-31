---
title: Alberi e foreste
source: content/D1-discrete-mathematics/11-trees/01-trees-forests.md
source_hash: "16b8f6f5"
translator: agent
reviewed_by: ""
---

Un albero è un grafo che sta insieme e non ha nulla di più del necessario per stare insieme. Questa sezione dà la definizione, conta gli archi degli alberi e delle foreste e dimostra che sei descrizioni di un albero sono equivalenti.

## Definizioni

::: definition def:tree (Albero)
Un **albero** è un grafo connesso senza cicli.
:::

::: lean def:tree
:::

::: definition def:forest (Foresta)
Una **foresta** è un grafo senza cicli. Un grafo senza cicli si dice anche [aciclico]{.idx}.
:::

::: lean def:forest
:::

Ogni componente di una foresta è un grafo connesso senza cicli, quindi è un albero, e una foresta è un'unione di alberi senza vertici in comune. Il cammino $P_n$ e la stella $K_{1,n-1}$ sono alberi. Il ciclo $C_n$ non lo è, e nemmeno $K_n$ per $n \ge 3$. Il grafo con un vertice è un albero, quello senza vertici non lo è, poiché non ha componenti e non lo chiamiamo connesso.

## Conteggio degli archi

Per la @prop:conn-edges-components un grafo con $n$ vertici, $m$ archi e $c$ componenti soddisfa $c \ge n - m$, quindi $m \ge n - c$. Le foreste sono esattamente i grafi per cui questa disuguaglianza è un'uguaglianza.

::: proposition prop:tree-forest-edges (Gli archi di una foresta)
Sia $G$ un grafo con $n$ vertici, $m$ archi e $c$ componenti. Allora $m = n - c$ se $G$ è una foresta, e $m > n - c$ se $G$ ha un ciclo.
:::

::: proof
Usiamo due fatti del Capitolo 10. Un arco non appartiene a nessun ciclo esattamente quando è un ponte (@prop:conn-bridge-cycle). La dimostrazione della @prop:conn-edges-components mostra che un nuovo arco diminuisce il numero delle componenti al più di 1, quindi togliere un ponte aumenta questo numero esattamente di 1.

Sia $G$ una foresta. Procediamo per induzione su $m$. Per $m = 0$ ogni vertice è una componente e $c = n$. Per $m \ge 1$ prendi un arco $e$. Non appartiene a nessun ciclo, quindi è un ponte, e $G - e$ è una foresta con $m - 1$ archi e $c + 1$ componenti. Per induzione $m - 1 = n - (c + 1)$, quindi $m = n - c$.

Abbia $G$ un ciclo e sia $e$ un arco del ciclo. Allora $e$ non è un ponte, quindi $G - e$ ha $n$ vertici, $m - 1$ archi e $c$ componenti. Per la @prop:conn-edges-components, $c \ge n - (m - 1)$, quindi $m \ge n - c + 1$.
:::

::: lean prop:tree-forest-edges
:::

Un albero è una foresta connessa, quindi un albero con $n$ vertici ha esattamente $n - 1$ archi. Una foresta di 3 alberi su 20 vertici ha 17 archi, qualunque sia la forma degli alberi.

## Sei descrizioni di un albero

::: theorem thm:tree-characterizations (Descrizioni di un albero)
Sia $G$ un grafo con $n \ge 1$ vertici e $m$ archi. Le affermazioni seguenti sono equivalenti.

1. $G$ è connesso e non ha cicli.
2. Per ogni coppia di vertici $u$ e $v$, $G$ ha esattamente un cammino da $u$ a $v$.
3. $G$ è connesso e $m = n - 1$.
4. $G$ non ha cicli e $m = n - 1$.
5. $G$ è connesso e ogni arco di $G$ è un ponte.
6. $G$ non ha cicli e per ogni coppia di vertici $u$ e $v$ non adiacenti, $G + uv$ ha un ciclo.
:::

::: proof
1, 3 e 4 sono equivalenti. Se vale 1, $G$ è una foresta con $c = 1$, quindi $m = n - 1$ per la @prop:tree-forest-edges, e valgono 3 e 4. Se vale 3, allora $c = 1$ e $m = n - c$, quindi $G$ non ha cicli per la @prop:tree-forest-edges. Se vale 4, $G$ è una foresta, quindi $m = n - c$, e da $m = n - 1$ segue $c = 1$.

1 e 5 sono equivalenti, poiché un arco è un ponte esattamente quando non appartiene a nessun ciclo (@prop:conn-bridge-cycle).

2 implica 5. Per 2 il grafo è connesso. Sia $uv$ un arco. Il cammino $(u, v)$ è l'unico cammino da $u$ a $v$, quindi $G - uv$ non ha cammini da $u$ a $v$ e $uv$ è un ponte.

5 implica 2. Per 5 il grafo è connesso, quindi esiste un cammino da $u$ a $v$. Supponi che $P$ e $Q$ siano due cammini diversi da $u$ a $v$. Segui entrambi da $u$. In ogni vertice di $Q$ un solo arco di $Q$ prosegue, quindi se tutti gli archi di $P$ fossero archi di $Q$, allora $P$ seguirebbe $Q$ passo per passo e $P = Q$. Quindi $P$ ha un arco $xy$ che non sta in $Q$, con $x$ prima di $y$ in $P$. In $G - xy$ esiste una passeggiata da $x$ a $y$: lungo $P$ da $x$ a $u$, lungo $Q$ fino a $v$ e lungo $P$ da $v$ a $y$. Quindi $xy$ non è un ponte, in contraddizione con 5.

1 e 6 sono equivalenti. Supponi che valga 1 e siano dati due vertici $u$, $v$ non adiacenti. Un cammino da $u$ a $v$ insieme all'arco nuovo $vu$ forma un ciclo di $G + uv$. Viceversa, supponi che valga 6 e che $u$ e $v$ stiano in componenti diverse. Un ciclo di $G + uv$ deve usare l'arco nuovo, poiché $G$ non ha cicli, e il resto del ciclo è un cammino da $u$ a $v$ in $G$. Ciò contraddice la scelta di $u$ e $v$. Quindi $G$ è connesso e vale 1.
:::

::: lean thm:tree-characterizations
:::

L'enunciato 5 dice che un albero è un grafo connesso minimale: nessun arco si può togliere. L'enunciato 6 dice che un albero è un grafo senza cicli massimale: nessun arco si può aggiungere. L'enunciato 3 è quello da usare quando conti, e l'enunciato 2 è quello da usare quando ti muovi in un albero.

::: example ex:tree-check (Verificare se un grafo è un albero)
Un grafo ha i vertici $1, \dots, 7$ e gli archi $12$, $23$, $24$, $45$, $56$, $57$. Ha $6 = 7 - 1$ archi e una ricerca a partire da 1 raggiunge tutti i vertici, quindi è un albero per l'enunciato 3. Aggiungi l'arco $36$. Per l'enunciato 6 ora c'è un ciclo: il cammino $(3, 2, 4, 5, 6)$ dell'albero si chiude con l'arco $63$.
:::

::: pitfall pit:tree-edge-count (Due condizioni, non una)
Un grafo con $n$ vertici e $n - 1$ archi non è necessariamente un albero. L'unione disgiunta di un triangolo e di un vertice isolato ha 4 vertici e 3 archi, e non è né connessa né priva di cicli. Gli enunciati 3 e 4 hanno bisogno entrambi della loro seconda condizione.
:::

::: check chk:tree-forests
1. Una foresta ha 50 vertici e 42 archi. Quanti alberi contiene?
2. Il grafo con vertici $1, \dots, 6$ e archi $12$, $13$, $23$, $45$, $56$ è un albero? Quali enunciati del @thm:tree-characterizations non valgono?
3. Dimostra che un albero con almeno un arco è bipartito.
:::
