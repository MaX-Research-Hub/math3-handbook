---
title: Algoritmi che dimostrano l'esistenza
source: content/D11-olympiad-combinatorics/11-construction-proofs/04-cons-algorithms.md
source_hash: "950839df"
translator: agent
reviewed_by: ""
---

Per dimostrare che un oggetto esiste, possiamo descrivere una procedura che lo costruisce e dimostrare che la procedura funziona. La dimostrazione ha le due parti di ogni algoritmo. Ogni passo deve essere lecito, e la procedura deve terminare nell'oggetto che vogliamo.

## Sei scatole di monete

::: proposition prop:cons-boxes (IMO 2010, Problema 5)
In ciascuna delle sei scatole $B_1, B_2, B_3, B_4, B_5, B_6$ c'è inizialmente una moneta. Sono ammessi due tipi di operazione:

- Tipo 1: Scegli una scatola non vuota $B_j$ con $1 \le j \le 5$. Togli una moneta da $B_j$ e aggiungi due monete a $B_{j+1}$.
- Tipo 2: Scegli una scatola non vuota $B_k$ con $1 \le k \le 4$. Togli una moneta da $B_k$ e scambia il contenuto delle scatole (eventualmente vuote) $B_{k+1}$ e $B_{k+2}$.

Stabilisci se esiste una successione finita di queste operazioni dopo la quale le scatole $B_1, B_2, B_3, B_4, B_5$ siano vuote e la scatola $B_6$ contenga esattamente $2010^{2010^{2010}}$ monete. (Nota che $a^{b^c} = a^{(b^c)}$.)

È il Problema 5 delle Olimpiadi tenutesi ad Astana [@imo2010]. La risposta è sì.
:::

Scrivi $A = 2010^{2010^{2010}}$, e descrivi uno stato come l'elenco dei numeri di monete nelle scatole. Una mossa di tipo 1 raddoppia una moneta e la sposta nella scatola successiva. Una mossa di tipo 2 spende una moneta per scambiare due scatole. Con sole mosse di tipo 1, le sei monete danno al massimo $2^5 + 2^4 + \dots + 1 = 63$ monete nell'ultima scatola. Sono gli scambi a far crescere i numeri. Costruiamo la procedura a partire da due lemmi, ciascuno su poche scatole consecutive, mentre le altre scatole non cambiano. La @fig:cons-boxes mostra tutto il percorso nel primo riquadro e il primo lemma nel secondo.

::: lemma lem:cons-double (Raddoppio)
Siano $a \ge 1$ e $k \le 4$. Lo stato $(a, 0, 0)$ delle scatole $B_k, B_{k+1}, B_{k+2}$ può diventare $(0, 2^a, 0)$.
:::

::: proof
Una mossa di tipo 1 su $B_k$ dà $(a - 1, 2, 0)$. Ora supponi che lo stato sia $(a - j, 2^j, 0)$ con $a - j \ge 1$. Usa $2^j$ mosse di tipo 1 su $B_{k+1}$ per ottenere $(a - j, 0, 2^{j+1})$. Poi una mossa di tipo 2 su $B_k$ scambia le ultime due scatole e dà $(a - j - 1, 2^{j+1}, 0)$. Dopo $a - 1$ di questi cicli lo stato è $(0, 2^a, 0)$.
:::

::: lean lem:cons-double
:::

Sia $P_1 = 2$ e $P_{j+1} = 2^{P_j}$, quindi $P_2 = 4$, $P_3 = 16$ e $P_4 = 65536$. I numeri $P_j$ sono **torri** di 2.

::: lemma lem:cons-tower (Torri)
Siano $a \ge 1$ e $k \le 3$. Lo stato $(a, 0, 0, 0)$ delle scatole $B_k, \dots, B_{k+3}$ può diventare $(0, P_a, 0, 0)$.
:::

::: proof
Una mossa di tipo 1 su $B_k$ dà $(a - 1, P_1, 0, 0)$. Supponi che lo stato sia $(a - j, P_j, 0, 0)$ con $a - j \ge 1$. Il @lem:cons-double sulle scatole $B_{k+1}, B_{k+2}, B_{k+3}$ dà $(a - j, 0, 2^{P_j}, 0)$, che è $(a - j, 0, P_{j+1}, 0)$. Una mossa di tipo 2 su $B_k$ dà $(a - j - 1, P_{j+1}, 0, 0)$. Dopo $a - 1$ di questi cicli lo stato è $(0, P_a, 0, 0)$.
:::

::: figure fig:cons-boxes {fig=d11-cons-boxes}
Primo riquadro: il percorso da una moneta in ogni scatola ad $A$ monete in $B_6$; le scatole che cambiano a ogni passo sono evidenziate. Cinque mosse singole danno $(0, 3, 0, 0, 0, 0)$. Due usi del @lem:cons-tower danno 16 monete in $B_3$ e poi $P_{16}$ monete in $B_4$. Mosse di tipo 2 su $B_4$ tolgono monete finché non ne restano $A/4$, e mosse di tipo 1 le raddoppiano due volte. Secondo riquadro: il @lem:cons-double per $a = 3$, da $(3, 0, 0)$ a $(0, 8, 0)$.
:::

::: proof (Dimostrazione della @prop:cons-boxes)
Parti con una mossa di tipo 1 su $B_5$, poi mosse di tipo 2 su $B_4$, $B_3$, $B_2$ e $B_1$:

$$
(1, 1, 1, 1, 1, 1) \to (1, 1, 1, 1, 0, 3) \to (1, 1, 1, 0, 3, 0) \to (1, 1, 0, 3, 0, 0) \to (1, 0, 3, 0, 0, 0) \to (0, 3, 0, 0, 0, 0).
$$

Il @lem:cons-tower su $B_2, \dots, B_5$ dà $(0, 0, P_3, 0, 0, 0) = (0, 0, 16, 0, 0, 0)$. Il @lem:cons-tower su $B_3, \dots, B_6$ dà $(0, 0, 0, P_{16}, 0, 0)$.

Ora confronta $A$ con $P_{16}$. Poiché $2010 < 2^{11}$, si ha $A < 2^{11 \cdot 2010^{2010}}$. Inoltre $11 \cdot 2010^{2010} < 2^4 \cdot 2^{11 \cdot 2010} = 2^{22114}$. Quindi $A < 2^{2^{22114}}$. I numeri $P_j$ crescono, quindi $P_{14} \ge P_4 = 65536 > 22114$, e allora $P_{15} = 2^{P_{14}} > 2^{22114}$ e $P_{16} = 2^{P_{15}} > 2^{2^{22114}} > A$.

Il numero $A$ è divisibile per 4, poiché 2010 è pari e l'esponente è almeno 2. Una mossa di tipo 2 su $B_4$ toglie una moneta da $B_4$ e scambia le scatole vuote $B_5$ e $B_6$. Usa $P_{16} - A/4$ di queste mosse per raggiungere $(0, 0, 0, A/4, 0, 0)$. Poi $A/4$ mosse di tipo 1 su $B_4$ danno $(0, 0, 0, 0, A/2, 0)$, e $A/2$ mosse di tipo 1 su $B_5$ danno $(0, 0, 0, 0, 0, A)$.
:::

Le monete della prima scatola guidano i cicli di un lemma, come il contatore di un ciclo in un programma. L'@exr:cons-boxes-finite mostra che ogni successione di mosse deve fermarsi, quindi i numeri grandi vengono dall'ordine delle mosse e non da un processo che dura per sempre.

## Le carte del mago

Il problema seguente chiede un conteggio. Per contare gli oggetti buoni, dobbiamo trovarli tutti, e la ricerca è una procedura: una scelta impone la successiva, finché tutto l'oggetto non è determinato.

::: proposition prop:cons-magician (IMO 2000, Problema 4)
Le carte numerate da 1 a 100 sono distribuite in tre scatole, e ogni scatola riceve almeno una carta. Poi si scelgono due delle scatole, si prende una carta da ciascuna e se ne annuncia la somma. In quanti modi si possono distribuire le carte in modo che questa somma indichi sempre quale scatola non è stata scelta?

È il Problema 4 delle Olimpiadi tenutesi a Taejon [@imo2000], detto con parole nostre. La risposta è 12.
:::

Scrivi $X + Y$ per l'insieme delle somme $x + y$ con $x$ in $X$ e $y$ in $Y$. Una distribuzione nelle scatole $X$, $Y$, $Z$ è buona esattamente quando i tre insiemi $X + Y$, $Y + Z$ e $X + Z$ sono a due a due disgiunti. Allora ogni somma indica la sua coppia di scatole, e quindi la terza scatola. Due carte consecutive $t$ e $t + 1$ formano un **cambiamento** quando si trovano in scatole diverse. La @fig:cons-magician mostra i due tipi di distribuzione buona che la dimostrazione trova.

::: figure fig:cons-magician {fig=d11-cons-magician}
Primo riquadro: le carte da 1 a 15 distribuite secondo il resto modulo 3, con tre tipi di punto per le tre scatole. Secondo riquadro: la distribuzione $\{1\}$, $B = \{2, \dots, 99\}$, $\{100\}$. Le somme delle tre coppie di scatole riempiono tre tratti disgiunti della retta dei numeri: da 3 a 100, poi 101, poi da 102 a 199.
:::

::: lemma lem:cons-change (Un cambiamento determina i suoi vicini)
In una distribuzione buona, sia $n$ in $X$ e $n + 1$ in $Y$, e sia $Z$ la terza scatola. Allora per ogni $z$ in $Z$ con $2 \le z \le 99$, la carta $z - 1$ è in $Y$ e la carta $z + 1$ è in $X$.
:::

::: proof
La somma $n + z$ appartiene a $X + Z$, e $n + z = (n + 1) + (z - 1)$. Se $z - 1$ fosse in $X$, questa somma apparterrebbe anche a $Y + X$. Se $z - 1$ fosse in $Z$, apparterrebbe anche a $Y + Z$. Entrambe le cose sono impossibili, quindi $z - 1$ è in $Y$. Allo stesso modo $(n + 1) + z$ appartiene a $Y + Z$, ed è uguale a $n + (z + 1)$. Se $z + 1$ fosse in $Y$, questa somma apparterrebbe a $X + Y$, e se $z + 1$ fosse in $Z$, apparterrebbe a $X + Z$. Quindi $z + 1$ è in $X$.
:::

::: proof (Dimostrazione della @prop:cons-magician)
*Due famiglie di distribuzioni buone.* Metti ogni carta nella scatola del suo resto modulo 3. Due carte delle scatole dei resti 1 e 2 danno una somma multipla di 3. Le coppie di resti 0 e 1, e 0 e 2, danno somme con resti 1 e 2. Quindi il resto della somma indica la coppia. I tre resti possono andare nelle tre scatole in $3! = 6$ modi. Poi, metti la carta 1 in una scatola, le carte da 2 a 99 in una seconda scatola, e la carta 100 nella terza. Le somme vanno da 3 a 100, poi 101, poi da 102 a 199, come nella @fig:cons-magician, quindi la distribuzione è buona. Questo dà altre 6 distribuzioni, diverse dalle prime 6.

*Non ce ne sono altre.* Prendi una distribuzione buona. Le scatole non sono vuote, quindi c'è un cambiamento. Ci sono due casi.

Caso 1: qualche cambiamento $n, n + 1$ ha una carta $z$ nella sua terza scatola con $2 \le z \le 99$. Dai i nomi alle scatole in modo che $n$ sia in $X$, $n + 1$ sia in $Y$ e $z$ sia in $Z$. Per il @lem:cons-change, $z - 1$ è in $Y$ e $z + 1$ è in $X$. Quindi le carte $z - 1, z$ formano un cambiamento da $Y$ a $Z$, e le carte $z, z + 1$ formano un cambiamento da $Z$ a $X$. Applica il lemma a tutti e tre i cambiamenti, da $X$ a $Y$, da $Y$ a $Z$ e da $Z$ a $X$. Questo dà una regola per ogni carta $t$ con $2 \le t \le 99$: la scatola di $t + 1$ viene dopo la scatola di $t$ nel ciclo $X \to Y \to Z \to X$, e la scatola di $t - 1$ viene prima. La prima parte della regola per $t = 2, \dots, 99$ determina le scatole di $3, \dots, 100$ a partire dalla scatola di 2. La seconda parte per $t = 2$ determina la scatola di 1. Quindi le scatole di $1, 2, \dots, 100$ seguono il ciclo, e la distribuzione è una delle sei per resti.

Caso 2: per ogni cambiamento, la terza scatola non contiene nessuna carta da 2 a 99. Supponi che due carte da 2 a 99 si trovino in scatole diverse. Allora qualche cambiamento $t, t + 1$ ha $2 \le t < t + 1 \le 99$, diciamo da $X$ a $Y$, e la terza scatola $Z$ è un sottoinsieme di $\{1, 100\}$. Se 1 è in $Z$, le carte 1 e 2 formano un cambiamento, e la sua terza scatola contiene $t$ o $t + 1$, una carta da 2 a 99. Se 100 è in $Z$, le carte 99 e 100 formano un cambiamento con lo stesso problema. Entrambe le cose contraddicono il Caso 2. Quindi le carte da 2 a 99 stanno in una scatola. Le altre due scatole non sono vuote e usano solo le carte 1 e 100, quindi una contiene 1 e l'altra contiene 100. Questa è una delle sei distribuzioni della seconda famiglia.
:::

::: check chk:cons-algorithms
1. Con sole mosse di tipo 1, perché $B_6$ non può mai contenere più di 63 monete?
2. Segui il @lem:cons-double per $a = 2$, ed elenca gli stati.
3. Nella distribuzione per resti, quale coppia di scatole indica la somma 100?
4. Nel Caso 1 della dimostrazione della @prop:cons-magician, perché le scatole di $z - 1$, $z$ e $z + 1$ sono tutte diverse?
:::
