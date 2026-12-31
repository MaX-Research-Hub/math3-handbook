---
title: Esercizi
source: content/D1-discrete-mathematics/10-connectivity/exercises.md
source_hash: "5ff6f728"
translator: agent
reviewed_by: ""
---

::: exercise exr:conn-find-paths {level=1}
Usa il grafo della @fig:walk-trail-path.

1. Elenca tutti i cammini da 1 a 4.
2. Elenca tutti i cicli, ciascuno una volta sola.
3. Trova $d(1, 4)$ e il diametro del grafo.
:::

::: exercise exr:conn-components-count {level=1}
Il grafo $G$ ha i vertici $2, 3, \dots, 15$, e $u$ e $v$ sono adiacenti quando hanno un divisore comune maggiore di 1. Trova le componenti di $G$. Quali archi aggiungeresti per rendere $G$ connesso con il minor numero possibile di nuovi archi?
:::

::: exercise exr:conn-distances {level=1}
Esegui una visita in ampiezza sull'ipercubo $Q_3$ a partire dalla parola $000$. Quanti vertici si trovano a ciascuna distanza? Quante parole di $Q_d$ si trovano a distanza $k$ da $00 \cdots 0$?
:::

::: exercise exr:conn-euler-given {level=1}
Quali di questi grafi ammettono un circuito euleriano, quali ammettono un percorso euleriano non chiuso, e quali nessuno dei due? I grafi sono $K_6$, $K_{2,5}$, il grafo di Petersen, l'ottaedro (6 vertici, ciascuno adiacente a tutti gli altri tranne uno) e la ruota $W_5$. La ruota è il ciclo $C_5$ con un vertice in più adiacente a tutti e cinque.
:::

::: exercise exr:conn-min-degree-path {level=2}
Sia $G$ un grafo con $\delta(G) \ge k \ge 1$.

1. Dimostra che $G$ ha un cammino di lunghezza $k$. (Suggerimento: guarda l'ultimo vertice di un cammino di lunghezza massima.)
2. Dimostra che per $k \ge 2$ il grafo $G$ ha un ciclo di lunghezza almeno $k + 1$.
3. Dimostra che entrambe le stime sono le migliori possibili.
:::

::: exercise exr:conn-dominoes {level=2}
Un gioco del domino ha un pezzo per ogni coppia $\{a, b\}$ di numeri da $0$ a $6$, con $a = b$ consentito, quindi 28 pezzi. In un anello di domino, i pezzi vicini si toccano con numeri uguali.

1. Descrivi il gioco come un multigrafo con lacci sui vertici $0, \dots, 6$, e dimostra che tutti i 28 pezzi entrano in un unico anello.
2. Per il gioco con i numeri da $0$ a $5$, con 21 pezzi, dimostra che nessun anello e nessuna singola fila usa tutti i pezzi.
3. Qual è il numero minimo di file che insieme usano i 21 pezzi?
:::

::: exercise exr:conn-two-regular {level=2}
Dimostra che ogni grafo 2-regolare è unione di cicli senza vertici in comune. (Suggerimento: dimostra che ogni componente è un ciclo.)
:::

::: exercise exr:conn-bridge-even {level=2}
Sia $G$ un grafo in cui ogni vertice ha grado pari. Dimostra che $G$ non ha ponti. (Suggerimento: se $uv$ è un ponte, guarda la componente di $u$ in $G - uv$ e conta i suoi vertici di grado dispari.)
:::

::: exercise exr:conn-gray-code {level=2}
Un [codice di Gray]{.idx} di ordine $d$ è una lista di tutte le $2^d$ parole binarie di lunghezza $d$ in cui due parole consecutive, e anche l'ultima e la prima, differiscono in esattamente una posizione.

1. Dimostra che per $d \ge 2$ un codice di Gray di ordine $d$ è un ciclo hamiltoniano di $Q_d$.
2. Da un codice di Gray $w_1, \dots, w_{2^d}$ di ordine $d$, costruiscine uno di ordine $d + 1$: scrivi $0 w_1, \dots, 0 w_{2^d}$ e poi $1 w_{2^d}, \dots, 1 w_1$. Dimostra che funziona, e scrivi il codice di ordine 3.
:::

::: exercise exr:conn-bfs-maze {level=2 compute=true}
Ecco un labirinto. Un `#` è un muro, e le altre celle sono aperte; ti muovi tra celle aperte che condividono un lato.

```text
###########
#S..#.....#
#.#.#.###.#
#.#...#...#
#.#####.###
#...#...#.#
###.#.###.#
#...#.....#
#.#######.#
#........E#
###########
```

1. Costruisci il grafo con `Maze` da `examples/D1/bfs`, e trova la lunghezza di un cammino minimo da `S` a `E` con `Path`.
2. Quante celle aperte ci sono, e quante se ne possono raggiungere da `S`? Quale cella aperta è la più lontana da `S`?
3. Usa `Search` da `examples/D1/dfs` e segui i genitori da `E` fino a `S`. Quanto è lungo questo cammino? Perché è più lungo?
:::

::: exercise exr:conn-dirac-sharp {level=3}
Dimostra che la condizione del @thm:dirac è la migliore possibile per ogni $n \ge 3$: trova un grafo con $n$ vertici e $\delta = \lceil n/2 \rceil - 1$ che non è hamiltoniano. (Suggerimento: per $n$ dispari, usa due grafi completi con un vertice in comune; per $n$ pari, usa la @prop:conn-hamilton-components.)
:::

::: exercise exr:conn-petersen-hamilton {level=3}
Disegna il grafo di Petersen come nel Capitolo 9, con il ciclo esterno $u_0, \dots, u_4$, i vertici interni $v_0, \dots, v_4$ con $v_i$ adiacente a $v_{i+2}$ (indici mod 5), e i raggi $u_i v_i$. Supponi che $C$ sia un ciclo hamiltoniano.

1. Dimostra che $C$ usa un numero pari di raggi, quindi 2 o 4.
2. Supponi che $C$ usi due raggi. Dimostra che $C$ usa un cammino attraverso tutti e cinque i vertici esterni, i cui estremi sono adiacenti sul ciclo esterno, e lo stesso per i vertici interni. Ricava una contraddizione.
3. Supponi che $C$ usi tutti i raggi tranne $u_0 v_0$. Dimostra che $C$ deve contenere gli archi $u_4 u_0$, $u_0 u_1$, $v_1 v_4$, e i raggi in $u_1$ e $u_4$, e ricava una contraddizione.
:::

::: exercise exr:conn-max-cut {level=3}
Dimostra che ogni grafo con $m$ archi ha un sottografo bipartito con almeno $m/2$ archi. (Suggerimento: dividi i vertici in due gruppi. Finché qualche vertice ha più vicini nel proprio gruppo che nell'altro, spostalo. Dimostra che questo processo termina, e guarda ogni vertice alla fine.)
:::

::: exercise exr:conn-hierholzer-compute {level=3 compute=true}
Usa `Circuit` e `Trail` da `examples/D1/euler`.

1. Trova un circuito euleriano di $K_7$, una lista di 22 vertici. Verifica con un programma che ciascuna delle 21 coppie di vertici compare nella lista, come coppia di vertici consecutivi, esattamente una volta.
2. Trova un anello con tutti i 28 domino dell'@exr:conn-dominoes.
3. Verifica con `Trail` che il multigrafo di Königsberg non ha un percorso euleriano, e che lo ha se si aggiunge un ponte tra due delle zone di terra $B$, $C$ e $D$.
:::

::: exercise exr:conn-ore-closure {level=4}
Sia $G$ un grafo con $n \ge 3$ vertici.

1. Dimostra il teorema di Ore [@ore1960]: se $\deg u + \deg v \ge n$ per ogni coppia di vertici $u$ e $v$ non adiacenti, allora $G$ è hamiltoniano. (Suggerimento: prendi un controesempio con il maggior numero possibile di archi, in modo che $G + uv$ sia hamiltoniano per ogni nuovo arco $uv$, e ripeti il passo della @fig:dirac-rotation.)
2. Bondy e Chvátal [@bondy1976] raffinarono questo risultato. Dimostra: se $u$ e $v$ non sono adiacenti, $\deg u + \deg v \ge n$, e $G + uv$ è hamiltoniano, allora $G$ è hamiltoniano.
3. La chiusura di $G$ si ottiene da $G$ aggiungendo archi $uv$ con $\deg u + \deg v \ge n$, con i gradi del grafo corrente, finché ce n'è uno. Dimostra che $G$ è hamiltoniano se la sua chiusura è completa.
4. Trova un grafo a cui si applica il teorema della parte 3 ma non il teorema di Ore.
:::
