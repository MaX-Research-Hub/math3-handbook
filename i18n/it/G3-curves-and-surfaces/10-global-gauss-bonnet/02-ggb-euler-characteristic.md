---
title: La caratteristica di Eulero
source: content/G3-curves-and-surfaces/10-global-gauss-bonnet/02-ggb-euler-characteristic.md
source_hash: "342249d7"
translator: agent
reviewed_by: ""
---

Conta i vertici, gli spigoli e le facce di un cubo: $8$, $12$ e $6$. Allora $8 - 12 + 6 = 2$. Anche per il tetraedro e l'ottaedro della @sec:ggb-triangulations otteniamo $2$, e per tutte e due le triangolazioni del toro otteniamo $0$. Il numero $V - E + F$ sembra dipendere solo dalla superficie, non da come la tagliamo.

## La definizione

::: definition def:ggb-euler-characteristic (Caratteristica di Eulero)
Sia $\mathcal{T}$ una triangolazione di una regione regolare $R$ con $V$ vertici, $E$ spigoli e $F$ triangoli. La **caratteristica di Eulero** di $\mathcal{T}$ è il numero intero
$$ \chi(\mathcal{T}) = V - E + F . $$ {#eq:ggb-chi}
:::

::: lean def:ggb-euler-characteristic
:::

Nella @sec:ggb-consequences dimostriamo che tutte le triangolazioni di $R$ hanno la stessa caratteristica di Eulero, e allora scriviamo $\chi(R)$. Fino a quel punto il numero riguarda la triangolazione. Ecco i valori che conosciamo finora.

::: example ex:ggb-chi-values (Primi valori)
1. La sfera: il tetraedro, l'ottaedro e l'icosaedro della @sec:ggb-triangulations danno $4 - 6 + 4$, $6 - 12 + 8$ e $12 - 30 + 20$, tutti uguali a $2$.
2. Il toro: la griglia dà $mn - 3mn + 2mn = 0$, e il toro a sette vertici dà $7 - 21 + 14 = 0$.
3. Un triangolo: un singolo triangolo è una triangolazione di se stesso, con $\chi = 3 - 3 + 1 = 1$. Se lo tagliamo in tre triangoli da un punto interno, otteniamo di nuovo $4 - 6 + 3 = 1$.
4. Una striscia sul cilindro $x^2 + y^2 = 1$, $0 \le z \le 1$: poni $m \ge 3$ vertici su ognuna delle sue due circonferenze di bordo, il vertice $k$ sotto il vertice $k'$, e prendi i triangoli $\{k, k + 1, (k + 1)'\}$ e $\{k, (k + 1)', k'\}$. Allora $V = 2m$, $E = 4m$ e $F = 2m$, quindi $\chi = 0$.
:::

Un controesempio mostra che per il conteggio servono le condizioni della @def:ggb-triangulation. Taglia il quadrato $[0, 1]^2$ in due triangoli con una diagonale. Taglia il quadrato vicino $[1, 2] \times [0, 1]$ in tre triangoli con i segmenti dal punto $(1, \frac12)$ ai vertici $(2, 0)$ e $(2, 1)$. I cinque pezzi coprono il rettangolo $[0, 2] \times [0, 1]$. Ma il vertice $(1, \frac12)$ dei triangoli di destra sta nel punto medio di uno spigolo di un triangolo di sinistra, e la condizione 2 lo vieta. Allora il conteggio $V - E + F$ non ha un significato chiaro. Ci sono $7$ punti e $5$ triangoli, e il segmento da $(1, 0)$ a $(1, 1)$ è uno spigolo a sinistra e due spigoli a destra. Con $12$ spigoli il conteggio dà $0$, e con $11$ spigoli dà $1$.

## Il raffinamento

I modi più semplici di dividere una triangolazione in pezzi più piccoli non cambiano $V - E + F$. La @fig:ggb-refinement mostra le tre mosse.

::: figure fig:ggb-refinement {fig=g3-ggb-refinement width=1.0}
Tre mosse che raffinano una triangolazione. A sinistra: un nuovo vertice interno a un triangolo, unito ai suoi tre vertici. Al centro: un nuovo vertice interno a uno spigolo tra due triangoli, unito ai loro vertici opposti. A destra: un nuovo vertice interno a uno spigolo sul bordo di $R$, unito al vertice opposto. Sotto ogni riquadro ci sono le variazioni di $V$, $E$ e $F$. In ogni caso la variazione di $V - E + F$ è $0$.
:::

::: theorem thm:ggb-refinement (Il raffinamento non cambia la caratteristica di Eulero)
Sia $\mathcal{T}$ una triangolazione di una regione regolare $R$, e sia $\mathcal{T}'$ una triangolazione di $R$ ottenuta da $\mathcal{T}$ con una di queste mosse:

1. scegli un punto $\mathbf{p}$ interno a un triangolo $T$, e sostituisci $T$ con tre triangoli, ognuno con uno spigolo di $T$ e due nuovi spigoli da $\mathbf{p}$ agli estremi di quello spigolo;
2. scegli un punto $\mathbf{p}$ interno a uno spigolo $e$ che appartiene a due triangoli $T_1$ e $T_2$, e taglia ogni $T_i$ in due con un nuovo spigolo da $\mathbf{p}$ al vertice non su $e$;
3. scegli un punto $\mathbf{p}$ interno a uno spigolo $e$ sul bordo di $R$, nel triangolo $T$, e taglia $T$ in due con un nuovo spigolo da $\mathbf{p}$ al vertice non su $e$.

Allora $\chi(\mathcal{T}') = \chi(\mathcal{T})$. Quindi ogni triangolazione ottenuta da $\mathcal{T}$ con un numero finito di mosse ha la caratteristica di Eulero di $\mathcal{T}$.
:::

::: proof
Contiamo che cosa aggiunge e che cosa toglie ogni mossa.

1. Un nuovo vertice $\mathbf{p}$. Tre nuovi spigoli, da $\mathbf{p}$ ai vertici di $T$, e nessuno spigolo si perde. Un triangolo si perde e tre sono nuovi. Quindi $V$, $E$ e $F$ variano di $+1$, $+3$ e $+2$, e $V - E + F$ varia di $1 - 3 + 2 = 0$.
2. Un nuovo vertice. Lo spigolo $e$ diventa due spigoli, quindi c'è uno spigolo in più, e i due tagli ne aggiungono altri due. Due triangoli si perdono e quattro sono nuovi. Quindi le variazioni sono $+1$, $+3$ e $+2$, e di nuovo $1 - 3 + 2 = 0$.
3. Un nuovo vertice. Lo spigolo $e$ diventa due spigoli, e il taglio ne aggiunge un altro. Un triangolo si perde e due sono nuovi. Quindi le variazioni sono $+1$, $+2$ e $+1$, e $1 - 2 + 1 = 0$.

L'ultimo enunciato segue per induzione sul numero di mosse.
:::

::: lean thm:ggb-refinement
:::

Il teorema suppone che i nuovi spigoli possano essere scelti in modo che $\mathcal{T}'$ sia una triangolazione. In una carta in cui il triangolo è convesso, bastano i segmenti.

Il teorema non dimostra ancora che tutte le triangolazioni di $R$ hanno la stessa caratteristica di Eulero. Per arrivarci basterebbe dimostrare che due triangolazioni hanno un raffinamento comune, cioè una terza triangolazione che si ottiene da ognuna delle due con delle mosse. Questo è vero, ma la dimostrazione è delicata, poiché i loro spigoli possono incrociarsi infinite volte. Invece, nella @sec:ggb-consequences, il teorema di Gauss-Bonnet dimostra subito l'invarianza.

## La formula di Eulero per i poliedri convessi

Un poliedro convesso è un insieme limitato $P \subseteq \mathbb{R}^3$ che è l'intersezione di un numero finito di semispazi chiusi e che ha un punto interno. Il suo bordo è formato da poligoni convessi, le sue facce, che si incontrano lungo gli spigoli e nei vertici. Eulero affermò nel 1758 che $V - E + F = 2$ per ogni poliedro convesso [@euler1758]. La prima dimostrazione valida per tutti è di Legendre [@legendre1794], e usa le aree.

::: theorem thm:ggb-euler-polyhedra (La formula di Eulero per i poliedri convessi)
Sia $P$ un poliedro convesso con $V$ vertici, $E$ spigoli e $F$ facce. Allora
$$ V - E + F = 2 . $$ {#eq:ggb-euler-polyhedra}
:::

::: proof
Trasliamo $P$ in modo che l'origine sia un punto interno di $P$. Sia $\pi(\mathbf{p}) = \mathbf{p}/\lVert \mathbf{p} \rVert$ la proiezione radiale sulla sfera unitaria $S^2$. Ogni raggio dall'origine incontra il bordo di $P$ in esattamente un punto. Infatti esce dall'insieme limitato $P$ in qualche punto, e ogni punto del segmento aperto da un punto interno a un punto di un insieme convesso è un punto interno. Quindi $\pi$ manda il bordo di $P$ in modo biunivoco su $S^2$.

Sia $f$ una faccia con $n_f$ lati. Sta su un piano $\mathbf{n} \cdot \mathbf{p} = c$ con $c > 0$, poiché l'origine sta dentro $P$ e quindi non su questo piano. Uno spigolo di $f$ sta su un piano per l'origine, quindi $\pi$ lo manda in un arco di una circonferenza massima, una geodetica di $S^2$. Tagliamo $f$ in $n_f - 2$ triangoli con le diagonali da uno dei suoi vertici. Le diagonali stanno in $f$, poiché $f$ è convessa. L'immagine di ognuno di questi triangoli è un triangolo geodetico di $S^2$, e sta nell'emisfero aperto $\mathbf{n} \cdot \mathbf{p} > 0$. Su questo emisfero la proiezione centrale sul piano di $f$ è una carta in cui l'immagine è un triangolo con i lati rettilinei, quindi l'immagine è una regione semplice. Sulla sfera unitaria $K = 1$, e il @thm:lgb-angle-sum dice che la somma degli angoli interni di un triangolo geodetico $\Delta$ è $\pi + \iint_{\Delta} K\,dA = \pi + \operatorname{area}(\Delta)$. La somma degli angoli degli $n_f - 2$ triangoli è la somma degli angoli di $\pi(f)$, poiché gli angoli nel vertice comune formano insieme l'angolo di $\pi(f)$ in quel punto. Quindi
$$ \operatorname{area}(\pi(f)) = (\text{somma degli angoli interni di } \pi(f)) - (n_f - 2)\pi . $$
Ora sommiamo su tutte le facce. Le immagini delle facce coprono $S^2$ e si sovrappongono solo lungo archi, che hanno area $0$, quindi la somma delle aree è $4\pi$. In ogni vertice $\mathbf{v}$ di $P$ le facce con il vertice $\mathbf{v}$ coprono un intorno di $\mathbf{v}$ nel bordo di $P$. Quindi le loro immagini coprono un intorno di $\pi(\mathbf{v})$, e i loro angoli in $\pi(\mathbf{v})$ hanno somma $2\pi$. Quindi la somma di tutti gli angoli interni è $2\pi V$. Ogni spigolo è un lato di esattamente due facce, quindi $\sum_f n_f = 2E$. Quindi
$$ 4\pi = 2\pi V - \pi \sum_f n_f + 2\pi F = 2\pi V - 2\pi E + 2\pi F , $$
e $V - E + F = 2$.
:::

::: example ex:ggb-chi-worked (Un conteggio svolto: il cubo troncato)
Taglia ogni vertice di un cubo con un piano che incontra i tre spigoli di quel vertice a un terzo della loro lunghezza. Il nuovo solido ha $8$ triangoli, uno per ogni vecchio vertice, e $6$ ottagoni, uno per ogni vecchia faccia, quindi $F = 14$. Ogni triangolo ha $3$ vertici, e ogni vertice del nuovo solido appartiene a esattamente un triangolo, quindi $V = 8 \cdot 3 = 24$. Ogni vertice appartiene a $3$ spigoli e ogni spigolo ha $2$ estremi, quindi $E = 24 \cdot 3/2 = 36$. Allora $V - E + F = 24 - 36 + 14 = 2$, come dice il @thm:ggb-euler-polyhedra. Verifichiamo contando gli spigoli con le facce: le facce hanno $8 \cdot 3 + 6 \cdot 8 = 72$ lati, e ogni spigolo è il lato di due facce.
:::

::: pitfall pit:ggb-nonconvex
Per la formula $V - E + F = 2$ serve che il poliedro sia convesso, o almeno che abbia la forma di una sfera. Una cornice fatta di quattro travi quadrate ha un foro. Taglia la sua superficie in $16$ facce convesse: quattro trapezi in alto, quattro in basso e otto rettangoli sui lati. Ci sono $16$ vertici e $32$ spigoli. Allora $V - E + F = 16 - 32 + 16 = 0$, il valore del toro. Il teorema di Gauss-Bonnet lo spiega: è la curvatura totale a decidere.
:::

::: check chk:ggb-euler-characteristic
1. Una piramide ha una base quadrata. Trova $V$, $E$ e $F$, e verifica l'@eq:ggb-euler-polyhedra.
2. Applica la mossa della parte 1 del @thm:ggb-refinement a ogni triangolo del tetraedro su $S^2$. Quali sono i nuovi $V$, $E$ e $F$?
3. Un poliedro convesso ha solo facce triangolari. Dimostra che $3F = 2E$, e scrivi $E$ e $F$ con $V$.
:::
