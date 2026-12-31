---
title: Criterio di Mahler
source: content/G12-lie-groups/12-lattices/05-mahl-criterion.md
source_hash: "bf8bf221"
translator: agent
reviewed_by: ""
---

Nelle ultime due sezioni il gruppo è stato dato e abbiamo studiato il quoziente. Ora ci volgiamo ai punti del quoziente: sono reticoli in $\mathbb{R}^n$, e ci chiediamo quando un insieme di reticoli è limitato.

::: definition def:mahl-space-of-lattices (Spazio dei reticoli)
Lo [[space-of-lattices|**spazio dei reticoli unimodulari**]] è $X_n = SL(n, \mathbb{R})/SL(n, \mathbb{Z})$. Il punto $g\,SL(n, \mathbb{Z})$ è il reticolo $g\mathbb{Z}^n$. Per $\Lambda \in X_n$ sia $\ell(\Lambda)$ la lunghezza del più breve vettore non nullo di $\Lambda$.
:::

::: lean def:mahl-space-of-lattices
:::

La parola *unimodulare* significa qui che il covolume è $1$. La topologia è quella del quoziente: $\Lambda_k \to \Lambda$ se e solo se esistono basi di $\Lambda_k$ che convergono a una base di $\Lambda$. Questo segue dalle sezioni locali del @thm:gsub-quotient. Per il @thm:mahl-finite-volume lo spazio $X_n$ ha una sola misura di probabilità $SL(n, \mathbb{R})$-invariante. Indichiamo con $\lambda_1$ tale misura. Un *reticolo casuale* è un punto casuale di $X_n$ con questa legge.

La funzione $\ell$ è continua. Infatti per $h \in SL(n, \mathbb{R})$ ogni vettore $v$ soddisfa $|v|/\lVert h^{-1} \rVert \le |hv| \le \lVert h \rVert |v|$. Quindi
$$ \lVert h^{-1} \rVert^{-1}\ell(\Lambda) \le \ell(h\Lambda) \le \lVert h \rVert \, \ell(\Lambda) , $$ {#eq:mahl-ell}
e tutti e due i fattori tendono a $1$ per $h \to I$.

::: theorem thm:mahl-mahler (Criterio di Mahler) {lean="none: not in Mathlib"}
Un sottoinsieme $M$ di $X_n$ ha chiusura compatta se e solo se esiste un numero $r > 0$ tale che $\ell(\Lambda) \ge r$ per ogni $\Lambda \in M$.
:::

::: proof
Se la chiusura di $M$ è compatta, allora la funzione continua positiva $\ell$ ammette un minimo $r > 0$ su di essa.

Viceversa, sia $\ell \ge r$ su $M$. Per il @thm:mahl-siegel ogni $\Lambda \in M$ è della forma $g\mathbb{Z}^n$ con $g = kan \in \mathfrak{S}$. La prima colonna $a_1k_1$ di $g$ appartiene a $\Lambda$, quindi $a_1 \ge r$. Per le condizioni di Siegel
$$ a_i \ge \Big( \frac{\sqrt3}{2} \Big)^{i - 1}a_1 \ge \Big( \frac{\sqrt3}{2} \Big)^{n}r = s \qquad (1 \le i \le n) . $$ {#eq:mahl-lower}
Poiché $\prod a_i = 1$, si ha anche $a_i \le s^{-(n - 1)}$. Quindi $(k, a, n)$ appartiene a un sottoinsieme compatto di $K \times A \times N$, che non dipende da $\Lambda$. La sua immagine in $X_n$ è compatta e contiene $M$.
:::

Questo teorema è il [[mahler-criterion|**criterio di compattezza di Mahler**]] [@mahler1946]. A parole, i reticoli di una successione in $X_n$ possono uscire da ogni insieme compatto in un solo modo: contengono vettori sempre più corti. Quindi $X_n$ è unione degli insiemi compatti $\{ \Lambda : \ell(\Lambda) \ge r \}$, e il resto $\{ \ell < r \}$ è detto *cuspide*. Per $n = 2$ la base ridotta ha $|v_1| = y^{-1/2}$, quindi
$$ \ell(\Lambda) = y^{-1/2} \quad \text{per la forma } x + iy \in \mathcal{F} , $$ {#eq:mahl-ell-y}
e la cuspide è l'estremità superiore di $\mathcal{F}$.

::: example ex:mahl-cusp (Un cammino verso la cuspide)
Sia $\Lambda_t = \operatorname{diag}(1/t, t)\mathbb{Z}^2$ per $t \ge 1$. I punti $(m/t, 0)$ si avvicinano sempre di più tra loro, mentre le righe si allontanano, alla distanza $t$ (la @fig:mahl-cusp). Si ha $\ell(\Lambda_t) = 1/t$, e la forma è $\tau = it^2$. La successione $\Lambda_1, \Lambda_2, \dots$ non ha punti limite in $X_2$. Fissato un disco grande, i punti di $\Lambda_t$ in esso finiscono per riempire un segmento. Quindi il limite degli insiemi $\Lambda_t$ è una retta, che non è un reticolo.
:::

::: figure fig:mahl-cusp {fig=g12-mahl-cusp width=1.0}
I reticoli $\operatorname{diag}(1/t, t)\mathbb{Z}^2$ per $t = 1$, $1.5$ e $2.5$. La cella ha sempre area $1$. Il vettore più breve ha lunghezza $1/t$, e la forma sale in $\mathcal{F}$.
:::

::: pitfall pit:mahl-covolume
Attenzione: il criterio riguarda reticoli con covolume fissato. I reticoli $t\mathbb{Z}^n$ per $t \ge 1$ non hanno vettori corti, ma nessun insieme compatto di matrici li contiene tutti. Per reticoli di covolume arbitrario servono due limitazioni: $\ell(\Lambda) \ge r$ e un limite superiore per il covolume.
:::

::: corollary cor:mahl-systole (I migliori reticoli esistono) {lean="none: the statement uses the length of a shortest nonzero vector of a lattice, which this library has not defined yet"}
La funzione $\ell$ ha un massimo su $X_n$, e $1 \le \max\ell \le (4/3)^{(n - 1)/4}$. Per $n = 2$ il massimo è $(4/3)^{1/4} \approx 1.0746$, e solo le copie ruotate del reticolo esagonale lo raggiungono.
:::

::: proof
L'insieme $\{ \ell \ge 1 \}$ è chiuso e contiene $\mathbb{Z}^n$. Per il @thm:mahl-mahler esso è compatto, quindi $\ell$ ha un massimo. Il limite superiore è il @cor:mahl-hermite. Per $n = 2$ si usa l'@eq:mahl-ell-y. Il valore minimo di $y$ su $\mathcal{F}$ è $\frac{\sqrt3}{2}$, raggiunto solo nei due angoli.
:::

Le palle di raggio $\frac12\ell(\Lambda)$ centrate nei punti di $\Lambda$ non si sovrappongono. Quindi il corollario afferma che tra tutti i reticoli ve n'è uno che fornisce l'impaccamento più denso di palle uguali in $\mathbb{R}^n$ con centri in un reticolo. La compattezza dimostra che tale reticolo esiste, ma non lo trova. La @fig:mahl-shortest mostra $\ell$ su $\mathcal{F}$.

::: figure fig:mahl-shortest {fig=g12-mahl-shortest width=0.72}
Curve di livello della lunghezza $\ell$ del vettore più breve su $\mathcal{F}$. Il massimo $1.0746$ si trova negli angoli. La parte sopra ogni curva è un intorno della cuspide, e il numero a destra è la sua quota rispetto a tutti i reticoli.
:::

::: check chk:mahl-criterion
1. Per quali $c$ l'insieme $\{ \Lambda \in X_2 : \ell(\Lambda) \ge c \}$ è vuoto?
2. Sia $C \subset SL(n, \mathbb{R})$ compatto e $\Lambda \in X_n$. Dimostra che $\ell \ge r > 0$ su $\{ h\Lambda : h \in C \}$, prima con l'@eq:mahl-ell e poi con il criterio.
3. Dai un cammino in $X_3$ verso la cuspide per cui anche la seconda distanza successiva $a_2$ tenda a $0$.
:::
