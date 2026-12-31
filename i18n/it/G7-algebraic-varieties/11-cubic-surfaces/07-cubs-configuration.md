---
title: Quali rette si incontrano
source: content/G7-algebraic-varieties/11-cubic-surfaces/07-cubs-configuration.md
source_hash: "91762b9a"
translator: agent
reviewed_by: ""
---

## La notazione di Schläfli

Sia $S$ una superficie cubica liscia, scritta come scoppiamento di $\mathbb{P}^2$ in sei punti come nel @thm:cubs-six-points. Le sue rette sono $a_i$ e $b_i$ per $1 \le i \le 6$, e $c_{ij} = c_{ji}$ per $1 \le i < j \le 6$. Questa notazione è dovuta a Schläfli. La @fig:cubs-incidence mostra quali rette si incontrano.

::: proposition prop:cubs-meeting (Quali rette si incontrano)
Due rette diverse di $S$ si incontrano esattamente nei seguenti casi.

- $a_i$ e $b_j$ si incontrano per $i \ne j$.
- $a_i$ e $c_{jk}$ si incontrano per $i \in \{j, k\}$, e allo stesso modo $b_i$ e $c_{jk}$.
- $c_{ij}$ e $c_{kl}$ si incontrano se $i, j, k, l$ sono quattro numeri diversi.
:::

::: proof
Per il @thm:blw-classes dobbiamo calcolare i prodotti delle classi. Le classi sono
$$ a_i = (0; -e_i) , \qquad b_j = (2; e - e_j) , \qquad c_{ij} = (1; e_i + e_j) , $$ {#eq:cubs-classes}
dove $e_1, \dots, e_6$ è la base standard di $\mathbb{Z}^6$ ed $e$ è la sua somma. Il prodotto dell'@eq:blw-form dà $a_i \cdot a_j = 0$, e $a_i \cdot b_j$ è l'elemento di $e - e_j$ nella posizione $i$. Allo stesso modo $a_i \cdot c_{jk}$ è l'elemento di $e_j + e_k$ nella posizione $i$. Per $i \ne j$ si ha $b_i \cdot b_j = 4 - 4 = 0$. Infine $b_i \cdot c_{jk}$ è $2 - 2 = 0$ se $i \notin \{j, k\}$, e altrimenti $2 - 1 = 1$. E $c_{ij} \cdot c_{kl} = 1 - |\{i, j\} \cap \{k, l\}|$. Due rette si incontrano esattamente quando il prodotto è $1$.
:::

::: lean prop:cubs-meeting
:::

::: figure fig:cubs-incidence {fig=g7-cubs-incidence width=0.72}
La tabella delle $27$ rette. Una cella è riempita se le rette della sua riga e della sua colonna si incontrano. Ogni riga ha dieci celle riempite. La tabella è la stessa per tutte le superfici cubiche lisce.
:::

Quindi tutte le superfici cubiche lisce hanno la stessa tabella delle intersezioni. La chiamiamo la *configurazione* delle $27$ rette. Contiene più numeri di $27$.

::: proposition prop:cubs-numbers (Numeri della configurazione)
Una superficie cubica liscia ha $45$ piani tritangenti e $216$ coppie di rette sghembe. Le sue rette contengono $72$ gruppi di sei rette a due a due sghembe.
:::

::: proof
Ogni retta appartiene a $5$ piani tritangenti, e ognuno di questi piani contiene $3$ rette. Quindi ci sono $27 \cdot 5/3 = 45$ piani. Ogni retta è sghemba rispetto ad altre $16$, quindi ci sono $27 \cdot 16/2 = 216$ coppie. Il numero $72$ fa parte della dimostrazione del @thm:cubs-group.
:::

::: lean prop:cubs-numbers
:::

Una *sestupla* è un insieme di sei rette di $S$ a due a due sghembe. Le rette $a_1, \dots, a_6$ ne sono un esempio, e $b_1, \dots, b_6$ un altro.

## Le simmetrie

Una *simmetria* della configurazione è una permutazione delle $27$ rette che manda rette che si incontrano in rette che si incontrano, e rette sghembe in rette sghembe. Una permutazione dei numeri $1, \dots, 6$ dà una simmetria. Una meno visibile mescola i tre tipi di rette. Per una classe $v = (d; m_1, \dots, m_6)$ sia $t = d - m_1 - m_2 - m_3$ e
$$ s(v) = (d + t; \, m_1 + t, \, m_2 + t, \, m_3 + t, \, m_4, \, m_5, \, m_6) . $$ {#eq:cubs-reflection}

::: theorem thm:cubs-group (Simmetrie delle 27 rette)
1. L'applicazione $s$ dà una simmetria che scambia le rette delle sei coppie
$$ a_1, c_{23} \qquad a_2, c_{13} \qquad a_3, c_{12} \qquad b_4, c_{56} \qquad b_5, c_{46} \qquad b_6, c_{45} $$ {#eq:cubs-exchange}
e fissa le altre $15$ rette.
2. Per ogni coppia di sestuple, ognuna con un ordine delle sue rette, esattamente una simmetria manda la prima nella seconda rispettando l'ordine.
3. Il gruppo delle simmetrie ha $51840$ elementi. Ci sono $72$ sestuple.
:::

::: proof
*Parte 1.* Sia $r = (1; 1, 1, 1, 0, 0, 0)$. Allora $r \cdot r = 1 - 3 = -2$ e $s(v) = v + (v \cdot r) \, r$. Quindi
$$ s(v) \cdot s(v') = v \cdot v' + 2(v \cdot r)(v' \cdot r) - 2(v \cdot r)(v' \cdot r) = v \cdot v' . $$
Per le classi dell'@eq:cubs-classes il numero $t$ è $1$ per $a_1, a_2, a_3$ e per $c_{45}, c_{46}, c_{56}$. È $-1$ per $b_4, b_5, b_6$ e per $c_{12}, c_{13}, c_{23}$. Per le altre rette è $0$. Questo dà le coppie dell'@eq:cubs-exchange. Quindi $s$ permuta le rette e conserva i prodotti.

*Parte 2, al più una simmetria.* Basta dimostrare che una simmetria che fissa $a_1, \dots, a_6$ è l'identità. Per la @prop:cubs-meeting $b_j$ è l'unica retta che incontra tutte le $a_i$ con $i \ne j$ e non incontra $a_j$. E $c_{ij}$ è l'unica retta che incontra $a_i$ e $a_j$ ma nessun'altra retta $a_k$. Quindi la simmetria fissa anche queste rette.

*Parte 2, almeno una simmetria.* Sia $N$ il gruppo generato da $s$ e dalle permutazioni dei numeri. Dimostriamo che $N$ manda ogni sestupla ordinata in $(a_6, a_5, a_4, a_3, a_2, a_1)$. Muoviamo una retta dopo l'altra. In ogni passo usiamo gli elementi di $N$ che lasciano ferme le rette dei passi precedenti.

- *Prima retta.* Le permutazioni dei numeri portano ogni $a_i$ in ogni altra, e lo stesso vale per le $b_i$ e per le $c_{ij}$. L'applicazione $s$ collega i tre tipi. Quindi tutte le $27$ rette possono andare in $a_6$.
- *Seconda retta.* Le $16$ rette sghembe con $a_6$ sono $a_1, \dots, a_5$, poi $b_6$, e le dieci $c_{ij}$ con $i, j \le 5$. Le permutazioni di $1, \dots, 5$ e $s$ fissano $a_6$. Collegano tra loro queste rette, poiché $s$ scambia $a_1$ con $c_{23}$ e $b_6$ con $c_{45}$.
- *Terza retta.* Le $10$ rette sghembe con $a_6$ e $a_5$ sono $a_1, \dots, a_4$ e le sei $c_{ij}$ con $i, j \le 4$. Le permutazioni di $1, \dots, 4$ e $s$ le collegano tra loro.
- *Quarta retta.* Le $6$ rette sghembe con $a_6$, $a_5$ e $a_4$ sono $a_1, a_2, a_3, c_{12}, c_{13}, c_{23}$. Le permutazioni di $1, 2, 3$ e $s$ le collegano tra loro.
- *Le ultime due rette.* Le rette sghembe con $a_6, \dots, a_3$ sono $a_1$, $a_2$ e $c_{12}$, e $c_{12}$ incontra le altre due. Quindi le ultime due rette sono $a_1$ e $a_2$ in uno dei $2$ ordini. Lo scambio di $1$ e $2$ unisce gli ordini.

*Parte 3.* Il numero di scelte in questi passi non dipende dalle rette che abbiamo scelto prima, perché $N$ collega tra loro tutte le scelte. Quindi il numero di sestuple ordinate è
$$ 27 \cdot 16 \cdot 10 \cdot 6 \cdot 2 = 51840 . $$ {#eq:cubs-order}
Per la parte 2 questo è il numero delle simmetrie. Ogni sestupla ha $6! = 720$ ordini, e $51840/720 = 72$.
:::

::: lean thm:cubs-group
:::

Dalla dimostrazione, le permutazioni dei numeri e $s$ generano tutto il gruppo. In A9 questo gruppo ricompare come gruppo di Weyl del sistema di radici $E_6$. L'applicazione $s$ ha un significato geometrico: viene dall'applicazione quadratica della @prop:mrat-cremona con i punti $p_1, p_2, p_3$.

Ogni sestupla ordinata viene anche dalla geometria: è formata dalle rette $a_1, \dots, a_6$ per un'opportuna applicazione come nel @thm:cubs-six-points (parte 1 dell'@exr:cubs-monodromy). Quindi per ogni sestupla esiste un morfismo $S \to \mathbb{P}^2$ che contrae le sue rette.

## Bisestuple

Per la parte 2 del teorema, quello che è vero per la sestupla $a_1, \dots, a_6$ è vero per ogni sestupla. Per ogni $j$ esiste esattamente una retta $b_j$ che incontra tutte le $a_i$ con $i \ne j$ ma non con $a_j$. Le rette $b_1, \dots, b_6$ sono di nuovo una sestupla, e la stessa regola le riporta a $a_1, \dots, a_6$.

::: definition def:cubs-double-six (Bisestupla)
Una **bisestupla** è una coppia di sestuple $\{l_1, \dots, l_6\}$, $\{l_1', \dots, l_6'\}$ tale che $l_i$ incontra $l_j'$ esattamente per $i \ne j$.
:::

::: lean def:cubs-double-six
:::

Ogni sestupla sta in esattamente una bisestupla. Quindi ci sono $72/2 = 36$ bisestuple (@fig:cubs-double-six).

::: figure fig:cubs-double-six {fig=g7-cubs-double-six width=0.9}
Una bisestupla come due file di sei rette. Ogni retta della fila superiore incontra le cinque rette della fila inferiore che non le stanno sotto.
:::

::: example ex:cubs-double-six (Una seconda bisestupla)
La simmetria $s$ manda la bisestupla delle $a_i$ e $b_i$ nelle file
$$ \begin{array}{cccccc} c_{23} & c_{13} & c_{12} & a_4 & a_5 & a_6 \\ b_1 & b_2 & b_3 & c_{56} & c_{46} & c_{45} \end{array} $$ {#eq:cubs-second-six}
Per esempio $c_{23}$ incontra $b_2$, $b_3$ e le tre rette $c_{56}$, $c_{46}$, $c_{45}$, ma non con $b_1$.
:::

::: check chk:cubs-configuration
1. Trova tutte le rette che incontrano sia $a_1$ sia $a_2$.
2. La retta $c_{12}$ incontra $c_{34}$. Qual è la terza retta nel loro piano?
3. Quante simmetrie fissano la retta $a_6$?
:::
