---
title: Soluzioni
source: content/D1-discrete-mathematics/12-matchings/solutions.md
source_hash: "a2e0c3e6"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:match-basics
1. Per $P_5 = (v_1, \dots, v_5)$: $\{v_1 v_2, v_3 v_4\}$ è un accoppiamento e $\{v_2, v_4\}$ è una copertura di vertici, quindi $\nu = \beta = 2$. Per $C_6$, tre archi alternati formano un accoppiamento perfetto e tre vertici alternati formano una copertura, quindi $\nu = \beta = 3$.
2. $K_{3,3}$ ha $3! = 6$ accoppiamenti perfetti e $K_6$ ne ha $5 \cdot 3 \cdot 1 = 15$.
3. Tutti gli archi della stella si incontrano nel centro, quindi un accoppiamento ha al più un arco, e l'insieme che contiene solo il centro è una copertura. Quindi $\nu = \beta = 1$. In $K_3$ due archi qualsiasi si incontrano, quindi $\nu(K_3) = 1$. Un vertice non copre l'arco opposto, e due vertici coprono tutti e tre gli archi, quindi $\beta(K_3) = 2$.
:::

::: answer chk:match-hall
1. $S = \{x_1, x_2, x_4, x_5\}$ ha $N(S) = \{y_1, y_2, y_3\}$.
2. I vertici $a$, $b$, $c$ hanno due vicini ciascuno, e così $1$, $2$, $3$, quindi il grafo è 2-regolare e bipartito. Due accoppiamenti perfetti sono $\{a1, b2, c3\}$ e $\{a2, b3, c1\}$.
3. Sia $N(a) = N(b) = \{1\}$ e $N(c) = \{1, 2, 3\}$. L'insieme $\{a, b\}$ ha un solo vicino.
:::

::: answer chk:match-konig
1. $\nu(K_{m,n}) = \min(m, n)$. Il lato minore è una copertura di vertici di questa dimensione, e un accoppiamento di questa dimensione accoppia il lato minore con una parte del lato maggiore.
2. In $P_6 = (v_1, \dots, v_6)$ l'accoppiamento $\{v_1 v_2, v_3 v_4, v_5 v_6\}$ e la copertura $\{v_2, v_4, v_6\}$ hanno entrambi dimensione 3.
3. Le parole con un numero pari di 1 formano un lato, con 4 vertici. Per il @cor:match-regular, $Q_3$ ha un accoppiamento perfetto, e un lato è una copertura. Quindi $\nu(Q_3) = \beta(Q_3) = 4$.
:::

::: answer chk:match-augmenting
1. Il cammino $(x_5, y_1, x_1, y_2, x_3, y_4)$ è aumentante. Lo scambio dà $\{x_2 y_3, x_5 y_1, x_1 y_2, x_3 y_4\}$.
2. L'intero cammino $(v_1, \dots, v_6)$ è aumentante, poiché $v_1$ e $v_6$ sono liberi. Ogni arco fuori da $M$ ha un estremo coperto da $M$, quindi $M$ è massimale. Lo scambio dà l'accoppiamento $\{v_1 v_2, v_3 v_4, v_5 v_6\}$ con tre archi.
3. $x_1$ prende $y_1$. Per $x_2$, $y_1$ è occupato, e la ricerca sposta $x_1$ su $y_2$, quindi $x_2$ prende $y_1$. Per $x_3$, $y_1$ è occupato da $x_2$, che prova $y_2$, occupato da $x_1$, che si sposta su $y_3$. Il risultato è $\{x_1 y_3, x_2 y_2, x_3 y_1\}$.
:::

::: answer chk:match-stable
1. $(B, 1)$, poiché $B$ preferisce $1$ a $2$ e $1$ preferisce $B$ ad $A$, e $(C, 2)$, poiché $C$ preferisce $2$ a $3$ e $2$ preferisce $C$ a $B$. $A$ ha la sua prima scelta, e $3$ ha la sua prima scelta $C$, quindi non ce ne sono altre.
2. Nelle prime $n$ proposte ogni ricevente riceve esattamente una proposta e la conserva. Quindi nessun proponente è libero.
3. In $\{pr, qs\}$ entrambi i proponenti hanno le loro prime scelte, e in $\{ps, qr\}$ entrambi i riceventi hanno le loro, quindi entrambi sono stabili. L'algoritmo si ferma dopo le proposte $p \to r$ e $q \to s$, con $\{pr, qs\}$.
:::

::: answer chk:match-tutte
1. Per $K_{1,5}$ sia $S$ il centro: $\operatorname{odd}(G - S) = 5 > 1$. Per $P_5$ sia $S = \emptyset$: $P_5$ è una sola componente con 5 vertici, quindi $\operatorname{odd}(P_5) = 1 > 0$.
2. I cinque vertici interni formano un ciclo di lunghezza 5, quindi $\operatorname{odd}(G - S) = 1$.
3. $G - v$ ha un numero dispari di vertici. Le dimensioni delle sue componenti hanno somma questo numero dispari, quindi un numero dispari di esse è dispari.
:::

## Esercizi

::: solution exr:match-find
1. $\{b1, d2, c3\}$ è un accoppiamento e $\{1, 2, c\}$ è una copertura. Quindi $\nu = \beta = 3$. L'insieme $\{a, b, d\}$ ha come unici vicini $1$ e $2$.
2. I quattro archi che cambiano la prima posizione di una parola formano un accoppiamento perfetto, e le quattro parole con un numero pari di 1 formano una copertura. Quindi $\nu(Q_3) = \beta(Q_3) = 4$.
3. Un accoppiamento di $C_7$ ha al più 3 archi, poiché 4 archi richiedono 8 estremi, e $\{v_1 v_2, v_3 v_4, v_5 v_6\}$ ne ha 3. Tre vertici coprono al più 6 dei 7 archi, e $\{v_1, v_3, v_5, v_7\}$ li copre tutti. Quindi $\nu(C_7) = 3$ e $\beta(C_7) = 4$.
:::

::: solution exr:match-hall-check
1. Sì: $1 \in A_1$, $2 \in A_2$, $4 \in A_3$, $3 \in A_4$.
2. No: i quattro insiemi $A_1$, $A_2$, $A_3$, $A_5$ sono contenuti in $\{1, 2, 3\}$, quindi la loro unione ha solo 3 elementi.
:::

::: solution exr:match-gs-run
1. I riceventi $1$, $2$, $3$ fanno le loro prime scelte $B$, $A$, $C$. Sono tutte diverse, quindi ogni proponente conserva la sua unica proposta, e il risultato è $\{A2, B1, C3\}$ dopo 3 proposte.
2. Le proposte sono $a \to 1$, $b \to 1$ ($1$ conserva $b$ e rifiuta $a$), $c \to 2$, $d \to 4$, $a \to 2$ ($2$ rifiuta $c$), $c \to 1$ ($1$ rifiuta $b$), $b \to 4$ ($4$ rifiuta $d$), $d \to 2$ (rifiutata) e $d \to 3$. Quindi ci sono 9 proposte, e il risultato è $\{a2, b4, c1, d3\}$. Con i riceventi come proponenti, le prime scelte $d$, $a$, $b$, $c$ sono tutte diverse, e il risultato è $\{a2, b3, c4, d1\}$ dopo 4 proposte. I risultati differiscono, quindi queste liste hanno almeno due accoppiamenti stabili.
:::

::: solution exr:match-tutte-small
1. Sia $S = \{s\}$. Allora $G - S$ è formato da tre triangoli, quindi $\operatorname{odd}(G - S) = 3 > 1$.
2. Sia $S$ il lato con due vertici. Allora $G - S$ ha quattro vertici isolati, quindi $\operatorname{odd}(G - S) = 4 > 2$.
3. Sia $S = \{2\}$. Le componenti di $T - 2$ sono $\{1\}$, $\{3\}$ e $\{4, 5, 6\}$, quindi $\operatorname{odd}(T - 2) = 3 > 1$.
:::

::: solution exr:match-regular
1. Sia $S \subseteq X$. Almeno $k \lvert S \rvert$ archi partono da $S$, e tutti terminano in $N(S)$. I vertici di $N(S)$ sono estremi di al più $k \lvert N(S) \rvert$ archi. Quindi $k \lvert S \rvert \le k \lvert N(S) \rvert$, e il @thm:hall dà l'accoppiamento.
2. Collega ogni club ai suoi membri. Ogni club ha grado almeno 3, e ogni studente grado al più 3, quindi la parte 1 dà un accoppiamento che copre i club. Il partner di un club è il suo presidente.
3. I cinque raggi formano un accoppiamento perfetto. Supponi che gli archi si dividano in accoppiamenti perfetti $M_1$, $M_2$, $M_3$. Ogni vertice è estremo di esattamente un arco di $M_1$ e uno di $M_2$. Quindi $M_1 \cup M_2$ è un'unione di cicli disgiunti che passano per tutti e dieci i vertici, i cui archi vengono alternativamente da $M_1$ e da $M_2$. Quindi ogni ciclo ha lunghezza pari, e lunghezza almeno 5, quindi almeno 6. Se le lunghezze sono almeno 6 e hanno somma 10, c'è un solo ciclo di lunghezza 10. Questo è un ciclo hamiltoniano, che il grafo di Petersen non ha.
:::

::: solution exr:match-latin-square
1. Il rettangolo abbia $r < n$ righe. Come nella @sec:hall-theorem, il grafo che collega ogni colonna ai suoi simboli mancanti è $(n - r)$-regolare e bipartito. Per il @cor:match-regular ha un accoppiamento perfetto, che dà una nuova riga. Ripeti finché $r = n$.
2. Le colonne hanno simboli mancanti $\{4, 5\}$, $\{4, 5\}$, $\{1, 2\}$, $\{2, 3\}$, $\{1, 3\}$. Le righe $4\,5\,1\,2\,3$ e $5\,4\,2\,3\,1$ completano il quadrato.
3. Costruisci il quadrato riga per riga, partendo da $r = 0$. Per $r = 0$ il grafo è $K_{n,n}$, e in generale è $(n - r)$-regolare, quindi ci sono almeno $(n - r)!$ scelte per la riga $r + 1$. Scelte diverse danno quadrati diversi. Quindi ci sono almeno $n! \, (n-1)! \cdots 1!$ quadrati.
:::

::: solution exr:match-greedy-half
1. Se un arco non avesse alcun estremo tra gli estremi di $M$, si potrebbe aggiungere a $M$, e $M$ non sarebbe massimale.
2. Per la @prop:match-weak-duality e la parte 1, $\lvert M^* \rvert \le 2 \lvert M \rvert$. Un accoppiamento massimo è massimale, quindi la parte 1 applicata a questo dà $\beta(G) \le 2 \nu(G)$.
3. Nel cammino $(a, b, c, d)$, $\{bc\}$ è massimale e $\{ab, cd\}$ è massimo.
:::

::: solution exr:match-chessboard
1. Colora le caselle di bianco e di nero come su una scacchiera. Due caselle che condividono un lato hanno colori diversi, quindi i colori sono i due lati.
2. Due caselle d'angolo opposte hanno lo stesso colore, diciamo nero. Restano allora 30 caselle nere e 32 bianche. Un ricoprimento sarebbe un accoppiamento perfetto, con tante caselle nere quante bianche. Per $S$ prendi tutte le 32 caselle bianche: $N(S)$ ha al più 30 elementi.
3. Sia $t_n$ il numero di ricoprimenti della scacchiera $2 \times n$. In un ricoprimento, la prima colonna o è una tessera verticale, con $t_{n-1}$ ricoprimenti del resto, o la casella in alto a sinistra appartiene a una tessera orizzontale. Allora anche la casella in basso a sinistra appartiene a una tessera orizzontale, e il resto ha $t_{n-2}$ ricoprimenti. Quindi $t_n = t_{n-1} + t_{n-2}$, con $t_1 = 1 = F_2$ e $t_2 = 2 = F_3$. Per induzione $t_n = F_{n+1}$.
:::

::: solution exr:match-sdr
1. Collega un mazzetto a un valore quando contiene una carta di quel valore. Sia $S$ un insieme di mazzetti. Contengono $4 \lvert S \rvert$ carte, tutte con valori in $N(S)$, e ci sono solo $4 \lvert N(S) \rvert$ carte con questi valori. Quindi $\lvert S \rvert \le \lvert N(S) \rvert$, e il @thm:hall dà una carta per ogni mazzetto, con valori diversi.
2. Collega $A_i$ ai suoi elementi. Una famiglia $S$ degli insiemi ha $k \lvert S \rvert$ coppie (insieme, elemento), e ogni elemento dell'unione appartiene ad al più $k$ di queste coppie. Quindi l'unione ha almeno $\lvert S \rvert$ elementi, e il @thm:hall si applica.
:::

::: solution exr:match-tutte-hall
1. Tutti i vicini di un vertice di $S$ sono in $N(S)$, quindi quel vertice non ha archi in $G - N(S)$. Quindi $\operatorname{odd}(G - N(S)) \ge \lvert S \rvert$, e l'@eq:match-tutte-condition dà $\lvert S \rvert \le \lvert N(S) \rvert$.
2. Per la parte 1 e il @thm:hall, $G$ ha un accoppiamento che copre $X$, quindi $\lvert X \rvert \le \lvert Y \rvert$. Allo stesso modo $\lvert Y \rvert \le \lvert X \rvert$. Quindi i lati hanno la stessa dimensione, e l'accoppiamento che copre $X$ è perfetto.
:::

::: solution exr:match-bipartite-compute
1. e 2. Un'esecuzione di 2000 grafi per ogni $c$ ha dato le frequenze $0.336$, $0.523$, $0.688$ e $0.805$. I limiti $e^{-2 e^{-c}}$ sono $0.297$, $0.479$, $0.640$ e $0.763$. Le frequenze sono un po' più grandi, poiché $n = 100$ è lontano dal limite.
3. Le frequenze di grafi senza vertici di grado 0 sono state $0.376$, $0.546$, $0.701$ e $0.809$. Un vertice di grado 0 impedisce un accoppiamento perfetto, e la maggior parte dei grafi senza accoppiamento perfetto ne aveva uno. Ciò suggerisce che i vertici isolati sono l'ostacolo principale in un grafo casuale, ed Erdős e Rényi hanno dimostrato che è così per $n$ grande.
:::

::: solution exr:match-gs-compute
1. In un esperimento le medie sono state di circa 475 proposte per $n = 100$ e 7594 per $n = 1000$. I valori di $n \ln n$ sono 461 e 6908. Per $n$ grande si sa che la media è vicina a $n \ln n$, ma si avvicina a questo valore lentamente.
2. Il numero totale di proposte è la somma delle posizioni dei partner nelle liste dei proponenti, quindi la posizione media è circa $4.75$ e $7.59$, vicino a $\ln n = 4.61$ e $6.91$. La posizione media per i riceventi è stata di circa $20.3$ e $133.4$, vicino a $n / \ln n = 21.7$ e $144.8$. Ai proponenti va molto meglio.
:::

::: solution exr:match-konig-hall
1. Un arco $xy$ con $x \in S$ deve essere coperto da $C$, e $x \notin C$. Quindi $y \in C$.
2. $\lvert C \rvert = \lvert C \cap X \rvert + \lvert C \cap Y \rvert \ge (\lvert X \rvert - \lvert S \rvert) + \lvert N(S) \rvert \ge \lvert X \rvert$, per la condizione di Hall. Per il @thm:konig, $\nu(G) = \lvert C \rvert \ge \lvert X \rvert$. Un accoppiamento ha al più $\lvert X \rvert$ archi, quindi un accoppiamento massimo copre $X$.
:::

::: solution exr:match-gs-optimal
1. Supponi che qualche proponente venga rifiutato da un ricevente possibile, e considera il primo momento in cui ciò accade. Sia $r$ il ricevente che rifiuta $p$ per $q$, e sia $M$ un accoppiamento stabile con $p$ e $r$ come partner. In $M$ il proponente $q$ ha un partner $r' \ne r$. Finora $q$ è stato rifiutato da tutti i riceventi prima di $r$ nella sua lista. Nessuno di essi è possibile per $q$, poiché questo è il primo rifiuto di questo tipo, e $r'$ è possibile. Quindi $q$ preferisce $r$ a $r'$. Inoltre $r$ preferisce $q$ a $p$. Quindi $(q, r)$ blocca $M$, una contraddizione.
2. Ogni proponente termina con un ricevente dopo i rifiuti da parte di tutti i riceventi migliori, nessuno dei quali è possibile. Il suo partner finale è possibile, poiché il risultato è stabile. Quindi è il miglior ricevente possibile, che non dipende dall'ordine.
3. Supponi che alla fine $r$ conservi $p$, e sia $M$ un accoppiamento stabile che dà a $r$ il partner $p'$. Supponi che $r$ preferisca $p$ a $p'$. In $M$ il proponente $p$ ha un partner diverso da $r$, che è possibile per $p$, quindi per la parte 2 $p$ gli preferisce $r$. Allora $(p, r)$ blocca $M$, una contraddizione.
4. Per la parte 2 e la @fig:gale-shapley-rounds, ogni proponente ottiene il suo miglior ricevente possibile in $\{A2, B1, C3\}$. Per la parte 1 dell'@exr:match-gs-run, i riceventi come proponenti ottengono lo stesso accoppiamento, e per la parte 3 con i ruoli scambiati esso dà a ogni proponente il suo peggior ricevente possibile. Quindi ogni proponente ha un solo ricevente possibile, e c'è un solo accoppiamento stabile.
:::

::: solution exr:match-tree-perfect
1. Siano $M$ e $M'$ accoppiamenti perfetti. Ogni vertice è estremo di un arco di $M$ e di un arco di $M'$, quindi in $M \mathbin{\triangle} M'$ ogni vertice ha grado 0 o 2. Se questo insieme non è vuoto, contiene un ciclo, che un albero non ha. Quindi $M = M'$.
2. Sia $M$ un accoppiamento perfetto e $u$ il partner di $v$. Un arco di $M$ diverso da $uv$ appartiene a una componente di $T - v$. Quindi ogni componente di $T - v$ che non contiene $u$ è accoppiata internamente ed è pari, e la componente di $u$ è dispari. Viceversa, supponi che $\operatorname{odd}(T - v) = 1$ per ogni $v$. Ogni componente di $T - v$ contiene esattamente un vicino di $v$, poiché $T$ è un albero. Sia $u(v)$ il vicino nella componente dispari $C$. Allora $T$ ha un numero pari di vertici, poiché $T - v$ ha un numero dispari. La componente di $T - u(v)$ che contiene $v$ è $T$ senza $C$, con un numero pari meno un numero dispari di vertici. Quindi è la componente dispari di $T - u(v)$, e $u(u(v)) = v$. Quindi gli archi $v \, u(v)$ accoppiano i vertici, e formano un accoppiamento perfetto.
:::

::: solution exr:match-receiver-lies
1. $A \to 3$, $B \to 3$ ($3$ conserva $A$), $C \to 2$, $B \to 2$ (rifiutata), $B \to 1$. Il risultato è $\{A3, B1, C2\}$, e il ricevente $2$ ottiene $C$.
2. $A \to 3$, $B \to 3$ ($3$ conserva $A$), $C \to 2$, $B \to 2$ ($2$ ora conserva $B$ e rifiuta $C$), $C \to 3$ ($3$ conserva $C$ e rifiuta $A$), $A \to 2$ ($2$ conserva $A$ e rifiuta $B$), $B \to 1$. Il risultato è $\{A2, B1, C3\}$, e $2$ ottiene $A$, la sua vera prima scelta.
3. Un controllo dei sei accoppiamenti perfetti lascia due accoppiamenti stabili: $\{A3, B1, C2\}$, il migliore per i proponenti, e $\{A2, B1, C3\}$, il migliore per i riceventi. La lista falsa fa sì che l'algoritmo restituisca il secondo.
:::

::: solution exr:match-birkhoff
1. Le voci nelle righe di $S$ hanno somma $\lvert S \rvert$. Le loro voci non nulle si trovano nelle colonne di $N(S)$, le cui voci hanno somma $\lvert N(S) \rvert$. Tutte le voci sono almeno 0, quindi $\lvert S \rvert \le \lvert N(S) \rvert$. Per il @thm:hall il grafo ha un accoppiamento perfetto, quindi qualche matrice di permutazione $P$ ha i suoi uni in voci non nulle di $A$.
2. Allora $t > 0$. Se $t = 1$, ogni riga di $A$ ha la voce 1 nella posizione dell'uno di $P$, e $A = P$. Se $t < 1$, la matrice $A - tP$ ha voci almeno 0, e le sue righe e colonne hanno somma $1 - t$. Quindi $(A - tP)/(1 - t)$ è bistocastica, e ha uno zero dove $A$ aveva la voce $t$. Per induzione è una somma $s_1 Q_1 + \dots + s_l Q_l$ come nel teorema, e $A = tP + (1 - t) s_1 Q_1 + \dots + (1 - t) s_l Q_l$, con coefficienti di somma $t + (1 - t) = 1$.
3. La matrice è $\tfrac12 I + \tfrac12 Q$, dove $I$ è la matrice identità e $Q$ ha i suoi uni nelle posizioni $(1, 2)$, $(2, 3)$ e $(3, 1)$.
:::
