---
title: Gruppi di Artin ad angoli retti
source: content/G17-geometric-group-theory/11-cube-complexes/04-spcc-raag.md
source_hash: "ef0692e2"
translator: agent
reviewed_by: ""
---

In questo capitolo $\Gamma$ è un grafo finito con insieme dei vertici $V$, senza lacci e senza lati doppi.

::: definition def:spcc-raag (Gruppo di Artin ad angoli retti)
Il **gruppo di Artin ad angoli retti** di $\Gamma$ è
$$ A_\Gamma = \langle V \mid [u, v] \text{ per ogni lato } uv \text{ di } \Gamma \rangle . $$
:::

Quindi i vertici uniti commutano. Nei diagrammi dei gruppi di Coxeter la convenzione è diversa: lì due generatori commutano se *non* sono uniti.

::: example ex:spcc-raags (Quattro grafi)
1. Se tutti i vertici sono uniti, $A_\Gamma = \mathbb{Z}^n$ con $n = |V|$. Se non c'è nessun lato, $A_\Gamma$ è il gruppo libero $F_n$.
2. Sia $\Gamma$ un quadrato con vertici $a, b, c, d$ in quest'ordine. Allora $a$ e $c$ generano un gruppo libero, così pure $b$ e $d$, e ognuno tra $a, c$ commuta con ognuno tra $b, d$. Le relazioni sono quelle di un prodotto diretto, quindi $A_\Gamma = F_2 \times F_2$.
3. Se $\Gamma$ è l'unione di due grafi $\Gamma_1$, $\Gamma_2$ senza lati tra loro, allora $A_\Gamma = A_{\Gamma_1} * A_{\Gamma_2}$.
4. Il gruppo $A$ della Sezione 11.1 è $A_\Gamma$ per il cammino con quattro vertici.
:::

## Parole ridotte

Una *lettera* è $v$ oppure $v^{-1}$ con $v \in V$. Due lettere sono *unite* se i loro vertici sono uniti, quindi $v$ non è unita a $v^{-1}$ né a se stessa. Uno *scambio* scambia di posto due lettere vicine e unite di una parola. Scrivi $w \sim w'$ se degli scambi portano da $w$ a $w'$. Una parola è *ridotta* se nessuna successione di scambi produce una parola con due lettere contigue della forma $y\,y^{-1}$, dove $y$ è una lettera.

::: lemma lem:spcc-cancel (Da dove nasce una cancellazione)
Una parola $w$ non è ridotta esattamente quando $w = p\,y\,u\,y^{-1}q$ con parole $p, u, q$ e una lettera $y$ unita a ogni lettera di $u$.
:::

::: proof
Se $w$ ha questa forma, porta $y^{-1}$ a sinistra attraverso $u$ con scambi. Ora supponi che degli scambi portino da $w$ a una parola con lettere contigue $y\,y^{-1}$. Seguiamo queste due lettere a ritroso fino a $w$. Uno scambio non riguarda mai due lettere con lo stesso vertice, quindi $y$ precede $y^{-1}$ in $w$. Una lettera che in $w$ sta tra loro ha lasciato quel posto, quindi è stata scambiata con $y$ o con $y^{-1}$, ed è unita a $y$.
:::

::: theorem thm:spcc-normal-form (Forma normale)
1. Ogni parola si può trasformare in una parola ridotta con scambi e cancellazioni di lettere contigue $y\,y^{-1}$.
2. Due parole ridotte danno lo stesso elemento di $A_\Gamma$ esattamente quando degli scambi portano dall'una all'altra.
3. Le parole ridotte di $g$ sono le parole più corte di $g$. In particolare, una parola ridotta non vuota non è $1$.
:::

Quindi, fissato un ordine delle lettere, ogni $g$ ha una *forma normale*: la prima tra le sue parole ridotte nell'ordine lessicografico.

::: proof
1\. Se una parola non è ridotta, degli scambi producono lettere contigue che si cancellano. La parola diventa più corta, quindi il processo termina.

2\. Gli scambi non cambiano l'elemento. Per il viceversa sia $R$ l'insieme delle classi $[w]$ delle parole ridotte rispetto a $\sim$. Facciamo agire $A_\Gamma$ su $R$. Diciamo che $w$ *inizia con* una lettera $x$ se $w \sim xu$ per qualche parola $u$.

*Rimozione di una lettera.* Sia $v \in V$. In uno scambio le lettere con vertice $v$ conservano il loro ordine. Quindi se $w \sim w'$ e cancelliamo da tutte e due le parole la prima lettera con vertice $v$, i risultati sono di nuovo equivalenti. In particolare $xu \sim xu'$ implica $u \sim u'$.

*Azione di una lettera $x$.* Sia $w$ ridotta. Se $w \sim x^{-1}u$, poni $x \cdot [w] = [u]$. Come abbiamo visto, la scelta di $u$ non conta, e $u$ è ridotta. Se $w$ non inizia con $x^{-1}$, poni $x \cdot [w] = [xw]$. Dimostriamo che $xw$ è ridotta. Altrimenti $xw = p\,y\,u\,y^{-1}q$ come nel @lem:spcc-cancel. La parola $p$ è vuota, poiché $w$ è ridotta. Quindi $y = x$ e $w = u\,x^{-1}q \sim x^{-1}u\,q$, una contraddizione.

*Inversi.* Vale $x^{-1} \cdot (x \cdot [w]) = [w]$. Nel primo caso $u$ non inizia con $x$, poiché $x^{-1}u$ è ridotta. Quindi $x^{-1} \cdot [u] = [x^{-1}u] = [w]$. Nel secondo caso $x^{-1} \cdot [xw] = [w]$. Quindi $x$ agisce come una biiezione, e $x^{-1}$ come la sua inversa.

*Relazioni.* Siano $x$ e $y$ lettere unite. Dimostriamo che $x \cdot (y \cdot [w]) = y \cdot (x \cdot [w])$.

- Supponi che $w$ non inizi né con $x^{-1}$ né con $y^{-1}$. Se $yw \sim x^{-1}u$, cancella da tutte e due la prima lettera con il vertice di $y$. Questo mostra che $w$ inizia con $x^{-1}$, una contraddizione. Quindi $x \cdot (y \cdot [w]) = [xyw]$. Allo stesso modo l'altro membro è $[yxw]$, e queste sono uguali.
- Sia $w \sim x^{-1}u$, e supponi che $w$ non inizi con $y^{-1}$. Allora $u$ non inizia con $y^{-1}$, poiché $x^{-1}y^{-1} \sim y^{-1}x^{-1}$. Quindi $y \cdot (x \cdot [w]) = [yu]$. D'altra parte $yw \sim yx^{-1}u \sim x^{-1}yu$, quindi $x \cdot (y \cdot [w]) = [yu]$. Il caso con $x$ e $y$ scambiati è analogo.
- Sia $w \sim x^{-1}u \sim y^{-1}u'$. Cancella da queste ultime due parole la prima lettera con il vertice di $y$. Ottieni $u' \sim x^{-1}u_0$ per una parola $u_0$. Quindi $y \cdot [w] = [x^{-1}u_0]$ e $x \cdot (y \cdot [w]) = [u_0]$. Inoltre $x^{-1}u \sim y^{-1}x^{-1}u_0 \sim x^{-1}y^{-1}u_0$, quindi $u \sim y^{-1}u_0$. Quindi $y \cdot (x \cdot [w]) = [u_0]$.

Per il @thm:pres-dyck il gruppo $A_\Gamma$ agisce su $R$. Sia $w = x_1 \cdots x_k$ ridotta. Nessuna coda $x_{i+1} \cdots x_k$ inizia con $x_i^{-1}$, quindi l'elemento $w$ manda la classe della parola vuota in $[w]$. Se due parole ridotte danno lo stesso elemento, le loro classi sono uguali.

3\. Per la parte 1 da ogni parola di $g$ arrivi a una parola ridotta di $g$ non più lunga. Per la parte 2 tutte le parole ridotte di $g$ hanno la stessa lunghezza. La parola vuota è l'unica parola della sua classe.
:::

::: corollary cor:spcc-subgroups (Sottogruppi e torsione)
1. Sia $\Delta$ un sottografo completo di $\Gamma$: alcuni vertici, con tutti i lati di $\Gamma$ tra loro. Il sottogruppo di $A_\Gamma$ generato dai vertici di $\Delta$ è $A_\Delta$.
2. $A_\Gamma$ non ha elementi di ordine finito tranne $1$.
:::

::: proof
1\. L'inclusione dei vertici dà un omomorfismo $A_\Delta \to A_\Gamma$. Prendi una parola ridotta di un elemento che non è $1$. Due sue lettere sono unite in $\Delta$ esattamente quando sono unite in $\Gamma$. Quindi la parola è ridotta anche per $\Gamma$, e l'immagine non è $1$.

2\. Sia $g \neq 1$. Gli elementi coniugati hanno lo stesso ordine, quindi supponi che nella classe di coniugio di $g$ nessun elemento abbia parole ridotte più corte. Sia $w$ una parola ridotta di $g$. Dimostriamo che $w^k$ è ridotta per ogni $k \geq 1$. Allora $g^k \neq 1$.

Supponi che $w^k = p\,y\,u\,y^{-1}q$ come nel @lem:spcc-cancel. Le due lettere non stanno nella stessa copia di $w$. Se una copia intera sta tra loro, $u$ contiene la lettera $y$, ma $y$ non è unita a se stessa. Quindi stanno in copie contigue, $y$ in posizione $m$ di $w$ e $y^{-1}$ in posizione $n$. Se $n > m$, allora $u$ contiene la posizione $m$ della seconda copia, di nuovo una lettera $y$. Quindi $n < m$, e $w = t\,y^{-1}r\,y\,s$ con tutte le lettere di $s$ e $t$ unite a $y$. Allora $w \sim y^{-1}\,t\,r\,s\,y$. Quindi $g$ è coniugato all'elemento di $t\,r\,s$, che ha una parola più corta. Questa è una contraddizione.
:::

## Il complesso di Salvetti

Sia $(\mathbb{R}/\mathbb{Z})^V$ il toro con una circonferenza per ogni vertice di $\Gamma$. È un complesso cubico con un vertice $o$ e un cubo per ogni sottoinsieme $\sigma \subseteq V$: i punti del cubo aperto hanno coordinate in $(0, 1)$ per $v \in \sigma$ e $0$ per le altre. Una *clique* di $\Gamma$ è un insieme di vertici uniti a due a due. L'insieme vuoto e i vertici singoli sono clique.

::: definition def:spcc-salvetti (Complesso di Salvetti)
Il **complesso di Salvetti** $S_\Gamma$ è l'unione dei cubi di $(\mathbb{R}/\mathbb{Z})^V$ che corrispondono alle clique di $\Gamma$.
:::

Il complesso ha un laccio $v$ per ogni $v \in V$, un quadrato per ogni lato e un $3$-cubo per ogni triangolo di $\Gamma$. Se $c_k$ è il numero delle clique con $k$ vertici, la caratteristica di Eulero è $\chi(S_\Gamma) = \sum_k (-1)^kc_k$. Per il cammino con quattro vertici vale $1 - 4 + 3 = 0$, e la @fig:spcc-salvetti mostra il link del vertice.

::: proposition prop:spcc-salvetti (Proprietà del complesso di Salvetti)
1. $\pi_1(S_\Gamma) = A_\Gamma$, e il laccio $v$ dà il generatore $v$.
2. $S_\Gamma$ è a curvatura non positiva. Il suo rivestimento universale $X_\Gamma$ è uno spazio CAT(0) contraibile, e $A_\Gamma$ ci agisce geometricamente.
3. $A_\Gamma$ ha un sottogruppo $\mathbb{Z}^m$ esattamente quando $\Gamma$ ha una clique con $m$ vertici.
:::

::: figure fig:spcc-salvetti {fig=g17-spcc-salvetti width=0.8}
Il link del vertice di $S_\Gamma$ per il cammino con vertici $a, b, c, d$. Ha due vertici per ogni lettera e quattro lati per ogni lato di $\Gamma$, quindi $8$ vertici e $12$ lati. Ogni lato di $\Gamma$ dà un laccio con quattro lati, e non c'è nessun triangolo.
:::

::: proof
1\. I quadrati sono incollati lungo le parole $[u, v]$ per i lati $uv$. Quindi l'enunciato è la @prop:cw-presentation, poiché celle di dimensione almeno $3$ non cambiano il gruppo (@thm:cw-two-skeleton).

2\. I lati orientati che partono da $o$ sono $v^+$ (il laccio $v$) e $v^-$ (il suo inverso) per $v \in V$. Un vertice del cubo di $\sigma$ è una scelta di un segno $\varepsilon_v$ per ogni $v \in \sigma$. Questa scelta dà il simplesso con vertici $v^{\varepsilon_v}$, $v \in \sigma$. Quindi i vertici di un simplesso sono distinti, e determinano $\sigma$ e i segni. Il link è un complesso simpliciale. Due vertici $u^\varepsilon$ e $v^\delta$ sono uniti esattamente quando $u$ e $v$ sono uniti in $\Gamma$. Un insieme di vertici uniti a due a due ha quindi al più un segno per ogni lettera, e le sue lettere formano una clique. Quindi è l'insieme dei vertici di un simplesso, e il link è flag. Ora usa il @cor:spcc-cover. Lo spazio $S_\Gamma$ è compatto, quindi l'azione è geometrica per il @cor:qiso-universal-cover.

3\. Una clique $\Delta$ con $m$ vertici dà $A_\Delta = \mathbb{Z}^m$, per il @cor:spcc-subgroups. Viceversa sia $\mathbb{Z}^m \leq A_\Gamma$. Per la @prop:catz-geometric i suoi elementi sono semisemplici. Quindi per il @thm:catz-flat-torus esiste un embedding isometrico di $E^m$ in $X_\Gamma$. Sia $F$ la sua immagine. Tra i cubi il cui interno incontra $F$, sia $C$ quello di dimensione massima $k$, e sia $z \in F$ un punto nell'interno di $C$. Vicino a $z$ lo spazio $X_\Gamma$ è formato da punti negli interni di $C$ e di cubi che hanno $C$ come faccia. Questi ultimi non incontrano $F$. Quindi una piccola palla di $F$ attorno a $z$ sta in $C$, ed è l'immagine isometrica di una palla di $E^m$ in $E^k$. Quindi $m \leq k$. Il cubo $C$ corrisponde a una clique con $k$ vertici, e $m$ di essi formano una clique.
:::

I lati e i quadrati di $X_\Gamma$ formano il complesso di Cayley della presentazione (@thm:wmet-cayley-complex). Un cammino di lati è una parola, e per il @thm:spcc-normal-form è il più corto possibile esattamente quando la parola è ridotta. Nel @lem:spcc-cancel i lati $y$ e $y^{-1}$ attraversano lo stesso iperpiano, poiché ogni lettera di $u$ trasporta $y$ lungo un quadrato. Questa è una delle due direzioni della seconda parte del @thm:spcc-hyperplanes per $X_\Gamma$.

::: check chk:spcc-raag
1. Nel gruppo del cammino $a, b, c, d$, quali tra le parole $a\,c\,a^{-1}$, $b\,a\,c\,b^{-1}$, $a\,d\,b\,a^{-1}$ sono ridotte?
2. Sia $\Gamma$ un triangolo con un vertice in più unito a un vertice. Calcola $\chi(S_\Gamma)$ e il più grande $m$ tale che $\mathbb{Z}^m \leq A_\Gamma$.
:::
