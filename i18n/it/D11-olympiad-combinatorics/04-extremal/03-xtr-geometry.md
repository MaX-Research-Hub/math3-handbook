---
title: Oggetti estremali in geometria
source: content/D11-olympiad-combinatorics/04-extremal/03-xtr-geometry.md
source_hash: "97b39413"
translator: agent
reviewed_by: ""
---

Un insieme finito di punti nel piano determina un numero finito di coppie, triangoli e rette. Esiste quindi una coppia di punti più vicina, un triangolo di area massima, un punto più basso e un punto più a sinistra. Ciascuno di questi è un candidato per il passo 1 del principio dell'estremo. Questa sezione usa la coppia più vicina due volte, prima in un rompicapo e poi nel teorema che apre il capitolo.

## La coppia più vicina

::: example ex:xtr-pie (Battaglia di torte)
Un numero dispari di persone sta in un campo, e le distanze tra due qualsiasi di loro sono tutte diverse. Al segnale, ogni persona lancia una torta alla persona più vicina a sé. Dimostra che almeno una persona non viene colpita.
:::

Dimostriamo per induzione sul numero dispari $n$ di persone. Per $n = 1$ nessuno lancia, e l'unica persona nel campo resta asciutta. Sia $n \ge 3$, e siano $A$ e $B$ la coppia più vicina, alla distanza minima tra tutte. Allora $B$ è la persona più vicina ad $A$ e $A$ è la persona più vicina a $B$, quindi $A$ e $B$ si lanciano torte a vicenda. Ci sono due casi.

- Un'altra persona lancia verso $A$ o verso $B$. Allora $A$ e $B$ insieme ricevono almeno tre delle $n$ torte, e le altre $n - 2$ persone ne ricevono al massimo $n - 3$. Quindi una di loro non viene colpita.
- Nessun altro lancia verso $A$ o verso $B$. Allora le altre $n - 2$ persone si lanciano tra loro, ciascuna verso la persona più vicina nel gruppo più piccolo. Poiché $n - 2$ è dispari, l'ipotesi induttiva dà una persona del gruppo più piccolo che non viene colpita.

La @fig:xtr-closest-pair mostra sette persone. Le due persone della coppia più vicina si colpiscono a vicenda, e tre persone restano asciutte.

::: figure fig:xtr-closest-pair {fig=d11-xtr-closest-pair}
Sette persone in un campo, con tutte le distanze diverse. Ogni freccia va da una persona alla persona più vicina. Le due persone della coppia più vicina, in basso a sinistra, si colpiscono a vicenda. I tre punti vuoti non ricevono nessuna torta.
:::

La coppia più vicina era l'oggetto giusto perché è una coppia che il resto del campo non può alterare. I suoi due membri sono bersagli l'uno dell'altro, qualunque che cosa facciano gli altri, e il problema si riduce di due persone.

## Rette per due punti

Per un punto $P$ e una retta $\ell$, la distanza $d(P, \ell)$ è la distanza minima da $P$ a un punto di $\ell$. Si ottiene nel piede $Q$ della perpendicolare da $P$ a $\ell$, ed è $0$ solo quando $P$ appartiene a $\ell$. Per un insieme finito $S$ di punti, una retta che contiene almeno due punti di $S$ è una retta di $S$. Una retta di $S$ che contiene esattamente due punti di $S$ è una retta ordinaria.

::: theorem thm:xtr-sylvester-gallai (Teorema di Sylvester-Gallai)
Sia $S$ un insieme finito di punti nel piano, non tutti su un'unica retta. Allora $S$ ha una retta ordinaria.
:::

Prima della dimostrazione, ecco alcuni tentativi falliti. Una coppia di punti più vicini non funziona: la retta per essa può contenere un terzo punto più lontano. Una retta di $S$ con il minor numero di punti di $S$ è ciò che cerchiamo, ma niente ci garantisce che il minimo sia 2. La scelta di Kelly misura un punto rispetto a una retta. Considera tutte le coppie $(P, \ell)$ in cui $\ell$ è una retta di $S$ e $P$ è un punto di $S$ non su $\ell$. Poiché i punti non sono tutti su un'unica retta, esiste almeno una coppia di questo tipo, e ce n'è un numero finito. Prendi una coppia con la distanza minima $d(P, \ell)$. Nella @fig:xtr-opening questa coppia è formata dal baricentro e dalla retta per due punti medi, alla distanza $\frac56$.

::: proof
Sia $(P, \ell)$ la coppia con la distanza minima tra tutte quelle così definite, e sia $Q$ il piede della perpendicolare da $P$ a $\ell$. Supponi che $\ell$ contenga almeno tre punti di $S$. Il punto $Q$ divide $\ell$ in due semirette chiuse, e ciascuno dei tre punti appartiene a una di esse, quindi due dei punti stanno sulla stessa semiretta. Chiamiamoli $A$ e $B$, con $B$ più vicino a $Q$; è possibile che $B = Q$. Sia $m$ la retta per $P$ e $A$. È una retta di $S$, e $B$ non vi appartiene, poiché $m$ incontra $\ell$ solo in $A$.

Lungo il segmento da $Q$ ad $A$ i punti sono sempre più vicini alla retta $m$ man mano che ci si avvicina ad $A$, dove la distanza è 0. Quindi $d(B, m) \le d(Q, m)$. Il triangolo $PQA$ ha un angolo retto in $Q$, e $d(Q, m)$ è la sua altezza relativa al lato $PA$. Il doppio dell'area del triangolo è $|PQ| \cdot |QA| = |PA| \cdot d(Q, m)$, quindi
$$ d(Q, m) = |PQ| \cdot \frac{|QA|}{|PA|} < |PQ| , $$
perché $|QA| < |PA|$. In tutto, $d(B, m) < |PQ| = d(P, \ell)$, e la coppia $(B, m)$ è più vicina di $(P, \ell)$. Questo contraddice la scelta di $(P, \ell)$. Quindi $\ell$ contiene esattamente due punti di $S$.
:::

La @fig:xtr-kelly illustra entrambi i casi della dimostrazione. Nel primo riquadro $B$ sta strettamente tra $Q$ e $A$; nel secondo $B$ è il piede $Q$. In entrambi, il breve segmento spesso da $B$ a $m$ è più corto di $PQ$.

::: figure fig:xtr-kelly {fig=d11-xtr-kelly}
Il passo della dimostrazione di Kelly. Primo riquadro: la retta $\ell$ contiene tre punti $C$, $B$, $A$, e $B$ sta tra il piede $Q$ e $A$. Secondo riquadro: $B$ è il piede $Q$. In entrambi i riquadri la distanza da $B$ alla retta $m = PA$ è minore di $|PQ|$.
:::

La dimostrazione usa due fatti del piano reale: la distanza, e l'ordine dei punti su una retta, che ci permettono di trovare due punti da una parte di $Q$. Entrambi sono necessari. Nel piano dei numeri complessi esistono nove punti tali che ogni retta per due di essi contiene un terzo, @exr:xtr-hesse. Quindi il teorema è un fatto sui numeri reali, e una dimostrazione deve usare per forza qualcosa di questi numeri.

Il teorema ha una forma di conteggio, dovuta a de Bruijn ed Erdős. Un insieme di $n \ge 3$ punti, non tutti su un'unica retta, ha almeno $n$ rette. La dimostrazione è per induzione, e il passo toglie un punto di una retta ordinaria, @exr:xtr-de-bruijn-erdos.

## Altre scelte estremali

Un triangolo di area massima è l'oggetto giusto per molte domande sulle aree, come nell'@exr:xtr-area-four. Un punto più basso di un insieme, o un punto più a sinistra, sta sul bordo del più piccolo poligono convesso che contiene l'insieme. Da esso, tutti gli altri punti stanno in un semipiano, quindi possono essere ordinati per angolo, come nell'@exr:xtr-polygon.

::: check chk:xtr-geometry
1. Con quattro persone nei vertici di un rettangolo lungo e sottile, non tutte le distanze sono diverse. Sposta un po' le persone in modo che lo siano, e verifica che possono essere colpiti tutti.
2. Trova le rette ordinarie dei quattro vertici di un quadrato insieme al suo centro.
3. Nella dimostrazione del @thm:xtr-sylvester-gallai, perché $(B, m)$ è una delle coppie tra cui è stata fatta la scelta?
:::
