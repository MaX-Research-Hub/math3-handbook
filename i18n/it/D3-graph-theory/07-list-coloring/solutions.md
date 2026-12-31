---
title: Soluzioni
source: content/D3-graph-theory/07-list-coloring/solutions.md
source_hash: "f5d80fb3"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:lcol-lists
1. Per $K_n$, la @prop:lcol-choice-bounds dà $n = \chi(K_n) \le \operatorname{ch}(K_n) \le \Delta + 1 = n$. Per un ciclo dispari, $3 = \chi \le \operatorname{ch} \le \Delta + 1 = 3$.
2. Se il grafo non ha archi, qualsiasi lista di dimensione 1 fornisce una colorazione. Se ha un arco $uv$, le liste $L(u) = L(v) = \{1\}$ non ne forniscono nessuna.
3. Se $G - v$ è $k$-selezionabile, coloralo con le liste, poi colora $v$: meno di $k$ vicini bloccano al più $k - 1$ colori di $L(v)$. Se $G$ è $k$-selezionabile, assegna a $v$ una lista qualsiasi di dimensione $k$; una colorazione di $G$ si restringe a una colorazione di $G - v$.
:::

::: answer chk:lcol-two-choosable
1. Nessun vertice ha grado 1, quindi il cuore è tutto il grafo. Contiene un triangolo, che non ha colorazione con le liste $\{1, 2\}$, quindi il grafo non è 2-selezionabile.
2. Le liste $\{1, 2\}$ su tutti e cinque i vertici non ammettono colorazione, poiché $C_5$ non è 2-colorabile. Le liste $\{1, 2\}, \{2, 3\}, \{3, 4\}, \{4, 5\}, \{5, 1\}$ in ordine lungo il ciclo sono tutte diverse, e i colori $1, 2, 3, 4, 5$ formano una colorazione con esse.
3. Il vertice $v_{2n}$ viene colorato per ultimo, ed ha due vicini colorati, $v_{2n-1}$ e $v_1$. Se entrambi i colori della sua lista fossero bloccati, non avrebbe alcun colore. Con $c(v_1) \notin L(v_{2n})$, solo $v_{2n-1}$ blocca un colore.
:::

::: answer chk:lcol-degree
1. Sia il cammino $a b c$ con $L(a) = \{1\}$, $L(c) = \{2\}$ e $L(b) = \{1, 2\}$. Allora $a$ e $c$ bloccano entrambi i colori di $b$. I blocchi di $P_3$ sono due copie di $K_2$, che sono completi, quindi $P_3$ è un albero di Gallai, e il teorema ammette liste cattive.
2. $K_4 - e$ e il grafo di Petersen sono 2-connessi, non sono completi e non sono cicli, quindi sono selezionabili per grado. $K_4$ e $C_5$ non lo sono: liste uguali $\{1, 2, 3\}$ e $\{1, 2\}$ non funzionano.
3. $G$ è 2-connesso, quindi $G - u$ è connesso. Altrimenti una componente connessa di $G - u$ che non contiene $v$ non avrebbe alcun vertice con un colore disponibile, e il @lem:lcol-slack non sarebbe applicabile.
:::

::: answer chk:lcol-thomassen
1. Il colore di $v_1$ è noto in anticipo, quindi possiamo evitarlo. Il colore di $v_{k-1}$ è noto solo dopo l'induzione, e la lista di $v_{k-1}$ potrebbe essere troppo corta per perdere $\gamma$ e $\delta$. Questo colore ne blocca al più uno, e ci basta.
2. Altrimenti l'enunciato è falso. Prendi il 4-ciclo $v_1 v_2 v_3 v_4$ con la corda $v_2 v_4$, assegna a $v_1$ e $v_3$ i colori 1 e 2, e assegna a $v_2$ e $v_4$ la lista $\{1, 2, 3\}$. Entrambi devono prendere 3, ma sono adiacenti.
3. Il ciclo esterno non ha corde, quindi togliamo $v_4$. I suoi vicini in ordine sono $v_1, z, v_3$. Teniamo da parte $\gamma, \delta = 2, 3$ per $v_4$, quindi $z$ riceve la lista $\{1, 4, 5\}$. Ora $G - v_4$ ha il ciclo esterno $v_1 v_2 v_3 z$ e la corda $v_2 z$. Il triangolo $v_1 v_2 z$ assegna a $z$ il colore 4. Il triangolo $v_2 v_3 z$ assegna poi a $v_3$ il colore 1 o 3, diciamo 1. Infine, $v_3$ non blocca né 2 né 3, quindi $v_4$ prende 2. La colorazione è $v_1, v_2, v_3, v_4, z = 1, 2, 1, 2, 4$.
:::

::: answer chk:lcol-voigt
1. Prendi $w = 1$, $x_1 = a$, $x_2 = 3$, $x_3 = b$, $y_1 = 5$, $y_2 = 6$ e $y_3 = 2$. Il vertice $x_1$ è adiacente a $u$, il cui colore è ora $b$, quindi può prendere $a$. Allo stesso modo $x_3$ può prendere $b$.
2. Senza l'arco, $u$ e $v$ potrebbero prendere lo stesso colore. Per una coppia così non si costruisce alcun gadget, e allora ogni gadget ha una colorazione.
3. Orienta il 4-ciclo lungo il ciclo. Ogni vertice ha grado uscente 1. I sottografi euleriani sono l'insieme vuoto e l'intero ciclo, entrambi pari, e non ce ne sono dispari. Quindi liste di dimensione 2 bastano.
:::

::: answer chk:lcol-galvin
1. Il vertice 4 non ha archi uscenti, quindi appartiene a ogni nucleo. Allora 3 non appartiene a un nucleo, poiché $3 \to 4$. Il vertice 2 ha il suo unico arco verso 3, quindi 2 appartiene al nucleo, e 1 no. L'unico nucleo è $\{2, 4\}$.
2. Nell'estremo in $X$ ogni arco va verso gli archi con un colore maggiore. Nessun colore è maggiore di $\Delta$.
3. Un nucleo di $D$ può contenere un vertice la cui lista non contiene $\alpha$, e tale vertice non può prendere $\alpha$. Inoltre, solo i vertici che perdono $\alpha$ devono perdere un arco uscente. Questi sono i vertici di $S \setminus K$, quindi il nucleo deve ricevere un arco proprio da loro.
:::

## Esercizi

::: solution exr:lcol-small
I valori sono $\operatorname{ch}(P_4) = \operatorname{ch}(K_{1,4}) = \operatorname{ch}(C_4) = 2$, $\operatorname{ch}(C_5) = 3$, $\operatorname{ch}(K_4) = 4$ e $\operatorname{ch}(W_4) = 3$, per l'@exr:lcol-trees, la @prop:lcol-even-cycle e il @chk:lcol-lists. Per $W_4$, $\chi = 3$ dà la stima dal basso. Per la stima dall\'alto, assegna al mozzo un colore $\alpha$ della sua lista e togli $\alpha$ dalle liste del bordo. Ogni lista del bordo mantiene almeno 2 colori, e il bordo è un 4-ciclo, che è 2-selezionabile. `Choosable` conferma tutti i valori.
:::

::: solution exr:lcol-c4-lists
Se $v_1 = 1$, allora $v_4 = 4$, $v_3 = 3$ e $v_2 = 2$. Se $v_1 = 2$, allora $v_2 = 3$, $v_3 = 4$ e $v_4 = 1$. Quindi ci sono due colorazioni.
:::

::: solution exr:lcol-kernel-small
L'unico nucleo è $\{3, 5\}$: è indipendente, e $1 \to 3$, $2 \to 3$ e $4 \to 5$. Senza l'arco $13$ non esiste alcun nucleo. Un vertice fuori dal nucleo ha il suo successore nel nucleo, e un vertice nel nucleo ha il suo successore fuori, poiché il nucleo è indipendente. Quindi i vertici si alternano lungo il ciclo, il che non è possibile per lunghezza 5.
:::

::: solution exr:lcol-k33
La stima dal basso è il @thm:lcol-bipartite-not-choosable con $k = 2$, oppure l'@ex:lcol-k33. Per la stima dall\'alto siano i lati $A = \{a_1, a_2, a_3\}$ e $B$, con liste di dimensione 3. Se due liste su $A$ condividono un colore $\gamma$, assegna $\gamma$ ai due vertici e un colore al terzo vertice. Allora $A$ usa al più 2 colori, e ogni vertice di $B$ ha un colore libero. Altrimenti le liste su $A$ sono disgiunte, e ci sono $27$ modi per colorare $A$. Un vertice $b \in B$ è bloccato solo se i tre colori su $A$ formano l'insieme $L(b)$. Le liste su $A$ sono disgiunte, quindi al più una delle 27 colorazioni lo fa. Quindi al più 3 colorazioni di $A$ sono cattive, e una delle altre si estende a $B$.
:::

::: solution exr:lcol-k24
La @sec:lcol-two-choosable fornisce liste di dimensione 2 su $K_{2,4}$ senza colorazione, quindi $\operatorname{ch}(K_{2,4}) \ge 3$. Ogni sottografo di $K_{2,4}$ con un vertice nel lato grande ha un vertice di grado al più 2, e un sottografo dentro il lato piccolo non ha archi. Quindi il numero di colorazione è al più 3, e $\operatorname{ch}(K_{2,4}) \le 3$. `BadLists` non trova liste cattive per $K_{2,3}$, come afferma la @prop:lcol-k23.
:::

::: solution exr:lcol-trees
Ogni sottografo di un albero è una foresta, e una foresta con un arco ha un vertice di grado 1. Quindi il numero di colorazione di un albero è 2, e $\operatorname{ch} \le 2$. Un albero con un arco ha $\chi = 2$, quindi $\operatorname{ch} = 2$. Per il @chk:lcol-lists una foresta è 1-selezionabile esattamente quando non ha archi.
:::

::: solution exr:lcol-planar-bipartite
1. Il grafo bipartito ha gli archi di $G$ da un lato e i posti $(v, 1), (v, 2)$ dall'altro, e un arco $e$ è collegato ai quattro posti dei suoi due estremi. Un insieme $S$ di archi ha come vicini i $2|V(S)|$ posti dei suoi estremi, e $2|V(S)| \ge |S|$ per ipotesi. Quindi per il @thm:hall esiste un accoppiamento che copre ogni arco. Orienta ogni arco in modo che esca dall'estremo in cui ha il posto. Ogni vertice ha due posti, quindi il suo grado uscente è al più 2.
2. Sia $F$ un sottografo euleriano non vuoto. Segui gli archi di $F$ da un vertice finché un vertice non si ripete. Questo dà un ciclo orientato in $F$. Togliendo i suoi archi si conserva l'equilibrio in ogni vertice, quindi $F$ è unione di cicli orientati senza archi in comune. Ciascuno di essi è un ciclo del grafo bipartito, quindi ha lunghezza pari, e $|F|$ è pari.
:::

::: solution exr:lcol-acyclic-kernel
1. Segui gli archi da un vertice. Nessun vertice si ripete, poiché non esiste un ciclo orientato, quindi la passeggiata si ferma in un vertice con grado uscente 0.
2. Sia $Z$ l'insieme dei vertici con grado uscente 0, e $N$ l'insieme dei vertici da cui parte un arco verso $Z$. Sia $D'$ il grafo $D$ privo di $Z$ e $N$. Per induzione $D'$ ha un nucleo $K'$. Allora $Z \cup K'$ è un nucleo di $D$. È indipendente, poiché i vertici di $Z$ non hanno archi uscenti e i vertici di $K'$ non appartengono a $N$. Da un vertice di $N$ parte un arco verso $Z$, e da ogni altro vertice fuori dall'insieme parte un arco verso $K'$.
3. Un sottografo indotto di $D$ non ha cicli orientati, quindi ha un nucleo per la parte 2. Prendi un ordine con meno di $\operatorname{col}(G)$ vicini precedenti in ogni vertice, e orienta ogni arco dall'estremo che viene dopo a quello che viene prima. Questa orientazione non ha cicli orientati, e i suoi gradi uscenti sono minori di $\operatorname{col}(G)$. Quindi il @thm:lcol-kernel-coloring dà $\operatorname{ch}(G) \le \operatorname{col}(G)$.
:::

::: solution exr:lcol-even-cycle-kernel
Siano gli archi $v_i \to v_{i+1}$, con indici modulo $2n$. Un sottografo indotto su un sottoinsieme proprio dei vertici è unione di cammini orientati, quindi ha un nucleo per l'@exr:lcol-acyclic-kernel. L'intero ciclo ha il nucleo $\{v_2, v_4, \dots, v_{2n}\}$: nessun arco unisce due di questi vertici, e ogni $v_{2i-1}$ ha l'arco verso $v_{2i}$. Tutti i gradi uscenti sono 1, quindi liste di dimensione 2 bastano. Per un ciclo dispari, un'orientazione con tutti i gradi uscenti al più 1 ha un arco uscente da ogni vertice, poiché il numero di archi e quello di vertici sono uguali. Quindi è l'orientazione ciclica, e non ha nucleo per l'argomento dell'@exr:lcol-kernel-small.
:::

::: solution exr:lcol-precolor
Possiamo supporre che $G$ abbia almeno tre vertici. Aggiungi archi finché $G$ diventa una triangolazione piana $T$. Un disegno può avere qualsiasi faccia come faccia esterna (il Capitolo 12 lo mostra), quindi possiamo prendere una faccia in $v$ come faccia esterna. Chiama i suoi vertici $v_1 = v$, $v_2$ e $v_3$. Assegna a $v_1$ il colore scelto $\alpha$ e a $v_2$ un colore di $L(v_2) \setminus \{\alpha\}$, e applica il @thm:lcol-thomassen. Per un arco $uv$ con i colori $\alpha \ne \beta$, prendi come faccia esterna una delle due facce di $T$ che contengono l'arco $uv$, e poni $v_1 = u$ e $v_2 = v$.
:::

::: solution exr:lcol-many-sides
Ci sono $k^k$ insiemi che contengono un colore da ciascun $A_i$, e sono le liste del lato grande. Una colorazione del lato piccolo sceglie $c(a_i) \in A_i$, e l'insieme $\{c(a_1), \dots, c(a_k)\}$ è la lista di qualche vertice $b$ del lato grande. Tutti i colori di $L(b)$ sono usati dai vicini di $b$, quindi $b$ non ha alcun colore.
:::

::: solution exr:lcol-thomassen-paper
L'articolo dimostra l'enunciato del @thm:lcol-thomassen con gli stessi due casi, e raggiunge un grafo piano generale aggiungendo archi, come nel @thm:lcol-five-choosable.
:::

::: solution exr:lcol-voigt-paper
Il grafo di Voigt ha 238 vertici, e $H$ ne ha 86. In entrambi pochi vertici sono costretti a prendere una coppia cattiva di colori, e un gadget attaccato a loro non si può colorare con quella coppia.
:::

::: solution exr:lcol-galvin-paper
L'articolo segue il @lem:lcol-stable-kernel e il @thm:lcol-kernel-coloring. Due archi paralleli ricevono un arco in ciascuna direzione, e i gradi uscenti restano al più $\Delta - 1$.
:::

::: solution exr:lcol-alon-tarsi-paper
Se il coefficiente di $x_1^{d_1} \cdots x_n^{d_n}$ in un polinomio di grado $d_1 + \dots + d_n$ non è zero, il polinomio non è zero su $S_1 \times \dots \times S_n$ quando $|S_i| > d_i$. Per $\prod (x_u - x_v)$ sugli archi, questo coefficiente è, a meno del segno, il numero dei sottografi euleriani pari meno il numero di quelli dispari.
:::
