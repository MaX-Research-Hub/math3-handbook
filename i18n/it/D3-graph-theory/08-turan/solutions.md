---
title: Soluzioni
source: content/D3-graph-theory/08-turan/solutions.md
source_hash: "c23c0c8e"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:tur-mantel
1. $\operatorname{ex}(5, K_3) = \lfloor 25/4 \rfloor = 6$ e l'unico grafo estremale è $K_{2,3}$.
2. Nel passo $\deg v \le \alpha$: l'insieme $N(v)$ è indipendente solo perché nessun arco al suo interno chiude un triangolo con $v$.
3. La @prop:tur-triangle-count dà almeno $10 \cdot (40 - 36)/18 = 20/9 > 2$ triangoli, quindi almeno tre.
:::

::: answer chk:tur-turan
1. $t_3(7) = 21 - 3 - 2 \cdot 1 = 16$, dalle parti $3, 2, 2$. $t_4(7) = 21 - 3 \cdot 1 = 18$, dalle parti $2, 2, 2, 1$.
2. Togli un vertice della parte più grande di $T_r(n)$. Ciò che resta è $T_r(n - 1)$ e il vertice aveva $n - \lceil n/r \rceil$ vicini.
3. Se $u$ è adiacente a $v$, allora $u$ appartiene a $N(v)$ e non può essere unito a se stesso. Inoltre una clique del nuovo grafo potrebbe contenere sia $u$ sia $v$, e allora $v$ non può prendere il posto di $u$.
:::

::: answer chk:tur-more-proofs
1. La stima è $\frac{1}{n+1} + \frac{n}{2}$, mentre $\alpha(K_{1,n}) = n$. La stima è scarsa quando i gradi sono molto diversi tra loro.
2. Con $n = rq$, ogni grado è $n - q$, quindi la stima è $\frac{n}{n - q + 1}$. Le parti sono i più grandi insiemi indipendenti, quindi $\alpha = q$ e la stima è al più $q$.
3. Metti $\frac{1}{2}$ sui due estremi di un arco. Poiché $\omega(C_5) = 2$, il @thm:tur-motzkin-straus dice che $\frac{1}{4}$ è il massimo.
:::

::: answer chk:tur-stability
1. La dimostrazione usa che $C$ non ha corde e che il ciclo per $w$ non è più corto di $C$. Entrambi richiedono un ciclo dispari di lunghezza minima.
2. Il grafo di Petersen ha calibro 5, quindi non ha triangoli, e i suoi cicli di lunghezza 5 mostrano che non è bipartito. Il suo grado minimo è $3 \le 2 \cdot 10/5 = 4$.
3. Prendi $C_5 = v_1 \dots v_5$ e un vertice $w$ unito a $v_1$ e $v_3$.
:::

::: answer chk:tur-bipartite
1. Si ottiene $\operatorname{ex}(n, K_{1,t}) \le \frac{(t-1)n}{2}$. Un grafo senza $K_{1,t}$ ha tutti i gradi al più $t - 1$ e un grafo $(t-1)$-regolare raggiunge la stima.
2. I punti sono $100, 010, 001, 110, 101, 011, 111$. Gli archi sono il triangolo $100, 010, 001$, gli archi $100$-$011$, $010$-$101$, $001$-$110$ e gli archi da $111$ ai tre punti assoluti $110, 101, 011$: nove archi.
3. Due vettori non nulli sono dipendenti solo se uno è multiplo dell'altro, e allora indicano lo stesso punto.
:::

::: answer chk:tur-erdos-stone
1. $\chi(W_5) = 4$, poiché il ciclo di lunghezza 5 richiede tre colori e il mozzo un quarto, quindi $\pi(W_5) = \frac{2}{3}$. $Q_3$ è bipartito, quindi $\pi(Q_3) = 0$.
2. $\chi(K_{3,3,3}) = 3$, quindi $\operatorname{ex}(n, K_{3,3,3}) = (\frac{1}{2} + o(1)) \frac{n^2}{2}$ e il rapporto tende a $\frac{1}{4}$.
3. $K_4$ privato di un arco ha un triangolo e $\chi = 3$.
:::

## Esercizi

::: solution exr:tur-small
Per $n = 1, \dots, 8$: $t_2(n) = 0, 1, 2, 4, 6, 9, 12, 16$; $t_3(n) = 0, 1, 3, 5, 8, 12, 16, 21$; $t_4(n) = 0, 1, 3, 6, 9, 13, 18, 24$.
:::

::: solution exr:tur-saturated
Poiché $n \ge r$ e le dimensioni delle parti differiscono al più di 1, ogni parte è non vuota. Il nuovo arco unisca due vertici $u$ e $v$ di una parte. Prendi un vertice da ciascuna delle altre $r - 1$ parti. Con $u$ e $v$ formano un $K_{r+1}$.
:::

::: solution exr:tur-path-caro-wei
I due estremi hanno grado 1 e gli altri $n - 2$ vertici grado 2, quindi la stima è $1 + \frac{n-2}{3} = \frac{n+1}{3}$. Ma $\alpha(P_n) = \lceil n/2 \rceil$. Per $n = 8$ la stima è 3 e $\alpha = 4$.
:::

::: solution exr:tur-triangle-count
Sia $uv$ il nuovo arco, all'interno del lato $A$. Un triangolo deve usare $uv$, poiché il resto del grafo è bipartito. Il suo terzo vertice è un vicino comune di $u$ e $v$, e questi sono gli $n/2$ vertici dell'altro lato. La @prop:tur-triangle-count dà $(n^2 + 4)/(3n)$, circa $n/3$.
:::

::: solution exr:tur-path-p4
Sia $H$ un grafo connesso senza $P_4$. Se $H$ ha un ciclo, il ciclo è un triangolo, poiché un ciclo più lungo contiene $P_4$, e $H$ non ha altri vertici, poiché un vertice unito al triangolo darebbe un $P_4$. Se $H$ è un albero, due archi qualsiasi condividono un vertice, quindi $H$ è una stella. Quindi una componente con $k$ vertici ha al più $k$ archi, con uguaglianza solo per $K_3$. Quindi $\operatorname{ex}(n, P_4) = n$ se $3 \mid n$, raggiunto solo da triangoli disgiunti. Altrimenti qualche componente è una stella e $\operatorname{ex}(n, P_4) = n - 1$, raggiunto da triangoli disgiunti e una stella.
:::

::: solution exr:tur-mantel-cs
L'uguaglianza in $e(G) \le n^2/4$ impone l'uguaglianza nell'@eq:tur-cs-degrees, quindi tutti i gradi sono uguali a $2e(G)/n = n/2$. Impone anche $\deg u + \deg v = n$ per ogni arco $uv$, quindi $N(u)$ e $N(v)$ dividono $V$ in due insiemi di dimensione $n/2$. Entrambi sono indipendenti. Un vertice $x \in N(u)$ non ha vicini in $N(u)$, quindi $N(x) \subseteq N(v)$, e $|N(x)| = n/2$ dà $N(x) = N(v)$. Allo stesso modo ogni vertice di $N(v)$ è adiacente a tutti i vertici di $N(u)$.
:::

::: solution exr:tur-caro-wei-equality
Per un'unione di clique $K_{k_1}, \dots, K_{k_j}$, entrambi i membri sono uguali a $j$. Per il viceversa, sia $v$ un vertice di grado minimo $d$, e sia $G' = G - N[v]$, dove $N[v] = N(v) \cup \{v\}$. Ogni vertice di $N[v]$ ha grado almeno $d$, quindi aggiunge al più $\frac{1}{d+1}$ alla stima, e i $d + 1$ vertici insieme aggiungono al più 1. I gradi in $G'$ sono al più quelli in $G$. Quindi per induzione
$$ \alpha(G) \ge 1 + \alpha(G') \ge 1 + \sum_{x \in G'} \frac{1}{\deg_{G'} x + 1} \ge \sum_{x \in G} \frac{1}{\deg_G x + 1} . $$
Se vale l'uguaglianza, allora ogni vertice di $N[v]$ ha grado $d$ e nessun arco unisce $N(v)$ a $G'$. Quindi $N[v]$ è una componente in cui tutti i gradi sono $|N[v]| - 1$, una clique. L'uguaglianza vale anche per $G'$ e l'induzione completa la dimostrazione.
:::

::: solution exr:tur-turan-unique
Sia $G$ un grafo senza $K_{r+1}$ con $t_r(n)$ archi, con $n > r$, e prendi $A$ come nella dimostrazione del @thm:tur-turan. Tutte le disuguaglianze di quella dimostrazione sono uguaglianze. Quindi ogni vertice esterno ad $A$ non è adiacente a un solo vertice di $A$, e $e(G - A) = t_r(n - r)$. Sia $A = \{a_1, \dots, a_r\}$ e sia $Q_i$ l'insieme dei vertici esterni non adiacenti ad $a_i$. Due vertici di $Q_i$ non sono adiacenti, altrimenti con $A \setminus \{a_i\}$ formerebbero un $K_{r+1}$. Quindi $G - A$ è un sottografo del grafo completo $r$-partito con le parti $Q_i$. Quel grafo ha al più $t_r(n - r)$ archi per la @prop:tur-edge-count, quindi $G - A$ coincide con esso, e i $Q_i$ hanno dimensioni che differiscono al più di 1. Quindi $G$ è completo $r$-partito con le parti $Q_i \cup \{a_i\}$, ed è $T_r(n)$.
:::

::: solution exr:tur-motzkin-straus
$f$ è continua sull'insieme chiuso e limitato $\Delta$, quindi ha un massimo. Prendi un punto di massimo $x$ con il minor numero di componenti non nulle. Supponi che $u$ e $v$ appartengano al supporto e non siano adiacenti. Sia $g(s) = f(x + s(e_u - e_v))$ per $-x_u \le s \le x_v$. Nessun termine di $f$ contiene $x_u x_v$, $x_u^2$ o $x_v^2$, quindi $g$ è lineare in $s$. Un estremo dell'intervallo dà $g \ge f(x)$, quindi è un punto di massimo, e ha una componente in meno. Questo dà una contraddizione. Quindi il supporto $K$ è una clique, con $k \le \omega$ vertici. Allora $f(x) = \frac{1}{2}\big(1 - \sum_{v \in K} x_v^2\big)$ e la disuguaglianza di Cauchy-Schwarz dà $\sum_{v \in K} x_v^2 \ge \frac{1}{k}$. Quindi $f(x) \le \frac{1}{2}(1 - \frac{1}{k}) \le \frac{1}{2}(1 - \frac{1}{\omega})$.
:::

::: solution exr:tur-odd-girth
Segui la dimostrazione del @thm:tur-andrasfai con un ciclo dispari $C$ di lunghezza minima, di lunghezza $\ell \ge 2k + 1 \ge 5$. Il ciclo non ha corde e ogni vertice esterno a $C$ ha al più due vicini su $C$, con lo stesso ragionamento. Quindi $\sum_{v \in C} \deg v \le 2n$. Ma la somma è maggiore di $\ell \cdot \frac{2n}{2k+1} \ge 2n$. Nel blow-up di $C_{2k+1}$ con parti di dimensione $t$, il più corto ciclo dispari ha lunghezza $2k + 1$ e ogni grado è $2t = \frac{2n}{2k+1}$.
:::

::: solution exr:tur-polarity
Gli $z$ con $x \cdot z = 0$ formano un sottospazio di dimensione 2, con $p^2 - 1$ vettori non nulli, quindi formano $p + 1$ punti. I vicini di $x$ sono questi punti escluso $x$ stesso. Quindi $\deg x = p$ se $x$ è assoluto, e $p + 1$ altrimenti. L'equazione $x_1^2 + x_2^2 + x_3^2 = 0$ ha $p^2 - 1$ soluzioni non nulle, che formano $p + 1$ punti. Quindi ci sono $p + 1$ punti assoluti e
$$ 2 e(\operatorname{ER}_p) = (p + 1)\, p + p^2 (p + 1) = p (p + 1)^2 . $$
:::

::: solution exr:tur-reiman
La somma $\sum_v \binom{\deg v}{2}$ conta le coppie $\{a, b\}$ con un vicino comune $v$, una volta per ciascun tale $v$. Senza $C_4$, una coppia ha al più un vicino comune, quindi la somma è al più $\binom{n}{2}$. Per l'@eq:tur-cs-degrees, $\sum_v (\deg v)^2 \ge 4m^2/n$, quindi $4m^2/n - 2m \le n(n-1)$. Questa disuguaglianza di secondo grado in $m$ dà $m \le \frac{n}{4}(1 + \sqrt{4n - 3})$. Per $n = p^2 + p + 1$ si ha $4n - 3 = (2p + 1)^2$, quindi la stima è $\frac{1}{2}(p+1)(p^2 + p + 1)$. Il grafo $\operatorname{ER}_p$ ne resta sotto di soli $\frac{p+1}{2}$.
:::

::: solution exr:tur-erdos-stone-paper
L'articolo trova parti di dimensione che cresce come un logaritmo iterato di $n$. La sua induzione su $r$ prende un grande grafo completo $r$-partito e cerca molti vertici uniti a grandi porzioni di tutte le sue parti. Lavori successivi portarono la dimensione all'ordine di $\log n$.
:::

::: solution exr:tur-andrasfai-paper
Il teorema è quello dell'@rem:tur-andrasfai-general. I grafi estremali uniscono un blow-up di $C_5$ con parti di dimensione $a$ a un grafo di Turán con $r - 2$ parti di dimensione $3a$.
:::

::: solution exr:tur-motzkin-straus-paper
L'articolo deduce il teorema di Turán come nella @sec:tur-more-proofs. Il massimo può essere raggiunto anche in punti il cui supporto non è una clique. Per il cammino $a b c$, ogni punto $(s, \frac{1}{2}, \frac{1}{2} - s)$ dà $f = \frac{1}{4}$.
:::

::: solution exr:tur-kst-paper
Un grafo $G$ con $n$ vertici senza $K_{s,t}$ ha una matrice di adiacenza senza un blocco $s \times t$ di 1. Un blocco così avrebbe l'insieme delle righe e quello delle colonne disgiunti, poiché la diagonale è 0, quindi darebbe un $K_{s,t}$. La matrice ha $2e(G)$ uni, e la stima dell'articolo, dimostrata con il conteggio del @thm:tur-kst sulle colonne, dà il teorema.
:::
