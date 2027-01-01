---
title: Interpolazione di Hermite
source: content/C1-numerical-analysis/03-interpolation/06-itp-hermite.md
source_hash: "f1b1879c"
translator: agent
reviewed_by: ""
---

Un'auto passa davanti a due paletti. Per ciascun paletto conosciamo la posizione e la velocità. Un percorso che coincide con le posizioni ma non con le velocità farebbe subire all'auto un salto di velocità nei paletti. Con due valori e due pendenze abbiamo quattro condizioni, e un cubico ha quattro coefficienti. Interpolare insieme valori e derivate si chiama interpolazione di Hermite.

## Il problema

::: definition def:itp-hermite (Interpolazione di Hermite)
Siano $x_0, \dots, x_n$ distinti e siano dati i numeri $f_j$ e $f'_j$. L'**interpolazione di Hermite** consiste nel trovare $p \in \mathcal{P}_{2n + 1}$ tale che
$$ p(x_j) = f_j \quad \text{e} \quad p'(x_j) = f'_j , \qquad j = 0, \dots, n . $$ {#eq:itp-hermite}
:::

::: lean def:itp-hermite
:::

Le condizioni sono $2n + 2$ e $\dim \mathcal{P}_{2n + 1} = 2n + 2$. Il teorema seguente fornisce insieme esistenza, unicità ed errore.

::: theorem thm:itp-hermite (Interpolazione di Hermite) {lean="none: Mathlib has no Hermite interpolation, and the error formula needs Rolle's theorem 2n + 2 times"}
Il problema dell'@eq:itp-hermite ha esattamente una soluzione. Se $f_j = f(x_j)$ e $f'_j = f'(x_j)$ con $f \in C^{2n + 2}[a, b]$, allora per ogni $x \in [a, b]$ esiste un $\xi$ nel più piccolo intervallo che contiene $x$ e i nodi, tale che
$$ f(x) - p(x) = \frac{f^{(2n + 2)}(\xi)}{(2n + 2)!} \, \ell(x)^2 . $$ {#eq:itp-hermite-error}
:::

::: proof
L'applicazione $p \mapsto (p(x_0), p'(x_0), \dots, p(x_n), p'(x_n))$ è lineare da $\mathcal{P}_{2n + 1}$ a $\mathbb{R}^{2n + 2}$. Se $p$ appartiene al nucleo, ogni $x_j$ è uno zero doppio di $p$, quindi $\ell^2$ divide $p$. Poiché $\ell^2$ ha grado $2n + 2$, si ha $p = 0$. Un'applicazione lineare iniettiva tra spazi di dimensione finita uguale è suriettiva, quindi il problema ha una soluzione.

Per l'errore, sia $x$ distinto dai nodi e scegli $K$ tale che $g(t) = f(t) - p(t) - K \ell(t)^2$ si annulli in $t = x$. Allora $g$ ha gli $n + 2$ zeri distinti $x_0, \dots, x_n, x$. Per il teorema di Rolle (@thm:rolle), $g'$ ha $n + 1$ zeri strettamente compresi tra loro, e $g'$ si annulla inoltre negli $n + 1$ nodi. Questi $2n + 2$ zeri di $g'$ sono distinti. Applicando il teorema di Rolle altre $2n + 1$ volte si ottiene un $\xi$ con $g^{(2n + 2)}(\xi) = 0$, cioè $f^{(2n + 2)}(\xi) = K (2n + 2)!$.
:::

## Tabelle confluenti

La forma di Newton funziona anche per i dati di Hermite. Elenca ogni nodo due volte, $z_0 = z_1 = x_0$, $z_2 = z_3 = x_1$ e così via, e costruisci la tabella delle differenze divise con $f[x_j, x_j] = f'_j$ dall'@eq:itp-confluent. Il polinomio
$$ p(x) = \sum_{k = 0}^{2n + 1} f[z_0, \dots, z_k] \prod_{i = 0}^{k - 1} (x - z_i) $$
risolve l'@eq:itp-hermite: è il limite degli interpolanti in nodi distinti $z_i$ che si avvicinano a coppie, e questi interpolanti coincidono con $f$ e con le sue differenze divise.

::: example ex:itp-hermite-cubic (Un interpolante cubico di Hermite)
Sia $p(0) = 0.2$, $p'(0) = 1.5$, $p(1) = 0.8$ e $p'(1) = -1$. La tabella sui nodi $z = 0, 0, 1, 1$ ha come prima colonna $f[0, 0] = 1.5$, $f[0, 1] = 0.6$, $f[1, 1] = -1$. La colonna successiva è $f[0, 0, 1] = 0.6 - 1.5 = -0.9$ e $f[0, 1, 1] = -1 - 0.6 = -1.6$, e l'ultimo elemento è $f[0, 0, 1, 1] = -1.6 + 0.9 = -0.7$. Quindi
$$ p(x) = 0.2 + 1.5 x - 0.9 x^2 - 0.7 x^2 (x - 1) , $$
e $p(1) = 0.8$, $p'(1) = 1.5 - 1.8 - 0.7 = -1$. La @fig:itp-hermite mostra questo cubico.
:::

::: figure fig:itp-hermite {fig=c1-itp-hermite width=0.7}
L'interpolante cubico di Hermite dell'@ex:itp-hermite-cubic su $[0, 1]$. Parte da $0.2$ con pendenza $1.5$ e arriva a $0.8$ con pendenza $-1$ (tangenti tratteggiate); il suo massimo è vicino a $0.92$.
:::

Su un intervallo di lunghezza $h$, l'@eq:itp-hermite-error con $n = 1$ dà il limite dell'errore $\lVert f^{(4)} \rVert_\infty h^4/384$, poiché $\lvert (x - x_0)(x - x_1) \rvert \le h^2/4$. Tanti pezzi cubici di Hermite su una griglia danno una funzione con derivata prima continua, e richiedono le pendenze di $f$.

## Altri dati

Un caso contrario: non ogni insieme di condizioni su valori e derivate ammette soluzione. Cerca $p \in \mathcal{P}_2$ con $p(-1) = f_0$, $p'(0) = d$ e $p(1) = f_1$. Per $p(x) = c_0 + c_1 x + c_2 x^2$ le condizioni diventano $c_0 - c_1 + c_2 = f_0$, $c_1 = d$, $c_0 + c_1 + c_2 = f_1$. La prima e l'ultima danno $c_1 = (f_1 - f_0)/2$, quindi non esiste soluzione a meno che $d = (f_1 - f_0)/2$, e in tal caso ce ne sono infinite. Problemi di questo tipo, con una derivata in un punto dove non è dato il valore, si chiamano problemi di interpolazione di Birkhoff. I dati di Hermite, dove ogni derivata è accompagnata da tutte le derivate inferiori nello stesso punto, sono sempre risolvibili; la dimostrazione del @thm:itp-hermite si estende a $p^{(i)}(x_j)$ per $i < m_j$.

::: pitfall pit:itp-hermite-slopes
L'errore dell'@eq:itp-hermite-error suppone pendenze esatte. Se le pendenze derivano da differenze finite dei dati, i loro errori d'ordine $h$ o $h^2$ entrano nell'interpolante moltiplicati per $h$, e l'ordine $h^4$ si perde. La @sec:itp-splines fa a meno delle pendenze.
:::

::: check chk:itp-hermite
1. Scrivi l'interpolante di Hermite di $f(x) = x^4$ nei nodi $0$ e $1$.
2. Calcola l'errore dell'interpolante della domanda 1 in $x = \frac{1}{2}$ e confrontalo con l'@eq:itp-hermite-error.
3. Quante condizioni ha il problema di Hermite con valori, derivata prima e derivata seconda in $n + 1$ nodi, e a quale spazio appartiene $p$?
:::
