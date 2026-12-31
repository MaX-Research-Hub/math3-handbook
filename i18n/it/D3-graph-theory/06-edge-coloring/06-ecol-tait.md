---
title: Colorazioni di Tait e teorema dei quattro colori
source: content/D3-graph-theory/06-edge-coloring/06-ecol-tait.md
source_hash: "a5f5efca"
translator: agent
reviewed_by: ""
---

Nel 1880 P. G. Tait trasformò il problema dei quattro colori in un problema sulle colorazioni degli archi [@tait1880]. La sua idea funziona con i colori scritti come coppie di bit.

::: definition def:ecol-tait-coloring (Colorazione di Tait)
Una **colorazione di Tait** di un grafo cubico è una colorazione degli archi con tre colori.
:::

::: lean def:ecol-tait-coloring
:::

Un grafo cubico ha una colorazione di Tait se e solo se è di classe uno. Quindi gli snark della @sec:ecol-classes sono i grafi cubici senza ponti e senza colorazione di Tait.

## Colori come coppie di bit

Usiamo le quattro coppie $00, 01, 10, 11$ come colori, e le sommiamo bit per bit modulo 2. Per esempio $01 + 11 = 10$. Con questa somma le quattro coppie formano il [gruppo di Klein a quattro elementi]{.idx}. Ci bastano tre fatti.

1. $a + a = 00$ per ogni coppia $a$, quindi $a + b = 00$ solo quando $a = b$.
2. La somma delle tre coppie diverse da $00$ è $01 + 10 + 11 = 00$.
3. Se $a$, $b$ e $c$ sono tre coppie diverse, allora $a + b$, $b + c$ e $c + a$ sono tre coppie diverse da $00$. Infatti $a + b = b + c$ darebbe $a = c$.

Quindi le tre coppie diverse da $00$ possono fare da tre colori di una colorazione di Tait, e le quattro coppie da quattro colori di una carta.

## Teorema di Tait

Usiamo alcuni fatti sui grafi piani del Capitolo 12. In un grafo piano, un arco su un ciclo ha facce diverse sui suoi due lati, per il teorema della curva di Jordan (@thm:col-jordan), e un ponte ha la stessa faccia su entrambi i lati. Ogni grafo piano semplice con almeno tre vertici è un sottografo ricoprente di una triangolazione piana, un grafo piano semplice in cui ogni faccia è delimitata da un triangolo. Il duale di un grafo piano ha un vertice in ogni faccia e un arco attraverso ogni arco, ed è un multigrafo piano. Il duale di una triangolazione con almeno quattro vertici è cubico e non ha ponti.

::: theorem thm:ecol-tait (Teorema di Tait) {lean="none: needs plane graphs and the four color theorem, which Mathlib does not have"}
Il teorema dei quattro colori vale se e solo se ogni grafo piano cubico senza ponti ha una colorazione di Tait.
:::

::: proof
Supponi che il teorema dei quattro colori valga, e sia $G$ un grafo piano cubico senza ponti. Due facce di $G$ sono *adiacenti* se condividono un arco. Il duale di $G$ è un multigrafo piano i cui vertici sono le facce di $G$, e due facce sono adiacenti quando il duale ha un arco tra di esse. Non ha lacci, poiché un arco di $G$ che non è un ponte ha due facce diverse sui suoi lati. Per il teorema dei quattro colori le facce di $G$ ricevono colori in $\{00, 01, 10, 11\}$, con colori diversi su facce adiacenti. Dai a ogni arco la somma dei colori delle due facce sui suoi lati. Non è $00$ per il fatto 1. In un vertice $x$ si incontrano tre archi, e tre facce $A$, $B$ e $C$ circondano $x$. Due qualsiasi di esse condividono uno dei tre archi, quindi i loro colori $a$, $b$ e $c$ sono diversi. I tre archi ricevono $a + b$, $b + c$ e $c + a$, che sono diversi per il fatto 3. Questa è quindi una colorazione di Tait.

Viceversa, supponi che ogni grafo piano cubico senza ponti abbia una colorazione di Tait, e sia $H$ un grafo planare. Possiamo supporre che $H$ sia semplice, piano e con almeno quattro vertici. Aggiungi archi finché $H$ non è una triangolazione $T$. Una colorazione di $T$ è una colorazione di $H$. Il duale $G$ di $T$ è cubico e non ha ponti, quindi ha una colorazione di Tait con i colori $01$, $10$ e $11$. I vertici di $T$ sono le facce di $G$, e due vertici di $T$ sono adiacenti esattamente quando le loro facce condividono un arco di $G$.

Gli archi di $G$ il cui colore ha primo bit 1, i colori $10$ e $11$, formano un sottografo $G_1$ in cui ogni vertice ha grado 2. Quindi $G_1$ è un'unione di cicli disgiunti, e ogni ciclo è una curva chiusa nel piano. Allo stesso modo i colori $01$ e $11$, con secondo bit 1, danno un'unione $G_2$ di cicli disgiunti. Per una faccia $f$ di $G$ sia $b_1(f)$ il numero di cicli di $G_1$ che hanno $f$ all'interno, modulo 2, e definisci $b_2(f)$ da $G_2$ nello stesso modo. Dai a $f$ il colore $b_1(f) b_2(f)$.

Supponi che $f$ e $f'$ condividano un arco $e$. Disegna una curva breve da un punto di $f$ a un punto di $f'$ che attraversa $e$ una volta e non incontra nessun'altra parte di $G$. Un ciclo che non contiene $e$ non incontra la curva, quindi $f$ e $f'$ stanno dalla stessa parte di esso. Un ciclo che contiene $e$ incontra la curva una volta, quindi $f$ e $f'$ stanno su lati diversi di esso. L'arco $e$ sta su un ciclo di $G_1$ se il primo bit del suo colore è 1, e su nessuno altrimenti, e allo stesso modo per $G_2$. Il colore di $e$ non è $00$, quindi almeno uno tra $b_1$ e $b_2$ cambia, e $f$ e $f'$ ricevono colori diversi. Questa è una colorazione di $T$ con quattro colori.
:::

La @fig:ecol-tait mostra la prima metà della dimostrazione sul prisma.

::: figure fig:ecol-tait {fig=d3-ecol-tait width=0.45}
Il prisma, un grafo piano cubico senza ponti. Le sue facce portano coppie di bit, con coppie diverse su facce che condividono un arco. Ogni arco ha la somma delle coppie sui suoi due lati: $01$ continuo, $10$ tratteggiato, $11$ punteggiato. I tre colori si incontrano in ogni vertice.
:::

La dimostrazione funziona per ogni grafo separatamente. Se un grafo piano cubico senza ponti ha una colorazione di Tait, le sue facce hanno una colorazione con quattro colori, e viceversa. Quindi il teorema dei quattro colori, che K. Appel e W. Haken dimostrarono nel 1976 con un computer [@appel1977], afferma che nessuno snark è planare. Tutte le dimostrazioni note, inclusa la più breve di N. Robertson, D. Sanders, P. Seymour e R. Thomas [@robertson1997], sono dimostrazioni del teorema dei quattro colori in questa forma o in una simile. Nessuna è una dimostrazione diretta che i grafi piani cubici senza ponti abbiano colorazioni di Tait.

Tait pensava che il suo teorema avrebbe portato a una dimostrazione breve. Congetturò che ogni grafo planare cubico 3-connesso abbia un ciclo hamiltoniano, e un ciclo hamiltoniano dà subito una colorazione di Tait (@exr:ecol-hamiltonian-tait). W. T. Tutte trovò un controesempio con 46 vertici nel 1946 [@tutte1946], come abbiamo visto nel Capitolo 4.

::: check chk:ecol-tait
1. Calcola $10 + 11$, e verifica il fatto 2 sommando le tre coppie non nulle.
2. Trova una colorazione di Tait di $K_4$ e del cubo $Q_3$.
3. Nella seconda metà della dimostrazione, perché ogni vertice di $G_1$ ha grado 2?
:::
