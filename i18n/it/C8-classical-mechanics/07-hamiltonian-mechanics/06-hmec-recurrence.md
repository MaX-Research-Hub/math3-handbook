---
title: Il teorema di ricorrenza di Poincaré
source: content/C8-classical-mechanics/07-hamiltonian-mechanics/06-hmec-recurrence.md
source_hash: "da1ba0ae"
translator: agent
reviewed_by: ""
---

Una regione limitata contiene solo un numero finito di insiemi disgiunti con la stessa misura positiva. Un'applicazione che conserva il volume porta un cubo in insiemi di questo tipo. Quindi due delle immagini devono incontrarsi, e da questo segue che uno stato ritorna. L'ragionamento non risolve alcuna equazione del moto.

## Il teorema

I volumi in questa sezione sono le misure di insiemi di Jordan misurabili in $\mathbb{R}^d$ (@def:jordan-measurable). Scrivi $\Phi^k$ per la $k$-esima iterata di $\Phi$. Il teorema seguente è il **teorema di ricorrenza di Poincaré**.

::: theorem thm:hmec-poincare-recurrence (Teorema di ricorrenza di Poincaré)
Sia $D \subseteq \mathbb{R}^d$ aperto e limitato. Sia $\Phi \colon D \to D$ iniettiva e di classe $C^1$ con $\lvert \det D\Phi\rvert = 1$ su $D$. Sia $U \subseteq D$ aperto e non vuoto.

1. Sia $V$ il volume di una scatola che contiene $D$, e sia $K \subseteq U$ un cubo chiuso di lato $a > 0$. Allora esistono $x \in K$ e $k$ con $1 \le k \le V/a^d$ tali che $\Phi^k(x) \in K$.
2. Esistono $y \in U$ e numeri $k_1 < k_2 < \cdots$ tali che $\Phi^{k_i}(y) \to y$. In particolare, $\Phi^k(y) \in U$ per infiniti valori di $k$.
:::

::: proof
1. Per il @thm:inverse-function, $\Phi$ è un diffeomorfismo su un insieme aperto. Quindi per il @thm:change-of-variables ognuno degli insiemi $K, \Phi(K), \Phi^2(K), \dots$ è compatto e di Jordan misurabile con volume $a^d$. Sia $N$ la parte intera di $V/a^d$. Se $K, \Phi(K), \dots, \Phi^N(K)$ fossero a due a due disgiunti, la loro unione avrebbe volume $(N + 1)a^d > V$ per la @prop:volume-additive. Questo è impossibile, poiché stanno in una scatola di volume $V$. Quindi $\Phi^i(x') = \Phi^j(x)$ per alcuni $x, x' \in K$ e $0 \le i < j \le N$. Poiché $\Phi^i$ è iniettiva, $\Phi^{j-i}(x) = x' \in K$. Poni $k = j - i$.
2. Sia $K_0 \subseteq U$ una palla chiusa di raggio positivo e sia $k_0 = 0$. Supponi di avere una palla chiusa $K_{i-1}$ di raggio positivo e un numero $k_{i-1}$. L'applicazione $\Phi^m$ con $m = k_{i-1} + 1$ soddisfa le ipotesi del teorema. Quindi la parte 1, per un cubo nell'interno di $K_{i-1}$, dà un punto $x$ e un multiplo $k_i \ge m > k_{i-1}$ di $m$, tali che $x$ e $\Phi^{k_i}(x)$ stanno nell'interno di $K_{i-1}$. Per continuità esiste una palla chiusa $K_i$ centrata in $x$, di raggio positivo al più $1/i$, con $K_i \subseteq K_{i-1}$ e $\Phi^{k_i}(K_i) \subseteq K_{i-1}$.

    Le palle $K_i$ sono annidate e compatte, quindi hanno un punto comune $y$. Per $i \ge 2$ sia $y$ sia $\Phi^{k_i}(y)$ stanno in $K_{i-1}$, quindi la loro distanza è al più $2/(i - 1)$. Quindi $\Phi^{k_i}(y) \to y$. Poiché $y \in U$ e $U$ è aperto, $\Phi^{k_i}(y) \in U$ per ogni $i$ sufficientemente grande.
:::

::: lean thm:hmec-poincare-recurrence
:::

Poiché $U$ è un insieme aperto qualsiasi, i punti $y$ della parte 2 sono densi in $D$. Il teorema non afferma che tutti i punti ritornino. Poincaré disse di più: i punti che ritornano in $U$ solo un numero finito di volte sono eccezionali [@poincare1890, §8]. Questo enunciato richiede una misura di insiemi che non sono necessariamente di Jordan misurabili, e N6 la dà.

La dimostrazione usa solo il volume, il limite $V$, e il fatto che $\Phi$ è continua e iniettiva. Funziona quindi anche su un toro o su un cilindro, con il volume di una regione che contiene $D$ al posto della scatola.

::: example ex:hmec-torus (Una traslazione del toro)
Sul toro quadrato $\mathbb{R}^2/\mathbb{Z}^2$ di area $1$ poni $\Phi(x, y) = (x + \sqrt2 - 1,\ y + \sqrt3 - 1)$. Un disco di raggio $0.07$ ha area $0.0154$, e $1/0.0154$ sta tra $64$ e $65$. Quindi per l'ragionamento della parte 1 il disco incontra una delle sue prime $64$ immagini. Infatti incontra per la prima volta la sua immagine numero $34$, come mostra il riquadro (a) della @fig:hmec-recurrence. Per l'applicazione $\Phi(x, y) = (2x + y, x + y)$ del toro, un disco viene stirato, ma la sua area resta la stessa. Quindi anch'esso incontra una delle sue prime $64$ immagini.
:::

::: figure fig:hmec-recurrence {fig=c8-hmec-recurrence panels=2 width=1.0}
Un disco di raggio $0.07$ nel toro quadrato, dove i lati opposti sono identificati. (a) Le sue immagini da $1$ a $34$ sotto la traslazione dell'@ex:hmec-torus. Le immagini da $1$ a $33$ non incontrano il disco, e l'immagine $34$ (scura) lo incontra. (b) Le sue immagini $1$ e $2$ sotto $(x, y) \mapsto (2x + y, x + y)$. Ognuna ha l'area del disco.
:::

## Regioni di energia

::: corollary cor:hmec-recurrence-energy (Ritorno a energia limitata)
Sia $H$ una funzione liscia su un insieme aperto $P \subseteq \mathbb{R}^{2n}$, senza dipendere da $t$. Supponi che l'insieme $D = \{ z \in P : H(z) < E \}$ sia non vuoto e contenuto in un sottoinsieme compatto di $P$. Allora ogni moto che inizia in $D$ è definito per tutti i tempi. Per ogni $\tau > 0$ e per ogni insieme aperto $U \subseteq D$ non vuoto, esiste uno stato $y \in U$ tale che $\Phi_{k\tau}(y) \in U$ per infiniti valori di $k$.
:::

::: proof
La funzione $H$ è costante lungo ogni moto, quindi un moto che inizia in $D$ resta in $D$. Per il @thm:exu-blowup un moto che termina a un tempo finito lascia ogni sottoinsieme compatto di $P$. Quindi il flusso è definito su $D$ per tutti i tempi, e $\Phi_\tau$ applicazione $D$ in $D$. È iniettiva, e il suo determinante è $1$ per il @thm:hmec-liouville, poiché l'@eq:hmec-symplectic-matrix dà $(\det X)^2 = 1$, e $\det X$ è continua nel tempo e vale $1$ all'inizio. Ora si applica il @thm:hmec-poincare-recurrence.
:::

::: lean cor:hmec-recurrence-energy
:::

Tutte e due le ipotesi sono essenziali. Per il punto libero $H = \frac12p^2$ sulla retta, gli insiemi $\{H < E\}$ non sono limitati, e uno stato con $p > 0$ non ritorna mai. Per il pendolo smorzato il volume si riduce, e un insieme aperto piccolo lontano dagli stati di quiete può uscire definitivamente.

## Un gas in una scatola

Metti $100$ molecole nella metà sinistra di una scatola e togli la parete centrale. Il gas riempie la scatola. Non lo vediamo tornare indietro. Ma le molecole formano un sistema hamiltoniano. Supponi che le pareti siano descritte da un'energia potenziale liscia che cresce senza limite vicino alle pareti, e che le forze tra le molecole abbiano un'energia potenziale liscia e limitata inferiormente. Allora le posizioni a data energia restano lontano dalle pareti, e i momenti sono limitati. Quindi il corollario si applica: vicino a ogni stato con tutte le molecole a sinistra, esiste uno stato che ritorna vicino a se stesso infinite volte.

Non c'è contraddizione, perché il teorema non dà un tempo utile. Il suo limite $V/a^d$ è un conteggio di cubetti piccoli in uno spazio di $600$ dimensioni. Un modello mostra la grandezza di questi numeri. Supponi che una volta al secondo ogni molecola sia a sinistra con probabilità $\frac12$, indipendentemente dalle altre. Allora tutte sono a sinistra una volta ogni $2^{100} \approx 1.27 \times 10^{30}$ secondi in media, cioè circa $4 \times 10^{22}$ anni. Questo numero appartiene al modello del lancio di monete. Il teorema non lo dà.

::: check chk:hmec-recurrence
1. Il teorema di ricorrenza si applica alla traslazione $x \mapsto x + 1$ della retta? Quale ipotesi non è soddisfatta?
2. L'applicazione $\Phi(x) = x/2$ manda l'intervallo $(-1, 1)$ in se stesso ed è iniettiva. Dimostra che nessun punto di $U = (\frac12, 1)$ ritorna in $U$. Quale ipotesi non è soddisfatta?
3. Nella parte 1 poni $D$ contenuto in un quadrato unitario del piano e poni che $K$ abbia lato $0.1$. Quanto può essere grande il primo $k$?
:::
