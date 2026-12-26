---
title: L'equazione differenziale
source: content/N5-complex-analysis/13-elliptic/04-ell-differential-equation.md
source_hash: "7ae3a417"
translator: agent
reviewed_by: ""
---

Le funzioni $\wp$ e $\wp'$ non sono indipendenti. Il quadrato di $\wp'$ è un polinomio di terzo grado in $\wp$, e ogni funzione ellittica è un'espressione razionale nelle due. Questo riduce l'analisi delle funzioni ellittiche all'algebra di una cubica.

## L'equazione

Scriviamo $g_2 = 60 G_4$ e $g_3 = 140 G_6$, con le serie di Eisenstein della @def:ell-eisenstein. Questi due numeri sono gli *invarianti* del reticolo, e scriviamo $g_2(\Lambda)$ e $g_3(\Lambda)$ quando serve precisare il reticolo.

::: theorem thm:ell-differential-equation (L'equazione differenziale di ℘)
Per ogni $z \notin \Lambda$,
$$ \wp'(z)^2 = 4 \wp(z)^3 - g_2 \wp(z) - g_3 . $$ {#eq:ell-differential-equation}
:::

::: proof
Per l'@eq:ell-wp-laurent, vicino a $0$,
$$ \wp(z) = z^{-2} + 3 G_4 z^2 + 5 G_6 z^4 + O(z^6) , \qquad \wp'(z) = -2 z^{-3} + 6 G_4 z + 20 G_6 z^3 + O(z^5) . $$
Eleviamo al quadrato e al cubo queste serie e tratteniamo i termini fino a $z^0$:
$$ \wp'(z)^2 = 4 z^{-6} - 24 G_4 z^{-2} - 80 G_6 + O(z^2) , \qquad \wp(z)^3 = z^{-6} + 9 G_4 z^{-2} + 15 G_6 + O(z^2) . $$
Quindi
$$ \wp'(z)^2 - 4 \wp(z)^3 = -60 G_4 z^{-2} - 140 G_6 + O(z^2) = -g_2 \wp(z) - g_3 + O(z^2) , $$
dato che $g_2 \wp(z) = 60 G_4 z^{-2} + O(z^2)$. La funzione $F = \wp'^2 - 4\wp^3 + g_2 \wp + g_3$ è ellittica, e i suoi unici poli possibili sono i punti del reticolo. In $0$ è $O(z^2)$, quindi la singolarità è eliminabile e $F(0) = 0$. Per periodicità lo stesso vale in ogni punto del reticolo. Per il @thm:ell-liouville-constant $F$ è costante, e la costante è $F(0) = 0$.
:::

::: lean thm:ell-differential-equation
:::

Lo stesso metodo dà altre relazioni. Deriva l'@eq:ell-differential-equation e dividi per $2\wp'$, che non è la funzione nulla:
$$ \wp'' = 6 \wp^2 - \frac{g_2}{2} . $$ {#eq:ell-wp-second}
Confrontando i coefficienti nell'@eq:ell-wp-second si ottengono tutti i $G_{2k}$ per $k \ge 4$ come polinomi in $G_4$ e $G_6$. L'@exr:ell-g8 trova $G_8 = \frac37 G_4^2$.

L'equazione è un controllo per i calcoli numerici. L'@alg:ell-wp calcola $\wp$, $\wp'$, $g_2$ e $g_3$ mediante somme troncate, e l'@exr:ell-wp-compute verifica con questi valori l'@eq:ell-differential-equation.

## Le tre radici

::: proposition prop:ell-distinct-roots (I semiperiodi)
Siano $e_1 = \wp(\frac{\omega_1}{2})$, $e_2 = \wp(\frac{\omega_1 + \omega_2}{2})$ ed $e_3 = \wp(\frac{\omega_2}{2})$. Allora $\wp'$ ha zeri semplici nei tre semiperiodi e nessun altro zero in un parallelogramma fondamentale. I numeri $e_1, e_2, e_3$ sono distinti e
$$ 4x^3 - g_2 x - g_3 = 4 (x - e_1)(x - e_2)(x - e_3) . $$ {#eq:ell-roots}
Quindi $e_1 + e_2 + e_3 = 0$, e il discriminante $\Delta = g_2^3 - 27 g_3^2$ non è $0$.
:::

::: proof
Sia $u$ un semiperiodo, quindi $2u \in \Lambda$ e $u \notin \Lambda$. Allora $-u \equiv u$, e poiché $\wp'$ è dispari ed ellittica, $\wp'(u) = \wp'(-u) = -\wp'(u)$. Dunque $\wp'(u) = 0$. I tre semiperiodi non sono congrui tra loro. Per il @thm:ell-zeros-poles $\wp'$ ha esattamente tre zeri in un parallelogramma fondamentale, poiché il suo ordine è $3$. Quindi questi sono tutti i suoi zeri, e ciascuno è semplice.

La funzione $\wp - e_1$ si annulla in $\frac{\omega_1}{2}$, e allo stesso modo la sua derivata $\wp'$. Quindi $\frac{\omega_1}{2}$ è uno zero di ordine almeno $2$. L'ordine di $\wp - e_1$ è $2$, quindi per il @thm:ell-zeros-poles non ha altri zeri in un parallelogramma fondamentale. In particolare $\wp(\frac{\omega_1 + \omega_2}{2}) \ne e_1$ e $\wp(\frac{\omega_2}{2}) \ne e_1$. Lo stesso ragionamento per $e_2$ mostra che $e_2 \ne e_3$.

Per l'@eq:ell-differential-equation ogni $e_j$ è una radice di $4x^3 - g_2 x - g_3$, poiché $\wp'$ si annulla nei semiperiodi. Un polinomio di terzo grado con tre radici distinte $e_1, e_2, e_3$ e coefficiente direttivo $4$ è data dall'@eq:ell-roots. Il coefficiente di $x^2$ è $0$, quindi $e_1 + e_2 + e_3 = 0$. A meno di un fattore positivo, il discriminante del polinomio è $\Delta$, e non è $0$ poiché le radici sono distinte.
:::

::: lean prop:ell-distinct-roots
:::

Per un reticolo con $\bar\Lambda = \Lambda$, come un reticolo rettangolare $\mathbb{Z} \omega_1 + \mathbb{Z} \omega_2$ con $\omega_1 > 0$ e $\omega_2 \in i \mathbb{R}$, gli invarianti $g_2$ e $g_3$ sono reali. Nella @fig:ell-wp-real le tre radici sono $e_1 > e_2 > e_3$, dove $e_1$ è il valore minimo di $\wp$ sull'asse reale.

## Ogni funzione ellittica si ricava da ℘

::: theorem thm:ell-rational-in-wp (Le funzioni ellittiche sono razionali in ℘ e ℘′) {lean="none: needs the zeros and poles of the Weierstrass function with their orders; the proof is long"}
Ogni funzione ellittica $f$ rispetto a $\Lambda$ si può scrivere come
$$ f = R_1(\wp) + \wp' \, R_2(\wp) $$ {#eq:ell-rational-in-wp}
con funzioni razionali $R_1$ e $R_2$. Se $f$ è pari, allora $f = R_1(\wp)$.
:::

::: proof
Scrivi $f(z) = \frac{f(z) + f(-z)}{2} + \frac{f(z) - f(-z)}{2}$. La prima parte è pari. La seconda parte è dispari, e il suo rapporto con la funzione dispari $\wp'$ è pari. Dunque basta mostrare che una funzione ellittica pari $f \ne 0$ è una funzione razionale di $\wp$.

Esamina gli zeri e i poli di $f$ che non sono punti del reticolo. Scrivi $\operatorname{ord}_a f$ per l'ordine di uno zero in $a$, o meno l'ordine di un polo. Poiché $f$ è pari, $\operatorname{ord}_{-a} f = \operatorname{ord}_a f$. Se $a$ è un semiperiodo, allora $f(a + u) = f(-a - u) = f(a - u)$, quindi $u \mapsto f(a + u)$ è pari, e $\operatorname{ord}_a f$ è pari.

Ora raccogli i fattori. Prendi un punto $a$ da ciascuna coppia $\{ a, -a \}$ di zeri o poli non congrui in un parallelogramma fondamentale che non siano semiperiodi. Associagli il fattore $(\wp - \wp(a))^{\operatorname{ord}_a f}$. Per ogni semiperiodo $u$ con $\operatorname{ord}_u f \ne 0$, prendi il fattore $(\wp - \wp(u))^{\operatorname{ord}_u f / 2}$. Sia $g$ il prodotto di tutti questi fattori. Per $a$ non semiperiodo, $\wp - \wp(a)$ ha zeri semplici in $a$ e $-a$, che non sono congrui. Per un semiperiodo $u$ ha uno zero doppio in $u$. In entrambi i casi i suoi unici poli sono i punti del reticolo.

Quindi $f/g$ è ellittica, e i suoi zeri e poli possono essere solo punti del reticolo. Se non fosse costante, avrebbe un polo in $0$ e, per il @thm:ell-zeros-poles, anche uno zero nel parallelogramma fondamentale. Quello zero dovrebbe stare anch'esso in $0$, e questo è impossibile. Dunque $f/g$ è una costante $c$, e $f = c \, g$ è una funzione razionale di $\wp$.
:::

La dimostrazione è costruttiva: servono solo gli zeri e i poli di $f$. Per esempio, $\wp(2z)$ è pari ed ellittica, quindi è una funzione razionale di $\wp(z)$; l'@exr:ell-duplication la trova. La funzione dispari $\wp'(z)^{-1}$ è uguale a $\wp' \cdot \frac{1}{\wp'^2} = \wp' \cdot \frac{1}{4\wp^3 - g_2\wp - g_3}$, una forma dell'@eq:ell-rational-in-wp con $R_1 = 0$.

::: check chk:ell-differential-equation
Per il reticolo quadrato $\mathbb{Z} + \mathbb{Z} i$ abbiamo trovato $e_2 = 0$ ed $e_3 = -e_1$. (a) Esprimi $g_2$ e $g_3$ in termini di $e_1$. (b) Con $e_1 \approx 6.8752$ dalla @fig:ell-wp-real, calcola $g_2$. (c) Quanto vale $\wp''$ nel semiperiodo $\frac12$?
:::
