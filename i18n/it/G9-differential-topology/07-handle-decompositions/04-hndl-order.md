---
title: Ordine e dualità
source: content/G9-differential-topology/07-handle-decompositions/04-hndl-order.md
source_hash: "cd3f1efc"
translator: agent
reviewed_by: ""
---

Una funzione di Morse può avere un punto di sella sotto un minimo locale. Quindi nell'elenco dei manici un 1-manico può venire prima di uno 0-manico. Questa sezione mette in ordine l'elenco, lo legge dall'alto e rimuove i manici di indice $0$ e $n$ che non servono.

## Manici nell'ordine dei loro indici

Supponi che $h$ sia attaccato a $W$ e poi $h'$ a $W \cup h$. Se la regione di attaccamento di $h'$ non tocca $h$, allora $h'$ è attaccato a $W$ stessa e l'ordine non conta. Un manico $h'$ che passa sopra $h$ deve prima essere allontanato da $h$. L'ostacolo è la sfera di cintura di $h$.

::: theorem thm:hndl-rearrangement (Riordinamento) {lean="none: Mathlib has no gluing of manifolds along a boundary"}
Sia $W$ una $n$-varietà compatta con $\partial W = V \sqcup V'$.

1. Sia $W \cup h$ ottenuta da $W$ con un $\lambda$-manico su $V'$, e $W \cup h \cup h'$ ottenuta da $W \cup h$ con un $\mu$-manico sul bordo superiore, con $\mu \leq \lambda$. Allora l'applicazione di attaccamento di $h'$ è isotopa nel bordo superiore di $W \cup h$ a una la cui immagine sta in $V' \setminus \varphi(S^{\lambda-1} \times D^{n-\lambda})$, dove $\varphi$ è l'applicazione di attaccamento di $h$. Quindi $W \cup h \cup h'$ è diffeomorfa a $W$ con tutti e due i manici attaccati contemporaneamente.
2. $W$ ammette una decomposizione in manici relativa a $V$ in cui gli indici non decrescono e tutti i manici dello stesso indice sono attaccati contemporaneamente. Da una decomposizione data si ottiene una di questo tipo con lo stesso numero di manici per ogni indice.
3. Esiste una funzione di Morse $f \colon W \to [-\frac12, n + \frac12]$ con $f^{-1}(-\frac12) = V$ e $f^{-1}(n + \frac12) = V'$ e con $f(p) = \lambda$ in ogni punto critico $p$ di indice $\lambda$.
:::

::: proof
*Parte 1.* Sia $N$ il bordo superiore di $W \cup h$, una varietà di dimensione $n - 1$. Contiene la sfera di cintura $B = 0 \times S^{n-\lambda-1}$ di $h$ e la sfera di attaccamento $S$ di $h'$, e
$$ \dim S + \dim B = (\mu - 1) + (n - \lambda - 1) = (n - 1) + (\mu - \lambda) - 1 < \dim N . $$ {#eq:hndl-dimension-count}
La @fig:hndl-order mostra i tre passaggi.

*Allontanarsi dalla sfera di cintura.* Sia $j \colon S^{\mu-1} \to N$ l'embedding della sfera di attaccamento. Per il @cor:trnv-open-dense esistono applicazioni vicine a $j$ trasversali a $B$, e per l'@eq:hndl-dimension-count una tale applicazione non incontra $B$. Se è abbastanza vicina a $j$, è isotopa a $j$ con embedding. Infatti per il @thm:trnv-stability tutte le applicazioni vicine a $j$ sono embedding. Una retrazione su $N$ produce una famiglia di applicazioni dai segmenti tra $j$ e la nuova applicazione, e tutte queste applicazioni sono vicine a $j$. Per il @thm:tubn-isotopy-extension l'isotopia si prolunga a $N$. Quindi l'applicazione di attaccamento $\psi$ di $h'$ è isotopa a una $\psi_1$ con $\psi_1(S^{\mu-1} \times 0) \cap B = \emptyset$.

*Rendila sottile.* Per $r > 0$ piccolo l'applicazione $\psi_1(u, ry)$ ha immagine che non incontra il tubo $\{ |x| \leq r \} \times S^{n-\lambda-1}$ di $B$. È isotopa a $\psi_1$.

*Spingila fuori dal manico.* Sulla parte $D^\lambda \times S^{n-\lambda-1}$ di $N$ il campo radiale $x \, \partial/\partial x$ punta lontano da $B$. Prolungalo a un campo su $N$ con supporto vicino a questa parte. Con il suo flusso gli insiemi $\{ |x| \leq r \} \times S^{n-\lambda-1}$ crescono, e dopo un certo tempo $T$ l'immagine di questo insieme contiene un intorno di $D^\lambda \times S^{n-\lambda-1}$. Il flusso è un diffeomorfismo, quindi dopo il tempo $T$ l'immagine di $\psi_1(\cdot, r \cdot)$ sta fuori da questo intorno. Questa è un'applicazione di attaccamento in $V' \setminus \varphi(S^{\lambda-1} \times D^{n-\lambda})$, e per la @prop:hndl-isotopy essa dà la stessa varietà.

*Parte 2.* Prendi una decomposizione qualsiasi (il @cor:hndl-existence). Se un manico di indice $\mu$ segue direttamente un manico di indice $\lambda > \mu$, la parte 1 permette di scambiarle. I manici successive mantengono le loro applicazioni di attaccamento, composte con un diffeomorfismo. Dopo un numero finito di scambi gli indici non decrescono. La parte 1 e la sua prova valgono anche se diversi manici $h_1, \dots, h_k$ di indice $\lambda$ con regioni di attaccamento disgiunte prendono il posto di $h$. La sfera perturbata manca tutte le sfere di cintura $B_1, \dots, B_k$, e i campi radiali la spingono fuori da tutti questi manici insieme. Quindi per $\mu = \lambda$ si possono attaccare i $\lambda$-manici alla stessa varietà con regioni di attaccamento disgiunte, per induzione sul loro numero.

*Parte 3.* Applica la @prop:hndl-function, con tutti i $\lambda$-manici in un solo passo. La dimostrazione per più manici su un collare è la stessa. Questo dà i valori $\lambda$ dopo un cambiamento della funzione con un diffeomorfismo crescente.
:::

::: figure fig:hndl-order {fig=g9-hndl-order width=1.0}
Una striscia $h'$ incollata con un'estremità a una striscia $h$. (a) L'estremità di $h'$ sta sul bordo di $h$, da una parte della sfera di cintura, che è fatta di due punti. (b) L'estremità scorre lungo il bordo, allontanandosi dalla sfera di cintura. (c) Tutte e due le strisce sono incollate al disco, e l'ordine non conta.
:::

Una funzione come nella parte 3 si dice *auto-indicizzata*. Scrivi $W_{(\lambda)}$ per l'unione di un collare di $V$ e di tutti i manici di indice al più $\lambda$, e $N_\lambda$ per il bordo superiore di $W_{(\lambda)}$. Quindi $W_{(-1)}$ è il collare e $W_{(n)} = W$. Per $\mu = \lambda + 1$ le dimensioni nell'@eq:hndl-dimension-count hanno come somma esattamente $\dim N$. Allora le due sfere si incontrano in punti in posizione generale, e questi punti portano l'informazione. La @sec:hndl-complex li conta.

## A testa in giù

::: proposition prop:hndl-dual (Decomposizione duale) {lean="none: Mathlib has no Morse functions"}
Una decomposizione in manici di $W$ relativa a $V$ con $c_\lambda$ manici di indice $\lambda$ dà una decomposizione relativa a $V'$ con $c_\lambda$ manici di indice $n - \lambda$, nell'ordine opposto. L'anima del manico duale $h^*$ è la coanima di $h$, la sfera di attaccamento di $h^*$ è la sfera di cintura di $h$, e la sfera di cintura di $h^*$ è la sfera di attaccamento di $h$.
:::

::: proof
Prendi $f$ e $\xi$ dalla @prop:hndl-function. Allora $m + 1 - f$ è una funzione di Morse con il campo di tipo gradiente $-\xi$ e con il bordo inferiore $V'$. Un punto critico di indice $\lambda$ di $f$ ha indice $n - \lambda$ per la nuova funzione, e i suoi dischi discendente e ascendente si scambiano. Per $a > 0$ piccolo la parte di $W$ sotto il livello $a$ di $m + 1 - f$ è un collare di $V'$ (il @thm:mrse-regular-interval), e questo livello non incontra $\partial W$. Quindi l'enunciato è il @thm:hndl-morse, applicato a un livello critico dopo l'altro, dal livello $a$ in poi.
:::

## Palle superflue

::: proposition prop:hndl-one-zero-handle (Quante palle servono) {lean="none: Mathlib has no gluing of manifolds along a boundary"}
Sia $W$ una $n$-varietà compatta con $\partial W = V \sqcup V'$, $n \geq 1$. Allora $W$ ammette una decomposizione in manici relativa a $V$, ordinata per indice, in cui

- il numero di 0-manici è il numero delle componenti di $W$ che non incontrano $V$, e
- il numero di $n$-manici è il numero delle componenti di $W$ che non incontrano $V'$.

Quindi una varietà connessa e chiusa ha una decomposizione con uno 0-manico e un $n$-manico. Se $W$ è connessa e $V \neq \emptyset \neq V'$, essa ne ha una senza 0-manici e $n$-manici.
:::

::: proof
*Gli 0-manici.* Prendi una decomposizione ordinata. L'insieme $W_{(0)}$ è fatto di $V \times [0, 1]$ e di palle $B_1, \dots, B_k$. Per $\lambda \geq 2$ la regione di attaccamento di un $\lambda$-manico è connessa e non vuota. Quindi questi manici non cambiano niente nell'insieme delle componenti, e le componenti di $W$ corrispondono a quelle di $W_{(1)}$. Supponi che una componente di $W_{(1)}$ contenga una palla $B_i$ e un'altra componente di $W_{(0)}$. Allora un certo 1-manico $h$ unisce una palla $B_i$ di questa componente a un'altra componente di $W_{(0)}$, poiché altrimenti $W_{(1)}$ si separerebbe. Gli 1-manici sono attaccati contemporaneamente, quindi si può attaccare prima $h$. Per l'@ex:hndl-ball-pair, $W_{(0)} \cup h$ è diffeomorfa a $W_{(0)}$ senza $B_i$, con un'applicazione che è l'identità su $V$: si aggiunge il collare esterno di quell'esempio solo lungo il bordo superiore. Tutti gli altri manici sono attaccati con le stesse applicazioni, composte con questo diffeomorfismo. Quindi si ha uno 0-manico e un 1-manico in meno. Dopo un numero finito di passi ogni componente di $W_{(1)}$ contiene o parti di $V \times [0, 1]$ e nessuna palla, oppure una palla e nulla di $V \times [0, 1]$.

*Gli $n$-manici.* Per $n \geq 2$ volta la decomposizione a testa in giù con la @prop:hndl-dual. I suoi 0-manici sono gli $n$-manici della prima. La stessa procedura elimina coppie di 0-manici e 1-manici duali, cioè $n$-manici e $(n-1)$-manici. Il numero di 0-manici non cresce. Rigira la decomposizione.

*Dimensione $1$.* Le componenti di $W$ sono intervalli e circonferenze (la @prop:pou-one-manifolds). Un intervallo senza estremità in $V$ è uno 0-manico. Un intervallo con un'estremità in $V$ è un collare. Un intervallo con tutte e due le estremità in $V$ è un collare con un 1-manico. Una circonferenza è uno 0-manico con un 1-manico. I numeri sono quelli affermati.
:::

L'operazione dell'@ex:hndl-ball-pair con una varietà generale al posto della palla ha un nome. Se $W_1$ e $W_2$ sono $n$-varietà connesse con bordo connesso, un 1-manico che unisce $\partial W_1$ a $\partial W_2$ dà la *somma connessa sul bordo* $W_1 \natural W_2$. Per varietà orientate l'1-manico è attaccato in modo che il risultato sia orientato. Per il @thm:tubn-disc per $\partial W_1$ e $\partial W_2$ essa non dipende dalle posizioni, e $\partial(W_1 \natural W_2) = \partial W_1 \# \partial W_2$ per $n \geq 3$. L'esempio dice che $W \natural D^n \cong W$.

::: example ex:hndl-solid (Una palla con $g$ tubi)
Sia $W$ una 3-varietà compatta e connessa con una decomposizione in uno 0-manico e $g$ manici di indice $1$, e sia $W$ orientabile. Allora $W$ è determinata da $g$. Le regioni di attaccamento sono $2g$ dischi disgiunti in $S^2$. Siano $\varphi$ e $\varphi'$ due insiemi di questo tipo di applicazioni di attaccamento per varietà orientate. Per il @thm:tubn-disc si sposta il primo disco di $\varphi$ al posto del primo disco di $\varphi'$. Una superficie resta connessa se si asporta un disco chiuso, poiché a meno di diffeomorfismo il disco è un piccolo disco rotondo in una carta (il @cor:tubn-disc-complement). Quindi nel complementare del primo disco si sposta il secondo disco al suo posto senza muovere il primo, e così via. Il teorema del disco ha anche una condizione sulle orientazioni. Per la parte 5 del @lem:hndl-side uno dei due piedi di ogni 1-manico conserva l'orientazione, e l'altro la inverte. Una riflessione di $D^2$ su tutti e due i piedi non cambia il risultato. Quindi si può supporre che il primo piede di ogni manico preservi l'orientazione, per $\varphi$ e per $\varphi'$. Allora la condizione è soddisfatta. Quindi $W$ è il *corpo con manici* $V_g$, la regione che una superficie di genere $g$ delimita in $\mathbb{R}^3$, e $\partial V_g$ è questa superficie. Per $g = 1$ è il toro solido $D^2 \times S^1$.
:::

::: check chk:hndl-order
1. Dove fallisce la dimostrazione della parte 1 del @thm:hndl-rearrangement per $\mu = \lambda + 1$?
2. Volta a testa in giù la decomposizione di $\mathbb{R}P^2$ con tre manici. Che cosa ottieni?
3. Un cobordismo da $V$ a $V'$ ha uno 0-manico e un 1-manico. Che cosa può essere se $W$ è connessa e $V$ non è vuota?
4. Una 3-varietà connessa e chiusa può avere una decomposizione in manici con esattamente uno 0-manico e un 1-manico e nessuna altra?
:::
