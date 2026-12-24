---
title: Il righello e le due parti di una retta
source: content/S16-euclidean-geometry/01-what-is-a-proof/03-prf-ruler.md
source_hash: "3a3c6b01"
translator: agent
reviewed_by: ""
---

Un righello assegna numeri a una retta, e la distanza tra due tacche è la differenza dei loro numeri. Il nostro secondo assioma ne fa una regola della geometria. Collega la geometria ai numeri reali, e così possiamo usare tutta l'algebra dei libri precedenti.

::: definition def:prf-axiom-ruler (Assioma 2: il righello)
(a) A due punti qualsiasi $A$ e $B$ corrisponde un numero $AB \ge 0$, la distanza da $A$ a $B$. Si ha $AB = BA$, e $AB = 0$ solo quando $A = B$.

(b) I punti di ogni retta possono essere messi in corrispondenza con i numeri reali, ogni punto con un numero e ogni numero con un punto. La corrispondenza è tale che per due punti qualsiasi $P$ e $Q$ della retta con i numeri $p$ e $q$,
$$ PQ = |p - q|. $$

(c) Per due punti distinti $A$ e $B$ di una retta, la corrispondenza può essere scelta in modo che $A$ abbia il numero 0 e $B$ abbia un numero positivo.
:::

Una corrispondenza come in (b) è un righello sulla retta, e il numero di un punto è la sua coordinata su questo righello. La parte (c) dice che possiamo porre lo zero del righello in un punto qualsiasi e orientarlo in un verso o nell'altro. La @fig:prf-ruler mostra un righello con tre punti.

::: figure fig:prf-ruler {fig=s16-prf-ruler width=1.0}
Un righello su una retta. I punti $A$, $B$ e $C$ hanno i numeri $-1$, $1.5$ e $4$, quindi $AB = 2.5$, $BC = 2.5$ e $AC = 5$.
:::

## Compreso tra

::: definition def:prf-between (Compreso tra)
Un punto $B$ è **compreso tra** $A$ e $C$ se $A$, $B$ e $C$ sono tre punti distinti allineati e
$$ AB + BC = AC. $$
:::

Nella @fig:prf-ruler, $AB + BC = 2.5 + 2.5 = 5 = AC$, quindi $B$ è compreso tra $A$ e $C$. La definizione usa solo distanze, ma con un righello diventa un fatto sui numeri.

::: proposition prop:prf-between-numbers (Compreso tra su un righello)
Siano $A$, $B$ e $C$ punti distinti di una retta, con i numeri $a$, $b$ e $c$ su un righello. Allora $B$ è compreso tra $A$ e $C$ esattamente quando $b$ è compreso tra $a$ e $c$, cioè quando $a < b < c$ oppure $c < b < a$.
:::

::: proof
Per l'Assioma 2, $AB + BC = |a - b| + |b - c|$ e $AC = |a - c|$. Se $a < b < c$, allora $|a - b| + |b - c| = (b - a) + (c - b) = c - a = |a - c|$, e il caso $c < b < a$ è analogo con i segni cambiati. Se $b$ non è compreso tra $a$ e $c$, per esempio $b > a$ e $b > c$, allora $|a - b| + |b - c| = (b - a) + (b - c)$. Questo è maggiore di $|a - c|$, che è $c - a$ oppure $a - c$, perché $b > c$ e $b > a$. Il caso $b < a$ e $b < c$ è analogo.
:::

Tra tre numeri distinti, esattamente uno è compreso tra gli altri due. Quindi la proposizione dà immediatamente:

::: corollary cor:prf-one-between (Un punto compreso tra)
Tra tre punti distinti allineati, esattamente uno è compreso tra gli altri due.
:::

Ora possiamo definire le figure formate da punti di una retta.

::: definition def:prf-segment-ray (Segmenti e semirette)
Siano $A$ e $B$ punti distinti. Il segmento $AB$ è formato da $A$, $B$ e da tutti i punti compresi tra $A$ e $B$. La sua lunghezza è la distanza $AB$. La semiretta $AB$ è formata dai punti del segmento $AB$ e da tutti i punti $C$ tali che $B$ è compreso tra $A$ e $C$. Il punto $A$ è l'origine della semiretta. Due semirette $OA$ e $OB$ sono **semirette opposte** se $O$ è compreso tra $A$ e $B$.
:::

Metti un righello con $A$ in 0 e $B$ in un numero positivo. Allora il segmento $AB$ è l'insieme dei punti con numeri da 0 al numero di $B$, e la semiretta $AB$ è l'insieme dei punti con numeri $\ge 0$. Due semirette opposte con origine $O$ insieme formano l'intera retta.

::: proposition prop:prf-midpoint (Ogni segmento ha un unico punto medio)
Per ogni segmento $AB$ esiste esattamente un punto $M$ compreso tra $A$ e $B$ tale che $AM = MB$: è il punto medio di $AB$.
:::

::: proof
Per l'Assioma 2 (c), metti un righello sulla retta $AB$ con $A$ in 0 e $B$ in un numero $b > 0$. Un punto $M$ con numero $m$ è compreso tra $A$ e $B$ esattamente quando $0 < m < b$, per la @prop:prf-between-numbers. Per tali $m$, $AM = m$ e $MB = b - m$. Quindi $AM = MB$ significa $m = b - m$, cioè $m = \frac{b}{2}$. Questo numero è compreso tra 0 e $b$, quindi il punto medio esiste, e nessun altro numero funziona, quindi è unico.
:::

La dimostrazione mostra il metodo di questa sezione: metti un righello sulla retta e trasforma la questione in una questione sui numeri.

## Le due parti di una retta

Una retta divide il piano in due parti. Per passare da una parte all'altra, devi attraversare la retta. Questo è il terzo assioma.

::: definition def:prf-axiom-plane (Assioma 3: le due parti di una retta)
I punti che non stanno su una retta $\ell$ formano due insiemi, le due parti di $\ell$, tali che:

(a) se $P$ e $Q$ stanno dalla stessa parte di $\ell$, allora il segmento $PQ$ non incontra $\ell$;

(b) se $P$ e $Q$ stanno da parti diverse di $\ell$, allora il segmento $PQ$ incontra $\ell$.
:::

In S14 una parte di una retta era un semipiano, dato da una disuguaglianza come $y > 2x + 1$. Qui le parti derivano da un assioma, senza coordinate. Ogni punto non su $\ell$ sta in una sola delle due parti, come nella @fig:prf-sides.

::: figure fig:prf-sides {fig=s16-prf-sides width=0.49}
La retta $\ell$ e le sue due parti. $P$ e $Q$ stanno nella parte 1, e $PQ$ non incontra $\ell$. $R$ sta nella parte 2, e $PR$ incontra $\ell$ in $X$.
:::

::: example ex:prf-sides-chain (Due attraversamenti ti riportano indietro)
Siano $A$ e $B$ in parti diverse di una retta $\ell$, e siano $B$ e $C$ in parti diverse di $\ell$. Dimostriamo che $A$ e $C$ stanno dalla stessa parte.

Le parti sono solo due. $A$ non sta nella parte di $B$, quindi $A$ sta nell'altra parte. Neanche $C$ sta nella parte di $B$, quindi anche $C$ sta nell'altra parte. Quindi $A$ e $C$ stanno dalla stessa parte di $\ell$, e per l'Assioma 3 (a) il segmento $AC$ non incontra $\ell$.
:::

::: check chk:prf-ruler
1. Su un righello, $P$ ha il numero $-3$ e $Q$ ha il numero $5$. Calcola $PQ$ e il numero del punto medio di $PQ$.
2. $A$, $B$ e $C$ sono allineati, con $AB = 4$, $BC = 7$ e $AC = 3$. Quale punto è compreso tra gli altri due?
3. $A$ è un punto della semiretta $AB$? $B$ è un punto della semiretta $BA$?
4. $P$ e $Q$ stanno dalla stessa parte di $\ell$, e $Q$ e $R$ stanno da parti diverse. Il segmento $PR$ incontra $\ell$?
:::
