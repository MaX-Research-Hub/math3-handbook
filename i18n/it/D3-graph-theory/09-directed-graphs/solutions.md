---
title: Soluzioni
source: content/D3-graph-theory/09-directed-graphs/solutions.md
source_hash: "207c9141"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:dig-basics
1. Il vertice 1 deve venire per primo e il vertice 4 per ultimo, quindi gli ordini sono $1, 2, 3, 4$ e $1, 3, 2, 4$.
2. Il primo membro dell'@eq:dig-degree-sum è 0 per ogni insieme $X$, quindi $a^{+}(X) = a^{-}(X)$.
3. Parti da un vertice qualsiasi e segui gli archi uscenti il più a lungo possibile. Nessun vertice si ripete, poiché il grafo non ha cicli orientati, quindi la passeggiata si ferma dopo al più $n$ passi, in un pozzo. L'ultimo vertice di un ordine topologico è anch'esso un pozzo.
:::

::: answer chk:dig-strong
1. Le componenti sono $\{1, 2, 3\}$, $\{4, 5\}$ e $\{6\}$. La condensazione è il cammino $\{1, 2, 3\} \to \{4, 5\} \to \{6\}$, dagli archi $34$ e $56$.
2. Se $D$ è forte, un cammino da un vertice di $X$ a un vertice esterno a $X$ usa un arco che esce da $X$. Viceversa, sia $R$ l'insieme dei vertici che $v$ raggiunge. Nessun arco esce da $R$, quindi $R = V$. Questo vale per ogni $v$, quindi $D$ è forte.
3. $K_4$ e $K_{2,3}$ sono connessi e non hanno ponti, quindi ammettono orientazioni forti per il @thm:dig-robbins. Ogni arco di $P_4$ è un ponte, quindi $P_4$ non ne ha nessuno.
:::

::: answer chk:dig-tournaments
1. Ci sono $2^3 = 8$ tornei. Due di essi sono cicli orientati, e gli altri 6 sono transitivi, uno per ogni ordine di $1, 2, 3$.
2. L'inserimento binario prova prima 3. Il vertice $v$ perde contro 3, quindi prova 4, e $v$ batte 4. Così ottiene $1 \to 2 \to 3 \to v \to 4$. La dimostrazione vede $v \to 1$ e mette $v$ davanti: $v \to 1 \to 2 \to 3 \to 4$.
3. No. Un vertice batte l'altro, e chi perde non può raggiungere il vincitore.
:::

::: answer chk:dig-kings-scores
1. Le somme parziali di $(0, 2, 2, 2)$ sono $0, 2, 4, 6 \ge 0, 1, 3, 6$, quindi è una successione di punteggi. Per $(0, 0, 3, 3)$ la somma dei due punteggi minimi è $0 < 1$, quindi non lo è.
2. Solo 1 è un re, poiché nessun altro vertice raggiunge 1.
3. $\binom{5}{3} - 5 \binom{2}{2} = 10 - 5 = 5$.
:::

::: answer chk:dig-gallai-roy
1. Colora il ciclo $v_1 \dots v_5$ con $1, 2, 1, 2, 3$ e orienta ogni arco dal colore minore al maggiore. Un cammino cresce di colore, quindi $\ell(D) \le 2$, e $v_3 \to v_4 \to v_5$ ha due archi. Se $\ell(D) = 1$, allora il @thm:dig-gallai-roy darebbe $\chi(C_5) \le 2$, il che è falso.
2. $P(C_4, -1) = (-2)^4 + (-2) = 14$, quindi $C_4$ ha 14 orientazioni acicliche. Infatti solo 2 delle 16 orientazioni sono cicli orientati.
3. Nessun cammino ha due archi, poiché il suo vertice intermedio non sarebbe né una sorgente né un pozzo. Quindi $\ell(D) \le 1$, $\chi(G) \le 2$, e $G$ è bipartito.
:::

::: answer chk:dig-de-bruijn
1. Le otto parole, lette da ogni posizione, anche oltre la fine, sono $000$, $001$, $010$, $101$, $011$, $111$, $110$ e $100$. Queste sono tutte le parole binarie di lunghezza 3.
2. Ha $3^1 = 3$ vertici e $3^2 = 9$ archi, tre dei quali lacci.
3. Sì. Il vertice 1 ha grado entrante e uscente 2, gli altri hanno 1 e 1, e il grafo sottostante è connesso. Un circuito euleriano è $1 \to 2 \to 3 \to 1 \to 4 \to 1$.
:::

::: answer chk:dig-kernels
1. Decidi dalla fine con l'@eq:dig-kernel-rule: 5 è dentro, 4 è fuori, 3 è dentro, 2 è fuori, 1 è dentro. Il nucleo è $\{1, 3, 5\}$.
2. Un seminucleo è indipendente, quindi ha al più un vertice, e l'insieme vuoto non funziona. L'insieme $\{1\}$ funziona: $3 \to 1$ e $2 \to 3 \to 1$. Per simmetria ciascuno dei tre vertici dà un seminucleo, quindi non è unico.
3. Il grafo ha un pozzo, come nel @chk:dig-basics, e ogni pozzo appartiene al nucleo.
:::

## Esercizi

::: solution exr:dig-topological-count
Se $D$ ha un cammino hamiltoniano $v_1 \to \dots \to v_n$, ogni ordine topologico mette $v_i$ prima di $v_{i+1}$, quindi è $v_1, \dots, v_n$. Viceversa, sia $v_1, \dots, v_n$ l'unico ordine topologico. Se $v_i v_{i+1}$ non è un arco per un certo $i$, scambia $v_i$ e $v_{i+1}$. Nessun arco va da $v_{i+1}$ a $v_i$, quindi la nuova lista è di nuovo un ordine topologico, il che è falso. Quindi tutti gli archi $v_i v_{i+1}$ esistono, e formano un cammino hamiltoniano.
:::

::: solution exr:dig-strong-components
Le componenti sono $\{1, 2\}$, $\{3, 4, 5\}$ e $\{6, 7, 8\}$, con i cicli $1 \to 2 \to 1$, $3 \to 4 \to 5 \to 3$ e $6 \to 7 \to 8 \to 6$. La condensazione è il cammino $\{1, 2\} \to \{3, 4, 5\} \to \{6, 7, 8\}$, dagli archi $23$ e $46$. Rinumerando i vertici $0, \dots, 7$, `Strong` assegna alla componente pozzo $\{6, 7, 8\}$ il numero 0 e alla componente sorgente il numero 2.
:::

::: solution exr:dig-scores
Le nove successioni che soddisfano l'@eq:dig-landau sono $(0, 1, 2, 3, 4)$, $(0, 1, 3, 3, 3)$, $(0, 2, 2, 2, 4)$, $(0, 2, 2, 3, 3)$, $(1, 1, 1, 3, 4)$, $(1, 1, 2, 2, 4)$, $(1, 1, 2, 3, 3)$, $(1, 2, 2, 2, 3)$ e $(2, 2, 2, 2, 2)$. Per l'@exr:dig-strong-scores quelle forti sono quelle le cui somme parziali, prima dell'ultima, restano strettamente sopra $0, 1, 3, 6$: $(1, 1, 2, 3, 3)$, $(1, 2, 2, 2, 3)$ e $(2, 2, 2, 2, 2)$.
:::

::: solution exr:dig-transitive-triangle
Un torneo transitivo non ha alcun ciclo orientato, per la @prop:dig-transitive. Viceversa, sia $T$ non transitivo. Allora $u \to v$ e $v \to w$ per alcuni $u, v, w$, ma non $u \to w$. I vertici $u$ e $w$ sono distinti, poiché gli archi $uv$ e $vu$ non possono entrambi esserci. Quindi $w \to u$, e $u \to v \to w \to u$ è un ciclo orientato di lunghezza 3.
:::

::: solution exr:dig-count-n4
I tornei transitivi danno $(0, 1, 2, 3)$, uno per ciascuno dei $4! = 24$ ordini. Per $(1, 1, 1, 3)$, scegli il vertice che batte tutti gli altri e uno dei 2 cicli orientati sul resto: $4 \cdot 2 = 8$. Per $(0, 2, 2, 2)$, scegli nello stesso modo il vertice che perde contro tutti gli altri: 8. I restanti $64 - 40 = 24$ tornei hanno $(1, 1, 2, 2)$, poiché non esistono altre successioni di punteggi.
:::

::: solution exr:dig-unique-path
Per la @prop:dig-transitive il torneo viene da un ordine $v_1, \dots, v_n$, con $v_i \to v_j$ per $i < j$. Ogni arco va in avanti in questo ordine, quindi un cammino orientato visita i suoi vertici in ordine crescente. Un cammino attraverso tutti i vertici è allora $v_1 \to v_2 \to \dots \to v_n$, e questo è un cammino. Quindi ce n'è esattamente uno. L'@exr:dig-topological-count dà lo stesso risultato, poiché un cammino hamiltoniano di un grafo aciclico è un ordine topologico.
:::

::: solution exr:dig-de-bruijn-3-2
I vertici sono le lettere $0, 1, 2$, e $a \to b$ è un arco per ogni $a$ e ogni $b$, un laccio quando $a = b$. Un circuito euleriano da 0 è
$$ 0 \to 0 \to 1 \to 0 \to 2 \to 1 \to 1 \to 2 \to 2 \to 0 , $$
e le sue ultime lettere danno la successione $0\,1\,0\,2\,1\,1\,2\,2\,0$. Le sue nove parole, lette anche oltre la fine, sono $01, 10, 02, 21, 11, 12, 22, 20, 00$. `DeBruijn(3, 2)` restituisce questa successione.
:::

::: solution exr:dig-three-kings
Prima dimostriamo il suggerimento. Sia $I$ l'insieme dei vertici che battono $u$, con $I$ non vuoto, e sia $w$ un re del sottotorneo su $I$, per il @thm:dig-landau-king. Allora $w$ raggiunge ogni vertice di $I$ in al più due passi dentro $I$. Batte $u$, e raggiunge ogni vertice che $u$ batte lungo $w \to u \to x$. Quindi $w$ è un re di $T$.

Ora sia $v$ un re di $T$. Qualche vertice batte $v$, quindi il suggerimento dà un re $w$ che batte $v$. Qualche vertice batte $w$, quindi il suggerimento dà un re $x$ che batte $w$. Allora $x \ne w$, e $x \ne v$ poiché $w$ batte $v$. Quindi $v$, $w$ e $x$ sono tre re.
:::

::: solution exr:dig-robbins-dfs
Ogni arco dell'albero si allontana da $r$, quindi $r$ raggiunge ogni vertice. Per la @prop:conn-dfs-ancestor, ogni arco che non è nell'albero unisce un vertice a uno dei suoi antenati, quindi punta verso l'antenato. Sia $v \ne r$, sia $p$ il suo genitore, e sia $S$ l'insieme dei discendenti di $v$, con $v$ in $S$. L'arco $vp$ non è un ponte, quindi qualche altro arco unisce $S$ a un vertice esterno a $S$. L'unico arco dell'albero che esce da $S$ è $vp$, quindi questo arco unisce un discendente $x$ di $v$ a un antenato proprio $y$ di $v$. Allora $v$ raggiunge $x$ lungo archi dell'albero e poi $y$. Quindi ogni vertice raggiunge un vertice più vicino alla radice, e per induzione sulla profondità ogni vertice raggiunge $r$. Quindi l'orientazione è forte.
:::

::: solution exr:dig-camion-direct
Un torneo forte non ha un vertice che batte tutti gli altri, poiché nessun altro vertice potrebbe raggiungerlo. Quindi $T$ non è transitivo, e per la @prop:dig-transitive ha un ciclo orientato. Sia $C = v_0 \to v_1 \to \dots \to v_{k-1} \to v_0$ il più lungo, e supponi $k < n$. In un torneo ogni ciclo orientato ha almeno 3 vertici, quindi $k \ge 3$. Se un vertice $x$ esterno a $C$ batte un vertice di $C$ e perde contro un altro, allora $v_i \to x \to v_{i+1}$ per un certo $i$, e possiamo inserire $x$ in $C$. Altrimenti sia $A$ l'insieme dei vertici esterni a $C$ che battono tutti i vertici di $C$, e $B$ quelli che perdono contro tutti i vertici di $C$. Come nella dimostrazione del @thm:dig-moon, $A$ e $B$ non sono vuoti, e qualche $b \in B$ batte qualche $a \in A$. Allora $v_0 \to b \to a \to v_2 \to \dots \to v_{k-1} \to v_0$ è un ciclo di lunghezza $k + 1$. Entrambi i casi contraddicono la scelta di $C$, quindi $k = n$.
:::

::: solution exr:dig-strong-scores
Sia $T$ non forte. Per la discussione dopo il @thm:dig-moon, le componenti forti si dispongono in una fila $T_1, \dots, T_k$ con $k \ge 2$. Sia $m < n$ il numero di vertici di $T_k$. I suoi vertici vincono solo dentro $T_k$, quindi i loro punteggi sono al più $m - 1$ e la loro somma è $\binom{m}{2}$. Ogni altro vertice batte tutti i vertici di $T_k$, quindi il suo punteggio è almeno $m$. Quindi gli $m$ punteggi minimi appartengono a $T_k$, e $s_1 + \dots + s_m = \binom{m}{2}$.

Viceversa, sia $s_1 + \dots + s_k = \binom{k}{2}$ per un certo $k < n$, e sia $X$ l'insieme dei $k$ vertici con questi punteggi. Vincono $\binom{k}{2}$ partite tra loro, quindi non vincono nessuna partita contro gli altri vertici. Nessun arco esce da $X$, quindi $T$ non è forte.
:::

::: solution exr:dig-richardson-strong
Siano $W_1$ e $W_2$ due passeggiate da $r$ a $v$ le cui lunghezze hanno parità diverse, e sia $P$ una passeggiata da $v$ a $r$. Allora $W_1 P$ e $W_2 P$ sono passeggiate chiuse, e una di esse ha lunghezza dispari. Una passeggiata chiusa di lunghezza dispari contiene un ciclo orientato di lunghezza dispari: se un vertice si ripete al suo interno, essa si spezza in due passeggiate chiuse più corte, e una di esse è dispari. Ciò contraddice l'ipotesi.

Quindi ogni vertice $v$ ha una parità $p(v)$, la parità di ogni passeggiata da $r$ a $v$, e $p(w) \ne p(v)$ per ogni arco $vw$. Sia $K$ l'insieme dei vertici con $p(v) = 0$, cioè quelli a distanza pari da $r$. Nessun arco ha entrambi gli estremi in $K$, quindi $K$ è indipendente. Se $D$ ha un solo vertice, $K = \{r\}$. Altrimenti ogni vertice $v \notin K$ ha un arco $vw$ uscente da esso, poiché $D$ è forte, e $p(w) = 0$, quindi $w \in K$. Quindi $K$ è un nucleo.
:::

::: solution exr:dig-insertion-count
Fissa l'algoritmo ed eseguilo sugli $n!$ tornei transitivi sugli $n$ vertici. Le sue domande e le loro risposte formano un albero binario, e ogni ingresso porta a una foglia. In un torneo transitivo l'unico cammino hamiltoniano è l'ordine del torneo, per l'@exr:dig-unique-path. Ordini diversi danno cammini diversi, quindi gli $n!$ ingressi terminano in $n!$ foglie diverse. Un albero binario di profondità $d$ ha al più $2^d$ foglie, quindi $2^d \ge n!$ e $d \ge \log_2 n!$. Poiché $\log_2 n! = n \log_2 n - O(n)$, l'inserimento binario è ottimale a meno dei termini di ordine inferiore.
:::

::: solution exr:dig-robbins-paper
Robbins si chiede quando le strade di una città possono tutte essere rese a senso unico in modo che si possa ancora andare in auto da un luogo qualsiasi a un altro. La sua risposta è il @thm:dig-robbins: esattamente quando nessuna strada è un ponte. La sua dimostrazione fa crescere una parte orientata in modo forte del grafo aggiungendo cammini con entrambi gli estremi in essa, come fa qui la dimostrazione per orecchie.
:::

::: solution exr:dig-landau-paper
Landau studiò le relazioni di dominanza tra i membri di un gruppo di animali, come l'ordine di beccata delle galline, e chiese quali liste di numeri di vittorie possano verificarsi. La sua dimostrazione del teorema dei punteggi è più lunga di quella qui data. Molte dimostrazioni brevi sono arrivate dopo, e la dimostrazione con il teorema di Hall è una di queste. Trasforma la questione in un problema di accoppiamento tra partite e vittorie.
:::

::: solution exr:dig-semi-kernel-paper
Chvátal e Lovász trovano un insieme indipendente $S$ tale che ogni vertice esterno a $S$ può essere raggiunto da $S$ con un cammino di lunghezza al più 2. Applicata al grafo con tutti gli archi invertiti, questa è il @thm:dig-semi-kernel. La loro induzione toglie un vertice insieme alle teste degli archi uscenti da esso, che è la nostra dimostrazione con gli archi invertiti.
:::
