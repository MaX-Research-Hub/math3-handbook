---
title: I limiti del teorema
source: content/D3-graph-theory/07-list-coloring/05-lcol-voigt.md
source_hash: "dbde24f1"
translator: agent
reviewed_by: ""
---

Il teorema di Thomassen dà liste di dimensione 5 per i grafi planari, e il teorema dei quattro colori dà 4 colori quando tutte le liste sono uguali. Liste di dimensione 4 possono bastare? Voigt mostrò nel 1993 che non è così [@voigt1993]. Il suo esempio ha 238 vertici. Noi diamo un esempio più piccolo costruito con un gadget nello stile di Gutner [@gutner1996].

## Un grafo planare non 4-selezionabile

::: theorem thm:lcol-voigt (Teorema di Voigt) {lean="none: needs an explicit planar graph with many vertices and a proof that it is planar"}
Esiste un grafo planare che non è 4-selezionabile.
:::

La dimostrazione incolla molte copie di un piccolo grafo piano, il gadget. Il gadget ha due vertici $u$ e $v$ sulla sua faccia esterna, e non ha colorazione quando $u$ e $v$ hanno due colori dati. La @fig:lcol-voigt lo mostra.

::: figure fig:lcol-voigt {fig=d3-lcol-voigt width=0.9}
Il gadget per i colori $a$ e $b$. I due triangoli $x_1 x_2 x_3$ e $y_1 y_2 y_3$ sono spessi. Accanto a ogni vertice c'è la sua lista. Quando $u$ ha il colore $a$ e $v$ ha il colore $b$, il vertice $w$ prende 1 oppure 2. Con $w = 1$ al triangolo delle $x$ restano solo i colori 3 e 4, e con $w = 2$ al triangolo delle $y$ restano solo 5 e 6.
:::

::: proof
Siano $a$ e $b$ due colori non appartenenti a $\{1, \dots, 6\}$. Il gadget $G_{a,b}$ ha i vertici $u, v, w, x_1, x_2, x_3, y_1, y_2, y_3$ e questi archi:

- i triangoli $x_1 x_2 x_3$ e $y_1 y_2 y_3$;
- $w$ unito a $u$, $v$, $x_1$, $x_3$, $y_1$ e $y_3$;
- $u$ unito a $x_1$, $x_2$, $y_1$ e $y_2$;
- $v$ unito a $x_2$, $x_3$, $y_2$ e $y_3$.

Il disegno nella @fig:lcol-voigt mostra che è planare, con $u$ e $v$ sulla faccia esterna. Le liste dei sette vertici diversi da $u$ e $v$ hanno dimensione 4:
$$ L(w) = \{a, b, 1, 2\}, \quad L(x_1) = \{a, 1, 3, 4\}, \quad L(x_2) = \{a, b, 3, 4\}, \quad L(x_3) = \{b, 1, 3, 4\}, $$
e $L(y_i)$ è $L(x_i)$ con 1, 3, 4 sostituiti da 2, 5, 6.

Mostriamo che nessuna $L$-colorazione di $G_{a,b}$ dà a $u$ il colore $a$ e a $v$ il colore $b$. Il vertice $w$ è adiacente a $u$ e $v$, quindi il suo colore è 1 oppure 2. Supponi sia 1. Il vertice $x_1$ è adiacente a $u$ e $w$, quindi non può prendere né $a$ né 1. Il vertice $x_2$ è adiacente a $u$ e $v$, quindi non può prendere né $a$ né $b$. Il vertice $x_3$ è adiacente a $v$ e $w$, quindi non può prendere né $b$ né 1. Quindi tutti e tre i vertici del triangolo $x_1 x_2 x_3$ devono prendere colori da $\{3, 4\}$, il che non è possibile. Se $w$ ha il colore 2, lo stesso ragionamento vale per il triangolo $y_1 y_2 y_3$ con i colori 5 e 6.

Ora sia $P = \{7, 8, 9, 10\}$. Per ciascuna delle 12 coppie ordinate $(a, b)$ di colori distinti in $P$, prendi una copia di $G_{a,b}$. Incolla tutte le 12 copie in $u$ e in $v$, e aggiungi l'arco $uv$. Il risultato $H$ ha $2 + 12 \cdot 7 = 86$ vertici. È planare: disegna ogni copia in una sua regione tra $u$ e $v$, con le regioni affiancate, e disegna l'arco $uv$ in un'altra regione. Dai a $u$ e $v$ la lista $P$, e dai agli altri vertici di ogni copia le loro liste dal gadget.

Ogni lista di $H$ ha dimensione 4. In una $L$-colorazione di $H$ i vertici adiacenti $u$ e $v$ prendono due colori distinti $a$ e $b$ di $P$. Allora la copia di $G_{a,b}$ non ha colorazione, come abbiamo mostrato. Quindi $H$ non è 4-selezionabile.
:::

Una ricerca in `examples/D3/listcolor` conferma che il gadget non ha colorazione con $u = a$ e $v = b$, ma ne ha una con $u = b$ e $v = a$. Quindi $H$ richiede una copia per ogni coppia ordinata.

## Grafi senza triangoli

Il grafo $H$ ha molti triangoli, e l'argomento li richiede: ogni gadget termina con un triangolo con due colori. I grafi planari senza triangoli hanno meno archi e richiedono liste più corte. Kratochvíl e Tuza notarono la stima seguente [@kratochvil1994].

::: proposition prop:lcol-triangle-free (Grafi planari senza triangoli) {lean="none: needs Euler's formula for plane graphs, which Mathlib does not have"}
Ogni grafo planare senza triangoli è 4-selezionabile.
:::

::: proof
Sia $H$ un sottografo di un tale grafo. È planare e non ha triangoli. Mostriamo che $H$ ha un vertice di grado al più 3. Prendi una componente connessa di $H$. Se ha al più due vertici, i suoi gradi sono al più 1. Altrimenti la @prop:planar-edge-bound dà $m \le 2n - 4$ per essa, quindi la somma dei suoi gradi è al più $4n - 8 < 4n$, e qualche vertice ha grado al più 3. Quindi il grafo è 3-degenere (@def:vcol-degenerate), il suo numero di colorazione è al più 4, e la @prop:lcol-choice-bounds dà l'enunciato.
:::

Voigt trovò anche un grafo planare senza triangoli che non è 3-selezionabile, quindi la stima 4 non può essere migliorata. Per il teorema di Grötzsch questi grafi sono 3-colorabili, quindi anche qui le liste richiedono più colori.

## Orientazioni e il teorema di Alon-Tarsi

Un grafo planare bipartito non ha triangoli, quindi è 4-selezionabile. Un terzo metodo permette di scendere a liste di dimensione 3. Il metodo usa i grafi orientati (@def:kcon-directed-graph).

::: definition def:lcol-orientation (Orientazione)
Un'**orientazione** di un grafo $G$ è un grafo orientato $D$ su $V(G)$ che ha, per ogni arco $uv$ di $G$, esattamente uno tra gli archi orientati $uv$ e $vu$, e nessun altro arco. Scriviamo $\deg^{+}_D(v)$ per il grado uscente di $v$ in $D$.
:::

::: lean def:lcol-orientation
:::

La stima $\operatorname{ch}(G) \le \operatorname{col}(G)$ della @prop:lcol-choice-bounds usa un ordine dei vertici, e ogni vertice vede solo quelli precedenti. Un'orientazione è uno strumento più generale. Orienta ogni arco dall'estremo che viene dopo a quello che viene prima. Allora $\deg^{+}_D(v)$ è il numero dei vicini precedenti, e liste di dimensione $\deg^{+}_D(v) + 1$ bastano. Un'orientazione che viene da un ordine non ha cicli orientati. Alon e Tarsi trovarono una condizione che ammette cicli orientati [@alon1992].

Un [sottografo euleriano]{.idx} di $D$ è un insieme $F$ di archi in cui ogni vertice è coda di tanti archi quanti ne è testa. L'insieme vuoto è un tale sottografo. Diciamo che $F$ è pari o dispari se lo è $|F|$.

::: theorem thm:lcol-alon-tarsi (Teorema di Alon-Tarsi) {lean="none: Mathlib has the Combinatorial Nullstellensatz, but the graph polynomial and the count of Eulerian subgraphs are a long proof"}
Sia $D$ un'orientazione di $G$, e supponi che il numero dei sottografi euleriani pari di $D$ sia diverso dal numero di quelli dispari. Sia $L$ un'assegnazione di liste con $|L(v)| > \deg^{+}_D(v)$ per ogni vertice $v$. Allora $G$ ha una $L$-colorazione.
:::

La dimostrazione studia il polinomio $\prod (x_u - x_v)$ sugli archi $uv$ di $D$. Non la riportiamo qui; si trova in [@alon1992].

Se $D$ non ha cicli orientati, allora l'insieme vuoto è il suo unico sottografo euleriano. Ce n'è uno pari e nessuno dispari, e il teorema ridà la stima golosa. Per un grafo bipartito, ogni sottografo euleriano è un'unione di cicli orientati senza archi in comune, e ciascuno di essi ha lunghezza pari. Quindi ogni sottografo euleriano è pari, non ce ne sono dispari, e il teorema si applica a ogni orientazione.

::: corollary cor:lcol-planar-bipartite (Grafi planari bipartiti) {lean="none: needs Euler's formula for plane graphs and the Alon-Tarsi theorem"}
Ogni grafo planare bipartito è 3-selezionabile.
:::

::: proof
Sia $G$ planare e bipartito. Per quanto appena detto basta trovare un'orientazione con $\deg^{+}_D(v) \le 2$ per ogni vertice. Un sottografo con $n'$ vertici ha meno di $2n'$ archi. Per vederlo, applica la @prop:planar-edge-bound a ogni componente con almeno tre vertici, che non ha triangoli, e osserva che una componente più piccola ha al più un arco. Quindi ogni insieme non vuoto $S$ di archi tocca più di $|S|/2$ vertici. Ora dai a ogni vertice due posti. Per il @thm:hall esiste un accoppiamento che assegna a ogni arco un posto in uno dei suoi estremi, e orientiamo ogni arco in modo che esca da quell'estremo. L'@exr:lcol-planar-bipartite chiede i dettagli.
:::

::: check chk:lcol-voigt
1. Nel gadget, sia $u$ colorato con $b$ e $v$ con $a$. Trova una $L$-colorazione.
2. Perché il grafo $H$ richiede l'arco $uv$?
3. Dimostra che il 4-ciclo ha un'orientazione con gradi uscenti al più 1, e usa il teorema di Alon-Tarsi per dimostrare che è 2-selezionabile.
:::
