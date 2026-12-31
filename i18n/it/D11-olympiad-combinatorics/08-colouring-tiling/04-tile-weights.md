---
title: Pesi e colorazioni complesse
source: content/D11-olympiad-combinatorics/08-colouring-tiling/04-tile-weights.md
source_hash: "c9fc959a"
translator: agent
reviewed_by: ""
---

Una colorazione con $k$ colori conta le caselle di ciascun colore, e una tessera aggiunge uno ad alcuni di questi conteggi. Un peso svolge lo stesso lavoro con un solo numero. Assegna a ogni casella $c$ un numero $w(c)$, e definisci il peso di un insieme di caselle come la somma dei numeri delle sue caselle.

::: proposition prop:tile-weights (Pesi)
Sia $w$ un peso sulle caselle tale che ogni tessera delle forme ammesse, in ogni posizione, abbia peso 0. Allora ogni scacchiera che può essere ricoperta da queste forme ha peso 0.
:::

::: proof
Le tessere di una tassellazione sono a due a due disgiunte e ricoprono la scacchiera, quindi il peso della scacchiera è la somma dei pesi delle sue tessere, e ciascuno di questi è 0.
:::

::: lean prop:tile-weights
:::

La colorazione a scacchiera è il peso $w(x, y) = (-1)^{x + y}$, che vale $+1$ sulle caselle scure e $-1$ sulle caselle chiare. Un domino ha peso $1 - 1 = 0$, e la @prop:tile-balance è la @prop:tile-weights per questo peso. I pesi possono assumere valori qualsiasi, anche complessi, e la scelta giusta può rendere breve una dimostrazione.

## Una colorazione complessa per le barre

Sia $k \ge 2$ e sia $\omega = \cos(2\pi/k) + i \sin(2\pi/k)$, una radice dell'unità con $\omega^k = 1$ e $\omega^j \ne 1$ per $0 < j < k$. Assegna alla casella $(x, y)$ il peso $\omega^{x + y}$. Questa è la colorazione $(x + y) \bmod k$ della @sec:tile-more-colours, con il colore $j$ sostituito dal numero $\omega^j$.

Una barra di $k$ caselle in riga, che inizia dalla casella $(x, y)$, ha peso
$$ \omega^{x + y} \left( 1 + \omega + \omega^2 + \dots + \omega^{k-1} \right) = \omega^{x + y} \, \frac{\omega^k - 1}{\omega - 1} = 0, $$
e una barra in colonna ha lo stesso peso. La scacchiera $a \times b$ ha peso
$$ \sum_{y=0}^{a-1} \sum_{x=0}^{b-1} \omega^{x} \omega^{y} = \left( \sum_{x=0}^{b-1} \omega^x \right) \left( \sum_{y=0}^{a-1} \omega^y \right) = \frac{(\omega^b - 1)(\omega^a - 1)}{(\omega - 1)^2}. $$ {#eq:tile-board-weight}
Questo vale 0 esattamente quando $\omega^a = 1$ oppure $\omega^b = 1$, cioè quando $k$ divide $a$ oppure $b$. Con la @prop:tile-weights questo dimostra di nuovo la parte difficile del @thm:tile-bars, in tre righe. Il peso della scacchiera è il prodotto di una somma sulle righe e una somma sulle colonne, quindi tutto il calcolo si riduce a due somme geometriche. La dimostrazione per conteggio dei colori doveva trovare due colori che differissero, mentre il peso complesso evita questa ricerca.

## Rettangoli con un lato intero

Il teorema seguente lascia la griglia. Le tessere sono ora rettangoli nel piano con lati paralleli agli assi, di dimensioni reali qualsiasi. Un lato ha lunghezza intera quando la sua lunghezza è un numero intero.

::: theorem thm:tile-integer-side (Teorema del lato intero)
Se un rettangolo è suddiviso in un numero finito di rettangoli, ciascuno con almeno un lato di lunghezza intera, allora il rettangolo ha un lato di lunghezza intera.
:::

S. Wagon ha raccolto quattordici dimostrazioni di questo teorema nel 1987 [@wagon1987]. La dimostrazione che segue sostituisce la griglia della scacchiera con una griglia di passo mezza unità.

::: proof
Colora il piano con quadrati di lato $\tfrac12$, come nel primo riquadro della @fig:tile-integer-side: il quadrato $[\tfrac i2, \tfrac{i+1}{2}] \times [\tfrac j2, \tfrac{j+1}{2}]$ è scuro quando $i + j$ è pari e chiaro quando $i + j$ è dispari. Per un rettangolo $R$ con lati paralleli agli assi, sia $D(R)$ l'area della sua parte scura meno l'area della sua parte chiara.

Sia $g(x) = 1$ quando $\lfloor 2x \rfloor$ è pari e $g(x) = -1$ quando è dispari. Quindi $g$ vale $+1$ sulla prima metà di ogni intervallo unitario $[j, j + 1)$ e $-1$ sulla seconda metà. Un punto $(x, y)$ è scuro esattamente quando $g(x) g(y) = 1$. Per un intervallo $I$, sia $G(I)$ la lunghezza della parte di $I$ dove $g = 1$ meno la lunghezza della parte dove $g = -1$. Le rette $x = \tfrac i2$ e $y = \tfrac j2$ dividono il rettangolo $R = I \times J$ in rettangolini $I_s \times J_t$, ciascuno contenuto in un singolo quadrato della colorazione. Ognuno ha segno $g(I_s) g(J_t)$, con $g$ valutato in un punto qualsiasi all'interno, e area $\lvert I_s \rvert \lvert J_t \rvert$. Quindi
$$ D(I \times J) = \sum_{s, t} g(I_s) \lvert I_s \rvert \, g(J_t) \lvert J_t \rvert = G(I) \, G(J). $$

Un intervallo di lunghezza intera è unione di intervalli di lunghezza 1, con al più un punto in comune. La funzione $g$ ha periodo 1. Quando $u$ non è intero, taglia l'intervallo $[u, u + 1)$ nell'intero che vi si trova e sposta il pezzo sinistro di 1. I due pezzi formano allora un intervallo di lunghezza 1 che inizia in un intero. Quindi $G([u, u + 1)) = \tfrac12 - \tfrac12 = 0$. Quindi $G(I) = 0$ quando $I$ ha lunghezza intera, e allora $D(R) = 0$ per ogni rettangolo $R$ con un lato intero. Le tessere ricoprono il rettangolo grande e si sovrappongono solo lungo i loro bordi, che non hanno area. Quindi $D$ del rettangolo grande è la somma di $D$ sulle tessere, che è 0.

Sposta il rettangolo grande in modo che il suo vertice in basso a sinistra sia l'origine: $R = [0, A] \times [0, B]$. Lo spostamento trasforma ogni tessera in una tessera delle stesse dimensioni, quindi anche il rettangolo spostato ha $D(R) = 0$. Scrivi $A = m + \alpha$ con $m$ intero e $0 \le \alpha < 1$. Allora $G([0, A]) = G([0, m]) + G([m, m + \alpha]) = h(\alpha)$, dove $h(\alpha) = \alpha$ per $\alpha \le \tfrac12$ e $h(\alpha) = 1 - \alpha$ per $\alpha \ge \tfrac12$. Il valore $h(\alpha)$ è positivo per $0 < \alpha < 1$. Con $B = n + \beta$ nello stesso modo, $0 = D(R) = h(\alpha) h(\beta)$. Quindi $\alpha = 0$ oppure $\beta = 0$, e $A$ oppure $B$ è intero.
:::

::: figure fig:tile-integer-side {fig=d11-tile-integer-side}
La scacchiera di passo mezza unità. Primo riquadro: un rettangolo $3.5 \times 3$ suddiviso in sei rettangoli, ciascuno con un lato di lunghezza intera, quindi ciascuno copre un'area scura pari all'area chiara. Secondo riquadro: il rettangolo $[0, 1.75] \times [0, 1.25]$. La striscia di larghezza 1 e la striscia di altezza 1 sono bilanciate, e l'angolo di $0.75 \times 0.25$ ha $\tfrac18$ scuro e $\tfrac1{16}$ chiaro, quindi $D = h(0.75) h(0.25) = \tfrac1{16}$.
:::

La dimostrazione è un ragionamento di colorazione in cui i colori hanno aree invece di conteggi. La scelta dell'origine è importante. Un rettangolo senza lati interi potrebbe comunque avere $D = 0$ in un'altra posizione, quindi la dimostrazione sposta prima il rettangolo grande in un vertice della colorazione. L'integrale di $e^{2\pi i (x + y)}$ su un rettangolo dà una seconda dimostrazione, la versione continua del peso complesso qui sopra (@exr:tile-integer-side-complex).

::: check chk:tile-weights
1. Calcola il peso dell'@eq:tile-board-weight per $k = 4$, $a = 6$ e $b = 6$. È 0?
2. Trova $D([0, 0.3] \times [0, 0.8])$ e $D([0.25, 1.25] \times [0, 0.4])$.
3. La dimostrazione del @thm:tile-integer-side sposta tutta la tassellazione in modo che il rettangolo grande abbia il suo vertice nell'origine. Perché $D$ di ogni tessera spostata è ancora 0?
:::
