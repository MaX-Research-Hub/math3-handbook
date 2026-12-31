---
title: Il teorema dei quattro colori
source: content/D3-graph-theory/12-kuratowski/06-kur-four-color.md
source_hash: "2b198e21"
translator: agent
reviewed_by: ""
---

In D1 abbiamo dimostrato che i grafi planari sono 5-colorabili (@thm:five-color) e abbiamo enunciato che quattro colori bastano (@thm:four-color). Questa sezione spiega come è costruito il teorema dei quattro colori: un elenco di configurazioni che ogni triangolazione deve contenere, e una dimostrazione che un controesempio minimo non ne contiene nessuna. La prima parte usa un metodo di conteggio detto scaricamento (in inglese, discharging). La seconda parte usa le catene di Kempe (@def:col-kempe-chain) e un computer.

## Un controesempio minimo

Supponi che il teorema dei quattro colori sia falso, e sia $G$ un grafo planare non 4-colorabile con il minor numero possibile di vertici. Aggiungi archi a $G$ finché non è planare massimale. Una 4-colorazione del grafo più grande colorerebbe $G$, quindi anche il grafo più grande è un controesempio minimo. Quindi possiamo supporre che $G$ sia una triangolazione piana con $n \ge 5$ vertici. È 3-connesso per la @prop:kur-triangulation-edges, e il suo grado minimo $\delta$ soddisfa $3 \le \delta \le 5$ per il @cor:col-degree-five.

Un vertice $v$ di grado 3 non può comparire: colora $G - v$ per la scelta di $G$, e uno dei quattro colori resta libero in $v$. Anche un vertice di grado 4 non può comparire. La dimostrazione è quella con le catene di Kempe del @thm:five-color con quattro vicini al posto di cinque. Se i vicini $v_1, v_2, v_3, v_4$ nel loro ordine attorno a $v$ usano quattro colori, scambia i colori sulla catena da $v_1$ oppure sulla catena da $v_2$. Quindi $\delta = 5$. A. B. Kempe si fermò al grado 5 nel 1879 [@kempe1879], e P. J. Heawood trovò la lacuna nel suo ragionamento nel 1890 [@heawood1890].

Anche i triangoli separanti sono esclusi. Il ragionamento è un primo esempio di riduzione.

::: proposition prop:kur-separating-triangle (Nessun triangolo separante) {lean="none: needs the faces of plane triangulations"}
In un controesempio minimo $G$, ogni triangolo delimita una faccia.
:::

::: proof
Sia $xyz$ un triangolo che non delimita una faccia. Allora entrambi i lati del triangolo contengono vertici, poiché un lato senza vertici non ha archi e quindi è una faccia. Sia $G_1$ il triangolo con tutto ciò che c'è dentro, e $G_2$ il triangolo con tutto ciò che c'è fuori. Entrambi hanno meno vertici di $G$, quindi entrambi ammettono 4-colorazioni. Il triangolo riceve tre colori diversi in ciascuna. Rinomina i colori di $G_2$ in modo che $x$, $y$ e $z$ ricevano gli stessi colori che hanno in $G_1$. Insieme, le due colorazioni colorano $G$, una contraddizione.
:::

G. D. Birkhoff estese questo risultato nel 1913 ai cicli separanti di lunghezza 4 e ai cicli separanti di lunghezza 5 che non circondano un solo vertice [@birkhoff1913].

## Configurazioni

::: definition def:kur-configuration (Configurazioni riducibili e insiemi inevitabili) {lean="none: needs the faces of plane triangulations"}
Una **configurazione** in una triangolazione piana $T$ è un ciclo $R$ di $T$, detto anello, insieme ai vertici e agli archi interni a $R$ e ai gradi in $T$ di questi vertici interni. Una configurazione è una **configurazione ridotta** se nessun controesempio minimo del teorema dei quattro colori la contiene. Un insieme di configurazioni è un **insieme inevitabile** se ogni triangolazione piana di grado minimo 5 ne contiene una.
:::

Un vertice di grado 4 con i suoi quattro vicini come anello è una configurazione ridotta, come abbiamo visto. Un insieme inevitabile di configurazioni riducibili dimostra il teorema dei quattro colori: un controesempio minimo conterrebbe una delle configurazioni, e non può farlo. Quindi la dimostrazione ha due metà. Una trova un insieme inevitabile, e l'altra verifica che ciascuna delle sue configurazioni sia riducibile.

Per verificare la riducibilità, prendi le 4-colorazioni dell'anello $R$, a meno di una rinomina dei colori. Ogni colorazione che l'esterno di $R$ può imporre deve estendersi all'interno, eventualmente dopo scambi su catene di Kempe all'esterno di $R$. Un anello di lunghezza $k$ ha $3^k + 3(-1)^k$ colorazioni, quindi di questa metà si occupa un computer.

## Scaricamento

L'altra metà si basa su un conteggio. Assegna a ogni vertice $v$ di una triangolazione piana la [carica]{.idx} $\deg(v) - 6$.

::: proposition prop:kur-charge-sum (La carica totale) {lean="none: needs Euler's formula for plane triangulations"}
In una triangolazione piana con $n$ vertici,
$$ \sum_{v} \bigl(\deg(v) - 6\bigr) = -12 . $$ {#eq:kur-charge}
:::

::: proof
La somma dei gradi è $2m = 2(3n - 6)$ per la @prop:kur-triangulation-edges, quindi la somma è $6n - 12 - 6n = -12$.
:::

Lo **scaricamento** sposta la carica tra i vertici secondo regole locali fissate, in modo che il totale resti $-12$. Se le regole lasciano a ogni vertice una carica almeno 0, a meno che sia presente una configurazione di un dato insieme, allora questo insieme è inevitabile. Ecco l'esempio più semplice, dovuto a P. Wernicke [@wernicke1904].

::: theorem thm:kur-wernicke (Teorema di Wernicke) {lean="none: needs Euler's formula and a discharging argument on plane triangulations"}
Una triangolazione piana di grado minimo 5 ha un arco che unisce un vertice di grado 5 a un vertice di grado 5 o 6.
:::

::: proof
Supponi che un arco di questo tipo non esista. Usa una sola regola: ogni vertice di grado almeno 7 dà $1/5$ a ogni vicino di grado 5. La @fig:kur-discharging mostra la regola. Un vertice di grado 5 ha carica $-1$, e tutti e cinque i suoi vicini hanno grado almeno 7, quindi riceve $5 \cdot 1/5$ e finisce con carica 0. Un vertice di grado 6 conserva la carica 0.

Sia $v$ un vertice di grado $d \ge 7$. I suoi vicini si trovano sul suo link, un ciclo di lunghezza $d$, come nella dimostrazione della @prop:kur-triangulation-edges. Due vicini di grado 5 non sono mai consecutivi su questo ciclo, poiché sarebbero uniti da un arco. Quindi $v$ ha al più $d/2$ vicini di grado 5, e finisce con una carica almeno
$$ d - 6 - \frac{d}{10} = \frac{9d}{10} - 6 \ge \frac{63}{10} - 6 > 0 . $$
Tutte le cariche finali sono almeno 0, ma la loro somma è $-12$, una contraddizione.
:::

::: figure fig:kur-discharging {fig=d3-kur-discharging width=0.8}
La regola di Wernicke. (a) Un vertice di grado 5, con carica $-1$, riceve $1/5$ da ciascuno dei suoi cinque vicini di grado almeno 7. (b) Un vertice di grado 7, con carica 1, dà $1/5$ a ciascuno dei suoi tre vicini di grado 5, che non sono consecutivi sul suo link, e tiene per sé $2/5$.
:::

Quindi il vertice di grado 4, un arco tra due vertici di grado 5 e un arco tra vertici di grado 5 e 6 formano un insieme inevitabile. Le dimostrazioni vere richiedono configurazioni più grandi e molte più regole.

## Le dimostrazioni

K. Appel e W. Haken completarono la dimostrazione nel 1976 [@appel1977]. Usarono diverse centinaia di regole di scaricamento e un insieme inevitabile di 1936 configurazioni, e un computer verificò la riducibilità di ciascuna. N. Robertson, D. Sanders, P. Seymour e R. Thomas diedero una dimostrazione più breve con lo stesso metodo [@robertson1997].

::: theorem thm:kur-rsst (Un insieme inevitabile di configurazioni riducibili) {lean="none: a part of the proof of the four color theorem; its computer check is far too large for this library"}
Esiste un insieme inevitabile di 633 configurazioni riducibili, ciascuna con un anello di al più 14 vertici. È stato trovato con 32 regole di scaricamento.
:::

Entrambe le metà di questa dimostrazione sono verificate da programmi al computer che gli autori hanno pubblicato. Le sezioni seguenti trattano le colorazioni su altre superfici, dove la risposta ha una dimostrazione breve, e poi la dimostrazione formale del teorema dei quattro colori.

Per il teorema di Tait (@thm:ecol-tait), il teorema dei quattro colori dice anche che ogni grafo piano cubico senza ponti ha una colorazione di Tait. Il duale di un controesempio minimo è un grafo cubico di questo tipo, poiché le sue facce sono triangoli.

::: check chk:kur-four-color
1. Perché un controesempio minimo non può avere un vertice di grado 3?
2. Calcola la carica finale di un vertice di grado 8 con quattro vicini di grado 5 secondo la regola di Wernicke.
3. L'icosaedro ha grado minimo 5. Quale arco del @thm:kur-wernicke ha?
:::
