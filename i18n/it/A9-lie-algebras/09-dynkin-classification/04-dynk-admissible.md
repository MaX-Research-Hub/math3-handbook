---
title: Insiemi ammissibili
source: content/A9-lie-algebras/09-dynkin-classification/04-dynk-admissible.md
source_hash: "4886e58a"
translator: agent
reviewed_by: ""
---

Ora dimentichiamo le lunghezze e teniamo solo gli angoli. Questo elimina le frecce, e la domanda rimanente è di geometria euclidea.

## Vettori unitari con pochi angoli

::: definition def:dynk-admissible (Insieme ammissibile)
Un **insieme ammissibile** è un insieme finito linearmente indipendente $U$ di vettori di lunghezza $1$ in uno spazio euclideo tale che per tutti $u \neq v$ in $U$
$$ (u, v) \in \left\{0, \ -\tfrac12, \ -\tfrac{\sqrt2}{2}, \ -\tfrac{\sqrt3}{2}\right\} . $$
Il suo grafo ha gli elementi di $U$ come vertici, con $4(u, v)^2$ archi tra $u$ e $v$.
:::

::: lean def:dynk-admissible
:::

Quindi due vertici sono uniti da $0$, $1$, $2$ o $3$ archi. Sia $\alpha_1, \dots, \alpha_n$ una base di $\Phi$. I vettori $\alpha_i/|\alpha_i|$ formano un insieme ammissibile, per (B1), il @lem:rsys-obtuse e la @prop:rsys-pairs. Il suo grafo è il grafo di Coxeter della base.

Quali grafi appartengono a insiemi ammissibili? I vettori sono indipendenti, quindi ogni loro combinazione con coefficienti non nulli ha lunghezza positiva. Se un grafo ha troppi archi, possiamo trovare una combinazione la cui lunghezza sarebbe zero o immaginaria. Le regole seguenti derivano da scelte appropriate della combinazione.

::: lemma lem:dynk-admissible-rules (Regole per gli insiemi ammissibili) {lean="none: a geometric argument on admissible sets with long case work; Mathlib does not state it"}
Sia $U$ un insieme ammissibile con $n \geq 1$ elementi e grafo $\Gamma$.

1. Ogni sottoinsieme di $U$ è ammissibile. Il suo grafo è la parte di $\Gamma$ su quei vertici.
2. Il numero di coppie di vertici uniti è minore di $n$.
3. $\Gamma$ non ha cicli, dove un ciclo ha almeno tre vertici distinti.
4. In ogni vertice arrivano al più tre archi, dove un arco doppio conta come due e un arco triplo come tre.
5. Siano $v_1, \dots, v_k \in U$ una catena di archi semplici: $v_i$ e $v_{i+1}$ sono uniti da un arco per $1 \leq i < k$. Sostituiamo i $k$ vettori con il singolo vettore $v = v_1 + \dots + v_k$. Il nuovo insieme è ammissibile. Il suo grafo è $\Gamma$ con la catena ridotta a un singolo vertice $v$, e ogni arco dalla catena a un altro vertice $u$ diventa un arco da $v$ a $u$.
:::

::: proof
1. Tutte le condizioni riguardano solo gli elementi del sottoinsieme.

2. Il vettore $w = \sum_{u \in U} u$ non è $0$, poiché $U$ è linearmente indipendente. Quindi
$$ 0 < (w, w) = n + \sum_{\{u, u'\}} 2(u, u'), $$ {#eq:dynk-sum-length}
dove la somma è sulle coppie di elementi distinti. Per una coppia unita $2(u, u') \leq -1$, e per le altre coppie è $0$. Quindi ci sono meno di $n$ coppie unite.

3. I $k$ vertici di un ciclo formano un insieme ammissibile per la regola 1. Ha almeno $k$ coppie unite, in contraddizione con la regola 2.

4. Siano $v_1, \dots, v_k$ i vertici uniti a $u$. Per la regola 3 nessuno di essi è unito a un altro, perché $u, v_i, v_j$ formerebbero un ciclo. Quindi $v_1, \dots, v_k$ sono ortonormali. Poiché $u$ non appartiene al sottospazio che generano, la sua proiezione ortogonale su tale sottospazio è più corta di $u$. Quindi $\sum_i (u, v_i)^2 < (u, u) = 1$. Il numero di archi in $u$ è $\sum_i 4(u, v_i)^2 < 4$.

5. Il nuovo insieme è linearmente indipendente. Per la regola 3 i vertici $v_i$ e $v_j$ con $j > i + 1$ non sono uniti, poiché la catena tra loro chiuderebbe un ciclo. Quindi $(v, v) = k + 2(k - 1)(-\tfrac12) = 1$. Sia $u \in U$ fuori dalla catena. Se $u$ fosse unito a due vertici della catena, ci sarebbe un ciclo. Quindi $u$ è unito al più a un solo $v_i$. Allora $(u, v) = (u, v_i)$, oppure $(u, v) = 0$ se non ce n'è nessuno. In entrambi i casi è uno dei quattro numeri, e $u$ ha gli stessi archi verso $v$ che verso la catena.
:::

La @fig:dynk-contraction mostra come funzionano insieme le ultime due regole. Un grafo può soddisfare la regola 4 in ogni vertice. Se riduciamo una catena a un singolo vertice, gli archi alle sue estremità si incontrano in un solo vertice e possono diventare troppi.

::: figure fig:dynk-contraction {fig=a9-dynk-contraction width=0.95}
Regola 5: la catena $v_1, v_2, v_3$ di archi semplici a sinistra si riduce a un singolo vertice $v = v_1 + v_2 + v_3$ a destra. Gli archi verso i vertici $a$, $b$, $c$ e $d$ restano, e $v$ ha quattro archi. Quindi per la regola 4 nessuno dei due grafi appartiene a un insieme ammissibile.
:::

## Grafi vietati

La @fig:dynk-forbidden mostra quattro grafi che violano le regole.

::: figure fig:dynk-forbidden {fig=a9-dynk-forbidden width=1}
Quattro grafi che nessun insieme ammissibile può avere: (a) un ciclo, (b) un vertice con quattro archi, (c) due punti di ramificazione, (d) due archi doppi. In (c) e (d) la catena colorata si riduce a un vertice con quattro archi.
:::

::: example ex:dynk-forbidden (Quattro grafi vietati)
I grafi della @fig:dynk-forbidden non sono ammissibili per i seguenti motivi.

- Un ciclo contraddice la regola 3.
- Un vertice con quattro archi semplici contraddice la regola 4. Lo stesso vale per un vertice con due archi doppi, o con un arco triplo e un altro arco.
- Un punto di ramificazione è un vertice con tre vicini. Se ce ne sono due con soli archi semplici tra loro, prendiamo quelli più vicini tra loro. La catena tra loro ha due archi in più a ciascuna estremità. Per la regola 5 la riduciamo a un vertice con quattro archi, in contraddizione con la regola 4.
- Se ci sono due archi doppi, prendiamo quelli più vicini tra loro e riduciamo la catena tra loro. Si ottiene un vertice con due archi doppi, quindi di nuovo quattro archi.
:::

Possiamo vedere la contraddizione anche in un singolo vettore. Sia $u$ con quattro vicini $v_1, \dots, v_4$ uniti da archi semplici, nessuno dei quali unito a un altro. Allora
$$ (2u + v_1 + v_2 + v_3 + v_4, \ 2u + v_1 + v_2 + v_3 + v_4) = 4 + 4 + 2 \cdot 2 \cdot 4 \cdot (-\tfrac12) = 0 . $$
Ma $2u + v_1 + v_2 + v_3 + v_4 \neq 0$ se i vettori sono indipendenti. L'@exr:dynk-rules trova un vettore di questo tipo per ciascun grafo vietato, e questo fornisce una seconda dimostrazione.

Le regole non escludono ogni grafo errato. Una catena di cinque vertici con l'arco doppio tra il secondo e il terzo soddisfa tutte e cinque le regole. Lo stesso vale per un punto di ramificazione con tre bracci lunghi. Per queste due forme serve il valore esatto di un angolo, e la sezione seguente lo calcola.

::: check chk:dynk-admissible
1. Un insieme ammissibile ha un arco triplo tra $u$ e $v$ e un grafo connesso. Quanti elementi ha?
2. Usa la regola 2 per dimostrare che il grafo di un insieme ammissibile con $n$ elementi e $n - 1$ coppie unite è connesso.
3. Riduci una catena a un singolo vertice per dimostrare che un grafo connesso con un arco doppio e un punto di ramificazione non è il grafo di un insieme ammissibile.
:::
