---
title: Il prolungamento analitico
source: content/N5-complex-analysis/12-gamma-zeta/01-gz-continuation.md
source_hash: "f1901842"
translator: agent
reviewed_by: ""
---

Una funzione olomorfa è spesso data da una formula che ha senso solo su una parte del piano, come una serie di potenze o un integrale. Questa sezione descrive come una funzione di questo tipo si estende passo per passo e perché ogni passo ha al più un risultato.

## Elementi di funzione

::: definition def:gz-function-element (Elemento di funzione)
Un **elemento di funzione** è una coppia $(f, D)$, dove $D$ è un disco aperto e $f$ è olomorfa su $D$. Un elemento di funzione $(g, E)$ è un **prolungamento analitico diretto** di $(f, D)$ se $D \cap E \ne \emptyset$ e $f = g$ su $D \cap E$.
:::

::: lean def:gz-function-element
:::

L'intersezione di due dischi è convessa, quindi è connessa. Per il [[identity-theorem|teorema d'identità]] (@thm:cif-identity), il disco $E$ e i valori di $f$ su un disco piccolo in $D \cap E$ determinano $g$. Quindi per un dato $E$ esiste al più un prolungamento diretto. La relazione è simmetrica, ma non è transitiva: $(g, E)$ può prolungare $(f, D)$ e $(h, F)$ può prolungare $(g, E)$, mentre $f \ne h$ su $D \cap F$. Nell'@ex:gz-log-chain una catena di prolungamenti diretti del logaritmo ritorna al disco iniziale con valori nuovi.

::: example ex:gz-geometric (La serie geometrica)
La serie $f(z) = \sum_{n \ge 0} z^n$ ha disco di convergenza $D(0, 1)$ e somma $\frac{1}{1 - z}$. In $b = -\frac12$ lo sviluppo di $\frac{1}{1 - z}$ è
$$ \frac{1}{1 - z} = \frac{1}{\frac32 - (z + \frac12)} = \sum_{n \ge 0} \Big( \frac23 \Big)^{n+1} \Big( z + \frac12 \Big)^n , $$
con raggio $\frac32$. Quindi $(g, D(-\frac12, \frac32))$, con $g$ questa nuova serie, è un prolungamento diretto di $(f, D(0, 1))$, e il nuovo disco arriva fino a $-2$. Per il @thm:cps-recentering la serie di $f$ sviluppata di nuovo in $b$ converge sempre su $D(b, 1 - |b|)$. Il suo raggio è la distanza da $b$ al punto singolare più vicino, che qui è $1$, quindi può essere maggiore di $1 - |b|$.
:::

Una catena di passi di questo tipo estende $f$ a un insieme più grande. Ogni passo usa la serie dell'elemento precedente in un nuovo centro, e il suo disco di convergenza si estende fino al punto più vicino dove la funzione non può essere olomorfa.

## Prolungamento lungo un cammino

::: definition def:gz-continuation-path (Prolungamento lungo un cammino)
Sia $\gamma \colon [0, 1] \to \mathbb{C}$ un [[path|cammino]]. Un **prolungamento analitico lungo un cammino** $\gamma$ è una successione finita di elementi di funzione $(f_0, D_0), \dots, (f_n, D_n)$ con punti $0 = s_0 < s_1 < \dots < s_n = 1$ tali che

1. $\gamma([s_j, s_{j+1}]) \subseteq D_j$ per $j < n$, e $\gamma(1) \in D_n$;
2. $(f_{j+1}, D_{j+1})$ è un prolungamento diretto di $(f_j, D_j)$ per $j < n$.

Si dice che $(f_n, D_n)$ è ottenuto da $(f_0, D_0)$ per prolungamento lungo $\gamma$.
:::

::: lean def:gz-continuation-path
:::

Il punto $\gamma(s_{j+1})$ appartiene a $D_j$ e a $D_{j+1}$, quindi i due dischi si intersecano. La @fig:gz-chain mostra una catena. Qui ogni elemento è una serie di potenze e ogni disco è contenuto nel disco di convergenza della serie nel suo centro.

::: figure fig:gz-chain {fig=n5-gz-chain width=0.55}
Una catena di dischi $D_0, \dots, D_5$ lungo il cammino $\gamma(s) = 4s + 1.2 i \sin(\pi s)$ da $z_0 = 0$ a $z_5 = 4$, con centri $z_j = \gamma(j/5)$. Le croci sono punti singolari della funzione. Ogni disco ha $0.9$ volte il raggio che arriva alla croce più vicina, ogni pezzo del cammino da $z_j$ a $z_{j+1}$ è contenuto in $D_j$, e ogni centro $z_{j+1}$ appartiene a $D_j$.
:::

## Unicità

Due catene lungo lo stesso cammino possono usare dischi diversi e punti $s_j$ diversi. Il teorema seguente dice che il risultato finale non dipende da queste scelte.

::: theorem thm:gz-uniqueness (Unicità del prolungamento lungo un cammino) {lean="none: needs a common subdivision of two continuations along a path; the proof is long"}
Siano $(f_0, D_0), \dots, (f_n, D_n)$ con i punti $s_j$, e $(g_0, E_0), \dots, (g_m, E_m)$ con i punti $t_k$, due prolungamenti lungo lo stesso cammino $\gamma$. Se $f_0 = g_0$ in un intorno di $\gamma(0)$, allora $f_n = g_m$ su $D_n \cap E_m$.
:::

::: proof
Sia $I_j = [s_j, s_{j+1}]$ per $j < n$ e $I_n = \{1\}$, e definisci $J_k$ allo stesso modo a partire dai punti $t_k$. Dimostriamo per induzione su $j + k$ l'enunciato: se $I_j \cap J_k \ne \emptyset$, allora $f_j = g_k$ su $D_j \cap E_k$. Questo insieme è convesso e contiene un punto del cammino, quindi è una regione. Per il teorema d'identità basta dimostrare che $f_j = g_k$ su un disco piccolo contenuto in esso.

Per $j + k = 0$ questa è l'ipotesi. Sia $j + k > 0$ con $I_j \cap J_k \ne \emptyset$ e supponi $s_j \ge t_k$; l'altro caso è identico con i ruoli scambiati. Allora $j \ge 1$ e $s_j \in J_k$, quindi l'intervallo $I_{j-1}$, che termina in $s_j$, interseca $J_k$. Per l'ipotesi induttiva $f_{j-1} = g_k$ su $D_{j-1} \cap E_k$. Il punto $p = \gamma(s_j)$ appartiene a $D_{j-1}$, $D_j$ e $E_k$. Su un disco piccolo intorno a $p$ contenuto in tutti e tre gli insiemi, $f_j = f_{j-1} = g_k$. Quindi $f_j = g_k$ su $D_j \cap E_k$.

Alla fine $I_n = J_m = \{1\}$, e l'enunciato dà $f_n = g_m$ su $D_n \cap E_m$.
:::

Quindi l'elemento terminale è determinato in un intorno di $\gamma(1)$ dall'elemento iniziale e dal cammino. In Mathlib il teorema d'identità usato qui è `AnalyticOnNhd.eqOn_of_preconnected_of_eventuallyEq`.

::: example ex:gz-log-chain (Il logaritmo lungo la circonferenza)
Sia $D_j = D(e^{2\pi i j/8}, 1)$ per $j = 0, \dots, 8$, e sia $f_0$ il logaritmo principale su $D_0$ (@def:cps-principal-log). Nessun $D_j$ contiene $0$, quindi su ogni $D_j$ esiste un ramo di $\log z$. Scegli $f_{j+1}$ come il ramo uguale a $f_j$ su $D_j \cap D_{j+1}$. Con $\gamma(s) = e^{2\pi i s}$ e $s_j = j/8$, questo è un prolungamento lungo $\gamma$, poiché ogni arco di angolo $\frac{\pi}{4}$ rimane a distanza al più $2 \sin \frac{\pi}{8} < 1$ dal suo punto iniziale. Ogni passo aggiunge $\frac{\pi i}{4}$ al valore nel centro, quindi $f_8(1) = 2\pi i$. I dischi $D_0$ e $D_8$ sono uguali, ma $f_8 = f_0 + 2\pi i$. Quindi un prolungamento attorno a un cammino chiuso può tornare con valori nuovi.
:::

::: check chk:gz-continuation
1. Trova il raggio della serie di $\frac{1}{1 - z}$ centrata in $b = \frac{i}{2}$.
2. È $(\operatorname{Log}(z), D(-1 + i, 1))$ un prolungamento diretto di $(\operatorname{Log}(z), D(-1 - i, 1))$? Spiega.
3. Sia $f(z) = \sum_{n \ge 1} \frac{z^n}{n}$ su $D(0, 1)$. Quale funzione di $z$ è $f$, e in quale punto si arresta ogni prolungamento di $f$?
:::
