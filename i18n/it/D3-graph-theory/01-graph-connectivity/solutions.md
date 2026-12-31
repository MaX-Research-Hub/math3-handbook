---
title: Soluzioni
source: content/D3-graph-theory/01-graph-connectivity/solutions.md
source_hash: "ff895e4d"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:kcon-separators
1. Il vertice comune disconnette il grafo, quindi $\kappa = 1$. Ogni arco appartiene a un triangolo, quindi nessun arco è un ponte, e $\kappa' = 2 = \delta$.
2. Dividi $Q_3$ in due 4-cicli $C$ e $C'$ uniti da un accoppiamento perfetto. Se entrambi i vertici tolti appartengono a $C$, il ciclo $C'$ resta intatto e ogni vertice rimasto di $C$ ha il suo compagno in $C'$. Se uno appartiene a ciascuno, $C$ e $C'$ diventano cammini e si perdono al più due dei quattro archi dell'accoppiamento. Quindi $\kappa(Q_3) \ge 3 = \delta$.
3. Avere più di $k$ vertici fa parte della definizione. Per il @thm:kcon-whitney-inequality, $\delta \ge k$, quindi il lemma delle strette di mano dà almeno $(k + 1)k/2$ archi.
:::

::: answer chk:kcon-blocks
1. I blocchi di $P_5$ sono i suoi quattro archi e i suoi tre vertici interni sono vertici di taglio. I due triangoli sono i blocchi del secondo grafo e il loro vertice comune è il vertice di taglio.
2. Un cammino: l'aquilone su $a, b, c, d$, poi $d$, il 4-ciclo su $d, e, f, g$, poi $f$, il ponte $fh$, poi $h$ e il triangolo su $h, i, j$.
3. Il vertice $e$ con il suo figlio $k$, poiché $\mathrm{low}(k) = 5 = \mathrm{pre}(e)$. La radice $a$ ha un solo figlio.
:::

::: answer chk:kcon-ears
1. Ha $6 - 4 + 1 = 3$ cammini, quindi due orecchie: per esempio il ciclo $1\,2\,3\,1$, l'orecchia $1\,4\,2$ e l'orecchia $3\,4$.
2. Il vertice comune è un vertice di taglio. Un triangolo è $P_0$ e l'altro è un'orecchia chiusa.
3. I vertici $5$, $6$, $8$ e $9$. Il vertice $7$ ha grado 3.
:::

::: answer chk:kcon-three-connected
1. Sì. Con i lati $a_1, a_2, a_3$ e $b_1, b_2, b_3$, la contrazione di $a_1b_1$ dà un mozzo adiacente al 4-ciclo $a_2\,b_2\,a_3\,b_3$, cioè la ruota $W_4$.
2. Tutti e dodici. Siano $x, y$ nel 4-ciclo $C$ di una divisione di $Q_3$ in due 4-cicli $C$ e $C'$ uniti da un accoppiamento, e sia $z$ un terzo vertice. Se $z \in C$, l'ultimo vertice di $C$ è unito dall'accoppiamento a $C'$, che è intatto. Se $z \in C'$, allora $C - \{x, y\}$ è un arco e $C' - z$ è un cammino, e uno dei due archi di accoppiamento da $C - \{x, y\}$ evita $z$. Quindi nessun insieme $\{x, y, z\}$ separa $Q_3$, e il @lem:kcon-bad-contraction si applica.
3. Un vicino sul bordo di $v$ ha come vicini $h$, $v$ e un altro vertice del bordo, e $h$ e $v$ diventano un unico vertice.
:::

::: answer chk:kcon-menger
1. $000\,100\,110\,111$, $000\,010\,011\,111$ e $000\,001\,101\,111$.
2. Nessun insieme di altri vertici separa vertici adiacenti, poiché l'arco $xy$ è un cammino che nessuno di questi insiemi incontra.
3. Per esempio $0\,1\,3$, $0\,2\,4$, $0\,9\,7\,5$ e $0\,8\,6$.
:::

::: answer chk:kcon-directed
1. Il ciclo $1 \to 2 \to 3 \to 4 \to 1$. Entrambe le somme nell'@eq:kcon-directed-handshake valgono $4 = \lvert A(D) \rvert$.
2. Il primo cammino è $s\,a\,b\,t$. La visita successiva va da $s$ a $c$ e $b$, ritorna lungo $ba$ fino ad $a$, e poi a $d$, ma non a $t$. Quindi $X = \{s, a, b, c, d\}$ e solo l'arco $bt$ esce da $X$.
3. Un taglio per archi minimo ha il vertice $0$ da una parte. Un insieme separante minimo può contenere $0$.
:::

::: answer chk:kcon-mader
1. Qui $\gamma = 4$ e un sottografo ricco richiede più di $4(n_H - 2)$ archi. Questo supera $\binom{n_H}{2}$ per $n_H = 4, 5, 6$, e per $n_H = 7$ forza $K_7$. Quindi $H = K_7$, che è 6-connesso.
2. Dà $n_H \ge 2k + 1$ e rende $H - v$, $H_1$ e $H_2$ candidati per la minimalità di $H$. Senza di esso, $K_1$ sarebbe ricco per $k \ge 2$, poiché $0 > \gamma(1 - k)$.
:::

## Esercizi

::: solution exr:kcon-small-values
Nell'ordine della lista: $\kappa = \kappa' = \delta = 2$; $\kappa = \kappa' = \delta = 3$; $\kappa = \kappa' = \delta = 3$; $\kappa = \kappa' = 1$, dal vertice di taglio $d$ e dal ponte $fh$, con $\delta = 2$; e $\kappa = \kappa' = \delta = 4$.
:::

::: solution exr:kcon-blocks-example
I vertici di taglio sono $3, 4, 5, 6, 7$ e i ponti sono $34$, $67$ e $5\,10$. I blocchi sono $\{1, 2, 3\}$, $\{3, 4\}$, $\{4, 5, 6\}$, $\{5, 10\}$, $\{6, 7\}$ e $\{7, 8, 9\}$. Nell'albero, $\{4, 5, 6\}$ è unito a $4$, $5$ e $6$, e questi conducono a $\{3, 4\}$, $3$, $\{1, 2, 3\}$, a $\{5, 10\}$ e a $\{6, 7\}$, $7$, $\{7, 8, 9\}$. I blocchi foglia sono $\{1, 2, 3\}$, $\{5, 10\}$ e $\{7, 8, 9\}$.
:::

::: solution exr:kcon-cube-ears
Ha $12 - 8 + 1 = 5$ cammini, per esempio $P_0 = 000\,001\,011\,010\,000$, $P_1 = 000\,100\,101\,001$, $P_2 = 010\,110\,111\,011$, $P_3 = 100\,110$ e $P_4 = 101\,111$.
:::

::: solution exr:kcon-cube
Il @thm:kcon-whitney-inequality dà $\kappa(Q_d) \le d$. Per $\kappa(Q_d) \ge d$ usa l'induzione su $d$, con $Q_1 = K_2$. Siano $Q'$ e $Q''$ le due copie di $Q_{d-1}$ e sia $S$ un insieme di al più $d - 1$ vertici. Se $S$ incontra entrambe le copie, ciascuna perde al più $d - 2$ vertici e resta connessa per induzione. Al massimo $d - 1 < 2^{d-1}$ archi di accoppiamento incontrano $S$, quindi ne resta uno che unisce le due parti. Se $S$ appartiene a $Q'$, allora $Q''$ è intatto e ogni vertice di $Q' - S$ ha il suo compagno in $Q''$.
:::

::: solution exr:kcon-leaf-block
Per la @prop:kcon-blocks-meet, un vertice $u$ che non è un vertice di taglio appartiene a un solo blocco, con tutti i suoi archi. Se un blocco foglia fosse un arco $cu$ con il vertice di taglio $c$, allora $u$ avrebbe grado 1. Quindi un blocco foglia ha almeno tre vertici ed è 2-connesso. I vertici di taglio non sono foglie dell'albero, quindi questo ha almeno due blocchi foglia. Due triangoli uniti da un arco mostrano l'ultima parte.
:::

::: solution exr:kcon-line-graph
Un cammino di $L(G')$ da $x'x$ a $yy'$ è una sequenza $x'x, e_1, \dots, e_{r-1}, yy'$ in cui archi consecutivi condividono un estremo. Qui $e_1$ ha l'estremo $x$ e $e_{r-1}$ ha l'estremo $y$, quindi $e_1, \dots, e_{r-1}$ contengono un cammino di $G$ da $x$ a $y$. Viceversa, un cammino di $G$ da $x$ a $y$ dà un cammino di $L(G')$ nello stesso modo. Quindi cammini internamente disgiunti di $L(G')$ danno cammini di $G$ disgiunti sugli archi, e viceversa. Un insieme di archi di $G$ incontra ogni cammino da $x$ a $y$ esattamente quando incontra ogni cammino da $x'x$ a $yy'$ in $L(G')$. Poiché $x'x$ e $yy'$ non sono adiacenti, la seconda parte del @thm:kcon-menger in $L(G')$ è il @thm:kcon-menger-edge in $G$.
:::

::: solution exr:kcon-diameter-two
Sia $\delta = \delta(G)$, supponi che un taglio minimo d'archi $[X, \overline{X}]$ abbia $k < \delta$ archi e sia $a = \lvert X \rvert$. Un vertice di $X$ ha al più $a - 1$ vicini in $X$, quindi almeno $\delta - a + 1$ in $\overline{X}$. Se $a \le \delta$, il taglio ha almeno $a(\delta - a + 1) \ge \delta$ archi, poiché $a(\delta - a + 1) - \delta = (a - 1)(\delta - a) \ge 0$. Quindi $\lvert X \rvert > \delta > k$ e nello stesso modo $\lvert \overline{X} \rvert > k$. I $k$ archi del taglio toccano al più $k$ vertici da ogni parte. Quindi un certo $x \in X$ e un certo $y \in \overline{X}$ non hanno vicini oltre il taglio, perciò non sono adiacenti e non hanno vicini in comune, una contraddizione.
:::

::: solution exr:kcon-dirac-sharp
Per l'esempio della @sec:kcon-separators, $\kappa(K_{k,k+1}) = k$. Un ciclo passa alternativamente da un lato all'altro, quindi ha al più $k$ vertici su ogni lato.
:::

::: solution exr:kcon-block-tree
Il grafo dei blocchi è bipartito, quindi $r \ge 2$, e i blocchi $B_i$ sono distinti, con $c_i \in B_i \cap B_{i+1}$ e $B_{r+1} = B_1$. Sia $H = B_1 \cup \dots \cup B_r$ e $w \in H$. Le parti $B_i - w$ sono connesse e le parti consecutive si incontrano in $c_i$ a meno che $w = c_i$. Una catena chiusa di parti connesse, con al più un legame spezzato, è connessa, quindi $H - w$ è connesso. Quindi $H$ è connesso e non ha vertici di taglio. È più grande di $B_1$, poiché $B_2$ ha almeno due vertici e condivide solo $c_1$ con $B_1$. Questo contraddice la massimalità di $B_1$.
:::

::: solution exr:kcon-closed-ears
Per la @prop:conn-bridge-cycle, un grafo connesso non ha ponti esattamente quando ogni arco appartiene a un ciclo. Sia $H$ connesso senza ponti. Gli archi di un'orecchia $P$ da $a$ a $b$ appartengono al ciclo che $P$ forma con un cammino da $b$ ad $a$ in $H$, e un'orecchia chiusa è un ciclo. Quindi aggiungere orecchie e orecchie chiuse mantiene un grafo connesso e senza ponti.

Viceversa, sia $G$ 2-connesso per archi. Prendi il più grande sottografo $H$ con una decomposizione in orecchie chiuse, che esiste poiché ogni arco appartiene a un ciclo. Un arco di $G$ tra due vertici di $H$ è in $H$. Se $V(H) \ne V(G)$, prendi un arco $uv$ con $u \in H$ e $v \notin H$. Non è un ponte, quindi $G - uv$ ha un cammino da $v$ a $u$. Segui questo cammino fino al suo primo vertice $w$ in $H$. Con $uv$ in testa, questo è un'orecchia se $w \ne u$ e un'orecchia chiusa se $w = u$. Questo contraddice la scelta di $H$.
:::

::: solution exr:kcon-robbins
Sia $uv$ un ponte, orientato da $u$ a $v$, e sia $C$ la componente di $G - uv$ che contiene $v$. L'unico arco tra $C$ e il resto entra in $C$, quindi nessun cammino orientato esce da $C$.

Viceversa, prendi una decomposizione in orecchie chiuse con il @thm:kcon-closed-ears. Orienta $P_0$ attorno al ciclo e ogni orecchia successiva, aperta o chiusa, come un cammino orientato da un estremo all'altro. Se $H$ è forte e $P$ è un'orecchia da $a$ a $b$, ogni vertice interno di $P$ è raggiunto da $a$ e raggiunge $b$ lungo $P$. Quindi $H \cup P$ è forte.
:::

::: solution exr:kcon-halin-two
Prendi una decomposizione in orecchie $P_0, \dots, P_k$. Se $k = 0$, allora $G$ è un ciclo. Se $k \ge 1$ e $P_k$ è un arco $e$, allora $P_0, \dots, P_{k-1}$ è una decomposizione in orecchie di $G - e$, che è quindi 2-connesso. Quindi $P_k$ ha un vertice interno, che ha grado 2.
:::

::: solution exr:kcon-edge-mader
Il sottografo $H$ scelto ha $n_H \ge 2$, poiché $K_1$ non soddisfa la condizione. Supponi che un taglio d'archi $[X, \overline{X}]$ di $H$ abbia al più $k - 1$ archi. I sottografi indotti da $X$ e da $\overline{X}$ hanno meno vertici di $H$, quindi non soddisfano la condizione. Allora
$$ m_H \le (k - 1)(\lvert X \rvert - 1) + (k - 1)(\lvert \overline{X} \rvert - 1) + (k - 1) = (k - 1)(n_H - 1) , $$
una contraddizione. Il grado medio almeno $2k - 2$ dà $m \ge (k - 1)n > (k - 1)(n - 1)$. Questa soglia è circa la metà del $4k$ del @thm:kcon-mader.
:::

::: solution exr:kcon-whitney-sharp
Siano $H_1$ e $H_2$ copie di $K_{c+1}$. Scegli i vertici $x_1, \dots, x_b$ di $H_1$ e $u_1, \dots, u_a$ di $H_2$. Aggiungi gli archi $x_iu_i$ per $i \le a$ e $x_iu_a$ per $a < i \le b$. Poiché $b \le c$, qualche vertice di $H_1$ mantiene grado $c$, quindi $\delta = c$. L'insieme $\{u_1, \dots, u_a\}$ separa le due copie, e i $b$ archi nuovi formano un taglio d'archi, quindi $\kappa \le a$ e $\kappa' \le b$. Un insieme di meno di $a$ vertici, o di meno di $b \le c$ archi, lascia entrambe le copie connesse e non tocca uno degli archi $x_iu_i$ con $i \le a$, o un arco nuovo. Quindi $\kappa = a$ e $\kappa' = b$.
:::

::: solution exr:kcon-fewer-pairs
Il numero locale di ogni coppia non adiacente è almeno $k$. Sia $S$ un insieme separante con $k$ vertici e sia $i$ il più piccolo indice con $v_i \notin S$, quindi $i \le k + 1$. Un vertice $w$ in un'altra componente di $G - S$ ha un indice maggiore di $i$, non è adiacente a $v_i$ e ha $\kappa(v_i, w) \le k$.

In `Kappa`, la variabile `best` non scende mai sotto $k$. Cambia il ciclo esterno in `for s := 0; s < n && s <= best; s++`, dove `s` rappresenta $v_{s+1}$. Il ciclo raggiunge $s = i - 1$ e poi `best` diventa $k$, quindi si ferma dopo $s = k$. Esegue `Local` al più $(k + 1)n$ volte.
:::

::: solution exr:kcon-konig-menger
In un grafo bipartito con i lati $A$ e $B$, i cammini $A$-$B$ sono gli archi. Cammini $A$-$B$ a due a due disgiunti formano un accoppiamento e un insieme che separa $A$ da $B$ è una copertura di vertici. Quindi la prima parte del @thm:kcon-menger è il teorema di Kőnig.

Per il teorema di Hall, sia $C$ una copertura di vertici minima e $S = A \setminus C$. Allora $N(S) \subseteq C \cap B$, quindi $\lvert C \rvert \ge \lvert A \rvert - \lvert S \rvert + \lvert N(S) \rvert \ge \lvert A \rvert$ se vale la condizione di Hall. Il teorema di Kőnig dà un accoppiamento con $\lvert A \rvert$ archi.
:::

::: solution exr:kcon-goring-directed
Non funziona il passo che riporta i cammini da $D/e$ a $D$. Un cammino orientato può entrare in $v_e$ con un arco entrante in $y$ e uscire con un arco uscente da $x$. In $D$ avrebbe bisogno di un arco da $y$ a $x$, e potrebbe non esserci.

Costruisci $D'$: dividi ogni vertice $v$ in $v^{-}$ e $v^{+}$ con l'arco $v^{-}v^{+}$ e trasforma ogni arco $uv$ in $u^{+}v^{-}$. Aggiungi $s$ con gli archi $sa^{-}$ per $a \in A$, e $t$ con gli archi $b^{+}t$ per $b \in B$. Solo l'arco $v^{-}v^{+}$ esce da $v^{-}$ o entra in $v^{+}$. Quindi cammini disgiunti sugli archi da $s$ a $t$ passano per insiemi disgiunti di vertici e danno cammini orientati $A$-$B$ disgiunti in $D$.

Per il @thm:kcon-menger-directed, un insieme $F$ con tanti archi quanti il numero massimo di questi cammini incontra ogni cammino da $s$ a $t$. Sostituisci $v^{-}v^{+}$ con $v$, $u^{+}v^{-}$ con $u$, $sa^{-}$ con $a$ e $b^{+}t$ con $b$. Un cammino orientato $A$-$B$ di $D$ dà un cammino di $D'$ da $s$ a $t$. Usa un arco di $F$, quindi passa per il vertice che sostituisce questo arco. Quindi il nuovo insieme separa $A$ da $B$.
:::
