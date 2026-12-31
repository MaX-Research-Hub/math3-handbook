---
title: Incollare l'omologia
source: content/G5-algebraic-topology/07-exact-sequences-excision/01-exc-examples.md
source_hash: "a5feef47"
translator: agent
reviewed_by: ""
---

Il Capitolo 6 ha calcolato l'omologia di alcuni spazi a partire dai loro simplessi. Per spazi più grandi questo è lungo, e per spazi senza una suddivisione in simplessi non è possibile. Questa sezione mostra come l'omologia di uno spazio costruito con pezzi semplici si debba ricavare dai pezzi, e richiama l'algebra che serve.

## La sfera con due calotte

Copri la sfera $S^2$ con gli insiemi aperti $U = \{ z > -\frac{1}{2} \}$ e $V = \{ z < \frac{1}{2} \}$ (@fig:exc-opening). Ognuno dei due è un disco aperto, quindi è contraibile e ha omologia ridotta nulla (@cor:shom-contractible). L'intersezione $U \cap V$ è una fascia aperta attorno all'equatore. Si retrae per deformazione sull'equatore, quindi $H_1(U \cap V) \cong \mathbb{Z}$ per il @thm:shom-homotopy-invariance e il @thm:shom-hurewicz.

Sia $z$ un $2$-ciclo singolare di $S^2$ e supponi che ognuno dei suoi simplessi stia in $U$ oppure in $V$. Allora $z = u + v$, dove $u$ è una catena in $U$ e $v$ è una catena in $V$. Da $\partial z = 0$ ricavi $\partial u = -\partial v$. Questa catena sta in $U$ e in $V$, quindi è un $1$-ciclo della fascia. Viceversa, un $1$-ciclo $c$ della fascia è bordo in $U$ e in $V$, poiché questi hanno $H_1 = 0$. Se $c = \partial u = \partial v$, allora $u - v$ è un $2$-ciclo di $S^2$. Questi due passaggi sono uno l'inverso dell'altro a meno di bordi, quindi ci aspettiamo che
$$ H_2(S^2) \cong H_1(U \cap V) \cong \mathbb{Z} . $$ {#eq:exc-sphere-guess}

Restano due lacune. Un $2$-ciclo non deve essere formato da simplessi piccoli, e la Sezione 7.3 elimina questa lacuna dividendo i simplessi in pezzi piccoli. L'espressione «a meno di bordi» richiede un'algebra di successioni esatte, che la Sezione 7.2 costruisce. La Sezione 7.4 dimostra allora l'@eq:exc-sphere-guess e lo stesso risultato per tutte le sfere.

## Successioni esatte di gruppi abeliani

Una successione di omomorfismi di gruppi abeliani
$$ \cdots \to A_{n+1} \xrightarrow{f_{n+1}} A_n \xrightarrow{f_n} A_{n-1} \to \cdots $$
è *esatta* in $A_n$ se $\operatorname{im} f_{n+1} = \ker f_n$. È esatta se lo è in ogni gruppo in cui entra un'applicazione e da cui ne esce un'altra. Questa è la definizione data per le applicazioni lineari (@def:quo-exact-sequence), e le stesse parole valgono per i gruppi. Le successioni esatte contengono molte informazioni in forma breve:

1. $0 \to A \xrightarrow{f} B$ è esatta esattamente quando $f$ è iniettiva.
2. $A \xrightarrow{g} B \to 0$ è esatta esattamente quando $g$ è suriettiva.
3. $0 \to A \xrightarrow{f} B \to 0$ è esatta esattamente quando $f$ è un isomorfismo.
4. Una [[short-exact-sequence|successione esatta breve]] $0 \to A \xrightarrow{f} B \xrightarrow{g} C \to 0$ dice che $f$ è iniettiva, $g$ è suriettiva e $\operatorname{im} f = \ker g$. Quindi $C \cong B / f(A)$, per il teorema di isomorfismo (@thm:hom-first-isomorphism).

In una successione esatta lunga, un gruppo compreso tra due gruppi nulli è nullo, e un'applicazione con un gruppo nullo prima e uno dopo è un isomorfismo. Se $W \to X \xrightarrow{f} Y \to Z$ è esatta con $W = Z = 0$, allora $f$ è iniettiva per la parte 1 e suriettiva per la parte 2. La maggior parte dei calcoli in questo capitolo usa questa regola.

Una successione esatta breve di gruppi abeliani può non spezzarsi, a differenza delle successioni di spazi vettoriali (@pit:quo-groups-do-not-split). La successione
$$ 0 \to \mathbb{Z} \xrightarrow{2} \mathbb{Z} \to \mathbb{Z}/2 \to 0 $$ {#eq:exc-times-two}
è esatta, ma $\mathbb{Z}$ non è $\mathbb{Z} \oplus \mathbb{Z}/2$, poiché $\mathbb{Z}$ non ha elementi d'ordine $2$. I gruppi abeliani sono i $\mathbb{Z}$-moduli, e il lemma di spezzamento (@thm:modh-split) dà il criterio. La successione $0 \to A \xrightarrow{f} B \xrightarrow{g} C \to 0$ [[split-exact-sequence|si spezza]] se $g$ ha un inverso destro $g'$, e allora $B \cong A \oplus C$. Se $C$ è abeliano libero, un $g'$ di questo tipo esiste. Scegli per ogni elemento di una base di $C$ una controimmagine rispetto a $g$ ed estendi linearmente.

Quindi una successione esatta breve che termina con un gruppo abeliano libero si spezza. Per esempio, una successione esatta $0 \to \mathbb{Z} \to B \to \mathbb{Z} \to 0$ impone $B \cong \mathbb{Z}^2$.

::: check chk:exc-examples
1. Sia $0 \to \mathbb{Z} \xrightarrow{f} \mathbb{Z} \to B \to 0$ esatta, con $f(1) = m \ge 1$. Quanto vale $B$?
2. Sia $0 \to A \to \mathbb{Z}^3 \to \mathbb{Z} \to 0$ esatta. Dimostra che $A$ è libero di rango $2$.
3. Nel ragionamento dell'@eq:exc-sphere-guess, perché $\partial u$ è un ciclo?
:::
