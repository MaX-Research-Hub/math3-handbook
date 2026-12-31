---
title: Punti a coordinate intere
source: content/D11-olympiad-combinatorics/10-combinatorial-geometry/05-cgeo-lattice.md
source_hash: "8d52f123"
translator: agent
reviewed_by: ""
---

Un **punto a coordinate intere** è un punto del piano con entrambe le coordinate intere. Un **poligono a vertici interi** è un poligono i cui vertici sono punti a coordinate intere. Per un poligono a vertici interi indichiamo con $I$ il numero di punti a coordinate intere interni e con $B$ il numero di punti a coordinate intere sul bordo. I vertici sono contati in $B$, così come i punti a coordinate intere interni ai lati.

## Punti su un segmento

::: lemma lem:cgeo-segment (Punti a coordinate intere su un segmento)
Siano $P$ e $Q$ punti a coordinate intere con $Q - P = (a, b) \ne (0, 0)$ e sia $d = \gcd(a, b)$. Allora il segmento $PQ$ contiene esattamente $d + 1$ punti a coordinate intere, che lo dividono in $d$ parti uguali.
:::

::: proof
Traslata $P$ nell'origine. Scrivi $a = d a'$ e $b = d b'$, quindi $\gcd(a', b') = 1$. I $d + 1$ punti $k (a', b')$ per $k = 0, 1, \dots, d$ sono punti a coordinate intere sul segmento, equidistanti. Viceversa, sia $t (a, b)$ con $0 \le t \le 1$ un punto a coordinate intere, quindi $ta$ e $tb$ sono interi. Per l'[[greatest-common-divisor|identità di Bézout]] esistono interi $u$, $v$ con $u a' + v b' = 1$. Allora $td = u (t a) + v (t b)$ è un intero, quindi $t = k/d$ per un intero $k$ con $0 \le k \le d$.
:::

Quindi i punti a coordinate intere sul bordo di un poligono a vertici interi provengono dai lati: un lato con vettore $(a, b)$ aggiunge $\gcd(a, b)$ punti, cioè il suo secondo estremo e i punti interni al lato.

## Il teorema di Pick

::: theorem thm:cgeo-pick (Teorema di Pick)
L'area di ogni poligono a vertici interi è

$$
I + \frac{B}{2} - 1.
$$ {#eq:cgeo-pick}
:::

La @fig:cgeo-pick mostra la formula su un poligono con 9 vertici e i passaggi della dimostrazione per i triangoli. Il teorema uscì nel 1899 [@pick1899]. La dimostrazione mostra che l'area e la formula cambiano nello stesso modo quando si divide un poligono in due, e poi le verifica su pezzi piccoli.

::: figure fig:cgeo-pick {fig=d11-cgeo-pick}
Primo riquadro: un poligono a vertici interi con 9 vertici. Ha $I = 19$ punti a coordinate intere all'interno (pieni) e $B = 16$ sul bordo (vuoti), e la sua area è $19 + 8 - 1 = 26$. Secondo riquadro: il triangolo con vertici $(0, 0)$, $(5, 2)$ e $(2, 4)$ è il rettangolo $5 \times 4$ meno tre triangoli rettangoli, ombreggiati. La sua area è $20 - 5 - 4 - 3 = 8 = 7 + 2 - 1$.
:::

::: proof
Scrivi $f(P) = I + B/2 - 1$ per un poligono a vertici interi $P$. La dimostrazione ha quattro passaggi.

*Passo 1: $f$ è additiva.* Un segmento tra due punti a coordinate intere del bordo di $P$ divida $P$ in due poligoni a vertici interi $P_1$ e $P_2$, e contenga $k$ punti a coordinate intere. I suoi due estremi stanno sul bordo di $P$, e gli altri $k - 2$ punti a coordinate intere stanno all'interno di $P$ ma sui bordi di $P_1$ e $P_2$. Quindi

$$
I = I_1 + I_2 + (k - 2), \qquad B = B_1 + B_2 - 2k + 2,
$$

dato che i $k$ punti del segmento sono contati sia in $B_1$ sia in $B_2$, e solo i due estremi appartengono a $B$. Allora $f(P) = I_1 + I_2 + \frac{B_1 + B_2}{2} - 2 = f(P_1) + f(P_2)$. L'area è additiva nello stesso modo. Quindi se due tra $P$, $P_1$, $P_2$ soddisfano la formula di Pick, la soddisfa anche il terzo.

*Passo 2: rettangoli.* Sia $R$ un rettangolo con lati $a$ e $b$ lungo le linee della griglia. Allora $I = (a - 1)(b - 1)$ e $B = 2a + 2b$, quindi $f(R) = ab$, che è l'area.

*Passo 3: triangoli.* Una diagonale del rettangolo $R$ lo divide in due triangoli rettangoli con cateti $a$ e $b$. Il mezzo giro attorno al centro di $R$ porta i punti a coordinate intere in punti a coordinate intere e scambia i due triangoli, quindi hanno lo stesso valore di $f$. Per il Passo 1 ciascuno ha $f = ab/2$, che è la sua area. Un triangolo a vertici interi generico $T$ sta nel più piccolo rettangolo, con i lati sulle linee della griglia, che lo contiene. Nel caso usuale della @fig:cgeo-pick, il rettangolo è $T$ insieme a tre triangoli rettangoli di questo tipo, incollati lungo i lati di $T$. Il Passo 1 applicato tre volte dà la formula di Pick per $T$. Gli altri casi, in cui $T$ ha un lato lungo una linea della griglia o serve anche un piccolo rettangolo, si trattano allo stesso modo (@exr:cgeo-pick-cases).

*Passo 4: poligoni.* Triangola $P$ con il @thm:cgeo-triangulation. I triangoli sono triangoli a vertici interi, poiché i loro vertici sono vertici di $P$. Usiamo l'induzione sul numero di triangoli. Se ce ne sono due o più, una diagonale della triangolazione divide $P$ in due poligoni a vertici interi triangolati con meno triangoli, e il Passo 1 conclude.
:::

::: corollary cor:cgeo-empty (Triangoli a vertici interi vuoti)
Un triangolo a vertici interi senza punti a coordinate intere diversi dai suoi vertici, né all'interno né sui lati, ha area $1/2$.
:::

::: proof
Qui $I = 0$ e $B = 3$, e l'@eq:cgeo-pick dà $0 + 3/2 - 1 = 1/2$.
:::

Il teorema di Pick non si estende a tre dimensioni. Nel 1957 Reeve trovò tetraedri a vertici interi senza altri punti a coordinate intere oltre ai vertici e con volumi grandi quanto si vuole [@reeve1957]; sono l'argomento dell'@exr:cgeo-reeve.

## Punti visibili

Mettiti nell'origine di un frutteto con un albero in ogni altro punto a coordinate intere. Un albero in $(a, b)$ è visibile quando nessun altro albero si trova sul segmento aperto dall'origine a $(a, b)$.

::: proposition prop:cgeo-visible (Punti a coordinate intere visibili)
Un punto a coordinate intere $(a, b) \ne (0, 0)$ è visibile dall'origine esattamente quando $\gcd(a, b) = 1$.
:::

::: proof
Per il @lem:cgeo-segment il segmento dall'origine a $(a, b)$ contiene $\gcd(a, b) + 1$ punti a coordinate intere. I suoi due estremi sono due di essi, quindi il segmento aperto contiene $\gcd(a, b) - 1$ alberi. Questo è zero esattamente quando $\gcd(a, b) = 1$.
:::

::: lean prop:cgeo-visible
:::

::: example ex:cgeo-hidden-block (Un blocco nascosto)
Per ogni $n \ge 1$ esiste un blocco $n \times n$ di punti a coordinate intere, nessuno dei quali è visibile dall'origine.

Vogliamo interi $a, b > 0$ tali che $\gcd(a + i, b + j) > 1$ per tutti gli $i, j$ in $\{0, 1, \dots, n - 1\}$. Prendi $n^2$ primi distinti $p_{ij}$, uno per ogni coppia $(i, j)$. Per il [[chinese-remainder-theorem|teorema cinese dei resti]] esiste un $a > 0$ con $a \equiv -i \pmod{p_{ij}}$ per tutte le coppie, poiché i moduli sono coprimi. Allo stesso modo esiste un $b > 0$ con $b \equiv -j \pmod{p_{ij}}$ per tutte le coppie. Allora $p_{ij}$ divide sia $a + i$ sia $b + j$, e per la @prop:cgeo-visible il punto $(a + i, b + j)$ è nascosto. Per $n = 2$ i primi $p_{00} = 2$, $p_{01} = 7$, $p_{10} = 5$ e $p_{11} = 3$ danno $a = 14$ e $b = 20$, e il blocco di $(14, 20)$, $(14, 21)$, $(15, 20)$, $(15, 21)$ è nascosto.
:::

I punti visibili non sono rari: l'@exr:cgeo-visible-count li conta in un quadrato piccolo, e circa $6/\pi^2$, cioè circa il 61 per cento, dei punti in un quadrato grande sono visibili.

::: check chk:cgeo-lattice
1. Il triangolo con vertici $(0, 0)$, $(4, 0)$ e $(0, 6)$ quanti punti a coordinate intere ha sul bordo, e quanti all'interno?
2. Il punto $(12, 18)$ è visibile dall'origine? Quanti punti a coordinate intere contiene il segmento dall'origine a questo punto?
3. Il quadrato con vertici $(0, 0)$, $(1, 2)$, $(-1, 3)$ e $(-2, 1)$ che area ha? Quanto valgono $B$ e $I$?
4. Nel Passo 1 della dimostrazione del @thm:cgeo-pick, perché il conteggio di $I$ guadagna $k - 2$ e non $k$?
:::
