---
title: Accoppiamenti e coperture di vertici
source: content/D1-discrete-mathematics/12-matchings/01-matchings-covers.md
source_hash: "0907d946"
translator: agent
reviewed_by: ""
---

## Accoppiamenti

::: definition def:matching (Accoppiamento)
Un **accoppiamento** in un grafo $G$ è un insieme $M$ di archi di $G$ tale che due archi diversi di $M$ non hanno mai un estremo comune. Un vertice è [coperto]{.idx} da $M$ quando è un estremo di un arco di $M$, e [libero]{.idx} altrimenti.
:::

::: lean def:matching
:::

Un accoppiamento con il maggior numero di archi è un accoppiamento [massimo]{.idx}, e la sua cardinalità si indica con $\nu(G)$. Un accoppiamento è [massimale]{.idx} quando non gli si può aggiungere nessun arco di $G$. Ogni accoppiamento massimo è massimale, ma il viceversa non vale: nel cammino $(a, b, c, d)$ l'accoppiamento $\{bc\}$ è massimale, mentre $\{ab, cd\}$ è più grande.

Nella @fig:matching i lati sono $X = \{x_1, \dots, x_5\}$ e $Y = \{y_1, \dots, y_5\}$, e gli intorni sono
$$ N(x_1) = \{y_1, y_2\}, \quad N(x_2) = \{y_1, y_3\}, \quad N(x_3) = \{y_2, y_4, y_5\}, \quad N(x_4) = \{y_1\}, \quad N(x_5) = \{y_1, y_3\} . $$
L'accoppiamento $\{x_1 y_2, x_2 y_3, x_3 y_4, x_4 y_1\}$ ha 4 archi. Vedremo presto perché nessun accoppiamento ne ha 5.

::: definition def:perfect-matching (Accoppiamento perfetto)
Un accoppiamento $M$ in un grafo $G$ è un **accoppiamento perfetto** quando copre ogni vertice di $G$.
:::

::: lean def:perfect-matching
:::

Un accoppiamento perfetto di un grafo con $n$ vertici ha $n/2$ archi, quindi $n$ deve essere pari. In un grafo bipartito con lati $X$ e $Y$ spesso si chiede meno: un accoppiamento che copra $X$. Un accoppiamento così ha $\lvert X \rvert$ archi, ed è perfetto quando $\lvert X \rvert = \lvert Y \rvert$.

::: example ex:match-count-perfect (Conteggio degli accoppiamenti perfetti)
Il grafo bipartito completo $K_{n,n}$ ha $n!$ accoppiamenti perfetti: il partner di $x_1$ può essere scelto in $n$ modi, poi il partner di $x_2$ in $n - 1$ modi, e così via. Un accoppiamento perfetto di $K_{n,n}$ equivale a una biiezione da $X$ a $Y$. Il grafo completo $K_{2n}$ ha
$$ (2n - 1)(2n - 3) \cdots 3 \cdot 1 = \frac{(2n)!}{2^n \, n!} $$
accoppiamenti perfetti: per il vertice di indice più piccolo ci sono $2n - 1$ scelte del partner, e il resto è un accoppiamento perfetto di $K_{2n-2}$. Per $K_4$ ce ne sono 3, i tre modi di dividere quattro persone in due coppie.
:::

## Coperture di vertici

Per dimostrare che un accoppiamento è massimo, elencare tutti gli accoppiamenti è troppo lungo. Un oggetto diverso dà una dimostrazione breve.

::: definition def:vertex-cover (Copertura di vertici)
Una **copertura di vertici** di un grafo $G$ è un insieme $C$ di vertici di $G$ tale che ogni arco di $G$ ha almeno un estremo in $C$.
:::

::: lean def:vertex-cover
:::

La cardinalità minima di una copertura di vertici si indica con $\beta(G)$. L'insieme di tutti i vertici è una copertura di vertici, e anche l'insieme di tutti i vertici tranne uno. Nella @fig:matching l'insieme $\{x_1, x_3, y_1, y_3\}$ è una copertura di vertici: gli archi incidenti in $x_1$ e $x_3$ hanno un estremo nell'insieme, e i vertici $x_2$, $x_4$ e $x_5$ hanno tutti i vicini tra $y_1$ e $y_3$.

::: proposition prop:match-weak-duality (Gli accoppiamenti non sono più grandi delle coperture)
Sia $M$ un accoppiamento e $C$ una copertura di vertici di un grafo $G$. Allora $\lvert M \rvert \le \lvert C \rvert$. Quindi $\nu(G) \le \beta(G)$.
:::

::: proof
Ogni arco di $M$ ha un estremo in $C$. Scegli un estremo così per ogni arco di $M$. Due archi di $M$ non hanno un estremo comune, quindi i vertici scelti sono distinti. Quindi $C$ ha almeno $\lvert M \rvert$ elementi.
:::

::: lean prop:match-weak-duality
:::

La proposizione dà un certificato. Se un accoppiamento $M$ e una copertura di vertici $C$ hanno la stessa cardinalità, allora nessun accoppiamento è più grande di $M$ e nessuna copertura è più piccola di $C$. Nella @fig:matching l'accoppiamento di cardinalità 4 e la copertura di cardinalità 4 dimostrano a vicenda di essere ottimi, quindi $\nu(G) = \beta(G) = 4$, e nessun accoppiamento copre tutto $X$.

Per altri grafi i due numeri possono differire. Nel ciclo $C_5$ un accoppiamento ha al massimo 2 archi, poiché 3 archi richiederebbero 6 estremi. Una copertura di vertici richiede 3 vertici, poiché 2 vertici toccano al massimo 4 dei 5 archi. Quindi $\nu(C_5) = 2 < 3 = \beta(C_5)$. Nel grafo completo $K_n$, $\nu(K_n) = \lfloor n/2 \rfloor$, ma $\beta(K_n) = n - 1$: se due vertici sono fuori da un insieme $C$, l'arco che li congiunge non è coperto. La @sec:konig-theorem dimostra che la disuguaglianza non è mai stretta in un grafo bipartito.

::: pitfall pit:match-greedy (Un accoppiamento massimale non è necessariamente massimo)
La regola golosa «prendi un arco i cui estremi siano entrambi liberi, finché ce n'è uno» produce un accoppiamento massimale, ma non sempre massimo. Nella @fig:matching la scelta golosa $x_1 y_1$, $x_2 y_3$, $x_3 y_2$ si ferma a 3 archi: i vertici $x_4$ e $x_5$ hanno tutti i vicini già coperti. L'@exr:match-greedy-half mostra che un accoppiamento massimale ha almeno la metà della cardinalità di uno massimo, e la @sec:augmenting-paths mostra come migliorarlo.
:::

::: check chk:match-basics
1. Trova $\nu$ e $\beta$ per il cammino $P_5$ e per il ciclo $C_6$.
2. Quanti accoppiamenti perfetti hanno $K_{3,3}$ e $K_6$?
3. Dimostra che $\nu(K_{1,n}) = \beta(K_{1,n}) = 1$ per la stella. Trova $\nu$ e $\beta$ per il triangolo $K_3$.
:::
